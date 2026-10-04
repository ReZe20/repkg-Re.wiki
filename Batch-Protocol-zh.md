# 批处理协议

[English](Batch-Protocol) | **简体中文**

这一页把 `batch` 规格成一份机器对机器的契约：它接受什么样的清单、它发出什么样的 JSON，以及调用方能从这个进程推断出什么、不能推断出什么。它是写给拉起 `RePKG_Re.exe batch --manifest …` 或 `WE_Tool.exe --repkg batch …` 的那个父进程的，所以字段类型、默认值和发射点都给全了，即便是那些看起来显然的部分。

先讲一条经验法则：**不要把退出码当成功判据。** 关于某一张壁纸或某一个条目的错误会让退出码停在 0，只出现在事件流里（[退出码](CLI-Reference-zh)）。

## 清单模型

解析器是在 `JsonElement` 上手写的，零反射，因为 NativeAOT 会把 Newtonsoft 需要的构造函数元数据裁掉（RePKG_Re.Cli/Command/BatchManifest.cs:51-54）。**键名按不区分大小写匹配** —— `onlyPaths`、`OnlyPaths` 和 `ONLYPATHS` 是同一个键（RePKG_Re.Core/Json/LegacyJson.cs:50-67）。值不是：`mode` 用 `OrdinalIgnoreCase` 比较（RePKG_Re.Cli/Command/BatchManifest.cs:27-34），`preset` 在匹配之前先转小写（:424）。

### 根

| 键 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `mode` | string | 缺省即 `extract` | `extract` \| `mpkg` \| `pkg` \| `pack` \| `inspect`；`mode` 为空或缺省都合法，走 extract 那条路径（RePKG_Re.Cli/Command/BatchManifest.cs:191-196, RePKG_Re.Cli/Command/Batch.cs:92-95） |
| `threads` | int | `0` | `0` = 回落；解析顺序是 `--threads` > `manifest.threads` > 物理核心数（RePKG_Re.Cli/Command/Batch.cs:39-47） |
| `wallpapers` | array | 必填，非空 | RePKG_Re.Cli/Command/BatchManifest.cs:81-94，在 :204-208 校验 |
| `options` | object | 所有键都取各自默认值 | RePKG_Re.Cli/Command/BatchManifest.cs:96-139 |

### `wallpapers[]`

| 键 | 类型 | 默认值 | 在哪些 mode 下有意义 |
| --- | --- | --- | --- |
| `id` | string | 必填 | 全部 —— 一个由调用方自己定的不透明标记，在该壁纸的每一条事件里都作为 `id` 原样回显（RePKG_Re.Cli/Command/BatchManifest.cs:383-386） |
| `input` | string | 必填 | 全部 —— 一个 `.pkg`/`.mpkg` 文件，或被递归搜索的目录；`pack` 要的是工程目录（或多个工程目录的父目录），并且故意不再往里递归第三层（RePKG_Re.Cli/Command/BatchManifest.cs:388-394） |
| `output` | string | 除 `inspect` 外必填 | 全部 —— RePKG_Re.Cli/Command/BatchManifest.cs:212-215 |
| `outputName` | string | 源包名（pack：工程目录名） | `mpkg`、`pkg`、`pack` —— 产出包的文件名主干；非法文件名字符替换为 `_`，一张壁纸产出多个包时追加 `_<源包名>`，让它们无法互相覆盖（RePKG_Re.Cli/Command/MpkgRunner.cs:413-442） |
| `options` | object | 缺省 = 全部继承全局 `options` | `mpkg`（`inspect` 也读它）—— RePKG_Re.Cli/Command/BatchManifest.cs:404-408 |

`inspect` 故意免掉 `output` 的要求：它一个字节都不写，所以要一个目录只会让人以为它可能用得上（RePKG_Re.Cli/Command/BatchManifest.cs:212-215）。

### `wallpapers[].options` —— 九个稀疏键

每个键都可空，因为“没写”和“写成 `false`/`1`”是两回事；模型正是为此才单列一个类型（RePKG_Re.Cli/Command/BatchManifest.cs:441-458）。只有真正写了的键才覆盖，所以优先级是 显式键 > 条目 `preset` > 全局（含全局预设）> 缺省（:289-301）。

| 键 | 类型 | 覆盖什么 |
| --- | --- | --- |
| `preset` | string `1x`/`2x`/`4x` | 只在该条目没写 `mpkgReduction` 和 `mpkgEtc2` 时补这两格 |
| `mpkgMagic` | string | 输出包的 magic |
| `keepAudio` | bool | `sounds/*.mp3` 是否保留 |
| `noLz4` | bool | 是否对物化后的 mip 尝试 LZ4 |
| `mpkgReduction` | int | 缩小倍数 |
| `mpkgEtc2` | bool | 输出 ETC2 RGBA8（`format=5`）还是 RGBA8 |
| `mpkgNoShaderCompat` | bool | GLSL → GLSL ES 改写 |
| `mpkgNoDematerialize` | bool | `.tex` 逐字节照搬 |
| `mpkgShrinkDx` | bool | 解码并重缩 DXT 载荷 |

条目级覆盖之所以存在的理由本身：没有它，想要三个档位的调用方就得跑三批而不是一批（RePKG_Re.Cli/Command/BatchManifest.cs:404-407）。

### `options` —— 29 个全局键

下面的默认值是解析器产出的结果；解析处在 RePKG_Re.Cli/Command/BatchManifest.cs:96-139，模型在 :461-566。

| 键 | 类型 | 默认值 | 模式 |
| --- | --- | --- | --- |
| `overwrite` | bool | `false` | 四个会写文件的模式 |
| `onlypaths` / `ignorepaths` | string[] | 无 | extract |
| `pathsDepth` | int | `0`（不限层数） | extract |
| `onlyexts` / `ignoreexts` | string[] | 无 | extract（解析前过滤） |
| `outputOnlyExts` / `outputIgnoreExts` | string[] | 无 | extract（写出级过滤） |
| `singleDir` | bool | `false` | extract |
| `noTexConvert` | bool | `false` | extract |
| `onlyTexImages` | bool | `false` | extract |
| `filterEffectImages` | int | `0` = 关闭，否则 1-100 | extract —— 按整数读取，而 `--filter-effect-images` 是 `double`（RePKG_Re.Cli/Command/BatchManifest.cs:119 vs RePKG_Re.Cli/Cli/CliBuilder.cs:133） |
| `preset` | string | 无 | mpkg / inspect |
| `mpkgMagic` | string | 为空时 `PKGM0019` | mpkg（RePKG_Re.Cli/Command/BatchManifest.cs:325） |
| `keepAudio` | bool | `false` —— 音频被删除 | mpkg |
| `noLz4` | bool | `false` | mpkg |
| `mpkgReduction` | int | `1`（:125, :520） | mpkg / inspect |
| `mpkgEtc2` | bool | `false`（:126） | mpkg / inspect |
| `mpkgNoShaderCompat` | bool | `false` | mpkg |
| `mpkgNoDematerialize` | bool | `false` | mpkg / inspect —— 父开关，见下文 |
| `mpkgShrinkDx` | bool | `false` | mpkg / inspect |
| `pkgMagic` | string | 为空时 `PKGV0018` | pkg 与 pack（RePKG_Re.Cli/Command/BatchManifest.cs:352, :367） |
| `noDematerialize` | bool | `false` | pkg |
| `keepReductionKey` | bool | `false` | pkg |
| `packKeepSourceImages` | bool | `false` | pack |
| `packNoEncode` | bool | `false` | pack |
| `packNoLooseMetadata` | bool | `false` | pack |
| `packDxt` | string `dxt1`/`dxt3`/`dxt5` 或 `1`/`3`/`5` | 无 = 直通 blob | pack |
| `packExcludePaths` | string[] | 无 | pack |

`noDematerialize` 和 `mpkgNoDematerialize` 读自同一个块，所以给自己的 `mode` 写错了前缀不会被拒绝，只是被静默忽略（RePKG_Re.Cli/Command/BatchManifest.cs:128, :131）。`lazy` 没有对应的清单键：批处理用的就是它自己那套逐条目读取的循环，这个开关在那里没有意义（RePKG_Re.Cli/Command/BatchManifest.cs:263）。

## 校验

`Validate()` 在加载期、解析之后运行，每一次失败都是 stderr 上一行加上 `Environment.Exit(1)` —— 一共五处（RePKG_Re.Cli/Command/BatchManifest.cs:189-242）：

| 规则 | 失败文本前缀 | 行号 |
| --- | --- | --- |
| `mode` 必须是那五个之一，或为空 | `Invalid manifest: unknown mode` | :191-196 |
| `threads >= 0` | `threads must be >= 0` | :198-202 |
| `wallpapers` 非空 | `wallpapers list must not be empty` | :204-208 |
| 每条条目都有 `id` + `input`（除非是 `inspect`，还要有 `output`） | `each wallpaper needs non-empty id/input/output` | :210-221 |
| 在 `mpkg` 和 `inspect` 里，`ToMobileOptions` 按条目预跑一遍 | `Invalid manifest: <message>` | :227-241 |

最后这条规则之所以存在，是因为条目级覆盖能拼出一种任何全局视角都看不出来的非法组合 —— 一条开着 `mpkgEtc2`、解析出的 `mpkgReduction` 却是 1 的条目。这必须在一个包都没写之前就失败，而不是在第七张壁纸上失败；`inspect` 共用这项检查也是同一个理由，因为探测和转换读的是同一套档位（RePKG_Re.Cli/Command/BatchManifest.cs:223-227, :272-274）。

预设解析成 `1x` → 缩小 1、不编 ETC2；`2x` → 2 + ETC2；`4x` → 4 + ETC2，都在 trim 并把 `×` 映射成 `x` 之后（RePKG_Re.Cli/Command/BatchManifest.cs:417-431）。其它名字一律抛异常，而不是回落到 `1x`，否则清单里的一个笔误就会把整批包按原尺寸发出去（:100-104, :433-438）。预设只负责补缺省格：同一段里显式写了 `mpkgReduction` 或 `mpkgEtc2` 就以键为准，“2× 但仍保留 RGBA8”因此还表达得出来（RePKG_Re.Cli/Command/BatchManifest.cs:411-415）。

`ToMobileOptions` 内部的先后顺序是承重的：

1. `mpkgReduction < 1` 抛异常 —— 检查的是合并后的原始值，在任何派生之前，所以非法的 `0` 不会被照搬分支吞掉、悄悄按 1 跑过去（RePKG_Re.Cli/Command/BatchManifest.cs:303-307）。
2. `mpkgNoDematerialize` 是 `mpkgReduction`、`mpkgEtc2` 和 `mpkgShrinkDx` 的**父开关**：它为真时那三格一并规范化成 `1` / `false` / `false`（RePKG_Re.Cli/Command/BatchManifest.cs:309-321）。每个 `.tex` 都逐字节照搬，就没有什么可缩放或重编码的了；在这层规范化存在之前，清单可以写出“4× + fmt5 + 照搬” —— 四个开关全开，一个都不起作用。摘要行和 `inspect` 读数里的数字是规范化之后的，所以读数描述的是产物的实际样子。`noLz4` 故意不动：它同样没有作用对象，但它不改任何一个产物字节，也不出现在任何读数里，把 `true` 改写成 `false` 只会让清单和日志互相打脸（:314-315）。
3. 只有在那之后才交叉校验 `mpkgEtc2`：`etc2 && reduction == 1` 抛异常（:329-335），因为 ÷1 那条路发的是逐字节验证过的 RGBA8 形态。照搬开着时 `etc2` 已经是 `false`，所以“照搬 + 1× + fmt5”又合法了。
4. `mpkgShrinkDx` 不与 `mpkgReduction > 1` 做交叉校验（:337-340）：下层已经要求它了，而且“全局写一次 + 个别条目各自档位”是清单的常见写法 —— 报错会拦住一批合法的运行。

`singleDir` 是现在的键；旧键 `keepSubfolderStructure`（从调用方那一侧继承来的）名实相反 —— `true` 是压平 —— 它仍会被读取，并在 stderr 上带一条弃用警告。两个键并存时以 `singleDir` 为准，这种并存本身也会告警（RePKG_Re.Cli/Command/BatchManifest.cs:167-187）。

## 事件协议

stdout 上每行一个 JSON 对象，以换行结束，外面没有数组包着，也没有缩进。字符串字段由同一个辅助方法转义，它处理 `"` `\` `\b` `\f` `\n` `\r` `\t`，把小于 `0x20` 的控制字符写成 `\uXXXX`，并把空引用渲染成字面的 `null`（RePKG_Re.Core/Json/LegacyJson.cs:229-249）。在并行的那些模式里，跨壁纸的行序不保证，所以 `id` 是分组键。

### `type:"batch"`, `action:"done"`

字段：`type`、`action`。没有 `id`。由五条 mode 路径各发一次，在整轮跑完之后（RePKG_Re.Cli/Command/Batch.cs:63, :72, :80, :88, :95）。下面是一次 `mode: extract` 的实抓输出，包有 128 条条目，取头几行和最后两行：

```text
{"id":"3577990983","type":"wallpaper","action":"start","total_entries":128}
{"id":"3577990983","type":"entry","entry":"effects/filmgrain/effect.json","pos":1,"total":128}
* Extracting: effects/filmgrain/effect.json
{"id":"3577990983","type":"wallpaper","action":"done"}
{"type":"batch","action":"done"}
```

这些行是从出厂 exe 抓下来的。第三行不是 JSON：给人看的 `* Extracting:` 行与事件在同一条流上交错，这就是解析器必须过滤的原因（[stdout 与 stderr](#stdout-与-stderr)）。

### `type:"wallpaper"`, `action:"start"`

字段：`id`、`type`、`action`、`total_entries`；仅 `mode: pack` 另有 `name`（工程目录名）（RePKG_Re.Cli/Command/Pack.cs:331-333）。`total_entries` 就是那张壁纸的分母：extract 里是过滤后的条目数（RePKG_Re.Cli/Command/Batch.cs:236-242），`inspect` 里是包数（RePKG_Re.Cli/Command/InspectRunner.cs:64-65），mpkg/pkg/pack 里是找到的那些包的条目总数。

`start` 在该壁纸的任何条目入队之前就发布，因为调用方是在 `start` 到达时搭它的进度行的，先来一条 entry 事件就会推动一个状态仍写着 waiting 的进度条（RePKG_Re.Cli/Command/Batch.cs:239-242）。在 pack 里，总数是靠第一个进度回调才知道的，所以分母是准的，而不需要预先遍历一遍目录（RePKG_Re.Cli/Command/Pack.cs:221-225, :204）。

### `type:"wallpaper"`, `action:"done"`

字段：`id`、`type`、`action`；成功路径上 `mpkg`、`pkg` 和 `pack` 还带 `converted`。`converted` 是那张壁纸写出的**文件名**（不是路径）用 `|` 连成的列表（RePKG_Re.Cli/Command/MpkgRunner.cs:260-268, RePKG_Re.Cli/Command/PkgRunner.cs:101-102, RePKG_Re.Cli/Command/Pack.cs:217-218）。真实的一行：`{"id":"1","type":"wallpaper","action":"done","converted":"demo.mpkg"}`。

光秃的形式（不带 `converted`）用来收尾那些提前退出的路径 —— 输入找不到、无事可做、输出目录创建不出来（RePKG_Re.Cli/Command/Batch.cs:380-381, RePKG_Re.Cli/Command/MpkgRunner.cs:529-530, RePKG_Re.Cli/Command/Pack.cs:335-336, RePKG_Re.Cli/Command/InspectRunner.cs:132-133）。一张壁纸总是恰好收到一条 `done`，失败时也一样：在 extract 里，由最后完成它某条条目的那个工作线程在一个 `Interlocked` 计数器下发出它（RePKG_Re.Cli/Command/Batch.cs:328-336）；在 mpkg 里，一个按壁纸分组的计数器等它所有包跑完，因为它们在不同线程上结束，按包发的话会把 `converted` 截短（RePKG_Re.Cli/Command/MpkgRunner.cs:157-159）。

### `type:"entry"`

字段：`id`、`type`、`entry`、`pos`、`total`。`entry` 是用正斜杠写的条目路径；在打包那几种模式里则是正在写入的那条条目。在条目被处理之前发出，每条一次（RePKG_Re.Cli/Command/Batch.cs:256-260, RePKG_Re.Cli/Command/MpkgRunner.cs:409-411, RePKG_Re.Cli/Command/PkgRunner.cs:194-199, RePKG_Re.Cli/Command/Pack.cs:341-347）。

`pos` 的含义按模式不同，这一点要紧：

| 模式 | `pos` 行为 |
| --- | --- |
| extract | 每张壁纸从 1 起严格递增；“一条条目一个事件、不断号”是一条契约，由 `Batch_Entry_Events_Pos_Are_Contiguous_Serial` 断言（RePKG_Re.Tests/BatchTests.cs:891），调用方也用它来报出死在哪一条条目上（RePKG_Re.Cli/Command/Batch.cs:254-258） |
| mpkg / pkg / pack | 被钳到 `total`（RePKG_Re.Cli/Command/MpkgRunner.cs:400-405, RePKG_Re.Cli/Command/PkgRunner.cs:197, RePKG_Re.Cli/Command/Pack.cs:345）。分母只数输入包里的条目，而 `project.json` 和预览图是在打包过程中加进来的，所以不钳的计数器会报出超过 100% |

所以在打包那几种模式里 `pos` 会在上限处重复。把它当进度提示用，不要当事件计数用；保证连续的是 extract 模式。

### `type:"error"`

字段：`id`、`type`、`entry`、`msg`。每处失败一行；运行继续。条目级的问题只有这一个通道，而它也承载转换器的警告 —— 那些改写与跳过的报告若不是错误，就改走 stdout 上的 `*` 行，免得一条例行说明看起来像失败（RePKG_Re.Cli/Command/MpkgRunner.cs:383-389, RePKG_Re.Cli/Command/PkgRunner.cs:142-143, RePKG_Re.Cli/Command/Pack.cs:253-263, :198）。输入缺失时真实的一行：

```json
{"id":"x1","type":"error","entry":"C:/nope/missing","msg":"Input path not found"}
```

### `type:"inspect"` —— 25 个字段，每个包一条

只在 `mode: inspect` 下发出，在该壁纸的 `start` 之后、`done` 之前（RePKG_Re.Cli/Command/InspectRunner.cs:89-115）。一个 4 条条目的测试包的真实输出：

```json
{"id":"1","type":"inspect","file":"C:\\...\\.hermes\\serve-test\\test.pkg","entries":4,"bytes":52,"tex":1,"texBytes":14,"passthrough":0,"dxt":0,"dxtBytes":0,"raw":0,"mask":0,"video":0,"noimages":0,"unreadable":1,"audio":0,"audioBytes":0,"scene":false,"reduction":2,"etc2":true,"shrinkDx":false,"dematerialize":true,"wouldReduce":0,"largestTex":14,"failed":false}
```

| 字段 | 类型 | 字段 | 类型 |
| --- | --- | --- | --- |
| `id` | string（回显） | `dxt` | int（DXT 载荷） |
| `type` | `"inspect"` | `dxtBytes` | long |
| `file` | string（按解析结果） | `raw` | int |
| `entries` | int | `mask` | int |
| `bytes` | long（各条目长度之和） | `video` | int |
| `tex` | int | `noimages` | int（没有 TEX 容器） |
| `texBytes` | long | `unreadable` | int |
| `passthrough` | int（PNG/JPEG blob） | `audio` | int |
| `audioBytes` | long | `scene` | bool（存在 `scene.json`） |
| `reduction` | int（规范化后） | `failed` | bool |
| `etc2` | bool（规范化后） | `shrinkDx` | bool（规范化后） |
| `dematerialize` | bool | `wouldReduce` | int（这一档位真正会动的条目数） |
| `largestTex` | long | | |

`reduction`/`etc2`/`shrinkDx`/`dematerialize` 是父开关规范化之后的值，所以探针绝不会报出一个起不了作用的档位。`wouldReduce` 是这个模式存在的全部理由：一张全是 DXT5 纹理的壁纸，选 4× 和选 1× 产出同样的字节，而照搬那条路做这件事时什么都不解释，所以单看 `缩小 0` 分不清“这里没有能缩的东西”和“能缩它的那颗开关是关着的”（RePKG_Re.Cli/Command/InspectRunner.cs:9-18）。三个数一起读就能回答：材质构成、档位、`wouldReduce`。`failed` 与那个包随附的 `error` 事件互相对应（:76-83）。

### 仅 extract 的形态（`extract` 命令，不是 batch）

批处理里的 `mode: extract` 是那张多壁纸协议。独立的 `extract` 命令共用 `ExtractContext`，发出的形态**不带 `id`**，批处理的解析器不能指望它有：

| 行 | 出处 |
| --- | --- |
| `{"type":"wallpaper","action":"start","total_entries":N}` | RePKG_Re.Cli/Command/ExtractContext.cs:341 and :382 |
| `{"pos":N,"total":M}` —— 裸的进度行，没有 `type` 字段 | RePKG_Re.Cli/Command/ExtractContext.cs:346 and :392 |
| `{"type":"entry","pos":N,"total":M,"action":"converting","entry":"…"}` | RePKG_Re.Cli/Command/ExtractContext.cs:585 |

`converting` 那一行把路径直接内插进去，没走那个转义辅助方法，所以一个含 `"` 或 `\` 的路径只会让这一行变成非法 JSON（RePKG_Re.Cli/Command/ExtractContext.cs:585，对比 RePKG_Re.Core/Json/LegacyJson.cs:229-249 的辅助方法）。批处理路径总是传一个 `eventId`，所以它们用的是转义过的 `error` 形态（RePKG_Re.Cli/Command/ExtractContext.cs:619-628）。

## stdout 与 stderr

stdout 是事件通道，但它并不干净，里面还有给人看的文字；stderr 从不承载事件。所以调用方的解析规则是：**只把以 `{` 开头的行当协议；其余一切都是装饰。**代码在它写装饰的那几个点上把这条规则说了出来（RePKG_Re.Cli/Command/MpkgRunner.cs:383-384, RePKG_Re.Cli/Command/InspectRunner.cs:117, RePKG_Re.Cli/Command/Pack.cs:255-256）。

| 流 | 内容 |
| --- | --- |
| stdout | 全部 JSON 事件；`* Extracting:` / `* Copying:` / `* Skipping…`（RePKG_Re.Cli/Command/ExtractContext.cs:572, :427, :423）；`* Reading: <tex>`（RePKG_Re.Cli/Command/ExtractContext.cs:675）；`### Extracting package:` 这类表头（RePKG_Re.Cli/Command/ExtractContext.cs:318, :365）；mpkg/pkg/pack 的摘要行与明细行（RePKG_Re.Cli/Command/MpkgRunner.cs:79-92, :378-386; RePKG_Re.Cli/Command/PkgRunner.cs:137-140）；`* inspect …` 读数（RePKG_Re.Cli/Command/InspectRunner.cs:119-124）；`Done`（RePKG_Re.Cli/Command/ExtractContext.cs:113, :123） |
| stderr | gate 读数 `* gate: avail=…MB (…) threads=… (…)`（RePKG_Re.Cli/Command/Batch.cs:49-53）；`* mpkg workers=… packages=…`（RePKG_Re.Cli/Command/MpkgRunner.cs:66-67）；`* Memory trim failed:`（RePKG_Re.Cli/Command/Batch.cs:371）；所有清单错误与弃用警告（RePKG_Re.Cli/Command/BatchManifest.cs:44, :58, :178-184, :194-237）；`--dxt` 非法（RePKG_Re.Cli/Cli/CliBuilder.cs:84）；`--filter-effect-images` 非法（RePKG_Re.Cli/Command/ExtractContext.cs:58-59）；info 的那三处参数错误（RePKG_Re.Cli/Command/Info.cs:51, :59, :83） |

gate 那一行走 stderr，和这里其它所有诊断同一个理由：stdout 留给事件（RePKG_Re.Cli/Command/Batch.cs:49-50）。它同时也是分辨内存闸读到的是容器限额还是宿主余量的唯一办法。

## 工作线程模型

extract 模式的批处理跑一条全局条目队列、N 个工作线程（RePKG_Re.Cli/Command/Batch.cs:99-105）。

- `BlockingCollection<BatchEntryItem>` 是**无界**的、FIFO。无界可以接受，因为排队的项只装元数据 —— 路径、偏移、长度，约 100 字节 —— 从不装条目字节；内存的上限改由工作线程数提供，因为在途的条目至多是 工作线程数 × 一条条目（RePKG_Re.Cli/Command/Batch.cs:100-102, :124-127, RePKG_Re.Cli/Command/Batch.cs:384-401）。
- 粒度是一条条目，所以一个有几千条条目的壁纸能让所有工作线程都忙起来；按整张壁纸分任务的话，其余人就会排在一个大包后面闲着。
- 入队按壁纸进行、消费又是 FIFO，所以一张大壁纸会把它后面的全部堵住 —— 队头阻塞来自这个顺序本身，不是来自工作线程的启动（RePKG_Re.Cli/Command/Batch.cs:125-126）。
- `ThreadPool.SetMinThreads(_threads, _threads)` 在 `Run` 开头调用一次（RePKG_Re.Cli/Command/Batch.cs:120-122）。注释还在为一个 `net472` 宿主那种缓慢的线程池扩容讲道理；项目目标是 net10.0，所以那句措辞是遗留，但这个调用仍然是让头几秒就达到所请求并发度的东西。
- 工作线程在入队**之前**就启动，所以第一个包的条目会在下一个包的表还在解析时就被取走 —— 不再有“先把所有包解析完，再解包”那种停顿。旧顺序原本只是为了别让一个有界队列被填满；队列改成无界之后，那个理由就不成立了（RePKG_Re.Cli/Command/Batch.cs:136-141）。
- `queue.CompleteAdding()` 放在 `finally` 里，因为入队一旦抛异常、完成信号就永远不会发出，`GetConsumingEnumerable` 就永远不结束，压在它下面的 `Task.WaitAll` 就挂住（RePKG_Re.Cli/Command/Batch.cs:143-155）。
- 每张壁纸的条目先在本地收集，直到它的 `total` 已知、它的状态登记好、它的 `start` 已发出，才发布出去，所以工作线程绝不会收到一条状态还不存在的项（RePKG_Re.Cli/Command/Batch.cs:163-167, :236-245）。
- 需要转换 TEX 的条目在处理之前向内存闸要一个估算；原样复制只靠工作线程上限（RePKG_Re.Cli/Command/Batch.cs:268-289）。在每张壁纸的边界上，这一轮会试着压缩 LOH、回收两次、裁剪工作集，并节流到每 5 秒一次尝试，好让一批小壁纸不必为此付账（RePKG_Re.Cli/Command/Batch.cs:328-353）。

打包那几种模式是另一种形状：`MpkgRunner` 把条目的产出铺给上限 16 个工作线程，因为每个线程都可能握着一份 ~250 MB 的在制载荷，而写入被串行化（RePKG_Re.Cli/Command/MpkgRunner.cs:29-33, :47-54）；所有 stdout 写入都过一把锁，因为 `Console.WriteLine` 保证一行不会被交错，却不保证属于同一行的两次写入待在一起（RePKG_Re.Cli/Command/MpkgRunner.cs:35-40, :518-524）。`pkg` 和 `pack` 把壁纸级并发封在 2，而 `inspect` 原样用调用方给的线程数，因为它什么都不写（RePKG_Re.Cli/Command/PkgRunner.cs:21, RePKG_Re.Cli/Command/Pack.cs:134-151, RePKG_Re.Cli/Command/Batch.cs:84-89）。细节见[内存与线程](Memory-And-Threading-zh)。

## 取消

`Console.CancelKeyPress` 被吞掉：置起 `RepkgCli.Closing`，`e.Cancel = true` 拦住运行时终止进程（RePKG_Re.Cli/RepkgCli.cs:37-42）。随后这个标志在五处条目边界上被轮询，每一处都调 `Environment.Exit(0)`：

| 位置 | 处于管线的哪一步 |
| --- | --- |
| RePKG_Re.Cli/Command/ExtractContext.cs:519-520 | 在解某一条条目之前 |
| RePKG_Re.Cli/Command/ExtractContext.cs:672-673 | 在载入某个 TEX blob 之前 |
| RePKG_Re.Cli/Command/MpkgRunner.cs:303 | 在发出某条打好的条目之前 |
| RePKG_Re.Cli/Command/PkgRunner.cs:131-132 | 在发出某条反向转换的条目之前 |
| RePKG_Re.Cli/Command/Pack.cs:242 | 在写入新包的某条条目之前 |

所以 Ctrl+C 会在条目之间协作式退出，退出码 0，没有 `batch done`。注意这里的退出码 0 是“停下来了”而不是“跑完了” —— 调用方只能靠 `{"type":"batch","action":"done"}` 那一行有没有到过来分辨这两者。这是唯一一条退出码 0 会骗人的路径，而且父进程根本走不到它：WE Tool 是用 `Process.Kill` 结束子进程的（父仓库里 `WE Tool/Service/RepkgCliService.cs:116`、`:312`、`:831`），所以 `CancelKeyPress` 从不触发，这套机制只服务于坐在控制台前的人。

## 对接建议

1. 用事件流判定成功，不要用退出码。把 `{"type":"batch","action":"done"}` 当作完成信号，按 `id` 统计 `type:"error"` 事件得到失败明细，并把“没有 `batch done`”当作崩溃。退出码 0 而没有那一行，说明进程死了或被取消；退出码 1 说明清单或某个参数被拒绝，什么都没跑，原因在 stderr 上。条目级和壁纸级的错误从不抬高退出码（RePKG_Re.Cli/Cli/CliBuilder.cs:265）。
2. 给每张壁纸一个唯一的 `id`，并把所有状态都挂在它上面：并发壁纸的行是交错的，而 `entry`/`pos` 每张壁纸重来一遍。
3. 两端都设成 UTF-8。子进程里的 `Console.OutputEncoding = Encoding.UTF8`（RePKG_Re.Cli/RepkgCli.cs:20-22, RePKG_Re.Cli/Command/Batch.cs:34-35）只修好了写出的那一半；父进程也必须用 UTF-8 解码，也就是 `StandardOutputEncoding` 和 `StandardErrorEncoding`（父仓库里 `WE Tool/Service/RepkgCliService.cs:276-277` 和 `:685-688` 就是这么做的）。否则中文条目名传回来就是乱码 —— 源码里记下的一处具体损坏是 恶魔 → 榄旂帇。
4. 按 `{` 过滤。给人看的 `*` 行与事件共用 stdout；按行取 JSON 的解析若不过滤，就会在那些装饰上抛异常。
5. 预期 `msg` 文本一部分是中文（`--dxt` 和 `preset` 的报错是用中文写的：RePKG_Re.Cli/Command/Pack.cs:70, RePKG_Re.Cli/Command/BatchManifest.cs:307, :335, :437）。匹配事件的 `type`，必要时再匹配 `entry`；绝不要匹配消息措辞。
6. 不要以为本工具会自己重启。崩溃重启的循环，包括“第二次失败就跳过这张壁纸”和三次尝试的上限，都由调用方负责，并且刻意放在进程边界之外（父仓库，`WE Tool/Service/RepkgChild.cs:12-14`）。一个在批次中途死掉的子进程会留下一张写了一半的壁纸：哪几张被碰过，靠的是每张壁纸那条 `done`。
7. 每次重试只重发一张壁纸，不是整份清单：`overwrite: false` 让已经完成的文件和包被跳过，而不是重复一遍（RePKG_Re.Cli/Command/PkgRunner.cs:109-116, RePKG_Re.Cli/Command/Pack.cs:268-270）。
8. `output` 可以由这一轮运行创建；`input` 必须已经存在，否则那张壁纸以一条 `error` 加一条 `done` 收尾（RePKG_Re.Cli/Command/Batch.cs:184-189）。

## 相关页面

- [CLI 参考](CLI-Reference-zh)
- [批处理模式](Batch-Modes-zh)
- [MPKG 往返](MPKG-Round-Trip-zh)
- [Pack 模式](Pack-Mode-zh)
- [内存与线程](Memory-And-Threading-zh)
