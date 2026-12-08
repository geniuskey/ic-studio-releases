# IC Studio releases

Public home of [IC Studio](https://github.com/geniuskey/ic-studio-releases/releases) builds:
a full-custom IC design environment (schematic, simulation, layout, DRC, LVS).

## Install

Windows (PowerShell):

```powershell
irm https://github.com/geniuskey/ic-studio-releases/releases/latest/download/install.ps1 | iex
```

Linux:

```sh
curl -fsSL https://github.com/geniuskey/ic-studio-releases/releases/latest/download/install.sh | sh
```

Every release lists the SHA-256 of each file in `SHA256SUMS`, which the installers and the
in-app updater check.

## What else is here

- `extensions/`: the extension index `ics ext` reads (`extensions/index.json`) and the
  bundled extensions.
- `skills/ic-studio`: the Claude Code skill. Install it with `npx skills add geniuskey/ic-studio-releases`.

The IC Studio source code is not public. All rights reserved.
