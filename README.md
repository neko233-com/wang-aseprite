# wang-aseprite

ASEprite `.ase` / `.aseprite` binary sprite loader in pure Wang:

- `Parse(data: bytes) -> Document`: 128-byte header, frames, layers (`0x2004`), cels (`0x2005`: raw, zlib-compressed, linked and tilemap), tags (`0x2018`), indexed palette (`0x2019`) and slices (`0x2022`).
- Tilemap cels (type 3): width/height in tiles, bitsPerTile, tile ID mask and X/Y/diagonal flip masks; compressed tile words decoded into `Cel.Tiles` (`Tile{ID,XFlip,YFlip,DiagonalFlip}`), `TilesOk`.
- `CompositeFrame(doc, frameIndex) -> Composite`: RGBA8 source-over compositing in layer order, visibility/opacity, 8/16/32-bit pixels, linked-cel resolution and canvas clipping (tilemap layers are skipped until host tileset lookup).
- `TagByName(doc, name) -> Tag`.

No file I/O, no tileset image lookup/compositing for tilemap cels, no custom blend modes beyond normal source-over, no grayscale color profile handling.
