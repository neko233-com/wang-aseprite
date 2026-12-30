# wang-aseprite

English | [简体中文](README-CN.md)

ASEprite `.ase` / `.aseprite` binary sprite loader in pure Wang:

- `Parse(data: bytes) -> Document`: 128-byte header, frames, layers (`0x2004`), cels (`0x2005`: raw, zlib-compressed, linked and tilemap), tags (`0x2018`), indexed palette (`0x2019`) and slices (`0x2022`).
- Tilemap cels (type 3): width/height in tiles, bitsPerTile, tile ID mask and X/Y/diagonal flip masks; compressed tile words decoded into `Cel.Tiles` (`Tile{ID,XFlip,YFlip,DiagonalFlip}`), `TilesOk`.
- `CompositeFrame(doc, frameIndex) -> Composite`: RGBA8 compositing in layer order with layer blend modes (separable set below), visibility/opacity, 8/16/32-bit pixels, linked-cel resolution and canvas clipping (tilemap layers are skipped until host tileset lookup).
- `TagByName(doc, name) -> Tag`.

`CompositeFrame` supports Aseprite separable blend modes: normal, multiply, screen, overlay, darken, lighten, color dodge, color burn, hard light, soft light, difference, exclusion, addition, subtract and divide; HSL modes (12-15) return `unsupported_blend_mode` instead of silently falling back. `BlendChannel` / `BlendModeSupported` are exported for host-side compositors. Tilemap cels expose tile IDs/flip flags but tileset image lookup stays host-side. No file I/O, no grayscale color profile handling.

Current canonical source strict stock0 19f2689062bb ownership0, VM/native8/8 and smoke. Read actual RGBA byte order R,G,B,A ([official format](https://github.com/aseprite/aseprite/blob/main/docs/ase-file-specs.md)); linked cels keep current placement/opacity while borrowing source pixel coordinates by exact frame/cel index, no full pixel clone. Complete file/frame/chunk counts and string cursor checked; malformed rejects. No full tileset/HSL/z-index/palette or all metadata feature claim.

Slice metadata follows the [official file format](https://github.com/aseprite/aseprite/blob/main/docs/ase-file-specs.md#slice-chunk-0x2022): one name per chunk, flattened per-key `Frame`, signed X/Y/center/pivot positions, unsigned dimensions (zero-width hidden key allowed), optional `HasNinePatch`/`HasPivot`, checked complete ordered keys. Multiple slice chunks per frame append; malformed flags/count/frame/string refuse. Current palette support accepts only complete 0..size-1 new-palette chunks, explicitly `unsupported_partial_palette` for valid partial ranges; no full palette history/tileset claim. Exact tiny two-key fixture, malformed huge key count and partial palette tests VM/native9/9 on stock0 19f26890.
