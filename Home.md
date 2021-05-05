# Welcome to the riscv-multi-core wiki!
The wiki will contain the documentation for the riscv-multi-core-lotr IP.

The 4 main components: GPC_4T , RC , LOTR , SW-Stack

## GPC_4T - Core + Memory  
Core HAS:  TODO - Add link  
Writing in `Systemverilog`- in a "process agnostic" way - Compliant for Simulation, FPGA, ASIC.
- 5 stage pipeline Core.  
- 4 HW Threads.   
- Supporting the RV32I/E ISA.  
- continues Memory for I_MEM, D_MEM and MMIO_CR
 
## RC - ring controller Rout and Arbitrate requests  
ring_ctrl HAS: TODO - Add link  
Writing in `SystemVerilog `- in a "process agnostic" way. 
- Move data from cores to the Fabric (Ring) 
- Move data from the Fabric (Ring) to the cores.
- Handelse coherency, starvation, Deadlocks.

## LOTR - Lord-Of-The-Ring  - Fabric (integration model)
LOTR HAS: TODO - Add link  
![image](https://user-images.githubusercontent.com/81047407/117139027-6b3fe480-adb4-11eb-9e2f-6c64a921c99a.png)

## Software Stack 
Writing in C, Compiled using the riscv toolchain using the RV32I/E ISA (instruction set)
- Mainly to support the multithreaded core architecture, move data between cores.  
- Handle Coherency, Deadlocks & Starvations.  

