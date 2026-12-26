# Quickstart

Suppose your application issues a JWT and another service verifies it.
The issuer uses an AWS KMS key to sign, and the verifier needs only its public
key. You do not have to change the way you use PyJWT.

The same approach works with [Google Cloud KMS](gcp.md) and
[Azure](azure.md); only the provider key and its configuration change.

## Install pyjwt-kms

```shell
pip install 'pyjwt-kms[aws,verify]'
```

For this example, have an enabled AWS KMS `ECC_NIST_P384` asymmetric key
with `SIGN_VERIFY` usage. Configure AWS credentials and the appropriate
region using boto3's usual configuration. The example needs `kms:Sign`
and `kms:GetPublicKey` on the key.

## Sign and verify a JWT

Replace the example key ARN with your actual key ARN. The script registers
the KMS algorithms, configures the signing key, issues a token and verifies it.
The same key object is used here to make the complete flow easy to follow.

```{testsetup} quickstart
from unittest.mock import Mock, patch

from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ec, utils

# Simulate the two AWS KMS operations using an ephemeral local signing key.
# This is only a fixture for the documentation test, not part of application code.
private_key = ec.generate_private_key(ec.SECP384R1())
client = Mock()
client.get_public_key.return_value = {
    "KeyId": "arn:aws:kms:eu-west-2:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab",
    "KeyUsage": "SIGN_VERIFY",
    "KeySpec": "ECC_NIST_P384",
    "SigningAlgorithms": ["ECDSA_SHA_384"],
    "PublicKey": private_key.public_key().public_bytes(
        serialization.Encoding.DER, serialization.PublicFormat.SubjectPublicKeyInfo
    ),
}

def sign_digest(**request):
    assert request["MessageType"] == "DIGEST"
    assert request["SigningAlgorithm"] == "ECDSA_SHA_384"
    assert request["KeyId"] == client.get_public_key.return_value["KeyId"]
    return {
        "Signature": private_key.sign(
            request["Message"], ec.ECDSA(utils.Prehashed(hashes.SHA384()))
        ),
    }

client.sign.side_effect = sign_digest
mock_client = patch("boto3.client", return_value=client)
mock_client.start()
```

```{testcode} quickstart
from datetime import UTC, datetime, timedelta

import jwt
from pyjwt_kms import register_kms_algorithms
from pyjwt_kms.providers.aws import AwsKmsKey

# 1. Register the KMS algorithms at application start-up.
register_kms_algorithms()

# 2. Configure an existing asymmetric signing key in AWS KMS.
key = AwsKmsKey(
    "arn:aws:kms:eu-west-2:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
)

# 3. Issue a JWT. PyJWT delegates the signing operation to KMS.
now = datetime.now(UTC)
token = jwt.encode(
    {
        "sub": "user-123",
        "iss": "https://issuer.example.com",
        "aud": "my-api",
        "iat": now,
        "exp": now + timedelta(minutes=5),
    },
    key,
    algorithm="ES384",
    headers={"kid": "signing-key-1"},
)

# 4. Verify the signature and validate the required claims.
# The public key is fetched from KMS, cached and used locally.
claims = jwt.decode(
    token,
    key,
    algorithms=["ES384"],
    issuer="https://issuer.example.com",
    audience="my-api",
    options={"require": ["sub", "iss", "aud", "iat", "exp"]},
)
print(claims["sub"])
```

```{testoutput} quickstart
user-123
```

```{testcode} quickstart
:hide:

from cryptography.hazmat.primitives.serialization import load_der_public_key

assert client.sign.call_count == 1
assert client.get_public_key.call_count == 1
assert client.verify.call_count == 0
assert jwt.decode(
    token,
    load_der_public_key(key.public_key().der),
    algorithms=["ES384"],
    issuer="https://issuer.example.com",
    audience="my-api",
)["sub"] == "user-123"
assert client.get_public_key.call_count == 1
assert jwt.get_unverified_header(token)["kid"] == "signing-key-1"
```

```{testcleanup} quickstart
mock_client.stop()
```

In a real application, the issuer and verifier are often separate services.
The verifier independently configures trusted verification keys, allowed
algorithms and expected claims. It never needs the private key or permission
to sign.

The `kid` is an application-defined identifier, not necessarily a cloud key
identifier. pyjwt-kms does not generate it or select keys automatically.

## Next steps

- [Signing](signing.md) explains the provider-neutral API.
- [Verification](verification.md) shows how to verify with a trusted public
  key without any cloud access.
- [Key management](key-management.md) explains caching, rotation and revocation.
- The [AWS](aws.md), [Google Cloud](gcp.md) and [Azure](azure.md) guides cover
  provider-specific configurations.
