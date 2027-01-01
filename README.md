# Redragon K762 HID Reverse Engineering

Research notes and technical data for the keyboard's RGB lighting and HID protocol (wired, `258a:019d`).

**Work in progress.**

## About this project

This repository is dedicated to **reverse engineering and documenting the Redragon K762 HID protocol**.

It contains research notes, captured USB traffic, decoded packet structures, configuration maps, and technical documentation describing how the keyboard communicates with the host.

**This is a reverse-engineering project, not a software application.**

There is currently no standalone control software, executable, or published binary included in this repository. The focus is on understanding and documenting the protocol.

If you want to control your keyboard, see the related projects below.

### Controlling your keyboard

There are currently two related projects:

- **[OpenRGB – Experimental K762 support](https://github.com/Soleil-des-chats/OpenRGB/)**

  An experimental, work-in-progress OpenRGB implementation supporting the keyboard's RGB lighting.

  The implementation is not fully up to date and is currently somewhat outdated. It also does not provide complete 2.4 GHz dongle support.

- **[TerraTerra](https://github.com/Soleil-des-chats/TerraTerra)**

  A planned, general-purpose HID configuration application designed to support multiple keyboards and devices.

  Its goal is to provide a unified interface for configuring compatible HID devices, rather than being limited to a single keyboard model.

  Planned features include:
  - RGB lighting control
  - Key remapping
  - Screen control and image uploads
  - Clock and date configuration

  The Redragon K762 is one of the devices being targeted, with support based on the reverse-engineering work documented in this repository.

  **Note:** Development has not been published yet. The repository is currently empty, with no source code or binaries available.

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

Raw data is available in [`data/`](data): descriptors, config and palette samples, CSV tables.

## Warning

`258a` vendor and product IDs are reused between keyboards with different firmware. Sending this protocol to another model may damage it.

The findings documented here are specific to the tested hardware and firmware. Do not assume compatibility with other keyboards sharing the same USB identifiers.

This project is not affiliated with Redragon.
