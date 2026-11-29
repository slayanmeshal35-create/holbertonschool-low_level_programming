
# AI Memory Visualizer

## 1. Stack Memory Analysis

### Program: stack_example.c

The program demonstrates recursion, stack frames, local variables,
pointer relationships, and object lifetimes.

### Execution Steps

1. main() calls walk_stack(0, 3).
2. Each recursive call creates a separate stack frame.
3. Each walk_stack() invocation has its own marker variable.
4. dump_frame() creates local_int, local_buf, and p_local.
5. p_local points to local_int.
6. Recursion reaches depth 3 and then returns in reverse order.

### Observed Runtime Results

| Depth | local_int | local_buf[0] | marker | local_int Address |
|-------|-----------|--------------|--------|-------------------|
| 0 | 100 | A | 0 | 0x7ffc622e4c14 |
| 1 | 101 | B | 10 | 0x7ffc622e4be4 |
| 2 | 102 | C | 20 | 0x7ffc622e4bb4 |
| 3 | 103 | D | 30 | 0x7ffc622e4b84 |

### Stack Memory Map

At maximum recursion depth:

    Stack
    +-------------------------+
    | walk_stack depth 3      |
    | marker = 30             |
    +-------------------------+
    | walk_stack depth 2      |
    | marker = 20             |
    +-------------------------+
    | walk_stack depth 1      |
    | marker = 10             |
    +-------------------------+
    | walk_stack depth 0      |
    | marker = 0              |
    +-------------------------+
    | main()                  |
    +-------------------------+

During dump_frame() at depth 3:

    depth = 3
    local_int = 103
    p_local ----> local_int
    local_buf = ['D', '\0', ... ]

The remaining 14 elements of local_buf are uninitialized.

### Object Lifetime

Each marker variable remains alive until its corresponding
walk_stack() invocation returns.

The local_int, local_buf, and p_local variables exist only
during their corresponding dump_frame() invocation.

The dump_frame() variables do not remain alive throughout
the recursive calls.

The observed stack addresses decrease as recursion becomes
deeper. This is an observation of the current environment,
not a guarantee of the C language.

There are no explicit heap allocations in this program.

## 2. Heap Memory and Pointer Aliasing

### Program: aliasing_example.c

This program demonstrates dynamic memory allocation, pointer
aliasing, memory ownership, and use-after-free.

### Step 1: Initial State

    Stack:
        a = NULL
        b = NULL
        n = 5

    Heap:
        No array allocated.

### Step 2: Dynamic Allocation

make_numbers(n) allocates memory using malloc().

The allocated array contains five integers:

    Heap:
        [0] = 0
        [1] = 11
        [2] = 22
        [3] = 33
        [4] = 44

The local pointer arr refers to this allocation.

When make_numbers() returns, arr's lifetime ends, but the
allocated heap array remains alive.

The returned pointer is assigned to a.

### Step 3: Pointer Aliasing

After executing b = a:

    Stack                      Heap
    +---------+
    | a       | -----+
    +---------+      |
                     +------> [0, 11, 22, 33, 44]
    +---------+      |
    | b       | -----+
    +---------+

Both pointers refer to the same allocation.

Observed runtime addresses:

    a = 0x55df76bb06b0
    b = 0x55df76bb06b0
    a[2] = 22
    b[2] = 22

No second array is created by the pointer assignment.

### Step 4: Memory Deallocation

After executing free(a):

    Stack                      Heap
    +---------+
    | a       | -----X
    +---------+       Freed allocation

    +---------+
    | b       | -----X
    +---------+

The heap object's lifetime has ended.

Both a and b become dangling pointers. Their pointer
variables remain alive until main() returns, but they
cannot safely access the freed allocation.

### Step 5: Invalid Memory Access

The following operations access freed memory:

- Reading b[2]: invalid read.
- Writing b[3] = 1234: invalid write.
- Reading b[3] after the write: invalid read.

Printing the dangling pointer value after free() is also
not portable or safe under C lifetime rules.

Observed runtime output:

    reading b[2]=-296250311
    wrote b[3]=1234

These results are not guaranteed because accessing freed
memory causes undefined behavior.

The absence of a crash does not prove memory safety.

### Memory Ownership

The function make_numbers() allocates the array and returns
its address to the caller.

The caller is responsible for freeing the allocation.

The assignment b = a creates an alias, not a new allocation.

The shared allocation must be freed only once.

## 3. AI Explanation Review and Correction

AI tool used: ChatGPT.

AI was used to generate memory maps and explain stack frames,
object lifetimes, pointer aliasing, and use-after-free.

### Incomplete AI Explanation

The initial AI explanation described the invalid array reads
and writes after free(a), but did not identify the additional
problem of printing the dangling pointer b itself.

### Correction

According to CERT C MEM30-C, pointer values referring to
deallocated memory become indeterminate.

Therefore, the analysis must not assume that b remains a
valid pointer merely because its printed address appears
unchanged.

The corrected memory map marks both a and b as dangling
pointers after free(a).

### Validation

The programs were compiled using the provided Makefile
and executed normally without Valgrind.

The observed output was compared with the memory maps.

The runtime results confirm the expected pointer aliasing
before deallocation, but the output after deallocation
cannot establish defined or safe behavior.

## 4. Conclusion

Stack objects have lifetimes associated with their
corresponding function invocations and blocks.

Dynamically allocated heap objects remain alive until
deallocated.

Multiple pointers can refer to the same heap allocation.

Freeing an allocation invalidates access through all
pointers referring to that allocation.

Understanding object lifetime and pointer aliasing is
essential for preventing memory-related vulnerabilities.

## References

- https://valgrind.org/docs/manual/manual.html
- https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/rules/memory-management-mem/mem30-c/
- https://en.cppreference.com/w/c/language/lifetime.html

