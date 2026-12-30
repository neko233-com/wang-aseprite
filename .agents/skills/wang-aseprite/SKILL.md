---
name: wang-aseprite
description: "Load ASEprite sprite metadata and supported RGBA8 layer/cel composites."
---

<!-- wang-library-agent-skill:v1 -->
# wang-aseprite

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-aseprite`, manifest version `0.1.0`, entry `src/Aseprite.wang`.
- Source revision: `a17dc9f0f94e2c4261c16cf6dbbadc329811c24a` (reviewed source, not a release tag).
- Catalog source evidence: `v0.3.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Aseprite.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `aseprite = { git = "https://github.com/neko233-com/wang-aseprite", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import aseprite;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `CompositeFrame`, `TagByName`, `BlendModeSupported`

- Check parsed document/cel validity and blend mode support, select frame/tag explicitly and clip according to document dimensions.

## Boundaries

- No complete tilemap host tileset lookup or every blend mode; supported compositing only, not full editor/import parity.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Aseprite.test.wang`.
- Example from repo root: `wang test tests/Aseprite.test.wang --strict -j 1` and `wang test tests/Aseprite.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Current canonical source strict stock0 19f2689062bb ownership0, VM/native8/8 and smoke. Read actual RGBA byte order R,G,B,A ([official format](https://github.com/aseprite/aseprite/blob/main/docs/ase-file-specs.md)); linked cels keep current placement/opacity while borrowing source pixel coordinates by exact frame/cel index, no full pixel clone. Complete file/frame/chunk counts and string cursor checked; malformed rejects. No full tileset/HSL/z-index/palette or all metadata feature claim.

Slices use actual per-key Frame and signed positions, one shared name and optional nine/pivot; hidden zero dimensions valid. Partial new-palette ranges explicitly unsupported, malformed metadata rejects. Current focused VM/native9/9, no full Aseprite spec claim.
