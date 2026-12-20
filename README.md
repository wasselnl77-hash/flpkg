# flpkg

A package manager in C: builds packages from recipes in a sandbox, signs repositories, solves dependencies, and installs in transactions that can be rolled back.

Part of [FreeLFS](https://github.com/wasselnl77-hash/freelfs), an independent Linux distribution that ended in December 2026. This repository holds the code on its own,
with its history, for anyone who wants to use it or carry it on. The copy in the FreeLFS repository stays as it was in the last release.

## Build

Needs:

- zlib, zstd, OpenSSL (libcrypto), SQLite

```sh
make
make check
```

Builds in a clean Fedora 45 container. (Tested 2026-12-20.)

## State

Nobody maintains this full time. Issues and pull requests are welcome; if you want to take it over, open an issue.

## License

Apache License 2.0. Keep the [NOTICE](NOTICE) file if you redistribute it.
