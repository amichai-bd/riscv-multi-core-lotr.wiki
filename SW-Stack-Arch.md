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
> `SHARED_BASE_OFFSET = BASE`
* `SHARED_SIZE` - size of shared memory region
* `TLS_BASE_OFFSET` - start of thread-local storage
> `TLS_BASE_OFFSET = SHARED_BASE_OFFSET + SHARED_SIZE`
* `TLS_SIZE` - size of one thread-local storage area (there are 4)
* `STACK_BASE_OFFSET` - start of stacks region
* `STACK_SIZE` - size of single thread stack
> `STACK_BASE_OFFSET = TLS_BASED_OFFSET + 4 * TLS_SIZE`

> In current version all sections have the same size. Should it change in the future?

# Software stack work

Register names in this section are taken from Assembly programmer's handbook in RISC-V spec. Refer to the table there for register names.

Architectural constraints: memory is loaded into I-MEM and PC (instruction pointer) points to address 0 on all threads. Therefore, the code must be built such that the entry point will be at zero.

Entry point flow is divided as follows:
1. Reset code: common per-thread initialization (initialize registers and local memory)
2. Global initialization code: primary thread initializes stuff and invokes the app's global setup handler. Other threads wait
3. Local initialization code: primary thread wakes up other threads. All threads call the app's local setup handler
4. All threads call the app's loop handler in an infinite loop (each invocation represents a single iteration)

## Entry point flow

1. Clear pipeline with `nop`s
> 5 `nop`s should be enough for now
2. Initialize registers to zero
> TODO: is this really needed? Can be removed if not
3. Read thread ID from CR space (annotate as `tid`)
> CR space base address structure: `AGENT_ID=0`, `region=CR`. Offset `TBD`

> TODO: read memory size and use it to calculate actual region sizes and base offset
3. Reset stack pointer: `sp = BASE + STACK_BASE_OFFSET + tid * STACK_SIZE + STACK_SIZE - 4`
4. Reset frame pointer: `fp = sp`
5. Write 0 into address at `sp`
6. Reset global pointer: `gp = BASE + SHARED_BASE_OFFSET`
7. Reset thread pointer: `tp = BASE + TLS_BASE_OFFSET + tid * TLS_SIZE`
8. If `tid == 0`:
    1. Call global setup handler
    2. Write `1` into `gp + SHARED_BASE + SHARED_SIZE - 4`
9. Else:
    1. Wait until `gp + SHARED_BASE + SHARED_SIZE - 4` is not zero
10. Call local setup handler
11. Call loop handler in an infinite loop

> TODO: how should reset be implemented?

## User code entry points

Available entry points:
1. Global setup handler - called once by one thread per core. Others wait for the handler to finish
1. Local setup handler - called once per thread after global setup handler
2. Loop handler - called in an infinite loop after setup handler was invoked (actual execution)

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
* Current design seems broken: there is probably no way to guarantee that all threads will wait until global initialization is finished (there is no way to ensure that shared memory is initialized when all threads reach that point). Perhaps it requires a change in hardware (e.g. start only one thread per core and let it start the others when ready)