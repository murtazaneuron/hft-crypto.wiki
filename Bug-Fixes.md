# Bug Fixes

Root-cause analysis of all resolved issues in `hft-crypto`. Each entry documents the symptom, the root cause, and the exact fix applied.

---

## Fix 1 - `Arc<anthropic::Client>` in `HftAgent::new()`

**File**: `src/agent/hft_agent.rs`  
**Introduced in**: v0.1.0  
**Fixed in**: v0.2.0

### Symptom

Calling `self.client.agent(...)` on `HftAgent` produced compiler error **E0599** ("no method named `agent` found for type `Arc<anthropic::Client>`").

### Root cause

The original constructor wrapped the client in `Arc::new(...)`:

```rust
// v0.1.0 - broken
use std::sync::Arc;

pub struct HftAgent {
    client: Arc<anthropic::Client>,
}

impl HftAgent {
    pub fn new() -> Self {
        let client = Arc::new(anthropic::Client::from_env());
        Self { client }
    }
}
```

In rig-core ≥ 0.36, `.agent()` is a method on the `CompletionClient` trait, which is implemented by `anthropic::Client` directly - not by `Arc<anthropic::Client>`. Rust's trait method resolution does not search through `Arc` wrappers.

Additionally, `Arc` was unnecessary: the client is consumed immediately by `.agent().preamble().build()` within `analyse_trade` and is never shared across threads.

### Fix

Remove `Arc`, remove `use std::sync::Arc`, store `client: anthropic::Client` directly:

```rust
// v0.2.0 - correct
pub struct HftAgent {
    client: anthropic::Client,
}

impl HftAgent {
    pub fn new() -> Result<Self> {
        let _ = dotenvy::dotenv();
        let client = anthropic::Client::from_env()?;
        Ok(Self { client })
    }
}
```

---

## Fix 2 - Missing `CompletionClient` + `ProviderClient` trait imports

**File**: `src/agent/hft_agent.rs`  
**Introduced in**: v0.1.0  
**Fixed in**: v0.2.0

### Symptom

Even after removing `Arc`, `.agent()` still failed to resolve with E0599.

### Root cause

In rig-core ≥ 0.36, `.agent()` is defined on the `CompletionClient` trait and client construction requires `ProviderClient` in scope. Rust's method resolution only finds trait methods when the trait is explicitly imported via a `use` item - it does not search all transitive trait implementations automatically.

The original import was incomplete:

```rust
// v0.1.0 - incomplete import
use rig_core::{
    completion::Prompt,
    providers::anthropic,
};
// CompletionClient and ProviderClient were not imported
```

### Fix

Add both traits to the import block:

```rust
// v0.2.0 - correct
use rig_core::{
    client::{CompletionClient, ProviderClient},
    completion::Prompt,
    providers::anthropic,
};
```

This matches the canonical import in all official rig-core 0.36+ documentation and examples. Note the crate is `rig_core` (underscore), not `rig` (the workspace alias used in some older examples).

---

## Fix 3 - Exact `=` version pins for core dependencies

**File**: `Cargo.toml`  
**Introduced in**: v0.1.0  
**Fixed in**: v0.2.0

### Symptom

Cargo resolver failed with conflicts when downstream crates needed different patch versions of `hmac`, `sha2`, `ed25519-dalek`, or `clap`.

### Root cause

Four dependencies were pinned with exact (`=`) version constraints:

```toml
# v0.1.0 - over-constrained
ed25519-dalek = { version = "=2.1.1", features = ["rand_core"] }
hmac          = "=0.12.1"
sha2          = "=0.10.9"
clap          = { version = "=4.4.18", features = ["derive"] }
```

Exact pins prevent Cargo from selecting any patch release to resolve transitive dependency conflicts. While exact pinning is sometimes necessary to lock a known-good state, it is unnecessarily restrictive here - all four crates follow semver and their minor/patch releases are backwards-compatible.

### Fix

Relax all four to semver-compatible (`^`) ranges:

```toml
# v0.2.0 - correct
ed25519-dalek = { version = "^2",  features = ["rand_core"] }
hmac          = "^0.12"
sha2          = "^0.10"
clap          = { version = "^4",  features = ["derive"] }
```

---

## Fix 4 - `thiserror` version `1.0` → `^2`

**File**: `Cargo.toml`  
**Introduced in**: v0.1.0  
**Fixed in**: v0.2.0

### Symptom

The `thiserror` 2.x API was unavailable; dependency graphs mixing projects using 1.x and 2.x caused duplicate symbol warnings.

### Root cause

The original dependency was `thiserror = "1.0"`, which resolves to the 1.x series only. `thiserror` 2.0 was released in late 2024 with ergonomic improvements and is the version preferred by `rig-core` and related crates in the mAI (🧠) ecosystem.

### Fix

```toml
thiserror = "^2"
```

---

## Fix 5 - Missing `dotenvy` dependency

**File**: `Cargo.toml`  
**Introduced in**: v0.1.0  
**Fixed in**: v0.2.0

### Symptom

Running `HftAgent::new()` or any example that calls `dotenvy::dotenv()` produced a compile error: `use of undeclared crate or module 'dotenvy'`.

### Root cause

The project reads environment variables for API keys in development but had no mechanism for loading a `.env` file. The `dotenvy` crate was used in `hft_agent.rs` and in examples but was absent from `Cargo.toml`.

### Fix

```toml
dotenvy = "^0.15"
```

`dotenvy::dotenv().ok()` is called at the start of `HftAgent::new()` and in all examples. The `.ok()` discards the error if `.env` is absent (expected in CI and production), making it entirely non-fatal.
