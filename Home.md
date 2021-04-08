# Welcome to the riscv-multi-core wiki!
The wiki will contain the documentation for the riscv-multi-core IP.

The 3 main components:
## Core  
Core HAS: [rv32i/e-Core-Design](https://github.com/amichai-bd/riscv-multi-core/wiki/HAS--CORE--%7C-GPC_4T)  

Writing in `Systemverilog`- in a "process agnostic" way - Compliant for Simulation, FPGA, ASIC.
- 5 stage pipeline Core.  
- 4 HW Threads.   
- Supporting the RV32I/E ISA.  
- continues Memory for I_MEM, D_MEM and MMIO_CR
 
## ring controller 
ring_ctrl HAS: [LOTR-Ring-Controller-Fabric-&-Integration](https://github.com/amichai-bd/riscv-multi-core/wiki/HAS--RING_CTRL-%7C--name_place_holder)  
Writing in `SystemVerilog `- in a "process agnostic" way. 
- Move data from cores to the Fabric (Ring) 
- Move data from the Fabric (Ring) to the cores.
- Handelse coherency, starvation, Deadlocks.

## Software Stack 
Writing in C, Compiled using the riscv toolchain using the RV32I/E ISA (instruction set)
- Mainly to support the multithreaded core architecture, move data between cores.  
- Handle Coherency, Deadlocks & Starvations.  

