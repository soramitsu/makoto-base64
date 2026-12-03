# Standard and URL-safe Base64 codecs

Standard padded and URL-safe unpadded Base64, canonical decoding and caller-provided buffers.

## Modules

- [base64](src/base64.spec.mkt) · [implementation](src/base64.mkt)

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `base64`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-base64.git base64
kamotsu --package base64 check
kamotsu --package base64 test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
base64 = { path = "../base64" }
```

## License

[Apache License 2.0](LICENSE).
