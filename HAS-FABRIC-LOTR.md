# LOTR - Lord Of The Ring
## General-Description
The LOTR is the 'Fabric' - the "top-level" of the design.  
1. Connects and pairs each 'core' to an 'RC' (ring controller) - LOTR_TILE
2. Instantiates the LOTR_TILE (core&rc) in the fabric and connects all the TILE RC to each other in a ring architecture.

***  
## Main components:  
![image](https://user-images.githubusercontent.com/81047407/117189632-179abe80-ade7-11eb-9919-f43245389e73.png)  


### _**GPC_4T - Cores**_  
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

![image](https://user-images.githubusercontent.com/81047407/117189342-c5599d80-ade6-11eb-90e5-b0ee1b3ccbfe.png)

***
## The Address Space
Each LOAD/STORE request has a 32-bit address.  
The address may be a "Local" address or a "Pear" address.  

The 32-bit address will be designed   
| Reserved         | CORE_ID          | Region           | Memory Offset   |
| :-----:          | :-----:          | :-----:          | :-----:         |
| Address[31:24]   | Address[23:16]   | Address[15:14]   | Address[13:0]   |

* Memory Offset:  
Address[13:0] - 14 bit offset to access up to 16KB of D_MEM/I_MEM of each core. (32 KB = 16KB D_MEM + 16KB I_MEM)
In case we want as many cores as possible we might want to use 4KB of memory. (2KB Data + 2KB Instruction)
* CR/D_MEM/I_MEM:  
Address[15:14] - 2 bit to determine the request destination.  
2'b00 - I_MEM (instruction memory) - SRAM.  
2'b01 - D_MEM (Data memory)        - SRAM.  
2'b11 - CR    (Control Register)  - Flip-Flop.  

* CORE_ID:  
Address[22:16] - 8 bit unique ID - Each core in the LOTR fabric has a unique ID.  
We reserve the 8'b0000_0000 &  8'b1111_1111 ID's for special use.

* Reserved:
In our current design, we limit our memory and we won't use the MSB bits to map memory within the LOTR Fabric.  
The MSB Address[31:23] bits must be '0 to access the LOTR local SRAM memories.  
NOTE - We may add in the future the option to access memory outside the fabric - using MMIO on the MSB[31:23] address space.  

*** 
## _**Address Aliasing**_  
Using the reserved CORE_ID we can access the cores local memory with LOAD/STORE with 3 different addresses: 
1. 8'b????_???? - LOAD/STORE Using the correct local core ID. (which is stored in the CR(Control Register)  
2. 8'b0000_0000 - LOAD/STORE request with a '0 in the "core ID" - the request will always "match" and access the local memory - D_MEM or CR.  
3. 8'b1111_1111 - STORE (not LOAD) request has a '1 "core ID" - the request will "match" and access the local memory +   
the request will be sent to the fabric and will match **all** the other cores on the Fabric.   
when the request returns back to the ring it originated from the request will be "killed".  
this allows to "broadcast" a write data to all the cores in the fabric that originated from a single request.  


## Core's point of view - Each core has continuous address space.  
| Region           | from address    | to address      | Description                 |
| :-----:          | :-----:         | :-----:         | :-----:                     |
| I_MEM            | 32'h0000_0000   | 32'h0000_3FFF   | 16KB of Instruction Memory  |
| D_MEM            | 32'h0000_4000   | 32'h0000_7FFF   | 16KB of Data Memor          |
| MMIO_CR          | 32'h0000_C000   | 32'h0000_FFFF   | 16KB of potential CR Space - in practice we will use only 5-10 CR   |

> NOTE:  
> The region of the request can be detected using bits address[15:14].  
> address[15:14] == 2'b00 - I_MEM  
> address[15:14] == 2'b01 - D_MEM  
> address[15:14] == 2'b11 - MMIO_CR  
  
> A requests with core ID = 0 (address[22:16] == 8'b0) will allows the core to access the D_MEM & CR.
> If the CORE LOAD/STORE request comes with the *correct* CORE_ID (address[22:16] == 8'b<core_id>),
> the request must match and allows access to the local memory.
> Having the CORE ID = '1 (address[22:16] == 8'b1111_1111) on a STORE request will allow the core to access to the D_MEM & CR.
> + this request will be sent to the fabric to access all the other cores local memory.
> CORE ID = '1 with a LOAD request will return only the Local memory and will NOT be send to fabric.

## Fabric point of view - Each core has an ID which the RD/WR request must match to access.  
When a Core sends a LOAD/STORE request that the ID does not match the local core ID (and the ID is not '0) the request will be sent to the Fabric.  
In case of a LOAD - the thread will stall until we get the data response.
incase of write - the thread will continue regularly.
> due to the "forward progress" of the "STORE" (writes) in the fabric, different requests LOAD/STORE (Read/writes) will never "pass" the "STORE" and Execution order will be maintained  
> due to stalling a thread that sent a LOAD (Read), no other LOAD/STORE (reads/write) will be sent from the thread -> Execution order will be maintained

A request will access a core on the fabric when the core ID matches (address[22:16] == 8'b<core_id>).  
> In case of a write matches '1 (address[22:13] == 8'b1111_1111), the write will match and access the Cores local memory and continue to the next core.  
> Once the request will find its originator the WR request will be terminated.  


***
