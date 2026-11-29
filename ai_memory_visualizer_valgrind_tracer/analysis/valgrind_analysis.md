
# Valgrind & AI Memory Tracer

## 1. Testing Environment

The programs were compiled using the provided Makefile
and analyzed using Valgrind 3.18.1.

Commands used:

    valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./heap_example

    valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./aliasing_example

## 2. Heap Example Analysis

### Program: heap_example.c

### Observed Valgrind Results

- Total allocations: 5
- Total frees: 4
- Total allocated memory: 1066 bytes
- Memory in use at exit: 6 bytes in 1 block
- Definitely lost: 6 bytes in 1 block
- Indirectly lost: 0 bytes
- Possibly lost: 0 bytes
- Still reachable: 0 bytes
- Error summary: 1 error from 1 context

### Error Classification

Memory leak due to lost ownership.

### Allocation and Deallocation Trace

- Line 21: malloc() allocates memory for the name.
- Line 51: person_new("Alice", 30) creates Alice.
- Line 52: person_new("Bob", 41) creates Bob.
- Line 66: free(bob->name) releases Bob's name.
- Line 67: free(bob) releases Bob's structure.
- Line 69: person_free_partial(alice) is called.
- Line 41: free(p) releases Alice's structure only.

### Memory Map Before Deallocation

    Stack                  Heap

    alice -------------> Person
                         age = 30
                         name -----> "Alice\0" (6 bytes)

    bob ---------------> Person
                         age = 41
                         name -----> "Bob\0" (4 bytes)

Observed addresses:

    Alice structure: 0x4a8c480
    Alice name:      0x4a8c4d0
    Bob structure:   0x4a8c520
    Bob name:        0x4a8c570

### Memory Map After Deallocation

    Stack                  Heap

    alice -----X           Alice structure freed

                           "Alice\0"
                           6 bytes still allocated
                           No valid owning pointer

    bob -------X           Bob structure freed
                           Bob name freed

### Root Cause

Alice's name and Person structure are two separate
heap allocations.

The person_free_partial() function frees the structure
without freeing its dynamically allocated name.

The pointer stored in the structure is lost when the
structure's lifetime ends.

However, the name allocation remains alive because
free() does not recursively release nested allocations.

The string "Alice" requires five characters plus the
null terminator, resulting in a six-byte allocation.

Valgrind classifies this block as definitely lost
because no valid pointer to it remains reachable.

Bob does not cause a leak because both allocations
are released in the correct order.

The total allocation count includes allocations made
by the runtime library, not only the explicit malloc()
calls in the source code.

## 3. Aliasing Example Analysis

### Program: aliasing_example.c

### Observed Valgrind Results

- Total allocations: 2
- Total frees: 2
- Total allocated memory: 1044 bytes
- Memory in use at exit: 0 bytes
- Memory leaks: 0 bytes
- Error summary: 3 errors from 3 contexts

### Allocation and Ownership

At line 12, make_numbers() allocates an array of
five integers.

In this environment, each integer occupies four bytes.

    5 * 4 = 20 bytes

At line 30, the returned pointer is assigned to a.

At line 34, b = a creates a pointer alias.

Both pointers refer to the same heap allocation.

### Memory Map Before free(a)

    Stack                  Heap

    a ---------+
               |
               +---------> [0, 11, 22, 33, 44]
               |
    b ---------+

Observed base address:

    a = 0x4a8c480
    b = 0x4a8c480

### Memory Map After free(a)

At line 38, free(a) ends the lifetime of the array.

    Stack                  Heap

    a ---------X
                           Freed 20-byte block
    b ---------X

Both pointers become dangling pointers.

The pointer variables remain alive until main()
returns, but the allocated array no longer exists
as a live object.

### Error 1: Invalid Read

Location: aliasing_example.c:42

Operation:

    b[2]

Valgrind reports an invalid read of size 4.

    Address: 0x4a8c488
    Offset: 8 bytes
    Allocation size: 20 bytes

The program attempts to read the third integer
after the array has been freed.

Classification: use-after-free (invalid read).

### Error 2: Invalid Write

Location: aliasing_example.c:44

Operation:

    b[3] = 1234;

Valgrind reports an invalid write of size 4.

    Address: 0x4a8c48c
    Offset: 12 bytes
    Allocation size: 20 bytes

The program attempts to modify the fourth integer
after the allocation's lifetime has ended.

Classification: use-after-free (invalid write).

### Error 3: Invalid Read

Location: aliasing_example.c:45

Operation:

    printf("  wrote b[3]=%d\n", b[3]);

Valgrind reports an invalid read of size 4.

    Address: 0x4a8c48c
    Offset: 12 bytes

The program reads the previously written value
from the same freed allocation.

Classification: use-after-free (invalid read).

### Root Cause

All three errors originate from the same allocation
at line 12 and its deallocation at line 38.

The indices are within the original array bounds.
Therefore, these errors are lifetime violations,
not ordinary array out-of-bounds accesses.

Although Valgrind reports no memory leaks, the program
still contains serious memory safety violations.

## 4. Comparison With Previous Memory Maps

During normal execution, the program printed:

    reading b[2]=-296250311
    wrote b[3]=1234

During Valgrind execution, the program printed:

    reading b[2]=22
    wrote b[3]=1234

The different values demonstrate that accessing
freed memory produces undefined behavior.

The value 22 under Valgrind does not prove that the
array remains alive.

The memory maps correctly identify that a and b
share one allocation and that free(a) invalidates
access through both pointers.

## 5. Uninitialized Memory

Neither Valgrind run reported the use of
uninitialized memory.

The reported errors are a memory leak and three
invalid accesses caused by use-after-free.

This observation applies to the tested executions
and does not prove that every possible execution
path is free of uninitialized memory errors.

## 6. AI Explanation Review and Correction

AI tool used: ChatGPT.

### Initial AI Explanation

The initial AI explanation classified the invalid
array reads and writes after free(a), but did not
mention the additional lifetime issue at line 40,
where the dangling pointer b is printed.

### Verification

The source code shows that line 40 evaluates b
after the allocation has been freed at line 38.

Valgrind reports invalid memory accesses at lines
42, 44, and 45, but does not report line 40.

According to CERT C MEM30-C, pointer values referring
to deallocated memory become indeterminate.

### Correction

The absence of a Valgrind warning at line 40 does
not establish that evaluating the dangling pointer
is safe under C lifetime rules.

Valgrind detects specific runtime memory violations,
but it does not detect every form of undefined behavior.

The corrected analysis distinguishes between the
three observed Valgrind errors and the additional
source-level lifetime issue.

## 7. Conclusion

The heap_example program demonstrates a six-byte
memory leak caused by lost ownership of a nested
heap allocation.

The aliasing_example program demonstrates three
use-after-free errors caused by accessing a shared
allocation after deallocation.

Memory leak detection and memory access validation
are different aspects of memory safety.

A program can release all allocated memory and
still contain invalid memory accesses.

The original source code was not modified because
the objective of this task is memory analysis.

## References

- https://valgrind.org/docs/manual/mc-manual.html
- https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/rules/memory-management-mem/mem30-c/
- https://en.cppreference.com/w/c/language/lifetime.html

