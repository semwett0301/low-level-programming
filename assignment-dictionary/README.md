## Assignment #2: Dictionary in Assembly

This lab asks you to implement a simple dictionary as a singly linked list in x86-64 assembly. Keys and values are null-terminated strings. The dictionary is defined statically in the data section; each new entry is prepended to the list via a macro.

### Preparation

- Read chapters 3, 4, and 5 of "Low-level programming: C, assembly and program execution".
- Be prepared to discuss the compilation pipeline, roles of the preprocessor and linker, virtual memory layout, and how sections/segments/regions relate. We may also discuss CPU privilege rings and kernel mode.

### Linked list refresher

A linked list is a data structure: an empty list is a null pointer; a non-empty list is a pointer to the first node. Each node stores data and a pointer to the next node.

Example list (100, 200, 300) whose head is at label `x1`:

```nasm
section .data

x1:
dq x2
dq 100

x2:
dq x3
dq 200

x3:
dq 0
dq 300
```

Different containers make some operations easy and others hard. Arrays allow fast indexed access but are inconvenient for insertion; linked lists make insertion easy but indexed access requires a traversal from the head.

## Task

Implement a dictionary as a linked list in assembly. Each entry contains a pointer to the next entry, a key, and a value. Keys and values are addresses of null-terminated strings. The dictionary is declared statically; each new entry is added to the head using a macro so you don't have to maintain next pointers manually.

Create a macro `colon` that takes two arguments: the key string and a label that will be associated with the value which immediately follows. The label cannot be derived from the value text because strings may contain characters not valid in labels.

Usage example:

```nasm
section .data

colon "third word", third_word
db "third word explanation", 0

colon "second word", second_word
db "second word explanation", 0

colon "first word", first_word
db "first word explanation", 0
```

### Deliverables

- `main.asm`
- `lib.asm`
- `dict.asm`
- `colon.inc`

### Guidelines

- Package the functions from Assignment #1 into a separate object library `lib.o`. Ensure all function names are global labels.
- Create `colon.inc` and define the macro for creating dictionary entries. The macro takes:
  - key (a quoted string)
  - label name under which the value will be placed
- In `dict.asm`, implement function `find_word` that takes two arguments:
  - pointer to a null-terminated string (the key to find)
  - pointer to the head of the dictionary
  The `find_word` function walks the dictionary; if a matching key is found, it returns the address of the start of the dictionary entry (not the value). Otherwise it returns 0.
- File `words.inc` must store entries created via `colon`; include it in `main.asm`.
- In `main.asm`, implement `_start` that:
  - reads up to 255 bytes from `stdin` into a buffer
  - searches the dictionary; if found, prints the corresponding value to `stdout`; otherwise prints an error message
  Remember to write error messages to `stderr`.
- Provide a `Makefile`.