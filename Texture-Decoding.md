# Texture Decoding

**English** | [简体中文](Texture-Decoding-zh)

This page covers the read side of `.tex`: bytes on disk → mipmaps in memory → an ImageSharp bitmap → encoded image bytes (PNG, GIF, or raw mp4). It covers who calls whom, in what order, and why that order was chosen.
Field-level byte layouts live in [TEX format](TEX-Format); this page does not repeat them.

## Call chain

`TexReader` reads the file-level sections and delegates each one to an injected component.

```
TexReader.Default
  └─ TexHeaderReader                 header (format, flags, sizes)
  └─ TexImageContainerReader          TEXB000x magic + imageCount + tail fields
       └─ TexImageReader              per image: mipmapCount + N mipmap records
            └─ TexMipmapDecompressor  per mipmap: LZ4, then DXT → RGBA8888
  └─ TexFrameInfoContainerReader      TEXS000x frame table (only when IsGif)
```

| Stage | Class | What it decides |
| --- | --- | --- |
| entry | `TexReader.ReadFrom` | magic checks, section order, whether the frame table exists (`RePKG_Re.Application/Texture/TexReader.cs:38-58`) |
| header | `TexHeaderReader` | seven int32 fields; rejects an unknown `TexFormat` (`RePKG_Re.Application/Texture/TexHeaderReader.cs:14-26`) |
| container | `TexImageContainerReader` | container magic, image count, `ImageFormat`, effective container version, parallel decompression |
| image | `TexImageReader` | mipmap count, per-version record layout, format stamping, guards |
| mipmap | `TexMipmapDecompressor` | LZ4 first, then block decode |
| pixels | `TexToImageConverter` | bitmap type selection, crop, GIF assembly, mp4 passthrough |

**`Default` is not a cached singleton.** Every `get` allocates a fresh header reader, decompressor, image reader, container reader and frame reader and wraps them in a new `TexReader` (`RePKG_Re.Application/Texture/TexReader.cs:24-36`). The lower components are constructor-injected, so a caller can build a different chain by hand. Real call sites assign `Default` to a `readonly` field and therefore pay the allocation once per converter instance, not once per texture (`RePKG_Re.Application/Package/PcPackageConverter.cs:61-62`, `RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:81-82`).

Because the chain is rebuilt per consumer, it must not be shared between concurrent readers: `TexImageReader` carries two mutable flags (`RePKG_Re.Application/Texture/TexImageReader.cs:11-12`) that the container reader flips around the sequential read loop and restores in a `finally` block (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:80-95`). The comment at `TexImageContainerReader.cs:154-155` describes the chain as stateless; the two flags above are the exception, and in practice each materializer or converter owns one chain.

## Mipmap record layout dispatch

The record layout is chosen by container version, before any record is read (`RePKG_Re.Application/Texture/TexImageReader.cs:36`, `:139-156`).

| Version | Reader | Fields read per record |
| --- | --- | --- |
| V1 (`TEXB0001`) | `ReadMipmapV1` | width, height, payload; no LZ4 fields (`:60-68`) |
| V2 / V3 (`TEXB0002`, `TEXB0003`) | `ReadMipmapV2And3` | width, height, `IsLZ4Compressed`, `DecompressedBytesCount`, payload (`:70-80`) |
| V4 (`TEXB0004`) | `ReadMipmapV4` | `param1`, `param2`, `conditionJson`, `param3`, then the V2/V3 fields (`:81-112`) |
| other | — | `InvalidOperationException` (`:152-155`) |

An unknown version is not the normal path: a `TEXB0004` container whose `ImageFormat` is not `FIF_MP4` is downgraded to `Version3` before the records are read (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:69-73`), so V4 records are only reached for video containers.

The V4 leading parameters are validated but not understood. The source carries a FIXME that is reproduced here in full (`RePKG_Re.Application/Texture/TexImageReader.cs:83-86`):

```
/**FIXME
 * The role of the following param* parameters cannot be confirmed,
 * it may be a parameter used in the built-in display of the wallpaper editor and does not need to be processed
 */
```

Each of the three int32 parameters must equal a fixed value or the read fails as `UnsafeTexException`; `conditionJson` is read as a string and discarded (`:87-103`).

Two counts precede the records: `imageCount` is read once per container (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:36-40`) and `mipmapCount` once per image (`RePKG_Re.Application/Texture/TexImageReader.cs:30-34`). Payload length is read inside every record. The limits are `MaximumMipmapCount = 32` and `MaximumMipmapByteCount = 250_000_000` (`RePKG_Re.Application/Constants.cs:5-8`); a payload is also rejected if it would run past the end of the stream (`RePKG_Re.Application/Texture/TexImageReader.cs:117-118`), and `RePKG_Re.Application/Texture/TexImageReader.cs:113-137` is the only place those two checks happen.

## Order: LZ4 before block decode

`TexMipmapDecompressor` runs LZ4 first (`RePKG_Re.Application/Texture/TexMipmapDecompressor.cs:14-18`), then converts DXT5 / DXT3 / DXT1 to raw pixels and rewrites `Format` to `RGBA8888` (`:23-37`). Reversing the two would feed compressed bytes to the block decoder. Formats the container already reports as encoded images short-circuit before the switch (`:20-21`), so a PNG payload is never touched.

LZ4 decompression allocates a buffer sized from `DecompressedBytesCount` and calls `LZ4Codec.Decode` (`:40-46`) from K4os.Compression.LZ4 1.3.8 (`RePKG_Re.Application/RePKG_Re.Application.csproj:18`). That field therefore has to be correct in the file; a zero value yields a zero-length buffer rather than an error.

## Which format a mipmap is treated as

`TexMipmapFormatGetter.GetFormatForTex` takes the container's `FreeImageFormat` and the header's `TexFormat`, and the container wins when it names a known image format (`RePKG_Re.Core/Texture/Helpers/TexMipmapFormatGetter.cs:12-36`). Only when it is `FIF_UNKNOWN` does the header format decide. The resolved value is stamped onto every mipmap of the image (`RePKG_Re.Application/Texture/TexImageReader.cs:37,43`).

The consequence is that a header declaring DXT5 is ignored when the container says `FIF_PNG` — the payload is an encoded PNG blob, not a block-compressed image. `MobileTextureMaterializer.Classify` applies the same precedence, and its comment states that both sides must judge in the same order (`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:309-319`).

## Pixels into a bitmap

`ImageFromRawFormat` selects the pixel type by mipmap format and wraps the existing buffer with `Image.WrapMemory`, without copying (`RePKG_Re.Application/Texture/TexToImageConverter.cs:327-349`):

| Mipmap format | ImageSharp pixel type | Bytes per pixel |
| --- | --- | --- |
| `RGBA8888` | `Rgba32` | 4 |
| `R8` | `L8` | 1 |
| `RG88` | `RG88` | 2 |
| anything else | — | `InvalidOperationException` |

Zero-copy is a memory requirement, not a micro-optimisation: the code comment records that wrapping instead of copying saves roughly 230 MB per 8K image (`:76-77`), and a 8K atlas needs 232 MB decoded (`RePKG_Re.Application/Package/MobilePackageConverter.cs:193`). A copy per texture would put two full-resolution buffers in memory at once. The trade-off is stated in the same comment: a `WrapMemory` image must not be mutated in place, so any resize goes through `Clone` (`:78-79`). The pointer is pinned with a `fixed` block for the lifetime of the image (`:82`).

Mip 0 is not always the visible image. When the mipmap dimensions differ from `Header.ImageWidth` / `ImageHeight`, the bitmap is cropped down to the header values via `Clone(... Crop ...)` (`:89-92`); padding sizes are common in real atlases.

## The `(G, G, G, R)` rule for RG88

`RG88` stores two bytes per pixel, but neither is what it looks like. Both conversion paths expand it as red = green = blue = `G`, alpha = `R` (`RePKG_Re.Application/Texture/Helpers/RG88.cs:40` and `:68`). In other words `R` is the mask's alpha and `G` is the greyscale value; reading the struct as ordinary RG gives an image with two channels wrong. This is what the v0.5.4 fix entry describes — R8 and RG88 masks came out wrong, with RG88 decoded with two channels missing (`CHANGELOG.md:59`). `R8` does not need this: it maps to `L8` directly (`RePKG_Re.Application/Texture/TexToImageConverter.cs:331-334`).

## Animated textures

`IsGif` is `TexFlags.IsGif` = 4 on the header flags (`RePKG_Re.Core/Texture/Enums/TexFlags.cs:11`, `RePKG_Re.Core/Texture/Tex.cs:13`). Only when it is set does the reader consume the frame table (`RePKG_Re.Application/Texture/TexReader.cs:55-56`).

The frame table is dispatched by magic, twice: once for the optional size fields and once for the item layout (`RePKG_Re.Application/Texture/TexFrameInfoContainerReader.cs:24-74`).

| Magic | Extra fields | Frame item |
| --- | --- | --- |
| `TEXS0001` | none | `ImageId` int32, `Frametime` float, then six int32 (`:41-56`) |
| `TEXS0002` | none | `ImageId` int32, `Frametime` float, then six float (`:58-74`) |
| `TEXS0003` | `GifWidth`, `GifHeight` int32 | same as `TEXS0002` (`:30-33`) |

For the first two, the logical GIF size is taken from the first frame's `Width` / `Height`, because those tables do not store it — the comment names `TexToImageConverter` as the consumer that needs it (`:80-87`).

Conversion to GIF walks the frames grouped by `ImageId`, so all frames cut from one source atlas are produced together and the atlas is released afterwards (`RePKG_Re.Application/Texture/TexToImageConverter.cs:194-197,216-224`). Per frame, the crop rectangle comes from the frame record, negative extents are normalised with `Math.Min` / `Math.Abs`, and the rotation is recovered as `-(atan2(sign(height), sign(width)) - π/4)` and rounded to degrees (`:246-258`). Frame delay is `round(Frametime * 100)` centiseconds (`:260`). Quantisation and LZW encoding run in parallel batches clamped to `ProcessorCount / 2` within `[1, 8]` (`:203-205`), while `WriteQuantizedFrame` is called strictly in frame order (`:270-272`). Only raw mipmap formats are supported for frames; anything else throws before any work starts (`:182-184`).

## Video textures

Two independent signals mark a video texture. The header flag is `TexFlags.IsVideoTexture` = 32 (`RePKG_Re.Core/Texture/Enums/TexFlags.cs:15`). Inside the container, `TEXB0004` stores an image format int32 plus a second int32 that means "this is mp4"; when the format reads `FIF_UNKNOWN` and that flag is 1, the format is set to `FIF_MP4` (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:50-61`). There is no separate stored field for the video bit — the write side reconstructs it from `ImageFormat == FIF_MP4` (`RePKG_Re.Application/Texture/Writer/TexImageContainerWriter.cs:40-41`).

Output is byte-for-byte passthrough, guarded by a container check: bytes 4..12 are read as ASCII and must match `ftypisom`, `ftypmsnv` or `ftypmp42` (case-insensitive), otherwise `InvalidOperationException("Expected mp4 magic header")` (`RePKG_Re.Application/Texture/TexToImageConverter.cs:43-55`). A payload shorter than 12 bytes fails the same check (`:43`). The verified bytes are then returned as-is, and in streaming mode written straight to the caller's stream — the comment notes that skipping that write produced empty mp4 files in testing (`:57-60`).

`IsGif` takes priority over `IsVideoTexture` in both entry points, so a texture carrying both flags converts to GIF; the comment states the priority exists to keep the content and the extension consistent (`:36-37`, `:158-168`).

## Parallel decompression

A texture is read in two phases, and the split is deliberate. All images are read sequentially first, because `BinaryReader` stream position is inherently serial; decompression is switched off during that pass. Only afterwards are the collected mipmaps decompressed in parallel (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:78-95`, comment at `:78-79`, `:102-103`).

`readPixels = false` short-circuits the second phase entirely: the caller receives only mipmap records and null payloads (`:97-100`), which is what the read-only probe uses (`RePKG_Re.Application/Package/MobilePackageProbe.cs:163`). The `onlyImage` argument narrows the first pass further — non-selected images have their payloads seeked over (`:87`, `RePKG_Re.Application/Texture/TexImageReader.cs:124-128`), and the comment gives the reason: five 7680×7560 DXT levels in one atlas stay resident as 1.1 GB if all are decoded (`:85-86`).

Scheduling (`:112-145`): more than one mipmap runs through a `SemaphoreSlim` over `Task.Run`; exactly one mipmap is decompressed by a direct synchronous call, avoiding pool round-tripping.

Degree of parallelism comes from `TexDecodeParallelism.Resolve`, a static class in the same file (`:159-188`, formula at `:170-187`):

| Input | Result |
| --- | --- |
| `mipmapCount <= 1` | 1 |
| `Override == 0` (default) | `ProcessorCount / 2`, clamped to `[2, 8]` |
| `Override < 0` | 1 |
| `Override > 0` | that value |
| final | `min(parallelism, mipmapCount)` |

`Override` is `[ThreadStatic]`. The rationale comment explains the choice: the read chain is shared, threading the value through would mean changing three interfaces, and only the dispatching thread reads it — tasks already dispatched never look back at it, so the pool cannot cross-contaminate it (`:151-158`). The single place it is set is `MobileTextureMaterializer` at the one choke point where the chain is entered (`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:301-307`), fed from `MobilePackageConverter`, whose comment warns that clamping `0` to `1` collapses the ÷2 path back to serial speed (`RePKG_Re.Application/Package/MobilePackageConverter.cs:272-279`).

The code comment in the parallel block reports measurements behind the current limits: the degree was previously hard-coded to 2, which capped decompression at 2 lanes on an 8K atlas file (read 1.13 s); raising it to 8 gave 0.44 s (−61%). The cap of 8 is matched to the GIF frame parallelism so that it does not over-subscribe when several batch workers are already running. The stated memory cost was small (peak +125 MB on an 8K atlas) because the decoded results stay resident anyway (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:114-118`). **These numbers come from source comments; they were not re-measured for this page.**

## Failure surface

| Site | Exception | Cause |
| --- | --- | --- |
| `RePKG_Re.Application/Texture/TexReader.cs:45,50` | `UnknownMagicException` | `Magic1` / `Magic2` are not `TEXV0005` / `TEXI0001` |
| `RePKG_Re.Application/Texture/TexHeaderReader.cs:26` | `EnumNotValidException<TexFormat>` | header format not in the enum |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:29` | `EnumNotValidException<TexFormat>` | the header format handed down is not in the enum |
| `RePKG_Re.Application/Texture/TexImageReader.cs:28` | `EnumNotValidException<TexFormat>` | the same format re-checked per image |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:76` | `EnumNotValidException<FreeImageFormat>` | container format not in the enum |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:39` | `UnsafeTexException` | image count above `MaximumImageCount` |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:63` | `UnknownMagicException` | container magic outside `TEXB0001`–`TEXB0004` |
| `RePKG_Re.Application/Texture/TexImageReader.cs:33` | `UnsafeTexException` | mipmap count above 32 |
| `RePKG_Re.Application/Texture/TexImageReader.cs:90,95,102` | `UnsafeTexException` | a V4 parameter differs from its expected constant |
| `RePKG_Re.Application/Texture/TexImageReader.cs:118,121` | `UnsafeTexException` | payload runs past the stream, or exceeds 250 MB |
| `RePKG_Re.Application/Texture/TexImageReader.cs:152-155` | `InvalidOperationException` | container version with no record layout |
| `RePKG_Re.Application/Texture/TexFrameInfoContainerReader.cs:22` | `UnsafeTexException` | frame count above `MaximumFrameCount` |
| `RePKG_Re.Application/Texture/TexFrameInfoContainerReader.cs:36,77` | `UnknownMagicException` | frame table magic outside `TEXS0001`–`TEXS0003` |
| `RePKG_Re.Application/Texture/TexToImageConverter.cs:71-72,182-184,346-347` | `InvalidOperationException` | block-compressed payload with no decoder; non-raw GIF frames; unknown pixel type |

`ETC2 RGBA8` is the notable unsupported format: the decompressor switch does not cover it, so an `CompressedETC2RGBA8` mipmap passes through still block-compressed (`RePKG_Re.Application/Texture/TexMipmapDecompressor.cs:23-37`), and the converter rejects it as compressed (`RePKG_Re.Application/Texture/TexToImageConverter.cs:71-72`). The enum documents this as intentional — mobile packages only, copyable and writable, no decoder (`RePKG_Re.Core/Texture/Enums/MipmapFormat.cs:42-46`).

Above the reader, the policy for an unparseable texture is: fail this entry, keep going. `LoadTex` catches every exception, prints `Failed to read texture` plus the exception, and returns `null`; the caller then skips conversion without touching the already-written raw `.tex` (`RePKG_Re.Cli/Command/ExtractContext.cs:670-691`, `:589-590`, raw write at `:574`). Exceptions from the conversion stage are caught per entry and reported as one error event, so one bad texture does not stop a batch (`RePKG_Re.Cli/Command/ExtractContext.cs:609-612`, `RePKG_Re.Cli/Command/Batch.cs:309-312`). The probe expresses the same policy as a counter: unreadable textures are treated as byte-for-byte copies and counted in `Unreadable` (`RePKG_Re.Application/Package/MobilePackageProbe.cs:165-170`).

## Related

- [TEX format](TEX-Format) — byte layouts for the header, containers and frame table
- [Texture encoding](Texture-Encoding) — the write side of the same structures
- [Memory and threading](Memory-And-Threading) — the memory gate and worker sizing around this path
- [PKG format](PKG-Format) — how a `.tex` entry is located inside a package
- [Testing and known gaps](Testing-And-Known-Gaps) — round-trip tests that cover this chain
