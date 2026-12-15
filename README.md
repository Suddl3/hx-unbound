![HX Unbound community banner](assets/hx-unbound-banner.png)

**[Join the Discord community](https://discord.gg/cMpWeu3MgK)** · [Browse the project directory](PROJECTS.md)

# HX Unbound

A community connecting independent projects that expand what Line 6 HX and Helix hardware can do.

**Looking for the editor?** The current editor is [HX Edit Unbound](https://github.com/Suddl3/hx-edit-unbound): Line 6's own HX Edit for the Helix Floor with a NAM capture library, TONE3000 browsing and more built over it. This repository is the community hub.

Find device-specific NAM work, editors, capture tools, and the research behind them in the [project directory](PROJECTS.md).

## Find your starting point

- **NAM on your device:** start with the firmware projects for your exact hardware in the directory.
- **Editors and capture libraries:** [HX Edit Unbound](https://github.com/Suddl3/hx-edit-unbound) is the maintained editor for the Helix Floor. The directory lists the other editor projects.
- **Contribute code, docs or testing:** [CONTRIBUTING.md](CONTRIBUTING.md) says how to find and pick up open work in the HX Unbound repositories, for you or a coding agent. Other projects keep their own contribution process; shared questions can be discussed in the community.
- **Want a feature?** See what the project plans to build in the [wish list](WISHLIST.md), and file a wish of your own.
- **Own a unit and happy to test?** Add yourself to the [gear roster](ROSTER.md).

Each project keeps its own maintainers, direction, repositories, and licensing. A directory listing is a reference, not a claim that its maintainers have joined or endorsed HX Unbound. Credit and contributions belong with the original projects.

Device support and testing differ by project and revision. Follow each project's current documentation; a working result on one HX device does not establish compatibility with another.

## Community

[Join HX Unbound on Discord](https://discord.gg/cMpWeu3MgK) to meet other builders, share findings, and get involved. The invite opens in **start-here**.

The channels are **start-here**, **projects**, **development**, **testing-and-help**, **general**, and **repo-updates**. The project directory is maintained here; Discord hosts introductions, discussions, and collaboration.

**Repository updates:** [#repo-updates](https://discord.com/channels/1569415462666899638/1569845602626441246) receives new releases, newly opened pull requests, and merged pull requests, checked hourly by GitHub Actions. The [project directory](PROJECTS.md) is also the monitoring list: adding a repo to its main project tables automatically includes it on the next check. Foundational references are excluded. Each new project starts with a quiet baseline; historical updates are not reposted. See the [monitor documentation](monitor/README.md).

## Add or correct a project

Suggest a change with the repository URL, project name, repository owner or maintainer, purpose, supported hardware, current limitations, and an official source for those details. Maintainers are welcome to correct their descriptions and indicate whether they want to participate in the community.

HX Unbound is independent of Line 6 and Yamaha Guitar Group.

## Existing editor checkouts

This address once held the earlier HX Unbound Editor, a from-scratch editor that is now paused and not maintained ([HX Edit Unbound](https://github.com/Suddl3/hx-edit-unbound) is the current editor). If you cloned this address back then, update that checkout's remote before fetching or pushing:

```sh
git remote set-url origin https://github.com/Suddl3/hx-unbound-editor.git
git remote -v
```

The earlier editor's history remains in the renamed repository. This hub has its own history; do not pull it into an existing editor checkout.
