# Shūkan Extensions

The extension repository that ships with [Shūkan](https://github.com/alliebyte/Shukan). It distributes
exactly one extension, **Komga**, so Shūkan can connect to [Komga](https://komga.org) media servers.

Repository address (paste into Shūkan › Browse › Extensions › Repositories › Add Repository):

```
https://raw.githubusercontent.com/alliebyte/shukan-extensions/main/index.json
```

`repo.json` points to the same index, so the folder address works too.

## Contents

| File | Purpose |
|---|---|
| `index.json` | Extension index (Mihon v2 JSON layout) that Shūkan reads to install and update Komga |
| `repo.json` | Repository metadata pointing to `index.json`, with the signing-key fingerprint |
| `komga/tachiyomi-all.komga-v1.6.76.jar` | The pinned extension, byte-for-byte the upstream release |
| `komga/icon.png` | The extension icon |
| `SHA256SUMS` | Checksums of the files above |
| `LICENSE`, `NOTICE` | Licence of the extension and the notices of what it contains |

## Pinned version

| | |
|---|---|
| Extension | Komga 1.6.76 (versionCode 106076), package `eu.kanade.tachiyomi.extension.all.komga` |
| Upstream source | [`keiyoushi/extensions-source` @ `402e7d9`](https://github.com/keiyoushi/extensions-source/tree/402e7d930f1cbc30c883ed23f151fe7af2ed906a/src/all/komga) |
| Upstream build | [`keiyoushi/extensions` release `402e7d9-0`](https://github.com/keiyoushi/extensions/releases/tag/402e7d9-0) |
| Jar SHA-256 | `3fbd389f68fbf2fa5601b5e5ff06b3a9edc20ebe01583b2c9de4b72a667923dc` |
| Signing certificate SHA-256 | `9add655a78e96c4ec7a53ef89dccb557cb5d767489fac5e785d671a5a75d4da2` |
| Licence | Apache License 2.0 |

The jar is not modified or re-signed, so its upstream signature still verifies and Shūkan checks it against
the signing key in `index.json` before installing.

Verify a download:

```bash
shasum -a 256 -c SHA256SUMS
jarsigner -verify komga/tachiyomi-all.komga-v1.6.76.jar
```

## Updating

1. Take the new jar from the upstream release that lists it, unchanged.
2. Check it is signed by the same certificate, then update `index.json` (version, jar path), `NOTICE`,
   this README and `SHA256SUMS`.
3. Keep one Komga jar in the repository; nothing else is distributed here.

## Licence

The extension is licensed under the Apache License 2.0 ([LICENSE](LICENSE)); see [NOTICE](NOTICE) for
attribution, the bundled Apache Commons notices and the MIT licence of the Komga logo. This repository is
not affiliated with Komga, Mihon or the upstream extension maintainers.
