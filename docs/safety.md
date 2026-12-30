# Safety

- `258a` IDs are shared by unrelated firmware. OpenRGB disables some Sinowealth keyboard detectors after bricked devices.
- Match interface 1, usage page `0xFF02`, usage `0x0002`, then require the `5a a5` marker before writing. This lowers risk and does not prove compatibility.
- Back up the config first and modify only understood bytes.
- Never send effect 18: it freezes the keyboard until replugged.
- Writing the palette table replaces every effect's colours.
- Avoid high-rate writes with `0x04`, `0x06` and `0x0a` while flash behaviour is unknown.
- For animation use `0x08`, which leaves the saved lighting unchanged.
- The udev `uaccess` rule lets any program in the logged-in session open the raw HID interfaces.
