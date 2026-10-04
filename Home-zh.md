# 首页

[English](Home) | **简体中文**

这里是 [RePKG_Re](https://github.com/ReZe20/repkg-Re) 的参考手册 —— 一个 Wallpaper Engine
壁纸包解包器与纹理转换器。本 wiki 记录的是代码：字节布局、可被程序调用的 CLI 表面、运行时
关于规模的取值决定，以及格式里那些仍然没被读懂的字段。

[README](https://github.com/ReZe20/repkg-Re/blob/master/README.zh-CN.md) 仍是使用者的入口
—— 每条命令、每个清单键做什么，以它为准。本 wiki 往下走一层，把那些说法钉到实现它们的代码
上。两边不一致时，分歧由该主题的页面显式列出（例子见
[与 README 的分歧](MPKG-Round-Trip-zh)）。

## 取证口径

写于 v0.5.4，源码 `master` 分支 `2300de1`。

引用形式为 `工程/目录/文件.cs:行号`，相对仓库根。某个文件在一节里已经用完整路径出现过之后，
同节后续引用只写短名（例如 `TexImageReader.cs:113-122`）。每个行号都是按该提交下磁盘上的
文件读出来的，一个区间表示"被描述的行为落在这些行之内"。

关于这棵树有一条要交代：写这份 wiki 期间，`RePKG_Re.Cli/Command/Batch.cs` 的 124-170 区间
存在未提交的工作区改动，该文件里的引用是**在这些改动之后**取的。拿干净的 `2300de1` 重新核对
时，只有这一个区间会出现行号漂移。

## 三条入口

**我想用它。** 精确的选项名、默认值与退出码看 [CLI 参考](CLI-Reference-zh)；说明与示例看
README。要用脚本调 `batch`，先读 [批处理协议](Batch-Protocol-zh) —— 一次批处理即使有条目失败也
以 0 退出，所以退出码不能当成功判据。

**我想改它。** 四工程分工、组件装配方式与进程边界看 [架构](Architecture-zh)；一个改动该落在哪个
执行器看 [批处理模式](Batch-Modes-zh)；碰任何会大块分配内存的代码之前看
[内存与线程](Memory-And-Threading-zh)；五产物流水线与那个写在四个文件里的版本号看
[构建、CI 与发布](Build-CI-And-Release-zh)。

**我想知道格式。** 容器看 [PKG 格式](PKG-Format-zh)，`.tex` 条目内部接着看 [TEX 格式](TEX-Format-zh)，
这两种布局的读写管线在 [纹理解码](Texture-Decoding-zh) 与 [纹理编码](Texture-Encoding-zh)。

## 页面

| 页面 | 回答什么问题 |
| --- | --- |
| [架构](Architecture-zh) | 哪个工程允许知道什么；一个 reader 是怎么装配起来的；进程边界在哪、为什么保留 |
| [CLI 参考](CLI-Reference-zh) | 解析器定义的每个选项；逐命令退出码；README 的 CLI 文字与代码在哪里分道 |
| [批处理协议](Batch-Protocol-zh) | 清单键与校验规则；stdout 事件每个字段；调用方该以什么为判据 |
| [批处理模式](Batch-Modes-zh) | 五种模式、各自的执行器与并发上限，以及为什么解包按条目铺开、打包按包提交 |
| [PKG 格式](PKG-Format-zh) | 容器布局；魔数普查；读侧刻意不校验的东西；`dataStart` 的两种互斥含义 |
| [TEX 格式](TEX-Format-zh) | 魔数家族；头部、标志位与枚举；按容器版本分派的 mip 记录；帧容器；哪些字段还没有名字 |
| [纹理解码](Texture-Decoding-zh) | 载荷字节到位图：LZ4 先于 DXT、零拷贝包装、RG88 的通道规则、动画与视频纹理、并行解压 |
| [纹理编码](Texture-Encoding-zh) | 各写入器与三个纹理构建器；直通、DXT、ETC2 的取舍；自己写的 GIF 容器及其 LZW 边界情况 |
| [MPKG 往返](MPKG-Round-Trip-zh) | 正反两向的判据；每个档位开关真正 gate 住什么；只插入的着色器改写；字节一致到哪一步为止；`inspect` 探针 |
| [打包模式](Pack-Mode-zh) | 工程目录到 `.pkg`：什么进包、什么绝不进、提供头部标志的伴生文件，以及为什么不覆盖 |
| [内存与线程](Memory-And-Threading-zh) | 内存闸的预算公式；三个平台各量的是什么内存；cgroup 限额；物理核数；工作集归还 |
| [构建、CI 与发布](Build-CI-And-Release-zh) | 四个 csproj 与 AOT 属性真正所在位置；job 图与判定条件；必须四处同升的版本号 |
| [测试与已知缺口](Testing-And-Known-Gaps-zh) | 每个测试文件盯什么；没有样本资源时怎么造夹具；还有哪些格式字段没人钉死 |

## 各页共用的约定

- 出自某次测量、而本 wiki 没有重测的数字，一律标明，并写明它来自源码注释还是 README 的普查。
- "未校验""未实现""含义未知"照直写。缺一处检查，与有一处检查同样写明。
- 页面只写代码在做的事，不写它该做什么。意见留在提交信息里。
