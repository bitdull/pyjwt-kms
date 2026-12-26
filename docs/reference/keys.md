# Provider keys

The shared base class defines the interface used by PyJWT's algorithm
wrapper. Provider implementations are responsible for signing with the
configured service and fetching the matching public key.

```{eval-rst}
.. autoclass:: pyjwt_kms.ProviderKey
   :members:
   :undoc-members:
```

## Public key data

The frozen result of public key retrieval contains DER-encoded
SubjectPublicKeyInfo and the JWT algorithm identifiers supported by
that key.

```{eval-rst}
.. autoclass:: pyjwt_kms.ProviderPublicKey
   :members:
   :undoc-members:
```

## Custom provider implementations

Subclass `ProviderKey` and implement `sign(message, algorithm)` and
`_fetch_public_key()`. The former receives the complete JWS signing input
and a JWT algorithm identifier; return the JWS-format signature (not an
encoded JWT). The latter returns a `ProviderPublicKey` with trusted DER
public key material and the algorithms that key can verify. Call
`super().__init__()` to initialise the shared cache. Your implementation
must enforce key/algorithm compatibility and handle the provider's signing
input and signature formats correctly.

The base class handles public key caching and loading the public key for
local verification. Configure any SDK client or credentials yourself.
