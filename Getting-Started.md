# Getting Started

This page covers everything needed to clone, build, and run `hft-crypto` from scratch.

---

## Prerequisites

| Tool | Minimum version | How to install |
|------|----------------|----------------|
| Rust stable toolchain | **1.93.1** (MSRV) | `rustup update stable` |
| `rustfmt` | bundled with toolchain | `rustup component add rustfmt` |
| `clippy` | bundled with toolchain | `rustup component add clippy` |
| `ANTHROPIC_API_KEY` | - | Required only for `--features ai-agent` builds and `#[ignore]` live tests |

---

## Clone and setup

```bash
git clone https://github.com/murtazaneuron/hft-crypto
cd hft-crypto

# Copy the environment template
cp .env.example .env
# Edit .env if you want to use real exchange keys or the AI agent:
#   ANTHROPIC_API_KEY=sk-ant-...
```

The project runs in **dry-run mode by default** - all exchange demos generate cryptographically valid signed requests using placeholder credentials, but no live orders are placed.

---

## Build

```bash
# Debug build (fastest compile)
cargo build

# Optimised release build (use for performance-sensitive testing)
cargo build --release

# Include the Rig AI agent module (requires ANTHROPIC_API_KEY at runtime)
cargo build --features ai-agent

# Type-check only - no linking, fastest feedback loop
cargo check --all-targets
```

### Release profile

The `[profile.release]` in `Cargo.toml` mirrors the rig upstream profile for maximum performance:

```toml
opt-level     = 3
lto           = true        # link-time optimisation
codegen-units = 1           # single codegen unit for better inlining
panic         = "abort"     # smaller binary, no unwinding overhead
strip         = "debuginfo" # reduced binary size
```

---

## Run the built-in demo

```bash
# Full demo: ECDSA/Ed25519 forward-engineering + all 7 exchange signed requests
cargo run

# Crypto primitives only (ECDSA, Ed25519, HMAC)
cargo run -- crypto

# 7-exchange signed request demo only
cargo run -- exchanges

# Help
cargo run -- --help
```

### Sample output

```
╔══════════════════════════════════════════════════════════════════╗
║         CRYPTOGRAPHIC PRIMITIVES - FORWARD-ENGINEERING          ║
╚══════════════════════════════════════════════════════════════════╝

── ECDSA / secp256k1 (Binance · Kraken · OKX · Bybit · Coinbase · KuCoin) ──
  Private key (32 B): 3f8a21c4b9d07e12…
  Public key  (33 B, compressed): 027a4f...
  Message    : BTC/USDT BUY 0.001 @ 65000 [testnet]
  Signature  : 4a8f1b2c9e7d3a0f…
  Verify ✓   : true

── Ed25519 / Curve25519 (Hyperliquid · Solana-style) ──────────────
  Deterministic (same msg → same sig): true
  Verify ✓   : true

╔══════════════════════════════════════════════════════════════════╗
║       7-EXCHANGE SIGNED REQUEST DEMO  ·  DRY-RUN MODE           ║
╚══════════════════════════════════════════════════════════════════╝
┌─ Binance ─ BUY 0.001 BTCUSDT ──────────────
│  Method : POST
│  URL    : https://api.binance.com/api/v3/order?...&signature=ce4741...
│  Header : X-MBX-APIKEY: BN_KEY
└────────────────────────────────────────────
...
✓  All 7 exchange signed requests generated successfully.
```

---

## Run the examples

Standalone examples live in `examples/` and can be run without modifying `src/main.rs`.

```bash
# ECDSA + Ed25519 + HMAC demo with detailed output
cargo run --example crypto_demo

# All 7 exchanges dry-run
cargo run --example exchange_demo

# Rig AI agent demo (requires ANTHROPIC_API_KEY + ai-agent feature)
ANTHROPIC_API_KEY=sk-ant-... cargo run --example agent_demo --features ai-agent
```

---

## Run the tests

```bash
# All deterministic tests (no API key required)
cargo test

# With log output
cargo test -- --nocapture

# Specific test file
cargo test --test crypto_tests
cargo test --test exchange_auth_tests

# Single test by name
cargo test --test crypto_tests -- hmac_sha256_nist_test_vector

# Live Anthropic provider tests (API key required, skipped in CI)
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers --features ai-agent -- --ignored --test-threads=1
```

Use `--test-threads=1` for live tests to avoid rate-limiting concurrent API calls.

---

## Lint and format

```bash
cargo fmt --all                                    # auto-format
cargo fmt --all -- --check                         # CI: fail if formatting differs
cargo clippy --all-targets -- -D warnings          # lint with zero-warning policy
cargo doc --open                                   # browse API docs locally
```

---

## Zed IDE

If you use [Zed](https://zed.dev/), the `.zed/` directory contains a complete project configuration:

- **`settings.json`** - rust-analyzer tuned for this project (clippy check, separate analyzer target dir, inlay hints, format-on-save)
- **`tasks.json`** - 29 pre-configured tasks (build variants, test targets, examples, CI gate)
- **`debug.json`** - 12 CodeLLDB debug configurations for every binary, test, and example target

Open the project in Zed and use `Ctrl+Shift+P → task: spawn` to browse available tasks.

---

## Next steps

- Read **[Architecture](Architecture)** to understand the module structure
- Read **[Cryptographic Primitives](Cryptographic-Primitives)** for the math behind ECDSA and Ed25519
- Read **[Exchange Authentication](Exchange-Authentication)** for per-exchange signing details
- Read **[Configuration](Configuration)** to set up real API keys
- Read **[CI and Tooling](CI-and-Tooling)** for the full toolchain setup
