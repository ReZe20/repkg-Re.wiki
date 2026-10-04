# Pack Mode

**English** | [简体中文](Pack-Mode-zh)

This page covers `mode: pack` and the CLI `pack` command: a wallpaper project directory of loose files turned back into a PC `.pkg`. It states which directory counts as a project, which files enter the container and which do not, where each decision is coded, and what the output folder looks like. The README gives the contract; this page maps it to the code and lists the mismatches (see [Divergences from the README](#divergences-from-the-readme)).

The census figures quoted here — 279 local packages, 8152 `.tex` entries, 1348 PNG passthrough textures, the extension set found inside real packages — are the maintainer's survey recorded in the README and in source comments. **This page did not re-measure them.**

## Where things live

| Layer | File |
| --- | --- |
| Directory walk, entry selection, container writing | `RePKG_Re.Application/Package/LoosePackageBuilder.cs` |
| Source image → passthrough `.tex` | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs` |
| Source image → block-compressed `.tex` | `RePKG_Re.Application/Texture/DxtTexBuilder.cs` |
| CLI command, output naming, loose metadata, report strings | `RePKG_Re.Cli/Command/Pack.cs` |
| Manifest keys → options | `RePKG_Re.Cli/Command/BatchManifest.cs:362-377` |

## Knobs

The CLI command and the manifest drive one option object, so the two cannot drift apart (`RePKG_Re.Cli/Command/Pack.cs:12-46`, mapped onto builder options at `:48-58`). Flag names are declared at `RePKG_Re.Cli/Cli/CliBuilder.cs:47-62`.

| CLI flag | Manifest key (`mode: pack`) | Default | Effect |
| --- | --- | --- | --- |
| `--output` / `-o` | `wallpapers[].output` | `./output` | where the `.pkg` and its loose metadata go (`RePKG_Re.Cli/Command/Pack.cs:99-101`) |
| `--name` / `-n` | `wallpapers[].outputName` | project directory name | filename stem; ignored when several projects resolve from one input (`:107-109`) |
| `--magic` | `pkgMagic` | `PKGV0018` | container magic written (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:19`) |
| `--overwrite` | `overwrite` | off | reuse the target name instead of numbering (`RePKG_Re.Cli/Command/Pack.cs:276`) |
| `--keep-source-images` | `packKeepSourceImages` | off | pack source images next to their `.tex` (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:233-240`) |
| `--no-tex-encode` | `packNoEncode` | off | stop wrapping; source images enter raw (`:242`, `RePKG_Re.Cli/Command/Pack.cs:53`) |
| `--dxt` | `packDxt` | none | block-compress wrapped textures (`RePKG_Re.Cli/Command/Pack.cs:60-72`) |
| `--no-loose-metadata` | `packNoLooseMetadata` | off | skip the `project.json` / preview copies (`:246-247`) |
| `--excludepaths` | `packExcludePaths` | none | extra relative prefixes to skip (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:203-208`) |

`ToBuilderOptions` fills five of the six builder options; `ImageTexFlags` is not among them, so both entry points ship its default `ClampUVs` and it is reachable only by constructing `LoosePackageOptions` directly (`RePKG_Re.Cli/Command/Pack.cs:48-58`; `RePKG_Re.Application/Package/LoosePackageBuilder.cs:14-38`).

## Input: what counts as a project directory

A directory is a project if its root holds any one of `project.json`, `scene.json`, `index.html`, `assets.json` (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:438-445`). Recognising all four rather than only `project.json` is deliberate: several unpacked directories under `myprojects` contain nothing but `scene.json` and are still legitimate pack targets (`:433-437`). The predicate lives in the builder and the CLI refers to it, so there is one definition (`RePKG_Re.Cli/Command/Pack.cs:116-131`).

Resolution has exactly two shapes:

- the input itself is a project → that single directory is packed;
- otherwise the input's **immediate** subdirectories that are projects are each packed, in ordinal order (`RePKG_Re.Cli/Command/Pack.cs:119-131`).

Going deeper is deliberately not implemented. Effect packages legitimately contain `preview/project.json` as package content, and a deeper walk would read that as a new wallpaper and invent wallpapers out of sub-assets (`RePKG_Re.Cli/Command/Pack.cs:75-81`). The same reasoning governs metadata selection: only the root `project.json` is wallpaper metadata (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:447-450`). With several projects resolved, an explicit output name is dropped, because every project writing to the same filename would collapse into one file (`RePKG_Re.Cli/Command/Pack.cs:107-109`).

Hidden and system files are not excluded — some Workshop assets are dot-prefixed, and the hidden bit is not evidence of not belonging to the wallpaper. Everything excluded is excluded by name or extension (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:492-501`).

## What enters the package

The rules are written as the inverse of the observed extension set inside real packages (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:73-82`). That set is `json / tex / frag / vert / mdl / mp3 / ttf / otf / wav / ogg / flac / ttc / gif`, with no `png`, `jpg`, `tga`, `obj`, `mtl`, `dxs`, `tex-json`, `pkg`, `mpkg`, and no `project.json` or preview entry.

| Input | Outcome | Where |
| --- | --- | --- |
| source image with a same-named `.tex` on disk | source image dropped, `.tex` packed verbatim | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:223-241` |
| `.png` / `.jpg` / `.jpeg` with no `.tex` | wrapped into a passthrough `.tex` | `:242-255`; encodable set `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:43-49` |
| other source images (`.gif`, `.bmp`, `.tga`, `.webp`, `.tif`) with no `.tex` | not wrapped; packed as a raw image entry, reported | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:51-53`; report `RePKG_Re.Application/Package/LoosePackageBuilder.cs:261-264` |
| `.tex` | copied byte for byte | reaches the generic branch `:287-301` — `.tex` appears in no exclusion predicate (`:86-89`, `:520-542`) |
| `.obj` / `.mtl` with a same-named `.mdl` | dropped | `:268-280` |
| `.obj` / `.mtl` without one | packed as-is plus a warning; there is no `.mdl` writer | `:281-284` |
| `*.tex-json` | never packed | `:217-221`, `:531` |
| `*.dxs`, any path segment starting with `blobs` | never packed | `:217-221`, `:534-542` |
| `project.json`, the preview image | never packed; written next to the `.pkg` instead | `:186-187`, `:217-221`, `:451-476` |
| nested `.pkg` / `.mpkg` | never packed | `:210-215`, `:520-522` |
| path matching `--excludepaths` / `packExcludePaths` | skipped and noted | `:203-208`; prefix match with a `/` boundary, case-insensitive `:557-567` |
| file over 2 GiB | skipped with a warning — the int32 length field cannot hold it | `:287-292` |
| two files mapping to one entry name | second skipped with a warning | `:294-298` |

Ordering: entry names are relative paths with forward slashes, because no real package entry contains a backslash (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:503-508`), and the table is sorted by ordinal name so two runs over the same directory produce the same byte stream (`:304-309`). The sort exists for reproducibility only; it makes no claim to match Wallpaper Engine's entry order.

## The passthrough `.tex` shape

This shape is not an invention of the tool: 1348 of the surveyed textures are exactly `TEXB0004` + `imageFormat = FIF_PNG` + one mip whose payload is the image file's own bytes, shipped by Wallpaper Engine itself, with 77 more as `FIF_JPEG` (`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:14-20`).

The builder writes:

- `TEXV0005` / `TEXI0001`, header format `RGBA8888` even though the payload is a PNG, because that is what all 1348 samples do (`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:84-108`, `:22-24`);
- container `TEXB0004` pinned to the V3 mip record, which is how the reader interprets that container (`:101-107`);
- one mip only — real packages mix 1/3/4/5/9 levels with no recoverable rule, and a wrong resampling kernel is worse than no chain (`:28-30`);
- `DecompressedBytesCount = 0` and `lz = 0`, the values in 1346 of the 1348 (`:26-27`, `:118-122`);
- `UnkInt0 = 0`: Wallpaper Engine puts something average-colour-like there, but neither the algorithm nor the byte order was recovered, and this path only runs for images that had no `.tex` sibling, so there is no original value to keep (`:31-33`, `:99`).

Dimensions come from `Image.Identify`, which reads the header without decoding pixels; an image whose size cannot be read is refused rather than guessed, because width and height are header fields (`:56-82`).

## Header flags come from the sidecar

`SidecarFlags` reads `<name>.tex-json` and takes `clampuvs` and `nointerpolation` from it (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:373-393`). The extra file read is worth it because `clampuvs` decides whether the GPU samples across the texture edge; getting it wrong is visible on screen (`:365-372`). Two sidecar dialects are handled — the editor writes only non-default keys, while repkg's own unpack writes all six with string values — because the shared keys mean the same thing (`:366-370`).

- no sidecar → default `ClampUVs`, matching 1172 of the 1348 surveyed textures (`:30-31`);
- unparseable sidecar → default, rather than aborting the pack (`:384-387`);
- sidecar present → flags rebuilt from `None` using only those two bits, so any other header flag the original texture carried is not reproduced (`:389-392`).

The third point is a real loss for the case "editor wrote a sidecar, the `.tex` was deleted": the bits cannot be recovered from the image.

## Output layout on disk

`project.json` and the preview are written **beside** the `.pkg`, which is the shape Workshop subscription folders use and what makes the output folder loadable (`RePKG_Re.Cli/Command/Pack.cs:246-247`, `:287-318`; the builder collects the list at `RePKG_Re.Application/Package/LoosePackageBuilder.cs:186-187`). Preview selection covers `preview.gif`/`.jpg`/`.png`/`.jpeg` and any filename named by `project.json`'s own `preview` field (`:457-473`). `--no-loose-metadata` / `packNoLooseMetadata` skips the copies (`RePKG_Re.Cli/Command/BatchManifest.cs:371`). A missing `project.json` is reported, because the package builds but Wallpaper Engine will not recognise the wallpaper (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:189-190`).

An existing target is never overwritten: `scene.pkg` → `scene_1.pkg` → … (`RePKG_Re.Cli/Command/Pack.cs:273-285`). The reason is recorded at `:268-272` — pointing the output at a subscription folder would otherwise destroy a Steam-downloaded original, and the next integrity check would re-download it. `--overwrite` / `overwrite` opts in (`:276`). The scan stops after 999 numbered candidates (`:278-284`).

When several projects share one output directory, the second `project.json` is not overwritten either; it is reported instead (`:305-308`). Each wallpaper has its own `project.json` with different title, tags and properties, so overwriting would leave the first package described by the second. `CopyMetadata` is a static method that never consults `Overwrite`, so `--overwrite` governs the `.pkg` only. A source and target that resolve to the same path are skipped, which keeps "pack in place" from rewriting a timestamp (`:299-301`).

## `--dxt`

Default output is larger than the editor's: a passthrough PNG costs what the PNG costs, while DXT5 is 1 byte per pixel (the README's figure is 8 MB against 33 MB uploaded at 4K). `--dxt dxt5`, or `packDxt` in a manifest, accepts `dxt1`/`dxt3`/`dxt5` or bare `1`/`3`/`5` (`RePKG_Re.Cli/Command/Pack.cs:60-72`).

- An unrecognised value throws `ArgumentException` and never degrades to "not set" (`:60-72`); a manifest carrying one is invalid (`RePKG_Re.Cli/Command/BatchManifest.cs:137`).
- `--no-tex-encode` wins when both are given, since both are "encoding" (`RePKG_Re.Cli/Command/Pack.cs:41-46`).
- The DXT shape is `TEXB0002` with V2 mip records and a full chain: mip 0 from the source, then halving with the Box resampler down to 4×4 (`RePKG_Re.Application/Texture/DxtTexBuilder.cs:95-121`).
- Each level is LZ4-compressed only when that actually shrinks it, the same rule the mobile materializer uses (`:129-144`).
- Refused inputs: multi-frame GIFs (the per-frame timing table has no writer here, and half-implementing it is worse), anything under 4×4, and formats with no encoder (`:35-37`, `:44-61`).
- A refusal is not an error: the image falls back to the passthrough shape and the reason is noted per file (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:400-418`). If even passthrough is impossible, the raw source image is packed and a warning is emitted (`:410-415`).
- The chain is validated against the in-repo reader rather than against Wallpaper Engine, because the real chain shape has no recoverable rule (`RePKG_Re.Application/Texture/DxtTexBuilder.cs:12-31`).

## Report channels

| What | Where produced |
| --- | --- |
| `封纹理 N` per package, with `条目 N 搬运 N 排除 N` and byte totals | `RePKG_Re.Cli/Command/Pack.cs:249-252`; the counter is incremented where a generated payload is written (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:152-157`) |
| exclusion details (`源图交给同名的 .tex`, `不带已有包`, `回落直通`) | stdout comment lines, first 60 only, then a count of what was omitted (`RePKG_Re.Cli/Command/Pack.cs:254-260`; list built at `RePKG_Re.Application/Package/LoosePackageBuilder.cs:59-60`) |
| "something that should have happened did not" | `Warnings`, surfaced through the warn callback (`RePKG_Re.Cli/Command/Pack.cs:262-263`; semantics at `RePKG_Re.Application/Package/LoosePackageBuilder.cs:56-57`) |
| report counters and the metadata file list | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:41-61` |

Routine play-by-play never enters the error channel: an event stream where every line is a failure would make a successful pack look like a failed one.

## A known limitation, by design

The packer compares file names, not image content. If `foo.png` is edited and `foo.tex` is not recompiled, the stale `.tex` is what ships. This is deliberate alignment, not a defect: Wallpaper Engine itself renders from the `.tex`, so the packer's output matches what the editor would have shown (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:230-232`). The `--keep-source-images` variant keeps both entries and takes care not to create a duplicate name, because ordinal sorting puts `x.png` before `x.tex` and a wrapped duplicate would evict the editor's own `.tex` (`:231-240`).

## Symmetry with extract, and the self-check

The two directions close a loop through the `.tex-json` sidecar: extract writes the decoded image plus a `<name>.tex-json` describing the header it read (`RePKG_Re.Cli/Command/ExtractContext.cs:202-206`), and pack reads that sidecar for flags, then excludes it from the container. Directory layout is the other half: extract produces entry names as relative paths under the wallpaper folder and pack rebuilds names the same way (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:503-508`).

The container is built the way the other two packers build theirs:

- the whole table is written first, with a zero placeholder for offset and length in each row (`:123-141`);
- then one entry at a time is appended at `dataStart + runningOffset` and that row is patched (`:143-169`, `:313-325`);
- generated `.tex` payloads are already in memory, while every disk file is streamed in 1 MiB blocks, so a several-hundred-MB video texture never makes the whole package resident (`:149-162`, `:328-333`);
- there is no source entry table to copy, because the input is a directory — the plan is a single walk (`:180-184`), and a directory whose every file is cache or metadata is a hard failure, not an empty package (`:120-121`).

The self-check asserts the same invariant the reader does: after truncation, `file length == table tail + Σ entry lengths`, otherwise the build throws (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:171-174`). Both other packers assert the identical condition (`RePKG_Re.Application/Package/MobilePackageConverter.cs:466-469`, `RePKG_Re.Application/Package/PcPackageConverter.cs:127-129`).

A video or web wallpaper is warned about, not refused: real packages contain no `.mp4` entry, so a 222 MB video wallpaper packs into a container Wallpaper Engine will never load (`:335-363`). Whether to pack anyway is the caller's decision.

Batch `mode: pack` runs wallpapers in parallel but caps that at 2, because each texture is fully resident while being written (`RePKG_Re.Cli/Command/Pack.cs:141-158`). The CLI command uses the same runner with one thread (`:104-110`), and its default output directory is `./output` (`:99-101`).

## Divergences from the README

| # | README says | Code does | Where |
| --- | --- | --- | --- |
| 1 | the compiled-shader cache is excluded as `shaders/blobsSM*/` | every `.dxs` file plus any path with a **non-final segment starting with `blobs`** at any depth, case-insensitively — broader than one directory name | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:534-542` |
| 2 | "a source image with no `.tex` is wrapped into a passthrough `.tex`" | only `.png`, `.jpg`, `.jpeg` are wrapped; `.gif`, `.bmp`, `.tga`, `.webp`, `.tif`, `.tiff` become raw image entries with a report line. The builder's own summary comment repeats the overstatement | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:43-53` vs `RePKG_Re.Application/Package/LoosePackageBuilder.cs:77`, `:261-264` |
| 3 | `.obj`/`.mtl` are dropped when a same-named `.mdl` exists | unconditional in the README; in code it is gated on `KeepSourceImages`, so `--keep-source-images` packs the `.obj`/`.mtl` *and* the `.mdl` | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:274-279` |
| 4 | the second `project.json` "is reported as an error event" | true for batch `mode: pack`, where the warn callback emits an `error` event (`RePKG_Re.Cli/Command/Pack.cs:192-207`); the CLI command sends the same message to stderr as a plain line (`:104-110`), with no event | `RePKG_Re.Cli/Command/Pack.cs:293-318` |
| 5 | "`--overwrite` opts in" to overwriting | `--overwrite` governs only the `.pkg` target; `CopyMetadata` is static and never reads it, so loose `project.json` and previews are never overwritten under any flag | `RePKG_Re.Cli/Command/Pack.cs:276` vs `:293-318` |

Checked and matching, no divergence found: the four project markers; one level of resolution with no deeper recursion and the `preview/project.json` reason; a source image yielding to a same-named `.tex`; `.tex` packed verbatim; `.tex-json`, nested packages, `project.json` and the preview never packed; flags taken from the sidecar with `clampuvs` as the justification; loose metadata beside the `.pkg`; the numbered non-overwriting target; the size cost of the default passthrough and `--dxt` as an opt-in with per-mip LZ4 selection; multi-frame and sub-4×4 fallbacks counted per file; `封纹理 N`; and the reader invariant on the produced file.

## Related

- [Home](Home)
- [MPKG round trip](MPKG-Round-Trip)
- [PKG format](PKG-Format)
- [TEX format](TEX-Format)
- [CLI reference](CLI-Reference)
