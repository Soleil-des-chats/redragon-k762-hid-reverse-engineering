# Open questions

| Question | How to answer it |
|:--|:--|
| Can palettes be read back? | Capture the vendor software loading a custom colour |
| What does the low nibble of 57 + 2n select? | `0` and `7` are known; capture values 1 to 6 |
| What is `0x82`? | Compare replies across software starts |
| Why did sample B hold effect `0x13` in per-key mode? | Capture while switching to per-key |
| Do writes go to flash? | Per-key colours survived unplugging and power off; check again after a full battery drain |
| Does the wireless ID use the same protocol? | Capture with the dongle |
| What are `5b 00 00` and `08 50 2d` in `0x0b`? | Change screen-related settings and compare captures |
