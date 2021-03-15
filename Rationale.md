## Associativity in the context of arbitrary-precision integer operations

In C, arithmetic operations usually produce a result with the same type of at least one the operands, e.g. the sum of two `int` values is again an `int` value, implicitly truncating the result.

```
┌──────────────────────────────────┐   ║   ┌──────────────────────────────────┐
│       (3'd1 + 3'd1) + 3'd1       │   ║   │       3'd1 + (3'd1 + 3'd1)       │
└──────────────────────────────────┘   ║   └──────────────────────────────────┘
                                       ║
               + : u<5>                ║                  + : u<5>
                   │                   ║                      │
          ┌────────┴───────────┐       ║        ┌─────────────┴───┐
          │                    │       ║        │                 │
      + : u<4>                 │       ║        │             + : u<4>
          │                    │       ║        │                 │
     ┌────┴───────┐            │       ║        │            ┌────┴───────┐
     │            │            │       ║        │            │            │
INT : u<3>   INT : u<3>   INT : u<3>   ║   INT : u<3>   INT : u<3>   INT : u<3>
```