# Low-level Programming Assignments

This repository contains several educational assignments focused on C, x86-64 assembly, and systems programming concepts. Each sub-project is self-contained with its own sources, build files, and README.

## Structure

- `assignment-io-library/`: Implement an assembly I/O and string/number utilities library. Includes tests via `test.py`.
- `assignment-dictionary/`: Implement a dictionary (linked-list) in assembly with a macro-based DSL for defining entries.
- `assignment-image-rotation/`: Implement a modular C program to rotate 24-bit BMP images by 90° CCW. Includes a tester and optional sanitizers.
- `assignment-memory-allocator/`: Implement a simplified memory allocator using `mmap`, with coalescing and block splitting.

## Prerequisites

- macOS or Linux with `clang`, `make` (≥4.0), and NASM (for assembly tasks).
- For testing C assignments, optional: Docker, and `clang-tidy`.

## Tech Stack

- C: core implementation language for image processing and allocator tasks
- NASM (x86-64): assembly for I/O utilities and dictionary assignment
- Make: build orchestration across sub-projects
- CI/CD: intended for static analysis and tests (can be wired to GitHub/GitLab runners)

## Building and Running

Each sub-project has its own `README.md` with detailed instructions. Typical commands:

- Assembly projects: see `assignment-io-library/README.md` and `assignment-dictionary/README.md` for how to build and run.
- Image rotation:
  - Build: `make` in `assignment-image-rotation/`
  - Run: `./build/image-transformer <src.bmp> <dst.bmp>`
  - Tests: `make -k test`
- Memory allocator:
  - Build and run via the provided `Makefile` in `assignment-memory-allocator/`.
