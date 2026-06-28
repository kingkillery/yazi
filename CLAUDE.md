# CLAUDE.md

Guidance for AI coding agents working in this repository.

## What this is

Yazi — a terminal file manager written in Rust, built on non-blocking async
I/O. This is a Cargo **workspace** (edition 2024) split into many `yazi-*`
crates. The default build targets are `yazi-fm` (the TUI app) and `yazi-cli`
(the `ya` command).

## Toolchain

- **MSRV is `1.95.0`** (`rust-version` in `Cargo.toml`). The repo pins this via
  `rust-toolchain.toml`, so `cargo` auto-selects/installs the right toolchain.
  Do not rely on the ambient `stable` — it may be older than the MSRV.

## Common commands

```sh
cargo build                 # build default members (yazi-fm, yazi-cli)
cargo test --workspace      # run the test suite (matches CI)
cargo clippy --all          # lint (matches CI)
```

### Formatting (note: requires nightly)

`rustfmt.toml` sets `unstable_features = true`, so Rust formatting must use the
**nightly** rustfmt, exactly as CI does:

```sh
rustup toolchain install nightly --profile minimal
rustup component add rustfmt --toolchain nightly
find . -name '*.rs' -not -path './target/*' -exec rustfmt +nightly {} +
```

Lua files are formatted with `stylua` (config in `stylua.toml`).

## CI

GitHub Actions enforce, on every PR to `main`:
- `.github/workflows/test.yml` — `cargo build` + `cargo test --workspace` on
  Linux/Windows/macOS.
- `.github/workflows/check.yml` — `cargo clippy --all`, nightly `rustfmt
  --check`, and `stylua --check`.

Run the build, test, clippy, and both formatters locally before pushing.

## Workspace layout (high level)

- `yazi-fm` — the terminal UI / main binary.
- `yazi-cli` — the `ya` command-line tool.
- `yazi-core` — core application state and logic.
- `yazi-fs` / `yazi-vfs` — filesystem and virtual filesystem abstractions.
- `yazi-plugin` / `yazi-binding` — the Lua plugin runtime and bindings.
- `yazi-config` — configuration parsing and defaults.
- `yazi-scheduler` — async task scheduling.
- `yazi-adapter` / `yazi-term` / `yazi-tty` — terminal/image-protocol adapters.
- `yazi-shared` / `yazi-macro` / `yazi-codegen` — shared types, macros, codegen.
- `yazi-dds` — the data distribution (pub/sub) service.

Other `yazi-*` crates follow the same single-responsibility naming.
