# Redragon K762 HID Reverse Engineering

Research notes and technical data for the keyboard's RGB lighting and HID protocol (wired, `258a:019d`).

**Work in progress.**

## About this project

This repository is dedicated to **reverse engineering and documenting the Redragon K762 HID protocol**.

It contains research notes, captured USB traffic, decoded packet structures, configuration maps, and technical documentation describing how the keyboard communicates with the host.

**This is a reverse-engineering project, not a software application.**

There is currently no standalone control software, executable, or published binary included in this repository. The focus is on understanding and documenting the protocol.

If you want to control your keyboard, see the related projects below.


### Attribution

If this research or its findings are used as the basis for software, tools, or other implementations, attribution to this project is appreciated and requested.

Please include a reference to this repository in your project's documentation, README, or credits:

[Redragon K762 HID Reverse Engineering](https://github.com/Soleil-des-chats/redragon-k762-hid-reverse-engineering)

This request applies even when the implementation is independently written and does not directly copy this repository's documentation or code.


### Controlling your keyboard

There are currently two related projects:

- **[OpenRGB – Experimental K762 support](https://github.com/Soleil-des-chats/OpenRGB/)**

  An experimental, work-in-progress OpenRGB implementation supporting the keyboard's RGB lighting.

  The implementation is not fully up to date and is currently somewhat outdated. It also does not provide complete 2.4 GHz dongle support.

- **[TerraTerra](https://github.com/Soleil-des-chats/TerraTerra)**

  A HID configuration application initially developed for the Terraflare Pro keyboard.

  Features include:
  - RGB lighting control
  - Key remapping
  - Screen control and image uploads
  - Clock and date configuration

  Support for other keyboards may be added in the future.

  **Note:** The source code and binaries are not publicly available yet.


## Research progress

![Progress](https://img.shields.io/badge/Progress-71%25-brightgreen)

This is an estimated progress percentage based on the current research checklist. It does not represent the overall completion of keyboard feature support.


## Status

| Area | State |
|:--|:--|
| Config read, write, restore | Confirmed |
| Per-key and solid colour | Confirmed |
| Effects, brightness, speed | Confirmed |
| Live colours (`0x08`) | Confirmed |
| Date and time (`0x0b`) | Confirmed |
| OpenRGB support | Builds and works, including Direct mode |
| udev rule | Confirmed |
| 2.4G dongle: settings and effect colours | Working, see `docs/wireless.md` |
| 2.4G dongle: per-key colours | Working, see `docs/wireless.md` |
| 2.4G dongle: live colours | Working, see `docs/wireless.md` |
| Screen upload (USB cable) | Working, see `docs/screen.md` |
| Screen upload (2.4G dongle) | Not possible |
| Key remapping (USB cable, base layer) | Decoded, see `docs/keymap.md` |
| Key remapping (2.4G dongle) | Not studied |
| Macros (USB cable) | Not studied |
| Macros (2.4G dongle) | Not studied |
| Bluetooth configuration | Not supported |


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
| [Capture guide](docs/capture-guide.md) | Reproducing USB captures |
| [Config block](docs/config-block.md) | 128-byte configuration map with samples |
| [Effects](docs/effects.md) | Firmware effect numbers and parameters |
| [Hardware](docs/hardware.md) | USB identifiers, interfaces and keyboard matrix |
| [HID descriptors](docs/hid-descriptors.md) | Decoded HID descriptors and reports |
| [Key map](docs/key-map.md) | LED indices and keyboard matrix |
| [Keymap](docs/keymap.md) | Key remapping and keymap protocol |
| [Method](docs/method.md) | Reverse-engineering methodology |
| [Open questions](docs/open-questions.md) | Remaining unknowns and research questions |
| [Protocol](docs/protocol.md) | Packet formats and commands |
| [Safety](docs/safety.md) | Protocol risks and precautions |
| [Screen](docs/screen.md) | Screen image upload protocol |
| [Test matrix](docs/test-matrix.md) | Features and verification status |
| [Transactions](docs/transactions.md) | Transaction sequences and setup packets |
| [Wireless](docs/wireless.md) | 2.4 GHz dongle protocol and supported features |

Raw data is available in [`data/`](data): descriptors, config and palette samples, CSV tables.


## Warning

`258a` vendor and product IDs are reused between keyboards with different firmware. Sending this protocol to another model may damage it.

The findings documented here are specific to the tested hardware and firmware. Do not assume compatibility with other keyboards sharing the same USB identifiers.

This project is not affiliated with Redragon.
