## 3.1.1 (2026-12-04)


### fix

* **packaging:** point Cloudflare package metadata to their source directories ([492f4d2](https://github.com/mathrunet/node_masamune/commit/492f4d2881bf85df69d87b193279ca10da13116b))

## 3.1.0 (2026-11-04)

- Add initial Firebase Storage support for Cloudflare Workers: `FirebaseStorageClient` (head, get, put with `ifGenerationMatch`, delete, list, deletePrefix, downloadUrl), `createFirebaseStorageClient`, the `R2Bucket` compatible `createR2CompatibleBucket` and `Functions.storageFirebase`.
