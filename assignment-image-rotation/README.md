## Assignment: Image Rotation

Rotate a 24-bit BMP image by 90 degrees counterclockwise. The program is split into modules with clear responsibilities and clean interfaces.

### Preparation

- Read chapter 12 (pp. 221, 231–239) and chapter 13 of "Low-level programming: C, assembly and program execution".
- You may be asked questions from chapters 8–13 during the defense.

### BMP file structure

A BMP file consists of a header followed by a pixel array. The header is defined as (note the `packed` attribute):

```c
// GCC/Clang layout
#include <stdint.h>
struct bmp_header __attribute__((packed)) {
        uint16_t bfType;
        uint32_t bfileSize;
        uint32_t bfReserved;
        uint32_t bOffBits;
        uint32_t biSize;
        uint32_t biWidth;
        uint32_t biHeight;
        uint16_t biPlanes;
        uint16_t biBitCount;
        uint32_t biCompression;
        uint32_t biSizeImage;
        uint32_t biXPelsPerMeter;
        uint32_t biYPelsPerMeter;
        uint32_t biClrUsed;
        uint32_t biClrImportant;
};
```

Immediately after it (not always, but for our case) goes the pixel array, row by row. Each pixel is 3 bytes:

```c
struct pixel { uint8_t b, g, r; };
```

#### Padding

If the row width in bytes is divisible by 4, rows are stored back-to-back. Otherwise, each row is padded with dummy bytes up to the next multiple of 4. Padding is in bytes, not pixels.

Examples:
1. Width 12 px → 12×3 = 36 bytes, divisible by 4 → no padding.
2. Width 5 px → 5×3 = 15 bytes → next multiple is 16 → 1 padding byte per row.

### Note for Microsoft compilers

Define the header without `packed` and use pragmas:

```c
#include <stdint.h>
#pragma pack(push, 1)
struct bmp_header {
        uint16_t bfType;
        uint32_t bfileSize;
        uint32_t bfReserved;
        uint32_t bOffBits;
        uint32_t biSize;
        uint32_t biWidth;
        uint32_t biHeight;
        uint16_t biPlanes;
        uint16_t biBitCount;
        uint32_t biCompression;
        uint32_t biSizeImage;
        uint32_t biXPelsPerMeter;
        uint32_t biYPelsPerMeter;
        uint32_t biClrUsed;
        uint32_t biClrImportant;
};
#pragma pack(pop)
```

See the textbook pp. 235–239 for details.

## Architecture

Split the program into modules (each `.c` becomes an `.o`). Keep modules as independent as possible to reduce coupling.

### Part 1: Internal image format

Define an input-agnostic `struct image` and helper functions to manage it:

```c
struct image {
  uint64_t width, height;
  struct pixel* data;
};
```

This module must not know about file formats or transforms.

### Part 2: Input formats

Each file format is a separate module offering serialization/deserialization to and from `struct image`. These modules know about `struct image` but not about transforms. For BMP, start with:

```c
/* deserializer */
enum read_status {
  READ_OK = 0,
  READ_INVALID_SIGNATURE,
  READ_INVALID_BITS,
  READ_INVALID_HEADER
  /* other errors */
};

enum read_status from_bmp(FILE* in, struct image* img);

/* serializer */
enum write_status {
  WRITE_OK = 0,
  WRITE_ERROR
  /* other errors */
};

enum write_status to_bmp(FILE* out, struct image const* img);
```

These functions take already-opened files (`stdin`, `stdout`, `stderr` compatible). They must not open/close files themselves.

You may also provide helpers that accept file names and handle `fopen`/`fclose`, then call `from_bmp`/`to_bmp`.

### Part 3: Transforms

Each transform is its own module. It knows about `struct image`, not about formats. Implement rotation by 90° CCW in memory:

```c
/* returns a rotated copy of the image */
struct image rotate(struct image const source);
```

You may find a BMP header viewer useful for inspection; only 24-bit BMP must be supported.

### Part 4: Everything else

Organize the rest as you see fit (e.g., small I/O and utility libraries). Adding reasonable modules and helper functions is encouraged.

## Assignment

- Implement a 90° counterclockwise rotation of BMP images. Usage:

```
./image-transformer <source-image> <transformed-image>
```

- Place sources in `solution/src` and headers in `solution/include`.

## Build and testing

- Use `make` to build `build/image-transformer`. Ensure `make` ≥ 4.0 and `clang` are installed. Compiler flags come from `compile_flags.txt`; you can append flags there or pass via `make`, e.g. `make CFLAGS=-O3`. Use `LDFLAGS` for linker options.
- Run `make check` to analyze with `clang-tidy`. Checks are listed in `clang-tidy-checks.txt`; extend via file or `CLANG_TIDY_CHECKS`.
- Optional sanitizers:
  - `make SANITIZER=asan` — AddressSanitizer
  - `make SANITIZER=lsan` — LeakSanitizer
  - `make SANITIZER=msan` — MemorySanitizer
  - `make SANITIZER=usan` — UndefinedBehaviourSanitizer
  - `make SANITIZER=none` — no sanitizers (default)
  - `make SANITIZER=all` — build five variants, one per sanitizer
- `make clean` removes intermediates and `build/`.
- The `tester` directory contains tests and images. Run `make -k test` for a full report. You can pass `CFLAGS`, `LDFLAGS`, and `SANITIZER` to test builds as well.
- To run a specific test, find its name in the report (same as directory name under `tester/tests`) and run `make -k test-<name>`. Example: `make -k test-1` runs test 1 (see input and expected output files in `tester/tests/1/`).
- Your program is also tested in a Docker container with static analysis and sanitizer runs similar to the above.

## Self-check

- Follow the C style guide.
- Design the architecture to make adding new input formats and transforms straightforward.
- Submit your solution via pull request per the course instructions.
