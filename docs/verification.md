# Verifying JWTs

Verification is performed locally using PyJWT's original asymmetric
algorithms. pyjwt-kms never calls the cloud provider's remote verification API.

Your verifier must have cryptography installed (the `verify` extra provides
it). It must independently establish which issuers, algorithms, keys and
claims it trusts.

## Verify with a provider key

If you have a trusted configured `ProviderKey` (such as `AwsKmsKey`), register
the KMS algorithms on start-up and pass the key to `jwt.decode()`:

```python
import jwt
from pyjwt_kms import register_kms_algorithms

register_kms_algorithms()

claims = jwt.decode(
    token,
    key,
    algorithms=["ES384"],
    issuer="https://issuer.example.com",
    audience="my-api",
    options={"require": ["sub", "iss", "aud", "exp"]},
)
```

The first verification fetches the provider's public key and its supported
algorithm identifiers, unless this information was fetched previously. The
library caches both the metadata and the loaded public key for later calls.

Verify using the algorithm you expect for that key. A successful signature
check is not, by itself, authorisation to access a resource. Use the returned
claims only after validation, then apply application authorisation.

## Verify without cloud access

You can export a public key from a trusted provider key and distribute it to
verifiers. They do not need pyjwt-kms installed or credentials for the cloud
provider.

Fetch the public key in the issuer or a trusted provisioning process:

```python
public_key_der = key.public_key().der
```

The result is DER-encoded SubjectPublicKeyInfo. Distribute it through a
trusted configuration or key distribution mechanism.

In the verifying service, using only PyJWT and cryptography:

```python
import jwt
from cryptography.hazmat.primitives.serialization import load_der_public_key

# public_key_der is the trusted public key supplied by your configuration.
public_key = load_der_public_key(public_key_der)

claims = jwt.decode(
    token,
    public_key,
    algorithms=["ES384"],
    issuer="https://issuer.example.com",
    audience="my-api",
    options={"require": ["sub", "iss", "aud", "exp"]},
)
```

## Select a trusted verification key

If you use multiple signing keys, the JWT header may contain a `kid`.
Read it using standard PyJWT:

```python
kid = jwt.get_unverified_header(token).get("kid")
```

This value is **unverified input**. It is up to your application to resolve
it to a known, trusted verification key and corresponding algorithm for the
expected issuer. Reject unknown or absent identifiers if your application
requires a `kid`. Do not pass an untrusted identifier directly into a cloud
SDK or treat an incoming `alg` header as your allowlist.

See [Key management](key-management.md) for rotation and
[Error handling](errors.md) for handling invalid tokens separately from
configuration or service failures.

For the full JWT claim-validation API, see the
[PyJWT documentation](https://pyjwt.readthedocs.io/).

