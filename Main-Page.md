# Welcome to the riscv-multi-core wiki!
The wiki will contain the documentation for the riscv-multi-core IP.

The 3 Main components:
## Core  
Full Core Wiki: [rv32i/e-Core-Design](https://github.com/amichai-bd/riscv-multi-core/wiki/GPC_4t---rv32i-e-Core-Design)  

Writing in `Systemverilog`- in a "proccess agnostic" way.  
Compliant for Simulation, FPGA , ASIC.  
- 5 stage pipeline Core.  
- 4 HW Threads.   
- supporting the RV32I/E ISA.  
 
## ring controller 
Full ring contr Wiki: [LOTR-Ring-Controller-Fabric-&-Integration](https://github.com/amichai-bd/riscv-multi-core/wiki/LOTR----Ring-Controller,-Fabric-&-Integration.)
Writing in `Systemverilog `- in a "proccess agnostic" way. 
- Move data from cores to the Fabric (Ring) 
- Move data from the Fabric (Ring) to the cores.
- Handelse coherency, starvation, Deadlocks.

## Software Stack 
Writing in C, Compiled using the riscv toolchain using the RV32I/E ISA (instruction set)
- Mainly to support the multithreaded core architecture, move data between cores.  
- Handle Coherency, Deadlocks & Starvations.  

