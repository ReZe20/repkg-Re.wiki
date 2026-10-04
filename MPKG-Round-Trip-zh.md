# MPKG 往返

[English](MPKG-Round-Trip) | **简体中文**

这一页把 README 里 `mode: mpkg`（PC → 移动端）、`mode: pkg`（移动端 → PC）与 `mode: inspect` 的行为契约钉到实现上：哪个表达式是判据、每条上报字符串在哪里产出、哪些省略是刻意的。README 说的是契约；这一页说的是满足它的代码，以及两者对不上的地方（见[与 README 的分歧](#与-readme-的分歧)）。

这里引的实测数字出自 README 或源码注释，**本页未复测**。

## 容器写回

两个方向都把条目表从头重建。它们从不拷贝源表的字节，因为条目数与条目名都会变（音频被丢弃，散落的 `project.json` / `preview.gif` 被追加进来）。

| 事项 | 位置 |
| --- | --- |
| 移动端 magic 字面量 `PKGM0019` | `RePKG_Re.Application/Package/MobilePackageConverter.cs:14` |
| PC magic 字面量 `PKGV0018` | `RePKG_Re.Application/Package/PcPackageConverter.cs:21` |
| 同一批字面量在清单里的默认值 | `RePKG_Re.Cli/Command/BatchManifest.cs:325`、`:352`、`:367` |
| 写出的布局：`[int32 8][magic][int32 entry count]` 然后逐条目 `[int32 name length][UTF-8 name][int32 offset][int32 length]` | `RePKG_Re.Application/Package/MobilePackageConverter.cs:181-195` |

README 那句"单遍写出、偏移事后回填、绝不攒整包"在代码里成立。写出器先把整张表发出，偏移与长度放的是零占位，边走边记下每一行的字段位置（`RePKG_Re.Application/Package/MobilePackageConverter.cs:416-439`）。随后每条条目写在 `dataStart + runningOffset` 处，并且只回填那一行的偏移与长度（`:441-459`）。`Finish()` 把文件截到累积总额，并断言 `file size == table tail + Σ entry lengths`（`:461-484`）。串行路径用的是同一个写出器，所以表的布局恰好只有一份实现（`:249-263`）；`PcPackageConverter` 把它逐段内联复刻（`RePKG_Re.Application/Package/PcPackageConverter.cs:109-129`）。

偏移相对于**输出表的数据区起点**，而读取用的是**输入表的数据区起点**。这两个字节数并不相同，代码刻意把它们放在各自不同的字段里（`RePKG_Re.Application/Package/MobilePackageConverter.cs:350-354`）。

## 什么算直通 blob

前向只物化一种形态，而判据是对头部与容器头部做的一个四步有序判断 —— 回答它不需要读任何载荷字节（`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:313-320`）：

| 次序 | 判断 | 种类 |
| --- | --- | --- |
| 1 | `tex.IsVideoTexture` | `Video` —— 载荷是一段内嵌的 mp4 |
| 2 | 容器为 null 或 `Images.Count == 0` | `NoImages` |
| 3 | `container.ImageFormat != FIF_UNKNOWN` | `Passthrough` |
| 4 | 头部格式是 DXT5/DXT3/DXT1（`:408-409`） | `DxtBlock`，否则 `RawPixels` |

顺序是承重的：容器声明了一个已知图像格式时，读侧就不管头部格式说的是什么而走那条路，所以第 3 步必须压过第 4 步（`:309-312` 有记录）。因此"直通"的意思是*载荷是一个 PNG/JPEG blob*，也就是像素不是按像素存着的。物化把它解码，并写出 `TEXB0004` + `ImageContainerVersion = Version3` + `imageFormat = FIF_UNKNOWN` + 头部 `RGBA8888`（`:151-157`、`:275`）。

到底读不读像素是 `NeedsPixels` = `Passthrough || WantsDxReencode`（`:326-327`），而探针重放的那条缩小判据是 `WouldReduce` = `Reduction > 1 && NeedsPixels`（`:119`）。`Classify` 有三个调用点，没有另一份定义与它并存：物化器的提前退出（`:132`，经 `NeedsPixels`）、它的照搬原因文本（`:341`），以及探针（`RePKG_Re.Application/Package/MobilePackageProbe.cs:173`）。

手机为什么把直通 blob 渲染成乱码：移动端的读取器把 `format == RGBA8` 理解成"载荷就是 `width*height*4` 个原始字节"，于是编码过的字节被当作像素消耗掉。这是源码注释里的一句断言，支撑它的是与一份真实的 Wallpaper Engine 手机端导出做的 17/17 逐字节一致比对（`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:63-72`）；本页没有重跑那次比对。代码从不重新推导这条规则 —— 它只是依赖这条规则，并在自己接手一块解码后的缓冲时检查 `w*h*4` 这个关系，位置在 DXT 那条路（`:189`）和反向重新编码之前（`RePKG_Re.Application/Package/PcPackageConverter.cs:261-265`）。

## 逐条目的三分法

每条条目恰好得到一个结果 —— 物化、逐字节照搬，或着色器改写 —— 出自这次有序分派（`RePKG_Re.Application/Package/MobilePackageConverter.cs:356-398`）：

| 分支 | 条件 | 结果 |
| --- | --- | --- |
| 场景文件 | 条目的基本名是 `scene.json`，且只算第一次出现（`:312-317`） | `texturereduction` 键被写入，或原样留着 |
| 着色器 | 开了 `ShaderCompat` 且路径以 `.frag`/`.vert` 结尾（`:315`；`RePKG_Re.Application/Package/ShaderCompatPatcher.cs:78-83`） | 只插入的 `.0` 改写 |
| 非 `.tex` | 其余一切 | 逐字节照搬 |
| `.tex`，反物化关着 | `Dematerialize == false` | 逐字节照搬，单独计数 |
| `.tex`，开着 | 由物化器决定 | 物化，或照搬，或被拒之后照搬 |

所以"逐字节照搬"覆盖的是带完整 mip 链的 DXT1/3/5、R8/RG88 遮罩、视频纹理、模型、JSON —— 以及那些 TEX 头部根本解析不出来的纹理，它们被照搬，同时记下一条原因（`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:135-138`、`:339-348`）。超出 mipmap 字节上限的一次拒绝，写出的是原始字节，外加一条 error 级别的上报（`RePKG_Re.Application/Package/MobilePackageConverter.cs:390-393`）。

注意一处不对称：附在*照搬*上的那条原因字符串从不外发。`MaterializeResult.Reason` 只在 `Refused` 分支里被读（`RePKG_Re.Application/Package/MobilePackageConverter.cs:391`）；`default:` 分支把照搬计数加一，然后把它丢掉（`:395-397`）。这就是 `mode: inspect` 为之要打破的那份沉默的机械形态。

## 档位开关

| 开关 | 作用 | 判据 |
| --- | --- | --- |
| `mpkgReduction` | 缩小倍数；只有被物化的条目会被缩放 | `RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:208-209`；尺寸公式 `:396-401`（整数除法，然后向上补到 4 的倍数） |
| `mpkgEtc2` | 把缩放后的像素发成 ETC2 RGBA8（`format=5`） | `:228-233`；要求 `Reduction > 1` —— 在清单层强制（`RePKG_Re.Cli/Command/BatchManifest.cs:331-335`），并在共享的配置步骤里再强制一次（`RePKG_Re.Application/Package/MobilePackageConverter.cs:501`） |
| `mpkgShrinkDx` | 解码并重缩 DXT 载荷 | `RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:336-337` —— `Reduction > 1 && DXT && (EncodeEtc2 || ShrinkDx)` |
| `mpkgNoDematerialize` | 照搬每一条 `.tex` | `RePKG_Re.Application/Package/MobilePackageConverter.cs:371-376` |

`mpkgReduction < 1` 是清单错误，从来不是静默归一（`RePKG_Re.Cli/Command/BatchManifest.cs:305-307`）。`mpkgShrinkDx` 刻意不跟 `mpkgReduction` 做交叉校验，因为它在 1 以下本来就不动手（`:337-342`）；而 `preset` 名只补你没有写的那些键，优先级是 显式 > 条目级预设 > 全局（`:289-301`、`:417-431`）。

`mpkgNoDematerialize` 是另外三个的**父开关**，不是并列的第四个：清单解析期间，那三个都被归一为 `1` / `false` / `false`，于是一份清单再也表达不出"4x + fmt5 + 照搬"（`RePKG_Re.Cli/Command/BatchManifest.cs:316-321`）。同一个块里 `noLz4` 原样不动，因为它不改任何输出字节，也不出现在任何读数里（`:313-315`）。直接构造 `MobilePackageOptions` 的调用方绕开了那次派生，所以转换器留了两道兜底：反物化关着却又要求缩小时报一条 error 级警告（`RePKG_Re.Application/Package/MobilePackageConverter.cs:478-481`），以及省略 `texturereduction` 键（`:356-359`）。

关于 DXT 的那个反直觉结果是真的，而且是 `:336-337` 的结果，不是 bug：DXT 每像素花的字节比 RGBA8 少，所以*不配* ETC2 去缩小一张 DXT 纹理，是拿一份更大的原始载荷换掉压缩过的载荷。因此一张 DXT1 的壁纸开着 `mpkgShrinkDx`、`mpkgReduction: 2`，包有可能变大。代码把这条路单独计为每包的 `DXT重缩 N`（`RePKG_Re.Cli/Command/MpkgRunner.cs:365`），并且只要那颗开关是开着的就报它，计数为 0 也报（`:363-365`）。

## 输出命名与散文件

`mode: mpkg` 写 `<output>/<stem>.mpkg`，`mode: pkg` 用同一个词干写 `.pkg`（`RePKG_Re.Cli/Command/MpkgRunner.cs:164-165`；`RePKG_Re.Cli/Command/PkgRunner.cs:107`）。任务带着 `outputName` 时，词干就是它，并按一份固定的跨平台非法字符集清洗，而不是按随平台而变的那一份，所以同一个标题在任何宿主机上都得到同一个文件名；清洗后为空则回落到源文件的词干（`RePKG_Re.Cli/Command/MpkgRunner.cs:418-440`）。一张壁纸后面跟着多个包时，逐包用各自的源词干，因为共享一个 `outputName` 会把它们全塌成一个文件。

已存在的目标会被跳过，而不是覆盖，除非设了 `overwrite`（`RePKG_Re.Cli/Command/MpkgRunner.cs:169-176`、`RePKG_Re.Cli/Command/PkgRunner.cs:109-117`）。跳过时仍然发出这条壁纸的条目事件，好让前端的进度分母保持诚实。

散落的 `project.json` 与预览图只在输入包自己没带同名条目时才加入产物 —— 计划里存着一份名字集合，撞名时那次添加就是空转（`RePKG_Re.Application/Package/MobilePackageConverter.cs:505-516`，`RePKG_Re.Application/Package/PcPackageConverter.cs:166-177` 里有它的镜像）。

## 读数

两个方向都每个包在 stdout 上打一行给人看的文本，前缀是 `* `，前端刻意不把它当事件解析（`RePKG_Re.Cli/Command/MpkgRunner.cs:378-381`、`RePKG_Re.Cli/Command/PkgRunner.cs:137-140`）。mpkg 那一行带 `物化 N 搬运 N 丢弃 N`，缩小开着时再加 `缩小 N(÷N) 场景键 已写|未写`、`fmt5 N`、`DXT重缩 N`、`帧表 N`，最后是永远在场的 `着色器改写 N条/M处`。有两处读数存在的唯一目的就是让"0"不含糊：`物化关 N条照搬` 区分"这里没有任何东西能被物化"与"是你把开关关了的"（`RePKG_Re.Cli/Command/MpkgRunner.cs:369-370`），而着色器计数即使为 0 也照打。

逐条目的明细行（哪些着色器被改写过、哪一次物化被拒了）按条目序号排，不按完成先后排，因为在并行之下"谁先完谁先说"会让每次运行的明细顺序都不一样，而那些行正是某条条目有没有被动过的唯一证据（`RePKG_Re.Application/Package/MobilePackageConverter.cs:148-178`）。

## 逐字节一致在哪里到此为止

生产代码树里的重采样调用点恰好只有一个：`KnownResamplers.Lanczos3`，位于 `RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:447`，只在目标尺寸与源尺寸不同时才走到（`:218-223`）。默认值 `mpkgReduction = 1` 一张都不缩放，所以一次默认运行完全没有暴露面。

ImageSharp 为每种 CPU 特性集合各带一份实现，于是抽头权重是按不同顺序做的浮点累加，少数像素分量落到舍入平局的另一侧。README 里那些实测数字 —— 126 个条目里有 5 个有差异，每个不同的字节恰好都差 ±1，容器与条目表不受影响 —— 出自那次测量，不是出自本页。三种构建形态（JIT 原样、NativeAOT、带 `DOTNET_EnableHWIntrinsic=0` 的 JIT）互不相同，也没有哪个是基准。

**可操作的结论：** 只在同一种构建形态内部逐字节比较产物。跨形态、跨机器，比的是条目表、尺寸和格式，绝不比哈希。跨形态的哈希不一致不是缺陷，也不得被当作缺陷来分诊。这次重采样调用不问格式（`:438-453`），所以暴露面不限于 DXT 素材，也不牵连解码器。

## 着色器兼容改写

移动端 GLSL 没有隐式 int→float，所以未修补的着色器编译失败，其材质回退到底图 —— 屏幕上就是一个白矩形。

实现是在一次按行重做之上跑的词法分析器，分两趟。第一趟逐行扫声明与定义，建出一张已声明类型与函数签名的符号表（`RePKG_Re.Application/Package/ShaderCompatPatcher.cs:110-138`）。第二趟按 `'\n'` 切分源码，逐行改写，再把换行补回去（`:85-107`）。一个数只有当它是一段裸的十进制整数串、前面不是单词字符或 `.`、后面不是单词字符、而且本身还不是浮点数时才会被碰（`:162-198`）；改写就是那一次单独的追加 `sb.Append(code, i, j - i).Append(".0")`（`:202`）。

"只插入"是被强制的，不只是意图：调用方重算 UTF-8 字节，除非 `patched.Length - original.Length == 2 × literals`，否则整条条目都被拒（`RePKG_Re.Application/Package/MobilePackageConverter.cs:536-543`）。刻意不碰的上下文有：数组下标、构造函数与类型转换的实参、`for (int…` 初始化式、int 类型的声明与赋值、JSON 的 `"key":` 值、以 `#` 开头的行，以及 `//` 注释行尾（`RePKG_Re.Application/Package/ShaderCompatPatcher.cs:212-225`、`:146-156`）。一行没被改动时，返回的是原来的那个行对象、原封不动（`:209`），正是这一点保住了 `\r`。

给人看的每包字符串 `着色器改写 N条/M处` 出自 CLI，不是出自转换器：`RePKG_Re.Cli/Command/MpkgRunner.cs:374-376`；开关关着时是 `着色器改写 关`。它无条件打印，计数为 0 也打，因为"改写 0 处"本身就是一条读数（`:372-373`）。逐条目的明细行 `{name} {lines} 行/{literals} 处` 出自 `RePKG_Re.Application/Package/MobilePackageConverter.cs:546`。

反向**不**撤销这一步。前向改写只会插入 `.0`，而一份 PC GLSL 源码本来就可能合法地含有同样的 `1.0` 字面量，于是一个被追加的 `.0` 与原生的那种无法区分 —— 没有信息可供恢复，把它剥掉反而有破坏本来就一直合法的代码的风险。PC 驱动接受 `1.0`。这是一个决定，不是一个缺口。

## scene.json、音频与临时工作区

`texturereduction` 由一个手写的方括号扫描器写进顶层的 `general` 块，绝不靠重新序列化整份文档：`RePKG_Re.Application/Package/SceneJsonPatcher.cs:7-16` 说明了原因（走一趟 `System.Text.Json` 会改写浮点字面量、丢掉 `\r\n` 与制表符缩进，还可能重排键序）。插入是一次拼接，按字母序就位，并复用邻居的缩进与换行（`:49-63`）。移除是它的精确反向，并且当这个键是该块唯一的成员时拒绝动手（`:101-126`）。前向路径从 `RePKG_Re.Application/Package/MobilePackageConverter.cs:554-575` 调它；反向从 `RePKG_Re.Application/Package/PcPackageConverter.cs:208-221`，由 `keepReductionKey` → `ClearTextureReduction` 控制（`RePKG_Re.Cli/Command/BatchManifest.cs:354`）。

音频：`DropAudio` 默认为 true，在规划期丢弃任何以 `.mp3` 结尾的条目（`RePKG_Re.Application/Package/MobilePackageConverter.cs:17`、`:299-304`）；`keepAudio` 把它反过来（`RePKG_Re.Cli/Command/BatchManifest.cs:326`）。反向没有音频键，也找不回那些从来没被写出的字节。

`MpkgTempWorkspace` 只为并行路径而存在。它是一个 `%TEMP%\repkg-spill-<pid>-<guid>` 目录（`RePKG_Re.Application/Package/MpkgTempWorkspace.cs:25-36`）；大于 `SpillThresholdBytes`（1 MiB，`RePKG_Re.Application/Package/MobilePackageConverter.cs:202`）的条目被写到那里，再由提交线程按 1 MiB 的块重新流出去（`:124-146`），于是常驻量由工作线程数封顶，而不是由包大小封顶。串行路径把 `int.MaxValue` 当阈值传进去，什么都不溢出（`:259`）。回收有三条路，三条都少不了：提交时逐条目删除（`MpkgTempWorkspace.cs:148-165`）、失败或中止时清扫整份任务（`RePKG_Re.Application/Package/MobilePackagePipeline.cs:292-305`），以及 `ProcessExit` 时删除目录 —— 罩得住那次经 `Environment.Exit` 的取消的正是它，因为那种取消跳过了 `using` 释放（`MpkgTempWorkspace.cs:32-38`）。只有 `Kill` 会留下残余目录，而它留在 `%TEMP%` 里。

## 并发形状

`mode: mpkg` 把并行放在条目上，不是放在壁纸上：一条全局条目队列、最多 16 条生产工作线程（`RePKG_Re.Cli/Command/MpkgRunner.cs:33`、`:52`），外加每个包一条提交线程（`RePKG_Re.Application/Package/MobilePackagePipeline.cs:243-250`）。壁纸那一圈是串行的，只读表和建计划（`RePKG_Re.Cli/Command/MpkgRunner.cs:61-64`、`:14-16`）。`mode: pkg` 是相反的形状 —— 壁纸级的 `Parallel.ForEach`，上限 2（`RePKG_Re.Cli/Command/PkgRunner.cs:21`、`:32`、`:38-39`），每张壁纸一次转一个包。

在 mpkg 流水线内部，三道闸约束着工作量：每包的在途窗口（默认 = 工作线程数）、活跃包数（默认 = max(2, workers/2)），以及工作线程数（`RePKG_Re.Application/Package/MobilePackagePipeline.cs:108-117`）。喂料时在活跃包之间轮转，恰恰是为了让同一时刻打开的输出文件多于一个（`:172-209`）。

## 反向

反向判据刻意比前向那条窄，只匹配前向路径确定能产出的那些形态：不是视频纹理、容器 magic `TEXB0004`、`imageFormat == FIF_UNKNOWN`、头部 `RGBA8888`、恰好一张图像、恰好一级 mip（`RePKG_Re.Application/Package/PcPackageConverter.cs:339-349`）。PC 的原始像素住在 `TEXB0001/2/3` 里，因此两者撞不上（`:50-58`）。命中者被无损重新编码成 PNG，并重写成 `TEXB0004` + `imageFormat = FIF_PNG`（`:278-302`）。ETC2、DXT、R8/RG88 以及多帧的物化产物都不满足它，于是被照搬 —— 本工具没有 ETC2 解码器，也不去猜。每一次解析或编码失败都返回"别动它"外加一条警告（`:227-276`），而警告以 `error` 事件的形式浮出（`RePKG_Re.Cli/Command/PkgRunner.cs:142-143`）。像素字节完完整整地存活下来；PNG 容器的字节没有，因为原件在前向就已经被丢掉了。

Wallpaper Engine 的手机端导出（区别于本工具产出的包）通常存的是 DXT 或已经是编码格式的纹理；对那一些，反向就只是换一个容器。

## 只读探针

`mode: mpkg` 不会说明一条 `.tex` 为什么被照搬。纹理全是 DXT5 的一张壁纸，选 `1x` 和选 `4x` 出来一样大，而唯一的读数是 `缩小 0` —— 它分不清"这里没有能缩的东西"与"能缩它的那颗开关是关着的"。探针存在的理由就是在批跑起来之前回答这个问题。

它重放的是转换器自己那份档位派生与判据，而不是它的第二份拷贝：新建一个物化器，经 `MobilePackageConverter.Configure` 来配置 —— 那正是转换器用的同一个方法（`RePKG_Re.Application/Package/MobilePackageProbe.cs:120-121`、`RePKG_Re.Application/Package/MobilePackageConverter.cs:497-503`），然后每条 `.tex` 被分类并用 `WouldReduce` 检验（`RePKG_Re.Application/Package/MobilePackageProbe.cs:173-189`）。一个跟转换器对档位的理解不一致的探针，比没有探针更糟。

它的只读是一种强意义的只读：条目表用 `ReadEntryBytes = false` 读（`:106-112`），TEX 结构用 `readPixels: false` 读（`:163`），而且从不打开任何输出流。因此 `wallpapers[].output` 不是必需的（`RePKG_Re.Cli/Command/BatchManifest.cs:212-215`），而档位键走的是与 `mode: mpkg` 同一套校验（`:225-227`）。每个包一条事件，发出位置在 `RePKG_Re.Cli/Command/InspectRunner.cs:89-115`：`id`、`type`、`file`、`entries`、`bytes`、`tex`、`texBytes`、`passthrough`、`dxt`、`dxtBytes`、`raw`、`mask`、`video`、`noimages`、`unreadable`、`audio`、`audioBytes`、`scene`、`reduction`、`etc2`、`shrinkDx`、`dematerialize`、`wouldReduce`、`largestTex`、`failed` —— 25 个字段。

分类恒等式是 `passthrough + dxt + raw + mask + video + noimages + unreadable == tex`。它成立是因为每条 `.tex` 都先把 `tex` 加一（`RePKG_Re.Application/Package/MobilePackageProbe.cs:151-156`），然后落进恰好一个桶，解析不了的那些也算在内，而它们在 switch 之前就返回了（`:165-171`）。`mask` 与 `raw` 的划分看的是 `R8`/`RG88`（`:182-186`）。只要反物化是关着的，`wouldReduce` 就被压成 0，因为那才是产物真正会显示的样子（`:145-146`）。

## 与 README 的分歧

| # | README 说的 | 代码做的 | 位置 |
| --- | --- | --- | --- |
| 1 | `mode: mpkg`"一次只写一个包，壁纸并发上限为 2" | mpkg 根本没有壁纸并发上限：壁纸那一圈是串行登记，生产者作用在条目级（最多 16），而且按设计同时就有多个包开着在写 | `RePKG_Re.Cli/Command/MpkgRunner.cs:61-64`；`RePKG_Re.Application/Package/MobilePackagePipeline.cs:115-116`、`:177-181`。`MaxWallpaperConcurrency = 2` 这个常量属于 `PkgRunner.cs:21` |
| 2 | 着色器改写刻意不碰注释（源码注释的说法；README 只主张只插入） | 只跳过 `//` 行尾与以 `#` 开头的行。整个修补器里既没有 `/* */` 块注释处理，也没有字符串字面量处理 | `RePKG_Re.Application/Package/ShaderCompatPatcher.cs:152`、`:154-156`；对照 `:10-14` |
| 3 | 反向把 `project.json` / 预览图按"包内已有的"保留；前向那段说预览图是从输入旁边嵌入的 | 前向先经 `project.json` 的 `preview` 字段解析预览图，落不到才回 `preview.gif`；反向只找 `preview.gif`，所以 `.mpkg` 旁边一个散落的 `preview.jpg` 不会被嵌入 | `RePKG_Re.Cli/Command/MpkgRunner.cs:487-513` 对照 `RePKG_Re.Cli/Command/PkgRunner.cs:125`、`:174-181` |

已核对且一致、未发现分歧的：物化判据及其排序；三分法与那份照搬清单（含解析不了的纹理）；`mpkgEtc2` 要求 `mpkgReduction > 1`；`mpkgShrinkDx` 在 1 时不动手、也不做交叉校验；`mpkgNoDematerialize` 作为父开关、`noLz4` 原样不动；两道面向直接调用方的兜底；唯一的 `Lanczos3` 调用点与逐字节的边界；只插入的 `.0` 连同那条长度断言；反向的 `TEXB0004`/`FIF_UNKNOWN`/`RGBA8888`/单帧判据；着色器改写不被撤销；丢掉的音频不会回来；`texturereduction` 前向写入、反向删除；`mode: inspect` 由 `缩小 0` 起的动机及其字段集合；`mode: mpkg` 那句"单遍写出、偏移回填、绝不攒整包"的写回主张。

## 相关页面

- [架构](Architecture-zh)
- [批处理模式](Batch-Modes-zh)
- [TEX 格式](TEX-Format-zh)
- [纹理编码](Texture-Encoding-zh)
- [打包模式](Pack-Mode-zh)
