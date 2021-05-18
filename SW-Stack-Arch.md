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
* `STACK_BASE_OFFSET` - start of stacks region
* `STACK_SIZE` - size of single thread stack

> In current version all sections have the same size. Should it change in the future?

# Reset flow

Register names in this section are taken from Assembly programmer's handbook in RISC-V spec. Refer to the table there for register names.

Architectural constraints: memory is loaded into I-MEM and PC (instruction pointer) points to address 0 on all threads.

0. Clear pipeline with `nop`s
> 5 `nop`s should be enough for now
1. Initialize registers to zero
2. Read thread ID from CR space (annotate as `tid`)
> CR space base address: `AGENT_ID=0`, `region=CR`. Offset TBD
3. Reset stack pointer: `sp = BASE + STACK_BASE_OFFSET + tid * STACK_SIZE + STACK_SIZE - 4`
3. Reset frame pointer: `fp = sp`
> TODO: initialize first stack element?
5. Reset global data pointer: `gp = BASE + SHARED_BASE_OFFSET`
6. Reset thread pointer: `tp = BASE + TLS_BASE_OFFSET + tid * TLS_SIZE`
7. Call user setup handler
8. Call user loop handler in a loop, until it returns reset indication
9. Reset

> TODO: how should reset be implemented?

## User code entry points

Available entry points:
1. User setup handler - called once on reset (initialization)
2. User loop handler - called in an infinite loop after setup handler was invoked (actual execution)

Arguments:
* Thread ID
* TLS base pointer
* TLS size
* Global data pointer
* Global data size
* CR space pointer

# Opens and future ideas
* Configurable memory region sizes
> Build time option?