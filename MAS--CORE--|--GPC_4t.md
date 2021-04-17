# Core Design - RV32I/E  
GPC_4t - General Purpose Compute Unit with 4 physical Threads

## RISC-V Backgound
RISC-V is an open-source base-integer instruction set architecture (ISA) based on established reduced instruction set computer (RISC) principles.It is  a classic RISC architecture rebuilt for modern times. At its heart is an array of 32 registers containing the processor's running state, the data being immediately operated on, and housekeeping information.  RISC-V comes in 32-bit and 64-bit variants, with register size changing to match.
The project began in 2010 at the University of California, Berkeley along with many volunteer contributors not affiliated with the university. It was originally designed to support computer architecture research and education but eventually in nowadays used for industry and many other uses.


## Fantastic4 General Description
Our _Fantastic 4_ Project, named after Marvel Comics superhero team, is an implementation of the RISC-V 32I/E  base integer variants of the RV.
In this design there will be a single core with 4 main threads(Thus the name "Fantastic 4 Threads")
The goal of this project is to study the RISC-V instruction set and then to design and implement a minimal RV32I/E Core that supports all the instructions.
Additional features will be added if time permits. The design will be synthesized, and the the design implemented on a FPGA.

## Supported Instructions
### R-Type
bla bla bla

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |

### I-Type
bla bla bla

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |

### S-Type
bla bla bla

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |

### B-Type
bla bla bla

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |

### U-Type
bla bla bla

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |


### J-Type
bla bla bla

| Signal Name | Direction  | Description |
| :-----: | :-: | :-: |
| core_to_C2F_valid| Input | new transaction indication |
| core_to_C2F_cmd  | Input | Command type -  Read=0 , Write=1 |
| core_to_C2F_addr[ADDR_WIDTH-1:0] | Input | Request address  |
| core_to_C2F_data[DATA_WIDTH-1:0] | Input | Write request data |
|       |      |       |



## Supported Instructions
- Place Holder
- Place Holder

Example:
> Content  
> More content  
> A little More


***
Try this ***
adds line
*** 

![example_pic](https://user-images.githubusercontent.com/81047407/113587502-8a254c80-9637-11eb-9976-b83bd1072347.png)===  
---  

## Core Pipe-Stage
### Q100H:
- content
- more cotent 

### Q101H:
- content
- more content 



