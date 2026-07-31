# Security

---

## Dry-run mode

All demos and examples operate in **dry-run mode by default**. When exchange environment variables are absent, `HmacCredentials::from_env` and `HyperliquidAuth::from_env` substitute placeholder values. The resulting signed requests are cryptographically valid (real HMAC / Ed25519 signatures over real prehash values) but will be rejected by exchanges because the credentials are not registered.

To send live requests, populate the environment variables from `.env.example` and ensure `DRY_RUN=false` is not blocking dispatch in your application layer.

---

## Private key handling

### ECDSA secp256k1

- The `k256` crate implements `ZeroizeOnDrop` - private key bytes are zeroed in memory when the `EcdsaSigner` is dropped.
- Never log or serialize a private key. The `private_key_hex()` and `private_key_bytes()` methods exist only for import/export workflows (e.g. persisting a key to a hardware security module). Do not call them in hot-path code.
- The k256 crate uses RFC 6979 **deterministic `k` generation** - the ephemeral scalar is derived from the message hash and private key using HMAC-DRBG. This eliminates the RNG side-channel that allows private key recovery from a reused `k` in classical ECDSA.

### Ed25519 (Curve25519)

- Ed25519 is **deterministic by design** - no per-signature random nonce. Two calls with the same key and message always produce the same signature. This removes the RNG side-channel entirely.
- The Hyperliquid private key (`HYPERLIQUID_PRIVATE_KEY`) is a wallet private key, not just an API credential. Anyone in possession of this value can drain the wallet. Store it with the same security as a hardware wallet seed phrase.
- Generate a fresh key:
  ```bash
  openssl rand -hex 32
  ```

### HMAC secrets

- API secrets for HMAC-based exchanges (Binance, Kraken, OKX, Bybit, Coinbase, KuCoin) are symmetric shared secrets. They cannot be rotated by the holder alone - rotation requires action on the exchange's API management portal.
- Kraken's API secret is base64-encoded by Kraken. Store and pass it as the base64 string; the `KrakenAuth` implementation decodes it before use. Never decode it in application code.

---

## Secret storage

### Development

Use the `.env` file (gitignored). Never commit `.env` to version control.

```bash
# .gitignore already includes:
.env
.env.*
**/secrets/
**/*_secret*
**/*_private_key*
**/*api_key*
config/keys.*
```

### Production

Use a secrets manager. Recommended options:

| Platform | Service |
|----------|---------|
| AWS | Secrets Manager or Parameter Store |
| GCP | Secret Manager |
| Kubernetes | Sealed Secrets or External Secrets Operator |
| Self-hosted | HashiCorp Vault |

Never hardcode secrets in source code or `Dockerfile` build args.

### CI/CD

Inject secrets as encrypted CI environment variables (GitHub Actions: Settings → Secrets and variables → Actions). Never print secrets in CI logs - avoid `echo $API_KEY` in shell steps.

---

## Side-channel considerations for co-location HFT

In co-location rack environments, additional side-channel vectors are relevant:

| Vector | Mitigation |
|--------|------------|
| Timing side-channel on HMAC | `hmac` crate uses constant-time comparison via `subtle` |
| RNG side-channel on ECDSA `k` | Eliminated by RFC 6979 deterministic `k` in k256 |
| RNG side-channel on Ed25519 | Deterministic by specification - no random `k` at all |
| Cache side-channel | Use `release` profile with `codegen-units = 1` and `lto = true` for tighter code layout; consider `target-cpu=native` for deployment hardware |
| Memory dump of key material | `ZeroizeOnDrop` on ECDSA keys; rotate keys frequently |

---

## Reporting vulnerabilities

This is a portfolio / reference implementation published under the PBS licence for educational purposes. It is not a production financial system.

If you discover a security issue with the cryptographic implementation itself (e.g. an incorrect verification step that would cause a false positive), please report it directly to:

- **Email**: [very.kool.king@gmail.com](mailto:very.kool.king@gmail.com)
- **GitHub**: [@murtazaneuron](https://github.com/murtazaneuron)

---

## Audit status

The cryptographic primitives are implemented using well-audited upstream crates:

| Crate | Algorithm | Audit |
|-------|-----------|-------|
| `k256` | ECDSA secp256k1 | [RustCrypto audit (NCC Group)](https://github.com/RustCrypto/elliptic-curves/blob/master/k256/audit/NCC_Group_RustCrypto_Elliptic_Curves_Report_2021-04-28.pdf) |
| `ed25519-dalek` | Ed25519 | [Cryptography Engineering audit (Quarkslab)](https://blog.quarkslab.com/security-audit-of-dalek-cryptographic-libraries.html) |
| `hmac` + `sha2` | HMAC-SHA256/512 | Part of RustCrypto suite; SHA-2 NIST-validated |

The exchange-specific prehash constructions and encoding steps in this codebase are not independently audited. Review `src/exchange/` carefully before use in a production financial system.
