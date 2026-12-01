# OpenClaw 生态日报 2026-12-01

> Issues: 449 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-01 15:20 UTC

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

**日期：2026-12-01**  
**统计窗口：过去 24 小时**  
**项目健康度：偏高活跃、发布密集，但稳定性与维护积压风险显著**

> 数据口径：449 条 Issue 更新（292 条新开/活跃，157 条关闭），500 条 PR 更新（296 条待合并，204 条已合并/关闭），发布 2 个版本。  
> 近期 Issue 中已关闭的条目仍显示近期有评论或状态更新，不代表这些功能问题都在今日首次出现。

---

## 1. 今日速览

OpenClaw 过去 24 小时保持极高开发活跃度，共处理 **949 条 Issue/PR 更新**，并发布 `v2026.12.1-beta.3` 与 `v2026.11.13` 两个版本。PR 数量达到 500 条，覆盖 Gateway、Web UI、移动端、Telegram、Cron、Codex、插件及语音等多个方向，项目迭代速度很快。

从公开状态看，大量 PR 尚处于“等待作者”“需要证明”或“等待维护者审查”，实际进入稳定分支的内容明显少于表面提交量。Issue 侧则集中暴露了 **macOS Gateway 生命周期、Windows 启动、SQLite/WAL 数据完整性、记忆来源信任、定时任务与子代理消息可靠性** 等问题。

综合判断：**项目功能覆盖和社区贡献势头很强，但维护吞吐、跨平台可靠性及用户可恢复性仍落后于功能扩张速度**。当前健康度可评为“活跃但承压”，其中 P0 数据完整性问题和持续存在的升级阻塞值得优先处理。

---

## 2. 版本发布

### [v2026.12.1-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.3)

该版本已公开的亮点集中在 Gateway 恢复、会话隔离和故障恢复路径。

#### 主要更新

- **Gateway 崩溃循环安全模式仍保留 Webhook 投递能力**
  - 修复频道被暂停时 Webhook 一并不可用的问题。
  - 便于系统在频道异常期间继续接收外部触发请求。
  - 对应关联项：[Issue #208355](https://github.com/openclaw/openclaw/issues/208355)。

- **Claude 分支会话隔离**
  - Claude fork 及其压缩上下文保持相互隔离，减少会话状态交叉污染。

- **其他修复**
  - 公开 Release Notes 中还列出了会话与压缩处理相关修复，但当前截断内容不足以可靠列出全部变更。

#### 破坏性变更与迁移注意

- 当前提供的是 **Beta 版本**，不建议生产环境直接跨多个版本升级。
- 使用 Claude、会话压缩、Webhook 或 Gateway 自动恢复的用户，应重点回归：
  - fork 会话之间是否仍保持隔离；
  - 压缩后上下文是否串线；
  - crash-loop safe mode 下 Webhook 是否持续可用；
  - 频道恢复后是否出现重复投递。
- 数据完整性风险仍然存在：近期仍有报告指出运行中的 SQLite WAL sidecar 被替换后可能导致 B-tree 损坏，见 [Issue #207162](https://github.com/openclaw/openclaw/issues/207162)。

### [v2026.11.13](https://github.com/openclaw/openclaw/releases/tag/v2026.11.13)

- 本版本包含 **706 个提交、511 个 PR、54 位贡献者**。
- 官方说明 Release Notes 与 Changelog 内容一致。
- 此次发布体量较大，说明项目近期已进入高频集成阶段。

#### 升级建议

1. 升级前备份 `~/.openclaw/state`，尤其是 SQLite 数据库、WAL/SHM 文件及配置目录。
2. 不要在 Gateway 正在写入状态时直接替换数据库或 WAL sidecar。
3. Windows 用户升级前应确认 Scheduled Task、Gateway 进程和端口状态。
4. 升级后先检查 `openclaw doctor`、Gateway 健康状态和主要消息频道，再恢复关键自动化。

---

## 3. 项目进展

### 3.1 Gateway 恢复与安装可靠性继续加固

- [PR #210037](https://github.com/openclaw/openclaw/pull/210037)：插件热重载时延后频道健康恢复，避免健康检查抢先启动频道、进而破坏新插件注册表激活。
- [PR #210055](https://github.com/openclaw/openclaw/pull/210055)：Windows 强制重装失败时恢复旧 Gateway 登录启动器，避免 `gateway.cmd` 已失效但旧服务仍运行的状态。
- [PR #210051](https://github.com/openclaw/openclaw/pull/210051)：重新运行私有 CLI 安装器时保留用户显式选择的 Gateway 端口，避免回落到默认端口 `18789` 导致客户端断连。
- [PR #210037](https://github.com/openclaw/openclaw/pull/210037) 与本次 Beta 的 Webhook 恢复修复共同表明，团队正在加强“插件重载—频道恢复—Gateway 崩溃循环”这一核心控制面的韧性。

### 3.2 Web UI 与跨标签页一致性改善

- [PR #210061](https://github.com/openclaw/openclaw/pull/210061)：区分“缩略图预览不可用”和“原图不可下载”，避免动画 WebP 等场景被错误报告为图片完全不可用。
- [PR #209788](https://github.com/openclaw/openclaw/pull/209788)：从搜索结果打开已安装插件时保留名称、图标和描述，避免页面被加载骨架完全替换。
- [PR #210057](https://github.com/openclaw/openclaw/pull/210057)：修复同一聊天在多个浏览器标签页打开时，旧附件草稿可能重复发送的问题。
- [PR #209778](https://github.com/openclaw/openclaw/pull/209778)：移动端加载会议笔记时继续显示已选会议标题、来源和时间，改善移动端阅读连续性。
- [PR #200840](https://github.com/openclaw/openclaw/pull/200840)：已关闭；修复 Dashboard 默认打开不兼容浏览器的问题，并保留一次性配对流程。

### 3.3 Cron、自动化与子代理执行链得到针对性修复

- [PR #210043](https://github.com/openclaw/openclaw/pull/210043) 与 [PR #210042](https://github.com/openclaw/openclaw/pull/210042)：均针对 Codex watchdog 在模型侧 `timeoutMs` 到点时提前终止仍有效的 Cron 运行。两者分别从等待逻辑和执行预算暴露方向修复同一问题。
- [PR #209998](https://github.com/openclaw/openclaw/pull/209998)：进度卡片在工具调用结束后正确刷新，并避免额外模型请求驱逐会话 Prompt Cache。
- [PR #210052](https://github.com/openclaw/openclaw/pull/210052)：保留插件测试会话中此前可见的 workspace 图片，避免 worktree 会话无法重新读取历史图片。
- [PR #196656 对应修复方向](https://github.com/openclaw/openclaw/issues/196656)：Windows 子代理完成通知、批量权限与准备阶段不可用等问题仍需重点验证。

### 3.4 模型、身份与认证能力扩展

- [PR #209999](https://github.com/openclaw/openclaw/pull/209999)：为 `google` provider 增加 Google AI Ultra 登录计划，覆盖 CLI 和 Control UI 的模型认证入口。
- [PR #209777](https://github.com/openclaw/openclaw/pull/209777)：Hosted 模型目录刷新时保留用户显式选择的 Codex 模型，避免有效选择被目录发布竞态覆盖。
- [PR #209413](https://github.com/openclaw/openclaw/pull/209413)：允许 Talk 用户选择自定义 vLLM-Omni Realtime Endpoint，扩展非 OpenAI 实时语音后端兼容性。
- [PR #202667](https://github.com/openclaw/openclaw/pull/202667)：添加同一 Provider 的多个账号时支持命名，降低相似邮箱账户的识别成本。

### 3.5 插件分发与安全边界增强

- [PR #209915](https://github.com/openclaw/openclaw/pull/209915)：支持由宿主注入的插件分发，并隔离资源加载器；托管 Control UI 不再需要因新增本地插件而重建整个前端包。该 PR 存在兼容性与安全边界风险，且仍待作者处理。
- [PR #210012](https://github.com/openclaw/openclaw/pull/210012)：按当前实例解析缓存的 Provider Policy，避免 DeepSeek 等模型继承 Provider URL 后在插件重载时错误返回 `UNAVAILABLE`。
- [PR #175075](https://github.com/openclaw/openclaw/pull/175075)：已关闭；试图将 WhatsApp 的 exec/plugin 审批者与 `allowFrom` 消息来源分离，但因安全边界与证明要求未完成，不能视为已落地能力。

### 3.6 总体推进评价

项目今日的推进重点不是单一“大功能”，而是围绕 Gateway 生命周期、Windows 服务、Cron、子代理交付、模型选择和 Web UI 状态一致性做密集修补。功能面已经非常广，但大量关键 PR 仍在审查或等待验证，说明**工程产出很高，合并落地效率仍需提升**。

---

## 4. 社区热点

### 4.1 评论最多的重点 Issue

1. **[#191944：macOS `gateway stop` 与 `stop --force` 均失败](https://github.com/openclaw/openclaw/issues/191944)** — 39 条评论  
   核心诉求是让 macOS 用户能够可靠停止 Gateway。当前进程祖先检查失败后，普通停止和强制停止都无法完成，属于典型的日常运维阻塞。

2. **[#153426：记忆来源机制永久排除 `MEMORY.md` / `USER.md`](https://github.com/openclaw/openclaw/issues/153426)** — 29 条评论，已关闭  
   用户希望记忆系统具备可诊断、可恢复机制。一次普通网页搜索就可能让精选记忆被永久标记为不可信，且没有 CLI 或自助恢复路径。

3. **[#207162：运行中 SQLite WAL sidecar 被替换，引发 B-tree 损坏](https://github.com/openclaw/openclaw/issues/207162)** — 22 条评论  
   这是当前最值得警惕的数据完整性问题。涉及 P0、crash-loop 和 data-loss，用户需要稳定的状态存储、原子替换策略和损坏恢复方案。

4. **[#140010：Windows 睡眠唤醒后 WebSocket 重连延迟 30–60 秒以上](https://github.com/openclaw/openclaw/issues/140010)** — 18 条评论  
   用户期待系统在恢复网络、事件循环和 Gateway 状态后快速恢复，而不是让 Control UI 与 WebChat长时间不可用。

5. **[#150238：为超大 Session 的 Skill Workshop Review 增加上下文预算](https://github.com/openclaw/openclaw/issues/150238)** — 17 条评论  
   诉求不是关闭 Review，而是允许超大上下文安全降级、跳过或限制预算，避免学习审查流程反过来拖垮前台会话。

6. **[#112313：失败的外发队列记录无法清理](https://github.com/openclaw/openclaw/issues/112313)** — 17 条评论，已关闭  
   社区要求提供 CLI、RPC 或 TTL 清理机制，避免永久 failed 状态持续污染健康统计。

7. **[#200224：Beta 拒绝已废弃 heartbeat 配置，Stable 移除后又恢复心跳](https://github.com/openclaw/openclaw/issues/200224)** — 17 条评论  
   反映配置迁移和版本语义不一致，用户希望在升级过程中明确获得迁移提示，而不是通过失败或副作用“推断”配置变化。

8. **[#170997：Memory FTS 增加 CJK bigram tokenizer](https://github.com/openclaw/openclaw/issues/170997)** — 12 条评论  
   当前 `trigram` 无法匹配二字中文词，而 `unicode61` 又不能正确切分中文连续文本，是中文用户的高频实用需求。

9. **[#205456：无法重新信任 `MEMORY.md` / `USER.md`](https://github.com/openclaw/openclaw/issues/205456)** — 12 条评论  
   与 #153426、#209164 构成同一问题簇，说明记忆来源信任机制不仅有 Bug，还缺少用户可控的恢复与审计入口。

10. **[#138272：Android Talk 在任务型回合出现 “no live response owner”](https://github.com/openclaw/openclaw/issues/138272)** — 12 条评论  
    实时语音在真正调用工具时中断，而普通聊天正常，说明实时会话生命周期与任务执行状态没有可靠衔接。

### 4.2 值得关注的 PR

- [PR #210062](https://github.com/openclaw/openclaw/pull/210062)：缩短原生 PR provisioning 测试启动时间，属于 CI 效率优化。
- [PR #210061](https://github.com/openclaw/openclaw/pull/210061)：改进 Web UI 图像预览与下载状态提示。
- [PR #209915](https://github.com/openclaw/openclaw/pull/209915)：宿主注入插件分发和资源加载隔离，范围大且涉及兼容和安全边界。
- [PR #209783](https://github.com/openclaw/openclaw/pull/209783)：Telegram 语音消息使用绑定 Agent 的转录 Profile，减少静默回退到备用转录服务。
- [PR #210043](https://github.com/openclaw/openclaw/pull/210043)：延长 Cron 在 Codex watchdog 下的有效等待时间。
- [PR #210040](https://github.com/openclaw/openclaw/pull/210040)：允许用户配置聊天输入框麦克风工作方式并录制待发送音频。
- [PR #210042](https://github.com/openclaw/openclaw/pull/210042)：向 Codex watchdog 暴露自动化运行预算。
- [PR #209777](https://github.com/openclaw/openclaw/pull/209777)：保留显式 Codex 模型选择，防止目录刷新竞态。
- [PR #210055](https://github.com/openclaw/openclaw/pull/210055)：Windows 重装失败时恢复旧 Gateway 启动器。
- [PR #210037](https://github.com/openclaw/openclaw/pull/210037)：插件启动期间延后频道健康恢复。

### 4.3 热点背后的共同诉求

社区讨论集中在四条主线：

1. **“命令应该成功，而不是只给错误提示”**：尤其关注 stop、doctor、update、Gateway 启动和恢复。
2. **“状态必须可恢复、可诊断”**：记忆、投递队列、子代理结果、会话和数据库均需要恢复路径。
3. **“多平台体验应一致”**：Windows、macOS、Android、Watch、Web UI 的行为差异明显。
4. **“失败不应导致静默丢失”**：WebSocket 断连、空回复、后台任务超时、语音会话中断都存在静默或延迟反馈问题。

---

## 5. Bug 与稳定性

### P0 / 极高优先级

| 问题 | 影响 | 状态 / Fix 情况 |
|---|---|---|
| [#207162 SQLite WAL sidecar 被替换导致 B-tree 损坏和 SIGKILL](https://github.com/openclaw/openclaw/issues/207162) | 数据丢失、Gateway 崩溃循环、生产状态不可用 | **Open；暂无明确关联 Fix PR**。需要优先审查存储生命周期、sidecar inode 管理及原子替换策略。 |
| [#203065 macOS App 内置 Gateway 停留在旧版本，凭据恢复循环](https://github.com/openclaw/openclaw/issues/203065) | 升级失败、应用退出、设备与会话不可用 | **Open；已有 PR 关联标记**。 |
| [#158277 Apple Watch Talk 报远端地址变化，无法建立实时音频](https://github.com/openclaw/openclaw/issues/158277) | 核心语音功能不可用、发布体验阻塞 | **Open；暂无明确 Fix PR**。 |
| [#137177 `@wecom/wecom-openclaw-plugin@2026.7.2` 无法安装](https://github.com/openclaw/openclaw/issues/137177) | 企业微信插件不可用、升级流程阻断 | **Open；暂无明确 Fix PR**。 |

### P1 / 高优先级

- [#140010 Windows 睡眠唤醒后 WebSocket 重连失败](https://github.com/openclaw/openclaw/issues/140010)：恢复延迟可达 30–60 秒以上；**暂无明确 Fix PR**。
- [#142116 Telegram 重启恢复后 topic lane 卡死](https://github.com/openclaw/openclaw/issues/142116)：消息未投递、恢复后可能无回复载荷再次派发；**暂无明确 Fix PR**。
- [#158154 Telegram 子代理结果 30 分钟后过期且重试阻塞 topic lane](https://github.com/openclaw/openclaw/issues/158154)：消息丢失、队列阻塞；**暂无明确 Fix PR**。
- [#206032 无效后台结果位置标记使现有会话停止回复](https://github.com/openclaw/openclaw/issues/206032)：会话级消息丢失；**暂无明确 Fix PR**。
- [#196656 Windows 子代理执行与完成投递不可靠](https://github.com/openclaw/openclaw/issues/196656)：子代理完成消息丢失；**暂无明确 Fix PR**。
- [#138972 Talk Realtime 在工具结果返回前会话失效](https://github.com/openclaw/openclaw/issues/138972)：实时语音回合失败；**暂无明确 Fix PR**。
- [#138042 Gateway 控制请求可停顿数分钟](https://github.com/openclaw/openclaw/issues/138042)：健康检查、控制面和历史查询整体失联；**暂无明确 Fix PR**。
- [#140161 Windows Scheduled Task 冷启动挂起或静默退出](https://github.com/openclaw/openclaw/issues/140161)：Gateway 不可用；**相关方向有 [PR #210055](https://github.com/openclaw/openclaw/pull/210055)，但并非该问题的完整修复**。
- [#139082 更新后健康检查假阴性并留下停止的 Gateway](https://github.com/openclaw/openclaw/issues/139082)：升级后服务不可用；**暂无明确 Fix PR**。
- [#209349 Gateway 主线程在插件路径检查和 OAuth 切换时冻结 19 秒](https://github.com/openclaw/openclaw/issues/209349)：控制面卡顿；**暂无明确 Fix PR**。
- [#200224 Beta/稳定版 heartbeat 配置语义冲突](https://github.com/openclaw/openclaw/issues/200224)：升级失败或产生副作用；**暂无明确 Fix PR**。

### P2 / 中等优先级

- [#192496 Windows 20 个 Agent 空闲时持续占用约一个 CPU 核](https://github.com/openclaw/openclaw/issues/192496)：资源消耗异常；**暂无明确 Fix PR**。
- [#179698 Cron 历史因 `usageFamilySessionIds` 无法回收](https://github.com/openclaw/openclaw/issues/179698)：磁盘预算失效；**暂无明确 Fix PR**。
- [#139215 Cron 调度器静默吞掉触发](https://github.com/openclaw/openclaw/issues/139215)：自动化不执行且无日志；**暂无明确 Fix PR**。
- [#198050 已恢复的 Cron 被标记失败并重复报告](https://github.com/openclaw/openclaw/issues/198050)：重复通知、错误状态；**暂无明确 Fix PR**。
- [#192688 群聊空回复被发送成可见错误消息](https://github.com/openclaw/openclaw/issues/192688)：群聊噪声和重复重试；**暂无明确 Fix PR**。
- [#189206 旧 CLI device token 无法清除](https://github.com/openclaw/openclaw/issues/189206)：设备轮换/撤销进入死循环；**暂无明确 Fix PR**。
- [#199713 Plugins Advanced 页面令移动 Chrome 无响应](https://github.com/openclaw/openclaw/issues/199713)：前端崩溃或卡死；**暂无明确 Fix PR**。
- [#205430 升级时 candidate-doctor 抛出数据库资源关闭错误](https://github.com/openclaw/openclaw/issues/205430)：升级回滚；**暂无明确 Fix PR**。
- [#205202 升级时 legacy session store 读取失败](https://github.com/openclaw/openclaw/issues/205202)：升级回滚；**暂无明确 Fix PR**。
- [#140455 Google Meet 语音会话崩溃与音频路由异常](https://github.com/openclaw/openclaw/issues/140455)：会议语音不可用；**暂无明确 Fix PR**。
- [#177633 双向音频采集超时关闭 Realtime Bridge](https://github.com/openclaw/openclaw/issues/177633)：会议语音会话中断；**暂无明确 Fix PR**。
- [#170997 CJK 二字查询无法被 Memory FTS 命中](https://github.com/openclaw/openclaw/issues/170997)：中文搜索不可用；**已有关联 PR 标记**。
- [#150238 超大 Session 缺少 Skill Workshop 上下文预算](https://github.com/openclaw/openclaw/issues/150238)：会话资源失控；**已有关联 PR 标记**。

### 已关闭或已有明确处理方向的问题

- [#209690 WhatsApp 因 Web 客户端版本截止而永久 405](https://github.com/openclaw/openclaw/issues/209690)：**已关闭**，问题指向从 Baileys master 而非 `web.whatsapp.com` 解析版本。
- [#153426 记忆根文件被永久排除](https://github.com/openclaw/openclaw/issues/153426)：**已关闭**，但 [Issue #205456](https://github.com/openclaw/openclaw/issues/205456) 与 [#209164](https://github.com/openclaw/openclaw/issues/209164) 表明恢复体验和产品策略仍需统一处理。
- [#112313 永久失败的外发队列](https://github.com/openclaw/openclaw/issues/112313)：**已关闭**。
- [#209350 chrome-devtools-mcp 子进程树泄漏](https://github.com/openclaw/openclaw/issues/209350)：**已关闭**，此前出现 564 个任务、峰值 10.3 GiB 内存。
- [#175075 WhatsApp 审批者与消息来源分离](https://github.com/openclaw/openclaw/pull/175075)：PR **已关闭但目标未完成**，相关安全边界仍需重新设计。

---

## 6. 功能请求与路线图信号

### 高概率进入下一版本

1. **中文 Memory 搜索支持**
   - [#170997 CJK bigram tokenizer](https://github.com/openclaw/openclaw/issues/170997) 已有关联 PR 标记。
   - 需求明确、实现边界小，且能直接改善中文用户的核心检索体验。

2. **Codex 自动化超时修复**
   - [PR #210042](https://github.com/openclaw/openclaw/pull/210042)、[PR #210043](https://github.com/openclaw/openclaw/pull/210043) 已形成较明确修复路径。
   - 预计会优先进入 `v2026.12.x` 后续修订版。

3. **Web UI 插件管理体验**
   - [PR #209915](https://github.com/openclaw/openclaw/pull/209915) 支持宿主注入插件分发。
   - [PR #209788](https://github.com/openclaw/openclaw/pull/209788) 改善插件详情显示。
   - 适合作为 Control UI 插件生态扩展的一部分，但需要先解决兼容性和安全边界。

4. **vLLM-Omni 实时语音支持**
   - [PR #209413](https://github.com/openclaw/openclaw/pull/209413) 已具备明确设计与验证状态。
   - 可扩展 Talk 的自托管模型兼容性，属于较清晰的下一版功能信号。

5. **Codex 显式模型选择保持**
   - [PR #209777](https://github.com/openclaw/openclaw/pull/209777) 已定位目录刷新竞态。
   - 修复范围明确，较适合快速合入。

6. **Windows 与私有安装器恢复能力**
   - [PR #210055](https://github.com/openclaw/openclaw/pull/210055)、[PR #210051](https://github.com/openclaw/openclaw/pull/210051)。
   - 虽非大型功能，却能显著改善升级和部署稳定性，预计优先级较高。

### 可能进入后续路线图，但尚不确定

- [#150238 Skill Workshop Review 上下文预算](https://github.com/openclaw/openclaw/issues/150238)：已有 PR 关联，但是否进入下一版取决于上下文缓存与质量权衡。
- [#140213 多个策略别名映射到同一模型](https://github.com/openclaw/openclaw/issues/140213)：需要产品层统一别名和优先级语义。
- [#202699 定时自动化继承交互会话的模型与推理账户](https://github.com/openclaw/openclaw/issues/202699)：方向符合统一配置体验，但涉及认证、计费归属和安全策略。
- [#204020 macOS `openclaw://session` 深链定位会话](https://github.com/openclaw/openclaw/issues/204020)：实现明确，但缺少近期 PR 信号。
- [#191203 Agent 读取表情反馈作为上下文](https://github.com/openclaw/openclaw/issues/191203)：属于交互理念升级，仍需产品决策。
- [#192521 iOS 按“需要处理 / 正在工作”筛选会话](https://github.com/openclaw/openclaw/pull/192521)：范围大且 PR 跨度长，更可能进入后续大版本。
- [#210040 输入框麦克风模式与待发录音](https://github.com/openclaw/openclaw/pull/210040)：具备完整用户流程，但 PR 仍等待作者处理。
- [#209999 Google AI Ultra 登录](https://github.com/openclaw/openclaw/pull/209999)：认证变更需要单独审查，合并节奏可能落后于普通 UI 功能。

---

## 7. 用户反馈摘要

### 真实痛点

- **升级路径不够可靠**
  - 用户在 Windows、WSL、macOS 上频繁遇到 candidate-doctor、启动超时、健康检查假阴性和自动回滚。
  - 这类问题直接削弱用户对自动更新的信任，相关反馈见 [#205430](https://github.com/openclaw/openclaw/issues/205430)、[#205202](https://github.com/openclaw/openclaw/issues/205202)、[#139082](https://github.com/openclaw/openclaw/issues/139082)。

- **停止服务比启动服务更难**
  - macOS 上连 `gateway stop --force` 都无法停止 Gateway，属于非常直观的基础操作失败，见 [#191944](https://github.com/openclaw/openclaw/issues/191944)。

- **消息与子代理结果容易“执行了但没收到”**
  - Telegram topic lane、后台结果标记、Windows 子代理通知均出现执行完成但请求方未收到的情况，见 [#142116](https://github.com/openclaw/openclaw/issues/142116)、[#158154](https://github.com/openclaw/openclaw/issues/158154)、[#206032](https://github.com/openclaw/openclaw/issues/206032)。

- **记忆系统让用户失去对上下文的控制**
  - 用户能够配置精选记忆，却无法理解或恢复其被排除的原因；这不仅是搜索问题，也是信任与可解释性问题，见 [#153426](https://github.com/openclaw/openclaw/issues/153426)、[#205456](https://github.com/openclaw/openclaw/issues/205456)、[#209164](https://github.com/openclaw/openclaw/issues/209164)。

- **中文场景支持仍不完整**
  - 记忆检索对二字中文查询支持不足，见 [#170997](https://github.com/openclaw/openclaw/issues/170997)。
  - Telegram 语音转录在非默认 Agent 下可能静默使用备用服务，见 [PR #209783](https://github.com/openclaw/openclaw/pull/209783)。

- **多端语音体验碎片化**
  - Android 任务回合、Apple Watch、Android 工具结果回传、Meet 音频路由分别存在问题，见 [#138272](https://github.com/openclaw/openclaw/issues/138272)、[#158277](https://github.com/openclaw/openclaw/issues/158277)、[#138972](https://github.com/openclaw/openclaw/issues/138972)、[#140455](https://github.com/openclaw/openclaw/issues/140455)。

### 积极信号

- 社区贡献意愿强，500 条 PR 更新中有大量针对真实用户体验的小而明确的修复。
- Web UI 图像预览、插件详情、跨标签页草稿、移动端会议阅读等改动获得明确收益，用户无需理解底层架构即可感知改善。
- 项目开始重视“可恢复性”，包括恢复旧 Gateway 启动器、保留端口、隔离插件资源加载器、避免模型选择被目录刷新覆盖。
- 贡献者正主动拆分大型工作，例如 Cron watchdog 的两个独立 PR，分别处理执行预算和等待逻辑，有助于降低合并复杂度。

### 当前主要不满意点

- 修复速度虽然高，但很多问题仍停留在 Open，且缺少明确关联 Fix PR。
- 用户经常需要执行重启、重置会话、手工清理状态等操作，尚未形成可靠的自助恢复体验。
- 一些功能在增加配置复杂度的同时，没有提供迁移提示、诊断信息或回滚路径。

---

## 8. 待处理积压

### 建议维护者优先处理

1. **[#207162 SQLite WAL sidecar 替换与数据库损坏](https://github.com/openclaw/openclaw/issues/207162)**  
   P0、数据丢失、长期活跃且复现尚未完全隔离。应立即建立最小复现、状态存储不变量和恢复工具。

2. **[#191944 macOS Gateway 无法停止](https://github.com/openclaw/openclaw/issues/191944)**  
   39 条评论、长期开放。虽为 P2，但影响基础运维，建议提升优先级或明确替代停止方式。

3. **[#138042 Gateway 控制请求停顿数分钟](https://github.com/openclaw/openclaw/issues/138042)**  
   影响整个控制面，且影响范围较广，需定位主线程阻塞和事件循环延迟根因。

4. **[#140161 Windows Scheduled Task 冷启动挂起或静默退出](https://github.com/openclaw/openclaw/issues/140161)**  
   Windows 安装是主要部署路径之一；[PR #210055](https://github.com/openclaw/openclaw/pull/210055) 只覆盖部分重装场景，仍需完整解决冷启动。

5. **[#139215 Cron 静默吞掉调度触发](https://github.com/openclaw/openclaw/issues/139215)**  
   对个人自动化产品属于核心能力，且失败没有任何可见记录，应补充运行账本、告警和重放机制。

6. **[#142116 Telegram 重启恢复后 topic lane 卡死](https://github.com/openclaw/openclaw/issues/142116)**  
   涉及恢复一致性和消息丢失，且旧版本仍有复现，应进行跨版本验证。

7. **[#158154 子代理结果过期并阻塞 topic lane](https://github.com/openclaw/openclaw/issues/158154)**  
   需要同时解决结果保留窗口、请求方结算和 lane 队列隔离。

8. **[#138629 Codex ACP 将失败回合错误返回为成功 `end_turn`](https://github.com/openclaw/openclaw/issues/138629)**  
   这类“失败被表示为成功”的问题会误导上层状态机，建议补齐 typed `sessionFailure` 兼容路径。

9. **[#205456 / #209164 记忆重新信任与产品策略](https://github.com/openclaw/openclaw/issues/205456)**  
   虽有关闭的相关 Issue，但目前仍缺少一致的用户恢复入口。建议提供审计日志、`doctor` 诊断、显式 re-trust 和迁移策略。

10. **[#189206 旧 device token 无法撤销](https://github.com/openclaw/openclaw/issues/189206)**  
    设备轮换失败会形成恢复死循环，涉及认证生命周期和运维可控性。

### PR 审查积压

以下 PR 范围大、等待时间长或涉及高风险边界，建议避免长期搁置：

- [PR #209915](https://github.com/openclaw/openclaw/pull/209915)：宿主注入插件分发，兼容性与安全边界待确认。
- [PR #192147](https://github.com/openclaw/openclaw/pull/192147)：Google 路由 continuation 绑定，涉及安全边界与兼容性。
- [PR #209999](https://github.com/openclaw/openclaw/pull/209999)：Google AI Ultra 认证，涉及 auth provider。
- [PR #210040](https://github.com/openclaw/openclaw/pull/210040)：麦克风交互和消息发送流程，范围较大。
- [PR #192521](https://github.com/openclaw/openclaw/pull/192521)：跨大量扩展与客户端的 iOS 会话筛选。
- [PR #210042](https://github.com/openclaw/openclaw/pull/210042) / [PR #210043](https://github.com/openclaw/openclaw/pull/210043)：Cron watchdog 重复修复方向，建议尽快统一方案，避免冲突。
- [PR #207965](https://github.com/openclaw/openclaw/pull/207965)：完整 `v2026.12.1` Release Notes，规模较大，需与最终发布内容保持一致。

---

## 今日结论

OpenClaw 正处于 **高速功能扩张与稳定性补课并行** 的阶段。Beta 版本的 Gateway 恢复、Web UI、插件分发、自托管实时语音和 Codex 模型选择都显示出明确的平台化方向；与此同时，Windows/macOS 服务管理、SQLite 状态存储、记忆信任模型、Cron 与子代理投递仍暴露出系统性缺口。

**今日最关键的项目健康信号不是 PR 数量，而是关键问题能否从“被报告”进入“可验证、可合并、可恢复”的闭环。** 对下一阶段而言，应优先保障 SQLite 数据完整性、跨平台 Gateway 生命周期、消息交付可靠性和记忆恢复入口，再继续扩展插件与多端体验。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告

**统计日期：2026-12-01｜观察窗口：过去 24 小时**

> 注：各项目的 PR“已关闭”不一定等同于已合并；健康度综合考虑 Issue/PR 吞吐、发布节奏、关键缺陷密度、合并积压及发布闭环。

---

## 1. 生态全景

个人 AI 助手与自主智能体生态正处于**“功能高速扩张、运行时可靠性补课”并行**的阶段：OpenClaw、QwenPaw、Hermes Agent 和 LobsterAI 保持高强度开发，NanoBot 加速 WebUI 产品化，PicoClaw 与 OpenHuman则偏向稳定维护。  
各项目的共同瓶颈已从模型能否调用工具，转向**会话持久化、任务交付、跨平台进程生命周期、插件热更新和失败恢复**。  
社区需求也从“增加更多模型与渠道”扩展到**低成本上下文管理、可审计记忆、异步任务通知、跨端权限与统一运行时**。  
生态分化的主线逐渐清晰：OpenClaw侧重全渠道个人自动化平台，QwenPaw侧重可扩展 Agent 平台，Hermes Agent侧重桌面工作空间与插件生态，LobsterAI侧重 DSH 统一引擎和跨端协同。  
当前最大的行业信号不是功能数量，而是项目是否建立**可验证、可恢复、可诊断**的工程闭环。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | Release | 今日推进概况 | 健康度 |
|---|---:|---:|---|---|---|
| **OpenClaw** | **449** | **500** | **2 个**：Beta 及稳定版 | 覆盖 Gateway、Web UI、Cron、移动端、插件、模型认证等；关键 PR 多待审，SQLite 数据完整性风险突出 | **活跃但承压** |
| **Hermes Agent** | **50** | **50** | **2 个 canary** | 认证轮换、Gateway、会话恢复、桌面工作空间和插件生态并行推进 | **高活跃、中高稳定性风险** |
| **QwenPaw** | **7** | **36** | 无 | 工具调用、插件热重载、渠道重连、结构化输出推进明显；核心执行问题密集 | **高活跃、较高风险** |
| **LobsterAI** | **0** | **13** | **1 个：2026.11.30** | 92% PR 已收敛，集中修复 DSH 长会话、移动远控和 IM 文件交付 | **良好偏高** |
| **NanoBot** | **13** | **252** | 无 | WebUI 产品化与默认权限安全推进显著；PR 数量异常高，4 条关键修复待合并 | **良好偏积极** |
| **OpenHuman** | **1** | **4** | 无 | 代码清理、能力目录校正和 Linux 安装说明改进为主 | **良好偏稳健** |
| **PicoClaw** | **0** | **3** | 无 | WebSocket 鉴权修复、历史修复收敛及葡萄牙语本地化 | **基本稳定、活跃偏低** |
| **IronClaw** | 0 | 0 | 无 | 过去 24 小时无活动 | **静默/待观察** |

### 活跃度解读

- **吞吐最高**：OpenClaw 单日 949 条 Issue/PR 更新，功能覆盖面和社区动员能力最强，但审查压力也最大。
- **高强度并行开发**：Hermes Agent、QwenPaw 分别达到 100 条和 43 条更新。
- **PR 数量需谨慎解读**：NanoBot 的 252 条 PR 更新远高于常规规模，可能包含批量同步或集中更新，不能直接等同于独立贡献量。
- **发布闭环领先**：LobsterAI、Hermes Agent 和 OpenClaw 均有正式发布；LobsterAI 的 PR 收敛率尤其突出。
- **质量巩固型项目**：OpenHuman、PicoClaw 暂无版本发布，以修复、清理、文档和本地化为主。

---

## 3. OpenClaw 在生态中的定位

### 3.1 核心优势

#### 社区与生态规模最大

OpenClaw 单日处理 **949 条 Issue/PR 更新**，远高于其他项目，且同时覆盖 Gateway、Web UI、移动端、Telegram、Cron、Codex、插件、语音、模型认证等方向。这表明它已经具备明显的**平台级社区规模**：

- 贡献来源多，场景覆盖广；
- Provider 和渠道适配速度快；
- 插件、模型和前端体验可由不同社区并行推进；
- 对个人助手、自动化和自主 Agent 用户均具备较强吸引力。

相较之下，Hermes Agent、QwenPaw 更偏技术型 Agent 平台；LobsterAI 更偏桌面个人 AI 工作台；NanoBot、PicoClaw 和 OpenHuman 的社区规模与跨模块扩展范围明显更小。

#### 功能覆盖最广

OpenClaw 的差异化优势是**全栈式个人自动化控制面**：

- 多渠道消息接入；
- Gateway 常驻服务；
- Web UI 和移动端；
- Cron、子代理和后台自动化；
- 插件分发；
- 多 Provider 与实时语音；
- 模型选择、认证与策略治理。

相比之下：

| 项目 | 相对 OpenClaw 的侧重 |
|---|---|
| **NanoBot** | 更轻量，WebUI 与基础渠道体验突出 |
| **PicoClaw** | 更偏嵌入式/边缘设备与轻量运行 |
| **LobsterAI** | 更偏桌面工作台、DSH 引擎和跨端远控 |
| **QwenPaw** | 更偏插件化、Code Mode、Creator 与可集成 Agent |
| **Hermes Agent** | 更偏桌面 Workspace、技能/插件生态和复杂任务执行 |
| **OpenHuman** | 更偏本地桌面 Agent 与 frame 内交互 |

### 3.2 技术路线差异

OpenClaw 采用的是**“消息渠道 + Gateway + 插件 + 自动化”**的平台路线，强调一个长期运行的控制中心统一承接多渠道、模型、插件和任务。

其他项目则呈现不同路线：

- **NanoBot**：轻量 Agent 内核 + WebUI 产品化；
- **LobsterAI**：以 **DSH runtime** 统一桌面、移动远控、IM 和审批；
- **Hermes Agent**：桌面 Agent Workspace + Provider/技能插件目录；
- **QwenPaw**：插件生态 + Code Mode + Creator/Video Memory；
- **PicoClaw**：轻量、跨设备部署与基础连接稳定性；
- **OpenHuman**：桌面端、frame 内交互和本地运行环境收敛。

### 3.3 OpenClaw 的相对短板

OpenClaw 的平台广度领先，但稳定性负债也最明显：

- **SQLite WAL sidecar 替换导致 B-tree 损坏**仍是 P0 数据完整性风险；
- macOS 无法可靠停止 Gateway；
- Windows 睡眠唤醒、Scheduled Task 和服务恢复不稳定；
- Cron 静默吞触发；
- Telegram topic lane、子代理结果和后台任务交付不可靠；
- 记忆信任机制缺少审计和 re-trust 入口；
- 500 条 PR 中大量仍等待审查或作者处理。

因此，OpenClaw 当前并非“完成度最高”，而是**功能边界最宽、复杂度最高，工程治理压力也最大**。其下一阶段竞争力取决于能否把平台规模转化为稳定、可恢复的产品体验。

---

## 4. 共同关注的技术方向

### 4.1 会话持久化与任务交付闭环

这是多项目最集中的共同诉求。

- **OpenClaw**：Cron 静默丢触发、Telegram topic lane 卡死、子代理结果过期、Windows 子代理通知不可靠。
- **NanoBot**：Telegram 子 Agent 重启后恢复失败、fork 压缩通知路由错误。
- **LobsterAI**：DSH 长会话压缩后无法恢复、压缩失败导致任务停滞、重复生成桌面会话。
- **Hermes Agent**：后台任务完成却无人交付、心跳无 routing entry、桌面会话记录重复或乱序。
- **QwenPaw**：纯工具调用被当作文本发送、插件热重载后当前轮次工具失效。

**共同结论**：行业竞争重点已经从“Agent 能不能执行”转向**“执行结果是否可追踪、可恢复、可准确交还用户”**。

### 4.2 上下文压缩与长期记忆

- **OpenClaw**：Memory FTS 中文支持不足、精选记忆被永久排除且无法重新信任。
- **Hermes Agent**：Doc-Chain Substrate RFC 获得 **103 条评论**，强调跨压缩保留、来源追踪和治理。
- **NanoBot**：Gemini 压缩恢复后产生非法工具调用、Claude 缓存断点丢失、Bedrock 缓存能力缺失。
- **LobsterAI**：围绕自动摘要、工具结果裁剪、上下文回滚进行连续修复。
- **QwenPaw**：超大历史图片反复发送，导致请求体和 Token 持续膨胀。

**趋势**：记忆系统正在从简单的向量/全文检索，转向包含**来源、信任、权限、压缩兼容、缓存断点和审计**的上下文基础设施。

### 4.3 插件生命周期与安全边界

- **OpenClaw**：宿主注入插件分发、资源加载隔离、WhatsApp 审批者与消息来源边界。
- **NanoBot**：默认工作区受限权限；Shell、插件 MCP 与 SSRF 的实际防护边界仍需澄清。
- **QwenPaw**：插件 generation 在热重载后失效；插件主题体系扩展。
- **Hermes Agent**：插件目录持续扩张，同时需要统一工具 Schema、Hook 与能力发现机制。
- **LobsterAI**：插件生态与连接器授权持续扩张。

**共同趋势**：插件已从简单扩展机制变成核心产品能力，因此**热更新隔离、资源加载边界、工具能力发现和审批来源可信度**将成为基础设施。

### 4.4 跨平台服务生命周期

- **OpenClaw**：Windows/macOS Gateway 启停、睡眠唤醒、Scheduled Task 冷启动。
- **Hermes Agent**：Windows `whoami.exe` 冲突、MSYS2 脚本超长静默吞输出、site-packages 丢失、自启动扩展不可见。
- **NanoBot**：Microsoft Store Python 下 WebUI handoff 异常。
- **PicoClaw**：WebSocket 鉴权头大小写兼容。
- **OpenHuman**：Debian 包要求 glibc 2.39，旧版 Linux 可能 loader failure。

**共同趋势**：桌面 Agent 正在成为长期运行服务，**安装、启动、停止、恢复和诊断的一致性**成为与模型能力同等重要的竞争力。

### 4.5 Provider 稳定性与成本优化

- **OpenClaw**：Codex 模型选择被目录刷新覆盖、Provider Policy 错误继承、Claude 会话隔离。
- **NanoBot**：Gemini 并行工具调用、Claude Prompt Cache、Bedrock `cachePoint`、Ollama/vLLM fallback。
- **Hermes Agent**：Anthropic 撤销 Token 快速切换、xAI/Google 无效 Key 轮换、上下文溢出分类。
- **QwenPaw**：模型发现增加 `max_input_tokens`，结构化输出和空文本解析修复。
- **LobsterAI**：MiniMax M3.1 Flash 拟支持图片、思考模式和 100 万上下文。

**共同趋势**：Provider 抽象层正在从“兼容 API 格式”升级为负责**认证轮换、上下文预算、缓存、fallback、错误分类和会话恢复**的完整运行时层。

### 4.6 外部集成与 Webhook

- **QwenPaw** 的 Webhook 请求获得 **10 条评论**，用户希望通过 key 触发、查询异步结果或接收回调。
- OpenClaw 强调 Webhook 在 Gateway crash-loop safe mode 中仍可用。
- LobsterAI 扩展 GitHub、Notion、百度网盘、企查查等连接器市场。

**共同趋势**：个人 Agent 正从独立聊天应用转变为可嵌入业务系统的**自动化节点**，Webhook、连接器、异步任务 API 将成为标准能力。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键特征 | 核心竞争点 |
|---|---|---|---|---|
| **OpenClaw** | 全渠道个人自动化、插件、模型、语音、Cron、移动端 | 高阶个人用户、自动化爱好者、多渠道运营者 | Gateway 常驻控制面 + 多 Provider + 多渠道 + 插件/子代理 | 生态覆盖最广、社区规模最大 |
| **NanoBot** | 轻量 Agent、WebUI、Provider、多渠道基础能力 | 注重易用与交互连续性的个人用户 | 轻量 Agent 内核，持续强化 WebUI 和受限权限默认值 | 上手体验与轻量化 |
| **PicoClaw** | 轻量连接、基础 Agent、跨设备部署 | 边缘设备、低资源环境和稳定型用户 | 当前进展以连接鉴权、修复合并、本地化为主 | 简洁、低成本、易部署 |
| **LobsterAI** | 桌面 AI 工作台、移动远控、IM 文件、连接器、审批 | 办公、跨端协作、IM 工作流用户 | **DSH runtime** 统一会话、远控、压缩和审批 | 跨端连续性和统一会话底座 |
| **QwenPaw** | 插件、Code Mode、多 Agent、Creator、Webhook | 插件开发者、自动化构建者、Agent 开发者 | 插件生成/热重载 + Code Mode + 结构化输出管线 | 可扩展 Agent 平台与开发基础设施 |
| **Hermes Agent** | 桌面 Workspace、技能/Provider 插件、后台任务、复杂委派 | 高级用户、研究者、复杂任务执行者 | Desktop Workspace + Gateway + 会话存储 + 插件目录 | 复杂任务、桌面工作空间、插件生态 |
| **OpenHuman** | 本地桌面 Agent、frame 交互、模型思考级别 | 注重本地桌面交互和可控性的用户 | 桌面 Rust 核心、RPC 收敛、本地 frame 能力 | 本地化、桌面交互和可控性 |
| **IronClaw** | 暂无当日新增信号 | 暂无足够判断依据 | 过去 24 小时无公开活动 | 需结合更长时间窗口评估 |

### 架构层面的核心分野

1. **控制中心型**：OpenClaw，以 Gateway 为中心组织多渠道与自动化。
2. **统一运行时型**：LobsterAI，以 DSH 统一桌面、移动与 IM。
3. **桌面工作空间型**：Hermes Agent，以 Workspace、多 Profile 和插件目录为核心。
4. **插件平台型**：QwenPaw，以插件生命周期、Code Mode 和结构化输出为核心。
5. **轻量 WebUI 型**：NanoBot，以轻量内核和高完成度 WebUI 为核心。
6. **边缘/桌面轻量型**：PicoClaw、OpenHuman，更强调小规模运行和桌面部署体验。

---

## 6. 社区热度与成熟度

### 6.1 社区热度分层

#### 第一层：高动员、强竞争型

- **OpenClaw**
  - **949 条 Issue/PR 更新**
  - 多类高热 Issue：macOS 停止失败 39 条评论、记忆信任 29 条、SQLite 损坏 22 条。
  - 优势是规模，弱点是维护吞吐和可靠性承压。

- **Hermes Agent**
  - **100 条 Issue/PR 更新、2 个 canary**
  - Doc-Chain RFC 达 **103 条评论**，会话完整性 Issue 达 **20 条评论**。
  - 兼具高参与度和较高架构讨论深度。

#### 第二层：高活跃、平台化建设型

- **QwenPaw**
  - **43 条更新**，Webhook 需求获得 10 条评论。
  - 首次贡献者与大型 PR 并存，生态扩张快，但核心执行链缺陷密度较高。

- **NanoBot**
  - **265 条更新**，但其中 252 条 PR 数据异常偏高，需核验活动口径。
  - 用户反馈到修复 PR 的链路较顺畅，WebUI 产品化方向清晰。

#### 第三层：交付收敛、跨端整合型

- **LobsterAI**
  - **13 条 PR，约 92% 已收敛，并有正式 Release**。
  - 社区讨论数据较少，更偏维护者驱动；成熟度信号优于开放生态热度信号。

#### 第四层：稳定维护、低社区活动型

- **PicoClaw**
  - 3 条 PR、0 条 Issue、0 评论/点赞。
  - 项目稳定但缺少明显社区增长和新功能驱动。

- **OpenHuman**
  - 1 条 Issue、4 条 PR、3 条待合并。
  - 更像质量巩固期，互动规模小，修复闭环速度一般。

- **IronClaw**
  - 24 小时无活动。
  - 单日数据不足以判断项目健康度，需检查更长周期的 Issue、Release 和贡献者趋势。

### 6.2 成熟阶段判断

| 阶段 | 项目 | 主要特征 |
|---|---|---|
| **快速迭代/扩张** | OpenClaw、QwenPaw、Hermes Agent | 高 PR 吞吐、多模块同时演进、功能边界快速扩大 |
| **产品化与质量收敛** | NanoBot、LobsterAI | WebUI/运行时统一、修复占比提高、交付闭环增强 |
| **稳定维护阶段** | PicoClaw、OpenHuman | 以鉴权、本地化、文档、代码清理和小型修复为主 |
| **数据不足/待观察** | IronClaw | 24 小时无活动 |

需要强调：OpenClaw、Hermes 和 QwenPaw 的“高活跃”并不等于“成熟”；它们反而承担了更多尚未闭环的稳定性和治理成本。

---

## 7. 值得关注的趋势信号

### 趋势一：个人 AI 助手正在变成“常驻自动化操作系统”

OpenClaw 的 Gateway、Hermes 的 Workspace、LobsterAI 的 DSH runtime 都显示，产品形态已从一次性聊天窗口转向持续运行的个人控制面。下一阶段竞争将集中在：

- 后台任务调度；
- 失败任务重放；
- 跨渠道消息归并；
- 权限审批；
- 状态恢复与可观测性。

### 趋势二：任务完成通知将成为 Agent 产品的核心信任指标

多个项目同时出现“执行完成但用户没收到”的反馈。模型回答质量固然重要，但用户更关心：

> Agent 声称开始工作后，是否真的执行、是否真的完成、结果是否完整送达。

未来产品应提供统一的**任务账本、状态查询、重试、回执与失败原因**，而非让用户人工追问。

### 趋势三：上下文能力从“能否总结”升级为“能否低成本、可信地延续”

压缩、Caching、记忆信任、来源追踪和跨会话文档链正在汇合。值得重点布局的技术包括：

- Provider 原生缓存断点；
- 可验证的摘要与来源链；
- 上下文预算和分片；
- 记忆 re-trust 与审计；
- 历史媒体淘汰；
- 压缩后的工具调用合法性校验。

### 趋势四：插件生态进入安全治理阶段

插件分发、主题、MCP、工具和审批都在扩张，但安全边界仍明显落后：

- OpenClaw 的宿主注入资源加载；
- NanoBot 的 SSRF/IDNA 与 Shell 边界；
- QwenPaw 的热重载 generation；
- Hermes 的工具 Schema 与 Hook；
- LobsterAI 的连接器授权。

插件生态要进入企业场景，必须补齐**沙箱、来源验证、权限分层、审批来源可信、版本固定和回滚**。

### 趋势五：跨平台一致性将成为独立竞争维度

macOS、Windows、Linux、移动端、Watch 和 IM 渠道的差异，已经比模型质量更频繁地影响用户信任。值得建立：

- 跨平台统一生命周期测试；
- 服务停止/启动/恢复契约；
- 睡眠唤醒与网络切换回归；
- 安装环境自检；
- 数据库原子替换和损坏恢复；
- 明确的升级前备份与回滚路径。

### 趋势六：外部集成将推动 Agent API 标准化

Webhook、连接器市场、CLI 登录、异步结果查询和插件目录共同表明，个人 Agent 正快速成为业务系统的新执行层。未来接口至少需要统一：

- 请求 ID 与幂等；
- 鉴权与权限范围；
- 同步/异步状态机；
- 结果保留周期；
- 回调签名和重试；
- 取消与恢复语义。

### 趋势七：中文与本地化仍是被低估的实用能力

OpenClaw 的 CJK 二字检索、NanoBot 的中文工具链兼容、PicoClaw 的葡萄牙语授权界面，以及各项目对 Windows/MSYS2/Store Python 的修复，都说明基础“可用性”仍有大量区域化缺口。本地化不应只停留在 UI 文案，还应覆盖：

- 分词与检索；
- 安装路径；
- 字符编码；
- 代理与请求头；
- 权限和审批文案；
- 渠道身份标识。

---

## 决策建议

### 对技术决策者

- **追求最大生态与渠道覆盖**：优先评估 OpenClaw，但应将其视为“高能力、高运维复杂度”平台。
- **追求跨端统一和桌面办公体验**：重点观察 LobsterAI 的 DSH runtime。
- **追求插件化与 Agent 开发基础设施**：重点评估 QwenPaw。
- **追求复杂任务桌面工作空间与技能生态**：重点观察 Hermes Agent。
- **追求轻量 WebUI 与较低部署复杂度**：NanoBot 更合适。
- **边缘设备与轻量部署**：PicoClaw 值得继续观察。

### 对 Agent 开发者

当前最值得投入的不是再增加一个 Provider，而是以下五项基础工程：

1. 统一任务状态机与完成交付；
2. 会话、压缩和记忆的可恢复设计；
3. 插件热更新隔离与权限边界；
4. 跨平台服务生命周期测试；
5. 可观测、可重放、可审计的执行记录。

**最终判断：** 生态已经进入“平台能力丰富、可靠性成为分水岭”的阶段。未来领先项目不只是功能最多，而是能让用户**敢把长期任务交给它，并且确信它会正确完成、正确保存、正确通知，以及失败时能够自行恢复**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**统计日期：2026-12-01**  
**数据范围：过去 24 小时**  
**项目健康度：良好偏积极，但合并吞吐异常高、待审修复集中**

---

## 1. 今日速览

NanoBot 今日保持高活跃度，共更新 **13 条 Issues**（11 条新开或活跃、2 条关闭）和 **252 条 PR**（7 条待合并、245 条已合并或关闭），但当日**没有发布新版本**。  
Issue 侧主要围绕 Provider 兼容性、Prompt Caching、安全边界、WebUI 会话路由和子 Agent 恢复暴露问题；其中 Gemini 工具调用、Claude 缓存标记和 Telegram 子 Agent 重启恢复均已有对应修复 PR。  
PR 侧完成了一批 WebUI 体验与安全默认值改进，包括默认工作区受限、链接预览、自定义背景、归档后跳转、图标系统统一和聊天页面预加载，说明项目近期投入明显偏向 **WebUI 产品化与默认安全加固**。  
由于 252 条 PR 更新远高于常规规模，且仍有 7 条待合并、1 条长期 PR 存在冲突，当前工程吞吐很高，但需要确认是否存在批量同步、自动合并或分支集中更新，避免活动量掩盖真实审查质量。

---

## 3. 项目进展

### 3.1 Provider 稳定性与兼容性

- **修复 Gemini 并行工具调用与压缩后 checkpoint 恢复问题**  
  PR [#6885](https://github.com/HKUDS/nanobot/pull/6885) 针对缺少 stream index 的并行 `tool_calls` 被错误合并，以及工具回合在压缩后恢复时请求开头携带非法 `function call` 的情况。  
  这直接对应 Issue [#6825](https://github.com/HKUDS/nanobot/issues/6825)，是当前 Provider 链路中较关键的一项稳定性修复。

- **修复 OpenAI 兼容 Claude 路径中的 Prompt Cache 断点丢失**  
  PR [#6884](https://github.com/HKUDS/nanobot/pull/6884) 在纯工具调用没有文本内容时，将历史缓存标记移至后续 tool result，避免只有 system prompt 和 tools 保持缓存。  
  对应 Issue [#6817](https://github.com/HKUDS/nanobot/issues/6817)，有望降低 Claude 工具循环中的重复 token 成本。

- **Bedrock Provider 仍未实现 Prompt Caching**  
  Issue [#6849](https://github.com/HKUDS/nanobot/issues/6849) 指出 Bedrock 路径不发送 `cachePoint`，而 Anthropic 直连及 OpenRouter 已具备缓存断点机制。  
  目前尚未看到对应修复 PR，属于下一阶段较明确的一致性补齐项。

- **本地模型后端重试与故障切换仍在等待合并**  
  PR [#6452](https://github.com/HKUDS/nanobot/pull/6452) 针对 Ollama/vLLM 的拥塞错误增加重试或 fallback，并覆盖独立故障场景；但该 PR 自 2026-10-25 创建至今仍未关闭，且标记为冲突。

### 3.2 会话、子 Agent 与渠道可靠性

- **修复 fork 会话的空闲压缩通知路由错误**  
  PR [#6883](https://github.com/HKUDS/nanobot/pull/6883) 不再把源 topic 的 delivery route 复制到新 fork，确保压缩通知发往 fork topic。  
  对应 Issue [#6866](https://github.com/HKUDS/nanobot/issues/6866)。

- **修复 Telegram 子 Agent 在重启后无法恢复任务**  
  PR [#6882](https://github.com/HKUDS/nanobot/pull/6882) 处理 Telegram 消息 ID 为整数时与任务 schema 不匹配的问题，避免恢复流程误判任务为中断。  
  对应 Issue [#6879](https://github.com/HKUDS/nanobot/issues/6879)。

- **渠道状态显示问题仍待处理**  
  Issue [#6886](https://github.com/HKUDS/nanobot/issues/6886) 指出 Feishu 实例和默认启用的 WebSocket 在 `channels status` 中可能显示错误的 Enabled 状态，目前尚无明确修复 PR。

### 3.3 WebUI 产品化与交互完善

今日关闭或合并的 WebUI PR 形成了较完整的一轮体验优化：

- 新建 Desktop 与 standalone profile 默认采用**工作区受限权限**，而非 Full Access：  
  PR [#6878](https://github.com/HKUDS/nanobot/pull/6878)。

- 自定义背景在 Overview 与顶部栏中正确显示：  
  PR [#6880](https://github.com/HKUDS/nanobot/pull/6880)。

- 聊天中的公开链接支持悬停或键盘聚焦预览页面标题、描述和分享图：  
  PR [#6875](https://github.com/HKUDS/nanobot/pull/6875)。

- 归档当前会话后，自动打开下一个可操作会话：  
  PR [#6877](https://github.com/HKUDS/nanobot/pull/6877)。

- 桌面端首次出现活跃会话时默认固定 Active conversations：  
  PR [#6868](https://github.com/HKUDS/nanobot/pull/6868)。

- 导航意图出现时预加载聊天视图，减少首次点击等待：  
  PR [#6869](https://github.com/HKUDS/nanobot/pull/6869)。

- 统一 WebUI 与渠道界面的图标系统：  
  PR [#6872](https://github.com/HKUDS/nanobot/pull/6872)。

- 修复活动会话移动、固定与取消固定控件的提示样式，并支持从顶栏恢复归档会话：  
  PR [#6876](https://github.com/HKUDS/nanobot/pull/6876)、[#6873](https://github.com/HKUDS/nanobot/pull/6873)。

- 修复设置项布局、加载骨架和语言选择器响应式表现：  
  PR [#6874](https://github.com/HKUDS/nanobot/pull/6874)、[#6870](https://github.com/HKUDS/nanobot/pull/6870)、[#6871](https://github.com/HKUDS/nanobot/pull/6871)。

- 在未配置聊天模型时，发送按钮保持禁用，并提供进入模型设置的入口：  
  PR [#6887](https://github.com/HKUDS/nanobot/pull/6887)。

整体看，WebUI 已从基础可用性建设进入统一视觉、权限默认安全和交互连续性打磨阶段。

---

## 4. 社区热点

> 今日展示数据中的评论数和点赞数普遍偏低，因此以下“热点”主要依据**问题影响范围、可复现性、修复优先级及关联 PR 完整度**排序，而不是单纯按互动量排序。

### 4.1 Gemini OpenAI-compatible 工具调用故障

- Issue：[#6825](https://github.com/HKUDS/nanobot/issues/6825)
- Fix PR：[#6885](https://github.com/HKUDS/nanobot/pull/6885)

**核心诉求：** 严格 OpenAI-compatible 端点中的并行工具调用不能因缺少 `index` 而被合并；压缩后恢复工具回合时也不能产生非法请求。  
**影响：** 会中断多工具 Agent 工作流，并可能使长上下文压缩后的会话无法继续。该问题已有明确修复 PR，是今日最值得优先验证和合并的事项之一。

### 4.2 Shell、插件 MCP 与 SSRF 防护边界不清

- Issue：[#6830](https://github.com/HKUDS/nanobot/issues/6830)
- 文档 PR：[#6881](https://github.com/HKUDS/nanobot/pull/6881)

**核心诉求：** 文档需要明确说明路径检查、插件 MCP 服务、SSRF 拒绝和 sandbox 实际覆盖哪些攻击面，避免将“尽力检查”表述成绝对安全保证。  
**影响：** 面向企业和多租户部署时，安全边界不清容易导致错误配置。当前 PR 主要修正文档表达，并未证明所有相关防护缺口都已从代码层关闭。

### 4.3 SSRF 黑名单覆盖范围不完整

- Issue：[#6690](https://github.com/HKUDS/nanobot/issues/6690)

**核心诉求：** `_BLOCKED_NETWORKS` 应覆盖 multicast、reserved、TEST-NET 和其他特殊用途网段。  
**影响：** 如果 Agent 可访问内网或处理不可信 URL，当前规则可能遗漏非公网特殊地址。该 Issue 自 2026-11-17 起持续更新，尚无明确修复 PR。

### 4.4 Windows Microsoft Store Python 下 WebUI 无法打开

- Issue：[#6831](https://github.com/HKUDS/nanobot/issues/6831)

**核心诉求：** 修复 `nanobot webui` 启动后只打开一个不可见或不存在的 handoff 文件、无法进入 WebUI 的问题。  
**状态：** Issue 已关闭，说明问题已得到处理；适合补充回归测试，以防止 Windows 特殊 Python 安装路径再次退化。

### 4.5 内联图片处理缺少配置与缓存

- Issue：[#6833](https://github.com/HKUDS/nanobot/issues/6833)

**核心诉求：** 为 `_inline_images` 与 `_prepare_copies` 增加开关、图片格式选择和缓存，减少多轮 Agent 对话中的本地 CPU 瓶颈。  
**影响：** 高频、多轮、含图片的会话会明显受影响。该需求有 3 条评论，说明存在真实使用场景，但暂无直接对应的实现 PR。

---

## 5. Bug 与稳定性

### 高优先级

#### 1. Gemini 工具调用在并行流与压缩恢复后失效

- Issue：[#6825](https://github.com/HKUDS/nanobot/issues/6825)
- 修复 PR：[#6885](https://github.com/HKUDS/nanobot/pull/6885) — **已有，尚未合并**
- 影响：多工具调用、压缩后恢复可能失败，属于核心 Agent 循环稳定性问题。

#### 2. SSRF 防护遗漏特殊用途网络

- Issue：[#6690](https://github.com/HKUDS/nanobot/issues/6690)
- 修复 PR：**暂无明确对应项**
- 影响：若工具允许访问 URL，可能绕过当前网段黑名单。文档 PR [#6881](https://github.com/HKUDS/nanobot/pull/6881) 仅改善边界说明，不能替代代码修复。

#### 3. 畸形域名触发未捕获的 UnicodeError/IDNA 异常

- Issue：[#6691](https://github.com/HKUDS/nanobot/issues/6691)
- 修复 PR：**暂无明确对应项**
- 影响：类似 `http://a..b/` 的非法域名可能让 URL 目标解析抛出未处理异常，形成拒绝服务或错误处理缺口。

### 中优先级

#### 4. Telegram 子 Agent 重启后无法恢复

- Issue：[#6879](https://github.com/HKUDS/nanobot/issues/6879)
- 修复 PR：[#6882](https://github.com/HKUDS/nanobot/pull/6882) — **已有，尚未合并**
- 影响：任务能够创建和运行，但重启后恢复失败并可能被误标为 interrupted。

#### 5. fork 会话压缩通知发往原 topic

- Issue：[#6866](https://github.com/HKUDS/nanobot/issues/6866)
- 修复 PR：[#6883](https://github.com/HKUDS/nanobot/pull/6883) — **已有，尚未合并**
- 影响：会话通知与实际上下文所属 topic 不一致，可能造成状态混淆。

#### 6. Claude 兼容路径丢失历史缓存断点

- Issue：[#6817](https://github.com/HKUDS/nanobot/issues/6817)
- 修复 PR：[#6884](https://github.com/HKUDS/nanobot/pull/6884) — **已有，尚未合并**
- 影响：通常表现为性能和成本退化，未必立即报错，但长工具循环中影响明显。

#### 7. 渠道状态显示错误

- Issue：[#6886](https://github.com/HKUDS/nanobot/issues/6886)
- 修复 PR：**暂无明确对应项**
- 影响：Feishu 和 WebSocket 的真实启用状态可能被错误呈现，影响运维判断。

#### 8. 本地 Ollama/vLLM 拥塞错误处理不足

- PR：[#6452](https://github.com/HKUDS/nanobot/pull/6452)
- 状态：**长期开放且存在冲突**
- 影响：自托管模型在繁忙时可能无法正确重试或切换后端。

### 已关闭或已有明确处理

- Windows Microsoft Store Python 的 WebUI browser handoff 问题已关闭：  
  Issue [#6831](https://github.com/HKUDS/nanobot/issues/6831)。

---

## 6. 功能请求与路线图信号

### 6.1 内联图片处理开关、格式选择与缓存

- Issue：[#6833](https://github.com/HKUDS/nanobot/issues/6833)
- 路线图信号：**高**

这是明确指向生产性能的功能需求。通过配置化可以减少多轮对话中的重复图片编码和复制工作。考虑到 Issue 已有讨论、边界清晰，具备进入下一版本的可能。

### 6.2 MCP Server 延迟连接

- Issue：[#6834](https://github.com/HKUDS/nanobot/pull/6834)
- 路线图信号：**中高**

当前 MCP Provider 在启动阶段连接全部服务，增加冷启动时间并可能导致单个不可用服务拖累启动。延迟连接、在首次使用时初始化，是非常自然的下一阶段优化方向。

### 6.3 Bedrock Prompt Caching

- Issue：[#6849](https://github.com/HKUDS/nanobot/issues/6849)
- 路线图信号：**中高**

Anthropic 直连和 OpenRouter 已支持缓存断点，Bedrock 补齐 `cachePoint` 属于 Provider 能力对齐，且能直接降低 Claude on Bedrock 的重复输入成本，具备进入下一版本的基础。

### 6.4 可关闭 OpenClaw 风格约定文件

- Issue：[#6828](https://github.com/HKUDS/nanobot/issues/6828)
- 状态：已关闭
- 路线图信号：**中**

用户希望按环境关闭 `SOUL.md`、`USER.md`、`heartbeat.md`、`tools.md` 等约定文件。Issue 已关闭，但摘要未显示完整实现细节，需要确认是已实现、重复，还是转向其他配置方式。

### 6.5 WebUI 后续体验方向

以下已关闭 PR 表明团队正在形成清晰的产品方向：

- 统一图标系统和视觉语言：  
  PR [#6872](https://github.com/HKUDS/nanobot/pull/6872)。
- 默认工作区受限、链接预览、归档后自动切换、页面预加载：  
  PR [#6878](https://github.com/HKUDS/nanobot/pull/6878)、[#6875](https://github.com/HKUDS/nanobot/pull/6875)、[#6877](https://github.com/HKUDS/nanobot/pull/6877)、[#6869](https://github.com/HKUDS/nanobot/pull/6869)。

下一版本预计仍会围绕 **WebUI 统一性、权限默认安全、任务连续性和 Provider 成本优化**展开。

---

## 7. 用户反馈摘要

### 真实痛点与使用场景

1. **多轮或 Agentic 对话中的图片处理成本高**  
   用户反馈内联图片逻辑缺少开关、格式选择和缓存，本地 CPU 成为瓶颈：  
   Issue [#6833](https://github.com/HKUDS/nanobot/issues/6833)。

2. **长会话在工具调用和上下文压缩后容易失效**  
   Gemini 用户同时遇到并行工具调用合并与压缩恢复错误：  
   Issue [#6825](https://github.com/HKUDS/nanobot/issues/6825)。

3. **Claude 工具循环的缓存效率低于预期**  
   无文本的工具调用之后，历史 `cache_control` 断点消失，影响 Prompt Caching：  
   Issue [#6817](https://github.com/HKUDS/nanobot/issues/6817)。

4. **Telegram 子 Agent 在重启后丢失恢复能力**  
   任务本身可以运行，但保存的整数消息 ID 不符合 schema，重启后恢复失败：  
   Issue [#6879](https://github.com/HKUDS/nanobot/issues/6879)。

5. **会话 fork 后的后台事件路由不可靠**  
   用户在未发送新消息前让 fork 空闲压缩，却发现成功事件仍发布到原 topic：  
   Issue [#6866](https://github.com/HKUDS/nanobot/issues/6866)。

6. **安全提示与实际防护能力存在认知差距**  
   用户指出 Shell 路径检查、插件 MCP、SSRF 拒绝等能力比文档表达的更弱，容易造成错误安全感：  
   Issue [#6830](https://github.com/HKUDS/nanobot/issues/6830)。

### 满意度信号

- 今日 Issue 点赞数普遍为 0，不能据此认定社区满意度较低或较高。
- 多个问题得到维护者快速响应，并直接关联 Linear 工单与修复 PR，说明**问题反馈到工程处理的链路较顺畅**。
- Windows WebUI 问题 [#6831](https://github.com/HKUDS/nanobot/issues/6831) 已关闭，OpenClaw 功能开关诉求 [#6828](https://github.com/HKUDS/nanobot/issues/6828) 也已关闭，反映维护者对用户可操作性和配置灵活性的重视。
- 但 PR 数量异常高、待合并修复仍较多，当前主要风险更偏向**审查与合并容量**，而不是需求不足。

---

## 8. 待处理积压

### 8.1 长期开放且存在冲突的本地后端修复

- PR：[#6452](https://github.com/HKUDS/nanobot/pull/6452)
- 创建时间：2026-10-25
- 状态：仍开放、标记冲突

该 PR 同时处理 Ollama/vLLM 拥塞重试和故障切换，问题明确且已有生产反馈。建议维护者尽快确认冲突解决范围、拆分策略及回归测试，避免重要可靠性修复继续滞留。

### 8.2 长期活跃的 SSRF 与 URL 解析安全 Issues

- Issue：[#6690](https://github.com/HKUDS/nanobot/issues/6690)
- Issue：[#6691](https://github.com/HKUDS/nanobot/issues/6691)
- 均创建于 2026-11-17，并持续更新至今日。

这两项分别涉及特殊用途网段覆盖和畸形域名异常逃逸。建议作为一组安全修复处理，并补充 IPv4、IPv6、IDNA、解析后地址校验等测试。

### 8.3 今日新增但尚无明确修复 PR 的渠道状态问题

- Issue：[#6886](https://github.com/HKUDS/nanobot/issues/6886)

问题较新，但影响运维可见性。若默认启用 WebSocket、Feishu 多实例又是常见配置，建议尽快确认状态计算规则并补测试。

### 8.4 待合并修复集中

当前有 **7 条待合并 PR**，其中至少 4 条直接修复已报告问题：

- [#6885](https://github.com/HKUDS/nanobot/pull/6885)
- [#6884](https://github.com/HKUDS/nanobot/pull/6884)
- [#6883](https://github.com/HKUDS/nanobot/pull/6883)
- [#6882](https://github.com/HKUDS/nanobot/pull/6882)

这些修复涉及 Provider、会话路由和子 Agent 恢复，建议优先审查并安排合并，避免缺陷继续影响用户。

---

## 今日结论

NanoBot 今日呈现出较强的工程推进力：WebUI 体验和默认安全权限获得一批实质性改进，Provider、会话路由及子 Agent 恢复问题也大多已有对应修复。与此同时，安全网络防护仍有代码层缺口，且大量 PR 活动与待审积压需要进一步核验。  
**项目健康度可评为“良好偏积极”**：功能演进明确、用户反馈能快速转化为修复；但下一阶段应优先合并 4 条关键修复 PR，并处理 SSRF、IDNA 异常和本地模型后端长期冲突问题，随后再推进 MCP 延迟加载、Bedrock 缓存和图片处理缓存等性能型路线图。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**统计日期：2026-12-01**  
**数据范围：过去 24 小时 GitHub Issues、PR 与 Releases 更新**

---

## 1. 今日速览

- 过去 24 小时共更新 **3 个 Pull Request**，其中 **2 个已关闭、1 个待合并**；暂无新开或活跃 Issue。
- 今日进展主要集中于 **WebSocket 鉴权修复、多个历史修复 PR 的集中合并，以及巴西葡萄牙语界面本地化补全**。
- 当前待合并 PR 为 **#3478**，内容是将 OpenAI 登录流程中的设备代码相关文案统一翻译为巴西葡萄牙语，属于低风险、非破坏性修复。
- 今日没有新版本发布，也没有足够的数据证明出现了重大功能扩展；项目整体处于**稳定维护与缺陷收敛阶段**。
- GitHub 社区互动偏弱：列出的 PR 均为 **0 条评论、0 个点赞**，无法据此确认广泛的用户讨论或明显舆情热点。

**项目健康度评估：基本稳定，活跃度中等偏低。**  
修复与本地化工作持续推进，但当前缺少 Issue 增量、版本发布和社区讨论数据，无法确认产品层面是否出现显著突破。

---

## 2. 项目进展

### 2.1 集中合并历史修复 PR

- **PR #1546**：[fix: merge PR #1480 #1479 #1478 #1473 #1467](https://github.com/sipeed/picoclaw/pull/1546)
  - 状态：**已关闭**
  - 作者：@xuwei-xy
  - 主要作用：集中合并 **#1480、#1479、#1478、#1473、#1467** 等开放 PR 中的修复。
  - 推进意义：有助于减少长期分散的修复分支，降低多个变更并行带来的合并与回归风险。
  - 注意事项：该 PR 摘要未列出各上游修复的具体内容，无法仅依据当前数据准确判断其影响范围和破坏性变更。

### 2.2 修复 WebSocket 鉴权及请求头大小写差异

- **PR #2363**：[Fix WebSocket authentication and standardize header casing](https://github.com/sipeed/picoclaw/pull/2363)
  - 状态：**已关闭**
  - 作者：@nglmercer
  - 类型：Bug 修复
  - 关联 Issue：[Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)
  - 主要内容：
    - 修复 WebSocket 身份认证问题；
    - 统一 HTTP/WebSocket 请求头的大小写处理；
    - 避免鉴权逻辑因 `Header`、`header` 等大小写差异而失效。
  - 推进意义：增强了通道层鉴权的可靠性，尤其可能改善不同客户端、反向代理或网关环境下的连接兼容性。
  - 风险判断：摘要未显示破坏性变更说明，预计属于兼容性修复，但仍应关注代理层、自定义客户端及非标准鉴权头的回归情况。

### 2.3 补全巴西葡萄牙语设备代码文案

- **PR #3478**：[translate device code labels into Brazilian Portuguese](https://github.com/sipeed/picoclaw/pull/3478)
  - 状态：**待合并**
  - 作者：@jepharaujo
  - 主要内容：
    - 将 OpenAI 登录界面的“device code”相关标签统一翻译为巴西葡萄牙语；
    - 修复四处部分或完全仍显示英文的界面文案；
    - 覆盖操作按钮与对话框标签。
  - 推进意义：提升巴西葡萄牙语用户在使用 OpenAI 设备授权流程时的可理解性和界面一致性。
  - 风险判断：纯本地化变更，预计无破坏性影响；合并后建议检查术语一致性及窄屏或长文案布局。

### 2.4 今日总体推进程度

今日共有 **2 项重要 PR 完成关闭、1 项低风险修复等待合并**。项目主要在修复既有缺陷，而非扩展新功能。整体可评价为：

- **稳定性：有所改善**
- **功能扩展：无明显新增**
- **本地化：持续推进**
- **发布节奏：今日无新版本**

---

## 3. 社区热点

> 今日所有候选 PR 的评论数和点赞数均为 0，因此没有形成真正意义上的高热度讨论。

### 3.1 最值得关注的 PR

- [PR #3478：巴西葡萄牙语设备代码标签翻译](https://github.com/sipeed/picoclaw/pull/3478)
  - 今日唯一仍处于开放状态的 PR。
  - 背后诉求：非英语用户希望授权流程中的关键术语和按钮文案完整本地化，避免中英混杂造成理解障碍。
  - 社区热度：0 评论、0 点赞，讨论热度有限。

- [PR #2363：WebSocket 鉴权与请求头大小写修复](https://github.com/sipeed/picoclaw/pull/2363)
  - 今日技术影响最明确的安全与稳定性修复之一。
  - 背后诉求：修复 WebSocket 鉴权失败，以及请求头大小写处理不统一导致的兼容性问题。
  - 关联反馈：[Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)。
  - 社区热度：0 评论、0 点赞，但问题本身可能影响实际连接使用。

- [PR #1546：集中合并多项历史修复](https://github.com/sipeed/picoclaw/pull/1546)
  - 体现维护者正在收敛分散的修复工作。
  - 背后诉求：减少修复长期滞留、合并链路复杂及潜在回归。
  - 社区热度：0 评论、0 点赞。

### 3.2 社区参与度判断

过去 24 小时没有 Issue 更新，3 个 PR 也均无评论和点赞，反映出：

- 今日缺少高频用户反馈；
- 没有出现明显爆发式需求；
- 维护动作存在，但社区参与信号较弱；
- 无法仅从当前数据判断外部用户满意度是否改善。

---

## 4. Bug 与稳定性

### 严重程度：中

#### WebSocket 身份认证失败或请求头兼容问题

- **关联 Issue**：[Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)
- **修复 PR**：[PR #2363](https://github.com/sipeed/picoclaw/pull/2363)
- **状态**：PR 已关闭；是否已通过其他分支进入默认分支，当前数据无法确认。
- **影响范围**：可能影响使用 WebSocket 通道、定制鉴权头或经过代理网关的客户端。
- **严重性说明**：可能导致连接被拒绝、鉴权失败或跨环境行为不一致，属于通道层稳定性问题。
- **建议**：维护者应确认该修复已进入目标分支，并补充针对不同请求头大小写及代理环境的回归测试。

### 严重程度：低

#### 巴西葡萄牙语 OpenAI 设备授权界面文案不完整

- **修复 PR**：[PR #3478](https://github.com/sipeed/picoclaw/pull/3478)
- **状态**：待合并
- **影响范围**：巴西葡萄牙语 Web UI 的 OpenAI 登录与设备授权流程。
- **严重性说明**：不会影响核心功能，但会降低关键操作步骤的可理解性。
- **已有修复**：是，已有对应 PR 等待合并。

### 严重程度：待确认

#### 多个历史修复的集中合并可能引入回归风险

- **关联 PR**：[PR #1546](https://github.com/sipeed/picoclaw/pull/1546)
- **状态**：已关闭
- **风险点**：一次合并多个独立修复，可能带来测试覆盖不足、行为冲突或发布边界不清晰。
- **建议**：若后续发布，应明确各修复对应的上游 PR，并执行覆盖相关模块的回归测试。

### 今日 Bug 汇总

| 问题 | 严重程度 | 是否有 Fix PR | 当前状态 |
|---|---:|---|---|
| WebSocket 鉴权及请求头大小写兼容性 | 中 | 有，[#2363](https://github.com/sipeed/picoclaw/pull/2363) | PR 已关闭，待确认是否进入主分支 |
| 巴西葡萄牙语设备代码文案不完整 | 低 | 有，[#3478](https://github.com/sipeed/picoclaw/pull/3478) | 待合并 |
| 多个历史修复集中合并的潜在回归 | 待确认 | 关联 [#1546](https://github.com/sipeed/picoclaw/pull/1546) | PR 已关闭 |

---

## 5. 功能请求与路线图信号

今日没有新开 Issue，也没有明确标记为大型功能或路线图项目的 PR，因此**未观察到新的核心功能需求**。

### 可纳入下一版本的低风险变更

- [PR #3478](https://github.com/sipeed/picoclaw/pull/3478) 属于纯本地化修复，改动范围清晰、预期无破坏性影响，具备进入下一版本的条件。
- 若 [PR #2363](https://github.com/sipeed/picoclaw/pull/2363) 已正确合入主分支，可随下一版本解决 WebSocket 鉴权和跨环境兼容问题。

### 路线图信号

- **短期方向仍以稳定性修复为主**：今日没有新增模型、Agent、插件、渠道协议或部署能力方面的功能 PR。
- **本地化仍是持续方向**：葡萄牙语界面细节得到修复，说明项目仍在补齐多语言体验。
- **维护工作呈收敛趋势**：[PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 集中处理多个历史修复，可能为后续发布或分支整理做准备。
- 当前无法仅凭今日数据判断下一版本的具体功能范围；应结合开放 Issue 列表、里程碑和近阶段 Release 记录进一步确认。

---

## 6. 用户反馈摘要

过去 24 小时没有新增或活跃 Issue，所有相关 PR 均为 **0 评论、0 点赞**，因此无法从社区讨论中提炼新的真实用户评价。

### 可归纳的使用痛点

1. **WebSocket 鉴权兼容性**
   - 来源：[Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)
   - 痛点表现：鉴权请求头的大小写差异可能导致认证失败。
   - 用户场景：自定义客户端、代理转发、网关接入或 WebSocket 通道连接。
   - 修复状态：已有 [PR #2363](https://github.com/sipeed/picoclaw/pull/2363)。

2. **非英语界面的术语一致性**
   - 来源：[PR #3478](https://github.com/sipeed/picoclaw/pull/3478)
   - 痛点表现：巴西葡萄牙语界面中的设备代码操作与对话框标签仍夹杂英文。
   - 用户场景：巴西葡萄牙语用户执行 OpenAI 设备授权登录。
   - 修复状态：已有 PR，尚未合并。

### 满意与不满意信号

- 没有评论、点赞或新增 Issue，无法提供可验证的满意度结论。
- 可以确认用户需求主要指向**连接可靠性、界面语言一致性和授权流程可理解性**。
- 当前缺少真实用户复现反馈，不宜将 PR 数量直接等同于用户认可度。

---

## 7. 待处理积压

### 7.1 待合并 PR

- [PR #3478：巴西葡萄牙语设备代码标签翻译](https://github.com/sipeed/picoclaw/pull/3478)
  - 创建于 2026-11-29，更新于 2026-11-30。
  - 当前风险较低，但属于明确可落地的本地化改进。
  - 建议维护者完成文案审校、布局检查后尽快合并，避免小修复长期滞留。

### 7.2 历史修复的合并状态需要核验

- [PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 汇总了 **#1480、#1479、#1478、#1473、#1467**：
  - [#1480](https://github.com/sipeed/picoclaw/pull/1480)
  - [#1479](https://github.com/sipeed/picoclaw/pull/1479)
  - [#1478](https://github.com/sipeed/picoclaw/pull/1478)
  - [#1473](https://github.com/sipeed/picoclaw/pull/1473)
  - [#1467](https://github.com/sipeed/picoclaw/pull/1467)

这些 PR 编号明显早于今日更新项，表明存在较长维护周期。维护者应确认：

1. 每个上游修复是否都已进入默认分支；
2. 是否存在遗漏、冲突或重复合并；
3. 集中合并后是否完成端到端与回归测试；
4. 是否有对应 Issue 仍保持打开，造成“代码已修、问题未闭环”。

### 7.3 缺少可识别的长期未响应 Issue

今日数据中没有任何 Issue 条目，因此无法列出具体的长期未响应 Issue。唯一可见关联问题为 [Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)，建议核验其在修复合入后是否关闭。

---

## 8. 今日结论

PicoClaw 今日没有发布新版本，也没有出现高热度社区讨论，但维护工作明确集中在**缺陷修复与本地化完善**。WebSocket 鉴权修复提升了通道层的可靠性，多个历史修复的集中合并有助于收敛维护分支，巴西葡萄牙语设备授权文案修复则改善了特定地区的使用体验。

当前最值得维护者关注的事项是：

1. 确认 [PR #2363](https://github.com/sipeed/picoclaw/pull/2363) 是否已经进入默认分支，并关闭 [Issue #2354](https://github.com/sipeed/picoclaw/issues/2354)；
2. 尽快评审并合并 [PR #3478](https://github.com/sipeed/picoclaw/pull/3478)；
3. 核验 [PR #1546](https://github.com/sipeed/picoclaw/pull/1546) 所汇总的五个历史 PR 是否完整落地；
4. 在下一次版本发布前补充 WebSocket 鉴权、代理兼容和本地化界面的回归验证。

**综合健康度：稳定但缺少明显版本节奏。** 修复工作持续推进，暂未出现需要紧急升级响应的高严重度问题。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**日期：2026-12-01**  
**数据范围：过去 24 小时 GitHub 更新**  
**项目主页：** [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

---

## 1. 今日速览

- 过去 24 小时共更新 **13 个 PR**，其中 **12 个已关闭或合并、1 个待处理**，当前已合入或完成收敛的 PR 占约 **92%**。
- 今日无新增或活跃 Issue，也未产生可见评论或点赞，说明本次数据窗口内**贡献高度集中在代码交付，社区讨论信号较弱**。
- 项目发布 **LobsterAI 2026.11.30**，重点围绕 DeepSeek Harness（DSH）引擎、插件生态、移动端远控、原生文件传输及上下文压缩稳定性展开。
- 今日改动覆盖 **DSH 会话恢复与压缩、移动远控迁移、IM 文件消息处理、连接器市场、权限交互和模型支持**，显示项目正由功能扩张进一步转向运行时稳定性和跨端体验整合。
- 整体健康度评估为 **良好**：版本发布与高比例 PR 收敛显示交付活跃，但缺少 Issue 反馈、评论与公开反应数据，尚不能充分判断用户侧满意度。

---

## 2. 版本发布

### LobsterAI 2026.11.30

**发布时间：** 2026-11-30  
**Release 链接：** [LobsterAI 2026.11.30](https://github.com/netease-youdao/LobsterAI/releases)

本次版本以新版 **DeepSeek Harness（DSH）引擎**为基础，主要更新包括：

- 增强对插件生态的兼容；
- 支持原生二进制附件处理；
- 提升上下文溢出后的压缩与恢复能力；
- 增加实时会话遥测；
- 补齐 IM 渠道的流式回复与原生文件传输能力；
- 推进移动端远控、会话同步和跨端审批等能力的统一。

### 破坏性变更

Release 摘要未明确列出正式破坏性变更。但从今日相关 PR 可以看出以下迁移风险：

1. **移动远控运行时迁移**  
   移动远控开始迁移至 DSH runtime，涉及会话恢复、账户隔离、历史快照同步和审批同步。相关实现见：
   - [PR #3256](https://github.com/netease-youdao/LobsterAI/pull/3256)

2. **账户云同步与移动远控解耦**  
   `remoteControlEnabled` 向 `cloudSyncEnabled` 迁移，并为新老用户设置差异化默认值。升级或迁移账户配置时需核对旧开关语义：
   - [PR #3266](https://github.com/netease-youdao/LobsterAI/pull/3266)

3. **DSH 会话历史及压缩逻辑变化**  
   自动摘要、工具结果裁剪、上下文回滚和历史归属识别逻辑均有调整。旧会话、切换较小上下文模型后的会话建议在升级后重点验证：
   - [PR #3263](https://github.com/netease-youdao/LobsterAI/pull/3263)
   - [PR #3264](https://github.com/netease-youdao/LobsterAI/pull/3264)

### 迁移注意事项

- 检查云同步和移动远控配置是否需要由旧 `remoteControlEnabled` 映射到 `cloudSyncEnabled`；
- 验证旧 DSH 会话在应用重启、冷启动和切换模型后能否正常恢复；
- 对长会话重点测试压缩失败、输出截断、上下文溢出及历史回滚；
- 验证飞书、微信等 IM 渠道中的文件消息是否与说明文本正确配对；
- 远程审批、问题确认和文件变更审批应进行桌面端与移动端双端联调。

---

## 3. 项目进展

今日共有 **12 个 PR 已关闭或合并**，主要集中在以下方向：

### 3.1 DSH 会话恢复与压缩稳定性

今日连续合入多项针对 DSH 长会话的修复：

- 修复长会话压缩摘要被误识别为新输入、导致桌面端长期停留在“待确认”的问题；
- 按原生日志中的压缩凭据、替换区间和来源引用识别自动摘要与工具结果裁剪；
- 修复跳过低收益压缩时日志异常；
- 在历史模型已从目录移除时，使用用户选定模型执行分段摘要；
- 修复摘要失败、摘要达到输出上限和上下文溢出回滚后，原会话无法继续发送的问题；
- 保留已成功完成的压缩分块，并对当前分块使用更短指令重试；
- 避免把回滚历史错误导入为第二个桌面会话。

相关 PR：

- [PR #3263：恢复上下文压缩后的旧会话](https://github.com/netease-youdao/LobsterAI/pull/3263)
- [PR #3264：压缩失败恢复并续接原始会话](https://github.com/netease-youdao/LobsterAI/pull/3264)
- [PR #3261：修复视图会话回流与插件技能搜索空态](https://github.com/netease-youdao/LobsterAI/pull/3261)

**推进价值：** 显著降低长会话卡死、重复建会话、连续发送受阻和切换模型后无法续聊的概率，是今日最重要的稳定性改进。

### 3.2 移动远控与账户同步统一

- 将移动远控迁移至 DSH runtime；
- 覆盖会话恢复、账户隔离、分块历史快照同步；
- 支持桌面端与移动端审批、提问、工作区删除及远程文件变更审批同步；
- 解耦账户云同步和移动远控，并为存量任务增加批量归属关联；
- 对新旧用户提供差异化同步默认值。

相关 PR：

- [PR #3256：迁移移动远控至 DSH runtime](https://github.com/netease-youdao/LobsterAI/pull/3256)
- [PR #3266：解耦账户云同步并增加旧版批量同步](https://github.com/netease-youdao/LobsterAI/pull/3266)

**推进价值：** 远程能力开始从独立功能向统一会话运行时靠拢，为后续跨端连续工作和统一权限治理奠定基础。

### 3.3 IM 渠道能力完善

- 修复飞书私聊任务标题使用完整 `open_id`，便于直接复制到白名单；
- 保留普通群聊标题，并避免覆盖用户手工设置的会话名称；
- 修复飞书、微信移动回复中文件与文本说明的事件关联问题，避免文件任务被说明消息打断并产生多余的“已停止回复”卡片。

相关 PR：

- [PR #3260：飞书私聊标题保留完整发送者 open_id](https://github.com/netease-youdao/LobsterAI/pull/3260)
- [PR #3258：保留飞书和微信移动回复中的文件上下文](https://github.com/netease-youdao/LobsterAI/pull/3258)

**推进价值：** 提升 IM 场景下的会话可识别性、文件交付完整性和机器人交互稳定性。

### 3.4 连接器市场与授权体系扩展

连接器市场新增或更新了以下入口及流程：

- 通达信；
- 北大法宝；
- GitHub；
- Notion；
- 百度网盘；
- 协作工具；
- 更新企查查和网易邮箱连接流程。

同时调整连接器卡片、账户管理及授权状态展示，并补充 CLI 登录和连接器存储相关用例。

相关 PR：

- [PR #3255：扩展连接器市场与账户授权](https://github.com/netease-youdao/LobsterAI/pull/3255)

**推进价值：** 扩展 LobsterAI 作为个人 AI 工作台的外部服务连接能力，有利于插件和连接器生态继续增长。

### 3.5 权限交互优化

权限弹窗现在：

- 顶部集中展示风险图标、标题和说明；
- 将“暂时隐藏”移动到左下角；
- 移除与“拒绝”语义重复的关闭按钮；
- 保留“拒绝”和“仅本次允许”操作；
- 支持窄窗口下操作区换行；
- 会话选择题继续保留独立取消入口。

相关 PR：

- [PR #3259：简化权限确认操作](https://github.com/netease-youdao/LobsterAI/pull/3259)

**推进价值：** 降低高风险操作弹窗中的决策歧义，改善窄屏和英文深色模式下的可用性。

### 3.6 模型与附件体验

- 新增文本模型无法读取图片时，直接说明当前模型能力并建议切换到支持视觉的模型；
- MiniMax M3.1 Flash 已提交至默认模型列表待合并，拟支持图片输入、思考能力和 100 万上下文窗口。

相关 PR：

- [PR #3254：优化纯文本模型的图片提示](https://github.com/netease-youdao/LobsterAI/pull/3254)
- [PR #3257：新增 MiniMax M3.1 Flash 默认模型](https://github.com/netease-youdao/LobsterAI/pull/3257)

**推进价值：** 前者减少用户误操作，后者可能扩展长上下文与多模态任务的模型选择。

---

## 4. 社区热点

今日共有 **13 个 PR 更新、0 个 Issue 更新**。所有 PR 均显示 **0 条评论、0 个点赞**，因此无法按评论数或反应数识别传统意义上的“热门讨论”。

从影响范围和合并优先级看，值得关注的重点 PR 为：

1. **[PR #3263：恢复上下文压缩后的旧会话](https://github.com/netease-youdao/LobsterAI/pull/3263)**  
   涉及长会话恢复、模型切换、SQLite 状态、原生历史回读和连续发送，是今日对用户体验影响最大的修复之一。

2. **[PR #3264：压缩失败后恢复原会话](https://github.com/netease-youdao/LobsterAI/pull/3264)**  
   针对摘要失败和上下文溢出导致的会话停滞，属于核心运行链路稳定性问题。

3. **[PR #3256：移动远控迁移至 DSH runtime](https://github.com/netease-youdao/LobsterAI/pull/3256)**  
   涉及桌面端、移动端、账户隔离、历史同步和双端审批，改动面广，也是下一阶段跨端统一的重要基础。

4. **[PR #3266：账户云同步与移动远控解耦](https://github.com/netease-youdao/LobsterAI/pull/3266)**  
   直接触及账户配置迁移和旧任务归属，潜在用户诉求是减少同步开关耦合、避免历史任务无法正确关联。

5. **[PR #3255：扩展连接器市场与账户授权](https://github.com/netease-youdao/LobsterAI/pull/3255)**  
   反映生态扩展诉求：用户需要更多即插即用的外部服务，以及更清晰的授权和账户管理流程。

**背后诉求判断：** 当前社区关注点主要不是新功能讨论，而是维护者对长会话、跨端同步和 IM 文件交付等高复杂度场景的集中收敛。

---

## 5. Bug 与稳定性

今日没有新建 Issue，稳定性信息主要来自已关闭 PR。以下按潜在影响排序：

### 高严重度

#### 1. DSH 长会话压缩后无法恢复原会话

- **现象：** 原生轮次已结束，但桌面端仍将压缩摘要识别为新输入，并持续标记为“待确认”；后续发送和切换模型受阻。
- **影响：** 核心对话链路中断，可能需要新建会话或丢失上下文连续性。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3263](https://github.com/netease-youdao/LobsterAI/pull/3263)

#### 2. 压缩摘要失败或上下文溢出导致任务永久停滞

- **现象：** 摘要失败或达到输出上限后，任务停留在“上下文压缩未完成”；历史回滚还可能产生重复桌面会话。
- **影响：** 长会话和复杂任务可用性显著下降。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3264](https://github.com/netease-youdao/LobsterAI/pull/3264)

### 中严重度

#### 3. DSH 外部会话未正确回流，视图状态与运行状态不同步

- **现象：** 启动或重连时可能未补回外部 DSH 历史；从视图中止后，桌面端可能无法继续发送。
- **影响：** 跨视图和跨端会话状态不一致。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3261](https://github.com/netease-youdao/LobsterAI/pull/3261)

#### 4. 飞书、微信移动回复中的文件与说明消息关联失败

- **现象：** 文件事件和关联说明分别触发任务，导致文件任务被中断，并出现多余的停止回复卡片。
- **影响：** 文件交付不完整，IM 场景下消息噪音增加。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3258](https://github.com/netease-youdao/LobsterAI/pull/3258)

#### 5. 飞书私聊标题标识不准确

- **现象：** 私聊任务没有使用发送者完整 `open_id`，不便于复制到白名单；旧会话还可能沿用错误标题。
- **影响：** 集成配置和故障排查效率下降。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3260](https://github.com/netease-youdao/LobsterAI/pull/3260)

### 低严重度

#### 6. 插件技能仅命中时搜索结果显示异常

- **现象：** 搜索统计遗漏插件技能，可能出现空态或展示不完整。
- **影响：** 技能发现效率下降。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3261](https://github.com/netease-youdao/LobsterAI/pull/3261)

#### 7. 权限确认弹窗操作语义重复

- **现象：** “拒绝”和关闭按钮语义重叠，操作位置在不同窗口宽度下不够清晰。
- **影响：** 用户可能误操作或延缓确认。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3259](https://github.com/netease-youdao/LobsterAI/pull/3259)

#### 8. 纯文本模型收到图片时提示不够明确

- **现象：** 图片附件提示未先解释当前模型不支持读图。
- **影响：** 用户可能重复提交图片或误判任务失败。
- **修复状态：** **已有修复 PR，已关闭**
- [PR #3254](https://github.com/netease-youdao/LobsterAI/pull/3254)

---

## 6. 功能请求与路线图信号

虽然今日没有新增功能 Issue，但 PR 集合释放出以下明确路线图信号：

### 6.1 DSH 成为统一运行时底座

连续多个 PR 围绕 DSH 会话、压缩、历史、远控和审批展开，表明 DSH 正从新引擎演变为桌面端、移动端和 IM 的统一会话运行时。

下一阶段可能继续推进：

- 统一桌面端与移动端会话生命周期；
- 统一账户、Agent 和工作目录归属；
- 强化远程历史同步与断线恢复；
- 完善长上下文、模型切换和压缩后的状态一致性。

重点依据：

- [PR #3256](https://github.com/netease-youdao/LobsterAI/pull/3256)
- [PR #3263](https://github.com/netease-youdao/LobsterAI/pull/3263)
- [PR #3264](https://github.com/netease-youdao/LobsterAI/pull/3264)
- [PR #3266](https://github.com/netease-youdao/LobsterAI/pull/3266)

### 6.2 连接器与插件市场继续扩张

新增 GitHub、Notion、百度网盘、企查查、网易邮箱等连接入口，说明连接器市场是当前明确的产品增长方向。后续大概率继续补充：

- 连接器授权状态与账户管理；
- CLI 登录和连接器存储；
- DSH 对已启用连接器的统一同步；
- 企业、研究、金融与知识管理类服务集成。

重点依据：

- [PR #3255](https://github.com/netease-youdao/LobsterAI/pull/3255)

### 6.3 跨端原生文件与 IM 工作流

Release 已强调 IM 流式回复和原生文件传输，今日又修复移动回复中的文件上下文问题。该方向可能进一步扩展到：

- 桌面端和移动端文件双向传输；
- 文件变更审批；
- IM 端附件下载与上下文保留；
- 多渠道统一会话标题和消息配对。

重点依据：

- [PR #3258](https://github.com/netease-youdao/LobsterAI/pull/3258)
- [PR #3260](https://github.com/netease-youdao/LobsterAI/pull/3260)
- [2026.11.30 Release](https://github.com/netease-youdao/LobsterAI/releases)

### 6.4 MiniMax M3.1 Flash 可能进入下一版本

**PR #3257** 仍在开放状态，建议作为下一版本的近期合入候选。其计划特性包括：

- 加入 MiniMax 内置提供方默认模型列表；
- 支持图片输入；
- 支持思考模式；
- 提供 100 万上下文窗口。

链接：[PR #3257](https://github.com/netease-youdao/LobsterAI/pull/3257)

---

## 7. 用户反馈摘要

今日 **没有 Issue 评论或用户讨论数据**，因此无法直接提炼评论中的真实用户痛点、满意点或不满意点。

从已合入修复所反映的共性使用场景看，可归纳出以下间接反馈信号：

- 长会话、切换模型和上下文压缩是高频痛点，用户需要会话能够稳定续接，而不是停留在待确认或压缩未完成状态；
- 移动远控用户需要可靠的会话恢复、账户隔离和双端审批同步；
- IM 场景中，文件与说明文本必须被视为同一任务上下文，否则用户会看到中断或多余停止卡片；
- 权限审批需要更清晰的风险层级和操作语义，尤其在窄窗口环境下；
- 插件和连接器用户需要更完整的搜索结果及统一授权体验。

以上属于**从修复方向推断的需求**，不等同于用户评论的直接反馈。相关依据：

- [PR #3263](https://github.com/netease-youdao/LobsterAI/pull/3263)
- [PR #3264](https://github.com/netease-youdao/LobsterAI/pull/3264)
- [PR #3256](https://github.com/netease-youdao/LobsterAI/pull/3256)
- [PR #3258](https://github.com/netease-youdao/LobsterAI/pull/3258)
- [PR #3259](https://github.com/netease-youdao/LobsterAI/pull/3259)
- [PR #3261](https://github.com/netease-youdao/LobsterAI/pull/3261)

---

## 8. 待处理积压

### 8.1 当前开放 PR

今日唯一待处理 PR：

- **[PR #3257：MiniMax 提供方新增 MiniMax M3.1 Flash 默认模型](https://github.com/netease-youdao/LobsterAI/pull/3257)**  
  当前状态：**OPEN**  
  建议关注：模型标识、100 万上下文能力、图片输入和思考模式是否已通过完整回归；确认是否纳入下一版本。

### 8.2 长期积压情况

- 今日没有长期未响应 Issue；
- 今日没有其他开放 PR，因此无法识别历史长期积压项；
- 不宜仅凭单日数据判断仓库整体积压趋势。

### 8.3 维护建议

1. **优先验收 DSH 长会话恢复链路**  
   对旧 SQLite 会话、压缩失败、上下文溢出、模型切换和冷启动建立持续回归用例：
   - [PR #3263](https://github.com/netease-youdao/LobsterAI/pull/3263)
   - [PR #3264](https://github.com/netease-youdao/LobsterAI/pull/3264)

2. **关注云同步配置迁移兼容性**  
   确保老用户升级后不会因 `remoteControlEnabled` 到 `cloudSyncEnabled` 的变化出现意外同步或任务归属错误：
   - [PR #3266](https://github.com/netease-youdao/LobsterAI/pull/3266)

3. **补齐 IM 消息配对回归覆盖**  
   对飞书、微信的文件先发、说明先发、重复发送、超时及跨账号场景进行验证：
   - [PR #3258](https://github.com/netease-youdao/LobsterAI/pull/3258)

4. **推动剩余模型 PR 明确合入窗口**  
   对 [PR #3257](https://github.com/netease-youdao/LobsterAI/pull/3257) 明确是否进入下一版本，避免默认模型列表与 provider 常量长期不一致。

---

## 总体健康度结论

**健康度：良好偏高。**

LobsterAI 今日呈现“**版本发布 + 核心稳定性收敛 + 跨端架构统一 + 生态继续扩张**”的节奏。12 个 PR 已完成收敛，DSH 长会话、移动远控和 IM 文件交付等高风险路径得到集中修复；连接器市场、权限交互和模型支持继续推进。

主要风险在于：今日缺少 Issue、评论和用户反应数据，公开社区反馈不足，无法从单日数据确认新版本在真实用户环境中的满意度。建议下一日报重点跟踪 DSH 恢复问题的复现率、远控同步投诉，以及 [PR #3257](https://github.com/netease-youdao/LobsterAI/pull/3257) 的合入进展。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**日报日期：2026-12-01**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**  
**项目地址：** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)

---

## 1. 今日速览

- 过去 24 小时共更新 **7 条 Issues**，其中 **6 条仍开放、1 条已关闭**；更新 **36 条 PR**，其中 **26 条待合并、10 条已合并或关闭**，整体处于高强度开发状态。
- 今日问题集中在 **Code Mode 上下文泄漏、插件热重载失效、纯工具调用未被执行、决策模型配置不兼容、图片请求重试异常** 等关键执行链路，显示核心稳定性仍有待加强。
- PR 侧推进了多项修复与能力建设，覆盖 **飞书/QQ 重连、控制台定时任务、插件主题、录制回放、结构化输出、模型发现及附件预览**。
- **今日无新版本发布**；同时多项插件发布版本号调整和统一发布失败修复已关闭，说明发布流程正在快速迭代，但正式可用版本尚未同步发布。
- 综合活跃度、项目推进量与缺陷密度判断：项目处于 **高活跃、较高风险** 状态。功能开发覆盖面广，但多个核心执行问题可能影响插件、工具调用和模型配置等关键体验。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此暂无正式版本更新说明、破坏性变更或迁移指南。

需要关注两项与发布相关的已关闭 PR：

- [#9003](https://github.com/agentscope-ai/QwenPaw/pull/9003)：跟进此前统一发布失败，提升部分插件的 channel 与 harness 发布版本。
- [#9001](https://github.com/agentscope-ai/QwenPaw/pull/9001)：为发生变更的发布产物提升插件版本号。

这意味着插件包内容和版本元数据正在调整，但用户仍需等待后续正式 Release 或插件市场更新。

---

## 3. 项目进展

### 3.1 核心执行与工具链修复

- [#9006](https://github.com/agentscope-ai/QwenPaw/pull/9006)  
  **已关闭**。修复过期的 `_execution_toolkit` 上下文变量劫持其他工具分发的问题。该 PR 是 [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) 中 `run_code` 抛出 `ToolNotFoundError` 的直接修复路径，强化了 Code Mode 工具路由隔离。

- [#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911)  
  **待合并**。为工具调用参数强制转换增加 `allOf` JSON Schema 支持，避免包含 `allOf` 的字符串约束无法正确执行字符串转换。

- [#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)  
  **待合并**。模型响应解析不再把首个空文本块误判为有效答案，提升结构化响应的稳健性。

### 3.2 渠道连接与消息渲染

- [#9007](https://github.com/agentscope-ai/QwenPaw/pull/9007)  
  **已关闭**。修复飞书 Socket 清理异常后无法重新连接的问题，并改善首次贡献者参与路径。

- [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963)  
  **待合并**。修复 QQ WebSocket 或心跳清理异常导致重连永久停止的问题，避免插件仍显示 `ready`、实际消息线程却已退出的“假在线”状态。

- [#9000](https://github.com/agentscope-ai/QwenPaw/pull/9000)  
  **已关闭**。让 Steer 消息中的附件能够复用现有预览接口，正确解析图片、音频、视频和文件。

- [#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945)  
  **已关闭**。修复飞书表格卡片把代码块内以 `|` 开头的行误识别为表格、标题内容的问题。

### 3.3 控制台、插件与配置体验

- [#9008](https://github.com/agentscope-ai/QwenPaw/pull/9008)  
  **待合并**。为记忆调度新增“每小时”预设，支持配置 0–59 分钟，并保留已有每小时 Cron 表达式中的分钟设置。

- [#8982](https://github.com/agentscope-ai/QwenPaw/pull/8982)  
  **待合并**。修复 Tauri Desktop 中“发布插件”按钮无效的问题，改为通过 `openExternalLink` 打开插件发布平台。

- [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)  
  **待合并**。OpenAI 兼容接口的模型发现逻辑新增对 `max_input_tokens` 的支持，补齐上下文窗口识别能力。

- [#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)  
  **待修复**。Web UI 允许选择任意 decision-model provider，但后端解析器仅允许 `typesafe` 和 `qwenpaw-local`，导致 JEV 等配置静默退化为 fail-closed 审批。

### 3.4 Creator 与结构化输出健壮性

以下 PR 均在集中修复 Creator/Video Memory 的输入校验和 JSON 提取问题：

- [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)：校验平衡 JSON 候选，避免从说明文字或不合法片段中提取错误 JSON。
- [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)：扫描最长有效 JSON，减少尾随括号或说明文字造成的解析失败。
- [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)：将根级 themes 强制转换为字符串，并处理合并图谱时的空值。
- [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)：限制合并后短尾片段的长度，避免超过最大场景时长。
- [#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)：按 RFC 6901 校验 JSON Pointer 数组索引，避免负索引或非法 token 写入错误元素。

### 3.5 整体推进判断

今日至少确认了以下方向的实质推进：

- **Code Mode 工具分发隔离**
- **飞书与 QQ 渠道重连恢复**
- **结构化输出和 JSON Schema 兼容性**
- **控制台定时任务与附件预览**
- **插件发布、桌面端跳转与插件包版本**
- **模型上下文窗口发现**
- **Creator/Video Memory 数据处理健壮性**

其中多项仍处于待合并状态，因此“代码层面推进明显”，但对稳定用户的实际收益要等合并、测试和发布后才能确认。

---

## 4. 社区热点

### 4.1 Issues

#### [#338：建议添加 Webhook 功能](https://github.com/agentscope-ai/QwenPaw/issues/338)

- **评论数：10**，为今日评论最活跃 Issue。
- **状态：** 开放
- **标签：** enhancement、good first issue
- **核心诉求：** 支持外部软件向 QwenPaw 发送消息，并由 QwenPaw 调用外部接口或异步查询；期望获得一个 key，用于后续查询处理结果。

**诉求分析：**

用户希望 QwenPaw 从纯聊天入口升级为可集成的自动化节点，核心需求包括：

1. 外部系统触发任务；
2. 请求与结果关联；
3. 异步状态查询；
4. 外部回调或结果拉取。

这一需求与现有插件生态方向一致，技术上也可能通过插件 API 或现有渠道抽象实现。若近期没有直接对应的 Webhook PR，建议继续作为插件扩展点或独立集成能力评估。

#### [#8954：Code Mode 子 Agent 继承父级执行上下文](https://github.com/agentscope-ai/QwenPaw/issues/8954)

- **评论数：4**
- **状态：** 开放
- **核心问题：** 子 Agent 继承父级 `_execution_toolkit`，导致 `run_code` 报 `ToolNotFoundError`。

虽然 [#9006](https://github.com/agentscope-ai/QwenPaw/pull/9006) 已关闭并直接处理相关机制，但 Issue 仍保持开放，可能仍需补充回归测试、确认子 Agent 工具注册流程，或等待 PR 实际合入后再关闭。

#### [#8629：超大历史图片被重复发送](https://github.com/agentscope-ai/QwenPaw/issues/8629)

- **评论数：2**
- **状态：** 开放
- **核心问题：** 当前媒体因尺寸或像素限制被服务商标记为请求级错误后，历史图片仍在每次模型调用中重复发送；重试提示还保留误导性的 “Image loaded” 文本。

这会同时造成：

- 不必要的 Token、带宽和请求体开销；
- 同一失败持续放大；
- 用户误以为图片已成功载入；
- 对图像密集型工作流影响明显。

当前所列 PR 中未见明确对应的完整修复，应重点跟进。

### 4.2 Pull Requests

#### [#8787：向插件主题暴露语义颜色角色](https://github.com/agentscope-ai/QwenPaw/pull/8787)

- **状态：** 待合并，Under Review
- **规模：** XXXL
- **热度特征：** 评论字段未提供明确数值，但该 PR 自 11 月 17 日持续更新，是展示列表中存续时间较长的 PR。
- **目标：** 在基础 `bg`、`surface`、`surface-raised`、`border`、`text`、`text-secondary` 之外，暴露更完整的语义颜色体系，使插件主题能够覆盖成功、警告、错误、强调及状态色等视觉语义。

**背后的诉求：**

插件主题目前只能控制页面框架，难以统一告警、成功、交互状态等组件样式。该 PR 对插件 UI 一致性和第三方主题生态具有较长期价值，但 XXXL 规模也意味着审查和回归成本较高。

#### [#7798：新增可复用 Record & Replay 工作流](https://github.com/agentscope-ai/QwenPaw/pull/7798)

- **状态：** 待合并
- **规模：** XXXL
- **目标：** 为 macOS 14+ 提供可独立安装的 Record & Replay 插件，包含聊天控制、后端及兼容 Apple Silicon 和 Intel 的通用 `QwenPaw Recorder.app`。

**背后的诉求：**

用户希望能够记录 Agent 执行过程、回放调试流程，并将其沉淀为可复用工作流。这类能力对 Agent 调试、行为回归测试和任务模板化非常重要。由于 PR 体量较大且长期开放，建议维护者明确拆分合并路径。

---

## 5. Bug 与稳定性

### 严重

#### 1. 纯工具调用被当作普通文本发送，工具根本未执行  
[#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)

- 今日新开。
- 当 Agent 回复只包含 tool-call block、没有文本时，系统未识别工具调用，而是把原始标记发送到聊天渠道。
- **影响：** 自动化流程可能被中断，模型意图与实际执行不一致。
- **严重程度：高。** 这是 Agent 核心执行语义错误，且当前没有明确对应的已关闭 fix PR。
- **建议：** 优先检查工具调用消息块的判别、序列化和渠道分发顺序，并增加“仅工具调用”“工具调用+文本”“纯文本”三组回归测试。

#### 2. 决策模型 provider 配置前后端不一致  
[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)

- 今日新开。
- UI 接受任意 provider，后端仅允许两个硬编码 provider；JEV 等配置会静默退化为 fail-closed 审批。
- **影响：** 审批流程可能意外阻断，UI 成功保存不代表运行配置有效。
- **严重程度：高。** 涉及审批安全和可用性，且故障表现具有误导性。
- **修复 PR：** 当前列表中未发现明确对应 PR。

### 较高

#### 3. 插件热重载后，本轮剩余工具调用全部失效  
[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)

- 今日新开。
- 强制安装或卸载后重新安装插件时，插件 generation 被判定为非活动状态；插件工具在当前轮次持续失败，直到下一轮才恢复。
- **影响：** 插件更新流程打断当前任务，尤其影响开发、调试和自动化执行。
- **严重程度：中高。**
- **修复 PR：** 当前所列 PR 中未见明确对应项。

#### 4. Code Mode 子 Agent 泄漏父级执行上下文  
[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954)

- **影响：** 子 Agent 创建成功但 `run_code` 无法执行。
- **严重程度：中高。** 会直接破坏多 Agent 和 Code Mode 组合工作流。
- **已有修复：**
  - [#9006](https://github.com/agentscope-ai/QwenPaw/pull/9006)，已关闭，针对上下文劫持机制的修复。
- **注意：** 需确认 PR 合入、完整测试通过后再关闭 Issue，并验证其他工具不会被错误分发。

#### 5. 历史图片被重复发送且重试提示误导  
[#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629)

- **影响：** 请求体和 Token 持续膨胀，图片拒绝无法被正确降级。
- **严重程度：中。**
- **修复 PR：** 当前列表中未发现明确对应项。

### 中等

#### 6. 飞书表格卡片误解析代码块  
[#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945)

- **状态：** 已关闭。
- 代码块中的 `|` 行被当作表格，标题也会被错误识别。
- **严重程度：中。** 主要影响飞书消息展示。
- **相关修复：** Issue 已关闭，当前列表未展示对应 PR。

### 低至中等

#### 7. QR 登录状态误判  
[#8999](https://github.com/agentscope-ai/QwenPaw/pull/8999)

- **状态：** 已关闭。
- 过期或取消的 QR 登录请求返回 `401` 后，被错误解释为账户退出，造成登录按钮和已保存账户名同时出现。
- **严重程度：低至中。** 主要影响登录界面状态一致性。

---

## 6. 功能请求与路线图信号

### 6.1 Webhook 与外部系统集成

**来源：** [#338](https://github.com/agentscope-ai/QwenPaw/issues/338)

这是今日最明确的产品扩展需求。可能的产品形态包括：

- HTTP 触发接口；
- 请求 ID/key 查询状态；
- 异步执行结果；
- Webhook 回调；
- 签名与鉴权。

当前没有直接对应的公开 PR，但项目已有成熟插件体系，该能力有机会先以独立插件或插件 API 扩展实现。若进入核心路线，建议优先明确鉴权、幂等、结果保留周期和回调重试策略。

### 6.2 每小时记忆调度

**来源：** [#9008](https://github.com/agentscope-ai/QwenPaw/pull/9008)

新增每小时记忆调度预设，属于已在推进中的明确路线。其信号是：

- 记忆调度从高级 Cron 配置向常用预设下沉；
- 降低普通用户配置定时任务的门槛；
- 支持切换预设时保留分钟值，减少配置损失。

若合并并通过测试，有望成为近期用户可直接感知的小版本功能。

### 6.3 插件主题语义化

**来源：** [#8787](https://github.com/agentscope-ai/QwenPaw/pull/8787)

该项目表明插件主题体系正从基础页面颜色扩展到语义颜色角色。后续可能形成：

- 成功、警告、错误和信息状态色；
- 插件与宿主 UI 的主题一致性；
- 更完整的主题 API 和设计令牌体系。

考虑到该 PR 为 XXXL，建议拆分为多个小批次审查，降低合入阻塞风险。

### 6.4 Record & Replay

**来源：** [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798)

这是面向高级用户的 Agent 调试与工作流能力，可能推动项目从“执行助手”向“可观察、可回放、可复用的 Agent 平台”演进。其潜在后续方向包括：

- 会话录制；
- 工具调用轨迹回放；
- 回归测试；
- 录制内容转工作流；
- 跨 Apple Silicon/Intel 的原生应用交付。

### 6.5 Prompt Link 预填新会话

**来源：** [#8998](https://github.com/agentscope-ai/QwenPaw/pull/8998)

PR 尝试支持从 Prompt 链接预填新聊天草稿。该能力若成熟，可用于：

- 分享可复现提示词；
- 从文档或模板启动任务；
- 降低社区模板使用门槛。

不过当前 PR 描述仍包含模板占位内容，成熟度和可合并性需要进一步确认。

---

## 7. 用户反馈摘要

### 真实使用场景

1. **外部业务系统调用 QwenPaw**  
   用户希望在自己的软件中向 QwenPaw 发消息，等待 Agent 处理后通过 key 查询结果，或由 Agent 回调业务接口。这说明用户已将 QwenPaw 视为可嵌入的自动化服务，而不仅是桌面聊天工具。  
   来源：[#338](https://github.com/agentscope-ai/QwenPaw/issues/338)

2. **Code Mode 与子 Agent 组合开发**  
   用户在 Code Mode 会话中创建子 Agent，实际遇到 `run_code` 不可用，说明高级用户已经在组合多 Agent 与代码执行工具。  
   来源：[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954)

3. **图像密集型模型请求**  
   用户反馈超大历史图片因服务商的尺寸或像素限制被拒绝后仍反复发送，表明图片、对话历史和多模型调用组合是实际使用中的常见场景。  
   来源：[#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629)

4. **插件热重载与开发调试**  
   用户在强制安装、卸载重装插件后遭遇当前轮次工具全部失效，说明插件开发者需要高频热更新调试。  
   来源：[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)

5. **纯工具调用的 Agent 自动化流程**  
   用户遇到只返回工具调用时未执行而是显示原始标记，直接影响无人值守和自动化交互。  
   来源：[#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)

### 满意点与积极信号

- 飞书表格代码块渲染问题已获得处理并关闭，说明渠道细节问题能够快速获得反馈。  
  来源：[#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945)
- Webhook 提议获得 **10 条评论**，表明该需求有较高社区共识，而非单一用户的偶发诉求。  
  来源：[#338](https://github.com/agentscope-ai/QwenPaw/issues/338)
- 今日新增多条首次贡献者 PR，表明外部参与持续增加。  
  示例：[#9007](https://github.com/agentscope-ai/QwenPaw/pull/9007)

### 不满意点与共性痛点

- **配置成功但运行时静默降级**，用户难以区分真正生效的模型、provider 与审批策略。  
  来源：[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)
- **错误状态与实际能力不一致**，包括空文本抢占答案、纯工具调用被降级成文本、插件 generation 与工具可用性不一致。  
  来源：[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)、[#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)、[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005)
- **连接线程表面在线、实际停止工作**，飞书和 QQ 均出现清理异常阻断重连的相似模式，暴露出渠道生命周期管理的共性风险。  
  来源：[#9007](https://github.com/agentscope-ai/QwenPaw/pull/9007)、[#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963)

---

## 8. 待处理积压

### 8.1 优先处理的核心开放 Issue

1. **[#9004：纯工具调用未执行](https://github.com/agentscope-ai/QwenPaw/issues/9004)**  
   核心执行语义错误，暂无明确 fix PR，应优先处理。

2. **[#9002：decision-model provider 前后端不一致](https://github.com/agentscope-ai/QwenPaw/issues/9002)**  
   涉及审批降级和安全语义，建议明确 provider 校验策略，并让 UI 与后端共用同一解析逻辑。

3. **[#9005：插件热重载后当前轮次工具不可用](https://github.com/agentscope-ai/QwenPaw/issues/9005)**  
   新开且直接影响插件开发体验，建议确认是否已有尚未公开的修复，并补充 generation 切换测试。

4. **[#8629：超大历史图片重复发送](https://github.com/agentscope-ai/QwenPaw/issues/8629)**  
   自 11 月 8 日创建并持续更新，至今仍开放；建议检查是否已有部分缓解，并明确历史媒体淘汰策略。

5. **[#8954：Code Mode 子 Agent 上下文泄漏](https://github.com/agentscope-ai/QwenPaw/issues/8954)**  
   已有 [#9006](https://github.com/agentscope-ai/QwenPaw/pull/9006) 对应修复，但 Issue 尚未关闭，应推动 PR 合入、回归验证和 Issue 收尾。

### 8.2 长期开放的重要 PR

1. **[#8787：插件主题语义颜色角色](https://github.com/agentscope-ai/QwenPaw/pull/8787)**  
   自 11 月 17 日持续更新，XXXL 规模，建议拆分 API 设计、实现、文档与测试，降低审查难度。

2. **[#7798：Record & Replay](https://github.com/agentscope-ai/QwenPaw/pull/7798)**  
   自 9 月 16 日开放，功能价值高但改动面大。建议明确后端协议、桌面应用分发、权限与隐私策略，并考虑分阶段合入。

3. **[#8963：QQ 重连修复](https://github.com/agentscope-ai/QwenPaw/pull/8963)**  
   自 11 月 27 日开放，已进入待合并状态，应尽快完成审查，避免渠道长期处于不可恢复状态。

4. **[#8974：模型发现支持 `max_input_tokens`](https://github.com/agentscope-ai/QwenPaw/pull/8974)**  
   自 11 月 29 日开放，改动小但直接影响 OpenAI 兼容服务的上下文配置识别，适合优先合入。

5. **[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)、[#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)、[#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)、[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)、[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)**  
   Creator 与 Video Memory 修复已形成较明显的集中维护批次，建议统一回归 Creator 的结构化输出、JSON Pointer 和视频分段流程，避免多个相关 PR 长时间分散停留。

---

## 项目健康度结论

**健康度评级：中高，但存在短期稳定性风险。**

- **活跃度：高。** 24 小时内 36 条 PR 更新、7 条 Issue 更新，且出现首次贡献者和多项跨模块功能开发。
- **推进效率：较高。** 已关闭 PR 覆盖 Code Mode、飞书、QR 登录、插件版本与控制台附件等实际用户链路。
- **稳定性：中等。** 今日新报问题集中在 Agent 工具执行、插件生命周期、配置解析和媒体重试等核心路径。
- **发布节奏：偏慢。** 今日无 Release，插件版本调整虽已完成，但用户尚未获得新的正式发布产物。
- **社区信号：积极。** Webhook 需求获得高讨论度；插件主题、Record & Replay 等大型能力表明项目正在向可扩展、可观察和可集成的 Agent 平台演进。

**维护建议：** 下一阶段优先合并并验证 [#9006](https://github.com/agentscope-ai/QwenPaw/pull/9006)、[#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963) 等稳定性修复，同时为 [#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004)、[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002)、[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) 建立明确修复 PR；之后再推进大型功能 PR 的拆分与发布。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日报日期：2026-12-01**  
**数据范围：过去 24 小时**  
**项目地址：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. 今日速览

过去 24 小时共出现 **50 条 Issue 更新**和 **50 条 PR 更新**，其中 Issue 保持活跃或新开状态 43 条、关闭 7 条；PR 待合并 26 条、合并或关闭 24 条，另有 **2 个 canary 版本发布**。  
当前开发重心明显落在 **Gateway/会话状态、模型认证与凭据轮换、桌面端连接稳定性、Windows 兼容性以及插件体系扩展** 等方向。  
社区活跃度高，但高价值问题仍较分散：既有长期 RFC 和架构追踪项，也有当天新出现的会话丢失、心跳不触发及内存工具接口问题。  
整体可判断为 **“高吞吐开发中、稳定性风险中等偏高”**：修复覆盖面广，但 Gateway、跨平台启动链路和会话持久化仍是近期最集中的风险源。

---

## 2. 版本发布

### canary.20261201T024413Z-v0.23.5

- **发布时间：** 2026-12-01
- **版本类型：** v0.23.5 canary
- **版本链接：** [GitHub Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261201T024413Z-v0.23.5)

该版本以 `v0.23.5` 为基础，发布说明提供 Hermes Desktop 的 macOS Apple Silicon 等构建产物。当前数据未包含更细粒度的 changelog，因此无法从所给摘要确认具体新增功能或破坏性变更。

### canary.20261130T232922Z-v0.23.5

- **发布时间：** 2026-11-30
- **版本类型：** v0.23.5 canary
- **版本链接：** [GitHub Release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261130T232922Z-v0.23.5)

这是进入 12 月 1 日统计窗口的上一轮 canary，同样以 v0.23.5 为基线，并提供 Hermes Desktop 构建下载。

### 发布观察

- 两个 canary 在约数小时内连续生成，表明当前分支发布和回归验证频率较高。
- 今日多项待合并修复涉及 **认证轮换、Gateway 端口发布、会话恢复、WhatsApp 消息镜像、工具参数设计** 等关键路径；合并后预计仍需后续 canary 验证。
- 所给数据没有明确列出数据库迁移、配置格式变化或强制升级步骤，暂不能认定存在新的破坏性变更。

---

## 3. 项目进展

### 3.1 认证与模型容错能力继续补强

- [#162439](https://github.com/NousResearch/hermes-agent/pull/162439) 修复 Anthropic 凭据被撤销后未及时切换的问题，并将代理转发连接失败与真实认证失败区分开，避免错误禁用可用凭据。
- [#131039](https://github.com/NousResearch/hermes-agent/pull/131039) 将 xAI、Google 无效 API Key 的 HTTP 400 归类为认证错误，以触发凭据轮换；同时把 DeepInfra、HF-TGI 的上下文溢出错误改为触发压缩流程。
- [#162465](https://github.com/NousResearch/hermes-agent/pull/162465) 针对 Qwen 已关闭 OAuth 登录的情况，移除无效的“重新登录”引导，改为提示用户通过 `hermes model` 选择 API Key Provider。
- [#157110](https://github.com/NousResearch/hermes-agent/pull/157110) 修复 Vercel Sandbox 后端因 SDK `Resources` 导入错误而完全不可用的问题。

**推进价值：** 这些改动共同提升了多 Provider 环境下的故障切换能力，减少“明明是 Key 失效，却被误判为格式错误”或“已撤销 Token 持续重试十分钟”的问题。

### 3.2 Gateway、会话恢复和消息路由修复

- [#162486](https://github.com/NousResearch/hermes-agent/pull/162486) 避免向 Electron Renderer 发布 Chromium 拒绝拨号的临时端口，修复健康 Gateway 被桌面端判定为无法连接的问题。
- [#162483](https://github.com/NousResearch/hermes-agent/pull/162483) 在恢复会话前检查其他 profile 的会话存储，避免把其他 profile 的真实会话物化为当前 profile 下的空记录。
- [#162481](https://github.com/NousResearch/hermes-agent/pull/162481) 修复 WhatsApp 按电话号码发送时，消息已送达但投递镜像未写入联系人 LID 会话的问题。
- [#162341](https://github.com/NousResearch/hermes-agent/issues/162341) 报告了已保存心跳因缺少 routing entry 而永远不恢复的问题，属于 Gateway 调度链路的直接缺口。
- [#149248](https://github.com/NousResearch/hermes-agent/issues/149248) 报告后台任务完成后未向用户交还结果，且在 live subscriber handback 场景中可能丢失交付。

**推进价值：** 项目正在补齐“后台工作—路由—会话—用户通知”的完整闭环，但相关问题仍分散在多个入口，提示 Gateway 状态机可能需要更高层级的回归测试。

### 3.3 工具协议与插件生态继续演进

- [#162428](https://github.com/NousResearch/hermes-agent/pull/162428) 已关闭：让 `patch` 工具根据参数自动判断查找替换或 V4A Patch 格式，并移除显式 `mode`；OpenAI 系列模型所见 Schema 减少 73 tokens，其他模型 Schema 保持不变。
- [#162278](https://github.com/NousResearch/hermes-agent/issues/162278) 指出 memory 工具的删除式 patch 调用缺乏可发现且一致的参数形态，与上一 PR 的工具参数简化方向直接相关。
- [#131720](https://github.com/NousResearch/hermes-agent/pull/131720) 修复 `skill_manage` 因工具搜索延迟而未进入模型可见工具集时，技能审查不再自动触发的问题。
- [#159642](https://github.com/NousResearch/hermes-agent/pull/159642) 将 byparr-tools 0.2.2 加入插件目录。
- [#162075](https://github.com/NousResearch/hermes-agent/pull/162075) 添加 Advanced Kanban、Advanced Clarify、Advanced Skill Review 等插件目录项。
- [#143698](https://github.com/NousResearch/hermes-agent/pull/143698) 更新 Together AI Provider 插件，改用社区维护版本并适配当前 API。

**推进价值：** 工具 Schema 更精简、插件安装入口更丰富；同时暴露出工具协议缺少统一“能力发现”问题，未来需要进一步规范参数描述和错误反馈。

### 3.4 桌面端重构与可用性改进

- [#152168](https://github.com/NousResearch/hermes-agent/pull/152168) 引入重新设计的 Agent Workspace，并提供切换回经典界面的恢复路径，降低大规模 UI 重构对现有用户的直接冲击。
- [#162482](https://github.com/NousResearch/hermes-agent/pull/162482) 清理辅助客户端中仅供测试或文档使用的遗留命名，完成 Provider 请求层重构计划的一个小步骤。
- [#158872](https://github.com/NousResearch/hermes-agent/issues/158872) 报告 Capabilities 搜索每次按键都同步过滤 10.5 万条技能目录，造成桌面端输入卡顿。
- [#143446](https://github.com/NousResearch/hermes-agent/issues/143446) 报告 Gateway WebSocket 以 1006 异常断开后不自动重连，必须重启应用。

**推进价值：** 桌面端正在从“聊天壳”向完整工作空间演进，但连接韧性、大目录性能与会话渲染仍是影响日常体验的三项关键短板。

---

## 4. 社区热点

### 4.1 高热度 Issues

1. **[#143379 — Doc-Chain Substrate 网络：读取、治理与压缩](https://github.com/NousResearch/hermes-agent/issues/143379)**  
   - **103 条评论**，为今日最活跃议题。  
   - 核心诉求是建立可跨会话压缩持续保留、带来源和治理规则的文档链，使 Agent 能重新读取历史资料，而不是要求用户重复提供背景。  
   - 这是长期架构 RFC，直接关系记忆系统、上下文压缩、审计和可追溯性，是当前社区最具战略影响的需求。

2. **[#137287 — Desktop 会话记录随机重复、乱序或丢消息](https://github.com/NousResearch/hermes-agent/issues/137287)**  
   - **20 条评论、1 个赞**。  
   - 用户反映会话内容可能重复、散落、错序或直接消失，属于数据可信度问题，会影响长对话复盘与工作成果保存。

3. **[#149248 — 后台工作无法完成后主动反馈用户](https://github.com/NousResearch/hermes-agent/issues/149248)**  
   - **7 条评论**。  
   - 用户长期任务经常“做完了但没有回来汇报”，必须人工追问，直接削弱委托 Agent 的可信度。

4. **[#7273 — 运行时 `reasoning_effort` 工具](https://github.com/NousResearch/hermes-agent/issues/7273)**  
   - **7 条评论、9 个赞**。  
   - 用户希望在会话中动态调整推理强度，而非只能使用用户侧斜杠命令或修改配置；有利于在质量、速度和成本之间实时权衡。

5. **[#147573 — 移动端将 cron bot-chat 投递渲染成用户消息](https://github.com/NousResearch/hermes-agent/issues/147573)**  
   - **6 条评论、2 个赞**。  
   - 反映消息角色与显示语义不一致，可能让用户误以为系统或自己发送了内部通知。

### 4.2 高热度 PR

1. **[#131039 — 无效 Key 轮换及上下文溢出压缩分类](https://github.com/NousResearch/hermes-agent/pull/131039)**  
   - 虽无评论，但直接覆盖 Gemini、xAI、DeepInfra、HF-TGI 等 Provider，是今日影响面最广的可靠性修复之一。

2. **[#162486 — 修复 Gateway 临时端口发布](https://github.com/NousResearch/hermes-agent/pull/162486)**  
   - 面向 Desktop 与 Gateway 的基础连接链路；虽然刚创建，但与多个桌面端连接问题高度相关。

3. **[#152168 — 桌面端 Agent Workspace 重构](https://github.com/NousResearch/hermes-agent/pull/152168)**  
   - 涉及桌面端、共享 Web Workspace、设置和经典界面回退，是今日产品方向影响最大的 UI 变更。

4. **[#162439 — Anthropic 撤销 Token 快速故障转移](https://github.com/NousResearch/hermes-agent/pull/162439)**  
   - 重点解决无效 Token 被持续重试的问题，可明显改善 Agent 在多 Key 或备用 Provider 环境下的恢复时间。

5. **[#162428 — 简化 patch 工具参数](https://github.com/NousResearch/hermes-agent/pull/162428)**  
   - 已关闭，Schema 更小且兼容现有调用方式；但关闭前是否已合并不明确，需关注其最终落点和是否由替代 PR 接管。

---

## 5. Bug 与稳定性

### P1 / 高严重度

- **[#157356 — Windows Gateway 因 `whoami.exe` 解析到 Git coreutils 而无法验证服务身份](https://github.com/NousResearch/hermes-agent/issues/157356)**  
  - **状态：已关闭。** 关机或断电后 Desktop 无法启动 Gateway。属于启动阻断问题；所给数据未显示明确对应 fix PR。

- **[#149585 — FTS5 trigram 错误被误判为 StateDb 结构性损坏](https://github.com/NousResearch/hermes-agent/issues/149585)**  
  - **状态：已关闭。** 基础表完整性正常，但 FTS 派生索引异常导致 Gateway 隔离数据库并拒绝写入约 22 小时，所有回复和 cron 失败。修复应区分“结构损坏”与“FTS 索引损坏”。

- **[#121290 — Copilot ACP 认证提示引用未实现的命令](https://github.com/NousResearch/hermes-agent/issues/121290)**  
  - **状态：已关闭。** 错误指引用户执行尚未实现的 OAuth 注册命令，属于认证恢复链路缺陷。

### P2 / 中高严重度

- **[#137287 — Desktop 会话记录重复、乱序或丢失](https://github.com/NousResearch/hermes-agent/issues/137287)**  
  - **Fix PR：未见明确对应项。** 影响会话完整性，优先级应高于普通 UI 缺陷。

- **[#149248 — 后台任务完成通知丢失](https://github.com/NousResearch/hermes-agent/issues/149248)**  
  - **Fix PR：未见明确对应项。** 与 [#162341](https://github.com/NousResearch/hermes-agent/issues/162341) 同属异步任务交付链路，建议合并排查。

- **[#147573 — Mobile cron 通知被显示为用户消息](https://github.com/NousResearch/hermes-agent/issues/147573)**  
  - **Fix PR：未见明确对应项。**

- **[#150056 — Desktop 压缩会话后 Bot Chat 持续 admission conflict](https://github.com/NousResearch/hermes-agent/issues/150056)**  
  - **Fix PR：未见明确对应项。** 已持续数小时阻塞消息交付。

- **[#148461 — Windows Gateway 自启动看不到 `pm install --extra` 安装的扩展](https://github.com/NousResearch/hermes-agent/issues/148461)**  
  - **Fix PR：未见明确对应项。** ElevenLabs、Premium TTS 等扩展即使安装成功也可能在自启动环境中不可见。

- **[#155461 — borrowed-root 重启到裸 tools Python 并因 `-I` 丢失 site-packages](https://github.com/NousResearch/hermes-agent/issues/155461)**  
  - **Fix PR：未见明确对应项。**

- **[#156507 — Windows MSYS2 包装脚本超过约 8KB 后静默吞掉全部输出](https://github.com/NousResearch/hermes-agent/issues/156507)**  
  - **Fix PR：未见明确对应项。** `terminal`、`read_file`、`search_files` 均可能返回空结果且退出码为 0，属于危险的静默失败。

- **[#161869 — 模型或凭据解析失败时 Gateway 丢弃入站消息](https://github.com/NousResearch/hermes-agent/issues/161869)**  
  - **Fix PR：未见明确对应项。** 请求甚至没有生成 `state.db` 记录，用户无法恢复或追踪。

- **[#150942 — Gemini 无效 Key 不触发凭据轮换](https://github.com/NousResearch/hermes-agent/issues/150942)**  
  - **已有 fix PR： [#131039](https://github.com/NousResearch/hermes-agent/pull/131039)。**

- **[#143446 — Desktop Gateway WebSocket 1006 断开后不重连](https://github.com/NousResearch/hermes-agent/issues/143446)**  
  - **Fix PR：未见明确对应项。** [#162486](https://github.com/NousResearch/hermes-agent/pull/162486) 解决端口发布问题，但不等同于断线重连机制。

- **[#140046 — Desktop MCP OAuth 拒绝已固定回调地址](https://github.com/NousResearch/hermes-agent/issues/140046)**  
  - **Fix PR：未见明确对应项。**

- **[#121285 — MCP tools/call 的 HTTP 401 无法进入认证恢复流程](https://github.com/NousResearch/hermes-agent/issues/121285)**  
  - **Fix PR：未见明确对应项。**

### P2/P3 性能与可用性问题

- **[#158872 — 10.5 万条技能目录搜索无防抖且阻塞主线程](https://github.com/NousResearch/hermes-agent/issues/158872)**  
  - **Fix PR：未见明确对应项。** 建议采用输入防抖、后台索引和增量过滤。

- **[#88192 — Ghostty/Wayland 下 TUI 图片粘贴快捷键无效](https://github.com/NousResearch/hermes-agent/issues/88192)**  
  - **Fix PR：未见明确对应项。** `/paste` 可用，说明主要是快捷键事件映射问题。

- **[#159884 — Desktop over SSH 的主 Profile 缺少模型 Provider 插件](https://github.com/NousResearch/hermes-agent/issues/159884)**  
  - **Fix PR：未见明确对应项。**

- **[#155135 — 恢复会话时跨 Profile 错误收养真实默认会话](https://github.com/NousResearch/hermes-agent/issues/155135)**  
  - **相关 fix PR： [#162483](https://github.com/NousResearch/hermes-agent/pull/162483)。** 两者都涉及恢复会话前的跨存储检查，方向高度匹配。

---

## 6. 功能请求与路线图信号

### 6.1 近期最可能进入下一版本的请求

1. **运行时 `reasoning_effort` 控制**  
   - 请求：[#7273](https://github.com/NousResearch/hermes-agent/issues/7273)  
   - **判断：较高概率纳入。** 需求明确、实现边界小，且 Agent 自主控制推理强度是当前主流模型工具接口能力。

2. **继续回复前统一 Hook**  
   - 请求：[#101910](https://github.com/NousResearch/hermes-agent/issues/101910)  
   - **判断：中高概率进入路线图。** 可为记忆检索和策略插件提供确定性的响应前门禁，但需要先明确流式输出、持久化和策略冲突语义。

3. **Memory `patch` 删除语义统一**  
   - 请求：[#162278](https://github.com/NousResearch/hermes-agent/issues/162278)  
   - **相关 PR：[#162428](https://github.com/NousResearch/hermes-agent/pull/162428)**  
   - **判断：较可能随工具 Schema 调整进入下一版。** 当前 PR 已在精简 `patch` 参数，memory 工具的删除形态很可能同步规范化。

4. **Kanban 插件 veto hooks**  
   - 请求：[#147789](https://github.com/NousResearch/hermes-agent/issues/147789)  
   - **判断：中高概率。** `kanban_pre_claim` 与 `kanban_pre_complete` 能避免插件通过修改 Hermes 核心代码实现策略控制，与现有插件化方向一致。

5. **会话心跳恢复与后台交付闭环**  
   - 请求：[#162341](https://github.com/NousResearch/hermes-agent/issues/162341)、[#149248](https://github.com/NousResearch/hermes-agent/issues/149248)  
   - **判断：应作为近期稳定性修复，而非长期功能。** 预计会推动 routing、heartbeat 和 subscriber handback 的统一修复。

### 6.2 中期产品路线信号

- **桌面端工作空间重构**：[#152168](https://github.com/NousResearch/hermes-agent/pull/152168) 表明产品正在从单会话聊天界面升级为多任务、多文件、多 Profile 的工作空间。
- **插件目录持续扩张**：[#159642](https://github.com/NousResearch/hermes-agent/pull/159642)、[#162075](https://github.com/NousResearch/hermes-agent/pull/162075)、[#143698](https://github.com/NousResearch/hermes-agent/pull/143698) 表明生态正从核心内置功能转向可安装 Provider 与能力插件。
- **聊天链接新标签页打开**：[#106825](https://github.com/NousResearch/hermes-agent/issues/106825) 和 [持久化 Web Tabs #68093](https://github.com/NousResearch/hermes-agent/issues/68093) 指向同一趋势：桌面端将强化浏览器面板和多任务并行能力。
- **侧边栏会话默认在新标签打开**：[#146845](https://github.com/NousResearch/hermes-agent/issues/146845) 与桌面端 Workspace 重构相呼应，说明多标签工作流可能进入下一阶段。
- **Doc-Chain 长期架构**：[#143379](https://github.com/NousResearch/hermes-agent/issues/143379) 指向跨压缩会话的持久文档、来源追踪和治理层，是比单项功能更重要的中期架构方向。

---

## 7. 用户反馈摘要

### 真实痛点

- **长会话不可信：** 用户遇到消息重复、错序和丢失，说明桌面端目前仍不能完全保证会话记录的顺序与完整性。[#137287](https://github.com/NousResearch/hermes-agent/issues/137287)
- **委托后无人回报：** 长时间后台任务经常无法主动完成交付，用户被迫人工检查，Agent 的“异步执行”价值被削弱。[#149248](https://github.com/NousResearch/hermes-agent/issues/149248)
- **认证错误无法自愈：** 无效 Key、被撤销 Token 和 OAuth 状态变化没有被正确分类，导致不轮换、不切换或给出无效操作建议。[#150942](https://github.com/NousResearch/hermes-agent/issues/150942)、[#121290](https://github.com/NousResearch/hermes-agent/issues/121290)
- **跨平台安装不可预测：** Windows 的 `whoami` 冲突、site-packages 丢失、PM 扩展不可见、MSYS2 输出静默消失，均属于“安装成功但运行环境不等价”。[#157356](https://github.com/NousResearch/hermes-agent/issues/157356)、[#155461](https://github.com/NousResearch/hermes-agent/issues/155461)、[#148461](https://github.com/NousResearch/hermes-agent/issues/148461)、[#156507](https://github.com/NousResearch/hermes-agent/issues/156507)
- **会话与 Profile 边界混乱：** 跨 Profile 恢复、空会话物化、心跳与 routing 不一致，暴露出会话身份和生命周期管理仍缺少统一约束。[#155135](https://github.com/NousResearch/hermes-agent/issues/155135)、[#162341](https://github.com/NousResearch/hermes-agent/issues/162341)

### 积极信号

- 用户认可桌面端重构的**可回退设计**：[#152168](https://github.com/NousResearch/hermes-agent/pull/152168) 保留一键切回经典界面的路径，有助于降低升级恐惧。
- 运行时推理强度控制获得 **9 个赞**，说明用户希望 Agent 能自主进行成本与质量权衡，而不仅是被动接受预设。[#7273](https://github.com/NousResearch/hermes-agent/issues/7273)
- 插件目录中的 Together AI、Advanced Plugins 和 byparr-tools 获得实际提交，说明生态开始有外部贡献者参与。[#143698](https://github.com/NousResearch/hermes-agent/pull/143698)、[#162075](https://github.com/NousResearch/hermes-agent/pull/162075)、[#159642](https://github.com/NousResearch/hermes-agent/pull/159642)

### 不满与维护诉求

- 用户希望获得**确定性、可解释且可自动恢复**的认证和任务交付体验，而不是要求用户手动重登、切换 Provider 或追问进度。
- 会话历史、Profile 和消息角色必须保持语义一致，否则会直接损害用户对 Agent 记录和自动通知的信任。
- 工具调用应减少隐式约定，尤其是删除、patch、暂停和失败恢复等高风险操作，应具备清晰 Schema 与错误恢复路径。

---

## 8. 待处理积压

### 8.1 高关注、低闭环的长期事项

1. **[#143379 — Doc-Chain Substrate RFC](https://github.com/NousResearch/hermes-agent/issues/143379)**  
   - 创建于 2026-10-23，已有 **103 条评论**，但仍为 Open。  
   - 讨论热度最高且横跨记忆、压缩和治理，建议尽快明确 MVP、接口边界和可交付拆分，避免继续停留在概念层。

2. **[#137287 — Desktop 会话记录完整性](https://github.com/NousResearch/hermes-agent/issues/137287)**  
   - 创建于 2026-10-12，仍为 Open。  
   - 已积累 20 条评论，涉及数据丢失，应设置明确的复现矩阵、事件顺序日志和修复负责人。

3. **[#149248 — 后台任务无人交还](https://github.com/NousResearch/hermes-agent/issues/149248)**  
   - 创建于 2026-11-05。  
   - 与 heartbeat、routing、subscriber handback 均相关，建议按状态机问题统一处理，而非分别打补丁。

4. **[#101910 — 通用 continuation-capable `before_final` Hook](https://github.com/NousResearch/hermes-agent/issues/101910)**  
   - 创建于 2026-09-03。  
   - 架构价值高但存在流式响应、策略中止和记忆注入顺序等设计争议，应明确决策负责人和时间表。

5. **[#144268 — Provider/Request 层架构追踪](https://github.com/NousResearch/hermes-agent/issues/144268)**  
   - 创建于 2026-10-25。  
   - 今日相关认证与辅助客户端重构均与该方向有关，建议将 #162482 等小步 PR 与追踪项状态同步。

### 8.2 长期开放且已出现明确修复候选

- **[#7273 — 运行时 `reasoning_effort`](https://github.com/NousResearch/hermes-agent/issues/7273)**：高赞、需求明确，但尚无对应 PR。
- **[#155135 — 跨 Profile 会话收养](https://github.com/NousResearch/hermes-agent/issues/155135)**：已有高度相关的 [#162483](https://github.com/NousResearch/hermes-agent/pull/162483)，应确认覆盖范围后关闭或更新。
- **[#150942 — Gemini Key 不轮换](https://github.com/NousResearch/hermes-agent/issues/150942)**：已有 [#131039](https://github.com/NousResearch/hermes-agent/pull/131039)，待合并后验证 Gemini 与 xAI 两条路径。
- **[#162341 — 无路由会话心跳不恢复](https://github.com/NousResearch/hermes-agent/issues/162341)**：当天新开，尚无修复 PR，但属于异步交付关键路径。

### 8.3 长期开放 PR 与变更风险

- **[#152168 — Desktop Workspace 重构](https://github.com/NousResearch/hermes-agent/pull/152168)**：自 2026-11-09 起开放，涉及面广，合并前需重点验证经典界面回退、会话恢复、浏览器面板和后台任务行为。
- **[#131039 — 多 Provider 错误分类修复](https://github.com/NousResearch/hermes-agent/pull/131039)**：自 2026-10-02 起开放，覆盖多个 Provider，应尽快以独立测试矩阵验证轮换、fallback 和 compression 分支。
- **[#131720 — deferred `skill_manage` 技能审查](https://github.com/NousResearch/hermes-agent/pull/131720)**：同样长期开放，涉及工具搜索与审查触发条件，建议补充 Codex 与普通 Agent 双路径回归测试。
- **[#108740 — PowerShell 强制 `-NoProfile` lint](https://github.com/NousResearch/hermes-agent/pull/108740)**：长期开放的平台安全规则，应避免规则误报并优先覆盖 Windows 自启动路径。

---

## 结论

Hermes Agent 今日呈现出 **高研发吞吐、强外部贡献、稳定性债务集中** 的状态。认证故障转移、Gateway 连接、会话恢复和插件目录均有实质推进，尤其 [#131039](https://github.com/NousResearch/hermes-agent/pull/131039)、[#162439](https://github.com/NousResearch/hermes-agent/pull/162439)、[#162486](https://github.com/NousResearch/hermes-agent/pull/162486) 和 [#162483](https://github.com/NousResearch/hermes-agent/pull/162483) 值得优先跟踪。

当前最需要维护者集中处理的是三条主线：**会话与消息完整性**、**后台任务交付闭环**、**Windows/跨 Profile 运行环境一致性**。若这些关键路径在下一轮 canary 中完成验证，项目健康度将明显改善；否则，桌面端重构与频繁 canary 发布可能继续放大状态管理和跨平台回归风险。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报

**日期：2026-12-01**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**

## 1. 今日速览

- 今日共有 **1 条 Issue 更新、4 条 PR 更新**，无新版本发布；当前有 **3 条 PR 待合并、1 条 PR 已关闭**。
- 项目主要围绕**桌面端能力清理、能力目录准确性、Linux 安装兼容性说明**推进，另有 1 条关于 `tinycomputer` 的依赖重新锁定 PR 已关闭。
- 今日 Issue 集中在聊天输入框的**思考级别控件渲染异常**，属于用户可感知的前端 UI Bug，暂未看到对应修复 PR。
- 整体开发活动**中等且方向清晰**：代码清理与发布文档完善较活跃，但功能发布节奏平稳，Issue 响应与修复闭环仍较有限。
- 未发现新版本或大规模回归信号；现有 PR 多数为维护性改动，对用户核心功能的直接影响有限。

---

## 2. 版本发布

今日无新版本发布，因此暂无版本更新、破坏性变更或迁移说明。

---

## 3. 项目进展

### 已关闭 / 已合并的重要 PR

- **[rust-core] chore(modules): re-pin tinycomputer to v0.20.0**  
  **状态：CLOSED**｜[#8780](https://github.com/tinyhumansai/openhuman/pull/8780)  
  该 PR 将 `tinycomputer` 模块从 `v0.19.0` 重新锁定至已发布的 `v0.20.0`。新版本为页面自身同源 frame 中的无角色控件提供 refs 支持，涉及帧内交互能力与运行环境兼容性。  
  **进展评价：** 这是底层模块依赖维护，有助于改善桌面端 frame 内控件的可操作性；但 PR 已关闭，当前需确认是否已通过其他方式合入或放弃。

### 当前待合并的重要 PR

- **删除未使用的 `provider_surfaces` 脚手架**  
  **状态：OPEN**｜[#8782](https://github.com/tinyhumansai/openhuman/pull/8782)  
  删除桌面端未使用的 `provider_surfaces`，包括规范化的 `ProviderEvent` 模型和内存响应队列；同时移除对应 RPC namespace。变更规模为 **17 个文件，新增 7 行、删除 686 行**。  
  **进展评价：** 显著减少无效代码与 RPC 接口暴露，有助于降低维护成本和潜在误用风险。若合入，项目内部架构会更简洁。

- **修正 About App 中错误标注的 “Coming Soon” 能力**  
  **状态：OPEN**｜[#8781](https://github.com/tinyhumansai/openhuman/pull/8781)  
  修复能力目录中 5 个功能的错误状态：其中 2 个功能实际上已经发布、2 个功能并无计划、1 个仍属于真实缺口。该 PR 还增加了约束测试，防止已发布或未规划能力继续被错误标记为 “Coming Soon”。  
  **进展评价：** 直接提升产品能力描述的准确性，尤其是模型依赖该目录回答用户关于应用能力的询问时，可减少错误承诺和用户预期偏差。

- **补充 Linux 桌面 Debian 包的 glibc 最低版本说明**  
  **状态：OPEN**｜[#8779](https://github.com/tinyhumansai/openhuman/pull/8779)  
  为 OpenHuman **v0.64.15 x64 Debian 包**记录 `glibc 2.39` 的最低要求，并补充检查 glibc 版本的方法，同时在安装指南和桌面平台页面说明 Ubuntu 22.04 可能出现的 loader failure。  
  **进展评价：** 改善 Linux 用户安装前的兼容性预判与排障效率，但属于文档修复，尚未从产品层面解决旧版 Linux 发行版的加载失败。

---

## 4. 社区热点

### 今日最活跃 Issue

- **Composer thinking-level control renders as two overlapping pills**  
  **状态：OPEN**｜[#8761](https://github.com/tinyhumansai/openhuman/issues/8761)  
  **评论：1｜👍：0**  
  聊天输入框工具栏中的思考级别控件被渲染为两个重叠的圆角表面：一个包围 gauge 图标，另一个包围当前选项文本（如“思考：低”），而不是统一为一个 chip。

**背后诉求：**
- 用户希望思考级别控件具备统一、稳定的视觉结构。
- 该问题会影响模型能力相关设置的可发现性和可操作性，用户可能误以为是两个独立控件。
- 当前没有相关 fix PR，说明 UI 组件实现或样式约束可能仍需进一步定位。

### 今日 PR 动态

今日 4 条 PR 均无评论、无点赞，暂无形成明显社区讨论的 PR。相对受关注的是：

- **能力目录状态纠错与自动化约束**：[ #8781](https://github.com/tinyhumansai/openhuman/pull/8781)
- **删除无效 provider scaffold、缩减 RPC 面**：[ #8782](https://github.com/tinyhumansai/openhuman/pull/8782)
- **Linux Debian 包兼容性文档**：[ #8779](https://github.com/tinyhumansai/openhuman/pull/8779)

尽管互动数较低，但这些 PR 的方向明确，反映维护工作正在从“新增功能”逐步延伸至**产品信息准确性、代码卫生和部署兼容性**。

---

## 5. Bug 与稳定性

### 中等优先级：思考级别控件视觉重叠

- **问题：** Composer 工具栏中的 thinking-level control 被拆成两个重叠的 rounded surfaces。  
  **Issue：** [#8761](https://github.com/tinyhumansai/openhuman/issues/8761)  
  **影响范围：** 聊天输入区 UI；可能影响控件识别、点击区域和设置操作体验。  
  **是否已有 fix PR：** **未发现明确对应的修复 PR**。  
  **严重程度判断：** 中等。更偏向可见 UI/交互缺陷，未显示伴随崩溃、数据损坏或核心功能不可用。

### 低优先级／兼容性风险：旧版 Linux glibc 不满足要求

- **问题：** OpenHuman v0.64.15 x64 Debian 包要求 `glibc 2.39`，Ubuntu 22.04 等环境可能出现 loader failure。  
  **PR：** [#8779](https://github.com/tinyhumansai/openhuman/pull/8779)  
  **是否已有 fix PR：** 已有文档修复 PR，但**未显示产品或构建层面的兼容性修复**。  
  **严重程度判断：** 对受影响的 Linux 用户可能较高，但整体影响面取决于 Linux 用户占比和目标发行版范围。

### 回归与崩溃情况

- 今日未报告新的崩溃、数据损坏、安全回归或服务不可用问题。
- 未看到明确标注为回归的 Issue。

---

## 6. 功能请求与路线图信号

今日没有新的、明确以“功能请求”形式提出的 Issue。现有动态释放了以下路线图信号：

1. **产品能力目录需要与实际发布状态持续同步**  
   [#8781](https://github.com/tinyhumansai/openhuman/pull/8781) 不只是文案修正，还加入 ratchet test，说明项目可能希望建立一种机制，避免已上线或未规划能力继续被标记为 “Coming Soon”。  
   **下一版本可能性：** 较高。若测试通过，预计会进入近期版本的产品信息修正。

2. **减少未使用的内部 RPC 与脚手架**  
   [#8782](https://github.com/tinyhumansai/openhuman/pull/8782) 删除 `provider_surfaces` 及其 RPC namespace，表明当前工作重点之一是清理实验性或废弃接口。  
   **下一版本可能性：** 较高。该类清理通常风险较低、收益明确，可能作为维护版本合入。

3. **强化 Linux 桌面安装兼容性说明**  
   [#8779](https://github.com/tinyhumansai/openhuman/pull/8779) 表明 Linux 桌面部署仍是近期维护重点之一。  
   **下一版本可能性：** 文档内容可能较快合入；是否进一步支持更低 glibc 环境，则尚无明确信号。

4. **思考级别控件的交互规范化**  
   [#8761](https://github.com/tinyhumansai/openhuman/issues/8761) 暗示 thinking-level control 正在成为用户关注的 Composer 功能入口。其视觉与交互统一很可能进入下一轮前端修复，但目前没有对应 PR 排期，不能确认会纳入下一版本。

---

## 7. 用户反馈摘要

今日可提取的真实用户反馈主要来自 [#8761](https://github.com/tinyhumansai/openhuman/issues/8761) 的 1 条评论及 Issue 描述：

- **痛点：** 思考级别控件出现两个相互重叠的圆角块，造成组件结构不清晰。
- **使用场景：** 用户在聊天 Composer 工具栏中查看或调整模型的思考级别。
- **不满意之处：** 当前呈现不像一个完整、统一的控制项，可能影响用户判断可点击区域及理解控件状态。
- **满意度信号：** 暂无明确表扬或满意反馈；Issue 无点赞，互动规模较小。
- **维护响应情况：** Issue 自 2026-11-18 创建后于 2026-12-01 有更新并获得评论，说明至少存在跟进，但尚未形成修复闭环。

---

## 8. 待处理积压

### 建议优先跟进

- **思考级别控件重叠问题**  
  [#8761](https://github.com/tinyhumansai/openhuman/issues/8761)  
  已活跃跨日，但暂无明确 fix PR。建议定位 Composer 样式、组件组合及响应式渲染逻辑，并补充视觉回归测试。

- **待合并 PR 审阅与合并决策**  
  - [#8782](https://github.com/tinyhumansai/openhuman/pull/8782)：确认删除 `provider_surfaces` RPC namespace 后不存在隐藏调用方。  
  - [#8781](https://github.com/tinyhumansai/openhuman/pull/8781)：确认保留的 “Coming Soon” 项目确实仍为真实缺口，并验证能力目录测试覆盖。  
  - [#8779](https://github.com/tinyhumansai/openhuman/pull/8779)：同步核查安装指南、桌面平台页及包元数据中的最低 glibc 信息是否一致。

### 需要确认状态

- **[#8780](https://github.com/tinyhumansai/openhuman/pull/8780)** 已关闭，但摘要描述了 `tinycomputer v0.20.0` 的升级价值。建议确认该依赖升级是否已通过其他 PR 纳入，避免 frame 内控件 refs 修复遗漏。

---

## 今日健康度评估

**整体健康度：良好偏稳健。**

- **开发活跃度：中等。** 24 小时内有 4 条 PR，代码清理、测试约束和安装文档均有推进。
- **功能交付节奏：平稳。** 今日无发布，变更以维护和一致性改进为主。
- **稳定性风险：较低。** 未见崩溃、数据损坏或重大回归；主要风险集中在一个可见 UI Bug 和 Linux glibc 兼容限制。
- **社区健康度：一般。** Issue／PR 互动较少，唯一 Issue 有 1 条评论但尚无明确修复 PR，响应闭环仍需加强。
- **维护重点：** 优先推动 UI 修复与 3 条开放 PR 落地，并明确已关闭依赖升级 PR 的后续处理结论。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*