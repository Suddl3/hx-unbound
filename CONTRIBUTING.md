# Contributing to HX Unbound

This page is for people, and for the coding agents they point at it, who want to pick up open work. Read it once before you start; each repository's own files have the details.

## Which repository holds what

| Repository | What it is | Its own rules |
|---|---|---|
| [Suddl3/hx-unbound-floor](https://github.com/Suddl3/hx-unbound-floor) | Custom firmware for the Helix Floor 3.80.0, built from your own copy of Line 6's firmware file, plus the browser builder | [CONTRIBUTING.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/CONTRIBUTING.md), [ROADMAP.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/ROADMAP.md) |
| [Suddl3/hx-edit-unbound](https://github.com/Suddl3/hx-edit-unbound) | HX Edit Unbound: Line 6's HX Edit 3.82 for the Helix Floor with a modern editor built over it (Windows) | [README.md](https://github.com/Suddl3/hx-edit-unbound/blob/main/README.md), [docs/FLOOR-SETUP.md](https://github.com/Suddl3/hx-edit-unbound/blob/main/docs/FLOOR-SETUP.md) |
| [Suddl3/hx-unbound](https://github.com/Suddl3/hx-unbound) (this hub) | Documents only: the [project directory](PROJECTS.md), [RADAR.md](RADAR.md) (who else works on the same problems) and the [gear roster](ROSTER.md) | |

Firmware and editor are versioned separately and paired by [EDITOR.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/EDITOR.md). Ports to other units live in their authors' repositories, listed in [PROJECTS.md](PROJECTS.md).

## Find open work

Open issues carry labels ([LABELS.md](LABELS.md)): `help wanted` is open to anyone, `good first issue` is small and needs little project history, `test request` needs a unit and no code, and the `hw: …` label says which unit, if any, you need. Check [RADAR.md](RADAR.md) before starting something larger, in case someone else is already on it.

## Ask for a feature

Want something HX Unbound does not do yet? File it with the [wish form](https://github.com/Suddl3/hx-unbound/issues/new?template=wish.yml); it gets the `wish` label. A maintainer reads each wish and adds it to the [wish list](WISHLIST.md), leaves it open as a wish, marks it `help wanted` for anyone who wants to build it, or closes it with a short reason. A wish on the list is something the project wants, not a promise to build it or a date.

## Claim, branch, build

1. **Claim it:** comment on the issue that you are taking it. If nobody has commented for two weeks, ask before assuming it is free.
2. **Branch from `origin/main`:** `git fetch origin`, then `git switch -c <short-name> origin/main`. One issue per branch.
3. **Build and test** with the repository's own instructions:
   - **Firmware:** the test commands are in [CONTRIBUTING.md, "Tests"](https://github.com/Suddl3/hx-unbound-floor/blob/main/CONTRIBUTING.md#tests); CI runs the same two `pytest` lines ([.github/workflows/tests.yml](https://github.com/Suddl3/hx-unbound-floor/blob/main/.github/workflows/tests.yml)). Building a firmware image needs your own stock `.hxf`: see the [README's "Build"](https://github.com/Suddl3/hx-unbound-floor/blob/main/README.md#build) and [helix-floor/README.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/helix-floor/README.md). Tests marked `firmware` read the stock file from `HX_FLOOR_HXF` and skip without it ([pyproject.toml](https://github.com/Suddl3/hx-unbound-floor/blob/main/pyproject.toml)).
   - **Editor:** set up and start with `setup.ps1` and `start.ps1` as the [README's "Get started"](https://github.com/Suddl3/hx-edit-unbound/blob/main/README.md#get-started) says (Windows, HX Edit 3.82 installed, Python 3.10+, Git). The tests are `python -m pip install -r requirements-dev.txt` and `python -m pytest -q -rs`, with Node 22 for the JavaScript probes, as in [.github/workflows/tests.yml](https://github.com/Suddl3/hx-edit-unbound/blob/main/.github/workflows/tests.yml). Tests that need HX Edit's own files or a Helix skip themselves.

## What a pull request must contain

- One issue, and as small as it can be. Link the issue.
- Evidence that it works, in the description: test output, an emulator or simulator result, or a device report that names the unit, the firmware build (its MD5) and what you tried for how long. Say plainly what you did not test.
- Nothing that must never be committed: Line 6 firmware files or anything built from one, code or data copied out of the firmware, `.nam` captures, IRs, presets, keys. The full list is in the Floor [CONTRIBUTING.md](https://github.com/Suddl3/hx-unbound-floor/blob/main/CONTRIBUTING.md#what-must-never-be-committed).
- Credit for other people's work by GitHub handle, with their commits and notices kept.

## What happens next

A maintainer reviews it; firmware changes are also looked at by the other maintainer before they are merged. Review time is limited: small pull requests with proof get merged first, and a large one without evidence may wait a long time. Questions are welcome on the issue or on [Discord](https://discord.gg/cMpWeu3MgK).

## Firmware safety

These rules hold for every person and every agent:

- Build only from your own copy of Line 6's stock firmware file. Never share a built firmware file, in an issue, a pull request, Discord or anywhere else.
- Before you install anything, confirm you can get back to stock: rehearse the [recovery](https://github.com/Suddl3/hx-unbound-floor/blob/main/helix-floor/README.md#install-and-recovery) on your own unit and back up your presets.
- Never power a unit off during a firmware, preset or storage write.
- **A coding agent never installs firmware, writes to a unit's storage or operates a connected device without its owner's explicit go-ahead for that step.** Merging or building code is not permission to install it.

## Testing without writing code

A tester with a unit who runs a build for fifteen minutes and reports back is as valuable as a pull request. Issues labelled `test request` say what to run and what to report. A good report names the unit, the firmware (and the MD5 the builder showed), the editor version if you used one, what you tried, how long it ran and anything odd, with a photo of the screen if something looks wrong. Add yourself to the [gear roster](ROSTER.md) if you are happy to be asked again.
