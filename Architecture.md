# Architecture

**English** | [简体中文](Architecture-zh)

How the four projects fit together, which layer is allowed to know what, and where the
process boundary is — the three questions you need answered before changing anything that
crosses a module.

For what the tool does, the README is the entry point. This page is about the code shape.

## Four projects, one dependency direction

```
RePKG_Re.Core      ← no dependencies at all (not even a package reference)
        ↑
RePKG_Re.Application   ← K4os.Compression.LZ4 1.3.8, SixLabors.ImageSharp 2.1.13
        ↑
RePKG_Re.Cli       ← System.CommandLine 2.0.10
        ↑
RePKG_Re           ← the console shell, 13 lines
```

| Project | Role | Evidence |
| --- | --- | --- |
| `RePKG_Re.Core` | Data model, enums, pure functions, interfaces. **No `BinaryReader`/`BinaryWriter` field code anywhere in it.** | `RePKG_Re.Core/RePKG_Re.Core.csproj` (no `PackageReference`, no `ProjectReference`) |
| `RePKG_Re.Application` | Every reader and writer, all pixel work, image/GIF encoding, the package converters | `RePKG_Re.Application/RePKG_Re.Application.csproj:14,18-19` |
| `RePKG_Re.Cli` | Command tree, option normalisation, batch runner and the five mode executors, OS/procfs helpers | `RePKG_Re.Cli/RePKG_Re.Cli.csproj:13-14,18` |
| `RePKG_Re` | Stand executable: `Main(args) => RepkgCli.Run(args)` | `RePKG_Re/Program.cs:11`, `RePKG_Re/RePKG_Re.csproj:31` |

`RePKG_Re.Cli` references `Application` **and** `Core` directly
(`RePKG_Re.Cli.csproj:13-14`), so the dependency graph is a diamond, not a chain.

The test project references `Application` and `Cli`, not the executable
(`RePKG_Re.Tests/RePKG_Re.Tests.csproj:16-17`) — tests call `ExtractContext` and
`BatchManifest` in-process, which is why there is no need for a test-only seam.

### Why `Cli` is a separate library

So a host application can compile the whole CLI into its own executable instead of shipping
a second binary. That is exactly what WE Tool does (see
[Two hosts](#two-hosts-one-command-tree)). The split is internal structure only: the
standalone `RePKG_Re.exe` behaves the same as it did before it.

## How a reader gets built

Interfaces live in `Core`, implementations in `Application`, and there are two assembly
styles side by side:

- **TEX**: a static `Default` property per top-level reader/writer
  (`RePKG_Re.Application/Texture/TexReader.cs:24-36`,
  `RePKG_Re.Application/Texture/Writer/TexWriter.cs:24-35`). Note what it actually is: the getter
  `new`s the whole chain every time it is read — header reader → mipmap decompressor →
  image reader → container reader → frame reader → the composed `TexReader`. It is a
  factory shaped like a singleton, and each call site keeps the instance it asked for
  (`RePKG_Re.Cli/Command/ExtractContext.cs:92`).
- **Every component below the top level**: constructor injection
  (`TexReader.cs:14-22`, `RePKG_Re.Application/Texture/TexImageReader.cs:14-17`,
  `TexImageContainerReader.cs:15-18`).
- **PKG**: no `Default` at all — callers `new PackageReader()` themselves
  (`RePKG_Re.Cli/Command/ExtractContext.cs:95`, `RePKG_Re.Cli/Command/Info.cs:27`).

`Core` is reachable without any of this: `Tex`, `TexHeader`, `PackageEntry`, the enums and
the pure helpers (`TexMipmapFormatGetter`, `MipmapFormatExtensions`, `EnumExtensions`) are
usable with no `Application` reference, which is what keeps the format spec readable as code.

## Two hosts, one command tree

`RePKG_Re.Cli/RepkgCli.cs:14-35` is the whole public surface a host needs:

```csharp
public static class RepkgCli
{
    public static bool Closing;          // :16
    public static int Run(string[] args); // :18
}
```

`Run` sets `Console.OutputEncoding = UTF8` (`:22`), pins `CurrentUICulture` to invariant so
help text is always English regardless of machine locale (`:23-28`), subscribes to
`CancelKeyPress` (`:29`), then builds the command tree and invokes it (`:31-34`).

| Host | How it enters | Where |
| --- | --- | --- |
| `RePKG_Re.exe` (this repo's releases) | `Program.Main` → `RepkgCli.Run(args)` | `RePKG_Re/Program.cs:11` |
| `WE_Tool.exe` (the UI front-end) | first argument `--repkg`, dispatched **before** the XAML runtime starts, switch stripped, remainder handed to the same `Run` | `WE Tool/Program.cs:20-21`, `WE Tool/Service/RepkgChild.cs:19,24-35` |

The WE Tool side reaches the same code because it `ProjectReference`s `RePKG_Re.Cli` into
its own NativeAOT build. **One command tree, one set of tests, two executables** — there is
no second implementation that can drift.

The process boundary is deliberate, not leftover. The comment at
`WE Tool/Service/RepkgChild.cs:12-14` names the three things that need a separate process:
the crash-restart loop (skip a wallpaper on its second consecutive crash, give up after
three), `Stop()`'s `Kill`, and the working-set trim at wallpaper boundaries — folding the
backend into the UI process would remove the host for the first two and would hand the
third one the interface's memory as well.

## A request, end to end

**`extract <file.pkg>`** — `CliBuilder` sets the option values (`RePKG_Re.Cli/Cli/CliBuilder.cs:109-193`),
`ExtractContext.Run` dispatches on whether the input is a file or a directory
(`RePKG_Re.Cli/Command/ExtractContext.cs:99-110`), the table is parsed
(`PackageReader.ReadFrom`, or `ExtractContext.ParsePkgEntriesTable` under `--lazy`,
`:251-275`), each entry is filtered twice (pre-parse by extension/path, post-convert by
output extension), and `.tex` entries go through `TexReader.Default` →
`TexToImageConverter` ([Texture decoding](Texture-Decoding)).

**`batch --manifest m.json`** — `BatchManifest.Load` parses and validates, `Batch.Action`
picks an executor by `mode` and reports one startup reading line to stderr
(`RePKG_Re.Cli/Command/Batch.cs:37-53`), then a mode-specific runner drives the work
([Batch modes](Batch-Modes), [Batch protocol](Batch-Protocol)).

**`mode: pack`** — no package is read at all: the plan comes from a directory walk
(`RePKG_Re.Application/Package/LoosePackageBuilder.cs:180-215`), the container is written in
one pass with rows patched afterwards, and the invariant is
`header + Σ length == file size` ([PKG format](PKG-Format), [Pack mode](Pack-Mode)).

## Concurrency shape

Two different models coexist, and the difference is dictated by the output:

- **Unpacking (`extract` mode)** fans *entries* out to a global FIFO
  `BlockingCollection` with one worker per thread, so a single large package uses every core
  (`RePKG_Re.Cli/Command/Batch.cs:118-161`).
- **Packing (`mpkg`/`pkg`/`pack`) produces one file**, with entries written in table order
  and offsets patched afterwards. Writing cannot be distributed, so these executors
  parallelise the *computation* and collect each package on a single committing thread
  (the reason is spelled out at `RePKG_Re.Cli/Command/Batch.cs:56-60`).

The memory gate only applies to TEX conversion work, because that is where the large
allocations are; raw byte copies are bounded by the worker count alone. Details, numbers and
the per-platform sampling behind it: [Memory and threading](Memory-And-Threading).

## Cancellation

`RepkgCli.Closing` is a plain public static bool, set by the Ctrl+C handler
(`RePKG_Re.Cli/RepkgCli.cs:16,39`, which also sets `e.Cancel = true` so the CLR does not
terminate the process itself). It is polled at five points, each of which then calls
`Environment.Exit(0)`:

| Check | File:line |
| --- | --- |
| before writing an entry | `RePKG_Re.Cli/Command/ExtractContext.cs:519` |
| before loading a TEX | `RePKG_Re.Cli/Command/ExtractContext.cs:672` |
| per entry, mpkg path | `RePKG_Re.Cli/Command/MpkgRunner.cs:303` |
| per project, pack path | `RePKG_Re.Cli/Command/Pack.cs:242` |
| per entry, pkg path | `RePKG_Re.Cli/Command/PkgRunner.cs:131` |

Two consequences of choosing `Environment.Exit(0)` over unwinding: the exit code says
nothing about cancellation (a caller cannot distinguish "finished" from "stopped" by exit
code), and `using`/`Dispose` do not run. The second one is handled where it matters —
`MpkgTempWorkspace` also hooks `AppDomain.CurrentDomain.ProcessExit` precisely because the
cancel path would otherwise leave a package's worth of spilled pixels in `%TEMP%` on every
cancelled run, and that hook does fire synchronously for `Environment.Exit`
(`RePKG_Re.Application/Package/MpkgTempWorkspace.cs:32-38`). Spill directories are named with
the PID and a GUID so two concurrent repkg processes never touch each other's (`:28-29`);
only a `Kill` leaves a residue behind.

## Notes for whoever changes this next

- **The version number lives in four files.** `<Version>` is declared per csproj
  (`RePKG_Re/RePKG_Re.csproj:8`, `RePKG_Re.Cli/RePKG_Re.Cli.csproj:7`,
  `RePKG_Re.Application/RePKG_Re.Application.csproj:8`,
  `RePKG_Re.Core/RePKG_Re.Core.csproj:7`), all four at `0.5.4` now. `PublishAot`,
  `SelfContained` and the RID are **not** in any csproj — they come from the AOT publish
  profiles and the CI jobs ([Build, CI and release](Build-CI-And-Release)).
- **`Core` cannot validate anything by reflection.** Enum validity is hand-written switches
  with a comment stating the reason: reflection data is stripped in the native build
  (`RePKG_Re.Core/Texture/Helpers/EnumExtensions.cs:5`).
- **Some comments describe a framework this repo no longer targets.** The net472 thread-pool
  ramp-up rationale at `RePKG_Re.Cli/Command/Batch.cs:120-122` and the `Program.Closing`
  name in `RePKG_Re.Application/Package/MpkgTempWorkspace.cs:32` both predate the move to
  net10.0 and the extraction of `RepkgCli`. The described behaviour is still real; the
  named host is not.
- **New CLI options are additive, always.** Existing option semantics are a contract with
  callers (`-i`/`-e` filter before parsing, `-I`/`-E` filter at write time; lowercase versus
  uppercase is the whole distinction). Extending the surface means a new flag, never a
  reinterpretation of an old one.

## Related

- [CLI reference](CLI-Reference) — every option, and what each command returns
- [Batch protocol](Batch-Protocol) — the machine-readable contract
- [Batch modes](Batch-Modes) — dispatch table and per-mode executors
- [PKG format](PKG-Format) / [TEX format](TEX-Format) — the byte-level specs
- [Testing and known gaps](Testing-And-Known-Gaps)
