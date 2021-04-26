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
| Reserved         | CORE_ID          | Region           | Memory Offset   |
| :-----:          | :-----:          | :-----:          | :-----:         |
| Address[31:23]   | Address[22:13]   | Address[12:11]   | Address[10:0]   |

* Memory Offset:  
11 bit offset to access within the 2kB of D_MEM/I_MEM of each core.
* CR/D_MEM/I_MEM:  
2 bit to determine the request destination.  
2'b00 - I_MEM (instruction memory) - SRAM.  
2'b01 - D_MEM (Data memory)        - SRAM.  
2'b11 - CR    (Control Register)  - Flip-Flop.  

* CORE_ID:  
10 bit unique ID - Each core in the LOTR fabric has a unique ID. We reserve the 10'b00_0000_0000 &  10'b11_1111_1111 ID's for special use.. 

* Reserved:
In our current design, we limit our memory and we won't use the MSB bits to map memory within the LOTR Fabric.  
The MSB Address[31:23] bits must be '0 to access the LOTR local SRAM memories.  
NOTE - We may add in the future the option to access memory outside the fabric - using MMIO on the MSB[31:23] address space.  

*** 
### _**Address Aliasing**_  
Using the reserved CORE_ID we can access the cores local memory with LOAD/STORE with 3 different addresses: 
1. 10'b??_????_???? - LOAD/STORE Using the correct local core ID. (which is stored in of of the CR(Control register)  
2. 10'b00_0000_0000 - LOAD/STORE request with a '0 in the "core ID" - the request will always "match" and access the local memory - D_MEM or CR.  
3. 10'b11_1111_1111 - STORE (not LOAD) request has a '1 "core ID" - the request will "match" and access the local memory +   
the request will be sent to the fabric and will match **all** the other cores on the Fabric.   
when the request returns back to the ring it originated from the request will be "killed".  
this allows to "broadcast" a write data to all the cores in the fabric that originated from a single request.  


Core's point of view - Each core has continuous address space.  
| Region           | from address    | to address      | Description                 |
| :-----:          | :-----:         | :-----:         | :-----:                     |
| I_MEM            | 32'h0000_0000   | 32'h0000_07FF   | 2KB of Instruction Memory   |
| D_MEM            | 32'h0000_0800   | 32'h0000_0FFF   | 2KB of Data Memor           |
| MMIO_CR          | 32'h0000_1000   | 32'hh0000_1FFF  | 4KB of potential CR Space - in practice we will use only 5-10 CR   |
> Having the CORE ID '0 allows the core to access to the D_MEM & CR.
> Please Note - if the CORE LOAD/STORE request comes with the correct CORE_ID the request must match and allows access to the local memory.
> Having the CORE ID '1 on a STORE request will allow the core to access to the D_MEM & CR.
> + this request will be sent to the fabric to access all the other cores local memory.

Fabric point of view - Each core has an ID which the RD/WR request must match to access.  
When a Core send a LOAD/STORE request that the ID dos not match the local core ID (and the ID is no '0) the request will be sent to the Fabric.  
We expect the request to access the core with the matching core ID.  
> In case of a write to address[22:13] (Core ID) is 10'b11_1111_1111 ('1) the write will match and access the Cores local memory and continue to the next core.


***
