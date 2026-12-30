# Config block

128 bytes, read with `0x84`, written with `0x04`. Raw samples are in [`data/samples`](../data/samples).

| Sample | Origin |
|:--|:--|
| A | Read from the keyboard, static effect selected, displayed black |
| B | Reply to the vendor software before it changed the static colour |
| C | Block the vendor software wrote back |

## Differences

- A to B: 9 (`00` to `01`), 10 (`01` to `13`), 55 (`25` to `00`), 58 (`00` to `0f`), 59 (`40` to `00`), 70 (`0a` to `14`), 89 (`47` to `07`)
- B to C: 9 (`01` to `00`), 10 (`13` to `01`), 58 (`0f` to `14`), 59 (`00` to `40`), 89 (`07` to `47`)

## Observations

- Sample A has `00` as static brightness (offset 58), the likely reason static looked black. Static colour works once a brightness is set and the palette is written.
- Sample B has offset 9 = 1 with offset 10 = `0x13`, not the `0x15` seen for per-key elsewhere. Unexplained.
- Brightness and colour choice bytes for effects above 17 follow the same pattern, but those effects were not validated.

## Byte map

Meanings of per-effect slots are extrapolated from the tested offsets to all effect numbers.

| Offset | A | B | C | Meaning |
|--:|:-:|:-:|:-:|:--|
| 0 | `00` | `00` | `00` | unknown |
| 1 | `03` | `03` | `03` | unknown |
| 2 | `03` | `03` | `03` | unknown |
| 3 | `00` | `00` | `00` | unknown |
| 4 | `00` | `00` | `00` | unknown |
| 5 | `00` | `00` | `00` | unknown |
| 6 | `13` | `13` | `13` | unknown |
| 7 | `04` | `04` | `04` | unknown |
| 8 | `0b` | `0b` | `0b` | unknown |
| 9 | `00` | `01` | `00` | mode class: 0 built-in, 1 per-key |
| 10 | `01` | `13` | `01` | effect number |
| 11 | `20` | `20` | `20` | unknown |
| 12 | `01` | `01` | `01` | unknown |
| 13 | `01` | `01` | `01` | unknown |
| 14 | `00` | `00` | `00` | unknown |
| 15 | `02` | `02` | `02` | unknown |
| 16 | `04` | `04` | `04` | unknown |
| 17 | `00` | `00` | `00` | unknown |
| 18 | `00` | `00` | `00` | unknown |
| 19 | `00` | `00` | `00` | unknown |
| 20 | `00` | `00` | `00` | unknown |
| 21 | `00` | `00` | `00` | unknown |
| 22 | `00` | `00` | `00` | unknown |
| 23 | `99` | `99` | `99` | unknown |
| 24 | `06` | `06` | `06` | unknown |
| 25 | `00` | `00` | `00` | unknown |
| 26 | `00` | `00` | `00` | unknown |
| 27 | `00` | `00` | `00` | unknown |
| 28 | `00` | `00` | `00` | unknown |
| 29 | `00` | `00` | `00` | unknown |
| 30 | `00` | `00` | `00` | unknown |
| 31 | `00` | `00` | `00` | unknown |
| 32 | `00` | `00` | `00` | unknown |
| 33 | `00` | `00` | `00` | unknown |
| 34 | `01` | `01` | `01` | unknown |
| 35 | `00` | `00` | `00` | unknown |
| 36 | `04` | `04` | `04` | unknown |
| 37 | `04` | `04` | `04` | unknown |
| 38 | `35` | `35` | `35` | unknown |
| 39 | `00` | `00` | `00` | unknown |
| 40 | `00` | `00` | `00` | unknown |
| 41 | `00` | `00` | `00` | unknown |
| 42 | `00` | `00` | `00` | unknown |
| 43 | `00` | `00` | `00` | unknown |
| 44 | `00` | `00` | `00` | unknown |
| 45 | `04` | `04` | `04` | unknown |
| 46 | `04` | `04` | `04` | unknown |
| 47 | `00` | `00` | `00` | unknown |
| 48 | `00` | `00` | `00` | unknown |
| 49 | `00` | `00` | `00` | unknown |
| 50 | `63` | `63` | `63` | unknown |
| 51 | `01` | `01` | `01` | unknown |
| 52 | `01` | `01` | `01` | unknown |
| 53 | `01` | `01` | `01` | unknown |
| 54 | `00` | `00` | `00` | unknown |
| 55 | `25` | `00` | `00` | unknown |
| 56 | `ff` | `ff` | `ff` | unknown |
| 57 | `ff` | `ff` | `ff` | unknown |
| 58 | `00` | `0f` | `14` | effect 1: brightness |
| 59 | `40` | `00` | `40` | effect 1: speed (high), colour choice (low) |
| 60 | `14` | `14` | `14` | effect 2: brightness |
| 61 | `47` | `47` | `47` | effect 2: speed (high), colour choice (low) |
| 62 | `14` | `14` | `14` | effect 3: brightness |
| 63 | `47` | `47` | `47` | effect 3: speed (high), colour choice (low) |
| 64 | `14` | `14` | `14` | effect 4: brightness |
| 65 | `47` | `47` | `47` | effect 4: speed (high), colour choice (low) |
| 66 | `14` | `14` | `14` | effect 5: brightness |
| 67 | `47` | `47` | `47` | effect 5: speed (high), colour choice (low) |
| 68 | `14` | `14` | `14` | effect 6: brightness |
| 69 | `47` | `47` | `47` | effect 6: speed (high), colour choice (low) |
| 70 | `0a` | `14` | `14` | effect 7: brightness |
| 71 | `47` | `47` | `47` | effect 7: speed (high), colour choice (low) |
| 72 | `14` | `14` | `14` | effect 8: brightness |
| 73 | `47` | `47` | `47` | effect 8: speed (high), colour choice (low) |
| 74 | `14` | `14` | `14` | effect 9: brightness |
| 75 | `47` | `47` | `47` | effect 9: speed (high), colour choice (low) |
| 76 | `14` | `14` | `14` | effect 10: brightness |
| 77 | `47` | `47` | `47` | effect 10: speed (high), colour choice (low) |
| 78 | `14` | `14` | `14` | effect 11: brightness |
| 79 | `47` | `47` | `47` | effect 11: speed (high), colour choice (low) |
| 80 | `14` | `14` | `14` | effect 12: brightness |
| 81 | `47` | `47` | `47` | effect 12: speed (high), colour choice (low) |
| 82 | `14` | `14` | `14` | effect 13: brightness |
| 83 | `47` | `47` | `47` | effect 13: speed (high), colour choice (low) |
| 84 | `14` | `14` | `14` | effect 14: brightness |
| 85 | `47` | `47` | `47` | effect 14: speed (high), colour choice (low) |
| 86 | `14` | `14` | `14` | effect 15: brightness |
| 87 | `47` | `47` | `47` | effect 15: speed (high), colour choice (low) |
| 88 | `14` | `14` | `14` | effect 16: brightness |
| 89 | `47` | `07` | `47` | effect 16: speed (high), colour choice (low) |
| 90 | `14` | `14` | `14` | effect 17: brightness |
| 91 | `47` | `47` | `47` | effect 17: speed (high), colour choice (low) |
| 92 | `14` | `14` | `14` | unknown |
| 93 | `47` | `47` | `47` | unknown |
| 94 | `14` | `14` | `14` | unknown |
| 95 | `47` | `47` | `47` | unknown |
| 96 | `14` | `14` | `14` | unknown |
| 97 | `17` | `17` | `17` | unknown |
| 98 | `14` | `14` | `14` | unknown |
| 99 | `17` | `17` | `17` | unknown |
| 100 | `14` | `14` | `14` | unknown |
| 101 | `17` | `17` | `17` | unknown |
| 102 | `14` | `14` | `14` | unknown |
| 103 | `17` | `17` | `17` | unknown |
| 104 | `14` | `14` | `14` | unknown |
| 105 | `17` | `17` | `17` | unknown |
| 106 | `14` | `14` | `14` | unknown |
| 107 | `17` | `17` | `17` | unknown |
| 108 | `14` | `14` | `14` | unknown |
| 109 | `17` | `17` | `17` | unknown |
| 110 | `14` | `14` | `14` | unknown |
| 111 | `17` | `17` | `17` | unknown |
| 112 | `14` | `14` | `14` | unknown |
| 113 | `17` | `17` | `17` | unknown |
| 114 | `14` | `14` | `14` | unknown |
| 115 | `17` | `17` | `17` | unknown |
| 116 | `14` | `14` | `14` | unknown |
| 117 | `14` | `14` | `14` | unknown |
| 118 | `14` | `14` | `14` | unknown |
| 119 | `14` | `14` | `14` | unknown |
| 120 | `14` | `14` | `14` | unknown |
| 121 | `14` | `14` | `14` | unknown |
| 122 | `14` | `14` | `14` | unknown |
| 123 | `14` | `14` | `14` | unknown |
| 124 | `14` | `14` | `14` | unknown |
| 125 | `14` | `14` | `14` | unknown |
| 126 | `5a` | `5a` | `5a` | marker 5a |
| 127 | `a5` | `a5` | `a5` | marker a5 |
