# Testing

`hft-crypto` ships 52 deterministic tests that run without any API key, plus a live provider test suite gated behind `#[ignore]`.

---

## Running tests

```bash
# All deterministic tests
cargo test

# With tracing/log output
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

Use `--test-threads=1` for live tests to avoid concurrent API calls hitting rate limits.

---

## Test inventory

### `tests/crypto_tests.rs` - cryptographic primitives

All tests are deterministic and require no API key.

| Test | What it asserts |
|------|----------------|
| `ecdsa_public_key_is_33_bytes_compressed` | Compressed SEC 1 key: length 33, first byte 0x02 or 0x03 |
| `ecdsa_sign_verify_multiple_messages` | Sign and verify 4 different payloads (including empty) |
| `ecdsa_standalone_verifier_works` | `EcdsaVerifier` accepts a valid signature given only the public key |
| `ecdsa_wrong_key_rejects_signature` | Signature from key A is rejected by `EcdsaVerifier` built from key B |
| `ed25519_signature_is_64_bytes` | `signature_bytes.len() == 64`, `signature_hex.len() == 128` |
| `ed25519_deterministic_property` | 5 independent calls with same key + message produce identical hex |
| `ed25519_standalone_verifier` | `Ed25519Verifier::from_hex` accepts a valid signature |
| `ed25519_cross_key_rejection` | Signature from key A fails verification under key B |
| `hmac_sha256_nist_test_vector` | RFC 4231 §4.2 NIST vector: `key = 0x0b × 20`, data = `"Hi There"` |
| `hmac_sha256_base64_is_44_chars` | Standard base64 of 32 bytes = exactly 44 characters |
| `hmac_sha512_output_is_128_hex_chars` | Hex of 64 bytes = exactly 128 characters |

### `tests/exchange_auth_tests.rs` - exchange authentication

All tests are deterministic (dry-run credentials). No live API calls.

| Test | Exchange | What it asserts |
|------|----------|----------------|
| `binance_order_has_signature_in_url` | Binance | URL contains `signature=`; `X-MBX-APIKEY` header present; method is POST |
| `binance_balance_is_get_request` | Binance | Method is GET; URL contains `/api/v3/account` |
| `kraken_order_has_api_sign` | Kraken | `API-Sign` and `API-Key` headers present; body contains `nonce=` and `ordertype=` |
| `okx_order_has_four_required_headers` | OKX | All 4 required headers present; `OK-ACCESS-SIGN` is 44-char base64 |
| `bybit_signature_is_64_hex_chars` | Bybit | `X-BAPI-SIGN` is exactly 64 lowercase hex characters |
| `coinbase_order_headers_present` | Coinbase | `CB-ACCESS-KEY`, `CB-ACCESS-SIGN`, `CB-ACCESS-TIMESTAMP` present |
| `kucoin_key_version_is_2` | KuCoin | `KC-API-KEY-VERSION` header equals `"2"` |
| `kucoin_passphrase_is_44_chars_base64` | KuCoin | HMAC-signed passphrase in `KC-API-PASSPHRASE` is 44 chars |
| `hyperliquid_order_body_contains_signature` | Hyperliquid | JSON body has `signature`, `action`, and `nonce` keys |
| `all_exchanges_produce_valid_balance_requests` | All 6 HMAC | URL and headers are non-empty for every exchange |

### Unit tests in `src/`

Each source module contains inline unit tests in `#[cfg(test)] mod tests`.

#### `src/crypto/ecdsa.rs`

| Test | Asserts |
|------|---------|
| `generate_sign_verify_roundtrip` | 64-byte signature; verifies against own key |
| `wrong_message_fails_verification` | Tampered message does not verify |
| `from_hex_roundtrip` | Key imported from hex has same public key |
| `standalone_verifier` | `EcdsaVerifier` from public key hex accepts valid signature |
| `cross_key_verification_fails` | Key B rejects signature from key A |

#### `src/crypto/ed25519.rs`

| Test | Asserts |
|------|---------|
| `generate_sign_verify_roundtrip` | 64-byte signature; verifies |
| `deterministic_signatures` | Same key + message → same sig twice |
| `tampered_message_fails` | Modified message does not verify |
| `from_hex_roundtrip` | Seed hex round-trip preserves public key |
| `standalone_verifier` | `Ed25519Verifier` from public key hex |
| `cross_key_fails` | Key B rejects key A's signature |

#### `src/crypto/hmac.rs`

| Test | Asserts |
|------|---------|
| `nist_hmac_sha256_vector` | RFC 4231 §4.2 test vector passes |
| `hmac_sha256_base64_non_empty` | Output is 44 chars |
| `different_keys_produce_different_macs` | Different secrets → different MACs |
| `hmac_sha512_length` | Output is 128 hex chars |

#### `src/exchange/binance.rs`

| Test | Asserts |
|------|---------|
| `sign_order_url_contains_signature` | URL has `signature=`, `symbol=`, `side=`; method POST |
| `sign_balance_query_structure` | Method GET; URL path; key header |
| `different_timestamps_produce_different_signatures` | Two calls each produce `signature=` |

#### `src/exchange/bybit.rs`

| Test | Asserts |
|------|---------|
| `sign_order_headers_present` | All 4 Bybit headers present |
| `signature_is_hex_64_chars` | `X-BAPI-SIGN` is 64 chars |

#### `src/exchange/coinbase.rs`

| Test | Asserts |
|------|---------|
| `sign_order_has_coinbase_headers` | 3 required headers present; method POST |

#### `src/exchange/kraken.rs`

| Test | Asserts |
|------|---------|
| `sign_order_has_api_sign_header` | `API-Sign` and `API-Key` present; method POST |
| `balance_query_body_contains_nonce` | Body contains `nonce=` |

#### `src/exchange/kucoin.rs`

| Test | Asserts |
|------|---------|
| `sign_order_kucoin_headers` | All 5 KuCoin headers present; `KC-API-KEY-VERSION` = `"2"` |

#### `src/exchange/okx.rs`

| Test | Asserts |
|------|---------|
| `sign_order_has_required_headers` | All 4 OKX headers present |
| `signature_is_base64` | `OK-ACCESS-SIGN` is 44 chars |

#### `src/exchange/hyperliquid.rs`

| Test | Asserts |
|------|---------|
| `sign_action_roundtrip` | Signed action has 64-byte signature; non-empty public key |
| `sign_order_request_has_body` | Body present; method POST; URL contains `/exchange` |
| `deterministic_signing_same_nonce` | Same key + payload + nonce → same Ed25519 signature |

---

## `tests/providers/anthropic.rs` - live tests

These tests require `ANTHROPIC_API_KEY` and the `ai-agent` feature. They are tagged `#[ignore]` so CI skips them automatically.

| Test | Asserts |
|------|---------|
| `test_live_agent_returns_valid_json` | Response is valid JSON; `action`, `reason`, `risk_level`, `exchange` keys all present |
| `test_live_agent_action_is_valid_enum` | `action` ∈ `{"execute", "skip", "wait"}` |
| `test_live_agent_risk_level_is_valid_enum` | `risk_level` ∈ `{"low", "medium", "high"}` |

---

## Adding tests

When adding a new exchange adapter:

1. Add fixture helper function in `tests/exchange_auth_tests.rs`
2. Add at minimum `sign_order_*` and `sign_balance_*` tests
3. Assert all exchange-specific required headers are present
4. Assert signature format matches the exchange spec (hex 64 chars, base64 44 chars, etc.)

For new crypto primitives:

1. Always include an NIST or RFC test vector if one exists
2. Test round-trip serialisation (from_hex / private_key_hex)
3. Test cross-key rejection (wrong key should not verify)
4. For deterministic schemes (Ed25519, HMAC), test that two calls produce the same output
