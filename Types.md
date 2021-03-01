## Integer types

CoreDSL 2 supports *arbitrary precision signed and unsigned integer types*.
```
IntegerType ::= ('signed' | 'unsigned') '<' ConstantExpression '>'
             |  IntegerTypeAlias
```
The expression in the angle brackets denotes the width/size in bits, and may only comprise literals and implementation parameters.
Implementations shall use a two's complement encoding for integer values.

## Floating-point types

CoreDSL 2 has a built-in floating point type which requires the specification of the number of bits for sign, exponent, mantissa, and the exponent bias, represented by the constant expressions which may only comprise literals and implementation parameters.
```
FloatingType ::= 'float' '<' ConstantExpression ',' ConstantExpression ','
                             ConstantExpression ',' ConstantExpression '>'
              |  FloatingTypeAlias
```
The concrete floating-point semantics are **implementation-specific** and are not required to be IEEE-754 compliant.

## Type aliases

The following type aliases are built-in:
| Alias                | ...                  | Maps to               |
| :------------------- | :------------------- | --------------------: |
| `char`               | `signed char`        | `signed<8>`           |
| `short`              | `signed short`       | `signed<16>`          |
| `int`                | `signed int`         | `signed<32>`          |
| `long`               | `signed long`        | `signed<64>`          |
| `long long`          | `signed long long`   | `signed<128>`         |
| `bool`               |                      | `unsigned<1>`         |
|                      | `unsigned char`      | `unsigned<8>`         |
|                      | `unsigned short`     | `unsigned<16>`        |
|                      | `unsigned int`       | `unsigned<32>`        |
|                      | `unsigned long`      | `unsigned<64>`        |
|                      | `unsigned long long` | `unsigned<128>`       |
| `float`              |                      | `float<1,8,23,127>`   |
| `double`             |                      | `float<1,11,52,1023>` |


Note that `unsigned`/`signed` without a size specification is not allowed.

## Derived types


## Casting

***

Declaration:
- `char` === `signed char` === `signed<8>`
- `short` === `signed short` === `signed<16>`
- `int` === `signed int` === `signed<32>`
- `long` === `signed long` === `signed<64>`
- `long long` === `signed long long` === `signed<128>`
- `unsigned char` === `unsigned<8>`
- `unsigned short` === `unsigned<16>`
- `unsigned int` === `unsigned<32>`
- `unsigned long` === `unsigned<64>`
- `unsigned long long` === `unsigned<128>`
- `unsigned`/`signed` without size specification is not allowed

Cast:
- never loose precision in implicit casts
- `(signed)` makes signed data type without changing size
- `(unsigned)` makes unsigned data type without changing size
- casting a signed type to an unsigned type with different size converts first changes size and then converts to unsigned
- casting an unsigned type to a signed type with different size converts first changes size and then convert to signed

---
TODO: Floating-point types, and custom variants thereof.