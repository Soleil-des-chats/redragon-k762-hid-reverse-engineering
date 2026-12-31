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
| `0x0a` | 512 | Effect colour palettes | Tested (static colour) |
| `0x03` | 512 | Key map, see [keymap.md](keymap.md) | Captured |
| `0x08` | 378 | Live colours, not saved | Tested |
| `0x0c` | up to 512 | Screen pixels, see [screen.md](screen.md) | Tested |
| `0x0d` | 5 | Screen upload begin and end | Tested |
| `0x82` | 6 | Read when the vendor software opens; header byte 2 is `01` | Unknown |
| `0x0b` | 14 | Date and time, sent on opening | Tested |

## Config block (`0x04`, `0x84`)

| Offset | Meaning | Confidence |
|:--|:--|:--|
| 9 | 0 built-in effect, 1 per-key | Observed |
| 10 | Effect: 0 off, 1-18, `0x15` per-key | Tested |
| 56 + 2n | Brightness of effect n: 0, 5, 10, 15, 20 | Tested |
| 57 + 2n, high nibble | Speed: 0 slowest, 4 fastest | Tested |
| 57 + 2n, low nibble | Colour: `0` to `6` select a palette slot, `7` multicolour | Tested |
| 126-127 | Marker `5a a5` | Observed |

Other offsets are unknown. Change only known bytes and write the rest back as read.

## Per-key frame (`0x06`)

Planar: 126 red bytes, 126 green, 126 blue. Index = column x 6 + row. The vendor mode is selected with offset 9 = 1 and offset 10 = `0x15`.

## Palettes (`0x0a`)

21 bytes per effect (7 RGB colours), effect n at offset 21n, marker `5a a5` at offset 506. Default colours in the captures:

`ff0000 00ff00 0000ff ffff00 ff00ff 00ffff ffffff`

Blocks for effects 0, 6, 9, 14 and 18 and above were zero. Static uses bytes 21-23. The software sends `0x0a`, then `0x84`, then `0x04`.

## `0x82`

Request `09 82 01 00 01 00 06 00`. The reply has the same header, then `06 00 00 00 00 7c` in every capture checked. Meaning unknown.

## Live colours (`0x08`)

```
09 08 00 00 01 00 7a 01  R0 G0 B0  R1 G1 B1 ...
```

One RGB triple per LED, 126 LEDs (unlike `0x06`, which is planar). The saved lighting is not changed: it returns about 5 seconds after the last frame. The vendor music mode sent about 16 frames per second.

## Date and time (`0x0b`)

Header `09 0b 00 00 01 00 0e 00`, then 14 bytes:

| Data offset | Meaning |
|:--|:--|
| 0-2 | `5b 00 00`, unknown |
| 3-4 | Year, low byte first |
| 5 | Month |
| 6 | Day |
| 7 | Hour, 0-23 |
| 8 | Minute |
| 9 | Second |
| 10 | Weekday: 0 Sunday to 6 Saturday |
| 11-13 | `08 50 2d`, unknown |

Sunday (0), Wednesday (3) and Thursday (4) were captured. The hour was sent as 0-23 with Windows in both 12-hour and 24-hour format.

Captured payloads are in [`data/samples/clock-packets.hex`](../data/samples/clock-packets.hex). Example, Sunday 3 January 2027, 18:57:03:

`5b 00 00 eb 07 01 03 12 39 03 00 08 50 2d`
