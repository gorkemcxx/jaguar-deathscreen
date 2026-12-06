# JAGUAR Death Screen

Cinematic death screen for FiveM · ESX · QBCore · Qbox · Standalone

This repository only holds the **version information** that the resource checks on start-up. The resource itself is a paid, escrow-protected release; buyers download it from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets).

| | |
|---|---|
| Latest version | **1.0.0** |
| Changes | [CHANGELOG.md](CHANGELOG.md) |
| Releases | [Releases](../../releases) |

## How the version check works

On server start the resource reads [`version.json`](version.json) from this repository and prints one line in the server console:

```
[jaguar-deathscreen] v1.0.0 - up to date
[jaguar-deathscreen] update available: v1.0.0 -> v1.1.0
```

Nothing about your server is sent. It can be turned off with `Config.VersionCheck = false` in `config.lua`.

© JAGUAR Software. All rights reserved.
