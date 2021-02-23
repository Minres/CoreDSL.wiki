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
- casting a signed type to an unsigned type with different size converts first to unsigned and then changes size
- casting an unsigned type to a signed type with different size converts first to signed and then changes size
   - JO: This would not preserve values when up-casting, e.g. `unsigned<4> fifteen = 0xF; signed<8> minus_eight = fifteen;`
