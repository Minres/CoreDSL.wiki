**Elaboration** (temporarily moved here)

For each parameter that is [visible](https://github.com/Minres/CoreDSL/wiki/Scoping) in a `CoreDef`, a CoreDSL 2 frontend must be able to evaluate all assignments to a unique value at compile time:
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

## Core definitions
`CoreDef`s imply an ISA scope as described above. However, as the `provides` clause can reference an arbitrary number of `InstructionSet`s, there is no single super scope it could be nested in. Instead, we walk the `provides` clause from left to right, put each individual ISA scope hierarchy on an imaginary stack, and remove duplicate scopes. The example below illustrates the procedure for the definition of a core supporting various RISC-V extensions.
```
                                                            │      ┌──────┐      │    ┌──────┐
                                                            │      │RVBase│      │    │RVBase│
                                                            │      ├──────┤      │    ├──────┤
                                                            │      │RV32I │      │    │RV32I │
                      ┌───────────────────────────────┐     │      ├──────┤      │    ├──────┤
                      │     InstructionSet RVBase     │     │      │RVBase│      │    │RV32M │
                      └───┬───────────┬───────────┬───┘     │      ├──────┤      │    ├──────┤
                          │extends    │extends    │extends  │      │RV32M │      │    │RV32C │
                      ┌───┴───┐   ┌───┴───┐   ┌───┴───┐     │      ├──────┤      │    ├──────┤
                      │ RV32I │   │ RV32M │   │ RV32C │     │      │RVBase│      │    │MyCore│
┌──────────────┐      └───┬───┘   └───┬───┘   └───┬───┘     │      ├──────┤      │    └──────┘
│CoreDef MyCore│provides                                    │      │RV32C │      │
│              │─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ┘         │      ├──────┤      │
│              │                                            │      │MyCore│      │
└──────────────┘                                            │      └──────┘      │
                            (a)                             │        (b)         │      (c)
         core providing multiple RISC-V extensions          │  linearised stack  │  deduplicated
                                                            │     of scopes      │     stack
```