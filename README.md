# pyjwt-kms

Sign JSON Web Tokens (JWTs) with PyJWT using asymmetric keys held in cloud key
management services, without exposing private key material to your application.

**[Documentation](https://docs.bitdull.org/pyjwt-kms/)** ·
[PyPI](https://pypi.org/project/pyjwt-kms/)

pyjwt-kms requires Python 3.12 or later. It integrates with ordinary PyJWT
signing and verification operations.

## Choose your provider

| Provider | Installation | Status |
| --- | --- | --- |
| AWS KMS | `pip install 'pyjwt-kms[aws]'` | Stable |
| Google Cloud KMS | `pip install 'pyjwt-kms[gcp]'` | Beta |
| Azure Key Vault and Managed HSM | `pip install 'pyjwt-kms[azure]'` | Beta |

Add the `verify` extra for local verification, for example
`pip install 'pyjwt-kms[aws,verify]'`. The `all` extra installs all providers
and verification support.

The [documentation](https://docs.bitdull.org/pyjwt-kms/) covers the
[quickstart](https://docs.bitdull.org/pyjwt-kms/quickstart.html), supported
algorithms, provider configuration, permissions, key management and public API.

## Design

- **Private keys stay in the cloud.** Register the KMS algorithms once, then
  pass a provider key to PyJWT instead of a local private key.
- **Provider-independent interface.** The provider adapters handle native key
  identifiers, cloud SDK operations and conversion to standard JWT signatures.
- **Lightweight signing.** The core signing implementation uses Python's
  standard library and pyasn1, without cryptography. Individual provider SDKs
  may introduce their own native dependencies.
- **Local verification.** Public key material and supported algorithm metadata
  are retrieved on first use and cached for the lifetime of the key object.
  Verification uses PyJWT's original algorithms, not a remote verification API.
- **Explicit trust.** Applications choose their algorithms and trusted keys,
  validate claims and control rotation and revocation. Ordinary PyJWT keys
  remain supported when cryptography is installed.

## Development

The project uses [uv](https://docs.astral.sh/uv/) and hatchling.

```shell
uv sync --all-extras
uv run pytest
uv run ruff check .
uv run mypy src
```

The test suite includes signing-only tests, local cryptographic verification,
mocked provider clients and AWS functional tests against Local KMS.
See the [AWS guide](docs/aws.md) for local emulator configuration.

## Documentation development

Documentation is maintained in Markdown in `docs/`. Sphinx, MyST and Furo
generate the website; the API reference comes directly from public Python
objects and docstrings.

Build the HTML:

```shell
uv run --no-dev --group docs --all-extras sphinx-build -a -W -b html docs docs/_build/html
```

Open `docs/_build/html/index.html`. For a live-reloading development server:

```shell
uv run --no-dev --group docs --all-extras --with sphinx-autobuild \
  sphinx-autobuild -a docs docs/_build/html
```

Test the executable examples (no cloud credentials required):

```shell
uv run --no-dev --group docs --all-extras sphinx-build -W -b doctest docs docs/_build/doctest
```

After renaming or removing pages, clean the generated output:

```shell
uv run --no-dev --group docs --all-extras sphinx-build -M clean docs docs/_build
```

The Documentation workflow builds and tests the site on the docs and main
branches and on pull requests to main, and publishes it to GitHub Pages on
main. Configure the repository's Pages source as GitHub Actions. The
Bitdull organisation site provides the custom domain, so no project-specific
custom domain is needed.

No generated HTML should be committed. Update the documentation when changing
the public API, behaviour or supported functionality.

## Licence

[MIT](LICENSE)

