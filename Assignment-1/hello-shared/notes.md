# Homework Notes — Cross-Compiled C Application and Shared Library

## Toolchain & Host Environment
- **Host OS / Architecture:** Fedora Linux on `x86_64`
- **Toolchain:** Bootlin pre-built AArch64 glibc toolchain (`aarch64--glibc--stable-2024.05-1`), GCC 13.3.0, GNU Binutils 2.41
- **Toolchain Prefix:** `aarch64-linux-`

## Build Command

    export PATH="$HOME/toolchains/aarch64--glibc--stable-2024.05-1/bin:$PATH"
    export CROSS_COMPILE=aarch64-linux-
    make clean && make

## Runtime Loader Choice
- Used an `$ORIGIN`-based runtime search path via `-Wl,-rpath,'$$ORIGIN'` in the `Makefile` (recorded in `hello` as `(RPATH) Library rpath: [$ORIGIN]`).
- **Why:** This avoids baking any absolute host path into the binary while allowing `./hello` to locate `libmessage.so` automatically whenever both files are placed in the same directory on an ARM64 target—without requiring the user to export `LD_LIBRARY_PATH` before running.

## Checkpoint Questions & Answers

### 1. Position-Independent Code (`-fPIC`)
- **Option:** `-fPIC` (passed when compiling `message.c` into `message.o`).
- **Why:** Shared libraries can be mapped at arbitrary virtual memory addresses in different processes at runtime (including under ASLR). `-fPIC` directs GCC to emit relative/indirect references (via the GOT and PLT) instead of hardcoded absolute addresses, allowing the library to be relocated cleanly and its read-only code pages to be shared across processes.

### 2. Why Compiling on x86_64 Does Not Imply Host Execution
- The cross-compiler runs on the `x86_64` host, but emits `AArch64` machine instructions and links against the ARM64 sysroot and dynamic linker (`/lib/ld-linux-aarch64.so.1`).
- The host CPU cannot natively execute ARM64 instructions. On a standard x86_64 host, `./hello` fails with `Exec format error`; on this Fedora host (which has `qemu-aarch64-static` registered via `binfmt_misc`), attempting `./hello` failed with `qemu-aarch64-static: Could not open '/lib/ld-linux-aarch64.so.1': No such file or directory`, confirming the binary targets an ARM64 Linux userspace.

### 3. Architecture Verification (`file`)

    hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
    libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped

### 4. Dynamic Linkage Inspection (`aarch64-linux-readelf`)
- **`NEEDED` entry in `hello` for our library:** `Shared library: [libmessage.so]`
- **Where `print_message` is undefined vs. defined:** Undefined (`UND`) in `hello`; defined (`GLOBAL DEFAULT`, section `11`) in `libmessage.so`.
- **Library supplying the C output routine used by `message.c`:** `libc.so.6`. Under `-O2`, GCC optimized the constant `printf("...\n")` call into `puts@GLIBC_2.17`, which is marked `UND` in `libmessage.so` and resolved from `libc.so.6` at runtime.

#### Captured `readelf` Output

    # aarch64-linux-readelf -d hello | grep -E 'NEEDED|RPATH|RUNPATH'
     0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
     0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
     0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]

    # aarch64-linux-readelf -d libmessage.so | grep -E 'NEEDED|SONAME'
     0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
     0x000000000000000e (SONAME)             Library soname: [libmessage.so]

    # aarch64-linux-readelf -sW hello | grep -E 'main|print_message'
         3: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __libc_start_main@GLIBC_2.34 (2)
         6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
        41: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS main.c
        66: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __libc_start_main@GLIBC_2.34
        75: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
        85: 0000000000000680    24 FUNC    GLOBAL DEFAULT   13 main

    # aarch64-linux-readelf -sW libmessage.so | grep -E 'print_message|puts|printf'
         6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
         8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
        63: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
        65: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17

## Problems Solved
- **Fedora cross-compiler sysroot:** Used the self-contained Bootlin AArch64 glibc tarball instead of Fedora's bare-metal `gcc-aarch64-linux-gnu` package so standard userspace headers (`<stdio.h>`) and ARM64 `glibc` were available out of the box.
- **Escaping `$ORIGIN` in Make:** Used `'$$ORIGIN'` in `LDFLAGS` so `make` passes literal `'$ORIGIN'` to the shell without Bash expanding it to an empty string.
