# CI and Tooling

---

## GitHub Actions

The CI pipeline runs on every push to `main` / `develop` and on every pull request targeting `main`.

**File**: `.github/workflows/ci.yml`

### Jobs

#### `ci` - primary pipeline

Runs on `ubuntu-latest` with the stable Rust toolchain.

| Step | Command | Fails on |
|------|---------|----------|
| fmt check | `cargo fmt --all -- --check` | Any formatting difference |
| clippy (default) | `cargo clippy --all-targets -- -D warnings` | Any lint warning |
| clippy (ai-agent) | `cargo clippy --all-targets --features ai-agent -- -D warnings` | Any lint warning |
| build release (default) | `cargo build --release` | Compile error |
| build release (ai-agent) | `cargo build --release --features ai-agent` | Compile error |
| test | `cargo test --workspace` | Any test failure |
| docs | `RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc --no-deps` | Doc warning or error |

#### `msrv` - minimum supported Rust version check

Runs on `ubuntu-latest` with **Rust 1.93.1** (the declared MSRV).

| Step | Command |
|------|---------|
| cargo check | `cargo check --all-targets` |

This job ensures no APIs newer than 1.93.1 are accidentally used.

### Cache

The CI caches `~/.cargo/registry`, `~/.cargo/git`, and `target/` using a key derived from both `Cargo.toml` and `Cargo.lock` hashes:

```yaml
key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.toml', '**/Cargo.lock') }}
restore-keys: |
  ${{ runner.os }}-cargo-
```

---

## rustfmt

**File**: `rustfmt.toml`

All code is formatted with `cargo fmt --all`. Key settings:

| Setting | Value | Effect |
|---------|-------|--------|
| `edition` | `"2024"` | Rust 2024 edition formatting rules |
| `max_width` | `100` | Maximum line width |
| `imports_granularity` | `"Crate"` | Merge all imports from same crate into one `use` |
| `group_imports` | `"StdExternalCrate"` | `std` → external crates → local |
| `trailing_comma` | `"Vertical"` | Trailing comma on multi-line expressions |
| `wrap_comments` | `true` | Re-flow doc comments at 100 cols |
| `newline_style` | `"Unix"` | LF line endings |
| `normalize_doc_attributes` | `true` | `#[doc = "..."]` ↔ `///` normalisation |

Run locally:

```bash
cargo fmt --all            # auto-format
cargo fmt --all -- --check # check only (CI mode)
```

---

## Clippy

**File**: `.clippy.toml`

The project enforces zero warnings with `-D warnings`. `.clippy.toml` configuration:

| Setting | Value |
|---------|-------|
| `msrv` | `"1.93.1"` |
| `cognitive-complexity-threshold` | `30` |
| `too-many-arguments-threshold` | `10` |
| `avoid-breaking-exported-api` | `true` |

`Cargo.toml` lint table:

```toml
[lints.clippy]
all      = "warn"
pedantic = "warn"
module_name_repetitions = "allow"   # false positive for this project structure
must_use_candidate      = "allow"   # too noisy for utility functions
missing_errors_doc      = "allow"   # documented at higher level
```

The same three `allow` flags are carried through in every `cargo clippy` invocation:

```bash
cargo clippy --all-targets -- -D warnings \
  -A clippy::module_name_repetitions \
  -A clippy::must_use_candidate \
  -A clippy::missing_errors_doc

cargo clippy --all-targets --features ai-agent -- -D warnings \
  -A clippy::module_name_repetitions \
  -A clippy::must_use_candidate \
  -A clippy::missing_errors_doc
```

---

## Documentation

The project generates full rustdoc for all public items:

```bash
cargo doc --open                                    # local browse
RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc  # CI equivalent
```

The `[package.metadata.docs.rs]` section enables `--cfg docsrs` on docs.rs, making feature-gated items (e.g. the `ai-agent` module) visible in the published documentation:

```toml
[package.metadata.docs.rs]
all-features = true
rustdoc-args = ["--cfg", "docsrs"]
```

---

## Zed IDE

**Files**: `.zed/settings.json`, `.zed/tasks.json`, `.zed/debug.json`

### `settings.json` - project settings

Configures rust-analyzer, formatting, inlay hints, and the integrated terminal for this project:

- **rust-analyzer check command**: `clippy` (not `cargo check`), carrying the same three `allow` flags as `.clippy.toml`
- **Separate analyzer target dir**: `target/rust-analyzer` - background analysis never invalidates the main build cache
- **Format on save**: `"on"` via the language server (rustfmt)
- **Inlay hints**: enabled for types, parameters, and other hints - useful when navigating generic signing trait chains
- **Terminal env**: pre-injects `RUST_LOG=hft_crypto=info`, `RUST_BACKTRACE=1`, `CARGO_INCREMENTAL=1`
- **File scan exclusions**: `target/` excluded from file tree and search

### `tasks.json` - task runner (29 tasks)

Pre-configured tasks available in the Zed task runner (`Ctrl+Shift+P → task: spawn`):

| Label | Command |
|-------|---------|
| `⚡ check - all targets (fast)` | `cargo check --all-targets` |
| `⚡ check - ai-agent feature` | `cargo check --all-targets --features ai-agent` |
| `🎨 fmt - format all (rustfmt edition=2024)` | `cargo fmt --all` |
| `🎨 fmt - check only (CI mode)` | `cargo fmt --all -- --check` |
| `🔬 clippy - strict (all targets, -D warnings)` | `cargo clippy --all-targets -- -D warnings` |
| `🔬 clippy - ai-agent feature (strict)` | `cargo clippy --all-targets --features ai-agent -- -D warnings` |
| `🔨 build - dev` | `cargo build` |
| `🔨 build - release (native CPU, LTO)` | `cargo build --release` with `RUSTFLAGS=-C target-cpu=native` |
| `🔨 build - ai-agent feature (dev)` | `cargo build --features ai-agent` |
| `🔨 build - all features (docs.rs parity)` | `cargo build --all-features` |
| `🧪 test - workspace (8 threads)` | `cargo test --workspace -- --test-threads=8` |
| `🧪 test - workspace with stdout (--nocapture)` | `cargo test --workspace -- --nocapture --test-threads=4` |
| `🧪 test - crypto primitives (ECDSA · Ed25519 · HMAC)` | `cargo test --test crypto_tests -- --nocapture` |
| `🧪 test - 7-exchange auth adapters` | `cargo test --test exchange_auth_tests -- --nocapture` |
| `🧪 test - Anthropic live provider (requires ANTHROPIC_API_KEY)` | `cargo test --test providers --features ai-agent -- --ignored --test-threads=1` |
| `🧪 test - ai-agent feature (unit tests only)` | `cargo test --features ai-agent -- --test-threads=4` |
| `▶ run - demo-all (default, DRY-RUN)` | `cargo run -- all` |
| `▶ run - demo-crypto (ECDSA · Ed25519 · HMAC)` | `cargo run -- crypto` |
| `▶ run - demo-exchanges (7-exchange signed requests)` | `cargo run -- exchanges` |
| `▶ example - crypto_demo` | `cargo run --example crypto_demo` |
| `▶ example - exchange_demo (DRY-RUN)` | `cargo run --example exchange_demo` |
| `▶ example - agent_demo (requires ANTHROPIC_API_KEY)` | `cargo run --example agent_demo --features ai-agent` |
| `📖 doc - all features (docs.rs mode, open in browser)` | `cargo doc --all-features --no-deps --open` with `RUSTDOCFLAGS="--cfg docsrs"` |
| `📖 doc - default features only` | `cargo doc --no-deps --document-private-items` |
| `🧹 clean - full target directory` | `cargo clean` |
| `🧹 clean - release profile only` | `cargo clean --release` |
| `📦 update - Cargo.lock (dry run)` | `cargo update --dry-run` |
| `📦 update - Cargo.lock (apply)` | `cargo update` |
| `🚦 CI gate - fmt·check·clippy·test` | Sequential bash: fmt check → check → clippy → test |

### `debug.json` - CodeLLDB configurations (12 configs)

All debug configurations use `"adapter": "CodeLLDB"` with `"sourceLanguages": ["rust"]` (required for Rust debugging). All are `DRY_RUN=true` safe.

| Label | Binary / Target |
|-------|----------------|
| `Debug - demo-all (default entrypoint)` | `target/debug/hft-crypto` with `args: ["all"]` |
| `Debug - demo-crypto (ECDSA · Ed25519 · HMAC)` | `target/debug/hft-crypto` with `args: ["crypto"]` |
| `Debug - demo-exchanges (7-exchange signed headers)` | `target/debug/hft-crypto` with `args: ["exchanges"]` |
| `Debug - ai-agent feature (--features ai-agent)` | `target/debug/hft-crypto` built with `--features ai-agent` |
| `Debug - release binary (demo-all)` | `target/release/hft-crypto` |
| `Debug - crypto_tests (ECDSA · Ed25519 · HMAC unit tests)` | `target/debug/deps/crypto_tests` |
| `Debug - exchange_auth_tests (all 7 adapters)` | `target/debug/deps/exchange_auth_tests` |
| `Debug - Anthropic provider tests (live, requires API key)` | `target/debug/deps/providers` with `--features ai-agent` |
| `Debug - example: crypto_demo` | `target/debug/examples/crypto_demo` |
| `Debug - example: exchange_demo (DRY-RUN)` | `target/debug/examples/exchange_demo` |
| `Debug - example: agent_demo (requires ANTHROPIC_API_KEY)` | `target/debug/examples/agent_demo` |
| `Debug - attach to PID (running instance)` | Attach mode - `${command:pickProcess}` |

---

## MSRV policy

The minimum supported Rust version is **1.93.1**, declared in:

- `Cargo.toml`: `rust-version = "1.93.1"`
- `.clippy.toml`: `msrv = "1.93.1"`
- `.zed/settings.json`: `"rust-analyzer" → "initialization_options" → "cargo" → targetDir`

To update the MSRV:

1. Change `rust-version` in `Cargo.toml`
2. Change `msrv` in `.clippy.toml`
3. Update the `msrv` CI job to use the new version
4. Update the `msrv` field in `.zed/settings.json`
5. Document the change in `CHANGELOG.md`
