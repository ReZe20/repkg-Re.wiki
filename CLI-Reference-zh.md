# CLI 参考

[English](CLI-Reference) | **简体中文**

这一页按代码的定义记录命令面。`RePKG_Re.Cli/Cli/CliBuilder.cs` 是唯一权威；README 是一份摘要，会与代码有出入（见[README 与代码不一致之处](#readme-与代码不一致之处)）。这一页写给把本工具当进程拉起来的调用方 —— 对那类调用方来说，一个选项名写错、或退出码读错，代价就是一轮调试。

## 命令树

`BuildRoot()` 创建根命令（`Description: RePKG - Wallpaper Engine pkg extractor / tex converter`），并按这个顺序加进四个子命令：`extract`、`info`、`batch`、`pack`（RePKG_Re.Cli/Cli/CliBuilder.cs:19-29）。`--help` 按注册顺序列出它们。

任何地方都没有设 `root.Name`。System.CommandLine 回落到宿主入口程序集的名字，所以 Usage 那一行在独立 exe 里读作 `RePKG_Re [command] [options]`（RePKG_Re/Program.cs:11 把 `Main` 转发给库），而当同一个库被编进 WE Tool 时读作 `WE_Tool [command] [options]`，WE Tool 的程序集名就是 `WE_Tool`（父仓库里的 `WE Tool/WE Tool.csproj:292`）。解析不依赖这个名字；只有渲染出的帮助依赖。

根级开关来自 SDK，不来自本仓库：`-?, -h, --help` 和 `--version`。不带任何参数调用时以 1 退出（对构建出的 exe 的实测行为）。

## extract

`extract <input>` —— `<input>` 是 `Argument<string>`，描述写的是 “Path to a PKG/TEX file, or to a directory”（RePKG_Re.Cli/Cli/CliBuilder.cs:111）。20 个选项，声明在 RePKG_Re.Cli/Cli/CliBuilder.cs:114-165。`Type` 是那个构建辅助方法的泛型参数：值选项用 `Opt<T>`，开关用 `Option<bool>`（RePKG_Re.Cli/Cli/CliBuilder.cs:274-290）。

| 选项 | 短选项 | 类型 | 帮助中的默认值 | 占位符 |
| --- | --- | --- | --- | --- |
| `--output` | `-o` | `Opt<string>` | `./output` | `<DIR>` |
| `--ignoreexts` | `-i` | `Opt<string>` | 无 | `<EXTS>` |
| `--onlyexts` | `-e` | `Opt<string>` | 无 | `<EXTS>` |
| `--output-ignoreexts` | `-I` | `Opt<string>` | 无 | `<EXTS>` |
| `--output-onlyexts` | `-E` | `Opt<string>` | 无 | `<EXTS>` |
| `--tex` | `-t` | `bool` | `false` | — |
| `--singledir` | `-s` | `bool` | `false` | — |
| `--recursive` | `-r` | `bool` | `false` | — |
| `--copyproject` | `-c` | `bool` | `false` | — |
| `--usename` | `-n` | `bool` | `false` | — |
| `--no-tex-convert` | — | `bool` | `false` | — |
| `--only-tex-images` | `-p` | `bool` | `false` | — |
| `--filter-effect-images` | — | `Opt<double>` | `0` | `<PERCENT>` |
| `--onlypaths` | — | `Opt<string>` | 无 | `<PREFIXES>` |
| `--ignorepaths` | — | `Opt<string>` | 无 | `<PREFIXES>` |
| `--paths-depth` | — | `Opt<int>` | `0` | `<N>` |
| `--overwrite` | — | `bool` | `false` | — |
| `--lazy` | — | `bool` | `false` | — |
| `--max-entry-size` | — | `Opt<long>` | `0` | `<KB>` |
| `--min-entry-size` | — | `Opt<long>` | `0` | `<KB>` |

只有 `--output` 在帮助里显示 `[default: ./output]`，因为只有声明了 `DefaultValueFactory` 时帮助才打印默认值（RePKG_Re.Cli/Cli/CliBuilder.cs:115-116）。这个值随后又被写第二遍，作为处理方法的 `?? "./output"` 回落（RePKG_Re.Cli/Cli/CliBuilder.cs:172）；文件级注释写明这两处必须一起改（RePKG_Re.Cli/Cli/CliBuilder.cs:12-14）。其余选项都没有声明默认值，落到该类型的零值或 `null`。开关不接参数，也不打印占位符（RePKG_Re.Cli/Cli/CliBuilder.cs:272-273）。

扩展名过滤与目录前缀过滤（`--ignoreexts`、`--onlyexts`、`--output-ignoreexts`、`--output-onlyexts`、`--onlypaths`、`--ignorepaths`）是在一个字符串值里用逗号分隔，不是可重复的选项；`--excludepaths` 和 `--projectinfo` 也是同一套做法（RePKG_Re.Cli/Command/Pack.cs:55, RePKG_Re.Cli/Command/Info.cs:39）。解析器一个都不替它们拆分 —— 每个消费者自己按 `,` 拆。

## info

`info <input>`（RePKG_Re.Cli/Cli/CliBuilder.cs:203）。选项在 RePKG_Re.Cli/Cli/CliBuilder.cs:206-216。

| 选项 | 短选项 | 类型 | 帮助中的默认值 | 占位符 |
| --- | --- | --- | --- | --- |
| `--sort` | `-s` | `bool` | `false` | — |
| `--sortby` | `-b` | `Opt<string>` | `name` | `<KEY>` |
| `--tex` | `-t` | `bool` | `false` | — |
| `--projectinfo` | `-p` | `Opt<string>` | 无 | `<KEYS>` |
| `--printentries` | `-e` | `bool` | `false` | — |
| `--title-filter` | — | `Opt<string>` | 无 | `<TEXT>` |

`--sortby` 是另一处声明了两遍的默认值：`DefaultValueFactory = _ => "name"`（RePKG_Re.Cli/Cli/CliBuilder.cs:209-210），加上处理方法的 `?? "name"`（RePKG_Re.Cli/Cli/CliBuilder.cs:230）。无法识别的值不会被拒绝；帮助文字说它们回落到 `name`（RePKG_Re.Cli/Cli/CliBuilder.cs:207-208）。

## batch

`batch` 不接位置参数。两个选项（RePKG_Re.Cli/Cli/CliBuilder.cs:245-256）。

| 选项 | 短选项 | 类型 | 默认值 | 占位符 |
| --- | --- | --- | --- | --- |
| `--manifest` | `-m` | `Option<string>`, `Required = true` | — | `<FILE>` |
| `--threads` | `-t` | `Opt<int>` | `0` | `<N>` |

`--manifest` 是整棵命令树里唯一必填的选项；帮助把它渲染成 `-m, --manifest <FILE> (REQUIRED)`。它的描述指向 “README, section batch”（RePKG_Re.Cli/Cli/CliBuilder.cs:247）；清单结构实际在 README 的 `#### Manifest schema` 这一节下面，而权威的描述是[批处理协议](Batch-Protocol-zh)。

`--threads 0` 不是“每个核心一个线程”的意思。解析顺序是：命令行 `> 0` 就用命令行，否则 `manifest.threads` `> 0` 就用它，再否则用物理核心数（RePKG_Re.Cli/Command/Batch.cs:39-47）。帮助文字已经改成正是这个意思，而代码注释记下原来的写法（“0 = CPU core count”）与实现不符（RePKG_Re.Cli/Cli/CliBuilder.cs:252-255）。最终选中的来源会在那行 gate 里回显到 stderr 上（RePKG_Re.Cli/Command/Batch.cs:51-53）。

## pack

`pack <input>` —— “Wallpaper project directory (the one holding project.json), or a parent of several”（RePKG_Re.Cli/Cli/CliBuilder.cs:41-44）。选项在 RePKG_Re.Cli/Cli/CliBuilder.cs:47-62。

| 选项 | 短选项 | 类型 | 帮助中的默认值 | 占位符 |
| --- | --- | --- | --- | --- |
| `--output` | `-o` | `Opt<string>` | `./output` | `<DIR>` |
| `--name` | `-n` | `Opt<string>` | 工程目录名（仅文字说明） | `<NAME>` |
| `--magic` | — | `Opt<string>` | `PKGV0018`（仅文字说明） | `<MAGIC>` |
| `--overwrite` | — | `bool` | `false` | — |
| `--keep-source-images` | — | `bool` | `false` | — |
| `--no-tex-encode` | — | `bool` | `false` | — |
| `--dxt` | — | `Opt<string>` | `null`（直通） | `<FORMAT>` |
| `--no-loose-metadata` | — | `bool` | `false` | — |
| `--excludepaths` | — | `Opt<string>` | 无 | `<PREFIXES>` |

`--name` 和 `--magic` 只在帮助那句话里告知它们的默认值；没有声明 `DefaultValueFactory`，所以这些值在下游才被解析出来 —— `Magic` 为空时取 `PKGV0018`（RePKG_Re.Cli/Command/Pack.cs:52），`./output` 为空时从当前目录重建（RePKG_Re.Cli/Command/Pack.cs:99-101），而当输入解析出多个工程时 `-n` 被忽略，因为一个名字会把所有包挤到同一个文件里（RePKG_Re.Cli/Command/Pack.cs:107-108）。

## 值在哪里被规范化

取值规范化发生在解析之后、在消费者那里，不在选项模型里：

| 输入 | 变换 | 出处 |
| --- | --- | --- |
| `--ignoreexts` / `--onlyexts` / `--output-ignoreexts` / `--output-onlyexts` | 按 `,` 拆分，缺少 `.` 时补上 | RePKG_Re.Cli/Command/ExtractContext.cs:126-136（在 :68-82 处调用） |
| `--onlypaths` / `--ignorepaths` | 按 `,` 拆分、trim、`\` → `/`、去掉结尾的 `/`、丢弃空段 | RePKG_Re.Cli/Command/ExtractContext.cs:138-151（在 :84-90 处调用） |
| `--output` 为空 | 换成当前工作目录 | RePKG_Re.Cli/Command/ExtractContext.cs:63-66 |
| `--dxt` / `options.packDxt` | `dxt1\|1\|dxt3\|3\|dxt5\|5`，不区分大小写与空格；其它值抛异常 | RePKG_Re.Cli/Command/Pack.cs:61-72 |
| 清单的 `preset` | trim，`×` 也当 `x` 收，不区分大小写；只认 `1x`/`2x`/`4x` | RePKG_Re.Cli/Command/BatchManifest.cs:420-431 |
| 清单键名 | 按不区分大小写匹配（`onlyPaths` = `onlypaths`） | RePKG_Re.Core/Json/LegacyJson.cs:50-67 |

`--dxt` 和 `options.packDxt` 共用 `PackOptions.ParseDxt`，所以 CLI 与清单对同一批非法值给出同一条报错（RePKG_Re.Cli/Command/Pack.cs:60-72, RePKG_Re.Cli/Command/BatchManifest.cs:137）。

## 进程启动的副作用

`RepkgCli.Run` 在解析之前做三件事（RePKG_Re.Cli/RepkgCli.cs:18-35）：

1. `Console.OutputEncoding = Encoding.UTF8`（:22）。不这么做的话，被重定向的输出会按系统 ANSI 代码页写出（中文 Windows 上是 GBK），非 ASCII 的条目名传到父进程时就成乱码（恶魔 → 榄旂帇）。`Batch.Action` 在批处理路径上又设了一遍（:34-35）。
2. `CultureInfo.CurrentUICulture = CultureInfo.InvariantCulture`（:28）。原因记在 :23-27：System.CommandLine 自带 `zh-Hans` 附属资源，并按 UI 语言挑选它那些框架界面文字，而本仓库里每条命令和每个选项的描述都是手写的英文。放任不管会得到中英混排的画面、随机器显示语言变化的输出，以及中文一侧的标点毛病（`未提供必需的命令。.` 里句号重复，`未识别命令或参数"'x'".` 里引号不配对）。只动了 `CurrentUICulture`，所以数字格式化不受影响。
3. `Console.CancelKeyPress += Cancel`（:29）。处理器置起 `RepkgCli.Closing`，返回 `e.Cancel = true` —— 把默认的终止动作吞掉 —— 然后打印 `Terminating...`（RePKG_Re.Cli/RepkgCli.cs:37-42）。`Closing` 的作用见[批处理协议](Batch-Protocol-zh)。

注意这里的固定语言只作用于 SDK 自带的字符串。`ParseDxt` 自己的报错就是刻意写成中文的（RePKG_Re.Cli/Command/Pack.cs:70），所以调用方要匹配的是退出码，不是报错文本。

## 退出码

设计要点：条目级和壁纸级的失败都以事件上报，从不改动退出码。退出码只承载参数级的错误。对调用方造成的后果写在[批处理协议](Batch-Protocol-zh)里 —— 退出码 0 不是成功信号。

### extract

| 情形 | 退出码 | 出处 |
| --- | --- | --- |
| 处理方法返回，无论失败多少条目 | `0` | RePKG_Re.Cli/Cli/CliBuilder.cs:193 |
| `--filter-effect-images` 落在 0-100 之外 | `1` | RePKG_Re.Cli/Command/ExtractContext.cs:56-61 |
| 异常穿出 `Extract.Action`（包损坏） | `1` + stderr 上的裸堆栈 | 没有 try/catch 的调用处：RePKG_Re.Cli/Cli/CliBuilder.cs:169 |

处理方法体在 `Extract.Action` 之后就是一条直线的 `return 0`，所以条目全部失败的那次运行照样以 0 退出。最后那行用出厂 exe 在一个截断过的包上复现过：异常不会被转成事件，而退出码 1 来自 System.CommandLine 的默认异常处理，不是来自本仓库。相比之下，输入不存在时打印 `Input file not found`，仍然以 0 退出。

### info

唯一一个处理方法返回计算出的退出码的命令（RePKG_Re.Cli/Cli/CliBuilder.cs:225-235 → `Info.Action`）。

| 情形 | 退出码 | 出处 |
| --- | --- | --- |
| 输入为空 | `1` | RePKG_Re.Cli/Command/Info.cs:52 |
| 输入路径无法解析成路径 | `1` | RePKG_Re.Cli/Command/Info.cs:60 |
| 输入不存在 | `1` | RePKG_Re.Cli/Command/Info.cs:84 |
| 至少一个文件解析失败 | `1` | RePKG_Re.Cli/Command/Info.cs:67 and :78 |
| 全部解析成功 | `0` | RePKG_Re.Cli/Command/Info.cs:67 and :78 |

每有一个包、纹理解析失败，或扩展名无法识别，`_errorCount` 就加一（RePKG_Re.Cli/Command/Info.cs:123, :173, :231）。那三条消息走 stdout，不走 stderr（同一批行号）。

### batch

| 情形 | 退出码 | 出处 |
| --- | --- | --- |
| 批处理跑到结束 | `0` | RePKG_Re.Cli/Cli/CliBuilder.cs:265 |
| 清单文件缺失 | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:45 |
| 清单读不出来，或 `preset` / `packDxt` 非法 | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:59 |
| 无法识别的 `mode` | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:195 |
| `threads < 0` | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:201 |
| `wallpapers` 缺失或为空 | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:207 |
| 某个条目缺 `id`/`input`/`output` | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:219 |
| 条目级的 mpkg 选项非法 | `1` | RePKG_Re.Cli/Command/BatchManifest.cs:238 |
| 输出目录创建不出来（extract 模式） | `1` + 堆栈，没有 `wallpaper done` | RePKG_Re.Cli/Command/Batch.cs:235 |

这是加载器和校验器里的七处 `Environment.Exit(1)`，再加上最后那行：`EnqueueWallpaper` 在任何 try/catch 之外调用 `Directory.CreateDirectory(wallpaper.Output)`，所以输出目录非法或不可写会把整个进程打断。用出厂 exe 复现过。mpkg、pkg 和 pack 那三个 runner 确实会把同一处失败转成一条 `error` 事件（RePKG_Re.Cli/Command/MpkgRunner.cs:150-152, RePKG_Re.Cli/Command/Pack.cs:177-179）。

### pack

| 情形 | 退出码 | 出处 |
| --- | --- | --- |
| 处理方法返回 | `0` | RePKG_Re.Cli/Cli/CliBuilder.cs:101 |
| `--dxt` 非法 | `1` + stderr 上一行，一个包都不打 | RePKG_Re.Cli/Cli/CliBuilder.cs:79-86 |

:83 的注释写明了规则：`--dxt` 非法是参数错误，所以它绝不会进到执行器。输入为空或匹配不到工程是另一回事 —— `Input directory required` 和 `No wallpaper project found (...)` 打印到 stdout，命令仍以 0 退出（RePKG_Re.Cli/Command/Pack.cs:86-97）。

## `--version`

`<Version>0.5.4</Version>` 是本仓库里唯一的版本设置（RePKG_Re.Cli/RePKG_Re.Cli.csproj:7，RePKG_Re/RePKG_Re.csproj:8 里同样一份）。构建出的 exe 打印 `0.5.4+59ddef324250e12ee3289841b0f7c8ecc8bd1360`，那是 `AssemblyInformationalVersion`，`obj/` 里生成的那个属性也是同一个形状。仓库里没有任何地方设 `SourceRevisionId` 或 `IncludeSourceRevisionInInformationalVersion` —— 把所有 `.csproj` 和 `.props` 文件搜了一遍，没有命中 —— 所以 commit 后缀是 .NET SDK 自己的默认行为，只有当构建跑在一个 git 检出上时才会出现。README 说了会打印 commit（README.md:41），但没说它从哪来；不要把它的出现当成这个仓库作出的保证，也不要把它当成某个发布版的构建身份来解析，因为从源码 zip 构建只会得到一个光秃秃的 `0.5.4`。

## README 与代码不一致之处

- README.md:104 声称 “stdout carries nothing but those events”。这句话只对 gate 那一行成立。在 `mode: extract` 里，事件与 `* Extracting: <path>` 行交错出现（RePKG_Re.Cli/Command/ExtractContext.cs:572）；mpkg 还会往 stdout 上加 `* mpkg <src> → <target> …` 和逐文件的着色器改写行（RePKG_Re.Cli/Command/MpkgRunner.cs:378-386）；pkg 和 pack 同样会打摘要行（RePKG_Re.Cli/Command/PkgRunner.cs:115, :137-140）；inspect 在它的事件旁边打一份给人看的读数（RePKG_Re.Cli/Command/InspectRunner.cs:119-124）。调用方必须过滤，规则在[批处理协议](Batch-Protocol-zh)里。
- README.md:87 说 info 的失败文件是 “named on stderr / reported inline”。三处参数级错误确实走 stderr（RePKG_Re.Cli/Command/Info.cs:51, :59, :83）；真正抬高退出码的那些逐文件失败走 stdout（RePKG_Re.Cli/Command/Info.cs:122, :172, :230）。
- README.md:40 列的是 `extract --help`、`info --help`、`batch --help`；`pack --help` 是存在的，而且内容完整。
- `--dxt` 自己的帮助文字只列了 `dxt1, dxt3, dxt5`（RePKG_Re.Cli/Cli/CliBuilder.cs:56-59），而解析器也接受 `1`、`3`、`5`（RePKG_Re.Cli/Command/Pack.cs:66-68）。这一条 README 是对的（README.md:118）；不完整的是那条帮助字符串。
- `batch --manifest` 的帮助说 “schema: README, section batch”（RePKG_Re.Cli/Cli/CliBuilder.cs:247）；清单结构表在 `#### Manifest schema` 这一节下面。
- README 没有提 extract 在 `--filter-effect-images` 非法时的非零退出（RePKG_Re.Cli/Command/ExtractContext.cs:56-61），也没有提 batch 那条带堆栈的路径（RePKG_Re.Cli/Command/Batch.cs:235）。

## 相关页面

- [批处理协议](Batch-Protocol-zh)
- [批处理模式](Batch-Modes-zh)
- [Pack 模式](Pack-Mode-zh)
- [内存与线程](Memory-And-Threading-zh)
- [架构](Architecture-zh)
