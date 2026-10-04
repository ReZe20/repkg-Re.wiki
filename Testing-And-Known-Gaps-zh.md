# 测试与已知缺口

[English](Testing-And-Known-Gaps) | **简体中文**

这一页是 `RePKG_Re.Tests/` 的一份清点：每个文件守住什么，测试语料不在仓库里时怎么读
通过/跳过的基线，没有任何样本文件时怎么造出一个合法夹具，以及怎么手工核对一次 `batch` 运行。
后半部分是这一代码库尚未理解的字段与规则的登记表 ——
相信一个往返结果之前要读的就是这一部分。

## 测试工程

目标框架只有 `net10.0`，`IsPackable=false`、`AllowUnsafeBlocks`
（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:3-6`）；依赖是 `Microsoft.NET.Test.Sdk` 17.12.0、`NUnit` 3.14.0
与 `NUnit3TestAdapter` 4.6.0（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:10-12`）；它引用
`RePKG_Re.Application` 和 `RePKG_Re.Cli`，从不直接引用 `RePKG_Re.Core`
（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:16-17`）。它是唯一没有 `<Version>` 元素的工程。

这里有 19 个 `.cs` 文件和 209 个 `[Test]` 特性；`[TestCase]` 行会把每个方法展开成更多用例，
所以实际执行的数目比 209 大。"21 个文件"这个数字在针对本仓库写的笔记里流传，而
`RePKG_Re.Tests/BatchTests.cs:216` —— "顶层键加上 21 个 `options` 键" —— 就是它最可能的来源：
那是一处守卫测试里的键计数，不是文件计数。

| 文件 | 性质 | 钉住了什么 |
| --- | --- | --- |
| `RePKG_Re.Tests/BatchTests.cs` | 混合 | 清单解析，以及每一个有记录的 `options` 键都按 README 那张表所说的那样映射（`RePKG_Re.Tests/BatchTests.cs:215-219`）、逐壁纸的选项与预设优先级（`:349-352`、`:448`、`:494`）、未知的预设名被拒绝而不是被读成未填（`:464-468`）、键名不区分大小写（`:600`）、旧键名 `keepSubfolderStructure` 的别名（`:622-624`）、多张壁纸的端到端解包、单文件输入、文件加目录的混合输入、`--threads 1` 等于 `--threads 8`、损坏包之后继续跑、路径里的空格、连续的 `pos` 编号（`:891-909`）、pack 事件流（`:911-969`），以及内存闸的 acquire/release/bypass 行为（`:980-999`） |
| `RePKG_Re.Tests/CgroupLimitTests.cs` | 单元 | 从临时目录搭出来的 cgroup 判定表：v2 硬限额、v1 哨兵值与 `-1`、`max`、垃圾内容、文件缺失、`memory.high` 更紧时胜出、超限容器仍报出正的余量、配额向上取整到至少一个工作线程，以及自有 scope 先于 root 的层级顺序（`RePKG_Re.Tests/CgroupLimitTests.cs:7-12`，方法在 `:43-287`） |
| `RePKG_Re.Tests/DxtEncoderRoundtripTests.cs` | 单元 | 块级的 DXT1/3/5 位布局：纯色精确往返、渐变上按格式各自的 PSNR、BC3 的 alpha 在半步以内、DXT1 的半透明像素被钉在索引 3、非 4 倍数尺寸下的块数；它声明的是自洽加官方语义，不是与第三方编码器的码流相等（`RePKG_Re.Tests/DxtEncoderRoundtripTests.cs:9-18`） |
| `RePKG_Re.Tests/DxtTexBuilderTests.cs` | 单元 + 集成 | `pack --dxt` 的三层：产出的 `.tex` 经 `TexReader.Default` 读回并带完整 mip 链、mip0 对源图的 PSNR、平坦内容上 LZ4 确实合算、奇数尺寸时链终止于 4×4、那一组拒绝（缺参数、小于 4×4、GIF/视频标志、读不出的字节）、`ParseDxt` 的接受/拒绝，以及默认仍是直通（`RePKG_Re.Tests/DxtTexBuilderTests.cs:17-26`） |
| `RePKG_Re.Tests/EffectImageDetectorTests.cs` | 单元 + 集成 | 阈值 40 与 85 上的透明/黑占比判定，带 alpha 的黑被算作透明而不是黑，一张噪声图提前退出而不把占比带偏，然后是 `Extract.Action` 在过滤器关闭、85 与 75 三种设置下的输出集合（`RePKG_Re.Tests/EffectImageDetectorTests.cs:17-20`、`:42-131`、`:263-311`） |
| `RePKG_Re.Tests/Etc2EncoderTests.cs` | 单元 | ETC2 RGBA8 块对着一个只认所发出子集的本地解码器，加上那个独立性锚点：黄金字节逐字取自一份 WE 手机导出，像素则来自一个外部参考解码器（`RePKG_Re.Tests/Etc2EncoderTests.cs:7-15`）、当前的误差上限在 `:121-138`、字节数即每像素 1 字节，以及拒绝未对齐的尺寸 |
| `RePKG_Re.Tests/GifExtensionTests.cs` | 单元 + 集成 | 动画纹理报的是 `ImageGIF` 而不是先前弄错的 `.png`（`RePKG_Re.Tests/GifExtensionTests.cs:15-19`），一段带 `TexFlags.IsGif` 的两帧 4×4 RGBA8888 动画（`:63-90`）产出的 `.gif` 内容确实是一个 GIF，而输出层过滤器把 `.gif` 当作它自己的一个扩展名（`:251-265`） |
| `RePKG_Re.Tests/GifWriterTests.cs` | 单元 | `GifWriter` 写出的两帧带着正确的内容与延迟完成往返，且在同一份 4×4 源上，输出与 ImageSharp 的 GIF 编码逐像素相符（`RePKG_Re.Tests/GifWriterTests.cs:18-66`、`:68-96`） |
| `RePKG_Re.Tests/LoosePackageTests.cs` | 集成 | 工程目录 → `.pkg`：哪些条目属于一个真实的 WE 包（判据来自对本地 279 个包的普查）、`project.json`/预览图作为散落的同级文件、已有 `.tex` 优先于重新编码它的源图、经 `PackageReader` 读回的容器字节形态 —— 正斜杠、无重名、累计偏移与文件大小不变式（`:119-127`）、确定的条目顺序、magic 覆盖、非 ASCII 名字（`RePKG_Re.Tests/LoosePackageTests.cs:17-23`） |
| `RePKG_Re.Tests/MpkgConverterTests.cs` | 集成 | 不借助设备的 `pkg` → `mpkg` 端到端：容器回写、音频处理、内嵌的散落清单、物化出的直接色彩 RGBA8、`TEXB0004` 写出器把环闭上（`RePKG_Re.Tests/MpkgConverterTests.cs:15-19`）、缩小除数在各尺寸上都与 WE 的公式相符（`:299`）、DXT 的照搬与重编码抉择、探针与转换器在究竟哪些真的被缩小了这件事上一致（`:698`），以及并行输出与串行逐字节相同（`:975`） |
| `RePKG_Re.Tests/OutputFilterTests.cs` | 集成 | `--output-ignoreexts` / `--output-onlyexts` 作用在本会被写出的文件上，在转换之后，而 `-i`/`-e` 保持它们解析前的含义；惰性与非惰性一致，且惰性模式对产生不出被保留文件的条目会跳过读字节（`RePKG_Re.Tests/OutputFilterTests.cs:15-19`、`:114-147`） |
| `RePKG_Re.Tests/PathFilterTests.cs` | 集成 | `--onlypaths` / `--ignorepaths` 的前缀语义（含子文件夹）、`materials/masks` 与 `materials/masks_extra` 的分界、反斜杠归一化、尾部分隔符，以及 0/1/2 下的 `--paths-depth`（`RePKG_Re.Tests/PathFilterTests.cs:15-18`、`:151-411`） |
| `RePKG_Re.Tests/PkgConverterTests.cs` | 集成 | `mpkg` → PC `.pkg`：条目按序保留的 magic 替换、自定义 magic、先物化再反物化之后像素的存续、DXT 逐字节照搬、无法解析的 `.tex` 带一条警告被照搬、`scene.json` 的缩小键被清除、还原或原样留着（`RePKG_Re.Tests/PkgConverterTests.cs:114-333`） |
| `RePKG_Re.Tests/PkgWriterTests.cs` | 单元 | 容器的长度字段：名字长度就是 UTF-8 字节数，表末位置加上数据长度之和等于文件大小（`RePKG_Re.Tests/PkgWriterTests.cs:91-119`）、非 ASCII 名字完成往返、超过旧 255 截断值的名字照样往返，以及过长的名字或 magic 会抛异常而不是把表弄错位（`:149-207`） |
| `RePKG_Re.Tests/ShaderCompatPatcherTests.cs` | 单元 + 集成 | 每条 GLSL → GLSL ES 改写规则一个正例，每个必须保持不动的上下文一个反例，外加三条硬性不变式 —— 只插入 `.0`、改写幂等、行尾存活（`RePKG_Re.Tests/ShaderCompatPatcherTests.cs:11-15`、`:30`）；有一个用例把整个补丁器跑在一份真机验证过的包上，那份语料文件缺失时它被跳过（`:284-293`） |
| `RePKG_Re.Tests/SyntheticTexRoundtripTests.cs` | 集成（自包含） | 由本仓库自己的写出器生成、再由它自己的读取器读回的纹理，断言头部、mip 记录、像素、LZ4 与 GIF 帧表；刻意取 16×16，好让 DXT 走整块路径（`RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:11-22`）；覆盖 V1-V4、R8/RG88、GIF `TEXS0003`、直通 PNG blob、MP4 视频，以及非 MP4 的 `TEXB0004` 降级到 V3 布局（`:148-371`） |
| `RePKG_Re.Tests/TexDecompressingTests.cs` | 语料 | 横跨容器版本 V1-V4 的 17 个具名 `.tex` 夹具，断言解码出的字节，以及有声明处的 `IsGif` / `IsVideoTexture` 标志（`RePKG_Re.Tests/TexDecompressingTests.cs:29-69`） |
| `RePKG_Re.Tests/TexWriterTests.cs` | 语料 | 同样那 14 个夹具由 `TexWriter` 写出再读回（`RePKG_Re.Tests/TexWriterTests.cs:36-52`） |
| `RePKG_Re.Tests/TestHelper.cs` | 辅助 | 从测试二进制向上走到放着 `.csproj` 的那个目录来解析 `BasePath`，所以语料目录与 gold 目录是从工程目录读取，而不是从 `bin` 读取（`RePKG_Re.Tests/TestHelper.cs:8-15`） |

## 怎么读基线

`RePKG_Re.Tests/TestTextures/`、`TestTexturesValidated/` 与 `Output/` 被排除在版本控制之外
（`.gitignore:12-14`），而 `TestTextures/` 装的是第三方壁纸素材，体积太大、权利负担也太重，没法
提交（`RePKG_Re.Tests/TexDecompressingTests.cs:83-84`、`.github/workflows/ci.yml:113`）。因此依赖语料
的用例在干净克隆上不会失败：它们被**跳过**。

机制是在打开夹具文件的那一点上用 `Assert.Ignore(...)` —— 不是 `[Ignore]` 或
`[Explicit]` 特性，所以用例会被发现、被执行，之后才被标成跳过，把文件放回去它就重新
生效，不需要改动任何代码
（`RePKG_Re.Tests/TexDecompressingTests.cs:81-90`、`RePKG_Re.Tests/ShaderCompatPatcherTests.cs:287-293`）。
`SyntheticTexRoundtripTests` 的存在恰恰是因为这个弱点：它记着在干净克隆上和 CI 里，
32 个这样的用例在什么都没跑的情况下是绿的，所以它用零外部输入复刻了它们的结构性断言
（`RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:11-18`）。

因为跳过数取决于一台机器手上正好有哪些语料，这一页不给出通过/跳过的总数。
有两份带日期的记录给了，而它们是某台机器某一天的记录，不是规格：
`TASKLIST.md:6`（移植前在一台 4 核 8 GB 的 Linux 机器上 97 通过 / 9 失败 / 32 跳过）、
`TASKLIST.md:32` 与 `TASKLIST.md:51`（117 / 0 / 32），以及 `CHANGE_NOTE.md:4-5`（243 个总数里
211 通过 / 0 失败 / 32 跳过，基线是 161，32 个跳过全部归因于 `.tex` 语料缺失）。
数目不同就当作语料不同，而不是当作回退。想让依赖语料的用例跑起来，就把 `.tex` 文件放到
`RePKG_Re.Tests/TestTextures/` 下面，文件名照 `[TestCase]` 字符串来取。

## 没有任何样本文件时怎么造夹具

整套测试除了刻意不避的地方，都避开了外部输入。值得照抄的几处：

* **一个最小的合法 TEX。** `RePKG_Re.Tests/BatchTests.cs:52-101` 把一个 2×2 RGBA8888 纹理搭成
  对象图，并用 `TexWriter.Default` 把它序列化（`RePKG_Re.Application/Texture/Writer/TexWriter.cs:24-35`）。
  `RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:21-22` 改用 16×16，明说是为了让 DXT 在整块的
  4×4 块上解码（`RePKG_Re.Tests/SyntheticTexRoundtripTests.cs:17`）。
* **magic 字符串是承重的。** `TEXV0005` 与 `TEXI0001` 在两边都会被比对
  （`RePKG_Re.Application/Texture/TexReader.cs:42-50`、`RePKG_Re.Application/Texture/Writer/TexWriter.cs:42-46`）；
  图像容器 magic（`TEXB0002`）与帧容器 magic（`TEXS0001`）出现在夹具里的
  `RePKG_Re.Tests/BatchTests.cs:71` 和 `:92`。
* **`TexHeader.Flags` 是 `TexFlags` 枚举，不是 int**（`RePKG_Re.Core/Texture/TexHeader.cs:6`）。写
  `Flags = (int)TexFlags.None` 是编译错误（CS0266）；int 转换只属于序列化边界
  （`RePKG_Re.Application/Texture/Writer/TexHeaderWriter.cs:15`、
  `RePKG_Re.Application/Texture/TexHeaderReader.cs:17`）。光一个 `Flags = 0` 就能编译，夹具
  用的就是它（`RePKG_Re.Tests/BatchTests.cs:62`）。
* **`TexWriter` 只在 `IsGif` 置位时才发出帧容器**
  （`RePKG_Re.Application/Texture/Writer/TexWriter.cs:54-55`），读取器也只在同一个条件下
  读它（`RePKG_Re.Application/Texture/TexReader.cs:55-56`）。一个填了 `FrameInfoContainer` 却不
  置标志的夹具，往返回来就是一张没有帧的纹理，这是正确行为而不是 bug —— 帧要紧的时候
  就设 `TexFlags.IsGif`（`RePKG_Re.Tests/GifExtensionTests.cs:81`）。
* **一个合法包不需要 magic 校验。** `RePKG_Re.Tests/BatchTests.cs:41-50` 里的 `WritePkg` 造出一个
  `Magic = "PKGV0005"` 的 `Package`，把字节交给 `PackageWriter`，后者自己算出每一个偏移，并拒绝
  空的条目列表（`RePKG_Re.Application/Package/PackageWriter.cs:16-17`、`:43-49`）。
* **按 Ordinal 顺序断言输出列表。** 辅助方法在比较之前把路径归一成正斜杠，并用
  `StringComparer.Ordinal` 排序（`RePKG_Re.Tests/BatchTests.cs:173-179`、
  `RePKG_Re.Tests/OutputFilterTests.cs:125-128`），而断言对顺序敏感：一张转换后的图片和它的
  原始源文件出来是 `tex/scene.png`、`tex/scene.tex`、`tex/scene.tex-json`
  （`RePKG_Re.Tests/OutputFilterTests.cs:139-146`），也就是 `.png` 在 `.tex` 之前，
  这一点只在序数比较下才成立。
* **临时目录。** 夹具用 `Path.GetTempPath()` 加一个 GUID，并在 `TearDown` 里递归删除
  （`RePKG_Re.Tests/BatchTests.cs:26-37`、`RePKG_Re.Tests/MpkgConverterTests.cs:23-31`），所以一次
  运行从不依赖工作目录。

## 手工核对一次 batch 运行

能干活的最小清单就是 CI 自己用的那一份，配的输入并不存在
（`.github/workflows/ci.yml:94-95`）；真要干活就用有文档的那个形态
（`README.md:333-341`）：

```
{"wallpapers":[{"id":"0","input":"C:/path/to/wallpaper_dir","output":"C:/path/to/out/wallpaper_0"}],
 "options":{"overwrite":true}}
```

`input` 两种形态都收：一个作为文件存在且以 `.pkg` 或 `.mpkg` 结尾的路径只解包那个文件，
其余一切都被当作目录，并在两种扩展名上递归搜索
（`RePKG_Re.Cli/Command/Batch.cs:163-207`）。没有包的目录、解析失败的包、没有可解条目的包，
这三者各产出一条 `error` 加一条 `wallpaper done`，并让批次余下的部分继续
（`RePKG_Re.Cli/Command/Batch.cs:186-233`）。

输出里有四件事要核对：

1. `pos` 对每个 `id` 都是 1..N 无缝隙 —— 它逐条目递增，每条条目都发一个事件，
   测试套件对此有显式断言（`RePKG_Re.Cli/Command/Batch.cs:251-260`、
   `RePKG_Re.Tests/BatchTests.cs:891-909`）。
2. 每一个拿到 `start` 的壁纸也会拿到 `done`，包括只产出了错误的那些
   （`RePKG_Re.Cli/Command/Batch.cs:328-336`）；缺 `done` 意味着调用方的队列会卡住。
3. 输出树是完整的：转换后的图片、原始 `.tex`、`.tex-json`，传了过滤器时不多出
   任何东西（`RePKG_Re.Tests/OutputFilterTests.cs:134-147`）。
4. 运行以 `{"type":"batch","action":"done"}`（`RePKG_Re.Cli/Command/Batch.cs:63`、`:95`）
   结束、退出码为 0；只有清单缺失或非法时才以 1 退出（`README.md:98-100`）。

stderr 上那唯一一行 `* gate: …` 告诉你这次运行选定的内存与线程读数
（`RePKG_Re.Cli/Command/Batch.cs:49-53`）；见[内存与线程](Memory-And-Threading-zh)。

### 在 git-bash 下测一个可执行程序

把测试输入和输出写到 Windows 进程看得见的路径上。在 MSYS/git-bash 下，
`/tmp/manifest.json` 这样的路径不是工具能理解的路径：shell 也许会改写一个看上去像 POSIX
路径的参数，但写在清单*里面*的路径是逐字交给进程的，在那里它按当前驱动器解析，于是
这次运行会把输入报成缺失
（`RePKG_Re.Cli/Command/ExtractContext.cs:117` 对应 `extract`，`RePKG_Re.Cli/Command/Batch.cs:186` 对应 `batch`）。
本仓库自己的做法避开了这一类问题：CI 的探针把清单放进签出目录，并指向
`./no-such.pkg`（`.github/workflows/ci.yml:94-95`），测试则在 `Path.GetTempPath()` 下面构建一切
（`RePKG_Re.Tests/BatchTests.cs:29`）。MSYS 的路径翻译行为本身在本仓库里没有任何地方记录，
所以把这一段当作操作备注，而不是代码事实。

## 未确认字段与未解决规则

| 项 | 位置 | 状态 | 弄错时的影响 |
| --- | --- | --- | --- |
| `TexHeader.UnkInt0` | `RePKG_Re.Core/Texture/TexHeader.cs:11`，读在 `RePKG_Re.Application/Texture/TexHeaderReader.cs:22`，写在 `RePKG_Re.Application/Texture/Writer/TexHeaderWriter.cs:20` | 任何地方都没有对它的解释。唯一的观察是真实样本里的值看着像打包后的平均颜色（`0xFF5E98CE` 那种形状），但字节序和算法都没能还原（`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:31-33`） | 在保留头部的那些往返路径上逐字留着（`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:149`、`RePKG_Re.Application/Package/PcPackageConverter.cs:293`）；对本仓库创建的纹理则写成 0（`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:99`、`RePKG_Re.Application/Texture/DxtTexBuilder.cs:79`） |
| `TexFlags` 的 8、16、64、128 位 | `RePKG_Re.Core/Texture/Enums/TexFlags.cs:12-17`，注释写着 "Placeholders" | 名字是 `Unk3`、`Unk4`、`Unk6`、`Unk7`；含义不明，而本工具从不检测也不设置它们 | 带着其中某一位的纹理会在头部往返中把它留住，但没有任何东西解释或校验这种组合 |
| `ReadMipmapV4` 的 `param1..param3` 与 `conditionJson` | `RePKG_Re.Application/Texture/TexImageReader.cs:81-112`，`FIXME` 在 `:83-86` | 明确未确认 —— 源码猜它们是编辑器显示用的值。但它们仍然被钉住了：只要不是依次 1、2、1 就抛 `UnsafeTexException`（`:88-103`） | 用了别的组合的 V4 纹理是解析失败而不是被跳过，而 `conditionJson` 按 NUL 终止字符串读取且没有长度上限（`:97`），所以对这个字段猜错会把这条记录的其余部分弄错位 |
| mip 层数与尺寸取整 | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:24-30` | 未解决。真实包里有 1、3、4、5、9 层的链，没有可还原的规则，而 1348 个被采样条目里有 272 个以既不是 4 对齐也不是 2 的幂的方式给 `TextureWidth/Height` 补位（例如 180 → 192） | 本工具发出一层、尺寸取真实纹理尺寸，依据是观察到的 70 条单层直通条目。链错只在远处显现，在编辑器里看不出来 |
| PKG magic 从不校验 | `RePKG_Re.Application/Package/PackageReader.cs:13-34` 存下那个字符串而不与任何东西比较；`RePKG_Re.Cli/Command/ExtractContext.cs:251-275` 干脆跳过它，而它的注释连示例值都写错了（`:254`） | 发布代码里唯一的 magic 比较是 TEX 容器 magic，而且两边都比（`RePKG_Re.Application/Texture/TexReader.cs:42-50`、`RePKG_Re.Application/Texture/Writer/TexWriter.cs:42-46`） | 任何文件都会被当作包接受，所以错误的输入产出的是垃圾条目名或一个解析错误，而不是"这不是 PKG"；`pack --magic` 也可能写出一个 WE 会拒绝的值（`RePKG_Re.Cli/Cli/CliBuilder.cs:50`） |
| `entryCount` 没有上限 | `RePKG_Re.Application/Package/PackageReader.cs:36-52`、`RePKG_Re.Cli/Command/ExtractContext.cs:259-260` | 这个计数是一个带符号 int，被直接当成循环上界用 | 一个恶意或损坏的头部会驱动一场无界循环；`BinaryReader.ReadBytes` 越过流末尾时静默返回短数组，于是可能产出垃圾条目而不抛异常。逐条目的名字长度在 `PackageReader` 那条路上被封顶在 1024 字节（`RePKG_Re.Application/Constants.cs:10-12`、`RePKG_Re.Application/Extensions.cs:46-47`），但在批处理解析器那条路上**没有**封顶，它读 `pathLen` 不设限（`RePKG_Re.Cli/Command/ExtractContext.cs:262-263`） |
| "表大小 + Σ 条目长度 == 文件大小" | 只在本工具写出的包上断言：`RePKG_Re.Tests/LoosePackageTests.cs:119-127`、`RePKG_Re.Tests/PkgWriterTests.cs:118` | 读一个外部包时没有任何东西检查这条不变式；`HeaderSize` 就是直接从流位置推出来的（`RePKG_Re.Application/Package/PackageReader.cs:25-26`） | 带尾部字节或正文偏短的包会被毫无怨言地读进来，条目于是静默地压在错的偏移上 |
| 条目名长度曾被写成字符数 | `RePKG_Re.Application/Extensions.cs:54-63` | **已修。** 长度前缀是 `Encoding.UTF8.GetByteCount`，理由在 `:59-60` 写明，而 `RePKG_Re.Tests/PkgWriterTests.cs:91-119` 读原始字节来证明这一点；`CHANGELOG.md:57-58` 记下这次修复，连同读取上限从 255 移到 1024。注意读那条路仍逐字符解码（`RePKG_Re.Application/Extensions.cs:10-24`） | 历史遗留：只含 ASCII 的名字会掩盖那个旧 bug，所以要提防的是受影响的构建写出的、带非 ASCII 名字的包 |
| ETC2 编码器不发 flip / T / H / Planar | `RePKG_Re.Application/Texture/Etc2Encoder.cs:21-24`、`:254` | 刻意的：位布局只在 `flip=0` 上做过测量，而 WE 自己的块在一百万个里有 191 个用 `flip=1` | 平滑渐变的通道误差被封顶在最大 17，测试套件把它作为上限钉住并写了理由（`RePKG_Re.Tests/Etc2EncoderTests.cs:124-137`）。ETC2 产物在这里也读不回来：没有 ETC2 解码器，那个 switch 里只有 DXT 分支（`RePKG_Re.Core/Texture/Enums/MipmapFormat.cs:42-46`、`RePKG_Re.Application/Texture/TexMipmapDecompressor.cs:23-37`） |
| GIF 量化 | `RePKG_Re.Application/Texture/GifWriter.cs:192-210`、`:223-243` | 逐帧八叉树量化到 256 色；逻辑屏幕不声明全局色表（`:198`），而整个仓库里没有任何抖动步骤 —— `Dither` 这个字符串不出现在任何源文件里 | 每帧带自己的局部调色板，所以帧与帧之间什么都不复用，而帧间的调色板变化是编码器仅有的手段；渐变上出现条带是预期内的。透明度是一个索引，取自第一个被发现 `A < 128` 的像素（`:224-243`），所以半透明像素会量化到它们落到的那条调色板项上 |
| `info` 遇到缺失路径 | `RePKG_Re.Cli/Command/Info.cs:81-84` | 过时的记录 `TASKLIST.md:48`（"回显按 cwd 拼出的路径并打印 Done，未修复"）已经和代码不符：当前实现把绝对路径回显到 stderr 并返回 1 | 只有文档漂移 —— 把 `TASKLIST.md` 的已知问题当作一张快照，而不是一种状态 |

## 核对过的两处文档与现实的分歧

* **`--version`。** `README.md:41` 声称它打印版本号*以及构建所用的源码 commit*。本仓库里
  没有任何代码实现 `--version` 处理程序：根命令是在没有它的情况下构造的
  （`RePKG_Re.Cli/Cli/CliBuilder.cs:19-29`），解析直接交给 System.CommandLine
  （`RePKG_Re.Cli/RepkgCli.cs:31-34`），所以这个选项和它的文字来自库的默认值与 SDK 生成的
  `AssemblyInformationalVersionAttribute`。工程文件里没有任何地方设
  `IncludeSourceRevisionInInformationalVersion` 或 `SourceRevisionId`，所以那句声称里 commit 哈希
  的那一半靠的是 SDK 默认行为，而且**无法从本仓库提交的源码上核实**：仓库内唯一的
  踪迹是 gitignored 的 `obj/` 目录下面生成的特性，以及 `TASKLIST.md:22` / `TASKLIST.md:42`，它们
  记下的是 `--version` 以 0 退出，而不是它打印了什么。
* **`--threads 0`。** 两份 README 都写了真正的优先级 —— `--threads` 优先，`0` 让给
  `manifest.threads`，再来一个 `0` 就回退到物理核心数（`README.md:95-97`、`README.zh-CN.md:78`）
  —— 这与 `RePKG_Re.Cli/Command/Batch.cs:39-47` 相符。这里的偏差是历史性的，留在 `--help` 文字
  里，而它的修复记在 `RePKG_Re.Cli/Cli/CliBuilder.cs:252-255` 的注释中：那里过去写的是
  "0 = CPU core count"。还剩两处措辞问题，都很小：
  `RePKG_Re.Cli/Command/BatchManifest.cs:18` 对这个清单键仍说 "0 = CPU 核心数"，而没有任何
  文档提到负的 `--threads` 会被当作 `0`
  （`RePKG_Re.Cli/Command/Batch.cs:41`），而负的清单值会以 1 退出
  （`RePKG_Re.Cli/Command/BatchManifest.cs:198-202`）。

## 相关页面

* [首页](Home-zh) — 仓库总览
* [构建、CI 与发布](Build-CI-And-Release-zh) — 那个测试 job 是怎么被调起来的，以及 CI 断言什么
* [TEX 格式](TEX-Format-zh) — 这些夹具构建出的字节布局
* [PKG 格式](PKG-Format-zh) — 写出时被断言的那些容器不变式
