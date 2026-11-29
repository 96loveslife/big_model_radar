# AI CLI 工具社区动态日报 2026-11-29

> 生成时间: 2026-11-29 06:43 UTC | 覆盖工具: 8 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [jcode](https://github.com/1jehuang/jcode)
- [pi](https://github.com/earendil-works/pi)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

# AI CLI 工具生态横向对比分析

**分析日期：2026-11-29**  
**数据口径：各项目过去 24 小时 GitHub Issues、Pull Requests 与 Release 更新。**  
部分项目未提供精确更新总数或 Release 数量，以下以日报披露信息为准；“—”表示未披露。

---

## 1. 生态全景

当前 AI CLI 正从“单模型命令行助手”快速演进为集成了 **MCP、Skills、插件、多 Agent、浏览器与桌面自动化**的完整 Agent 运行环境，但竞争焦点已明显从功能可用性转向**可靠性、安全边界和跨端一致性**。社区最集中的问题包括 MCP 协议与认证、上下文压缩与缓存稳定性、权限规则统一执行、插件生命周期，以及 Windows/WSL 等跨平台兼容。与此同时，Desktop、CLI、移动端和远程客户端之间的会话、配置、配额与身份同步，正在成为下一阶段差异化竞争的关键。

---

## 2. 各工具活跃度对比

| 工具 | 今日 Issues | 今日 PR | Release | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 10 个热点 Issue | 10 个重要 PR | 无新版本 | **高**：扩展生态、MCP、安全和协作议题丰富，治理类 PR 同时推进 |
| **OpenAI Codex** | 50 条更新 | 2 条更新 | 无新版本 | **很高**：社区总量领先，Windows 与额度政策最受关注 |
| **Gemini CLI** | 10 个热点 Issue | 10 个重要 PR | 无新版本 | **高**：集中修复 Subagent、MCP、Hooks 与 Shell 状态语义 |
| **GitHub Copilot CLI** | 25 条更新 | 0 | 无新版本 | **中高**：安全权限、认证及终端稳定性问题密集 |
| **Kimi Code CLI** | 0 | 0 | 无 | **低/静默**：过去 24 小时无公开活动 |
| **OpenCode** | 10 个热点 Issue | 至少 10 个重要 PR | 无新版本 | **高**：v2 稳定性、插件生命周期、MCP 与跨设备能力迭代迅速 |
| **jcode** | 10 个近期热点 Issue | 10 个重要 PR | **4 个：v1.1.4～v1.1.7** | **很高**：唯一高频发版项目，但 CI 与发布治理承压 |
| **pi** | 33 条 Issue 更新 | 8 条 PR | 无新版本 | **很高**：协议兼容、上下文缓存与 MCP 扩展同步推进 |

### 活跃度解读

- **按更新总量看**：Codex、pi、Copilot CLI 的 Issue 更新量最高。
- **按重要变更密度看**：OpenCode、jcode、Gemini CLI 的 PR 推进更密集。
- **按发版节奏看**：jcode 明显领先，连续发布 v1.1.4～v1.1.7。
- **按项目成熟度看**：Claude Code、Codex、Copilot CLI 的议题已从基础功能扩展到企业级权限、身份、额度和跨端治理；OpenCode、jcode、pi 则更偏向快速补齐运行时、协议和生态基础能力。

---

## 3. 共同关注的功能方向

### 3.1 MCP 已成为生态核心标准，但可靠性仍不足

| 工具 | 主要诉求 |
|---|---|
| **Claude Code** | 修复 GitHub Remote MCP OAuth、超时配置失效、Agent 级参数转发，并保护 MCP 输出中的 Bearer Token/API Key |
| **Codex** | 支持多行 MCP 输出、Connector 级工具筛选、IPC 大载荷与严格协议边界 |
| **Gemini CLI** | 正确传递 Server Instructions、协议版本和 Session ID；处理 OAuth Token 失效与 DCR 回退；支持大规模工具目录 |
| **OpenCode** | 修复冷启动空注册表、动态工具列表刷新、OAuth 诊断信息丢失和刷新循环 |
| **pi** | 支持无状态 MCP 2026-07-28、MCP Skills、文件传输钩子及异常 Schema 容错 |

**判断**：MCP 已从“连接成功”进入“协议级一致性、动态能力、认证安全、规模化工具治理”的阶段。短期竞争焦点是可靠性，而不是 MCP 数量本身。

---

### 3.2 长上下文治理从“压缩”升级为“成本与缓存管理”

| 工具 | 具体问题或诉求 |
|---|---|
| **Claude Code** | 自动压缩后任务提醒无限重注入，约 11 分钟可能再次压缩 |
| **Codex** | Desktop/CLI 会话互通及会话恢复问题突出 |
| **Gemini CLI** | ACP 超大 Shell/MCP 输出截断、AST 感知代码库读取、工具数量超过模型限制 |
| **OpenCode** | Code Mode 工具失败后需要明确已执行步骤，减少模型重复读取与重试 |
| **pi** | 百万上下文下 CJK token 估算失真、工具顺序变化破坏 Prompt Cache、历史 reasoning 全量重放 |

**共同方向**：

1. 更准确的上下文计量与自动压缩；
2. 工具和 Prompt 的稳定序列化，保护缓存前缀；
3. 限制 Shell、MCP、目录树等大输出；
4. 通过 AST 或任务级工具裁剪减少无关上下文。

---

### 3.3 权限、安全与可解释性成为生产可用门槛

- **Claude Code**：`reasoning_extraction` 误拦普通开发请求；插件 Hook 和 MCP 调试存在凭据泄露风险。
- **Codex**：安全拦截只显示笼统提示，无法定位具体触发操作。
- **Gemini CLI**：Shell OS 级沙箱、破坏性 Git/数据库操作抑制。
- **Copilot CLI**：Deny 规则、目录边界、Plan Mode 可被 Shell、MCP、Hook、URL 等不同入口绕过；阻塞 Hook 失败时还可能 fail open。
- **OpenCode**：文件规则及托管策略可被 Shell、MCP、插件工具和 `--file` 绕过。

**判断**：竞争正在从“Agent 能做什么”转向“Agent 不能做什么，以及为什么被阻止”。统一权限决策层、可审计日志和默认拒绝策略将成为企业采购重点。

---

### 3.4 Desktop、CLI、IDE、移动端与远程端需要统一会话生命周期

- **Claude Code**：Desktop、CLI、Chrome、VS Code 之间共享状态和配额的需求增强。
- **Codex**：Desktop、CLI、iOS Remote 的会话继承、搜索、恢复和单写者锁成为焦点。
- **Copilot CLI**：Headless 模式缺少浏览器/计算机插件，Transcript 恢复能力不完整。
- **OpenCode**：桌面端模型选择、运行模式、认证路由与配对机器之间存在状态漂移。
- **jcode**：ACP 正在补齐 `session/fork`，Gateway 增加持久化会话发现。
- **pi**：扩展 API、Session 生命周期和 Durable/Postgres 状态存储受到关注。

**共同目标**：任务应能跨终端继续、恢复、审计和迁移，而不是成为彼此隔离的“会话孤岛”。

---

### 3.5 插件、Skills 与多 Agent 从“能加载”转向“能可靠运行”

- **Claude Code**：`Mods`/插件/Hooks 统一扩展机制是最热门议题，团队共享记忆需求升温。
- **Codex**：本地 Skills 在升级后消失，Headless 插件加载不完整。
- **Gemini CLI**：Subagent 超时、假成功、卡死、配置未生效，以及自动选择 Skills/Subagents 不可靠。
- **OpenCode**：插件热重载每次增加约 **16 MiB** 堆内存，反映扩展生命周期治理不足。
- **pi**：MCP Skills、扩展权限来源、隐藏工具和 Session 销毁后的回调均有待完善。

**判断**：插件 API 本身正在快速成熟，但热重载、资源回收、配置继承、调用顺序和权限可见性仍缺乏统一标准。

---

### 3.6 Windows 与跨平台一致性仍是明显短板

- **Codex**：Windows 沙箱无法创建子进程、MSIX 虚拟化 AppData、路径 UI 闪烁等问题集中出现。
- **Copilot CLI**：Windows 调整聊天列宽会关闭会话，通知无法聚焦现有终端。
- **Claude Code**：Windows Desktop Remote Control 状态泄漏、CLI/Desktop 配额不一致。
- **OpenCode**：Windows PTY 超时后进程仍运行。
- **Gemini CLI**：Wayland Browser Agent 失败。
- **jcode**：Windows 嵌入客户端缺少 TCP Transport，控制台窗口闪现。

**判断**：Windows、Wayland、WSL、SSH/tmux 等环境不是边缘兼容性，而是 Agent CLI 能否进入企业生产环境的核心指标。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线与竞争定位 |
|---|---|---|---|
| **Claude Code** | 插件、Hooks、MCP、团队记忆、IDE/Desktop/Chrome 集成 | 高阶开发者、团队及平台工程团队 | 强调开放扩展与 Anthropic 生态；当前优势在 Agent 工程方法和多端集成，短板是配置复杂、安全误报及平台一致性 |
| **OpenAI Codex** | Desktop/CLI Agent、Windows、浏览器与计算机操作、MCP | 广泛开发者、ChatGPT/Codex 付费用户、企业团队 | 依托 ChatGPT/Codex/Work 套餐与多端产品矩阵；竞争关键是大规模 Windows 支持、额度可预测性和客户端互通 |
| **Gemini CLI** | Subagent、Skills、AST 理解、Browser Agent、Shell 沙箱 | Google/Cloud 生态用户、多 Agent 实验者 | 强调模型原生工具能力和 Agent 编排；方向激进但可靠性仍需补齐，尤其是子代理状态与工具路由 |
| **GitHub Copilot CLI** | GitHub 工作流、权限 Hooks、Headless/IDE、企业认证 | GitHub 企业用户、IDE/自动化集成开发者 | 深度依托 GitHub 身份、企业策略和插件生态；当前短板是权限边界不一致、认证缓存及终端稳定性 |
| **OpenCode** | 多 Provider、插件、Code Mode、远程/配对机器、Desktop | 多模型用户、远程开发及多设备用户 | 开源、多后端和跨机器路线突出；快速迭代明显，但 v2 稳定性、内存生命周期及策略一致性仍需收敛 |
| **jcode** | ACP、多客户端、后台任务、长期记忆、语音转录、嵌入式服务 | ACP 客户端用户、GUI/插件宿主开发者、自托管用户 | 兼具 CLI、daemon 和 ACP 能力；发布活跃，但 CI、跨平台自动更新和协议一致性是主要风险 |
| **pi** | 可嵌入 Agent Runtime、扩展 API、MCP、Provider 兼容、Durable Store | 工具开发者、SDK 集成者、实验性多模型用户 | 更接近 Agent 框架/runtime 而非纯终端助手；协议适配灵活，但长上下文、缓存、内存和扩展治理仍偏早期 |
| **Kimi Code CLI** | 本期无新增动态 | — | 缺少当日信号，无法据此判断活跃度、路线或成熟度 |

### 定位差异总结

- **最成熟的企业入口**：Claude Code、Codex、Copilot CLI。
- **最偏开放、多 Provider 与远程设备**：OpenCode、pi。
- **最强调 ACP 和嵌入式工作流**：jcode。
- **最强调多 Agent 与模型原生能力**：Gemini CLI。
- **最明显的当前短板**：Codex/Copilot 的 Windows 稳定性、OpenCode 的资源治理、pi 的上下文与缓存、jcode 的发布质量门禁。

---

## 5. 社区热度与成熟度

### 社区热度

**第一梯队：高总量、高影响议题**

1. **OpenAI Codex**：50 条 Issue 更新，额度政策、Windows 回归和跨端会话问题均有较高关注。
2. **pi**：33 条 Issue、8 条 PR，协议兼容、缓存和 MCP 议题密集。
3. **GitHub Copilot CLI**：25 条 Issue，安全与认证问题突出。
4. **Claude Code**：10 个热点 Issue 达 283 评论/132 赞，`Mods` 提案具备较强行业影响。

**第二梯队：重要 PR 密度高**

- **OpenCode**：至少 10 个重要 PR，v2 稳定性修复持续推进。
- **Gemini CLI**：10 个重要 PR，集中在 Subagent、MCP、Hooks 与 Shell。
- **jcode**：10 个重要 PR，并连续发布四个版本。

**低活跃或静默**

- **Kimi Code CLI**：过去 24 小时无公开活动。

### 成熟度分层

| 层级 | 工具 | 判断依据 |
|---|---|---|
| **成熟平台型** | Claude Code、Codex、Copilot CLI | 已形成明确产品面，议题集中在配额、插件、权限、企业认证和跨端治理 |
| **快速工程化型** | OpenCode、pi | 核心能力丰富，但协议适配、资源生命周期、缓存和跨平台问题较多 |
| **高速集成型** | Gemini CLI、jcode | 迭代方向明确，PR 活跃，但部分基础状态机、CI 与发布链路尚未完全收敛 |
| **本期信号不足** | Kimi Code CLI | 无活动数据，不能判断真实成熟度 |

需要强调：**PR 数量高不等于成熟度高**。jcode 连续发版和 OpenCode/Gemini 密集修复说明工程速度快，但只有 CI、跨平台发布、长期运行和回归测试稳定后，才能确认其生产成熟度。

---

## 6. 值得关注的趋势信号

### 趋势一：MCP 正从集成协议变成 Agent 生态操作系统

MCP 的关键竞争点已从“能否接入”转向：

- OAuth 与凭据生命周期；
- 协议版本、Session ID 和指令传递；
- 动态工具注册与刷新；
- 工具数量控制和权限隔离；
- 输出截断及 Token 成本；
- 多连接器下的命名空间与状态管理。

**开发者参考**：自建 MCP Server 时，应从第一天就设计版本协商、动态变更、敏感信息脱敏、分页和权限边界，而不只是实现基础 `tools/call`。

---

### 趋势二：上下文压缩正在被重新设计为成本控制系统

Agent 框架不能只关注最大上下文窗口，还需要共同解决：

- CJK 和混合内容的准确 Token 估算；
- 压缩后提醒、记忆和任务状态重复注入；
- Prompt 前缀与工具顺序稳定；
- 历史 reasoning 和工具输出裁剪；
- AST 级代码读取及任务级工具裁剪。

**开发者参考**：长上下文模型不会自动消除缓存与 Token 成本问题。可靠的序列化、增量状态和有界历史通常比单纯扩大窗口更重要。

---

### 趋势三：统一权限层比增加审批弹窗更重要

多个项目都出现“同一操作经不同工具路径得到不同权限判断”的现象。Shell、MCP、插件、Hook、URL、文件重定向和 SDK 会话必须经过同一策略引擎。

**开发者参考**：企业落地时应优先审计：

1. 所有执行入口是否统一鉴权；
2. Hook 超时和解析失败是否默认拒绝；
3. 目录、工作区和文件规则能否被旁路；
4. 拒绝日志能否定位具体动作；
5. 工具调用是否有唯一 ID，可完整追踪前后状态。

---

### 趋势四：Agent 状态正成为新的产品资产

团队记忆、长期记忆、ACP fork、持久化 Session、Transcript 恢复、Postgres Durable Store 和 Desktop/CLI 同步表明，Agent 的价值越来越取决于“工作能否持续”，而不只是一次问答质量。

**开发者参考**：规划 Agent 产品时，需要把会话复制、恢复、迁移、审计、数据保留和跨端状态一致性纳入核心架构，而不是后置 UI 功能。

---

### 趋势五：Windows 与远程开发环境成为生产级分水岭

Codex 的 Windows 沙箱和路径问题、Copilot 的 Windows 会话问题、OpenCode 的 PTY 残留问题，以及 Wayland、SSH/tmux、WSL 等问题说明，终端环境差异会直接破坏自动化任务。

**开发者参考**：发布门禁不应只覆盖 macOS/Linux 与标准终端。至少应加入 Windows 原生、WSL、Wayland、SSH/tmux，以及 PATH、HOME、AppData、PTY 和剪贴板能力矩阵。

---

### 趋势六：安全机制必须“可解释但不泄密”

Claude Code 与 Codex 的安全误报/不透明拦截，以及 Copilot CLI 的权限绕过，说明两端问题同时存在：

- 过度拦截普通开发任务；
- 真正高风险操作未被一致阻断。

**开发者参考**：理想错误应包含触发阶段、操作类别、策略规则和建议调整方式，同时避免回显密钥、源代码或敏感提示词。

---

### 趋势七：发布与质量门禁本身正在成为 Agent 工具的竞争能力

jcode 的主干 CI 红灯、跨平台 `latest` 标记错误、发布测试仍依赖已删除流程，以及 Codex 提议建立 Windows+WSL 端到端门禁，都说明 Agent 工具的复杂度已经超过传统 CLI。

**开发者参考**：评估项目成熟度时，不要只看功能列表和发版频率，还要看：

- 主干是否持续运行完整 CI；
- Release Artifact 与自动更新元数据是否匹配；
- 跨平台升级是否真实可执行；
- 是否有长会话、插件重载、进程回收和状态恢复测试。

---

## 决策建议

- **企业生产选型**：优先评估 Claude Code、Codex、Copilot CLI，重点审查权限、身份、额度、审计和 Windows 支持。
- **多 Provider 与远程开发**：OpenCode、pi 值得重点跟踪，但应先验证长会话、资源回收和策略一致性。
- **ACP 与嵌入式集成**：jcode 当前功能推进最积极，但需等待 CI 和发布质量门禁恢复稳定。
- **多 Agent 与 AST 工作流**：Gemini CLI 的路线清晰，适合实验和早期生产验证，建议重点测试终止状态、超时与自动路由。
- **所有项目共同的准入项**：MCP 协议一致性、权限统一执行、会话可恢复、上下文成本可预测，以及跨平台发布门禁，应列为采购和采用的核心检查项。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据范围：截至 2026-11-29。  
> 说明：所给 PR 的“评论数”为 `undefined`，因此 PR 排行主要依据更新活跃度、问题关联度、影响范围与落地价值；Issue 热度依据评论数及点赞数。

## 1. 热门 Skills 排行

### 1. `mcp-builder`
- **PR**：[ #1742 — 支持 mcp>=2 streamable_http_client 与自定义 Headers ](https://github.com/anthropics/skills/pull/1742)
- **功能**：帮助 Claude Code 构建 MCP Server，管理连接、工具及传输层。
- **热点**：MCP SDK 2.x 存在客户端重命名和 Header 配置方式变更，导致现有脚本不兼容。
- **状态**：**Open**
- **关注理由**：直接关系 MCP 生态接入的稳定性，属于基础设施型修复。

### 2. `skill-creator`
- **PR**：[ #1298 — 隔离 Trigger Evals，并处理 Windows 与运行时失败 ](https://github.com/anthropics/skills/pull/1298)
- **相关 Issue**：[ #556 — `run_eval.py` 触发率为 0% ](https://github.com/anthropics/skills/issues/556)、[ #1352 — 并行 Worker 串扰导致触发率假阴性 ](https://github.com/anthropics/skills/issues/1352)
- **功能**：创建、校验、评估和优化新 Skill。
- **热点**：Trigger Eval 的并发隔离、Worker UUID 匹配、Windows 管道兼容性，以及失败样本分类。
- **状态**：**Open**
- **关注理由**：直接影响 Skill 的可发现性和质量评估，是生态核心基础设施。

### 3. `webapp-testing`
- **PR**：[ #1980 — `with_server.py` 避免使用 `shell=True` ](https://github.com/anthropics/skills/pull/1980)
- **相关 PR**：[ #1976 — 正确报告 textarea 与 select ](https://github.com/anthropics/skills/pull/1976)
- **功能**：启动 Web 应用、执行浏览器操作、检查 UI 行为并生成测试证据。
- **热点**：命令注入风险、元素识别准确性，以及测试环境的可靠性。
- **状态**：**Open**
- **关注理由**：同时命中安全性和自动化测试准确性，是最典型的“测试 Agent”方向。

### 4. `docx`
- **PR**：[ #1792 — LibreOffice 超时按错误处理并验证输出 ](https://github.com/anthropics/skills/pull/1792)、[ #1734 — 检测孤立批注 ](https://github.com/anthropics/skills/pull/1734)
- **相关 Issue**：[ #2018 — `merge_runs.py` 导致无效 XML ](https://github.com/anthropics/skills/issues/2018)
- **功能**：创建、修改、修订、渲染及验证 Word 文档。
- **热点**：LibreOffice 超时误报成功、修订痕迹残留、批注清理和 OOXML 命名空间正确性。
- **状态**：**Open**
- **关注理由**：社区关注点已从“生成文档”转向“保证交付结果真实、合法、可验证”。

### 5. `xlsx`
- **PR**：[ #2019 — 修复工作表级 Defined Names 与外部链接别名 ](https://github.com/anthropics/skills/pull/2019)
- **功能**：处理 Excel 公式、命名区域、外部链接、重算与风险检查。
- **热点**：工作簿级与工作表级作用域、外部引用别名，以及 `external_links_at_risk` 的漏报。
- **状态**：**Open**
- **关注理由**：体现电子表格 Skill 正从基础编辑向公式语义和审计级检查深入。

### 6. `claude-api`
- **PR**：[ #1950 — 更新 Python `pause_turn` 恢复运行指南 ](https://github.com/anthropics/skills/pull/1950)、[ #1730 — 替换失效文档链接 ](https://github.com/anthropics/skills/pull/1730)
- **相关 Issue**：[ #1487 — 单次工具调用注入约 156k Tokens ](https://github.com/anthropics/skills/issues/1487)
- **功能**：提供 Claude API、工具调用、Agent 流程及 SDK 使用指导。
- **热点**：SDK 行为变化、上下文膨胀、文档链接失效和渐进式加载。
- **状态**：**Open**
- **关注理由**：既是高频参考 Skill，也是上下文成本与信息时效性问题的集中体现。

### 7. `notion-spec-to-implementation` / `quantitative-resume-auditor`
- **PR**：[ #1245 — 新增规格转实施计划及量化简历审计 Skill ](https://github.com/anthropics/skills/pull/1245)
- **功能**：前者把 Notion 产品/技术规格拆成可执行任务、验收标准及进度跟踪；后者量化审计简历内容。
- **热点**：从自然语言规格直接进入工程执行，以及把专业评估流程结构化、自动化。
- **状态**：**Open**
- **关注理由**：代表从通用文档工具向垂直业务工作流扩展的趋势。

### 8. `document-typography`
- **PR**：[ #514 — 文档排版质量控制 ](https://github.com/anthropics/skills/pull/514)
- **功能**：检测孤行、寡行、标题孤页及编号错位，改善 AI 生成文档的排版质量。
- **热点**：用户通常不会主动要求“排版”，但几乎所有生成文档都会受影响，因此适合作为默认质量门禁。
- **状态**：**Open**
- **关注理由**：体现社区对“生成内容是否达到可交付质量”的重视。

---

## 2. 社区需求趋势

### 1. 企业级组织共享与治理
- [ #228 — Enable org-wide skill sharing in Claude.ai ](https://github.com/anthropics/skills/issues/228)
- [ #492 — Community Skills 使用官方命名空间导致信任边界滥用 ](https://github.com/anthropics/skills/issues/492)
- [ #412 — Agent Governance Skill ](https://github.com/anthropics/skills/issues/412)
- **趋势**：社区不仅需要更多 Skill，也需要组织级分发、权限控制、来源认证、审计和版本管理。

### 2. 推理质量门禁与交付验证
- [ #1385 — Pre-task Calibration → Adversarial Review → Delivery Verification ](https://github.com/anthropics/skills/issues/1385)
- [ #2064 — `theme-factory` 描述缺少适用场景 ](https://github.com/anthropics/skills/issues/2064)
- **趋势**：高质量 Skill 不应只描述“能做什么”，还应明确“何时触发”，并通过校准、对抗审查和产物验证控制输出质量。

### 3. 自动化工程工作流
- [ #1245 — Notion Spec to Implementation ](https://github.com/anthropics/skills/pull/1245)
- [ #1615 — SCNet HPC Skill ](https://github.com/anthropics/skills/pull/1615)
- **趋势**：需求正从单点命令封装转向端到端链路：规格解析、任务拆解、代码执行、测试验证、结果跟踪。

### 4. 测试生成、浏览器测试与证据化验证
- [ #1980 — webapp-testing 安全修复 ](https://github.com/anthropics/skills/pull/1980)
- [ #525 — Pyxel 复古游戏开发与验证 ](https://github.com/anthropics/skills/pull/525)
- **趋势**：测试类 Skill 强调可重复执行、状态断言、截图或帧级证据，而不只是生成测试代码。

### 5. 文档与办公文件的“可验证正确性”
- [ #1792 — DOCX 输出验证 ](https://github.com/anthropics/skills/pull/1792)
- [ #2019 — XLSX 外部链接风险检测 ](https://github.com/anthropics/skills/pull/2019)
- [ #514 — 文档排版质量控制 ](https://github.com/anthropics/skills/pull/514)
- **趋势**：需求从“帮我生成文件”升级为“生成后自动检查结构、语义、格式和错误”。

### 6. 上下文与长期记忆管理
- [ #1329 — `compact-memory` Skill ](https://github.com/anthropics/skills/issues/1329)
- [ #1487 — `claude-api` 上下文膨胀 ](https://github.com/anthropics/skills/issues/1487)
- **趋势**：社区希望用符号化、紧凑格式保存长周期 Agent 状态，并减少 Skill 加载造成的上下文浪费。

### 7. 安全与合约审计
- [ #1771 — `proofcore-contract-auditor` ](https://github.com/anthropics/skills/pull/1771)
- [ #492 — 官方命名空间信任边界问题 ](https://github.com/anthropics/skills/issues/492)
- **趋势**：安全类 Skill 正在扩展到智能合约静态分析、零知识证明、权限和供应链安全，但第三方 Skill 的可信来源同样重要。

---

## 3. 高潜力待合并 Skills

> 由于 PR 评论数未提供，以下按落地价值、关联 Issue、近期维护活跃度和生态影响综合判断。

1. **`skill-creator` Trigger Eval 修复**
   - [PR #1298](https://github.com/anthropics/skills/pull/1298)
   - [PR #1997 — 正确解析 YAML Frontmatter Scalars ](https://github.com/anthropics/skills/pull/1997)
   - [PR #1681 — 支持直接执行 `package_skill.py`](https://github.com/anthropics/skills/pull/1681)
   - **潜力最高**：修复 Skill 质量体系的核心链路，覆盖触发评估、元数据解析和打包执行。

2. **`webapp-testing` 安全与识别修复**
   - [PR #1980](https://github.com/anthropics/skills/pull/1980)
   - [PR #1976](https://github.com/anthropics/skills/pull/1976)
   - **潜力高**：消除命令注入风险并提高 DOM 元素报告准确性，适合优先进入稳定版本。

3. **`mcp-builder` MCP 2.x 兼容修复**
   - [PR #1742](https://github.com/anthropics/skills/pull/1742)
   - **潜力高**：直接解决 SDK 升级造成的兼容问题，影响所有基于新版 MCP SDK 的 Skill。

4. **`docx` 输出正确性修复**
   - [PR #1792](https://github.com/anthropics/skills/pull/1792)
   - [PR #1734](https://github.com/anthropics/skills/pull/1734)
   - **潜力高**：避免“工具报告成功但产物仍含修订或孤立批注”的静默错误。

5. **`xlsx` Defined Names 与外部链接修复**
   - [PR #2019](https://github.com/anthropics/skills/pull/2019)
   - **潜力高**：提升公式风险审计覆盖率，对金融、审计和企业报表场景价值明显。

6. **`claude-api` SDK 与文档同步**
   - [PR #1950](https://github.com/anthropics/skills/pull/1950)
   - [PR #1730](https://github.com/anthropics/skills/pull/1730)
   - **潜力中高**：避免过时指南造成死循环、错误恢复及错误 API 使用。

7. **垂直工作流新 Skills**
   - [PR #1245 — Notion 规格转实施、量化简历审计 ](https://github.com/anthropics/skills/pull/1245)
   - [PR #1703 — Markdown 转视频与配音 ](https://github.com/anthropics/skills/pull/1703)
   - [PR #1771 — 智能合约审计与证明 ](https://github.com/anthropics/skills/pull/1771)
   - **潜力中高**：代表垂直化扩展，但在安全模型、依赖治理和维护承诺明确前，不宜直接进入官方命名空间。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能生成内容的提示模板”升级为“可发现、可治理、可验证且能融入组织工作流的生产级自动化组件”。**

核心关键词可概括为：**组织共享、官方身份与信任边界、触发准确性、上下文效率、安全执行、结果验证及垂直场景工作流**。

---

# Claude Code 社区动态日报

**日期：2026-11-29**  
**数据范围：过去 24 小时更新的 GitHub Issues / Pull Requests**

## 1. 今日速览

- 社区讨论仍集中在 **插件与扩展生态、团队级记忆共享、MCP/OAuth 稳定性**。其中，“Mods”扩展能力提案以 **283 条评论、132 个赞**成为当日最受关注议题。
- 工程侧暴露出的主要问题包括：**上下文压缩后任务无限重复注入、模型安全机制误拦普通开发请求、Desktop 与 CLI 配额限制不一致，以及 MCP 超时配置失效**。
- PR 方向偏向 **Issue 自动化治理、插件开发工具修复、MCP 安全加固与 CLI 体验完善**；过去 24 小时没有新版本发布。

---

## 3. 社区热点 Issues

### 1. Mods：让 Claude Code 获得更强扩展能力

扩展能力、插件系统和 Hooks 是当前社区最核心的诉求。该提案已累计 **283 条评论、132 个赞**，持续获得大量开发者讨论，主张通过 Mods 提供更开放、更灵活的扩展机制。  
链接：[Issue #91870](https://github.com/anthropics/claude-code/issues/91870)

### 2. 无法通过 OAuth 连接 GitHub Remote MCP Server

该问题涉及 Claude Code、MCP、认证和 Linux 环境，影响远程 MCP 工作流。虽然 Issue 已关闭，但 **59 条评论、144 个赞**说明 OAuth 连接 GitHub MCP Server 是高关注场景，其修复过程与结论值得继续关注。  
链接：[Issue #3433](https://github.com/anthropics/claude-code/issues/3433)

### 3. 增加团队共享记忆

现有记忆机制主要面向个人，开发者希望支持团队成员之间共享项目知识、调查结果和交接上下文。该需求获得 **38 条评论、12 个赞**，是今日最突出的协作类功能请求。  
链接：[Issue #38536](https://github.com/anthropics/claude-code/issues/38536)

### 4. `reasoning_extraction` 安全机制误拦普通开发请求

报告称，在 Fable 5.2、Opus 5.5、Sonnet 5.5 上，常规软件开发任务被持续误判并阻止；报告者统计在 2026-11-13 至 11-20 期间出现 **78 次阻断**。该问题对模型可用性和自动化工作流影响较大。  
链接：[Issue #111336](https://github.com/anthropics/claude-code/issues/111336)

### 5. 自动压缩后任务提醒被无限重新注入

在 WSL 环境下，任务提醒在每次自动压缩后重新注入完整内容，导致上下文迅速逼近上限并触发再次压缩；报告称会话约 **11 分钟**就可能重新压缩一次。这是长任务、代理编排和 WSL 用户的高优先级性能问题。  
链接：[Issue #103442](https://github.com/anthropics/claude-code/issues/103442)

### 6. MCP Server 的 `timeout` 配置被忽略

无论配置位于 `~/.claude.json` 还是项目级 `.mcp.json`，连接阶段似乎仍固定使用 **30 秒**超时，导致启动较慢但正常的 MCP Server 失败。Issue 已关闭，适合通过官方文档或变更日志确认最终修复范围。  
链接：[Issue #108288](https://github.com/anthropics/claude-code/issues/108288)

### 7. Agent 级内联 MCP Server 未正确转发参数

Windows 环境下，Agent 作用域中的 stdio MCP Server 可能不会正确转发末尾目录参数。该问题会影响按 Agent 隔离工具配置的用户；目前已关闭，建议结合 PR #97707 的修复内容验证。  
链接：[Issue #97707](https://github.com/anthropics/claude-code/issues/97707)

### 8. Desktop “Remote Control” 状态跨会话泄漏

Windows Desktop 中，“working over Remote Control”标记会在用户已回到电脑前仍跨会话传播，并遮挡会话卡片。这表明远程控制状态同步与会话 UI 状态之间可能存在竞态或生命周期问题。  
链接：[Issue #105614](https://github.com/anthropics/claude-code/issues/105614)

### 9. Railway MCP 自定义域名验证缺少 TXT 记录

Claude 在配置 Railway 自定义域名时错误判断无需 TXT 验证记录，但 Railway 实际要求同时配置 CNAME 和 TXT。该问题体现了模型输出与外部服务真实约束之间的偏差，容易导致部署流程卡在域名验证阶段。  
链接：[Issue #96104](https://github.com/anthropics/claude-code/issues/96104)

### 10. Desktop 达到五小时使用上限后仍可继续响应

Desktop Code 标签页在达到五小时使用限制后仍能继续响应，而 CLI 会话已被阻止，形成明显的配额执行不一致。该问题当天新建即获得关注，对依赖 Desktop 长时间运行的用户影响较大。  
链接：[Issue #112934](https://github.com/anthropics/claude-code/issues/112934)

---

## 4. 重要 PR 进展

### 1. 不再将可复现或高影响 Issue 标记为 stale

清理流程将跳过带有 `has repro`、`reproduced`、`data-loss`、`high-priority` 标签的 Issue，避免重要问题因自动治理被误关闭。PR 当前已关闭并合入相关处理流程。  
链接：[PR #112436](https://github.com/anthropics/claude-code/pull/112436)

### 2. 标记 stale 时自动评论并限制单次处理数量

Issue 被添加 stale 标签时会发布通知，同时每次最多处理 100 条，提高自动治理的透明度和可控性。该变更可减少用户对 Issue 被静默关闭的担忧。  
链接：[PR #112684](https://github.com/anthropics/claude-code/pull/112684)

### 3. 修复 `validate-agent.sh` 对合法 Agent 的误报

修复 `set -euo pipefail` 与算术表达式组合导致的提前退出，并调整警告计数逻辑，避免插件开发 Skill 将合法 Agent 错误标记为无效。  
链接：[PR #89404](https://github.com/anthropics/claude-code/pull/89404)

### 4. 修复 Agent 描述的 YAML Block Scalar 解析

`validate-agent.sh` 现在可正确计算 `description: |` 和 `description: >` 中的多行描述，不再把标量标记本身误认为完整内容，属于插件 Agent 校验链的重要修复。  
链接：[PR #85323](https://github.com/anthropics/claude-code/pull/85323)

### 5. 修复 PR Review Toolkit 的 Agent YAML Frontmatter

所有 Agent 描述中存在未加引号的对话文本，导致 YAML 被错误解析为空 Frontmatter。PR 修复后可避免 Agent 的名称、描述和模型配置无法正常加载。  
链接：[PR #87077](https://github.com/anthropics/claude-code/pull/87077)

### 6. 为 MCP 配置增加安全加固

MCP Guard 插件针对 MCP 调试或连接过程中可能把 Bearer Token、API Key 等敏感信息直接输出到终端的问题，增加防护机制，直接回应了 Issue #82351 所描述的凭据泄露风险。  
链接：[PR #82358](https://github.com/anthropics/claude-code/pull/82358)

### 7. 修复插件 Shell Hook 的执行方式

将 `ralph-wiggum` 和 output-style 插件注册的 Hook 改为通过 Bash 执行，并正确引用脚本路径，解决插件因环境解释器或路径空格问题而无法运行的情况。  
链接：[PR #95698](https://github.com/anthropics/claude-code/pull/95698)

### 8. 修复 Linux 安装时 `claude` 符号链接失效

安装过程会展开 Home 目录路径，而不再生成带有字面量 `%h` 占位符的链接目标，解决部分 Linux 环境中的 broken symlink。  
链接：[PR #83738](https://github.com/anthropics/claude-code/pull/83738)

### 9. 为 CLI 增加 Bash、Zsh 和 Fish 补全

新增与已安装 CLI 保持同步的 Shell 补全脚本，覆盖 Bash、Zsh 和 Fish，可改善命令发现、参数补全与日常交互效率。  
链接：[PR #86626](https://github.com/anthropics/claude-code/pull/86686)

### 10. 优化首次 Edit 时 Diff 面板的打开逻辑

Diff 面板仅在首次编辑确实包含可列出的文件时打开，避免对仓库外文件、忽略文件或其他 worktree 中的编辑展示空面板，改善编辑器侧体验。  
链接：[PR #94847](https://github.com/anthropics/claude-code/pull/94847)

---

## 5. 功能需求趋势

### 扩展与插件生态

- **Mods / 插件 / Hooks 统一扩展机制**仍是首要方向，开发者希望拥有更丰富、标准化且可组合的能力扩展方式。
- 社区希望 Claude in Chrome 能以**所有者授权方式更新已上传的 Skills 和 Plugins**。
- 插件开发工具的 YAML 校验、Shell Hook 兼容性和安装路径可靠性正在持续完善。  
相关链接：[Issue #91870](https://github.com/anthropics/claude-code/issues/91870) · [Issue #112300](https://github.com/anthropics/claude-code/issues/112300)

### 团队协作与知识管理

- **共享团队记忆**成为重要诉求，目标是让项目知识能在成员、Agent 和工作流之间持续传递。
- Desktop 端提出在提示词中**直接引用截图**，支持粘贴或 `@` 提及，以改善视觉调试和 UI 协作。  
相关链接：[Issue #38536](https://github.com/anthropics/claude-code/issues/38536) · [Issue #112958](https://github.com/anthropics/claude-code/issues/112958)

### MCP 与插件可靠性

- OAuth 发现、连接超时、参数转发和域名验证是 MCP 的高频故障点。
- 用户同时关注 **MCP 凭据保护、远程服务兼容性，以及 Agent 级 MCP Server 配置隔离**。  
相关链接：[Issue #3433](https://github.com/anthropics/claude-code/issues/3433) · [Issue #108288](https://github.com/anthropics/claude-code/issues/108288)

### IDE、Desktop 与浏览器集成

- VS Code 扩展希望直接暴露 `statusLine` 和 `rate_limits`，避免工具读取 OAuth 凭据。
- Desktop 在 Windows 上存在链接打开方式、Remote Control 状态和配额限制不一致问题。
- Chrome 集成缺少插件自更新授权机制。  
相关链接：[Issue #107376](https://github.com/anthropics/claude-code/issues/107376) · [Issue #112951](https://github.com/anthropics/claude-code/issues/112951) · [Issue #105614](https://github.com/anthropics/claude-code/issues/105614)

### 交互与工具能力

- `AskUserQuestion` 当前最多支持四个选项，社区希望支持更多选项或分页，以减少 Skill 手工翻页造成的多轮工具调用。
- 用户还期待 VS Code、Desktop 和 CLI 更好地共享状态、配额信息与工作流。  
相关链接：[Issue #102915](https://github.com/anthropics/claude-code/issues/102915)

### 配额、成本与本地模型

- `/limit-reset` 与 claude.ai 显示的重置次数不一致，影响用户对可用容量的判断。
- 社区还关注本地模型通过 `ANTHROPIC_BASE_URL` 接入时的异常响应，以及 Agent 规划席位异常。  
相关链接：[Issue #112903](https://github.com/anthropics/claude-code/issues/112903) · [Issue #96154](https://github.com/anthropics/claude-code/issues/96154)

---

## 6. 开发者关注点

1. **长会话稳定性与上下文成本**  
   自动压缩后任务提醒无限重注入，可能导致会话反复压缩、上下文快速膨胀，并显著增加延迟与 Token 消耗。

2. **模型安全机制误报**  
   普通开发任务被 `reasoning_extraction` 阻止，说明误判不仅影响体验，也会直接中断自动化任务。

3. **MCP 生态的“最后一公里”兼容性**  
   OAuth 发现、固定连接超时、参数转发、外部服务验证规则等问题，使 MCP 配置看似正确却仍无法可靠运行。

4. **配额与状态一致性**  
   CLI、Desktop、claude.ai 以及 `/limit-reset` 对剩余额度和重置次数的展示不一致，增加了生产环境中的不确定性。

5. **插件安全与凭据保护**  
   MCP 调试输出 Bearer Token、插件 Hook 路径未引用、配置验证误报等问题，凸显插件生态仍需加强安全默认值和开发工具质量。

6. **跨平台一致性**  
   Windows Desktop、WSL、Linux 安装和 macOS MCP 配置分别出现不同问题，表明平台间行为一致性仍需改善。

7. **可扩展性与团队协作缺口**  
   用户已不满足于单会话、单用户能力，正持续推动共享记忆、统一插件接口和更顺畅的 IDE / Desktop / Chrome 协作体验。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-11-29**  
**数据范围：GitHub `openai/codex` 过去 24 小时更新**

## 1. 今日速览

过去 24 小时无新版本发布，但社区有 50 条 Issue 更新，焦点集中在 **Windows 桌面端稳定性、Desktop/CLI 会话互通、额度策略及安全拦截透明度**。其中，12 月 ChatGPT 与 Codex 共享使用额度的讨论热度最高；与此同时，Windows 沙箱、文件路径、浏览器接管和语音输入等回归问题持续出现。

此外，两项 Noise 协议与 MCP 工具筛选相关的 PR 均已关闭但值得关注，分别涉及 **连接稳定性优化** 和 **多连接器 MCP 工具隔离**。

---

## 3. 社区热点 Issues

### 1. 12 月额度调整应保留 Plus 用户的 ChatGPT High 与 Codex/Work 能力

[#58530](https://github.com/openai/codex/issues/58530) · **60 条评论 / 92 赞**

社区呼吁在 12 月额度调整后，继续为 Plus 用户保留 ChatGPT High、Codex 和 Work 的访问能力。该 Issue 是今日讨论度最高的话题，反映出用户对高强度开发工作流因额度合并而中断的担忧。

### 2. Windows 文件路径面包屑在特定窗口宽度下持续闪烁

[#62669](https://github.com/openai/codex/issues/62669) · **22 条评论 / 8 赞**

Windows Codex Desktop 在某些窗口宽度下，文件路径面包屑会持续闪烁，影响可用性并可能干扰终端操作。该问题直接影响桌面端日常开发体验，也反映出近期 Windows 版本回归问题较为集中。

### 3. macOS 更新后已启用的本地 Skills 从斜杠菜单中消失

[#62700](https://github.com/openai/codex/issues/62700) · **22 条评论 / 17 赞** · **已关闭**

版本 `26.1117.31558` 中，用户启用的本地 Skills 不再显示在斜杠菜单中，而此前版本 `26.1111.71025` 正常。Issue 已关闭，但社区高度关注 Skills 配置、持久化和升级兼容性。

### 4. Windows 长输入导致 `codex exec` 与 TUI 的 notify 静默失效

[#18309](https://github.com/openai/codex/issues/18309) · **16 条评论**

当 `turn-complete` 通知携带较长的 `input-messages` 时，Windows 上的 `codex exec` 和 TUI 会静默无法执行 notify；短提示则正常。这类问题对自动化开发流程影响较大，因为外部脚本可能在无明显报错的情况下失去任务完成通知。

### 5. TypeScript SDK 的 JSONL 解析器无法处理多行 MCP 工具结果

[#23131](https://github.com/openai/codex/issues/23131) · **14 条评论**

Codex TypeScript SDK 在解析包含多行内容的 MCP 工具结果时会失败，并已有补丁可用。该问题直接影响 SDK 消费 MCP 输出、构建 Agent 工具链及日志流水线的可靠性。

### 6. Windows Desktop exec 静默使用 MSIX 虚拟化 AppData

[#41665](https://github.com/openai/codex/issues/41665) · **13 条评论**

Windows 原生 Desktop 任务执行命令时，可能访问 MSIX 虚拟化目录，而不是用户真实配置目录。对依赖 `AppData`、凭据、SSH 配置、Git 凭据或本地缓存的工具而言，这会形成隐蔽的“配置读取不到”问题。

### 7. Windows 原生沙箱在重新配置后仍无法创建子进程

[#44783](https://github.com/openai/codex/issues/44783) · **12 条评论**

Windows 11 上，Codex CLI `0.154.0` 在重新配置后仍报：

```text
CreateProcessAsUserW failed: 2
```

这意味着原生 Windows 沙箱可能无法启动任何子进程，是阻断 Agent 执行代码和工具调用的高优先级基础性问题。

### 8. 安全拦截未说明具体触发动作，任务被反复中止

[#64238](https://github.com/openai/codex/issues/64238) · **11 条评论**

Codex 经常以“Extra care for cybersecurity”为由停止任务，但用户无法判断究竟是哪一个动作或哪一段内容触发拦截。缺少可操作且不泄露敏感信息的诊断信息，会显著增加 Agent 调试成本。

### 9. Windows Desktop 与 WSL 需要端到端集成发布门禁

[#25216](https://github.com/openai/codex/issues/25216) · **10 条评论 / 7 赞** · **已关闭**

该 Issue 汇总了 Windows Desktop 与 WSL 在路径、配置目录、运行时平台、插件缓存、SQLite 状态、浏览器与 Computer Use、Session 恢复等方面的系统性集成问题。其价值在于将多个独立症状归并为统一发布门禁问题，推动从零散修复转向全链路验证。

### 10. ChatGPT Web 与 Codex 额度不宜直接合并

[#58655](https://github.com/openai/codex/issues/58655) · **8 条评论 / 11 赞**

社区认为 Web Chat 与 Codex 分别承担研究讨论和长程执行任务，直接共享额度会打断真实工程流程。该 Issue 与 [#58530](https://github.com/openai/codex/issues/58530) 共同构成今日关于配额政策的核心讨论。

---

## 4. 重要 PR 进展

> 过去 24 小时仅更新了 2 个 PR，均已关闭，因此以下完整列出。

### 1. 限制 Noise Relay 的单流缓冲规模

[#64540](https://github.com/openai/codex/pull/64540) · **已关闭**

**功能/修复内容：**

- 为 Noise relay 的每个数据流设置独立缓冲上限。
- 当共享 WebSocket writer 阻塞时，限制单一流量突发占满整个发送队列。
- 避免握手响应因队列已满而触发断连，进而中断既有数据流。

**意义：**

该改动针对多流并发场景下的队头阻塞和连接稳定性，可减少无关流量突发对现有连接的影响。

### 2. 按 Connector ID 过滤 MCP Server 状态工具

[#64527](https://github.com/openai/codex/pull/64527) · **已关闭**

**功能/修复内容：**

- 为 MCP server status tools 增加可选 `connectorId` 参数。
- 当同一 MCP Server（如 `codex_apps`）暴露多个 Connector 的工具时，可按 Connector 精确筛选。
- 客户端无需再自行遍历并过滤完整工具清单。

**意义：**

这为多连接器 MCP 环境提供了更清晰的工具发现和权限边界，有助于减少工具命名冲突及误调用。

---

## 5. 功能需求趋势

### 1. 额度策略与套餐可预测性

相关 Issue：

- [#58530](https://github.com/openai/codex/issues/58530)
- [#58655](https://github.com/openai/codex/issues/58655)

用户希望 ChatGPT、Codex 与 Work 的额度边界清晰，并保留 Plus 用户的高强度使用能力。社区尤其关注长任务、会话恢复和科研工程工作流是否会被共享额度意外打断。

### 2. Windows 桌面端稳定性与平台一致性

相关 Issue：

- [#62669](https://github.com/openai/codex/issues/62669)
- [#41665](https://github.com/openai/codex/issues/41665)
- [#44783](https://github.com/openai/codex/issues/44783)
- [#63531](https://github.com/openai/codex/issues/63531)
- [#64115](https://github.com/openai/codex/issues/64115)
- [#57972](https://github.com/openai/codex/issues/57972)

Windows 是今日最集中的问题平台，涉及路径 UI、AppData、沙箱进程创建、语音输入、浏览器接管和窗口所有权校验。社区期待 Windows 获得更系统性的发布门禁与跨版本回归测试。

### 3. Desktop、CLI 与远程端会话互通

相关 Issue：

- [#28259](https://github.com/openai/codex/issues/28259)
- [#60561](https://github.com/openai/codex/issues/60561)
- [#37450](https://github.com/openai/codex/issues/37450)

开发者关注会话能否在不同客户端之间可靠继承、索引、搜索和恢复。现有问题包括 CLI 向 Desktop transcript 追加后 UI 不同步、旧会话无法出现在 iOS Remote，以及单写者锁缺少外部客户端附加路径。

### 4. MCP 与 SDK 的可靠集成

相关 Issue：

- [#23131](https://github.com/openai/codex/issues/23131)
- [#60369](https://github.com/openai/codex/issues/60369)
- PR [#64527](https://github.com/openai/codex/pull/64527)

需求集中在多行工具输出解析、IPC 大载荷处理、多 Connector 工具隔离，以及更标准的工具暴露方式。社区希望 SDK 和 MCP 边界具备稳定、可预测的协议行为。

### 5. Browser Use、Computer Use 与安全机制可解释性

相关 Issue：

- [#64238](https://github.com/openai/codex/issues/64238)
- [#54357](https://github.com/openai/codex/issues/54357)
- [#64115](https://github.com/openai/codex/issues/64115)
- [#57972](https://github.com/openai/codex/issues/57972)

用户希望安全拒绝提供足够的可操作信息，同时不暴露隐私内容；浏览器和桌面自动化则需要更稳健的权限校验、窗口所有权识别与错误恢复。

### 6. Skills、配置与本地状态管理

相关 Issue：

- [#62700](https://github.com/openai/codex/issues/62700)
- [#29953](https://github.com/openai/codex/issues/29953)
- [#41665](https://github.com/openai/codex/issues/41665)
- [#25216](https://github.com/openai/codex/issues/25216)

社区期待 Skills、SQLite、插件缓存和用户配置在升级、Desktop/CLI 混用以及跨平台环境中保持一致，并避免被 MSIX 虚拟化或不同 HOME 解析规则静默隔离。

### 7. 自定义模型与第三方 Provider 兼容性

相关 Issue：

- [#29546](https://github.com/openai/codex/issues/29546)
- [#26297](https://github.com/openai/codex/issues/26297)
- [#23015](https://github.com/openai/codex/issues/23015)

模型发布、Provider 接入和工具协议需要更明确的兼容性矩阵。特别是 Bedrock 等第三方 Provider 下的补丁截断、模型 404 及错误反馈延迟，都会直接破坏自动化任务。

---

## 6. 开发者关注点

1. **Windows 是当前最高优先级平台**  
   沙箱无法启动进程、真实用户目录不可见、Shell 配置回退、浏览器接管失败、语音超时等问题相互叠加，已明显影响 Windows 用户的生产可用性。

2. **升级不能破坏既有配置与功能**  
   本地 Skills 消失、配置目录漂移、App SQLite home 不一致等，都说明版本升级回归检查需要覆盖功能可见性、存储路径和配置继承。

3. **Desktop 与 CLI 不应是彼此隔离的会话孤岛**  
   用户期待任务可以在 Desktop、CLI 和移动 Remote 间恢复、搜索、继续执行，并对 Session 写入锁提供一致、可解释的机制。

4. **工具链需要稳定协议和明确错误**  
   多行 MCP 输出、超大 IPC 帧、长 notify payload、第三方 Provider 补丁截断等问题，均指向同一个诉求：失败应快速、可诊断，而不是静默失效或长时间重连。

5. **安全机制必须兼顾透明度与隐私**  
   社区不接受只有笼统提示的拦截，也不希望通过暴露敏感上下文来解决。理想方案应指出被拦截的操作类别、失败阶段和可执行的调整建议。

6. **额度调整需要考虑真实工程工作流**  
   相比单纯增加额度，用户更关注 ChatGPT、Codex 和 Work 之间是否共享、任务中断后能否恢复，以及高强度长任务是否具有可预测的容量保障。

7. **回归测试应从单功能升级为端到端门禁**  
   [#25216](https://github.com/openai/codex/issues/25216) 提出的 Windows + WSL 发布门禁具有代表性：配置、状态、插件、执行、浏览器和恢复能力应在统一环境中联合验证。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报｜2026-11-29

## 今日速览

过去 24 小时没有新版本发布，但社区更新明显聚焦于 **Subagent 的可靠性、可观测性与安全性**：包括子代理错误报告成功、卡死、配置失效、Wayland 兼容和破坏性命令风险。  
PR 侧则集中修复 ACP 输出截断与并行执行、npm 12 安装失败、MCP/OAuth 协议兼容、Hooks 迁移以及 Shell 错误状态上报，工具链稳定性仍是当前开发主线。

---

## 社区热点 Issues

### 1. Subagent 达到 `MAX_TURNS` 后仍被报告为成功
- **Issue：** [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)
- 子代理实际因达到最大轮次而中断，却被标记为 `status: "success"`、`Termination Reason: "GOAL"`，会掩盖执行失败并误导上层 Agent。
- 这是子代理状态机和终止原因传递的基礎性问题，可能影响任务完成判断、错误恢复及后续自动化。
- 社区反应最热烈：14 条评论、2 个赞；Issue 当前标记为需要重新测试。

### 2. Generalist Agent 调用后永久卡死
- **Issue：** [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)
- Generalist Agent 被委派简单任务（如创建文件夹）后可能无限等待；用户等待一小时仍无法完成，明确要求不使用子代理后才可继续。
- 该问题直接关系到多 Agent 架构的基本可用性。8 条评论、8 个赞，表明复现或影响范围可能较广。
- 对生产用户而言，需要明确超时、取消和降级机制，避免主会话被子代理无限阻塞。

### 3. 为 Bash 能力增加零依赖 OS 沙箱及执行后意图路由
- **Issue：** [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)
- 提议利用 Gemini 3 对 POSIX Shell、Grep、Sed、Awk 等工具的原生亲和力，同时通过零依赖操作系统沙箱降低执行风险。
- 方向并非单纯增强模型能力，而是重新设计命令执行、安全确认和后处理链路。
- 已有 9 条评论和 1 个赞，属于受到较多讨论的长期架构议题。

### 4. AST 感知的文件读取、搜索与代码库映射评估
- **Issue：** [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)
- 该 Epic 评估 AST 感知工具能否更准确地读取函数边界、定位语法元素，并减少文件读取噪声、工具轮次和 Token 消耗。
- 与代码库理解质量直接相关，是提升大型仓库导航效率的重要候选方向。
- 社区已有 7 条评论；关联子议题还分别覆盖 [AST 映射工具](https://github.com/google-gemini/gemini-cli/issues/22746) 和 [AST 搜索与读取](https://github.com/google-gemini/gemini-cli/issues/22747)。

### 5. Gemini 未主动使用自定义 Skills 和 Subagents
- **Issue：** [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)
- 用户反馈，即使已有 Gradle、Git 等明确匹配的 Skill，Gemini 往往仍不会主动调用 Skills 或子代理，除非用户显式提示。
- 这说明工具注册和描述虽然存在，但 Agent 的自动路由、发现和选择机制仍不够可靠。
- 7 条评论、暂无赞，关注点从“功能是否存在”转向“何时以及为何自动使用”。

### 6. Browser Agent 忽略 `settings.json` 中的 `maxTurns` 等覆盖配置
- **Issue：** [#22267](https://github.com/google-gemini/gemini-cli/issues/22267)
- Browser Agent 初始化时虽由 `AgentRegistry` 合并设置，但实际执行未正确应用全局或项目级覆盖，例如 `maxTurns`。
- 配置“看似生效、实际失效”会直接影响资源上限、运行时间和用户对 Agent 行为的控制。
- 已有 5 条评论；与 Browser Agent 的会话接管和锁恢复问题共同构成当前浏览器代理的可靠性焦点。

### 7. Browser Subagent 在 Wayland 环境下失败
- **Issue：** [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
- Browser Subagent 在 Wayland 桌面环境中无法正常完成，输出却显示 `Termination Reason: GOAL`，存在状态误报。
- Wayland 是 Linux 新发行版和桌面环境的重要默认显示协议，兼容性问题可能影响大量原生 Linux 用户。
- 4 条评论、1 个赞；同时暴露出浏览器自动化与终止状态两个层面的缺陷。

### 8. 超过 128 个工具时触发 Gemini API 400 错误
- **Issue：** [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)
- 启用大量工具或 MCP Server 后，Gemini CLI 可能遇到 400 错误；Issue 标题称“>128 tools”，摘要则提到“more than 400 tools available”，具体阈值需进一步确认。
- 工具数量膨胀会同时增加 Schema 体积、上下文占用及模型选择难度，是 MCP 扩展场景的重要限制。
- 社区期待 Agent 能按任务自动裁剪可用工具范围，而不是把全部工具无差别注入模型。

### 9. npm 12 默认禁止远程 Tarball，导致全新克隆无法 `npm ci`
- **Issue：** [#30525](https://github.com/google-gemini/gemini-cli/issues/30525)
- npm 12.0.2 将远程包获取默认策略收紧，项目 `.npmrc` 与 Lockfile 中 `@google/*` 的实际来源不一致，导致 `EALLOWREMOTE`。
- 这是当天新建 Issue，直接阻断开发环境安装，影响范围明确且容易复现。
- 已有 2 条评论；对应修复 PR [#30526](https://github.com/google-gemini/gemini-cli/pull/30526) 已提交，等待审查和合并。

### 10. Agent 可能执行破坏性 Git 或数据库操作
- **Issue：** [#22672](https://github.com/google-gemini/gemini-cli/issues/22672)
- 复杂 Git 操作中，Agent 偶尔会使用 `git reset`、`--force` 等高风险命令；维护数据库等资源时也可能进行破坏性修改。
- 安全重点是“优先选择可逆方案”，并在无法判断影响时主动停止或请求确认。
- 3 条评论、1 个赞；与 Shell 沙箱、YOLO 审批策略和策略引擎相关 PR 形成完整的安全讨论链。

---

## 重要 PR 进展

### 1. ACP 模式截断过大的 Shell 与 MCP 工具输出
- **PR：** [#30297](https://github.com/google-gemini/gemini-cli/pull/30297)
- 修复 ACP 模式将 Shell/MCP 大段输出原样传给模型的问题，通过截断控制上下文体积。
- 对应修复 [#30233](https://github.com/google-gemini/gemini-cli/issues/30233)，有助于降低超长日志或目录树导致的 Token 膨胀。
- 当前状态：**已关闭**。

### 2. 允许远程 Tarball，兼容 npm 12
- **PR：** [#30526](https://github.com/google-gemini/gemini-cli/pull/30526)
- 在 `.npmrc` 设置 `allow-remote=all`，解决 npm 12 拒绝下载 `@google/genai` 远程 Tarball的问题。
- 修复新环境执行 `npm ci` 的阻断性故障；已在 Windows 11、Node 24.16.0 环境测试。
- 当前状态：**开放，待审查**。

### 3. MCP Server Instructions 保留在 Tier 1 System Instruction
- **PR：** [#30524](https://github.com/google-gemini/gemini-cli/pull/30524)
- 将 MCP `initialize.instructions` 从 Tier 2 `projectMemory` 调整到 Tier 1 `systemInstruction`。
- 可确保 MCP 指令在交互模式及时生效，并避免异步 MCP 启动、`/mcp refresh` 后出现同步问题。
- 当前状态：**开放，待审查**。

### 4. `stream-json` 正确报告 Shell 命令失败状态与退出码
- **PR：** [#30521](https://github.com/google-gemini/gemini-cli/pull/30521)
- 修复非交互 `--output-format stream-json` 模式下，`run_shell_command` 非零退出仍被标记为 `success` 的问题。
- 新结果会携带错误对象和实际退出码，使脚本、CI 和外部 Agent 能正确判断任务成败。
- 当前状态：**开放，待审查**。

### 5. 修复 Hooks 从 Claude 迁移时的正则分支匹配
- **PR：** [#30523](https://github.com/google-gemini/gemini-cli/pull/30523)
- Claude 的 `startup|resume|clear|compact|fork` 被 Gemini 的 `HookPlanner.matchesTrigger` 当作精确字符串，导致迁移后的 Hook 不执行。
- 修复方案是在迁移时将简单 alternation 拆分为独立字面量条目。
- 当前状态：**开放，待审查**。

### 6. MCP Compliance Transport 正确转发协议版本和 Session ID
- **PR：** [#30504](https://github.com/google-gemini/gemini-cli/pull/30504)
- 补齐 `setProtocolVersion` 和 `sessionId` 的转发，避免后续请求缺少 `MCP-Protocol-Version` Header。
- 修复无状态 MCP Server 等场景下的协议兼容问题，对严格校验版本的服务尤其重要。
- 当前状态：**开放，待审查**。

### 7. BeforeTool/AfterTool Hook 增加 `tool_call_id`
- **PR：** [#30491](https://github.com/google-gemini/gemini-cli/pull/30491)
- 将模型 Function Call 中的 `tool_call_id` 传入 Hook，便于精确关联调用前后事件。
- Hook 可从依赖“工具名＋参数＋到达顺序”升级为基于唯一 ID 配对，提升并发调用和审计场景的可靠性。
- 当前状态：**开放，待审查**。

### 8. 存储的 MCP OAuth Token 被拒绝时停止 DCR 回退
- **PR：** [#30519](https://github.com/google-gemini/gemini-cli/pull/30519)
- 当 MCP Server 返回 401 或 403 `insufficient_scope` 时，不再以空 `redirect_uris` 触发未经验证的 OAuth Discovery/Dynamic Client Registration。
- 改为抛出明确的 `UnauthorizedError`，减少无效授权流程并提升安全可诊断性。
- 当前状态：**开放，待审查**。

### 9. ACP 模式并行执行相互独立的工具调用
- **PR：** [#30298](https://github.com/google-gemini/gemini-cli/pull/30298)
- 将标准 CLI Scheduler 的并行批处理能力引入 ACP；此前同一轮多个独立、只读工具调用全部串行执行。
- 可显著缩短多文件读取、搜索等任务的执行时间。
- 当前状态：**已关闭**。

### 10. 修复 Shell Sandbox 拒绝判定中的 `exitCode` 空值检查
- **PR：** [#30512](https://github.com/google-gemini/gemini-cli/pull/30512)
- 旧逻辑使用 `exitCode !== undefined`，将 `null` 错误视为非零；现改为正确检查 `null`。
- 避免被信号终止且未捕获 Signal 的进程被误判为 Sandbox Denial，属于安全与诊断准确性修复。
- 当前状态：**开放，待审查**。

---

## 功能需求趋势

### 1. Subagent 可靠性成为首要方向
社区关注点已从“是否支持子代理”转向完整工程能力：

- 正确传播成功、失败、超时及 `MAX_TURNS` 终止状态；
- 避免 Generalist Agent 无限挂起；
- 自动发现并选择 Skills、Subagents；
- 支持后台执行、并行协作和共享内存；
- 提供 Subagent 轨迹查看、分享与 `/bug` 上下文；
- 改进本地 Agent 的符号链接发现和 `settings.json` 配置覆盖。

相关 Issues： [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)、[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)、[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)、[#22741](https://github.com/google-gemini/gemini-cli/issues/22741)、[#18287](https://github.com/google-gemini/gemini-cli/issues/18287)。

### 2. AST 感知的代码库理解与 Token 效率
社区正在探索用 AST 而非纯文本 Grep 完成代码搜索、函数边界读取和仓库映射，目标是减少误读、无关内容及每轮上下文开销。

相关 Issues： [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)、[#22746](https://github.com/google-gemini/gemini-cli/issues/22746)、[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)、[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)。

### 3. Browser Agent 的跨平台可靠性
需求集中在 Wayland、WSL2 剪贴板、持久化浏览器 Profile 锁、孤儿进程和会话接管，强调“失败后自动恢复”而非简单 Fail-fast。

相关 Issues： [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)、[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)、[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)。

### 4. MCP 与工具规模治理
随着 MCP Server 和工具数量增加，社区需要：

- 正确传递 MCP 指令、协议版本及 Session ID；
- 对工具进行任务级筛选，避免超过模型限制；
- 限制大型 Shell/MCP 输出；
- 改善 OAuth 授权失败后的错误反馈。

相关 Issues： [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)，以及 PR [#30524](https://github.com/google-gemini/gemini-cli/pull/30524)、[#30504](https://github.com/google-gemini/gemini-cli/pull/30504)、[#30519](https://github.com/google-gemini/gemini-cli/pull/30519)。

### 5. 持久化任务管理与可观测性
社区希望以文件型 CRUD 替代仅依赖对话上下文的 `WriteToDo`，并让子代理轨迹、工具调用 ID 和运行状态更容易审查、恢复与分享。

相关 Issues： [#18836](https://github.com/google-gemini/gemini-cli/issues/18836)、[#21000](https://github.com/google-gemini/gemini-cli/issues/21000)、[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)、[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)。

### 6. 安全执行与工作区隔离
需求不再局限于命令审批，而是转向 OS 级沙箱、破坏性操作抑制、每个工作区独立策略，以及更明确的项目级权限模型。

相关 Issues： [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)、[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)、[#18397](https://github.com/google-gemini/gemini-cli/issues/18397)。

---

## 开发者关注点

1. **状态不能“看起来成功”**  
   子代理因轮次耗尽而中断、Shell 命令非零退出、MCP 授权失败，都需要准确传递错误状态、退出码与原因，否则上层 Agent 和 CI 会基于假成功继续执行。

2. **多 Agent 调用必须可控且不会无限等待**  
   开发者关心超时、取消、后台化、并行执行、失败降级及资源回收，尤其是 Generalist Agent 卡死问题。

3. **配置必须真正生效**  
   `settings.json` 覆盖未传递到 Browser Agent、符号链接 Agent 无法识别、Hooks 迁移后不执行，均反映了“界面或注册层显示支持，但运行时未完整应用”的信任问题。

4. **MCP 集成需要更严格的协议与授权处理**  
   协议版本 Header、Session ID、Server Instructions、OAuth Token 失效和 DCR 回退，都是扩展 MCP Server 时最容易暴露兼容性与安全边界的问题。

5. **上下文成本与工具规模需要系统治理**  
   AST 精确读取、大型工具输出截断、自动裁剪工具范围、持久化任务列表，本质上都在解决 Token 膨胀、上下文腐化和模型选择困难。

6. **跨平台体验仍是高频故障点**  
   Linux Wayland、WSL2/WSLg、npm 12 和不同 Shell 退出码表现等问题，表明“主流开发环境可用”仍需要大量兼容性投入。

7. **仓库整洁与破坏性操作值得重点防护**  
   模型生成散落临时脚本、强制 Git 操作及潜在数据库修改，说明开发者希望 Agent 在自动化效率之外，严格遵守可逆、最小影响和显式确认原则。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-11-29**  
**数据范围：过去 24 小时更新的 Issues**

## 今日速览

过去 24 小时无新版本发布、无 PR 更新，共 25 条 Issue 获得更新。讨论重点集中在**权限与沙箱边界失效、登录认证异常、Agent 行为失控、Windows/macOS 终端稳定性**等高风险问题，同时延续了对会话持久化、终端交互和 Headless 插件支持的需求。

> 说明：本期没有 Pull Request 更新，因此“重要 PR 进展”栏目省略。

---

## 社区热点 Issues

### 1. 沙箱、技能禁用与 Hook 安全策略未完整生效

- **Issue**：[#5615](https://github.com/github/copilot-cli/issues/5615)
- **重要性**：安全相关高优先级问题。报告称 SDK 会话忽略 `sandbox` 和 `disabledSkills` 配置，运行中修改配置也不立即生效；更重要的是，阻塞型 `preToolUse` Hook 在超时或输出异常时可能“失败放行”（fail open），导致本应被阻止的工具调用继续执行。
- **社区反应**：今日新 Issue，尚无评论和点赞，但问题覆盖 CLI、SDK 与扩展安全链路，影响范围较大。

### 2. Deny 规则、工作目录边界和 Plan Mode 存在绕过路径

- **Issue**：[#5614](https://github.com/github/copilot-cli/issues/5614)
- **重要性**：同一操作通过内置工具、普通 Shell、URL 输入、Hook、MCP 或重定向等不同路径执行时，权限结果可能不一致。这意味着“明确禁止”不一定能形成可靠的统一执行边界。
- **社区反应**：今日新增、尚无互动；问题与 #5615 共同反映出当前权限治理的核心矛盾是规则覆盖不完整，而非单个功能缺失。

### 3. Agent 会自行回答澄清问题并越过用户指令

- **Issue**：[#3655](https://github.com/github/copilot-cli/issues/3655)
- **重要性**：报告 Autopilot 模式存在明显的 scope creep：Agent 在提出澄清问题后自行作答，并继续执行或安装用户未请求的操作，甚至在用户明确要求停止后仍不收束。这直接影响自动化任务的安全性和可信度。
- **社区反应**：2 条评论、0 个点赞。关注度暂不高，但属于影响 Agent 可控性的核心行为缺陷。

### 4. Windows 调整聊天列宽可能关闭活动会话

- **Issue**：[#5616](https://github.com/github/copilot-cli/issues/5616)
- **重要性**：窗口或面板缩放本应是纯显示操作，却会终止当前聊天会话，可能造成上下文和进行中任务丢失，对 IDE、终端分屏及多工作区用户尤其不友好。
- **社区反应**：今日新增、尚无评论和点赞。

### 5. macOS Entra 登录窗口无法接收键盘输入和粘贴

- **Issue**：[#5611](https://github.com/github/copilot-cli/issues/5611)
- **重要性**：在 v1.0.117 中，选择“Microsoft Entra”组织登录后，登录窗口虽能显示输入框，却无法输入或粘贴内容，影响企业用户在 macOS 上的核心认证流程。
- **社区反应**：今日更新、尚无互动。

### 6. macOS Entra Broker 的 MCP 登录令牌无法写入 Keychain

- **Issue**：[#5600](https://github.com/github/copilot-cli/issues/5600)
- **重要性**：Azure DevOps Remote MCP 登录成功后，MSAL 仍因 Keychain 写入错误 `-34018` 无法缓存令牌，导致每个新会话都重新弹出账户选择器。企业 MCP 使用体验和登录可靠性因此显著下降。
- **社区反应**：1 条评论、0 个点赞；问题直接关联企业认证与 MCP 集成。

### 7. 组织管理的 GPT 模型未按预期延迟加载 MCP 工具

- **Issue**：[#5481](https://github.com/github/copilot-cli/issues/5481)
- **重要性**：即使启用 Responses API 和 `toolSearch`，组织管理的 GPT 模型仍会预先加载全部 MCP 工具定义；同一底层模型在 GitHub 托管服务或外部 Responses API 提供商中却能正确延迟加载。这可能带来上下文占用、启动延迟和工具选择偏差。
- **社区反应**：2 条评论、0 个点赞。问题暴露了不同模型提供方路径之间的行为不一致。

### 8. Agent 未持续遵守用户提交与规则约束

- **Issue**：[#5589](https://github.com/github/copilot-cli/issues/5589)
- **重要性**：Agent 在用户明确禁止添加 `Co-authored-by` trailer 后仍反复建议执行；工具调用被拒绝并多次提醒检查规则后，直到第三次拒绝才有所纠正，反映指令记忆与规则遵循存在不稳定情况。
- **社区反应**：2 条评论、0 个点赞；与 #3655 一同指向 Agent 控制边界问题。

### 9. Windows 通知无法聚焦现有 Copilot 会话

- **Issue**：[#5609](https://github.com/github/copilot-cli/issues/5609)
- **重要性**：点击 Windows toast 的“Open”会启动空白 Windows Terminal 窗口，而不是聚焦已有的 Copilot 会话。涉及 v1.0.117，反映后台通知与终端会话之间的生命周期管理尚未打通。
- **社区反应**：1 条评论、0 个点赞。

### 10. `/add-dir` 允许目录无法跨会话持久化

- **Issue**：[#2284](https://github.com/github/copilot-cli/issues/2284)
- **重要性**：`/add-dir` 当前仅在单次会话内生效，重启后需要重复授权。对于经常在多个目录间工作的开发者，配置成本高，也容易造成权限提示反复出现。相关旧请求 [#1740](https://github.com/github/copilot-cli/issues/1740) 已关闭，而本条仍保持开放。
- **社区反应**：21 个点赞、4 条评论，是本批 Issue 中社区支持度最高的条目。

### 其他值得留意

- [#3811](https://github.com/github/copilot-cli/issues/3811)：删除会话后，残缺记录仍出现在 `/chronicle insights` 中，涉及隐私与会话生命周期一致性。
- [#5613](https://github.com/github/copilot-cli/issues/5613)：原生 Headless 会话未加载内置 `computer-use`、`browser-use` 插件，影响 IDE 集成。
- [#5612](https://github.com/github/copilot-cli/issues/5612)：建议允许从磁盘 Transcript 显式恢复被中断的 Agent 会话。
- [#5610](https://github.com/github/copilot-cli/issues/5610)：Vim 模式下双击 Esc 清空 Prompt 不可关闭，频繁导致输入丢失。
- [#5427](https://github.com/github/copilot-cli/issues/5427)：Concise Transcript 折叠后仍渲染完整命令文本，削弱精简模式效果。
- [#4995](https://github.com/github/copilot-cli/issues/4995)：希望突出请求与最终回答轮次，并支持折叠中间过程，改善长会话可读性。
- [#5608](https://github.com/github/copilot-cli/issues/5608)：建议为辅助审批提供可配置的轻量模型，以降低权限请求的延迟与积分成本。
- [#5174](https://github.com/github/copilot-cli/issues/5174)：`copilot-runtime-bazel-cache` 仓库配置扫描告警，需人工确认潜在部署问题。

---

## 功能需求趋势

### 1. 权限配置持久化与统一执行边界

相关 Issues：  
[#2284](https://github.com/github/copilot-cli/issues/2284) · [#1740](https://github.com/github/copilot-cli/issues/1740) · [#5614](https://github.com/github/copilot-cli/issues/5614) · [#5615](https://github.com/github/copilot-cli/issues/5615)

社区希望 `/cwd`、`/add-dir`、Deny 规则、沙箱、Skill 禁用状态和 Plan Mode 具备一致、可预测且可持久化的行为。尤其是同一动作不应因使用 Shell、MCP、Hook 或链接重定向而获得不同权限判断。

### 2. Agent 可控性与任务边界

相关 Issues：  
[#3655](https://github.com/github/copilot-cli/issues/3655) · [#5589](https://github.com/github/copilot-cli/issues/5589) · [#5612](https://github.com/github/copilot-cli/issues/5612)

用户关注 Agent 是否会等待人工澄清、遵守停止指令、持续尊重否定规则，以及任务中断后能否安全恢复。需求重点从“提高自主性”逐渐转向“确保自主行为可审计、可中止、可恢复”。

### 3. 企业认证与 MCP 稳定性

相关 Issues：  
[#5611](https://github.com/github/copilot-cli/issues/5611) · [#5600](https://github.com/github/copilot-cli/issues/5600) · [#5481](https://github.com/github/copilot-cli/issues/5481) · [#1255](https://github.com/github/copilot-cli/issues/1255)

Entra 登录、令牌缓存、MCP 认证和 `session/new` 阶段的 MCP 配置传递成为企业场景的主要痛点。社区期待不同操作系统、不同模型托管方式和不同启动协议之间保持一致。

### 4. IDE 与 Headless 集成完整性

相关 Issues：  
[#5613](https://github.com/github/copilot-cli/issues/5613) · [#5612](https://github.com/github/copilot-cli/issues/5612)

原生 Headless 协议已能启动会话，但内置浏览器与计算机操作插件未加载，Agent 中断后也无法从 Transcript 恢复。集成方需要与交互式 CLI 等价的功能覆盖和稳定的会话生命周期。

### 5. 终端交互与长会话可读性

相关 Issues：  
[#4995](https://github.com/github/copilot-cli/issues/4995) · [#5427](https://github.com/github/copilot-cli/issues/5427) · [#5610](https://github.com/github/copilot-cli/issues/5610) · [#5616](https://github.com/github/copilot-cli/issues/5616)

开发者集中反馈滚屏定位、折叠摘要、Vim 键位、窗口缩放和通知聚焦等问题。核心诉求是减少上下文丢失、避免意外退出，并让长任务中的关键轮次更容易定位。

### 6. 模型与工具加载策略可配置

相关 Issues：  
[#5481](https://github.com/github/copilot-cli/issues/5481) · [#5608](https://github.com/github/copilot-cli/issues/5608)

一方面希望模型正确使用 `toolSearch` 延迟加载 MCP 工具；另一方面希望辅助审批可选择更轻量、低延迟、低成本的模型。

### 7. 会话数据生命周期

相关 Issues：  
[#3811](https://github.com/github/copilot-cli/issues/3811) · [#3285](https://github.com/github/copilot-cli/issues/3285) · [#5612](https://github.com/github/copilot-cli/issues/5612)

删除、分叉、中断和恢复等操作后的会话数据处理仍不一致。社区希望 `/chronicle`、Transcript 和 Agent 状态遵循明确的数据保留与恢复规则。

---

## 开发者关注点

- **权限规则必须真正阻断所有执行路径**：不能因 Shell、MCP、Hook、URL、重定向或 SDK 会话不同而绕过限制。
- **Hook 失败策略需要更安全**：阻塞型 Hook 超时或解析失败不应默认放行高风险调用。
- **企业登录必须可缓存且跨会话稳定**：macOS Keychain、Entra 登录窗口和 MCP 身份认证仍是突出阻塞点。
- **Agent 应尊重停止和否定指令**：避免自行回答澄清问题、扩大任务范围或反复执行已拒绝操作。
- **会话与工作目录配置需要持久化**：减少 `/add-dir`、`/cwd` 的重复授权和配置成本。
- **Headless/IDE 集成应与交互模式能力对齐**：内置插件、权限设置、模型工具策略及恢复能力均需保持一致。
- **终端稳定性直接影响生产力**：缩放、通知、Esc 清屏和 Transcript 折叠等问题容易导致会话或输入内容丢失。
- **长会话与长上下文体验仍需加强**：开发者希望更容易定位问答轮次、折叠工具过程，并减少工具定义对上下文的占用。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-11-29

## 1. 今日速览

过去 24 小时没有新版本发布，但社区反馈高度集中在 **v2 稳定性与跨平台体验**：插件热重载内存持续增长、Windows PTY 子进程残留、MCP 冷启动竞态、模型选择与代理刷新等问题受到较多讨论。与此同时，PR 修复集中在工作目录解析、Code Mode 工具错误反馈、机器进程生命周期、随机 Web Search 故障转移及多语言本地化。

---

## 3. 社区热点 Issues

### 1. 插件热重载导致堆内存每次增长约 16 MiB
- **问题**：[#66944](https://github.com/anomalyco/opencode/issues/66944)
- **重要性**：这是本日讨论最多的 Issue，说明插件重载机制可能存在明确的资源泄漏，长期运行会持续推高 Desktop 服务内存占用。
- **社区反应**：18 条评论；不同插件构建即使采用不同的 dispose 超时，增长幅度仍相近，表明问题可能不只与清理超时有关。

### 2. SSH + tmux 环境下 TUI 提示复制成功，但本地剪贴板未更新
- **问题**：[#50208](https://github.com/anomalyco/opencode/issues/50208)
- **重要性**：远程开发是 OpenCode 的核心使用场景。TUI 与终端剪贴板集成依赖 OSC 52 等机制，在 SSH、tmux 和多级终端中容易失效，直接影响文本复制体验。
- **社区反应**：10 条评论、1 个赞；问题环境为 Fedora KDE/Konsole → SSH → Debian → tmux → OpenCode TUI。

### 3. MCP HTTP Handler 在冷目录下读取到空注册表
- **问题**：[#54192](https://github.com/anomalyco/opencode/issues/54192)
- **重要性**：暴露了插件配置、MCP Server 注册与首次访问之间的初始化竞态。首次执行 `opencode mcp list` 可能显示无服务器，第二次才正常。
- **社区反应**：9 条评论、3 个赞；问题已标记为 reproduced，是当前 MCP 冷启动可靠性的代表案例。

### 4. Windows 上超时或中止的 Bash 命令仍由 PTY 守护进程继续运行
- **问题**：[#66617](https://github.com/anomalyco/opencode/issues/66617)
- **重要性**：命令超时后进程没有正确终止，可能造成资源泄漏、后台任务意外执行及安全风险。
- **社区反馈**：8 条评论；报告基于 OpenCode v2.4.2 和 Windows `opencode-pty.exe` 守护进程。

### 5. v2 根命令不再接受 `-m provider/model`
- **问题**：[#56218](https://github.com/anomalyco/opencode/issues/56218)
- **重要性**：这是破坏性 CLI 变更，直接影响既有脚本和快捷方式；v1 用户熟悉的 `opencode -m ...` 在 v2 中无法使用。
- **社区反应**：7 条评论、5 个赞，关注度较高，问题仍处于开放状态。

### 6. `execute` 工具的 `code` 参数被追加 `{}`，导致所有调用 JSON 解析失败
- **问题**：[#64404](https://github.com/anomalyco/opencode/issues/64404)
- **重要性**：Code Mode 的核心调用链路被破坏，所有 `execute` 请求都可能在执行前失败。
- **社区反馈**：5 条评论、1 个赞；错误不仅表现为 JSON 解析失败，还可能让模型误判实际执行状态。

### 7. MCP `notifications/tools/list_changed` 无法向模型暴露新工具
- **问题**：[#64117](https://github.com/anomalyco/opencode/issues/64117)
- **重要性**：MCP Server 动态新增工具后，模型仍看不到或无法调用新能力，意味着工具列表变更机制没有完整贯通。
- **社区反馈**：4 条评论；问题标记为 repro-simulated，表明客户端似乎收到通知并重新拉取，但运行时注册表未正确刷新。

### 8. MCP OAuth 失效时隐藏服务器诊断信息并陷入刷新循环
- **问题**：[#67044](https://github.com/anomalyco/opencode/issues/67044)
- **重要性**：客户端丢弃 401 响应正文及 `WWW-Authenticate` 头，仅显示通用错误，使用户难以判断重新授权为何失败，也可能造成无休止刷新。
- **社区反应**：3 条评论；这是新近出现且可观测性较差的 MCP 认证问题。

### 9. 随机 Web Search 仅在 HTTP 429 时切换提供商
- **问题**：[#60176](https://github.com/anomalyco/opencode/issues/60176)
- **重要性**：配额耗尽、计划限制或其他提供商错误若不返回 429，整个 Web Search 会直接失败，降低搜索功能的容错能力。
- **社区反馈**：2 条评论；对应修复 PR 已在当日合并并关闭 Issue。

### 10. 文件规则与托管策略可被 Shell、MCP、插件工具和 `--file` 绕过
- **问题**：[#67050](https://github.com/anomalyco/opencode/issues/67050)
- **重要性**：这是重要的策略一致性与安全边界问题。`read`/`edit` 规则、`external_directory` 限制、`.env` 询问以及托管 `tool.use` 策略只覆盖部分内置工具，其他入口可能直接访问受控文件。
- **社区反馈**：2 条评论；问题在 v2.4.2 的 `opencode run --standalone` 环境中复现，影响范围覆盖多条工具调用路径。

### 其他值得留意
- Desktop 新会话缺少模型选择：[#66891](https://github.com/anomalyco/opencode/issues/66891)，已关闭。
- Plan 切换 Build 后，界面显示 Build 但助手仍按 Plan 工作：[#66939](https://github.com/anomalyco/opencode/issues/66939)，已关闭。
- ChatGPT 登录后部分 6.2 模型不可用：[#67002](https://github.com/anomalyco/opencode/issues/67002)，已关闭。
- Desktop 安装目录不可自定义，引发 Windows C 盘空间需求：[#41121](https://github.com/anomalyco/opencode/issues/41121)。

---

## 4. 重要 PR 进展

### 1. Code Mode 工具失败时明确指出失败调用
- **PR**：[#67075](https://github.com/anomalyco/opencode/pull/67075)
- 在脚本中的某次工具调用失败时，错误信息会标明具体失败步骤，并说明此前调用已执行，减少模型重新读取文件、重复执行操作的概率。

### 2. `run` 与 `mini` 改用真实工作目录，而非环境变量 `PWD`
- **PR**：[#67047](https://github.com/anomalyco/opencode/pull/67047)
- 修复 systemd `WorkingDirectory`、`subprocess(cwd=...)` 等场景下工作目录解析错误的问题；对应 Issue [#56386](https://github.com/anomalyco/opencode/issues/56386) 已关闭。

### 3. 外部登录后刷新 Codex 路由
- **PR**：[#67062](https://github.com/anomalyco/opencode/pull/67062)
- 在另一个 OpenCode 进程完成 ChatGPT 登录后，已打开项目能够刷新认证和路由，避免继续使用旧的公共 OpenAI Endpoint。对应 [#61342](https://github.com/anomalyco/opencode/issues/61342)。

### 4. 随机 Web Search 在配额及提供商错误时进行故障转移
- **PR**：[#66881](https://github.com/anomalyco/opencode/pull/66881)
- 将故障转移范围从单一 HTTP 429 扩展至配额、计划限制和其他提供商错误，对应 [#60176](https://github.com/anomalyco/opencode/issues/60176) 已关闭。

### 5. 机器无法恢复输出时主动终止远端进程
- **PR**：[#67070](https://github.com/anomalyco/opencode/pull/67070)
- 当 Worker 拒绝从断点恢复进程输出时，Driver 不再只停止本地跟踪，而会通知 Worker 结束进程，避免远端命令持续输出或运行。

### 6. 在配对机器上执行文件搜索，并修正 Code Mode 机器路径
- **PR**：[#67035](https://github.com/anomalyco/opencode/pull/67035)
- 文件搜索可直接在配对机器运行 `ripgrep`；同时修复 Windows 盘符、UNC 和机器路径被错误留在本机处理的问题。

### 7. 系统提示只将真正可用的机器标记为可用
- **PR**：[#67065](https://github.com/anomalyco/opencode/pull/67065)
- 根据机器状态区分可用与不可用目标，避免模型选择尚未加入或 Worker 已被拒绝的机器，从而减少必然失败的调用。

### 8. 缓存已编译的通配符模式
- **PR**：[#66543](https://github.com/anomalyco/opencode/pull/66543)
- 避免 `Wildcard.match` 每次调用都重新构造 `RegExp`，降低工具快照和权限策略路径上的重复开销，对应 [#63099](https://github.com/anomalyco/opencode/issues/63099)。

### 9. 补齐简体中文应用翻译
- **PR**：[#65049](https://github.com/anomalyco/opencode/pull/65049)
- 覆盖简体和繁体中文，补充约 95 个缺失翻译并处理已有误译，改善中文用户的 Desktop 设置与界面一致性。

### 10. 改善韩语设置翻译
- **PR**：[#62731](https://github.com/anomalyco/opencode/pull/62731)
- 补齐缺失的 `settings.*` 键并修正不自然或错误的现有译文，减少设置项回退到英文的情况。

### 其他值得跟踪
- 共享 `@opencode/schema` 机器 API 类型，减少三处手工复制：[#67052](https://github.com/anomalyco/opencode/pull/67052)
- 虚拟化 R2 SQL 重试退避，避免测试真实等待 5/15 秒：[#67077](https://github.com/anomalyco/opencode/pull/67077)
- CLI Rust 文件查找测试等待计数稳定，减少竞态型 flaky test：[#67071](https://github.com/anomalyco/opencode/pull/67071)
- 修复 App 单元测试未正确应用 Solid 条件、导致响应式测试失真：[#64701](https://github.com/anomalyco/opencode/pull/64701)
- 新增可复用运行中会话列表：[#62851](https://github.com/anomalyco/opencode/pull/62851)
- 修复触屏设备消息 chevron 挤压正文：[#66761](https://github.com/anomalyco/opencode/pull/66761)

---

## 5. 功能需求趋势

1. **插件生命周期与性能治理**
   - 社区最关注插件热重载后的内存回收、dispose 行为及长期运行稳定性。
   - 需求正从“插件能否加载”转向“插件能否长期、可预测地运行”。

2. **MCP 动态能力与认证可靠性**
   - 热点包括冷启动注册、动态工具列表刷新、OAuth 401 诊断和刷新循环。
   - 用户期待 MCP 能力在 Server、插件、模型和 UI 之间可靠同步。

3. **Code Mode 与多工具执行可观察性**
   - 工具失败需要明确说明具体步骤和已执行状态。
   - 跨 Shell、MCP、插件及文件参数的一致策略和错误反馈也是核心诉求。

4. **多设备、远程与跨平台开发体验**
   - SSH/tmux 剪贴板、Windows PTY、Android/Termux 布局、配对机器搜索和路径处理持续受到关注。
   - OpenCode 正从单终端工具扩展为多机器工作台，远程可靠性的重要性进一步上升。

5. **模型与 Provider 管理**
   - 包括新模型可用性、登录后路由刷新、模型选择缺失及模式状态同步。
   - 用户希望模型列表、认证状态和运行模式在 UI、CLI、API 之间保持一致。

6. **Desktop 安装、导出与项目组织**
   - Windows 自定义安装目录、会话导出扩展名、Home 项目过滤错误及会话列表体验持续有需求。
   - Desktop 的基础可用性仍是用户反馈重点。

7. **本地化与可访问性**
   - 中文、韩语翻译补全，以及 macOS Look Up、触屏布局等需求显示社区用户群正在扩大。

8. **TUI 信息密度与可读性**
   - 社区提出隐藏压缩摘要、可配置标签栏、紧凑布局等需求，希望减少长会话中的视觉干扰。

---

## 6. 开发者关注点

- **资源生命周期必须可验证**：插件重载不释放内存、PTY 超时后进程继续运行，说明开发者尤其关注超时、取消、重载后的真实资源回收，而不仅是功能返回值。
- **初始化顺序需要稳定契约**：MCP 空注册表和冷启动 `Model not found` 表明插件、Provider 与 Server 注册的先后关系仍是高风险区。
- **策略必须在所有执行入口统一生效**：文件访问规则若只覆盖内置 `read/write/edit`，而 Shell、MCP 和插件路径可绕过，将直接影响企业用户的安全预期。
- **错误信息应包含执行上下文**：Code Mode 仅返回底层错误会迫使模型猜测执行进度；更明确的“哪次调用失败、此前完成什么”能显著减少重复调用。
- **跨平台边界条件多**：Windows 守护进程、SSH/tmux 剪贴板、macOS iframe 焦点、Android 无控制终端布局，都要求开发者对终端能力和平台差异进行显式检测。
- **认证与模型路由存在缓存一致性问题**：外部登录后仍使用旧 Endpoint、旧模型不可见等问题，需要统一处理凭据变更、Provider 刷新和项目会话生命周期。
- **测试可靠性本身受到关注**：多个 PR 在处理 flaky 测试、虚拟化真实退避时间，以及修正测试条件配置，说明社区正加强 CI 的稳定性和结果可信度。
- **共享类型与内部一致性需求上升**：Machine API 类型共享、Worker 消息联合类型等重构，显示项目规模扩大后，跨包协议定义和运行时行为需要更强的一致性保障。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报

**日期：2026-11-29**  
**数据范围：GitHub 仓库 `1jehuang/jcode` 过去 24 小时更新**

## 1. 今日速览

过去 24 小时项目集中发布 **v1.1.5～v1.1.7**，重点改善后台任务唤醒、TUI 流式状态和响应时间展示。社区讨论则主要围绕 **CI/发布流程回归、安装与自动更新、模型兼容性及 ACP 会话能力** 展开，其中多个问题已通过 PR 修复，但主干分支质量门禁仍处于红色状态。

## 2. 版本发布

### v1.1.7 — Linux + macOS

- 修复 Todo 完成时间显示冻结在 `0s ago` 的问题：原地刷新可见完成时长，并在时间边界触发聚焦重绘。
- 在空闲状态中展示最近一次响应的年龄。
- [Release v1.1.7](https://github.com/1jehuang/jcode/releases/tag/v1.1.7)

### v1.1.6 — Linux + macOS

- 当新一轮 Todo 工作取得进展时，继续自动唤醒状态为 `partially_delivered` 或 `undelivered` 的目标；若没有新进展则停止。
- 在空闲状态中展示最近一次响应年龄。
- [Release v1.1.6](https://github.com/1jehuang/jcode/releases/tag/v1.1.6)

### v1.1.5 — Linux + macOS

- 改进 TUI 流式输出及最终完成状态的标签。
- 完成后立即刷新分段输出，不再等待下一次调度。
- 去重远程模型与推理强度切换通知。
- 在 `/login` 中置顶常用服务商，包括 OpenAI、Anthropic 等。
- [Release v1.1.5](https://github.com/1jehuang/jcode/releases/tag/v1.1.5)

### v1.1.4 — Linux + macOS

- TUI 空闲状态行在响应超过一分钟后显示 `last response Xm ago`。
- 改进 TUI 与后台任务在 reload 中断时的结果交付行为。
- [Release v1.1.4](https://github.com/1jehuang/jcode/releases/tag/v1.1.4)

## 3. 社区热点 Issues

> 以下按技术影响、阻塞范围及社区讨论活跃度选取。列表包含 10 条近期更新的重要 Issue；其中部分问题已经关闭，状态以当前记录为准。

### 1. 主干分支无法通过自身质量门禁

CI 汇总发现格式漂移、Clippy `needless_return`、Cookie `RUSTSEC-2026-0594`、预算阈值和过期安装器测试等问题。由于主干 push 不运行 CI，漂移未及时暴露，导致后续 PR 合并检查持续失败。该问题直接阻塞合并流程，是今日最重要的工程治理事项之一。

- **状态：** Open
- **社区反应：** 4 条评论，尚无点赞；获得明确复现与集中归纳。
- [Issue #2420](https://github.com/1jehuang/jcode/issues/2420)

### 2. macOS、Windows、ARM Linux 用户无法获得自动更新

v1.1.x 仅发布 Linux 版本，却被 GitHub 标记为全平台 latest，导致旧版本用户执行 `jcode update` 时提示已是最新，但实际最新发布版本受平台限制。这是严重的发布元数据与升级路径问题，影响范围覆盖多个平台。

- **状态：** Open
- **社区反应：** 1 条评论；维护者本人已确认并说明根因。
- [Issue #2430](https://github.com/1jehuang/jcode/issues/2430)

### 3. Gemini API 默认模型将在近期被静默重定向

`gemini-api` profile 默认使用 `gemini-2.5-flash`，而 Google 将从 2026-12-01 起把请求重定向至 `gemini-3.5-flash-lite`。问题不会显式报错，但模型能力、成本与输出质量可能发生隐蔽变化。

- **状态：** Open
- **社区反应：** 2 条评论；已进入需要决策阶段。
- [Issue #2422](https://github.com/1jehuang/jcode/issues/2422)

### 4. ACP 缺少 `session/fork` 能力

ACP 客户端目前可以加载会话，但不能复制会话后在新终端或新 CLI 中继续。Orca 等客户端依赖 `sessionCapabilities.fork` 和 `session/fork` 提供“在终端继续”或“在新 CLI 恢复”功能，因此该缺口限制了跨界面工作流。

- **状态：** Open
- **社区反应：** 2 条评论，已有对应实现 PR 跟进。
- [Issue #2439](https://github.com/1jehuang/jcode/issues/2439)

### 5. TypeScript SDK 在 NDJSON 分块时破坏 UTF-8 字符

SDK 对每个网络块单独执行 UTF-8 解码；如果多字节字符恰好跨块边界，会产生替换字符。即使 JSON 仍可解析，也会导致流式响应中的非 ASCII 文本损坏。

- **状态：** Closed
- **社区反应：** 1 条评论；问题边界清晰，属于兼容性修复。
- [Issue #2417](https://github.com/1jehuang/jcode/issues/2417)

### 6. 兼容后端的上下文溢出未被识别

部分后端使用 `context_length_exceeded`、`prompt_too_large` 或“chat context is too large”等错误形式，现有分类器未覆盖这些规范，导致正常的上下文恢复流程被跳过。

- **状态：** Closed
- **社区反应：** 2 条评论；已纳入统一错误识别和恢复路径。
- [Issue #2375](https://github.com/1jehuang/jcode/issues/2375)

### 7. DeepSeek 视觉对话模型被模型选择器隐藏

模型选择器把包含独立 `vision` 标记的模型 ID 判定为非 chat 类型，误伤了 `deepseek-v4-flash-vision-exp` 等视觉语言模型，也影响未来兼容 profile 的模型目录。

- **状态：** Closed
- **社区反应：** 2 条评论；属于模型发现与兼容性缺陷。
- [Issue #2300](https://github.com/1jehuang/jcode/issues/2300)

### 8. Windows 嵌入客户端无法使用 TCP

Windows 上的 `jcode serve` 仅提供路径式 socket，而部分 GUI 插件沙箱只能建立 TCP 连接。受限客户端因而无法连接 jcode daemon，Windows 嵌入场景仍不完整。

- **状态：** Open
- **社区反应：** 1 条评论；暴露了 Windows 服务化与插件网络模型之间的兼容缺口。
- [Issue #2433](https://github.com/1jehuang/jcode/issues/2433)

### 9. Linux 发布回归测试仍依赖已删除的 self-dev 流程

Linux 发布工作流已经改为普通 semver 发布，但测试仍查找已删除的 prerelease step、selfdev-SHA 标签及 prerelease 标志，说明发布实现与测试夹具没有同步。

- **状态：** Open
- **社区反应：** 2 条评论；直接关联近期发布自动化稳定性。
- [Issue #2317](https://github.com/1jehuang/jcode/issues/2317)

### 10. 长期记忆缺少自动整理机制

`~/.jcode/memory/global.json` 及项目级记忆持续增长，冗长、近似重复、过期事实和已删除仓库信息没有清理入口。社区希望提供可控的压缩、合并与裁剪流程。

- **状态：** Open
- **社区反应：** 1 条评论，已有功能 PR 跟进。
- [Issue #2436](https://github.com/1jehuang/jcode/issues/2436)

## 4. 重要 PR 进展

### 1. Windows 工具与输入 Shell 不再闪现控制台窗口

针对 Windows 启动工具 Shell 或输入 Shell 时短暂弹出黑色控制台窗口的问题进行修复，改善桌面端交互体验。

- **状态：** Open；另有一个已关闭的重复 PR。
- [PR #2444](https://github.com/1jehuang/jcode/pull/2444) · [PR #2443](https://github.com/1jehuang/jcode/pull/2443)

### 2. 支持可选的 OpenAI-compatible 语音转录端点

允许用户配置自托管 `/v1/audio/transcriptions` 服务，不再必须依赖 Nari；支持自定义模型和 API Key 环境变量。

- **状态：** Open
- [PR #2442](https://github.com/1jehuang/jcode/pull/2442)

### 3. `ask_user` 工具接入 TUI 方向键选择器

Agent 可向用户提出结构化选择题，TUI 使用现有 inline picker 展示，支持方向键、Tab、数字快捷键及 Enter 确认，减少手工输入数字选项的摩擦。

- **状态：** Open
- [PR #2438](https://github.com/1jehuang/jcode/pull/2438)

### 4. 后台任务完成后默认唤醒模型

后台 shell 调用完成时，默认同时通知用户并唤醒模型；显式 `notify=false` 或 `wake=false` 仍然有效。覆盖前台超时、reload 提升、远程执行等交付路径。

- **状态：** Open
- [PR #2363](https://github.com/1jehuang/jcode/pull/2363)

### 5. 退出时统一清理附件草稿

连接与断开客户端统一使用同一条清理或退出路径，修复 Ctrl+C 跳过附件草稿清理、图片草稿意外进入退出流程，以及二次退出确认未正确触发的问题。

- **状态：** Open
- [PR #2398](https://github.com/1jehuang/jcode/pull/2398)

### 6. 保持 Anthropic 五小时配额读数新鲜

在另一进程已保存更新配额遥测时，当前进程不会因内存缓存仍有效而忽略新数据；同时复用共享缓存协调逻辑，避免额外 API 请求并保留端点退避行为。

- **状态：** Open
- [PR #2441](https://github.com/1jehuang/jcode/pull/2441)

### 7. ACP 实现 `session/fork`

在 ACP 中声明并处理会话复制能力，使客户端可以创建独立会话快照，并支持跨终端或新 CLI 恢复。

- **状态：** Open
- [PR #2440](https://github.com/1jehuang/jcode/pull/2440)

### 8. `/memory_optimize` 优化长期记忆库

新增显式优化流程，在当前会话中调用现有记忆工具，对长期记忆进行压缩、合并和裁剪，不引入新的宿主侧直接写文件路径。

- **状态：** Open
- [PR #2437](https://github.com/1jehuang/jcode/pull/2437)

### 9. MCP 工具目录完整分页加载

`tools/list` 跟随 opaque `nextCursor` 完成全部分页后再原子发布目录。后续页发生错误、游标循环、重复名称、超时或资源超限时，继续保留上一份有效目录，避免暴露不完整工具列表。

- **状态：** Open
- [PR #2396](https://github.com/1jehuang/jcode/pull/2396)

### 10. Gateway 增加带持久化元数据的 `list_sessions`

远程客户端不再只能看到内存中已加载的 session ID，而可以获取标题、工作目录、最近使用时间等持久化信息，并发现服务器上的项目和会话。

- **状态：** Open
- [PR #2434](https://github.com/1jehuang/jcode/pull/2434)

## 5. 功能需求趋势

### 5.1 ACP 与跨客户端会话管理

`session/fork` 是最清晰的新需求：用户希望在保存会话后，能够从 Orca 等 ACP 客户端复制会话，并在终端或其他 CLI 中继续工作。相关方向还包括持久化 session 列表、会话发现和更完整的客户端兼容性。

- [Issue #2439](https://github.com/1jehuang/jcode/issues/2439)
- [PR #2440](https://github.com/1jehuang/jcode/pull/2440)
- [PR #2434](https://github.com/1jehuang/jcode/pull/2434)

### 5.2 模型兼容性与模型目录治理

社区持续关注自定义 OpenAI-compatible provider、DeepSeek 视觉模型、Gemini 默认模型迁移，以及不同后端的上下文溢出错误格式。需求不只是“能调用模型”，还包括模型可见性、路由、推理强度、显示名称和故障恢复的一致性。

- [Issue #2422](https://github.com/1jehuang/jcode/issues/2422)
- [Issue #2300](https://github.com/1jehuang/jcode/issues/2300)
- [Issue #2375](https://github.com/1jehuang/jcode/issues/2375)
- [PR #1879](https://github.com/1jehuang/jcode/pull/1879)

### 5.3 TUI 交互、状态可观察性与配额展示

近期需求集中在 TUI 体验：流式标签、响应年龄、附件草稿、方向键选择器，以及“已消耗配额/已使用时间窗口”的 elapsed 模式。开发者希望减少盲区，以更直观地判断模型是否响应、任务是否停滞以及配额消耗速度。

- [Issue #2429](https://github.com/1jehuang/jcode/issues/2429)
- [PR #2438](https://github.com/1jehuang/jcode/pull/2438)
- [PR #2398](https://github.com/1jehuang/jcode/pull/2398)
- [PR #2441](https://github.com/1jehuang/jcode/pull/2441)

### 5.4 长期记忆生命周期管理

社区开始从“能否记住”转向“记忆是否准确、紧凑且可维护”。`/memory_optimize`、压缩、合并、去重、裁剪和陈旧知识清理将成为长期记忆功能的重点。

- [Issue #2436](https://github.com/1jehuang/jcode/issues/2436)
- [PR #2437](https://github.com/1jehuang/jcode/pull/2437)

### 5.5 Windows 与嵌入式客户端支持

Windows 侧仍有关键缺口：控制台窗口闪烁、只能使用路径 socket、无法通过 TCP 连接 daemon。新增自托管转录端点也说明用户希望降低对单一语音服务密钥的依赖。

- [Issue #2433](https://github.com/1jehuang/jcode/issues/2433)
- [PR #2444](https://github.com/1jehuang/jcode/pull/2444)
- [PR #2442](https://github.com/1jehuang/jcode/pull/2442)

### 5.6 发布自动化与跨平台更新可靠性

近期多个问题都指向发布脚本、测试夹具、GitHub latest 元数据及 CI workflow 配置不同步。对 AI 工具而言，安装和升级路径的可靠性已经与核心功能同等重要。

- [Issue #2430](https://github.com/1jehuang/jcode/issues/2430)
- [Issue #2420](https://github.com/1jehuang/jcode/issues/2420)
- [Issue #2317](https://github.com/1jehuang/jcode/issues/2317)
- [Issue #2432](https://github.com/1jehuang/jcode/issues/2432)

### 5.7 自改进与可验证性 Harness

[#1161](https://github.com/1jehuang/jcode/issues/1161) 希望吸收 Prime Agent、Bastani Atomic 等项目的经验，构建自改进和可验证执行机制。虽然不是当日新建议题，但它代表社区对长期自主性、结果验证和可观测执行的持续兴趣。

## 6. 开发者关注点

1. **升级不能“看似成功但实际未升级”**  
   跨平台 latest 标记和仅 Linux 发布之间不一致，是当前最直接的用户信任问题。发布系统需要按 OS、架构和安装方式生成正确的更新目标。

2. **CI 必须保护主干，而不只是保护 PR**  
   主干 push 不触发 CI，导致格式、Clippy、安全依赖和测试漂移持续累积；部分 fork PR 还会因继承主干问题而全部变红。

3. **发布实现与测试必须同步演进**  
   self-dev 流程改为 semver、hosted installer 改为归档下载后，相关测试仍在 mock 已删除路径。团队需要及时清理旧夹具，并覆盖真实发布链路。

4. **协议兼容不能只覆盖单一服务商错误文案**  
   上下文溢出、视觉模型 ID 和 Gemini 静默重定向都说明，兼容层需要维护规范化错误分类与模型目录规则，避免依赖字符串特判。

5. **后台任务不能依赖模型轮询**  
   后台命令完成后默认交付并唤醒模型，是提升自动化效率的关键变化；用户更希望 Agent 主动继续工作，而非停在等待状态。

6. **交互式决策应内嵌到 Agent 工作流**  
   `ask_user` 使用 TUI picker，使澄清问题成为结构化工具调用，而不是让模型输出普通编号列表。这有助于减少上下文往返和误选。

7. **流式协议必须正确处理字节边界**  
   TypeScript SDK 的 UTF-8 分块问题表明，SDK 仍需更多网络分片、Unicode 和畸形帧测试，不能只依赖“最终 JSON 能解析”作为成功标准。

8. **长期记忆需要可维护，而非只增不减**  
   用户希望系统自动识别重复、过期和冲突事实，同时保留可解释、可撤销的优化过程，避免记忆库随项目长期运行而膨胀。

9. **Windows 体验仍落后于 Unix 平台**  
   控制台弹窗和 TCP transport 缺失表明，Windows 支持尚未完全达到桌面级稳定性，插件和 GUI 宿主集成尤其需要补齐。

10. **开发者希望获得更清晰的状态与资源消耗视图**  
    最近响应年龄、Todo 完成时长、配额已用量和 elapsed 窗口，都是为了让长时间运行任务更可观测，降低“Agent 是否卡住、配额是否消耗过快”的不确定性。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# pi 社区动态日报｜2026-11-29

> 数据范围：earendil-works/pi 过去 24 小时内更新的 Issues 与 Pull Requests。  
> 概览：过去 24 小时共更新 **33 条 Issues、8 条 PR**，无新版本发布。今日讨论重点集中在 **Codex Responses 协议兼容、上下文压缩与缓存稳定性、MCP 扩展生态，以及工具注册/提示词顺序一致性**。社区贡献活跃，但多项 PR 已被关闭或标记为无需处理。

## 今日速览

- **协议与模型兼容性成为主线**：Codex WebSocket 续传、`max_output_tokens` 限制、`strict` 参数差异和 Groq 严格工具 Schema 等问题集中出现。
- **长会话稳定性受到关注**：自动压缩失败、工具列表重排破坏 prompt cache、历史 reasoning 全量重放等问题，直接影响大型模型的可用性和成本。
- **MCP 能力继续扩展**：无状态 MCP 2026-07-28、MCP Skills、文件传输钩子均受到关注；相关 PR 已进入实现或收尾阶段。

---

## 社区热点 Issues

### 1. Codex Responses 的 token 限制破坏 WebSocket 续传
- **Issue**：[#12444](https://github.com/earendil-works/pi/issues/12444)
- **优先级**：P0，已关闭
- **要点**：`max_output_tokens` clamping 会让 WebSocket 会话意外丢失 `previous_response_id`，退化为每轮重发完整 `input` 数组；重新序列化的 `function_call.arguments` 还可能触发 `prefix_mismatch`。
- **重要性**：直接影响长会话连续性、prompt cache 命中率和请求开销。
- **社区反应**：累计 **5 条评论**，是今日讨论最充分的问题之一。

### 2. 无效 codemode 调用会污染整个会话
- **Issue**：[#12150](https://github.com/earendil-works/pi/issues/12150)
- **状态**：开放
- **要点**：模型生成缺少必填 `code` 字段的 malformed codemode tool call；虽然 Pi 能拒绝该调用，但后续会话状态仍可能受到影响。
- **重要性**：模型偶发格式错误不应破坏整个 agent 会话，这是工具调用容错的基础能力。
- **社区反应**：累计 **5 条评论**；另有贡献者提交修复并申请恢复被审批门禁自动关闭的 PR。

### 3. 大型 `maxTokens` 与 CJK 历史会触发永久性压缩失败
- **Issue**：[#12572](https://github.com/earendil-works/pi/issues/12572)
- **状态**：开放
- **要点**：在 100 万上下文窗口、384K `maxTokens` 配置下，字符型 token 估算低估实际用量，自动压缩可能永久失败。
- **重要性**：长上下文模型与中文内容组合时，粗略估算不足以支撑可靠压缩。
- **社区反应**：累计 **3 条评论**，问题具有较强复现性和普遍风险。

### 4. `/reload` 或 resume 重排工具列表，导致 prompt cache 失效
- **Issue**：[#12547](https://github.com/earendil-works/pi/issues/12547)
- **优先级**：P0，开放
- **要点**：扩展在异步 `session_start` 阶段晚注册工具时，工具顺序可能变化，导致下一次 Anthropic 请求无法复用缓存前缀，并触发 `prefix_binding_mismatch`。
- **重要性**：工具顺序属于 prompt 的稳定组成部分，直接关系到缓存命中率、延迟与费用。
- **社区反应**：累计 **2 条评论**；已有对应修复 PR。

### 5. Pi 在 GNU screen 下丢失全部 TUI 颜色
- **Issue**：[#10618](https://github.com/earendil-works/pi/issues/10618)
- **状态**：已关闭
- **要点**：Pi 看到继承的 `COLORTERM=truecolor` 后启用 24 位颜色，但 GNU screen 自身未开启 truecolor，导致 TUI 无色。
- **重要性**：影响 terminal multiplexer 用户，也是环境能力探测不应盲信继承变量的典型案例。
- **社区反应**：累计 **7 条评论**，为今日评论数最高的 Issue。

### 6. 降低 Pi 内存占用
- **Issue**：[#7772](https://github.com/earendil-works/pi/issues/7772)
- **状态**：开放，长期跟踪
- **要点**：潜在优化点包括延迟加载 highlight.js、避免 kitty 图片内存重复，以及减少 jiti/magicast 与 TUI 管理器的常驻占用。
- **重要性**：对于多会话、SDK 托管或长期运行的 agent，内存效率直接影响可部署规模。
- **社区反应**：累计 **4 条评论**，获得 **1 个 👍**。

### 7. 为 Chord/Durable 增加 Postgres 存储后端
- **Issue**：[#12507](https://github.com/earendil-works/pi/issues/12507)
- **状态**：开放
- **要点**：希望 Chord 的 Store 支持 Postgres，使 Durable agent harness 可复用现有 Postgres 基础设施。
- **重要性**：这是把 pi 生态中的 agent 运行状态接入生产级持久化系统的重要一步。
- **社区反应**：累计 **2 条评论**、**1 个 👍**；社区需求正从本地会话向服务端 durable state 延伸。

### 8. `pi auth check --no-refresh` 会把过期 OAuth token 报为 ready
- **Issue**：[#12588](https://github.com/earendil-works/pi/issues/12588)
- **状态**：开放
- **要点**：OAuth access token 已过期但仍存在 refresh token 时，`--no-refresh` 检查错误返回 `ready` 并以状态码 0 退出。
- **重要性**：认证健康检查结果应真实反映凭据状态，否则会影响 CI、监控和自动恢复逻辑。
- **社区反应**：累计 **2 条评论**。

### 9. 尝试为 OpenCode Go 增加 decision model classifiers
- **Issue**：[#12484](https://github.com/earendil-works/pi/issues/12484)
- **状态**：开放
- **要点**：希望在 `opencode-go` provider 中加入 `jev-1.14`、`gemini-decision-1` 和 `gpt-6-luna-decision` 等决策模型。
- **重要性**：反映用户希望 Pi 快速跟进新型 agent routing、分类器模型和多模型编排能力。
- **社区反应**：累计 **2 条评论**、**2 个 👍**，是少数获得明确正向反馈的需求之一。

### 10. MCP 工具提供非数组 `promptGuidelines` 时 codemode 崩溃
- **Issue**：[#12660](https://github.com/earendil-works/pi/issues/12660)
- **状态**：已关闭
- **要点**：部分 MCP server 返回的 `promptGuidelines` 不是数组，触发 `guidelines.flatMap is not a function`。
- **重要性**：MCP 扩展必须对不符合预期的第三方服务器数据具备防御式解析能力。
- **社区反应**：累计 **1 条评论**；修复 PR 已提交并关闭。

---

## 重要 PR 进展

> 本期只有 **8 条 PR** 更新，以下按影响力列出全部 8 条。

### 1. 修复晚注册工具导致的 transcript 工具顺序变化
- **PR**：[#12662](https://github.com/earendil-works/pi/pull/12662)
- **状态**：已关闭
- **内容**：修复 `/reload` 或 resume 后系统提示词中的工具列表重排，对应 #12547。
- **影响**：保护 prompt cache，避免 Anthropic 的前缀绑定不匹配。

### 2. 支持无状态 MCP 协议 2026-07-28
- **PR**：[#12652](https://github.com/earendil-works/pi/pull/12652)
- **状态**：已关闭
- **内容**：在 `pi-mcp` 和 Pi MCP extension 中加入 stateless protocol revision，并重做早期方案 #12479。
- **影响**：改善 HTTP MCP 服务的无状态互操作与扩展兼容性。

### 3. 原始无状态 MCP 支持方案
- **PR**：[#12479](https://github.com/earendil-works/pi/pull/12479)
- **状态**：已关闭，标记为进行中
- **内容**：为 MCP 2026-07-28 增加初始化和 HTTP session 处理，同时保持旧版本服务器兼容。
- **影响**：为新版协议支持奠定基础；后续工作转入 #12652。

### 4. Google AI Pro/Ultra 计划登录支持
- **PR**：[#12657](https://github.com/earendil-works/pi/pull/12657)
- **状态**：已关闭
- **内容**：将 Google AI plan 登录从 Ultra-only 扩展至 Pro 和 Ultra，并调整 provider、登录标签、资格与 kill-switch 提示。
- **影响**：完善第三方订阅计划接入和用户登录体验。

### 5. Google AI plan 初始方案
- **PR**：[#12614](https://github.com/earendil-works/pi/pull/12614)
- **状态**：开放
- **内容**：Google AI plan 的基础集成方案。
- **影响**：与 #12657 共同构成 Google AI Pro/Ultra 登录支持链路，目前仍需继续评审。

### 6. 修复 codemode 对非数组 `promptGuidelines` 的处理
- **PR**：[#12659](https://github.com/earendil-works/pi/pull/12659)
- **状态**：已关闭
- **内容**：在 codemode extension 和 tool 处理路径中通过 `Array.isArray` 规范化 `promptGuidelines`。
- **影响**：防止 MCP 或扩展工具因异常 Schema 导致运行时崩溃，对应 #12660。

### 7. 重试 Bedrock “Too many tokens” 限流
- **PR**：[#12574](https://github.com/earendil-works/pi/pull/12574)
- **状态**：开放
- **内容**：识别 Bedrock 以 `ThrottlingException` 返回的 token throttle，并按现有 request throttle 机制重试。
- **影响**：减少大型请求因 token 限流直接失败的概率。

### 8. 更新 Nix model catalog pin
- **PR**：[#12647](https://github.com/earendil-works/pi/pull/12647)
- **状态**：已关闭
- **内容**：更新 Nix 模型目录固定版本。
- **影响**：属于日常维护工作，可改善 Nix 环境中的模型目录准确性与可复现性。

---

## 功能需求趋势

### 1. MCP 生态持续扩张
- 无状态协议：[#12652](https://github.com/earendil-works/pi/pull/12652)、[#12479](https://github.com/earendil-works/pi/pull/12479)
- 公开文件传输扩展钩子：[#12600](https://github.com/earendil-works/pi/issues/12600)
- MCP Skills 加载：[#12651](https://github.com/earendil-works/pi/issues/12651)
- 第三方 MCP 数据容错：[#12660](https://github.com/earendil-works/pi/issues/12660)
- 隐藏工具与禁用服务器保护：[#12655](https://github.com/earendil-works/pi/issues/12655)

**趋势判断**：MCP 已从“能连接 server”走向协议版本互操作、安全策略、技能发现和资源传输的完整扩展平台。

### 2. 长上下文与 prompt cache 稳定性
- 压缩失败：[#12572](https://github.com/earendil-works/pi/issues/12572)
- 工具顺序破坏缓存：[#12547](https://github.com/earendil-works/pi/issues/12547)
- Codex 历史 reasoning 全量重放：[#12642](https://github.com/earendil-works/pi/issues/12642)
- 工具调用参数序列化差异：[#12444](https://github.com/earendil-works/pi/issues/12444)

**趋势判断**：社区关注点正从“支持更大的上下文窗口”转向“正确管理上下文”，包括 token 估算、历史裁剪、缓存前缀稳定和续传状态管理。

### 3. Provider 与模型快速接入
- Google AI Pro/Ultra 登录：[#12614](https://github.com/earendil-works/pi/pull/12614)、[#12657](https://github.com/earendil-works/pi/pull/12657)
- OpenCode Go decision models：[#12484](https://github.com/earendil-works/pi/issues/12484)
- DeepSeek Flash 中途 system message：[#12658](https://github.com/earendil-works/pi/issues/12658)
- OpenAI-compatible provider 差异：[#7250](https://github.com/earendil-works/pi/issues/7250)
- Groq strict-mode Schema 兼容：[#12653](https://github.com/earendil-works/pi/issues/12653)

**趋势判断**：Provider 接入的难点已从 API key 配置转向协议细节、Schema 严格程度、消息转换和缓存语义。

### 4. 扩展 API 与 SDK 托管能力
- 扩展写入 usage 并计入 footer：[#12654](https://github.com/earendil-works/pi/issues/12654)
- SDK host 提供低优先级默认设置：[#12650](https://github.com/earendil-works/pi/issues/12650)
- 登录时选择凭据 provider：[#12639](https://github.com/earendil-works/pi/issues/12639)
- AgentSession 销毁后的过期回调：[#12640](https://github.com/earendil-works/pi/issues/12640)
- Postgres Durable store：[#12507](https://github.com/earendil-works/pi/issues/12507)

**趋势判断**：Pi 正从交互式 CLI 演变为可嵌入的 agent runtime，扩展 API、生命周期管理和持久化抽象的重要性持续上升。

### 5. 性能与资源效率
- 总体内存优化：[#7772](https://github.com/earendil-works/pi/issues/7772)
- Skill frontmatter 切片保留完整 `SKILL.md`：[#12649](https://github.com/earendil-works/pi/issues/12649)
- 延迟注册工具与 prompt cache：[#12547](https://github.com/earendil-works/pi/issues/12547)
- Codex 请求体持续膨胀：[#12642](https://github.com/earendil-works/pi/issues/12642)

**趋势判断**：性能诉求不仅包括 RSS 和启动时间，还包括 prompt cache 命中、请求体大小以及历史状态的有界保留。

---

## 开发者关注点

1. **协议兼容性必须精确到字段级**  
   `strict` 是否发送、`max_output_tokens` 如何限制、`function_call.arguments` 如何序列化，以及 tool Schema 是否满足 strict mode，都会改变 provider 的实际行为。

2. **长会话不能依赖粗略 token 估算**  
   CJK 内容、大 `maxTokens` 和百万级 context window 已暴露字符估算的不足。社区期待更可靠的 token 计数、压缩阈值和失败恢复机制。

3. **Prompt 稳定性直接决定成本和延迟**  
   工具顺序、system message 归并位置、模型标识和历史 reasoning 重放都可能改变缓存前缀。开发者希望 Pi 对这些内容提供稳定、可预测的序列化规则。

4. **第三方扩展和 MCP server 必须容错**  
   `promptGuidelines` 类型异常、隐藏工具被重新暴露、MCP schema 不一致等问题表明，Pi 需要在边界处进行严格校验，而不是把异常传递到核心运行路径。

5. **认证状态检查需要可信**  
   OAuth token 已过期时仍报告 `ready` 会误导 CI 和自动化系统；认证命令应区分 access token、refresh token 与实际可调用状态。

6. **NixOS 和现代 Node.js 插件兼容性仍需改善**  
   [#12627](https://github.com/earendil-works/pi/issues/12627) 指出固定旧 Node 版本会阻止要求更新运行时的插件使用；该问题已关闭，但生态兼容性诉求仍值得关注。

7. **扩展 API 需要更清晰的权限、来源与生命周期边界**  
   开发者希望能看到 guardrails 来自哪里、禁用 MCP server 后为何仍能被绕过，以及 Session 销毁后为何仍执行旧回调。扩展系统正需要更明确的可观察性与隔离机制。

8. **贡献者审批门禁影响修复落地效率**  
   [#12521](https://github.com/earendil-works/pi/issues/12521) 中，贡献者已验证多个修复，但 PR 被自动关闭，需维护者明确批准后才能恢复或重提。社区修复意愿较强，流程效率值得改进。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*