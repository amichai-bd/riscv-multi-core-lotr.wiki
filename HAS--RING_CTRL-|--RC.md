
# Ring Controller

# **General Description**

The Ring Controller (RC) processes and schedules read and write requests between its core and its fabric ring interface.  
The RC has two buffers named FabricToCore(F2C) and CoreToFabric(C2F) - each of them supports up to BUFFER_SIZE configurable parameter transaction requests.  

> BUFFER_SIZE default value is 4 , due to the default number of threads in each core . 
 
Transactions can be:  
From the fabric : 
1. read request (F2C_RD).
2. read response (F2C_RD_RSP).
3. write request (F2C_WR).
4. write broadcast request (F2C_WR_BCAST)

From the core : 
1. read request (C2F_RD).
2. read response (C2F_RD_RSP).
3. write request (C2F_WR).
4. write broadcast request (C2F_WR_BCAST)

F2C stores transactions commands that received from the fabric ring interface to the core. 
each transaction can be "pulled" to the F2C buffer if the address offset is in the core range && the opcode is RD/WR only . 
> Assuming each core has specified range of address. 

C2F **stores** core's read commands, which waits to get responded from the ring.
> C2F can **contain** also read  and write request , that will be in the buffer in case the ring interface output is busy .

The Rd_RSP can be "pulled" to the C2F buffer if the Opcode is RD_RSP && the req Address matches a pending buffer entry req address
when a core thread sends a read request, it waits until that read response arrives.  

> transactions struct : 

> rd transaction struct             : Address,Header,Valid.

> rd response transaction struct    : Data,Address,Header,Valid.

> wr transaction struct             : Data,Address,Header,Valid.

> wr broadcast transaction struct   : Data,Address,Header,Valid.

> Tzahi Shimi -> TBD , consider working with unified command structure , or divide between rd and wr 

  
<img width="1424" alt="gen_disc" src="https://user-images.githubusercontent.com/49812875/114136584-9fd69280-9913-11eb-99e4-028f69734622.png">

# **Core Interface**
The interface between the core and the RC consists from 4 parts :  
F2C->core : input from the F2C .  
C2F->core : input from the C2F .   
core->F2C : output to the F2C .  
core->C2F : output to the C2F .  

in every cycle, transactions can be sent simultaneously to and from the core.
Once F2C or C2F are full [fixme] ,they raise a stall signal , which notify the core that they would not be able to receive new transactions from the core. 
> F2C raises a stall signal when it is full && the core send a new read response request && there is a transaction that the RC must forward from his input to his output.
> C2F raise a stall signal when it is full && the core send a new request. 

The core interface supports transaction that are consisted from valid ,opcode, address and data bits.
  > Tzahi Shimi TBD - decide X 

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | valid transaction indication |
| core_to_C2F_opcode[1:0]  | Input | Command type -  RD=00 , RD_RSP=01 ,WR=10 , WR_BCAST=11 |
| core_to_C2F_threadID[X:0]  | Input | threadID |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |
| C2F_to_core_valid| Output | valid transaction indication |
| C2F_to_core_opcode[1:0]  | Output | Command type -  RD=00 , RD_RSP=01 ,WR=10 , WR_BCAST=11 |
| C2F_to_core_threadID[X:0]  | Output | threadID |
| C2F_to_core_addr[ADDR_WIDTH-1:0] | Output | Request address  |
| C2F_to_core_data[DATA_WIDTH-1:0] | Output | Write request data |
| C2F_to_core_stall | Output | Disable the core from sending more commands |
|   |   |   |
| core_to_F2C_valid| Input | valid transaction indication |
| core_to_F2C_opcode[1:0] | Input | Command type -  CRD=00 , RD_RSP=01 ,WR=10 , WR_BCAST=11  |
| core_to_F2C_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_F2C_data[DATA_WIDTH-1:0] | Input | Write request data |
|   |   |   |
| F2C_to_core_valid| Output | valid transaction indication |
| F2C_to_core_opcode[1:0]  | Output | Command type -  RD=00 , RD_RSP=01 ,WR=10 , WR_BCAST=11 |
| F2C_to_core_addr[ADDR_WIDTH-1:0] | Output | Request address  |
| F2C_to_core_data[DATA_WIDTH-1:0] | Output | Write request data |

# **Command Execution**

The request will be stored in one from the BUFFER_SIZE entries of the relevant buffer inside the controller pending execution on the ring. 
Core requests stored in C2F buffer .
Requests from the ring , that are relevant for the core, stored in F2C .
For write request from core to ring : send request on the ring.  
For write request from ring to core : send request to the core.  
For read request from core to ring  : send request on the ring, wait for read response from the ring and send the relevant data to the core.  
For read request from ring to core  : send request to the core wait for read response from the core and send the data on the ring.
Once the RC gets a read response - it check first if the address matches his address range .if so , it go over the C2F buffer entries , and check for the entry that has the same address . 

> I think we should add s paragraph explaining the buffer and that each buffer can have a "State". (IDLE, WR, RD, RD_SENT, RD_RSP)
> Tzahi Shimi -TBD - we think that paragrahp should be in the MAS . 


# **Ring Interface**
The RC communicates with other RC with the Ring Interface.  
The interface has two parts - The input bus and the output bus.  

| core_to_C2F_opcode[1:0]  | Input | Command type -  RD=00 , RD_RSP=01 ,WR=10 , WR_BCAST=11 |

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| ring_input_valid | Input | valid transaction indication |
| ring_input_opcode[1:0]  | Input | Command type - RD=00 , RD_RSP=01 ,WR=10 , WR_BCAST=11|
| ring_input_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| ring_input_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |
| ring_output_valid | Output | valid transaction indication |
| ring_output_opcode[1:0] | Output | Command type -  RD=00 , RD_RSP=01 ,WR=10 , WR_BCAST=11|
| ring_output_addr[ADDR_WIDTH-1:0] | Output | Request address  |
| ring_output_data[DATA_WIDTH-1:0] | Output | Write request data |

# **Command Completion**  
Write requests are completed as soon as they are sent on the ring.
Read requests that waits for data are held in the relevant buffer slot, until appropriate data response arrived with the wanted data .  
Then the data & accordance address & threadID send to the core ,in order to get the new data and to wake up the waiting thread.

> No need to rsp with the full 32 bit Address. Tzahi Shimi - we didnt understand the intention of that 


# **Additional ordering and starvation issues**

1. Request should be sent on the ring in the order they come in from the core.
2. Request from the ring should be execute in the core by the order they come in.  
> ABD - I think there is no "stall" from the core to the RC so each request from RC to CORE will be sent - no need for "ordering"  
> Tzahi Shimi to ABS - we assume that the core takes time to operate a command, therefore we need a buffer , and if the buffer is full we send the request in another cycle in the ring .
3. Pending read requests in the C2F buffer , would be commit immediately when a matching read response getting received .
> No need for re order - because it keeps only read commands  .
4. Pending request in F2C buffer , should be commit in the order they were sent.  
5. If more than one request can return data to the core they should be returned in the order they were sent.
6. The core thread will not send any request , until it get responded to his first read request.  
7. When C2F buffer full, send a stall signal to the core.
8. When the RC gets a transaction that it cannot handle, whether it is not the addressee or its relevant buffer is full, the incoming transaction will be forwarded immediately. 
> ABD - please Re-phrase. "cannot handle" is not the correct term. see check req address offset.  
> יצאנו כאן מנקודת הנחה שהקונטרולר שלנו מחזיק באפר פאבריק_לקור בשביל להחזיק בבטן בקשות שהקור לא יכול לבצע באותו רגע ., לכן אם הבאפר הזה מתמלא ומגיעה בקשה ששייכת לקור , נעביר אותה עוד סיבוב .  וזה מה שהתכוונו בסעיף 8 כאן . 

9. In order to certify progress , and to avoid deadlocks , it is necessary that at least one of every four cycles , would be invalid . [counting or not counting forwarding transactions - TBD] 
> ABD - we will talk more about it. whatever we decide we need to write a well defined and explained paragraph about it.


# **General interface signals**

The ring controller operates by unified external synchronized clock that all the controllers units gets in the same time.
the controller also receives a synchronous(FIXME) reset signal used to clear any requests in both of the buffers when the system powered up.

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| CLK | Input | unified external synchronized clock signal |
| reset  | Input | synchronous reset signal |


# **Integration requirements**

The ring controller is required to expose the number of request slots in F2C and C2F to its top level module.

| parameter | Default value  | comment |
| :-----: | :-: | :-: |
| C2F_buffer_size | 4 X (size_of_request+size_of_response) | number of slots >= 4 and power of 2 |
| F2C_buffer_size | 4 X (size_of_request+size_of_response) | number of slots >= 4 and power of 2 |

