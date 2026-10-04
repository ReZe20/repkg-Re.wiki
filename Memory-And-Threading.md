# Memory And Threading

**English** | [简体中文](Memory-And-Threading-zh)

This page covers how `batch` decides its worker count, how much in-flight memory it lets those workers hold,
where the "free memory" number comes from on each operating system, and what it gives back at a wallpaper
boundary. The gate itself is `RePKG_Re.Cli/Helper/MemoryGate.cs`; the rest is the plumbing in
`RePKG_Re.Cli/Command/Batch.cs` and `RePKG_Re.Cli/Helper/`. One gate instance is constructed in exactly one
place, `RePKG_Re.Cli/Command/Batch.cs:132`, inside `BatchRunner` — the `mode: extract` executor. The `mpkg`,
`pkg`, `pack` and `inspect` modes are dispatched before `BatchRunner` is ever built
(`RePKG_Re.Cli/Command/Batch.cs:55-90`), never consult the gate, and bound memory by capping their own worker
count instead.

## Gate budget

The budget is recomputed per acquire attempt, not stored:
`budget = min(available_physical_bytes * 0.7, 4 GiB)`. The ratio is the constructor default
(`RePKG_Re.Cli/Helper/MemoryGate.cs:36`), the ceiling is `MaxGateBudget`
(`RePKG_Re.Cli/Helper/MemoryGate.cs:24`), and the two are combined at
`RePKG_Re.Cli/Helper/MemoryGate.cs:87`. The ratio is what conversion work may claim out of what the OS
reports free; the rest is left to the process itself, the OS cache and other programs
(`RePKG_Re.Cli/Helper/MemoryGate.cs:35`).

The class comment at `RePKG_Re.Cli/Helper/MemoryGate.cs:19-23` gives three reasons the proportional term
alone is not enough: the cap bounds in-flight conversion buffers, measured at roughly 250-400 MB per 4K
texture, i.e. about 10-13 concurrent conversions (not re-measured in this page); a purely proportional
budget is permanently undefended on a large-memory machine, since a 32 GB box yields about 22 GB, more than
the process can ever need; and without the cap, 16 or more concurrent conversions drive the process into the
10 GB range.

`README.md:31-33` records the same ceiling as the reason there is no 32-bit build: a 32-bit address space
cannot honour a 4 GiB in-flight cap, so such a run would fail inside the decoder with
`OutOfMemoryException` instead of backing off. One wording difference: the summary at
`RePKG_Re.Cli/Helper/MemoryGate.cs:11` describes the budget as "available × ratio − in-flight", while the
code compares the in-flight total against the budget (`RePKG_Re.Cli/Helper/MemoryGate.cs:87-89`) —
equivalent in effect, and the code is what runs.

## Sampling

| Aspect | Behaviour | Source |
| --- | --- | --- |
| First sample | Taken synchronously inside `Start()`, so the budget is never 0 at worker start-up | `RePKG_Re.Cli/Helper/MemoryGate.cs:45-50` |
| Background sampler | One `IsBackground` thread reading once per `pollIntervalMs`, default 500 ms | `RePKG_Re.Cli/Helper/MemoryGate.cs:36`, `:58-65` |
| Failed read | Returns 0, treated as "no news": the previous reading is kept, not zeroed | `RePKG_Re.Cli/Helper/MemoryGate.cs:67-76` |
| Stop | Flag plus a 1 s join grace | `RePKG_Re.Cli/Helper/MemoryGate.cs:52-56` |

Keeping the last reading is deliberate (`RePKG_Re.Cli/Helper/MemoryGate.cs:70-73`): 0 is the agreed signal
for "query failed", so a genuinely exhausted machine must not report 0 — which is why the cgroup path
clamps a non-positive remainder to 1 byte (`RePKG_Re.Cli/Helper/CgroupLimits.cs:166-173`). If no read ever
succeeds, the cached value stays 0, the budget stays 0, and every reservation falls through to the timeout
path below.

## Reservations and release

`TryAcquire(estimatedBytes)` runs an optimistic add-check-rollback loop: add the estimate to the in-flight
total, keep it if the total still fits the budget, otherwise subtract it back and sleep 20 ms. After 100
attempts — about 2 s — it returns `false` and the caller proceeds **without** a reservation
(`RePKG_Re.Cli/Helper/MemoryGate.cs:83-95`, constants at `:16-17`).

Passing on timeout is a deliberate design choice, stated at `RePKG_Re.Cli/Helper/MemoryGate.cs:9` and
`RePKG_Re.Cli/Helper/MemoryGate.cs:80`: the gate is preventive, so a stalled gate must not be able to
deadlock the run, and the worst case on timeout is simply the pre-gate behaviour. The overshoot the
optimistic loop allows is bounded by one entry estimate (`RePKG_Re.Cli/Helper/MemoryGate.cs:81`), and
`Release` is the same atomic subtract (`:97`).

The per-entry estimate is a size heuristic over the *compressed* stored length, deliberately generous because
the compression ratio is unknown: `len <= 0` gives 32 MiB, otherwise
`clamp(len * 64, 8 MiB, 384 MiB)` (`RePKG_Re.Cli/Command/Batch.cs:315-326`).
Only `.tex` entries that will actually be converted pass the gate
(`RePKG_Re.Cli/Command/Batch.cs:268-278`); everything else takes the unguarded path at
`RePKG_Re.Cli/Command/Batch.cs:270-275`, including a `.tex` entry under `--no-tex-convert`. Entry type is
decided from the extension alone (`RePKG_Re.Core/Package/PackageEntryTypeGetter.cs:8-23`, two-valued
`EntryType` at `RePKG_Re.Core/Package/Enums/EntryType.cs:3-7`).

That cut is justified in the source at `RePKG_Re.Cli/Helper/MemoryGate.cs:12` and
`RePKG_Re.Cli/Command/Batch.cs:268`: ImageSharp bitmaps from conversion are where the memory goes, while a
raw copy is accounted in bytes and already bounded by the worker count — at most one entry's buffer per
worker (`RePKG_Re.Cli/Command/Batch.cs:99-104`). Gating raw copies would add a ~2 s stall to thousands of
small writes for no protection. The queue stays unbounded on purpose because it holds only ~100 bytes of
metadata per entry and no payload (`RePKG_Re.Cli/Command/Batch.cs:124-127`), and read bytes are dropped as
soon as the entry is written (`RePKG_Re.Cli/Command/Batch.cs:306`).

## Where "available memory" comes from

`RePKG_Re.Cli/Helper/SystemInfo.cs` is a facade over three partial files, dispatched by
`OperatingSystem.IsWindows()` / `IsLinux()` / `IsMacOS()` at call time
(`RePKG_Re.Cli/Helper/SystemInfo.cs:33-39`), not by `#if`.

| Platform | Free memory | Working-set return | Source |
| --- | --- | --- | --- |
| Windows | `GlobalMemoryStatusEx` → `ullAvailPhys`; false or exception → 0 | `SetProcessWorkingSetSize(handle, -1, -1)` | `RePKG_Re.Cli/Helper/SystemInfo.Windows.cs:24-26`, `:32-43`, `:45-56` |
| Linux, host figure | `/proc/meminfo` → `MemAvailable` (kB × 1024); else `sysinfo(3)` → `freeram * mem_unit`; else 0 | `malloc_trim(0)`, failure swallowed | `RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:54-75`, `:77-98`, `:100-110` |
| Linux, container figure | cgroup v2/v1 remainder, then whichever of the two figures is lower wins | same | `RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:41-52` |
| macOS | total and page size from `sysctl(CTL_HW, HW_MEMSIZE)` / `(CTL_HW, HW_PAGESIZE)`; page counts from Mach `host_statistics64(HOST_VM_INFO64)`; available = total − (active + wired + compressor) × page size | nothing | `RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:25-27`, `:80-89`, `:91-118` |
| Anything else | 0 | nothing | `RePKG_Re.Cli/Helper/SystemInfo.cs:38`, `:62` |

`MemAvailable` is preferred because it includes reclaimable page cache and is nearest in meaning to
`ullAvailPhys`; `sysinfo(3)`'s `freeram` counts only fully idle pages and badly under-reports on a machine
with a warm cache, so it is a fallback (`RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:7-11`). The macOS formula
excludes active and wired pages because they are in use and not swappable, and compressor pages because they
hold compressed contents; `free + inactive` would over-report under memory compression
(`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:6-7`, `:105-106`). Only Linux consults cgroups
(`RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:46-52`).

**Does runtime dispatch mean one binary ships everywhere?** Partly. All three partial files compile into one
assembly (`RePKG_Re.Cli/Helper/SystemInfo.cs:16`), so a single framework-dependent build —
`dotnet RePKG_Re.dll` — does run on all three systems, and that portability comes from choosing the branch at
runtime. It is not what produces the AOT artifacts: those are per-RID regardless, because every profile pins
`RuntimeIdentifier`, `SelfContained` and `PublishAot`
(`RePKG_Re/Properties/PublishProfiles/AotLinuxX64.pubxml:11-14`) and NativeAOT cannot cross-compile, which is
why five binaries are published (`README.md:26-30`). What the `OperatingSystem.Is*()` guard buys is that the
trimmer may drop the non-target platform's P/Invoke methods wholesale
(`RePKG_Re.Cli/Helper/SystemInfo.cs:30-32`). The comment at `:14` gives the counter-reason for `#if`: in a
RID-less framework-dependent build those symbols are undefined, so conditional compilation would silently
compile out the wrong branches.

A platform matching none of the three returns 0, and 0 propagates like this: `Sample()` ignores it
(`RePKG_Re.Cli/Helper/MemoryGate.cs:74-75`), `_availPhys` stays at its initial 0, the budget is 0, no
reservation ever succeeds, and every `.tex` entry waits ~2 s and is then processed ungated. Nothing fails.

## macOS: the failure mode an exit code cannot show

`AvailablePhysicalMacOS()` returns 0 whenever any single step is unavailable — `hw.memsize`, `hw.pagesize`,
an implausible page size, or the Mach call (`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:95-103`) — and also on
a binding exception (`:111-117`). A zero budget does not stop work: the gate waits 100 × 20 ms and lets the
entry through, so the only symptom is roughly 2 s lost per texture conversion. The file header records that
this already happened twice, for two different reasons, and that both were "errors that did not report
themselves" (`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:18-22`; fix commit `59ddef3`).

For that reason the macOS CI criterion is not "`--help` did not crash": it asserts a non-zero reading whose
source string is exactly `sysctl+mach`, with
`grep -qE 'avail=[1-9][0-9]*MB \(sysctl\+mach\)' gate-probe.log` at `.github/workflows/ci.yml:182-189`,
duplicated in the release workflow at `.github/workflows/release.yml:99-109`. The same "assert the number, not
the exit code" rule runs on the ARM jobs with a wider source alternation
(`.github/workflows/ci.yml:91-98`, `.github/workflows/release.yml:166-173`) and on win-arm64 against
`GlobalMemoryStatusEx` (`.github/workflows/release.yml:227-234`).

To make a zero self-explaining, every macOS failure path writes its locating information — the failing name,
`rc`, `errno`, the reported length, or the exception type — into the source string instead of leaving it at
`sysctl+mach` (`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:122-149`, `:151-170`, rendered by `:174-175`), so the
line reads `avail=0MB (sysctl+mach failed: …)`. Residual gap: a machine genuinely out of memory is clamped to 0
with no failure marker (`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:108-109`), leaving
`avail=0MB (sysctl+mach)` ambiguous between "fully used" and "not measured".

## cgroup limits

`RePKG_Re.Cli/Helper/CgroupLimits.cs` parses files and makes no syscalls; both the mount root and the
`/proc/self/cgroup` path are injectable parameters, which is what lets
`RePKG_Re.Tests/CgroupLimitTests.cs` cover the whole decision table from a temporary directory
(`RePKG_Re.Cli/Helper/CgroupLimits.cs:11-12`, `:22-23`).

| Item | v2 | v1 | Source |
| --- | --- | --- | --- |
| Memory limit | `memory.max`, tightened by `memory.high` when `high` is smaller | `memory.limit_in_bytes` | `RePKG_Re.Cli/Helper/CgroupLimits.cs:42-52`, `:54-59` |
| Memory used | `memory.current` | `memory.usage_in_bytes` | same rows |
| "Unlimited" | non-numeric (`max`) fails the digit scan | the `9223372036854771712`-style sentinel; anything above 1 PiB (`UnlimitedFloor = 1L << 50`) is unlimited | `RePKG_Re.Cli/Helper/CgroupLimits.cs:25-29`, `:56-57`, `:188-195` |
| CPU quota | `cpu.max`, `"<quota> <period>"` | `cpu.cfs_quota_us` / `cpu.cfs_period_us` under `cpu/` or `cpu,cpuacct/` | `RePKG_Re.Cli/Helper/CgroupLimits.cs:75-97` |
| Cores from quota | `ceil(quota / period)`, minimum 1 | same helper | `RePKG_Re.Cli/Helper/CgroupLimits.cs:156-164` |

`memory.high` is a soft ceiling — exceeding it throttles rather than kills — but it is stricter, so the stricter
figure wins (`RePKG_Re.Cli/Helper/CgroupLimits.cs:47-49`). Rounding a fractional quota up rather than down is
what keeps `--cpus=0.25` from producing zero workers (`RePKG_Re.Cli/Helper/CgroupLimits.cs:66-67`). When usage
already exceeds the limit the remainder is clamped to 1 byte rather than 0, because 0 means "query failed"
upstream and the gate would otherwise keep trusting a stale host reading exactly when it should stop trusting
it (`RePKG_Re.Cli/Helper/CgroupLimits.cs:166-173`).

Layer order is own-cgroup first, then the mount root
(`RePKG_Re.Cli/Helper/CgroupLimits.cs:103-112`, reason at `:14-18`): in a container with a cgroup namespace both
paths are the same file, but under `systemd-run --scope`, WSL's `init.scope` or `cgroupns=host` the limit sits
on an intermediate layer and a root-only read reports `max`. The parser takes the first layer reporting a real
limit and does not walk upward, because the leaf is what the kernel enforces, and it splits
`/proc/self/cgroup` on the first and last colons since the path may contain colons
(`RePKG_Re.Cli/Helper/CgroupLimits.cs:114-142`).

## Physical cores, not logical

The default worker count is the physical core count, because hyper-threading adds no throughput to an
ImageSharp conversion while doubling its memory — one bitmap per thread, about 250-400 MB each at 4K (not
re-measured in this page), per `RePKG_Re.Cli/Helper/ProcessorInfo.cs:8-14`.

| Platform | Method | Fallback | Source |
| --- | --- | --- | --- |
| Windows | `GetLogicalProcessorInformation`, count `Relationship == RelationProcessorCore` | `Environment.ProcessorCount` | `RePKG_Re.Cli/Helper/ProcessorInfo.cs:74-107`, `:55-56` |
| Linux | distinct `thread_siblings_list` roots under `/sys/devices/system/cpu/cpu[0-9]*/topology`, then the stricter of that and the cgroup CPU quota | `Environment.ProcessorCount` | `RePKG_Re.Cli/Helper/ProcessorInfo.cs:111-144`, `:34-45` |
| macOS | none — no stable sysctl measure exists | `Environment.ProcessorCount` | `RePKG_Re.Cli/Helper/ProcessorInfo.cs:13`, `:52` |

`Environment.ProcessorCount` narrows itself to the cgroup quota on Linux, but the code does not rely on that
runtime behaviour (`RePKG_Re.Cli/Helper/ProcessorInfo.cs:9-11`) and queries the quota explicitly, because the
sysfs topology directory lists the host's cores (`:36-38`).

## Worker count: precedence and per-runner caps

Resolution happens once, at `RePKG_Re.Cli/Command/Batch.cs:39-47`:

| Rank | Value | Condition |
| --- | --- | --- |
| 1 | `--threads` | when `> 0` |
| 2 | manifest `threads` | when `> 0` (`RePKG_Re.Cli/Command/BatchManifest.cs:75`) |
| 3 | physical core count | both above are 0 |

Both READMEs document this precedence correctly (`README.md:95-97`, `README.zh-CN.md:78`). A negative
`--threads` behaves like `0` and falls through to the manifest; a negative manifest `threads` exits 1 at load
time (`RePKG_Re.Cli/Command/BatchManifest.cs:198-202`). Each executor then caps the result again:

| Mode | Executor | Cap | Reason in source | Source |
| --- | --- | --- | --- | --- |
| extract | `BatchRunner` | none beyond `Math.Max(1, threads)` | memory is bounded by the gate plus the worker count | `RePKG_Re.Cli/Command/Batch.cs:115`, `RePKG_Re.Cli/Helper/MemoryGate.cs:12` |
| mpkg | `MpkgRunner` | 16 entry workers | each worker may hold ~250 MB of in-progress bytes; a hard ceiling on top of the physical-core figure | `RePKG_Re.Cli/Command/MpkgRunner.cs:29-33`, `:52` |
| pkg | `PkgRunner` | 2 wallpapers | one 4K materialisation is ~50 MB of pixels plus PNG scratch buffers | `RePKG_Re.Cli/Command/PkgRunner.cs:12-21`, `:32` |
| pack | `PackRunner` | 2 wallpapers | a packed texture is fully resident before it lands on disk | `RePKG_Re.Cli/Command/Pack.cs:134-143`, `:151` |
| inspect | `InspectRunner` | none | reads only, writes nothing, so the packing argument does not apply | `RePKG_Re.Cli/Command/InspectRunner.cs:18-31` |

`PackRunner` is declared inside `RePKG_Re.Cli/Command/Pack.cs:141`; there is no `PackRunner.cs`.

## Two inner knobs, both capped at 8

Inside one entry two further stages run in parallel on the shared .NET thread pool: mipmap decompression for
a single texture (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:112-141`) and GIF frame
quantisation plus LZW coding (`RePKG_Re.Application/Texture/TexToImageConverter.cs:199-211`). Both resolve to
`Environment.ProcessorCount / 2`, clamped to 2..8 and 1..8 respectively
(`RePKG_Re.Application/Texture/TexImageContainerReader.cs:170-187`,
`RePKG_Re.Application/Texture/TexToImageConverter.cs:203-205`). The decode cap of 8 keeps the inner stage from
out-running the outer one: a hard-coded 2 stalled 8K atlases at 1.13 s read time where 8 gives 0.44 s (−61%,
not re-measured), and 8 was chosen to match the GIF cap
(`RePKG_Re.Application/Texture/TexImageContainerReader.cs:114-118`). On the GIF side full cores (16) beat half
cores (8) by about 1 s while costing 170 MB more (not re-measured), so 8 is the balance point
(`RePKG_Re.Application/Texture/TexToImageConverter.cs:199-205`). The knob is a `[ThreadStatic]` override rather
than a constructor argument because the texture-read chain is a shared stateless singleton and only the
dispatching parent thread consults it (`RePKG_Re.Application/Texture/TexImageContainerReader.cs:151-168`); its
three-valued meaning — 0 = adaptive, 1 = serial, n = cap — is at `:163`, and the only write site is
`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:301-307`.

Two comments in the packing path still claim entry-level parallelism forces the inner knob to 1
(`RePKG_Re.Application/Package/MobilePackageConverter.cs:61-66`,
`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:107-112`). The pipeline says the opposite and gives
the measurement: compressing the inner stage was tried and was slower (8 workers at 252 s against 266 s
serial), and the feared 8 × 8 oversubscription cannot occur because the shared pool's ceiling is the core
count (`RePKG_Re.Application/Package/MobilePackagePipeline.cs:342-351`). In the current tree no code assigns
`InnerTextureParallelism` at all, so it stays at 0 = adaptive everywhere.

`ThreadPool.SetMinThreads(threads, threads)` runs once at the start of `BatchRunner.Run`
(`RePKG_Re.Cli/Command/Batch.cs:118-122`); the stated reason is that a slowly ramping thread pool keeps actual
concurrency below `--threads` for the first seconds. Its net472 framing is stale, see below.

## Memory return at a wallpaper boundary

The last worker to finish a wallpaper's entries emits its `done` event and then attempts a trim
(`RePKG_Re.Cli/Command/Batch.cs:328-336`), throttled to at least 5 s between trims
(`RePKG_Re.Cli/Command/Batch.cs:338-353`). A trim sets `LargeObjectHeapCompactionMode = CompactOnce` so the
LOH is defragmented once, runs two blocking `GC.Collect(2, Optimized)` passes — the second collects what the
first pass's `WaitForPendingFinalizers` made reachable — and then calls
`SystemInfo.TrimProcessWorkingSet()`, which returns the freed pages to the OS
(`RePKG_Re.Cli/Command/Batch.cs:355-373`). Collection alone does not lower the resident set, which is why that
last call exists: Windows uses `SetProcessWorkingSetSize(-1, -1)`
(`RePKG_Re.Cli/Helper/SystemInfo.Windows.cs:45-56`), Linux `malloc_trim(0)`
(`RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:100-110`), and macOS nothing
(`RePKG_Re.Cli/Helper/SystemInfo.cs:58-63`) — there the two `GC.Collect` calls are all that happens, because
no safe low-cost native equivalent exists. A failed trim prints one stderr line and does not affect the run
(`RePKG_Re.Cli/Command/Batch.cs:369-372`).

## The one diagnostic line

Every `batch` run prints one line before touching a package
(`RePKG_Re.Cli/Command/Batch.cs:49-53`; same shape quoted at `README.md:104-106`):
`* gate: avail=503MB (cgroup v2:/user.slice/…) threads=1 (cgroup v2 cpu.max:…)`. It goes to stderr because
stdout is the JSON event protocol and a non-JSON line would break the caller's parser
(`RePKG_Re.Cli/Command/Batch.cs:49-50`, `README.md:102-103`), and it is printed before the mode dispatch, so it
appears even for a manifest whose input does not exist — which is how the CI probes use it.

That line is the only place reporting the two numbers the run actually chose: which source the available memory
came from (host free memory, or a named cgroup layer) and where the thread count came from (`--threads`,
`manifest.threads`, `sysfs thread_siblings`, `cgroup v2 cpu.max`, `Environment.ProcessorCount`) —
`RePKG_Re.Cli/Helper/SystemInfo.cs:41-52` and `RePKG_Re.Cli/Helper/ProcessorInfo.cs:21-25`. Both
describe-providers reread small files, so neither belongs in the sampling loop. In a container this is the
difference between "the gate is enforcing the limit" and "the gate is sizing from the host and the container
will be OOM-killed", and nothing else in the output tells you which.

## Stale wording in this area

* `RePKG_Re.Cli/Command/Batch.cs:339-341` still describes the trim as a workaround for "the net472 GC
  high-water mark", and `RePKG_Re.Cli/Command/Batch.cs:34` and `:120` likewise cite net472 defaults. Every
  project file declares net10.0 (`RePKG_Re/RePKG_Re.csproj:6`, `RePKG_Re.Cli/RePKG_Re.Cli.csproj:5`,
  `RePKG_Re.Core/RePKG_Re.Core.csproj:3`), so the behaviours being worked around are real but the framework
  attribution is out of date. `CHANGELOG.md:165` and `:181` carry the same framing as a v0.5.0-era release
  note, where it was accurate.
* `RePKG_Re.Cli/Command/BatchManifest.cs:18` documents manifest `threads` as "0 = CPU core count", while
  `RePKG_Re.Cli/Command/Batch.cs:45` uses the physical core count; `README.md:140` is the accurate one.

## Related

* [Architecture](Architecture) — which project owns the gate and the executors
* [CLI Reference](CLI-Reference) — `--threads` and the batch options
* [Batch Modes](Batch-Modes) — what each mode does, and its own concurrency shape
* [Texture Decoding](Texture-Decoding) — where the per-texture memory actually goes
* [Build, CI And Release](Build-CI-And-Release) — the CI jobs that assert these readings
