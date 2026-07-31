# hft-crypto Wiki

> **mAI (🧠)** · Technology Lead · [Murtaza Ali Imtiaz](https://github.com/murtazaneuron) · July 2019 – present  
> Proprietary software - see [LICENSE-MAI](https://github.com/murtazaneuron/hft-crypto/blob/main/LICENSE-MAI)

[![Rust](https://img.shields.io/badge/rust-1.93.1+-orange)](https://www.rust-lang.org/)
[![Edition](https://img.shields.io/badge/Edition-2024-blue)](https://doc.rust-lang.org/edition-guide/)
[![rig-core](https://img.shields.io/badge/rig--core-0.37+-purple)](https://rig.rs)
[![License: MAI](https://img.shields.io/badge/license-MAI-blue)](https://github.com/murtazaneuron/hft-crypto/blob/main/LICENSE-MAI)

> **Cryptographic signing layer for high-frequency trading**  
> ECDSA / Ed25519 forward-engineering · 7-exchange API authentication · Rig (ARC) AI agent  
> mAI (🧠) · Technology Lead: Murtaza Ali Imtiaz

---

## What this project is

`hft-crypto` is a production-quality Rust library that forward-engineers **ECDSA (secp256k1)** and **Ed25519 (Curve25519)** from their mathematical specifications and applies them to produce authenticated REST API requests for seven cryptocurrency exchanges. An optional AI agent layer powered by **Rig (ARC) / claude-sonnet-4-6** adds structured trade-analysis capabilities.

Every algorithm is implemented with full mathematical commentary derived from the original specifications (FIPS 186-5, RFC 8032, RFC 2104), making the codebase a complete, self-explanatory reference for cryptographic signing in HFT systems.

---

## Wiki pages

| Page | Contents |
|------|----------|
| **[Getting Started](Getting-Started)** | Prerequisites, setup, build, first run |
| **[Architecture](Architecture)** | Layer diagram, module map, design decisions |
| **[Cryptographic Primitives](Cryptographic-Primitives)** | ECDSA, Ed25519, HMAC - math + implementation |
| **[Exchange Authentication](Exchange-Authentication)** | All 7 exchanges - signing schemes, headers, examples |
| **[AI Agent](AI-Agent)** | Rig (ARC) HftAgent, feature flag, structured output |
| **[API Reference](API-Reference)** | Public types, traits, and functions |
| **[Testing](Testing)** | Full test inventory, running live tests |
| **[Configuration](Configuration)** | Environment variables, `.env` file, dry-run mode |
| **[CI and Tooling](CI-and-Tooling)** | GitHub Actions, rustfmt, clippy, Zed IDE, MSRV |
| **[Contributing](Contributing)** | Dev workflow, code style, adding a new exchange |
| **[Security](Security)** | Key management, secret hygiene, side-channel notes |
| **[Changelog](Changelog)** | Version history |
| **[Bug Fixes](Bug-Fixes)** | Root-cause analysis of resolved issues |

---

## Quick start

```bash
git clone https://github.com/murtazaneuron/hft-crypto
cd hft-crypto
cargo run          # ECDSA + Ed25519 + 7-exchange dry-run demo
cargo test         # 52 deterministic tests - no API key needed
```

---

## Repository layout at a glance

```
src/
  crypto/       ← ECDSA, Ed25519, HMAC primitives (forward-engineered from spec)
  exchange/     ← 7 exchange auth adapters (ExchangeAuth trait)
  agent/        ← Rig AI agent (--features ai-agent)
tests/          ← integration tests + live provider tests
examples/       ← runnable demos (crypto_demo, exchange_demo, agent_demo)
docs/           ← architecture diagram, DSA math reference
.zed/           ← settings.json, tasks.json, debug.json (Zed IDE)
```

---

## Related repositories

| Repo | Description |
|------|-------------|
| [hft-optimus](https://github.com/murtazaneuron/hft-optimus) | Full HFT platform: PEV loop, Smart Order Routing, AVM, Solana |
| [hft-onchain](https://github.com/murtazaneuron/hft-onchain) | rig-onchain-kit, SignerContext, Jupiter swap |
| [arc-forge-defi](https://github.com/murtazaneuron/hft-onchain) | ARC Forge, sniper-bot prevention |

---

© 2026 [Murtaza Ali Imtiaz](https://github.com/murtazaneuron) · mAI (🧠)
