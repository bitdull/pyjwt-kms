# pyjwt-kms

**Sign JSON Web Tokens with PyJWT using asymmetric keys held in cloud key management services.**

Use the same `jwt.encode()` and `jwt.decode()` API you already know.
Signing takes place in your cloud key management service, without exporting the
private key. Verification takes place locally using the corresponding public key.

Start with [Installation](installation.md) and the [Quickstart](quickstart.md).
Then choose the guide for your provider.

| Provider | Status |
| --- | --- |
| [AWS KMS](aws.md) | Stable |
| [Google Cloud KMS](gcp.md) | Beta |
| [Azure Key Vault and Managed HSM](azure.md) | Beta |

```{toctree}
:maxdepth: 2
:caption: Getting started

installation
quickstart
limitations
```

```{toctree}
:maxdepth: 2
:caption: Using pyjwt-kms

signing
verification
algorithms
registration
```

```{toctree}
:maxdepth: 2
:caption: Cloud providers

aws
gcp
azure
```

```{toctree}
:maxdepth: 2
:caption: Security

key-management
errors
```

```{toctree}
:maxdepth: 2
:caption: API reference

reference/index
```

```{toctree}
:maxdepth: 1
:caption: About the project

GitHub README <https://github.com/bitdull/pyjwt-kms#readme>
PyJWT documentation <https://pyjwt.readthedocs.io/>
```
