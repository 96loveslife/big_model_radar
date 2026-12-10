# OpenClaw 生态日报 2026-12-10

> Issues: 500 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-10 13:56 UTC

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

# OpenClaw 项目动态日报

**日期：2026-12-10**  
**统计窗口：过去 24 小时**  
**数据范围：500 条 Issues 更新、500 条 PR 更新、2 个版本发布**

> 说明：以下结论基于提供的 GitHub 更新摘要、标签、状态和发布说明。部分“已有 fix PR”只能根据开放 PR 的关联描述判断；“是否合入”以提供数据中的 PR 状态为准。

---

## 1. 今日速览

1. **项目保持极高活跃度**：过去 24 小时共记录 **1,000 条 Issue/PR 更新**，其中 Issues 活跃/新建 399、关闭 101，PR 待合并 341、合并或关闭 159；按数据口径，Issue 活跃占比约 **79.8%**，PR 待处理占比约 **68.2%**。
2. **发布节奏较快**：今日推出 `v2026.12.9-beta.2` 与 `v2026.12.7`，重点修复安装升级、Gateway 启动失败回滚等问题，但同日仍有大量 P0/P1 稳定性问题积压。
3. **当前主要风险集中在运行时可靠性**：Gateway 启动阻塞、`doctor` 长时间挂起、SQLite 会话锁死、内存增长及插件更新死锁，是社区最集中的诉求。
4. **控制台体验仍是活跃开发方向**：今日 PR 集中于 Sessions、Activity、模板、知识页及移动端布局改进；Security/Agent 权限边界相关改动也在增加。
5. **健康度判断：活跃度高、创新持续，但稳定性承压。** 发布与修复吞吐较强，然而 341 个待合并 PR、101 个关闭 Issue 以及多项无修复 PR 的高严重度缺陷，说明维护和收敛压力明显。

---

## 2. 版本发布

### [v2026.12.9-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.2)

#### 主要更新

- **Git 分支重装保留未推送提交**
  - 从 Git 分支重新安装时，不再轻易丢失尚未推送的本地提交。
  - 修复关联： [#216574](https://github.com/openclaw/openclaw/issues/216574)、[#216559](https://github.com/openclaw/openclaw/issues/216559)。

- **升级失败时恢复上一版本**
  - 当新 Gateway 无法启动时，包更新流程会回退到更新前的可用版本，降低“升级后服务不可用”的风险。
  - 修复关联： [#215144](https://github.com/openclaw/openclaw/issues/215144)。

- 发布说明还包含 **Backup** 相关更新，但所提供摘要未展示其完整细节。

#### 破坏性变更

- 提供的数据中**未明确列出新的破坏性 API 或配置变更**。
- 升级失败自动回滚属于运行时行为变化：升级流程可能不再是单向覆盖，而会保留或恢复旧版本。
- “Git 重装保留未推送提交”会改变原有重装语义，操作者在强制重置工作树前应先确认提交是否已推送或备份。

#### 迁移建议

1. 升级前确认 Git 工作树中所有未推送提交已备份。
2. Gateway 由 systemd、launchd 等托管时，验证升级失败能否自动恢复到旧进程和旧包。
3. 对长期运行实例，在升级后检查启动耗时、模型运行时发布以及插件加载状态。
4. 遇到启动阻塞时不要立即反复重装；结合当天的 [#160959](https://github.com/openclaw/openclaw/issues/160959)、[#162211](https://github.com/openclaw/openclaw/issues/162211) 等问题先定位具体阶段。

---

### [v2026.12.7](https://github.com/openclaw/openclaw/releases/tag/v2026.12.7)

- 本版本包含 **209 个提交、178 个 PR、50 位贡献者**，是一次规模较大的常规版本发布。
- 官方说明与 Changelog 采用双格式发布，便于从 Release Notes 或变更日志查看同一批内容。
- 当前提供的发布说明被截断，无法可靠列出逐项功能变更。

#### 迁移注意事项

- 常规版本跨度较大，建议升级前重点验证：
  - Gateway 启停与配置热重载；
  - 插件发现、安装及运行时发布；
  - Telegram、Teams 等消息通道的投递顺序；
  - SQLite 会话状态和长期任务恢复；
  - macOS App、Linux ARM64、Windows 休眠恢复场景。
- 在缺乏完整变更明细时，不建议在生产节点直接进行无验证的批量升级。

---

## 3. 项目进展

### 3.1 安装、升级与 Gateway 可靠性继续加固

- [PR #217664](https://github.com/openclaw/openclaw/pull/217664)  
  **修复 Linux Bun 重装后仍运行旧版本的问题。**  
  包更新虽然成功，但常驻 launcher 未切换到新安装版本，修复后可在 Linux/Bun 重装场景中确保服务实际运行已安装构建。

- [PR #210101](https://github.com/openclaw/openclaw/pull/210101)  
  **统一更新失败诊断产物。**  
  修复 `openclaw triage` 重复生成诊断文件、并给出两个不同修复命令路径的问题；现已关闭，方向明确且属于发布后修复质量提升。

- [PR #215444](https://github.com/openclaw/openclaw/pull/215444)  
  **修复 SSH skills 上传在 abort 时无法结束。**  
  通过 `stream.pipeline` 正确处理 tar 管道背压，解决大技能树上传中止时子进程不收敛的问题。关联 [#214996](https://github.com/openclaw/openclaw/issues/214996)。

- [PR #217676](https://github.com/openclaw/openclaw/pull/217676)  
  **增强 MCP OAuth 凭据的 issuer 校验。**  
  对未记录签发方的 MCP 登录要求重新认证，避免旧凭据被错误复用；该 PR 涉及安全边界，仍待维护者审查。

### 3.2 消息投递与会话状态修复

- [PR #217679](https://github.com/openclaw/openclaw/pull/217679)  
  **Teams 线程内无需重复 @机器人。**  
  修复用户在 channel thread 中继续回复时被静默丢弃的问题，改善连续对话体验。

- [PR #217654](https://github.com/openclaw/openclaw/pull/217654)  
  **隔离 cron 公告等待同一聊天中的回答发送完毕。**  
  防止定时报告插入用户问题与最终回答之间；当前等待作者反馈，消息排序风险较高。

- [PR #160046](https://github.com/openclaw/openclaw/pull/160046)  
  **失败任务不再遗留空 session。**  
  可见任务启动失败时清理空会话，并把删除操作放到 transcript lease 下，增强并发边界。

- [PR #216891](https://github.com/openclaw/openclaw/pull/216891)  
  **以 session source 而非 turn 形态判断 run authority。**  
  目标是允许承包者回复、子任务及其后续作业继续运行，而不要求 Gateway owner 每轮重新启动。该改动涉及权限和兼容性，等待作者处理。

### 3.3 控制台与移动端体验持续演进

- [PR #217670](https://github.com/openclaw/openclaw/pull/217670)：窄页面下保持 Sessions 工具栏对齐，修复侧栏或侧面板挤压后的换行问题。
- [PR #217547](https://github.com/openclaw/openclaw/pull/217547)：统一侧栏标题与列表布局，并强化“New session”主操作。
- [PR #217659](https://github.com/openclaw/openclaw/pull/217659)：在聊天 Activity 摘要中直接显示关键操作。
- [PR #217675](https://github.com/openclaw/openclaw/pull/217675)：重构首页和人员 Activity 页面，突出使用趋势。
- [PR #216772](https://github.com/openclaw/openclaw/pull/216772)：将 Projects 改为与 Sessions 类似的分组列表。
- [PR #217672](https://github.com/openclaw/openclaw/pull/217672)：长聊天首次打开时缩小历史页大小，优化移动端性能。
- [PR #217233](https://github.com/openclaw/openclaw/pull/217233)：修复 Knowledge 页标题断行和紧凑列表结构。
- [PR #217618](https://github.com/openclaw/openclaw/pull/217618)：解释 Workboard 中因 agent scope 被隐藏的卡片。
- [PR #217646](https://github.com/openclaw/openclaw/pull/217646)：重连需要重载历史时替换陈旧聊天行。

### 3.4 功能与体验增强

- [PR #217680](https://github.com/openclaw/openclaw/pull/217680)：允许 Google AI Ultra 计划用户在 Gemini 中使用网页搜索。
- [PR #217351](https://github.com/openclaw/openclaw/pull/217351)：在编辑器和 `/usage` 中展示 prompt cache 倒计时。
- [PR #215085](https://github.com/openclaw/openclaw/pull/215085)：允许仅在当前聊天中于 usage reset 时自动重试。
- [PR #217299](https://github.com/openclaw/openclaw/pull/217299)：让 C++ module interface 文件在 Diff 视图中正确高亮。

### 3.5 进展评价

- **功能面**：控制台、跨通道投递、OAuth、模型搜索、缓存可见性均有实质推进。
- **质量面**：升级回滚、任务清理、OAuth issuer 校验体现了对生产可靠性和安全性的加强。
- **收敛程度**：仍有 **341 个待合并 PR**，且部分关键修复涉及并发、权限和消息投递，测试与 review 成本较高。

---

## 4. 社区热点

### 4.1 评论最多的 Issues

| 排名 | Issue | 评论 | 核心诉求 |
|---|---|---:|---|
| 1 | [#160959：大型外部插件捕获阻塞 Gateway 数分钟](https://github.com/openclaw/openclaw/issues/160959) | 90 | 修复自 2026.9.6 引入的插件生成捕获回归，避免启动和模型运行时重新发布时事件循环长时间阻塞 |
| 2 | [#178359：macOS `doctor --fix --non-interactive` 15 分钟无输出](https://github.com/openclaw/openclaw/issues/178359) | 41 | 修复 Doctor 修复流程长期空闲、未进入 Agent DB 修复阶段的问题 |
| 3 | [#192547：受限 ARM64 主机 Gateway 启动内存过高](https://github.com/openclaw/openclaw/issues/192547) | 32 | 降低小内存主机启动峰值，避免首次模型响应前 OOM |
| 4 | [#143017：持久 session 多次重写 prompt 前缀](https://github.com/openclaw/openclaw/issues/143017) | 24 | 定位会话前缀持续变更导致的 21.3M cache-write tokens，控制缓存成本 |
| 5 | [#209164：Memory provenance 将 USER.md/MEMORY.md 整体移出上下文](https://github.com/openclaw/openclaw/issues/209164) | 22 | 隔离不可信变更，而不是删除用户既有记忆文件；需要产品与安全设计决策 |
| 6 | [#187900：Linux 上所有 Doctor 模式启动即挂起](https://github.com/openclaw/openclaw/issues/187900) | 22 | 修复 Doctor 全模式不可用，影响诊断和维护流程 |
| 7 | [#152981：Gateway 启动卡在 prepared model runtime publication](https://github.com/openclaw/openclaw/issues/152981) | 21 | 修复 workspace plugin 下最长约 17 分钟的启动超时和失败 |
| 8 | [#205456：无法重新信任 MEMORY.md/USER.md](https://github.com/openclaw/openclaw/issues/205456) | 21 | 提供可操作的恢复信任流程 |
| 9 | [#185111：大 session 上下文读取先扫描完整 transcript](https://github.com/openclaw/openclaw/issues/185111) | 19 | 避免每次读取耗时 19–25 秒，将限制应用前移 |
| 10 | [#181432：RSS 升至约 1.9GB 并出现 SQLite 超时](https://github.com/openclaw/openclaw/issues/181432) | 18 | 降低 ARM64 基础内存占用并缩短数据库事务锁持有 |

### 4.2 高关注度 PR

- [PR #217676：MCP OAuth 未记录 issuer 时要求重新登录](https://github.com/openclaw/openclaw/pull/217676)  
  关注点：OAuth 凭据复用安全性。属于 security-sensitive change，需要确认向后兼容和迁移体验。

- [PR #216891：从 session source 解析运行权限](https://github.com/openclaw/openclaw/pull/216891)  
  关注点：会影响承包者、子任务、定时作业的授权边界，同时被标记兼容性风险。

- [PR #217383：用随机 prompt 边界替代自动审查关键词正则](https://github.com/openclaw/openclaw/pull/217383)  
  关注点：修复 `git check-ignore`、`grep` 等普通开发命令被关键词误杀的问题，涉及 exec 安全策略。

- [PR #216970：移除运行时 `agents.default` 兼容逻辑](https://github.com/openclaw/openclaw/pull/216970)  
  关注点：磁盘配置早已拒绝 `agents.default`，但运行时仍静默合并。此次清理可能让旧配置暴露得更明确，需提供清晰升级提示。

- [PR #217654：cron announce 等待当前聊天回答发送完成](https://github.com/openclaw/openclaw/pull/217654)  
  关注点：改善消息顺序，但需要验证等待机制不会造成公告延迟或重复发送。

### 4.3 热点背后的共同诉求

社区讨论可归纳为四个方向：

1. **可恢复性优先**：升级失败自动回滚、任务失败清理、OAuth 凭据失效后重新认证，均体现用户希望系统“失败可恢复”，而不是静默留在坏状态。
2. **低资源自托管需求强**：ARM64、1 GiB 内存、Linux、Windows、macOS 多平台问题反复出现，小型 VPS 和桌面设备是重要用户群。
3. **可诊断性不足**：多个问题只有统一错误字符串，缺少 reason code、阶段信息或状态码，导致用户和维护者难以定位。
4. **记忆机制需要更细粒度信任**：用户并非拒绝 provenance 安全机制，而是反对“一次不可信写入导致整份 USER.md/MEMORY.md 被隔离”。

---

## 5. Bug 与稳定性

### P0 / 发布阻断级

#### 1. Gateway 启动与插件运行时阻塞

- [#160959：大型外部插件捕获阻塞 Gateway 数分钟](https://github.com/openclaw/openclaw/issues/160959)  
  - 标签包含 `P0`、crash-loop、regression。
  - 自 2026.9.6 起出现，启动及 prepared model runtime 重新发布时均可能阻塞事件循环。
  - **已有明确 fix PR：否。**
  - 同类问题：[#152981](https://github.com/openclaw/openclaw/issues/152981)、[#162211](https://github.com/openclaw/openclaw/issues/162211)。

- [#162211：启动阻塞 40–200 秒并触发重启循环](https://github.com/openclaw/openclaw/issues/162211)  
  - 健康监控将启动阻塞误判为断线，进一步形成重启循环。
  - **已有明确 fix PR：否。**

- [#152981：prepared model runtime publication 超时](https://github.com/openclaw/openclaw/issues/152981)  
  - workspace plugin 场景可卡住约 17 分钟并最终失败。
  - **已有明确 fix PR：否。**

#### 2. 会话状态锁死与消息丢失

- [#203134：SQLite session entry changed 后 session 持续卡死](https://github.com/openclaw/openclaw/issues/203134)  
  - 正常任务结束后仍 wedged，只有重启 Gateway 才能恢复。
  - 标签含 P0、message-loss、crash-loop。
  - **已有明确 fix PR：否。**

- [#138409：插件更新与 `gateway-active-work` drain 死锁](https://github.com/openclaw/openclaw/issues/138409)  
  - 插件更新期间等待活跃工作结束，而活跃工作又等待控制器会话，可能形成阻塞。
  - **已有明确 fix PR：否。**

#### 3. macOS App 启动失败

- [#214279：macOS App 启动后无菜单栏图标和窗口](https://github.com/openclaw/openclaw/issues/214279)  
  - 进程存活但没有 WindowServer 连接，启动会反复尝试自身 pending Gateway 更新。
  - 标签含 P0、ux-release-blocker。
  - **已有明确 fix PR：否。**

#### 4. Memory provenance 导致信任锁死

- [#209164：不可信写入会移除整个 USER.md/MEMORY.md](https://github.com/openclaw/openclaw/issues/209164)  
  - 同时影响 session-state 与 security。
  - **已有明确 fix PR：否。**
  - 相关：[#210881](https://github.com/openclaw/openclaw/issues/210881)、[#205456](https://github.com/openclaw/openclaw/issues/205456)、[#210736](https://github.com/openclaw/openclaw/pull/210736)。

### P1 / 严重稳定性与数据一致性

- [#187900：Linux 上 Doctor 所有模式启动挂起](https://github.com/openclaw/openclaw/issues/187900)  
  **明确 fix PR：否。**

- [#178359：macOS Doctor 修复模式 15 分钟无输出](https://github.com/openclaw/openclaw/issues/178359)  
  **明确 fix PR：否。**

- [#181432：ARM64 Gateway RSS 升至 1.9GB 并出现 SQLite 超时](https://github.com/openclaw/openclaw/issues/181432)  
  **明确 fix PR：否。**

- [#182369：Gateway RSS 约每小时增长 0.1GiB](https://github.com/openclaw/openclaw/issues/182369)  
  - 内部 `rss_threshold` 监控未触发。
  - **明确 fix PR：否。**

- [#159858：空闲 worker 长期保留约 650MB V8 heap](https://github.com/openclaw/openclaw/issues/159858)  
  - 提议允许空闲 worker 释放内存。
  - **已有明确 fix PR：否。**

- [#160060：Windows 休眠恢复后 Gateway 静默死亡](https://github.com/openclaw/openclaw/issues/160060)  
  - 无退出日志、无 WER dump，supervisor 不采取行动。
  - **明确 fix PR：否。**

- [#148789：模型 fallback 错把 session failure 归因于最后一个模型](https://github.com/openclaw/openclaw/issues/148789)  
  - provider outage 时所有候选均被误标记失败。
  - **明确 fix PR：否。**

- [#185111：大 session 上下文读取扫描完整 transcript](https://github.com/openclaw/openclaw/issues/185111)  
  **明确 fix PR：否。**

- [#211784：cold transcript selection 每轮耗时 5–130 秒](https://github.com/openclaw/openclaw/issues/211784)  
  - 瓶颈在 SQL/反序列化，并非锁等待。
  - **明确 fix PR：否。**

- [#183802：Agent SQLite transaction completion 停顿 35–61 秒](https://github.com/openclaw/openclaw/issues/183802)  
  **明确 fix PR：否。**

- [#213920：acpx native harness 触发 360 秒 watchdog 并破坏 fallback](https://github.com/openclaw/openclaw/issues/213920)  
  - 还涉及 transcript recorder 缺失与 ACP fallback 失效。
  - **明确 fix PR：否。**

- [#140085：Telegram `ask_user` 无法投递并无限挂起](https://github.com/openclaw/openclaw/issues/140085)  
  **明确 fix PR：否。**

### P2 / 重要但非立即阻断

- [#166526：幂等 Doctor 在大型状态上耗时约 473 秒](https://github.com/openclaw/openclaw/issues/166526)  
  超过 60 秒预算；**明确 fix PR：否。**

- [#181662：`npm update` 激活阶段令 Gateway 停止约 19 分钟](https://github.com/openclaw/openclaw/issues/181662)  
  **明确 fix PR：否。**  
  可关注 [PR #217664](https://github.com/openclaw/openclaw/pull/217664) 的 Linux/Bun 重装修复，但两者不是完全同一问题。

- [#163107：HEIC 转换失败后每次残留约 250–400MB RSS](https://github.com/openclaw/openclaw/issues/163107)  
  **明确 fix PR：否。**

- [#200781：Sessions 侧栏只显示 agent 标题、不显示 session 行](https://github.com/openclaw/openclaw/issues/200781)  
  **明确 fix PR：否。**

- [#144336：SIGUSR1 延迟配置重载重启在 shutdown 阶段失败](https://github.com/openclaw/openclaw/issues/144336)  
  **明确 fix PR：否。**

- [#141413：macOS App 对使用 SecretRef 的本地 Gateway 不发送 token](https://github.com/openclaw/openclaw/issues/141413)  
  **明确 fix PR：否。**

- [#84865：用户手动切换模型后无 fallback chain](https://github.com/openclaw/openclaw/issues/84865)  
  provider 故障时可能形成 session 死锁；**明确 fix PR：否。**

### 稳定性结论

- 今日最突出的结构性问题不是单个崩溃，而是**启动、更新、会话持久化、后台任务四个生命周期阶段相互耦合**。
- 多数高严重度 Issue 虽带有 `source-repro`，但仍标记 `no-new-fix-pr`，表明问题可复现并不等于已进入修复队列。
- 已合入或关闭的 PR 更多集中在 Web UI、安装脚本和局部行为修复；**核心 Gateway 内存、会话 SQLite、插件捕获路径仍缺乏明确修复 PR**。

---

## 6. 功能请求与路线图信号

### 6.1 较可能进入下一版本

#### 模型目录按角色或人员配置

- [#217189：Configure and preview model catalogs by role or person](https://github.com/openclaw/openclaw/issues/217189)  
  共享 Gateway 管理员希望在 Control UI 中直接查看和调整角色/人员的可选模型。
  **判断：较可能。** 同一 UI 领域已有多个小步 PR，且与近期组织、角色、Activity 改造方向一致。

#### 按 MCP server 配置是否污染当前 turn

- [#209747：为每个 MCP server 配置结果是否污染 turn](https://github.com/openclaw/openclaw/issues/209747)  
  允许操作者区分自建可信 MCP 与外部世界 MCP，避免正常使用也使 MEMORY.md/USER.md 被隔离。
  **判断：路线图信号明确，但需产品与安全决策。**  
  与 [#209164](https://github.com/openclaw/openclaw/issues/209164)、[#210901](https://github.com/openclaw/openclaw/issues/210901) 构成同一信任模型系列。

#### exec-approvals 支持 denylist

- [#6615：为 exec-approvals 增加 denylist](https://github.com/openclaw/openclaw/issues/6615)  
  用户希望“允许全部，但禁止少数危险命令”。
  **判断：需求成熟，但优先级受安全策略设计影响。**  
  可与 [PR #217383](https://github.com/openclaw/openclaw/pull/217383) 一同评估；后者在改善误杀率，而非直接实现 denylist。

#### MCP 环境变量和 headers 支持 SecretRef

- [#76493：允许 `mcp.servers[].env` 使用 SecretRef](https://github.com/openclaw/openclaw/issues/76493)  
  当前 schema 仅接受 string/number/boolean，与项目现有 SecretRef 体系不一致。
  **判断：较可能。** 这是清晰、安全导向的配置扩展，但需处理 schema 和兼容迁移。

#### Control UI 中的 prompt cache 可见性

- [#217351](https://github.com/openclaw/openclaw/pull/217351) 已提供实现草案。
  **判断：较可能。** 功能范围明确，能够直接改善成本理解和故障诊断。

### 6.2 有明确需求、但短期不确定

- [#137110：Telegram `sendDice` 原生骰子动作](https://github.com/openclaw/openclaw/issues/137110)  
  适合 Agent 获得 Telegram 原生动画骰子的实际点数；实现较局部，但属于非核心增强。

- [#143387：Android 通知 QoL](https://github.com/openclaw/openclaw/issues/143387)  
  包括 session-aware 通知、来源标签和跨设备抑制；提案明确，但贡献者已表示不再推进。

- [#187972：Codex native replay 的图片预算控制](https://github.com/openclaw/openclaw/issues/187972)  
  旨在避免图片型工具结果超过 33,554,432 字节 relay 限制；与模型兼容性相关，可能随 Codex/relay 适配进入维护版本。

### 6.3 路线图建议

结合今日信号，下一阶段优先级可归纳为：

1. **先建立“可信记忆的细粒度隔离模型”**，支持文件、段落或 turn 级恢复，而非整文件 quarantine。
2. **将 Gateway 启动路径改为异步或分阶段执行**，确保插件捕获和模型运行时发布不阻塞事件循环。
3. **补齐资源治理**：空闲 worker 回收、RSS 增长归因、ARM64 启动峰值、Doctor 时间预算。
4. **统一诊断事件模型**：为 session changed、fallback、Doctor 和升级失败增加 reason code、阶段和可恢复建议。
5. **继续强化 Control UI 的可观测性和成本可见性**，包括缓存倒计时、角色模型策略、Usage/Activity 视图。

---

## 7. 用户反馈摘要

### 7.1 真实使用场景

- **小型自托管 Gateway**
  - 用户在 ARM64、1 GiB 内存或约 16GB RAM 的桌面设备上长期运行。
  - 典型诉求是“长期驻留、内存稳定、升级不中断”。
  - 代表问题：[#192547](https://github.com/openclaw/openclaw/issues/192547)、[#181432](https://github.com/openclaw/openclaw/issues/181432)、[#159858](https://github.com/openclaw/openclaw/issues/159858)。

- **多 Agent 与家庭共享 Gateway**
  - 用户希望不同成员拥有不同模型目录，Agent、定时任务和子任务可按身份继续执行。
  - 代表问题：[#217189](https://github.com/openclaw/openclaw/issues/217189)、[#210901](https://github.com/openclaw/openclaw/issues/210901)、[PR #216891](https://github.com/openclaw/openclaw/pull/216891)。

- **长期 Telegram/WhatsApp 会话**
  - 用户遇到重复消息、线程消息丢失、`ask_user` 永不送达以及 session 锁死。
  - 代表问题：[#96242](https://github.com/openclaw/openclaw/issues/96242)、[#140085](https://github.com/openclaw/openclaw/issues/140085)、[PR #217679](https://github.com/openclaw/openclaw/pull/217679)。

- **插件和自定义 MCP 用户**
  - 用户依赖外部插件、自建 MCP、HTTP/SSE MCP 以及大型 workspace plugin。
  - 期望“自定义且可信的服务不应自动污染记忆”，同时插件安装不能阻塞 Gateway。
  - 代表问题：[#160959](https://github.com/openclaw/openclaw/issues/160959)、[#209747](https://github.com/openclaw/openclaw/issues/209747)。

### 7.2 主要不满意点

1. **失败后缺少明确恢复路径**
   - Doctor 卡住、session 无法解锁、文件无法重新信任、升级后服务未切换，用户往往只能重启或重装。
2. **性能成本缺少透明度**
   - 21.3M cache-write tokens、19–25 秒上下文读取、473 秒 Doctor、19 分钟更新停机均造成明显挫败。
3. **安全机制过于粗粒度**
   - 用户认可 provenance 的安全目标，但反感整份 USER.md/MEMORY.md 被隔离。
4. **插件和更新流程影响核心 Gateway**
   - 插件捕获、模型运行时发布、技能上传都可能成为主链路阻塞点。

### 7.3 积极信号

- 用户普遍愿意提供详细复现环境、版本、日志、SQLite 只读分析和生产抓包，数据质量较高。
- [#217654](https://github.com/openclaw/openclaw/pull/217654)、[#217679](https://github.com/openclaw/openclaw/pull/217679)、[#217618](https://github.com/openclaw/openclaw/pull/217618) 等提案直接针对用户可感知细节，表明社区参与正从报告问题转向提供修复。
- 今日 Web UI PR 数量较多，说明项目在核心稳定性之外仍有较强的产品迭代能力。

---

## 8. 待处理积压

### 8.1 长期存在且仍无明确修复 PR 的高严重度 Issue

- [#160959](https://github.com/openclaw/openclaw/issues/160959)：90 条评论，插件捕获导致 Gateway 长时间阻塞。
- [#178359](https://github.com/openclaw/openclaw/issues/178359)：41 条评论，Doctor 修复模式长时间空闲。
- [#192547](https://github.com/openclaw/openclaw/issues/192547)：32 条评论，ARM64 启动内存过高。
- [#143017](https://github.com/openclaw/openclaw/issues/143017)：24 条评论，session 前缀持续重写。
- [#187900](https://github.com/openclaw/openclaw/issues/187900)：22 条评论，Doctor 全模式挂起。
- [#152981](https://github.com/openclaw/openclaw/issues/152981)：21 条评论，prepared model runtime 启动超时。
- [#205456](https://github.com/openclaw/openclaw/issues/205456)：21 条评论，MEMORY.md/USER.md 无法恢复信任。
- [#181432](https://github.com/openclaw/openclaw/issues/181432)：18 条评论，1.9GB RSS 与 SQLite 超时。
- [#181662](https://github.com/openclaw/openclaw/issues/181662)：18 条评论，npm 更新导致长时间停机。
- [#203134](https://github.com/openclaw/openclaw/issues/203134)：8 条评论，session 生命周期锁死。
- [#211784](https://github.com/openclaw/openclaw/issues/211784)：8 条评论，cold transcript selection 高延迟。
- [#140085](https://github.com/openclaw/openclaw/issues/140085)：7 条评论，Telegram `ask_user` 挂起。

### 8.2 长期 open PR

- [PR #160046](https://github.com/openclaw/openclaw/pull/160046)：自 2026-09-28 起开放，处理可见任务启动失败后遗留空 session；已重基于当前 main，但仍未合并。
- [PR #215085](https://github.com/openclaw/openclaw/pull/215085)：usage reset 时在当前聊天重试，开放时间已跨多日。
- [PR #217460](https://github.com/openclaw/openclaw/pull/217460)：虽为当日新建且已关闭，但涉及 managed worktree 的 Git ownership 探测，应确认修复是否已进入其他 PR 或发布。

### 8.3 维护者关注建议

1. **建立 Gateway 启动阻塞统一看板**：将 #160959、#152981、#162211、#168955 等按阶段归并，避免分别修复、重复回归。
2. **优先处理“无 fix PR”的 P0/P1**：尤其是 session SQLite 锁死、Doctor 挂起和 Memory provenance 锁死。
3. **限制高风险 PR 并行堆积**：当前 341 个待合并 PR 中，涉及 exec 权限、OAuth、session authority 的变更需要串行安全审查。
4. **为 stale Issue 设自动复核机制**：多批 Issue 同时标记 `no-new-fix-pr`、`needs-maintainer-review`，说明 triage 标签没有转化为实际修复。
5. **完善阶段级指标与回归测试**：Doctor 时长、Gateway ready 时间、RSS 峰值、prompt cache 写入量、session transaction 延迟应进入 CI 或发布门禁。

---

## 总体健康度评估

| 维度 | 评价 | 依据 |
|---|---|---|
| 社区活跃度 | **很高** | 24 小时内 1,000 条 Issue/PR 更新，399 个活跃/新建 Issue |
| 发布能力 | **较强** | 今日 2 个版本；常规版含 209 commits、178 PR |
| 功能迭代 | **积极** | UI、模型管理、OAuth、消息通道、缓存可观测性均有推进 |
| 稳定性 | **承压** | Gateway、Doctor、SQLite、RSS、插件捕获问题持续集中出现 |
| 安全与权限 | **高关注** | MCP OAuth、SecretRef、provenance、exec approvals 均有活跃讨论和改动 |
| 维护收敛 | **压力较大** | 341 个待合并 PR，且多项 P0/P1 尚无明确 fix PR |
| 综合健康度 | **高活跃、中等稳定** | 创新与贡献活跃，但核心运行时可靠性尚未完全收敛 |

**日报结论：OpenClaw 在 2026-12-10 保持了极强的开发与社区活动，版本发布和多条修复 PR 显示项目仍在快速向前。但当前主要瓶颈已从“缺少功能”转向“核心运行时的启动、升级、会话状态和资源治理难以稳定收敛”。下一阶段最值得关注的不是单个新功能，而是 Gateway 生命周期、SQLite 状态机、Memory provenance 信任粒度和 PR 审查吞吐。**

---

## 横向生态对比

# 开源个人 AI 助手 / 自主智能体生态横向对比报告

**数据日期：2026-12-10**  
**比较项目：** OpenClaw、NanoBot、PicoClaw、IronClaw、LobsterAI、QwenPaw、Hermes Agent、OpenHuman  
**说明：** “Issues / PR 数”为过去 24 小时更新量；“健康度”为基于当日活动、缺陷暴露、修复落地与发布节奏的综合判断，并非项目官方评级。

---

## 1. 生态全景

过去 24 小时，八个项目合计约有 **112 条 Issue 更新、196 条 PR 更新和 6 个版本发布**，显示个人 AI 助手与自主智能体生态仍处于高并行开发阶段。竞争重点正从“是否具备聊天、工具调用和多 Agent 能力”转向**会话一致性、运行时可靠性、权限边界、跨平台兼容和可恢复性**。OpenClaw、Hermes Agent、QwenPaw 和 OpenHuman 构成第一活跃梯队，其中 OpenClaw 以 1,000 条 Issue/PR 更新保持最强社区吞吐，但稳定性与 341 条待合并 PR 的收敛压力也最突出。与此同时，NanoBot、IronClaw、PicoClaw 分别暴露出会话隔离、维护停滞和渠道兼容问题，说明当前生态的主要风险已不再是功能缺失，而是生命周期管理和生产可信度不足。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 核心状态 | 健康度 |
|---|---:|---:|---|---|---|
| **OpenClaw** | 约 500 | 约 500 | 2 个版本：`v2026.12.9-beta.2`、`v2026.12.7` | 社区规模与功能面领先；Gateway、SQLite、RSS、Doctor 等核心稳定性问题积压，341 个 PR 待合并 | **高活跃、中等稳定** |
| **Hermes Agent** | 50 | 50 | 2 个 v1.0.0 Canary | Worker、MCP、Skills、Gateway 均有重点修复；Desktop 新版出现会话消失、重复消息等回归 | **中高活跃，稳定性承压** |
| **QwenPaw** | 27 | 38 | 无主版本；Creator 2.1.0 准备中 | 热重载、流式工具调用、Windows、备份与技能安全同步推进；28 个 PR 待合并 | **中高活跃，集成压力较大** |
| **OpenHuman** | 1 | 50 | 无 | 安全、隐私、权限隔离和 hosted relay 生命周期投入密集；23 个 PR 待合并 | **开发健康度较高，发布偏慢** |
| **LobsterAI** | 2 | 10 | 无 | 定时任务、子代理状态、移动端权益等迭代活跃；暴露 recovery 锁死与近 8GB 内存暴涨 | **活跃但稳定性风险较高** |
| **NanoBot** | 2 | 9 | 无 | WebUI 迭代密集；v0.5.0 后跨房间上下文泄漏和兼容网关会话合并问题突出 | **较高活跃，隔离风险突出** |
| **PicoClaw** | 1 | 3 | 无 | WhatsApp Native 修复待合并；QQ 鉴权依赖回归关闭但修复证据不足；历史 PR 收敛较慢 | **中低活跃，可控但积压明显** |
| **IronClaw** | 2 | 1 | 无；最近公开版本为 2026-09-29 | 主分支约 91 天未提交、版本约 72 天未发布，已引发维护状态质疑 | **偏低，存在维护风险** |

### 活跃度分层

- **第一梯队：OpenClaw、Hermes Agent、QwenPaw、OpenHuman**  
  每日拥有数十至数百条更新，功能、架构与修复并行，但审查和发布成为瓶颈。
- **第二梯队：LobsterAI、NanoBot**  
  社区规模较小，但单日提交效率较高；当前主要风险集中于会话状态、内存和跨会话隔离。
- **第三梯队：PicoClaw、IronClaw**  
  更接近维护型或低活跃项目。PicoClaw 尚在修复渠道与收敛历史 PR；IronClaw 则已出现主线和发布停滞信号。

---

## 3. OpenClaw 在生态中的定位

### 生态规模领先

OpenClaw 当日约有 **1,000 条 Issue/PR 更新**，约为 Hermes Agent 的 10 倍、QwenPaw 的 15 倍，且 PR 待处理量达到 **341 个**。这表明其优势首先是社区吞吐、贡献者覆盖和功能迭代速度，其次才是单项技术成熟度。

### 优势

1. **产品覆盖面最完整**  
   同时覆盖多渠道消息、Sessions、Activity、Knowledge、Workboard、MCP、OAuth、模型管理、插件、移动端和自托管部署，接近“个人 Agent 操作系统”定位。

2. **多平台与低资源自托管能力突出**  
   Linux、macOS、Windows、ARM64、小内存 VPS、Bun/Node、systemd/launchd 等场景均有真实用户反馈，功能成熟度明显高于轻量项目。

3. **运行时和运维能力较完整**  
   已具备 Doctor、triage、备份、升级回滚、Git 重装保留、Gateway 生命周期管理等生产化能力。`v2026.12.9-beta.2` 的升级失败回滚尤其体现其从“能运行”向“可恢复”演进。

4. **生态扩展能力强**  
   MCP、插件、Skills、渠道和模型 provider 均有活跃开发，且安全边界正扩展到 OAuth issuer、exec approvals、Memory provenance。

### 技术路线差异

| 项目 | 核心路线 |
|---|---|
| **OpenClaw** | 多渠道、个人自托管、插件化 Gateway 与 Control UI，强调长期运行和多入口协同 |
| **Hermes Agent** | 桌面端优先、Gateway/Worker/插件目录驱动，强调 Coding Agent、PTY、ACP/MCP 和自动化执行 |
| **QwenPaw** | 企业化 Agent 基础设施，强调 Runtime/工具执行解耦、团队共享空间和可插拔会话存储 |
| **OpenHuman** | Rust Core 为中心，强调沙箱、隐私、授权、遥测和多 Agent 预算的严格边界 |
| **LobsterAI** | 桌面/移动端产品与 dsh 会话运行时结合，强调定时任务、远程子代理和跨端权益 |
| **NanoBot** | Python Gateway/Core + WebUI，偏轻量、多主题、多项目和个人工作流 |
| **PicoClaw** | 轻量多渠道接入，优先维护 QQ、WhatsApp 等外部通道兼容性 |
| **IronClaw** | Provider/模型配置导向的客户端，当前更接近低维护状态的基础项目 |

### 主要短板

OpenClaw 的规模也放大了系统耦合：插件捕获、模型运行时发布、会话持久化、更新流程和后台任务彼此影响。其核心问题——**Gateway 启动阻塞、SQLite session 锁死、RSS 持续增长、Doctor 挂起**——尚未普遍出现明确 fix PR。相较之下，Hermes Agent 和 QwenPaw 的问题更集中、边界更易描述；OpenHuman 则将投入重点放在安全边界上。

---

## 4. 共同关注的技术方向

### 4.1 会话隔离与状态可信度

- **NanoBot**：v0.5.0 后跨房间、频道和聊天上下文泄漏；OpenAI 兼容网关未按 conversation 生成 `x-session-affinity`。
- **OpenClaw**：持久 session 卡死、session failure 被错误归因、任务失败后遗留空 session。
- **Hermes Agent**：会话从 Projects/Home 消失、排队消息不渲染、旧回复重复乱序。
- **LobsterAI**：pending recovery 永久锁死整个会话。
- **OpenHuman**：重新登录清空账户聊天记录。
- **QwenPaw**：频道投递失败后同会话后续请求丢失。

**共同诉求：** 会话必须是稳定、唯一、可恢复的事实来源，不能串话、消失、重复或被异常 recovery 永久锁住。

### 4.2 Runtime 生命周期与资源治理

- **OpenClaw**：Gateway 启动阻塞、RSS 每小时增长、ARM64 启动峰值高、Doctor 超时。
- **Hermes Agent**：Worker 会话字段无法持久化，Desktop 冷启动阻塞，Gateway 串行队列导致控制读取超时。
- **LobsterAI**：主进程 10 分钟内从约 239MB 涨至 6.9GB，并伴随 mux 断连和 turn 中断。
- **QwenPaw**：流式空闲超时、本地模型 OOM 误分类、steer 与工具调用共享预算。

**共同诉求：** 建立启动、更新、恢复、后台任务和退出阶段的超时、状态机、资源上限与可观测性，避免某一子系统拖垮整个 Gateway。

### 4.3 安全与权限边界精细化

- **OpenClaw**：MCP OAuth issuer 校验、exec approvals denylist、Memory provenance 细粒度隔离。
- **QwenPaw**：Shell 审批、技能扫描 fail-open、不可见字符与远程 payload 绕过。
- **Hermes Agent**：Skills 目录误安装、插件目录版本约束、ACP MCP 作用域。
- **OpenHuman**：沙箱禁止创建 shell cron、移除工具时撤销授权、session 凭据绑定后端、flow/agent/memory 隔离。
- **LobsterAI**：skills 路径包含判断错误，修复 PR #3365 待合并。

**共同诉求：** 权限控制必须覆盖持久化、异步任务、子 Agent、插件、文件路径和 Provider 请求等间接通道，不能只在即时调用点校验。

### 4.4 可观测性与可恢复性

- **OpenClaw**：缺少 reason code、阶段信息和恢复建议；准备统一诊断事件。
- **Hermes Agent**：实际模型、错误字段和工具完成结果需要更透明。
- **QwenPaw**：模型 fallback 增加 `model_used` 等元数据。
- **OpenHuman**：OTLP 部分失败不能被误判成功；hosted relay 关闭状态必须可观测。
- **LobsterAI**：recovery 状态需要 deadline、阶段和失败原因。

**共同诉求：** 不仅要知道“成功/失败”，还要知道使用了哪个模型、卡在哪个阶段、是否可以恢复以及应由用户采取什么动作。

### 4.5 跨平台与渠道兼容性

- **OpenClaw**：Linux、macOS、Windows、ARM64、Telegram/Teams。
- **Hermes Agent**：macOS bundle identity、Windows 休眠恢复、Desktop/WebApp/Telegram 一致性。
- **QwenPaw**：Windows 路径、中文日期、Markdown 表格和 CI。
- **LobsterAI**：macOS/Windows 桌面端和移动端。
- **PicoClaw**：QQ、WhatsApp Native 客户端协议和鉴权依赖。
- **NanoBot**：第三方 OpenAI-compatible 网关会话亲和性。

**共同诉求：** 第三方渠道和兼容网关变化常通过依赖升级或协议变化破坏兼容性，项目需要兼容性矩阵、版本门禁和渠道级回归测试。

### 4.6 WebUI 从“展示”转向“工作流管理”

OpenClaw、NanoBot、Hermes Agent 和 LobsterAI 都在强化 Activity、推理轨迹、项目分组、长任务导航、权限面板、移动端权益和缓存可见性。UI 的竞争点已从聊天界面转向**多任务、多项目、多设备和多渠道状态管理**。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | QwenPaw | OpenHuman | LobsterAI | NanoBot | PicoClaw | IronClaw |
|---|---|---|---|---|---|---|---|---|
| **核心用户** | 多设备、跨渠道自托管用户 | 桌面端 Coding Agent 与自动化用户 | 企业团队、Runtime 平台用户 | 重视隐私与沙箱的高级用户 | 桌面/移动端日常与远程子代理用户 | 个人开发者、多项目 WebUI 用户 | 轻量消息渠道机器人用户 | MiniMax/兼容 Provider 基础用户 |
| **主要优势** | 生态规模、渠道广、运维能力完整 | 桌面端、Worker、PTY、插件目录 | 企业架构扩展、可插拔存储 | 权限、隐私、身份隔离严谨 | 跨端产品体验、定时任务与子代理 | 轻量快速、WebUI 信息架构 | 多渠道接入简单 | 模型配置与 Provider 适配 |
| **主要短板** | 核心运行时耦合、审查积压 | Desktop 回归面大 | PR 与高影响缺陷积压 | 发布慢、跨领域重构风险 | recovery、内存和连接稳定性 | 跨会话隔离 | 活跃度低、历史 PR 长期挂起 | 主线与发布长期停滞 |
| **架构取向** | 多渠道 Gateway + 插件化运行时 | Desktop/Gateway/Worker + 插件生态 | Runtime/Hub Runtime/团队空间 | Rust Core + 严格策略层 | dsh + 桌面/移动产品 | Python Gateway + WebUI | 轻量渠道集成 | Provider 型客户端 |
| **当前阶段** | 大规模功能扩张与稳定性收敛 | v1.0.0 后桌面端回归治理 | 企业架构与核心稳定性并行 | 安全边界强化 | 产品迭代与运行时修复 | WebUI 打磨、隔离修复 | 渠道维护与历史收敛 | 低维护状态确认 |

### 关键分水岭

- **OpenClaw** 的核心竞争壁垒是生态规模和多入口自托管，而非单一模型调用性能。
- **Hermes Agent** 更像面向开发者和本地自动化的 **Agent 工作台**。
- **QwenPaw** 正在向 **企业 Agent 基础设施** 演进，远程 Runtime 与团队共享空间是其差异化方向。
- **OpenHuman** 的竞争力来自 **安全与隐私一致性**，适合对沙箱、凭据和子 Agent 边界敏感的用户。
- **NanoBot、PicoClaw、IronClaw** 更轻量，分别围绕 WebUI 工作流、消息渠道和 Provider 配置展开，优势是简单，但抗风险和维护能力较弱。

---

## 6. 社区热度与成熟度

### 6.1 按活动与影响范围分层

**A 层：高吞吐、跨平台、生产用户规模大**

- **OpenClaw**：1,000 条更新、2 个版本、341 个待合并 PR；社区热度最高。
- **Hermes Agent**：50 Issues + 50 PR、2 个 Canary；插件、Desktop 和 Worker 讨论密集。
- **QwenPaw**：27 Issues + 38 PR；企业 Runtime、工具安全和 Windows 兼容形成多条路线。
- **OpenHuman**：50 个 PR 更新，安全与架构主题高度集中。

**B 层：产品迭代活跃，但核心缺陷集中**

- **LobsterAI**：PR 处理率高，内存和 recovery 问题说明运行时尚未稳定。
- **NanoBot**：WebUI 产出密集，会话隔离是当前最大信任风险。

**C 层：维护型或低活跃状态**

- **PicoClaw**：仍有渠道修复，但讨论和提交频率较低。
- **IronClaw**：主分支和发布停滞，已经影响贡献者信心。

### 6.2 快速迭代阶段

- **OpenClaw、Hermes Agent、QwenPaw、OpenHuman** 属于高强度快速迭代阶段。
- **LobsterAI** 也处于功能扩张与可靠性修复并行阶段。
- **NanoBot** 正处于 WebUI 快速打磨期。

这些项目的共同特征是：大量 PR 已产出，但 Release、集成验证和回归门禁相对滞后。

### 6.3 质量巩固阶段

严格说，本组项目中尚无项目完全进入稳定成熟阶段，但以下项目已开始表现出收敛信号：

- **PicoClaw** 正在关闭和整理历史 PR，属于渠道兼容性维护与质量巩固。
- **IronClaw** 更需要从“功能开发”转入“维护状态确认、版本恢复与安全更新”。
- **OpenClaw、Hermes Agent、QwenPaw** 正从快速迭代转向关键链路收敛，但尚未完成。
- **OpenHuman** 已明显进入安全边界与架构质量巩固阶段，不过发布节奏落后于合并速度。

### 6.4 社区成熟度的重要分化

社区活跃度不等于成熟度：

- **OpenClaw** 的 issue 数量巨大，但也形成严重维护负担；341 个待合并 PR 和多项无 fix PR 的 P0/P1 是其当前最大风险。
- **Hermes Agent、QwenPaw** 的反馈质量较好，复现步骤、提交哈希和测量数据较完整。
- **NanoBot、PicoClaw、IronClaw** 的用户反馈样本较少，容易出现“问题被关闭，但修复状态不透明”。
- 因此，对项目成熟度的判断应优先看**修复是否合入、是否进入 Release、是否有回归测试**，而不应只看评论或 PR 数量。

---

## 7. 值得关注的趋势信号

### 7.1 Agent 产品的核心竞争力正在转向“状态可信度”

用户越来越敏感的不是“模型能不能回答”，而是：

- 消息是否真的发送；
- 会话是否仍可见；
- 工具是否真的执行；
- fallback 使用了哪个模型；
- 后台任务是否真的完成；
- 重启后状态能否恢复。

这使幂等键、事件序列、状态机、可观测性和持久化逐渐成为 Agent 平台的核心工程，而非后台基础设施细节。

### 7.2 安全策略从“拒绝调用”转向“全链路策略治理”

安全能力正在从单点命令审批扩展到：

- cron/schedule 间接执行；
- 子 Agent 工具结果；
- MCP 临时与 profile 作用域；
- 插件安装及目录约束；
- 符号链接与路径穿越；
- session credential 后端绑定；
- 模型调用预算和递归 sub-agent。

未来成熟的 Agent 框架应采用统一策略层，而不是在各个调用入口重复实现检查。

### 7.3 “小模型能力差距”正在被 Agent 工程能力部分抵消

多个项目都在增加模型发现、fallback 元数据、BYOK 模型目录、1M 上下文能力和厂商适配。这说明差异化竞争越来越取决于：

- 路由是否透明；
- 失败是否可恢复；
- 是否支持不同 Provider；
- 是否能准确管理上下文和缓存成本；
- 是否允许用户自带密钥与模型。

模型本身仍重要，但 Agent 框架正在成为模型之上的可靠性与治理层。

### 7.4 本地优先与隐私模式将成为基础产品承诺

OpenHuman 的 local-only、analytics、session origin 绑定，OpenClaw 的 Memory provenance，以及 Hermes/QwenPaw 的审批和扫描机制，共同表明：

- “支持 BYOK”已不足以构成隐私优势；
- 用户期待明确的数据边界、凭据边界和可验证设置；
- 遥测、embedding、记忆文件、工具结果和插件内容都将成为隐私评审对象。

### 7.5 Canary 和增量发布增多，但发布门禁必须跟上

OpenClaw 一天发布两个版本，Hermes Agent 一天发布两个 Canary，说明交付速度显著提高。风险在于：

- 大版本变更集未充分验证；
- 会话迁移和状态恢复问题滞后暴露；
- 待合并 PR 持续扩大；
- 用户仍停留在旧版本，无法及时获得修复。

成熟度提升的关键不只是“发得更频繁”，而是建立**会话迁移、Worker 持久化、MCP 连接、工具调用、OAuth 恢复、路径隔离和内存峰值**等专项发布门禁。

### 7.6 低资源自托管仍是重要但尚未解决的市场

OpenClaw 的 ARM64、1 GiB 内存、Doctor、RSS 问题，以及 PicoClaw、IronClaw 的轻量化取向，说明大量用户仍需要：

- VPS 或桌面设备长期托管；
- 低 CPU/内存运行；
- 多平台稳定；
- 可离线或 BYOK；
- 可自行控制数据与升级节奏。

但当前生态尚未有一项核心运行时达到长期“低资源、强隔离、可恢复”的成熟标准。

---

## 结论与决策建议

生态总体处于**高活跃、强扩张、稳定性尚未收敛**的阶段。OpenClaw 在社区规模、渠道覆盖和运维能力上保持明显领先，是最适合作为通用个人 Agent 平台观察的对象；Hermes Agent 更适合关注桌面自动化和 Coding Agent；QwenPaw 值得跟踪企业 Runtime 架构；OpenHuman 的安全与隐私设计值得借鉴。

若从技术决策角度选择重点，建议按以下顺序投入：

1. **优先解决会话一致性和状态机**：会话锁死、消息丢失、重复、跨会话泄漏是当前最普遍的信任危机。
2. **建立统一可观测性模型**：实际模型、阶段、错误码、恢复建议和资源状态应成为标准事件字段。
3. **将权限控制覆盖到异步与间接路径**：cron、sub-agent、MCP scope、插件、凭据和文件路径缺一不可。
4. **把低资源、恢复能力和升级回滚纳入发布门禁**，而不只作为普通 Issue。
5. **控制 PR 并行度**：OpenClaw、QwenPaw、Hermes Agent、OpenHuman 均已出现“开发吞吐高于审查和集成能力”的迹象。

**综合判断：** 生态创新速度依然很强，但下一阶段的决定性因素将是能否把高功能密度转化为可信、可审计、可长期托管的 Agent 运行时。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**日期：2026-12-10**  
**数据范围：过去 24 小时**  
**总体判断：开发活跃度较高，但会话隔离与网关兼容性风险需要优先处理。**

---

## 1. 今日速览

过去 24 小时，NanoBot 共更新 **2 个 Issues** 和 **9 个 Pull Requests**，其中 **4 个 PR 仍待合并、5 个已关闭或合并**，暂无新版本发布。

今日开发重点集中在 **WebUI 体验优化、渠道路由重构、推理轨迹展示和 MCP OAuth 稳定性**。项目整体保持较高迭代速度，代码清理与界面功能开发并行推进。

不过，社区反馈暴露了两个值得重点关注的稳定性问题：升级至 **v0.5.0** 后可能发生跨房间、跨频道的上下文泄漏，以及 OpenAI 兼容网关下的会话请求可能被合并到同一会话。两项目前均有明确问题记录，但数据中尚未显示对应修复 PR 已合并或关闭。

---

## 2. 版本发布

过去 24 小时**无新版本发布**。

当前社区仍有关于从 **v0.4.2 升级至 v0.5.0** 后出现上下文泄漏的反馈，因此 v0.5.0 相关回归问题值得在下一补丁版本中优先验证：

- [#7084 Significant context leaking between rooms/channels/chats since v0.5.0](https://github.com/HKUDS/nanobot/issues/7084)
- [#7107 Use per-conversation `x-session-affinity` for OpenAI-compatible gateways](https://github.com/HKUDS/nanobot/issues/7107)

---

## 3. 项目进展

### 3.1 已关闭的重要 PR

以下 5 个 PR 已合并或关闭，主要推进了 WebUI 的信息架构、推理过程可视化、布局一致性及微交互体验：

1. **Reasoning Shell 改造成 Git-History Trajectory**  
   将原本盒装式的活动列表重构为无边框的 Git 历史式轨迹，并结合 Python Gateway 提供的并行批次真实数据，统一折叠态实时预览和完整轨迹展示。  
   PR：[ #7102 feat(webui): redesign Reasoning Shell as Git-History Trajectory](https://github.com/HKUDS/nanobot/pull/7102)

2. **区分独立主题与项目文件夹**  
   在“按项目分组”模式下，将独立主题从项目文件夹中分离展示，使用对话气泡等视觉元素标识，并保留主题标题、用户提及及活动状态。  
   PR：[#7109 feat(webui): distinguish standalone topics from project folders](https://github.com/HKUDS/nanobot/pull/7109)

3. **引入 Motion primitives 与空间编排增强微交互**  
   优化配对码输入等界面的动效与空间反馈，提升多设备、桌面端和移动端操作的一致性与流畅度。  
   PR：[#7108 feat(webui): elevate micro-interactions with Motion primitives and spatial choreography](https://github.com/HKUDS/nanobot/pull/7108)

4. **修复 Reasoning Shell 宽度与输入列不对齐**  
   移除旧的 `max-w-[45rem]` 宽度限制及文件提交栏容器限制，使推理区域和文件活动与线程消息列统一对齐。  
   PR：[#7114 fix(webui): align Reasoning Shell width with thread composer column](https://github.com/HKUDS/nanobot/pull/7114)

5. **支持在 Active topics 中固定主题**  
   新增主题固定能力，使跨天持续任务可突破“最近查看 8 小时”和“最近活跃 30 分钟”的 TTL，在网关重启及多设备切换后仍保留，直至取消固定或归档。  
   PR：[#7112 feat(webui): allow pinning topics in Active topics across the 8h TTL](https://github.com/HKUDS/nanobot/pull/7112)

### 3.2 待合并的重要 PR

以下 4 个 PR 仍为开放状态，主要涉及底层清理、路由解耦、MCP OAuth 持久化及项目级注意力提示：

1. **移除已确认的死代码与废弃 UI 资产**  
   清理 Python Gateway/Core、WebUI 和 TUI 中的未使用投影、孤立图标、退休语言包键及无效内部逻辑。该 PR 明确声明不改变用户可见行为，属于行为保持型清理。  
   PR：[#7115 refactor: remove verified dead code, unused projections and retired UI assets](https://github.com/HKUDS/nanobot/pull/7115)

2. **将回合地址解析从 Agent 投递层迁移至渠道层**  
   把 `TurnRoute` 和默认输入地址解析移至 `channels/notification_routes.py`，降低 Gateway、WebUI 路由与 Agent 投递实现之间的耦合。  
   PR：[#7091 refactor(channels): move turn address resolution out of agent delivery](https://github.com/HKUDS/nanobot/pull/7091)

3. **跨重启保留 MCP OAuth refresh resource**  
   修复 Nanobot 重启后 OAuth 令牌过期时，由于原始授权中的 `resource` 元数据丢失而无法刷新令牌的问题。该 PR 关联 #7105。  
   PR：[#7106 fix(mcp): preserve the OAuth refresh resource across restarts](https://github.com/HKUDS/nanobot/pull/7106)

4. **用醒目的半透明项目文件夹标识需要关注的项目**  
   当项目内存在需要关注的会话时，以醒目的半透明橙色填充显示项目文件夹；关注状态解除后恢复为空心样式，并处理桌面端和移动端分组场景中的 SVG pattern ID 唯一性。  
   PR：[#7110 feat(webui): show vivid translucent project folders for attention](https://github.com/HKUDS/nanobot/pull/7110)

### 3.3 进展评价

今日 PR 覆盖了 **UI 重构、功能增强、路由解耦、OAuth 修复与代码清理**，说明项目正在同时推进体验层和架构层演进。5 个 PR 已关闭或合并，迭代产出明确；不过，4 个待合并 PR 中仍包含底层路由与 MCP 认证改动，合并前应重点检查兼容性和回归测试。

---

## 4. 社区热点

### 4.1 讨论最活跃：跨房间/频道上下文泄漏

- **Issue：[#7084 Significant context leaking between rooms/channels/chats since v0.5.0](https://github.com/HKUDS/nanobot/issues/7084)**
- **评论数：8**
- **状态：Open**
- **热度判断：今日评论最多的议题**

用户反馈显示，从 **v0.4.2 升级至 v0.5.0** 后，Agent 在一个频道中的回复偶尔会引用另一个聊天或房间中的主题、决定及工作内容，导致当前房间失去焦点。

这一问题的核心诉求并非单纯的回答质量下降，而是：

- 会话隔离失效；
- 不同房间之间可能发生信息越界；
- Agent 的行为可预测性显著降低；
- v0.5.0 升级带来潜在回归风险。

由于评论量达到 8 条且问题直接影响多会话用户信任，建议将其列为高优先级稳定性问题。

### 4.2 OpenAI 兼容网关的会话亲和性

- **Issue：[#7107 Use per-conversation `x-session-affinity` for OpenAI-compatible gateways](https://github.com/HKUDS/nanobot/issues/7107)**
- **评论数：2**
- **状态：Open**

用户在使用 Magpie 等 OpenAI 兼容 Provider 时发现，Nanobot 虽分别保存不同对话历史，但发往网关的请求可能被归入同一个会话。问题指向 `x-session-affinity` 的生成粒度：当前标识可能由客户端级状态生成，而非严格按对话生成。

社区诉求是确保每个 Nanobot conversation 对应独立的网关会话，从而避免：

- 服务端日志或追踪数据混流；
- Provider 侧错误复用上下文；
- 与 #7084 类似的信息串扰进一步扩大；
- 第三方兼容网关无法正确识别会话边界。

### 4.3 PR 热点：WebUI 推理轨迹与任务导航

虽然当前数据未提供 PR 评论数，但近期关闭的多个 PR 均围绕 WebUI 展开：

- 推理轨迹重构：[#7102](https://github.com/HKUDS/nanobot/pull/7102)
- 主题固定：[#7112](https://github.com/HKUDS/nanobot/pull/7112)
- 主题与项目分组：[#7109](https://github.com/HKUDS/nanobot/pull/7109)
- 项目注意力提示：[#7110](https://github.com/HKUDS/nanobot/pull/7110)

这些 PR 共同指向一个明确方向：提升 **长任务、多项目和多设备场景下的信息可发现性与持续工作能力**。

---

## 5. Bug 与稳定性

### 高严重度：跨房间、频道及会话的上下文泄漏

- Issue：[#7084 Significant context leaking between rooms/channels/chats since v0.5.0](https://github.com/HKUDS/nanobot/issues/7084)
- **严重程度：高**
- **触发条件：** v0.4.2 升级至 v0.5.0 后出现
- **影响范围：** 多房间、多频道、多聊天并行使用场景
- **现有修复 PR：未发现明确对应 PR**
- **风险判断：** 可能破坏会话隔离承诺，并对隐私与信息准确性构成直接风险。

该问题可能与渠道路由、Agent 投递、压缩路由快照或会话状态复用有关。今日开放的 [#7091](https://github.com/HKUDS/nanobot/pull/7091) 涉及回合地址解析与 `TurnRoute` 解耦，但摘要没有明确说明其修复上下文串话，因此不能将其视为该 Issue 的已确认修复。

### 中高严重度：OpenAI 兼容 Provider 会话被错误合并

- Issue：[#7107 Use per-conversation `x-session-affinity` for OpenAI-compatible gateways](https://github.com/HKUDS/nanobot/issues/7107)
- **严重程度：中高**
- **影响范围：** Magpie 及其他依赖 `x-session-affinity` 的 OpenAI 兼容 Provider
- **现有修复 PR：未发现明确对应 PR**
- **风险判断：** 虽未必直接造成历史内容进入回复，但会造成 Provider 侧会话边界错误，并可能放大跨会话数据混流问题。

建议在客户端初始化或 Provider 请求构造阶段，将亲和性键严格绑定到 conversation，而非全局客户端实例或默认会话。

### 中等严重度：MCP OAuth 刷新在重启后失败

- Issue：原始问题关联 #7105，当前数据未提供独立 Issue 链接
- 修复 PR：[#7106 fix(mcp): preserve the OAuth refresh resource across restarts](https://github.com/HKUDS/nanobot/pull/7106)
- **严重程度：中**
- **状态：已有修复 PR，待合并**
- **影响场景：** MCP OAuth 令牌过期后 Nanobot 重启，且令牌端点要求原始授权中的 `resource` 参数。

该修复说明网关发现信息或 OAuth 状态持久化仍存在边界条件。若 #7106 合并并通过重启场景测试，可显著降低企业环境下 MCP 重新认证失败的风险。

### 低严重度：WebUI 推理区域宽度错位

- PR：[#7114 fix(webui): align Reasoning Shell width with thread composer column](https://github.com/HKUDS/nanobot/pull/7114)
- **严重程度：低**
- **状态：已关闭/合并**
- **影响场景：** WebUI 推理面板与线程输入区域布局不一致。

问题本身不涉及功能失效，但修复后可改善多设备布局一致性和长内容阅读体验。

### 稳定性总体判断

项目今日没有崩溃或服务不可用报告，主要风险集中在 **状态隔离、第三方网关兼容和 OAuth 恢复能力**。其中上下文泄漏问题应优先于一般 UI 增强处理。

---

## 6. 功能请求与路线图信号

### 6.1 多会话隔离与第三方 Provider 兼容

用户需求可归纳为两个相互关联的方向：

- 在 Agent、渠道和 Provider 请求之间建立明确的 conversation identity；
- 确保会话路由快照、压缩逻辑和兼容网关请求头使用同一隔离边界。

对应信号：

- [#7084](https://github.com/HKUDS/nanobot/issues/7084)
- [#7107](https://github.com/HKUDS/nanobot/issues/7107)
- [#7091](https://github.com/HKUDS/nanobot/pull/7091)

其中 #7091 的路由解耦可能为修复会话边界提供更清晰的架构基础，但它本身不是明确的功能发布承诺。

### 6.2 长任务与多项目管理

从多项 PR 可以看出，WebUI 正围绕长期任务管理持续演进：

- 跨 TTL、跨重启、跨设备固定主题：[#7112](https://github.com/HKUDS/nanobot/pull/7112)
- 独立主题与项目文件夹分层：[#7109](https://github.com/HKUDS/nanobot/pull/7109)
- 项目级注意力状态：[#7110](https://github.com/HKUDS/nanobot/pull/7110)
- 推理过程和活动轨迹：[#7102](https://github.com/HKUDS/nanobot/pull/7102)

这组需求很可能构成下一版本 WebUI 的主线：让用户能够在多项目、多线程和长周期任务中快速定位状态，并明确识别哪些项目需要处理。

### 6.3 跨重启 MCP 身份与授权连续性

[#7106](https://github.com/HKUDS/nanobot/pull/7106) 表明 MCP 集成正在从“可以连接”转向“可持续运行”。预计后续类似改进将围绕：

- OAuth 元数据持久化；
- Token 刷新；
- 服务重新发现；
- 重启后的连接恢复；
- 多 MCP Server 状态隔离。

### 6.4 工程维护与技术债清理

[#7115](https://github.com/HKUDS/nanobot/pull/7115) 和 [#7091](https://github.com/HKUDS/nanobot/pull/7091) 表明维护者正在主动降低内部耦合和历史资产负担。虽然这类改动通常不会直接形成用户可见功能，但有助于后续提高修复速度、回归测试稳定性和多渠道扩展能力。

---

## 7. 用户反馈摘要

### 真实使用场景

- 用户同时维护多个聊天、频道或房间，依赖 Nanobot 分别处理独立任务。
- 用户通过 Magpie 等 OpenAI 兼容网关接入自定义或第三方模型服务。
- 用户从旧版本升级，并关注升级后的行为一致性。
- WebUI 用户需要在多个项目、主题和设备之间管理持续数小时或数天的任务。

### 主要痛点

1. **会话内容串流**  
   Agent 将其他房间的上下文带入当前回复，直接影响任务准确性和用户信任。

2. **服务端会话边界不可靠**  
   Nanobot 本地历史记录相互独立，但兼容网关侧可能将请求识别为同一会话，导致会话追踪、缓存或路由行为不一致。

3. **升级后出现潜在回归**  
   上下文泄漏明确从 v0.5.0 开始出现，用户需要明确说明这是版本回归，而非长期存在的随机现象。

4. **长任务管理体验仍有提升空间**  
   固定主题、独立主题分组、项目注意力提示等 PR 反映出，用户希望快速识别“哪些任务正在进行、哪些项目需要关注”。

### 满意与积极信号

虽然今日没有点赞数据，也没有用户明确表示满意，但多个 WebUI PR 在同一天完成或关闭，表明：

- WebUI 功能方向迭代密集；
- 维护者对界面信息架构和长期任务场景投入明显；
- 主题固定、轨迹展示与注意力提示等功能直接回应了实际工作流需求。

### 尚不明确的事项

当前数据未提供 Issue 中的完整评论内容，因此无法确认：

- 上下文泄漏是否能稳定复现；
- 是否已定位到具体版本提交；
- 是否存在临时规避方式；
- 用户对维护者响应速度和解决方案的评价。

---

## 8. 待处理积压

### 8.1 高优先级：上下文串话 Issue 尚无明确修复 PR

- [#7084 Significant context leaking between rooms/channels/chats since v0.5.0](https://github.com/HKUDS/nanobot/issues/7084)

该 Issue 已有 **8 条评论**，是今日最活跃的问题。数据中未出现标题或摘要明确关联 #7084 的修复 PR，建议维护者尽快补充：

- 稳定复现步骤；
- 受影响版本提交范围；
- 会话键或路由状态的传递链路；
- 临时降级或隔离方案；
- 回归测试计划。

### 8.2 高优先级：OpenAI 兼容 Provider 的会话亲和性尚无明确修复 PR

- [#7107 Use per-conversation `x-session-affinity` for OpenAI-compatible gateways](https://github.com/HKUDS/nanobot/issues/7107)

Issue 已有 **2 条评论**。由于其可能与 #7084 共用同一会话隔离根因，建议与 #7084 一并排查，而不是分别进行表面修补。

### 8.3 待合并 PR：底层路由与认证修复

- [#7091 路由地址解析解耦](https://github.com/HKUDS/nanobot/pull/7091)
- [#7106 MCP OAuth refresh resource 持久化](https://github.com/HKUDS/nanobot/pull/7106)

二者分别触及会话投递边界和重启恢复边界，建议在合并前明确回归测试范围，尤其应覆盖多会话、多渠道、过期令牌及服务重连场景。

### 8.4 待合并 PR：大型 WebUI 清理

- [#7115 死代码、未使用投影及废弃资产清理](https://github.com/HKUDS/nanobot/pull/7115)

虽然该 PR 声明行为保持，但涉及 Python Gateway/Core、WebUI 和 TUI 多层内容，建议通过构建、测试和关键页面冒烟测试后再合并，避免删除仍被动态加载或运行时引用的资产。

### 8.5 待合并 PR：项目注意力提示

- [#7110 醒目的半透明项目文件夹](https://github.com/HKUDS/nanobot/pull/7110)

建议重点检查 SVG pattern ID 唯一性、移动端分组、注意力状态清除及深浅色主题表现。

---

## 今日结论

NanoBot 今日呈现 **“高开发活跃度、WebUI 快速打磨、底层稳定性风险待收敛”** 的状态。功能侧已有多项 WebUI 改进落地，架构侧也在推进路由解耦和代码清理；然而，会话隔离相关问题直接影响多场景下的正确性与信任，应成为下一阶段的首要事项。

建议下一轮维护优先顺序为：

1. 定位并修复 #7084 的跨会话上下文泄漏；
2. 统一 #7107 的 per-conversation Provider 会话标识；
3. 合并并验证 #7106 的 MCP OAuth 重启恢复修复；
4. 对 #7091、#7115 等底层重构执行回归测试；
5. 在会话隔离修复确认后发布新的补丁版本，并附带 v0.5.0 升级回归说明。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**统计日期：2026-12-10**  
**数据范围：过去 24 小时 GitHub Issues、PR 与 Releases 更新**

## 今日速览

- 过去 24 小时共有 **1 条 Issue 更新、3 条 PR 更新**，整体协作活跃度偏低，主要围绕 **WhatsApp Native 修复、PR 合并整理和 CI 自动化调整**。
- Issue 侧没有新开或重新活跃的问题，唯一更新的 Issue 已被标记为 `stale` 并关闭，**问题响应闭环度较好，但缺乏持续讨论**。
- PR 侧有 **1 条待合并、2 条关闭**，其中一条旧 PR 完成了多个修复 PR 的集中合并，说明部分历史问题得到推进。
- 今日没有新版本发布，也未看到面向用户的明确版本公告；当前变更仍处于代码合并与修复验证阶段。
- 综合判断：项目健康度为 **中等偏低但可控**——日常维护仍在推进，但社区讨论热度低，且存在长期挂起 PR 和 CI 策略变化，需要维护者进一步确认后续路线。

---

## 项目进展

### 1. 修复 WhatsApp Native 的 405 Client Outdated

- **PR：** [#3488 Fix `whatsapp_native` (405 Client Outdated)](https://github.com/sipeed/picoclaw/pull/3488)
- **状态：** Open，待合并
- **作者：** @CaturSetyono
- **创建/更新时间：** 2026-12-10
- **类型：** Bug 修复

该 PR 针对 WhatsApp Native 渠道出现 **HTTP 405 Client Outdated** 的问题，目标是恢复相关渠道的正常工作。由于 PR 尚未合并，暂时不能确认修复已经进入主分支；维护者仍需审查实现方式、回归测试结果以及是否涉及接口协议或服务端兼容性调整。

### 2. 集中合并多个历史修复 PR

- **PR：** [#1558 fix: merge PR #1344 #1342 #1341 #1331](https://github.com/sipeed/picoclaw/pull/1558)
- **状态：** Closed
- **作者：** @xuwei-xy
- **创建时间：** 2026-03-14
- **更新时间：** 2026-12-09

该 PR 尝试将 **#1344、#1342、#1341、#1331** 四个既有修复统一合入。虽然从数据摘要无法确认每个子 PR 的具体改动范围，但它表明维护者正在清理和收敛长期分散的修复工作，有助于减少补丁遗漏及分支偏离。

由于该 PR 本身创建时间较长，说明部分功能或缺陷曾长期停留于待合并状态；此次关闭是积极信号，但同时反映出项目在 PR 筛选、验证和合并节奏上的积压问题。

### 3. 停用定时同步变基任务，保留手动触发

- **PR：** [#2516 chore(ci): disable scheduled sync-rebase trigger](https://github.com/sipeed/picoclaw/pull/2516)
- **状态：** Closed
- **作者：** @sushi30
- **创建时间：** 2026-04-14
- **更新时间：** 2026-12-09

该变更移除了 `sync-rebase` 工作流中的每日 `0 0 * * *` 定时计划，仅保留通过 `workflow_dispatch` 手动执行的能力。其主要影响是：

- 降低自动同步变基对仓库的持续干扰；
- 减少自动变基与开发者分支操作冲突的可能；
- 保留人工按需同步的应急入口。

从摘要看，这属于 **CI 行为调整而非业务功能变更**，但可能意味着依赖自动同步的流程需要改为手动操作。

**整体推进程度：**  
今日完成了两项历史维护事项，并新增一项渠道修复。业务功能层面的直接增量有限，但清理旧 PR 和稳定 CI 流程对后续迭代具有基础性价值。

---

## 社区热点

### 今日最值得关注的 Issue

- **Issue：** [#3472 QQ channel error 11241: resty v2.17.1 regression breaks botgo auth header](https://github.com/sipeed/picoclaw/issues/3472)
- **状态：** Closed / stale
- **评论数：** 5
- **点赞数：** 0
- **作者：** @redbrotherchen
- **最近更新：** 2026-12-09

这是过去 24 小时唯一更新的 Issue，也是今日评论最多的讨论项。问题指向明确的依赖回归：

- `botgo v0.2.1` 预期使用 `resty v2.6.0`；
- 实际环境升级到 `resty v2.17.1` 后，QQ 渠道启动失败；
- 表现为错误码 **11241**，提示 Authorization 请求头格式异常。

虽然该 Issue 已被关闭，但摘要没有显示关闭原因、修复提交或明确的依赖版本策略，因此无法确认它是：

1. 已通过降级 `resty` 修复；
2. 已调整 `botgo` 请求头实现；
3. 因活动不足而被标记为 stale；
4. 因问题已有其他 PR 或外部修复而被关闭。

从社区信号看，用户核心诉求是 **QQ 渠道可启动、鉴权头符合服务端要求，并且依赖升级不会静默破坏兼容性**。

### 今日新开 PR

- **PR：** [#3488 Fix `whatsapp_native` (405 Client Outdated)](https://github.com/sipeed/picoclaw/pull/3488)

这是今日唯一新开且仍待合并的 PR，也是近期最值得关注的提交。它直接面向用户可见的 WhatsApp Native 渠道故障，可能提高该渠道的可用性。

不过，目前没有评论或点赞数据，尚无法判断社区对实现方案的认可程度。

---

## Bug 与稳定性

### 高优先级：QQ 渠道鉴权依赖回归

- **问题：** [#3472 QQ channel error 11241](https://github.com/sipeed/picoclaw/issues/3472)
- **影响范围：** QQ channel
- **严重程度：** **高**
- **现象：** 渠道启动失败，报错 `11241 / Authorization header format error`
- **可能原因：** `resty` 从 `v2.6.0` 升级至 `v2.17.1` 后，与 `botgo v0.2.1` 的请求头构造方式不兼容
- **是否有明确 fix PR：** **未确认**
  - 摘要中未给出对应修复 PR；
  - Issue 虽已关闭，但标记为 `stale`，关闭不等于修复已合入。
- **建议：**
  - 核对关闭原因及关联提交；
  - 固定兼容依赖版本，或升级 `botgo` 并验证请求头；
  - 增加 QQ 渠道鉴权启动测试，防止依赖升级再次引入回归。

### 中优先级：WhatsApp Native 返回 405

- **问题/修复：** [#3488 Fix `whatsapp_native` (405 Client Outdated)](https://github.com/sipeed/picoclaw/pull/3488)
- **影响范围：** WhatsApp Native channel
- **严重程度：** **中**
- **现象：** 客户端或服务端返回 `405 Client Outdated`
- **是否有 fix PR：** **有，#3488，当前待合并**
- **建议：**
  - 合并前确认 405 的来源是客户端协议、接口版本还是服务端会话失效；
  - 补充端到端或模拟测试；
  - 如属于服务端协议变化，应考虑版本检测和更清晰的错误提示。

### 低优先级：CI 定时同步策略调整

- **变更：** [#2516 disable scheduled sync-rebase trigger](https://github.com/sipeed/picoclaw/pull/2516)
- **严重程度：** **低**
- **影响：** 不直接涉及业务功能，但可能影响仓库同步的及时性与可预测性。
- **是否有 fix PR：** 不适用，属于 CI 策略变更。

---

## 功能请求与路线图信号

今日数据中没有明确标注为“功能请求”的新 Issue，也没有新版本功能公告，因此暂无足够证据判断具体功能已进入下一版本规划。

不过，从当前 PR 可以观察到以下方向信号：

1. **多渠道稳定性优先**  
   QQ 和 WhatsApp Native 分别暴露了鉴权依赖回归和 405 客户端过期问题，说明近期路线更偏向 **修复渠道兼容性、保障消息服务可用性**，而非大规模新增功能。

2. **WhatsApp Native 可能进入近期补丁范围**  
   [#3488](https://github.com/sipeed/picoclaw/pull/3488) 是今日唯一新增修复，若测试通过并及时合并，较可能进入下一次补丁版本；但是否随 Release 发布仍需等待维护者确认。

3. **依赖兼容性治理值得加强**  
   [#3472](https://github.com/sipeed/picoclaw/issues/3472) 暴露了间接依赖升级带来的破坏性影响。后续路线可能需要引入依赖锁定、兼容性矩阵或渠道启动回归测试，以降低类似回归风险。

4. **CI 自动化趋于保守和人工化**  
   [#2516](https://github.com/sipeed/picoclaw/pull/2516) 停用每日自动 sync-rebase，表明维护策略正从持续自动同步转向按需处理。该方向本身不代表产品路线变化，但会影响功能分支的集成节奏。

---

## 用户反馈摘要

今日可提取的有效用户反馈主要来自 [#3472](https://github.com/sipeed/picoclaw/issues/3472)：

- **真实痛点：** QQ 渠道无法正常启动，用户无法建立 WebSocket 连接，导致机器人服务不可用。
- **典型场景：** 使用 `botgo v0.2.1` 接入 QQ channel，并因依赖解析或升级引入 `resty v2.17.1`。
- **核心诉求：**
  - 保持 QQ channel 与 `botgo` 的鉴权兼容性；
  - 避免依赖升级造成无提示的启动失败；
  - 给出清晰的依赖版本约束和升级说明。
- **满意度信号：** Issue 有 5 条评论，说明存在一定排查和交流；但点赞为 0，且最终以 stale 状态关闭，体现出问题虽被关注，但用户对最终处理结果的可见反馈不足。
- **其他反馈：** 今日没有来自 WhatsApp Native 用户的公开评论；[#3488](https://github.com/sipeed/picoclaw/pull/3488) 尚无讨论，无法评估具体修复是否满足受影响用户。

---

## 待处理积压

### 长期挂起后关闭的集中合并 PR

- **PR：** [#1558](https://github.com/sipeed/picoclaw/pull/1558)
- **创建时间：** 2026-03-14
- **关闭时间：** 2026-12-09

该 PR 挂起约九个月后终于关闭。它完成了对多个旧 PR 的合并尝试，但仍建议维护者：

- 确认四个子 PR 的修复均已进入主分支；
- 检查是否遗漏配套测试或版本说明；
- 复盘长期 PR 未被处理的原因。

### 长期存在的 CI 策略 PR

- **PR：** [#2516](https://github.com/sipeed/picoclaw/pull/2516)
- **创建时间：** 2026-04-14
- **关闭时间：** 2026-12-09

该 PR 同样经历较长时间后关闭。由于变更仅移除自动触发，建议确认：

- 手动 `workflow_dispatch` 路径仍然可用；
- 维护者是否建立了替代的定期同步流程；
- 依赖自动同步的贡献者或发布流程是否需要更新说明。

### 已关闭但缺少明确修复证据的 Issue

- **Issue：** [#3472](https://github.com/sipeed/picoclaw/issues/3472)
- **状态：** Closed / stale

这是当前最需要澄清的积压项。虽然 Issue 已关闭，但摘要没有提供关联修复 PR、提交或依赖约束。如果实际尚未修复，QQ 用户仍可能继续遇到相同故障。

### 当前待处理 PR

- **PR：** [#3488](https://github.com/sipeed/picoclaw/pull/3488)

这是唯一处于 Open 状态且直接影响渠道可用性的 PR。建议维护者优先审查并完成验证，避免新修复本身形成新的积压。

---

## 结论

今日 PicoClaw 的主线是 **渠道稳定性与仓库维护收敛**。项目没有发布新版本，用户可见的主要变化是 WhatsApp Native 修复正在等待合并；QQ 鉴权回归 Issue 虽已关闭，但修复结果尚不透明。整体提交量不高、历史 PR 存量大，说明项目仍在持续维护，但合并与响应效率有进一步提升空间。下一阶段应优先确认 [#3472](https://github.com/sipeed/picoclaw/issues/3472) 的真实修复状态，并推动 [#3488](https://github.com/sipeed/picoclaw/pull/3488) 完成审查与回归验证。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报

**统计日期：2026-12-10**  
**数据范围：过去 24 小时 GitHub 仓库更新**  
**仓库：[nearai/ironclaw](https://github.com/nearai/ironclaw)**

---

## 一、今日速览

- 过去 24 小时共有 **2 个 Issue 更新、1 个 PR 更新**，整体活动量偏低。
- 今日没有新版本发布；现有公开版本仍为 `ironclaw-v1.4.1`，发布于 **2026-09-29**。
- 唯一新增 PR 为 [#8178](https://github.com/nearai/ironclaw/pull/8178)，旨在为内置 MiniMax provider 开启模型发现功能，尚未合并。
- 项目维护状态受到社区质疑：新 Issue [#8177](https://github.com/nearai/ironclaw/issues/8177) 指出主分支已约 **91 天无提交**，合并 PR 也长期停滞。
- 综合判断：仓库仍有零星贡献，但发布、评审与合并节奏明显放缓，项目健康度处于偏低水平，需关注维护资源与社区响应。

---

## 三、项目进展

### 已关闭的重要 Issue

- [#365 Simplify installers](https://github.com/nearai/ironclaw/issues/365)  
  - 今日关闭。该 Issue 提议使用由 Cloudflare Rules 承载的 `https://install.cat`，更新 README 和安装脚本，以简化安装流程。
  - 这属于安装体验与文档维护改进，但当前数据未显示对应 PR 已合并，因此无法确认具体实现内容。
  - **推进效果：** 安装流程简化方向得到处理，但因缺少代码与讨论记录，实际用户收益尚无法验证。

### 今日 PR 状态

- [#8178 fix(llm): enable MiniMax model discovery in settings](https://github.com/nearai/ironclaw/pull/8178)  
  - 状态：**开放、待合并**
  - 目标：恢复 MiniMax 内置 provider 设置页中的 **Fetch models** 功能。
  - 实现依据：MiniMax 提供 OpenAI-compatible 模型列表，而 IronClaw 已具备对应 adapter；当前问题主要是设置页根据模型发现能力标志隐藏了入口。
  - **推进效果：** 若合并，将降低 MiniMax 模型配置成本并改善内置 provider 的完整性；目前尚未进入正式版本。

> 过去 24 小时没有已合并 PR。按公开数据，自 **2026-09-10** 起未见主分支提交或 PR 合并，今日进展主要停留在 Issue 关闭和待审 PR 阶段。

---

## 四、社区热点

### 1. [#8177 Did NEAR.com Kill the opensource maintenance of ironclaw?](https://github.com/nearai/ironclaw/issues/8177)

- 今日新建，当前无评论、无点赞。
- Issue 基于以下公开信号：
  - `main` 分支最后提交：**2026-09-10**，距今约 **91 天**
  - 最后版本 `ironclaw-v1.4.1`：**2026-09-29**，距今约 **72 天**
  - PR 合并记录在 2026-09-10 后出现明显停滞
- **背后诉求：** 用户并非只要求解决某个单点 Bug，而是在质疑项目是否仍由 NEAR 持续维护，以及公开仓库是否存在被弃置的风险。
- **社区影响：** 虽然该 Issue 本身尚无互动，但它直接触及贡献者信心、发布连续性和项目治理问题，是今日最值得维护者回应的事项。

### 2. [#8178 Enable MiniMax model discovery](https://github.com/nearai/ironclaw/pull/8178)

- 今日新建，当前没有评论数据，也尚无点赞。
- **背后诉求：** 使用 MiniMax 的用户希望设置页能够自动拉取模型列表，减少手工录入和配置遗漏。
- **社区影响：** 该 PR 体现了社区仍愿意主动补齐 provider 能力，但在主线长期停滞的情况下，即使功能实现完成，也可能面临评审和合并延迟。

---

## 五、Bug 与稳定性

### 中等：MiniMax 模型发现功能不可用

- **相关 PR：** [#8178](https://github.com/nearai/ironclaw/pull/8178)
- **现象：** 设置页隐藏 MiniMax provider 的 **Fetch models** 控件，用户无法通过界面拉取模型列表。
- **影响范围：** 主要影响使用内置 MiniMax provider、并依赖界面完成模型配置的用户；已有 OpenAI-compatible adapter，因此更可能是能力开关或 provider registry 配置问题，而非底层模型调用全面失效。
- **修复状态：** **已有 fix PR，但尚未合并**，也未随新版本发布。
- **严重程度：中等**  
  - 不属于核心服务全面不可用；
  - 但会造成配置摩擦，并可能迫使用户手工填写模型名称。

### 维护与发布停滞风险

- **相关 Issue：** [#8177](https://github.com/nearai/ironclaw/issues/8177)
- **现象：** 主分支约 91 天无提交、约 72 天无新版本，近期 PR 合并活动稀疏。
- **影响：** 新修复和安全问题可能长期无法进入正式版本，用户继续使用旧版本时无法获得改进。
- **修复状态：** 无具体 fix PR；需要维护者明确项目维护状态、评审 SLA 和发布计划。
- **严重程度：中等偏高**  
  - 当前没有证据表明发生线上崩溃或数据安全事件；
  - 但持续下去会显著增加版本漂移、依赖升级滞后及贡献流失风险。

> 今日数据中没有新增的崩溃、数据损坏或明确回归报告。

---

## 六、功能请求与路线图信号

### 已形成 PR 的需求

- **MiniMax 模型发现**  
  - PR：[#8178](https://github.com/nearai/ironclaw/pull/8178)
  - 这是今日唯一形成明确实现方案的功能需求。
  - 若维护者确认 provider registry 行为并及时评审，该修复较有机会进入下一次补丁版本，因为改动聚焦、已有兼容 adapter、无需引入新的底层架构。

### 安装流程简化

- **相关 Issue：** [#365](https://github.com/nearai/ironclaw/issues/365)
  - 提议通过 `https://install.cat` 和 Cloudflare Rules 简化安装脚本及 README。
  - Issue 已关闭，但缺少对应 PR、测试结果和迁移说明，无法确认该能力是否已经进入主线。
  - 若后续补齐脚本校验、失败回退机制和文档说明，可能成为下一版本易用性改进的一部分。

### 路线图判断

- 今日没有正式 roadmap、milestone 或新版本计划可供验证。
- 从 [#8178](https://github.com/nearai/ironclaw/pull/8178) 的规模看，MiniMax 模型发现适合作为**下一补丁版本的候选修复**。
- 对 [#8177](https://github.com/nearai/ironclaw/issues/8177) 提出的维护问题，应优先明确：
  1. 项目是否继续维护；
  2. PR 评审与合并频率；
  3. 版本发布计划；
  4. 安全与依赖问题的响应渠道。

---

## 七、用户反馈摘要

今日两个 Issue 均未提供评论，且没有点赞数据，因此可提炼的真实用户反馈有限：

1. **安装与配置体验仍有改进空间**  
   - [#365](https://github.com/nearai/ironclaw/issues/365) 反映安装入口和脚本需要进一步简化。
   - 用户倾向于采用稳定、持续可用且文档清晰的安装地址，`https://install.cat` 的 Cloudflare Rules 支撑是其关注点。

2. **MiniMax 用户需要更顺畅的模型配置流程**  
   - [#8178](https://github.com/nearai/ironclaw/pull/8178) 表明，仅具备底层 provider adapter 并不足够；设置页还需正确暴露模型发现能力，才能形成完整可用的产品体验。

3. **用户开始担心项目进入低维护状态**  
   - [#8177](https://github.com/nearai/ironclaw/issues/8177) 反映外部用户已经通过提交、版本和 PR 合并日期判断项目活跃程度。
   - 这说明“是否有新版本”之外，**维护响应速度本身**已成为用户满意度和继续采用意愿的重要指标。

> 由于今日没有 Issue 评论，无法对具体用户满意案例、复现步骤或实际生产环境使用体验作进一步判断。

---

## 八、待处理积压

### 高优先级：回应项目维护状态

- [#8177 Did NEAR.com Kill the opensource maintenance of ironclaw?](https://github.com/nearai/ironclaw/issues/8177)
- 建议维护者尽快发布明确说明，避免社区将“暂未更新”解读为“项目已停止维护”。
- 应同时披露代码评审、版本发布和依赖升级计划。

### 中高优先级：完成 MiniMax 修复评审与合并

- [#8178 Enable MiniMax model discovery in settings](https://github.com/nearai/ironclaw/pull/8178)
- 建议重点验证：
  - MiniMax 模型列表响应格式；
  - OpenAI-compatible adapter 的兼容性；
  - 拉取失败时的错误提示与重试行为；
  - 缓存或限流策略；
  - 不同设置页环境下的功能可见性。
- 合并后应进入下一次补丁版本，避免修复长期停留在 PR 阶段。

### 中优先级：补充安装器变更的实现与验证信息

- [#365 Simplify installers](https://github.com/nearai/ironclaw/issues/365)
- Issue 虽已关闭，但数据中没有对应已合并 PR。应确认：
  - `https://install.cat` 是否已写入 README 和脚本；
  - 外部端点不可用时是否有回退机制；
  - 安装完整性校验是否仍保留；
  - 是否需要向现有用户发布操作说明。

---

## 今日结论

IronClaw 今日没有版本发布或代码合并，新增社区贡献主要集中在一个 MiniMax 设置修复 PR。仓库目前并非完全没有活动，但主分支、发布和 PR 合并长期停滞，已引发用户对维护状态的直接质疑。项目健康度评为**偏低、存在中度维护风险**。短期应优先回应 [#8177](https://github.com/nearai/ironclaw/issues/8177)，并推动 [#8178](https://github.com/nearai/ironclaw/pull/8178) 完成验证、合并和补丁版本发布。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**日期：2026-12-10**  
**数据范围：过去 24 小时 GitHub 更新**  
**概览：2 条 Issue 更新、10 条 PR 更新、0 个版本发布**

---

## 1. 今日速览

LobsterAI 今日开发活动较高，24 小时内共处理 **10 条 PR**，其中 **8 条已合并或关闭、2 条待合并**，另有 **2 条活跃 Bug Issue**。  
今日改动主要覆盖定时任务约束保留、卡死会话恢复、远程子代理状态跟踪、移动端订阅权益展示和更新流程体验等方向。  
同时，dsh 运行时暴露出两个稳定性问题：会话恢复流程可能永久阻塞，以及主进程内存异常增长并伴随 mux 断连和 turn 中断。  
当前没有新版本发布，近期的修复仍处于 PR 阶段，尚未形成可直接验证的正式发行版本。整体健康度评估为 **活跃但存在稳定性风险**：修复迭代密集，但核心运行时问题仍需持续关注。

---

## 3. 项目进展

> 今日无新版本发布，故不单列“版本发布”章节。

### 3.1 定时任务编辑不再静默扩大 Cron 范围

[#3360](https://github.com/netease-youdao/LobsterAI/pull/3360) 与 [#3368](https://github.com/netease-youdao/LobsterAI/pull/3368) 均已关闭。  
#3368 声明取代 #3360，修复内容包括：

- 编辑定时任务时保留月份限制；
- 保留星期限制；
- 保留显式时区；
- 避免仅修改任务名称等无关字段时，却静默放宽原有执行计划；
- 补充相关回归用例。

这组改动提升了定时任务配置的可预测性，尤其适合依赖 Cron 限制或固定时区执行任务的场景。

### 3.2 增强卡死 turn 的恢复与输出续接可信性

[#3367](https://github.com/netease-youdao/LobsterAI/pull/3367) 已关闭，方向包括：

- 恢复卡在运行状态的 turn；
- 在注入 `lobsterai-output-continuation` 通知前写入 `plugin:lobsterai/passive-context` 记录；
- 对输出续接过程增加 attestation 和 sentinel 机制；
- 兼容旧有恢复逻辑。

该 PR 与今日报告的“会话 pending recovery 永久锁死”问题直接相关，说明维护者已经开始加强恢复流程的可追踪性和可信性。

### 3.3 改进远程子代理结算与 relay 跟踪

[#3361](https://github.com/netease-youdao/LobsterAI/pull/3361) 已关闭，主要改动包括：

- 将远程 turn 的 pending child 状态拆分为：
  - `activeChildren`
  - `queuedSettlements`
  - `queuedRelays`
- 按 turn 维护 `turnCatalogChildren`；
- 避免子代理被唤醒时丢失先前排队状态；
- 分别跟踪子代理结算和消息中继，降低并发场景中的状态错乱风险。

这属于多代理与远程 turn 生命周期的稳定性改进，对复杂 Agent 工作流尤其重要。

### 3.4 移动端月订阅权益改为服务端驱动展示

[#3359](https://github.com/netease-youdao/LobsterAI/pull/3359) 与 [#3363](https://github.com/netease-youdao/LobsterAI/pull/3363) 均已关闭。

主要成果：

- Android 与 iOS 接入服务端 `monthlyPresentation` / `presentation`；
- 月订阅权益有效期和签到文案与 Portal 网页保持一致；
- 支持活动开启和关闭状态；
- 服务端后续调整活动、额度和文案时，无需等待移动端重新发版；
- 移动端样式进一步对齐 Portal 的紧凑单行展示。

这提升了跨端权益一致性，也降低了后续运营变更的发布成本。

### 3.5 更新安装阻断面板与 Release Notes 展示

[#3362](https://github.com/netease-youdao/LobsterAI/pull/3362) 已关闭，主要包括：

- 将 `AppUpdateBlockingPanel` 重构为中性、分离式焦点卡片；
- 使用单色不确定进度条；
- 支持 `prefers-reduced-motion`；
- 增加 Release Note 条目数量标题；
- 增加底部滚动渐隐提示；
- 调整更新交互覆盖层和代码块格式。

该 PR 改善了强制更新过程中的信息层级和可读性，属于用户体验层面的推进。

### 3.6 OpenClaw 技能目录路径包含性修复

[#3365](https://github.com/netease-youdao/LobsterAI/pull/3365) 仍待合并。

当前实现使用字符串 `startsWith` 判断技能目录是否位于 skills 根目录下；由于 `path.resolve()` 会移除末尾分隔符，`/path/to/skills-extra/demo` 可能被误判为 `/path/to/skills` 的子目录。PR 提议改用基于路径的相对包含性检查。

该修复尚未合并，目录越界读取风险仍需等待评审或落地。

### 3.7 MiniMax M4 进入 BYOK 模型目录

[#3357](https://github.com/netease-youdao/LobsterAI/pull/3357) 仍待合并，拟为内置 MiniMax BYOK 目录加入 MiniMax M4，并标注：

- 图像、视频与思考能力；
- 1M token 上下文；
- 262,144 token 最大输出；
- 通过增量迁移向已有 MiniMax provider 配置开放该模型。

若合并，MiniMax 用户将无需手工配置即可使用新模型，但正式可用时间仍取决于后续合并与发行。

### 3.8 其他变更

[#3366](https://github.com/netease-youdao/LobsterAI/pull/3366) 已关闭，但现有摘要未提供有效变更说明，无法确认其具体影响。

### 进展评估

今日共关闭或合并 **8 条 PR**，覆盖 **6 个以上明确方向**，推进程度较高。  
功能层面，移动端权益服务端化和更新界面优化较明确；稳定性层面，远程 turn 状态跟踪和输出续接恢复得到加强；配置正确性方面，定时任务 Cron 约束和技能路径检查均有针对性修复。  
不过，今日两个核心运行时 Bug 尚无完全对应的合并 PR，且没有新版本发布，因此这些改进能否及时覆盖到用户侧仍需观察。

---

## 4. 社区热点

### 4.1 讨论最活跃：会话永久卡在 reconciling

[#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)

- **评论数：2**，为今日 Issue 中最多；
- **状态：Open**
- **点赞数：0**

用户反馈某个桌面端会话发出第一条消息后，后续所有消息均被拒绝，并提示：

> 这次任务的执行或模型设置尚未确认，请稍后重试或新建任务继续。

主进程日志显示请求被 `pending recovery` 阻塞，且缺少 `input fence`、fence boot ID/phase 和同步目标等信息。

**背后诉求：**

1. recovery 流程必须有超时兜底，不能无限期阻止新消息；
2. pending recovery 状态需要可观测、可解释；
3. 重启后应能解除失效会话锁；
4. 应明确区分“正在恢复”与“恢复已失败”。

该问题直接影响会话可用性，用户已无法通过重启客户端恢复，优先级应设为高。

### 4.2 最高技术影响：主进程内存暴涨并导致 turn 中断

[#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)

- **状态：Open**
- **评论数：0**
- **点赞数：0**

报告记录主进程 RSS 在 10 分钟内从 **238.7MB** 增至 **6,899.4MB**，峰值达到 **7,889.7MB**，combined 峰值为 **8,825.3MB**。同期出现：

- dsh mux 反复断连；
- `closeCode=1006`；
- 共记录 11 次断连；
- host 停止直接打断进行中的 turn。

**背后诉求：**

- 对 dsh mux/session 数据建立内存生命周期管理；
- 排查消息、连接或恢复状态是否被重复持有；
- 在连接异常时保护正在运行的 turn；
- 增加高内存阈值告警与自动保护；
- 提供可复现步骤及内存快照，以定位泄漏点。

尽管评论数不高，但该 Issue 的影响面和技术严重程度高于单纯讨论热度。

---

## 5. Bug 与稳定性

### P0｜严重：主进程内存暴涨、Mux 断连并中断 turn

[#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)

**现象：**

- 主进程 RSS 10 分钟内由 238.7MB 增至 6.9GB；
- 峰值 7.89GB，combined 峰值 8.83GB；
- dsh mux 反复以 1006 断连；
- 进行中的 turn 被中断。

**影响：**

- 客户端可能卡顿、崩溃或被系统终止；
- 长对话和 Agent 任务存在丢失进度风险；
- 网络连接与内存问题可能存在共同根因。

**是否有 fix PR：**  
目前没有摘要明确、已合并且与该 Issue 直接绑定的修复 PR。  
[#3367](https://github.com/netease-youdao/LobsterAI/pull/3367) 涉及卡住 turn 的恢复与输出续接可信性，可能覆盖部分恢复链路，但不足以确认已解决内存增长及 mux 断连。

**建议关注点：**

- 确认内存增长是否来自未释放的连接、事件监听器、消息缓冲或恢复记录；
- 为 dsh mux 增加重连退避和 turn 状态保护；
- 对高内存场景进行主动熔断并保存诊断信息。

### P1｜高：会话被 pending recovery 永久锁死

[#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)

**现象：**

- 首个任务进入 reconciling 后，后续消息全部被拒绝；
- 提示任务执行或模型设置尚未确认；
- 重启客户端无效；
- 缺少超时兜底，恢复状态可能永久残留。

**影响：**

- 单个异常会话可长期不可用；
- 用户只能新建任务绕开；
- 状态机缺少故障恢复与生命周期清理机制。

**是否有 fix PR：**  
**已有相关但尚未完全对应。**  
[#3367](https://github.com/netease-youdao/LobsterAI/pull/3367) 已处理卡住 running turn 的恢复，并强化输出续接 attestation，但 Issue 摘要未显示该 PR 明确加入 recovery 超时、重启解锁或 pending 状态清理。因此不能视为问题已修复。

### P1｜高：技能目录路径包含判断错误

[#3365](https://github.com/netease-youdao/LobsterAI/pull/3365)

**现象：**

- 使用规范化路径的 `startsWith` 判断目录包含关系；
- 相邻目录如 `skills-extra` 可能被误判为位于 `skills` 目录之下。

**影响：**

- 可能读取或加载 skills 根目录之外的技能；
- 涉及插件或外部技能扫描时，存在目录越界风险；
- 错误行为可能随安装不同 OpenClaw skill 的用户扩散。

**是否有 fix PR：**  
**有，#3365，但当前仍为 Open/待合并。**

### P2｜中：定时任务编辑可能静默放宽 Cron 条件

[#3360](https://github.com/netease-youdao/LobsterAI/pull/3360)  
[#3368](https://github.com/netease-youdao/LobsterAI/pull/3368)

**现象：**

- 仅修改标题等无关字段，也可能丢失月份、星期限制或显式时区；
- 定时任务可能比原计划更频繁地执行。

**影响：**

- 用户原本限定的工作时间被意外扩大；
- 可能造成非预期任务执行、提醒或资源消耗。

**是否有 fix PR：**  
**有，且 #3368 已关闭，声明取代 #3360。** 从当日状态看，该问题已得到较完整处理。

---

## 6. 功能请求与路线图信号

### 6.1 MiniMax M4 接入 BYOK

[#3357](https://github.com/netease-youdao/LobsterAI/pull/3357)

这是今日最明确的新模型能力扩展。若完成合并，可能进入后续版本，核心信号包括：

- BYOK 模型目录扩展；
- 1M token 上下文；
- 262,144 token 最大输出；
- 图像、视频及思考能力标注；
- 已有 MiniMax 配置的增量迁移。

**纳入下一版本的概率：较高。**  
PR 已完整提出能力元数据与迁移路径，目前主要待合并和验证。

### 6.2 dsh recovery 状态机的超时与解锁能力

[#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)

虽然 Issue 以 Bug 形式提交，但背后反映了明确的产品能力要求：

- recovery deadline；
- pending 状态自动清理；
- 启动时恢复状态校验；
- UI 展示具体阻塞原因；
- 支持用户强制解除卡死会话。

结合 [#3367](https://github.com/netease-youdao/LobsterAI/pull/3367) 对恢复和输出续接可信性的增强，**恢复机制强化很可能成为下一轮稳定性版本的核心内容**。

### 6.3 dsh 高内存保护与断线韧性

[#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)

该 Issue 可能推动以下路线：

- 内存泄漏定位与对象释放；
- mux 重连状态机；
- turn 在 host 短暂不可用时的保活；
- 资源阈值监控和降级；
- 崩溃/内存转储诊断工具。

这是影响桌面端可靠性的底层工程工作，较难在一个版本内完全解决，但优先级可能较高。

### 6.4 服务端驱动的移动端权益展示

[#3359](https://github.com/netease-youdao/LobsterAI/pull/3359)  
[#3363](https://github.com/netease-youdao/LobsterAI/pull/3363)

该方向已经通过 PR 落地，预计随下一次移动端构建或版本发布生效。其路线图意义在于：

- 降低跨端运营规则不一致；
- 活动、额度和签到策略无需移动端发版；
- 权益展示统一由服务端事实源驱动。

### 6.5 定时任务高级约束编辑体验

[#3360](https://github.com/netease-youdao/LobsterAI/pull/3360)  
[#3368](https://github.com/netease-youdao/LobsterAI/pull/3368)

后续可能继续完善：

- Cron 高级模式的可视化编辑；
- 时区提示与转换；
- 编辑前后执行计划对比；
- 对约束被修改的显式确认。

当前阶段已解决“静默放宽”问题，但编辑体验仍有继续优化空间。

---

## 7. 用户反馈摘要

### 真实痛点一：任务卡住后，整个会话失去可用性

来自 [#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)：

- 首条消息后，后续消息统一被拒绝；
- 错误提示没有说明究竟是执行未确认、模型设置未确认，还是 recovery 阻塞；
- 重启客户端无法解决；
- 用户被迫新建任务，既有会话上下文和连续工作流受损。

**满意点：** 无明确反馈。  
**不满意点：** 故障恢复不可用、提示缺乏可操作性、重启无效。

### 真实痛点二：内存和连接问题叠加，长任务无法安全完成

来自 [#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)：

- 同一客户端实例同时出现内存暴涨、mux 连续断连和 turn 被中断；
- 重启后症状消失，说明问题更可能与运行期状态积累相关，而非单纯静态配置错误；
- 用户实际承担的是进行中对话被突然打断、工作进度可能丢失的成本。

**满意点：** 重启后能够暂时恢复。  
**不满意点：** 缺乏资源保护、断线恢复不透明、运行中 turn 缺乏保活。

### 今日反馈成熟度

两个 Issue 均由同一作者提交，当前评论和点赞很少，尚不能视为广泛社区共识。但报告包含日志、内存采样及 close code，技术信息较具体，值得直接进入复现与根因分析阶段。

---

## 8. 待处理积压

### 8.1 新出现但影响严重的未关闭 Bug

[#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)  
**会话 pending recovery 永久锁死。**

- 刚创建、刚更新；
- 已有 2 条评论；
- 无明确关闭修复；
- 直接阻断会话使用，建议尽快补充超时、重启清理和恢复状态可观测机制。

[#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)  
**主进程内存暴涨至近 8GB，并伴随 mux 断连和 turn 中断。**

- 刚创建、尚无评论；
- 无明确关闭修复；
- 严重度高于一般 UI 或体验问题；
- 建议补充复现步骤、内存快照和关联 PR，并安排专项排查。

### 8.2 待合并 PR

[#3365](https://github.com/netease-youdao/LobsterAI/pull/3365)  
**修复 OpenClaw skill 路径包含判断。**

- 与技能扫描边界安全相关；
- 修复描述明确；
- 应优先完成评审、测试和合并，避免目录越界问题继续存在。

[#3357](https://github.com/netease-youdao/LobsterAI/pull/3357)  
**新增 MiniMax M4 BYOK 支持。**

- 功能范围和模型参数描述完整；
- 尚待合并；
- 建议重点验证已有配置迁移、输出上限、上下文能力识别及前后端模型元数据兼容性。

### 8.3 信息不完整、难以评估的变更

[#3366](https://github.com/netease-youdao/LobsterAI/pull/3366)  
**已关闭，但摘要为空。**

虽然不代表当前仍为积压，但缺少变更说明会降低代码审查、回归验证和发布说明编制的可追溯性。建议维护者补充 PR 描述或关联 Issue。

### 8.4 中长期积压判断

当前数据只覆盖过去 24 小时，无法确认是否存在更早且长期未响应的 Issue/PR；今日条目均为新建或当日更新，不能直接认定为“长期未响应”。  
从当日数据看，真正需要维护者主动跟进的是 **#3358、#3364、#3365 和 #3357**，其中两个稳定性 Issue 的优先级高于一般功能 PR。

---

## 今日结论

LobsterAI 今日迭代活跃，PR 处理量较高，并在定时任务、远程子代理、移动端权益和更新体验方面完成了多项改进。  
但项目健康度仍受 dsh 运行时稳定性问题制约：**#3358** 暴露恢复状态机缺少超时和自愈，**#3364** 暴露内存、连接和 turn 生命周期之间可能存在共同故障链。  
建议近期优先处理这两项高严重度问题，并推动 **#3365** 的路径安全修复尽快合并；功能侧则关注 **#3357** 的 MiniMax M4 接入及移动端权益服务端化能否进入下一版本。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**日期：2026-12-10**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**

## 1. 今日速览

过去 24 小时项目共更新 **27 条 Issues**、**38 条 PR**，其中 Issue 为 **20 条新开或活跃、7 条关闭**，PR 为 **28 条待合并、10 条已合并或关闭**，整体开发活跃度较高。  
今日工作重点集中在 **频道配置热重载、工具调用与流式响应稳定性、备份可靠性、Windows 桌面端兼容性及技能安全扫描** 等方向。  
待处理 PR 数量明显高于关闭数量，说明仓库仍处于高并行开发状态；部分核心 PR 尚未完成评审和合入，短期发布节奏可能受到影响。  
今日无新版本发布，当前开发成果尚未形成正式 Release，外部用户短期内仍需以现有版本或源码修订为主要使用路径。

---

## 3. 项目进展

> 今日无新版本发布，因此不单列“版本发布”章节。

### 已关闭的重要 PR

虽然当前数据仅列出部分 PR 的状态与标题，且未提供完整关闭原因，但可从已关闭条目看出以下方向已进入收尾或被替代：

- **网站工程迁移**：PR #9110 将官网从 Vite + React Router SPA 迁移至 **Next.js App Router 静态导出**，部署目标仍为 GitHub Pages，但构建产物由 `website/dist` 调整为 `website/out`。该大型重构已关闭，可能意味着迁移方案被调整或相关工作被拆分，需要维护者确认最终迁移路线。  
  [PR #9110](https://github.com/agentscope-ai/QwenPaw/pull/9110)
- **CI 测试范围修正**：PR #9193 调整 CI，将 Console locale 纳入测试，并收敛工具输出测试范围，显示项目正加强跨平台和前端回归保障。  
  [PR #9193](https://github.com/agentscope-ai/QwenPaw/pull/9193)

### 尚未合并、但推进明确的核心工作

- **频道配置热重载修复**：PR #9171 针对频道配置重载失败或卡住的问题，放宽运行期 worker 启动时的全目录 SHA-256 校验，同时保留安装、升级、准入和管理路径的严格摘要验证；这是今日最关键的基础设施修复之一。  
  [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)
- **聊天消息导航稳定性**：PR #9187 修复连续发送、流式输出、待处理 steer 和分页历史下的用户消息定位问题，并统一目录与消息气泡中的身份和 steer 投影。  
  [PR #9187](https://github.com/agentscope-ai/QwenPaw/pull/9187)
- **跨增量恢复工具调用**：PR #9052 修复流式响应中工具调用标记被拆分到多个 delta 时无法恢复的问题，并可与 Issue #9180 的重复 ID 问题相互印证。  
  [PR #9052](https://github.com/agentscope-ai/QwenPaw/pull/9052)
- **Windows 上传附件路径修复**：PR #9189 修复 `/console/upload` 在 Windows 返回 `\\?\C:\…` 路径后，附件预览 URL 将 `?` 误解释为查询参数的问题。  
  [PR #9189](https://github.com/agentscope-ai/QwenPaw/pull/9189)
- **安全审批修复**：PR #9190 聚焦出站 Shell 脚本审批机制，属于高优先级安全链路改动，需重点审查其对既有自动化流程的影响。  
  [PR #9190](https://github.com/agentscope-ai/QwenPaw/pull/9190)
- **模型回退可观测性**：PR #8628 在聊天响应和 fallback 事件中增加 `model_used` 等元数据，使守护进程静默切换模型的行为对用户可见。  
  [PR #8628](https://github.com/agentscope-ai/QwenPaw/pull/8628)

### 整体推进评估

今日项目在 **运行时稳定性、安全边界、配置热更新和可观测性** 上均有实质推进，但关键改动大多仍处于 Open 或 Under Review 状态。若 PR #9171、#9052、#9187、#9189 和 #9190 完成评审合入，将显著改善下一轮版本的核心体验。

---

## 4. 社区热点

### Issues

- **Issue #9119：Agent 先探索后执行、忽视 AGENTS.md 执行纪律**  
  用户希望 Agent 在明确任务下直接执行命令，而不是默认进行大量 `which`、`--help`、源码阅读和目录扫描；该问题还可能快速耗尽免费模型额度并触发 429 限流。评论数 **2**，是今日最贴近实际使用成本的热点之一。  
  [Issue #9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)

- **Issue #8967：Windows Desktop 中文日期、粘贴图片路径及 Markdown 表格显示问题**  
  该问题同时覆盖日期本地化、Windows 长路径处理和宽表格横向滚动，评论数 **1**，但影响面较广，涉及桌面端基础体验。PR #9189 已针对其中图片附件路径提供修复。  
  [Issue #8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)

- **Issue #9184：备份 staging worker 写入失败后，备份仍可能成功**  
  报告者指出，在工作区文件写入失败但 worker 仍报告成功时，归档流程可能继续创建不完整备份。该问题直接影响数据安全，评论数 **2**。  
  [Issue #9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)

- **Issue #9191：MCP Tools & Permissions 面板 UX 优化**  
  当前切换任意工具权限后面板会自动关闭，用户必须反复重新打开并滚动工具列表。建议改为批量编辑后统一保存，或至少在当前面板内保留多选状态。  
  [Issue #9191](https://github.com/agentscope-ai/QwenPaw/issues/9191)

- **Issue #9143 / #9130：Runtime、远程工具与团队共享空间架构讨论**  
  这两条 Issue 源于企业版实践拆分，核心诉求是将 Agent Runtime 与工具执行环境解耦，并让普通 Runtime、Hub Runtime 和团队 Runtime 共享统一的执行及授权基础设施。评论数均为 **1**，但属于项目架构走向的重要信号。  
  [Issue #9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)  
  [Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)

### PRs

- **PR #9154：可插拔会话存储**  
  引入基于现有插件扩展体系的工作区级 session storage，SQLite 保持默认实现，并预留 provider-specific options。这是今日最具架构延展性的 PR 之一。  
  [PR #9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)

- **PR #9192：QwenPaw Creator 2.1.0 发布准备**  
  计划发布 Creator 2.1.0，包含视频复刻和 gateway media 能力，PR 规模标记为 XXXL。它显示应用层仍有独立发布节奏，但需注意当前统计中的“新版本发布”为 0。  
  [PR #9192](https://github.com/agentscope-ai/QwenPaw/pull/9192)

- **PR #9187：聊天导航与 steer 时间戳稳定化**  
  面向高频、连续发送和多来源消息状态，直接影响消息定位、待处理输入展示和历史分页体验。  
  [PR #9187](https://github.com/agentscope-ai/QwenPaw/pull/9187)

- **PR #9171：频道配置重载与运行时 SHA 校验调整**  
  这是影响所有频道配置动态生效的关键修复，也关联多个已关闭或仍开放的 reload 问题。  
  [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)

---

## 5. Bug 与稳定性

### 严重：高优先级

1. **频道投递失败后，同会话后续请求被丢弃**  
   同一 session 的多个请求独立进入队列后，若首个投递失败，后续已出队请求也可能丢失，存在任务静默消失风险。  
   [Issue #9137](https://github.com/agentscope-ai/QwenPaw/issues/9137)  
   **Fix PR：** 数据中暂未显示明确对应的修复 PR。

2. **备份写入失败后仍被报告为成功**  
   staging worker 未成功写入工作区文件时，备份流程仍可能继续创建归档，造成用户误以为备份可靠。  
   [Issue #9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)  
   **Fix PR：** 暂未发现明确关联 PR；关闭的 Issue #9026 处理了旧时间戳导致的 ZIP 创建失败，但并非同一问题。  
   [Issue #9026](https://github.com/agentscope-ai/QwenPaw/issues/9026)

3. **技能扫描默认采用 fail-open，CRITICAL 风险仍可安装**  
   默认 `warn` 模式仅记录 CRITICAL 告警而继续安装，扫描超时也采取放行策略，存在供应链和技能安全风险。  
   [Issue #8880](https://github.com/agentscope-ai/QwenPaw/issues/8880)  
   **Fix PR：** 暂无明确关联修复 PR。

4. **出站 Shell 脚本审批机制存在待修复问题**  
   PR #9190 正在修复该安全链路，当前仍待合并。  
   [PR #9190](https://github.com/agentscope-ai/QwenPaw/pull/9190)  
   **Fix PR：** 已有，见 PR #9190。

5. **流式工具调用跨 delta 丢失，且恢复出的调用 ID 重复**  
   工具调用标记被拆分到不同流式片段时可能被丢弃；文本形式恢复的工具调用还可能全部获得 `text_call_0`，导致后续调用被忽略。  
   [Issue #9180](https://github.com/agentscope-ai/QwenPaw/issues/9180)  
   [PR #9052](https://github.com/agentscope-ai/QwenPaw/pull/9052)  
   **Fix PR：** PR #9052 已覆盖跨增量恢复路径；重复 ID 是否在同一 PR 中完整修复仍需查看 diff。

### 较高：中优先级

6. **steer 与普通工具调用共用迭代预算，达到上限后强制结束**  
   续接回合和工具调用共同消耗 `cur_iter`，预算耗尽后系统以摘要强制收尾，可能中断仍在进行的任务。Issue 被标记为 invalid/closed，关闭理由需要关注。  
   [Issue #9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)

7. **流式输出 30 秒空闲后直接终止，且不重试**  
   已有部分输出时发生 `StreamIdleTimeoutError`，当前逻辑不重试，用户只能看到通用客户端错误。  
   [Issue #9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)

8. **频道配置热重载失败或卡住，必须重启恢复**  
   `agent.json` 变更触发 graceful reload 后，可能出现 `SOURCE_REVISION_MISMATCH` 或 `CHANNEL_DRAIN_TIMEOUT`，新配置无法应用。  
   [Issue #9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)  
   [Issue #8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)  
   **Fix PR：** PR #9171。  
   [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)

9. **视频能力回退未识别 provider 403 `video_not_available`**  
   视频工具结果进入上下文后，如果模型服务因权限问题拒绝视频，会话可能永久卡住。  
   [Issue #9183](https://github.com/agentscope-ai/QwenPaw/issues/9183)

10. **本地模型 OOM 被误报为上下文长度超限，且不会重试**  
    oMLX 等服务的 prefill 内存保护拒绝会被当成 context overflow，导致错误分类和恢复策略失效。  
    [Issue #9181](https://github.com/agentscope-ai/QwenPaw/issues/9181)

11. **旧工具结果重新截断时可能跳过同一行剩余内容**  
    续读提示从下一行开始，模型可能永远看不到被截断行的后半段。  
    [Issue #9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)

12. **定时任务取消可能使 scheduler 与 `jobs.json` 不同步**  
    在文件写入完成、注册返回前取消任务时，内存调度状态和持久化配置可能出现偏差。  
    [Issue #9135](https://github.com/agentscope-ai/QwenPaw/issues/9135)

13. **重复执行计划拒绝 UTC deadline 与本地 start 组合**  
    `ScheduleSpec.model_validate` 对时区语义的校验不一致，合法或预期配置可能被拒绝。  
    [Issue #9188](https://github.com/agentscope-ai/QwenPaw/issues/9188)

### 一般：兼容性、测试与工程质量问题

14. **Windows 测试依赖符号链接权限**  
    两个应用单元测试在普通 Windows 贡献者环境下因 `WinError 1314` 在夹具初始化阶段失败。  
    [Issue #9178](https://github.com/agentscope-ai/QwenPaw/issues/9178)

15. **Windows shutdown 路径 mypy 类型收窄失败**  
    父 PID 类型为 `int | None`，触发全文件类型检查失败。  
    [Issue #9176](https://github.com/agentscope-ai/QwenPaw/issues/9176)

16. **Windows Desktop 中文日期硬编码、粘贴图片路径截断、Markdown 表格无滚动条**  
    [Issue #8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)  
    [PR #9189](https://github.com/agentscope-ai/QwenPaw/pull/9189)  
    **Fix PR：** 图片路径已有 PR #9189；日期本地化和表格滚动仍待处理。

17. **Browser 显式 `timeout=0` 被替换为 30 秒默认值**  
    该问题已关闭，表明相关等待逻辑可能已获修正或不再复现。  
    [Issue #9015](https://github.com/agentscope-ai/QwenPaw/issues/9015)

18. **查询异常反复生成完整会话 JSON 快照，缺少容量和清理策略**  
    可能持续占用系统临时目录。该问题已关闭，但建议关注是否加入归档上限、轮转和自动清理机制。  
    [Issue #8674](https://github.com/agentscope-ai/QwenPaw/issues/8674)

19. **空闲聊天键盘 smoke test 在历史记录挂载前断言**  
    属于测试稳定性问题，不一定影响生产功能。  
    [Issue #9175](https://github.com/agentscope-ai/QwenPaw/issues/9175)

20. **技能扫描可被不可见字符、仿冒字符及远程 payload 脚本绕过**  
    用户建议增强提示注入和远程下载执行检测，目前仍处于开放状态。  
    [Issue #9179](https://github.com/agentscope-ai/QwenPaw/issues/9179)

---

## 6. 功能请求与路线图信号

### 高概率进入近期版本

- **可插拔会话存储**：PR #9154 已形成较完整实现，SQLite 保持默认，符合插件化和工作区隔离方向；若接口与迁移方案评审通过，可能进入下一版本。  
  [PR #9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)
- **模型回退元数据**：PR #8628 增加实际服务模型及请求模型等字段，能直接改善故障排查和成本透明度，预计适合近期合入。  
  [PR #8628](https://github.com/agentscope-ai/QwenPaw/pull/8628)
- **Windows 上传附件路径修复**：问题明确、改动范围小，已有专用 PR，适合快速发布。  
  [PR #9189](https://github.com/agentscope-ai/QwenPaw/pull/9189)
- **频道热重载与流式工具调用修复**：均为当前高频稳定性痛点，若测试覆盖充分，可能成为下一补丁版本重点。  
  [PR #9171](https://github.com/agentscope-ai/QwenPaw/pull/9171)  
  [PR #9052](https://github.com/agentscope-ai/QwenPaw/pull/9052)

### 可能进入后续版本或需要产品决策

- **“直接执行”模式 / 禁止预探索**：Issue #9119 与 Agent Modes、AGENTS.md 约束直接相关。若产品侧认可，可能发展为循环模板或执行策略配置。  
  [Issue #9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)
- **MCP 工具权限批量管理**：Issue #9191 明确指出当前逐项切换导致面板反复关闭，适合作为 Web UI 易用性改进。  
  [Issue #9191](https://github.com/agentscope-ai/QwenPaw/pull/9191)
- **远程工具执行能力**：Issue #9143 提议将 Runtime 与文件、Shell 等工具环境分离，并与 Hub Runtime 共用执行能力，属于企业版能力向开源上游迁移的重要方向。  
  [Issue #9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)
- **团队拥有的 Runtime / 共享空间**：Issue #9130 强调团队级 Agent、会话和项目文件共享，同时保留真实操作者身份，可能影响未来权限和审计模型。  
  [Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)
- **技能扫描强化**：默认 fail-open 改为更严格模式、扫描超时改为 fail-closed，以及对不可见字符和远程脚本的检测，属于安全版本的重要候选事项，但需兼顾安装可用性。  
  [Issue #8880](https://github.com/agentscope-ai/QwenPaw/issues/8880)  
  [Issue #9179](https://github.com/agentscope-ai/QwenPaw/issues/9179)

### Creator 独立版本信号

PR #9192 计划发布 **QwenPaw Creator 2.1.0**，包含视频复刻及 gateway media 能力，表明 Creator 子应用可能有独立于主项目的版本节奏。由于该 PR 仍为 Open，当前不能视为已发布版本。  
[PR #9192](https://github.com/agentscope-ai/QwenPaw/pull/9192)

---

## 7. 用户反馈摘要

### 主要真实痛点

- **任务简单但模型调用成本过高**：用户明确要求执行一个 CLI 命令时，Agent 仍可能进行约 25 步预探索，耗尽免费模型额度并触发 429。痛点不仅是效率，还包括后续定时任务被连带影响。  
  [Issue #9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)
- **长任务无法稳定续接**：steer 消息和普通工具调用共享迭代预算，导致续接过程中途达到上限并被摘要强制收尾，用户难以完成持续数分钟或更久的任务。  
  [Issue #9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)
- **流式输出中断后体验差**：已有内容输出时发生 30 秒空闲超时，回合直接以通用错误终止，既不重试，也缺少可理解的恢复提示。  
  [Issue #9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)
- **配置修改后不能稳定生效**：频道配置热重载可能失败，用户最终只能重启应用，打断正在运行的服务。  
  [Issue #9099](https://github.com/agentscope-ai/QwenPaw/issues/9099)
- **备份成功提示不可完全信赖**：写入失败仍可能生成成功结果，对依赖备份保障数据安全的用户构成明显风险。  
  [Issue #9184](https://github.com/agentscope-ai/QwenPaw/issues/9184)
- **Windows 桌面端细节影响专业可用性**：中文日期格式、粘贴图片路径和宽 Markdown 表格均影响日常交流和文档查看；其中图片路径问题已有针对性 PR。  
  [Issue #8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)
- **权限配置操作繁琐**：MCP 工具权限逐项调整时面板反复关闭，降低批量配置效率。  
  [Issue #9191](https://github.com/agentscope-ai/QwenPaw/issues/9191)

### 满意或积极信号

- Issue #8969 和 #9015 已关闭，表明频道 reload 和 Browser timeout 问题至少已有维护者响应并进入处理阶段。  
  [Issue #8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)  
  [Issue #9015](https://github.com/agentscope-ai/QwenPaw/issues/9015)
- PR #9189 已为 Windows 粘贴图片问题提供直接修复，说明当前 Issue 反馈能快速进入开发链路。  
  [PR #9189](https://github.com/agentscope-ai/QwenPaw/pull/9189)
- 企业用户正主动分享已落地的 Runtime、远程工具和团队共享架构实践，表明 QwenPaw 在企业 Agent 基础设施方向已有明确使用场景和外部设计输入。  
  [Issue #9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)  
  [Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)

---

## 8. 待处理积压

### 长期或高影响 Issues

- **技能扫描默认 fail-open**：Issue #8880 自 2026-11-24 创建并持续更新，安全风险较高，建议尽快明确默认策略、配置兼容方案和超时行为。  
  [Issue #8880](https://github.com/agentscope-ai/QwenPaw/issues/8880)
- **Windows Desktop 多项 UI 回归**：Issue #8967 自 2026-11-28 创建，涉及日期、图片路径和 Markdown 表格，至少仍有两个子问题缺少明确修复。  
  [Issue #8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)
- **会话异常快照占用临时目录**：Issue #8674 自 2026-11-11 创建，虽已关闭，仍建议确认是否真正加入容量限制、轮转和清理策略。  
  [Issue #8674](https://github.com/agentscope-ai/QwenPaw/issues/8674)
- **团队 Runtime 与远程工具执行路线**：Issue #9130、#9143 需要维护团队给出是否进入上游架构路线的明确结论，避免企业实践长期停留在提案阶段。  
  [Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)  
  [Issue #9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)

### 长期待审 PR

- **PR #8628**：自 2026-11-08 创建，涉及模型回退元数据，需求清晰且已有首次贡献者背景，建议尽快完成接口兼容与测试评审。  
  [PR #8628](https://github.com/agentscope-ai/QwenPaw/pull/8628)
- **PR #8974**：自 2026-11-29 更新，修复 OpenAI-compatible 模型发现对 `max_input_tokens` 的识别，影响上下文窗口元数据准确性。  
  [PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)
- **PR #8933、#8932、#8917、#8915、#8909、#8911、#8907、#8905**：多个 Creator/JSON 解析和工具类型转换修复仍待处理，其中 JSON Pointer 写入校验和结构化输出解析涉及正确性，应优先建立合入顺序与回归测试。  
  [PR #8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)  
  [PR #8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)  
  [PR #8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)  
  [PR #8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)  
  [PR #8909](https://github.com/agentscope-ai/QwenPaw/pull/8909)  
  [PR #8911](https://github.com/agentscope-ai/QwenPaw/pull/8911)  
  [PR #8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)  
  [PR #8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)

### 建议维护者优先处理

1. **数据与安全链路**：优先处理备份假成功、频道投递丢请求、技能扫描 fail-open 和 Shell 审批。  
2. **核心运行时稳定性**：推进跨 delta 工具调用、steer 迭代预算、流式空闲重试及 OOM 错误分类。  
3. **Release 门禁**：在无新版本发布的情况下，优先评审并合入小型、确定性修复，避免 PR 积压持续扩大。  
4. **产品方向决策**：尽快评估“直接执行模式”、MCP 权限批量管理、可插拔会话存储，以及 Runtime/团队共享架构是否进入公开路线图。

---

## 项目健康度结论

**综合健康度：中高，活跃度高，但存在明显积压和稳定性压力。**

项目今日提交与反馈密度较高，覆盖后端运行时、频道、前端桌面端、安全、测试和 Creator 子应用，贡献面较广。多个用户痛点已有对应修复 PR，说明问题响应与实现能力良好。  
主要风险在于：**28 条 PR 尚未合并、部分核心 PR 体量较大、备份/投递/技能扫描等高影响问题仍缺少明确修复，以及高并发开发带来的回归压力。** 若近期能够聚焦合入 PR #9171、#9052、#9187、#9189、#9190 和 #9154，并补齐备份与投递链路的回归测试，项目健康度将得到显著改善。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：2026-12-10**  
**数据范围：过去 24 小时 GitHub 活动**  
**项目健康度：活跃但风险偏高。** 过去 24 小时更新 50 条 Issues、50 条 PR，并发布 2 个 Canary 版本，说明迭代和发布节奏很快。与此同时，桌面端重构回归、会话持久化、MCP 连接、托管 Worker、插件兼容性等问题集中出现，当前更适合视为高活跃度、高反馈密度的快速开发阶段，而不是稳定性成熟期。

---

## 1. 今日速览

- 过去 24 小时共有 **50 条 Issues 更新**，其中 **48 条仍开放、2 条关闭**；同时有 **50 条 PR 更新**，其中 **38 条待合并、12 条已合并或关闭**，社区与维护节奏非常活跃。
- 今日发布两个 **Hermes Agent v1.0.0 Canary 构建**，主要反映持续交付状态；现有摘要未提供完整变更日志，因此不宜将单个 Canary 直接视为稳定版功能发布。
- 今日开发重点集中在 **桌面端重构回归修复、托管 Worker 会话持久化、MCP 服务发现、插件目录兼容性、Gateway 队列与 CLI 启动性能**。
- 风险信号主要来自 Desktop：新侧边栏、群聊、远程客户端、会话队列和启动性能均出现回归；同时存在插件目录与 Hermes v1.0.0 不兼容的安全/发布质量问题。
- 综合判断：**项目推进速度很高，功能面扩张明显，但桌面端和 Worker 链路正进入集中“修回归、补可观测性、强约束”阶段。**

---

## 2. 版本发布

### Canary：v1.0.0+canary.20261210T065530Z

- **发布时间：** 2026-12-10
- **版本：** `canary.20261210T065530Z-v1.0.0`
- **Release 页面：** [Hermes Agent Canary 20261210T065530Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261210T065530Z-v1.0.0)

今日较晚发布的 Canary 构建。现有数据仅展示 Hermes Desktop 下载入口，没有完整 Release Notes，无法确认具体功能增量和破坏性变更。

### Canary：v1.0.0+canary.20261210T022429Z

- **发布时间：** 2026-12-10
- **版本：** `canary.20261210T022429Z-v1.0.0`
- **Release 页面：** [Hermes Agent Canary 20261210T022429Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261210T022429Z-v1.0.0)

较早于当日发布的 Canary。同期相关 PR 显示，发布工程正在优化：

- Canary 构建与公证流程，减少 DMG 重复扫描；
- 构建、哈希与 E2E 流程并行化；
- 精简 Linux x64 构建和无关模型下载；
- 尝试将 `llama.cpp` 引擎从桌面安装包中拆出，改为按需安装。

相关 PR：

- [perf(release): cut canary walltime via single-pass DMG notarize, parallel staging, and 6-shard E2E](https://github.com/NousResearch/hermes-agent/pull/167324)
- [perf(bundles): leave llama.cpp engines out of desktop bundles; install on demand](https://github.com/NousResearch/hermes-agent/pull/167266)
- [chore(ci): drop unused stories260K.gguf fetch and clean up Linux x64 staging](https://github.com/NousResearch/hermes-agent/pull/167461)

### 发布与迁移提示

1. **Canary 不宜直接用于生产或关键会话**，尤其是当前存在会话消失、消息未渲染、远程客户端重复消息等问题。
2. 若使用桌面端，建议备份本地会话数据，并在升级前保留可回滚版本。
3. 今日已有报告指出插件目录中的 `epistemic-harness` 版本约束不兼容 Hermes v1.0.0，可能导致默认 `google` 插件无法启用；升级前应检查插件约束：[Issue #166666](https://github.com/NousResearch/hermes-agent/issues/166666)。
4. 若关注 `llama.cpp` 本地模型，测试按需安装方案时需确认目标平台写入权限、首次启动耗时和离线安装能力。

---

## 3. 项目进展

### 3.1 桌面端重构进入集中回归修复阶段

Desktop 新界面自 [#152168](https://github.com/NousResearch/hermes-agent/issues/152168) 成为默认后，问题反馈明显增加。维护者建立了统一追踪器：

- [Desktop redesign — bugs, UX problems and regressions since #152168](https://github.com/NousResearch/hermes-agent/issues/163051)

该 Tracker 今日更新，拥有 9 条评论，是当日最活跃的 Issue 之一。当前反馈集中在：

- 新侧边栏丢失运行中会话指示器；
- 项目目录过多时聊天入口被挤出可视区域；
- 群聊 Stop/Activity、推理信息、图片粘贴和代理数量限制等 UX 问题；
- 远程客户端出现旧消息重复、顺序错乱；
- Telegram 启动的会话在 Projects/Home 中消失。

**推进程度：** 已有针对群聊草稿性能和 WebApp 代理参数同步的修复，但核心 Tracker 仍开放，说明桌面重构尚未达到稳定收敛状态。

相关 PR：

- [perf(desktop): keep the group room composer's draft out of room state](https://github.com/NousResearch/hermes-agent/pull/152472)
- [fix(webapp): sync draft URL when picking a New chat agent](https://github.com/NousResearch/hermes-agent/pull/167196)

### 3.2 托管 Worker 会话持久化得到关键修复

今日 PR：

- [fix(workers): a managed worker keeps every session setting it saves](https://github.com/NousResearch/hermes-agent/pull/167462)

该 PR 针对 Kanban/Codex app-server Worker：

- 防止首个回合后 Worker 因会话配置无法保存而退出；
- 避免重放 reasoning 字段导致模型拒绝；
- 修复 fallback compression 后 `_fallback_probe_at` 未被 Worker sidecar 接受的问题；
- 尝试解决 `codex_thread_id` 无法持久化导致的 `managed_worker_failed`。

它直接关联以下高价值问题：

- [Worker 无法持久化 codex_thread_id](https://github.com/NousResearch/hermes-agent/issues/163120)
- [Managed Worker 在两次 fallback compression 后崩溃](https://github.com/NousResearch/hermes-agent/issues/147857)
- [Benched summary model 永远无法恢复](https://github.com/NousResearch/hermes-agent/issues/158813)

**推进程度：** 这是今日最贴近核心执行可靠性的修复之一，但 PR 尚待合并，实际覆盖面仍需 CI 与回归测试验证。

### 3.3 MCP 与 ACP 服务发现得到针对性修复

- [fix(mcp): allow ACP session tool scopes to reach serving profile MCP servers and policy ledgers](https://github.com/NousResearch/hermes-agent/pull/167455)

该 PR 处理 ACP 客户端在 `session/new` 提供 `mcpServers` 时，临时 `session_tool_scope` 覆盖了 profile 自身 MCP 服务的问题。目标是让：

- 客户端提供的 MCP server；
- serving profile 配置中的 MCP server；
- 对应策略与审计记录；

能够在同一作用域中正确工作。

关联主问题：

- [Config MCP servers report “not connected” in every ACP session whose editor supplies MCP servers](https://github.com/NousResearch/hermes-agent/issues/143502)

**推进程度：** 直接命中当日持续讨论的 P2 问题，修复逻辑清晰，但需关注 profile MCP、临时会话 MCP 与策略账本是否真正解耦。

### 3.4 Skills 安装路径安全加固

- [fix(skills): never install a directory listing as a skill file](https://github.com/NousResearch/hermes-agent/pull/167415)

针对 GitHub Contents API 在请求目录时返回 JSON 列表、而代码将其误当作技能文件安装的问题，计划增加：

- 目录路径识别；
- 目录镜像体积上限；
- 防止将目录索引当作可执行技能内容。

关联安全报告：

- [skills(hub): a directory path installs as its JSON listing, and a mirrored bundle has no size ceiling](https://github.com/NousResearch/hermes-agent/issues/167414)

**推进程度：** 该问题兼具正确性与供应链安全属性，PR 已直接回应 Issue，值得优先合并和补测试。

### 3.5 Gateway 控制读取与桌面发送失败修复

- [fix(gateway): keep bounded control reads off the serial queue](https://github.com/NousResearch/hermes-agent/pull/144701)

目标是避免 `session.control.read` 被慢请求阻塞，从而超过客户端 30 秒 deadline。该改动将控制读取移出串行请求队列，体现 Gateway 从“功能实现”向“可预测响应”演进的趋势。

另有新 Issue 报告 Desktop `session.create` 因冻结请求字段不一致而拒绝发送，但尚未看到明确修复 PR：

- [Desktop session.create refused with “a resumed request_id must carry the same frozen request”](https://github.com/NousResearch/hermes-agent/issues/167404)

### 3.6 CLI 与后台任务性能优化

- [perf(cli): cut redundant startup work](https://github.com/NousResearch/hermes-agent/pull/166859)

目标是移除每次 CLI 启动都执行的冗余检查、解析器构建和 provider import。报告称，在双核主机上可减少约 3 秒启动开销，属于低风险、高收益优化。

- [fix(agent): headless runs deliver background completions, stop identical-call loops, start a lighter gateway](https://github.com/NousResearch/hermes-agent/pull/167342)

针对 headless 编程任务中：

- 后台完成通知未送达；
- 重复工具调用循环；
- Gateway 启动负担过大。

该 PR 仍待合并，若验证充分，可能显著改善自动化 Agent 的任务完成率和成本。

### 3.7 OpenAI 流式内容过滤结果处理

- [fix(agent): never keep content-filtered partial text as the answer](https://github.com/NousResearch/hermes-agent/pull/167458)

该修复避免 Responses API 在 `response.incomplete` 和内容过滤场景下，将部分文本错误地作为助手最终回答或拒绝说明，属于 Provider 适配层的正确性修复。

---

## 4. 社区热点

### 4.1 评论最多的 Issues

| Issue | 评论 | 热点诉求 |
|---|---:|---|
| [Desktop redesign — bugs, UX problems and regressions](https://github.com/NousResearch/hermes-agent/issues/163051) | 9 | 集中治理新版 Desktop 回归，恢复信息架构、运行状态提示和会话可见性 |
| [macOS Chrome bundle-identity collision](https://github.com/NousResearch/hermes-agent/issues/108387) | 9 | 在真实 profile 和当前 main 上稳定复现 Chrome bundle 身份冲突，避免 Dock 操作静默失效 |
| [ACP 会话中 config MCP servers 显示未连接](https://github.com/NousResearch/hermes-agent/issues/143502) | 6 | 修复编辑器提供 MCP 服务时，profile MCP 服务完全不发起连接的集成缺陷 |
| [Desktop redesign tracker：Telegram 会话从 Projects/Home 消失](https://github.com/NousResearch/hermes-agent/issues/157368) | 5 | 保障跨渠道会话索引一致性，避免升级后约 200 个会话不可见 |
| [Lane C：profile、配置值、secrets 重构追踪](https://github.com/NousResearch/hermes-agent/issues/152308) | 5 | 完成配置迁移、终端和 secrets 分层，降低后续维护复杂度 |
| [Pairing 审批回执与首次操作引导](https://github.com/NousResearch/hermes-agent/issues/111641) | 4 | 配对审批后向请求者提供明确回执和可执行的下一步 |
| [Desktop 群聊 UX 缺口](https://github.com/NousResearch/hermes-agent/issues/166727) | 4 | 恢复 Stop/Activity、推理展示、群聊图片粘贴和多代理体验 |
| [clarify choice cards 90 秒超时失效](https://github.com/NousResearch/hermes-agent/issues/155718) | 4 | 用户离开数分钟后仍应能完成选择，避免交互选项自动消失 |
| [Desktop 远程客户端旧回复重复、乱序](https://github.com/NousResearch/hermes-agent/issues/158293) | 4 | 保证长会话 transcript 的顺序与幂等性 |

### 4.2 讨论与迭代最集中的 PRs

- [feat(catalog): add Multi Chat Web Dashboard plugin](https://github.com/NousResearch/hermes-agent/pull/149251)  
  处于长期评审阶段。今日更新说明已根据评审意见调整版本门控和 PTY 状态接口依赖，说明插件生态正从“能加载”转向“可维护、可公开集成”。

- [feat(dashboard): add a read-only GET /api/pty/status](https://github.com/NousResearch/hermes-agent/pull/164561)  
  为仅附加的客户端提供只读 PTY 状态查询，避免为了判断连接状态而意外创建新 PTY。

- [fix(workers): a managed worker keeps every session setting it saves](https://github.com/NousResearch/hermes-agent/pull/167462)  
  今日最关键的稳定性 PR，直接关联多个 Worker 崩溃和持久化故障。

- [fix(mcp): allow ACP session tool scopes to reach serving profile MCP servers](https://github.com/NousResearch/hermes-agent/pull/167455)  
  针对 MCP 作用域合并逻辑，属于核心工具链可用性修复。

- [perf(cli): cut redundant startup work](https://github.com/NousResearch/hermes-agent/pull/166859)  
  关注 CLI 日常使用延迟，属于易落地、用户可直接感知的优化。

- [catalog: add IdentyClaw auth, webhooks+A2A, and presence](https://github.com/NousResearch/hermes-agent/pull/164051)  
  反映插件目录向身份、Webhook、A2A 和 Presence 扩展的方向。

### 4.3 热点背后的共性诉求

1. **会话必须是可靠事实来源。** 用户担心会话消失、消息不展示、旧回复重复、冻结请求不一致。
2. **新版 Desktop 不能牺牲可发现性。** 状态、项目、会话和上下文指标不能因侧边栏改版而消失。
3. **工具连接必须可解释。** “未连接但完全不尝试”比直接报错更令人困惑。
4. **Agent 应完成动作而非只宣布计划。** 用户希望“执行成功/失败/等待确认”都有明确状态。
5. **插件和配置应具备可发现性与兼容性。** 设置项不应依赖阅读源码，插件约束也必须与当前核心版本一致。

---

## 5. Bug 与稳定性

以下按潜在影响和发生频率排序。由于多数 Issue 尚未附合并后的 fix PR，“修复状态”按当前仓库中可见的直接关联 PR 判断。

### P0 / 安全与核心执行风险

暂无明确 P0，但以下安全/核心链路问题应按最高优先级处理：

1. **Skills 目录被错误安装为 JSON 文件，且镜像无大小上限**  
   - Issue：[skills(hub): a directory path installs as its JSON listing](https://github.com/NousResearch/hermes-agent/issues/167414)
   - Fix PR：[fix(skills): never install a directory listing as a skill file](https://github.com/NousResearch/hermes-agent/pull/167415)
   - 状态：**已有直接修复 PR，待合并**
   - 风险：可能造成无效技能安装、异常内容执行或资源消耗。

2. **Agent 只宣布计划便结束回合，造成静默停工**  
   - Issue：[Agent ends its turn on a plan announcement instead of acting](https://github.com/NousResearch/hermes-agent/issues/167188)
   - Fix PR：当前数据中**未见直接对应 PR**
   - 风险：自动化任务表面返回成功，实际没有完成任务，属于高影响 Agent 可靠性问题。

3. **托管 Worker 无法持久化关键会话字段并崩溃**  
   - Issues：[codex_thread_id 无法保存](https://github.com/NousResearch/hermes-agent/issues/163120)、[fallback compression 后 Worker 崩溃](https://github.com/NousResearch/hermes-agent/issues/147857)、[summary model 永不恢复](https://github.com/NousResearch/hermes-agent/issues/158813)
   - Fix PR：[fix(workers): a managed worker keeps every session setting it saves](https://github.com/NousResearch/hermes-agent/pull/167462)
   - 状态：**已有综合修复 PR，待合并**

### P1 / 高影响功能回归

数据中的严重级别主要为 P2，但以下问题从产品影响看可视为高优先级：

1. **Desktop 升级后大量会话从 Projects/Home 消失**  
   - Issue：[Telegram-started sessions vanish from Projects view](https://github.com/NousResearch/hermes-agent/issues/157368)
   - Fix PR：**未见直接对应 PR**
   - 影响：涉及约 200 个会话可见性，属于严重数据可发现性回归。

2. **运行回合中排队的消息已送达模型，却不显示在 transcript**  
   - Issue：[A message queued during a running turn is persisted as active=0 and never rendered](https://github.com/NousResearch/hermes-agent/issues/167090)
   - Fix PR：**未见直接对应 PR**
   - 影响：用户无法确认消息是否发送，造成重复操作或任务状态误判。

3. **远程客户端旧回复重复并乱序**  
   - Issue：[Desktop remote clients can still render older replies duplicated out of order](https://github.com/NousResearch/hermes-agent/issues/158293)
   - Fix PR：**未见直接对应 PR**
   - 影响：破坏长会话可信度，可能导致用户误读最新状态。

4. **Windows 远程 OAuth Gateway 睡眠唤醒后陷入 401 循环**  
   - Issue：[Windows Desktop stuck in 401 no_cookie loop after sleep/wake](https://github.com/NousResearch/hermes-agent/issues/152661)
   - Fix PR：**未见直接对应 PR**
   - 影响：必须重启应用恢复，属于典型远程桌面可靠性故障。

5. **Desktop `session.create` 因冻结请求不一致拒绝发送**  
   - Issue：[session.create refused with frozen request error](https://github.com/NousResearch/hermes-agent/issues/167404)
   - Fix PR：**未见直接对应 PR**
   - 影响：发送消息在模型调用前即失败，而且错误没有指出分歧字段。

### P2 / 明确可复现的功能与性能问题

- **ACP 场景下 config MCP servers 不连接**：[Issue #143502](https://github.com/NousResearch/hermes-agent/issues/143502)  
  对应修复：[PR #167455](https://github.com/NousResearch/hermes-agent/pull/167455)，**待合并**。

- **clarify 多选卡片 90 秒后自动失效**：[Issue #155718](https://github.com/NousResearch/hermes-agent/issues/155718)  
  暂无直接修复 PR。

- **macOS Chrome bundle identity 冲突，Dock 操作静默无效**：[Issue #108387](https://github.com/NousResearch/hermes-agent/issues/108387)  
  长期存在且跨版本复现，暂无直接修复 PR。

- **Gateway SSE `tool.completed` 的 preview 为空**：[Issue #144404](https://github.com/NousResearch/hermes-agent/issues/144404)  
  API 客户端无法获得工具输出，暂无直接修复 PR。

- **Desktop 冷启动同步阻塞约 6.8 秒**：[Issue #140492](https://github.com/NousResearch/hermes-agent/issues/140492)  
  与今日 macOS 启动慢反馈相互印证：[Issue #167460](https://github.com/NousResearch/hermes-agent/issues/167460)。

- **每次键入触发全页样式重算，输入延迟 0.1–0.6 秒**：[Issue #154748](https://github.com/NousResearch/hermes-agent/issues/154748)  
  无直接修复 PR。

- **远程文件面板把符号链接目录识别为文件**：[Issue #98163](https://github.com/NousResearch/hermes-agent/issues/98163)  
  无直接修复 PR。

- **插件目录约束与 Hermes v1.0.0 不兼容**：[Issue #166666](https://github.com/NousResearch/hermes-agent/issues/166666)  
  会连带阻止默认 `google` 插件启用；暂无直接修复 PR。

- **未知视频模型 family 静默回退到 pixverse-v6**：[Issue #167402](https://github.com/NousResearch/hermes-agent/issues/167402)  
  配置拼写错误不会报错，可能调用错误模型并产生费用；暂无直接修复 PR。

### 已关闭问题

- **Telegram 非超时 NetworkError 可能导致重复发送**：[Issue #64238](https://github.com/NousResearch/hermes-agent/issues/64238)  
  今日关闭，说明相关重复消息保护或幂等处理可能已完成；但当前摘要未给出对应 PR/提交，建议在下一期核对具体实现是否覆盖“请求可能已到达服务端”的不确定状态。

- **Android 移动端葡萄牙语语音被转写为英语**：[Issue #155264](https://github.com/NousResearch/hermes-agent/issues/155264)  
  今日关闭，表明移动端 STT 语言选择路径已得到处理。

---

## 6. 功能请求与路线图信号

### 6.1 Pairing 审批回执与首次操作引导

- Issue：[feat(pairing): deliver an approval receipt and guide the first operator](https://github.com/NousResearch/hermes-agent/issues/111641)
- 诉求：审批完成后，通过请求者所在渠道发送包含用户身份和成功状态的回执，并提供下一步操作说明。
- **路线图判断：较高概率纳入近期版本。** 所需字段已经存在，改动边界明确，属于低成本、高可见度的体验补全。

### 6.2 Hermes 设置项可发现性

- Issue：[Make supported Hermes settings discoverable without reading source](https://github.com/NousResearch/hermes-agent/issues/159775)
- 诉求：提供配置项目录、搜索和行为说明，让用户可以从“我想实现什么”反查配置键。
- **路线图判断：中高概率。** 当前 Desktop settings、配置和插件生态正在扩张，配置发现层很可能成为下一阶段基础设施。

### 6.3 Multi Chat Web Dashboard 插件

- PR：[feat(catalog): add Multi Chat Web Dashboard plugin](https://github.com/NousResearch/hermes-agent/pull/149251)
- 诉求：通过插件提供多聊天 Web Dashboard，并提供只读 PTY 状态检测。
- 配套 PR：[feat(dashboard): add a read-only GET /api/pty/status](https://github.com/NousResearch/hermes-agent/pull/164561)
- **路线图判断：中高概率进入插件目录。** 评审意见已得到回应，但需等待上游状态接口可用。

### 6.4 身份、Webhook、A2A 与 Presence 扩展

- PR：[catalog: add IdentyClaw auth, webhooks+A2A, and presence](https://github.com/NousResearch/hermes-agent/pull/164051)
- 诉求：通过插件目录引入身份认证、Webhook、A2A 通信和在线状态能力。
- **路线图判断：适合作为插件生态路线，而非立即并入核心。** 核心价值可能更多来自“插件接口标准化”和目录治理。

### 6.5 clarify 交互不应自动超时

- Issue：[Choice cards expire on the default 90s timeout](https://github.com/NousResearch/hermes-agent/issues/155718)
- 诉求：等待用户选择时保持卡片开放，不因默认 90 秒超时失效。
- **路线图判断：中等概率。** 涉及会话生命周期、超时策略和 agent 状态机，预计需要产品语义确认，而不是单纯修改默认值。

### 6.6 Desktop 群聊能力完善

- Issue：[Desktop group-chat UX gaps](https://github.com/NousResearch/hermes-agent/issues/166727)
- 诉求：恢复 Stop/Activity、推理信息、图片粘贴，提升群聊代理上限并改善嵌套项目展示。
- **路线图判断：中高概率。** 群聊已是当前 Desktop 的核心使用场景，相关体验大概率进入重构后的稳定迭代。

---

## 7. 用户反馈摘要

### 7.1 真实使用场景

- 用户在 **Windows 与 macOS 桌面端**使用远程 Gateway，并涉及 OAuth 认证、休眠唤醒和多会话管理。
- 部分用户依赖 **Telegram 作为消息入口**，并通过 Desktop 的 Projects/Home 管理大量会话；升级后约 200 个会话不可见。
- 用户使用 **ACP 客户端和编辑器提供的 MCP servers**，同时保留 profile 级 MCP 配置；当前作用域隔离破坏了服务发现。
- 用户通过 **Kanban/Codex app-server** 运行长期 Agent 任务，依赖 `codex_thread_id`、模型配置和 fallback 状态跨回合保存。
- 用户在 Windows 低端工作站上频繁键入，发现每次输入都会触发全页重排，影响长会话写作。
- 插件用户同时使用 Skills Hub、视频生成和 Google 相关插件，对模型 ID 拼写错误、目录安装和版本约束非常敏感。

### 7.2 主要痛点

1. **状态不可见**：消息已进入模型但不显示、会话存在但不出现在 Projects、运行状态指示器消失。
2. **数据可信度不足**：旧回复重复、冻结请求字段漂移、用户无法判断哪一条是最新状态。
3. **连接失败缺少解释**：MCP 显示“未连接”且没有任何连接尝试；未知视频模型静默使用其他模型。
4. **升级后回归明显**：Desktop 新设计虽已默认启用，但旧用户最常用的会话、项目和群聊工作流受到破坏。
5. **自动化任务可能“假完成”**：Agent 只输出计划就停止，Worker 保存配置失败后崩溃，用户难以判断后台任务是否真正完成。

### 7.3 满意与积极信号

- 用户持续提交带有复现步骤、环境版本、提交哈希和测量数据的报告，说明社区参与质量较高。
- Desktop 重构 Tracker 会逐条在当前 `main` 上验证，再决定是否标记 Resolved，降低了“仅凭旧版本报告”的噪声。
- 配置与 secrets 重构的四项主要迁移步骤已合并：[Issue #152308](https://github.com/NousResearch/hermes-agent/issues/152308)，说明底层架构重构仍有实质进展。
- PR #167462 直接覆盖多个 Worker 故障，显示维护者正在从逐点症状修复转向统一持久化模型。
- Canary 发布工程正在并行化、公证化和精简依赖，说明团队也在改善发布质量与反馈速度。

### 7.4 不满意点

- 错误信息经常不够可操作，例如 `session.create` 只报告冻结请求不一致，不指出具体分歧字段。
- 自动超时、隐藏队列消息、静默模型回退都属于“系统替用户做决定但没有告知”的设计问题。
- 多版本、多渠道（Desktop、WebApp、Telegram、Mobile）之间的会话状态一致性不足，用户难以建立统一心智模型。

---

## 8. 待处理积压

### 8.1 长期存在且影响基础链路的 Issue

1. **macOS Chrome bundle identity 冲突**  
   - [Issue #108387](https://github.com/NousResearch/hermes-agent/issues/108387)  
   - 创建于 2026-09-11，涉及真实 profile 和当前 main 仍可复现。  
   - **建议：** 作为浏览器工具长期 P2 专项，补充 Chrome bundle 元数据检查、静默 no-op 日志和 Dock 启动回归测试。

2. **Gateway SSE `tool.completed` preview 为空**  
   - [Issue #144404](https://github.com/NousResearch/hermes-agent/issues/144404)  
   - 创建于 2026-10-25，直接影响 API 客户端观察工具执行结果。  
   - **建议：** 明确 preview 的版本兼容策略，并补充 OpenAI Responses、Gateway event 和 Desktop 消费端测试。

3. **远程文件面板符号链接目录误判**  
   - [Issue #98163](https://github.com/NousResearch/hermes-agent/issues/98163)  
   - 创建于 2026-08-29，属于文件 API 的长期边界条件问题。  
   - **建议：** 统一文件列表与读取接口的路径类型语义，并覆盖 Unix symlink、Windows junction 和安全限制。

4. **ACP MCP 服务未连接**  
   - [Issue #143502](https://github.com/NousResearch/hermes-agent/issues/143502)  
   - 创建于 2026-10-23。已有直接修复 PR，但应尽快完成集成测试，避免只验证配置 MCP 而遗漏策略账本。

5. **Windows 睡眠唤醒后的 OAuth 401 循环**  
   - [Issue #152661](https://github.com/NousResearch/hermes-agent/issues/152661)  
   - 创建于 2026-11-10，长期影响远程桌面用户。  
   - **建议：** 增加休眠恢复、token 刷新、cookie 缺失和 gateway 重连的状态机测试。

### 8.2 长期开放的 PR

- [PR #149251：Multi Chat Web Dashboard plugin](https://github.com/NousResearch/hermes-agent/pull/149251)  
  自 2026-11-05 起开放，已回应评审，但依赖上游状态接口，跨度过长。

- [PR #144701：Gateway bounded control reads off the serial queue](https://github.com/NousResearch/hermes-agent/pull/144701)  
  自 2026-10-25 起开放，直接关系 Gateway 30 秒超时问题，应明确合并阻塞点。

- [PR #164561：read-only GET /api/pty/status](https://github.com/NousResearch/hermes-agent/pull/164561)  
  自 2026-12-05 起开放，是插件和 Dashboard 的公共接口基础。

- [PR #164051：IdentyClaw auth、webhooks、A2A、presence](https://github.com/NousResearch/hermes-agent/pull/164051)  
  自 2026-12-04 起开放，涉及 monorepo pin 和目录治理，需确认依赖版本及供应链固定方式。

- [PR #159810：actions-minor-patch 依赖组更新](https://github.com/NousResearch/hermes-agent/pull/159810)  
  自 2026-11-24 起开放且仍在 rebase，涉及 8 个更新，应避免长期滞留扩大合并风险。

### 8.3 维护者优先建议

1. **先冻结 Desktop 新 UI 的进一步扩张**，集中关闭 [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) 中的会话可见性、运行状态和消息队列回归。
2. **优先合并并验证 Worker 持久化修复**：[PR #167462](https://github.com/NousResearch/hermes-agent/pull/167462)。
3. **优先处理 ACP/MCP 作用域修复**：[PR #167455](https://github.com/NousResearch/hermes-agent/pull/167455)。
4. **提升插件目录约束测试质量**，避免再次出现插件与核心版本不兼容：[Issue #166666](https://github.com/NousResearch/hermes-agent/issues/166666)。
5. **为 Canary 建立阻断级回归清单**：至少覆盖会话迁移、消息入队、远程回复顺序、MCP 连接、Worker 持久化和 OAuth 睡眠恢复。
6. **给低信息量错误补充可操作字段**，例如冻结请求分歧字段、未知模型 family、ACP MCP 未连接原因。

---

## 结论

Hermes Agent 正处于 **v1.0.0 后的高强度工程收敛期**。今日活跃度很高，核心 Worker、MCP、Skills、Gateway 和 CLI 均有明确修复推进；但 Desktop 重构带来的回归面明显大于单点缺陷数量，尤其集中在会话可见性、消息一致性和远程连接恢复。

**健康度评级：中高，但稳定性承压。**  
若下一阶段能优先完成 Worker 持久化、MCP 作用域、Desktop 会话一致性三项修复，并强化 Canary 回归门禁，项目将更有条件从“功能快速扩张”转向“可长期托管、可审计、可稳定自动化”的阶段。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报

**日期：2026-12-10**  
**数据窗口：过去 24 小时**  
**仓库：** [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman)

---

## 1. 今日速览

- 过去 24 小时共有 **1 条活跃 Issue、50 条更新的 Pull Request**，其中 **23 条 PR 仍待合并、27 条已合并或关闭**，开发活动非常密集。
- 今日没有发布新版本，因此没有可确认的正式版本发布或迁移公告。
- 本轮变更主要集中于 **沙箱与权限控制、会话安全、隐私模式、路径隔离、代理执行稳定性、可观测性及安装脚本健壮性**，显示项目正从功能扩张转向安全边界和运行可靠性加固。
- 唯一新增 Issue 聚焦 hosted relay 在模块关闭未确认时仍可能继续输出，属于 **待修复的异步生命周期问题**；相关修复已由 PR [#8802](https://github.com/tinyhumansai/openhuman/pull/8802) 推进。
- 整体健康度评估：**开发活跃度高，安全与稳定性投入明显，但待合并 PR 数量较多，且缺少新版本发布，集成、验证与发布节奏值得关注。**

---

## 2. 版本发布

过去 24 小时内 **无新版本发布**，暂无需要说明的更新内容、破坏性变更或迁移事项。

---

## 3. 项目进展

### 3.1 沙箱与权限边界

- **[#8838](https://github.com/tinyhumansai/openhuman/pull/8838) — 沙箱代理禁止创建及运行 shell 定时任务**  
  处于开放状态。沙箱模式的 agent 不再能通过 `cron_add`、`cron_update`、`cron_run` 和 `schedule` 等入口创建、修改目标或强制运行 shell 作业，强化了“沙箱运行不得突破执行边界”的约束。

- **[#8847](https://github.com/tinyhumansai/openhuman/pull/8847) — 从“始终允许”列表移除工具时同步撤销授权**  
  处于开放状态。删除工具后，TinySecurity 中对应的整项授权也会被撤销，后续调用将重新触发审批，且重启后不会保留幽灵授权。

- **[#8808](https://github.com/tinyhumansai/openhuman/pull/8808) — 下载、导出、索引及 box-source 路径限制**  
  已关闭。下载拒绝链接型 downloads 目录，导出和托管目录索引也避免通过符号链接写出根目录，降低任意文件覆盖和路径穿越风险。

- **[#8809](https://github.com/tinyhumansai/openhuman/pull/8809) — Agent 绑定 flow 保持独立 agent 与 memory 根目录**  
  处于开放状态。保存、校验和运行阶段均限制 flow 只能引用自身所属 agent，flow memory 及相关工具、运行摘要和删除清理继续使用隔离的 memory 根目录。

### 3.2 会话、身份与认证安全

- **[#8840](https://github.com/tinyhumansai/openhuman/pull/8840) — 会话凭据只发送给签发它的后端**  
  处于开放状态。托管聊天、embeddings 和模型列表仅在目标端点与签发 origin 一致时携带 session；跨后端使用将返回 `SESSION_BACKEND_MISMATCH`，避免凭据被错误复用。

- **[#8841](https://github.com/tinyhumansai/openhuman/pull/8841) — 重新登录后保留账户聊天记录**  
  处于开放状态。登出后再登录不再清空账户会话历史，同时仍只清理登录前匿名工作区，避免新账户继承临时线程。

- **[#8787](https://github.com/tinyhumansai/openhuman/pull/8787) — 用户 ID 限定为单一路径段**  
  已关闭。用户 ID 用于目录和 active-user 标记前必须符合单路径段要求，减少路径注入及不同用户数据混淆风险；认证回调也强化了 nonce 校验。

### 3.3 隐私、遥测与数据处理

- **[#8836](https://github.com/tinyhumansai/openhuman/pull/8836) — Rust Sentry 遵循 analytics 设置**  
  处于开放状态。Rust 端 Sentry 仅在用户启用 analytics 时发送错误、事务和会话事件；配置加载或开关变更后即时生效。

- **[#8806](https://github.com/tinyhumansai/openhuman/pull/8806) — local-only 模式覆盖更多 embedding 提供方**  
  已关闭。在 `[privacy] mode = "local_only"` 下，托管服务、OpenAI、Voyage、Cohere、自定义非 loopback 端点及非本机 Ollama 等远程 embedding 服务将被拒绝，并提示改用本地 Ollama；loopback 服务不受影响。

### 3.4 Agent、附件与执行稳定性

- **[#8846](https://github.com/tinyhumansai/openhuman/pull/8846) — 按字节识别图片并正确处理限制和工具结果标记**  
  已关闭。仅当 PNG、JPEG、WebP、GIF 或 BMP 签名有效时才按图片存储；无法再识别的图片使用占位文本回放，工具结果标记也继续按文本处理。

- **[#8842](https://github.com/tinyhumansai/openhuman/pull/8842) — 子 Agent 工具输出经过输入安全筛查**  
  已关闭。原生 sub-agent 产生的工具结果在进入模型前经过与 hosted root turn 相同的输入筛查；取消运行也会终止待授权工具调用。

- **[#8848](https://github.com/tinyhumansai/openhuman/pull/8848) — 每轮所有模型调用统一应用支出限制**  
  处于开放状态。Sub-agent 的额度检查点、grounded close 和 required-output 修复均纳入当前 turn 的 token 预算与 dispatch admission，`action = "refuse"` 的预算策略也会在每次模型调用前检查。

### 3.5 Hosted relay 与渠道运行时

- **[#8802](https://github.com/tinyhumansai/openhuman/pull/8802) — 按账户共享 hosted relay callback runtime**  
  处于开放状态。同一账户的 hosted relay turn 共享单一 TinyChannels callback runtime，以 turn ID 隔离回调，并在输出槽位和模块预算耗尽时等待可用槽位。

该 PR 与今日唯一新增 Issue [#8851](https://github.com/tinyhumansai/openhuman/issues/8851) 直接相关：今日 Issue 暴露了有界重试耗尽后，模块清理尚未完成但 turn slot 已释放的问题；PR 提供了运行时与槽位共享方面的配套改进。

### 3.6 可观测性与构建工具

- **[#8854](https://github.com/tinyhumansai/openhuman/pull/8854) — 修复 OTLP 部分失败判定及 API Key 凭据支持**  
  处于开放状态。修复 `rejectedSpans` 为正但没有 `errorMessage` 时被静默接受的问题，并允许使用 ApiKey 凭据推送 span。该 PR 关联并修复 Issue [#8728](https://github.com/tinyhumansai/openhuman/issues/8728)。

- **[#8852](https://github.com/tinyhumansai/openhuman/pull/8852) — Windows 兼容 CI 取消脚本**  
  处于开放状态。Windows 下不再直接执行 `.sh` 文件，而是通过 Bash 调用，或回退到 Cargo，修复 `ENOENT` / `EINVAL`。

- **[#8801](https://github.com/tinyhumansai/openhuman/pull/8801) — 隔离 Python helper 并修正 CLI tarball 所有权**  
  处于开放状态。安装脚本使用 `python3 -I` 隔离当前目录模块和 `PYTHON*` 环境变量，发布 tarball 中所有条目统一记录 numeric uid/gid 0，降低构建账户信息泄漏和环境污染风险。

- **[#8738](https://github.com/tinyhumansai/openhuman/pull/8738) — 将 controller schema 迁移至所属领域**  
  处于开放状态，始于 11 月 16 日。搜索、Composio、run ledger、triage 和 registry 等 controller schema 被移入对应 domain，属于较大规模的架构整理。

### 3.7 界面体验

- **[#8853](https://github.com/tinyhumansai/openhuman/pull/8853) — 调整设置引导提示位置**  
  处于开放状态。设置栏 tooltip 改为 `right-start`，避免在窗口顶部被裁切，修复 guided tour 第 4 步的显示问题，关联 Issue [#8760](https://github.com/tinyhumansai/openhuman/issues/8760)。

### 进展评估

今日已关闭的 PR 覆盖隐私、路径安全、附件处理、子 Agent 审查、路由稳定性及用户 ID 校验等关键领域；另有大量 PR 尚在开放状态。**功能建设继续推进，安全性和一致性显著增强，但 23 条待合并 PR 意味着大量改进尚未形成稳定发布，版本发布节奏偏慢。**

---

## 4. 社区热点

> 当前数据中的所有 Issue 和 PR 均显示 **0 条评论、0 个点赞**，且没有提供其他 reaction 统计。因此无法按真实评论热度排序，以下按技术影响与当日关注度整理。

### 4.1 Hosted relay 关闭生命周期问题

- Issue：[#8851](https://github.com/tinyhumansai/openhuman/issues/8851)  
  **诉求：** 当模块的 `Close` 在有界重试内未获确认时，host 应明确告知关闭仍处于 pending 状态，而不是仅释放 turn slot 后让模块输出继续存活。  
  **背后需求：** 生命周期状态需要可观测、可追踪，并避免“资源已释放但异步清理仍在运行”的竞态。

### 4.2 大规模 Core schema 重构

- PR：[#8738](https://github.com/tinyhumansai/openhuman/pull/8738)  
  **诉求：** 将 controller schema 迁移到其所属领域，改善模块边界和长期维护性。  
  **背后需求：** 项目正在强化 Rust core 的领域划分；此类重构影响面广，是后续功能稳定性的基础，但合并风险和回归测试成本较高。

### 4.3 Hosted relay 共享运行时

- PR：[#8802](https://github.com/tinyhumansai/openhuman/pull/8802)  
  **诉求：** 同一账户共享 relay callback runtime，同时通过 turn ID 隔离回调，并控制输出槽位与模块预算。  
  **背后需求：** 提升托管多轮运行时的资源利用率，同时避免不同 turn 之间输出串线和并发过载。

### 4.4 全轮次预算限制

- PR：[#8848](https://github.com/tinyhumansai/openhuman/pull/8848)  
  **诉求：** 将 sub-agent 内部模型调用也纳入 turn 级 token budget 和策略检查。  
  **背后需求：** 控制递归代理与修复调用造成的成本失控，确保预算策略对所有模型调用一致生效。

### 4.5 Shell 定时任务沙箱绕过修复

- PR：[#8838](https://github.com/tinyhumansai/openhuman/pull/8838)  
  **诉求：** 沙箱 agent 不能通过 scheduler tools 创建、修改或运行 shell job。  
  **背后需求：** 消除“当前运行受沙箱限制，但可先注册持久化 shell 作业再执行”的潜在绕过路径。

---

## 5. Bug 与稳定性

### 严重

#### 1. Hosted relay 的关闭确认与 turn slot 生命周期竞态

- Issue：[#8851](https://github.com/tinyhumansai/openhuman/issues/8851)
- **状态：** 开放，暂无评论。
- **风险：** 有界重试耗尽后，host 可能已经释放 turn slot，但模块的渐进式清理仍在执行，模块输出可能在 slot 释放后继续活动。
- **影响：** 可能造成资源状态不一致、输出迟到或跨轮次泄漏。
- **已有修复 PR：** **部分有**。  
  [#8802](https://github.com/tinyhumansai/openhuman/pull/8802) 正在处理共享 runtime 与槽位等待机制，但 Issue 摘要要求的“明确报告 close 仍 pending”是否完整落地，仍需结合 diff 和测试确认。

### 高

#### 2. OTLP 正数 rejectedSpans 被静默接受

- 关联 PR：[#8854](https://github.com/tinyhumansai/openhuman/pull/8854)
- **状态：** 已有开放 PR 修复，关联 Issue [#8728](https://github.com/tinyhumansai/openhuman/issues/8728)。
- **风险：** 上报端收到 `rejectedSpans > 0` 且没有 `errorMessage` 时会错误地视为成功，造成 span 静默丢失、遥测数据不完整。

#### 3. Agent flow 的 agent/memory 归属约束

- PR：[#8809](https://github.com/tinyhumansai/openhuman/pull/8809)
- **状态：** 已有开放修复。
- **风险：** 错误绑定可能让 flow 调用不属于自身的 agent，或使 flow memory 写入错误根目录，造成数据隔离和权限边界问题。

#### 4. 子 Agent 工具输出缺少统一输入筛查

- PR：[#8842](https://github.com/tinyhumansai/openhuman/pull/8842)
- **状态：** 已关闭。
- **风险：** 原生 sub-agent 工具结果若绕过 hosted root turn 的筛查路径，可能扩大不可信内容进入模型的路径；取消时待授权调用也可能悬空。

### 中

#### 5. 跨后端 session 凭据使用

- PR：[#8840](https://github.com/tinyhumansai/openhuman/pull/8840)
- **状态：** 已有开放修复。
- **风险：** 会话 credential 被发送给非签发后端，可能导致会话被错误接受或扩大凭据暴露面。

#### 6. 沙箱 agent 创建 shell cron job

- PR：[#8838](https://github.com/tinyhumansai/openhuman/pull/8838)
- **状态：** 已有开放修复。
- **风险：** 可通过定时任务入口绕开当前沙箱执行约束。

#### 7. 路径跟随符号链接导致越界写出

- PR：[#8808](https://github.com/tinyhumansai/openhuman/pull/8808)
- **状态：** 已关闭。
- **风险：** 下载、导出、托管目录索引或 box-source 操作可能通过链接覆盖目标目录外文件。

#### 8. local-only 模式对远程 embedding 的覆盖不完整

- PR：[#8806](https://github.com/tinyhumansai/openhuman/pull/8806)
- **状态：** 已关闭。
- **风险：** 隐私模式下仍可能把文本发送到托管或非 loopback embedding 服务，违背用户的本地处理预期。

#### 9. 移除工具后“始终允许”授权仍然有效

- PR：[#8847](https://github.com/tinyhumansai/openhuman/pull/8847)
- **状态：** 已有开放修复。
- **风险：** 用户已从设置中移除工具，持久化授权却未撤销，导致后续调用绕过审批。

#### 10. 重新登录清空账户聊天记录

- PR：[#8841](https://github.com/tinyhumansai/openhuman/pull/8841)
- **状态：** 已有开放修复。
- **影响：** 属于数据可用性回归，用户可能误以为聊天记录丢失。

### 低

#### 11. Rust Sentry 未遵循 analytics 开关

- PR：[#8836](https://github.com/tinyhumansai/openhuman/pull/8836)
- **状态：** 已有开放修复。
- **影响：** 在关闭 analytics 后，Rust 端仍可能继续发送错误、事务和会话事件。

#### 12. 图片附件误判、零限制失效及工具标记类型异常

- PR：[#8846](https://github.com/tinyhumansai/openhuman/pull/8846)
- **状态：** 已关闭。
- **影响：** 非图片文件可能被误当图片处理，零值限制可能无法正确表达“禁止”，工具结果标记可能无法按文本回放。

#### 13. Windows 无法直接执行 CI 取消 shell 脚本

- PR：[#8852](https://github.com/tinyhumansai/openhuman/pull/8852)
- **状态：** 已有开放修复，关联 Issue [#8750](https://github.com/tinyhumansai/openhuman/issues/8750)。
- **影响：** Windows 本地或 CI 辅助脚本可能以 `ENOENT` / `EINVAL` 失败。

#### 14. 设置引导 tooltip 被裁切

- PR：[#8853](https://github.com/tinyhumansai/openhuman/pull/8853)
- **状态：** 已有开放修复，关联 Issue [#8760](https://github.com/tinyhumansai/openhuman/issues/8760)。
- **影响：** 引导流程部分提示不可见，主要影响新手体验。

---

## 6. 功能请求与路线图信号

### 6.1 Hosted relay 生命周期状态可观测性

- 来源：[#8851](https://github.com/tinyhumansai/openhuman/issues/8851)
- **信号：** 项目需要让模块关闭状态从“有界重试失败”升级为可区分、可追踪的状态，而不是仅依赖 slot 释放。
- **路线图判断：** **近期纳入概率较高。**  
  已有 [#8802](https://github.com/tinyhumansai/openhuman/pull/8802) 配套推进，可能作为 hosted relay 稳定性补丁进入后续版本；但具体是否包含状态回报仍需确认。

### 6.2 更严格且统一的 agent 安全与预算策略

- 来源：[#8838](https://github.com/tinyhumansai/openhuman/pull/8838)、[#8847](https://github.com/tinyhumansai/openhuman/pull/8847)、[#8848](https://github.com/tinyhumansai/openhuman/pull/8848)
- **信号：** 安全策略正从单点检查扩展为覆盖 scheduler、授权、sub-agent 和所有模型调用。
- **路线图判断：** **高概率进入近期版本。**  
  这些变更共同构成可控 agent 执行基础，优先级明显高于普通体验优化。

### 6.3 本地优先与隐私模式

- 来源：[#8806](https://github.com/tinyhumansai/openhuman/pull/8806)、[#8836](https://github.com/tinyhumansai/openhuman/pull/8836)
- **信号：** 用户选择关闭 analytics 或启用 local-only 后，应在 embedding、遥测及各类后端调用中一致生效。
- **路线图判断：** **近期纳入概率较高。**  
  已有对应实现 PR，后续版本宜以隐私行为一致性作为验收标准。

### 6.4 Core 领域化架构重构

- 来源：[#8738](https://github.com/tinyhumansai/openhuman/pull/8738)
- **信号：** 继续强化 Rust core 的 domain ownership，减少 controller、schema 与业务模块之间的交叉依赖。
- **路线图判断：** **属于中期工程路线。**  
  可能分批合入而非一次性进入稳定版本，需要重点关注回归范围和迁移完整性。

### 6.5 用户身份与数据连续性

- 来源：[#8840](https://github.com/tinyhumansai/openhuman/pull/8840)、[#8841](https://github.com/tinyhumansai/openhuman/pull/8841)、[#8787](https://github.com/tinyhumansai/openhuman/pull/8787)
- **信号：** 身份边界与账户数据连续性成为同一轮建设重点：防止 session 跨后端使用，同时保证登出再登录不丢聊天记录。
- **路线图判断：** **近期纳入概率高。**  
  涉及认证和用户数据，修复优先级较高。

### 6.6 可观测性可靠性与凭据兼容

- 来源：[#8854](https://github.com/tinyhumansai/openhuman/pull/8854)
- **信号：** OTLP 部分失败不能再被当作成功，同时需要兼容 API Key 凭据。
- **路线图判断：** **近期纳入概率高。**  
  属于明确缺陷修复，适合快速合并和发布。

---

## 7. 用户反馈摘要

### 已确认的用户痛点

1. **托管 relay 的关闭状态不可见**  
   [#8851](https://github.com/tinyhumansai/openhuman/issues/8851) 表明用户需要知道模块是否真正关闭，而不只是知道 host 已停止等待。

2. **隐私设置与实际遥测行为不一致**  
   [#8836](https://github.com/tinyhumansai/openhuman/pull/8836) 和 [#8806](https://github.com/tinyhumansai/openhuman/pull/8806) 指向同一诉求：关闭 analytics 或选择 local-only 后，数据不应再离开用户预期的信任边界。

3. **账户聊天在重新登录后丢失**  
   [#8841](https://github.com/tinyhumansai/openhuman/pull/8841) 反映用户对会话连续性的基本期待——退出登录不应等于清空账户历史。

4. **工具移除后仍自动获批**  
   [#8847](https://github.com/tinyhumansai/openhuman/pull/8847) 表明授权管理不仅要隐藏工具，还要真正撤销已有权限，否则用户设置无法表达实际意图。

5. **沙箱边界需要覆盖持久化执行入口**  
   [#8838](https://github.com/tinyhumansai/openhuman/pull/8838) 反映当前沙箱仅限制即时调用不足够，还必须覆盖 cron 和 schedule 等间接执行通道。

### 满意或正向信号

- 今日多数 PR 由 [@oxoxDev](https://github.com/oxoxDev) 提交，覆盖多个独立领域，表明维护者正在持续、系统地推进安全与可靠性，而不是只处理单一表面问题。
- 当日已关闭 PR 包括路径隔离、图片类型识别、隐私模式和子 Agent 输入审查等，说明较多问题已有落地修复。
- 今日没有新增版本，但也没有发现大规模 issue 爆发或明显社区冲突。

### 反馈数据局限

- 唯一新增 Issue 尚无评论、点赞或 reaction。
- 所列 PR 均无公开评论数和点赞，无法从社区回应强度判断用户满意度。
- 因此本节更多反映**从缺陷和 PR 行为中提炼的使用痛点**，不能替代真实用户反馈。

---

## 8. 待处理积压

### 8.1 待合并 PR 数量偏高

过去 24 小时有 **23 条 PR 待合并**。重点关注：

- [#8738](https://github.com/tinyhumansai/openhuman/pull/8738)：跨领域 Core schema 重构，始于 2026-11-16，已持续近一个月，需避免无限期搁置。
- [#8802](https://github.com/tinyhumansai/openhuman/pull/8802)：hosted relay 共享 runtime，与新 Issue [#8851](https://github.com/tinyhumansai/openhuman/issues/8851) 高度相关。
- [#8803](https://github.com/tinyhumansai/openhuman/pull/8803)：Composio 调用在调用方 route 上保持到返回；当前已关闭，但仍应确认修复完整落地。
- [#8806](https://github.com/tinyhumansai/openhuman/pull/8806)：local-only embedding 限制已关闭，需确认所有远程 provider 均有覆盖。
- [#8809](https://github.com/tinyhumansai/openhuman/pull/8809)：agent-bound flow 隔离规则仍开放，涉及保存、校验和运行三个阶段。
- [#8840](https://github.com/tinyhumansai/openhuman/pull/8840)、[#8847](https://github.com/tinyhumansai/openhuman/pull/8847)、[#8848](https://github.com/tinyhumansai/openhuman/pull/8848)：分别涉及认证、授权和预算控制，均属于高优先级安全修复。

### 8.2 Hosted relay 新 Issue 尚无人响应

- [#8851](https://github.com/tinyhumansai/openhuman/issues/8851) 创建于今日，当前 **0 评论、0 点赞**。  
  虽处于活跃状态，但尚无明确负责人、验收标准或独立修复 PR，建议尽快关联责任人并确认 [#8802](https://github.com/tinyhumansai/openhuman/pull/8802) 是否覆盖全部场景。

### 8.3 长期开放的 Core 重构

- [#8738](https://github.com/tinyhumansai/openhuman/pull/8738) 自 2026-11-16 创建，是展示列表中最老的开放 PR。  
  领域迁移范围覆盖搜索、Composio、run ledger、triage、registry 等多个模块，若长期不处理，会持续扩大合并冲突和验证成本。

### 8.4 已关闭 PR 的关联 Issue 未同步展示

- [#8787](https://github.com/tinyhumansai/openhuman/pull/8787) 已关闭，但其关联 Issue [#8728](https://github.com/tinyhumansai/openhuman/issues/8728) 仍由较新的 PR [#8854](https://github.com/tinyhumansai/openhuman/pull/8854) 修复。  
  [#8852](https://github.com/tinyhumansai/openhuman/pull/8852) 和 [#8853](https://github.com/tinyhumansai/openhuman/pull/8853) 也分别关联 [#8750](https://github.com/tinyhumansai/openhuman/issues/8750) 与 [#8760](https://github.com/tinyhumansai/openhuman/issues/8760)。建议维护者确认这些 Issue 是否会随对应 PR 合并而关闭，避免状态失真。

---

## 总结

OpenHuman 今日呈现出 **高开发活跃度、以安全与稳定性修复为主** 的状态。核心进展集中在沙箱边界、凭据隔离、授权撤销、隐私一致性、路径安全、Agent 预算及 hosted relay 生命周期。最需要关注的两个风险点是：

1. **Hosted relay 的关闭 pending 状态与资源释放之间仍可能存在竞态**，见 [#8851](https://github.com/tinyhumansai/openhuman/issues/8851)。
2. **23 条待合并 PR 与零新版本之间存在明显的集成和发布积压**，尤其是跨领域重构 [#8738](https://github.com/tinyhumansai/openhuman/pull/8738)。

综合健康度：**开发健康度较高，技术方向清晰，安全修复投入充分；发布健康度中等，需加快高价值 PR 的验证、合规和版本化。**

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*