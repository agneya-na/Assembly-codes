# 8085 Assembly Programs

![Assembly](https://img.shields.io/badge/language-8085%20assembly-6e4c13)
![Processor](https://img.shields.io/badge/processor-Intel%208085-0071c5)
![Level](https://img.shields.io/badge/level-beginner-43a047)

Short Intel 8085 programs written while learning microprocessors as part of my coursework. Each one loads its inputs directly, does one job, and stores the result in memory.

**Jump to:** [Programs](#programs) · [Walkthroughs](#walkthroughs) · [Before you assemble](#before-you-assemble) · [Run a program](#run-a-program) · [Instruction cheat sheet](#instruction-cheat-sheet)

## Programs

| Program | Inputs | Result stored at |
|---|---|---|
| [`add2_8bit_num.asm`](add2_8bit_num.asm): add two 8-bit numbers with carry | FFH, FFH | 2050H (sum), 2051H (carry) |
| [`add2_16bit_num.asm`](add2_16bit_num.asm): add two 16-bit numbers | 2A75H, B42FH | 2050H (low), 2051H (high) |
| [`sub2_8bit_num.asm`](sub2_8bit_num.asm): subtract two 8-bit numbers | 08H, 06H | 2050H |
| [`FIbonacci.asm`](FIbonacci.asm): first 10 Fibonacci terms | count in C | 8050H to 8059H |

## Walkthroughs

Try to work out the answer before opening each one.

<details>
<summary><b>FFH + FFH: what ends up in memory?</b></summary>

<br>

FFH + FFH = 1FEH. The low byte goes in A and the carry is counted in C.

| Address | Value |
|---|---|
| 2050H | FEH |
| 2051H | 01H |

</details>

<details>
<summary><b>2A75H + B42FH: how does an 8-bit ALU add 16-bit numbers?</b></summary>

<br>

One byte at a time. `ADD E` adds the low bytes, then `ADC D` adds the high bytes plus any carry. The result is DEA4H, and `SHLD` stores L first.

| Address | Value |
|---|---|
| 2050H | A4H |
| 2051H | DEH |

</details>

<details>
<summary><b>Fibonacci: which values are stored?</b></summary>

<br>

The program writes 0 and 1, then loops 8 times, keeping the last two terms in D and E.

| Address | 8050 | 8051 | 8052 | 8053 | 8054 | 8055 | 8056 | 8057 | 8058 | 8059 |
|---|---|---|---|---|---|---|---|---|---|---|
| Hex | 00 | 01 | 01 | 02 | 03 | 05 | 08 | 0D | 15 | 22 |
| Decimal | 0 | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 |

```mermaid
flowchart TD
    A[Store 0 and 1] --> B[A = D + E]
    B --> C[Store A, move to next address]
    C --> D[D = E, E = A]
    D --> E{C = C - 1. Zero?}
    E -- No --> B
    E -- Yes --> F[HLT]
```

</details>

## Before you assemble

Three programs need a small edit to give the results above:

| File | Edit |
|---|---|
| `FIbonacci.asm` | Add the label `NEXT:` in front of the first `MOV A, D` |
| `add2_8bit_num.asm` | Add the label `NO_CARRY:` in front of `STA 2050H` |
| `sub2_8bit_num.asm` | Change `ADD B` to `SUB B`; the result is then 02H |

Many assemblers also want a leading zero when a hex number starts with a letter (`0FFH`, `0B4H`) and use `;` for comments instead of `//`.

## Run a program

1. Clone the repo:

   ```bash
   git clone https://github.com/agneya-na/Assembly-codes.git
   ```

2. Open a file in any 8085 simulator, or enter the opcodes on a trainer kit.
3. Assemble, run until `HLT`, then inspect the addresses in the table.

## Instruction cheat sheet

<details>
<summary><b>Instructions used in this repo</b></summary>

<br>

| Instruction | What it does |
|---|---|
| `MVI r, d8` | Load an 8-bit value into a register |
| `LXI H, d16` | Load a 16-bit value into HL |
| `MOV a, b` | Copy b into a (`M` means the memory byte at HL) |
| `ADD r` | A = A + r |
| `ADC r` | A = A + r + carry |
| `INR r` / `DCR r` | Add or subtract 1 |
| `INX H` | HL = HL + 1 |
| `STA addr` | Store A at an address |
| `SHLD addr` | Store L at addr and H at addr + 1 |
| `JNC` / `JNZ` | Jump if there is no carry / if the result is not zero |
| `HLT` | Stop |

</details>

## Author

**Vansh Kasera** · [@agneya-na](https://github.com/agneya-na)
