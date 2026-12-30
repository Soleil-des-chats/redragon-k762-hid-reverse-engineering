# 2.4G dongle protocol

Dongle `258a:0150`, interface 1, usage page `0xFF02`. It has no report `0x09`.
Commands use report `0x13`, 20 bytes, sent as HID output reports.

| Byte | Meaning |
|---|---|
| 0 | `13` |
| 1 | Command |
| 2 | Number of pieces |
| 3 | Piece index, from 0 |
| 4 | Data bytes used (0 to 14) |
| 5-18 | Data |
| 19 | In sent packets: sum of bytes 0-18, low 8 bits |

Config read replies have a different last byte (plain sum + `0x52` in the samples). Its rule is unknown.

| Command | Pieces | Content | Wired equivalent |
|---|---|---|---|
| `0x04` | 10 | Write config (128 bytes) | `0x04` |
| `0x44` | 1 request, 10 replies | Read config | `0x84` |
| `0x09` | 37 | Effect colour palettes (512 bytes) | `0x0a` |
| `0x0b` | 1 | Date and time | `0x0b` |
| `0x02` | 27 | Per-key colours (378 bytes), followed by config write | `0x06` |
| `0x88` | Varies | Live colours, not saved | `0x08` |
| `0x07`, `0x05` | 1 | Sent when the vendor software opens; meaning unknown | |

A read request is first echoed with length 0, then the data pieces follow.

## Per-key colours (`0x02`)

Same data as wired: 126 red, 126 green, then 126 blue bytes. Set config byte 9 to `1` and byte 10 to `0x15`.

## Live colours (`0x88`)

The data is a list of groups: `R G B count index...`. Each group lights `count` keys with one colour. Keys not listed are off.

Byte 4 differs from other commands: it is `0x10` plus the number of data bytes (up to 14). A group can continue into the next piece.

## Tested from Linux

Config read, static colour, effect, effect colour, brightness, per-key colours, live colours and clock.
