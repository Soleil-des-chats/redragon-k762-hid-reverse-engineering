# Key remapping

Cable only. Write with report `0x09`, command `0x03`:

`09 03 layer 00 01 00 00 02`, then 512 bytes: 128 entries of 4 bytes. The entry index is the LED index (`column * 6 + row`). The last entry ends in `5a a5`.

| Layer | Content in the captures |
|---|---|
| 0 | Base keys |
| 1 | Fn functions (33 entries used) |
| 2 | A few entries, probably FN2 |
| 3 | Empty |

## Entry types (first byte)

| Byte 0 | Meaning | Example |
|---|---|---|
| `00` | Keyboard: byte 1 is the modifier mask, byte 3 the HID usage | `00 00 00 04` is A, `00 02 00 00` is left Shift, `00 01 00 06` is Ctrl+C |
| `01` | Mouse | `01 01 01 00` captured for a mouse click |
| `02` | Consumer usage in bytes 2-3, high byte first | `02 00 00 cd` is play/pause |
| `0d` | Fn keys | `0d 00 00 00` Fn, `0d 01 00 00` FN2 |
| `07` | Keyboard function | `07 00 00 01` captured for Lock Windows |
| `08` | Seen in Fn layers, meaning not studied | |

Modifier mask: `01` Ctrl, `02` Shift, `04` Alt, `08` Win.

## Vendor commands

Most are key combinations, with the usage in byte 2 instead of byte 3.

| Command | Entry | Sends |
|---|---|---|
| Close window | `00 04 3d 00` | Alt+F4 |
| Lock computer | `00 08 0f 00` | Win+L |
| Execute | `00 08 15 00` | Win+R |
| Zoom | `00 01 2e 00` | Ctrl+= |
| Unzoom | `00 01 2d 00` | Ctrl+- |
| Show desktop | `00 08 07 00` | Win+D |
| Task manager | `00 05 4c 00` | Ctrl+Alt+Delete |
| Cancel | `00 01 1d 00` | Ctrl+Z (US position) |
| Save | `00 01 16 00` | Ctrl+S |
| Lock Windows | `07 00 00 01` | Keyboard function |

## Media and system keys

| Target | Entry |
|---|---|
| Stop | `02 00 00 b7` |
| Home page | `02 00 02 23` |
| Calculator | `02 00 01 92` |
| Mail | `02 00 01 8a` |
| My computer | `02 00 01 94` |
| Brightness + | `02 00 00 6f` |
| Brightness - | `02 00 00 70` |

No read command was seen. Macros are not studied.
