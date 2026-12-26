# Signing JWTs

Register the KMS algorithms once, before signing or verifying with provider
keys:

```python
from pyjwt_kms import register_kms_algorithms

register_kms_algorithms()
```

Registration allows PyJWT to accept a `ProviderKey` instead of a local private
key. Select a provider, configure its key and use standard PyJWT operations.

## Choose a signing key

Use the class for your provider. Each example is an alternative; import only
what you need and replace the example identifiers with your own.

**AWS KMS**

```python
from pyjwt_kms.providers.aws import AwsKmsKey

key = AwsKmsKey(
    "arn:aws:kms:eu-west-2:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
)
```

**Google Cloud KMS**

```python
from pyjwt_kms.providers.gcp import GcpKmsKey

key = GcpKmsKey(
    "projects/my-project/locations/europe-west2/keyRings/application-keys/"
    "cryptoKeys/jwt-signing/cryptoKeyVersions/1"
)
```

**Azure Key Vault or Managed HSM**

```python
from pyjwt_kms.providers.azure import AzureKmsKey

key = AzureKmsKey(
    "https://my-vault.vault.azure.net/keys/jwt-signing/"
    "0123456789abcdef0123456789abcdef"
)
```

Construct the key with trusted application configuration. Reuse it across
requests, rather than constructing it for every operation. Each provider
supports its own way of supplying credentials and a configured SDK client.

## Issue a token

With a P-384 signing key, use `ES384`:

```python
from datetime import UTC, datetime, timedelta

import jwt

token = jwt.encode(
    {
        "sub": "user-123",
        "iss": "https://issuer.example.com",
        "aud": "my-api",
        "exp": datetime.now(UTC) + timedelta(minutes=5),
    },
    key,
    algorithm="ES384",
    headers={"kid": "signing-key-1"},
)
```

The library does not choose the signing algorithm, create claims, manage
expiry or assign a key identifier. These are standard PyJWT parameters.

Choose the algorithm that matches your configured cloud key. See
[Supported algorithms](algorithms.md) and the relevant provider guide.

## What happens when signing

1. PyJWT serialises the protected header and claims into the JWS signing input.
2. The registered algorithm passes that input to the provider key.
3. For RSA and ECDSA, the provider hashes the signing input locally and sends
   the digest for signing. AWS EdDSA sends the raw JWS signing input instead.
4. The provider adapter returns a signature formatted for JWS. PyJWT assembles
   the JWT.

The application never receives the private key. Signing remains a remote
operation on every call and is subject to service availability, latency,
permissions, quotas and costs. A JWT is signed, not encrypted: anyone holding
it can read its claims.

For AWS, signing normally requires only `kms:Sign`; some algorithms also
need public key metadata. Google and Azure have their own rules. See
the provider guides for ways to restrict the issuer to signing permissions.

