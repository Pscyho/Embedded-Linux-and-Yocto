# Homework Notes — RPi: U-Boot Build from Source

## Environment & Toolchain
- **Host OS / Architecture:** Fedora Linux (Fedora 45) on `x86_64`
- **Target Board:** Raspberry Pi 4 Model B (`64-bit ARM / AArch64`)
- **U-Boot Version:** `v2024.10` (`https://source.denx.de/u-boot/u-boot.git`)
- **Defconfig:** `rpi_arm64_defconfig`
- **Cross-Compiler:** Bootlin AArch64 glibc toolchain (`aarch64-linux-`, GCC 13.3.0, GNU Binutils 2.41)

## Part 1 — Questions & Verification

### Task 1.1: Full Clone vs. Shallow Single-Branch Clone
- A **shallow, single-branch clone** (`git clone --depth=1 --branch v2024.10 ...`) downloads only the snapshot for a single release tag (~50 MiB), making it fast and lightweight when building a known stable version.
- A **full clone** downloads the entire commit history, which matters when investigating regressions (`git bisect`, `git log`, `git blame`), switching across multiple historical versions, or developing and submitting upstream patches.

### Tasks 1.2–1.3: Board Architecture, Defconfig, and Toolchain
- From `doc/board/broadcom/raspberrypi.rst`, the Raspberry Pi 4 Model B runs in **64-bit ARM (AArch64)** mode using **`rpi_arm64_defconfig`**.
- Because it targets 64-bit ARM, it requires an **ARM64 cross-compiler** (`aarch64-linux-` / `aarch64-linux-gnu-`), not ARM32.

### Task 1.6: DTB Naming Pattern & Artifact Verification
- **DTB Naming Pattern:** `<soc>-rpi-<model>-<variant>.dtb` (e.g., `bcm2711-rpi-4-b.dtb` for Raspberry Pi 4 Model B).
- **Raspberry Pi 2 Model B:** `bcm2836-rpi-2-b.dtb`.

#### Captured `file` and `readelf` Output

    build/u-boot:                      ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), statically linked, with debug_info, not stripped
    ../boot-files/u-boot.bin:          data
    ../boot-files/bcm2711-rpi-4-b.dtb: Device Tree Blob version 17, size=36792, boot CPU=0, string block size=3104, DT structure block size=33616
      Class:                             ELF64
      Machine:                           AArch64

*(Note: `u-boot.bin` reports `data` because it is a raw flat binary stripped of ELF headers so the Raspberry Pi GPU firmware can load and jump to it directly.)*

## Part 2 — Firmware Blobs, `config.txt`, and Boot Media

### Task 2.2: Raspberry Pi 4 Firmware Selection
- **Needed on RPi 4:** `start4.elf`, `fixup4.dat`, and `overlays/disable-bt.dtbo`.
- **Skipped on RPi 4:** `bootcode.bin`. On Pi 1–3, the GPU ROM loads `bootcode.bin` from the SD card to bring up SDRAM; on Raspberry Pi 4, that first-stage bootloader is stored in onboard SPI EEPROM, so `bootcode.bin` on the SD card is ignored.
- **Why `start4.elf` / `fixup4.dat` differ:** Raspberry Pi 4 (BCM2711) uses a VideoCore VI GPU whose firmware (`start4.elf`) and SDRAM fixup table (`fixup4.dat`) are incompatible with the VideoCore IV `start.elf`/`fixup.dat` used on Pi 1–3.
- **Why `disable-bt.dtbo` is needed:** On Pi 3/4, the full hardware PL011 UART (`ttyAMA0`) is assigned to Bluetooth by default, leaving GPIO 14/15 on the mini-UART whose baud rate shifts with GPU clock changes. `dtoverlay=disable-bt` frees the stable PL011 UART for GPIO 14/15 so U-Boot and Linux share one reliable serial console.

### Task 2.3: Minimal `config.txt`

    enable_uart=1
    arm_64bit=1
    kernel=u-boot.bin
    dtoverlay=disable-bt

### Tasks 2.4–2.5: Partitioning & Boot Partition Verification (Virtual SD Image)
No physical Raspberry Pi 4 board was available, so partitioning, formatting, and flashing were verified on a 256 MiB loopback disk image (`rpi4-boot.img`) using the exact MBR + FAT32 layout required by the Pi 4 firmware:

    Partition Table: msdos
    Number  Start   End    Size   Type     File system  Flags
     1      1049kB  268MB  267MB  primary               boot, lba

    /mnt/rpi-boot:
    -rwxr-xr-x. 1 root root   36792 Dec  9 23:17 bcm2711-rpi-4-b.dtb
    -rwxr-xr-x. 1 root root      65 Dec  9 23:17 config.txt
    -rwxr-xr-x. 1 root root    5368 Dec  9 23:17 fixup4.dat
    drwxr-xr-x. 2 root root     512 Dec  9 23:17 overlays
    -rwxr-xr-x. 1 root root 2233760 Dec  9 23:17 start4.elf
    -rwxr-xr-x. 1 root root  633192 Dec  9 23:17 u-boot.bin

    /mnt/rpi-boot/overlays:
    -rwxr-xr-x. 1 root root 1073 Dec  9 23:17 disable-bt.dtbo

### Task 2.6: Hardware Serial Bring-Up
- Skipped live board capture because no physical Raspberry Pi 4 hardware is currently available.
- On real hardware, the 3.3V USB-to-TTL adapter connects GND -> Pin 6, RX -> Pin 8 (GPIO 14 / TXD), and TX -> Pin 10 (GPIO 15 / RXD), opened at `115200 8N1` (e.g., `picocom -b 115200 /dev/ttyUSB0`), stopping at the `U-Boot>` prompt.

## Problems Solved
1. **Fedora 45 OpenSSL 4.0 `ENGINE` API removal:** Building U-Boot `v2024.10` host signing tools failed with undefined references to `ENGINE_load_public_key`, `ENGINE_finish`, and `ENGINE_free` because OpenSSL 4.0 removed the deprecated `ENGINE` API. Disabling `TOOLS_KWBIMAGE` (which forces `select TOOLS_LIBCRYPTO` in `tools/Kconfig`), `TOOLS_LIBCRYPTO`, and `TOOLS_MKEFICAPSULE` resolved the host link failure cleanly without affecting the target `u-boot.bin` or DTB.
2. **U-Boot `ARCH` variable:** U-Boot keeps both 32-bit and 64-bit ARM code under `arch/arm/`, so `ARCH=arm` (not `ARCH=arm64`) must be exported while `rpi_arm64_defconfig` selects 64-bit ARM internally.
3. **Out-of-tree build flag (`O=build`):** Passed `O=build` to both `rpi_arm64_defconfig` and the parallel build (`make O=build -j$(nproc)`) so the source tree remained clean.
