# Tessera plugin index

The index of downloadable [Tessera](https://github.com/AnatolyUA/tessera) plugins.
Tessera reads `index.json` from this repository's `main` branch; the plugin
files are assets of this repository's GitHub Releases, one release per plugin
version, tagged `<plugin id>-v<version>`.

| File | What |
|---|---|
| `index.json` | Publishers with their pinned ed25519 keys, and plugins with versions, per-target artifacts, SHA-256 and signatures. Format: `docs/plugin-distribution.md` in the Tessera repo. |
| `keys/<key id>.pub` | Each publisher public key (base64), for reference. The index is authoritative. |

Do not edit `index.json` by hand except to add a publisher or rotate a key.
Plugins are added with the `tessera-plugin` CLI from the Tessera repo:

```sh
cargo build -p tessera-fake-grid-wasm --release --target wasm32-wasip3
tessera-plugin pack target/wasm32-wasip3/release/tessera_fake_grid_wasm.wasm \
    --runtime wasm --publisher anatolyua --out dist
tessera-plugin sign dist/*.json --key-id anatolyua-2026-12
tessera-plugin publish dist/*.json --repo AnatolyUA/tessera-plugins   # or --pr
tessera-plugin verify https://raw.githubusercontent.com/AnatolyUA/tessera-plugins/main/index.json --download
```

The signing key never enters this repository. It lives in the publisher's
macOS keychain (service `tessera.signing`) and, for CI, in this repository's
Actions secret `TESSERA_SIGNING_KEY`. Key rotation is described in the Tessera
repo's `docs/plugin-distribution.md`.

This repository is private for now: Tessera reads it with a GitHub token
(keychain service `tessera`, account `github-token`, or `GH_TOKEN`). Once it
is public, no token is needed and the same URLs work as they are.
