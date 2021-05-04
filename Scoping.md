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
