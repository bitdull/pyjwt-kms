# PyJWT integration

## Global registration

```python
from pyjwt_kms import register_kms_algorithms

register_kms_algorithms()
```

Call this function once at application start-up, before using `jwt.encode`
or `jwt.decode` with provider keys. It returns `None` and is idempotent.

Registration wraps PyJWT's enabled asymmetric algorithms with
`KmsAlgorithm`. If an ordinary key is passed (such as a PEM string, a
cryptography key or a PyJWK), the wrapper delegates to the original PyJWT
algorithm. If a `ProviderKey` is passed, signing uses the provider and
verification uses the original algorithm with the fetched public key.

Without cryptography, registration supplies the asymmetric algorithms
needed for KMS signing. Local asymmetric operations then raise `ImportError`
until cryptography is installed. HMAC algorithms and `none` are not modified.

## Use a dedicated PyJWS instance

To limit registration to a specific JWS registry rather than modifying
PyJWT's global registry:

```python
import jwt
from pyjwt_kms import register_kms_algorithms

jws = jwt.PyJWS(algorithms=["ES384"])
register_kms_algorithms(jws)

signed = jws.encode(b'{"sub":"user-123"}', key, algorithm="ES384")
```

A dedicated `PyJWS` works with bytes and handles JWS rather than PyJWT's
higher-level JWT claims API. In a signing-only installation, explicitly
enable the asymmetric names you need when constructing the instance.
Registration respects that instance's enabled algorithms.

## Compatibility

Registration uses PyJWT's private algorithm registry to replace existing
algorithms without temporarily unregistering them. pyjwt-kms constrains
PyJWT to supported versions below 3. Ordinary local keys continue to work
through the original algorithms when cryptography is installed.

See the [API reference](reference/index.md) for the integration and provider
classes.
