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

| Offset            | Name                    |Type| Description                                                     | Structure  | Comments  |
| ---               | ---                     | -- | ---                                                             | ---        | ---       |
| `0`               | ADDRESS_BITS            | RO | Number of bits required to address entities                     | `[7:0] MEMORY_OFFSET_BITS`    | `MEMORY_OFFSET_BITS` indicates the number of bits in D_MEM/I_MEM offset          |
| `4`               | MY_THREAD_ID            | RO | Current thread's thread ID                                      | `[1:0]`    | The thread id value will be acording to the thread doing the load(RD)|
| `8`               | MY_AGENT_ID             | RO | Current thread's agent ID                                       | `[7:0]`    |           |
| `c`               | SUPPORTED_ARCH          | RO | Reports which architecture extensions are supported by the core | `[31:0]`   | There should be a bit for each official extension (e.g. Zicsr, M, A). Open: how to report the base architecture (32/64/128 I/E)? |
|`10` `14` `18` `1c`| THREAD\<i\>_STATUS      | RO | Freeze,Running,Reset,Exception,Stall(LoadFromFarMem)            | `[7:0]`    | 0=Freeze, 1=Running, 2=Reset, 3=Freeze&Reset, 4=Freeze&Exception, 5=Running&Exception 6=Stall(LoadFromFarMem)          |
|`20` `24` `28` `2c`| THREAD\<i\>_EXCEPTION_CODE | RO | see Exception code Table                                     | `[31:0]`   | Each bit will be a Exception event - in case the exception event is non-distructive multiple Exception may be set|
|`30` `34` `38` `3c`| THREAD\<i\>_PC          | RO | PC of thread `i`                                                | `[31:0]`   |           |
|`40` `44` `48` `4c`| THREAD\<i\>_PC_RST      | RW | When set the Thread PC will be reset to '0                      | `[0]`      |           |
|`50` `54` `58` `5c`| THREAD\<i\>_PC_EN       | RW | When set the Thread PC Can "run". HW Exception may set PC_EN=0  | `[0]`      |           |
|`60` `64` `68` `6c`| THREAD\<i\>_DFD_REG_ID  | RW | Number of register to read from thread `i`                      | `[4:0]`    | Reading register value is only possible if Thread\<i\> is in some freeze State |
|`70` `74` `78` `7c`| THREAD\<i\>_DFD_REG_DATA| RO | Value of register `THREAD<i>_REG_ID.reg`                        | `[31:0]`   | If Thread\<i\> is not in some Freeze State the value is garbage|



