# 20-Bit Mini Computer in Logisim

A small computer built from digital logic in Logisim. It demonstrates how a CPU fetches a 20-bit instruction from RAM, decodes its opcode, and moves data between registers, memory, and the arithmetic and logic circuits to execute it.

## Architecture

| Component | Role |
| --- | --- |
| RAM | Stores 32 words of 20 bits each. Programs and data share this memory. |
| Program Counter (PC) | Holds the 5-bit address of the next instruction. |
| Memory Address Register (MAR) | Holds the 5-bit RAM address being accessed. |
| Memory Buffer Register (MBR) | Holds a 20-bit word read from or written to RAM. |
| Instruction Register (IR) | Holds the 4-bit opcode for the control unit. |
| Accumulator (AC) | Holds a 20-bit operand or result. |
| Control unit | Decodes the opcode and sequences the register, memory, and datapath operations. |
| Arithmetic and logic circuits | Include a 20-bit ALU, carry-lookahead adder/subtractor, and separate XOR, NOR, shift, and complement circuits. |

The project also contains a **Booth multiplier** subcircuit for exploring signed multiplication separately. The instruction legend in `MINI COMP` lists the 13 CPU opcodes below.

## Instruction set

The **four most significant bits** hold the opcode. For address-based instructions, the **five least significant bits** select one of the 32 RAM words. For example, `0x10005` encodes `ADD` with RAM address `0x05`.

| Opcode | Mnemonic | Operation |
| --- | --- | --- |
| `0000` | `AND` | Bitwise AND with a memory operand |
| `0001` | `ADD` | Add a memory operand to the accumulator |
| `0010` | `STO` | Store the accumulator in memory |
| `0011` | `ISZ` | Increment a memory word and skip the next instruction if the result is zero |
| `0100` | `BSB` | Branch to a subroutine |
| `0101` | `BUN` | Branch unconditionally |
| `0110` | `HLT` | Halt execution |
| `0111` | `LOAD` | Load a word from memory |
| `1000` | `SHR` | Shift the accumulator right |
| `1001` | `XOR` | Perform bitwise exclusive OR |
| `1010` | `SPA` | Skip the next instruction based on the accumulator's sign |
| `1011` | `NOR` | Perform bitwise NOR |
| `1100` | `CME` | Complement the accumulator bits |

## Run the simulation

1. Install [Logisim 2.7.1](https://www.cburch.com/logisim/download.html), the version used to save the circuit.
2. Clone the repository or download its ZIP from GitHub.

   ```bash
   git clone https://github.com/nijhum682/20-bit-mini-computer.git
   ```

3. Open [2207111 Alu with Booth's multiplier.circ](2207111%20Alu%20with%20Booth%27s%20multiplier.circ) in Logisim and select **MINI COMP** in the project explorer.
4. Leave automatic ticks disabled while setting up the test. Use the **Poke Tool** to operate the `reset` input, then enter your program and data words in RAM.
5. Use **Simulate → Tick Once** to trace a program at clock-tick granularity. Watch the PC and MAR to follow memory accesses, the MBR and IR to see what is fetched and decoded, and the AC to observe results. One instruction can take several ticks.
6. To advance the clock continuously, use **Simulate → Ticks Enabled** and set a readable **Tick Frequency**.

For more on stepping the clock, see the [Logisim Simulate menu guide](https://www.cburch.com/logisim/docs/2.7/en/html/guide/menu/simulate.html).

## Author

Munem Shahriar Nijhum · CSE, Khulna University of Engineering & Technology (KUET)
