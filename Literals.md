## Integer literals

### C-style literals

CoreDSL 2 supports C-style literals in binary, octal, decimal and hexadecimal representations.
- binary: `0b101010`
- octal: `052`
- decimal: `42`
- hexadecimal: `0x42`

These literals have the signed type with the minimal width required to represent the value.
The `u` (or `U`) suffix indicates unsigned literals.
```
   0  : signed<1>
   1  : signed<2>
   1u : unsigned<1>
  -1  : signed<1>
   3  : signed<3>
  17u : unsigned<5>
```
The `l` and `ll` (or `L` and `LL`) suffixes would interfere with this mechanism and hence are not allowed.

As `bool` is an alias for `unsigned<1>`, we define `bool false = 0u, true = 1u;`.

### Verilog-style literals

- Verilog-style literals `<size>'<signed><base><value>`
Verilog-style literals have width and signedness as given:
```
7'd42   : unsigned<7>
3'sb111 : signed<3>
```

## Floating-point literals

**TODO**

## Character/string literals

CoreDSL 2 supports C-like character (`'c'`) and string (`"string"`) literals.
Wide characters and unicode strings (`L` and `U` prefixes) are not supported.
If an implementation supports escape sequences such as `'\n'`, `\042`, etc., these shall carry the same meaning as in C.

## Structure/Union initialisers

