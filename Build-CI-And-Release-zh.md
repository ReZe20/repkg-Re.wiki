# 构建、CI 与发布

[English](Build-CI-And-Release) | **简体中文**

这一页讲的是解决方案的组成、五个 NativeAOT 二进制是怎么产出的、两个 GitHub Actions
workflow 各自做什么、断言什么，以及一次发布由哪些步骤组成。每条命令做什么，这一页不重复；
见 [CLI 参考](CLI-Reference-zh)。

## 工程

`RePKG_Re.sln` 里有五个工程（`RePKG_Re.sln:6-14`）。其中四个随二进制发布；第五个是测试
程序集。目标框架处处是 `net10.0`，`LangVersion` 是 `latest`。

| 工程 | OutputType | AssemblyName | NuGet 依赖 | 被谁引用 |
| --- | --- | --- | --- | --- |
| `RePKG_Re/RePKG_Re.csproj` | `Exe`（`RePKG_Re/RePKG_Re.csproj:5`） | `RePKG_Re`（`:4`） | 无 | — （入口点） |
| `RePKG_Re.Cli/RePKG_Re.Cli.csproj` | 库（未声明） | `RePKG_Re.Cli`（`:4`） | `System.CommandLine` 2.0.10（`RePKG_Re.Cli/RePKG_Re.Cli.csproj:18`） | `RePKG_Re`（`RePKG_Re/RePKG_Re.csproj:31`）、测试（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:17`） |
| `RePKG_Re.Application/RePKG_Re.Application.csproj` | 库 | `RePKG_Re.Application`（`:6`） | `K4os.Compression.LZ4` 1.3.8、`SixLabors.ImageSharp` 2.1.13（`RePKG_Re.Application/RePKG_Re.Application.csproj:18-19`） | `RePKG_Re.Cli`（`RePKG_Re.Cli/RePKG_Re.Cli.csproj:13`）、测试（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:16`） |
| `RePKG_Re.Core/RePKG_Re.Core.csproj` | 库 | `RePKG_Re.Core`（`:5`） | 无 | `RePKG_Re.Application`（`RePKG_Re.Application/RePKG_Re.Application.csproj:14`）、`RePKG_Re.Cli`（`RePKG_Re.Cli/RePKG_Re.Cli.csproj:14`） |
| `RePKG_Re.Tests/RePKG_Re.Tests.csproj` | 库，`IsPackable=false`（`:5`） | — | `Microsoft.NET.Test.Sdk` 17.12.0、`NUnit` 3.14.0、`NUnit3TestAdapter` 4.6.0（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:10-12`） | — |

引用方向是一条线，不是一张图：`RePKG_Re` → `RePKG_Re.Cli` → {`RePKG_Re.Application`、
`RePKG_Re.Core`}，而 `RePKG_Re.Application` → `RePKG_Re.Core`。`RePKG_Re.Core` 没有任何依赖。
`RePKG_Re.Application` 设了 `AllowUnsafeBlocks`（`RePKG_Re.Application/RePKG_Re.Application.csproj:5`），测试
工程也一样（`RePKG_Re.Tests/RePKG_Re.Tests.csproj:6`）。

`RePKG_Re.Cli` 是有意做成库、而不是第二个可执行程序的：这棵 CLI 树也会被编进另一个宿主，那个
宿主把同一份代码当子进程调用（`RePKG_Re.Cli/RepkgCli.cs:9-13`）。

两条特殊的构建规则只为 AOT 发布而存在，都在 `RePKG_Re/RePKG_Re.csproj` 里：

* `CopyOutputSymbolsToPublishDirectory=false`，位于一个以 `'$(PublishAot)' == 'true'` 为条件的
  `PropertyGroup` 下（`RePKG_Re/RePKG_Re.csproj:16-18`）。`:13-15` 的注释解释了为什么是切换这个
  属性、而不是事后再删符号文件：SDK 自己的 `_CopyAotSymbols` 在 `Publish` 之后运行，它会把一个
  几十 MB 的原生 pdb 重新拷回来，盖过任何工程级的清理。
* 一个叫 `DropManagedPdbFromAotPublish` 的 target，挂在 `AfterTargets="ComputeResolvedFilesToPublishList"`
  上、并以 `PublishAot` 为条件，把 `.pdb` 条目从 `ResolvedFileToPublish` 里去掉
  （`RePKG_Re/RePKG_Re.csproj:24-28`）。它存在的原因是发布 workflow 整目录压缩发布输出，否则
  被引用那三个工程的托管 pdb 就会跟着发出去。它只在 AOT 下运行 —— 普通构建
  照样产出 pdb。

同一个发布 workflow 从另一侧把这件事钉住：打包之前，只要发布目录里还残留任何 `.pdb`、`.dbg` 或
`.dSYM`，它就失败（`.github/workflows/release.yml:56-61`、`:115-119`、`:179-181`、
`:240-241`、`:305-308`），因为只看可执行文件的体积阈值发现不了这种泄漏。

`THIRD-PARTY-NOTICES.txt` 是仓库根目录里的文件，由 `RePKG_Re/RePKG_Re.csproj:35` 同时拷进构建输出和
发布输出，所以它在每份压缩包里都落在可执行文件旁边
（`CHANGELOG.md:52-53`）。

## 版本号是四处独立的修改

`<Version>` 恰好出现在四个工程文件里，每个一行，而且没有任何 `Directory.Build.props` 把它集中
起来：

| 文件 | 行 | 值 |
| --- | --- | --- |
| `RePKG_Re/RePKG_Re.csproj` | `RePKG_Re/RePKG_Re.csproj:8` | 0.5.4 |
| `RePKG_Re.Application/RePKG_Re.Application.csproj` | `RePKG_Re.Application/RePKG_Re.Application.csproj:8` | 0.5.4 |
| `RePKG_Re.Cli/RePKG_Re.Cli.csproj` | `RePKG_Re.Cli/RePKG_Re.Cli.csproj:7` | 0.5.4 |
| `RePKG_Re.Core/RePKG_Re.Core.csproj` | `RePKG_Re.Core/RePKG_Re.Core.csproj:7` | 0.5.4 |

测试工程是有意不设版本号的。构建里没有任何东西校验这四处是否一致，而它们以前漂移过：
`CHANGELOG.md:109` 记着 v0.5.3 时 Application 与 Core 两个程序集仍被标为 0.5.0，而
commit `92e9cfd` 是一个单一目的的提交，内容就是把 Application 工程的版本对齐。
`RePKG_Re.Cli` 那一条是四处里最新加的，是 CLI 在 commit `6e5c4c5` 里从可执行程序工程拆出来时
补上的 —— "三处修改"正是从那一刻变成"四处"的。

**发布规则：** 打 tag 之前，把这四行打出来，跟准备创建的那个 tag 比一遍 ——
比如在仓库根目录跑 `grep -rn "<Version>" --include="*.csproj" .`，上面那张表正是这么来的。
四处只升了三处、事后才发现，这是有据可查的失败模式。

## 发布配置：五种 AOT 形态加 JIT

AOT 的设置住在发布配置里，不在工程文件里。`RePKG_Re/RePKG_Re.csproj` 从不给 `PublishAot`
或 `RuntimeIdentifier` 赋值；它只在两个条件里*判断* `PublishAot`
（`RePKG_Re/RePKG_Re.csproj:16`、`:24`）。五个 AOT 配置各自钉住了 `TargetFramework`、`RuntimeIdentifier`、
`SelfContained=true`、`PublishAot=true` 与 `CopyOutputSymbolsToPublishDirectory=false`：

| 发布配置 | RID | 发布输出目录 | 由谁构建 |
| --- | --- | --- | --- |
| `AotWinX64.pubxml` | `win-x64`（`:10`） | `bin\publish-aot\`（`:6`） | `.github/workflows/ci.yml:117-127`、`.github/workflows/release.yml:264-265` |
| `AotWinArm64.pubxml` | `win-arm64`（`:14`） | `bin\publish-aot-win-arm64\`（`:10`） | 只有 `.github/workflows/release.yml:206-208` |
| `AotLinuxX64.pubxml` | `linux-x64`（`:12`） | `bin/publish-aot-linux/`（`:8`） | `.github/workflows/ci.yml:42-53`、`.github/workflows/release.yml:35-39` |
| `AotLinuxArm64.pubxml` | `linux-arm64`（`:12`） | `bin/publish-aot-linux-arm64/`（`:8`） | `.github/workflows/ci.yml:74-87`、`.github/workflows/release.yml:147-151` |
| `AotOsxArm64.pubxml` | `osx-arm64`（`:12`） | `bin/publish-aot-osx/`（`:8`） | `.github/workflows/ci.yml:164-174`、`.github/workflows/release.yml:86-87` |
| `FolderProfile.pubxml` | 无 | `bin\publish\`（`:6`） | 没有任何 workflow 引用它 |

各自独立的输出目录不是做样子：win-x64 和 win-arm64 的可执行文件同名，而每个打包步骤压的是
整个目录，所以共用一个目录就意味着其中一个把另一个覆盖掉
（`RePKG_Re/Properties/PublishProfiles/AotWinArm64.pubxml:6-9`、`RePKG_Re/Properties/PublishProfiles/AotLinuxArm64.pubxml:6-7`）。Linux 与
macOS 那两个配置刻意用正斜杠，因为在非 Windows 上，MSBuild 会把 Windows 配置里的反斜杠当成
文件名的字面字符
（`RePKG_Re/Properties/PublishProfiles/AotLinuxX64.pubxml:6-7`、`RePKG_Re/Properties/PublishProfiles/AotOsxArm64.pubxml:6-7`）。

JIT 还是 AOT 是分发问题，不是正确性问题。每个 job 都先用同样的方式构建解决方案，
而那份 `net10.0` 框架依赖的输出就是可移植的那条路：`.github/workflows/ci.yml:34-38`
把 `RePKG_Re/bin/Release/net10.0/RePKG_Re.dll` 放在 `dotnet` 下做冒烟验证。NativeAOT 不能交叉编译，所以某个
RID 的 AOT 二进制只能在该 RID 的 runner 上产出；GitHub 已经不再提供 Intel 的 macOS runner，
这就是 Intel Mac 用户被指向 JIT 构建、而不存在 `osx-x64` 产物的原因
（`.github/workflows/ci.yml:132-133`、`README.md:29-31`）。那两个 arm64 的 Linux 与 Windows job 是*跑在* arm64
托管 runner 上的，不是交叉编译，所以它们的 `--help` 和 gate 读数就是在目标架构上的头一次执行
（`.github/workflows/ci.yml:55-58`、`.github/workflows/release.yml:132-137`）。

Linux 链接需要 clang 和 zlib 头文件，这里显式装上，以防 runner 镜像变动
（`.github/workflows/ci.yml:44-45`）；win-arm64 那个 job 依靠的是其镜像里已有的 ARM64 工具集
（`.github/workflows/release.yml:195-197`）。

## ci.yml — 构建与测试

`.github/workflows/ci.yml:1` 就是这个 workflow 的名字。触发条件是 `push` 到 `master`、任意 `pull_request`
以及 `workflow_dispatch`（`.github/workflows/ci.yml:6-10`），并带 `permissions: contents: read`
（`:12-13`）。它自己写明的用途（`:3-4`）是在 tag 逼着发布 workflow 跑起来之前，先抓住 AOT
破坏和测试回退：这些步骤照搬 `release.yml`（同一套发布配置、同一套冒烟判定标准），但不创建发布，
也不上传产物。

整个文件里没有任何 job 级的 `if:` —— 唯一的条件落在一个步骤上
（`.github/workflows/ci.yml:155` 的 `if: failure()`）。值得知道的后果是：每次推送到 `master` 都会跑
全部四个 job，包括 macOS 那个；每个 pull request 也一样，因为 `pull_request:` 没带
任何类型或路径过滤。

| Job | Runner | 步骤 | 判定条件 |
| --- | --- | --- | --- |
| `build-test-linux`（`:19`） | `ubuntu-latest`（`:20`） | checkout、`setup-dotnet` 10.0.x、build、test、`--help`/`--version` 冒烟验证、publish `AotLinuxX64` + 冒烟验证（`:22-53`） | 构建与测试成功；exe 存在；体积 ≥ 5 242 880 字节；`--help` 以 0 退出（`:48-52`） |
| `build-test-linux-arm64`（`:59`） | `ubuntu-24.04-arm`（`:60`） | checkout、SDK、build、test、publish `AotLinuxArm64` + 冒烟验证、内存探针（`:62-98`） | 上面那些，另外 `file` 报 `aarch64`（`:83-85`），且 gate 行匹配 `avail=[1-9][0-9]*MB \(`（`:97`） |
| `build-test`（`:100`） | `windows-latest`（`:102`） | checkout、SDK、build、test、在 pwsh 里 publish `AotWinX64` + 冒烟验证（`:103-127`） | exe 存在，≥ 5 MB，`--help` 退出码 0（`:121-126`） |
| `build-test-macos`（`:134`） | `macos-latest`（`:135`） | checkout、SDK、build、test 带 `--blame-crash --diag`、失败时上传崩溃产物、publish `AotOsxArm64` + 冒烟验证、内存探针（`:136-189`） | exe 存在，≥ 5 MB（`stat -f%z`，BSD 语法），`--help` 退出码 0，并且 `avail=[1-9][0-9]*MB \(sysctl\+mach\)`（`:167-189`） |

5 MB 这条下限的理由写在注释里：框架依赖的外壳约 0.16 MB，一个空的控制台 AOT
二进制约 0.9 MB，而这份产物在 Linux 上量到过约 9 MB（本页未复测），所以悄悄回落到
框架依赖会被这个阈值抓住
（`.github/workflows/ci.yml:50-51`、`.github/workflows/release.yml:267-269`）。ILC 链接失败照样可能以 0
退出，同时产出一个一启动就崩的可执行文件，这就是要真的跑一次 `--help`、而不是信文件
存在就行的原因（`.github/workflows/release.yml:267`）。

macOS 那个测试步骤多带了额外的取证，理由记在 `.github/workflows/ci.yml:146-148`：这个
job 的测试主机在第一次执行时，启动约 0.55 秒后原生崩溃，而默认输出既没点名某个测试，
也没给堆栈。`--blame-crash` 留一份原生 dump，`--diag` 写出 vstest 自己的日志，两者都只在失败时
上传（`.github/workflows/ci.yml:149-162`）。

CI 里只有一个步骤上传过东西（`.github/workflows/ci.yml:154-162`）；没有任何构建产物离开 CI。

## release.yml — 发布

`.github/workflows/release.yml:1`。触发条件：推送任何匹配 `v*` 的 tag，以及带两个可选输入的
`workflow_dispatch`，那两个输入是 `version` 和 `notes`（`.github/workflows/release.yml:3-16`）。权限是
`contents: write`（`:18-19`），发布步骤能发布靠的就是它。

五个 job；四个产出产物，一个负责汇聚：

| Job | Runner | 产出 | 上传的产物名 |
| --- | --- | --- | --- |
| `build-linux`（`:26`） | `ubuntu-latest` | `RePKG_Re-<ver>-linux-x64.tar.gz`（`:52-63`） | `linux-x64`（`:68-72`） |
| `build-macos`（`:77`） | `macos-latest` | `RePKG_Re-<ver>-osx-arm64.tar.gz`（`:111-121`） | `osx-arm64`（`:126-130`） |
| `build-linux-arm64`（`:138`） | `ubuntu-24.04-arm` | `RePKG_Re-<ver>-linux-arm64.tar.gz`（`:175-183`） | `linux-arm64`（`:188-192`） |
| `build-win-arm64`（`:194`） | `windows-11-arm` | `RePKG_Re-<ver>-win-arm64.zip`（`:236-243`） | `win-arm64`（`:245-249`） |
| `build`（`:251`） | `windows-latest` | `RePKG_Re-<ver>-win-x64.zip` + 那个 GitHub Release（`:264-361`） | — |

`build` 就是那个汇聚 job：`needs: [build-linux, build-macos, build-linux-arm64, build-win-arm64]`
（`.github/workflows/release.yml:252`），它在创建发布之前把四份产物全部下载下来
（`:281-299`）。`<ver>` 取 dispatch 输入；否则，若 `github.ref_name` 以 `v` 开头就取它；再否则取 `dev`
（`:54-55`、`:304`）。Unix 那几个 job 用 `tar -czf` 打包（`:62`、`:120`、`:182`），
两个 Windows job 用 `Compress-Archive`（`:242`、`:309`）。

**`needs` 这条边有一个后果值得讲明白：** `build-macos` 的 gate 探针步骤排在它的打包与上传步骤
之前（`.github/workflows/release.yml:102-109`，随后是 `:111-130`），而 `build` 没有它就跑不起来
（`:252`）。因此"发布页上有一份 `osx-arm64` 压缩包"这件事本身，就等于那条断言：在这次构建上，
macOS 的内存采样报出了非零的 `avail=…MB (sysctl+mach)`。得出这个结论不需要
另做一项检查。

跑内存探针的那几个 job 断言的是同一个形状，但括号里的 **来源名** 各不相同，
因为正是这一部分在说明答复来自该平台自己的采样器，而不是来自某个
回落路径：

| 探针 | 断言的模式 | 出处 |
| --- | --- | --- |
| `build-macos`（release） | `avail=[1-9][0-9]*MB \(sysctl\+mach\)` | `.github/workflows/release.yml:108` |
| `build-linux-arm64`（release） | `avail=[1-9][0-9]*MB \((MemAvailable\|sysinfo\|cgroup)` | `.github/workflows/release.yml:172` |
| `build-win-arm64`（release） | `avail=[1-9][0-9]*MB \(GlobalMemoryStatusEx\)`，经由 `Select-String` | `.github/workflows/release.yml:234` |
| `build-test-linux-arm64`（CI） | 还是 Linux 那条模式 | `.github/workflows/ci.yml:97` |
| `build-test-macos`（CI） | `sysctl+mach` 那条模式 | `.github/workflows/ci.yml:188` |

Linux 那条模式接受三种来源，因为在那边 `/proc/meminfo`、`sysinfo(3)` 回落和
cgroup 限额都是正当的答复（见[内存与线程](Memory-And-Threading-zh)）；另外两个平台各自只有一个
可接受的来源，所以模式放宽一点，一次降级读数就会
蒙混过关。

注意这里的不平衡：**`build-linux`（x64）与汇聚的 `build`（win-x64）根本不跑任何
探针** —— 它们的冒烟步骤检查产物体积和 `--help`
（linux-x64 见 `.github/workflows/ci.yml:46-53`，win-x64 见 `.github/workflows/release.yml:270-279`），但从不读
gate 行。所以下载量最大的那两个架构，恰恰是内存采样器静默降级也发得出去的两个。这一点
只是这些检查当初被加上去的方式留下的结果，而不是
一套策略：每个探针都是在引入对应平台的那个 commit 里出现的 —— macOS 的那个在 `6e5c4c5`，
两个 arm64 的在 `a6f7176` —— 而两个 x64 job 事后都没有回头补上。

那两个 arm64 job 还各自断言了自己的架构，不依赖配置名，因为回落到 x64 工具链
产出的文件同名：`file` 必须报 `aarch64`
（`.github/workflows/release.yml:160-162`），而 win-arm64 必须让 PE 头的 `Machine` 字段等于 `0xAA64`
（`:217-222`） —— runner 跑一个被模拟执行的 x64 二进制毫无困难，所以 `--help` 以 0 退出这件事，
对架构什么也证明不了。

### 发布说明

`softprops/action-gh-release@v2` 被调用两次，分别由 `if: env.HAS_BODY == 'true'` 和
`if: env.HAS_BODY != 'true'` 把关（`.github/workflows/release.yml:333-351`）。两个变体都传 `tag_name`、
`overwrite_assets: true` 和同样那五条 `files` 条目（`:336-347`、`:352-360`）；只有第二个多传
`generate_release_notes: true`（`:361`）。同一个 tag 被重新打过时，`overwrite_assets` 就重要了 ——
比如 v0.5.4 先发三个平台、两个 arm64 平台后发 —— 默认行为会在名字撞车时让步骤失败，
于是旧的二进制一直挂在上面（`:339-341`）。

说明正文按这个顺序解析（`:312-331`）：

1. `notes` 这个 dispatch 输入，原样采用，只要它非空（`:314`）。
2. 否则取 `CHANGELOG.md` 的 `## <ver>` 小节：从匹配 `^## $ver($|\s)` 的那一行起，到下一个
   `^## ` 为止的全部内容（`:315-324`），以 UTF-8 写进 `release-body.md`（`:326-328`）。
3. 两者都拿不到正文时，`HAS_BODY=false`（`:329-331`），改用生成的说明。

因为第 2 步拷的是整个版本小节，而 `CHANGELOG.md` 的每一节都同时含 `### English` 与
`### 中文` 两块，所以 GitHub Release 页面会在同一页上把两种语言都显示出来
（`CHANGELOG.md:6`）。

## 制作一次发布

1. 更新 `CHANGELOG.md`。这个文件自己的头部就写着规则（`CHANGELOG.md:3-8`）：一条改动一行，
   前面带一个类型标记 —— `New`、`Changed`、`Deprecated`、`Removed`、`Fixed` —— 分类沿用 Keep a
   Changelog；条目取自 `git log <previous tag>..<this tag>`，所以本次发布自己新加的代码所引入的缺陷
   算不上 "fix"；正文只说改了什么，机制留给 README。
   每个版本小节都是英文在前、中文在后，因为 CI 会把整块拷成发布正文。
2. 把四行 `<Version>` 全部升上去，并互相对一遍（见上文那张表）。
3. 提交到 `master`。
4. 打上 `v<X.Y.Z>` 并推送这个 tag —— 触发 `.github/workflows/release.yml` 的就是 `v*`。
5. 确认发布上出现了那五份压缩包，且正文就是那段 changelog。带 `version` 输入的
   `workflow_dispatch` 运行可以在没有 tag 的情况下把同一条流水线走一遍，这种情况下
   产物名会回落到 `dev`，除非给了那个输入
   （`.github/workflows/release.yml:9-12`、`:54-55`）。

## 本地复现

下面这些是 workflow 里的命令行，照抄而不是重造；普通构建除了 `net10.0` SDK 之外不需要装 clang
或装任何 SDK（`.github/workflows/ci.yml:24-26`）：

```
dotnet build RePKG_Re.sln -c Release --nologo -v:m
dotnet test RePKG_Re.Tests/RePKG_Re.Tests.csproj -c Release --nologo -v:m
dotnet publish RePKG_Re/RePKG_Re.csproj -c Release -p:PublishProfile=AotWinX64 --nologo -v:m
dotnet RePKG_Re/bin/Release/net10.0/RePKG_Re.dll --version
```

前两条就是每个 CI job 都会跑的那两条命令（`RePKG_Re.Tests` 作为解决方案的一部分被构建，但测试时
走的是显式的工程路径）。publish 那条换成想要的 RID 的配置名，输出目录就是那个配置里的
`PublishDir` —— 见上文那张表。在 Linux 上，`setup.sh` 装 SDK、构建、测试，并可选地
publish `AotLinuxX64`，最后跑产物的 `--version` 和 `batch --help`（`setup.sh:42-55`）；它可重复执行，
并接受 `--aot`（`setup.sh:3-5`）。

四个 CI job 用的那个 gate 探针，是在一台机器上看内存闸读到什么的成本最低的办法；它把一份清单
指向一个并不存在的文件，因为那行诊断在任何活计之前就会打印出来
（`.github/workflows/ci.yml:89-98`）：

```
printf '{"wallpapers":[{"id":0,"input":"./no-such.pkg","output":"./gate-probe-out"}],"options":{"overwrite":true}}\n' > gate-probe.json
<exe> batch --manifest gate-probe.json --threads 1 >/dev/null 2>gate-probe.log
grep -qE 'avail=[1-9][0-9]*MB \(' gate-probe.log
```

## 相关页面

* [内存与线程](Memory-And-Threading-zh) — gate 行是什么意思，以及 CI 为什么要断言一个数字
* [首页](Home-zh) — 仓库总览与产物位置
* [架构](Architecture-zh) — 每个工程里有什么
* [测试与已知缺口](Testing-And-Known-Gaps-zh) — 那个测试 job 实际跑的是什么
