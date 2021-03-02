## Program counter
`[[is_pc]]` marks a register as the program counter.
Can only occur in the [architectural_state](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#architectural-state) section.
```
unsigned<XLEN> PC [[is_pc]];
```

## Instruction attributes
**TODO** Eyck
- `[[no_cont]]`
- `[[cond]]`

## Synthesis control
`[[do_not_synthesize]]` directs a hardware synthesis tool to replace a call to a function with this attribute with an instance of a user-provided IP core with the same semantics as the function's body.
The body can be used for simulation and verification purposes.
```
functions {
  unsigned<32> fsin(unsigned<32> x) [[do_not_synthesize]] {
    // ... implementation of CORDIC algorithm
  }
}