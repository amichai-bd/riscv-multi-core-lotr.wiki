# Core Design - RV32I/E  
GPC_4t - General Purpose Compute Unit with 4 physical Threads

## RISC-V Backgound
RISC-V is an open-source base-integer instruction set architecture (ISA) based on established reduced instruction set computer (RISC) principles. It is a classic RISC architecture rebuilt for modern times. At its heart is an array of 32 registers containing the processor's running state, the data being immediately operated on, and housekeeping information.  RISC-V comes in 32-bit and 64-bit variants, with register size changing to match.
The project began in 2010 at the University of California, Berkeley along with many volunteer contributors not affiliated with the university. It was originally designed to support computer architecture research and education but eventually in nowadays used for industry and many other uses.


## Fantastic4 General Description
Our _Fantastic 4_ Project, named after Marvel Comics superhero team, is an implementation of the RISC-V 32I/E  base integer variants of the RV.
In this design, there will be a single core with 4 main threads(Thus the name "Fantastic 4 Threads")
The goal of this project is to study the RISC-V instruction set and then to design and implement a minimal RV32I/E Core that supports all the instructions.
Additional features will be added if time permits. The design will be synthesized, and the design implemented on an FPGA.

## Supported Instructions
> ABD - add a short explanation on the different RISCV variation (m/a/d)

### R-Type

| funct7 [31:25] |  rs2 [24:20] |  rs1[19:15] |  funct3[14:12] |  opcode [6:0] |
| :-----: | :-: | :-: | :-: | :-: |

| instruction Name |  Description |
| :-----: | :-: |
| ADD | performs addition of rs1 and rs2 |
| SUB |  performs the subtraction of rs2 from rs1 |
| SSL | perform logical left shift on the value in rs1 by the amount held in the lower 5 bits of rs2.|
| SRL | perform logical right shift on the value in rs1 by the amount held in the lower 5 bits of rs2.|
| SRA | perform arithmetic right shift on the value in rs1 by the amount held in the lower 5 bits of rs2.|
| SLT | signed compares respectively, writing 1 to rd if rs1 < rs2, 0 otherwise |
| SLTU | unsigned compares respectively, writing 1 to rd if rs1 < rs2, 0 otherwise |
| XOR |  perform bitwise "Xor" operation|
| OR |  perform bitwise "Or" operation|
| AND |  perform bitwise "And" operation|


### I-Type

| imm[31:20] |  rs1[19:15] |  funct3[14:12] |  opcode [6:0] |
| :----------------: | :-: | :-: | :-: |

| instruction Name |  Description |
| :-----: | :-: |
| ADDI | performs addition of rs1 and immediate |
| SLTI | places the value 1 in register rd if register rs1 is less than the immediate |
| SLTIU | places the value 1 in register rd if register rs1 is less than the unsigned immediate |
| XORI | perform bitwise "Xor" operation of rs1 and immediate|
| ORI | perform bitwise "Or" operation of rs1 and immediate|
| ADNI | perform bitwise "And" operation of rs1 and immediate |
| JALR | jumps to the address stored in rs1 and store the address of the instruction following the jump in rd |
| LB | loads a 8-bit value from memory into rd|
| LH | loads a 16-bit value from memory into rd |
| LW | loads a 32-bit value from memory into rd |
| LBU | loads a 8-bit value from memory but then zero extends to 32-bits before storing in rd |
| LHU | loads a 16-bit value from memory but then zero extends to 32-bits before storing in rd |

### S-Type

| imm[31:25] |   rs2[24:20] | rs1[19:15] |  funct3[14:12] |  imm[11:7] |  opcode [6:0] |
| :------: | :-: | :-: | :-: | :-: | :-: |

| instruction Name |  Description |
| :-----: | :-: |
| SB | Input |
| SH | Input |
| SW | Input |


### B-Type

| imm[31:25] |   rs2[24:20] | rs1[19:15] |  funct3[14:12] |  imm[11:7] |  opcode [6:0] |
| :------: | :-: | :-: | :-: | :-: | :-: |

| instruction Name |  Description |
| :-----: | :-: |
| BEQ | Input |
| BNE | Input |
| BLT | Input |
| BGE | Input |
| BLTU | Input |
| BGEU | Input |


### U-Type

| imm[31:12]             |  rd[11:7] |  opcode [6:0] |
| :--------------------: | :-: | :-: |

| instruction Name |  Description |
| :-----: | :-: |
| LUI | Input |
| AUIPC | Input |


### J-Type

| imm[31:12]             |  rd[11:7] |  opcode [6:0] |
| :--------------------: | :-: | :-: |

| instruction Name |  Description |
| :-----: | :-: |
| JAL | Input |



## MAS Design schematics
- Place Holder
- Place Holder

Example:
> Content  
> More content  
> A little More


***
Try this ***
adds line
*** 

![example_pic](https://user-images.githubusercontent.com/81047407/113587502-8a254c80-9637-11eb-9976-b83bd1072347.png)===  
---  

## Core Pipe-Stage
### Q100H:
First pipe stage. Represent the RISC-V "FETCH" stage. 

### Q101H:
- content
- more content 

### Q102H:
- content
- more content 

### Q103H:
- content
- more content 

### Q104H:
- content
- more content 


