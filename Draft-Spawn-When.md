```
  ____  ____      _    _____ _____ 
 |  _ \|  _ \    / \  |  ___|_   _|
 | | | | |_) |  / _ \ | |_    | |  
 | |_| |  _ <  / ___ \|  _|   | |  
 |____/|_| \_\/_/   \_\_|     |_|   
```

## Syntax and contextual constraints

The `spawn` keyword marks a statement (usually, a compound statement or a function call) for decoupled execution.

```
SpawnStatement ::= 'spawn' Statement
```

Spawn-statements are only allowed as the last statement of the instruction's behavior specification.
This implies that there can be only one spawn-statement per instruction, and spawn-statements cannot be nested.
We denote the instruction hosting a spawn-statement as its *base* instruction.

### Example

```Verilog
SIN {
  encoding: 12'd0 :: rs1[4:0] :: 3'd0 :: rd[4:0] :: 7'b0010111;
  behavior: {
    unsigned<32> x = X[rs1];
    spawn {
      // long-running operation
      X[rd] = cordic_sin(x);
    }
  }
}
```

## Interaction with the base instruction

Semantically, the execution of the base instruction ends at the spawned statement, which itself continues to execute in the background.
Local variables and instruction fields of the base instruction are _captured_ when control-flow reaches the spawn-statement, and are accessible inside it.
Modifications of local variables are not visible outside the spawn-statement.

```Verilog
SPAWN_LOCAL {
  encoding: field[3:0] :: 21'd0 :: 7'b0010111;
  behavior: {
    unsigned<6> localvar = field * 2;
    spawn {
      unsigned<7> spawnvar = localvar + field; // OK
      localvar = 0; // OK, no effect
    }
  }
}
```

## Interaction with the main core

The interaction of spawn-statements with the main core is limited to accesses to architectural state elements.
In the following sections, we distinguish between _non-volatile_ and _volatile_ accesses, based on the presence of the `volatile` keyword at the declaration of the architectural state element (or an alias thereof).

## Accesses to non-volatile architectural state elements

**Writes to non-volatile registers**, e.g. the RISC-V standard `X` registers, are visible to the instructions following the base instruction in the main core, subject to a *dynamic dependence resolution* (DDR) mechanism (e.g. a scoreboard).
This means that instructions using a register value written in a spawn-statement wait for the value to be valid and written, whereas unrelated instructions can execute in parallel with the spawn-statement (RAW/read-after-write dependences). Similarly, instructions writing to a certain register will also wait for all outstanding updates from spawn-statements to be committed (WAW/write-after-write dependences). Note that WAR/write-after-read dependences cannot occur because register reads are always performed at the start of execution and therefore cannot be deferred to happen later than a dependent write.

```Verilog
SPAWN_REGWRITE {
  encoding: 17'd0 :: rd[4:0] :: 7'b0010111;
  behavior: { spawn { X[rd] = 0; } }
}
```

The index expression _may only contain literals and encoding fields_.
This restriction ensures that the indices of registers written inside a spawn statement can be determined while decoding the base instruction, and reported to the DDR mechanism.

**Reads of non-volatile registers** access a _snapshot_ of the architectural state at the end of the base instruction/start of the spawn-statement.

```Verilog
SPAWN_REGREAD {
  encoding: 7'd0 :: rs2[4:0] :: rs1[4:0] :: 3'd0 :: rd[4:0] :: 7'b0010111;
  behavior: {
    // <<HERE>>
    spawn {
      unsigned<32> x, y, z;
      x = X[rs1]; // reading from snapshot taken at marker <<HERE>>
      y = long_running_operation(x);
      z = X[rs2]; // reading from snapshot taken at marker <<HERE>>
      X[rd] = y & z;
} } }
```
It is highly recommended to hoist register reads into the base instruction, to make it explicit to the reader that a snapshot of values is taken.

```Verilog
SPAWN_REGREAD_HOISTED {
  encoding: 7'd0 :: rs2[4:0] :: rs1[4:0] :: 3'd0 :: rd[4:0] :: 7'b0010111;
  behavior: {
    unsigned<32> x = X[rs1], z = X[rs2];
    spawn {
      // local variables x, z are captured by the spawn-statement
      X[rd] = long_running_operation(x) & z;
} } }
```

Again, the index expression _may only contain literals and encoding fields_, so that data dependences may be resolved at instruction decode time.

**Loads from, and stores to, a non-volatile address space**, such as the RISC-V main memory, happen at an unspecified future time, and are not subject to a DDR mechanism.
It is therefore the responsibility of the user program to orchestrate address-space-accessing instructions in a way that ensures semantically correct execution.

## Accesses to volatile architectural state elements

Volatile architectural state elements can only be _updated atomically_ through a when-statement, but cannot be read or written individually.

```
WhenStatement ::= 'when' '(' condition=Expression ')' Statement
```

The `when` keyword denotes that the given condition shall be continously evaluted.
The following statement is executed _atomically_ after the condition evaluates to `true`.
This means that the statement is guaranteed to see the _same_ state as the prior evaluation did.

The condition must be an expression that references _at least one volatile architectural state element_, and evaluates to a `bool` value.
A spawn-statement may contain multiple when-statements, which are executed sequentially, however when-statements cannot be nested.
This implies that for every spawn-statement, at most one when-statement can be active/waiting for a condition change at a time.

### Rationale for atomic update restriction

CoreDSL does not have a notion of time (e.g. terms of cycles, pipeline stages, instructions, ...), and there is no DDR for volatile accesses. Therefore, we cannot give any guarantees about when an access will happen. For example, updating the program counter at an unspecified future time is not a useful action. Tying updates to volatile state to changes of that state provides a means of "timing" the action without actually modeling time.

NB: Actions that are triggered by the user program (and not because of a state change), such as branching or starting an accelerator, should be specified in normal instruction behavior instead of in a spawn-statement, because then their timing is well-defined in the core's main pipeline.

### Example

```Verilog
SPAWN_SETUP_ZOL {
  encoding: offset[11:0] :: rs1[4:0] :: 8'd0 :: 7'b0010111;
  behavior: {
    // Execute the instructions [`startPC`, `endPC`) `count`-times.
    unsigned<32> startPC = (unsigned<32>) PC + 4;
    unsigned<32> endPC   = (unsigned<32>) PC + offset + 4;
    unsigned<32> count   = X[rs1];
    
    spawn {
      while (count > 0) {
        when (PC == endPC) { // blocks until `PC` changes to `endPC`, then atomically
          PC = startPC;      // overrides the original value change with the
                             // `startPC` value.
        }
        // outside the when-statement, the normal/fully-decoupled execution of the
        // spawn-statement continues
        count -= 1;
      }
} } }
```

## Deadlock prevention
Note that mixing non-volatile register writes and atomic updates in the same spawn-statement may lead to deadlocks:

```Verilog
architectural_state { volatile register unsigned<32> counter; }
instructions {
  INCR_COUNTER {
    encoding: 12'd0 :: rs1[4:0] :: 8'd0 :: 7'b0010111;
    behavior: counter += X[rs1];
  }
  SPAWN_DEADLOCK {
    encoding: 20'd0 :: rd[4:0] :: 7'b0010111;
    behavior: spawn {
        unsigned<32> oldCounter;
        when (counter >= 100) {
          oldCounter = counter;
          counter = 0;
        }
        X[rd] = oldCounter;
    }
  }
}
```
Here, assuming `counter < 100`, the instruction sequence
```
SPAWN_DEADLOCK rd=$x3
INCR_COUNTER rs1=$x3
```
would lead to a deadlock situation.

To that end, a spawn-statement may _either_ access non-volatiles registers, _or_ volatile state elements, but **must not mix these access modes**.

## Further considerations and open questions

- Multiple spawn-statements may overlap at runtime.
Hence, the implementation must define an arbitration mechanism to access shared resources such as register files or address spaces. Similarly, implementations have to define a priority order to resolve concurrent atomic updates, i.e. in case multiple when-statements across different spawn-statements are triggered at the same time.
- The semantics of reading/writing CSRs, as well as raising an interrupt/exeception from within a spawn statement, are currently undefined.
