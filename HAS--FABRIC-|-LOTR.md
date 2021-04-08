# LOTR - Lord Of The Ring
## General-Description
The LOTR IP that connects the 'cores' to the 'Ring' Fabric using the 'ring_ctrl'

***  
## Main components:
_**Cores**_  
Each core has 4 threads -> IPC (Instruction Per Cycle) of each thread is 1/4.  
Each core has direct access to its own SRAM memory - I_MEM & D_MEM.  

_**ring_ctrl**_  
The Ring Controller is the logic that connects the cores to the Fabric.  
Each ring_ctrl has 2 interfaces:
1. Core:    requests & responses can move from/to ring_ctrl buffer to/from core.  
2. Fabric:  requests & responses can move from/to Fabric to/from ring_ctrl buffer.  
 
***  


### Address Spacing  
From Cores point of view - Each core has continuous address space.  
* MEM[2047:0]    - I_MEM  
* MEM[3839:2048] - D_MEM  
* MEM[4095:3840] - MMIO_CR  

From fabric point of view - Each core is 4KB offset from the previous core.  
* core[0] - [ 4095 : 0]     // 4KB  
* core[1] - [ 8191 : 4096]  // 4KB  
* ..  
* core[N] - [ 4095+4096xN :4096xN]  


***
