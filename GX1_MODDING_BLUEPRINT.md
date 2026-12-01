# Panasonic Lumix DMC-GX1 - Reverse Engineering & Modding Blueprint

- **Firmware**: `GX1__V11.bin` (v1.10, 15599104 bytes)
- **MD5 (@0x040)**: `0bef550abc474660ce2d9e962aa0585a` (verified)
- **SHA-256 roundtrip**: `75725a6876702909dbd6396527113f5a6e40187a34369624be30844cdeb302cf`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **6 851 functions** (99.94% clean, 276 191 lines, 6.48 MB)

## Partitions (2)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `program` | `0x600` | `0xe80000` (14848 KB) | `0x00000000` |
| `01` | `eep` | `0xe80600` | `0x60000` (384 KB) | `0x00fa0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: GX1 v1.10 ===
Partitions: 2
Program VMA (detected): 0x40000000
Free Code Cave (0xFF) : 0xe7fb2c..0xe7ffff (1.2 KB)
  DMC-          -> 0x245138:"DMC-GF1"
  .upd          -> 0xa206a1:"{a:\\%s.upd", 0xa206ac:"a:\\%se.upd"
  .AHX          -> 0x2303fe:"A:\\GX1.AHX", 0x23040a:"A:\\GX1E.AHX"
  FIRMWARE.BIN  -> 0x254935:"B:\\FIRMWARE.BIN", 0x254945:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x254917:"@B:\\ROMDATA.BIN", 0x254926:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x22e1ab:"@B:\\SETUP.ADJ", 0x22e1b9:"A:\\SETUP.ADJ"
  .RW2          -> 0x222744:".RW2", 0x25928c:".RW2", 0x2597cf:".RW2"
  .RAW          -> 0x22274a:".RAW", 0x259286:".RAW", 0x2597d5:".RAW"
  AVCHD         -> 0x639940:"PRIVATE\\AVCHD\\BDMV\\STREAM\\", 0x9ffdd5:"Lumix.AVCHD.DSC.", 0x9fffe0:"{AVCHD_ROOT"
```
