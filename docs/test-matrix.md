# Test matrix

As of 30 December 2026, wired mode, one unit.

| Function | Python prototype | OpenRGB |
|:--|:--|:--|
| Read config | Pass | Pass |
| Restore config | Pass | Not implemented |
| Solid colour, per-key | Pass | Pass |
| Effect selection | Pass | Pass |
| Brightness, speed | Pass | Pass |
| Built-in static colour | Pass | Pass |
| Effect colour and multicolour | Pass | Pass |
| Live colours | Pass | Pass (Direct mode) |
| Set date and time | Pass | Not implemented |
| Key remapping | Pass | Not implemented |
| Build | Not applicable | Pass (precompiled headers off) |

## 2.4G dongle

Tested from Linux: config read, static colour, effect, effect colour, brightness, per-key colours, live colours and clock all pass.

OpenRGB driver over the dongle: detection, modes and Direct mode pass.

## Screen

GIF upload from Linux over the cable passes.
