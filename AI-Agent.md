# AI Agent

The `agent` module adds an AI-powered trade analysis layer using **Rig (ARC)** and `claude-sonnet-4-6`. It is entirely optional - gated behind the `ai-agent` feature flag so the default build has zero AI-related compile-time or runtime overhead.

---

## Feature flag

```toml
# Cargo.toml
[features]
ai-agent = ["dep:rig-core"]
```

Build with the agent:

```bash
cargo build --features ai-agent
cargo run --example agent_demo --features ai-agent
```

---

## Architecture

```
User trade proposal
    │
    ▼
HftAgent::analyse_trade(symbol, side, quantity, price, exchange)
    │
    ├── rig-core ^0.37 CompletionClient
    │   model:    claude-sonnet-4-6
    │   preamble: structured JSON enforcer
    │
    └──▶ Response: { action, reason, risk_level, exchange }
             │
             ▼
    Exchange crypto layer
    (signs via ECDSA / Ed25519 / HMAC-SHA256)
```

---

## `HftAgent`

**Source**: `src/agent/hft_agent.rs`

### Construction

```rust
use hft_crypto::agent::hft_agent::HftAgent;

let agent = HftAgent::new()?;   // reads ANTHROPIC_API_KEY from env; returns Result<Self>
```

`new()` calls `dotenvy::dotenv().ok()` first, so a local `.env` file is automatically loaded in development. It returns `Result<Self>` - if `ANTHROPIC_API_KEY` is absent, construction fails with a clear error.

A `Default` impl is also provided for convenience (panics if the key is absent):

```rust
let agent = HftAgent::default();
```

### Required trait imports (internal)

In rig-core ≥ 0.36, `.agent()` is a method on the `CompletionClient` trait, not an inherent method on `anthropic::Client`. The implementation imports both required traits from `rig_core` (not `rig`):

```rust
use rig_core::{
    client::{CompletionClient, ProviderClient},
    completion::Prompt,
    providers::anthropic,
};
```

> **Why not `Arc<Client>`?** Wrapping the client in `Arc` produces `Arc<anthropic::Client>` - a type on which `.agent()` cannot be resolved because the `CompletionClient` trait is implemented for `Client` directly, not for the `Arc` wrapper. The client is stored as `anthropic::Client` and consumed per call. See [Bug Fixes](Bug-Fixes) for the full root-cause analysis.

### `analyse_trade`

```rust
pub async fn analyse_trade(
    &self,
    symbol:   &str,         // "BTC/USDT"
    side:     &str,         // "buy" | "sell"
    quantity: f64,          // 0.001
    price:    Option<f64>,  // Some(65000.0) for limit; None for market
    exchange: &str,         // "Binance"
) -> Result<String>
```

Returns a JSON string matching this schema:

```json
{
  "action":     "execute" | "skip" | "wait",
  "reason":     "One sentence explaining the decision.",
  "risk_level": "low" | "medium" | "high",
  "exchange":   "Binance"
}
```

---

## System prompt (preamble)

```
You are a senior Rust HFT engineer at mAI (🧠) specialising in
Rig (ARC) - the high-performance Rust Inference Gateway for DeFi trading.
You analyse trade parameters, assess risk, and produce structured decisions.
You always output a JSON object with keys:
  action     ("execute" | "skip" | "wait")
  reason     (one sentence)
  risk_level ("low" | "medium" | "high")
  exchange   (exchange name or "all")
Do not include any text outside the JSON object.
```

---

## Example usage

```rust
#[cfg(feature = "ai-agent")]
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let agent = hft_crypto::agent::hft_agent::HftAgent::new()?;

    let response = agent
        .analyse_trade("BTC/USDT", "buy", 0.001, Some(65_000.0), "Binance")
        .await?;

    let parsed: serde_json::Value = serde_json::from_str(&response)?;
    println!("{}", serde_json::to_string_pretty(&parsed)?);
    // {
    //   "action": "execute",
    //   "reason": "Off-peak low volatility window with reasonable limit price.",
    //   "risk_level": "low",
    //   "exchange": "Binance"
    // }
    Ok(())
}
```

Or run the pre-built example:

```bash
ANTHROPIC_API_KEY=sk-ant-... cargo run --example agent_demo --features ai-agent
```

---

## Live tests

```bash
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers --features ai-agent -- --ignored --test-threads=1
```

| Test | Asserts |
|------|---------|
| `test_live_agent_returns_valid_json` | Response is valid JSON with all 4 required keys |
| `test_live_agent_action_is_valid_enum` | `action` ∈ `{"execute", "skip", "wait"}` |
| `test_live_agent_risk_level_is_valid_enum` | `risk_level` ∈ `{"low", "medium", "high"}` |

Use `--test-threads=1` to avoid concurrent API calls hitting rate limits.

---

## Environment setup

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-...
```

See [Configuration](Configuration) for the full `.env.example` template.

---

## Integration with the exchange layer

The agent is designed to sit above the exchange layer in a full HFT pipeline:

```
HftAgent::analyse_trade()
    │  decision.action == "execute"
    ▼
BinanceAuth::sign_order() / HyperliquidAuth::sign_order_request() / …
    │
    ▼
HTTP dispatch  →  exchange endpoint
```

The exchange adapters are entirely synchronous and do not depend on the agent - the AI layer is strictly opt-in.
