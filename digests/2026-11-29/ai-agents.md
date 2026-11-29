# OpenClaw 生态日报 2026-11-29

> Issues: 374 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-11-29 06:43 UTC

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

**统计日期：2026-11-29**  
**数据范围：过去 24 小时 GitHub Issues、Pull Requests 与 Releases**

---

## 1. 今日速览

OpenClaw 今日保持较高开发活跃度：过去 24 小时共更新 **374 条 Issues**、**500 条 PRs**，并发布 **2 个新版本**。Issue 中约 **219 条仍开放、155 条已关闭**，PR 中约 **335 条待合并、165 条已合并或关闭**，反映出主干开发、审查和需求讨论同时处于高负载状态。  
今日变更重点集中在 **Gateway 会话一致性、更新器与 Doctor 恢复机制、Control UI 刷新体验、Apple 端 Talk 生命周期**以及**并发 Agent 内存占用**。项目整体继续快速推进，但更新路径、会话状态和持久化稳定性仍是发布风险最集中的区域；P0/P1 问题及长期积压项显示，维护吞吐和回归治理仍有明显压力。

---

## 2. 版本发布

### v2026.11.12

- **Release：** [v2026.11.12](https://github.com/openclaw/openclaw/releases/tag/v2026.11.12)
- 重点修复了 Live Chat 并发消息场景：在 Agent 工作期间继续发送消息时，先前请求的答案不会被后续回复覆盖。
- 发布说明还涉及 Codex 在多轮对话中的持续响应，以及其他会话连续性改进。
- 相关讨论集中在：
  - [#206412](https://github.com/openclaw/openclaw/issues/206412)
  - [#202669](https://github.com/openclaw/openclaw/issues/202669)

### v2026.11.11

- **Release：** [v2026.11.11](https://github.com/openclaw/openclaw/releases/tag/v2026.11.11)
- 本版本包含 **134 commits、100 个 PR、40 位贡献者**，说明近期主干开发规模较大。
- 官方说明与 changelog 内容一致，具体变更可从 [Release 页面](https://github.com/openclaw/openclaw/releases/tag/v2026.11.11) 查看。

### 升级与迁移提示

1. **升级前检查更新器与 Doctor 状态。** 当前更新路径存在 Windows 包交换失败、Doctor 插件准备失败、陈旧 Gateway 锁阻止维护等问题：
   - [#200756](https://github.com/openclaw/openclaw/issues/200756)
   - [#203442](https://github.com/openclaw/openclaw/issues/203442)
   - [#201472](https://github.com/openclaw/openclaw/issues/201472)
2. **Apple 用户应确保 App 与 Gateway 版本一致。** 新版 macOS App 搭配旧版 Gateway 时，可能因 Schema migration 被拒绝而出现泛化的凭据恢复提示：
   - [#201468](https://github.com/openclaw/openclaw/issues/201468)
3. **重要会话建议先备份状态库。** 今日新增报告称，Linux ext4 上运行中的 SQLite WAL sidecar 发生 inode 替换后可能导致 B-tree 损坏和进程退出：
   - [#207162](https://github.com/openclaw/openclaw/issues/207162)
4. **当前数据未提供明确、完整列出的破坏性变更。** 但 Windows 更新器、Doctor、Schema migration 和会话恢复行为仍处于修复阶段，升级前应保留可回滚备份。

---

## 3. 项目进展

过去 24 小时有 **165 个 PR 已合并或关闭**，占全部 PR 更新的 **33%**；另有 **335 个 PR 等待合并**，说明项目开发管线宽，但也存在较大的审查积压。

### 今日已合并或关闭的重要 PR

- **修复 tagged silent reply 泄漏到聊天**
  - [PR #207738](https://github.com/openclaw/openclaw/pull/207738)
  - 防止 `<final>...</final>` 或静默回复标记在 Control UI 中显示为额外的 `NO_REPLY` 消息，减少重复回复和流式显示污染。

- **隐藏无内容的桌面会话详情入口**
  - [PR #205093](https://github.com/openclaw/openclaw/pull/205093)
  - 当会话没有可展开详情时，不再占用桌面布局空间，改善信息密度。

- **子 Agent 取消状态提示**
  - [PR #208041](https://github.com/openclaw/openclaw/pull/208041)
  - 当系统无法确认远端 worker 已真正停止时发出警告，降低重试导致重复副作用的风险。

### 正在等待审查的重点 PR

这些 PR 尚未合并，但已较完整地指向下一阶段的质量目标：

- **防止 Gateway 崩溃后 Claude fork 会话串入父会话**
  - [PR #208048](https://github.com/openclaw/openclaw/pull/208048)
  - 修复 fork 子会话在首次执行期间遇到 Gateway crash 后恢复父会话原生历史的问题，属于会话隔离的重要修复。

- **并发 Agent 运行降低内存占用**
  - [PR #208033](https://github.com/openclaw/openclaw/pull/208033)
  - 针对同一批 Schema、Code Mode 声明和模型清单在大量并发任务中重复驻留的问题进行优化。报告场景中，活跃任务从约 6 增至 80–87 后，旧代内存从约 4.3GB 增至 7.6GB。

- **大会话数据库启动优化**
  - [PR #207946](https://github.com/openclaw/openclaw/pull/207946)
  - 当 legacy import 尚未完成时，避免对大型健康 Agent 数据库执行完整完整性检查，从而缩短 Gateway 启动时间。

- **transcript 发布失败时失效会话历史**
  - [PR #208051](https://github.com/openclaw/openclaw/pull/208051)
  - 当 Gateway 无法发布 transcript 时主动失效历史，避免客户端继续接收陈旧或不一致的会话数据。

- **Apple 端结束通话不终止已接受任务**
  - [PR #206329](https://github.com/openclaw/openclaw/pull/206329)
  - 明确 “End Talk ends the call, not the task”，让 iOS/macOS 用户结束实时通话后，已经接受的回复或草稿仍可继续运行。

- **Gateway 参数错误不再无限重启**
  - [PR #208068](https://github.com/openclaw/openclaw/pull/208068)
  - 修复 `openclaw gateway run --port typo` 等参数错误被驻留启动器反复重启的问题。

- **Matrix DM 保持原始 thread**
  - [PR #208042](https://github.com/openclaw/openclaw/pull/208042)
  - 修复 Matrix event ID 被错误转为小写后无法匹配线程的问题。

- **Slack 后续 mention 使用已编辑的 thread root**
  - [PR #208067](https://github.com/openclaw/openclaw/pull/208067)
  - 避免机器人继续引用用户已编辑之前的旧 thread starter。

**整体评价：** 今日项目在会话一致性、更新流程、UI 稳定性和跨渠道正确性上继续推进；但核心变更仍待审查与发布验证，尚不能仅凭 PR 数量判断这些风险已完全解除。

---

## 4. 社区热点

### 热门 Issues

1. **更新路径设计与落地状态**
   - [#204775](https://github.com/openclaw/openclaw/issues/204775)
   - **79 条评论，今日热点中最受关注。**
   - 诉求是统一 Settings 与 CLI 的更新行为，明确新版本准备、所有权、切换和回滚机制。
   - 该 issue 已成为多个更新器、Doctor 和启动性能 PR 的设计中心，反映“如何安全升级”比单纯增加功能更受社区关注。

2. **WhatsApp 重连后漏消息**
   - [#50093](https://github.com/openclaw/openclaw/issues/50093)
   - **21 条评论。**
   - 用户希望连接中断恢复后能补拉离线期间的消息，避免群聊内容静默丢失。
   - 这是直接涉及业务数据完整性的高优先级需求。

3. **Codex 暂停会话无法恢复**
   - [#190563](https://github.com/openclaw/openclaw/issues/190563)
   - **15 条评论，P0、回归问题。**
   - Provider review 与 native thread 不匹配导致已暂停会话无法恢复，反映 Codex 会话迁移及状态兼容性问题。

4. **MCP 环境变量不支持 SecretRef**
   - [#76493](https://github.com/openclaw/openclaw/issues/76493)
   - **15 条评论、6 个 👍。**
   - 社区希望 MCP server 的 `env` 和 `headers` 使用 SecretRef，以便集中管理密钥并遵循安全最佳实践。

5. **Slack 未知发送状态缺少可观测入口**
   - [#183048](https://github.com/openclaw/openclaw/issues/183048)
   - **14 条评论。**
   - `unknown_after_send` 重试结束后，运维人员无法通过 CLI 检查或结算条目，只能手工处理日志。

6. **超大会话读取性能**
   - [#185111](https://github.com/openclaw/openclaw/issues/185111)
   - **11 条评论。**
   - 23 万事件会话每次 context snapshot 仍需扫描完整 transcript，用户希望先应用模型上下文限制再读取数据。

7. **Mattermost callback URL 默认明文暴露命令 token**
   - [#65624](https://github.com/openclaw/openclaw/issues/65624)
   - **9 条评论，P1 安全问题。**
   - 社区关注可复用命令 token 的泄露风险，以及 slash command 回调地址是否应默认使用受保护机制。

8. **中文记忆检索分词不足**
   - [#170997](https://github.com/openclaw/openclaw/issues/170997)
   - **11 条评论。**
   - 现有 trigram 无法命中两字中文查询，unicode61 又不能正确切分 CJK，用户希望增加 bigram tokenizer。

### 热门 PR

- [PR #208048](https://github.com/openclaw/openclaw/pull/208048)：Claude fork 在 Gateway crash 后的会话隔离。
- [PR #208033](https://github.com/openclaw/openclaw/pull/208033)：并发 Agent 运行内存优化。
- [PR #207946](https://github.com/openclaw/openclaw/pull/207946)：大型 Agent 数据库快速启动。
- [PR #208051](https://github.com/openclaw/openclaw/pull/208051)：transcript 发布失败后的会话历史失效。
- [PR #206329](https://github.com/openclaw/openclaw/pull/206329)：Apple Talk 生命周期与后台任务保留。

> 今日列表中的 PR 大多刚创建，评论数为 `undefined`，因此“评论最多”并不一定代表讨论最充分；其热度主要体现在优先级标签、影响范围以及与高频 Issues 的关联。

---

## 5. Bug 与稳定性

### P0 / 发布阻断级

| 问题 | 状态 | 影响 |
|---|---|---|
| [Gateway 崩溃后 Claude fork 恢复父会话历史](https://github.com/openclaw/openclaw/pull/208048) | **已有 PR，待合并** | 子会话消息可能落入父会话，破坏会话隔离 |
| [SQLite WAL inode 被替换导致 B-tree 损坏和 SIGKILL](https://github.com/openclaw/openclaw/issues/207162) | **暂无明确 fix PR** | 潜在状态库损坏、数据丢失和 Gateway 崩溃 |
| [macOS App 与旧 Gateway Schema 不匹配](https://github.com/openclaw/openclaw/issues/201468) | **已有修复 PR，待审查/合并** | 更新后无法准备凭据，发布流程被阻断 |
| [陈旧 Gateway lock 阻止 Doctor 维护并回滚更新](https://github.com/openclaw/openclaw/issues/201472) | **已有修复 PR，待审查/合并** | Gateway 无法进入维护模式，更新失败 |

### P1 / 高优先级

| 问题 | 状态 | 影响 |
|---|---|---|
| [Codex 暂停会话因 thread mismatch 无法恢复](https://github.com/openclaw/openclaw/issues/190563) | **暂无明确 fix PR** | 会话不可恢复，属于回归 |
| [Mattermost slash command token 可能经明文 callback URL 泄露](https://github.com/openclaw/openclaw/issues/65624) | **已有链接 PR，但 issue 标记仍需处理** | 可复用命令凭据暴露 |
| [超大会话在应用限制前扫描完整 transcript](https://github.com/openclaw/openclaw/issues/185111) | **暂无明确 fix PR** | 19–25 秒读取延迟，影响长会话体验 |
| [WhatsApp 重连后漏掉离线消息](https://github.com/openclaw/openclaw/issues/50093) | **暂无明确 fix PR** | 消息永久缺失 |
| [npm 更新过程中 Gateway 长时间停机](https://github.com/openclaw/openclaw/issues/181662) | **暂无明确 fix PR** | 更新停机约 19 分钟，影响生产可用性 |
| [Doctor 因插件未准备而使更新激活失败](https://github.com/openclaw/openclaw/issues/203442) | **暂无明确 fix PR** | 候选版本通过验证后仍可能在激活阶段失败 |
| [macOS 假阳性 EACCES 导致更新失败](https://github.com/openclaw/openclaw/issues/191855) | **暂无明确 fix PR** | 可写 npm prefix 被误判为权限不足 |

### P2 / 重要但非发布阻断

- [Slack `unknown_after_send` 无 CLI 检查与结算能力](https://github.com/openclaw/openclaw/issues/183048)：无明确 fix PR。
- [Skill Workshop 超大会话缺少受支持的上下文预算或跳过策略](https://github.com/openclaw/openclaw/issues/150238)：无明确 fix PR。
- [Windows beta 更新在 package-swap 阶段失败](https://github.com/openclaw/openclaw/issues/200756)：该 issue 已关闭，但说明更新器仍有平台差异。
- [Control UI `/clear` 显示陈旧更新历史警告](https://github.com/openclaw/openclaw/issues/186973)：已关闭。
- [Active Memory 超时熔断器节奏不匹配](https://github.com/openclaw/openclaw/issues/180978)：已关闭。
- [原生 Codex 只读 worker 出现 `spawnSync EPERM`](https://github.com/openclaw/openclaw/issues/167622)：已关闭。
- [推理重试导致已送达回复被再次发送](https://github.com/openclaw/openclaw/issues/179003)：已关闭，对应静默回复修复已在 [PR #207738](https://github.com/openclaw/openclaw/pull/207738) 中推进。
- [macOS Control UI 鉴权拒绝后高频重连](https://github.com/openclaw/openclaw/issues/168743)：无明确 fix PR。
- [插件元数据每次启动重扫整个插件树](https://github.com/openclaw/openclaw/issues/187350)：无明确 fix PR；NAS/Docker 场景启动可因此达到数分钟。
- [memory sqlite-vec KNN 重复计算距离](https://github.com/openclaw/openclaw/issues/182143)：无明确 fix PR。
- [HEIC 转换失败后每次残留约 250–400MB RSS](https://github.com/openclaw/openclaw/issues/163107)：无明确 fix PR。

### 稳定性判断

项目当前的主要风险并非单一崩溃，而是三类问题叠加：

1. **持久化层：** SQLite/WAL、Agent 数据库启动检查和长会话读取存在风险。
2. **状态一致性：** fork、transcript publication、Codex thread 和 WebChat continuation 都有状态串扰问题。
3. **更新器：** 候选验证、激活、Doctor、权限判断和回滚之间缺少足够稳健的状态机。

建议下一版发布前优先验证：Linux ext4 WAL 生命周期、Gateway crash 恢复、跨版本更新/回滚，以及超大会话读写性能。

---

## 6. 功能请求与路线图信号

### 高概率进入近期版本

1. **更新流程标准化**
   - 设计主线：[Issue #204775](https://github.com/openclaw/openclaw/issues/204775)
   - 相关实现：[PR #207946](https://github.com/openclaw/openclaw/pull/207946)
   - 可能形成更统一的 prepared-release、Doctor 校验和快速启动路径。

2. **会话隔离与失败失效**
   - [PR #208048](https://github.com/openclaw/openclaw/pull/208048)
   - [PR #208051](https://github.com/openclaw/openclaw/pull/208051)
   - 两者均直接针对状态一致性和 crash recovery，具备较高合入价值。

3. **Control UI 大量低摩擦修复**
   - 刷新时保留审批历史、Connected apps、会议记录、聊天搜索结果：
     - [PR #208052](https://github.com/openclaw/openclaw/pull/208052)
     - [PR #208053](https://github.com/openclaw/openclaw/pull/208053)
     - [PR #208046](https://github.com/openclaw/openclaw/pull/208046)
     - [PR #208069](https://github.com/openclaw/openclaw/pull/208069)
   - 另有设备撤销确认显示名称：[PR #208044](https://github.com/openclaw/openclaw/pull/208044)。
   - 这些改动范围小、用户影响明确，较适合快速进入补丁版本。

4. **跨渠道线程一致性**
   - [PR #208042](https://github.com/openclaw/openclaw/pull/208042)
   - [PR #208067](https://github.com/openclaw/openclaw/pull/208067)
   - Slack 和 Matrix 的问题都已有明确根因和回归测试方向，可能进入近期稳定性版本。

5. **Apple 实时通话任务生命周期**
   - [PR #206329](https://github.com/openclaw/openclaw/pull/206329)
   - 直接影响 iOS/macOS 的核心使用体验，但仍标记需要证明和兼容性审查，合入时间暂不确定。

### 可能进入后续路线图

- **并发资源治理**
  - [PR #208033](https://github.com/openclaw/openclaw/pull/208033)
  - 涉及 Schema、Code Mode 和模型清单共享，架构影响较大，可能需要分阶段实施。

- **MCP SecretRef**
  - [Issue #76493](https://github.com/openclaw/openclaw/issues/76493)
  - 安全价值明确，但涉及配置 Schema 和凭据解析，可能需要兼容性设计。

- **长期运行 Agent 的预算与 checkpoint**
  - [Issue #138990](https://github.com/openclaw/openclaw/issues/138990)
  - [Issue #179292](https://github.com/openclaw/openclaw/issues/179292)
  - 社区需求稳定，但需要统一 runtime、cron、subagent 和 channel 的成本及运行策略，暂不属于小版本补丁。

- **WhatsApp 断线补拉**
  - [Issue #50093](https://github.com/openclaw/openclaw/issues/50093)
  - 数据完整性诉求强烈，但依赖渠道历史访问能力和去重机制，实施复杂度较高。

- **中文 FTS bigram**
  - [Issue #170997](https://github.com/openclaw/openclaw/issues/170997)
  - 是明确且局部的能力缺口，若有维护者认领，可能较快进入 memory 子系统迭代。

---

## 7. 用户反馈摘要

### 主要真实痛点

- **升级不可靠且恢复路径不清晰**
  - 用户在 Windows、macOS、npm 全局安装和 Doctor 场景分别遇到包交换、权限误判、插件准备失败和锁文件阻塞：
    - [#200756](https://github.com/openclaw/openclaw/issues/200756)
    - [#203442](https://github.com/openclaw/openclaw/issues/203442)
    - [#191855](https://github.com/openclaw/openclaw/issues/191855)
    - [#201472](https://github.com/openclaw/openclaw/issues/201472)
  - 这表明用户对“更新成功”的信心仍不足。

- **长会话越来越难以管理**
  - 23 万或 35k event 会话导致多秒至数十秒快照读取、compact 失败和 SQLite 压力：
    - [#185111](https://github.com/openclaw/openclaw/issues/185111)
    - [#181084](https://github.com/openclaw/openclaw/issues/181084)
  - 长期使用场景已经触及单机状态存储和内存性能边界。

- **消息可靠性是底线诉求**
  - WhatsApp 重连漏消息、Slack 发送结果不可检查、重复回复，以及 reasoning-only retry 重发：
    - [#50093](https://github.com/openclaw/openclaw/issues/50093)
    - [#183048](https://github.com/openclaw/openclaw/issues/183048)
    - [#179003](https://github.com/openclaw/openclaw/issues/179003)
  - 用户不仅在意最终回复，也在意“是否发送、是否丢失、是否重复”。

- **大模型会话并发带来资源压力**
  - [PR #208033](https://github.com/openclaw/openclaw/pull/208033) 的实测显示，团队并发从 6 增至 80–87 后内存快速增长，运营者希望建立可扩展的并发使用方式。

- **可观测性和自主运维能力不足**
  - 用户希望提供 CLI 来检查未知发送状态、清理 stranded settle wake、修复 stale device token：
    - [#183048](https://github.com/openclaw/openclaw/issues/183048)
    - [#170562](https://github.com/openclaw/openclaw/issues/170562)
    - [#189206](https://github.com/openclaw/openclaw/issues/189206)
  - 手工修改 SQLite 或反复执行 doctor 无法提供稳定、可支持的恢复路径。

### 已获得改善的体验

- Live Chat 在 Agent 忙碌时连续发送消息，不再轻易丢失前一个请求的答案，v2026.11.12 对此进行了强化：
  - [Release v2026.11.12](https://github.com/openclaw/openclaw/releases/tag/v2026.11.12)
- Control UI 的刷新、空状态、搜索和审批历史体验正在通过一批小 PR 持续改善。
- Workboard 仪表板开始显示可识别的 Agent 名称，而不是仅显示内部 ID：
  - [PR #208050](https://github.com/openclaw/openclaw/pull/208050)
- Settings 中的 creator 名称和设备撤销确认也正向“用户可读标识”方向改进：
  - [PR #208043](https://github.com/openclaw/openclaw/pull/208043)
  - [PR #208044](https://github.com/openclaw/openclaw/pull/208044)

### 不满集中点

- 升级流程缺少原子性、回滚保障和一致错误提示。
- 会话状态偶尔错配、串线或恢复失败。
- 长会话和并发任务缺少明确的资源上限与性能保证。
- 安全功能（如 SecretRef）落后于实际部署需求。
- 某些功能仍要求用户直接操作状态数据库或解析原始日志。

---

## 8. 待处理积压

### 长期高优先级问题

- [Codex 暂停会话无法恢复](https://github.com/openclaw/openclaw/issues/190563)
  - P0 回归，创建于 2026-11-01，已有 15 条评论但仍缺明确修复 PR。

- [Mattermost slash command token 泄露风险](https://github.com/openclaw/openclaw/issues/65624)
  - P1 安全问题，自 2026-04 起持续积压；关联 PR 已出现，但 issue 仍显示需安全审查和产品决策。

- [MCP SecretRef 不被 Schema 支持](https://github.com/openclaw/openclaw/issues/76493)
  - 自 2026-05 起未解决，6 个 👍，是明确的安全配置需求。

- [WhatsApp 重连漏消息](https://github.com/openclaw/openclaw/issues/50093)
  - 自 2026-03 起长期开放，涉及实际消息丢失，当前仍标记无新 fix PR。

- [Skill Workshop 超大会话预算与跳过策略](https://github.com/openclaw/openclaw/issues/150238)
  - 自 2026-09 起讨论，已有关联 PR，但需要维护者与产品方向确认。

- [前台 WebChat 的 checkpoint 与 bounded yield](https://github.com/openclaw/openclaw/issues/138990)
  - 长时间 Agent 任务缺少强制让出机制，属于长期运行稳定性路线问题。

- [Cron 缺少 `until`、`max-runs` 和累计运行计数](https://github.com/openclaw/openclaw/issues/130247)
  - 自动化任务无法自然结束，影响无人值守场景。

- [插件元数据每次启动全树重扫](https://github.com/openclaw/openclaw/issues/187350)
  - NAS/Docker 用户遭遇 58 秒额外启动耗时，仍需 maintainer review。

- [陈旧 CLI device token 无法解除](https://github.com/openclaw/openclaw/issues/189206)
  - 所有正常 token 清理路径都失败，可能把用户锁在认证循环中。

- [记忆搜索 CJK 分词与性能问题](https://github.com/openclaw/openclaw/issues/170997)
  - [Issue #170997](https://github.com/openclaw/openclaw/issues/170997)
  - [Issue #182143](https://github.com/openclaw/openclaw/issues/182143)
  - 中文检索质量和向量查询性能均受到用户关注。

### PR 审查积压

- 当前有 **335 个待合并 PR**，约为全部 PR 更新的 **67%**。
- 优先建议维护者安排以下审查：
  1. [PR #208048](https://github.com/openclaw/openclaw/pull/208048)：会话隔离与 crash recovery。
  2. [PR #208033](https://github.com/openclaw/openclaw/pull/208033)：并发内存占用。
  3. [PR #207946](https://github.com/openclaw/openclaw/pull/207946)：大型数据库启动。
  4. [PR #208051](https://github.com/openclaw/openclaw/pull/208051)：transcript publication 失败处理。
  5. [PR #206329](https://github.com/openclaw/openclaw/pull/206329)：Apple Talk 生命周期。
  6. [PR #208068](https://github.com/openclaw/openclaw/pull/208068)：Gateway 错误参数无限重启。
  7. [PR #208042](https://github.com/openclaw/openclaw/pull/208042) 与 [PR #208067](https://github.com/openclaw/openclaw/pull/208067)：跨渠道线程正确性。

---

## 项目健康度结论

**总体健康度：中高，但稳定性风险正在上升。**

- **优势：** 发布频率高、贡献者参与广、Issue 与 PR 数量充足；社区对真实部署问题提供了大量复现信息；近期 PR 已覆盖会话、更新器、跨渠道和 UI 的关键缺口。
- **风险：** 待合并 PR 比例达到 67%，P0/P1 问题仍有多项缺乏明确修复；更新、Doctor、长会话和 SQLite 状态管理尚未形成完全稳健的闭环。
- **下一阶段关键指标：**
  1. P0/P1 问题是否在下一版本前获得修复或明确缓解方案；
  2. 更新失败后的自动回滚和 Doctor 恢复是否可重复验证；
  3. SQLite/WAL 与超大会话在真实生产负载下是否稳定；
  4. 335 个待合并 PR 能否完成筛选、验证和分批合入。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析

**统计日期：2026-11-29**  
**覆盖项目：** OpenClaw、NanoBot、PicoClaw、IronClaw、LobsterAI、QwenPaw、Hermes Agent、OpenHuman

## 1. 生态全景

个人 AI 助手与自主智能体生态正从“对话封装”快速转向**可执行、可扩展、可长期运行的 Agent 平台**，核心竞争维度已经变成会话一致性、工具调用可靠性、更新与恢复机制、跨渠道消息完整性，以及多智能体编排。  
过去 24 小时共观察到约 **460 条 Issue 更新、389 条 PR 更新和 3 个版本发布**，其中 OpenClaw 与 Hermes Agent 贡献了绝大部分开发流量，显示生态已经出现明显头部效应。  
与此同时，生态整体呈现出“高功能密度、高风险暴露”的特征：OpenClaw、Hermes Agent 和 QwenPaw 都在快速扩展能力，但 Windows、持久化、调度器、Provider 兼容及安全治理仍是主要风险集中区。  
成熟度分化明显：OpenClaw、Hermes Agent处于快速迭代和基础设施夯实阶段；QwenPaw、NanoBot处于功能扩张期；PicoClaw面临安全与维护连续性挑战；IronClaw、LobsterAI则处于低活跃、单点推进或验证不足阶段。  
未来竞争重点不再是“是否接入更多模型和渠道”，而在于能否提供**可验证的状态机、统一安全策略、可观测性与可回滚升级链路**。

---

## 2. 各项目活跃度对比

> 注：Issue/PR 数为过去 24 小时更新量；“Release”仅统计当日公开版本，不等同于所有 PR 均已进入正式版本。

| 项目 | Issues | PRs | Release | 活跃特征 | 健康度评估 |
|---|---:|---:|---|---|---|
| **OpenClaw** | 374 | 500 | 2 个正式版本：v2026.11.12、v2026.11.11 | 全生态最高；335 个 PR 待审、165 个已处理，更新器、会话、持久化问题密集 | **中高，稳定性风险上升** |
| **Hermes Agent** | 50 | 50 | 1 个 Canary：v0.23.5 | 高吞吐、高功能密度；Gateway、Windows、插件和调度并行推进 | **中高但风险偏高** |
| **QwenPaw** | 8 | 6 | 无 | 本地模型、Code Mode、Cron 路线明确，但安全治理和 Windows 回归突出 | **中等偏高，安全风险较高** |
| **NanoBot** | 8 | 3 | 无 | 多模态、Provider 兼容、附件与子智能体能力并行；2 PR 关闭、1 PR 待审 | **中等，兼容性需补强** |
| **PicoClaw** | 5 | 5 | 无 | Provider 与本地化推进明显，但出现高危路径安全问题及 Fork 分流讨论 | **中等，维护与安全承压** |
| **LobsterAI** | 0 | 1 | 无 | 单点推进 DSH 附件协议和 Cowork UI，缺少社区与发布信号 | **中等偏低，数据不足** |
| **IronClaw** | 1 | 0 | 无 | 唯一动态是 Shell 与文件工具权限边界不一致 | **中等偏低，低活跃** |
| **OpenHuman** | 0 | 0 | 无 | 过去 24 小时无活动 | **低活跃/数据不足** |

### 关键观察

- **OpenClaw 的 Issue/PR 总量约为 Hermes Agent 的 7 倍**，是当前生态中最明显的开发与社区中心。
- OpenClaw 的待合并 PR 占比约 **67%**，表明高吞吐同时带来了显著的审查和回归治理压力。
- Hermes Agent 今日有 **39 个待合并 PR**，但只发布了 Canary，正式稳定通道的交付节奏仍需观察。
- 除 OpenClaw、Hermes Agent 外，其余项目当日 Issue/PR 总量均不超过 14，生态活跃度呈显著两极分化。

---

## 3. OpenClaw 在生态中的定位

### 3.1 生态地位

OpenClaw 当前是个人 AI 助手与自主智能体开源生态中**规模最大、工程覆盖面最广、发布节奏最快的核心参照项目**。其能力已覆盖：

- Gateway 与多渠道消息接入；
- Control UI 桌面交互；
- Live Chat、审批、搜索与设备管理；
- 子 Agent、并发调度与工具调用；
- Skill、MCP 与插件生态；
- Doctor、更新器、备份和会话恢复；
- iOS/macOS 实时通话与后台任务生命周期。

相比 NanoBot、PicoClaw、IronClaw 等轻量项目，OpenClaw 更接近一个**跨端个人 Agent 操作系统**；相比 QwenPaw，OpenClaw 的渠道和桌面端覆盖更成熟；相比 Hermes Agent，OpenClaw 的会话生命周期、渠道矩阵和状态管理范围更广。

### 3.2 优势

1. **社区与吞吐规模领先**  
   24 小时更新 374 个 Issue、500 个 PR，显著高于其他项目。大量真实部署问题、跨渠道场景和生产故障为项目提供了较强回归压力。

2. **端到端产品化程度高**  
   不只提供 Agent Runtime，还覆盖 Gateway、Control UI、Doctor、更新器、设备撤销、Talk 等完整用户链路。

3. **生态扩展面广**  
   Slack、Matrix、WhatsApp、Mattermost、MCP、Skills、插件、子 Agent 等扩展点已形成体系。

4. **核心修复开始进入正式版本**  
   v2026.11.12 已强化 Live Chat 并发连续响应，说明高优先级会话修复正从 PR 向稳定交付推进。

### 3.3 技术路线差异

OpenClaw 的核心路线是：

> **以 Gateway 为中心，统一多渠道消息、会话持久化、子 Agent 调度和桌面控制面，并围绕更新器、Doctor 与状态库构建长期运行闭环。**

其差异化不在单一模型能力，而在于：

- 跨渠道会话线程与状态一致性；
- 多端实时交互；
- Agent 生命周期与工作区隔离；
- 更新、恢复、状态库和插件体系；
- 面向个人生产环境的长时间运行。

### 3.4 当前短板

- SQLite/WAL、Codex thread、fork 恢复等仍存在状态一致性风险；
- 更新器尚未形成稳定、可回滚的状态机；
- 335 个待审 PR 造成质量治理压力；
- 长会话和并发 Agent 已触及内存与存储性能边界；
- P0/P1 中仍有 SQLite 损坏、Codex 恢复等问题缺乏明确修复 PR。

**结论：** OpenClaw 的优势是“规模、覆盖面和真实场景密度”，而不是当前最少的缺陷。其主要竞争风险来自 Hermes Agent 等项目在单点能力上的快速追赶，以及更新与状态稳定性落后于功能扩张速度。

---

## 4. 共同关注的技术方向

### 4.1 工具执行安全与工作区隔离

涉及项目：**OpenClaw、PicoClaw、IronClaw、QwenPaw、Hermes Agent**

- PicoClaw 出现路径逃逸、符号链接、TOCTOU、MCP 与文件工具规则不一致等问题。
- IronClaw 的 Shell 可以写入工作区外，而 `write_file` 会拒绝同一路径。
- QwenPaw 报告批量工具、MCP、子代理和沙箱工具可绕过治理检查，规则还停留在字符串匹配层面。
- OpenClaw 已出现 Mattermost token 暴露、Memory/SecretRef 等安全需求。
- Hermes Agent 正在推进逐次审批与工作区沙箱，以及上下文禁止规则的确定性拒绝。

**共同诉求：** 安全策略必须基于真实命令、真实路径和真实文件对象执行，并在所有工具入口保持一致，而不是依赖模型遵守提示词或单一字符串黑名单。

### 4.2 会话、持久化与故障恢复

涉及项目：**OpenClaw、Hermes Agent、QwenPaw**

- OpenClaw：SQLite WAL inode 替换导致 B-tree 损坏、Gateway crash 后 fork 串线、Codex thread mismatch、超大数据库启动慢。
- Hermes Agent：Windows 文件锁误判数据库损坏并恢复陈旧快照、FTS5 错误导致 Gateway 写入全面中断。
- QwenPaw：Code Mode 工具上下文泄漏、Gateway/Cron 状态回归。

**共同诉求：** 状态库需要区分“被占用、暂时不可读、结构损坏、版本不兼容”，恢复操作必须可验证、可回滚，并避免用陈旧快照覆盖健康数据。

### 4.3 更新器、Doctor 与跨平台安装

涉及项目：**OpenClaw、Hermes Agent、QwenPaw**

- OpenClaw：Windows package swap、Doctor 插件准备失败、陈旧锁、权限误判、npm 更新长时间停机。
- Hermes Agent：MSIX ACL、计划任务、`whoami.exe` 路径抢占、Git Bash/WSL、Cron shell 混用。
- QwenPaw：Git 长路径、Windows ACP 测试挂起、Windows Shell 使用 POSIX 命令。

**共同诉求：** “更新成功”必须意味着新版本已安装、配置已迁移、服务可启动、数据未损坏且可回滚；Windows 应建立独立发布阻断测试矩阵。

### 4.4 Provider 与协议兼容

涉及项目：**NanoBot、PicoClaw、QwenPaw、OpenClaw、Hermes Agent**

- NanoBot：Gemini OpenAI-compatible 流式 `tool_calls` 缺少 `index`、压缩后 `tool_calls` 开头触发 400。
- PicoClaw：LLMTR Provider、Anthropic 原生 Messages API、自定义 Provider 大小写处理。
- QwenPaw：`max_input_tokens` 缺失导致模型发现不完整。
- OpenClaw：Codex 多轮、fork、native thread 恢复。
- Hermes Agent：MCP 1.x/2.0、无状态 `server/discover`、OAuth URL 拼接。

**共同诉求：** “OpenAI-compatible”不能只兼容普通聊天请求，还应覆盖工具调用、模型发现、上下文元数据、OAuth、状态型协议和流式分片。

### 4.5 多模态与附件完整性

涉及项目：**NanoBot、OpenClaw、LobsterAI、Hermes Agent**

- NanoBot：大图在 Provider 502 重试后被静默丢弃；附件转换后失去原消息中的位置语义。
- LobsterAI：对齐 DSH 原生附件协议，减少前端重复压缩和临时文件链路。
- OpenClaw：Live Chat、Talk 与渠道消息连续性。
- Hermes Agent：Webapp 允许的附件数量超过 Gateway 上限。

**共同诉求：** 附件不仅要“上传成功”，还要确保重试、压缩、上下文拼接、渠道传输和最终模型推理全过程不丢失、不降级且能够显式报错。

### 4.6 子 Agent 隔离与可配置编排

涉及项目：**OpenClaw、NanoBot、Hermes Agent、QwenPaw**

- NanoBot 提出不同子 Agent 配置模型、工具与 Skills。
- OpenClaw 修复 fork 会话隔离、取消状态及并发内存占用。
- Hermes Agent 推进子 Agent 标识进入 Hook 和中间件。
- QwenPaw 修复 Code Mode 上下文泄漏。

**共同诉求：** 子 Agent 需要明确的模型、工具、Skills、权限和状态边界；不仅要能并行，还要避免上下文串线、工具状态泄漏和重复副作用。

### 4.7 定时任务与后台调度可信化

涉及项目：**NanoBot、OpenClaw、Hermes Agent、QwenPaw**

- NanoBot 希望 Agent 工具可手动触发 Cron。
- Hermes Agent 将 `/loop` 与 `/heartbeat` 合并，并处理 Gateway 重启后唤醒失效及限流恢复后永久阻塞。
- QwenPaw 修复 Cron 默认工作区解析导致 HTTP 500。
- OpenClaw 持续推进 Agent 生命周期和会话唤醒。

**共同诉求：** Cron/Loop 需要准确状态、可恢复调度、超时与次数限制、失败可观测性，以及与 Agent 对话一致的工作区解析。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构与关键差异 |
|---|---|---|---|
| **OpenClaw** | 多渠道个人助手、Gateway、Control UI、Skills/MCP、子 Agent、实时 Talk | 追求完整跨端体验、长期运行和多渠道自动化的个人及重度用户 | Gateway 中心化、状态库驱动、跨渠道会话编排；覆盖面最广，运维复杂度也最高 |
| **Hermes Agent** | 自托管 Agent、Gateway、Kanban、Cron、Skills、插件、PDF/OCR、多端桌面 | 需要自动化工作流、任务队列、插件扩展和本地执行的工程师/重度用户 | Agent 核心、Gateway、工具 Hook、插件生态紧密结合；调度和插件能力突出，但 Windows 与状态管理欠债明显 |
| **QwenPaw** | 本地模型、Code Mode、MCP、治理/沙箱、Windows 桌面端 | 本地模型用户、开发者、需要治理规则与工具审批的企业团队 | 正从远程模型调用向 llama.cpp/MLX 运行时管理扩展；安全治理和本地推理是差异化重点 |
| **NanoBot** | 轻量个人助手、多模态、附件、Cron、子 Agent Profile、MCP 工具发现 | 追求轻量、可嵌入和个人助理场景的用户/二次开发者 | Python 轻量实现，功能扩展灵活；当前 Provider 兼容、多模态和配置粒度仍是主要短板 |
| **PicoClaw** | 轻量 Agent、Provider 适配、本地化、外部工具集成 | 小型设备、边缘部署、追求简单 CLI/本地运行的用户 | 轻量、多 Provider；安全护栏不一致与上游维护连续性是核心风险 |
| **IronClaw** | 基础内置工具与工作区边界 | 关注本地工具权限和可预测性的早期用户 | 仓库体量和社区信号较弱；工具权限语义不一致是当前主要矛盾 |
| **LobsterAI** | Cowork 聊天、DSH 原生附件、macOS 桌面集成 | 网易生态内桌面协作及附件型个人助理用户 | 原生桌面应用和 DSH 协议集成较强；外部社区活跃度和发布透明度不足 |
| **OpenHuman** | 暂无足够当日信号 | 暂无足够数据判断 | 过去 24 小时无活动，无法评估当前路线与交付状态 |

### 定位结论

- **平台型：** OpenClaw、Hermes Agent。
- **本地推理/开发工具型：** QwenPaw。
- **轻量个人助理型：** NanoBot、PicoClaw、IronClaw。
- **桌面原生集成型：** LobsterAI。
- **当日数据不足：** OpenHuman。

---

## 6. 社区热度与成熟度

### 第一层：生态头部，高速迭代但治理压力显著

#### OpenClaw

- **社区热度：最高**
- **成熟阶段：功能扩张后的质量巩固前期**
- 已形成发布、Doctor、持久化、渠道、UI 等完整体系。
- 主要矛盾是 67% PR 待审、状态一致性和升级可靠性。

#### Hermes Agent

- **社区热度：高**
- **成熟阶段：高速工程化和 Canary 验证阶段**
- 功能覆盖广，Canary 发布频繁。
- 主要矛盾是 Windows 更新链路、Gateway 状态、MCP 兼容和 39 个待审 PR。

### 第二层：活跃增长，正在建立专业化能力

#### QwenPaw

- **社区热度：中高**
- **成熟阶段：功能扩张与安全治理并行阶段**
- 本地模型运行时路线具有差异化。
- Windows 回归和治理绕过问题使其暂不适合被视为稳定生产平台。

#### NanoBot

- **社区热度：中等**
- **成熟阶段：快速功能迭代期**
- 真实使用场景丰富，附件修复已进入 PR。
- 但今日没有正式交付，多模态静默失败和 Provider 兼容影响核心可信度。

#### PicoClaw

- **社区热度：中等**
- **成熟阶段：兼容性修复与项目治理调整阶段**
- Provider 和本地化需求明确。
- 安全漏洞与活跃 Fork 讨论使维护信任面临挑战。

### 第三层：低活跃或单点推进

#### LobsterAI

- **社区热度：低**
- **成熟阶段：桌面原生能力整合阶段**
- PR 方向有价值，但缺少公开讨论、版本和合并确认。

#### IronClaw

- **社区热度：低**
- **成熟阶段：早期稳定性验证阶段**
- 工具权限边界需要先完成产品语义澄清。

#### OpenHuman

- **社区热度：无当日信号**
- **成熟阶段：无法从当日数据判断**

---

## 7. 值得关注的趋势信号

### 7.1 “工具安全”正从模型提示转向确定性执行边界

QwenPaw、PicoClaw、IronClaw 同日暴露不同入口绕过治理检查，Hermes Agent 也在推进 deny 规则和逐次审批。这说明行业正在认识到：

> 仅把规则写进系统提示或用字符串黑名单检查命令，无法构成真正的安全边界。

未来竞争力将更多取决于统一策略执行层、真实路径解析、符号链接和 TOCTOU 防护，以及跨入口一致性测试。

### 7.2 会话和 Agent 生命周期成为核心产品能力

OpenClaw 的 fork 串线、Codex thread、Hermes 的 owner forward、QwenPaw 的 Code Mode 泄漏，共同表明“Agent 调用另一个 Agent”已不再是边缘场景。  
会话恢复、所有权转移、取消语义、工具结果读取、上下文压缩和状态失效，正在成为平台级核心能力。

### 7.3 更新器正在成为独立基础设施竞争点

多个项目同时在更新后出现锁、权限、恢复、路径和启动问题。更新器已不再是附属脚本，而是决定生产可用性的关键状态机。  
成熟方案至少应覆盖：

- 候选版本准备；
- 数据迁移；
- 服务停机控制；
- 健康检查；
- 原子切换；
- 自动回滚；
- 损坏恢复保护；
- Windows/macOS/Linux 差异处理。

### 7.4 Provider 兼容正在从聊天协议扩展到完整控制面

行业需要的已不只是 `/chat/completions`，还包括：

- 模型发现及上下文窗口；
- 流式工具调用；
- OAuth；
- MCP 1.x/2.0；
- 原生 Anthropic Messages；
- fallback 与限流；
- 静默切换的可观测性。

兼容层将成为 Agent 框架差异化竞争的重要战场。

### 7.5 长期运行和并发资源治理将成为下一阶段瓶颈

OpenClaw 已暴露 80–87 个并发 Agent 下内存从约 4.3 GB 增至 7.6 GB，Hermes 出现 Gateway、插件锁和调度阻塞，QwenPaw 推进本地运行时管理。  
下一阶段不仅要回答“能跑多少并发”，还要提供：

- 可配置并发上限；
- 内存和数据库预算；
- 长会话 checkpoint；
- bounded yield；
- Cron `max-runs`/`until`；
- 资源隔离和回收；
- 成本预算。

### 7.6 隐私与本地化优势重新成为用户选择依据

QwenPaw 的 llama.cpp/MLX、NanoBot 的轻量部署、PicoClaw 的边缘属性，以及 SecretRef、中文 bigram 检索等需求，均表明用户不仅关心模型效果，也关心：

- 数据是否离开本机；
- 凭据是否可集中安全管理；
- 中文和本地语言检索是否可靠；
- 是否能在 NAS、桌面和低成本设备上长期运行。

### 7.7 社区治理能力将成为头部项目的分化指标

OpenClaw 的 335 个待审 PR、Hermes 的 39 个待审 PR、PicoClaw 的活跃 Fork 分流，以及大量 stale/关闭但未说明替代实现的问题，共同表明：

> 项目规模增长后，真正的瓶颈不再只是提交代码，而是安全审查、版本分支、回归测试、Issue 去重、stale 治理和可验证发布。

---

## 决策建议

### 对个人用户

- 追求完整多渠道、跨端和长期个人助理：优先关注 **OpenClaw**。
- 追求后台自动化、Kanban、插件和长期任务：**Hermes Agent** 值得重点试用。
- 强调本地模型和治理能力：关注 **QwenPaw**，但建议等待安全与 Windows 修复。
- 追求轻量嵌入和多模态：关注 **NanoBot**，优先验证所用 Provider 和大图链路。
- 边缘或低成本设备场景：关注 **PicoClaw**，但应避免在安全修复前高权限部署。

### 对智能体开发者

近期最值得投入的共性方向是：

1. 统一工具策略执行层；
2. 会话与 Agent 生命周期状态机；
3. SQLite/文件状态安全恢复；
4. 原子更新与自动回滚；
5. Provider 工具调用兼容测试；
6. 并发、长会话和 Cron 资源预算；
7. 附件及多模态输入的端到端保真；
8. 可观测的模型回退、费用和授权控制。

总体而言，当前生态已不缺功能密度，真正稀缺的是**可证明、可恢复、可治理的生产级 Agent 基础设施**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**统计日期：2026-11-29**  
**数据范围：过去 24 小时**  
**数据来源：GitHub Issues / Pull Requests**

---

## 1. 今日速览

NanoBot 今日保持较高开发活跃度，共更新 **8 个 Issues、3 个 PRs**，其中 **2 个 PR 已关闭、1 个待合并**。讨论重点集中在 **OpenAI 兼容接口的工具调用稳定性、多模态大图处理、附件引用保真以及 Windows WebUI 启动兼容性**。功能侧出现了两个较明确的方向：通过 Agent 工具手动触发 Cron，以及为子智能体提供可配置的模型、工具和技能配置。整体看，项目仍处于快速迭代期，功能扩展较活跃，但兼容性与边界场景的 Bug 密度偏高；今日没有版本发布，修复主要通过 PR 逐项推进。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**。

因此暂无对应的更新说明、破坏性变更或迁移事项。

---

## 3. 项目进展

### 已关闭的重要 PR

#### PR #6824：支持从已连接的 MCP 服务目录中发现工具

- **状态：已关闭**
- **作者：** @chengyongru
- **提案方向：** 面向连接中的 MCP 服务提供目录信息，并按需获取单个工具定义，避免每次请求都向模型发送大量工具 Schema。
- **预期收益：**
  - 降低 MCP 工具较多时的上下文和请求成本；
  - 改善模型对可用工具目录的感知；
  - 减少模型退而使用 Shell 或误判“无可用工具”的情况。
- **链接：** [PR #6824](https://github.com/HKUDS/nanobot/pull/6824)

该提案体现了 NanoBot 正在强化 **MCP 工具的可发现性与按需加载能力**。不过 PR 已关闭，当前无法仅从数据判断是功能范围调整、维护者决策变化，还是已有替代实现，需要维护者补充关闭原因及后续安排。

#### PR #3137：统一 `manage_skill` 技能 CRUD 工具

- **状态：已关闭**
- **作者：** @power88
- **提案方向：** 使用统一的 `manage_skill` 工具替代分散的文件系统技能操作，并将写入范围限制在 `workspace/skills`，内置技能保持只读。
- **预期收益：**
  - 统一技能的创建、读取、更新和删除入口；
  - 提高技能管理的可发现性和安全性；
  - 减少直接文件系统操作带来的权限与边界问题。
- **链接：** [PR #3137](https://github.com/HKUDS/nanobot/pull/3137)

由于该 PR 自 2026-04-14 创建后仍存在合并冲突并最终关闭，说明技能管理标准化方向尚未落地。后续可能需要拆分实现、重新解决冲突，或等待相关架构调整。

### 待合并 PR

#### PR #6832：保留粘贴附件在消息中的原位置引用

- **状态：待合并**
- **作者：** @Re-bin
- **关联问题：** [#6827](https://github.com/HKUDS/nanobot/issues/6827)
- **修复内容：** 在将粘贴的文件路径转换为附件时，保留文件名在原始消息中的位置；即使多个附件同名，也能区分引用位置。
- **链接：** [PR #6832](https://github.com/HKUDS/nanobot/pull/6832)

这是今日最接近合入的修复。它直接解决用户编辑多个附件时上下文错乱的问题，若通过 CI 和维护者审查，预计可能较快进入下一次补丁版本。

### 总体推进判断

今日没有大型功能 PR 完成合并，但有两个已关闭提案体现了明确架构方向：

1. **MCP 工具目录与按需加载**；
2. **技能 CRUD 的统一、安全化接口**。

与此同时，一个附件引用修复已进入待合并状态。整体推进速度正常，但今日“关闭的提案多于合入的修复”，尚不能视为显著版本跃进。

---

## 4. 社区热点

### 讨论最活跃的 Issue：#6805

- **标题：** Vision：大尺寸入站图片可能被静默丢弃
- **评论数：3**
- **状态：** Open
- **作者：** @schadocalex
- **链接：** [Issue #6805](https://github.com/HKUDS/nanobot/issues/6805)

用户通过 WebUI 发送约 **4032×3024、4 MB 的 JPEG** 图片后，文件上传成功并保存到本地媒体目录，但模型调用可能遭遇 Provider 返回 **502**，随后重试时没有继续携带图片，最终表现为“图片被静默忽略”。

该问题反映出多模态链路存在三层风险：

- 图片上传成功不等于模型端成功接收；
- Provider 故障后重试没有完整保留图片上下文；
- 缺少针对大图尺寸或体积的自动降采样与明确错误提示。

这是今日最值得优先处理的用户可见问题之一，因为它会直接破坏视觉问答这一核心场景。

### 长期高关注 Issue：#1012

- **标题：** 支持具有可配置工具与技能的子智能体 Profile
- **评论数：3**
- **状态：** Open / stale
- **创建时间：** 2026-02-22
- **最近更新：** 2026-11-28
- **作者：** @dmarkey
- **链接：** [Issue #1012](https://github.com/HKUDS/nanobot/issues/1012)

用户希望不同子智能体拥有差异化配置，例如：

- 研究型子智能体只开放网络工具；
- 编程型子智能体开放执行与文件工具；
- 不同子智能体预加载不同技能；
- 子智能体可使用不同模型。

其核心诉求是将“所有子智能体共享同一套能力”的模式升级为 **可组合、可隔离的 Agent Profile**。目前没有对应 PR，且 Issue 被标记为 stale，反映该需求尚未进入明确路线。

### 新增 Bug 讨论：#6825

- **标题：** Gemini OpenAI 兼容接口工具调用失败
- **评论数：1**
- **状态：** Open
- **作者：** @miraged3
- **链接：** [Issue #6825](https://github.com/HKUDS/nanobot/issues/6825)

该问题包含两个兼容性场景：

1. 流式并行 `tool_calls` 在缺少 `index` 时被合并到槽位 0；
2. 上下文压缩后，如果请求以 `tool_calls` 开头，可能触发 HTTP 400。

虽然评论量不高，但它影响 Gemini OpenAI-compatible Endpoint 的基础工具调用可靠性，属于 Provider 适配层的重要问题。

### PR 讨论概览

今日 PR 数据未提供评论数或 reaction 数量，无法据此认定某项 PR 获得了最高社区反应。就功能影响而言，PR #6824 和 #6832 最值得关注：

- [#6824](https://github.com/HKUDS/nanobot/pull/6824)：MCP 工具发现和成本优化；
- [#6832](https://github.com/HKUDS/nanobot/pull/6832)：直接修复附件引用丢失。

---

## 5. Bug 与稳定性

按用户影响范围、触发条件和潜在数据损失程度排序如下。

### 严重

#### 1. 大图片可能在 Provider 502 后被静默丢弃

- **Issue：** [#6805](https://github.com/HKUDS/nanobot/issues/6805)
- **影响：** 上传成功，但模型最终未看到图片；用户可能得到基于错误上下文生成的回答，却没有明确失败提示。
- **风险：** 静默失败尤其危险，模型可能基于无图上下文作答而没有明确暴露错误。
- **修复 PR：** **暂无**
- **建议关注点：** 可配置最大图片尺寸、强制降采样、Provider 重试时保留完整多模态载荷，以及向用户暴露失败状态。

#### 2. Gemini OpenAI-compatible 工具调用协议不兼容

- **Issue：** [#6825](https://github.com/HKUDS/nanobot/issues/6825)
- **影响：** 工具调用可能错位、丢失，或在上下文压缩后触发 400。
- **风险：** 可能破坏长会话和并行工具调用流程。
- **修复 PR：** **暂无**
- **建议关注点：** 严格兼容 Gemini 的流式 `tool_calls` 格式，并在压缩后修正消息顺序或补充兼容逻辑。

### 中等

#### 3. 粘贴附件转换后丢失原始文本引用位置

- **Issue：** [#6827](https://github.com/HKUDS/nanobot/issues/6827)
- **影响：** “保持 A.png 不变，只修改 B.png”可能变为两个附件和“保持不变；只修改”，语义关系被破坏。
- **风险：** 多文件编辑任务中可能误改文件。
- **修复 PR：** **有，[PR #6832](https://github.com/HKUDS/nanobot/pull/6832)，当前待合并**
- **状态：** 已形成针对性补丁，等待审查和合入。

#### 4. Windows Microsoft Store Python 下 WebUI 浏览器启动失败

- **Issue：** [#6831](https://github.com/HKUDS/nanobot/issues/6831)
- **影响：** `nanobot webui` 启动时自动打开浏览器，可能显示“file not found”；交接文件存在，但浏览器无法访问。
- **风险：** 主要影响 Windows 特定发行版用户，属于启动与系统集成问题。
- **修复 PR：** **暂无**
- **建议关注点：** 避免依赖本地文件 URL 交接，改用 localhost HTTP 地址或兼容 Microsoft Store Python 的路径处理。

### 中低

#### 5. Shell 路径检查、拒绝模式、插件 MCP 与 SSRF 防护存在文档和实现边界差异

- **Issue：** [#6830](https://github.com/HKUDS/nanobot/issues/6830)
- **影响：** 文档中标注为“尽力而为”或“不覆盖”的安全检查，容易被用户理解为完整沙箱或全面 SSRF 防护。
- **风险：** 若文档表达不清，可能形成错误安全预期；同时暴露插件与 Shell 路径限制的实际缺口。
- **修复 PR：** **暂无**
- **建议关注点：** 明确区分路径规范化、Shell 沙箱、插件隔离和 SSRF 防护的保证边界，并在配置文档中统一表述。

---

## 6. 功能请求与路线图信号

### A. 通过 Agent 工具手动触发 Cron

- **Issue：** [#6829](https://github.com/HKUDS/nanobot/issues/6829)
- **场景：** 用户维护约二十多个定时任务，包括每日摘要、提醒，以及需要读取表格、计算并发送格式化消息的多步骤任务。
- **诉求：** 升级后测试、临时调整措辞或手动执行任务时，无需进入特定聊天或依赖非标准命令。
- **路线图判断：** **较高可能性进入后续版本。**
- **理由：** 用户场景明确，需求边界较集中，属于对现有 Cron 能力的产品化封装，可作为 Agent 可调用工具暴露。

### B. 子智能体 Profile

- **Issue：** [#1012](https://github.com/HKUDS/nanobot/issues/1012)
- **诉求：** 每个子智能体可配置模型、工具和预加载技能。
- **路线图判断：** **中长期方向，短期落地确定性较低。**
- **理由：** 涉及配置格式、权限边界、运行时隔离和向后兼容；但目前没有关联 PR，且 Issue 已被标记 stale。

### C. 开关式禁用 OpenClaw 风格文件功能

- **Issue：** [#6828](https://github.com/HKUDS/nanobot/issues/6828)
- **诉求：** 通过环境变量关闭 `SOUL.md`、`USER.md`、`heartbeat.md`、`tools.md` 等功能，同时保留更通用的 `AGENTS.md`、`SKILL.md`。
- **路线图判断：** **中等可能性。**
- **理由：** 实现成本可能较低，但需要明确功能名称、依赖关系以及是否应采用统一 feature flag 体系。

### D. MCP 服务目录与按需工具发现

- **关联 PR：** [#6824](https://github.com/HKUDS/nanobot/pull/6824)
- **方向：** 将 MCP 服务目录提前暴露给模型，仅按需拉取具体工具定义。
- **路线图判断：** **明确有价值，但是否进入下一版本暂不确定。**
- **理由：** 它同时解决上下文成本、工具发现率和模型误判三个问题；然而 PR 已关闭，需要确认关闭原因及替代方案。

### E. 统一技能 CRUD 工具

- **关联 PR：** [#3137](https://github.com/HKUDS/nanobot/pull/3137)
- **方向：** 用 `manage_skill` 替代分散的文件系统操作，并限制技能写入范围。
- **路线图判断：** **方向明确，短期合入概率偏低。**
- **理由：** 该 PR 长期存在冲突，说明实现与当前技能加载架构或主分支已发生偏离，可能需要重构后重新提交。

---

## 7. 用户反馈摘要

### 真实使用场景

- **多模态照片理解：** 用户会直接通过 WebUI 上传高分辨率手机照片，并期待模型准确描述内容；当前大图与重试链路可能破坏这一流程。参见 [#6805](https://github.com/HKUDS/nanobot/issues/6805)。
- **多文件精确编辑：** 用户在一条消息中同时引用多个附件，并依赖自然语言位置和文件名表达修改意图。当前转换过程会破坏语义。参见 [#6827](https://github.com/HKUDS/nanobot/issues/6827)。
- **个人助理与定时任务：** 用户将 NanoBot 用于每日摘要、提醒和多步骤计算任务，希望可以直接通过 Agent 触发任务并验证升级后的行为。参见 [#6829](https://github.com/HKUDS/nanobot/issues/6829)。
- **专业化子智能体：** 用户希望构建受限工具的研究 Agent，以及具备执行和文件能力的编程 Agent。参见 [#1012](https://github.com/HKUDS/nanobot/issues/1012)。
- **跨平台使用：** Windows Microsoft Store Python 用户遇到了 WebUI 自动打开失败，说明跨平台启动体验仍需加强。参见 [#6831](https://github.com/HKUDS/nanobot/issues/6831)。

### 满意点

- 附件上传和文件持久化本身能够成功，PR #6832 的针对性修复也表明用户提出的问题已有明确技术承接。
- 用户对多模态、工具调用、Cron、子智能体等能力的探索已经进入复杂真实场景，说明项目功能覆盖正在快速扩大。

### 不满意点与共性痛点

1. **错误不够透明：** 图片可能在重试后被静默丢弃，用户无法判断模型究竟是否收到附件。
2. **语义上下文在转换中丢失：** 文件虽然保留，但原消息中的文件引用位置被移除。
3. **Provider 兼容层不够稳健：** Gemini 等严格 OpenAI-compatible 端点存在协议差异。
4. **配置能力仍偏粗粒度：** 子智能体尚不能按角色限制工具、技能和模型。
5. **安全边界表达不一致：** 文档中的 best-effort、非沙箱和 SSRF 覆盖范围需要更明确。

---

## 8. 待处理积压

### [#1012：支持可配置子智能体 Profile

- **创建时间：** 2026-02-22
- **最近更新：** 2026-11-28
- **状态：** Open / stale
- **链接：** [Issue #1012](https://github.com/HKUDS/nanobot/issues/1012)

这是本批数据中最明显的长期积压事项。该需求拥有明确的 Agent 编排价值，但已持续约九个月。建议维护者至少给出阶段性结论：是否进入路线图、是否拆分为配置 Schema 与权限隔离两部分，或是否因已有替代能力而关闭。

### PR #3137：统一 `manage_skill` 工具

- **创建时间：** 2026-04-14
- **最近更新：** 2026-11-28
- **状态：** 已关闭 / 存在合并冲突
- **链接：** [PR #3137](https://github.com/HKUDS/nanobot/pull/3137)

该 PR 存续时间较长，最终因冲突关闭。建议维护者说明是否存在可复用设计，或重新拆分并基于当前主分支提交，以避免安全化技能 CRUD 方向长期停滞。

### PR #6824：MCP 服务目录工具发现

- **创建时间：** 2026-11-27
- **最近更新：** 2026-11-28
- **状态：** 已关闭
- **链接：** [PR #6824](https://github.com/HKUDS/nanobot/pull/6824)

虽然不是长期积压，但关闭原因不明。对于 MCP 工具数量较多的用户，该方向有明确成本和可用性价值，建议补充关闭说明、替代方案或重新开启计划。

---

## 项目健康度结论

**综合健康度：中等偏活跃，但稳定性仍需优先投入。**

- **开发活跃度较高：** 24 小时内 8 个 Issue、3 个 PR 更新，功能与缺陷讨论连续。
- **响应与交付一般：** 今日有 2 个 PR 关闭、1 个待合并，但无版本发布，也没有大型功能正式合入。
- **稳定性压力上升：** 多模态静默失败、Provider 工具调用兼容、附件语义丢失和 Windows 启动问题同时出现。
- **路线图信号清晰：** Cron 手动触发较可能近期落地；子智能体 Profile、MCP 工具发现和统一技能管理属于中长期架构议题。
- **维护重点建议：**
  1. 优先修复大图静默失败和 Gemini 工具调用兼容；
  2. 尽快审查并合入 [PR #6832](https://github.com/HKUDS/nanobot/pull/6832)；
  3. 为已关闭或长期积压的 MCP、技能管理及子智能体需求补充明确状态；
  4. 在下一版本发布前集中执行跨 Provider、视觉输入和 Windows 环境回归测试。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**日期：2026-11-29**  
**统计范围：过去 24 小时**  
**总体判断：项目处于高活跃但安全治理承压的阶段。** 今日共有 5 条 Issue 和 5 条 PR 更新，Issue 新开/活跃 3 条、关闭 2 条，PR 待合并 2 条、关闭 3 条；无新版本发布。社区主要围绕模型兼容性、Provider 扩展和访问控制安全性展开讨论，安全边界问题成为今日最值得关注的主题。

---

## 1. 今日速览

- 过去 24 小时共更新 **5 条 Issues、5 条 PR**，整体沟通活跃度较高。
- 新增 2 条安全相关 Bug 报告，均指出 `restrict_to_workspace`、文件隔离及命令拦截存在可绕过路径，暴露出当前安全护栏与文档承诺之间存在明显差距。
- PR 侧新增 LLMTR OpenAI-compatible Provider 支持，并修复巴西葡萄牙语 Web UI 标签；另有 3 个较早的 PR 被关闭或合并收尾。
- 今日没有版本发布，当前变更尚未形成正式发行；开放 PR 仅 2 条，合并吞吐有限。
- 社区对项目仍有关注，但也出现“上游维护停滞、转向活跃 Fork”的讨论，项目维护连续性需要重点观察。

---

## 3. 项目进展

### 今日合并/关闭的重要 PR

### Anthropic 原生 Messages API 协议支持已关闭

- **PR #1158**：新增 `anthropic-messages` 协议前缀，支持 Anthropic 原生 `/v1/messages` API 格式，原计划解决仅支持 Anthropic 原生协议的服务无法接入的问题。
- 今日状态：**CLOSED**
- 链接：[PR #1158](https://github.com/sipeed/picoclaw/pull/1158)

**推进价值：**  
扩大了 PicoClaw 对 Anthropic 兼容服务的适配范围，尤其适合只能提供原生 Messages API 的代理或兼容服务。

**需要注意：**  
从给定摘要无法确认该 PR 是被合并后关闭，还是未合并而关闭，因此不应将其表述为已经进入正式版本。

### 合并型修复 PR #1555 已关闭

- **PR #1555**：汇总合并 PR #1390、#1389、#1383、#1381 的相关修复。
- 今日状态：**CLOSED**
- 链接：[PR #1555](https://github.com/sipeed/picoclaw/pull/1555)

**推进价值：**  
用于集中处理多项既有修复，降低零散 PR 的维护成本。

### 合并型修复 PR #1558 已关闭

- **PR #1558**：汇总合并 PR #1344、#1342、#1341、#1331 的相关修复。
- 今日状态：**CLOSED**
- 链接：[PR #1558](https://github.com/sipeed/picoclaw/pull/1558)

**推进价值：**  
同样是历史修复的集中收尾，有助于缩短积压修复链路。

### 整体推进评估

今日 PR 更新数量不低，但真正明确处于开放、可直接合入状态的功能变更只有两项：

1. [PR #3478](https://github.com/sipeed/picoclaw/pull/3478)：巴西葡萄牙语标签修复；
2. [PR #3471](https://github.com/sipeed/picoclaw/pull/3471)：LLMTR Provider 支持。

因此，项目整体呈现“**问题发现快、安全讨论密集、版本落地较慢**”的特征。由于今日无发布，这些改动对正式用户的影响仍需等待后续合并与发版。

---

## 4. 社区热点

### 讨论最活跃：Issue #3417

- **标题：** Active Fork & Continued Maintenance: afjcjsbx/picoclaw
- **状态：** OPEN
- **评论数：** 6，为今日 Issues 中最高
- **创建时间：** 2026-10-06
- **更新时间：** 2026-11-28
- 链接：[Issue #3417](https://github.com/sipeed/picoclaw/issues/3417)

**核心诉求：**  
社区成员认为主仓库可能处于维护不足状态，但项目仍有明显用户需求，因此建立了持续维护的 Fork，希望延续开发和社区活动。

**诉求背后的信号：**

- 用户对项目仍有较高使用意愿；
- 维护响应速度、问题关闭策略和发布连续性可能已经影响信任；
- 社区开始自发寻找长期维护落点；
- 若主仓库长期不发布版本，Fork 可能分流贡献者和用户。

**建议关注：**  
主仓库应明确维护状态、Issue/PR 处理策略及发布计划，避免用户长期停留在“是否仍维护”的不确定状态。

### 获赞最多：Issue #3369

- **标题：** Add OpenCode Go session header support
- **状态：** CLOSED
- **评论数：** 3
- **点赞数：** 4，为今日 Issues 中最高
- 链接：[Issue #3369](https://github.com/sipeed/picoclaw/issues/3369)

**核心诉求：**  
为 OpenCode Go 请求增加与当前会话关联的 `x-opencode-session` 请求头，同时明确该需求只适用于 OpenCode Go，不应影响标准 OpenCode Zen。

**社区价值：**  
这是典型的真实集成场景，说明用户不仅把 PicoClaw 当作本地聊天工具，也在将其接入 OpenCode 等外部智能体工作流。

### 新增高热 Bug：Issue #3480

- **标题：** Guards cover less than the docs suggest
- **状态：** OPEN
- **评论数：** 0
- 链接：[Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)

**核心问题：**

- MCP 工具可能不受到 workspace 限制；
- `edit_file` / `append_file` 可能不受 subprocess isolation 约束；
- exec deny patterns 在命令词被引用后可能失效；
- 同一类操作通过不同工具或调用路径时，安全策略覆盖不一致。

**诉求背后的信号：**  
用户关注的不只是“某个函数能否绕过”，而是安全规则能否在所有入口统一执行。这是当前最值得维护者优先处理的问题之一。

---

## 5. Bug 与稳定性

### 严重：高危——工作区与路径安全检查可能被绕过

- **Issue：** [#3479](https://github.com/sipeed/picoclaw/issues/3479)
- **状态：** OPEN
- **优先级判断：高**
- **已有 fix PR：** 暂未发现

**问题范围：**

- `allow-path` 的相邻路径可能绕过限制；
- 符号链接目录可能绕过路径校验；
- 校验后、命令执行前进行路径替换可能形成 TOCTOU 风险；
- `.git` 指针文件可能造成路径或工作区边界判断偏差。

**风险：**  
在默认启用 `restrict_to_workspace: true` 的情况下，用户可能预期系统只能访问工作区文件，但实际存在绕开限制的路径。若产品被部署在共享主机、自动化环境或处理不可信输入，影响可能被放大。

**修复方向建议：**

1. 统一执行前的真实路径解析；
2. 对路径组件逐级进行 canonicalization；
3. 明确处理符号链接及 `.git` 文件/指针边界；
4. 缩小文件检查与实际打开、写入之间的竞态窗口；
5. 为路径逃逸建立统一回归测试矩阵。

---

### 严重：高危——安全护栏在不同工具入口之间不一致

- **Issue：** [#3480](https://github.com/sipeed/picoclaw/issues/3480)
- **状态：** OPEN
- **优先级判断：高**
- **已有 fix PR：** 暂未发现

**问题范围：**

- MCP 工具未完整应用 workspace 限制；
- `edit_file` / `append_file` 未完整应用隔离策略；
- exec deny patterns 对带引号的命令词可能失效；
- 文档所述安全能力与实际执行路径不一致。

**风险：**  
安全策略如果只在部分入口生效，会形成典型的“旁路执行”问题。用户难以仅凭配置和文档判断哪些操作真正受到保护。

**修复方向建议：**

- 将路径限制、工具限制、命令解析和 deny pattern 检查下沉为所有工具共享的统一策略层；
- 避免依赖简单的字符串匹配处理 shell 引用；
- 对 MCP、文件工具和 exec 建立同一套策略一致性测试。

---

### 中等：未知 Provider 前缀的大小写校验可能破坏上游模型 ID

- **Issue：** [#3454](https://github.com/sipeed/picoclaw/issues/3454)
- **状态：** CLOSED，标记为 `stale`
- **优先级判断：中**
- **已有 fix PR：** 未见明确关联 PR

**问题描述：**  
对于 `ACME/gpt-4o-mini` 这类前缀大小写敏感的上游模型命名空间，界面会提示应改为小写；用户点击 “Fix” 后可能破坏有效模型标识。

**影响：**  
主要表现为模型配置被错误改写、服务调用失败或兼容性问题，风险低于安全边界问题，但会直接影响自定义 Provider 用户。

**关闭状态提示：**  
该 Issue 以 `stale` 关闭，不等于问题已有代码修复。若能力仍存在，关闭标签不应替代实际验证。

---

### 低：OpenCode Go 会话头支持需求

- **Issue：** [#3369](https://github.com/sipeed/picoclaw/issues/3369)
- **状态：** CLOSED，标记为 `stale`
- **优先级判断：低至中，偏功能需求**
- **已有 fix PR：** 未见明确关联 PR

**说明：**  
该问题已关闭，但摘要未给出对应实现或修复依据。若 OpenCode Go 集成仍缺少 `x-opencode-session`，建议重新核验实际行为，而不是仅依据关闭状态判断需求已完成。

---

## 6. 功能请求与路线图信号

### LLMTR 作为 OpenAI-compatible Provider

- **PR：** [#3471](https://github.com/sipeed/picoclaw/pull/3471)
- **状态：** OPEN
- **作者：** @knowhycodata
- **更新时间：** 2026-11-28

**内容：**

- 新增命名 Provider `llmtr`；
- 默认 API Base 为 `https://llmtr.com/v1`；
- 不预加载目录模型，需要用户在 `model_list` 中固定模型；
- 避免覆盖其他 Provider 的配置。

**路线图判断：高概率纳入近期版本。**

该 PR 范围明确、实现方式符合现有 Provider 架构，且不需要预置模型列表。若测试和配置兼容性检查通过，较适合进入下一次小版本发布。

### Anthropic 原生协议支持

- **PR：** [#1158](https://github.com/sipeed/picoclaw/pull/1158)
- **状态：** CLOSED

**路线图判断：需求明确，但合入状态不明确。**

原生 Anthropic Messages API 兼容具有实际用户价值；但该 PR 创建时间较长，当前已关闭。建议确认其功能是否通过其他 PR 或替代实现进入主分支。

### OpenCode Go session header 支持

- **Issue：** [#3369](https://github.com/sipeed/picoclaw/issues/3369)
- **状态：** CLOSED / stale

**路线图判断：中等可能，需重新确认需求。**

该需求已有较高社区反应，且作用域清楚，但尚无明确关联实现 PR。若 OpenCode Go 是重要使用场景，可考虑重新开放或以新 Issue/PR 延续。

### 巴西葡萄牙语 Web UI 本地化修复

- **PR：** [#3478](https://github.com/sipeed/picoclaw/pull/3478)
- **状态：** OPEN
- **更新时间：** 2026-11-29

**内容：**

- 统一 OpenAI 登录流程中的“设备代码”相关巴西葡萄牙语翻译；
- 修复四处部分或完全仍为英文的界面标签。

**路线图判断：高概率进入下一次发布。**

这是低风险、边界清晰的文案修复，适合随下一次例行更新合入。

### 模型标识大小写保护

- **Issue：** [#3454](https://github.com/sipeed/picoclaw/issues/3454)

**路线图判断：建议作为兼容性修复纳入近期版本。**

对于自定义 Provider，模型前缀和命名空间不应被无条件小写化。更合理的行为是仅对 PicoClaw 已知 Provider 做提示，对未知 Provider 保留用户原始大小写。

---

## 7. 用户反馈摘要

### 真实使用场景

- 用户会将 PicoClaw 接入 **OpenCode Go**，并依赖会话级请求头维持会话上下文，说明其使用场景已从简单聊天扩展到智能体协作链路。[Issue #3369](https://github.com/sipeed/picoclaw/issues/3369)
- 用户会接入 **LLMTR 等 OpenAI-compatible 服务**，并希望在 `model_list` 中独立配置模型，同时避免覆盖其他 Provider 设置。[PR #3471](https://github.com/sipeed/picoclaw/pull/3471)
- 用户高度依赖 **原生 Anthropic Messages API 服务** 的兼容性。[PR #1158](https://github.com/sipeed/picoclaw/pull/1158)

### 主要痛点

1. **维护连续性不确定**  
   社区已建立主动维护的 Fork，表明部分用户担心主仓库停滞。[Issue #3417](https://github.com/sipeed/picoclaw/issues/3417)

2. **安全承诺与实际行为不一致**  
   用户发现 workspace 限制、工具隔离和命令拦截存在旁路，且多条路径在文档中被描述为受保护。[Issue #3479](https://github.com/sipeed/picoclaw/issues/3479)、[Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)

3. **自定义 Provider 兼容性不足**  
   未知 Provider 前缀可能被错误规范化，破坏大小写敏感的上游模型 ID。[Issue #3454](https://github.com/sipeed/picoclaw/issues/3454)

4. **外部智能体协议细节缺失**  
   OpenCode Go 需要专门的会话头，当前 OpenAI-compatible Provider 无法直接映射该会话上下文。[Issue #3369](https://github.com/sipeed/picoclaw/issues/3369)

5. **界面本地化不完整**  
   巴西葡萄牙语界面仍混有英文设备代码标签，影响最终用户体验。[PR #3478](https://github.com/sipeed/picoclaw/pull/3478)

### 满意与积极信号

- OpenCode Go 会话头需求获得 **4 个点赞**，反映相关集成场景有明确用户价值。[Issue #3369](https://github.com/sipeed/picoclaw/issues/3369)
- LLMTR PR 提供了独立 Provider 配置，避免覆盖既有服务配置，属于低摩擦兼容方案。[PR #3471](https://github.com/sipeed/picoclaw/pull/3471)
- 社区愿意主动建立 Fork 并继续维护，反映项目仍有较强生命力。[Issue #3417](https://github.com/sipeed/picoclaw/issues/3417)

---

## 8. 待处理积压

### 优先级高：安全边界问题尚无公开 fix PR

- [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479)
- [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)

**处理建议：**  
在下一版本发布前完成统一策略修复和回归测试。若短期无法立即修复，应在发行说明和配置文档中明确已知限制，避免用户误以为所有工具入口均受到同等保护。

### 优先级高：维护状态与 Fork 分流风险

- [Issue #3417](https://github.com/sipeed/picoclaw/issues/3417)

该 Issue 自 2026-10-06 创建以来持续更新，是今日评论最多的线程。维护者应尽快回应项目是否继续维护、版本发布节奏及社区治理方案。

### 优先级中：开放 Provider 与本地化 PR 等待合并

- [PR #3471](https://github.com/sipeed/picoclaw/pull/3471)
- [PR #3478](https://github.com/sipeed/picoclaw/pull/3478)

两项变更均已具备明确范围，但今日仍处于开放状态。建议完成 CI、配置兼容和界面回归检查后尽快合入，以缩短“有贡献但无发布”的周期。

### 优先级中：长期 PR 的关闭状态需要核验

- [PR #1158](https://github.com/sipeed/picoclaw/pull/1158)
- [PR #1555](https://github.com/sipeed/picoclaw/pull/1555)
- [PR #1558](https://github.com/sipeed/picoclaw/pull/1558)

这些 PR 创建于较早时期，今日集中关闭。若其中包含仍未进入主分支的重要能力或修复，建议补充替代 PR、提交记录或关闭原因，避免功能在关闭过程中丢失。

### 优先级中：以 stale 关闭但可能仍需验证的问题

- [Issue #3454](https://github.com/sipeed/picoclaw/issues/3454)
- [Issue #3369](https://github.com/sipeed/picoclaw/issues/3369)

两条 Issue 均带有 `stale` 状态。建议不要仅依赖自动关闭状态，而应通过代码、测试或文档确认相关行为是否已经解决。

---

## 项目健康度结论

**健康度：中等偏高，但存在明显安全与维护风险。**

- **积极面：** Issue/PR 更新数量较多；Provider 兼容、本地化和外部智能体集成需求持续出现；社区仍愿意贡献和维护。
- **风险面：** 两条新安全问题直接触及核心安全承诺；项目无版本发布；开放 PR 数量有限；社区对上游维护连续性产生疑虑。
- **近期重点：** 优先修复 [#3479](https://github.com/sipeed/picoclaw/issues/3479) 与 [#3480](https://github.com/sipeed/picoclaw/issues/3480)，随后合并 [#3471](https://github.com/sipeed/picoclaw/pull/3471) 和 [#3478](https://github.com/sipeed/picoclaw/pull/3478)，并尽快发布包含修复和兼容性更新的版本。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报

**统计日期：2026-11-29**  
**数据范围：过去 24 小时 GitHub 仓库更新**

## 1. 今日速览

- 过去 24 小时共更新 **1 条 Issue**，无新增评论、点赞或关闭记录；**PR、版本发布均为 0**。
- 今日唯一动态是 QA 报告的工具权限边界问题：Shell 工具可写入工作区之外，而 `write_file` 会拒绝相同路径，文档也未明确该限制仅适用于文件工具。
- 仓库当前呈现“**低活跃、缺陷待澄清**”状态：问题已获得曝光，但尚无维护者响应、修复 PR 或版本发布形成闭环。
- 今日没有代码合入，也无 release，因此无法观察到明确的功能推进；项目健康度暂评为**中等偏低**，主要风险集中在工具安全边界和文档一致性。

## 2. 版本发布

过去 24 小时无新版本发布。

## 3. 项目进展

- 今日无 PR 创建、更新、合并或关闭，项目没有可确认的代码级功能或修复进展。
- 唯一新增事项为 QA Issue [#8175](https://github.com/nearai/ironclaw/issues/8175)，其价值在于揭示两个内置工具对工作区路径限制的处理不一致。
- 该 Issue 尚未进入修复阶段，也没有关联的 fix PR。若后续补充统一限制、权限校验或文档说明，将直接改善工具行为的可预测性与安全性。

## 4. 社区热点

### 主要热点：Shell 与文件工具的工作区写入边界不一致

- **Issue**：[#8175 — Shell tool writes outside the workspace where write_file refuses](https://github.com/nearai/ironclaw/issues/8175)
- **状态**：Open
- **创建/更新时间**：2026-11-29
- **互动数据**：0 评论、0 点赞
- **报告环境**：本地克隆；`ironclaw-v1.4.1`，commit `b011eb3`
- **功能区域**：内置工具 `builtin__write_file` 与 `builtin__shell` 的工作区路径限制

虽然该 Issue 是过去 24 小时唯一动态，因此属于数据意义上的“最活跃条目”，但其实际社区互动热度很低。其核心诉求是：

1. 明确 Shell 是否应当允许写入工作区之外；
2. 若限制仅针对文件工具，应在用户文档和工具描述中明确说明；
3. 避免用户误以为所有内置工具共享相同沙箱边界；
4. 降低工具调用时误写文件、路径越界或不可预期副作用的风险。

## 5. Bug 与稳定性

### 中等严重度：工作区写入限制在不同内置工具间不一致

- **问题**：[Issue #8175](https://github.com/nearai/ironclaw/issues/8175)
- **表现**：`builtin__shell` 可以写入工作区之外的路径，而 `builtin__write_file` 对同类路径执行拒绝。
- **潜在影响**：
  - 用户无法可靠判断工作区限制是否适用于全部文件写入操作；
  - 文档、工具描述与实际行为之间可能存在认知偏差；
  - 若 Shell 原本应受同等限制，则可能构成路径沙箱绕过；
  - 即使属于有意设计，不同工具间缺少显式说明也会带来安全与维护风险。
- **修复状态**：**尚无 fix PR**。
- **建议处理方向**：
  1. 确认产品层面的预期策略：统一限制，或明确区分 Shell 与文件工具；
  2. 若应统一限制，在 Shell 执行入口增加工作区路径校验；
  3. 若工具策略不同，在工具描述、权限说明及用户文档中明确边界；
  4. 增加覆盖绝对路径、父目录路径及符号链接逃逸场景的回归测试。

除上述问题外，数据中未提供今日新增崩溃、回归或性能故障报告。

## 6. 功能请求与路线图信号

- 今日没有明确的新功能需求，也没有待合并 PR，因此没有足够证据判断任何功能会被纳入下一版本。
- [#8175](https://github.com/nearai/ironclaw/issues/8175) 更接近**工具安全语义与文档完善信号**，而非独立功能请求。
- 值得关注的下一版本候选方向包括：
  - 统一或分层定义 Shell、文件工具的工作区访问策略；
  - 在工具调用前提供清晰的路径边界反馈；
  - 补充路径越界与符号链接逃逸测试；
  - 更新内置工具说明，明确哪些限制仅适用于 `builtin__write_file`。
- 由于当前无关联 PR、里程碑或维护者计划，上述方向尚未形成已确认的路线图承诺。

## 7. 用户反馈摘要

今日 Issue 没有评论，因而无法提炼更多真实用户的评价、满意点或具体使用反馈。

从 [#8175](https://github.com/nearai/ironclaw/issues/8175) 可确认的用户痛点包括：

- 用户对“工作区限制”的适用对象存在误解；
- 相同写入意图在不同工具上得到不一致结果；
- 现有文档没有明确说明限制只作用于文件工具；
- QA 环境中的行为可能与用户依据文档形成的预期不符。

目前没有关于满意度、复现频率或业务影响的进一步数据，不宜扩大结论。

## 8. 待处理积压

- 本次数据仅包含过去 24 小时动态，无法判断仓库是否存在更长期未响应的 Issue 或 PR，因此不宜虚构积压规模。
- 当前最需要维护者关注的是新建的 [#8175](https://github.com/nearai/ironclaw/issues/8175)：应尽快确认预期行为、评估是否涉及沙箱安全边界，并决定通过代码修复、测试补充还是文档澄清来关闭问题。
- 建议后续跟进：
  - 是否添加维护者回复；
  - 是否创建关联修复 PR；
  - 是否提供统一策略或明确区分不同工具；
  - 是否将相关约束加入 `ironclaw-v1.4.1` 之后的版本说明与升级指引。

---

**综合健康度判断：中等偏低。** 今日没有代码合并或发布，仓库活跃度较低；唯一新增 QA 缺陷暴露了内置工具权限边界与文档之间的潜在不一致。该问题本身未显示广泛用户影响，但因涉及文件写入安全语义，仍建议作为高优先级澄清与修复事项跟踪。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**日报日期：2026-11-29**  
**数据范围：过去 24 小时 GitHub 仓库更新**

## 1. 今日速览

- 今日项目活跃度较低，共记录 **1 条 PR 更新、0 条 Issue 更新、0 个新版本发布**。
- 唯一动态为 PR [#3243](https://github.com/netease-youdao/LobsterAI/pull/3243)，涉及 **Cowork 聊天 UI、DSH 原生附件协议对齐及 macOS 沙盒粘贴修复**，目前已关闭。
- 今日没有新增公开 Issue，也没有可见的用户评论、点赞或持续讨论，因此无法判断社区需求热度或维护响应效率。
- 从更新内容看，项目正在加强 Cowork 与 DSH 原生能力的集成，并减少前端冗余处理；但由于 PR 状态仅显示为 **CLOSED**，数据中未明确其是否以合并方式完成，不能据此确认对应能力已进入正式版本。
- 综合评估：**开发活动低但方向明确；版本与社区健康度信息不足，透明度一般。**

---

## 3. 项目进展

### PR #3243：对齐 DSH 原生附件流程并优化 Cowork 聊天 UI

- **状态**：CLOSED  
- **作者**：@fisherdaddy  
- **创建/更新时间**：2026-11-29  
- **评论数**：未提供  
- **链接**：[PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)

该 PR 摘要显示，主要工作包括：

1. **对齐 DSH 原生附件机制**
   - 将附件接入、暂存与上传流程对齐 DSH 原生 `fileUploads`。
   - 使用 `POST /api/session/uploadFileBinary` 作为二进制上传接口。
   - 接入 `receiptId` 协议，增强附件上传及回执链路的一致性。

2. **减少前端冗余处理**
   - 移除前端画布重新压缩流程。
   - 移除 `.cowork-temp` 重复文件链路，降低重复计算、临时文件管理复杂度及潜在兼容性问题。

3. **修复 macOS 沙盒环境粘贴问题**
   - 面向 macOS sandbox 场景优化文件或附件粘贴行为，改善 DSH 原生附件交互的一致性。

4. **优化 Cowork 聊天 UI**
   - 调整聊天与附件相关界面和交互，覆盖 renderer、build、docs、main、cowork、artifacts 等多个模块。

**推进程度评估**：该 PR 覆盖附件协议、前端处理、跨平台兼容和聊天体验多个层面，属于较完整的功能整合工作。其完成有助于降低 Cowork 与 DSH 原生能力之间的实现分叉。不过，数据未提供明确的合并记录、测试结果或发布计划，**无法确认这些改动是否已经进入用户可用的正式版本**。

---

## 4. 社区热点

今日没有新开或活跃 Issue，也没有可见的评论或点赞数据。唯一有动态的条目为：

- [PR #3243 — align DSH native attachments and refine cowork chat UI](https://github.com/netease-youdao/LobsterAI/pull/3243)
  - 评论数：未提供
  - 点赞数：0
  - 今日关注点：DSH 原生附件协议、macOS 沙盒粘贴及 Cowork 聊天 UI 优化。

**诉求分析**：虽然该 PR 没有形成公开讨论，但改动方向反映出当前开发重点可能包括：

- 降低前端附件压缩和临时文件复制带来的性能损耗；
- 提升附件上传协议与 DSH 原生实现的一致性；
- 改善 macOS 受限运行环境下的粘贴兼容性；
- 提升 Cowork 聊天及附件交互体验。

由于缺乏评论和社区投票数据，以上判断主要来自代码变更范围，不能替代真实用户需求信号。

---

## 5. Bug 与稳定性

### 已知修复项

#### macOS 沙盒环境下的粘贴问题

- **关联 PR**：[PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)
- **修复状态**：PR 已关闭，但数据未明确是否合并。
- **影响范围**：主要影响 macOS sandbox 环境中的 Cowork/DSH 附件粘贴操作。
- **严重程度评估**：中等。若影响核心输入链路，可能导致用户无法正常粘贴附件或内容，但当前没有崩溃、回归报告及用户影响数据。

#### DSH 原生附件接入与临时文件重复问题

- **关联 PR**：[PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)
- **修复状态**：PR 已关闭，合并状态不明确。
- **潜在风险**：原流程涉及前端画布重新压缩和 `.cowork-temp` 重复文件，可能造成额外 CPU/内存消耗、临时文件残留、上传链路不一致或附件保真问题。
- **严重程度评估**：中等偏低，更偏向稳定性、可靠性和资源效率优化。

今日没有新增 Bug、崩溃或回归 Issue，也没有独立的 fix PR 记录可供交叉验证。

---

## 6. 功能请求与路线图信号

今日没有新开的功能请求 Issue，不能确认用户是否提出了新的路线图诉求。结合 [PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243)，可见以下方向具备进入后续版本的潜力：

1. **Cowork 与 DSH 原生附件协议统一**
   - 原生 `fileUploads`、二进制上传接口和 `receiptId` 回执机制说明，附件体系正在向统一后端协议收敛。
   - 后续可能继续清理前端自定义处理路径，降低双轨实现带来的维护成本。

2. **附件处理性能优化**
   - 移除前端画布重新压缩，可改善上传耗时、内存占用及大文件处理体验。
   - 若后续提供性能指标或回归测试结果，该能力可能作为正式版本亮点发布。

3. **macOS 沙盒兼容性完善**
   - 该修复表明项目正关注受限环境下的文件访问、粘贴与附件接入问题。
   - 后续可能扩展至更多系统权限边界、文件类型或特殊剪贴板场景。

4. **Cowork 聊天体验迭代**
   - PR 同时覆盖聊天 UI，说明附件能力改造与交互优化正在协同推进。
   - 可能继续优化附件状态展示、上传反馈、失败重试和跨平台一致性。

由于今日没有新版本发布，也没有明确的 milestone、roadmap 或 release note，以上仅为基于开发活动的路线图信号。

---

## 7. 用户反馈摘要

今日没有新增 Issue，也没有可见的 Issue 评论，因此无法提炼真实用户反馈。以下仅为根据 [PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243) 推断的潜在使用痛点：

- macOS 沙盒环境中粘贴附件可能失败或行为不一致；
- 前端重新压缩附件可能带来等待时间增加、画质损失或额外资源消耗；
- `.cowork-temp` 重复存储可能增加临时文件管理复杂度；
- Cowork 与 DSH 附件处理路径不一致，可能导致上传状态、回执和异常处理体验不统一。

目前没有数据支持用户对这些改进的满意程度，也没有证据表明相关痛点已由正式版本验证解决。

---

## 8. 待处理积压

过去 24 小时未发现待处理或长期未响应的 Issue/PR 积压：

- 新开/活跃 Issue：0
- 待合并 PR：0
- 已合并/关闭 PR：1
- 今日关闭的 [PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243) 未显示为待合并积压。

需要注意的是，**“无待处理积压”不代表仓库全局不存在长期积压**，因为本次数据仅覆盖过去 24 小时，且没有提供历史 Issue/PR 队列。建议后续日报补充以下指标：

- 开放 Issue/PR 总数及超过 30/90 天未更新的数量；
- 无 maintainer 响应的 Issue/PR；
- 已关闭但未合并 PR 的关闭原因；
- PR 的测试、review、合并及回滚状态。

---

## 今日结论

LobsterAI 今日整体处于**低活跃度、单点推进**状态。[PR #3243](https://github.com/netease-youdao/LobsterAI/pull/3243) 聚焦 DSH 原生附件协议统一、macOS 沙盒粘贴修复及 Cowork 聊天 UI 优化，技术方向具有明确的稳定性和维护价值。但 PR 关闭方式不明确、没有发布记录且缺乏社区反馈，尚不能确认改动已稳定交付。当前项目健康度可评估为：**开发节奏平稳但活跃偏低，交付透明度与用户反馈信号不足。**

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**统计日期：2026-11-29**  
**数据范围：过去 24 小时 GitHub Issues 与 PR 更新**  
**整体判断：活跃度较高，但稳定性与治理安全风险上升。**

---

## 1. 今日速览

过去 24 小时共更新 **8 条 Issues、6 条 PR**，其中 **7 条 Issue 新开或持续活跃、1 条 Issue 关闭**，以及 **5 条 PR 待合并、1 条 PR 关闭**；当日没有新版本发布。

今日反馈集中在四个方向：**治理规则绕过与文本匹配缺陷、Windows 兼容性、模型/渠道加载失败、桌面端渲染与交互问题**。其中两项治理安全 Issue 明确指出批量工具、MCP、子代理及沙箱文件工具存在未经过完整检查的路径，值得优先处理。

PR 侧既有模型发现兼容性修复，也有 Code Mode 隔离、Cron 默认工作区解析等工程修复；同时，**llama.cpp GPU、MLX 本地模型引擎和运行时自动更新**仍是重要路线图信号。不过高优先级安全问题和 Windows 回归较多，当前项目健康度可评估为：**开发活跃、路线清晰，但发布前质量与安全收口压力偏高**。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此暂无新增版本说明、破坏性变更或迁移注意事项。

当前 Issues 涉及多个实际运行版本，包括：

- `2.3.0-beta.2` 的 Git 长路径与微信渠道问题；
- `2.3.0-post1` 的模型加载失败；
- `2.3.1b1` 的 Windows 桌面端显示问题。

这说明不同 Beta、Post 与 Beta 版本仍可能存在分叉问题，正式发布前需要明确支持矩阵并完成回归验证。

---

## 3. 项目进展

### 已关闭或合并的重要 PR

#### PR #8854：Console 会话历史支持键盘聚焦

- **状态：** 已关闭，未合并
- **目标：** 将 SDK 的反向消息滚动容器设置为可命名、可聚焦区域，使浏览器可以通过方向键和 Page Up/Page Down 滚动会话历史，同时不影响输入框和嵌套控件的焦点行为。
- **影响：** 改善 Console 的无障碍体验与纯键盘操作能力。
- **相关 Issue：** [#8844](https://github.com/agentscope-ai/QwenPaw/issues/8844)
- **链接：** [PR #8854](https://github.com/agentscope-ai/QwenPaw/pull/8854)

尽管 PR 已关闭，但它明确沉淀了会话历史区域缺少键盘可访问性的诉求，后续可能需要重开或以其他方式修复。

### 待合并的重要 PR

#### PR #8974：OpenAI 兼容模型发现支持 `max_input_tokens`

- **状态：** 待合并
- **内容：** 在 `OpenAIProvider._normalize_models_payload()` 的候选上下文字段中加入 `max_input_tokens`，与 Anthropic Provider 和 DashScope Discovery 保持一致，并保留既有字段优先级。
- **价值：** 有望提升第三方 OpenAI 兼容服务的模型发现与上下文窗口识别成功率。
- **关联 Issue：** [#8890](https://github.com/agentscope-ai/QwenPaw/issues/8890)
- **链接：** [PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)

这是今日最直接、范围较小的兼容性修复，建议优先验证并合并。

#### PR #8966：隔离 Code Mode 在子代理回合中的执行工具上下文

- **状态：** 待合并
- **内容：** 修复 `run_code` 执行脚本工具时，单工具 `Toolkit` 和 `current_script_tool_call` 状态泄漏到进程内子代理回合的问题。
- **价值：** 防止不同执行上下文之间的状态污染，降低子代理调用脚本工具时出现异常行为的概率。
- **链接：** [PR #8966](https://github.com/agentscope-ai/QwenPaw/pull/8966)

这是隔离性和可靠性修复，适合作为近期稳定性版本的重点合入项。

#### PR #8965：修复 Cron 动作无法解析默认工作区

- **状态：** 待合并
- **内容：** 不再通过已从 `MultiAgentManager` 移除的 `_workspaces` 属性查找默认工作区，改为直接从 `agents` 中查询。
- **关联 Issue：** [#8960](https://github.com/agentscope-ai/QwenPaw/issues/8960)
- **影响：** 可避免默认工作区已经加载时，Cron 任务列表仍返回 HTTP 500。
- **链接：** [PR #8965](https://github.com/agentscope-ai/QwenPaw/pull/8965)

该修复针对明确回归，且修改范围较小，建议尽快完成测试和合入。

#### PR #8649 / #8647：本地模型引擎与运行时自动更新

- **状态：** 均待合并
- **PR #8649：** llama.cpp GPU 控制与运行时自动更新，建议优先合并。
- **PR #8647：** 在 #8649 基础上增加受管 MLX 引擎和运行时自动更新，属于堆叠式 PR。
- **关联 PR：** [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 涉及后续 Console 侧工作。
- **链接：**
  - [PR #8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)
  - [PR #8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)

这一组 PR 显示出 QwenPaw 正持续强化本地模型部署能力，但体量较大、依赖顺序明确，合并前需要验证 macOS/Apple Silicon 场景、运行时升级回滚和版本兼容性。

### 进展评估

今日没有已合并 PR，因此从 GitHub 合并结果看，代码净推进有限；但已有 **4 个较明确、可快速合入的修复型 PR**，另有 **2 个本地模型基础设施大型 PR**。项目功能方向仍然活跃，不过今日主要矛盾已从“新增能力”转向“安全治理、Windows 兼容性和跨模块回归”。

---

## 4. 社区热点

### 1. 治理规则按“书写文本”而非“实际目标”匹配

- **Issue：** [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)
- **状态：** 今日新开，1 条评论
- **热度：** 今日新增 Issue 中治理方向影响面最广的问题之一

**核心诉求：**

用户指出治理规则、File Guard 和 Tool Guard 当前匹配的是模型写入的命令字符串、路径或 URL，而不是命令最终访问的对象。这会导致：

- 同一动作使用不同写法时可能绕过规则；
- 路径在检查后、执行前发生变化时存在时间窗口；
- 规则系统看似启用，实际保护范围与用户理解不一致。

这反映出用户对安全机制的核心期待不是“有规则”，而是“规则能覆盖等价目标和真实执行路径”。该问题需要从字符串黑名单思路升级到命令解析、规范化路径、符号链接解析和执行前二次校验。

### 2. 多种工具调用绕过治理检查

- **Issue：** [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)
- **状态：** 今日新开，1 条评论
- **热度：** 安全风险最高、值得优先响应的问题

**涉及路径：**

- `run_tool_batch` 包装的调用；
- MCP 工具；
- STRICT 模式下的 `spawn_subagent`；
- 沙箱中的文件工具；
- 无效自定义规则的异常处理。

**核心诉求：**

用户希望所有具备实际执行能力的工具调用，无论通过何种包装器、协议或子代理路径触发，都经过统一治理层。该 Issue 暴露的并非单点匹配缺陷，而是策略执行点分散、入口覆盖不完整的问题。

### 3. Windows ACP 测试在完整 pytest 中挂起

- **Issue：** [#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)
- **状态：** 持续活跃，1 条评论
- **热度：** 对 Windows CI 和贡献者测试体验影响明显

**核心诉求：**

Windows 环境执行完整测试套件时，ACP 故障驱动进程在关闭 stdin 后未按预期退出，导致测试停滞。其影响不仅是单个测试失败，还会拖慢 CI、降低贡献效率，并可能掩盖后续测试结果。

### 4. Windows 桌面端多项 UI 缺陷

- **Issue：** [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)
- **状态：** 持续活跃，1 条评论
- **热度：** 单个 Issue 汇总多个高频桌面端体验问题

**核心诉求：**

- 聊天消息锚点中的日期格式被硬编码，无法适配俄语等界面语言；
- 粘贴图片后的附件路径被截断为 `C:\`；
- 宽 Markdown 表格被裁切且没有滚动条。

该问题集中反映 Windows WebView2 前端在本地化、资源路径和响应式布局方面的不足。

---

## 5. Bug 与稳定性

以下按“潜在安全影响 > 核心功能不可用 > 平台兼容与回归 > 体验问题”排序。

### P0：治理策略存在绕过路径

#### [#8972 多种工具调用跳过治理检查](https://github.com/agentscope-ai/QwenPaw/issues/8972)

- **严重度：高**
- **状态：** 开放，今日新开
- **是否已有 Fix PR：** **未发现**
- **影响：** 批量工具、MCP、子代理及沙箱文件工具可能绕过预期审批、规则或守卫。
- **建议：** 建立统一策略执行入口，并补充跨入口策略覆盖测试；在修复前，对 STRICT 模式和高风险工具启用保守拒绝策略。

#### [#8973 规则未匹配实际命令、文件或 URL](https://github.com/agentscope-ai/QwenPaw/issues/8973)

- **严重度：高**
- **状态：** 开放，今日新开
- **是否已有 Fix PR：** **未发现**
- **影响：** 等价命令、URL 编码、路径变体或检查后变更可能绕过治理。
- **建议：** 对命令和路径先做解析与规范化，再执行对象级匹配；引入 TOCTOU 防护及真实执行结果校验。

### P1：核心模型与渠道功能不可用

#### [#8971 最新版无法加载模型](https://github.com/agentscope-ai/QwenPaw/issues/8971)

- **严重度：高**
- **状态：** 开放，今日新开
- **是否已有 Fix PR：** **未发现直接 Fix PR**
- **版本：** `2.3.0-post1`
- **影响：** 会话页面和设置页均无法加载模型，原有模型也不可见，新建会话无法选择模型。
- **潜在关联：** [PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) 修复了模型发现字段兼容问题，但尚不能确认其完全覆盖本故障。
- **建议：** 优先核对模型发现、缓存、Provider 配置与前端状态恢复链路。

#### [#8969 保存渠道配置后 Scroll 工作区未热更新](https://github.com/agentscope-ai/QwenPaw/issues/8969)

- **严重度：中高**
- **状态：** 开放
- **是否已有 Fix PR：** **未发现**
- **影响：** 接口返回 HTTP 200，但运行中的 Scroll 工作区仍使用旧配置；重载候选在比较 outgoing history sink 时失败。
- **建议：** 明确配置快照比较条件，并补充“保存成功但运行时拒绝热切换”时的可见反馈与回退策略。

### P2：Windows 测试和跨平台回归

#### [#8968 Windows ACP stdin-close 测试挂起](https://github.com/agentscope-ai/QwenPaw/issues/8968)

- **严重度：中**
- **状态：** 开放
- **是否已有 Fix PR：** **未发现**
- **影响：** 完整 pytest 在 Windows 上停滞，拖慢 CI 和本地验证。
- **建议：** 设置可靠的进程终止、超时和清理逻辑，并单独隔离该测试验证。

#### [#8970 Windows Shell 集成测试使用 POSIX 命令](https://github.com/agentscope-ai/QwenPaw/issues/8970)

- **严重度：中**
- **状态：** 开放
- **是否已有 Fix PR：** **未发现**
- **影响：** Windows 上以 PowerShell 执行 `printf`、`true` 等 POSIX 命令时，成功路径断言可能失真。
- **建议：** 根据实际 Shell 生成跨平台命令，或为不同 Shell 建立参数化测试。

### P2：桌面端显示与附件处理

#### [#8967 Windows Desktop 中文日期、附件路径及 Markdown 表格问题](https://github.com/agentscope-ai/QwenPaw/issues/8967)

- **严重度：中**
- **状态：** 开放
- **是否已有 Fix PR：** **未发现**
- **影响：** 本地化日期错误、图片附件路径丢失、宽表格无法完整查看。
- **建议：** 使用统一的日期本地化 API，修正 Windows 路径解析，并为 Markdown 表格容器增加横向滚动。

### P3：历史问题已关闭

#### [#8627 Git 长路径前缀导致 Checkpoint 失败及微信渠道环境歧义](https://github.com/agentscope-ai/QwenPaw/issues/8627)

- **严重度：中**
- **状态：** 已关闭
- **影响：** Windows 长路径环境下的 Checkpoint 服务失败；微信渠道卡在 `DEPENDENCY_ENVIRONMENT_AMBIGUOUS`。
- **链接：** [Issue #8627](https://github.com/agentscope-ai/QwenPaw/issues/8627)
- **说明：** 数据中未提供对应修复 PR 或关闭原因，建议在版本说明中补充验证结论。

---

## 6. 功能请求与路线图信号

### 本地模型能力与运行时自动更新

- [PR #8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)：llama.cpp GPU 控制和运行时自动更新。
- [PR #8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)：受管 MLX 引擎和运行时自动更新。
- [PR #8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)：相关 Console 侧后续工作。

这是今日最明确的功能路线信号，表明项目正在从“接入远程模型”向“统一管理本地推理运行时”延伸。由于 PR 按堆叠方式组织，建议按 **#8649 → #8647 → #8648** 的顺序评审和验证。

### OpenAI 兼容模型元数据增强

- [PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) 支持识别 `max_input_tokens`。
- 这是兼容性增强，不代表新增完整功能，但可能进入近期版本，以改善非官方 OpenAI 兼容 Provider 的模型发现能力。

### 治理与沙箱能力可能进入下一版本

- [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)
- [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)

虽然当前没有对应 Fix PR，但两项问题均直接触及治理规则、File Guard、Tool Guard、审批和沙箱等核心能力，且属于高影响缺陷。若近期要发布新版本，这部分很可能成为必须补齐的安全里程碑。

### Windows 质量收口

- [#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)
- [#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)
- [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)
- [#8627](https://github.com/agentscope-ai/QwenPaw/issues/8627)

这些 Issue 集中于 Windows shell、ACP、WebView2、本地化和长路径，说明 Windows 支持尚未完全稳定。下一版本若以 Windows 用户为主，测试矩阵和桌面端修复应进入发布门槛。

### Cron 与 Code Mode 稳定性

- [PR #8965](https://github.com/agentscope-ai/QwenPaw/pull/8965)
- [PR #8966](https://github.com/agentscope-ai/QwenPaw/pull/8966)

两项 PR 均针对真实回归，预计适合快速纳入补丁版本，尤其是 Cron 默认工作区解析问题会直接导致 HTTP 500。

---

## 7. 用户反馈摘要

### 真实使用场景

用户当前主要在以下场景中部署和使用 QwenPaw：

- Windows 11 桌面端，包括 Tauri/WebView2；
- 本地 Git 仓库和长路径目录；
- 微信等外部渠道集成；
- Scroll 工作区及渠道配置热更新；
- OpenAI 兼容模型服务；
- Code Mode、子代理、MCP 和批处理工具；
- Cron 定时任务；
- ACP 子进程集成；
- 大型 Markdown 表格、图片附件和多语言界面。

### 主要痛点

1. **安全规则“看似生效，实际可绕过”**  
   用户希望治理机制基于真实命令和真实目标对象生效，并覆盖批量调用、MCP、子代理和沙箱工具等所有入口。这是目前反馈中最强烈、也最影响信任的问题。

2. **模型与渠道“配置存在但无法使用”**  
   模型列表无法加载、渠道保存成功但运行时未更新，均属于高影响配置一致性问题。用户不仅需要界面保存成功，还需要运行实例同步生效。

3. **Windows 平台一致性不足**  
   POSIX 命令被直接用于 Windows、ACP 进程关闭时挂起、路径截断和表格裁切，均说明跨平台适配仍缺少系统化验证。

4. **长路径和复杂目录降低可靠性**  
   即使系统启用了 Git 长路径支持，仍可能因 Git 命令前缀处理方式导致 Checkpoint 失败，说明长路径支持不能只看注册表开关，还要覆盖实际调用链。

### 满意与积极信号

- 用户愿意提供完整环境、版本、提交哈希、截图和复现步骤，说明社区具备较强的问题定位能力。
- Code Mode、Cron、本地模型、Console 键盘交互等 PR 表明功能需求正在从基础对话扩展到工程化执行、定时任务和本地部署。
- [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) 响应了既有的模型发现问题，说明外部 Provider 兼容反馈已经进入修复流程。
- [#8965](https://github.com/agentscope-ai/QwenPaw/pull/8965) 与 [#8966](https://github.com/agentscope-ai/QwenPaw/pull/8966) 均与明确 Issue 或复现路径关联，修复方向较有针对性。

---

## 8. 待处理积压

### 长期活跃或高优先级事项

#### [#8647 受管 MLX 引擎与自动更新](https://github.com/agentscope-ai/QwenPaw/pull/8647)

- 创建于 2026-11-09，至今仍在待合并状态；
- 标记为 `size/XXL`，并依赖 #8649；
- 建议维护者明确拆分方案、测试门槛和目标版本，避免大型堆叠 PR长期阻塞。

#### [#8649 llama.cpp GPU 与自动更新](https://github.com/agentscope-ai/QwenPaw/pull/8649)

- 同样自 2026-11-09 起持续待合并；
- 是后续 MLX PR 的前置依赖；
- 建议优先安排维护者审查，明确 macOS、GPU 后端、运行时升级失败及回滚策略。

#### [#8972 工具治理绕过](https://github.com/agentscope-ai/QwenPaw/issues/8972)

- 今日新开，但风险等级高；
- 尚无 Fix PR；
- 建议立即指定负责人，并建立覆盖所有工具入口的安全回归测试矩阵。

#### [#8973 规则匹配对象错误](https://github.com/agentscope-ai/QwenPaw/issues/8973)

- 今日新开，尚无 Fix PR；
- 与 #8972 高度相关，建议合并为统一的治理策略整改任务，避免分别打补丁后仍出现覆盖缺口。

#### [#8971 模型加载失败](https://github.com/agentscope-ai/QwenPaw/issues/8971)

- 影响新用户建立会话，也影响已有用户继续使用；
- 应尽快确认是否由 Provider 发现、缓存、配置迁移或前端状态同步引起。

### Windows 相关积压

- [#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)：ACP 测试挂起，可能持续拖慢完整测试。
- [#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)：Windows Shell 测试与实际 Shell 不匹配。
- [#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)：桌面端本地化、附件路径和 Markdown 表格问题。
- [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)：渠道配置热更新未同步。
- [#8627](https://github.com/agentscope-ai/QwenPaw/issues/8627)：虽已关闭，但建议补充根因和回归测试链接。

---

## 项目健康度结论

**活跃度：高。** 24 小时内有 13 条 Issue/PR 更新，用户提交内容包含清晰环境、版本和复现信息，且本地模型、Code Mode、Cron、Console 和 Provider 兼容均有实际开发推进。

**交付状态：中等。** 今日没有已合并 PR 或新版本发布；多项小修复已具备合入条件，但仍处于待审状态。

**稳定性风险：中高。** Windows 兼容性、模型加载、渠道热更新和测试挂起问题较集中。

**安全风险：高。** [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) 与 [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) 暴露的是治理边界问题，可能直接削弱用户对工具执行安全的信任。

**建议近期优先级：**

1. 统一修复并测试 #8972、#8973 的治理绕过；
2. 排查 #8971 模型加载失败；
3. 合入 #8974、#8965、#8966；
4. 修复 #8968、#8970，恢复 Windows CI 可信度；
5. 推进 #8649，并明确 #8647 的拆分、验收与发布计划；
6. 在下一次发布前增加 Windows、Git 长路径、渠道热更新和安全治理的专项回归矩阵。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**统计日期：2026-11-29**  
**数据范围：过去 24 小时 GitHub Issues、Pull Requests 与 Releases**

---

## 1. 今日速览

- 过去 24 小时共更新 **50 条 Issues**、**50 条 PR**，另发布 **1 个 Canary 版本**，整体研发与社区讨论保持高活跃度。
- Issues 中有 **44 条新开或仍活跃、6 条已关闭**；PR 中有 **39 条待合并、11 条已合并或关闭**，说明仓库当前仍处于高吞吐、多问题并行处理状态。
- 今日议题主要集中在 **Windows 安装与运行环境、网关调度与状态数据库、模型限流回退、MCP 兼容、安全边界及内置 Skills**。
- 已出现多项直接改善生产可靠性的修复，包括避免错误恢复旧数据库、保留未读工具结果、修正 Kanban 完成校验、修复 TUI Gateway 帧处理等。
- 项目健康度可评估为 **活跃但风险偏高**：开发速度很快，但 Windows、网关状态和协议边界问题同时汇聚，且仍有较多高优先级事项尚未合并，建议关注回归验证与发布稳定性。

---

## 2. 版本发布

### Canary `v0.23.5`

- **版本：** `canary.20261128T064458Z-v0.23.5`
- **发布日期：** 2026-11-28
- **Release 页面：** [Hermes Agent Canary v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261128T064458Z-v0.23.5)

#### 更新重点

当前提供的 Release 信息未包含完整变更日志，但结合今日相关 PR 和 Issues，Canary 周期主要覆盖以下方向：

1. **网关与会话稳定性**
   - 修复 `/loop`、`/heartbeat` 合并后的调度行为。
   - 修复 Gateway 启动后定时唤醒失效、profile 不匹配的问题。
   - 改进 TUI Gateway 转发客户端帧兼容性。
   - 防止压缩阶段丢失模型尚未读取的工具调用结果。

2. **Windows 安装、升级和运行环境**
   - 修复 `state.db` 校验时将运行时文件锁误判为数据库损坏的问题。
   - 修复 Windows 环境中 `whoami.exe` 被 Git coreutils 抢占导致服务身份验证失败。
   - 修复 MSIX 安装后的 Python ACL 和计划任务启动问题。
   - 修复 Bash 包装脚本超过 8192 字符限制及 Cron 错误调用 WSL `bash` stub 的问题。

3. **工具、Skills 与插件**
   - 增强硬换行文本的精确补丁替换。
   - 推动子 Agent 标识、侧线程插件和工具 Hook 扩展。
   - 引入轻量级 LiteParse PDF OCR 回退路径。
   - 更新 Memory Context 相关插件能力。

4. **模型与计费体验**
   - 改进 `/billing` 对登出、网关故障和团队账户的诊断。
   - 修复运行中任务无法使用中途新增的模型回退配置。
   - 推动 Nous Portal OAuth 失效时静默模型切换的可见性与告警改进。

#### 破坏性变更与迁移注意事项

Release 摘要没有明确列出正式破坏性变更，但近期开发涉及若干需要用户关注的迁移点：

- `/heartbeat` 正逐步并入 `/loop`，新增 `--later`、`--forever` 等调度语义；依赖旧命令的自动化应确认行为变化。
- 部分旧斜杠命令折叠形式进入退役流程，例如 `/topup`、`/focus`、`/hatch` 等；相关 PR：[PR #161402](https://github.com/NousResearch/hermes-agent/pull/161402)。
- Windows 用户在 Canary 环境中建议重新验证：
  - Gateway 计划任务；
  - `hermes update`；
  - Git Bash、WSL、Termux 等混合环境；
  - `state.db` 升级与恢复流程。
- MCP 同时兼容旧版 1.x 与 2.0 协议，仍在补齐边界一致性；第三方 MCP 服务商应重点回归 OAuth 和 `server/discover` 流程。

---

## 3. 项目进展

> 下列 PR 均为过去 24 小时有更新。数据中未提供具体合并时间，因此以下以“已关闭、已合并或待合并”区分进展状态，不把所有更新都视为已经合入。

### 3.1 已关闭或已完成的修复

#### 1. 修复 Kanban 工具调用错误重映射

- [PR #94506](https://github.com/NousResearch/hermes-agent/issues/94506)
- **状态：** Issue 已关闭，关联修复 PR 已完成。
- **进展：** `repair_tool_call()` 的模糊匹配不再把受 `check_fn` 限制的只读工具错误映射为可写的同类工具。
- **价值：** 降低“读取意图被放大为写入操作”的安全风险，也避免 Kanban 列表操作被错误转换为链接操作。

#### 2. 修复 Termux 加载 Hermes 内置 libpython

- [PR #160975](https://github.com/NousResearch/hermes-agent/pull/160975)
- **状态：** PR 已关闭。
- **进展：** 调整 Termux 启动路径，使其加载自身 Python 库，而不是继承 Hermes payload 中的 `libpython`。
- **价值：** 修复 `cannot locate symbol _PyType_AllocNoTrack`、pip 等组件崩溃。
- **关联 Issue：** [#158261](https://github.com/NousResearch/hermes-agent/issues/158261)。

#### 3. Linux AppImage Canary 更新源发布

- [PR #161336](https://github.com/NousResearch/hermes-agent/pull/161336)
- **状态：** PR 已关闭。
- **进展：** 增加 Linux AppImage Canary updater feed、诊断和双架构发布门禁。
- **价值：** 为后续稳定版 AppImage 更新源建立发布基础；相关稳定源协调工作见 [PR #161406](https://github.com/NousResearch/hermes-agent/pull/161406)。

### 3.2 待合并但已形成明确修复方案的重要 PR

#### 1. 防止压缩阶段丢失未读工具结果

- [PR #156097](https://github.com/NousResearch/hermes-agent/pull/156097)
- **级别：** P1
- **进展：** 保护尚未被模型读取的 assistant/tool 轮次，并修正 Terminal stub 的行数统计。
- **价值：** 直接影响 Agent 决策正确性，避免工具结果被压缩流程提前移除。
- **风险：** 涉及核心压缩路径，合并前需验证长对话、后台进程事件、steer 消息等组合场景。

#### 2. 修复 TUI Gateway owner forward 帧兼容性

- [PR #156055](https://github.com/NousResearch/hermes-agent/pull/156055)
- **级别：** P1
- **进展：** Gateway owner 转发路径接受客户端所绑定的帧尺寸，避免默认 1 MiB WebSocket 限制导致连接或消息失败。
- **价值：** 修复跨 Gateway 转发和较长客户端帧的稳定性。

#### 3. Kanban 完成声明绑定实际工作树

- [PR #161404](https://github.com/NousResearch/hermes-agent/pull/161404)
- **进展：** `kanban_complete` 不再只检查证据是否存在，而是核对变更是否实际落到宿主加载的代码树。
- **价值：** 防止陈旧 clone、detached copy、未提交 worktree 或错误目录中的修改被误判为已完成。

#### 4. 精确补丁支持硬换行文本

- [PR #160615](https://github.com/NousResearch/hermes-agent/pull/160615)
- **进展：** 为模型引用文本被硬换行的情况加入无损替换跨度。
- **价值：** 提高 Patch 工具对真实文件换行形式的适应能力，减少相似度匹配带来的误修改。

#### 5. 修复 Linux/Nix 插件管理

- [PR #152351](https://github.com/NousResearch/hermes-agent/pull/152351)
- **进展：** 使 `hermes plugins enable|disable`、插件安装与更新、`hermes pm install` 适配 Nix 包的隔离环境。
- **价值：** 提升 Nix 安装用户的插件生命周期可用性。

#### 6. 修复高负载环境下的 Gateway/插件测试不稳定

- [PR #161403](https://github.com/NousResearch/hermes-agent/pull/161403)
- **进展：** 测试改为等待真实事件而非依赖固定时序，同时修复快速命令在 spawn 阶段被取消后遗留子进程的问题。
- **价值：** 改善 CI 可信度，并减少孤儿进程。

### 3.3 总体推进判断

今日进展覆盖了 **Agent 核心、Gateway、Kanban、CLI/TUI、Desktop、插件、Skills、安装更新和 CI 发布链路**，说明项目并非只集中于单点功能开发，而是在同步夯实基础设施。

但 PR 队列仍有 **39 条待合并**，其中部分高优先级修复尚未进入稳定发布路径。当前推进速度较快，建议合并门禁优先关注：

- P1 数据完整性与会话正确性；
- Windows 安装、升级和服务启动；
- 模型静默回退与计费诊断；
- 工具权限和安全边界。

---

## 4. 社区热点

### 4.1 Kanban 限流后恢复成功，却永久停在 `blocker_auth`

- [Issue #119070](https://github.com/NousResearch/hermes-agent/issues/119070)
- **评论数：** 30，为今日最活跃 Issue
- **标签：** P1、`needs-decision`
- **核心诉求：** 任务第一次被限流、重试成功后，调度器仍持续返回 `blocker_auth`，reviewer 永远不会生成。
- **背后诉求：** 用户需要调度状态准确反映“认证已恢复”，避免自动工作流永久阻塞。
- **维护判断：** 该问题属于自动化可靠性核心缺陷，具备较高优先级；但仅凭现有摘要，尚不能确认是否已有直接 fix PR。

### 4.2 Memory Context 被误当作权威用户消息

- [Issue #31584](https://github.com/NousResearch/hermes-agent/issues/31584)
- **评论数：** 14
- **核心诉求：** 外部或记忆上下文不应获得与用户当前指令相同的权威等级，否则可能形成提示注入或越权操作。
- **背后诉求：** 社区正在推动 Hermes 从“文本拼接式上下文”转向具有来源、信任级别和权限边界的上下文架构。
- **关联 PR：** Memory Context 插件更新见 [PR #158131](https://github.com/NousResearch/hermes-agent/pull/158131)。

### 4.3 Windows `state.db` 校验误判并恢复陈旧快照

- [Issue #147938](https://github.com/NousResearch/hermes-agent/issues/147938)
- **评论数：** 14
- **状态：** 已关闭
- **核心诉求：** Windows 更新期间，活跃数据库文件锁被误认为损坏，导致健康数据被数月前的快照覆盖。
- **背后诉求：** 更新流程必须区分“暂不可读”“正在被占用”和“结构性损坏”，并保证恢复操作可验证、可回滚。
- **进展：** Issue 已关闭，但摘要中未显示关联 PR；从关闭状态看，修复大概率已进入处理流程。

### 4.4 Profile 首次并发查找 Provider 插件出现 `Unknown provider`

- [Issue #156899](https://github.com/NousResearch/hermes-agent/issues/156899)
- **评论数：** 11
- **点赞：** 2
- **核心诉求：** Profile 首次并发访问 Provider 插件时，插件可能未完成注册，所有聊天均报 Unknown provider，直至重启。
- **背后诉求：** 插件注册需要并发安全、幂等且具备明确的初始化同步机制。

### 4.5 MCP 新旧协议边界与 OAuth URL 构造问题

- [MCP 协议边界 Issue #88698](https://github.com/NousResearch/hermes-agent/issues/88698)  
  [MCP OAuth URL Issue #98117](https://github.com/NousResearch/hermes-agent/issues/98117)

- **评论数：** 7 / 2
- **核心诉求：**
  - MCP 1.x 与 2.0 SDK、`initialize` 与无状态 `server/discover` 的互操作仍不完整；
  - OAuth 授权地址已有查询参数时错误使用 `?`，导致 Railway 等服务无法登录。
- **背后诉求：** MCP 生态兼容不能只做到“能连接”，还需要协议一致、认证可靠和错误可诊断。

### 4.6 `/loop` 与 `/heartbeat` 功能合并

- [PR #161293](https://github.com/NousResearch/hermes-agent/pull/161293)
- **进展：**
  - `/loop` 吸收 `/heartbeat`；
  - 支持 `--later`、`--forever`；
  - 到期循环可排队，而不是简单等待当前回复结束。
- **社区价值：** 统一调度命令，降低用户认知成本，并为长期任务提供更明确的触发语义。

### 4.7 会话跨设备接管的 opt-in 方案

- [PR #117321](https://github.com/NousResearch/hermes-agent/pull/117321)
- **进展：** 允许同一用户在多个设备之间选择接管同一会话，但默认仍保持单 owner。
- **讨论价值：** 触及会话一致性、并发推理、消息合并和设备信任模型，预计仍需设计决策。

---

## 5. Bug 与稳定性

### P0 / 极高严重度

#### 1. Windows 更新时错误恢复陈旧 `state.db` 快照

- [Issue #147938](https://github.com/NousResearch/hermes-agent/issues/147938)
- **影响：** 可能用数月前的数据覆盖健康状态，造成会话、设置或业务数据丢失。
- **状态：** **已关闭，存在修复进展**。
- **稳定性意义：** 属于数据完整性事故，应作为 Windows Canary 更新的重点回归项。

### P1 / 高严重度

#### 2. Kanban 限流恢复后永久阻塞

- [Issue #119070](https://github.com/NousResearch/hermes-agent/issues/119070)
- **影响：** Ready 队列持续非空，reviewer 永不生成，自动工作流停摆。
- **已有 fix PR：** 当前摘要中**未确认直接关联 PR**。
- **风险：** 长时间静默阻塞，观测性较差。

#### 3. Profile Provider 插件并发初始化失败

- [Issue #156899](https://github.com/NousResearch/hermes-agent/issues/156899)
- **影响：** 特定 Profile 内所有对话无法使用对应 Provider，直至重启。
- **已有 fix PR：** **未确认**。
- **风险：** 首次使用和并发场景下易复现。

#### 4. FTS5 trigram 错误被误判为数据库结构损坏

- [Issue #149585](https://github.com/NousResearch/hermes-agent/issues/149585)
- **影响：** Gateway 拒绝所有写入约 22 小时，回复和 Cron 均失败。
- **已有 fix PR：** **未确认**。
- **风险：** 单个搜索索引功能异常可升级为全站写入中断。

#### 5. Windows Gateway 服务身份验证失败

- [Issue #157356](https://github.com/NousResearch/hermes-agent/issues/157356)
- **影响：** 非正常关机后 Gateway 无法启动，Desktop 显示连接失败。
- **原因：** Windows 路径解析到 Git 自带 coreutils 的 `whoami.exe`。
- **已有 fix PR：** **未确认**。

#### 6. Windows MSIX 更新后计划任务静默失败

- [Issue #161379](https://github.com/NousResearch/hermes-agent/issues/161379)
- **影响：** `python.exe` ACL 拒绝 Users 权限，登录启动器报 wscript error 70。
- **已有 fix PR：** **未确认**。
- **风险：** 升级后应用看似安装成功，但后台 Gateway 实际未运行。

#### 7. Agent 压缩可能移除未读工具结果

- [Issue #156097](https://github.com/NousResearch/hermes-agent/pull/156097)
- **影响：** Agent 在工具调用后尚未读取结果便进入压缩，随后基于不完整上下文决策。
- **已有 fix PR：** **是，[PR #156097](https://github.com/NousResearch/hermes-agent/pull/156097)**。
- **状态：** 待合并。

#### 8. TUI Gateway 转发帧限制

- [Issue #156055](https://github.com/NousResearch/hermes-agent/pull/156055)
- **影响：** 长消息或较大客户端帧在 owner forward 路径失败。
- **已有 fix PR：** **是，[PR #156055](https://github.com/NousResearch/hermes-agent/pull/156055)**。
- **状态：** 待合并。

### P2 / 中严重度

#### 9. Windows Bash 命令包装超过长度限制

- [Issue #156436](https://github.com/NousResearch/hermes-agent/issues/156436)
- **影响：** Provider `key_env` 较多时，Terminal 和 File 工具环境探测均报 Bash 语法错误。
- **已有 fix PR：** **未确认**。

#### 10. Windows Cron 脚本误调用 WSL Bash stub

- [Issue #161032](https://github.com/NousResearch/hermes-agent/issues/161032)
- **影响：** `.sh`/`.bash` Cron 作业退出码 127。
- **已有 fix PR：** **未确认**。

#### 11. Nous Portal OAuth 失效后静默切换模型

- [Issue #159540](https://github.com/NousResearch/hermes-agent/issues/159540)
- **影响：** 用户选择的模型在未确认的情况下切换，并消耗充值额度。
- **已有 fix PR：** **部分相关，[PR #161389](https://github.com/NousResearch/hermes-agent/pull/161389)** 改进 `/billing` 诊断，但未必完整覆盖模型回退透明度。
- **风险：** 涉及费用和用户授权，应单独确认。

#### 12. 运行中任务忽略新加入的模型回退

- [Issue #156481](https://github.com/NousResearch/hermes-agent/issues/156481)
- **影响：** 限流后进入 600 秒等待，而不使用任务运行期间新增的可用回退。
- **已有 fix PR：** **未确认**。

#### 13. Skills/Tools 页面更新检查长时间持锁

- [Issue #155069](https://github.com/NousResearch/hermes-agent/issues/155069)
- **影响：** Dashboard 请求超时，相关 Profile 操作可能排队。
- **已有 fix PR：** **未确认**。

#### 14. Webapp 图片附件数量超过 Gateway 上限

- [Issue #161387](https://github.com/NousResearch/hermes-agent/issues/161387)
- **影响：** 前端允许附加 28 张图片和 PPT，Gateway 拒绝发送。
- **已有 fix PR：** **未确认**。

#### 15. 多个内置 Skills 的具体缺陷

- PDF 图片导出崩溃：[Issue #160827](https://github.com/NousResearch/hermes-agent/issues/160827)
- `simplify-code` 混淆 staged 与 unstaged diff：[Issue #160817](https://github.com/NousResearch/hermes-agent/issues/160817)
- Node Inspector 示例写入字面量 `~/` 路径：[Issue #160833](https://github.com/NousResearch/hermes-agent/issues/160833)
- **已有 fix PR：** 当前摘要中未显示直接关联 PR。
- **影响范围：** 主要为单次 Skill 执行失败，不涉及系统级崩溃，但反映内置 Skills 的发布前测试仍有缺口。

#### 16. 其他已关闭修复

- Gateway 启动后 `/loop`、`/heartbeat` 未触发：[Issue #149169](https://github.com/NousResearch/hermes-agent/issues/149169)
- 工具调用修复逻辑错误映射：[Issue #94506](https://github.com/NousResearch/hermes-agent/issues/94506)
- Termux 子进程加载错误 Python 库：[Issue #158261](https://github.com/NousResearch/hermes-agent/issues/158261)

### 稳定性总体判断

- **正面：** 已发现并着手处理数据库锁误判、压缩丢上下文、Gateway 帧兼容、孤儿进程和 Termux 库污染等关键问题。
- **风险：** Windows 故障面明显扩大，且多个问题可能由更新器、环境变量和路径解析共同诱发。
- **建议：**
  1. 为 Windows 建立专门的更新—启动—恢复端到端测试；
  2. 对 `state.db` 恢复流程增加多版本快照和写入保护；
  3. 将模型回退从“静默切换”改为显式告警并确认授权；
  4. 对 MCP 1.x/2.0、OAuth 和 `server/discover` 建立兼容矩阵。

---

## 6. 功能请求与路线图信号

### 6.1 轻量级 PDF OCR 路径

- [PR #161401](https://github.com/NousResearch/hermes-agent/pull/161401)
- [文档 PR #43024](https://github.com/NousResearch/hermes-agent/pull/43024)
- **方向：** 在 `pdf` Skill 中引入约 31 MB 的 LiteParse，优先使用 CPU 快速读取扫描 PDF；保留 PyMuPDF 作为默认方案，并为高质量 OCR 保留 marker-pdf。
- **纳入下一版本可能性：高。** 已有功能 PR 和文档 PR，且能显著降低 OCR 部署成本。

### 6.2 `/loop` 吸收 `/heartbeat`

- [PR #161293](https://github.com/NousResearch/hermes-agent/pull/161293)
- **方向：** 统一循环任务语义，支持首次延迟、永久循环和到期排队。
- **纳入下一版本可能性：高。** PR 已进入活跃审查，且与近期唤醒失效修复方向一致。

### 6.3 会话跨设备接管

- [PR #117321](https://github.com/NousResearch/hermes-agent/pull/117321)
- **方向：** 默认单会话单 owner，但允许同一用户显式接管，实现跨设备连续会话。
- **纳入下一版本可能性：中。** 用户价值明确，但涉及并发一致性、消息顺序与冲突解决，仍需设计决策。

### 6.4 将 `/btw --explore` 侧线程能力插件化

- [PR #161398](https://github.com/NousResearch/hermes-agent/pull/161398)
- **方向：** 主 Agent 继续工作时，由侧线程执行探索任务，再将结果带回主对话。
- **纳入下一版本可能性：中高。** 已明确转向公开插件 API，有利于降低核心复杂度并加快第三方实现。

### 6.5 子 Agent 标识进入工具 Hook 与中间件

- [Issue #161377](https://github.com/NousResearch/hermes-agent/issues/161377)
- **方向：** 在 `pre_tool_call`、`post_tool_call` 和工具中间件中传递 `subagent_id`。
- **纳入下一版本可能性：中高。** 属于插件 API 的自然扩展，可支持权限隔离、审计和子任务追踪。

### 6.6 Kling AI MCP 目录与 Skills

- [PR #88999](https://github.com/NousResearch/hermes-agent/pull/88999)
- **方向：** 增加 Kling AI MCP Catalog 配置、登录诊断命令及创意类 Skills。
- **纳入下一版本可能性：中。** 功能边界清晰，但更可能随目录生态更新分批发布。

### 6.7 Kanban 自定义列与工作流

- [Issue #54818](https://github.com/NousResearch/hermes-agent/issues/54818)
- **方向：** 每个看板可自定义列、步骤名称和流转规则。
- **纳入下一版本可能性：中。** 需求明确、已有较多赞同，但需要兼顾已有自动化和迁移兼容。

### 6.8 Mattermost 线程内免重复 @mention

- [Issue #54188](https://github.com/NousResearch/hermes-agent/issues/54188)
- **方向：** 首次提及后，同一线程后续消息自动响应。
- **纳入下一版本可能性：中。** Discord 已有对应模式，可复用配置语义，但需防止机器人过度响应。

### 6.9 Terminal/File 工作区沙箱

- [Issue #94250](https://github.com/NousResearch/hermes-agent/issues/94250)
- **方向：** 工具操作逐次审批，同时在批准后仍限制命令可访问的工作区范围。
- **纳入下一版本可能性：低至中。** 安全价值高，但跨平台沙箱设计复杂，需先明确边界和兼容策略。

### 6.10 自然语言“禁止”规则映射为确定性拒绝策略

- [Issue #95686](https://github.com/NousResearch/hermes-agent/issues/95686)
- **方向：** 将 Memory、Skills 和上下文中的禁止性规则映射到 `approvals.deny`，避免“模型理解但未强制执行”。
- **纳入下一版本可能性：中。** 与当前上下文权限边界、工具 Hook 扩展高度相关，适合作为安全架构后续阶段。

---

## 7. 用户反馈摘要

### 真实用户痛点

1. **自动任务“看似恢复，实际永久不动”**
   - Kanban 限流重试成功后仍被标记为认证阻塞：[Issue #119070](https://github.com/NousResearch/hermes-agent/issues/119070)。
   - Gateway 重启后 `/loop`、`/heartbeat` 必须等一条普通用户消息才触发：[Issue #149169](https://github.com/NousResearch/hermes-agent/issues/149169)。
   - 这说明用户最在意的是调度状态可信、后台任务能够自主恢复，而非单纯增加命令数量。

2. **Windows 更新后的启动链路不够可靠**
   - 数据库被错误恢复旧快照：[Issue #147938](https://github.com/NousResearch/hermes-agent/issues/147938)。
   - 服务身份校验失败：[Issue #157356](https://github.com/NousResearch/hermes-agent/issues/157356)。
   - MSIX 更新后计划任务无法启动：[Issue #161379](https://github.com/NousResearch/hermes-agent/issues/161379)。
   - Git Bash、WSL、Cron 和 CrowdStrike 还会造成额外兼容问题：[Issue #161032](https://github.com/NousResearch/hermes-agent/issues/161032)、[#156436](https://github.com/NousResearch/hermes-agent/issues/156436)、[#156460](https://github.com/NousResearch/hermes-agent/issues/156460)。
   - 用户期望桌面版更新后“立即可用”，而不是需要手动修复 ACL、服务或 PATH。

3. **模型与费用变化必须可见、可控**
   - Nous Portal OAuth 过期后静默切换到 Claude 模型并消耗额度：[Issue #159540](https://github.com/NousResearch/hermes-agent/issues/159540)。
   - 运行中新增回退配置不能及时生效：[Issue #156481](https://github.com/NousResearch/hermes-agent/issues/156481)。
   - 用户对“模型被自动替换”和“错误计费提示”的敏感度明显高于一般体验问题。

4. **Skills 和桌面端存在明显的前后端不一致**
   - Webapp 允许上传超过 Gateway 限制的图片数量：[Issue #161387](https://github.com/NousResearch/hermes-agent/issues/161387)。
   - SimpleX 会话未出现在桌面平台列表：[Issue #156483](https://github.com/NousResearch/hermes-agent/issues/156483)。
   - PDF、代码审查和 Node Inspector Skills 也有具体执行错误：[Issue #160827](https://github.com/NousResearch/hermes-agent/issues/160827)、[#160817](https://github.com/NousResearch/hermes-agent/issues/160817)、[#160833](https://github.com/NousResearch/hermes-agent/issues/160833)。

5. **插件初始化需要并发安全**
   - Profile 首次并发查找 Provider 时出现 `Unknown provider`：[Issue #156899](https://github.com/NousResearch/hermes-agent/issues/156899)。
   - 用户期待插件安装后即时可用，不应依赖重启才能完成注册。

### 满意或积极信号

- 轻量 OCR 提案获得积极反馈：用户希望无需安装 3–5 GB 的 PyTorch/marker 依赖，也能读取扫描 PDF，见 [PR #161401](https://github.com/NousResearch/hermes-agent/pull/161401)。
- 会话跨设备接管获得明确需求支持，说明桌面与网关之间的连续会话体验正成为重要使用场景，见 [PR #117321](https://github.com/NousResearch/hermes-agent/pull/117321)。
- `/loop` 合并 `/heartbeat` 获得社区关注，说明用户希望后台周期任务更简单、更可预测，见 [PR #161293](https://github.com/NousResearch/hermes-agent/pull/161293)。

---

## 8. 待处理积压

### 8.1 长期未解决但今日仍有讨论的重要 Issue

#### 1. MCP 协议边界一致性

- [Issue #88698](https://github.com/NousResearch/hermes-agent/issues/88698)
- 创建于 2026-08-17，至今仍开放。
- **积压风险：** 跨 MCP 1.x/2.0、旧握手和无状态发现协议，容易形成组合兼容故障。
- **建议：** 建立正式协议兼容矩阵，并拆分 SDK、握手和 `server/discover` 三条独立修复线。

#### 2. Memory Context 的信任与权限模型

- [Issue #31584](https://github.com/NousResearch/hermes-agent/issues/31584)
- 创建于 2026-05-24。
- **积压风险：** 长期存在“背景上下文被当作用户权威内容”的结构性安全问题。
- **建议：** 明确区分用户输入、记忆、Skills、工具输出和子 Agent 指令，并为每类上下文定义优先级。

#### 3. Terminal/File 工作区沙箱

- [Issue #94250](https://github.com/NousResearch/hermes-agent/issues/94250)
- 创建于 2026-08-24。
- **积压风险：** 逐次审批并不等同于文件系统隔离，安全边界仍不完整。
- **建议：** 优先定义跨平台最小可用的路径、进程和网络限制，再进入实现。

#### 4. Kanban 自定义工作流

- [Issue #54818](https://github.com/NousResearch/hermes-agent/issues/54818)
- 创建于 2026-06-29。
- **积压风险：** 固定列结构限制真实项目使用，但需要防止配置复杂度快速膨胀。
- **建议：** 先提供最小化列映射、拖拽排序和版本迁移机制。

#### 5. Mattermost 线程持续响应

- [Issue #54188](https://github.com/NousResearch/hermes-agent/issues/54188)
- 创建于 2026-06-28。
- **积压风险：** Discord 与 Mattermost 行为不一致，导致跨平台体验割裂。
- **建议：** 将 `thread_require_mention` 抽象为平台无关配置，并补齐安全默认值。

### 8.2 今日仍有更新、但尚未合并的重要 PR

#### 1. Agent 压缩保留未读工具轮次

- [PR #156097](https://github.com/NousResearch/hermes-agent/pull/156097)
- 创建于 2026-11-15，已持续活跃多日。
- **建议：** P1 级核心正确性修复，应优先完成审查和回归。

#### 2. TUI Gateway owner forward 帧兼容

- [PR #156055](https://github.com/NousResearch/hermes-agent/pull/156055)
- 创建于 2026-11-15。
- **建议：** 与会话转发、跨 Gateway 部署一起做端到端验证。

#### 3. Nix 插件管理修复

- [PR #152351](https://github.com/NousResearch/hermes-agent/pull/152351)
- 创建于 2026-11-10。
- **建议：** 已形成明确路径，优先合并并补充 Nix flake 用户测试。

#### 4. 会话跨设备接管

- [PR #117321](https://github.com/NousResearch/hermes-agent/pull/117321)
- 创建于 2026-09-20。
- **建议：** 需要维护者明确一致性、接管提示和冲突合并语义。

#### 5. Kling AI MCP 目录与 Skills

- [PR #88999](https://github.com/NousResearch/hermes-agent/pull/88999)
- 创建于 2026-08-18。
- **建议：** 合并前确认第三方依赖固定版本、认证方式和目录发布规范。

### 8.3 维护者关注建议

1. **立即确认 4 个 P1/P0 问题的修复归属：**
   - Kanban 永久阻塞：[Issue #119070](https://github.com/NousResearch/hermes-agent/issues/119070)
   - Provider 插件并发注册：[Issue #156899](https://github.com/NousResearch/hermes-agent/issues/156899)
   - FTS5 错误隔离：[Issue #149585](https://github.com/NousResearch/hermes-agent/issues/149585)
   - Windows Gateway 身份验证：[Issue #157356](https://github.com/NousResearch/hermes-agent/issues/157356)

2. **为 Windows 建立发布阻断清单：**
   - MSIX ACL；
   - 登录计划任务；
   - `whoami.exe` 解析；
   - Git Bash 与 WSL PATH；
   - `state.db` 更新恢复。

3. **避免 Canary 功能快速扩张掩盖稳定性欠债：**
   - 39 条待合并 PR 中应优先处理数据完整性、权限边界和模型费用透明度；
   - 对 `/loop`、会话接管、MCP 和侧线程插件采用分批发布与明确回滚开关。

4. **补充内建 Skills 的端到端测试：**
   - PDF 扫描件与图片导出；
   - staged/unstaged diff；
   - `~` 路径；
   - Webapp 与 Gateway 附件上限一致性。

---

## 结论

Hermes Agent 今日呈现 **“高活跃、高功能密度、稳定性风险集中暴露”** 的状态。近期开发正从单纯扩展工具与渠道，转向强化调度、插件、上下文权限、跨设备会话和发布体系。相关 PR 已覆盖多个关键风险点，但 Windows 安装链路、Gateway 状态数据库、模型回退和 MCP 兼容仍是主要风险集中区。

项目整体健康度可评价为：

- **社区活跃度：高**
- **功能推进速度：高**
- **工程覆盖度：较高**
- **合并与发布积压：中高**
- **跨平台稳定性：偏低，尤其 Windows**
- **安全与权限成熟度：中等，仍需从“提示约束”转向“确定性执行边界”**

下一阶段应优先完成 P0/P1 修复合并，并建立 Windows 更新恢复、模型回退授权、MCP 兼容和内置 Skills 的发布阻断测试。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

过去24小时无活动。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*