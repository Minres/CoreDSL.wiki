Literals supported in addition to standard C:
- C-style bit literals `0b101101`
- Verilog-style literals `<size>'<signed><base><value>`

C-style integer literals have the minimally required width and signedness:
```
   0  : signed<1>
   1  : signed<2>
   1u : unsigned<1>
  -1  : signed<1>
   3  : signed<3>
```

Verilog-style literals have width and signedness as given:
```
7'd42   : unsigned<7>
3'sb111 : signed<3>
```
