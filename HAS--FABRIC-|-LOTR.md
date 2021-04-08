# LOTR - Lord Of The Ring
## General-Description
The LOTR IP that connects cores to a Ring Architecture 'Fabric' using the 'ring ctrl'

***  
## Main components:
### Cores  
From Cores point of view - Each core has continuous address space.  
* MEM[2047:0]    - I_MEM  
* MEM[3839:2048] - D_MEM  
* MEM[4095:3840] - MMIO_CR  

From fabric point of view - Each core is 4KB offset from the previous core.  
* core[0] - [ 4095 : 0]     // 4KB  
* core[1] - [ 8191 : 4096]  // 4KB  
* ..  
* core[N] - [ 4095+4096xN :4096xN]  

### ring_ctrl
The Ring Controller is the logic that connects the cores to the Fabric.  
Each ring_ctrl has 2 interfaces:
1. Core:  
requests & responses can move from ring_ctrl buffer to core.  
requests & responses can move from core to ring_ctrl buffer.  
2. Fabric:  
requests & responses can move from Fabric to ring_ctrl buffer.  
requests & responses can move from  ring_ctrl buffer to Fabric.  
***  




***
