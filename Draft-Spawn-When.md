```
  ____  ____      _    _____ _____ 
 |  _ \|  _ \    / \  |  ___|_   _|
 | | | | |_) |  / _ \ | |_    | |  
 | |_| |  _ <  / ___ \|  _|   | |  
 |____/|_| \_\/_/   \_\_|     |_|   
```

## Example
```Verilog
SIN {
  encoding: 12'd0 :: rs1[4:0] :: 3'd0 :: rd[4:0] :: 7'd0;
  behavior: {
    unsigned<32> x = X[rs1];
    spawn {
      // long-running operation
      X[rd] = cordic_sin(x);
    }
  }
}
```
See [below](#atomic-access-mode) for an example modeling a zero-overhead loop.

## Syntax and contextual constraints

```
SpawnStatement ::= 'spawn' Statement
```
The `spawn` keyword marks a statement (usually, a compound statement or a function call) for decoupled execution.

Spawn-statements are only allowed as the last statement of the instruction's behavior specification.
This implies that there can be only one spawn-statement per instruction, and spawn-statements cannot be nested.
We denote the instruction hosting a spawn-statement as its *base* instruction.

```
WhenStatement ::= 'when' '(' condition=Expression ')' Statement
```

The `when` keyword denotes that the given condition shall be continously evaluted.
The following statement is executed atomically when the condition becomes true.

The condition must be an expression that references _at least one volatile architectural state element_, and evaluates to a `bool` value.

> Question: Should we limit volatile writes to ASEs that are read in the condition? Is that too limited?

## Interaction with the base instruction

Semantically, the execution of the instruction ends at the spawned statement, which itself continues to execute in the background.
Local variables and instruction fields of the base instruction are captured when control-flow reaches the spawn-statement, and are accessible inside it.
Modifications of local variables are not visible outside the spawn-statement.

```Verilog
SPAWN_LOCAL {
  encoding: field[3:0] :: 28'd0;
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
We distuingish the following three access modes, based on the keywords present at the declaration of the architectural state element (or an alias thereof).

| Keywords | Example | Access mode
|-|-|-|
| `register` | RISC-V `X` registers | Snapshot, dynamic dependence resolution
| `extern` | Main memory address space | Load/store happen at unspecified times
| `volatile` | Program counter (`register`) or memory-mapped I/O (`extern`) | Atomic updates via when-statement only

> Question: Do CSRs fit in here?

### Register access mode

**Writes** to non-volatile registers are visible to the instructions following the base instruction in the main core, subject to a *dynamic dependence resolution* (DDR) mechanism (e.g. a scoreboard).
This means that instructions using a register value written in a spawn-statement wait for the value to be valid and written, whereas unrelated instructions can execute in parallel with the spawn-statement.

```Verilog
SPAWN_REGWRITE {
  encoding: 17'd0 :: rd[4:0] :: 7'd0;
  behavior: { spawn { X[rd] = 0; } }
}
```

**Reads** of non-volatile registers access a _snapshot_ of the architectural state at the end of the base instruction/start of the spawn-statement.

```Verilog
SPAWN_REGREAD {
  encoding: 7'd0 :: rs2[4:0] :: rs1[4:0] :: 3'd0 :: rd[4:0] :: 7'd0;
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
  encoding: 7'd0 :: rs2[4:0] :: rs1[4:0] :: 3'd0 :: rd[4:0] :: 7'd0;
  behavior: {
    unsigned<32> x = X[rs1], z = X[rs2];
    spawn {
      // local variables x, z are captured by the spawn-statement
      X[rd] = long_running_operation(x) & z;
} } }
```

> Question: Impose constraints on the index expression, e.g. only instruction fields, to guarantee that it can be determined at decode-time which registers are read/writen?

### Address space access mode

Loads from, and stores to, a non-volatile address space happen at an unspecified future time.
It is therefore the responsibility of the user program to orchestrate address-space-accessing instructions in a way that ensures semantically correct execution.

> Question: I really don't want to dive into memory consistency models here, but do we need do guarantee that the accesses inside a spawn-statement happen in-order, or something similar?

### Atomic access mode

Volatile architectural state elements can only be _updated atomically_ through a when-statement, but cannot be read or written individually.

This is best illustrated with an instruction that sets up a zero overhead loop:
```Verilog
SPAWN_SETUP_ZOL {
  encoding: offset[11:0] :: rs1[4:0] :: 15'd0;
  behavior: {
    unsigned<32> startPC = (unsigned<32>) PC + 4;
    unsigned<32> endPC   = (unsigned<32>) PC + offset;
    unsigned<32> count   = X[rs1];
    
    spawn {
      while (count > 0) {
        when (PC > endPC) { // blocks until PC changes from endPC to endPC+4,
          PC = startPC;     // and atomically overrides the original value change
                            // with the startPC value.
        }
        // outside the when-statement, the normal/fully-decoupled execution of the
        // spawn-statement continues
        count -= 1;
      }
} } }
```

Implementations must define a priority order for atomic updates.

### Risk of deadlocks
Note that mixing non-volatile register writes and atomic updates in the same spawn-statement may lead to deadlocks:

```Verilog
architectural_state { volatile register unsigned<32> counter; }
instructions {
  INCR_COUNTER {
    encoding: 12'd0 :: rs1[4:0] :: 15'd0;
    behavior: counter += X[rs1];
  }
  SPAWN_DEADLOCK {
    encoding: 20'd0 :: rd[4:0] :: 7'd0;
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
would lead to a deadlock situation. It is therefore strongly encouraged to _either_ access non-volatiles registers, _or_ volatile state elements in a spawn-statement.

> Question: Or should be just disallow this situation altogether?

## Further considerations

Multiple spawn-statements may overlap at runtime.
Hence, the implementation must define an arbitration mechanism to access shared resources such as register files or address spaces.

> Question: Can we raise an interrupt/exeception from within the spawn statement?
