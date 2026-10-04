# 纹理编码

[English](Texture-Encoding) | **简体中文**

这一页讲 `.tex` 的写侧：一张位图、一个编码好的图像文件，或一个 GIF 源 → 一个 TEX 容器的字节。它讲哪个组件拥有哪个决定、每个写出器必须守住哪些不变式，以及这个版本里真实存在的能力缺口。
字段级的字节布局在 [TEX 格式](TEX-Format-zh) 里，这一页不重复它们。

## TexWriter：只做校验与编排

`TexWriter.WriteTo` 做三件事：校验它被交出的那个对象上的两个 magic 字符串、把它们写出去，然后按文件顺序委托三个区段 —— 头部、图像容器，以及仅在 `IsGif` 置位时才写的帧表（`RePKG_Re.Application/Texture/Writer/TexWriter.cs:37-56`）。它与 `TexReader.ReadFrom` 逐区段互为镜像。

那两处 magic 校验是输入校验，不是流解析：调用方只有在交出 `Magic1`/`Magic2` 不正确的 `ITex` 时才会失败（`:42-46`）。`TexWriter.Default` 按读侧同样的方式组装这条链，每次 `get` 都新分配组件，而不是缓存一个单例（`:24-35`）；这些组件走构造函数注入。

| 层 | 类 | 职责 |
| --- | --- | --- |
| 文件 | `TexWriter` | magic、区段顺序、`IsGif` 门控 |
| 头部 | `TexHeaderWriter` | 那七个头部字段（`RePKG_Re.Application/Texture/Writer/TexHeaderWriter.cs:14-20`） |
| 容器 | `TexImageContainerWriter` | magic、图像数、按版本区分的尾部字段 |
| 图像 | `TexImageWriter` | mipmap 数、按版本区分的记录布局 |
| mipmap | `TexMipmapCompressor` | 可选的 LZ4；从不改动格式 |
| 帧 | `TexFrameInfoContainerWriter` | TEXS0001/2/3 表 |

## mipmap 记录：三个写出器，按版本选定

`PickMipmapWriter` 按容器版本分派（`RePKG_Re.Application/Texture/Writer/TexImageWriter.cs:80-98`），图像写出器在记录循环前面加上 mipmap 计数（`:16`）。

| 版本 | 行为 |
| --- | --- |
| V1 | 直接拒绝带 LZ4 压缩的 mipmap，然后是宽、高、载荷（`:24-39`）。V1 没有标志字段，所以压缩过的载荷读不出来 |
| V2 / V3 | 宽、高、LZ4 标志、`DecompressedBytesCount`、载荷（`:41-54`） |
| V4 | `1`、`2`、空的 `conditionJson`、`1`，然后是 V2/V3 那些字段（`:61-78`） |

只有 `TEXB0004` + `FIF_MP4` 才会走到 V4，因为读侧把其他每一个 `TEXB0004` 都降级成了 `Version3`（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:69-73`）；写出器的注释写明了这个不对称（`RePKG_Re.Application/Texture/Writer/TexImageWriter.cs:91-93`）。V4 开头那四个参数没有官方文档。方法注释记录了它们的值是怎么确定下来的：读侧在每一个真实的官方包里都观察到 `1 / 2 / "" / 1`，而另一份独立实现对着官方样例逐字节复刻出了同一套布局（`:56-60`）。它们的*含义*仍未确认 —— 见 [纹理解码](Texture-Decoding-zh) 里读侧那条 FIXME。

载荷长度从不作为参数传进来。每个写出器都从 mipmap 提供的那条流上取它 —— `writer.Write((int) stream.Length)` —— 并在把流拷进基础流之前调用 `writer.Flush()`（`:33-38`、`:48-53`、`:72-77`）。这次 flush 是必需的，因为 `BinaryWriter` 有缓冲，所以不 flush 就先写长度再写字节，会把这两者的顺序颠倒。接口暴露的是 `GetBytesStream()` 而不是字节数组（`RePKG_Re.Core/Texture/Interfaces/Data/ITexMipmap.cs:14`），这就是长度被量出来而不是被声明出来的原因。

## 容器尾部：按 magic 分支，不按版本分支

`TexImageContainerWriter` 写出容器 magic 与图像数，然后按 `Magic` 选取尾部字段（`RePKG_Re.Application/Texture/Writer/TexImageContainerWriter.cs:25-46`）。这是写侧唯一一处刻意**不**使用那些 mip 写出器所用的版本字段的地方。

原因在 `:25-27` 的注释里：一次读取之后，一个不是 mp4 的 `TEXB0004` 容器仍然保留 `Magic = "TEXB0004"`，而 `ImageContainerVersion` 已被降级为 `Version3`。尾部若按版本分支，容器里就会少掉一个 int32，其后每一条 mipmap 记录都会错位。所以这两处分支刻意按不同的东西取键，一个往返回来的包还能保持正确，靠的就是这一点。

为 `TEXB0004` 写出的 `isVideoMp4` 字段没有任何地方存着它 —— 它是从 `ImageFormat == FIF_MP4` 正向推出的，正是读侧那次推断的反向（`:40-41`，读侧在 `RePKG_Re.Application/Texture/TexImageContainerReader.cs:50-61`）。

帧表写出器同样按 magic 分支，`TEXS0003` 在记录之前写那两个尺寸字段（`RePKG_Re.Application/Texture/Writer/TexFrameInfoContainerWriter.cs:18-34`、`:57-63`）。

## 三个构造器，三份活

构造器把一个源转成一整个 `.tex` 字节数组。它们的差别在于产出的是什么，而这是能力上的差别，不是偏好。

| | `PassthroughTexBuilder` | `DxtTexBuilder` | `Etc2Encoder` |
| --- | --- | --- | --- |
| 产出 | `TEXB0004` + `Version3` | `TEXB0002` + `Version2` | 只有原始块字节，没有容器 |
| `imageFormat` | `FIF_PNG` / `FIF_JPEG` | `FIF_UNKNOWN` | 不适用 |
| 头部 `Format` | 恒为 `RGBA8888` | `DXT1` / `DXT3` / `DXT5` | 不适用 |
| mip 链 | 1 级 | 完整链，逐级减半到 4×4 | 在单个块上工作 |
| LZ4 | 关闭，`DecompressedBytesCount = 0` | 逐级，取更优者 | 不适用 |
| 载荷 | 图像文件自己的字节 | 新编出的块 | 新编出的块 |
| 调用方 | `LoosePackageBuilder`（pack） | 带 `--dxt` 的 `LoosePackageBuilder` | `MobileTextureMaterializer`（mpkg） |

### PassthroughTexBuilder：载荷不被重新编码

"直通 blob" 的意思是，mipmap 的载荷**就是源 PNG 或 JPEG 文件的那些字节**，原样拷贝、不作修改；既不解码任何东西，也不重新编码任何东西。TEX 里其余一切都围着那个 blob 构造出来。`RePKG_Re.Application/Texture/PassthroughTexBuilder.cs:84-131` 就是整个构造过程。

类注释解释了这条路到底为什么存在，而且它给的是证据而不是规范：扫过 279 个真实包、其中 8152 条 `.tex` 条目，找到 1348 条 PNG 直通条目（`imageFormat = 13`）和 77 条 JPEG 直通条目（`imageFormat = 2`），所以把一张编码好的图像放进 TEX 是 Wallpaper Engine 自己就在导出的一种形态（`:14-18`）。同一条注释也说了代价 —— 一张 4K RGBA 图不压缩约 33 MB，作 DXT5 约 8 MB —— 并点名了后来由 `DxtTexBuilder` 补上的那块缺口（`:19-20`）。

哪些字段是从真实包里抄来的，`:22-34` 逐条列着：头部 `Format` 恒为 `RGBA8888`（观察到的是 1348/1348，尽管载荷是 PNG）；`TextureWidth`/`TextureHeight` 取图像的实际尺寸，因为 1076/1348 条真实条目满足 `tex == img`，剩下 272 条看不出可复得的取整规则；`DecompressedBytesCount` 与 LZ4 标志都是 0，因为这两个字段只在标志为 1 时才会被读；而且只发一级 mip，因为真实链的级数是 1/3/4/5/9、找不到规律，猜重采样核得到的纹理近看看着对、一缩小就是错的。`UnkInt0` 写为 0：Wallpaper Engine 在那儿放的是某种近似平均色的东西，但字节序和算法都没被复刻出来（`:31-33`）。

扩展名白名单是 PNG、JPG、JPEG —— 只有这些，因为只有这两个有真实包先例；BMP、TGA 和 WebP 为 `FreeImageFormat` 所认识，但不被接受，注释说明猜错的症状是整张纹理不显示（`:37-49`）。不在名单上的源被交回调用方逐字节照搬。尺寸来自 `Image.Identify`，它只读图像头部；尺寸定不出来的图像会让这次构造失败，而不是靠猜，因为宽和高是头部字段（`:55-79`）。

### DxtTexBuilder：一个带 mip 链的真块编码器

这条路发出 `TEXB0002` + `Version2` + `FIF_UNKNOWN` 和块编码过的载荷，这是真实包里的多数形态 —— 它的类注释引的头部格式分布，是同样那 8152 条条目里 DXT5 3364 / RGBA8888 2299 / R8 2037 / RG88 307 / DXT1 110 / DXT3 38（`RePKG_Re.Application/Texture/DxtTexBuilder.cs:13-32`）。

mip 链的第 0 级来自解码后的源，其后每一级都从*上一级*减半，用 ImageSharp 的 `Box` 重采样器，到 4×4 停 —— 那是最小的完整 DXT 块（`:91-121`）。注释明确说，这里不主张与 Wallpaper Engine 的链一致，只主张自洽、任何 V2 + LZ4 + DXT 读取器都能读（`:21-23`）。每一级都跑一次 LZ4，压缩没能让它变小时就保留原始字节，这与 Wallpaper Engine 的做法一致（它对 DXT 载荷普遍会压，但不会压一张 180×180 的图标）（`:129-144`）。

拒绝一律是 `ArgumentException`，所以调用方可以回落：目标格式不是 DXT（`:48-49`）、标志里有 `IsGif` 或 `IsVideoTexture`（`:50-51`）、源图是多帧（`:55-56`），以及任何小于 4×4 的（`:60-61`）。帧表在这个版本里刻意没有实现，注释说它做个半成品比不做更糟（`:27-28`）。

与解码器之间的契约被写成一条正确性的底线：产出必须能经 `TexReader.Default` 读回来，且每一个 DXT 级都解码成 RGBA —— `DxtTexBuilderTests` 断言的就是这一条（`:30-31`）。

两个构造器之间的路由住在 `LoosePackageBuilder.TryEncode`：设了 `--dxt` 时先试块编码，失败则带一条说明回落到直通；没设时只尝试直通，而两者都处理不了的源以未转换的状态进包，并带一条警告（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:395-431`）。这次回落按设计不是静默的 —— 注释记着：指望全是 DXT、却静默产出一堆 PNG，那种情况没法诊断（`:400-401`）。

### Etc2Encoder：量出来的位布局，以及一处写明在案的缺口

`Etc2Encoder` 把 RGBA8 转成 ETC2 RGBA8（格式 5），每个 4×4 块 16 字节、每像素 1 字节（`RePKG_Re.Application/Texture/Etc2Encoder.cs:26-31`）。`DecompressedBytesCount` 必须写成 `width * height * 1`，不是 `width * height * 4` —— 注释专门点了这一条（`:30`）。`EncodeRgba8` 要求两个维度都是 4 的倍数，且输入长度为 `w*h*4`（`:92-98`）。

这套位布局是一比特一比特探参考解码器探出来的，不是从规范上抄的；类注释点名了这种路子所避开的两处具体错误（第 3 字节上的一个比特偏移，以及一处转置过的选择子顺序，症状是与参考只有 0.796 的相关性）（`:8-11`）。

**这个版本发不出该格式的某几部分。** 注释列出了刻意不产出的东西（`:21-24`）：

| 不产出 | 原因，以及代价 |
| --- | --- |
| `flip = 1`（水平子块划分） | 比特序只在 `flip = 0` 下量过；在 Wallpaper Engine 自己的块里很少见（百万分之 191） |
| `T`、`H`、`Planar` 模式 | 块大小与 individual/differential 相同，所以只损失渐变质量；实测最差通道误差在平滑渐变块上是 17 |

这是真实的表达力缺口，不是格式上的选择：碰到这样的块，编码器就只能用 individual 与 differential 两种模式。调用方只在一次缩小之后才走到 ETC2，而那次缩小会把尺寸向上补到 4 的倍数、且从不在 ÷1 下编码，所以进到这个编码器的那些尺寸总是块对齐的（`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:225-233`）。

## GifWriter：一个手写的 GIF89a 容器

`GifWriter` 自己写 GIF89a —— 头部、逐帧的 Graphic Control Extension、本地调色板，以及一条 LZW 位流 —— 只从 ImageSharp 取量化这一步（`RePKG_Re.Application/Texture/GifWriter.cs:172-181`）。原因是内存：帧一次写一帧、写完就把像素丢掉，所以峰值用量是一张帧位图加一个量化结果；而 ImageSharp 的编码器要求 N 帧全部先常驻，注释在一段 8K 140 帧的动画上量出这两者差一个数量级（`:174-176`）。

| 部件 | 作用 |
| --- | --- |
| `QuantizedFrame`（`:17-51`） | 调色板的 RGB 字节、像素索引、透明度、延时，外加预先编码好的 LZW 流 |
| `LzwFrameEncoder`（`:59-169`） | 每个并行槽位一个实例，各自带着自己的 2 MB 字典 |
| `GifWriter`（`:182-346`） | 容器头部、`QuantizeFrame`、`WriteQuantizedFrame`、结束标记 |

量化用的是 ImageSharp 的 `OctreeQuantizer`，颜色数上限 256（`:207-221`），而只有当像素类型确实带 alpha 时才会去扫透明度，因为动画纹理通常是 R8/RG88、没有 alpha（`:223-243`）。`WriteQuantizedFrame` 发出 disposal method 为 1 的 GCE、带本地调色板的图像描述符，然后把 LZW 流切成每块至多 255 字节发出（`:272-311`）。`Finish` 写出 `0x3B` 结束标记，并且也从 `Dispose` 里被调用（`:325-338`）。

把 `LzwFrameEncoder` 拆出来是为了并行：字典还住在 `GifWriter` 实例上的时候，写入阶段每一帧都必须串行编码，140 帧量到 1.29 秒 —— 占那个文件运行时长的 22%（`:53-57`）。又因为编码器的输出缓冲会在下一次调用时被复用，一个 `QuantizedFrame` 的流只有效到下一次 `Encode` 之前，这就是上一批必须完全写出之后才能编码下一批的原因（`:41-50`、`RePKG_Re.Application/Texture/TexToImageConverter.cs:240-242`）。

### 码宽的差一错误

这是整个文件里最尖的一处坑。GIF 的 LZW 解码器**不会**为清除码之后的第一个码创建字典条目，所以解码器的字典总是比编码器的那份晚一条。编码器若在 `nextCode > maxCode` 时加宽码长，它就会早一个码切换，其后流里的每一个比特都错位一位。

因此那个条件被晚一条地写出来，注释说的正是这条推理（`RePKG_Re.Application/Texture/GifWriter.cs:144-147`）：

```csharp
// 码宽切换与解码端同步:编码端字典比解码端多 1 条
// (解码端对 clear 后第一个码不创建条目,编码端第一个未找到即分配),
// 因此加宽条件晚 1 个条目:nextCode > maxCode + 1。
if (codeSize < 12 && nextCode > maxCode + 1)
```

读作：「码宽切换与解码端同步：编码端字典比解码端多 1 条（解码端对 clear 之后第一个码不创建条目，编码端第一个未找到即分配），因此加宽条件晚 1 个条目：`nextCode > maxCode + 1`。」

整个修复就是那个 `+ 1`。字典写满那条路用的是不加延后的比较，它发出一个清除码并重置状态（`:152-159`）。码长上限 12 与初始 `codeSize = minCodeSize + 1` 都出自同一个块（`:80-84`）。

## 压缩器只搬字节，它不改格式

`TexMipmapCompressor` 拒绝任何目标格式与 mipmap 当前格式不一致的请求 —— "Changing mipmap format is not yet supported"（`RePKG_Re.Application/Texture/Writer/TexMipmapCompressor.cs:17-18`）—— 也拒绝压缩一条已被标记为 LZ4 压缩过的 mipmap（`:15`）。它唯一真正做的事是 `LZ4Compress`：编码进一块 `MaximumOutputSize` 的缓冲，按实际压缩后的大小裁短，然后把 `DecompressedBytesCount` 设为原始长度、替换 `Bytes`、并翻转 `IsLZ4Compressed`（`:23-39`）。

由此有两个后果。想要换格式的调用方必须自己把编码做掉 —— 这正是 `DxtTexBuilder` 在调用压缩器之前做的事，它把块格式本身作为目标传进去，于是那道检查成了空转（`RePKG_Re.Application/Texture/DxtTexBuilder.cs:129-137`）。另外 `LZ4Compress` 可能返回一块*比输入更大*的缓冲，这就是每个调用方都比较长度并回退的原因（`RePKG_Re.Application/Texture/DxtTexBuilder.cs:134-144`）。

## 写侧自检

`LoosePackageBuilder` 在写条目表时记下每一行的位置，数据追加完之后回填偏移与长度，然后把文件截到 `dataStart + offset`，并断言截出来的长度仍等于那个值（`RePKG_Re.Application/Package/LoosePackageBuilder.cs:130-174`；检查本身是 `:171-174`）。它也拒绝写出一张数据区起点超出 `int32` 寻址的条目表（`:139-141`），并拒绝构造一个空的计划（`:120-121`）。

读侧没有对应的一处。`PackageReader` 相信声明的名字长度、偏移与条目长度，而 `ReadBytes` 在流末返回一个短数组，什么也不抛（`RePKG_Re.Application/Package/PackageReader.cs:36-61`）。所以这条不变式是单向的：它只对由本仓库写出的文件被证明过。对来自外部或被截断的包，[纹理解码](Texture-Decoding-zh) 列的是 TEX 这一层真正强制的那些上限 —— 图像数、mipmap 数，以及载荷长度对 250 MB 上限和流末两头的比对。

## 相关页面

- [纹理解码](Texture-Decoding-zh) — 读侧，以及这些写出器必须满足的往返契约
- [TEX 格式](TEX-Format-zh) — 字段级的字节布局
- [打包模式](Pack-Mode-zh) — `pack` 在两个 TEX 构造器之间做选择的地方
- [MPKG 往返](MPKG-Round-Trip-zh) — 消费 `Etc2Encoder` 的那个物化器
- [测试与已知缺口](Testing-And-Known-Gaps-zh) — 往返覆盖，以及上面那些已知缺口
