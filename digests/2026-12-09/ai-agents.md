# OpenClaw 生态日报 2026-12-09

> Issues: 500 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-09 10:40 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [OpenHuman](https://github.com/tinyhumansai/openhuman)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报｜2026-12-09

> 数据口径：过去 24 小时 GitHub 活跃 Issue 500 条、PR 500 条；新发布版本 1 个。以下优先引用评论最多、近期持续更新及明确标注修复关联的事项。

## 1. 今日速览

- 项目保持极高活跃度：24 小时内更新 500 条 Issues、500 条 PR，并发布 `v2026.12.6`，显示核心开发、缺陷修复和发布验证均在高速运转。
- 活跃面同样很广：287 条 Issue 新开或仍活跃，213 条已关闭；241 条 PR 待合并、259 条已合并或关闭，吞吐与合并节奏较高。
- 今日风险主要集中在 **SQLite 状态库迁移与更新链路**，包括 WAL 发布验证、sidecar inode 替换、B-tree 损坏、Doctor schema 误判以及大库检查超时。
- 安全与权限边界问题仍受关注，涵盖 Slack 交互授权、设备配对码、Teams 角色代理、移动端审批范围和长期运行任务的权限继承。
- 整体健康度可评为“**高活跃、高风险并存**”：修复覆盖面广，但核心存储、升级器和渠道权限类问题仍可能直接影响生产稳定性。

---

## 2. 版本发布

### v2026.12.6

- **版本链接**：[Release v2026.12.6](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6)
- **项目规模**：累计 5,134 commits、3,422 PR、217 contributors。
- **发布说明**：[OpenClaw v2026.12.6](https://docs.openclaw.ai/release)

现有数据中的 release notes 被截断，未提供完整逐项变更清单，因此无法可靠列出所有功能、破坏性变更或迁移步骤。结合当天 Issue 和 PR，发布后仍需重点验证：

1. **SQLite 升级安全**
   - Doctor 的 WAL 发布验证可能使升级处于“部分完成”状态：[Issue #197083](https://github.com/openclaw/openclaw/issues/197083)。
   - WAL sidecar 在运行中的 Gateway 下被替换后可能导致 B-tree 损坏：[Issue #207162](https://github.com/openclaw/openclaw/issues/207162)。
   - 大型状态库的 release validation 可能超过固定 180 秒期限：[Issue #215330](https://github.com/openclaw/openclaw/issues/215330)。
   - 新 schema 被旧版本读取的防护正在补强：[PR #216654](https://github.com/openclaw/openclaw/pull/216654)。

2. **升级后构建和 Gateway 启动**
   - macOS Bun 重装后，LaunchAgent 仍可能服务旧构建：[Issue #216754 / PR #216799](https://github.com/openclaw/openclaw/pull/216799)。
   - Windows npm-to-Git 切换后，被禁用的 Gateway 任务仍可能指向已删除的 npm 路径：[PR #216674](https://github.com/openclaw/openclaw/pull/216674)。

3. **迁移建议**
   - 升级前备份 `~/.openclaw/state/`，特别是 SQLite、WAL、SHM 及相关 sidecar 文件。
   - 对大型状态库预留更长升级和 Doctor 校验时间，避免仅依据固定的 180 秒超时判断升级失败。
   - 升级后确认实际运行的 Gateway 二进制版本，而不只依据“Install verify complete”或任务状态。
   - 在旧版本 Gateway 仍运行时，勿手工删除、替换或重建 SQLite WAL sidecar。

---

## 3. 项目进展

### 3.1 状态数据库与升级可靠性

当天多项 PR 直接围绕 SQLite schema admission、更新器及大型状态库展开：

- **拒绝读取更高版本 schema**：[PR #216654](https://github.com/openclaw/openclaw/pull/216654)  
  防止旧版 OpenClaw 误读由新版写入的状态目录，降低升级降级和版本错配时的数据库损坏风险。

- **schema admission 失败后保持冷状态**：[PR #216829](https://github.com/openclaw/openclaw/pull/216829)  
  修复目录快照 pin 失败后连接仍被标记为 admitted 的问题，使只读更新器可以继续读取数据库头并进行正确判断。

- **会话入口读取保持惰性**：[PR #216816](https://github.com/openclaw/openclaw/pull/216816)  
  避免仅查询入口元数据时触发宽泛的 transcript SQLite accessor，降低不必要的主线程访问和启动开销。

- **Usage 查询改为准确分页**：[PR #216826](https://github.com/openclaw/openclaw/pull/216826)  
  修复长周期 Usage 查询因并列值导致页面扩张的问题，并在 SQL 层直接汇总无 usage table 的会话。

这些修复共同指向一个目标：减少升级器、Doctor 和查询层对 SQLite schema、目录元数据及并发状态的不安全假设。

### 3.2 安装、升级和 Gateway 生命周期

- **macOS Bun 重装后运行新构建**：[PR #216799](https://github.com/openclaw/openclaw/pull/216799)  
  修复安装验证成功但常驻 Gateway 仍服务旧构建的问题。

- **Windows 切换到 Git 安装后保留可运行的禁用任务**：[PR #216674](https://github.com/openclaw/openclaw/pull/216674)  
  避免安装器移除 npm 包后，已禁用 Gateway 的计划任务指向失效路径。

- **CI 使用稳定版 Android qualification pager**：[PR #216831](https://github.com/openclaw/openclaw/pull/216831)  
  修复稳定版客户端使用不兼容 instrumentation pager 导致的发布验证失败。

- **恢复移动端稳定兼容性验证**：[PR #216831](https://github.com/openclaw/openclaw/pull/216831)  
  将稳定客户端的构建版本与相应测试 harness 配对，提升发布流水线可信度。

### 3.3 权限、安全和渠道一致性

- **Slack 交互遵守频道 users 列表**：[PR #215474](https://github.com/openclaw/openclaw/pull/215474)  
  已关闭。防止拥有 DM 权限的用户通过消息快捷操作进入其本无权访问的频道会话。

- **设备配对码要求管理员权限**：[PR #215520](https://github.com/openclaw/openclaw/pull/215520)  
  已关闭。`/pair` 生成移动端 setup code 现在需要 `operator.admin`，与设备准入策略保持一致。

- **Mattermost 按钮点击保留已验证授权**：[Issue #211992](https://github.com/openclaw/openclaw/issues/211992)  
  已关闭。修复按钮事件被固定以 `CommandAuthorized: false` 下发，导致授权所有者点击后仍被降权的问题。

- **移动端显示审批范围**：[PR #215046](https://github.com/openclaw/openclaw/pull/215046)  
  在 iOS 和 Android 批准自动化前展示未来运行、收款人和外部发布等权限范围，降低“Always allow”的盲授权风险。

### 3.4 Web UI、移动端和性能

- **离线保留聊天错误提示**：[PR #216597](https://github.com/openclaw/openclaw/pull/216597)  
  服务端停止后仍能显示可恢复的错误说明，避免通用“view could not load”覆盖实际对话。

- **Chat Details 完整显示输出文件名**：[PR #216836](https://github.com/openclaw/openclaw/pull/216836)  
  解决长文件名前缀相同时无法区分的问题。

- **iOS 压缩图片预览尺寸**：[PR #215800](https://github.com/openclaw/openclaw/pull/215800)  
  避免 1600×1200 图片继续以过高像素量进入 composer，改善内存和滚动性能。

- **恢复 Web UI 浏览器检查**：[PR #216835](https://github.com/openclaw/openclaw/pull/216835)  
  修复文案更新后 web-search 和模型连接测试仍断言旧文本的问题。

- **减少 iOS 无 reaction 消息测量**：[PR #215868](https://github.com/openclaw/openclaw/pull/215868)  
  避免为没有 reaction pill 的消息气泡执行无用的宽度测量和状态写入。

整体看，项目今日不仅在“修功能”，也在加强发布验证、CI 稳定性、状态库兼容以及移动端交互安全，项目整体继续向前推进。

---

## 4. 社区热点

### 4.1 Issues

1. **Post-install Doctor WAL 验证导致升级未完全完成**  
   [#197083](https://github.com/openclaw/openclaw/issues/197083) · 42 条评论  
   诉求集中在升级原子性：更新器已切换新核心并恢复服务，却因 WAL 验证失败拒绝回滚，留下外部插件或状态不一致。社区核心担忧是“升级失败后不知道系统处于哪个版本和哪个一致状态”。

2. **运行中 WAL sidecar inode 被替换导致数据库损坏**  
   [#207162](https://github.com/openclaw/openclaw/issues/207162) · 26 条评论  
   这是生产事故型报告，涉及 B-tree corruption 与 SIGKILL。讨论重点是文件生命周期、WAL sidecar 是否允许在活跃连接下 unlink/recreate，以及更新器与 Doctor 是否共享同一套安全约束。

3. **Beta 更新拒绝已退役 heartbeat 配置**  
   [#200224](https://github.com/openclaw/openclaw/issues/200224) · 21 条评论  
   用户面临两难：保留配置会阻断升级，删除配置又可能恢复已关闭的 heartbeat。社区期待迁移器明确处理废弃配置，而不是要求用户手工猜测。

4. **npm 更新期间 Gateway 长时间停机**  
   [#181662](https://github.com/openclaw/openclaw/issues/181662) · 16 条评论  
   用户要求更新流程具备可预测的短停机窗口，并希望 activating 阶段能服务只读流量或提供明确进度。

5. **旧 session store 迁移阻断更新**  
   [#205202](https://github.com/openclaw/openclaw/issues/205202) · 13 条评论  
   1.3 GiB SQLite 和多个 schema 38 agent 数据库触发 legacy-main 读取失败，反映大型部署的迁移工具链仍有明显缺口。

6. **Signal 同一轮工具调用前的文本被丢弃**  
   [#101793](https://github.com/openclaw/openclaw/issues/101793) · 13 条评论  
   属于直接消息丢失问题。用户期待“先解释、再调用工具”的响应在所有渠道具有一致语义。

7. **Telegram DM 因 pending input 冲突被阻塞最长 24 小时**  
   [#203979](https://github.com/openclaw/openclaw/issues/203979) · 7 条评论  
   首次 transcript persistence 失败后，cancelled pending input 与重投幂等键持续冲突，说明消息重试状态机的终态设计需要重构。

### 4.2 Pull Requests

当天 PR 列表基本没有评论数记录，因此无法提供可靠的“评论最多”排序；以下按影响范围、成熟度和与热门 Issue 的关联度整理：

- **停止旧版本读取新版 schema**：[PR #216654](https://github.com/openclaw/openclaw/pull/216654)  
  状态数据库安全相关，优先级高，值得维护者重点评审。

- **macOS 重装后真正运行新构建**：[PR #216799](https://github.com/openclaw/openclaw/pull/216799)  
  直接解决“安装显示成功、实际仍运行旧版本”的用户信任问题。

- **移动端展示自动化审批范围**：[PR #215046](https://github.com/openclaw/openclaw/pull/215046)  
  安全敏感，直接改善用户对长期授权范围的理解。

- **修复 Slack 交互的频道级授权**：[PR #215474](https://github.com/openclaw/openclaw/pull/215474)  
  已关闭，渠道权限一致性得到加强。

- **管理员才能创建设备 setup code**：[PR #215520](https://github.com/openclaw/openclaw/pull/215520)  
  已关闭，收紧了节点接入面。

- **精确停止事件修复**：[PR #194217](https://github.com/openclaw/openclaw/pull/194217)  
  修复 exact-run `chat.abort` 导致 `run_stopped` 漏报或误报的问题，但目前仍为 waiting on maintainer。

---

## 5. Bug 与稳定性

### P0：可能造成数据损坏、崩溃循环或发布阻断

| 问题 | 影响 | Fix 状态 |
|---|---|---|
| [WAL sidecar inode 被替换导致 B-tree corruption 和 SIGKILL](https://github.com/openclaw/openclaw/issues/207162) | 生产数据库损坏、进程被杀 | 暂无明确 fix PR，标记 `no-new-fix-pr` |
| [Doctor WAL publication verification 令升级部分完成](https://github.com/openclaw/openclaw/issues/197083) | 版本/状态不一致、插件状态残留 | 暂无明确关联 fix PR |
| [Doctor 拒绝带 FTS5 hidden columns 的 schema](https://github.com/openclaw/openclaw/issues/216472) | Gateway outage、crash-loop 风险 | 可关注 schema admission 相关 PR：[#216654](https://github.com/openclaw/openclaw/pull/216654)、[#216829](https://github.com/openclaw/openclaw/pull/216829)，但尚未确认完全覆盖 FTS 场景 |
| [Windows npm-to-Git 后更新所有权识别失败](https://github.com/openclaw/openclaw/issues/213334) | 升级与托管安装判定失败 | 暂无明确 fix PR |
| [首次安装残留 onboarding Gateway 抢占插件生命周期 lease](https://github.com/openclaw/openclaw/issues/184773) | 正式 Gateway 约 4.5 分钟无法启动 | 暂无明确 fix PR |
| [Setup 接受上下文窗口过小的本地模型](https://github.com/openclaw/openclaw/issues/211005) | 首次聊天即失败 | 暂无明确 fix PR；属于 P0 release blocker |
| [大型 SQLite inspection 超过固定 180 秒](https://github.com/openclaw/openclaw/issues/215330) | 稳定版更新反复失败 | 暂无明确 fix PR |

### P1：会话丢失、消息阻塞或网关异常

| 问题 | 影响 | Fix 状态 |
|---|---|---|
| [子代理完成后父 Telegram session 仍 pending](https://github.com/openclaw/openclaw/issues/194024) | 子任务结果无法回传父会话 | 暂无明确 fix PR |
| [Signal 工具调用前文本静默丢失](https://github.com/openclaw/openclaw/issues/101793) | 用户可见内容缺失 | 暂无明确 fix PR |
| [Telegram pending input 幂等冲突持续阻塞](https://github.com/openclaw/openclaw/issues/203979) | DM 最长可被卡住 24 小时 | 暂无明确 fix PR |
| [transcript_events UNIQUE 冲突导致回合失败](https://github.com/openclaw/openclaw/issues/196219) | 并发写入时回复失败 | 暂无明确 fix PR |
| [Windows 插件依赖健康扫描阻塞主线程后 Gateway 子进程退出](https://github.com/openclaw/openclaw/issues/215215) | Gateway crash-loop、缺少崩溃转储 | 暂无明确 fix PR |
| [Teams 委托时丢失成员角色权限](https://github.com/openclaw/openclaw/issues/197338) | 合法授权被拒绝 | 暂无明确 fix PR |
| [更新后 GitHub publication 因缺少 schema 列失败](https://github.com/openclaw/openclaw/issues/211218) | 发布工具不可用 | 暂无明确 fix PR |

### P2：明显 UX、性能与兼容回归

- [npm 更新激活阶段 Gateway 停止约 19 分钟](https://github.com/openclaw/openclaw/issues/181662)：暂无明确 fix PR。
- [cron 历史被 usageFamilySessionIds 永久引用，无法按磁盘预算回收](https://github.com/openclaw/openclaw/issues/179698)：暂无明确 fix PR。
- [Windows 普通聊天本地准备可达数分钟](https://github.com/openclaw/openclaw/issues/208720)：暂无明确 fix PR。
- [Agent 数据库写锁持续 6–12 秒](https://github.com/openclaw/openclaw/issues/208896)：暂无明确 fix PR。
- [Windows 更新与 Doctor 无法刷新 Gateway Scheduled Task](https://github.com/openclaw/openclaw/issues/207674)：暂无明确 fix PR。
- [CLI 不读取仅位于 `~/.config/openclaw/gateway.env` 的配置](https://github.com/openclaw/openclaw/issues/216203)：暂无明确 fix PR。
- [SecretRef 用于 Brave Search 时统一报 provider_error](https://github.com/openclaw/openclaw/issues/214972)：暂无明确 fix PR。
- [iOS 有时只显示 Mermaid 源码](https://github.com/openclaw/openclaw/issues/216656)：暂无明确 fix PR。
- [memory_search 热更新后继续使用旧 manager/config](https://github.com/openclaw/openclaw/issues/198403)：已有可排队修复形态，但仍标记 `no-new-fix-pr`。
- [Skill Workshop fork preparation 触发 worker OOM](https://github.com/openclaw/openclaw/issues/210705)：暂无明确 fix PR。

### 已关闭的代表性回归

- [Memory provenance 将文件标为 untrusted 后无法重新信任](https://github.com/openclaw/openclaw/issues/210736)：已关闭，但数据中未显示对应 PR。
- [Windows Android/Termux 状态库锁未释放](https://github.com/openclaw/openclaw/issues/215546)：已关闭。
- [Mattermost 按钮事件授权被降级](https://github.com/openclaw/openclaw/issues/211992)：已关闭。
- [新 Gateway 首轮拒绝 `--thinking low`](https://github.com/openclaw/openclaw/issues/215021)：已关闭。
- [2026.11.3 completion reply 再次拒绝媒体](https://github.com/openclaw/openclaw/issues/198386)：已关闭。

---

## 6. 功能请求与路线图信号

### 高概率进入近期版本

1. **连接模型或服务时复用已保存 Secret**
   - 需求：[Issue #214065](https://github.com/openclaw/openclaw/issues/214065)
   - 已有相关 PR：[PR #216835](https://github.com/openclaw/openclaw/pull/216835)
   - 信号：用户希望在 Control UI 中按名称选择已有 token，减少重复粘贴和凭据泄露风险。属于成熟度较高、范围清晰的 UX 改进。

2. **移动端自动化审批展示权限范围**
   - 需求：[Issue #215006 / PR #215046](https://github.com/openclaw/openclaw/pull/215046)
   - 已形成明确实现，预计比新架构类需求更快进入发布。

3. **使用周期结束后自动执行 Try again**
   - PR：[#215085](https://github.com/openclaw/openclaw/pull/215085)
   - 提供“ghost clock”，在模型 usage reset 后继续任务，同时避免重放已完成工作。适合下一批 Web UI/agent 调度功能。

4. **为当前 Agent 导入 LanceDB Saved Memories**
   - PR：[#215320](https://github.com/openclaw/openclaw/pull/215320)
   - 将 Knowledge → Scribes 的记忆导入范围扩展至所选 Agent 的 LanceDB rows 和 `MEMORY.md`。目前仍为 waiting on author，且带 compatibility 风险。

5. **更安全的长期任务浏览器权限**
   - 需求：[Issue #216151](https://github.com/openclaw/openclaw/issues/216151)
   - 目标是让 owner-approved task 在后续轮次仅检查自身浏览器状态，而不授予整个 session `operator.admin`。产品价值明确，但涉及细粒度授权模型，落地时间可能较长。

### 中期路线图信号

- **非 owner 渠道请求的会话级持续调度**：[Issue #187264](https://github.com/openclaw/openclaw/issues/187264)。  
  需求包括 Slack 中授权用户发起编码任务、在后续 CI 或 review 检查点继续任务，并跨 Gateway 重启保存状态。它将推动授权、任务持久化和跨渠道身份绑定进一步整合。

- **Codex 原生 replay 的图片预算保护**：[Issue #187972](https://github.com/openclaw/openclaw/issues/187972)。  
  在 relay 33,554,432 字节限制前安全裁剪或压缩图片，属于 provider transport 兼容性工作，可能随 Codex provider 更新进入。

- **Web UI 与 Telegram 的统一用户身份展示**：[Issue #197730](https://github.com/openclaw/openclaw/issues/197730)。  
  已有 linked PR，但核心诉求是统一 linked account 的显示身份，范围较明确。

- **iOS 硬件键盘发送快捷键**：[Issue #138614](https://github.com/openclaw/openclaw/issues/138614)。  
  用户价值明确，主要工作量和风险较低，适合作为移动端易用性更新。

- **公开内存被排除时主动通知 Owner**
  - 需求：[Issue #210935](https://github.com/openclaw/openclaw/issues/210935)
  - 可观测性诉求：[Issue #213874](https://github.com/openclaw/openclaw/issues/213874)
  - 当前 `/context`、`doctor --lint` 和 Windows 日志路径均缺乏可见性，预计会推动 memory provenance 增加 UI 状态、诊断项和显式提示。

---

## 7. 用户反馈摘要

### 核心痛点

1. **升级过程缺少可信的原子性和可解释状态**  
   用户最担心的不是单纯“更新失败”，而是“核心已更新、状态已迁移、服务已恢复，但验证没通过且不能回滚”。这会迫使运维人员在未知状态下继续运行。相关反馈集中于 [#197083](https://github.com/openclaw/openclaw/issues/197083)、[#205202](https://github.com/openclaw/openclaw/issues/205202)、[#215330](https://github.com/openclaw/openclaw/issues/215330)。

2. **大型数据库部署成为升级与查询瓶颈**  
   1.3 GiB 状态库、3 GiB agent database、多个 schema 38 数据库等真实场景频繁出现。大库用户更关心迁移是否可恢复、检查是否可配置超时，以及数据库锁是否会影响正常服务。

3. **消息与子会话可靠性直接影响自动化价值**  
   Signal 文本丢失、Telegram DM 被幂等键阻塞、子代理完成却无法恢复父会话，说明多代理与消息重试仍是实际生产中的薄弱环节。相关问题：[#101793](https://github.com/openclaw/openclaw/issues/101793)、[#194024](https://github.com/openclaw/openclaw/issues/194024)、[#203979](https://github.com/openclaw/openclaw/issues/203979)。

4. **权限模型对非 owner 用户不够顺畅**  
   Teams 角色授权、共享 Slack 会话、长期任务浏览器权限等反馈显示，用户希望在“不授予全局管理员权限”的前提下安全地继续任务。方向不是简单放开权限，而是建设更细粒度、可继承、可观察的授权。

5. **升级和迁移对用户隐藏了重要配置变化**  
   heartbeat 废弃配置、旧 session store、memory provenance 的 untrusted latch、GitHub publication schema 缺列，都可能让用户在不知情时失去原有行为。

### 满意点与改进方向

- 已关闭的 Mattermost 授权问题表明社区接受“正确授权优先于宽松兼容”的修复方向。
- 移动端审批范围展示获得明确用户价值：用户在批准自动化前可以看清未来收款、外部发布和持续运行权限。
- Web UI 错误提示离线可保留、完整显示输出文件名等修复虽小，但直接降低“操作结果不可见”的不信任感。
- iOS 图像预览压缩等性能修复受到积极评价，可减少大图输入对内存和流畅度的影响。

---

## 8. 待处理积压

### 需要维护者优先响应的长期 Issue

- [Issue #181662：npm 更新期间 Gateway 长时间停机](https://github.com/openclaw/openclaw/issues/181662)  
  自 2026-10-23 起持续讨论，影响所有频繁升级的 npm 部署，且当前无明确修复 PR。

- [Issue #187264：非 owner 渠道请求的会话级调度](https://github.com/openclaw/openclaw/issues/187264)  
  涉及授权、持久化和产品边界，已明确要求维护者及安全评审。

- [Issue #179698：cron 历史无法按磁盘预算回收](https://github.com/openclaw/openclaw/issues/179698)  
  长期回归，可能造成长期磁盘占用增长。

- [Issue #197338：Teams 成员角色在 sessions_send 委托中丢失](https://github.com/openclaw/openclaw/issues/197338)  
  属于安全与可用性交界，需要明确授权策略并给出修复。

- [Issue #204970：sessions_search 无法检索冷存储 transcript](https://github.com/openclaw/openclaw/issues/204970)  
  搜索结果与实际归档状态不一致，用户容易误判历史记录丢失。

- [Issue #187972：Codex 原生 replay 的图片预算](https://github.com/openclaw/openclaw/issues/187972)  
  已有方向性建议，但涉及 provider payload 安全边界。

- [Issue #138614：iOS 硬件键盘发送消息](https://github.com/openclaw/openclaw/issues/138614)  
  自 2026-09-04 起等待，功能明确但缺乏推动。

- [Issue #197730：Telegram 与 Web UI 显示为不同身份](https://github.com/openclaw/openclaw/issues/197730)  
  虽有关联 PR，仍需确认身份映射的长期兼容方案。

### 长期等待评审或证明的 PR

- [PR #194217：精确 run Stop 事件修复](https://github.com/openclaw/openclaw/pull/194217)  
  自 2026-11-06 起等待维护者评审，涉及插件 hook 兼容性。

- [PR #215320：导入当前 Agent 的 LanceDB memories](https://github.com/openclaw/openclaw/pull/215320)  
  功能范围大、标记 compatibility 风险，当前等待作者补充或调整。

- [PR #212340：原生 Gemini 保留 open-record tool args](https://github.com/openclaw/openclaw/pull/212340)  
  涉及 Gemini JSON Schema 传输兼容性，维护者评审状态仍需跟进。

- [PR #215085：usage reset 后调度 Try again](https://github.com/openclaw/openclaw/pull/215085)  
  用户价值较高，但需要确认续跑时不会重放已完成步骤或覆盖新会话活动。

---

## 总体健康度判断

**活跃度：高；修复吞吐：高；发布稳定性：中；数据安全风险：中高；安全治理：持续改善。**

OpenClaw 当前有充足的开发吞吐和较强的跨平台覆盖，Web UI、移动端、渠道协议、更新器和知识系统均有实际推进。近期最需要维护者集中处理的是 **SQLite 状态库生命周期与升级原子性**：WAL 文件替换、Doctor 校验、schema admission 和大库超时均直接影响生产可信度。其次应推动长期无修复 PR 的消息可靠性、cron 存储回收和细粒度授权问题闭环。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析报告

**分析日期：2026-12-09**  
**覆盖项目：** OpenClaw、NanoBot、PicoClaw、IronClaw、LobsterAI、QwenPaw、Hermes Agent、OpenHuman

---

## 1. 生态全景

个人 AI 助手与自主智能体生态正进入“**高活跃开发、密集稳定性收敛、发布与部署质量分化**”阶段：当日八个项目合计产生约 **221 条 Issue 更新、221 条 PR 更新**，其中 OpenClaw 单项目贡献 **500 条 Issue 与 500 条 PR** 更新，规模优势显著。技术焦点已从单纯扩展模型、渠道和工具能力，转向 **SQLite/Transcript 数据可靠性、消息幂等、跨会话隔离、权限治理、热重载与长期运行成本**。Hermes Agent 已发布 v1.0.0，OpenClaw 发布 v2026.12.6，但二者都存在发布后验证压力；QwenPaw、NanoBot 则明显处于快速迭代后的回归收敛期。与此同时，PicoClaw、OpenHuman 等项目以架构同步、路径安全、审批一致性和本地 RPC 生命周期为主要方向，显示项目开始从“功能可用”进入“安全与工程化”阶段。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 待合并 PR | 今日主要方向 | 健康度 |
|---|---:|---:|---|---:|---|---|
| **OpenClaw** | 500 | 500 | `v2026.12.6` | 241 | SQLite 升级安全、权限治理、多端体验、发布验证 | **高活跃、高风险并存** |
| **NanoBot** | 11 | 51 | 无 | 6 | 会话隔离、长会话内存、MCP、Provider、SDK/ACP | **较健康，但核心回归待收口** |
| **PicoClaw** | 0 | 9 | 无 | 0 | 上游同步、WebSocket 鉴权、低内存构建、历史修复合集 | **良好，处于发布验证前阶段** |
| **IronClaw** | 0 | 0 | 无 | 0 | 无活动 | **静默/信息不足** |
| **LobsterAI** | 1 | 13 | 无 | 0 | 远程会话、WebSocket、MCP 重连、计费对账、账号治理 | **良好偏高，发布与治理有风险** |
| **QwenPaw** | 21 | 50 | 无 | 37 | 历史迁移、通道热重载、Provider、Beta 稳定性 | **中等偏积极，修复密集** |
| **Hermes Agent** | 50 | 50 | `v1.0.0` + canary | 38 | Desktop 1.0、Gateway、Profile、MCP、Awareness | **中高但偏不稳定** |
| **OpenHuman** | 0 | 11 | 无 | 11 | 工作流审批、路径安全、桌面 RPC、安装兼容 | **良好，尚处合并验证阶段** |

### 活跃度分层

- **超大规模活跃层：OpenClaw**  
  Issue、PR、版本发布均处于头部，且已形成跨 Web、Mobile、渠道、插件和知识系统的完整产品面。

- **高吞吐开发层：Hermes Agent、QwenPaw、NanoBot**  
  三者分别依靠 1.0 发布、Beta 回归收敛和 Provider/SDK/存储重构维持高吞吐。

- **稳定收敛层：LobsterAI、PicoClaw**  
  PR 队列已清空或接近清空，重点从新增功能转向修复整合和发布验证。

- **工程治理层：OpenHuman**  
  提交密度不低，但 11 个 PR 全部待合并，交付转化尚未开始。

- **静默观察层：IronClaw**  
  过去 24 小时无活动，无法判断其是在维护、停滞还是项目已弱化。

---

## 3. OpenClaw 在生态中的定位

### 3.1 生态规模领先明显

OpenClaw 当日更新 **500 条 Issue、500 条 PR**，相较之下：

- Hermes Agent、QwenPaw 均为 **50 Issue + 50 PR**；
- NanoBot 为 **11 Issue + 51 PR**；
- LobsterAI 为 **1 Issue + 13 PR**。

OpenClaw 单日社区吞吐约为第二梯队项目的 **10 倍量级**。其累计规模达到 **5,134 commits、3,422 PR、217 contributors**，已明显领先于多数同类项目，是当前该细分生态中最接近“平台型开源项目”的玩家。

### 3.2 核心优势

1. **产品面最完整**  
   同时覆盖 Gateway、Web UI、iOS/Android、Slack、Teams、Telegram、Signal、Mattermost、插件、知识库、长期任务和自动化，已超出普通聊天助手范畴。

2. **跨平台与渠道适配能力强**  
   今日修复涉及 macOS、Windows、Linux、Slack、Teams、Telegram、Signal、Mattermost、QQ、飞书等，显示其生态覆盖面最广。

3. **安全治理正在体系化**  
   设备配对码管理员化、Slack 频道级授权、移动端审批范围展示、长期任务权限继承等问题表明权限模型已进入细粒度治理阶段。

4. **更新器与状态库具备平台级复杂度**  
   同时维护 SQLite schema admission、WAL 发布校验、Doctor 检查、大库超时和跨版本兼容，形成较高运维门槛，也构成当前最主要风险。

### 3.3 与同类技术路线差异

| 项目 | 核心路线 | 典型用户 |
|---|---|---|
| **OpenClaw** | 多渠道 Gateway + 多端客户端 + 插件/工具生态 + 本地优先状态库 | 高级个人用户、插件开发者、跨渠道自动化用户 |
| **Hermes Agent** | Desktop-first、多 Profile、MCP、Gateway、Awareness/主动唤醒 | 桌面重度用户、多 Agent 隔离用户、长期自动化用户 |
| **NanoBot** | 轻量 Python 核心、多渠道总线、Provider/子智能体、SDK/ACP | 开发者、二次集成者、脚本化 Agent 用户 |
| **QwenPaw** | 多通道接入、国内平台适配、Creator/视频记忆、复杂历史体系 | 国内渠道用户、内容创作与多模态用户 |
| **PicoClaw** | Go 实现、边缘/嵌入式、低资源运行、上游同步 | 树莓派、边缘设备、本地轻量部署用户 |
| **LobsterAI** | Desktop/Cowork + 远程运行 + DSH 子 Agent + 同步/计费 | 桌面协作、远程 Agent、团队场景用户 |
| **OpenHuman** | 本地优先工作流、审批治理、桌面 Shell/RPC、内存源 | 工作流自动化、本地数据与安全敏感用户 |
| **IronClaw** | 当日无信息，暂无法判断 | 暂无法判断 |

### 3.4 社区规模判断

OpenClaw 的优势不仅是 Issue 数量，更在于形成了跨项目参与者可复用的插件、渠道和工具生态。Hermes Agent 与 NanoBot 社区问题质量高、技术细节丰富，更接近“核心贡献者 + 深度用户”模式；QwenPaw 的 Beta 反馈量大，但更受版本迁移和多通道环境影响；PicoClaw、OpenHuman 的社区互动样本较少，当前更多体现维护者驱动的工程推进。

---

## 4. 共同关注的技术方向

### 4.1 本地状态库与历史数据可靠性

涉及项目：**OpenClaw、NanoBot、QwenPaw、Hermes Agent**

- OpenClaw：SQLite WAL sidecar 被替换导致 B-tree 损坏、Doctor 校验导致升级部分完成、大库检查超过固定超时。
- NanoBot：长会话加载时物化完整 transcript，RSS 随历史增长；计划向 SQLite-only 迁移。
- QwenPaw：203 MB 历史库迁移后膨胀至约 6 GB；legacy cursor 导致分页 400。
- Hermes Agent：Profile 数量增加后 Gateway 空载消耗 0.5–1.2 个 CPU core。

**共同诉求：** 数据迁移必须具备幂等、可恢复、可回滚和可观测能力；存储增长不能与对话轮次线性失控。

### 4.2 跨会话隔离与消息可靠性

涉及项目：**OpenClaw、NanoBot、QwenPaw、LobsterAI、Hermes Agent**

- OpenClaw：Signal 工具调用前文本丢失、Telegram 幂等键冲突阻塞 DM、子代理结果无法回传父会话。
- NanoBot：疑似跨房间上下文泄漏。
- QwenPaw：通道投递失败取消整个 Agent turn；收件箱读取失败可能被误判为空历史并覆盖原数据。
- LobsterAI：活跃子 Agent 父会话被回收、卡死 Turn 收敛失败。
- Hermes Agent：Slack 超时后可能重复发送；Cron 竞争失败被记录为执行失败。

**共同诉求：** 将“生成成功”“渠道投递成功”“持久化成功”和“用户可见”拆成独立状态机，避免局部故障扩大为整轮失败。

### 4.3 配置热重载与实际运行版本一致性

涉及项目：**OpenClaw、QwenPaw、Hermes Agent、OpenHuman**

- OpenClaw：安装器显示成功，但 macOS Gateway 仍运行旧构建；Windows Git 安装后计划任务仍指向删除路径。
- QwenPaw：修改 `agent.json` 后出现 `SOURCE_REVISION_MISMATCH`，配置无法优雅重载。
- Hermes Agent：多 Profile、`.env` 解析和 Gateway ownership 存在不一致。
- OpenHuman：dotenv 改为仅从 `OPENHUMAN_DOTENV_PATH` 加载，配置来源更加显式。

**共同诉求：** 配置、进程、二进制和会话必须拥有统一版本标识；安装成功、加载成功和实际运行版本需可验证、可解释。

### 4.4 权限从粗粒度开关转向细粒度治理

涉及项目：**OpenClaw、Hermes Agent、NanoBot、OpenHuman**

- OpenClaw：设备配对码要求管理员权限、Slack 频道级授权、移动端展示长期自动化权限范围。
- Hermes Agent：本机执行从机器级全局开关改为 Agent 级，并默认每次询问。
- NanoBot：Desktop 与 standalone profile 默认权限从 Full Access 收紧为 workspace-restricted。
- OpenHuman：工作流审批与启用绑定到被审查的具体 revision。

**共同诉求：** 权限需要绑定到 Agent、Profile、频道、任务或工作流版本，而不是仅依赖全局开关或一次授权。

### 4.5 工具与 MCP 生态走向“可管理、可发现、可诊断”

涉及项目：**Hermes Agent、LobsterAI、NanoBot、QwenPaw**

- Hermes Agent：扩展 MCP Server 安装、状态查看、禁用和移除。
- LobsterAI：为 MCP 重连设置上限并复用投影 Worker。
- NanoBot：内部 MCP 工具已注册但未被调用。
- QwenPaw：持续扩展 OpenAI-compatible Provider 和工具结果准确性。

**共同诉求：** 工具数量增长后，重点从“能否注册”转向“是否发现、是否选择、是否调用、失败如何解释、权限如何审批”。

### 4.6 长会话与 UI 状态稳定性

涉及项目：**OpenClaw、NanoBot、QwenPaw、Hermes Agent**

- OpenClaw：iOS 大图压缩、减少无效测量、离线保留错误提示。
- NanoBot：长会话空闲压缩误判输入预算超限，WebUI 布局重叠。
- QwenPaw：reasoning 折叠后历史重载发生非受控跳转，工具卡片高度跳动。
- Hermes Agent：Desktop 长会话切换首屏阻塞，标签页缺少 working/needs-input 状态。

**共同诉求：** 长会话管理必须兼顾上下文预算、流式渲染、阅读锚点及附件内存，而不仅是“能继续聊”。

---

## 5. 差异化定位分析

### OpenClaw：全能型个人 AI 操作平台

优势是渠道、终端、插件和自动化覆盖最广；适合需要将多个聊天平台、Agent 工具和移动审批统一到一套网关的用户。代价是系统复杂度最高，SQLite、升级器、权限和多渠道协议形成较大的长期维护面。

### Hermes Agent：桌面化、多 Profile 的主动型 Agent

强调 Desktop、Profile、Gateway、MCP 和 Awareness，可按账户监听应用变化并主动唤醒 Agent。适合多身份、多 Profile 和桌面工作流用户，但 1.0 发布时 CI 红灯、Python 3.14 依赖冲突和多 Profile 资源问题表明其基础设施尚未完全稳定。

### NanoBot：开发者友好的轻量多渠道 Agent 框架

Python、SDK、Provider、ACP 和插件体系较灵活，适合二次开发和嵌入自动化。优势是轻量、扩展快；风险集中在会话隔离、MCP 工具调用和任务恢复语义。

### QwenPaw：国内通道与多模态创作导向

QQ、飞书等国内通道适配深，并覆盖 Creator、视频记忆和结构化输出。适合国内消息平台与内容创作场景；当前主要障碍是 Beta 版历史迁移、存储膨胀和通道热重载。

### PicoClaw：低资源、边缘部署导向

Go 实现、嵌入式路径和 UPX 内存问题表明其重点是本地设备与边缘算力。当前活动以大规模上游同步和历史修复合集为主，社区信号较弱，发布闭环不足。

### LobsterAI：远程协作与 Cowork 桌面体验

重点是远程会话、子 Agent、WebSocket 同步、计费和 Cowork 交互，更接近桌面协作型 Agent 客户端。技术闭环较完整，但第三方自动化签到触发封禁，反映账号治理和自动化边界仍需制度化。

### OpenHuman：本地优先与审批一致性导向

强调工作流审查、版本绑定、路径边界、符号链接安全及桌面 RPC 生命周期。其安全设计质量较高，但社区反馈不足、全部 PR 待合并，尚未验证这些改进在真实用户环境中的效果。

### IronClaw：信息不足

当日无 Issue、PR 或 Release。仅凭单日数据不能判断项目停滞、归档或低频维护，不宜进入近期技术选型。

---

## 6. 社区热度与成熟度

### 第一层：规模与生态领先

**OpenClaw**

- 社区规模断层领先。
- 版本、插件、渠道和跨端生态最完整。
- 处于“高速扩张后强化生产可靠性”阶段。
- 生产部署应避开 SQLite WAL/升级原子性未充分验证的环境。

### 第二层：活跃迭代、回归待收口

**Hermes Agent、QwenPaw、NanoBot**

- Hermes Agent 已达 1.0 功能里程碑，但完整测试被豁免，稳定性债最明显。
- QwenPaw PR 与缺陷密度高，Beta 迁移和通道问题突出。
- NanoBot 修复吞吐高，但跨会话泄漏和 MCP 工具未调用属于核心信任问题。
- 三者均不宜仅根据 PR 数量判断成熟度。

### 第三层：工程收敛与发布准备

**LobsterAI、PicoClaw**

- PR 队列清空或接近清空，修复已集中收口。
- 下一阶段关键是发布、升级说明和回归验证。
- LobsterAI 的社区样本偏少；PicoClaw 几乎没有公开互动。

### 第四层：安全治理驱动、交付待观察

**OpenHuman**

- 变更质量偏基础设施和安全导向。
- 11 个 PR 全部开放，尚未形成版本交付。
- 更适合持续观察其安全设计如何转化为实际版本。

### 静默层

**IronClaw**

- 无活动。
- 需要更长周期数据确认其项目状态。

---

## 7. 值得关注的趋势信号

### 7.1 “聊天助手”正在转向“持续运行的个人 Agent 平台”

Hermes Awareness、OpenClaw 长期任务、LobsterAI 远程子 Agent、QwenPaw 定时任务均表明产品竞争点正从单轮问答转向：

- 监听外部事件；
- 跨回合持续工作；
- 多 Profile/多渠道执行；
- 在移动端审批；
- 在服务重启后恢复状态。

**开发者启示：** 下一阶段的核心不是再增加一个 Provider，而是把任务状态机、权限、预算和恢复语义做完整。

### 7.2 数据层成为智能体产品的真正基础设施

多个项目同时暴露 SQLite 膨胀、WAL 损坏、历史覆盖、游标失效和长会话内存问题。这说明 Agent 产品的主要瓶颈正在从模型推理转向 **状态存储、迁移和一致性**。

**开发者启示：** 应尽早采用 schema 版本、事务边界、幂等键、可恢复迁移、冷热分层和存储预算机制；不能把 transcript 当作普通文本日志。

### 7.3 渠道投递失败与 Agent 推理失败需要彻底解耦

多个项目出现“回复已经生成，但因渠道异常丢失”“投递超时后重复发送”“子 Agent 结果未回传”的问题。

**开发者启示：** 应建立至少四层状态：模型生成、持久化、投递尝试、用户确认，并为每层设置独立重试、幂等键和补偿机制。

### 7.4 权限治理将转向“作用域 + 版本 + 可视化”

OpenClaw、Hermes、NanoBot、OpenHuman 的共同方向表明：

- 全局管理员权限逐步收缩；
- 权限更多绑定到 Agent、Profile、频道、设备或工作流；
- 审批对象必须绑定具体版本；
- 自动化授权范围需要在 UI 中可见。

**开发者启示：** 权限系统应从布尔开关升级为可继承、可撤销、带作用域和版本指纹的能力模型。

### 7.5 MCP 正从插件协议走向平台管理层

工具数量增长后，安装、发现、筛选、审批、状态、重连、懒加载、失败诊断和权限控制将决定 MCP 是否真正可用。

**开发者启示：** MCP 集成不能只实现“注册工具”，还需建设工具目录、能力探测、动态加载、预算控制及可观测性。

### 7.6 发布速度开始与验证质量分化

OpenClaw 和 Hermes Agent 均出现“高吞吐版本发布，但发布后仍有核心稳定性风险”；QwenPaw 的 Beta 回归则说明频繁发布可能放大迁移成本。

**开发者启示：** 版本发布应附带明确的状态库迁移说明、可恢复方案、长会话验证矩阵和升级后实际二进制校验，而不是仅以 CI 绿灯或安装完成提示作为成功标准。

### 7.7 本地优先与低资源部署仍是重要差异化方向

PicoClaw 的边缘设备定位、OpenHuman 的本地工作流与路径安全、OpenClaw/Hermes 的本地 Gateway，以及 NanoBot 的轻量 Python/ACP 路线共同说明，个人 Agent 并非只存在于云端 API 包装层。

**开发者启示：** 竞争维度将包括本地数据控制、低内存运行、离线能力、系统级权限管理和与桌面操作系统的深度集成。

---

## 结论

当前生态已形成清晰分层：

- **OpenClaw** 是规模和功能覆盖最广的平台型项目，但生产风险集中在状态库与升级器；
- **Hermes Agent** 正通过 1.0、Profile、MCP 和 Awareness 争夺桌面主动型 Agent 市场；
- **NanoBot** 以轻量、开放集成和 ACP 吸引开发者；
- **QwenPaw** 聚焦国内通道、多模态创作和复杂历史体系；
- **LobsterAI、PicoClaw、OpenHuman** 更集中于工程收敛、安全边界和发布质量；
- **IronClaw** 暂缺有效社区信号。

对技术决策者而言，当前最重要的不是追逐 PR 数量，而是优先评估四类能力：**数据迁移与恢复、消息状态机、权限作用域、安装后可验证性**。这些能力将决定个人 AI 助手能否从“功能演示型产品”真正进入长期、无人值守和可信赖的生产环境。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**统计日期：2026-12-09**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**  
**仓库：** [HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

## 1. 今日速览

过去 24 小时共更新 **11 条 Issues**（其中新开或仍活跃 3 条、已关闭 8 条）和 **51 条 PR**（待合并 6 条、已合并或关闭 45 条），Issue 与 PR 总量达到 **62 条**，整体研发活动较高。  
今日处理重点集中在 **会话上下文隔离与持久化、长会话内存占用、Provider/子智能体稳定性、渠道附件上传、SDK 与存储架构重构** 等方向。  
11 条 Issue 中已有 8 条关闭，且展示的 20 条热门 PR 均为已关闭状态，说明大量反馈已快速进入修复或重构流程；但仍有 **3 条问题保持开放**，包括跨房间上下文泄漏、内部 MCP 工具未调用及 Heartbeat/Dream 重启后丢失运行历史。  
当前共有 **6 条 PR 待合并**，但“今日展示的热门 PR”均已关闭，因此新增功能尚未形成可确认的版本发布。**过去 24 小时无新版本发布**。

**项目健康度判断：较健康。** 活跃度高、问题消化速度快，核心维护者 @chengyongru 与 @Re-bin 贡献了多项关键修复和重构；但会话隔离和 MCP 工具调用两项问题直接触及多渠道智能体的核心可靠性，仍需优先验证。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此没有可报告的正式版本更新、破坏性变更或迁移说明。

不过，合并与关闭的 PR 中已出现面向下一版本的明显迁移信号：

- [PR #7052](https://github.com/HKUDS/nanobot/pull/7052) 计划从 **0.5.1 起让模型和 WebUI 会话仅使用 SQLite**，停止扫描、迁移或删除旧 JSONL 历史文件。这属于存储架构与行为层面的重要变化，但该 PR 当前已关闭，尚未据此确认正式发布计划。
- [PR #6836](https://github.com/HKUDS/nanobot/pull/6836) 调整更新逻辑，避免应用自带的 Python runtime 被升级流程覆盖，以保护桌面端打包、签名和运行时完整性。
- [PR #7050](https://github.com/HKUDS/nanobot/pull/7050) 增加本地 ACP stdio 接入能力；如后续重新开放或合入，可能成为下一版本的重要集成方向。

---

## 3. 项目进展

### 3.1 会话稳定性与子智能体执行修复

- [PR #7096](https://github.com/HKUDS/nanobot/pull/7096)  
  修复 NapCat、定时任务或旧 Telegram 元数据提供整数消息 ID 时，子智能体记录在重启后不可读的问题。修复方式是在总线入口统一规范化入站消息 ID，并直接关联 [#7053](https://github.com/HKUDS/nanobot/issues/7053)。

- [PR #7098](https://github.com/HKUDS/nanobot/pull/7098)  
  修复 Claude 手动思考预算下 `xhigh`、`max` 实际预算反而低于 `high` 的问题；同时避免子智能体在最后一次迭代读取文件时丢失最终工具发现结果。该 PR 对模型控制策略与工具结果完整性均有改善。

- [PR #7079 对应修复已关闭](https://github.com/HKUDS/nanobot/issues/7079)  
  修复 OpenAI-compatible 流式响应中，同一个 delta 同时包含 reasoning 和 answer 时，正文先于推理内容到达运行器的问题。

### 3.2 自动化、WebUI 与内存管理

- [PR #7095](https://github.com/HKUDS/nanobot/pull/7095)  
  将会话自动化的待处理运行查询统一为每会话一次查询，避免重复扫描 submitted turns 和 deferred bus messages，减少自动化列表页面的冗余开销。

- [PR #7057](https://github.com/HKUDS/nanobot/pull/7057)  
  修复长会话在空闲压缩前因“重新计算完整 Prompt”而错误触发输入预算超限的问题，改为使用会话已保存的 context usage 或恢复态测量值作为基线，降低长会话无法压缩的概率。

- [PR #7049](https://github.com/HKUDS/nanobot/pull/7049)  
  调整 WebUI 输入区上下文占用环的位置，避免在常规及中等宽度桌面布局下与输入框或底部控制项重叠。

- [PR #7097](https://github.com/HKUDS/nanobot/pull/7097)  
  修正 WebUI 登录二维码测试的异步等待逻辑：不再仅依据扫码标题判断状态，而是等待二维码进入 `Waiting` 后再刷新，降低测试误报。

### 3.3 渠道、附件与桌面体验

- [PR #7092](https://github.com/HKUDS/nanobot/pull/7092)  
  将 QQ botpy 客户端 HTTP 超时从默认 5 秒提升至 120 秒，避免较大附件上传因超时随机失败。该改动对应 [#6652](https://github.com/HKUDS/nanobot/issues/6652)。

- [PR #7020](https://github.com/HKUDS/nanobot/pull/7020)  
  优化长消息拆分逻辑，避免每次切分后复制整个剩余字符串，对长回复和高频消息场景可降低内存复制成本。

- [PR #6832](https://github.com/HKUDS/nanobot/pull/6832)  
  修复粘贴多个附件路径时，指令文本中的文件名被移除的问题，确保“修改 B.png、保持 A.png”等内联引用完整保留。

- [PR #6836](https://github.com/HKUDS/nanobot/pull/6836)  
  保护桌面安装程序自带的 Python runtime，降低软件包更新破坏 macOS 签名或 Windows 私有运行时的风险。

- [PR #6878](https://github.com/HKUDS/nanobot/pull/6878)  
  将新 Desktop 与 standalone profile 的默认权限从 Full Access 调整为 workspace-restricted，降低新配置意外获得过宽权限的风险。

- [PR #6887](https://github.com/HKUDS/nanobot/pull/6887)  
  在尚未配置聊天模型时保持发送箭头可见但禁用，并引导用户进入模型设置，减少控件语义混乱。

- [PR #6909](https://github.com/HKUDS/nanobot/pull/6909)  
  在 workspace 文件夹选择器中展示运行 NanoBot 的主机真实磁盘与目录位置，避免浏览器操作系统与 Agent 主机不一致时产生路径误判。

- [PR #6921](https://github.com/HKUDS/nanobot/pull/6921)  
  修复 macOS 全尺寸窗口标题栏按钮看似可用但点击无效的问题，改善原生窗口交互。

### 3.4 SDK、ACP 与存储重构

- [PR #6789](https://github.com/HKUDS/nanobot/pull/6789)  
  统一 Python SDK 的直接执行与流式执行路径，共享会话锁、模型解析和 turn setup，同时保留两种调用方式各自的返回行为。

- [PR #7050](https://github.com/HKUDS/nanobot/pull/7050)  
  增加 ACP 本地客户端通过 stdio 驱动 NanoBot 的能力，支持流式输出、工具状态、响应中途取消及继续同一会话，无需启动网关或网络监听。

- [PR #7052](https://github.com/HKUDS/nanobot/pull/7052)  
  提出 0.5.1 存储迁移方案：模型及 WebUI 会话改用 SQLite-only，并停止旧 JSONL 历史迁移。若重新推进，需要重点提供旧数据备份、导出和降级策略。

### 总体推进评估

本轮并非单一功能迭代，而是围绕 **核心运行时可靠性、WebUI 完整性、渠道兼容性、SDK/ACP 扩展性以及存储架构** 的集中推进。尤其值得关注的是 Provider 推理预算、子智能体消息 ID、空闲压缩和 QQ 上传等修复，均直接影响长时间、多渠道、无人值守运行场景。  
在无新版本发布的情况下，代码层面进展明显，但正式用户收益仍取决于待合并 PR 的最终合入与发布验证。

---

## 4. 社区热点

### 4.1 长会话加载导致 RSS 随历史长度增长

- [Issue #7062](https://github.com/HKUDS/nanobot/issues/7062)  
  **评论：9｜状态：已关闭**

这是本期评论最多的 Issue。报告指出，长生命周期会话在加载时仍会物化完整 transcript，导致网关 RSS 随聊天历史长度增长，而不是主要随缓存数量增长。

**背后诉求：**
- 长时间运行的多轮对话不应导致内存占用无限上升；
- 会话加载应采用按需读取、索引或分页策略；
- 需要明确缓存失效和历史淘汰机制。

该 Issue 已关闭，表明问题已被处理或已有对应修复路径。

### 4.2 跨房间、频道和聊天上下文疑似泄漏

- [Issue #7084](https://github.com/HKUDS/nanobot/issues/7084)  
  **评论：6｜状态：开放**

用户报告从 v0.4.2 升级至 v0.5.0 后，一个频道的回答偶尔带入另一个会话或房间中的主题、决策和工作内容，感觉不同会话被“合并”。

**背后诉求：**
- 建立更强的会话隔离边界；
- 防止缓存键、路由或上下文拼接错误造成跨会话污染；
- 对多租户、多频道使用场景提供回归测试和可观测性。

这是当前最值得优先关注的开放 Issue。若问题在特定平台或并发条件下复现，可能影响用户对 NanoBot 数据隔离的信任。

### 4.3 内部 MCP Server 工具未被调用

- [Issue #7077](https://github.com/HKUDS/nanobot/issues/7077)  
  **评论：3｜状态：开放**

用户反馈在 v0.5.0 中，多个内部 MCP Server 已提供工具，但 Agent 没有实际调用这些工具。例如，UiPath 运行任务查询未触发对应 MCP 工具。

**背后诉求：**
- 修复 v0.5.0 后的 MCP 工具发现或路由回归；
- 明确工具暴露、筛选和调用失败时的诊断信息；
- 覆盖多个内部 MCP Server 与不同工具集的集成测试。

该项直接影响企业自动化接入能力，当前仍开放，优先级应高于一般增强需求。

### 4.4 默认 exec 等待时间不可配置

- [Issue #7058](https://github.com/HKUDS/nanobot/issues/7058)  
  **评论：2｜状态：已关闭**

用户希望 `exec` 的默认 `yield_time_ms` 可以配置。自 [#6385](https://github.com/HKUDS/nanobot/pull/6385) 后，未指定等待时间时最多等待 1000ms，后台与非交互任务需要频繁接管 session。

**背后诉求：**
- 在避免无限阻塞和适应长任务之间提供可配置策略；
- 区分交互式与后台任务的默认超时；
- 允许按环境、任务或工具覆盖。

Issue 已关闭，表明需求已进入处理流程。

### 4.5 PR 社区关注度

本期展示的 PR 评论数据均为 `undefined`，无法据此进行评论数排序；以下 PR 因解决了明确用户问题或提供关键架构能力而具有较高实际关注价值：

- [PR #7096](https://github.com/HKUDS/nanobot/pull/7096)：子智能体重启后消息 ID 不可读；
- [PR #7098](https://github.com/HKUDS/nanobot/pull/7098)：Claude 推理预算及最终工具结果丢失；
- [PR #7092](https://github.com/HKUDS/nanobot/pull/7092)：QQ 附件上传随机超时；
- [PR #7050](https://github.com/HKUDS/nanobot/pull/7050)：本地 ACP stdio 客户端接入；
- [PR #7052](https://github.com/HKUDS/nanobot/pull/7052)：0.5.1 SQLite-only 存储迁移。

---

## 5. Bug 与稳定性

### 严重

#### 跨会话上下文泄漏

- [Issue #7084](https://github.com/HKUDS/nanobot/issues/7084)
- **状态：开放**
- **关联 fix PR：数据中未发现明确对应 PR**
- **影响：** 一个频道的回答可能引用另一个频道或聊天的上下文，属于潜在的数据隔离与隐私问题。
- **建议：** 优先建立按平台、渠道、chat/session ID 严格分区缓存和 transcript 的回归测试，并检查升级至 v0.5.0 后会话键生成与路由逻辑。

### 高

#### v0.5.0 内部 MCP 工具无法调用

- [Issue #7077](https://github.com/HKUDS/nanobot/issues/7077)
- **状态：开放**
- **关联 fix PR：数据中未发现明确对应 PR**
- **影响：** 企业工具集成无法执行，Agent 即使能识别工具也可能不调用。
- **建议：** 核对 v0.5.0 的 MCP 注册、筛选和提示注入流程，并增加多 MCP Server 工具发现与调用的端到端测试。

#### Dream 与 Heartbeat 网关重启后丢失运行历史

- [Issue #7100](https://github.com/HKUDS/nanobot/issues/7100)
- **状态：开放**
- **关联 fix PR：数据中未发现明确对应 PR**
- **影响：** 运行历史、最后运行时间和最后状态被清空，可能导致定时任务状态追踪和监控失真。
- **建议：** 检查这两类任务是否使用了不同于普通定时任务的存储路径，并补充重启恢复测试。

#### 长会话加载导致网关内存随完整历史增长

- [Issue #7062](https://github.com/HKUDS/nanobot/issues/7062)
- **状态：已关闭**
- **可能关联修复：数据中未明确列出具体 PR**
- **影响：** 长期会话的 RSS 占用可能持续上升，影响网关稳定性和多租户部署成本。
- **进展：** Issue 已关闭，但建议确认修复是否覆盖冷启动、长历史、压缩后恢复和多会话并发。

### 中

#### 子智能体重启后因整数消息 ID 无法恢复

- [Issue #7053](https://github.com/HKUDS/nanobot/issues/7053)
- **状态：已关闭**
- **fix PR： [#7096](https://github.com/HKUDS/nanobot/pull/7096)**
- **影响：** NapCat 与 cron 场景保存的旧整数消息 ID 导致子智能体记录不可读。
- **结论：** 已有明确修复 PR，且该 PR 已关闭。

#### QQ 较大附件随机上传失败

- [Issue #6652](https://github.com/HKUDS/nanobot/issues/6652)
- **状态：已关闭**
- **fix PR： [#7092](https://github.com/HKUDS/nanobot/pull/7092)**
- **影响：** 约 2MB 以上附件可能因 botpy 5 秒默认超时而失败。
- **结论：** 已通过将客户端超时提高到 120 秒处理；建议补充大于 2MB、弱网及群聊/私聊场景验证。

#### OpenAI-compatible 流中正文早于 reasoning

- [Issue #7079](https://github.com/HKUDS/nanobot/issues/7079)
- **状态：已关闭**
- **fix PR：数据中未明确列出**
- **影响：** 客户端可能先展示答案，再收到同一条 delta 中的推理内容，造成展示顺序异常。
- **结论：** 已关闭，需结合主分支测试确认覆盖了 reasoning-only、answer-only 和混合 delta。

#### Windows 安装锁触发 PermissionError

- [Issue #7073](https://github.com/HKUDS/nanobot/issues/7073)
- **状态：已关闭**
- ** 👍：1，为本期 Issue 中唯一明确获得点赞项**
- **影响：** Windows 服务账户、UAC 过滤令牌及交互进程并发访问同一虚拟环境时，升级可能因文件锁失败。
- **结论：** 已关闭，但问题具有较强平台环境复现难度，建议在发布说明中提供锁文件、进程停止和服务升级顺序指引。

### 低

#### WebUI 上传前无法预览排队图片

- [Issue #7099](https://github.com/HKUDS/nanobot/issues/7099)
- **状态：已关闭**
- **影响：** 多张相似图片在发送前难以核对。
- **结论：** 已关闭，属于体验增强，当前未展示具体实现 PR。

---

## 6. 功能请求与路线图信号

### 6.1 WebUI 展示渠道来源会话

- [Issue #7082](https://github.com/HKUDS/nanobot/issues/7082)
- **状态：已关闭**

用户希望 WebUI 的 `/api/sessions` 不仅返回 `websocket:` 命名空间会话，也能显示 Telegram、QQ 等消息渠道产生的会话，方便排查渠道会话处理过程。

**路线图判断：**
- 需求明确，且与 WebUI 调试、企业多渠道部署相关；
- 很可能被纳入 WebUI 会话管理增强；
- 数据中未显示对应实现 PR，因此不能确认已经正式落地。

### 6.2 可配置 exec 默认等待时间

- [Issue #7058](https://github.com/HKUDS/nanobot/issues/7058)
- **状态：已关闭**

允许用户调整 `yield_time_ms`，兼顾交互响应速度与后台长任务执行。

**路线图判断：**
- 与无人值守、自动化场景高度相关；
- 很可能通过配置项或任务级参数实现；
- 关闭状态说明已有处理路径，但具体交付形式需以配置文档或最终合并 PR 为准。

### 6.3 本地 ACP 客户端接入

- [PR #7050](https://github.com/HKUDS/nanobot/pull/7050)
- **状态：已关闭**

支持通过 `nanobot acp --workspace <project>` 由本地 ACP 客户端作为子进程驱动，支持流式回答、工具状态、取消和继续会话。

**路线图判断：**
- 这是明显的生态集成信号，可降低外部客户端接入门槛；
- 若重新开放或拆分合入，可能成为下一版本的重要功能；
- 当前 PR 已关闭，因此暂不宜视为已交付能力。

### 6.4 SQLite-only 会话存储

- [PR #7052](https://github.com/HKUDS/nanobot/pull/7052)
- **状态：已关闭**
- **目标版本：PR 描述指向 0.5.1**

模型和 WebUI 会话仅使用 SQLite，不再迁移旧 JSONL 文件。

**路线图判断：**
- 属于明确的 0.5.1 架构方向；
- 潜在收益是简化存储路径、减少双格式兼容和历史文件扫描；
- 风险在于旧会话访问、用户数据导出、升级回滚和第三方工具兼容性；
- 由于 PR 已关闭，发布前需确认是否调整方案或重新提交。

### 6.5 上传前图片预览

- [Issue #7099](https://github.com/HKUDS/nanobot/issues/7099)
- **状态：已关闭**

属于 WebUI 输入体验增强，优先级低于上下文隔离、MCP 调用和持久化问题，但有望改善多附件操作体验。

---

## 7. 用户反馈摘要

### 核心痛点

1. **会话隔离不可靠**  
   用户在 v0.5.0 后观察到跨房间、跨频道上下文混入。即便问题是偶发，也会直接削弱多渠道场景中的可信度。  
   来源：[Issue #7084](https://github.com/HKUDS/nanobot/issues/7084)

2. **长期运行的内存成本不可接受**  
   用户关注 RSS 是否随历史长度线性增长，说明实际部署者已开始将 NanoBot 用于长生命周期、高频交互会话，而非仅做短期聊天。  
   来源：[Issue #7062](https://github.com/HKUDS/nanobot/issues/7062)

3. **企业工具集成出现版本回归**  
   用户已配置多个内部 MCP Server，但在升级后工具没有被调用，说明 MCP 是其真实生产场景，而非边缘用例。  
   来源：[Issue #7077](https://github.com/HKUDS/nanobot/issues/7077)

4. **后台任务需要更合理的执行等待策略**  
   1000ms 默认 yield 对交互体验有益，却不适用于 cron、批处理和长时间 shell 命令。  
   来源：[Issue #7058](https://github.com/HKUDS/nanobot/issues/7058)

5. **QQ 附件上传在真实文件大小下不稳定**  
   2.4MB PDF 约一半概率失败，反映默认 HTTP 超时与实际媒体上传需求不匹配。  
   来源：[Issue #6652](https://github.com/HKUDS/nanobot/issues/6652)

6. **运维可观测性不足**  
   Dream/Heartbeat 重启后丢失历史，而普通定时任务正常，说明用户需要一致的任务状态与恢复语义。  
   来源：[Issue #7100](https://github.com/HKUDS/nanobot/issues/7100)

### 正向信号

- 多数问题得到快速关闭，且关键问题已有明确修复路径，如 [#7096](https://github.com/HKUDS/nanobot/pull/7096)、[#7098](https://github.com/HKUDS/nanobot/pull/7098)、[#7092](https://github.com/HKUDS/nanobot/pull/7092)。
- WebUI、桌面端与 SDK 体验改善较全面，包括附件引用、权限默认值、文件选择器、模型设置引导、ACP 接入及 SDK 执行路径统一。
- Windows 安装问题获得至少 1 个点赞，说明用户确有明确升级阻塞，但当前反馈量仍较小。

### 不满意点

- v0.5.0 后出现疑似会话隔离和 MCP 工具调用回归；
- 某些历史、代理或渠道元数据仍能触发不可恢复状态；
- 自动化任务的状态持久化语义不统一；
- 桌面安装与升级缺少足够稳健的 Windows 权限/锁处理说明。

---

## 8. 待处理积压

### 需优先响应的开放 Issue

1. **[Issue #7084：跨房间上下文泄漏](https://github.com/HKUDS/nanobot/issues/7084)**  
   涉及数据隔离和隐私，建议标记为高优先级，并请求维护者确认是否已定位到 v0.5.0 回归点。

2. **[Issue #7077：MCP 工具未调用](https://github.com/HKUDS/nanobot/issues/7077)**  
   已有 3 条评论但尚未关闭，需要补充版本对比、工具清单与最小复现。

3. **[Issue #7100：Dream/Heartbeat 重启丢失历史](https://github.com/HKUDS/nanobot/issues/7100)**  
   新开且暂无评论；建议尽快确认是否属于已知存储迁移副作用。

4. **[Issue #7058：exec 等待时间配置](https://github.com/HKUDS/nanobot/issues/7058)**  
   虽已关闭，仍需明确最终方案是否覆盖任务级配置和向后兼容。

5. **[Issue #7082：WebUI 查看渠道会话](https://github.com/HKUDS/nanobot/issues/7082)**  
   已关闭但需求仍具长期价值，应确认功能、替代方案或路线图状态，避免仅以关闭结束。

### 长期或较老但仍需回访的问题

- **[Issue #6652：QQ 附件随机上传失败](https://github.com/HKUDS/nanobot/issues/6652)**  
  虽已关闭且已有 [#7092](https://github.com/HKUDS/nanobot/pull/7092)，但原问题创建于 11 月 13 日，说明上传链路曾长期不稳定。应补充真实大文件与弱网回归测试。

- **[Issue #7053：整数消息 ID 破坏子智能体重载](https://github.com/HKUDS/nanobot/issues/7053)**  
  已有 [#7096](https://github.com/HKUDS/nanobot/pull/7096) 对应修复，但需验证历史 NapCat/cron 数据迁移后是否可正常恢复，而不只是新数据不再出错。

- **[Issue #7073：Windows 安装锁 PermissionError](https://github.com/HKUDS/nanobot/issues/7073)**  
  虽已关闭，但环境涉及服务账户、UAC 过滤令牌与交互进程并发，回归风险较高。建议在 Windows CI 或发布前检查中建立专门场景。

### 待合并 PR 积压提示

过去 24 小时共有 **6 条 PR 待合并**，但提供的 20 条热门 PR 列表中均为已关闭状态，无法逐条识别这 6 条积压项及其风险。建议维护者重点检查：

- 是否存在因测试失败而关闭但未完成替代修复的 PR；
- [#7050](https://github.com/HKUDS/nanobot/pull/7050) ACP 能力是否计划重新提交；
- [#7052](https://github.com/HKUDS/nanobot/pull/7052) SQLite-only 迁移是否需要用户数据迁移与回滚方案；
- WebUI 二维码测试 [#7097](https://github.com/HKUDS/nanobot/pull/7097) 的关闭原因是否代表产品失败，还是测试不稳定。

---

## 结论

NanoBot 今日处于 **高活跃开发与快速收敛阶段**：62 条 Issue/PR 更新、45 条 PR 已合并或关闭、8 条 Issue 关闭，表明维护团队对反馈的响应速度较快。核心进展覆盖了会话、Provider、MCP、渠道、自动化、WebUI、SDK、ACP 和存储层，项目的长期运行与生态接入能力正在继续加强。

不过，当前最关键的风险仍是三项尚未关闭的核心问题：**跨会话上下文泄漏、内部 MCP 工具调用回归、Dream/Heartbeat 重启后历史丢失**。在下一版本发布前，建议优先完成这三项的复现、根因定位、回归测试和用户升级说明；尤其需要对上下文隔离进行多渠道、并发和升级场景验证。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**统计日期：2026-12-09**  
**数据范围：过去 24 小时 GitHub 更新**

## 1. 今日速览

过去 24 小时内，PicoClaw 没有新增或活跃 Issue，也没有发布新版本。  
共有 **9 个 PR 状态发生更新，且全部已关闭或合并，待处理 PR 为 0**。这些 PR 主要覆盖上游代码同步、缺陷修复、WebSocket 鉴权修复、构建压缩策略调整及多项历史修复整合。  
整体来看，项目今日没有大规模新需求进入讨论，开发活动以存量变更收口为主；PR 队列保持清空，短期维护负荷较低。  
不过，多个 PR 创建于 2026 年 2—5 月并延迟至 12 月关闭，说明项目仍存在一定的历史积压和集中清理特征。

---

## 3. 项目进展

> 今日没有发布新版本，因此暂无版本级更新说明、破坏性变更或迁移指南。

### 3.1 上游同步与 Magicform 定制迁移

- **PR #2810 — Sync with upstream/main (1095 commits) + forward-port magicform customizations**  
  链接：https://github.com/sipeed/picoclaw/pull/2810  
  该 PR 同步了约 **1,095 个上游提交**，并将 6 个 Magicform 定制提交迁移到上游重构后的目录结构。涉及的关键调整包括：
  - Agent loop 拆分至 `agent_*.go`；
  - Tools 目录重组为 `pkg/tools/{fs,integration}/`；
  - Channel 配置迁移至新的目录结构。  

  **推进意义：** 这是今日最重要的工程整合工作，有助于缩小长期上游差距，并降低定制分支后续升级与冲突成本。由于变更规模达 1,095 个提交，其回归测试、构建兼容性和定制功能完整性应作为合入后的重点验证项。

### 3.2 WebSocket 鉴权与请求头规范化

- **PR #2363 — Fix WebSocket authentication and standardize header casing**  
  链接：https://github.com/sipeed/picoclaw/pull/2363  
  修复 WebSocket 身份认证问题，并统一 HTTP Header 名称大小写处理，相关 Issue 为 #2354：  
  https://github.com/sipeed/picoclaw/issues/2354  

  **推进意义：** 该变更直接改善频道连接链路的稳定性和协议兼容性，可减少因鉴权失败或 Header 匹配不一致造成的连接异常。

### 3.3 构建体积与内存占用优化

- **PR #257 — build: temporary disable UPX compression**  
  链接：https://github.com/sipeed/picoclaw/pull/257  
  暂时关闭 UPX 压缩。PR 说明指出，UPX 压缩会导致内存占用翻倍。  

  **推进意义：** 优先保障运行时内存效率，适合资源受限的本地 AI、嵌入式或边缘设备场景；代价是发布包体积增加。后续需要找到兼顾安装体积与内存占用的替代方案。

### 3.4 历史修复批量整合

以下 PR 将多个较早提交的修复集中合入，范围涵盖 Launcher Dockerfile、配置文档、Cron 服务与命令、Steering spec 等：

- **PR #1551**：整合 #1428、#1422、#1417  
  https://github.com/sipeed/picoclaw/pull/1551
- **PR #1543**：整合 #1520、#1519、#1518、#1515、#1517  
  https://github.com/sipeed/picoclaw/pull/1543
- **PR #1546**：整合 #1480、#1479、#1478、#1473、#1467  
  https://github.com/sipeed/picoclaw/pull/1546
- **PR #1555**：整合 #1390、#1389、#1383、#1381  
  https://github.com/sipeed/picoclaw/pull/1555
- **PR #1558**：整合 #1344、#1342、#1341、#1331  
  https://github.com/sipeed/picoclaw/pull/1558
- **PR #1559**：整合 #1327、#1319、#1318、#1313  
  https://github.com/sipeed/picoclaw/pull/1559

**推进意义：** 批量收口提升了修复进入主线的效率，也降低了分散 PR 长期滞留造成的维护复杂度。不过，大量聚合合入会增加代码审查和回归定位难度，发布前宜按模块进行针对性验证。

### 今日进展评估

- **功能与稳定性进展：** 中等偏高，主要收益来自上游同步、WebSocket 鉴权修复及历史缺陷集中整合。
- **新需求进展：** 较低，今日无新 Issue，也没有待合并 PR。
- **发布活动：** 无新版本，修复尚无新的 Release 承载。
- **整体健康度：** **良好但带轻微积压信号**。当前待处理 PR 为 0，队列清晰；但大量早期 PR 延迟关闭，且大型同步 PR 尚未对应新的版本发布。

---

## 4. 社区热点

今日没有 Issue 更新，所有 9 个 PR 的点赞数和评论数均为 **0**，因此无法形成基于评论量或 reaction 的明确社区热点。

### 热度最高的重要 PR

- **PR #2810 — 上游同步及 Magicform 定制迁移**  
  https://github.com/sipeed/picoclaw/pull/2810  
  虽无公开互动，但从变更规模和工程影响看，它是今日最值得关注的 PR。其背后诉求主要是：
  1. 保持 PicoClaw 与上游主线同步；
  2. 降低长期分叉带来的升级成本；
  3. 保留 Magicform 定制能力；
  4. 适应上游 Agent、Tools 与 Channel 配置的结构性重构。

### 次要热点

- **PR #2363 — WebSocket 鉴权修复**  
  https://github.com/sipeed/picoclaw/pull/2363  
  关联 Issue #2354：  
  https://github.com/sipeed/picoclaw/issues/2354  
  反映用户或维护者对频道连接鉴权稳定性的明确需求。

- **PR #257 — 暂时关闭 UPX**  
  https://github.com/sipeed/picoclaw/pull/257  
  反映了资源受限部署中“安装包体积”和“运行时内存”之间的权衡需求。

> 社区热度结论：今日数据中没有高互动 PR 或 Issue；热度主要来自变更重要性，而不是评论或点赞数量。

---

## 5. Bug 与稳定性

今日没有新建或活跃 Issue。可识别的稳定性问题主要由已关闭 PR 及其摘要反映。

### 高优先级

#### WebSocket 身份认证失败

- Issue：#2354  
  https://github.com/sipeed/picoclaw/issues/2354
- Fix PR：#2363  
  https://github.com/sipeed/picoclaw/pull/2363
- 状态：**已有 fix PR，关联 PR 已关闭**

**影响：** 可能导致 WebSocket 频道无法建立连接或认证请求被错误拒绝。  
**评估：** 属于频道接入链路的核心问题，严重度为中高。虽然关联修复已关闭，但仍建议在目标版本中验证：
- 有效凭证可正常连接；
- 无效或缺失凭证被稳定拒绝；
- 不同大小写的 Header 均能正确识别；
- 反向代理、CDN 或自定义网关场景下行为一致。

### 中优先级

#### UPX 压缩导致内存占用翻倍

- PR：#257  
  https://github.com/sipeed/picoclaw/pull/257
- 状态：**已有处理方案，UPX 暂时关闭**

**影响：** 在内存容量有限的设备上，压缩后的可执行文件可能增加加载或解压阶段的峰值内存，影响长会话及多 Agent 场景。  
**评估：** 该 PR 属于构建与运行时稳定性权衡，而非传统功能 Bug。其关闭状态意味着当前通过停止压缩规避问题，但尚未形成更优的长期构建方案。

### 中低优先级

#### 上游同步与目录重构带来的潜在回归

- PR：#2810  
  https://github.com/sipeed/picoclaw/pull/2810
- 状态：**已关闭，但变更规模较大**

**潜在影响：**
- Agent loop 拆分后调用链行为变化；
- Tools 路径重组导致插件或扩展引用失效；
- Channel 配置迁移影响旧配置加载；
- Magicform 定制迁移后与上游新结构不完全兼容。

**评估：** PR 摘要未提供新增 Bug 报告，因此不将其列为已确认缺陷；但 1,095 个提交的同步量意味着回归风险不可忽视。

### 历史修复集中合入所覆盖的问题

- PR #1551、#1543、#1546、#1555、#1558、#1559  
  https://github.com/sipeed/picoclaw/pull/1551  
  https://github.com/sipeed/picoclaw/pull/1543  
  https://github.com/sipeed/picoclaw/pull/1546  
  https://github.com/sipeed/picoclaw/pull/1555  
  https://github.com/sipeed/picoclaw/pull/1558  
  https://github.com/sipeed/picoclaw/pull/1559

这些 PR 覆盖 Launcher Dockerfile、配置文档、Cron、Steering spec 等模块，说明此前存在一定修复碎片化问题。聚合 PR 已关闭，但摘要未给出每个原始修复的复现条件和回归结果，无法进一步判断严重程度。

---

## 6. 功能请求与路线图信号

今日没有新 Issue，因此没有明确的新功能需求，也没有可量化的社区投票或路线图信号。

### 可从已关闭 PR 推断的近期方向

1. **持续跟进上游主线**
   - PR：https://github.com/sipeed/picoclaw/pull/2810
   - 预计下一阶段重点是验证大规模同步后的构建、测试和兼容性，并形成可发布的稳定版本。

2. **强化 Channel 连接可靠性**
   - PR：https://github.com/sipeed/picoclaw/pull/2363
   - WebSocket 鉴权、Header 规范化和连接兼容性可能成为频道适配层的持续投入方向。

3. **优化资源受限设备部署**
   - PR：https://github.com/sipeed/picoclaw/pull/257
   - 当前临时关闭 UPX，说明“更小安装包且低内存占用”仍是明确工程诉求。后续可能探索：
     - 更合理的构建选项；
     - 平台差异化压缩；
     - 发布包拆分；
     - 启动阶段内存基准测试。

4. **完善定时任务与运行控制能力**
   - PR：https://github.com/sipeed/picoclaw/pull/1543
   - Cron 服务、Cron 命令与 Steering spec 的修复被集中整合，表明定时任务与 Agent 行为控制仍是重要基础能力。

### 下一版本可能纳入的内容

由于当前待合并 PR 为 0，下一版本更可能基于已经合入主线的变更构建，而非新增功能驱动。候选内容包括上游同步、WebSocket 鉴权修复、UPX 调整及历史修复合集。是否正式发布以及具体版本范围，当前数据无法确认。

---

## 7. 用户反馈摘要

今日没有 Issue 评论，也没有 PR 评论或点赞数据，因此无法提炼可归属于终端用户的具体使用场景、满意度或负面反馈。

可从变更内容间接观察到的需求信号：

- **频道用户：** 需要 WebSocket 鉴权稳定、跨代理环境兼容的连接能力。  
  https://github.com/sipeed/picoclaw/pull/2363
- **边缘设备及本地部署用户：** 更关注运行时内存，而不是单纯压缩发布包体积。  
  https://github.com/sipeed/picoclaw/pull/257
- **二次开发者与定制分支用户：** 需要低成本跟进上游，同时保留本地定制能力。  
  https://github.com/sipeed/picoclaw/pull/2810
- **高级用户：** 定时任务、Steering 与 Agent 行为控制需要更稳定的一致行为。  
  https://github.com/sipeed/picoclaw/pull/1543

上述内容属于维护变更所反映的间接诉求，不应视作已验证的用户反馈。

---

## 8. 待处理积压

### 当前公开队列

- 待处理 Issue：**0**
- 待合并 PR：**0**
- 过去 24 小时已关闭或合并 PR：**9**

因此，目前没有公开可识别的未处理 Issue 或 PR 积压。

### 需要维护者继续关注的历史信号

1. **多个 PR 生命周期较长**
   - #2810 创建于 2026-05-07，更新于 2026-12-09；  
     https://github.com/sipeed/picoclaw/pull/2810
   - #1551、#1546、#1543、#1558、#1555、#1559 创建于 2026-03-14，直到 12 月才更新关闭；  
     https://github.com/sipeed/picoclaw/pull/1551  
     https://github.com/sipeed/picoclaw/pull/1546  
     https://github.com/sipeed/picoclaw/pull/1543  
     https://github.com/sipeed/picoclaw/pull/1558  
     https://github.com/sipeed/picoclaw/pull/1555  
     https://github.com/sipeed/picoclaw/pull/1559
   - #257 创建于 2026-02-16，同日关闭于 12 月；  
     https://github.com/sipeed/picoclaw/pull/257

   这些 PR 虽然已关闭，但仍反映维护者曾同时背负多条历史分支。后续应建立定期清理和过期 PR 复审机制。

2. **PR 已关闭但缺少发布闭环**
   - 今日没有新 Release，因此无法确认上述修复已进入可供用户升级的正式版本。
   - 建议维护者明确 PR #2810、#2363 和 #257 对应的发布版本及升级说明。  
     https://github.com/sipeed/picoclaw/pull/2810  
     https://github.com/sipeed/picoclaw/pull/2363  
     https://github.com/sipeed/picoclaw/pull/257

3. **大型同步后的隐性回归风险**
   - 上游同步涉及约 1,095 个提交，且调整 Agent、Tools、Channel 配置结构。
   - 建议持续关注构建失败、配置迁移失败、旧插件失效及频道连接回归问题。

---

## 项目健康度结论

**综合健康度：良好。**

- **代码流转：** 良好，待合并 PR 为 0，历史修复集中收口；
- **社区活跃度：** 一般偏低，24 小时内无 Issue 更新，PR 互动均为 0；
- **稳定性：** 改善明显，WebSocket 鉴权、资源占用及多项历史修复得到处理；
- **发布节奏：** 偏慢，9 个已关闭 PR 尚无新版本发布承接；
- **主要风险：** 大规模上游同步后的隐性回归，以及长期 PR 延迟关闭所暴露的维护积压。

**今日核心判断：** PicoClaw 当前并非停滞，而是处于“存量 PR 集中清理、上游大规模同步完成、等待发布验证”的阶段。下一关键动作应是完成回归测试并发布包含这些修复的新版本。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**统计日期：2026-12-09**  
**仓库：** [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)  
**数据范围：过去 24 小时**

## 1. 今日速览

- 过去 24 小时共更新 **13 条 PR**，全部处于已关闭或已合并状态，当前 **待合并 PR 为 0**，显示远程协作、DSH 会话稳定性、计费与同步逻辑等方向集中完成了一轮集中收敛。
- 今日唯一 Issue 为账号封禁申诉 [#3345](https://github.com/netease-youdao/LobsterAI/issues/3345)，反映自动化签到等非官方使用方式可能触发账号风控，属于需要维护者及时处置的用户信任与合规问题。
- 今日无新版本发布；本轮改动集中在远程运行、WebSocket、MCP、Agent 会话、计费及 UI 交互等基础设施和可靠性领域，尚未形成可确认的正式版本交付。
- 整体活跃度较高，13 条 PR 体现出多人并行开发，但“无待合并 PR、无发布”意味着当前更偏向内部修整与问题收敛，版本发布节奏可能仍需跟进。

---

## 2. 项目进展

### 远程协作与同步稳定性

- [#3348 — fix(im): only offer session approval for eligible requests](https://github.com/netease-youdao/LobsterAI/pull/3348)  
  将会话审批能力限制在符合条件请求上，减少不适用请求被错误展示审批入口的问题。

- [#3347 — perf(remote): cap mcp reconnect attempts and reuse projection worker](https://github.com/netease-youdao/LobsterAI/pull/3347)  
  为 MCP 重连设置次数上限，并复用投影 Worker，降低远端服务异常时可能产生的无限重试和额外资源消耗。

- [#3346 — fix(remote,ownership): handle legacy reconciling runs and harden sync/preview lifecycle](https://github.com/netease-youdao/LobsterAI/pull/3346)  
  新增旧版 reconciling run 的识别与分类，覆盖 Active DSH Binding、已退出 OpenClaw Binding、原生会话不匹配和缺失 Gateway Binding 等状态；同时加固同步、预览及所有权批处理生命周期。

- [#3344 — fix(cowork,remote): reconcile stale turn usage and refresh remote settings banner](https://github.com/netease-youdao/LobsterAI/pull/3344)  
  修正陈旧 Turn 用量数据的对账逻辑，区分已完成计费与未计费失败场景，并刷新远程设置提示，减少用量统计偏差和状态提示过期。

- [#3340 — fix(remote,cowork): probe ownership claim capability and harden auto-scroll reattach](https://github.com/netease-youdao/LobsterAI/pull/3340)  
  增加只读的所有权认领能力探测，解除能力探测与本地云同步的耦合；同时强化自动滚动重新附着行为。

- [#3339 — fix(remote): sync presentations linked in the following turn](https://github.com/netease-youdao/LobsterAI/pull/3339)  
  修复展示物在后续 Turn 中产生关联时无法同步的问题，提升远程会话内容完整性。

- [#3338 — feat(remote): add websocket connection diagnostics and agent-only batch sync](https://github.com/netease-youdao/LobsterAI/pull/3338)  
  为 WebSocket 增加经过白名单约束的连接阶段、关闭原因及传输诊断能力，并引入仅面向 Agent 的批量同步支持，为远端故障定位提供更细粒度信息。

### DSH 与 Agent 会话可靠性

- [#3349 — fix(dsh,remote): protect active subagent parents from reaping and settle stalled turns](https://github.com/netease-youdao/LobsterAI/pull/3349)  
  保护正在运行的子 Agent 父会话及已激活目标，避免会话回收器误清理活跃任务；并处理卡住的 Turn，改善多层级子 Agent 场景下的稳定性。

- [#3343 — fix(dsh,cowork): harden turn failure/reconnect handling and plugin panel classification](https://github.com/netease-youdao/LobsterAI/pull/3343)  
  强化 DSH Turn 失败信息的持久化与格式化，补充传输重连进度跟踪，并对空失败用量进行抑制；同步改进插件面板分类，降低失败状态丢失或误报。

### 性能与交互优化

- [#3342 — perf(dsh): disable unused workspace-changes and yield remote scans](https://github.com/netease-youdao/LobsterAI/pull/3342)  
  停用未使用的 workspace-changes 流程，并为远程扫描让出执行资源，减少不必要工作对主流程的占用。

- [#3341 — fix(cowork): require downward movement before reattaching auto-scroll](https://github.com/netease-youdao/LobsterAI/pull/3341)  
  用户主动脱离底部后，仅在确认向下移动时才重新启用自动滚动，避免触控板轻微上滑被误判为需要恢复跟随，造成对话视图跳动。

### 分支与版本准备

- [#3337 — Liuzhq/2026.12.4](https://github.com/netease-youdao/LobsterAI/pull/3337)  
  指向 `2026.12.4` 版本的分支或版本准备项。

- [#3336 — Liuzhq/2026.12.4](https://github.com/netease-youdao/LobsterAI/pull/3336)  
  同一版本准备方向的另一分支或更新。  
  **注意：** 今日没有对应 Release，因此该版本分支的合入和发布状态需要维护者确认。

### 整体推进判断

本轮工作覆盖了远程会话生命周期、WebSocket 诊断、MCP 重连、Agent 失败恢复、用量计费、所有权同步和 Cowork 交互等关键链路，属于较系统的稳定性推进。13 条 PR 全部关闭且无待合并项，表明开发收尾速度较快；但由于没有新版本，用户端是否已经获得这些改进仍无法从当前数据确认。

---

## 3. 社区热点

### Issue

#### 账号被禁用并申请解封 — [#3345](https://github.com/netease-youdao/LobsterAI/issues/3345)

- 状态：**Open**
- 作者：@Mark-7766
- 评论数：**1**
- 当前反应数：**0**
- 创建及更新时间：2026-12-09

这是今日唯一 Issue，也是唯一有评论的用户反馈。用户通过手机号登录时收到“账号已被禁用”提示，无法进入应用。用户说明曾使用 DSH 签到插件自动执行 LobsterAI 内置模型接口签到，推测该行为触发风控，并表示已清理本地登录凭据和 Token，后续仅通过官方客户端操作。

**核心诉求：**

1. 请求人工复核并恢复账号；
2. 明确禁止或高风险的非官方自动化签到行为；
3. 降低正常用户因插件操作被封禁后的申诉成本。

**风险判断：** Issue 热度不高，但涉及账号可达性和信任问题，严重性高于一般功能反馈。建议维护者尽快给出人工审核结论，并公开说明官方客户端、第三方插件和自动化签到的支持边界。

### PR

今日没有 PR 获得公开评论或点赞，因此无法从社区反馈中判定某一项 PR 最受欢迎。按影响范围和主题聚合，较受关注的方向集中在：

- 子 Agent 会话保护与卡死 Turn 收敛：[#3349](https://github.com/netease-youdao/LobsterAI/pull/3349)
- 远程 WebSocket 诊断与 Agent 批量同步：[#3338](https://github.com/netease-youdao/LobsterAI/pull/3338)
- MCP 重连与 Worker 复用优化：[#3347](https://github.com/netease-youdao/LobsterAI/pull/3347)
- 远程同步及预览生命周期加固：[#3346](https://github.com/netease-youdao/LobsterAI/pull/3346)
- 用量计费与陈旧状态对账：[#3344](https://github.com/netease-youdao/LobsterAI/pull/3344)

---

## 4. Bug 与稳定性

### 严重

#### 1. 账号被禁用导致用户完全无法登录

- Issue：[#3345](https://github.com/netease-youdao/LobsterAI/issues/3345)
- 状态：**未解决**
- 影响范围：使用相关自动化签到方式且触发风控的账号；当前至少 1 名用户明确报告。
- 修复 PR：**未发现对应 fix PR**。

该问题直接阻断应用访问。虽然根因可能与第三方自动化行为有关，但封禁后缺少清晰、自助且可追踪的申诉流程，会显著放大用户挫败感。建议将其作为账号治理与申诉链路问题单独跟进。

### 高

#### 2. 活跃子 Agent 会话可能被错误回收

- PR：[#3349](https://github.com/netease-youdao/LobsterAI/pull/3349)
- 状态：**已关闭**
- 影响：多层级子 Agent 或远程并行任务运行时，父会话、armed goals 或未结束执行可能被 session-reaper 提前清理。

若问题曾在线上出现，修复规模涉及完整祖先链跟踪，风险和收益都较高。由于该 PR 已关闭，可视为已有修复进入代码线，但需结合后续版本发布确认实际覆盖。

#### 3. 旧版 reconciling run 与远程同步生命周期不一致

- PR：[#3346](https://github.com/netease-youdao/LobsterAI/pull/3346)
- 状态：**已关闭**
- 影响：持久化运行绑定与原生会话状态不一致时，可能出现旧任务无法收敛、预览或同步状态异常。

该 PR 已针对 Legacy 状态分类及同步、预览生命周期进行加固，属于远程会话可靠性的关键修复。

#### 4. Turn 失败持久化与重连状态丢失

- PR：[#3343](https://github.com/netease-youdao/LobsterAI/pull/3343)
- 状态：**已关闭**
- 影响：网络错误、连接中断或空失败用量场景下，失败状态可能未被准确保存或被误报。

已有 PR 处理失败格式化、传输重连进度和空失败用量抑制，风险已有明确修复路径。

### 中

#### 5. 陈旧 Turn 用量导致计费与状态偏差

- PR：[#3344](https://github.com/netease-youdao/LobsterAI/pull/3344)
- 状态：**已关闭**
- 影响：已完成、失败、零 Token 等 Turn 场景的计费口径可能不一致，远程设置提示也可能过期。

已有 PR 增加 `completedBilled`、`unbilledFailed` 等区分并执行对账。

#### 6. MCP 重连无节制与投影 Worker 重复创建

- PR：[#3347](https://github.com/netease-youdao/LobsterAI/pull/3347)
- 状态：**已关闭**
- 影响：远端异常时可能造成重复重试、额外 CPU/内存开销及连接抖动。

已有 PR 增加重连上限并复用 Worker。

#### 7. 后续 Turn 关联展示物无法同步

- PR：[#3339](https://github.com/netease-youdao/LobsterAI/pull/3339)
- 状态：**已关闭**
- 影响：远程对话中的演示文稿或展示物可能缺失，影响远程协作内容完整性。

已有对应修复 PR。

#### 8. WebSocket 故障诊断不足

- PR：[#3338](https://github.com/netease-youdao/LobsterAI/pull/3338)
- 状态：**已关闭**
- 影响：连接失败或异常关闭时缺少阶段和原因信息，增加线上排障难度。

该 PR 增加经白名单约束的诊断数据，属于可观测性与稳定性能力建设。

### 低

#### 9. Cowork 自动滚动重新附着行为不合理

- PR：[#3341](https://github.com/netease-youdao/LobsterAI/pull/3341)
- 状态：**已关闭**
- 影响：用户查看历史消息时，轻微触控板手势可能让视图突然跳回底部。

已有 PR 修正触发条件。

#### 10. 无效工作区变更扫描占用执行资源

- PR：[#3342](https://github.com/netease-youdao/LobsterAI/pull/3342)
- 状态：**已关闭**
- 影响：后台扫描可能竞争主流程资源，造成不必要的延迟。

已有性能优化 PR。

---

## 5. 功能请求与路线图信号

### 已进入开发、可能纳入下一版本

1. **远程 WebSocket 可观测性**  
   [#3338](https://github.com/netease-youdao/LobsterAI/pull/3338) 已加入连接阶段、关闭原因和传输诊断。建议后续配套用户可见的状态面板或日志导出能力。

2. **Agent 专用批量同步**  
   [#3338](https://github.com/netease-youdao/LobsterAI/pull/3338) 已出现明确实现，属于远程协作效率方向，后续可能扩展到更多 Agent 场景。

3. **远程所有权认领能力探测**  
   [#3340](https://github.com/netease-youdao/LobsterAI/pull/3340) 引入只读能力探测，并减少与云同步的耦合。该方向可继续发展为版本协商、灰度兼容和能力驱动的 UI。

4. **仅向符合条件的请求展示会话审批**  
   [#3348](https://github.com/netease-youdao/LobsterAI/pull/3348) 表明审批体验正在从“通用入口”转向“按请求能力与类型动态呈现”。

5. **远程展示物关联同步**  
   [#3339](https://github.com/netease-youdao/LobsterAI/pull/3339) 增强后续 Turn 与展示物的关联同步，可能属于下一版本远程内容完整性的一部分。

### 需要路线图明确的需求

#### 自动化签到与插件行为的合规边界

[#3345](https://github.com/netease-youdao/LobsterAI/issues/3345) 暴露出用户对以下事项缺乏明确认知：

- 是否允许第三方插件自动签到；
- 使用内置模型接口自动请求签到是否违反服务条款；
- 哪些行为可能触发账号风控；
- 账号被封禁后的申诉、复核和恢复流程；
- Token 与凭据清理后是否仍需执行额外安全检查。

建议路线图补充正式的使用规范、风控说明和自助申诉入口。当前没有明确 PR 对应这一诉求。

#### 版本发布与变更说明

虽然已有两个 `2026.12.4` 分支项：

- [#3337](https://github.com/netease-youdao/LobsterAI/pull/3337)
- [#3336](https://github.com/netease-youdao/LobsterAI/pull/3336)

但今日没有 Release，也无发布说明。建议明确哪些 PR 已进入目标版本，并提供破坏性变更、升级步骤及回滚说明。

---

## 6. 用户反馈摘要

### 真实使用场景

- 用户使用手机号作为登录账号；
- 日常依赖 LobsterAI 内置模型，并通过 DSH 签到插件自动化签到；
- 在 2026-12-09 约 15:30 登录时，被提示账号已禁用；
- 欢迎页登录跳转后直接报错，用户无法进入应用。

### 用户痛点

1. **账号不可达是阻断性问题**：用户无法继续使用产品，影响远高于普通 UI 或功能缺陷。
2. **自动化行为边界不清晰**：用户未意识到该方式可能触发风控，并强调没有商业化或对外服务意图。
3. **申诉体验缺少确定性**：Issue 已收到 1 条评论，但当前仍为 Open，尚无公开处理结论。
4. **安全整改后的恢复路径不明确**：用户表示已清除本地凭据和 Token，但是否足以解除风控仍不清晰。

### 满意度信号

- 今日没有点赞、感谢或其他正向反应，无法确认用户对处理结果满意。
- 用户主动说明整改措施，体现配合意愿，对维护者而言是积极信号。
- 当前核心诉求仍是账号恢复，而不是提出新增功能。

---

## 7. 待处理积压

### 需立即响应

#### 账号封禁申诉仍处于开放状态

- Issue：[#3345](https://github.com/netease-youdao/LobsterAI/issues/3345)
- 当前状态：Open
- 已等待：当日创建，尚不属于长期积压，但属于需当天处理的高优先级事项。
- 建议：明确是否已人工复核、恢复账号，或向用户提供合规且可追踪的补充材料渠道。

### 无长期未响应条目可确认

根据所提供的过去 24 小时数据，无法识别长期未响应的历史 Issue 或 PR；当前数据只包含 1 条 Issue 和 13 条 PR，且所有 PR 均已关闭或合并、待合并队列为空。

### 建议持续关注的发布积压

- 今日 PR 更新量较高，但 **13 条均已关闭或合并，待合并为 0**；
- 同时 **新版本发布为 0**；
- `2026.12.4` 相关分支项仍需确认是否已完成集成、测试和发布：
  - [#3337](https://github.com/netease-youdao/LobsterAI/pull/3337)
  - [#3336](https://github.com/netease-youdao/LobsterAI/pull/3336)

这并非传统意义上的待合并 PR 积压，但属于“修复已收敛、版本尚未交付”的发布风险，应确认发布准备度。

---

## 项目健康度结论

**总体健康度：良好偏高，但发布与账号治理存在风险。**

- **开发活跃度：高。** 单日 13 条 PR，覆盖多个核心模块。
- **收敛效率：高。** 所有 PR 均已关闭或合并，无待合并项。
- **稳定性进展：明显。** 子 Agent 回收、卡死 Turn、失败持久化、MCP 重连、计费对账和远程同步均有针对性改动。
- **社区反馈：偏弱。** 仅 1 条 Issue、1 条评论，无公开点赞和 PR 讨论，样本不足以判断广泛满意度。
- **主要风险：**
  1. [#3345](https://github.com/netease-youdao/LobsterAI/issues/3345) 的账号风控与申诉问题尚未解决；
  2. 大量修复尚未对应正式 Release，用户侧收益尚不明确；
  3. `2026.12.4` 分支的集成与发布状态需要尽快确认；
  4. 今日缺少回归测试、CI 结果和用户侧验证信息，无法仅凭 PR 关闭状态确认修复质量。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报｜2026-12-09

> 数据范围：过去 24 小时  
> Issues 更新 21 条（新开/活跃 9，关闭 12）；PR 更新 50 条（待合并 37，已合并/关闭 13）；新版本 0。

## 1. 今日速览

QwenPaw 今日保持较高开发活跃度，共有 **50 条 PR 更新、21 条 Issue 更新**，重点集中在聊天历史可靠性、通道热重载、QQ/飞书插件稳定性及大文件读取正确性。当前仍处于较高强度的缺陷收敛期：21 条 Issue 中有 **12 条关闭**，说明多项存量问题已有处理进展，但 **37 条 PR 仍待合并**，且若干修复涉及历史存储与通道配置等核心链路。Beta 版本相关回归较集中，包括 transcript 存储膨胀、分页游标失效和历史重载后界面跳动，反映发布前仍需加强回归测试与数据迁移保护。综合判断，项目健康度为**中等偏积极**：响应和修复速度较快，但核心架构、并发一致性及跨版本兼容风险仍值得持续关注。

---

## 2. 版本发布

过去 24 小时无新版本发布。

近期问题反馈主要涉及 `2.3.1-beta.2`、`2.3.1-beta.3` 及当前主干分支，说明版本迭代频繁。若用于生产环境，建议暂缓将 Beta 版本作为稳定基线，并重点验证历史会话迁移、长时间对话及多通道接入场景。

---

## 3. 项目进展

### 3.1 聊天历史与数据迁移稳定性

- **PR #9159：修复旧版迁移失败并统一离线清理**  
  针对不完整的 legacy import 阻塞后续会话请求的问题，计划按需恢复迁移任务、验证剩余数据源、替换临时导入存储并重新执行迁移。  
  这是对新版聊天历史体系的重要补强，直接关联 [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060) 和 [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071) 所暴露的分页、迁移稳定性问题。  
  状态：**Open / Under Review**。  
  链接：[PR #9159](https://github.com/agentscope-ai/QwenPaw/pull/9159)

- **PR #9124：保留流式消息与阅读位置**  
  尝试在发送或接收流式回复、历史与最新消息切换、跨标签页自动附加等场景中维持阅读视口，减少界面跳动。  
  该工作与今日新出现的 reasoning block 折叠跳转问题 [#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169) 直接相关，但目前关闭状态需确认修复是否已进入主线。  
  状态：**Closed**。  
  链接：[PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124)

- **PR #9067：重构 agent revision 为共享字段和增量数据**  
  将完整累计的 agent scroll/seen 状态改为不可变父链与增量补丁，降低正常轮次反复写入整份累计状态的成本，同时保留已完成轮次的分叉能力。  
  这是聊天历史底层存储结构的实质性优化。  
  状态：**Closed**。  
  链接：[PR #9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)

- **PR #9166：缺失会话可恢复到新任务**  
  处理访问已删除或不存在会话时，侧栏触发“新建任务”事件无法被错误页/加载页消费的问题。改善旧链接失效后的恢复路径。  
  状态：**Closed**。  
  链接：[PR #9166](https://github.com/agentscope-ai/QwenPaw/pull/9166)

### 3.2 通道配置与消息投递

- **PR #9171：收敛通道配置重载范围并放宽运行时 SHA 检查**  
  针对 [#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)，一方面限定配置重载范围，另一方面允许运行时启动时关闭严格的源码摘要校验，以降低 `SOURCE_REVISION_MISMATCH` 导致的重载失败。  
  这是今日最关键的基础设施修复之一，但放宽 SHA 校验也可能牺牲源码一致性保护，需审查其边界条件。  
  状态：**Open / Under Review**。  
  链接：[PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)

- **PR #8825：Provider 被禁用时回退全局默认模型**  
  当 agent 运行配置仍引用已禁用 Provider 时，不再直接抛出 `Provider is disabled`，而是回退到全局默认模型。  
  对应已关闭问题 [#8579](https://github.com/agentscope-ai/QwenPaw/issues/8579)，改善飞书、钉钉、企微、微信等通道因模型配置失效而直接失败的情况。  
  状态：**Closed**。  
  链接：[PR #8825](https://github.com/agentscope-ai/QwenPaw/pull/8825)

- **PR #9098 对应修复：通道投递失败不应取消整个 agent turn**  
  已关闭问题指出，回复发送阶段的通道异常会导致整轮对话取消、已生成答案丢失。  
  状态：**Issue Closed**，当前展示数据中未见明确对应的合并 PR。  
  链接：[Issue #9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)

- **PR #8963：QQ WebSocket 清理异常后继续重连**  
  修复 QQ Gateway 断线清理异常导致重连监督器永久退出的问题。此前 worker 仍显示 ready，但实际已断开且无法收消息。  
  对应已关闭问题 [#8962](https://github.com/agentscope-ai/QwenPaw/issues/8962)。  
  状态：**Closed**。  
  链接：[PR #8963](https://github.com/agentscope-ai/QwenPaw/pull/8963)

- **PR #9022：飞书忽略 @全体成员并恢复配置重载**  
  增加“忽略 @所有人”的群聊行为，并处理升级后配置兼容和配置重载问题。  
  状态：**Closed**。  
  链接：[PR #9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)

### 3.3 文件、附件与工具调用

- **PR #8768：修复本地附件路径中的 `#`**  
  对 `file://` URI 中的 `#` 做转义，解决 Windows 工作区路径含 `#` 时图片和文件无法解析的问题。  
  对应已关闭问题 [#8696](https://github.com/agentscope-ai/QwenPaw/issues/8696)。  
  状态：**Closed**。  
  链接：[PR #8768](https://github.com/agentscope-ai/QwenPaw/pull/8768)

- **Issue #8629 已关闭：历史大图重复发送及误导性重试提示**  
  修复请求级媒体拒绝后，旧图片仍被反复发送给模型，以及重试文本仍显示“Image loaded”的问题。  
  链接：[Issue #8629](https://github.com/agentscope-ai/QwenPaw/issues/8629)

- **Issue #9063 已关闭：工具调用卡片标题行高度跳动**  
  修复连续执行 shell 命令时，“执行中”切换到“已完成”造成内容整体上移的问题，改善对话界面的视觉稳定性。  
  链接：[Issue #9063](https://github.com/agentscope-ai/QwenPaw/issues/9063)

### 3.4 Provider、模型发现与创作插件

- **PR #8974：识别 OpenAI 兼容模型中的 `max_input_tokens`**  
  扩展模型发现逻辑对上下文窗口元数据的兼容范围，与 Anthropic 和 DashScope 的发现实现保持一致。  
  状态：**Open**。  
  链接：[PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)

- **PR #9157：新增 IteraCompute Provider**  
  新增内置 OpenAI 兼容的多模型供应商，支持用户自带 API Key，并可动态发现聊天模型。  
  状态：**Open / Under Review**。  
  链接：[PR #9157](https://github.com/agentscope-ai/QwenPaw/pull/9157)

- **PR #8915、#8917、#8932、#8933**：提升 Creator 结构化输出与视频记忆健壮性  
  重点包括：
  - 跳过无效 JSON 候选并查找平衡 JSON；
  - 从夹杂文本中提取最长合法 JSON；
  - 限制视频尾部短片段不超过 `max_scene_sec`；
  - 对根主题及空实体执行安全归一化。  
  状态：**Open**。  
  链接：[PR #8915](https://github.com/agentscope-ai/QwenPaw/pull/8915) · [PR #8917](https://github.com/agentscope-ai/QwenPaw/pull/8917) · [PR #8932](https://github.com/agentscope-ai/QwenPaw/pull/8932) · [PR #8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)

- **PR #8905、#8911、#8907、#8909**：强化通用边界处理  
  覆盖 JSON Pointer 数组索引校验、JSON Schema `allOf` 字符串强制转换、跳过空文本块以及过滤 `null` 列表项。  
  状态：**Open**。  
  链接：[PR #8905](https://github.com/agentscope-ai/QwenPaw/pull/8905) · [PR #8911](https://github.com/agentscope-ai/QwenPaw/pull/8911) · [PR #8907](https://github.com/agentscope-ai/QwenPaw/pull/8907) · [PR #8909](https://github.com/agentscope-ai/QwenPaw/pull/8909)

### 3.5 整体推进评估

今日工作主要不是新增大型功能，而是围绕 **Beta 版本稳定性、历史数据安全、通道可靠性和工具结果准确性** 做底层加固。若 #9159、#9171 等大型 PR 顺利合入，项目在聊天迁移和通道热重载方面将明显前进；但合并和回归验证尚未完成，因此更适合评价为“修复密集、方向正确，但尚未形成稳定版闭环”。

---

## 4. 社区热点

### 4.1 Issues

1. **[#7850] Driver card 并发策略更新丢失**  
   链接：[Issue #7850](https://github.com/agentscope-ai/QwenPaw/issues/7850)  
   - 评论数：6，为今日评论最多的 Issue。  
   - 核心矛盾：`reload_driver()` 的读—改—写流程跨越较慢的 handler 构建过程，最终可能用旧卡片覆盖并发写入的新 policy。  
   - 用户诉求：需要并发安全的更新机制，避免静默丢失策略配置。  
   - 修复状态：**未见明确 fix PR**。

2. **[#9169] 折叠 reasoning block 后历史重载发生非受控跳转**  
   链接：[Issue #9169](https://github.com/agentscope-ai/QwenPaw/issues/9169)  
   - 评论数：2，今日新开。  
   - 用户诉求：长会话中折叠可见 reasoning 区块后，页面不应跳到数屏之外。  
   - 修复状态：可能与 [PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124) 的阅读位置保持工作相关，但当前尚无明确对应修复。

3. **[#9160] 修复 Windows 11 版本识别**  
   链接：[Issue #9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)  
   - 评论数：3，今日新开。  
   - 用户诉求：不能仅依赖 `platform.release()` 判断 Windows 版本，应结合 build number 区分 Windows 11。  
   - 修复状态：**未见 fix PR**。

4. **[#9156] 收件箱更新在临时读取失败时可能丢失历史**  
   链接：[Issue #9156](https://github.com/agentscope-ai/QwenPaw/issues/9156)  
   - 评论数：2，今日新开。  
   - 核心风险：读取失败被当作空历史，更新成功后可能覆盖原始内容；标记已读还会掩盖读取错误。  
   - 修复状态：**未见 fix PR**。

5. **[#9099] 修改通道配置后优雅重载失败**  
   链接：[Issue #9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)  
   - 评论数：1。  
   - 用户诉求：修改 `agent.json` 后应热加载新配置，而非报 `SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT` 后必须重启。  
   - 修复状态：已有 [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)，待合并。

### 4.2 PRs

今日展示的 PR 评论字段均为 `undefined`，因此无法依据评论数识别出最热 PR。按变更规模与影响范围看，以下 PR 最值得关注：

- [PR #9159](https://github.com/agentscope-ai/QwenPaw/pull/9159)：聊天历史迁移与离线清理，**size/XXL**。
- [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)：通道配置重载与运行时 SHA 校验，**size/XXL**。
- [PR #9157](https://github.com/agentscope-ai/QwenPaw/pull/9157)：新增 IteraCompute Provider，**size/XL**。
- [PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124)：流式消息和阅读位置保持，**size/XXXL**。
- [PR #9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)：agent revision 增量存储，**size/XL**。

这些 PR 集中于存储、迁移、通道和前端状态管理，均属于高影响核心链路，审查与回归测试成本也相应较高。

---

## 5. Bug 与稳定性

### 严重级别：S1 / 高风险

1. **收件箱更新可能覆盖既有历史**  
   [#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156)  
   临时读取失败被误判为空数据，可能造成不可逆历史丢失。**无明确 fix PR**。

2. **Beta 版 transcript 存储膨胀约 30 倍**  
   [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)  
   203 MB 的 legacy `history.db` 在按聊天拆分后膨胀至约 6.0 GB，单聊天达 5.7 GB。**Issue 已关闭**，但关闭并不等同于问题已彻底消除，发布前应确认迁移压缩、重复写入或全量复制问题是否解决。

3. **Driver policy 并发丢失更新**  
   [#7850](https://github.com/agentscope-ai/QwenPaw/issues/7850)  
   后台 reload 可能用陈旧卡片覆盖并发策略写入，属于配置持久化一致性问题。**无明确 fix PR**。

4. **legacy cursor 导致分页 400 并触发无界前端重试**  
   [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)  
   随机 UUID 被作为 `after_message_id` 使用时产生 `Invalid history cursor`，前端持续重试并使聊天区间歇性空白。**Issue 已关闭**；可能与 [PR #9159](https://github.com/agentscope-ai/QwenPaw/pull/9159) 的迁移恢复工作相关。

5. **旧消息 ID 导致 Platform Web App 会话加载失败**  
   [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060)  
   移动 Web App 打开旧会话时返回 HTTP 400。**Issue 已关闭**，迁移和游标兼容性是重点验证项。

### 严重级别：S2 / 中等风险

6. **通道配置热重载失败，必须重启才能生效**  
   [#9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)  
   已有 [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)，**待合并**。

7. **历史重载后折叠 reasoning block 引起视口非受控跳转**  
   [#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169)  
   **无明确 fix PR**；可能由 [PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124) 部分覆盖。

8. **CJK 强调规范化会改写引用块内波浪号代码围栏**  
   [#9163](https://github.com/agentscope-ai/QwenPaw/issues/9163)  
   Markdown 规范化器可能移动 Python 字符串中的标点。**无明确 fix PR**。

9. **通道投递错误取消整个 agent turn**  
   [#9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)  
   投递失败导致已生成回复丢失。**Issue 已关闭**，当前列表中未见明确对应 PR。

10. **孤儿 turn 恢复失败后 transcript SQLite 连接未释放**  
    [#9136](https://github.com/agentscope-ai/QwenPaw/issues/9136)  
    可能造成连接泄漏及长期运行后的资源占用。**Issue 已关闭**。

### 严重级别：S3 / 一般正确性与体验问题

11. **`read_file` 将尾部换行计为额外一行**  
    [#9150](https://github.com/agentscope-ai/QwenPaw/issues/9150)  
    行数可能比 `wc -l` 多 1。**无明确 fix PR**。

12. **旧工具结果重新截断时可能跳过同一行剩余内容**  
    [#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)  
    续读提示可能指向下一行，造成内容静默缺失。**无明确 fix PR**。

13. **Windows 11 版本识别错误**  
    [#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)  
    应结合 build number 判断。**无明确 fix PR**。

14. **工作区路径含 `#` 时附件无法解析**  
    [#8696](https://github.com/agentscope-ai/QwenPaw/issues/8696)  
    已有 [PR #8768](https://github.com/agentscope-ai/QwenPaw/pull/8768)，**已关闭**。

15. **QQ 清理异常后永久停止重连**  
    [#8962](https://github.com/agentscope-ai/QwenPaw/issues/8962)  
    已有 [PR #8963](https://github.com/agentscope-ai/QwenPaw/pull/8963)，**已关闭**。

16. **QQ 群聊在 `require_mention=true` 时静默丢弃消息**  
    [#9101](https://github.com/agentscope-ai/QwenPaw/issues/9101)  
    涉及 `bot_mentioned` 标记和 `GROUP_MESSAGE_CREATE` 支持。**Issue 已关闭**，需确认修复同时覆盖两个缺口。

17. **历史大图在每次模型调用中重复发送**  
    [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629)  
    **Issue 已关闭**。

18. **工具卡片执行中高度跳动**  
    [#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063)  
    **Issue 已关闭**。

19. **会话切换时全量重渲染导致 UI 冻结**  
    [#8288](https://github.com/agentscope-ai/QwenPaw/issues/8288)  
    问题说明中已更正根因，不能简单归因于消息数量或数据体量。**Issue 已关闭**。

---

## 6. 功能请求与路线图信号

### 明确的功能扩展

- **新增 IteraCompute Provider**  
  [PR #9157](https://github.com/agentscope-ai/QwenPaw/pull/9157) 已给出完整实现，具备进入下一版本候选的可能。  
  路线图信号：QwenPaw 正继续扩展 OpenAI 兼容的多供应商接入和 BYOK 模式。

- **为记忆写入使用独立模型**  
  [PR #7719](https://github.com/agentscope-ai/QwenPaw/pull/7719) 提出让 `ReMeLightMemoryManager` 的 `auto_memory`、`auto_dream`、`daily_paper`、`auto_fin` 等任务使用单独模型，以降低聊天主模型成本。  
  路线图信号：记忆系统可能从固定复用主模型，转向可配置、可独立选模。  
  状态：**Closed**，需确认是否已合入或被替代。

### 高概率进入下一版本的修复项

- 聊天历史迁移恢复：[PR #9159](https://github.com/agentscope-ai/QwenPaw/pull/9159)
- 通道配置热重载：[PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)
- OpenAI 兼容 Provider 的上下文窗口识别：[PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)
- Creator JSON 提取与视频记忆边界修复：[PR #8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)、[PR #8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)、[PR #8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)、[PR #8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)

### 尚无明确路线图承接的需求

- Windows 11 精确版本检测：[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)
- 读取失败时禁止覆盖历史：[#9156](https://github.com/agentscope-ai/QwenPaw/issues/9156)
- Driver policy 并发安全：[#7850](https://github.com/agentscope-ai/QwenPaw/issues/7850)
- reasoning 折叠后的稳定锚点：[#9169](https://github.com/agentscope-ai/QwenPaw/issues/9169)
- `read_file` 行数及截断续读语义：[#9150](https://github.com/agentscope-ai/QwenPaw/issues/9150)、[#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)

这些项目技术边界清晰、用户影响明确，建议纳入下一轮稳定性版本。

---

## 7. 用户反馈摘要

### 主要用户痛点

1. **长时间使用后聊天记录变得不可用或异常膨胀**  
   用户在升级 `2.3.1-beta.2` 后发现存储从 203 MB 增至约 6 GB，并遭遇移动端旧会话加载失败、随机游标 400 和聊天区空白。  
   相关链接：[Issue #9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)、[Issue #9060](https://github.com/agentscope-ai/QwenPaw/issues/9060)、[Issue #9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)

2. **配置变更不能稳定生效，用户被迫重启**  
   修改 provider、模型或通道配置后，旧配置仍可能残留，或优雅重载直接失败。对个人助手和长期运行实例而言，这是明显的运维成本。  
   相关链接：[Issue #8579](https://github.com/agentscope-ai/QwenPaw/issues/8579)、[Issue #9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)

3. **通道故障被放大为整轮对话失败**  
   QQ 断线后 worker 显示 ready 但实际不再收消息；通道投递失败会取消 agent turn；群聊 mention 模式下消息被静默丢弃。  
   相关链接：[Issue #8962](https://github.com/agentscope-ai/QwenPaw/issues/8962)、[Issue #9098](https://github.com/agentscope-ai/QwenPaw/issues/9098)、[Issue #9101](https://github.com/agentscope-ai/QwenPaw/issues/9101)

4. **富内容和长会话的前端体验不稳定**  
   用户报告会话切换冻结、工具卡片高度跳动、reasoning 折叠后页面跳离当前位置。对于日常高频使用场景，这些问题会显著破坏连续对话体验。  
   相关链接：[Issue #8288](https://github.com/agentscope-ai/QwenPaw/issues/8288)、[Issue #9063](https://github.com/agentscope-ai/QwenPaw/issues/9063)、[Issue #9169](https://github.com/agentscope-ai/QwenPaw/issues/9169)

5. **工具结果存在“看起来正常但内容不准确”的静默错误**  
   文件行数多算、截断后跳过半行，以及 Markdown 规范化改写代码，都属于用户不易立即察觉、但会影响 Agent 判断正确性的缺陷。  
   相关链接：[Issue #9150](https://github.com/agentscope-ai/QwenPaw/issues/9150)、[Issue #9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)、[Issue #9163](https://github.com/agentscope-ai/QwenPaw/issues/9163)

6. **路径与运行环境兼容性不足**  
   Windows 路径含 `#`、Windows 11 版本识别、QQ/飞书等国内通道兼容性反复出现，说明跨平台和国产消息通道仍是高频摩擦区。  
   相关链接：[Issue #8696](https://github.com/agentscope-ai/QwenPaw/issues/8696)、[Issue #9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)

### 满意与认可信号

- 多数高关注问题已有对应修复或明确 PR，且不少 Issue 在短时间内关闭，说明维护者对通道、附件、Provider 等用户反馈响应较快。  
- [#8962](https://github.com/agentscope-ai/QwenPaw/issues/8962) 明确限定了最小 QQ 修复范围，并将更完整的自愈机制留作上游建议，体现了对修复边界的谨慎态度。  
- [#8288](https://github.com/agentscope-ai/QwenPaw/issues/8288) 在进一步调查后主动修正根因判断，避免将复杂 UI 冻结简单归咎于数据规模，是较好的问题收敛方式。  
- [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963) 等 PR 已直接恢复关键通道能力，说明社区反馈能够较快转化为代码变更。

不过，当前反馈仍以“故障、回归、可靠性不足”为主，尚未形成明显的正向口碑样本；这通常说明项目正处于快速迭代后的稳定性收敛阶段。

---

## 8. 待处理积压

### 长期高关注但仍开放

1. **[#7850] Driver policy lost update**  
   链接：[Issue #7850](https://github.com/agentscope-ai/QwenPaw/issues/7850)  
   创建于 2026-09-18，今日评论数最高但仍未关闭；缺少明确修复 PR，属于长期积压中的高优先级一致性问题。

2. **[#9099] 通道配置优雅重载失败**  
   链接：[Issue #9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)  
   已有 [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)，但需尽快完成审查与验证，避免 Issue 长期开放而用户继续被迫重启。

3. **[#9156] 临时读取失败可能破坏历史**  
   链接：[Issue #9156](https://github.com/agentscope-ai/QwenPaw/issues/9156)  
   虽为新 Issue，但风险属于数据丢失级别，应优先安排修复。

4. **[#9169] reasoning 折叠后视口跳动**  
   链接：[Issue #9169](https://github.com/agentscope-ai/QwenPaw/issues/9169)  
   需明确与 [PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124) 的关系，并补充历史重载场景测试。

5. **[#9160] Windows 11 检测逻辑**  
   链接：[Issue #9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)  
   修复范围较小、收益明确，适合快速处理。

6. **[#9150] 和 [#9148] 文件工具读取语义**  
   链接：[Issue #9150](https://github.com/agentscope-ai/QwenPaw/issues/9150)、[Issue #9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)  
   两个问题均涉及工具结果准确性，且可能相互关联，建议合并评估并统一行结束与截断续读语义。

7. **[#9163] Markdown 强调规范化污染代码**  
   链接：[Issue #9163](https://github.com/agentscope-ai/QwenPaw/issues/9163)  
   建议补充引用块、嵌套围栏、代码字符串内标点等回归用例。

### PR 积压风险

- 今日共有 **37 条 PR 待合并**，其中多项为 XXL/XL 规模：  
  [PR #9159](https://github.com/agentscope-ai/QwenPaw/pull/9159)、[PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)、[PR #9124](https://github.com/agentscope-ai/QwenPaw/pull/9124)、[PR #9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)。
- 建议维护者优先审查影响核心数据完整性和通道可用性的 PR，并避免多个大型改动同时进入同一稳定分支。
- Creator 与 video memory 的一组小型修复 [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)、[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)、[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)、[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933) 边界清晰，可作为独立批次快速收敛。

---

## 今日结论

QwenPaw 今日最突出的特征是：**开发热度高、缺陷修复密集，但核心 Beta 稳定性和数据安全尚未完全收口**。聊天历史迁移、并发策略更新、通道热重载及长时间会话 UI 状态，是下一阶段最需要优先验证的四条主线。若 #9159、#9171 等关键 PR 能顺利合入，并同步解决 #9156、#7850、#9169 等未覆盖问题，项目健康度有望从当前的“中等偏积极”提升至“稳定可发布”。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：2026-12-09**  
**项目：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)  
**统计口径：** 过去 24 小时

---

## 1. 今日速览

- 过去 24 小时共有 **50 条 Issue 更新**，其中 **48 条仍开放或活跃、2 条关闭**；同时有 **50 条 PR 更新**，其中 **38 条待处理、12 条已合并或关闭**，开发吞吐较高。
- 项目于今日发布正式版 **v1.0.0 “The Olympus Release”**，并同步发布 canary 构建；正式版采用豁免完整测试的发布方式，虽然核心产品路径得到验证，但 CI 健康度仍需谨慎解读。
- 今日议题集中在 **Desktop 1.0 体验、Gateway 性能、Profile 生命周期、MCP 懒加载、依赖兼容性及流式输出稳定性**，反映项目正从功能扩张期进入“1.0 稳定化与架构收口”阶段。
- 讨论热度最高的是 canary CI 红灯 Issue（46 条评论），另有 Profile 生命周期、MCP `lazy: true`、Python 3.14 Pillow 冲突等高热问题，暴露发布质量、配置隔离和多 Profile 扩展性仍是主要风险。
- 综合判断：**项目活跃度很高，功能推进明显，但健康度为“中高、偏不稳定”**；1.0 已落地，不过 CI 红灯、依赖冲突和 Desktop 多连接场景问题说明发布后的收口工作尚未结束。

---

## 2. 版本发布

### v1.0.0 — The Olympus Release

- **发布日期：** 2026-12-09
- **Release：** [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)
- **定位：** Hermes Agent 首个正式大版本。

#### 发布重点

从今日合并和关闭的 PR 可以确认，1.0 前后的主要能力包括：

- Desktop 正式版及重新设计后的侧边栏、会话、Agent 页面。
- Gateway、WebApp、Profile 及多连接管理。
- MCP 连接管理扩展：普通 MCP Server 的安装、状态查看、禁用与移除。
- Awareness / Watch 能力，让 Hermes 按账户监听应用变化，并以日预算控制主动唤醒。
- 更细粒度的本机执行权限：可按 Agent 设置“在本机执行”，默认每次询问。
- Desktop Connections 页面统一接入 ChatGPT 等服务，并调整 Google 应用的展示优先级。
- Profile 克隆、登录凭据处理及删除状态识别得到加强。
- 配置解析开始统一为单一 `.env` 解析模块，降低不同 Profile 和启动路径间的行为差异。

#### 发布与兼容性注意事项

- Release Note 明确注明本次使用了 **waived test**，即豁免了完整的：
  - CI Pipeline
  - Python Tests
  - End-to-End Tests
- 因此，`v1.0.0` 发布成功并不代表全量自动化回归已通过；发布说明仅确认核心 Gemini e2e 路径及 Windows x64 原地更新路径经过验证。
- Canary 版本仍报告 **9 个红色 Job**，对应跟踪 Issue：[ #163973](https://github.com/NousResearch/hermes-agent/issues/163973)。
- 用户需特别留意 **Python 3.14 / Pillow 依赖冲突**：
  - Hermes Agent 与 browser-harness 的 Pillow 精确版本约束互斥；
  - 可能导致 `pip install -e .` 无法解析；
  - 见 [ #143313](https://github.com/NousResearch/hermes-agent/issues/143313) 和 [ #154656](https://github.com/NousResearch/hermes-agent/issues/154656)。
- Desktop 打包 Python 环境仍有清理 bundled `site-packages` 的报告，可能造成插件第三方依赖丢失：
  - [ #138689](https://github.com/NousResearch/hermes-agent/issues/138689)。

### canary.20261209T065445Z-v1.0.0

- **Release：** [canary.20261209T065445Z-v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261209T065445Z-v1.0.0)
- **性质：** v1.0.0 对应的 canary 构建。
- **状态：** 自动检查发现 9 个红色 Job，详情及每次重跑结果记录于 [ #163973](https://github.com/NousResearch/hermes-agent/issues/163973)。

> 综合来看，这是“功能面达到 1.0、稳定性面仍在收敛”的发布。不能将 v1.0.0 的可用性等同于测试体系已完全恢复。

---

## 3. 项目进展

今日共有 12 条 PR 已合并或关闭，其中较重要的进展如下。

### 3.1 Desktop 权限控制走向 Agent 级

- [PR #166673](https://github.com/NousResearch/hermes-agent/pull/166673) 将“在本机执行”从机器级全局开关改为 **Agent 级设置**，默认采用 **Ask every time**。
- **价值：** 降低远程 Agent、共享 Agent 意外访问本机的风险，适合多 Agent 和共享机器场景。
- **状态：** PR 已关闭，按数据应视为已合并或进入主线。

### 3.2 ChatGPT 进入 Desktop Connections

- [PR #166685](https://github.com/NousResearch/hermes-agent/pull/166685) 将 ChatGPT 接入 Desktop 的 Connections 页面，并复用现有 ChatGPT 登录流程；Google 应用被提升至更靠前的位置。
- **价值：** 统一模型与外部服务的入口，降低用户寻找连接配置的门槛。
- **状态：** PR 已关闭，按数据应视为已合并或进入主线。

### 3.3 Profile 生命周期与凭据语义修正

- [PR #166747](https://github.com/NousResearch/hermes-agent/pull/166747) 修复 Profile 克隆后的登录警告：克隆 Profile 实际保留的凭据与警告中描述的默认凭据并不总一致。
- [PR #166746](https://github.com/NousResearch/hermes-agent/pull/166746) 让 `profile show` 和 `profile alias` 正确识别“删除未完成”的 Profile，避免误报“不存在”。
- **价值：** Profile 创建、复制、删除、别名及认证交接是 1.0 后的核心基础设施，这批修正直接改善状态一致性和用户信任。
- **状态：** 两条 PR 仍开放，尚未确认合并。

### 3.4 MCP 管理能力扩展

- [PR #166735](https://github.com/NousResearch/hermes-agent/pull/166735) 扩展 `manage_connections`：
  - 安装普通 MCP Server；
  - 查看统一状态；
  - 禁用或移除；
  - 不强制依赖 Nous Portal；
  - 变更操作需要交互卡片或消息审批授权；
  - Cron 场景采取 fail-closed 策略；
  - 已连接工具通过 `tool_search` 加载。
- **价值：** 将 MCP 从单一配置项提升为完整连接管理对象，同时强化授权边界。
- **状态：** PR 仍开放。

### 3.5 Awareness / Watch 能力成形

- [PR #165747](https://github.com/NousResearch/hermes-agent/pull/165747) 引入账户监听、批量变更分流及日预算内主动唤醒 Agent。
- [PR #165938](https://github.com/NousResearch/hermes-agent/pull/165938) 在 Desktop Connections 页面增加每账户的 **“Let Hermes watch this”** 开关及 Awareness 面板。
- **价值：** 从“事件一来立即启动一次完整 Agent”转向“先聚合变更，再用一次辅助模型调用分诊”，有机会显著降低自动化成本。
- **状态：** 两条 PR 仍开放。

### 3.6 配置与 Gateway 稳定性修复进入评审

- [PR #166437](https://github.com/NousResearch/hermes-agent/pull/166437) 统一启动流程和路由 Profile 的 `.env` 解析，支持变量引用与 fallback 语义，降低不同入口解析结果不一致的风险。
- [PR #144701](https://github.com/NousResearch/hermes-agent/pull/144701) 将 `session.control.read` 从 WebSocket 串行队列中分离，避免控制读取被慢请求阻塞并错过客户端 30 秒超时。
- [PR #165081](https://github.com/NousResearch/hermes-agent/pull/165081) 改善 `browser_exec` 空 stdout 失败时的诊断信息，增加截图路径和脱敏日志。
- **状态：** 均仍开放。

### 3.7 定时任务准确性改善

- [PR #166741](https://github.com/NousResearch/hermes-agent/pull/166741) 修复 Cron 任务最多延迟一个 tick 的问题，改为在任务到期时刻触发。
- [PR #100946](https://github.com/NousResearch/hermes-agent/issues/100946) 对应的另一项修复方向，是避免 Cron fire-claim 竞争失败被错误记录为任务执行失败。
- **价值：** 对提醒、自动化和 SLA 型任务而言，触发时刻准确性属于生产可用性基础能力。

---

## 4. 社区热点

### 4.1 Canary 发布 CI 红灯：46 条评论

- [Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973)
- **热度：** 46 条评论，今日最活跃 Issue。
- **诉求：** 维护者需要快速确认 9 个失败 Job 是否属于环境性、已知上游问题或真实回归，并决定是否继续发布 canary。
- **分析：** 该 Issue 同时反映 1.0 发布节奏偏激进。对用户而言，canary 红灯会削弱版本可信度；对维护者而言，需要明确豁免测试与全量 CI 红灯之间的风险边界。

### 4.2 Profile 创建与生命周期长期跟踪：25 条评论

- [Issue #155595](https://github.com/NousResearch/hermes-agent/issues/155595)
- **热度：** 25 条评论。
- **诉求：** Profile 创建、Gateway ownership/recovery、共享凭据、模型继承、克隆安全、Honcho 清理、客户端反馈及残余工作需要统一收敛。
- **分析：** 这是一个跨层架构问题。多 Profile 场景涉及身份、调度、存储、凭据、Gateway 生命周期，任何一层未完成都会形成用户可见的不一致。近期多个 Profile 修复 PR 表明该议题正在从“调查”转入“逐项收口”。

### 4.3 MCP 懒加载实际上始终提前启动：13 条评论

- [Issue #127942](https://github.com/NousResearch/hermes-agent/issues/127942)
- **热度：** 13 条评论。
- **诉求：** `mcp_servers.<name>.lazy: true` 应在首次工具调用前不常驻 MCP 进程，但 SDK 默认 `ttlMs=0` 使缓存条目立即过期，导致 stdio Server 仍在每次启动时被拉起。
- **分析：** 这是配置承诺与运行行为不一致，既影响资源占用，也影响用户对隐私和启动速度的预期。当前未见直接对应的修复 PR。

### 4.4 Skills 提示词过度触发加载：11 条评论

- [Issue #102811](https://github.com/NousResearch/hermes-agent/issues/102811)
- **热度：** 11 条评论。
- **诉求：** `prompt_builder.py` 中的 Skills 指令要求“只要部分相关就必须加载”，造成不必要加载和上下文膨胀。
- **分析：** 该问题直接影响 Agent 行为质量、token 成本与上下文压缩频率，是比单纯 UI 问题更核心的 Agent 策略问题。现状更适合引入基于相关度、工具能力和成本的动态加载策略。

### 4.5 Python 3.14 Pillow 依赖冲突：11 条评论

- [Issue #143313](https://github.com/NousResearch/hermes-agent/issues/143313)
- **热度：** 11 条评论。
- **关联：** [Issue #154656](https://github.com/NousResearch/hermes-agent/issues/154656)
- **诉求：** 修复 Hermes Agent 与 browser-harness 在 Python 3.14 下对 Pillow 的互斥约束，保证 `pip install -e .` 和 `pip-audit` 可解析。
- **分析：** 这是安装链路阻断问题，影响开发者和高级用户，尤其在 Desktop 捆绑 Python 3.14 的背景下优先级应高于普通 P2 性能问题。

### 4.6 Desktop 重设计后的导航与项目目录问题

- [Issue #165241](https://github.com/NousResearch/hermes-agent/pull/165241) 指出 Agent 的 Memory、Instructions 页面缺少可靠返回入口。
- [Issue #166681](https://github.com/NousResearch/hermes-agent/issues/166681) 指出项目文件夹会挤占聊天列表，导致会话落到首屏之外。
- [Issue #166740](https://github.com/NousResearch/hermes-agent/issues/166740) 请求在聊天标签页显示 working / needs-input 状态。
- **分析：** 这些反馈共同指向 Desktop Portal 重设计尚未完成信息架构收口。短期不影响核心执行，但会明显影响 1.0 的专业感与多会话管理效率。

---

## 5. Bug 与稳定性

### P1 / 发布阻断级风险

当前数据未提供明确标记为 P1 的 Issue，但以下问题具有发布阻断或生产阻断特征：

#### 安装与依赖不可解析

- [Issue #143313](https://github.com/NousResearch/hermes-agent/issues/143313)
- [Issue #154656](https://github.com/NousResearch/hermes-agent/issues/154656)
- **影响：** Python 3.14 下 clean checkout 无法执行 `pip install -e .`；`pip-audit` 可能报 `ResolutionImpossible`。
- **已有 fix PR：** 未见直接修复 PR。
- **建议优先级：** 立即处理。

#### 打包 Python 依赖在 Desktop 启动后丢失

- [Issue #138689](https://github.com/NousResearch/hermes-agent/issues/138689)
- **影响：** Desktop 每次启动后可能清空 bundled `site-packages`，导致 yaml、spacy、numpy、onnxruntime 等预装包及插件第三方依赖消失。
- **已有 fix PR：** 未见直接修复 PR。
- **建议优先级：** 高。

---

### P2：核心功能、性能或稳定性问题

#### MCP `lazy: true` 不生效

- [Issue #127942](https://github.com/NousResearch/hermes-agent/issues/127942)
- **影响：** MCP Server 仍被提前启动，资源占用和启动时延高于配置预期。
- **已有 fix PR：** 未见直接修复 PR。

#### 多 Profile Gateway 空载高 CPU

- [Issue #156339](https://github.com/NousResearch/hermes-agent/issues/156339)
- **影响：** 12 个 Profile Home 时，Gateway 空载消耗约 **0.5–1.2 个 CPU core**；存在多个轮询器及 SQLite/文件系统工作。
- **已有 fix PR：** 未见直接对应 PR。

#### macOS Desktop 远程主连接仍启动本地 Gateway

- [Issue #151519](https://github.com/NousResearch/hermes-agent/issues/151519)
- **影响：** 已配置远程 primary 时，Desktop 每次启动仍执行 `hermes gateway ensure --json`，无法禁用本地 Gateway。
- **已有 fix PR：** 未见直接对应 PR。

#### Windows Desktop 每次拨号约 15 秒

- [Issue #161710](https://github.com/NousResearch/hermes-agent/issues/161710)
- **影响：** 即使 Gateway 已经 warm，`gateway ensure --json` 仍耗时约 **13.8–15.3 秒**，包含重复 venv currency 检查和 argparse 构建。
- **已有相关 PR：**
  - [PR #166676](https://github.com/NousResearch/hermes-agent/pull/166676) 修复 writable tool copy 的摘要不一致，但非直接性能根因。
- **直接 fix PR：** 未见。

#### Desktop 长会话切换首屏阻塞

- [Issue #127684](https://github.com/NousResearch/hermes-agent/issues/127684)
- **影响：** 切换到长会话后首屏渲染延迟数秒，且应用运行越久越明显，重启可恢复。
- **已有 fix PR：** 未见。

#### Kanban 跨 Profile 分配返回 403

- [Issue #146237](https://github.com/NousResearch/hermes-agent/issues/146237)
- **影响：** Desktop Kanban 无法把卡片分配给当前窗口之外的 Profile，报 `profile_scope_mismatch`。
- **已有 fix PR：** 未见。

#### 默认插件目录在每个 Profile 重复读取

- [Issue #163457](https://github.com/NousResearch/hermes-agent/issues/163457)
- **影响：** `default-plugins.settled` 仅匹配单一 Profile 的 catalog copy，其他 Profile 每次启动都会重新读取整个 catalog。
- **已有 fix PR：** 未见。

#### Cron 竞争失败被记为执行失败

- [Issue #100946](https://github.com/NousResearch/hermes-agent/issues/100946)
- **影响：** 未真正启动的任务可能被写入失败执行记录，污染调度历史。
- **已有相关 PR：**
  - [PR #166741](https://github.com/NousResearch/hermes-agent/pull/166741) 修复 Cron 触发延迟，但不是该记录错误的直接修复。

#### 后台压缩后下一轮再次同步压缩

- [Issue #161519](https://github.com/NousResearch/hermes-agent/issues/161519)
- **影响：** 产生重复压缩、额外延迟和 token 消耗。
- **已有 fix PR：** 未见。

#### 辅助流忽略 typed thinking block

- [Issue #166696](https://github.com/NousResearch/hermes-agent/issues/166696)
- **影响：** Mistral 辅助压缩摘要可能被 watchdog 判定“未产生输出”并终止。
- **已有 fix PR：** 未见直接修复。

#### Retry-After 深层字段未识别

- [Issue #166745](https://github.com/NousResearch/hermes-agent/issues/166745)
- **影响：** OpenAI-compatible / LiteLLM flex 结构中，429 的 `Retry-After` 位于 `error.provider_specific_fields.headers` 时会被忽略。
- **已有 fix PR：** 未见直接修复。

#### Slack 超时后可能重复发送

- [Issue #166639](https://github.com/NousResearch/hermes-agent/issues/166639)
- **影响：** `chat.postMessage` 超时返回空错误文本，双发送保护失效，随后 fallback 可能把回复再次作为纯文本发出。
- **已有 fix PR：** 未见直接修复。

#### 浏览器执行失败缺少诊断信息

- [Issue #165081 对应 PR](https://github.com/NousResearch/hermes-agent/pull/165081)
- **影响：** `browser_exec` 非零退出且 stdout 为空时，没有截图路径或有效错误上下文。
- **已有 fix PR：** **有**，[PR #165081](https://github.com/NousResearch/hermes-agent/pull/165081) 将补充截图路径和脱敏日志，但 PR 尚未合并。

---

### P3：体验、兼容性及局部稳定性问题

- [Issue #163026](https://github.com/NousResearch/hermes-agent/issues/163026)：Desktop 新侧边栏中，SSH Gateway Agent 显示内部 profile ID 和生成头像，而非显示名称与照片。
- [Issue #155718](https://github.com/NousResearch/hermes-agent/issues/155718)：Desktop clarify 选择卡在默认 90 秒后过期，用户稍作离开便无法选择。
- [Issue #166737](https://github.com/NousResearch/hermes-agent/issues/166737)：宽表 fallback 经 `Markdown()` 渲染后退化为单行，CLI/Gateway 表格可读性下降。
- [Issue #166578](https://github.com/NousResearch/hermes-agent/issues/166578)：本地与远程连接同时存在时，本地 main-profile 输入框错误显示远程 main-profile 标题。
- [Issue #166742](https://github.com/NousResearch/hermes-agent/issues/166742)：原生 Wayland 下 HUD 窗口失焦后 click-through 无法恢复。
- [Issue #166742 对应功能方向](https://github.com/NousResearch/hermes-agent/issues/166740)：聊天标签页缺少 working/needs-input 状态。
- [Issue #136880](https://github.com/NousResearch/hermes-agent/issues/136880)：宿主应用希望获得更强的执行策略、审批、沙箱和费用限制钩子。
- [Issue #73778](https://github.com/NousResearch/hermes-agent/issues/73778)：Desktop 拖拽会话到已有 Project 的功能请求已关闭，说明至少部分能力已完成交付。

---

## 6. 功能请求与路线图信号

### 6.1 MCP 完整管理生命周期

- 主请求：[PR #166735](https://github.com/NousResearch/hermes-agent/pull/166735)
- 配套缺陷：[Issue #127942](https://github.com/NousResearch/hermes-agent/issues/127942)
- **路线图判断：较高概率进入下一版本。**
- **理由：** 同一开发方向已形成完整 PR，覆盖安装、状态、禁用、删除、授权和工具搜索加载；且现有 `lazy: true` 缺陷说明 MCP 管理已成为 1.0 后的重点方向。
- **建议范围：** 除合并该 PR 外，同步修复 `ttlMs=0` 导致的 lazy 失效，避免管理面完成但运行语义仍不一致。

### 6.2 Awareness / 应用变化监听

- 主请求：[PR #165747](https://github.com/NousResearch/hermes-agent/pull/165747)
- Desktop 入口：[PR #165938](https://github.com/NousResearch/hermes-agent/pull/165938)
- **路线图判断：较高概率进入下一版本。**
- **理由：** 已有完整后端设计与 Desktop UI 两层实现，强调批量分诊和日预算，符合 Hermes 从聊天助手走向持续型个人 Agent 的战略。
- **观察点：** 应重点验证权限粒度、费用预算、误触发和跨账户数据隔离。

### 6.3 Profile 创建、克隆与生命周期统一

- 主跟踪：[Issue #155595](https://github.com/NousResearch/hermes-agent/issues/155595)
- 修复 PR：
  - [PR #166747](https://github.com/NousResearch/hermes-agent/pull/166747)
  - [PR #166746](https://github.com/NousResearch/hermes-agent/pull/166746)
  - [PR #166437](https://github.com/NousResearch/hermes-agent/pull/166437)
- **路线图判断：高概率持续推进，并成为后续小版本重点。**
- **理由：** Profile 已同时进入凭据、别名、删除、路由、配置解析和 Desktop 权限模型，呈现明显的统一治理阶段。

### 6.4 Desktop 会话活动状态

- 请求：[Issue #166740](https://github.com/NousResearch/hermes-agent/issues/166740)
- **路线图判断：中等概率进入近期版本。**
- **理由：** 请求明确、交互价值高，与 Desktop 新标签页设计直接相关，但目前尚无对应实现 PR。

### 6.5 Desktop 登录自启

- 请求：[Issue #166709](https://github.com/NousResearch/hermes-agent/issues/166709)
- **状态：** 已关闭。
- **判断：** 该请求可能已被 v1.0 的发布实现或其他未在数据中列出的 PR 吸收；仍应确认 Windows 实际是否注册登录项，避免“Issue 关闭但需求未满足”。

### 6.6 宿主应用控制 Hermes 的策略钩子

- 请求：[Issue #136880](https://github.com/NousResearch/hermes-agent/issues/136880)
- **路线图判断：中等概率，属于扩展性路线。**
- **诉求方向：** 将审批、沙箱、费用限制及工具策略进一步交给宿主应用，减少 Hermes 内部固定策略与外部企业安全策略的冲突。
- **风险：** 会扩大插件 API 表面，需明确兼容性和安全边界。

### 6.7 Skills 动态加载策略

- 请求：[Issue #102811](https://github.com/NousResearch/hermes-agent/issues/102811)
- **路线图判断：中高价值、但尚无实现 PR。**
- **理由：** 直接关联上下文成本、压缩频率和 Agent 决策质量，预计会与 Prompt Builder、Skills catalog 和工具搜索体系一起调整。

---

## 7. 用户反馈摘要

### 7.1 多 Profile 用户最关心“状态一致”，不只是“能创建”

- 在 Profile 生命周期跟踪、凭据克隆、删除未完成状态、跨 Profile Kanban 等问题中，用户反复遇到的是：
  - 命令显示结果和真实状态不一致；
  - Profile 克隆后的认证来源不透明；
  - 跨 Profile 操作被 scope 限制；
  - Gateway 在多 Profile 场景持续消耗资源。
- 典型反馈入口：
  - [Issue #155595](https://github.com/NousResearch/hermes-agent/issues/155595)
  - [Issue #156339](https://github.com/NousResearch/hermes-agent/issues/156339)
  - [Issue #146237](https://github.com/NousResearch/hermes-agent/issues/146237)
  - [PR #166746](https://github.com/NousResearch/hermes-agent/pull/166746)
  - [PR #166747](https://github.com/NousResearch/hermes-agent/pull/166747)

### 7.2 Desktop 1.0 的主要不满集中在信息架构和连接状态

用户并不主要抱怨 Agent 能力不足，而是抱怨：

- 远程与本地连接之间发生名称、标题、身份混淆；
- 项目目录挤掉会话列表；
- Memory / Instructions 页面缺少清晰的返回路径；
- 标签页不显示 Agent 是否仍在工作或等待输入；
- 远程 Gateway Agent 显示内部 ID 而非用户可读名称；
- macOS 远程 primary 场景仍启动本地 Gateway。

相关反馈：

- [Issue #166578](https://github.com/NousResearch/hermes-agent/issues/166578)
- [Issue #166681](https://github.com/NousResearch/hermes-agent/issues/166681)
- [Issue #165241](https://github.com/NousResearch/hermes-agent/issues/165241)
- [Issue #166740](https://github.com/NousResearch/hermes-agent/issues/166740)
- [Issue #163026](https://github.com/NousResearch/hermes-agent/issues/163026)
- [Issue #151519](https://github.com/NousResearch/hermes-agent/issues/151519)

### 7.3 用户对自动化的稳定性要求高于功能数量

Cron、Gateway、压缩、MCP 和 Slack 场景的共同反馈是：

- 任务必须准点执行；
- 未执行的任务不能被记为失败；
- 超时不能导致重复发送；
- lazy 配置必须真实减少常驻进程；
- 流式 thinking 内容不能被误判为无输出；
- 失败必须保留可诊断信息。

相关反馈：

- [PR #166741](https://github.com/NousResearch/hermes-agent/pull/166741)
- [Issue #100946](https://github.com/NousResearch/hermes-agent/issues/100946)
- [Issue #127942](https://github.com/NousResearch/hermes-agent/issues/127942)
- [Issue #166696](https://github.com/NousResearch/hermes-agent/issues/166696)
- [Issue #166639](https://github.com/NousResearch/hermes-agent/issues/166639)
- [PR #165081](https://github.com/NousResearch/hermes-agent/pull/165081)

### 7.4 安装体验是高级用户的主要负面反馈

- Python 3.14 下无法安装 editable package；
- Pillow 精确版本导致依赖解析失败；
- Desktop 启动后 bundled Python 包被清空；
- `hermes update` 在 Git fetch 阶段长时间无输出，用户无法判断是否卡死。

相关反馈：

- [Issue #143313](https://github.com/NousResearch/hermes-agent/issues/143313)
- [Issue #154656](https://github.com/NousResearch/hermes-agent/issues/154656)
- [Issue #138689](https://github.com/NousResearch/hermes-agent/issues/138689)
- [PR #166743](https://github.com/NousResearch/hermes-agent/pull/166743)

### 7.5 积极信号

- 正式版 v1.0.0 已发布，说明核心 Desktop、Gateway、Provider 和配置链路达到可交付阶段。
- MCP 管理、Awareness 和 Agent 级本机权限均有成体系实现，而非零散提案。
- Profile 生命周期问题已出现多个针对性修复，说明维护者正在响应真实用户场景，而非仅处理一般性重构。

---

## 8. 待处理积压

### 8.1 长期高热、仍开放的关键 Issue

#### MCP lazy 永不生效

- [Issue #127942](https://github.com/NousResearch/hermes-agent/issues/127942)
- **创建于：** 2026-09-29
- **评论数：** 13
- **积压风险：** 高。配置语义与实际运行行为长期不一致，已持续两个多月。

#### Skills 过度加载 RFC

- [Issue #102811](https://github.com/NousResearch/hermes-agent/issues/102811)
- **创建于：** 2026-09-04
- **评论数：** 11
- **积压风险：** 高。影响模型上下文成本、响应质量和压缩频率，却尚未形成明确实现路径。

#### Python 3.14 依赖冲突

- [Issue #143313](https://github.com/NousResearch/hermes-agent/issues/143313)
- **创建于：** 2026-10-23
- **评论数：** 11
- **积压风险：** 极高。属于安装阻断问题，且当前 Desktop 又使用 Python 3.14 打包环境。

#### Profile 生命周期总跟踪

- [Issue #155595](https://github.com/NousResearch/hermes-agent/issues/155595)
- **创建于：** 2026-11-14
- **评论数：** 25
- **积压风险：** 高。虽然近期已有多个局部修复，但整体问题仍处于 OPEN，需要明确剩余项、负责人和关闭标准。

#### Gateway 多 Profile 空载高 CPU

- [Issue #156339](https://github.com/NousResearch/hermes-agent/issues/156339)
- **创建于：** 2026-11-16
- **评论数：** 8
- **积压风险：** 高。直接影响长期运行和多 Profile 部署成本。

#### Desktop 长会话首屏卡顿

- [Issue #127684](https://github.com/NousResearch/hermes-agent/issues/127684)
- **创建于：** 2026-09-29
- **评论数：** 5
- **积压风险：** 中高。问题已持续两个多月，并随应用 uptime 恶化。

#### Desktop 打包依赖被清空

- [Issue #138689](https://github.com/NousResearch/hermes-agent/issues/138689)
- **创建于：** 2026-10-15
- **评论数：** 2
- **积压风险：** 极高。评论虽少，但潜在破坏面大，属于“低热度、高影响”。

### 8.2 长期开放的 PR

#### Gateway 控制读取脱离串行队列

- [PR #144701](https://github.com/NousResearch/hermes-agent/pull/144701)
- **创建于：** 2026-10-25
- **积压风险：** 高。涉及 WebApp 与 Gateway WebSocket 的响应时延，且连接超时直接影响用户操作。

#### 429 限流进入自动恢复阶梯

- [PR #147130](https://github.com/NousResearch/hermes-agent/pull/147130)
- **创建于：** 2026-10-31
- **关联 Issue：** [#140255](https://github.com/NousResearch/hermes-agent/issues/140255)
- **积压风险：** 中高。可改善 Provider 限流下的恢复能力，但需要确认与现有 retry/fallback 机制不会重复重试。

#### 浏览器失败诊断增强

- [PR #165081](https://github.com/NousResearch/hermes-agent/pull/165081)
- **创建于：** 2026-12-06
- **积压风险：** 中。功能边界清晰、价值明确，应加快评审以进入近期版本。

### 8.3 维护建议

1. **优先处理安装链路：** Pillow 冲突和 bundled `site-packages` 清空应优先于一般性能问题。
2. **恢复完整发布信号：** Canary 的 9 个红灯 Job 需要分类归因；v1.0 使用 waived test，发布健康度不能长期依赖人工豁免。
3. **为长期 Issue 建立关闭标准：** MCP lazy、Skills 加载、Profile 生命周期均应拆分为可验收子项。
4. **合并后立即进行 1.0 冒烟矩阵：** 重点覆盖本地/远程双连接、多 Profile、MCP lazy、Desktop 会话切换、Windows Gateway ensure 和 Python 3.14 clean install。
5. **避免 PR 数量掩盖收敛程度：** 当前 38 条待处理 PR、多个跨月未合并修复，说明维护者需要区分“主线功能扩张”和“1.0 稳定性债务”的优先级。

---

## 项目健康度结论

| 维度 | 评价 | 依据 |
|---|---|---|
| 开发活跃度 | **高** | 24 小时 50 条 Issue 更新、50 条 PR 更新，2 个版本发布 |
| 功能推进 | **高** | MCP 管理、Awareness、Agent 级权限、Profile 生命周期均有实质实现 |
| 发布成熟度 | **中等** | v1.0 已发布，但 canary 有 9 个红灯 Job，完整测试被豁免 |
| 稳定性 | **偏弱** | 安装冲突、Gateway CPU、Desktop 卡顿、流式与压缩问题仍突出 |
| 社区反馈质量 | **较高** | 高热 Issue 多有复现数据、性能数字、版本和调用路径 |
| 综合健康度 | **中高、偏不稳定** | 项目推进强劲，但 1.0 后仍需集中偿还稳定性与一致性债务 |

**总体判断：** Hermes Agent 已进入 1.0 后的快速演进阶段，Desktop、Gateway、MCP 和 Profile 生态都在快速成形。当前主要风险不是缺少功能，而是 **发布节奏快于稳定性收口**：测试信号被豁免、依赖解析存在阻断问题、多 Profile 和多连接场景暴露出状态一致性缺陷。未来一至两个版本的关键，不是继续扩展功能面，而是让这些能力在干净安装、真实 CI 和复杂部署组合下稳定、可预测。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报

**统计日期：2026-12-09**  
**数据范围：过去 24 小时 GitHub 更新**  
**仓库：** [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman)

---

## 1. 今日速览

过去 24 小时项目保持较高开发活跃度，共更新 **11 个 Pull Request**，全部处于待合并状态；同期没有 Issue 更新，也没有新版本发布。当前改动主要集中在工作流审查与版本一致性、桌面端 RPC 生命周期、路径与符号链接安全、安装器兼容性，以及频道回调和内存源状态管理。  
从变更结构看，项目今日侧重于**安全加固、稳定性修复和基础设施可靠性**，但尚未有 PR 被合并或关闭，因此这些改进尚未进入正式发布版本。综合来看，项目开发活跃度较高，但发布节奏平稳、Issue 社区反馈数据不足，整体健康度可评估为**良好但仍处于合并验证阶段**。

---

## 2. 版本发布

过去 24 小时**无新版本发布**，因此没有可报告的 Release 更新、破坏性变更或迁移事项。

需要注意：当前共有 11 个待合并 PR，其中部分 PR 会改变 dotenv 加载、流程审批及启用接口、路径处理和应用 RPC 行为。若后续合并并随新版本发布，可能需要重点检查升级兼容性。

---

## 3. 项目进展

### 3.1 工作流审查与审批一致性

- **[fix(flows): show in-place step changes in copilot workflow review](https://github.com/tinyhumansai/openhuman/pull/8831)**  
  工作流 Copilot 审查现在可以展示步骤原位修改前后的配置值，不再误报“没有节点变更”；画布上被修改的步骤会显示琥珀色标记，连线变化也会单独呈现。  
  **推进意义：** 提升工作流变更审查的可读性，减少配置调整被忽略的风险。

- **[fix(flows): bind approval and enable to the reviewed flow revision](https://github.com/tinyhumansai/openhuman/pull/8811)**  
  审批清单将返回工作流版本号，启用工作流及预授权接口支持 `expected_version`；如果工作流在审查后发生变更，将返回 `version_conflict`。  
  **推进意义：** 防止用户审批的版本与实际执行版本不一致，强化审批链路的正确性和安全性。

### 3.2 桌面端核心 RPC 与本地通信稳定性

- **[fix(app): hold the core RPC listener in the shell for the life of the app](https://github.com/tinyhumansai/openhuman/pull/8788)**  
  桌面 Shell 将自行持有核心 RPC 监听器，并贯穿应用整个生命周期；嵌入式服务器可复用该 Socket，从而避免重启时端口被过早释放或出现竞争。  
  **推进意义：** 改善应用重启、嵌入式服务器接管和核心服务生命周期管理。

- **[fix(app): keep core calls on loopback and harden deep-link socket handling](https://github.com/tinyhumansai/openhuman/pull/8827)**  
  桌面端访问本地核心时统一使用忽略系统代理且不跟随重定向的客户端；Linux 深链转发器改为非阻塞连接单实例 Socket，并增强 Socket 繁忙时的处理。  
  **推进意义：** 降低代理配置干扰、本地请求被重定向以及深链调用阻塞的风险。

### 3.3 路径、符号链接与存储安全

- **[fix(paths): keep download, export, index and box-source paths inside their root](https://github.com/tinyhumansai/openhuman/pull/8808)**  
  下载、制品导出、托管目录 `index.html` 和 Box 源路径统一增加根目录约束；遇到目标符号链接时改为替换链接，而不是沿链接写入外部位置。  
  **推进意义：** 降低路径穿越和通过符号链接写出根目录的安全风险。

- **[fix(security): give the module keyring the workspace's real path](https://github.com/tinyhumansai/openhuman/pull/8833)**  
  TinySecurity 加密文件密钥环使用解析符号链接后的真实工作区路径，避免 macOS `/var` 等目录别名或中间符号链接导致密钥环路径无法匹配。  
  **推进意义：** 修复特定工作区路径下加密文件密钥无法正确访问的问题。

### 3.4 安装器与跨平台兼容性

- **[fix(install): survive the GitHub API rate limit and 32-bit PowerShell on Windows](https://github.com/tinyhumansai/openhuman/pull/8835)**  
  当 GitHub `releases/latest` API 请求受限时，安装器改用下载路径中的 `latest.json` 获取版本；摘要还提及增强对 32 位 PowerShell 和 GitHub Token 环境的处理。  
  **推进意义：** 提升受限网络、API 配额不足和不同 Windows PowerShell 架构下的安装成功率。

### 3.5 频道、内存与配置基础设施

- **[fix(channels): share hosted relay callback runtimes per account](https://github.com/tinyhumansai/openhuman/pull/8802)**  
  同一账号托管 Relay 的多个 turn 共享一个 TinyChannels 回调运行时，每个 turn 注册独立作用域回调，并按 turn ID 路由；运行时资源已满时等待可用槽位。  
  **推进意义：** 减少重复运行时开销，同时避免并发资源耗尽。

- **[fix(memory): keep repository source clones in the memory state dir](https://github.com/tinyhumansai/openhuman/pull/8799)**  
  仓库、链接和 RSS 内存源改为以保留的 `<workspace>/memory` 状态目录为锚点；文件夹和文件源仍保留工作目录锚点，以维持原有相对路径语义。  
  **推进意义：** 让状态数据与工作目录分离，改善清理、迁移和生命周期管理。

- **[fix(core): load dotenv only from OPENHUMAN_DOTENV_PATH](https://github.com/tinyhumansai/openhuman/pull/8785)**  
  `openhuman-core` 仅从 `OPENHUMAN_DOTENV_PATH` 指定位置加载 dotenv，移除对当前工作目录 `.env` 的隐式读取，并同步更新 CLI、TUI、Embed、RPC Host 等宿主程序及文档。  
  **推进意义：** 配置来源更加明确，避免因启动目录不同而意外加载错误配置。**该变更可能具有配置迁移影响，合并发布后需检查现有部署是否依赖当前目录下的 `.env`。**

### 3.6 测试可靠性

- **[test(embed): turn the prompt screen off in the harness fixture](https://github.com/tinyhumansai/openhuman/pull/8834)**  
  `harness_embed` 测试夹具关闭 Prompt Screen，使测试测量重点回归 Harness 本身而非 TinySecurity，并为该测试配置更长的 nextest 超时。  
  **推进意义：** 降低跨组件干扰导致的测试不稳定，但暂未看到该 PR 在今日获得新的合并进展。

---

## 4. 社区热点

过去 24 小时没有 Issue 更新，所有 PR 的评论数和点赞数均未提供有效数值，因此无法基于真实互动量判断“最热门”讨论。

按技术影响范围与更新关注度，可优先关注以下 PR：

1. **[#8811：审批与启用绑定到被审查的工作流版本](https://github.com/tinyhumansai/openhuman/pull/8811)**  
   直接关系到自动化审批与实际执行之间的一致性，也是本批改动中潜在安全影响最高的项目之一。

2. **[#8808：限制下载、导出、索引和 Box 源路径范围](https://github.com/tinyhumansai/openhuman/pull/8808)**  
   涉及符号链接和目录边界安全，反映维护者对本地文件写入边界的集中治理。

3. **[#8788：桌面 Shell 持有核心 RPC 监听器](https://github.com/tinyhumansai/openhuman/pull/8788)**  
   影响应用启动、重启和嵌入式服务器接入，是桌面端稳定性的关键基础设施改动。

4. **[#8831：展示工作流步骤原位变更](https://github.com/tinyhumansai/openhuman/pull/8831)**  
   解决 Copilot 审查中配置变化不可见的问题，直接改善工作流编辑和审批体验。

这些排序反映的是**技术影响与审查优先级**，不代表 GitHub 社区实际评论或点赞排名。

---

## 5. Bug 与稳定性

过去 24 小时没有新开 Issue，但待合并 PR 暴露了多类潜在 Bug 和稳定性问题。

### 高严重度

- **工作流审批版本错配**  
  工作流在审批后被修改时，旧审批可能仍被用于启用或预授权。  
  **修复状态：** 已有 PR [#8811](https://github.com/tinyhumansai/openhuman/pull/8811)，目前未合并。

- **符号链接导致文件写出根目录**  
  下载、导出、索引和 Box 源处理可能沿符号链接写入目标目录之外。  
  **修复状态：** 已有 PR [#8808](https://github.com/tinyhumansai/openhuman/pull/8808)，目前未合并。

### 中严重度

- **应用重启期间核心 RPC 监听器提前释放或竞争**  
  可能造成核心连接短暂失效、端口冲突或嵌入式服务器启动失败。  
  **修复状态：** 已有 PR [#8788](https://github.com/tinyhumansai/openhuman/pull/8788)。

- **本地核心请求受到代理或重定向影响**  
  系统代理可能错误代理 Loopback 请求，Linux 深链 Socket 繁忙时还可能阻塞。  
  **修复状态：** 已有 PR [#8827](https://github.com/tinyhumansai/openhuman/pull/8827)。

- **托管 Relay 回调运行时资源耗尽**  
  同一账号的并发 turn 可能因运行时槽位不足而等待。  
  **修复状态：** 已有 PR [#8802](https://github.com/tinyhumansai/openhuman/pull/8802)。

- **特定符号链接工作区无法访问加密密钥环**  
  macOS `/var` 等路径别名可能导致 TinySecurity 密钥环路径不匹配。  
  **修复状态：** 已有 PR [#8833](https://github.com/tinyhumansai/openhuman/pull/8833)。

### 低至中严重度

- **GitHub API 限流导致安装失败**  
  `releases/latest` 不可用时可能无法确定安装版本。  
  **修复状态：** 已有 PR [#8835](https://github.com/tinyhumansai/openhuman/pull/8835)。

- **32 位 PowerShell 安装兼容性**  
  可能影响部分 Windows 用户的安装流程。  
  **修复状态：** 已有 PR [#8835](https://github.com/tinyhumansai/openhuman/pull/8835)。

- **Embed 测试夹具被 Prompt Screen 干扰**  
  测试可能测量到错误组件，或因超时而出现不稳定。  
  **修复状态：** 已有 PR [#8834](https://github.com/tinyhumansai/openhuman/pull/8834)。

- **工作流原位修改在审查界面不可见**  
  用户可能误以为提案未包含任何步骤变更。  
  **修复状态：** 已有 PR [#8831](https://github.com/tinyhumansai/openhuman/pull/8831)。

---

## 6. 功能请求与路线图信号

今日没有新开 Issue 或明确的功能请求，因此无法提取独立的用户需求。不过，从现有 PR 可以识别出以下路线图信号：

- **工作流可审阅性与版本治理**  
  [#8831](https://github.com/tinyhumansai/openhuman/pull/8831) 和 [#8811](https://github.com/tinyhumansai/openhuman/pull/8811) 表明项目正在强化工作流变更展示、审批快照和执行一致性。这类改进很可能成为下一版本的重要稳定性与安全性更新。

- **本地应用服务架构统一**  
  [#8788](https://github.com/tinyhumansai/openhuman/pull/8788) 和 [#8827](https://github.com/tinyhumansai/openhuman/pull/8827) 显示桌面端正在统一核心 RPC 的所有权、连接方式和安全边界，预计后续仍会围绕单实例、重启恢复和嵌入式部署继续完善。

- **文件系统边界防护**  
  [#8808](https://github.com/tinyhumansai/openhuman/pull/8808) 与 [#8833](https://github.com/tinyhumansai/openhuman/pull/8833) 表明安全团队或核心维护者正在系统性处理符号链接、真实路径与根目录约束。下一阶段可能扩展到更多下载、导入、导出及托管内容入口。

- **配置加载显式化**  
  [#8785](https://github.com/tinyhumansai/openhuman/pull/8785) 表明项目正减少隐式环境发现，转向显式配置路径。该方向可能继续影响 CLI、桌面端、测试和部署脚本。

由于缺少 Issue 讨论和 Release 计划，上述内容属于**基于代码变更推断的路线图信号**，不能视为已正式承诺的下一版本功能。

---

## 7. 用户反馈摘要

过去 24 小时：

- 新 Issue：**0**
- Issue 评论：**0**
- PR 评论数：未提供有效统计
- 点赞数：未提供有效统计

因此今日没有可提炼的真实用户评论、满意度评价或具体使用场景。可观察到的痛点主要来自修复目标，而非用户反馈：

- 工作流审批需要确保“审过的版本就是运行的版本”。
- 桌面端重启和本地核心连接需要更加稳定。
- 安装流程需要适应 API 限流及不同 Windows 环境。
- 托管 Relay 与内存源需要更清晰的资源生命周期和状态隔离。
- 路径与符号链接处理需要避免用户数据越界或无法访问。

---

## 8. 待处理积压

今日没有长期未响应的 Issue。由于所有 PR 均处于开放状态，以下重点事项仍需维护者推进：

- **[#8802：按账号共享托管 Relay 回调运行时](https://github.com/tinyhumansai/openhuman/pull/8802)**  
  创建于 2026-12-04，已开放约 5 天；涉及并发容量和 turn 级回调隔离，建议优先确认容量边界及测试覆盖。

- **[#8811：审批与启用绑定到工作流版本](https://github.com/tinyhumansai/openhuman/pull/8811)**  
  创建于 2026-12-04，涉及接口兼容性及版本冲突语义，建议尽快合并验证并准备升级说明。

- **[#8788：桌面端持有核心 RPC 监听器](https://github.com/tinyhumansai/openhuman/pull/8788)**  
  创建于 2026-12-02，已开放约 7 天；属于底层生命周期调整，建议重点回归启动、退出、重启和嵌入式服务器场景。

- **[#8799：将仓库内存源克隆迁移至 memory 状态目录](https://github.com/tinyhumansai/openhuman/pull/8799)**  
  创建于 2026-12-04，涉及已有工作区数据的路径迁移，建议确认旧数据兼容与迁移策略。

- **[#8785：仅从 `OPENHUMAN_DOTENV_PATH` 加载 dotenv](https://github.com/tinyhumansai/openhuman/pull/8785)**  
  创建于 2026-12-01，是本批最早的开放 PR，且可能影响现有部署方式；建议明确迁移文档并在宿主程序中统一验证。

- **[#8808：路径根目录约束与符号链接处理](https://github.com/tinyhumansai/openhuman/pull/8808)**  
  创建于 2026-12-04，涉及安全边界，建议在合并前覆盖下载、导出、托管索引及 Box 源的跨平台测试。

---

## 健康度结论

| 指标 | 今日数据 | 判断 |
|---|---:|---|
| 过去 24 小时 PR 更新 | 11 | 开发活跃度高 |
| 已合并/关闭 PR | 0 | 落地转化尚未发生 |
| 新开/活跃 Issue | 0 | 缺乏社区问题信号 |
| 新版本发布 | 0 | 发布节奏平稳 |
| 主要变更方向 | 安全、稳定性、基础设施 | 工程治理方向明确 |

**综合健康度：良好。** 项目今日提交密度较高，且多个 PR 直接处理安全边界、审批一致性和桌面端生命周期问题，说明核心维护工作仍在持续推进。但 11 个 PR 全部待合并、没有新版本发布，意味着改进尚未交付给用户；下一关键观察点是合并与测试结果，而不是 Issue 热度。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*