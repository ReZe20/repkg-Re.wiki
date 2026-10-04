# Testing And Known Gaps

**English** | [简体中文](Testing-And-Known-Gaps-zh)

This page is an inventory of `RePKG_Re.Tests/`: what each file guards, how to read the pass/skip baseline when
the test corpus is not in the repository, how to build a valid fixture without any sample file, and how to
verify a `batch` run by hand. The second half is the register of fields and rules this codebase does not
understand, which is the part to read before trusting a round-trip result.

## Test project

Target framework `net10.0` only, `IsPackable=false`, `AllowUnsafeBlocks`
(`RePKG_Re.Tests/RePKG_Re.Tests.csproj:3-6`); dependencies are `Microsoft.NET.Test.Sdk` 17.12.0, `NUnit` 3.14.0
and `NUnit3TestAdapter` 4.6.0 (`RePKG_Re.Tests/RePKG_Re.Tests.csproj:10-12`); it references
`RePKG_Re.Application` and `RePKG_Re.Cli`, never `RePKG_Re.Core` directly
(`RePKG_Re.Tests/RePKG_Re.Tests.csproj:16-17`). It is the only project without a `<Version>` element.

There are 19 `.cs` files and 209 `[Test]` attributes; `[TestCase]` rows expand each method into more cases, so
the executed count is larger than 209. "21 files" is a figure that circulates in notes written against this
repository, and `RePKG_Re.Tests/BatchTests.cs:216` — "top-level keys plus 21 `options` keys" — is the likeliest source of it:
that is a key count inside one guard test, not a file count.

| File | Kind | What it pins |
| --- | --- | --- |
| `RePKG_Re.Tests/BatchTests.cs` | mixed | manifest parsing and every documented `options` key mapped exactly as the README table says (`RePKG_Re.Tests/BatchTests.cs:215-219`), per-wallpaper option and preset precedence (`:349-352`, `:448`, `:494`), unknown preset names rejected rather than read as unset (`:464-468`), case-insensitive keys (`:600`), the legacy `keepSubfolderStructure` alias (`:622-624`), end-to-end extract of several wallpapers, single-file input, mixed file+directory input, `--threads 1` equal to `--threads 8`, continuation after a corrupt package, spaces in paths, contiguous `pos` numbering (`:891-909`), the pack event stream (`:911-969`), and the gate's acquire/release/bypass behaviour (`:980-999`) |
| `RePKG_Re.Tests/CgroupLimitTests.cs` | unit | the cgroup decision table from temporary directories: v2 hard limit, v1 sentinel and `-1`, `max`, garbage content, missing files, `memory.high` winning when tighter, an over-limit container still reporting positive headroom, quota rounding up to at least one worker, and own-scope-before-root layer order (`RePKG_Re.Tests/CgroupLimitTests.cs:7-12`, methods at `:43-287`) |
| `RePKG_Re.Tests/DxtEncoderRoundtripTests.cs` | unit | block-level DXT1/3/5 bit layout: solid colours round-trip exactly, per-format PSNR on gradients, BC3 alpha within half a step, DXT1 translucent pixels pinned to index 3, and block counts for non-multiple-of-4 sizes; it claims self-consistency plus official semantics, not code-stream equality with third-party encoders (`RePKG_Re.Tests/DxtEncoderRoundtripTests.cs:9-18`) |
| `RePKG_Re.Tests/DxtTexBuilderTests.cs` | unit + integration | the three `pack --dxt` layers: the produced `.tex` reads back through `TexReader.Default` with a full mip chain, mip0 PSNR against the source, LZ4 paying off on flat content, the chain terminating at 4×4 for odd sizes, the refusal set (missing args, under 4×4, GIF/video flags, unreadable bytes), `ParseDxt` accept/reject, and that the default stays passthrough (`RePKG_Re.Tests/DxtTexBuilderTests.cs:17-26`) |
| `RePKG_Re.Tests/EffectImageDetectorTests.cs` | unit + integration | the transparent/black ratio judgement at thresholds 40 and 85, black-with-alpha counting as transparent rather than black, a noise image exiting early without skewing ratios, then `Extract.Action` output sets with the filter off, at 85 and at 75 (`RePKG_Re.Tests/EffectImageDetectorTests.cs:17-20`, `:42-131`, `:263-311`) |
| `RePKG_Re.Tests/Etc2EncoderTests.cs` | unit | ETC2 RGBA8 blocks against a local decoder that only understands the emitted subset, plus the independence anchor: golden bytes taken verbatim from a WE phone export with pixels from an external reference decoder (`RePKG_Re.Tests/Etc2EncoderTests.cs:7-15`), current error ceilings at `:121-138`, byte-count-is-1-per-pixel, and rejection of unaligned sizes |
| `RePKG_Re.Tests/GifExtensionTests.cs` | unit + integration | animated textures report `ImageGIF` rather than the previously wrong `.png` (`RePKG_Re.Tests/GifExtensionTests.cs:15-19`), a two-frame 4×4 RGBA8888 animation with `TexFlags.IsGif` (`:63-90`) produces a `.gif` whose content is a GIF, and the output-layer filter treats `.gif` as its own extension (`:251-265`) |
| `RePKG_Re.Tests/GifWriterTests.cs` | unit | two frames written by `GifWriter` round-trip with the right content and delays, and the output matches an ImageSharp GIF encode pixel for pixel on the same 4×4 source (`RePKG_Re.Tests/GifWriterTests.cs:18-66`, `:68-96`) |
| `RePKG_Re.Tests/LoosePackageTests.cs` | integration | project directory → `.pkg`: which entries belong in a real WE package (judged from a survey of 279 local packages), `project.json`/preview as loose siblings, an existing `.tex` preferred over re-encoding its source image, container byte shape read back through `PackageReader` — forward slashes, no duplicate names, cumulative offsets and the file-size invariant (`:119-127`), deterministic entry order, magic override, non-ASCII names (`RePKG_Re.Tests/LoosePackageTests.cs:17-23`) |
| `RePKG_Re.Tests/MpkgConverterTests.cs` | integration | `pkg` → `mpkg` end to end without a device: container write-back, audio handling, embedded loose manifest, materialised direct-colour RGBA8, the `TEXB0004` writer closing the loop (`RePKG_Re.Tests/MpkgConverterTests.cs:15-19`), the reduction divisor matching WE's formula across sizes (`:299`), DXT copy-vs-re-encode decisions, probe agreement with the converter on what actually shrank (`:698`), and that parallel output is byte-identical to serial (`:975`) |
| `RePKG_Re.Tests/OutputFilterTests.cs` | integration | `--output-ignoreexts` / `--output-onlyexts` act on files that would be written, after conversion, while `-i`/`-e` keep their pre-parse meaning; lazy and non-lazy agree, and lazy mode skips reading bytes for entries that cannot produce a kept file (`RePKG_Re.Tests/OutputFilterTests.cs:15-19`, `:114-147`) |
| `RePKG_Re.Tests/PathFilterTests.cs` | integration | `--onlypaths` / `--ignorepaths` prefix semantics including subfolders, the `materials/masks` vs `materials/masks_extra` boundary, backslash normalisation, trailing separators, and `--paths-depth` at 0/1/2 (`RePKG_Re.Tests/PathFilterTests.cs:15-18`, `:151-411`) |
| `RePKG_Re.Tests/PkgConverterTests.cs` | integration | `mpkg` → PC `.pkg`: magic swap with entries preserved in order, custom magic, materialise-then-dematerialise pixel survival, DXT copied byte for byte, unparseable `.tex` copied with a warning, `scene.json` reduction key cleared, restored or left untouched (`RePKG_Re.Tests/PkgConverterTests.cs:114-333`) |
| `RePKG_Re.Tests/PkgWriterTests.cs` | unit | the container's length fields: the name length is the UTF-8 byte count, table end plus summed data lengths equals file size (`RePKG_Re.Tests/PkgWriterTests.cs:91-119`), non-ASCII names round-trip, a name over the legacy 255 clamp still round-trips, and an over-long name or magic throws instead of misaligning the table (`:149-207`) |
| `RePKG_Re.Tests/ShaderCompatPatcherTests.cs` | unit + integration | one positive case per GLSL → GLSL ES rewrite rule, one negative case per context that must stay untouched, and three hard invariants — only `.0` is inserted, the rewrite is idempotent, line endings survive (`RePKG_Re.Tests/ShaderCompatPatcherTests.cs:11-15`, `:30`); one case runs the whole patcher over a real device-validated package and is skipped when that corpus file is absent (`:284-293`) |
| `RePKG_Re.Tests/SyntheticTexRoundtripTests.cs` | integration (self-contained) | textures generated by this repository's own writer and read back by its reader, asserting header, mip records, pixels, LZ4 and the GIF frame table; deliberately 16×16 so DXT takes the full-block path (`RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:11-22`); covers V1-V4, R8/RG88, GIF `TEXS0003`, passthrough PNG blobs, MP4 video, and the non-MP4 `TEXB0004` degradation to the V3 layout (`:148-371`) |
| `RePKG_Re.Tests/TexDecompressingTests.cs` | corpus | 17 named `.tex` fixtures across container versions V1-V4, asserting decoded bytes and, where declared, `IsGif` / `IsVideoTexture` flags (`RePKG_Re.Tests/TexDecompressingTests.cs:29-69`) |
| `RePKG_Re.Tests/TexWriterTests.cs` | corpus | the same 14 fixtures written by `TexWriter` and read back (`RePKG_Re.Tests/TexWriterTests.cs:36-52`) |
| `RePKG_Re.Tests/TestHelper.cs` | helper | resolves `BasePath` by walking up from the test binaries to the directory holding the `.csproj`, so corpus and gold directories are read from the project folder rather than `bin` (`RePKG_Re.Tests/TestHelper.cs:8-15`) |

## How to read the baseline

`RePKG_Re.Tests/TestTextures/`, `TestTexturesValidated/` and `Output/` are excluded from version control
(`.gitignore:12-14`), and `TestTextures/` holds third-party wallpaper material too large and too encumbered to
commit (`RePKG_Re.Tests/TexDecompressingTests.cs:83-84`, `.github/workflows/ci.yml:113`). The corpus-dependent
cases therefore do not fail on a clean clone: they are **skipped**.

The mechanism is `Assert.Ignore(...)` at the point where the fixture file is opened — not an `[Ignore]` or
`[Explicit]` attribute, so the case is discovered and executed and only then marked skipped, and dropping the
file in makes it live again without any code change
(`RePKG_Re.Tests/TexDecompressingTests.cs:81-90`, `RePKG_Re.Tests/ShaderCompatPatcherTests.cs:287-293`).
`SyntheticTexRoundtripTests` exists because of exactly this weakness: it notes that on a clean clone and in CI
32 such cases are green without having run anything, so it reproduces their structural assertions with
zero external input (`RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:11-18`).

Because the skip count depends on which corpora a machine happens to hold, this page gives no pass/skip
totals. Two dated records do, and they are records of one machine on one day rather than a specification:
`TASKLIST.md:6` (97 pass / 9 fail / 32 skip on a 4-core 8 GB Linux box before the port), `TASKLIST.md:32` and
`TASKLIST.md:51` (117 / 0 / 32), and `CHANGE_NOTE.md:4-5` (211 pass / 0 fail / 32 skip of 243 total, against a
baseline of 161, with all 32 skips attributed to the absent `.tex` corpus). Treat a differing number as a
different corpus, not as a regression. If you want the corpus-dependent cases to run, place `.tex` files under
`RePKG_Re.Tests/TestTextures/` named after the `[TestCase]` strings.

## Building a fixture without any sample file

The whole suite avoids external inputs except where it deliberately does not. The pieces worth copying:

* **A minimal legal TEX.** `RePKG_Re.Tests/BatchTests.cs:52-101` builds a 2×2 RGBA8888 texture as an object
  graph and serialises it with `TexWriter.Default` (`RePKG_Re.Application/Texture/Writer/TexWriter.cs:24-35`).
  `RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:21-22` uses 16×16 instead, explicitly so DXT decodes over whole 4×4 blocks
  (`RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:17`).
* **The magic strings are load-bearing.** `TEXV0005` and `TEXI0001` are compared on both sides
  (`RePKG_Re.Application/Texture/TexReader.cs:42-50`, `RePKG_Re.Application/Texture/Writer/TexWriter.cs:42-46`);
  the image container magic (`TEXB0002`) and frame container magic (`TEXS0001`) appear in the fixture at
  `RePKG_Re.Tests/BatchTests.cs:71` and `:92`.
* **`TexHeader.Flags` is the `TexFlags` enum, not an int** (`RePKG_Re.Core/Texture/TexHeader.cs:6`). Writing
  `Flags = (int)TexFlags.None` is a compile error (CS0266); the int conversion belongs to the serialisation
  boundary only (`RePKG_Re.Application/Texture/Writer/TexHeaderWriter.cs:15`,
  `RePKG_Re.Application/Texture/TexHeaderReader.cs:17`). A bare `Flags = 0` compiles, which is what the
  fixtures use (`RePKG_Re.Tests/BatchTests.cs:62`).
* **`TexWriter` emits the frame container only when `IsGif` is set**
  (`RePKG_Re.Application/Texture/Writer/TexWriter.cs:54-55`), and the reader only reads it under the same
  condition (`RePKG_Re.Application/Texture/TexReader.cs:55-56`). A fixture that fills `FrameInfoContainer` but
  leaves the flag off round-trips into a texture with no frames, which is correct behaviour and not a bug — set
  `TexFlags.IsGif` when frames matter (`RePKG_Re.Tests/GifExtensionTests.cs:81`).
* **A legal package needs no magic check.** `WritePkg` in `RePKG_Re.Tests/BatchTests.cs:41-50` builds a
  `Package` with `Magic = "PKGV0005"` and hands the bytes to `PackageWriter`, which computes every offset
  itself and refuses an empty entry list (`RePKG_Re.Application/Package/PackageWriter.cs:16-17`, `:43-49`).
* **Assert output lists in Ordinal order.** The helpers normalise paths to forward slashes and sort with
  `StringComparer.Ordinal` before comparing (`RePKG_Re.Tests/BatchTests.cs:173-179`,
  `RePKG_Re.Tests/OutputFilterTests.cs:125-128`), and the assertion is order-sensitive: a converted image and
  its raw source come out as `tex/scene.png`, `tex/scene.tex`, `tex/scene.tex-json`
  (`RePKG_Re.Tests/OutputFilterTests.cs:139-146`), i.e. `.png` before `.tex`, which only holds under an
  ordinal comparison.
* **Temp directories.** Fixtures use `Path.GetTempPath()` plus a GUID and delete recursively in `TearDown`
  (`RePKG_Re.Tests/BatchTests.cs:26-37`, `RePKG_Re.Tests/MpkgConverterTests.cs:23-31`), so a run never depends
  on a working directory.

## Verifying a batch run by hand

The smallest manifest that does something is the one CI itself uses, with an input that does not exist
(`.github/workflows/ci.yml:94-95`); for real work use the documented shape
(`README.md:333-341`):

```
{"wallpapers":[{"id":"0","input":"C:/path/to/wallpaper_dir","output":"C:/path/to/out/wallpaper_0"}],
 "options":{"overwrite":true}}
```

`input` accepts both shapes: a path that exists as a file and ends in `.pkg` or `.mpkg` extracts that file
alone, anything else is treated as a directory and searched recursively for both extensions
(`RePKG_Re.Cli/Command/Batch.cs:163-207`). A directory with no packages, a package that fails to parse, and a
package with no extractable entries each produce an `error` plus a `wallpaper done` and let the rest of the
batch continue (`RePKG_Re.Cli/Command/Batch.cs:186-233`).

Four things to check in the output:

1. `pos` runs 1..N without gaps for each `id` — it is incremented per entry and every entry emits an event,
   which the suite asserts explicitly (`RePKG_Re.Cli/Command/Batch.cs:251-260`,
   `RePKG_Re.Tests/BatchTests.cs:891-909`).
2. Every wallpaper that got a `start` also gets a `done`, including the ones that only produced errors
   (`RePKG_Re.Cli/Command/Batch.cs:328-336`); a missing `done` means the caller's queue stalls.
3. The output tree is complete: converted images, raw `.tex`, `.tex-json`, and nothing extra when a filter was
   passed (`RePKG_Re.Tests/OutputFilterTests.cs:134-147`).
4. The run ends with `{"type":"batch","action":"done"}` (`RePKG_Re.Cli/Command/Batch.cs:63`, `:95`) and exit
   code 0; only a missing or invalid manifest exits 1 (`README.md:98-100`).

The single `* gate: …` line on stderr tells you the memory and thread numbers the run chose
(`RePKG_Re.Cli/Command/Batch.cs:49-53`); see [Memory And Threading](Memory-And-Threading).

### Testing an executable from git-bash

Write test inputs and outputs to paths a Windows process can see. Under MSYS/git-bash, a path such as
`/tmp/manifest.json` is not a path the tool understands: the shell may translate an argument that looks like a
POSIX path, but a path written *inside* the manifest is passed to the process verbatim, and there it resolves
against the current drive, so the run reports the input as missing
(`RePKG_Re.Cli/Command/ExtractContext.cs:117` for `extract`, `RePKG_Re.Cli/Command/Batch.cs:186` for `batch`).
The repository's own practice avoids the class of problem: the CI probes put the manifest in the checkout and
point at `./no-such.pkg` (`.github/workflows/ci.yml:94-95`), and the tests build everything under
`Path.GetTempPath()` (`RePKG_Re.Tests/BatchTests.cs:29`). The MSYS path-translation behaviour itself is not
documented anywhere in this repository, so treat this as an operational note rather than a code fact.

## Unknown fields and unresolved rules

| Item | Where | Status | Impact if wrong |
| --- | --- | --- | --- |
| `TexHeader.UnkInt0` | `RePKG_Re.Core/Texture/TexHeader.cs:11`, read at `RePKG_Re.Application/Texture/TexHeaderReader.cs:22`, written at `RePKG_Re.Application/Texture/Writer/TexHeaderWriter.cs:20` | No interpretation anywhere. The only observation is that real samples hold values that look like packed average colours (`0xFF5E98CE`-shaped) but neither byte order nor algorithm was recovered (`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:31-33`) | Preserved verbatim on the round-trip paths that keep the header (`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:149`, `RePKG_Re.Application/Package/PcPackageConverter.cs:293`); written as 0 for textures created here (`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:99`, `RePKG_Re.Application/Texture/DxtTexBuilder.cs:79`) |
| `TexFlags` bits 8, 16, 64, 128 | `RePKG_Re.Core/Texture/Enums/TexFlags.cs:12-17`, commented "Placeholders" | Names `Unk3`, `Unk4`, `Unk6`, `Unk7`; meaning unknown, and this tool never tests or sets them | A texture carrying one of these bits keeps it through the header round-trip but nothing explains or validates the combination |
| `ReadMipmapV4`'s `param1..param3` and `conditionJson` | `RePKG_Re.Application/Texture/TexImageReader.cs:81-112`, `FIXME` at `:83-86` | Explicitly unconfirmed — the source guesses they are editor-display values. They are nevertheless pinned: anything other than 1, 2, 1 throws `UnsafeTexException` (`:88-103`) | A V4 texture using another combination fails to parse rather than being skipped, and `conditionJson` is read as a NUL-terminated string with no length cap (`:97`), so a wrong guess about that field misaligns the rest of the record |
| Mip level count and size rounding | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:24-30` | Unsolved. Real packages carry chains of 1, 3, 4, 5 and 9 levels with no recoverable rule, and 272 of 1348 sampled entries pad `TextureWidth/Height` in a way that is neither 4-alignment nor power-of-two (e.g. 180 → 192) | This tool emits a single level and the actual texture size, justified by 70 observed single-level passthrough entries. A wrong chain shows up only at distance, not in the editor |
| PKG magic is never validated | `RePKG_Re.Application/Package/PackageReader.cs:13-34` stores the string without comparing it; `RePKG_Re.Cli/Command/ExtractContext.cs:251-275` skips it outright, and its comment even names the wrong example value (`:254`) | The only magic comparisons in shipping code are TEX container magics, on both sides (`RePKG_Re.Application/Texture/TexReader.cs:42-50`, `RePKG_Re.Application/Texture/Writer/TexWriter.cs:42-46`) | Any file is accepted as a package, so a wrong input yields garbage entry names or a parse error rather than "not a PKG"; `pack --magic` can also write a value WE may reject (`RePKG_Re.Cli/Cli/CliBuilder.cs:50`) |
| `entryCount` has no upper bound | `RePKG_Re.Application/Package/PackageReader.cs:36-52`, `RePKG_Re.Cli/Command/ExtractContext.cs:259-260` | The count is a signed int read straight into a loop bound | A hostile or corrupt header drives an unbounded loop; `BinaryReader.ReadBytes` past end-of-stream returns short arrays silently, so garbage entries can be produced instead of an exception. Per-entry name length is capped at 1024 bytes on the `PackageReader` path (`RePKG_Re.Application/Constants.cs:10-12`, `RePKG_Re.Application/Extensions.cs:46-47`) but **not** on the batch parser path, which reads `pathLen` without a limit (`RePKG_Re.Cli/Command/ExtractContext.cs:262-263`) |
| "table size + Σ entry lengths == file size" | asserted only over packages this tool wrote: `RePKG_Re.Tests/LoosePackageTests.cs:119-127`, `RePKG_Re.Tests/PkgWriterTests.cs:118` | Nothing checks the invariant when reading a foreign package; `HeaderSize` is simply derived from the stream position (`RePKG_Re.Application/Package/PackageReader.cs:25-26`) | A package with trailing bytes or a short body is read without complaint, and entries then silently overlap the wrong offsets |
| Entry name length was written as a character count | `RePKG_Re.Application/Extensions.cs:54-63` | **Fixed.** The length prefix is `Encoding.UTF8.GetByteCount`, with the reason spelled out at `:59-60`, and `RePKG_Re.Tests/PkgWriterTests.cs:91-119` reads the raw bytes to prove it; `CHANGELOG.md:57-58` records the fix together with the read limit moving from 255 to 1024. Note the read path still decodes character by character (`RePKG_Re.Application/Extensions.cs:10-24`) | Historical: an ASCII-only name hides the old bug, so packages written by an affected build with non-ASCII names are the ones to distrust |
| ETC2 encoder emits no flip / T / H / Planar | `RePKG_Re.Application/Texture/Etc2Encoder.cs:21-24`, `:254` | Deliberate: the bit layout was only measured for `flip=0`, and WE's own blocks use `flip=1` in 191 of a million | Smooth gradients are capped at a maximum channel error of 17, which the test suite pins as a ceiling with the reason (`RePKG_Re.Tests/Etc2EncoderTests.cs:124-137`). ETC2 output also cannot be read back here: there is no ETC2 decoder, only DXT cases in the switch (`RePKG_Re.Core/Texture/Enums/MipmapFormat.cs:42-46`, `RePKG_Re.Application/Texture/TexMipmapDecompressor.cs:23-37`) |
| GIF quantisation | `RePKG_Re.Application/Texture/GifWriter.cs:192-210`, `:223-243` | Per-frame octree quantisation to 256 colours; the logical screen declares no global colour table (`:198`), and there is no dithering step anywhere in the repository — the string `Dither` does not occur in any source file | Each frame carries its own local palette, so nothing is reused across frames and palette changes between frames are the encoder's only tool; banding on gradients is expected. Transparency is a single index chosen from the first pixel found with `A < 128` (`:224-243`), so partially transparent pixels quantise to whatever palette entry they land on |
| `info` on a missing path | `RePKG_Re.Cli/Command/Info.cs:81-84` | The stale record `TASKLIST.md:48` ("echoes the cwd-joined path and prints Done, not fixed") no longer matches the code: the current implementation echoes the absolute path on stderr and returns 1 | Documentation drift only — treat `TASKLIST.md` known-issues as a snapshot, not a state |

## Two documentation-versus-reality points checked

* **`--version`.** `README.md:41` claims it prints the version *and the source commit it was built from*. No
  code in this repository implements a `--version` handler: the root command is built without one
  (`RePKG_Re.Cli/Cli/CliBuilder.cs:19-29`) and parsing is delegated straight to System.CommandLine
  (`RePKG_Re.Cli/RepkgCli.cs:31-34`), so the option and its text come from the library default and the
  SDK-generated `AssemblyInformationalVersionAttribute`. Nothing in the project files sets
  `IncludeSourceRevisionInInformationalVersion` or `SourceRevisionId`, so the commit-hash half of that claim
  rests on SDK default behaviour and is **not verifiable from committed sources here**: the only in-repo traces
  are generated attributes under gitignored `obj/` directories and `TASKLIST.md:22` / `TASKLIST.md:42`, which
  record `--version` exiting 0 but not what it printed.
* **`--threads 0`.** Both READMEs state the real precedence — `--threads` wins, `0` defers to
  `manifest.threads`, and a second `0` falls back to the physical core count
  (`README.md:95-97`, `README.zh-CN.md:78`) — and that matches `RePKG_Re.Cli/Command/Batch.cs:39-47`. The
  deviation here is historical and lives in the `--help` text, whose fix is recorded in the comment at
  `RePKG_Re.Cli/Cli/CliBuilder.cs:252-255`: it used to say "0 = CPU core count". Two residual wording
  problems remain, both minor: `RePKG_Re.Cli/Command/BatchManifest.cs:18` still says "0 = CPU 核心数" for the
  manifest key, and no document mentions that a negative `--threads` is treated as `0`
  (`RePKG_Re.Cli/Command/Batch.cs:41`) while a negative manifest value exits 1
  (`RePKG_Re.Cli/Command/BatchManifest.cs:198-202`).

## Related

* [Home](Home) — repository overview
* [Build, CI and release](Build-CI-And-Release) — how the test job is invoked, and what CI asserts
* [TEX format](TEX-Format) — the byte layout these fixtures construct
* [PKG format](PKG-Format) — the container invariants asserted on write
