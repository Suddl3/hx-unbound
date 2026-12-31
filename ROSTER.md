# Gear roster

Who has which unit, so that test requests and port work can find the right people. Listing yourself is opt-in.

## What being listed means

Being on this list means you are happy to be asked. It does not oblige you to anything: you can ignore a request, say no, or take yourself off the list at any time. Nobody will expect you to install a build you are not comfortable with, and nobody but you decides what runs on your unit. Rows are kept short on purpose: no real names, no contact details beyond your GitHub handle.

## The roster

| GitHub handle | Unit | Firmware it runs | Can test / build / both | OS | Notes |
|---|---|---|---|---|---|
| [Suddl3](https://github.com/Suddl3) | Helix Floor | HX Unbound Floor test builds | both | | Maintainer |
| [savedadodo](https://github.com/savedadodo) | Helix Floor | HX Unbound Floor test builds | both | | Maintainer |
| [Jester27](https://github.com/Jester27) | Helix LT | helix-lt-nam (first release) | test | macOS (Intel) | |
| [cjhines7](https://github.com/cjhines7) | Helix LT | helix-lt-nam, four NAM blocks (2026-11-12) | both | Windows 10 and 11 | |
| [ardanazeduardo-dotcom](https://github.com/ardanazeduardo-dotcom) | Helix LT | helix-lt-nam (NAM A2 Lite) | test | | Uses HX Edit Unbound with it |
| [samuellloydshelby](https://github.com/samuellloydshelby) | Helix Rack | helix-rack-nam-lite | both | Windows 11 | Crash test dummy |
| [reboard](https://github.com/reboard) | Helix Rack | stock 3.80 | both | Windows 11 | |
| *example-handle* | *Helix LT* | *stock 3.80.0* | *test* | *Windows 11* | *Example row: replace it with your own* |

Units we are looking for, with what exists for each today:

| Unit | NAM firmware that exists | People listed |
|---|---|---|
| Helix Floor | [HX Unbound Floor](https://github.com/Suddl3/hx-unbound-floor), [helix-floor-nam-lite](https://github.com/savedadodo/helix-floor-nam-lite/tree/helix-floor) | 2 |
| Helix LT | [helix-lt-nam](https://github.com/andreidevs/helix-lt-nam) | 3 |
| Helix Rack | [helix-rack-nam-lite](https://github.com/Nekoshin00/helix-rack-nam-lite) | 2 |
| HX Stomp | [hx-stomp-nam-lite](https://github.com/nocaseguy/hx-stomp-nam-lite), [HXtra](https://github.com/wisemandenny/hxtra) | 0 |
| HX Stomp XL | [hx-stomp-nam-lite](https://github.com/nocaseguy/hx-stomp-nam-lite) | 0 |
| HX Effects | [hx-stomp-nam-lite](https://github.com/nocaseguy/hx-stomp-nam-lite), [hx-effects-nam-lite](https://github.com/scottlynn73/hx-effects-nam-lite) | 0 |

The maintainers of HX Unbound Floor and HX Edit Unbound own Helix Floors only. Work for any other unit depends on someone who has one.

## Add yourself

Either way is fine:

- **Pull request:** add a row to the table above, keep the columns as they are, and say in the pull request that you are adding yourself.
- **Issue:** open an issue in this repository titled "Roster: add <your handle>" with the six columns in the text, and a maintainer adds the row for you.

Column notes:

- **Firmware it runs:** stock and its version, or the project and build you run (for example "HX Unbound Floor, builder mix SPMN"). Update it when it changes, or leave it general.
- **Can test / build / both:** *test* means you can install a build someone else describes and report back; *build* means you can build from source with your own copy of Line 6's firmware file.
- **OS:** the computer you would test or build on. It matters for the editor, which is Windows only today.

To change or remove your row, open a pull request or an issue the same way. A row is removed on request, no questions asked.
