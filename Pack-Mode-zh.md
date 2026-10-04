# 打包模式

[English](Pack-Mode) | **简体中文**

这一页讲 `mode: pack` 与 CLI 的 `pack` 命令：把一个由散文件组成的壁纸工程目录重新变回一个 PC 的 `.pkg`。它说清哪个目录算一个工程、哪些文件进容器哪些不进、每个决定写在哪段代码里，以及输出文件夹长什么样。契约在 README；这一页把它对到代码上，并列出对不上的地方（见[与 README 的分歧](#与-readme-的分歧)）。

这里引的普查数字 —— 本地 279 个包、8152 条 `.tex` 条目、1348 张 PNG 直通纹理、真实包里找到的扩展名集合 —— 是维护者的那次普查，记在 README 与源码注释里。**本页未复测。**

## 东西住在哪儿

| 层 | 文件 |
| --- | --- |
| 目录遍历、条目挑选、容器写出 | `RePKG_Re.Application/Package/LoosePackageBuilder.cs` |
| 源图 → 直通 `.tex` | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs` |
| 源图 → 块编码的 `.tex` | `RePKG_Re.Application/Texture/DxtTexBuilder.cs` |
| CLI 命令、输出命名、散落元数据、上报字符串 | `RePKG_Re.Cli/Command/Pack.cs` |
| 清单键 → 选项 | `RePKG_Re.Cli/Command/BatchManifest.cs:362-377` |

## 可调项

CLI 命令与清单驱动的是同一个选项对象，所以两者不可能各自漂移（`RePKG_Re.Cli/Command/Pack.cs:12-46`，在 `:48-58` 映射到构造器选项上）。标志名声明在 `RePKG_Re.Cli/Cli/CliBuilder.cs:47-62`。

| CLI 标志 | 清单键（`mode: pack`） | 默认值 | 作用 |
| --- | --- | --- | --- |
| `--output` / `-o` | `wallpapers[].output` | `./output` | `.pkg` 与它的散落元数据写到哪儿（`RePKG_Re.Cli/Command/Pack.cs:99-101`） |
| `--name` / `-n` | `wallpapers[].outputName` | 工程目录名 | 文件名词干；当多个工程由同一个输入解出时被忽略（`:107-109`） |
| `--magic` | `pkgMagic` | `PKGV0018` | 写出的容器 magic（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:19`） |
| `--overwrite` | `overwrite` | 关 | 复用目标名而不是编号（`RePKG_Re.Cli/Command/Pack.cs:276`） |
| `--keep-source-images` | `packKeepSourceImages` | 关 | 把源图与它的 `.tex` 一起打包（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:233-240`） |
| `--no-tex-encode` | `packNoEncode` | 关 | 停止封装；源图作为自己的条目进包（`:242`、`RePKG_Re.Cli/Command/Pack.cs:53`） |
| `--dxt` | `packDxt` | 无 | 把封好的纹理做块编码（`RePKG_Re.Cli/Command/Pack.cs:60-72`） |
| `--no-loose-metadata` | `packNoLooseMetadata` | 关 | 跳过 `project.json` / 预览图的拷贝（`:246-247`） |
| `--excludepaths` | `packExcludePaths` | 无 | 额外要跳过的相对前缀（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:203-208`） |

`ToBuilderOptions` 填的是六个构造器选项里的五个；`ImageTexFlags` 不在其中，所以两个入口发出的都是它的默认值 `ClampUVs`，只有直接构造 `LoosePackageOptions` 才碰得到它（`RePKG_Re.Cli/Command/Pack.cs:48-58`；`RePKG_Re.Application/Package/LoosePackageBuilder.cs:14-38`）。

## 输入：哪个目录算一个工程

根目录下有 `project.json`、`scene.json`、`index.html`、`assets.json` 中任意一个的目录，就是一个工程（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:438-445`）。四个都认、而不是只认 `project.json`，是刻意的：`myprojects` 下若干解包出来的目录里只有 `scene.json`，它们仍然是正当的打包目标（`:433-437`）。这条判据住在构造器里，CLI 引用它，所以定义只有一份（`RePKG_Re.Cli/Command/Pack.cs:116-131`）。

解析出来的形态恰好两种：

- 输入自己就是一个工程 → 打的就是那一个目录；
- 否则把输入的**直接**子目录里是工程的那些各打一个包，按 ordinal 顺序（`RePKG_Re.Cli/Command/Pack.cs:119-131`）。

再往里递归是刻意没实现的。效果包里本来就合法地含有作为包内容的 `preview/project.json`，往里走会把它当成一张新壁纸，从子素材里凭空造出壁纸来（`RePKG_Re.Cli/Command/Pack.cs:75-81`）。同一套理由也管着元数据的挑选：只有根上的 `project.json` 才是壁纸元数据（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:447-450`）。解出多个工程时，显式指定的输出名会被丢掉，因为每个工程都往同一个文件名上写会把它们并成一个文件（`RePKG_Re.Cli/Command/Pack.cs:107-109`）。

隐藏与系统文件不被排除 —— 有些创意工坊资产是点号开头的，而隐藏位并不是"不属于这张壁纸"的证据。凡被排除的，都是按名字或扩展名排除的（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:492-501`）。

## 什么进包

这些规则是照着真实包里观察到的扩展名集合的反面写的（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:73-82`）。那个集合是 `json / tex / frag / vert / mdl / mp3 / ttf / otf / wav / ogg / flac / ttc / gif`，其中没有 `png`、`jpg`、`tga`、`obj`、`mtl`、`dxs`、`tex-json`、`pkg`、`mpkg`，也没有 `project.json` 或预览图条目。

| 输入 | 结果 | 位置 |
| --- | --- | --- |
| 磁盘上有同名 `.tex` 的源图 | 源图被丢，`.tex` 逐字节进包 | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:223-241` |
| 没有 `.tex` 的 `.png` / `.jpg` / `.jpeg` | 封成一个直通 `.tex` | `:242-255`；可编码集合 `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:43-49` |
| 其他没有 `.tex` 的源图（`.gif`、`.bmp`、`.tga`、`.webp`、`.tif`） | 不封装；作为原始图像条目进包，并上报 | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:51-53`；上报 `RePKG_Re.Application/Package/LoosePackageBuilder.cs:261-264` |
| `.tex` | 逐字节拷贝 | 落到通用分支 `:287-301` —— `.tex` 不在任何排除判据里（`:86-89`、`:520-542`） |
| 有同名 `.mdl` 的 `.obj` / `.mtl` | 丢弃 | `:268-280` |
| `.obj` / `.mtl` 而没有同名的那些 | 原样进包并加一条警告；没有 `.mdl` 写出器 | `:281-284` |
| `*.tex-json` | 永不进包 | `:217-221`、`:531` |
| `*.dxs`、以 `blobs` 开头的任何路径段 | 永不进包 | `:217-221`、`:534-542` |
| `project.json`、预览图 | 永不进包；改为写到 `.pkg` 旁边 | `:186-187`、`:217-221`、`:451-476` |
| 嵌套的 `.pkg` / `.mpkg` | 永不进包 | `:210-215`、`:520-522` |
| 匹配 `--excludepaths` / `packExcludePaths` 的路径 | 跳过并记下 | `:203-208`；前缀匹配带 `/` 边界，不区分大小写 `:557-567` |
| 大于 2 GiB 的文件 | 带警告跳过 —— int32 长度字段装不下它 | `:287-292` |
| 两个文件映射到同一个条目名 | 后一个带警告跳过 | `:294-298` |

排序：条目名是用正斜杠写的相对路径，因为没有任何真实包条目含反斜杠（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:503-508`），而表按 ordinal 名称排序，于是同一个目录跑两遍得到同一串字节（`:304-309`）。这次排序只为可复现而存在；它不主张与 Wallpaper Engine 的条目顺序一致。

## 直通 `.tex` 形态

这个形态不是本工具臆造的：普查里的纹理有 1348 张正是 `TEXB0004` + `imageFormat = FIF_PNG` + 一级 mip，其载荷就是那个图像文件自己的字节，由 Wallpaper Engine 自己在发，另有 77 张是 `FIF_JPEG`（`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:14-20`）。

构造器写出的是：

- `TEXV0005` / `TEXI0001`，头部格式 `RGBA8888`，尽管载荷是一张 PNG —— 因为那 1348 个样本全是这样（`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:84-108`、`:22-24`）；
- 容器 `TEXB0004` 钉在 V3 的 mip 记录上，读侧就是这么解释这个容器的（`:101-107`）；
- 只有一级 mip —— 真实包里 1/3/4/5/9 级混着，看不出可复得的规则，而一个错的重采样核比没有 mip 链更糟（`:28-30`）；
- `DecompressedBytesCount = 0` 与 `lz = 0`，1348 张里有 1346 张是这两个值（`:26-27`、`:118-122`）；
- `UnkInt0 = 0`：Wallpaper Engine 在那儿放的是某种近似平均色的东西，但算法和字节序都没被复刻出来，而且这条路只跑那些旁边没有 `.tex` 的图像，所以没有原值可留（`:31-33`、`:99`）。

尺寸出自 `Image.Identify`，它读头部而不解码像素；尺寸读不出来的图会被拒，而不是靠猜，因为宽和高是头部字段（`:56-82`）。

## 头部标志来自伴生文件

`SidecarFlags` 读 `<name>.tex-json`，从里面取 `clampuvs` 与 `nointerpolation`（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:373-393`）。多这一次文件读取是值得的，因为 `clampuvs` 决定 GPU 会不会采到纹理边界之外；弄错了在屏幕上是看得见的（`:365-372`）。两种伴生文件方言都被处理 —— 编辑器只写非默认的键，而 repkg 自己解包时六个键全写、值都是字符串 —— 因为共用的那些键说的是同一件事（`:366-370`）。

- 没有伴生文件 → 默认 `ClampUVs`，1348 张普查纹理里有 1172 张如此（`:30-31`）；
- 伴生文件解析不了 → 用默认值，而不是中止整个打包（`:384-387`）；
- 伴生文件在 → 从 `None` 出发重建标志，只用那两个位，所以原纹理携带的任何其它头部标志都不会被复刻出来（`:389-392`）。

第三点对"编辑器写了伴生文件、而 `.tex` 被删掉"这一种情形是真实的损失：那几个位没法从图像里恢复回来。

## 磁盘上的输出布局

`project.json` 与预览图写在 `.pkg` 的**旁边**，这正是创意工坊订阅目录用的形态，也是让输出目录能被加载起来的那件事（`RePKG_Re.Cli/Command/Pack.cs:246-247`、`:287-318`；构造器在 `RePKG_Re.Application/Package/LoosePackageBuilder.cs:186-187` 收集这份清单）。预览图的挑选覆盖 `preview.gif`/`.jpg`/`.png`/`.jpeg`，以及 `project.json` 自己那个 `preview` 字段点名的任何文件名（`:457-473`）。`--no-loose-metadata` / `packNoLooseMetadata` 跳过这几个拷贝（`RePKG_Re.Cli/Command/BatchManifest.cs:371`）。`project.json` 缺失会被上报，因为包照样能构造出来，但 Wallpaper Engine 认不出这张壁纸（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:189-190`）。

已存在的目标绝不被覆盖：`scene.pkg` → `scene_1.pkg` → …（`RePKG_Re.Cli/Command/Pack.cs:273-285`）。理由记在 `:268-272` —— 否则把输出指到一个订阅目录就会毁掉一份 Steam 下载的原件，而下一次完整性校验会把它重新下一遍。`--overwrite` / `overwrite` 才是选择加入（`:276`）。编号候选找到 999 个之后就停止扫描（`:278-284`）。

几个工程共用一个输出目录时，第二份 `project.json` 同样不被覆盖；它被上报（`:305-308`）。每张壁纸都有自己的 `project.json`，标题、标签与属性都不同，覆盖会让第一个包改由第二个包来描述。`CopyMetadata` 是一个静态方法，从不查看 `Overwrite`，所以 `--overwrite` 只管那个 `.pkg`。源与目标解到同一个路径时被跳过，这一条让"就地打包"不会去改写一个时间戳（`:299-301`）。

## `--dxt`

默认产物比编辑器的大：一张直通 PNG 花的就是那张 PNG 的字节，而 DXT5 是每像素 1 字节（README 给的数字是 4K 上传时 8 MB 对 33 MB）。`--dxt dxt5`，或清单里的 `packDxt`，接受 `dxt1`/`dxt3`/`dxt5`，也接受光写的 `1`/`3`/`5`（`RePKG_Re.Cli/Command/Pack.cs:60-72`）。

- 认不出的值抛 `ArgumentException`，绝不退化成"没设"（`:60-72`）；带着这种值的清单是无效的（`RePKG_Re.Cli/Command/BatchManifest.cs:137`）。
- 两个都给时 `--no-tex-encode` 赢，因为它们都是"编码"（`RePKG_Re.Cli/Command/Pack.cs:41-46`）。
- DXT 形态是 `TEXB0002` 配 V2 的 mip 记录和一条完整链：mip 0 来自源图，然后用 Box 重采样器逐级减半到 4×4（`RePKG_Re.Application/Texture/DxtTexBuilder.cs:95-121`）。
- 每一级只在 LZ4 真能变小时才压，与移动端物化器用的是同一条规则（`:129-144`）。
- 被拒的输入：多帧 GIF（逐帧时序表在这里没有写出器，实现一半更糟）、任何小于 4×4 的，以及没有编码器的格式（`:35-37`、`:44-61`）。
- 被拒不算是错误：这张图回落到直通形态，原因逐文件记下（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:400-418`）。连直通都办不到时，原始源图进包并发一条警告（`:410-415`）。
- 这条链是对着本仓库里的读取器验证的，不是对着 Wallpaper Engine，因为真实链的形态没有可复得的规则（`RePKG_Re.Application/Texture/DxtTexBuilder.cs:12-31`）。

## 上报通道

| 内容 | 在哪里产出 |
| --- | --- |
| 每包一条 `封纹理 N`，配 `条目 N 搬运 N 排除 N` 与字节总数 | `RePKG_Re.Cli/Command/Pack.cs:249-252`；计数器在写出生成的载荷时自增（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:152-157`） |
| 排除明细（`源图交给同名的 .tex`、`不带已有包`、`回落直通`） | stdout 上的注释行，只打前 60 条，之后给一条被省略数量的计数（`RePKG_Re.Cli/Command/Pack.cs:254-260`；列表构建在 `RePKG_Re.Application/Package/LoosePackageBuilder.cs:59-60`） |
| "本该发生却没发生的那些" | `Warnings`，经 warn 回调浮出（`RePKG_Re.Cli/Command/Pack.cs:262-263`；语义在 `RePKG_Re.Application/Package/LoosePackageBuilder.cs:56-57`） |
| 上报计数器与元数据文件清单 | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:41-61` |

常规的逐条流水绝不进错误通道：每条都是失败的事件流，会让一次成功的打包看起来像失败的。

## 一处有意为之的已知限制

打包器比的是文件名，不是像素内容。`foo.png` 改过而 `foo.tex` 没重编时，进包的就是那份过时的 `.tex`。这是刻意的对齐，不是缺陷：Wallpaper Engine 自己渲染时读的也是 `.tex`，所以打包器的产物与编辑器本来会显示的一致（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:230-232`）。`--keep-source-images` 那一种把两个条目都留着，并且小心不造出重名，因为 ordinal 排序把 `x.png` 排在 `x.tex` 前面，一份重复封出来的东西会把编辑器自己的 `.tex` 挤掉（`:231-240`）。

## 与解包的对称，以及自检

两个方向经 `.tex-json` 伴生文件闭合成环：`extract` 写出解码后的图像，外加一份描述它所读到的头部的 `<name>.tex-json`（`RePKG_Re.Cli/Command/ExtractContext.cs:202-206`）；`pack` 读那份伴生文件取标志，然后把它排除在容器之外。目录布局是另一半：`extract` 产出的条目名是壁纸目录下的相对路径，`pack` 用同样的方式把名字重建回来（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:503-508`）。

容器的构造方式与另外两个打包器一致：

- 整张表先写，每行的偏移与长度放零占位（`:123-141`）；
- 然后一次一条条目追加到 `dataStart + runningOffset` 处，并回填那一行（`:143-169`、`:313-325`）；
- 生成的 `.tex` 载荷本来就在内存里，而每一个磁盘文件都按 1 MiB 的块流进去，所以一段几百 MB 的视频纹理也不会让整包常驻（`:149-162`、`:328-333`）；
- 没有源条目表可抄，因为输入是一个目录 —— 计划就是走一遍（`:180-184`），而一个每个文件都是缓存或元数据的目录是硬失败，不是一个空包（`:120-121`）。

自检断言的是与读取器相同的那条不变式：截断之后 `file length == table tail + Σ entry lengths`，否则这次构造抛异常（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:171-174`）。另外两个打包器断言的是同一个条件（`RePKG_Re.Application/Package/MobilePackageConverter.cs:466-469`、`RePKG_Re.Application/Package/PcPackageConverter.cs:127-129`）。

视频类或网页类的壁纸只是警告，不拒：真实包里不含 `.mp4` 条目，所以一张 222 MB 的视频壁纸会被打进一个 Wallpaper Engine 永远加载不了的容器（`:335-363`）。要不要照样打，是调用方的决定。

批处理 `mode: pack` 并行跑壁纸，但把并行限制在 2，因为每张纹理在被写出时都是全量常驻的（`RePKG_Re.Cli/Command/Pack.cs:141-158`）。CLI 命令用同一个 runner、一条线程（`:104-110`），它的默认输出目录是 `./output`（`:99-101`）。

## 与 README 的分歧

| # | README 说的 | 代码做的 | 位置 |
| --- | --- | --- | --- |
| 1 | 编译好的着色器缓存按 `shaders/blobsSM*/` 排除 | 排除的是每一个 `.dxs` 文件，外加任何深度上含**非末段且以 `blobs` 开头**的路径段，且不区分大小写 —— 比一个目录名宽得多 | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:534-542` |
| 2 | "没有 `.tex` 的源图会被封成一个直通 `.tex`" | 只有 `.png`、`.jpg`、`.jpeg` 会被封装；`.gif`、`.bmp`、`.tga`、`.webp`、`.tif`、`.tiff` 变成原始图像条目并带一行上报。构造器自己那段小结注释重复了这句过头话 | `RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:43-53` 对照 `RePKG_Re.Application/Package/LoosePackageBuilder.cs:77`、`:261-264` |
| 3 | 有同名 `.mdl` 时丢弃 `.obj`/`.mtl` | README 里是无条件的；代码里它受 `KeepSourceImages` 管，于是 `--keep-source-images` 会把 `.obj`/`.mtl` *和* `.mdl` 一起打进去 | `RePKG_Re.Application/Package/LoosePackageBuilder.cs:274-279` |
| 4 | 第二份 `project.json`"按 error 事件上报" | 对批处理 `mode: pack` 成立，那里的 warn 回调发出一个 `error` 事件（`RePKG_Re.Cli/Command/Pack.cs:192-207`）；CLI 命令把同一条消息作为普通行发到 stderr（`:104-110`），没有事件 | `RePKG_Re.Cli/Command/Pack.cs:293-318` |
| 5 | "`--overwrite` 是选择加入覆盖" | `--overwrite` 只管 `.pkg` 这个目标；`CopyMetadata` 是静态的、从不读它，所以散落的 `project.json` 与预览图在任何标志下都不会被覆盖 | `RePKG_Re.Cli/Command/Pack.cs:276` 对照 `:293-318` |

已核对且一致、未发现分歧的：四个工程标志；只解一层、不再往里递归，以及 `preview/project.json` 那个理由；源图让位给同名的 `.tex`；`.tex` 逐字节进包；`.tex-json`、嵌套的包、`project.json` 与预览图一律不进包；标志取自伴生文件、理由就是 `clampuvs`；散落元数据写在 `.pkg` 旁边；带编号、不覆盖的目标；默认直通形态的体积代价，以及 `--dxt` 作为需主动开启的选项、带逐级 LZ4 取舍；多帧与小于 4×4 的回落逐文件计数；`封纹理 N`；以及产物上那条属于读取器的不变式。

## 相关页面

- [首页](Home-zh)
- [MPKG 往返](MPKG-Round-Trip-zh)
- [PKG 格式](PKG-Format-zh)
- [TEX 格式](TEX-Format-zh)
- [CLI 参考](CLI-Reference-zh)
