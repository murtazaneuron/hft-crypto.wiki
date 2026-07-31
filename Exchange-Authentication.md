# Exchange Authentication

All 7 exchange adapters live in `src/exchange/` and implement the `ExchangeAuth` trait. They all share:

- A single output type: `SignedRequest` (URL + headers + optional body)
- The dry-run default: placeholder credentials are used when env vars are absent

---

## Authentication schemes at a glance

| Exchange | Algorithm | Signature | Auth header(s) |
|----------|-----------|-----------|----------------|
| Binance | HMAC-SHA256 | hex in query string | `X-MBX-APIKEY` |
| Kraken | HMAC-SHA512 + SHA-256 | base64 in header | `API-Key`, `API-Sign` |
| OKX | HMAC-SHA256 | base64 in header | `OK-ACCESS-KEY`, `OK-ACCESS-SIGN`, `OK-ACCESS-TIMESTAMP`, `OK-ACCESS-PASSPHRASE` |
| Bybit | HMAC-SHA256 | hex in header | `X-BAPI-API-KEY`, `X-BAPI-SIGN`, `X-BAPI-TIMESTAMP`, `X-BAPI-RECV-WINDOW` |
| Coinbase | HMAC-SHA256 | hex in header | `CB-ACCESS-KEY`, `CB-ACCESS-SIGN`, `CB-ACCESS-TIMESTAMP` |
| KuCoin | HMAC-SHA256 | base64 in header + V2 passphrase | `KC-API-KEY`, `KC-API-SIGN`, `KC-API-TIMESTAMP`, `KC-API-PASSPHRASE`, `KC-API-KEY-VERSION` |
| Hyperliquid | Ed25519 | `r‖s` in JSON body | (none - key = wallet) |

---

## Binance

**Source**: `src/exchange/binance.rs`  
**API docs**: https://binance-docs.github.io/apidocs/spot/en/#signed-trade-and-user_data-endpoint-security

### Signing scheme

```
totalParams  = queryString + requestBody   (concatenated, no separator)
signature    = HMAC-SHA256(apiSecret, totalParams)  → lowercase hex
```

The signature is appended as the last query parameter: `&signature=<hex>`.

### Prehash construction

```
symbol=BTCUSDT&side=BUY&type=LIMIT&quantity=0.00100000
  &price=65000.00&timeInForce=GTC&recvWindow=5000&timestamp=<ms>
```

### Example

```rust
use hft_crypto::exchange::{
    auth::{ExchangeAuth, HmacCredentials},
    binance::BinanceAuth,
};

let auth = BinanceAuth::new(HmacCredentials::new("MY_KEY", "MY_SECRET"));
let req  = auth.sign_order("BTCUSDT", "BUY", 0.001, Some(65_000.0))?;
req.display();
// POST https://api.binance.com/api/v3/order?...&signature=<hex>
// Header: X-MBX-APIKEY: MY_KEY
```

---

## Kraken

**Source**: `src/exchange/kraken.rs`  
**API docs**: https://docs.kraken.com/api/docs/guides/rest-authentication

### Signing scheme (more complex than most)

```
nonce        = microseconds since Unix epoch (monotonically increasing)
postData     = "nonce=<nonce>&<other params>"
step1        = SHA-256(nonce + postData)         → 32-byte hash
message      = urlPath_bytes ‖ step1
key          = base64_decode(apiSecret)          ← Kraken-specific: secret is base64
signature    = HMAC-SHA512(key, message)         → 64 bytes
result       = base64_encode(signature)
```

> **Common bug**: Kraken's API secret must be base64-decoded before use as the HMAC key. Raw use of the secret string produces an incorrect signature.

### Example

```rust
use hft_crypto::exchange::{
    auth::{ExchangeAuth, HmacCredentials},
    kraken::KrakenAuth,
};

// Kraken secrets are base64-encoded strings
let auth = KrakenAuth::new(HmacCredentials::new("MY_KEY", "S2Vya2VuU2VjcmV0"));
let req  = auth.sign_order("XBTUSD", "buy", 0.001, Some(65_000.0))?;
// POST https://api.kraken.com/0/private/AddOrder
// Header: API-Key:  MY_KEY
// Header: API-Sign: <base64(HMAC-SHA512(...))>
// Body:   nonce=1700000000000000&ordertype=limit&type=buy&volume=0.00100000&...
```

---

## OKX

**Source**: `src/exchange/okx.rs`  
**API docs**: https://www.okx.com/docs-v5/en/#overview-rest-authentication

### Signing scheme

```
timestamp    = ISO-8601 UTC, e.g. "2024-01-15T12:00:00.000Z"
prehash      = timestamp + method + requestPath + body
signature    = base64( HMAC-SHA256(apiSecret, prehash) )
```

### Required headers

```
OK-ACCESS-KEY         API key
OK-ACCESS-SIGN        base64 HMAC-SHA256
OK-ACCESS-TIMESTAMP   ISO-8601 timestamp
OK-ACCESS-PASSPHRASE  passphrase set at API key creation
```

### Credentials

OKX requires three credentials - use `OkxCredentials` (not `HmacCredentials`):

```rust
use hft_crypto::exchange::okx::{OkxAuth, OkxCredentials};

let auth = OkxAuth::new(OkxCredentials::new("MY_KEY", "MY_SECRET", "MY_PASS"));
let req  = auth.sign_order("BTC-USDT", "buy", 0.001, Some(65_000.0))?;
```

---

## Bybit

**Source**: `src/exchange/bybit.rs`  
**API docs**: https://bybit-exchange.github.io/docs/v5/guide

### Signing scheme (V5 Unified)

```
timestamp    = milliseconds since Unix epoch
recv_window  = 5000 ms (allowed clock skew)
prehash      = timestamp + api_key + recv_window + queryString_or_body
signature    = HMAC-SHA256(apiSecret, prehash)  → hex
```

### Required headers

```
X-BAPI-API-KEY       API key
X-BAPI-SIGN          hex HMAC-SHA256 signature
X-BAPI-TIMESTAMP     milliseconds timestamp
X-BAPI-RECV-WINDOW   recv window (5000)
```

### Example

```rust
use hft_crypto::exchange::{
    auth::{ExchangeAuth, HmacCredentials},
    bybit::BybitAuth,
};

let auth = BybitAuth::new(HmacCredentials::new("MY_KEY", "MY_SECRET"));
let req  = auth.sign_order("BTCUSDT", "Buy", 0.001, Some(65_000.0))?;
// X-BAPI-SIGN is a 64-char lowercase hex string
```

---

## Coinbase Advanced Trade

**Source**: `src/exchange/coinbase.rs`  
**API docs**: https://docs.cdp.coinbase.com/advanced-trade/docs/rest-api-auth

### Signing scheme

```
timestamp    = Unix seconds (string)
prehash      = timestamp + method + requestPath + body
signature    = HMAC-SHA256(apiSecret, prehash)  → hex
```

### Required headers

```
CB-ACCESS-KEY        API key
CB-ACCESS-SIGN       hex HMAC-SHA256 signature
CB-ACCESS-TIMESTAMP  Unix seconds timestamp
```

Note: Coinbase uses **seconds** (not milliseconds) for the timestamp.

---

## KuCoin

**Source**: `src/exchange/kucoin.rs`  
**API docs**: https://docs.kucoin.com/#authentication

### Signing scheme (V2)

```
timestamp    = milliseconds since Unix epoch
prehash      = timestamp + method + endpoint + body
signature    = base64( HMAC-SHA256(apiSecret, prehash) )
passphrase   = base64( HMAC-SHA256(apiSecret, passphrase_plaintext) )
```

> **V2 passphrase**: The passphrase is itself HMAC-SHA256 signed with the API secret (not sent in plaintext as in V1). The header `KC-API-KEY-VERSION: 2` signals this to the server.

### Required headers

```
KC-API-KEY          API key
KC-API-SIGN         base64 HMAC-SHA256 signature (44 chars)
KC-API-TIMESTAMP    ms timestamp
KC-API-PASSPHRASE   HMAC-SHA256 signed passphrase (44 chars)
KC-API-KEY-VERSION  "2"
```

### Credentials

KuCoin requires three credentials - use `KuCoinCredentials`:

```rust
use hft_crypto::exchange::kucoin::{KuCoinAuth, KuCoinCredentials};

let auth = KuCoinAuth::new(KuCoinCredentials::new("MY_KEY", "MY_SECRET", "MY_PASS"));
let req  = auth.sign_order("BTC-USDT", "buy", 0.001, Some(65_000.0))?;
```

---

## Hyperliquid

**Source**: `src/exchange/hyperliquid.rs`  
**API docs**: https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/signing

### Why Ed25519, not HMAC?

Hyperliquid is a fully on-chain order book - every action is an L1 transaction. There is no "API secret": the **Ed25519 private key is the wallet**. The public key maps directly to the account address on the Hyperliquid L1 chain.

### Signing scheme

```
action      = JSON object (order, cancel, transfer, …)
nonce       = milliseconds timestamp (replay protection)
prehash     = action_json_bytes ‖ nonce_bytes (8 bytes, big-endian u64)
signature   = Ed25519.sign(private_key, prehash)  → R ‖ S  (64 bytes)
```

The signature is split into `r` (first 32 bytes as hex) and `s` (last 32 bytes as hex) and included in the JSON body:

```json
{
  "action":    { "type": "order", ... },
  "signature": { "r": "<32-byte-hex>", "s": "<32-byte-hex>" },
  "nonce":     1700000000000,
  "vaultAddress": null
}
```

### Key generation

```rust
use hft_crypto::{
    crypto::ed25519::Ed25519Signer,
    exchange::hyperliquid::HyperliquidAuth,
};

// Generate a fresh ephemeral key (dry-run)
let auth = HyperliquidAuth::new(Ed25519Signer::generate());

// Or load from env (production)
let auth = HyperliquidAuth::from_env()?;  // reads HYPERLIQUID_PRIVATE_KEY

let req = auth.sign_order_request("BTC", "buy", 0.001, Some(65_000.0))?;
```

---

## Using `ExchangeAuth` generically

Because all adapters implement `ExchangeAuth`, they can be used behind a trait object for runtime dispatch:

```rust
use hft_crypto::exchange::auth::ExchangeAuth;

fn print_signed_order(auth: &dyn ExchangeAuth, symbol: &str) -> anyhow::Result<()> {
    let req = auth.sign_order(symbol, "BUY", 0.001, Some(65_000.0))?;
    req.display();
    Ok(())
}
```

---

## Shared infrastructure (`src/exchange/auth.rs`)

### Timestamp helpers

| Function | Returns | Used by |
|----------|---------|---------|
| `timestamp_ms()` | `u64` milliseconds | Binance, Bybit, KuCoin, Hyperliquid |
| `timestamp_s()` | `u64` seconds | Coinbase |
| `timestamp_iso8601()` | `String` ISO-8601 | OKX |

### `HmacCredentials::from_env`

Falls back to dry-run placeholder values when environment variables are absent, so demos compile and run without any `.env` setup:

```rust
let api_key = std::env::var("BINANCE_API_KEY")
    .unwrap_or_else(|_| "DRY_RUN_BINANCE_API_KEY".to_string());
```
