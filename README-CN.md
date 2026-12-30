# wang-aseprite

[English](README.md) | 简体中文

纯 Wang 实现的 ASEprite `.ase` / `.aseprite` 二进制精灵加载器：

- `Parse(data: bytes) -> Document`：128 字节文件头、帧、图层（`0x2004`）、cel（`0x2005`：原始、zlib 压缩、链接和 tilemap）、标签（`0x2018`）、索引调色板（`0x2019`）及切片（`0x2022`）。
- Tilemap cel（类型 3）：tile 宽高、bitsPerTile、tile ID mask 及 X/Y/对角翻转 mask；压缩 tile word 解码到 `Cel.Tiles`（`Tile{ID,XFlip,YFlip,DiagonalFlip}`）与 `TilesOk`。
- `CompositeFrame(doc, frameIndex) -> Composite`：按图层顺序进行 RGBA8 合成，支持图层混合模式（见下方可分离混合模式集合）、可见性/不透明度、8/16/32 位像素、链接 cel 解析与画布裁剪（tilemap 图层在宿主 tileset 查找前跳过）。
- `TagByName(doc, name) -> Tag`。

`CompositeFrame` 支持 Aseprite 可分离混合模式：normal、multiply、screen、overlay、darken、lighten、color dodge、color burn、hard light、soft light、difference、exclusion、addition、subtract、divide；HSL 模式（12-15）返回 `unsupported_blend_mode`，不会静默回退。`BlendChannel` / `BlendModeSupported` 导出给宿主侧合成器使用。Tilemap cel 只暴露 tile ID 与翻转标志，tileset 图片查找由宿主负责。不做文件 I/O，也不处理灰度色彩配置。

Current canonical source strict stock0 19f2689062bb ownership0, VM/native8/8 and smoke. Read actual RGBA byte order R,G,B,A ([official format](https://github.com/aseprite/aseprite/blob/main/docs/ase-file-specs.md)); linked cels keep current placement/opacity while borrowing source pixel coordinates by exact frame/cel index, no full pixel clone. Complete file/frame/chunk counts and string cursor checked; malformed rejects. No full tileset/HSL/z-index/palette or all metadata feature claim.
