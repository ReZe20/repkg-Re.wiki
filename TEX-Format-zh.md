# TEX 格式

[English](TEX-Format) | **简体中文**

`.tex` 容器：Wallpaper Engine 为每张纹理写出什么，以及本仓库能读出什么、能复刻什么。一个
`.tex` 要么是包里的一个散文件（[PKG 格式](PKG-Format-zh)），要么是解包之后落在磁盘上的一个文件；
字节布局是一样的。

下面每一条都是从本仓库的解析器与写出器上读出来的。哪个字段的含义没有确定，那里就会写明 —— 这份
清单在页尾，它很短，但不空。

## 顶层结构

```
"TEXV0005\0"        magic 1，NUL 终止，按定长字符串读取
"TEXI0001\0"        magic 2
<header>            7 个 int32 宽度的字段，见下文
<image container>   TEXB0001..0004 + 图像
<frame container>   TEXS0001..0003 — 仅当 IsGif 标志置位时存在
```

两个 magic 都会校验，而且这些值是硬性要求而不是提示：
`RePKG_Re.Application/Texture/TexReader.cs:42-50` 在任一处不匹配时抛 `UnknownMagicException`，
写出器也拒绝发出别的值（`RePKG_Re.Application/Texture/Writer/TexWriter.cs:42-46`）。这与 PKG
容器不同，后者的 magic 从不与任何东西比较。

帧容器只在 `IsGif` 时被读，不看别的条件（`TexReader.cs:55-56`），写出时也是同一个单一条件
（`Writer/TexWriter.cs:54-55`）。

## 头部

七个字段，按这个顺序（`RePKG_Re.Application/Texture/TexHeaderReader.cs:16-22`，写出侧在
`Writer/TexHeaderWriter.cs:14-20` 与之对称；模型在 `RePKG_Re.Core/Texture/TexHeader.cs:5-11`）：

| # | 字段 | 类型 | 说明 |
| --- | --- | --- | --- |
| 1 | `Format` | int32 → `TexFormat` | 唯一被校验的字段：`TexHeaderReader.cs:25-26` |
| 2 | `Flags` | int32 → `TexFlags` | 位域，见下文 |
| 3 | `TextureWidth` | int32 | |
| 4 | `TextureHeight` | int32 | |
| 5 | `ImageWidth` | int32 | |
| 6 | `ImageHeight` | int32 | |
| 7 | `UnkInt0` | uint32 | 含义未明，见[含义未明的字段](#含义未明的字段) |

有两对宽/高，而且两对都被用到。当某个 mipmap 大于 `ImageWidth`/`ImageHeight` 这个框时，转换器
会按头部尺寸裁剪 —— 正是这次裁剪让这两对值不算冗余（[纹理解码](Texture-Decoding-zh)）。

### `TexFlags`

`RePKG_Re.Core/Texture/Enums/TexFlags.cs:8-17`。八个位里有两个没有任何记录在册的含义，另有
两个连名字都没有：

| 位 | 名称 | 本工具是否使用 |
| --- | --- | --- |
| 1 | `NoInterpolation` | 否 |
| 2 | `ClampUVs` | 带进 `.tex-json` 伴生文件，直通构造器也会照抄；WE 用它采样，本工具不据此采取行动 |
| 4 | `IsGif` | **是** —— 决定走哪个帧容器以及 GIF 输出路径 |
| 8 | `Unk3` | 否 |
| 16 | `Unk4` | 否 |
| 32 | `IsVideoTexture` | **是** —— 决定走 MP4 直通输出路径 |
| 64 | `Unk6` | 否 |
| 128 | `Unk7` | 否 |

`Tex.IsGif` / `Tex.IsVideoTexture` 是这组标志位仅有的读取方（`RePKG_Re.Core/Texture/Tex.cs:13-14`，
经 `:17-20` 处的 `HasFlag`，头部为 null 时它返回 false）。

### `TexFormat`

`RePKG_Re.Core/Texture/Enums/TexFormat.cs:5-17`。稀疏编号 —— 这些值不成序列：

| 值 | 名称 | | 值 | 名称 |
| --- | --- | --- | --- | --- |
| 0 | `RGBA8888` | | 8 | `RG88` |
| 4 | `DXT5` | | 9 | `R8` |
| 5 | `ETC2_RGBA8` | | | |
| 6 | `DXT3` | | | |
| 7 | `DXT1` | | | |

合法性是一个手写的 switch，不是反射，因为反射数据会在原生构建里被裁掉
（`RePKG_Re.Core/Texture/Helpers/EnumExtensions.cs:5-21`）。`FreeImageFormat` 的取值范围是
`-1..35`，用同一种手写检查（`:23-28`）；这里要紧的两个值是 `FIF_UNKNOWN = -1` 与
`FIF_MP4 = 35`（`RePKG_Re.Core/Texture/Enums/FreeImageFormat.cs:8,193`）。

## 图像容器

```
"<TEXB000N>\0"   magic，NUL 终止的字符串（最多读 16 个）
int32            图像数
… 尾部字段，是否出现取决于 magic …
图像 × N
```

尾部字段是按 **magic 字符串分支的，不是按版本号**
（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:42-64`）：

| Magic | 额外字段 |
| --- | --- |
| `TEXB0001`、`TEXB0002` | 无 |
| `TEXB0003` | int32 `imageFormat` |
| `TEXB0004` | int32 `imageFormat`、int32 `isVideoMp4`（1/0） |

容器版本随后由 magic 里的那四位数字推出（`TexImageContainerReader.cs:66-67`，枚举在
`RePKG_Re.Core/Texture/Enums/TexImageContainerVersion.cs:3-9`），有一处调整：格式不是 `FIF_MP4`
的 `TEXB0004`，在读 mipmap 时会被降级为 `Version3`（`TexImageContainerReader.cs:69-73`）。

正是这次降级要求写出器也按 magic 分支：若它改为按版本字段分支，从真实包里读出的 `TEXB0004` 再
写出时就会是 `Version3` 并少掉一个 int32，其后每一级 mipmap 都会错位。
`Writer/TexImageContainerWriter.cs:25-27` 的注释记的就是这件事，`:38-41` 则由
`ImageFormat == FIF_MP4` 重建 `isVideoMp4`，因为那个 int32 并不存在模型里 —— 它从来只是作为一个
格式判别位存在。

### `imageFormat` 是整个格式的中枢

`FreeImageFormat FIF_UNKNOWN` 的意思是"载荷就是按头部的 `TexFormat` 存放的原始像素数据"。其余
任何值的意思是"载荷是一个编码好的图像文件 —— PNG、JPEG、MP4 —— 原样存着"，也就是一个**直通
blob**。这个判别只用在一处：

`RePKG_Re.Core/Texture/Helpers/TexMipmapFormatGetter.cs:12-36`：若 `imageFormat != FIF_UNKNOWN`，
mipmap 格式来自图像格式；否则来自头部的 `TexFormat`。

由此产生的、在代码库里到处都能碰到的后果：

- 移动端只读原始像素，所以直通 blob 在进入 `.mpkg` 之前必须先解码（[MPKG 往返](MPKG-Round-Trip-zh)）。
- 直通 blob 要再写出去不需要重新编码，这就是 `PassthroughTexBuilder` 存在的原因
  （[纹理编码](Texture-Encoding-zh)）。
- ETC2 纹理*不是*直通 blob（`FIF_UNKNOWN` + `TexFormat.ETC2_RGBA8`），尽管它的载荷是压缩过的。

## mipmap 记录

每一张图像都是一个 int32 的 mipmap 计数，后接那么多条记录
（`RePKG_Re.Application/Texture/TexImageReader.cs:30-49`）。记录布局取决于容器版本，由
`PickMipmapReader` 选定（`TexImageReader.cs:36`）：

| 版本 | 字段 |
| --- | --- |
| V1（`TEXB0001`） | int32 宽、int32 高、int32 字节数、载荷（`:60-68`） |
| V2/V3 | int32 宽、int32 高、int32 lz4 标志（`==1`）、int32 解压后字节数、int32 字节数、载荷（`:70-80`） |
| V4（`TEXB0004` + `FIF_MP4`） | int32 `param1`、int32 `param2`、NUL 终止的 `conditionJson`、int32 `param3`，然后是 V2/V3 那些字段（`:81-112`） |

V4 那三个神秘参数没有被理解，但它们是被约束着的：除非它们依次是 `1`、`2`、`1` 且 `conditionJson`
为空，读侧就抛异常（`TexImageReader.cs:87-103`），因为每一个官方样例装的都是这组值。写出器复刻了
同一批常量，并引用了一处交叉核对 —— 对照的是另一份实现对官方样例的字节级复刻
（`Writer/TexImageWriter.cs:56-66`）。

V1 没有 LZ4 字段，写出器也拒绝对它压缩（`Writer/TexImageWriter.cs:24-28`）。

载荷边界在分配之前检查：当前位置加上声明的数目必须还在流内，且数目要 ≤
`Constants.MaximumMipmapByteCount` = 250 MB（`TexImageReader.cs:113-122`,
`RePKG_Re.Application/Constants.cs:8`）。不需要像素时，读侧跳过载荷返回 null
（`TexImageReader.cs:124-128`）—— `mode: inspect` 跑的就是这次结构读。

### 上限

| 常量 | 值 | 强制位置 |
| --- | --- | --- |
| `MaximumFrameCount` | 100,000 | `TexFrameInfoContainerReader.cs:21-22` |
| `MaximumImageCount` | 100 | `TexImageContainerReader.cs:38-40` |
| `MaximumMipmapCount` | 32 | `TexImageReader.cs:32-34` |
| `MaximumMipmapByteCount` | 250 MB | `TexImageReader.cs:120-122` |

还剩一处无上限的读取：`conditionJson` 用 `ReadNString()` 取出，没有长度上限
（`TexImageReader.cs:97`，辅助方法在 `RePKG_Re.Application/Extensions.cs:10-24`）。它遇到 NUL
字节才停，所以一个不含 NUL 的文件会把缓冲一路涨到流末。本格式里其余每一处带长度前缀的读取都传了
上限。

## 帧容器

```
"<TEXS000N>\0"   magic
int32            帧数
int32 gif 宽，int32 gif 高     — 仅 TEXS0003（TexFrameInfoContainerReader.cs:30-33）
帧 × 数量
```

一帧是 `ImageId`、`Frametime`，然后是六个几何值。在**所有**变体里 `ImageId` 都是 int32、
`Frametime` 都是 float32；那六个几何字段在 `TEXS0001` 里是 int32
（`TexFrameInfoContainerReader.cs:41-56`），在 `TEXS0002`/`0003` 里是 float32（`:58-74`）。模型
一律按 float 存这些几何值（`RePKG_Re.Core/Texture/TexFrameInfo.cs:5-13`），这就是 V1 写出器要再
强转回 int 的原因（`Writer/TexFrameInfoContainerWriter.cs:37-50`）。

`TEXS0001` 与 `TEXS0002` 不携带 GIF 画布尺寸。读侧拿第一帧的宽/高顶上，因为转换器总得有个画布
（`TexFrameInfoContainerReader.cs:80-87`）。在读任何内容之前，帧数会先跟上限比对（`:19-22`），
未知的 magic 会抛异常（`:35-36`, `:76-77`）。

## `MipmapFormat`：读完之后的视图

一条 mipmap 解析完之后，下游一切都讲 `MipmapFormat`
（`RePKG_Re.Core/Texture/Enums/MipmapFormat.cs`），它把"原始布局""块编码""编码图像""视频"并进了
同一个枚举：

| 值 | 名称 | 字节/像素 |
| --- | --- | --- |
| 0 | `Invalid` | — |
| 1 | `RGBA8888` | 4 |
| 2 | `R8` | 1 |
| 3 | `RG88` | 2 |
| 4 | `CompressedDXT5` | 1 |
| 5 | `CompressedDXT3` | 1 |
| 6 | `CompressedDXT1` | 0.5 |
| 7 | `VideoMp4` | — |
| 8 | `CompressedETC2RGBA8` | 1 |
| 1000.. | `ImageBMP`、`ImageICO`、`ImageJPEG`，…… 每种 FreeImage 图像类型一个 | — |

DXT 每像素花的字节比原始 RGBA8 少：解码器对 DXT1 每个 4×4 块读 8 字节，对 DXT3/DXT5 读 16 字节，
然后交回 `width * height * 4` 字节（`RePKG_Re.Application/Texture/Helpers/DXT.cs:196-200`）。这个
不对称就是"缩小一张 DXT 纹理"可能让包*变大*的全部原因 —— 缩放那条路交出的是 4 字节/像素的 RGBA8，
所以即便 2× 缩小把像素只剩 1/4，一张 DXT1 源图出来仍约为进去时的两倍。
[MPKG 往返](MPKG-Round-Trip-zh) 里有控制这一条的那个选项。

驱动行为的三个谓词，以及它们依赖的取值区间：

- `IsImage()` 是 `value >= 1000`（`MipmapFormatExtensions.cs:10-13`），这就是 `ImageBMP = 1000`
  被钉死、并配一条注释警告别去掉那个显式值的原因（`MipmapFormat.cs:48-52`）。
- `IsRawFormat()` 是 `1..3`（`:18-22`）。
- `IsCompressed()` 把三种 DXT 变体与 ETC2 显式列出（`:27-40`）。

`GetFileExtension` 把每个 `Image*` 成员映射到一个扩展名 — bmp, ico, jpg, jng, koa, lbm, iff, mng,
pbm, pcd, pcx, pgm, png, ppm, ras, tga, tif, wbmp, psd, cut, xbm, xpm, gif, hdr, g3, sgi, exr,
j2k, jp2, pfm, pict, raw — 外加给 `VideoMp4` 的 `mp4`，其余任何成员都抛异常
（`MipmapFormatExtensions.cs:45-124`）。

## 含义未明的字段

在这里写清楚，是为了不必有人再去推一遍：

- `UnkInt0` — 头部第 7 个字段。读出来、留着、原样写回（`TexHeaderReader.cs:22`,
  `Writer/TexHeaderWriter.cs:20`）。任何地方都没有对它的解释。
- `TexFlags` 的 8/16/64/128 位，名为 `Unk3`/`Unk4`/`Unk6`/`Unk7`，无人使用。
- V4 mipmap 记录里的 `param1`/`param2`/`param3`/`conditionJson` — 被约束成常量，但没被理解；
  源码用一个 `FIXME` 直接说了这一点（`TexImageReader.cs:83-86`）。
- `TEXB0003` 为什么作为一个独立形态存在、又是在哪里被产出的：本仓库里没有任何地方刻意发出它。
- **这里没有 ETC2 解码器。** 它能被搬运、被写出，但不能被转成图片（`MipmapFormat.cs:42-46`，
  而 `TexMipmapDecompressor.cs:23-37` 那个 switch 里没有 ETC2 分支）。凡是产出 ETC2 像素的代码都
  在移动端那条路上（[纹理编码](Texture-Encoding-zh)）。

## 相关页面

- [纹理解码](Texture-Decoding-zh) — 载荷字节到像素：LZ4、DXT、RG88、GIF、视频
- [纹理编码](Texture-Encoding-zh) — 那些写出器，以及本工具发出的形态
- [PKG 格式](PKG-Format-zh) — `.tex` 条目住在其中的那层容器
- [MPKG 往返](MPKG-Round-Trip-zh) — 逐条目的物化/反物化判定
