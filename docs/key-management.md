# Key management

pyjwt-kms handles signing with a remote key and local verification with the
corresponding public key. Your application is responsible for establishing
trust, choosing keys and managing their lifecycle.

## Public keys and metadata

All provider keys expose `public_key()`:

```python
public_key = key.public_key()
public_key.der         # DER-encoded SubjectPublicKeyInfo
public_key.algorithms  # tuple of supported JWT algorithm names
```

Calling `public_key()` retrieves metadata and public key material from the
provider on first use and requires the provider's public key read permission.
It does not itself load the key into cryptography. AWS returns additional
metadata such as the concrete key ARN and native signing algorithms.

You can distribute the public key to a separate verifier, as described in
[Verification](verification.md). Only accept public keys that you trust.

## Caching

Reuse the provider key object. Each instance caches a successful public key
retrieval and, during verification, its loaded cryptography public key for
the lifetime of the instance. Concurrent initial public key retrievals share
the cache. If a fetch fails, the failure is not cached.

There is no cache expiry or automatic refresh; separate instances and
processes have their own caches. Local verification does not contact the
remote service after the relevant public key has been cached.

## Key identity

The providers handle key identifiers differently:

| Provider | Identity and rotation |
| --- | --- |
| [AWS KMS](aws.md#aliases) | A key ARN names a concrete key; an alias may move. Most signing follows an alias while cached verification does not. ES256/ES256K with the default curve check sign using the checked key ARN. |
| [Google Cloud KMS](gcp.md#key-identifiers-and-credentials) | A complete versioned key resource name is required. |
| [Azure](azure.md#key-identifiers) | A versioned URL identifies one version. An unversioned URL is resolved and pinned on first use. |

Prefer stable concrete key identifiers where possible. Do not equate a JWT
`kid` with a provider key name or alias unless your trusted configuration
explicitly defines that relationship.

## Rotate a signing key

A safe rotation depends on both issuer and verifier configuration:

1. Provision a new signing key that supports the expected JWT algorithm.
2. Associate it with a new application-defined `kid`. Distribute its trusted
   public key to verifiers before issuing tokens with it.
3. Create a new provider key object and start signing with the new key and
   new `kid`.
4. Retain the old public key for verification until tokens signed with it
   expire (including any allowed clock skew), unless you need to revoke
   trust immediately.
5. Remove the old key from the trusted verification configuration once it
   is no longer needed.

pyjwt-kms does not automate these steps or publish a JWKS endpoint.

## Revoke trust

```{warning}
Disabling or deleting a cloud key stops future signing when the provider
enforces that change, but does not invalidate signatures already issued.
It also does not stop verification with an already cached public key.
```

If a key is compromised or you need to withdraw trust immediately, remove
its verification key and `kid` from trusted configuration and discard
any cached copies across your verifiers. A remote key's enabled status,
permissions or availability are not consulted during local verification.

Use short token lifetimes appropriate to your application. The library does
not provide per-token revocation, replay protection or authorisation.

