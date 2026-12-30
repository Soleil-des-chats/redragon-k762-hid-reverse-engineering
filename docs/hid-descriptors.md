# HID descriptors

Decoded from the raw dumps in [`data/descriptors`](../data/descriptors), read through hidraw. Payload sizes exclude the report ID.

| Interface | Usage page | Usage | Report ID | Type | Payload bytes |
|--:|--:|--:|--:|:--|--:|
| 0 | `0x0001` | `0x0006` | - | input | 8 |
| 0 | `0x0001` | `0x0006` | - | output | 1 |
| 1 | `0x0001` | `0x0080` | 1 | input | 1 |
| 1 | `0x000C` | `0x0001` | 2 | input | 2 |
| 1 | `0xFF02` | `0x0001` | 3 | input | 3 |
| 1 | `0x0001` | `0x0006` | 4 | input | 15 |
| 1 | `0xFF00` | `0x0001` | 5 | feature | 5 |
| 1 | `0xFF00` | `0x0001` | 6 | feature | 1031 |
| 1 | `0xFF02` | `0x0002` | 9 | input | 7 |
| 1 | `0xFF02` | `0x0002` | 9 | feature | 519 |
| 1 | `0x0001` | `0x0002` | 7 | input | 7 |

## Notes

- Report 9 on interface 1 carries the lighting protocol.
- Report 6 (1031 bytes) was the first suspected lighting channel. Captures ruled it out. Its purpose is unknown.
- Report 5 (5 bytes, feature) has not been studied.
