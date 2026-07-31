# Configuration

All runtime configuration is supplied through environment variables. In development, these can be loaded from a `.env` file using `dotenvy`.

---

## Quick setup

```bash
cp .env.example .env
# Edit .env with your values
```

The project runs fully in **dry-run mode** when no environment variables are set - all examples and demos use placeholder credentials and produce correctly-formed (but unauthorised) signed requests.

---

## Environment variables

### AI agent

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Only for `--features ai-agent` | API key from [console.anthropic.com](https://console.anthropic.com) |

### Binance

| Variable | Description |
|----------|-------------|
| `BINANCE_API_KEY` | API key from [Binance API management](https://www.binance.com/en/my/settings/api-management) |
| `BINANCE_API_SECRET` | HMAC-SHA256 secret |

### Kraken

| Variable | Description |
|----------|-------------|
| `KRAKEN_API_KEY` | API key from [Kraken API settings](https://www.kraken.com/u/security/api) |
| `KRAKEN_API_SECRET` | **Base64-encoded** API secret - Kraken encodes the secret before providing it |

> ⚠ Kraken's API secret is base64 on the Kraken side. The library calls `base64_decode(api_secret)` before using it as the HMAC key. Using the raw string produces an incorrect signature.

### OKX

| Variable | Description |
|----------|-------------|
| `OKX_API_KEY` | API key from [OKX API management](https://www.okx.com/account/my-api) |
| `OKX_API_SECRET` | HMAC-SHA256 secret |
| `OKX_PASSPHRASE` | Passphrase set at API key creation |

### Bybit

| Variable | Description |
|----------|-------------|
| `BYBIT_API_KEY` | API key from [Bybit API management](https://www.bybit.com/app/user/api-management) |
| `BYBIT_API_SECRET` | HMAC-SHA256 secret |

### Coinbase Advanced Trade

| Variable | Description |
|----------|-------------|
| `COINBASE_API_KEY` | API key from [Coinbase API settings](https://www.coinbase.com/settings/api) |
| `COINBASE_API_SECRET` | HMAC-SHA256 secret |

### KuCoin

| Variable | Description |
|----------|-------------|
| `KUCOIN_API_KEY` | API key from [KuCoin API management](https://www.kucoin.com/account/api) |
| `KUCOIN_API_SECRET` | HMAC-SHA256 secret |
| `KUCOIN_PASSPHRASE` | Passphrase set at API key creation |

### Hyperliquid

| Variable | Description |
|----------|-------------|
| `HYPERLIQUID_PRIVATE_KEY` | 64-character hex Ed25519 seed (your wallet private key) |

Generate a fresh key:
```bash
openssl rand -hex 32
```

> ⚠ This is your Hyperliquid **wallet private key**. Anyone with this value controls your account. Store it with the same security as a hardware wallet seed phrase.

### General

| Variable | Description |
|----------|-------------|
| `DRY_RUN` | Set to `true` to enforce dry-run mode even when real keys are present |

---

## `.env.example`

The repository includes a complete template:

```bash
# AI Agent (Rig / ARC)
ANTHROPIC_API_KEY=

# Binance
BINANCE_API_KEY=
BINANCE_API_SECRET=

# Kraken  (API secret must be the base64 string Kraken provides)
KRAKEN_API_KEY=
KRAKEN_API_SECRET=

# OKX
OKX_API_KEY=
OKX_API_SECRET=
OKX_PASSPHRASE=

# Bybit
BYBIT_API_KEY=
BYBIT_API_SECRET=

# Coinbase Advanced Trade
COINBASE_API_KEY=
COINBASE_API_SECRET=

# KuCoin
KUCOIN_API_KEY=
KUCOIN_API_SECRET=
KUCOIN_PASSPHRASE=

# Hyperliquid  (64-char hex Ed25519 seed)
HYPERLIQUID_PRIVATE_KEY=

# Dry-run mode
DRY_RUN=true
```

---

## Dry-run fallbacks

When an environment variable is absent, `HmacCredentials::from_env` and `HyperliquidAuth::from_env` silently substitute safe placeholder values:

```rust
// HmacCredentials::from_env
let api_key = std::env::var("BINANCE_API_KEY")
    .unwrap_or_else(|_| "DRY_RUN_BINANCE_API_KEY".to_string());

// HyperliquidAuth::from_env
let signer = match std::env::var("HYPERLIQUID_PRIVATE_KEY") {
    Ok(hex) => Ed25519Signer::from_hex(&hex)?,
    Err(_)  => {
        tracing::warn!("HYPERLIQUID_PRIVATE_KEY not set - using ephemeral dry-run key");
        Ed25519Signer::generate()
    }
};
```

This means all demos and tests run without any `.env` setup - they simply won't be accepted by real exchange endpoints.

---

## Security reminders

- The `.env` file is listed in `.gitignore` and must never be committed.
- Private keys and API secrets should be stored in a secrets manager (e.g. AWS Secrets Manager, HashiCorp Vault) in production.
- The Hyperliquid private key is equivalent to a wallet seed phrase - treat it accordingly.
- See [Security](Security) for full key-management guidance.
