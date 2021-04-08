



# Ring Controller

**General Description**

The Ring Controller process and schedule read and write requests between its core and its fabric ring interface .
The RC have two buffers named F2C and C2F - each of them support up to four transactions requests .
Transactions can be - read request from the ring interface , read response , write request.
F2C stores transactions commands that received from the fabric ring interface to the core .
C2F stores core's read commands only, that waits to get responded from the ring . 
when the core sends a read response ,it waits until the read response .

![pic](https://ibb.co/syhct9Z)

**Core Interface**
The interface between the core and the RC is consisted from 4 parts : F2C->core , core->F2C , C2F->core , core->C2F .
in every cycle, transactions can be sent simultaneously to and from the core.
Once F2C or C2F are full ,they raises a stall signal , which notify the core that they would not be able to receive new transactions from the core. 

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |
| C2F_to_ring_valid| Input | new transaction indication |
| C2F_to_ring_cmd  | Input | Command type -  Read=0 , Write=1 |
| C2F_to_ring_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| C2F_to_ring_data[DATA_WIDTH-1:0] | Input | Write request data |
| C2F_to_ring_stall | Input | Disable the core from sending more commands |
|   |   |   |
| core_to_F2C_valid| Input | new transaction indication |
| core_to_F2C_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_F2C_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_F2C_data[DATA_WIDTH-1:0] | Input | Write request data |
|   |   |   |
| F2C_to_ring_valid| Input | new transaction indication |
| F2C_to_ring_cmd  | Input | Command type -  Read=0 , Write=1 |
| F2C_to_ring_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| F2C_to_ring_data[DATA_WIDTH-1:0] | Input | Write request data |
| F2C_to_ring_stall | Input | Disable the core from sending more commands |

**Command Execution**

**Ring Interface **

**Command Completion**

**Additional ordering and starvation issues **

**System memory coherency**

**General interface signals **

**Integration requirements **

