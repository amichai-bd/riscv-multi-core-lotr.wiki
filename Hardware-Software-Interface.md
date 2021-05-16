In this page the interface between hardware and software will be defined.

# Memory access
Unless otherwise specified, memory is access TBD.

> TODO: big/little endian

# Core CR/SR interface
List of CRs per core, accessed via offset in region type CR/SR per core.

Access types:
* `RO` - read only
* `WO` - write only
* `RW` - read/write

| Offset | Name | Access type | Description | Structure | Comments |
| --- | --- | --- | --- | --- | --- |
| | ADDRESS_BITS | RO | Number of bits required to address entities | `RESERVED[31:24] \| SHARED_MEMORY_OFFSET_BITS[23:16] \| MEMORY_OFFSET_BITS[15:8] \| CORE_ID_BITS[7:0]` | |
| | WHOAMI | RO | Core and thread ID of the current thread | `CORE_ID[31:2] \| THREAD_ID[1:0]` | Actual number of `CORE_ID` bits is read from `ADDRESS_BITS.CORE_ID_BITS` |
| | THREADi_CTL | WO | Sends control commands to thread `i` | TBD | Control commands may include: reset, pause, resume |
| | THREADi_STATUS | RO | Status of thread `i` | TBD | |
| | THREADi_EXCEPTION_CODE | RO | If an exception occurred, exception code of thread `i` | TBD | |
| | THREADi_Xj | RO | If an exception occurred, value of register `xj` of thread `i` | | |