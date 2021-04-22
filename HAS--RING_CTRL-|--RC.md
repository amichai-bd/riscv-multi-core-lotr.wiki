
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

C2F stores core's read commands only, which waits to get responded from the ring.  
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
The interface between the core and the RC is consisted from 4 parts : F2C->core , core->F2C , C2F->core , core->C2F .  
> ABD - try and add new lines for readability (after ":")
> and explain the each interface with a sentence - (F2C->core , core->F2C , C2F->core , core->C2F)
in every cycle, transactions can be sent simultaneously to and from the core. transactions will be sent to the core, if he is available to work . 
Once F2C or C2F are full [fixme] ,they raise a stall signal , which notify the core that they would not be able to receive new transactions from the core. 
> ABD - Spread in newlines - it will help with it being more readable.

The core interface supports transaction that are consisted from valid bit indicator , cmd type bit indicator , bits for address - relevant for both read and write requests , and from data bits for write requests .  
> ABD - Spread in newlines - it will help with it being more readable.
  
  
> ABD - Your table is missing the Opcode of RD_RSP.
> Try to remember what we spoke about the difference from the reference I sent you to the Architecture we want. 
> due to each core can get a rd_req from other cores (which is not supported in the reference I sent you) we need to add the RD_RSP opcode.
> the RD_RSP opcode will compare and look for address match in the C2F buffer.  

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |
| C2F_to_ring_valid| Output | new transaction indication |
| C2F_to_ring_cmd  | Output | Command type -  Read=0 , Write=1 |
| C2F_to_ring_addr[ADDR_WIDTH-1:0] | Output | Request address  |
| C2F_to_ring_data[DATA_WIDTH-1:0] | Output | Write request data |
| C2F_to_ring_stall | Output | Disable the core from sending more commands |
|   |   |   |
| core_to_F2C_valid| Input | new transaction indication |
| core_to_F2C_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_F2C_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_F2C_data[DATA_WIDTH-1:0] | Input | Write request data |
|   |   |   |
| F2C_to_ring_valid| Output | new transaction indication |
| F2C_to_ring_cmd  | Output | Command type -  Read=0 , Write=1 |
| F2C_to_ring_addr[ADDR_WIDTH-1:0] | Output | Request address  |
| F2C_to_ring_data[DATA_WIDTH-1:0] | Output | Write request data |
| F2C_to_ring_stall | Output | Disable the core from sending more commands |

# **Command Execution**

The request will be stored in one from the four entries of the relevant buffer inside the controller pending execution on the ring. 
> ABD - change number of entires to a parameter.  

Requests comes from the core in C2F buffer and requests relevant to the core comes from the ring in F2C buffer.  
> ABD - please re-phrase - not clear what you meant here.  

For write request from core to ring : send request on the ring.  
For write request from ring to core : send request to the core.  
For read request from core to ring : send request on the ring, wait for read response from the ring and send the relevant data to the core.  
For read requests from ring to core : send request to the core wait for read response from the core and send the data on the ring.  
> ABD - please mention how you know a read response belongs to the read request waiting in the buffer.  
> I think we should add s paragraph explaining the buffer and that each buffer can have a "State". (IDLE, WR, RD, RD_SENT, RD_RSP)


# **Ring Interface**
The RC communicates with other RC with the Ring Interface.  
The interface has two parts - The input bus and the output bus.  
the role of the RC is to manage all the transactions that crossing him, according to the command execution rules we mentioned.  

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| ring_input_valid | Input | new transaction indication |
| ring_input_cmd  | Input | Command type -  Read=0 , Write=1 |
| ring_input_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| ring_input_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |
| ring_output_valid | Output | new transaction indication |
| ring_output_cmd  | Output | Command type -  Read=0 , Write=1 |
| ring_output_addr[ADDR_WIDTH-1:0] | Output | Request address  |
| ring_output_data[DATA_WIDTH-1:0] | Output | Write request data |

> ABD - add the RD_RSP Opcode

# **Command Completion**  
Write requests are completed as soon as they are sent on the ring.
Read requests that waits for data are held in the relevant buffer slot, until appropriate data respond with the wanted data from the ring.  
Then the data & accordance address send to the core.
> ABD - Explain how the RD_RSP can match a Pending request in the C2F buffer. using the RD_RSP Opcode && the Address Match.
> I think the buffer should hold another field called "thread_number"  
> - and when the rd_rsp arrives it will send the core: Data[31:0] + Valid Indication + thread_number[1:0] . 
> No need to rsp with the full 32 bit Address.


# **Additional ordering and starvation issues**

1. Request should be sent on the ring in the order they come in from the core.
2. Request from the ring should be execute in the core by the order they come in.  
> ABD - I think there is no "stall" from the core to the RC so each request from RC to CORE will be sent - no need for "ordering"  

3. Requests in the buffer should be commit to the core in the order they were sent.  
> ABD - please re-phrase - not sure what "be commit to the core" is.  

4. If more than one request can return data to the core they should be returned in the order they were sent.
5. The core will not send a second read request to the same address, until it get responded to his first read request.  
> ABD - in our architecture this constraint isn't relevant. - we might have other constraints..  

6. When C2F buffer full, send a stall signal to the core.
7. When the RC gets a transaction that he cannot handle, whether he is not the addressee or its relevant buffer is full, the incoming transaction will be forwarded immediately. 
> ABD - please Re-phrase. "cannot handle" is not the correct term. see check req address offset.  

8. In order to certify progress , and to avoid deadlocks , it is necessary that at least one of every four cycles , would be invalid . [counting or not counting forwarding transactions - fixme] 
> ABD - we will talk more about it. whatever we decide we need to write a will defined and explained paragraph about it.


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

