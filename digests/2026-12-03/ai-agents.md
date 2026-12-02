# OpenClaw 生态日报 2026-12-03

> Issues: 500 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-02 20:59 UTC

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

**日期：2026-12-03**  
**数据范围：过去 24 小时**  
**项目地址：https://github.com/openclaw/openclaw**

---

## 1. 今日速览

- 过去 24 小时共更新 **500 条 Issues**，其中 **399 条新开或活跃、101 条关闭**；同时更新 **500 条 PR**，其中 **261 条待合并、239 条已合并或关闭**，整体仍处于高强度开发状态。
- 今日发布 **v2026.12.1** 正式版及 **v2026.12.1-beta.4**，重点改善 Gateway 重启、重连及消息队列可靠性，但发布说明较简略，仍需结合 Issue/PR 持续核验稳定性。
- 当前讨论最集中的是 **Gateway 生命周期、状态数据库、内存占用、更新/修复流程、记忆注入安全**；其中多个高优先级问题仍缺少直接修复 PR。
- PR 侧的安全、Gateway 内存优化、Codex 工具策略、Control UI 体验和跨端消息可靠性均有实质推进；但大量 PR 尚待维护者审查或作者补充证据。
- 综合判断：**项目活跃度很高，功能迭代速度较快，但维护负担明显偏重**；高热度问题中相当一部分被标记为 `no-new-fix-pr`、`needs-maintainer-review` 或 `needs-product-decision`，健康度可评为“**高活跃、风险偏高、待收敛**”。

---

## 2. 版本发布

### v2026.12.1

- 发布页：https://github.com/openclaw/openclaw/releases/tag/v2026.12.1
- 累计规模：**3,466 commits、3,184 pull requests、180 contributors**
- 官方说明：https://docs.openclaw.ai/release

#### 主要更新

本版本公开亮点集中在 **Gateway 重启与重连**：

- 平滑重启期间，已接受的消息可继续保持排队；
- 重试提示会告知用户此前任务可能已经执行，降低重复操作风险；
- 计划中的账号重连完成后，频道侧任务仍可继续执行；
- 对应修复集中在 PR **#204848、#208406、#208736**，其中 #204848 与准备发布更新机制的设计讨论相关：  
  https://github.com/openclaw/openclaw/issues/204775

#### 破坏性变更与迁移注意事项

- 公开 release notes 未明确列出破坏性配置变更、迁移脚本或废弃 API。
- 由于正式版说明非常简略，实际部署前建议重点回归：
  1. Gateway 平滑重启和计划重启；
  2. 账号掉线、重连及重试；
  3. 消息队列是否出现重复消费或重复回复；
  4. 更新失败后的回滚、`doctor` 和数据库迁移；
  5. macOS 托管 Gateway 的更新替换流程。

#### 相关风险

- macOS 托管服务可能仍停留在旧版本，并触发凭据恢复循环：  
  https://github.com/openclaw/openclaw/issues/203065
- npm 更新在 activating 阶段可能长时间停机：  
  https://github.com/openclaw/openclaw/issues/181662
- 旧版本锁文件可能阻塞 `doctor` 和更新回滚：  
  https://github.com/openclaw/openclaw/issues/201472
- 相应改进 PR：  
  https://github.com/openclaw/openclaw/pull/211011

### v2026.12.1-beta.4

- 发布页：https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.4
- 核心亮点同样是 Gateway 重启、重连和消息排队机制。
- 已出现针对 **2026.12.1 后台脚本执行行为回归**的报告：脚本 cron 使用 `exec(background: true)` 时可能仍等待命令退出，而非立即返回运行会话；关联修复 PR：  
  https://github.com/openclaw/openclaw/pull/210836

---

## 3. 项目进展

### 3.1 Gateway 稳定性与资源优化

- **共享核心读取 Worker，减少小内存 Gateway 的常驻占用**：  
  在低资源环境中减少多个独立 Worker 线程及其 V8 堆和共享代码副本，与 ARM64 低内存、Gateway RSS 失控等问题直接相关。  
  PR：https://github.com/openclaw/openclaw/pull/210282  
  关联 Issue：  
  - https://github.com/openclaw/openclaw/issues/192547  
  - https://github.com/openclaw/openclaw/issues/154812

- **注册 Agent Store 时跳过全量聊天元数据扫描**：  
  避免大型 Gateway 重启时注册单个数据库却触发所有 Agent 的模型、认证和技能元数据重扫，降低与聊天历史加载争抢资源的概率。  
  PR：https://github.com/openclaw/openclaw/pull/210751

- **Session 重置不再清理已结束的一次性 ACP 子任务**：  
  修复每次重置 Session 都重复取消、等待历史 ACP 子任务而不断变慢的问题。  
  PR：https://github.com/openclaw/openclaw/pull/211014

- **Gateway 排空过程需等待完整 `TimeoutStopSec`**：  
  报告指出关闭后的健康刷新及 workboard 生命周期定时器仍继续触发，可能延缓停止。  
  Issue：https://github.com/openclaw/openclaw/issues/153899

### 3.2 更新、修复与数据安全

- **更新重置时允许跳过无法读取的新数据库**：  
  避免回滚场景中先删除配置和凭据，随后因新数据库无法读取而失败，提供更可控的降级路径。  
  PR：https://github.com/openclaw/openclaw/pull/210992

- **macOS 应用打开时更新期间保持 Gateway 可用**：  
  针对应用 Node Worker 持有 SQLite 读锁、导致 Doctor 迁移和更新恢复失败的问题进行修正。  
  PR：https://github.com/openclaw/openclaw/pull/211011

- **Doctor 清理被删除 Session 遗留的运行窗口**：  
  解决 `sessions.delete` 返回 `deleted:false` 后，旧 `session_windows` 仍以 `running` 状态存在的问题。  
  PR：https://github.com/openclaw/openclaw/pull/210805  
  关联 Issue：https://github.com/openclaw/openclaw/issues/160719

- **Gateway 状态数据库 WAL checkpoint 长期阻塞**：  
  在进程内 Reader 持续持有 WAL 快照时，自动 checkpoint 始终被阻塞，影响状态库维护。  
  Issue：https://github.com/openclaw/openclaw/issues/164294

### 3.3 安全与工具权限

- **禁止 Widget Prompt 绕过 Control UI 的命令解释限制**：  
  Agent 生成的 inline widget、board widget 和 MCP App 消息此前可能夹带所有者级斜杠命令；该 PR 强化来源识别，阻止其被 Gateway 解释为操作员命令。  
  PR：https://github.com/openclaw/openclaw/pull/210111

- **Codex 工具拒绝策略不再连带移除 Codex 原生编码工具**：  
  拒绝 `web_search`、`ask_user` 等 OpenClaw 专属工具时，不应同时移除 shell、exec、code mode 和图片查看等 Codex 原生能力。  
  PRs：  
  - https://github.com/openclaw/openclaw/pull/210937  
  - https://github.com/openclaw/openclaw/pull/210938

- **共享 Gateway 的人物活动卡增加 Guest 标识**：  
  改善多用户环境中的角色可见性。  
  PR：https://github.com/openclaw/openclaw/pull/186052

### 3.4 Control UI 与跨端体验

- **每个侧边栏 Session 分组独立加载更早会话**：  
  避免“加载更多”时所有分组一起增长，导致用户当前阅读位置跳动。  
  PR：https://github.com/openclaw/openclaw/pull/209641

- **聊天搜索结果关闭后保持当前位置**：  
  当最后一条匹配结果不在底部时，按 Escape 不再直接跳到最新消息。  
  PR：https://github.com/openclaw/openclaw/pull/209243

- **点击自动化失败标记直接打开失败任务**：  
  改善 Automations 侧栏中大量任务场景下的故障定位效率。  
  PR：https://github.com/openclaw/openclaw/pull/211012

- **iOS 上传中断后可在重连时恢复**：  
  解决视频上传中断后长期显示“May not have sent”的问题。  
  PR：https://github.com/openclaw/openclaw/pull/210820

- **附件分析失败提示不再进入聊天气泡**：  
  针对 iMessage、WhatsApp Web 等渠道，减少内部错误提示对用户会话的干扰。  
  PR：https://github.com/openclaw/openclaw/pull/210988

- **Android 批量刷新旧 Claude Code 消息**：  
  避免为每条已显示消息分别发起 Gateway 请求，降低刷新开销。  
  PR：https://github.com/openclaw/openclaw/pull/209979

### 3.5 整体推进评价

今日 PR 覆盖了 **Gateway 内存、状态一致性、更新恢复、权限边界、Codex 兼容性、Control UI、macOS/iOS/Android 体验** 等多个层面，说明项目并没有因大量历史 Bug 而停滞。不过，关键修复仍分散在大量待审查 PR 中；当前更需要从“广度开发”转向“**高风险修复合并、回归测试和版本收口**”。

---

## 4. 社区热点

### 4.1 Issues 热点

#### 1. Prepared-release 更新机制设计讨论

- 评论数：**107**
- Issue：https://github.com/openclaw/openclaw/issues/204775
- 诉求：梳理并统一 Settings、CLI 与 Gateway 的更新流程，明确更新状态、所有权、准备阶段及失败恢复路径。
- 价值：这是今日最活跃的 Issue，也是 v2026.12.1 重启和更新相关修复的重要设计背景，说明“更新可靠性”已成为核心用户诉求。

#### 2. Gateway 状态库 WAL checkpoint 永不完成

- 评论数：**44**
- Issue：https://github.com/openclaw/openclaw/issues/164294
- 诉求：解决 `openclaw.sqlite` WAL checkpoint 被进程内 Reader 长期阻塞的问题。
- 风险：状态库维护、空间回收和可靠性均可能受影响，且当前标记为 `no-new-fix-pr`、`needs-maintainer-review`。

#### 3. 2026.9.5 升级后稳定环境进入长时间故障恢复

- 评论数：**42**
- Issue：https://github.com/openclaw/openclaw/issues/153257
- 诉求：解释升级为何触发持续崩溃、挂起或恢复失败，并提供可靠回滚路径。
- 风险：属于典型升级回归，影响生产稳定性，当前仍需维护者审查及现场复现。

#### 4. macOS 上 `gateway stop` 与 `stop --force` 失败

- 评论数：**40**
- Issue：https://github.com/openclaw/openclaw/issues/191944
- 诉求：修复进程祖先检查失败导致 Gateway 无法停止的问题。
- 影响：直接削弱运维可控性，在服务卡死或更新受阻时尤其明显。

#### 5. 短期记忆上限阻止 Dreaming Deep 提升

- 评论数：**33**
- Issue：https://github.com/openclaw/openclaw/issues/150635
- 诉求：解决 512 条短期召回上限导致零召回记录无法晋升的问题。
- 本质：这是长期记忆系统的数据生命周期设计缺口，而非单纯 UI 问题。

#### 6. ARM64 低资源主机 Gateway 启动内存过高

- 评论数：**31**
- Issue：https://github.com/openclaw/openclaw/issues/192547
- 诉求：在 1 GiB cgroup 或类似受限环境下，确保 Gateway 完成首次模型响应前不被 OOM 杀死。
- 相关 PR：https://github.com/openclaw/openclaw/pull/210282

#### 7. `MEMORY.md` / `USER.md` 被 provenance 机制静默排除

- 评论数：**30**，点赞 **3**
- Issue：https://github.com/openclaw/openclaw/issues/153426
- 相关安全讨论：https://github.com/openclaw/openclaw/issues/209164
- 恢复诉求：https://github.com/openclaw/openclaw/issues/205456
- 诉求：区分“不可信新增内容”和“用户主动维护的记忆根文件”，不能因一次不可信写入而永久移除整个文件，同时提供诊断、CLI 恢复和安全边界明确的重新信任机制。
- 社区判断：这是安全与可用性之间的核心冲突，最可能推动下一轮产品级设计调整。

### 4.2 PR 热点

#### 1. Widget Prompt 命令注入防护

- PR：https://github.com/openclaw/openclaw/pull/210111
- 标注：**P0、security-sensitive-changed**
- 价值：阻止 Agent 生成内容绕过 Control UI 的文本过滤并触发高权限斜杠命令，是今日最值得优先审查的安全改动。

#### 2. Doctor 被死 Gateway 锁阻塞并导致更新回滚

- PR：https://github.com/openclaw/openclaw/pull/210805
- 关联 Issue：https://github.com/openclaw/openclaw/issues/201472
- 价值：直接改善更新失败后的恢复能力，是 P0 发布阻断类问题。

#### 3. 小型 Gateway 共享读取 Worker

- PR：https://github.com/openclaw/openclaw/pull/210282
- 价值：针对低内存和 RSS 失控这一跨版本核心问题提供结构性优化。

#### 4. Codex 拒绝工具时保留原生编码能力

- PRs：  
  https://github.com/openclaw/openclaw/pull/210937  
  https://github.com/openclaw/openclaw/pull/210938
- 价值：解决工具策略粒度过粗造成的兼容性回归；其中一项仍需补充证明。

#### 5. Control UI 分组独立加载历史会话

- PR：https://github.com/openclaw/openclaw/pull/209641
- 价值：直接改善大量 Agent、多 Session 用户的高频管理体验。

---

## 5. Bug 与稳定性

> “已有 Fix PR”仅表示数据中存在明确关联 PR，不等同于已经合并或完成验证。

### P0 / 发布阻断级

| 问题 | 影响 | Fix PR 状态 |
|---|---|---|
| [macOS 托管 Gateway 停留在旧版本并进入凭据恢复循环](https://github.com/openclaw/openclaw/issues/203065) | 应用无法完成服务替换，更新后可能离线 | **已有方向性 PR**：https://github.com/openclaw/openclaw/pull/211011 |
| [无 `processNamespace` 的死锁阻塞 Doctor，并导致 2026.11.5 更新回滚](https://github.com/openclaw/openclaw/issues/201472) | 无法进入维护模式，更新失败 | **已有 PR**：https://github.com/openclaw/openclaw/pull/210805 |
| [SQLite 重建后仍于 15–24 小时内复发损坏](https://github.com/openclaw/openclaw/issues/126821) | 数据损坏、Gateway 拒绝服务或异常存活 | **暂无直接 Fix PR** |
| [Memory provenance 静默移除 `USER.md` / `MEMORY.md`](https://github.com/openclaw/openclaw/issues/153426) | 长期上下文丢失，且可能涉及安全边界 | 原 Issue 已关闭，但仍有恢复与设计讨论：https://github.com/openclaw/openclaw/issues/205456 |

### P1 / 高严重度

| 问题 | 影响 | Fix PR 状态 |
|---|---|---|
| [Gateway 外部内存 RSS 失控并触发 OOM](https://github.com/openclaw/openclaw/issues/154812) | 主机 OOM、服务关闭超时 | **有相关优化 PR，未必完全覆盖**：https://github.com/openclaw/openclaw/pull/210282 |
| [原生 Codex helper 完成后无法恢复父 Agent](https://github.com/openclaw/openclaw/issues/196199) | Goal 暂停、用户被助手锁定 | **暂无直接 Fix PR** |
| [Gateway 重启后大量 Agent 永久 degraded](https://github.com/openclaw/openclaw/issues/190307) | 会话无法接纳新任务，修复提示成本高 | **暂无直接 Fix PR** |
| [claude-cli 长回复完全丢失](https://github.com/openclaw/openclaw/issues/144809) | 生成内容在超时接管时丢失 | **暂无直接 Fix PR** |
| [SIGUSR1 延迟重启无法完成 shutdown](https://github.com/openclaw/openclaw/issues/144336) | 配置变更无法完成重启 | **暂无直接 Fix PR** |
| [Control UI 在 `Element.getAnimations()` 循环中占满 CPU](https://github.com/openclaw/openclaw/issues/196820) | macOS 应用及 Edge 前端卡死 | **暂无直接 Fix PR** |
| [更新激活阶段 Gateway 长时间停机](https://github.com/openclaw/openclaw/issues/181662) | 服务不可用时间可达约 19 分钟 | **有相关更新 PR**：https://github.com/openclaw/openclaw/pull/211011 |
| [无效后台结果占位符使现有 Session 停止回复](https://github.com/openclaw/openclaw/issues/206032) | 用户无法继续现有会话，重启无效 | **暂无直接 Fix PR** |
| [外部插件仍会在 turn 中重载，造成 40–70 秒停顿](https://github.com/openclaw/openclaw/issues/163029) | 主线程阻塞、响应显著变慢 | **暂无直接 Fix PR** |
| [重启后 durable context turn 卡在 session-rebound](https://github.com/openclaw/openclaw/issues/163566) | 每轮额外消耗约 80–150 秒 CPU | **暂无直接 Fix PR** |
| [Signal 消息写入重试循环约 23 小时](https://github.com/openclaw/openclaw/issues/143581) | 入站消息丢失或回复延迟数小时 | **暂无直接 Fix PR** |

### P2 / 重要但通常不直接阻断发布

- [macOS `gateway stop` / `stop --force` 均失败](https://github.com/openclaw/openclaw/issues/191944)：**暂无直接 Fix PR**。
- [更新激活时 DeepSeek Doctor source 准备失败](https://github.com/openclaw/openclaw/issues/203442)：**暂无直接直接 Fix PR**。
- [Cron 持久 Session 在轮换时反复被拒绝](https://github.com/openclaw/openclaw/issues/160494)：**暂无直接 Fix PR**。
- [`web_fetch` 冷回退同步加载无关插件并阻塞主线程](https://github.com/openclaw/openclaw/issues/166641)：**暂无直接直接 Fix PR**。
- [`sessions.delete` 返回成功但未删除无效运行窗口](https://github.com/openclaw/openclaw/issues/160719)：**已有 PR**：https://github.com/openclaw/openclaw/pull/210805。
- [通知驱动唤醒虚构发送者并维持虚构线程](https://github.com/openclaw/openclaw/issues/194662)：**暂无直接 Fix PR**。
- [Codex 动态工具描述变化导致线程每轮重绑](https://github.com/openclaw/openclaw/issues/148329)：**暂无直接 Fix PR**。
- [Dreaming 有失败或待处理叙事仍记为成功](https://github.com/openclaw/openclaw/issues/143206)：**暂无直接 Fix PR**。
- [Discord Components V2 卡片无法编辑](https://github.com/openclaw/openclaw/issues/165615)：**暂无直接 Fix PR**。
- [Telegram `requireMention` 未限制裸斜杠命令](https://github.com/openclaw/openclaw/issues/164065)：**暂无直接 Fix PR**。
- [恢复后的 Cron 工具警告仍被计为失败并重复报告](https://github.com/openclaw/openclaw/issues/198050)：**暂无直接 Fix PR**。
- [Memory Index 超过容量后直接中止而不重试](https://github.com/openclaw/openclaw/issues/196505)：**暂无直接 Fix PR**。
- [HEIC 转换失败后每次残留 250–400 MB RSS](https://github.com/openclaw/openclaw/issues/163107)：**暂无直接 Fix PR**。

### 稳定性判断

- **正向信号**：Gateway 重启/重连、内存 Worker 复用、状态清理、macOS 更新恢复等方面已有明确 PR。
- **负向信号**：SQLite 损坏、原生 Codex 父会话恢复、Claude 长回复丢失、Signal 写入丢失等高严重度问题仍缺少直接修复。
- **结论**：当前版本应视为功能快速迭代版本，生产部署建议继续执行 **数据库备份、版本回滚演练、Gateway 内存监控，以及关键消息链路回归测试**。

---

## 6. 功能请求与路线图信号

### 6.1 MCP Events 驱动 Agent Run

- 请求：让 OpenClaw 消费 `mcp.servers` 公布的 MCP Events，并为每个事件启动 Agent Run。  
  Issue：https://github.com/openclaw/openclaw/issues/166586
- 路线图判断：**中高概率进入后续版本**。该能力能把 MCP 从“工具调用”扩展到“事件驱动自动化”，与现有 Cron、Hooks 路线一致；但需先明确事件鉴权、去重、重放和隔离策略。

### 6.2 Inline Widget 在生成过程中实时渲染

- PR：https://github.com/openclaw/openclaw/pull/183395
- 能力：模型生成 widget 调用时展示不可执行的 HTML 预览，完整结果仍可在历史中查看。
- 路线图判断：**较可能随 Web UI 迭代合并**。但 PR 创建时间较长、体量 XL，且与近期 Control UI 启动性能调整存在体验取舍，需要维护者确认性能影响。

### 6.3 聊天回复显示模型生成速度

- PR：https://github.com/openclaw/openclaw/pull/209827
- 能力：在回复详情中展示 token/s 或生成速度，便于本地模型调优。
- 路线图判断：**适合小型 UI 增强批次**，但当前 PR 已关闭或等待作者处理，需重新提交或拆分。

### 6.4 Usage Footer 暴露认证 Profile

- Issue：https://github.com/openclaw/openclaw/issues/169428
- 诉求：在 `/usage full` 页脚模板中提供 `/status` 已显示的 `model.auth_label`。
- 路线图判断：**实现成本较低、需求明确**，可能进入近期 UX 优化版本。

### 6.5 Android 通知增强

- Issue：https://github.com/openclaw/openclaw/issues/143387
- 诉求：会话感知通知、来源标签、跨设备抑制。
- 路线图判断：当前已明确为**提案，不再推进实现或准备 PR**，短期进入版本的可能性较低。

### 6.6 配置允许图像生成模型用于媒体配置

- PR：https://github.com/openclaw/openclaw/pull/210994
- 修复：`google/gemini-nano-banana-2.1` 被 `mediaModels.image` 拒绝的问题。
- 路线图判断：**高概率作为配置兼容性修复进入下一补丁版本**。

### 6.7 浏览器读取后允许 fallback model 完成回复

- PR：https://github.com/openclaw/openclaw/pull/207976
- 能力：即使主模型在浏览器读取后出现计费错误，已配置 fallback model 仍可继续完成回复。
- 路线图判断：**较可能进入下一版本**，但涉及模型路由兼容性，需要验证错误阶段和重试边界。

### 6.8 CLI 模型生成速度及更多可观测性

近期多个 UI PR 显示社区正推动更完整的模型、任务和自动化可观测性，包括：

- 失败自动化直接定位：https://github.com/openclaw/openclaw/pull/211012  
- 聊天搜索位置保持：https://github.com/openclaw/openclaw/pull/209243  
- Gateway 注册性能优化：https://github.com/openclaw/openclaw/pull/210751  

这些改动共同指向下一阶段重点：**从“功能可用”转向“可诊断、可恢复、可管理”**。

---

## 7. 用户反馈摘要

### 7.1 最突出的真实痛点：升级后无法稳定恢复

用户并不仅抱怨单个功能错误，而是描述了“**原本稳定的环境，升级后进入数小时甚至更长的故障恢复**”：

- 2026.9.5 升级后出现崩溃、挂起和恢复困难：  
  https://github.com/openclaw/openclaw/issues/153257
- npm 更新激活阶段停机近 19 分钟：  
  https://github.com/openclaw/openclaw/issues/181662
- macOS 应用更新后服务版本不一致并进入凭据恢复循环：  
  https://github.com/openclaw/openclaw/issues/203065
- Doctor 被旧锁阻止并导致更新回滚：  
  https://github.com/openclaw/openclaw/issues/201472

**满意点**：Gateway 新版本已重视平滑重启、消息排队和失败恢复。  
**不满意点**：更新过程仍缺乏足够透明、可控和可回滚的保障。

### 7.2 Gateway 是用户感知最强的故障中心

多个场景都指向 Gateway：

- stop 命令无法停止进程；
- 重启后 Agent 永久 degraded；
- WAL checkpoint 被阻塞；
- RSS 超出 V8 Heap 并触发 OOM；
- 排空时仍运行健康定时器；
- 插件重载阻塞主线程 40–70 秒。

相关链接：  
https://github.com/openclaw/openclaw/issues/191944  
https://github.com/openclaw/openclaw/issues/190307  
https://github.com/openclaw/openclaw/issues/164294  
https://github.com/openclaw/openclaw/issues/154812  
https://github.com/openclaw/openclaw/issues/153899  
https://github.com/openclaw/openclaw/issues/163029

**核心诉求**：Gateway 必须做到“**可停止、可更新、可回滚、可诊断、资源有界**”。

### 7.3 多 Agent 和低配环境下的资源压力明显

有用户在 1 GiB、768 MiB 服务 cgroup、无 swap 的 ARM64 环境中触发 OOM；也有用户报告 Gateway RSS 达到约 9.32 GiB，而 V8 Heap 仅占较小部分：

https://github.com/openclaw/openclaw/issues/192547  
https://github.com/openclaw/openclaw/issues/154812

**使用场景**：自托管、低配 NAS/ARM64 设备、多 Agent 长期运行。  
**用户期望**：资源占用与实际负载匹配，而不是由固定 Worker、重复元数据扫描或非 V8 内存泄漏放大。

### 7.4 长期记忆不可见、不可恢复的问题削弱用户信任

`MEMORY.md` 和 `USER.md` 被静默排除后，缺少足够诊断和恢复入口：

https://github.com/openclaw/openclaw/issues/153426  
https://github.com/openclaw/issues/205456  
https://github.com/openclaw/openclaw/issues/209164

**用户痛点**：用户无法区分安全隔离机制、文件内容问题与系统故障；也不知道应如何重新建立信任。  
**期望**：单条不可信内容应被隔离，而不是整个长期记忆文件永久退出上下文。

### 7.5 消息丢失比一般 UI 问题更影响信任

- 原生 Codex helper 完成后父任务不再恢复；
- Claude 长回复整体丢失；
- Signal 入站消息数小时无法写入；
- iOS 视频上传重连后仍显示可能未发送；
- Matrix 在图片生成完成与新消息并发时关闭消费者。

https://github.com/openclaw/openclaw/issues/196199  
https://github.com/openclaw/openclaw/issues/144809  
https://github.com/openclaw/openclaw/issues/143581  
https://github.com/openclaw/openclaw/pull/210820  
https://github.com/openclaw/openclaw/issues/191476

**用户结论**：会话连续性和“消息究竟是否已处理、是否会重复”是多渠道用户最敏感的指标。

### 7.6 UI 改进获得明确正向反馈方向

社区持续提出：

- 分组会话独立加载；
- 搜索后保持位置；
- 一键打开失败自动化；
- 手机端资源选择器不被裁切；
- 共享 Gateway 中标识 Guest 用户；
- 展示模型生成速度。

这些需求说明 Control UI 已从“基本可用”进入“**多会话、多用户、多模型场景下的精细化运营**”阶段。

---

## 8. 待处理积压

### 8.1 长期高热但缺少直接 Fix PR

1. **SQLite 重建后仍复发损坏**  
   https://github.com/openclaw/openclaw/issues/126821  
   涉及数据损坏和服务瘫痪，建议最高优先级接管。

2. **原生 Codex helper 完成后父 Agent 无法恢复**  
   https://github.com/openclaw/openclaw/issues/196199

3. **Gateway 重启后大量 Agent 永久 degraded**  
   https://github.com/openclaw/openclaw/issues/190307

4. **Claude CLI 长回复丢失**  
   https://github.com/openclaw/openclaw/issues/144809

5. **macOS stop 命令无法停止 Gateway**  
   https://github.com/openclaw/openclaw/issues/191944

6. **WAL checkpoint 长期被 Reader 阻塞**  
   https://github.com/openclaw/openclaw/issues/164294

7. **Dreaming 任务失败或 pending 仍记为成功且不重试**  
   https://github.com/openclaw/openclaw/issues/143206

8. **Memory Index 超过容量直接中止**  
   https://github.com/openclaw/openclaw/issues/196505

### 8.2 需要维护者或产品决策

1. **更新机制总体设计**：  
   https://github.com/openclaw/openclaw/issues/204775

2. **Memory provenance 应隔离变更还是隔离整个文件**：  
   https://github.com/openclaw/openclaw/issues/209164

3. **Code Mode Guest Script 错误与 Host 错误需要更清晰区分**：  
   https://github.com/openclaw/openclaw/issues/167609

4. **Cron 持久 Session 轮换时的 admission 行为**：  
   https://github.com/openclaw/openclaw/issues/160494

5. **MCP Events 是否进入正式事件驱动路线**：  
   https://github.com/openclaw/openclaw/issues/166586

### 8.3 等待审查或证据的长期 PR

- Inline Widget 生成时渲染，XL、持续时间较长：  
  https://github.com/openclaw/openclaw/pull/183395
- 回滚 Control UI 启动优化，恢复 Chat/New Session 旧行为：  
  https://github.com/openclaw/openclaw/pull/211009
- Codex 工具策略修复，其中依赖 PR 仍需证明：  
  https://github.com/openclaw/openclaw/pull/210937  
  https://github.com/openclaw/openclaw/pull/210938
- Widget Prompt 权限隔离的安全敏感 PR：  
  https://github.com/openclaw/openclaw/pull/210111
- Gateway 低内存 Worker 共享优化：  
  https://github.com/openclaw/openclaw/pull/210282

---

## 总体健康度评估

| 维度 | 评价 | 依据 |
|---|---|---|
| 开发活跃度 | **高** | 24 小时内 500 条 Issue 更新、500 条 PR 更新 |
| 发布节奏 | **高** | 正式版与 Beta 同日发布 |
| 功能推进 | **较高** | MCP、Widget、Codex、Control UI、多端体验均有改动 |
| 稳定性 | **中等偏弱** | 内存、数据库、消息丢失、重启恢复问题仍突出 |
| 安全治理 | **关注** | 已有 Widget 命令注入修复，但记忆 provenance 仍有产品争议 |
| 维护响应 | **承压** | 多个高热 Issue 同时标记 `no-new-fix-pr` 与 `needs-maintainer-review` |
| 下一版本建议 | **先收敛再扩展** | 优先合并 P0/P1、更新恢复、数据库和消息可靠性修复 |

**结论：OpenClaw 正处于高速迭代期，功能覆盖面和社区贡献度都很强，但当前主要风险不是缺少功能，而是高并发开发下，Gateway、状态数据库、消息可靠性和升级恢复问题尚未形成足够稳定的闭环。建议下一阶段优先处理 P0/P1、明确 Memory provenance 产品策略，并对更新流程进行端到端回归验证。**

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析

**分析日期：2026-12-03｜观察窗口：过去 24 小时**

## 1. 生态全景

过去 24 小时，开源个人 AI 助手与自主智能体生态呈现出**“高活跃、快发布、重可靠性，但成熟度分化明显”**的态势：OpenClaw、Hermes Agent、QwenPaw 分别出现 500、50、36 条 PR 更新，OpenClaw 与 Hermes 还在同一天发布新版本，说明头部项目仍处于高速迭代期。  
与此同时，Gateway/Worker 生命周期、状态数据库、上下文预算、消息可靠性、审批与权限边界、跨平台兼容，成为多个项目反复出现的共同问题。  
社区关注点正从“Agent 能不能调用工具”转向“能否稳定运行、可恢复、可治理”，尤其体现在更新回滚、长期运行、子代理隔离、密钥遮罩和 Web3 强制审批等方面。  
成熟度分层显著：**OpenClaw 生态规模最大但维护承压；NanoBot、QwenPaw 修复效率较高但分别存在 PR 积压；LobsterAI 进入交付整合期；OpenHuman 正集中加固安全边界；PicoClaw 处于小规模稳定化；IronClaw 暂无社区活动信号。**

---

## 2. 各项目活跃度对比

> 注：各仓库数据口径不完全一致。OpenClaw 的 500 条 Issue/PR 是“更新量”，包含新开、活跃、关闭等；其他项目采用日报中的 Issue/PR 更新总数。健康度为基于当天活跃度、积压、发布闭环及稳定性风险的综合判断。

| 项目 | Issues | PR | Release | 24h 特征 | 健康度 |
|---|---:|---:|---|---|---|
| **OpenClaw** | 500 条更新；399 活跃/新开、101 关闭 | 500 条更新；261 待合并、239 合并/关闭 | **v2026.12.1、v2026.12.1-beta.4** | 同日发布正式版和 Beta；Gateway、数据库、更新恢复、安全权限集中推进，但 261 条 PR 待审 | **高活跃、风险偏高、待收敛** |
| **NanoBot** | 8 条更新；3 活跃/新开、5 关闭 | 50 条更新；7 待合并、43 合并/关闭 | 无 | 关闭率约 86%；Provider 兼容、Prompt Cache、会话和 WebUI 修复密集落地 | **良好偏高** |
| **PicoClaw** | 1 条更新 | 7 条更新；1 待合并、6 关闭 | 无 | QQ 多模态、WebSocket 鉴权、DuckDuckGo 解析；历史 PR 集中清理 | **中等偏好** |
| **IronClaw** | 0 | 0 | 无 | 过去 24 小时无活动 | **静默 / 暂无法判断** |
| **LobsterAI** | 0 | 8 条更新，全部关闭 | 无正式 Release；有 `Release/2026.12.2` 准备 PR | Windows 连接器、云同步、远程连接集中交付，无待合并 PR | **良好，但发布闭环待确认** |
| **QwenPaw** | 16 条更新；13 活跃/新开、3 关闭 | 36 条更新；32 待合并、4 合并/关闭 | 无 | 贡献活跃但待合并占约 89%；插件、上下文、路由、企业化同时推进 | **活跃，但积压偏高** |
| **Hermes Agent** | 50 条更新；40 活跃/新开、10 关闭 | 50 条更新；36 待合并、14 合并/关闭 | **v0.23.6** | 一次汇总约 586 个 PR；Windows、Gateway、桌面重设计回归突出 | **中等偏活跃** |
| **OpenHuman** | 2 条活跃 | 6 条，全部待合并 | 无 | 今日主题高度集中于审批、Web3、认证、路径及 RPC 生命周期安全加固 | **中高，交付尚未落地** |

### 活跃度分层

- **第一梯队：OpenClaw**——绝对规模领先，但问题复杂度和维护负担也最高。
- **第二梯队：Hermes Agent、QwenPaw**——均有 50/36 条 PR 更新，但都存在 30 条以上待合并 PR。
- **第三梯队：NanoBot**——规模较小，但关闭率很高，工程收敛效率突出。
- **交付整合梯队：LobsterAI**——无公开待合并项，重点已转向版本发布与实机验证。
- **定向开发梯队：PicoClaw、OpenHuman**——活动量不高，但目标明确。
- **静默项目：IronClaw**——当前数据不足以判断趋势。

---

## 3. OpenClaw 在生态中的定位

### 3.1 生态规模领先

OpenClaw 当日处理 **1,000 条 Issue/PR 更新**，相较之下：

- Hermes Agent：100 条；
- QwenPaw：52 条；
- NanoBot：58 条；
- LobsterAI：8 条。

从公开贡献规模看，OpenClaw 已累计：

- **3,466 commits**
- **3,184 pull requests**
- **180 contributors**

这表明它已经不只是单一产品，而是当前个人 AI 助手生态中规模最大、社区参与最广的协作枢纽之一。

### 3.2 核心优势

1. **产品覆盖面最广**  
   同时覆盖 Gateway、Control UI、多渠道消息、记忆、MCP、插件、Web3/安全边界、Codex、移动端、macOS 托管服务和自动更新。

2. **多渠道与多端完整度较高**  
   已覆盖 Telegram、Discord、Signal、WhatsApp、Matrix、iMessage、飞书等生态，并处理 iOS、Android、macOS、Windows 客户端问题。

3. **运维与治理基础设施成熟**  
   具备状态数据库、Doctor、Session 生命周期、凭据管理、消息队列、平滑重启等生产化机制。

4. **扩展生态潜力最大**  
   MCP Events、Inline Widget、工具策略、记忆系统和控制台方向，使 OpenClaw 有机会成为“个人 Agent 运行时 + 操作界面”的平台型项目。

### 3.3 与同类项目的技术路线差异

| 项目 | 核心路线 |
|---|---|
| **OpenClaw** | Gateway 常驻运行时 + 多渠道消息总线 + Session/Agent 状态数据库 + Control UI，强调持续在线和多入口协同 |
| **Hermes Agent** | CLI/桌面端 + Worker/Codex/Kanban + 插件平台，强调编码型 Agent、远程后端和扩展生态 |
| **QwenPaw** | 插件化 Agent 平台 + IM/Console + 本地模型，重点推进国产 Provider、企业治理和多模态知识链 |
| **NanoBot** | 轻量、多 Provider、自托管助手，侧重快速兼容、较低部署成本和 WebUI 体验 |
| **PicoClaw** | 轻量个人 Agent/机器人，强调小设备、渠道接入和 OpenAI-compatible Provider 扩展 |
| **LobsterAI** | 桌面端个人助手 + 连接器 + 云同步 + 远程控制，偏消费级工作台和跨设备协作 |
| **OpenHuman** | 以个人记忆/大脑为核心，强调 Agent 操作审批、隐私边界、身份认证和可治理执行 |
| **IronClaw** | 当日无信号，暂无法定位 |

### 3.4 核心短板

OpenClaw 的规模也带来明显代价：

- **261 条 PR 待合并**，审查吞吐无法完全匹配贡献速度；
- 多个 P0/P1 问题仍缺少直接修复 PR；
- Gateway 同时成为消息、状态、插件、更新和多 Agent 的故障中心；
- SQLite 损坏、WAL checkpoint、RSS/OOM、消息丢失等均属底层可靠性问题；
- Memory provenance、Widget 命令边界等产品级安全问题尚未完全收敛。

**判断：**OpenClaw 已是生态事实上的头部参照，但当前更像“高速演进的平台”，而非“低风险稳定产品”。其下一阶段竞争力取决于能否把规模转化为稳定版本和可诊断运维能力。

---

## 4. 共同关注的技术方向

### 4.1 Gateway、Worker 与后台服务生命周期

- **OpenClaw**：Gateway 重启、排队、重连、RSS、WAL checkpoint、Doctor 锁和排空生命周期。
- **Hermes Agent**：Windows Gateway 身份验证、升级时 Gateway 恢复、Telegram SIGUSR1 重启丢消息。
- **NanoBot**：延迟加载 CLI 编辑器和 tokenizer，降低首次响应前启动成本。
- **QwenPaw**：路由泄漏导致频道 worker 长期运行后停止收消息。
- **OpenHuman**：桌面 Shell 直接持有 RPC listener，消除端口二次绑定竞态。

**共同诉求：**后台组件必须具备**可停止、可恢复、不重复、不丢消息、资源有界**的生命周期。

### 4.2 上下文、记忆与会话完整性

- **OpenClaw**：`MEMORY.md`/`USER.md` 被 provenance 排除、短期记忆上限、Dreaming 晋升失败。
- **NanoBot**：会话压缩失败时错误提交 16,000 字符片段，PR #6926 待合并。
- **QwenPaw**：连续约 20 次 MCP 调用触发上下文超限。
- **Hermes Agent**：压缩摘要排序与时间戳不一致、重复 profile reconciliation 破坏 MCP 工具。
- **OpenHuman**：图片无法进入 brain，文档/多模态摄取链不完整。

**共同诉求：**长任务中必须对工具结果、压缩摘要、长期记忆和多媒体输入实施**分层存储、预算管理、失败保护与可恢复机制**。

### 4.3 权限、审批与安全边界

- **OpenClaw**：Widget Prompt 命令注入防护、Codex 工具拒绝策略。
- **Hermes Agent**：密钥遮罩吞掉 `;`、`|`、`&&`，导致审批卡片掩盖真实命令结构。
- **OpenHuman**：Agent acting call 审批、Web3 强制审批、缺少审批闸门时拒绝执行。
- **NanoBot**：明确 Shell、插件、MCP 和 SSRF 防护的真实边界。

**共同诉求：**安全机制需要默认启用、失败关闭，并确保**脱敏不改变命令语义、UI 内容不能绕过权限边界**。

### 4.4 Provider 兼容与模型治理

- **NanoBot**：Bedrock 新 Claude 模型参数兼容、Bedrock Prompt Cache。
- **PicoClaw**：新增 AI/ML API 作为具名 OpenAI-compatible Provider。
- **QwenPaw**：决策模型 UI 与运行时白名单不一致，接入阿里云 Token Plan、ZLeaP。
- **OpenClaw**：Codex 工具策略、多模型 fallback、图像模型配置兼容性。

**共同诉求：**Provider 能力需要标准化声明，包括模型列表、流式输出、工具调用、缓存、fallback、错误映射与能力降级，避免 UI 可配置但运行时不支持。

### 4.5 更新、回滚与版本闭环

- **OpenClaw**：正式版与 Beta 同日发布，但更新、Doctor、锁文件和凭据恢复仍不顺畅。
- **Hermes Agent**：v0.23.6 汇总约 586 个 PR；更新锁与 Gateway 恢复存在竞态。
- **LobsterAI**：`Release/2026.12.2` 准备 PR 已关闭，但没有正式 Release。
- **PicoClaw / NanoBot**：大量历史 PR 集中关闭，需要核验真实合入情况。

**共同诉求：**版本发布必须提供**明确 changelog、迁移说明、原子切换、回滚路径、合入清单和真实发布产物**。

### 4.6 多端 WebUI 与跨端体验

- **OpenClaw**：Control UI 分组加载、搜索位置、自动化失败定位、iOS 上传恢复。
- **NanoBot**：移动端布局、Liquid Glass、macOS 标题栏、任务标题同步。
- **QwenPaw**：Android Enter 键、Markdown 表格、Monaco 高亮、UI/UX 专项改造。
- **Hermes Agent**：桌面重设计后分组、排序、头像、运行状态和原生标题栏回归。
- **LobsterAI**：云同步入口整合、移动端远程付费确认。

**共同诉求：**产品正在从“能用”进入**多会话、多 Agent、多设备、多模型环境下的精细化运营阶段**。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键特征 |
|---|---|---|---|
| **OpenClaw** | 多渠道个人助手、常驻 Agent、记忆、插件、Control UI | 高级个人用户、团队运营者、需要多入口协同的自托管用户 | Gateway 常驻进程、消息总线、Session/状态数据库、多客户端、复杂插件与工具体系 |
| **NanoBot** | 轻量多 Provider 助手、文件处理、渠道接入、WebUI | 注重成本、简单部署和多模型切换的开发者/个人用户 | 轻量 Python 核心、Provider 适配层、WebUI 与渠道插件；部署复杂度低于 OpenClaw |
| **PicoClaw** | 轻量机器人、QQ 多模态、Web 搜索、Provider 聚合 | 小设备、边缘场景和轻量个人助理用户 | 轻量运行时、多渠道接入，强调 OpenAI-compatible 统一接入 |
| **LobsterAI** | 桌面助手、连接器、云同步、远程控制与审批 | 消费级个人用户、远程使用和国内办公协作用户 | 桌面主进程/渲染进程、连接器 CLI、DSH 远程链路、移动审批 |
| **QwenPaw** | IM Agent、本地模型、插件/MCP、企业治理、控制台 | 国内企业、国产模型用户、本地部署和二次开发团队 | 插件化、多 Provider、Console、本地引擎、企业模块；扩展面广但集成复杂 |
| **Hermes Agent** | 编码 Agent、Worker、Kanban、插件、桌面 Portal | 开发者、远程多代理和编码自动化用户 | CLI/桌面、Codex app-server、SSH/Docker 后端、技能与插件治理 |
| **OpenHuman** | 长期记忆、隐私邮件、Agent acting、Web3 操作 | 重视个人数据、记忆、审批和资产安全的个人用户 | Rust Core + 桌面壳 + 安全模块，强调 fail-closed 和操作治理 |
| **IronClaw** | 暂无足够当日信号 | 暂无足够当日信号 | 暂无足够当日信号 |

### 定位差异的关键判断

- **追求功能广度和常在线能力**：OpenClaw。
- **追求轻量、多模型和成本效率**：NanoBot。
- **追求编码和远程多代理工作流**：Hermes Agent。
- **追求本地模型、企业治理和 IM 集成**：QwenPaw。
- **追求桌面个人工作台和远程操作**：LobsterAI。
- **追求记忆、隐私和资产操作安全**：OpenHuman。
- **追求边缘设备与轻量渠道机器人**：PicoClaw。

---

## 6. 社区热度与成熟度

### 6.1 社区热度分层

#### S 级：OpenClaw

- 单日 500 Issues + 500 PR 更新；
- 107 评论的更新机制设计 Issue；
- 多个 30–44 评论的高热 Issue；
- 同日发布正式版和 Beta；
- 累计 180 contributors。

这是当前生态中**社区规模、讨论密度和版本影响力最强**的项目。

#### A 级：Hermes Agent、QwenPaw

- Hermes：50 Issues + 50 PR，更新期间同时发布 v0.23.6；
- QwenPaw：16 Issues + 36 PR，32 条待合并；
- 两者的用户反馈均已触及生产级底层问题。

属于**快速扩展但需要加强维护吞吐**的阶段。

#### B 级：NanoBot

- 8 Issues + 50 PR；
- 43 条 PR 关闭、7 条待合并；
- 没有明确高热 Issue 积压。

属于**质量巩固与持续打磨阶段**，工程闭环效率优于项目规模。

#### B 级：LobsterAI

- 8 条 PR 全部关闭、无待合并项；
- 但没有 Issue 数据，也没有正式 Release。

属于**交付收口阶段**，应关注发布确认和用户反馈，而非功能数量。

#### C 级：PicoClaw、OpenHuman

- PicoClaw：1 Issue + 7 PR；
- OpenHuman：2 Issues + 6 PR，全部待合并。

开发活动有限但主题集中：

- PicoClaw 处于**渠道兼容和搜索可靠性小步收敛阶段**；
- OpenHuman 处于**安全边界集中加固阶段**，但尚未形成用户可感知交付。

#### D 级：IronClaw

过去 24 小时无活动，缺少判断社区健康度的有效信号。

### 6.2 成熟度结论

- **快速迭代期**：OpenClaw、Hermes Agent、QwenPaw、OpenHuman。
- **质量巩固期**：NanoBot。
- **交付整合期**：LobsterAI。
- **轻量稳定化期**：PicoClaw。
- **活动不足或静默期**：IronClaw。

---

## 7. 值得关注的趋势信号

### 趋势一：Agent Runtime 正成为新的竞争层

OpenClaw 的 Gateway、Hermes 的 Gateway/Worker、QwenPaw 的路由与插件生命周期、NanoBot 的启动成本、OpenHuman 的 RPC listener，共同表明竞争焦点已从模型调用层转向：

- 进程生命周期；
- 状态持久化；
- 并发路由；
- 崩溃恢复；
- 资源边界；
- 升级原子性。

**开发者参考价值：**构建个人 AI 助手时，应把 runtime 当作核心产品，而不是简单包装层。

### 趋势二：长任务可靠性成为第一优先级

上下文超限、会话压缩损坏、工具结果膨胀、记忆晋升失败、消息丢失和子代理污染，出现在多个项目中。

**开发者参考价值：**需要把工具结果裁剪、摘要、checkpoint、上下文预算和子代理隔离设计为基础设施，而不是事后补丁。

### 趋势三：安全模型从“提示用户确认”转向“默认失败关闭”

OpenHuman 的统一审批、Web3 强制审批、安全模块默认启用，以及 Hermes 的命令结构安全遮罩，代表更成熟的安全方向：

- 无审批组件即拒绝；
- 无安全模块即不启动关键服务；
- 脱敏不能改变原始命令结构；
- Agent 生成内容不能绕过 UI 权限边界。

**开发者参考价值：**审批应被视为不可绕过的系统约束，而非提示词或可选 middleware。

### 趋势四：Provider 数量增长正在转向能力标准化

NanoBot 的 Bedrock Prompt Cache、PicoClaw 的 AI/ML API、QwenPaw 的决策模型白名单和 OpenClaw 的 fallback 模型，都反映 Provider 接入已成为高频工作。

**开发者参考价值：**建议建立统一能力矩阵，明确流式、工具调用、缓存、多模态、fallback、错误恢复和超时语义，减少逐家硬编码。

### 趋势五：跨端体验成为留存核心

NanoBot、QwenPaw、Hermes、OpenClaw 和 LobsterAI 都在集中处理移动布局、标题栏、会话管理、搜索位置、任务标题、远程审批和上传恢复。

**开发者参考价值：**个人 AI 助手的竞争单位已经从“模型回答质量”扩展到“全天、多设备、多会话持续使用是否顺手”。

### 趋势六：社区反馈正在从功能可用转向恢复能力

用户最敏感的指标集中在：

- 更新失败后能否回滚；
- Gateway 能否停止和重启；
- 消息是否丢失或重复；
- Agent 是否永久 degraded；
- 记忆能否恢复；
- 审批是否准确展示真实命令。

**开发者参考价值：**下一阶段产品指标应加入恢复时间、消息幂等率、状态一致性、失败可诊断率和回滚成功率。

### 趋势七：高速贡献正在造成维护瓶颈

OpenClaw 261 条、QwenPaw 32 条、Hermes 36 条待合并 PR，说明“贡献多”并不等于“交付快”。

**开发者参考价值：**需要加强：
- PR 分批与标签；
- 高风险修复快速通道；
- 长期 PR 拆分和 stale 治理；
- 关闭 PR 的真实合入核验；
- 变更后自动回归矩阵。

---

## 决策建议

### 若目标是建设生产级个人 AI 助手

优先参考 **OpenClaw** 的多渠道、Session 和运维体系，但必须补足其当前短板：数据库一致性、升级回滚、资源上限和消息幂等。

### 若目标是快速构建轻量、多 Provider 助手

优先参考 **NanoBot**。其 Provider 兼容、Prompt Cache、会话压缩保护和 WebUI 收敛效率明显优于多数同类项目，但需注意图片处理与安全边界仍需加强。

### 若目标是编码型、多代理和远程开发

优先参考 **Hermes Agent**，但应重点规避其 Windows 兼容、Worker 状态绑定和升级竞态问题。

### 若目标是本地模型 + IM + 企业治理

优先参考 **QwenPaw**，同时关注插件热重载、上下文治理和 PR 积压对长期稳定性的影响。

### 若目标是桌面个人工作台与远程操作

优先参考 **LobsterAI**，重点验证正式 Release、Windows 实机连接器授权和远程审批链路。

### 若目标是个人记忆、隐私与高风险操作治理

优先参考 **OpenHuman** 的 fail-closed 设计，但其 6 条核心 PR 全部未合并，当前更适合作为架构参考而非可直接采用的生产版本。

**综合结论：**生态正在从“个人 AI 助手 Demo”进入“长期运行、跨设备、可治理 Agent Runtime”的阶段。未来胜出者不仅需要更强的模型和工具调用能力，更需要同时解决**状态一致性、更新恢复、上下文治理、安全审批和跨端体验**五个核心问题。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**统计日期：2026-12-03**  
**统计范围：过去 24 小时**

## 1. 今日速览

- NanoBot 过去 24 小时共更新 **8 个 Issues、50 个 Pull Requests**，其中 Issue 新开/活跃 3 条、关闭 5 条；PR 已合并/关闭 43 条、待处理 7 条。
- 今日**没有新版本发布**，但开发吞吐较高，主要集中在 **WebUI 体验优化、Provider 兼容性、会话稳定性与渠道修复**。
- 已合并 PR 覆盖 Claude/Bedrock 参数兼容、Prompt Cache、工具调用图像复用、Telegram 消息 ID、会话压缩与 WebUI 移动端布局等问题，明显改善了多 Provider 和多端使用体验。
- 仍需关注两个高价值未合并方向：WebUI 的“液态玻璃”视觉升级与智能体任务标题同步；它们尚不能视为已进入下一版本。
- 项目整体健康度评估为**良好偏高**：关闭率较高、修复覆盖全面，但视觉与功能型 PR 较多、待合并队列仍有 7 项，且图片处理、显存检测等新需求尚未形成完整路线图。

---

## 3. 项目进展

### 3.1 Provider 与模型兼容

- **[#6913 已关闭]** 修复 Bedrock 调用 Claude 新模型时因固定发送 `temperature` 而失败的问题，同时调整 `reasoningEffort` 的适用范围。  
  该修复直接覆盖 [#6912](https://github.com/HKUDS/nanobot/issues/6912) 中的三个 Bedrock/Claude 兼容问题，属于今日优先级最高的稳定性修复之一。  
  链接：[PR #6913](https://github.com/HKUDS/nanobot/pull/6913)

- **[#6904 已关闭]** 为 Bedrock 上受支持的 Claude 模型加入 Prompt Cache 检查点，复用重复的 system prompt、工具定义和对话前缀，降低长会话及工具循环中的输入成本。  
  对应需求：[Issue #6849](https://github.com/HKUDS/nanobot/issues/6849)。  
  链接：[PR #6904](https://github.com/HKUDS/nanobot/pull/6904)

- **[#6884 已关闭]** 修复 Claude 助手仅发起工具调用、没有文本内容时，兼容 Provider 路径会丢失历史缓存标记的问题；改为将缓存断点放到后续工具结果上。  
  链接：[PR #6884](https://github.com/HKUDS/nanobot/pull/6884)

- **[#6898 已关闭]** 在同一工具调用轮次中复用已经编码的内联图片，避免每次重新进行图片编码和缩放。该改动是图片处理缓存方向的重要增量，但尚不等于完整的可配置图片处理系统。  
  关联需求：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)。  
  链接：[PR #6898](https://github.com/HKUDS/nanobot/pull/6898)

### 3.2 会话、记忆与任务路由

- **[#6926 待合并，P1]** 当会话压缩失败时，保留原始消息、已有 checkpoint 和归档位置，避免错误地将约 16,000 字符的会话片段当作模型摘要提交。该修复直接面向会话数据完整性。  
  链接：[PR #6926](https://github.com/HKUDS/nanobot/pull/6926)

- **[#6922 待合并，P1]** 让 WebUI 话题标题随当前任务变化：后台请求可继续沿用原标题，任务明确后可替换模糊标题，也支持手动重命名。  
  链接：[PR #6922](https://github.com/HKUDS/nanobot/pull/6922)

- **[#6883 已关闭]** 修复 WebUI 新建 fork 在首次发送消息前收到空闲压缩通知时，通知被错误发送到原话题的问题。  
  关联 Issue：[#6866](https://github.com/HKUDS/nanobot/issues/6866)。  
  链接：[PR #6883](https://github.com/HKUDS/nanobot/pull/6883)

- **[#6873 已关闭]** 为已归档会话的顶部工具栏增加“取消归档”入口，并支持窄屏下的“More”菜单。  
  链接：[PR #6873](https://github.com/HKUDS/nanobot/pull/6873)

### 3.3 WebUI 与桌面体验

- **[#6920 已关闭]** 完成移动端聊天布局、输入框、顶部栏和底部抽屉的集中优化，包括单行输入框、紧凑元信息区和更清晰的子智能体状态。  
  链接：[PR #6920](https://github.com/HKUDS/nanobot/pull/6920)

- **[#6924 已关闭]** 恢复聊天输入框的文字内边距，修复占位文本、光标和草稿贴边问题。  
  链接：[PR #6924](https://github.com/HKUDS/nanobot/pull/6924)

- **[#6921 待合并]** 修复 macOS 全尺寸窗口中标题栏按钮看似可点击但无响应的问题，并为猫咪按钮预留空间。  
  链接：[PR #6921](https://github.com/HKUDS/nanobot/pull/6921)

- **[#6927 待合并]** 为 WebUI 浮动栏、面板、对话框、抽屉和 Toast 引入跨浏览器的 Liquid Glass 光学效果，不增加新的前端依赖。属于较大的视觉层改造，仍需关注兼容性与可维护性。  
  链接：[PR #6927](https://github.com/HKUDS/nanobot/pull/6927)

- **[#6890 已关闭]** 重构活跃会话面板，为不同项目提供工作区上下文，并以紧凑双行结构展示会话及图标状态。  
  链接：[PR #6890](https://github.com/HKUDS/nanobot/pull/6890)

- **[#6869 已关闭]** 在用户悬停或聚焦会话标题时预加载聊天视图，减少首次打开会话时约 160 kB gzip 资源包造成的等待。  
  链接：[PR #6869](https://github.com/HKUDS/nanobot/pull/6869)

- **[#6867 已关闭]** 移除 Mission Control 替换侧边栏后已无调用方的旧 workbench 会话 UI，减少冗余状态计算和测试负担。  
  链接：[PR #6867](https://github.com/HKUDS/nanobot/pull/6867)

- **[#6870 已关闭]** 调整加载骨架屏，使其与当前工作区结构一致，避免会话列表加载时聊天输入框和侧边栏短暂闪现后消失。  
  链接：[PR #6870](https://github.com/HKUDS/nanobot/pull/6870)

- **[#6888 已关闭]** 修正 Overview 会话选择器勾选图标过小且偏位的问题。  
  链接：[PR #6888](https://github.com/HKUDS/nanobot/pull/6888)

### 3.4 Gateway、渠道、安全与性能

- **[#6919 已关闭]** 延迟加载交互式 CLI 编辑器，并仅在确实需要时构建本地 tokenizer 词表，降低前台 Gateway 首次响应前的启动成本，同时保留 TTY 恢复和历史兼容。  
  链接：[PR #6919](https://github.com/HKUDS/nanobot/pull/6919)

- **[#6882 已关闭]** 在 Telegram 渠道内统一将消息 ID 规范化为字符串，并在需要时转回整数，修复服务重启后任务标题不可读的问题。  
  关联 Issue：[#6879](https://github.com/HKUDS/nanobot/issues/6879)。  
  链接：[PR #6882](https://github.com/HKUDS/nanobot/pull/6882)

- **[#6881 已关闭]** 修订安全文档，明确 Shell 路径检查、插件、MCP Server 和 SSRF 防护各自实际覆盖的范围，避免将“尽力检查”误解为完整沙箱或绝对安全保证。  
  关联 Issue：[#6830](https://github.com/HKUDS/nanobot/issues/6830)。  
  链接：[PR #6881](https://github.com/HKUDS/nanobot/pull/6881)

### 进展评估

今日已关闭的 43 个 PR 表明项目迭代吞吐很高，且多数变更直接对应已报告问题，尤其是 Provider、缓存、会话和渠道稳定性。**项目功能与稳定性均向前推进了明显一步**；不过 [#6926](https://github.com/HKUDS/nanobot/pull/6926)、[#6921](https://github.com/HKUDS/nanobot/pull/6921)、[#6922](https://github.com/HKUDS/nanobot/pull/6922) 和 [#6927](https://github.com/HKUDS/nanobot/pull/6927) 尚待合并，暂不能计入已落地能力。

---

## 4. 社区热点

> 今日提供的 PR 数据未包含评论数和点赞数，以下以 Issue 评论数、更新活跃度及关联 PR 数量衡量热点。

1. **[Issue #6805：图片可能静默失败，随后出现 Provider 502 并在无图状态下重试]**  
   链接：[Issue #6805](https://github.com/HKUDS/nanobot/issues/6805)  
   - 5 条评论，为今日评论最多的 Issue。
   - 用户在发送约 4 MB、4032×3024 的 iPhone JPEG 时遇到图片上传成功但模型侧不可见的问题。
   - 核心诉求是提供明确的失败反馈，避免图片静默丢失后继续执行错误推理。

2. **[Issue #6833：内联图片处理缺少开关、格式选择和缓存]**  
   链接：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)  
   - 3 条评论，被标记为 P1 enhancement。
   - 多轮及 Agent 场景会重复处理相同图片，造成明显本地 CPU 瓶颈。
   - 今日已有 [#6898](https://github.com/HKUDS/nanobot/pull/6898) 落地部分图片编码复用，但完整配置和缓存能力仍待开发。

3. **[Issue #6849：Bedrock 未发送 cachePoint]**  
   链接：[Issue #6849](https://github.com/HKUDS/nanobot/issues/6849)  
   - 3 条评论。
   - 社区希望 Bedrock 与 Anthropic Direct、OpenRouter 在 Prompt Caching 能力上对齐。
   - 已由 [#6904](https://github.com/HKUDS/nanobot/pull/6904) 关闭，需求响应速度较高。

4. **[Issue #6912：Bedrock 上 Claude Opus 4.8 / Claude 5 请求失败]**  
   链接：[Issue #6912](https://github.com/HKUDS/nanobot/issues/6912)  
   - 新建后当日即关闭，并有实测补丁进入 [#6913](https://github.com/HKUDS/nanobot/pull/6913)。
   - 这是今日从故障报告到修复落地最快的闭环之一。

5. **[Issue #6925：本地 GPU 检测与使用]**  
   链接：[Issue #6925](https://github.com/HKUDS/nanobot/issues/6925)  
   - 当日新建，暂无评论。
   - 用户希望了解本地 GPU 状态，并在支持的本地模型工作负载中利用 GPU。
   - 目前尚无对应 PR，属于早期路线信号。

---

## 5. Bug 与稳定性

### 严重

1. **Bedrock 对 Claude 新模型的通用请求失败**
   - 现象：Claude Opus 4.8 和报告中的 Claude 5 模型因 `temperature` 参数被拒绝；Opus 4.7 的 `reasoningEffort` 处理也存在兼容问题。
   - 影响：使用 Bedrock 的 Claude 新模型用户可能无法完成基本聊天请求。
   - **修复状态：已有修复，PR #6913 已关闭；关联 Issue #6912 已关闭。**
   - 链接：[Issue #6912](https://github.com/HKUDS/nanobot/issues/6912) ｜ [PR #6913](https://github.com/HKUDS/nanobot/pull/6913)

### 高

2. **会话压缩失败可能覆盖或错误提交历史**
   - 现象：压缩失败时，系统仍可能报告成功，并把会话片段提交到原位。
   - 影响：存在历史数据不完整或会话状态损坏风险。
   - **修复状态：已有 P1 PR #6926，但尚待合并。**
   - 链接：[PR #6926](https://github.com/HKUDS/nanobot/pull/6926)

3. **图片上传后静默丢失并触发无图重试**
   - 现象：大尺寸图片附件上传成功，但模型请求可能出现 Provider 502，随后进入不含图片的静默重试。
   - 影响：视觉任务可能得到错误答案，且用户难以判断失败发生在哪个环节。
   - **修复状态：Issue #6805 仍开放；尚未看到直接关闭该问题的 PR。**
   - 链接：[Issue #6805](https://github.com/HKUDS/nanobot/issues/6805)

4. **Gemini OpenAI 兼容端点的工具调用异常**
   - 现象：流式并行 `tool_calls` 在缺少 `index` 时被合并到槽位 0；压缩后若历史以工具调用开头，还可能出现 HTTP 400。
   - 影响：依赖严格 OpenAI 兼容接口的 Gemini 工具型 Agent 可能中断或产生错误调用。
   - **修复状态：Issue #6825 已关闭，表明相关修复已处理或完成决策。**
   - 链接：[Issue #6825](https://github.com/HKUDS/nanobot/issues/6825)

### 中

5. **渠道状态中的 Feishu 与 WebSocket Enabled 状态错误**
   - 影响：运维人员无法可靠判断 Feishu 实例和默认 WebSocket 是否真正启用。
   - **修复状态：Issue #6886 已关闭。**
   - 链接：[Issue #6886](https://github.com/HKUDS/nanobot/issues/6886)

6. **Shell、插件 MCP 与 SSRF 防护边界表述不清**
   - 影响：用户可能把尽力而为的路径检查和私网 URL 拦截误认为完整沙箱安全保证。
   - **修复状态：已由文档 PR #6881 关闭；本次以文档澄清为主。**
   - 链接：[Issue #6830](https://github.com/HKUDS/nanobot/issues/6830) ｜ [PR #6881](https://github.com/HKUDS/nanobot/pull/6881)

7. **Telegram 消息 ID 类型不一致导致重启后任务标题异常**
   - **修复状态：已由 PR #6882 关闭。**
   - 链接：[Issue #6879](https://github.com/HKUDS/nanobot/issues/6879) ｜ [PR #6882](https://github.com/HKUDS/nanobot/pull/6882)

8. **macOS 标题栏按钮无响应**
   - 影响主要集中在桌面 WebUI，属于交互回归。
   - **修复状态：已有 PR #6921，尚待合并。**
   - 链接：[PR #6921](https://github.com/HKUDS/nanobot/pull/6921)

9. **WebUI fork 的空闲压缩通知路由错误**
   - **修复状态：已由 PR #6883 关闭。**
   - 链接：[PR #6883](https://github.com/HKUDS/nanobot/pull/6883)

---

## 6. 功能请求与路线图信号

### 较可能进入近期版本

1. **图片处理配置与缓存**
   - 用户诉求包括处理开关、输出格式选择、缩放策略、质量参数和跨工具轮次缓存。
   - 今日 [#6898](https://github.com/HKUDS/nanobot/pull/6898) 已完成底层编码复用，说明该方向获得维护者投入；[#6833](https://github.com/HKUDS/nanobot/issues/6833) 很可能继续演进为完整图片处理选项。
   - **判断：近期高概率继续推进。**

2. **Bedrock Prompt Cache 与新 Claude 模型兼容**
   - [#6904](https://github.com/HKUDS/nanobot/pull/6904) 和 [#6913](https://github.com/HKUDS/nanobot/pull/6913) 已分别落地缓存和参数兼容，说明 Provider 能力对齐是当前明确工程重点。
   - **判断：核心诉求已覆盖，后续可能继续扩展其他 Claude 模型和缓存边界。**

3. **WebUI 话题标题与当前任务同步**
   - [#6922](https://github.com/HKUDS/nanobot/pull/6922) 已实现标题自动更新和手动重命名，属于智能体可用性的核心体验。
   - **判断：若通过评审，较可能进入后续 WebUI 迭代。**

4. **Liquid Glass 视觉系统**
   - [#6927](https://github.com/HKUDS/nanobot/pull/6927) 已形成较完整的跨浏览器实现。
   - **判断：可能进入下一轮 WebUI 视觉更新，但仍需关注浏览器差异、性能与可访问性。**

### 尚处早期、需路线确认

5. **本地 GPU 检测与使用**
   - [#6925](https://github.com/HKUDS/nanobot/issues/6925) 希望同时实现硬件发现、状态展示和本地工作负载加速。
   - 目前没有关联 PR，且“检测”与“实际接入推理后端”范围差异较大。
   - **判断：短期可能先落地只读检测或 `/status` 展示，完整 GPU 加速需等待架构决策。**

6. **跨 Provider 的内联图片统一处理**
   - 当前已有局部缓存优化，但不同 Provider 的图片格式、大小和缩放限制仍可能不一致。
   - **判断：适合纳入 Provider 统一能力建设。**

---

## 7. 用户反馈摘要

### 主要痛点与使用场景

- **高分辨率真实照片是视觉能力的实际边界场景。** 用户直接使用 iPhone 原图（约 4 MB），而非合成的小图；上传成功不等于模型可处理，用户最关心的是应明确报错，而不是静默重试。  
  链接：[Issue #6805](https://github.com/HKUDS/nanobot/issues/6805)

- **Agent 多轮工具调用会重复消耗本地图片处理资源。** 用户将内联图片视为长期对话的一部分，而不仅是单次附件，因此希望配置处理策略并复用结果。  
  链接：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)

- **用户在多 Provider 间切换时期待能力一致。** Anthropic Direct 和 OpenRouter 已支持 Prompt Cache，而 Bedrock 曾长期缺失；缓存差异直接影响费用和长会话体验。  
  链接：[Issue #6849](https://github.com/HKUDS/nanobot/issues/6849)

- **新 Claude 模型与 Bedrock 的兼容问题会直接阻断基本使用。** 此次问题由用户在测试缓存能力时发现，说明兼容性问题往往在真实模型调用中快速暴露。  
  链接：[Issue #6912](https://github.com/HKUDS/nanobot/issues/6912)

- **安全提示需要准确表达边界。** 社区关注 Shell、插件、MCP Server 和 SSRF 检查究竟覆盖什么，担心“拒绝提示”被误读为绝对安全保证。  
  链接：[Issue #6830](https://github.com/HKUDS/nanobot/issues/6830)

- **WebUI 的反馈效率和跨端一致性持续受到关注。** 移动端布局、桌面标题栏按钮、输入框内边距、加载闪动和会话标题都出现了具体改进反馈，表明 WebUI 已进入高频打磨阶段。  
  链接：[PR #6920](https://github.com/HKUDS/nanobot/pull/6920) ｜ [PR #6921](https://github.com/HKUDS/nanobot/pull/6921) ｜ [PR #6922](https://github.com/HKUDS/nanobot/pull/6922)

### 满意与积极信号

- 今日 Issue 的整体评论量不高，最高仅 5 条，且没有异常高互动或大量负反馈，说明讨论总体聚焦、理性。
- Bedrock Prompt Cache 和新模型参数问题都快速进入修复阶段，体现出维护者对 Provider 成本与可用性问题响应积极。
- 多个 WebUI 小问题采用独立 PR 修复，说明项目对细节回归的接受度较高。

---

## 8. 待处理积压

1. **[Issue #6805：高分辨率图片静默失败，仍开放且已有 5 条评论。**  
   该问题直接影响视觉任务正确性，且 Issue 自 2026-11-25 创建以来持续更新，应尽快确认根因、错误传播机制以及是否已有部分修复。  
   链接：[Issue #6805](https://github.com/HKUDS/nanobot/issues/6805)

2. **[Issue #6833：P1 图片处理配置与缓存需求。**  
   虽已有 [#6898](https://github.com/HKUDS/nanobot/pull/6898) 部分落地，但开关、格式选择、缓存策略和跨 Provider 行为仍未完整解决。  
   链接：[Issue #6833](https://github.com/HKUDS/nanobot/issues/6833)

3. **[PR #6926：压缩失败时保护会话历史。**  
   涉及数据完整性，建议优先审查并尽快合并或拆分测试。  
   链接：[PR #6926](https://github.com/HKUDS/nanobot/pull/6926)

4. **[PR #6922：话题标题跟随当前任务。**  
   涉及后台请求、任务切换和手动重命名的一致性，需要继续确认竞态处理。  
   链接：[PR #6922](https://github.com/HKUDS/nanobot/pull/6922)

5. **[PR #6921：macOS 标题栏操作可用性。**  
   已出现明确回归，合并优先级应高于纯视觉改造。  
   链接：[PR #6921](https://github.com/HKUDS/nanobot/pull/6921)

6. **[PR #6927：Liquid Glass 视觉改造。**  
   变更面覆盖多个 WebUI 表面，需关注跨浏览器渲染、动画性能、无障碍和 reduced-motion 兼容性。  
   链接：[PR #6927](https://github.com/HKUDS/nanobot/pull/6927)

7. **[Issue #6925：本地 GPU 检测与使用。**  
   目前无评论、无关联 PR。建议维护者明确拆分需求：先支持 GPU 发现与状态展示，再讨论本地模型后端和加速调度。  
   链接：[Issue #6925](https://github.com/HKUDS/nanobot/issues/6925)

**维护建议：**优先处理会话数据完整性、图片静默失败和 macOS 交互回归；随后完成图片处理配置与缓存的设计收敛。Liquid Glass 和 GPU 能力可继续作为体验增强与中期路线，不必挤占当前稳定性修复的评审资源。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**日期：2026-12-03**  
**统计范围：过去 24 小时**  
**项目：** [sipeed/picoclaw](https://github.com/sipeed/picoclaw)

## 1. 今日速览

过去 24 小时项目共更新 **1 个 Issue、7 个 PR**，其中 **1 个 PR 仍待合并，6 个 PR 已关闭**，整体活动度中等偏高。  
今日主要进展集中在 **QQ 通道附件能力扩展、WebSocket 鉴权修复、DuckDuckGo 搜索结果解析修复**，以及一批历史修复 PR 的合并或关闭。  
社区新增了将 **AI/ML API 接入为具名 OpenAI-compatible provider** 的功能请求，反映出用户希望获得更丰富、可配置的模型供应商选择。  
当前没有新版本发布，变更主要仍处于 Issue/PR 阶段；部分 PR 创建时间较早但今日集中关闭，显示维护者正在清理和整合历史贡献。  
项目健康度评估：**中等偏好**。修复和功能开发保持活跃，但当前数据中仍有较多长期未合并、近期集中关闭的 PR，需关注后续合并质量与 backlog 消化情况。

---

## 3. 项目进展

### 3.1 QQ 通道支持更多附件类型

- **PR：** [#1349 feat(qq): support parsing and replying to more attachment types](https://github.com/sipeed/picoclaw/pull/1349)
- **状态：** 已关闭
- **作者：** @aishannon
- **主要能力：**
  - 支持解析 QQ Channel 的 emoji 结构；
  - 支持接收语音、图片、视频和文件；
  - 支持回复本地语音、图片、视频和文件，并先上传再发送；
  - 优先使用 Markdown 消息回复，失败时回退到其他发送方式。

**影响：**  
这将提升 PicoClaw 在 QQ 这一多模态交互渠道中的实用性，使其更接近“接收—理解—回复附件”的完整工作流。

### 3.2 修复 WebSocket 鉴权并统一 Header 大小写

- **PR：** [#2363 Fix WebSocket authentication and standardize header casing](https://github.com/sipeed/picoclaw/pull/2363)
- **状态：** 已关闭
- **关联 Issue：** [#2354](https://github.com/sipeed/picoclaw/issues/2354)
- **主要变更：**
  - 修复 WebSocket authentication 问题；
  - 统一请求头名称大小写；
  - 降低不同客户端或服务端对 Header 规范处理不一致导致的连接失败风险。

**影响：**  
该修复直接关系 WebSocket 通道的可用性和兼容性，属于通道层稳定性改进。

### 3.3 修复 DuckDuckGo 搜索结果与摘要错位

- **PR：** [#3483 fix(web): keep DuckDuckGo snippets with their results](https://github.com/sipeed/picoclaw/pull/3483)
- **状态：** **开放，待合并**
- **作者：** @yogev-nimble
- **问题背景：**  
  PicoClaw 原实现将 DuckDuckGo 的链接和摘要分别收集到两个列表。当第一条结果没有摘要、第二条结果有摘要时，第二条摘要可能被错误地显示在第一条 URL 下。

**影响：**  
该 PR 可避免搜索结果上下文错配，降低模型读取到错误摘要、产生不相关回答的概率。由于当前仍为开放状态，修复尚未确认进入主线。

### 3.4 集中关闭历史合并型 PR

今日关闭的多个 PR 本身属于“将若干历史 PR 汇总合并”的整合 PR：

- [#1543 merge PR #1520 #1519 #1518 #1515 #1517](https://github.com/sipeed/picoclaw/pull/1543)
  - 涉及 Launcher Dockerfile、配置文档、Cron service、Cron command、Steering spec。
- [#1555 merge PR #1390 #1389 #1383 #1381](https://github.com/sipeed/picoclaw/pull/1555)
- [#1558 merge PR #1344 #1342 #1341 #1331](https://github.com/sipeed/picoclaw/pull/1558)
- [#1559 merge PR #1327 #1319 #1318 #1313](https://github.com/sipeed/picoclaw/pull/1559)

**影响：**  
这些 PR 主要用于汇总和整合历史修复或功能分支。关闭它们有助于减少重复分支与长期堆积，但仅凭“已关闭”状态无法判断其中每项变更是否已通过其他途径进入主分支。后续应结合提交记录确认最终合入内容。

---

## 4. 社区热点

### 4.1 新增具名 OpenAI-compatible provider：AI/ML API

- **Issue：** [#3484 [Feature] Add AI/ML API as a named OpenAI-compatible provider](https://github.com/sipeed/picoclaw/issues/3484)
- **作者：** @Lookoff-AIMLAPI
- **状态：** 开放
- **创建/更新时间：** 2026-12-02
- **评论数：** 0
- **点赞数：** 0

**诉求分析：**  
AI/ML API 团队希望 PicoClaw 用户能够：

- 使用 AI/ML API Key 配置聊天模型；
- 在 Web UI 中将其作为独立、具名的 OpenAI-compatible provider 选择；
- 通过统一接口访问其聚合的 10,000+ 模型与 MCP 工具。

**社区信号：**  
这是今日唯一新增 Issue，也是最明确的新功能方向。虽然当前没有评论或点赞，但从请求内容看，它直接针对多模型聚合、供应商切换和 Web UI 配置体验，代表了“减少逐家适配、保持 OpenAI API 兼容”的集成诉求。

### 4.2 DuckDuckGo 搜索结果解析修复

- **PR：** [#3483 fix(web): keep DuckDuckGo snippets with their results](https://github.com/sipeed/picoclaw/pull/3483)
- **状态：** 开放，待合并
- **作者：** @yogev-nimble

**关注价值：**  
该 PR 是今日唯一仍开放的 PR，直接影响 Web 搜索结果的准确性和模型输入质量。其问题具有明确复现条件，容易影响搜索增强类工作流，因此是近期值得优先审阅和测试的变更。

### 4.3 讨论热度判断

现有数据中，新增 Issue 与所有 PR 均为 **0 评论、0 点赞或未提供互动数据**。因此，今日没有形成高热度讨论事件；热点主要来自**功能方向和实际修复内容**，而不是社区互动规模。

---

## 5. Bug 与稳定性

### 严重程度：高

#### WebSocket 鉴权失败

- **Issue：** [#2354](https://github.com/sipeed/picoclaw/issues/2354)
- **修复 PR：** [#2363](https://github.com/sipeed/picoclaw/pull/2363)
- **状态：** 修复 PR 已关闭
- **问题：**  
  WebSocket authentication 与 Header 大小写处理不一致，可能导致客户端连接鉴权失败。

**严重度依据：**  
鉴权问题可能造成通道完全不可用，而不只是局部功能异常。由于连接建立属于核心交互路径，其影响通常高于一般显示或解析问题。

**处理状态：**  
已有明确 fix PR，且 PR 今日关闭；但是否已经以等价提交进入主分支，需要结合提交历史进一步确认。

### 严重程度：中

#### DuckDuckGo 摘要与 URL 错配

- **PR：** [#3483](https://github.com/sipeed/picoclaw/pull/3483)
- **状态：** 开放，待合并
- **问题：**  
  当部分搜索结果缺少 snippet 时，后续结果摘要可能被错误绑定到前一条链接。

**风险：**
  - 模型可能基于错误摘要生成回答；
  - 搜索引用与原始结果不一致；
  - 缺失摘要场景下的结果可信度下降。

**处理状态：**  
已有针对性 fix PR，目前仍待审阅与合并。

### 严重程度：低至中

#### QQ 附件类型支持扩展

- **PR：** [#1349](https://github.com/sipeed/picoclaw/pull/1349)
- **状态：** 已关闭
- **性质：** 以功能增强为主，但同时涉及消息解析、文件上传和多种媒体回复链路。

**潜在稳定性关注点：**
  - 不同 QQ 消息格式的兼容性；
  - 附件上传失败时的回退行为；
  - Markdown 回复失败后的降级路径；
  - 大文件及多媒体消息的边界情况。

由于该 PR 已关闭，不能仅根据当前状态认定相关功能已稳定进入正式版本。

---

## 6. 功能请求与路线图信号

### AI/ML API 作为具名 OpenAI-compatible provider

- **需求来源：** [#3484](https://github.com/sipeed/picoclaw/issues/3484)
- **目标：**  
  为 AI/ML API 增加独立 provider 配置、API Key 设置及 Web UI 模型选择能力，并保持 OpenAI-compatible 接口调用方式。

**下一版本纳入可能性：中等偏高。**

**判断依据：**
  1. 需求直接建立在 PicoClaw 已有的 OpenAI-compatible provider 架构上；
  2. 实现可预期为配置层、provider 注册层和 Web UI 选择项扩展；
  3. 对用户而言可显著减少模型供应商适配成本；
  4. 当前尚无对应实现 PR，说明仍是早期路线图信号。

**需注意：**
  - AI/ML API 宣传的模型与 MCP 聚合能力不等同于 PicoClaw 已完成端到端适配；
  - 后续若纳入，应重点验证模型列表拉取、流式响应、工具调用、错误映射和兼容性；
  - 建议维护者明确该 provider 是简单兼容接入，还是包含模型发现与专属配置能力。

### QQ 多模态附件双向支持

- **已有实现：** [#1349](https://github.com/sipeed/picoclaw/pull/1349)
- **路线图意义：**  
  QQ 通道正从纯文本交互向语音、图片、视频、文件等多模态助手演进。

**下一版本纳入可能性：中等。**

该功能已有明确 PR 和较完整的实现描述，但当前状态为关闭。是否计划进入下一版本，取决于相关改动是否已通过其他 PR 或 cherry-pick 合入。

### 搜索结果结构化可靠性

- **已有修复：** [#3483](https://github.com/sipeed/picoclaw/pull/3483)
- **路线图意义：**  
  项目正在强化 Web 搜索结果的结构化解析和上下文准确性。

**下一版本纳入可能性：较高。**

修复范围集中、行为清晰、回归风险较低，适合作为小型稳定性修复合入。

---

## 7. 用户反馈摘要

今日 Issue [#3484](https://github.com/sipeed/picoclaw/issues/3484) 尚无评论，因此没有足够材料提取广泛用户反馈。不过，从需求描述中可归纳出以下场景与痛点：

1. **多模型聚合需求**  
   用户希望在 PicoClaw 中直接使用一个提供大量模型和 MCP 工具的统一 API，而不必为每个模型供应商分别维护适配。

2. **配置可发现性不足**  
   API Key 本身不是主要问题；用户更关注能否在 Web UI 中清晰看到、选择并切换具名 provider，而不仅是手工修改底层配置。

3. **兼容现有 OpenAI 调用习惯**  
   请求明确强调 OpenAI-compatible，说明用户希望保留现有调用和迁移成本，避免为新供应商引入完全不同的客户端模式。

4. **缺少即时社区验证**  
   Issue 当前为 0 评论、0 点赞，无法判断其他用户是否已采用 AI/ML API，也无法评估维护者对该集成的接受度。

总体而言，今日反馈主要体现的是**集成广度、配置便利性和跨供应商兼容性**，而不是已有用户对稳定性的集中投诉。

---

## 8. 待处理积压

### 当前开放、需优先处理

1. **DuckDuckGo 摘要错配修复**
   - PR：[#3483](https://github.com/sipeed/picoclaw/pull/3483)
   - 状态：开放
   - 建议：优先审阅、补充“首条无 snippet”“中间结果无 snippet”“请求限制结果数量”等测试用例后合入。

2. **AI/ML API provider 功能请求**
   - Issue：[#3484](https://github.com/sipeed/picoclaw/issues/3484)
   - 状态：开放
   - 建议：维护者明确需求边界，并邀请提交 provider 注册、配置解析、Web UI 选择项和兼容性测试实现。

### 历史长期 PR 积压信号

以下 PR 创建于 2026 年 3 月，并于今日关闭：

- [#1543](https://github.com/sipeed/picoclaw/pull/1543)
- [#1555](https://github.com/sipeed/picoclaw/pull/1555)
- [#1558](https://github.com/sipeed/picoclaw/pull/1558)
- [#1559](https://github.com/sipeed/picoclaw/pull/1559)

这些 PR 存续时间较长，说明仓库曾存在较明显的历史分支整合与合并积压。今日集中关闭有助于降低 backlog，但维护者仍应：

- 核对其中每个子 PR 的最终合入状态；
- 避免只关闭汇总 PR、却遗漏关键修复；
- 对长期未处理的大型功能拆分或标注为 stale；
- 在下一次版本发布前补齐回归测试。

### WebSocket 修复合入核验

- Issue：[#2354](https://github.com/sipeed/picoclaw/issues/2354)
- PR：[#2363](https://github.com/sipeed/picoclaw/pull/2363)

由于 PR 当前显示关闭，建议确认该修复是否已实际进入默认分支，并补充鉴权 Header 大小写兼容测试。

---

## 总结

PicoClaw 今日呈现出**功能扩展与稳定性修复并行、历史贡献集中清理**的状态。QQ 附件能力、WebSocket 鉴权和 DuckDuckGo 结果解析是最值得关注的三个方向；AI/ML API provider 请求则显示社区对 OpenAI-compatible 多模型聚合能力有明确兴趣。当前无新版本发布，项目短期重点应放在确认关闭 PR 的实际合入结果、合并 #3483，并对 #3484 给出实现路线与范围说明。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**日期：2026-12-03**  
**统计窗口：过去 24 小时**  
**仓库：[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)**

---

## 1. 今日速览

- 过去 24 小时项目更新较为集中：共关闭或合并 **8 个 PR**，未新增或更新 Issue，也没有待合并 PR。
- 今日主要进展集中在 **远程控制、DSH 远程连接、云同步入口整合，以及 Windows 连接器控制台窗口修复**。
- 多个 PR 已处于关闭状态，但数据未提供明确的合并时间或合并标记，因此以下统一表述为“关闭/完成合入”，不将其全部认定为正式发布。
- 虽然已有 `Release/2026.12.2` 版本的发布准备 PR，但截至统计时间**没有新 Release 产物**，版本发布状态仍需关注。
- 综合来看，项目当日交付活跃，Issue 响应与社区讨论数据为空，当前健康度可评估为**交付活跃、反馈信号不足、发布闭环待确认**。

---

## 3. 项目进展

### 3.1 Windows 连接器控制台与任务取消修复

[#3274 — fix(desktop): hide Windows connector consoles and restore task cancellation](https://github.com/netease-youdao/LobsterAI/pull/3274)

主要改动包括：

- 隐藏 Windows 连接器在授权或状态检查期间可能短暂弹出的控制台窗口。
- Windows dispatcher 为受支持的连接器包加载控制台抑制辅助逻辑。
- 在命令运行期间转发 `npx` 的输入与输出。
- 打包的 DSH runtime 恢复普通管道相关行为。

**推进价值：**  
该 PR 同时处理了 Windows 端控制台闪窗和任务取消能力，降低连接器调用对用户桌面环境的干扰，并改善自动化流程的可靠性。

---

### 3.2 企业微信、飞书、钉钉连接时反复弹出 CMD 窗口修复

[#3270 — fix(mcp): prevent repeated console windows during connector login on Windows](https://github.com/netease-youdao/LobsterAI/pull/3270)

主要改动包括：

- 在连接器进程树中隐藏 `npx` 和服务商 CLI 启动的控制台窗口。
- 隐藏本地 Git 环境探测产生的窗口。
- 授权期间暂停连接器卡片的后台账号检查。
- 当窗口重新获得焦点时，复用正在执行的检查，避免重复启动 CLI。
- 将 Windows 专用脚本随客户端一起打包。
- 更新与 HTML 远程产物相关的过期 CI 断言，覆盖 `.html` 和 `.htm` 的 5 MiB 限制。

**推进价值：**  
这是对 Windows 授权链路中明显用户干扰问题的集中修复，覆盖连接、授权、状态检查和环境探测多个阶段。PR 摘要注明本地构建及变更文件 ESLint 已通过，但 Windows 实机授权仍待进一步验证。

---

### 3.3 云同步入口与默认策略整合

[#3272 — feat(sync): consolidate cloud sync console and default policy](https://github.com/netease-youdao/LobsterAI/pull/3272)

主要改动包括：

- 将账号云同步、历史数据回填、同步状态及失败诊断统一整合到  
  **Settings → Data & Privacy → CloudSyncSettingsCard**。
- 移除侧边栏菜单、悬浮卡片、Agent 设置和聊天详情页中分散的同步入口。
- 将同步控制与默认策略解耦，提升配置入口的一致性。

**推进价值：**  
云同步功能从多个分散入口收敛为统一管理面板，有利于降低产品认知成本，并减少不同入口之间的策略与状态不一致问题。

---

### 3.4 远程应用与远程连接能力推进

[#3273 — Feat/liuzhq remote app](https://github.com/netease-youdao/LobsterAI/pull/3273)  
[#3271 — Feat/liuzhq remote app](https://github.com/netease-youdao/LobsterAI/pull/3271)  
[#3269 — Feat/dsh remote connect](https://github.com/netease-youdao/LobsterAI/pull/3269)

这组 PR 均标记为 `Feat`，涉及主进程、渲染进程、文档及协作模块，方向集中在：

- 远程应用相关能力开发。
- DSH 远程连接能力建设。
- 桌面端与协作场景下的远程使用支持。

由于 PR 摘要未提供完整技术细节，当前无法确认具体功能边界、用户可见入口和兼容性影响。

**推进价值：**  
项目正在扩展“远程应用—远程连接—远程协作”的能力链条，为后续移动端或跨设备控制场景提供基础。

---

### 3.5 移动端远程控制支持付费媒体确认

[#3268 — feat(remote): support paid media confirmations over mobile remote control](https://github.com/netease-youdao/LobsterAI/pull/3268)

主要改动包括：

- 将可恢复的付费图片和视频生成确认请求发布到移动端远程控制。
- 使用基于修订版本的 question ID：`${requestId}:rev:${revision}`。
- 支持移动端单项批准。
- 支持按轮次批量批准，即“本轮全部继续”。
- 支持取消操作。
- 支持过期报价重新计价。

**推进价值：**  
该 PR 将涉及费用的生成确认纳入远程审批闭环，并增加批量批准、取消和重新计价能力，降低远程使用付费模型时的操作成本与误操作风险。

---

### 3.6 2026.12.2 发布准备

[#3267 — Release/2026.12.2](https://github.com/netease-youdao/LobsterAI/pull/3267)

该 PR 涉及渲染、构建、文档、主进程、协作和 IM 等多个模块，是当日唯一明确带有版本号的发布准备 PR。

**发布判断：**

- 发布准备分支已经关闭。
- 过去 24 小时没有新的 GitHub Release。
- 因缺少 changelog、提交清单和正式 Release 记录，无法确认是否已经发布，也无法判断是否存在破坏性变更。
- 建议在正式 Release 发布前补充版本说明与升级指引。

---

### 3.7 整体推进评估

过去 24 小时关闭的 8 个 PR 大致可分为三组：

| 方向 | PR 数量 | 主要价值 |
|---|---:|---|
| Windows 连接器稳定性与桌面体验 | 2 | 减少 CMD/控制台闪窗，恢复任务取消，改善授权链路 |
| 远程应用、远程连接与移动审批 | 4 | 扩展远程使用场景，补齐付费媒体确认与批处理能力 |
| 云同步整合及发布准备 | 2 | 统一配置入口，推进版本交付闭环 |

项目当日功能与修复并行，交付节奏较快；但部分 PR 缺少有效摘要或验证信息，影响了对变更完成度的准确判断。

---

## 4. 社区热点

由于过去 24 小时：

- Issue 更新为 **0 条**；
- 所有 PR 均未展示评论数据；
- 👍 数量均为 **0**；
- 没有待合并 PR；

因此当日没有形成可量化的社区讨论热点。

以下按功能影响范围列出当日最值得关注的工作项：

1. **Windows 连接器反复弹窗修复**  
   [#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)  
   直接影响企业微信、飞书、钉钉等连接器的授权体验，可能也是近期用户反馈最集中的问题类型。

2. **移动端远程控制中的付费确认流程**  
   [#3268](https://github.com/netease-youdao/LobsterAI/pull/3268)  
   解决了远程使用付费图片、视频生成时无法及时确认或处理多笔请求的问题。

3. **云同步入口整合**  
   [#3272](https://github.com/netease-youdao/LobsterAI/pull/3272)  
   反映同步配置入口分散、功能难以发现的体验问题，说明产品正在从“功能可用”转向“信息架构统一”。

**背后诉求判断：**

- 用户更关注连接器调用不应干扰桌面操作。
- 远程控制需要具备与桌面端等价或更高效的审批能力。
- 设置项应集中、可预测，避免同一功能出现在多个页面。
- 远程功能正在从基础连通性向完整业务闭环发展。

---

## 5. Bug 与稳定性

### 严重级别：中等

#### 1. Windows 连接器授权或状态检查时弹出控制台窗口

- 相关 PR：[#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)
- 状态：**已有修复 PR，PR 已关闭**
- 影响范围：Windows 桌面端、连接器授权与状态检查
- 风险：影响观感与使用连续性；若控制台抢占焦点，还可能干扰前台操作。

#### 2. Windows MCP/连接器登录期间反复出现 CMD 窗口

- 相关 PR：[#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)
- 状态：**已有修复 PR，PR 已关闭**
- 影响范围：企业微信、飞书、钉钉等连接器登录；本地 Git 环境探测
- 风险：重复进程启动可能造成闪窗、焦点抢占及额外资源消耗。
- 验证情况：摘要注明本地构建和变更文件 ESLint 已通过，但 **Windows 实机授权尚待验证**。

### 严重级别：低至中等

#### 3. 任务取消能力回归

- 相关 PR：[#3274](https://github.com/netease-youdao/LobsterAI/pull/3274)
- 状态：**已有修复 PR，PR 已关闭**
- 风险：若此前版本已受影响，可能导致用户无法及时终止正在运行的任务；需确认修复是否进入 `2026.12.2` 发布产物。

### 严重级别：低

#### 4. HTML 远程产物大小断言过期

- 相关 PR：[#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)
- 状态：**CI 断言已更新**
- 风险：属于测试与发布校验问题，不直接影响用户功能，但可能影响自动化发布稳定性。

### 稳定性结论

当日没有新增 Bug Issue，也没有崩溃或回归报告进入 Issue 列表。现有问题主要由 PR 摘要暴露，说明修复主要发生在开发分支内部，尚缺少来自真实用户反馈的闭环证据。

---

## 6. 功能请求与路线图信号

### 明确的新功能信号

#### 1. 移动端远程控制支持付费媒体生成确认

- PR：[#3268](https://github.com/netease-youdao/LobsterAI/pull/3268)
- 信号：远程控制正在补齐付费工作流。
- 下一版本可能性：**较高**，前提是该 PR 确实已进入 `2026.12.2` 发布分支。

#### 2. DSH 远程连接

- PR：[#3269](https://github.com/netease-youdao/LobsterAI/pull/3269)
- 信号：项目继续扩展设备或服务远程连接能力。
- 下一版本可能性：**中等**，摘要和发布说明不足，需等待版本 tag 或 changelog 确认。

#### 3. 远程应用能力

- PR：[#3273](https://github.com/netease-youdao/LobsterAI/pull/3273)  
  [#3271](https://github.com/netease-youdao/LobsterAI/pull/3271)
- 信号：远程应用可能成为跨端协作的重要方向。
- 下一版本可能性：**中等至较高**，但两个同主题 PR 的职责边界与最终合入内容需要确认。

#### 4. 云同步统一控制台与默认策略

- PR：[#3272](https://github.com/netease-youdao/LobsterAI/pull/3272)
- 信号：云同步将从分散功能升级为统一、可管理的账户级能力。
- 下一版本可能性：**较高**，且该变更属于用户可感知的信息架构调整，建议在 Release Note 中明确入口迁移。

### 路线图判断

近期路线图呈现出较清晰的三个阶段：

1. **先改善连接稳定性：** 修复 Windows 控制台闪窗、重复检查和任务取消。
2. **再打通远程工作流：** 建设远程应用、DSH 远程连接和移动端审批。
3. **同时统一账户配置：** 收敛云同步入口并调整默认策略。

这表明项目当前重点不是单纯增加入口，而是在提升跨设备、远程协作和连接器场景的完整可用性。

---

## 7. 用户反馈摘要

当日没有 Issue 评论或新增 Issue，因而**无法提取真实用户的直接反馈、具体使用场景、满意度或负面评价**。

可以从 PR 内容中归纳出间接反映的痛点：

- Windows 连接器登录时反复弹出 CMD 窗口，干扰正常使用。
- 本地 Git 环境探测也可能产生控制台闪窗。
- 连接器后台账号检查重复执行，可能导致无意义的 CLI 启动和焦点切换。
- 任务取消能力需要恢复，说明长流程任务的中止体验曾是稳定性问题。
- 云同步入口散落在多个页面，用户不易判断统一状态和正确配置位置。
- 远程生成付费图片或视频时，需要移动端及时确认，并支持多请求批量处理、取消及报价刷新。

上述内容属于**开发侧问题感知**，不等同于已验证的用户反馈。

---

## 8. 待处理积压

### 明确待处理项：无

数据中显示：

- 待合并 PR：**0**
- 未关闭 PR：未列出
- 活跃或新增 Issue：**0**

因此没有可确认的长期未响应 Issue 或待合并 PR 积压。

### 仍需维护者确认的事项

1. **Windows 实机授权验证**
   - PR：[#3270](https://github.com/netease-youdao/LobsterAI/pull/3270)
   - 摘要明确指出 Windows 实机授权尚待验证。
   - 建议补充企业微信、飞书、钉钉三种连接器的实机测试结果。

2. **2026.12.2 正式发布闭环**
   - 发布准备 PR：[#3267](https://github.com/netease-youdao/LobsterAI/pull/3267)
   - 当前没有对应 GitHub Release。
   - 建议确认版本是否因故延期，或是否将在后续窗口发布。

3. **远程应用 PR 的合入关系**
   - PR：[#3273](https://github.com/netease-youdao/LobsterAI/pull/3273)
   - PR：[#3271](https://github.com/netease-youdao/LobsterAI/pull/3271)
   - 两者标题和领域高度相似，应明确是否存在拆分、替代或重复，避免后续维护歧义。

4. **用户反馈采集不足**
   - 今日没有 Issue 讨论或用户评论。
   - 对连接器闪窗、云同步入口迁移、远程付费确认等变更，建议在 Release Note 中主动收集升级后反馈。

---

## 今日结论

LobsterAI 在过去 24 小时表现出较高的开发交付活跃度，8 个 PR 全部关闭，主要完成了 Windows 连接器稳定性修复、云同步入口整合，以及远程应用、DSH 远程连接和移动端付费确认能力的推进。当前没有 Issue 积压或待合并 PR，但“2026.12.2”发布准备与实际 Release 之间仍缺少闭环证据。

**项目健康度判断：良好。**  
功能推进明确、稳定性修复及时；主要风险在于部分 PR 摘要与验证信息不足，以及 Windows 实机授权和正式版本发布尚未得到充分确认。建议下一阶段重点关注 `2026.12.2` 的正式发布、连接器实机回归及远程控制链路的用户验证。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**统计日期：2026-12-03**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**  
**项目：** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)

---

## 1. 今日速览

过去 24 小时项目共更新 **16 条 Issues** 和 **36 条 PR**，其中 **13 条 Issue 新开或持续活跃、3 条已关闭，32 条 PR 待合并、4 条已合并或关闭**，开发活动较高。主要议题集中在 **插件热重载与子代理工具继承、连续 MCP 调用导致上下文超限、决策模型 Provider 校验、飞书群聊 @ALL 误触发，以及 Console/Web UI 稳定性与体验优化**。当前有多个直接关联具体 Issue 的修复 PR 已提交，包括飞书 @ALL 过滤、阿里云 Token Plan 决策模型支持、路由泄漏回收和 MCP 协议降级；但仍有 **32 条 PR 等待合并**，合并与发布节奏值得继续关注。

**健康度评估：活跃但积压偏高。**  
今日没有新版本发布，问题修复和产品体验改进并行推进，贡献者参与度较高；不过大量 PR 仍处于开放状态，且部分核心 Bug 尚未看到明确的合并结果。

---

## 3. 项目进展

今日数据中共有 **4 条 PR 已合并或关闭**，但未提供具体合并提交内容。已关闭 PR 中，值得关注的是：

### 已关闭的重要修复

- **修复 ZIP 上传工作区根目录校验漏洞**  
  PR [#7937](https://github.com/agentscope-ai/QwenPaw/pull/7937) 已关闭。此前校验使用字符串前缀判断路径是否位于工作区内，存在将同名相邻目录误判为合法路径的风险；修复方向是改用符合目录边界的路径校验逻辑。该项属于安全与上传边界修复，值得确认修复是否已合入主线以及是否有回归测试覆盖。

### 今日待合并的重要 PR

以下 PR 已提交并获得更新，预计是下一轮合入的重点：

- **回收异常后泄漏的活跃消息路由**  
  PR [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) 处理回复失败、WebSocket 断开或 worker 重启时路由未释放的问题。长时间运行后，频道 worker 可能因活跃路由达到容量上限而停止接收消息，属于影响长期运行稳定性的高优先级修复。

- **支持绑定已有 llama-server，并支持本地模型自动更新**  
  PR [#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) 扩展插件对已运行本地模型服务的接管能力；PR [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 则为 Console 增加本地引擎、GPU 和自动更新控制。两项若合并，将明显增强桌面端本地模型部署与运维体验。

- **完善媒体输出和高长截图处理**  
  PR [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) 修复媒体内容缺失后提示文本未同步移除、高长截图显示异常等问题。

- **MCP 客户端兼容旧版 Streamable HTTP**  
  PR [#8445](https://github.com/agentscope-ai/QwenPaw/pull/8445) 在服务端的 `discover` 请求返回 HTTP 404 与 JSON-RPC `-32601` 时切换到兼容路径，降低 MCP 接入失败率。

- **Provider 被禁用时回退到全局默认模型**  
  PR [#8825](https://github.com/agentscope-ai/QwenPaw/pull/8825) 处理 Agent 运行配置仍绑定已禁用 Provider、导致渠道消息失败的问题，提升模型管理变更后的服务连续性。

- **Console 与移动端交互改进**  
  PR [#9011](https://github.com/agentscope-ai/QwenPaw/pull/9011) 修复 Android 软键盘 Enter 键输入行为；PR [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) 修复 Markdown 表格行异常膨胀和列裁切；PR [#9010](https://github.com/agentscope-ai/QwenPaw/pull/9010) 为只读代码预览增加 Monaco 高亮。

- **企业运营能力完善**  
  PR [#9012](https://github.com/agentscope-ai/QwenPaw/pull/9012) 为 Hub 成员账户增加仅管理员可见的归属、部门或用途备注，适合企业环境中的资产管理。

**整体推进判断：** 今日形成了较完整的修复链路，集中在消息通道可靠性、MCP 兼容性、模型服务治理和 Console 体验。但多数关键 PR 仍处于待合并状态，因此“已提交”尚不等同于“已交付到稳定版本”。

---

## 4. 社区热点

### 讨论最活跃的 Issue

#### 1. 子代理继承父会话执行工具上下文，子代理 `run_code` 失效
- Issue：[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954)
- **8 条评论**，今日更新
- 在 Code Mode 会话中通过 `agent_tools_spawn` 创建子代理时，子代理错误继承父会话的 `_execution_toolkit` ContextVar，导致 `run_code` 抛出 `ToolNotFoundError`。
- **背后诉求：** 用户希望多智能体协作拥有清晰、隔离的工具运行环境，避免父会话状态污染子代理。这直接关系到 Agent 编排的可靠性和可扩展性。

#### 2. 企业版 Platform-Worker 实现与上游整合评审
- Issue：[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
- **4 条评论，1 个赞**
- 企业用户基于 `v2.2.2.post1` 完成了实际部署，希望维护者评审哪些模块适合贡献上游、哪些应保留为独立扩展，以及是否需要通用扩展接口。
- **背后诉求：** 已从“功能使用”进入“生态共建”阶段，反映出企业级扩展、模块边界和上游贡献流程是当前重要需求。

#### 3. Web UI / UX 专项优化
- Issue：[#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817)
- **2 条评论**
- 用户集中反馈界面风格不统一、小屏适配较差、组件重叠、长会话切换无加载反馈，以及记忆向量模型和重排模型配置入口不合理。
- **背后诉求：** 用户期待 QwenPaw 从功能可用进一步迈向可长期使用、可扩展维护的成熟控制台。

### 社区反应最高的 Issue

- **企业版 Platform-Worker 评审**：Issue [#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959) 获得 **1 个赞**，是今日展示条目中唯一明确获得赞的 Issue。
- 其余高评论 Issue 暂无点赞，反映当前社区反馈仍主要依赖文字讨论，Issue 情绪数据尚未形成明显集中。

### 值得关注的 PR

- PR [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027)：修复频道路由泄漏，直接关系长期运行稳定性。
- PR [#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935)、[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)：推进本地模型服务接管、GPU 和自动更新能力。
- PR [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934)：改善媒体与高长截图输出。
- PR [#8501](https://github.com/agentscope-ai/QwenPaw/pull/8501)：默认遮蔽 CLI 环境变量值，避免 API Key 泄漏，安全价值突出。
- PR [#9009](https://github.com/agentscope-ai/QwenPaw/pull/9009)：为中文 Agent 本地化受保护执行契约，增强中文场景下的可理解性和信任边界表达。

---

## 5. Bug 与稳定性

### 高优先级

#### 子代理工具上下文泄漏
- Issue：[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954)
- **影响：** Code Mode 派生子代理后，所有 `run_code` 调用失败。
- **严重度：高**
- **状态：** 仍开放，未见明确关联 fix PR。
- **建议：** 检查 ContextVar 生命周期、工具注册继承规则，并增加“父代理有工具、子代理无工具”的隔离测试。

#### 同一轮连续 MCP 调用导致上下文超限
- Issue：[#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802)
- **影响：** 单条用户请求中连续成功调用约 20 次 MCP 工具后，任务因 `MODEL_CONTEXT_LENGTH_EXCEEDED` 中断。
- **严重度：高**
- **状态：** 仍开放；关联既有 Issue [#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312)，未见明确 fix PR。
- **建议：** 增加工具结果分页、裁剪、摘要或按 token 预算动态淘汰机制。

#### 插件热重载后，本轮剩余工具调用全部失效
- Issue：[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)
- **影响：** 插件 force-install 或 unload → install 后，本轮调用提示插件 generation 已失效，只能下一轮恢复。
- **严重度：高**
- **状态：** 仍开放，未见明确 fix PR。
- **建议：** 在当前轮次中固定插件快照，或在 generation 变化后重新绑定工具实例并重试一次。

#### 长期运行后频道停止接收消息
- 对应 Issue 背景由 PR [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027) 修复
- **影响：** 异常回复后 ACTIVE 路由未释放，逐步耗尽容量。
- **严重度：高**
- **状态：** **已有明确 fix PR，待合并。**

### 中优先级

#### 决策模型 UI 可配置范围与运行时白名单不一致
- Issue：[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)
- **影响：** UI 可保存任意 Provider，但运行时仅接受 `{typesafe, qwenpaw-local}`；其他模型会静默降级为 fail-closed 审批。
- **严重度：中高**
- **状态：** **已有 fix PR [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)，支持阿里云 Token Plan，待合并。**
- **风险点：** 还应避免静默降级，并向用户明确展示不支持的 Provider 或能力。

#### 飞书群聊 @ALL 误触发机器人
- Issue：[#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945)
- **影响：** 群内全体通知也触发 Agent，造成无效响应和资源消耗。
- **严重度：中**
- **状态：** **已有 fix PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)，默认忽略 @all 并恢复配置重载，待合并。**

#### 路由到已禁用 Provider 后 Agent 无法继续处理消息
- PR：[#8825](https://github.com/agentscope-ai/QwenPaw/pull/8825)
- **影响：** Models 页面禁用 Provider 后，Agent 的固定模型配置仍指向该 Provider，渠道请求失败。
- **严重度：中**
- **状态：** **已有 fix PR，待合并。**

#### MCP 客户端无法连接仅支持旧版协议的服务器
- PR：[#8445](https://github.com/agentscope-ai/QwenPaw/pull/8445)
- **影响：** 服务端对 `discover` 返回 404/`-32601` 时，客户端未尝试兼容路径。
- **严重度：中**
- **状态：** **已有 fix PR，待合并。**

#### 旧版聊天时间戳导致会话查找和补全异常
- Issue：[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)
- **影响：** 无时区 `updated_at` 与带时区记录混用时发生 naive/aware 时间比较异常。
- **严重度：中**
- **状态：** 仍开放，未见明确 fix PR。
- **建议：** 迁移旧数据时统一规范化为 UTC，并兼容多种历史格式。

#### Git 排除规则无法处理含模式字符的项目名
- Issue：[#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025)
- **影响：** `[lang]`、`#docs`、`!notes` 等目录名会导致生成的排除规则无法命中。
- **严重度：中低**
- **状态：** 仍开放，未见明确 fix PR。
- **建议：** 对路径和排除模式分别进行正确转义。

### 低优先级 / 局部 UI 与边界问题

- **会话区元素重合**  
  Issue [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017) 与 [#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) 已关闭，属于重复反馈。已有 Console 表格与交互相关 PR [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023)，但未明确指向该重合问题。

- **长文本或表格在右侧被遮挡**  
  Issue [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) 已关闭，属于 Web UI 溢出与布局问题。

- **1979 年前时间戳导致备份 ZIP 创建失败**  
  Issue [#9026](https://github.com/agentscope-ai/QwenPaw/issues/9026) 仍开放。ZIP 格式不支持 1980 年前时间戳，应在写入时钳制时间；当前失败流程还会删除临时归档。

- **Browser SDK 显式 `timeout=0` 被替换为 30 秒**  
  Issue [#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015) 仍开放。应区分“未提供超时”和“显式禁用超时”，避免使用会吞掉零值的 `or` 表达式。

---

## 6. 功能请求与路线图信号

### 已出现明确实现 PR，较高概率进入下一版本

1. **飞书 @ALL / @所有人过滤**
   - 请求：[#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945)
   - 实现：[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)
   - 信号：属于低风险、用户诉求明确的渠道行为修复，合并优先级较高。

2. **阿里云 Token Plan 作为决策模型**
   - Bug：[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)
   - 实现：[#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)
   - 信号：体现国产模型 Provider 接入正在持续扩展，同时需要统一 UI、配置校验和运行时能力声明。

3. **接入国产决策模型 ZLeaP**
   - 请求：[#9019](https://github.com/agentscope-ai/QwenPaw/issues/9019)
   - 信号：与阿里云 Token Plan 适配处于同一路线；可考虑建设通用“决策模型 Provider 能力接口”，避免每次新增 Provider 都扩展硬编码白名单。

4. **WebRouter 作为第四个 `web_search` Provider**
   - 请求：[#8947](https://github.com/agentscope-ai/QwenPaw/issues/8947)
   - 信号：搜索能力正向统一适配层发展。需明确 Provider 接口契约、鉴权、结果格式及故障降级策略。

5. **Console 本地引擎、GPU 和自动更新控制**
   - PR：[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)
   - 配套：[#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935)
   - 信号：本地模型部署正从插件内部脚本升级为桌面控制台的一等功能。

6. **中文 Agent 的受保护执行契约本地化**
   - PR：[#9009](https://github.com/agentscope-ai/QwenPaw/pull/9009)
   - 信号：中文市场适配已从 UI 文案深入运行时安全提示和审批机制。

### 仍处于需求讨论阶段

- **Web UI / UX 专项改造**：[#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817)  
  诉求覆盖视觉规范、响应式布局、加载反馈、模型配置集中化及长会话性能。建议拆分为主题化路线，而非单一大 PR。

- **通用扩展接口及企业模块上游化**：[#8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)  
  可能形成企业版扩展点、Provider 插件化和配置元数据接口，但落地取决于维护者对核心边界的设计。

---

## 7. 用户反馈摘要

### 真实使用场景

- 用户会在 **Code Mode 中派生多个子代理**执行任务，因此子代理必须拥有独立、可预测的工具上下文。
- 企业用户已将 QwenPaw 部署于实际项目，并基于其构建 Platform-Worker，表明项目已进入生产应用和二次开发阶段。
- 飞书、钉钉等 IM 中，机器人需要区分个人提及与群发通知，以避免对 @ALL 广播作出无意义响应。
- 用户会连续调用 MCP 工具并处理较大结果集，暴露出 Agent 上下文预算管理和工具结果治理不足。
- 桌面端用户依赖本地模型、GPU、自动更新、代码预览和移动端软键盘等完整体验。

### 主要痛点

1. **扩展机制的隔离性与稳定性不足**：子代理继承错误、插件热重载使当前轮工具失效。
2. **长任务容易耗尽上下文**：连续 MCP 返回会触发上下文超限。
3. **配置界面与实际能力不一致**：决策模型 UI 接受任意 Provider，运行时却硬编码限制。
4. **Web UI 成熟度不足**：风格不统一、布局遮挡、小屏适配差、长会话切换缺少反馈。
5. **企业扩展缺少明确上游边界**：用户希望知道哪些模块可长期维护、哪些应由社区或企业分支承载。

### 满意与积极信号

- 新增功能覆盖本地模型、代码高亮、每小时记忆计划、Hub 管理备注、中文安全契约等，方向较贴合桌面化、企业化和本地部署趋势。
- 新贡献者 PR 覆盖飞书、Console、浏览器、媒体和 Provider 适配，显示社区参与面扩大。
- 部分 Issue 在当天获得关闭，说明 UI 类问题存在快速响应与修正能力。

---

## 8. 待处理积压

### 长期开放且仍受关注的重要 Issue

- **[#7945](https://github.com/agentscope-ai/QwenPaw/issues/7945) 增加 @所有人 / @ALL 过滤**  
  自 2026-09-23 开放，跨月未解决；目前已有 PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)，建议尽快完成评审和合并。

- **[#8817](https://github.com/agentscope-ai/QwenPaw/issues/8817) Web UI / UX 专项优化**  
  自 2026-11-19 开放，涉及范围广、反馈负面评价较强。应建立分阶段路线，优先处理长会话切换、移动端布局、文本溢出和模型配置入口。

- **[#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802) 连续 MCP 调用导致上下文超限**  
  自 2026-11-18 开放，且与 [#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312) 相关。属于影响复杂任务执行的核心稳定性问题，应尽快给出统一修复方案。

- **[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) 子代理继承父执行工具上下文**  
  自 2026-11-27 开放，讨论最多，但尚无明确修复 PR。应指定负责人并确认是否纳入近期版本。

- **[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) 插件热重载破坏当前轮工具调用**  
  自 2026-12-01 开放，尚无明确修复 PR；与插件生态和动态扩展能力直接相关。

### 长期待合并的重要 PR

- **[#8445](https://github.com/agentscope-ai/QwenPaw/pull/8445)**：自 2026-10-27 开放，MCP 旧协议兼容，等待评审时间较长。
- **[#8501](https://github.com/agentscope-ai/QwenPaw/pull/8501)**：自 2026-10-29 开放，涉及环境变量明文泄漏，属于安全改进，建议优先处理。
- **[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)**：自 2026-12-09 前持续开放，实际自 2025-12-09 起因持续更新；当前数据展示创建于 2025-11-09，存在近月等待，且与多个堆叠 PR 相关，合并链路需要协调。
- **[#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934)**、**[#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935)**：均为 XXL 大型 PR，创建时间较长，评审和拆包成本较高。
- **[#9007](https://github.com/agentscope-ai/QwenPaw/pull/9007)**、**[#9008](https://github.com/agentscope-ai/QwenPaw/pull/9008)**、**[#9009](https://github.com/agentscope-ai/QwenPaw/pull/9009)**、**[#9010](https://github.com/agentscope-ai/QwenPaw/pull/9010)**、**[#9011](https://github.com/agentscope-ai/QwenPaw/pull/9011)**、**[#9012](https://github.com/agentscope-ai/QwenPaw/pull/9012)**：同日集中提交，功能相关但可独立合并，建议避免整批积压导致集成冲突。
- **[#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027)**：高稳定性价值但仍待合并，若频道长期运行问题真实存在，应作为近期版本优先项。

---

## 今日结论

QwenPaw 今日呈现出明显的 **“高贡献、低合并、稳定性诉求上升”** 特征。功能方向继续向本地模型、桌面控制台、国产 Provider、企业化治理和中文体验扩展；同时，插件生命周期、子代理隔离、MCP 上下文管理和长期运行路由等底层问题开始成为主要阻碍。

建议维护者优先完成以下闭环：

1. 合并 **PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)**，解决群聊 @ALL 误触发；
2. 合并 **PR [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)**，统一决策模型 Provider 的 UI 与运行时校验；
3. 合并 **PR [#9027](https://github.com/agentscope-ai/QwenPaw/pull/9027)**，修复路由泄漏；
4. 为 **Issue [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954)**、**[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)** 和 [#8802](https://github.com/agentscope-ai/QwenPaw/issues/8802)** 分别建立明确修复 PR；
5. 对 **32 条待合并 PR** 建立分批评审和版本规划，避免大量修复长期停留在开放状态。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：2026-12-03**  
**统计窗口：过去 24 小时**  
**项目：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日速览

过去 24 小时共出现 **50 条 Issue 更新**（新开/活跃 40、关闭 10）和 **50 条 PR 更新**（待合并 36、已合并/关闭 14），并发布稳定补丁版本 **v0.23.6**。社区讨论集中在 Windows 网关启动、安装更新、桌面端重设计回归，以及终端命令审批卡片的密钥遮罩安全性；其中多个桌面端问题已快速关闭并有对应修复，说明重设计上线后的反馈处理较活跃。当前 PR 待合并比例达 **72%**，积压较此前形成明显压力；项目功能推进明显，但稳定性、跨平台兼容和升级流程仍需优先收敛。综合判断，项目健康度为**中等偏活跃**：发布与修复节奏良好，但安全边界、远程后端和桌面体验问题密集。

---

## 2. 版本发布

### [v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)

- **发布日期：** 2026-12-01
- **版本类型：** Patch release
- **主要内容：**
  - 将 v0.23.5 之后合并的约 **586 个 PR** 汇总为稳定发布。
  - 覆盖 GitHub Release、CLI、安装器、Microsoft Store、Docker 和 Hermes Cloud。
  - 完整、经过整理的变更说明计划在 **v0.24.0** 随版本发布。
- **破坏性变更：**
  - 官方说明未声明破坏性变更。
  - 但该版本一次性包含大量 PR，实际兼容性风险仍需结合 v0.24.0 的完整变更日志判断。
- **迁移与注意事项：**
  1. Docker、Microsoft Store、CLI 与 Cloud 部署应尽量统一升级，避免版本漂移。
  2. Windows 用户尤其需要关注网关启动和桌面端问题，升级前建议检查：
     - [Windows 网关身份校验故障 #157356](https://github.com/NousResearch/hermes-agent/issues/157356)
     - [更新期间网关恢复失败 #161841](https://github.com/NousResearch/hermes-agent/issues/161841)
     - [Windows 设置页关闭按钮重叠 #162864](https://github.com/NousResearch/hermes-agent/issues/162864)
  3. 由于 v0.23.6 汇总约 586 个 PR，生产环境宜在升级后验证：网关启动、插件加载、MCP 工具发现、Telegram/Discord 交互和会话压缩。
  4. 插件应检查自身声明的 Hermes 版本范围；例如 Officecraft 更新明确要求 `>=0.23.0,<0.27.0`：
     [plugin-catalog: hermes-officecraft 0.3.0](https://github.com/NousResearch/hermes-agent/pull/162654)。

---

## 3. 项目进展

过去 24 小时有 **14 条 PR 已合并或关闭**，主要推进方向如下：

### 3.1 桌面端与 Web App 体验修复

- **重设计侧边栏运行状态可视化**  
  [#162976](https://github.com/NousResearch/hermes-agent/pull/162976) 已关闭/合并，为正在运行的会话增加旋转指示和动态边框，并处理折叠分组中的活跃任务展示。  
  对应反馈：[等待子代理的会话看起来处于空闲 #163070](https://github.com/NousResearch/hermes-agent/issues/163070)。

- **后台进程栏跨重连同步**  
  [#162988](https://github.com/NousResearch/hermes-agent/pull/162988) 仍待合并，目标是让后台进程状态在重连、重新绑定和工具输出事件后保持一致，避免输入区无法恢复进度提示。

- **Windows/Linux 原生标题栏空间修复**  
  [#163124](https://github.com/NousResearch/hermes-agent/pull/163124) 待合并，为 Portal 桌面壳预留正确标题栏区域，处理原生窗口按钮覆盖内容的问题。

### 3.2 Codex Worker 稳定性

- **Windows TOML 路径转义**  
  [#163137](https://github.com/NousResearch/hermes-agent/pull/163137) 待合并，修复 Kanban writable root 在 Windows 下未正确转义，导致 `codex app-server` 启动即退出的问题。

- **Worker 会话支持 `codex_thread_id`**  
  [#163136](https://github.com/NousResearch/hermes-agent/pull/163136) 待合并，使 Codex app-server worker 能持久化线程绑定，避免首个 turn 直接进入 `managed_worker_failed`。

这两项 PR 显示 Kanban、Codex app-server 与 Windows Worker 的集成仍在快速磨合。

### 3.3 技能与插件治理

- **限制单次技能自动归档数量**  
  [#163130](https://github.com/NousResearch/hermes-agent/pull/163130) 与同类 [#146754](https://github.com/NousResearch/hermes-agent/pull/146754) 已关闭/合并，新增 `curator.max_archives_per_run`，默认单次最多归档 10 项，降低系统时间跳变或批量锚点异常导致技能库被一次清空的风险。

- **插件目录版本推进**
  - Holographic 更新至 0.35.2：[#163133](https://github.com/NousResearch/hermes-agent/pull/163133)
  - Officecraft 更新至 0.3.0，并补充 Hermes 兼容范围：[#162654](https://github.com/NousResearch/hermes-agent/pull/162654)

- **Capabilities 默认页调整**  
  [#163094](https://github.com/NousResearch/hermes-agent/pull/163094) 已关闭/合并，将 Plugins 调整为 `/capabilities` 的首个且默认标签页，同时保留 Skills 和旧 Hub 深链兼容。

### 3.4 工程效率与性能

- **CI Runner 降配**  
  [#163058](https://github.com/NousResearch/hermes-agent/pull/163058) 已关闭/合并，将 4 个大型任务迁移到更小 runner，预计每月节省约 **1,156 美元**，预计总墙钟时间仅增加不足半小时/月。

- **插件中心缓存优化**  
  [#163126](https://github.com/NousResearch/hermes-agent/pull/163126) 待合并，针对 5 秒 TTL 缓存和移动端约 20 秒轮询造成的重复计算，计划保持缓存常热并记忆化 memory-provider 检测。

- **技能报告 provenance 查询优化**  
  [#163123](https://github.com/NousResearch/hermes-agent/pull/163123) 待合并，将来源解析从“每行一次”改为“每份报告一次”，减少重复读取锁文件和 `SKILL.md`。

### 3.5 整体推进判断

项目当天不仅在持续增加功能，也开始系统处理稳定性与治理问题，包括：技能归档限流、后台状态同步、Codex Worker 兼容、插件缓存以及 CI 成本。考虑约 **586 个 PR** 被汇总进 v0.23.6，当前分支迭代速度和集成复杂度都较高，发布后的回归验证将成为下一阶段重点。

---

## 4. 社区热点

### 4.1 Windows 网关启动失败：已关闭

- [#157356 Windows gateway 因 `whoami.exe` 指向 Git coreutils 而触发 `service_identity_unverified`](https://github.com/NousResearch/hermes-agent/issues/157356)
- **评论数：9，👍：1**
- 根因：Windows 上 `whoami.exe` 解析到 Git 自带 coreutils 版本，输出格式不符合服务身份校验逻辑；断电或异常关机后 Gateway 无法重新启动。
- 社区诉求：修复 Windows 服务身份检测，并确保异常关机后的自动恢复能力。

### 4.2 `hermes doctor` 误判源码安装过期：已关闭

- [#131630 doctor 错报活跃源码安装为 “Stale channel record”](https://github.com/NousResearch/hermes-agent/issues/131630)
- **评论数：8**
- 根因：doctor 通过 `install.json` 判断安装归属，但源码安装可能不存在该文件。
- 社区诉求：doctor 应兼容源码安装、升级安装和渠道记录，避免提供错误的清理建议。

### 4.3 插件凭据缺少 Google Workspace 标准路径：开放中

- [#137924 Plugin credentials：Google Workspace token 的受支持接入路径](https://github.com/NousResearch/hermes-agent/issues/137924)
- **评论数：5**
- 核心诉求：插件凭据必须通过 Hermes 声明的 secret scope 获取，不能直接读取 `.env` 或凭据文件；需要明确 Gmail 等 Google Workspace 集成如何接入 token。
- 路线图意义：这是插件安全和凭据治理的接口级问题，预计会影响 OAuth、Workspace、数据库和第三方服务插件的标准接入方式。

### 4.4 Codex app-server 600 秒硬超时：开放中

- [#118486 `codex_app_server` 的 `turn_timeout` 固定为 600 秒且不可配置](https://github.com/NousResearch/hermes-agent/issues/118486)
- **评论数：4**
- 核心诉求：长时间任务应允许用户或部署方调整超时，否则 10 分钟后任务会被强制终止。
- 风险：与正在推进的 Kanban Worker 集成直接相关，可能成为下一版本的重要配置项。

### 4.5 密钥遮罩吞掉命令分隔符：开放中，已有安全修复 PR

- [#162644 Secret masking 会移除紧邻密钥的 `;`、`|`、`&&` 或 `)`](https://github.com/NousResearch/hermes-agent/issues/162644)
- **评论数：4**
- 修复 PR：[#163109 Approval cards 保留遮罩密钥后的命令分隔符](https://github.com/NousResearch/hermes-agent/pull/163109)
- 影响示例：`export DB_PASSWORD=<secret>; rm -rf build` 被展示为近似单条命令，审批人员可能无法识别第二条危险命令。
- 社区诉求：这是高优先级安全问题，遮罩必须只替换秘密值，不能改变命令结构。

### 4.6 远程后端上的文件状态协调实际无效：开放中

- [#56656 跨代理文件状态协调在远程终端后端上是 no-op](https://github.com/NousResearch/hermes-agent/issues/56656)
- **评论数：4，👍：1**
- 根因：`FileStateRegistry` 基于进程内 `os.path` 状态，SSH、Docker 等远程后端不共享相同文件系统视图。
- 社区诉求：多代理并行编辑时必须真正检测冲突，而不是只在本地进程内生效。

### 4.7 TUI 执行期间输入卡顿：开放中

- [#162659 TUI 在 turn 执行期间输入不可用，CPU 达 164%](https://github.com/NousResearch/hermes-agent/issues/162659)
- **评论数：3**
- 现象：工具调用运行时每次按键延迟达到数秒，结束时恢复；同一进程空闲 CPU 约 1%。
- 社区诉求：修复 Ink 重绘与 fast-echo 输入路径之间的冲突，保证运行中仍可交互和中断。

### 4.8 Telegram 交互重启可能丢消息：开放中

- [#163098 in-band SIGUSR1 重启可能在切换点丢失已确认 Telegram 更新](https://github.com/NousResearch/hermes-agent/issues/163098)
- **评论数：2**
- 社区诉求：平滑重启必须具备 update offset、队列和确认状态的可靠持久化/交接，不能以“旧进程已处理完当前回复”为依据假设无丢失。

---

## 5. Bug 与稳定性

### P1｜高严重度

| 问题 | 状态 | Fix PR |
|---|---|---|
| [#157356 Windows Gateway 服务身份校验失败](https://github.com/NousResearch/hermes-agent/issues/157356) | 已关闭 | 数据中未列出对应 PR，建议在 v0.23.6 变更中核实 |

### P2｜中高严重度

| 问题 | 状态 | Fix PR / 备注 |
|---|---|---|
| [#161841 `hermes update` 持有锁时恢复网关，导致环境半交换和 WS 500](https://github.com/NousResearch/hermes-agent/issues/161841) | 开放 | 未见直接对应 PR；[ #163001](https://github.com/NousResearch/hermes-agent/pull/163001) 处理依赖环境激活，但未完全覆盖更新锁时序 |
| [#163098 Telegram SIGUSR1 重启可能丢失已确认消息](https://github.com/NousResearch/hermes-agent/issues/163098) | 开放 | 未见对应 PR |
| [#162659 TUI 执行中输入失效、CPU 高占用](https://github.com/NousResearch/hermes-agent/issues/162659) | 开放 | 未见对应 PR |
| [#56656 远程 SSH/Docker 后端文件冲突检测无效](https://github.com/NousResearch/hermes-agent/issues/56656) | 开放 | 未见对应 PR |
| [#140265 重复 profile reconciliation 删除 MCP 工具但保留 lazy marker](https://github.com/NousResearch/hermes-agent/issues/140265) | 开放 | 未见对应 PR |
| [#156992 压缩摘要行的 `display_order` 与时间戳不一致](https://github.com/NousResearch/hermes-agent/issues/156992) | 开放 | 未见对应 PR |
| [#162864 Windows 设置页关闭 X 与原生窗口按钮重叠](https://github.com/NousResearch/hermes-agent/issues/162864) | 开放 | [#163124](https://github.com/NousResearch/hermes-agent/pull/163124) 可能相关，但摘要主要处理标题栏 band，不完全等同于设置页 X |
| [#162911 Portal 侧边栏丢失分组/排序且每个 Agent 仅显示 3 个会话](https://github.com/NousResearch/hermes-agent/issues/162911) | 开放 | 未见对应 PR |
| [#163026 SSH Gateway Agent 显示 profile id 和生成头像](https://github.com/NousResearch/hermes-agent/issues/163026) | 开放 | 未见对应 PR |
| [#163068 Telegram DM Topics 内联按钮无响应](https://github.com/NousResearch/hermes-agent/issues/163068) | 开放 | 未见对应 PR |
| [#163135 Docker 下 `.env` 读取保护因共享 UID 无法隔离](https://github.com/NousResearch/hermes-agent/issues/163135) | 开放 | 标为 security，但严重度 P3；未见对应 PR |
| [#162644 密钥遮罩破坏 Shell 命令结构](https://github.com/NousResearch/hermes-agent/issues/162644) | 开放 | [#163109](https://github.com/NousResearch/hermes-agent/pull/163109) 待合并 |
| [#163137 Codex Windows TOML 路径导致 app-server 启动失败](https://github.com/NousResearch/hermes-agent/issues/163137) | 开放 | [#163137](https://github.com/NousResearch/hermes-agent/pull/163137) 待合并 |
| [#163136 Worker 不接受 `codex_thread_id`](https://github.com/NousResearch/hermes-agent/issues/163136) | 开放 | [#163136](https://github.com/NousResearch/hermes-agent/pull/163136) 待合并 |

### P3｜中低严重度但值得跟踪

- [#146807 `/stop` 取消异步子代理后，完成通知又唤醒父代理并重启任务](https://github.com/NousResearch/hermes-agent/issues/146807)：取消状态传播不完整。
- [#152996 `skills.create_dir` 创建的技能缺少生命周期负责人](https://github.com/NousResearch/hermes-agent/issues/152996)：共享技能目录持续增长，无法自动整理。
- [#137507 白标部署缺少产品名、User-Agent 和 locale 配置](https://github.com/NousResearch/hermes-agent/issues/137507)：托管部署仍需修改代码或镜像。
- [#162911 Portal 会话检索能力下降](https://github.com/NousResearch/hermes-agent/issues/162911)：多代理用户查找会话成本显著增加。
- [#163129 重设计端不再允许选择 pet avatar](https://github.com/NousResearch/hermes-agent/issues/163129)：功能回退，且不同界面展示不一致。
- [#163134 插件无法读取网关监听地址和解析后的 provider endpoint](https://github.com/NousResearch/hermes-agent/issues/163134)：限制 sidecar 等插件扩展能力。

### 稳定性态势判断

- 当天最值得立即处理的不是单一崩溃，而是三个系统性问题：
  1. **更新与重启竞态**：涉及升级锁、Gateway 恢复、Telegram offset 交接；
  2. **状态模型不一致**：包括会话压缩排序、远程文件状态、profile reconciliation；
  3. **重设计桌面端回归**：大量 P2/P3 UI 报告集中出现。
- 安全方面，[#162644](https://github.com/NousResearch/hermes-agent/issues/162644) 已有直接修复 PR [#163109](https://github.com/NousResearch/hermes-agent/pull/163109)，应优先评审和合并。
- PR 列表中有 **36 条待合并**，且多数展示评论数为 `undefined`，说明当天数据可能以自动创建或低互动 PR 为主，维护者评审吞吐值得关注。

---

## 6. 功能请求与路线图信号

### 6.1 插件凭据和网关 API：平台化信号明显

- [#137924 Google Workspace token 的标准凭据路径](https://github.com/NousResearch/hermes-agent/issues/137924)
- [#163134 暴露网关所属 API listener 与无凭据的 provider endpoint](https://github.com/NousResearch/hermes-agent/issues/163134)
- [#162644 安全审批卡片修复](https://github.com/NousResearch/hermes-agent/issues/162644)
- [#163095 插件可回答内置命令，并处理未知命令](https://github.com/NousResearch/hermes-agent/issues/163095)
- [#163089 `cron_delivery_outcome` 插件钩子](https://github.com/NousResearch/hermes-agent/issues/163089)

这些需求共同指向一个趋势：Hermes 正从“CLI + 工具调用集合”扩展为**可嵌入、可治理的 Agent 平台**。插件将获得更明确的 secret scope、命令路由、网关发现和异步任务结算接口。凭据 API 与生命周期钩子很可能进入下一轮核心接口设计，但正式发布节奏需结合 v0.24.0 路线图确认。

### 6.2 配置化与白标能力

- [#118486 Codex turn timeout 可配置](https://github.com/NousResearch/hermes-agent/issues/118486)
- [#137507 产品名、User-Agent、locale 等白标配置](https://github.com/NousResearch/hermes-agent/issues/137507)

两者都反映用户希望把 Hermes 嵌入更专业的生产环境，而非仅作为个人工具。建议下一版本优先建立统一的配置 schema，而不是继续增加零散硬编码开关。

### 6.3 桌面端能力恢复

- [#162911 恢复分组、排序及更多可见会话](https://github.com/NousResearch/hermes-agent/issues/162911)
- [#163129 恢复 pet avatar 选择](https://github.com/NousResearch/hermes-agent/issues/163129)
- [#163071 Agent 下项目重新支持排序](https://github.com/NousResearch/hermes-agent/issues/163071)
- [#163070 运行中会话显示活跃状态](https://github.com/NousResearch/hermes-agent/issues/163070)

其中排序和运行状态已有 [#162976](https://github.com/NousResearch/hermes-agent/pull/162976) 等修复。其余功能更像 Portal 重设计迁移遗漏，较可能在下一轮 UI 修复中恢复。

### 6.4 技能库生命周期治理

- [#152996 共享技能目录缺少 curator 生命周期管理](https://github.com/NousResearch/hermes-agent/issues/152996)
- [#163130 限制单次自动归档数量](https://github.com/NousResearch/hermes-agent/pull/163130)

[#163130](https://github.com/NousResearch/hermes-agent/pull/163130) 已先加入安全上限，说明 curator 正在增强。共享目录的归属、索引同步和清理策略很可能随后进入路线图。

### 6.5 Cron 结算语义

- [#163089 `cron_delivery_outcome` hook](https://github.com/NousResearch/hermes-agent/issues/163089)
- [#163131 回收被抑制 cron 产生的空会话和 receipt](https://github.com/NousResearch/hermes-agent/pull/163131)

这两项显示 Cron 正在从简单定时触发扩展为可观察、可扩展的异步交付系统。生命周期回收和插件结算钩子可能形成同一阶段工作。

---

## 7. 用户反馈摘要

### 7.1 真实使用场景

- **Windows 桌面端与 Microsoft Store 部署**：用户不仅关心安装成功，更关心断电后 Gateway 能否自动恢复，以及服务身份验证是否适配 Git for Windows 环境。
- **多代理并行开发**：用户依赖 Kanban Worker、Codex app-server 和跨代理文件写入，因此 Worker 线程绑定、远程文件冲突检测不是边缘问题，而是并行开发的核心可靠性。
- **长时间 Agent 任务**：600 秒固定超时限制了复杂编码、研究和自动化任务，用户需要按部署场景配置。
- **Gateway 重启和消息可靠性**：Telegram 用户关心更新不丢失；Discord 用户则发现 relay 转发交互时 select-menu 和 context-menu 数据被丢弃：
  [#130315 修复 Discord relay 丢失交互提交](https://github.com/NousResearch/hermes-agent/pull/130315)。
- **托管与白标部署**：运营方希望直接配置产品名、UA、locale 和 provider endpoint，而非维护带业务修改的镜像。
- **插件生态**：用户需要可审计的凭据入口和清晰的生命周期钩子，尤其涉及 Google Workspace、Cron 和异步 sidecar。

### 7.2 主要满意点

- v0.23.6 汇总约 586 个 PR 并同步覆盖 CLI、Desktop、Docker、Cloud，发布覆盖较完整。
- 重设计桌面端的活跃会话反馈得到快速处理，[#162976](https://github.com/NousResearch/hermes-agent/pull/162976) 已完成对应改进。
- Curator 自动归档已有单次上限保护，降低异常批量删除风险：
  [#163130](https://github.com/NousResearch/hermes-agent/pull/163130)。
- CI 优化带来约每月 1,156 美元的成本下降，且预计只增加少量执行时间：
  [#163058](https://github.com/NousResearch/hermes-agent/pull/163058)。

### 7.3 主要不满意点

- **Windows 兼容仍不稳定**：网关、Codex Worker、桌面标题栏和设置页均有独立故障。
- **桌面重设计存在明显功能回退**：侧边栏、分组排序、头像、pet avatar、运行状态等连续出现反馈。
- **升级流程存在竞态**：Gateway 在更新锁未释放时恢复，可能进入半更新状态并持续 WS 500。
- **审批安全展示可能误导用户**：遮罩密钥时吞掉命令分隔符，使危险命令看起来像单一命令。
- **远程和多 Profile 状态不可靠**：远程文件协调无效、MCP lazy marker 残留、会话压缩排序不一致，反映状态一致性仍需系统治理。

---

## 8. 待处理积压

### 8.1 长期未关闭但仍高价值的重要 Issue

| Issue | 创建时间 | 关注理由 |
|---|---:|---|
| [#56656 远程终端后端跨代理文件状态协调无效](https://github.com/NousResearch/hermes-agent/issues/56656) | 2026-07-01 | 已存续约 5 个月，涉及 SSH/Docker 多代理并发编辑，核心数据安全风险 |
| [#118486 Codex app-server 超时不可配置](https://github.com/NousResearch/hermes-agent/issues/118486) | 2026-09-21 | 长任务硬终止，且与当前 Codex Worker/Kanban 集成直接相关 |
| [#131630 doctor 误判源码安装过期](https://github.com/NousResearch/hermes-agent/issues/131630) | 2026-10-02 | 虽已关闭，但其修复模式可扩展至其他安装检测路径 |
| [#137507 白标配置项](https://github.com/NousResearch/hermes-agent/issues/137507) | 2026-10-13 | 托管部署普遍需要，涉及统一配置架构 |
| [#137924 插件 Google Workspace 凭据路径](https://github.com/NousResearch/hermes-agent/issues/137924) | 2026-10-13 | 插件生态的关键接口阻塞点 |
| [#140265 profile reconciliation 后 MCP 工具丢失](https://github.com/NousResearch/hermes-agent/issues/140265) | 2026-10-17 | 重复发现流程会破坏懒加载工具注册，影响多 Profile 环境 |
| [#146807 `/stop` 后完成通知重启已取消子代理](https://github.com/NousResearch/hermes-agent/issues/146807) | 2026-10-30 | 取消语义错误可能造成任务意外重复执行 |
| [#156992 压缩摘要行排序与时间戳不一致](https://github.com/NousResearch/hermes-agent/issues/156992) | 2026-11-17 | 影响历史会话回放和排序可信度 |
| [#152996 共享技能目录无生命周期管理](https://github.com/NousResearch/hermes-agent/issues/152996) | 2026-11-10 | 长期增长会降低技能发现质量 |

### 8.2 长期开放的重要 PR

- [#130315 修复 Discord relay 丢失交互提交](https://github.com/NousResearch/hermes-agent/pull/130315)  
  创建于 2026-10-01，仍处于开放状态。该 PR 直接影响用户交互数据是否成功到达 Agent，建议明确评审状态、拆分范围或安排合并。

- [#146754 限制 curator 单次自动归档数量](https://github.com/NousResearch/hermes-agent/pull/146754)  
  创建于 2026-10-30，已关闭；同日另有 [#163130](https://github.com/NousResearch/hermes-agent/pull/163130) 推进同一功能。维护者应确认是否存在重复 PR 或是否已完成替代，避免重复劳动。

### 8.3 当天积压压力

- **待合并 PR：36 条，占全部 PR 更新的 72%。**
- 值得关注的高优先级待合并项：
  - [#163109 密钥遮罩命令结构修复](https://github.com/NousResearch/hermes-agent/pull/163109)
  - [#163137 Codex Windows 路径修复](https://github.com/NousResearch/hermes-agent/pull/163137)
  - [#163136 Codex Worker 线程绑定修复](https://github.com/NousResearch/hermes-agent/pull/163136)
  - [#162988 桌面后台进程同步修复](https://github.com/NousResearch/hermes-agent/pull/162988)
  - [#163124 Windows/Linux 标题栏空间修复](https://github.com/NousResearch/hermes-agent/pull/163124)
  - [#163001 网关依赖环境修复](https://github.com/NousResearch/hermes-agent/pull/163001)

### 建议维护者优先顺序

1. **立即合并安全修复**：[#163109](https://github.com/NousResearch/hermes-agent/pull/163109)。
2. **合并 Worker 启动阻断修复**：[#163137](https://github.com/NousResearch/hermes-agent/pull/163137) 与 [#163136](https://github.com/NousResearch/hermes-agent/pull/163136)。
3. **收敛升级/重启竞态**：重点审查 [#161841](https://github.com/NousResearch/hermes-agent/issues/161841) 与 [#163098](https://github.com/NousResearch/hermes-agent/issues/163098)。
4. **完成桌面重设计回归清单**：逐项关闭 [#162911](https://github.com/NousResearch/hermes-agent/issues/162911)、[#163129](https://github.com/NousResearch/hermes-agent/issues/163129)、[#162864](https://github.com/NousResearch/hermes-agent/issues/162864) 等问题。
5. **清理长期 PR 与重复 PR**：优先处理 [#130315](https://github.com/NousResearch/hermes-agent/pull/130315)，并核对 [#146754](https://github.com/NousResearch/hermes-agent/pull/146754) 与 [#163130](https://github.com/NousResearch/hermes-agent/pull/163130)。
6. **补齐远程状态一致性设计**：针对 [#56656](https://github.com/NousResearch/hermes-agent/issues/56656)、[#140265](https://github.com/NousResearch/hermes-agent/issues/140265) 和 [#156992](https://github.com/NousResearch/hermes-agent/issues/156992) 建立统一状态模型。

---

## 今日结论

Hermes Agent 正处于**高迭代、跨端整合、插件平台化**阶段，功能扩展速度较快，且桌面端与工程效率方面已有较快响应。然而，Windows、Codex Worker、Gateway 重启和远程多代理状态暴露了系统性可靠性问题。当前项目健康度评为 **6.5/10**：发布与贡献活跃度较高，修复反馈速度良好；但待合并 PR 比例偏高，且部分问题涉及安全、数据一致性和升级可靠性，应在下个版本前集中收敛。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报

**日期：2026-12-03**  
**统计范围：过去 24 小时**  
**数据源：GitHub Issues / Pull Requests**

---

## 1. 今日速览

- 过去 24 小时共有 **2 条活跃 Issue**、**6 条待合并 PR**，全部 PR 均处于开放状态，尚无合并或关闭记录。
- 当前开发重点集中在 **桌面端 RPC 生命周期、Agent 审批安全、Web3 操作授权、用户 ID 路径安全、构建安全模块默认启用** 等核心可靠性与安全治理方向。
- 社区侧有两个较明确的功能阻塞点：无法连接 **Proton Mail Bridge**，以及图片无法进入 OpenHuman 的记忆/大脑处理链。
- 今日没有新版本发布；项目整体活跃度评估为 **较高但以集中开发和审查为主**，尤其是安全与核心链路的修复较集中，但合并落地情况尚未在数据中体现。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**。

因此暂无对应的：

- 更新内容；
- 破坏性变更；
- 升级或迁移说明。

---

## 3. 项目进展

今日未发现已合并或已关闭的 PR。以下 **6 条待合并 PR** 代表当前主要推进方向：

### 3.1 桌面端核心 RPC 监听器生命周期修复

- **PR：#8788**
- **链接：** https://github.com/tinyhumansai/openhuman/pull/8788
- **方向：** `rust-core`、桌面端 Bug 修复
- **主要内容：**
  - 由桌面 Shell 直接绑定核心 RPC 监听器，并使其在整个应用生命周期内保持有效。
  - `openhuman-rpc` 增加桌面入口，可使用宿主传入的监听器提供服务。
  - 前端发送流程不再依赖“先选端口、释放端口、再由 Core 二次绑定”的不稳定模式。
- **项目意义：**  
  预计可降低桌面端启动竞态、端口冲突、RPC 服务提前退出或前后端连接不稳定等问题，属于影响应用整体稳定性的基础设施改进。

### 3.2 统一 Agent acting call 审批机制

- **PR：#8784**
- **链接：** https://github.com/tinyhumansai/openhuman/pull/8784
- **方向：** Agent、安全审批
- **主要内容：**
  - 对来源要求 `require_approval` 的流程，将所有 acting call 暂停并进入审批。
  - 同时覆盖 hosted gate 和非 hosted middleware 路径。
  - 即使关闭 autonomy 或桌面审批能力，也必须遵守审批要求。
  - 未安装审批闸门时，操作将直接拒绝，而不是放行。
- **项目意义：**  
  这是本批次安全方向中最重要的改动之一，目标是建立“需要审批即不能绕过”的失败关闭机制，降低 Agent 未经授权执行动作的风险。

### 3.3 Web3 Agent 操作限制为桌面聊天并强制审批

- **PR：#8783**
- **链接：** https://github.com/tinyhumansai/openhuman/pull/8783
- **方向：** Web3、Agent 授权、支付安全
- **主要内容：**
  - Agent 发起的 swap、bridge 和 dapp execute 仅允许从桌面聊天轮次发起。
  - 所有相关操作均通过强制审批卡片执行。
  - 操作会写入 `web3` 类型的消费账本记录。
  - 不计入 transfer cap，转账额度与 Web3 操作额度形成区分。
  - 审批卡片展示请求信息。
- **项目意义：**  
  重点不只是限制功能入口，还强化了 Web3 行为可追溯性和审批边界，对高风险、不可逆或涉及资产的 Agent 操作尤其重要。

### 3.4 用户 ID 与认证回调路径安全加固

- **PR：#8787**
- **链接：** https://github.com/tinyhumansai/openhuman/pull/8787
- **方向：** 配置、认证、安全
- **主要内容：**
  - 用于构造用户目录和 active-user marker 的 user ID 必须是单一普通路径段。
  - 无法作为凭据发送的 session token 将被判定为拒绝，而不是返回 header 错误。
  - Web `#/auth` 回调要求携带登录 nonce。
- **项目意义：**  
  预计可降低路径穿越、目录越界及认证回调被滥用等安全风险，属于输入边界和身份验证链路的重要收紧。

### 3.5 CLI/TUI 默认启用安全模块并失败关闭

- **PR：#8786**
- **链接：** https://github.com/tinyhumansai/openhuman/pull/8786
- **方向：** 构建配置、安全模块
- **主要内容：**
  - `openhuman-cli` 和 `openhuman-tui` 的默认 feature 包含 `security-module`。
  - SaaS 启动时，如果 TinySecurity 检查被禁用，将拒绝启动。
  - 在未启用 `security-module` 的构建中启用 enforce mode，会记录警告及 protected-path floor 状态。
  - 相关 feature 默认行为也会同步调整。
- **项目意义：**  
  该 PR 推动安全检查从“可选能力”转向“默认能力”，并明确关键部署场景下的 fail-closed 策略，有助于减少因错误构建配置造成的保护缺失。

### 3.6 dotenv 加载路径显式化

- **PR：#8785**
- **链接：** https://github.com/tinyhumansai/openhuman/pull/8785
- **方向：** 配置、安全、部署
- **主要内容：**
  - `openhuman-core` 仅从 `OPENHUMAN_DOTENV_PATH` 指定的路径加载 dotenv 文件。
  - 删除对当前工作目录下 `./.env` 的隐式读取。
  - CLI、TUI crash reporting、embed、RPC host，以及示例文档和贡献文档同步更新。
- **项目意义：**  
  可降低在错误工作目录运行时意外加载本地密钥或环境配置的风险，同时提升部署行为的确定性。

### 阶段判断

这批改动显示出较清晰的主线：

1. **先解决 Agent、Web3 和审批链路的执行边界；**
2. **再收紧身份、路径、密钥配置等输入和运行边界；**
3. **同时改善桌面 RPC 生命周期等基础稳定性。**

由于 6 条 PR 均未合并，当前应视为“修复方案已提交、等待审查与集成”，不能直接计入已交付能力。

---

## 4. 社区热点

### 4.1 Proton Mail Bridge 无法接入

- **Issue：#6324**
- **链接：** https://github.com/tinyhumansai/openhuman/issues/6324
- **状态：** Open
- **优先级：** P2
- **分诊：** valid
- **来源：** external
- **评论数：** 7
- **点赞数：** 0

**核心诉求：**

使用 Proton Mail Bridge 的用户目前无法将邮箱连接到 OpenHuman。Issue 指出，近期通过 **#4367** 引入的 IMAP/SMTP channel 对 Bridge 不兼容，问题主要位于 vendored 的 `tinychannels` crate，作者表示正在向该 crate 提交修复 PR。

**背后诉求：**

- 补齐隐私邮件服务生态兼容性；
- 降低 Proton 用户的接入门槛；
- 避免 OpenHuman 仅能服务部分 IMAP/SMTP 实现；
- 推动问题在上游依赖中修复，降低本地补丁维护成本。

**关注点：**

该 Issue 自 2026-09-17 创建，已有 7 条评论，是今日评论最多的社区讨论。当前仍未关闭，说明用户侧兼容性问题可能仍在等待上游修复或集成。

### 4.2 图片无法导入记忆/大脑

- **Issue：#7066**
- **链接：** https://github.com/tinyhumansai/openhuman/issues/7066
- **状态：** Open
- **优先级：** P3
- **分诊：** needs-opinion
- **来源：** team
- **评论数：** 5
- **点赞数：** 0

**核心诉求：**

当前向 OpenHuman 的 brain 添加图片会失败。现有 converter chain 支持纯文本、HTML、Markdown，以及近期由 **#7034** 引入的 PDF、Word、PowerPoint 和 Excel，但没有任何 converter 接收 PNG、JPEG、WebP、HEIC。

**背后诉求：**

- 让图片成为可检索、可理解的知识输入；
- 覆盖 PNG、JPEG、WebP、HEIC 等常见格式；
- 依赖图片中的描述和文本提取能力，将视觉内容纳入记忆系统；
- 完善多模态知识摄取链路。

**关注点：**

该需求已获得 5 条评论，但分诊仍为 `needs-opinion`，说明其范围可能涉及 OCR、描述生成、文件转换边界和隐私处理等产品决策。相较 Proton Mail 兼容性，它优先级为 P3，但功能影响面较广。

---

## 5. Bug 与稳定性

### 严重程度：P2

#### Proton Mail Bridge 邮箱连接失败

- **Issue：#6324**
- **链接：** https://github.com/tinyhumansai/openhuman/issues/6324
- **表现：** IMAP/SMTP channel 无法与 Proton Mail Bridge 正常连接。
- **影响范围：** 使用 Proton Mail Bridge 的用户无法将邮箱接入 OpenHuman。
- **已有 fix PR：** **数据中未显示关联 PR 已提交或合并**；Issue 摘要提到作者正在向 vendored `tinychannels` crate 提交 PR，但未提供可核验链接。

### 严重程度：P3

#### 图片导入 brain 失败

- **Issue：#7066**
- **链接：** https://github.com/tinyhumansai/openhuman/issues/7066
- **表现：** converter chain 没有图片转换器，PNG/JPEG/WebP/HEIC 文件无法被摄取。
- **影响范围：** 图片类知识无法进入记忆系统。
- **已有 fix PR：** **无**；当前仍需产品和技术方案确认。

### 稳定性修复方案：待合并

以下问题已有对应 PR，但尚未合并，因此不能视为问题已解决：

| 优先级 | 问题/风险 | 对应 PR | 当前状态 |
|---|---|---|---|
| 高 | Agent acting call 可能绕过审批要求 | [#8784](https://github.com/tinyhumansai/openhuman/pull/8784) | Open，待审查 |
| 高 | Agent Web3 操作入口与审批边界不够严格 | [#8783](https://github.com/tinyhumansai/openhuman/pull/8783) | Open，待审查 |
| 高 | CLI/TUI 可能因未启用安全模块而缺少保护 | [#8786](https://github.com/tinyhumansai/openhuman/pull/8786) | Open，待审查 |
| 中 | user ID 路径边界及认证回调 nonce 校验不足 | [#8787](https://github.com/tinyhumansai/openhuman/pull/8787) | Open，待审查 |
| 中 | 桌面 Shell 与 Core RPC 端口绑定存在生命周期/竞态风险 | [#8788](https://github.com/tinyhumansai/openhuman/pull/8788) | Open，待审查 |
| 中 | 隐式读取当前目录 `.env` 可能造成配置或密钥误加载 | [#8785](https://github.com/tinyhumansai/openhuman/pull/8785) | Open，待审查 |

---

## 6. 功能请求与路线图信号

### 6.1 图像多模态摄取能力

- **需求 Issue：** [#7066](https://github.com/tinyhumansai/openhuman/issues/7066)
- **可能进入下一版本的信号：** **中等**
- **判断依据：**
  - 现有 converter chain 已覆盖文本、HTML、Markdown 和常见办公文档；
  - #7034 扩展文档格式，说明记忆摄取链正在持续扩展；
  - 图片支持是自然延伸；
  - 但 Issue 仍处于 `needs-opinion`，且需确定 OCR、视觉描述、HEIC 支持和隐私策略。

**潜在交付形态：**

- 增加图片 converter；
- 提取图片描述；
- 对可识别文字执行 OCR；
- 输出可写入 brain 的结构化文本；
- 对 HEIC 等格式明确支持或降级策略。

### 6.2 Proton Mail Bridge 兼容性

- **需求 Issue：** [#6324](https://github.com/tinyhumansai/openhuman/issues/6324)
- **可能进入下一版本的信号：** **中高**
- **判断依据：**
  - Issue 已被标记为有效，且优先级为 P2；
  - 评论较多，具有明确外部用户影响；
  - 根因位于 vendored `tinychannels` crate，修复路径相对明确；
  - 作者已表示正在向上游提交 PR。

**潜在交付形态：**

- 修复 Bridge 所需的 IMAP/SMTP 行为；
- 更新 vendored 依赖；
- 增加 Proton Bridge 兼容性测试；
- 在文档中补充 Bridge 配置和启动步骤。

### 6.3 安全治理能力进入核心默认路径

综合以下 PR，可以观察到近期路线图信号：

- [#8784](https://github.com/tinyhumansai/openhuman/pull/8784)
- [#8783](https://github.com/tinyhumansai/openhuman/pull/8783)
- [#8786](https://github.com/tinyhumansai/openhuman/pull/8786)
- [#8787](https://github.com/tinyhumansai/openhuman/pull/8787)

这些改动共同表明项目正在加强：

- Agent 操作审批；
- 高风险 Web3 行为隔离；
- 安全模块默认启用；
- 身份与路径输入校验；
- 缺少安全闸门时拒绝执行。

这比普通功能迭代更像一次**安全边界的统一收紧**。相关 PR 一旦通过测试并合并，可能构成下一版本的重要稳定性与安全更新。

---

## 7. 用户反馈摘要

今日数据仅提供 Issue 摘要与评论数量，未提供完整评论正文，因此以下结论主要基于 Issue 描述和讨论热度归纳。

### 真实用户痛点

1. **隐私邮件服务接入受阻**
   - Proton 用户无法通过 Bridge 使用 OpenHuman 邮箱渠道。
   - 这不是单纯配置问题，而是现有 IMAP/SMTP 实现与特定服务端行为不兼容。
   - 用户需要的是明确兼容、可复现的连接方案，而不仅是通用 IMAP/SMTP 文档。

2. **知识摄取仍偏向文本和办公文档**
   - 图片是常见知识输入，但当前无法进入 brain。
   - 用户期待 OpenHuman 不仅能读取文本，还能从截图、照片和文档图片中提取描述或文字。

3. **社区关注集中在“能否正常使用”而非版本宣传**
   - 今日没有发布活动。
   - 两个 Issue 分别获得 7 条和 5 条评论，说明邮箱连接和多模态摄取是当前更实际的用户诉求。

### 满意度信号

- 今日没有点赞数据，两个热点 Issue 均为 0 赞。
- 公开数据不足以判断整体满意度。
- 从 Issue 被持续更新、且包含明确技术分析来看，外部用户至少愿意提供具体问题和复现背景。
- Proton Mail Bridge 问题被标记为 `valid`，表明其不是低质量或重复反馈，值得优先处理。

---

## 8. 待处理积压

### 8.1 Proton Mail Bridge 兼容性问题已持续较长时间

- **Issue：#6324**
- **链接：** https://github.com/tinyhumansai/openhuman/issues/6324
- **创建时间：** 2026-09-17
- **当前状态：** Open，P2，valid
- **积压风险：**
  - 从创建到本次统计已超过两个半月；
  - 已有 7 条评论；
  - 根因在 vendored crate，修复还涉及依赖上游；
  - 若关联 PR 迟迟未合并，外部用户会继续认为邮箱渠道兼容性不足。

**建议维护者关注：**

- 明确上游 `tinychannels` PR 状态；
- 评估是否可先在 OpenHuman 侧临时修复或补丁；
- 增加 Proton Mail Bridge 的集成测试；
- 在修复落地前提供已知限制和替代配置说明。

### 8.2 图片摄取需求等待方案收敛

- **Issue：#7066**
- **链接：** https://github.com/tinyhumansai/openhuman/issues/7066
- **创建时间：** 2026-10-07
- **当前状态：** Open，P3，needs-opinion
- **积压风险：**
  - 创建至今近两个月；
  - 已有 5 条讨论；
  - 多模态需求涉及模型成本、隐私、格式支持和转换质量，容易因范围不清而长期停留在需求阶段。

**建议维护者关注：**

- 明确最小可行范围：先支持 PNG/JPEG，还是覆盖 WebP/HEIC；
- 明确以 OCR、图片描述还是两者结合为主；
- 确认是否需要本地处理，以满足隐私场景；
- 将设计拆分为 converter、描述提取和 brain 写入三个可独立验收的任务。

### 8.3 六条安全与稳定性 PR 尚未合并

- [#8788](https://github.com/tinyhumansai/openhuman/pull/8788)
- [#8784](https://github.com/tinyhumansai/openhuman/pull/8784)
- [#8787](https://github.com/tinyhumansai/openhuman/pull/8787)
- [#8783](https://github.com/tinyhumansai/openhuman/pull/8783)
- [#8786](https://github.com/tinyhumansai/openhuman/pull/8786)
- [#8785](https://github.com/tinyhumansai/openhuman/pull/8785)

**积压风险：**

- 六条 PR 均由同一作者提交，且都处于待合并状态，可能形成审查资源集中；
- 其中多条涉及认证、审批、Web3 和安全模块，合并顺序可能存在依赖关系；
- 若长期未审查，安全修复可能与后续功能开发产生冲突；
- 当前无 CI、测试结果或审查结论数据，无法判断它们是否已具备合并条件。

**建议维护者关注：**

优先按以下顺序审查：

1. 审批失败关闭与 Web3 强制审批；
2. 安全模块默认启用及 SaaS 启动检查；
3. user ID、认证 nonce 与 dotenv 路径安全；
4. 桌面 RPC 生命周期稳定性。

---

## 总体健康度判断

**健康度：中高，趋势积极，但仍需关注合并效率和长期 Issue 收敛。**

- **积极因素：**
  - 24 小时内有 6 条针对核心链路的 PR，开发活动集中且方向明确；
  - 多个改动直接面向 Agent 权限、Web3 安全、认证边界和运行稳定性；
  - 外部用户反馈包含明确技术细节，问题可操作性较高。
- **风险因素：**
  - 6 条 PR 全部未合并，实际交付量仍为零；
  - 两个热点 Issue 均创建于数周至数月前，尚未收敛；
  - 今日没有版本发布，无法确认修复已向用户交付；
  - 多个 PR 来自同一作者，存在单点审查与集成压力。

**结论：**  
OpenHuman 当前处于一次以“安全边界统一加固 + 核心链路稳定性修复”为主的开发阶段。代码层面的推进较明确，但下一阶段关键在于完成审查、补齐测试、确认 PR 依赖顺序并及时发布版本；否则活跃度尚未有效转化为用户可感知的产品改进。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*