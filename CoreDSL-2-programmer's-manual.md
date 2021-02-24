
# Introduction

CoreDSL 2 is a domain-specific language to model processor cores at the level of their *instruction set architecture* (ISA).
Its use cases include the generation of ISA-specific artefacts for compilers, instruction set simulators (ISS) and other validation purposes, as well as the the user-friendly specification of custom ISA extensions (ISAX) in conjunction with a high-level synthesis (HLS) tool.
Note that we consider supporting the generation of a *complete* core implementation solely from CoreDSL 2 to be a *non-goal*, as the language currently does not express any micro-architectural details.

[Syntax](https://github.com/Minres/CoreDSL/wiki/Introduction:-Syntax)

[Modularisation](https://github.com/Minres/CoreDSL/wiki/Introduction:-Modularisation)

[Arithmetic and type conversion rules](https://github.com/Minres/CoreDSL/wiki/Introduction:-Arithmetic-and-type-conversion-rules)

[Concurrency](https://github.com/Minres/CoreDSL/wiki/Introduction:-Concurrency)

# Language specification

**This document is an early draft.**
The current specification of the C language shall provide fall-back rules for any aspect not yet discussed here.

[Structure and concepts](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts)

[Scoping and inheritance](https://github.com/Minres/CoreDSL/wiki/Scoping)

[Types](https://github.com/Minres/CoreDSL/wiki/Types)

[Literals](https://github.com/Minres/CoreDSL/wiki/Literals)

[Expressions](https://github.com/Minres/CoreDSL/wiki/Expressions)

[Declarations](https://github.com/Minres/CoreDSL/wiki/Declarations)

[Statements](https://github.com/Minres/CoreDSL/wiki/Statements)

[Attributes](https://github.com/Minres/CoreDSL/wiki/Attributes)

# Examples

**RISC-V**:
[Base](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RISCVBase.core_desc)
[RV32I](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RV32I.core_desc)
[RV64I](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RV64I.core_desc)
[A](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RVA.core_desc)
[C](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RVC.core_desc)
[D](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RVD.core_desc)
[F](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RVF.core_desc)
[M](https://github.com/Minres/RISCV_ISA_CoreDSL/blob/feature/core_dsl_2.0/RVA.core_desc)

---

[Thoughts on type system](https://github.com/Minres/CoreDSL/wiki/Type-System-Rules)