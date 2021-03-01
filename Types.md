## Integer types

CoreDSL 2 supports *arbitrary precision signed and unsigned integer types*.
```
IntegerType ::= ('signed' | 'unsigned') '<' ConstantExpression '>'
             |  IntegerTypeAlias
```
The expression in the angle brackets denotes the width/size in bits, and may only comprise literals and implementation parameters.
Implementations shall use a two's complement encoding for integer values.

### Alias

The following type aliases are built-in:
| Alias                | ...                  | Maps to       |
| :------------------- | :------------------- | --------------: |
| `char`               | `signed char`        | `signed<8>`     |
| `short`              | `signed short`       | `signed<16>`    |
| `int`                | `signed int`         | `signed<32>`    |
| `long`               | `signed long`        | `signed<64>`    |
| `long long`          | `signed long long`   | `signed<128>`   |
| `bool`               |                      | `unsigned<1>`   |
|                      | `unsigned char`      | `unsigned<8>`   |
|                      | `unsigned short`     | `unsigned<16>`  |
|                      | `unsigned int`       | `unsigned<32>`  |
|                      | `unsigned long`      | `unsigned<64>`  |
|                      | `unsigned long long` | `unsigned<128>` |

Note that `unsigned`/`signed` without a size specification is not allowed.

## Floating-point types

Floating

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