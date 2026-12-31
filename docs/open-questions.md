# Open questions

| Question | How to answer it |
|:--|:--|
| Can palettes be read back? | Unknown. The vendor software sends no palette read while loading (only `0x82`, live frames and the clock) |
| What is `0x82`? | Compare replies across software starts |
| Why did sample B hold effect `0x13` in per-key mode? | Capture while switching to per-key |
| Do writes go to flash? | Per-key colours survived unplugging and power off; check again after a full battery drain |
| Last byte of 2.4G read replies | Compare more replies |
| What are `5b 00 00` and `08 50 2d` in `0x0b`? | Change screen-related settings and compare captures |
