# OpenClaw 生态日报 2026-12-06

> Issues: 446 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-06 06:50 UTC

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

**统计日期：2026-12-06**  
**项目：** [openclaw/openclaw](https://github.com/openclaw/openclaw)  
**数据窗口：** 过去 24 小时  
**活动量：** Issues 446 条；PR 500 条；新版本 1 个

> 注：Issues 的“过去 24 小时更新”包含已有 Issue 的评论、状态变化和关闭；PR 数据包含大量新建、关闭或处于待审状态的条目。下文重点依据评论热度、严重级别、合并状态和可复现性筛选。

---

## 一、今日速览

OpenClaw 今日保持极高开发活跃度：24 小时内更新 **446 条 Issues、500 条 PR**，并发布 **v2026.10.35 extended-stable** 版本。社区主要围绕 **Gateway 内存占用、Control UI 稳定性、会话消息丢失、记忆系统安全边界及插件安装流程** 展开，合计已有 **184 个 Issue 被关闭、271 个 PR 被合并或关闭**，修复吞吐较强。

不过，高活跃度不等于整体健康：当前仍有 **229 个 PR 等待合并**，并有多项 P0/P1 问题尚无明确修复 PR。工程风险主要集中在 **低资源 ARM64 部署、长会话性能、子代理完成事件、记忆来源可信度、OAuth/更新流程以及插件供应链安全**。

**项目健康度判断：活跃且修复能力强，但稳定性与安全治理压力偏高。**

---

## 二、版本发布

### v2026.10.35 — extended-stable

- **Release：** [v2026.10.35](https://github.com/openclaw/openclaw/releases/tag/v2026.10.35)
- **定位：** Gateway-only `extended-stable`，官方称其等价于当前 LTS。
- **主要内容：**
  - 基于 2026 年 10 月末的 OpenClaw 代码线；
  - 包含关键安全更新；
  - 修复可靠性与性能问题；
  - 增加新模型支持；
  - 仅发布 Gateway 侧更新，不覆盖所有客户端或应用组件。

### 破坏性变更与迁移注意事项

现有 Release 摘要没有列出明确 breaking changes，但需要关注以下兼容性事项：

1. **Gateway-only 更新不是全栈同步升级**  
   Control UI、macOS App、移动端及其他集成可能不会随 Gateway 同时获得修复。部署前应确认客户端与 Gateway 的版本兼容矩阵。

2. **安全问题优先，建议先阅读完整 changelog**  
   该版本明确包含关键安全更新。对于暴露公网、开放多渠道接入、使用插件或共享 Gateway 的部署，建议在升级前备份配置、数据库和认证材料。

3. **检查插件和会话兼容性**  
   近期仍有插件 manifest 校验、插件禁用后定时任务继续运行、插件安装阶段提前准备依赖等问题。升级前应验证自定义插件在 `plugins validate`、安装和运行时均正常。

4. **低内存主机需要重点回归测试**  
   社区仍报告 Gateway 启动后内存进一步增长、ARM64 1 GiB 限制下 OOM，以及 SQLite 超时。`extended-stable` 虽包含性能修复，仍应在目标硬件上验证 RSS、首包延迟和长会话表现。

---

## 三、项目进展

### 3.1 已关闭的重要 PR

今日 PR 列表以新建和关闭记录为主；以下变更显示项目正在从“功能堆叠”转向 **会话可靠性、插件安全和用户体验修复**。

#### 1. Codex 会话保持原生线程

- **PR：** [#213809 — keep the chat's native thread when an App request prepares a session](https://github.com/openclaw/openclaw/pull/213809)
- **状态：** OPEN，等待维护者审查
- **推进内容：** MCP Apps 在 Control UI 获取应用列表时，不再错误创建并保存新的 Codex 原生线程。
- **价值：** 降低会话串线、上下文漂移和错误恢复风险，属于会话状态管理的重要修复。

#### 2. 修正子代理消息投递语义

- **PR：** [#213797 — deliver steered session messages instead of telling the agent to resend](https://github.com/openclaw/openclaw/pull/213797)
- **状态：** CLOSED
- **推进内容：** `sessions_send` 使用 `mode: "steer"` 时，目标会话无法接入正在运行的 turn 时，不再直接让代理重发，而是执行可恢复的投递流程。
- **价值：** 降低协调型多代理任务中的消息遗漏概率。

#### 3. Gateway Worker 注册状态保持可用

- **PR：** [#213810 — keep prepared repository registration ready](https://github.com/openclaw/openclaw/pull/213810)
- **状态：** CLOSED
- **推进内容：** 修复 prepared checkpoint 在捕获期间变化时导致云设备注册失败的问题。
- **价值：** 提升云端设备注册与 Worker 启动链路的可靠性。

#### 4. macOS App 更新入口改为有效引导

- **PR：** [#200910 — show app update guidance instead of a failing Update button on app-managed Macs](https://github.com/openclaw/openclaw/pull/200910)
- **状态：** CLOSED
- **推进内容：** App 管理的 Gateway 不再展示注定失败的“更新 Gateway”按钮，而是提示通过应用完成升级。
- **价值：** 改善升级体验，避免用户反复点击失败。

#### 5. 修复 Workboard 嵌套 Skill 丢失

- **PR：** [#213793 — keep the configured skill when it contains a nested skill](https://github.com/openclaw/openclaw/pull/213793)
- **状态：** CLOSED
- **推进内容：** `skills.load.extraDirs` 指向的目录如果内部还包含另一个有效 Skill，不再导致外层已配置 Skill 被错误隐藏。
- **价值：** 提升 Skill 发现和配置的确定性。

### 3.2 今日仍待审的重要 PR

#### 安全与供应链

- [#213656：统一调试抓取与请求的脱敏规则](https://github.com/openclaw/openclaw/pull/213656)  
  防止 HTTP 调试文件保留请求正文、反射 Header 等敏感信息，状态为“ready for maintainer look”。

- [#213753：插件被接受前不得预先准备 Git/归档依赖](https://github.com/openclaw/openclaw/pull/213753)  
  修复用户拒绝安装插件后，npm 依赖却已提前执行的供应链边界问题。

- [#213805：对历史 PR 强制执行安全审查](https://github.com/openclaw/openclaw/pull/213805)  
  解决旧分支因早于安全审查机制上线而绕过依赖和敏感文件审查的问题。

- [#213618：Shell 内联源码的 argv 路径限制豁免](https://github.com/openclaw/openclaw/pull/213618)  
  修复 `bash -lc` 长内联脚本触发 `ENAMETOOLONG`；由于涉及安全边界，仍需补充证明。

#### 消息可靠性

- [#213795：飞书流式卡片仅展示一次保留答案](https://github.com/openclaw/openclaw/pull/213795)
- [#213773：静默 continuation 后不再重复最终答案](https://github.com/openclaw/openclaw/pull/213773)
- [#213812：Discord 线程清理时保持归档状态](https://github.com/openclaw/openclaw/pull/213812)

这三个 PR 分别处理飞书重复输出、Discord 解绑后意外重开线程等问题，均直接面向消息丢失或重复投递。

#### 会话与更新链路

- [#212971：有序重启后保留 Agent 数据库“干净关闭”证明](https://github.com/openclaw/openclaw/pull/212971)
- [#213806：允许 Shell 升级在 Gateway 启动维护后完成](https://github.com/openclaw/openclaw/pull/213806)
- [#213816：共享聊天中保持个人 MCP 账户连接](https://github.com/openclaw/openclaw/pull/213816)
- [#213639：插件被禁用或卸载后终止对应定时命令](https://github.com/openclaw/openclaw/pull/213639)

### 3.3 整体推进程度

项目今日在以下方向取得明确进展：

- **会话状态**：原生线程、子代理投递、steer 消息、数据库关闭状态；
- **渠道可靠性**：飞书重复消息、Discord 线程归档；
- **插件工程**：原生插件 manifest、依赖准备时机、插件卸载后的任务生命周期；
- **升级体验**：macOS App 与 npm/Git 安装的更新分流；
- **安全治理**：调试脱敏、历史 PR 安全审查、插件接受边界。

不过，**229 个待合并 PR** 说明评审和合并吞吐仍是主要瓶颈。当前推进速度快，但若 P0/P1 修复积压，版本稳定性的实际改善可能被大规模审查负载削弱。

---

## 四、社区热点

### 4.1 讨论最活跃的 Issues

#### 1. 短期记忆达到 512 条后，Dreaming 深度阶段无法晋升内容

- **Issue：** [#150635](https://github.com/openclaw/openclaw/issues/150635)
- **评论数：** 34
- **等级：** P2
- **影响：** session-state、data-loss
- **修复状态：** 标记 `no-new-fix-pr`；暂无明确修复 PR

夜间会话转录导入会持续加入零召回记录。达到 512 条上限后，真正值得深层晋升的条目可能在进入深度阶段前就被淘汰，直接影响长期记忆质量和用户可追溯性。

#### 2. ARM64 受限主机上的 Gateway 启动内存

- **Issue：** [#192547](https://github.com/openclaw/openclaw/issues/192547)
- **评论数：** 31
- **等级：** P2
- **影响：** crash-loop
- **修复状态：** 无明确新 fix PR

在 1 GiB 外层 cgroup、768 MiB 服务 cgroup、单 CPU 和 Node 24.22.1 环境下，Gateway 虽可启动，但首次真实模型响应前可能 OOM。社区诉求集中于降低启动 RSS、减少 worker isolate，并避免在首个请求前完成过多预热。

#### 3. DeepSeek 插件在升级后被 Doctor 阻止

- **Issue：** [#203442](https://github.com/openclaw/openclaw/issues/203442)
- **评论数：** 26
- **等级：** P1
- **影响：** 插件升级、UX
- **修复状态：** 等待维护者审查和更多信息

从 2026.11.4 升级到 2026.11.10-beta.1 时，候选版本验证通过，但激活阶段的 `openclaw doctor` 因 DeepSeek Doctor source 尚未准备而失败。问题反映插件升级、停机、Doctor 和重新加载之间缺少原子性。

#### 4. Codex helper 完成后无法恢复父代理

- **Issue：** [#196199](https://github.com/openclaw/openclaw/issues/196199)
- **评论数：** 24
- **等级：** P1
- **影响：** session-state、message-loss
- **修复状态：** 暂无明确 fix PR

自 2026.10.10 起，委派给原生 Codex helper 的任务约有一次无法恢复父代理，导致目标暂停、父会话交出控制权且用户无法继续使用助手。该问题直接影响多代理编排能力。

#### 5. WhatsApp 断线重连后漏掉群消息

- **Issue：** [#50093](https://github.com/openclaw/openclaw/issues/50093)
- **评论数：** 22
- **等级：** P1
- **影响：** message-loss
- **修复状态：** 有 linked PR 状态标记，但未见明确可核验的 fix PR

WhatsApp Web 遇到 503 等故障后虽能重连，但断线窗口内的群消息既未投递也未记录。用户要求在重连后进行有边界的消息回填，避免静默丢失。

#### 6. 记忆来源不可信导致 `MEMORY.md` / `USER.md` 被整体排除

- **Issue：** [#205456](https://github.com/openclaw/openclaw/issues/205456)
- **评论数：** 20
- **等级：** P2
- **影响：** session-state、security
- **修复状态：** 无明确 fix PR
- **关联提案：** [#209164](https://github.com/openclaw/openclaw/issues/209164)

用户反对“一次不可信写入就移除整份长期记忆”的处理方式。更合理的安全模型是隔离或降级问题片段，而非静默删除可信上下文的全部历史内容。

#### 7. 长会话上下文读取先扫描完整转录

- **Issue：** [#185111](https://github.com/openclaw/openclaw/issues/185111)
- **评论数：** 16
- **等级：** P1
- **影响：** UX、性能
- **修复状态：** 有可复现来源，未见明确 fix PR

在 23 万余事件的 Telegram 会话中，读取上下文快照需要 19–25 秒。用户希望将模型上下文限制前推到读取层，而不是先完整扫描会话转录。

#### 8. 子代理最终回答丢失并卡在 pending

- **Issue：** [#155119](https://github.com/openclaw/openclaw/issues/155119)
- **评论数：** 16
- **等级：** P2
- **影响：** session-state、message-loss
- **修复状态：** 无明确 fix PR

子代理结束时，最终答案可能被替换为 `truncated-by-retention`，同时出现重复 settle 事件，`deliveryStatus` 永久停在 `pending`。这是典型的高价值后台任务却无法向用户交付结果的问题。

#### 9. Control UI 进入 `Element.getAnimations()` 高 CPU 循环

- **Issue：** [#196820](https://github.com/openclaw/openclaw/issues/196820)
- **评论数：** 12
- **等级：** P1
- **影响：** regression、crash-loop
- **修复状态：** 无明确 fix PR

从 2026.10.10 升级至 2026.11.2 后，macOS App WebContent 和 Edge 中页面可能占用约 100% CPU，用户只能通过重启客户端恢复。

#### 10. 单 CPU 主机 Gateway 内存及响应延迟回归

- **Issue：** [#169797](https://github.com/openclaw/openclaw/issues/169797)
- **评论数：** 12
- **等级：** P1
- **影响：** crash-loop
- **修复状态：** 无明确 fix PR

相较 2026.9.4，2026.9.9/2026.10.1 在单 CPU 主机上内存约为原来的 2.5 倍，启动和首次回复慢 3–5 倍。它与 #192547、#181432 共同构成当前最集中的稳定性主题。

### 4.2 今日重点 PR 热点

以下 PR 评论数未提供，但具有较高业务影响：

- [#213656：调试抓取一致性脱敏](https://github.com/openclaw/openclaw/pull/213656)  
  体现社区对“日志不能成为凭据泄漏载体”的高度关注。

- [#213753：插件安装需先接受再准备依赖](https://github.com/openclaw/openclaw/pull/213753)  
  反映插件生态正在从“方便安装”转向“明确同意与供应链最小化”。

- [#213805：旧 PR 同样必须经过安全审查](https://github.com/openclaw/openclaw/pull/213805)  
  说明维护者正试图消除历史分支绕过安全门禁的缺口。

- [#212529：搜索聊天中的短 CJK 文本](https://github.com/openclaw/openclaw/pull/212529)  
  面向多语言用户，修复“东京”等短词嵌入句子时因跨聊天词边界而漏检的问题。

- [#213579：退役内置 Dreaming 并保留已有记忆](https://github.com/openclaw/openclaw/pull/213579)  
  这是路线图级变更：停止默认运行 Dreaming，但保留用户已有记忆与自动化，建议关注其与 #150635、#193150 的联动处理。

---

## 五、Bug 与稳定性

### 5.1 P0：发布或核心流程阻断

#### macOS App 凭据恢复死循环

- **Issue：** [#203343](https://github.com/openclaw/openclaw/issues/203343)
- **问题：** macOS App 每次启动都要求使用“匹配 CLI”执行 `doctor --fix`，但 App 自带运行时可能无法安装对应 CLI，用户陷入启动循环。
- **修复 PR：** 暂无明确 fix PR
- **风险：** 对 macOS App 用户构成发布阻断。

#### Google AI Ultra OAuth 返回 403

- **Issue：** [#210913](https://github.com/openclaw/openclaw/issues/210913)
- **问题：** Google 端将应用标记为未验证或测试模式，OAuth 授权被 `access_denied` 阻断。
- **修复 PR：** 暂无明确 fix PR
- **风险：** 核心认证提供方不可用；可能需要外部 Google Cloud 配置或产品侧调整。

### 5.2 P1：高影响稳定性与数据可靠性

1. **Codex helper 无法恢复父代理**
   - [#196199](https://github.com/openclaw/openclaw/issues/196199)
   - 暂无明确 fix PR
   - 影响多代理任务持续执行。

2. **Gateway ARM64 内存增长与 OOM**
   - [#192547](https://github.com/openclaw/openclaw/issues/192547)
   - [#181432](https://github.com/openclaw/openclaw/issues/181432)
   - [#169797](https://github.com/openclaw/openclaw/issues/169797)
   - 暂无明确新 fix PR；与新 release 的性能修复是否已覆盖，需要逐项验证。

3. **Control UI 高 CPU 死循环**
   - [#196820](https://github.com/openclaw/openclaw/issues/196820)
   - 暂无明确 fix PR。

4. **Control UI 更新按钮在 npm 安装下报 no-target**
   - [#211931](https://github.com/openclaw/openclaw/issues/211931)
   - 暂无明确 fix PR；虽标记 P0，但描述为“更新失败”而非安装阻断。
   - 关联：[#210696](https://github.com/openclaw/openclaw/issues/210696) 已关闭，涉及 npm release 转换后包管理归属识别。

5. **长会话上下文读取延迟**
   - [#185111](https://github.com/openclaw/openclaw/issues/185111)
   - 暂无明确 fix PR。

6. **Exec completion 唤醒失败且不重试**
   - [#185085](https://github.com/openclaw/openclaw/issues/185085)
   - 修复 #177063 已存在于 `main`，但未进入相关 stable 版本。
   - **已有修复 PR/提交：** [#177063](https://github.com/openclaw/openclaw/pull/177063)；需要确认是否已回合到目标稳定分支。

7. **Cron model fallback 被 turn-key 断言打断**
   - [#168456](https://github.com/openclaw/openclaw/issues/168456)
   - 暂无明确 fix PR。

8. **Gateway 控制的 GPT-Live Talk 委托后过早结束**
   - [#194114](https://github.com/openclaw/openclaw/issues/194114)
   - 有可复现来源，暂无明确 fix PR。

9. **sessions.reset 后会话永久不可投递**
   - [#157173](https://github.com/openclaw/openclaw/issues/157173)
   - 暂无明确 fix PR。

10. **2026.11.12 调度任务耗尽 work scope 后会话永久失败**
    - [#208686](https://github.com/openclaw/openclaw/issues/208686)
    - 暂无明确 fix PR。

11. **Control UI 长会话回复被 360 秒 watchdog 中止**
    - [#205566](https://github.com/openclaw/openclaw/issues/205566)
    - 暂无明确 fix PR。

### 5.3 P2：重要但影响范围相对受限

| 问题 | 链接 | Fix PR 状态 |
|---|---|---|
| 记忆容量达到 512 条后无法晋升 | [#150635](https://github.com/openclaw/openclaw/issues/150635) | 暂无明确修复 PR |
| DeepSeek 插件升级后 Doctor 失败 | [#203442](https://github.com/openclaw/openclaw/issues/203442) | 待维护者审查 |
| 记忆 provenance 排除整份 MEMORY/USER 文件 | [#205456](https://github.com/openclaw/openclaw/issues/205456) | 暂无明确修复 PR |
| 子代理最终答案截断并卡 pending | [#155119](https://github.com/openclaw/openclaw/issues/155119) | 暂无明确修复 PR |
| Telegram 语音预检使用默认 Agent 认证 | [#209745](https://github.com/openclaw/openclaw/issues/209745) | 已有 linked PR 状态，待核验 |
| HEIC 转换失败后单次残留 250–400 MB RSS | [#163107](https://github.com/openclaw/openclaw/issues/163107) | 暂无明确修复 PR |
| 工具面 pin 在 checkpoint 后拒绝可用工具 | [#213148](https://github.com/openclaw/openclaw/issues/213148) | 暂无明确修复 PR |
| 本地 Gemma 自动化创建请求耗尽 32K token | [#213262](https://github.com/openclaw/openclaw/issues/213262) | 暂无明确修复 PR |
| Language Conversation Partner 初始化卡住 | [#213239](https://github.com/openclaw/openclaw/issues/213239) | 暂无明确修复 PR |

### 5.4 稳定性结论

- **崩溃/资源问题最集中：** 至少 6 个高热 Issue 直接涉及 RSS、OOM、CPU 100%、SQLite 超时或会话不可用。
- **消息可靠性仍是最大用户风险：** 子代理结果丢失、飞书重复、WhatsApp 回填缺失、Exec 唤醒丢失共同指向“状态转换与投递确认不足”。
- **安全边界正在收紧：** 插件安装、调试脱敏、旧 PR 审查已有明确修复方向，但记忆 provenance 仍是未解决设计争议。
- **已有 PR 并不等于问题已解决：** `#177063` 展示过“修复在 main、未进入 stable”的情况，发布分支同步应作为独立质量指标跟踪。

---

## 六、功能请求与路线图信号

### 6.1 已出现明确实现 PR 的需求

#### 1. 退役内置 Dreaming，同时保留既有记忆

- **需求/关联：** [#213463](https://github.com/openclaw/openclaw/issues/213463)
- **PR：** [#213579](https://github.com/openclaw/openclaw/pull/213579)
- **判断：** **纳入下一版本的概率较高。** PR 规模为 XL，涉及 Gateway、CLI、Docker、移动端、memory-core、memory-lancedb 和 memory-wiki，说明这是跨组件路线调整，而非边缘功能。

#### 2. Control UI 快捷键可配置

- **Issue：** [#163739](https://github.com/openclaw/openclaw/issues/163739)
- **状态：** CLOSED
- **判断：** 已进入处理闭环，说明 UI 可配置性仍是明确方向。

#### 3. 插件停用后停止相关调度任务

- **Issue：** [#186957](https://github.com/openclaw/openclaw/issues/186957)
- **PR：** [#213639](https://github.com/openclaw/openclaw/pull/213639)
- **判断：** **近期合入概率较高。** 修复边界清晰，主要风险在兼容性和已有任务状态迁移。

#### 4. 原生插件 manifest 支持 validate 与 pack

- **Issue：** [#201311](https://github.com/openclaw/openclaw/issues/201311)
- **PR：** [#213815](https://github.com/openclaw/openclaw/pull/213815)
- **判断：** **近期合入概率较高。** 属于 CLI 对现有插件 API 的兼容性补齐。

#### 5. Control UI 原生插件更新入口

- **Issue：** [#198506](https://github.com/openclaw/openclaw/issues/198506)
- **PR：** [#200910](https://github.com/openclaw/openclaw/pull/200910)
- **判断：** 已关闭，方向已被接受。

### 6.2 尚处 RFC 或需求阶段

#### Active Memory 深度召回升级机制

- **Issue：** [#151178](https://github.com/openclaw/openclaw/issues/151178)
- **诉求：** 允许插件作为单一升级决策方，在确定性召回未命中时决定是否进入 deep recall。
- **判断：** 中期可能性较高，但需要先解决所有权、插件权限和安全边界；短期直接合入风险较大。

#### 出站消息统一预发送策略

- **Issue：** [#56349](https://github.com/openclaw/openclaw/issues/56349)
- **诉求：** 所有渠道、所有自动回复和工具发送均经过一个不可绕过的校验/修改层。
- **判断：** 战略价值高，但改动面大，涉及所有 channel adapter，倾向于中期路线图项目。

#### IMAP 每条消息可检查的持久化结果

- **Issue：** [#179685](https://github.com/openclaw/openclaw/issues/179685)
- **诉求：** 在现有只读 IMAP trigger 上增加 durable handoff、重试和逐消息结果。
- **判断：** 有明确技术边界，较适合作为渐进式增强进入后续版本。

#### macOS 深链定位指定会话

- **Issue：** [#204020](https://github.com/openclaw/openclaw/issues/204020)
- **诉求：** 支持 `openclaw://session?...` 直接打开并聚焦会话。
- **判断：** 实现范围集中，UI/桌面端用户体验收益明确，具备近期合入条件。

#### 会话级恢复 Automatic 账户选择

- **Issue：** [#187037](https://github.com/openclaw/openclaw/issues/187037)
- **诉求：** 在不重置会话、不更改凭据的情况下清除会话固定模型/账户。
- **判断：** 需求清晰，但涉及认证配置与权限检查，需要产品定义。

#### 跨 PR 的行为文档一致性

- **Issue：** [#209231](https://github.com/openclaw/openclaw/issues/209231)
- **诉求：** 解决 PR Review 与 Docs Agent 只看到局部变更、无法识别跨多个 PR 累积行为漂移的问题。
- **判断：** 更可能进入工程流程、CI 或发布治理，而非用户功能版本。

### 6.3 下一版本候选信号

综合已有 PR 与开放需求，下一阶段较可能包含：

1. Dreaming 默认退役及现有记忆保留；
2. 插件 validate/pack、安装授权和卸载后的任务清理；
3. Control UI 更新、Workboard、会话搜索和多语言体验修复；
4. 飞书/Discord 消息投递可靠性增强；
5. 调试脱敏和历史 PR 安全审查强化。

但以下需求尚不应在发布说明中视为已确定：

- 统一出站安全策略；
- 插件驱动的深度记忆升级；
- IMAP durable handoff；
- 会话级认证选择覆盖；
- 完整 Control UI 快捷键体系；
- 深层 Gateway 内存架构重构。

---

## 七、用户反馈摘要

### 7.1 真实使用场景

用户反馈显示 OpenClaw 已进入多渠道、多代理、长会话和资源受限生产环境，而不仅是原型测试：

- Telegram、WhatsApp、飞书、Discord、Slack、Feishu 等渠道同时使用；
- 在 ARM64、单 CPU、1 GiB 内存限制下运行；
- 使用 Codex helper、ACP 子代理和自动任务；
- 依赖长期记忆、Dreaming、MEMORY.md、USER.md；
- 通过 npm、Git、macOS App 和 CLI 混合安装；
- 使用自托管模型，包括 Gemma、llama.cpp 和 Ollama；
- 在共享聊天中连接个人 MCP 账户。

### 7.2 主要痛点

#### 可靠性高于功能数量

用户最不满意的是“任务已经运行，但结果没有回来”：

- 子代理最终回答丢失；
- 父代理无法恢复；
- Exec 唤醒失败；
- session reset 后永久不可投递；
- Scheduler work scope 关闭后所有输入失败。

这表明用户将 OpenClaw 视为持续运行的个人 AI 助手，而不是一次性聊天工具，因此任何消息投递或会话状态缺口都会直接破坏核心使用预期。

#### 资源占用影响可部署性

[#192547](https://github.com/openclaw/openclaw/issues/192547)、[#181432](https://github.com/openclaw/openclaw/issues/181432)、[#169797](https://github.com/openclaw/openclaw/issues/169797)、[#163107](https://github.com/openclaw/openclaw/issues/163107) 均显示内存与首包延迟是高频痛点。ARM64 小主机用户在 1 GiB 限制下已接近“能启动、不能稳定处理首个请求”的临界点。

#### 安全机制不能静默破坏用户资产

[#205456](https://github.com/openclaw/openclaw/issues/205456) 和 [#209164](https://github.com/openclaw/openclaw/issues/209164) 的争议不是反对 provenance，而是反对其实现方式。用户期待的是：

- 对不可信片段进行隔离；
- 保留可信的既有内容；
- 给出明确重新信任流程；
- 不让一次外部写入使整份长期记忆失效。

#### 升级和安装路径不统一

用户同时遇到 npm 安装、Git 安装、App 管理的 Gateway 和版本转换问题：

- Control UI 更新按钮无法识别 npm target；
- npm release 转换后包管理归属丢失；
- macOS App 凭据恢复要求不存在的匹配 CLI；
- 插件 validate/pack 不识别部分原生 manifest；
- Doctor 在插件升级流程中失败。

总体而言，项目的功能覆盖广，但**安装形态和升级状态机过于分散**，用户很难判断“当前版本究竟由谁管理”。

### 7.3 正面信号

- 新版本明确包含关键安全、性能和模型支持更新；
- 今日 PR 已开始系统性处理飞书重复消息、Discord 归档、插件生命周期、调试脱敏和 UI 导航；
- #213579 对 Dreaming 退役的处理原则是“停止默认任务，但不删除已有记忆”，回应了用户对数据保留的担忧；
- 184 个 Issue 在一天内关闭，说明维护者对重复报告、文档问题和部分行为回归具备较强清理能力。

---

## 八、待处理积压

### 8.1 长期高热但无明确修复 PR

以下问题评论多、影响大，却长期停留在 `needs-maintainer-review`、`needs-live-repro` 或 `no-new-fix-pr` 状态：

1. **Dreaming 容量上限导致记忆无法晋升**
   - [#150635](https://github.com/openclaw/openclaw/issues/150635)
   - 建议：明确容量淘汰策略、零召回写入过滤和深度晋升优先级。

2. **ARM64 Gateway 内存与 OOM**
   - [#192547](https://github.com/openclaw/openclaw/issues/192547)
   - [#181432](https://github.com/openclaw/openclaw/issues/181432)
   - [#169797](https://github.com/openclaw/openclaw/issues/169797)
   - 建议：建立 1 GiB/768 MiB、1 CPU 的持续回归基准。

3. **Codex helper 无法恢复父代理**
   - [#196199](https://github.com/openclaw/openclaw/issues/196199)
   - 建议：将其作为多代理可靠性的 P1 里程碑处理，并增加端到端恢复测试。

4. **子代理最终答案丢失与 delivery pending**
   - [#155119](https://github.com/openclaw/openclaw/issues/155119)
   - 建议：统一 settle、retention 和 delivery ACK 状态机。

5. **记忆 provenance 整文件排除**
   - [#205456](https://github.com/openclaw/openclaw/issues/205456)
   - [#209164](https://github.com/openclaw/openclaw/issues/209164)
   - 建议：先做产品决策，再拆分问题片段级隔离、重新信任和兼容方案。

6. **sessions.reset 后路由永久不可用**
   - [#157173](https://github.com/openclaw/openclaw/issues/157173)
   - 建议：重置操作必须具备原子恢复和可观测状态。

7. **Cron 任务缺少结束条件**
   - [#130247](https://github.com/openclaw/openclaw/issues/130247)
   - 建议：增加 `until`、`max-runs`、累计运行计数及过期清理。

8. **委派 ACP 任务没有 token/cost 归因**
   - [#130257](https://github.com/openclaw/openclaw/issues/130257)
   - 建议：将子任务成本纳入统一 ledger，并明确父子会话归属。

9. **停止会话恢复时丢失 blocked_tool_call 原因**
   - [#138528](https://github.com/openclaw/openclaw/issues/138528)
   - 建议：在 abort 状态中保留审批门控原因，并向用户展示。

### 8.2 维护者审查积压

当前有 **229 个待合并 PR**，其中值得优先安排审查的包括：

- 安全敏感：
  - [#213656](https://github.com/openclaw/openclaw/pull/213656)
  - [#213753](https://github.com/openclaw/openclaw/pull/213753)
  - [#213805](https://github.com/openclaw/openclaw/pull/213805)
  - [#213618](https://github.com/openclaw/openclaw/pull/213618)

- 核心可靠性：
  - [#213809](https://github.com/openclaw/openclaw/pull/213809)
  - [#212971](https://github.com/openclaw/openclaw/pull/212971)
  - [#213816](https://github.com/openclaw/openclaw/pull/213816)
  - [#213797](https://github.com/openclaw/openclaw/pull/213797)

- 发布与升级：
  - [#213806](https://github.com/openclaw/openclaw/pull/213806)
  - [#213639](https://github.com/openclaw/openclaw/pull/213639)
  - [#213815](https://github.com/openclaw/openclaw/pull/213815)

### 8.3 维护者建议

1. **建立 P0/P1 修复看板**：按“用户影响、可复现性、是否进入 stable”排序，而非仅按评论数。
2. **设置修复进入稳定分支的验收条件**：避免 #185085 类“main 已修、stable 未修”再次发生。
3. **建立资源回归门禁**：至少覆盖 1 CPU、768 MiB/1 GiB ARM64、长会话和 HEIC 失败路径。
4. **建立消息投递状态机规范**：统一子代理、Exec、Cron、steer、渠道回填的 ACK、重试和去重语义。
5. **收敛升级入口**：明确 npm、Git、App 管理的 Gateway 分别由谁更新，并让 Control UI、Doctor 和 CLI 使用同一版本解析逻辑。
6. **优先收敛安全边界**：插件安装同意、旧 PR 安全审查、调试脱敏应在下一稳定版前完成复核。
7. **对记忆退役与迁移公开说明**：明确 Dreaming 停止后哪些计划任务停止、已有记忆是否继续可用、如何恢复或迁移。

---

## 总结

OpenClaw 在 2026-12-06 的特征可以概括为：**开发和社区活动极高，功能与修复供给充足，但生产稳定性仍落后于功能扩张速度。**

新 `extended-stable` 版本带来安全、性能和模型支持更新；PR 侧正在有效处理插件、消息投递、升级和 UI 问题。然而，**Gateway 内存、代理任务完成、长期记忆、消息漏发/重发**仍是最可能影响真实个人 AI 助手可靠性的领域。下一阶段项目健康度的关键，不在于继续增加功能数量，而在于把已有修复安全地同步到稳定分支，并用资源预算、投递确认和可恢复状态机建立可验证的质量基线。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析报告

**数据日期：2026-12-06**  
**统计口径：过去 24 小时 GitHub Issues、PR 与 Release 更新。**  
> 注：OpenClaw 的 Issue 更新包含评论、状态变化与关闭；部分项目的 PR 状态仅能确认“关闭/开放”，未必代表是否已合并。

---

## 1. 生态全景

个人 AI 助手生态正从“对话原型”快速转向**可长期运行、可接渠道、可编排工具并具备托管能力的生产系统**。OpenClaw 和 Hermes Agent 以最高活跃度领跑，分别聚焦多渠道个人助手与 Desktop/Gateway/Cloud 基础设施；NanoBot、QwenPaw 则加速推进 WebUI、浏览器自动化和调度体验。

与此同时，生态的主要矛盾已从“功能不足”转向**状态可靠性、资源治理、安全边界与版本交付**。多个项目同时暴露消息丢失、任务状态不一致、配置升级损坏、路径越界、工具隔离不足和历史读取无界等共性问题。

社区路线也开始分化：OpenClaw 强调插件、渠道和扩展稳定分支；Hermes 强调 Gateway、Desktop 与云端机器；NanoBot 更偏轻量多渠道与可诊断 UI；QwenPaw 强调 Console、浏览器和定时任务。整体尚未收敛出统一架构标准，竞争焦点正从功能数量转向**可验证的可靠性与安全基线**。

---

## 2. 各项目活跃度对比

| 项目 | 今日 Issues | 今日 PR | Release | 活跃度 / 健康度 |
|---|---:|---:|---|---|
| **OpenClaw** | **446** | **500** | **1 个**：`v2026.10.35 extended-stable` | **极高活跃度**；修复吞吐强，但安全与稳定性压力偏高，229 个 PR 待合并 |
| **Hermes Agent** | **50** | **50** | 无；Canary `v0.23.6` 有 **111 个红灯任务** | **高活跃度**；创新与需求旺盛，发布、CI、Cron/Gateway 稳定性偏弱 |
| **QwenPaw** | **3** | **17** | 无 | **高活跃度**；贡献覆盖广，但 16 个 PR 待合并，历史读取无界风险突出 |
| **NanoBot** | **2** | **26** | 无 | **高吞吐、中高健康度**；WebUI/TUI 修复集中，但 OS 级沙箱尚无实现闭环 |
| **PicoClaw** | **3** | **4** | 无 | **中低活跃度**；以历史清理和渠道缺陷为主，发布与合入节奏偏慢 |
| **LobsterAI** | **2** | **1** | 无 | **低活跃度**；存在 Skill 路径边界风险，账号申诉流程不完整 |
| **IronClaw** | **0** | **1** | 无 | **极低活跃度**；唯一 XL PR 已关闭且未合并，功能落地不确定 |
| **OpenHuman** | 0 | 0 | 无 | **无活动**；无法从当日数据评估开发状态 |

### 关键观察

- **OpenClaw 单日吞吐断层领先**：Issues 与 PR 均约为第二名的 9–10 倍。
- **Hermes、QwenPaw、NanoBot 均属高速迭代期**，但共同面临“代码产出快于稳定发布”的问题。
- **PicoClaw、LobsterAI、IronClaw 尚未形成明显的当日版本交付**。
- 除 OpenClaw 外，所有活跃项目当日均无 Release，说明社区修复不能立即转化为用户可升级版本。

---

## 3. OpenClaw 在生态中的定位

### 3.1 生态角色

OpenClaw 更接近一个**多渠道、多代理、可扩展的个人 AI 助手运行平台**，而非单一聊天客户端或轻量自动化框架：

- 覆盖 Telegram、WhatsApp、飞书、Discord、Slack 等渠道；
- 支持 Gateway、Control UI、插件、Skill、Cron、子代理及原生 Codex 集成；
- 通过 `extended-stable` 提供独立于完整客户端栈的 Gateway 发布通道；
- 社区同时关注长期记忆、Dreaming、OAuth、插件供应链和低资源部署。

### 3.2 相对优势

1. **生态与功能覆盖最广**  
   相比 NanoBot 的 WebUI/TUI/邮件生态、QwenPaw 的 Console/浏览器体系，OpenClaw 的渠道、插件和代理编排面最完整。

2. **社区规模显著领先**  
   今日 446 条 Issue、500 条 PR、184 个 Issue 关闭、271 个 PR 合并或关闭，说明其拥有较强的并行贡献和清理能力。

3. **具备稳定分支与兼容性治理意识**  
   `v2026.10.35 extended-stable` 已明确关键安全、性能和模型支持更新，并区分 Gateway-only 与全栈升级。

4. **插件生态正在形成供应链治理**  
   调试抓取脱敏、插件接受前不得准备依赖、历史 PR 强制安全审查、插件停用后终止任务，显示其正从“插件数量竞争”转向“可审计边界”。

### 3.3 技术路线差异

| 项目 | 核心形态 | 重点能力 |
|---|---|---|
| **OpenClaw** | 多渠道个人 AI 助手平台 | Gateway、插件、Skill、多代理、记忆、渠道生态 |
| **Hermes Agent** | Desktop/Gateway/Cloud 编排中枢 | 插件、WebSocket、Cloud 机器发现、桌面端、Cron |
| **NanoBot** | 轻量、多渠道 Agent 客户端 | WebUI、TUI、邮件、OAuth、轻量自动化 |
| **QwenPaw** | Console + 浏览器自动化平台 | 浏览器 SDK、定时任务、Console、提供商兼容 |
| **PicoClaw** | 嵌入式/轻量渠道助手 | Telegram、Slack、WhatsApp 等渠道接入 |
| **LobsterAI** | 桌面客户端与 Skill 生态 | 插件、Skill、本地能力、账号服务 |
| **IronClaw** | Reborn 驱动的助手平台 | Automation、模型能力分发 |

OpenClaw 的路线偏**“广度优先的平台化”**；Hermes 偏 **“托管运行时与桌面基础设施”**；NanoBot 偏 **“轻量多端体验和运维效率”**；QwenPaw 偏 **“控制台、浏览器与调度”**。

### 3.4 相对短板

OpenClaw 的功能规模已经超过当前质量治理能力：

- 229 个 PR 待审，评审队列成为瓶颈；
- P0/P1 中仍有大量问题没有明确修复 PR；
- “修复已在 `main`、未进入 stable”的情况说明发布分支同步机制不足；
- ARM64、单 CPU 和 1 GiB 内存环境仍接近不可稳定使用；
- Dreaming 退役、插件 manifest、升级入口等变化缺少统一版本治理。

因此，OpenClaw 的生态领导力仍成立，但**领先的是覆盖面与社区动员能力，不是所有场景下的成熟度**。

---

## 4. 共同关注的技术方向

### 4.1 消息投递与会话状态可靠性

涉及项目：**OpenClaw、Hermes Agent、QwenPaw**，间接涉及 **NanoBot、PicoClaw**。

核心诉求：

- 子代理完成后最终答案丢失；
- 渠道断线窗口内消息未投递；
- 飞书重复输出、Discord 线程意外重开；
- Cron 显示暂停但脚本仍在运行；
- `sessions.reset` 后会话永久不可投递；
- `deliveryStatus` 长期停留在 `pending`。

**共同趋势**：社区正在把消息系统从“发送函数”升级为具备 **ACK、重试、去重、幂等、可恢复状态机**的基础设施。

### 4.2 长上下文与资源预算

涉及项目：**OpenClaw、QwenPaw、Hermes Agent**。

- OpenClaw：23 万事件会话读取上下文需 19–25 秒；ARM64 1 GiB 下 OOM。
- QwenPaw：`full_history=true` 可能压满后端，并导致大会话无法 `/new` 恢复。
- Hermes Agent：Gateway event-loop 被 YAML 懒加载和 glob 操作拖垮。

**共同趋势**：历史读取不能继续“先全量扫描、后做上下文裁剪”。未来应把预算前推到读取层，按消息数、Token、时间跨度和渠道配额进行截断。

### 4.3 配置、迁移与版本管理

涉及项目：**OpenClaw、Hermes Agent、QwenPaw、IronClaw**。

- OpenClaw：npm、Git、macOS App 多入口升级状态不一致；
- Hermes Agent：多个版本迁移生成非法 YAML，静默回退默认配置；
- QwenPaw：无 Release 导致修复迟迟不能被用户验证；
- IronClaw：自动化 API PR 关闭后缺少替代实现或路线说明。

**共同趋势**：用户期待项目提供**唯一版本来源、明确升级责任主体、可回滚迁移和机器可读配置接口**。这也是个人 AI 助手从桌面工具走向持续运行服务后的共性难题。

### 4.4 工具执行与插件安全

涉及项目：**NanoBot、OpenClaw、LobsterAI、Hermes Agent**。

- NanoBot：依赖正则和字符串路径检查，需要 OS 级沙箱；
- OpenClaw：插件安装同意边界、历史 PR 安全审查、调试脱敏；
- LobsterAI：`startsWith` 路径前缀判断可能越过目录边界；
- Hermes Agent：插件 WebSocket 作用域票据、容器 cgroup 隔离。

**共同趋势**：仅在 UI 中展示“工作区权限”已不足够，社区要求权限必须由**操作系统、容器、作用域令牌和供应链门禁**强制执行。

### 4.5 浏览器自动化与调度

涉及项目：**QwenPaw、NanoBot、OpenClaw、Hermes Agent**。

- QwenPaw：修复 `timeout=0`、Linux URL 处理器误判、Playwright 默认参数；
- NanoBot：固定脚本无需 LLM 的 Automations；
- OpenClaw：Cron fallback、执行完成唤醒、子代理调度；
- Hermes Agent：Cron worker 恢复、Gateway 断连容错。

**共同趋势**：自动化正在从“让模型定时调用工具”转向**确定性执行 + LLM 决策 + 可恢复调度**的混合架构。

### 4.6 可观测性与错误可诊断性

涉及项目：全部活跃项目。

典型问题包括：

- 模型 401/403 被误报为“未配置”；
- 上游 SSE 返回“服务器繁忙”但没有正确重试；
- CLI 启动错误、PATH、host 和静态 WebSocket 错误不可见；
- 更新后无法判断究竟是 App、npm 还是 Git 管理 Gateway；
- Canary 发布出现大量红灯但缺少失败分类。

**共同趋势**：个人助手用户已不再接受“黑盒故障”；错误码、状态转换、实际安装来源和恢复指引正成为基础产品能力。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 关键技术架构特征 |
|---|---|---|---|
| **OpenClaw** | 多渠道、插件、Skill、多代理、长期记忆 | 高级个人用户、自动化重度用户、私有部署团队 | Gateway 为中心，Control UI 与多客户端解耦，插件和渠道扩展面广 |
| **Hermes Agent** | Desktop、Gateway、Webapp、Cloud、插件、Cron | 需要桌面端、远程 Gateway 和云端机器协同的开发者 | Gateway/WebSocket/Profile/远程执行组合，托管化程度高 |
| **NanoBot** | WebUI、TUI、邮件、渠道、轻量 Automations | 追求易用、轻量和多端交互的个人开发者 | WebUI + TUI 双前端，渠道接入灵活，强调错误反馈和配置体验 |
| **QwenPaw** | Console、浏览器自动化、定时任务 | 浏览器 Agent、自动化和任务型用户 | Browser SDK/Playwright + Console + 调度体系，资源治理需求突出 |
| **PicoClaw** | 轻量渠道接入、媒体消息 | 边缘设备、小型部署、基础渠道用户 | 渠道适配器为主，工程体量较轻，企业官方渠道支持不足 |
| **LobsterAI** | 桌面客户端、插件、Skill、本地模型能力 | 桌面个人助手用户 | Skill 路径与插件加载是核心边界，账号风控影响使用闭环 |
| **IronClaw** | Reborn Automation 与能力 API | 尝试通过统一服务层构建自动化的早期用户 | Product Facade + Web API 分层，但当日缺少交付和社区验证 |

### 架构层面的核心区别

- **OpenClaw** 追求生态宽度和 Gateway 平台化；
- **Hermes Agent** 追求桌面、Gateway、Cloud 的统一运行时；
- **NanoBot** 追求低门槛多端体验；
- **QwenPaw** 围绕浏览器与任务调度构建垂直能力；
- **PicoClaw** 更像渠道适配器型框架；
- **LobsterAI** 以桌面分发和 Skill/插件管理为中心；
- **IronClaw** 仍处于接口与产品边界探索阶段。

---

## 6. 社区热度与成熟度

### 6.1 第一层：高速扩张期

#### OpenClaw
- **热度：最高**
- **成熟度：中高，但治理压力显著**
- 社区规模、覆盖和吞吐领先；稳定性、安全和稳定分支同步尚未完全跟上。

#### Hermes Agent
- **热度：高**
- **成熟度：中**
- 功能和架构创新快，Canary 111 个红灯说明发布成熟度落后于开发速度。

#### QwenPaw
- **热度：中高**
- **成熟度：中**
- PR 供给丰富，但重复方案、长期 PR 和历史读取无界问题影响集成质量。

### 6.2 第二层：快速迭代、质量巩固期

#### NanoBot
- **热度：中高**
- **成熟度：中高**
- 单日 26 个 PR、23 个合并或关闭，交付节奏快；但沙箱安全是尚未完成的基础能力。

### 6.3 第三层：低活跃或交付放缓期

#### PicoClaw
- **热度：中低**
- **成熟度：中**
- 社区问题定义清晰，但缺少近期版本、PR 合入和官方企业渠道推进。

#### LobsterAI
- **热度：低**
- **成熟度：中低**
- 存在路径安全与账号运营流程问题；Web-only 插件入口已有修复方案但尚未发布。

#### IronClaw
- **热度：极低**
- **成熟度：早期**
- 唯一大型功能 PR 被关闭且未合并，缺乏社区反馈和替代实现证据。

#### OpenHuman
- **热度：无**
- **成熟度：无法判断**
- 24 小时无活动，不代表项目整体停滞，但当日没有可用交付信号。

---

## 7. 值得关注的趋势信号

### 趋势一：个人 AI 助手的核心竞争力正从“模型能力”转向“任务是否可靠完成”

多个项目同时出现消息漏发、重复发送、Cron 状态分裂、子代理结果丢失和会话重置后不可投递。技术决策者应优先投资：

- 投递 ACK；
- 幂等键与去重；
- 有界重试；
- 持久化任务状态；
- 明确的失败恢复路径；
- 可审计的人工接管入口。

### 趋势二：长上下文治理必须前移到数据读取层

`full_history` 饱和、23 万事件扫描延迟和 Dreaming 容量淘汰表明，仅依赖最终 Prompt 截断已经不够。未来架构需要：

- 历史查询直接使用覆盖索引；
- 按 Token、消息数、时间跨度进行预算；
- 区分“展示历史”“模型上下文”“长期记忆”；
- 为 `/new`、reset、迁移等操作提供不扫描旧历史的逃生路径。

### 趋势三：插件生态进入“安全审查与供应链治理阶段**

OpenClaw 的安装授权、历史 PR 审查和日志脱敏，与 Hermes 的 WebSocket 作用域票据、NanoBot 的 OS 沙箱诉求共同表明：

> 插件能力越强，权限、来源、安装时机和日志数据就越需要成为一等安全对象。

未来竞争点不只是插件数量，而是**可审计、可撤销、最小权限和供应链可验证**。

### 趋势四：升级路径正在成为独立产品模块

OpenClaw 多安装源冲突、Hermes 配置迁移损坏、QwenPaw 无版本出口，说明“升级”已是高风险用户旅程。理想架构应具备：

- 明确识别 App/npm/Git/systemd/Docker 的安装来源；
- 迁移前备份和自动回滚；
- 配置 schema 版本化；
- stable/beta/canary 的固定分支策略；
- 修复是否进入目标 stable 的自动验收。

### 趋势五：固定任务将更多采用“确定性脚本优先、LLM 按需介入”

NanoBot 的无 LLM Automations、QwenPaw 的任务级 `thinking_level`、OpenClaw 的 Cron fallback 都指向同一方向：

- 固定监控、格式转换和数据采集不必每轮调用模型；
- LLM 应用于异常判断、语义决策和自然语言汇报；
- 调度系统需要原生支持超时、并发、重试、退出码和成本预算。

### 趋势六：轻量化与平台化将长期并存

- OpenClaw、Hermes 代表平台化；
- NanoBot、PicoClaw 代表轻量与渠道接入；
- QwenPaw 代表垂直任务平台；
- LobsterAI、IronClaw 仍在桌面与服务边界探索阶段。

生态不会迅速收敛为单一赢家。更可能形成的是：**平台层、渠道层、桌面层和任务层相互组合**的格局。

---

## 结论

2026-12-06 的生态关键词是：**高活跃、强扩张、重可靠性**。

OpenClaw 以显著的社区规模和功能覆盖保持领先，但其当前最大挑战已不是需求不足，而是把大量修复可靠地同步到稳定版本，并建立资源预算、投递确认和安全治理基线。Hermes Agent 展现出最激进的运行时扩展方向，但 Canary、Cron 和 Desktop 回归显示其仍需质量收敛；NanoBot 和 QwenPaw 则分别以轻量多端体验、浏览器与调度能力建立差异化。

对开发者和决策者而言，最值得投入的已不是再增加一个渠道或插件，而是建设五项基础能力：

1. **可靠消息投递与任务状态机；**
2. **长上下文和内存预算；**
3. **插件及工具执行的强制安全边界；**
4. **统一升级、配置迁移和版本同步机制；**
5. **面向用户的可观测错误与恢复流程。**

这些能力将决定下一阶段个人 AI 助手能否从“功能丰富的演示项目”真正升级为“可信的长期运行系统”。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报（2026-12-06）

> 数据范围：过去 24 小时 GitHub Issues/PR 更新。  
> 活跃度判断基于已提供的 Issue、PR 状态及摘要；未提供完整评论正文，因此对评论情绪的判断以摘要和可见互动数据为依据。

## 1. 今日速览

过去 24 小时共更新 **2 个 Issues、26 个 PR**，其中 **3 个 PR 仍待合并、23 个已合并或关闭**，整体开发吞吐较高。主要工作集中在 **WebUI 性能与交互修复、TUI 能力增强、模型配置与权限提示，以及 CI 稳定性**。Issue 侧出现了两个值得关注的方向：工具执行需要真正的操作系统级沙箱，以及 Automations 应支持无 LLM 的定时脚本执行。  
当前没有新版本发布；主干分支在一天内吸收大量 P2 级修复，发布节奏稳定，但 **沙箱安全能力和自动化运行模式尚未形成对应实现 PR**，仍是下一阶段的重要工程风险。

---

## 3. 项目进展

> “版本发布”无新增版本，按要求省略。

### WebUI 性能与工程质量

- [#7014 perf(session): serve the WebUI session list from covering indexes](https://github.com/HKUDS/nanobot/pull/7014)  
  通过覆盖索引优化 WebUI 会话列表读取，解决打开 Chats 面板或完成一轮对话时 SQLite 查询可能耗时数秒的问题。属于直接影响交互体验的性能修复。

- [#6997 perf(webui): reduce rendering work in chat, settings, and navigation](https://github.com/HKUDS/nanobot/pull/6997)  
  减少聊天、设置和导航中的无效渲染工作，包括优化音频表计帧处理、使用原生 textarea 尺寸能力等；目标是降低前端主线程压力，不改变网关行为和功能入口。

- [#7016 refactor: remove confirmed dead paths and stale UI resources](https://github.com/HKUDS/nanobot/pull/7016)  
  清理已失效的聊天落地页文案、旧批量归档弹窗及网关、客户端和测试夹具中的遗留路径。该 PR 明确不改变用户可见行为，主要价值是降低维护成本和代码复杂度。

- [#7009 enforce shared Toast feedback surface via ESLint and docs](https://github.com/HKUDS/nanobot/pull/7009)  
  建立共享 Toast 提示机制，并通过 ESLint 和文档约束后续代码统一使用该组件，减少手写提示框和反馈样式不一致的问题。

### WebUI 功能、配置与安全提示

- [#7011 clarify composer workspace permission labels and inline descriptions](https://github.com/HKUDS/nanobot/pull/7011)  
  将较模糊的权限名称统一调整为更易理解的“Workspace only / Full access”，并在编辑器中补充权限边界说明，让用户更容易判断工具能够访问哪些文件。

- [#7015 show document attachment filenames and harden temporary chat safeguards](https://github.com/HKUDS/nanobot/pull/7015)  
  文档附件卡片改为展示真实文件名；拒绝不可安全预览的 PDF/Office 文件，并强化临时聊天的防护逻辑，减少附件预览和临时会话相关风险。

- [#7004 distinguish automatic Chats panel pinning from explicit user pins](https://github.com/HKUDS/nanobot/pull/7004)  
  修复受限视图中浮动 Chats 面板默认固定带来的遮挡问题，同时继续尊重用户显式固定操作，改善窄屏和移动端体验。

- [#7012 improve pairing popup, channel install preview, and setup UX](https://github.com/HKUDS/nanobot/pull/7012)  
  改进渠道配对弹窗、渠道安装预览和初始化流程，降低用户理解配置及授权步骤的成本。

### 模型配置与错误反馈

- [#7003 improve model setup validation, save flow, provider ordering, and local model loading](https://github.com/HKUDS/nanobot/pull/7003)  
  修复将上游 HTTP 401/403 错误误报为“未配置”的问题，并改善模型目录加载错误提示、保存流程、供应商排序和本地模型加载体验。

- [#7006 add model setup and disconnect feedback, hashchange auth, and recovery guidance](https://github.com/HKUDS/nanobot/pull/7006)  
  针对未配置模型时发送消息无反馈、断开连接提示不足及部分认证跳转问题增加可见提示和恢复指引，降低新用户遇到故障时的“黑盒感”。

- [#7005 guard unsaved runtime config, add restart toast, and restore mobile sign out](https://github.com/HKUDS/nanobot/pull/7005)  
  为手工修改但尚未保存的运行时配置增加离开页面保护，补充重启反馈，并恢复移动端退出登录能力。

### TUI 与终端集成

- [#7013 restore the active chat after a terminal restart (OSC 7577)](https://github.com/HKUDS/nanobot/pull/7013)  
  借助 OSC 7577 Program Resume Protocol，在支持的终端中重启后恢复原聊天，而不是显示 shell 或新建会话。

- [#7008 report pane status via OSC 7501](https://github.com/HKUDS/nanobot/pull/7008)  
  通过 OSC 7501 向兼容终端报告面板处于工作中、等待处理或已有结果的状态，改善多窗格使用时的可见性。

- [#7001 edit a previous message with double Escape](https://github.com/HKUDS/nanobot/pull/7001)  
  在空闲聊天中双击 Escape 可选择上一条用户消息进行编辑，使输入错误能在原会话中纠正，而不必重新发起任务。

- [#7010 reuse compatible system Bun in source checkouts](https://github.com/HKUDS/nanobot/pull/7010)  
  源码运行时优先复用 PATH 中兼容的 Bun 版本，避免因下载超时就无法启动 TUI；不兼容版本仍会触发相应处理。

### CLI、渠道与 CI

- [#7002 surface static websocket errors, preserve host, clarify lifecycle and PATH](https://github.com/HKUDS/nanobot/pull/7002)  
  改善 WebSocket 静态配置错误的输出、host 保留、生命周期说明及 PATH 提示，使 CLI 启动和排障更直观。

- [#7007 use ctrace coverage core with --cov-context on Python 3.14](https://github.com/HKUDS/nanobot/pull/7007)  
  修复 Python 3.14 下使用 `--cov-context` 的覆盖率采集失败，解决主干分支 CI 的确定性回归。

- [#5609 feat(email): add Microsoft delegated OAuth for Office365/Outlook](https://github.com/HKUDS/nanobot/pull/5609)  
  为 Office365/Outlook 邮箱接入增加 Microsoft delegated OAuth 授权码流程，以适应基础认证逐步退役的趋势。该 PR 仍为开放状态。

- [#5606 feat(email): filter by recipient alias](https://github.com/HKUDS/nanobot/pull/5606)  
  支持按收件人别名过滤邮件，使共享邮箱中不同地址或别名对应的助手能够只处理发给自己的消息。该 PR 仍为开放状态。

### 整体推进程度

今日 PR 工作已经从单纯 UI 修补扩展到 **性能、权限透明度、错误可观测性、终端恢复、邮箱认证及 CI 工具链**，说明项目正在从“功能可用”阶段向“可长期部署、可诊断、可多场景使用”推进。23 个 PR 合并或关闭，迭代效率较高；但多数工作仍标记为 P2，发布批次和回归验证情况需要持续关注。

---

## 4. 社区热点

### Issues

1. [#2569 Add OS-level sandboxing for tool execution via sandlock](https://github.com/HKUDS/nanobot/issues/2569)  
   - **互动：3 条评论、1 个赞；状态：开放**  
   - 诉求：当前 `ExecTool` 拥有 shell 与文件系统访问能力，安全控制主要依赖正则命令拦截和字符串级工作区路径检查，容易受到编码、别名及脚本语言等绕过手段影响。  
   - 社区关注点在于：项目是否能为工具执行提供真正由操作系统强制执行的边界，而不是仅依赖应用层检查。

2. [#6996 Run scheduled scripts directly from Nanobot Automations without an LLM](https://github.com/HKUDS/nanobot/issues/6996)  
   - **互动：2 条评论；状态：开放；创建于 2026-12-05**  
   - 诉求：允许 Automations 直接运行固定 Python 脚本，不再每次调用 LLM。  
   - 使用场景非常具体：Docker 内每分钟执行一次小型监控任务，平时无需产生内容，仅在失败时发送简短通知。

### Pull Requests

- [#5609 Microsoft delegated OAuth for Office365/Outlook](https://github.com/HKUDS/nanobot/pull/5609)  
  创建于 2026-08-30，至今仍开放，属于今日更新中持续时间最长的一批 PR。OAuth 替代基础认证是现实部署中的刚需，但也带来客户端配置、密钥管理、刷新令牌和安全审计等复杂度。

- [#5606 Filter email by recipient alias](https://github.com/HKUDS/nanobot/pull/5606)  
  同样自 2026-08-30 起持续开放，直接解决共享邮箱、多别名和多助手路由问题。其价值明确，但长期待审可能影响整体邮箱通道功能交付。

- [#6922 Keep topic titles in step with the current task](https://github.com/HKUDS/nanobot/pull/6922)  
  - P1 优先级；状态：关闭  
  - 解决同一聊天切换任务后仍保留旧主题名的问题，使后台任务、追问和手动重命名后的标题更一致。

> 注：数据中列出的 PR 评论数均为 `undefined`，因此无法基于“评论最多”可靠排序；上述热点结合可见互动、更新活跃度和持续时间筛选。

---

## 5. Bug 与稳定性

### 高优先级

- **[回归／CI，已修复]** [#7007 Python 3.14 + coverage 采集失败](https://github.com/HKUDS/nanobot/pull/7007)  
  `main` 分支在 Python 最新版及 3.14 Coverage 环境中发生确定性失败。PR 已通过设置 `COVERAGE_CORE=ctrace` 修复。  
  **影响：** 可能直接阻断主干 CI。  
  **状态：已有 fix PR，且已关闭。**

- **[功能不可见／认证流程，已修复]** [#7006 模型未配置、连接断开及认证跳转反馈缺失](https://github.com/HKUDS/nanobot/pull/7006)  
  新用户可能遇到发送消息无反馈、禁用按钮无说明、`hashchange` 认证状态处理异常等问题。  
  **影响：** 容易造成配置故障或连接故障被误判为产品无响应。  
  **状态：已有 fix PR，且已关闭。**

- **[配置错误误报，已修复]** [#7003 将 401/403 误报为模型未配置](https://github.com/HKUDS/nanobot/pull/7003)  
  上游鉴权失败与“尚未配置模型”使用同一状态，导致用户采取错误修复步骤。  
  **影响：** 模型接入排障困难，也可能掩盖密钥或权限错误。  
  **状态：已有 fix PR，且已关闭。**

### 中优先级

- **[性能退化，已修复]** [#7014 WebUI 会话列表查询耗时过长](https://github.com/HKUDS/nanobot/pull/7014)  
  打开 Chats 面板或结束一轮对话时，SQLite 查询可能阻塞数秒。  
  **状态：已有性能修复 PR，且已关闭。**

- **[前端性能，已修复]** [#6997 聊天、设置和导航渲染开销过高](https://github.com/HKUDS/nanobot/pull/6997)  
  通过减少重复渲染和音频表计更新降低交互延迟。  
  **状态：已有 fix/perf PR，且已关闭。**

- **[启动失败，已修复]** [#7010 TUI 因 Bun 下载超时无法启动](https://github.com/HKUDS/nanobot/pull/7010)  
  已安装兼容 Bun 时，源码启动器仍尝试下载新版；GitHub 超时会导致终端无法打开。  
  **状态：已有 fix PR，且已关闭。**

- **[配置丢失风险，已修复]** [#7005 未保存运行时配置缺少退出保护](https://github.com/HKUDS/nanobot/pull/7005)  
  用户修改 host、port、proxy、sandbox launcher、session TTL 等配置后离开页面，可能丢失修改。  
  **状态：已有 fix PR，且已关闭。**

- **[WebSocket／CLI 错误不可见，已修复]** [#7002 静态 WebSocket 校验错误和生命周期提示不足](https://github.com/HKUDS/nanobot/pull/7002)  
  错误信息格式、host 保留和 PATH 提示不清晰，增加部署排障难度。  
  **状态：已有 fix PR，且已关闭。**

### 低至中优先级

- [#7004 浮动 Chats 面板在受限视图中错误固定](https://github.com/HKUDS/nanobot/pull/7004)：已有修复，已关闭。  
- [#7015 文档附件文件名缺失、PDF/Office 预览及临时聊天防护不足](https://github.com/HKUDS/nanobot/pull/7015)：已有修复，已关闭。  
- [#7012 配对弹窗、渠道安装预览和 setup UX 问题](https://github.com/HKUDS/nanobot/pull/7012)：已有修复，已关闭。  
- [#7016 已移除的 UI 路径和过期资源遗留](https://github.com/HKUDS/nanobot/pull/7016)：属于维护性清理，已关闭。

### 尚未形成修复闭环的安全问题

- [#2569 工具执行缺少 OS 级沙箱](https://github.com/HKUDS/nanobot/issues/2569)  
  现有正则和路径字符串检查可能被绕过。**当前未见明确对应的实现 PR。**  
  **严重度：中高；在面向不受信任用户、代码执行或多租户场景中应上升为高优先级。**

---

## 6. 功能请求与路线图信号

### 6.1 无 LLM 的定时脚本执行

- 需求来源：[#6996](https://github.com/HKUDS/nanobot/issues/6996)  
- 用户希望 Automations 直接执行固定脚本，仅在脚本失败或产生结果时触发通知。  
- **路线图判断：较可能纳入下一版本或近期版本。**  
  理由是该需求能显著降低固定监控任务的 token 成本、延迟和模型调用复杂度，而且实现边界相对明确。不过需要补充脚本超时、退出码、并发、环境变量、权限及失败重试策略。

### 6.2 基于 Sandlock 的操作系统级沙箱

- 需求来源：[#2569](https://github.com/HKUDS/nanobot/issues/2569)  
- **路线图判断：属于高价值安全路线，但短期合入概率低于 #6996。**  
  该方案会改变工具执行模型，需要处理 Linux/平台兼容、依赖安装、临时文件、网络访问、子进程和跨平台降级。当前 Issue 尚未关联可见实现 PR，因此更适合作为独立安全里程碑，而不是普通补丁。

### 6.3 Office365/Outlook OAuth 与邮箱别名路由

- [#5609 Microsoft delegated OAuth](https://github.com/HKUDS/nanobot/pull/5609)  
- [#5606 recipient alias filtering](https://github.com/HKUDS/nanobot/pull/5606)  
- **路线图判断：需求明确、已有实现，适合进入下一批邮箱增强。**  
  OAuth 是 Office365 基础认证退役后的兼容刚需；别名过滤则是共享收件箱场景的直接需求。当前瓶颈主要是长期 PR 审查与维护者响应，而非需求可行性。

### 6.4 TUI 工作流增强

- [#7001 双 Escape 编辑上一条消息](https://github.com/HKUDS/nanobot/pull/7001)  
- [#7008 OSC 7501 状态报告](https://github.com/HKUDS/nanobot/pull/7008)  
- [#7013 OSC 7577 会话恢复](https://github.com/HKUDS/nanobot/pull/7013)  
- **路线图判断：相关 PR 已关闭，说明这些方向已获得实现认可。**  
  后续重点应是兼容性测试、终端降级行为和文档说明，而不是继续扩大协议范围。

### 6.5 权限边界可视化

- [#7011 明确 Workspace only / Full access 标签](https://github.com/HKUDS/nanobot/pull/7011)  
- **路线图判断：已实现，并与 #2569 暴露出的权限理解需求形成互补。**  
  UI 标签能提高可见性，但不能替代 OS 级强制隔离；两者应分别推进。

---

## 7. 用户反馈摘要

### 工具执行安全边界不足

在 [#2569](https://github.com/HKUDS/nanobot/issues/2569) 中，用户指出当前 shell 执行和文件系统访问控制主要依赖可绕过的正则与路径字符串检查。该反馈反映出用户对 **Agent 实际权限边界、可审计性和恶意输入防护** 的要求已明显提高；单纯在 UI 中提示“工作区权限”不足以建立真正的安全信任。

### 固定、高频自动化任务成本不合理

[#6996](https://github.com/HKUDS/nanobot/issues/6996) 展示了每分钟运行相同 Python 监控脚本的真实场景。用户希望在没有新信息时不触发模型，只在失败时收到简短通知。其核心不满是：固定脚本任务不应反复付出 LLM 推理成本和延迟。整体上，这属于明确的效率诉求，而非功能偏好。

### 邮箱认证与共享路由仍需完善

[#5609](https://github.com/HKUDS/nanobot/pull/5609) 和 [#5606](https://github.com/HKUDS/nanobot/pull/5606) 反映出两类实际部署问题：

- Office365/Outlook 正在淘汰基础认证，OAuth 是继续使用邮箱通道的现实前提。
- 同一收件箱可能绑定多个地址、别名或助手实例，需要按收件人准确路由，避免所有邮件都被同一实例处理。

### WebUI 的主要不满集中于“静默失败”和操作反馈

从 [#7006](https://github.com/HKUDS/nanobot/pull/7006)、[#7003](https://github.com/HKUDS/nanobot/pull/7003)、[#7005](https://github.com/HKUDS/nanobot/pull/7005) 和 [#7002](https://github.com/HKUDS/nanobot/pull/7002) 可以归纳出：用户最不满意的是 **错误不可见、状态误报、配置修改可能丢失，以及缺少恢复指引**。这一轮修复明显以改善可诊断性和减少“黑盒故障”为目标。

### 当前没有足够数据判断整体满意度

数据未提供 Issue 评论正文及 PR 评审明细，无法判断用户是否认可修复效果，也无法统计新增满意度反馈。现有 2 个 Issues 共获得 **5 条评论、1 个赞**，样本较小，因此不宜据此推断整体社区口碑。

---

## 8. 待处理积压

### 长期开放的 Issue

- [#2569 Add OS-level sandboxing for tool execution via sandlock](https://github.com/HKUDS/nanobot/issues/2569)  
  创建于 2026-03-27，更新于 2026-12-05，仍处于开放状态。  
  **风险：** 这是目前最值得维护者明确排期的高价值 Issue。它直接关系到 Agent 执行任意 shell 时的隔离能力；若因平台支持或依赖问题暂不实现，建议至少给出阶段性安全说明、威胁模型和替代缓解方案。

### 长期开放的 PR

- [#5609 Microsoft delegated OAuth for Office365/Outlook](https://github.com/HKUDS/nanobot/pull/5609)  
  创建于 2026-08-30，更新于 2026-12-05，仍开放。  
  **建议：** 明确是否进入目标版本，并拆分 OAuth 核心、配置文档和测试等可审查单元。

- [#5606 Filter email by recipient alias](https://github.com/HKUDS/nanobot/pull/5606)  
  创建于 2026-08-30，更新于 2026-12-05，仍开放。  
  **建议：** 优先完成安全审查和共享邮箱场景测试，避免长期 PR 因目标分支变化持续增加合并成本。

### 仍待合并的 PR

数据概览显示过去 24 小时共有 **3 个 PR 待合并**，展示列表中明确开放的有：

- [#5609](https://github.com/HKUDS/nanobot/pull/5609)
- [#5606](https://github.com/HKUDS/nanobot/pull/5606)

另一个待合并 PR 未出现在展示的前 20 条中，无法确认编号。维护者宜尽快完成 PR 队列盘点，避免已关闭的大量工作与少量长期开放项之间形成交付积压。

---

## 项目健康度结论

**总体健康度：良好偏高。** 24 小时内 26 个 PR 更新、23 个合并或关闭，WebUI、TUI、邮件、CLI 和 CI 多条线均有实质推进，性能和可诊断性问题得到集中修复；PR 评论数普遍为 `undefined`，暂未看到明显审查拥堵迹象。  
主要风险集中在三个方面：

1. **安全能力滞后：** [#2569](https://github.com/HKUDS/nanobot/issues/2569) 指向的工具执行隔离缺口仍未见实现闭环。  
2. **长期 PR 积压：** [#5609](https://github.com/HKUDS/nanobot/pull/5609) 与 [#5606](https://github.com/HKUDS/nanobot/pull/5606) 自 8 月起仍开放。  
3. **发布可见度不足：** 当日没有新版本，虽然主干修复吞吐很高，但用户需要等待版本发布才能实际获得这些改进。

下一阶段建议优先明确沙箱安全路线、收敛长期 PR 队列，并尽快打包发布当前 WebUI 性能与配置体验修复。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**日期：2026-12-06**  
**统计窗口：过去 24 小时**  
**数据来源：GitHub Issues / Pull Requests**

---

## 1. 今日速览

过去 24 小时，PicoClaw 共更新 **3 个 Issue**（2 个开放、1 个关闭）和 **4 个 PR**（4 个均已关闭，未发现仍待合并的 PR）。  
今日 Issue 讨论集中在 **Slack 媒体上传失败、Telegram 附件下载绕过代理配置、WhatsApp 官方 Business Cloud API 接入**三类问题上，分别覆盖稳定性、网络兼容性和渠道扩展能力。  
PR 侧没有新的代码合并待办记录，主要是历史 PR 被关闭或合并；其中涉及 **WebSocket 鉴权修复、CI 定时同步任务调整，以及多项历史修复汇总**。  
今日无新版本发布，当前项目以**问题收敛、渠道能力补强和历史 PR 清理**为主，整体活跃度**中等偏低**，尚未形成明显的版本交付或大规模功能推进信号。

---

## 2. 版本发布

过去 24 小时**无新版本发布**，因此暂无版本更新说明、破坏性变更或迁移事项。

---

## 3. 项目进展

### 已关闭的重要 PR

#### PR #2363：修复 WebSocket 鉴权并统一 Header 大小写

- **状态：** CLOSED
- **类型：** Bug 修复
- **关联 Issue：** [#2354](https://github.com/sipeed/picoclaw/issues/2354)
- **链接：** [PR #2363](https://github.com/sipeed/picoclaw/pull/2363)
- **推进内容：**
  - 修复 WebSocket 认证相关问题；
  - 统一 WebSocket 请求 Header 的大小写，提升不同服务端实现之间的兼容性；
  - 属于渠道连接稳定性方向的修复。
- **状态判断：** PR 已关闭，但数据中未明确说明是“已合并后关闭”还是“未合并关闭”，需以 GitHub 页面最终合并状态为准。若未合入主线，则对应问题可能仍未解决。

#### PR #2516：关闭每日自动 sync-rebase 定时任务

- **状态：** CLOSED
- **类型：** CI 维护
- **链接：** [PR #2516](https://github.com/sipeed/picoclaw/pull/2516)
- **推进内容：**
  - 移除 `sync-rebase` 工作流每日 `0 0 * * *` 的定时执行；
  - 保留通过 `workflow_dispatch` 手动触发的能力；
  - 不涉及产品代码变更，主要减少自动同步任务对仓库和 CI 资源的持续影响。
- **状态判断：** 有助于降低自动化维护噪音和潜在冲突，但对终端用户功能没有直接提升。

#### PR #1555：汇总合并 #1390、#1389、#1383、#1381

- **状态：** CLOSED
- **类型：** 修复集合
- **链接：** [PR #1555](https://github.com/sipeed/picoclaw/pull/1555)
- **推进内容：**
  - 汇总并合并多个历史修复 PR；
  - 由于摘要未列出具体修复项，无法从当前数据确认其对应的功能范围。
- **状态判断：** 属于历史修复整合，不宜将其计为今日新增功能。

#### PR #1560：汇总合并 #1312、#1311、#1308

- **状态：** CLOSED
- **类型：** 修复集合
- **链接：** [PR #1560](https://github.com/sipeed/picoclaw/pull/1560)
- **推进内容：**
  - 汇总多个较早提交的修复；
  - 当前摘要未提供具体变更细节及最终合入状态。
- **状态判断：** 更偏向历史 PR 收尾，对今日产品能力增量有限。

### 整体进展评估

- **功能新增：** 今日无明确新功能 PR 合入记录。
- **稳定性：** WebSocket 鉴权方向有明确修复 PR，但今日 PR 更新大多为关闭记录，实际进入主线的改动数量可能有限。
- **工程维护：** CI 定时任务被关闭，减少了不必要的自动化操作。
- **项目向前程度：** 今日整体属于**中等偏低幅度的维护推进**；核心价值更多体现在问题定位、历史 PR 整理和渠道兼容性准备，而非版本级能力跃升。

---

## 4. 社区热点

### 1. Telegram 附件下载绕过代理配置

- **Issue：** [#3477](https://github.com/sipeed/picoclaw/issues/3477)
- **状态：** OPEN，标记为 `stale`
- **评论数：** 2
- **核心诉求：**
  - Telegram Bot API 请求使用 `settings.proxy`；
  - 但 `getFile` 成功获取下载地址后，附件实际下载使用直连；
  - 在只能通过代理访问 Telegram 的网络中，文件下载可能长期挂起或失败。
- **用户需求：**
  - 代理配置应覆盖 Telegram API 和媒体文件下载的完整链路；
  - 需要统一渠道网络出口，避免“API 可用但附件不可用”的半失效状态。
- **社区信号：** 当前评论量不高，但问题直接影响受限网络环境中的可用性，具有较高实用价值。

### 2. Slack 无法附加图片媒体内容

- **Issue：** [#3338](https://github.com/sipeed/picoclaw/issues/3338)
- **状态：** CLOSED，标记为 `stale`
- **评论数：** 6，为今日评论最多的条目
- **根因：**
  - `SendMedia` 构造 `slack.UploadFileParameters` 时未设置 `FileSize`；
  - slack-go SDK 在发起网络请求前即因文件大小为 0 拒绝上传。
- **用户诉求：**
  - 恢复 Slack 图片、文件等媒体发送能力；
  - 避免 SDK 参数构造错误导致所有上传失败。
- **社区信号：** 这是今日讨论最充分的 Issue，评论数明显高于其他问题，说明媒体发送是较明确的实际使用痛点。Issue 虽已关闭，但当前数据未显示对应修复 PR 合入，需确认关闭原因是否已完成修复。

### 3. 请求接入 WhatsApp Business Cloud API

- **Issue：** [#3487](https://github.com/sipeed/picoclaw/issues/3487)
- **状态：** OPEN
- **创建时间：** 2026-12-06
- **评论数：** 0
- **核心诉求：**
  - 增加基于 Meta 官方 WhatsApp Business Cloud API 的渠道；
  - 现有两条 WhatsApp 路径分别基于非官方 WebSocket 桥接和 `whatsmeow` 个人号二维码配对；
  - 官方 Cloud API 可提供更适合企业场景的托管、合规和业务集成路径。
- **用户需求：**
  - 企业号接入；
  - 官方支持的 Business Cloud API；
  - 降低个人号或非官方桥接带来的稳定性、账号风险及部署成本问题。
- **社区信号：** Issue 刚创建，尚无讨论，但属于清晰且具有战略意义的渠道扩展请求。

### 其他 PR

- [PR #2363](https://github.com/sipeed/picoclaw/pull/2363)：WebSocket 鉴权和 Header 标准化，今日 PR 中最直接对应运行时稳定性。
- [PR #2516](https://github.com/sipeed/picoclaw/pull/2516)：CI 定时同步任务调整，偏工程维护。
- [PR #1555](https://github.com/sipeed/picoclaw/pull/1555)、[PR #1560](https://github.com/sipeed/picoclaw/pull/1560)：历史修复集合，主要影响 PR 治理，不属于当前热点讨论。

---

## 5. Bug 与稳定性

按对用户即时可用性的影响排序：

### 高：Telegram 附件下载绕过代理

- **Issue：** [#3477](https://github.com/sipeed/picoclaw/issues/3477)
- **影响：**
  - Bot API 调用可能正常，但图片、文件下载卡住或失败；
  - 对代理网络、跨区域网络和企业环境尤其不友好；
  - 表现为渠道功能不完整，且故障点隐蔽。
- **修复 PR：** 当前数据中**未发现明确关联的 fix PR**。
- **风险判断：** 虽标记为 `stale`，但问题仍有明确复现机制，建议重新激活并优先处理。

### 中：Slack 所有媒体上传均失败

- **Issue：** [#3338](https://github.com/sipeed/picoclaw/issues/3338)
- **影响：**
  - Slack 图片和文件无法发送；
  - 错误发生于本地 SDK 参数校验阶段，网络层甚至不会收到请求；
  - 属于可确定复现、可直接修复的功能性 Bug。
- **修复 PR：** 当前数据中**未发现明确关联的 fix PR**。
- **风险判断：** Issue 已关闭，但缺少修复 PR 证据；需确认是否通过其他提交解决，或因 stale 流程自动关闭。

### 中：WebSocket 认证和 Header 兼容性

- **相关 PR：** [PR #2363](https://github.com/sipeed/picoclaw/pull/2363)
- **关联 Issue：** [#2354](https://github.com/sipeed/picoclaw/issues/2354)
- **影响：**
  - 可能导致 WebSocket 渠道无法认证、连接失败或因 Header 拼写差异而无法与目标服务建立连接。
- **修复 PR：** 已有对应 PR。
- **风险判断：** 修复方向明确，但仅凭“CLOSED”状态无法确认是否已经进入主线。

### 低：CI 定时 sync-rebase 任务

- **相关 PR：** [PR #2516](https://github.com/sipeed/picoclaw/pull/2516)
- **影响：**
  - 不属于产品运行 Bug；
  - 主要影响仓库维护效率、资源消耗和自动化行为。
- **修复 PR：** 已通过对应 PR 处理。
- **风险判断：** 对用户影响较低。

---

## 6. 功能请求与路线图信号

### WhatsApp 官方 Business Cloud API 渠道

- **请求来源：** [Issue #3487](https://github.com/sipeed/picoclaw/issues/3487)
- **需求方向：**
  - 新增官方 Meta WhatsApp Business Cloud API 适配器；
  - 与现有 WhatsApp WebSocket、`whatsmeow` 路径并列，作为企业场景的官方渠道；
  - 需要处理 Access Token、Phone Number ID、消息模板、媒体上传、Webhook 验证及错误重试等能力。
- **路线图判断：**
  - 该请求与 PicoClaw 多渠道扩展定位高度一致，具备进入后续版本的可能；
  - 但它是较大的渠道集成工作，涉及官方 API 生命周期、认证方式、计费与业务模板约束；
  - 当前没有对应实现 PR，也没有今日 PR 清单中的相关开发活动，因此暂不能判断已进入近期排期。
- **建议优先级：** 中高。若项目希望强化企业部署与官方渠道支持，可作为下一季度渠道能力重点之一。

### Telegram 全链路代理支持

- **需求来源：** [Issue #3477](https://github.com/sipeed/picoclaw/issues/3477)
- **路线图判断：**
  - 更接近现有 Telegram 渠道的稳定性修补，而非新功能；
  - 应将代理注入从 Bot API 客户端扩展到文件下载客户端或下载器；
  - 改动范围通常较小，可优先进入近期修复版本。
- **建议优先级：** 高，原因是影响核心渠道在受限网络中的可用性。

### Slack 媒体上传恢复

- **需求来源：** [Issue #3338](https://github.com/sipeed/picoclaw/issues/3338)
- **路线图判断：**
  - 属于明确缺陷修复，不应作为独立功能延后；
  - 需补齐 `FileSize` 等 SDK 必需参数，并增加图片、文件和空内容场景的测试；
  - 若 Issue 已关闭但没有修复 PR，建议确认关闭状态并恢复跟踪。
- **建议优先级：** 高。

---

## 7. 用户反馈摘要

### 真实痛点与使用场景

1. **受限网络环境下，Telegram 只能“半连接”**
   - 用户通过 `settings.proxy` 成功调用 Bot API，但下载照片或附件时仍走直连；
   - 最终表现为消息处理流程卡住，说明用户期待代理配置覆盖完整媒体链路。

2. **Slack 媒体发送完全不可用**
   - 用户不仅无法发送图片，也无法上传普通文件；
   - 根因清晰，是统一的多媒体消息场景失败，而非单一格式兼容问题。

3. **企业用户需要官方 WhatsApp 接入**
   - 用户明确指出当前两种 WhatsApp 路径都不是 Meta 官方 Business Cloud API；
   - 核心动机是减少非官方方案的账号与部署风险，并获得更稳定、可治理的企业渠道。

4. **WebSocket 服务兼容性影响渠道接入**
   - [PR #2363](https://github.com/sipeed/picoclaw/pull/2363) 聚焦认证和 Header 命名，说明用户在真实服务对接中可能遇到协议层差异，而不仅是业务逻辑问题。

### 满意度与关注方向

- 今日没有点赞数据可用于判断用户认可度。
- 正面信号主要来自社区提出了明确根因和复现路径，尤其是 [Issue #3338](https://github.com/sipeed/picoclaw/issues/3338)，说明问题描述质量较高，具备快速修复条件。
- 不满与风险信号集中在：频道级代理配置行为不一致、媒体上传能力整体失效、官方企业渠道缺失。
- Issue #3477 和 #3338 均带 `stale` 标记，但问题描述仍具有现实影响，说明自动 stale 标记与实际优先级之间可能存在偏差。

---

## 8. 待处理积压

### 应优先重新评估的 Issue

1. **[Issue #3477：Telegram 附件下载绕过代理](https://github.com/sipeed/picoclaw/issues/3477)**
   - 仍为 OPEN；
   - 没有明确修复 PR；
   - 问题清晰且直接影响受限网络环境，建议取消 stale 状态或补充当前处理结论。

2. **[Issue #3338：Slack 媒体上传失败](https://github.com/sipeed/picoclaw/issues/3338)**
   - 虽已 CLOSED，但没有可见的关联 fix PR；
   - 应确认关闭是因为已修复、重复，还是 stale 流程；
   - 若尚未修复，建议恢复 Issue，并补充回归测试。

3. **[Issue #3487：WhatsApp Business Cloud API](https://github.com/sipeed/picoclaw/issues/3487)**
   - 刚创建，尚无评论和实现 PR；
   - 需要维护者明确是否接受官方渠道路线，以及是否提供 Meta Cloud API 的最小可用范围和排期。

### PR 积压与状态核验

- 今日更新的 4 个 PR 全部处于 CLOSED 状态，数据中没有待合并 PR。
- [PR #2363](https://github.com/sipeed/picoclaw/pull/2363) 涉及实际运行时修复，应核实是否已合并，以及相关 Issue [#2354](https://github.com/sipeed/picoclaw/issues/2354) 是否同步关闭。
- [PR #1555](https://github.com/sipeed/picoclaw/pull/1555) 与 [PR #1560](https://github.com/sipeed/picoclaw/pull/1560) 汇总了较早时期的多项修复，需补充可追踪的变更清单，降低历史 PR 收尾带来的信息不透明问题。

---

## 今日结论

PicoClaw 今日没有版本发布，也没有新的待合并 PR，交付节奏偏慢；不过社区问题质量较高，已明确暴露 Slack 媒体上传、Telegram 代理链路和 WebSocket 鉴权三个可执行方向。  
从项目健康度看，当前呈现出“**用户需求明确、缺陷根因清晰，但发布与合入节奏不足**”的特征。短期应优先确认 Slack 修复是否真正落地并解决 Telegram 全链路代理问题；中期可评估将 WhatsApp Business Cloud API 纳入官方渠道路线图。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报

**日期：2026-12-06**  
**数据范围：过去 24 小时**  
**项目地址：https://github.com/nearai/ironclaw**

---

## 1. 今日速览

IronClaw 过去 24 小时整体活跃度偏低，共记录到 **0 条 Issue 更新、1 条 PR 更新及 0 个新版本发布**。唯一动态为 PR **#4264** 已关闭，该 PR 旨在为 Reborn 增加通过 Web API 直接创建自动化的能力。项目的日常讨论和需求反馈几乎为空，暂未出现明显的社区争议或紧急稳定性信号。当前状态更接近“**低活动、单功能变更后关闭、无发布落地**”，维护节奏及 PR 后续落地情况值得继续关注。

---

## 3. 项目进展

### PR #4264：新增直接创建 Automation 的 API

- **状态：** 已关闭，未合并  
- **规模：** XL  
- **风险评估：** 低  
- **影响范围：** `channel/web`、`docs`、`dependencies`  
- **贡献者：** 新贡献者  
- **作者：** [@ccw10](https://github.com/ccw10)  
- **链接：** https://github.com/nearai/ironclaw/pull/4264

**主要内容：**

- 新增需要身份验证的 `POST /api/webchat/v2/automations` 接口，用于通过 Reborn 直接创建自动化。
- HTTP 创建流程接入类型化的 `RebornServicesApi` 和 `AutomationProductFacade`。
- 避免处理程序直接调用面向模型的能力，体现出一定的接口分层设计。
- 引入共享的触发器创建逻辑，以减少不同自动化创建入口之间的重复实现。
- 同时涉及文档和依赖调整。

**推进程度：**

该 PR 覆盖了从 Web API 入口到自动化产品服务及触发器创建的关键链路，功能目标明确，且风险评估为低。不过，该 PR 最终处于 **CLOSED 而非 MERGED** 状态，因此不能确认其代码已经进入主干，也不能将“直接创建自动化”视为已经正式发布的能力。

若功能已由替代 PR、提交或其他实现承接，它可能代表 Reborn 自动化创建链路正在完善；若没有后续承接，则更可能意味着方案、接口设计或维护优先级仍需调整。

---

## 4. 社区热点

过去 24 小时没有新增或活跃 Issue，也没有可供比较的评论、点赞或讨论数据。因此，今日不存在明确的“社区最热门”议题。

### 唯一值得关注的 PR

- **PR #4264：feat(reborn): add direct automation creation endpoint**  
  https://github.com/nearai/ironclaw/pull/4264

**背后可能对应的诉求：**

- Web 端用户需要直接创建自动化，而不必完全依赖模型对话或能力分发流程。
- 外部集成方希望通过稳定、类型明确的 HTTP API 创建 Automation。
- 自动化创建逻辑需要统一，以降低 Web 入口、模型入口和其他调用路径之间的行为差异。

由于没有评论数据，上述诉求主要由 PR 描述推断，尚不能视为经过社区充分验证的普遍需求。

---

## 5. Bug 与稳定性

过去 24 小时未报告新的 Bug、崩溃或回归问题。

| 严重程度 | 问题 | 修复 PR |
|---|---|---|
| 无新增 | 今日没有 Issue 或 PR 摘要指向崩溃、回归或稳定性缺陷 | 不适用 |

PR #4264 标注为 **低风险**，且未显示异常修复内容，不应将其视为稳定性修复。需要注意的是，该 PR 尚未合并，因此不能据此判断相关链路已经在生产代码中得到验证。

---

## 6. 功能请求与路线图信号

### 直接创建 Automation

今日最明确的功能信号来自 PR #4264：

- **需求方向：** 为 Reborn Web Chat 增加直接创建自动化的认证 API。
- **用户价值：** 支持用户或外部客户端主动创建自动化，降低对模型驱动操作的依赖。
- **架构信号：** 使用 `RebornServicesApi` 与 `AutomationProductFacade`，并抽取共享触发器创建逻辑，显示项目正在强化 Reborn 的服务边界与多入口一致性。
- **文档信号：** PR 涉及文档，可能意味着该能力被定位为面向集成方或用户的正式接口。

### 下一版本可能性判断

由于过去 24 小时没有新版本发布，也没有其他开放 PR 提供明确承接信息，暂不能确认该功能会进入下一版本。

若后续出现以下情况，则其进入下一版本的概率将明显提高：

1. PR #4264 被重新开启，或以替代 PR 的形式重新提交；
2. `POST /api/webchat/v2/automations` 出现在主干分支或发布说明中；
3. 新版本发布说明中出现 Automation 创建 API、触发器创建复用或 Reborn API 分层等内容。

反向来看，如果该 PR 关闭后没有任何替代实现，则该需求可能暂缓，或被更上层的统一自动化接口方案取代。

---

## 7. 用户反馈摘要

过去 24 小时没有 Issue 评论或用户讨论数据，无法提炼真实用户痛点、具体使用场景或满意/不满意反馈。

根据 PR #4264 的描述，可以谨慎归纳出潜在使用场景：

- Web 用户希望通过明确的 API 创建自动化；
- 外部工具需要直接触发自动化配置；
- 产品希望减少对模型调用能力的依赖，提高创建流程的可控性；
- 多入口需要共享触发器创建逻辑，以保持行为一致。

这些均属于**由代码变更推断的潜在需求**，不是已验证的用户反馈。PR 页面当前未提供有效评论数、点赞数或维护者回复，因此也无法判断社区认可度及关闭原因。

---

## 8. 待处理积压

现有数据不足以确认长期未响应的重要 Issue 或 PR，也没有可列出的开放 Issue 积压。

需要维护者关注的事项：

1. **确认 PR #4264 的关闭原因**  
   https://github.com/nearai/ironclaw/pull/4264  
   该 PR 涉及 XL 规模改动和 API 设计，但最终未合并。应确认其是被替代、主动放弃，还是因架构调整暂缓。

2. **明确替代实现与路线图归属**  
   如果直接创建 Automation 的能力仍然计划推进，建议补充关联 PR、目标版本或替代设计，避免需求信号流失。

3. **关注 Reborn API 的接口一致性**  
   当前 PR 同时涉及 Web Channel、服务 API、Product Facade、触发器创建、文档和依赖，建议在后续实现中明确兼容性边界和版本策略。

---

## 今日结论

IronClaw 今日处于**低活跃度状态**：没有新 Issue、没有版本发布，仅有一个面向 Reborn 自动化创建能力的大型低风险 PR 被关闭。项目没有出现新的 Bug 或社区冲突信号，但 PR #4264 未合并，使功能推进状态存在不确定性。当前最值得维护者跟进的是：**确认该 API 是否已有替代实现，以及它是否会进入后续版本。**

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**日期：2026-12-06**  
**数据范围：过去 24 小时 GitHub 活动**

## 1. 今日速览

- 过去 24 小时共更新 **2 条 Issues**、**1 条 PR**，均处于开放状态，暂无 Issue 关闭或 PR 合并记录。
- 今日没有发布新版本，因此暂无可确认的版本级功能更新或迁移事项。
- 主要反馈集中在两个方向：**账号风控与解封流程**，以及 **Skill 路径边界判断可能存在目录越界风险**。
- 今日唯一 PR `#3305` 拟改善仅支持 Web 插件的打开方式，并关联修复 Issue `#3289`，但尚未进入待合并队列。
- 项目当前活跃度偏低但技术信号明确：安全与稳定性问题较突出，功能修复已有推进迹象，整体健康度评估为**一般偏关注**。

---

## 2. 版本发布

过去 24 小时**无新版本发布**。

---

## 3. 项目进展

### 插件打开体验修复（待合并）

- **PR**：[`#3305 fix(dsh): open web-only plugins from settings`](https://github.com/netease-youdao/LobsterAI/pull/3305)
- **状态**：开放，尚未合并；创建于 2026-12-06。
- **内容**：为 Settings 中仅支持 Web 的插件增加 **“Open in full DSH view”** 操作。该类插件目前虽能显示在设置页，但没有可直接打开的入口。
- **关联 Issue**：[`#3289`](https://github.com/netease-youdao/LobsterAI/issues/3289)。
- **实现路径**：复用现有的 ecosystem-window 打开机制，不涉及新的底层插件系统重构。

**推进判断**：  
该 PR 已形成较明确的用户路径修复方案，但目前没有评审、CI 结果或合并记录。其落地将改善 Web-only 插件的可发现性与可用性，但暂时还不能计入已发布能力。

---

## 4. 社区热点

> 今日所有 Issue/PR 均只有 1 条或未确认评论，暂无高点赞讨论；“热点”主要依据技术影响与用户影响判断。

### 账号风控禁用与人工复核诉求

- **Issue**：[`#3304 申诉：账号被禁用，申请复核解封`](https://github.com/netease-youdao/LobsterAI/issues/3304)
- **作者**：`@Zhwwory`
- **互动情况**：1 条评论、0 个点赞。
- **用户诉求**：用户称客户端提示“账号已禁用”，无法进入应用，希望人工复核并解封。
- **背景**：用户说明曾在本机使用第三方脚本或插件，调用内置模型接口完成每日签到；现已停止相关行为，并表示仅为个人使用、未商业化或共享额度。
- **诉求本质**：用户希望区分“自动化调用导致的风控命中”与“恶意滥用”，并提供可申诉、可复核的账号恢复渠道。

### Skill 路径包含判断可能存在目录边界缺陷

- **Issue**：[`#3303 skillManager.ts: startsWith(normalizedRoot) omits path separator and matches sibling directories`](https://github.com/netease-youdao/LobsterAI/issues/3303)
- **作者**：`@fazralbs`
- **互动情况**：1 条评论、0 个点赞。
- **问题描述**：`skillManager.ts` 使用 `normalizedBaseDir.startsWith(normalizedRoot)` 判断目录包含关系，但没有验证路径分隔符边界，可能将同根目录下、名称相近的兄弟目录误判为位于目标目录内。
- **诉求本质**：属于路径隔离与文件访问边界问题，可能影响 Skill 加载范围、插件资源目录权限或潜在越权访问，应优先进行安全验证。

---

## 5. Bug 与稳定性

### 严重：Skill 路径边界判断可能失效

- **Issue**：[`#3303`](https://github.com/netease-youdao/LobsterAI/issues/3303)
- **风险点**：`startsWith` 仅按字符串前缀判断目录关系，未附加路径分隔符边界。
- **潜在影响**：
  - 错误加载目标目录之外的 Skill；
  - 混淆 Skill 文件的隔离边界；
  - 在权限校验或资源访问场景中形成越权风险。
- **修复 PR**：截至日报时间，**暂无直接关联 fix PR**。
- **建议**：维护者应尽快确认复现条件，并将路径判断改为带目录边界校验的实现，例如同时验证 `path.relative` 不以 `..` 开头且不是绝对路径，或比较 `normalizedRoot + path.sep` 前缀。

### 中等：Web-only 插件在设置页无法打开

- **Issue**：[`#3289`](https://github.com/netease-youdao/LobsterAI/issues/3289)
- **修复 PR**：[`#3305`](https://github.com/netease-youdao/LobsterAI/pull/3305)
- **影响**：相关插件虽然出现在 Settings 中，但用户无法从对应条目进入，可能被误认为插件不可用或安装失败。
- **修复状态**：已有 PR，但尚未合并。
- **严重程度**：以功能和可发现性问题为主，不属于核心进程崩溃，但会直接影响插件使用闭环。

### 高：账号被风控禁用后的恢复路径不足

- **Issue**：[`#3304`](https://github.com/netease-youdao/LobsterAI/issues/3304)
- **影响**：用户无法登录桌面客户端，也无法进入应用使用既有能力。
- **修复状态**：属于账号/运营处置问题，当前数据中**未见产品侧修复 PR**。
- **严重程度**：对受影响用户属于阻断性问题，但目前仅确认单一案例，尚不足以判断是否存在系统性故障。

> 今日数据中未出现新的崩溃、回归、启动失败或数据损坏报告。

---

## 6. 功能请求与路线图信号

### 已出现明确实现方案的 Web-only 插件入口

- **关联 Issue**：[`#3289`](https://github.com/netease-youdao/LobsterAI/issues/3289)
- **候选 PR**：[`#3305`](https://github.com/netease-youdao/LobsterAI/pull/3305)
- **判断**：该需求具备明确实现，并复用现有窗口打开机制，**较可能进入下一次代码合并或版本发布**，但需等待维护者评审与 CI 验证。

### 账号申诉与分级处置能力

- **来源**：[`#3304`](https://github.com/netease-youdao/LobsterAI/issues/3304)
- **潜在需求**：
  - 在客户端提示中提供人工申诉入口；
  - 展示封禁原因、命中规则类型及处理进度；
  - 对自动化调用、本地个人脚本等行为建立分级风控策略；
  - 提供申诉状态查询与结果通知。

该问题目前反映的是**运营与服务流程缺口**，尚无对应 PR，无法判断是否已进入产品路线图。

### Skill 目录访问安全加固

- **来源**：[`#3303`](https://github.com/netease-youdao/LobsterAI/issues/3303)
- **潜在需求**：统一封装目录包含判断，避免其他模块重复使用不安全的字符串前缀比较。
- **判断**：从安全影响看，优先级较高；若确认可复现，较可能作为近期稳定性或安全修复进入下一版本，但目前没有 PR 佐证。

---

## 7. 用户反馈摘要

### 账号禁用导致客户端不可用

- 用户在桌面端登录后收到“账号已禁用”提示，欢迎页跳转后直接报错，无法进入应用。
- 用户认可自身第三方签到脚本或插件可能触发服务端风控，并主动停止相关行为，希望获得人工复核机会。
- 核心痛点不在于完全拒绝自动化行为，而在于**缺少清晰的申诉、说明和恢复流程**。
- 对自动化行为的合理边界、额度滥用判定标准以及人工复核时效，用户仍有明显不确定感。
- 来源：[`#3304`](https://github.com/netease-youdao/LobsterAI/issues/3304)

### Skill 目录隔离问题由技术用户主动发现

- 用户定位到 `skillManager.ts` 中目录包含判断缺少路径分隔符边界。
- 这表明高级用户正在关注 Skill 加载和文件访问边界，项目的安全性、可扩展性是重要关注点。
- 当前没有更多用户反馈或点赞，尚不能判断影响是否已扩散到普通用户。
- 来源：[`#3303`](https://github.com/netease-youdao/LobsterAI/issues/3303)

### Web-only 插件入口体验不足

- 插件可出现在设置页，却缺少打开入口，形成“已展示但不可操作”的断点。
- PR `#3305` 的出现说明该问题已获得实现层面的响应，方向与用户诉求一致。
- 来源：[`#3289`](https://github.com/netease-youdao/LobsterAI/issues/3289)、[`#3305`](https://github.com/netease-youdao/LobsterAI/pull/3305)

---

## 8. 待处理积压

> 今日数据仅覆盖过去 24 小时，无法确认完整历史积压量；以下为本批条目中需要维护者优先跟进的事项。

1. **优先核查并修复 Skill 路径边界问题**  
   [`#3303`](https://github.com/netease-youdao/LobsterAI/issues/3303) 涉及潜在目录越界风险，建议确认影响范围、补充回归测试，并提供直接 fix PR。

2. **推动 Web-only 插件入口修复完成评审与合并**  
   [`#3305`](https://github.com/netease-youdao/LobsterAI/pull/3305) 尚未进入待合并状态，需检查 CI、交互一致性与 Web/桌面场景兼容性。

3. **及时响应账号申诉并明确处置结果**  
   [`#3304`](https://github.com/netease-youdao/LobsterAI/issues/3304) 已对客户端形成完全阻断。即便单次触发风控合理，也应向用户说明复核结论，避免长期悬置。

---

## 今日结论

LobsterAI 今日整体活动量较低，**没有版本发布，也没有代码正式合并**。不过，本批反馈揭示了两个值得重点关注的问题：一是 Skill 路径边界判断可能带来的安全风险，二是账号风控命中后缺少顺畅的人工恢复机制。与此同时，Web-only 插件无法打开的问题已有对应 PR，说明功能修复正在推进。

从项目健康度看，当前没有证据表明项目处于高频开发或发布节奏；用户影响最直接的是账号禁用和插件入口问题，而安全影响最突出的是 [`#3303`](https://github.com/netease-youdao/LobsterAI/issues/3303)。建议下一阶段优先完成路径安全修复、推进 [`#3305`](https://github.com/netease-youdao/LobsterAI/pull/3305) 合并，并尽快闭环 [`#3304`](https://github.com/netease-youdao/LobsterAI/issues/3304) 的申诉处理。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**日期：2026-12-06**  
**数据范围：过去 24 小时**  
**仓库：** [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw)

---

## 1. 今日速览

- 过去 24 小时共更新 **3 条 Issues**，均处于开放状态；另有 **17 条 PRs** 更新，其中 **16 条待合并、1 条关闭**。
- 今日贡献集中在 **Console 静态资源压缩、浏览器自动化稳定性、定时任务配置、模型服务重试及跨平台测试兼容** 等方向。
- [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) 报告 `full_history=true` 可能持续压满后端，并导致 QQ 绑定的大会话无法通过 `/new` 恢复，是当前较明确的高风险稳定性问题。
- 今日没有新版本发布；唯一关闭的 PR 是 Console 资源压缩实现 [#9079](https://github.com/agentscope-ai/QwenPaw/pull/9079)，另有多个同类或关联 PR 仍在评审中。
- 综合活跃度评估：**开发活跃度较高，合并吞吐偏低，稳定性风险上升**。单日 PR 更新量明显高于 Issue 数量，但待合并队列达到 16 条，表明评审与集成压力正在积累。

---

## 2. 版本发布

过去 24 小时**无新版本发布**，因此暂无需要说明的破坏性变更或迁移事项。

当前社区问题反馈基于 **QwenPaw 2.3.1-beta.2**，其中 [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) 明确指出相关代码路径在上游 `main` 分支仍然存在。

---

## 3. 项目进展

### 已合并或关闭的重要 PR

- **[#9079 — gzip text-based Console assets in ResponseCompressionMiddleware](https://github.com/agentscope-ai/QwenPaw/pull/9079)**  
  **状态：已关闭**  
  该 PR 扩展 `ResponseCompressionMiddleware` 的压缩范围，使 JavaScript、CSS、SVG、Web Manifest 等文本类 Console 资源可通过 gzip 返回。在没有反向代理或 CDN 的部署环境中，可直接降低首屏资源传输体积。  
  需要注意：今日数据中该 PR 标记为“已合并/关闭”，摘要未明确区分是合并还是主动关闭；同时 [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 和 [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) 仍在处理同一问题，可能存在重复方案或后续替代关系。

### 今日重点待合并 PR

尽管今日尚无明确的重要合并记录，活跃 PR 已覆盖多个关键方向：

- **Console 静态资源压缩**
  - [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)
  - [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)  
  两者均扩展 `ResponseCompressionMiddleware`，对 `application/javascript` 和 `text/css` 等资源启用 gzip。Issue [#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080) 给出的实测数据显示，最大资源包可由约 **2,020,026 B 降至 615,816 B，缩减约 69.5%**。

- **Console 外观设置**
  - [#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082)  
  新增欢迎页外观设置的第一部分，支持自定义欢迎语和描述，并提供恢复默认能力，对应 Issue [#8732](https://github.com/agentscope-ai/QwenPaw/issues/8732)。

- **浏览器等待参数修复**
  - [#9088](https://github.com/agentscope-ai/QwenPaw/pull/9088)  
  修复统一 Browser SDK 丢失显式 `timeout=0` 的问题。原有逻辑会将零值错误替换为默认 30 秒，影响 Playwright 页面及定位器等待行为，同时覆盖 CDP 页面加载处理。

- **Git 排除模式转义**
  - [#9087](https://github.com/agentscope-ai/QwenPaw/pull/9087)  
  对项目名中的 `[`、`]`、`#`、`!` 等 glob 特殊字符进行转义，避免生成的 Git 排除规则被解释为通配模式，从而提升项目任务文件的 `git check-ignore` 可靠性。

- **Linux 浏览器启动检测修复**
  - [#9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)  
  在 Linux 启动检测中排除非浏览器 URL 处理器，例如 KDE 的 `kfmclient`，避免 Playwright 将浏览器参数传给错误程序导致启动失败。

- **模型服务重试增强**
  - [#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)  
  针对 OpenAI 兼容网关返回 HTTP 200、随后在 SSE 流中发送无状态码“服务器繁忙”错误的场景，增加重试识别，减少瞬时服务过载被归类为未知错误的问题。

- **浏览器配置能力**
  - [#8029](https://github.com/agentscope-ai/QwenPaw/pull/8029)  
  允许配置移除 Playwright 默认启动参数，以解决持久化浏览器配置中扩展无法加载的问题；与 [#9084](https://github.com/agentscope-ai/QwenPaw/pull/9084) 的 CDP 身份配置文档完善形成配套。

- **定时任务推理级别覆盖**
  - [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626)  
  允许每个定时任务单独覆盖 `thinking_level`，避免数据采集、报告生成等工具型任务继承代理完整推理成本和延迟。该 PR 自 2026-11-08 创建后仍在推进，评审周期偏长。

### 整体推进程度

今日工作主要提升了项目的：

1. **Web Console 首屏传输效率**
2. **Browser SDK 参数语义及 Linux 启动兼容性**
3. **模型网关瞬时错误韧性**
4. **定时任务与浏览器配置的可用性**

但 **16 条待合并 PR** 与仅 1 条关闭/合并 PR 的对比说明，代码产出速度已超过当前集成速度。若重复 PR 不能及时归并，可能增加维护冲突和功能遗漏风险。

---

## 4. 社区热点

> 今日所有 Issues/PR 均显示 **0 个点赞**，评论主要集中在 3 条 Issues；因此“热度”更适合按评论数、问题影响面和 PR 关注度衡量。

### 1. `full_history=true` 导致后端饱和及会话无法恢复

- **Issue：** [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)
- **评论数：1**
- **状态：开放**
- **诉求：** 无界读取完整历史可能压满后端，使 QQ 绑定的大型会话无法通过 `/new` 创建新会话恢复。  
- **影响评估：** 这是今日最值得优先处理的稳定性问题，因为问题同时涉及后端容量控制、渠道绑定会话和用户自救能力，可能由单一大会话扩散为服务不可用。

### 2. 定时任务“目标会话 ID”可识别与可复制性不足

- **Issue：** [#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)
- **评论数：1**
- **状态：开放**
- **诉求：**
  - 下拉框只显示裸 UUID，无法判断对应哪个对话；
  - 右键菜单复制的“对话 ID”与定时任务所需的 `session_id` 并非同一字段；
  - 希望下拉直接展示会话名称，并允许查看、复制真正的 `session_id`。  
- **影响评估：** 这是典型的“内部标识与用户认知不一致”问题，既影响配置效率，也增加误选和排障成本。

### 3. Console JS/CSS 未压缩

- **Issue：** [#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)
- **评论数：1**
- **状态：开放**
- **诉求：** `ResponseCompressionMiddleware` 仅覆盖 JSON 和纯文本，导致内置 JS/CSS 不压缩。  
- **影响评估：** 这是性能诉求而非功能性故障，但直接作用于首次加载体积。已有至少两条实现 PR，说明需求已形成明确社区共识。

### 4. 重复实现 PR 带来的评审热点

- [#9079](https://github.com/agentscope-ai/QwenPaw/pull/9079)
- [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)
- [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)

三项提案围绕同一压缩问题展开。社区诉求高度一致，但重复分支需要维护者明确保留方案、合并实现或关闭替代 PR，否则容易造成无效评审和合并冲突。

---

## 5. Bug 与稳定性

### 严重

#### 1. 无界 `full_history=true` 饱和后端，QQ 大会话无法恢复

- **Issue：** [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)
- **影响：** 后端持续处理完整历史，可能导致资源占满；受影响的 QQ 绑定会话无法通过 `/new` 恢复。
- **是否存在明确 fix PR：** **截至当前数据，未见直接对应的修复 PR。**
- **建议关注：** 优先引入历史长度上限、截断策略或按消息量/Token 量预算，并确保 `/new` 清理路径不会继续扫描旧历史。

### 中等

#### 2. 显式 `timeout=0` 被静默替换为 30 秒

- **Issue 关联：** [#9015](https://github.com/agentscope-ai/QwenPaw/issues/9015)
- **Fix PR：** [#9088](https://github.com/agentscope-ai/QwenPaw/pull/9088)
- **影响：** 无超时等待无法按调用方意图生效，可能造成自动化任务长时间阻塞或行为不一致。
- **状态：** 已有明确修复 PR，待合并。

#### 3. Linux URL 处理器被误判为浏览器

- **Issue 关联：** [#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)
- **Fix PR：** [#9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)
- **影响：** KDE 等桌面环境下可能向 `kfmclient` 等非浏览器程序传入 Chromium 参数，造成启动失败。
- **状态：** 已有明确修复 PR，待合并。

#### 4. 项目目录特殊字符破坏 Git 排除规则

- **Issue 关联：** [#9025](https://github.com/agentscope-ai/QwenPaw/issues/9025)
- **Fix PR：** [#9087](https://github.com/agentscope-ai/QwenPaw/pull/9087)
- **影响：** 名称含 `[lang]`、`#docs`、`!notes` 等字符的项目无法被正确排除，任务文件可能意外进入 Git 跟踪范围。
- **状态：** 已有明确修复 PR，待合并。

#### 5. OpenAI 兼容网关的流式过载错误未被正确重试

- **Fix PR：** [#9073](https://github.com/agentscope-ai/QwenPaw/pull/9073)
- **影响：** HTTP 200 后的 SSE 过载错误会被归类为未知错误，减少服务自动恢复机会。
- **状态：** 已有修复 PR，待合并。

### 较低

#### 6. Windows 集成测试未覆盖真实命令执行路径

- **Fix PR：** [#9074](https://github.com/agentscope-ai/QwenPaw/pull/9074)
- **影响：** 测试预期 POSIX `printf` 和 `true`，但 Windows 子进程实际使用 PowerShell，导致成功分支未被正确验证。
- **状态：** 已有修复 PR，待合并；属于测试可靠性问题，不是已确认的生产故障。

#### 7. Windows 插件生命周期探针超时

- **Fix PR：** [#9068](https://github.com/agentscope-ai/QwenPaw/pull/9068)
- **影响：** 新进程重复采集宿主模块证据，使旧版插件集成测试在 Windows 上超过 30 秒期限。
- **状态：** 已有修复 PR，待合并；属于测试稳定性问题。

#### 8. Console JS/CSS 未压缩

- **Issue：** [#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)
- **影响：** 首屏资源体积和传输时间上升，在无 CDN/反向代理的部署中更明显。
- **候选修复：**
  - [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)
  - [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)
- **状态：** 有多个候选 PR，尚未完成合并收敛。

---

## 6. 功能请求与路线图信号

### 高概率进入下一迭代

#### Console 欢迎页外观设置

- **需求来源：** [#8732](https://github.com/agentscope-ai/QwenPaw/issues/8732)
- **实现 PR：** [#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082)
- **内容：**
  - 自定义欢迎语；
  - 自定义欢迎描述；
  - 恢复默认设置。  
- **判断：** 已有明确 PR，且属于设置中心体验完善，合并概率较高。

#### Console 静态资源压缩

- **需求来源：** [#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)
- **候选 PR：**
  - [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)
  - [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)
- **判断：** 收益量化明确，最大包约缩减 **69.5%**，属于低风险、高收益优化；应尽快合并其中一个方案并关闭重复分支。

#### 定时任务会话选择体验优化

- **需求 Issue：** [#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)
- **判断：** 当前尚无直接对应 PR，但问题边界清晰，涉及后端字段语义、前端展示和复制能力。若下一版本继续完善定时任务，该需求有较高纳入可能。

### 中等概率进入路线图

#### 定时任务级 `thinking_level`

- **PR：** [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626)
- **价值：** 降低数据采集、格式转换等任务的推理 Token 和延迟成本。
- **判断：** 功能方向合理，但 PR 已创建近一个月仍未合并，可能涉及配置兼容、产品范围或实现评审问题。若维护者优先处理成本控制，可能进入下一版本。

#### 自定义 OpenAI 网关声明 Prompt Cache 参数

- **PR：** [#8061](https://github.com/agentscope-ai/QwenPaw/pull/8061)
- **关联 Issue：** [#8058](https://github.com/agentscope-ai/QwenPaw/issues/8058)
- **价值：** 允许自定义 OpenAI-compatible 网关使用 `prompt_cache_key` 与 `prompt_cache_retention`。
- **判断：** 面向高级提供商集成，优先级取决于自定义网关用户规模；更可能进入专门迭代而非即时发布。

#### 浏览器持久化配置移除默认参数

- **PR：** [#8029](https://github.com/agentscope-ai/QwenPaw/pull/8029)
- **价值：** 允许持久化浏览器配置加载扩展，改善 `identity: "avatar"` 场景。
- **关联文档 PR：** [#9084](https://github.com/agentscope-ai/QwenPaw/pull/9084)
- **判断：** 文档补充已推进，核心能力 PR 仍待评审；若浏览器身份与扩展支持是近期重点，可能进入下一版本。

#### 浏览器通道响应路由容量回收

- **PR：** [#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834)
- **价值：** 在 `RESPONSE_SCOPE_LIMIT` 达到上限时回收过期响应路由，避免通道永久满载。
- **判断：** 与 [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) 一样指向容量控制问题，建议提高优先级。

---

## 7. 用户反馈摘要

### 真实使用痛点

- **大型 QQ 绑定会话恢复困难：** 用户在 `full_history=true` 环境下无法通过 `/new` 恢复，问题可能由超大历史触发，代表真实渠道用户而非纯理论风险。[#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)
- **定时任务配置难以辨识：** 用户看到的是 UUID，复制功能又提供另一种 ID，说明前端展示与内部会话标识之间缺少统一语义。[#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)
- **无代理/CDN部署加载成本高：** Console 最大 JS 资源未压缩，报告者给出了明确字节级测量，表明该问题已通过实际环境验证。[#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)

### 满意与积极信号

- 用户能够提供版本号、依赖版本、文件一致性校验和上游提交 SHA，说明社区具备较强的问题复现与技术诊断能力。[#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)
- Console 压缩需求同时获得 Issue 和多个 PR 推动，表明贡献者对首屏性能问题形成了快速共识。[#9080](https://github.com/agentscope-ai/QwenPaw/issues/9080)
- 浏览器、文档和测试 PR 主动关联并关闭具体 Issue，体现出较强的 Issue-to-PR 推进习惯。

### 不满与改进方向

- 用户不满足于内部 ID 的不可读性，希望产品层直接显示对话名称并提供准确的 `session_id` 复制能力。[#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)
- `timeout=0` 被默认值静默覆盖，反映 API 参数语义需要更严格，尤其是“0”这类合法边界值。[#9088](https://github.com/agentscope-ai/QwenPaw/pull/9088)
- 今日暂无正式 Release，修复积累后缺少明确的版本出口，可能削弱用户升级和验证修复的意愿。

---

## 8. 待处理积压

### 长期开放的重要 PR

- **[#8029 — 允许移除 Playwright 默认启动参数](https://github.com/agentscope-ai/QwenPaw/pull/8029)**  
  创建于 2026-09-29，至今日仍在开放，已超过两个月。该 PR 直接影响持久化浏览器配置和扩展支持，建议尽快完成评审。

- **[#8061 — 自定义网关声明 OpenAI Prompt Cache 参数](https://github.com/agentscope-ai/QwenPaw/pull/8061)**  
  创建于 2026-09-30，仍未合并。涉及提供商适配与缓存策略，建议明确兼容性结论、测试范围及维护者归属。

- **[#8626 — 定时任务单独覆盖 `thinking_level`](https://github.com/agentscope-ai/QwenPaw/pull/8626)**  
  创建于 2026-11-08，评审周期较长。作为成本与延迟优化功能，建议确认是否纳入近期版本。

- **[#8834 — 容量满时回收过期响应路由](https://github.com/agentscope-ai/QwenPaw/pull/8834)**  
  创建于 2026-11-20，仍处于开放状态。该 PR 与当前后端饱和风险高度相关，建议结合 [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) 一并评估。

### 重复或可能阻塞合并的提案

- **Console 压缩：**
  - [#9079](https://github.com/agentscope-ai/QwenPaw/pull/9079)
  - [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081)
  - [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)  
  建议维护者明确最终实现分支，避免同一功能多次竞争。

### 维护建议

1. **最高优先级处理 [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086)：** 为完整历史读取建立 Token、消息条数或时间跨度上限，并保证 `/new` 具备强制逃生路径。
2. **收敛 Console 压缩 PR：** 在 [#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 与 [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083) 中确定主实现，并补充内容类型、缓存头及压缩兼容性测试。
3. **加快长期 PR 评审：** [#8029](https://github.com/agentscope-ai/QwenPaw/pull/8029)、[#8061](https://github.com/agentscope-ai/QwenPaw/pull/8061)、[#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626)、[#8834](https://github.com/agentscope-ai/QwenPaw/pull/8834) 均已形成可评审成果，不宜长期停留在开放状态。
4. **推动修复进入正式版本：** 当前无新版本发布，建议在完成关键稳定性修复和 Console 优化后发布 beta.3 或其他增量版本，以缩短用户暴露风险。
5. **加强后端容量治理：** 将历史读取上限、定时任务并发、响应路由回收和渠道级资源配额统一设计，避免多个容量型问题分别爆发。

---

## 项目健康度结论

**健康度：中高，但需关注稳定性与合并积压。**

- **贡献活跃度：高。** 24 小时内有 17 条 PR 更新，覆盖应用、Console、浏览器、提供商、测试和文档多个层面。
- **社区反馈质量：较高。** Issue 包含版本、提交 SHA、字节数据和具体使用场景，具备较强可复现性。
- **稳定性状态：偏弱。** 大型会话历史无界读取可能造成后端饱和，且暂无明确修复 PR。
- **交付状态：一般。** 今日只有 1 条 PR 关闭，16 条待合并；长期 PR 已积累数周至两个多月。
- **近期机会：** Console 压缩、欢迎页设置、浏览器修复及定时任务优化均已接近可交付阶段。维护者若能完成方案收敛与版本发布，QwenPaw 的下一迭代可显著改善运行稳定性和用户体验。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：2026-12-06**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**

---

## 一、今日速览

过去 24 小时共更新 **50 条 Issues**（44 条新开或活跃、6 条关闭）和 **50 条 PR**（30 条待合并、20 条已合并或关闭），整体开发与问题反馈保持高活跃度，但社区吞吐规模已明显超过单日发布能力。  
今日最突出的工程风险集中在 **配置迁移导致 `config.yaml` 损坏**、**Cron 调度可靠性**、**Desktop 改版回归**以及 **Gateway 多路复用与进程稳定性**。新开的 #164823、#164826、#164914 等问题说明多个核心边界仍在快速暴露；与此同时，配置写入相关的多个问题已在本日关闭，表明修复正在加速落地。  
PR 侧形成了若干明确推进方向，包括 Desktop 更新流程可视化、插件页面恢复、视觉模型回退提示修复、Webapp 插件 WebSocket 鉴权，以及 Nous Cloud 机器自动发现。  
今日 **无新版本发布**；此外，Canary `canary.20261205T064525Z-v0.23.6` 出现 **111 个红灯任务**，表明当前版本在合入主线后仍存在较大 CI 与跨平台稳定性压力。  
综合判断：项目处于 **高活跃开发期，但发布健康度偏弱**；功能与回归修复并行推进，配置、调度和 Desktop/Gateway 仍是近期最需要集中治理的风险域。

---

## 二、版本发布

今日 **无新版本发布**。

不过，Canary 通道出现明确异常：

- [Issue #163973：Canary release canary.20261205T064525Z-v0.23.6 is red](https://github.com/NousResearch/hermes-agent/issues/163973)  
  - 状态：开放，P2  
  - 结果：111 个 CI job 失败  
  - 影响：说明候选版本尚未达到稳定发布条件，建议维护者先拆分失败任务、确认是否包含环境性问题或真实回归，再推进下一轮发布。

---

## 三、项目进展

### 3.1 配置迁移与配置写入修复

今日最明确的一组进展是配置 YAML 写入器的修复闭环。多个用户报告“删除配置段最后一个键后产生裸 `{}`”，进一步导致 YAML 无法解析、Hermes 回退到默认配置。

已关闭问题：

- [Issue #164823：v56 → v57 迁移在注释化 `delegation:` 下产生裸 `{}`](https://github.com/NousResearch/hermes-agent/issues/164823)
- [Issue #164879：清空仍带注释的配置段时生成 column 0 的裸 `{}`](https://github.com/NousResearch/hermes-agent/issues/164879)
- [Issue #154436：config migrate 52→53 生成不可解析的 `{}`](https://github.com/NousResearch/hermes-agent/issues/154436)
- [Issue #148524：`hermes config set` 破坏带行内注释的键](https://github.com/NousResearch/hermes-agent/issues/148524)
- [Issue #86187：`read_file` 将跨采样边界的多字节字符误判为二进制](https://github.com/NousResearch/hermes-agent/issues/86187)

这些问题的关闭表明配置写入、迁移和文件探测三个相邻链路已有系统性修复，而不是继续以用户手工恢复 `config.yaml` 为主。

**进展评价：** 这是高价值稳定性修复，直接降低升级后配置损坏和实例静默回退的风险；不过建议后续补充 v56→v57、52→v53 等迁移回归测试，并将注释保留、嵌套结构清空和 Unicode 样本边界纳入固定测试矩阵。

---

### 3.2 Desktop 更新体验与运行中任务管理

- [PR #164792：Desktop/Gateway 在后端更新期间展示活动任务与等待控制](https://github.com/NousResearch/hermes-agent/pull/164792)  
  - 状态：开放  
  - 主要能力：
    - 更新前展示正在运行的任务；
    - 提供可关闭的等待界面；
    - 支持跳转到相关聊天；
    - 提供最小化和取消更新等控制；
    - 引入 active-work 与 cancel API。
  - 意义：解决更新期间用户无法判断任务状态、界面被困住以及无法安全取消的问题。

- [Issue #164918：半损坏的安装目录仍能通过 Desktop 可用性探针](https://github.com/NousResearch/hermes-agent/issues/164918)  
  - 状态：开放  
  - 诉求：为 `hermes doctor` 增加安装完整性检查，并让 Desktop 探针覆盖更深层文件与依赖问题。

**进展评价：** Desktop 更新流程从“阻塞式等待”向“可观察、可恢复”迈出重要一步，但当前仍缺少完整的安装完整性诊断。

---

### 3.3 Desktop 插件与视觉消息修复

- [PR #164912：恢复 Agent Plugins 页面中的应用级 Desktop 插件](https://github.com/NousResearch/hermes-agent/pull/164912)  
  - 状态：开放  
  - 修复了设置中存在 owner 时，Desktop 插件记录被错误过滤的问题。

- [PR #164910：不让视觉模型内部说明进入用户可见消息记录](https://github.com/NousResearch/hermes-agent/pull/164910)  
  - 状态：开放  
  - 修复图片发送给无原生视觉能力的模型时，gateway 内部路径/说明出现在用户气泡中的问题。

- [PR #164916：恢复 Overview 面板卡片 12px 外边距](https://github.com/NousResearch/hermes-agent/pull/164916)  
  - 状态：已关闭  
  - 修复 Overview 卡片横向贴边回归。

**进展评价：** 这些改动均直接作用于 Desktop 的可用性和信息边界，有助于减少“功能存在但界面找不到”及内部上下文泄露到用户界面的问题。

---

### 3.4 Gateway 与 Webapp 能力建设

- [PR #164842：为浏览器插件 WebSocket 增加作用域票据鉴权](https://github.com/NousResearch/hermes-agent/pull/164842)  
  - 状态：开放  
  - 引入短时、作用域化票据及子协议握手，使插件连接可实时接收事件，而非停留在轮询状态。

- [PR #164777：自动展示 Nous 账号下的 Hermes Cloud 机器](https://github.com/NousResearch/hermes-agent/pull/164777)  
  - 状态：开放  
  - 登录 Nous 后，Desktop 与 Webapp 可自动发现账号关联的 Cloud machines，减少手工 URL 配置与重复浏览器授权。

- [PR #164908：为 Docker cgroup 强制网络、拉取和隔离策略](https://github.com/NousResearch/hermes-agent/pull/164908)  
  - 状态：开放  
  - 目标是强化容器执行的资源、网络与隔离边界。

**进展评价：** Gateway 正从单机会话服务向多用户、多连接、可审计的托管运行环境演进；插件 WebSocket 鉴权尤其关键，但其安全效果仍需等待 review 与测试验证。

---

### 3.5 CLI 输出与测试稳定性

- [PR #164915 / PR #53044：CLI 回复文本继承终端前景色](https://github.com/NousResearch/hermes-agent/pull/164915)  
  - 状态：开放  
  - 修复浅色/深色终端下回复文本因使用 banner 色而不可读的问题。

- [PR #164911：测试更新流程结束后清理越过 commit point 的状态](https://github.com/NousResearch/hermes-agent/pull/164911)  
  - 状态：开放  
  - 修复共享 Python 测试进程中的更新状态污染，避免后续 gateway 测试误判为仍在升级。

- [PR #164884：修复 relayed display viewer close-code 测试偶发失败](https://github.com/NousResearch/hermes-agent/pull/164884)  
  - 状态：已关闭  
  - 改进测试 teardown，避免测试客户端过早取消 relay。

**进展评价：** CLI 可读性和测试隔离均有改善，有助于降低“代码已修但 CI 仍红”的噪声。

---

### 3.6 目录搜索与生态集成

- [PR #164907：按相关性对目录搜索结果排序](https://github.com/NousResearch/hermes-agent/pull/164907)  
  - 状态：开放  
  - 修复搜索只做简单包含匹配并按 stars 排序，导致内置 Kanban 等精确匹配被高星插件淹没的问题。

- [PR #163053：新增 Matrix Caller 社区目录项](https://github.com/NousResearch/hermes-agent/pull/163053)  
  - 状态：开放  
  - 扩展通过 Matrix 调用 Hermes 的社区集成。

- [PR #157971 / PR #164800：支持在已有群聊中添加或移除本地 Agent](https://github.com/NousResearch/hermes-agent/pull/164800)  
  - 状态：相关 PR 已关闭  
  - 用户可在空闲群聊中管理成员，同时保留原有聊天记录。

**进展评价：** 插件目录、聊天成员管理和消息通道正在提升 Hermes 作为个人 AI 助手与群聊 Agent 平台的可用性。

---

## 四、社区热点

### 4.1 最活跃讨论：Doc-Chain Substrate 网络 RFC

- [Issue #143379：RFC: THE DOC-CHAIN SUBSTRATE'S NETWORK](https://github.com/NousResearch/hermes-agent/issues/143379)  
  - 评论数：**135**
  - 状态：开放
  - 标签覆盖：`security`、`agent`、`tools`、`file`、`memory`、`compression`

**核心诉求：**

1. 会话被压缩后，持久化文档记录仍应保留来源与治理信息；
2. Agent 应能重新读取该记录，避免要求用户重复上下文；
3. 文档读取、存储治理、压缩和网络分发应形成可验证的完整链路。

**社区含义：** 这是今日讨论强度最高的问题，反映社区对“长期记忆可靠性、可追溯性和压缩后恢复能力”的需求已经上升到架构层，而不只是单个 memory bug。

---

### 4.2 Canary 大面积失败

- [Issue #163973：Canary v0.23.6 出现 111 个红色任务](https://github.com/NousResearch/hermes-agent/issues/163973)  
  - 评论数：**10**

**用户诉求：** 明确区分基础设施抖动与产品回归，并在下一次发布前给出失败任务分类和可复现清单。

---

### 4.3 Cron 调度可靠性

- [Issue #157341：瞬时 Gateway WS 故障导致 restart-safe cron worker 退出并暂停任务](https://github.com/NousResearch/hermes-agent/issues/157341)  
  - 评论数：**6**
- [Issue #78862：推理模型 non-stream stale timeout 与 Cron 600 秒 inactivity limit 竞态](https://github.com/NousResearch/hermes-agent/issues/78862)  
  - 评论数：**6**

**共同诉求：**

- 单次瞬时网络或 Provider 故障不应杀死整个调度 worker；
- 超时检测、fallback 和重试策略应覆盖推理模型的非流式调用；
- 任务暂停、准入状态和实际执行状态应保持一致。

**趋势判断：** Cron 已从辅助功能升级为生产级基础设施，但当前在锁竞争、Gateway 断连和推理 Provider 卡死场景下仍不够健壮。

---

### 4.4 Desktop 改版回归总跟踪

- [Issue #163051：Desktop redesign bugs、UX problems and regressions](https://github.com/NousResearch/hermes-agent/issues/163051)  
  - 评论数：**4**
- [Issue #163649：11 个 Desktop E2E 仍依赖 classic-shell selectors](https://github.com/NousResearch/hermes-agent/issues/163649)  
  - 评论数：**3**

**核心矛盾：** Portal Shell 已成为默认界面，但测试和部分功能路径仍按 classic shell 的 DOM 结构编写，导致改版完成度被高估。现有 PR 如 [PR #164912](https://github.com/NousResearch/hermes-agent/pull/164912)、[PR #164915](https://github.com/NousResearch/hermes-agent/pull/164915)、[PR #164916](https://github.com/NousResearch/hermes-agent/pull/164916) 正在逐项修复，但整体回归跟踪仍需统一收口。

---

### 4.5 机器可读配置接口

- [Issue #118072：为 `hermes cron` 和 `hermes config` 提供机器可读输出](https://github.com/NousResearch/hermes-agent/issues/118072)  
  - 评论数：**3**

**用户场景：** Mobile、Web dashboard 等外部客户端目前只能读取 Hermes 私有文件并自行解析 YAML，容易受到配置格式变化影响。社区期望稳定提供 `--json` 或等价结构化接口。

---

## 五、Bug 与稳定性

### P1 / 高风险

#### 1. 配置迁移破坏 `config.yaml`

- [Issue #164823：v56→v57 迁移产生非法 YAML](https://github.com/NousResearch/hermes-agent/issues/164823) — **已关闭**
- [Issue #164879：清空带注释配置段时产生裸 `{}`](https://github.com/NousResearch/hermes-agent/issues/164879) — **已关闭**
- [Issue #154436：52→53 迁移生成不可解析 YAML](https://github.com/NousResearch/hermes-agent/issues/154436) — **已关闭**
- [Issue #148524：`config set` 破坏行内注释](https://github.com/NousResearch/hermes-agent/issues/148524) — **已关闭**

**影响：** 配置损坏后 Hermes 可能退回默认设置，造成模型、工具权限、网关或调度行为悄然变化。  
**修复状态：** 已有问题关闭，表明对应修复已合入或关闭处理；公开数据未展示具体 PR 链接，建议维护者在 release notes 中明确关联修复。

---

### P2 / 重要稳定性问题

#### 2. Canary 发布大面积红灯

- [Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973) — 开放，无明确 fix PR  
**影响：** 阻断稳定发布判断。

#### 3. Desktop 改版回归与 E2E 失配

- [Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051) — 开放，汇总跟踪  
- [Issue #163649](https://github.com/NousResearch/hermes-agent/issues/163649) — 开放，未见明确整体 fix PR  
- [PR #164916](https://github.com/NousResearch/hermes-agent/pull/164916) — 已关闭，修复局部 Overview 边距  
- [PR #164912](https://github.com/NousResearch/hermes-agent/pull/164912) — 开放，修复插件页面  
**影响：** 新 Portal Shell 的默认体验、测试覆盖和旧选择器之间存在明显断层。

#### 4. Cron worker 被瞬时故障终止

- [Issue #157341](https://github.com/NousResearch/hermes-agent/issues/157341) — 开放，无明确 fix PR  
**影响：** 任务处于 paused/unverified admission 状态，但 pre-run 脚本仍可能继续执行，造成状态分裂。

#### 5. 推理模型超时无法 fallback

- [Issue #78862](https://github.com/NousResearch/hermes-agent/issues/78862) — 开放，无明确 fix PR  
**影响：** 600 秒 reasoning floor 与 600 秒 Cron inactivity limit 竞态，重试和备用 Provider 均无法触发。

#### 6. Gateway 重启后 hosted-room 成员永久不可用

- [Issue #164914](https://github.com/NousResearch/hermes-agent/issues/164914) — 开放，无明确 fix PR  
**影响：** `unknown_execution` 未确认后，成员会长期被标记为 unavailable，需要人工 Retry。

#### 7. Gateway 多路复用下 app-created profile 拒绝外部 turn

- [Issue #164438](https://github.com/NousResearch/hermes-agent/issues/164438) — 开放，无明确 fix PR  
**影响：** `chat -q` 和 DM delivery 提交后直接进入 `terminal/failed`，且缺少可诊断日志。

#### 8. SSH 路由 Profile 的 MEDIA 附件被丢弃

- [Issue #163326](https://github.com/NousResearch/hermes-agent/issues/163326) — 开放，无明确 fix PR  
**影响：** 多路复用 Gateway 下，远程 SSH sandbox 产生的媒体附件无法送达。

#### 9. Gateway event-loop GIL starvation

- [Issue #157764](https://github.com/NousResearch/hermes-agent/issues/157764) — 开放，无明确 fix PR  
**影响：** `ruamel.yaml` 懒加载与 worker thread 中的 glob 操作可能拖垮 event loop，触发 watchdog kill-restart，Desktop 持续断连。

#### 10. Gateway dashboard/serve 默认迁移后的回归

- [Issue #164494](https://github.com/NousResearch/hermes-agent/issues/164494) — 开放，跟踪中  
**影响：** 相关 PR #164247 合并后，dashboard/serve 会话默认进入 Gateway，可能产生行为和兼容性回归。

#### 11. 内联 Base64 图片遇到 HTTP 400 后原样重试

- [Issue #164826](https://github.com/NousResearch/hermes-agent/issues/164826) — 开放  
**相关 PR：** [PR #164910](https://github.com/NousResearch/hermes-agent/pull/164910) 已处理内部视觉说明泄漏，但摘要未表明完全解决 HTTP 400 fallback  
**影响：** 无原生视觉能力的模型无法自动切换到文本描述。

---

### P3 / 中低风险或体验问题

- [Issue #164783：CLI 提示 Esc 可停止自动重试，但实际只有 Ctrl+C 有效](https://github.com/NousResearch/hermes-agent/issues/164783) — 开放
- [Issue #164781：经典 CLI 在窗口边缘从单词中间断行](https://github.com/NousResearch/hermes-agent/issues/164781) — 开放；相关修复见 [PR #164915](https://github.com/NousResearch/hermes-agent/pull/164915)
- [Issue #164782：Provider 插件安装提示与实际自动加载行为不一致](https://github.com/NousResearch/hermes-agent/issues/164782) — 开放
- [Issue #164917：Desktop gateway ticket bootstrap 丢失 Python stderr](https://github.com/NousResearch/hermes-agent/issues/164917) — 开放
- [Issue #160830：himalaya skill 文档与 v1.2.0 CLI 不一致](https://github.com/NousResearch/hermes-agent/issues/160830) — 开放
- [Issue #37371：添加新 skill 时出现意外错误](https://github.com/NousResearch/hermes-agent/issues/37371) — 开放
- [Issue #164904：OpenAI Codex 在只读 inventory 请求中触发安全阻断](https://github.com/NousResearch/hermes-agent/issues/164904) — 开放，疑似上游行为

---

## 六、功能请求与路线图信号

### 6.1 机器可读 CLI 接口：近期合入概率较高

- [Issue #118072](https://github.com/NousResearch/hermes-agent/issues/118072)

**需求：**

- `hermes cron list --json`
- `hermes config ... --json`
- 稳定 schema、版本字段和错误输出
- 禁止外部客户端直接依赖 `~/.hermes` 私有文件

**路线图判断：高。** 移动端、Webapp、自动化运维和第三方客户端都需要稳定接口；实现成本适中，且与当前 Webapp、Gateway、Cloud 集成方向一致。

---

### 6.2 Gateway 只读池容量可配置

- [Issue #110610](https://github.com/NousResearch/hermes-agent/issues/110610)

**需求：** 将 `READ_POOL_MAX` 从硬编码改为 `config.yaml` 或环境变量配置。

**路线图判断：中高。** 面向多标签页、多 Profile 和高并发 Gateway 部署，属于可观测容量调优能力；可与 [Issue #157764](https://github.com/NousResearch/hermes-agent/issues/157764) 的锁竞争和 event-loop 问题一起治理。

---

### 6.3 Desktop/Webapp 自动发现 Nous Cloud Machines

- [PR #164777](https://github.com/NousResearch/hermes-agent/pull/164777)

**路线图判断：高。** 已进入代码实现阶段，且直接改善 Cloud 机器连接体验；若 CI、账号授权范围和跨用户隔离验证通过，可能进入下一版本。

---

### 6.4 Desktop 更新期间展示活动任务、等待与取消

- [PR #164792](https://github.com/NousResearch/hermes-agent/pull/164792)

**路线图判断：高。** 已形成较完整的功能设计，预计会作为 Desktop 更新体验的一部分合入，但需关注取消更新与 gateway 重启之间的原子性。

---

### 6.5 Plugin WebSocket 作用域鉴权

- [PR #164842](https://github.com/NousResearch/hermes-agent/pull/164842)

**路线图判断：高。** 插件事件流是实时协作和外部客户端接入的基础，同时涉及安全边界；具备进入下一版本的条件，但应优先完成安全 review。

---

### 6.6 群聊成员动态管理

- [PR #164800](https://github.com/NousResearch/hermes-agent/pull/164800)  
- [PR #157971](https://github.com/NousResearch/hermes-agent/pull/157971)

**路线图判断：中高。** 已通过 salvage/rebase 流程推进，说明维护者认可该能力；需确认相关 PR 关闭是合并、被替代还是废弃。

---

### 6.7 长期记忆与 Doc-Chain 架构

- [Issue #143379](https://github.com/NousResearch/hermes-agent/issues/143379)

**路线图判断：中，长期战略级。** 评论热度最高，说明需求强，但涉及持久化、来源追踪、治理、压缩和读取协议，实施范围较大，更可能分阶段进入路线图。

---

## 七、用户反馈摘要

### 7.1 最明确的满意度信号：配置损坏问题得到集中修复

多个用户分别报告了同一类配置损坏现象：

- 升级后配置无法解析；
- Hermes 静默使用默认配置；
- 注释块和最后一个键的组合触发问题。

这些 issue 在今日被集中关闭，表明用户最担心的问题之一——**升级破坏现有配置**——正在得到维护者响应。此前 `read_file` 的 UTF-8 误判也已关闭，说明文件工具的边界处理有所完善。

---

### 7.2 主要用户痛点：Desktop 改版后“功能存在但不可发现或不可用”

从多个 issue 可归纳出：

- Portal Shell 成为默认后，旧 E2E 和部分 UI 路径仍依赖 classic shell；
- 应用级 Desktop 插件在 Agent Plugins 页面被过滤；
- Overview 卡片边距和状态行背景出现视觉回归；
- 更新期间用户看不到后台任务，也缺少等待和取消控制。

用户并非反对改版本身，而是要求改版具备**一致的信息架构、可诊断错误和完整回归覆盖**。

---

### 7.3 Cron 用户最需要“任务状态可信”

Cron 相关反馈表明，用户真正难以接受的是：

- 界面显示暂停，但脚本仍在运行；
- Provider 暂时不可达时任务直接终止；
- 600 秒超时边界触发后没有 fallback；
- 重试和恢复行为依赖用户手工干预。

这说明 Cron 的需求已经从“能定时执行”升级为“**具备幂等、可恢复、可观测的调度语义**”。

---

### 7.4 多 Profile / 多 Gateway 用户遭遇边界条件故障

[Issue #164438](https://github.com/NousResearch/hermes-agent/issues/164438) 和 [Issue #163326](https://github.com/NousResearch/hermes-agent/issues/163326) 表明：

- App 创建的新 Profile 与已有 Gateway Profile 之间存在兼容问题；
- 路由 Profile、SSH backend、媒体附件组合时行为与单 Profile 环境不一致；
- 失败路径缺少足够日志，用户只能得到 `terminal/failed`。

该用户群对 Hermes 的多 Profile、远程执行和消息平台集成价值较高，但当前组合场景的稳定性尚未达标。

---

### 7.5 CLI 和外部客户端的“接口契约”诉求明确

[Issue #118072](https://github.com/NousResearch/hermes-agent/issues/118072) 反映出移动端和 Web dashboard 开发者不希望依赖 YAML 私有结构。与此同时，[Issue #164782](https://github.com/NousResearch/hermes-agent/issues/164782) 反映插件安装提示与实际行为不一致。

用户期待的是：

- 清晰、稳定的 CLI 输出；
- 提示文字准确反映真实状态；
- 外部客户端无需窥探内部文件格式。

---

## 八、待处理积压

### 8.1 高评论、长期开放的重要架构 Issue

- [Issue #143379：Doc-Chain Substrate 网络 RFC](https://github.com/NousResearch/hermes-agent/issues/143379)  
  - 135 条评论，自 10 月起持续讨论；
  - 建议维护者整理可执行 ADR、阶段拆解和最小原型，避免长期停留在宽泛 RFC。

- [Issue #118072：机器可读 cron/config 输出](https://github.com/NousResearch/hermes-agent/issues/118072)  
  - 建议明确 schema 负责人，并优先覆盖 Mobile/Webapp 当前依赖的字段。

- [Issue #110610：配置只读池最大容量](https://github.com/NousResearch/hermes-agent/issues/110610)  
  - 建议与 Gateway 锁竞争及并发性能问题一起处理。

---

### 8.2 长期开放但影响生产运行的 Cron/Gateway 问题

- [Issue #78862](https://github.com/NousResearch/hermes-agent/issues/78862)
- [Issue #157341](https://github.com/NousResearch/hermes-agent/issues/157341)
- [Issue #157764](https://github.com/NousResearch/hermes-agent/issues/157764)
- [Issue #164914](https://github.com/NousResearch/hermes-agent/issues/164914)
- [Issue #164438](https://github.com/NousResearch/hermes-agent/issues/164438)

这些 issue 已具备清晰复现条件和用户场景，但尚未见明确 fix PR。建议分别指定 owner、目标版本和回归测试，避免持续累积为稳定性负债。

---

### 8.3 长期未解决的 Desktop 与 CLI 体验问题

- [Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051)
- [Issue #163649](https://github.com/NousResearch/hermes-agent/issues/163649)
- [Issue #37371](https://github.com/NousResearch/hermes-agent/issues/37371)
- [Issue #164782](https://github.com/NousResearch/hermes-agent/issues/164782)
- [Issue #164917](https://github.com/NousResearch/hermes-agent/issues/164917)

其中 #37371 自 6 月起仍开放；#164782、#164917 为今日新建但直接涉及首次使用和故障诊断，建议作为下一轮 Desktop/CLI 优先修复项。

---

### 8.4 自动修复 PR 流水线疑似失效

- [Issue #164903：js-autofix 在 30 天内开出 193 个 bot PR，但合并数为 0](https://github.com/NousResearch/hermes-agent/issues/164903)
- 示例已关闭 PR：
  - [PR #164913](https://github.com/NousResearch/hermes-agent/pull/164913)
  - [PR #164824](https://github.com/NousResearch/hermes-agent/pull/164824)
  - [PR #164838](https://github.com/NousResearch/hermes-agent/pull/164838)
  - [PR #164909](https://github.com/NousResearch/hermes-agent/pull/164909)

**积压风险：** 自动格式化 PR 在 `main` 发生更新后提前关闭，可能持续制造无价值 PR 和 CI 噪声，也掩盖真实代码质量问题。建议暂停该机器人，改用单一批次提交或仅针对最新提交重开，并补充合并检查。

---

## 九、项目健康度结论

| 维度 | 状态 | 判断 |
|---|---|---|
| 社区活跃度 | 高 | 24 小时内 100 条 Issue/PR 更新，44 条新开或活跃 Issue |
| 功能推进 | 较高 | Desktop 更新体验、插件、Webapp、Cloud、群聊管理均有 PR 推进 |
| 稳定性 | 偏弱 | Canary 111 个红灯，Cron/Gateway/Desktop 多个组合场景仍有问题 |
| 发布状态 | 未发布 | 今日无新版本，候选版本尚未通过 Canary |
| 配置升级安全 | 改善中 | 多项配置损坏问题已关闭，但需要补充迁移回归测试 |
| 工程卫生 | 需治理 | js-autofix 193 PR/0 合并，Desktop E2E 与新 Shell 不同步 |
| 社区讨论质量 | 高 | Doc-Chain RFC 评论数达 135，显示长期架构需求较强 |

**总体结论：** Hermes Agent 当前呈现“**高创新、高需求、高缺陷密度**”的早期快速演进特征。Desktop 和 Gateway 正快速扩展，Cloud、插件、群聊和长期记忆方向清晰；下一阶段的关键不只是继续增加功能，而是建立稳定发布门槛、统一 Desktop 测试基线，并为 Cron、配置迁移、多 Profile 与远程执行建立可重复的故障注入与回归测试体系。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

过去24小时无活动。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*