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
| | ADDRESS_BITS | RO | Number of bits required to address entities | `SHARED_MEMORY_OFFSET_BITS[23:16] \| MEMORY_OFFSET_BITS[15:8] \| CORE_ID_BITS[7:0]` | |
| | WHOAMI | RO | Core and thread ID of the current thread | `CORE_ID[31:2] \| THREAD_ID[1:0]` | Actual number of `CORE_ID` bits is read from `ADDRESS_BITS.CORE_ID_BITS`. If not all bits are needed, upper bits are reserved |
| | THREADi_CTL | RW | Sends control commands to thread `i` | TBD | `i=0...3`. Control commands may include: reset, pause, resume, behavior in case of exception |
| | THREADi_STATUS | RO | Status of thread `i` | TBD | |
| | THREADi_EXCEPTION_CODE | RO | If an exception occurred, exception code of thread `i` | TBD | |
| | THREADi_PC | RO | If an exception occurred, value of PC of thread `i` | | |
| | THREADi_Xj | RO | If an exception occurred, value of register `xj` of thread `i` | | `j=0...31` |