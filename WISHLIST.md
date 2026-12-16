# Wish list

The features the HX Unbound maintainers want for the Helix Floor firmware ([hx-unbound-floor](https://github.com/Suddl3/hx-unbound-floor)) and the editor ([HX Edit Unbound](https://github.com/Suddl3/hx-edit-unbound)). It is a shopping list first and a roadmap second: the technical steps are in the Floor [ROADMAP.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/ROADMAP.md).

## How this works

- **A row here is something the project wants, not a promise or a date.** A row that is next up gets a ⭐.
- **Every feature is optional.** Each one can be switched off, in the [firmware builder](https://suddl3.github.io/hx-unbound-floor/floor-web/) or in a setting.
- **Want something else?** [File a wish](https://github.com/Suddl3/hx-unbound/issues/new?template=wish.yml). Every wish is kept and public under [open wishes](https://github.com/Suddl3/hx-unbound/issues?q=is%3Aissue+is%3Aopen+label%3Awish), but only the ones a maintainer adds appear on this page. [CONTRIBUTING.md](CONTRIBUTING.md#ask-for-a-feature) says how a wish is read.
- **Want to build one?** Comment on its issue, or open one, and follow [CONTRIBUTING.md](CONTRIBUTING.md). Check [RADAR.md](RADAR.md) first in case someone else already has it.
- **Other units** (LT, Rack, Stomp, HX Effects) belong to the people who own them. Their work is in the [project directory](PROJECTS.md), and the [gear roster](ROSTER.md) lists who has which unit.

**Marks:** ✅ yes · 🟡 under way · ⬜ not yet · ❓ not confirmed. "Researched" means someone has looked into how to do it. "On a Floor" means it has run on a real unit. "Live" means anyone can get it, and names the builder or HX Edit version.

## Floor firmware

| Wish | Wanted by | Researched | On a Floor | Live | Link |
|---|---|:-:|:-:|:-:|---|
| NAM captures sorted into categories (amps, pedals, cabs) on the Floor, as HX Edit already does | Suddl3, savedadodo | ⬜ | ⬜ | ⬜ | |
| A sharper, less blocky screen font | Suddl3, savedadodo | ⬜ | ⬜ | ⬜ | |
| Metronome, turned on and off with a long press on Tap Tempo | savedadodo, Suddl3 | ⬜ | ⬜ | ⬜ | [floor#62](https://github.com/Suddl3/hx-unbound-floor/issues/62) |
| Knob lock: a double press locks a NAM block's capture, and no single press resets it | Suddl3, savedadodo | ⬜ | ⬜ | ⬜ | |
| More blocks per path, now that stock amps and drives use less DSP | savedadodo, Suddl3, asked on Discord | ⬜ | ⬜ | ⬜ | |
| Faster DSP code for the rest of the stock models: the 35 of nocaseguy's 59 rewrites not on the Floor yet (more amp parts, reverbs, the Feedbacker, the poly pitch engine) | nocaseguy, Suddl3, Pesketron | ✅ | ⬜ | ⬜ | [floor#27](https://github.com/Suddl3/hx-unbound-floor/pull/27) |
| Background themes chosen on the Floor, in its own settings | savedadodo, Suddl3 | ⬜ | ⬜ | ⬜ | |
| A background of their own for NAM pedal blocks | savedadodo, Suddl3 | ⬜ | ⬜ | ⬜ | related: [floor#58](https://github.com/Suddl3/hx-unbound-floor/pull/58) (NAM amps) |
| Different icons for each NAM block (full, Lite, Pedal) in the chain | savedadodo, headnoodle | ✅ | 🟡 | ⬜ | [floor#71](https://github.com/Suddl3/hx-unbound-floor/pull/71) |
| Choose a visual style on the Floor | headnoodle | ✅ | 🟡 | ⬜ | [floor#71](https://github.com/Suddl3/hx-unbound-floor/pull/71) |
| Powercab volume from the Helix | headnoodle | ❓ | ⬜ | ⬜ | |
| Full NAM played on the second DSP | headnoodle | ✅ | ✅ | ⬜ | [floor#71](https://github.com/Suddl3/hx-unbound-floor/pull/71) |
| A NAM store of its own, apart from the IR slots | headnoodle, Suddl3, savedadodo | ✅ | ✅ | ⬜ | [floor#71](https://github.com/Suddl3/hx-unbound-floor/pull/71), [editor#65](https://github.com/Suddl3/hx-edit-unbound/pull/65) |
| One slot per capture holding all its versions (full, Lite, Pedal), and a store that grows past 128 | headnoodle, Suddl3 | ⬜ | ⬜ | ⬜ | |
| A metronome block to place in a preset (separate from the Tap Tempo long-press metronome) | savedadodo | ⬜ | ⬜ | ⬜ | |
| More than one split per path | savedadodo | ⬜ | ⬜ | ⬜ | |
| Envelopes on parameters: a value moves over a set time when triggered, such as a timed pitch change on a pitch shifter | savedadodo | ⬜ | ⬜ | ⬜ | |
| Per-block presets: quick stock settings for each block, like favorites, similar to Helix Stadium's Focus View | savedadodo | ⬜ | ⬜ | ⬜ | |
| Change a NAM block's capture with snapshots, now that captures live in their own store instead of the IR slots | savedadodo | ⬜ | ⬜ | ⬜ | |

## HX Edit Unbound

| Wish | Wanted by | Researched | On a Floor | Live | Link |
|---|---|:-:|:-:|:-:|---|
| Edit every Floor setting from HX Edit: global settings, footswitch and pedal settings, preferences and the HX Unbound options | Suddl3, headnoodle | ⬜ | ⬜ | ⬜ | |
| Backups and bundles that keep your NAM captures | savedadodo, Suddl3 | ✅ | ⬜ | ⬜ | |
| A button that turns a stereo preset into a mono one | savedadodo, Suddl3 | ⬜ | ⬜ | ⬜ | |
| Right-click menu on the presets list: copy, paste, import, export | savedadodo, Suddl3 | ✅ | 🟡 | ⬜ | |
| Add stereo blocks from the Workbench | savedadodo, Suddl3 | ⬜ | ⬜ | ⬜ | |
| Drag NAM captures to reorder them | savedadodo, Suddl3 | ⬜ | ⬜ | ⬜ | |
| Switch the Floor's Look A on and off from HX Edit | savedadodo, Suddl3 | ⬜ | ⬜ | ⬜ | |
| HX Edit's keyboard shortcuts carried over to HX Edit Unbound, and each one changeable | savedadodo | ⬜ | ⬜ | ⬜ | related: [editor#54](https://github.com/Suddl3/hx-edit-unbound/issues/54) |

## Builder and project

| Wish | Wanted by | Researched | On a Floor | Live | Link |
|---|---|:-:|:-:|:-:|---|
| A Windows installer or firmware manager | Suddl3, savedadodo, JuRo1971 | ⬜ | ⬜ | ⬜ | [hub#2](https://github.com/Suddl3/hx-unbound/issues/2) |
| One real-gear-names list shared with other Helix projects | Suddl3, savedadodo | ✅ | ⬜ | ⬜ | [RADAR.md](RADAR.md) |

## Done

Wishes from this list that anyone can now get.

- **Lighter NAM blocks:** NAM Pedal ([floor#15](https://github.com/Suddl3/hx-unbound-floor/pull/15)) and Lite 16 / Lite 14 ([floor#36](https://github.com/Suddl3/hx-unbound-floor/pull/36)) in the builder; HX Edit makes the versions from v0.7.7 and puts Pedal versions on their block from v0.7.9.
- **Stock amps and drives use less DSP:** builder ([floor#24](https://github.com/Suddl3/hx-unbound-floor/pull/24), [floor#27](https://github.com/Suddl3/hx-unbound-floor/pull/27)).
- **A preset's own backgrounds, and a block's own look:** builder ([floor#20](https://github.com/Suddl3/hx-unbound-floor/pull/20)), HX Edit v0.8.0; a block's own look needs HX Edit v0.9.0 and the builder's Live look (preview).
- **HX Edit knows which firmware your Floor runs:** builder ([floor#11](https://github.com/Suddl3/hx-unbound-floor/pull/11), [floor#18](https://github.com/Suddl3/hx-unbound-floor/pull/18)), HX Edit v0.7.0; model names and pictures follow the Floor from v0.9.0.
- **MIDI clock and Tap Tempo:** stopping the clock no longer bends delay trails when Tap Tempo Pitch is Transparent. Builder (`NAM_CLK_STOP`).
- **TONE3000 browser in its own window** (Pop out), and **import a folder of NAM files:** HX Edit v0.7.0.

## Keeping this page up to date

- **The person who adds a wish** (a maintainer) adds its row, names who wanted it and links the wish issue, then closes that issue with a link to the row.
- **The person who merges a pull request** for a row updates its marks in the same week: Researched when a note or issue explains how, On a Floor when it has run on a unit, Live when a builder deploy or an HX Edit release has it, naming which.
- **When a row goes live** it moves to Done. Done keeps only the most recent headline items; the release notes have the rest.
- **A row nobody wants any more** is removed, with a line in the pull request saying why.
