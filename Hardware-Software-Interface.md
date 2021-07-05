In this page the interface between hardware and software will be defined.

# Reset state
Program counter (PC) points to address 0 (base of I_MEM). The rest of the core state is undefined (including D_MEM, registers and pipeline).

> TODO: at reset only one thread should be running (otherwise initialization becomes impossible or very difficult at the very least)

# Memory access
Unless otherwise specified, the core works in little endian. Addresses must be aligned to 32 bits. A misaligned access throws an exception.

Access out of accessible memory behavior TBD.
> TODO: exception, abort (writes ignored, reads constant)

# Privilege levels

Currently the core runs in M-mode. Other privilege levels are not supported.

# Exceptions

Exception codes are found in privileged spec section 3.1.16 (table 3.6).

> TODO: copy-paste table?

## Custom exceptions

> TODO: custom exceptions are supported in standard (see table). If needed, they will be documented in the table below:

| Code | Name | Description |
| --- | --- | --- |
| | | |

# Core CR interface
List of CRs per core, accessed via offset in region type CR/SR per core.

Access types:
* `RO` - read only
* `WO` - write only
* `RW` - read/write

Bits that are not defined are reserved and must be zero.

Invalid access (e.g. write to read-only, access non-existent CR, invalid bits) behavior TBD.

> TODO: exception, abort (read constant, write ignored). Drill deeper into details? (e.g. non-existent CR vs. reserved bit set)

| Offset                | Name                      |Type| Description                                                    | Structure  | Comments  |
| ---                   | ---                       | -- | ---                                                            | ---        | ---       |
| `0`                   | WHO_AM_I                  | RO | Current threads {agent ID,thread ID)                           | `[15:0]`   |           |
| `4`                   | MY_THREAD_ID              | RO | Current threads thread ID                                      | `[1:0]`    | The thread id value will be acording to the thread doing the load(RD)|
| `8`                   | MY_AGENT_ID               | RO | Current threads agent ID                                       | `[7:0]`    |           |
| `C`                   | MY_STACK_BASE_OFFSET      | RO | Threads Base offset SP  `THREAD\<i\>_STACK_BASE_OFFSET`        | `[15:0]`   |           |
| `10`                  | MY_TLS_BASE_OFFSET        | RO | Threads Local Storage   `THREAD\<i\>_TLS_BASE_OFFSET` (Heap)   | `[15:0]`   |   chunk of data for thread-local runtime data (e.g. heap          |
| `14`                  | MY_SHARED_BASE_OFFSET     | RO | D_MEM shared Data region                                       | `[15:0]`   |           |
| `18`                  | I_MEM_MSB                 | RO | Number of bits required to Instruction Memory                  | `[7:0] MEMORY_OFFSET_BITS`    | `MEMORY_OFFSET_BITS` indicates the number of bits in D_MEM/I_MEM offset          |
| `20`                  | D_MEM_MSB                 | RO | Number of bits required for Data Memory                        | `[7:0] MEMORY_OFFSET_BITS`    | `MEMORY_OFFSET_BITS` indicates the number of bits in D_MEM/I_MEM offset          |
| `24`                  | SUPPORTED_ARCH      | RO | what RISCV extensions are supported                        | `[7:0]`    |  FIXME - assign bit to extension   |
|`110` `114` `118` `11c`| THREAD\<i\>_STATUS        | RO | Freeze,Running,Reset,Exception,Stall(LoadFromFarMem)           | `[7:0]`    | 0=Freeze, 1=Running, 2=Reset, 3=Freeze&Reset, 4=Freeze&Exception, 5=Running&Exception 6=Stall(LoadFromFarMem)    |
|`120` `124` `128` `12c`| THREAD\<i\>_EXCEPTION_CODE| RO | see Exception code Table                                       | `[31:0]`   | Each bit will be a Exception event - in case the exception event is non-distructive multiple Exception may be set|
|`130` `134` `138` `13c`| THREAD\<i\>_PC            | RO | PC of thread `i`                                               | `[31:0]`   |           |
|`140` `144` `148` `14c`| THREAD\<i\>_PC_RST        | RW | When set the Thread PC will be reset to '0                     | `[0]`      |           |
|`150` `154` `158` `15c`| THREAD\<i\>_PC_EN         | RW | When set the Thread PC Can "run". HW Exception may set PC_EN=0 | `[0]`      |           |
|`160` `164` `168` `16c`| THREAD\<i\>_DFD_REG_ID    | RW | Number of register to read from thread `i`                     | `[4:0]`    | Reading register value is only possible if Thread\<i\> is in some freeze State |
|`170` `174` `178` `17c`| THREAD\<i\>_DFD_REG_DATA  | RO | Value of register `THREAD<i>_REG_ID`                           | `[31:0]`   | If Thread\<i\> is not in some Freeze State the value is garbage|
|`180` `184` `188` `18c`| THREAD\<i\>_STACK_BASE_OFFSET | RW | The base Stack pointer Offset for Thread `i`               | `[15:0]`   |  |
|`190` `194` `198` `19c`| THREAD\<i\>_TLS_BASE_OFFSET   | RW | The base Stack pointer Offset for Thread `i`               | `[15:0]`   |  |
|`200` `204` `208` `20c` | SCRATCHPAD\<i\> | RW | Scratchpad registers for software. Set to zero on reset | `[31:0]` | |




