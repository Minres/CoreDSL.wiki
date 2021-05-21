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