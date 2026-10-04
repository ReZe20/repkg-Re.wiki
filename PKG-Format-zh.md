# PKG 格式

[English](PKG-Format) | **简体中文**

Wallpaper Engine 包的字节布局，按本仓库读写它的样子记录。除了字段清单之外，这一页还记了三件
只有去读代码才会显出来的事：读侧真正强制校验了格式的哪些部分、两条读路径在"偏移从哪里量起"上
哪里不一致，以及这份"规格"里有多少是靠真实包的普查而不是靠文档撑着的。

`.mpkg`（移动端容器）是同一个格式换了一个 magic 值。一套解析器同时服务两者，这正是 magic 不做
校验的原因。

## 容器布局

| 区段 | 字节 | 说明 |
| --- | --- | --- |
| magic 长度 | int32 LE | 凡是实际遇到过的 magic，这个值都是 8 |
| magic | UTF-8，无 NUL 终止符 | 带长度前缀，读取处 `RePKG_Re.Application/Package/PackageReader.cs:20` |
| 条目数 | int32 LE | `PackageReader.cs:38` |
| 条目表 | entryCount × 行 | `PackageReader.cs:40-51` |
| 数据区 | 载荷，顺序拼接 | 从最后一行之后的第一个字节起 |

表中的一行：

| 字段 | 字节 | 含义 |
| --- | --- | --- |
| 路径长度 | int32 LE | 下面那条路径的 UTF-8 字节数 |
| 路径 | UTF-8 | 包内的完整相对路径，以 `/` 分隔 |
| 偏移 | int32 LE | 该条目载荷的起点，从**数据区起点**量起 |
| 长度 | int32 LE | 载荷大小 |

写出位置：`RePKG_Re.Application/Package/LoosePackageBuilder.cs:126-136`（先写一行、留 8 字节
占位，载荷追加完成之后再回填 —— `LoosePackageBuilder.cs:164`），以及
`RePKG_Re.Application/Package/PackageWriter.cs:41-44`。

本容器里每个长度前缀数的都是 **UTF-8 字节，绝不是 `string.Length`**。写侧用
`Encoding.UTF8.GetByteCount` 落实这一点（`RePKG_Re.Application/Extensions.cs:59-62`），那里的
注释把失效方式说得很直白：`string.Length` 数的是 UTF-16 代码单元，于是一个非 ASCII 的资产名会
让读侧少读，多出来的字节留在流里被当作后面的字段解析 —— 从那一行往后的整张表都变成垃圾，而且
没有任何异常抛出。

## magic 值

没有常量表。每个写入点各自带一个字面量：

- `PKGM0019` — `RePKG_Re.Application/Package/MobilePackageConverter.cs:14`
- `PKGV0018` — `RePKG_Re.Application/Package/PcPackageConverter.cs:21`,
  `RePKG_Re.Application/Package/LoosePackageBuilder.cs:19`
- 同上两个值在 CLI/清单里的默认值：`RePKG_Re.Cli/Command/Pack.cs:52`,
  `RePKG_Re.Cli/Command/BatchManifest.cs:325,352,367`

那四位数字是 Wallpaper Engine 的容器版本。本工具把它们当作不透明标签，有两处证据说明这样做是
安全的：

- 对本地 279 个包做的普查发现，PC 侧 magic 的分布是 `PKGV0023` ×138、`0024` ×62、`0022` ×60、
  `0021` ×12、`0018` ×4、`0019` ×2，**它们之间的条目表布局没有差别**，累积偏移不变式 279/279
  成立（`LoosePackageBuilder.cs:16-18`，维护者实测，本页未复测）。这六个桶加起来是 278，也就是
  说计数里有一个包带的 magic 是这条注释没列出的；读侧没有任何行为依赖这一点。
- 在手机上，`PKGM0016` 与 `PKGM0019` 都被接受；Wallpaper Engine 自己两份都发
  （`MobilePackageConverter.cs:13`）。

所以出厂默认值 `PKGV0018` 是那次普查里第二罕见的取值。这是一个兼容性选择，不是对当前 WE 格式的
表态，`--magic` / `options.pkgMagic` 存在的意义就是覆盖它。

## 读侧强制校验什么 —— 以及不校验什么

校验的：

- 长度前缀不得为负（`RePKG_Re.Application/Extensions.cs:41-42`）。
- 长度前缀不得超过它的上限：路径字段的上限是 `Constants.MaximumNameByteCount` = 1024
  （`Constants.cs:12`，在 `PackageReader.cs:42` 处生效）。`Constants.cs:10-11` 的注释明确说了
  这个界不是文件名合法性检查 —— 它的职责是拦住 `ReadBytes`，别让它按一个损坏头部所声称的数额去
  预分配。5 个包的 288 条条目里实测最长的路径是 108 字节。
- 两种越界都抛 `UnsafePkgException` 而不是截断，因为静默把表的其余部分错开位的正是截断
  （`RePKG_Re.Application/Extensions.cs:44-45`）。

不校验的：

- **magic 从不与任何东西比较。** `PackageReader.cs:20` 把它存下来；没有任何代码读这个字段来做
  判断。惰性路径连那些字节都不看 —— 读出长度就跳过
  （`RePKG_Re.Cli/Command/ExtractContext.cs:255-256`）。
- `entryCount` 没有上限（`PackageReader.cs:38-40`）。损坏的计数是在下游被抓到的：下一次
  `ReadStringI32Size` 跑进垃圾数据，触发上面那几项检查。
- 下面那条尺寸不变式在读取时不检查。

因此把一个 `.mpkg` 改名成 `.pkg` 再对它跑 `extract`，不是读侧的 bug；它就是一个不按 magic 区别
对待的读侧的直接后果。

那条 1024 字节的路径上限只在急切路径上生效。惰性解析函数
（`RePKG_Re.Cli/Command/ExtractContext.cs:251-275`）是同一张表读取的第二份独立实现 —— 每一次
`batch` 都走它（`RePKG_Re.Cli/Command/Batch.cs:217`），`extract --lazy` 也走它
（`ExtractContext.cs:377`）—— 而它把 `pathLen` 直接喂给 `ReadBytes`，既不做负值检查也不做上限
（`RePKG_Re.Cli/Command/ExtractContext.cs:262-263`）。所以上面那道保护只覆盖不带 `--lazy` 的
`extract`，不覆盖批处理与惰性路径。见[测试与已知缺口](Testing-And-Known-Gaps-zh)。

## 两条读路径，两种 `dataStart` 含义

| 路径 | `dataStart` 是 | 位置 |
| --- | --- | --- |
| 急切路径 `PackageReader.ReadFrom` | 绝对流位置 | `PackageReader.cs:25` |
| 同一对象上的 `HeaderSize` | 相对差值（`dataStart - packageStart`） | `PackageReader.cs:17,26` |
| 惰性路径 `ExtractContext.ParsePkgEntriesTable` | 相对于解析开始之处 | `ExtractContext.cs:253,273` |

急切路径随后从 `SeekOrigin.Begin` 定位到 `entry.Offset + dataStart`（`PackageReader.cs:58`），
而那个按条目共用的辅助方法把它拿到的任何 `dataStart` 加上去（`PackageReader.cs:66-68`）。

由此得到的结论，在复用读侧之前值得知道：**急切路径只在包从绝对位置 0 开始时才成立** ——
一个从更大的流里读出的包会被加上两次 `packageStart`，每条条目都会从错的地方取出。当前的调用方
都是在 0 处打开文件流，所以两条路径在实践里一致。

之所以存在两条路径：急切路径把每一份载荷都物化进 `entry.Bytes`（整包驻留内存，
`PackageReader.cs:28-31`），而 `--lazy` 按条目定位、按需读取（`ExtractContext.cs:251-275`），
解析前的扩展名与路径过滤省下 I/O 也正是发生在这里。

## 尺寸不变式

对 `.pkg` 与 `.mpkg` 都精确成立：`header size + Σ entry.Length == file size`
（普查结果见 `LoosePackageBuilder.cs:16-18`）。

写侧在 `LoosePackageBuilder.cs:171-174` 断言它 —— 但要把那两行连着读：`:171` 就在前一行调用了
`SetLength(dataStart + offset)`，所以 `:173` 的那次比较按现在的写法不可能失败。真正成立的保证
来自别处：逐行回填写进去的是追加载荷时量出来的字节数（`LoosePackageBuilder.cs:164`），而
`:140-141` 拒绝构造数据区起点超出 int32 寻址的包。请把 `:173-174` 视为一次尚未落实的"重开并
解析"检查的占位，而不是一项已经在起作用的检查。

## 规模上限

偏移与长度都是 int32，且每条条目的偏移是此前所有载荷长度的累加值（`PackageWriter.cs:28-49`,
`LoosePackageBuilder.cs:143-165`）。因此单个包的载荷不可能超过 2 GiB。这是容器的性质，不是本
工具的性质；它与内存闸给解包设的 4 GiB 在途上限也是两回事（见[内存与线程](Memory-And-Threading-zh)）。

## 条目内容语义

- `PackageEntry` 从存下来的路径派生出 `Name`、`Extension` 与 `DirectoryPath`
  （`RePKG_Re.Core/Package/PackageEntry.cs:14-16`）；输出目录内的目录结构与那条路径对应，除非被
  `-s/--singledir` 压平。
- 解析时只有一种扩展名带语义：`.tex`。`EntryType` 有两个成员
  （`RePKG_Re.Core/Package/Enums/EntryType.cs:3-7`），分类器把小写化的 `.tex` 映射为
  `EntryType.Tex`，其余一切 —— 包括无扩展名 —— 映射为 `Binary`
  （`RePKG_Re.Core/Package/PackageEntryTypeGetter.cs:8-23`）。
- 一条 `.tex` 条目本身又是一个容器，有自己的 magic 链。见 [TEX 格式](TEX-Format-zh)。
- 真实包里既没有 `project.json` 也没有预览图，`png`/`jpg` 条目更是一条都没有；279 个包里观察到
  的扩展名集合是 `json tex frag vert mdl mp3 ttf otf wav ogg flac ttc gif`（`README.md:196-199`，
  维护者普查）。工程目录打包器的那套包含/排除规则就是围绕它建的（[Pack 模式](Pack-Mode-zh)）。

## 相关页面

- [TEX 格式](TEX-Format-zh) —— 嵌在 `.tex` 条目里的那层容器
- [纹理解码](Texture-Decoding-zh) / [纹理编码](Texture-Encoding-zh) —— 像素的进与出
- [Pack 模式](Pack-Mode-zh) —— 从工程目录构造出这个容器
- [MPKG 往返](MPKG-Round-Trip-zh) —— 同一个容器在两个方向上
- [批处理协议](Batch-Protocol-zh) —— 架在它上面的机器可读接口
