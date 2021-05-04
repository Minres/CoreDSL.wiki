```C
InstructionSet A {
    // ISA scope: param_A, foo_A
    architectural_state {
        int<32> param_A;
    }

    instructions {
        INST_A {
            encoding: field_A[15:0] :: 0xABCD;
            behavior: 
                // instruction scope: field_A + ISA scope
            {
                // block scope: local_A, local_A1 + instruction scope
                int<32> local_A;

                if (field_A < 42) {
                    // nested block scope 1: local_AA + block scope
                    int<32> local_AA;
                } else {
                    // nested block scope 2: local_A + block scope
                    int<32> local_A; // shadows local_A from block scope
                }
                int<32> local_A1;
            }
        }
    }
    
    functions {
        void foo_A(int<32> arg_A) {
            // function scope: arg_A + ISA scope
            // see instruction above for block scopes
        }
    }
}

InstructionSet B extends A {
    // ISA scope: param_B, foo_A, param_A
    architectural_state {
        int<32> param_B;
    }
}
```



```
                      ┌───────────────────────────────┐
                      │     InstructionSet RVBase     │
                      └───┬───────────┬───────────┬───┘
                          │extends    │extends    │extends
                      ┌───┴───┐   ┌───┴───┐   ┌───┴───┐
                      │ RV32I │   │ RV32M │   │ RV32C │
┌──────────────┐      └───┬───┘   └───┬───┘   └───┬───┘
│CoreDef MyCore│provides
│              │─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ┴ ─ ─ ─ ─ ─ ┘
│              │
└──────────────┘
```

```
┌──────┐          ┌──────┐
│RVBase│          │RVBase│
├──────┤   ===>   ├──────┤
│RV32I │          │RV32I │
├──────┤          ├──────┤
│RVBase│          │RV32M │
├──────┤          ├──────┤
│RV32M │          │RV32C │
├──────┤          └──────┘
│RVBase│
├──────┤
│RV32C │
└──────┘
```

- How to elaborate implementation parameters
- Semantics of `extends` and `provides`
- Scopes:
    - Block: Local declarations, as in C. Hierarchical, because of usual block structure. Declaration before definition.
    - Instruction/Function: Named encoding fields, formal parameters
    - ISA: Declarations in `architectural_state`, `functions`, `instructions`. Order unimportant? Hierarchical, because of super-ISA(s)
