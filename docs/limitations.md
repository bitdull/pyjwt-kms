# Scope and limitations

pyjwt-kms extends PyJWT for remote asymmetric signing. It deliberately
does not implement a separate JWT library or general key management system.

- **Asymmetric signing only.** No KMS-backed HMAC, token encryption
  (JWE), or ML-DSA signing.
- **Local verification only.** No remote verification fallback. A trusted
  copy of the public key is required; verification uses PyJWT and
  cryptography.
- **Explicit configuration.** No automatic algorithm selection, claims,
  key discovery, `kid` assignment or key selection.
- **Lifetime caching.** No cache expiry, refresh or distributed cache.
  The application manages key rotation and revocation.
- **Public key representation.** Provider keys expose DER-encoded
  SubjectPublicKeyInfo and supported algorithms. Direct JWK export of a
  provider key is not supported; load the DER public key using
  cryptography and export the resulting local key using PyJWT.
- **Provider-specific limits.** Key types, permissions, signing input size
  limits and the handling of aliases or versions depend on the provider.
- **Provider maturity.** AWS support is stable; Google Cloud and Azure
  support are beta and should be validated in your environment before
  production use.

The issuer is responsible for appropriate token claims, and the verifier
for trust, claim validation, expiry and authorisation. A signed token is
not encrypted and the library does not provide bearer-token replay
protection.

See [Supported algorithms](algorithms.md), [Key management](key-management.md)
and the provider guides for details.
