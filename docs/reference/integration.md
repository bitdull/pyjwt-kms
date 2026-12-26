# PyJWT integration

Most applications only need to call `register_kms_algorithms()` at
start-up, then use PyJWT normally with a provider key.

```{eval-rst}
.. autofunction:: pyjwt_kms.register_kms_algorithms
```

## Algorithm wrapper

The registered algorithms are instances of `KmsAlgorithm`. Applications
do not normally instantiate them directly.

```{eval-rst}
.. autoclass:: pyjwt_kms.KmsAlgorithm
   :members:
   :undoc-members:
```
