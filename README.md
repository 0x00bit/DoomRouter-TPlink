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
