# 批处理模式

[English](Batch-Modes) | **简体中文**

`batch` 读一份 JSON 清单，对一串壁纸跑五个模式中的一个。这一页是地图：模式在哪里分发、每个模式接受什么输入、产出什么输出、各自驱动哪个执行器和哪个 Application 类、以及各自怎么定自己的并发规模。
逐模式的行为在别处 —— `mpkg` 和 `pkg` 见 [MPKG 往返](MPKG-Round-Trip-zh)，`pack` 见 [Pack 模式](Pack-Mode-zh)。清单的键见[批处理协议](Batch-Protocol-zh)。

## 分发

`Batch.Action` 把线程数解析一次，然后按固定顺序测试那些模式谓词，每个分支之后直接返回。

| 行号 | 谓词 | 执行器 |
| --- | --- | --- |
| `RePKG_Re.Cli/Command/Batch.cs:55` | `IsMpkg` | `MpkgRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:67` | `IsPkg` | `PkgRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:76` | `IsPack` | `PackRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:84` | `IsInspect` | `InspectRunner` |
| `RePKG_Re.Cli/Command/Batch.cs:92-94` | 以上都不是 | `BatchRunner`（extract，默认） |

这些谓词就是拿清单的 `mode` 字段做纯字符串比较，用 `StringComparer.OrdinalIgnoreCase`（`RePKG_Re.Cli/Command/BatchManifest.cs:27-34`）。`Mode` 没设置时一个都不匹配，所以 extract 是落到底的默认分支；设了值但无法识别的那种在加载期就被拒绝，退出码 1（`RePKG_Re.Cli/Command/BatchManifest.cs:191-196`）。那个字段的注释列了五个模式，并写明每个都有自己的执行器（`RePKG_Re.Cli/Command/BatchManifest.cs:21-25`）。

线程数是：`--threads` 为正就用它，否则 `manifest.threads` 为正就用它，再否则用**物理**核心数 —— 注释给了理由：超线程在这里不增加吞吐，只会让内存翻倍（`RePKG_Re.Cli/Command/Batch.cs:39-47`）。这同一个数字随后被每个执行器各自再封一次上限。

### 退出码与流的规则

这些规则对每个模式都成立，分发因此才只有五个分支那么深。正常跑完总是以 0 退出，错误以 JSON 事件传输；只有参数或清单的错误才以 1 退出（`RePKG_Re.Cli/Command/Batch.cs:26-29`）。输出编码在 `Action` 开头被强制成 UTF-8，因为事件 JSON 可能带上非 ASCII 的壁纸名，而被重定向的默认 ANSI 代码页会把它们弄乱（`:34-35`）。诊断读数 —— gate 那一行、逐包的摘要 —— 走 stderr，或者走以 `*` 开头的 stdout 注释行，绝不进事件流，这样调用方的解析器就能按开头的 `{` 取用（`RePKG_Re.Cli/Command/Batch.cs:49-53`、`RePKG_Re.Cli/Command/MpkgRunner.cs:383-386`）。

## 五个模式

| 模式 | 执行器 | 主要 Application 类 | 并发上限 | 输出粒度 |
| --- | --- | --- | --- | --- |
| `extract` | `BatchRunner`（`RePKG_Re.Cli/Command/Batch.cs:105`） | `ExtractContext`（`RePKG_Re.Cli/Command/ExtractContext.cs:23`） | `threads`，最低取 1（`RePKG_Re.Cli/Command/Batch.cs:115`）；工作线程数是对内存驻留唯一的硬约束 | 每条条目一个文件，外加一张转换出的图片和一个 `.tex-json`（`RePKG_Re.Cli/Command/ExtractContext.cs:524-607`） |
| `mpkg` | `MpkgRunner`（`RePKG_Re.Cli/Command/MpkgRunner.cs:27`） | `MobilePackageConverter`（`RePKG_Re.Application/Package/MobilePackageConverter.cs:196`）+ `MobilePackagePipeline`（`RePKG_Re.Application/Package/MobilePackagePipeline.cs:34`） | `min(threads, 16)`（`RePKG_Re.Cli/Command/MpkgRunner.cs:33,52`） | 每个源包一个 `.mpkg`（`RePKG_Re.Cli/Command/MpkgRunner.cs:164-165`） |
| `pkg` | `PkgRunner`（`RePKG_Re.Cli/Command/PkgRunner.cs:19`） | `PcPackageConverter`（`RePKG_Re.Application/Package/PcPackageConverter.cs:59`） | `min(threads, 2)`（`RePKG_Re.Cli/Command/PkgRunner.cs:21,32`） | 每个源包一个 `.pkg`（`RePKG_Re.Cli/Command/PkgRunner.cs:107`） |
| `pack` | `PackRunner`（`RePKG_Re.Cli/Command/Pack.cs:141`） | `LoosePackageBuilder`（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:84`） | `min(threads, 2)`（`RePKG_Re.Cli/Command/Pack.cs:143,151`） | 每个壁纸工程目录一个 `.pkg`（`RePKG_Re.Cli/Command/Pack.cs:135`） |
| `inspect` | `InspectRunner`（`RePKG_Re.Cli/Command/InspectRunner.cs:20`） | `MobilePackageProbe`（`RePKG_Re.Application/Package/MobilePackageProbe.cs:86`） | 原样用 `threads`，最低取 1（`RePKG_Re.Cli/Command/InspectRunner.cs:31`） | 完全不产文件；每个包一条 `inspect` 事件 |

这些上限在各构造函数里设定，不是共享的配置。背后是三种不同的并发形态。

- **extract** 跑一条全局条目队列，由 `threads` 个工作线程取用，线程池预先加热到那个规模，好让扩容爬坡不拖住头几秒（`RePKG_Re.Cli/Command/Batch.cs:120-141`）。`MemoryGate` 只限 TEX 转换，因为内存那一项是 ImageSharp 位图；原样复制只由工作线程数封顶（`RePKG_Re.Cli/Command/Batch.cs:268-287`）。
- **mpkg** 并行的对象是*条目*，不是壁纸。壁纸循环只读表、只做计划；昂贵的产出工作铺到各工作线程上，而每个包各有一个提交线程（`RePKG_Re.Cli/Command/MpkgRunner.cs:14-16`）。16 这个天花板是在物理核心数之上再压的一道硬上限，因为任何工作线程都可能握有一条 250 MB 量级的在制条目（`RePKG_Re.Cli/Command/MpkgRunner.cs:29-33`）。
- **pkg**、**pack** 和 **inspect** 对壁纸用 `Parallel.ForEach`，`MaxDegreeOfParallelism` 设成各自的上限（`RePKG_Re.Cli/Command/PkgRunner.cs:36-39`、`RePKG_Re.Cli/Command/Pack.cs:156-157`、`RePKG_Re.Cli/Command/InspectRunner.cs:36-37`）。

那两个为 2 的上限各在注释里带自己的理由。`PkgRunner` 做的是前向转换的反向，所以要把一整张 RGBA8 图像拉进内存才能重编码成 PNG —— 一张 4K 图像约 50 MB 像素，另加 PNG 的暂存缓冲（`RePKG_Re.Cli/Command/PkgRunner.cs:12-15`）。`PackRunner` 说了同一个形状：打包在一张纹理落地之前会把它握在内存里，所以照搬 extract 的物理核心数默认值，就会把几百兆的条目按核心数乘一遍（`RePKG_Re.Cli/Command/Pack.cs:138-139`）。`InspectRunner` 两个都不需要，因为它什么都不写，峰值就是一条条目的字节（`RePKG_Re.Cli/Command/InspectRunner.cs:18`）—— 因此它把 `threads` 原样透传。

还有一条跨模式的不变式，在每个执行器里都在同一个位置：逐条目的路径一开头就测 `RepkgCli.Closing`，置起就退出进程（`RePKG_Re.Cli/Command/ExtractContext.cs:672-673`、`RePKG_Re.Cli/Command/MpkgRunner.cs:303`、`RePKG_Re.Cli/Command/PkgRunner.cs:131-132`、`RePKG_Re.Cli/Command/Pack.cs:242`）。这就是为什么凡是产出文件的模式，关停请求都在条目之间生效、而不是写一半时生效。

在 `MobilePackagePipeline` 内部，工作线程数只是三道闸中的一道；另外两道是每包的在途窗口和对同时活跃包数的上限，两者都从工作线程数取默认（`RePKG_Re.Application/Package/MobilePackagePipeline.cs:18-23`，默认值在 `:108-117`）。`MpkgRunner` 用的就是默认值（`RePKG_Re.Cli/Command/MpkgRunner.cs:61`）。

## 为什么 extract 能把写入交出去，而打包模式不能

mpkg 分支那处的注释把这道划分直说了（`RePKG_Re.Cli/Command/Batch.cs:56-60`）：打包产出的是单个文件，其条目必须按表的顺序写入、偏移再回填，所以**写入**不能交给一个共用的工作线程池 —— 但**计算**可以，而这正是它与 extract 执行器唯一的区别。

管线的注释给了这道划分之所以能存在的理由（`RePKG_Re.Application/Package/MobilePackagePipeline.cs:11-16`，在 `RePKG_Re.Application/Package/MobilePackageConverter.cs:186-189` 里重复了一遍）：一条条目产出的字节只取决于它自己那条源条目，而它的偏移是之前所有产出长度之和。前者是可以尽情并行的；后者天生是串行的。extract 两个约束都没有，因为每条条目自己就是一个输出文件 —— 所以它的队列从一头到另一头搬运条目，唯一必须保住的是每张壁纸的进度记账（`RePKG_Re.Cli/Command/Batch.cs:100-104`）。

在 `MpkgRunner` 里随之有两点后果。事件交错需要一把锁：N 个提交线程加上主线程都在写 stdout，`Console.WriteLine` 并不保证合成一行的那两次写入保持完整，被劈开的行到调用方那里就是一条截断的 JSON（`RePKG_Re.Cli/Command/MpkgRunner.cs:35-40`、`:518-524`）。而一张壁纸的 `done` 也不能由任何单个包的回调发出，因为那些包在不同线程上结束；要靠一个计数器等齐全部，`converted` 列表才不会是残缺的（`RePKG_Re.Cli/Command/MpkgRunner.cs:157-158`，由 `:208-268` 的 `WallpaperGroup` 实现）。

`PkgRunner` 坐在这两种形状中间：它保留壁纸级并发 2 和它自己那套逐包串行写入，所以既不需要提交线程也不需要计数器。分发那处的注释说它与 mpkg 是同一套架构，只是尚未改造 —— 并明确说了不是另一套规则（`RePKG_Re.Cli/Command/Batch.cs:56-60`、`RePKG_Re.Cli/Command/PkgRunner.cs:12-15`）。

## 各模式的输入形态

`wallpapers[].input` 是一个字段、两种读法家族。包那一侧的模式接受单个包文件，或被递归搜索的目录；`pack` 把意思反过来，要的是工程目录。

| 模式 | 解析入口 | 接受的输入 | 排序 |
| --- | --- | --- | --- |
| `extract` | 内联在 `EnqueueWallpaper` 里（`RePKG_Re.Cli/Command/Batch.cs:171-193`） | 一个 `.pkg`/`.mpkg` 文件，或任何深度都放着包的目录 | 按枚举顺序 |
| `mpkg` | `MpkgRunner.ResolvePackages`（`RePKG_Re.Cli/Command/MpkgRunner.cs:446-462`） | 同上；不是包的文件解析出空 | `scene.pkg` 在前 |
| `pkg` | `PkgRunner.ResolvePackages`（`RePKG_Re.Cli/Command/PkgRunner.cs:146-161`） | 同一条规则，另带一份私有副本 | `scene.pkg` 在前 |
| `pack` | `ProjectDirs.Resolve`（`RePKG_Re.Cli/Command/Pack.cs:119-131`） | 一个工程目录（含 `project.json` 或 `scene.json`），或直接子项就是工程的父目录 —— 绝不进到第三层 | 按目录名 ordinal 排序 |
| `inspect` | `MpkgRunner.ResolvePackages`（`RePKG_Re.Cli/Command/InspectRunner.cs:42`） | 按构造与 `mpkg` 一致 | `scene.pkg` 在前 |

`scene.pkg` 排在最前，是因为它就是移动端转换器要重写的那个包。mpkg 那个解析方法的注释说 `inspect` 是刻意共用这个方法的 —— 连这条排序规则一起 —— 因为同一份逻辑的两份副本迟早会分岔（`RePKG_Re.Cli/Command/MpkgRunner.cs:444-445`）。`PkgRunner` 是例外：它仍然带着自己那份同一逻辑的私有副本（`RePKG_Re.Cli/Command/PkgRunner.cs:146-161`）。`input` 字段的文档只记了 extract 和 pack 两种读法（`RePKG_Re.Cli/Command/BatchManifest.cs:388-394`）。

## 各模式的输出命名

| 模式 | 命名来源 | 目标已存在时 |
| --- | --- | --- |
| `extract` | 条目路径，`singleDir` 可选地把它压平（`RePKG_Re.Cli/Command/ExtractContext.cs:525-527`） | 除非 `overwrite`，否则跳过并附一条说明（`RePKG_Re.Cli/Command/ExtractContext.cs:568-569`） |
| `mpkg`、`pkg` | `outputName` 有就用它，否则用源包名；会做净化，一张壁纸产出多个包时追加源名作后缀（`RePKG_Re.Cli/Command/MpkgRunner.cs:411-442`） | 除非 `overwrite` 否则跳过（`RePKG_Re.Cli/Command/MpkgRunner.cs:169-176`、`RePKG_Re.Cli/Command/PkgRunner.cs:109-117`） |
| `pack` | `outputName` 有就用它，否则用工程目录名，走同一个 `ResolveStem`（`RePKG_Re.Cli/Command/Pack.cs:195`、`RePKG_Re.Cli/Command/MpkgRunner.cs:421-425`） | 绝不静默覆盖：`_1`、`_2`、…… 直到 `_999`（`RePKG_Re.Cli/Command/Pack.cs:268-285`） |

三件值得带走的事实。`outputName` 恰好只为这三个模式定义，对 extract 和 inspect 没有意义（`RePKG_Re.Cli/Command/BatchManifest.cs:398-402`）。净化的规则在前向和反向之间是刻意共用的 —— 一个壁纸标题在各平台应该得到同一个文件名，所以它用的是固定的跨平台字符集，而不是平台各自的 `Path.GetInvalidFileNameChars`（`RePKG_Re.Cli/Command/MpkgRunner.cs:425-442`）。而只有 `pack` 默认拒绝覆盖，理由在它自己的注释里：把输出指向 Steam 订阅目录、把下载来的原件冲掉，Wallpaper Engine 的哈希校验就会把内容当成损坏，整份重下（`RePKG_Re.Cli/Command/Pack.cs:268-272`）。

## 各模式的选项分组

清单里的 `options` 对象是一个扁平模型 `BatchOptionsModel`，但它的键在源码里按模式分节：共用的解包/过滤键，然后是标为仅 mpkg、仅 pkg、仅 pack 的几段（`RePKG_Re.Cli/Command/BatchManifest.cs:502`、`:540`、`:551`）。每个模式通过自己的转换方法读它，默认值和派生都在那里。

| 模式 | 转换方法 | 它决定什么 |
| --- | --- | --- |
| `extract` | `ToExtractOptions`（`RePKG_Re.Cli/Command/BatchManifest.cs:245-265`） | 把数组键拼成 CLI 选项所用的逗号分隔形式；强制 `Lazy = false`，因为批处理有自己的按需读取循环（`:263`） |
| `mpkg` | `ToMobileOptions`（`:275-344`） | 壁纸级覆盖、预设展开，然后是父开关的规范化 |
| `pkg` | `ToPcOptions`（`:347-356`） | magic 未设置时默认为 `PKGV0018` |
| `pack` | `ToPackOptions`（`:362-377`） | magic 同样默认 `PKGV0018`；读 `Pack*` 那一组 |
| `inspect` | `ToMobileOptions`，与 `mpkg` 同一个调用（`RePKG_Re.Cli/Command/Batch.cs:87`） | 刻意为之 —— 探针与转换器必须读到同一套档位 |

有两种行为属于这一层，而不是各模式各一份。`mpkgNoDematerialize` 不是与别人平级的开关：它被置起时，`reduction`、`etc2` 和 `shrinkDx` 在 `ToMobileOptions` 内部就规范化成 `1` / `false` / `false`，因为逐字节照搬不给它们留下可作用的对象；注释解释了这几个标志若平级，清单就能写出“4× + fmt5 + 全部照搬”—— 四个开关全开、一个都不生效（`RePKG_Re.Cli/Command/BatchManifest.cs:309-321`）。再有一条，壁纸级覆盖（`wallpapers[].options`）只对 `mpkg` 存在（`RePKG_Re.Cli/Command/BatchManifest.cs:404-408`），这就是 `mode:pack` 没有条目级档位的原因。

键的语义与完整键表归[批处理协议](Batch-Protocol-zh)那一页。

## pack 既是命令也是模式

`pack` 这个 CLI 命令和批处理里的 `mode: pack` 共用一个方法。命令处理器从解析好的参数构造 `PackOptions`，然后调 `Pack.Action`（`RePKG_Re.Cli/Cli/CliBuilder.cs:88`），后者创建一个线程数固定为 1 的 `PackRunner`，并对每个工程直接调 `PackOne`（`RePKG_Re.Cli/Command/Pack.cs:104-110`）。批处理那条路用清单的线程数构造同一个 runner，再通过 `Run` 驱动它，`Run` 里的 `Parallel.ForEach` 按壁纸调 `PackOne`（`RePKG_Re.Cli/Command/Batch.cs:79`、`RePKG_Re.Cli/Command/Pack.cs:154-158`、`:192`）。`PackOne` 本身是“一个工程目录 → 一个 `.pkg`”的唯一实现（`RePKG_Re.Cli/Command/Pack.cs:226`）。

所以这两个入口之间的差别只是外围的管线 —— 线程数，以及输出名和事件从哪里来 —— 从来不是打包行为本身。

## 事件差异

五个模式发出的是同四种事件：带 `action: start`/`done` 的 `wallpaper`、每条条目一个 `entry`、`error`，以及最后一条 `{"type":"batch","action":"done"}`（`RePKG_Re.Cli/Command/Batch.cs:63,72,80,88,95`）。差别在负载上。

| | `start` 带 | `done` 带 | 额外事件 |
| --- | --- | --- | --- |
| `extract` | `id`、`total_entries`（`RePKG_Re.Cli/Command/Batch.cs:241-242`） | 只有 `id`（`:380-381`） | 无 |
| `mpkg` | `id`、`total_entries`（`RePKG_Re.Cli/Command/MpkgRunner.cs:526-527`） | `id`、`converted` —— 目标文件名用 `\|` 连接（`:265-267`） | 无 |
| `pkg` | `id`、`total_entries`（`RePKG_Re.Cli/Command/PkgRunner.cs:185-186`） | `id`、`converted` —— 源名用 `\|` 连接（`:101-102`） | 无 |
| `pack` | `id`、`total_entries`、**`name`**（`RePKG_Re.Cli/Command/Pack.cs:331-333`） | `id`、`converted`（`:217-218`） | 无 |
| `inspect` | `id`、`total_entries` = 包数（`RePKG_Re.Cli/Command/InspectRunner.cs:64-65`） | 只有 `id`（`:132-133`） | 每个包一条 `"type":"inspect"`（`:89-115`） |

`pack` 多加了 `name`，因为一条清单条目可能解析出好几个工程目录，而单凭一个壁纸 id 说不清一串 `entry` 事件属于哪个工程。它的 `start` 推迟到第一个进度回调，那时总数已经已知，不必再走一遍目录（`RePKG_Re.Cli/Command/Pack.cs:199-205`、`:221-225`）；它的 `converted` 连的是产出的文件名，而不是源路径（`:209`）。

`inspect` 把包数报成 `total_entries` 而不是条目数，因为它宣告的工作单元就是一个包 —— 一次探测、一条 `inspect` 事件（`RePKG_Re.Cli/Command/InspectRunner.cs:64-65`）。那条事件是一个扁平的数字对象：条目与字节总数、`.tex` 按形态的分类、音频、场景文件是否存在、解析出的档位（`reduction`、`etc2`、`shrinkDx`、`dematerialize`）以及 `wouldReduce`（`:89-115`）。因为 `inspect` 和 `mpkg` 走同一个 `ToMobileOptions` 解析选项，清单侧的校验会在任何工作开始之前为这两者各跑一遍（`RePKG_Re.Cli/Command/BatchManifest.cs:227-241`）。

读清单时有值得知道的一处不对称：`inspect` 不要求每张壁纸给 `output`，因为它什么都不写，而一个用不上的目录只会让人以为它会写（`RePKG_Re.Cli/Command/BatchManifest.cs:212-215`）。

## 相关页面

- [批处理协议](Batch-Protocol-zh) —— 每个模式各自的清单键全集
- [MPKG 往返](MPKG-Round-Trip-zh) —— `mpkg` 和 `pkg` 到底对一个包做了什么
- [Pack 模式](Pack-Mode-zh) —— `pack` 管线从头到尾
- [内存与线程](Memory-And-Threading-zh) —— 内存闸与管线的那三道闸
- [架构](Architecture-zh) —— 这四个项目如何分工这些职责
