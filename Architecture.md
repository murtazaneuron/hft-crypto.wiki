# Architecture

---

## System diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      hft-crypto                              │
│       Cryptographic Signing Layer for High-Frequency Trading            │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
          ┌─────────────────────────▼─────────────────────────┐
          │           CLI Entry Point  (src/main.rs)          │
          │     subcommands: crypto | exchanges | all         │
          └──────────┬─────────────────────────┬──────────────┘
                     │                         │
     ┌───────────────▼────────────┐  ┌─────────▼──────────────────────┐
     │       src/crypto/          │  │       src/exchange/            │
     │                            │  │                                │
     │  ecdsa.rs                  │  │  auth.rs                       │
     │  · EcdsaSigner             │  │  · ExchangeAuth  (trait)       │
     │  · EcdsaVerifier           │  │  · SignedRequest               │
     │  · EcdsaSignatureResult    │  │  · HmacCredentials             │
     │                            │  │  · timestamp helpers           │
     │  ed25519.rs                │  │                                │
     │  · Ed25519Signer           │  │  binance.rs   HMAC-SHA256      │
     │  · Ed25519Verifier         │  │  kraken.rs    HMAC-SHA512      │
     │  · Ed25519SignatureResult  │  │  okx.rs       HMAC-SHA256+b64  │
     │                            │  │  bybit.rs     HMAC-SHA256      │
     │  hmac.rs                   │  │  coinbase.rs  HMAC-SHA256      │
     │  · hmac_sha256()           │  │  kucoin.rs    HMAC-SHA256+pp   │
     │  · hmac_sha256_hex()       │  │  hyperliquid  Ed25519 L1       │
     │  · hmac_sha256_base64()    │  └────────────────────────────────┘
     │  · hmac_sha512()           │
     │  · hmac_sha512_hex()       │
     └────────────────────────────┘
                     │
          ┌──────────▼────────────────────────────────────────┐
          │     src/agent/   (feature = ai-agent)             │
          │                                                   │
          │   hft_agent.rs                                    │
          │   HftAgent  →  rig-core ^0.37                     │
          │                claude-sonnet-4-6                  │
          │   analyse_trade() → structured JSON decision      │
          └───────────────────────────────────────────────────┘
```

---

## Module responsibilities

### `src/crypto/`

Pure cryptographic primitives. No exchange logic, no HTTP, no async.

| File | Type / function | Responsibility |
|------|----------------|----------------|
| `ecdsa.rs` | `EcdsaSigner` | Generate, import, and sign with secp256k1 private keys |
| `ecdsa.rs` | `EcdsaVerifier` | Verify signatures with public key only (no private key) |
| `ecdsa.rs` | `EcdsaSignatureResult` | Carry raw bytes + hex + message length |
| `ed25519.rs` | `Ed25519Signer` | Deterministic signing with Curve25519 |
| `ed25519.rs` | `Ed25519Verifier` | Standalone public-key verification |
| `ed25519.rs` | `Ed25519SignatureResult` | Same shape as ECDSA result, adds `serde::Serialize` |
| `hmac.rs` | `hmac_sha256` / `hmac_sha256_hex` / `hmac_sha256_base64` | HMAC-SHA256 in raw, hex, and base64 forms |
| `hmac.rs` | `hmac_sha512` / `hmac_sha512_hex` | HMAC-SHA512 (Kraken variant) |

### `src/exchange/`

Exchange-specific authentication adapters. All depend on `src/crypto/` and all implement `ExchangeAuth`.

| File | Exchange | Signing scheme |
|------|----------|---------------|
| `auth.rs` | - | `ExchangeAuth` trait, `SignedRequest`, `HmacCredentials`, timestamp utilities |
| `binance.rs` | Binance | HMAC-SHA256 hex in query string |
| `kraken.rs` | Kraken | HMAC-SHA512 over `urlPath + SHA-256(nonce + postData)`, base64 key |
| `okx.rs` | OKX | HMAC-SHA256 base64 over `ts + method + path + body` |
| `bybit.rs` | Bybit V5 | HMAC-SHA256 hex over `ts + key + recvWindow + payload` |
| `coinbase.rs` | Coinbase Advanced Trade | HMAC-SHA256 hex over `ts + method + path + body` |
| `kucoin.rs` | KuCoin | HMAC-SHA256 base64 + V2 HMAC-signed passphrase |
| `hyperliquid.rs` | Hyperliquid | Ed25519 over `action_json + nonce_bytes` |

### `src/agent/`

Gated behind the `ai-agent` feature flag. Adds zero compile-time overhead to the default build.

| File | Type | Responsibility |
|------|------|---------------|
| `hft_agent.rs` | `HftAgent` | Wraps `anthropic::Client`, exposes `analyse_trade()` |

---

## Library entry point

`src/lib.rs` re-exports the three top-level modules so integration tests and downstream crates use `hft_crypto::` as the canonical prefix:

```rust
pub mod crypto;
pub mod exchange;

#[cfg(feature = "ai-agent")]
pub mod agent;
```

---

## `ExchangeAuth` trait

The central abstraction over all 7 exchange adapters. Any adapter implementing this trait can be swapped in without changing call sites.

```rust
pub trait ExchangeAuth {
    fn sign_order(
        &self,
        symbol: &str,
        side: &str,
        quantity: f64,
        price: Option<f64>,
    ) -> Result<SignedRequest>;

    fn sign_balance_query(&self) -> Result<SignedRequest>;

    fn exchange_name(&self) -> &'static str;
}
```

---

## `SignedRequest`

The output of every `ExchangeAuth` method. Contains everything needed to dispatch a real HTTP request - URL (including signed query string where applicable), authentication headers, and optional JSON body. The `display()` helper prints a formatted summary that contains no secret key material and is safe to log.

```rust
pub struct SignedRequest {
    pub method:      String,
    pub url:         String,
    pub headers:     HashMap<String, String>,
    pub body:        Option<String>,
    pub exchange:    String,
    pub description: String,
}
```

---

## Key design decisions

| Decision | Rationale |
|----------|-----------|
| Lib + bin targets | Integration tests are external crates; `lib` exposes the `hft_crypto::` namespace |
| Rust 2024 edition, MSRV 1.93.1 | Matches the rig upstream repository |
| `ExchangeAuth` trait | Uniform interface; swap adapters without touching call sites |
| `ai-agent` feature flag | Keeps `rig-core` out of the dep graph for deployments that don't need AI |
| `HmacCredentials` vs `KuCoinCredentials`/`OkxCredentials` | Separate structs only where an exchange requires a third credential (passphrase) |
| `Ed25519Signer` for Hyperliquid | Hyperliquid L1 uses the wallet key directly - no API secret |
| `#[ignore]` on live tests | Prevents CI failures when `ANTHROPIC_API_KEY` is absent |
| `^` semver version pins | Avoids resolver conflicts from over-constraining transitive deps |
| `strip = "debuginfo"` in release | Reduces binary size; mirrors rig upstream release profile |
| No `Arc<Client>` in `HftAgent` | `Arc<Client>` cannot resolve `.agent()` in rig-core ≥ 0.36; `CompletionClient` + `ProviderClient` must be explicitly imported from `rig_core` |
