# Preset IDs of added blocks

A block's preset ID is the number a preset stores for its model. The unit and HX Edit both look the model up by it, so two projects that use one ID for different blocks can't read each other's presets, and one HX Edit copy can't serve both. This table lists the IDs that projects for firmware 3.80.0 add or take over. Before you add a block, pick an ID that is free here, and add your row.

The stock firmware accepts IDs up to 832. The IDs no stock model has:

- HX Stomp: 147, 148, 181, 380, 381, 382, 383, 572, 605, 768
- Helix Floor: 380, 381, 382, 383, 516, 517, 518, 572, 605, 768
- Free on both: 380, 381, 382, 383, 572, 605, 768

## IDs in use

"Stock" means a Line 6 model has the ID on that unit. "–" means no project listed here uses it.

| ID | HX Stomp | Helix Floor |
| --- | --- | --- |
| 147, 148 | an early NAM Lite build; not used by current builds | stock (path input) |
| 181 | Metronome (HXtra, HXtra bass) | stock (output block, in every preset) |
| 380 | MIDI block (HXtra `next`, HXtra bass) | NAM A2 Lite (HX Unbound Floor, HXtra bass) |
| 381 | Phones block (HXtra `next`, HXtra bass) | Metronome (HXtra bass) |
| 382 | Hold Sustain (HXtra `next`, HXtra bass) | – |
| 383 | – | NAM A2 Full (HX Unbound Floor) |
| 516 | stock | NAM Lite 16 (HX Unbound Floor, `NAM_LAYERS=1`) |
| 517 | stock (output block) | NAM A2 Full's engine block (HX Unbound Floor) |
| 518 | stock | MIDI block (HXtra bass) |
| 555 | NAM A2 Lite, in place of the stock Xenomorph Fuzz Mono (HX Stomp NAM Lite, HXtra, HXtra bass) | stock; an experiment in HX Unbound Floor (`NAM_555`), never in a builder build |
| 572 | – | NAM Lite 14 (HX Unbound Floor, `NAM_LAYERS=1`) |
| 605 | – | Phones block (HXtra bass) |
| 768 | – | NAM Pedal (HX Unbound Floor, `NAM_PEDAL=1`) |

## What follows from it

- NAM, Metronome, MIDI and Phones blocks have different IDs on the Stomp and the Floor. A preset that holds one doesn't carry it over to the other unit unless the editor translates the ID.
- An HX Edit copy patched for one unit's build doesn't fit the other unit: on the Floor, the Stomp's Metronome ID is the output block.
- HXtra bass's development builds for the Floor had the Phones block on 517 until December 30, 2026. A preset with a Phones block from one of them doesn't belong on a build with NAM A2 Full.
- Presets already store these IDs. A block that has been released keeps its ID.

## Sources

The free IDs were read from the static model tables (Entry 0) of the stock 3.80.0 files for the HX Stomp and the Helix Floor. The projects' IDs come from their code, as of December 30, 2026: `PRESET_ID` in `tools/patch_*.py` ([HXtra](https://github.com/wisemandenny/hxtra), [HXtra bass](https://github.com/muetze-online/hxtra-bass)), and [EDITOR.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/EDITOR.md), [issue #68](https://github.com/Suddl3/hx-unbound-floor/issues/68) and `helix-floor/floor/` (HX Unbound Floor). The HX Stomp XL, HX Effects, Helix LT and Helix Rack aren't covered yet; rows and columns for them are welcome.
