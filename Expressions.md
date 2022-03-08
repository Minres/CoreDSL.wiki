## General

CoreDSL 2 inherits the expression syntax and operator precedence from the C language.
Below, we introduce new operators and adapt the type rules for the arbitrary-precision integer (APInt) types.

Please also note the discussion of the effects on the [associativity](https://github.com/Minres/CoreDSL/wiki/Rationale#associativity-in-the-context-of-arbitrary-precision-integer-operations) of APInt operations.

## New operators

### Bit access

We reuse the normal subscript operator `[ ]` to denote a single *bit access* to a scalar value.
For a value of width *w*, index 0 refers to the least-significant bit; index *w-1* to the most-significant bit.
The index expression must be a constant expression producing an unsigned value strictly less than the width of the scalar value.

The operator always yields an lvalue/rvalue of type `unsigned<1>`.

**Examples:**
```
unsigned<5> x = 5'b10101;
x[1] = x[4]; // x == 5'b10111
```

### Bit range

We introduce a new operator at the same precedence level as the subscript operator, and with the following syntax:
```
PostfixExpression ::= '[' ConstantExpression ':' ConstantExpression ']'
```
The operator extracts the *bit range* denoted by colon-separated operands.
Let `val[from : to]` be an application of the operator to a scalar value `val` with width *w*.
`from` and `to` must be constant expressions producing unsigned values strictly less than *w*.

- If `from` > `to`:
    - result type: `unsigned<from - to + 1>`
    - result value: concatenation of bits `val[from]`, ..., `val[to]`
- If `from` < `to`:
    - result type: `unsigned<to - from + 1>`
    - result value: concatenation of bits `val[to]`, ..., `val[from]`, i.e. order is *reversed*
- If `from` == `to`:
    - equivalent to `val[from]`

**Examples:**
```
unsigned<5> x; unsigned<3> y;
x      = 5'b11000;
x[1:0] = x[4:3];   // x == 5'b11011
y      = x[0:2];   // y ==   3'b110
```

### Concatenation

The new *concatenation* operator `::` fits in, precedence-wise, between the bitwise OR and the logical AND operators:
```
ConcatExpression     ::= InclusiveOrExpression
                      |  ConcatExpression `::` InclusiveOrExpression
LogicalAndExpression ::= ConcatExpression
                      | LogicalAndExpression `&&` ConcatExpression
```
Given an application of the operator `E1 :: E2`, with `E1` producing a value of *w1* bits and `E2` producing a value of *w2* bits, the result is a value of type `unsigned<w1 + w2>`, with the *w1* most-significant bits corresponding to `E1`, and the *w2* least-significant bits corresponding to `E2`.

**Examples:**
```
unsigned<32> ieee_minus_one = 1 :: 8'd127 :: 23'b0;
```

## Arithmetic type rules

The basic idea here is that a result type is chosen based on the operand type(s) that guarantees no loss of precision or sign information.
The operands are [converted](https://github.com/Minres/CoreDSL/wiki/Types#casting) to that result type first.

We use the following declarations when presenting the type rules:
```
unsigned<w1> u1; unsigned<w2> u2;
  signed<w1> s1;   signed<w2> s2;
```

### Unary operations
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `-u1` | | `signed<wr>`, *wr* = w1 + 1 |
| `-s1` | | `signed<wr>`, *wr* = w1 |
| `~u1` | | `unsigned<wr>`, *wr* = w1 |
| `~s1` | | `signed<wr>`, *wr* = w1 |
| `!u1` | | `unsigned<1>` |
| `!s1` | | `unsigned<1>` |

### Addition
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `u1 + u2` | | `unsigned<wr>`, *wr* = max(*w1* + 1, *w2* + 1) |
| `s1 + s2` | | `signed<wr>`, *wr* = max(*w1* + 1, *w2* + 1) |
| `s1 + u2` | *w1* > *w2*| `signed<wr>`, *wr* = *w1* + 1 |
|           | *w1* ≤ *w2*| `signed<wr>`, *wr* = *w2* + 2 |
| `u1 + s2` | *w1* ≥ *w2*| `signed<wr>`, *wr* = *w1* + 2 |
|           | *w1* < *w2*| `signed<wr>`, *wr* = *w2* + 1 |

### Subtraction
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `u1 - u2` | | `signed<wr>`, *wr* = max(*w1* + 1, *w2* + 1) |
| `s1 - s2` | | `signed<wr>`, *wr* = max(*w1* + 1, *w2* + 1) |
| `s1 - u2` | *w1* > *w2*| `signed<wr>`, *wr* = *w1* + 1 |
|           | *w1* ≤ *w2*| `signed<wr>`, *wr* = *w2* + 2 |
| `u1 - s2` | *w1* ≥ *w2*| `signed<wr>`, *wr* = *w1* + 2 |
|           | *w1* < *w2*| `signed<wr>`, *wr* = *w2* + 1 |

### Multiplication
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `u1 * u2` | | `unsigned<wr>`, *wr* = *w1* + *w2* |
| `s1 * s2` | | `signed<wr>`, *wr* = *w1* + *w2* |
| `s1 * u2` | | `signed<wr>`, *wr* = *w1* + *w2* |
| `u1 * s2` | | `signed<wr>`, *wr* = *w1* + *w2* |

### Division
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `u1 / u2` | | `unsigned<wr>`, *wr* = *w1* |
| `s1 / s2` | | `signed<wr>`, *wr* = *w1* + 1 |
| `s1 / u2` | | `signed<wr>`, *wr* = *w1* |
| `u1 / s2` | | `signed<wr>`, *wr* = *w1* + 1 |

### Modulus
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `u1 % u2` | | `unsigned<wr>`, *wr* = min(*w1*, *w2*) |
| `s1 % s2` | | `signed<wr>`, *wr* = min(*w1*, *w2*) |
| `s1 % u2` | | `signed<wr>`, *wr* = min(*w1*, *w2* + 1) |
| `u1 % s2` | | `unsigned<wr>`, *wr* = min(*w1*, *w2* - 1)|

*TODO(jopperm):* Specify concrete semantics for this operation (as modulo is always contentious), and check the `u1 % s2` case as it may yield an (invalid!) `unsigned<0>` type.

### Bitwise AND, OR, XOR
Let `X` be either `&`, `|` or `^`.
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `u1 X u2` | | `unsigned<wr>`, *wr* = max(*w1*, *w2*) |
| `s1 X s2` | | `signed<wr>`, *wr* = max(*w1*, *w2*) |
| `s1 X u2` | | `signed<wr>`, *wr* = max(*w1*, *w2*) |
| `u1 X s2` | | `signed<wr>`, *wr* = max(*w1*, *w2*) |

Note that differently-sized operands are allowed and subject to the usual casting rules, mostly for consistency with the other arithmetic operations.

### Shift operations
Let `X` be either `<<` or `>>`.
| Expression | Conditions | Result type |
| :--------- | :--------- | :---------- |
| `u1 X u2` | | `unsigned<wr>`, *wr* = *w1* |
| `s1 X s2` | | `signed<wr>`, *wr* = *w1* |
| `s1 X u2` | | `signed<wr>`, *wr* = *w1* |
| `u1 X s2` | | `unsigned<wr>`, *wr* = *w1* |

Right shifts (`>>`) are arithmetic right shifts if the left operand is signed, and logical right shifts otherwise.
The shift amount is not wrapped/truncated — if it exceeds the bit-size of the left operand, all of the left operand's bits are shifted "out of" the result value.
If the shift amount is negative, the shift direction is flipped, e.g. `x << (-k)` ⇔ `x >> k` and vice versa.

### Logical AND, OR
The logical operators produce values of type `bool`, i.e. `unsigned<1>`.

### Comparisons
The comparison operators `==`, `!=`, `<`, `>`, `<=`, `>=` are defined for all integer types and always produce a `bool` (`unsigned<1>`) value.
They perform a comparison based on the value represented by the operands, and do not take the operand types into account. For example, `3'sd1 == 17'b1` shall return `true`.

### Assignment
For simple assignments `x = expr`, the [casting rules](https://github.com/Minres/CoreDSL/wiki/Types#casting) hold.

Combined assignments `x op= expr` for variable `x` of type `T` are valid iff `expr` is implicitly convertible to `T`. They are then evaluated as `x = (T) x op (expr)`.
Note that explicit cast, which means that the result of `x op (expr)` may be silently truncated.

```C++
unsigned<10> x = ...;
x += 10'd1; // OK (unsigned<11> intermediate value is truncated)
x += 11'd1; // Error! Cannot assign a 11-bit value to `x` even without considering the operation
```

### Post/Pre Increment/Decrement
These operators yield the same type as the variable they are applied to.
Implicit truncation may occur.
