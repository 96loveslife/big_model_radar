# OpenClaw 生态日报 2026-11-30

> Issues: 362 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-11-30 07:25 UTC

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

**统计日期：2026-11-30**  
**数据范围：过去 24 小时 GitHub Issues、PR 与 Releases 活动**

---

## 1. 今日速览

OpenClaw 今日保持高强度开发态势：过去 24 小时共更新 **362 条 Issues**、**500 条 PR**，并发布 **1 个预发布版本**。社区主要围绕**更新链路可靠性、Gateway 内存与进程稳定性、Claude CLI/Codex 会话恢复、SQLite 数据安全**展开，需求已经从单纯功能扩展转向生产环境的可恢复性。当前 PR 待合并量达到 **213 条**，Issues 新开或活跃仍有 **210 条**，说明积压和评审压力较高，但大量议题已有复现、测试或关联修复 PR。整体健康度可评价为：**开发活跃、修复响应积极，但更新系统、会话状态和资源生命周期仍处于高风险区。**

---

## 2. 版本发布

### [v2026.12.1-beta.2](https://github.com/openclaw/openclaw/releases)

本次发布包含两项重点改进：

1. **Email Trigger 发件人校验强化**
   - 邮件触发器现在要求经过认证的发件人邮箱与允许列表地址完全匹配。
   - 这可以降低使用伪造邮件头或相似地址触发 Agent 的风险。
   - 涉及自定义邮件触发规则的用户，应确认允许列表使用的是实际认证邮箱，而非仅填写显示名称或别名。

2. **超长工具结果尾部恢复**
   - 当工具输出超过聊天记录可承载长度时，系统不再直接丢弃被截断的末尾内容，而是尝试恢复尾部信息。
   - 对日志分析、长文件读取、批量搜索等场景更重要，可减少“结论恰好位于输出末尾”时的信息缺失。

#### 破坏性变更与迁移注意事项

- Release Notes 未明确列出破坏性变更。
- Email Trigger 属于**行为收紧**：原先可能依赖宽松匹配或仅凭邮件头触发的工作流，需要重新检查允许列表。
- 超长工具输出恢复可能改变截断结果的呈现方式；依赖固定输出长度或解析末尾内容的自动化应重新验证。
- 当前为 **beta 版本**，生产环境升级前建议先验证邮件触发、插件加载和长工具结果链路。

---

## 3. 项目进展

### 3.1 更新与修复链路继续收敛

- [#208802：损坏配置文件提供可执行的恢复路径](https://github.com/openclaw/openclaw/pull/208802)  
  当配置为不完整 JSON5 且无可用备份时，校验命令不再只建议无法修复该输入的 `doctor --fix`，而是提供更可行的恢复路径。

- [#208908：系统服务更新被拒绝时输出安全的手工命令](https://github.com/openclaw/openclaw/pull/208908)  
  面向 root 管理的 npm 包与另一账户运行 Gateway 的场景，保留候选版本拒绝信息中的 `nextAction`，减少更新失败后无路可走的体验。

- [#208911：验证两种 root-owned 系统服务升级路径](https://github.com/openclaw/openclaw/pull/208911)  
  补齐旧版更新器在服务账户不匹配时的 CI 覆盖，降低更新器“知道失败原因但没有验证恢复方案”的风险。

- [#208822：从其他 checkout 更新时使用当前运行版本](https://github.com/openclaw/openclaw/pull/208822)  
  防止更新流程把非运行中的 checkout 误认为正式安装，避免错误判断“已是最新”或替换错误的回滚目标。

- [#208597：Doctor 不再启动被明确禁用的 macOS Gateway](https://github.com/openclaw/openclaw/pull/208597)  
  `doctor --fix` 将区分“服务停止”与“用户主动禁用”，避免修复操作违背运维意图。

- [#208597 所关联的更新设计集中在主设计 Issue：](#204775)
  [#204775：prepared-release 更新路径的状态、所有权与计划](https://github.com/openclaw/openclaw/issues/204775)  
  该 Issue 今日评论量达到 **100**，是全站最活跃议题，说明更新系统仍是当前项目的中心工程。

### 3.2 Gateway 与 Web UI 稳定性、可用性改善

- [#208956：其他 Agent 启动期间保留首条聊天消息](https://github.com/openclaw/openclaw/pull/208956)  
  修复冷启动、多 Agent 场景下首条消息可能因并发启动而被拒绝的问题。

- [#208954：为重启后的聊天准入增加受控 Provider 响应测试](https://github.com/openclaw/openclaw/pull/208954)  
  改善重启测试的稳定性，避免把 Gateway 正常接受新消息误判成重启失败。

- [#208948：折叠聊天活动时保留工具动作](https://github.com/openclaw/openclaw/pull/208948)  
  展开后的 Browser 等工具动作可显示真实动作描述，不再只留下裸工具名称。

- [#208942：分组会话翻页时避免重复扫描全部会话](https://github.com/openclaw/openclaw/pull/208942)  
  在加载约 1,000 个会话时，翻页不再重复读取数千个会话键和分类项，减少浏览器侧开销。

- [#208842：移动端会话搜索结果保持可读](https://github.com/openclaw/openclaw/pull/208842)  
  长标题不再导致结果横向溢出，发送者、时间和匹配内容可在手机宽度内直接阅读。

- [#208945：保留分组 Subagent 名称](https://github.com/openclaw/openclaw/pull/208945)  
  多个长 Subagent 名称同时完成时不再裁掉第二个名称。

- [#208802、#208834、#208880](https://github.com/openclaw/openclaw/pull/208802) 等还覆盖了移动端 Filters 面板遮挡、时区变更后一次性提醒错过窗口等边缘体验问题。

### 3.3 认证、模型与会话能力改进

- [#208917：Claude CLI 账户达到限额后迁移现有会话](https://github.com/openclaw/openclaw/pull/208917)  
  当自动选择的 Anthropic 账户进入限流状态时，将现有长会话迁移到可用账户，解决 [#158144](https://github.com/openclaw/openclaw/issues/158144)。该 PR 涉及认证与会话状态，标记为需要安全审查。

- [#208947：支持 Google AI Ultra 套餐登录](https://github.com/openclaw/openclaw/pull/208947)  
  计划将原先私有 `gemini` 插件的 Ultra 套餐认证整合进 Google Provider，避免重复 Provider、重复模型命名空间及付费套餐回退失败。

- [#208352：新增 Atlara 模型 Provider](https://github.com/openclaw/openclaw/pull/208352)  
  为 GLM、DeepSeek、Kimi、Qwen 等模型提供预配置模型、限制与价格，减少手工配置 OpenAI-compatible Endpoint 的成本；当前仍需进一步验证。

- [#208960：生成 Voice Call Provider 迁移优先级用例](https://github.com/openclaw/openclaw/pull/208960)  
  针对旧配置覆盖新 Provider 设置的 P0 回归补充规范化迁移测试。

- [#208881：Agent Plugins 仅展示实际可加载的 Skills](https://github.com/openclaw/openclaw/pull/208881)  
  修复插件设置页列出 Agent 实际不会加载的嵌套 Skill，避免配置视图与运行时行为不一致。

### 3.4 整体推进判断

今日项目推进并非单一功能扩张，而是围绕几条主线展开：

- **更新器可恢复性**：识别运行版本、失败后的安全手工步骤、Doctor 尊重禁用状态；
- **Gateway 生命周期**：减少误拒首条消息、避免主线程阻塞和 worker 泄漏；
- **会话连续性**：修复 Claude CLI/Codex 的线程、账户和子 Agent 唤醒问题；
- **移动端与控制台体验**：集中修复手机搜索、侧栏、模板加载与工具活动展示；
- **测试工程化**：大量 PR 专门补齐迁移、并发、重启和部分写入的回归测试。

因此，虽然数据中明确列出的“已合并 PR”数量有限，但**待合并的 213 条 PR 中包含大量直接针对生产故障的修复**。若其中高优先级项目顺利合并，OpenClaw 的生产稳定性有望显著改善；当前主要瓶颈是评审吞吐、合并风险控制，以及跨模块修复的一致性。

---

## 4. 社区热点

### 4.1 更新系统成为最热讨论主题

- [#204775：prepared-release 更新路径设计、状态、所有权与计划](https://github.com/openclaw/openclaw/issues/204775)  
  **100 条评论，为今日最热 Issue。**  
  诉求集中于让 Settings 中的 Update 或 `openclaw update` 能在数分钟内安全替换 Gateway 构建，并保留清晰的状态、所有权、回滚和失败恢复机制。大量新 PR 围绕更新器展开，说明社区已把“稳定升级”视为下一阶段核心体验。

- [#181662：npm update 激活阶段让 Gateway 停止约 19 分钟](https://github.com/openclaw/openclaw/issues/181662)  
  **11 条评论。**  
  用户要求缩短升级停机时间，并避免停机时间随版本持续增长。

- [#178359：`doctor --fix --non-interactive` 无输出卡住 15 分钟以上](https://github.com/openclaw/openclaw/issues/178359)  
  **36 条评论。**  
  修复流程缺少进度输出且未进入预期的 Agent DB 修复阶段，反映自动维护工具的可观测性不足。

### 4.2 Claude CLI/Codex 会话连续性是第二热点

- [#190563：暂停的 Codex chat 无法恢复](https://github.com/openclaw/openclaw/issues/190563)  
  **16 条评论，P0、影响会话状态。**  
  Provider review 与原生线程不一致，用户希望恢复已保存会话，而不是被迫开启新会话。

- [#202518：Claude CLI 在长会话中 yield 后不关闭](https://github.com/openclaw/openclaw/issues/202518)  
  **11 条评论，P0。**  
  子 Agent 完成后 live session 已失效，后续轮次却复用死会话，影响长任务稳定性。

- [#158144：Claude CLI 长期绑定已触发周限额的账户](https://github.com/openclaw/openclaw/issues/158144)  
  **8 条评论。**  
  用户希望长会话能自动切换到 `auth.order` 中的下一个可用账户，而不是每轮重复回退；对应修复 PR 为 [#208917](https://github.com/openclaw/openclaw/pull/208917)。

- [#137710：原生 Codex 完成事件未唤醒 `sessions_yield` 父会话](https://github.com/openclaw/openclaw/issues/137710)  
  **9 条评论。**  
  子任务完成被记录但父任务不继续，说明用户对“让出—恢复—继续”的 Agent 编排模型期待很强。

### 4.3 Gateway 资源与进程治理受到高度关注

- [#192547：受限 ARM64 主机 Gateway 启动内存过高](https://github.com/openclaw/openclaw/issues/192547)  
  **30 条评论。**  
  在 1 GiB 外层限制下，Gateway 虽可启动，却可能在首次模型响应前 OOM。

- [#169797：单 CPU 主机内存占用约为旧版本的 2.5 倍](https://github.com/openclaw/openclaw/issues/169797)  
  **11 条评论。**  
  启动速度和首回复速度也显著下降。

- [#166641：`web_fetch` 冷回退在主线程同步加载无关插件](https://github.com/openclaw/openclaw/pull/166641)  
  **12 条评论，已有开放 PR。**  
  用户关注 Gateway liveness，要求插件发现和加载不能阻塞核心事件循环。

- [#165663：Gateway 子进程未可靠清理](https://github.com/openclaw/openclaw/issues/165663)  
  **8 条评论。**  
  高 CPU、RSS 增长、SQLite 锁竞争及 WhatsApp 待投递提示，体现出长期运行实例的运维负担。

### 4.4 Web UI 小修复形成高密度 PR 热点

今日 PR 中大量讨论集中在移动端和可访问性：

- [#208842：移动端会话搜索可读性](https://github.com/openclaw/openclaw/pull/208842)
- [#208834：手机端 Filters 面板覆盖全屏](https://github.com/openclaw/openclaw/pull/208834)
- [#208945：分组 Subagent 名称显示](https://github.com/openclaw/openclaw/pull/208945)
- [#208955：Skill Workshop 文件名溢出](https://github.com/openclaw/openclaw/pull/208955)
- [#202587：模板卡片无需等待图片即可显示](https://github.com/openclaw/openclaw/pull/202587)
- [#208943：侧栏标签视觉语义](https://github.com/openclaw/openclaw/pull/208943)

这些 PR 单项影响较小，但合并频率高，有助于快速改善 Control UI 的生产可用性。

---

## 5. Bug 与稳定性

### P0：严重数据、发布或会话连续性问题

1. **[#207162：运行中的 Gateway 下 SQLite WAL sidecar inode 被替换，导致 B-tree 损坏和 SIGKILL](https://github.com/openclaw/openclaw/issues/207162)**  
   - 现场发生于 Linux ext4，最新稳定版也有报告。
   - 影响：数据库损坏、进程被杀、潜在数据丢失。
   - **Fix PR：未发现明确关联 PR。**
   - 建议：优先审查 WAL 文件生命周期、备份/恢复及原子替换逻辑。

2. **[#190563：Codex Provider review 与 native thread 不匹配，无法恢复暂停会话](https://github.com/openclaw/openclaw/issues/190563)**  
   - **Fix PR：未发现明确关联 PR。**
   - 需要在恢复时重新绑定 thread，或保存统一线程标识。

3. **[#202518：Claude CLI 长会话 yield 后 live session 未关闭](https://github.com/openclaw/openclaw/issues/202518)**  
   - **Fix PR：未发现明确关联 PR。**
   - 影响后续轮次复用失效会话。

4. **[#178441：Telegram owner 对话被 `providerReview` 永久占用](https://github.com/openclaw/openclaw/issues/178441)**  
   - 缺少继续、申诉或恢复操作。
   - **Fix PR：未发现明确关联 PR。**

5. **[#201468：macOS App 启动时凭据恢复提示不具可操作性](https://github.com/openclaw/openclaw/issues/201468)**  
   - **Fix PR：未发现明确关联 PR。**

6. **[#201472：遗留 Gateway lock 缺少 `processNamespace`，阻断 Doctor 与更新回滚](https://github.com/openclaw/openclaw/issues/201472)**  
   - **Fix PR：未发现明确关联 PR。**

7. **[#203065：macOS App 内置 Gateway 服务未替换，凭据恢复循环](https://github.com/openclaw/openclaw/issues/203065)**  
   - **Fix PR：未发现明确关联 PR。**

### P1：高优先级崩溃、升级与状态问题

1. **[#178359：`doctor --fix --non-interactive` 卡住 15 分钟以上](https://github.com/openclaw/openclaw/issues/178359)**  
   - **Fix PR：未发现明确关联 PR。**

2. **[#190307：Gateway 重启后大量 Agent 永久 degraded](https://github.com/openclaw/openclaw/issues/190307)**  
   - 修复提示要求完整执行 `doctor --fix`，但规模较大时可能进一步加重停机。
   - **Fix PR：未发现明确关联 PR。**

3. **[#166641：`web_fetch` 冷回退阻塞 Gateway 主线程](https://github.com/openclaw/openclaw/issues/166641)**  
   - **已有 PR： [#166641](https://github.com/openclaw/openclaw/pull/166641)。**

4. **[#181662：npm 更新期间 Gateway 长时间停止](https://github.com/openclaw/openclaw/issues/181662)**  
   - 相关方向已有 [#208908](https://github.com/openclaw/openclaw/pull/208908)、[#208911](https://github.com/openclaw/openclaw/pull/208911)、[#208822](https://github.com/openclaw/openclaw/pull/208822)，但尚未看到针对该 Issue 的直接合并确认。

5. **[#121558：Cron 隔离运行把 Claude CLI narration 混入正式回复](https://github.com/openclaw/openclaw/issues/121558)**  
   - **Fix PR：未发现明确关联 PR。**

6. **[#192547：受限 ARM64 环境启动后 OOM](https://github.com/openclaw/openclaw/issues/192547)**  
   - **Fix PR：未发现明确关联 PR。**

7. **[#203442：更新激活阶段的 DeepSeek Doctor source 未 prepared](https://github.com/openclaw/openclaw/issues/203442)**  
   - **Fix PR：未发现明确关联 PR。**

8. **[#137710：原生 Codex 完成事件不唤醒 yield 父会话](https://github.com/openclaw/openclaw/issues/137710)**  
   - **Fix PR：未发现明确关联 PR。**

### P2：重要但影响范围相对局部的稳定性问题

- [#160494：Cron 在 session rotation 时被准入拒绝，重试反复失败](https://github.com/openclaw/openclaw/issues/160494)
- [#160719：`sessions.delete` 返回成功却保留无效 `session_windows` 行](https://github.com/openclaw/openclaw/issues/160719)
- [#138528：Stuck-session abort 丢失 `blocked_tool_call` 原因](https://github.com/openclaw/openclaw/issues/138528)
- [#195397：显式 `NO_REPLY` 被 settled-turn fallback 替换](https://github.com/openclaw/openclaw/issues/195397)
- [#153853：本地 Ollama 请求无限挂起](https://github.com/openclaw/openclaw/issues/153853)——已关闭
- [#163107：HEIC 转换失败后每次残留约 250–400 MB RSS](https://github.com/openclaw/openclaw/issues/163107)
- [#155411：Windows 上 Discord runtime inspection 输出 JSON 前延迟数十秒](https://github.com/openclaw/openclaw/issues/155411)
- [#114067：配置包含 `plugins` 时 CLI 根帮助耗时增加约 35 倍](https://github.com/openclaw/openclaw/issues/114067)

### 稳定性判断

- **数据层风险最高**：SQLite WAL inode 替换导致数据库损坏属于生产事故级问题。
- **升级路径风险突出**：更新激活、Doctor、维护锁和 macOS 服务替换之间存在多个耦合故障点。
- **长会话风险突出**：Claude CLI、Codex 与 yield/spawn 组合容易出现“任务完成但父会话不继续”或“旧线程失效”。
- **资源治理不充分**：内存上涨、worker 泄漏、主线程同步插件加载可能共同造成 liveness 下降。

---

## 6. 功能请求与路线图信号

### 6.1 高概率进入近期版本

1. **后台前台任务的可执行 checkpoint 与 bounded yield**  
   [#138990：为前台 WebChat 运行增加强制 checkpoint 和有界 yield](https://github.com/openclaw/openclaw/issues/138990)  
   诉求是在长时间无输出或工具调用过多时，由运行时主动发布状态并干净地让出执行权。  
   **判断：较高概率。** 该能力直接解决长时间任务“看起来卡住”和资源占用问题，与当前 yield/session 稳定性改造一致。

2. **独立控制命令文本与进度文本的流式预算**  
   [#157614：进度流式使用独立 command text 限制](https://github.com/openclaw/openclaw/issues/157614)  
   **判断：中高概率。** 当前配置无法兼顾原始命令可观测性与人类可读状态，属于容易落地的 CLI UX 改进。

3. **Cron 生命周期控制**  
   [#130247：Cron 增加 `--until`、`--max-runs` 及累计运行计数](https://github.com/openclaw/openclaw/issues/130247)  
   **判断：中高概率。** 可降低无限任务和自动化维护成本，产品需求明确。

4. **Agent Plugins 技能列表与真实加载行为一致**  
   [#208881：只列出可加载的 Agent Plugin Skills](https://github.com/openclaw/openclaw/pull/208881)  
   **判断：高概率。** 已有实现型 PR，且属于局部一致性修复。

5. **Google AI Ultra 登录进入正式 Provider**  
   [#208947](https://github.com/openclaw/openclaw/pull/208947)  
   **判断：高概率但需安全审查。** 涉及认证迁移、模型命名空间和错误映射，发布前验证成本较高。

6. **Atlara Provider**  
   [#208352](https://github.com/openclaw/openclaw/pull/208352)  
   **判断：中等。** 需求明确，但依赖变更较大，仍需维护者确认 Provider 支持边界。

### 6.2 可能需要产品决策

- [#184803：Talk agent-consult 调用可关闭或替换语音任务回执](https://github.com/openclaw/openclaw/issues/184803)
- [#170997：Memory FTS 增加 CJK bigram tokenizer](https://github.com/openclaw/openclaw/issues/170997)
- [#124306：执行审批卡识别目标路径是否为挂载点](https://github.com/openclaw/openclaw/issues/124306)
- [#168624：Android Auto 的显式轮次助手消息](https://github.com/openclaw/openclaw/issues/168624)  
  该 Issue 已明确表示暂不实施，并撤回早期计划，纳入近期版本的概率较低。

### 6.3 已关闭或被替代的功能方向

- [#155137：Perplexity Agent API 研究工具](https://github.com/openclaw/openclaw/issues/155137)——已关闭
- [#182463：Workboard 卡片归档和移动 Dashboard Action](https://github.com/openclaw/openclaw/issues/182463)——已关闭
- [#184523：单独诊断 Embedding 权限](https://github.com/openclaw/openclaw/issues/184523)——已关闭

---

## 7. 用户反馈摘要

### 7.1 真实生产场景

- 多 Agent、重度 Cron、长期运行的 Gateway 是问题最集中的使用方式。用户报告了 Agent 重启后持续 degraded、SQLite 锁竞争、CPU/RSS 增长、WhatsApp 待投递异常以及数据库损坏。
- Cron 已成为高频自动化入口，但轮次准入、session rotation、审批中止和运行计数均存在不完整之处。
- 移动端 Control UI 已成为重要使用面，用户集中反馈会话搜索溢出、筛选抽屉遮挡、模板加载延迟、Subagent 名称被裁切和 Skill 文件列表难读。
- Claude CLI/Codex 用户高度依赖长会话和子 Agent 编排；他们期待“暂停后可恢复、子任务完成后自动继续、账户限额后无缝切换”。

### 7.2 主要痛点

1. **缺少可诊断性**  
   `doctor` 可长时间无输出，Cron 中止后不告诉用户原因，损坏配置给出无法执行的修复建议，子 Agent 权限撤销后不记录原因。

2. **状态恢复能力不足**  
   Codex 线程绑定不一致、Claude CLI 会话关闭后仍复用、`providerReview` 没有恢复入口、过期 Gateway lock 阻断维护。

3. **更新体验不安全**  
   更新期间长时间停机；不同 checkout、root-owned 包、macOS App 内置服务、旧 updater 与新 CLI 混用时容易进入不一致状态。

4. **资源泄漏与性能回退**  
   单 CPU 主机内存显著上涨，ARM64 1 GiB 限制下可能 OOM，worker 未清理导致数据库锁竞争，HEIC 失败路径持续增加 RSS。

5. **部分内容在长输出末尾丢失**  
   本次 beta 版开始恢复超大工具结果尾部，正面回应了用户对长日志、搜索结果和关键结论被截断的痛点。

### 7.3 积极信号

- 用户对 Matrix 完成消息竞态问题的反馈较为具体，已有对应问题被关闭：  
  [#191476](https://github.com/openclaw/openclaw/issues/191476)
- MCP loopback 中 Claude CLI 子 Agent 完成轮次缺少工具能力的问题已关闭：  
  [#197810](https://github.com/openclaw/openclaw/pull/197810)
- Telegram Dashboard 命令冲突已关闭：  
  [#142336](https://github.com/openclaw/openclaw/issues/142336)
- Memory Search 远程 embedding 卡顿问题已关闭：  
  [#136405](https://github.com/openclaw/openclaw/issues/136405)
- PR 作者普遍提供复现条件、用户影响、截图或测试说明，说明社区工程质量意识较高。

---

## 8. 待处理积压

### 8.1 长期活跃且尚无明确 Fix PR 的 Issue

1. [#207162：SQLite WAL inode 替换导致 B-tree 损坏](https://github.com/openclaw/openclaw/issues/207162)  
   **P0，数据安全，2026-11-28 创建。** 虽然很新，但严重度最高，应立即指定 owner 和复现环境。

2. [#190563：Codex 暂停会话无法恢复](https://github.com/openclaw/openclaw/issues/190563)  
   **P0，已存在约一个月。** 需要维护者确认 thread 标识的长期兼容方案。

3. [#202518：Claude CLI yield 后复用失效 live session](https://github.com/openclaw/openclaw/issues/202518)  
   **P0，近十天内持续出现。** 与多个 yield 相关问题重复，应统一治理。

4. [#178359：Doctor 自动修复无输出卡住](https://github.com/openclaw/openclaw/issues/178359)  
   **P1，36 条评论。** 需要增加阶段日志、超时和可恢复的 DB 修复入口。

5. [#121558：Cron narration 混入正式消息](https://github.com/openclaw/openclaw/issues/121558)  
   **P1，已存在三个多月。** 长期高频影响消息质量。

6. [#160494：Cron session rotation 后反复准入失败](https://github.com/openclaw/openclaw/issues/160494)  
   **P2，长期存在且带 stale 标记。** 需要确定等待窗口和重试策略，而不是直接拒绝。

7. [#160719：删除会话后残留 `session_windows` 行](https://github.com/openclaw/openclaw/issues/160719)  
   **P2，长期存在。** 可能造成无法回收的会话状态。

8. [#138528：中止运行丢失阻塞工具原因](https://github.com/openclaw/openclaw/issues/138528)  
   **P2，长期存在。** 虽标为 fix-shape-clear，但需要实际 PR 落地。

9. [#124306：审批卡不识别 mount point](https://github.com/openclaw/openclaw/issues/124306)  
   **P2，安全语义问题。** 即使不是直接代码注入，也会显著影响人工审批判断。

10. [#130247：Cron 无结束条件与累计计数](https://github.com/openclaw/openclaw/issues/130247)  
    **P3，功能成熟度问题。** 适合纳入近期调度器增强。

### 8.2 需要维护者尽快评审的 PR

1. [#208917：Claude CLI 限流账户迁移](https://github.com/openclaw/openclaw/pull/208917)  
   涉及认证与 session state，需要安全审查和真实多账户验证。

2. [#208947：Google AI Ultra 登录](https://github.com/openclaw/openclaw/pull/208947)  
   XL 规模并涉及认证迁移，应重点检查重复 Provider、刷新令牌编码和回退行为。

3. [#208352：Atlara Provider](https://github.com/openclaw/openclaw/pull/208352)  
   依赖变更较大，需确认模型列表、价格与限制不会造成长期维护负担。

4. [#208956：冷启动多 Agent 保留首条聊天](https://github.com/openclaw/openclaw/pull/208956)  
   标记潜在消息丢失，需真实并发 Gateway 测试。

5. [#208908、#208911](https://github.com/openclaw/openclaw/pull/208908)  
   更新失败恢复相关 PR 已到等待作者或维护者评审阶段，应与 [#204775](https://github.com/openclaw/openclaw/issues/204775) 的统一设计对齐。

6. [#208881](https://github.com/openclaw/openclaw/pull/208881)  
   已标记等待作者，范围较小，可快速合并以减少插件配置与运行时不一致。

### 8.3 积压健康度提示

- 今日 PR 更新 **500 条**，其中待合并 **213 条**，合并或关闭 **287 条**；从吞吐看项目具备较强清理能力。
- 但仍有大量 Issue 同时带有 `clawsweeper:no-new-fix-pr`、`needs-maintainer-review` 或 `needs-product-decision` 标签，说明“问题已被识别”与“拥有明确修复方案”之间仍有明显差距。
- 对 P0/P1 问题，建议维护者以 **状态 owner、复现用例、目标版本、关联 PR** 四项信息重新整理，避免长期依赖评论串维持上下文。

---

## 综合结论

OpenClaw 今日呈现出**高活跃、高并发、高风险并存**的状态。开发主线已经明显从“增加渠道和 Provider”转向“让更新、会话、调度和资源管理在真实长期运行环境中可靠工作”。最新 beta 版对邮件触发安全和长工具结果截断的改进方向正确；大量 Web UI 和回归测试 PR 也表明项目工程流程正在成熟。

当前最值得关注的不是功能数量，而是三个结果性指标：

1. **更新能否在不长时间停机、不错判运行版本的情况下完成；**
2. **Claude CLI/Codex 的长会话能否可靠恢复和继续；**
3. **Gateway 与 SQLite 在高并发、多 Agent、长期运行下能否保持内存稳定、数据完整和无锁竞争。**

若上述 P0/P1 问题得到快速修复，OpenClaw 的整体生产健康度将明显提升；否则，新版本发布速度越快，更新链路和会话状态问题的累积风险也会越高。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析报告

**分析日期：2026-11-30**  
**数据口径：过去 24 小时 GitHub Issues、PR 与 Releases**

---

## 1. 生态全景

个人 AI 助手与自主智能体开源生态正从“模型与渠道接入竞赛”转向**长期运行可靠性、状态恢复、更新安全、工具治理和上下文成本治理**。OpenClaw、QwenPaw、Hermes Agent 同时出现大量更新器、会话连续性、Cron/Worker、Gateway 生命周期与资源泄漏问题，说明竞争焦点已由功能数量转向生产环境的可恢复性。

生态另一条明显主线是**控制台与多智能体工作台化**：NanoBot、PicoClaw、QwenPaw 均在推进多项目、多会话、并发 Agent、MCP 与多 Provider 管理。同时，MCP 工具 schema 膨胀、延迟工具调度、工具名称冲突等问题开始成为生态级瓶颈。

整体呈现“**上游创新活跃、生产成熟度分化**”的格局：OpenClaw、Hermes Agent 规模最大、吞吐最高；LobsterAI 处于渠道恢复和发布收口；NanoBot、QwenPaw 高密度修复但发布转化偏慢；PicoClaw 需求转化不足；IronClaw、OpenHuman 当日无可见活动。

---

## 2. 各项目活跃度对比

| 项目 | 今日 Issues | 今日 PR | Release | 活跃度与健康度 |
|---|---:|---:|---|---|
| **OpenClaw** | 362 | 500 | 1 个预发布版 `v2026.12.1-beta.2` | **极高**。开发吞吐领先，但仍有 213 条待合并 PR、210 条活跃 Issue；健康度约 **7.5/10**，风险集中在更新器、会话状态、SQLite 与 Gateway 资源治理 |
| **Hermes Agent** | 50 | 50 | 2 个 `v0.23.5 canary` | **高**。修复吞吐高，Cron/升级链路收敛明显；仍有 Docker 权限、Python 兼容和多 Profile 隔离风险，健康度约 **7/10** |
| **QwenPaw** | 29 | 35 | 无；2.0.8 发布 PR 待合并 | **高**。Console、Windows、渠道和 Agent 循环问题密集；多数修复仍在待审，工具治理绕过是突出风险，健康度约 **6.5/10** |
| **NanoBot** | 7 | 10 | 无 | **中高**。安全、SDK、WebUI、附件处理并进；MCP schema 成本、长期冲突 PR 和安全修复落地不明，健康度约 **7/10** |
| **LobsterAI** | 1 | 8 | 无；正在向 `release/2026.11.30` 同步 | **中高**。代码推进明显，呈发布前收口状态；社区反馈冷、正式发布状态不明，健康度约 **7/10** |
| **PicoClaw** | 2 | 4 | 无 | **中等偏高**。无待合并 PR，批量修复和多智能体探索并行；Issue 响应及需求转化偏弱，健康度约 **6.5/10** |
| **IronClaw** | 0 | 0 | 无 | **低/静默**。24 小时无可见活动，无法判断其开发是否停滞或数据覆盖不足 |
| **OpenHuman** | 0 | 0 | 无 | **低/静默**。24 小时无可见活动，社区与技术信号不足 |

### 关键对比

- **吞吐领先者**：OpenClaw 的 Issues 和 PR 数量远超其他项目，约为 Hermes Agent 的 7–10 倍。
- **发布最活跃**：Hermes Agent 一天发布两个 canary；OpenClaw 发布一个 beta。其余项目没有正式 Release。
- **高密度修复型**：QwenPaw、NanoBot 的单日 Issue/PR 数较少，但涉及层级广，涵盖安全、运行时、UI、工具链和 SDK。
- **发布收口型**：LobsterAI 的 8 条 PR 大量围绕 DSH 迁移恢复和 `release/2026.11.30` 同步。
- **静默型**：IronClaw、OpenHuman 需要结合更长周期数据判断，不能仅凭单日零活动判定项目失速。

---

## 3. OpenClaw 在生态中的定位

### 3.1 生态角色

OpenClaw 是当前样本中最接近**全渠道个人 Agent 运行平台**的项目：

- 覆盖多渠道、Provider、插件、MCP、Cron、移动端控制台；
- 同时具备完整 Gateway、Doctor、Updater、Skill、Subagent 和会话状态体系；
- 今日产出 862 条 Issue/PR 更新，社区规模明显领先。

因此，它既是当前开源个人 Agent 生态的**核心参照项目**，也是其他项目在能力边界、渠道集成、插件生态和运维体验上的重要比较对象。

### 3.2 优势

1. **社区与维护吞吐规模显著领先**  
   362 条 Issue、500 条 PR 的单日吞吐，表明其拥有较强的自动化采集、社区驱动和复杂模块并行开发能力。

2. **功能面最完整**  
   已覆盖多 Provider、MCP、Skills、Cron、Gateway、移动端控制台、Subagent、会话恢复和更新器等完整链路。

3. **生产稳定性意识较强**  
   今日修复并非只增加 UI，而是系统处理更新失败路径、版本识别、Doctor 行为、会话恢复、并发首消息和资源生命周期。

4. **生态扩展能力强**  
   Google AI Ultra、Atlara、MCP、Agent Plugins 等新入口不断出现，第三方扩展空间较大。

### 3.3 技术路线差异

| 项目 | 核心路线 |
|---|---|
| **OpenClaw** | 全渠道 Gateway 平台型，强调插件、MCP、长会话、移动端控制台和复杂本地基础设施 |
| **Hermes Agent** | 自托管自治任务型，强调 Cron、Kanban、Docker、Windows Desktop、插件目录和 Provider 编排 |
| **QwenPaw** | Console/企业应用型，强调前端工作台、工具治理、MCP 生态、Windows 与企业扩展 |
| **NanoBot** | 轻量 SDK + WebUI 型，强调执行路径收敛、附件处理和 MCP 成本控制 |
| **LobsterAI** | 桌面与 IM 渠道型，强调 DSH 迁移后的多平台消息、文件传输和工作区交付 |
| **PicoClaw** | 轻量本地/边缘 Agent 型，强调语音助手、本地设备、OpenAI-compatible Provider 与多智能体探索 |

### 3.4 社区规模对比

- OpenClaw 今日 Issue/PR 总量断层领先，是样本中的**绝对头部**。
- Hermes Agent 和 QwenPaw 构成第二梯队，分别偏自治任务和企业/Console 工作台。
- NanoBot、LobsterAI 属于中等吞吐、功能聚焦型项目。
- PicoClaw 的社区规模明显更小；IronClaw、OpenHuman 暂无当日数据。

需要注意：这里比较的是**公开 GitHub 活动量**，不完全等同于真实用户规模，但可以较好反映当前开源开发热度。

---

## 4. 共同关注的技术方向

### 4.1 更新与安装生命周期可靠性

涉及：**OpenClaw、Hermes Agent、QwenPaw、LobsterAI**

- OpenClaw：更新失败后的手工恢复、运行 checkout 识别、root-owned 服务、Doctor 修复路径。
- Hermes Agent：更新依赖失败后 Gateway 停止却返回成功；Cron Worker 解释器与依赖环境不一致。
- QwenPaw：2.0.8 发布 PR 仍待回归和合入。
- LobsterAI：多个修复正在同步到 `release/2026.11.30`，但尚无正式 Release。

**共同诉求**：升级失败必须可见、可恢复、不能静默停机；发布状态必须可验证。

### 4.2 长会话连续性与恢复

涉及：**OpenClaw、QwenPaw、Hermes Agent、LobsterAI**

- OpenClaw：Codex thread 不一致、Claude CLI 限流迁移、yield 后复用失效会话。
- QwenPaw：聊天记录不可见、长会话流式渲染冻结、Chat API 内存过高。
- Hermes Agent：Desktop 跨 Backend 会话泄漏。
- LobsterAI：统一上下文窗口计算并改善溢出压缩恢复。

**共同诉求**：会话不是一次性文本流，而是需要可恢复、可追踪、可迁移的长期状态。

### 4.3 MCP 工具规模化治理

涉及：**NanoBot、PicoClaw、QwenPaw、OpenClaw**

- NanoBot：大型 MCP schema 持续消耗上下文，提出工具定义预算和动态暴露。
- PicoClaw：deferred MCP 工具能生成正确名称却无法执行。
- QwenPaw：MCP Driver `display_name` 命名空间碰撞可能静默覆盖工具。
- OpenClaw：插件/Skill 实际可加载性与 UI 展示不一致，Provider/模型命名空间也需要治理。

**共同诉求**：MCP 需要从“能接入”升级到“可发现、可预算、可隔离、可可靠调度”。

### 4.4 工具权限、安全执行与审批

涉及：**NanoBot、QwenPaw、Hermes Agent、PicoClaw、OpenClaw**

- NanoBot：Full Access 模式下 `denyPatterns` 是否仍然生效受到质疑。
- QwenPaw：批处理、MCP、子代理和文件工具可能绕过审批；规则只匹配文本而非实际执行对象。
- Hermes Agent：只读 MCP 暴露给 `execute_code` 尚需安全决策，命令守卫也出现误判。
- PicoClaw：安全相关修复集中在凭据加密和 Gateway 批量收口。
- OpenClaw：Email Trigger 发件人严格校验体现安全行为收紧。

**共同诉求**：规则必须绑定最终命令、规范化路径、真实 URL 和实际工具调用，而不是只检查模型输出字符串。

### 4.5 Cron、后台任务与无人值守执行

涉及：**OpenClaw、QwenPaw、Hermes Agent、NanoBot**

- OpenClaw：Cron narration 混入正式回复、session rotation 后准入失败、缺少结束条件。
- QwenPaw：Cron API 返回 500。
- Hermes Agent：Cron Worker 缺少依赖、Webhook 丢失上下文、Kanban 并发限制不一致。
- NanoBot：图片处理和工具 schema 都需要运行预算。

**共同诉求**：后台任务必须有明确运行环境、超时、并发上限、重试语义、结束条件和可观察状态。

### 4.6 多平台渠道、文件与移动端体验

涉及：**OpenClaw、LobsterAI、PicoClaw、QwenPaw**

- LobsterAI 恢复 QQ、企业微信、飞书、钉钉、Telegram、Discord 等文件发送和接收。
- OpenClaw 集中修复移动端搜索、Filters、Subagent 名称和工具活动展示。
- PicoClaw 的真实场景是 Android 语音助手控制电视。
- QwenPaw 集中处理 Windows、Markdown、键盘操作和附件路径。

**共同诉求**：个人 Agent 的真实入口正在转向移动 IM、桌面端和语音，文件交付与渠道可靠性成为核心体验。

### 4.7 资源治理与长期运行

涉及：**OpenClaw、Hermes Agent、QwenPaw、NanoBot**

- OpenClaw：ARM64 1 GiB OOM、worker 泄漏、SQLite 锁竞争。
- Hermes Agent：模型切换阻塞事件循环 81 秒、归档目录无法回收。
- QwenPaw：Chat API 无分页导致浏览器内存超过 1GB。
- NanoBot：图片转换造成 CPU 与 RSS 成本。

**共同诉求**：Agent UI、子进程、插件和附件处理都必须进入统一的内存、CPU、线程与生命周期预算。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | QwenPaw | NanoBot | LobsterAI | PicoClaw |
|---|---|---|---|---|---|---|
| **核心定位** | 全渠道 Agent 平台 | 自治任务与桌面助手 | 企业化 Console/工作台 | 轻量 SDK 与 WebUI | 桌面 IM 与工作区助手 | 本地/边缘轻量 Agent |
| **目标用户** | 多渠道重度个人用户、插件生态用户 | 运维者、任务自动化用户、Desktop 用户 | 企业开发者、插件与多项目用户 | Python 开发者、MCP/轻量工具用户 | 国内 IM 重度用户 | 语音助手、边缘设备用户 |
| **主要优势** | 功能完整度、社区规模、扩展性 | Cron/Kanban、自托管与 Windows 分发 | Console 体验、插件 API、企业扩展方向 | 简洁、SDK 一致性、附件可靠性 | 多平台 IM、文件收发、迁移恢复 | 低门槛、本地化、Provider 灵活 |
| **主要短板** | 更新器/会话/SQLite 复杂度高 | 安装升级、Docker、Profile 隔离 | 合并慢、工具治理与 Windows 回归 | MCP schema 成本、长期提案悬置 | 社区与发布透明度不足 | 需求转化、Issue 响应弱 |
| **架构重点** | Gateway + Provider + Plugin + Session + Mobile UI | Worker + Scheduler + Kanban + Plugin + Desktop | Console + Agent Loop + Governance + Plugin API | SDK Runner + ToolRegistry + WebUI | Electron + IM Channel + Workspace | Provider + MCP + Multi-Agent |
| **竞争壁垒** | 生态与全功能 | 自治任务和安装分发 | 工作台与企业治理 | 低成本、轻量可嵌入 | 国内渠道与桌面工作区 | 边缘场景和轻量部署 |

### 定位判断

- **最接近通用 Agent OS**：OpenClaw。
- **最强自治任务属性**：Hermes Agent。
- **最接近企业控制台**：QwenPaw。
- **最适合作为嵌入式 Python Agent 框架**：NanoBot。
- **最强国内 IM 场景**：LobsterAI。
- **最适合低成本本地/语音设备**：PicoClaw。

---

## 6. 社区热度与成熟度

### 6.1 快速迭代阶段

**OpenClaw、Hermes Agent、QwenPaw**

- OpenClaw：日吞吐断层领先，新 Provider、工具、UI 和更新机制并行。
- Hermes Agent：canary 高频发布，Cron、插件、Windows 分发和并发治理同时推进。
- QwenPaw：Console、企业扩展、插件主题、Base Path、2.0.8 发布候选密集出现。

共同特征是**功能面扩张快，但稳定版本节奏受回归、评审和模块耦合制约**。

### 6.2 质量巩固阶段

**NanoBot、LobsterAI**

- NanoBot 开始收敛 SDK 执行路径、补系统证书支持、修复附件语义和安全边界，说明其从功能扩张转向运行时正确性。
- LobsterAI 集中恢复迁移后能力、补齐文件与上下文链路，并同步发布分支，呈现明显的质量收口特征。

### 6.3 需求探索与稳定化并存阶段

**PicoClaw**

- 多智能体、共享上下文和路由方向已出现，但核心 PR 仍为 WIP/关闭状态。
- deferred MCP、LLMTR Provider 等需求清晰，却尚未进入实现。
- 当前更像“技术方向探索期”，尚未形成高吞吐交付节奏。

### 6.4 社区静默阶段

**IronClaw、OpenHuman**

当日无 Issue、PR 或 Release 更新，单日数据不足以判断：

- 是维护节奏较慢；
- 数据抓取覆盖不足；
- 还是项目暂时缺乏公开协作活动。

不宜据此直接判断项目失败。

---

## 7. 值得关注的趋势信号

### 7.1 “长会话”正成为 Agent 的核心数据结构

传统聊天应用以消息列表为中心，而自主 Agent 已逐渐把重心转向：

- thread / live session 标识；
- checkpoint 与 bounded yield；
- 上下文压缩；
- 账户和 Provider 迁移；
- 子 Agent 完成后的父会话唤醒；
- 会话跨 Backend、Profile 的归属一致性。

**开发者启示**：不要只实现 `messages[]`。需要把 session identity、execution state、resume token、context budget 和 compaction boundary 设计成一等对象。

### 7.2 更新器正在成为独立核心子系统

多个项目同时暴露更新失败、锁文件权限、checkout 识别、服务替换和回滚问题，说明 Agent 更新远比普通 CLI 更复杂：

- 需要替换代码；
- 还要重启 Gateway；
- 保持后台任务连续；
- 处理权限不同的服务；
- 支持回滚；
- 提供明确状态与诊断信息。

**开发者启示**：更新能力应从“下载并替换二进制”升级为事务式生命周期管理。

### 7.3 MCP 的下一阶段是“上下文操作系统”

连接器数量已经不是主要矛盾，真正的瓶颈转为：

- schema token 预算；
- 工具按需暴露；
- 服务懒加载；
- 名称空间隔离；
- 延迟工具精确调度；
- 工具选择与调用审计。

**开发者启示**：MCP 客户端需要类似数据库索引、权限层和缓存系统的设计，而不应只是把 JSON Schema 全量塞进 Prompt。

### 7.4 工具安全必须从文本匹配转向执行点控制

QwenPaw 的治理绕过与 OpenClaw、NanoBot 的策略边界问题共同表明：

- 字符串黑名单可轻易被编码、引号、路径表达方式绕过；
- Full Access 不应天然绕过用户规则；
- MCP、批处理和子代理必须继承同一权限模型；
- 检查对象应解析为最终命令、真实路径和 URL。

**开发者启示**：审批、策略和沙箱应在统一执行入口生效，而不是分散在 Prompt、工具描述或模型输出层。

### 7.5 UI 竞争正从“聊天界面”转向“Agent 运行控制台”

NanoBot 的 Mission Control、QwenPaw 的 Console、LobsterAI 的 telemetry、OpenClaw 的移动端修复，都指向同一方向：

- 展示 Agent、工作区、运行状态和性能；
- 管理并发任务及子 Agent；
- 定位长会话和上下文状态；
- 支持多项目、多渠道、多 Profile。

**开发者启示**：UI 的核心对象正在从 conversation 扩展为 session、task、workspace、provider、tool call 和 live telemetry。

### 7.6 渠道竞争转向“文件与工作区闭环”

LobsterAI 恢复多平台原生文件发送，OpenClaw 强化长工具结果尾部，NanoBot 修复多附件语义，表明竞争焦点已从“能否回复文字”转向：

- 能否接收文件；
- 能否理解文件在指令中的角色；
- 能否生成产物；
- 能否可靠回传产物；
- 失败是否可诊断。

**开发者启示**：文件路径、附件对象、自然语言引用和平台发送能力应采用统一协议。

### 7.7 安全与账号信任将成为采用率瓶颈

LobsterAI 的 DSH 封号疑问、QwenPaw 的治理绕过、Hermes Agent 的 Profile 隔离风险都表明，用户对 Agent 的信任不再只建立在模型回答质量上，还包括：

- 平台账号是否安全；
- 权限规则是否真的生效；
- 数据是否被错误 Profile 或 Backend 访问；
- 更新失败是否会静默中断。

**开发者启示**：安全边界必须成为可解释、可测试、可审计的产品能力，而不是仅在文档中声明。

---

## 决策建议

### 对技术决策者

1. **通用个人 Agent 平台**：优先评估 OpenClaw，但必须将其更新器、SQLite、Gateway 资源治理纳入上线门槛。
2. **无人值守自治任务**：重点评估 Hermes Agent，同时要求其在 Docker、多 Profile、Python 版本矩阵上通过验收。
3. **企业 Console 与插件平台**：重点评估 QwenPaw，但应等待工具治理 P0 问题形成主线修复。
4. **轻量嵌入和自研 Agent 框架**：NanoBot 的 SDK/执行流分层值得借鉴，可吸收其直接/流式执行统一与附件语义设计。
5. **国内 IM 场景**：LobsterAI 具备明显渠道优势，但发布说明和账号风险沟通仍需补齐。

### 对 Agent 开发者

近期最值得直接借鉴的工程模式：

- 统一执行入口，落实权限、审批和审计；
- 为工具 schema 建立预算、懒加载和命名空间隔离；
- 将 session、checkpoint、compaction 和 resume 设计成统一状态机；
- 为更新、Worker、Gateway 建立可恢复事务；
- 把性能指标、日志、进度和失败原因作为一等用户界面；
- 对长期运行场景建立内存、进程、文件句柄和数据库锁基线。

**综合判断**：该生态正在快速进入“生产工程深化期”。真正的竞争壁垒不再是接入了多少模型和渠道，而是能否让 Agent **持续、安全、可恢复地完成任务**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**统计日期：2026-11-30**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**  
**仓库：** [HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

## 1. 今日速览

过去 24 小时共更新 **7 条 Issues**（其中新开或活跃 5 条、关闭 2 条）和 **10 条 PR**（待合并 4 条、已合并或关闭 6 条），开发与讨论热度较高。  
今日工作主要围绕 **WebUI 交互与视觉重构、附件引用修复、命令执行安全策略、系统证书校验和 SDK 执行流统一** 展开；其中 6 条 PR 已结束，但数据未提供具体合并时间，因此只能确认“已合并或关闭”，不能全部认定为已合入主干。  
新增功能诉求集中于 **大型 MCP 工具集的上下文成本、MCP 服务懒加载、内联图片处理性能与可配置性**，说明扩展性和运行成本已成为下一阶段重点。  
整体活跃度评估：**高**。24 小时内有 7 条 Issue、10 条 PR 更新，且同时存在安全修复、架构重构和多条高优先级增强需求；不过多数核心 PR 仍在待审或存在冲突状态，发布节奏目前偏稳定，**今日无新版本发布**。

---

## 3. 项目进展

> 今日没有 Release，因此本节集中梳理已结束的重要 PR。鉴于数据仅标注“已合并/关闭”，以下按已结束处理，不将关闭 PR 自动等同于已经合入。

### 3.1 修复粘贴附件时丢失文本位置

- PR：[#6832 fix(chat): preserve inline references to pasted attachments](https://github.com/HKUDS/nanobot/pull/6832)
- 对应 Issue：[#6827 WebUI/TUI: pasted file paths lose their position in the message when converted to attachments](https://github.com/HKUDS/nanobot/issues/6827)
- 主要变化：
  - 将粘贴的文件路径转换为附件时，保留文件名在原始语句中的位置。
  - 支持多个附件同名的情况，减少引用匹配歧义。
  - 修复类似“Keep A.png unchanged; edit only B.png”被错误处理为“Keep unchanged; edit only”的信息丢失问题。
- 项目价值：直接改善多文件编辑、图片处理等 Agent 工作流的上下文准确性，是一项具有明确实用价值的稳定性修复。

### 3.2 强化执行命令的用户 deny pattern 限制

- PR：[#5653 feat(exec): enforce user deny patterns in full access with case-insensitive matching](https://github.com/HKUDS/nanobot/pull/5653)
- 主要变化：
  - 在 Full Access 模式下也执行用户配置的 `tools.exec.denyPatterns`。
  - 匹配改为大小写不敏感，降低绕过限制的可能性。
  - 同时覆盖测试与安全语义。
- 项目价值：收紧执行工具的安全边界，避免“完全访问模式”意外绕过用户主动配置的命令禁用规则。
- 注意：PR 状态为 **CLOSED**，且标题含 `conflict`；其成果是否进入最终主干需要结合提交记录确认。

### 3.3 注入系统信任证书以强化 SSL 校验

- PR：[#6488 fix(security): inject truststore for system SSL certificate verification](https://github.com/HKUDS/nanobot/pull/6488)
- 主要变化：
  - 引入 `truststore`，并在启动阶段注入 Python SSL 环境。
  - 让 `httpx` 和 Python 标准 SSL 连接能够使用系统证书库完成服务端证书验证。
- 项目价值：改善企业内网、代理和私有 CA 环境下的 HTTPS 兼容性，同时保持证书验证能力。
- 注意：该 PR 仍为 **OPEN**，尚待维护者审查与合并。

### 3.4 统一 SDK 直接执行与流式执行路径

- PR：[#6789 refactor(sdk): unify direct and streamed execution](https://github.com/HKUDS/nanobot/pull/6789)
- 主要变化：
  - 抽取直接执行与流式执行共享的轮次初始化和执行逻辑。
  - 直接执行模式仍不创建流式队列，保留原有返回语义。
  - 两种模式共享会话锁和模型解析流程。
  - `max_suffix` 的适用范围得到明确限制。
- 项目价值：减少 SDK 两套执行路径的行为漂移，降低后续维护和回归成本。

### 3.5 简化 WebUI 版本信息与更新弹窗

- PR：[#6837 fix(webui): simplify about version rows and update dialogs](https://github.com/HKUDS/nanobot/pull/6837)
- 主要变化：
  - 将版本号和目标版本以内联方式显示。
  - 预览渠道提示移入悬浮提示。
  - 移除硬分隔线和冗余的描边、幽灵按钮，简化更新弹窗。
- 项目价值：改善设置界面的信息密度和一致性，属于 WebUI 体验优化。

### 3.6 改进不可用频道插件的状态展示

- PR：[#5842 fix(channels): show unavailable channel plugins in status](https://github.com/HKUDS/nanobot/pull/5842)
- 主要变化：
  - `channels status` 现在列出所有频道描述符。
  - 新增 `Available` 状态列。
  - 区分“可用”“缺少可选依赖”“运行时配置无效”等状态。
  - CLI 测试覆盖上述三种情况。
- 项目价值：提升部署排障透明度，避免因可选依赖缺失而导致频道在状态输出中完全不可见。

### 3.7 Plan 工具 PR 已关闭

- PR：[#3791 feat(agent): add plan tool for task decomposition and progress tracking](https://github.com/HKUDS/nanobot/pull/3791)
- 该提案为 Agent 增加任务分解、计划更新、进度跟踪及跨轮次持久化能力。
- PR 今日状态变为 **CLOSED**，且此前存在冲突；在没有替代 PR 或重新提交信息的情况下，暂时不能确认该计划工具已进入主线。

### 今日推进程度

今天的变更组合覆盖了：

1. **聊天与附件可靠性**
2. **WebUI 交互与界面重构**
3. **命令执行安全**
4. **TLS 证书兼容性**
5. **SDK 架构收敛**
6. **频道状态可观测性**

整体上，项目不只是处理零散界面问题，而是在同时推进执行安全、上下文管理、SDK 内部一致性和扩展工具生态。不过，部分关键 PR 仍待审或已关闭冲突，成果落地节奏仍需关注。

---

## 4. 社区热点

### 4.1 Issue #5298：大型 MCP 工具集造成上下文成本过高

- Issue：[Proposal: budget model-visible MCP schemas for large tool sets](https://github.com/HKUDS/nanobot/issues/5298)
- 状态：OPEN
- 热度：本日 7 条更新 Issue 中评论最多，共 **3 条评论**
- 核心诉求：
  - 当前 `ToolRegistry.get_definitions()` 会把内置工具定义与全部 MCP 工具 schema 一并传给模型。
  - MCP 工具数量增大后，schema 会持续占用上下文窗口并增加成本、延迟。
  - 社区希望建立面向模型可见工具定义的预算机制，或按需筛选、分层暴露工具。
- 背后诉求：MCP 正在成为 NanoBot 扩展生态的重要入口，但“大工具目录”可能抵消 Agent 的效率优势。
- 判断：这是目前最值得进入路线图讨论的扩展性问题之一，可能与 MCP 懒加载需求形成配套方案。

### 4.2 PR #6761：WebUI 会话管理整体重构

- PR：[feat(webui): redesign session management with Mission Control, Live Pulse bar, and Active Drawer](https://github.com/HKUDS/nanobot/pull/6761)
- 状态：OPEN
- 热度：该 PR 自 11 月 23 日创建并持续更新至今日，是 WebUI 方向最显著的长期提案之一。
- 主要方向：
  - 以 Mission Control、Live Pulse bar 和 Active Drawer 重新设计会话管理。
  - 替换拥挤的 272px 聊天历史侧栏。
  - 更好地适配多项目、并发 Agent 的运行模式。
- 背后诉求：现有 WebUI 的会话导航难以承载 NanoBot 已经具备的并发、多项目能力，视觉结构需要从“聊天工具”向“Agent 运行控制台”升级。
- 判断：功能价值较高，但属于较大规模前端改造，合并前需要重点关注状态管理、历史会话兼容和并发场景回归。

### 4.3 Issue #6830：文档描述与实际安全检查存在落差

- Issue：[Shell path checks, deny patterns, plugin MCP servers and the SSRF refusal: gaps the docs do not name](https://github.com/HKUDS/nanobot/issues/6830)
- 状态：OPEN
- 热度：**1 条评论**
- 核心诉求：
  - 报告 0.4.2 中 shell 路径检查、用户 deny pattern、插件 MCP 服务和 SSRF 防护之间的能力边界。
  - 认为文档或运行时提示对“检查并非 OS 沙箱”“插件不受沙箱约束”“SSRF 防护不覆盖 shell 命令”等限制描述不足。
- 背后诉求：用户不仅要“是否检查”，还需要准确知道**检查在哪里生效、哪些执行路径会绕过、风险边界是什么**。
- 判断：该 Issue 与 PR #5653 高度相关，可能推动执行工具安全语义和文档同步改进。

### 4.4 Issue #6831：Windows Microsoft Store Python 下 WebUI 无法打开

- Issue：[Windows: WebUI browser handoff opens a missing file when nanobot runs on Microsoft Store Python](https://github.com/HKUDS/nanobot/issues/6831)
- 状态：OPEN
- 热度：**2 条评论**
- 核心诉求：
  - 在 Windows Microsoft Store 版 Python 上执行 `nanobot webui` 时，浏览器打开的是“文件不存在”页面。
  - 临时交接文件已经写入，但浏览器无法访问；程序却仍报告启动成功。
- 背后诉求：安装方式差异不应导致 WebUI 入口失效，且失败状态必须准确反馈。
- 判断：这是明确的 Windows 兼容性和错误处理问题，目前数据中尚未看到对应 fix PR。

---

## 5. Bug 与稳定性

### 严重程度：高

#### 5.1 Full Access 模式可能绕过用户命令禁用规则

- Issue：[#6830](https://github.com/HKUDS/nanobot/issues/6830)
- Fix PR：[#5653](https://github.com/HKUDS/nanobot/pull/5653)
- 风险：
  - 用户配置的 `tools.exec.denyPatterns` 在 Full Access 模式下未始终生效。
  - 大小写差异还可能造成额外绕过面。
- 修复状态：**已有对应 PR，但 PR 已关闭且存在冲突**。
- 建议：维护者确认关闭原因，并明确该问题是否已通过替代 PR 或其他提交解决。

### 严重程度：中高

#### 5.2 Windows Microsoft Store Python 下 WebUI 浏览器交接失败

- Issue：[#6831](https://github.com/HKUDS/nanobot/issues/6831)
- 表现：浏览器显示文件不存在，但进程侧仍报告启动成功。
- 修复状态：**暂无对应 fix PR**。
- 影响：Windows 特定发行版下 WebUI 无法正常进入，故障反馈也不准确。

#### 5.3 SSL 校验与企业系统证书库兼容问题

- Issue/PR：[#6488](https://github.com/HKUDS/nanobot/pull/6488)
- 表现：当前连接链路可能无法正确使用系统证书库，影响企业代理、私有 CA 或定制系统证书环境。
- 修复状态：**已有 PR，仍待合并**。
- 注意：修复必须确保仍启用严格证书验证，而不是通过关闭验证绕过问题。

### 严重程度：中

#### 5.4 粘贴附件转换后丢失原始文本位置

- Issue：[#6827](https://github.com/HKUDS/nanobot/issues/6827)
- Fix PR：[#6832](https://github.com/HKUDS/nanobot/pull/6832)
- 表现：多文件引用被转换为附件后，文件名从原句中消失，影响模型理解用户操作意图。
- 修复状态：**已有对应 PR，今日已关闭**；需确认已合入主干。

#### 5.5 WebUI 上下文压缩提示重复累积

- PR：[#6839 fix(webui): show only the latest context compaction notice](https://github.com/HKUDS/nanobot/pull/6839)
- 表现：重复压缩会留下多个分隔提示，干扰会话历史阅读。
- 修复状态：**已有 fix PR，仍待合并**。
- 修复方向：只展示最新压缩提示，同时保留历史事件对 fork 边界的影响，不改变网关或存储行为。

#### 5.6 不可用频道插件在状态命令中不可见

- PR：[#5842](https://github.com/HKUDS/nanobot/pull/5842)
- 表现：缺少可选依赖或运行时无效时，频道可能完全不出现在 `channels status` 中。
- 修复状态：**已有对应 PR，今日已关闭**；需确认合入结果。

### 严重程度：低至中

#### 5.7 WebUI About 版本区域和更新弹窗层级复杂

- PR：[#6837](https://github.com/HKUDS/nanobot/pull/6837)
- 类型：界面一致性与可读性问题，不是功能性崩溃。
- 修复状态：**已有对应 PR，今日已关闭**。

---

## 6. 功能请求与路线图信号

### 6.1 MCP 工具 schema 预算与分层暴露

- Issue：[#5298](https://github.com/HKUDS/nanobot/issues/5298)
- 诉求：为模型可见 MCP schema 设置预算，避免工具数量增长持续侵蚀上下文。
- 路线图判断：**高概率进入后续规划**。这是直接影响模型成本、延迟和长会话稳定性的架构问题。
- 可能实现方向：
  - 工具描述按优先级或任务相关性动态筛选。
  - 将完整 schema 保留在工具注册表中，仅向模型发送精简定义。
  - 引入 schema token 预算和超限降级策略。
  - 与 MCP 懒加载配合，按会话或任务按需连接。

### 6.2 MCP Server 懒加载

- Issue：[#6834 lazy load mcp server](https://github.com/HKUDS/nanobot/issues/6834)
- 诉求：
  - 启动阶段只暴露已配置的 MCP 服务名称。
  - 首次实际调用时再建立连接。
- 路线图判断：**中高概率进入近期迭代**。需求描述具体，且已有社区互动基础。
- 预期收益：缩短冷启动时间、减少无效连接、降低服务端故障对启动的影响。
- 关联议题：[Issue #5298](https://github.com/HKUDS/nanobot/issues/5298)。

### 6.3 内联图片处理开关、格式选择与缓存

- Issue：[#6833 Provide toggles, format selection, and caching for inline image processing](https://github.com/HKUDS/nanobot/issues/6833)
- 诉求：
  - 为 `providers/images.py` 中的 `_inline_images` 与 `_prepare_copies` 增加用户配置。
  - 支持关闭或选择性启用图片处理。
  - 提供输出格式选择。
  - 增加缓存，避免多轮对话中重复进行本地 CPU 密集型转换。
- 路线图判断：**中等概率纳入性能专项**。用户痛点明确，但优先级可能低于 MCP 扩展和 WebUI 核心体验。
- 潜在关联：附件引用修复 PR [#6832](https://github.com/HKUDS/nanobot/pull/6832) 表明图片与附件处理正在持续获得维护。

### 6.4 WebUI 会话管理重构

- PR：[#6761](https://github.com/HKUDS/nanobot/pull/6761)
- 诉求：从狭义聊天历史侧栏升级为支持多项目、并发 Agent 的任务控制台。
- 路线图判断：**属于高价值但高改造量候选**。是否进入下一版本取决于前端回归覆盖、组件复杂度和维护资源。

### 6.5 Agent Plan 工具

- PR：[#3791](https://github.com/HKUDS/nanobot/pull/3791)
- 诉求：为复杂任务提供分解、进度跟踪、跨轮次持久化以及上下文压缩后的计划恢复。
- 路线图判断：**暂不明确**。PR 已关闭且存在冲突，需等待维护者说明；功能本身与长任务 Agent 场景高度相关。

### 6.6 ShareOpen 市场集成

- Issue：[#6838 Integration: ShareOpen marketplace](https://github.com/HKUDS/nanobot/issues/6838)
- 诉求：通过连接令牌接入 Agent 订阅与收益分成市场。
- 路线图判断：**商业合作提案，优先级暂无法判断**。Issue 已关闭，更可能进入合作评估，而非直接进入产品路线图。

---

## 7. 用户反馈摘要

### 7.1 MCP 扩展带来的不是单纯“工具更多”，而是上下文成本失控

来自 [#5298](https://github.com/HKUDS/nanobot/issues/5298) 的反馈显示，大规模 MCP 工具集合已引起用户对模型输入成本和上下文占用的实际担忧。用户希望 NanoBot 不仅能连接大量工具，还能控制哪些工具真正对模型可见。这是当前最具代表性的“扩展性—成本—可靠性”矛盾。

### 7.2 WebUI 的信息架构难以匹配并发 Agent 使用方式

[#6761](https://github.com/HKUDS/nanobot/pull/6761) 反映出，当前 272px 聊天历史侧栏已经难以适应多项目、多会话和并发 Agent。用户的期待不只是“换皮”，而是获得一个可管理运行状态、定位活跃任务和快速切换上下文的工作台。

### 7.3 安装环境差异会直接阻断 WebUI 使用

[#6831](https://github.com/HKUDS/nanobot/issues/6831) 显示，Microsoft Store 版 Python 与常规 Python 安装在文件交接机制上存在差异。用户不仅需要 WebUI 能启动，还需要系统准确报告“启动失败”，避免浏览器和日志给出相互矛盾的结果。

### 7.4 安全提示必须与真实执行边界一致

[#6830](https://github.com/HKUDS/nanobot/issues/6830) 指出，部分文档和运行时提示没有充分说明 shell、插件 MCP 和 SSRF 防护的实际边界。用户对安全能力的核心要求是：**知道什么会被阻止、什么不会，以及 Full Access 是否会绕过配置**。这也是当前最需要透明化的信任问题。

### 7.5 附件处理必须保持自然语言与文件对象之间的对应关系

[#6827](https://github.com/HKUDS/nanobot/issues/6827) 暴露了多文件工作流中的关键体验问题：仅保留附件本身并不足够，必须保留其在句子中的角色和位置，否则模型无法准确区分“保持不变”和“需要编辑”的文件。PR [#6832](https://github.com/HKUDS/nanobot/pull/6832) 直接回应了这一痛点。

### 7.6 图片处理性能影响多轮对话体验

[#6833](https://github.com/HKUDS/nanobot/issues/6833) 中，用户明确指出本地图片转换和复制会造成 CPU 瓶颈。该反馈表明图片处理已不只是“能不能用”，而是多轮 Agent 对话中的持续成本问题，缓存与按需开关具备现实价值。

---

## 8. 待处理积压

### 8.1 大型 MCP schema 上下文成本议题长期未闭环

- Issue：[#5298](https://github.com/HKUDS/nanobot/issues/5298)
- 自 **2026-08-08** 创建并持续更新，已有 3 条评论，仍为 OPEN。
- 风险：若不建立 schema 预算或动态筛选机制，MCP 生态越成熟，模型上下文成本和工具选择准确率问题越突出。
- 建议：给出明确设计方向，并评估与 [#6834](https://github.com/HKUDS/nanobot/issues/6834) 的懒加载方案协同推进。

### 8.2 WebUI 会话管理重构仍未合并

- PR：[#6761](https://github.com/HKUDS/nanobot/pull/6761)
- 自 **2026-11-23** 创建并持续更新。
- 风险：这是高影响前端架构改造，长期停留于 OPEN 可能阻塞后续 WebUI 功能迭代。
- 建议：尽快完成代码审查，明确兼容旧会话数据、并发状态同步和移动端/窄屏行为。

### 8.3 Agent Plan 工具长期冲突后关闭

- PR：[#3791](https://github.com/HKUDS/nanobot/pull/3791)
- 自 **2026-05-14** 创建，今日结束并存在冲突。
- 风险：复杂任务分解与进度跟踪仍是 Agent 产品的重要能力，关闭后若没有替代方案，相关需求可能长期搁置。
- 建议：维护者说明关闭原因，判断是否重开、拆分提交或由其他实现替代。

### 8.4 系统证书校验修复仍待审

- PR：[#6488](https://github.com/HKUDS/nanobot/pull/6488)
- 自 **2026-10-27** 创建，仍为 OPEN。
- 风险：企业内网、自定义 CA 和代理环境可能持续出现 TLS 连接失败。
- 建议：优先验证 truststore 注入时机、Windows/macOS/Linux 兼容性，以及不会关闭证书验证。

### 8.5 执行 deny pattern 修复关闭后仍需确认最终状态

- PR：[#5653](https://github.com/HKUDS/nanobot/pull/5653)
- 自 **2026-09-04** 创建，今日关闭且存在冲突。
- 关联 Issue：[#6830](https://github.com/HKUDS/nanobot/issues/6830)
- 风险：安全规则是否真正生效不能只依赖 PR 状态，需要确认主线代码和回归测试。
- 建议：给出替代 PR、提交号或明确的“不采纳”结论，避免安全能力边界继续模糊。

---

## 今日结论

NanoBot 今日呈现出 **高活跃、跨功能层推进、工程成熟度继续提升** 的状态：WebUI 正从普通聊天界面向多 Agent 控制台演进，SDK 正在收敛执行路径，附件、频道状态和命令安全等问题也获得集中处理。  
与此同时，MCP 工具规模带来的上下文成本、跨平台 WebUI 兼容性以及若干长期未合并的核心提案，表明项目仍处于快速演进期。下一阶段应重点关注：

1. **MCP 工具可见性与连接加载策略是否形成统一路线图；**
2. **安全修复是否真正进入主干并通过回归测试；**
3. **WebUI 大改动的合并节奏与兼容性；**
4. **长期关闭或冲突 PR 的后续处理说明。**

**综合健康度：良好偏积极。** 今日无版本发布，但开发密度高、需求反馈具体，且安全、稳定性、架构和用户体验均有实质推进。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**日期：2026-11-30**  
**数据范围：过去 24 小时 GitHub Issues、PR 与 Releases 更新**

## 1. 今日速览

- 今日共有 **2 条 Issue 更新、4 条 PR 更新**，且 **4 条 PR 均已关闭或合并，无待合并 PR**。
- 近期开发活动主要集中在 **多智能体协作框架、WebSocket 认证与请求头规范化，以及多项修复集中合并**。
- 社区新增的主要功能诉求是 **支持 LLMTR 作为内置 OpenAI 兼容提供商**，以及 **允许按精确名称调用延迟加载的 MCP 工具**。
- 今日没有新版本发布，公开版本线和用户可感知的功能交付暂无新增。
- 整体活跃度评估：**中等偏高，工程推进较明确，但 Issue 响应与需求转化信号偏弱**。PR 更新量高于 Issue 活跃量，不过核心 PR 已关闭或合并，暂时看不到处于待评审状态的后续改动。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**。

因此今日没有可确认的新版本功能、破坏性变更或迁移事项。用户当前可参考的版本信息仍以现有发布线为准；不过 Issue #3481 的描述提到用户在 **PicoClaw v0.3.1** 上使用语音助手场景，说明 v0.3.1 仍是被用户实际采用的版本。

---

## 3. 项目进展

### 3.1 多智能体协作框架相关 PR 已关闭

- **PR #423：WIP 多智能体协作框架与共享上下文**
  - 链接：https://github.com/sipeed/picoclaw/pull/423
  - 状态：**CLOSED**
  - 主要内容：
    - 引入线程安全的共享上下文池；
    - 提供智能体交接能力；
    - 提供智能体发现工具；
    - 基于 provider protocol 重构、模型回退链与多智能体路由继续扩展。
  - 进展判断：该 PR 标记为 **WIP**，且已关闭，未从数据中看到其已经合并并进入发布线的证据。多智能体方向已有较完整的设计雏形，但当前更接近架构探索或阶段性收口。

### 3.2 WebSocket 认证与 Header 规范化修复已关闭

- **PR #2363：修复 WebSocket 认证并统一 Header 大小写**
  - 链接：https://github.com/sipeed/picoclaw/pull/2363
  - 状态：**CLOSED**
  - 关联 Issue：https://github.com/sipeed/picoclaw/issues/2354
  - 类型：非破坏性 Bug 修复，代码主要由 AI 生成并经人工验证或修改。
  - 进展判断：此次更新直接处理了 WebSocket 认证和请求头命名不一致问题，有望降低连接失败、认证异常以及跨服务兼容问题。由于 PR 已关闭而没有明确的合并标记，是否已经进入正式版本仍需结合仓库分支或发布记录确认。

### 3.3 多个修复 PR 集中合并

- **PR #1555：合并 PR #1390、#1389、#1383、#1381**
  - 链接：https://github.com/sipeed/picoclaw/pull/1555
  - 状态：**CLOSED**
  - 作用：作为修复集合，汇总多个既有 PR，推动零散修复统一回收。

- **PR #1542：合并 PR #1540、#1524、#1523、#1522、#1521**
  - 链接：https://github.com/sipeed/picoclaw/pull/1542
  - 状态：**CLOSED**
  - 涉及方向：
    - `SpawnStatusTool`；
    - Skills 辅助能力；
    - 仓库 Skill 示例；
    - 凭据加密；
    - Passphrase/Gateway 相关修复。
  - 进展判断：批量回收修复有助于减少长期分散 PR 的维护成本，也是今日最明显的工程推进信号之一。不过数据未提供每个子 PR 的具体合并结果，无法确认所有修复均已进入正式版本。

### 3.4 总体推进程度

今日没有新增 Release，无法用版本交付衡量用户侧进展；但从 PR 内容看，项目主要完成了三类推进：

1. **架构能力探索**：多智能体共享上下文与交接；
2. **连接层稳定性**：WebSocket 认证和 Header 兼容性；
3. **修复与安全收口**：凭据加密、Skills、Spawn 状态及 Gateway 等问题集中处理。

整体可评价为：**内部工程整合有进展，但面向用户可验证的版本化交付有限。**

---

## 4. 社区热点

### 4.1 Issue #3481：允许按精确名称调用延迟加载的 MCP 工具

- 链接：https://github.com/sipeed/picoclaw/issues/3481
- 创建/更新时间：2026-11-29
- 评论数：1
- 反应数：0
- 状态：OPEN

**核心诉求：**  
用户将电视相关 MCP 工具设置为 deferred，以避免其 schema 出现在无关请求中；但在真正需要开启电视时，模型虽然输出了正确的工具名 `mcp_sharp_tv_...`，系统却未按预期执行。

**热度判断：**

- 今日新开、评论最多；
- 功能价值明确，且直接来自真实语音助手部署；
- 反应数仍为 0，说明关注度尚处早期；
- 与现有多智能体或 provider PR 没有直接依赖关系，因此更可能作为独立修复或增强进入下一轮开发。

### 4.2 Issue #3470：将 LLMTR 加入内置模型提供商目录

- 链接：https://github.com/sipeed/picoclaw/issues/3470
- 更新时间：2026-11-29
- 评论数：2
- 反应数：0
- 状态：OPEN，带 `[stale]` 标签

**核心诉求：**  
用户希望 PicoClaw 原生提供名为 `llmtr` 的 provider。其服务提供 OpenAI 兼容接口：

- Endpoint：`https://llmtr.com/v1`
- 接入方式：单个 API Key 即可访问模型目录；
- 当前可通过自定义 OpenAI-compatible endpoint 使用，但缺少官方 provider 集成和模型目录配置。

**热度判断：**

- 今日 Issue 中评论最多；
- 已有 stale 标签，表明其可能长期缺少维护者实质响应；
- 需求实现路径较清晰，可能通过复用现有 OpenAI-compatible provider 的配置能力完成，落地成本预计低于全新 provider 协议。

### 4.3 PR #423：多智能体协作与共享上下文

- 链接：https://github.com/sipeed/picoclaw/pull/423
- 更新时间：2026-11-29
- 状态：CLOSED
- 讨论数据未提供评论数或反应数

**热点价值：**  
尽管今日没有评论和反应统计，该 PR 涉及共享上下文、智能体交接和发现工具，是今日功能范围最大的变更之一，也代表项目从单智能体调用向复杂智能体编排演进的路线信号。

---

## 5. Bug 与稳定性

### 5.1 严重：延迟 MCP 工具无法按正确名称调用

- Issue：https://github.com/sipeed/picoclaw/issues/3481
- 状态：OPEN
- 严重程度：**高**
- 是否有明确 fix PR：**未发现**
- 影响：
  - 模型能生成正确工具名，但运行时未执行；
  - deferred schema 策略下，核心工具调用链失效；
  - 对语音助手、电视控制等实时场景影响明显，可能导致用户请求无法完成。
- 稳定性评价：属于功能链路级问题，而不只是提示词或模型准确率问题。

### 5.2 中等：WebSocket 认证失败与 Header 大小写不一致

- PR：https://github.com/sipeed/picoclaw/pull/2363
- 关联 Issue：https://github.com/sipeed/picoclaw/issues/2354
- 状态：PR 已关闭
- 是否有 fix PR：**有，即 PR #2363**
- 影响：
  - 可能导致 WebSocket 握手认证失败；
  - Header 名称不一致可能造成服务端无法识别鉴权或业务参数；
  - 对代理服务、网关和跨实现集成尤其敏感。
- 稳定性评价：属于明确的通信层兼容性缺陷；已有针对性修复，但需确认修复已进入主线及正式版本。

### 5.3 中低：其他修复项集中收口

- PR：https://github.com/sipeed/picoclaw/pull/1555
- PR：https://github.com/sipeed/picoclaw/pull/1542
- 涉及方向：
  - Spawn 状态；
  - Skills；
  - 凭据加密；
  - Passphrase/Gateway。
- 严重程度与修复结果：原始子 Issue/PR 明细未完整提供，无法逐项判断。
- 稳定性评价：修复覆盖面较广，且涉及凭据与 Gateway，具有潜在安全意义；但缺少明确 Release 和逐项验证结果。

### 5.4 今日未出现的信息

过去 24 小时的数据中，没有新增崩溃报告、明确回归 Issue 或用户日志，因此无法判断是否存在新版本的崩溃率、性能回退或资源泄漏问题。

---

## 6. 功能请求与路线图信号

### 6.1 LLMTR 原生 provider 支持

- 需求：https://github.com/sipeed/picoclaw/issues/3470
- 与现有 PR 的关联：今日没有直接对应 PR。
- 纳入下一版本的可能性：**中等偏高**
- 判断依据：
  - LLMTR 已提供 OpenAI 兼容协议；
  - 用户当前已可通过自定义 endpoint 接入；
  - 若现有 provider 架构支持复用，新增具名 provider 的工程量有限；
  - 主要阻碍可能是维护优先级，而不是技术复杂度。
- 风险：Issue 已带 stale 标签，若无人重新跟进，可能继续停留在社区请求阶段。

### 6.2 延迟 MCP 工具的精确名称调用

- 需求：https://github.com/sipeed/picoclaw/issues/3481
- 与现有 PR 的关联：今日没有直接对应 PR。
- 纳入下一版本的可能性：**中等**
- 判断依据：
  - 场景具体、复现路径清楚；
  - 解决后能提高 deferred MCP 策略的可靠性；
  - 很可能需要修正工具注册、名称解析或 deferred 工具调度逻辑；
  - 但当前缺少独立复现仓库、维护者确认和测试用例，无法判断修复复杂度。

### 6.3 多智能体协作、共享上下文与智能体交接

- PR：https://github.com/sipeed/picoclaw/pull/423
- 相关基础能力：
  - Provider protocol 重构；
  - 模型 fallback chain；
  - 多智能体 routing；
  - 共享 blackboard/context pool；
  - Agent handoff 与 discovery tools。
- 纳入下一版本的可能性：**中低，但路线信号强**
- 判断依据：
  - 架构方向具有长期价值；
  - PR 标记为 WIP 且已经关闭，数据未显示其已合并；
  - 可能需要拆分、重新评审，或等待底层 provider/routing 能力稳定后再推进。

### 6.4 Skills、凭据加密与 Gateway 能力完善

- PR：https://github.com/sipeed/picoclaw/pull/1542
- 纳入下一版本的可能性：**中等**
- 判断依据：相关修复已被集中组织，显示维护者正在清理和收敛此前分散的改进；但需核验各子 PR 的实际合并状态。

---

## 7. 用户反馈摘要

### 7.1 真实部署场景：旧 Android 手机驱动的语音助手

来源：https://github.com/sipeed/picoclaw/issues/3481

- 用户在 **PicoClaw v0.3.1** 上运行语音助手；
- 使用旧 Android 手机作为本地运行环境；
- 通过 deferred MCP 工具控制电视；
- 设计目标明确：减少无关请求中的工具 schema，同时在需要时准确触发电视工具。
- 当前痛点不是模型识别错误——模型已经输出正确工具名——而是运行时没有正确执行该调用。

**反馈评价：**  
该反馈暴露了 deferred 工具机制与精确名称调度之间的契约问题。对于轻量、本地、语音优先的助手部署，可靠工具执行比单纯的模型能力更重要。

### 7.2 已有自定义 endpoint，但希望获得官方目录级支持

来源：https://github.com/sipeed/picoclaw/issues/3470

- 用户已经验证 LLMTR 可以通过自定义 OpenAI-compatible endpoint 接入；
- 进一步诉求是减少手工配置，获得具名 provider、模型目录和统一配置体验；
- 此类反馈表明 provider 抽象层仍需提升第三方 OpenAI 兼容服务的接入效率。

**反馈评价：**  
用户的核心不满意度并非“无法使用”，而是官方支持不足、配置体验不完整。这通常可以通过轻量 provider 适配和配置文档改善。

### 7.3 今日满意度信号有限

- 两个 Issue 的反应数均为 0；
- PR 数据没有提供点赞数；
- 今日没有新版本或用户明确确认修复生效的反馈。

因此不能据此判断用户满意度整体上升或下降。现有数据更多反映的是**功能缺口**，而不是对当前版本体验的公开表扬或系统性投诉。

---

## 8. 待处理积压

### 8.1 Issue #3470 已带 stale 标签

- 链接：https://github.com/sipeed/picoclaw/issues/3470
- 创建时间：2026-11-14
- 最近更新：2026-11-29
- 评论数：2
- 风险：需求清晰但可能长期停留在“等待实现”状态。
- 建议：
  - 明确该 Issue 是否接受 PR；
  - 判断能否直接复用现有 OpenAI-compatible provider；
  - 若暂不支持，说明替代配置方式与长期计划，避免 stale 状态持续累积。

### 8.2 多智能体 WIP PR #423 状态不明确

- 链接：https://github.com/sipeed/picoclaw/pull/423
- 创建时间：2026-02-18
- 最近更新：2026-11-29
- 风险：大型跨模块 WIP 已关闭，但缺少公开的替代方案、拆分计划或合并结论。
- 建议：
  - 补充关闭原因；
  - 将 blackboard、handoff、discovery 等能力拆分；
  - 明确哪些部分进入近期路线图，哪些需要重新设计。

### 8.3 两个批量修复 PR 需要确认最终落地状态

- https://github.com/sipeed/picoclaw/pull/1555
- https://github.com/sipeed/picoclaw/pull/1542

这些 PR 汇总多个子 PR，涉及 SpawnStatusTool、Skills、凭据加密和 Gateway 等关键路径。若缺少清晰的子项状态与版本映射，容易造成“PR 已关闭但用户不知道修复是否可用”的维护盲区。

### 8.4 今日没有待合并 PR，评审队列暂时为空

- 今日 4 条 PR 均为已关闭/已合并状态；
- 没有开放待合并 PR 数据。

这表明当前没有明显的评审拥堵，但同时也可能意味着合并后的测试、发布和 Issue 跟进存在空档。建议重点跟踪：

1. 修复是否进入主线；
2. 是否通过回归测试；
3. 是否进入下一次 Release；
4. 对应 Issue 是否得到验证和关闭。

---

## 今日结论

PicoClaw 今日呈现出 **“工程修复持续推进、架构能力继续探索、用户需求等待落地”** 的状态。WebSocket 认证、Header 规范化及多项零散修复说明项目在加强稳定性和维护收敛；多智能体共享上下文则是重要方向性信号。与此同时，LLMTR provider 和 deferred MCP 精确调用是两项最值得近期跟进的社区需求。

**项目健康度判断：中等偏高。**  
- 优势：PR 更新活跃，且有明确的通信层、安全性和工具链修复；
- 风险：新功能需求转化不足，Issue 响应偏慢，部分大型 PR 关闭后缺少后续说明；
- 关键观察点：下一次 Release 是否包含 #2363、#1542、#1555 的实际修复，以及 #3470、#3481 是否进入实现阶段。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**日期：2026-11-30**  
**数据范围：过去 24 小时**  
**项目：** [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

---

## 1. 今日速览

- 过去 24 小时共更新 **1 条 Issue、8 条 PR**，其中 **8 条 PR 均已合并或关闭，未显示待合并项**；项目当日变更主要集中于 IM 通道恢复、文件传输、上下文压缩和 Cowork 会话体验。
- 今日最核心的推进是恢复并统一多平台 IM 能力，涉及 **飞书流式反馈、微信多账号、QQ/企业微信/POPO/Telegram/Discord 原生文件传输，以及钉钉/飞书文件接收**。
- 多个 PR 同时提交到功能分支和 `release/2026.11.30` 分支，表明当前工作重点是将既有功能向发布分支同步和收口。
- 社区讨论量较低：唯一活跃 Issue 有 **2 条评论、0 个点赞**，暂未形成高热度话题；当前整体呈现“**开发活跃、社区反馈不足、发布前收口特征明显**”的状态。
- 今日没有新版本发布，暂无可确认的正式版本更新说明。

**活跃度评估：中偏高。**  
GitHub 数据体现出较高代码推进强度，尤其是 IM 兼容与发布分支同步；但由于缺少新 Release、用户评论和点赞数据，尚不能判断普通用户层面的采用度或满意度。

---

## 2. 版本发布

**今日无新版本发布。**

数据源：[Releases](https://github.com/netease-youdao/LobsterAI/releases)

尽管没有正式 Release，PR #3249 明确提到同步到 `release/2026.11.30` 分支，说明项目可能正在为 **2026-11-30 发布线**进行合入与修复，但仅凭现有数据无法确认该版本是否已发布。

---

## 3. 项目进展

### 3.1 恢复五个平台的原生文件发送能力

**PR #3250 — 已关闭/合并**  
[fix(im): restore native file transfers across five channels](https://github.com/netease-youdao/LobsterAI/pull/3250)

主要改动：

- 为 **QQ、企业微信、POPO、Telegram、Discord** 恢复普通文件发送。
- 模型或定时任务可以读取会话工作区产物，并通过平台原生附件形式发送回复。
- 引用文件继续沿用各平台的私聊、群聊及话题路由。
- 企业微信增加：
  - 分块上传；
  - 入站消息解密；
  - 中文文件名解码。
- 出站文件会按会话工作区校验真实路径，单文件上限为 **15 MiB**。
- 平台发送失败时，错误会反馈给会话或定时任务。

验证方面，PR 摘要显示在相同 release 基线上，对五个渠道的 TXT、PDF、DOCX、XLSX 入站消息进行了回放验证：修复前为 **0/20**，修复后为 **20/20**，并使用原件 SHA-256 校验。

**影响：** 这是今日最明确的生产能力恢复项，直接提升多平台助手在工作区产物交付、自动化任务结果回传方面的完整性。

---

### 3.2 恢复飞书流式反馈、微信多账号和 IM 文件接收

**PR #3246 — 已关闭/合并**  
[恢复飞书流式反馈、微信多账号和 IM 文件接收](https://github.com/netease-youdao/LobsterAI/pull/3246)

主要改动：

- **飞书流式反馈**
  - 收到消息后显示“正在输入”。
  - 开启流式模式后，Electron 将同一轮回复增量写入同一张卡片。
  - 在完成、报错或中断时清理流式状态。
  - 保留私聊、群聊和话题原有回复模式。
- **微信多账号**
  - 按旧 OpenClaw 的账号索引恢复所有已登录账号。
  - 每个账号独立轮询、保存上下文并路由会话。
  - 新增或重新扫码账号时保留主号及其历史会话。
  - 已完成迁移的安装也可补录工作号。
- **钉钉与飞书文件接收**
  - Electron 将附件保存到会话工作区。
  - 会话中展示可点击文件项。
  - 将文件路径交给模型处理。
  - 下载失败时提示文件名。

**PR #3249 — 已关闭/合并**  
[将该修复同步至 release/2026.11.30](https://github.com/netease-youdao/LobsterAI/pull/3249)

这是 PR #3246 的发布分支回移版本，保留了相关错误回复和流式状态清理逻辑。其意义在于让飞书、微信与文件接收修复进入当日发布分支候选。

**影响：** 核心是恢复迁移过程中可能丢失的关键能力，覆盖交互反馈、账号隔离、上下文连续性和文件理解四个层面。

---

### 3.3 统一上下文窗口并增强溢出压缩恢复

**PR #3244 — 已关闭/合并**  
[fix(dsh): align context window and improve overflow compaction recovery](https://github.com/netease-youdao/LobsterAI/pull/3244)

主要改动：

- 统一会话级有效上下文窗口在以下环节的计算与展示：
  - `model-bridge`；
  - 压缩前步骤；
  - 溢出恢复；
  - 手动 `/compact`；
  - UI 进度反馈。
- 使滑块覆盖值（例如 **1M 上下文**）及自定义模型窗口的实时变化能够一致生效。
- 减少因实际窗口设置不一致而产生的错误 `pi-ai` overflow 拒绝。
- 改进上下文溢出后的压缩与恢复流程。

**影响：** 属于智能体长会话稳定性的关键修复，可降低长上下文任务因错误窗口判断而中断的概率。

---

### 3.4 明确主 Agent 的全局技能继承关系

**PR #3245 — 已关闭/合并**  
[clarify main agent global skills and add manage shortcut](https://github.com/netease-youdao/LobsterAI/pull/3245)

主要改动：

- 在主 Agent 设置中明确说明：主 Agent 会自动继承所有全局启用的技能和 MCP 连接器。
- 原有静态的“全部全局 / All global”标签被改为更易理解的说明。
- 增加“管理技能 ↗ / Manage Skills”快捷入口。

**PR #3248 — 已关闭/合并**  
[同步至 release/2026.11.30](https://github.com/netease-youdao/LobsterAI/pull/3248)

这是 PR #3245 的发布分支同步版本。

**影响：** 改善技能配置的可发现性和用户认知，降低用户误以为全局技能未生效的可能性。

---

### 3.5 增加 Cowork 会话上下文与实时监控组件

**PR #3247 — 已关闭/合并**  
[feat(cowork): add session context popover and live telemetry pill](https://github.com/netease-youdao/LobsterAI/pull/3247)

主要改动：

- 新增 `SessionContextPopover` 和 `SessionContextIcon`。
- 展示：
  - Agent 信息；
  - 工作区路径；
  - 复制路径和打开目录操作；
  - 会话性能指标；
  - 浮动性能胶囊的开关。
- 新增 `SessionLiveTelemetryPill` 和 `sessionContextViewModel`。

**影响：** 提升 Cowork 会话状态透明度，让用户更容易确认当前 Agent、运行目录和性能表现。

---

### 3.6 整体推进判断

今日可视为一次围绕 **“DSH 迁移后的能力恢复与发布分支收口”** 的集中推进：

- **通道层：** 飞书、微信、钉钉、QQ、企业微信、POPO、Telegram、Discord 的关键交互和文件能力得到恢复或统一。
- **智能体运行时：** 上下文窗口和溢出压缩行为趋于一致。
- **配置体验：** 主 Agent 全局技能继承逻辑更清晰。
- **可观测性：** Cowork 增加会话上下文和实时指标入口。

从 8 条 PR 的覆盖面看，代码推进较充分；但缺少测试日志、正式 Release 和社区反馈，无法进一步确认所有改动均已稳定进入生产版本。

---

## 4. 社区热点

### Issue #3044：DSH 工作台是否会封号？

- **状态：** Open
- **评论数：** 2
- **点赞数：** 0
- **更新时间：** 2026-11-30
- **链接：** [Issue #3044](https://github.com/netease-youdao/LobsterAI/issues/3044)

这是今日唯一 Issue，也是数据中评论最多的项目条目。问题聚焦于“龙虾客户端—实验功能—DSH 工作台”的账号风控与封禁风险。

**背后的诉求：**

1. 用户对实验性功能是否影响主账号安全缺乏明确认知。
2. 用户希望确认工作台登录态、调用链或请求特征是否可能触发平台风控。
3. 产品需要说明实验功能与主账号、正式账号之间的隔离策略。
4. 需要给出明确的风险边界、禁止操作和官方支持渠道。

**热度判断：低到中。** 条目在当日最活跃，但绝对互动量仅 2 条评论、0 点赞，不属于社区级热点，更接近一个仍需官方答复的关键产品信任问题。

### PR #3250：五通道原生文件发送恢复

- **链接：** [PR #3250](https://github.com/netease-youdao/LobsterAI/pull/3250)
- **互动数据：** 未提供评论数、点赞数
- **功能重要性：** 高

虽然缺少互动指标，但从功能影响看，这是今日最值得关注的工作区产物交付改进，可能直接影响自动化任务、文件生成和跨平台消息回复的可用性。

---

## 5. Bug 与稳定性

### 高优先级

#### 1. 飞书流式反馈恢复问题
- **相关 PR：** [#3246](https://github.com/netease-youdao/LobsterAI/pull/3246)、[#3249](https://github.com/netease-youdao/LobsterAI/pull/3249)
- **状态：** 已有修复，并已尝试同步至 release 分支。
- **风险点：** 需要确认“正在输入”状态、卡片增量更新，以及完成/报错/中断后的清理是否在私聊、群聊、话题三种路由下均稳定。

#### 2. 微信多账号迁移与路由问题
- **相关 PR：** [#3246](https://github.com/netease-youdao/LobsterAI/pull/3246)、[#3249](https://github.com/netease-youdao/LobsterAI/pull/3249)
- **状态：** 已有修复。
- **风险点：** 多账号独立轮询、历史会话保留、新增账号和重扫后的主号识别均可能涉及迁移状态兼容，需要重点回归。

#### 3. 上下文窗口判断不一致及溢出恢复
- **相关 PR：** [#3244](https://github.com/netease-youdao/LobsterAI/pull/3244)
- **状态：** 已有修复。
- **风险点：** 涉及 `model-bridge`、预压缩、溢出恢复、手动 `/compact` 和 UI 展示多层逻辑，属于高影响改动；若模型窗口动态变化或滑块覆盖值仍存在同步差异，可能导致长会话提前压缩或错误拒绝。

### 中优先级

#### 4. 钉钉、飞书文件接收与路径交付
- **相关 PR：** [#3246](https://github.com/netease-youdao/LobsterAI/pull/3246)、[#3249](https://github.com/netease-youdao/LobsterAI/pull/3249)
- **状态：** 已有修复。
- **风险点：** 附件下载、工作区落盘、文件路径传递及下载失败提示需要共同验证。

#### 5. 五平台原生文件发送异常
- **相关 PR：** [#3250](https://github.com/netease-youdao/LobsterAI/pull/3250)
- **状态：** 已有修复。
- **风险点：** 文件大小限制、真实路径校验、引用文件路由、企业微信分块上传及中文文件名均属于平台差异较多的区域。

### 中低优先级

#### 6. Cowork 会话指标展示
- **相关 PR：** [#3247](https://github.com/netease-youdao/LobsterAI/pull/3247)
- **状态：** 已合并/关闭。
- **风险点：** 属于新增 UI 与视图模型，需防止指标单位、开关状态和长路径展示不一致。

### 社区反馈的潜在风险

#### 7. DSH 工作台账号安全与封禁不确定性
- **相关 Issue：** [#3044](https://github.com/netease-youdao/LobsterAI/issues/3044)
- **状态：** **暂无关联修复 PR，Issue 仍开放。**
- **风险点：** 属于产品信任与账号安全风险。即使并非代码 Bug，也可能显著影响用户采用。

---

## 6. 功能请求与路线图信号

### 明确已进入开发的能力

1. **多平台原生文件发送**
   - 已由 PR [#3250](https://github.com/netease-youdao/LobsterAI/pull/3250) 落地。
   - 很可能进入下一轮 release，但需确认对应 release 分支和正式发布状态。

2. **飞书流式反馈、微信多账号、钉钉/飞书文件接收**
   - 已由 PR [#3246](https://github.com/netease-youdao/LobsterAI/pull/3246) 实现。
   - PR [#3249](https://github.com/netease-youdao/LobsterAI/pull/3249) 显示其正在向 `release/2026.11.30` 同步。
   - 是近期版本最可能优先交付的功能集合。

3. **DSH 上下文窗口一致性**
   - 已由 PR [#3244](https://github.com/netease-youdao/LobsterAI/pull/3244) 修复。
   - 属于运行时基础能力，预计会优先合入稳定性版本。

4. **主 Agent 全局技能管理入口**
   - 已由 PR [#3245](https://github.com/netease-youdao/LobsterAI/pull/3245) 实现。
   - PR [#3248](https://github.com/netease-youdao/LobsterAI/pull/3248) 显示该功能正同步到发布分支。
   - 体现路线从“功能存在”转向“配置可发现、可理解”。

5. **Cowork 会话上下文与实时监控**
   - 已由 PR [#3247](https://github.com/netease-youdao/LobsterAI/pull/3247) 实现。
   - 说明 Cowork 后续可能继续强化会话透明度、运行诊断和 Agent 管理体验。

### 尚待官方确认的路线图需求

- **DSH 工作台账号安全机制与封号边界**
  - 来源：[Issue #3044](https://github.com/netease-youdao/LobsterAI/issues/3044)
  - 当前没有关联实现 PR。
  - 建议尽快补充官方说明、隔离策略、风险提示和实验功能使用规范。

### Lynxce Omni AI MCP OAuth

- **PR：** [#2875](https://github.com/netease-youdao/LobsterAI/pull/2875)
- **状态：** 已关闭/合并；最后更新于 2026-11-29，并非今日新建。
- **内容：** 将 Lynxce Omni AI 作为一键 MCP OAuth 入口，并提供通用 MCP OAuth 声明机制。
- **路线图意义：** 表明项目正从固定平台接入转向通用化、可扩展的 MCP 认证体系。
- **注意事项：** 该 PR 依赖 [#2874](https://github.com/netease-youdao/LobsterAI/pull/2874)，维护者应确认依赖链和后续认证稳定性均已进入正式发布分支。

---

## 7. 用户反馈摘要

### 真实使用场景

Issue #3044 的用户显然正在实际使用或评估 **DSH 工作台实验功能**，并关注账号是否可能因该功能被平台封禁。这说明用户已经开始尝试新工作台形态，但对实验功能与主账号之间的风险隔离仍缺乏信息。

### 核心痛点

1. **账号安全边界不透明**
   - 用户最关心的不是某个 UI 细节，而是功能是否可能导致正式账号受限。
   - 现有文档或界面提示未能及时消除这一顾虑。

2. **实验功能信任成本较高**
   - 即使功能本身具备吸引力，用户也可能因担忧封号而降低使用频率。
   - 这会直接抑制 DSH 工作台的采用。

3. **迁移后能力完整性影响信任**
   - 今日大量 PR 聚焦恢复飞书流式输出、微信多账号和文件能力，说明迁移后曾存在能力退化或行为不一致。
   - 这些修复对用户价值较高，但若缺少清晰发布说明，普通用户可能不知道问题已解决。

### 满意点与积极信号

- PR [#3247](https://github.com/netease-youdao/LobsterAI/pull/3247) 的会话上下文弹层、路径快捷操作和实时性能指标，属于直接提升日常使用体验的改进。
- PR [#3245](https://github.com/netease-youdao/LobsterAI/pull/3245) 让主 Agent 的全局技能继承机制更明确，可减少配置困惑。
- PR [#3250](https://github.com/netease-youdao/LobsterAI/pull/3250) 补齐工作区产物发送能力，有助于提升自动化工作流的完整交付体验。

### 不满意点

- Issue [#3044](https://github.com/netease-youdao/LobsterAI/issues/3044) 尚无官方答复，账号安全疑问仍未闭环。
- 当前互动量偏低，无法确认用户对今日 IM 恢复和 Cowork 改进的反馈。
- 没有新 Release 或更新说明，用户难以判断修复是否已实际获得。

---

## 8. 待处理积压

### 立即关注

#### Issue #3044：DSH 工作台封号风险
- **链接：** [#3044](https://github.com/netease-youdao/LobsterAI/issues/3044)
- **创建时间：** 2026-11-11
- **最后更新：** 2026-11-30
- **状态：** Open，已有 2 条评论，无明确官方结论或关联修复。
- **建议：** 优先给出账号隔离机制、风控说明、实验功能风险边界及使用建议；若属于账号安全问题，应明确支持渠道。

### 发布前复核

#### IM 修复是否真正进入可发布分支
- [#3249](https://github.com/netease-youdao/LobsterAI/pull/3249) 明确同步到 `release/2026.11.30`，但今日没有正式 Release。
- **建议：** 发布前核对 #3244、#3245、#3246、#3249、#3250 在目标分支的最终合入状态，并补充用户可感知的更新说明。

#### 多平台文件能力回归矩阵
- [#3250](https://github.com/netease-youdao/LobsterAI/pull/3250)
- **建议：** 除 TXT/PDF/DOCX/XLSX 外，继续覆盖大文件、中文文件名、引用文件、话题路由、发送失败重试，以及企业微信分块上传场景。

#### 上下文压缩的跨模型一致性
- [#3244](https://github.com/netease-youdao/LobsterAI/pull/3244)
- **建议：** 重点验证 1M 滑块覆盖值、自定义模型窗口、手动 `/compact`、自动溢出恢复和 UI 进度提示的一致性。

### 较长期事项

#### PR #2875 的依赖与发布状态
- **链接：** [#2875](https://github.com/netease-youdao/LobsterAI/pull/2875)
- 该 PR 自 2026-10-15 创建，至 2026-11-29 最后更新，且依赖 [#2874](https://github.com/netease-youdao/LobsterAI/pull/2874)。
- **建议：** 确认其是否已正式进入当前发布线，并验证 OAuth 登录、令牌刷新和失败恢复流程。

---

## 今日结论

LobsterAI 今日处于明显的 **发布前功能恢复与集成收口阶段**。代码侧推进强度较高，重点是补齐 DSH 迁移后的 IM 能力、文件工作流、上下文稳定性和 Cowork 可观测性；社区侧则明显偏冷，唯一活跃问题停留在账号封禁风险认知上。

**项目健康度判断：良好，但发布透明度和风险沟通需加强。**  
下一项关键动作应是完成 `release/2026.11.30` 分支合入核验并发布正式版本，同时尽快闭环 [Issue #3044](https://github.com/netease-youdao/LobsterAI/issues/3044) 的账号安全问题。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报（2026-11-30）

## 1. 今日速览

- 过去 24 小时共更新 **29 条 Issues**（22 条新开或活跃、7 条关闭）和 **35 条 PR**（26 条待合并、9 条已合并或关闭），日度活跃度高，开发者与用户集中反馈 Console 性能、Windows 兼容、工具治理和渠道稳定性问题。
- 当前公开列表中**未显示已合并的重要 PR**，多数高价值修复仍处于 Open / Under Review 状态，说明问题修复已进入集中开发期，但尚未完成集成落地。
- 今日 Bug 密度较高，重点集中在 **Console 长会话与流式渲染卡顿、Cron API 500、QQ 重连失效、工具权限治理绕过、模型发现失败**等关键路径。
- 社区同时提出 **WebRouter 搜索接入、企查查 MCP、插件语义主题、反向代理 Base Path、Composer 富文本编辑器**等扩展需求，路线呈现“基础稳定性优先、平台集成与生态扩展并行”的特征。
- 综合健康度评估：**开发活跃度较高，但稳定性与回归压力偏高；功能供给充足，发布与合并节奏偏慢。**

---

## 2. 版本发布

过去 24 小时无新版本发布，因此本期不涉及正式版本的更新内容、破坏性变更或迁移事项。

不过，Creator 分支正在提交 **2.0.8** 发布 PR，且包含模型规划连续性相关更新，但该 PR 尚处于 Open 状态，不能视为已发布版本：

- [PR #8985 — feat(creator): release 2.0.8 with model-planned continuity](https://github.com/agentscope-ai/QwenPaw/pull/8985)

> 关注点：该 PR 规模标记为 XXXL，合并前仍需完成完整回归与发布验收。

---

## 3. 项目进展

公开数据中，今日更新的 PR 以 **Open / Under Review** 为主，重要进展主要体现为“已形成针对性修复方案”，而非已经合入主线。

### 3.1 Console 体验与渲染修复

多个 PR 针对 Console 的可用性问题形成了较完整的修复链路：

- [#8986 — enable keyboard scrolling in chat messages](https://github.com/agentscope-ai/QwenPaw/pull/8986)  
  修复消息区无法通过方向键、PageUp/PageDown、Home/End 滚动的问题，并改善键盘焦点可见性，对应 [#8844](https://github.com/agentscope-ai/QwenPaw/issues/8844)。

- [#8961 — require double tildes for Markdown strikethrough](https://github.com/agentscope-ai/QwenPaw/pull/8961)  
  将删除线语法从单波浪号调整为双波浪号，避免 `600~1500 t/s` 等数值区间被错误删除，对应 [#8948](https://github.com/agentscope-ai/QwenPaw/issues/8948)。

- [#8983 — show quote action after mouse release and fix inline math line breaks](https://github.com/agentscope-ai/QwenPaw/pull/8983)  
  改善文本拖选引用操作，并修复行内公式后的标点和换行表现。

- [#8847 — scroll wide Markdown tables inside the bubble](https://github.com/agentscope-ai/QwenPaw/pull/8847)  
  解决 Markdown 宽表格超出消息气泡的问题。该 PR 当前显示为 Closed，对应问题 [#8845](https://github.com/agentscope-ai/QwenPaw/issues/8845) 已关闭。

- [#8847](https://github.com/agentscope-ai/QwenPaw/pull/8847) 与 [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) 的关闭表明，长会话和 Markdown 渲染优化已被纳入阶段性解决范围。不过 [#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977) 仍显示流式渲染存在严重卡顿，说明虚拟化或渲染优化尚未完全根治性能问题。

### 3.2 后端可靠性与平台兼容性

- [#8963 — continue reconnecting after websocket cleanup errors](https://github.com/agentscope-ai/QwenPaw/pull/8963)  
  修复一次 WebSocket 清理异常导致 QQ 渠道永久停止重连的问题，对应 [#8962](https://github.com/agentscope-ai/QwenPaw/issues/8962)。当前 PR 仍待合并。

- [#8965 — resolve the default workspace for cron actions](https://github.com/agentscope-ai/QwenPaw/pull/8965)  
  修复 Cron API 因引用已不存在的 `_workspaces` 属性而返回 500 的问题，对应 [#8960](https://github.com/agentscope-ai/QwenPaw/issues/8960)。

- [#8984 — prevent Windows session handshake stalls in pipe-close tests](https://github.com/agentscope-ai/QwenPaw/pull/8984)  
  处理 Windows ACP 集成测试因会话握手等待而卡住的问题，对应 [#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)。

- [#8974 — recognize max_input_tokens in OpenAI-compatible model discovery](https://github.com/agentscope-ai/QwenPaw/pull/8974)  
  让 OpenAI 兼容服务模型发现正确识别 `max_input_tokens`，有助于恢复上下文窗口元数据，可能缓解模型列表异常或配置不完整。

### 3.3 Agent 循环、恢复机制与工具治理

- [#8957 — let a recovery stop the loop with a marked exception](https://github.com/agentscope-ai/QwenPaw/pull/8957)  
  修正恢复预算按异常对象身份判断终止信号的问题，目标是恢复 Creator App Tests 在主线持续变红的问题，对应 [#8956](https://github.com/agentscope-ai/QwenPaw/issues/8956)。

- [#8944 — count each tool call once in ToolCallBudgetGate](https://github.com/agentscope-ai/QwenPaw/pull/8944)  
  修复同一轮回复中工具调用被重复计数、预算提前耗尽的问题，对应 [#8943](https://github.com/agentscope-ai/QwenPaw/issues/8943)。

- [#8966 — isolate execution toolkit context across spawned turns](https://github.com/agentscope-ai/QwenPaw/pull/8966)  
  隔离 Code Mode 子代理与父会话的执行工具上下文，修复子代理 `run_code` 出现 `ToolNotFoundError` 的问题，对应 [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954)。

- [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) 与 [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) 暴露了更广泛的安全治理缺口：批处理、MCP、子代理及部分文件工具可能绕过审批规则，规则匹配也未绑定最终命令、路径或 URL。  
  今日展示的 PR 列表中尚未出现这两项对应的完整修复，说明其仍是高优先级待办。

### 3.4 推进程度判断

- 已形成多个高关联度修复 PR，覆盖 Console 渲染与交互、Cron、QQ 重连、Windows ACP、Agent 恢复和工具预算。
- 至少一个相关 PR 已关闭并对应关闭 Issue，说明部分问题已进入落地阶段。
- 但今日没有明确展示新合入主线的功能级改动，且多个高严重度问题仍只有 Open Issue 或待审 PR。

**整体进展判断：修复覆盖面较广，但合并转化率偏低，发布节奏受回归与兼容性验证约束。**

---

## 4. 社区热点

### 4.1 讨论最活跃的 Issues

按当前数据中的评论数排序：

1. [#8134 — 聊天记录和大模型上下文窗口关联](https://github.com/agentscope-ai/QwenPaw/issues/8134)  
   **11 条评论，今日已关闭。**  
   用户长期关注聊天记录丢失或不可见，认为该问题不应仅归因于上下文窗口。较高评论数说明数据持久化、会话恢复和可见性是核心信任问题。

2. [#8845 — Markdown tables overflow the message bubble](https://github.com/agentscope-ai/QwenPaw/issues/8845)  
   **6 条评论，今日已关闭。**  
   宽表格内容不可见且无法横向滚动，属于长内容和复杂回答场景下的明确可用性缺陷，已有 [#8847](https://github.com/agentscope-ai/QwenPaw/pull/8847)。

3. [#8852 — Console freezes on iOS WebKit in long conversations](https://github.com/agentscope-ai/QwenPaw/issues/8852)  
   **4 条评论，今日已关闭。**  
   长会话在 iOS Safari/WebKit 中因布局抖动和 `content-visibility:auto` 组合导致冻结，暴露跨浏览器渲染策略的兼容风险。

4. [#8956 — Creator App Tests red on main since #8785](https://github.com/agentscope-ai/QwenPaw/issues/8956)  
   **4 条评论，仍 Open。**  
   共享恢复预算在异常对象不同的情况下无法识别终止信号，直接造成主线测试失败，已有 [#8957](https://github.com/agentscope-ai/QwenPaw/pull/8957)。

5. [#8844 — message list is not keyboard-focusable](https://github.com/agentscope-ai/QwenPaw/issues/8844)  
   **3 条评论，仍 Open，已有修复 PR。**  
   无鼠标环境下无法滚动会话，属于可访问性与生产力问题，已有 [#8986](https://github.com/agentscope-ai/QwenPaw/pull/8986)。

6. [#8962 — QQ channel reconnect supervisor exits permanently](https://github.com/agentscope-ai/QwenPaw/issues/8962)  
   **3 条评论，仍 Open，已有修复 PR。**  
   一次清理错误即可永久终止重连，反映渠道插件的异常隔离仍不充分，已有 [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963)。

7. [#8959 — 企业版 Platform-Worker 实现及上游整合建议](https://github.com/agentscope-ai/QwenPaw/issues/8959)  
   **3 条评论，1 个赞，仍 Open。**  
   社区希望明确企业版模块与上游的边界、通用扩展接口及 PR 拆分方式，体现项目开始进入更成熟的企业化协作阶段。

### 4.2 高反应与新需求

- [#8845](https://github.com/agentscope-ai/QwenPaw/issues/8845) 获得 **1 个 👍**，是当前 Issue 中可见的最高反应之一，说明宽表格是较普遍的 Console 阅读痛点。
- [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 同样获得 **1 个 👍**，表明企业版架构与上游扩展机制具有较高关注度。
- [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) 获得 **1 个 👍**，并于今日关闭。该问题从 2026-04-28 延续至今，反映长会话性能治理是长期高关注事项。

### 4.3 PR 热点判断

当前 PR 评论字段多显示为 `undefined`，因此无法可靠按评论数识别第一。下图之外，较值得维护者关注的超大变更包括：

- [#8985 — Creator 2.0.8 发布](https://github.com/agentscope-ai/QwenPaw/pull/8985)
- [#8787 — 插件语义颜色角色](https://github.com/agentscope-ai/QwenPaw/pull/8787)
- [#8719 — Console runtime base-path deployment](https://github.com/agentscope-ai/QwenPaw/pull/8719)
- [#8588 — OpenViking 记忆插件清理与兼容修复](https://github.com/agentscope-ai/QwenPaw/pull/8588)

---

## 5. Bug 与稳定性

### 严重级别：P0 / 高优先级

这些故障可能导致核心功能不可用、状态丢失或安全边界失效。

1. **工具治理规则可能被绕过**  
   - [#8972 — Some tool calls skip governance checks](https://github.com/agentscope-ai/QwenPaw/issues/8972)  
   - `run_tool_batch`、MCP 工具、`spawn_subagent` 及沙箱中的文件工具可能跳过审批、File Guard 或 Tool Guard。
   - **已有 fix PR：当前公开列表中未见对应完整修复。**
   - **风险：直接涉及权限边界，应优先于一般 UI 修复处理。**

2. **治理规则只匹配模型生成的文本，而非实际执行对象**  
   - [#8973 — Governance rules match text as written](https://github.com/agentscope-ai/QwenPaw/issues/8973)  
   - 同一命令、路径或 URL 的不同写法可能绕过规则；文件在检查后也可能被替换。
   - **已有 fix PR：未见明确对应修复。**
   - **风险：属于规则 TOCTOU 与语义规范化问题，需要从执行层而非字符串层修复。**

3. **聊天记录疑似丢失或不可见**  
   - [#8134 — 聊天记录和大模型上下文窗口关联](https://github.com/agentscope-ai/QwenPaw/issues/8134)  
   - **状态：今日已关闭。**
   - **已有修复：关闭状态表明已有处理，但当前摘要不足以确认是否包含持久化层根治。**

4. **Console 流式输出与长会话可导致界面冻结**  
   - [#8977 — Console freezes during streaming](https://github.com/agentscope-ai/QwenPaw/issues/8977)  
   - [#8852 — iOS WebKit long-conversation freeze](https://github.com/agentscope-ai/QwenPaw/issues/8852)  
   - 前者仍有开放 Issue；后者今日关闭。  
   - **已有 fix PR：长会话虚拟滚动相关 [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) 已关闭，但 #8977 显示别名闭包重算问题仍未解决。**

### 严重级别：P1 / 核心功能故障

1. **Cron API 全部返回 500**  
   - [#8960 — Cron API endpoints return 500](https://github.com/agentscope-ai/QwenPaw/issues/8960)  
   - **已有 fix PR：[#8965](https://github.com/agentscope-ai/QwenPaw/pull/8965)。**

2. **QQ 渠道一次清理异常后永久断连**  
   - [#8962 — QQ reconnect supervisor exits permanently](https://github.com/agentscope-ai/QwenPaw/issues/8962)  
   - **已有 fix PR：[#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963)。**

3. **Code Mode 子代理继承错误工具上下文**  
   - [#8954 — Spawned subagent leaks execution toolkit](https://github.com/agentscope-ai/QwenPaw/issues/8954)  
   - **已有 fix PR：[#8966](https://github.com/agentscope-ai/QwenPaw/pull/8966)。**

4. **恢复机制无法正确终止 Agent 循环，主线测试变红**  
   - [#8956 — Creator App Tests red on main](https://github.com/agentscope-ai/QwenPaw/issues/8956)  
   - **已有 fix PR：[#8957](https://github.com/agentscope-ai/QwenPaw/pull/8957)。**

5. **工具调用预算被重复累计，可能提前中止回复**  
   - [#8943 — ToolCallBudgetGate counts earlier calls again](https://github.com/agentscope-ai/QwenPaw/issues/8943)  
   - **已有 fix PR：[#8944](https://github.com/agentscope-ai/QwenPaw/pull/8944)。**

6. **桌面端模型列表加载失败**  
   - [#8971 — Failed fetch Models](https://github.com/agentscope-ai/QwenPaw/issues/8971)  
   - **已有相关 PR：[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)，但该 PR 仅覆盖 `max_input_tokens` 识别，是否完全解释故障仍需确认。**

### 严重级别：P2 / 明显体验与平台问题

1. [#8844 — Console 消息区不支持键盘滚动](https://github.com/agentscope-ai/QwenPaw/issues/8844)  
   - **已有 fix PR：[#8986](https://github.com/agentscope-ai/QwenPaw/pull/8986)。**

2. [#8948 — 单个 `~` 被误解析为删除线](https://github.com/agentscope-ai/QwenPaw/issues/8948)  
   - **已有 fix PR：[#8961](https://github.com/agentscope-ai/QwenPaw/pull/8961)。**

3. [#8978 — Desktop 外链按钮点击无反应](https://github.com/agentscope-ai/QwenPaw/issues/8978)  
   - **已有 fix PR：[#8982](https://github.com/agentscope-ai/QwenPaw/pull/8982)。**

4. [#8967 — Windows Desktop 多项前端缺陷](https://github.com/agentscope-ai/QwenPaw/issues/8967)  
   - 涉及中文日期硬编码、图片附件路径截断、宽 Markdown 表格无滚动条。  
   - **已有针对性 PR：部分可由 [#8986](https://github.com/agentscope-ai/QwenPaw/pull/8986)、[#8982](https://github.com/agentscope-ai/QwenPaw/pull/8982) 等覆盖，但整体 Issue 仍 Open。**

5. [#8980 — 定时任务 Steam 模式未实时流式展示](https://github.com/agentscope-ai/QwenPaw/issues/8980)  
   - **状态：今日已关闭。**

6. [#7410 — 关闭异步生成器时未保留部分状态](https://github.com/agentscope-ai/QwenPaw/issues/7410)  
   - **状态：今日已关闭。**

### 严重级别：P3 / 测试与次要兼容问题

- [#8968 — Windows ACP stdin-close 集成测试卡住](https://github.com/agentscope-ai/QwenPaw/issues/8968)  
  - 已有 fix PR：[#8984](https://github.com/agentscope-ai/QwenPaw/pull/8984)。

- [#8970 — Windows shell 集成测试使用 POSIX 命令](https://github.com/agentscope-ai/QwenPaw/issues/8970)  
  - 展示 Windows 测试矩阵与实现语义不一致，可能造成测试误报或漏报。

- [#8969 — 保存渠道配置后默认 Scroll 工作区未热重载](https://github.com/agentscope-ai/QwenPaw/issues/8969)  
  - HTTP 200 但运行态仍使用旧配置，属于配置一致性问题。

- [#8981 — MCP Driver display_name 命名空间碰撞](https://github.com/agentscope-ai/QwenPaw/issues/8981)  
  - 重名工具可能被静默覆盖，且警告未进入主日志，属于插件生态的可诊断性问题。

---

## 6. 功能请求与路线图信号

### 6.1 搜索能力扩展：WebRouter

- 需求 Issue：[#8947 — WebRouter as a web_search provider](https://github.com/agentscope-ai/QwenPaw/issues/8947)
- WebRouter 希望成为继 Tavily、AnySearch、Firecrawl 后的第四个搜索提供方，并通过统一接口访问多个搜索 API。

**路线判断：中高概率进入后续版本。**  
理由是接口边界清晰，且符合当前 provider 抽象趋势；但还需评估鉴权、结果格式一致性、错误处理和配置 UI。

### 6.2 企业数据能力：企查查 MCP

- 需求 Issue：[#8975 — Qichacha MCP connector with native OAuth and on-demand unified tool discovery](https://github.com/agentscope-ai/QwenPaw/issues/8975)
- 用户期望系统浏览器 OAuth 授权、按需发现工具，仅加载实际所需能力。

**路线判断：中概率纳入插件或生态扩展。**  
更可能以独立插件/MCP 连接器落地，而不是直接写入核心；需处理 OAuth 回调、权限范围和工具命名空间，关联 [#8981](https://github.com/agentscope-ai/QwenPaw/issues/8981)。

### 6.3 插件主题体系

- PR：[#8787 — expose semantic colour roles to plugin themes](https://github.com/agentscope-ai/QwenPaw/pull/8787)
- 在已有背景、表面、边框和文字角色基础上，进一步暴露语义颜色，使插件主题可以覆盖按钮、警告、成功、危险等状态。

**路线判断：中高概率进入下一批插件 API 变更。**  
这是明确、可扩展的主题能力，但仍需维护向后兼容和语义色对比度测试。

### 6.4 反向代理与子路径部署

- PR：[#8719 — support runtime base-path deployment](https://github.com/agentscope-ai/QwenPaw/pull/8719)
- 支持通过 `QWENPAW_BASE_PATH` 将 Console 与 API 部署在反向代理前缀下。

**路线判断：中概率纳入下一版本。**  
企业部署需求明确，尤其适合 Nginx、网关和统一域名体系；合并前需覆盖 API、WebSocket、静态资源路径和重定向。

### 6.5 Console 输入框升级为富文本编辑器

- Issue：[#8938 — Will the Composer migrate to textarea to a rich editor such as Lexical?](https://github.com/agentscope-ai/QwenPaw/issues/8938)
- 用户希望了解 Composer 是否会迁移到 Lexical 等富文本编辑器，并改善引用回复体验。

**路线判断：短期纳入概率较低，中期值得规划。**  
富文本编辑器会显著增加复杂度，并涉及粘贴、Markdown 双向转换、快捷键和无障碍支持；目前更适合先修复现有 textarea 的引用交互。

### 6.6 企业版 Platform-Worker 与上游整合

- Issue：[#8959 — 企业版 Platform-Worker 实现及上游整合建议](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- 诉求不是单纯“合并代码”，而是明确：
  - 哪些模块适合上游；
  - 哪些应保留为企业扩展；
  - 是否需要通用扩展接口；
  - 如何拆分后续 PR。

**路线判断：会推动架构讨论，但短期大规模合入概率较低。**  
更可能先形成稳定的插件接口、扩展点和分层边界，再逐步吸收企业实现。

### 6.7 其他值得注意的开放需求

- [#8938](https://github.com/agentscope-ai/QwenPaw/issues/8938)：Composer 富文本化。
- [#8981](https://github.com/agentscope-ai/QwenPaw/issues/8981)：MCP Driver 重名隔离和可见日志，可视为 MCP 生态成熟度的必要修复。
- [#8975](https://github.com/agentscope-ai/QwenPaw/issues/8975)：企查查连接器，代表中文商业数据能力扩展方向。

---

## 7. 用户反馈摘要

### 真实用户痛点

1. **会话数据不可信**  
   用户最担忧的不是单纯回答质量，而是聊天记录消失或无法访问。  
   相关：[#8134](https://github.com/agentscope-ai/QwenPaw/issues/8134)

2. **长会话在 Console 中明显退化**  
   流式生成时可能卡死数十秒，消息越多越严重；移动端 WebKit 还会出现冻结。  
   相关：[#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)、[#8852](https://github.com/agentscope-ai/QwenPaw/issues/8852)、[#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923)

3. **复杂 Markdown 内容难以阅读**  
   宽表格被裁切，单波浪号导致数值区间和正文被误删除。  
   相关：[#8845](https://github.com/agentscope-ai/QwenPaw/issues/8845)、[#8948](https://github.com/agentscope-ai/QwenPaw/issues/8948)

4. **Windows 是当前兼容性薄弱点**  
   ACP 测试挂起、Shell 测试语义不一致、桌面端附件路径截断、中文日期硬编码和表格溢出集中出现。  
   相关：[#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)、[#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970)、[#8967](https://github.com/agentscope-ai/QwenPaw/issues/8967)

5. **外部渠道和定时任务需要可靠、可观察的运行状态**  
   QQ 重连永久退出、Cron API 500、配置保存后热重载失败，均会影响无人值守使用。  
   相关：[#8962](https://github.com/agentscope-ai/QwenPaw/issues/8962)、[#8960](https://github.com/agentscope-ai/QwenPaw/issues/8960)、[#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969)

6. **用户期待更丰富的业务数据连接能力**  
   搜索聚合、企查查企业信息等需求表明 QwenPaw 正从通用 Agent 向业务型助手平台演进。  
   相关：[#8947](https://github.com/agentscope-ai/QwenPaw/issues/8947)、[#8975](https://github.com/agentscope-ai/QwenPaw/issues/8975)

### 满意与积极信号

- 多个问题在较短时间内获得对应修复 PR，说明社区响应效率较高。
- [#8845](https://github.com/agentscope-ai/QwenPaw/issues/8845)、[#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) 和 [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 获得 👍，说明长会话优化、表格渲染及企业化架构受到明确关注。
- 企业用户愿意提供完整实现并主动讨论上游拆分，而非仅提交问题，表明项目已出现较成熟的技术协作群体。

### 不满意与主要落差

- 修复 PR 数量高，但公开数据中缺少明确的主线合入记录，用户可能仍无法从当前版本获得修复。
- 多个问题跨多个版本持续存在，例如 [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) 和 [#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923) 自 2026-04 起持续指向长会话性能和全量消息渲染问题。
- 安全治理类问题 [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)、[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) 当前缺少明确修复 PR，是用户信任层面的主要风险。

---

## 8. 待处理积压

### 8.1 长期 Issue

1. **聊天记录与上下文窗口问题**  
   - [#8134](https://github.com/agentscope-ai/QwenPaw/issues/8134)  
   - 创建于 2026-10-08，累计 11 条评论，今日虽关闭，但建议维护者补充根因、修复版本及数据完整性验证结果。

2. **Console 长会话虚拟滚动**  
   - [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915)  
   - 创建于 2026-04-28；长会话性能是持续性架构问题，应确认本次关闭是否包含服务端分页或仅前端渲染优化。

3. **Chat API 无分页导致浏览器内存超过 1GB**  
   - [#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923)  
   - 创建于 2026-04-28，今日关闭；建议复核 API 分页与长会话内存回归测试，避免只关闭前端症状。

### 8.2 长期或大体量 PR

1. **[#8787 — 插件语义颜色角色](https://github.com/agentscope-ai/QwenPaw/pull/8787)**  
   - 创建于 2026-11-17，仍 Under Review，XXXL。  
   - 建议明确主题 token 稳定性、版本兼容和视觉回归范围。

2. **[#8719 — Console runtime base-path deployment](https://github.com/agentscope-ai/QwenPaw/pull/8719)**  
   - 创建于 2026-11-13，仍 Under Review，XXXL。  
   - 建议补充 WebSocket、API 重定向、静态资源和 Cookie Path 测试。

3. **[#8588 — OpenViking 跟进清理与兼容修复](https://github.com/agentscope-ai/QwenPaw/pull/8588)**  
   - 创建于 2026-11-05，仍 Under Review，XXL。  
   - 涉及召回预算、`HintBlock` 格式和关闭流程，建议明确是否具备独立合入条件。

4. **[#8859 — 澄清确认与审批交互](https://github.com/agentscope-ai/QwenPaw/pull/8859)**  
   - 创建于 2026-11-23，仍 Open，XXXL。  
   - 涉及单次调用确认、会话规则、持久授权和永久删除等高风险交互，建议作为安全 UX 优先评审。

### 8.3 今日新增但需要持续跟踪

- [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) / [#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973)：工具治理绕过与规则语义问题。
- [#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)：流式消息更新期间 Console 冻结。
- [#8964–#8969 附近的 Windows、ACP、渠道热重载回归](https://github.com/agentscope-ai/QwenPaw/issues)：建议建立跨平台 CI 专项跟踪。
- [#8981](https://github.com/agentscope-ai/QwenPaw/issues/8981)：MCP 工具重名静默覆盖，需防止插件配置覆盖核心工具。
- [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)：企业版架构边界，应指定维护者给出模块拆分和上游接收标准。

---

## 项目健康度结论

**健康度评级：中等偏活跃，但处于高压力修复期。**

- **优势：** 社区反馈量大、复现描述较完整；多数关键问题已有独立修复 PR；Console、Agent 循环、渠道和插件生态均保持明显开发投入。
- **主要风险：** 高严重度工具治理问题尚缺明确修复；Windows 兼容性回归密集；长会话性能问题跨月存在；大量修复仍停留在待审状态，公开数据未显示足够的合入与发布转化。
- **建议优先级：**
  1. 优先处理 [#8972](https://github.com/agentscope-ai/QwenPaw/issues/8972)、[#8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) 的权限治理缺口；
  2. 合并并回归验证 Cron、QQ 重连、恢复预算、工具预算与 Code Mode 隔离修复；
  3. 为长会话建立统一性能基线，覆盖流式更新、iOS WebKit、Windows WebView2 和万级消息；
  4. 明确企业扩展接口与 MCP 命名空间规则；
  5. 将待审 XXXL PR 分阶段拆分，降低评审与发布阻塞。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**统计日期：2026-11-30**  
**数据窗口：过去 24 小时**  
**数据来源：GitHub Issues、Pull Requests、Releases**

---

## 1. 今日速览

- 过去 24 小时共更新 **50 条 Issues** 与 **50 条 PR**，其中 Issues **40 条仍活跃、10 条已关闭**，PR **36 条待处理、14 条已合并或关闭**，整体开发吞吐较高。
- 项目发布 **2 个 v0.23.5 canary 构建**，表明 v0.23.5 仍处于高频验证阶段；发布说明未披露具体功能变更、破坏性变更或迁移要求。
- 今日讨论重点集中在 **Cron 外部 Worker 运行环境、hermes update 失败后的服务恢复、Kanban 并发限制、Docker 权限与 Provider 插件安全** 等生产稳定性问题。
- 已有多项长期 Cron 依赖缺失问题被关闭，且 PR [#134073](https://github.com/NousResearch/hermes-agent/pull/134073) 已明确以依赖环境解释器启动外部 Worker，修复路径已形成。
- 综合判断：**活跃度偏高、修复投入集中，但 P1 问题仍较多，发布质量尚未完全收敛**；当前健康度可评为“中高，但存在升级与调度链路的稳定性风险”。

---

## 2. 版本发布

### Hermes Agent v0.23.5 Canary

项目于 11 月 29 日连续发布两个 canary 构建：

1. [canary.20261129T064533Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T064533Z-v0.23.5)
2. [canary.20261129T161541Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T161541Z-v0.23.5)

#### 发布内容与影响

根据今日提交记录，v0.23.5 相关开发主要集中在：

- 修复 `hermes update` 在代码替换成功、依赖安装失败后导致 Gateway 停止且错误返回成功的问题：
  [#161714](https://github.com/NousResearch/hermes-agent/pull/161714)
- 修复 Cron 外部 Worker 未使用依赖环境解释器，导致 `ModuleNotFoundError: ruamel`、定时任务全部失败的问题：
  [#134073](https://github.com/NousResearch/hermes-agent/pull/134073)
- 修复 Webhook Cron 路由在托管 Gateway 中丢失 `extra_prompt` 事件上下文：
  [#141519](https://github.com/NousResearch/hermes-agent/issues/141519)
- 改进 Anthropic Prompt Cache 断点，为上下文引擎的稳定部分设置独立 breakpoint：
  [#161715](https://github.com/NousResearch/hermes-agent/pull/161715)
- 增强 Windows 桌面分发，包括签名单架构 `.msixbundle` 和确定性 `uv-cache.hpkg`：
  [#161709](https://github.com/NousResearch/hermes-agent/pull/161709)、[#161706](https://github.com/NousResearch/hermes-agent/pull/161706)
- 修复 Anthropic OAuth 流式工具调用未映射回注册工具名的问题：
  [#156118](https://github.com/NousResearch/hermes-agent/pull/156118)

#### 破坏性变更

- 提供的 Release 信息中**未明确列出破坏性变更**。
- Cron Worker 启动方式由裸 `sys.executable` 转向依赖环境解释器，属于运行时行为修复，但可能影响依赖自定义启动路径或自行注入 `PYTHONPATH` 的部署方式。
- `execute_code` 暴露只读 MCP 工具的设计默认关闭，启用前需单独评估权限边界：
  [#98615](https://github.com/NousResearch/hermes-agent/pull/98615)

#### 迁移注意事项

1. **Cron / Webhook 部署**：升级后应检查外部 Worker 是否确实使用 Hermes 依赖环境，并验证 `ruamel` 等依赖可导入。
2. **Gateway 节点**：建议验证更新失败场景下 Gateway 能自动恢复，而不会保持停止状态。
3. **Python 版本**：虽然项目声明支持 Python 3.11–3.14，但今日仍有 Python 3.11/3.12 导入失败报告：
   [#160188](https://github.com/NousResearch/hermes-agent/issues/160188)
4. **Docker 用户模型**：升级前需检查数据目录所有权，避免 root 与 uid 10000 混用引发重启循环：
   [#159960](https://github.com/NousResearch/hermes-agent/issues/159960)

---

## 3. 项目进展

### 3.1 关键稳定性修复推进

#### Cron 外部 Worker 运行环境修复

Cron 外部 Worker 的依赖缺失是今日最集中的问题簇，多个重复 Issue 已关闭：

- [#122529](https://github.com/NousResearch/hermes-agent/issues/122529)
- [#124279](https://github.com/NousResearch/hermes-agent/issues/124279)
- [#125689](https://github.com/NousResearch/hermes-agent/issues/125689)
- [#125820](https://github.com/NousResearch/hermes-agent/issues/125820)
- [#126183](https://github.com/NousResearch/hermes-agent/issues/126183)
- [#126609](https://github.com/NousResearch/hermes-agent/issues/126609)
- [#129235](https://github.com/NousResearch/hermes-agent/issues/129235)

对应修复路径已从多种尝试收敛到让 Worker 使用依赖环境解释器：

- [#134073](https://github.com/NousResearch/hermes-agent/pull/134073)：使用依赖 venv 解释器运行 restart-safe external worker
- [#129915](https://github.com/NousResearch/hermes-agent/pull/129915)：重放安装阶段子进程运行时配方
- [#126662](https://github.com/NousResearch/hermes-agent/pull/126662)：重新固定 PM 选择的 site-packages
- [#124080](https://github.com/NousResearch/hermes-agent/pull/124080)：为 store Python Worker 加载依赖
- [#123041](https://github.com/NousResearch/hermes-agent/pull/123041)：修正安装器发布给 Cron/Kanban 子进程的启动器
- [#122536](https://github.com/NousResearch/hermes-agent/pull/122536)：移除 `ruamel.yaml` 依赖上错误的 Python 版本 marker

**进展评价：**问题已从多个重复报告收敛到统一启动模型，属于实质性进展；但仍需回归验证源码安装、PM/store 安装、systemd 托管 Gateway 和 Webhook Cron 等不同安装形态。

#### 升级失败后的 Gateway 恢复

- PR [#161714](https://github.com/NousResearch/hermes-agent/pull/161714) 修复代码已替换但依赖步骤失败时 Gateway 保持停止的问题。
- 对应 Issue [#145470](https://github.com/NousResearch/hermes-agent/issues/145470) 指出旧行为会静默造成消息机器人与 Cron 中断，并且命令仍退出 0。

**进展评价：**这是面向生产无人值守场景的关键修复；若合入，将显著降低更新失败导致的长期停机风险。

#### Webhook Cron 上下文传递

- Issue [#141519](https://github.com/NousResearch/hermes-agent/issues/141519) 已关闭：托管 Gateway 的 `cron_job` Webhook 路由在交接给外部 Worker 前丢失 `extra_prompt`。
- 修复确保渲染后的事件上下文能够随任务进入 Worker。

### 3.2 Desktop 与 Windows 分发继续完善

- Windows 签名单架构 `.msixbundle`：
  [#161709](https://github.com/NousResearch/hermes-agent/pull/161709)
- 将 Windows `uv-cache` 打包为确定性 `uv-cache.hpkg`：
  [#161706](https://github.com/NousResearch/hermes-agent/pull/161706)
- Desktop BotFace 时钟在隐藏容器下仍保持运行：
  [#161698](https://github.com/NousResearch/hermes-agent/pull/161698)
- Anthropic OAuth 流式工具名称修复：
  [#156118](https://github.com/NousResearch/hermes-agent/pull/156118)

### 3.3 插件生态持续扩展

- `kanzo-board` 目录版本更新至 0.1.3：
  [#161713](https://github.com/NousResearch/hermes-agent/pull/161713)
- `hermes-chat-share` 更新至 1.2.1：
  [#161695](https://github.com/NousResearch/hermes-agent/pull/161695)
- Hireko 插件版本 pin 更新：
  [#161696](https://github.com/NousResearch/hermes-agent/pull/161696)
- 新增 Android Pilot 插件目录：
  [#161697](https://github.com/NousResearch/hermes-agent/pull/161697)

### 3.4 整体推进程度

今日共出现 **14 条已合并或关闭 PR**，其中多项直接处理 Cron、安装更新和 Worker 启动等核心链路。综合看，项目在以下方向明显前进：

- 安装更新可靠性；
- 定时任务运行环境；
- 桌面端跨平台分发；
- Provider / Plugin 兼容性；
- MCP 与 Anthropic 工具调用稳定性。

但 **36 条 PR 仍待处理**，且 P1 安全与稳定性问题尚有未闭环项，因此暂不能判断 v0.23.5 已达到全面稳定状态。

---

## 4. 社区热点

### 4.1 Cron Worker 丢失依赖：今日最大热点

相关 Issue 获得最高评论量：

- [#122529](https://github.com/NousResearch/hermes-agent/issues/122529) — 17 条评论
- [#124279](https://github.com/NousResearch/hermes-agent/issues/124279) — 6 条评论
- [#125689](https://github.com/NousResearch/hermes-agent/issues/125689) — 6 条评论
- [#125820](https://github.com/NousResearch/hermes-agent/issues/125820) — 4 条评论
- [#126183](https://github.com/NousResearch/hermes-agent/issues/126183) — 4 条评论
- [#126609](https://github.com/NousResearch/hermes-agent/issues/126609) — 4 条评论
- [#129235](https://github.com/NousResearch/hermes-agent/issues/129235) — 4 条评论

**社区诉求：**

- 用户需要升级后 Cron 继续可靠运行，而不是静默中断；
- 托管安装、源码安装和不同 Python 启动方式必须使用一致依赖环境；
- 故障需要可诊断，而不是只看到“Worker 在 ownership acknowledgement 前退出”；
- 修复应避免仅靠 `PYTHONPATH` 拼接，形成可维护的子进程启动协议。

**信号：**这是今日最具共识的生产级痛点，且已有对应修复 PR。

### 4.2 Desktop 双列聊天气泡布局

- [#41302](https://github.com/NousResearch/hermes-agent/issues/41302) — 9 条评论、4 个赞

用户希望 Desktop 聊天支持用户消息和助手消息左右对齐的双列气泡，并提供开关保留旧布局。

**背后诉求：**

- 提升长对话中的角色辨识度；
- 兼顾紧凑模式与既有用户习惯；
- 适合作为设置项，而非强制改变现有 UI。

### 4.3 Kanban 并发上限无法动态生效

- [#148006](https://github.com/NousResearch/hermes-agent/issues/148006) — 6 条评论
- [#143222](https://github.com/NousResearch/hermes-agent/issues/143222) — 6 条评论

前者指出 `kanban.max_in_progress` 修改后必须重启 Gateway，而重启会中断正在执行的卡片；后者指出 Dashboard `/dispatch` 绕过并发上限。

**背后诉求：**

- 配置变更应在下一次调度 tick 生效；
- 所有调度入口必须执行同一并发限制；
- 运维调参不应以杀死正在运行的任务为代价。

### 4.4 Anthropic OAuth 凭据被环境变量覆盖

- [#140998](https://github.com/NousResearch/hermes-agent/issues/140998) — 5 条评论

用户报告 `ANTHROPIC_API_KEY` 在每次重试时覆盖凭据池中选中的 OAuth 凭据，形成持续的 HTTP 400 循环。

**背后诉求：**

- 明确环境变量与 OAuth 凭据池的优先级；
- 重试应保持同一认证上下文；
- 避免认证配置导致无限重试和额外费用。

### 4.5 Desktop 会话跨 Backend 泄漏

- [#149508](https://github.com/NousResearch/hermes-agent/issues/149508) — 3 条评论

切换 Backend 后，属于 Backend A 的运行中会话仍显示在 Backend B 的会话列表中。

**背后诉求：**

- 会话列表必须按真实运行 Backend 过滤；
- 切换视图时不能制造“会话存在于当前后端”的错觉；
- 运行状态和会话归属需要一致的数据源。

### 4.6 功能与架构讨论

- Telegram `clarify` 按钮直接显示选项文本：
  [#40259](https://github.com/NousResearch/hermes-agent/issues/40259)
- 有界 Session Transcript 读取 API：
  [#152977](https://github.com/NousResearch/hermes-agent/issues/152977)
- 统一并发配置块：
  [#161694](https://github.com/NousResearch/hermes-agent/issues/161694)
- 从重复失败模式生成可审查、可执行的规则：
  [#161623](https://github.com/NousResearch/hermes-agent/issues/161623)

这些 Issue 显示用户需求正从单点 UI 改进，扩展到**会话数据 API、任务治理、交互可读性和长期自治运维**。

---

## 5. Bug 与稳定性

### P1 / 严重

| 问题 | 影响 | 状态 |
|---|---|---|
| [Cron 外部 Worker 丢失 site-packages，`ModuleNotFoundError: ruamel`](https://github.com/NousResearch/hermes-agent/issues/122529) | 所有 Cron 任务可能静默失败 | 多个重复 Issue 已关闭；已有 [fix PR #134073](https://github.com/NousResearch/hermes-agent/pull/134073) |
| [hermes update 依赖阶段失败后 Gateway 停止，但命令退出 0](https://github.com/NousResearch/hermes-agent/issues/145470) | 消息机器人、Cron 和定时服务静默停机 | 已有 [fix PR #161714](https://github.com/NousResearch/hermes-agent/pull/161714) |
| [Anthropic 环境变量覆盖 OAuth 凭据并形成 400 循环](https://github.com/NousResearch/hermes-agent/issues/140998) | 模型请求持续失败，可能触发无限重试 | 暂无明确 fix PR |
| [Docker 升级后 root-owned install.lock 与 uid 10000 冲突](https://github.com/NousResearch/hermes-agent/issues/159960) | 容器持续重启，报告 382 次 / 3.6 小时 | 暂无明确 fix PR |
| [并发 Provider 插件扫描可能删除 Provider](https://github.com/NousResearch/hermes-agent/issues/160126) | Provider 显示为 Unknown，需重启恢复 | 暂无明确 fix PR |
| [Python 3.11/3.12 下 `threading.Lock | None` 导致 Worker 导入失败](https://github.com/NousResearch/hermes-agent/issues/160188) | 所有 Gateway-managed Worker 可能在导入期崩溃 | 暂无明确 fix PR |
| [Gateway 可能用错误 profile 的 Docker volumes 创建沙箱](https://github.com/NousResearch/hermes-agent/issues/161409) | 多 Profile 环境可能发生配置串用和数据边界风险 | 暂无明确 fix PR；安全问题 |
| [Docker 升级后锁文件导致重启循环](https://github.com/NousResearch/hermes-agent/issues/159960) | 部署不可用、资源持续消耗 | 暂无明确 fix PR |

### P2 / 较高

| 问题 | 影响 | 状态 |
|---|---|---|
| [Dashboard `/dispatch` 绕过 Kanban 并发上限](https://github.com/NousResearch/hermes-agent/issues/143222) | 一次人工操作可启动过量任务 | 暂无明确 fix PR |
| [Kanban 配置变更必须重启 Gateway](https://github.com/NousResearch/hermes-agent/issues/148006) | 动态调参与任务连续性冲突 | 暂无明确 fix PR |
| [硬命令守卫误判双引号内 `$(grep/rg/sort)`](https://github.com/NousResearch/hermes-agent/issues/70838) | 合法的只读命令被阻止 | 暂无明确 fix PR |
| [Dashboard 切换模型时同步探针阻塞事件循环 81 秒](https://github.com/NousResearch/hermes-agent/issues/161543) | WebSocket 断开、界面长时间卡死 | 暂无明确 fix PR |
| [Desktop 跨 Backend 显示错误会话](https://github.com/NousResearch/hermes-agent/issues/149508) | 会话归属错误、用户可能误操作 | 暂无明确 fix PR |
| [Kanban 清理扫描保留的 `_archived` 目录](https://github.com/NousResearch/hermes-agent/issues/160064) | 已完成任务工作区无法回收 | 暂无明确 fix PR |
| [`hermes_time` 时区缓存不重置](https://github.com/NousResearch/hermes-agent/issues/54260) | Cron 持续使用旧时区直至重启 | 暂无明确 fix PR |
| [Anthropic OAuth 流式工具名未映射](https://github.com/NousResearch/hermes-agent/issues/156118) | 流式期间展示或执行错误工具名 | 已有 [fix PR #156118](https://github.com/NousResearch/hermes-agent/pull/156118) |

### P3 / 一般

- Desktop MTP 缩写显示错误：
  [#161666](https://github.com/NousResearch/hermes-agent/issues/161666)
- Desktop “Messaging Clear” 图标缺少屏幕阅读器可访问名称：
  [#160237](https://github.com/NousResearch/hermes-agent/issues/160237)
- MCP 重连退避指数溢出：
  [#159560](https://github.com/NousResearch/hermes-agent/pull/159559)

### 稳定性判断

今日问题集中在四类：

1. **安装与升级生命周期**：子进程解释器、依赖目录、锁文件权限；
2. **后台自治任务**：Cron、Webhook、Kanban 并发与时区；
3. **多 Profile / 多 Backend 隔离**：配置串用、会话错位；
4. **异步与 UI 响应性**：模型切换阻塞事件循环。

其中 Cron 依赖问题已有较完整修复链，但 Docker 权限、Provider 插件竞态、Python 版本兼容和多 Profile Docker 隔离仍缺少明确修复 PR，是近期稳定性短板。

---

## 6. 功能请求与路线图信号

### 6.1 高概率进入近期版本

#### Desktop 双列聊天气泡

- 需求：[#41302](https://github.com/NousResearch/hermes-agent/issues/41302)
- 已有较高关注度，采用可选开关，交互边界清晰，**较适合作为 Desktop 小版本功能迭代**。

#### Telegram Clarify 按钮显示选项文本

- 需求：[#40259](https://github.com/NousResearch/hermes-agent/issues/40259)
- 直接改善移动端可读性，且改动范围集中，**适合近期实现**。

#### Kanban 并发上限动态读取与统一执行

- 需求：
  [#148006](https://github.com/NousResearch/hermes-agent/issues/148006)、
  [#143222](https://github.com/NousResearch/hermes-agent/issues/143222)
- 两者共同指向调度器一致性问题，可能被合并为同一修复：**统一读取配置并确保所有入口执行上限**。

#### Windows 单架构 MSIX Bundle

- PR：[#161709](https://github.com/NousResearch/hermes-agent/pull/161709)
- 配套缓存打包 PR：
  [#161706](https://github.com/NousResearch/hermes-agent/pull/161706)
- 已进入实现阶段，**可能随下一次 Windows 分发版本进入发布周期**。

### 6.2 中期规划信号

#### 统一并发配置块

- 需求：[#161694](https://github.com/NousResearch/hermes-agent/issues/161694)
- 希望用一个 operator intent 派生 Kanban、Session、Delegation 并发上限，同时保留各执行点校验。
- 这符合项目正在加强的“后台任务治理”方向，但需先统一不同模块的配置语义，**更可能进入后续版本**。

#### Session Transcript 有界读取 API

- 需求：[#152977](https://github.com/NousResearch/hermes-agent/issues/152977)
- 插件正在推动从私有 `SessionDB._conn` 转向公开 API，属于生态基础设施，**适合作为兼容性增强近期推进**。

#### 重复失败模式转化为可执行规则

- RFC：[#161623](https://github.com/NousResearch/hermes-agent/issues/161623)
- 提议先做 opt-in、read-only 插件，汇总无人值守审批中断并建议 `approvals.deny` 规则。
- 该方案风险较低且可独立发布，**具备作为实验性插件进入目录的可能**。

### 6.3 暂不确定

#### 只读 MCP 工具暴露给 `execute_code`

- PR：[#98615](https://github.com/NousResearch/hermes-agent/pull/98615)
- 默认关闭并受会话可见性与 `readOnlyHint` 限制，方向合理，但涉及安全边界，标记为 `needs-decision`，**不宜在未完成安全审查前进入稳定版本**。

---

## 7. 用户反馈摘要

### 7.1 核心痛点

1. **升级与安装不可靠是当前最突出负反馈**
   - Cron Worker 因依赖环境不一致而整体失效：
     [#122529](https://github.com/NousResearch/hermes-agent/issues/122529)
   - 更新失败后 Gateway 停止：
     [#145470](https://github.com/NousResearch/hermes-agent/issues/145470)
   - Docker 权限冲突导致重启循环：
     [#159960](https://github.com/NousResearch/hermes-agent/issues/159960)

   用户期待的共同标准是：**安装成功、升级成功、后台任务不中断、失败时明确报错且可自动恢复**。

2. **配置变更需要即时生效**
   - Kanban 并发参数必须重启：
     [#148006](https://github.com/NousResearch/hermes-agent/issues/148006)
   - 时区缓存直到重启才更新：
     [#54260](https://github.com/NousResearch/hermes-agent/issues/54260)

   用户希望配置系统具备热更新能力，而不以中断工作为代价。

3. **多 Profile / 多 Backend 隔离仍不可靠**
   - Docker volumes 可能来自错误 Profile：
     [#161409](https://github.com/NousResearch/hermes-agent/issues/161409)
   - 会话可能显示在错误 Backend：
     [#149508](https://github.com/NousResearch/hermes-agent/issues/149508)

   这不仅是体验问题，也涉及用户对 Profile 数据边界和会话真实性的信任。

4. **工具与命令安全策略需要兼顾可用性**
   - 只读命令替换被误判：
     [#70838](https://github.com/NousResearch/hermes-agent/issues/70838)
   - 重复失败模式自动转化为拒绝规则的需求：
     [#161623](https://github.com/NousResearch/hermes-agent/issues/161623)

   用户需要安全护栏，但不希望规则基于模糊字符串判断而频繁阻断合法工作。

5. **Desktop 和消息渠道的交互细节仍需完善**
   - 双列气泡布局：
     [#41302](https://github.com/NousResearch/hermes-agent/issues/41302)
   - Telegram 选项按钮可读性：
     [#40259](https://github.com/NousResearch/hermes-agent/issues/40259)
   - 模型切换造成 81 秒阻塞：
     [#161543](https://github.com/NousResearch/hermes-agent/issues/161543)

### 7.2 积极信号

- Windows 分发正在主动优化签名 Bundle、缓存布局和安装体验：
  [#161709](https://github.com/NousResearch/hermes-agent/pull/161709)、[#161706](https://github.com/NousResearch/hermes-agent/pull/161706)
- Anthropic OAuth 流式工具调用问题已有明确修复：
  [#156118](https://github.com/NousResearch/hermes-agent/pull/156118)
- 插件生态持续扩展，Android Pilot、聊天分享、Kanban 看板均有新提交：
  [#161697](https://github.com/NousResearch/hermes-agent/pull/161697)、[#161695](https://github.com/NousResearch/hermes-agent/pull/161695)、[#161713](https://github.com/NousResearch/hermes-agent/pull/161713)
- Cron 依赖缺失的大量重复报告被集中关闭，表明维护者已开始做**根因归并而非继续逐条补丁**。

---

## 8. 待处理积压

### 8.1 高优先级长期问题

#### Kanban 并发治理尚未闭环

- [#143222](https://github.com/NousResearch/hermes-agent/issues/143222)
- [#148006](https://github.com/NousResearch/hermes-agent/issues/148006)
- [#161694](https://github.com/NousResearch/hermes-agent/issues/161694)

三者分别涉及上限绕过、热更新和统一配置。若继续分别处理，容易形成配置与执行点不一致，应由维护者明确统一设计和责任边界。

#### Anthropic OAuth 优先级与重试语义

- [#140998](https://github.com/NousResearch/hermes-agent/issues/140998)
- [#156118](https://github.com/NousResearch/hermes-agent/pull/156118)

流式工具名已有修复，但环境变量覆盖 OAuth 凭据的问题仍开放。建议同步审查 Provider 凭据池、进程环境注入和重试策略。

#### Docker 多 Profile 隔离

- [#161409](https://github.com/NousResearch/hermes-agent/issues/161409)

这是刚于 11 月 29 日出现的新安全类报告，且描述环境为单 Gateway 托管 7 个 Profile。虽然评论数不高，但潜在影响高于普通 UI Bug，应尽快复现并验证 `terminal.docker_volumes` 的配置解析时机与作用域。

### 8.2 安装与升级积压

- Docker root / uid 10000 锁文件冲突：
  [#159960](https://github.com/NousResearch/hermes-agent/issues/159960)
- Python 3.11/3.12 Worker 导入失败：
  [#160188](https://github.com/NousResearch/hermes-agent/issues/160188)
- `hermes update` 失败恢复：
  [#145470](https://github.com/NousResearch/hermes-agent/issues/145470)，已有
  [#161714](https://github.com/NousResearch/hermes-agent/pull/161714)

这些问题均直接影响声明支持环境或无人值守部署，应在 v0.23.5 稳定推广前建立跨安装形态回归矩阵。

### 8.3 较长周期功能与兼容性问题

- Desktop 双列聊天布局，6 月创建且仍有 9 条评论：
  [#41302](https://github.com/NousResearch/hermes-agent/issues/41302)
- Telegram Clarify 按钮文本，6 月创建：
  [#40259](https://github.com/NousResearch/hermes-agent/issues/40259)
- `/model` 展示未配置 Provider / Model：
  [#6799](https://github.com/NousResearch/hermes-agent/issues/6799)
- `hermes_time` 时区缓存：
  [#54260](https://github.com/NousResearch/hermes-agent/issues/54260)
- 硬命令守卫误判：
  [#70838](https://github.com/NousResearch/hermes-agent/issues/70838)
- Session Transcript 公共 API：
  [#152977](https://github.com/NousResearch/hermes-agent/issues/152977)

这些 Issue 创建时间较长，虽然未必无人响应，但说明需求已进入“长期挂起”区间。维护者应给出明确路线：纳入近期版本、拆分实施，或关闭并说明替代方案。

---

## 结论

Hermes Agent 今日处于**高吞吐修复与发布验证阶段**。Cron、升级恢复、Windows 分发和 Anthropic 工具调用已有明显推进，但 Docker 权限、Python 版本兼容、Provider 插件竞态及多 Profile 隔离仍是高风险事项。

建议下一阶段优先顺序：

1. 合并并回归验证 [#161714](https://github.com/NousResearch/hermes-agent/pull/161714) 与 [#134073](https://github.com/NousResearch/hermes-agent/pull/134073)；
2. 为 [#160188](https://github.com/NousResearch/hermes-agent/issues/160188)、[#159960](https://github.com/NousResearch/hermes-agent/issues/159960)、[#160126](https://github.com/NousResearch/hermes-agent/issues/160126) 建立阻断发布修复；
3. 对 [#161409](https://github.com/NousResearch/hermes-agent/issues/161409) 进行多 Profile Docker 隔离安全审查；
4. 统一 Kanban 并发配置、热更新和所有 Dispatch 入口的约束；
5. 为 Cron 覆盖源码安装、PM/store 安装、systemd Gateway、Webhook 和 Docker 的回归测试矩阵。

**综合项目健康度：中高（约 7/10）。** 活跃度、响应速度和修复收敛情况良好，但 v0.23.5 在正式大规模推广前，仍应重点验证安装升级和后台 Worker 链路。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

过去24小时无活动。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*