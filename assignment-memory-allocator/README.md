## Assignment: Memory Allocator

Implement a simplified dynamic memory allocator to understand how `malloc`/`free` work under the hood.

### Preparation

- Read about [automatic variables](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html) in Makefiles.
- Read chapter 12 (pp. 235–239) and chapter 13 of "Low-level programming: C, assembly and program execution".
- Virtual memory
  - Refresh chapter 4 on virtual memory organization.
  - Recall file descriptors used by `open`, `close`, `write`, etc.
  - Carefully read `man 2 mmap`, especially `MAP_FIXED` and `MAP_FIXED_NOREPLACE`.
- Language features to know:
  - `inline` (p. 280) and `restrict` (p. 281) keywords
  - Flexible array members (p. 209)
  - `offsetof` macro; see also the P99 page linked below
  - Using structs to create strong typedef-like wrappers without implicit conversions (see the linked Stepik lesson)

You may be asked about any of the above.

## Overview

The allocator reserves large memory regions via `mmap` and divides them into blocks with headers, forming a linked list. Each header stores whether the block is free, its capacity, and a pointer to the next block.

- `malloc(size_t n)`: find a free block with capacity ≥ n. If necessary, split it into two blocks: one of size `n` (plus header) and the remainder. Coalesce adjacent free blocks during the search.
- `free(void* p)`: mark the block as free and coalesce with the next block if adjacent and free.
- If the current region is exhausted, map a new region. First attempt to place it immediately after the last region; if that fails, let `mmap` choose an address. Link regions via block list.

## First approximation

Consider a large region used as a heap. It is partitioned into blocks; each block starts with a header followed by contents:

```
|__header1__|__data1__||__header2__|__data2__||__header3__|...
```

### Block header

```c
/* mem_internals.h */

typedef struct { size_t bytes; } block_capacity;

struct block_header {
  struct block_header* next;
  block_capacity       capacity;
  bool                 is_free;
  uint8_t              contents[]; // flexible array member
};
```

The heap is referenced by a pointer to the first block header.

### Size vs capacity

Each block has total size and capacity. Define strong wrappers to avoid confusion:

```c
/* mem_internals.h */
typedef struct { size_t bytes; } block_capacity;
typedef struct { size_t bytes; } block_size;

inline block_size size_from_capacity(block_capacity cap) {
  return (block_size){ cap.bytes + offsetof(struct block_header, contents) };
}
inline block_capacity capacity_from_size(block_size sz) {
  return (block_capacity){ sz.bytes - offsetof(struct block_header, contents) };
}
```

- Store capacity in the header (not total size).
- Do not use `sizeof(struct block_header)` due to padding; use `offsetof`.

### `malloc(n)` algorithm

- Iterate blocks to find a suitable one (capacity ≥ n). If none found, see the second approximation below.
- If the found block is much larger than needed, split it so the first part has `n + offsetof(struct block_header, contents)` bytes. Return a pointer to its contents.

### `free(void* addr)` algorithm

- If `addr == NULL`, do nothing.
- Derive the header address from `addr` (points to `contents`) by subtracting the header offset. Mark `is_free = true`.

## Second approximation

Further improvements:

- Avoid creating tiny blocks. Use a minimum capacity:

```c
#define BLOCK_MIN_CAPACITY 24
```

Cases to consider:
- If `n < BLOCK_MIN_CAPACITY`, allocate at least `BLOCK_MIN_CAPACITY`.
- If splitting would leave a remainder with capacity < `BLOCK_MIN_CAPACITY`, do not split; give the whole block.

- While scanning, coalesce a free block with subsequent free neighbors before deciding if it is suitable.
- When heap memory runs out, extend with `mmap`:
  - First try to map contiguously after the last region and coalesce if possible.
  - Otherwise, map elsewhere and link the regions via the block list.

### `free(void* addr)` revisited

- On free, also coalesce with subsequent free blocks.

## Assignment

- Implement the allocator using the provided skeleton.
- Write tests that demonstrate key behaviors:
  - Normal successful allocation
  - Freeing one block among several allocated
  - Freeing two blocks among several allocated
  - Heap extension where the new region is contiguous
  - Heap extension where the new region cannot be contiguous and is mapped elsewhere
  Tests should run from `main.c` but can be described in separate file(s). The algorithm is non-trivial; break it into small functions.
- Review and fix the `Makefile` so the final program includes compiled `main.c`. You may replace the `Makefile` with a clearer one if preferred.

## Self-check

- Follow the C style guide.
- Recheck the architecture.
- Submit via pull request per course instructions. If needed, link to a repository on the course Git or GitHub.

## Further reading

- Ulrich Drepper, "What every programmer should know about memory"
- `man 2 mmap` online
- Doug Lea on `glibc` malloc design (historical)
- `docs/malloc-impl.c` contains commented source of a recent `glibc` allocator
