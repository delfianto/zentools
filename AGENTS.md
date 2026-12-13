# Working on ZenTools

ZenTools is a Linux CLI for AMD Ryzen EPP control, SMU telemetry, and DDR4/DDR5
memory timings. Read [README.md](README.md) for usage and
[docs/architecture.md](docs/architecture.md) for the design.

## Repository map

- `src/main.rs`: Clap definitions and multicall dispatch for `zentools`,
  `zen-epp`, `zen-smu`, and `zen-mem`.
- `src/cmd/`: CLI handlers, tables, and the Ratatui monitor.
- `src/epp.rs`: EPP profiles and sysfs access.
- `src/smu/`: hardware access, CPU identification, PM-table decoding, memory
  timings, and telemetry fallback logic; exported through `src/lib.rs`.
- `src/aod.rs`: strict decoding of the audited getter capture; no firmware setters.
- `src/monitor.rs`: shared sampling, versioned snapshots, comparison, helper protocol.
- `src/bin/helper.rs`: headless helper scoped to its stdin/stdout connection;
  `dist/systemd/` exposes it through an optional group-restricted Unix socket.
- `gui/`: optional CXX-Qt frontend, QML screens, preview fixtures and desktop assets.
- `docs/`: architecture, detection, dependencies, register maps, and research
  findings. Keep every filename in this directory lowercase and update links
  when renaming files.
- `tools/aod-probe/`: a separate Python/C research tool with an optional,
  read-only WMI kernel helper, audited firmware metadata, and a saved fixture.
  It is outside the normal Cargo build and installation.

## Rust builds

Run commands from the repository root. Use `cargo check` for quick feedback.

| Task | Command |
| --- | --- |
| Build for development | `just build --debug` |
| Run `zentools` in development | `just run` followed by program arguments |
| Build with moderate optimization and incremental compilation | `just fast` |
| Run the optimized local build | `cargo run --profile fast --bin zentools -- <args>` |
| Build for distribution with UPX | `just build` |

The optional `fast` profile skips LTO and UPX. It creates separate artifacts
under `target/fast/`. Keep `just install` on the release build.

Keep CPU and linker flags in Cargo configuration. Switching `RUSTFLAGS`
between commands can force a rebuild. For slow builds, start with
`cargo build --timings` and check `sccache --show-stats` when available.

In the shared checkout, local dev and test builds use incremental compilation.
The 20 GiB limit applies only to `sccache`. Weekly cleanup removes
incremental state after 7 days without writes and other intermediates after
30 days. Avoid routine `cargo clean` calls so the next build can reuse work.

These recipes use the default CLI package. Use `just build-gui` and
`just run-gui --demo` for the Qt workspace member.

## Build and validation

Use the Rust version required by `Cargo.toml` (currently 1.100.1 or newer, edition
2024). Run commands from the repository root.

```bash
just build --debug       # cargo build; no UPX or installation
just format --apply      # rustfmt
just full-gate           # format check, Clippy with warnings denied, Rust tests
```

Equivalent Rust checks, when `just` is unavailable:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

For AOD probe or decoder changes, also run the offline fixture tests:

```bash
just lint-tools        # Ruff, basedpyright, kernel C checks and Clang analysis
python3 -m unittest discover -s tools/aod-probe -p 'test_*.py'
```

`just lint-python` and `just lint-c` run the language checks separately. Python
tooling targets Python 3.12 or newer. C checks need matching kernel headers,
LLVM/Clang, Clang-Tidy, Clang-Format, `make`, Perl, and Python. They build in a
temporary directory, require no sudo, and do not load the module. `KDIR` can
select a different kernel build directory.

Documentation-only changes need filename, link, and diff checks; do not run
hardware probes for them. Use regression tests with captured or synthetic input
for decoding changes. Compilation, ordinary tests, and offline fixture decoding
do not require sudo.

The workspace defaults to the root CLI/helper package, so ordinary Rust checks
need no Qt. For frontend or helper/protocol changes also run:

```bash
just check-gui          # build, Clippy, GUI tests, Qt 6 lint/format, UI smoke test
just run-gui --demo     # optional visual review; synthetic telemetry, writes disabled
```

Set `QMAKE` to the intended Qt 6 executable. GUI recipes default to `qmake6`
and LLD. The QML linter locates Qt tools through that executable; build the GUI
first to refresh generated module metadata. Keep Qt dependencies out of the
core and keep the desktop process unprivileged. Spawn `pkexec` only after an
explicit access request; profile writes require a separate Apply action.
Never join a worker from a QObject method that holds its Rust-state lock;
request shutdown there and join after the event loop.

`just build` uses Cargo’s release profile and requires UPX. `just install`
builds and installs the binary and symlinks; use it when installation is part
of the task. There is no configured `just test --integration` suite.

The `justfile` uses a shared baseline/layers/exceptions structure. Preserve its
baseline recipe bodies and `{{…}}` spacing; use knobs or scoped exceptions for
project-specific changes. Follow the actual recipes when README examples drift.

## Implementation conventions

- Keep register access and decoding in `src/smu/`, with presentation in
  `src/cmd/`. Keep Clap and display formatting out of the library modules.
- Use `SmuError` for library hardware errors and `anyhow::Result` at CLI
  boundaries. Missing readings must stay unavailable rather than becoming
  plausible zeros, disabled flags, or invented sensor values.
- Preserve Linux platform guards and useful errors/fallbacks on other systems.
- Keep DDR4 and DDR5 layouts explicit. Distinguish MHz, MT/s, clock cycles,
  encoded settings, active frequency, and effective frequency.
- Preserve unrelated work already in the checkout. Keep generated builds,
  Python caches, kernel modules, and bulk captures out of source control;
  retain small, purposeful fixtures used by regression tests.

## Hardware investigation

Use the existing session's authorization for live work. Perform stress tests,
privileged reads, module loading, or configuration changes only when relevant
to the requested task; ordinary validation should use offline inputs.

- Monitoring paths should remain read-only with respect to hardware settings.
  SMN reads require selecting an address through the PCI index register; this
  is distinct from writing a target register or sending a firmware setter.
- Identify CPU, BIOS/firmware, PM-table version, and size before interpreting
  data. Do not assume neighboring CPU generations or table versions share a
  layout.
- Keep raw bytes/registers, units, capture conditions, and source provenance
  alongside new findings. Render raw UMC values from the same readings used
  for decoding, including channel addresses and refresh banks.
- Validate candidate fields against independent sources and repeatable,
  controlled experiments. Correlation under load alone does not establish a
  field's name, unit, filtering window, or behavior at idle.
- Treat firmware settings, SPD profiles, trained controller timings, and live
  electrical measurements as distinct sources. Preserve raw unknown encodings.
- Honor the AOD probe's board, BIOS, AML-hash, object, and getter restrictions.
  Review changed firmware before adding a supported profile; do not weaken
  guards to make a probe run.
- Bound stress-test duration, isolate temporary configurations, and clean up
  processes and helpers created by the experiment. Preserve an existing
  workload or module owned by the user.
- Consult primary upstream implementations and record pinned revisions for
  imported register knowledge. Check licenses before incorporating source.

See [docs/memory.md](docs/memory.md), [docs/pmtable.md](docs/pmtable.md),
[docs/probing.md](docs/probing.md), and the
[AOD probe guide](tools/aod-probe/README.md) for current evidence and limits.
