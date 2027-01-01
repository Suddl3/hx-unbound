# Preset IDs of added blocks

A block's preset ID is the number a preset stores for its model. The unit and HX Edit both look the model up by it, so two projects that use one ID for different blocks can't read each other's presets, and one HX Edit copy can't serve both. This table lists the IDs that projects for firmware 3.80.0 add or take over. Before you add a block, pick an ID that is free here, and add your row.

The stock firmware accepts IDs up to 832. The IDs no stock model has:

- HX Stomp: 147, 148, 181, 380, 381, 382, 383, 572, 605, 768
- Helix Floor: 380, 381, 382, 383, 516, 517, 518, 572, 605, 768
- Free on both: 380, 381, 382, 383, 572, 605, 768

## IDs in use

"Stock" means a Line 6 model has the ID on that unit. "–" means no project listed here uses it. "Fork" is [einkahumor's fork of HX Unbound Floor](https://github.com/einkahumor/hx-unbound-floor/tree/hx-unbound-for-all).

| ID | HX Stomp | Helix Floor |
| --- | --- | --- |
| 147, 148 | an early NAM Lite build; not used by current builds | stock (path input) |
| 181 | Metronome (HXtra, HXtra bass) | stock (output block, in every preset) |
| 380 | MIDI block (HXtra `next`, HXtra bass) | NAM A2 Lite (HX Unbound Floor, HXtra bass) |
| 381 | Phones block (HXtra `next`, HXtra bass) | Metronome (HXtra bass) |
| 382 | Hold Sustain (HXtra `next`, HXtra bass) | Hard Gate Sidechain, mono (fork) |
| 383 | – | NAM A2 Full (HX Unbound Floor) |
| 516 | stock | NAM Lite 16 (HX Unbound Floor, `NAM_LAYERS=1`) |
| 517 | stock (output block) | NAM A2 Full's engine block (HX Unbound Floor) |
| 518 | stock | MIDI block (HXtra bass) |
| 555 | NAM A2 Lite, in place of the stock Xenomorph Fuzz Mono (HX Stomp NAM Lite, HXtra, HXtra bass) | stock; an experiment in HX Unbound Floor (`NAM_555`), never in a builder build |
| 572 | – | NAM Lite 14 (HX Unbound Floor, `NAM_LAYERS=1`) |
| 586, 587 | stock Transient Shaper, mono and stereo, in no stock browser list; HXtra bass lists it | the same |
| 605 | – | Phones block (HXtra bass) |
| 768 | – | NAM Pedal (HX Unbound Floor, `NAM_PEDAL=1`) |
| 834–870 | – | Sidechain blocks (fork), listed below |

## IDs above 832 (Helix Floor)

The stock firmware has two tables with one entry for each ID from 0 to 832, and it uses 833 for "no block". The fork's builds move both tables to free memory, with room up to 872, and raise the checks that go with them (`helix-floor/floor/more_ids.py`). Saved user defaults work for the new IDs too. Builds without this, the stock firmware included, don't know these IDs.

| Sidechain version of | Mono | Stereo |
| --- | --- | --- |
| LA Studio Comp | 834 | 835 |
| Deluxe Comp | 836 | 837 |
| Mutant Filter | 838 | 839 |
| Mystery Filter | 840 | 841 |
| Autofilter | 842 | 843 |
| Autoswell | 844 | 845 |
| Horizon Gate | 846 | 847 |
| Rochester Comp | 848 | 849 |
| Kinky Comp | 850 | 851 |
| Red Squeeze | 852 | 853 |
| 3-Band Comp | 854 | 855 |
| Ampeg Opto Comp | 856 | 857 |
| Ducked Delay | 858 | 859 |
| Dynamix Flanger | 860 | 861 |
| Adriatic Swell | 862 | 863 |
| Vintage Swell | 864 | 865 |
| Noise Gate | 866 | 867 |
| Hard Gate | 382 | 868 |
| Transient Shaper | 869 | 870 |

## What follows from it

- NAM, Metronome, MIDI and Phones blocks have different IDs on the Stomp and the Floor. A preset that holds one doesn't carry it over to the other unit unless the editor translates the ID.
- An HX Edit copy patched for one unit's build doesn't fit the other unit: on the Floor, the Stomp's Metronome ID is the output block.
- HXtra bass's development builds for the Floor had the Phones block on 517 until December 30, 2026. A preset with a Phones block from one of them doesn't belong on a build with NAM A2 Full.
- The fork's builds until January 1, 2027 had five Sidechain blocks on IDs HXtra bass uses: Noise Gate on 381 and 605, Hard Gate stereo on 518, and Transient Shaper on 586 and 587. A preset with one of them comes up with no blocks at all on the fork's later builds (tried on a Helix Floor).
- Presets already store these IDs. A block that has been released keeps its ID.

## Sources

The free IDs were read from the static model tables (Entry 0) of the stock 3.80.0 files for the HX Stomp and the Helix Floor. The projects' IDs come from their code, as of December 30, 2026: `PRESET_ID` in `tools/patch_*.py` ([HXtra](https://github.com/wisemandenny/hxtra), [HXtra bass](https://github.com/muetze-online/hxtra-bass)), and [EDITOR.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/EDITOR.md), [issue #68](https://github.com/Suddl3/hx-unbound-floor/issues/68) and `helix-floor/floor/` (HX Unbound Floor). The fork's IDs come from `stage_sidechain.py` and `more_ids.py` in its `helix-floor/floor/`, and 586 and 587 of HXtra bass from its `tools/patch_transient_shaper.py`, as of January 1, 2027. The Helix LT and Helix Rack have the same free IDs as the Helix Floor (read from their stock 3.80.0 files), and the fork's builds for them use the Floor's IDs. The HX Stomp XL and HX Effects aren't covered yet; rows and columns for them are welcome.
