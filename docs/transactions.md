# Transactions

Observed when the vendor software applies a static colour (identical sequence in all three captures).

| Step | Direction | Request | Command | Data |
|--:|:--|:--|:--|:--|
| 1 | Host to device | SET_REPORT (feature, ID 9) | `0x0a` | 512-byte palette table |
| 2 | Host to device | SET_REPORT | `0x84` | read request, length 128 |
| 3 | Device to host | GET_REPORT | `0x84` | header and 128-byte config |
| 4 | Host to device | SET_REPORT | `0x04` | 128-byte config |

## Setup packets

- SET_REPORT: `21 09 09 03 01 00 08 02` (feature report 9, interface 1, 520 bytes)
- GET_REPORT: `a1 01 09 03 01 00 08 02`

## First 24 bytes, red capture

```
0x0a  09 0a 00 00 01 00 00 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0x84  09 84 00 00 01 00 80 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
reply 09 84 00 00 01 00 80 00 00 03 03 00 00 00 13 04 0b 01 13 20 01 01 00 02
0x04  09 04 00 00 01 00 80 00 00 03 03 00 00 00 13 04 0b 00 01 20 01 01 00 02
```

## Sequences used for other operations

| Operation | Sequence |
|:--|:--|
| Change effect, brightness or speed | `0x84`, read, `0x04` |
| Per-key colours | `0x84`, read, `0x06`, `0x04` (config write switches to per-key) |
| Vendor software opening | `0x82` set and get, then `0x0b` |
| Live colours | `0x08`, repeated |

A pause of 50 ms after each report has worked. The minimum delay was not measured.
