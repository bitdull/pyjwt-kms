# Error handling

pyjwt-kms uses standard PyJWT exceptions where relevant and allows
cloud SDK exceptions to propagate. There is no library-specific
exception hierarchy.

Distinguish a rejected token from a misconfigured key or an unavailable
signing service.

## Verification

`InvalidTokenError` covers failures such as an invalid signature, an
expired token, invalid claims and an unacceptable algorithm.
`InvalidAlgorithmError` is also raised when the provider's cached
algorithm metadata or the public key's family or curve does not match
the token's algorithm.

Other failures can occur independently of the token:

- `jwt.InvalidKeyError`: invalid key configuration or incompatible key
  metadata, such as a key whose usage or operations do not allow verification.
- `ImportError`: local cryptography is required but unavailable.
- Cloud SDK exceptions: public key retrieval failed, for example because
  permissions are missing or the service is unavailable.
- Public key parsing errors: malformed or unsupported public key material.

Do not broadly catch all exceptions and report them as invalid tokens.
A service or configuration failure needs separate operational handling.
Always fail closed; never process claims from an unverified token.

You can fetch `key.public_key()` during start-up to discover metadata
retrieval failures before accepting requests. This does not perform a
signature verification.

## Signing

A signing call can raise a provider SDK exception, for example when a key
is disabled, signing is not authorised, an algorithm is unsupported by the
key or a provider quota is reached.

The adapters also raise `jwt.InvalidKeyError` for invalid or incompatible
configuration they detect locally. `ValueError` can indicate a malformed
ECDSA signature returned by a provider or oversized EdDSA signing input on
AWS. Invalid identifier formats are rejected by the GCP and Azure
constructors.

Do not issue a token when signing fails. Let the application's normal
operational error handling and retry policy deal with the failure; do not
fall back to a different algorithm or key unless that is explicitly part
of your trusted configuration.

See each provider guide for more specific failure cases.
