# Panasonic Lumix DMC-GX1 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (6,851 functions / 276,191 lines of C)** for the **Panasonic Lumix DMC-GX1** (Micro Four Thirds, Venus Engine FHD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD `encMode=2` Encryption Verified Bit-for-Bit**:
  - Block cipher: **AES-128-CBC** (per-model 128-bit key, 16-byte IV at `@0x080..0x08F`).
  - MD5 verified (`@0x040`): `0bef550abc474660ce2d9e962aa0585a`.
  - Roundtrip verified: `SHA-256 = 75725a6876702909dbd6396527113f5a6e40187a34369624be30844cdeb302cf`.
- **Full C Decompilation Included (`decompiled/gx1_program_all.c`)**:
  - `00_program.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **6,851 functions** decompiled (**99.94% clean**, **276,191 lines of C**, ~6.48 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 2 Partitions Extracted (`decrypted_partitions/`)** (`00_program.bin` + `01_eep.bin`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/gx1_program_all.c` | Full Ghidra 12.2 C decompilation of `00_program.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 2 extracted partitions + `partitions.json` |
| `GX1__V11.bin` / `GX1__V11_DECRYPTED.bin` | Official & decrypted v1.10 firmware images |
| `GX1_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info GX1__V11.bin
node lumix_fw_tool.mjs decrypt GX1__V11.bin GX1__V11_DECRYPTED.bin
node lumix_fw_tool.mjs scan GX1__V11_DECRYPTED.bin
node lumix_fw_tool.mjs unpack GX1__V11_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack GX1__V11_DECRYPTED.bin decrypted_partitions GX1_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt GX1_MOD_DEC.bin GX1_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/00_program.bin gx1_program.elf auto
```
