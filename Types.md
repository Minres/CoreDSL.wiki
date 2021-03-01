## Primitive types
### Integer types

CoreDSL 2 supports *arbitrary precision signed and unsigned integer types*.
```
IntegerType ::= ('signed' | 'unsigned') '<' ConstantExpression '>'
             |  IntegerTypeAlias
```
The expression in the angle brackets denotes the width/size in bits, and may only comprise literals and implementation parameters.
Implementations shall use a two's complement encoding for integer values.

### Floating-point types

CoreDSL 2 has a built-in floating point type which requires the specification of the number of bits for sign, exponent, mantissa, and the exponent bias, represented by the constant expressions which may only comprise literals and implementation parameters.
```
FloatingType ::= 'float' '<' ConstantExpression ',' ConstantExpression ','
                             ConstantExpression ',' ConstantExpression '>'
              |  FloatingTypeAlias
```
The concrete floating-point semantics are **implementation-specific** and are not required to be IEEE-754 compliant.

### Type aliases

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

CoreDSL 2 adopts the C language's array, structure (keyword `struct`), union and pointer types.
The bit-field notation in `struct`s and `union`s is supported; the bit-fields' types map to CoreDSL 2's integer types in the obvious way, for example,

`struct foo { int bar : 3; unsigned baz : 17; };` is equivalent to `struct foo { signed<3> bar; unsigned<17> baz; };`.

We impose an additional limitation on pointer types:
Pointers are statically associated with the entity they point into.
This association cannot be changed through a subsequent assignment.
```
int A[16], B[32];
int *ptr = &A[3];
ptr = &A[7]; // ok
ptr = &B[2]; // error, reassigning to new entity
```

## Casting

- Ground rule: *Never loose precision or sign-information in implicit casts!*
- The choice of zero- or sign-extension depends on the signedness of the *source* type.
- Casting a signed type to an unsigned type with different size first changes size and then converts to unsigned
- Casting an unsigned type to a signed type with different size first changes size and then converts to signed
- Special casts:
    - `(signed)` makes signed data type without changing size
    - `(unsigned)` makes unsigned data type without changing size

```C++
unsigned<2> u2; unsigned<3> u3; unsigned<4> u4;
signed<2>   s2; signed<3>   s3; signed<2>   s4;

u3 = u2; // ok, u2 is zero-extended
u3 = u4; // error, prevent implicit truncation

s3 = s2; // ok, s2 is sign-extended
s3 = s4; // error, prevent implicit truncation

u3 = s3; // error, negative values potentially lost
s3 = u3; // error, signed<3> cannot represent value range of unsigned<3>
s3 = u2; // ok, signed<3> can represent unsigned<2> completely

u3 = (unsigned<3>) u4; // explicit truncation
s3 = (signed<3>)   s4; // dito
u3 = (unsigned)    s3; // sign-bit loses special meaning
s3 = (signed)      u3; // u3's MSB will become the sign-bit

u4 = (unsigned<4>) s2; // equivalent to (unsigned) ((signed<4>) s2), s2 is sign-extended
s4 = (signed<4>)   u2; // equivalent to (signed) ((unsigned<4>) u2), u2 is zero-extended
//     ( ^^ explicit cast is optional here)
u2 = (unsigned<2>) s4; // equivalent to (unsigned) ((signed<2>) s4), s4 is truncated
                       // (no special handling for sign bit)
s2 = (signed<2>)   u4; // equivalent to (signed) ((unsigned<2>) u4), u4 is truncated

```

**TODO** Extend scheme to FP types.
