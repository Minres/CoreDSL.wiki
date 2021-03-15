## Associativity in the context of arbitrary-precision integer operations

In C, arithmetic operations usually produce a result with the same type of at least one the operands, e.g. the sum of two `unsigned` values is again an `unsigned` value, implicitly truncating the result.
This is [different](https://github.com/Minres/CoreDSL/wiki/Expressions#addition) in CoreDSL: here, in case of an unsigned addition, the result type is one bit wider than the width of the operands.

In consequence, different evaluations of an expression result in differently-typed ASTs, as illustrated below for the sum of four 3-bit literals.
(For brevity, `u<N>` == `unsigned<N>`)
```
┌───────────────────────────────────────────────┐    ║   ┌───────────────────────────────────────────────┐
│         ((3'd1 + 3'd1) + 3'd1) + 3'd1         │    ║   │         (3'd1 + 3'd1) + (3'd1 + 3'd1)         │
└───────────────────────────────────────────────┘    ║   └───────────────────────────────────────────────┘
                                                     ║
                            + : u<6>                 ║
                                │                    ║
                   ┌────────────┴───────────┐        ║
                   │                        │        ║
               + : u<5>                     │        ║                       + : u<5>
                   │                        │        ║                           │
          ┌────────┴───────────┐            │        ║              ┌────────────┴────────────┐
          │                    │            │        ║              │                         │
      + : u<4>                 │            │        ║          + : u<4>                  + : u<4>
          │                    │            │        ║              │                         │
     ┌────┴───────┐            │            │        ║        ┌─────┴──────┐            ┌─────┴──────┐
     │            │            │            │        ║        │            │            │            │
INT : u<3>   INT : u<3>   INT : u<3>   INT : u<3>    ║   INT : u<3>   INT : u<3>   INT : u<3>   INT : u<3>
```
One could argue that the addition (or analogously, any other binary operation) is no longer associative, because the 4-bit, 5-bit and 6-bit `+` are different operators.
However, we believe this is unproblematic in practice:
1. The [arithmetic rules](https://github.com/Minres/CoreDSL/wiki/Expressions#arithmetic-type-rules) unique define the result types and required conversions for any (either implicit, or explicit through parentheses) evaluation order.
2. The numeric result is guaranteed to be exact, as no implicit under-/overflows happen.
3. The compiler's ability to reassociate such expression trees remains unimpaired.

