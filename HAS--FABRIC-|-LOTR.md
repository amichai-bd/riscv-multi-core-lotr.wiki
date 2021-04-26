# LOTR - Lord Of The Ring
## General-Description
The LOTR is the 'Fabric' - the "top-level" of the design.  
1. Connects and pairs each 'core' to an 'RC' (ring controller).
2. Instantiates the pair (core&rc) in the fabric and connects all the RC to each other in a ring architecture.

***  
## Main components:
### _**Cores**_  
Each core has 4 threads -> IPC (Instruction Per Cycle) of each thread is 1/4.  
Each core has direct access to its own local 4KB SRAM memories - I_MEM & D_MEM. (Instruction & Data)  
When a Load/Store instruction is targeting a "non-local" memory region (outside the 4k local memory),  
the request will be sent to the RC (ring control) and routed to the relevant memory region.

### _**RC - Ring control**_  
The Ring Controller is the logic that connects the cores to the Fabric.  
Each ring_ctrl has 2 interfaces:
1. Core:    requests & responses can move from/to ring_ctrl buffer to/from the core.  
2. Fabric:  requests & responses can move from/to Fabric to/from ring_ctrl buffer.  


Each request that "belongs" to the core will enter one of the 2 buffers:  
**C2F (Core2Fabric):**
1. RD/WR - request from core to Fabric or
2. RD_RSP - returns the data the CORE RD requested. (Data was read from a different core memory)
**F2C (Fabric2Core) :**  
1. RD/WR - request from Fabric to Core. (that originated in a different core.)
2. RD_RSP - Returns the data the Fabric requested to read.

The RC will arbitrate the requests to the FABRIC.
1. A Ring input request that is not targeting this core
2. C2F RD/WR requests.
3. F2C RD_RSP that wants to return to the origin core RD request.

***  
### The Address Space
Each LOAD/STORE request has a 32-bit address.  
The address may be a "Local" address or a "Pear" address.  

The 32 bit address will be designed   

| Address[31:23]   | Address[22:13]   | Address[12]   | Address[11]   | Address[10:0]   |
| :-----: | :-----:
| imm[31:12]             |  rd[11:7] |  opcode [6:0] |
| imm[31:12]             |  rd[11:7] |  opcode [6:0] |
| :--------------------: | :-: | :-: |


| :--------------------: | :-: | :-: |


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
