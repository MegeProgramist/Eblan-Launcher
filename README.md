# Eblan Launcher

Eblan Launcher is a custom Minecraft launcher based on
[Prism Launcher](https://github.com/PrismLauncher/PrismLauncher).

It focuses on simple offline play and does not require a Microsoft account.

> This is a **modified fork** of Prism Launcher. It is **not** affiliated with,
> endorsed by, or supported by the Prism Launcher project, Mojang, Microsoft,
> or CurseForge.
>
> Changes were made in 2026. See [`NOTICE`](NOTICE) for details.

## Features

- Offline accounts can be added without a Microsoft account.
- No mandatory Microsoft login wizard.
- Microsoft login and CurseForge integration are disabled because this fork
  does not ship with Prism Launcher's API keys.
- Automatic updates and the built-in news feed are disabled.
- Windows builds are produced by GitHub Actions.

## Download

Windows builds are published in the
[Releases](https://github.com/MegeProgramist/Eblan-Launcher/releases) section:

- `EblanLauncher-Windows-MSVC-*-Setup-*.exe` — installer
- `EblanLauncher-Windows-MSVC-Portable-*.zip` — portable build
- `EblanLauncher-Windows-MSVC-*.zip` — regular build
- `EblanLauncher-*.tar.gz` — source snapshot

## Building

The repository builds with CMake and Qt 6. The CI workflow currently builds
Windows MSVC only. See [`.github/workflows/build.yml`](.github/workflows/build.yml).

## License and attribution

Eblan Launcher is distributed under the **GNU General Public License v3.0 only**
(`GPL-3.0-only`).

This project contains code and assets from:

- Prism Launcher — Copyright (C) 2022-2026 Prism Launcher Contributors
- PolyMC — Copyright (C) 2021-2022 PolyMC Contributors
- MultiMC — Copyright (C) 2012-2021 MultiMC Contributors

See [`LICENSE`](LICENSE) and [`COPYING.md`](COPYING.md) for the full license
texts and third-party notices. The original copyright notices are kept intact.

If you redistribute binaries, you must also make the corresponding source
code available under the GPL. The source for this fork is this repository.

## Disclaimer

Minecraft is a trademark of Mojang Synergies AB. This project is not
affiliated with Mojang or Microsoft. Offline mode may not work on servers that
require online-mode authentication.
