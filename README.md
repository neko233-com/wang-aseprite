# wang-aseprite

ASEprite `.ase` / `.aseprite` binary sprite loader in pure Wang:

- `Parse(data: bytes) -> Document`: 128-byte header, frames, layers (`0x2004`), cels (`0x2005`: raw, zlib-compressed and linked; tilemap reported as unsupported), tags (`0x2018`), indexed palette (`0x2019`) and slices (`0x2022`).
- `CompositeFrame(doc, frameIndex) -> Composite`: RGBA8 source-over compositing in layer order, visibility/opacity, 8/16/32-bit pixels, linked-cel resolution and canvas clipping.
- `TagByName(doc, name) -> Tag`.

No file I/O, no tilemap decoding, no custom blend modes beyond normal source-over, no grayscale color profile handling.
