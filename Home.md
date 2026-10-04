# Home

**English** | [简体中文](Home-zh)

This is the reference wiki for [RePKG_Re](https://github.com/ReZe20/repkg-Re), a Wallpaper
Engine package extractor and texture converter. It documents the code: byte layouts, the
machine-readable CLI surface, the runtime's sizing decisions, and the places where a format
field is still not understood.

The [README](https://github.com/ReZe20/repkg-Re/blob/master/README.md) stays the entry point
for users — it is the single page that says what each command and each manifest key does. The
pages here go one level down and pin those statements to the source that implements them. When
the two disagree, the divergence is listed explicitly on the page that owns the subject (see
[Divergences from the README](MPKG-Round-Trip#divergences-from-the-readme) for the worked
example).

## Provenance

Written against v0.5.4, source at `2300de1` on `master`.

Citations are `project/Folder/File.cs:line`, relative to the repository root. After a file
has been introduced with its full path in a section, later citations in that section use the
short name (`TexImageReader.cs:113-122`). Every line number was read off the files as they
stand in that tree, and a range means "the quoted behaviour is inside these lines".

One caveat about that tree: `RePKG_Re.Cli/Command/Batch.cs` had uncommitted working-tree
changes in its 124-170 region while this wiki was written, and citations in that file were
taken **after** those changes. Re-verifying against a clean checkout of `2300de1` will show
line drift in that one region and nowhere else.

## Three ways in

**I want to run it.** [CLI reference](CLI-Reference) for exact option names, defaults and
exit codes; the README for prose and examples. If you are scripting against `batch`, read
[Batch protocol](Batch-Protocol) first — a batch run exits 0 even when entries failed, so an
exit code is not a success test.

**I want to change it.** [Architecture](Architecture) for the four-project layout, the
assembly pattern and the process boundary; [Batch modes](Batch-Modes) for which executor a
change belongs to; [Memory and threading](Memory-And-Threading) before touching anything that
allocates; [Build, CI and release](Build-CI-And-Release) for the five-artifact pipeline and the
version number that lives in four files.

**I want to know the format.** [PKG format](PKG-Format) for the container, then
[TEX format](TEX-Format) for what is inside a `.tex` entry. [Texture decoding](Texture-Decoding)
and [Texture encoding](Texture-Encoding) are the read and write pipelines over those layouts.

## Pages

| Page | What it answers |
| --- | --- |
| [Architecture](Architecture) | Which project may know what; how a reader is assembled; where the process boundary is and why it stays |
| [CLI reference](CLI-Reference) | Every option as the parser defines it; per-command exit codes; where the README's CLI text and the code part ways |
| [Batch protocol](Batch-Protocol) | Manifest keys and validation rules; every field of every stdout event; what a caller must key on |
| [Batch modes](Batch-Modes) | The five modes, their executors and concurrency ceilings, and why unpacking fans out per entry while packing commits per package |
| [PKG format](PKG-Format) | Container layout; the magic census; what the reader deliberately does not check; two incompatible meanings of `dataStart` |
| [TEX format](TEX-Format) | The magic family; header, flags and enums; the mipmap record per container version; the frame container; which fields are still unnamed |
| [Texture decoding](Texture-Decoding) | Payload bytes to pixels: LZ4 before DXT, zero-copy wrap, the RG88 channel rule, animated and video textures, parallel decompression |
| [Texture encoding](Texture-Encoding) | The writers and the three texture builders; passthrough versus DXT versus ETC2; the self-written GIF container and its LZW edge case |
| [MPKG round trip](MPKG-Round-Trip) | The forward and reverse predicates; what each tier switch really gates; the insert-only shader rewrite; where byte-identity ends; the `inspect` probe |
| [Pack mode](Pack-Mode) | Project directory to `.pkg`: what enters, what never does, the sidecar that supplies header flags, and why nothing is overwritten |
| [Memory and threading](Memory-And-Threading) | The gate's budget formula; how each of the three platforms measures free memory; cgroup limits; physical core counts; working-set return |
| [Build, CI and release](Build-CI-And-Release) | Four csproj files and where AOT properties actually live; the job graph and its pass criteria; the version number that must be bumped in four places |
| [Testing and known gaps](Testing-And-Known-Gaps) | What each test file watches; how to build fixtures without sample assets; the list of format fields nothing has pinned down yet |

## Conventions used everywhere

- Numbers quoted from a measurement that this wiki did not repeat are labelled as such, and
  named as coming from a source comment or from the README's census.
- "Not validated", "not implemented" and "meaning unknown" are written plainly wherever the
  code leaves a gap. Absence of a check is documented as deliberately as presence of one.
- A page states what the code does, never what it should do. Opinions live in commit messages.
