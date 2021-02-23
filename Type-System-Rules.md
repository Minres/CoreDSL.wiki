Rules to achieve:
* never loose precision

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
- `(signed)` makes signed data type without changing size
- `(unsigned)` makes unsigned data type without changing size
- casting a singed type to an unsigned type with different size converts first to unsigned and then changes size
- casting an unsinged type to a signed type with different size converts first to signed and then changes size
