# Changelog

All notable changes to `hft-crypto` are documented here.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [0.2.0] - 2026-05-16

### Added

**Repository structure (mirrors polar-bear-rig-hft standards)**

- `rustfmt.toml` - code-style rules: 100-col, Rust 2024 edition, crate-level imports, Unix newlines
- `.clippy.toml` - Clippy config: MSRV 1.93.1, cognitive complexity threshold 30, too-many-arguments threshold 10
- `.env.example` - complete template for all 7 exchange API keys + `ANTHROPIC_API_KEY` + `DRY_RUN`
- `LICENSE-PBS` - mAI (🧠) proprietary licence (supersedes MIT)
- `CHANGELOG.md` - this file; Semantic Versioning history
- `CONTRIBUTING.md` - full dev setup, workflow, code-style, CI description, exchange adapter checklist
- `FILE_STRUCTURE.md` - annotated repository map with design-decision table
- `BUG-FIXES.md` - root-cause analysis of all 5 resolved issues

**Documentation**

- `docs/architecture.md` - ASCII layer diagram with module descriptions and design decisions
- `docs/dsa_math.md` - ECDSA, Ed25519, and HMAC mathematical reference with domain parameters and step-by-step algorithms

**Runnable examples**

- `examples/crypto_demo.rs` - ECDSA + Ed25519 + HMAC demo with NIST vector validation
- `examples/exchange_demo.rs` - all 7 exchange dry-run signed requests + balance queries
- `examples/agent_demo.rs` - Rig AI agent trade analysis demo (`--features ai-agent`)

**Tests**

- `tests/providers/anthropic.rs` - live Anthropic integration tests (`#[ignore]`); 3 tests covering JSON structure, action enum, risk-level enum

**IDE / tooling**

- `.zed/settings.json` - project-local Zed settings: rust-analyzer (clippy check command, separate analyzer target dir), format-on-save, inlay hints, terminal env injection
- `.zed/tasks.json` - 29 pre-configured Zed task entries (check, fmt, clippy, build, test, run, examples, doc, maintenance, CI gate)
- `.zed/debug.json` - 12 CodeLLDB debug configurations (CLI subcommands, ai-agent feature, release binary, test binaries, examples, attach-to-PID)

### Changed

**`Cargo.toml`**
- Upgraded to **Rust 2024 edition** (`edition = "2024"`)
- Added `rust-version = "1.93.1"` (MSRV)
- Added `[package.metadata.docs.rs]` block (`all-features = true`, `--cfg docsrs`)
- Added `[lints]` table (mirrors rig upstream: `missing_docs = "warn"`, `clippy::all = "warn"`, `clippy::pedantic = "warn"`)
- Added `[profile.release]` with `opt-level = 3`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = "debuginfo"`
- Relaxed all `=` exact version pins to `^` semver-compatible ranges
- Bumped `thiserror` from `1.0` to `^2`
- Added `dotenvy = "^0.15"`
- Added `tokio-test = "^0.4"` to `[dev-dependencies]`

**`.github/workflows/ci.yml`**
- Added `msrv` job: `cargo check --all-targets` on Rust 1.93.1
- Added `cargo doc` validation step with `RUSTDOCFLAGS="--cfg docsrs -D warnings"`
- Added `ai-agent` feature build and clippy steps
- Improved cache key to include `Cargo.lock` hash
- Added `restore-keys` fallback for partial cache hits
- Changed `actions/cache` from v3 → v4

**`.gitignore`**
- Hardened secrets patterns: `**/secrets/`, `**/*_secret*`, `**/*_private_key*`, `**/*api_key*`
- Added `mutants.out` / `mutants.out.old` (mutation testing artefacts)
- Added `*.swp` / `*.swo` (Vim swap files)
- Removed redundant multi-project patterns

**`README.md`**
- Added PBS licence badge (replaces MIT badge)
- Added complete test inventory table with all 52 tests documented
- Added Examples section with `cargo run --example` commands
- Added Related section linking all mAI (🧠) repos
- Replaced MIT licence footer with PBS licence reference

### Fixed

- **Fix 1 - `Arc<anthropic::Client>` in `HftAgent::new()`**: Removed `Arc` wrapper and `use std::sync::Arc`. `Arc<Client>` cannot resolve `.agent()` in rig-core ≥ 0.36. Client is stored as `anthropic::Client` directly.
- **Fix 2 - Missing `CompletionClient` + `ProviderClient` imports**: Added `use rig_core::client::{CompletionClient, ProviderClient}` to `src/agent/hft_agent.rs`. Both traits must be in scope for `.agent()` to resolve.
- **Fix 3 - Exact `=` version pins**: Relaxed `ed25519-dalek = "=2.1.1"`, `hmac = "=0.12.1"`, `sha2 = "=0.10.9"`, `clap = "=4.4.18"` to `^` ranges.
- **Fix 4 - `thiserror` version**: Bumped from `1.0` to `^2`.
- **Fix 5 - Missing `dotenvy`**: Added `dotenvy = "^0.15"` for `.env` file loading in development and examples.

---

## [0.1.0] - 2025-01-01

Initial implementation:

- ECDSA secp256k1 forward-engineering from FIPS 186-5 (`src/crypto/ecdsa.rs`)
- Ed25519 Curve25519 forward-engineering from RFC 8032 (`src/crypto/ed25519.rs`)
- HMAC-SHA256 / HMAC-SHA512 with NIST RFC 4231 §4.2 test vector validation (`src/crypto/hmac.rs`)
- 7-exchange REST API authentication via `ExchangeAuth` trait:
  - Binance (HMAC-SHA256)
  - Kraken (HMAC-SHA512 + base64-decoded secret)
  - OKX (HMAC-SHA256 + ISO-8601 + passphrase)
  - Bybit V5 (HMAC-SHA256 + recv-window prehash)
  - Coinbase Advanced Trade (HMAC-SHA256, seconds timestamp)
  - KuCoin V2 (HMAC-SHA256 + HMAC-signed passphrase)
  - Hyperliquid L1 (Ed25519 action signing)
- `ExchangeAuth` trait + `SignedRequest` output type in `src/exchange/auth.rs`
- `HftAgent` with `claude-sonnet-4-6` behind `ai-agent` feature flag
- 52 passing unit + integration tests
- GitHub Actions CI: fmt → clippy → build → test
