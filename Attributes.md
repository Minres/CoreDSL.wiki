## Program counter
`[[is_pc]]` marks a register as the program counter.
Can only occur in the [architectural_state](https://github.com/Minres/CoreDSL/wiki/Structure-and-concepts#architectural-state) section.
```
unsigned<XLEN> PC [[is_pc]];
```

## Instruction set attributes

`[[enable=<condition>]]`indicates that the instruction set is ony active if condition evaluates to true

## Instruction attributes

- `[[no_cont]]` marks an instruction as changing the control flow e.g. a jump or raising a trap
- `[[cond]]` marks an instruction as conditionally changing the control flow e.g a conditional jump
- `[[flush]]` indicates an instruction changing the instruction memory

## Synthesis control
`[[do_not_synthesize]]` directs a hardware synthesis tool to replace a call to a function with this attribute with an instance of a user-provided IP core with the same semantics as the function's body.
The body can be used for simulation and verification purposes.
```
functions {
  unsigned<32> fsin(unsigned<32> x) [[do_not_synthesize]] {
    // ... implementation of CORDIC algorithm
  }
}