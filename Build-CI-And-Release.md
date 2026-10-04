# Build, CI And Release

**English** | [简体中文](Build-CI-And-Release-zh)

This page covers the solution layout, how the five NativeAOT binaries are produced, what the two GitHub
Actions workflows do and assert, and the steps a release consists of. It does not restate what each command
does; see [CLI Reference](CLI-Reference).

## Projects

Five projects are in `RePKG_Re.sln` (`RePKG_Re.sln:6-14`). Four ship in the binary; the fifth is the test
assembly. Target framework is `net10.0` everywhere, and `LangVersion` is `latest`.

| Project | OutputType | AssemblyName | NuGet dependencies | Referenced by |
| --- | --- | --- | --- | --- |
| `RePKG_Re/RePKG_Re.csproj` | `Exe` (`RePKG_Re/RePKG_Re.csproj:5`) | `RePKG_Re` (`:4`) | none | — (entry point) |
| `RePKG_Re.Cli/RePKG_Re.Cli.csproj` | library (not declared) | `RePKG_Re.Cli` (`:4`) | `System.CommandLine` 2.0.10 (`RePKG_Re.Cli/RePKG_Re.Cli.csproj:18`) | `RePKG_Re` (`RePKG_Re/RePKG_Re.csproj:31`), tests (`RePKG_Re.Tests/RePKG_Re.Tests.csproj:17`) |
| `RePKG_Re.Application/RePKG_Re.Application.csproj` | library | `RePKG_Re.Application` (`:6`) | `K4os.Compression.LZ4` 1.3.8, `SixLabors.ImageSharp` 2.1.13 (`RePKG_Re.Application/RePKG_Re.Application.csproj:18-19`) | `RePKG_Re.Cli` (`RePKG_Re.Cli/RePKG_Re.Cli.csproj:13`), tests (`RePKG_Re.Tests/RePKG_Re.Tests.csproj:16`) |
| `RePKG_Re.Core/RePKG_Re.Core.csproj` | library | `RePKG_Re.Core` (`:5`) | none | `RePKG_Re.Application` (`RePKG_Re.Application/RePKG_Re.Application.csproj:14`), `RePKG_Re.Cli` (`RePKG_Re.Cli/RePKG_Re.Cli.csproj:14`) |
| `RePKG_Re.Tests/RePKG_Re.Tests.csproj` | library, `IsPackable=false` (`:5`) | — | `Microsoft.NET.Test.Sdk` 17.12.0, `NUnit` 3.14.0, `NUnit3TestAdapter` 4.6.0 (`RePKG_Re.Tests/RePKG_Re.Tests.csproj:10-12`) | — |

Reference direction is a line, not a graph: `RePKG_Re` → `RePKG_Re.Cli` → {`RePKG_Re.Application`,
`RePKG_Re.Core`}, and `RePKG_Re.Application` → `RePKG_Re.Core`. `RePKG_Re.Core` has no dependencies at all.
`RePKG_Re.Application` sets `AllowUnsafeBlocks` (`RePKG_Re.Application/RePKG_Re.Application.csproj:5`), as do
the tests (`RePKG_Re.Tests/RePKG_Re.Tests.csproj:6`).

`RePKG_Re.Cli` is a library rather than a second executable on purpose: the CLI tree is also compiled into
another host that invokes the same code as a subprocess (`RePKG_Re.Cli/RepkgCli.cs:9-13`).

Two special build rules exist only for AOT publishing, both in `RePKG_Re/RePKG_Re.csproj`:

* `CopyOutputSymbolsToPublishDirectory=false`, under a `PropertyGroup` conditioned on
  `'$(PublishAot)' == 'true'` (`RePKG_Re/RePKG_Re.csproj:16-18`). The comment at `:13-15` explains why the
  property is switched instead of deleting the symbols afterwards: the SDK's own `_CopyAotSymbols` runs after
  `Publish` and would re-copy a tens-of-MB native pdb over any project-level cleanup.
* A target named `DropManagedPdbFromAotPublish`, hooked `AfterTargets="ComputeResolvedFilesToPublishList"`
  and conditioned on `PublishAot`, which removes `.pdb` items from `ResolvedFileToPublish`
  (`RePKG_Re/RePKG_Re.csproj:24-28`). It exists because the release workflow zips the publish directory
  wholesale, so the three managed pdbs of the referenced projects would otherwise ship. It only runs under
  AOT — a plain build still produces pdbs.

The same release workflow pins this from the other side: before packaging it fails if any `.pdb`, `.dbg` or
`.dSYM` survived in the publish directory (`.github/workflows/release.yml:56-61`, `:115-119`, `:179-181`,
`:240-241`, `:305-308`), because a size threshold on the executable alone cannot see that leakage.

`THIRD-PARTY-NOTICES.txt` is a repository-root file copied to both the build and the publish output by
`RePKG_Re/RePKG_Re.csproj:35`, so it lands next to the executable in every archive
(`CHANGELOG.md:52-53`).

## Version numbers are four separate edits

`<Version>` appears in exactly four project files, one line each, and no `Directory.Build.props` exists to
centralise it:

| File | Line | Value |
| --- | --- | --- |
| `RePKG_Re/RePKG_Re.csproj` | `RePKG_Re/RePKG_Re.csproj:8` | 0.5.4 |
| `RePKG_Re.Application/RePKG_Re.Application.csproj` | `RePKG_Re.Application/RePKG_Re.Application.csproj:8` | 0.5.4 |
| `RePKG_Re.Cli/RePKG_Re.Cli.csproj` | `RePKG_Re.Cli/RePKG_Re.Cli.csproj:7` | 0.5.4 |
| `RePKG_Re.Core/RePKG_Re.Core.csproj` | `RePKG_Re.Core/RePKG_Re.Core.csproj:7` | 0.5.4 |

The test project deliberately has none. Nothing in the build validates that the four agree, and they have
drifted before: `CHANGELOG.md:109` records that at v0.5.3 the Application and Core assemblies were still
labelled 0.5.0, and commit `92e9cfd` is a single-purpose commit whose only content was syncing the
Application project's version. The `RePKG_Re.Cli` entry is the newest of the four, added when the CLI was split
out of the executable project in commit `6e5c4c5`, which is when "three edits" became "four".

**Release rule:** before cutting a tag, print the four lines and compare them against the tag being created —
for example `grep -rn "<Version>" --include="*.csproj" .` from the repository root, which is exactly how the
table above was produced. Bumping three of four and noticing later is the documented failure mode.

## Publish profiles: five AOT shapes plus JIT

AOT settings live in the profiles, not in the project file. `RePKG_Re/RePKG_Re.csproj` never assigns
`PublishAot` or a `RuntimeIdentifier`; it only *tests* `PublishAot` in two conditions
(`RePKG_Re/RePKG_Re.csproj:16`, `:24`). Each of the five AOT profiles pins `TargetFramework`, `RuntimeIdentifier`,
`SelfContained=true`, `PublishAot=true` and `CopyOutputSymbolsToPublishDirectory=false`:

| Profile | RID | Publish output directory | Built by |
| --- | --- | --- | --- |
| `AotWinX64.pubxml` | `win-x64` (`:10`) | `bin\publish-aot\` (`:6`) | `.github/workflows/ci.yml:117-127`, `.github/workflows/release.yml:264-265` |
| `AotWinArm64.pubxml` | `win-arm64` (`:14`) | `bin\publish-aot-win-arm64\` (`:10`) | `.github/workflows/release.yml:206-208` only |
| `AotLinuxX64.pubxml` | `linux-x64` (`:12`) | `bin/publish-aot-linux/` (`:8`) | `.github/workflows/ci.yml:42-53`, `.github/workflows/release.yml:35-39` |
| `AotLinuxArm64.pubxml` | `linux-arm64` (`:12`) | `bin/publish-aot-linux-arm64/` (`:8`) | `.github/workflows/ci.yml:74-87`, `.github/workflows/release.yml:147-151` |
| `AotOsxArm64.pubxml` | `osx-arm64` (`:12`) | `bin/publish-aot-osx/` (`:8`) | `.github/workflows/ci.yml:164-174`, `.github/workflows/release.yml:86-87` |
| `FolderProfile.pubxml` | none | `bin\publish\` (`:6`) | not referenced by any workflow |

Separate output directories are not cosmetic: the win-x64 and win-arm64 executables have the same file name,
and every packaging step compresses a whole directory, so a shared directory means one overwrites the other
(`RePKG_Re/Properties/PublishProfiles/AotWinArm64.pubxml:6-9`, `RePKG_Re/Properties/PublishProfiles/AotLinuxArm64.pubxml:6-7`). The Linux and
macOS profiles use forward slashes deliberately, because the backslashes in the Windows profiles are taken as
literal filename characters by MSBuild on non-Windows
(`RePKG_Re/Properties/PublishProfiles/AotLinuxX64.pubxml:6-7`, `RePKG_Re/Properties/PublishProfiles/AotOsxArm64.pubxml:6-7`).

JIT versus AOT is a distribution question, not a correctness one. Every job builds the solution the same way
first, and that `net10.0` framework-dependent output is the portable path: `.github/workflows/ci.yml:34-38`
smoke-tests `RePKG_Re/bin/Release/net10.0/RePKG_Re.dll` under `dotnet`. NativeAOT cannot cross-compile, so an
AOT binary for a RID can only be produced on that RID's runner; GitHub no longer offers an Intel macOS runner,
which is why Intel Mac users are pointed at the JIT build and no `osx-x64` artifact exists
(`.github/workflows/ci.yml:132-133`, `README.md:29-31`). The two arm64 Linux and Windows jobs run *on* arm64
hosted runners rather than cross-compiling, so their `--help` and gate readings are first executions on the
target architecture (`.github/workflows/ci.yml:55-58`, `.github/workflows/release.yml:132-137`).

Linux linking needs clang and the zlib headers, installed explicitly in case the runner image changes
(`.github/workflows/ci.yml:44-45`); the win-arm64 job relies on the ARM64 toolset already in its image
(`.github/workflows/release.yml:195-197`).

## ci.yml — 构建与测试

`.github/workflows/ci.yml:1` names the workflow. Triggers are `push` to `master`, any `pull_request`, and
`workflow_dispatch` (`.github/workflows/ci.yml:6-10`), with `permissions: contents: read`
(`:12-13`). Its stated purpose (`:3-4`) is to catch AOT breakage and test regressions before a tag forces the
release workflow to run: the steps mirror `release.yml` (same profiles, same smoke criteria) but create no
release and upload no artifacts.

There is no job-level `if:` anywhere in the file — the only condition is on one step
(`if: failure()` at `.github/workflows/ci.yml:155`). Consequences worth knowing: every push to `master` runs
all four jobs including the macOS one, and every pull request does the same, because `pull_request:` carries
no type or path filter.

| Job | Runner | Steps | Pass criteria |
| --- | --- | --- | --- |
| `build-test-linux` (`:19`) | `ubuntu-latest` (`:20`) | checkout, `setup-dotnet` 10.0.x, build, test, `--help`/`--version` smoke, publish `AotLinuxX64` + smoke (`:22-53`) | build and test succeed; the exe exists; size ≥ 5 242 880 bytes; `--help` exits 0 (`:48-52`) |
| `build-test-linux-arm64` (`:59`) | `ubuntu-24.04-arm` (`:60`) | checkout, SDK, build, test, publish `AotLinuxArm64` + smoke, memory probe (`:62-98`) | the above, plus `file` reports `aarch64` (`:83-85`) and the gate line matches `avail=[1-9][0-9]*MB \(` (`:97`) |
| `build-test` (`:100`) | `windows-latest` (`:102`) | checkout, SDK, build, test, publish `AotWinX64` + smoke in pwsh (`:103-127`) | exe exists, ≥ 5 MB, `--help` exit 0 (`:121-126`) |
| `build-test-macos` (`:134`) | `macos-latest` (`:135`) | checkout, SDK, build, test with `--blame-crash --diag`, crash-artifact upload on failure, publish `AotOsxArm64` + smoke, memory probe (`:136-189`) | exe exists, ≥ 5 MB (`stat -f%z`, BSD syntax), `--help` exit 0, and `avail=[1-9][0-9]*MB \(sysctl\+mach\)` (`:167-189`) |

The 5 MB floor is justified in a comment: a framework-dependent shell is about 0.16 MB, an empty console AOT
binary is about 0.9 MB, and this artifact measured about 9 MB on Linux (not re-measured in this page), so a
silent fallback to framework-dependent is caught by the threshold
(`.github/workflows/ci.yml:50-51`, `.github/workflows/release.yml:267-269`). An ILC link failure can still exit
0 while producing an executable that crashes at startup, which is why `--help` is run rather than trusted to
the file's existence (`.github/workflows/release.yml:267`).

The macOS test step carries extra flagging for one reason recorded at `.github/workflows/ci.yml:146-148`: this
job's test host crashed natively about 0.55 s after start on its first execution, and the default output named
neither a test nor a stack. `--blame-crash` keeps a native dump and `--diag` writes vstest's own log, and both
are uploaded only on failure (`.github/workflows/ci.yml:149-162`).

Only one CI step uploads anything (`.github/workflows/ci.yml:154-162`); no build artifact leaves CI.

## release.yml — 发布

`.github/workflows/release.yml:1`. Triggers: a `push` of any tag matching `v*`, and `workflow_dispatch` with
two optional inputs, `version` and `notes` (`.github/workflows/release.yml:3-16`). Permissions are
`contents: write` (`:18-19`), which is what allows the release step to publish.

Five jobs; four produce artifacts and one aggregates:

| Job | Runner | Produces | Uploads artifact named |
| --- | --- | --- | --- |
| `build-linux` (`:26`) | `ubuntu-latest` | `RePKG_Re-<ver>-linux-x64.tar.gz` (`:52-63`) | `linux-x64` (`:68-72`) |
| `build-macos` (`:77`) | `macos-latest` | `RePKG_Re-<ver>-osx-arm64.tar.gz` (`:111-121`) | `osx-arm64` (`:126-130`) |
| `build-linux-arm64` (`:138`) | `ubuntu-24.04-arm` | `RePKG_Re-<ver>-linux-arm64.tar.gz` (`:175-183`) | `linux-arm64` (`:188-192`) |
| `build-win-arm64` (`:194`) | `windows-11-arm` | `RePKG_Re-<ver>-win-arm64.zip` (`:236-243`) | `win-arm64` (`:245-249`) |
| `build` (`:251`) | `windows-latest` | `RePKG_Re-<ver>-win-x64.zip` + the GitHub Release (`:264-361`) | — |

`build` is the aggregator: `needs: [build-linux, build-macos, build-linux-arm64, build-win-arm64]`
(`.github/workflows/release.yml:252`), and it downloads all four artifacts before creating the release
(`:281-299`). `<ver>` is the dispatch input, else `github.ref_name` if it starts with `v`, else `dev`
(`:54-55`, `:304`). Archives are `tar -czf` on the Unix jobs (`:62`, `:120`, `:182`) and `Compress-Archive` on
the two Windows jobs (`:242`, `:309`).

**One implication of the `needs` edge is worth stating plainly:** `build-macos` runs its gate probe step before
its packaging and upload steps (`.github/workflows/release.yml:102-109`, then `:111-130`), and `build` cannot
run without it (`:252`). Therefore "an `osx-arm64` archive is on the release page" is itself the assertion that
macOS memory sampling reported a non-zero `avail=…MB (sysctl+mach)` on that build. No separate check is needed
to conclude that.

The jobs that run a memory probe assert the same shape but a different **source name** inside the
parenthesis, because that part is what says the platform's own sampler answered rather than a
fallback:

| Probe | Asserted pattern | Where |
| --- | --- | --- |
| `build-macos` (release) | `avail=[1-9][0-9]*MB \(sysctl\+mach\)` | `.github/workflows/release.yml:108` |
| `build-linux-arm64` (release) | `avail=[1-9][0-9]*MB \((MemAvailable\|sysinfo\|cgroup)` | `.github/workflows/release.yml:172` |
| `build-win-arm64` (release) | `avail=[1-9][0-9]*MB \(GlobalMemoryStatusEx\)`, via `Select-String` | `.github/workflows/release.yml:234` |
| `build-test-linux-arm64` (CI) | the Linux pattern again | `.github/workflows/ci.yml:97` |
| `build-test-macos` (CI) | the `sysctl+mach` pattern | `.github/workflows/ci.yml:188` |

The Linux pattern accepts three sources because `/proc/meminfo`, the `sysinfo(3)` fallback and a
cgroup limit are all legitimate answers there (see [Memory and threading](Memory-And-Threading));
the other two platforms have exactly one acceptable source each, so a looser pattern would let a
degraded read pass.

Note the asymmetry: **`build-linux` (x64) and the aggregated `build` (win-x64) run no probe at
all** — their smoke steps check the artifact size and `--help`
(`.github/workflows/ci.yml:46-53` for linux-x64, `.github/workflows/release.yml:270-279` for win-x64) but
never read the gate line. So the two architectures most people download are precisely the two where a silently
degraded memory sampler would ship uncaught. That is an artifact of how the checks were added, not
a policy: each probe arrived in the commit that introduced its platform — the macOS one in `6e5c4c5`
and the two arm64 ones in `a6f7176` — and neither x64 job was retrofitted afterwards.

The two arm64 jobs also assert their architecture independently of the profile name, because a fallback to an
x64 toolchain yields a file with the same name: `file` must report `aarch64`
(`.github/workflows/release.yml:160-162`), and for win-arm64 the PE header's `Machine` field must be `0xAA64`
(`:217-222`) — the runner could execute an emulated x64 binary happily, so `--help` exiting 0 proves nothing
about the architecture.

### Release notes

`softprops/action-gh-release@v2` is invoked twice, guarded by `if: env.HAS_BODY == 'true'` and
`if: env.HAS_BODY != 'true'` (`.github/workflows/release.yml:333-351`). Both variants pass `tag_name`,
`overwrite_assets: true` and the same five `files` entries (`:336-347`, `:352-360`); only the second adds
`generate_release_notes: true` (`:361`). `overwrite_assets` matters when one tag is retagged — for example
v0.5.4 shipping three platforms first and the two arm64 ones later — since the default would fail the step on a
name collision and leave a stale binary attached (`:339-341`).

Notes are resolved in this order (`:312-331`):

1. The `notes` dispatch input, verbatim, if non-empty (`:314`).
2. Otherwise the `## <ver>` section of `CHANGELOG.md`: everything from the line matching `^## $ver($|\s)` up to
   the next `^## ` (`:315-324`), written to `release-body.md` as UTF-8 (`:326-328`).
3. If neither yields a body, `HAS_BODY=false` (`:329-331`) and the generated notes are used.

Because step 2 copies the whole version section, and each section of `CHANGELOG.md` contains both an
`### English` and a `### 中文` block, the GitHub Release page shows both languages on one page
(`CHANGELOG.md:6`).

## Making a release

1. Update `CHANGELOG.md`. The file's own header states the rules (`CHANGELOG.md:3-8`): one line per change,
   prefixed with a type marker — `New`, `Changed`, `Deprecated`, `Removed`, `Fixed` — categories following Keep a
   Changelog; entries are taken from `git log <previous tag>..<this tag>`, so a defect introduced by code this
   same release adds is not a "fix"; the body says only what changed and leaves mechanisms to the README.
   Each version block is English first, 中文 second, because CI copies the entire block as the release body.
2. Bump all four `<Version>` lines and check them against each other (see the table above).
3. Commit to `master`.
4. Tag it `v<X.Y.Z>` and push the tag — `v*` is what triggers `.github/workflows/release.yml`.
5. Confirm the five archives appear on the release, and that the body is the changelog block. A
   `workflow_dispatch` run with the `version` input lets the same pipeline be exercised without a tag, in which
   case the artifact name falls back to `dev` unless the input is supplied
   (`.github/workflows/release.yml:9-12`, `:54-55`).

## Local reproduction

These are the workflow command lines, copied rather than reconstructed; a normal build needs no clang or SDK
installation beyond the `net10.0` SDK (`.github/workflows/ci.yml:24-26`):

```
dotnet build RePKG_Re.sln -c Release --nologo -v:m
dotnet test RePKG_Re.Tests/RePKG_Re.Tests.csproj -c Release --nologo -v:m
dotnet publish RePKG_Re/RePKG_Re.csproj -c Release -p:PublishProfile=AotWinX64 --nologo -v:m
dotnet RePKG_Re/bin/Release/net10.0/RePKG_Re.dll --version
```

The first two are the same commands every CI job runs (`RePKG_Re.Tests` is built as part of the solution but
tested by explicit project path). The publish line takes the profile name of the desired RID, and the output
directory is the `PublishDir` in that profile — see the table above. On Linux, `setup.sh` installs the SDK,
builds, tests and optionally publishes `AotLinuxX64`, ending by running the artifact's `--version` and
`batch --help` (`setup.sh:42-55`); it is idempotent and takes `--aot` (`setup.sh:3-5`).

The gate probe used by four CI jobs is the cheapest way to see what the memory gate reads on a machine; it
points a manifest at a file that does not exist, because the diagnostic line is printed before any work
(`.github/workflows/ci.yml:89-98`):

```
printf '{"wallpapers":[{"id":0,"input":"./no-such.pkg","output":"./gate-probe-out"}],"options":{"overwrite":true}}\n' > gate-probe.json
<exe> batch --manifest gate-probe.json --threads 1 >/dev/null 2>gate-probe.log
grep -qE 'avail=[1-9][0-9]*MB \(' gate-probe.log
```

## Related

* [Memory And Threading](Memory-And-Threading) — what the gate line means, and why CI asserts a number
* [Home](Home) — repository overview and artifact locations
* [Architecture](Architecture) — what each project contains
* [Testing And Known Gaps](Testing-And-Known-Gaps) — what the test job actually runs
