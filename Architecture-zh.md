# 架构

[English](Architecture) | **简体中文**

四个工程如何拼在一起、哪一层被允许知道什么、进程边界在哪里 —— 在改动任何跨模块的东西之前，这三个
问题得先有答案。

工具做什么，README 是入口。这一页讲的是代码形状。

## 四个工程，一个依赖方向

```
RePKG_Re.Core      ← 完全没有任何依赖（连一条包引用都没有）
        ↑
RePKG_Re.Application   ← K4os.Compression.LZ4 1.3.8, SixLabors.ImageSharp 2.1.13
        ↑
RePKG_Re.Cli       ← System.CommandLine 2.0.10
        ↑
RePKG_Re           ← 那个控制台外壳，13 行
```

| 工程 | 职责 | 证据 |
| --- | --- | --- |
| `RePKG_Re.Core` | 数据模型、枚举、纯函数、接口。**其中没有任何一处 `BinaryReader`/`BinaryWriter` 字段代码。** | `RePKG_Re.Core/RePKG_Re.Core.csproj`（没有 `PackageReference`，也没有 `ProjectReference`） |
| `RePKG_Re.Application` | 每一个读取器与写出器、全部像素工作、图像/GIF 编码、包转换器 | `RePKG_Re.Application/RePKG_Re.Application.csproj:14,18-19` |
| `RePKG_Re.Cli` | 命令树、选项归一化、批处理运行器与五个模式执行器、OS/procfs 辅助 | `RePKG_Re.Cli/RePKG_Re.Cli.csproj:13-14,18` |
| `RePKG_Re` | 独立可执行程序：`Main(args) => RepkgCli.Run(args)` | `RePKG_Re/Program.cs:11`、`RePKG_Re/RePKG_Re.csproj:31` |

`RePKG_Re.Cli` 直接引用 `Application` **和** `Core`（`RePKG_Re.Cli.csproj:13-14`），所以依赖图
是一个菱形，不是一条链。

测试工程引用 `Application` 与 `Cli`，而不是那个可执行程序
（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:16-17`）—— 测试在同一个进程里调用 `ExtractContext` 与
`BatchManifest`，因此不需要只为测试留的接缝。

### 为什么 `Cli` 是一个独立的库

为的是宿主应用可以把整套 CLI 编进自己的可执行程序，而不是再发一份二进制。WE Tool 做的正是这件事
（见[两个宿主与一棵命令树](#两个宿主与一棵命令树)）。这次拆分只是内部结构：独立的 `RePKG_Re.exe`
行为跟拆分之前一样。

## 读取器是怎么搭起来的

接口住在 `Core`，实现在 `Application`，并且有两种装配风格并存：

- **TEX**：每个顶层读取器/写出器一个静态 `Default` 属性
  （`RePKG_Re.Application/Texture/TexReader.cs:24-36`,
  `RePKG_Re.Application/Texture/Writer/TexWriter.cs:24-35`）。注意它实际是什么：这个 getter 每被
  读一次，就 `new` 一整条链 —— 头部读取器 → mipmap 解压器 → 图像读取器 → 容器读取器 → 帧读取器 →
  组装出的 `TexReader`。它是一个长得像单例的工厂，而每个调用点各自留着自己要来的那个实例
  （`RePKG_Re.Cli/Command/ExtractContext.cs:92`）。
- **顶层以下的每个组件**：构造函数注入（`TexReader.cs:14-22`,
  `RePKG_Re.Application/Texture/TexImageReader.cs:14-17`,
  `TexImageContainerReader.cs:15-18`）。
- **PKG**：根本没有 `Default` —— 调用方自己 `new PackageReader()`
  （`RePKG_Re.Cli/Command/ExtractContext.cs:95`, `RePKG_Re.Cli/Command/Info.cs:27`）。

不经过这一套也照样能用到 `Core`：`Tex`、`TexHeader`、`PackageEntry`、那些枚举以及纯辅助方法
（`TexMipmapFormatGetter`、`MipmapFormatExtensions`、`EnumExtensions`）不引用 `Application` 就可用，
这正是格式规格能当作代码来读的原因。

## 两个宿主与一棵命令树

`RePKG_Re.Cli/RepkgCli.cs:14-35` 就是宿主需要的全部公开接口：

```csharp
public static class RepkgCli
{
    public static bool Closing;          // :16
    public static int Run(string[] args)； // :18
}
```

`Run` 设置 `Console.OutputEncoding = UTF8`（`:22`），把 `CurrentUICulture` 钉为固定区域性，好让帮助
文本无论机器的区域设置如何都总是英文（`:23-28`），订阅 `CancelKeyPress`（`:29`），然后构造命令树并
调用它（`:31-34`）。

| 宿主 | 如何进入 | 位置 |
| --- | --- | --- |
| `RePKG_Re.exe`（本仓库的发行版） | `Program.Main` → `RepkgCli.Run(args)` | `RePKG_Re/Program.cs:11` |
| `WE_Tool.exe`（UI 前端） | 第一个参数 `--repkg`，在 XAML 运行时启动**之前**分派，去掉这个开关，剩余部分交给同一个 `Run` | `WE Tool/Program.cs:20-21`、`WE Tool/Service/RepkgChild.cs:19,24-35` |

WE Tool 那边能碰到同一份代码，是因为它把 `RePKG_Re.Cli` 以 `ProjectReference` 引进了自己的
NativeAOT 构建。**一棵命令树、一套测试、两个可执行程序** —— 不存在第二份可能各自漂移的实现。

这条进程边界是有意为之，不是遗留。`WE Tool/Service/RepkgChild.cs:12-14` 的注释点出了需要独立进程
的三件事：崩溃重启循环（某张壁纸连续第二次崩溃就跳过它，三次之后放弃）、`Stop()` 里的 `Kill`，以及
壁纸与壁纸交界处的工作集裁剪 —— 把后端折进 UI 进程，前两件事就没了宿主，第三件事还会把界面自身的
内存一起交出去。

## 一次请求，从头到尾

**`extract <file.pkg>`** — `CliBuilder` 赋选项值（`RePKG_Re.Cli/Cli/CliBuilder.cs:109-193`），
`ExtractContext.Run` 按输入是文件还是目录分派（`RePKG_Re.Cli/Command/ExtractContext.cs:99-110`），
解析条目表（`PackageReader.ReadFrom`，`--lazy` 下是 `ExtractContext.ParsePkgEntriesTable`，
`:251-275`），每条条目过滤两次（解析前按扩展名/路径，转换后按输出扩展名），`.tex` 条目走
`TexReader.Default` → `TexToImageConverter`（[纹理解码](Texture-Decoding-zh)）。

**`batch --manifest m.json`** — `BatchManifest.Load` 解析并校验，`Batch.Action` 按 `mode` 选一个
执行器，并向 stderr 报一行启动读数（`RePKG_Re.Cli/Command/Batch.cs:37-53`），随后由对应模式的
runner 驱动这趟活（[批处理模式](Batch-Modes-zh)、[批处理协议](Batch-Protocol-zh)）。

**`mode: pack`** — 完全不读任何包：条目计划来自一次目录遍历
（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:180-215`），容器单遍写出、行之后再回填，
不变式是 `header + Σ length == file size`（[PKG 格式](PKG-Format-zh)、[Pack 模式](Pack-Mode-zh)）。

## 并发形状

两种不同的模型并存，差别由输出决定：

- **解包（`extract` 模式）** 把*条目*扇出到一个全局 FIFO `BlockingCollection`，每个工作线程跑一个，
  于是一个大包就能用满所有核心（`RePKG_Re.Cli/Command/Batch.cs:118-161`）。
- **打包（`mpkg`/`pkg`/`pack`）产出一个文件**，条目按表序写出，偏移事后回填。写这件事无法分摊，
  所以这些执行器并行的是*计算*，每个包由单条提交线程收口（原因写在
  `RePKG_Re.Cli/Command/Batch.cs:56-60`）。

内存闸只管 TEX 转换这部分工作，因为大额分配都在这里；纯字节拷贝只受工作线程数约束。细节、数字以及
背后的各平台采样：[内存与线程](Memory-And-Threading-zh)。

## 取消

`RepkgCli.Closing` 就是一个普通的 public static bool，由 Ctrl+C 处理器置位
（`RePKG_Re.Cli/RepkgCli.cs:16,39`，那里同时设 `e.Cancel = true`，好让 CLR 不自己去终止进程）。
它在五处被轮询，每一处随后都会调用 `Environment.Exit(0)`：

| 检查点 | 文件:行 |
| --- | --- |
| 写一条条目之前 | `RePKG_Re.Cli/Command/ExtractContext.cs:519` |
| 载入一个 TEX 之前 | `RePKG_Re.Cli/Command/ExtractContext.cs:672` |
| mpkg 路径，逐条目 | `RePKG_Re.Cli/Command/MpkgRunner.cs:303` |
| pack 路径，逐工程 | `RePKG_Re.Cli/Command/Pack.cs:242` |
| pkg 路径，逐条目 | `RePKG_Re.Cli/Command/PkgRunner.cs:131` |

选 `Environment.Exit(0)` 而不是逐层展开，有两个后果：退出码不反映取消（调用方无法凭退出码区分
"跑完了"与"被停掉了"），以及 `using`/`Dispose` 不会执行。第二件事在要紧的地方处理掉了 ——
`MpkgTempWorkspace` 还挂了 `AppDomain.CurrentDomain.ProcessExit`，恰恰是因为若不这样，每次被取消的
运行都会把相当于一整包的溢出像素留在 `%TEMP%` 里；而这个钩子对 `Environment.Exit` 确实会同步触发
（`RePKG_Re.Application/Package/MpkgTempWorkspace.cs:32-38`）。溢出目录按 PID 加 GUID 命名，所以两个
并发运行的 repkg 进程绝不会碰到彼此的（`:28-29`）；只有 `Kill` 会留下残余。

## 给后续改动者的备忘

- **版本号住在四个文件里。** `<Version>` 在每个 csproj 各自声明
  （`RePKG_Re/RePKG_Re.csproj:8`, `RePKG_Re.Cli/RePKG_Re.Cli.csproj:7`,
  `RePKG_Re.Application/RePKG_Re.Application.csproj:8`,
  `RePKG_Re.Core/RePKG_Re.Core.csproj:7`），四个现在都是 `0.5.4`。`PublishAot`、`SelfContained`
  与 RID **不在**任何 csproj 里 —— 它们来自 AOT 发布配置与 CI 任务
  （[构建、CI 与发布](Build-CI-And-Release-zh)）。
- **`Core` 不能用反射校验任何东西。** 枚举合法性是手写的 switch，并配一条注释写明原因：反射数据会
  在原生构建里被裁掉（`RePKG_Re.Core/Texture/Helpers/EnumExtensions.cs:5`）。
- **有些注释描述的是本仓库早已不再瞄准的框架。**
  `RePKG_Re.Cli/Command/Batch.cs:120-122` 那段 net472 线程池预热理由，与
  `RePKG_Re.Application/Package/MpkgTempWorkspace.cs:32` 里的 `Program.Closing` 这个名字，都早于
  迁到 net10.0 和把 `RepkgCli` 抽出来这两件事。所描述的行为仍然成立；被点名的那个宿主已经不是了。
- **新增 CLI 选项永远是追加。** 既有选项的语义就是与调用方之间的契约（`-i`/`-e` 在解析前过滤，
  `-I`/`-E` 在写出时过滤；小写与大写就是全部区别）。扩这一层接口意味着加一个新开关，绝不是把旧
  开关重新解释一遍。

## 相关页面

- [CLI 参考](CLI-Reference-zh) — 每个选项，以及每条命令返回什么
- [批处理协议](Batch-Protocol-zh) — 机器可读的契约
- [批处理模式](Batch-Modes-zh) — 分派表与各模式执行器
- [PKG 格式](PKG-Format-zh) / [TEX 格式](TEX-Format-zh) — 字节级的规格
- [测试与已知缺口](Testing-And-Known-Gaps-zh)
