# References
* RISC-V unprivileged ISA chapter 25 (Assembly programmer's handbook)

# Data Memory Layout
> Layout per core, low to high

* Shared memory
* Thread-local data region (e.g. heap, globals): d0, d1, d2, d3
* Thread-local stacks: s0, s1, s2, s3

> Size of each region TBD. May be configurable?

> TODO: proper diagram

## Definitions
### Terminology
* TLS - thread-local storage: a chunk of data for thread-local runtime data (e.g. heap)

### Variables
* `BASE` - base address of data memory (defined in HW)
* `SHARED_BASE_OFFSET` - base address of data memory
* `TLS_BASE_OFFSET` - start of thread-local storages
* `TLS_SIZE` - size of one thread-local storage area (there are 4)
> Open: does it have to be the same size for all threads?
* `STACK_BASE_OFFSET` - start of stacks region
* `STACK_SIZE` - size of single thread stack
> Open: do stacks have to be the same size for all threads?

# Entry Point Flow

Register names in this section are taken from Assembly programmer's handbook in RISC-V spec. Refer to the table there for register names.

Architectural constraints: memory is loaded into I-MEM and PC (instruction pointer) points to address 0 on all threads.

1. Initialize registers to zero
2. Read thread ID (annotate as `tid`)
3. Reset stack pointer: `sp = BASE + STACK_BASE_OFFSET + tid * STACK_SIZE`
4. Reset global data pointer: `gp = BASE + SHARED_BASE_OFFSET`
5. Reset thread pointer: `tp = BASE + TLS_BASE_OFFSET + tid * TLS_SIZE`
> Open: what about frame pointer (analogous to x86's ebp)?
6. Call user code entry point (with arguments)
> Open: user code arguments?

> TODO: use one main as regular software? May do something similar to Arduino's setup()/loop() approach

> TODO: is graceful termination needed?

> TODO: what will be in ra (return address)? If it's one main, perhaps reset/trap should be used. Other approaches may be more appropriate

> TODO: check interface details

# Opens and future ideas
* Configurable memory region sizes
> Build time option?

# Possible requirements from HW
* Thread ID: may be better to include core ID (exact structure TBD)
* Capability enumeration:
    * Data memory base offset
    * MMIO space offset
    * instruction memory size (+base?)
    * Size of D_MEM. Possible representations: lowest reserved bit (e.g. for 12 for 4K), valid mask (e.g. 0xFFF for 4K) or size (e.g. 0x1000 for 4K)
    * Architecture variant (e.g. I or E)
    > For now this is not important, but may be useful for software portability