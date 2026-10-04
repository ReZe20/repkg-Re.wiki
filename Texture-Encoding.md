# Texture Encoding

**English** | [简体中文](Texture-Encoding-zh)

This page covers the write side of `.tex`: a bitmap, an encoded image file, or a GIF source → the bytes of a TEX container. It covers which component owns which decision, the invariants each writer must keep, and the capability gaps that are real in this version.
Field-level byte layouts live in [TEX format](TEX-Format); this page does not repeat them.

## TexWriter: validation and orchestration only

`TexWriter.WriteTo` does three things: check the two magic strings on the object it was handed, write them, and delegate the three sections in file order — header, image container, and the frame table only when `IsGif` is set (`RePKG_Re.Application/Texture/Writer/TexWriter.cs:37-56`). It mirrors `TexReader.ReadFrom` section for section.

The magic checks are input validation, not stream parsing: a caller can only fail them by handing over an `ITex` whose `Magic1`/`Magic2` are wrong (`:42-46`). `TexWriter.Default` assembles the chain the same way the read side does, allocating fresh components on every `get` rather than caching a singleton (`:24-35`); the components are constructor-injected.

| Layer | Class | Responsibility |
| --- | --- | --- |
| file | `TexWriter` | magic, section order, `IsGif` gate |
| header | `TexHeaderWriter` | the seven header fields (`RePKG_Re.Application/Texture/Writer/TexHeaderWriter.cs:14-20`) |
| container | `TexImageContainerWriter` | magic, image count, version-dependent tail fields |
| image | `TexImageWriter` | mipmap count, per-version record layout |
| mipmap | `TexMipmapCompressor` | optional LZ4; never changes format |
| frames | `TexFrameInfoContainerWriter` | TEXS0001/2/3 table |

## Mipmap records: three writers, chosen by version

`PickMipmapWriter` dispatches on container version (`RePKG_Re.Application/Texture/Writer/TexImageWriter.cs:80-98`), and the image writer prefixes the record loop with the mipmap count (`:16`).

| Version | Behaviour |
| --- | --- |
| V1 | refuses an LZ4-compressed mipmap outright, then width, height, payload (`:24-39`). V1 has no flag field, so a compressed payload would be unreadable |
| V2 / V3 | width, height, LZ4 flag, `DecompressedBytesCount`, payload (`:41-54`) |
| V4 | `1`, `2`, empty `conditionJson`, `1`, then the V2/V3 fields (`:61-78`) |

V4 is only reached for `TEXB0004` + `FIF_MP4`, because the read side downgrades every other `TEXB0004` to `Version3` (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:69-73`); the writer's comment states that asymmetry (`RePKG_Re.Application/Texture/Writer/TexImageWriter.cs:91-93`). The four leading V4 parameters have no official documentation. The method comment records how their values were established: the read side observed `1 / 2 / "" / 1` in every real official package, and a second independent implementation reproduces the same layout byte-for-byte against official samples (`:56-60`). Their *meaning* is still unconfirmed — see the FIXME on the read side in [Texture decoding](Texture-Decoding).

Payload length is never passed in as an argument. Each writer takes it from the stream the mipmap supplies — `writer.Write((int) stream.Length)` — and calls `writer.Flush()` before copying the stream into the base stream (`:33-38`, `:48-53`, `:72-77`). The flush is required because `BinaryWriter` buffers, so writing the length and then the bytes without it would reorder the two. The interface exposes `GetBytesStream()` rather than a byte array (`RePKG_Re.Core/Texture/Interfaces/Data/ITexMipmap.cs:14`), which is why the length is measured instead of declared.

## Container tail: branch on magic, not on version

`TexImageContainerWriter` writes the container magic and image count, then selects the tail fields by `Magic` (`RePKG_Re.Application/Texture/Writer/TexImageContainerWriter.cs:25-46`). This is the one place where the write side deliberately does **not** use the version field the mip writers use.

The reason is in the comment at `:25-27`: after a read, a `TEXB0004` container that is not mp4 keeps `Magic = "TEXB0004"` while `ImageContainerVersion` has been downgraded to `Version3`. Branching the tail on version would drop one int32 from the container, and every mipmap record after it would misalign. The two branches therefore key off different things on purpose, and a round-tripped package stays correct only because of it.

The `isVideoMp4` field written for `TEXB0004` is not stored anywhere — it is derived forward from `ImageFormat == FIF_MP4`, the inverse of the read side's inference (`:40-41`, read side at `RePKG_Re.Application/Texture/TexImageContainerReader.cs:50-61`).

The frame table writer branches on magic in the same way, with `TEXS0003` writing the two size fields before the records (`RePKG_Re.Application/Texture/Writer/TexFrameInfoContainerWriter.cs:18-34`, `:57-63`).

## Three builders, three jobs

A builder turns a source into a complete `.tex` byte array. They differ in what they produce, and the difference is a capability difference, not a preference.

| | `PassthroughTexBuilder` | `DxtTexBuilder` | `Etc2Encoder` |
| --- | --- | --- | --- |
| Output | `TEXB0004` + `Version3` | `TEXB0002` + `Version2` | raw block bytes only, no container |
| `imageFormat` | `FIF_PNG` / `FIF_JPEG` | `FIF_UNKNOWN` | n/a |
| Header `Format` | always `RGBA8888` | `DXT1` / `DXT3` / `DXT5` | n/a |
| Mip chain | 1 level | full chain, halving to 4×4 | operates on one block |
| LZ4 | off, `DecompressedBytesCount = 0` | per level, best-of | n/a |
| Payload | the image file's own bytes | newly encoded blocks | newly encoded blocks |
| Caller | `LoosePackageBuilder` (pack) | `LoosePackageBuilder` with `--dxt` | `MobileTextureMaterializer` (mpkg) |

### PassthroughTexBuilder: the payload is not re-encoded

"Pass-through blob" means the mipmap payload **is the bytes of the source PNG or JPEG file**, copied unmodified; nothing is decoded and nothing is re-encoded. Everything else in the TEX is constructed around that blob. `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:84-131` is the whole build.

The class comment explains why this path exists at all, and it is evidence-based rather than normative: a scan of 279 real packages holding 8152 `.tex` entries found 1348 PNG pass-through entries (`imageFormat = 13`) and 77 JPEG ones (`imageFormat = 2`), so putting an encoded image inside a TEX is a shape Wallpaper Engine itself exports (`:14-18`). The same comment states the cost — a 4K RGBA image is ~33 MB uncompressed against ~8 MB as DXT5 — and names the missing piece that `DxtTexBuilder` later filled (`:19-20`).

Which fields are copied from real packages is itemised at `:22-34`: header `Format` is always `RGBA8888` (1348/1348 observed, even though the payload is PNG); `TextureWidth`/`TextureHeight` take the image's actual size because 1076/1348 real entries have `tex == img` and the remaining 272 show no recoverable rounding rule; `DecompressedBytesCount` and the LZ4 flag are 0 because both fields are only read when the flag is 1; and only one mip level is emitted, since real chains run 1/3/4/5/9 levels with no discoverable pattern and guessing the resampling kernel produces a texture that looks right close up and wrong when shrunk. `UnkInt0` is written as 0: Wallpaper Engine puts something average-colour-like there, but neither the byte order nor the algorithm was recovered (`:31-33`).

The extension whitelist is PNG, JPG, JPEG — and only those, because only those two have real-package precedent; BMP, TGA and WebP are recognised by `FreeImageFormat` but not accepted, and the comment states the symptom of guessing wrong is the whole texture failing to display (`:37-49`). Unlisted sources are handed back to the caller to copy verbatim. Dimensions come from `Image.Identify`, which reads only the image header; an image whose size cannot be determined fails the build rather than guessing, because width and height are header fields (`:55-79`).

### DxtTexBuilder: a real block encoder with a mip chain

This path emits `TEXB0002` + `Version2` + `FIF_UNKNOWN` and block-compressed payloads, which is the majority shape in real packages — the header format distribution quoted in its class comment is DXT5 3364 / RGBA8888 2299 / R8 2037 / RG88 307 / DXT1 110 / DXT3 38 over the same 8152 entries (`RePKG_Re.Application/Texture/DxtTexBuilder.cs:13-32`).

The mip chain is level 0 from the decoded source, then each further level halved from the *previous* level with ImageSharp's `Box` resampler, stopping at 4×4 — the smallest complete DXT block (`:91-121`). The comment is explicit that this is not claimed to match Wallpaper Engine's chain, only to be self-consistent and readable by any V2 + LZ4 + DXT reader (`:21-23`). Each level runs LZ4 and keeps the raw bytes if compression did not shrink it, matching what Wallpaper Engine does (it compresses DXT payloads generally but not a 180×180 icon) (`:129-144`).

Rejections are all `ArgumentException`, so the caller can fall back: a non-DXT target format (`:48-49`), `IsGif` or `IsVideoTexture` in the flags (`:50-51`), a multi-frame source image (`:55-56`), and anything smaller than 4×4 (`:60-61`). The frame table is deliberately not implemented in this version, and the comment says a half-finished version of it is worse than none (`:27-28`).

The contract with the decoder is stated as a correctness floor: the output must read back through `TexReader.Default` with every DXT level decoded to RGBA, which `DxtTexBuilderTests` asserts (`:30-31`).

Routing between the two builders lives in `LoosePackageBuilder.TryEncode`: with `--dxt` set, block encoding is tried first and falls back to pass-through with a note; without it, only pass-through is attempted, and a source that neither can handle enters the package unconverted with a warning (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:395-431`). The fallback is not silent by design — the comment notes that an all-DXT expectation that silently produces PNGs is undiagnosable (`:400-401`).

### Etc2Encoder: measured bit layout, and a stated gap

`Etc2Encoder` converts RGBA8 to ETC2 RGBA8 (format 5) at 16 bytes per 4×4 block and 1 byte per pixel (`RePKG_Re.Application/Texture/Etc2Encoder.cs:26-31`). `DecompressedBytesCount` must be written as `width * height * 1`, not `width * height * 4` — the comment calls this out specifically (`:30`). `EncodeRgba8` requires both dimensions to be multiples of 4 and the input length to be `w*h*4` (`:92-98`).

The bit layout was derived by probing a reference decoder bit by bit, not transcribed from the specification, and the class comment names the specific mistakes that approach avoids (a bit offset in byte 3 and a transposed selector ordering, symptom: only 0.796 correlation with the reference) (`:8-11`).

**This version cannot emit some of the format.** The comment lists what is deliberately not produced (`:21-24`):

| Not emitted | Why, and what it costs |
| --- | --- |
| `flip = 1` (horizontal sub-block split) | bit ordering was only measured under `flip = 0`; rare in Wallpaper Engine's own blocks (191 in a million) |
| `T`, `H`, `Planar` modes | same block size as individual/differential, so only gradient quality is lost; measured worst-channel-error of 17 on smooth gradient blocks |

This is a real expressiveness gap, not a formatting choice: for such blocks the encoder is limited to individual and differential modes. The caller only reaches ETC2 after a reduction pass, which rounds dimensions up to multiples of 4 and never encodes at ÷1, so the sizes that hit this encoder are always block-aligned (`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:225-233`).

## GifWriter: a hand-written GIF89a container

`GifWriter` writes GIF89a itself — header, per-frame Graphic Control Extension, local colour table, and an LZW bit stream — and takes only the quantisation from ImageSharp (`RePKG_Re.Application/Texture/GifWriter.cs:172-181`). The reason is memory: frames are written one at a time and their pixels discarded, so peak usage is one frame bitmap plus one quantised result, whereas ImageSharp's encoder needs all N frames resident first, which the comment measures as an order of magnitude apart on an 8K 140-frame animation (`:174-176`).

| Piece | Role |
| --- | --- |
| `QuantizedFrame` (`:17-51`) | palette RGB bytes, pixel indices, transparency, delay, plus the pre-encoded LZW stream |
| `LzwFrameEncoder` (`:59-169`) | one instance per parallel slot, each with its own 2 MB dictionary |
| `GifWriter` (`:182-346`) | container header, `QuantizeFrame`, `WriteQuantizedFrame`, trailer |

Quantisation uses ImageSharp's `OctreeQuantizer` capped at 256 colours (`:207-221`), and transparency is only scanned when the pixel type actually carries alpha, because animation textures are usually R8/RG88 without it (`:223-243`). `WriteQuantizedFrame` emits the GCE with disposal method 1, the image descriptor with a local colour table, then the LZW stream chunked into blocks of at most 255 bytes (`:272-311`). `Finish` writes the `0x3B` trailer and is also called from `Dispose` (`:325-338`).

Splitting `LzwFrameEncoder` out was done for parallelism: while the table lived on the `GifWriter` instance, every frame had to be encoded serially during the write phase, measured at 1.29 s for 140 frames — 22% of that file's runtime (`:53-57`). Because the encoder's output buffer is reused on the next call, a `QuantizedFrame`'s stream is only valid until the next `Encode`, which is why a batch must be fully written before the next batch is encoded (`:41-50`, `RePKG_Re.Application/Texture/TexToImageConverter.cs:240-242`).

### The LZW code-width off-by-one

This is the sharpest trap in the file. GIF LZW decoders do **not** create a dictionary entry for the first code after a clear code, so a decoder's dictionary is always one entry behind the encoder's. If the encoder widens its code size on `nextCode > maxCode`, it switches one code too early and every subsequent bit in the stream is misaligned by one.

The condition is therefore written one entry late, and the comment states exactly that reasoning (`RePKG_Re.Application/Texture/GifWriter.cs:144-147`):

```csharp
// 码宽切换与解码端同步:编码端字典比解码端多 1 条
// (解码端对 clear 后第一个码不创建条目,编码端第一个未找到即分配),
// 因此加宽条件晚 1 个条目:nextCode > maxCode + 1。
if (codeSize < 12 && nextCode > maxCode + 1)
```

Read as: "code-width switching stays in sync with the decoder: the encoder's dictionary holds one more entry than the decoder's, because the decoder creates no entry for the first code after a clear while the encoder allocates on the first miss. So the widening condition is delayed by one entry: `nextCode > maxCode + 1`."

The `+ 1` is the whole fix. The dictionary-full path uses the plain comparison, and emits a clear code and resets state (`:152-159`). Both the code-size cap of 12 and the initial `codeSize = minCodeSize + 1` come from the same block (`:80-84`).

## The compressor moves bytes, it does not change format

`TexMipmapCompressor` rejects any request whose target format differs from the mipmap's current format — "Changing mipmap format is not yet supported" (`RePKG_Re.Application/Texture/Writer/TexMipmapCompressor.cs:17-18`) — and also refuses to compress a mipmap already marked as LZ4-compressed (`:15`). Its only real work is `LZ4Compress`, which encodes into a `MaximumOutputSize` buffer, trims it to the actual compressed size, and then sets `DecompressedBytesCount` to the original length, replaces `Bytes`, and flips `IsLZ4Compressed` (`:23-39`).

Two consequences follow. Callers that want a format change must do the encoding themselves — which is exactly what `DxtTexBuilder` does before calling the compressor, passing the block format itself as the target so the check is a no-op (`RePKG_Re.Application/Texture/DxtTexBuilder.cs:129-137`). And `LZ4Compress` can return a buffer *larger* than the input, which is why every caller compares lengths and reverts (`RePKG_Re.Application/Texture/DxtTexBuilder.cs:134-144`).

## Write-side self-check

`LoosePackageBuilder` records each row's position while writing the entry table, back-patches offset and length after the data is appended, then truncates the file to `dataStart + offset` and asserts that the resulting length still equals that value (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:130-174`; the check itself is `:171-174`). It also refuses to write an entry table whose data start exceeds `int32` addressing (`:139-141`) and refuses to build an empty plan (`:120-121`).

The read side has no counterpart. `PackageReader` trusts the declared name lengths, offsets and entry lengths, and `ReadBytes` returns a short array at end of stream without raising anything (`RePKG_Re.Application/Package/PackageReader.cs:36-61`). The invariant is therefore one-directional: it is proven only for files this repository wrote. For foreign or truncated packages, [Texture decoding](Texture-Decoding) lists the limits the TEX layer does enforce — image count, mipmap count, and payload length against both the 250 MB cap and the stream end.

## Related

- [Texture decoding](Texture-Decoding) — the read side, and the round-trip contract these writers must satisfy
- [TEX format](TEX-Format) — field-level byte layouts
- [Pack mode](Pack-Mode) — where `pack` chooses between the two TEX builders
- [MPKG round trip](MPKG-Round-Trip) — the materializer that consumes `Etc2Encoder`
- [Testing and known gaps](Testing-And-Known-Gaps) — round-trip coverage and the known gaps above
