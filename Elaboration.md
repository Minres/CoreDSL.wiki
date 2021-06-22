Each core definition undergoes an elaboration phase in which the combined architectural state and instruction set is determined.

## Step 1: Composition of architectural state

The effective architectural state for a core definition is the superset of architectural state items from provided and local declarations. Identical declarations (same name, type, dimensions, attributes) occurring in disjoint parts of the ISA hierarchy are merged; other than that, the names of architectural state items must be unique.

## Step 2: Evaluation of implementation parameters and register reset values

For each parameter/reset value in the combined architectural state of a `CoreDef`, a CoreDSL 2 frontend must be able to evaluate all assignments to a unique value at compile time.
In other words, there must either be a single assignment in the combined architectural state, or in case multiple assignments exist, the expressions on their right-hand sides must evaluate to the same constant value after a fix point is reached.

**Example**
```
InstructionSet A           { architectural_state { int XLEN;  } }
InstructionSet B extends A { architectural_state { XLEN = 32; } }
InstructionSet C extends A { architectural_state { XLEN = 16; } }

CoreDef R provides A    { }                                    // ERROR: missing definition
CoreDef S provides A    { architectural_state { XLEN = 17; } } // OK
CoreDef T provides B    { }                                    // OK
CoreDef U provides B    { architectural_state { XLEN = 32; } } // OK
CoreDef V provides C    { architectural_state { XLEN = 32; } } // ERROR: conflicting definitions
CoreDef W provides B, C { }                                    // ERROR: conflicting definitions
```

## Step 3: Composition of instruction set

A frontend shall walk the ISA hierarchy in topological order, honoring the order of the `provides` clause, and add the instruction definitions it encounters to the core's combined instruction set.
Instructions may be redefined in this process; later definitions overwrite earlier ones.

**Example**
In the following situation,
```
                      ┌───────────────────┐
                      │ InstructionSet A  │
                      └───┬───────────┬───┘
                          │           │extends
                          │       ┌───┴───────────────┐
                          │       │ InstructionSet B  │
                          │       └───┬───────────┬───┘
                          │extends    │extends    │extends
                      ┌───┴───┐   ┌───┴───┐   ┌───┴───┐   ┌───────┐
                      │   C   │   │   D   │   │   E   │   │   F   │
┌──────────────┐      └───┬───┘   └───┬───┘   └───┬───┘   └───┬───┘
│CoreDef MyCore│provides
│              │─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ┘
│              │
└──────────────┘
```
the instruction definitions are considered in the order `A, C, B, D, E, F, MyCore`.

A frontend shall test the instruction encodings in the combined instruction set for collisions.
