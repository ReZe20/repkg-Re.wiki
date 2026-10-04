# 内存与线程

[English](Memory-And-Threading) | **简体中文**

这一页讲 `batch` 怎么决定它的工作线程数、它允许这些工作线程持有多少在途内存、
每个操作系统上那个"空闲内存"的数字是从哪来的，以及在壁纸交界处它会归还什么。
闸本身在 `RePKG_Re.Cli/Helper/MemoryGate.cs`，其余部分是
`RePKG_Re.Cli/Command/Batch.cs` 与 `RePKG_Re.Cli/Helper/` 里的配套管线。闸实例只在
一个地方被构造，`RePKG_Re.Cli/Command/Batch.cs:132`，位于 `BatchRunner` 内部 ——
也就是 `mode: extract` 那个执行器。`mpkg`、`pkg`、`pack` 与 `inspect` 这几个模式在
`BatchRunner` 被构造之前就已经分派完了（`RePKG_Re.Cli/Command/Batch.cs:55-90`），从不
咨询闸，而是靠给自己的工作线程数设上限来约束内存。

## 闸的预算

预算是每次申请尝试都重算一遍，而不是存下来的：
`budget = min(available_physical_bytes * 0.7, 4 GiB)`，其中这个比例取自构造器默认值
（`RePKG_Re.Cli/Helper/MemoryGate.cs:36`），封顶值是 `MaxGateBudget`
（`RePKG_Re.Cli/Helper/MemoryGate.cs:24`），两者在 `:87` 处合并。这个比例说的是转换工作
可以从系统报告的可用量里索取多少；剩下的留给进程自身、系统缓存和其他程序
（`RePKG_Re.Cli/Helper/MemoryGate.cs:35`）。

`RePKG_Re.Cli/Helper/MemoryGate.cs:19-23` 的类注释给了三条理由，
说明为什么只有比例项本身不够：上限约束的是在途的转换缓冲，按每张 4K
纹理约 250-400 MB 计，也就是大约 10-13 条并发转换（本页未复测）；
纯比例的预算在大内存机器上永远不设防，因为一台 32 GB 的机器会给出约
22 GB，超过进程可能需要的量；而没有上限时，16 条或更多并发转换会把进程
推进 10 GB 量级。

`README.md:31-33` 把同一个封顶值记为没有 32 位构建的原因：32 位地址空间
兑现不了 4 GiB 的在途上限，所以这样的运行会在解码器里抛
`OutOfMemoryException`，而不是退让。

## 采样

| 方面 | 行为 | 源码 |
| --- | --- | --- |
| 首次采样 | 在 `Start()` 里同步取一次，所以工作线程启动时预算永远不会是 0 | `RePKG_Re.Cli/Helper/MemoryGate.cs:45-50` |
| 后台采样线程 | 一条 `IsBackground` 线程，每 `pollIntervalMs` 读一次，默认 500 ms | `RePKG_Re.Cli/Helper/MemoryGate.cs:36`、`:58-65` |
| 读取失败 | 返回 0，按"没有新消息"处理：保留上一次的读数，不清零 | `RePKG_Re.Cli/Helper/MemoryGate.cs:67-76` |
| 停止 | 标志位加 1 s 的 join 宽限（`RePKG_Re.Cli/Helper/MemoryGate.cs:52-56`），从 `finally` 里调用（`RePKG_Re.Cli/Command/Batch.cs:157-160`） | 同上 |

保留上一次的读数是有意为之（`RePKG_Re.Cli/Helper/MemoryGate.cs:70-73`）：0 是
约定的"查询失败"信号，所以真正耗尽的机器绝不能报 0 —— 这就是 cgroup 那条路
把非正的余量钳到 1 字节的原因（`RePKG_Re.Cli/Helper/CgroupLimits.cs:166-173`）。
如果没有任何一次读取成功，缓存值就停在 0，预算也停在 0，每一条预订都会一路落到
下文的超时路径上。

## 预订与释放

`TryAcquire(estimatedBytes)` 跑的是一个乐观的加-检-回滚循环：把估算值加到在途总量
上，总量仍在预算之内就把它保留，否则减回去并睡 20 ms。100 次尝试之后 —— 约 2 s ——
它返回 `false`，调用方在**没有**预订的情况下继续往下走
（`RePKG_Re.Cli/Helper/MemoryGate.cs:83-95`，常量在 `:16-17`）。

超时即放行是一个有意的设计选择，`RePKG_Re.Cli/Helper/MemoryGate.cs:9` 与
`RePKG_Re.Cli/Helper/MemoryGate.cs:80` 都写明了：闸是预防性的，所以一把卡住的
闸不能把整趟运行锁死，而超时的最坏情况就是有闸之前的那套行为。乐观循环允许
的那点超出量由一条条目的估算值兜住（`RePKG_Re.Cli/Helper/MemoryGate.cs:81`），
而 `Release` 就是同一个原子减法（`:97`）。

逐条目的估算是一条基于*压缩后*存储长度的体量启发式，因为压缩率未知而刻意放宽：
`len <= 0` 给 32 MiB，否则 `clamp(len * 64, 8 MiB, 384 MiB)`
（`RePKG_Re.Cli/Command/Batch.cs:315-326`）。只有真正会被转换的 `.tex` 条目才过闸
（`RePKG_Re.Cli/Command/Batch.cs:268-278`）；其余一切都走
`RePKG_Re.Cli/Command/Batch.cs:270-275` 那条没有防护的路径，`--no-tex-convert`
之下的 `.tex` 条目也算在内。条目类型只由扩展名决定
（`RePKG_Re.Core/Package/PackageEntryTypeGetter.cs:8-23`，两值的 `EntryType` 在
`RePKG_Re.Core/Package/Enums/EntryType.cs:3-7`）。

这道分界在源码里有交代，见 `RePKG_Re.Cli/Helper/MemoryGate.cs:12` 与
`RePKG_Re.Cli/Command/Batch.cs:268`：转换产生的 ImageSharp 位图才是内存的去处，
而原始字节复制是按字节计量的，并且已经被工作线程数约束住了 —— 每个工作线程至多
一条条目的缓冲（`RePKG_Re.Cli/Command/Batch.cs:99-104`）。给原始复制也上闸，只会
给上千次小写入各加约 2 s 的停顿，换不到任何保护。队列刻意不设上限，因为它每条
条目只装约 100 字节的元数据、不装载荷（`RePKG_Re.Cli/Command/Batch.cs:124-127`），
而且读到的字节在条目写出之后就立刻丢掉（`RePKG_Re.Cli/Command/Batch.cs:306`）。

## "可用内存"是从哪来的

`RePKG_Re.Cli/Helper/SystemInfo.cs` 是三个 partial 文件之上的门面，在调用时由
`OperatingSystem.IsWindows()` / `IsLinux()` / `IsMacOS()` 分派
（`RePKG_Re.Cli/Helper/SystemInfo.cs:33-39`），而不是靠 `#if`。

| 平台 | 空闲内存 | 工作集归还 | 源码 |
| --- | --- | --- | --- |
| Windows | `GlobalMemoryStatusEx` → `ullAvailPhys`；false 或异常 → 0 | `SetProcessWorkingSetSize(handle, -1, -1)` | `RePKG_Re.Cli/Helper/SystemInfo.Windows.cs:24-26`、`:32-43`、`:45-56` |
| Linux，宿主侧数字 | `/proc/meminfo` → `MemAvailable`（kB × 1024）；否则 `sysinfo(3)` → `freeram * mem_unit`；否则 0 | `malloc_trim(0)`，失败被吞掉 | `RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:54-75`、`:77-98`、`:100-110` |
| Linux，容器侧数字 | cgroup v2/v1 余量，然后两个数字里更低的那个胜出 | 同上 | `RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:41-52` |
| macOS | 总量与页大小来自 `sysctl(CTL_HW, HW_MEMSIZE)` / `(CTL_HW, HW_PAGESIZE)`；页数来自 Mach 的 `host_statistics64(HOST_VM_INFO64)`；可用 = total − (active + wired + compressor) × page size | 什么都不做 | `RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:25-27`、`:80-89`、`:91-118` |
| 其余任何平台 | 0 | 什么都不做 | `RePKG_Re.Cli/Helper/SystemInfo.cs:38`、`:62` |

`MemAvailable` 更受偏爱，因为它包含可回收的页缓存，在含义上也最接近
`ullAvailPhys`；`sysinfo(3)` 的 `freeram` 只数完全空闲的页，在缓存已经热起来的机器
上会大幅低报，所以它只是一个回落项（`RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:7-11`）。
macOS 那个公式排除了 active 页与 wired 页，因为它们正在被用且不可换出，也排除了
compressor 页，因为那些页装的是压缩后的内容；在内存压缩开着的时候，
`free + inactive` 会高报（`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:6-7`、`:105-106`）。
只有 Linux 会去查 cgroup（`RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:46-52`）。

**运行时分派是不是意味着一份二进制到处都能用？** 只算一半。三个 partial 文件都编进
同一个程序集（`RePKG_Re.Cli/Helper/SystemInfo.cs:16`），所以一份框架依赖的构建 ——
`dotnet RePKG_Re.dll` —— 确实在三个系统上都能跑，而这份可移植性正是来自在运行时
选分支。它不是产出 AOT 构件的那条路：那些构件无论如何都是逐 RID 的，因为每个
配置文件都把 `RuntimeIdentifier`、`SelfContained` 与 `PublishAot` 钉死了
（`RePKG_Re/Properties/PublishProfiles/AotLinuxX64.pubxml:11-14`），而 NativeAOT
不能交叉编译，这就是发布五份二进制的原因（`README.md:26-30`）。
`OperatingSystem.Is*()` 这道判断买到的东西是：裁剪器可以整体丢掉非目标平台的
P/Invoke 方法（`RePKG_Re.Cli/Helper/SystemInfo.cs:30-32`）。`:14` 的注释给出了 `#if`
的反面理由：在没有 RID 的框架依赖构建里，那些符号是未定义的，所以条件编译会
悄悄把错的分支编掉。

三个都不匹配的平台返回 0，而 0 是这样往下传的：`Sample()` 会忽略它
（`RePKG_Re.Cli/Helper/MemoryGate.cs:74-75`），`_availPhys` 停在初始的 0，预算就是 0，
没有任何预订能成功，每条 `.tex` 等约 2 s 之后在不设闸的情况下被处理。没有任何东西会失败。

## macOS：退出码显示不出来的那种失败

只要任何一步不可得 —— `hw.memsize`、`hw.pagesize`、一个不合情理的页大小、或者
那次 Mach 调用 —— `AvailablePhysicalMacOS()` 就返回 0
（`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:95-103`），出现绑定异常时也一样（`:111-117`）。
预算为 0 并不会停下活儿：闸等 100 × 20 ms 然后把条目放过去，所以唯一的症状是每次
纹理转换白丢约 2 s。文件头记录说这件事已经发生过两次，原因各不相同，而且两次都是
"不会自我报告的错误"（`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:18-22`；修复提交 `59ddef3`）。

正因如此，macOS 的 CI 判据不是"`--help` 没崩"：它断言的是一个非零读数，而且其
来源字符串恰好是 `sysctl+mach`，靠 `.github/workflows/ci.yml:182-189` 处的
`grep -qE 'avail=[1-9][0-9]*MB \(sysctl\+mach\)' gate-probe.log`，发布工作流在
`.github/workflows/release.yml:99-109` 又抄了一遍。同一条"断言数字，而不是断言
退出码"的规则也用在 ARM 任务上，那里的来源候选更宽
（`.github/workflows/ci.yml:91-98`、`.github/workflows/release.yml:166-173`），也用在
win-arm64 上对着 `GlobalMemoryStatusEx`（`.github/workflows/release.yml:227-234`）。

为了让 0 能自我解释，macOS 上每一条失败路径都会把自己的定位信息 —— 失败的那个
名字、`rc`、`errno`、报出的长度，或者异常类型 —— 写进来源字符串，而不是把它留在
`sysctl+mach`（`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:122-149`、`:151-170`，由
`:174-175` 渲染出来），于是那一行读作 `avail=0MB (sysctl+mach failed: …)`。真正耗尽
内存的机器会被钳到 0 且不带失败标记，这就让 `avail=0MB (sysctl+mach)` 在"全用光了"
和"没量出来"之间留着歧义（`RePKG_Re.Cli/Helper/SystemInfo.MacOS.cs:108-109`）。
## cgroup 限额

`RePKG_Re.Cli/Helper/CgroupLimits.cs` 只解析文件，不发起任何系统调用；挂载根与
`/proc/self/cgroup` 路径两者都是可注入的参数，正因如此
`RePKG_Re.Tests/CgroupLimitTests.cs` 才能从一个临时目录覆盖整张判定表
（`RePKG_Re.Cli/Helper/CgroupLimits.cs:11-12`、`:22-23`）。

| 项 | v2 | v1 | 源码 |
| --- | --- | --- | --- |
| 内存限额 | `memory.max`，当 `high` 更小时由 `memory.high` 收紧 | `memory.limit_in_bytes` | `RePKG_Re.Cli/Helper/CgroupLimits.cs:42-52`、`:54-59` |
| 已用内存 | `memory.current` | `memory.usage_in_bytes` | 同上面各行 |
| "无限" | 非数字（`max`）过不了数字扫描 | `9223372036854771712` 一类的哨兵值；高于 1 PiB（`UnlimitedFloor = 1L << 50`）的任何值都算无限 | `RePKG_Re.Cli/Helper/CgroupLimits.cs:25-29`、`:56-57`、`:188-195` |
| CPU 配额 | `cpu.max`，`"<quota> <period>"` | `cpu.cfs_quota_us` / `cpu.cfs_period_us`，在 `cpu/` 或 `cpu,cpuacct/` 下 | `RePKG_Re.Cli/Helper/CgroupLimits.cs:75-97` |
| 由配额得出的核心数 | `ceil(quota / period)`，最小 1 | 同一个辅助方法 | `RePKG_Re.Cli/Helper/CgroupLimits.cs:156-164` |

`memory.high` 是一道软上限 —— 超过它是被限流而不是被杀掉 —— 但它更严，所以更严的
那个数字胜出（`RePKG_Re.Cli/Helper/CgroupLimits.cs:47-49`）。把带小数的配额向上取整
而不是向下，正是这一点让 `--cpus=0.25` 不会产出零个工作线程
（`RePKG_Re.Cli/Helper/CgroupLimits.cs:66-67`）。当用量已经超过限额时，余量被钳到 1
字节而不是 0，因为 0 在上游的含义是"查询失败"，否则闸恰在该停止信任宿主读数的
时候，还会继续信任一个过期的读数（`RePKG_Re.Cli/Helper/CgroupLimits.cs:166-173`）。

层的顺序是先查自己那一层 cgroup，再查挂载根
（`RePKG_Re.Cli/Helper/CgroupLimits.cs:103-112`，理由在 `:14-18`）：在带 cgroup
命名空间的容器里，两条路径是同一个文件，但在 `systemd-run --scope`、WSL 的
`init.scope` 或 `cgroupns=host` 之下，限额坐在中间某一层上，而只读根会报 `max`。
解析器取第一个报出真实限额的层，不再往上走，因为内核强制的就是叶子那一层；它按
第一个和最后一个冒号切分 `/proc/self/cgroup`，因为路径里可能出现冒号
（`RePKG_Re.Cli/Helper/CgroupLimits.cs:114-142`）。

## 物理核心，而非逻辑核心

默认的工作线程数就是物理核心数，因为超线程给 ImageSharp 转换加不出吞吐，却要把
内存翻倍 —— 每条线程一张位图，4K 时每张约 250-400 MB（本页未复测），依据是
`RePKG_Re.Cli/Helper/ProcessorInfo.cs:8-14`。

| 平台 | 方法 | 回落 | 源码 |
| --- | --- | --- | --- |
| Windows | `GetLogicalProcessorInformation`，数 `Relationship == RelationProcessorCore` | `Environment.ProcessorCount` | `RePKG_Re.Cli/Helper/ProcessorInfo.cs:74-107`、`:55-56` |
| Linux | `/sys/devices/system/cpu/cpu[0-9]*/topology` 下互不相同的 `thread_siblings_list` 根，然后取它与 cgroup CPU 配额里更严的那个 —— 之所以显式去查配额，是因为 sysfs 列的是宿主机的核心，而运行时自己对 `Environment.ProcessorCount` 的收窄并不被依赖 | `Environment.ProcessorCount` | `RePKG_Re.Cli/Helper/ProcessorInfo.cs:111-144`、`:34-45`、`:9-11` |
| macOS | 无 —— 不存在稳定的 sysctl 度量 | `Environment.ProcessorCount` | `RePKG_Re.Cli/Helper/ProcessorInfo.cs:13`、`:52` |

## 工作线程数：优先级顺序与各执行器的上限

定档只发生一次，在 `RePKG_Re.Cli/Command/Batch.cs:39-47`：

| 顺位 | 取值 | 条件 |
| --- | --- | --- |
| 1 | `--threads` | `> 0` 时 |
| 2 | 清单 `threads` | `> 0` 时（`RePKG_Re.Cli/Command/BatchManifest.cs:75`） |
| 3 | 物理核心数 | 上面两项都是 0 |

两份 README 都把这条优先级顺序写对了（`README.md:95-97`、`README.zh-CN.md:78`）；
负的 `--threads` 表现和 `0` 一样并落到清单，而负的清单 `threads` 会在加载时以 1 退出
（`RePKG_Re.Cli/Command/BatchManifest.cs:198-202`）。随后每个执行器还会再给结果加一道上限：

| 模式 | 执行器 | 上限 | 源码里给的理由 | 源码 |
| --- | --- | --- | --- | --- |
| extract | `BatchRunner` | 除 `Math.Max(1, threads)` 之外没有 | 内存由闸加上工作线程数一起约束 | `RePKG_Re.Cli/Command/Batch.cs:115`、`RePKG_Re.Cli/Helper/MemoryGate.cs:12` |
| mpkg | `MpkgRunner` | 16 个条目工作线程 | 每个工作线程都可能握着约 250 MB 的在制字节；这是压在物理核心数之上的一道硬上限 | `RePKG_Re.Cli/Command/MpkgRunner.cs:29-33`、`:52` |
| pkg | `PkgRunner` | 2 张壁纸 | 一次 4K 物化约 50 MB 像素，另加 PNG 暂存缓冲 | `RePKG_Re.Cli/Command/PkgRunner.cs:12-21`、`:32` |
| pack | `PackRunner`（声明在 `RePKG_Re.Cli/Command/Pack.cs:141` 内部；并不存在 `PackRunner.cs`） | 2 张壁纸 | 一条打包出的纹理在落到磁盘之前完整驻留内存 | `RePKG_Re.Cli/Command/Pack.cs:134-143`、`:151` |
| inspect | `InspectRunner` | 无 | 只读不写，所以打包那套理由不适用 | `RePKG_Re.Cli/Command/InspectRunner.cs:18-31` |

## 两个内部旋钮，上限都是 8

一条条目内部还有两个阶段在共享的 .NET 线程池上并行：单张纹理的 mipmap 解压
（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:112-141`）与 GIF 帧量化加
LZW 编码（`RePKG_Re.Application/Texture/TexToImageConverter.cs:199-211`）。两者都算作
`Environment.ProcessorCount / 2`，分别钳到 2..8 与 1..8
（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:170-187`、
`RePKG_Re.Application/Texture/TexToImageConverter.cs:203-205`）。解码侧那个 8 的上限是
为了让内层阶段跑不赢外层：写死的 2 会让 8K 图集停在 1.13 s 的读取耗时上，而 8
给出 0.44 s（−61%，本页未复测），选 8 是为了跟 GIF 的上限对齐
（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:114-118`）。GIF 那边，满核心
（16）比半核心（8）快约 1 s，代价是多花 170 MB（本页未复测），所以 8 是那个平衡点
（`RePKG_Re.Application/Texture/TexToImageConverter.cs:199-205`）。这个旋钮是一个
`[ThreadStatic]` 覆盖值而不是构造器参数，因为纹理读取链是共享的无状态单例，而只有
分派出去的父线程会去查它（`RePKG_Re.Application/Texture/TexImageContainerReader.cs:151-168`）；
它的三值含义 —— 0 = 自适应、1 = 串行、n = 上限 —— 在 `:163`，唯一的写入点是
`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:301-307`。

打包路径里有两条注释仍然声称条目级并行会把内层旋钮压成 1
（`RePKG_Re.Application/Package/MobilePackageConverter.cs:61-66`、
`RePKG_Re.Application/Texture/MobileTextureMaterializer.cs:107-112`）。管线那边说的是反话，
并且给了实测：内层阶段压缩过，结果更慢（8 个工作线程 252 s，串行 266 s），而担心的
那个 8 × 8 超额订阅根本不可能发生，因为共享池的天花板就是核心数
（`RePKG_Re.Application/Package/MobilePackagePipeline.cs:342-351`）。在当前这棵树里，
没有任何代码给 `InnerTextureParallelism` 赋值，所以它在所有地方都停在 0 = 自适应。

`ThreadPool.SetMinThreads(threads, threads)` 在 `BatchRunner.Run` 开头跑一次
（`RePKG_Re.Cli/Command/Batch.cs:118-122`）；给出的理由是爬坡太慢的线程池会让前几秒的
实际并发低于 `--threads`。它那段 net472 的说法已经过期，见下文。

## 壁纸交界处的内存归还

最后一条把某张壁纸的条目做完的工作线程会发出它的 `done` 事件，然后尝试一次裁剪
（`RePKG_Re.Cli/Command/Batch.cs:328-336`），并节流到两次裁剪之间至少 5 s
（`RePKG_Re.Cli/Command/Batch.cs:338-353`）。一次裁剪会把
`LargeObjectHeapCompactionMode = CompactOnce` 设上，于是 LOH 被整理一次，接着跑两遍
阻塞的 `GC.Collect(2, Optimized)` —— 第二遍收的是第一遍里的
`WaitForPendingFinalizers` 之后才变得可达的那些 —— 然后调用
`SystemInfo.TrimProcessWorkingSet()`，把腾出来的页归还给系统
（`RePKG_Re.Cli/Command/Batch.cs:355-373`）。光靠回收并不会把常驻集降下来，这就是最后
那个调用存在的理由：Windows 用 `SetProcessWorkingSetSize(-1, -1)`
（`RePKG_Re.Cli/Helper/SystemInfo.Windows.cs:45-56`），Linux 用 `malloc_trim(0)`
（`RePKG_Re.Cli/Helper/SystemInfo.Linux.cs:100-110`），macOS 什么都不做（`RePKG_Re.Cli/Helper/SystemInfo.cs:58-63`）——
在那里，那两次 `GC.Collect` 就是发生的全部，因为不存在既安全又便宜的原生等价物。
裁剪失败只会往 stderr 打一行，不影响这趟运行（`RePKG_Re.Cli/Command/Batch.cs:369-372`）。

## 一次性的那一行诊断

每次 `batch` 运行都会在碰任何包之前打出一行（`RePKG_Re.Cli/Command/Batch.cs:49-53`；
`README.md:104-106` 引了同一形状）：
`* gate: avail=503MB (cgroup v2:/user.slice/…) threads=1 (cgroup v2 cpu.max:…)`。
它走 stderr，因为 stdout 是 JSON 事件协议，一行非 JSON 的东西会搞坏调用方的解析器
（`RePKG_Re.Cli/Command/Batch.cs:49-50`、`README.md:102-103`），而且它打在模式分派之前，
所以连输入根本不存在的那种清单也会打出它 —— CI 探针用的就是这一点。

那一行是唯一一处报告这趟运行真正选定的那两个数字的地方：可用内存来自哪个来源
（宿主空闲内存，还是某个点了名的 cgroup 层 —— `RePKG_Re.Cli/Helper/SystemInfo.cs:41-52`），
以及线程数来自哪里（`--threads`、`manifest.threads`、`sysfs thread_siblings`、
`cgroup v2 cpu.max`、`Environment.ProcessorCount` ——
`RePKG_Re.Cli/Helper/ProcessorInfo.cs:21-25`）。在容器里，这就是"闸正在执行限额"与
"闸按宿主余量定尺寸、容器会被 OOM 杀掉"之间的区别，而输出里没有第二处告诉你是哪一种。

## 这一带的过期措辞

* `RePKG_Re.Cli/Command/Batch.cs:339-341` 仍然把这次裁剪描述成绕开"net472 GC 高水位
  标记"的变通做法，`RePKG_Re.Cli/Command/Batch.cs:34` 与 `:120` 同样在引用 net472 的
  默认值。所有工程文件声明的都是 net10.0（`RePKG_Re/RePKG_Re.csproj:6`、
  `RePKG_Re.Cli/RePKG_Re.Cli.csproj:5`、`RePKG_Re.Core/RePKG_Re.Core.csproj:3`），所以被绕开
  的那些行为是真实的，但那份框架归属已经过时（`CHANGELOG.md:165` 在 v0.5.0 那条里重复了它，那里是准确的）。

## 相关页面

* [架构](Architecture-zh) — 哪个工程持有闸与那些执行器
* [CLI 参考](CLI-Reference-zh) — `--threads` 与批处理的那些选项
* [批处理模式](Batch-Modes-zh) — 每个模式做什么，以及它自己的并发形状
* [纹理解码](Texture-Decoding-zh) — 逐纹理的那份内存实际花在哪里
* [构建、CI 与发布](Build-CI-And-Release-zh) — 断言这些读数的 CI 任务
