## Assignment: Input/Output Library in Assembly

Implement a library of assembly procedures for basic operations with strings, integers, and their textual representations.

### Preparation

- Read the first two chapters of "Low-level programming: C, assembly and program execution".
- Read documentation for the following x86-64 instructions:
  - `xor`
  - conditional jumps: `jmp`, `ja`, and others
  - `cmp`
  - `mov`
  - `inc`, `dec`
  - `add`, `imul`, `mul`, `sub`, `idiv`, `div`
  - `neg`
  - `call`, `ret`
  - `push`, `pop`

  The Intel manual is large; in your PDF viewer, open the table of contents and find Volume 2 "Instruction Set Reference" for per-instruction pages.

![](./img/outline.png)

- Read `man 2 read` for the `read` system call. Its syscall number (placed into `rax`) is 0.

### Implementation

- Replace stubs with implementations in `lib.inc`. Reuse already implemented functions where possible.
- Use `test.py` to run function-level tests.

The `test.py` script generates a test executable per function; you can debug those. See also Appendix A in the textbook.

### Common pitfalls

- A string of length `n` bytes requires `n+1` bytes because of the null terminator.
- Function labels must be global; other labels should be local.
- Registers do not contain zero by default.
- If you use callee-saved registers, you must save and restore them.
- If you use caller-saved registers, save them before `call` and restore afterward.
- Do not place buffers in the `.data` section. Allocate space on the stack by decreasing `rsp` instead.
- Function arguments are in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`.
- Do not print numbers character-by-character. Build a string in memory and call `print_string`.
- Ensure `parse_int` and `parse_uint` correctly set `rdx` (critical for the next assignment).
- Ensure `parse_int`, `parse_uint`, and `read_word` handle end-of-input via Ctrl-D correctly.

Typical solution size: ~250 lines of assembly.