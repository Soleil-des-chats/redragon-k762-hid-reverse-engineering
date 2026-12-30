# Hardware

| Item | Value |
|:--|:--|
| Model | Redragon Terraflare K762 Pro |
| Wired USB ID | `258a:019d` (SINO WEALTH) |
| Wireless ID listed in vendor `KB.ini` | `258a:0150`, see `wireless.md` |
| LED matrix | 21 columns x 6 rows (126 positions) |
| Named keys mapped | 105 |
| Screen | Date and time set with `0x0b` |

## HID interfaces

| Interface | Content |
|:--|:--|
| 0 | Boot keyboard |
| 1 | System, consumer, NKRO, mouse and vendor collections |

Lighting uses interface 1, usage page `0xFF02`, usage `0x0002`, report ID 9: 7-byte input, 519-byte feature report (520 with the ID).
