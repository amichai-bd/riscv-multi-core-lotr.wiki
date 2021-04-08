# Ring Controller

**General Description**
The Ring Controller process and schedule read and write requests between its core and its fabric ring interface .
The RC have two buffers named F2C and C2F - each of them support up to four transactions requests .
Transactions can be - read request from the ring interface , read response , write request.
F2C stores transactions commands that received from the fabric ring interface to the core .
C2F stores transactions commands , that received from the core to the fabric . 
when the core sends a read response ,it waits until the read response .

![pic](https://ibb.co/syhct9Z)

**Core Interface**
The interface between the core and the RC is consisted from 4 parts : F2C->core , core->F2C , C2F->core , core->C2F . 

each transcation will be sent only in its relavent port as described 
 Number	DS	Attributes 
84,434	Original	Males
10,478	Original	Males , Eyeglasses
118,165	Original	Females
2,718	Original	Females , Eyeglasses
158,045	Balanced	Males
11,596	Balanced	Males , Eyeglasses
147,712	Balanced 	Females
4,889	Balanced	Females , Eyeglasses


**Command Execution**

**Ring Interface **

**Command Completion**

**Additional ordering and starvation issues **

**System memory coherency**

**General interface signals **

**Integration requirements **

***
Try this ***
adds line
*** 

![example_pic](https://user-images.githubusercontent.com/81047407/113587502-8a254c80-9637-11eb-9976-b83bd1072347.png)===  
---  


***
