# TEX Format

**English** | [简体中文](TEX-Format-zh)

The `.tex` container: what Wallpaper Engine writes for every texture, and what this
repository can read and reproduce. A `.tex` is either a loose file inside a package
([PKG format](PKG-Format)) or a file on disk after extraction; the byte layout is the same.

Everything below is read off the parsers and writers in this repository. Where a field's
meaning is not established, it says so — that list is at the bottom, and it is short but not
empty.

## Top-level structure

```
"TEXV0005\0"        magic 1, NUL-terminated, read as a fixed-length string
"TEXI0001\0"        magic 2
<header>            7 int32-sized fields, see below
<image container>   TEXB0001..0004 + images
<frame container>   TEXS0001..0003 — present only when the IsGif flag is set
```

Both magics are validated, and the values are hard requirements rather than hints:
`RePKG_Re.Application/Texture/TexReader.cs:42-50` throws `UnknownMagicException` on either
mismatch, and the writer refuses to emit anything else
(`RePKG_Re.Application/Texture/Writer/TexWriter.cs:42-46`). This is unlike the PKG container,
whose magic is never compared to anything.

The frame container is read on `IsGif` and on nothing else
(`TexReader.cs:55-56`), and written under the same single condition
(`Writer/TexWriter.cs:54-55`).

## Header

Seven fields, in this order (`RePKG_Re.Application/Texture/TexHeaderReader.cs:16-22`,
symmetric on write at `Writer/TexHeaderWriter.cs:14-20`; model at
`RePKG_Re.Core/Texture/TexHeader.cs:5-11`):

| # | Field | Type | Notes |
| --- | --- | --- | --- |
| 1 | `Format` | int32 → `TexFormat` | the only validated field: `TexHeaderReader.cs:25-26` |
| 2 | `Flags` | int32 → `TexFlags` | bit field, see below |
| 3 | `TextureWidth` | int32 | |
| 4 | `TextureHeight` | int32 | |
| 5 | `ImageWidth` | int32 | |
| 6 | `ImageHeight` | int32 | |
| 7 | `UnkInt0` | uint32 | meaning unknown, see [Unknowns](#fields-whose-meaning-is-not-established) |

There are two width/height pairs and both are used. When a mipmap is larger than the
`ImageWidth`/`ImageHeight` box, the converter crops to the header size — that crop is the
reason the pair is not redundant
([Texture decoding](Texture-Decoding)).

### `TexFlags`

`RePKG_Re.Core/Texture/Enums/TexFlags.cs:8-17`. Two of the eight bits have no documented
meaning and two more have no name at all:

| Bit | Name | Used by this tool |
| --- | --- | --- |
| 1 | `NoInterpolation` | no |
| 2 | `ClampUVs` | carried into the `.tex-json` sidecar, and copied by the passthrough builder; WE samples with it, this tool does not act on it |
| 4 | `IsGif` | **yes** — selects the frame container and the GIF output path |
| 8 | `Unk3` | no |
| 16 | `Unk4` | no |
| 32 | `IsVideoTexture` | **yes** — selects the MP4 passthrough output path |
| 64 | `Unk6` | no |
| 128 | `Unk7` | no |

`Tex.IsGif` / `Tex.IsVideoTexture` are the only readers of the flag set
(`RePKG_Re.Core/Texture/Tex.cs:13-14`, via `HasFlag` at `:17-20`, which returns false for a
null header).

### `TexFormat`

`RePKG_Re.Core/Texture/Enums/TexFormat.cs:5-17`. Sparse numbering — the values are not a
sequence:

| Value | Name | | Value | Name |
| --- | --- | --- | --- | --- |
| 0 | `RGBA8888` | | 8 | `RG88` |
| 4 | `DXT5` | | 9 | `R8` |
| 5 | `ETC2_RGBA8` | | | |
| 6 | `DXT3` | | | |
| 7 | `DXT1` | | | |

Validity is a hand-written switch, not reflection, because reflection data is stripped in
the native build (`RePKG_Re.Core/Texture/Helpers/EnumExtensions.cs:5-21`).
`FreeImageFormat` ranges over `-1..35` with the same hand-written check (`:23-28`); the two
values that matter here are `FIF_UNKNOWN = -1` and `FIF_MP4 = 35`
(`RePKG_Re.Core/Texture/Enums/FreeImageFormat.cs:8,193`).

## Image container

```
"<TEXB000N>\0"   magic, NUL-terminated string (max 16 read)
int32            image count
… trailing fields, present depending on the magic …
image × N
```

The trailing fields are keyed on the **magic string, not on a version number**
(`RePKG_Re.Application/Texture/TexImageContainerReader.cs:42-64`):

| Magic | Extra fields |
| --- | --- |
| `TEXB0001`, `TEXB0002` | none |
| `TEXB0003` | int32 `imageFormat` |
| `TEXB0004` | int32 `imageFormat`, int32 `isVideoMp4` (1/0) |

The container version is then derived from the four digits of the magic
(`TexImageContainerReader.cs:66-67`, enum at
`RePKG_Re.Core/Texture/Enums/TexImageContainerVersion.cs:3-9`), with one adjustment: a
`TEXB0004` whose format is not `FIF_MP4` is downgraded to `Version3` for the purpose of
reading mipmaps (`TexImageContainerReader.cs:69-73`).

That downgrade is the reason the writer must also branch on magic: if it branched on the
version field instead, a `TEXB0004` read from a real package would come back out as
`Version3` and lose one int32, misaligning every mipmap that follows. The comment at
`Writer/TexImageContainerWriter.cs:25-27` records exactly this, and `:38-41` reconstructs
`isVideoMp4` from `ImageFormat == FIF_MP4`, because that int32 is not stored in the model —
it only ever existed as a format discriminator.

### `imageFormat` is the pivot of the whole format

`FreeImageFormat FIF_UNKNOWN` means "the payload is raw pixel data in the header's
`TexFormat`". Anything else means "the payload is an encoded image file — PNG, JPEG, MP4 —
stored verbatim", a **passthrough blob**. The discriminator is applied in one place:

`RePKG_Re.Core/Texture/Helpers/TexMipmapFormatGetter.cs:12-36`: if `imageFormat !=
FIF_UNKNOWN`, the mipmap format comes from the image format; otherwise it comes from the
header's `TexFormat`.

Consequences that show up all over the codebase:

- Mobile reads only raw pixels, so a passthrough blob must be decoded before it goes into an
  `.mpkg` ([MPKG round trip](MPKG-Round-Trip)).
- A passthrough blob needs no re-encode to be written back out, which is why
  `PassthroughTexBuilder` exists ([Texture encoding](Texture-Encoding)).
- An ETC2 texture is *not* a passthrough blob (`FIF_UNKNOWN` + `TexFormat.ETC2_RGBA8`),
  even though its payload is compressed.

## Mipmap record

Each image is an int32 mipmap count followed by that many records
(`RePKG_Re.Application/Texture/TexImageReader.cs:30-49`). The record layout depends on the
container version, selected by `PickMipmapReader` (`TexImageReader.cs:36`):

| Version | Fields |
| --- | --- |
| V1 (`TEXB0001`) | int32 width, int32 height, int32 byte count, payload (`:60-68`) |
| V2/V3 | int32 width, int32 height, int32 lz4 flag (`==1`), int32 decompressed byte count, int32 byte count, payload (`:70-80`) |
| V4 (`TEXB0004` + `FIF_MP4`) | int32 `param1`, int32 `param2`, NUL-terminated `conditionJson`, int32 `param3`, then the V2/V3 fields (`:81-112`) |

V4's three mystery parameters are not understood, but they are constrained: the reader
throws unless they are `1`, `2`, `1` with an empty `conditionJson`
(`TexImageReader.cs:87-103`), because that is what every official sample contains. The
writer replicates the same constants and cites a cross-check against a different
implementation's byte-level reproduction of official samples
(`Writer/TexImageWriter.cs:56-66`).

V1 has no LZ4 field, and the writer refuses to compress one (`Writer/TexImageWriter.cs:24-28`).

Payload bounds are checked before allocation: position + declared count must fit the stream,
and the count must be ≤ `Constants.MaximumMipmapByteCount` = 250 MB
(`TexImageReader.cs:113-122`, `RePKG_Re.Application/Constants.cs:8`). When pixels are not
wanted, the reader seeks past the payload and returns null (`TexImageReader.cs:124-128`) —
that is the structural read `mode: inspect` runs on.

### Limits

| Constant | Value | Enforced at |
| --- | --- | --- |
| `MaximumFrameCount` | 100,000 | `TexFrameInfoContainerReader.cs:21-22` |
| `MaximumImageCount` | 100 | `TexImageContainerReader.cs:38-40` |
| `MaximumMipmapCount` | 32 | `TexImageReader.cs:32-34` |
| `MaximumMipmapByteCount` | 250 MB | `TexImageReader.cs:120-122` |

One unbounded read remains: `conditionJson` is taken with `ReadNString()` and no length cap
(`TexImageReader.cs:97`, the helper at `RePKG_Re.Application/Extensions.cs:10-24`). It stops
at a NUL byte, so a file with no NUL grows the buffer to end-of-stream. Every other
length-prefixed read in this format passes a cap.

## Frame container

```
"<TEXS000N>\0"   magic
int32            frame count
int32 gif width, int32 gif height     — TEXS0003 only (TexFrameInfoContainerReader.cs:30-33)
frame × count
```

A frame is `ImageId`, `Frametime`, then six geometry values. `ImageId` is an int32 and
`Frametime` a float32 in **all** variants; the six geometry fields are int32 in `TEXS0001`
(`TexFrameInfoContainerReader.cs:41-56`) and float32 in `TEXS0002`/`0003` (`:58-74`). The
model stores the geometry as float regardless
(`RePKG_Re.Core/Texture/TexFrameInfo.cs:5-13`), which is why the V1 writer casts back to
int (`Writer/TexFrameInfoContainerWriter.cs:37-50`).

`TEXS0001` and `TEXS0002` carry no GIF canvas size. The reader substitutes the first
frame's width/height, because the converter needs *some* canvas
(`TexFrameInfoContainerReader.cs:80-87`). Frame count is checked against the limit before
anything is read (`:19-22`), and an unknown magic throws
(`:35-36`, `:76-77`).

## `MipmapFormat`: the post-read view

After a mipmap is parsed, everything downstream speaks `MipmapFormat`
(`RePKG_Re.Core/Texture/Enums/MipmapFormat.cs`), which merges "raw layout", "block
compressed", "encoded image" and "video" into one enum:

| Value | Name | Bytes/pixel |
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
| 1000.. | `ImageBMP`, `ImageICO`, `ImageJPEG`, … one per FreeImage image type | — |

DXT costs fewer bytes per pixel than raw RGBA8: the decoder reads 8 bytes per 4×4 block for
DXT1 and 16 for DXT3/DXT5, and emits `width * height * 4` bytes back
(`RePKG_Re.Application/Texture/Helpers/DXT.cs:196-200`). That asymmetry is the whole reason
"shrink a DXT texture" can make a package *bigger* — the resize path hands off RGBA8 at 4
bytes/pixel, so even after a 2× reduction that costs 1/4 of the pixels, a DXT1 source ends up
roughly twice the size it started. [MPKG round trip](MPKG-Round-Trip) carries the option that
controls this.

The three predicates that drive behaviour, and the ranges they rely on:

- `IsImage()` is `value >= 1000` (`MipmapFormatExtensions.cs:10-13`), which is why
  `ImageBMP = 1000` is pinned with a comment warning not to remove the explicit value
  (`MipmapFormat.cs:48-52`).
- `IsRawFormat()` is `1..3` (`:18-22`).
- `IsCompressed()` lists the three DXT variants and ETC2 explicitly (`:27-40`).

`GetFileExtension` maps each `Image*` member to an extension — bmp, ico, jpg, jng, koa, lbm,
iff, mng, pbm, pcd, pcx, pgm, png, ppm, ras, tga, tif, wbmp, psd, cut, xbm, xpm, gif, hdr,
g3, sgi, exr, j2k, jp2, pfm, pict, raw — plus `mp4` for `VideoMp4`, and throws for anything
else (`MipmapFormatExtensions.cs:45-124`).

## Fields whose meaning is not established

Stated here so nobody has to re-derive them:

- `UnkInt0` — header field 7. Read, kept, written back verbatim
  (`TexHeaderReader.cs:22`, `Writer/TexHeaderWriter.cs:20`). No interpretation anywhere.
- `TexFlags` bits 8/16/64/128, named `Unk3`/`Unk4`/`Unk6`/`Unk7` and unused.
- `param1`/`param2`/`param3`/`conditionJson` in the V4 mipmap record — constrained to
  constants, not understood; the source says so directly with a `FIXME`
  (`TexImageReader.cs:83-86`).
- Why `TEXB0003` exists as a separate shape, and where it is produced: nothing in this
  repository emits it deliberately.
- **ETC2 has no decoder here.** It can be moved and written, not converted to an image
  (`MipmapFormat.cs:42-46`, and the switch at `TexMipmapDecompressor.cs:23-37` has no ETC2
  case). Anything that produces ETC2 pixels is on the mobile path
  ([Texture encoding](Texture-Encoding)).

## Related

- [Texture decoding](Texture-Decoding) — payload bytes to pixels: LZ4, DXT, RG88, GIF, video
- [Texture encoding](Texture-Encoding) — the writers, and the shapes this tool emits
- [PKG format](PKG-Format) — the container `.tex` entries live in
- [MPKG round trip](MPKG-Round-Trip) — the materialize/dematerialize decision, per entry
