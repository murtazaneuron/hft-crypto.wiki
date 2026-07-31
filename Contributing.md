# Contributing

> This repository is published under a restricted proprietary licence for portfolio and reference purposes.  
> See [LICENSE-PBS](https://github.com/murtazaneuron/hft-crypto/blob/main/LICENSE-PBS) for permitted use.

---

## Development environment

### Prerequisites

| Tool | Minimum version | Install |
|------|----------------|---------|
| Rust stable | ≥ 1.93.1 (MSRV) | `rustup update stable` |
| `rustfmt` | bundled | `rustup component add rustfmt` |
| `clippy` | bundled | `rustup component add clippy` |

### Setup

```bash
git clone https://github.com/murtazaneuron/hft-crypto
cd hft-crypto
cp .env.example .env
# Optional: add ANTHROPIC_API_KEY=sk-ant-... for ai-agent tests
```

---

## Daily workflow

### Build

```bash
cargo build                          # debug
cargo build --release                # optimised
cargo build --features ai-agent      # with AI agent
cargo build --all-features           # docs.rs parity
```

### Test

```bash
cargo test                           # all deterministic tests
cargo test --test crypto_tests       # crypto primitives only
cargo test --test exchange_auth_tests # exchange adapters only
cargo test --workspace -- --nocapture --test-threads=4  # with log output
```

### Live provider tests (API key required)

```bash
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers --features ai-agent -- --ignored --test-threads=1
```

Use `--test-threads=1` to avoid concurrent API calls hitting rate limits.

### Format

```bash
cargo fmt --all                      # format all code
cargo fmt --all -- --check           # check without modifying (CI mode)
```

### Lint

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

### Docs

```bash
cargo doc --open
RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc  # CI equivalent
```

### CI gate (run everything locally before pushing)

```bash
cargo fmt --all -- --check
cargo check --all-targets
cargo clippy --all-targets -- -D warnings \
  -A clippy::module_name_repetitions \
  -A clippy::must_use_candidate \
  -A clippy::missing_errors_doc
cargo test --workspace -- --test-threads=8
```

This sequence is also available as the `🚦 CI gate - fmt·check·clippy·test` task in Zed.

---

## Code style

| Rule | Detail |
|------|--------|
| Edition | Rust 2024 |
| Max line width | 100 characters (enforced by `rustfmt.toml`) |
| Imports | Crate-level granularity; `std` → external → local grouping |
| Doc comments | `//!` for module-level; `///` for items. Never `///` on macro invocation sites (triggers `unused_doc_comments`) |
| Error handling | `anyhow::Result` throughout; propagate with `?`; no `unwrap` in library code |
| Version pins | Use `^` semver ranges; never `=` exact pins |

### Import style for rig-core

When working with the `ai-agent` feature, both `CompletionClient` and `ProviderClient` must be in scope for `.agent()` to resolve on `anthropic::Client` in rig-core ≥ 0.36. Import from `rig_core` (the crate name), not `rig`:

```rust
use rig_core::{
    client::{CompletionClient, ProviderClient},
    completion::Prompt,
    providers::anthropic,
};
```

---

## Adding a new exchange adapter

1. **Add any required crate** to `[dependencies]` in `Cargo.toml` if needed.
2. **Create `src/exchange/<exchange>.rs`**:
   - Add a module-level `//!` doc comment documenting the full signing scheme step-by-step (see existing files as models)
   - Implement `ExchangeAuth`: `sign_order`, `sign_balance_query`, `exchange_name`
   - Add a `from_env()` constructor with dry-run fallback values
   - Add `#[cfg(test)] mod tests` with dry-run credentials covering all `sign_*` methods
3. **Declare the module** in `src/exchange/mod.rs`: `pub mod <exchange>;`
4. **Add integration tests** in `tests/exchange_auth_tests.rs`:
   - Fixture helper function returning a dry-run instance
   - Assert all exchange-specific headers are present
   - Assert signature format (hex 64 chars, base64 44 chars, etc.)
5. **Update `examples/exchange_demo.rs`** to include the new exchange
6. **Update documentation**:
   - Add a row to the exchange table in `README.md`
   - Add a section to the [Exchange Authentication](Exchange-Authentication) wiki page
   - Add an entry in `CHANGELOG.md`
   - Update `FILE_STRUCTURE.md`

### Checklist

```
[ ] src/exchange/<exchange>.rs - //! signing-scheme doc block
[ ] ExchangeAuth impl: sign_order, sign_balance_query, exchange_name
[ ] Credentials struct (HmacCredentials or custom) + from_env() fallback
[ ] Unit tests covering all sign_* methods with dry-run credentials
[ ] pub mod <exchange>; in src/exchange/mod.rs
[ ] Fixture helper + tests in tests/exchange_auth_tests.rs
[ ] examples/exchange_demo.rs updated
[ ] README.md exchange table updated
[ ] CHANGELOG.md entry added
[ ] FILE_STRUCTURE.md updated
```

---

## Adding a new cryptographic primitive

1. **Create `src/crypto/<primitive>.rs`** with:
   - A module-level `//!` doc block: domain parameters, key gen, sign, verify - derived from the primary specification
   - Signer struct + standalone verifier struct (separation keeps private-key operations distinct)
   - NIST or RFC test vectors where available
2. **Declare the module** in `src/crypto/mod.rs`
3. **Add integration tests** in `tests/crypto_tests.rs`
4. **Update `docs/dsa_math.md`** with the mathematical reference
5. **Add to `CHANGELOG.md`**

---

## CI requirements

Every pull request must pass all CI jobs before merging:

| Job | Requirement |
|-----|-------------|
| `cargo fmt --check` | Zero formatting diffs |
| `cargo clippy -- -D warnings` | Zero lint warnings (both feature variants) |
| `cargo build --release` | Clean compile (both feature variants) |
| `cargo test --workspace` | All tests pass |
| `cargo doc` | No doc warnings |
| MSRV check (Rust 1.93.1) | `cargo check` passes on the minimum version |

Live provider tests (`#[ignore]`) are excluded from CI and must be run manually.

---

## Commit message conventions

Follow the [Conventional Commits](https://www.conventionalcommits.org/) style:

```
feat(exchange): add Deribit HMAC-SHA256 adapter
fix(agent): remove Arc wrapper on anthropic::Client
docs(wiki): update exchange authentication deep-dive
test(crypto): add NIST RFC 4231 §4.3 HMAC test vector
chore(deps): bump thiserror to ^2
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `perf`

---

## Updating the wiki

The wiki lives in a separate repository: `https://github.com/murtazaneuron/hft-crypto.wiki.git`

```bash
git clone https://github.com/murtazaneuron/hft-crypto.wiki.git
cd hft-crypto.wiki
# edit .md files
git add . && git commit -m "docs: update exchange authentication page"
git push
```
