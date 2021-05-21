Each core definition undergoes an elaboration phase in which the combined architectural state and instruction set is determined.

## Step 1: Union of contributing instruction sets

For a given `CoreDef`, the contributing instruction sets are linearised... TODO: find a concise algorithmic description of what we want.

**Example**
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
is linearised to `A, C, B, D, E, F, MyCore`.

The combined architectural state and instruction set then are the result of concatenating the respective elements from each contributing instruction set (and the `CoreDef`'s own definitions) in the order specified above.

We require that **all instructions and architectural state items must be identified by unique names**, in order to preclude redeclarations of entities.

## Step 2: Evaluation of implementation parameters

For each parameter in the combined architectural state of a `CoreDef`, a CoreDSL 2 frontend must be able to evaluate all assignments to a unique value at compile time.
In other words, there must either be a single assignment in the combined architectural state, or in case multiple parameter assignments exist, the expressions on their right-hand sides must evaluate to the same constant value.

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

