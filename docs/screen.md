# Screen

The screen is 240x135 pixels. Images are sent over the cable with report `0x09`.

| Step | Header | Data |
|---|---|---|
| Begin | `09 0d 00 00 01 00 05 00` | `40`, frame count (2 bytes), delay in ms (2 bytes) |
| Pixels | `09 0c 00 frame chunk 00 len_lo len_hi` | Up to 512 bytes |
| End | `09 0d 00 00 01 00 05 00` | `00`, frame count, delay |

Counts and delays are little-endian. Pixels are RGB565, high byte first, row by row from the top left.

A frame is 64,800 bytes: 126 chunks of 512 bytes and one of 288. The vendor software leaves about 75 ms between chunks, so 40 frames take about 6.5 minutes. No replies are read.

## Observed

The vendor software turned a 498x281, 51 frame GIF into 240x135, 40 frames at 100 ms. The limits of the keyboard itself are not known.

Screen upload over the 2.4G dongle is not possible: use the cable. The vendor software refuses it; it has not been verified whether the keyboard itself would block it.
