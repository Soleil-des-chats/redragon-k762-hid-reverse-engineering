# Redragon K762 HID reverse engineering

Research notes and technical data for the keyboard's RGB lighting (wired, `258a:019d`).

**Work in progress.**

## Status

| Area | State |
|:--|:--|
| Config read, write, restore | Confirmed on the keyboard |
| Per-key and solid colour | Confirmed |
| Effects, brightness, speed | Confirmed |
| Live colours (`0x08`) | Confirmed |
| Date and time (`0x0b`) | Confirmed |
| OpenRGB support | Builds and works, including Direct mode |
| udev rule | Confirmed |
| 2.4G dongle: settings and effect colours | Working, see `docs/wireless.md` |
| Screen upload (cable) | Working, see `docs/screen.md` |
| Key remapping (cable, base layer) | Decoded, see `docs/keymap.md` |
| Bluetooth, macros | Not studied |
| 2.4G dongle: per-key and live colours | Working, see `docs/wireless.md` |

## To do

- [x] Build and test OpenRGB support
- [x] Test setting the clock from Linux
- [x] Map the per-effect settings
- [x] Write screen image over USB
- [x] Write screen image over 2.4G dongle (Not possible)
- [ ] Find a way to read the colour palettes
- [ ] Check whether writes go to flash memory

## Documentation

| Document | Content |
|:--|:--|
| [Hardware](docs/hardware.md) | Identifiers, interfaces, matrix |
| [HID descriptors](docs/hid-descriptors.md) | Decoded reports |
| [Protocol](docs/protocol.md) | Packet format and commands |
| [Transactions](docs/transactions.md) | Sequences and setup packets |
| [Config block](docs/config-block.md) | 128-byte map with samples |
| [Effects](docs/effects.md) | Firmware effect numbers |
| [Key map](docs/key-map.md) | LED indices and matrix |
| [Method](docs/method.md) | How the data was obtained |
| [Capture guide](docs/capture-guide.md) | Reproducing the captures |
| [Test matrix](docs/test-matrix.md) | What has been verified |
| [Open questions](docs/open-questions.md) | What is still unknown |
| [Safety](docs/safety.md) | Risks |

Raw data is in [`data/`](data): descriptors, config and palette samples, CSV tables.

## Warning

`258a` vendor and product IDs are reused between keyboards with different firmware. Sending this protocol to another model may damage it. This project is not affiliated with Redragon.
