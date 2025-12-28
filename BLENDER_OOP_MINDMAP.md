# Blender Transform/Operator OOP Architecture - Mind Map

## Visual Mind Map

```
                                    +------------------------------------------+
                                    |           BLENDER OOP CORE               |
                                    |    "C-based Object-Oriented Design"      |
                                    +------------------------------------------+
                                                        |
              +--------------------+--------------------+--------------------+
              |                    |                    |                    |
              v                    v                    v                    v
    +------------------+  +------------------+  +------------------+  +------------------+
    |   OPERATOR       |  |   TRANSFORM      |  |   CONSTRAINT     |  |   MODAL          |
    |   TYPE SYSTEM    |  |   MODE SYSTEM    |  |   SYSTEM         |  |   STATE MACHINE  |
    +------------------+  +------------------+  +------------------+  +------------------+
```

---

## 1. THE OPERATOR TYPE SYSTEM (The "Class" Definition)

```
+=====================================================================================+
|                              wmOperatorType                                          |
|                        (The "Base Class" for ALL Operators)                         |
+=====================================================================================+
|                                                                                      |
|   METADATA (Identity)                    VIRTUAL FUNCTIONS (Polymorphism)           |
|   +------------------------+             +----------------------------------------+  |
|   | name: "Scale"          |             | poll()    → Can this operator run?    |  |
|   | idname: "TRANSFORM_OT  |             | invoke()  → Initialize & start        |  |
|   |         _resize"       |             | modal()   → Handle events in loop     |  |
|   | description: "Scale    |             | exec()    → One-shot execution        |  |
|   |              selection"|             | cancel()  → Cleanup on abort          |  |
|   +------------------------+             | ui()      → Draw properties panel     |  |
|                                          +----------------------------------------+  |
|   FLAGS (Behavior Modifiers)                                                        |
|   +--------------------------------------------------+                              |
|   | OPTYPE_REGISTER  → Show in redo panel            |                              |
|   | OPTYPE_UNDO      → Create undo step              |                              |
|   | OPTYPE_BLOCKING  → Block UI during execution     |                              |
|   | OPTYPE_GRAB_CURSOR → Hide cursor during modal    |                              |
|   +--------------------------------------------------+                              |
|                                                                                      |
+=====================================================================================+
                    |
                    | Creates instances of
                    v
+=====================================================================================+
|                              wmOperator                                              |
|                        (The "Instance" - Runtime Object)                            |
+=====================================================================================+
|                                                                                      |
|   +------------------+     +------------------+     +---------------------------+    |
|   | type: *ot -------|---->| wmOperatorType   |     | customdata: *TransInfo    |    |
|   | (class pointer)  |     | (the "class")    |     | (mode-specific state!)    |    |
|   +------------------+     +------------------+     +---------------------------+    |
|                                                              |                       |
|   +------------------+                                       v                       |
|   | properties: *ptr |     +------------------------------------------------+       |
|   | (RNA props)      |     |  TransInfo - The Heart of Transform State      |       |
|   +------------------+     |  +--------------------------------------------+ |       |
|                            |  | mode: TFM_RESIZE / TFM_ROTATION / ...      | |       |
|                            |  | values[4]: current transform values        | |       |
|                            |  | con: TransCon (constraint state)           | |       |
|                            |  | mode_info: *TransModeInfo (strategy)       | |       |
|                            |  | mouse: MouseInput (input handler)          | |       |
|                            |  +--------------------------------------------+ |       |
|                            +------------------------------------------------+       |
+=====================================================================================+
```

---

## 2. THE TRANSFORM MODE SYSTEM (Strategy Pattern)

```
                         +----------------------------------+
                         |        TransModeInfo             |
                         |     (Abstract "Interface")       |
                         +----------------------------------+
                         | init_fn()       → Setup mode     |
                         | transform_fn()  → Apply values   |
                         | snap_apply_fn() → Snap to grid   |
                         | draw_fn()       → Draw overlay   |
                         +----------------------------------+
                                        |
          +-----------------------------+-----------------------------+
          |                             |                             |
          v                             v                             v
+-------------------+        +-------------------+        +-------------------+
| TransMode_resize  |        | TransMode_rotate  |        |TransMode_translate|
| (Scale - S key)   |        | (Rotate - R key)  |        | (Grab - G key)    |
+-------------------+        +-------------------+        +-------------------+
| init: scale setup |        | init: angle setup |        | init: move setup  |
| transform: apply  |        | transform: apply  |        | transform: apply  |
|   scale matrix    |        |   rotation matrix |        |   translation vec |
| input: SPRING     |        | input: ANGLE      |        | input: VECTOR     |
+-------------------+        +-------------------+        +-------------------+

                    +-------------------------------------------+
                    |  20+ Other Modes Using Same Pattern:      |
                    |  - TFM_SKIN_RESIZE (Skin vertices)        |
                    |  - TFM_SHEAR (Shear transform)            |
                    |  - TFM_BEND (Bend deformation)            |
                    |  - TFM_EDGE_SLIDE (Edge sliding)          |
                    |  - TFM_VERT_SLIDE (Vertex sliding)        |
                    |  - TFM_PUSH_PULL (Push/Pull)              |
                    +-------------------------------------------+
```

---

## 3. THE CONSTRAINT SYSTEM (Axis Locks)

```
+===========================================================================+
|                         TransCon (Constraint State)                        |
+===========================================================================+
|                                                                            |
|   MODE FLAGS (Binary Composition)           FUNCTION POINTERS              |
|   +--------------------------------+        +---------------------------+  |
|   | CON_APPLY  = 1 (active)        |        | applyVec()  → Constrain   |  |
|   | CON_AXIS0  = 2 (X axis)        |        |               translation |  |
|   | CON_AXIS1  = 4 (Y axis)        |        | applySize() → Constrain   |  |
|   | CON_AXIS2  = 8 (Z axis)        |        |               scale       |  |
|   +--------------------------------+        | applyRot()  → Constrain   |  |
|                                             |               rotation    |  |
|   COMBINATIONS:                             +---------------------------+  |
|   X only     = CON_AXIS0           = 2                                     |
|   Y only     = CON_AXIS1           = 4                                     |
|   Z only     = CON_AXIS2           = 8                                     |
|   YZ plane   = CON_AXIS1|CON_AXIS2 = 12  (Shift+X excludes X)             |
|   XZ plane   = CON_AXIS0|CON_AXIS2 = 10  (Shift+Y excludes Y)             |
|   XY plane   = CON_AXIS0|CON_AXIS1 = 6   (Shift+Z excludes Z)             |
|                                                                            |
+===========================================================================+

                    USER INPUT FLOW FOR AXIS CONSTRAINTS

    +--------+      +--------+      +--------+      +--------+
    | Press  | ---> | Modal  | ---> | Update | ---> | Apply  |
    | X key  |      | Keymap |      | TransCon|      | To All |
    +--------+      +--------+      +--------+      +--------+
         |               |               |               |
         v               v               v               v
    Raw keycode    TFM_MODAL_     con.mode =      For each vertex:
    EVT_XKEY       AXIS_X         CON_AXIS0      project movement
                                                  onto X axis only
```

---

## 4. THE MODAL STATE MACHINE (Event Loop)

```
                              USER PRESSES 'S' KEY
                                      |
                                      v
+===========================================================================+
|                           INVOKE PHASE                                     |
+===========================================================================+
|  1. WM_operator_call("TRANSFORM_OT_resize")                               |
|  2. Create wmOperator instance                                            |
|  3. Call transform_invoke(C, op, event)                                   |
|     +------------------------------------------------------------------+  |
|     | - Allocate TransInfo in op->customdata                           |  |
|     | - Initialize transform mode (TFM_RESIZE)                         |  |
|     | - Setup mouse input handler                                      |  |
|     | - WM_event_add_modal_handler(C, op)  ← REGISTER FOR EVENTS       |  |
|     +------------------------------------------------------------------+  |
|  4. Return OPERATOR_RUNNING_MODAL                                         |
+===========================================================================+
                                      |
                                      v
+===========================================================================+
|                           MODAL LOOP                                       |
+===========================================================================+
|                                                                            |
|    +---------------+                                                       |
|    | Event Arrives | <--------------------------------------------------+ |
|    +---------------+                                                     | |
|           |                                                              | |
|           v                                                              | |
|    +----------------------------------------------+                      | |
|    |          transform_modal(C, op, event)       |                      | |
|    +----------------------------------------------+                      | |
|           |                                                              | |
|           +-------------------+-------------------+                      | |
|           |                   |                   |                      | |
|           v                   v                   v                      | |
|    +-----------+       +-----------+       +-----------+                 | |
|    | MOUSEMOVE |       | MODAL_MAP |       | CONFIRM/  |                 | |
|    +-----------+       +-----------+       | CANCEL    |                 | |
|         |                   |              +-----------+                 | |
|         v                   |                   |                        | |
|    Update t->mval           |                   |                        | |
|    Calculate new            |                   v                        | |
|    transform values         |              Exit modal                    | |
|         |                   |              Return FINISHED               | |
|         |                   |              or CANCELLED                  | |
|         |                   v                                            | |
|         |    +--------------------------------+                          | |
|         |    | Handle Modal Event:            |                          | |
|         |    | - TFM_MODAL_AXIS_X/Y/Z         |                          | |
|         |    | - TFM_MODAL_TRANSLATE          |                          | |
|         |    | - TFM_MODAL_ROTATE             |                          | |
|         |    | - TFM_MODAL_RESIZE             |                          | |
|         |    | - TFM_MODAL_SNAP_TOGGLE        |                          | |
|         |    +--------------------------------+                          | |
|         |              |                                                 | |
|         v              v                                                 | |
|    +----------------------------------------------+                      | |
|    |           transformApply(t)                  |                      | |
|    | - Apply constraint projection                |                      | |
|    | - Apply mode-specific transform              |                      | |
|    | - Update all selected objects/vertices       |                      | |
|    +----------------------------------------------+                      | |
|                        |                                                 | |
|                        v                                                 | |
|              Return OPERATOR_RUNNING_MODAL  --------------------------->+ |
|                                                                            |
+===========================================================================+
```

---

## 5. COMPLETE EXECUTION FLOW: "S → X → 2 → Enter"

```
+===========================================================================+
|                    STEP-BY-STEP: Scale 2x on X Axis                        |
+===========================================================================+

 USER ACTION          INTERNAL PROCESS                    STATE CHANGE
 -----------          ----------------                    ------------

 ┌─────────┐
 │ Press S │ ───────► wmOperatorType lookup ──────────► op->type = TRANSFORM_OT_resize
 └─────────┘          "TRANSFORM_OT_resize"              op->customdata = new TransInfo
                             │                           t->mode = TFM_RESIZE
                             ▼                           t->mode_info = TransMode_resize
                      transform_invoke()                 t->con.mode = 0 (no constraint)
                             │
                             ▼
                      Return OPERATOR_RUNNING_MODAL
                      (Now in modal event loop)
                                    │
                                    ▼
 ┌─────────┐          ┌────────────────────────┐
 │ Press X │ ───────► │ Event: EVT_MODAL_MAP   │ ──────► t->con.mode = CON_APPLY | CON_AXIS0
 └─────────┘          │ Val: TFM_MODAL_AXIS_X  │         Header: "Scale along X"
                      └────────────────────────┘         Projection matrix updated
                                    │
                                    ▼
                      transformApply() - constraint active
                                    │
                                    ▼
 ┌─────────┐          ┌────────────────────────┐
 │ Type 2  │ ───────► │ handleNumInput()       │ ──────► t->values[0] = 2.0
 └─────────┘          │ Numeric input handler  │         t->values[1] = 1.0 (no Y change)
                      └────────────────────────┘         t->values[2] = 1.0 (no Z change)
                                    │                    Header: "Scale: 2.000 along X"
                                    ▼
                      transformApply() - apply to mesh
                                    │
                                    ▼
 ┌─────────┐          ┌────────────────────────┐
 │ Press   │ ───────► │ TFM_MODAL_CONFIRM      │ ──────► t->state = TRANS_CONFIRM
 │ Enter   │          │                        │         transformEnd() called
 └─────────┘          └────────────────────────┘         Undo step created
                                    │                    Operator freed
                                    ▼
                      Return OPERATOR_FINISHED
                      Modal handler removed

+===========================================================================+
```

---

## 6. KEY OOP DESIGN PATTERNS USED

```
+===========================================================================+
|                     DESIGN PATTERNS IN BLENDER                             |
+===========================================================================+

┌─────────────────────────────────────────────────────────────────────────┐
│ 1. CALLBACK POLYMORPHISM (Instead of Virtual Classes)                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   C++ Style:                      Blender Style:                         │
│   ───────────                     ──────────────                         │
│   class Operator {                struct wmOperatorType {                │
│     virtual bool poll();            bool (*poll)(Context*);              │
│     virtual int exec();             int (*exec)(Context*, Op*);          │
│     virtual int modal();            int (*modal)(Context*, Op*, Event*); │
│   };                              };                                     │
│                                                                          │
│   BENEFIT: Operators can be swapped at runtime (mode switching!)        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 2. STRATEGY PATTERN (TransModeInfo)                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   TransInfo has a pointer to TransModeInfo:                             │
│                                                                          │
│   t->mode_info = &TransMode_resize;   // Scale strategy                 │
│   t->mode_info = &TransMode_rotate;   // Rotation strategy              │
│   t->mode_info = &TransMode_translate; // Move strategy                 │
│                                                                          │
│   All share same interface, but different behavior!                     │
│   Can switch strategy mid-transform (G → R → S during drag)            │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 3. STATE MACHINE (Modal Operators)                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   States:           Transitions:                                         │
│   ───────           ────────────                                         │
│   TRANS_STARTING    invoke() → RUNNING                                   │
│   TRANS_RUNNING     modal() events → RUNNING (loop)                      │
│   TRANS_CONFIRM     Enter/LMB → cleanup & apply                          │
│   TRANS_CANCEL      Escape/RMB → cleanup & revert                        │
│                                                                          │
│   Events trigger state transitions via modal keymap                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 4. FACTORY/REGISTRY PATTERN                                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   Global Registry:                                                       │
│   ────────────────                                                       │
│   CustomIDVectorSet<wmOperatorType*> operators;                         │
│                                                                          │
│   Registration:                 Lookup:                                  │
│   ─────────────                 ───────                                  │
│   WM_operatortype_append(       WM_operatortype_find(                   │
│     TRANSFORM_OT_resize);         "TRANSFORM_OT_resize");               │
│                                                                          │
│   All operators registered at startup, looked up by string ID           │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 5. COMPOSITION OVER INHERITANCE                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   TransInfo composes:                                                    │
│   ───────────────────                                                    │
│   TransInfo {                                                            │
│     TransCon con;           // Constraint behavior                       │
│     TransModeInfo *mode_info; // Mode behavior                          │
│     MouseInput mouse;        // Input behavior                           │
│     NumInput num;            // Numeric input behavior                   │
│   }                                                                      │
│                                                                          │
│   Each component handles its own responsibility                         │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 6. FLAG-BASED POLYMORPHISM (Constraints)                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   Instead of ConstraintX, ConstraintY, ConstraintXY classes:            │
│                                                                          │
│   con.mode = CON_AXIS0;              // X only                          │
│   con.mode = CON_AXIS0 | CON_AXIS1;  // X and Y (XY plane)              │
│   con.mode = CON_AXIS1 | CON_AXIS2;  // Y and Z (YZ plane)              │
│                                                                          │
│   Single projection function handles all cases via bit flags            │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. FILE STRUCTURE MIND MAP

```
source/blender/
├── windowmanager/                    ← OPERATOR SYSTEM CORE
│   ├── WM_types.hh                   │ wmOperatorType, wmOperator definitions
│   ├── WM_api.hh                     │ Public operator API
│   └── intern/
│       ├── wm_operator_type.cc       │ Operator registry (factory)
│       ├── wm_operators.cc           │ Operator execution
│       └── wm_event_system.cc        │ Modal handler dispatch
│
├── editors/transform/                ← TRANSFORM IMPLEMENTATION
│   ├── transform.hh                  │ TransInfo, TransCon, TransData
│   ├── transform.cc                  │ Main transform logic, modal handler
│   ├── transform_ops.cc              │ Operator registration (G, R, S)
│   ├── transform_mode.hh             │ TransModeInfo interface
│   ├── transform_mode.cc             │ Mode initialization/switching
│   ├── transform_mode_rotate.cc      │ Rotation strategy
│   ├── transform_mode_resize.cc      │ Scale strategy
│   ├── transform_mode_translate.cc   │ Move strategy
│   ├── transform_constraints.cc      │ Axis constraint logic
│   ├── transform_input.cc            │ Mouse/numeric input handling
│   └── transform_snap.cc             │ Snapping system
│
├── makesdna/                         ← DATA STRUCTURES (DNA)
│   └── DNA_windowmanager_types.h     │ wmOperator struct definition
│
└── makesrna/                         ← PROPERTY SYSTEM (RNA)
    └── intern/rna_wm.cc              │ Operator property definitions
```

---

## 8. WHY THIS DESIGN WORKS SO WELL

```
+===========================================================================+
|                    BENEFITS OF BLENDER'S OOP DESIGN                        |
+===========================================================================+

┌─────────────────────────────────────────────────────────────────────────┐
│ EXTENSIBILITY                                                            │
├─────────────────────────────────────────────────────────────────────────┤
│ • Add new transform mode? Just create TransModeInfo + register         │
│ • Add new operator? Define callbacks + call WM_operatortype_append     │
│ • Python can define operators using same pattern                        │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ RUNTIME FLEXIBILITY                                                      │
├─────────────────────────────────────────────────────────────────────────┤
│ • Switch modes mid-transform (S → R → G while dragging)                 │
│ • Dynamic operator type lookup by string ID                             │
│ • Constraints can be toggled on/off/changed anytime                     │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ CODE REUSE                                                               │
├─────────────────────────────────────────────────────────────────────────┤
│ • All transform operators share same modal/invoke/cancel callbacks     │
│ • Constraint system works with ANY transform mode                       │
│ • Input handling is mode-agnostic                                       │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ DECOUPLING                                                               │
├─────────────────────────────────────────────────────────────────────────┤
│ • Operator system knows nothing about transforms                        │
│ • Transform system knows nothing about specific modes                   │
│ • Modes know nothing about constraints                                  │
│ • Each layer has clean interface to the next                            │
└─────────────────────────────────────────────────────────────────────────┘

+===========================================================================+
```

---

## Quick Reference: The Mental Model

```
Think of it like this:

    OPERATOR = "What action?" (Scale, Rotate, Move, Extrude...)
         │
         ▼
    MODE = "How to transform?" (The math: scale matrix, rotation angle...)
         │
         ▼
    CONSTRAINT = "On which axes?" (X only, YZ plane, free...)
         │
         ▼
    INPUT = "What values?" (Mouse delta, typed numbers, snapped values...)
         │
         ▼
    APPLY = Update all selected elements with computed transformation

Each layer is independent and composable!
```
