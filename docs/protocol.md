# Protocol

All commands are HID feature reports of 520 bytes, zero padded.

```
09 cmd 00 00 01 00 len_lo len_hi  data...
```

| Command | Length | Meaning | Confidence |
|:--|--:|:--|:--|
| `0x84` | 128 | Read config: set report, then get report | Tested |
| `0x04` | 128 | Write config | Tested |
| `0x06` | 378 | Per-key colours | Tested |
| `0x0a` | 512 | Effect colour palettes | Captured, write not yet tested |
| `0x82` | 6 | Read when the vendor software opens | Unknown |
| `0x0b` | 14 | Sent on opening, contains the date | Probably screen clock |

## Config block (`0x04`, `0x84`)

| Offset | Meaning | Confidence |
|:--|:--|:--|
| 9 | 0 built-in effect, 1 per-key | Observed |
| 10 | Effect: 0 off, 1-18, `0x15` per-key | Tested |
| 56 + 2n | Brightness of effect n: 0, 5, 10, 15, 20 | Tested |
| 57 + 2n, high nibble | Speed 0-4 | Tested |
| 57 + 2n, low nibble | Colour choice | Inferred |
| 126-127 | Marker `5a a5` | Observed |

Other offsets are unknown. Change only known bytes and write the rest back as read.

## Per-key frame (`0x06`)

Planar: 126 red bytes, 126 green, 126 blue. Index = column x 6 + row. The vendor mode is selected with offset 9 = 1 and offset 10 = `0x15`.

## Palettes (`0x0a`)

21 bytes per effect (7 RGB colours), effect n at offset 21n, marker `5a a5` at offset 506. Default colours in the captures:

`ff0000 00ff00 0000ff ffff00 ff00ff 00ffff ffffff`

Blocks for effects 0, 6, 9, 14 and 18 and above were zero. Static uses bytes 21-23. The software sends `0x0a`, then `0x84`, then `0x04`.
