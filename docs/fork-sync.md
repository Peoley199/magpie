# Fork 同步与构建手册（Peoley199/magpie）

本 fork 的上游是 `yetone/magpie`（remote 名 `upstream`），fork 自己的改动长期保留在上游之外。
本文是 2026-10-30／10-31／11-01／11-05／11-06／11-07／11-11／11-12／11-16／11-22／11-25／11-28／12-03／12-04 几轮同步（7499ebb5→cd10dfbe 700 提交、
→cdf8151a 40、→ffa07395 4、→f7f2d75f 149、→380032cda 11、→854fc8161 237、→6abacd46c 827、
→84ad780b6 110、→665b9aff1 180、→db0f2f20d 554、→2bb201162 288、→f9807c5e8 766、→8df7885d4 5、→700f4127e 541、→e6f4af3f9 133、→00bfddac0 406、→23d98df11 919、→d13028ad2 258）
沉淀的操作手册，配套两个脚本：

- `scripts/fork-sync.sh` — 调查→方案→合并→验证→（推送）→构建，一条命令跑完；
- `scripts/fork-suite-compare.sh` — 历史上的红测试基线对照（判断"回归还是预存"）。11-12 起会卡住、
  11-25 起改用"纯上游树复现"判回归，见 §三 第 2/3 条与 §六。

## 一、本机环境事实（先读）

| 事实 | 结论 |
| --- | --- |
| 直连 github.com:443 / proxy.golang.org 被墙 | git 网络命令加 `-c http.proxy=http://127.0.0.1:7897`；go 命令加 `HTTPS_PROXY=http://127.0.0.1:7897 HTTP_PROXY=...`。代理端口读注册表 `HKCU\...\Internet Settings\ProxyServer`（当前 7897）；`JAVA_TOOL_OPTIONS` 里的 7892 无进程监听，别用 |
| Windows CI/上游 CI 只编译 `_test.go` 不运行 | 上游自带的 Windows-only 测试缺陷（symlink 权限、Keychain、loopback 句柄、GOOS 守卫缺失）在本地全量跑时会红，**绝大多数不是回归**——判回归必须跑基线对照 |
| 本机 Bun 1.3.14 < 1.4.2 | `TestZCodeStartPlanTakesNoSystem`、`TestPluginToldWhereTheAgentWorks` 等插件端到端测试自动 SKIP，属已知限制 |
| 本机无 make/gcc | 构建见 §七：桌面应用按 `release-windows` 的完整配方直接 `go build -tags production,comlauncher,packedassets,conptypair,grpcnotrace -H windowsgui`（前置 assetpack/conpty-pair/winres），不需要 make，也不需要 cgo |

## 二、fork 的自有提交（合并时必须保留的指纹）

| 指纹（文件 + 特征串） | 作用 |
| --- | --- |
| ~~`internal/gateway/claude_room.go` 的 `dir := path.Clean`~~ **已退役（11-05）**：上游 #4113 采纳了同一修复且是超集，fork 的 `1805cad0` 已放弃，该文件与上游逐字节相同 | memLimit 的 cgroup 路径是 Unix 路径，Windows 上 `filepath` 会死循环 |
| `internal/gateway/anthropic_shapes.go` 里的 `zcodeStartPlan` / `withoutZCodeSystem` / `systemTextOf` | ZCode Start Plan（无 GLM key 的 zcode 插件账号）拒绝一切带 system 的请求（405/3012），发前摘除并把文本挪进首条用户消息。11-05 起用 `systemTextOf`：上游新测试声明了同名 helper，fork 的函数让名（见 11-05 节） |
| `internal/gateway/workdir.go` 里的 `zcodeWorkDir` | ZCode 的 `- Primary working directory:` 行与 Claude Code 的 ` - ` 行区分。11-06 起它同时出现在 `callerForms` 与 `turnForms`（`<system-reminder>` 作用域里），因为上游 #4940 把读法分成了两层（见 11-06 节） |
| `internal/gateway/gateway.go` forwardOnce 里 `if to == provider.Anthropic && zcodeStartPlan(p)` | 上述摘除的调用点（在 `fitUserBetas` 之后） |
| 测试：`internal/gateway/zcode_start_system_test.go`、`testdata/workdir/zcode-3.16.3.json`、`workdir_test.go` 的 ZCode 用例 | fork 自有，上游没有 |

**指纹必须是判别式的**。10-30 第一次写成 `path\.Clean\("/" \+ parts\[2\]\)`，它匹配的是
`filepath.Clean("/" + parts[2])` 的**子串**——正是我们要替换的那行代码。脚本因此对 upstream 报
"upstream adopted a fork fix"，而实际上上游 `claude_room.go:167` 仍是 `filepath.Clean`。换成
`dir := path\.Clean` 后两边才算得清。写新指纹时用 `git grep` 在 `upstream/main` 和我们 `main`
上各跑一次：必须一个匹配、一个不匹配。

合并前先查**上游是否已自行实现了等价物**（`git grep <指纹> upstream/main`）：上游对 ZCode 3012
的处理是互补方向（`restrictedSaid` 事后让账号休息），两者共存，不算重复；若上游真采纳了同一修复
（如 `path.Clean` 出现在上游 claude_room），合并会冲突或变成冗余，需在合并信息里说明并清理。

## 三、标准流程（脚本已自动化）

```
bash scripts/fork-sync.sh --yes            # 全流程，含构建；不推送
bash scripts/fork-sync.sh --yes --push     # 全流程 + 推送 origin main
bash scripts/fork-sync.sh --yes --suite    # 额外跑 45m 全量套件（本机一次只跑一个套件）
bash scripts/fork-sync.sh --yes --push --install 'D:\magpie'   # 再替换桌面应用（留 .bak 档）
bash scripts/fork-sync.sh --build-only --install 'D:\magpie'   # 不同步，只重建并安装当前头
```

人工需要判断的只有两处（其余全自动）：

1. **合并前**：脚本打印"调查报告"（双方领先数、fork 自有提交、文件重叠、上游是否已采纳指纹）。
   若显示零重叠或重叠不相交 → 直接放行；若上游已采纳某指纹 → 停下人工决策。
2. **全量套件红时**：用 11-25 起的两条判据（**不要再跑 `scripts/fork-suite-compare.sh`**，
   它从 11-12 起会卡在"同一个包在基线上重跑"）：
   (1) 失败包与上游**逐字节相同**（`git diff --quiet upstream/main..HEAD -- <pkg>`，0 输出即为相同）——
   这样的包不可能由 fork 引起；(2) 剩下的（fork 改过的 `internal/gateway`）把红测试放到
   **纯上游 worktree** 上复现（见下面第 3 条）。两条满足其一 → 放行；都不满足 → 停下查因。
3. **判"是不是我们的问题"的终极一招**：把同一个测试放到**纯上游**树上跑。上游没有 fork 的任何提交，
   在那里还红就与 fork 无关——比跑整包基线快得多，且结论更硬：

   ```
   git worktree add /tmp/up upstream/main
   (cd /tmp/up && HTTPS_PROXY=http://127.0.0.1:7897 go test ./internal/<pkg> -run '^TestX$' -count=1)
   git worktree remove --force /tmp/up && git worktree prune
   ```

### 10-30 实测记录（基线 51 个预存红 + 15 个上游自带红，0 回归）

预存红签名逐一与基线相同（symlink/Keychain/`/bin/sh`/macOS 断言等）。15 个"仅合并头红"的归类：
- 5 个 plugin page 测试：`os.Symlink` 无管理员权限失败；
- 4 个 handover 测试（c26b2992 新增）：`A device attached to the system is not functioning`，
  与预存的 #3568 同类（Windows loopback 文件句柄）；
- 3 个 Hermes 测试（34d38ed6 新增）：fixture 根目录落在 `LOCALAPPDATA\hermes`，testenv 把
  LOCALAPPDATA 指向同进程共享的临时 home，测试间互相污染（Linux 下根在各测试自己的 TempDir 不触发）；
- 1 个 `TestCodexDaemonEnvIsTheTerminals`（4534561f）：断言 Linux 行为，`codexDaemonEnv` 在
  Windows 有提前返回（`codex_daemon.go:378`），测试缺 GOOS 守卫；
- 1 个 `TestFnmWinBins`：fixture 依赖 symlink 成功；
- 1 个 `TestLibraryMCPHub`：断言全过，仅 TempDir 清理遇 Windows 文件锁。

### 10-31 实测记录（ffa07395→v0.1.2232，149 提交；12 包 57 红，0 回归）

基线对照（`fork-suite-compare.sh`，基线 = 上次合并的 fork 侧 9fb675638）：53 个签名与基线一致，
1 个签名变化（`TestLoadConcurrentWithSavesAndEdits`，同为 Windows rename 文件锁，只是卡在 add 而非
remove），3 个"仅合并头红"。这三个都**在纯上游 `f7f2d75f2` 上同样复现**，与 fork 无关：

| 测试 | 现象 | 根因 |
| --- | --- | --- |
| `TestMaskedRecordKeepsSentAndBack` | 单独跑过，与其它 masking 测试同跑就红（`Sent:` 空） | 测试间共享 maskrec 状态，隔离缺陷 |
| `TestRestartSwitchedCodexAppReal` | `index out of range [0]` panic | 子进程 env 只给 `MAGPIE_CODEX_SWITCH_HELPER/TMPDIR/HOME`，Windows 上缺 `TEMP/TMP`，`os.MkdirTemp` 退到 `C:\WINDOWS` 失败（实测报 `testenv: mkdir C:\WINDOWS\magpie-test-home-…: Access is denied`），helper 无输出即退出，`f.started[0]` 越界 |
| `TestSlowTransferIsNotCutShort` | `the server sent and took nothing for 1s (PUT)` | 靠 `SetReadBuffer/SetWriteBuffer` 造慢线路，Windows 上语义不同，线路没有真的变慢 |

顺带记一笔：这一轮我自己的 `fork-suite-compare.sh` 也有个坑——基线一度取 `HEAD^1`，而合并后
又有文档提交，`HEAD^1` 就成了合并提交本身，基线代码与合并头相同，于是 57 个红里只"认出" 15 个。
现在基线取"最后一次合并的第一个父提交"（或第二个参数指定）。

### 10-31 第二轮（f7f2d75f→v0.1.2244，11 提交；12 包 59 红，0 回归）

自动跑完 `--yes --push --install`。三个"仅合并头红"全部排除：

| 测试 | 现象 | 结论 |
| --- | --- | --- |
| `TestT3CodeCodexInstance` | `CreateFile …\T3 "a" $b\userdata\settings.json: The filename … is incorrect` | 上游新测试（d6beb9975）用了 Windows 非法文件名字符；**纯上游树同样红** |
| `TestCodexModelEffortLetsUnrelatedCallsGo` | `a build allocated 566400 bytes, the log's rows are 552184` | 字节上限型断言，满套件负载下 sync.Pool 不保留缓冲；**单跑与整包跑都过**（LESSONS #3472 同类） |
| `TestLibraryMCPHub` | `TempDir RemoveAll cleanup: … used by another process` | npm 进程仍持有文件；**两棵树上单跑都过**，只在满套件里红 |

其余 56 个签名与基线一致、1 个同类签名变化（Windows rename 文件锁）。结论仍是 0 回归。

### 11-01（v0.1.2244→v0.1.2422，**237 提交**；13 包 64 红，0 回归）

`--yes --push --install` 一次跑完（运行中的 app 用改名法装上）。基线对照：56 个签名一致、
1 个同类签名变化、7 个"仅合并头红"。这 7 个全部排除，且**每条都做了纯上游复现**：

| 测试 | 根因（实测） |
| --- | --- |
| `TestGitUpdateInstallsTheBranchsCommitNow`／`TestGitUpdateKeepsACommitPin` | `bun add git+file:///C:/…` 让 Bun 自己崩（"Bun has crashed… a bug in Bun"）；纯上游同样红 |
| `TestHubRootsOfACodexThread` | 转 metadata 里的 `/work/repo` 在 Windows 上不是绝对路径，roots 变成空；纯上游同样红 |
| `TestPackagedByDpkg` | fixture 文件名 `magpie:amd64.list` 含冒号，Windows 上这是 NTFS 备用数据流，文件建不出来，`dpkgOwner` 找不到 → nil；纯上游同样红 |
| `TestSettingsSaveKeepsWhatItDoesNotSend` | 上游新增设置项 `SearchAll` 没加进这个守卫测试的 fixture，守卫当场报"not sent by the Settings page"；纯上游同样红（与平台无关，是真上游红灯） |
| `TestMagpieModelsKeptWhileCatalogStays` | 分配字节上限，`internal/agent` 与上游**逐字节相同**（`git diff` 为空），纯上游同样红 |
| `TestCodexModelEffortLetsUnrelatedCallsGo` | 同类字节上限，靠 sync.Pool，`internal/usage` 与上游相同：同一份代码上游 8 次里 3 次过、本机合并头 8 次全红，属负载相关抖动（LESSONS #3472） |

**一条很有用的判据**：fork 只改 `internal/gateway`（加 docs/scripts）。凡是别的包里的红，
`git diff upstream/main HEAD -- <pkg>` 为空就说明代码与上游完全一样，**根本不可能是 fork 引起的**，
连跑纯上游都省了 —— 上面 `internal/agent`、`internal/usage` 两条就是这样定性的。

另外 `TestMaskedRecordKeepsSentAndBack`（上一轮红）这一轮转绿，属测试间状态相关，不是新问题。

### 11-05（v0.1.2422→v0.1.3005，**827 提交**；16 包 81 红，0 回归）

本轮第一次触发指纹守护的**真实分支**：上游 `9a951eb03`（#4113）采纳了我们的 memLimit 修复，
且是超集（同样 `path.Clean`/`path.Dir`，另加 `path.Join` 标签和 #5118 的 `memOwn`）。按"上游已
采纳 → 取上游、放弃我们的 delta"决策：`claude_room.go` 现在与上游逐字节相同，fork 的 `1805cad0`
退役。指纹清单同步更新（见 §二）。

合并又暴露一个 git 测不出的**语义冲突**：上游新测试 `zenfree_v2_test.go` 声明了 helper
`systemText`，与 fork 的 Start Plan 代码里的同名不同签名函数撞车。fork 侧改名为
`systemTextOf`（只动 fork 自己的文件）。指纹守护测不出这种撞名——记下这个盲区。

基线对照：60 个签名一致、1 个同类变化（`TestHubRootsOfACodexThread`，上游加了 Session 字段）、
20 个"仅合并头红"。这 20 个分布在 `sessions/agent/appdir/browsermcp/library/catalog/gui/claudetui`
——全部与上游**逐字节相同**的包（`git diff upstream/main HEAD -- <pkg>` 为空，fork 只改
internal/gateway），并在纯上游树上逐一复现（20/20 红）。归类：

| 类别 | 测试 |
| --- | --- |
| Windows symlink 权限（library 的 WSL 测试，7 个） | `TestWSLSkillsLinked` 等 |
| 分配字节上限（sync.Pool 负载相关，4 个） | `TestCCListingKeepsItsNames`（3000 文件 12146 allocs）、`TestClaudeViaMagpieKept`、`TestOwnOptionsKept`、`TestViaMagpieKeptWhileCatalogStays` |
| 依赖真实外部程序（3 个） | `TestShimFirstMessageWaitsForTools`（shim 30s 没写字）、`TestDesktopHandlerNeedsItsEntryAndProgram`、`TestImageFromLeavesTheRest` |
| 上游自己的断言在 Windows 失效（其余） | `TestOwnModelsSayTheyGoDirect`（OpenCode Go 模型列表）、`TestFoldersJoinedOnce`、`TestKimiOldSharedEntrySwept` 等 |

转绿：`TestCodexModelEffortLetsUnrelatedCallsGo`、`TestLibraryMCPHub`、
`TestSettingsSaveKeepsWhatItDoesNotSend`（上游修了它的 fixture）——都属负载/状态相关，不是新问题。

### 11-06（v0.1.3005→v0.1.3079，**110 提交**；16 包 84 红，0 回归）

合并冲突第一次真实发生：`internal/gateway/workdir.go`。上游 #4940（`db9d6a610`）把工作目录读法
拆成两层——调用方自己那层（系统提示 + `{role:"system"}` 消息）整段读，对话里的轮次只读调用方
声明过的形式（`<cwd>`/`<env>`/Claude Code 的 `<system-reminder>`），用户消息里**引用**的
`Primary working directory:` 不再算数；fork 侧则在 `workPlace` 里读 ToolResult 部件、并用
`zcodeWorkDir` 在行内任意位置匹配 ZCode 的标签。解法是两头都取：用上游的两层 forms
（`callerForms`/`turnForms`），把 `zcodeWorkDir` 加进 callerForms，并加进 turnForms 的
`<system-reminder>` 作用域；部件循环保留 `ToolResult`。原来靠"` - ` 开头就跳过"实现的
"(was …)"剥离改由 `dirForm.was` 承担，reminder 作用域里同样剥。

第二个 blind spot 记在这：指纹守护只查函数名 `zcodeWorkDir` 在不在上游，看不出它的**语义**
这次被重新安放（放进两层 forms 的具体哪几项），这只能靠人读。

基线对照（`fork-suite-compare.sh`，基线 = 上次合并的第一个父 `0d06f72e8`）：82 个预存红签
名一致、0 个签名变化、3 个"仅合并头红"。这 3 个全部在**纯上游 `84ad780b6` 树上同时复现**
（`go test ./internal/agent -run '^TestHowInstalledWindowsShim$'` 等同样红，断言值完全相同），
与 fork 无关：

| 测试 | 包 | 现象 |
| --- | --- | --- |
| `TestHowInstalledWindowsShim` | agent | 断言 npm 安装命令的形态，Windows 上 npm.cmd 的实际形态与断言不同 |
| `TestMiseShimWindowsFiveAgents` | agent | 同类，mise 的 node prefix 路径断言 |
| `TestPluginAgentMissingSaysSo` | gui | 断言 `~\.config\magpie-kimi`，上游新 fixture 在 Windows 上写法不同 |

另外 `TestMaskedRecordKeepsSentAndBack`（上两轮的红）本轮转绿，属测试间状态相关。

**推送通道**：本轮 `git push origin main` 走默认 ssh 通道一次成功（fetch 同样正常），没有触发
11-05 记的 443 备用通道；那条备用命令仍留在 `~/.ssh/config` 注释里（全文见 §四）。

**构建与安装**：桌面版按 §七 那组命令重建（`v0.1.3079-28-gf2ab8d842`，81,948,672 字节），
应用当时在跑，用改名法装上 `D:\magpie`，旧版留档
`.bak-v0.1.3005-27-g0d06f72e8`（v0.1.3005-27 是上一轮装进去的版本）。

### 11-07（v0.1.3079→v0.1.3216，**180 提交**；16 包 88 红，0 回归）

本轮**没有冲突**：上游也动了 fork 拥有的两个文件（`gateway.go` +302 行、`anthropic_shapes.go`
+101 行），但都自动合并成功。合并后逐项复核指纹存活（`zcodeStartPlan`、`zcodeWorkDir`、
`systemTextOf`、forwardOnce 调用点、workdir 两层 forms 里的 ZCode 项），上游侧仍然一个都没有；
`go build ./...`、`gofmt`、`go vet`、fork 的网关测试全绿。

基线对照（基线 = 上次合并的第一个父 `e2df3991e`）：85 个基线红、88 个合并头红；83 个签名一致、
1 个同类签名变化（`TestLoadConcurrentWithSavesAndEdits`：Windows rename 文件锁，这次卡在
remove 而非 add，与 10-31 记的同类）、4 个"仅合并头红"。这 4 个全部在**纯上游 `665b9aff1`**
上以相同签名复现，与 fork 无关：

| 测试 | 包 | 现象（纯上游同样） |
| --- | --- | --- |
| `TestCodexOwnModelsFollowPicks` | agent | 分配上限：一次读做了 114 allocs，断言 ≤20（字节/分配上限类，与 Windows 无关也不稳定） |
| `TestCheckSkillsFindsNewInGitRepo` | library | `git push` 以 `exit status 0xc0000005`（访问冲突）退出，Windows git 崩溃 |
| `TestAntigravityAppFolder` | sessions | 上游新测试断言 `/work/api`，Windows 上读出的分隔符是 `\work\api` |
| `TestUnroutedHeldReportSaved` | gateway | 只在满套件负载下红；两边**单跑都过**，报告模板等待 50ms 的持有窗口被负载拉长（时序类） |

`TestUnroutedHeldReportSaved` 是唯一落在 fork 改动包（`internal/gateway`）里的新红，所以额外
验证过：测试文件与上游**逐字节相同**、本轮的合并没有碰它、单跑在合并头和纯上游都通过——判为
上游的时序测试在满套件负载下的抖动，不是回归。`TestMaskedRecordKeepsSentAndBack` 继续绿。

**构建与安装**：`v0.1.3216-30-gbaa804eba`（82,914,816 字节，PE subsystem=2），应用正在跑，
改名法装上 `D:\magpie`，旧版留档 `.bak-v0.1.3079-28-gf2ab8d842`。推送一次成功（默认通道）。

### 11-11（v0.1.3216→v0.1.3620，**554 提交**；17 包 103 红，0 回归）

本轮是**一次中断后的续跑**：上一轮 `fork-sync.sh` 在"4. dry-run merge"发现冲突就按设计停下，
随后有人手工发起了真正的 `git merge --no-ff upstream/main` 并解好了第 4 步的冲突，但没有提交。
`.git/MERGE_HEAD` 因此留在树上，`internal/gateway/workdir.go` 处于未合并状态。续跑时先核对工作区
里的解法，再提交、验证、跑套件、构建。

**冲突**：`internal/gateway/workdir.go`。上游 `59d9f5c7d` 把包里 275 个包级正则改成首次使用时
才编译（新的 `internal/lazyre`），改到了 fork 的 `zcodeWorkDir`；解法是**上游的形式全取**（所有
`regexp.MustCompile` → `lazyre.New`、`dirForm.re` 的类型 → `*lazyre.RE`），**fork 的 ZCode 条目
原位保留**：`zcodeWorkDir` 仍在 `callerForms` 与 `turnForms` 的 `<system-reminder>` 作用域里，
`workPlace` 仍读 `ToolResult` 部件。合并后 `git diff 349471303..HEAD -- internal/gateway/workdir.go`
的净变化只有 lazyre 那一项，ZCode 部分零 delta。

合并后逐项复核指纹存活（`zcodeStartPlan`、`withoutZCodeSystem`、`systemTextOf`、`zcodeWorkDir`、
forwardOnce 调用点、workdir 两层 forms 里的 ZCode 项），上游侧仍然一个都没有；
`go build ./...`、`gofmt -l .`（干净）、`go vet ./...`、fork 的网关测试（`TestWithoutZCodeSystem`、
`TestWorkDir*`、`TestRuleByFolder`、`TestZCodeStartPlan*`、`TestClaudeRunsMost`、`TestAllCompile`）
全绿。

基线对照（基线 = 上次合并的第一个父 `349471303`）：88 个基线红、103 个合并头红；87 个签名一致、
**0 个签名变化**、16 个"仅合并头红"。这 16 个逐个复现，**没有一个是 fork 引起的**：

| 测试 | 包 | 结论 |
| --- | --- | --- |
| `TestAppliedOfParsesAnUnchangedFileOnce`、`TestGrokFoldsItsOwnAccount`、`TestOpenMausBotRestartOnMac` | agent | 纯上游 `db0f2f20d` 上同样红 |
| `TestCodexModelEffortLetsUnrelatedCallsGo`、`TestGatewaySessionsHandOutTheKeptProjection` | usage | 同上（分配字节上限类） |
| `TestKeepFresh` | catalog | 同上 |
| `TestSharedCheckedReadsOnceAndKnowsUnknown` | settings | 同上 |
| `TestCherryStudioImportRow`、`TestPluginPageReadsADay`、`TestPluginPageSharesAPicture`、`TestProviderSaveClientCert`、`TestRestartMinimisedComesBackMinimised` | gui | 同上 |
| `TestClientPathCoversHandler`、`TestReadOnlyKeyEveryRoute` | gateway | 同上：上游 `4623f5419` 新加 `GET /magpie-ca.crt`，两张 read-only / client-path 表都没补，**上游自己漏的** |
| `TestMaskedRecordKeepsSentAndBack`、`TestQuietCodexStreamKeptAliveThroughReplyWriters` | gateway | 单跑与纯上游都过，只在 masking 组一起跑时红（测试间共享 maskrec 状态，10-31 记过的同类） |

前 12 个包与上游**逐字节相同**（`git diff upstream/main..HEAD -- internal/<pkg>` 为空，fork 只改
`internal/gateway` 加 docs/scripts），本就不可能由 fork 引起；剩下 4 个落在 `internal/gateway`
但测试文件同样与上游逐字节相同，且 2 个在纯上游树上直接复现、2 个是已知的测试隔离缺陷。

**推送**：`git push origin main` fast-forward，一次成功（默认 ssh 通道）。

**构建与安装**：`v0.1.3620-34-gaeda9f342`（89,722,368 字节，PE subsystem=2，资源版本 0.1.3620），
应用正在跑，改名法装上 `D:\magpie`，旧版留档 `.bak-v0.1.3216-30-gbaa804eba`。

### 11-12（v0.1.3620→v0.1.3788，**288 提交**；18 包 103 红，0 回归）

**无冲突**。上游也改了 fork 拥有的两个文档和 `internal/gateway/gateway.go`（+8 行落在 fork 的
`zcodeStartPlan` 调用点附近），三处都自动合并成功。合并后逐项复核指纹存活（`zcodeStartPlan`、
`withoutZCodeSystem`、`systemTextOf`、`zcodeWorkDir`、forwardOnce 调用点、workdir 两层 forms 里的
ZCode 项），上游侧仍然一个都没有；`go build ./...`、`gofmt -l .`（干净）、`go vet ./...`、fork 的
网关测试全绿。合并头 `3ccbdd13e`。

**基线对照没有跑成，改用两条硬判据。** `fork-suite-compare.sh` 第一次在"3. 同一个包在基线上重跑"
卡住：多包 `go test` 的进程 58% CPU、无子进程、四十分钟没有新输出（10 个包出结果后停住），停止后
按 docs 既有的两条判据定性，结论比签名对照更硬：

1. `git diff upstream/main..HEAD -- internal/<pkg>` 对 18 个红包里的 17 个**全为空**——只有
   `internal/gateway` 有 fork 的 delta（`anthropic_shapes.go` +82、`gateway.go` +8、workdir 三处、
   两个测试文件和一份 ZCode fixture）。与上游逐字节相同的代码，红不可能是 fork 引起的。
2. `internal/gateway` 的 8 个红在**纯上游 `2bb201162`** 树上逐一复现，签名相同：

| 测试 | 纯上游上的签名 |
| --- | --- |
| `TestClaudeAsRootEnv` | `want [… "IS_SANDBOX=1"]`：断言 Linux 行为，Windows 上不加该变量 |
| `TestSweepBridgeProjectsTakesOnlyTheBridgesFolders` | `symlink …: A required privilege is not held by the client`（symlink 权限） |
| `TestHandedOverGatewayFinishesItsStream` 等 5 个 handover | `file tcp 127.0.0.1:…: A device attached to the system is not functioning`（Windows loopback 文件句柄，10-31 记的 #3568 同类） |
| `TestHubRootsOfACodexThread` | `called for {Roots:[] …}, want the turn's workspace`（`/work/repo` 在 Windows 不是绝对路径，11-01 记过） |

结果：79 个包 ok、18 个包 FAIL、103 个红测试，**0 回归**。

**`fork-suite-compare.sh` 修了一处**：本轮套件日志里有 4 个 NUL 字节，`grep -A2` 会把整份日志当
二进制、只打印 `Binary file … matches`，签名对照因此拿不到签名（读起来像"没有变化"）。脚本里读日志
的每个 grep 都加了 `-a`。

**构建与安装**：`v0.1.3788-34-g3ccbdd13e`（91,620,352 字节，PE subsystem=2，资源版本 0.1.3788），
应用正在跑，改名法装上 `D:\magpie`，旧版留档 `.bak-v0.1.3786`。注意真正在服务网关的仍是 11-07 起的
`v0.1.3216` 进程（新进程启动时发现旧网关在跑就让它继续服务），要从托盘退出再启动，新版本才接手。

**推送**：`git push origin main` fast-forward（`2023e3fde..3ccbdd13e`），一次成功。

### 11-16（v0.1.3788→v0.1.4268／.4269，**766 + 5 提交**；19 包 118 红，0 回归）

**冲突**：`internal/gateway/anthropic_shapes.go`，第一次"两边都在文件尾部追加"的冲突——fork 的
ZCode Start Plan 三函数（`zcodeStartPlan`／`withoutZCodeSystem`／`systemTextOf`）与上游新加的
`refsRefused`／`hasResultRefs`／`holdsRef`／`withRefsAsText`／`deferredOutUpFront` 落在同一位置。
解法是两边都保留，**顺序取 fork 块在前、上游块在后**：上游下次继续在文件尾部追加时两处改动位置
不相交，git 可自动合并；fork 块若放在尾部，下次还会是同一个冲突。注意 git 把两边共有的末尾 `}`
提到了冲突区外，解完要补回 `systemTextOf` 的收尾括号。

**语义冲突（git 测不出）**：上游重写了同一个文件的导入块并删掉了 `bytes`（上游版本不再用它），
fork 的 `withoutZCodeSystem` 需要它，合并后的第一次 `go build ./...` 报 `undefined: bytes`。
这是指纹守护的第三个盲区：**导入块的增删**（前两个是 11-05 的 helper 撞名、11-06 的语义安放）。
解完冲突先跑 `go build`（不是只跑 `gofmt`）就能立刻撞上它。

**指纹复核**：合并后逐项确认 `zcodeStartPlan`、`withoutZCodeSystem`、`systemTextOf`、
`zcodeWorkDir`（callerForms 与 turnForms 的 `<system-reminder>` 作用域）、forwardOnce 调用点存活；
上游侧 `git grep` 仍一个都没有。`go build ./...`、`gofmt -l .`（干净）、`go vet ./...`、fork 的
网关测试全绿。合并头 `2064f2b75`。

**基线对照没有跑脚本，直接用两条硬判据**（与 11-12 同法；脚本上轮会卡在多包基线重跑）：
1. 19 个失败包里 18 个与上游**逐字节相同**（`git diff --stat upstream/main..HEAD -- internal/<pkg>`
   零输出；fork 只改 `internal/gateway` 加 docs/scripts），红不可能是 fork 引起的；
2. `internal/gateway` 的 8 个红在**纯上游 `f9807c5e8`** 树上逐一复现，签名相同：

| 测试 | 纯上游上的签名 |
| --- | --- |
| `TestClaudeAsRootEnv` | `want [… "IS_SANDBOX=1"]`：断言 Linux 行为，Windows 上不加该变量 |
| `TestSweepBridgeProjectsTakesOnlyTheBridgesFolders` | `symlink …: A required privilege is not held by the client`（symlink 权限） |
| `TestHandedOverGatewayFinishesItsStream` 等 5 个 handover | `file tcp 127.0.0.1:…: A device attached to the system is not functioning`（Windows loopback 文件句柄，10-31 记的 #3568 同类） |
| `TestHubRootsOfACodexThread` | `called for {Roots:[] …}, want the turn's workspace`（`/work/repo` 在 Windows 不是绝对路径，11-01 记过） |

又在纯上游树上顺手复现了几个新面孔（都在与上游逐字节相同的包里，双保险）：`TestEveryRouteHasACommandOrIsNamed`
（上游新路由 `POST /api/quit/disconnect` 没进 CLI 映射表——**上游自己漏的**）、
`TestFreedHeapLeavesFootprint`（新 `build/darwin` 包，Windows 上 `go -overlay` 的临时路径失败）、
`TestSQLiteSurvivesMalformedEnv`（Windows `fork/exec … The parameter is incorrect`）、
`TestPageAwayLetsStatsGo`、`TestProxyCheckSaysAProxyPassedBy`、`TestSlowTransferIsNotCutShort`
（10-31 记的 `SetReadBuffer` 类）、`TestLoadConcurrentWithSavesAndEdits`（Windows rename 文件锁）。
结果：82 个包 ok、19 个包 FAIL、118 个红测试，**0 回归**。

**构建时上游又前进了 5 个提交**（`f9807c5e8→8df7885d4`，脚本第二次 fetch 后自动合并
`9535b8a40`，无冲突）。这 5 个提交只碰 `claudetui`/`cli`/`gui` 六个文件，其中 `ec5b96c44`（#6786）
恰好把上面那个路由守卫红修了，`3173c4f41` 又给 gui 加了同一张清单的守卫。
按"记录必须落在推送头"，在推送头 `9535b8a40` 上单独重跑了这三个包：红测试集与套件内**完全一致，
唯一变化是 `TestEveryRouteHasACommandOrIsNamed` 转绿，无新增红**（推送头净红数 117）。
其余 16 个失败包在两棵树之间零改动，不必重跑。

**构建与安装**：`v0.1.4269-38-g9535b8a40`（104,633,856 字节，PE subsystem=2，资源版本 0.1.4269），
应用正在跑，改名法装上 `D:\magpie`，旧版留档 `.bak-v0.1.3788-34-g3ccbdd13e`（91,620,352 字节）。
运行中的进程仍服务旧构建，要从托盘退出再启动，新版本才接手。

**推送**：`git push origin main` fast-forward（`278db32c2..9535b8a40`），一次成功。

### 11-22（v0.1.4269→v0.1.4676，**541 提交**；19 包 142 红，0 回归）

**拉取通道这次先失败后换道**：HTTPS（`-c http.proxy=http://127.0.0.1:7897`）两次都在约 9 分钟、
45–52% 处被对端掐断（`curl 56 schannel: server closed abruptly (missing close_notify)` → `RPC failed`
→ `early EOF`），本地 `upstream/main` 原地不动，`git rev-list --count` 会显示 0——**别据此当没有新提交**，
先 `git ls-remote upstream refs/heads/main` 核对远端真实头。改用 SSH over 443 + 本机代理一次拉完
（~43 MB pack，约 15 分钟）：

```
GIT_SSH_COMMAND='ssh -p 443 -i ~/.ssh/Project_JGame_Ugit -o IdentitiesOnly=yes -o ProxyCommand="connect -H 127.0.0.1:7897 ssh.github.com 443"' \
  git fetch ssh://git@ssh.github.com:443/yetone/magpie.git 'refs/heads/*:refs/remotes/upstream/*' --tags --prune --progress
```

**合并**：无冲突。上游也改了 fork 拥有的 `internal/gateway/anthropic_shapes.go`、`internal/gateway/gateway.go`
和 `docs/subsystems/gateway-routing.md`、`docs/subsystems/provider-plugins.md`，四处都自动合并成功。
合并头 `6909d1b49`。

**指纹复核**：合并后逐项确认 `zcodeStartPlan`、`withoutZCodeSystem`、`systemTextOf`、
`zcodeWorkDir`（callerForms 与 turnForms 的 `<system-reminder>` 作用域）、forwardOnce 调用点存活；
上游侧 `git grep` 仍一个都没有。`go build ./...`、`gofmt -l .`（干净）、`go vet ./...`、
fork 的网关测试（含 `TestAllCompile`）全绿。

**基线对照没有跑脚本，直接用两条硬判据**（与 11-12、11-16 同法；脚本上轮会卡在多包基线重跑）：
1. 19 个失败包里 18 个与上游**逐字节相同**（`git diff --stat upstream/main..HEAD -- internal/<pkg>`
   零输出；fork 只改 `internal/gateway` 加 docs/scripts），红不可能由 fork 引起；
2. `internal/gateway` 的 14 个红在**纯上游 `700f4127e`** 树上逐一复现，签名相同（仅随机端口和
   临时路径不同）。

14 个 gateway 红中 8 个是历史已知（`TestClaudeAsRootEnv`、5 个 handover 测试、
`TestHubRootsOfACodexThread`、`TestSweepBridgeProjectsTakesOnlyTheBridgesFolders`），6 个是上游本轮
新增的 WebSocket relay/socket 测试新面孔：

| 测试 | 纯上游上的签名 |
| --- | --- |
| `TestOpenAIProviderTurnsGoOverWebSocketByDefault`、`TestRelayTurnsGoOverWebSocketByDefault`、`TestRelayDeltaNotAnsweredAsOneGoesWhole`、`TestRelaySocketErrorGoesOverHTTP`、`TestRelayRefusedSocketIsLeftToHTTPForHours` | `a reply without its end: : keepalive`（固定等待 80s / 245s；Windows 上 relay 的回复流不结束） |
| `TestOpenAIProviderSocketOffNeverDials` | 单跑时**真实请求到 api.openai.com**（`401 … Incorrect API key provided: sk-oai`，带 request id）；与上一个测试同进程跑则签名变成 200 keepalive。纯上游单跑同样是真实 401，合并头与上游逐字一致——**上游测试隔离缺陷**（`Resolve` 的假上游在该用例里没生效，测试会触网），不是回归 |

其余 18 个包的红全部落在与上游逐字节相同的代码里（symlink 权限 / Keychain / loopback 文件句柄 /
分配字节上限 / Windows 路径断言等已知类）。结果：86 个包 ok、19 个包 FAIL、142 个红测试，**0 回归**。

**构建与安装**：`v0.1.4676-40-g6909d1b49`（116,108,288 字节，PE subsystem=2，资源版本 0.1.4676），
应用正在跑，改名法装上 `D:\magpie`，旧版留档 `.bak-v0.1.4269-38-g9535b8a40`。运行中的进程仍服务
旧构建，要从托盘退出再启动，新版本才接手。

**推送**：`git push origin main` fast-forward（`9130fe2d4..6909d1b49`），默认 ssh 通道一次成功。

### 11-25（v0.1.4676→v0.1.4777，**133 提交**；19 包 150 红，0 回归）

**拉取**：HTTPS + 本机代理这次一次拉完（~60 秒，未触发 11-22 记的掐断；远端真实头先
`git ls-remote upstream refs/heads/main` 核对为 `e6f4af3f9`）。`fork-sync.sh` 调查模式：
upstream 领先 133、fork 领先 41，文件重叠 `docs/subsystems/gateway-routing.md`、
`docs/subsystems/provider-plugins.md`、`internal/gateway/gateway.go`，指纹
（`zcodeStartPlan`／`zcodeWorkDir`）上游侧仍然一个都没有。

**合并**：无冲突，合并头 `22930db90`。上游又改了 fork 拥有的 `anthropic_shapes.go`、
`gateway.go`、`workdir.go`、`workdir_test.go` 与两份子系统文档，都自动合并成功。
合并后逐项复核指纹：`zcodeWorkDir` 仍在 `callerForms` 与 `turnForms` 的
`<system-reminder>` 作用域里（`workdir.go:73,88`），`workPlace` 仍读 `ToolResult`
（`workdir.go:122`），`zcodeStartPlan` 调用点仍在 `gateway.go:6996` 的 forwardOnce 里，
`systemTextOf`／`withoutZCodeSystem` 都在。`go build ./...`、`gofmt -l .`（干净）、
`go vet ./...`、fork 的网关测试全绿。

**本轮起改用"纯上游树复现"做回归判据**，不再跑 `fork-suite-compare.sh`（它上轮起会卡在
多包基线重跑）：`git worktree add /tmp/up upstream/main`，把套件里的失败包在纯上游树上
重跑同一组测试。凡纯上游同样红、或该包与上游**逐字节相同**（`git diff --quiet
upstream/main..HEAD -- <pkg>`，本轮 20 个失败包里 19 个如此，fork 只改
`internal/gateway`）→ 与 fork 无关；剩下的才是真候选。这条判据比签名对照更硬，
也比跑整包基线快得多。

20 个失败包里 19 个与上游逐字节相同，`internal/gateway` 的 18 个红也全部在纯上游
`e6f4af3f9` 上以相同签名复现：

| 测试 | 签名 |
| --- | --- |
| `TestClaudeAsRootEnv` | `want [… "IS_SANDBOX=1"]`：断言 Linux 行为 |
| `TestSweepBridgeProjectsTakesOnlyTheBridgesFolders` | `symlink …: A required privilege is not held by the client` |
| `TestHandedOverGatewayFinishesItsStream` 等 5 个 handover | `file tcp 127.0.0.1:…: A device attached to the system is not functioning`（Windows loopback 文件句柄） |
| `TestHubRootsOfACodexThread` | `called for {Roots:[] …}`（`/work/repo` 在 Windows 不是绝对路径） |
| `TestArtifactPageStore` 等 4 个 artifact | `TempDir RemoveAll … data.db: The process cannot access the file`（Windows 文件锁） |
| `TestOpenAIProviderTurnsGoOverWebSocketByDefault`、`TestOpenAIProviderSocketOffNeverDials` | **真实请求到 api.openai.com**：`401 … Incorrect API key provided: sk-oai`（带 request id）——`Resolve` 的假上游在这两例里没生效，测试会触网，上游测试隔离缺陷 |
| `TestRelay*` 4 个 socket | `200, a reply without its end: : keepalive`（固定等待 80s/244s；Windows 上 relay 的回复流不结束） |

`internal/settings` 的 `TestSaveConcurrent`（`284 incomplete-file reads`）是唯一"合并头红、
纯上游整包跑没红"的，但该包与上游**逐字节相同**且在合并头上单跑整包同样只有
`TestSharedCheckedReadsOnceAndKnowsUnknown` 一个红——它是满套件负载下读者读到半写文件的
Windows rename 缺陷，不是新回归。翻转也有两例：`TestRestartWaitsForTheOldWebView`、
`TestWebViewComesBackFromEachProcessEnd` 只在纯上游树上红，纯负载相关。

其余 19 个失败包的红全部落在与上游逐字节相同的代码里（symlink 权限 / Keychain /
`git push exit status 0xc0000005` / Bun 1.3.14 对 `git+file:///` 的崩溃 / `%AppData%`
未定义 / 分配字节上限 / Windows 路径断言 / WSL 未安装）。结果：88 个包 ok、
19 个包 FAIL、150 个红测试，**0 回归**。

**构建与安装**：`v0.1.4777-44-g22930db90`（117,647,872 字节，PE subsystem=2，
资源版本 0.1.4777），应用正在跑，改名法装上 `D:\magpie`，旧版留档
`.bak-v0.1.4676-40-g6909d1b49`。运行中的进程仍服务旧构建，要从托盘退出再启动，
新版本才接手。

**推送**：`git push origin main` fast-forward（`eb43e7afc..22930db90`），
默认 ssh 通道一次成功。

### 11-28（v0.1.4777→v0.1.5022，**406 提交**；19 包 149 红，0 回归）

**拉取**：HTTPS + 本机代理一次拉完（未触发 11-22 记的掐断；远端真实头先
`git ls-remote upstream refs/heads/main` 核对为 `00bfddac0`）。`fork-sync.sh` 调查模式：
upstream 领先 406、fork 领先 43，文件重叠 `docs/subsystems/gateway-routing.md`、
`docs/subsystems/provider-plugins.md`、`internal/gateway/anthropic_shapes.go`、
`internal/gateway/gateway.go`，指纹（`zcodeStartPlan`／`zcodeWorkDir`）上游侧仍然一个都没有。

**合并**：无冲突，合并头 `1fda56925`。上游又改了 fork 拥有的 `anthropic_shapes.go`、
`gateway.go` 与两份子系统文档，都自动合并成功。合并后逐项复核指纹：`zcodeWorkDir` 仍在
`callerForms` 与 `turnForms` 的 `<system-reminder>` 作用域里（`workdir.go:73,88`），
`zcodeStartPlan` 调用点仍在 `gateway.go:7194` 的 forwardOnce 里，
`systemTextOf`／`withoutZCodeSystem` 都在（`anthropic_shapes.go:724,736,780`）。
`go build ./...`、`gofmt -l .`（干净）、`go vet ./...`、fork 的网关测试全绿。

**套件第一次没跑成**：起跑命令写成了
`go test ... 2>&1 | tee /tmp/fork-suite.log | tail -n 0`，`tail -n 0` 提前退出、`tee` 随之
退出，日志 0 字节而测试进程还在空转。终止后用 `> /tmp/fork-suite.log 2>&1` 直写重跑。
教训：套件日志直写文件，别接一条会提前退出的管道。

**回归判定**（与 11-25 同法，不跑 `fork-suite-compare.sh`）：92 个包 ok、19 个包 FAIL、
149 个红测试（上轮 150）。19 个失败包里 18 个与上游**逐字节相同**
（`git diff --quiet upstream/main..HEAD -- <pkg>`，fork 只改 `internal/gateway` 加
docs/scripts）。`internal/gateway` 的 14 个红在**纯上游 `00bfddac0`** 树上逐一复现，
测试集合（`diff` 为空）与签名完全一致：

| 测试 | 签名 |
| --- | --- |
| `TestClaudeAsRootEnv` | `want [… "IS_SANDBOX=1"]`：断言 Linux 行为 |
| `TestSweepBridgeProjectsTakesOnlyTheBridgesFolders` | `symlink …: A required privilege is not held by the client` |
| `TestHandedOverGatewayFinishesItsStream` 等 5 个 handover | `file tcp 127.0.0.1:…: A device attached to the system is not functioning`（Windows loopback 文件句柄） |
| `TestHubRootsOfACodexThread` | `called for {Roots:[] …}, want the turn's workspace`（`/work/repo` 在 Windows 不是绝对路径） |
| `TestOpenAIProviderTurnsGoOverWebSocketByDefault`、`TestOpenAIProviderSocketOffNeverDials` | **真实请求到 api.openai.com**：`401 … Incorrect API key provided: sk-oai`——`Resolve` 的假上游在这两例里没生效，测试会触网，上游测试隔离缺陷 |
| `TestRelay*` 4 个 socket | `200, a reply without its end: : keepalive`（固定等待；Windows 上 relay 的回复流不结束） |

其余 18 个包的红全部落在与上游逐字节相同的代码里（symlink 权限 / WSL 未安装 / Keychain /
`%AppData%` 未定义 / `git push exit status 0xc0000005` / 分配字节上限 / TempDir 文件锁 /
Windows 路径断言等已知类）。本轮新面孔同样属已知类或上游自己的红：
`TestHostRunsAsMagpieBun` 取回的 magpie-bun 1.4.2 报 `This version of %1 is not compatible
with the version of Windows you're running`（可执行架构不匹配），
`TestEveryFieldLabelHasTUIZh` 是上游自己的 zh 标签守卫（hermes 的 `profile:default` 缺中文），
`TestLivePathNamedOnce` 是分配上限，`TestDimBusyKeepsLastRead` 是 TempDir 文件锁。
结果：**0 回归**。

**上游在套件期间又前进了 19 个提交**（`00bfddac0→71bb9c6fd`，v0.1.5022→v0.1.5035，
含 `internal/gateway/gateway.go` 与 `docs/subsystems/gateway-routing.md`）。本轮按手册
"推送与记录落在已测试的合并头"收尾：推送头是 `1fda56925`，这 19 个提交留给下一轮合并
（`git merge-base` 之后仍只算增量，无需清理）。

**构建与安装**：`v0.1.5022-44-g1fda56925`（113,612,288 字节，PE subsystem=2，
资源版本 0.1.5022；比上轮小 4.0MB，来自上游把 goja 换成 moejs 及 protobuf/grpc 精简），
应用正在跑，改名法装上 `D:\magpie`，旧版留档
`.bak-v0.1.4777-44-g22930db90`。运行中的进程仍服务旧构建，要从托盘退出再启动，
新版本才接手。

**推送**：`git push origin main` fast-forward（`2945a9f5e..1fda56925`），
默认 ssh 通道一次成功。

### 12-03（v0.1.5022→v0.1.5450，**919 提交**；20 包 159 红，0 回归）

> 12-04 复核更正：本节原写 149 红（提交 `c944fb8d1` 的信息同），当天日志的实际数字是
> **159 个顶层红测试**（按包归属求和 1+39+1+1+1+4+1+1+9+29+54+6+1+1+5+1+1+1+1+1）；
> 原「新增 23 个新面孔」的举例把旧面孔混了进去；`workdir.go:114` 应为 `:122`；
> 「上游在套件期间没有前进」和「直写文件，没有接管道」两条都不实。逐条已在下文改正。

**拉取**：HTTPS + 本机代理一次拉完（~2 分钟，未触发 11-22 记的掐断；远端真实头先
`git ls-remote upstream refs/heads/main` 核对为 `23d98df11`）。`fork-sync.sh` 调查模式：
upstream 领先 919、fork 领先 45，文件重叠 `docs/subsystems/gateway-routing.md`、
`docs/subsystems/provider-plugins.md`、`internal/gateway/anthropic_shapes.go`、
`internal/gateway/gateway.go`，指纹（`zcodeStartPlan`／`zcodeWorkDir`）上游侧仍然一个都没有。

**合并**：无冲突，合并头 `9fb18b706`。上游也改了 fork 拥有的 `anthropic_shapes.go`、
`gateway.go` 与两份子系统文档，都自动合并成功。合并后逐项复核指纹：`zcodeWorkDir` 仍在
`callerForms` 与 `turnForms` 的 `<system-reminder>` 作用域里（`workdir.go:73,88`），
`workPlace` 仍读 `ToolResult` 部件（`workdir.go:122`），`zcodeStartPlan` 调用点仍在
`gateway.go:7655` 的 forwardOnce 里（`fitUserBetas` 之后），
`systemTextOf`／`withoutZCodeSystem` 都在（`anthropic_shapes.go:727,739,783`）。
`go build ./...`、`gofmt -l .`（干净）、`go vet ./...`、fork 的网关测试全绿。
合并头相对上游的净 delta：`internal/gateway` 7 个文件（3 源码 + 1 fixture + 3 测试）
+ docs 3 份（含本文）+ scripts 2 个，共 12 个文件。

**回归判定**（11-25 起的两条硬判据，纯上游树复现）：

1. 20 个失败包里 19 个与上游**逐字节相同**
   （`git diff --quiet upstream/main..HEAD -- <pkg>`，fork 只改 `internal/gateway`），
   红不可能是 fork 引起的；
2. `internal/gateway` 的 9 个红全部在**纯上游 `23d98df11`** 树上复现，签名相同：
   - 7 个直接以相同 `-run` 复现（socket/relay/触网类，见下表）；
   - 2 个历史已知面孔单独 `-run` 复现：`TestClaudeAsRootEnv`（`want [… "IS_SANDBOX=1"]`：
     断言 Linux 行为）、`TestSweepBridgeProjectsTakesOnlyTheBridgesFolders`
     （`symlink …: A required privilege is not held by the client`）。

| 测试 | 签名 |
| --- | --- |
| `TestClaudeAsRootEnv` | `want [… "IS_SANDBOX=1"]`：断言 Linux 行为 |
| `TestSweepBridgeProjectsTakesOnlyTheBridgesFolders` | `symlink …: A required privilege is not held by the client` |
| `TestOpenAIProviderTurnsGoOverWebSocketByDefault`、`TestOpenAIProviderSocketOffNeverDials` | **真实请求到 api.openai.com**：`401 … Incorrect API key provided: sk-oai`——`Resolve` 的假上游在这两例里没生效，测试会触网，上游测试隔离缺陷 |
| `TestRelay*` 4 个 socket | `200, a reply without its end: : keepalive`（固定等待 77s/233s；Windows 上 relay 的回复流不结束） |
| `TestOpenAIImagesKeepProxyAlive` | `Post "https://api.openai.com/v1/images/generations": remote error: tls: handshake failure`（真实请求触网） |

另还原出**套件里 159 个红测试逐个的归属包**（按源码搜索每个测试函数的所在包，
别按 `FAIL` 行附近的顺序猜——多包并行输出不按包序：internal/agent 39、internal/library 54、
internal/gui 29、internal/gateway 9、claudetui 4、sessions 5、其余零散，合计 159）。
与上轮相比新增 **23 个上游本轮新面孔**：
`TestAgyAppQuitOnMac`、`TestOpenMausBotBotsMoveToTheAPIEngine`、`TestOpenMausBotBotsMovedOnRestart`、
`TestPIDesktopRestart`、`TestOpenAIImagesKeepProxyAlive`、`TestPluginPageScriptHashIsOfParsedText`、
`TestCollectAgentFilesLeavesSecretsAndMagpie`、`TestPutAgentFilesMerges`、
`TestBiliCollisionWindowsRetriesFailedVersion`、`TestGitInstallLeavesTheTypedTokenOut`、
`TestGitSignInLeavesTheTypedTokenOut`、`TestWSLOmpProfilesGetTheirOwnLibraryTarget`、
`TestRegroupGitKeepsRepoCase`、`TestRegroupGitKeepsRefCase`、`TestRegroupGitRejectsStaleFrom`、
`TestGitProbeNotesAndBindsTheSameCopy`、`TestRegroupGitTracedFromLockOrCheckout`、
`TestRegroupGitNotesOlderCopiesAndKeepsOtherSources`、`TestRegroupGitLeavesTheCheckoutsTokenOut`、
`TestRemoteSkills`、`TestSameNameSkillKinds`、`TestKeptCallsHoldNoText`、`TestBridgeGuarded`。
全部落在与上游逐字节相同的包里（判据 1 即与 fork 无关）；其中读到的签名属已知类：
`git push` 的 `exit status 0xc0000005`（9 个 RegroupGit/Git* 用例）、
WSL/symlink 权限（`TestWSLOmpProfilesGetTheirOwnLibraryTarget`、`TestSameNameSkillKinds`）、
Windows 文件模式断言（`TestKeptCallsHoldNoText`、`TestBridgeGuarded`：`kept file mode -rw-rw-rw-`）。
12-04 的套件把同一批面孔又跑了一遍，签名与归类见 12-04 节。结果：95 个包 ok、
20 个包 FAIL、**159 个红测试**（提交信息里的 149 是笔误），**0 回归**。

**构建与安装**：`v0.1.5450-46-g9fb18b706`（119,699,456 字节，PE subsystem=2，
资源版本 0.1.5450；比上轮大 6.1MB），应用正在跑，改名法装上 `D:\magpie`，旧版留档
`.bak-v0.1.5022-44-g1fda56925`。运行中的进程仍服务旧构建，要从托盘退出再启动，
新版本才接手。

**推送**：`git push origin main` fast-forward（`83f040336..9fb18b706`），
默认 ssh 通道一次成功。推送头是套件跑过的合并头；上游在 12-03 套件期间其实前进了
3 个提交（`b7b166d52`、`e3a5cc059`、`5783c3dd0`），推送后又有 `18ce2cf15`——这 4 个
没有被当轮测试，12-04 合并时一并带上（在本轮 258 个提交之内）。

**本轮脚本记录**：`fork-sync.sh --yes --push --suite --install 'D:\magpie'` 一条命令跑完
调查→合并→验证→45m 套件→构建→安装→推送，exit 0。**exit 0 只表示流程跑完**，套件是红的
（159 个顶层红测试），0 回归由上面的两条判据得出。同步日志
`/tmp/fork-sync-20261203-083019.log` 保留；套件日志 `/tmp/fork-suite.log` 已被 12-04 的
运行覆盖（教训：跑完先复制成带日期的名字）。第 6b 步仍然走
`tee | grep | tail -5`，日志文件本身完整，但 grep 没带 `-a`，撞上输出里的 NUL 字节后
只打印 `Binary file (standard input) matches`，终端摘要不可用；12-04 起脚本改成
`grep -a` 并打印失败包数与顶层红测试数。

### 12-04（v0.1.5450→v0.1.5545，**258 提交**；20 包 154 红，0 回归）

**拉取**：HTTPS + 本机代理一次拉完（~2 分钟；远端真实头先
`git ls-remote upstream refs/heads/main` 核对为 `d13028ad2`）。调查：upstream 领先 258、
fork 领先 47，文件重叠仍是 `docs/subsystems/gateway-routing.md`、
`docs/subsystems/provider-plugins.md`、`internal/gateway/anthropic_shapes.go`、
`internal/gateway/gateway.go`，指纹上游侧一个都没有，dry-run 合并无冲突。

**合并**：无冲突，合并头 `b219b6165`。上游也改了 fork 拥有的 `anthropic_shapes.go`、
`gateway.go` 与两份子系统文档，都自动合并成功。合并后逐项复核指纹：`zcodeWorkDir`
（`workdir.go:46`；`callerForms` `:73`、`turnForms` 的 `<system-reminder>` `:88`）、
`workPlace` 仍读 `ToolResult`（`workdir.go:122`）、`zcodeStartPlan` 调用点仍在
`gateway.go:7871` 的 forwardOnce 里（`fitUserBetas` 之后），
`systemTextOf`／`withoutZCodeSystem`（`anthropic_shapes.go:751,763,807`）都在，上游侧
`git grep` 仍为空。`go build ./...`、`gofmt -l .`（干净）、`go vet ./...`、fork 的网关测试
（0.890s）全绿。

**额外验了 code-standards 的跨系统项**（脚本只跑原生）：`GOOS=linux go vet -tags nogui ./...`、
`GOOS=windows go vet ./...`、`go build .`、`GOOS=linux go build -tags nogui .`、
`GOOS=windows go build .` 全部通过。`go test -tags nogui ./...` **没跑**（同一台机一次一个
套件；合并进来的 Go 代码与上游 `d13028ad2` 逐字节相同、上游 CI 跑过；fork 的 Go delta 本轮
零改动，已被默认 tag 的全量套件覆盖）。

**套件**：开始后先把 `/tmp/fork-suite.log` 复制为 `/tmp/fork-suite-1204.log`（11-28/12-03 的
教训：下一次运行会覆盖它），再用 `grep -a` 统计。结果：98 个包 ok、20 个包 FAIL、
**154 个顶层红测试**（含子测试的 `--- FAIL` 行共 206 行；按测试函数所在包归属：
internal/library 54、internal/agent 35、internal/gui 27、internal/gateway 11、plugin 7、
claudetui 4、sessions 3、其余零散，合计 154）。

**回归判定**（11-25 起的两条硬判据）：
1. 20 个失败包里 19 个与上游**逐字节相同**（`git diff --quiet upstream/main..HEAD -- <pkg>`，
   fork 只改 `internal/gateway`），红不可能由 fork 引起；
2. `internal/gateway` 的 11 个红**全部在纯上游 `d13028ad2` 树上复现**：10 个以同一 `-run`
   一次复现、签名相同；`TestMaskedRecordKeepsSentAndBack` 在纯上游**单跑也红**，签名同样是
   记录里 `Sent:` 为空（与 `-run 'TestMasked'` 一组跑反而绿——测试顺序相关的上游隔离缺陷，
   不是回归）。

| 测试 | 签名 |
| --- | --- |
| `TestClaudeAsRootEnv` | `want [… "IS_SANDBOX=1"]`：断言 Linux 行为 |
| `TestSweepBridgeProjectsTakesOnlyTheBridgesFolders` | `symlink …: A required privilege is not held by the client` |
| `TestOpenAIProviderTurnsGoOverWebSocketByDefault`、`TestOpenAIProviderSocketOffNeverDials` | **真实请求到 api.openai.com**：`401 … Incorrect API key provided: sk-oai`（`Resolve` 的假上游在这两例里没生效，上游测试隔离缺陷） |
| `TestRelay*` 4 个 socket | `200, a reply without its end: : keepalive`（固定等待；Windows 上 relay 的回复流不结束） |
| `TestOpenAIImagesKeepProxyAlive` | 真实请求 `api.openai.com`：`EOF` / `tls: handshake failure` |
| `TestStepFunReasoningFormat`（本轮唯一新面孔） | **真实请求到 StepFun**：`401 … StepFun: Incorrect API key provided`——上游测试触网 |
| `TestMaskedRecordKeepsSentAndBack` | 记录里 `Sent:` 空；纯上游单跑同红、与 `TestMasked` 组同跑转绿，顺序相关的隔离缺陷 |

其余 18 个包的红全部落在与上游逐字节相同的代码里（已知类：`git push` 的
`exit status 0xc0000005`、WSL/symlink 权限、Windows 文件模式断言、Bun 1.3.14 对
`git+file:///` 的崩溃、`%AppData%`、TempDir 文件锁、分配上限、Windows 路径断言、
上游自己的守卫如 `TestEveryAgentInLibrary`／`TestEveryFieldLabelHasTUIZh`）。
结果：**0 回归**。

**GUI 套件与站点生成器**：`git diff --quiet upstream/main..HEAD -- internal/gui` 与
`-- site` 都为空（本轮 fork delta 不含这些树，上游 CI 跑过 GUI 的 Playwright 套件），
故都没有另跑；文档改动只在 `docs/`（不是 `site/public/docs` 的页面，不进
`docs-index.sums`／搜索索引）。

**构建配方修正（本轮发现）**：`fork-sync.sh` 的构建还是 10-30 的配方
（只 `production,comlauncher`、只 amd64），而 `release-windows` 后来加了 `assets-pack`
（11-11）、`conpty-pair`（11-16）、`grpcnotrace`（11-28）并改成双架构——12-03 装进
`D:\magpie` 的不是发布等价物。`ae4145f0f` 把脚本和本文 §一/§七/§八 对齐到当前
`release-windows`，并让脚本自己校验 PE subsystem=2 与 `VersionInfo.FileVersion`。
本轮 `--suite` 先按旧配方装过一次（`v0.1.5545-48`，121,101,312 字节）；修正后按
`--build-only --install` 重建换成发布等价构建。

**构建与安装**：`v0.1.5545-50-g95ae9eead`（114,719,744 字节，PE subsystem=2，
resources 0.1.5545；`assets-pack` + `conpty-pair`（ConPTY 1.25.260930003）+ 双架构
winres 做齐，tag 组 `production,comlauncher,packedassets,conptypair,grpcnotrace`；
比旧配方的 121.1MB 小 6.4MB，来自 grpcnotrace/packedassets）。`dist/` 同时产出
`magpie-windows-arm64.exe`（105,264,640 字节）与 `magpie-cli.exe`（100,912,640 字节）。
应用正在跑，改名法装上 `D:\magpie`，旧版留档
`.bak-v0.1.5545-48-gb219b6165`（即上面那个旧配方构建）。运行中的进程仍服务旧构建，
要从托盘退出再启动，新版本才接手。

**推送**：合并 `c944fb8d1..b219b6165` 已 fast-forward 推上（默认 ssh 一次成功）；
配方修正 `ae4145f0f`、12-03 更正 `95ae9eead` 与本记录随后一起推送。

**上游在套件/构建期间又前进了**（`d13028ad2→107d2dd3b`）。按"记录落在已测试的合并头"
收尾：推送头是 `b219b6165` 加 docs/scripts 提交，这些新提交留给下一轮合并。

## 四、远端仓库的处理

- **推送**：`git push origin main`，永远是 fast-forward（合并方式保证不改写历史）。禁止 rebase
  fork 自有提交后强推。
- **拉取通道**：HTTPS（`-c http.proxy`）的大增量会在约 9 分钟被对端掐断
  （`curl 56 schannel: server closed abruptly`），本地 ref 原地不动；11-22 起大增量改走 SSH over 443
  + 本机代理并显式 refspec 拉 `upstream`（命令见 11-22 节），fetch 完用
  `git ls-remote upstream refs/heads/main` 核对远端真头。推送仍默认 `git push origin main`（ssh）在 11-06、11-07 两轮都一次成功；10-31 与
  11-05 遇到过 22 端口直连被重置，备用通道是 SSH over 443 + 本机代理
  （`ssh://git@ssh.github.com:443/…` + `ProxyCommand=connect -H 127.0.0.1:7897`）。一次性用法：

  ```
  GIT_SSH_COMMAND='ssh -p 443 -i ~/.ssh/Project_JGame_Ugit -o IdentitiesOnly=yes -o ProxyCommand="connect -H 127.0.0.1:7897 ssh.github.com 443"' \
    git push ssh://git@ssh.github.com:443/Peoley199/magpie.git main
  ```
- **下次同步的起点**：合并后 `git merge-base main upstream/main` 就是上游最新提交——后续
  `git fetch upstream && git merge upstream/main` 天然只算增量，无需任何清理。
- **tag**：上游 tag 用 `git fetch upstream --tags` 补拉；版本号以 `git describe --tags upstream/main`
  为准（11-07 时是 v0.1.3216 = 665b9aff1）。
- 合并提交信息按惯例：一行主题（提交数 + fork 修复保留）+ 正文（上游要点、fork 修复为何保留、
  冲突情况、跑了什么）。

## 五、构建

构建与安装的完整步骤见 [§七](#七桌面版构建与安装dmagpie)。要点：桌面应用走 release-windows
那组命令（go-winres + comlauncher + `-H windowsgui`），**不要**用普通 `go build`；纯 CLI 用
`-tags nogui` + `CGO_ENABLED=0`。产物放 `dist/`（上游 .gitignore 已忽略，不污染工作树）。

## 六、脚本实测记录（2026-10-30，全部通过）

`fork-sync.sh` 各路径实跑：
- **调查模式**（无参数）：拉取 → 双向计数 → fork 提交清单 → 文件重叠 → 指纹核查 → 干跑合并并验证
  指纹存活，然后停止，零改动；
- **全流程**（`--yes`）：自动合并 cdf8151a→ffa07395（4 提交，含 Responses WebSocket #4058），
  `go build ./...`、`gofmt`、`go vet`、fork 测试全绿；后又自动合并 149 提交
  （ffa07395→v0.1.2232），一次跑通"合并→验证→构建→安装→推送"；
- **构建+安装**（`--build-only --install 'D:\magpie'`）：重建当前头、替换 `D:\magpie` 里的桌面
  应用、旧版留 `.bak-v<版本>`；
- **幂等**（`--yes --push`，上游已全部合入）：正确输出 `nothing to sync` 并退出，不误合并；
- **脏树保护**：工作树有未提交改动时在任何改动前 `STOP`；
- **指纹守护**：上游若采纳同一修复会 `STOP` 让人决策（10-30 因指纹写错误报过一次，见 §二）。

`fork-suite-compare.sh` 从 11-12 起就用不上了：它在"3. 同一个包在基线上重跑"会卡住
（多包 `go test` 的进程长时间无输出）。**11-25 起判回归改用纯上游树复现**——
`git worktree add /tmp/up upstream/main`，把套件里失败的包在纯上游树上重跑同一组测试
（命令见 11-25 节），配合"该包是否与上游逐字节相同"（`git diff --quiet
upstream/main..HEAD -- <pkg>`，0 输出即为相同）。凡满足其一即与 fork 无关。
用完记得 `git worktree remove --force /tmp/up && git worktree prune`。

注意：脚本用 `set -uo pipefail`（**没有** `set -e`），因为脏树检查那行是
`grep -q . && die` 形式——去掉 `set -e` 才不会在正常路径上误中止。

## 七、桌面版构建与安装（D:\magpie）

**桌面应用必须按 Makefile 的 `release-windows` 构建**，不是普通 `go build`。
2026-12-04 起脚本与本节都对齐当前的 `release-windows`（`Makefile:156-164`）；
10-30 写的旧配方（只 `production,comlauncher`、只 amd64、不带打包/ConPTY/grpcnotrace）
从那以后不再是发布等价物——11-11 加的 `packedassets`、11-16 加的 `conptypair`、
11-28 加的 `grpcnotrace`（`LEAN`）都没跟上：

```
go run ./build/assetpack internal/gui/assets internal/gui/assets.zip   # assets-pack
go run ./build/conpty                                                  # conpty-pair（首次要代理访问 nuget.org）
go run github.com/tc-hib/go-winres@v0.3.3 make --in build/windows/winres.json \
    --arch amd64,arm64 --out rsrc --file-version <NUMVER> --product-version <NUMVER>
for arch in amd64 arm64; do
  CGO_ENABLED=0 GOOS=windows GOARCH=$arch go build -trimpath -buildvcs=false -ldflags="-s -w" \
      -o internal/update/launcher-$arch.com ./internal/update/launcher
  CGO_ENABLED=0 GOOS=windows GOARCH=$arch go build \
      -tags production,comlauncher,packedassets,conptypair,grpcnotrace -trimpath \
      -ldflags="-s -w -X main.version=$(git describe --tags --always) -H windowsgui" \
      -o dist/magpie-windows-$arch.exe .
done
rm -f rsrc_windows_*.syso internal/update/launcher-*.com
```

CLI 对应 `release-cli` 的 tag 组：`nogui,packedassets,conptypair,grpcnotrace`。

关键点，漏掉任何一个产物都不对：

| 要素 | 作用 | 怎么验 |
| --- | --- | --- |
| `-H windowsgui` | GUI 子系统，否则启动会弹控制台窗口 | PE 头 subsystem 必须是 **2**（3=console）；脚本现用 PowerShell 读 PE 头校验 |
| `comlauncher` tag | 把 COM launcher 嵌进 exe（开机/快捷方式路径） | `internal/update/com_embed_windows_*.go` |
| go-winres | 图标 + 文件版本资源（资源管理器里显示版本号） | PowerShell `VersionInfo.FileVersion`；脚本校验与前缀 `NUMVER` 一致 |
| `production,comlauncher,packedassets,conptypair,grpcnotrace` | 与发布版同 tag 组：packedassets 把 UI 打成 zip 内嵌（体积/启动），conptypair 给 Windows 10 自带微软 ConPTY（#5205；Windows 11 本可用系统版），grpcnotrace 是 `LEAN` | 未带时二进制偏大/行为不同，编译不报错——只能对照 Makefile 的 tag 列表 |
| `assetpack` / `conpty-pair` 前置 | 生成 `internal/gui/assets.zip` 与 `internal/conptypair/<arch>/`（均被 .gitignore 忽略；conpty 已有完好文件就不下载） | 缺它们时带对应 tag 会编译失败（embed 找不到文件） |

**可复现性已实测**：在 `14d97a93` 上用上面这组命令重建，得到 60,389,888 字节，与用户原来
`D:\magpie\magpie-windows-amd64.exe` 大小完全一致（说明命令就是发布流程的那一组）。新头
`0973e30a` 是 71,850,496 字节，增量来自上游 244 个提交（.text +2.6MB、.rdata +6.9MB），
不是构建参数出差错。

**安装**（脚本 `--install` 自动做）：

```
# 应用没在跑时：
cp -p magpie-windows-amd64.exe magpie-windows-amd64.exe.bak-v<旧版本>   # 旧版留档
cp dist/magpie-windows-amd64.exe magpie-windows-amd64.exe
# 应用正在跑时（Windows 不许覆盖或删除运行中的 exe，但**允许改名**）：
mv magpie-windows-amd64.exe magpie-windows-amd64.exe.bak-v<旧版本>
cp dist/magpie-windows-amd64.exe magpie-windows-amd64.exe
./magpie-windows-amd64.exe --version
```

运行中的进程继续用它那份（已改名的）文件，网关不中断；下次从菜单栏退出再启动，同一路径拿到的
就是新版本。10-31 用这招在 `v0.1.2232` 运行中直接装上了 `v0.1.2244`，网关全程 200。

`D:\magpie` 现有的 `.bak` / `.bak-v0.1.1373` 就是同一套留档约定。GUI 子系统的 exe 从控制台
调用 `--version` 仍有输出，可以直接冒烟。

**不要安装 `dist/magpie.exe`**——那是 console 子系统的开发用构建，装上去会多一个黑窗口。

## 八、验证命令速查

```
# fork 修复核心测试（最快闸门）
HTTPS_PROXY=http://127.0.0.1:7897 go test ./internal/gateway -run 'TestWithoutZCodeSystem|TestWorkDir|TestClaudeMem|TestZCodeStartPlan' -count=1
# 全量（LESSONS：-timeout 45m，tee 落盘，一次一个套件；grep 一律带 -a）
HTTPS_PROXY=http://127.0.0.1:7897 go test -timeout 45m ./... 2>&1 | tee /tmp/full-suite.log
grep -acE '^FAIL\s' /tmp/full-suite.log        # 失败包数
grep -acE '^--- FAIL: ' /tmp/full-suite.log    # 顶层红测试数
# 跨系统编译与 vet（code-standards 的验收项；交叉编译不编译 _test.go，vet 会）
go vet ./...; GOOS=linux go vet -tags nogui ./...; GOOS=windows go vet ./...
go build .; GOOS=linux go build -tags nogui .; GOOS=windows go build .
# 纯上游复现（11-25 起判回归用；跑完清理）
git worktree add /tmp/up upstream/main
(cd /tmp/up && go test ./internal/gateway -run '^TestX$' -count=1)
git worktree remove --force /tmp/up && git worktree prune
```
