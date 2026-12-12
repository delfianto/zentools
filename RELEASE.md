Initial proper Arch Linux package release.

## Install

```bash
sudo pacman -U zentools-0.4.1-1-x86_64.pkg.tar.zst
sudo pacman -U zentools-gui-0.4.1-1-x86_64.pkg.tar.zst
```

## Package

- Package: `zentools`, `zentools-gui`
- Version: `0.4.1-1`
- Architecture: `x86_64`
- Installs: `/usr/bin/zentools`, `/usr/bin/zentools-helper`, `/usr/bin/zentools-gui`
- Package group: `tc`

The packages belong to the `tc` group. To hold these locally built packages at their
installed version, add this to `/etc/pacman.conf`:

```ini
IgnoreGroup = tc
```

## Contents

- CLI for EPP profiles, SMU telemetry, and memory timings.
- Qt 6 / QML desktop application with desktop entry and icon.
