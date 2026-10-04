# Batch Modes

**English** | [简体中文](Batch-Modes-zh)

`batch` reads one JSON manifest and runs one of five modes over a list of wallpapers. This page is the map: where the mode is dispatched, what each mode accepts as input and emits as output, which executor and which Application class each one drives, and how each sizes its concurrency.
Behaviour per mode is elsewhere — [MPKG round trip](MPKG-Round-Trip) for `mpkg` and `pkg`, [Pack mode](Pack-Mode) for `pack`. Manifest keys are in [Batch protocol](Batch-Protocol).

## Dispatch

`Batch.Action` resolves the thread count once, then tests the mode predicates in a fixed order and returns after each branch.

| Line | Predicate | Executor |
| --- | --- | --- |
| `RePKG_Re.Cli/Command/Batch.cs:55` | `IsMpkg` | `MpkgRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:67` | `IsPkg` | `PkgRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:76` | `IsPack` | `PackRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:84` | `IsInspect` | `InspectRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:92-94` | none of the above | `BatchRunner` (extract, the default) |

The predicates are plain string comparisons against the manifest `mode` field with `StringComparer.OrdinalIgnoreCase` (`RePKG_Re.Cli/Command/BatchManifest.cs:27-34`). An unset `Mode` matches none of them, so extract is the fall-through default; a value that is set but unrecognised is rejected at load time with exit code 1 (`RePKG_Re.Cli/Command/BatchManifest.cs:191-196`). The field comment lists the five modes and states that each has its own executor (`RePKG_Re.Cli/Command/BatchManifest.cs:21-25`).

Thread count is `--threads` if positive, else `manifest.threads` if positive, else the **physical** core count — the comment gives the reason: hyper-threading adds no throughput here but doubles memory (`RePKG_Re.Cli/Command/Batch.cs:39-47`). That single number is then re-capped independently by each executor.

### Exit code and stream rules

These hold for every mode, which is why the dispatch is only five branches deep. Normal completion always exits 0 and errors travel as JSON events; only argument or manifest errors exit 1 (`RePKG_Re.Cli/Command/Batch.cs:26-29`). Output encoding is forced to UTF-8 at the top of `Action`, because event JSON can carry non-ASCII wallpaper names and a redirected default ANSI codepage mangles them (`:34-35`). Diagnostic readings — the gate line, per-package summaries — go to stderr or to `*`-prefixed stdout comment lines, never into the event stream, so the caller's parser can key on a leading `{` (`RePKG_Re.Cli/Command/Batch.cs:49-53`, `RePKG_Re.Cli/Command/MpkgRunner.cs:383-386`).

## The five modes

| Mode | Executor | Main Application classes | Concurrency cap | Output granularity |
| --- | --- | --- | --- | --- |
| `extract` | `BatchRunner` (`RePKG_Re.Cli/Command/Batch.cs:105`) | `ExtractContext` (`RePKG_Re.Cli/Command/ExtractContext.cs:23`) | `threads`, floored at 1 (`RePKG_Re.Cli/Command/Batch.cs:115`); worker count is the only hard bound on residency | one file per entry, plus a converted image and a `.tex-json` (`RePKG_Re.Cli/Command/ExtractContext.cs:524-607`) |
| `mpkg` | `MpkgRunner` (`RePKG_Re.Cli/Command/MpkgRunner.cs:27`) | `MobilePackageConverter` (`RePKG_Re.Application/Package/MobilePackageConverter.cs:196`) + `MobilePackagePipeline` (`RePKG_Re.Application/Package/MobilePackagePipeline.cs:34`) | `min(threads, 16)` (`RePKG_Re.Cli/Command/MpkgRunner.cs:33,52`) | one `.mpkg` per source package (`RePKG_Re.Cli/Command/MpkgRunner.cs:164-165`) |
| `pkg` | `PkgRunner` (`RePKG_Re.Cli/Command/PkgRunner.cs:19`) | `PcPackageConverter` (`RePKG_Re.Application/Package/PcPackageConverter.cs:59`) | `min(threads, 2)` (`RePKG_Re.Cli/Command/PkgRunner.cs:21,32`) | one `.pkg` per source package (`RePKG_Re.Cli/Command/PkgRunner.cs:107`) |
| `pack` | `PackRunner` (`RePKG_Re.Cli/Command/Pack.cs:141`) | `LoosePackageBuilder` (`RePKG_Re.Application/Package/LoosePackageBuilder.cs:84`) | `min(threads, 2)` (`RePKG_Re.Cli/Command/Pack.cs:143,151`) | one `.pkg` per wallpaper project directory (`RePKG_Re.Cli/Command/Pack.cs:135`) |
| `inspect` | `InspectRunner` (`RePKG_Re.Cli/Command/InspectRunner.cs:20`) | `MobilePackageProbe` (`RePKG_Re.Application/Package/MobilePackageProbe.cs:86`) | `threads` as given, floored at 1 (`RePKG_Re.Cli/Command/InspectRunner.cs:31`) | no files at all; one `inspect` event per package |

The caps are set in each constructor and are not shared configuration. Three different concurrency shapes back them.

- **extract** runs a global entry queue drained by `threads` workers, with the thread pool pre-warmed to that size so the ramp-up does not stall the first seconds (`RePKG_Re.Cli/Command/Batch.cs:120-141`). A `MemoryGate` throttles only TEX conversions, because ImageSharp bitmaps are the memory term; raw copies are bounded by the worker count alone (`RePKG_Re.Cli/Command/Batch.cs:268-287`).
- **mpkg** parallelises over *entries*, not over wallpapers. The wallpaper loop only reads tables and builds plans; the expensive production work is spread across the workers and each package gets its own commit thread (`RePKG_Re.Cli/Command/MpkgRunner.cs:14-16`). The 16 ceiling is a second hard cap on top of the physical-core measure, because any worker can hold a 250 MB-scale in-progress entry (`RePKG_Re.Cli/Command/MpkgRunner.cs:29-33`).
- **pkg**, **pack** and **inspect** use `Parallel.ForEach` over wallpapers with `MaxDegreeOfParallelism` set to their respective caps (`RePKG_Re.Cli/Command/PkgRunner.cs:36-39`, `RePKG_Re.Cli/Command/Pack.cs:156-157`, `RePKG_Re.Cli/Command/InspectRunner.cs:36-37`).

The two caps of 2 each carry their own reason in a comment. `PkgRunner` inverts the forward conversion and so pulls a whole RGBA8 image into memory to re-encode as PNG — roughly 50 MB of pixels per 4K image plus the PNG scratch buffer (`RePKG_Re.Cli/Command/PkgRunner.cs:12-15`). `PackRunner` states the same shape: packing holds one texture in memory before it lands, so reusing extract's physical-core default would multiply hundred-megabyte entries by the core count (`RePKG_Re.Cli/Command/Pack.cs:138-139`). `InspectRunner` needs neither, because it writes nothing and its peak is one entry's bytes (`RePKG_Re.Cli/Command/InspectRunner.cs:18`) — hence its pass-through of `threads`.

One more cross-mode invariant sits at the same place in every executor: the per-entry path starts by testing `RepkgCli.Closing` and exits the process if it is set (`RePKG_Re.Cli/Command/ExtractContext.cs:672-673`, `RePKG_Re.Cli/Command/MpkgRunner.cs:303`, `RePKG_Re.Cli/Command/PkgRunner.cs:131-132`, `RePKG_Re.Cli/Command/Pack.cs:242`). That is why a shutdown request takes effect between entries rather than mid-write, for every mode that produces files.

Inside `MobilePackagePipeline` the worker count is only one of three gates; a per-package in-flight window and a cap on simultaneously active packages are the other two, both defaulting from the worker count (`RePKG_Re.Application/Package/MobilePackagePipeline.cs:18-23`, defaults at `:108-117`). `MpkgRunner` uses the defaults (`RePKG_Re.Cli/Command/MpkgRunner.cs:61`).

## Why extract can hand over the write, and packagers cannot

The comment at the mpkg branch states the split directly (`RePKG_Re.Cli/Command/Batch.cs:56-60`): packaging produces a single file, whose entries must be written in table order with offsets back-patched, so the **write** cannot go to a shared pool of workers — but the **computation** can, and that is the only difference from the extract executor.

The pipeline comment gives the reason the split is possible at all (`RePKG_Re.Application/Package/MobilePackagePipeline.cs:11-16`, echoed in `RePKG_Re.Application/Package/MobilePackageConverter.cs:186-189`): an entry's produced bytes depend only on its own source entry, while its offset is the sum of all preceding produced lengths. The first is embarrassingly parallel; the second is inherently serial. Extract has neither constraint, because each entry becomes its own output file — so its queue carries entries end to end, and the only thing it must preserve is per-wallpaper progress accounting (`RePKG_Re.Cli/Command/Batch.cs:100-104`).

Two consequences follow in `MpkgRunner`. Event interleaving needs a lock: with N commit threads plus the main thread writing stdout, `Console.WriteLine` does not guarantee that two write calls composing one line stay whole, and a split line reaches the caller as truncated JSON (`RePKG_Re.Cli/Command/MpkgRunner.cs:35-40`, `:518-524`). And a wallpaper's `done` cannot be emitted by any single package's callback, because the packages finish on different threads; a counter waits for all of them so the `converted` list is never partial (`RePKG_Re.Cli/Command/MpkgRunner.cs:157-158`, implemented by `WallpaperGroup` at `:208-268`).

`PkgRunner` sits between the two shapes: it keeps wallpaper-level concurrency of 2 and its own per-package serial write, so it needs neither the commit thread nor the counter. The dispatch comment calls it the same architecture as mpkg, simply not yet converted — explicitly not a different set of rules (`RePKG_Re.Cli/Command/Batch.cs:56-60`, `RePKG_Re.Cli/Command/PkgRunner.cs:12-15`).

## Input shapes per mode

`wallpapers[].input` is one field with two families of readings. The package-side modes accept a single package file or a directory searched recursively; `pack` reverses the meaning and wants project directories.

| Mode | Resolver | Accepted input | Ordering |
| --- | --- | --- | --- |
| `extract` | inline in `EnqueueWallpaper` (`RePKG_Re.Cli/Command/Batch.cs:171-193`) | one `.pkg`/`.mpkg` file, or a directory holding packages at any depth | as enumerated |
| `mpkg` | `MpkgRunner.ResolvePackages` (`RePKG_Re.Cli/Command/MpkgRunner.cs:446-462`) | same; a file that is not a package resolves to nothing | `scene.pkg` first |
| `pkg` | `PkgRunner.ResolvePackages` (`RePKG_Re.Cli/Command/PkgRunner.cs:146-161`) | same rule, as a separate private copy | `scene.pkg` first |
| `pack` | `ProjectDirs.Resolve` (`RePKG_Re.Cli/Command/Pack.cs:119-131`) | a project directory (holding `project.json` or `scene.json`), or a parent whose immediate children are projects — never a third level | ordinal by directory name |
| `inspect` | `MpkgRunner.ResolvePackages` (`RePKG_Re.Cli/Command/InspectRunner.cs:42`) | identical to `mpkg` by construction | `scene.pkg` first |

`scene.pkg` is put first because it is the package the mobile converter rewrites. The mpkg resolver's comment says `inspect` deliberately shares the method — including that ordering rule — because two copies of it eventually diverge (`RePKG_Re.Cli/Command/MpkgRunner.cs:444-445`). `PkgRunner` is the exception: it still carries its own private copy of the same logic (`RePKG_Re.Cli/Command/PkgRunner.cs:146-161`). The `input` field documentation records only the extract and pack readings (`RePKG_Re.Cli/Command/BatchManifest.cs:388-394`).

## Output naming per mode

| Mode | Name source | Existing target |
| --- | --- | --- |
| `extract` | entry path, optionally flattened by `singleDir` (`RePKG_Re.Cli/Command/ExtractContext.cs:525-527`) | skipped with a note unless `overwrite` (`RePKG_Re.Cli/Command/ExtractContext.cs:568-569`) |
| `mpkg`, `pkg` | `outputName` if set, else the source package name; sanitised, and suffixed with the source name when one wallpaper yields several packages (`RePKG_Re.Cli/Command/MpkgRunner.cs:411-442`) | skipped unless `overwrite` (`RePKG_Re.Cli/Command/MpkgRunner.cs:169-176`, `RePKG_Re.Cli/Command/PkgRunner.cs:109-117`) |
| `pack` | `outputName` if set, else the project directory name, through the same `ResolveStem` (`RePKG_Re.Cli/Command/Pack.cs:195`, `RePKG_Re.Cli/Command/MpkgRunner.cs:421-425`) | never overwritten silently: `_1`, `_2`, … up to `_999` (`RePKG_Re.Cli/Command/Pack.cs:268-285`) |

Three facts worth carrying away. `outputName` is defined for exactly these three modes and is meaningless for extract and inspect (`RePKG_Re.Cli/Command/BatchManifest.cs:398-402`). The sanitising rule is deliberately shared between the forward and reverse direction — a wallpaper title should give the same file name on every platform, so it uses a fixed cross-platform character set rather than the platform-specific `Path.GetInvalidFileNameChars` (`RePKG_Re.Cli/Command/MpkgRunner.cs:425-442`). And `pack` alone refuses to overwrite by default, with the reason in its comment: pointing the output at a Steam subscription directory and clobbering the downloaded original makes Wallpaper Engine's hash check treat the content as corrupt and re-download the whole thing (`RePKG_Re.Cli/Command/Pack.cs:268-272`).

## Option groups per mode

The manifest `options` object is one flat model, `BatchOptionsModel`, but its keys are sectioned by mode in the source: shared extract/filter keys, then blocks marked mpkg-only, pkg-only and pack-only (`RePKG_Re.Cli/Command/BatchManifest.cs:502`, `:540`, `:551`). Each mode reads it through its own conversion method, which is where defaults and derivations live.

| Mode | Conversion | What it decides |
| --- | --- | --- |
| `extract` | `ToExtractOptions` (`RePKG_Re.Cli/Command/BatchManifest.cs:245-265`) | joins array keys into the comma-separated form the CLI options use; forces `Lazy = false`, because batch has its own on-demand read loop (`:263`) |
| `mpkg` | `ToMobileOptions` (`:275-344`) | per-wallpaper overrides, preset expansion, then the parent-switch normalisation |
| `pkg` | `ToPcOptions` (`:347-356`) | magic defaults to `PKGV0018` when unset |
| `pack` | `ToPackOptions` (`:362-377`) | magic also defaults to `PKGV0018`; reads the `Pack*` group |
| `inspect` | `ToMobileOptions`, same call as `mpkg` (`RePKG_Re.Cli/Command/Batch.cs:87`) | deliberate — probe and converter must read the same gear |

Two behaviours belong at this level rather than per mode. `mpkgNoDematerialize` is not a peer switch: when it is set, `reduction`, `etc2` and `shrinkDx` are normalised to `1` / `false` / `false` inside `ToMobileOptions`, because byte-for-byte copying leaves them nothing to act on; the comment explains that with the flags as peers a manifest could state "4× + fmt5 + copy everything" with four switches on and none in effect (`RePKG_Re.Cli/Command/BatchManifest.cs:309-321`). And per-wallpaper overrides (`wallpapers[].options`) exist only for `mpkg` (`RePKG_Re.Cli/Command/BatchManifest.cs:404-408`), which is why `mode:pack` has no per-entry gear.

Key semantics and the full key list belong to [Batch protocol](Batch-Protocol).

## pack is both a command and a mode

The `pack` CLI command and `mode: pack` in a batch share one method. The command handler builds `PackOptions` from parsed arguments and calls `Pack.Action` (`RePKG_Re.Cli/Cli/CliBuilder.cs:88`), which creates a `PackRunner` with threads fixed at 1 and calls `PackOne` per project directly (`RePKG_Re.Cli/Command/Pack.cs:104-110`). The batch path constructs the same runner with the manifest's thread count and drives it through `Run`, whose `Parallel.ForEach` calls `PackOne` per wallpaper (`RePKG_Re.Cli/Command/Batch.cs:79`, `RePKG_Re.Cli/Command/Pack.cs:154-158`, `:192`). `PackOne` itself is the single implementation of "one project directory → one `.pkg`" (`RePKG_Re.Cli/Command/Pack.cs:226`).

So the differences between the two entry points are only the surrounding plumbing — thread count, and where the output name and the events come from — never the packing behaviour.

## Event differences

All five modes emit the same four event kinds: `wallpaper` with `action: start`/`done`, one `entry` per entry, `error`, and a final `{"type":"batch","action":"done"}` (`RePKG_Re.Cli/Command/Batch.cs:63,72,80,88,95`). The differences are in payloads.

| | start carries | done carries | extra events |
| --- | --- | --- | --- |
| `extract` | `id`, `total_entries` (`RePKG_Re.Cli/Command/Batch.cs:241-242`) | `id` only (`:380-381`) | none |
| `mpkg` | `id`, `total_entries` (`RePKG_Re.Cli/Command/MpkgRunner.cs:526-527`) | `id`, `converted` — target file names joined by `\|` (`:265-267`) | none |
| `pkg` | `id`, `total_entries` (`RePKG_Re.Cli/Command/PkgRunner.cs:185-186`) | `id`, `converted` — source names joined by `\|` (`:101-102`) | none |
| `pack` | `id`, `total_entries`, **`name`** (`RePKG_Re.Cli/Command/Pack.cs:331-333`) | `id`, `converted` (`:217-218`) | none |
| `inspect` | `id`, `total_entries` = package count (`RePKG_Re.Cli/Command/InspectRunner.cs:64-65`) | `id` only (`:132-133`) | one `"type":"inspect"` per package (`:89-115`) |

`pack` adds `name` because one manifest entry can resolve to several project directories, and a wallpaper id alone would not say which project a stream of `entry` events belongs to. Its start is deferred until the first progress callback, at which point the total is already known without walking the directory a second time (`RePKG_Re.Cli/Command/Pack.cs:199-205`, `:221-225`); its `converted` joins produced file names rather than source paths (`:209`).

`inspect` reports package count as `total_entries` rather than entry count, because the work unit it announces is a package — one probe, one `inspect` event (`RePKG_Re.Cli/Command/InspectRunner.cs:64-65`). That event is a flat numeric object: entry and byte totals, the `.tex` breakdown by shape, audio, scene presence, the resolved gear (`reduction`, `etc2`, `shrinkDx`, `dematerialize`) and `wouldReduce` (`:89-115`). Because `inspect` resolves options through the same `ToMobileOptions` as `mpkg`, the manifest-side validation runs for both before any work starts (`RePKG_Re.Cli/Command/BatchManifest.cs:227-241`).

One asymmetry is worth knowing when reading a manifest: `inspect` does not require `output` on each wallpaper, since it writes nothing and an unused directory would only suggest otherwise (`RePKG_Re.Cli/Command/BatchManifest.cs:212-215`).

## Related

- [Batch protocol](Batch-Protocol) — every manifest key, per mode
- [MPKG round trip](MPKG-Round-Trip) — what `mpkg` and `pkg` actually do to a package
- [Pack mode](Pack-Mode) — the `pack` pipeline end to end
- [Memory and threading](Memory-And-Threading) — the memory gate and the pipeline's three gates
- [Architecture](Architecture) — how the four projects divide these responsibilities
