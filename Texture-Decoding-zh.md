# 纹理解码

[English](Texture-Decoding) | **简体中文**

这一页讲 `.tex` 的读侧：磁盘上的字节 → 内存里的 mipmap → 一张 ImageSharp 位图 → 编码好的图像字节（PNG、GIF，或原始 mp4）。它讲谁调用谁、按什么顺序调用，以及这个顺序为什么这么选。
字段级的字节布局在 [TEX 格式](TEX-Format-zh) 里，这一页不重复它们。

## 调用链

`TexReader` 读取文件级的各个区段，并把每一段委托给一个注入进来的组件。

```
TexReader.Default
  └─ TexHeaderReader                 header (format, flags, sizes)
  └─ TexImageContainerReader          TEXB000x magic + imageCount + tail fields
       └─ TexImageReader              per image: mipmapCount + N mipmap records
            └─ TexMipmapDecompressor  per mipmap: LZ4, then DXT → RGBA8888
  └─ TexFrameInfoContainerReader      TEXS000x frame table (only when IsGif)
```

| 阶段 | 类 | 它决定什么 |
| --- | --- | --- |
| 入口 | `TexReader.ReadFrom` | magic 校验、区段顺序、帧表是否存在（`RePKG_Re.Application/Texture/TexReader.cs:38-58`） |
| 头部 | `TexHeaderReader` | 七个 int32 字段；未知的 `TexFormat` 会被拒（`RePKG_Re.Application/Texture/TexHeaderReader.cs:14-26`） |
| 容器 | `TexImageContainerReader` | 容器 magic、图像数、`ImageFormat`、生效的容器版本、并行解压缩 |
| 图像 | `TexImageReader` | mipmap 数、按版本区分的记录布局、格式标注、护栏 |
| mipmap | `TexMipmapDecompressor` | LZ4 先行，随后块解码 |
| 像素 | `TexToImageConverter` | 位图类型选择、裁剪、GIF 组装、mp4 直通 |

**`Default` 不是缓存过的单例。** 每被读一次 `get`，都会新分配一个头部读取器、一个解压器、一个图像读取器、一个容器读取器和一个帧读取器，再把它们包进一个新的 `TexReader`（`RePKG_Re.Application/Texture/TexReader.cs:24-36`）。下面这些组件走构造函数注入，所以调用方可以手工搭出另一条链。真实调用点把 `Default` 赋给一个 `readonly` 字段，因此这次分配付的是每个转换器实例一次，而不是每张纹理一次（`RePKG_Re.Application/Package/PcPackageConverter.cs:61-62`、`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:81-82`）。

正因为这条链是每个使用方各建一条，它就不能在并发的读取者之间共享：`TexImageReader` 带着两个可变标志（`RePKG_Re.Application/Texture/TexImageReader.cs:11-12`），容器读取器在顺序读取循环前后翻转它们，并在 `finally` 块里还原（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:80-95`）。`TexImageContainerReader.cs:154-155` 的注释把这条链描述成无状态的；上面那两个标志就是例外，而实际上每个物化器或转换器各自拥有一条链。

## mipmap 记录布局的分派

记录布局由容器版本选定，而且是在读到任何记录之前（`RePKG_Re.Application/Texture/TexImageReader.cs:36`、`:139-156`）。

| 版本 | 读取器 | 每条记录读哪些字段 |
| --- | --- | --- |
| V1（`TEXB0001`） | `ReadMipmapV1` | 宽、高、载荷；没有 LZ4 字段（`:60-68`） |
| V2 / V3（`TEXB0002`、`TEXB0003`） | `ReadMipmapV2And3` | 宽、高、`IsLZ4Compressed`、`DecompressedBytesCount`、载荷（`:70-80`） |
| V4（`TEXB0004`） | `ReadMipmapV4` | `param1`、`param2`、`conditionJson`、`param3`，然后是 V2/V3 那些字段（`:81-112`） |
| 其他 | — | `InvalidOperationException`（`:152-155`） |

未知版本不是常规路径：`ImageFormat` 不是 `FIF_MP4` 的 `TEXB0004` 容器，在读记录之前就会被降级为 `Version3`（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:69-73`），所以只有视频容器才会走到 V4 记录。

V4 开头那几个参数只是被校验，并没有被理解。源码里带有一条 FIXME，这里完整照录（`RePKG_Re.Application/Texture/TexImageReader.cs:83-86`）：

```
/**FIXME
 * The role of the following param* parameters cannot be confirmed,
 * it may be a parameter used in the built-in display of the wallpaper editor and does not need to be processed
 */
```

三个 int32 参数每一个都必须等于一个固定值，否则这次读取就作为 `UnsafeTexException` 失败；`conditionJson` 被当成字符串读出来然后丢弃（`:87-103`）。

记录之前有两个计数：`imageCount` 每个容器读一次（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:36-40`），`mipmapCount` 每张图像一次（`RePKG_Re.Application/Texture/TexImageReader.cs:30-34`）。载荷长度在每条记录内部读取。上限是 `MaximumMipmapCount = 32` 与 `MaximumMipmapByteCount = 250_000_000`（`RePKG_Re.Application/Constants.cs:5-8`）；一个载荷若会跑到流末之外同样会被拒绝（`RePKG_Re.Application/Texture/TexImageReader.cs:117-118`），而 `RePKG_Re.Application/Texture/TexImageReader.cs:113-137` 是这两项检查唯一发生的地方。

## 顺序：LZ4 在块解码之前

`TexMipmapDecompressor` 先跑 LZ4（`RePKG_Re.Application/Texture/TexMipmapDecompressor.cs:14-18`），再把 DXT5 / DXT3 / DXT1 转成原始像素，并把 `Format` 改写为 `RGBA8888`（`:23-37`）。把两步反过来，就会把压缩过的字节喂给块解码器。容器已经报告为编码图像的那些格式在 switch 之前就短路返回（`:20-21`），所以 PNG 载荷绝不会被碰。

LZ4 解压按 `DecompressedBytesCount` 定大小分配一块缓冲，然后调用 `LZ4Codec.Decode`（`:40-46`），它来自 K4os.Compression.LZ4 1.3.8（`RePKG_Re.Application/RePKG_Re.Application.csproj:18`）。因此这个字段在文件里必须是正确的；取值为 0 得到的是零长度缓冲，而不是一处错误。

## 一条 mipmap 被当作哪种格式

`TexMipmapFormatGetter.GetFormatForTex` 取容器的 `FreeImageFormat` 与头部的 `TexFormat`，容器若点明的是一个已知图像格式就由它说了算（`RePKG_Re.Core/Texture/Helpers/TexMipmapFormatGetter.cs:12-36`）。只有当它是 `FIF_UNKNOWN` 时，才轮到头部格式决定。解析出的值会被标注到这个图像的每一个 mipmap 上（`RePKG_Re.Application/Texture/TexImageReader.cs:37,43`）。

由此得到的后果是：容器说 `FIF_PNG` 时，声明 DXT5 的头部就被忽略 —— 载荷是一个编码好的 PNG blob，不是一张块编码过的图像。`MobileTextureMaterializer.Classify` 用的是同一个优先级，它的注释写明两边必须按同一个顺序判断（`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:309-319`）。

## 像素进位图

`ImageFromRawFormat` 按 mipmap 格式选像素类型，并用 `Image.WrapMemory` 包住已有的缓冲，不做拷贝（`RePKG_Re.Application/Texture/TexToImageConverter.cs:327-349`）：

| mipmap 格式 | ImageSharp 像素类型 | 每像素字节 |
| --- | --- | --- |
| `RGBA8888` | `Rgba32` | 4 |
| `R8` | `L8` | 1 |
| `RG88` | `RG88` | 2 |
| 其余任何 | — | `InvalidOperationException` |

零拷贝是内存上的必需，不是微优化：代码注释记下的是包住而不拷贝，每张 8K 图省下约 230 MB（`:76-77`），而一张 8K 图集解码后要 232 MB（`RePKG_Re.Application/Package/MobilePackageConverter.cs:193`）。每张纹理都拷一份的话，内存里会同时出现两份全分辨率缓冲。代价在同一条注释里写明：`WrapMemory` 出来的图像不许就地改写，所以任何缩放都要经 `Clone` 走一遍（`:78-79`）。指针用 `fixed` 块钉住，钉到图像生命期结束（`:82`）。

mip 0 并不总是可见的那张图。当 mipmap 尺寸与 `Header.ImageWidth` / `ImageHeight` 不一致时，位图会经 `Clone(... Crop ...)` 裁到头部给出的尺寸（`:89-92`）；带填充的尺寸在真实图集里很常见。

## RG88 的 `(G, G, G, R)` 规则

`RG88` 每像素存两个字节，但它们都不是看上去的样子。两条转换路径都把它展开成 red = green = blue = `G`、alpha = `R`（`RePKG_Re.Application/Texture/Helpers/RG88.cs:40` 和 `:68`）。换句话说 `R` 是遮罩的 alpha，`G` 才是灰度值；把这个结构当普通的 RG 来读，得到的图像有两个通道是错的。这正是 v0.5.4 那条修复条目所描述的内容 —— R8 与 RG88 遮罩出来得不对，其中 RG88 解码时少了两个通道（`CHANGELOG.md:59`）。`R8` 不需要这套：它直接映射到 `L8`（`RePKG_Re.Application/Texture/TexToImageConverter.cs:331-334`）。

## 动画纹理

`IsGif` 就是头部标志上的 `TexFlags.IsGif` = 4（`RePKG_Re.Core/Texture/Enums/TexFlags.cs:11`、`RePKG_Re.Core/Texture/Tex.cs:13`）。只有它置位时，读侧才会去消耗帧表（`RePKG_Re.Application/Texture/TexReader.cs:55-56`）。

帧表按 magic 分派，而且分两次：一次为那几个可选的尺寸字段，一次为条目布局（`RePKG_Re.Application/Texture/TexFrameInfoContainerReader.cs:24-74`）。

| Magic | 额外字段 | 帧条目 |
| --- | --- | --- |
| `TEXS0001` | 无 | `ImageId` int32、`Frametime` float，随后六个 int32（`:41-56`） |
| `TEXS0002` | 无 | `ImageId` int32、`Frametime` float，随后六个 float（`:58-74`） |
| `TEXS0003` | `GifWidth`、`GifHeight` int32 | 与 `TEXS0002` 相同（`:30-33`） |

前两种把逻辑上的 GIF 尺寸取自第一帧的 `Width` / `Height`，因为那些表并不存它 —— 注释点名的需要它的消费方是 `TexToImageConverter`（`:80-87`）。

转成 GIF 时按 `ImageId` 分组走帧，所以从同一张源图集裁出的所有帧会一起产出，图集随后释放（`RePKG_Re.Application/Texture/TexToImageConverter.cs:194-197,216-224`）。逐帧来看，裁剪矩形来自帧记录，负的边界用 `Math.Min` / `Math.Abs` 归一，旋转按 `-(atan2(sign(height), sign(width)) - π/4)` 还原并取整到度（`:246-258`）。帧间隔是 `round(Frametime * 100)` 厘秒（`:260`）。量化与 LZW 编码并行分批跑，批数取 `ProcessorCount / 2` 并夹在 `[1, 8]` 之内（`:203-205`），而 `WriteQuantizedFrame` 严格按帧顺序调用（`:270-272`）。帧只支持原始 mipmap 格式；其余任何格式在动手之前就会抛（`:182-184`）。

## 视频纹理

有两个互相独立的信号标示一张视频纹理。头部标志是 `TexFlags.IsVideoTexture` = 32（`RePKG_Re.Core/Texture/Enums/TexFlags.cs:15`）。容器内部，`TEXB0004` 存一个图像格式 int32，再加一个含义为"这是 mp4"的第二个 int32；当格式读出来是 `FIF_UNKNOWN` 且那个标志为 1 时，格式被置为 `FIF_MP4`（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:50-61`）。视频这一位从来没有单独存过的字段 —— 写侧从 `ImageFormat == FIF_MP4` 把它重建出来（`RePKG_Re.Application/Texture/Writer/TexImageContainerWriter.cs:40-41`）。

输出是逐字节直通，前面有一道容器检查作护栏：第 4..12 字节按 ASCII 读出，必须匹配 `ftypisom`、`ftypmsnv` 或 `ftypmp42`（不区分大小写），否则抛 `InvalidOperationException("Expected mp4 magic header")`（`RePKG_Re.Application/Texture/TexToImageConverter.cs:43-55`）。短于 12 字节的载荷过不了同一道检查（`:43`）。校验过的那段字节随后原样返回，流式模式下直接写进调用方的流 —— 注释记着：测试时漏掉这次写出会产生空的 mp4 文件（`:57-60`）。

在两个入口点上，`IsGif` 都优先于 `IsVideoTexture`，所以同时带这两个标志的纹理会转成 GIF；注释说明这个优先级存在的理由是让内容与扩展名保持一致（`:36-37`、`:158-168`）。

## 并行解压缩

一张纹理分两阶段读，而这个切分是有意为之。所有图像先顺序读完，因为 `BinaryReader` 的流位置天然是串行的；那一趟期间解压缩是关着的。只有在此之后，收集到的那些 mipmap 才并行解压（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:78-95`，注释在 `:78-79`、`:102-103`）。

`readPixels = false` 把第二阶段整个短路掉：调用方只收到 mipmap 记录和 null 载荷（`:97-100`），只读探针用的就是这一条（`RePKG_Re.Application/Package/MobilePackageProbe.cs:163`）。`onlyImage` 参数把第一趟收得更窄 —— 没被选中的图像，其载荷直接 seek 跳过（`:87`、`RePKG_Re.Application/Texture/TexImageReader.cs:124-128`），注释给了原因：一张图集里的五级 7680×7560 DXT 若全部解码，会有 1.1 GB 常驻（`:85-86`）。

调度（`:112-145`）：mipmap 多于一条时，走 `SemaphoreSlim` 压着的 `Task.Run`；恰好一条时由一次直接的同步调用解压，省掉线程池的往返。

并行度出自 `TexDecodeParallelism.Resolve`，那是同一个文件里的一个静态类（`:159-188`，公式在 `:170-187`）：

| 输入 | 结果 |
| --- | --- |
| `mipmapCount <= 1` | 1 |
| `Override == 0`（默认值） | `ProcessorCount / 2`，夹在 `[2, 8]` |
| `Override < 0` | 1 |
| `Override > 0` | 就是那个值 |
| 最终 | `min(parallelism, mipmapCount)` |

`Override` 是 `[ThreadStatic]`。说明理由的注释讲清了这次选择：读取链是共享的，把这个值一路传下去意味着改三个接口，而只有分派线程会读它 —— 已经派出去的任务从不回头看它，所以线程池污染不到它（`:151-158`）。设置它的唯一一处是 `MobileTextureMaterializer`，位置就在进入这条链的那个唯一收口点（`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:301-307`），值由 `MobilePackageConverter` 喂进来，那边的注释警告说把 `0` 夹成 `1` 会把 ÷2 这条路塌回串行的速度（`RePKG_Re.Application/Package/MobilePackageConverter.cs:272-279`）。

并行块里的代码注释报告了现行上限背后的实测：并行度原先硬编码为 2，于是一个 8K 图集文件的解压被卡在 2 条道上（读取 1.13 秒）；提到 8 之后是 0.44 秒（−61%）。8 这个上限与 GIF 帧并行度对齐，好让多条批处理工作线程已经在跑时不会超订。注释里写的内存代价很小（8K 图集峰值 +125 MB），因为解码结果本来就要常驻（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:114-118`）。**这些数字出自源码注释，本页未复测。**

## 失败面

| 位置 | 异常 | 起因 |
| --- | --- | --- |
| `RePKG_Re.Application/Texture/TexReader.cs:45,50` | `UnknownMagicException` | `Magic1` / `Magic2` 不是 `TEXV0005` / `TEXI0001` |
| `RePKG_Re.Application/Texture/TexHeaderReader.cs:26` | `EnumNotValidException<TexFormat>` | 头部格式不在枚举里 |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:29` | `EnumNotValidException<TexFormat>` | 传下来的头部格式不在枚举里 |
| `RePKG_Re.Application/Texture/TexImageReader.cs:28` | `EnumNotValidException<TexFormat>` | 同一个格式逐图像再查一遍 |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:76` | `EnumNotValidException<FreeImageFormat>` | 容器格式不在枚举里 |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:39` | `UnsafeTexException` | 图像数超出 `MaximumImageCount` |
| `RePKG_Re.Application/Texture/TexImageContainerReader.cs:63` | `UnknownMagicException` | 容器 magic 在 `TEXB0001`–`TEXB0004` 之外 |
| `RePKG_Re.Application/Texture/TexImageReader.cs:33` | `UnsafeTexException` | mipmap 数超过 32 |
| `RePKG_Re.Application/Texture/TexImageReader.cs:90,95,102` | `UnsafeTexException` | 某个 V4 参数与它期望的常量不同 |
| `RePKG_Re.Application/Texture/TexImageReader.cs:118,121` | `UnsafeTexException` | 载荷跑到流末之外，或超过 250 MB |
| `RePKG_Re.Application/Texture/TexImageReader.cs:152-155` | `InvalidOperationException` | 容器版本没有对应的记录布局 |
| `RePKG_Re.Application/Texture/TexFrameInfoContainerReader.cs:22` | `UnsafeTexException` | 帧数超出 `MaximumFrameCount` |
| `RePKG_Re.Application/Texture/TexFrameInfoContainerReader.cs:36,77` | `UnknownMagicException` | 帧表 magic 在 `TEXS0001`–`TEXS0003` 之外 |
| `RePKG_Re.Application/Texture/TexToImageConverter.cs:71-72,182-184,346-347` | `InvalidOperationException` | 块编码载荷没有解码器；非原始的 GIF 帧；未知的像素类型 |

值得一提的不受支持格式是 `ETC2 RGBA8`：解压器的 switch 没有覆盖它，于是一条 `CompressedETC2RGBA8` mipmap 原样通过、仍是块编码的（`RePKG_Re.Application/Texture/TexMipmapDecompressor.cs:23-37`），而转换器把它当作压缩格式拒掉（`RePKG_Re.Application/Texture/TexToImageConverter.cs:71-72`）。枚举把这件事记为有意 —— 只用于移动端包，可搬运、可写出，没有解码器（`RePKG_Re.Core/Texture/Enums/MipmapFormat.cs:42-46`）。

读取器之上，对一张解析不了的纹理的策略是：这条条目失败，整体继续。`LoadTex` 捕获所有异常，打印 `Failed to read texture` 加上那个异常，然后返回 `null`；调用方随后跳过转换，并且不去碰已经写出去的原始 `.tex`（`RePKG_Re.Cli/Command/ExtractContext.cs:670-691`、`:589-590`，原始写出在 `:574`）。转换阶段的异常按条目捕获，并作为一条 error 事件上报，所以一张坏纹理不会停掉一批（`RePKG_Re.Cli/Command/ExtractContext.cs:609-612`、`RePKG_Re.Cli/Command/Batch.cs:309-312`）。探针把同一条策略表达成一个计数器：读不出来的纹理被当作逐字节复制处理，计进 `Unreadable`（`RePKG_Re.Application/Package/MobilePackageProbe.cs:165-170`）。

## 相关页面

- [TEX 格式](TEX-Format-zh) — 头部、容器与帧表的字节布局
- [纹理编码](Texture-Encoding-zh) — 同一批结构的写侧
- [内存与线程](Memory-And-Threading-zh) — 这条路径周围的内存闸与工作线程数
- [PKG 格式](PKG-Format-zh) — 一条 `.tex` 条目在包里怎么定位
- [测试与已知缺口](Testing-And-Known-Gaps-zh) — 覆盖这条链的往返测试
