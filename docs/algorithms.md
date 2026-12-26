# Supported algorithms

The JWT `alg` must match the key type and signing algorithm configured
in the chosen service. The table describes algorithms implemented by
pyjwt-kms, not every algorithm available from the cloud providers.

| JWT algorithm | AWS KMS | Google Cloud KMS | Azure |
| --- | :---: | :---: | :---: |
| `RS256` | ✅ | ✅ | ✅ |
| `RS384` | ✅ | ❌ | ✅ |
| `RS512` | ✅ | ✅ | ✅ |
| `PS256` | ✅ | ✅ | ✅ |
| `PS384` | ✅ | ❌ | ✅ |
| `PS512` | ✅ | ✅ | ✅ |
| `ES256` | ✅ | ✅ | ✅ |
| `ES256K` | ✅ | ✅ | ✅ |
| `ES384` | ✅ | ✅ | ✅ |
| `ES512` | ✅ | ❌ | ✅ |
| `EdDSA` | ✅ | ❌ | ❌ |

✅ Supported by this library. ❌ Not currently supported by this library.

See [AWS](aws.md), [Google Cloud](gcp.md) and [Azure](azure.md) for
mappings to native key types, algorithms and service-specific restrictions.

## Algorithm families

- `RS*` uses RSA PKCS#1 v1.5 signatures.
- `PS*` uses RSA-PSS signatures.
- `ES*` uses ECDSA over a specified curve. `ES256` uses P-256 and
  `ES256K` uses secp256k1; they are distinct algorithms.
- `EdDSA` uses Ed25519 with the AWS provider, which requires raw
  signing input of at most 4,096 bytes.

The number at the end of the RSA and ECDSA algorithm names identifies
the hash family, not the RSA key size or exact curve size. For instance,
`ES512` uses P-521 with SHA-512.

ECDSA signatures in JWS are fixed-width concatenations of `r` and `s`.
AWS and Google return DER signatures, which the library converts to that
format; Azure already returns the JWS representation.

For new applications, consider `ES384` where your ecosystem supports it.
It offers a larger classical security margin than `ES256`. None of
the implemented algorithms is post-quantum secure.

Do not accept an algorithm solely because it appears in this table.
The verifier should allow only the specific algorithm or algorithms
trusted for the particular issuer and key.

