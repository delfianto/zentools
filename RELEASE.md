Refresh Cargo dependencies and ship matching CPU variants for the CLI and the optional Qt 6 desktop app. Use the same CPU tier for both split packages.

## Arch Linux packages

| CPU tier | Asset suffix |
| --- | --- |
| Baseline x86-64 | `-x86_64.pkg.tar.zst` |
| x86-64-v3 | `-x86_64_v3.pkg.tar.zst` |
| x86-64-v4 | `-x86_64_v4.pkg.tar.zst` |
| AMD Zen 4 | `-znver4-x86_64_v4.pkg.tar.zst` |
| AMD Zen 5 | `-znver5-x86_64_v4.pkg.tar.zst` |

Choose the baseline package for stock Arch with its default architecture configuration. Use `pacman -U` with the package for your configured architecture. Verify your download with `SHA256SUMS`.

[Full changelog](https://github.com/delfianto/zentools/compare/v0.4.1...v0.4.2)
