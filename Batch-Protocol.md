# Batch Protocol

**English** | [简体中文](Batch-Protocol-zh)

This page specifies `batch` as a machine-to-machine contract: the manifest it accepts, the JSON it emits, and what a caller may and may not infer from the process. It is written for the parent process that spawns `RePKG_Re.exe batch --manifest …` or `WE_Tool.exe --repkg batch …`, so field types, defaults and emission points are given in full even where they look obvious.

Rule of thumb before anything else: **do not use the exit code as a success test.** Errors about one wallpaper or one entry leave the exit code at 0 and appear only in the event stream ([Exit codes](CLI-Reference)).

## Manifest model

The parser is hand-written on `JsonElement` with zero reflection, because NativeAOT trims the constructor metadata Newtonsoft needs (RePKG_Re.Cli/Command/BatchManifest.cs:51-54). **Key names are matched case-insensitively** — `onlyPaths`, `OnlyPaths` and `ONLYPATHS` are one key (RePKG_Re.Core/Json/LegacyJson.cs:50-67). Values are not: `mode` is compared with `OrdinalIgnoreCase` (RePKG_Re.Cli/Command/BatchManifest.cs:27-34), `preset` is lower-cased before matching (:424).

### Root

| Key | Type | Default | Notes |
| --- | --- | --- | --- |
| `mode` | string | absent = `extract` | `extract` \| `mpkg` \| `pkg` \| `pack` \| `inspect`; an empty or absent `mode` is legal and takes the extract path (RePKG_Re.Cli/Command/BatchManifest.cs:191-196, RePKG_Re.Cli/Command/Batch.cs:92-95) |
| `threads` | int | `0` | `0` = fall back; resolution order is `--threads` > `manifest.threads` > physical cores (RePKG_Re.Cli/Command/Batch.cs:39-47) |
| `wallpapers` | array | required, non-empty | RePKG_Re.Cli/Command/BatchManifest.cs:81-94, validated at :204-208 |
| `options` | object | all keys at their defaults | RePKG_Re.Cli/Command/BatchManifest.cs:96-139 |

### `wallpapers[]`

| Key | Type | Default | Meaningful in mode |
| --- | --- | --- | --- |
| `id` | string | required | all — an opaque caller-assigned token, echoed verbatim as `id` in every event of that wallpaper (RePKG_Re.Cli/Command/BatchManifest.cs:383-386) |
| `input` | string | required | all — a `.pkg`/`.mpkg` file, or a directory scanned recursively; for `pack` it is a project directory, or a parent of several, and is deliberately not recursed a third level (RePKG_Re.Cli/Command/BatchManifest.cs:388-394) |
| `output` | string | required except `inspect` | all — RePKG_Re.Cli/Command/BatchManifest.cs:212-215 |
| `outputName` | string | source package name (pack: project folder name) | `mpkg`, `pkg`, `pack` — file-name stem of the produced package; illegal file-name characters are replaced with `_`, and `_<source-stem>` is appended when one wallpaper yields several packages, so they cannot overwrite each other (RePKG_Re.Cli/Command/MpkgRunner.cs:413-442) |
| `options` | object | absent = inherit everything from global `options` | `mpkg` (and read by `inspect`) — RePKG_Re.Cli/Command/BatchManifest.cs:404-408 |

`inspect` skips the `output` requirement on purpose: it writes no bytes, so demanding a directory would only suggest that it might use one (RePKG_Re.Cli/Command/BatchManifest.cs:212-215).

### `wallpapers[].options` — the nine sparse keys

Every key is nullable, because "absent" and "written as `false`/`1`" mean different things; the model is a separate type for exactly that reason (RePKG_Re.Cli/Command/BatchManifest.cs:441-458). Only keys actually present override, so precedence is explicit key > entry `preset` > global (including global preset) > default (:289-301).

| Key | Type | Overrides |
| --- | --- | --- |
| `preset` | string `1x`/`2x`/`4x` | fills only `mpkgReduction` and `mpkgEtc2` when that entry did not write them |
| `mpkgMagic` | string | magic of the output package |
| `keepAudio` | bool | `sounds/*.mp3` retention |
| `noLz4` | bool | LZ4 attempt on materialized mips |
| `mpkgReduction` | int | downscale divisor |
| `mpkgEtc2` | bool | ETC2 RGBA8 (`format=5`) vs RGBA8 |
| `mpkgNoShaderCompat` | bool | GLSL → GLSL ES rewrite |
| `mpkgNoDematerialize` | bool | verbatim `.tex` copy |
| `mpkgShrinkDx` | bool | decode-and-resize DXT payloads |

The reason per-entry overrides exist at all: without them a caller that wants three tiers must run three batches instead of one (RePKG_Re.Cli/Command/BatchManifest.cs:404-407).

### `options` — the 29 global keys

Defaults below are what the parser produces; the parse site is at RePKG_Re.Cli/Command/BatchManifest.cs:96-139, the model at :461-566.

| Key | Type | Default | Mode |
| --- | --- | --- | --- |
| `overwrite` | bool | `false` | all four writing modes |
| `onlypaths` / `ignorepaths` | string[] | none | extract |
| `pathsDepth` | int | `0` (unlimited) | extract |
| `onlyexts` / `ignoreexts` | string[] | none | extract (pre-parse filter) |
| `outputOnlyExts` / `outputIgnoreExts` | string[] | none | extract (write-level filter) |
| `singleDir` | bool | `false` | extract |
| `noTexConvert` | bool | `false` | extract |
| `onlyTexImages` | bool | `false` | extract |
| `filterEffectImages` | int | `0` = off, else 1-100 | extract — read as an integer, while `--filter-effect-images` is a `double` (RePKG_Re.Cli/Command/BatchManifest.cs:119 vs RePKG_Re.Cli/Cli/CliBuilder.cs:133) |
| `preset` | string | none | mpkg / inspect |
| `mpkgMagic` | string | `PKGM0019` when blank | mpkg (RePKG_Re.Cli/Command/BatchManifest.cs:325) |
| `keepAudio` | bool | `false` — audio dropped | mpkg |
| `noLz4` | bool | `false` | mpkg |
| `mpkgReduction` | int | `1` (:125, :520) | mpkg / inspect |
| `mpkgEtc2` | bool | `false` (:126) | mpkg / inspect |
| `mpkgNoShaderCompat` | bool | `false` | mpkg |
| `mpkgNoDematerialize` | bool | `false` | mpkg / inspect — parent switch, see below |
| `mpkgShrinkDx` | bool | `false` | mpkg / inspect |
| `pkgMagic` | string | `PKGV0018` when blank | pkg and pack (RePKG_Re.Cli/Command/BatchManifest.cs:352, :367) |
| `noDematerialize` | bool | `false` | pkg |
| `keepReductionKey` | bool | `false` | pkg |
| `packKeepSourceImages` | bool | `false` | pack |
| `packNoEncode` | bool | `false` | pack |
| `packNoLooseMetadata` | bool | `false` | pack |
| `packDxt` | string `dxt1`/`dxt3`/`dxt5` or `1`/`3`/`5` | none = passthrough blob | pack |
| `packExcludePaths` | string[] | none | pack |

Both `noDematerialize` and `mpkgNoDematerialize` are read from the same block, so writing the wrong one for your `mode` is silently ignored rather than rejected (RePKG_Re.Cli/Command/BatchManifest.cs:128, :131). `lazy` has no manifest key: batch uses its own read-one-entry-at-a-time loop, so the switch would be meaningless (RePKG_Re.Cli/Command/BatchManifest.cs:263).

## Validation

`Validate()` runs at load time, after parsing, and every failure is a stderr line plus `Environment.Exit(1)` — one of five sites (RePKG_Re.Cli/Command/BatchManifest.cs:189-242):

| Rule | Failure text prefix | Line |
| --- | --- | --- |
| `mode` must be one of the five, or empty | `Invalid manifest: unknown mode` | :191-196 |
| `threads >= 0` | `threads must be >= 0` | :198-202 |
| `wallpapers` non-empty | `wallpapers list must not be empty` | :204-208 |
| each entry has `id` + `input` (+ `output` unless `inspect`) | `each wallpaper needs non-empty id/input/output` | :210-221 |
| in `mpkg` and `inspect`, `ToMobileOptions` is pre-run per entry | `Invalid manifest: <message>` | :227-241 |

The last rule exists because entry-level overrides can compose an illegal combination that no global view shows — an entry with `mpkgEtc2` on and a resolved `mpkgReduction` of 1. That must fail before any package is written, not on the seventh wallpaper; the same reasoning is why `inspect` shares the check, since probing and converting read one set of tiers (RePKG_Re.Cli/Command/BatchManifest.cs:223-227, :272-274).

Presets resolve `1x` → reduction 1, no ETC2; `2x` → 2 + ETC2; `4x` → 4 + ETC2, after trimming and mapping `×` to `x` (RePKG_Re.Cli/Command/BatchManifest.cs:417-431). Any other name throws instead of falling back to `1x`, because a typo in the manifest would otherwise ship a whole batch at full size (:100-104, :433-438). The preset only supplies defaults: an explicit `mpkgReduction` or `mpkgEtc2` in the same block wins, which is how "2× but keep RGBA8" stays expressible (RePKG_Re.Cli/Command/BatchManifest.cs:411-415).

Ordering inside `ToMobileOptions` is load-bearing:

1. `mpkgReduction < 1` throws — checked on the merged raw value, before any derivation, so an illegal `0` cannot be swallowed by the copy-verbatim branch and silently run as 1 (RePKG_Re.Cli/Command/BatchManifest.cs:303-307).
2. `mpkgNoDematerialize` is the **parent** of `mpkgReduction`, `mpkgEtc2` and `mpkgShrinkDx`: when it is true, all three are normalised to `1` / `false` / `false` (RePKG_Re.Cli/Command/BatchManifest.cs:309-321). Copying every `.tex` byte-for-byte leaves nothing to scale or re-encode, and before this normalisation a manifest could state "4× + fmt5 + copy-verbatim" — four switches on, none of them doing anything. Numbers in the summary line and in `inspect` readings are the normalised ones, so readings describe what the product actually is. `noLz4` is deliberately left alone: it also has no object, but it changes no output byte and appears in no reading, so rewriting `true` to `false` would only make the manifest contradict the log (:314-315).
3. Only after that is `mpkgEtc2` cross-checked: `etc2 && reduction == 1` throws (:329-335), because the ÷1 path ships the byte-verified RGBA8 shape. With copy-verbatim on, `etc2` is already `false`, so "copy + 1× + fmt5" is legal again.
4. `mpkgShrinkDx` gets no cross-check against `mpkgReduction > 1` (:337-340): the lower layer already requires it, and a global key with per-entry tiers is a common manifest shape — erroring would block a valid batch.

`singleDir` is the modern key; the legacy `keepSubfolderStructure` (inherited from the caller's side) does the opposite of its name — `true` flattens — and is still read, with a deprecation warning on stderr. When both are present `singleDir` wins, and that combination also warns (RePKG_Re.Cli/Command/BatchManifest.cs:167-187).

## Event protocol

One JSON object per line on stdout, terminated by a newline, no wrapping array, no indentation. String fields are escaped by one helper that handles `"` `\` `\b` `\f` `\n` `\r` `\t` and sub-`0x20` control characters as `\uXXXX`, and renders a null reference as the bare literal `null` (RePKG_Re.Core/Json/LegacyJson.cs:229-249). Line order between wallpapers is not guaranteed in the parallel modes, so `id` is the grouping key.

### `type:"batch"`, `action:"done"`

Fields: `type`, `action`. No `id`. Emitted once, after the whole run, by each of the five mode paths (RePKG_Re.Cli/Command/Batch.cs:63, :72, :80, :88, :95). A captured run of `mode: extract` on a 128-entry package, first lines and last two:

```text
{"id":"3577990983","type":"wallpaper","action":"start","total_entries":128}
{"id":"3577990983","type":"entry","entry":"effects/filmgrain/effect.json","pos":1,"total":128}
* Extracting: effects/filmgrain/effect.json
{"id":"3577990983","type":"wallpaper","action":"done"}
{"type":"batch","action":"done"}
```

Those lines were captured from the shipped exe. The third one is not JSON: human `* Extracting:` lines interleave with the events on the same stream, which is why the parser has to filter ([stdout vs stderr](#stdout-vs-stderr)).

### `type:"wallpaper"`, `action:"start"`

Fields: `id`, `type`, `action`, `total_entries`; plus `name` (project folder name) in `mode: pack` only (RePKG_Re.Cli/Command/Pack.cs:331-333). `total_entries` is the denominator for that wallpaper: filtered entry count in extract (RePKG_Re.Cli/Command/Batch.cs:236-242), package count in `inspect` (RePKG_Re.Cli/Command/InspectRunner.cs:64-65), entry count across the packages found in mpkg/pkg/pack.

`start` is published before any entry of that wallpaper is queued, because the caller builds its progress row when `start` arrives and an entry event first would move a bar whose state still says waiting (RePKG_Re.Cli/Command/Batch.cs:239-242). In pack the first progress callback is what makes the total known, so the denominator is accurate without a pre-walk of the directory (RePKG_Re.Cli/Command/Pack.cs:221-225, :204).

### `type:"wallpaper"`, `action:"done"`

Fields: `id`, `type`, `action`, plus `converted` in `mpkg`, `pkg` and `pack` on the success path. `converted` is the `|`-joined list of **file names** (not paths) written for that wallpaper (RePKG_Re.Cli/Command/MpkgRunner.cs:260-268, RePKG_Re.Cli/Command/PkgRunner.cs:101-102, RePKG_Re.Cli/Command/Pack.cs:217-218). Real line: `{"id":"1","type":"wallpaper","action":"done","converted":"demo.mpkg"}`.

The plain form (no `converted`) closes the early-exit paths — input not found, nothing to do, output directory uncreatable (RePKG_Re.Cli/Command/Batch.cs:380-381, RePKG_Re.Cli/Command/MpkgRunner.cs:529-530, RePKG_Re.Cli/Command/Pack.cs:335-336, RePKG_Re.Cli/Command/InspectRunner.cs:132-133). A wallpaper always gets exactly one `done`, including on failure: in extract the last worker to finish one of its entries fires it under an `Interlocked` counter (RePKG_Re.Cli/Command/Batch.cs:328-336); in mpkg a per-wallpaper group counter waits for all of its packages, since they finish on different threads and emitting per package would truncate `converted` (RePKG_Re.Cli/Command/MpkgRunner.cs:157-159).

### `type:"entry"`

Fields: `id`, `type`, `entry`, `pos`, `total`. `entry` is the entry path with forward slashes, or the entry being written for the packing modes. Emitted before the entry is processed, once per entry (RePKG_Re.Cli/Command/Batch.cs:256-260, RePKG_Re.Cli/Command/MpkgRunner.cs:409-411, RePKG_Re.Cli/Command/PkgRunner.cs:194-199, RePKG_Re.Cli/Command/Pack.cs:341-347).

`pos` semantics differ by mode, and this matters:

| Mode | `pos` behaviour |
| --- | --- |
| extract | strictly increasing from 1 per wallpaper; "one event per entry, no gaps" is a contract, asserted by `Batch_Entry_Events_Pos_Are_Contiguous_Serial` (RePKG_Re.Tests/BatchTests.cs:891) and used by the caller to name the entry it died on (RePKG_Re.Cli/Command/Batch.cs:254-258) |
| mpkg / pkg / pack | clamped to `total` (RePKG_Re.Cli/Command/MpkgRunner.cs:400-405, RePKG_Re.Cli/Command/PkgRunner.cs:197, RePKG_Re.Cli/Command/Pack.cs:345). The denominator counts only the input package's entries, while `project.json` and the preview are added during packing, so an unclamped counter would report over 100% |

So in the packing modes `pos` may repeat at the ceiling. Use it as a progress hint, not as an event count; the extract mode is the one where contiguity is guaranteed.

### `type:"error"`

Fields: `id`, `type`, `entry`, `msg`. One line per failure; the run continues. This is the only channel for per-entry problems, and it also carries converter warnings — the rewrite and skip reports that are not errors go to stdout as `*` lines instead, so that a routine note cannot look like a failure (RePKG_Re.Cli/Command/MpkgRunner.cs:383-389, RePKG_Re.Cli/Command/PkgRunner.cs:142-143, RePKG_Re.Cli/Command/Pack.cs:253-263, :198). Real line for a missing input:

```json
{"id":"x1","type":"error","entry":"C:/nope/missing","msg":"Input path not found"}
```

### `type:"inspect"` — 25 fields, one per package

Emitted for `mode: inspect` only, after that wallpaper's `start` and before its `done` (RePKG_Re.Cli/Command/InspectRunner.cs:89-115). Real output for a 4-entry test package:

```json
{"id":"1","type":"inspect","file":"C:\\...\\.hermes\\serve-test\\test.pkg","entries":4,"bytes":52,"tex":1,"texBytes":14,"passthrough":0,"dxt":0,"dxtBytes":0,"raw":0,"mask":0,"video":0,"noimages":0,"unreadable":1,"audio":0,"audioBytes":0,"scene":false,"reduction":2,"etc2":true,"shrinkDx":false,"dematerialize":true,"wouldReduce":0,"largestTex":14,"failed":false}
```

| Field | Type | Field | Type |
| --- | --- | --- | --- |
| `id` | string (echoed) | `dxt` | int (DXT payloads) |
| `type` | `"inspect"` | `dxtBytes` | long |
| `file` | string (as resolved) | `raw` | int |
| `entries` | int | `mask` | int |
| `bytes` | long (sum of entry lengths) | `video` | int |
| `tex` | int | `noimages` | int (no TEX container) |
| `texBytes` | long | `unreadable` | int |
| `passthrough` | int (PNG/JPEG blob) | `audio` | int |
| `audioBytes` | long | `scene` | bool (`scene.json` present) |
| `reduction` | int (normalised) | `failed` | bool |
| `etc2` | bool (normalised) | `shrinkDx` | bool (normalised) |
| `dematerialize` | bool | `wouldReduce` | int (entries this tier actually touches) |
| `largestTex` | long | | |

`reduction`/`etc2`/`shrinkDx`/`dematerialize` are the values after the parent-switch normalisation, so a probe never reports a tier that cannot act. `wouldReduce` is the whole reason the mode exists: a wallpaper of DXT5 textures at 4× produces the same bytes as at 1×, and the copy-verbatim path says nothing while doing it, so `缩小 0` alone cannot distinguish "nothing to scale" from "switch not on" (RePKG_Re.Cli/Command/InspectRunner.cs:9-18). Three numbers read together answer it: material mix, tier, `wouldReduce`. `failed` mirrors the accompanying `error` event for that package (:76-83).

### extract-only shapes (`extract` command, not batch)

`mode: extract` in a batch is the multi-wallpaper protocol. The standalone `extract` command shares `ExtractContext` and emits shapes with **no `id`**, which a batch parser must not expect:

| Line | Source |
| --- | --- |
| `{"type":"wallpaper","action":"start","total_entries":N}` | RePKG_Re.Cli/Command/ExtractContext.cs:341 and :382 |
| `{"pos":N,"total":M}` — bare progress, no `type` field | RePKG_Re.Cli/Command/ExtractContext.cs:346 and :392 |
| `{"type":"entry","pos":N,"total":M,"action":"converting","entry":"…"}` | RePKG_Re.Cli/Command/ExtractContext.cs:585 |

The `converting` line interpolates the path directly instead of going through the escaping helper, so a path containing `"` or `\` yields invalid JSON on that line only (RePKG_Re.Cli/Command/ExtractContext.cs:585, compare the helper at RePKG_Re.Core/Json/LegacyJson.cs:229-249). Batch paths always pass an `eventId`, so they use the escaped `error` shape (RePKG_Re.Cli/Command/ExtractContext.cs:619-628).

## stdout vs stderr

stdout is the event channel, but it is not free of human text; stderr never carries an event. So the parsing rule for a caller is: **treat only lines that begin with `{` as protocol; everything else is decoration.** The code states that rule at the points where it writes decoration (RePKG_Re.Cli/Command/MpkgRunner.cs:383-384, RePKG_Re.Cli/Command/InspectRunner.cs:117, RePKG_Re.Cli/Command/Pack.cs:255-256).

| Stream | Content |
| --- | --- |
| stdout | all JSON events; `* Extracting:` / `* Copying:` / `* Skipping…` (RePKG_Re.Cli/Command/ExtractContext.cs:572, :427, :423); `* Reading: <tex>` (RePKG_Re.Cli/Command/ExtractContext.cs:675); `### Extracting package:` headers (RePKG_Re.Cli/Command/ExtractContext.cs:318, :365); mpkg/pkg/pack summary and detail lines (RePKG_Re.Cli/Command/MpkgRunner.cs:79-92, :378-386; RePKG_Re.Cli/Command/PkgRunner.cs:137-140); `* inspect …` readings (RePKG_Re.Cli/Command/InspectRunner.cs:119-124); `Done` (RePKG_Re.Cli/Command/ExtractContext.cs:113, :123) |
| stderr | the gate reading `* gate: avail=…MB (…) threads=… (…)` (RePKG_Re.Cli/Command/Batch.cs:49-53); `* mpkg workers=… packages=…` (RePKG_Re.Cli/Command/MpkgRunner.cs:66-67); `* Memory trim failed:` (RePKG_Re.Cli/Command/Batch.cs:371); every manifest error and deprecation warning (RePKG_Re.Cli/Command/BatchManifest.cs:44, :58, :178-184, :194-237); invalid `--dxt` (RePKG_Re.Cli/Cli/CliBuilder.cs:84); invalid `--filter-effect-images` (RePKG_Re.Cli/Command/ExtractContext.cs:58-59); info's three argument errors (RePKG_Re.Cli/Command/Info.cs:51, :59, :83) |

The gate line goes to stderr for the same reason as every other diagnostic here: stdout is reserved for events (RePKG_Re.Cli/Command/Batch.cs:49-50). It is also the only way to tell whether the memory gate is reading the container's limit or the host's.

## Worker model

extract-mode batch runs a single global entry queue with N workers (RePKG_Re.Cli/Command/Batch.cs:99-105).

- The `BlockingCollection<BatchEntryItem>` is **unbounded** and FIFO. Unbounded is acceptable because a queued item holds metadata only — path, offset, length, about 100 bytes — never entry bytes; the memory bound comes from the worker count instead, since entries in flight are at most `workers × one entry` (RePKG_Re.Cli/Command/Batch.cs:100-102, :124-127, RePKG_Re.Cli/Command/Batch.cs:384-401).
- Granularity is one entry, so a wallpaper with thousands of entries keeps every worker busy; a whole-wallpaper task would idle the rest behind one big package.
- Because queueing is per wallpaper and consumption is FIFO, one large wallpaper stalls everything behind it — head-of-line blocking comes from the ordering itself, not from worker startup (RePKG_Re.Cli/Command/Batch.cs:125-126).
- `ThreadPool.SetMinThreads(_threads, _threads)` is called once at the top of `Run` (RePKG_Re.Cli/Command/Batch.cs:120-122). The comment still reasons about the slow-thread-pool ramp of a `net472` host; the project targets net10.0, so the wording is a leftover, but the call is still what makes the first seconds reach the requested concurrency.
- Workers start **before** queueing, so entries of the first package are picked up while the next package's table is still being parsed — there is no longer a "parse everything, then extract" stall. The old order existed only to stop a bounded queue from filling; after unbounding it, that reason no longer applies (RePKG_Re.Cli/Command/Batch.cs:136-141).
- `queue.CompleteAdding()` is in a `finally`, because if queueing throws and completion is never signalled, `GetConsumingEnumerable` never ends and the `Task.WaitAll` below it hangs (RePKG_Re.Cli/Command/Batch.cs:143-155).
- Each wallpaper's entries are collected locally and published only after its `total` is known, its state registered and its `start` sent, so a worker can never receive an item whose state does not exist yet (RePKG_Re.Cli/Command/Batch.cs:163-167, :236-245).
- TEX-conversion entries ask a memory gate for an estimate before processing; raw copies rely on the worker cap alone (RePKG_Re.Cli/Command/Batch.cs:268-289). At each wallpaper boundary the run tries to compact the LOH, collect twice and trim the working set, throttled to one attempt per 5 seconds so that a batch of small wallpapers does not pay for it (RePKG_Re.Cli/Command/Batch.cs:328-353).

The packing modes are a different shape: `MpkgRunner` fans entry production over workers capped at 16, because each worker may hold a ~250 MB in-progress payload, and serialises the writes (RePKG_Re.Cli/Command/MpkgRunner.cs:29-33, :47-54); all stdout writes go through one lock, since `Console.WriteLine` guarantees a line is not interleaved but does not guarantee that two writes belonging to one line stay together (RePKG_Re.Cli/Command/MpkgRunner.cs:35-40, :518-524). `pkg` and `pack` cap wallpaper-level concurrency at 2, and `inspect` uses the caller's thread count unchanged because it writes nothing (RePKG_Re.Cli/Command/PkgRunner.cs:21, RePKG_Re.Cli/Command/Pack.cs:134-151, RePKG_Re.Cli/Command/Batch.cs:84-89). Details in [Memory and Threading](Memory-And-Threading).

## Cancellation

`Console.CancelKeyPress` is swallowed: `RepkgCli.Closing` is set and `e.Cancel = true` stops the runtime from terminating the process (RePKG_Re.Cli/RepkgCli.cs:37-42). The flag is then polled at five entry boundaries, each of which calls `Environment.Exit(0)`:

| Site | Point in the pipeline |
| --- | --- |
| RePKG_Re.Cli/Command/ExtractContext.cs:519-520 | before extracting one entry |
| RePKG_Re.Cli/Command/ExtractContext.cs:672-673 | before loading one TEX blob |
| RePKG_Re.Cli/Command/MpkgRunner.cs:303 | before emitting one packed entry |
| RePKG_Re.Cli/Command/PkgRunner.cs:131-132 | before emitting one reverse-converted entry |
| RePKG_Re.Cli/Command/Pack.cs:242 | before writing one entry of a new package |

So a Ctrl+C exits cooperatively, between entries, with code 0 and no `batch done`. Note that exit 0 here means "stopped", not "completed" — the caller can only tell the two apart from whether the `{"type":"batch","action":"done"}` line arrived. That is the only path where exit 0 is misleading, and it is not reachable from the parent process: WE Tool terminates the child with `Process.Kill` (in the parent repo, `WE Tool/Service/RepkgCliService.cs:116`, `:312`, `:831`), so `CancelKeyPress` never fires and this machinery only serves a human at a console.

## Integration advice

1. Decide success from the event stream, not the exit code. Require `{"type":"batch","action":"done"}` as the completion signal, count `type:"error"` events per `id` for the failure detail, and treat "no `batch done`" as a crash. Exit 0 without that line means the process died or was cancelled; exit 1 means the manifest or an argument was rejected and nothing ran, with the reason on stderr. Per-entry and per-wallpaper errors never raise the exit code (RePKG_Re.Cli/Cli/CliBuilder.cs:265).
2. Give every wallpaper a unique `id` and key all state on it: lines from concurrent wallpapers interleave, and `entry`/`pos` restart per wallpaper.
3. Set UTF-8 on both ends. `Console.OutputEncoding = Encoding.UTF8` inside the child (RePKG_Re.Cli/RepkgCli.cs:20-22, RePKG_Re.Cli/Command/Batch.cs:34-35) only fixes what is written; the parent must also decode with UTF-8, i.e. `StandardOutputEncoding` and `StandardErrorEncoding` (as done in the parent repo at `WE Tool/Service/RepkgCliService.cs:276-277` and `:685-688`). Otherwise entry names in Chinese arrive as mojibake — the specific corruption recorded in the source is 恶魔 → 榄旂帇.
4. Filter on `{`. Human `*` lines share stdout with events; JSON-in-a-line parsing that does not filter throws on the decoration.
5. Expect `msg` text to be partly Chinese (`--dxt` and `preset` messages are written in Chinese: RePKG_Re.Cli/Command/Pack.cs:70, RePKG_Re.Cli/Command/BatchManifest.cs:307, :335, :437). Match on event `type` and, if needed, on `entry`; never on message wording.
6. Do not assume the tool restarts itself. The crash-restart loop, including "second strike skips this wallpaper" and the three-attempt ceiling, is owned by the caller and deliberately lives behind the process boundary (parent repo, `WE Tool/Service/RepkgChild.cs:12-14`). A child that dies mid-batch leaves a partially written wallpaper: `done` per wallpaper is what tells you which ones were touched.
7. Re-send one wallpaper per retry, not the whole manifest: `overwrite: false` makes finished files and packages skip rather than duplicate (RePKG_Re.Cli/Command/PkgRunner.cs:109-116, RePKG_Re.Cli/Command/Pack.cs:268-270).
8. `output` may be created by the run; `input` must already exist or that wallpaper closes with an `error` plus `done` (RePKG_Re.Cli/Command/Batch.cs:184-189).

## Related

- [CLI Reference](CLI-Reference)
- [Batch Modes](Batch-Modes)
- [MPKG Round Trip](MPKG-Round-Trip)
- [Pack Mode](Pack-Mode)
- [Memory and Threading](Memory-And-Threading)
