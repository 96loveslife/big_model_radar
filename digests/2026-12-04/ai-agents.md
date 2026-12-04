# OpenClaw 生态日报 2026-12-04

> Issues: 500 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-04 00:38 UTC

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

**日期：2026-12-04**  
**数据范围：过去 24 小时**  
**数据源：** [OpenClaw GitHub 仓库](https://github.com/openclaw/openclaw)

---

## 一、今日速览

过去 24 小时 OpenClaw 社区保持极高活跃度：共更新 **500 条 Issues**（403 条新开或活跃、97 条关闭）和 **500 条 PRs**（256 条待合并、244 条已合并或关闭），另有 **1 个新版本 v2026.12.2** 发布。  
当前主要矛盾仍是 **Gateway 稳定性、升级可靠性和会话状态一致性**：包括 SQLite/WAL 异常、内存与 CPU 溢出、插件捕获阻塞主线程，以及更新过程中长时间停服或迁移失败。  
PR 侧继续集中在可用性和可靠性修复，包括本地模型错误提示、证书配对码、Discord 进度展示、Doctor 修复流程、移动端会话同步和 Agent 子代理生命周期。  
项目整体呈现“**高吞吐修复中，但核心稳定性债务仍较重**”的状态：大量问题已有明确复现或 PR，但仍有不少 P0/P1 问题缺少新修复 PR，且部分设计决策与维护者评审尚未完成。

---

## 二、版本发布

### [v2026.12.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2)

本次发布的重点是让更新流程在 **磁盘空间紧张、服务账户安装和插件迁移**等场景下更可靠：

- 原地更新不再要求复制完整的状态数据，降低小磁盘设备升级失败的风险。
- 插件安全公告不再阻塞更新流程的最终完成。
- 服务账户安装增加更安全的文件所有权指导，降低以服务账户运行时因权限错误导致启动失败的可能性。
- 相关变更包括 **#207448、#207563、#207640、#21025** 等。

#### 破坏性变更与迁移注意事项

从当前 Release 说明看，**未明确列出面向用户的破坏性 API 变更**，但涉及更新状态目录和插件迁移逻辑，升级前仍建议：

1. 对 `state/`、Agent 数据库及插件数据库做备份。
2. 确认服务账户对状态目录、插件目录拥有正确所有权和读写权限。
3. 升级后检查 Gateway 是否正常启动、插件是否完成迁移。
4. 对磁盘空间敏感设备预留足够临时空间，避免更新阶段再次触发空间不足。
5. 若使用 npm/systemd 等服务安装方式，重点检查服务日志中的权限与迁移告警。

> 版本虽已发布，但当前仍有多个与升级相关的开放 Issue，说明发布后的真实环境验证和迁移收敛仍需持续观察。

---

## 三、项目进展

### 3.1 今日重要合并/关闭 PR

由于给出的 PR 列表未提供精确合并时间与 diff，以下为过去 24 小时内**已合并或关闭、且对用户有直接价值**的代表项；具体状态可能继续变化。

#### 升级与 Gateway 可靠性

- [#203474 — 停止 Claude CLI 子代理超时后被模型回退机制重新启动](https://github.com/openclaw/openclaw/pull/203474)  
  修复 `runTimeoutSeconds` 到期后被误判为模型失败、进而触发回退并重新拉起 `claude-cli` 子进程的问题。这有助于避免重复执行和超时放大。

- [#191159 — 停止 exec completion 唤醒改写 Prompt Cache](https://github.com/openclaw/openclaw/pull/191159)  
  针对工具执行完成后系统唤醒导致会话前缀被重写的问题。该 PR 标记为安全敏感改动且需维护者评审，反映当前 Prompt Cache 稳定性仍是重点。

- [#211818 — Gateway 重启后仍可读取 Agent spill 文件](https://github.com/openclaw/openclaw/pull/211818)  
  解决工具输出过大时产生的大文件在 Gateway 重启或高频使用后无法继续读取的问题，避免长任务因临时文件不可访问而中断。

- [#211635 — 允许 Doctor 跳过损坏结果并继续修复其他会话](https://github.com/openclaw/openclaw/pull/211635)  
  当 Doctor 在迁移会话时遇到无法读取的重复结果，不再停止整个修复流程，而是尽可能继续处理其他正常会话。

- [#202035 — Doctor 检查按 Agent 配置的 Docker Sandbox](https://github.com/openclaw/openclaw/pull/202035)  
  扩展 Doctor 的检查范围，使按 Agent 配置的 sandbox 镜像或容器问题能够被诊断，减少“Doctor 显示正常、实际任务运行失败”的情况。

#### 会话、身份与权限

- [#211660 — Profile 合并后保留会话访问权](https://github.com/openclaw/openclaw/pull/211660)  
  修复邀请用户合并到已有账户后，共享会话从侧边栏消失、旧 Profile 的 mention 丢失等问题。该改动涉及安全敏感路径。

- [#211855 — 无 requester 的插件子代理从被唤醒会话运行](https://github.com/openclaw/openclaw/pull/211855)  
  避免插件发起的子代理运行错误继承 Agent 主会话的 controller/requester 关系，改善多 Agent 环境中的执行归属和会话隔离。

- [#211856 — 在频道准入阶段判定模型策略拒绝](https://github.com/openclaw/openclaw/pull/211856)  
  将 `modelPolicy` 冲突从模型选择阶段的模糊失败提前到频道准入阶段，有望减少无效模型请求和错误消息。

- [#191159](https://github.com/openclaw/openclaw/pull/191159) 与 [#192245 — 保留原生子代理完成结果后的继续执行指引](https://github.com/openclaw/openclaw/pull/192245)  
  后者修复原生 Codex 子代理完成后，独立父进程没有收到结果对比及继续工作指引的问题，直接关系到 Agent 任务能否正确续跑。

#### 用户体验与客户端

- [#211857 — 从 Claude Code 切换后重新打开长 ACP 对话](https://github.com/openclaw/openclaw/pull/211857)  
  修复跨模型后重新打开多页 ACP 会话失败的问题。

- [#211865 — iPhone 分享页不再重建已删除的聊天](https://github.com/openclaw/openclaw/pull/211865)  
  当目标聊天已在其他设备删除时，分享页会清理失效目标，避免用户发送链接后意外创建一条空的新会话。

#### 平台与集成

- [#211869 — 恢复 Gemini API Key 对 Gemini 4 Neon/Carbon 的访问](https://github.com/openclaw/openclaw/pull/211869)  
  修复 2026.12.1 引入的模型路由回归，纯 API Key 用户不再被错误要求订阅权限。

- [#211867 — 修复 Android 归档聊天删除测试](https://github.com/openclaw/openclaw/pull/211867)  
  修正测试等待错误列表导致的超时，属于测试稳定性改进。

### 3.2 项目整体推进判断

- **功能面：** 本日 PR 主要是修复和一致性增强，没有显示大型旗舰功能落地。
- **稳定性面：** 已关闭 PR 覆盖 Agent 超时回退、Doctor、SQLite 会话修复、插件子代理、Prompt Cache 等关键链路。
- **工程面：** 多个 PR 已带复现证明、截图或明确影响说明，Issue-to-PR 追踪质量较高。
- **风险面：** 仍有大量开放 PR，256 条待合并；其中一些涉及会话状态、安全兼容和自动化，必须控制合并顺序并增加回归测试。

---

## 四、社区热点

### 4.1 高讨论度 Issues

| 热度 | Issue | 讨论焦点 |
|---|---|---|
| 110 条评论 | [#204775 — prepared-release 更新路径设计](https://github.com/openclaw/openclaw/issues/204775) | 社区要求更新流程具备清晰的状态模型、所有权规则、失败恢复和回滚能力。当前标签显示仍需产品决策。 |
| 89 条评论 | [#160959 — 大型外部插件捕获阻塞 Gateway 数分钟](https://github.com/openclaw/openclaw/issues/160959) | 插件包或依赖树较大时，插件生成捕获同步占用 Gateway 事件循环，构成 P0 级可用性风险。 |
| 45 条评论 | [#164294 — SQLite WAL 自动 checkpoint 长期被阻塞](https://github.com/openclaw/openclaw/issues/164294) | Gateway 自带 reader 阻止 WAL checkpoint，可能导致数据库文件持续膨胀和 checkpoint 无法完成。 |
| 34 条评论 | [#150635 — 短期记忆达到 512 条后 nightly dreaming 不再晋升](https://github.com/openclaw/openclaw/issues/150635) | 暴露记忆保留、召回与长期记忆晋升之间的容量策略冲突，可能影响个性化学习效果。 |
| 31 条评论 | [#192547 — 降低受限 ARM64 主机 Gateway 启动内存](https://github.com/openclaw/openclaw/issues/192547) | 1 GiB 限额下 Gateway 虽能启动，却在首次模型响应前 OOM，反映边缘设备部署仍有较高门槛。 |
| 23 条评论 | [#196199 — Codex helper 完成后父任务无法恢复](https://github.com/openclaw/openclaw/issues/196199) | 自 2026.10.10 起，Codex 子 helper 偶发无法唤醒父 Agent，目标被暂停，影响长任务编排。 |
| 23 条评论 | [#126360 — 多 Agent 显式所有权下 AgentSelectionRequiredError 日志泛滥](https://github.com/openclaw/openclaw/issues/126360) | 全局 RPC、日志插件和系统 Agent turn 缺少明确 `agentId`，既污染日志，也暴露出 Agent 选择协议不完整。 |
| 23 条评论 | [#143017 — Prompt Cache 前缀被五种方式持续重写](https://github.com/openclaw/openclaw/issues/143017) | 生产抓包显示单次会话产生 2170 万 cache-write tokens，直接影响成本、延迟和缓存命中率。 |

### 4.2 高讨论度 PR

- [#211808 — 复用 URL 尾斜杠不同的自定义 Provider](https://github.com/openclaw/openclaw/pull/211808)  
  避免同一 Provider 被重复创建并导致默认模型配置漂移，属于配置一致性与用户信任修复。

- [#211524 — 展示本地模型服务器启动失败，而非泛化网络错误](https://github.com/openclaw/openclaw/pull/211524)  
  同时处理本地模型进程启动后立即退出、未就绪和回复中途死亡等情况，属于大型但高价值的可用性改进。

- [#211854 — 停止使用错误证书生成配对码](https://github.com/openclaw/openclaw/pull/211854)  
  修复 TLS 证书替换后自动重载关闭时，`openclaw qr` 仍按旧证书生成配对码的问题；该改动直接影响设备连接成功率。

- [#211622 — Discord 非提及消息也展示进度](https://github.com/openclaw/openclaw/pull/211622)  
  改善流式进度可见性，目前状态为“需要证明”，说明 Discord 行为验证仍是合并门槛。

- [#211041 — `sessions_send` 返回后保留 Claude CLI 聊天缓存](https://github.com/openclaw/openclaw/pull/211041)  
  防止单轮返回指令污染后续系统提示词并重写 Prompt Cache，属于性能和成本优化的关键候选。

- [#211674 — 从 @ mention 选择器邀请新成员](https://github.com/openclaw/openclaw/pull/211674)  
  旨在让共享会话中的参与者无需离开当前上下文即可邀请新成员；涉及身份、权限和共享会话安全，合并风险较高。

### 4.3 热点背后的共性诉求

1. **升级必须可预测：** 用户期待明确知道更新停在哪一步、失败是否可恢复、状态是否被回滚。
2. **Gateway 必须保持响应：** 大型插件、本地模型、Doctor 和记忆任务不应长时间阻塞主线程。
3. **会话不能丢：** 子代理完成、重启、Profile 合并和 Doctor 迁移都应保持会话连续性。
4. **错误信息必须可操作：** “网络错误”“连接错误”不足以区分端口拒绝、进程退出、模型策略拒绝和证书错误。
5. **缓存和成本必须可控：** 持续重写 Prompt Cache 已从性能问题升级为真实账单与延迟问题。

---

## 五、Bug 与稳定性

### P0 / 发布阻断级

1. **[#160959 — 大型插件捕获阻塞 Gateway](https://github.com/openclaw/openclaw/issues/160959)**  
   - 影响：启动或运行时卡顿数分钟，事件循环被阻塞。  
   - Fix PR：**当前未明确关联新 fix PR**；标签为 `no-new-fix-pr`，需尽快拆分插件发现与捕获为异步或后台流程。

2. **[#126821 — SQLite 重建后仍于 15–24 小时内损坏](https://github.com/openclaw/openclaw/issues/126821)**  
   - 影响：数据库损坏、Gateway 拒绝服务但不退出，属于严重数据与可用性风险。  
   - Fix PR：**未见明确关联 fix PR**，且被标记为无需新 PR，但 P0 级问题仍建议重新核验关闭策略。

3. **[#167406 — Windows MSIX 下 Codex 插件饿死 Gateway 主线程](https://github.com/openclaw/openclaw/issues/167406)**  
   - 影响：Gateway 启动就绪超时、严重卡顿。  
   - Fix PR：**未见明确关联 fix PR**。

4. **[#137177 — 企业微信内置插件无法安装](https://github.com/openclaw/openclaw/issues/137177)**  
   - 影响：内置插件无法安装，直接阻断渠道接入。  
   - Fix PR：**未见明确关联 fix PR**。

5. **[#194664 — Codex protected continuation 阻断后续对话](https://github.com/openclaw/openclaw/issues/194664)**  
   - 影响：会话无法接受后续消息或重试，属于用户工作流阻断。  
   - Fix PR：**未见明确关联 fix PR**。

### P1 / 高优先级

1. **[#196199 — Codex helper 完成后父 Agent 无法恢复](https://github.com/openclaw/openclaw/issues/196199)**  
   - 相关 PR：[#192245](https://github.com/openclaw/openclaw/pull/192245) 已修复“完成后保留继续执行指引”，但父任务唤醒恢复问题仍需确认完整覆盖。

2. **[#154812 — V8 堆外 RSS 持续增长导致 OOM](https://github.com/openclaw/openclaw/issues/154812)**  
   - 观察到 RSS 达 9.32 GiB，并伴随关闭超时。  
   - Fix PR：**未见明确关联 fix PR**。

3. **[#181662 — npm 更新期间 Gateway 停机约 19 分钟](https://github.com/openclaw/openclaw/issues/181662)**  
   - 与新版本的 prepared-release 更新方向直接相关。  
   - Fix PR：**未见明确关联 fix PR**；[#204775](https://github.com/openclaw/openclaw/issues/204775) 正在统一设计更新路径。

4. **[#167557 — 插件数据/设置迁移无法收敛](https://github.com/openclaw/openclaw/issues/167557)**  
   - Fix PR：**未见明确关联 fix PR**。

5. **[#194655 — 更新后插件 DB 迁移未完成，Gateway 停服](https://github.com/openclaw/openclaw/issues/194655)**  
   - Fix PR：**未见明确关联 fix PR**，应结合 v2026.12.2 的迁移调整重新验证。

6. **[#131768 — Android Talk 在工具调用或等待时断开](https://github.com/openclaw/openclaw/issues/131768)**  
   - Fix PR：**未见明确关联 fix PR**。

7. **[#125764 — Telegram 网络失败仅尝试一次即进入死信](https://github.com/openclaw/openclaw/issues/125764)**  
   - 公告和完成通知可能静默丢失。  
   - Fix PR：**未见明确关联 fix PR**。

8. **[#205202 — 2026.11.9→2026.11.10 更新被 legacy-main 迁移阻断](https://github.com/openclaw/openclaw/issues/205202)**  
   - Fix PR：**未见明确关联 fix PR**。

9. **[#166641 — `web_fetch` 冷回退同步捕获无关插件](https://github.com/openclaw/openclaw/issues/166641)**  
   - 与 [#160959](https://github.com/openclaw/openclaw/issues/160959) 指向同一根因：插件捕获不应阻塞 Gateway 主线程。  
   - Fix PR：**未见明确关联 fix PR**。

10. **[#170001 — Gateway 优雅重启后会话通道卡死](https://github.com/openclaw/openclaw/issues/170001)**  
    - 消息被消费但不会启动新 turn，直到收到跨会话 nudge。  
    - Fix PR：**未见明确关联 fix PR**。

### P2 / 重要但非立即阻断

- **[#164294 — WAL checkpoint 被进程内 reader 阻塞](https://github.com/openclaw/openclaw/issues/164294)**：需检查长事务 reader 生命周期和 WAL 增长。
- **[#150635 — 夜间记忆晋升被 512 条容量上限卡住](https://github.com/openclaw/openclaw/issues/150635)**：记忆检索和 dreaming 的容量策略需要统一。
- **[#192547 — ARM64 低内存环境启动后 OOM](https://github.com/openclaw/openclaw/issues/192547)**：可能需要延迟加载插件或模型运行时。
- **[#134993 — 大型 Skill/Agent  fleet 导致单核忙循环](https://github.com/openclaw/openclaw/issues/134993)**：文件发现任务需限频和缓存。
- **[#177210 — Webchat continuation 使用陈旧用户输入并产生重复回答](https://github.com/openclaw/openclaw/issues/177210)**：需要隔离 runtime-context 注入与真实用户请求。
- **[#141172 — 运行在首次 session commit 前终止会永久泄漏 `agent.run.started`](https://github.com/openclaw/openclaw/issues/141172)**：应保证 run 生命周期具有 finally/补偿逻辑。
- **[#155119 — 子代理最终回答丢失、重复 settle、deliveryStatus 永久 pending](https://github.com/openclaw/openclaw/issues/155119)**：直接关联子代理结果一致性。
- **[#177210](https://github.com/openclaw/openclaw/issues/177210) 与 [#194662 — 通知驱动唤醒虚构发送者并延长主会话](https://github.com/openclaw/openclaw/issues/194662)**：需要严格区分 human event 和 notification event。
- **[#182143 — memory search 的 sqlite-vec KNN 重复计算余弦距离](https://github.com/openclaw/openclaw/issues/182143)**：在约 650 向量索引上单次查询约 1.1 秒。
- **[#128140 — `memory_search` 工具固定 15 秒超时，但 CLI 可用](https://github.com/openclaw/openclaw/issues/128140)**：工具路径与 CLI 路径性能不一致。
- **[#154104 — Matrix E2EE 空闲时约 50% CPU、每分钟写入约 52 MB](https://github.com/openclaw/openclaw/issues/154104)**：疑似加密会话或轮询任务未正确休眠。
- **[#194655](https://github.com/openclaw/openclaw/issues/194655) 与 [#205202](https://github.com/openclaw/openclaw/issues/205202)**：建议作为 v2026.12.2 发布后升级回归验证重点。

---

## 六、功能请求与路线图信号

### 6.1 较可能进入下一版本

1. **自定义 Provider 配置归一化**  
   [#211808](https://github.com/openclaw/openclaw/pull/211808) 已实现 URL 尾斜杠复用，改动小、影响明确，较适合快速合并并进入补丁版本。

2. **本地模型失败提示优化**  
   [#211871](https://github.com/openclaw/openclaw/pull/211871) 和 [#211524](https://github.com/openclaw/openclaw/pull/211524) 直接改善 Ollama/本地模型排障体验，预计会合并；后者改动范围较大，可能进入下一补丁或小版本。

3. **Workboard 自动化解除绑定**  
   [#211839](https://github.com/openclaw/openclaw/pull/211839) 解决用户无法移除自动化关联的问题，改动小，具备快速发布价值。

4. **Google Gemini API Key 模型恢复**  
   [#211869](https://github.com/openclaw/openclaw/pull/211869) 属于 2026.12.1 回归修复，优先级高，可能作为紧急补丁进入下一版本。

5. **Transcript 组合重音搜索**  
   [#211862](https://github.com/openclaw/openclaw/pull/211862) 修复 Unicode 规范化差异导致 `résumé` 搜不到的问题，范围小，适合近期纳入。

6. **移动端会话和 UI 小修复**  
   - [#211865](https://github.com/openclaw/openclaw/pull/211865)：iOS 分享页清理失效聊天。  
   - [#211861](https://github.com/openclaw/openclaw/pull/211861)：Web UI 自动化按钮首次加载跳动。  
   - [#211867](https://github.com/openclaw/openclaw/pull/211867)：Android 归档聊天测试。  
   这些改动整体风险较低，可能集中进入后续维护版本。

### 6.2 仍需产品或安全决策

1. **Skill Workshop 超大 Session 上下文预算**  
   [#150238](https://github.com/openclaw/openclaw/issues/150238) 建议为 Experience Review 增加上下文预算或跳过策略。由于其目标是复用前台会话上下文，需权衡缓存复用、费用和审查完整性，短期内未必直接实现。

2. **集中化会话命名与子代理生命周期**  
   [#103067](https://github.com/openclaw/openclaw/issues/103067) 是长期架构议题，涉及跨渠道持久化和命名规范。更可能作为专项重构，而非单次补丁。

3. **受邀成员从 @ 选择器加入会话**  
   [#211674](https://github.com/openclaw/openclaw/pull/211674) 已进入 PR，但涉及会话授权、项目权限和邀请流程，预计需要完整安全评审后才可能发布。

4. **Guest 将会话移动到可用项目**  
   [#211669](https://github.com/openclaw/openclaw/pull/211669) 涉及角色权限判断，需确认“角色可使用项目”的授权模型后再合并。

5. **Telegram 原生骰子工具**  
   [#137110](https://github.com/openclaw/openclaw/issues/137110) 属于易实现的渠道增强，但仍被标记为需产品决策；可作为渠道功能小版本候选。

6. **Teams 动态解析 SharePoint Site**  
   [#136271](https://github.com/openclaw/openclaw/issues/136271) 能明显降低 Teams 文件上传配置成本，但需要 API 权限和异常回退设计，优先级取决于 Teams 活跃用户规模。

### 6.3 路线图信号总结

当前路线图呈现三条主线：

- **更新与状态管理工程化：** prepared release、迁移收敛、Doctor 修复、状态回滚。
- **Agent 运行可靠性：** 子代理完成恢复、模型策略准入、Prompt Cache 稳定性。
- **渠道和客户端体验：** Telegram/Discord/Teams、Android/iOS、Web UI 与 ACP。

相比新增大型功能，OpenClaw 当前更需要的不是继续扩张能力面，而是把已有 Agent、插件、记忆和更新机制在真实生产负载下做稳。

---

## 七、用户反馈摘要

### 7.1 主要真实痛点

1. **升级期间不可用是当前最集中的用户不滿点**  
   用户在 [#181662](https://github.com/openclaw/openclaw/issues/181662) 中指出，空闲主机上的更新仍让 Gateway 停机约 19 分钟；[#194655](https://github.com/openclaw/openclaw/issues/194655) 和 [#205202](https://github.com/openclaw/openclaw/issues/205202) 则反映迁移失败会让服务长期停住。  
   这意味着“版本已发布”并不等于用户能够顺利升级，发布说明应进一步明确升级前置条件、预期停机窗口和恢复方式。

2. **多 Agent/插件环境容易出现会话和目标“跑偏”**  
   [#196199](https://github.com/openclaw/openclaw/issues/196199)、[#155119](https://github.com/openclaw/openclaw/issues/155119)、[#126360](https://github.com/openclaw/openclaw/issues/126360) 显示，Codex helper 完成通知、显式 Agent ownership 和插件子代理之间仍存在归属与恢复不一致。用户真正担心的是长时间无人值守任务中断、重复执行或结果丢失。

3. **低配设备和大型工作区下 Gateway 容易失稳**  
   [#192547](https://github.com/openclaw/openclaw/issues/192547)、[#154812](https://github.com/openclaw/openclaw/issues/154812)、[#134993](https://github.com/openclaw/openclaw/issues/134993) 和 [#160959](https://github.com/openclaw/openclaw/issues/160959) 显示，用户不只在普通桌面环境运行 OpenClaw，也广泛用于 ARM64 NAS、小内存主机和大型 Skill/Agent fleet。同步插件扫描与高内存占用正在成为实际部署瓶颈。

4. **消息可靠性是渠道用户的核心要求**  
   [#125764](https://github.com/openclaw/openclaw/issues/125764) 的 Telegram 单次失败即死信会让公告和完成通知静默消失；[#177210](https://github.com/openclaw/openclaw/issues/177210) 的重复回答和 [#131768](https://github.com/openclaw/openclaw/issues/131768) 的 Android Talk 掉线都说明“请求被接受”与“消息真正送达”之间缺少可靠确认。

5. **记忆功能存在“CLI 正常、Agent 工具失败”的体验割裂**  
   [#128140](https://github.com/openclaw/openclaw/issues/128140) 与 [#182143](https://github.com/openclaw/openclaw/issues/182143) 显示，用户能够接受一定等待，但无法接受工具接口固定超时或同一索引查询慢至约一秒。

### 7.2 积极反馈与改进方向

- 用户认可 **OpenClaw 已经能承担复杂的长期 Agent 工作**，并持续提交环境、CPU profile、数据库检查和流量抓包数据，帮助定位回归。
- [#160959](https://github.com/openclaw/openclaw/issues/160959)、[#143017](https://github.com/openclaw/openclaw/issues/143017) 和 [#154812](https://github.com/openclaw/openclaw/issues/154812) 提供了较强的量化证据，表明社区具备较好的问题复现能力。
- 近期 PR 明显围绕用户可感知的小摩擦展开，例如 **[#211808](https://github.com/openclaw/openclaw/pull/211808)、[#211854](https://github.com/openclaw/openclaw/pull/211854)、[#211871](https://github.com/openclaw/openclaw/pull/211871)、[#211839](https://github.com/openclaw/openclaw/pull/211839)**，说明维护方向正在从“功能堆叠”转向“减少配置困惑和排障成本”。
- 不过，大量 Issue 仍处于 `needs-maintainer-review` 或 `no-new-fix-pr` 状态。用户对“问题被准确记录”体验较好，但对“何时修复、是否进入版本”仍缺乏可见反馈。

---

## 八、待处理积压

### 8.1 高优先级长期积压

- **[#160959 — 大型插件捕获阻塞 Gateway](https://github.com/openclaw/openclaw/issues/160959)**：P0，已复现并有量化影响，但仍无明确新 fix PR。应作为核心稳定性专题处理。

- **[#164294 — WAL checkpoint 永久受阻](https://github.com/openclaw/openclaw/issues/164294)**：涉及状态库长期增长和数据库健康，应确认 reader 生命周期、连接池和 checkpoint 策略。

- **[#154812 — V8 堆外 RSS 失控](https://github.com/openclaw/openclaw/issues/154812)**：需补充 heap snapshot、native allocation attribution 和长期运行测试。

- **[#150635 — Dreaming 无法晋升长期记忆](https://github.com/openclaw/openclaw/issues/150635)**：直接影响个性化 Agent 的长期价值，应明确 512 条上限与晋升淘汰策略。

- **[#196199 — Codex helper 父任务恢复失败](https://github.com/openclaw/openclaw/issues/196199)**：与 P0 的 [#194664](https://github.com/openclaw/openclaw/issues/194664) 应合并调查，避免分别修复同一唤醒链路。

- **[#125764 — Telegram 消息静默丢失](https://github.com/openclaw/openclaw/issues/125764)**：需要明确重试、`reconcileUnknownSend` 和死信告警的最低要求。

- **[#131768 — Android Talk 中断](https://github.com/openclaw/openclaw/issues/131768)**：移动端是重要入口，建议提供可复现日志和生命周期测试。

- **[#170001 — 重启后会话通道卡死](https://github.com/openclaw/openclaw/issues/170001)**：直接涉及服务重启后的可靠性，应增加 graceful restart 与 in-flight turn 的集成测试。

### 8.2 等待维护者或产品决策

- [#204775 — 更新路径设计](https://github.com/openclaw/openclaw/issues/204775)：讨论量最高，需尽快形成统一状态机和回滚规范。
- [#150238 — Skill Workshop 上下文预算](https://github.com/openclaw/openclaw/issues/150238)：需要决定缓存复用与成本控制策略。
- [#103067 — 会话命名及子代理生命周期](https://github.com/openclaw/openclaw/issues/103067)：长期架构债务，建议拆分最小可行方案。
- [#167609 — Code Mode 错误分类](https://github.com/openclaw/openclaw/issues/167609)：需要明确 guest script TypeError 与 host failure 的公共错误协议。
- [#127195 — “changed while starting work”缺少原因码](https://github.com/openclaw/openclaw/issues/127195)：应统一错误码与调用点标签，降低生产诊断成本。
- [#194662 — 通知驱动唤醒虚构发送者](https://github.com/openclaw/openclaw/issues/194662)：需要产品与安全共同定义通知事件来源模型。
- [#140213 — 多个策略别名映射同一模型](https://github.com/openclaw/openclaw/issues/140213)：需完成策略解析规则收敛后再实施。

### 8.3 维护队列风险

- 过去 24 小时仍有 **256 条待合并 PR**，审查吞吐是短期瓶颈。
- 多个 PR 标注 `merge-risk: compatibility`、`session-state`、`security-sensitive-changed` 或 `waiting on author`，不宜仅按提交数量推进。
- 建议维护队列按以下顺序处理：
  1. **升级阻断与数据安全**：SQLite、WAL、迁移、Doctor；
  2. **Gateway 主线程与 OOM**：插件捕获、ARM64 内存、RSS；
  3. **消息可靠性**：Telegram、Codex/ACP 唤醒、Android Talk；
  4. **模型与 Provider 回归**：Gemini、本地模型、fallback；
  5. **UI 与渠道增强**。

---

## 总体健康度评估

**综合健康度：中等偏积极，但稳定性风险偏高。**

- **活跃度：优秀。** 24 小时内 Issues、PR 均达 500 条，社区反馈和开发并行程度极高。
- **发布节奏：良好。** v2026.12.2 已针对升级和磁盘/权限问题作出改进。
- **工程响应：良好。** 多个问题具备明确复现、量化证据和对应 PR。
- **核心稳定性：承压。** Gateway、SQLite、插件捕获、内存和会话恢复问题仍密集存在，部分 P0/P1 没有明确修复 PR。
- **积压风险：较高。** 待合并 PR 数量大，安全、会话状态和兼容性改动需要谨慎排序。
- **下一阶段重点：** 将“问题可见性”转化为“可持续收敛”，优先完成升级路径、状态数据库、主线程阻塞和 Agent 唤醒链路四类核心治理。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析

**分析日期：2026-12-04**  
**观察范围：过去 24 小时 GitHub Issues、PR、Release 及社区讨论**

---

## 1. 生态全景

个人 AI 助手与自主智能体生态正从“功能验证期”进入“高并发工程化收敛期”：各项目普遍保持高 PR 吞吐，但开放队列、回归测试和版本发布成为新的瓶颈。竞争焦点已明显从单纯的模型接入和工具调用数量，转向 **长任务可靠性、会话连续性、权限隔离、升级可恢复性和跨渠道稳定性**。OpenClaw、Hermes Agent、QwenPaw 展现出最强烈的生态规模与议题复杂度；NanoBot、LobsterAI 处于交付加速阶段；OpenHuman 更侧重安全边界；PicoClaw 则偏向依赖与上游同步治理。整体而言，生态功能扩张仍快于可靠性成熟度，当前最有价值的差异化能力不是“能调用多少工具”，而是 **能否在真实设备、真实渠道和长时间无人值守条件下稳定完成任务，并给出可信状态**。

---

## 2. 各项目活跃度对比

> 注：Issue、PR 均为过去 24 小时更新量；“待合并”反映审查压力，但不等同于已获得实质评审。

| 项目 | Issues 更新 | PR 更新 | Release | 待合并 PR | 主要动态 | 健康度评估 |
|---|---:|---:|---|---:|---|---|
| **OpenClaw** | 500 | 500 | **v2026.12.2** | 256 | Gateway、SQLite/WAL、插件阻塞、升级迁移、Agent 唤醒 | **中等偏积极，稳定性风险偏高** |
| **NanoBot** | 8 | 41 | 无 | 4 | WebUI 打磨、会话连续性、Provider 容错、归档压缩 | **良好，偏高活跃度** |
| **PicoClaw** | 0 | 4 | 无 | 2 | 上游同步、历史修复收口、AWS/Azure SDK 升级 | **稳定偏积极，交付偏慢** |
| **IronClaw** | 0 | 0 | 无 | — | 过去 24 小时无活动 | **静默，无法据此判断趋势** |
| **LobsterAI** | 2 | 13 | 无 | 1 | 决策模型、连接器授权、远程 Agent、IM 提醒、打包 | **良好，但发布与支持闭环偏弱** |
| **QwenPaw** | 29 | 50 | **v2.3.1-beta.2** | 38 | Agent Loop、本地模型、插件治理、多通道、Creator App | **中高，长任务可靠性不足** |
| **Hermes Agent** | 50 | 50 | 无 | 46 | Desktop 重设计回归、Gateway、备份恢复、插件审批 | **中高，合并积压明显** |
| **OpenHuman** | 0 | 21 | 无 | 16 | Agent 隔离、MCP 权限、Cron 身份、模型接入 | **中等偏上，安全收敛优先** |

### 活跃度分层

- **超高吞吐层：OpenClaw**
  - 24 小时 Issue、PR 均达到 500 条，远高于其他项目。
  - 优势是问题发现、实现和复现反馈极快；代价是维护队列、回归面和合并治理压力最大。
- **高活跃层：Hermes Agent、QwenPaw、OpenHuman**
  - Hermes 与 QwenPaw 均为 50 条 Issue、50 条 PR 左右。
  - OpenHuman 无 Issue 更新，但 21 条 PR 集中在安全边界和平台正确性。
- **稳定交付层：NanoBot、LobsterAI**
  - 活动量显著低于前三者，但 Issue 到 PR 的闭环更直接。
  - 两者共同短板是当日没有版本发布，代码完成与用户可获得版本之间存在时间差。
- **低活动层：PicoClaw**
  - 主要是依赖升级和上游同步，缺少用户侧需求声量。
- **无动态层：IronClaw**
  - 单日无活动不能直接解释为衰退，需要结合更长周期判断。

---

## 3. OpenClaw 在生态中的定位

### 3.1 优势

#### 社区规模与问题吞吐明显领先

OpenClaw 单日更新 **500 条 Issue、500 条 PR**，相较 Hermes Agent、QwenPaw 的约 50 条 Issue、50 条 PR，规模约高一个数量级。其社区不仅发现问题，还持续提供：

- 环境复现和版本矩阵；
- CPU、内存、SQLite 和流量抓包数据；
- 跨平台日志；
- 明确的 Issue-to-PR 对应关系。

这使其具备更强的生态发现能力和更快的外部问题暴露速度。

#### 覆盖范围最广

OpenClaw 同时覆盖：

- 多渠道消息接入；
- 模型与 Provider 路由；
- 插件与 MCP；
- 多 Agent、子代理和工具调用；
- 记忆及 Prompt Cache；
- Web、iOS、Android 客户端；
- Doctor、迁移、原地更新和服务账户安装。

从产品形态看，它已接近“个人 AI 操作系统”或“Agent 控制平面”，而不只是聊天客户端。

#### 状态管理和生产运维意识较强

v2026.12.2 对磁盘空间、服务账户权限、插件迁移和原地更新进行了针对性改进；Doctor、会话迁移、spill 文件恢复等功能也表明项目正将安装和升级视为核心产品能力，而非附属脚本。

#### 与同类相比更接近成熟 Agent 基础设施

NanoBot 偏轻量 WebUI 和单 Gateway 运行体验；LobsterAI 强调企业连接器、远程 Agent 和桌面端；OpenHuman 强调本地运行与安全边界；QwenPaw 正扩展本地模型与插件治理。OpenClaw 的差异是同时把 **渠道、Agent 编排、记忆、插件、客户端和升级系统** 纳入统一治理。

### 3.2 技术路线差异

| 项目 | 核心路线 |
|---|---|
| **OpenClaw** | 大而全的个人 Agent 平台，强调多渠道、多 Agent、插件、记忆、客户端和自托管运维 |
| **NanoBot** | 轻量 Gateway + WebUI，优先提升会话、Provider 兼容和交互细节 |
| **QwenPaw** | Agent Loop + Console + 多通道 + 本地推理运行时，持续向个人自动化平台扩张 |
| **Hermes Agent** | Desktop/WebApp 体验、插件市场、Gateway、Kanban、多 Agent 编排与长期记忆 |
| **LobsterAI** | 企业连接器、决策模型、远程执行和国产 IM 生态 |
| **OpenHuman** | 本地优先、多 profile 隔离、安全权限和运行时边界 |
| **PicoClaw** | 轻量边缘部署、上游同步与 Go 依赖治理 |
| **IronClaw** | 当日无足够数据判断 |

### 3.3 核心短板

OpenClaw 的规模既是优势，也是主要风险来源：

- **256 条待合并 PR**，审查吞吐面临压力；
- P0/P1 问题中仍有部分缺少明确新修复 PR；
- 插件扫描、WAL checkpoint、RSS 增长和低内存 OOM 会影响整个 Gateway；
- 升级、迁移和回滚尚未形成完全统一的状态机；
- Prompt Cache 被持续重写，已从性能问题上升为成本问题。

因此，OpenClaw 当前不是“能力不足”，而是 **能力扩张速度明显快于核心链路收敛速度**。

---

## 4. 共同关注的技术方向

### 4.1 长任务与子 Agent 生命周期

涉及项目：**OpenClaw、QwenPaw、Hermes Agent、LobsterAI**

共同诉求：

- 子 Agent 完成后父任务必须恢复；
- 合法轮询不能被误判为死循环；
- 达到迭代上限时必须给出明确终态；
- 工具失败后重试成功不能只展示失败；
- 会话结果、turn outcome 和 delivery status 必须一致；
- 任务完成、失败、取消、预算耗尽必须可区分。

典型案例：

- OpenClaw 的 Codex helper 无法唤醒父 Agent；
- QwenPaw 的 `max_iters` 耗尽后没有最终回答；
- Hermes 的 Kanban 重复阻塞被静默处理；
- LobsterAI 多项远程 Agent 轮次恢复 PR。

**判断：** 这已成为自主智能体区别于普通聊天机器人的核心技术门槛。

### 4.2 会话连续性与跨渠道、跨设备延续

涉及项目：**NanoBot、OpenClaw、QwenPaw、Hermes Agent、LobsterAI**

共同诉求：

- Telegram、飞书等外部渠道发起的会话可以在 WebUI 继续；
- 跨设备会话排序稳定；
- Gateway 重启后 spill 文件和历史仍可读取；
- Profile 合并、归档、压缩后不丢上下文；
- 渠道回复不能错误回发到原渠道；
- 本地归档失败不能提交被截断的历史。

**趋势：** 会话已从“消息列表”演进为跨渠道、跨设备、跨生命周期的持久化执行上下文。

### 4.3 Provider 与模型兼容性

涉及项目：**NanoBot、OpenClaw、QwenPaw、Hermes Agent、LobsterAI、OpenHuman**

共同问题：

- OpenAI-compatible 网关返回非标准 usage；
- `max_input_tokens` 未被识别；
- 上下文溢出 400 无法正确分类；
- 本地模型进程退出、未就绪和中途死亡被泛化为网络错误；
- Gemini API Key 路由回归；
- 自定义 Provider 因 URL 尾斜杠重复创建；
- 企业环境需要自定义 Headers、User-Agent 和 BYOK。

**判断：** “支持某模型”正在转向“容忍现实 Provider 的不一致，并给出准确错误和计费信息”。

### 4.4 更新、迁移与灾难恢复

涉及项目：**OpenClaw、Hermes Agent、QwenPaw、LobsterAI**

共同诉求：

- 升级过程有清晰状态、失败恢复和回滚；
- 数据库与插件迁移必须可收敛；
- Docker 或新目录升级不能丢失用户数据；
- 恢复后保留 Unix 可执行权限；
- 远程 Worker 新增后打包仍能通过；
- Doctor 遇到单个损坏会话时继续修复其他会话。

**判断：** 智能体系统掌握大量凭据、记忆、插件和配置后，升级系统本身已成为产品核心，而不再是部署脚本的附属功能。

### 4.5 权限、隔离与安全审批

涉及项目：**OpenHuman、Hermes Agent、OpenClaw、QwenPaw**

具体诉求：

- 子 Agent 继承父 Agent 的 shell jail；
- MCP Token、临时目录和配置文件保持 owner-only；
- 附件读取绑定自身存储路径；
- 多用户记忆空间互不串扰；
- 插件审批显示最终参数，并对敏感值脱敏；
- Local-only 模式禁止 Live Voice 等外部调用；
- Cron 任务按所属 Agent 身份执行。

**判断：** 安全边界正在从外围配置进入 Agent 运行时核心，尤其是子 Agent、Cron、插件和附件链路。

### 4.6 通道可靠性与消息送达

涉及项目：**OpenClaw、QwenPaw、Hermes Agent、LobsterAI**

共同问题：

- Telegram 重试不足或心跳阻塞；
- 飞书长连接轮换后失联；
- WhatsApp 重连后凭据损坏；
- Discord 适配器故障后持久句柄污染；
- Android Talk 在工具等待期间断开；
- IM 图片发送失败；
- 原生 `@` 成员提醒退化为普通文本。

**趋势：** “服务进程在线”已经不足以证明通道健康，通道必须有独立健康状态、重连、投递确认和可恢复性。

### 4.7 Prompt Cache 与成本可观测性

涉及项目：**OpenClaw、Hermes Agent**

- OpenClaw 发现会话前缀被多种路径重写，产生大量 cache-write tokens；
- Hermes 修复 Anthropic 辅助调用 token 被记录为零；
- NanoBot 修复异常 usage 计数导致有效回答被错误覆盖。

**趋势：** token 用量不再只是计费指标，而是模型路由、缓存策略和 Agent 循环正确性的诊断信号。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构特征 |
|---|---|---|---|
| **OpenClaw** | 多渠道、多 Agent、插件、记忆、客户端、升级运维 | 高级个人用户、自托管用户、复杂自动化用户 | 大型统一控制平面；Gateway 状态库、插件生态、Agent 编排、多端接入 |
| **NanoBot** | WebUI、Provider 接入、会话归档、跨渠道续接 | 追求轻量部署和日常对话助手的用户 | 轻量 Gateway、Provider 适配层、WebUI-first |
| **PicoClaw** | 边缘/轻量 Agent、云服务 SDK、定制分支同步 | 低资源设备、嵌入式及边缘部署用户 | Go 技术栈、轻量运行、依赖与上游同步治理 |
| **LobsterAI** | 企业连接器、决策模型、远程 Agent、国产 IM | 企业办公、国产化环境、远程执行用户 | 桌面端 + 企业服务授权 + 远程 Worker/Agent |
| **QwenPaw** | Agent Loop、本地模型、插件治理、多通道、Creator App | 个人自动化开发者、本地模型用户、创作者 | Console + 本地推理运行时 + 插件/记忆扩展 |
| **Hermes Agent** | Desktop、Gateway、插件市场、Kanban、多 Agent、长期记忆 | 桌面重度用户、插件用户、复杂工作流用户 | Desktop-first、Gateway、Kanban 调度、插件生态 |
| **OpenHuman** | 多 profile、隔离、权限、本地隐私、模型接入 | 注重本地化、隐私和可控性的个人用户 | 本地优先、运行时安全边界、profile/memory 隔离 |
| **IronClaw** | 暂无足够当日数据 | 暂无法判断 | 暂无足够当日数据 |

### 定位差异总结

- **OpenClaw：最接近全栈 Agent 平台。** 优势是覆盖面和社区规模，代价是系统复杂度和稳定性压力。
- **NanoBot：最偏轻量化和 WebUI 体验。** 适合追求快速可用、少运维的用户。
- **Hermes Agent：最偏桌面生产力与多 Agent 工作流。** UI 和工作流导向明显。
- **QwenPaw：最偏本地模型与执行平台化。** Agent Loop 和本地运行时是主线，但长任务终态仍不稳定。
- **LobsterAI：最偏企业连接器和国产办公生态。** 企业服务接入深度高于多数同类。
- **OpenHuman：最偏安全、私密和隔离。** 对 shell jail、MCP 凭据、附件路径和 profile 记忆边界投入明显。
- **PicoClaw：最偏边缘部署与工程维护。** 用户声量较少，但轻量定位明确。

---

## 6. 社区热度与成熟度

### 6.1 社区热度

#### 第一梯队：讨论规模和议题复杂度最高

1. **OpenClaw**
   - 500 Issues、500 PR；
   - 热点覆盖升级路径、插件阻塞、WAL、OOM、Prompt Cache 和 Agent ownership；
   - 热度来自真实生产部署与复杂故障，而非单纯功能投票。

2. **Hermes Agent**
   - 50 Issues、50 PR；
   - 长期记忆 RFC 达 **120 条评论**；
   - 社区讨论质量高，尤其关注 provenance、压缩和多 Agent 恢复。

3. **QwenPaw**
   - 29 Issues、50 PR；
   - Agent Loop 长期稳定性、飞书断连、NAS 性能和本地模型接入形成稳定议题群；
   - 已从单点功能需求转向长期自动化可靠性。

#### 第二梯队：交付效率高、议题相对集中

4. **NanoBot**
   - 41 个 PR 中 37 个已合并或关闭；
   - Issue 到 PR 闭环快；
   - 但评论、点赞数据不足，社区热度难以精确衡量。

5. **LobsterAI**
   - 12/13 个 PR 已合并或关闭；
   - 主题集中在企业连接器、远程 Agent 和桌面体验；
   - 用户反馈量较少，但业务场景明确。

6. **OpenHuman**
   - 21 个 PR 更新、16 个待合并；
   - 技术含量较高但社区互动指标缺失；
   - 更像维护者驱动的安全与架构治理。

#### 第三梯队：低声量维护阶段

7. **PicoClaw**
   - 4 个 PR、无 Issue；
   - 以依赖和分支同步为主，缺少外部用户讨论。

8. **IronClaw**
   - 无活动，无法形成有效判断。

### 6.2 成熟度分层

#### 快速迭代阶段

- **QwenPaw**：功能面扩张最快，但 Agent Loop、轮询和最终回答尚未稳定。
- **Hermes Agent**：Desktop 和多 Agent 功能快速推进，回归和合并积压明显。
- **LobsterAI**：远程 Agent、连接器和决策模型快速集成，正式发布节奏偏慢。
- **OpenHuman**：功能与安全边界同时推进，部分长期 PR 仍待决策。

#### 稳定性巩固阶段

- **NanoBot**：以细节修复、会话压缩、Provider 容错和 WebUI 收口为主，已进入质量完善阶段。
- **PicoClaw**：以依赖治理、上游同步和历史修复收口为主。
- **OpenClaw**：虽然规模和功能面高速扩张，但主线已明显转向升级、数据库、Gateway 和会话一致性治理。

### 6.3 需要警惕的“成熟度错觉”

- **OpenClaw**：活跃度最高不等于成熟度最高；核心 P0/P1 尚未完全收敛。
- **Hermes Agent、QwenPaw**：PR 数量高，但 46 条、38 条待合并显示发布吞吐可能滞后。
- **NanoBot、LobsterAI**：大量 PR 已关闭或合并，但当日无 Release，用户不一定已获得改进。
- **“已关闭”PR 不应直接等同于“已合并并发布”**，需要继续核对合并状态和目标发行版本。

---

## 7. 值得关注的趋势信号

### 7.1 自主智能体的评价标准正在改变

过去关注“是否支持工具调用、插件和多模型”；现在更关键的是：

- 是否能正确终止；
- 是否能恢复中断；
- 是否能区分成功、失败与预算耗尽；
- 是否能证明消息已送达；
- 是否能在重启和升级后保持状态一致。

未来用户评价 Agent，很可能类似评价分布式任务系统：关注 **状态机、幂等性、重试、确认、追踪和恢复**，而不只看回答质量。

### 7.2 子 Agent 不再只是“功能”，而是独立安全主体

子 Agent 继承父 Agent 权限、workspace、jail、requester 和身份的方式，正在成为关键设计点。OpenClaw、Hermes、LobsterAI、QwenPaw、OpenHuman 都触及这一问题。

这预示 Agent 编排会逐步借鉴容器与分布式系统模型：

- 明确的身份与租户边界；
- 最小权限；
- 资源配额；
- 生命周期状态；
- 幂等任务键；
- 可恢复执行；
- 工具调用审批。

### 7.3 “可更新”正在成为 AI 产品的核心竞争力

AI 助手会积累数据库、记忆、凭据、插件和渠道状态，比普通桌面软件更难安全升级。未来优秀项目必须具备：

- prepared release；
- 迁移状态机；
- 原子切换；
- 回滚；
- 幂等迁移；
- 数据备份与恢复验证；
- 明确停机窗口。

OpenClaw 的 prepared-release RFC、Hermes 的权限恢复、LobsterAI 的动态 Worker 打包都说明，**AI 产品的更新系统正在接近数据库或操作系统级工程**。

### 7.4 本地模型竞争从“能调用”转向“运行时治理”

QwenPaw 推进 llama.cpp、MLX、GPU 和自动更新；OpenClaw 关注低内存 ARM64 和本地模型错误；PicoClaw 维持轻量部署；NanoBot 处理 Provider 差异。

未来本地模型的关键能力将包括：

- 自动硬件探测；
- GPU/内存策略；
- 运行时更新；
- 模型与上下文窗口发现；
- 冷启动和常驻内存控制；
- 进程退出、未就绪和中途死亡的准确诊断。

### 7.5 插件生态正从“能安装”进入“供应链治理”

多个项目同时处理：

- 依赖锁与复用；
- 更新通道；
- 插件异常日志；
- 插件审批；
- 最终参数脱敏；
- 工具策略；
- 热重载后的陈旧句柄；
- 插件迁移与权限。

这说明插件管理正在逐步形成一个独立的安全与供应链领域。插件数量不再是唯一竞争指标，**安装可预测、升级可回滚、权限可审计、故障可隔离**更重要。

### 7.6 多通道正在成为默认能力，但也是最薄弱的基础设施

Telegram、Discord、WhatsApp、飞书、企业微信、钉钉、泡泡、Android Talk 等渠道同时出现重连、凭据、消息格式、媒体发送和投递确认问题。

多 Agent 系统真正的最后一公里不再是模型输出，而是 **跨渠道可靠送达并可确认状态**。渠道适配层很可能需要从简单消息转发，升级为具备：

- 幂等发送；
- 重试和死信；
- 投递证明；
- 媒体生命周期管理；
- 原生提及；
- 断线恢复；
- 独立健康检查；

的可靠消息基础设施。

### 7.7 隐私和本地优先将从卖点变成基础架构

OpenHuman 的 Local-only、MCP 凭据、shell jail、profile 记忆隔离，与 OpenClaw 的服务账户权限、Hermes 的审批脱敏共同说明：

- 用户开始要求 Agent 默认不能越权；
- 定时任务、子 Agent 和插件必须继承受限身份；
- 本地模式应能证明没有外部调用；
- 记忆、附件和凭据必须按用户隔离；
- 私密数据不能只在 UI 层隐藏。

未来个人 AI 助手的竞争将不仅是“更聪明”，还会是 **更可信、更可控、更能证明边界没有被突破**。

### 7.8 对开发者的直接建议

- **优先建设状态机，而不是继续堆功能。**
- **为长任务定义明确终态、预算和恢复语义。**
- **将重试设计为幂等操作，避免重复执行和重复回答。**
- **为 Provider 建立异常数据契约测试。**
- **将升级、迁移和回滚纳入每个版本的标准验收项。**
- **为插件、子 Agent、Cron 和附件建立统一权限模型。**
- **把消息送达状态与 Agent 任务状态分开记录，再统一汇总。**
- **在发布前处理待合并积压，避免代码完成但用户长期拿不到。**

---

## 结论

当前生态已进入一个明确拐点：**个人 AI 助手之间的差异，不再主要来自模型或工具数量，而来自运行时工程、状态可靠性和安全边界。**

- **OpenClaw** 是生态规模最大、覆盖最广的参照系，但稳定性和维护队列压力也最重。
- **NanoBot** 代表轻量、聚焦体验的收敛路径。
- **Hermes Agent** 强在桌面工作流和多 Agent 产品化。
- **QwenPaw** 扩张速度快，但必须优先解决 Agent Loop 终态语义。
- **LobsterAI** 在企业连接器与国产 IM 场景具有差异化。
- **OpenHuman** 在本地隔离和隐私边界方面方向鲜明。
- **PicoClaw** 更适合作为轻量边缘实现观察。
- **IronClaw** 因无当日数据，暂不纳入趋势判断。

对技术决策者而言，近期应重点跟踪四条主线：**升级可恢复性、长任务状态机、插件与子 Agent 安全边界、跨渠道可靠投递**。这四类能力将决定个人 AI 助手能否从高频体验工具进一步发展为可信的个人自动化系统。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**统计周期：2026-12-03 至 2026-12-04（过去 24 小时）**  
**数据范围：8 个 Issue 更新、41 个 PR 更新；无新版本发布**

## 1. 今日速览

- 过去 24 小时共更新 **8 个 Issue、41 个 PR**，其中 **5 个 Issue 保持活跃、3 个已关闭**；PR 侧 **4 个待合并、37 个已合并或关闭**，开发吞吐很高。
- 今日主线集中在 **WebUI 稳定性与会话体验**：包括菜单定位、标签误选、图片布局、跨设备会话排序、MCP 代理自动生效，以及渠道会话续接等。
- Provider 与网关可靠性同步增强：修复 usage 缓存计数异常导致已生成回复被覆盖的问题，并引入归档历史压缩和失败时保留会话记录等机制。
- 当前仍有 **4 个开放 PR**，其中 [#6964](https://github.com/HKUDS/nanobot/pull/6964) 已直接对应今日新增 Issue [#6929](https://github.com/HKUDS/nanobot/issues/6929)，说明问题响应较快。
- 整体判断：**项目健康度较高、迭代密集，但 WebUI 细节和 provider 边界条件仍偏多；当前没有版本发布，用户侧尚需等待相关修复合入主分支并发布。**

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此暂无破坏性变更及升级迁移说明。

---

## 3. 项目进展

### 3.1 WebUI 交互与显示稳定性集中收口

今日已关闭或合并的 PR 大多来自同一维护者，覆盖 WebUI 的菜单、选择行为、图片、会话和文件编辑等高频路径：

- 修复玻璃对话框内下拉菜单错位、裁切问题：  
  [#6963](https://github.com/HKUDS/nanobot/pull/6963)
- 防止用户拖拽图表或控件时误选中静态标签：  
  [#6957](https://github.com/HKUDS/nanobot/pull/6957)、[#6958](https://github.com/HKUDS/nanobot/pull/6958)
- 为托管聊天图片预留真实尺寸，避免图片加载后页面跳动：  
  [#6955](https://github.com/HKUDS/nanobot/pull/6955)
- 修复聊天输入框占位符、光标和草稿文字内边距丢失：  
  [#6924](https://github.com/HKUDS/nanobot/pull/6924)
- 隐藏会话切换器打开时重复显示的会话标题：  
  [#6952](https://github.com/HKUDS/nanobot/pull/6952)
- 修正项目菜单与会话菜单的映射关系：  
  [#6962](https://github.com/HKUDS/nanobot/pull/6962)

这些改动以减少视觉跳动、误操作和菜单歧义为主，表明 WebUI 正从“功能可用”阶段继续向交互一致性和细节成熟度推进。

### 3.2 会话连续性及跨设备体验增强

- WebUI 现在支持从侧栏继续 Telegram 等外部渠道发起的会话，PR 当前仍开放且存在冲突：  
  [#6714](https://github.com/HKUDS/nanobot/pull/6714)
- 活跃会话排序可在同一网关连接的不同设备间保持稳定，降低刷新、重连或目录短暂缺失导致的排序漂移：  
  [#6950](https://github.com/HKUDS/nanobot/pull/6950)
- MCP 工具目录会在真实工具出现后隐藏占位项，避免用户误以为存在多个未知工具：  
  [#6953](https://github.com/HKUDS/nanobot/pull/6953)

这些改动共同强化了“同一会话可跨渠道、跨设备延续”的产品主线。

### 3.3 工具调用与文件变更展示更清晰

- 每一轮工具调用只展示每个文件的一份最终净 diff，减少重复文件行；仅在尝试失败时保留详情入口：  
  [#6949](https://github.com/HKUDS/nanobot/pull/6949)
- 删除文件编辑行中冗余的逐次尝试详情：  
  [#6954](https://github.com/HKUDS/nanobot/pull/6954)
- CLI 命令失败后重试成功时，聊天活动现在会同时保留失败与成功记录，而不是只显示失败：  
  [#6961](https://github.com/HKUDS/nanobot/pull/6961)

这让 Agent 的执行过程更可审计，也降低了用户把“最终成功但中间曾失败”误判为整体失败的可能性。

### 3.4 Provider、网关与内存稳定性提升

- Provider usage 中缓存读写数之和超过输入 token 时，不再丢弃已生成回答；Chat Completions 和 Responses 接口会省略不一致的可选缓存明细：  
  [#6964](https://github.com/HKUDS/nanobot/pull/6964)  
  对应问题：[#6929](https://github.com/HKUDS/nanobot/issues/6929)
- 归档会话不再无限保留完整历史，而是在网关空闲时压缩可压缩消息、显示历史和 provider 状态，同时保持归档可撤销：  
  [#6960](https://github.com/HKUDS/nanobot/pull/6960)
- 修复归档压缩失败时错误提交截断原文、导致后续会话丢失信息的问题：  
  [#6926](https://github.com/HKUDS/nanobot/pull/6926)
- 前台网关延迟加载交互式 CLI 编辑器与本地 tokenizer，降低空闲启动成本：  
  [#6919](https://github.com/HKUDS/nanobot/pull/6919)
- 补充 provider 归档重试的传输层测试，避免 mock 未真正命中目标路径而产生假通过：  
  [#6951](https://github.com/HKUDS/nanobot/pull/6951)

这一组改动提升了长会话、归档、网关常驻和第三方 provider 异常数据下的可靠性，属于核心运行时能力建设。

### 3.5 代码维护与内部重构

- 抽取 WebUI 新建聊天和已有会话中重复的 composer、凭据控件逻辑，减少多处维护和修复不一致：  
  [#6959](https://github.com/HKUDS/nanobot/pull/6959)

虽然此类 PR 不直接增加用户可见功能，但有助于降低 WebUI 后续迭代成本。

---

## 4. 社区热点

### 4.1 评论最活跃 Issue

1. **视觉输入失败被静默重试，且重试时丢失图片** — 8 条评论  
   [#6805](https://github.com/HKUDS/nanobot/issues/6805)

   用户上传约 4 MB、4032×3024 的 iPhone JPEG 后，上传表面成功，但 provider 返回 502；系统随后可能在不携带图片的情况下重试。该问题同时涉及错误可见性、图片载荷一致性和大图处理策略，是今日讨论度最高的问题。

2. **异常 usage 缓存计数会覆盖已经生成的模型回复** — 2 条评论  
   [#6929](https://github.com/HKUDS/nanobot/issues/6929)

   上游网关返回的缓存计数可能高于 `prompt_tokens`，当前校验会抛出 `ValueError`，最终将错误文本呈现给用户，而不是保留有效回答。已有针对性修复 PR [#6964](https://github.com/HKUDS/nanobot/pull/6964)。

3. **请求将 Lexmount Web Fetch 作为可选网页读取器** — 1 条评论  
   [#6802](https://github.com/HKUDS/nanobot/issues/6802)

   诉求是在现有 Jina Reader 和本地提取之外增加可插拔 reader，反映社区希望降低特定商业服务依赖并丰富网页解析选择。

4. **本地 GPU 检测与利用** — 已关闭，1 条评论  
   [#6925](https://github.com/HKUDS/nanobot/issues/6925)

   用户希望查看 GPU 状态，并让本地模型在支持时利用 GPU 加速。Issue 已关闭，但当前摘要未说明是已实现、重复还是转交路线图，需维护者补充关闭原因。

### 4.2 今日主要开放 PR

- **Provider 回复保护修复**：[#6964](https://github.com/HKUDS/nanobot/pull/6964)
- **从 WebUI 继续渠道会话**：[#6714](https://github.com/HKUDS/nanobot/pull/6714)

今日展示的 PR 均未提供有效评论数或点赞数，因此无法据此判断社区互动热度；目前最值得关注的是 [#6964](https://github.com/HKUDS/nanobot/pull/6964)，因为它与新增故障 Issue [#6929](https://github.com/HKUDS/nanobot/issues/6929) 已形成快速闭环。

---

## 5. Bug 与稳定性

### 严重

1. **会话压缩失败可能破坏历史记录**  
   [#6926](https://github.com/HKUDS/nanobot/pull/6926)

   - 原行为：303 条消息压缩失败后，可能将 16,000 字符的原始 transcript 切片误提交为成功结果。
   - 影响：后续轮次可能无法访问完整会话细节，属于数据完整性风险。
   - 状态：**已有修复 PR，当前已关闭**。
   - 评价：优先级标为 P1，修复价值高。

### 较高

2. **异常 usage 数据导致有效模型回复被错误替换**  
   Issue：[#6929](https://github.com/HKUDS/nanobot/issues/6929)  
   Fix PR：[#6964](https://github.com/HKUDS/nanobot/pull/6964)

   - 影响：用户已经生成的答案被 `ValueError` 覆盖；provider 网关返回不一致 usage 时可稳定触发。
   - 状态：**已有明确修复 PR，仍待合并**。
   - 评价：应优先合入并补一条端到端回归测试。

3. **图片输入静默失败并可能在重试时丢失图片**  
   [#6805](https://github.com/HKUDS/nanobot/issues/6805)

   - 影响：上传成功不代表视觉请求成功；502 和无图重试可能让用户得到误导性回答，且缺少明确错误提示。
   - 状态：**尚无对应 fix PR**。
   - 建议：同时覆盖大尺寸 JPEG、图片编码失败、provider 502、重试是否保留媒体载荷，以及 UI 错误透传。

### 中等

4. **远程连接对话框下拉菜单被裁切、鼠标移出时跳动**  
   [#6941](https://github.com/HKUDS/nanobot/issues/6941)

   - 状态：**Issue 已关闭**。
   - 相关 UI 定位修复可见于 [#6963](https://github.com/HKUDS/nanobot/pull/6963)，但仅凭摘要无法确认是否完整覆盖该 Issue。

5. **Provider 默认模型存在停用日期，xAI Grok 每次请求生成新 conversation ID，两个 `maxTokens` 配置路径不一致**  
   [#6965](https://github.com/HKUDS/nanobot/issues/6965)

   - 影响：可能影响缓存命中、对话连续性、默认模型长期可用性及 token 限制一致性。
   - 状态：**尚无明确 fix PR**。
   - 建议拆分为模型默认值、缓存路由、参数语义三个可验证子任务。

6. **MCP 工具目录加载期间出现错误占位项**  
   [#6953](https://github.com/HKUDS/nanobot/pull/6953)

   - 状态：**已有修复 PR，当前已关闭**。

### 较低

7. **CLI 重试成功但活动区只显示失败**  
   [#6961](https://github.com/HKUDS/nanobot/pull/6961)

   - 状态：**已有修复 PR，当前已关闭**。

8. **图片加载后造成聊天布局跳动**  
   [#6955](https://github.com/HKUDS/nanobot/pull/6955)

   - 状态：**已有修复 PR，当前已关闭**。

9. **图表及控件标签被意外选中**  
   [#6957](https://github.com/HKUDS/nanobot/pull/6957)、[#6958](https://github.com/HKUDS/nanobot/pull/6958)

   - 状态：**已有修复 PR，当前已关闭**。

---

## 6. 功能请求与路线图信号

### 高概率进入近期迭代

1. **Provider usage 容错**  
   Issue：[#6929](https://github.com/HKUDS/nanobot/issues/6929)  
   PR：[#6964](https://github.com/HKUDS/nanobot/pull/6964)

   已有直接实现，若测试通过，预计会优先合入。该修复还可作为后续 provider 标准化和兼容性测试的基础。

2. **跨渠道、跨设备继续会话**  
   PR：[#6714](https://github.com/HKUDS/nanobot/pull/6714)、[#6950](https://github.com/HKUDS/nanobot/pull/6950)

   两者共同指向统一会话目录、稳定会话标识和渠道上下文延续。由于 [#6714](https://github.com/HKUDS/nanobot/pull/6714) 仍存在冲突，合入节奏可能受代码整合影响。

3. **MCP 代理即时生效**  
   PR：[#6956](https://github.com/HKUDS/nanobot/pull/6956)

   已实现“修改代理后后台重连，无需 Apply 或重启”，对 MCP 管理和故障切换体验有直接价值，属于近期 WebUI 运维能力。

### 可能进入后续版本，需维护者评估

4. **Bowmark 作为可选 `web_search` provider**  
   [#6966](https://github.com/HKUDS/nanobot/issues/6966)

   诉求符合现有可插拔搜索 provider 架构，但新 provider 会带来 API 兼容性、凭据配置、结果质量、限流和长期维护成本；是否纳入取决于维护者对供应商中立性和支持成本的判断。

5. **Lexmount Web Fetch reader**  
   [#6802](https://github.com/HKUDS/nanobot/issues/6802)

   与现有 reader 插件方向一致，技术上具备接入基础，但需要避免 WebUI、CLI 和 provider 配置中出现不一致的命名及优先级规则。

6. **免费云电脑与真实浏览器/桌面 MCP**  
   [#6928](https://github.com/HKUDS/nanobot/issues/6928)

   Issue 已关闭，但摘要未说明关闭原因。若项目后续强化浏览器自动化和桌面操作，该方向可能以 MCP 集成、托管服务合作或文档引导形式重新出现。

7. **本地 GPU 检测与加速**  
   [#6925](https://github.com/HKUDS/nanobot/issues/6925)

   对本地部署用户价值较高，但涉及平台差异、后端兼容和模型运行时识别，工作量明显大于单纯展示 GPU 状态。关闭原因值得追踪。

### 明确不建议在缺少配套设计时直接上线

8. **默认模型停用日期与 provider 路由语义调整**  
   [#6965](https://github.com/HKUDS/nanobot/issues/6965)

   该方向涉及默认模型生命周期、缓存路由和 token 参数语义。若仓促修改，可能导致上下文缓存失效、计费偏差或请求截断，宜先建立统一配置规范和回归测试。

---

## 7. 用户反馈摘要

### 真实使用场景

- 用户会通过 WebUI 上传接近手机原图尺寸的 JPEG，并直接询问图片内容；这要求视觉链路不仅支持附件，还要可靠处理数 MB 图片和 provider 异常：  
  [#6805](https://github.com/HKUDS/nanobot/issues/6805)
- 用户通过兼容 Chat Completions 的网关接入不同 provider，但这些网关可能返回非标准 usage 字段；兼容性问题会直接破坏有效输出：  
  [#6929](https://github.com/HKUDS/nanobot/issues/6929)
- 用户希望在 Telegram 等外部渠道发起的会话能回到 WebUI 继续，同时明确关注“回复是否会被错误发送回原渠道”：  
  [#6714](https://github.com/HKUDS/nanobot/pull/6714)
- 本地部署用户关注硬件可见性，尤其希望知道本地模型能否真正利用 GPU：  
  [#6925](https://github.com/HKUDS/nanobot/issues/6925)
- 用户遇到需要真实浏览器、网页登录、点击操作或远程命令执行的 Agent 任务，表明“纯 API/文本工具”仍无法覆盖部分真实工作流：  
  [#6928](https://github.com/HKUDS/nanobot/issues/6928)

### 主要痛点

- **错误不可见**：图片上传成功但视觉请求失败，系统未向用户明确反馈。
- **有效结果被覆盖**：provider usage 元数据异常时，已经生成的回复被错误信息替换。
- **静默降级风险**：图片请求失败后，无图重试可能让用户误以为模型已经看过图片。
- **会话连续性不足**：跨渠道与跨设备继续对话仍处于整合阶段。
- **可观测性不足**：用户无法确认本地 GPU 是否被实际使用。
- **扩展生态需求增加**：用户希望自由选择网页读取器和搜索 provider，而非绑定单一供应商。

### 满意度信号

- 今日新增 Issue 的点赞数均为 **0**，不能据此认定社区满意度下降。
- 41 个 PR 的高更新量、快速关闭节奏以及 Issue 到 fix PR 的直接对应，说明维护执行效率较高。
- 但 PR 评论数未提供、Issue 点赞普遍为 0，也意味着当前数据不足以评估广泛用户认可度；不能仅凭开发吞吐推断社区满意度。

---

## 8. 待处理积压

### 需要优先清理

1. **Provider 回复保护修复仍待合并**  
   [#6964](https://github.com/HKUDS/nanobot/pull/6964)

   与开放故障 [#6929](https://github.com/HKUDS/nanobot/issues/6929) 一一对应，建议优先审查、测试和合并。

2. **跨渠道会话续接存在冲突**  
   [#6714](https://github.com/HKUDS/nanobot/pull/6714)

   PR 自 11 月 18 日创建并持续更新至今日，已积累一定时间。当前明确标记为 conflict，需尽快解决 rebase/merge 冲突并确认原渠道回发行为，避免功能长期滞留。

3. **图片静默失败问题仍缺少直接修复**  
   [#6805](https://github.com/HKUDS/nanobot/issues/6805)

   Issue 已有 8 条评论、跨多日未闭环。建议明确责任 PR 和验收标准，重点验证重试时图片是否仍存在。

4. **Provider 行为与配置不一致问题尚未拆分处理**  
   [#6965](https://github.com/HKUDS/nanobot/issues/6965)

   建议至少拆成三个可独立验收的任务：默认模型生命周期、xAI conversation ID 稳定性、`maxTokens` 参数语义统一。

### 需要维护者补充状态说明

5. **GPU 检测 Issue 已关闭，但关闭原因不明**  
   [#6925](https://github.com/HKUDS/nanobot/issues/6925)

   若功能已实现，应补充关联 PR 和文档；若是重复或暂不做，也应说明原因，避免后续重复请求。

6. **云电脑/MCP 提案已关闭，但后续路径不明**  
   [#6928](https://github.com/HKUDS/nanobot/issues/6928)

   建议在关闭说明中区分“已有 MCP 能力可满足”“暂不提供托管服务”或“计划增加浏览器/桌面集成”。

7. **新 provider 请求仍需产品与维护边界判断**  
   Bowmark：[#6966](https://github.com/HKUDS/nanobot/issues/6966)  
   Lexmount：[#6802](https://github.com/HKUDS/nanobot/issues/6802)

   两者均符合生态扩展方向，但应尽快给出统一准入标准，例如凭据管理、健康检查、测试覆盖、默认关闭及维护者支持承诺。

---

## 总体健康度结论

**健康度：良好，偏高活跃度。** 今日开发活动以 WebUI 打磨、会话连续性、provider 兼容和长会话数据安全为核心，37 个 PR 已合并或关闭，显示出较强的交付能力；尤其 [#6926](https://github.com/HKUDS/nanobot/pull/6926) 修复了潜在的历史数据破坏问题，[#6964](https://github.com/HKUDS/nanobot/pull/6964) 已为新增 provider 故障提供直接修复路径。

当前主要风险不是开发停滞，而是**问题修复到用户可用版本之间尚无发布衔接**，以及少量长期开放事项仍未闭环。下一阶段应优先完成 [#6964](https://github.com/HKUDS/nanobot/pull/6964) 和 [#6714](https://github.com/HKUDS/nanobot/pull/6714)，为 [#6805](https://github.com/HKUDS/nanobot/issues/6805) 建立明确修复 PR，并通过下一版本发布向用户交付这些改进。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**统计日期：2026-12-04**  
**观察范围：过去 24 小时**  
**项目地址：** [sipeed/picoclaw](https://github.com/sipeed/picoclaw)

---

## 1. 今日速览

过去 24 小时内，PicoClaw 共更新 **4 条 Pull Request**，其中 **2 条仍待合并、2 条已合并或关闭**；无 Issue 更新，也没有新版本发布。  
项目今日主要围绕**依赖升级**与**上游代码同步/功能前向移植**展开，两项仍开放的 PR 均由 Dependabot 发起，分别更新 AWS SDK for Go v2 与 Azure SDK for Go 的核心组件。  
今日关闭的两项 PR 均属于较大的历史变更：一项集中合并多项修复，另一项同步上游约 **1095 个提交**并迁移 MagicForm 定制代码，显示出项目正在处理分支差异和集成一致性。  
整体来看，项目保持一定维护活跃度，但当前数据中**没有新功能需求、用户反馈或明确的版本交付**，健康度可评估为**稳定偏积极，但发布节奏与社区互动偏弱**。

---

## 2. 版本发布

过去 24 小时**无新版本发布**，因此暂无版本更新内容、破坏性变更及迁移说明。

---

## 3. 项目进展

### 3.1 已关闭的重要 PR

#### 同步上游并前向移植 MagicForm 定制

- **PR：** [#2810 Sync with upstream/main (1095 commits) + forward-port magicform customizations](https://github.com/sipeed/picoclaw/pull/2810)
- **作者：** @nuestraai
- **今日状态：** 已关闭
- **主要进展：**
  - 同步 `sipeed/picoclaw` 上游 `main` 分支约 **1095 个提交**；
  - 将分支中的 **6 个定制提交**前向移植到上游重构后的目录结构；
  - 适应 Agent Loop 拆分为 `agent_*.go`；
  - 适配工具模块迁移至 `pkg/tools/{fs,integration}/`；
  - 适配 channel 配置目录变化。

**推进价值：**  
该 PR 有助于降低长期分支与上游之间的代码漂移，减少后续合并冲突，并让 MagicForm 定制继续运行在较新的上游代码基线上。它更偏向工程维护和集成稳定性，而非直接新增终端用户功能。

#### 集中合并历史修复

- **PR：** [#1558 fix: merge PR #1344 #1342 #1341 #1331](https://github.com/sipeed/picoclaw/pull/1558)
- **作者：** @xuwei-xy
- **今日状态：** 已关闭
- **主要进展：**
  - 汇总并合并 #1344、#1342、#1341、#1331 中的修复；
  - 将多个分散修复集中纳入统一分支。

**推进价值：**  
这种集中式修复合入可减少已知问题长期滞留在开放 PR 中的情况，对稳定性和回归修复流程有积极意义。不过，仅凭当前摘要无法确认每项修复对应的具体功能范围及回归验证结果。

### 3.2 待合并的重要 PR

#### 升级 AWS SDK for Go v2

- **PR：** [#3474 build(deps): bump github.com/aws/aws-sdk-go-v2 from 1.42.0 to 1.48.0](https://github.com/sipeed/picoclaw/pull/3474)
- **作者：** Dependabot
- **状态：** Open
- **版本变化：** `1.42.0 → 1.48.0`
- **预期影响：**
  - 获取 AWS SDK 新版本中的缺陷修复、安全补丁和接口改进；
  - 降低使用旧依赖带来的兼容性与安全风险；
  - 可能要求补充依赖升级后的构建及集成测试。

#### 升级 Azure SDK for Go 核心组件

- **PR：** [#3473 build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azcore from 1.22.0 to 1.24.0](https://github.com/sipeed/picoclaw/pull/3473)
- **作者：** Dependabot
- **状态：** Open
- **版本变化：** `1.22.0 → 1.24.0`
- **预期影响：**
  - 更新 Azure SDK 基础组件；
  - 有助于吸收 SDK 侧的稳定性与兼容性改进；
  - 需要关注与具体 Azure service SDK 的兼容性，以及认证、请求构造等路径的回归测试。

### 3.3 整体推进程度

今日没有版本发布，但有两项大范围集成工作进入关闭状态，说明分支维护和上游同步仍在推进。与此同时，两项依赖升级尚未合并，表明依赖治理尚未完全收口。对于 AI 智能体项目而言，这些改动主要增强的是**底层运行稳定性与可维护性**，对 Agent 能力、工具调用质量和用户体验的直接提升暂不明显。

---

## 4. 社区热点

过去 24 小时没有 Issue 更新，4 条 PR 的评论数和点赞数也均未提供可比较的有效数据，因此**无法形成基于评论数或 reactions 的严格热度排名**。以下列出今日最值得关注、相对更可能影响项目维护面的条目：

1. **[#2810：同步上游约 1095 个提交并移植 MagicForm 定制](https://github.com/sipeed/picoclaw/pull/2810)**  
   热度信号：0 个可见点赞、无评论数据，但变更规模最大。  
   背后诉求：保持长期维护分支与主仓库同步，避免代码漂移、冲突累积及定制功能失效。

2. **[#1558：集中合并四项历史修复](https://github.com/sipeed/picoclaw/pull/1558)**  
   热度信号：0 个可见点赞、无评论数据。  
   背后诉求：推动已经拆分或长期开放的问题修复进入统一代码线，降低维护债务。

3. **[#3474：升级 AWS SDK for Go v2](https://github.com/sipeed/picoclaw/pull/3474)** 与 **[#3473：升级 Azure SDK for Go `azcore`](https://github.com/sipeed/picoclaw/pull/3473)**  
   热度信号：均无可见点赞或评论数据。  
   背后诉求：持续更新云服务依赖，吸收上游修复，并控制供应链与兼容性风险。

**社区观察：** 当前动态主要由机器人依赖更新和集中式维护 PR 构成，缺少用户发起的讨论。社区参与度偏低，暂时未形成明确的产品需求共识。

---

## 5. Bug 与稳定性

过去 24 小时没有新建或活跃 Issue，因此**没有新报告的 Bug、崩溃或回归问题**。

### 间接影响稳定性的事项

- **[#1558](https://github.com/sipeed/picoclaw/pull/1558)** 集中合入四项历史修复，属于明确的稳定性改进；但摘要未披露每项修复内容，无法进一步标注严重程度或验证状态。
- **[#2810](https://github.com/sipeed/picoclaw/pull/2810)** 涉及大规模上游同步和目录结构调整，潜在风险主要来自合并遗漏、路径迁移遗漏及定制代码兼容性变化。
- **[#3474](https://github.com/sipeed/picoclaw/pull/3474)** 和 **[#3473](https://github.com/sipeed/picoclaw/pull/3473)** 是依赖升级，可能修复上游 SDK 问题，但也存在 API 行为变化或传递依赖冲突风险；在合并前均缺少可见的测试反馈。

**严重程度排序：**

1. **高关注但非已确认 Bug：** [#2810](https://github.com/sipeed/picoclaw/pull/2810) 大规模同步后的回归风险；
2. **中关注：** [#3474](https://github.com/sipeed/picoclaw/pull/3474) 与 [#3473](https://github.com/sipeed/picoclaw/pull/3473) 的依赖兼容性风险；
3. **已知问题修复：** [#1558](https://github.com/sipeed/picoclaw/pull/1558) 纳入的历史修复。

目前没有与某个新 Bug 一一对应的公开 fix PR，但上述历史修复汇总 PR 可视为对既有问题的修复承接。

---

## 6. 功能请求与路线图信号

过去 24 小时没有新 Issue，也没有明确提出新功能的用户反馈，因此**没有足够证据判断某项新需求将进入下一版本**。

可从现有 PR 观察到以下路线图信号：

- **持续维护上游兼容性：**  
  [#2810](https://github.com/sipeed/picoclaw/pull/2810) 表明项目需要持续处理上游重构、目录迁移和定制代码前向移植。

- **云服务 SDK 持续升级：**  
  [#3474](https://github.com/sipeed/picoclaw/pull/3474) 与 [#3473](https://github.com/sipeed/picoclaw/pull/3473) 表明 AWS 与 Azure 相关集成仍处于依赖维护阶段。若两项通过完整测试，下一版本可能间接受益于 SDK 修复，但当前没有发布计划可确认。

- **历史修复逐步收口：**  
  [#1558](https://github.com/sipeed/picoclaw/pull/1558) 反映项目正在清理分散、长期开放的修复分支。

**判断：** 下一阶段更可能是“稳定性、依赖与分支一致性”版本，而不是以大规模新功能为主的版本。是否纳入这些改动，仍需等待 PR 审查、CI 结果及维护者发布计划。

---

## 7. 用户反馈摘要

过去 24 小时没有 Issue 评论，也没有可用的 PR 评论或点赞数据，因此无法从社区反馈中提炼真实的用户痛点、使用场景或满意度。

从代码维护动态可以间接看到的需求包括：

- 用户或维护分支需要稳定运行在较新的上游代码上——见 [#2810](https://github.com/sipeed/picoclaw/pull/2810)；
- AWS、Azure 使用路径需要跟进 SDK 更新——见 [#3474](https://github.com/sipeed/picoclaw/pull/3474) 和 [#3473](https://github.com/sipeed/picoclaw/pull/3473)；
- 分散修复需要更快进入主线——见 [#1558](https://github.com/sipeed/picoclaw/pull/1558)。

这些属于维护者与工程侧诉求，不能替代真实用户反馈。建议后续日报持续跟踪 Issue 评论中的部署场景、模型调用问题、工具执行失败、渠道集成和配置兼容性等主题。

---

## 8. 待处理积压

过去 24 小时没有 Issue 更新，但以下 PR 仍处于开放状态：

1. **[#3474：AWS SDK for Go v2 `1.42.0 → 1.48.0`](https://github.com/sipeed/picoclaw/pull/3474)**  
   - 创建于 2026-11-26；
   - 最后更新于 2026-12-03；
   - 已接近一周未形成明确合并结论；
   - 建议维护者检查 CI、SDK API 兼容性及 AWS 认证/调用链测试。

2. **[#3473：Azure `azcore` `1.22.0 → 1.24.0`](https://github.com/sipeed/picoclaw/pull/3473)**  
   - 创建于 2026-11-26；
   - 最后更新于 2026-12-03；
   - 与 #3474 同期积压，可能反映依赖升级审查资源不足；
   - 建议确认与 Azure service SDK 的兼容矩阵，并完成最小集成测试。

此外，两项 PR 均带有 **stale** 标签，说明它们可能已进入自动陈旧状态。应在自动关闭前完成审查、测试、合并或明确拒绝，避免依赖升级队列长期停滞。

---

## 今日结论

PicoClaw 今日动态以**维护性工作为主**：两项历史大型 PR 关闭，两项云 SDK 依赖升级待处理；没有新 Issue、没有新版本，也没有显著社区讨论。项目的分支同步与修复收口取得进展，但**依赖升级审查和发布交付仍偏慢**。当前健康度可评价为：**代码维护活跃、用户侧声量偏低、版本化交付不足；短期重点应是完成两项依赖 PR 的验证，并确保大规模上游同步后的回归测试充分。**

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**统计日期：2026-12-04**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**  
**项目地址：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

---

## 1. 今日速览

过去 24 小时项目共更新 **2 条 Issues**、**13 条 PR**，其中 **12 条 PR 已合并或关闭，1 条仍待合并**，整体开发吞吐较高。  
今日改动主要覆盖 **决策模型扩展、连接器授权与市场、远程 Agent/Worker、即时通信媒体与提醒、桌面端打包稳定性** 等方向，说明项目正在同步推进模型能力、企业服务集成和远程执行链路。  
社区问题侧出现两项明显反馈：一是 **DSH Web 视图入口缺失导致 Web-only 插件不可发现**，二是 **用户账号被禁用后的申诉与解封路径不足**。  
当日没有新版本发布，代码层面的多项修复尚未形成可验证的正式发行版本；结合仍有 [#3287](https://github.com/netease-youdao/LobsterAI/pull/3287) 待合并，当前项目健康度可评估为 **开发活跃、集成推进明显，但发布与用户支持闭环仍需加强**。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此暂无正式版本更新说明、破坏性变更或升级迁移指引。

不过，今日代码变更已涉及模型配置、连接器授权、定时提醒、远程 Worker 和打包流程等关键模块。后续正式发布前建议重点验证：

- 自定义决策模型 ID、API Key 与模型发现流程是否兼容既有配置；
- 企查查、企微等连接器的 OAuth 授权保存及恢复逻辑；
- 远程 Worker 的动态清单与 ASAR 打包校验；
- 泡泡定时群提醒的原生 `@` 成员语义；
- DSH Web 视图入口是否已恢复。

---

## 3. 项目进展

### 3.1 决策模型支持扩展

[#3287 feat(decision-model): 支持 Clef 等兼容模型的配置、拉取与测试](https://github.com/netease-youdao/LobsterAI/pull/3287)  
**状态：待合并**

该 PR 将自定义决策接口中固定使用的 `model: jev-latest` 改为可配置模型 ID，并支持：

- 按渠道保存模型 ID 与 API Key；
- 复用既有模型发现逻辑，拉取 TypeSafe、OpenRouter 及自定义兼容接口的候选模型；
- 对当前草稿配置执行测试；
- 在模型未返回名称时按所选模型进行回退；
- 保留原有 Jev 渠道默认模型，降低对现有用户配置的破坏性影响。

这是今日唯一开放待审的核心功能 PR，若通过 CI 和兼容性验证，可能成为下一版本的重要能力项。

### 3.2 企业连接器授权与市场体验

[#3285 fix(connectors): complete qichacha sign-in and align marketplace tabs](https://github.com/netease-youdao/LobsterAI/pull/3285)  
**状态：已关闭**

主要推进：

- 打通企查查六项数据服务的应用内授权；
- 主进程接收隐藏页面回调，并对各服务分别校验授权；
- 所有授权完成后统一保存配置；
- 增加授权成功页及自动关闭行为；
- 引擎同步失败时提供重新同步提示；
- 统一连接器页与技能、套件页的说明和页签布局；
- 区分“市场”与“已安装”视图。

该变更显著提升了连接器从安装、授权到状态管理的完整度。

### 3.3 授权恢复、IM 图片发送与连接器布局

[#3277 fix(connectors): improve authorization recovery, IM image delivery, and marketplace layout](https://github.com/netease-youdao/LobsterAI/pull/3277)  
**状态：已关闭**

主要改进包括：

- 企业微信返回 `853004` 时记录“授权过期”，并提供扫码恢复入口；
- 连接状态检查超过 5 秒时支持重试、取消安装和重新开始；
- 根据北大法宝 MCP 工具的实际就绪状态决定是否打开示例；
- 兼容旧版主进程的状态查询接口；
- 修复企业微信、飞书、钉钉回复图片时，本地文件识别与媒体发送异常；
- 调整连接器市场及已安装卡片、启停开关、示例对话标签等布局。

这批变更同时处理了授权异常和消息媒体发送两类高频企业使用场景。

### 3.4 远程 Agent 与远程连接链路

今日存在多个远程功能相关 PR：

- [#3286 fix(remote): recover turns with name-only subagent activations](https://github.com/netease-youdao/LobsterAI/pull/3286) — 已关闭  
- [#3284 Feat/liuzhq remote app](https://github.com/netease-youdao/LobsterAI/pull/3284) — 已关闭  
- [#3283 fix(remote): preserve turn outcome after verified idle job settlement](https://github.com/netease-youdao/LobsterAI/pull/3283) — 已关闭  
- [#3282 fix(remote): repair policy-notice turns and recover legacy input fence](https://github.com/netease-youdao/LobsterAI/pull/3282) — 已关闭  
- [#3281 Feat/liuzhq remote app](https://github.com/netease-youdao/LobsterAI/pull/3281) — 已关闭  
- [#3278 Feat/liuzhq remote app](https://github.com/netease-youdao/LobsterAI/pull/3278) — 已关闭  
- [#3276 Feat/dsh remote connect](https://github.com/netease-youdao/LobsterAI/pull/3276) — 已关闭  

这些 PR 聚焦子 Agent 激活、轮次结果保留、策略提示轮次修复、旧输入围栏兼容、远程应用接入以及 DSH 远程连接。其提交说明相对简略，难以仅凭摘要逐项判断最终合并内容，但整体表明远程执行功能正进入密集修复和收口阶段。

### 3.5 定时群提醒的原生成员提及

[#3279 fix(popo): restore native mentions in scheduled group reminders](https://github.com/netease-youdao/LobsterAI/pull/3279)  
**状态：已关闭**

该 PR 修复泡泡群定时提醒“创建成功但不投递”、以及成员被当作普通文本发送的问题，并新增：

- 创建或修改定时提醒时保存群、机器人实例及指定成员；
- 支持从“@ 我”、原生成员选择及明确账号识别接收人；
- 定时触发时使用泡泡原生成员提醒字段；
- 兼容旧任务中保存的成员标记；
- 长消息分段时避免重复提醒同一成员；
- 桌面端定时任务编辑器支持设置群内 `@` 成员，并展示已选成员。

这是对实际企业群聊场景中较明确的稳定性与可用性修复。

### 3.6 远程 Worker 动态打包与回归测试

[#3280 fix(packaging): 修复新增远程 Worker 后的打包校验失败](https://github.com/netease-youdao/LobsterAI/pull/3280)  
**状态：已关闭**

主要变化：

- 移除固定“8 个 Worker”的假设；
- 使用通配符解包远程 Worker；
- 按 `RemoteWorkerFile` 清单逐项校验解包标记与文件大小；
- 新增 ASAR 打包回归测试；
- 覆盖正常解包、文件缺失和文件截断场景。

该修复降低了新增远程 Worker 后构建失败的风险，对持续扩展远程能力具有直接保障作用。

---

## 4. 社区热点

### 4.1 DSH Web 视图入口缺失

[#3289 DSH Web 视图缺少可发现的入口：「打开 DSH 生态视图」按钮已消失](https://github.com/netease-youdao/LobsterAI/issues/3289)  
**状态：开放｜评论：1｜点赞：0**

这是今日最具产品影响的问题。用户在桌面端 `2026.12.3` 中发现：

- `dsh web` 实际已经启动，并输出本地访问地址；
- 设置页语言包仍保留“打开 DSH 生态视图”文案；
- 渲染层却没有对应调用入口；
- “更多操作”菜单中只剩重启引擎、打开插件数据目录和高级运行模式；
- 标注为“仅 Web 视图”的插件因此缺少可达界面。

**核心诉求：** 恢复 DSH Web 视图的可发现入口，确保 Web-only 插件能够从桌面端正常访问。  
**社区信号：** 当前评论与点赞均为 1/0，尚未形成高热度讨论，但该问题直接阻断插件使用路径，属于应优先处理的可发现性与功能可达性问题。

### 4.2 账号被禁用后的申诉解封

[#3288 申诉：账号被禁用，申请解封](https://github.com/netease-youdao/LobsterAI/issues/3288)  
**状态：开放｜评论：1｜点赞：0**

用户反馈账号被禁用后，网页端与客户端均直接拦截登录，无法进入可查看 UID 的页面，因此无法在 GitHub 补充有效账号信息，只能通过公开 Issue 申请解封。

**核心诉求：**

- 提供明确的账号申诉、身份核验和人工处理渠道；
- 避免用户因无法登录而丢失 UID 等关键排障信息；
- 提升账号封禁提示中的可操作指引。

**社区信号：** 热度暂低，但这是账号级阻塞问题，严重时会导致用户完全无法使用服务，应纳入客服与账号治理流程。

### 4.3 决策模型兼容能力 PR

[#3287 支持 Clef 等兼容模型的配置、拉取与测试](https://github.com/netease-youdao/LobsterAI/pull/3287)  
**状态：开放待合并｜评论与点赞暂无**

虽然尚无社区互动，但它是今日唯一待合并 PR，且直接回应 Radeon Cloud `Clef` 等兼容模型无法调用的问题，功能价值较高。

---

## 5. Bug 与稳定性

### 严重

#### 账号被禁用导致客户端和网页端均无法登录

- Issue：[#3288](https://github.com/netease-youdao/LobsterAI/issues/3288)
- **是否有对应 fix PR：未发现**
- **影响范围：** 账号级、跨 Web 与客户端
- **稳定性风险：** 用户无法进入应用，也无法通过产品页面获取 UID 或完成身份核验。

当前未看到公开的代码修复 PR。该问题可能属于权限或客服流程，但即便无需代码修改，也应补充正式申诉渠道与响应 SLA。

### 高

#### DSH Web 视图无桌面入口，Web-only 插件不可达

- Issue：[#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)
- **是否有对应 fix PR：未发现**
- **影响范围：** DSH 生态视图及所有仅 Web 视图插件
- **稳定性风险：** 功能虽然已启动，但用户无法发现和访问。

这更接近功能可达性回归。未发现明确修复 PR，预计需要恢复设置页按钮或重新提供插件详情页入口。

#### 定时群提醒创建成功但未投递，成员提及退化为普通文本

- 修复 PR：[#3279](https://github.com/netease-youdao/LobsterAI/pull/3279)
- **是否已有 fix PR：有，已关闭**
- **影响范围：** 泡泡群聊定时提醒、原生成员 `@`

从标题判断已有关闭记录，但“已关闭”不等同于确认已合并；应进一步核对合并状态和目标发行版本。

#### 远程任务轮次恢复与策略提示处理异常

相关 PR：

- [#3286](https://github.com/netease-youdao/LobsterAI/pull/3286)
- [#3283](https://github.com/netease-youdao/LobsterAI/pull/3283)
- [#3282](https://github.com/netease-youdao/LobsterAI/pull/3282)

**是否已有 fix PR：有，均已关闭。**

这些变更涉及名称型子 Agent 激活、任务空闲结算后的轮次结果保留、策略通知轮次及旧输入围栏恢复。由于多条 PR 标题相近，可能对应同一远程链路的连续修复，建议确认是否均已实际合并，而非仅关闭或被后续 PR 取代。

### 中

#### 企业微信授权过期后缺少恢复路径

- 修复 PR：[#3277](https://github.com/netease-youdao/LobsterAI/pull/3277)
- **是否已有 fix PR：有，已关闭**
- **影响范围：** 企业微信连接器及关联任务

修复覆盖 `853004` 授权过期、扫码恢复、状态检查超时重试和重新安装流程。

#### IM 图片发送失败

- 修复 PR：[#3277](https://github.com/netease-youdao/LobsterAI/pull/3277)
- **是否已有 fix PR：有，已关闭**
- **影响范围：** 企业微信、飞书、钉钉

问题集中在本地文件识别与媒体发送链路。

#### 新增远程 Worker 后打包校验失败

- 修复 PR：[#3280](https://github.com/netease-youdao/LobsterAI/pull/3280)
- **是否已有 fix PR：有，已关闭**
- **影响范围：** 发布构建、ASAR 打包、远程 Worker

通过动态清单和回归测试降低文件缺失、截断及 Worker 数量变化造成的构建失败。

---

## 6. 功能请求与路线图信号

### 6.1 支持 Clef 等兼容决策模型

- PR：[#3287](https://github.com/netease-youdao/LobsterAI/pull/3287)
- **纳入下一版本的概率：较高**

这是完整实现而非零散建议，已覆盖配置、模型拉取、测试和回退逻辑。如果 CI 和兼容性验证通过，可优先进入下一版本。

### 6.2 恢复 DSH 生态视图入口

- Issue：[#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)
- **纳入下一版本的概率：较高**

已有国际化文案残留，说明该入口原本存在，当前更像是渲染链路遗漏。修复成本预计较低，但用户影响明确，适合作为近期缺陷修复发布。

### 6.3 增强远程 Agent 与远程连接能力

相关 PR：

- [#3284](https://github.com/netease-youdao/LobsterAI/pull/3284)
- [#3281](https://github.com/netease-youdao/LobsterAI/pull/3281)
- [#3278](https://github.com/netease-youdao/LobsterAI/pull/3278)
- [#3276](https://github.com/netease-youdao/LobsterAI/pull/3276)

**纳入下一版本的概率：中高，但需确认合并状态。**

多个 PR 集中出现说明远程应用、远程 Agent 和 DSH 远程连接是近期研发主线。不过，由于这些 PR 的描述较简略，发布前应确认功能边界、稳定性、权限模型和数据安全要求。

### 6.4 完善连接器市场的安装与已安装管理

相关 PR：

- [#3285](https://github.com/netease-youdao/LobsterAI/pull/3285)
- [#3277](https://github.com/netease-youdao/LobsterAI/pull/3277)

**纳入下一版本的概率：较高。**

企查查授权流程、企微授权恢复、连接器页签与状态管理均已形成较完整的实现，适合在正式版本中通过回归测试后统一交付。

### 6.5 账号申诉与解封自助化

- Issue：[#3288](https://github.com/netease-youdao/LobsterAI/issues/3288)
- **纳入下一版本的概率：中等**

该诉求更可能涉及账号治理、客服后台和通知文案，而非单纯客户端功能。建议至少提供：

- 封禁原因和申诉入口；
- 可在登录前查看或恢复的脱敏账号标识；
- 身份验证材料提交状态；
- 处理时限及结果通知。

---

## 7. 用户反馈摘要

### DSH 生态场景

用户希望使用 `DS Harness Remote` 等 **仅 Web 视图插件**，但安装后无法从桌面端找到打开入口。真实痛点不是插件不能运行，而是：

- 系统已经启动 Web 服务，用户却无法发现；
- 设置文案仍显示相关功能，容易造成“功能丢失”的判断；
- 用户只能从日志中手动提取本地 URL 和 token，门槛过高。

相关反馈：[#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)

### 被禁用账号场景

用户在被封禁后遭遇明显的 **反馈闭环缺失**：

- 客户端与网页端均无法登录；
- 无法查看 UID；
- 无法进入设置或提交产品内申诉；
- 最终只能通过 GitHub 公开 Issue 申请解封。

这表明账号异常场景需要更明确的自助恢复或人工服务入口。相关反馈：[#3288](https://github.com/netease-youdao/LobsterAI/issues/3288)

### 企业服务连接场景

从已关闭 PR 可以归纳出用户侧主要不满意点：

- 企查查多服务授权流程不完整；
- 企微授权过期后无法方便恢复；
- 连接器状态检查过慢且缺少重试；
- 企业微信、飞书、钉钉图片发送失败；
- 连接器市场与已安装列表的信息架构不够清晰。

对应改进：[#3285](https://github.com/netease-youdao/LobsterAI/pull/3285)、[#3277](https://github.com/netease-youdao/LobsterAI/pull/3277)

### 群定时提醒场景

泡泡群提醒存在两个直接影响任务执行的问题：

- 定时任务显示创建成功，实际不投递；
- 指定成员被当作普通文本，未触发原生提及。

相关修复：[#3279](https://github.com/netease-youdao/LobsterAI/pull/3279)

---

## 8. 待处理积压

> 今日数据未提供更长期的 Issue/PR 清单，因此无法确认具体“长期未响应”数量。以下为当前已识别、仍开放且需要维护者优先响应的事项。

### 高优先级：DSH Web 视图入口

- [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)
- **当前状态：开放**
- **建议：** 明确认领负责人，确认是恢复设置页按钮、补充插件详情页入口，还是调整插件安装完成后的引导；修复后增加桌面端回归测试。

### 高优先级：账号禁用申诉

- [#3288](https://github.com/netease-youdao/LobsterAI/issues/3288)
- **当前状态：开放**
- **建议：** 由账号运营或客服团队响应，避免公开 Issue 暴露脱敏手机号等个人信息；核验后给出解封结果，并推动正式申诉入口建设。

### 待审功能：兼容决策模型

- [#3287](https://github.com/netease-youdao/LobsterAI/pull/3287)
- **当前状态：开放待合并**
- **建议：** 优先完成 review 和 CI 验证，重点检查旧配置迁移、API Key 安全存储、模型列表请求失败时的降级行为，以及响应缺少模型名时的回退准确性。

### 发布后验建议

针对以下已关闭 PR，建议维护者核对实际合并状态和目标版本，避免“已关闭但未交付”：

- [#3279](https://github.com/netease-youdao/LobsterAI/pull/3279)
- [#3277](https://github.com/netease-youdao/LobsterAI/pull/3277)
- [#3280](https://github.com/netease-youdao/LobsterAI/pull/3280)
- [#3282](https://github.com/netease-youdao/LobsterAI/pull/3282)
- [#3283](https://github.com/netease-youdao/LobsterAI/pull/3283)
- [#3286](https://github.com/netease-youdao/LobsterAI/pull/3286)

---

## 总体健康度判断

**综合健康度：良好，但存在发布与支持闭环短板。**

- **开发活跃度：高。** 单日 13 条 PR，方向覆盖面广，功能、修复、测试和打包均有推进。
- **工程稳定性：中上。** 今日多项变更直接处理授权、消息发送、定时提醒、远程轮次和打包回归等稳定性问题。
- **用户支持能力：偏弱。** DSH 入口缺失与账号封禁申诉都暴露出可发现性、异常恢复和服务入口不足。
- **发布节奏：偏慢。** 当日没有版本发布，大量已关闭 PR 的最终合并与交付状态需要进一步确认。
- **近期重点：** 合并 [#3287](https://github.com/netease-youdao/LobsterAI/pull/3287)，修复 [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)，响应并闭环 [#3288](https://github.com/netease-youdao/LobsterAI/issues/3288)，随后统一完成远程、连接器和打包相关改动的回归验证与版本发布。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**日期：2026-12-04**  
**数据范围：过去 24 小时 GitHub 更新**  
**项目健康度：偏高，但稳定性债务与长周期功能积压并存**

## 1. 今日速览

过去 24 小时共更新 **29 条 Issues**（24 条新开或仍活跃、5 条关闭）和 **50 条 PR**（38 条待合并、12 条合并或关闭），整体开发活跃度较高，并发布 **v2.3.1-beta.2** 预发布版本。当前工作主要围绕三条主线展开：一是修复 Agent Loop、工具调用、通道重连和 Console 交互等稳定性问题；二是推进本地模型、记忆后端、插件治理与多通道展示等能力；三是处理 Creator App 中一批 JSON 解析和视频记忆边界条件缺陷。  
项目当前呈现出“**提交和讨论热度高、发布节奏快，但长期任务可靠性仍不足**”的状态。大量 PR 已进入待审核区，同时若干影响长任务执行的机制性问题仍处于开放状态，说明功能扩张速度已经超过部分核心链路的成熟度。

---

## 2. 版本发布

### v2.3.1-beta.2

- **版本类型**：Beta 预发布
- **发布时间**：2026-12-03
- **Release 链接**：https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2
- **安装验证 Issue**：https://github.com/agentscope-ai/QwenPaw/issues/9045

公开 Release Notes 显示，该版本包含以下调整：

- 插件 RPC 请求处理器增加未处理异常日志，降低插件故障静默发生的概率：  
  https://github.com/agentscope-ai/QwenPaw/pull/8818
- 修复 Console 工具配置刷新死循环：  
  https://github.com/agentscope-ai/QwenPaw/pull/8862
- 包含测试与稳定性相关修订。

#### 破坏性变更

- Release Notes 未明确声明破坏性 API 变更。
- 但该版本仍处于 **Beta** 阶段，且社区反馈显示存在明文 HTTP、控制台并发提交和插件恢复流程等兼容性问题，不建议直接用于要求严格稳定性的无人值守生产环境。

#### 迁移与升级注意事项

1. **使用自定义 OpenAI-compatible Provider 的用户**应重点检查模型上下文窗口识别问题。系统此前会忽略接口返回的 `max_input_tokens`，相关修复 PR 已提交但仍待合并：  
   https://github.com/agentscope-ai/QwenPaw/pull/8974
2. **通过 Web UI 或 CLI 配置 `QWENPAW_CORS_ORIGINS` 的用户**，应等待相关修复进入稳定版本后再升级：  
   https://github.com/agentscope-ai/QwenPaw/pull/9054
3. **使用非 HTTPS、非本机 Console 的部署者**需注意 `crypto.randomUUID` 兼容问题；相关 Issue 已关闭，但仍建议通过本地回环地址或 HTTPS 访问：  
   https://github.com/agentscope-ai/QwenPaw/issues/9035
4. Beta 发布后很快出现 `2.3.1b3` 准备发布且撤回 beta.2 恢复流程的 PR，说明 beta.2 可能不是后续首选升级目标：  
   https://github.com/agentscope-ai/QwenPaw/pull/9047

---

## 3. 项目进展

### 3.1 重要 PR 总体状态

过去 24 小时有 **50 条 PR 更新**，其中：

- **38 条待合并**
- **12 条已合并或关闭**
- 展示列表以评论数排序为主，但多数 PR 的评论数为 `undefined`，因此不能将“待合并”直接等同于“尚未获得实质审查”

### 3.2 已关闭或合并的重要 PR

#### 撤回 v2.3.1-beta.2 恢复流程并准备 2.3.1b3

- PR：https://github.com/agentscope-ai/QwenPaw/pull/9047
- 该 PR 已关闭，目标是升级到 `2.3.1b3`，并撤回 beta.2 的恢复运行流程。
- beta.2 的草稿发布、桌面制品提升、公开下载验证和发布 Issue 创建流程已经完成，后续维护正在快速转向新的预发布版本。

#### 修复插件 RPC 异常日志

- PR：https://github.com/agentscope-ai/QwenPaw/pull/8818
- 已进入 v2.3.1-beta.2。
- 插件 RPC 请求处理器发生未捕获异常时现在会留下日志，提升故障可诊断性。

#### 修复 Console 工具配置刷新循环

- PR：https://github.com/agentscope-ai/QwenPaw/pull/8862
- 已进入 v2.3.1-beta.2。
- 解决工具配置更新后反复刷新、影响 Console 使用体验的问题。

### 3.3 值得重点关注的待合并 PR

#### 本地模型运行能力形成完整功能链

以下三个堆叠 PR 共同推进本地模型引擎、GPU 和自动更新能力：

- llama.cpp GPU 控制与运行时自动更新：  
  https://github.com/agentscope-ai/QwenPaw/pull/8649
- 托管式 MLX 引擎与运行时自动更新：  
  https://github.com/agentscope-ai/QwenPaw/pull/8647
- Console 本地引擎、GPU 与自动更新控制：  
  https://github.com/agentscope-ai/QwenPaw/pull/8648

这组变更表明 QwenPaw 正从“依赖远程 API 的 Agent 客户端”向“统一管理本地推理运行时”扩展。由于依赖关系明确、覆盖面较广，可能成为下一批版本的重要功能，但整体 PR 规模达到 XL/XXL，合并和回归测试成本较高。

#### 插件治理与工具调用能力继续扩展

- 插件热重载后的陈旧工具句柄告警：  
  https://github.com/agentscope-ai/QwenPaw/pull/9057
- 仅升级阶段的工具策略钩子：  
  https://github.com/agentscope-ai/QwenPaw/pull/7880
- PowerContext 1.4.1、准备上下文与 Artifact API：  
  https://github.com/agentscope-ai/QwenPaw/pull/8376

这些工作反映出插件生态正在补齐生产化所需的安全边界、生命周期管理和可扩展记忆接口。

#### 通道稳定性与交互改进

- 回收泄漏的活跃路由，避免通道达到容量上限：  
  https://github.com/agentscope-ai/QwenPaw/pull/9027
- 长文本按句子边界切分：  
  https://github.com/agentscope-ai/QwenPaw/pull/9055
- 飞书位置消息转为可读文本：  
  https://github.com/agentscope-ai/QwenPaw/pull/9029
- 紧凑型工具调用展示格式：  
  https://github.com/agentscope-ai/QwenPaw/pull/8610

这些改动直接面向真实 IM 使用体验，尤其是路由泄漏和长文本切分问题，可能对多通道生产部署产生明显价值。

#### Agent 和 Provider 核心修复

- 媒体 URL 被 Provider 拒绝后的恢复：  
  https://github.com/agentscope-ai/QwenPaw/pull/7973
- 识别网关返回的上下文溢出 400：  
  https://github.com/agentscope-ai/QwenPaw/pull/8615
- 识别 OpenAI-compatible 模型发现结果中的 `max_input_tokens`：  
  https://github.com/agentscope-ai/QwenPaw/pull/8974
- Console 侧栏会话切换和过期提交保护：  
  https://github.com/agentscope-ai/QwenPaw/pull/9033

### 3.4 整体推进程度

项目今天在以下方面均有实质推进：

- 发布链路得到一次完整验证；
- Console、插件和 Provider 的稳定性修复持续落地；
- 本地模型、插件治理、记忆接口等中长期能力进入可合并阶段；
- 多通道稳定性和消息质量获得针对性改进。

但核心 Agent Loop 的终止语义、轮询任务识别和最终回答生成仍未完全解决，因此项目“功能面”推进明显快于“任务执行可靠性”的成熟度。

---

## 4. 社区热点

### 4.1 Agent Loop 长期任务稳定性

#### #5101：优化 Agent Loop，保障长自动任务稳定执行

- 状态：OPEN
- 评论数：2
- 创建于 2026-06-11，更新于 2026-12-04
- 链接：https://github.com/agentscope-ai/QwenPaw/issues/5101

这是当前最具代表性的长期稳定性诉求。用户将 QwenPaw 用于文档处理、代码执行等日常自动化流程，反馈长任务、多步骤任务的稳定性和体验仍需提升。

其背后并非单一 Bug，而是一组系统性要求：

- 任务循环需要更清晰的停止条件；
- 工具调用与最终回答需要可靠衔接；
- 后台任务、轮询和异常恢复需要可预测；
- 用户应明确知道任务为何结束、是否成功。

#### #8184：Doom-loop gate 误杀合法轮询

- 状态：OPEN
- 评论数：5
- 链接：https://github.com/agentscope-ai/QwenPaw/issues/8184

这是今日评论最集中的 Issue。问题在于防死循环机制无法区分：

- Agent 真正重复执行同一动作；
- Agent 按任务要求等待正在推进的后台任务。

系统终止合法轮询后，cron 还可能错误记录成功，直接影响自动化结果的可信度。该问题与 #5101 和 #7775 共同指向 Agent Loop 的状态机与终止语义仍需重构。

### 4.2 达到最大迭代次数后没有最终答案

#### #7775：达到 `max_iters` 后直接结束，无最终回答和警告

- 状态：OPEN
- 评论数：2
- 链接：https://github.com/agentscope-ai/QwenPaw/issues/7775

当 ReAct 回合在工具调用阶段耗尽迭代预算时，用户只能看到中间工具输出，既没有最终助手回答，也没有“达到最大迭代次数”的警告。这会直接影响用户对任务成功率的判断，也是 Agent Loop 可靠性中的高优先级问题。

### 4.3 飞书通道断线后不重连

#### #8991：飞书服务端轮换长连接后彻底失联

- 状态：OPEN
- 评论数：2
- 链接：https://github.com/agentscope-ai/QwenPaw/issues/8991

用户反馈此前数次长连接轮换均能在数秒内恢复，但一次轮换后持续约 14 分钟无重连，最终需要人工介入。Agent 和 Console 均正常，只有飞书通道返回 `CHANNEL_NOT_CONNECTED`。

核心诉求是：

- 长连接断开后的自动重连；
- 心跳与轮换异常检测；
- 明确的故障日志和告警；
- 通道状态自动恢复，而非依赖人工重启。

### 4.4 Creator App 缺陷集中反馈

多个 Creator App 问题由同一贡献者系统整理并重新提交，形成一组热点：

- JSON Pointer 负数索引错误写入数组末项：  
  https://github.com/agentscope-ai/QwenPaw/issues/8904
- 结构化输出遇到前置文本括号时解析失败：  
  https://github.com/agentscope-ai/QwenPaw/issues/8914
- video_memory 周边文本含杂散括号时 JSON 误解析：  
  https://github.com/agentscope-ai/QwenPaw/issues/8916
- video_memory 合并图谱时根主题为空或类型异常导致崩溃：  
  https://github.com/agentscope-ai/QwenPaw/issues/8931
- video_memory 分段可能超过 `max_scene_sec`：  
  https://github.com/agentscope-ai/QwenPaw/issues/8930

其中部分已有对应修复 PR：

- 根主题和空值处理：  
  https://github.com/agentscope-ai/QwenPaw/pull/8933
- 视频分段长度限制：  
  https://github.com/agentscope-ai/QwenPaw/pull/8932

这组反馈反映出 Creator App 对 LLM 非结构化输出、空值和协议边界的防御能力不足。

### 4.5 本地模型集成需求

#### #9019：接入国产决策模型 zleap

- 状态：OPEN
- 评论数：3
- 链接：https://github.com/agentscope-ai/QwenPaw/issues/9019

用户希望接入国产决策模型，反映出生态兼容和模型选择仍是核心采用障碍。不过目前没有对应 PR，短期内更可能通过通用 OpenAI-compatible Provider 接入，而非为单一模型建立专用适配层。

---

## 5. Bug 与稳定性

以下按严重程度排序。

### 严重级别：S1——可能导致任务失败或错误状态

#### 1. 合法轮询被 doom-loop gate 终止，且 cron 记录假成功

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8184
- **状态**：OPEN
- **已有明确 fix PR**：否
- **影响**：后台任务实际仍在推进，但被误判为死循环；任务终止后 cron 可能错误记录成功。
- **建议**：优先修正任务状态机，而不是仅放宽循环阈值；需区分“同一工具无进展重复”和“等待外部状态变化”。

#### 2. `max_iters` 耗尽后无最终回答、无警告

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/7775
- **状态**：OPEN
- **已有明确 fix PR**：否
- **影响**：用户无法区分任务成功、异常终止和预算耗尽，自动化编排也可能将不完整结果视为完成。

#### 3. 仅含工具调用的回复被当作普通文本发送，工具从未执行

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/9004
- **状态**：OPEN
- **已有明确 fix PR**：摘要中未显示明确对应 PR
- **影响**：Agent 原本要求执行工具，但通道收到的是原始工具调用标记，属于语义级执行失败。

#### 4. 飞书长连接轮换后持续失联

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8991
- **状态**：OPEN
- **已有明确 fix PR**：部分相关修复已存在，可提升通道可靠性：  
  https://github.com/agentscope-ai/QwenPaw/pull/9027
- **补充说明**：该 PR 主要处理泄漏路由，不等同于完整的飞书重连机制修复。

### 严重级别：S2——核心功能错误、数据损坏风险或部署兼容问题

#### 5. OpenAI-compatible 模型发现忽略 `max_input_tokens`

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8890
- **状态**：OPEN
- **已有 fix PR**：  
  https://github.com/agentscope-ai/QwenPaw/pull/8974
- **影响**：模型上下文窗口可能被错误识别为默认值，造成请求提前溢出或截断策略失准。

#### 6. 飞书位置消息被静默丢弃

- 对应 PR：  
  https://github.com/agentscope-ai/QwenPaw/pull/9029
- **状态**：待合并
- **影响**：用户分享位置卡片时，Agent 无法获取任何文本信息。

#### 7. Git 排除规则对含模式字符的项目名失效

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/9025
- **状态**：OPEN
- **已有明确 fix PR**：否
- **影响**：包含 `[lang]`、`#docs`、`!notes` 等字符的目录名可能使 Mission 生成文件未被正确忽略。

#### 8. Creator App JSON Pointer 负索引写入错误元素

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8904
- **状态**：OPEN
- **已有明确 fix PR**：摘要中未显示
- **影响**：非法负索引没有按 RFC 6901 拒绝，反而可能静默写入数组最后一项，造成数据损坏。

#### 9. Creator App 结构化 JSON 提取对括号噪声不稳健

- Issues：
  - https://github.com/agentscope-ai/QwenPaw/issues/8914
  - https://github.com/agentscope-ai/QwenPaw/issues/8916
- **状态**：OPEN
- **已有明确 fix PR**：摘要中未显示
- **影响**：LLM 输出中的引用、前后说明或杂散括号可能导致解析失败或解析到错误片段。

#### 10. `chats.json` 无注册聊天，部分 session 文件未被处理

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8979
- **状态**：OPEN
- **已有明确 fix PR**：否
- **影响**：会话索引与磁盘 session 文件不一致，可能造成会话不可见、迁移不完整或数据残留。

### 严重级别：S3——局部体验、兼容性与开发流程问题

#### 11. `_first_text_in_list()` 遇到前导空文本块时丢失真实回答

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8906
- **状态**：OPEN
- **已有明确 fix PR**：否

#### 12. `_schema_permits_string()` 忽略 `allOf`

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8910
- **状态**：OPEN
- **已有明确 fix PR**：否
- **影响**：部分带组合约束的工具参数不会从数字等类型强制转换为字符串。

#### 13. video_memory 合并空值导致崩溃

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8931
- **状态**：OPEN
- **已有 fix PR**：  
  https://github.com/agentscope-ai/QwenPaw/pull/8933

#### 14. video_memory 分段超过最大场景时长

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/8930
- **状态**：OPEN
- **已有 fix PR**：  
  https://github.com/agentscope-ai/QwenPaw/pull/8932

#### 15. 1979 年前时间戳导致技能池备份失败

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/9026
- **状态**：OPEN
- **已有明确 fix PR**：否
- **影响**：备份 ZIP 因时间戳早于 1980 年抛出 `ValueError`；修复方向是归档时间戳钳制，而非拒绝原始文件内容。

#### 16. Windows 上 pre-commit mypy 检查失败

- Issue：https://github.com/agentscope-ai/QwenPaw/issues/9044
- **状态**：OPEN
- **已有明确 fix PR**：否
- **影响**：Windows 贡献者无法通过文档承诺的 mypy 检查，Linux CI 却保持绿色，形成平台质量门禁差异。

#### 17. Web UI/CLI 配置的 CORS Origin 未生效

- 对应 PR：  
  https://github.com/agentscope-ai/QwenPaw/pull/9054
- **状态**：待合并
- **影响**：持久化配置与运行时 Origin 校验不一致，重启后仍可能拒绝跨域请求。

#### 18. Console 键盘滚动、桌面外链与明文 HTTP 问题

以下 Issue 已关闭：

- 消息列表无法通过键盘滚动：  
  https://github.com/agentscope-ai/QwenPaw/issues/8844
- Desktop 外链按钮未迁移至 `openExternalLink`：  
  https://github.com/agentscope-ai/QwenPaw/issues/8978
- 明文 HTTP 下 `crypto.randomUUID` 不可用：  
  https://github.com/agentscope-ai/QwenPaw/issues/9035
- 聊天框排版异常：  
  https://github.com/agentscope-ai/QwenPaw/issues/9030

这些关闭说明 Console 和 Desktop 的基础兼容性正在快速补齐，但 HTTP 安全上下文和焦点管理仍需纳入系统级回归测试。

---

## 6. 功能请求与路线图信号

### 6.1 下一版本较可能纳入

#### 本地模型引擎、GPU 与自动更新

关联 PR：

- https://github.com/agentscope-ai/QwenPaw/pull/8649
- https://github.com/agentscope-ai/QwenPaw/pull/8647
- https://github.com/agentscope-ai/QwenPaw/pull/8648

这是今日最明确的路线图信号。功能链已经拆分为 llama.cpp、MLX、Console 三个 PR，且具有合并顺序说明。相比单独 Issue，这类已实现且正在评审的 PR 更可能进入近期版本。

#### Provider 上下文窗口与溢出处理

关联 PR：

- https://github.com/agentscope-ai/QwenPaw/pull/8974
- https://github.com/agentscope-ai/QwenPaw/pull/8615

二者直接解决国产及 OpenAI-compatible 网关接入中的上下文配置问题，也与 #9019、#8890 的需求相呼应，具备较高合并优先级。

#### 飞书消息支持与 IM 输出优化

关联 PR：

- https://github.com/agentscope-ai/QwenPaw/pull/9029
- https://github.com/agentscope-ai/QwenPaw/pull/9055
- https://github.com/agentscope-ai/QwenPaw/pull/8610

飞书位置、长消息切分和工具调用紧凑展示均属于低风险、用户感知强的改进，适合近期发布。

### 6.2 可能进入中期路线图

#### 插件治理与策略钩子

- https://github.com/agentscope-ai/QwenPaw/pull/7880
- https://github.com/agentscope-ai/QwenPaw/pull/9057

“仅升级阶段触发”的策略钩子适合企业审批、风险分类和组织级安全检查，但需要明确 API 稳定性和插件兼容策略，预计不会仓促进入稳定版。

#### PowerContext 和 Artifact API

- https://github.com/agentscope-ai/QwenPaw/pull/8376

该 PR 自 2026-10-22 创建，已进入持续评审阶段，提供了长期上下文、用户画像、原子记忆和经验复用的接口。其价值较高，但依赖 PowerContext 1.4.1 的接口稳定性，预计需要更完整的集成测试。

#### 浏览器截图目录配置与 TTL 清理

- https://github.com/agentscope-ai/QwenPaw/issues/9038

适合作为下一轮存储治理的一部分，与工具结果缓存清理形成配套：

- https://github.com/agentscope-ai/QwenPaw/issues/9039

两者都面向长期运行实例的磁盘占用控制，目前仅有 Issue、尚无明确实现 PR，纳入时间暂不确定。

### 6.3 需求明确但实现路径不明确

#### 接入国产决策模型 zleap

- https://github.com/agentscope-ai/QwenPaw/issues/9019

更现实的路径可能是验证 zleap 是否提供 OpenAI-compatible API，并通过通用 Provider 接入，而不是开发专用 Provider。建议维护者补充兼容性说明或集成示例。

#### 更稳定的长期自动任务执行

- https://github.com/agentscope-ai/QwenPaw/issues/5101

这是影响产品定位的核心路线图，而不只是单个 Bug。建议将其拆分为：

- 循环状态机；
- 最终回答生成；
- 迭代预算告警；
- 后台任务等待语义；
- cron 成功判定；
- 长任务可观测性。

---

## 7. 用户反馈摘要

### 7.1 真实使用场景

用户并不仅在测试单轮问答，而是在把 QwenPaw 用于：

- 文档批量处理；
- 代码执行和自动化工作流；
- NAS 环境中的持续运行；
- 飞书等 IM 通道中的日常交互；
- 本地模型和国产模型接入；
- Creator App 中的结构化内容与视频处理。

这表明用户需求已经由“对话式助手”转向“长期运行、可审计、可恢复的个人 AI 执行系统”。

### 7.2 主要痛点

#### 长任务无法稳定完成

用户希望 Agent 在多步骤、自动轮询和后台任务场景中保持连续执行，但当前存在：

- 合法轮询被终止；
- 达到迭代上限后无最终答案；
- 任务终止与 cron 成功状态不一致。

相关链接：

- https://github.com/agentscope-ai/QwenPaw/issues/5101
- https://github.com/agentscope-ai/QwenPaw/issues/8184
- https://github.com/agentscope-ai/QwenPaw/issues/7775

#### IM 通道“表面健康、实际不可用”

飞书问题中，应用主进程、Console 和 Agent 都正常，但飞书回复持续失败。这对用户而言尤其难以诊断，因为系统整体状态看似正常，只有实际消息链路已经中断：

- https://github.com/agentscope-ai/QwenPaw/issues/8991

#### NAS 场景性能体验下降

用户反馈新版在 NAS 上运行越来越卡，并怀疑与功能增加和内存占用有关：

- https://github.com/agentscope-ai/QwenPaw/issues/9056

目前尚无性能采样或明确根因。该反馈应与长期任务、浏览器截图、工具结果 offloader 等存储和资源治理问题联合评估。

#### 模型接入信息不准确

自定义 OpenAI-compatible Provider 即使返回了真实上下文窗口，系统仍可能按默认 128K 处理，直接影响长对话和长文档任务：

- https://github.com/agentscope-ai/QwenPaw/issues/8890

#### Creator App 对真实 LLM 输出不够稳健

用户集中报告空文本、空值、JSON 前后夹杂括号、非法索引等问题，表明测试数据与真实模型输出之间存在差距：

- https://github.com/agentscope-ai/QwenPaw/issues/8906
- https://github.com/agentscope-ai/QwenPaw/issues/8910
- https://github.com/agentscope-ai/QwenPaw/issues/8914
- https://github.com/agentscope-ai/QwenPaw/issues/8916
- https://github.com/agentscope-ai/QwenPaw/issues/8904

### 7.3 积极信号

- Console 键盘滚动、桌面外链、明文 HTTP、聊天排版等问题得到关闭，表明近期对用户直接暴露的问题响应速度较快：  
  https://github.com/agentscope-ai/QwenPaw/issues/8844  
  https://github.com/agentscope-ai/QwenPaw/issues/8978  
  https://github.com/agentscope-ai/QwenPaw/issues/9035  
  https://github.com/agentscope-ai/QwenPaw/issues/9030
- v2.3.1-beta.2 完成了自动发布和安装验证流程，发布工程逐步成熟：  
  https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.2  
  https://github.com/agentscope-ai/QwenPaw/issues/9045
- Creator App 的部分缺陷已有针对性 PR，说明社区修复闭环正在形成：  
  https://github.com/agentscope-ai/QwenPaw/pull/8932  
  https://github.com/agentscope-ai/QwenPaw/pull/8933

---

## 8. 待处理积压

### 8.1 长期开放的核心 Issue

#### Agent Loop 长任务稳定性

- https://github.com/agentscope-ai/QwenPaw/issues/5101
- 自 2026-06-11 起持续开放，已经跨过多轮版本迭代。
- 建议维护者将其提升为长期路线图或拆分后的专项跟踪页。

#### 工具调用与最终回答链路

- https://github.com/agentscope-ai/QwenPaw/issues/7775
- 自 2026-09-15 起开放。
- 与当前 Agent Loop、工具调用识别和自动化状态判定直接相关。

#### Doom-loop 与合法轮询的语义冲突

- https://github.com/agentscope-ai/QwenPaw/issues/8184
- 自 2026-10-12 起开放。
- 已积累 5 条评论，是本期评论最集中的 Issue。

### 8.2 长期待审 PR

#### PowerContext 记忆与 Artifact API

- https://github.com/agentscope-ai/QwenPaw/pull/8376
- 创建于 2026-10-22，仍处于待合并状态。
- 涉及外部后端版本、记忆生命周期和读写接口，建议尽快明确维护者结论。

#### 插件升级专用工具策略钩子

- https://github.com/agentscope-ai/QwenPaw/pull/7880
- 创建于 2026-09-19，仍待审核。
- 涉及插件 API 的长期兼容性，不宜无限期保持开放状态。

#### 媒体 URL 被拒后的会话恢复

- https://github.com/agentscope-ai/QwenPaw/pull/7973
- 创建于 2026-09-24，仍待审核。
- 会直接影响包含图片、音频等媒体的长对话稳定性。

#### 网关上下文溢出 400 识别

- https://github.com/agentscope-ai/QwenPaw/pull/8615
- 自 2026-11-07 起待审核。
- 与多个 Provider 和国产模型网关接入相关，建议提高优先级。

#### 紧凑工具调用显示格式

- https://github.com/agentscope-ai/QwenPaw/pull/8610
- 自 2026-11-06 起待审核。
- 实现方向清晰、用户价值直接，建议明确是否纳入下一版。

### 8.3 维护建议

1. **优先清理 Agent Loop 长期问题**，将 #5101、#7775、#8184 统一到同一稳定性路线图。
2. **为 38 条待合并 PR 建立明确处理队列**，尤其是自 9—10 月起仍开放的 #8376、#7880、#7973、#8615。
3. **将 Creator App 的 JSON、空值和协议边界问题集中修复**，避免同类缺陷继续分散出现。
4. **增加 Windows 和 NAS 的持续集成/性能基准**，覆盖 mypy、长期进程资源占用及文件缓存清理。
5. **在发布说明中明确 Beta 与稳定版边界**，尤其标注明文 HTTP、Provider 上下文识别和长任务终止语义等限制。

---

## 项目健康度结论

QwenPaw 当前处于 **高活跃开发期**：版本发布、PR 数量和功能覆盖均表现良好，Console、插件、通道、本地模型和 Creator App 都在持续推进。与此同时，项目最核心的挑战已经从“功能是否足够”转向“长时间、无人值守条件下能否可靠完成并正确报告结果”。

综合判断：

- **开发活跃度：高**
- **发布与工程化：中高**
- **短期问题响应：较好**
- **长任务稳定性：中等偏低**
- **多通道可靠性：中等**
- **Creator App 输入健壮性：中等偏低**
- **PR 积压治理：有改善压力**
- **总体健康度：中高**

在 Agent Loop、轮询判定、最终回答生成和通道自动恢复得到系统性修复前，项目更适合定位为高频迭代的个人 AI 助手平台，而非已经充分满足严格生产 SLA 的无人值守执行系统。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**统计日期：2026-12-04**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**

## 1. 今日速览

- 过去 24 小时共更新 **50 条 Issues**、**50 条 PR**，其中 **40 条 Issue 仍开放或处于活跃状态，10 条已关闭；46 条 PR 待合并，4 条已合并或关闭**，整体活跃度很高。
- 今日无新版本发布，研发重点集中在 **Desktop 重设计回归修复、Gateway/多平台稳定性、备份恢复权限、模型用量统计和插件审批安全**。
- 从已关闭 Issue 可见，Telegram、WhatsApp、Desktop/Webapp、Discord 等近期高影响问题已有部分修复落地；但仍有 **#163777（审批门不可见且静默失效）**、**#96715（配置键误报）** 等高优先级问题开放。
- 今日 PR 数量与 Issue 数量相当，但大量 PR 尚处于待审查状态，显示项目处于 **高并发修复和功能集成阶段**，短期发布节奏可能受代码审查与回归验证压力影响。
- 综合判断：**项目健康度中高，迭代活跃、工程响应积极，但 Desktop 改版和多平台适配带来的回归面较广，需关注合并积压与长期 Issue 的收敛。**

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

### 3.1 今日已关闭的重要问题

#### Telegram DM Topics 内联按钮失效

两个关联 Issue 已关闭：

- [#163068 — `/model` 与选择器按钮在 `callback_query.message` 为空时失效](https://github.com/NousResearch/hermes-agent/issues/163068)
- [#162919 — DM Topics 中 `clarify` 内联按钮提示 “Invalid choice.”](https://github.com/NousResearch/hermes-agent/issues/162919)

**推进结果：** 修复了 Telegram Private Chat Topics 下，客户端未提供 `callback_query.message` 时选择器无法工作的兼容问题。  
**项目意义：** 提升 Telegram 对话主题模式下的模型选择、推理模式与交互式确认可用性。

---

#### WhatsApp 重连后会话凭据损坏

- [#163178 — WhatsApp bridge 重连后出现 Bad MAC / `registered=false` 循环](https://github.com/NousResearch/hermes-agent/issues/163178)

**推进结果：** Issue 已关闭，修复指向 Baileys 信号会话密钥在重连期间损坏的问题。  
**项目意义：** 降低 WhatsApp bridge“进程在线但消息不可收发”的静默故障风险。

---

#### Desktop 新版侧边栏混入 Cron 会话

- [#162955 — Redesigned sidebar 将 Cron 运行会话混入普通聊天列表](https://github.com/NousResearch/hermes-agent/issues/162955)

**推进结果：** 已关闭，新版侧边栏的会话分类得到修正。  
**项目意义：** 恢复普通会话与定时任务会话之间的信息边界，减少用户误判。

---

#### Desktop 归档快捷键作用于错误面板

- [#144163 — `session.archive` 归档侧边栏选中项，而非当前聚焦会话](https://github.com/NousResearch/hermes-agent/issues/144163)

**推进结果：** 已关闭。  
**项目意义：** 修复多标签、多面板环境下的会话操作目标错误，降低误归档风险。

---

#### Gateway 重启期间 Telegram 消息可能丢失

- [#163098 — 带内 SIGUSR1 重启可能在空闲切换时丢失已确认更新](https://github.com/NousResearch/hermes-agent/issues/163098)

**推进结果：** 已关闭。  
**项目意义：** 提升 Gateway 热重启过程中的消息投递可靠性。

---

#### Prompt Cache 保活请求认证失败

- [#159767 — Nous Portal 路由约 50 分钟后保活请求返回 HTTP 401](https://github.com/NousResearch/hermes-agent/issues/159767)

**推进结果：** 已关闭。  
**项目意义：** 修复长会话中 Prompt Cache 保活使用过期凭据的问题，减少缓存命中率下降。

---

#### Discord 适配器致命错误后持久化句柄失效

- [#163284 — `persistence handle used after close` 持续污染后续任务](https://github.com/NousResearch/hermes-agent/issues/163284)

**推进结果：** 已关闭。  
**项目意义：** 避免一次 Discord 适配器故障导致 Gateway 后续所有任务持续失败，提升故障恢复能力。

---

### 3.2 今日待合并 PR 反映的主要推进方向

#### 备份恢复保留 Unix 文件执行权限

- [#163793 — `fix(import)`：恢复脚本时保留执行权限](https://github.com/NousResearch/hermes-agent/pull/163793)
- 对应问题：
  - [#141088 — `hermes import` 丢弃 Unix 文件模式](https://github.com/NousResearch/hermes-agent/issues/141088)
  - [#99259 — 新 `HERMES_HOME` 恢复后所有可执行文件变成 0644](https://github.com/NousResearch/hermes-agent/issues/99259)

**推进内容：** 从备份恢复文件时保留原始执行位，避免技能脚本、Hook 和工具在灾难恢复后无法直接执行。  
**判断：** P2 安全/可靠性修复，已有明确 fix PR，预计优先级较高。

---

#### Desktop 重设计回归修复集中推进

- [#163745 — 侧边栏搜索结果错误显示为“30 天”](https://github.com/NousResearch/hermes-agent/pull/163745)
- [#163756 — Composer “+”、麦克风和 Send 垂直对齐](https://github.com/NousResearch/hermes-agent/pull/163756)
- [#163797 — “Plugins & skills” 重命名为 “Hermes Market”](https://github.com/NousResearch/hermes-agent/pull/163797)
- [#163798 — 非当前聊天完成后发送桌面通知](https://github.com/NousResearch/hermes-agent/pull/163798)

**推进内容：** 修复新版 Desktop 的时间显示、控件布局、导航命名与后台任务通知。  
**判断：** Desktop 改版已进入密集回归收敛阶段，#163051 的总跟踪 Issue 将继续承担集中验收作用。

---

#### 设置页面搜索能力

- [#163787 — 为 Settings 菜单和长设置页增加搜索](https://github.com/NousResearch/hermes-agent/pull/163787)

**推进内容：** 支持设置菜单、页面顶部搜索框以及 `⌘F` / `Ctrl+F` 快捷键。  
**判断：** 明显改善 Desktop 新版的可发现性和长设置页维护成本，较可能进入下一版本。

---

#### 原生 Anthropic 辅助调用计费修复

- [#163771 — 记录原生 Anthropic 辅助调用的 token 用量](https://github.com/NousResearch/hermes-agent/pull/163771)
- 对应问题：
  - [#163770 — Anthropic 辅助调用未写入 session usage](https://github.com/NousResearch/hermes-agent/issues/163770)

**推进内容：** 修正 Anthropic 与 OpenAI usage 数据结构不匹配，避免标题生成、视觉处理、上下文压缩等调用被记录为零 token。  
**判断：** 已形成直接对应的 fix PR，属于应尽快合入的计费准确性修复。

---

#### 插件审批绑定最终工具参数

- [#121005 — 将插件审批绑定到 modifier 处理后的最终参数](https://github.com/NousResearch/hermes-agent/pull/121005)

**推进内容：** 审批请求包含最终工具参数快照，并对敏感值脱敏；覆盖“审批后参数又被 modifier 修改”的场景。  
**判断：** 安全价值高，但 PR 创建时间较长、变更面较大，需重点审查合并。

---

#### CLI 单次执行模式

- [#163782 — 增加 owner-routed one-shot execution modes](https://github.com/NousResearch/hermes-agent/pull/163782)

**推进内容：** 为顶层 `-z` 增加 opt-in 的 `agent/auto/direct/bounded` 模式；默认可仍保持 agent 模式，并识别字面回复及严格分隔的内联分类/抽取任务。  
**判断：** 对自动化调用和脚本化 Agent 使用价值较高，是明显的下一版本候选能力。

---

#### Docker 数据持久化

- [#163795 — 使用 `HERMES_PERSIST_DATA_DIR` 将 Hermes Home 指向持久化存储](https://github.com/NousResearch/hermes-agent/pull/163795)

**推进内容：** Docker 启动前将 `/opt/data` 链接到外部持久化目录，未设置时保持原行为。  
**判断：** 改善容器升级、替换和云部署的数据保留能力，迁移成本较低。

---

#### 插件依赖复用与更新通道修复

- [#158808 — 复用已锁定的原生插件依赖，避免重新解析整个运行时](https://github.com/NousResearch/hermes-agent/pull/158808)
- [#163786 — 从根配置解析每次安装的更新通道](https://github.com/NousResearch/hermes-agent/pull/163786)

**推进内容：** 减少插件启用时的网络解析和全量依赖重建；修复 Profile 中更新通道读取错误。  
**判断：** 有望降低插件安装、更新和 CI 构建的不稳定性。

---

#### 其他已形成 fix PR 的问题

- [#163790 — FAL 上 GPT Image 2 改用 `openai/gpt-image-2`](https://github.com/NousResearch/hermes-agent/pull/163790)
  - 对应：[Issue #163790 相关问题描述](https://github.com/NousResearch/hermes-agent/issues/163790)
- [#163750 — 区域 locale 回退到语言，避免列出国家](https://github.com/NousResearch/hermes-agent/pull/163750)
- [#112174 — Desktop Bot Profile 模型选择器感知 Provider](https://github.com/NousResearch/hermes-agent/pull/112174)
- [#163755 — Checkpoint 文件计数增加时间预算并快速失败](https://github.com/NousResearch/hermes-agent/pull/163755)
- [#129139 — 子进程 PYTHONPATH 移除启动依赖路径](https://github.com/NousResearch/hermes-agent/pull/129139)
- [#163776 — CI 单元测试使用持久化 pytest worker 池](https://github.com/NousResearch/hermes-agent/pull/163776)

**整体进展判断：** 今日已有多项用户可见问题完成修复或进入可合并状态，覆盖 Desktop、Gateway、Telegram、WhatsApp、备份恢复、计费和 CI；但尚无新版本发布，说明本轮修复仍在合并、测试和发布准备阶段。

---

## 4. 社区热点

### 4.1 评论最多的 Issue：长期记忆与压缩架构 RFC

- [#143379 — RFC: THE DOC-CHAIN SUBSTRATE'S NETWORK](https://github.com/NousResearch/hermes-agent/issues/143379)
- **评论数：120**，今日更新
- **标签：** security、agent、tools、file、memory、P4、compression

这是本周期讨论热度显著最高的议题。其核心诉求不是单点修复，而是建立一套跨会话、可治理、可压缩且保留来源链的文档/记忆基础设施，使 Agent 在上下文压缩后仍能重读持久记录，而不是要求用户重复提供信息。

**社区关注点：**

1. 长期记忆是否真正可靠、可追溯；
2. 压缩机制会不会破坏原始记录和 provenance；
3. “读取—治理—压缩”之间如何建立稳定协议；
4. 如何避免记忆系统演变为不可审计的数据黑盒。

**意义：** 这是影响 Agent 长期使用体验的核心架构议题，预计不会只以单一补丁落地，而可能演化为后续版本的重要设计基础。

---

### 4.2 配置键误报：影响范围广、用户信任受损

- [#96715 — `hermes config set` 对 242 条运行时有效路径提示“未识别”](https://github.com/NousResearch/hermes-agent/issues/96715)
- **评论数：6**，今日更新

用户明确指出，`stt.provider`、`image_gen.provider` 等实际会被运行时读取的键仍被判定为未识别。问题源于校验器只遍历 `DEFAULT_CONFIG`，没有覆盖运行时配置路径。

**背后诉求：**

- 配置校验应覆盖完整运行时 schema，而不是仅检查默认模板；
- 用户需要可信的“未知键”提示，避免每次写入都产生误报警告；
- 该问题跨 CLI、Agent、Gateway 和工具配置，影响面大于单个命令。

---

### 4.3 Kanban 重复阻塞被静默处理

- [#82597 — `block_loop_detected` 转换没有通知，卡片进入分诊后消失](https://github.com/NousResearch/hermes-agent/issues/82597)
- **评论数：6**

用户希望重复阻塞不能与普通 `blocked` 事件采取完全不同的静默路径。任务再次受阻时，工作流仍应通知相关人员，并保留可见的升级或处置轨迹。

---

### 4.4 启动目录契约缺乏跨后端一致性

- [#86413 — `terminal.cwd` 不携带文件系统命名空间](https://github.com/NousResearch/hermes-agent/issues/86413)
- **评论数：4**

该设计讨论指出，当前启动目录契约只在七种后端中的一种成立。由于 `terminal.cwd` 本身无法区分文件系统命名空间，跨本地、容器、远程等后端实现一致的工作目录语义需要更高层协议。

**社区诉求：** 在继续编码前先确定统一契约，避免每个后端分别打补丁后产生行为漂移。

---

### 4.5 Kanban 自动升级需求

- [#110528 — 阻塞任务升级给创建者 Agent，并提供 resolver fallback](https://github.com/NousResearch/hermes-agent/issues/110528)
- **评论数：4**

核心诉求是减少人工介入：当 Worker 无法继续时，系统应把阻塞升级给拥有上下文、能够解决问题的创建者 Agent；若创建者也无法处理，再回退到人工或其他 resolver。

---

### 4.6 今日最新且值得关注的 Issue

- [#163796 — Desktop 支持撤销聊天归档](https://github.com/NousResearch/hermes-agent/issues/163796)
  - 用户要求 Toast 提供“撤销”按钮，并支持 `⌘Z`。
  - 反映出新版 Desktop 正在补齐基础可逆操作，短线需求明确、交互设计较成熟，较可能进入下一轮 UI 迭代。

- [#163777 — 审批门不可见并静默死亡](https://github.com/NousResearch/hermes-agent/issues/163777)
  - 汇总了提及缺失、投递证明缺失、重启后状态遗忘、无标记超时和推送丢失五类故障。
  - 虽然评论数为 0，但属于高生产影响问题，应提高关注优先级。

- [#163794 — 凭据刷新期间 Prompt Cache warmer 可能在取消后继续发送](https://github.com/NousResearch/hermes-agent/issues/163794)
  - 暴露取消、刷新期限与后台请求之间的竞态，可能造成取消后仍有请求发送。

---

## 5. Bug 与稳定性

### P2 / 高优先级

#### 1. 审批门不可见、静默失效

- [#163777 — 审批投递后不可见，超时或重启后无持久标记](https://github.com/NousResearch/hermes-agent/issues/163777)
- **Fix PR：** 报告称部分修复已有 fork PR，但当前数据未列出可直接合并的主仓库 PR。
- **风险：** 高。可能让任务在用户未审批的情况下继续、卡住，或在无人知晓的情况下超时。

#### 2. Gateway Telegram 心跳阻塞事件循环

- [#156614 — `get_me()` 阻塞主事件循环 143 秒，触发存活看门狗并清空 TUI](https://github.com/NousResearch/hermes-agent/issues/156614)
- **Fix PR：** 当前未发现直接对应的主仓库 PR。
- **风险：** 高。可能造成网关假死、空会话和错误重启。

#### 3. 配置键误报

- [#96715 — 242 条运行时有效配置被判为未知](https://github.com/NousResearch/hermes-agent/issues/96715)
- **Fix PR：** 当前未发现明确对应 PR。
- **风险：** 中高。影响配置可信度，可能导致用户误删或重复配置。

#### 4. 跨后端启动目录语义不一致

- [#86413 — 启动目录契约仅适用于七种后端之一](https://github.com/NousResearch/hermes-agent/issues/86413)
- **Fix PR：** 尚处设计决策阶段。
- **风险：** 中高。可能导致工具在本地执行成功、远程或容器执行失败，或作用于错误目录。

#### 5. Kanban 缺少 CPU 压力准入控制

- [#126119 — CPU 饱和时调度器仍持续派发 Worker](https://github.com/NousResearch/hermes-agent/issues/126119)
- **Fix PR：** 当前未发现直接对应 PR。
- **风险：** 中高。已有内存压力保护，但缺少 CPU 保护可能导致整机过载。

#### 6. Cron 任务无法加载子目录 `AGENTS.md`

- [#157501 — `_construct_cron_agent` 未传入 cwd](https://github.com/NousResearch/hermes-agent/issues/157501)
- **Fix PR：** 当前未发现直接对应 PR。
- **风险：** 中。自动化任务可能忽略目录级指令，产生与交互式执行不一致的结果。

#### 7. 备份恢复丢失 Unix 文件模式

- [#141088](https://github.com/NousResearch/hermes-agent/issues/141088)
- [#99259](https://github.com/NousResearch/hermes-agent/issues/99259)
- **Fix PR：** [#163793](https://github.com/NousResearch/hermes-agent/pull/163793)
- **风险：** 中高。技能脚本、Hook 和工具可能在恢复后失去执行权限，属于灾难恢复阻断问题。

#### 8. 原生 Anthropic 辅助调用不计费

- [#163770](https://github.com/NousResearch/hermes-agent/issues/163770)
- **Fix PR：** [#163771](https://github.com/NousResearch/hermes-agent/pull/163771)
- **风险：** 中。不会导致功能直接中断，但会造成 session 成本与 token 使用持续低估。

#### 9. Prompt Cache warmer 取消竞态

- [#163794](https://github.com/NousResearch/hermes-agent/issues/163794)
- **Fix PR：** 当前未发现明确对应 PR。
- **风险：** 中。可能产生取消后的意外请求，并削弱缓存生命周期控制。

---

### P3 / 中低优先级

#### 10. Desktop 普通会话点击替换错误标签页

- [#148318 — 点击会话应打开到当前聚焦标签](https://github.com/NousResearch/hermes-agent/issues/148318)
- **Fix PR：** 当前未发现明确对应 PR。
- **影响：** 多标签使用体验和工作流连续性。

#### 11. Desktop Pinned 区域高度固定

- [#163737 — Pinned 区域固定占侧边栏 45% 高度](https://github.com/NousResearch/hermes-agent/issues/163737)
- **Fix PR：** 无。
- **影响：** 自定义空间有限，但不影响核心任务执行。

#### 12. Desktop 模型选项浮层滚动时漂移

- [#158986 — Options/Effort popover 随列表滚动上移](https://github.com/NousResearch/hermes-agent/issues/158986)
- **Fix PR：** 当前未发现明确对应 PR。
- **影响：** 视觉交互问题，P3。

#### 13. Composer 操作行对齐异常

- [#162961 — “+”和麦克风比 Send 高约 8px](https://github.com/NousResearch/hermes-agent/issues/162961)
- **Fix PR：** [#163756](https://github.com/NousResearch/hermes-agent/pull/163756)
- **影响：** 明显影响新版 Desktop 视觉一致性，已有直接修复。

#### 14. Desktop 改版回归总跟踪

- [#163051 — Desktop redesign 回归与 UX 问题汇总](https://github.com/NousResearch/hermes-agent/issues/163051)
- **关联修复：**
  - [#163745](https://github.com/NousResearch/hermes-agent/pull/163745)
  - [#163756](https://github.com/NousResearch/hermes-agent/pull/163756)
  - [#163797](https://github.com/NousResearch/hermes-agent/pull/163797)
  - [#163798](https://github.com/NousResearch/hermes-agent/pull/163798)
- **影响：** 这是新版 Desktop 当前最集中的质量跟踪入口，应避免逐项修复后遗漏端到端回归。

---

## 6. 功能请求与路线图信号

### 6.1 Desktop 可逆操作与可配置快捷键

- [#163796 — 撤销聊天归档](https://github.com/NousResearch/hermes-agent/issues/163796)
- [#152136 — Desktop Composer 可配置发送快捷键](https://github.com/NousResearch/hermes-agent/issues/152136)

**诉求：** 将破坏性操作做成可撤销，并允许用户按习惯切换 Enter/Shift+Enter 行为。  
**路线图判断：** 两项都属于低风险、高可见度的交互完善；撤销功能已有明确验收路径，发送快捷键涉及配置、快捷键面板与插件接口，落地复杂度更高，但可能进入后续 Desktop 迭代。

---

### 6.2 Settings 搜索

- [#163787 — Settings 搜索与 `⌘F` / `Ctrl+F`](https://github.com/NousResearch/hermes-agent/pull/163787)

**路线图判断：** 与 Desktop 新版信息架构高度一致，是近期最可能进入下一版本的 UX 增强之一。

---

### 6.3 CLI 自动化执行模式

- [#163782 — owner-routed one-shot execution modes](https://github.com/NousResearch/hermes-agent/pull/163782)

**诉求：** 同一 `hermes -z` 接口支持 Agent、Auto、Direct、Bounded 等模式，兼顾通用推理与低延迟、结构化任务。  
**路线图判断：** 对脚本、CI 和个人自动化价值高，具备进入下一版本的基础；但需要明确默认行为、错误边界和任务输出协议。

---

### 6.4 Kanban 自主升级与资源保护

- [#110528 — 阻塞任务升级至创建者 Agent](https://github.com/NousResearch/hermes-agent/issues/110528)
- [#126119 — 增加 CPU 压力准入保护](https://github.com/NousResearch/hermes-agent/issues/126119)

**路线图判断：** 两者共同指向 Kanban 从“派发器”向“可恢复的多 Agent 调度系统”演进。前者改善自治能力，后者保障系统稳定性，均具明确架构价值，但需要先明确升级链和资源阈值。

---

### 6.5 Docker 持久化与插件依赖复用

- [#163795 — Docker 数据持久化目录](https://github.com/NousResearch/hermes-agent/pull/163795)
- [#158808 — 复用锁定的原生插件依赖](https://github.com/NousResearch/hermes-agent/pull/158808)

**路线图判断：** 两者均降低部署和升级摩擦，尤其适合自托管用户，可能成为安装更新体验的重要改进。

---

### 6.6 长期记忆与 Doc-Chain 架构

- [#143379 — Doc-Chain Substrate Network RFC](https://github.com/NousResearch/hermes-agent/issues/143379)

**路线图判断：** 属于中长期核心路线图信号。它讨论热度最高，但优先级标为 P4，预计不会直接成为短期版本功能；更可能先形成协议、存储接口和治理模型，再逐步落地。

---

## 7. 用户反馈摘要

### 真实痛点

1. **长期记忆不可靠是首要体验瓶颈。**  
   用户希望上下文压缩后仍能按来源链重读文档，避免重复解释背景。  
   参见：[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)。

2. **配置系统“看似保存、实际可能无效”的警告削弱信任。**  
   即便键最终可生效，CLI 仍对大量合法路径提示未识别，用户需要自行判断哪些警告可以忽略。  
   参见：[#96715](https://github.com/NousResearch/hermes-agent/issues/96715)。

3. **多 Agent 的“自动恢复”仍依赖人工。**  
   卡片重复阻塞会静默进入分诊；创建者 Agent 虽可能具备解决上下文，却未自动接管。  
   参见：[#82597](https://github.com/NousResearch/hermes-agent/issues/82597)、[#110528](https://github.com/NousResearch/hermes-agent/issues/110528)。

4. **Desktop 改版引入的细节回归正在集中影响体验。**  
   用户关注点包括正确标签页打开、正确归档目标、后台任务完成通知、控件对齐和会话时间显示。  
   参见：[#148318](https://github.com/NousResearch/hermes-agent/issues/148318)、[#144163](https://github.com/NousResearch/hermes-agent/issues/144163)、[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)。

5. **灾难恢复流程不够可靠。**  
   备份 ZIP 中有执行权限，但恢复后脚本变成 0644，导致技能、Hook 和工具无法直接运行。  
   参见：[#141088](https://github.com/NousResearch/hermes-agent/issues/141088)、[#99259](https://github.com/NousResearch/hermes-agent/issues/99259)。

6. **Gateway 的静默故障比显式崩溃更难排查。**  
   WhatsApp 重连、Telegram 心跳、Discord 持久化句柄问题均表现为“进程仍在，但消息或任务不可用”。  
   参见：[#156614](https://github.com/NousResearch/hermes-agent/issues/156614)、[#163284](https://github.com/NousResearch/hermes-agent/issues/163284)。

### 满意与积极信号

- 多个用户为具体问题提供了复现步骤、影响范围、实测数据和代码定位，说明 Issue 的技术信息密度较高。
- [#163745](https://github.com/NousResearch/hermes-agent/pull/163745)、[#163756](https://github.com/NousResearch/hermes-agent/pull/163756)、[#163798](https://github.com/NousResearch/hermes-agent/pull/163798) 等 PR 直接面向新版 Desktop 的真实操作摩擦，改进方向与用户反馈高度一致。
- [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) 的高评论量表明社区对长期记忆架构存在强烈参与意愿，项目具备形成核心设计共识的基础。
- [#163796](https://github.com/NousResearch/hermes-agent/issues/163796) 的 👍 数高于多数新 Issue，说明“可撤销归档”具有较明确且一致的用户认可。

---

## 8. 待处理积压

### 8.1 创建时间较长、仍需维护者明确结论的高影响 Issue

- [#143379 — Doc-Chain 长期记忆架构 RFC](https://github.com/NousResearch/hermes-agent/issues/143379)  
  **创建于 2026-10-23，120 条评论。**  
  建议：拆分治理、持久化接口、压缩协议和来源链验证，明确 MVP 与决策负责人，避免继续扩大讨论面。

- [#86413 — 跨后端 `terminal.cwd` 契约](https://github.com/NousResearch/hermes-agent/issues/86413)  
  **创建于 2026-08-14，4 条评论。**  
  建议：尽快确定命名空间模型和后端一致性问题，否则相关修复会持续碎片化。

- [#82597 — Kanban 重复阻塞静默处理](https://github.com/NousResearch/hermes-agent/issues/82597)  
  **创建于 2026-08-09，6 条评论。**  
  建议：与 [#110528](https://github.com/NousResearch/hermes-agent/issues/110528) 合并设计，统一阻塞通知、升级和 resolver fallback。

- [#126119 — Kanban 缺少 CPU 压力准入保护](https://github.com/NousResearch/hermes-agent/issues/126119)  
  **建议：** 明确 CPU 阈值、采样周期及高压时的拒绝/排队策略。

- [#96715 — 配置键校验覆盖不足](https://github.com/NousResearch/hermes-agent/issues/96715)  
  **建议：** 从运行时读取路径反向生成 schema，并增加配置键回归测试，避免再次漏项。

---

### 8.2 长期开放的 PR

- [#121005 — 插件审批绑定最终工具参数](https://github.com/NousResearch/hermes-agent/pull/121005)  
  **创建于 2026-09-24。**  
  涉及审批安全与敏感参数脱敏，建议优先审查和明确测试矩阵。

- [#129139 — 子进程依赖路径清理](https://github.com/NousResearch/hermes-agent/pull/129139)  
  **创建于 2026-09-30。**  
  涉及运行时代际切换兼容性，应确认不会残留失效路径或破坏插件依赖。

- [#158808 — 复用锁定的原生插件依赖](https://github.com/NousResearch/hermes-agent/pull/158808)  
  **创建于 2026-11-22。**  
  建议验证锁文件更新、平台差异和离线安装场景。

---

### 8.3 高优先级开放事项

- [#163777 — 审批门不可见与静默失效](https://github.com/NousResearch/hermes-agent/issues/163777)  
  虽为新 Issue，但生产影响大，应指定 owner，并优先核查投递证明、持久标记、超时恢复和重启恢复。

- [#156614 — Telegram 心跳阻塞事件循环](https://github.com/NousResearch/hermes-agent/issues/156614)  
  已给出 143 秒实测证据，应尽快将探测移出主事件循环，并补充看门狗场景测试。

- [#157501 — Cron 不加载子目录 `AGENTS.md`](https://github.com/NousResearch/hermes-agent/issues/157501)  
  建议修正 `_construct_cron_agent` 的 cwd 传递，并增加交互式与 Cron 行为一致性测试。

---

## 9. 总体健康度判断

| 维度 | 评价 | 依据 |
|---|---|---|
| 开发活跃度 | 高 | 24 小时更新 50 Issues、50 PR |
| 缺陷响应 | 中高 | 10 个 Issue 已关闭，多个高影响问题已有直接 fix PR |
| 合并效率 | 中 | 46/50 PR 仍待合并，审查积压较高 |
| 稳定性 | 中 | Gateway、Telegram、WhatsApp、Discord 仍有静默故障和竞态问题 |
| Desktop 成熟度 | 中 | 改版功能推进快，但 [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) 显示回归面仍大 |
| 社区参与 | 高 | [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) 达 120 条评论，问题描述普遍包含复现和技术定位 |
| 发布节奏 | 中 | 今日无新版本，当前修复可能仍处于合并和回归阶段 |

**结论：** Hermes Agent 处于高强度迭代期，功能推进与缺陷修复并行，且社区反馈质量较高。当前主要风险不在于缺少贡献，而在于 **PR 合并积压、Desktop 改版回归、Gateway 静默故障以及长期架构 Issue 的决策收敛速度**。维护者若能在近期集中完成高优先级安全修复、Gateway 稳定性修复和 Desktop 回归验收，项目健康度有望进一步提升。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报

**日期：2026-12-04**  
**统计窗口：过去 24 小时**  
**仓库：[tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman)**

## 1. 今日速览

过去 24 小时项目产生 **21 条 PR 更新**，其中 **16 条待合并、5 条已关闭或合并**；没有 Issue 更新，也没有新版本发布。  
今日工作主要集中在 **安全边界修复、Agent 隔离、定时任务语义、云模型提供商接入和测试可靠性** 五个方向。  
其中 5 条较早提交的 PR 被关闭或合并，涉及 Bash 3.2 兼容、E2E 假阳性、Cron 调度告警和 Debian 测试环境等问题，说明测试与发布链路正在持续收敛。  
由于数据中没有评论数、点赞数等社区互动指标，且今日没有新 Issue，**无法确认存在高热度讨论事件**；项目活跃度可评估为 **工程活跃度高、社区讨论信号偏弱、发布活动为空**。  
待合并 PR 中有多条明确标注需要维护者决策，说明当前主要瓶颈已从功能开发转向 **方案确认、审查和合并节奏**。

---

## 3. 项目进展

今日无新版本发布，因此不单列版本迁移说明。

### 已关闭或已合并的重要 PR

> 数据未提供每个 PR 的精确关闭原因及合并提交，以下按“已关闭/已合并”统一归纳。

1. **修复 Debian 包测试在缺少 `dpkg-deb` 时错误失败**  
   PR 会先检查 `dpkg-deb` 是否可用，不存在时跳过依赖该工具的测试；已安装该工具的环境行为不变。  
   这可降低本地开发机和非标准 Linux 环境中的无意义测试失败。  
   链接：[PR #7028](https://github.com/tinyhumansai/openhuman/pull/7028)

2. **让 TLS 依赖检查脚本兼容 macOS 自带 Bash 3.2**  
   原脚本使用 Bash 4 的 `mapfile`，在 macOS `/bin/bash` 3.2.57 上直接以 `command not found` 失败。修复后显著提升跨平台开发体验。  
   链接：[PR #6603](https://github.com/tinyhumansai/openhuman/pull/6603)

3. **让 JSON-RPC E2E 测试在用例枚举失败时正确失败**  
   此前目标未编译或枚举中途失败时，测试可能以“零用例成功”结束；现在会拒绝部分枚举结果并返回失败。  
   该修复直接提升了 CI 信号可信度，减少假绿。  
   链接：[PR #6242](https://github.com/tinyhumansai/openhuman/pull/6242)

4. **阻止 E2E 使用并非为 E2E 构建的 Web bundle**  
   脚本现在会验证 bundle 是否由 E2E 构建流程生成，避免普通 Web 构建产物导致 Playwright 测试出现误导性失败。  
   链接：[PR #6243](https://github.com/tinyhumansai/openhuman/pull/6243)

5. **修正 Cron 高频任务告警的时间间隔计算**  
   告警不再错误地比较两个几乎相同的时间点，而是计算相邻两次计划运行之间的最短间隔。  
   这减少了正常高频 Cron Agent 任务被持续误报的问题。  
   链接：[PR #6159](https://github.com/tinyhumansai/openhuman/pull/6159)

### 整体推进程度

今日没有 Issue 新增或新版本发布，但 PR 动态覆盖了：

- **安全与权限边界**：MCP Token、文件所有权、子 Agent shell jail；
- **Agent 运行语义**：Cron 任务按所属 Agent 执行；
- **平台可靠性**：Linux systemd 用户服务安装路径；
- **隐私模式**：Local-only 模式阻止 Live Voice；
- **模型接入**：新增 OCI Generative AI BYOK，并改善云提供商请求头；
- **测试质量**：消除多类 CI 假绿及跨平台脚本失败。

这些改动整体属于 **底层正确性和生产可用性增强**。不过，16 条 PR 仍待合并，且部分长期开放 PR 明确阻塞于维护者决策，因此对“已落地进度”应保持审慎判断。

---

## 4. 社区热点

今日所有 PR 的评论数均为 `undefined`、点赞数均为 **0**，Issues 更新为 **0**，因此没有可验证的“评论最多”或“反应最多”项目。

### 值得维护者优先关注的开放 PR

1. **Agent 工具禁用规则统一到 rule layer**  
   PR 将 `disallowed_tools` 的执行收口到 `ToolRuleSet` deny rule，以减少重复过滤和规则不一致。  
   该 PR 是 Draft，并明确需要维护者在三种行为方案中做决定。  
   链接：[PR #8747](https://github.com/tinyhumansai/openhuman/pull/8747)

2. **平台 crate 重构及服务管理迁移**  
   将 OS service managers 和 update staging 移入新的 `openhuman-platform` crate，但当前存在存储绕行策略问题，需要维护者决策。  
   链接：[PR #8722](https://github.com/tinyhumansai/openhuman/pull/8722)

3. **子 Agent 继承父 Agent 的 shell jail**  
   修复受限父 Agent 启动的子 Agent 可能在 jail 外执行 shell 命令的问题，是重要的隔离边界修复。  
   链接：[PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791)

4. **MCP 凭据、临时目录和配置写入保持 owner-only**  
   MCP bearer 改由环境变量注入并从进程环境中移除，同时限制 scratch directory 和配置文件的访问权限。  
   链接：[PR #8795](https://github.com/tinyhumansai/openhuman/pull/8795)

这些 PR 虽然互动指标为零，但技术影响较高，尤其是 **规则层收口、shell jail 和文件权限**，更适合作为维护者优先审查对象。

---

## 5. Bug 与稳定性

> 今日没有新 Issue 或崩溃报告，以下主要来自开放 PR 中披露的缺陷；“已有 fix PR”均指对应修复目前仍待合并。

### 高严重度：安全边界或跨用户数据隔离问题

1. **子 Agent 可能绕过父 Agent 的 shell jail**  
   **影响：** 受限父 Agent 创建的子 Agent，其 shell 命令可能不在父级 jail 中执行。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791)

2. **MCP bearer、scratch 目录及配置写入的私有性不足**  
   **影响：** Token 可能通过命令行参数暴露或残留于进程环境；临时目录和配置权限可能未限制为 owner-only。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8795](https://github.com/tinyhumansai/openhuman/pull/8795)

3. **删除线程可能影响其他 profile 的记忆空间**  
   **影响：** 多用户模式下，删除或清理线程时应仅遗忘所属 profile memory root 下的会话记忆。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8792](https://github.com/tinyhumansai/openhuman/pull/8792)

### 中高严重度：路径、权限及执行身份问题

4. **附件读取路径缺少严格绑定**  
   **影响：** 已存储上传应只在自身路径及自身目录层级中读取，降低路径穿越或错误解析风险。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8790](https://github.com/tinyhumansai/openhuman/pull/8790)

5. **Cron 任务未按所属 Agent 的身份执行**  
   **影响：** 定时任务可能错误继承当前运行上下文，而不是任务所属 Agent 的定义、模型、路由、工具及 workspace root。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8794](https://github.com/tinyhumansai/openhuman/pull/8794)

6. **Cron 更新接口接受 schema 未声明字段**  
   **影响：** `cron_update` 可接收 schema 之外的 patch key，增加接口行为不一致和潜在配置误写风险。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8793](https://github.com/tinyhumansai/openhuman/pull/8793)

### 中等严重度：隐私模式及平台运行问题

7. **Local-only 隐私模式未阻止 Live Voice**  
   **影响：** 在本地隐私模式下，Live Voice 会准备并启动外部服务调用。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8789](https://github.com/tinyhumansai/openhuman/pull/8789)

8. **Linux systemd 用户服务写入 systemd 不读取的目录**  
   **影响：** 全新安装后，`systemctl --user enable/start openhuman.service` 可能失败。  
   **状态：** 已有 fix PR，尚待合并。  
   链接：[PR #8745](https://github.com/tinyhumansai/openhuman/pull/8745)

### 已关闭的稳定性与测试问题

- Debian 包测试在无 `dpkg-deb` 时不再误失败：  
  [PR #7028](https://github.com/tinyhumansai/openhuman/pull/7028)
- TLS 检查脚本兼容 Bash 3.2：  
  [PR #6603](https://github.com/tinyhumansai/openhuman/pull/6603)
- JSON-RPC E2E 用例枚举失败时正确返回失败：  
  [PR #6242](https://github.com/tinyhumansai/openhuman/pull/6242)
- E2E 拒绝使用非 E2E 构建产物：  
  [PR #6243](https://github.com/tinyhumansai/openhuman/pull/6243)
- Cron 高频运行告警计算错误：  
  [PR #6159](https://github.com/tinyhumansai/openhuman/pull/6159)

---

## 6. 功能请求与路线图信号

### 明确的功能型 PR

1. **新增 OCI Generative AI 云提供商支持**  
   支持 `oci` BYOK 认证方式，并通过 `<slug>:<model>` 路由模型，例如 `oci:openai.gpt-5.5`。  
   这是明确的模型生态扩展信号，若完成审查与验证，有较机会进入下一版本。  
   链接：[PR #8183](https://github.com/tinyhumansai/openhuman/pull/8183)

2. **云提供商支持自定义 Headers、产品 User-Agent 和 OpenCode Go session**  
   自定义 headers 将用于 chat completions、model limits 查询和 `list_models`；OpenAI-compatible 路由统一发送产品 User-Agent。  
   这会提升不同云服务、代理网关和企业环境的兼容性。  
   链接：[PR #8059](https://github.com/tinyhumansai/openhuman/pull/8059)

3. **Cron 任务以所属 Agent 身份运行**  
   在嵌入式 Agent scheduler 下，未指定 Agent 的任务继承所属 Agent；指定其他 Agent 时则拒绝执行。  
   这更像对既定产品语义的补全，但可能直接影响下一版本的多 Agent 调度体验。  
   链接：[PR #8794](https://github.com/tinyhumansai/openhuman/pull/8794)

4. **Live Voice 全面遵守 Local-only 隐私模式**  
   这不是新功能入口，而是隐私模式覆盖范围的完善，可能作为隐私能力的一部分进入下一版本。  
   链接：[PR #8789](https://github.com/tinyhumansai/openhuman/pull/8789)

5. **统一 embed 公共构建接口**  
   `RuntimeBuilder` 成为唯一公开 builder，`CoreBuilder` 转为隐藏的宿主接口。该项主要面向架构清晰度和兼容性管理。  
   链接：[PR #8748](https://github.com/tinyhumansai/openhuman/pull/8748)

6. **修正 About App 的能力目录和 Coming Soon 标签**  
   移除已发布或从未计划的功能，避免模型向用户错误宣传未支持能力；仅保留真实缺口。  
   这是功能可发现性和产品真实性改进。  
   链接：[PR #8781](https://github.com/tinyhumansai/openhuman/pull/8781)

### 路线图判断

- **高概率进入下一版本**：OCI 提供商、云请求头、About App 能力目录修正等用户可见改动。
- **需先完成维护者决策**：`disallowed_tools` 统一策略、平台 crate 迁移及其存储检查策略。
- **安全修复应优先合并**：shell jail、MCP 权限、附件路径、memory owner scope、Live Voice 隐私模式。
- **内部重构需关注兼容性**：将 `CoreBuilder` 隐藏为 `RuntimeBuilder` 后的宿主 seam，以及平台 crate 拆分可能影响下游集成。

---

## 7. 用户反馈摘要

过去 24 小时 **没有 Issue 更新或新增评论**，无法从社区评论中提取真实用户痛点、具体使用场景或满意度评价。

仅依据 PR 描述，可以观察到工程侧关注点，但不能等同于用户反馈：

- Linux 新装环境中，后台服务无法通过 `systemctl --user` 正常启用或启动；  
  [PR #8745](https://github.com/tinyhumansai/openhuman/pull/8745)
- macOS 自带 Bash 3.2 导致 TLS 依赖检查脚本失败；  
  [PR #6603](https://github.com/tinyhumansai/openhuman/pull/6603)
- 非标准开发环境缺少 `dpkg-deb` 时，Debian 包测试会产生环境性失败；  
  [PR #7028](https://github.com/tinyhumansai/openhuman/pull/7028)
- 多用户环境下的记忆、附件和执行隔离边界需要更严格；  
  [PR #8792](https://github.com/tinyhumansai/openhuman/pull/8792)、[PR #8790](https://github.com/tinyhumansai/openhuman/pull/8790)、[PR #8791](https://github.com/tinyhumansai/openhuman/pull/8791)
- 企业代理或私有云接入需要自定义 headers，并可能需要 OCI Generative AI 支持；  
  [PR #8059](https://github.com/tinyhumansai/openhuman/pull/8059)、[PR #8183](https://github.com/tinyhumansai/openhuman/pull/8183)

由于缺少用户评论与 Issue 原文，上述内容应视为 **维护者和测试场景所反映的问题**，不应被表述为已验证的普遍用户诉求。

---

## 8. 待处理积压

### 需要维护者明确决策

1. **`disallowed_tools` 的唯一执行规则及行为变化**  
   PR 为 Step 1，Draft 状态明确等待 Option A/B/C 决策。  
   建议明确“重复过滤是否移除”“调用方可见行为是否变化”以及测试覆盖要求。  
   链接：[PR #8747](https://github.com/tinyhumansai/openhuman/pull/8747)

2. **平台 crate 迁移中的 storage-bypass 策略**  
   新 `openhuman-platform` crate 的内容迁移无法直接满足 writer inventory 规则。  
   建议维护者明确是否豁免纯移动提交，或调整策略以区分 relocation 与新写入。  
   链接：[PR #8722](https://github.com/tinyhumansai/openhuman/pull/8722)

### 长期开放、但今日仍有更新的 PR

3. **OCI Generative AI 云提供商支持**  
   自 2026-10-21 创建，持续更新至今日；属于长期开放 PR，建议明确剩余验收项。  
   链接：[PR #8183](https://github.com/tinyhumansai/openhuman/pull/8183)

4. **云提供商自定义 headers、User-Agent 与 session 支持**  
   自 2026-10-17 创建，涉及多个云请求路径，建议拆分或明确完整测试矩阵后推进。  
   链接：[PR #8059](https://github.com/tinyhumansai/openhuman/pull/8059)

5. **统一 `disallowed_tools` 规则层**  
   自 2026-11-16 创建，除决策阻塞外，还需确认下游调用兼容性。  
   链接：[PR #8747](https://github.com/tinyhumansai/openhuman/pull/8747)

6. **平台抽象与更新 staging 迁移**  
   自 2026-11-14 创建，除存储策略外，还需确认 service manager、更新流程及下游 crate 的边界。  
   链接：[PR #8722](https://github.com/tinyhumansai/openhuman/pull/8722)

7. **embed builder 公共接口收口**  
   自 2026-11-16 创建，涉及公共 API，可能构成破坏性变化；合并前应明确迁移说明。  
   链接：[PR #8748](https://github.com/tinyhumansai/openhuman/pull/8748)

8. **Linux systemd 用户服务安装修复**  
   自 2026-11-16 创建，涉及全新安装路径，建议优先完成回归验证。  
   链接：[PR #8745](https://github.com/tinyhumansai/openhuman/pull/8745)

9. **删除未使用的媒体生成进度 heartbeat**  
   属于清理项，优先级低于安全修复和平台可用性修复，但仍需确认不会影响外部集成。  
   链接：[PR #8749](https://github.com/tinyhumansai/openhuman/pull/8749)

---

## 项目健康度结论

**整体健康度：中等偏上，工程活跃，但合并与社区反馈不足。**

- **积极信号**：21 条 PR 更新、5 条历史问题关闭或合并，测试可靠性、跨平台兼容、安全隔离和 Agent 语义均有实质推进。
- **主要风险**：16 条待合并 PR 中存在多个长期开放项，且部分被维护者决策阻塞；安全类修复尚不能视为已经落地。
- **社区信号不足**：没有 Issue 更新，PR 评论与点赞指标缺失，无法验证外部需求强度。
- **建议优先级**：先审查并合并 shell jail、MCP 权限、附件路径、memory owner scope 和 Live Voice 隐私修复；随后完成两项维护者决策，再推进 OCI、自定义 headers 等用户可见能力。
- **发布节奏**：今日无新版本，建议在安全修复形成稳定基线后安排版本发布，并明确 `RuntimeBuilder` 等公共 API 的兼容性影响。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*