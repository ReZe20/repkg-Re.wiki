# MPKG Round Trip

**English** | [简体中文](MPKG-Round-Trip-zh)

This page pins the `mode: mpkg` (PC → mobile), `mode: pkg` (mobile → PC) and `mode: inspect` behaviour contracts from the README onto the implementation: which expression is the predicate, where each report string is produced, and which omissions are deliberate. The README states the contract; this page states the code that satisfies it, and the places where the two do not match (see [Divergences from the README](#divergences-from-the-readme)).

Measured numbers quoted here come from the README or from source comments and are **not re-measured by this page**.

## Container write-back

Both directions rebuild the entry table from scratch. They never copy the source table bytes, because the entry count and the entry names both change (audio dropped, loose `project.json` / `preview.gif` appended).

| Thing | Where |
| --- | --- |
| Mobile magic literal `PKGM0019` | `RePKG_Re.Application/Package/MobilePackageConverter.cs:14` |
| PC magic literal `PKGV0018` | `RePKG_Re.Application/Package/PcPackageConverter.cs:21` |
| Manifest defaults for the same two literals | `RePKG_Re.Cli/Command/BatchManifest.cs:325`, `:352`, `:367` |
| Layout written: `[int32 8][magic][int32 entry count]` then per entry `[int32 name length][UTF-8 name][int32 offset][int32 length]` | `RePKG_Re.Application/Package/MobilePackageConverter.cs:181-195` |

The README's claim "one pass, offsets patched afterwards, nothing is ever buffered as a whole package" holds in the code. The writer emits the entire table up front with a zero placeholder for offset and length, recording each row's field position as it goes (`RePKG_Re.Application/Package/MobilePackageConverter.cs:416-439`). Each entry is then written at `dataStart + runningOffset`, and only that one row's offset and length are patched (`:441-459`). `Finish()` truncates to the running total and asserts `file size == table tail + Σ entry lengths` (`:461-484`). The serial path uses the same writer, so table layout has exactly one implementation (`:249-263`); `PcPackageConverter` mirrors it inline (`RePKG_Re.Application/Package/PcPackageConverter.cs:109-129`).

Offsets are relative to the **data area start of the output table**, while reads use the **data area start of the input table**. Those two are different byte counts, and the code keeps them in separate fields on purpose (`RePKG_Re.Application/Package/MobilePackageConverter.cs:350-354`).

## What counts as a passthrough blob

The forward trip materializes only one shape, and the predicate is a four-step ordered test on the header and the container header — no payload bytes are read to answer it (`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:313-320`):

| Order | Test | Kind |
| --- | --- | --- |
| 1 | `tex.IsVideoTexture` | `Video` — payload is an embedded mp4 |
| 2 | container null or `Images.Count == 0` | `NoImages` |
| 3 | `container.ImageFormat != FIF_UNKNOWN` | `Passthrough` |
| 4 | header format is DXT5/DXT3/DXT1 (`:408-409`) | `DxtBlock`, else `RawPixels` |

Order is load-bearing: when the container declares a known image format, the reader takes that path regardless of what the header format says, so step 3 must beat step 4 (documented at `:309-312`). "Passthrough" therefore means *the payload is a PNG/JPEG blob*, i.e. the pixels are not stored as pixels. Materialization decodes it and writes `TEXB0004` + `ImageContainerVersion = Version3` + `imageFormat = FIF_UNKNOWN` + header `RGBA8888` (`:151-157`, `:275`).

Whether pixels get read at all is `NeedsPixels` = `Passthrough || WantsDxReencode` (`:326-327`), and the reduction predicate the probe replays is `WouldReduce` = `Reduction > 1 && NeedsPixels` (`:119`). `Classify` has three call sites and no rival definition: the materializer's early-out (`:132`, through `NeedsPixels`), its copy-reason text (`:341`), and the probe (`RePKG_Re.Application/Package/MobilePackageProbe.cs:173`).

Why the phone renders a passthrough blob as garbage: a mobile reader takes `format == RGBA8` to mean "the payload is `width*height*4` raw bytes", so encoded bytes are consumed as pixels. This is an assertion in a source comment backed by 17/17 byte-identical comparisons against a real Wallpaper Engine mobile export (`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:63-72`); this page did not re-run that comparison. The code never re-derives the rule — it only relies on it and checks the `w*h*4` relation where it takes over a decoded buffer, on the DXT path (`:189`) and before reverse re-encoding (`RePKG_Re.Application/Package/PcPackageConverter.cs:261-265`).

## The per-entry trichotomy

Per entry exactly one outcome results — materialize, verbatim copy, or shader rewrite — from this ordered dispatch (`RePKG_Re.Application/Package/MobilePackageConverter.cs:356-398`):

| Branch | Condition | Outcome |
| --- | --- | --- |
| Scene file | entry's base name is `scene.json`, first occurrence only (`:312-317`) | `texturereduction` key written or left alone |
| Shader | `ShaderCompat` on and path ends `.frag`/`.vert` (`:315`; `RePKG_Re.Application/Package/ShaderCompatPatcher.cs:78-83`) | insert-only `.0` rewrite |
| Non-`.tex` | everything else | byte-for-byte copy |
| `.tex`, dematerialize off | `Dematerialize == false` | byte-for-byte copy, counted separately |
| `.tex`, on | materializer decides | materialized, or copied, or refused-then-copied |

So "copied verbatim" covers DXT1/3/5 with their whole mip chains, R8/RG88 masks, video textures, models, JSON — and textures whose TEX header cannot be parsed at all, which are copied with a reason recorded (`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:135-138`, `:339-348`). A refusal above the mip byte cap is written as the original bytes plus an error-level report (`RePKG_Re.Application/Package/MobilePackageConverter.cs:390-393`).

Note one asymmetry: the reason string attached to a *copy* is never published. `MaterializeResult.Reason` is read only in the `Refused` branch (`RePKG_Re.Application/Package/MobilePackageConverter.cs:391`); the `default:` branch increments the copy counter and discards it (`:395-397`). This is the mechanical form of the silence that `mode: inspect` exists to break.

## Tier switches

| Switch | Effect | Predicate |
| --- | --- | --- |
| `mpkgReduction` | resize divisor; only materialized entries are resized | `RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:208-209`; size formula `:396-401` (integer divide, then pad up to a multiple of 4) |
| `mpkgEtc2` | emit resized pixels as ETC2 RGBA8 (`format=5`) | `:228-233`; requires `Reduction > 1` — enforced at manifest level (`RePKG_Re.Cli/Command/BatchManifest.cs:331-335`) and again in the shared configure step (`RePKG_Re.Application/Package/MobilePackageConverter.cs:501`) |
| `mpkgShrinkDx` | decode-and-resize DXT payloads | `RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:336-337` — `Reduction > 1 && DXT && (EncodeEtc2 || ShrinkDx)` |
| `mpkgNoDematerialize` | copies every `.tex` | `RePKG_Re.Application/Package/MobilePackageConverter.cs:371-376` |

`mpkgReduction < 1` is a manifest error, never a silent normalization (`RePKG_Re.Cli/Command/BatchManifest.cs:305-307`). `mpkgShrinkDx` deliberately gets no cross-check against `mpkgReduction` because it is already inert below 1 (`:337-342`), and `preset` names only fill keys you did not write, with precedence explicit > per-entry preset > global (`:289-301`, `:417-431`).

`mpkgNoDematerialize` is the **parent** of the other three, not a fourth peer: during manifest parsing all three are normalised to `1` / `false` / `false`, so a manifest can no longer express "4x + fmt5 + copy" (`RePKG_Re.Cli/Command/BatchManifest.cs:316-321`). `noLz4` is left untouched in the same block because it changes no output bytes and appears in no reading (`:313-315`). Because callers that build `MobilePackageOptions` directly bypass that derivation, the converter keeps two backstops: an error-level warning when dematerialize is off and a reduction was asked for (`RePKG_Re.Application/Package/MobilePackageConverter.cs:478-481`), and the `texturereduction` key omitted (`:356-359`).

The counter-intuitive result about DXT is real and is a consequence of `:336-337`, not of a bug: DXT costs fewer bytes than RGBA8, so shrinking a DXT texture *without* ETC2 replaces a compressed payload with a bigger raw one. `mpkgShrinkDx` on a DXT1 wallpaper at `mpkgReduction: 2` can therefore enlarge the package. The code counts this path separately as `DXT重缩 N` per package (`RePKG_Re.Cli/Command/MpkgRunner.cs:365`), and reports it even when the switch is merely on with a zero count (`:363-365`).

## Output naming and loose files

`mode: mpkg` writes `<output>/<stem>.mpkg`, and `mode: pkg` writes the same stem with `.pkg` (`RePKG_Re.Cli/Command/MpkgRunner.cs:164-165`; `RePKG_Re.Cli/Command/PkgRunner.cs:107`). The stem is `outputName` when the job carries it, sanitised against a fixed cross-platform invalid-character set rather than the platform-dependent one, so the same title yields the same filename on any host; an empty result after sanitising falls back to the source stem (`RePKG_Re.Cli/Command/MpkgRunner.cs:418-440`). With several packages behind one wallpaper the source stem is used per package, because a shared `outputName` would collapse them all into one file.

An existing target is skipped, not overwritten, unless `overwrite` is set (`RePKG_Re.Cli/Command/MpkgRunner.cs:169-176`, `RePKG_Re.Cli/Command/PkgRunner.cs:109-117`). Skipping still emits the wallpaper's entry events so the front end's progress denominator stays honest.

Loose `project.json` and the preview join the output only when the input package does not already carry an entry of that name — the plan keeps a name set and the add is a no-op on collision (`RePKG_Re.Application/Package/MobilePackageConverter.cs:505-516`, mirrored at `RePKG_Re.Application/Package/PcPackageConverter.cs:166-177`).

## The readout

Both directions print one human-readable line per package on stdout with a `* ` prefix, which the front end deliberately does not parse as an event (`RePKG_Re.Cli/Command/MpkgRunner.cs:378-381`, `RePKG_Re.Cli/Command/PkgRunner.cs:137-140`). The mpkg line carries `物化 N 搬运 N 丢弃 N` plus, when reduction is on, `缩小 N(÷N) 场景键 已写|未写`, `fmt5 N`, `DXT重缩 N`, `帧表 N`, then the always-present `着色器改写 N条/M处`. Two readings exist purely to keep "0" from being ambiguous: `物化关 N条照搬` distinguishes "nothing here could be materialized" from "you switched it off" (`RePKG_Re.Cli/Command/MpkgRunner.cs:369-370`), and the shader count is printed even at zero.

Per-entry detail lines (which shaders were rewritten, which materialization was refused) are ordered by entry index rather than by completion, because under parallelism "whoever finished first speaks first" would make every run's detail order different, and those lines are the only evidence for whether a given entry was touched (`RePKG_Re.Application/Package/MobilePackageConverter.cs:148-178`).

## Where byte-identity ends

Exactly one resample call site exists in the production tree: `KnownResamplers.Lanczos3` at `RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:447`, reached only when the target size differs from the source size (`:218-223`). The default `mpkgReduction = 1` resizes nothing, so a default run has no exposure at all.

ImageSharp ships a separate implementation per CPU feature set, so the tap weights are float sums taken in a different order, and a few pixel components land on the other side of a rounding tie. The measured figures in the README — 5 of 126 entries differing, every differing byte exactly ±1, container and entry table untouched — come from that measurement, not from this page. The three build flavours (JIT, NativeAOT, JIT with `DOTNET_EnableHWIntrinsic=0`) are mutually different and none is canonical.

**Operable conclusion:** compare artifacts byte for byte only within one build flavor. Across flavors or machines, compare entry tables, sizes and formats, never hashes. A hash mismatch across flavors is not a defect and must not be triaged as one. The resample call is format-agnostic (`:438-453`), so the exposure is not limited to DXT sources, and it does not implicate the decoders.

## Shader compatibility rewrite

Mobile GLSL has no implicit int→float, so an unpatched shader fails to compile and its material falls back to the base texture — a white rectangle on screen.

The implementation is a lexer over a line-oriented rebuild, in two passes. Pass one builds a symbol table of declared types and function signatures by scanning declarations and definitions line by line (`RePKG_Re.Application/Package/ShaderCompatPatcher.cs:110-138`). Pass two splits the source on `'\n'`, rewrites each line, and re-appends the newline (`:85-107`). A number is only touched when it is a bare decimal integer run not preceded by a word character or `.`, not followed by a word character, and not already a float (`:162-198`); the rewrite is the single append `sb.Append(code, i, j - i).Append(".0")` (`:202`).

"Insert-only" is enforced, not merely intended: the caller recomputes the UTF-8 bytes and rejects the whole entry unless `patched.Length - original.Length == 2 × literals` (`RePKG_Re.Application/Package/MobilePackageConverter.cs:536-543`). Contexts deliberately left alone are array subscripts, constructor and cast arguments, `for (int…` initializers, int-typed declarations and assignments, JSON `"key":` values, lines starting with `#`, and `//` comment tails (`RePKG_Re.Application/Package/ShaderCompatPatcher.cs:212-225`, `:146-156`). When a line is not changed, the original line object is returned untouched (`:209`), which is what preserves `\r`.

The human-readable per-package string `着色器改写 N条/M处` is produced by the CLI, not the converter: `RePKG_Re.Cli/Command/MpkgRunner.cs:374-376`, with `着色器改写 关` when the switch is off. It is printed unconditionally, including a zero count, because "0 rewritten" is itself a reading (`:372-373`). Per-entry detail lines `{name} {lines} 行/{literals} 处` come from `RePKG_Re.Application/Package/MobilePackageConverter.cs:546`.

The reverse trip does **not** undo this. The forward rewrite only ever inserts `.0`, and a PC GLSL source may legitimately contain the same `1.0` literals, so an appended `.0` is indistinguishable from a native one — there is no information to recover, and stripping it would risk breaking code that was always valid. PC drivers accept `1.0`. This is a decision, not a gap.

## scene.json, audio, and the temp workspace

`texturereduction` is written into the top-level `general` block by a hand-written bracket scanner, never by re-serializing the document: `RePKG_Re.Application/Package/SceneJsonPatcher.cs:7-16` states the reason (a round-trip through `System.Text.Json` rewrites float literals, drops `\r\n` and tab indentation, and may reorder keys). Insertion is a single splice, alphabetically placed, reusing the neighbour's indent and line break (`:49-63`). Removal is the exact inverse and refuses when the key is the block's only member (`:101-126`). Forward path calls it from `RePKG_Re.Application/Package/MobilePackageConverter.cs:554-575`; reverse from `RePKG_Re.Application/Package/PcPackageConverter.cs:208-221`, gated by `keepReductionKey` → `ClearTextureReduction` (`RePKG_Re.Cli/Command/BatchManifest.cs:354`).

Audio: `DropAudio` defaults to true and drops any entry ending `.mp3` during planning (`RePKG_Re.Application/Package/MobilePackageConverter.cs:17`, `:299-304`); `keepAudio` inverts it (`RePKG_Re.Cli/Command/BatchManifest.cs:326`). The reverse trip has no audio key, and cannot recover bytes that were never written.

`MpkgTempWorkspace` exists only for the parallel path. It is a `%TEMP%\repkg-spill-<pid>-<guid>` directory (`RePKG_Re.Application/Package/MpkgTempWorkspace.cs:25-36`); an entry larger than `SpillThresholdBytes` (1 MiB, `RePKG_Re.Application/Package/MobilePackageConverter.cs:202`) is written there and re-streamed by the commit thread in 1 MiB blocks (`:124-146`), so residency is bounded by worker count rather than by package size. The serial path passes `int.MaxValue` as the threshold and spills nothing (`:259`). Reclaim has three routes and all three are needed: per-entry delete on commit (`MpkgTempWorkspace.cs:148-165`), whole-job sweep on failure or abort (`RePKG_Re.Application/Package/MobilePackagePipeline.cs:292-305`), and directory delete on `ProcessExit`, which is what covers a cancel that goes through `Environment.Exit` and therefore skips `using` disposal (`MpkgTempWorkspace.cs:32-38`). Only a killed process leaves a residue directory, and it stays inside `%TEMP%`.

## Concurrency shape

`mode: mpkg` puts parallelism on entries, not wallpapers: a global entry queue, up to 16 producer workers (`RePKG_Re.Cli/Command/MpkgRunner.cs:33`, `:52`), and one commit thread per package (`RePKG_Re.Application/Package/MobilePackagePipeline.cs:243-250`). The wallpaper loop is serial and only reads tables and builds plans (`RePKG_Re.Cli/Command/MpkgRunner.cs:61-64`, `:14-16`). `mode: pkg` is the opposite shape — wallpaper-level `Parallel.ForEach` capped at 2 (`RePKG_Re.Cli/Command/PkgRunner.cs:21`, `:32`, `:38-39`), each wallpaper converting its packages one at a time.

Inside the mpkg pipeline, three gates bound the work: per-package in-flight window (default = worker count), active package count (default = max(2, workers/2)), and worker count (`RePKG_Re.Application/Package/MobilePackagePipeline.cs:108-117`). Feeding round-robins across active packages specifically so that more than one output file is open at a time (`:172-209`).

## The reverse trip

The reverse predicate is deliberately narrower than the forward one, and matches only shapes the forward path can definitely have produced: not a video texture, container magic `TEXB0004`, `imageFormat == FIF_UNKNOWN`, header `RGBA8888`, exactly one image, exactly one mip (`RePKG_Re.Application/Package/PcPackageConverter.cs:339-349`). Raw PC pixels live in `TEXB0001/2/3`, so they cannot collide (`:50-58`). A hit is re-encoded losslessly to PNG and rewritten as `TEXB0004` + `imageFormat = FIF_PNG` (`:278-302`). ETC2, DXT, R8/RG88 and multi-frame materialized outputs do not satisfy it and are copied — the tool has no ETC2 decoder and does not guess. Every parse or encode failure returns "leave it alone" plus a warning (`:227-276`), and warnings surface as `error` events (`RePKG_Re.Cli/Command/PkgRunner.cs:142-143`). Pixel bytes survive exactly; the PNG container bytes do not, because the originals were discarded going forward.

A Wallpaper Engine phone export, as opposed to one produced by this tool, usually stores DXT or already-encoded textures; for those the reverse trip is a container swap only.

## The inspect probe

`mode: mpkg` does not say why a `.tex` was copied. A wallpaper whose textures are all DXT5 comes out the same size at `1x` and at `4x`, and the only reading is `缩小 0` — which cannot distinguish "nothing here can shrink" from "the switch that would shrink it is off". The probe exists to answer that before the batch runs.

It replays the converter's own tier derivation and predicate rather than a second copy of it: a fresh materializer is configured through `MobilePackageConverter.Configure`, the same method the converter uses (`RePKG_Re.Application/Package/MobilePackageProbe.cs:120-121`, `RePKG_Re.Application/Package/MobilePackageConverter.cs:497-503`), and each `.tex` is classified and tested with `WouldReduce` (`RePKG_Re.Application/Package/MobilePackageProbe.cs:173-189`). A probe that disagreed with the converter about what a tier means would be worse than no probe.

It is read-only in a strong sense: the entry table is read with `ReadEntryBytes = false` (`:106-112`), TEX structure is read with `readPixels: false` (`:163`), and no output stream is ever opened. `wallpapers[].output` is therefore not required (`RePKG_Re.Cli/Command/BatchManifest.cs:212-215`), while the tier keys go through the same validation as `mode: mpkg` (`:225-227`). One event per package, emitted at `RePKG_Re.Cli/Command/InspectRunner.cs:89-115`: `id`, `type`, `file`, `entries`, `bytes`, `tex`, `texBytes`, `passthrough`, `dxt`, `dxtBytes`, `raw`, `mask`, `video`, `noimages`, `unreadable`, `audio`, `audioBytes`, `scene`, `reduction`, `etc2`, `shrinkDx`, `dematerialize`, `wouldReduce`, `largestTex`, `failed` — 25 fields.

The classification identity is `passthrough + dxt + raw + mask + video + noimages + unreadable == tex`. It holds because every `.tex` increments `tex` first (`RePKG_Re.Application/Package/MobilePackageProbe.cs:151-156`) and then lands in exactly one bucket, including the unparseable ones, which return before the switch (`:165-171`). `mask` versus `raw` is split on `R8`/`RG88` (`:182-186`). `wouldReduce` is forced to 0 whenever dematerialize is off, because that is what the package will actually show (`:145-146`).

## Divergences from the README

| # | README says | Code does | Where |
| --- | --- | --- | --- |
| 1 | `mode: mpkg` "runs one package at a time and caps wallpaper concurrency at 2" | mpkg has no wallpaper concurrency cap at all: the wallpaper loop is serial registration, producers are entry-level (up to 16), and several packages are open and writing simultaneously by design | `RePKG_Re.Cli/Command/MpkgRunner.cs:61-64`; `RePKG_Re.Application/Package/MobilePackagePipeline.cs:115-116`, `:177-181`. The `MaxWallpaperConcurrency = 2` constant belongs to `PkgRunner.cs:21` |
| 2 | Shader rewrite deliberately leaves comments alone (source-comment claim; README only claims insert-only) | Only `//` tails and lines starting with `#` are skipped. There is no `/* */` block-comment handling and no string-literal handling anywhere in the patcher | `RePKG_Re.Application/Package/ShaderCompatPatcher.cs:152`, `:154-156`; contrast `:10-14` |
| 3 | Reverse keeps `project.json` / the preview "as already inside the package"; the forward paragraph says "the preview image" is embedded from next to the input | Forward resolves the preview through `project.json`'s `preview` field before falling back to `preview.gif`; reverse looks for `preview.gif` only, so a loose `preview.jpg` beside an `.mpkg` is not embedded | `RePKG_Re.Cli/Command/MpkgRunner.cs:487-513` vs `RePKG_Re.Cli/Command/PkgRunner.cs:125`, `:174-181` |

Checked and matching, with no divergence found: materialization predicate and its ordering; the trichotomy and the copy-verbatim list including unparseable textures; `mpkgEtc2` requiring `mpkgReduction > 1`; `mpkgShrinkDx` inert at 1 and not cross-checked; `mpkgNoDematerialize` as parent with `noLz4` left alone; the two direct-caller backstops; the single `Lanczos3` call site and the byte-identity boundary; insert-only `.0` with the length assertion; the reverse `TEXB0004`/`FIF_UNKNOWN`/`RGBA8888`/single-frame predicate; the shader rewrite not being undone; dropped audio not coming back; `texturereduction` written forward and removed reverse; the `缩小 0` motivation for `mode: inspect` and its field set; the `mode: mpkg` "one pass, patched offsets, never whole-package buffered" write-back claim.

## Related

- [Architecture](Architecture)
- [Batch modes](Batch-Modes)
- [TEX format](TEX-Format)
- [Texture encoding](Texture-Encoding)
- [Pack mode](Pack-Mode)
