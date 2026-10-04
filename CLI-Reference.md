# CLI Reference

**English** | [简体中文](CLI-Reference-zh)

This page documents the command surface as the code defines it. `RePKG_Re.Cli/Cli/CliBuilder.cs` is the only authority; the README is a summary and drifts (see [Where the README and the code disagree](#where-the-readme-and-the-code-disagree)). It is written for callers that spawn the tool as a process, where a wrong option name or a misread exit code costs a debugging session.

## Command tree

`BuildRoot()` creates the root command (`Description: RePKG - Wallpaper Engine pkg extractor / tex converter`) and adds four subcommands in this order: `extract`, `info`, `batch`, `pack` (RePKG_Re.Cli/Cli/CliBuilder.cs:19-29). `--help` lists them in registration order.

No `root.Name` is set anywhere. System.CommandLine falls back to the host entry-assembly name, so the Usage line reads `RePKG_Re [command] [options]` from the standalone exe (RePKG_Re/Program.cs:11 forwards `Main` to the library) and `WE_Tool [command] [options]` when the same library is compiled into WE Tool, whose assembly name is `WE_Tool` (`WE Tool/WE Tool.csproj:292` in the parent repo). Parsing does not depend on this name; only the rendered help does.

Root-level switches come from the SDK, not from this repo: `-?, -h, --help` and `--version`. Invoking with no arguments exits 1 (observed behaviour of the built exe).

## extract

`extract <input>` — `<input>` is `Argument<string>`, described as "Path to a PKG/TEX file, or to a directory" (RePKG_Re.Cli/Cli/CliBuilder.cs:111). 20 options, declared at RePKG_Re.Cli/Cli/CliBuilder.cs:114-165. `Type` is the generic argument of the builder helper: `Opt<T>` for value options, `Option<bool>` for switches (RePKG_Re.Cli/Cli/CliBuilder.cs:274-290).

| Option | Short | Type | Default in help | Metavar |
| --- | --- | --- | --- | --- |
| `--output` | `-o` | `Opt<string>` | `./output` | `<DIR>` |
| `--ignoreexts` | `-i` | `Opt<string>` | none | `<EXTS>` |
| `--onlyexts` | `-e` | `Opt<string>` | none | `<EXTS>` |
| `--output-ignoreexts` | `-I` | `Opt<string>` | none | `<EXTS>` |
| `--output-onlyexts` | `-E` | `Opt<string>` | none | `<EXTS>` |
| `--tex` | `-t` | `bool` | `false` | — |
| `--singledir` | `-s` | `bool` | `false` | — |
| `--recursive` | `-r` | `bool` | `false` | — |
| `--copyproject` | `-c` | `bool` | `false` | — |
| `--usename` | `-n` | `bool` | `false` | — |
| `--no-tex-convert` | — | `bool` | `false` | — |
| `--only-tex-images` | `-p` | `bool` | `false` | — |
| `--filter-effect-images` | — | `Opt<double>` | `0` | `<PERCENT>` |
| `--onlypaths` | — | `Opt<string>` | none | `<PREFIXES>` |
| `--ignorepaths` | — | `Opt<string>` | none | `<PREFIXES>` |
| `--paths-depth` | — | `Opt<int>` | `0` | `<N>` |
| `--overwrite` | — | `bool` | `false` | — |
| `--lazy` | — | `bool` | `false` | — |
| `--max-entry-size` | — | `Opt<long>` | `0` | `<KB>` |
| `--min-entry-size` | — | `Opt<long>` | `0` | `<KB>` |

Only `--output` shows `[default: ./output]` in help, because help prints a default only when a `DefaultValueFactory` is declared (RePKG_Re.Cli/Cli/CliBuilder.cs:115-116). The value is then written a second time as the handler's `?? "./output"` fallback (RePKG_Re.Cli/Cli/CliBuilder.cs:172); the file-level comment states that both places must move together (RePKG_Re.Cli/Cli/CliBuilder.cs:12-14). Everything else carries no declared default and lands on the type's zero value or `null`. Switches take no argument and print no metavar (RePKG_Re.Cli/Cli/CliBuilder.cs:272-273).

The extension and directory-prefix filters (`--ignoreexts`, `--onlyexts`, `--output-ignoreexts`, `--output-onlyexts`, `--onlypaths`, `--ignorepaths`) are comma-delimited inside one string value, not repeatable options; `--excludepaths` and `--projectinfo` work the same way (RePKG_Re.Cli/Command/Pack.cs:55, RePKG_Re.Cli/Command/Info.cs:39). None of them are split by the parser — each consumer splits on `,` itself.

## info

`info <input>` (RePKG_Re.Cli/Cli/CliBuilder.cs:203). Options at RePKG_Re.Cli/Cli/CliBuilder.cs:206-216.

| Option | Short | Type | Default in help | Metavar |
| --- | --- | --- | --- | --- |
| `--sort` | `-s` | `bool` | `false` | — |
| `--sortby` | `-b` | `Opt<string>` | `name` | `<KEY>` |
| `--tex` | `-t` | `bool` | `false` | — |
| `--projectinfo` | `-p` | `Opt<string>` | none | `<KEYS>` |
| `--printentries` | `-e` | `bool` | `false` | — |
| `--title-filter` | — | `Opt<string>` | none | `<TEXT>` |

`--sortby` is the other doubly-declared default: `DefaultValueFactory = _ => "name"` (RePKG_Re.Cli/Cli/CliBuilder.cs:209-210) plus the handler's `?? "name"` (RePKG_Re.Cli/Cli/CliBuilder.cs:230). Unrecognised values are not rejected; the help text says they fall back to `name` (RePKG_Re.Cli/Cli/CliBuilder.cs:207-208).

## batch

`batch` takes no positional argument. Two options (RePKG_Re.Cli/Cli/CliBuilder.cs:245-256).

| Option | Short | Type | Default | Metavar |
| --- | --- | --- | --- | --- |
| `--manifest` | `-m` | `Option<string>`, `Required = true` | — | `<FILE>` |
| `--threads` | `-t` | `Opt<int>` | `0` | `<N>` |

`--manifest` is the only required option in the whole tree; help renders it as `-m, --manifest <FILE> (REQUIRED)`. Its description points at "README, section batch" (RePKG_Re.Cli/Cli/CliBuilder.cs:247); the schema actually lives under the README heading `#### Manifest schema`, and the authoritative description is [Batch Protocol](Batch-Protocol).

`--threads 0` does not mean "one thread per core". Resolution order is: command line if `> 0`, else `manifest.threads` if `> 0`, else physical core count (RePKG_Re.Cli/Command/Batch.cs:39-47). The help text was corrected to say exactly that, and the code comment records that the previous wording ("0 = CPU core count") did not match the implementation (RePKG_Re.Cli/Cli/CliBuilder.cs:252-255). The chosen source is echoed on stderr in the gate line (RePKG_Re.Cli/Command/Batch.cs:51-53).

## pack

`pack <input>` — "Wallpaper project directory (the one holding project.json), or a parent of several" (RePKG_Re.Cli/Cli/CliBuilder.cs:41-44). Options at RePKG_Re.Cli/Cli/CliBuilder.cs:47-62.

| Option | Short | Type | Default in help | Metavar |
| --- | --- | --- | --- | --- |
| `--output` | `-o` | `Opt<string>` | `./output` | `<DIR>` |
| `--name` | `-n` | `Opt<string>` | project folder name (text only) | `<NAME>` |
| `--magic` | — | `Opt<string>` | `PKGV0018` (text only) | `<MAGIC>` |
| `--overwrite` | — | `bool` | `false` | — |
| `--keep-source-images` | — | `bool` | `false` | — |
| `--no-tex-encode` | — | `bool` | `false` | — |
| `--dxt` | — | `Opt<string>` | `null` (passthrough) | `<FORMAT>` |
| `--no-loose-metadata` | — | `bool` | `false` | — |
| `--excludepaths` | — | `Opt<string>` | none | `<PREFIXES>` |

`--name` and `--magic` only advertise their defaults inside the help sentence; no `DefaultValueFactory` is declared, so the values are resolved downstream — `Magic` gets `PKGV0018` when blank (RePKG_Re.Cli/Command/Pack.cs:52), `./output` is rebuilt from the current directory when empty (RePKG_Re.Cli/Command/Pack.cs:99-101), and `-n` is ignored when the input resolves to several projects, because one name would collide every package into the same file (RePKG_Re.Cli/Command/Pack.cs:107-108).

## Where values get normalised

Value normalisation happens after parsing, in the consumers, not in the option model:

| Input | Transform | Source |
| --- | --- | --- |
| `--ignoreexts` / `--onlyexts` / `--output-ignoreexts` / `--output-onlyexts` | split on `,`, prepend `.` when missing | RePKG_Re.Cli/Command/ExtractContext.cs:126-136 (called at :68-82) |
| `--onlypaths` / `--ignorepaths` | split on `,`, trim, `\` → `/`, strip trailing `/`, drop empty segments | RePKG_Re.Cli/Command/ExtractContext.cs:138-151 (called at :84-90) |
| `--output` empty | replaced with the current working directory | RePKG_Re.Cli/Command/ExtractContext.cs:63-66 |
| `--dxt` / `options.packDxt` | `dxt1\|1\|dxt3\|3\|dxt5\|5`, case- and space-insensitive; anything else throws | RePKG_Re.Cli/Command/Pack.cs:61-72 |
| manifest `preset` | trimmed, `×` accepted as `x`, case-insensitive; only `1x`/`2x`/`4x` | RePKG_Re.Cli/Command/BatchManifest.cs:420-431 |
| manifest key names | matched case-insensitively (`onlyPaths` = `onlypaths`) | RePKG_Re.Core/Json/LegacyJson.cs:50-67 |

`--dxt` and `options.packDxt` share `PackOptions.ParseDxt`, so the CLI and the manifest reject the same set with the same message (RePKG_Re.Cli/Command/Pack.cs:60-72, RePKG_Re.Cli/Command/BatchManifest.cs:137).

## Process startup side effects

`RepkgCli.Run` does three things before parsing (RePKG_Re.Cli/RepkgCli.cs:18-35):

1. `Console.OutputEncoding = Encoding.UTF8` (:22). Without it, redirected output is written in the system ANSI code page (GBK on a Chinese Windows), and non-ASCII entry names arrive at the parent garbled (恶魔 → 榄旂帇). `Batch.Action` sets it again for the batch path (:34-35).
2. `CultureInfo.CurrentUICulture = CultureInfo.InvariantCulture` (:28). The reason is recorded at :23-27: System.CommandLine ships `zh-Hans` satellite resources and picks its chrome strings from the UI language, while every command and option description in this repo is hand-written English. Leaving it alone yields a mixed-language screen, output that changes with the machine's display language, and Chinese-side punctuation bugs (a doubled full stop in `未提供必需的命令。.` and mismatched quotes in `未识别命令或参数"'x'".`). Only `CurrentUICulture` is touched, so number formatting is unaffected.
3. `Console.CancelKeyPress += Cancel` (:29). The handler sets `RepkgCli.Closing`, returns `e.Cancel = true` — swallowing the default terminate — and prints `Terminating...` (RePKG_Re.Cli/RepkgCli.cs:37-42). What `Closing` does is described in [Batch Protocol](Batch-Protocol).

Note that the invariance applies to SDK strings only. `ParseDxt`'s own message is Chinese by design (RePKG_Re.Cli/Command/Pack.cs:70), so callers must match exit codes, not message text.

## Exit codes

The design point: per-entry and per-wallpaper failures are reported as events and never change the exit code. Exit codes carry only argument-level errors. The consequence for a caller is in [Batch Protocol](Batch-Protocol) — an exit code of 0 is not a success signal.

### extract

| Situation | Exit | Source |
| --- | --- | --- |
| handler returns, however many entries failed | `0` | RePKG_Re.Cli/Cli/CliBuilder.cs:193 |
| `--filter-effect-images` outside 0-100 | `1` | RePKG_Re.Cli/Command/ExtractContext.cs:56-61 |
| exception escaping `Extract.Action` (corrupt package) | `1` + raw stack trace on stderr | call site without a try/catch: RePKG_Re.Cli/Cli/CliBuilder.cs:169 |

The handler body is a straight-line `return 0` after `Extract.Action`, so a run whose entries all failed still exits 0. The last row was reproduced with the shipped exe on a truncated package: the exception is not converted into an event, and exit code 1 comes from System.CommandLine's default exception handling rather than from this repo. Missing input, by contrast, prints `Input file not found` and still exits 0.

### info

The only command whose handler returns a computed code (RePKG_Re.Cli/Cli/CliBuilder.cs:225-235 → `Info.Action`).

| Situation | Exit | Source |
| --- | --- | --- |
| input blank | `1` | RePKG_Re.Cli/Command/Info.cs:52 |
| input path unparseable as a path | `1` | RePKG_Re.Cli/Command/Info.cs:60 |
| input does not exist | `1` | RePKG_Re.Cli/Command/Info.cs:84 |
| at least one file failed to parse | `1` | RePKG_Re.Cli/Command/Info.cs:67 and :78 |
| everything parsed | `0` | RePKG_Re.Cli/Command/Info.cs:67 and :78 |

`_errorCount` is incremented once per failed package, texture, or unrecognised extension (RePKG_Re.Cli/Command/Info.cs:123, :173, :231). Those three messages go to stdout, not stderr (same lines).

### batch

| Situation | Exit | Source |
| --- | --- | --- |
| batch runs to completion | `0` | RePKG_Re.Cli/Cli/CliBuilder.cs:265 |
| manifest file missing | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:45 |
| manifest unreadable, or an illegal `preset` / `packDxt` | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:59 |
| unknown `mode` | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:195 |
| `threads < 0` | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:201 |
| `wallpapers` missing or empty | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:207 |
| an entry missing `id`/`input`/`output` | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:219 |
| per-entry mpkg options invalid | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:238 |
| output directory cannot be created (extract mode) | `1` + stack trace, no `wallpaper done` | RePKG_Re.Cli/Command/Batch.cs:235 |

That is seven `Environment.Exit(1)` sites in the loader and validator, plus the last row: `EnqueueWallpaper` calls `Directory.CreateDirectory(wallpaper.Output)` outside any try/catch, so an invalid or unwritable output path aborts the whole process. Reproduced with the shipped exe. The mpkg, pkg and pack runners do route that same failure into an `error` event (RePKG_Re.Cli/Command/MpkgRunner.cs:150-152, RePKG_Re.Cli/Command/Pack.cs:177-179).

### pack

| Situation | Exit | Source |
| --- | --- | --- |
| handler returns | `0` | RePKG_Re.Cli/Cli/CliBuilder.cs:101 |
| illegal `--dxt` | `1` + one line on stderr, nothing packed | RePKG_Re.Cli/Cli/CliBuilder.cs:79-86 |

The comment at :83 states the rule: an illegal `--dxt` is an argument error, so it never enters the executor. Blank or unmatched input is different — `Input directory required` and `No wallpaper project found (...)` are printed to stdout and the command still exits 0 (RePKG_Re.Cli/Command/Pack.cs:86-97).

## `--version`

`<Version>0.5.4</Version>` is the only version setting in the repo (RePKG_Re.Cli/RePKG_Re.Cli.csproj:7, mirrored in RePKG_Re/RePKG_Re.csproj:8). The built exe prints `0.5.4+59ddef324250e12ee3289841b0f7c8ecc8bd1360`, which is `AssemblyInformationalVersion`, and the generated attribute in `obj/` carries the same shape. Nothing in the repo sets `SourceRevisionId` or `IncludeSourceRevisionInInformationalVersion` — a search across all `.csproj` and `.props` files returns no hit — so the commit suffix is the .NET SDK's own default, and it only appears when the build runs from a git checkout. The README states the commit is printed (README.md:41) without saying where it comes from; do not treat its presence as something this repo guarantees, and do not parse it as a build identity for a release, since a source-zip build yields a bare `0.5.4`.

## Where the README and the code disagree

- README.md:104 claims "stdout carries nothing but those events". True for the gate line only. In `mode: extract` the events interleave with `* Extracting: <path>` lines (RePKG_Re.Cli/Command/ExtractContext.cs:572); mpkg adds `* mpkg <src> → <target> …` and per-file shader-rewrite lines on stdout (RePKG_Re.Cli/Command/MpkgRunner.cs:378-386); pkg and pack print summary lines too (RePKG_Re.Cli/Command/PkgRunner.cs:115, :137-140); inspect prints a human reading next to its event (RePKG_Re.Cli/Command/InspectRunner.cs:119-124). A caller must filter, and the rule is in [Batch Protocol](Batch-Protocol).
- README.md:87 says info's failing files are "named on stderr / reported inline". The three argument-level errors are stderr (RePKG_Re.Cli/Command/Info.cs:51, :59, :83); the per-file failures that actually raise the exit code are stdout (RePKG_Re.Cli/Command/Info.cs:122, :172, :230).
- README.md:40 lists `extract --help`, `info --help`, `batch --help`; `pack --help` exists and is complete.
- `--dxt`'s own help text lists only `dxt1, dxt3, dxt5` (RePKG_Re.Cli/Cli/CliBuilder.cs:56-59) while the parser also accepts `1`, `3`, `5` (RePKG_Re.Cli/Command/Pack.cs:66-68). The README is right here (README.md:118); the help string is the incomplete one.
- `batch --manifest`'s help says "schema: README, section batch" (RePKG_Re.Cli/Cli/CliBuilder.cs:247); the schema table sits under `#### Manifest schema`.
- The README does not mention extract's non-zero exit for a bad `--filter-effect-images` (RePKG_Re.Cli/Command/ExtractContext.cs:56-61), nor batch's stack-trace path (RePKG_Re.Cli/Command/Batch.cs:235).

## Related

- [Batch Protocol](Batch-Protocol)
- [Batch Modes](Batch-Modes)
- [Pack Mode](Pack-Mode)
- [Memory and Threading](Memory-And-Threading)
- [Architecture](Architecture)
