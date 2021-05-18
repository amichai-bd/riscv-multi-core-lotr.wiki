In this page the interface between hardware and software will be defined.

# Reset state
> TODO: are registers initialized on reset?

Program counter (PC) points to address 0 (base of I_MEM).
> TODO: verify that

> TODO: state of D_MEM?

# Memory access
Unless otherwise specified, the core works in little endian. Addresses must be aligned to 32 bits. A misaligned access throws an exception.

Access out of accessible memory behavior TBD.
> TODO: exception, abort (writes ignored, reads constant)

# Exceptions

> TODO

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

| Offset | Name | Access type | Description | Structure | Comments |
| --- | --- | --- | --- | --- | --- |
| `0` | ADDRESS_BITS | RO | Number of bits required to address entities | `MEMORY_OFFSET_BITS[7:0]` | |
| `4` | MY_THREAD_ID | RO | Current thread's thread ID | `THREAD_ID[1:0]` | |
| `8` | MY_AGENT_ID | RO | Current thread's agent ID | `AGENT_ID[7:0]` | |
| `c` | SUPPORTED_ARCH | RO | Reports which architecture extensions are supported by the core | | There should be a bit for each official extension (e.g. Zicsr, M, A). Open: how to report the base architecture (32/64/128 I/E)? |
| | THREADi_CTL | RW | Sends control commands to thread `i` | TBD | `i=0...3`. Control commands may include: reset PC, freeze, resume, behavior in case of exception |
| | THREADi_STATUS | RO | Status of thread `i` | TBD | |
| | THREADi_EXCEPTION_CODE | RO | Exception code of thread `i` | TBD | |
| | THREADi_PC | RO | PC of thread `i` | | |
| | THREADi_REG_ID | RW | Number of register to read from thread `i` | `reg[4:0]` | |
| | THREADi_REG_DATA | RO | Value of register `THREADi_REG_ID.reg` | `data[31:0]` | Opens: what if thread is running? Should it be RW? |