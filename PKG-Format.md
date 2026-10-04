# PKG Format

**English** | [简体中文](PKG-Format-zh)

The byte layout of a Wallpaper Engine package, as this repository reads and writes it.
Beyond the field list, this page records three things that only show up when you read the
code: which parts of the format the reader actually enforces, where the two read paths
disagree about what an offset is measured from, and how much of the "spec" is backed by a
census of real packages rather than by a document.

`.mpkg` (the mobile container) is the same format with a different magic value. One parser
serves both, which is the reason the magic is not validated.

## Container layout

| Region | Bytes | Notes |
| --- | --- | --- |
| magic length | int32 LE | value is 8 for every magic seen in the wild |
| magic | UTF-8, no NUL terminator | length-prefixed, read at `RePKG_Re.Application/Package/PackageReader.cs:20` |
| entry count | int32 LE | `PackageReader.cs:38` |
| entry table | entryCount × row | `PackageReader.cs:40-51` |
| data region | payloads, concatenated | starts at the first byte after the last row |

One table row:

| Field | Bytes | Meaning |
| --- | --- | --- |
| path length | int32 LE | UTF-8 byte count of the path below |
| path | UTF-8 | full relative path inside the package, `/` separated |
| offset | int32 LE | start of this entry's payload, measured from the **data region start** |
| length | int32 LE | payload size |

Written by `RePKG_Re.Application/Package/LoosePackageBuilder.cs:126-136` (row first with an
8-byte placeholder, patched after the payload is appended — `LoosePackageBuilder.cs:164`) and
by `RePKG_Re.Application/Package/PackageWriter.cs:41-44`.

Every length prefix in this container counts **UTF-8 bytes, never `string.Length`**. The
write side enforces that with `Encoding.UTF8.GetByteCount`
(`RePKG_Re.Application/Extensions.cs:59-62`), and the comment there states the failure mode
plainly: `string.Length` counts UTF-16 code units, so a non-ASCII asset name would make the
reader under-read, leaving the surplus bytes in the stream to be parsed as the following
fields — the whole table from that row onward becomes garbage, and nothing throws.

## Magic values

There is no constant table. Each write site carries a literal:

- `PKGM0019` — `RePKG_Re.Application/Package/MobilePackageConverter.cs:14`
- `PKGV0018` — `RePKG_Re.Application/Package/PcPackageConverter.cs:21`,
  `RePKG_Re.Application/Package/LoosePackageBuilder.cs:19`
- CLI/manifest defaults for the same two: `RePKG_Re.Cli/Command/Pack.cs:52`,
  `RePKG_Re.Cli/Command/BatchManifest.cs:325,352,367`

The four digits are a Wallpaper Engine container version. This tool treats them as an
opaque label, and two pieces of evidence say that is safe:

- A census of 279 local packages found the PC magic distributed as `PKGV0023` ×138, `0024`
  ×62, `0022` ×60, `0021` ×12, `0018` ×4, `0019` ×2, with **no difference in entry-table
  layout between them** and the cumulative-offset invariant holding 279/279
  (`LoosePackageBuilder.cs:16-18`, maintainer measurement, not re-run here). Those six
  buckets sum to 278, so one package in the count carried a magic the comment does not
  list; nothing about the reader depends on that.
- On a phone, both `PKGM0016` and `PKGM0019` are accepted; Wallpaper Engine itself ships
  both (`MobilePackageConverter.cs:13`).

So the shipped default `PKGV0018` is the second-rarest value in that census. It is a
compatibility choice, not a statement about the current WE format, and `--magic` /
`options.pkgMagic` exist to override it.

## What the reader enforces — and what it does not

Validated:

- A length prefix may not be negative (`RePKG_Re.Application/Extensions.cs:41-42`).
- A length prefix may not exceed its cap: the path field is capped at
  `Constants.MaximumNameByteCount` = 1024 (`Constants.cs:12`, applied at `PackageReader.cs:42`).
  The comment at `Constants.cs:10-11` is explicit that this bound is not a filename legality
  check — its job is to stop `ReadBytes` from pre-allocating whatever a corrupt header claims.
  The measured longest path across 288 entries in 5 packages was 108 bytes.
- Both violations raise `UnsafePkgException` rather than truncating, because truncating is
  what silently misaligns the rest of the table (`RePKG_Re.Application/Extensions.cs:44-45`).

Not validated:

- **The magic is never compared to anything.** `PackageReader.cs:20` stores it; no code reads
  the field to make a decision. The lazy path does not even look at the bytes — it reads the
  length and skips (`RePKG_Re.Cli/Command/ExtractContext.cs:255-256`).
- `entryCount` has no upper bound (`PackageReader.cs:38-40`). A corrupt count is caught
  downstream, when the next `ReadStringI32Size` runs off into garbage and trips the checks above.
- The size invariant below is not checked on read.

The 1024-byte path cap is enforced on the eager path only. The lazy parser
(`RePKG_Re.Cli/Command/ExtractContext.cs:251-275`) is a second, independent implementation of
the same table read — every `batch` run goes through it (`RePKG_Re.Cli/Command/Batch.cs:217`),
as does `extract --lazy` (`ExtractContext.cs:377`) — and it takes `pathLen` straight into
`ReadBytes` with neither a negative check nor a cap
(`RePKG_Re.Cli/Command/ExtractContext.cs:262-263`). So the guard above protects `extract`
without `--lazy`, and not the batch or lazy paths. See
[Testing and known gaps](Testing-And-Known-Gaps).

Renaming an `.mpkg` to `.pkg` and running `extract` on it is therefore not a bug in the
reader; it is the direct consequence of a reader that does not discriminate by magic.

## Two read paths, two meanings of `dataStart`

| Path | `dataStart` is | Where |
| --- | --- | --- |
| eager `PackageReader.ReadFrom` | absolute stream position | `PackageReader.cs:25` |
| `HeaderSize` on the same object | relative difference (`dataStart - packageStart`) | `PackageReader.cs:17,26` |
| lazy `ExtractContext.ParsePkgEntriesTable` | relative to where parsing started | `ExtractContext.cs:253,273` |

The eager path then seeks `entry.Offset + dataStart` from `SeekOrigin.Begin`
(`PackageReader.cs:58`), and the shared per-entry helper adds whatever `dataStart` it was
handed (`PackageReader.cs:66-68`).

Consequence, worth knowing before reusing the reader: **the eager path is only correct when
the package starts at absolute position 0** — a package read from inside a larger stream
would get `packageStart` added twice and every entry would come out of the wrong place.
Current callers open a file stream at 0, so both paths agree in practice.

Why there are two paths at all: eager materialises every payload into `entry.Bytes` (whole
package resident, `PackageReader.cs:28-31`), while `--lazy` seeks per entry and reads on
demand (`ExtractContext.cs:251-275`), which is also where the pre-parse extension and path
filters save their I/O.

## Size invariant

`header size + Σ entry.Length == file size`, exactly, for both `.pkg` and `.mpkg`
(census result at `LoosePackageBuilder.cs:16-18`).

The write side asserts it at `LoosePackageBuilder.cs:171-174` — but read those two lines
together: `:171` calls `SetLength(dataStart + offset)` immediately before, so the comparison
at `:173` cannot fail as written. The guarantees that actually hold come from elsewhere: the
per-row patch writes the byte counts that were measured while appending
(`LoosePackageBuilder.cs:164`), and `:140-141` refuses to build a package whose data region
starts beyond int32 addressing. Treat `:173-174` as a placeholder for a real re-open-and-parse
check, not as one.

## Scale limit

Offsets and lengths are int32, and each entry's offset is the running sum of all previous
payload lengths (`PackageWriter.cs:28-49`, `LoosePackageBuilder.cs:143-165`). The payload of
one package therefore cannot exceed 2 GiB. That is a property of the container, not of this
tool, and it is separate from the 4 GiB in-flight cap the memory gate imposes on extraction
(see [Memory and threading](Memory-And-Threading)).

## Entry content semantics

- `PackageEntry` derives `Name`, `Extension` and `DirectoryPath` from the stored path
  (`RePKG_Re.Core/Package/PackageEntry.cs:14-16`); the directory structure inside the output
  folder mirrors that path unless `-s/--singledir` flattens it.
- Exactly one extension carries meaning at parse time: `.tex`. `EntryType` has two members
  (`RePKG_Re.Core/Package/Enums/EntryType.cs:3-7`), and the classifier maps a lower-cased
  `.tex` to `EntryType.Tex` and everything else — including no-extension — to `Binary`
  (`RePKG_Re.Core/Package/PackageEntryTypeGetter.cs:8-23`).
- A `.tex` entry is itself a container with its own magic chain. See [TEX format](TEX-Format).
- Real packages contain no `project.json` and no preview image, and no `png`/`jpg` entries at
  all; the extension set observed across 279 packages is `json tex frag vert mdl mp3 ttf otf
  wav ogg flac ttc gif` (`README.md:196-199`, maintainer census). This is what the
  project-directory packer's include/exclude rules are built around
  ([Pack mode](Pack-Mode)).

## Related

- [TEX format](TEX-Format) — the container nested inside `.tex` entries
- [Texture decoding](Texture-Decoding) / [Texture encoding](Texture-Encoding) — pixels in and out
- [Pack mode](Pack-Mode) — building this container from a project directory
- [MPKG round trip](MPKG-Round-Trip) — the same container in both directions
- [Batch protocol](Batch-Protocol) — the machine-readable interface on top
