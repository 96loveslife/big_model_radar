# OpenClaw 生态日报 2026-12-05

> Issues: 464 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-05 06:59 UTC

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

**统计日期：2026-12-05**  
**数据范围：过去 24 小时 GitHub Issues、Pull Requests、Releases**

> 说明：以下结论基于所提供的更新摘要及高热度条目分析。OpenClaw 更新量很高，但不少高优先级问题仍需维护者复核、补充复现或等待测试，未合并 PR 不等同于已发布修复。

---

## 1. 今日速览

OpenClaw 过去 24 小时保持极高活跃度，共更新 **464 条 Issues** 和 **500 条 PRs**，另有 **2 个版本发布**；其中 Issue 关闭数为 236，PR 已合并或关闭数为 321，处置速度较快。  
今日核心方向集中在**发布更新链路加固、会话与记忆数据可靠性、插件和 Agent 权限边界、Control UI/iPhone 体验优化**。  
稳定版本 `v2026.12.3` 强化了插件安装和消息访问安全，预发布版 `v2026.12.6-beta.1` 则开始引入会话级共享与 iPhone 端体验改造。  
健康度评估为**活跃但风险偏高**：修复与功能供给充足，但更新停机、SQLite WAL/session 状态、Windows 启动、Gateway 内存占用等高影响问题仍未彻底收敛。  
PR 队列中有多项涉及安全边界或会话状态的变更仍处于“等待作者/维护者”状态，说明短期发布节奏快，但关键变更的审查与验证压力较大。

---

## 2. 版本发布

### v2026.12.3

[Release v2026.12.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3)

主要更新：

- **插件安装安全**
  - 中断安装后遗留的插件，在能力获得明确批准前不能加载。
  - 降低安装中断导致未授权插件能力被自动恢复的风险。
- **消息访问规则**
  - WhatsApp、Matrix 在 allowlist 中没有可用条目时，会拒绝消息。
  - 对关联发送方身份的限制得到强化。

**破坏性变更与迁移注意事项：**

- 配置了 WhatsApp/Matrix allowlist 的用户，应确认列表中至少包含一个实际可用条目；否则相关消息将被拒绝。
- 使用插件的用户应在升级后核对插件能力审批状态，不能再假设中断安装留下的插件会自动恢复运行。
- 涉及权限收紧，升级前建议验证现有渠道身份匹配和插件授权配置。

### v2026.12.6-beta.1

[Release v2026.12.6-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1)

主要更新：

- **会话级共享**
  - 邀请其他用户读取、建议或在单个会话中发送内容。
  - 权限受用户角色限制。
  - 可通过 Control UI 或 iPhone 管理访问权限。
- **iPhone 体验重构**
  - 引入重新设计的 iPhone 相关界面与交互。

**破坏性变更与迁移注意事项：**

- 这是 beta 版本，会话共享属于新增权限面，部署前应验证角色隔离、读写权限和会话可见性。
- 使用 iPhone 客户端的团队应优先在测试租户或非敏感会话中验证新版共享流程。
- 不建议生产环境在未完成权限回归测试前直接切换到该 beta。

---

## 3. 项目进展

### 已合并或关闭的重要 PR

当前 PR 更新量为 500 条，已合并/关闭 321 条，约占 **64.2%**；待合并 179 条，约占 **35.8%**。从展示的高热度条目看，今日已落地的改进主要覆盖以下方向：

1. **更新与安装链路**
   - 修复 release launcher 在子进程中无法正确转发的问题，避免启动器递归或失效：[PR #212318](https://github.com/openclaw/openclaw/pull/212318)。
   - 修复 Windows installer smoke test 被误报为未使用代码的问题，改善发布门禁准确性：[PR #212976](https://github.com/openclaw/openclaw/pull/212976)。
   - 修复独立安装 npm 的环境（如部分 NixOS 配置）无法被更新器发现的问题：[PR #212255](https://github.com/openclaw/openclaw/pull/212255)。

2. **Control UI / Web 端体验**
   - 修复侧边栏恢复多个展开会话时同时发起请求、占满连接启动槽位的问题：[PR #212768](https://github.com/openclaw/openclaw/pull/212768)。
   - 修复聊天历史到达后，内嵌应用卡片和用户输入丢失的问题：[PR #212974](https://github.com/openclaw/openclaw/pull/212974)。
   - 修复聊天搜索结果定位后匹配行未滚动到视口的问题：[PR #212968](https://github.com/openclaw/openclaw/pull/212968)。
   - 修复长终端链接只能打开当前可见片段的问题：[PR #212965](https://github.com/openclaw/openclaw/pull/212965)。
   - 改进会话引用交互，允许把侧边栏会话拖入聊天草稿进行引用：[PR #211981](https://github.com/openclaw/openclaw/pull/211981)。

3. **渠道可靠性**
   - 修复 Zalo polling 用户无法停止正在生成回复的问题：[PR #212956](https://github.com/openclaw/openclaw/pull/212956)。
   - Signal 原生投票能力已进入审查，支持单选、多选及最多 10 个选项：[PR #195682](https://github.com/openclaw/openclaw/pull/195682)。

4. **工程可靠性与测试体系**
   - 修复 GitHub API 读取失败时 CI 扫描不再报告失败的问题，避免真实回归被基础设施异常掩盖：[PR #212966](https://github.com/openclaw/openclaw/pull/212966)。
   - 修复 Codex sandbox exec-server 跨轮次监听器失效的问题：[PR #212845](https://github.com/openclaw/openclaw/pull/212845)。
   - 抽取共享 durable delivery 测试设施，降低测试漂移风险：[PR #212967](https://github.com/openclaw/openclaw/pull/212967)。

**整体推进评估：**  
项目今日在发布工程、UI 稳定性、跨渠道能力和测试可靠性上均有实质推进。按“PR 已合并/关闭”统计，代码吞吐较强；但由于展示列表中大量安全敏感、会话状态敏感 PR 仍待维护者确认，工程推进不能简单等同于全部进入稳定版。

---

## 4. 社区热点

### 高热度 Issues

1. **准备发布式更新机制设计**
   - [Issue #204775](https://github.com/openclaw/openclaw/issues/204775) — **111 条评论**
   - 聚焦更新状态、版本所有权、发布计划以及“点击更新后几分钟内完成，或明确失败回滚”的产品体验。
   - 背后诉求是将更新从隐式维护动作升级为可观察、可恢复、可解释的标准流程。

2. **Linux ext4 下 SQLite WAL inode 被替换导致数据库损坏**
   - [Issue #207162](https://github.com/openclaw/openclaw/issues/207162) — **23 条评论**
   - 用户报告 live Gateway 持有 WAL 时 sidecar inode 被替换，随后出现 B-tree corruption 和 SIGKILL。
   - 这是数据完整性级别的核心诉求，用户需要明确受影响的部署模式、恢复方案及持久化约束。

3. **MEMORY.md / USER.md provenance 信任恢复困难**
   - [Issue #205456](https://github.com/openclaw/openclaw/issues/205456) — **19 条评论**
   - 升级后核心记忆与用户文件被标记为不可信，但缺少清晰的重新信任流程。
   - 社区关注点是：安全机制不能以“无法恢复”为代价，应提供可审计、可操作的修复路径。

4. **Gateway 基线 RSS 升至约 1.9GB**
   - [Issue #181432](https://github.com/openclaw/openclaw/issues/181432) — **17 条评论**
   - Linux ARM64 用户从 2026.9.4 升级至 2026.10.5 后，空载内存从约 300MB 增至 1.89GB，并伴随 SQLite 事务超时。
   - 这直接影响树莓派、NAS 和小型 VPS 用户，是资源效率方面的突出诉求。

5. **npm 更新期间 Gateway 长时间停机**
   - [Issue #181662](https://github.com/openclaw/openclaw/issues/181662) — **14 条评论**
   - Ubuntu/systemd 用户报告升级 activating 阶段 Gateway 停机约 19 分钟，且停机随版本增长。
   - 用户期望更新期间保持服务可用，或至少提供明确进度、预计耗时和可靠回滚。

6. **Matrix E2EE crypto store 在重启或停止时进入不安全终态**
   - [Issue #196512](https://github.com/openclaw/openclaw/issues/196512) — **10 条评论**
   - Matrix 账户启动期间发生 reload/stop 后，E2EE store 会持续拒绝启动，必须执行恢复命令。
   - 这是数据安全与可用性兼具的问题，社区希望启动事务具备真正的原子性。

7. **Google AI Ultra OAuth 被 403 拒绝**
   - [Issue #210913](https://github.com/openclaw/openclaw/issues/210913) — **8 条评论**
   - OpenClaw 2026.12.1 使用 Google OAuth 登录时被判定为未验证应用。
   - 用户需要恢复 Ultra 套餐登录，或获得官方明确说明替代认证路径。

### 高热度 PR

1. **插件 OAuth MCP 工具的最小权限访问**
   - [PR #212877](https://github.com/openclaw/openclaw/pull/212877)
   - 允许插件只发现并调用其自身声明的 OAuth MCP 工具，减少重复登录和额外暴露 Agent tool 的需要。
   - 属于安全敏感变更，仍需维护者审查。

2. **每会话固定工具集合，调用时拒绝单轮权限撤销**
   - [PR #212963](https://github.com/openclaw/openclaw/pull/212963)
   - 目标是避免工具集合跨轮变化导致 provider prompt cache 失效，并强化权限判定。
   - 兼顾性能和缓存命中率，但被标记为兼容性、安全边界风险。

3. **Agent 运行上下文与工具授权快照优化**
   - [PR #212960](https://github.com/openclaw/openclaw/pull/212960)
   - 仅在工具授权和 watched sessions 发生变化时发送对应上下文，减少历史污染和无效快照。

4. **Dreaming 后保留旧聊天历史供 memory backfill 使用**
   - [PR #212902](https://github.com/openclaw/openclaw/pull/212902)
   - 修复 Dreaming 执行后，旧消息无法被 `memory session-backfill` 访问的问题。

5. **记忆回填 rollback/apply 重复写 corpus**
   - [PR #212957](https://github.com/openclaw/openclaw/pull/212957)
   - 修复回滚后重新应用可能造成会话语料重复的问题，被标记为 session-state、data-loss 和 availability 风险。

**热点背后的共同诉求：**  
用户最关心的并非单一功能，而是“**自动执行时不能破坏数据或泄露权限，更新时不能长时间停机，失败后必须有可操作的恢复路径**”。

---

## 5. Bug 与稳定性

### P0 / 严重级别

| 问题 | 影响 | Fix PR 状态 |
|---|---|---|
| [SQLite WAL inode 替换导致 B-tree corruption 与 SIGKILL #207162](https://github.com/openclaw/openclaw/issues/207162) | 数据损坏、Gateway 崩溃；生产事故 | **未见明确 fix PR**，需维护者复核 |
| [Google AI Ultra OAuth 403 #210913](https://github.com/openclaw/openclaw/issues/210913) | 认证不可用，发布体验阻塞 | **未见明确 fix PR** |
| [Session lifecycle upsert 后 session 持续卡死 #203134](https://github.com/openclaw/openclaw/issues/203134) | 会话不可用，需重启 Gateway 恢复 | **未见明确 fix PR** |
| [ask_user 无法投递到 Telegram 且无限挂起 #140085](https://github.com/openclaw/openclaw/issues/140085) | 消息丢失、工具调用永久阻塞 | **未见明确 fix PR** |
| [Invalid background result placement marker 阻断回复 #206032](https://github.com/openclaw/openclaw/issues/206032) | 现有会话无法继续回复 | **未见明确 fix PR** |
| [2026.11.5 beta heartbeat 配置升级冲突 #200224](https://github.com/openclaw/openclaw/issues/200224) | 升级失败或意外重新启用 heartbeat | **未见明确 fix PR** |
| [Windows 睡眠恢复后 UI/WebSocket 重连失败 #140010](https://github.com/openclaw/openclaw/issues/140010) | P1，30–60 秒以上不可达 | **未见明确 fix PR** |

### P1 / 高优先级

| 问题 | 影响 | Fix PR 状态 |
|---|---|---|
| [Gateway RSS 约 1.9GB、SQLite 事务超时 #181432](https://github.com/openclaw/openclaw/issues/181432) | 内存告警、事务变慢 | **未见明确 fix PR** |
| [Gateway 被宿主 OOM 杀死，RSS 约 5.49GiB #193028](https://github.com/openclaw/openclaw/issues/193028) | 进程崩溃 | **未见明确 fix PR** |
| [启动 schema upgrade 复制约 33GB rollout tree，Gateway 迟迟不监听 #203121](https://github.com/openclaw/openclaw/issues/203121) | 启动不可用、磁盘压力 | **未见明确 fix PR** |
| [Windows scheduled-task 冷启动挂起或静默退出 #140161](https://github.com/openclaw/openclaw/issues/140161) | Gateway 无法可靠启动 | **未见明确 fix PR** |
| [Control UI `getAnimations()` 循环占满 CPU #196820](https://github.com/openclaw/openclaw/issues/196820) | UI 回归、应用无响应 | **未见明确 fix PR** |
| [Telegram 重启恢复后 lane ingress 卡住 #142116](https://github.com/openclaw/openclaw/issues/142116) | 消息丢失、重复投递 | **未见明确 fix PR** |
| [Signal 同一轮工具调用前文本丢失 #101793](https://github.com/openclaw/openclaw/issues/101793) | 用户可见回复不完整 | **未见明确 fix PR** |
| [Windows 更新/Doctor 无法刷新 Gateway Task #207674](https://github.com/openclaw/openclaw/issues/207674) | 服务无法恢复 | **未见明确 fix PR** |
| [2026.11.9→2026.11.10 更新被 candidate-doctor 阻断 #205202](https://github.com/openclaw/openclaw/issues/205202) | 升级失败 | **有明确 fix shape/queueable 标记**，但数据未显示已合并 fix |
| [Control UI 无法 steer 活跃 turn #210385](https://github.com/openclaw/openclaw/issues/210385) | 交互控制失效 | **未见明确 fix PR** |

### P2 / 中等优先级

- [运行开始前死亡导致 `agent.run.started` 永久泄漏 #141172](https://github.com/openclaw/openclaw/issues/141172)：可能持续引发 FK 失败和 transcript append 异常，**未见明确 fix PR**。  
- [Memory index 遇到 worker capacity 后直接中止 #196505](https://github.com/openclaw/openclaw/issues/196505)：大语料无法完成，**未见明确 fix PR**。  
- [模型 fallback 通知泄漏到外部渠道 #92473](https://github.com/openclaw/openclaw/issues/92473)：暴露内部路由信息，**未见明确 fix PR**。  
- [WebChat 进度消息错误继承 Telegram threadId #198388](https://github.com/openclaw/openclaw/issues/198388)：进度消息投递失败，**未见明确 fix PR**。  
- [active-memory 不识别德语 recall intent #151766](https://github.com/openclaw/openclaw/issues/151766)：德语用户无法触发 deep recall，**未见明确 fix PR**。  
- [memory-wiki cache cleanup 超时导致语料不可用 #155908](https://github.com/openclaw/openclaw/issues/155908)：长期问题，**未见明确 fix PR**。  
- [Cron scheduler 夜间停滞 5–9 小时后追赶执行 #131500](https://github.com/openclaw/openclaw/issues/131500)：自动化时效性受损，**未见明确 fix PR**。  
- [session observer 在本地模型上发送裸 JSON #211199](https://github.com/openclaw/openclaw/issues/211199)：摘要调用失败，**未见明确 fix PR**。  
- [更新失败：package-doctor #212040](https://github.com/openclaw/openclaw/issues/212040)：Linux x64 更新阻塞，**未见明确 fix PR**。

### 已有明确修复 PR 的代表性回归

- [2026.11.4→2026.11.8 稳定版更新成功校验后回滚 #204816](https://github.com/openclaw/openclaw/issues/204816)：已关闭，且标记为 fix-shape-clear、queueable-fix。  
- [Transcript echo 在多 bot 群聊重复 N 次 #146311](https://github.com/openclaw/openclaw/issues/146311)：已关闭，存在 linked PR。  
- [插件延迟 embedded run 误报 GatewayDrainingError #147997](https://github.com/openclaw/openclaw/issues/147997)：已关闭，存在 linked PR。  
- [模型目录刷新无限循环与资源泄漏 #160120](https://github.com/openclaw/openclaw/issues/160120)：已关闭，标记为 fix-shape-clear。  
- [OpenAI 兼容代理将 max_completion_tokens 限制为 1 #105729](https://github.com/openclaw/openclaw/issues/105729)：已关闭，有复现依据。

**稳定性结论：**  
今日最大风险并非“没有修复”，而是多个 P0/P1 问题仍缺少可追踪的修复分支，且更新、SQLite、会话生命周期、Gateway 内存之间存在较强关联，可能放大为发布级事故。

---

## 6. 功能请求与路线图信号

### 高概率进入下一版本

1. **会话级共享和权限管理**
   - 已在 [v2026.12.6-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1) 出现明确信号。
   - 后续预计继续补齐 Control UI、iPhone 和角色边界测试。

2. **Control UI 会话引用与历史交互完善**
   - [PR #211981](https://github.com/openclaw/openclaw/pull/211981) 支持把会话拖入草稿。
   - 另有搜索定位、终端长链接、内嵌卡片保留等修复集中出现，表明 Web UI 正在快速迭代。

3. **插件 OAuth MCP 工具调用**
   - [PR #212877](https://github.com/openclaw/openclaw/pull/212877) 已具备安全审查标记。
   - 若兼容性验证通过，可能成为插件生态的重要能力。

4. **Signal 原生 poll**
   - [PR #195682](https://github.com/openclaw/openclaw/pull/195682) 已有完整测试说明。
   - 属于补齐跨渠道消息能力的低风险增强。

5. **Zalo 停止生成与渠道控制**
   - [PR #212956](https://github.com/openclaw/openclaw/pull/212956) 已关闭，说明相关修复已进入代码流程。
   - 下一阶段可能继续统一各渠道的 stop/steer 行为。

### 需要产品决策、短期不确定

- [多个 policy alias 映射到一个模型 #140213](https://github.com/openclaw/openclaw/issues/140213)：有明确 proposal 和 decision packet，但仍需维护者确认优先级。  
- [Active Memory 由插件决定 escalation #151178](https://github.com/openclaw/openclaw/issues/151178)：架构价值较高，但涉及单一 provider 所有权和插件边界。  
- [统一聊天会话命名及 subagent session 生命周期 #103067](https://github.com/openclaw/openclaw/issues/103067)：属于跨会话模型的基础设施级改造，落地周期可能较长。  
- [Telegram `sendDice` #137110](https://github.com/openclaw/openclaw/pull/137110)：已有 linked PR，若测试稳定可较快进入发布。  
- [IMAP durable processing handoff #179685](https://github.com/openclaw/openclaw/issues/179685)：偏向生产级可靠性扩展，需先完成产品边界确认。  
- [A2A 单向派发并抑制失败回执 #200344](https://github.com/openclaw/openclaw/issues/200344)：涉及 A2A 语义与错误可见性，兼容性风险较高。

---

## 7. 用户反馈摘要

### 主要使用场景

- **长期运行的自托管 Gateway**
  - 用户普遍通过 systemd、Windows Scheduled Task、npm global 或 NixOS 管理服务。
  - 更新、升级和重启流程是日常运维中的高频摩擦点。

- **个人助理与多渠道接入**
  - Telegram、WhatsApp、Matrix、Signal、Zalo 是主要使用渠道。
  - 用户要求跨渠道行为一致，特别是 stop、steer、poll、音频转写和 session 隔离。

- **长期记忆与历史检索**
  - 用户依赖 `MEMORY.md`、`USER.md`、Dreaming、memory backfill、memory index 和 `sessions_search`。
  - 核心诉求是：记忆必须可恢复、搜索不能静默漏结果、索引不能因容量直接失败。

- **资源受限设备**
  - Raspberry Pi、ARM64、NAS、小型 VPS 用户对 RSS、启动耗时和磁盘复制尤其敏感。

### 真实痛点

- 更新可能停机数分钟到约 19 分钟，且失败点分散在 preflight、candidate doctor、activation 和 rollback。
- 用户遇到错误时经常只能通过重置会话、重启 Gateway、手工执行 doctor 才能恢复。
- “安全机制生效，但无法重新信任合法文件/状态”的问题，引发强烈负面反馈。
- 内部模型 fallback 等诊断信息可能泄漏到用户渠道，反映用户对“内部状态不可外泄”的普遍要求。
- 冷存储后 `sessions_search` 找不到旧 transcript，让用户感觉历史数据“无故消失”。

### 满意与积极信号

- `v2026.12.3` 对插件能力审批和 allowlist 空值的处理获得明确安全收益。
- `v2026.12.6-beta.1` 的会话共享受到关注，说明“受控协作”已成为重要产品方向。
- Control UI 和 iPhone 的大量修复显示项目正在从后端稳定性向日常使用体验延伸。
- 社区愿意提供最小复现、环境和日志，问题报告质量较高；[PR #212966](https://github.com/openclaw/openclaw/pull/212966) 等也显示维护者正在强化回归检测。

---

## 8. 待处理积压

### 长期未闭环的重要 Issue

1. [Windows 睡眠恢复后重连失败 #140010](https://github.com/openclaw/openclaw/issues/140010)  
   自 2026-09-06 创建至今仍未关闭，影响笔记本用户的日常可靠性。

2. [Gateway 高内存与 SQLite 超时 #181432](https://github.com/openclaw/openclaw/issues/181432)  
   影响小内存设备，且与 OOM 崩溃问题相互关联，应建立统一性能专项。

3. [agent.run.started 泄漏 #141172](https://github.com/openclaw/openclaw/issues/141172)  
   自 2026-09 起长期未闭环，持续影响会话状态一致性。

4. [Signal 工具调用前文本丢失 #101793](https://github.com/openclaw/openclaw/issues/101793)  
   自 2026-07 起仍未关闭，属于长期跨渠道消息完整性问题。

5. [Cron 调度器夜间停滞 #131500](https://github.com/openclaw/openclaw/issues/131500)  
   自动化产品价值直接依赖定时器可靠性，应明确负责人和验收复现。

6. [会话命名与 subagent 生命周期 #103067](https://github.com/openclaw/openclaw/issues/103067)  
   长期设计项，需要产品、架构和维护者共同形成最终模型。

7. [Active Memory 插件化 escalation #151178](https://github.com/openclaw/openclaw/issues/151178)  
   仍处于 product decision 阶段，应避免长期悬置。

8. [IMAP durable handoff #179685](https://github.com/openclaw/openclaw/issues/179685)  
   对生产可靠性价值较高，但需要确定最小可靠扩展范围。

### 长期或待补证的 PR

- [PR #212255](https://github.com/openclaw/openclaw/pull/212255)：更新器定位独立 npm 的修复需要维护者确认预检与 staging 行为一致。  
- [PR #212083](https://github.com/openclaw/openclaw/pull/212083)：仅语音 TTS 文本对上下文引擎可见，兼容性标记明确，需补充验证。  
- [PR #212376](https://github.com/openclaw/openclaw/pull/212376)：修正 source-reply 重复行，涉及 session identity，需要避免重复或漏写。  
- [PR #212213](https://github.com/openclaw/openclaw/pull/212213)：自动化声明关联键在局部写入时丢失，需验证删除与普通更新路径。  
- [PR #212963](https://github.com/openclaw/openclaw/pull/212963)：会话级工具集和调用时权限拒绝同时涉及缓存、安全边界及兼容性，是当前最值得优先审查的 PR 之一。

---

## 今日结论

OpenClaw 当前呈现出“**高吞吐、高发布频率、功能快速扩张，但核心状态与更新可靠性仍需收敛**”的阶段。  
短期最值得维护者优先投入的方向是：

1. **SQLite/WAL 与 session lifecycle 的一致性和数据完整性**；
2. **更新流程的停机、回滚和可恢复性**；
3. **Windows 与低内存设备上的 Gateway 稳定性**；
4. **插件、OAuth、Agent 工具权限的安全边界审查**；
5. **为高热度问题补齐明确 fix PR、测试矩阵和发布说明**。

项目整体健康度可评为：**活跃度优秀，交付速度较高；稳定性与变更治理压力偏大，安全敏感 PR 需避免因发布节奏而仓促合并。**

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析

**统计日期：2026-12-05**  
**口径：过去 24 小时 GitHub Issues、Pull Requests、Releases。**  
*注：部分项目未提供历史社区规模、Star、下载量等绝对指标，因此“社区规模”主要依据可见活动量、Issue/PR 吞吐和外部贡献情况判断。*

---

## 1. 生态全景

个人 AI 助手与自主智能体生态正从“模型调用与聊天封装”进入**生产可靠性、权限治理和长期运行能力竞争**阶段：会话状态、SQLite 数据完整性、工具调用、跨渠道交付、记忆恢复和更新可回滚性成为共同核心问题。  
OpenClaw 以最高的日更新量继续扮演生态“主框架型”角色，Hermes Agent 和 LobsterAI 加速桌面端、Gateway 与多设备控制，NanoBot、PicoClaw 则更聚焦轻量个人助手、WebUI 和多模型兼容。与此同时，QwenPaw、OpenHuman 开始明显强化协议兼容、安全边界与审批机制。  
整体呈现“**功能扩张很快，但质量治理滞后**”的特征：多个项目有大量修复 PR 尚未合并，且当日无 Release 的项目居多，说明代码主线活跃并不等于用户已获得稳定版本。  
未来竞争重点将从“是否具备 Agent、Skills、插件和多渠道”转向“**是否可信、可控、可恢复、可审计**”。

---

## 2. 各项目活跃度对比

| 项目 | 今日 Issues | 今日 PR | Release | 闭环概况 | 健康度评估 |
|---|---:|---:|---|---|---|
| **OpenClaw** | 464 | 500 | 2 个：稳定版 `v2026.12.3`、Beta `v2026.12.6-beta.1` | Issue 关闭 236；PR 合并/关闭 321，待处理 179 | **活跃优秀，但风险偏高**；吞吐、发布和生态扩展最强，SQLite、会话生命周期、更新停机仍未收敛 |
| **NanoBot** | 4 | 32 | 无 | PR 合并/关闭 29，待处理 3 | **良好**；WebUI、Gateway、Skills 推进顺畅，长期安全设计和冲突 PR 需处理 |
| **PicoClaw** | 2 | 7 | 无 | PR 关闭 4，待处理 3 | **中等偏积极**；修复方向明确，但历史积压、stale 标记和发版缺失明显 |
| **IronClaw** | 0 | 0 | 无 | 无活动 | **暂无信号**；单日数据不足以判断项目状态 |
| **LobsterAI** | 0 | 12 | 无 | 12 条 PR 全部合并/关闭，无待处理 PR | **中高**；远程协作、DSH 迁移和会话状态收尾集中推进，但缺少公开反馈与发版信号 |
| **QwenPaw** | 14 | 27 | 无 | Issue 活跃 13、关闭 1；PR 待处理 23、闭环 4 | **中等偏积极，beta 稳定性承压**；历史膨胀、分页、纯工具调用失效影响核心体验 |
| **Hermes Agent** | 50 | 50 | 1 个 Canary：`v0.23.6` | Issue 关闭 16、活跃 34；PR 合并/关闭 29、待处理 21 | **活跃偏高但风险较高**；工具容错改善明显，Desktop/Gateway/Profile 会话一致性仍是核心债务 |
| **OpenHuman** | 0 | 27 | 无 | PR 闭环 1，待处理 26 | **中等偏积极**；安全加固覆盖面极广，但约 96% PR 仍待处理，评审和版本交付是瓶颈 |

### 活跃度分层

- **超高速迭代层**：OpenClaw、Hermes Agent  
  日活动量分别达到 964 和 100 条，属于生态中最明显的开发中枢，但治理压力也最大。
- **高速工程推进层**：LobsterAI、QwenPaw、OpenHuman  
  LobsterAI 的零待处理 PR 显示执行效率突出；QwenPaw 和 OpenHuman 则呈现“修复大量生成、发布不足”的特征。
- **稳健迭代层**：NanoBot、PicoClaw  
  活动量较低，但改动更聚焦，适合观察轻量个人助手的产品收敛。
- **静默观察层**：IronClaw  
  今日无活动，暂不能形成有效趋势判断。

---

## 3. OpenClaw 在生态中的定位

### 生态角色

OpenClaw 更接近**个人智能体运行时与消息渠道中枢**，而非单一聊天客户端。其能力边界覆盖：

- 多渠道消息接入：Telegram、WhatsApp、Matrix、Signal、Zalo；
- 会话、长期记忆、Skills、插件、MCP 与 Agent 工具调用；
- Gateway、Control UI、iPhone 和远程控制；
- 自托管、插件生态与持续升级发布。

这使它成为当前同类项目中**功能覆盖最广、发布频率最高、可见社区规模最大**的主框架型项目。

### 相较同类的优势

1. **社区与吞吐规模显著领先**  
   今日 464 Issues、500 PR、2 个 Release；即使排除机器人式批量更新，其 Issue 和 PR 覆盖面仍远高于多数项目。

2. **多渠道与自托管生态更完整**  
   NanoBot、PicoClaw 更偏个人助手与 WebUI，QwenPaw 偏 Agent 平台和企业扩展；OpenClaw 对消息渠道、插件、会话共享和设备端能力的组合更成熟。

3. **发布节奏和产品面扩张快**  
   插件安装审批、allowlist 安全收紧、会话共享、iPhone 体验等已进入正式版或 Beta。

4. **拥有更丰富的生产反馈样本**  
   高热度问题覆盖 Linux ext4/SQLite、Windows 服务、systemd 更新、树莓派/NAS、跨渠道消息、记忆恢复等真实部署环境。

### 技术路线差异

| 项目 | 核心路线 |
|---|---|
| **OpenClaw** | 多渠道、自托管 Gateway、插件/Skills、会话共享与设备端协同的完整运行时 |
| **NanoBot** | 轻量 Python Gateway + WebUI/Workbench，强调 Skills 零安装、CLI 与轻量多实例 |
| **PicoClaw** | 轻量个人助手，Web 聊天、搜索工具与 OpenAI-compatible Provider |
| **Hermes Agent** | Desktop/Gateway/Profile/MCP 深度集成，偏本地自动化和重构后的多界面平台 |
| **LobsterAI** | 桌面 Cowork、DSH 迁移、手机远程控制与云同步，偏桌面任务协同 |
| **QwenPaw** | Provider/Channel 插件化、Creator/Video Memory、企业平台与多用户扩展 |
| **OpenHuman** | 多 Agent 权限、审批、路径隔离、隐私模式和 SaaS 资源治理 |
| **IronClaw** | 今日无数据，暂无法判断路线 |

### 社区规模判断

基于可见活动量：

- **第一梯队**：OpenClaw、Hermes Agent；
- **第二梯队**：QwenPaw、OpenHuman、LobsterAI；
- **第三梯队**：NanoBot、PicoClaw；
- **数据不足**：IronClaw。

需要注意：OpenClaw 的绝对活动量可能包含 bot、维护流水线和大规模自动分诊，不能直接等同于等量真实用户讨论。不过，其高热度 Issue 普遍附带具体环境、复现和日志，社区诊断质量依然明显领先。

---

## 4. 共同关注的技术方向

### 4.1 会话状态与持久化一致性

涉及：**OpenClaw、QwenPaw、Hermes Agent、LobsterAI、OpenHuman**

- OpenClaw：session lifecycle upsert 后卡死、`agent.run.started` 泄漏、SQLite WAL 损坏；
- QwenPaw：历史数据库膨胀约 30 倍、旧会话分页失败；
- Hermes Agent：settlement crash 后 queued turn 永久卡死、归档会话复活、重连重复渲染；
- LobsterAI：自然完成后排队消息被误判 busy、停止事务错误导致队列长期等待；
- OpenHuman：无 Thread Session 共用 ID、错误恢复 Transcript。

**共同诉求：**会话必须具备单一可信状态源，能够在停止、重连、压缩、迁移、归档和异常恢复后保持幂等与连续性。

### 4.2 工具调用可靠性与错误纠正

涉及：**NanoBot、QwenPaw、Hermes Agent、OpenClaw、OpenHuman**

- NanoBot：参数校验失败后模型重复相同调用；
- QwenPaw：纯 tool-call 回复被当作普通文本，工具不执行；
- Hermes Agent：工具目录删除、插件 generation 切换、共享 MCP 生命周期问题；
- OpenClaw：插件安装中断后的能力恢复、工具集合跨轮变化；
- OpenHuman：所有执行路径未统一应用 denylist。

**共同诉求：**工具错误必须形成可纠正反馈闭环；工具权限、可用性及参数错误应跨 Agent、插件、MCP 和多轮会话保持一致。

### 4.3 权限、审批与安全边界

涉及：**OpenClaw、OpenHuman、Hermes Agent、NanoBot、QwenPaw**

- OpenClaw：插件 OAuth 最小权限、会话级工具集、Agent 授权快照；
- OpenHuman：子 Agent Shell 沙箱继承、路径越界、Keychain 脱敏、Flow 审批版本绑定；
- Hermes Agent：MCP lazy 启动、共享工具 park/revive；
- NanoBot：Secret“可使用但不可读取”；
- QwenPaw：插件热重载后当前轮工具不可用。

**共同诉求：**权限策略必须不可绕过、跨执行路径一致且可解释，不能只停留在 UI 设置或单一执行入口。

### 4.4 升级、迁移与可恢复性

涉及：**OpenClaw、LobsterAI、QwenPaw、Hermes Agent**

- OpenClaw：npm 更新期间 Gateway 停机约 19 分钟，更新失败点分散；
- LobsterAI：OpenClaw 向 DSH 迁移后压缩上下文、历史同步和遥测归因异常；
- QwenPaw：beta 数据迁移后存储膨胀与游标兼容问题；
- Hermes Agent：Gateway 执行路径统一、Codex 模型目录与上下文动态发现。

**共同诉求：**升级应可观察、可回滚、尽量不停机，并明确迁移前后状态语义。

### 4.5 多模型与 Provider 兼容

涉及：**NanoBot、PicoClaw、QwenPaw、Hermes Agent**

- NanoBot、PicoClaw：接入 MiniMax-M4；
- QwenPaw：识别 `max_input_tokens`、重试无状态码 Overload、兼容 null usage；
- Hermes Agent：动态识别 Codex 900K 上下文模型；
- PicoClaw：新增具名 OpenAI-compatible Provider 需求。

**共同诉求：**减少逐模型硬编码，兼容流式响应、reasoning、工具调用和 usage 缺失等非标准响应。

### 4.6 WebUI/桌面端性能与交互

涉及：**OpenClaw、NanoBot、PicoClaw、Hermes Agent、QwenPaw**

- OpenClaw：侧边栏并发恢复、长终端链接、聊天卡片与输入丢失；
- NanoBot：搜索可访问性、触控区域、误删确认和视觉反馈；
- PicoClaw：长会话输入触发整页重渲染；
- Hermes Agent：长草稿裁剪、Markdown 表格拆字、重连重复回复；
- QwenPaw：工具卡片高度跳动、新版 UI 信息密度过高。

**共同诉求：**前端应做到局部状态更新、复杂内容稳定渲染、断线重连幂等，避免每次输入重新处理整段历史。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 关键架构特征 |
|---|---|---|---|
| **OpenClaw** | 多渠道、插件、长期记忆、Gateway、Control UI、iPhone、会话共享 | 高级自托管用户、插件开发者、跨设备个人助理用户 | 强运行时与插件生态；安全审批、会话权限和消息渠道是核心边界 |
| **NanoBot** | WebUI/Workbench、Skills、MCP、CLI、轻量 Gateway | Python 开发者、CLI/SSH 用户、个人知识与自动化用户 | 轻量 Python 服务、Home 级多实例、项目/用户级 `.agents/skills` |
| **PicoClaw** | Web 聊天、搜索工具、轻量 Provider 接入 | 需要简洁个人助手和低成本部署的用户 | 轻量架构，Web 交互和 OpenAI-compatible 模型目录持续扩展 |
| **Hermes Agent** | Desktop、Gateway、Profiles、MCP、Skills、代码/文件工具 | 高级本地用户、远程自动化用户、插件生态参与者 | Desktop/Gateway/Profile 多层状态模型；统一执行中枢是当前主线 |
| **LobsterAI** | 桌面 Cowork、手机远程、云同步、DSH | 桌面重度用户、远程任务用户、迁移用户 | 桌面任务执行与移动控制结合，远程文件/图片交付是差异化重点 |
| **QwenPaw** | Provider/Channel 插件、Creator/Video Memory、企业扩展 | 企业开发者、Agent 平台建设者、多模型用户 | 插件化协议层与创作/记忆能力；目前版本兼容和数据迁移压力较大 |
| **OpenHuman** | 多 Agent 治理、审批、路径隔离、隐私、渠道和 SaaS 配额 | 对安全、租户隔离和自动化审计要求较高的生产团队 | 统一策略层与安全边界优先，强调权限继承、版本绑定和运行时阻断 |
| **IronClaw** | 暂无足够数据 | 暂无法判断 | 今日无活动 |

### 架构层面的关键分界

- **OpenClaw vs. LobsterAI**：OpenClaw 偏“消息与智能体基础设施”，LobsterAI 偏“桌面任务工作台与移动控制”。
- **Hermes Agent vs. OpenHuman**：Hermes 偏能力和本地自动化体验，OpenHuman 偏策略、审批和安全治理。
- **NanoBot vs. PicoClaw**：NanoBot 更强调 Skills、CLI、Python 工作台；PicoClaw 更强调轻量 Web 聊天和搜索/Provider 接入。
- **QwenPaw 独立占位**：更强调企业平台、Channel/Creator 插件和多用户扩展潜力，但其当前瓶颈在新版本数据兼容和核心协议稳定性。

---

## 6. 社区热度与成熟度

### A 层：生态中枢与高压快速迭代

**OpenClaw、Hermes Agent**

- 可见 Issue/PR 量最高；
- 均有版本发布；
- 用户反馈具体，生产场景覆盖广；
- 同时存在大量未闭环 P0/P1 或高影响状态问题。

判断：不是低质量，而是“**规模领先、复杂度领先，治理能力尚未完全匹配规模**”。

### B 层：高速工程推进与安全治理

**LobsterAI、QwenPaw、OpenHuman**

- LobsterAI：PR 全部闭环，交付执行力强；但没有公开 Issue 和 Release；
- QwenPaw：PR 供给丰富，但约 85% PR 待处理，beta 存在数据与分页回归；
- OpenHuman：约 96% PR 待处理，安全方向明确但评审发布严重滞后。

判断：处于“**安全边界重构与工程收敛阶段**”，质量和治理能力尚需发布数据验证。

### C 层：聚焦型质量巩固

**NanoBot、PicoClaw**

- NanoBot 今日 29/32 PR 闭环，WebUI、Gateway、Skills 多线落地；
- PicoClaw 核心修复都有对应 PR，但 issue stale、历史 PR 延迟和发版缺失明显。

判断：已越过早期原型阶段，正进入“**从小功能集转向稳定产品体验**”的阶段。

### D 层：静默或数据不足

**IronClaw**

今日无活动，无法区分是维护停滞、战略静默或数据覆盖不足，不宜作负面判断。

### 成熟度判断

- **功能成熟度最高**：OpenClaw；
- **桌面/远程方向成熟度上升最快**：LobsterAI；
- **多界面生态潜力最高但回归压力较大**：Hermes Agent；
- **轻量个人助手较接近稳定收敛**：NanoBot；
- **安全治理设计最系统但落地最滞后**：OpenHuman；
- **企业/Provider 扩展潜力强但版本稳定性待修复**：QwenPaw。

---

## 7. 值得关注的趋势信号

### 7.1 “Agent 能力”正在成为默认能力，差异化转向运行时质量

模型调用、工具调用和基础对话已难以形成壁垒。竞争焦点转向：

- 状态能否保持一致；
- 工具能否稳定执行和纠错；
- 权限是否真正不可绕过；
- 更新失败后能否恢复；
- 长会话、离线和跨设备后是否仍可信。

**开发建议：**新项目不宜只增加模型或 UI 数量，应优先建设统一状态机、幂等执行、可观测性和失败恢复机制。

### 7.2 MCP、插件和子 Agent 正成为新的权限边界

多个项目同时处理 MCP 生命周期、OAuth 最小权限、子 Agent 沙箱和工具 denylist。插件已不只是扩展机制，而是新的高风险执行面。

**开发建议：**

- 权限策略必须在统一规则层执行，不能依赖各插件自觉；
- 每次调用应绑定工具授权快照；
- 对插件、MCP、子 Agent 使用同一套路径限制、审批和审计机制；
- 明确“配置开启”与“策略实际生效”的可观测差异。

### 7.3 数据架构正成为产品可靠性瓶颈

OpenClaw 的 SQLite/WAL、QwenPaw 的历史膨胀、Hermes 的会话结算、LobsterAI 的迁移恢复，共同说明 Agent 产品已不能把会话存储当作简单缓存。

**开发建议：**

- 将数据完整性、迁移和备份恢复纳入核心验收；
- 对消息、记忆和会话 revision 使用增量、不可变结构；
- 建立 WAL、压缩、归档和迁移的故障注入测试；
- 为旧客户端、随机游标和异常 ID 提供严格校验与有限重试。

### 7.4 多端体验要求状态幂等，而非仅视觉优化

Desktop、WebUI、iPhone 和移动远程正在成为标配。重连、停止、继续输入、自然完成等状态转换比普通 UI 细节更容易破坏用户信任。

**开发建议：**

- 用事件 ID 和幂等键处理重连；
- 将 UI 草稿状态与消息历史彻底隔离；
- 对 stop、steer、resume、archive 建立统一状态机；
- 用长会话、慢工具、断网重连组合测试，而非单功能测试。

### 7.5 “Local-only”和 Secret 隔离将成为本地优先产品的核心卖点

OpenHuman 的 Local-only 强制执行和 NanoBot 的“Secret 可使用但不可读”需求，反映用户已不满足于隐私开关标签。

**开发建议：**

- 建立 Secret Provider/凭据代理；
- 工具侧只获得受控凭证句柄，不获得原始 Secret；
- 明确 Embedding、模型网关、日志、Hook、遥测和浏览器自动化的数据出口；
- 对所有隐私声明提供可验证的运行时状态。

### 7.6 高频发布正在暴露变更治理压力

OpenClaw 每日数百条更新、Hermes Canary、多个项目 PR 已合并但无 Release，普遍形成“代码变化快、发布和迁移验证慢”的断层。

**开发建议：**

- 为安全敏感、会话状态和数据库变更设置独立发布批次；
- 自动生成迁移与回滚说明；
- 建立 canary、灰度和高风险变更测试矩阵；
- 不以 PR 关闭数量替代发布质量指标。

---

## 结论

OpenClaw 凭借**多渠道覆盖、插件与记忆生态、持续发布和最大可见活动量**，仍是当前个人 AI 助手/自主智能体领域最核心的参照框架；但其 SQLite、更新停机、Gateway 内存和 session lifecycle 问题，也代表了这一生态由 Demo 走向生产后的共性难题。

其他项目则形成清晰分工：NanoBot、PicoClaw 争夺轻量个人助手入口；Hermes Agent 和 LobsterAI 推进桌面、Gateway 与移动远程体验；QwenPaw 探索企业平台和插件化生态；OpenHuman集中处理权限、审批和隐私治理。下一阶段真正决定竞争格局的，将不再是功能数量，而是能否做到：

> **状态可信、工具可靠、权限不可绕过、升级可恢复、隐私可验证。**

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**日期：2026-12-05**  
**仓库：** [HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

## 1. 今日速览

过去 24 小时共更新 **4 个 Issues**、**32 个 Pull Requests**，其中 **29 个 PR 已合并或关闭**，另有 **3 个 PR 仍待处理**，整体开发吞吐较高。今日进展主要集中于 **WebUI 体验与性能、Gateway 稳定性、Skills 扩展、CLI 交互和模型目录接入**，其中多个 PR 已关闭，说明相关修复或功能已进入合并后的收敛阶段。项目今日没有新版本发布，当前更像是持续集成与功能快速迭代期；不过仍有涉及 **A2A 协议、内联图片处理、凭据安全边界**的重要需求尚未落地。整体项目健康度评估为 **良好且活跃**，但长期未决 PR、工具调用重复问题和高优先级安全设计需求值得维护者持续关注。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**。

因此暂无版本级更新说明、破坏性变更或迁移指引。

---

## 3. 项目进展

### 3.1 WebUI 成为今日最主要的迭代方向

今日多数 PR 围绕 WebUI 的可用性、交互一致性、可访问性和运行性能展开：

- **PR #6989：WebUI 渲染、流式输出、冷启动和 Gateway API 性能优化**  
  覆盖前端运行时渲染、消息流式传输、前端包加载与冷启动，以及 Python Gateway、SQLite 和 HTTP 热路径，属于较系统的性能专项优化。该 PR 已关闭。  
  链接：[PR #6989](https://github.com/HKUDS/nanobot/pull/6989)

- **PR #6984：统一搜索、表单与动效反馈**  
  修复部分搜索标签丢失、空结果缺少返回路径、触控区域过小，以及设置项误删确认不充分等问题。已关闭。  
  链接：[PR #6984](https://github.com/HKUDS/nanobot/pull/6984)

- **PR #6982：改善搜索可访问性、阅读控件与聊天动效**  
  将搜索清除按钮的可点击区域扩大至 44×44 px，并为无结果状态提供明确的清除搜索入口；同时调整阅读控件与聊天动效。已关闭。  
  链接：[PR #6982](https://github.com/HKUDS/nanobot/pull/6982)

- **PR #6991：优化聊天面板悬停与标签展示**  
  将鼠标悬停在聊天数量上时直接打开列表，并缩短面板标签，改善连续选择聊天的效率。已关闭。  
  链接：[PR #6991](https://github.com/HKUDS/nanobot/pull/6991)

- **PR #6987：移除分栏工具栏下方多余分隔线**  
  调整窗格阴影绘制方式，避免双聊天窗格场景中出现视觉杂线。已关闭。  
  链接：[PR #6987](https://github.com/HKUDS/nanobot/pull/6987)

- **PR #6975：托管桌面窗口中隐藏“退出登录”**  
  避免桌面应用连接自有 Gateway 时出现不必要的登录页。已关闭。  
  链接：[PR #6975](https://github.com/HKUDS/nanobot/pull/6975)

- **PR #6952：会话切换器打开时隐藏重复会话标题**  
  解决当前会话标题在标题胶囊和菜单项中重复显示的问题。已关闭。  
  链接：[PR #6952](https://github.com/HKUDS/nanobot/pull/6952)

- **PR #6958：防止 Token 用量图表产生误选文本**  
  避免用户拖拽图表时选中坐标、图例和静态百分比文本。已关闭。  
  链接：[PR #6958](https://github.com/HKUDS/nanobot/pull/6958)

- **PR #6956：MCP 代理开关修改后自动生效**  
  修改已有 MCP 连接的代理设置后自动后台重连，无需手工点击 Apply 或重启。已关闭。  
  链接：[PR #6956](https://github.com/HKUDS/nanobot/pull/6956)

- **PR #6988：浏览器通知支持可选回复预览**  
  允许用户在通知中直接查看回复开头内容，减少重新打开聊天页的操作；默认关闭。PR 当前仍待处理。  
  链接：[PR #6988](https://github.com/HKUDS/nanobot/pull/6988)

### 3.2 Gateway 与多实例运行能力增强

- **PR #6974：按 Home 独立启动和管理 WebUI/Gateway 实例**  
  支持 `nanobot --home test1 webui` 与 `nanobot --home test2 webui` 并行运行，也允许分别停止对应 Gateway，降低多实例部署的端口和进程管理成本。已关闭。  
  链接：[PR #6974](https://github.com/HKUDS/nanobot/pull/6974)

- **PR #6981：修复前台 Gateway 停止时误发信号给调用方**  
  在 Gateway 与 supervisor 共享进程组时，`gateway stop` 仅停止 Gateway PID，避免影响调用方及其他无关进程。该项属于较重要的稳定性与进程隔离修复。已关闭。  
  链接：[PR #6981](https://github.com/HKUDS/nanobot/pull/6981)

- **PR #6960：Gateway 空闲时压缩归档会话历史**  
  在归档后压缩模型消息、展示历史和 Provider 状态，降低长期保留归档会话的数据库体积。已关闭。  
  链接：[PR #6960](https://github.com/HKUDS/nanobot/pull/6960)

### 3.3 Skills 发现与兼容性扩展

- **PR #6821：发现项目和用户级 `.agents/skills`**  
  允许 NanoBot 直接使用 `<project>/.agents/skills/` 与 `~/.agents/skills/` 中的技能，并在聊天中通过 `/skill` 和 `$name` 使用。已关闭。  
  链接：[PR #6821](https://github.com/HKUDS/nanobot/pull/6821)

- **PR #6990：受限项目支持符号链接形式的用户 Skills**  
  修复 `~/.agents/skills` 指向共享目录时被扫描逻辑跳过的问题，并将其纳入只读技能来源。已关闭。  
  链接：[PR #6990](https://github.com/HKUDS/nanobot/pull/6990)

这两项合并后，NanoBot 的 Skills 生态正从内置和工作区插件进一步扩展到项目级、用户级及共享目录场景，降低了复制和安装成本。

### 3.4 模型目录与 CLI 能力

- **PR #6983：内置 MiniMax-M4 模型目录项**  
  新增 MiniMax-M4，声明支持文本和图像输入、100 万 Token 上下文、最多 131,072 Token 输出，并包含推理相关配置；对应 Issue #6971 已关闭。  
  链接：[PR #6983](https://github.com/HKUDS/nanobot/pull/6983)  
  关联：[Issue #6971](https://github.com/HKUDS/nanobot/issues/6971)

- **PR #6985：Classic 模式下 Ctrl+C 仅中断当前任务**  
  修复等待回答时按 Ctrl+C 会直接退出 CLI 的问题，现在会停止当前任务并保留会话，显著改善 SSH 场景下的使用连续性。已关闭。  
  链接：[PR #6985](https://github.com/HKUDS/nanobot/pull/6985)

### 3.5 配置与文档改进

- **PR #2475：允许用户配置 exec allow/deny 模式**  
  为 `tools.exec` 增加允许和拒绝规则，并将配置接入主 Agent 与子 Agent；同时补充 README。PR 当前存在冲突且仍待处理。  
  链接：[PR #2475](https://github.com/HKUDS/nanobot/pull/2475)

- **PR #6993：精简 README 的 Workbench 展示和快速开始**  
  尝试围绕产品体验、安装路径和文档导航重组 README，减少重复说明。该 PR 当前仍待处理。  
  链接：[PR #6993](https://github.com/HKUDS/nanobot/pull/6993)

**整体推进判断：** 今日至少有一批涉及 WebUI 核心体验、Gateway 进程隔离、CLI 中断行为、Skills 兼容性和模型接入的 PR 完成收敛，项目功能面和稳定性均有实质推进。

---

## 4. 社区热点

> 今日展示数据中，所有 PR 的评论数均显示为 `undefined`，因此无法据此比较 PR 的真实讨论热度。以下按议题重要性、更新频率和社区参与度综合整理。

### 4.1 内联图片处理缺少配置与缓存

- **Issue #6833**
- 状态：开放；优先级：P1
- 热度信号：创建于 11 月 29 日，至今已有 **4 条评论**，是今日展示 Issues 中评论最多的一项。

用户指出，多轮或 Agent 对话中的内联图片会在 `_inline_images` 与 `_prepare_copies` 流程中重复处理，带来明显本地 CPU 瓶颈。诉求包括：

- 提供图片处理开关；
- 支持格式选择；
- 增加缓存，避免多轮对话重复转换；
- 降低图片消息场景的延迟与资源消耗。

这是典型的“Agent 日常使用频率提升后暴露出的架构瓶颈”，可能成为后续性能版本的重要优化项。

链接：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)

### 4.2 工具参数错误触发重复调用循环

- **Issue #6969**
- 状态：已关闭；评论数：3
- 热点信号：Issue 关闭，说明相关问题可能已通过其他代码路径或相关 PR 得到处理，但当前展示列表中没有明确对应的修复 PR。

问题在于，当工具返回参数校验错误时，部分模型会反复发起完全相同的调用，而不是修正参数，最终只能通过取消任务或达到迭代上限结束。具体案例涉及 `exec` 工具的 `timeout` 与 `max_runtime` 参数。

其背后的核心诉求是：**工具错误需要形成清晰、可纠正的反馈闭环，避免模型陷入无效重试。**

链接：[Issue #6969](https://github.com/HKUDS/nanobot/issues/6969)

### 4.3 凭据“可用但不可读”的安全边界

- **Issue #6992**
- 状态：开放；评论数：1
- 优先级：安全能力设计

用户希望 Agent 能调用需要凭据的服务，但无法读取或导出凭据本身。目前 `config.json`、环境变量和文件等机制都同时暴露“使用权限”和“读取权限”。

这项诉求并非单纯修补某个泄露点，而是希望 NanoBot 建立更明确的：

- 凭据注入机制；
- 最小权限边界；
- Secret provider 或凭据代理；
- 工具调用时的受控替换；
- 防止 Agent 主动 dump 环境变量的保护策略。

链接：[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992)

### 4.4 MiniMax-M4 内置模型支持

- **Issue #6971 / PR #6983**
- Issue 状态：已关闭；PR 状态：已关闭
- 热度信号：由 MiniMax 团队主动提出，并关联内部任务 NAN-610。

社区诉求是让 MiniMax-M4 直接出现在内置模型目录中，无需用户手工配置。该 PR 已完成闭环，说明外部模型厂商参与 NanoBot 生态建设的路径较顺畅。

链接：[Issue #6971](https://github.com/HKUDS/nanobot/issues/6971)  
链接：[PR #6983](https://github.com/HKUDS/nanobot/pull/6983)

### 4.5 A2A 协议通道

- **PR #1368**
- 状态：开放且存在冲突
- 创建时间：2026-03-01

该 PR 试图基于官方 `a2a-sdk` 0.3.24，将 NanoBot 暴露为 A2A v0.3 Server Channel，并通过 Gateway 提供回环 HTTP 服务及 `/.well-known` 发现能力。

热度不算高，但战略意义较高：它关系到 NanoBot 是否能进入跨 Agent 协作生态。当前主要阻力是长期未合并及分支冲突。

链接：[PR #1368](https://github.com/HKUDS/nanobot/pull/1368)

---

## 5. Bug 与稳定性

### P1：前台 Gateway 停止可能误伤宿主进程

- **PR #6981**
- 影响：Gateway 停止命令可能向共享进程组中的 supervisor 或无关进程发送信号。
- 风险：可能造成调用方异常退出或其他进程被意外终止。
- 状态：已有修复 PR，且 PR 已关闭，推测已合入或完成收敛。

链接：[PR #6981](https://github.com/HKUDS/nanobot/pull/6981)

### P1：工具参数错误引发相同调用死循环

- **Issue #6969**
- 影响：模型无法自行纠正工具参数，重复执行相同调用直至超时、取消或达到迭代上限。
- 风险：资源浪费、响应延迟增加，并可能产生重复副作用。
- 修复状态：Issue 已关闭，但所给数据中没有明确列出对应修复 PR，需进一步确认关联提交。

链接：[Issue #6969](https://github.com/HKUDS/nanobot/issues/6969)

### P1：内联图片处理造成 CPU 瓶颈

- **Issue #6833**
- 影响：多轮及 Agent 场景下重复处理图片，造成高 CPU 占用和响应延迟。
- 风险：长对话、图片密集型任务及多模态模型使用体验明显下降。
- 修复状态：**尚无明确 fix PR**。

链接：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)

### P2：Classic CLI 的 Ctrl+C 导致整个 CLI 退出

- **PR #6985**
- 影响：用户只想中断当前回答，却被迫退出会话。
- 风险：在 SSH 或长期运行的自动化场景中影响较大。
- 状态：已有修复 PR，且 PR 已关闭。

链接：[PR #6985](https://github.com/HKUDS/nanobot/pull/6985)

### P2：MCP 代理设置需要手工应用

- **PR #6956**
- 影响：修改代理开关后旧连接不会立即采用新配置。
- 风险：用户误以为设置未生效，或需要执行额外重启操作。
- 状态：已有修复 PR，且 PR 已关闭。

链接：[PR #6956](https://github.com/HKUDS/nanobot/pull/6956)

### P2：WebUI 搜索、触控、删除确认和视觉反馈问题

涉及多个 PR：

- [PR #6984](https://github.com/HKUDS/nanobot/pull/6984)
- [PR #6982](https://github.com/HKUDS/nanobot/pull/6982)
- [PR #6988](https://github.com/HKUDS/nanobot/pull/6988)
- [PR #6987](https://github.com/HKUDS/nanobot/pull/6987)
- [PR #6958](https://github.com/HKUDS/nanobot/pull/6958)
- [PR #6952](https://github.com/HKUDS/nanobot/pull/6952)
- [PR #6975](https://github.com/HKUDS/nanobot/pull/6975)

主要问题包括：

- 搜索标签和空结果路径不清晰；
- 清除按钮点击区域过小；
- 设置中的误删确认不足；
- 双窗格阴影产生多余分隔线；
- Token 用量图表拖拽时误选静态文本；
- 桌面端出现重复标题或不必要的“退出登录”。

其中大部分已有对应 PR 并已关闭；PR #6988 的通知回复预览仍待处理。

### P2：受限项目无法发现符号链接指向的用户 Skills

- **PR #6990**
- 影响：共享 Skill 目录被跳过并持续记录警告。
- 状态：已有修复 PR，且 PR 已关闭。

链接：[PR #6990](https://github.com/HKUDS/nanobot/pull/6990)

---

## 6. 功能请求与路线图信号

### 6.1 内联图片处理开关、格式选择与缓存

- 来源：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)
- 路线图判断：**较可能进入近期性能迭代**。

该需求同时解决功能可控性和性能瓶颈，且已被标记为 P1。在当前数据中没有对应 PR，但一旦出现，预计会涉及 `providers/images.py`、图片复制策略和多轮会话缓存机制。适合纳入下一版本的图片、多模态或性能专项更新。

### 6.2 凭据不可读的安全执行边界

- 来源：[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992)
- 路线图判断：**属于中期架构级路线图信号**。

该需求可能演化为 Secret Provider、凭据代理或按工具注入机制。它会影响配置系统、工具执行环境、进程环境变量和日志脱敏，改动范围较大，短期直接合入的可能性低于图片处理优化，但安全价值高，值得建立设计 Issue 或 RFC。

### 6.3 A2A 协议 Channel

- 来源：[PR #1368](https://github.com/HKUDS/nanobot/pull/1368)
- 路线图判断：**长期生态能力，仍在早期整合阶段**。

项目已经具备 Gateway 和 Channel 抽象，A2A 的加入有助于 NanoBot 从个人助手向可互操作 Agent 节点扩展。不过 PR 已创建约三个月且存在冲突，若近期没有维护者重新整理分支，其进入下一版本的可能性偏低。

### 6.4 Exec 允许/拒绝规则配置

- 来源：[PR #2475](https://github.com/HKUDS/nanobot/pull/2475)
- 路线图判断：**需求明确，但需要解决长期冲突后合入**。

配置能力本身与当前安全边界诉求高度相关，尤其能降低用户自定义命令的误执行风险。该 PR 同样存在长期滞留问题，建议优先解决冲突并复核主 Agent、子 Agent 与默认拒绝规则是否保持一致。

### 6.5 WebUI 通知回复预览

- 来源：[PR #6988](https://github.com/HKUDS/nanobot/pull/6988)
- 路线图判断：**具备进入近期 WebUI 小版本迭代的可能**。

功能范围明确、实现边界清晰，且默认关闭，兼容风险相对较低。当前仍在待合并列表，最终是否进入下一版本取决于评审结果。

### 6.6 README 与快速开始重构

- 来源：[PR #6993](https://github.com/HKUDS/nanobot/pull/6993)
- 路线图判断：**可能随文档更新合入**。

内容以 Workbench 展示、安装路径和快速开始为主，属于低风险文档改进。

---

## 7. 用户反馈摘要

### 多轮图片对话的实际性能痛点

用户明确指出，内联图片处理在多轮或 Agent 对话中缺乏配置和缓存，导致严重本地 CPU 瓶颈。这表明性能问题已不只是理论上的边缘场景，而是影响日常长对话和多模态任务的核心体验。  
来源：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)

### 模型工具纠错能力不足

当参数校验错误无法有效引导模型修正时，模型会重复相同调用。用户最终只能取消任务或等待迭代上限，说明当前错误反馈机制在“模型可修复性”和“重复执行防护”方面仍需加强。  
来源：[Issue #6969](https://github.com/HKUDS/nanobot/issues/6969)

### 凭据权限模型不满足真实部署需求

现有方式无法做到“Agent 可以使用 Secret，但无法读取 Secret”。用户列举了配置文件、环境变量和文件读取等多条暴露路径，反映出需求来自真实部署场景，而非理论上的安全偏好。  
来源：[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992)

### 模型厂商希望降低配置门槛

MiniMax 团队希望 M4 能直接进入内置目录，并提供了上下文窗口、输出限制和模态信息。这说明 NanoBot 的内置模型目录对用户和厂商具有较高价值，同时也要求项目持续跟进模型能力的快速演进。  
来源：[Issue #6971](https://github.com/HKUDS/nanobot/issues/6971)  
来源：[PR #6983](https://github.com/HKUDS/nanobot/pull/6983)

### WebUI 细节体验正在快速改善

今日多项 PR 集中修复搜索可访问性、空结果退出、触控区域、误删确认、图表误选、视觉分隔线和桌面端状态显示。这些反馈表明 WebUI 已进入从“功能可用”向“细节体验精细化”推进的阶段。  
来源：[PR #6984](https://github.com/HKUDS/nanobot/pull/6984)  
来源：[PR #6982](https://github.com/HKUDS/nanobot/pull/6982)

### SSH 场景强调会话连续性

Classic CLI 原先在 Ctrl+C 时直接退出，对通过 SSH 管理机器的用户尤其不友好。改为仅中断当前任务，恢复了会话连续性，是针对明确使用场景的改进。  
来源：[PR #6985](https://github.com/HKUDS/nanobot/pull/6985)

### Skills 用户希望零安装共享

项目和用户 `.agents/skills` 的发现支持，以及符号链接共享目录兼容，说明用户倾向于直接复用既有技能仓库，而不是复制或重新安装。  
来源：[PR #6821](https://github.com/HKUDS/nanobot/pull/6821)  
来源：[PR #6990](https://github.com/HKUDS/nanobot/pull/6990)

---

## 8. 待处理积压

### 8.1 PR #1368：A2A Channel，存在冲突且长期未合并

- 创建于 **2026-03-01**，至今仍有待处理状态。
- 战略价值较高，但分支冲突与长期停滞会增加后续合并成本。
- 建议：维护者确认 A2A 是否仍属当前路线图；若继续支持，应安排重新基于最新主分支整理并明确 SDK 兼容范围。

链接：[PR #1368](https://github.com/HKUDS/nanobot/pull/1368)

### 8.2 PR #2475：Exec allow/deny 配置，存在冲突且长期未合并

- 创建于 **2026-03-25**。
- 需求与当前安全边界讨论直接相关。
- 建议：优先解决冲突，确认默认拒绝列表、空列表语义以及子 Agent 配置继承是否正确。

链接：[PR #2475](https://github.com/HKUDS/nanobot/pull/2475)

### 8.3 Issue #6833：内联图片处理性能与配置能力

- P1，创建于 **2026-11-29**，已持续数周并积累 **4 条评论**。
- 当前没有明确对应实现 PR。
- 建议：拆分需求为“缓存/去重”“格式与开关”“性能基准”三个子任务，明确验收指标。

链接：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)

### 8.4 Issue #6992：Secret 使用与读取隔离

- 仍处开放状态，尚无对应 PR。
- 建议：先创建安全设计文档或 RFC，明确 Secret 来源、注入方式、工具边界、日志脱敏和异常处理，再进入实现阶段。

链接：[Issue #6992](https://github.com/HKUDS/nanobot/issues/6992)

### 8.5 PR #6988、#6993：近期待审 WebUI 与文档变更

- 尚未合并，但需求边界相对清晰。
- 建议：WebUI PR 可优先完成交互和隐私确认；README PR 应与当前官网、Workbench 展示和快速开始内容保持一致。

链接：[PR #6988](https://github.com/HKUDS/nanobot/pull/6988)  
链接：[PR #6993](https://github.com/HKUDS/nanobot/pull/6993)

---

## 今日结论

NanoBot 今日呈现出 **高开发吞吐、明显偏向 WebUI 与运行稳定性、同时开始触及安全和多模态性能核心问题** 的状态。已关闭的 29 个 PR 表明大量工作已经完成收敛，但今日没有版本发布，用户未必能立即从正式发行版中感受到全部改进。

下一阶段最值得关注的三个方向是：

1. **内联图片缓存与配置化**，直接改善多模态、多轮对话性能；
2. **工具错误后的纠错与重复调用保护**，提升 Agent 执行可靠性；
3. **Secret 使用但不可读的权限边界**，补齐生产部署所需的安全基础能力。

**项目健康度：良好（活跃度高、执行力强；长期分支积压与高优先级设计需求仍需关注）。**

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**日期：2026-12-05**  
**统计范围：过去 24 小时**

## 1. 今日速览

过去 24 小时 PicoClaw 共出现 **2 条 Issue 更新**和 **7 条 PR 更新**，其中 **3 条 PR 仍待合并、4 条已关闭**；没有新版本发布。  
今日活跃内容主要集中在 **Web 聊天性能、搜索结果解析、OpenAI 兼容 Provider 接入，以及 MiniMax-M4 支持**，显示项目正同时推进稳定性修复与模型生态扩展。  
不过，部分 PR 创建时间较早、近期才集中关闭，另有多个长期开放事项仍带 `[stale]` 标记，反映出**积压治理和合并响应速度仍有改善空间**。  
整体健康度评估为 **中等偏积极**：功能与修复供给充足，但发布节奏缺失、长期 Issue/PR 响应偏慢。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**。

---

## 3. 项目进展

### 已关闭或合并的重要 PR

- **[#1559] 合并多个修复 PR**
  - 汇总合入 PR #1327、#1319、#1318、#1313。
  - 该 PR 创建于 2026-03-14，直至今日才关闭，属于长期积压项的集中处理。
  - **进展意义：**有助于减少历史修复分支长期滞留，但原始 PR 的具体修复内容未在摘要中展开。
  - 链接：https://github.com/sipeed/picoclaw/pull/1559

- **[#1560] 合并多个修复 PR**
  - 汇总合入 PR #1312、#1311、#1308。
  - 同样属于较早创建、今日集中关闭的维护动作。
  - **进展意义：**推动历史修复进入主线，但也说明修复 PR 的审阅、合并或发布链路存在明显延迟。
  - 链接：https://github.com/sipeed/picoclaw/pull/1560

- **[#1551] 合并多个修复 PR**
  - 汇总合入 PR #1428、#1422、#1417。
  - 今日关闭后，更多历史修复被纳入项目主线。
  - **进展意义：**对提升整体稳定性和收拢长期分支具有积极作用。
  - 链接：https://github.com/sipeed/picoclaw/pull/1551

- **[#2516] 停用定时同步变基任务**
  - 移除 `sync-rebase` 工作流中的每日 `0 0 * * *` 定时计划，保留 `workflow_dispatch` 手动触发能力。
  - **进展意义：**可减少自动同步变基带来的重复执行、CI 噪声或维护干扰，同时不直接删除维护能力。
  - 链接：https://github.com/sipeed/picoclaw/pull/2516

### 今日待合并的重要 PR

- **[#3476] 隔离聊天草稿更新与消息渲染**
  - 将草稿状态移入 `ChatComposer`，避免每次输入都重新触发整个聊天页及历史消息渲染。
  - 预计可降低长会话中的 Markdown 解析和语法高亮开销。
  - **状态：**开放，且带 `[stale]` 标记。
  - 链接：https://github.com/sipeed/picoclaw/pull/3476

- **[#3483] 修复 DuckDuckGo 摘要与搜索结果错位**
  - 当前实现分别收集标题、URL 和 snippet；当某些结果没有摘要时，后续结果文本可能被错误地绑定到前一个 URL。
  - **状态：**开放。
  - 链接：https://github.com/sipeed/picoclaw/pull/3483

- **[#3485] Direct Provider 支持 MiniMax-M4**
  - 新增 MiniMax-M4 的可选预设和启动器推荐模型。
  - 同时处理 `thinking_level` 在构建直连请求时被丢弃，以及工具结果中模型推理内容被剥离的问题。
  - **状态：**开放。
  - 链接：https://github.com/sipeed/picoclaw/pull/3485

### 整体推进程度

今日没有大型功能发布，但有三类实质进展：

1. **Web 交互性能优化：**[#3476](https://github.com/sipeed/picoclaw/pull/3476) 直接对应已报告的输入卡顿问题。
2. **搜索工具正确性修复：**[#3483](https://github.com/sipeed/picoclaw/pull/3483) 改善结果与摘要的数据对应关系。
3. **模型兼容性扩展：**[#3485](https://github.com/sipeed/picoclaw/pull/3485) 推进 MiniMax-M4 与 reasoning/tool-result 场景兼容。

总体可评价为：**修复方向明确、工程推进有效，但尚无新版本输出，因此用户侧改善仍取决于 PR 合并与后续发版。**

---

## 4. 社区热点

### Issue：Web 聊天输入严重卡顿

- **Issue [#3475]**
- 标题：`[BUG] Significant lag/stuttering when typing in web-based chat interfaces`
- 作者：@momomobinx
- 状态：开放，带 `[stale]`
- 评论数：2；点赞数：0
- 创建时间：2026-11-27；最近更新：2026-12-04
- 链接：https://github.com/sipeed/picoclaw/issues/3475

**讨论与诉求：**

- 用户在 PicoClaw **0.3.1**、Ubuntu 22.04 服务端、Windows Chrome 客户端、Web 渠道、DeepSeek 模型环境下使用聊天界面。
- 在长会话且同时显示 reasoning 与 tool output 时，输入会出现明显延迟和卡顿。
- 配套 PR [#3476](https://github.com/sipeed/picoclaw/pull/3476) 指出根因是草稿输入每次都触发聊天页面及历史消息重复渲染，并重复执行 Markdown 解析和语法高亮。

**热度判断：**

评论数在当日两条 Issue 中最高，并已有针对性修复 PR，是今日最值得优先处理的技术反馈之一。不过 Issue 与 PR 均带 `[stale]`，说明自动 stale 标记与近期实际活跃度之间可能存在不一致。

### Issue：新增 AI/ML API 兼容 Provider

- **Issue [#3484]**
- 标题：`[Feature] Add AI/ML API as a named OpenAI-compatible provider`
- 作者：@Lookoff-AIMLAPI
- 状态：开放
- 评论数：1；点赞数：0
- 创建时间：2026-12-02；最近更新：2026-12-04
- 链接：https://github.com/sipeed/picoclaw/issues/3484

**讨论与诉求：**

- AI/ML API 希望以**具名 OpenAI-compatible Provider** 的形式加入 PicoClaw。
- 用户希望配置 API Key 后，可直接在 Web UI 中选择对应聊天模型。
- 提案还强调该服务可提供超过一万种模型及 MCP 工具，并以 API 聚合形式降低多模型接入成本。

**热度判断：**

点赞和评论数量有限，当前更接近一项有商业生态背景的集成提案，而非广泛社区共识。其价值取决于 PicoClaw 是否支持灵活的兼容端点、自定义 Provider 名称，以及模型发现机制。

---

## 5. Bug 与稳定性

### 严重级别：高

#### Web 聊天输入延迟与卡顿

- **报告：**[#3475](https://github.com/sipeed/picoclaw/issues/3475)
- **影响范围：**Web 聊天界面，尤其适用于长会话、包含 reasoning 和 tool output 的场景。
- **表现：**输入草稿时页面反复渲染，造成明显卡顿和打字不流畅。
- **已有修复 PR：**是，[#3476](https://github.com/sipeed/picoclaw/pull/3476)。
- **状态：**PR 尚未合并，Issue 仍开放且被标记为 stale。
- **评估：**目前是今日最接近进入下一版本的明确稳定性修复，应优先完成复现验证、性能对比和合并。

### 严重级别：中

#### DuckDuckGo 搜索摘要与结果错位

- **报告与修复：**[#3483](https://github.com/sipeed/picoclaw/pull/3483)
- **影响范围：**使用 DuckDuckGo 搜索且部分结果缺少 snippet 的场景。
- **表现：**后续搜索结果的摘要可能显示在前一个结果 URL 下，导致引用来源与内容不一致。
- **已有修复 PR：**是，当前 PR 即修复。
- **状态：**待合并。
- **评估：**不会导致主流程不可用，但会影响 Agent 搜索、引用和事实核查的可靠性，优先级应高于普通体验优化。

### 严重级别：中

#### MiniMax-M4 直连模式兼容性缺失

- **相关 PR：**[#3485](https://github.com/sipeed/picoclaw/pull/3485)
- **影响范围：**使用 direct MiniMax provider、MiniMax-M4、reasoning 参数或工具调用结果的会话。
- **表现：**
  - 构建请求前可能丢弃 `thinking_level`；
  - 返回工具结果时可能剥离模型推理内容。
- **已有修复 PR：**是。
- **状态：**待合并。
- **评估：**可能导致 reasoning 行为、模型配置和工具调用体验不一致；在正式支持 MiniMax-M4 前应完成验证。

### 严重级别：低至中

#### 自动化同步变基任务造成维护噪声

- **PR：**[#2516](https://github.com/sipeed/picoclaw/pull/2516)
- **表现：**每日定时执行 sync-rebase，可能产生重复 CI 运行或维护干扰。
- **处理方式：**停用定时触发，保留手动运行。
- **状态：**已关闭。
- **评估：**主要影响维护效率，未显示直接用户功能回归。

---

## 6. 功能请求与路线图信号

### 具名 OpenAI-compatible Provider

- **请求：**[#3484](https://github.com/sipeed/picoclaw/issues/3484)
- **核心诉求：**将 AI/ML API 作为具有明确名称的兼容 Provider，而不仅是通用 OpenAI-compatible 配置。
- **可能进入下一版本的依据：**
  - 与 PicoClaw 扩展模型生态的方向一致；
  - 可复用现有 OpenAI-compatible 请求层；
  - 对多模型聚合服务具有明确接入价值。
- **纳入条件：**
  - Provider 名称需与通用兼容配置区分；
  - 应支持模型发现或手动模型列表；
  - 需明确认证、模型 ID、工具调用和流式响应的兼容性；
  - 最好避免只对单一厂商形成硬编码。
- **判断：****中等可能。**若项目已有可扩展 Provider 注册机制，实施成本可能较低；若当前配置体系较固定，则需等待架构改造。

### MiniMax-M4 直连支持

- **提案：**[#3485](https://github.com/sipeed/picoclaw/pull/3485)
- **范围：**
  - 新增 MiniMax-M4 可选预设；
  - 在启动器中提供建议模型；
  - 修复 `thinking_level` 丢失；
  - 调整工具结果中的 reasoning 处理。
- **下一版本可能性：****较高。**
- **原因：**改动集中、目标模型明确，并已有完整 PR 实现；相比开放式 Provider 集成，更接近可直接合入和发布的交付项。

### 下一版本候选优先级

1. **高优先级：**[#3476](https://github.com/sipeed/picoclaw/pull/3476)——修复 Web 输入卡顿。
2. **高优先级：**[#3483](https://github.com/sipeed/picoclaw/pull/3483)——修复搜索结果与摘要错位。
3. **中高优先级：**[#3485](https://github.com/sipeed/picoclaw/pull/3485)——支持 MiniMax-M4。
4. **待架构评估：**[#3484](https://github.com/sipeed/picoclaw/issues/3484)——具名 OpenAI-compatible Provider。

---

## 7. 用户反馈摘要

### 已确认的真实痛点

- **交互流畅度不足：**Web 聊天在长会话、reasoning 和 tool output 同时显示时，输入延迟明显，直接影响连续对话体验。来源：[#3475](https://github.com/sipeed/picoclaw/issues/3475)。
- **性能问题具有可定位的技术根因：**[#3476](https://github.com/sipeed/picoclaw/pull/3476) 将问题归因于组件状态边界和整页重复渲染，说明反馈已进入可实施修复阶段。
- **Provider 配置体验仍有缺口：**用户不只是需要一个兼容 OpenAI API 的地址，更希望它作为可识别、可选择的 Provider 出现在 Web UI 中。来源：[#3484](https://github.com/sipeed/picoclaw/issues/3484)。

### 满意或积极信号

- 社区已能提供较具体的环境信息和根因分析，而不仅是泛化描述。
- 关键 Bug 已有对应 PR，Issue 与开发之间形成了直接闭环。
- MiniMax-M4 提案同时覆盖模型预设、reasoning 和工具结果，不只停留在“新增模型名称”。
- DuckDuckGo 修复关注数据关联正确性，说明维护方向正从“功能可用”转向“结果可信”。

### 当前不足

- 今日两个 Issue 的点赞数均为 **0**，社区投票信号较弱。
- 评论总量仅 **3 条**，讨论广度有限。
- Issue 和修复 PR 仍处于开放或 stale 状态，尚未确认用户侧问题已经解决。
- 没有新版本发布，因此上述改进尚无法通过正式发行版本直接触达用户。

---

## 8. 待处理积压

### 长期开放的 Bug Issue

- **[#3475] Web 聊天输入卡顿**
  - 已存在配套修复 PR [#3476](https://github.com/sipeed/picoclaw/pull/3476)。
  - Issue 创建于 2026-11-27，并被标记为 `[stale]`。
  - **建议：**优先确认 PR 状态、复现结果和性能收益；若 PR 已具备合入条件，应尽快合并并纳入下一次发布。
  - 链接：https://github.com/sipeed/picoclaw/issues/3475

### 长期未关闭、近期仍活跃的 PR

- **[#3476] 修复 Web 草稿更新触发整页渲染**
  - 创建于 2026-11-27，带 `[stale]`，但今日仍有更新。
  - **建议：**清理 stale 状态并给出明确审阅结论。
  - 链接：https://github.com/sipeed/picoclaw/pull/3476

### 较早创建、今日集中关闭的合并型 PR

- [#1559](https://github.com/sipeed/picoclaw/pull/1559)：创建于 2026-03-14，今日关闭。
- [#1560](https://github.com/sipeed/picoclaw/pull/1560)：创建于 2026-03-14，今日关闭。
- [#1551](https://github.com/sipeed/picoclaw/pull/1551)：创建于 2026-03-14，今日关闭。

这些 PR 的关闭是积极信号，但三个合并型 PR 同日集中处理，也表明历史修复分支可能长期缺乏明确的审阅、合并或发布路径。建议维护者建立定期批量审阅和发布检查机制。

### 维护积压风险

- 今日无新版本，若 PR 合并后仍不安排发版，修复价值会继续滞后于代码主线。
- 新功能请求与稳定性修复同时增加，应避免 Provider 扩张挤占 Web 性能和搜索正确性问题的处理资源。
- 对带 `[stale]` 标记但实际仍在推进的事项，建议及时调整标签，以免维护者误判优先级。

---

## 总体健康度结论

**健康度：中等偏积极。**

- **活跃度：**24 小时内 9 条 Issue/PR 更新，3 条核心 PR 待合并，讨论和修复供给良好。
- **工程质量：**今日重点均指向可验证的实际问题，包括渲染性能、搜索数据关联和模型兼容。
- **社区反馈：**有明确使用场景，但互动深度和点赞信号偏弱。
- **主要风险：**无新版本发布、多个历史 PR 延迟至今日才关闭、stale 标记与实际活跃状态不一致。
- **近期重点：**优先合并 [#3476](https://github.com/sipeed/picoclaw/pull/3476)、[#3483](https://github.com/sipeed/picoclaw/pull/3483) 和 [#3485](https://github.com/sipeed/picoclaw/pull/3485)，并推动下一版本发布。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**统计日期：2026-12-05**  
**统计范围：过去 24 小时（截至 2026-12-05）**

## 1. 今日速览

过去 24 小时项目新增或更新 **12 条 PR**，全部已合并或关闭，**无待处理 PR**；Issues 更新为 **0 条**，也未发布新版本。  
今日提交高度集中在 **Remote/DSH、Cowork、IM、遥测与云同步** 等远程协作链路，说明项目正集中推进移动端远程控制及 OpenClaw 向 DSH 迁移后的稳定性收尾。  
其中多项 PR 直接修复会话卡死、排队消息未送达、上下文恢复异常、失败信息缺失和遥测失真等问题，整体属于“功能扩张与可靠性加固并行”的阶段。  
从数据看，仓库当日吞吐活跃、合并效率较高，但缺少 Issues、评论和版本发布数据，无法充分判断外部用户反馈密度及发布准备度。

**健康度判断：中高。** 代码推进活跃且 PR 均已闭环，但缺少公开讨论与版本发布信号，且多项变更集中在远程及会话核心链路，仍需关注集成测试和发布回归风险。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此暂无对应的更新说明、破坏性变更及升级迁移要求。

今日 PR 中包含功能开关、迁移兼容和历史同步相关调整；在正式发布前，建议维护者确认这些变更的目标版本及功能开关默认状态：

- 移动远程与云同步功能开关：[PR #3292](https://github.com/netease-youdao/LobsterAI/pull/3292)
- OpenClaw 迁移会话恢复兼容：[PR #3293](https://github.com/netease-youdao/LobsterAI/pull/3293)
- 本地历史冲突与云同步恢复：[PR #3298](https://github.com/netease-youdao/LobsterAI/pull/3298)

---

## 3. 项目进展

### 3.1 移动端远程控制与云同步

- **启用移动远程及云同步能力**  
  [#3292 feat(remote): enable mobile cloud sync and optimize markdown rendering](https://github.com/netease-youdao/LobsterAI/pull/3292)  
  开启 `ENABLE_MOBILE_REMOTE_AND_CLOUD_SYNC` 功能开关，并优化移动远程连接、云同步引导、设备管理、远程控制入口、旧历史同步及 Markdown 渲染流程。这是今日最明确的产品级进展，意味着手机端远程操作与云端历史协同进入更完整的可用阶段。

- **扩展手机远程能力**  
  [#3295 Feat/phone remote](https://github.com/netease-youdao/LobsterAI/pull/3295)  
  提交标题表明项目继续扩展手机端远程使用场景。该 PR 没有提供摘要，无法从现有数据准确判断其具体范围。

### 3.2 会话排队、停止与自然完成稳定性

- **自然完成后继续发送排队追问**  
  [#3296 fix(cowork): send queued follow-ups after natural completion](https://github.com/netease-youdao/LobsterAI/pull/3296)  
  修复桌面任务自然完成时，UI 已显示完成但主进程仍标记运行，导致自动提交的下一条消息收到 `REMOTE_SESSION_BUSY` 并提示“引导未送达”的问题。新逻辑会在本机 DSH 查询原请求，确认请求匹配、成功结束且无活动轮次后再放行。  
  **影响：**降低远程/桌面连续对话被错误拒绝的概率；PR 已包含 Windows Electron + Playwright/CDP 验证。

- **确认停止后恢复排队输入**  
  [#3291 fix(cowork): resume queued input after a confirmed desktop stop](https://github.com/netease-youdao/LobsterAI/pull/3291)  
  修复用户点击“调整方向”后，停止结果因 SQLite 外层事务使用错误而保存失败，造成队列长期等待的问题。修复后停止状态与请求清理共用同一会话事务；摘要称原基线曾等待 125 秒仍未入队，修复版约 **0.45 秒**完成。  
  **影响：**直接改善 Cowork 会话可中断性和消息一致性。

### 3.3 DSH 迁移后的上下文与运行可靠性

- **保留已压缩上下文**  
  [#3293 fix(dsh): preserve compacted context when resuming migrated sessions](https://github.com/netease-youdao/LobsterAI/pull/3293)  
  修复 OpenClaw 升级为 DSH 后，恢复已经压缩过的会话时重新注入退休历史，进而触发不必要的多段摘要。修复会恢复最近一次已验证的压缩结果，或从绑定的 OpenClaw 分支重新初始化。  
  **影响：**减少迁移会话恢复后的 token 消耗、延迟与重复总结风险。

- **完善失败上报并避免泄露原始错误**  
  [#3302 fix(remote): fix delivery collection, wire hashing, and failure reporting](https://github.com/netease-youdao/LobsterAI/pull/3302)  
  将 DSH 轮次及传输失败信息沿 `dshRuntimeAdapter → coworkEngineRouter → sessionCommandService` 传递，并增加中英文安全、本地化的失败描述，如 `remoteModelConnectionInterrupted`，避免直接暴露底层原始错误。  
  **影响：**提高远程任务失败时的可诊断性，同时改善用户侧信息安全性。

- **加强运行证据与控制点校验**  
  [#3297 fix(remote): require run evidence before sealing control checkpoints](https://github.com/netease-youdao/LobsterAI/pull/3297)  
  在封存远程控制检查点前要求具备运行证据，降低缺少真实执行记录却提前结束或封存状态的风险。

### 3.4 文件、图片与历史数据可靠性

- **恢复文件工作进程并收集已保存生成图片**  
  [#3299 fix(remote): recover file workers and collect saved generated images](https://github.com/netease-youdao/LobsterAI/pull/3299)  
  针对远程流程中的文件 worker 恢复及生成图片收集进行修复，改善远程生成文件的交付完整性。

- **从本地历史冲突中恢复云同步**  
  [#3298 fix(remote): recover cloud sync from conflicting local history](https://github.com/netease-youdao/LobsterAI/pull/3298)  
  修复本地历史与云端状态冲突时同步无法恢复的问题，降低历史数据不一致造成的数据可用性风险。

### 3.5 遥测、安全证据与 IM 体验

- **恢复 DSH IM 与工具遥测**  
  [#3300 fix(analytics): restore DSH IM and tool telemetry](https://github.com/netease-youdao/LobsterAI/pull/3300)  
  修复 OpenClaw 向 DSH 迁移后 IM turn、工具失败和能力调用不再正确归因的问题，并优先使用结构化 DSH 工具错误码。  
  **影响：**恢复迁移后的数据观测能力，为后续问题定位和指标对比提供基础。

- **记录安全证据检查失败日志**  
  [#3301 fix(remote): log failed security evidence checks](https://github.com/netease-youdao/LobsterAI/pull/3301)  
  补充远程场景下安全证据检查失败时的日志记录，便于排查鉴权或证据采集异常。

- **在飞书回复中显示配置的耗时信息**  
  [#3294 fix(im): show configured elapsed time in Feishu replies](https://github.com/netease-youdao/LobsterAI/pull/3294)  
  改善飞书 IM 回复中的运行时反馈，使配置好的耗时信息能够正确呈现。

### 3.6 整体推进判断

今日 12 条 PR 覆盖了移动远程、云同步、会话队列、DSH 迁移兼容、错误上报、遥测、安全日志、文件和图片交付等关键链路。其价值不仅在于新增移动远程能力，也在于补齐迁移后的事务、上下文、状态机和可观测性缺口。

按变更方向估算，项目今日在“远程协作可用性”和“核心会话稳定性”两个维度有实质推进；但由于没有版本发布和 Issue 数据，暂不能确认这些能力是否已经稳定交付至用户。

---

## 4. 社区热点

今日所有 PR 的评论数和点赞数均显示为 **0 / undefined**，Issues 更新也为 **0**，因此没有可识别的“讨论最活跃”条目。不能将 PR 数量直接等同于社区热度。

基于技术主题，今日最值得关注的方向如下：

1. **移动端远程与云同步**  
   [#3292](https://github.com/netease-youdao/LobsterAI/pull/3292) · [#3295](https://github.com/netease-youdao/LobsterAI/pull/3295)  
   背后诉求是让用户可通过手机继续控制桌面任务，并保持会话、文件和历史记录同步。  
   这是当前最清晰的产品路线信号。

2. **Cowork 排队消息与任务状态一致性**  
   [#3296](https://github.com/netease-youdao/LobsterAI/pull/3296) · [#3291](https://github.com/netease-youdao/LobsterAI/pull/3291)  
   诉求集中在“任务结束后自动追问不能被拒绝”和“停止任务后队列必须继续”这一连续工作流可靠性。

3. **DSH 迁移后的兼容与可观测性**  
   [#3293](https://github.com/netease-youdao/LobsterAI/pull/3293) · [#3300](https://github.com/netease-youdao/LobsterAI/pull/3300) · [#3302](https://github.com/netease-youdao/LobsterAI/pull/3302)  
   诉求是确保迁移后上下文、失败语义和遥测数据保持正确，否则会影响体验、成本和后续排障。

---

## 5. Bug 与稳定性

### 严重

1. **停止确认事务错误导致排队消息长期阻塞**  
   PR：[#3291](https://github.com/netease-youdao/LobsterAI/pull/3291)  
   状态：**已有修复，PR 已关闭**  
   原基线中消息等待可达 125 秒，涉及 SQLite 事务一致性与用户主动中断后的恢复，属于高影响会话状态问题。

### 高

2. **任务自然完成后排队追问被错误判定为忙碌**  
   PR：[#3296](https://github.com/netease-youdao/LobsterAI/pull/3296)  
   状态：**已有修复，PR 已关闭**  
   直接影响连续对话、自动追问和远程 Cowork 流程。

3. **迁移会话恢复时破坏已压缩上下文**  
   PR：[#3293](https://github.com/netease-youdao/LobsterAI/pull/3293)  
   状态：**已有修复，PR 已关闭**  
   可能导致无效上下文回灌、重复摘要、额外 token 消耗及响应延迟。

4. **本地历史冲突造成云同步无法恢复**  
   PR：[#3298](https://github.com/netease-youdao/LobsterAI/pull/3298)  
   状态：**已有修复，PR 已关闭**  
   涉及用户历史数据的可用性与一致性。

### 中

5. **远程文件 worker 恢复及生成图片收集异常**  
   PR：[#3299](https://github.com/netease-youdao/LobsterAI/pull/3299)  
   状态：**已有修复，PR 已关闭**  
   可能导致生成文件、图片未完整返回。

6. **DSH 传输失败信息缺失或直接暴露底层错误**  
   PR：[#3302](https://github.com/netease-youdao/LobsterAI/pull/3302)  
   状态：**已有修复，PR 已关闭**  
   影响故障定位、用户体验与内部错误信息边界。

7. **控制点缺少运行证据即被封存**  
   PR：[#3297](https://github.com/netease-youdao/LobsterAI/pull/3297)  
   状态：**已有修复，PR 已关闭**  
   可能造成运行状态和审计记录不一致。

8. **DSH 迁移后 IM、工具失败和能力遥测丢失或归因错误**  
   PR：[#3300](https://github.com/netease-youdao/LobsterAI/pull/3300)  
   状态：**已有修复，PR 已关闭**  
   不一定直接表现为用户功能故障，但会降低问题发现和运营分析能力。

### 低

9. **安全证据检查失败缺少日志**  
   PR：[#3301](https://github.com/netease-youdao/LobsterAI/pull/3301)  
   状态：**已有修复，PR 已关闭**  
   主要影响安全事件的诊断效率。

10. **飞书回复未显示配置耗时**  
    PR：[#3294](https://github.com/netease-youdao/LobsterAI/pull/3294)  
    状态：**已有修复，PR 已关闭**  
    属于 IM 展示与可观测性问题，潜在影响较低。

---

## 6. 功能请求与路线图信号

由于今日没有新建 Issue，不能确认这些内容是否由用户显式提出；以下信号主要依据已关闭 PR 的功能方向判断。

### 高概率进入下一版本

1. **移动端远程控制**  
   证据：[#3295](https://github.com/netease-youdao/LobsterAI/pull/3295)、[#3292](https://github.com/netease-youdao/LobsterAI/pull/3292)  
   两项独立 PR 同时推进该方向，且已涉及功能开关、引导、设备管理和云同步，属于明确的近期路线主题。

2. **移动远程历史与云同步完善**  
   证据：[#3292](https://github.com/netease-youdao/LobsterAI/pull/3292)、[#3298](https://github.com/netease-youdao/LobsterAI/pull/3298)  
   除开启能力外，还补齐了冲突恢复，说明云同步并非单点实验，而是在形成完整链路。

3. **远程生成文件的可靠交付**  
   证据：[#3299](https://github.com/netease-youdao/LobsterAI/pull/3299)  
   预计会与移动远程功能形成组合体验：用户不仅能远程发起任务，也能完整取回结果。

4. **可继续工作的任务队列**  
   证据：[#3296](https://github.com/netease-youdao/LobsterAI/pull/3296)、[#3291](https://github.com/netease-youdao/LobsterAI/pull/3291)  
   下一版本应重点覆盖“自然完成”“人工停止”“连续追问”三类状态转换的端到端回归。

### 需要等待发布规划确认

- **安全证据、控制检查点与运行审计增强**  
  [#3297](https://github.com/netease-youdao/LobsterAI/pull/3297) · [#3301](https://github.com/netease-youdao/LobsterAI/pull/3301)  
  属于可靠性与安全基础设施，建议确认是否随远程功能同批发布。

- **迁移会话压缩状态兼容**  
  [#3293](https://github.com/netease-youdao/LobsterAI/pull/3293)  
  建议作为 DSH/OpenClaw 迁移链路的重要修复，在版本说明中标注旧会话恢复行为变化。

---

## 7. 用户反馈摘要

今日 **Issues 更新为 0，且无评论数据**，因此无法从公开用户评论中提取真实痛点、满意度或具体使用反馈。

可从 PR 验证与修复内容间接观察到的共性使用场景包括：

- 用户在桌面端运行任务时，会排队追加问题，并期望任务自然结束后自动继续。
- 用户点击“调整方向”中断任务时，期望队列立即恢复，而不是持续等待。
- 用户通过飞书等 IM 入口使用助手，并关注运行时长、工具调用和执行结果。
- 用户通过手机远程控制桌面任务，并希望会话历史、生成文件和图片能够可靠同步。
- OpenClaw 迁移到 DSH 后，老用户需要无感恢复历史会话，同时避免上下文重复膨胀。

这些内容反映的核心诉求是：**跨设备、跨入口、迁移后的工作流必须连续且状态可信**。不过，由于缺少真实 Issue 评论，不能据此判断用户满意度或问题覆盖面。

---

## 8. 待处理积压

- **待合并 PR：0 条**  
  今日 12 条 PR 均已合并或关闭，不存在公开的 PR 审批积压。
- **长期未响应的重要 Issue：无法判断**  
  今日没有 Issues 更新，当前数据也未提供历史 Issue 列表，因此不能确认是否存在长期未响应项。
- **需要关注但未发现公开等待项的领域**：
  - 移动远程与云同步的正式发布状态：[#3292](https://github.com/netease-youdao/LobsterAI/pull/3292)、[#3295](https://github.com/netease-youdao/LobsterAI/pull/3295)
  - DSH 迁移后旧会话恢复验证：[#3293](https://github.com/netease-youdao/LobsterAI/pull/3293)
  - 云同步冲突场景的数据完整性验证：[#3298](https://github.com/netease-youdao/LobsterAI/pull/3298)
  - 远程文件、图片交付回归：[#3299](https://github.com/netease-youdao/LobsterAI/pull/3299)

**维护建议：**在下一版本发布前，优先执行覆盖“自然完成 → 排队追问”“人工停止 → 队列恢复”“移动端远程 → 文件/图片回传”“云端与本地历史冲突”四类场景的端到端回归测试，并补充版本说明和迁移提示。

---

### 今日结论

LobsterAI 今日呈现 **高代码吞吐、高变更集中度、零公开待处理项** 的状态。主线非常明确：以 DSH 迁移后的稳定性收尾为基础，推动手机远程和云同步落地。12 条 PR 均已闭环，说明执行效率较高；但今日没有版本发布、Issue 活动或评论数据，健康度评估应保持谨慎。下一步关键不只是继续增加功能，而是通过发布与回归验证，把移动远程、云同步和连续会话链路转化为稳定可用的用户体验。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**日期：2026-12-05**  
**统计范围：过去 24 小时 GitHub 活动**

## 1. 今日速览

过去 24 小时 QwenPaw 共更新 **14 条 Issues** 和 **27 条 PR**，其中 Issues 有 **13 条仍为活跃状态、1 条关闭**，PR 仍有 **23 条待合并、4 条已合并或关闭**，项目保持较高开发活跃度。  
今日没有发布新版本，暂无正式 Release 或版本发布说明。  
当前工作重点集中在 **Provider 兼容性、聊天记录存储与分页、插件生命周期、跨平台测试、工具调用稳定性** 等方向，同时有多个 Creator/Video Memory 和 Channel 相关修复 PR 等待合并。  
Issue 侧出现了 **2.3.1-beta.2 的历史记录膨胀、分页游标异常以及工具调用失效** 等较严重问题，提示新版本在数据迁移和兼容性方面仍需加强验证。  
整体来看，项目开发活跃度高、修复与文档并行推进，但 **新版本质量风险和跨平台适配问题较为集中**，建议维护者优先确认关键回归修复及发布节奏。

---

## 2. 版本发布

今日无新版本发布。

因此暂不涉及：

- 正式版本更新内容
- 破坏性变更
- 升级迁移步骤
- Release Notes

目前 Issues 中出现了针对 **QwenPaw 2.3.0.post1** 和 **2.3.1-beta.2** 的反馈，说明社区正在同时关注稳定版和测试版问题。

---

## 3. 项目进展

今日 PR 活动达到 **27 条**，其中 **23 条待合并、4 条已合并/关闭**。根据列表中明确标注的状态，今日可确认的重要变更包括：

### 已关闭或已合并

- **[#9066](https://github.com/agentscope-ai/QwenPaw/pull/9066) — 更新 README 中的 Console Chat 截图**
  - 将英文、中文、日文、俄文和越南文 README 中的旧版 Console 截图更新为 v2.3.1b3 界面。
  - 主要改善快速开始文档与当前产品界面的一致性，属于文档与展示资产更新。
  - 该 PR 状态为 **Closed**。

- **[#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409) — 为 QQ C2C 增加流式消息支持**
  - 基于 QQ 官方流式消息 API，为 QQ Channel Plugin 增加流式回复能力，并参考 Feishu Plugin 的实现方式。
  - 该 PR 已标记为 **Closed**，但从当前摘要无法确认是合并还是未采纳关闭。
  - 其后续合并状态建议由维护者在 PR 页面确认。

### 重点待合并 PR

#### Provider 稳定性

- **[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073) — 重试无状态码的流式 Overload 错误**
  - 兼容 OpenAI-compatible 网关在 HTTP 200 流中返回 “servers are currently overloaded” 且不带状态码的情况。
  - 将原本被归类为 unknown 的错误纳入可重试路径。
  - 有助于降低网关瞬时过载导致的模型调用失败。

- **[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) — 识别 `max_input_tokens` 字段**
  - 在 OpenAI-compatible 模型发现逻辑中支持 `max_input_tokens` 上下文窗口元数据。
  - 与 Anthropic Provider 和 DashScope Discovery 的字段解析保持一致。
  - 预计可改善模型上下文窗口识别和自动配置准确性。

#### 聊天记录与历史分页

- **[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067) — 将 Agent revisions 改为共享字段与增量存储**
  - 不再为每次普通 turn revision 重复保存完整的累计 scroll/seen 状态。
  - 改为不可变 parent chain、scroll/seen patch 和共享字段。
  - 该 PR 与今日报告的历史数据库体积膨胀问题高度相关 [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)，但目前不能确认其是否完整解决迁移后旧数据膨胀问题。

#### 跨平台测试与工程体验

- **[#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074) — Windows 集成测试改用原生 Shell 命令**
  - 修复 Windows 下 PowerShell 执行 POSIX `printf`、`true` 导致测试无法覆盖成功路径的问题。
  - 直接响应 Windows CI 与本地测试不一致的问题。

- **[#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068) — 放宽 Windows 旧版插件生命周期探针超时限制**
  - 针对 Windows 11 启动新 Python 进程较慢、30 秒超时导致测试失败的问题。
  - 属于跨平台稳定性改进。

- **[#9072](https://github.com/agentscope-ai/QwenPaw/pull/9072) — 补充 pre-commit CI 复现说明**
  - 说明贡献者本地依赖安装方式与 GitHub Actions 依赖环境不同的问题。
  - 有助于降低贡献者无法复现 CI 失败的排查成本。

#### Channel 与配置能力

- **[#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834) — 响应路由达到容量上限时回收过期路由**
  - 记录路由打开时间，优先回收旧的 active response route。
  - 解决渠道达到 `RESPONSE_SCOPE_LIMIT` 后无法继续接收响应的问题。

- **[#9029](https://github.com/agentscope-ai/QwenPaw/pull/9029) — 解析飞书位置消息**
  - 将飞书 location 卡片转换为包含地点名称、地址和经纬度的可读文本。
  - 解决位置消息被静默丢弃、智能体无法理解位置信息的问题。

- **[#9069](https://github.com/agentscope-ai/QwenPaw/pull/9069) — 完善环境变量 API 文档**
  - 明确 PUT 会整体替换环境变量集合，PATCH 会合并并保留未提及字段。
  - 补充 catalog 和 reset 端点说明，降低误删配置的风险。

#### Creator 与数据处理修复

- **[#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905) — 严格执行 RFC 6901 数组索引**
  - 防止 JSON Pointer 对数组进行错误元素写入，尤其涉及负数索引和非法 token。

- **[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915) — 校验平衡 JSON 候选**
  - 避免结构化输出解析时被前置说明文字或无效 JSON 干扰。

- **[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917) — 扫描最长有效 JSON**
  - 提升包含尾随文本或多余括号时的 JSON 提取成功率。

- **[#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911) — 支持 `allOf` 的字符串许可判断**
  - 修复包含 `allOf` 的工具参数 schema 无法正确执行字符串强制转换的问题。

- **[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907) — 跳过空文本块**
  - 修复结构化响应首个 text block 为空时提前返回、丢失实际答案的问题。

- **[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) — 优化媒体缺失提示并保留超高截图**
  - 修复媒体未加载时提示残留，以及超高截图可能被裁剪的问题。
  - 当前标记为 Under Review、size/XXL。

整体来看，项目正在同步推进 **协议兼容、数据结构优化、测试覆盖、插件安全和 Channel 能力扩展**，但大量关键修复仍处于待审状态，尚未形成正式版本交付。

---

## 4. 社区热点

### Issues

#### 1. 企业版 Platform-Worker 实现及上游整合建议

- **Issue：** [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- **评论数：** 5
- **点赞数：** 2，为今日展示 Issues 中最高
- **状态：** Open

该 Issue 来自已基于 QwenPaw 完成企业版部署的团队，关注：

- 哪些模块适合回馈上游
- 哪些能力应保持为独立扩展
- QwenPaw 是否需要通用扩展接口
- 企业版后续 PR 如何拆分

**诉求分析：**  
这是今日最明确的路线图与生态信号。用户已经越过“能否落地”的阶段，开始关注“如何进入上游”以及 QwenPaw 的插件边界和扩展规范。维护团队的响应将影响后续第三方扩展生态。

#### 2. 无回复、复制失败及新版 UI 体验下降

- **Issue：** [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)
- **评论数：** 5
- **状态：** Closed

用户反馈三个连续体验问题：

- 对话偶尔只显示思考内容，没有最终答复
- Chrome 和 Edge 中 Ctrl+C 复制经常需要多次操作
- 新版 UI 信息密度更高、响应更迟缓，希望恢复或提供旧版界面切换

**诉求分析：**  
问题不只是功能正确性，也包括输入、复制和界面效率。该 Issue 今日关闭，说明已有处理进展，但 UI 性能和交互一致性仍值得继续观察。

#### 3. 仅包含 tool call 的回复不会执行

- **Issue：** [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)
- **评论数：** 4
- **状态：** Open

当 Agent 回复只有 tool-call block、没有文本时，原始标记会被当作普通文本发送，工具不会执行。

**诉求分析：**  
这是影响智能体任务完成率的协议级 Bug。纯工具调用在 ReAct、自动化工作流和长链路任务中很常见，不能依赖附带说明文字规避。

#### 4. 插件热重载后，本轮工具持续不可用

- **Issue：** [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)
- **评论数：** 3
- **状态：** Open

插件强制安装或卸载后重新安装时，该插件提供的工具在当前 turn 中持续报 generation inactive，直到下一轮才恢复。

**诉求分析：**  
问题与插件热更新、运行中状态一致性和 generation 切换有关。若频繁开发插件，可能导致一轮任务只能部分完成。

### Pull Requests

- 今日展示的 PR 基本未提供评论数，因此无法用评论数准确排名。
- 社交反馈可见的主要 PR 是：
  - **[#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409)**：QQ C2C 流式消息支持，今日已关闭。
  - **[#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834)**：首次贡献者 PR，解决渠道响应路由容量耗尽问题。
  - **[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934)**：Under Review、size/XXL，涉及媒体缺失提示与截图完整性。
  - **[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)**：直接对应 Agent revision 存储效率问题。

---

## 5. Bug 与稳定性

按影响范围、数据风险、任务阻断程度与是否有明确修复 PR 综合排序如下。

### P0 / 高优先级

#### 1. 聊天历史存储膨胀约 30 倍

- **Issue：** [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)
- **版本：** 2.3.1-beta.2
- **现象：**
  - 旧版 `history.db`：203 MB
  - 迁移后多个 per-chat DB 合计约 6.0 GB
  - 单个会话数据库最高约 5.7 GB
- **影响：**
  - 磁盘占用激增
  - 迁移、备份和同步成本大幅上升
  - 可能造成系统盘耗尽和应用性能下降
- **已有相关 PR：**
  - **[#9067](https://github.com/agentscope-ai/QwenPaw/pull/9067)** 优化 Agent revision 存储方式。
- **判断：**  
  尚不能确认 #9067 是否完整覆盖该 Issue，建议维护者明确给出存储增长基准、迁移后清理策略和回滚方案。

#### 2. 历史分页游标错误导致会话加载失败

- **Issue：** [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060)
- **版本：** 2.3.1-beta.2
- **现象：**
  - Platform Web App 移动端打开旧会话失败
  - 后端返回 HTTP 400：`Invalid history cursor`
  - 桌面端可能正常打开
- **相关 Issue：**
  - **[#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)**：客户端生成 `randomUUID` 作为 `after_message_id` 时同样触发 400，并伴随前端无界重试和聊天区间歇性空白。
- **已有明确修复 PR：** 当前展示列表中未见直接对应 PR。
- **判断：**  
  这是 beta 版本的高影响回归，涉及旧消息 ID、随机 UUID 游标、前端重试策略和 Web App 兼容性，建议优先处理。

### P1 / 较高优先级

#### 3. 纯 tool-call 回复被当作文本，工具不执行

- **Issue：** [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)
- **影响：** 阻断无人值守工具调用与自动化工作流。
- **已有明确修复 PR：** 当前展示列表中未发现明确对应 PR。
- **建议：** 对响应解析器增加“仅 tool call、无文本”的协议级测试。

#### 4. Provider 事件校验因空 usage 字段失败

- **Issue：** [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)
- **版本：** 2.3.0.post1
- **环境：** agent2api provider，例如 `agent2api:deepseek-web`
- **现象：** `ModelCallEndEvent` 因 `input_tokens`/`output_tokens` 为 null 抛出 `ValidationError`，即使简单问候也无法完成模型轮次。
- **已有相关 PR：**  
  - **[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)** 改善流式错误重试，但不直接覆盖 null usage 校验。
- **建议：** Provider 边界层应将缺失 usage 规范化为 0 或可选值，同时保留原始数据。

#### 5. 插件热重载后当前轮次工具全部不可用

- **Issue：** [#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)
- **影响：** 插件更新会使当前 turn 的所有工具调用失败，下一轮才恢复。
- **已有明确修复 PR：** 当前展示列表中未发现直接对应 PR。
- **建议：** 检查 generation 切换时的工具注册表快照和调用上下文绑定。

#### 6. Linux 浏览器探测误选非 Chromium 程序

- **Issue：** [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)
- **环境：** Debian 13、KDE Plasma、Python 3.13、QwenPaw 2.3.0.post1
- **现象：**
  - 默认浏览器探测将 `/usr/bin/kfmclient` 误判为 Chromium
  - Browser 工具启动失败
- **影响：** Linux 桌面环境中的 Browser 工具完全不可用。
- **已有明确修复 PR：** 当前展示列表中未发现直接对应 PR。
- **建议：** 浏览器探测应验证可执行文件能力、版本输出和 Playwright 兼容性，而不只依赖桌面环境变量。

### P2 / 中等优先级

#### 7. 随机 UUID 历史游标导致 400 和前端无界重试

- **Issue：** [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)
- **影响：** 聊天列表间歇性空白，恢复依赖助手回复结束；失败请求被前端持续重试。
- **建议：** 同时修复游标验证与前端重试上限，避免无效请求风暴。

#### 8. 工具卡片执行时标题行高度跳动

- **Issue：** [#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063)
- **影响：** 连续执行命令时页面上下跳动，影响可读性和交互稳定性。
- **已有明确修复 PR：** 当前展示列表中未发现直接对应 PR。
- **建议：** 为执行中与已完成状态设置稳定高度、预留操作区或使用固定布局。

#### 9. Windows pre-commit mypy 失败

- **Issue：** [#9044](https://github.com/agentscope-ai/QwenPaw/pull/9044)
- **影响：** Windows 贡献者无法通过文档要求的 pre-commit 检查。
- **相关 PR：**
  - **[#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074)**：修复 Windows 集成测试命令。
  - **[#9072](https://github.com/agentscope-ai/QwenPaw/pull/9072)**：解释 pre-commit CI 环境差异。
- **判断：** 相关 PR 有助于测试和 CI 体验，但 Issue 指向 `local_sandbox.py` 的 10 个类型错误，仍需单独修复。

#### 10. 对话无最终回复、复制失败与新版 UI 卡顿

- **Issue：** [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)
- **状态：** 已关闭。
- **影响：** 核心对话体验、复制操作和界面响应效率。
- **判断：** 已有处理动作，但建议在后续版本中通过回归测试验证随机无回复与复制行为。

---

## 6. 功能请求与路线图信号

### 1. 企业版能力回流与通用扩展接口

- **来源：** [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- **需求：**
  - 明确上游适合接纳的模块
  - 建立企业版扩展边界
  - 提供通用扩展接口
  - 规范企业版 PR 的拆分方式
- **路线图判断：**  
  该 Issue 已有实际部署基础和社区关注，具备进入近期架构讨论的可能。相比单个企业功能，维护者更可能先输出扩展规范、接口边界和贡献模板。

### 2. 云端、多用户部署形态

- **来源：** [#9059](https://github.com/agentscope-ai/QwenPaw/issues/9059)
- **需求：** 提供云端 QwenPaw，并支持多用户。
- **路线图判断：**  
  当前 Issue 信息较简略，尚不能确认官方路线。但结合企业版 Platform-Worker 讨论 [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)，云端化和平台化可能成为中近期的重要方向。建议维护者先明确官方支持边界、身份隔离、租户数据模型及自托管方案。

### 3. Harness 生成文件统一收纳

- **来源：** [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)
- **需求：** 将 Harness 生成的内部文件和目录统一放入 `.qwenpaw/`。
- **路线图判断：**  
  这是低风险、高可用性的体验改进，且边界清晰，较适合进入下一版本。需要同步提供迁移逻辑、忽略规则和旧路径兼容。

### 4. 旧版 UI 或可切换界面

- **来源：** [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)
- **需求：**
  - 恢复旧版 UI
  - 或提供新旧 UI 切换按钮
  - 改善模型切换效率
  - 提升新版界面响应速度
- **路线图判断：**  
  Issue 已关闭，但双 UI 维护成本较高。更现实的方向可能是提供紧凑布局、模型快速切换器和性能优化，而非长期维护两套完整界面。

### 5. CDP 浏览器身份与上下文文档

- **来源：** [#9075](https://github.com/agentscope-ai/QwenPaw/issues/9075)
- **需求：** 解释连接现有 Chrome/CDP 浏览器时 avatar 与 guest 使用的 context、身份隔离方式及 `cdp_url` 配置。
- **路线图判断：**  
  这是文档缺口，预计可较快补充。已有 Browser 配置文档基础 [#9075](https://github.com/agentscope-ai/QwenPaw/issues/9075)，适合在下一轮文档更新中处理。

### 6. QQ 流式消息和飞书位置解析

- **相关 PR：**
  - [#8409](https://github.com/agentscope-ai/QwenPaw/pull/8409)
  - [#9029](https://github.com/agentscope-ai/QwenPaw/pull/9029)
- **路线图判断：**  
  两者都体现 Channel 能力向多模态消息和流式体验扩展。QQ PR 今日已关闭，需确认是否因替代实现或暂缓；飞书位置解析仍是待合并状态。

---

## 7. 用户反馈摘要

### 核心痛点

1. **可靠输出仍是首要问题**
   - [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)：用户遇到只显示思考、不显示答复的情况。
   - [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)：纯 tool-call 回复不执行，直接影响自动任务。
   - [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)：特定 Provider 下连简单问候都会因 usage 校验失败。

2. **新版本历史数据与分页兼容性不足**
   - [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)：存储规模暴增。
   - [#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060)：旧会话在移动 Web App 无法加载。
   - [#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)：随机游标导致空白和无界重试。

3. **跨平台体验差异明显**
   - [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)：Linux/KDE 下 Browser 工具不可用。
   - [#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)：Windows pre-commit 流程失效。
   - [#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074)、[#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068) 正在改善 Windows 测试。

4. **UI 更耗空间，操作效率下降**
   - [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)：用户认为旧版更高效，尤其在模型切换方面。
   - [#9063](https://github.com/agentscope-ai/QwenPaw/issues/9063)：工具卡片状态切换造成持续布局跳动。

### 使用场景与积极信号

- 企业用户已将 QwenPaw 部署到实际项目，并主动寻求上游整合路径 [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)，表明其已经具备生产应用基础。
- 多渠道场景需求明确，包括 QQ 流式回复和飞书位置消息，体现 Channel 插件正在承担真实消息接入工作。
- Harness 在项目中的使用体验总体受到认可，用户主要反对的是生成文件污染项目根目录 [#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)，而非核心工作方式。

### 当前不满意点

- 模型回复偶发为空
- 工具调用无法执行或热更新后失效
- beta 版本历史存储显著膨胀
- 旧会话加载不稳定
- 浏览器、复制和 UI 操作体验不一致
- Windows/Linux 平台支持未达到文档所呈现的完整度

---

## 8. 待处理积压

### 长期或较久未闭环的重要 Issue

#### 1. 企业版 Platform-Worker 上游整合讨论

- **Issue：** [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- **创建时间：** 2026-11-27
- **当前评论：** 5
- **建议：** 尽快给出阶段性结论，明确可上游化模块、扩展接口和 PR 拆分原则，避免企业团队等待。

#### 2. UI 回归与交互效率问题

- **Issue：** [#8521](https://github.com/agentscope-ai/QwenPaw/issues/8521)
- **创建时间：** 2026-10-31
- **当前状态：** 已关闭
- **建议：** 虽已关闭，仍应确认随机无回复、复制失败、新旧 UI 差异是否均有明确修复与回归测试，而不是仅关闭讨论。

### 持续时间较长的待合并 PR

- **[#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)**：Creator JSON Pointer 数组索引安全修复
- **[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)**：空文本块响应解析修复
- **[#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911)**：工具参数 schema `allOf` 字符串强制转换
- **[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)**：结构化输出平衡 JSON 校验
- **[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)**：Video Memory JSON 提取
- **[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)**、**[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)**：Video Memory 分段与图谱合并修复
- **[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934)**：媒体提示及超高截图修复
- **[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)**：OpenAI-compatible 模型上下文窗口识别
- **[#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834)**：Channel 响应路由容量回收

这些 PR 中多项直接对应数据安全、工具调用和稳定性问题，建议优先完成审查、拆分与回归测试。

---

## 项目健康度评估

**综合健康度：中等偏积极，但 beta 版本稳定性承压。**

- **开发活跃度：高**——24 小时内 27 条 PR，涵盖核心代码、测试、文档、Channel 与 Creator 插件。
- **社区参与度：中高**——13 条 Issues 仍活跃，部分 Issue 获得 5 条评论和点赞反馈。
- **缺陷压力：较高**——历史数据膨胀、分页失效、纯工具调用不执行、Provider 校验失败等问题直接影响核心使用。
- **发布状态：** 今日无 Release，近期修复尚未形成稳定版本交付。
- **建议优先顺序：**
  1. 修复历史存储膨胀与分页游标问题 [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)、[#9060](https://github.com/agentscope-ai/QwenPaw/issues/9060)、[#9071](https://github.com/agentscope-ai/QwenPaw/issues/9071)
  2. 修复纯 tool-call 解析与插件热重载失效 [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)、[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)
  3. 兼容 null usage 和异常 Provider 响应 [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)、[#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)
  4. 完成 Linux Browser 与 Windows 工程链修复 [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)、[#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)
  5. 审核并合并高价值安全、协议解析和数据存储修复 PR。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日报日期：2026-12-05**  
**统计口径：过去 24 小时 GitHub 数据**  
**项目健康度评估：活跃偏高，但稳定性与桌面端重构回归风险较高**

---

## 1. 今日速览

过去 24 小时 Hermes Agent 共更新 **50 条 Issues** 和 **50 条 PR**，其中 Issues 新开或保持活跃 **34 条**、关闭 **16 条**；PR 待合并 **21 条**、合并或关闭 **29 条**，开发吞吐较高。社区贡献集中于 **MCP、Profiles/Gateway 会话生命周期、Desktop 重构、Skills/Compaction、文件与代码执行工具**等方向。  
项目发布了 **v0.23.6 Canary**，但当天仍有大量 Desktop 会话恢复、重复渲染、归档状态异常，以及工具在目录被删除后失效等稳定性问题。整体可评价为：**迭代非常活跃、修复覆盖面广，但多个 P1/P2 核心链路缺陷尚未形成完整闭环，新版本发布后的回归压力值得重点关注。**

---

## 2. 版本发布

### [Hermes Agent v0.23.6 Canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6)

- **发布日期：** 2026-12-04
- **版本号：** `canary.20261204T064749Z-v0.23.6`
- **发布性质：** Canary 预发布版本
- **发布包：** 包含 Hermes Desktop 的 macOS Apple Silicon 等构建产物；完整下载项以 Release 页面为准。

#### 本次版本可确认的更新方向

结合当天合并、关闭的 PR，v0.23.6 Canary 周边主要包含：

1. **会话与持久化修复**
   - 修复模型切换后首轮输入中的 mid-turn correction 被错误持久化的问题：[PR #132186](https://github.com/NousResearch/hermes-agent/pull/132186)、[PR #164352](https://github.com/NousResearch/hermes-agent/pull/164352)。
   - 修复会话在 turn 间压缩后出现“无人发送的续写消息”问题：[PR #164415](https://github.com/NousResearch/hermes-agent/pull/164415)。
   - 修复重新打开正在执行的会话时，命令仍显示为 running 的问题：[PR #164353](https://github.com/NousResearch/hermes-agent/pull/164353)。

2. **Desktop 与 WebApp 稳定性**
   - 修复新 Desktop shell 在访问 Library 后重新打开 Chats 侧栏的问题：[Issue #164205](https://github.com/NousResearch/hermes-agent/issues/164205)。
   - 补充 redesigned Desktop 与 WebApp 的 Bot Mode、Skills 导航文档：[PR #164461](https://github.com/NousResearch/hermes-agent/pull/164461)。
   - 修复归档会话重新出现在侧栏并被错误标记为 draft 的问题仍处于开放状态：[Issue #137768](https://github.com/NousResearch/hermes-agent/issues/137768)。

3. **工具与运行环境可靠性**
   - 修复 `search_files` 在会话工作目录被删除后完全不可用的问题：[PR #164433](https://github.com/NousResearch/hermes-agent/pull/164433)。
   - 修复 `execute_code` 在启动目录被删除后持续失败的问题：[PR #164462](https://github.com/NousResearch/hermes-agent/pull/164462)。
   - 修复文件名搜索意外列出 `.git` 等隐藏目录的问题：[PR #164463](https://github.com/NousResearch/hermes-agent/pull/164463)。
   - 修复长期运行进程留下 zombie 后台子进程的问题：[PR #164412](https://github.com/NousResearch/hermes-agent/pull/164412)。

4. **插件与平台兼容性**
   - 修复插件校验器无法返回真实 registration receipt 的问题：[PR #164439](https://github.com/NousResearch/hermes-agent/pull/164439)。
   - 修复 macOS 上读取进程环境触发 `psutil SystemError` 的问题：[PR #164447](https://github.com/NousResearch/hermes-agent/pull/164447)。
   - 修复从 Git worktree 推送 Desktop 变更时 pre-push hook 失败的问题：[PR #164406](https://github.com/NousResearch/hermes-agent/pull/164406)。

#### 破坏性变更

- 从当前提供的数据中，**未发现明确标注的破坏性 API 变更**。
- 新的 Canary 可能包含默认行为调整，例如：
  - `dashboard.sessions` 默认转向 gateway 执行路径：[PR #164247](https://github.com/NousResearch/hermes-agent/pull/164247)；
  - Codex 模型目录和 900K context 选项可能改为动态读取账户模型列表：[PR #164436](https://github.com/NousResearch/hermes-agent/pull/164436)；
  - CLI composer 新增显示配置项：[PR #164454](https://github.com/NousResearch/hermes-agent/pull/164454)。

#### 迁移注意事项

1. **Canary 不宜直接用于关键生产环境**，尤其是依赖 Desktop、Gateway、Profiles 或 MCP 的部署。
2. 升级前验证：
   - `dashboard.sessions` 的执行路径是否与当前部署一致；
   - 独立 `serve`/`dashboard` 是否能被 Gateway 正确接管；
   - Codex 模型名称、上下文窗口和重复模型项是否发生 UI 变化；
   - 多 Profile 共享 MCP 连接在 park/revive 后是否恢复完整工具集。
3. 对 MCP 用户，升级后应重点回归 [`lazy: true` 是否真正延迟启动](https://github.com/NousResearch/hermes-agent/issues/127942)。
4. 对 Desktop 用户，建议清理旧缓存后重新连接 Gateway，并验证会话归档、断线重连和长草稿输入。

---

## 3. 项目进展

过去 24 小时共有 **29 个 PR 合并或关闭**，其中多数为已合入修复、自动格式化或已被替代的重复 PR。项目当天推进的重点包括：

### 3.1 工具执行可靠性明显提升

- [`search_files` 在工作目录被删除后恢复工作](https://github.com/NousResearch/hermes-agent/pull/164433)，同时支持绝对路径或 `~` 路径。
- [`execute_code` 在启动目录被删除后继续运行](https://github.com/NousResearch/hermes-agent/pull/164462)，并在实际运行位置发生变化时明确告知用户。
- [文件名搜索不再枚举 `.git` 等隐藏目录](https://github.com/NousResearch/hermes-agent/pull/164463)，减少无关结果与膨胀的计数。
- [长期运行 Hermes 不再积累 zombie 后台进程](https://github.com/NousResearch/hermes-agent/pull/164412)，覆盖 scratch prune、gateway update、commit-graph refresh 等后台辅助进程。

**推进程度：** 工具生命周期管理形成了较完整的修复组合，是当天最明确、最具系统性的进展之一。

### 3.2 会话状态与压缩链路得到修补

- [mid-turn steer 不再错误覆盖原始用户消息](https://github.com/NousResearch/hermes-agent/pull/164352)。
- [压缩产生的内部续写标记不再显示为用户发送的消息](https://github.com/NousResearch/hermes-agent/pull/164415)。
- [重开 mid-turn 会话时恢复正确的执行状态](https://github.com/NousResearch/hermes-agent/pull/164353)。

**推进程度：** 解决了多个容易造成“用户说了什么”“系统实际执行了什么”混淆的 P2 级问题，但归档、重连重复消息、settlement crash 等问题仍未闭环。

### 3.3 Gateway 与独立 Dashboard 执行路径逐步统一

- [独立 `serve`/`dashboard` 默认将聊天转交 Gateway 执行](https://github.com/NousResearch/hermes-agent/pull/164247)，目标是让会话准入、调度和状态归属更一致。
- 插件目录 CI 修复了 [fork PR 无法获得 trusted-tier 状态](https://github.com/NousResearch/hermes-agent/pull/164437)的问题，有利于外部插件供应商正常进入审核流程。
- [`heartbeat2` 插件目录条目升级至 v0.5.5](https://github.com/NousResearch/hermes-agent/pull/162905)。

**推进程度：** Gateway 正逐渐成为统一执行中枢，有利于多 Profile 和远程部署，但也放大了 Gateway 生命周期缺陷的影响面。

### 3.4 跨平台测试和 CI 质量改善

- [macOS 进程环境读取异常不再导致测试误失败](https://github.com/NousResearch/hermes-agent/pull/164447)。
- [插件宿主崩溃测试改为等待进程真正退出](https://github.com/NousResearch/hermes-agent/pull/164444)。
- [worktree 下的 Desktop pre-push hook 恢复可用](https://github.com/NousResearch/hermes-agent/pull/164406)。
- 自动格式化 PR 已由机器人处理：[PR #164464](https://github.com/NousResearch/hermes-agent/pull/164464)。

**推进程度：** 这些改动不直接增加用户功能，却能减少 CI 噪声和提交阻塞，对高频贡献者尤其重要。

---

## 4. 社区热点

### 4.1 MCP 延迟启动未生效

- **Issue：**[`lazy: true` never engages](https://github.com/NousResearch/hermes-agent/issues/127942)
- **评论数：** 11
- **关注度：** 开放中，带 duplicate 标记，P2
- **诉求：** MCP 服务未返回 `ttlMs` 时，SDK 默认值使 schema-cache 立即过期，Hermes 仍在每次启动时主动拉起服务。
- **社区关切：** 用户希望 `lazy` 真正实现“首次使用前不常驻进程”，减少资源占用与启动副作用。

### 4.2 多 Profile 共享 MCP 服务在 park/revive 后丢失工具

- **Issue：**[Multiplexed profiles lose shared MCP tools](https://github.com/NousResearch/hermes-agent/issues/141223)
- **评论数：** 9
- **反应数：** 1
- **诉求：** 两个 Profile 共享相同 MCP 连接时，只有连接所属 Profile 在服务 park/revive 后恢复工具。
- **社区关切：** 多租户、多 Profile 环境要求共享资源具备一致的生命周期，不能让非 owner Profile 丢失工具能力。

### 4.3 Self-improvement 可能把失败经验错误固化为技能

- **Issue：**[Unresolved failure can become a validated skill](https://github.com/NousResearch/hermes-agent/issues/72269)
- **评论数：** 7
- **诉求：** 后台 review 需要避免把环境依赖失败、否定结论或未解决问题包装成高置信技能。
- **社区关切：** Hermes 的技能系统会影响后续任务行为，错误技能比“没有技能”更具持续性风险。

### 4.4 Kanban 通知/唤醒缺少统一交付契约

- **Issue：**[One delivery contract for every surface](https://github.com/NousResearch/hermes-agent/issues/160908)
- **评论数：** 4
- **诉求：** 约 25 个相关开放报告和 10 个 PR 分别修补通知、去重、执行频率和归属问题，希望统一设计卡片事件对订阅会话的交付语义。
- **社区关切：** 表面化修补难以消除重复唤醒、错误触发和跨会话串扰。

### 4.5 Desktop 长期会话稳定性成为新热点

- [归档会话重新出现且被标为 draft](https://github.com/NousResearch/hermes-agent/issues/137768)：5 条评论。
- [WebSocket 重连后同一回复渲染两次](https://github.com/NousResearch/hermes-agent/issues/164357)：1 条评论。
- [重设计 composer 裁剪长草稿且无法滚动](https://github.com/NousResearch/hermes-agent/issues/164430)：2 条评论、1 个赞。
- [Markdown 表格短标签被拆成单个字符](https://github.com/NousResearch/hermes-agent/issues/145797)：2 条评论、1 个赞。

**趋势判断：** Desktop 重设计的视觉和交互改动正在快速推进，但状态同步、Markdown 布局和编辑器边界问题集中暴露，说明 UI 测试矩阵仍有缺口。

### 4.6 Codex 900K 上下文希望从硬编码转向动态能力发现

- **PR：**[Codex 900K context appears automatically](https://github.com/NousResearch/hermes-agent/pull/164436)
- **相关 Issue：**[Codex 900K opt-in 停止提升](https://github.com/NousResearch/hermes-agent/issues/146756)
- **诉求：** 新 Codex 模型无需每次修改 Hermes 源码即可获得大上下文选项，并避免 Desktop 模型选择器重复列出模型。

---

## 5. Bug 与稳定性

### P1：严重

#### Desktop 遇到 settlement crash 后无法恢复会话

- **Issue：**[A user turn stranded `unknown` has no recovery path](https://github.com/NousResearch/hermes-agent/issues/148778)
- **现象：**
  - 用户 turn 永久停留在 queued 状态；
  - 移除 queued turn 返回原始 `unknown_execution`；
  - Desktop 会话无法继续使用。
- **影响：** 核心会话恢复路径失效，可能造成实际工作无法继续。
- **已有修复：** **未见直接对应的开放 fix PR。**
- **判断：** 应作为最高优先级稳定性事项处理。

### P2：高优先级

#### Desktop 重连后重复渲染同一回复

- **Issue：**[Same reply rendered twice after WebSocket reconnect](https://github.com/NousResearch/hermes-agent/issues/164357)
- **触发：** WebSocket 以 `client_disconnect(1005)` 关闭后，客户端在慢工具 turn 中重连。
- **影响：** 用户看到重复答案，模型或工具可能重复执行。
- **已有修复：** **未见明确对应的 fix PR。**

#### Remote Desktop 无法恢复命名 Profile 的历史会话

- **Issue：**[Named-profile sessions cannot be resumed](https://github.com/NousResearch/hermes-agent/issues/162250)
- **现象：** Remote Desktop 搭配 OAuth/URL 与 multiplexed gateway 时，恢复 named profile 的 stored session 返回 `not_found`。
- **影响：** 远程部署和多 Profile 用户无法继续历史工作。
- **已有修复：** **未见明确对应的 fix PR。**

#### App 创建的 Profile 拒绝所有外部本地 turn

- **Issue：**[App-created profile rejects every external local turn](https://github.com/NousResearch/hermes-agent/issues/164438)
- **影响范围：** `hermes -p <profile> chat -Q`、DM delivery；cron/app/native 路径暂不受影响。
- **症状：** admission 直接以 born-terminal/failed 结束，且缺少有效日志。
- **已有修复：** **未见直接对应的 fix PR。**

#### Windows Desktop 会话中出现“Backend offline”

- **Issue：**[Four independent stalls cause mid-session offline state](https://github.com/NousResearch/hermes-agent/issues/164170)
- **涉及原因：**
  1. 404 未被视为可 fallback；
  2. learning-graph 全局锁；
  3. SQLite 连接池耗尽；
  4. `code_exec` 最长阻塞 300 秒。
- **影响：** 网关仍存活，但 UI 会误判离线并反复重连。
- **已有修复：** [代码执行目录删除修复](https://github.com/NousResearch/hermes-agent/pull/164462)只覆盖其中部分路径；**其余问题未见完整修复 PR。**

#### Desktop 归档会话重新出现并被标为 draft

- **Issue：**[Archived sessions reappear in sidebar](https://github.com/NousResearch/hermes-agent/issues/137768)
- **影响：** 用户无法稳定隐藏归档会话，界面状态与数据库状态不一致。
- **已有修复：** **未见对应 fix PR。**

#### Desktop 长草稿被直接裁剪

- **Issue：**[Composer clips long drafts with no scrolling](https://github.com/NousResearch/hermes-agent/issues/164430)
- **影响：** 长输入前半部分或后续内容不可访问，用户可能误以为内容已保存完整。
- **已有修复：** **未见对应 fix PR。**

### P2：重要但已有明确修复路径

#### 目录删除后文件搜索和代码执行失效

- [`search_files` 工作目录删除后失效](https://github.com/NousResearch/hermes-agent/issues/164170)  
  **修复：**[PR #164433](https://github.com/NousResearch/hermes-agent/pull/164433)
- [`execute_code` 启动目录删除后失效](https://github.com/NousResearch/hermes-agent/pull/164462)  
  **修复：** 同一 PR。

#### Skills 批量失败后留下可加载的半成品

- **Issue：**[Failed skill_manage batch parks half-applied skill](https://github.com/NousResearch/hermes-agent/issues/118691)
- **已有修复：**
  - [PR #133240](https://github.com/NousResearch/hermes-agent/pull/133240)；
  - 相关提交说明明确表示将 rollback park 位置移出 skills root。
- **状态：** Issue 仍开放且带 duplicate 标记，建议确认修复是否已完整进入目标版本后关闭。

#### MCP lazy 启动失效

- **Issue：**[MCP `lazy: true` never engages](https://github.com/NousResearch/hermes-agent/issues/127942)
- **已有修复：** **未见直接 fix PR。**

#### 多 Profile 共享 MCP 工具在 park/revive 后丢失

- **Issue：**[Shared MCP tools lost after park and revive](https://github.com/NousResearch/hermes-agent/issues/141223)
- **已有修复：** **未见直接 fix PR。**

#### Self-improvement 将失败固化为技能

- **Issue：**[Unresolved failure can become a validated skill](https://github.com/NousResearch/hermes-agent/issues/72269)
- **已有修复：** **未见直接 fix PR。**

#### 压缩将 max-iterations 内部提示误当作用户消息

- **Issue：**[Max-iterations nudge is quoted as the user's words](https://github.com/NousResearch/hermes-agent/issues/164202)
- **影响：** 后续压缩可能把内部运行提示带入模型上下文，造成语义污染。
- **已有修复：** [PR #164415](https://github.com/NousResearch/hermes-agent/pull/164415)解决相邻的内部续写标记问题，但针对 max-iterations nudge 的专门修复仍需确认。

#### 自动压缩阈值后未触发

- **Issue：**[Auto-compression did not fire after threshold](https://github.com/NousResearch/hermes-agent/issues/65959)
- **影响：** 长会话可能无限增长，最终只能导出并迁移状态。
- **已有修复：** **未见直接 fix PR。**

### P3：一般问题

- [Desktop Markdown 表格列被逐字拆分](https://github.com/NousResearch/hermes-agent/issues/145797)：影响可读性，暂无直接修复 PR。
- [Telegram 回复分片消息时丢失其余内容](https://github.com/NousResearch/hermes-agent/issues/164268)：影响上下文完整性，暂无直接修复 PR。
- [文件名搜索包含隐藏目录](https://github.com/NousResearch/hermes-agent/issues/164170)：已有 [PR #164463](https://github.com/NousResearch/hermes-agent/pull/164463)。
- [后台辅助进程形成 zombie](https://github.com/NousResearch/hermes-agent/pull/164412)：已有对应修复 PR。

---

## 6. 功能请求与路线图信号

### 6.1 Codex 大上下文动态发现

- **需求来源：**[PR #164436](https://github.com/NousResearch/hermes-agent/pull/164436)、[Issue #146756](https://github.com/NousResearch/hermes-agent/issues/146756)
- **方向：** 从账户模型目录动态识别支持 900K 的模型，避免逐模型硬编码。
- **下一版本可能性：** **高。** PR 已进入开放合并队列，且与 v0.23.6 Canary 的模型目录调整直接相关。

### 6.2 Standalone Serve/Dashboard 默认由 Gateway 执行

- **需求来源：**[PR #164247](https://github.com/NousResearch/hermes-agent/pull/164247)
- **方向：** 统一 Desktop、serve、dashboard 与 gateway 的会话准入和执行路径。
- **下一版本可能性：** **中高。** 功能已实现并带 E2E 标记，但仍需确认默认行为变更的部署兼容性。

### 6.3 面向 `/loop` 的持久化修正投递

- **需求来源：**[Issue #164422](https://github.com/NousResearch/hermes-agent/issues/164422)
- **方向：** 支持在 interval `/loop` 下一次唤醒前，由外部 supervisor 可靠、可认领地投递修正。
- **下一版本可能性：** **中。** 需求非常具体，且与现有 `session.steer` generation fence 相邻，但需要定义完整状态机。

### 6.4 临时维护暂停与健康恢复后自动恢复

- **需求来源：**[Issue #147005](https://github.com/NousResearch/hermes-agent/issues/147005)
- **方向：** 区别于永久全局 `hermes pause`，新增临时 maintenance pause，在 gateway 健康重启后自动恢复调度。
- **下一版本可能性：** **中。** 运维价值明确，但涉及安全边界和恢复条件。

### 6.5 Linux Desktop 预构建安装包

- **需求来源：**[Issue #98171](https://github.com/NousResearch/hermes-agent/issues/98171)
- **方向：** 发布与 Windows/macOS 同级的 Linux Desktop 下载包。
- **下一版本可能性：** **中低。** 社区支持为 3 个赞，但发布、签名、更新和 CI 矩阵成本较高。

### 6.6 CLI Composer 外观和状态配置

- **需求来源：**[PR #164454](https://github.com/NousResearch/hermes-agent/pull/164454)
- **方向：** 新增 `display.cli_dividers` 与 `display.cli_live_status`，允许用户控制 modern composer 的空间占用。
- **下一版本可能性：** **中高。** 配置型功能风险较低，但依赖相关 Issue #164453 的设计收敛。

### 6.7 Kanban 通知/唤醒统一契约

- **需求来源：**[Issue #160908](https://github.com/NousResearch/hermes-agent/issues/160908)
- **方向：** 统一事件来源、订阅关系、投递频率、幂等和唤醒资格。
- **下一版本可能性：** **中。** 需求覆盖面广，可能先以架构 RFC 或分层修复进入，而非一次性整体交付。

### 6.8 Redesigned Desktop/WebApp 文档同步

- **需求来源：**[PR #164461](https://github.com/NousResearch/hermes-agent/pull/164461)
- **方向：** 更新 Bot Mode、Skills、Desktop 导航说明，并同步英文与简体中文文档。
- **下一版本可能性：** **高。** 属于低风险文档更新，且直接服务 Desktop 重设计落地。

---

## 7. 用户反馈摘要

### 7.1 最突出的用户痛点：会话“看起来存在，但无法继续”

用户反馈集中在：

- archived session 刷新后重新出现：[Issue #137768](https://github.com/NousResearch/hermes-agent/issues/137768)
- settlement crash 后 queued turn 永久卡死：[Issue #148778](https://github.com/NousResearch/hermes-agent/issues/148778)
- Remote Desktop 无法恢复 named profile 会话：[Issue #162250](https://github.com/NousResearch/hermes-agent/issues/162250)
- 新建 Profile 的外部 turn 被直接拒绝：[Issue #164438](https://github.com/NousResearch/hermes-agent/issues/164438)
- 重连后同一回答重复出现：[Issue #164357](https://github.com/NousResearch/hermes-agent/issues/164357)

这些反馈共同指向一个核心诉求：**会话状态必须在 Desktop、Gateway、Profile 和持久化层之间保持单一真相。**

### 7.2 Desktop 重设计提升了视觉体验，但破坏基本交互预期

用户认可新界面的同时，集中报告：

- 长草稿被裁剪：[Issue #164430](https://github.com/NousResearch/hermes-agent/issues/164430)
- 表格布局被逐字拆分：[Issue #145797](https://github.com/NousResearch/hermes-agent/issues/145797)
- Chats 侧栏状态无法保持：[Issue #164205](https://github.com/NousResearch/hermes-agent/issues/164205)
- Bot Mode roster 信息丢失：[Issue #163838](https://github.com/NousResearch/hermes-agent/issues/163838)

整体反馈表明，**新 UI 的功能迁移基本完成，但状态保持、输入边界和复杂内容渲染仍需专项回归。**

### 7.3 用户希望“配置一次即可长期有效”

MCP 与 Profile 反馈体现了强烈的平台化需求：

- `lazy: true` 应真正延迟启动，而不是仅表面配置：[Issue #127942](https://github.com/NousResearch/hermes-agent/issues/127942)。
- 共享 MCP 连接在不同 Profile 中应拥有一致生命周期：[Issue #141223](https://github.com/NousResearch/hermes-agent/issues/141223)。
- 远程 Desktop 应能无差别恢复命名 Profile 会话：[Issue #162250](https://github.com/NousResearch/hermes-agent/issues/162250)。

用户并不满足于逐场景补丁，更希望 Gateway/Profile 层提供稳定、统一、可预测的契约。

### 7.4 技能系统需要更高的可信度门槛

- 失败任务可能被后台 review 固化为“已验证技能”：[Issue #72269](https://github.com/NousResearch/hermes-agent/issues/72269)。
- 批量失败回滚时，半成品可能仍位于 skills root：[Issue #118691](https://github.com/NousResearch/hermes-agent/issues/118691)。

用户实际关心的是：**系统不能把暂时失败、环境问题或未解决异常变成未来持续影响行为的知识。**

### 7.5 正向信号

当天修复覆盖了多项真实使用中的“细小但高频”问题：

- 工作目录被删除后，搜索和代码执行仍可恢复：[PR #164433](https://github.com/NousResearch/hermes-agent/pull/164433)、[PR #164462](https://github.com/NousResearch/hermes-agent/pull/164462)。
- 后台进程不再积累 zombie：[PR #164412](https://github.com/NousResearch/hermes-agent/pull/164412)。
- fork PR 可以正常获得插件目录审核状态：[PR #164437](https://github.com/NousResearch/hermes-agent/pull/164437)。
- Desktop/WebApp 导航文档开始与新界面同步：[PR #164461](https://github.com/NousResearch/hermes-agent/pull/164461)。

这些改动表明维护者正积极处理阻碍长期运行和真实部署的问题。

---

## 8. 待处理积压

### 8.1 长期开放且已形成复现或共识的问题

1. **MCP `lazy: true` 不生效**
   - [Issue #127942](https://github.com/NousResearch/hermes-agent/issues/127942)
   - 2026-09-29 创建，评论 11；根因已较明确，但尚无直接修复 PR。

2. **Self-improvement 错误固化失败经验**
   - [Issue #72269](https://github.com/NousResearch/hermes-agent/issues/72269)
   - 2026-07-26 创建，评论 7；涉及技能可信度，风险持续存在。

3. **Skills 批量回滚留下半成品**
   - [Issue #118691](https://github.com/NousResearch/hermes-agent/issues/118691)
   - 有相关修复 PR，但 Issue 仍开放且带 duplicate 标签，需确认发布状态并完成去重关闭。

4. **长 TUI 会话超过阈值后未自动压缩**
   - [Issue #65959](https://github.com/NousResearch/hermes-agent/issues/65959)
   - 2026-07-16 创建，评论 2；长期存在，可能造成上下文与磁盘持续增长。

5. **Named profiles 从不清理 scratch**
   - [Issue #134896](https://github.com/NousResearch/hermes-agent/issues/134896)
   - 已关闭，说明对应修复已落地；但值得纳入长期回归测试，避免默认 Profile 的一次性 prune gate 回归。

6. **长期 Gateway 内 scratch prune 不再执行**
   - [Issue #148451](https://github.com/NousResearch/hermes-agent/issues/148451)
   - 已关闭；同样应关注长生命周期场景下的回归。

7. **受管安装拒绝执行时错误返回 0**
   - [Issue #119966](https://github.com/NousResearch/hermes-agent/issues/119966)
   - 2026-09-23 创建，评论 2；影响 NixOS/Home Manager 等自动更新和脚本编排，但尚未看到直接 fix PR。

### 8.2 仍需维护者尽快确认的 PR 积压

当前有 **21 个 PR 待合并**，建议按以下顺序推进：

1. **会话/稳定性**
   - [PR #164436](https://github.com/NousResearch/hermes-agent/pull/164436)：Codex 900K 动态发现。
   - [PR #164247](https://github.com/NousResearch/hermes-agent/pull/164247)：serve/dashboard 默认 Gateway 路径。
   - [PR #164412](https://github.com/NousResearch/hermes-agent/pull/164412)：后台 zombie 清理。
   - [PR #164433](https://github.com/NousResearch/hermes-agent/pull/164433)、[PR #164462](https://github.com/NousResearch/hermes-agent/pull/164462)、[PR #164463](https://github.com/NousResearch/hermes-agent/pull/164463)：目录删除与文件搜索韧性。

2. **CI 与插件生态**
   - [PR #164437](https://github.com/NousResearch/hermes-agent/pull/164437)：fork PR trusted-tier 状态。
   - [PR #164439](https://github.com/NousResearch/hermes-agent/pull/164439)已关闭，但仍应确认替代 PR 是否保留修复。

3. **文档与配置**
   - [PR #164461](https://github.com/NousResearch/hermes-agent/pull/164461)：Desktop/WebApp 导航文档。
   - [PR #164454](https://github.com/NousResearch/hermes-agent/pull/164454)：CLI composer 配置。

### 8.3 建议维护者新增的回归测试矩阵

- MCP：默认 `ttlMs=0`、共享连接 park/revive、多 Profile 并存。
- Desktop：归档刷新、WebSocket 1005 重连、长草稿、超宽 Markdown 表格、运行中切换会话。
- Gateway：settlement crash、named profile stored session、app-created profile、慢工具超时。
- Profile：scratch prune 在默认、命名及长生命周期 profile 中的重复执行。
- Skills：批量回滚、半成品不可发现、失败任务不得形成高置信技能。

---

## 今日结论

Hermes Agent 今日呈现出 **“高提交吞吐、高问题曝光、高修复覆盖，但关键状态链路仍不稳定”** 的特征。工具容错、后台进程回收、压缩消息语义和 CI 生态方面已有明确进展；然而，**Desktop/Gateway/Profile 的会话状态一致性**仍是最需要集中治理的主题。建议下一阶段优先处理 settlement crash、归档会话复活、重连重复回复、远程 Profile 会话恢复和 app-created Profile admission 五条链路，并尽快为 MCP lazy/shared lifecycle 与技能可信度补充专项修复。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报

**日期：2026-12-05**  
**数据范围：过去 24 小时**  
**仓库：** [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman)

## 1. 今日速览

- 过去 24 小时共更新 **27 个 PR**，其中 **26 个仍待合并、1 个已关闭**；没有 Issue 更新，也没有新版本发布。
- 今日 PR 重点集中在 **Agent 权限与隔离、审批流、工具策略、路径安全、隐私模式、渠道接入和 SaaS 资源限制**，说明项目正在集中加固生产环境中的安全边界与运行稳定性。
- PR 更新量较高，但评论、点赞等社区互动数据均未提供，且唯一已关闭 PR 并非当日新开，因此当前更适合判断为“**工程推进活跃、评审与发布节奏偏慢、社区热度暂不可验证**”。
- 整体项目健康度评估为 **中等偏积极**：安全与稳定性修复覆盖面广，但待合并 PR 积压明显，版本发布和外部用户反馈仍然缺席。

---

## 3. 项目进展

### 今日已合并/关闭的重要 PR

- [PR #3081：add feature file](https://github.com/tinyhumansai/openhuman/pull/3081)  
  **状态：已关闭**  
  这是过去 24 小时内唯一进入关闭状态的 PR。该 PR 创建于 2026-05-31，更新于 2026-12-05；现有数据未说明关闭原因是已合并、被替代还是主动放弃，因此不宜将其计作已落地功能。

### 当日主要待合并进展

#### Agent 安全与权限治理

- [PR #8817：报告安全策略是否实际生效](https://github.com/tinyhumansai/openhuman/pull/8817)  
  将自主性策略、安全模块的启用状态及策略是否真正执行纳入明确反馈，同时准确描述受保护路径、隐私和审批门禁，降低用户误以为提高访问等级即可绕过安全拒绝的可能性。

- [PR #8791：子 Agent 继承父 Agent 的 Shell 沙箱限制](https://github.com/tinyhumansai/openhuman/pull/8791)  
  修复子 Agent 在父级 Shell 已被隔离时仍可绕过隔离执行命令的问题；子 Agent 自身的沙箱模式仍可进一步收紧权限。该改动直接强化多层 Agent 场景下的权限继承。

- [PR #8813：所有执行路径应用已保存的工具禁用列表](https://github.com/tinyhumansai/openhuman/pull/8813)  
  将用户保存的工具 denylist 统一应用到自有会话、委派和托管运行、`spawn_subagent`、Flow Agent 节点、升级回合及 MCP 子 Agent 调用，减少不同调用路径间策略不一致的问题。

- [PR #8747：仅通过规则层执行 `disallowed_tools`](https://github.com/tinyhumansai/openhuman/pull/8747)  
  尝试将工具禁用策略集中到 `ToolRuleSet` 规则层，减少重复过滤。不过该 PR 仍为 Draft，并明确需要维护者对一种行为变化作出选择，说明工具策略语义尚未完全定型。

- [PR #8817](https://github.com/tinyhumansai/openhuman/pull/8817)、[PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791)、[PR #8813](https://github.com/tinyhumansai/openhuman/pull/8813)与[PR #8747](https://github.com/tinyhumansai/openhuman/pull/8747)共同表明，当前路线是建立**统一、不可绕过的 Agent 权限执行层**。

#### 审批、Flow 与自动化安全

- [PR #8816：类型化回复只处理当前展示的审批](https://github.com/tinyhumansai/openhuman/pull/8816)  
  当同一会话存在多个待审批请求时，“是/否”回复不再误批全部请求，而是引导用户通过对应审批卡操作；只有一个待审批项时维持原有体验。

- [PR #8811：审批与启用操作绑定已审阅的 Flow 版本](https://github.com/tinyhumansai/openhuman/pull/8811)  
  为 Flow 启用和预授权引入可选 `expected_version`，Flow 在审阅后发生变更时返回 `version_conflict`，降低审核对象与实际执行对象不一致的风险。

- [PR #8809：Agent 绑定 Flow 保持自身 Agent 与记忆根目录](https://github.com/tinyhumansai/openhuman/pull/8809)  
  Flow Agent 节点只能引用其所属 Agent，并在保存、校验和运行时重复验证；Flow memory 节点及相关工具也保持在对应记忆根目录中，避免跨 Agent 数据混用。

#### 路径、浏览器与凭据安全

- [PR #8808：下载、导出、索引及 Box Source 路径限制在根目录内](https://github.com/tinyhumansai/openhuman/pull/8808)  
  防止下载目录、导出目标和托管目录索引通过符号链接等方式越出指定根目录，目标是强化目录穿越及链接替换防护。

- [PR #8814：仅在无 Frame 的页面填写 Keychain 密码并脱敏](https://github.com/tinyhumansai/openhuman/pull/8814)  
  禁止在含 iframe 或缺少页面快照时执行 Keychain 占位符填充，并扩大密码在回复和错误文本中的脱敏范围，覆盖 JSON 转义和引号形式。

- [PR #8807：Hooks 与模型接收一致输入](https://github.com/tinyhumansai/openhuman/pull/8807)  
  为 Relay 线程记录增加 `sessionTurn` 标记，避免其被错误导入为历史消息；`subagentStart` Hook 同时获得转发的上下文和 Prompt，使 Hook 能基于完整输入作出允许或拒绝判断。

#### 隐私、渠道与运行时稳定性

- [PR #8806：Local-only 模式覆盖 Embedding 与云端标签](https://github.com/tinyhumansai/openhuman/pull/8806)  
  在 `local_only` 模式下拒绝向远程机器发送文本的 Embedding 提供商；允许本机 Ollama，同时覆盖 Jev 和 Ollama 云端标签。隐私语义从声明进一步落实到运行时拒绝。

- [PR #8805：元宝渠道显式授权并在断开后停止监听](https://github.com/tinyhumansai/openhuman/pull/8805)  
  新连接必须提供所有者用户 ID 或显式选择“允许任何人发送消息”，不再默认开放私信；断开连接后停止监听，避免残留接收。

- [PR #8802：同一账户共享 Hosted Relay Callback Runtime](https://github.com/tinyhumansai/openhuman/pull/8802)  
  同一账户的托管 Relay 回合共享单个 `TinyChannels` Callback Runtime，并通过 turn ID 路由；资源槽位满时等待，而非无限制创建 Runtime。

- [PR #8815：限制 SaaS 每个 Profile 的回合、请求与响应大小](https://github.com/tinyhumansai/openhuman/pull/8815)  
  单 Profile 最多保留 8 个运行或等待中的回合，并限制并发请求及响应大小，超限请求立即提示稍后重试，以降低资源耗尽风险。

- [PR #8812：聊天会话应用保存的工具选择](https://github.com/tinyhumansai/openhuman/pull/8812)  
  Settings → Tools 中关闭的默认工具不再被聊天会话重新启用，并通过 `disabledTools` 区分“从未配置”和“明确全部关闭”。

- [PR #8788：桌面 Shell 在应用生命周期内持有 Core RPC Listener](https://github.com/tinyhumansai/openhuman/pull/8788)  
  避免应用重启期间释放并重新绑定 RPC Socket，改善内嵌服务生命周期与端口接管稳定性。

- [PR #8803：Composio 调用在返回前保持调用方路由](https://github.com/tinyhumansai/openhuman/pull/8803)  
  防止 Connector 重配置与在途调用相互干扰；不同路由的调用会等待旧调用完成，同一路由仍可并行。

- [PR #8810：无 Thread Session 使用独立 ID 并干净启动](https://github.com/tinyhumansai/openhuman/pull/8810)  
  无事件上下文的 Session 不再共享固定的 `standalone` ID，也不会恢复 Agent 最新 Transcript，而是以独立 ID 和空历史启动。

### 推进程度评估

今日工作主要完成了对现有架构的**安全收口和一致性修复**，而非新增大型用户功能。覆盖范围横跨 Agent 子进程、工具调用、审批、Flow、文件系统、浏览器、隐私模式、渠道、SaaS 网关和桌面运行时。

不过，数据仅显示 **1 个 PR 关闭，未明确为合并**，其余 26 个均待处理，因此不能将上述改动直接计为已发布能力。项目已形成明确的加固方向，但落地速度与版本交付速度仍有差距。

---

## 4. 社区热点

### 讨论最活跃的 PR

现有数据未提供有效的评论数或点赞数，且列表中相关字段均为 `undefined`，因此无法严格选出“评论最多”或“反应最多”的条目。

| PR | 主题 | 热度数据 | 关注价值 |
|---|---|---:|---|
| [PR #8817](https://github.com/tinyhumansai/openhuman/pull/8817) | 报告安全策略是否实际生效 | 未提供 | 直接影响用户对权限和自主策略实际效果的理解 |
| [PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791) | 子 Agent 继承父级 Shell Jail | 未提供 | 属于可造成沙箱逃逸的高优先级安全问题 |
| [PR #8813](https://github.com/tinyhumansai/openhuman/pull/8813) | 所有路由应用工具禁用列表 | 未提供 | 体现统一权限策略的核心诉求 |
| [PR #8814](https://github.com/tinyhumansai/openhuman/pull/8814) | Keychain 填充限制与密码脱敏 | 未提供 | 涉及浏览器凭据泄露风险 |
| [PR #8806](https://github.com/tinyhumansai/openhuman/pull/8806) | Local-only 模式约束 Embedding 和云标签 | 未提供 | 回应用户对本地隐私模式的实际可信度诉求 |

### 热点背后的共同诉求

1. **安全策略必须真实生效且不可绕过**  
   用户关注的不再只是设置项是否开启，而是所有 Agent、子 Agent、Hook、MCP、Flow 和托管执行路径是否遵循同一策略。

2. **权限状态必须可解释**  
   [PR #8817](https://github.com/tinyhumansai/openhuman/pull/8817) 表明，项目需要明确告诉用户哪些限制正在执行、哪些操作仍需审批，以及提高权限等级能改变什么、不能改变什么。

3. **隐私模式需要可验证的技术边界**  
   [PR #8806](https://github.com/tinyhumansai/openhuman/pull/8806) 反映出“仅本地”不能只是 UI 标签，而应在 Embedding 和云端标签等数据出口处强制阻断。

4. **复杂工作流应避免误操作和越权**  
   [PR #8816](https://github.com/tinyhumansai/openhuman/pull/8816) 与 [PR #8811](https://github.com/tinyhumansai/openhuman/pull/8811) 分别处理多审批误批和审阅版本漂移，核心诉求是让自动化操作可确认、可追溯。

---

## 5. Bug 与稳定性

### 高严重度

- **子 Agent 绕过父级 Shell Jail**  
  [PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791)  
  已识别潜在沙箱隔离失效，影响多 Agent 委托场景。**已有 Fix PR，待合并。**

- **路径或符号链接导致文件越界写入**  
  [PR #8808](https://github.com/tinyhumansai/openhuman/pull/8808)  
  涉及下载、导出、索引和托管目录，可导致写入超出授权根目录。**已有 Fix PR，待合并。**

- **Keychain 密码可能填入错误页面或在输出中泄露**  
  [PR #8814](https://github.com/tinyhumansai/openhuman/pull/8814)  
  涉及含 Frame 页面、缺少页面快照、回复和错误文本中的密码暴露。**已有 Fix PR，待合并。**

### 中高严重度

- **安全策略存在跨路径绕过**  
  [PR #8813](https://github.com/tinyhumansai/openhuman/pull/8813)  
  已保存的工具禁用列表此前未覆盖所有运行路径。**已有 Fix PR，待合并。**

- **Flow 审批与实际执行版本不一致**  
  [PR #8811](https://github.com/tinyhumansai/openhuman/pull/8811)  
  Flow 被修改后，旧审批可能对应新执行内容。**已有 Fix PR，待合并。**

- **Local-only 模式仍可能调用远程 Embedding 或云端标签**  
  [PR #8806](https://github.com/tinyhumansai/openhuman/pull/8806)  
  属于隐私承诺与真实行为不一致。**已有 Fix PR，待合并。**

- **元宝渠道默认开放私信、断开后仍可能监听**  
  [PR #8805](https://github.com/tinyhumansai/openhuman/pull/8805)  
  同时涉及访问控制和资源生命周期。**已有 Fix PR，待合并。**

### 中等严重度

- **多审批请求可能被一次文本回复误处理**  
  [PR #8816](https://github.com/tinyhumansai/openhuman/pull/8816)  
  **已有 Fix PR，待合并。**

- **SaaS 单 Profile 资源无上限**  
  [PR #8815](https://github.com/tinyhumansai/openhuman/pull/8815)  
  可能造成队列膨胀、并发过高或响应过大。**已有 Fix PR，待合并。**

- **Hook 与模型看到的输入不一致**  
  [PR #8807](https://github.com/tinyhumansai/openhuman/pull/8807)  
  可能导致 Hook 审核依据不完整。**已有 Fix PR，待合并。**

- **Hosted Relay Callback Runtime 资源竞争或耗尽**  
  [PR #8802](https://github.com/tinyhumansai/openhuman/pull/8802)  
  **已有 Fix PR，待合并。**

- **Composio 在途调用与路由重配置竞争**  
  [PR #8803](https://github.com/tinyhumansai/openhuman/pull/8803)  
  **已有 Fix PR，待合并。**

- **无 Thread Session 共享 ID 并恢复错误 Transcript**  
  [PR #8810](https://github.com/tinyhumansai/openhuman/pull/8810)  
  可能造成会话串扰或上下文污染。**已有 Fix PR，待合并。**

- **桌面应用重启期间 RPC 监听器可能失效**  
  [PR #8788](https://github.com/tinyhumansai/openhuman/pull/8788)  
  **已有 Fix PR，待合并。**

- **聊天会话忽略用户保存的工具开关**  
  [PR #8812](https://github.com/tinyhumansai/openhuman/pull/8812)  
  **已有 Fix PR，待合并。**

### 稳定性趋势

今日没有新 Issue，也没有崩溃报告，因此不能判断线上事故数量是否增加。但 PR 中集中出现沙箱、审批、路径、隐私和资源上限修复，表明维护者正在系统性处理生产化风险。

由于这些修复绝大多数尚未合并，当前风险只能视为“**已有明确修复方案，但尚未进入已发布版本**”。

---

## 6. 功能请求与路线图信号

今日没有新 Issue 或明确的功能请求单。以下信号主要来自待合并 PR，可视为近期路线图：

### 高概率进入近期版本

1. **统一安全策略与策略状态可视化**  
   [PR #8817](https://github.com/tinyhumansai/openhuman/pull/8817)  
   预计将安全策略、审批门禁和受保护路径的真实状态反馈给用户。

2. **多层 Agent 的权限继承与统一工具策略**  
   [PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791)、[PR #8813](https://github.com/tinyhumansai/openhuman/pull/8813)、[PR #8747](https://github.com/tinyhumansai/openhuman/pull/8747)  
   方向明确，但[PR #8747](https://github.com/tinyhumansai/openhuman/pull/8747) 尚需维护者决定行为语义，因此整体进入时间存在不确定性。

3. **更严谨的审批与 Flow 版本控制**  
   [PR #8816](https://github.com/tinyhumansai/openhuman/pull/8816)、[PR #8811](https://github.com/tinyhumansai/openhuman/pull/8811)  
   均直接提升自动化系统的可审计性和安全性，适合优先合并。

4. **文件系统和浏览器安全加固**  
   [PR #8808](https://github.com/tinyhumansai/openhuman/pull/8808)、[PR #8814](https://github.com/tinyhumansai/openhuman/pull/8814)  
   属于高价值、低可见度的基础设施修复。

5. **隐私模式强化**  
   [PR #8806](https://github.com/tinyhumansai/openhuman/pull/8806)  
   可能成为本地优先版本的重要卖点。

### 可能作为后续增强的方向

- **SaaS 精细化资源治理**  
  [PR #8815](https://github.com/tinyhumansai/openhuman/pull/8815) 已覆盖回合、并发请求和响应大小，未来可能进一步加入 Profile 级指标、配额提示和可观测性。

- **渠道连接管理增强**  
  [PR #8805](https://github.com/tinyhumansai/openhuman/pull/8805) 为元宝连接增加显式访问策略，后续可能扩展到其他渠道的统一授权模型。

- **Flow Agent 与记忆隔离**  
  [PR #8809](https://github.com/tinyhumansai/openhuman/pull/8809) 显示项目正在强化 Agent 级别的数据边界，后续或增加可视化归属与审计信息。

---

## 7. 用户反馈摘要

今日 Issues 更新数为 **0**，因此没有可提炼的真实用户评论、满意点或不满意反馈。

从 PR 反映的使用痛点间接归纳：

- 用户需要知道安全策略是否真的生效，而不只是看到“已开启”的配置项，参见 [PR #8817](https://github.com/tinyhumansai/openhuman/pull/8817)。
- 子 Agent、委派、托管和 MCP 调用场景下，权限策略曾可能不一致，参见 [PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791)和 [PR #8813](https://github.com/tinyhumansai/openhuman/pull/8813)。
- 多审批会话容易产生误操作，用户需要精确控制每次授权对象，参见 [PR #8816](https://github.com/tinyhumansai/openhuman/pull/8816)。
- Local-only 用户需要可验证的数据不出端保证，参见 [PR #8806](https://github.com/tinyhumansai/openhuman/pull/8806)。
- Settings 中关闭的工具仍出现在聊天 Agent 中，会造成配置与实际行为不一致，参见 [PR #8812](https://github.com/tinyhumansai/openhuman/pull/8812)。

以上属于工程侧反馈信号，不能替代真实 Issue 评论证据。

---

## 8. 待处理积压

### 需优先处理的 PR

- [PR #8747：统一 `disallowed_tools` 规则层](https://github.com/tinyhumansai/openhuman/pull/8747)  
  自 2026-11-16 创建，持续更新至 2026-12-04，已进入最后阶段但仍为 Draft，并明确等待维护者对 Option A/B/C 作出决定。  
  **建议：** 尽快确定策略语义并进入正式评审，避免与[PR #8813](https://github.com/tinyhumansai/openhuman/pull/8813)形成重复或冲突实现。

- [PR #8788：桌面 Shell 持有 Core RPC Listener](https://github.com/tinyhumansai/openhuman/pull/8788)  
  自 2026-12-02 创建，涉及应用生命周期和端口接管。  
  **建议：** 明确与旧进程接管、异常退出恢复及端口冲突的测试覆盖。

- [PR #8791：子 Agent Shell Jail 继承](https://github.com/tinyhumansai/openhuman/pull/8791)  
  自 2026-12-03 创建，属于潜在高优先级安全修复。  
  **建议：** 优先完成安全回归测试并合并。

### 总体积压风险

- 过去 24 小时更新的 27 个 PR 中，**26 个待合并**，待处理比例约 **96.3%**。
- 仅凭单日数据无法判断这些 PR 是否长期积压，但[PR #8747](https://github.com/tinyhumansai/openhuman/pull/8747) 已持续约 19 天，表明至少部分策略型讨论存在合并阻塞。
- 当前同时缺少新版本发布与 Issue 反馈，建议维护者尽快确定：
  1. 本轮安全加固的合并批次；
  2. `disallowed_tools` 的最终语义；
  3. 合并后是否安排集中回归测试；
  4. 下一版本的发布范围与迁移说明。

## 今日结论

OpenHuman 今日呈现出非常明确的 **“生产安全加固”主线**：Agent 权限继承、工具策略、审批一致性、路径隔离、隐私模式、渠道授权和资源限制均在集中修复。工程活跃度高，但社区讨论数据缺失、26 个 PR 待合并、无新版本发布，说明项目当前的主要瓶颈可能不在开发量，而在 **方案决策、评审合并和版本化交付**。最应优先推动的是沙箱继承、路径安全、Keychain 脱敏、Flow 版本绑定及 Local-only 强制执行等高风险修复。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*