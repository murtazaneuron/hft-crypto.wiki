# Cryptographic Primitives

The `src/crypto/` module forward-engineers three signing algorithms from their primary specifications. Each source file contains a step-by-step mathematical walkthrough in its module-level doc comment.

---

## ECDSA - secp256k1

**Source**: `src/crypto/ecdsa.rs`  
**Specification**: FIPS 186-5, SEC 1 v2.0  
**Used by**: Binance, Kraken, OKX, Bybit, Coinbase, KuCoin

### Domain parameters

| Symbol | Value |
|--------|-------|
| `p` | `2²⁵⁶ − 2³² − 977` (prime field modulus) |
| Curve | `y² ≡ x³ + 7 (mod p)` - Weierstrass short form |
| `G` | Base point (33-byte compressed SEC 1 encoding) |
| `n` | 256-bit prime group order |
| `h` | Cofactor = 1 |

### Algorithm

**Key generation**
```
d ←$ [1, n−1]       private scalar  (cryptographically-random)
Q  = d · G          public key      (elliptic-curve point multiplication)
```

**Signing** (message `m`, private key `d`)
```
e = SHA-256(m)                      hash as integer
k ←$ [1, n−1]                       ephemeral scalar - NEVER reuse
R = k · G;  r = R.x mod n
s = k⁻¹ · (e + r·d) mod n
Signature = (r, s)                  64 bytes  (32 + 32, big-endian)
```

**Verification** (message `m`, public key `Q`, signature `(r, s)`)
```
e = SHA-256(m)
w = s⁻¹ mod n
u₁ = e·w mod n;  u₂ = r·w mod n
X  = u₁·G + u₂·Q
Valid iff X.x mod n == r
```

> **Note on `k` reuse**: Reusing the ephemeral scalar `k` across two signatures mathematically leaks the private key `d`. The `k256` crate uses RFC 6979 deterministic nonce generation, which eliminates this attack surface.

### Public API

```rust
// Generate
let signer = EcdsaSigner::generate();

// Import
let signer = EcdsaSigner::from_hex("3f8a...")?;   // 32-byte hex private scalar
let signer = EcdsaSigner::from_bytes(&bytes)?;

// Export
signer.private_key_hex()                     // 64-char hex (keep secret)
signer.verifying_key_hex()                   // 66-char hex compressed pubkey
signer.verifying_key_bytes_compressed()      // [u8; 33]  SEC1 compressed
signer.verifying_key_bytes_uncompressed()    // [u8; 65]  SEC1 uncompressed

// Sign
let result: EcdsaSignatureResult = signer.sign(b"BTC/USDT BUY 0.001");
result.signature_bytes   // Vec<u8>  - 64 bytes (r || s)
result.signature_hex     // String   - 128-char lowercase hex

// Verify (combined key)
let valid: bool = signer.verify(msg, &result.signature_hex)?;

// Verify (public key only - no private key needed)
let verifier = EcdsaVerifier::from_hex(&signer.verifying_key_hex())?;
let valid: bool = verifier.verify(msg, &result.signature_hex)?;
```

### Why secp256k1 for HFT?

- **EVM native curve** - Bitcoin, Ethereum, and all EVM chains use secp256k1, so the same key material signs both on-chain transactions and exchange REST requests.
- **64-byte compact form** - exchanges accept raw `r‖s` without DER framing overhead.
- **128-bit classical security level** - adequate for exchange authentication lifetimes.
- **Hardware acceleration** - dedicated secp256k1 ASICs are available in co-location racks.

---

## Ed25519 - Curve25519

**Source**: `src/crypto/ed25519.rs`  
**Specification**: RFC 8032  
**Used by**: Hyperliquid (L1 wallet key), Solana

### Domain parameters

| Symbol | Value |
|--------|-------|
| `p` | `2²⁵⁵ − 19` |
| Curve | `−x² + y² ≡ 1 + d·x²·y² (mod p)` - Twisted Edwards |
| `d` | `−121665/121666 mod p` |
| `B` | Base point (`y = 4/5 mod p, x > 0`) |
| `ℓ` | `2²⁵² + 27742317777372353535851937790883648493` |
| `h` | Cofactor = 8 |

### Algorithm

**Key generation**
```
s = 32-byte random seed
H = SHA-512(s)                     64 bytes
a = clamp(H[0..32]):
    H[0]  &= 248                   clear 3 low bits (cofactor 8)
    H[31] &= 127                   clear high bit
    H[31] |= 64                    set second-highest bit
A = a · B                          public key - 32-byte compressed point
P = H[32..64]                      nonce prefix (secret, deterministic)
```

**Signing** (message `M`)
```
r = SHA-512(P ‖ M) mod ℓ           deterministic - no random k
R = r · B                          32-byte compressed point
S = (r + SHA-512(R ‖ A ‖ M) · a) mod ℓ
Signature = R ‖ S                  64 bytes total
```

**Verification** (message `M`, public key `A`, signature `R‖S`)
```
k = SHA-512(R ‖ A ‖ M) mod ℓ
Valid iff  8·S·B == 8·R + 8·k·A    cofactor-8 multiplication guards small-subgroup attacks
```

### Public API

```rust
// Generate
let signer = Ed25519Signer::generate();

// Import
let signer = Ed25519Signer::from_hex("a3f1...")?;   // 32-byte hex seed
let signer = Ed25519Signer::from_bytes(&[0u8; 32]);

// Export
signer.private_key_hex()     // 64-char hex seed
signer.verifying_key_hex()   // 64-char hex public key

// Sign
let result: Ed25519SignatureResult = signer.sign(b"ETH/USDC SELL 1.5");
result.signature_bytes        // Vec<u8> - 64 bytes (R || S)
result.signature_hex          // String  - 128-char lowercase hex

// Determinism check
assert_eq!(signer.sign(msg).signature_hex, signer.sign(msg).signature_hex);

// Verify (combined key)
let valid = signer.verify(msg, &result.signature_hex)?;

// Verify (public key only)
let verifier = Ed25519Verifier::from_hex(&signer.verifying_key_hex())?;
let valid = verifier.verify(msg, &result.signature_hex)?;
```

### Why Ed25519 for HFT?

- **Deterministic** - no per-signature randomness, eliminating RNG side-channel attacks critical in co-location environments.
- **Fast** - approximately 10× faster signing than ECDSA secp256k1 on the same hardware.
- **Compact** - 64-byte signatures and 32-byte public keys.
- **Fault-attack resistant** - the nonce is derived from `SHA-512(P ‖ M)`, so fault attacks that exploit `k`-reuse in ECDSA do not apply.
- **Hyperliquid + Solana native** - the wallet key IS the account; no separate API secret.

---

## HMAC - RFC 2104

**Source**: `src/crypto/hmac.rs`  
**Specification**: RFC 2104, NIST FIPS 198-1  
**Used by**: Binance, OKX, Bybit, Coinbase, KuCoin (SHA-256), Kraken (SHA-512)

### Algorithm

```
HMAC-SHA256(K, M):
  if |K| > 64: K = SHA-256(K)          block size B = 64 for SHA-256
  if |K| < 64: K = K ‖ 0x00...         pad to 64 bytes
  i_key_pad = K ⊕ (0x36 × 64)          inner padding constant
  o_key_pad = K ⊕ (0x5C × 64)          outer padding constant
  inner  = SHA-256(i_key_pad ‖ M)
  result = SHA-256(o_key_pad ‖ inner)   32 bytes
```

For SHA-512 the block size is 128 and the output is 64 bytes; the structure is identical.

### NIST test vector

The implementation is validated against the RFC 4231 §4.2 NIST test vector:

```
Key  : 0x0b × 20
Data : "Hi There"
Expected HMAC-SHA256:
  b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7
```

This test is run in both unit tests (`src/crypto/hmac.rs`) and integration tests (`tests/crypto_tests.rs`).

### Public API

```rust
// Raw 32-byte digest
let digest: [u8; 32] = hmac_sha256(key, message)?;

// Hex string - used by Binance, Bybit
let hex: String = hmac_sha256_hex(key, message)?;

// Base64 string - used by OKX, KuCoin, Coinbase
let b64: String = hmac_sha256_base64(key, message)?;

// SHA-512 variants - used by Kraken
let digest512: [u8; 64] = hmac_sha512(key, message)?;
let hex512: String      = hmac_sha512_hex(key, message)?;
```

### Why HMAC for exchange auth?

- No asymmetric key pair required - both sides share a secret (the API secret).
- Computationally infeasible to forge without the secret - even knowing the output.
- Standardised across five of the seven target exchanges.
- Efficient - hardware AES-NI accelerates SHA-256 on modern CPUs.
