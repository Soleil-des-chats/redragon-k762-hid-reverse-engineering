# Effects

Firmware numbers, observed on the keyboard. French names are from the vendor software; English names are translations.

| Firmware | Vendor name | Description |
|--:|:--|:--|
| 0 | Désactivé | Off |
| 1 | Fixe | Static |
| 2 | Respiration | Breathing |
| 3 | Arc-en-ciel | Rainbow |
| 4 | Éloignement clignotant | Flash away |
| 5 | Gouttes de pluie | Raindrops |
| 6 | not listed | Broken: glitched |
| 7 | Reflets d'ondulations | Ripples |
| 8 | Étoiles scintillantes | Twinkling stars |
| 9 | not listed | Broken: glitched |
| 10 | Serpent rétro | Retro snake |
| 11 | Flux néon | Neon stream |
| 12 | Réaction | Reactive |
| 13 | Onde sinusoïdale | Sine wave |
| 14 | not listed | Broken: still multicolour |
| 15 | Moulinet rotatif | Pinwheel |
| 16 | Cascade multicolore | Colour waterfall |
| 17 | Floraison | Blossom |
| 18 | not listed | Broken: freezes the keyboard |

## Settings

Brightness and speed are offered for the effects in the vendor software. A colour and a multicolour option are offered for 2, 4, 5, 7, 8, 10, 11, 12 and 13.

## Colour values

| Value | Colour with the default palette |
|---|---|
| 0 | Red |
| 1 | Green |
| 2 | Blue |
| 3 | Yellow |
| 4 | Magenta |
| 5 | Cyan |
| 6 | White |
| 7 | Multicolour |

Tested on Breathing (effect 2). Other effects with a colour option are expected to match.

Do not select 18: unplug and replug the keyboard if it freezes. `0x15` (21) is *Personnalisé* (per-key).
