# Installation

pyjwt-kms requires Python 3.12 or later and PyJWT 2.15.1 or later (below
version 3). Select the extra for the cloud provider that holds your signing key.

| Provider | pip | uv |
| --- | --- | --- |
| AWS KMS | `pip install 'pyjwt-kms[aws]'` | `uv add 'pyjwt-kms[aws]'` |
| Google Cloud KMS | `pip install 'pyjwt-kms[gcp]'` | `uv add 'pyjwt-kms[gcp]'` |
| Azure Key Vault / Managed HSM | `pip install 'pyjwt-kms[azure]'` | `uv add 'pyjwt-kms[azure]'` |
| All providers with verification | `pip install 'pyjwt-kms[all]'` | `uv add 'pyjwt-kms[all]'` |

## Signing and verification

The provider extras are sufficient for signing. Local verification requires
PyJWT's original asymmetric algorithms, which depend on `cryptography`.
Add the `verify` extra if you need to verify tokens:

```shell
pip install 'pyjwt-kms[aws,verify]'
```

The same extra works with `gcp` and `azure`. If cryptography is already
installed, you do not need to install it again.

The core signing code is pure Python. The AWS signing-only installation
does not require cryptography or native Python extensions. The Google and
Azure SDKs may introduce native dependencies independently of pyjwt-kms.

You can install multiple provider extras together. The core package
(`pip install pyjwt-kms`) installs PyJWT and pyasn1 but no cloud SDK;
it is suitable if you supply your own compatible client or provider adapter.

## Configure the cloud key

You need an existing, enabled asymmetric signing key and cloud credentials
with permission to use it. The provider guides describe key types, credential
configuration and the minimum permissions for each operation.

A verifier that receives the public key through a trusted channel does not
need pyjwt-kms or a cloud SDK at all. It can use ordinary
`pip install 'pyjwt[crypto]'`.

See [Quickstart](quickstart.md) for a complete signing and verification
example.
