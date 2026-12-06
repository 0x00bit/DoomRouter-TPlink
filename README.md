# DoomRouter — Dedicated Doom ASCII Firmware for TP-Link TL-WR941ND v5

Transform a **TP-Link TL-WR941ND v5** Wi-Fi router (Qualcomm Atheros AR9341, ~535 MHz MIPS 74Kc big-endian, **32 MB RAM**, **4 MB SPI NOR flash**) into a dedicated **Doom ASCII** gaming appliance over SSH.

No web browser, no LuCI, no Wi-Fi stack, no `/tmp` workaround — the router itself executes Doom on its MIPS CPU, renders ASCII/ANSI frames directly over SSH, and stores both the game binary and all 9 Episode 1 Shareware levels permanently in its 4 MB flash.

---

## Honorable Mentions & Credits

- **Wojciech Graj — Creator of [`doom-ascii`](https://github.com/wojciech-graj/doom-ascii):** Huge credit and honorable mention to Wojciech Graj for building the original `doom-ascii` terminal port of Doom that powers this project. This firmware builds directly on `doom-ascii` v0.3.2 with MIPS big-endian fixes and SSH bandwidth optimizations.
- **ozkl — [`doomgeneric`](https://github.com/ozkl/doomgeneric):** The portable Doom abstraction layer that `doom-ascii` is built upon.
- **id Software:** Creators of *DOOM* (1993) and the freely redistributable Shareware `doom1.wad` (v1.9).
- **OpenWrt Project:** Proven AR9341/TL-WR941ND v5 Linux 4.9.243 kernel support, `swconfig`, `mtd`, and `mktplinkfw` firmware utilities.
- **Dropbear SSH, BusyBox, musl libc, SquashFS-tools, and Zig:** Enabling a tiny, modern Ed25519 SSH appliance cross-compiled cleanly for big-endian MIPS32r2.

---

## Verified Hardware & Firmware Specs

| Component | Verified Value |
|---|---|
| **Target Device** | TP-Link TL-WR941N/ND v5 (`hw_id = 0x09410005`, `hw_rev = 1`) |
| **CPU / SoC** | Qualcomm Atheros AR9341 rev 1 — MIPS 74Kc V4.12 (big-endian, soft-float, ~535 MHz) |
| **RAM** | 32 MB total (`27.2 MB` Linux usable) — **`doom-ascii` uses ~2.6 MB RSS**, **Dropbear uses ~324 KB RSS** (~18–20 MB free during gameplay) |
| **Flash Layout (4 MB)** | `mtd0` `u-boot` (128 KB, untouched) + `mtd5` `firmware` (3,904 KB) + `mtd4` `art` (64 KB, untouched) |
| **Firmware Size** | **3,145,732 B (3.00 MB)** sysupgrade (`1.30 MB` kernel + `1.68 MB` XZ SquashFS rootfs with 22 files) |
| **Writable Flash Free** | **~768 KB free JFFS2** (`mtd3` `rootfs_data`, 12 erase blocks — up from 48 KB on stock OpenWrt 18.06.9) |
| **WAD Embedded** | Official Shareware `doom1.wad` v1.9 (all 9 Episode 1 levels, 125 unused audio lumps zeroed → 933 KB XZ) |
| **Running Daemons** | Only **3 processes**: custom C PID 1 (`/sbin/init`), `udhcpc`, and Dropbear 2024.86 SSH |

---

## Quick Start

### 1. Flash the Firmware (from existing OpenWrt)
```sh
./scripts/flash_router.sh out/doomrouter-tl-wr941nd-v5-sysupgrade.bin 192.168.15.16
```
> Only writes `mtd5` (`firmware`), leaving `u-boot` (`mtd0`) and `art` (`mtd4`) untouched. Do not unplug power during the ~30-second flash.

### 2. Connect & Play Immediately
Wait ~35 seconds for reboot and DHCP (`br-lan` bridges all 5 Ethernet ports, advertises hostname **`doomrouter`**, and falls back to `192.168.1.1/24` if no DHCP server responds).

If your machine previously connected to OpenWrt on the same IP, remove the old RSA host key first:
```sh
ssh-keygen -R 192.168.15.16
ssh -i keys/doomrouter_ed25519 root@192.168.15.16
```

Interactive SSH login launches **Doom ASCII** immediately. Press `Ctrl+C` or quit Doom to access the console menu (display modes, `/bin/sh` maintenance shell, or reboot).

### Controls
| Action | Key |
|---|---|
| Move Forward / Backward | `Up` / `Down` Arrow |
| Turn Left / Right | `Left` / `Right` Arrow |
| Strafe Left / Right | `,` / `.` |
| Fire | `Space` |
| Use / Open Door | `E` |
| Sprint / Run | `]` |
| Select Weapon | `1` – `7` |
| Menu / Confirm / Exit | `Esc` / `Enter` / `Ctrl+C` |

---

## What Was Modified in `doom-ascii`

To make [`doom-ascii`](https://github.com/wojciech-graj/doom-ascii) run smoothly on a big-endian MIPS router over SSH:
- **Big-endian MIPS color fix (`doomgeneric_ascii.c`):** Replaced bitfield `struct color_t` and host-endian `& 0x00FFFFFF` mask (which masked out the blue channel on big-endian MIPS) with explicit `uint8_t b, g, r, a` and endian-safe RGB packing.
- **SSH input fix (`doomgeneric_ascii.c`):** Fixed `read(2, ...)` (`stderr`) to `read(STDIN_FILENO, ...)`, mapped `\r` → `KEY_ENTER` and `DEL`/`BS` → `KEY_BACKSPACE`, switched to one-time raw `termios` setup with clean signal restoration (`SIGINT`/`SIGTERM`/`SIGHUP`), and used `CLOCK_MONOTONIC`.
- **SSH bandwidth & CPU optimization:** Added cell-level frame diffing (skips unchanged cells), compact decimal SGR output, `-color256` (xterm 256-color), `-halfwidth` (`80×50`), and `-fps <N>` frame pacing.
- **Audio-stripped WAD compatibility (`s_sound.c`):** Guarded `S_ChangeMusic()` for zero-length music stubs so stripping the 125 unused audio lumps from `doom1.wad` works with zero errors.

---

## Project Layout

| Path | Description |
|---|---|
| `out/doomrouter-tl-wr941nd-v5-sysupgrade.bin` | Flashable sysupgrade firmware (3.00 MB) |
| `out/doomrouter-tl-wr941nd-v5-factory.bin` | Full `0x3c0000` TP-Link TFTP/factory recovery image |
| `out/SHA256SUMS` | Verified SHA-256 checksums for output images |
| `backups/` | Preserved original dumps of `mtd0` (`u-boot`), `mtd4` (`art`), and `mtd5` (OpenWrt 18.06.9) |
| `keys/` | Dedicated Ed25519 SSH keypair baked into the firmware |
| `doom-ascii/` | Patched `doom-ascii` source code |
| `src/doom_init.c` | Minimal C PID 1 init & Dropbear supervisor |
| `rootfs_overlay/` | Boot scripts (`/etc/preinit`, `/etc/rc.boot`, `/etc/udhcpc.script`) and `/usr/bin/doom-shell` |
| `scripts/` | Build, WAD-stripping, and guided flashing scripts (`Makefile` drives full rebuild) |
| `docs/INSTALL_AND_RECOVERY.md` | Detailed flashing instructions + SSH, TFTP, and 3.3V UART serial recovery guides |
| `docs/ARCHITECTURE.md` | Full technical report (bare-metal vs. minimal Linux analysis, flash/RAM/CPU budgets, boot flow) |

---

## Rebuilding from Source

```sh
make all
```

---

## Documentation & Recovery

- **Installation & Unbricking Guide:** [docs/INSTALL_AND_RECOVERY.md](docs/INSTALL_AND_RECOVERY.md)
- **Technical Architecture & Resource Report:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## License

- `doom-ascii` and Doom engine source modifications are licensed under **GPL-2.0** (see `doom-ascii/LICENSE`).
- Shareware `doom1.wad` is copyright id Software (freely redistributable shareware episode).
