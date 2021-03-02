## General

CoreDSL 2 inherits the expression syntax and operator precedence from the C language.
Below, we introduce new operators and adapt the type rules for the arbitrary-precision integer types.

### Bit access

We reuse the normal subscript operator `[ ]` to denote a single bit access to a scalar value.
```
unsigned<5> x = 5'b10101;
x[1] = x[4]; // x == 5'b10111;
```

For a value of width *w*, index 0 refers to the least-significant bit; index *w-1* to the most-significant bit.
The index expression must be a constant expression producing an unsigned value strictly less than the width of the scalar value.

### Bit range

- Operand conversion rules (general, e.g. signed <op> unsigned yields signed)
- Operator precedence (basically as in C, but weave in CoreDSL-specific operators)
- Operator-(group)-specific type rules (e.g. `signed<5> + unsigned<5> = signed<7>`)
- New operators
    - Concatenation `::`
    - Bit access `[ ]`
    - Bit range `[ : ]`
