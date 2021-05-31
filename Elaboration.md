Each core definition undergoes an elaboration phase in which the combined architectural state and instruction set is determined.

## Step 1: Union of instruction sets

The effective instruction set valid for a core definition is the superset of all provided instruction sets and the `CoreDef`'s instruction definitions. All **instruction names and encodings must be unique** (i.e. CoreDSL 2 does not allow redefinition of instructions).

## Step 2: Composition of architectural state

The effective architectural state for a core definition is again the superset of architectural state items from provided and local declarations. Identical declaration (same name, type, dimensions, attributes) occurring in disjoint parts of the ISA hierarchy are merged; other than that, the names of architectural state items must be unique.

To enable deterministic code generation and error reporting, the composition shall occur in topological order of the ISA hierarchy, with the additional constraint that the order of the `provides` clause is honored.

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
the effective architectural state of `MyCore` is the result of concatenating items in the order `A, C, B, D, E, F, MyCore`.

## Step 3: Evaluation of implementation parameters

For each parameter in the combined architectural state of a `CoreDef`, a CoreDSL 2 frontend must be able to evaluate all assignments to a unique value at compile time.
In other words, there must either be a single assignment in the combined architectural state, or in case multiple parameter assignments exist, the expressions on their right-hand sides must evaluate to the same constant value after a fix point is reached.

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

