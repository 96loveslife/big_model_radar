# AI CLI 工具社区动态日报 2026-12-03

> 生成时间: 2026-12-02 20:59 UTC | 覆盖工具: 8 个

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

# AI CLI 工具生态横向对比分析报告

**数据日期：2026-12-03**  
**数据范围：各项目过去 24 小时 GitHub 活动**  
> 注：部分项目未在日报中提供完整 Issue/PR 数量，表中以“未披露”标注；活跃度和成熟度判断同时参考发布节奏、社区反馈量及问题结构。

---

## 1. 生态全景

AI CLI 竞争正从“能否生成代码”转向“能否稳定完成长周期、可持续的工程任务”。多会话、多代理、持久化恢复、长期记忆、MCP/插件生态和权限治理成为共同主线，但各项目实现深度差异明显。与此同时，桌面端升级回归、Windows/ARM64/Wayland/WSL 等跨平台问题，以及 token 估算、后台资源回收和协议状态不一致等基础可靠性问题，已经比新增界面功能更直接影响生产可用性。

从今日数据看，**Claude Code、OpenAI Codex 和 Gemini CLI** 的社区议题量及产品迭代最突出；**jcode** 以高频 PR 推进账户、Swarm、会话恢复和浏览器安全；**OpenCode** 聚焦插件编排与轻量化；**Copilot CLI** 集中解决企业认证、BYOK、遥测和 MCP 稳定性；**pi** 则在长上下文压缩、安全依赖和多 Provider 兼容方面快速补齐。

---

## 2. 各工具活跃度对比

| 工具 | 今日 Issues | 今日 PR | Release 情况 | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 50 | 2 | **v2.1.334** | 社区需求量大，以账号认证、Desktop 回归和多会话协作为核心 |
| **OpenAI Codex** | 未披露总数；至少列出 10 个重点 Issue | 未披露总数；至少 10 个重点 PR | **rust-v0.173.0**；v0.175.0-alpha.2～alpha.10 | 高频发布，安全、Guardian、多代理与桌面端同步推进 |
| **Gemini CLI** | 未披露总数；列出 10 个热点 Issue | 未披露总数；列出 10 个重点 PR | **v0.72.0**、v0.72.1 准备中、v0.73.0-preview.2、nightly | 高频稳定分支与预览版并行，重点治理子代理可靠性 |
| **GitHub Copilot CLI** | 未披露总数；列出 10 个热点 Issue | 1 | **v1.0.119、v1.0.120-0** | 发布频繁，企业化、权限、BYOK、MCP 和遥测需求集中 |
| **Kimi Code CLI** | 0 | 0 | 无 | 过去 24 小时无可见活动 |
| **OpenCode** | 未披露总数；列出 10 个热点 Issue | 至少 10 | 无新版本 | PR 密集，插件、会话编排、轻量运行和桌面体验并进 |
| **jcode** | 16 | 50 | **v1.4.0**；v1.3.0～v1.3.2 | 本日开发吞吐最高之一，功能扩张非常激进 |
| **pi** | 未披露总数；列出 10 个热点 Issue | 至少 10 | 无新版本 | Provider 生态扩张明显，安全与长上下文问题受关注 |

### 活跃度结论

- **迭代吞吐最高：jcode**  
  50 个 PR、16 个 Issue，同时发布 v1.4.0，说明项目正处于密集功能扩张期。

- **社区议题规模最大：Claude Code**  
  50 个 Issue、2 个 PR，呈现“需求多、合并节奏相对保守”的特征。

- **发布与治理最系统：OpenAI Codex、Gemini CLI**  
  Codex 连续迭代正式版和 alpha；Gemini CLI 同时维护稳定版、补丁版、预览版和 nightly，版本治理更加成熟。

- **企业能力建设最集中：Copilot CLI**  
  版本更新覆盖会话恢复、沙箱、插件和企业授权，但当日公开 PR 数量较少。

---

## 3. 共同关注的功能方向

### 3.1 多账号、企业认证与身份隔离

这是多个项目共同面对的规模化问题。

- **Claude Code**：希望同一 Connector 支持多个账号并行使用；社区还要求 Passkey/WebAuthn、CLI/Desktop/Web 间的账户和配置隔离。
- **Copilot CLI**：集中反馈 GHE.com 更新认证失败、macOS Microsoft Entra 登录窗口无法输入，以及 BYOK Provider 兼容问题。
- **jcode**：要求窗口级账户选择与全局默认解耦，并让 OAuth 身份在会话恢复、分叉过程中保持稳定。
- **OpenAI Codex**：`codex login status` 开始显示 principal ID、workspace ID 和账户邮箱，企业身份可观测性增强。
- **OpenCode**：免费额度、额度重置及订阅可用性成为社区最集中的产品信任问题。

**共同结论**：账号能力已从“登录成功”升级为“身份绑定、配置隔离、企业可观测性和会话恢复中的一致性”。

---

### 3.2 长会话、持久化恢复与长期上下文

多个工具都在解决“任务能否跨进程、跨重启继续”的基础问题。

- **Claude Code**：社区要求跨会话工作视图、文件修改展示、冲突提示、消息传递及跨会话状态汇总。
- **OpenAI Codex**：提出将 ChatGPT、Work 和 Codex 建设成连续工程工作区，并讨论跨客户端长期记忆同步。
- **Gemini CLI**：关注持久化任务管理，`WriteToTodo` 被认为容易受上下文腐化影响，倾向使用工作区文件保存任务状态。
- **OpenCode**：Goal 从单目标覆盖升级为任务队列，并引入持久化“门铃”统一会话唤醒状态。
- **jcode**：新增不可变 checkpoint，可恢复对话、文件、附件和 Provider 历史；但大型会话仍受单帧 256 MiB 限制。
- **pi**：核心问题集中在压缩估算偏低导致 400、压缩后长会话锁死，以及压缩阶段无法复用 prompt cache。

**共同结论**：会话恢复正在从“保存聊天记录”升级为涵盖文件状态、工具结果、模型路由、任务队列和缓存成本的完整持久化系统。

---

### 3.3 多代理、会话编排与冲突治理

- **Claude Code**：关注跨会话文件修改可见性、冲突前询问、跨用户 Agent 授权溯源。
- **OpenAI Codex**：V1 多智能体工具新增 session ownership 校验；Guardian 负责权限审查、MCP handoff 识别和累计证据保留。
- **Gemini CLI**：子代理假成功、generalist 卡死、Browser Agent 配置不生效，说明多代理的“结果语义”仍不可靠。
- **OpenCode**：Goal 队列、Code Mode Shell 持久化，以及 fanout 子会话递归调用自身等需求同时出现。
- **jcode**：Swarm 状态持久化、后台任务查看和停止、服务端角色模型路由成为重点。
- **pi**：共享 `ModelRuntime` 导致虚拟模型注册冲突，需要明确扩展资源所有权。

**共同结论**：多代理已从“并行调用多个模型”转向调度、互斥、持久状态、失败语义和授权审计的系统工程阶段。

---

### 3.4 MCP 与插件生态的一致性和可恢复性

各工具都遇到了 MCP/插件在连接、发现、注册、去重和恢复方面的不一致。

- **Claude Code**：同一 claude.ai Connector 被重复启动，插件与 MCP 提供同名 Skills 导致重复展示。
- **Copilot CLI**：MCP 二次发现显示“Found 0 tools”，VPN 重连后 HTTP MCP 无法恢复，工作区 MCP 加载可靠性不足。
- **OpenCode**：Windows 下 MCP 显示连接成功但工具未注册；旧版 HTTP MCP 会话过期重连会丢失其他在途调用。
- **OpenAI Codex**：修复 Agent Plugin 根目录 hooks 被静默跳过，并增强 MCP handoff 的 Guardian 审查链路。
- **Gemini CLI**：修复 MCP OAuth 失效后仍尝试动态注册；保留嵌入资源 URI/MIME，提升来源追踪。
- **jcode**：开放 Session Forms，使插件可参与表单交互；持续推进 MCP channel notifications。
- **pi**：统一 `/mcp` 与 CLI 的登录、登出及提示行为。

**共同结论**：社区期待的不再是“支持 MCP”，而是完整的注册表、去重、断线重连、权限审查和来源追踪闭环。

---

### 3.5 权限、安全与可审计性

- **Claude Code**：需要更细粒度审批、Hook 拒绝原因记录、减少 Artifact 删除等重复授权。
- **OpenAI Codex**：Guardian 强化 session ownership、token 记账和 OpenTelemetry 调用链。
- **Gemini CLI**：损坏的沙箱策略文件不得导致只读限制失效；社区还要求默认避免 `git reset --force` 等破坏性操作。
- **Copilot CLI**：Assisted Permissions 长时失效、Windows 沙箱、企业证书、MCP 查询有效沙箱策略等需求突出。
- **OpenCode**：远程 SSH 清理可能误作用于盘符根目录，fanout 存在无限递归风险。
- **jcode**：浏览器操作需绑定选定浏览器和自有页面；Vault credential 接口需严格绑定 Provider。
- **pi**：升级 `cross-spawn` 修复 Windows 批处理文件命令注入漏洞。

**共同结论**：安全要求已从“弹窗确认”转向最小权限、故障安全、资源归属和端到端审计。

---

### 3.6 跨平台兼容与资源生命周期

- **Windows**：Claude Desktop 更新卡顿；Codex ARM64 启动失败和只读 SQLite；Copilot Windows 沙箱与 `pnpm`、`dotnet`；OpenCode Windows MCP 注册及盘符路径风险。
- **macOS**：Codex Computer Use 未关闭屏幕采集流；jcode 浏览器目标归属；pi Bash 超时遗留 Chrome。
- **Linux/Wayland/WSL**：Gemini Browser Agent 在 Wayland 失败；Codex Linux 搜索 404；Copilot WSL/VS Code Remote；Gemini WSL2 图片粘贴。
- **资源泄漏**：Codex 屏幕采集流、OpenCode 文件监听器高 CPU、pi 图片 worker 挂起。

**共同结论**：跨平台支持已不再是外围适配，Agent 常驻后台后，资源回收、协议恢复和权限行为必须跨 OS 保持一致。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 主要目标用户 | 技术路线与竞争特点 |
|---|---|---|---|
| **Claude Code** | 账号认证、Desktop/CLI/Web 一体化、插件/Skills/MCP、多会话协作 | Anthropic 订阅用户、Claude Code 深度用户、团队开发者 | 强调 Claude 生态内部统一和高度可配置；当前版本发布轻量，但社区需求规模大，安全治理和桌面稳定性是短板 |
| **OpenAI Codex** | 持续工程工作区、AGENTS.md 上下文工程、Guardian、多代理、沙箱 | 大型工程团队、OpenAI 平台用户、重视审计与治理的企业 | 正式版、alpha 并行迭代；通过 Guardian、OpenTelemetry、session ownership 建立强治理路线，明显面向复杂生产环境 |
| **Gemini CLI** | 子代理、Browser Agent、AST 检索、工具超时、沙箱策略 | Google Cloud/Gemini 用户、偏好开源多模型 CLI 的开发者 | 稳定版、补丁、preview、nightly 多轨发布；重点解决“假成功”、无限等待和策略故障失效 |
| **Copilot CLI** | GitHub/企业认证、BYOK、Assisted Permissions、MCP、OTel 计量 | GitHub Enterprise、企业开发者和平台团队 | 强企业集成与遥测；Windows 沙箱、Entra、GHE、自定义 Provider 是主要落地面 |
| **OpenCode** | 开放插件、Goal 编排、服务端插件、桌面 IDE 化 | 多模型用户、插件开发者、CI/自动化用户 | 开放扩展和轻量化并重；PR 丰富，正在从终端代理向可编排平台演进 |
| **jcode** | ACP、Swarm、浏览器自动化、跨端账户、后台任务、checkpoint | 重度多代理用户、远程/多端工程用户 | 迭代激进、功能面广；技术优势在会话与工作区编排，安全边界和回归稳定性仍需跟上 |
| **pi** | 多 Provider、长上下文压缩、Skills、扩展运行时、MCP | 模型偏好强、关注成本与可扩展性的开发者 | Provider 生态扩张快，紧盯 token、缓存、内存和安全；当前不少改动仍偏底层稳定性修补 |
| **Kimi Code CLI** | 今日无新增动态 | — | 本日无法从 GitHub 活动判断其产品推进状态，需结合更长周期数据评估 |

### 定位差异总结

- **最偏企业治理**：OpenAI Codex、Copilot CLI。
- **最重生态统一**：Claude Code。
- **最重子代理可靠性与开源工具链**：Gemini CLI。
- **最重开放扩展和自动化编排**：OpenCode、jcode。
- **最重 Provider、缓存和长上下文成本**：pi。
- **最适合观察“终端代理平台化”方向**：jcode 与 OpenCode。

---

## 5. 社区热度与成熟度

### 社区热度较高

1. **Claude Code**  
   - 50 个 Issue、2 个 PR；多账号 Issue 达 **511 赞、333 评论**。
   - Passkey 需求达 **246 赞、55 评论**。
   - 账号认证和 Desktop 体验形成大规模共同议题。

2. **OpenCode**  
   - 免费额度统一反馈 Issue 达 **434 条评论、32 赞**。
   - 虽然今日无发布，但至少 10 个重点 PR 同时推进流式 API、MCP 重试、审批策略、Goal 队列和桌面端能力。

3. **OpenAI Codex**  
   - 持续工程工作区提案有 **51 条评论**。
   - 5 小时限制永久化需求有 **177 赞、37 条评论**。
   - PR 集中覆盖 Guardian、MCP、安全与可观测性，议题结构较成熟。

4. **jcode**  
   - **50 个 PR、16 个 Issue**，迭代密度最高。
   - ACP、Swarm、账户和 checkpoint 等方向连续形成新议题。

### 成熟度较高

- **OpenAI Codex**：版本、alpha、遥测、权限与协议治理形成较完整体系。
- **Gemini CLI**：多轨发布节奏成熟，修复范围从认证、沙箱到 MCP 和工具超时。
- **Copilot CLI**：企业认证、更新路径、权限和遥测能力完整，但 Windows/macOS/Provider 兼容仍需收敛。

### 快速迭代阶段

- **jcode**：功能扩张非常快，但 v1.4.0 后立即出现 Antigravity 回归，说明发布门禁和兼容性测试尚待加强。
- **OpenCode**：插件、会话、桌面端同时演进，功能丰富但资源治理、递归防护和轻量化问题明显。
- **pi**：Provider 数量增长快，但压缩、进程清理和并发 worker 稳定性仍是高优先级债务。

### 需要谨慎解读

- **Kimi Code CLI** 24 小时无活动，不代表项目整体停滞，只表示本期样本没有可见更新。

---

## 6. 值得关注的趋势信号

### 趋势一：AI CLI 正从“代码生成器”转向“工程操作系统”

Claude Code 的跨会话协作、Codex 的连续工程工作区、OpenCode 的 Goal 队列、jcode 的 Swarm 和 checkpoint、Gemini CLI 的持久化任务都在解决同一问题：让 Agent 管理跨分钟、跨小时甚至跨天的复杂任务。

**参考价值**：选型时应重点评估任务状态、恢复能力、冲突检测、后台任务管理和失败可观测性，而不只是单轮代码质量。

---

### 趋势二：多代理的核心竞争点已变成“控制面”，不是 Agent 数量

session ownership、Guardian、审批策略、文件冲突检测、授权溯源、任务队列和递归防护成为高频关键词。多代理能力越强，越需要回答：

- 谁可以访问哪些文件和工具？
- 哪个 Agent 拥有某项资源？
- 子任务失败后能否可靠重试？
- 状态是否在重启后仍然有效？

**参考价值**：企业落地应优先建设身份、权限、审计、任务生命周期和可恢复性，而不是单纯增加 Agent 数量。

---

### 趋势三：上下文工程正在成为独立基础设施层

Codex 的 `@include`、`AGENTS.local.md` 和 provenance，Gemini CLI 的 AST 感知检索，pi 的 token 估算与压缩缓存，Claude Code 的跨会话文件视图，共同指向“如何可组合、可解释、可继承地提供上下文”。

未来竞争点可能从模型本身转向：

- 指令模块化；
- 局部覆盖与继承；
- Token 精确预算；
- 上下文来源追踪；
- 压缩缓存复用；
- 任务级工具裁剪。

**参考价值**：大型项目应优先设计可追踪的分层上下文体系，而不是不断向全局 system prompt 堆叠规则。

---

### 趋势四：MCP/插件生态正在进入“注册与治理”阶段

多个项目同时出现重复注册、重复发现、hook 静默失效、OAuth 回退错误、会话过期丢请求等问题。这说明 MCP 已从实验性协议进入生产生态，但注册表、命名空间、权限、重连与版本兼容仍未标准化。

**参考价值**：生产环境不要只验证“能否连接 MCP”，还应测试重复发现、并发调用、令牌过期、网络重连、插件升级和错误可诊断性。

---

### 趋势五：基础可靠性正压过新功能价值

今日高优先级问题大量集中在：

- 启动崩溃；
- UI 卡顿；
- 后台 CPU/GPU 未释放；
- 超时后进程残留；
- 会话恢复静默退出；
- 非零退出码被误报成功；
- 策略文件损坏后权限失效。

**参考价值**：团队采用 AI CLI 时，应将升级回归、数据迁移、后台资源回收、超时取消和错误语义纳入上线门禁。对于长任务，“失败必须可见且可恢复”比“偶尔成功”更重要。

---

### 趋势六：BYOK 和多 Provider 正在暴露协议兼容层不足

Copilot CLI 被报告固定 temperature、发送错误模型 ID；OpenCode 的 Ollama 覆盖用户上下文配置；pi 需要适配 Groq strict schema 和多个新 Provider。问题本质是 CLI 对模型协议做了过多隐式假设。

**参考价值**：自定义模型接入应要求 CLI 忠实透传模型 ID、采样参数、工具调用历史和多模态内容；否则所谓 BYOK 很容易变成“表面兼容、行为不一致”。

---

### 趋势七：账户与额度正在成为产品信任层

Claude Code 的多账号、Copilot CLI 的企业认证、OpenCode 的免费额度、jcode 的窗口账户绑定都表明：用户对 AI CLI 的期待已接近 SaaS——身份稳定、额度透明、订阅可用、跨端一致。

**参考价值**：评估工具时应把登录恢复、企业 SSO、账户隔离、额度展示和账号迁移视为核心功能，而非部署附属项。

---

## 决策建议

### 对个人开发者

优先选择：

1. **Codex**：适合需要复杂任务治理、沙箱和成熟发布体系的用户；
2. **Claude Code**：适合深度使用 Claude 生态、重视插件和配置能力的用户；
3. **Gemini CLI / pi**：适合偏好多 Provider、开源扩展或成本控制的用户。

### 对团队与企业

优先考察以下指标：

- 身份与企业 SSO 完整性；
- MCP/插件隔离及审计；
- 多代理 session ownership；
- 持久化恢复与冲突处理；
- Windows/ARM64/容器/远程开发支持；
- OTLP/Token/费用可观测性；
- 升级迁移与失败回滚能力。

### 对 AI CLI 开发者

近期最值得投入的五项工程能力是：

1. **准确的上下文与 Token 预算管理**；
2. **可靠的会话、任务和后台进程生命周期**；
3. **跨平台、跨架构的升级回归测试**；
4. **MCP/插件统一注册、重试与去重机制**；
5. **多代理身份、权限、资源归属和审计链路**。

---

**总体判断**：当前 AI CLI 生态已从功能竞速进入可靠性与治理能力竞争。领先项目不再只是“拥有最多 Agent 或工具”，而是在会话持久化、身份隔离、权限边界、MCP 生态和跨平台稳定性之间形成可持续工程体系。对技术决策者而言，未来一至两个季度最值得观察的，不是单一模型接入数量，而是各工具能否把这些底层能力整合成一致、可恢复、可审计的日常开发体验。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据截止：2026-12-03**  
**范围：** `anthropics/skills` 官方仓库中的热门 PR 与 Issues  
**说明：** PR 数据中的评论数未正常返回，以下主要依据 PR 的更新活跃度、Issue 反馈、技术影响和落地成熟度排序，不将其误称为真实评论热度。

## 1. 热门 Skills 排行

| 排名 | Skill / PR | 功能与社区热点 | 当前状态 |
|---|---|---|---|
| 1 | [mcp-builder：适配 MCP 2.x Streamable HTTP 与自定义请求头](https://github.com/anthropics/skills/pull/1742) | 修复 MCP 2.0 中客户端重命名及自定义 Header 配置方式变化，关联 [#1668](https://github.com/anthropics/skills/issues/1668)。热点是 MCP SDK 升级后的兼容性与企业代理、鉴权 Header 配置。 | **Open** |
| 2 | [skill-creator：隔离触发评估并处理 Windows/运行时故障](https://github.com/anthropics/skills/pull/1298) | 修复并行评估互相干扰、Windows `select()` 管道失败，以及工具运行异常被误判为“未触发”等问题。直接对应高频问题 [#556](https://github.com/anthropics/skills/issues/556) 和 [#1352](https://github.com/anthropics/skills/issues/1352)，是提升 Skill 触发可靠性的核心改进。 | **Open** |
| 3 | [webapp-testing：移除 `shell=True` 命令注入风险](https://github.com/anthropics/skills/pull/1980) | 修复 Web 应用测试服务器启动脚本中的 CWE-78 命令注入风险，同时保留 `cd && command` 等复合命令支持。热点从“能跑”转向“安全执行和测试基础设施加固”。 | **Open** |
| 4 | [xlsx：解析工作表级定义名称和外部链接别名](https://github.com/anthropics/skills/pull/2019) | 修复 `external_links_at_risk` 漏报：补充工作表作用域定义名称及别名解析，关联 [#2013](https://github.com/anthropics/skills/issues/2013)。体现电子表格 Skill 对复杂公式、链接审计和真实业务文件兼容性的重视。 | **Open** |
| 5 | [docx：LibreOffice 超时改为错误并验证修订痕迹](https://github.com/anthropics/skills/pull/1792) | `accept_changes.py` 不再把 LibreOffice 超时误报为成功，而是在输出 DOCX 中检查 `w:ins`、`w:del` 等修订标记。热点是文档自动化中的错误可见性和验收可信度。 | **Open** |
| 6 | [skill-creator：支持直接执行 `package_skill.py`](https://github.com/anthropics/skills/pull/1681) | 修复直接运行打包脚本时出现 `ModuleNotFoundError`，并更新过时用法说明。关注点是 Skill 开发、打包和发布流程是否真正“开箱即用”。 | **Open** |
| 7 | [notion-spec-to-implementation + quantitative-resume-auditor](https://github.com/anthropics/skills/pull/1245) | 将产品或技术规格拆解成可执行的 Notion 任务，并增加简历量化审计能力。热点是“规格 → 计划 → 任务 → 验收”的端到端工作流，以及招聘和职业材料自动化。 | **Open** |
| 8 | [md2video-audio：Markdown 转视频与语音旁白](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 内容转换为演示型 MP4，并生成类人语音旁白。体现社区对低成本内容再包装、课程生成、营销素材自动化的强烈兴趣。 | **Open** |

### 补充关注

- [document-typography：生成文档的排版质量控制](https://github.com/anthropics/skills/pull/514)：聚焦孤行寡行、标题悬挂和编号错位，是较早但需求长期存在的文档增强 Skill。
- [scnet-hpc：运营 SCNet HPC 集群](https://github.com/anthropics/skills/pull/1615)：覆盖 SSH、Slurm、模块和加速器配置，代表科研 HPC 场景的专业化扩展。
- [proofcore-contract-auditor：智能合约静态审计与存证](https://github.com/anthropics/skills/pull/1771)：面向 Solidity/Rust 合约审计，并引入 TON 区块链审计证明。

---

## 2. 社区需求趋势

### 2.1 Skill 质量评估与自动优化

这是最集中的方向。社区不再只关心 Skill 能否生成结果，还关心：

- 描述是否能准确表达“何时触发”；
- 触发率是否被可靠测量；
- 多 Worker 评估是否会串扰；
- Windows、运行时异常和工具失败是否造成假阴性；
- 是否能自动优化描述并形成可重复的质量门禁。

相关讨论：

- [`run_eval.py` 触发率始终为 0](https://github.com/anthropics/skills/issues/556)
- [并行 Worker 串扰导致触发率错误](https://github.com/anthropics/skills/issues/1352)
- [Skill 描述未说明适用场景](https://github.com/anthropics/skills/issues/2064)
- [Reasoning Quality Gate Pipeline](https://github.com/anthropics/skills/issues/1385)

### 2.2 工作流自动化：从单点能力走向端到端交付

社区期待 Skill 不只是回答问题，而是串联多个环节。例如：

- 产品规格 → Notion 任务 → 实施计划 → 验收；
- Markdown → 幻灯片 → 配音 → MP4；
- 合约代码 → 静态审计 → 区块链存证；
- 任务前校准 → 对抗式复核 → 交付验证。

代表提案：

- [Notion 规格实施与简历审计 Skill](https://github.com/anthropics/skills/pull/1245)
- [Reasoning Quality Gate Pipeline](https://github.com/anthropics/skills/issues/1385)
- [Markdown 转视频与音频](https://github.com/anthropics/skills/pull/1703)

### 2.3 代码审查、安全测试与验证

社区希望强化“执行后证明”：

- Web 测试服务器避免命令注入；
- DOCX 修改后检查残留修订；
- XLSX 审计外部链接和作用域别名；
- 智能合约自动静态分析；
- 避免“命令成功退出”被误当成业务结果正确。

代表提案：

- [webapp-testing 安全修复](https://github.com/anthropics/skills/pull/1980)
- [docx 修订验证](https://github.com/anthropics/skills/pull/1792)
- [xlsx 外部链接审计修复](https://github.com/anthropics/skills/pull/2019)
- [智能合约审计 Skill](https://github.com/anthropics/skills/pull/1771)

### 2.4 文档生成的专业质量控制

社区关注的不只是 Markdown/PPTX/DOCX/XLSX 的生成能力，还包括：

- 排版规范；
- 字号、断行、编号和分页质量；
- DOCX XML 合法性；
- 复杂公式与外部依赖识别；
- LibreOffice 等外部工具失败后的可靠反馈。

代表提案：

- [document-typography](https://github.com/anthropics/skills/pull/514)
- [DOCX 孤立批注检测](https://github.com/anthropics/skills/pull/1734)
- [DOCX 合并导致非法 XML](https://github.com/anthropics/skills/issues/2018)
- [Slack GIF 渐变色边界错误](https://github.com/anthropics/skills/issues/1868)

### 2.5 记忆、上下文管理与 Agent 治理

高评论提案显示，用户希望为长任务提供更紧凑、可持久化的状态表示，而非不断累积自然语言笔记：

- [compact-memory：紧凑的符号化 Agent 状态](https://github.com/anthropics/skills/issues/1329)
- [agent-governance：策略、信任评分与审计轨迹](https://github.com/anthropics/skills/issues/412)
- [`claude-api` 一次注入约 156k Tokens](https://github.com/anthropics/skills/issues/1487)

其共同诉求是：降低上下文成本、保持长期任务状态，并让 Agent 行为可审计。

### 2.6 企业分发、组织共享与可信来源

社区期待更完善的组织级 Skill 管理：

- 组织内统一共享 Skill 库；
- 避免手工下载和上传 `.skill` 文件；
- 明确官方与社区 Skill 的命名空间和信任边界；
- 避免插件重复安装和上下文浪费。

代表讨论：

- [Claude.ai 组织级 Skill 共享](https://github.com/anthropics/skills/issues/228)
- [社区 Skill 冒用 `anthropic/` 命名空间](https://github.com/anthropics/skills/issues/492)
- [插件安装重复 Skill](https://github.com/anthropics/skills/issues/189)

---

## 3. 高潜力待合并 Skills

> 由于 PR 评论数缺失，“高潜力”主要依据需求热度、技术价值、影响范围和与现有高频 Issue 的对应关系判断。

### 第一梯队：明确修复高频痛点

1. [skill-creator：隔离触发评估并处理 Windows/运行时失败](https://github.com/anthropics/skills/pull/1298)  
   对应两条高评论 Issue，直接改善触发评估可信度，落地价值高。

2. [mcp-builder：支持 MCP 2.x 新客户端接口和自定义 Header](https://github.com/anthropics/skills/pull/1742)  
   面向快速演进的 MCP SDK，兼容性和企业鉴权需求都很明确。

3. [webapp-testing：避免 `shell=True`](https://github.com/anthropics/skills/pull/1980)  
   修复明确的安全漏洞，容易形成标准化安全基线。

4. [xlsx：解析工作表级定义名称和别名](https://github.com/anthropics/skills/pull/2019)  
   补齐复杂企业工作簿的审计盲区，且已有对应 Issue。

### 第二梯队：提升输出可信度与开发体验

5. [docx：超时报告为错误并验证输出](https://github.com/anthropics/skills/pull/1792)  
   将“成功执行”升级为“结果经过验证”，适合文档自动化流水线。

6. [skill-creator：正确解析 YAML frontmatter](https://github.com/anthropics/skills/pull/1997)  
   修复描述和元数据被错误解析的问题，直接影响触发与评估质量。

7. [skill-creator：支持直接执行打包脚本](https://github.com/anthropics/skills/pull/1681)  
   降低 Skill 开发、打包和发布门槛，改动清晰且用户价值直接。

8. [claude-api：更新 Python `pause_turn` 恢复指南](https://github.com/anthropics/skills/pull/1950)  
   跟随 SDK 新能力更新最佳实践，避免继续采用已经过时的外层重启模式。

### 第三梯队：扩展新场景

9. [Notion 规格实施 + 简历量化审计](https://github.com/anthropics/skills/pull/1245)  
   场景新颖、复合价值高，但落地效果更依赖外部 Notion 集成和规则质量。

10. [md2video-audio](https://github.com/anthropics/skills/pull/1703)  
    展示性、传播性较强，但需进一步验证声音质量、媒体依赖和跨平台稳定性。

---

## 4. Skills 生态洞察

> **当前社区最集中的诉求，是让 Skills 从“能调用、能生成”升级为“可触发、可验证、可治理、可安全分发”的生产级 Agent 工作流。**

其中最迫切的三项是：**可靠触发与评估、输出及执行的自动验收、官方/社区来源与组织分发机制的信任治理**。

---

# Claude Code 社区动态日报

**日期：2026-12-03**  
**数据范围：过去 24 小时 GitHub 活动**  
**仓库：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

## 1. 今日速览

- **v2.1.334 发布**：模型选择器新增搜索能力，并扩展了 Windows Arm 设备上的桌面端支持。
- 社区讨论主要围绕**多账号与身份认证、Desktop 稳定性、插件/MCP 重复加载、跨会话协作**展开；其中多 Connector 账号和 Windows Desktop 性能回归关注度最高。
- 本期共更新 **50 个 Issues**、**2 个 PRs**。PR 数量较少，较重要的开放 PR 聚焦于仓库维护脚本的过期标记与重复 Issue 自动关闭逻辑。

---

## 2. 版本发布

### [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)

主要更新：

- `/model` 在模型超过 25 个时显示搜索框：
  - 支持按模型名称和 Model ID 匹配；
  - 支持按 `s` 和数字键快速选择。
- Windows Arm 电脑新增 `/desktop` 命令和 `claude --desktop` 入口。
- Release Notes 还提到新增一项 **Auto-** 功能，但原始摘要被截断，具体内容无法确认。

> 注：搜索功能对应 [#99239](https://github.com/anthropics/claude-code/issues/99239) 与 [#107237](https://github.com/anthropics/claude-code/issues/107237)。

---

## 3. 社区热点 Issues

### 1. 多 Connector、多账号并行使用需求持续升温

[#27302 — Support multiple Connector accounts](https://github.com/anthropics/claude-code/issues/27302)

社区希望 Claude 和 Claude Code Web 能同时登录**同一 Connector 下的多个账号**，以适应个人与工作、订阅与 API 等并行场景。该 Issue 获得 **511 个点赞、333 条评论**，是本期热度最高的需求之一，反映账号隔离与身份管理已成为高频痛点。

### 2. Windows Desktop 更新后出现严重 UI 卡顿

[#26302 — Severe UI lag and mouse stutter on Windows](https://github.com/anthropics/claude-code/issues/26302)

用户报告 Claude Desktop 1.1.3189 更新后出现界面卡顿、鼠标停顿，并被标记为性能回归。Issue 有 **61 条评论、49 个点赞**，说明 Windows Desktop 的响应性能和升级稳定性正在成为近期重要质量风险。

### 3. Passkey 登录成为身份认证核心诉求

[#84862 — Passkey/WebAuthn sign-in across every surface](https://github.com/anthropics/claude-code/issues/84862)

社区希望 Claude 账户在所有产品端支持 Passkey/WebAuthn，以改善安全性和登录体验。该需求获得 **246 个点赞、55 条评论**，热度显著，反映用户对无密码登录、跨端统一认证的关注持续上升。

### 4. Desktop 输入快捷键仍缺乏可配置性

[#96608 — Enter to queue and Cmd+Enter to send now](https://github.com/anthropics/claude-code/issues/96608)

macOS Desktop Code 标签页目前无法使用 `~/.claude/keybindings.json` 自定义“排队”和“立即发送”的行为。Issue 有 **10 条评论、15 个点赞**。此外，相关需求 [#89673](https://github.com/anthropics/claude-code/issues/89673) 已关闭，二者共同反映了 Desktop 快捷键与 CLI 配置不一致的问题。

### 5. Desktop 自动更新会直接重启应用

[#104422 — Auto-update restarts the app without consent](https://github.com/anthropics/claude-code/issues/104422)

Windows 用户希望更新安装时间可由用户决定，并要求更新后继续收到通知。当前自动更新会在工作时段关闭并重启应用，已获得 **9 条评论、6 个点赞**，对长时间运行任务和远程会话影响较大。

### 6. macOS Desktop 静默更新导致 Remote Control 丢失

[#113422 — Silent update drops Remote Control on local Code sessions](https://github.com/anthropics/claude-code/issues/113422)

新版 Desktop 更新后，本地 Code 会话中的 Remote Control 状态消失，且恢复流程没有重新执行。该问题获得 **3 条评论**，虽为新 Issue，但涉及远程控制能力、升级迁移和会话恢复，属于高影响的 Desktop 回归问题。

### 7. 插件自带 MCP 服务导致 Connector 重复运行

[#111187 — Bundled MCP server loads beside the same claude.ai connector](https://github.com/anthropics/claude-code/issues/111187)

从 claude.ai 目录安装的插件如果内置 MCP Server，会被当作第二个本地服务启动，而不是复用对应的 claude.ai Connector。该 Issue 有 **3 条评论**，暴露了插件、Connector 与 MCP 身份/生命周期管理之间的不一致。

### 8. 插件与 MCP 提供同一批 Skills，导致重复展示

[#112932 — Skills are listed twice](https://github.com/anthropics/claude-code/issues/112932)

Cloudflare 插件同时捆绑 22 个 Skills，并通过 MCP Server 提供同名 Skills，最终会话中出现两套条目。问题已附复现步骤，获 **1 条评论、1 个点赞**，但会直接影响技能发现、选择和执行行为。

### 9. Windows 新版本升级后疑似丢失 Projects 与计划任务

[#113619 — Projects and scheduled tasks gone after upgrading](https://github.com/anthropics/claude-code/issues/113619)

用户报告升级新版 Projects 后，原有 Projects 和定时任务消失。该 Issue 被标记为 **Windows、回归、数据丢失**，目前尚无评论；由于涉及持久化数据，应尽快核查迁移逻辑、备份机制和回滚方案。

### 10. Desktop 的模型推理强度显示与实际配置不一致

[#112734 — UI shows “High” but model receives reasoning effort 15](https://github.com/anthropics/claude-code/issues/112734)

Desktop Code 标签页及会话元数据显示为 `High`，但实际传给模型的 reasoning effort 是 15。该问题获得 **1 条评论、2 个点赞**，说明模型控制界面与底层参数映射需要更强的可观测性和一致性验证。

---

## 4. 重要 PR 进展

本期仅有 **2 个 PR 更新**，且没有与本次 v2.1.334 用户功能直接相关的高关注度 PR。以下按可获取信息列出。

### 1. 修复 `markStale` 提前返回问题

[#65344 — fix(scripts): correct premature return in markStale and add --debug flag](https://github.com/anthropics/claude-code/pull/65344)

**状态：OPEN**

- 修正 `scripts/sweep.ts` 中 `markStale()` 的提前返回逻辑；
- 使用带标签的 `pageLoop` 控制外层分页；
- 确保扫描到达截止时间或分页结束时正确退出，而不是过早停止；
- 为 `scripts/auto-close-duplicates.ts` 增加 `--debug`，改善日志可观测性。

该 PR 主要影响仓库维护自动化，对防止过期 Issue 扫描不完整及误操作有实际意义。

### 2. “Claude/ai fitness optimization”

[#34399 — Claude/ai fitness optimization a t7jd](https://github.com/anthropics/claude-code/pull/34399)

**状态：CLOSED**

该 PR 标题和摘要未提供足够可验证信息，无法确认具体改动范围，且已关闭，因此暂未看到实质性合并价值。

---

## 5. 功能需求趋势

### 账号、认证与配置隔离

社区最强烈的方向是**多账号并行管理**：

- 同一 Connector 下支持多个账号：[#27302](https://github.com/anthropics/claude-code/issues/27302)
- 全端 Passkey 登录：[#84862](https://github.com/anthropics/claude-code/issues/84862)
- 账户与配置目录绑定：[#109077](https://github.com/anthropics/claude-code/issues/109077)
- 会话启动时选择账号：[#113091](https://github.com/anthropics/claude-code/issues/113091)

用户希望将 CLI、Desktop Code 和 Web 的身份、配置和凭据隔离能力统一起来，而不是依赖 shell 别名和 `CLAUDE_CONFIG_DIR` 手工切换。

### Desktop 输入、快捷键与可编辑体验

- Enter 换行、Ctrl/Cmd+Enter 提交：[#89673](https://github.com/anthropics/claude-code/issues/89673)
- 自定义排队与立即发送：[#96608](https://github.com/anthropics/claude-code/issues/96608)
- Markdown 预览原位编辑：[#98103](https://github.com/anthropics/claude-code/issues/98103)

社区期待 Desktop 具备更完整的编辑器体验，并让 `keybindings.json` 的配置真正覆盖桌面端。

### 多会话与多 Agent 协作

- 排队消息等待当前轮次完成：[#87656](https://github.com/anthropics/claude-code/issues/87656)
- 跨项目共享工作视图、任务认领与消息：[#110284](https://github.com/anthropics/claude-code/issues/110284)
- 跨会话显示文件修改并在冲突前询问：[#113310](https://github.com/anthropics/claude-code/issues/113310)
- 跨用户 Agent 通信及授权溯源：[#112482](https://github.com/anthropics/claude-code/issues/112482)
- 汇总各会话等待状态：[#110200](https://github.com/anthropics/claude-code/issues/110200)

整体诉求是：从单会话助手扩展为具备调度、互斥、消息传递和冲突感知能力的协作系统。

### 插件、Skills 与 MCP 的一致性治理

- Connector 重复启动：[#111187](https://github.com/anthropics/claude-code/issues/111187)
- Skills 重复列出：[#112932](https://github.com/anthropics/claude-code/issues/112932)

社区需要统一插件资源注册表、Connector 复用规则及 MCP/Skills 的命名空间和去重机制。

### 权限、Hooks 与可审计性

- OSC 7501 在 PreToolUse 拒绝记录中携带审批原因：[#112725](https://github.com/anthropics/claude-code/issues/112725)
- 允许用户选择反馈所包含的对话轮次：[#106006](https://github.com/anthropics/claude-code/issues/106006)
- Claude Artifacts 删除操作反复请求权限：[#113620](https://github.com/anthropics/claude-code/issues/113620)

这些需求共同指向更细粒度的权限控制、更完整的审计链路，以及更少的重复审批。

### 搜索与远程会话体验

- 历史会话搜索需要分词、排序和结果权重优化：[#88516](https://github.com/anthropics/claude-code/issues/88516)
- Remote Control 任务完成时向手机推送通知：[#113494](https://github.com/anthropics/claude-code/issues/113494)

### 模型参数透明度

Desktop 界面、Session 元数据和实际模型参数需要保持一致：[#112734](https://github.com/anthropics/claude-code/issues/112734)。随着模型数量与推理强度选项增加，这类可观测性问题会直接影响模型评测和成本控制。

---

## 6. 开发者关注点

1. **账号切换仍不够原生**  
   多账号需求相关 Issue 获得数百条讨论，说明个人/工作账号并行是普遍场景，但现有方案依赖目录和 shell 配置，Web 与 Desktop 缺乏完整支持。

2. **Desktop 更新路径存在稳定性风险**  
   Windows UI 卡顿、强制重启、Remote Control 丢失、Projects 消失，以及 `.claude/` 写入权限回归，均与近期 Desktop 更新相关。升级兼容与数据安全应优先处理。

3. **并发会话缺少冲突保护**  
   开发者希望知道其他会话正在修改哪些文件，并在覆盖未提交工作前获得提示。这反映出并行 Agent 工作流已经进入实用阶段，但协调机制尚未成熟。

4. **插件资源重复注册问题突出**  
   同一 Connector 被重复启动、Skills 重复出现，说明插件、MCP 与云端 Connector 的边界仍需统一。

5. **权限弹窗正在破坏自动化效率**  
   Artifact 删除和项目目录写入出现持续审批，用户需要按操作类型、目录或任务范围批量授权。

6. **可复现性和回归测试需要加强**  
   新增的 Desktop、Chrome、Windows 与 macOS 问题中，多项附有复现步骤或明确版本信息。版本发布前应覆盖升级迁移、Remote Control、插件加载、权限 Hook 和 Windows 终端渲染测试。

7. **社区对开源贡献链路的质量诉求上升**  
   本期 PR 数量仅 2 条，但维护脚本 PR 获得关注，说明 Issue 扫描、过期标记和重复 Issue 自动关闭等基础治理仍是实际痛点。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-03**  
**数据范围：GitHub `openai/codex` 过去 24 小时更新**

## 今日速览

- Codex CLI 发布 **Rust v0.173.0**，主要增强终端状态栏布局与 Markdown 渲染能力；v0.175.0 alpha 迭代同步推进。
- 社区讨论主要围绕三类问题展开：桌面端稳定性与跨平台兼容、持续工程工作流与长期记忆，以及 AGENTS.md 模块化引用能力。
- Guardian、多智能体和 MCP 基础设施在 PR 中持续集中迭代，重点加强权限审查、会话隔离、可观测性与插件兼容性。

---

## 版本发布

### rust-v0.173.0

主要更新：

- 自定义状态栏支持**左对齐、居中、右对齐**，以及按终端宽度均匀分布。
- 终端 Markdown 新增或完善：
  - Mermaid 流程图箭头上的多行标签；
  - 展示公式中的标注下括号；
  - 单字符 `\widetilde` 渲染。

### rust-v0.175.0-alpha.2 ～ alpha.10

0.175.0 系列在 24 小时内连续发布多个 alpha 构建，但公开 Release Note 仅标注版本号，未披露详细变更内容。建议关注后续正式版汇总。

---

## 社区热点 Issues

### 1. 将 ChatGPT、Work 与 Codex 建设成连续工程工作区

请求把 Codex 从一次性任务代理升级为可长期持续、跨上下文保留状态和工程资产的协作空间，覆盖子代理、会话、记忆及远程协作等能力。

该提案获得 **51 条评论**，是本轮讨论热度最高的 Issue，反映社区期待 Codex 从“生成代码”进一步转向“持续承担工程任务”。

[#61348](https://github.com/openai/codex/issues/61348)

### 2. TUI 在系统明暗主题切换后出现输入不可读

Codex CLI 仅在启动时缓存终端调色板；操作系统在运行期间切换浅色或深色主题后，输入文字可能与背景颜色不匹配。

该问题有 **43 条评论、50 个赞**，是本期最受认可的 CLI Bug 之一，直接影响长时间使用和系统主题自动切换场景。

[#45163](https://github.com/openai/codex/issues/45163)

### 3. 建议永久取消 5 小时使用限制

社区请求在保留周度额度的前提下，将 Plus、Pro 和 Business 计划当前临时取消的 5 小时限制永久化。

Issue 获得 **177 个赞、37 条评论**，是本轮点赞数最高的需求，显示高额度用户对长时连续编码和突发集中任务的需求仍然强烈。

[#34035](https://github.com/openai/codex/issues/34035)

### 4. macOS Computer Use 结束后未关闭屏幕采集流

任务结束后，Computer Use 的 ScreenCaptureKit 流仍以约 **55–56 FPS** 运行，导致 WindowServer CPU 占用约 50%–60%、GPU 占用约 59%。

问题有 **18 条评论**。它不仅是单个应用功能异常，也暴露了桌面端后台资源回收和长时间运行稳定性问题。

[#35659](https://github.com/openai/codex/issues/35659)

### 5. Windows ARM64 更新后启动失败

Windows ARM64 用户在 ChatGPT/Codex 桌面端更新至 `26.1120.6357.0` 后，应用启动报错“Missing scope instance”。

该问题有 **20 条评论、14 个赞**，涉及更新发布后的启动可靠性，尤其值得关注 ARM64 等非主流桌面架构的测试覆盖。

[#63783](https://github.com/openai/codex/issues/63783)

### 6. AGENTS.md 支持 `@include` 文件引用

建议在指令组装阶段解析 `@path/to/file.md`，将引用文件内联到发送给模型的上下文中，以支持大型、模块化项目指令集。

该需求获得 **17 条评论、30 个赞**，并与多个关联提案形成社区共识，是当前上下文工程方向中最明确的功能诉求之一。

[#17401](https://github.com/openai/codex/issues/17401)

### 7. macOS Computer Use 结束后遗留悬浮光标

Computer Use 任务结束后，macOS 桌面端会残留悬浮光标覆盖层，需要用户手动清理。

Issue 有 **15 条评论、6 个赞**。问题与屏幕采集流未关闭具有一定关联，指向 Computer Use 生命周期管理和 UI 资源清理不完整。

[#46847](https://github.com/openai/codex/issues/46847)

### 8. Linux 版全局搜索返回 HTTP 404

Linux Mint 用户报告 ChatGPT 与 Space 的全局搜索返回 404，而浏览器搜索仍可正常工作，表明问题可能集中在桌面应用的特定 API 路径或服务配置。

该问题有 **13 条评论**，说明桌面端、Web 与原生客户端之间的搜索能力存在平台差异。

[#64114](https://github.com/openai/codex/issues/64114)

### 9. Windows Codex 启动时因只读 SQLite 数据库崩溃

Windows 应用启动时出现 `SqliteError: attempt to write a readonly database`，本地数据库目录权限、只读文件系统或安装目录权限都可能成为根因。

Issue 有 **12 条评论**。它会阻断整个应用启动，对企业受控终端和特殊目录权限环境尤其敏感。

[#13971](https://github.com/openai/codex/issues/13971)

### 10. AGENTS.local、引用展开与来源追踪

该提案希望加入 `AGENTS.local.md` 叠加层、展开 AGENTS 文件中的 `@` 引用，并显示输入文件的来源与 provenance。

该需求获得 **11 条评论、24 个赞**，与 #17401、#6038 指向同一趋势：Codex 需要更成熟的模块化上下文、规则继承和来源审计机制。

[#28739](https://github.com/openai/codex/issues/28739)

---

## 重要 PR 进展

> 本轮 PR 列表中的相关 PR 均显示为 **Closed**；以下按主题整理其已完成或拟完成的关键改动。

### 1. 支持 Agent Plugins 中显式声明的 hooks

修复根目录 `plugin.json` 显式声明 hooks 时，Agent Plugin loader 仍静默跳过所有 hooks 的问题；同时明确文件声明必须指向有效插件目录。

这项改动补齐了插件扩展生态的重要能力，可避免插件清单看似配置成功但实际未执行。

[#65316](https://github.com/openai/codex/pull/65316)

### 2. 在 V1 多智能体工具中强制校验会话所有权

V1 工具此前可通过 thread ID 操作其他会话中的代理；线程卸载再加载后，ID 还可能解析到不同运行时。新版本会在输入、中断等操作前校验 session ownership。

这是重要的安全边界修复，可防止跨会话串扰和越权访问。

[#65287](https://github.com/openai/codex/pull/65287)

### 3. 远程插件归档验证结果纳入安装遥测

安装遥测现在可区分归档验证失败与其他 bundle 错误，并在可用时关联具体 release ID。

该改动有助于官方识别插件签名、归档完整性和版本发布相关问题，改善远程插件发布后的诊断能力。

[#65330](https://github.com/openai/codex/pull/65330)

### 4. 重试时保留已挂载的 Guardian reviewer session

审批审查遇到临时故障时，不再丢弃已附加的 reviewer session，而是沿用 Guardian retry policy，保留审查者已经收集的上下文。

该改动可减少重复审查造成的 token 消耗，并提升权限复核的一致性。

[#65328](https://github.com/openai/codex/pull/65328)

### 5. 在 Guardian 上下文中识别宿主选择的 MCP handoff

当 MCP 服务提供原生协作工具时，Guardian 现在可以通过服务注册信息区分真正的 handoff 与无关调用。

这让 MCP 多智能体协作能够进入统一的审查与授权链路。

[#65325](https://github.com/openai/codex/pull/65325)

### 6. 在 Guardian 证据通道中保留累积摘要

Guardian housekeeper 会基于先前摘要及新路由证据，按来源顺序更新通道描述，保留用户意图、授权动作、目标和相关条件。

该改动强化了长任务审查中的上下文连续性，避免每次审查都从零开始。

[#65324](https://github.com/openai/codex/pull/65324)

### 7. history 与 notes 工具 schema 暴露分页游标

历史窗口、历史条目、笔记文件列表及内容搜索请求新增可选 `cursor`，并返回 `next_cursor`，调用方可持续翻页直至完成遍历。

这项改动为大规模历史和笔记检索提供了标准分页机制。

[#65319](https://github.com/openai/codex/pull/65319)

### 8. 在登录状态中显示 workload identity 账户详情

`codex login status` 除了确认 workload identity 状态，还显示 principal ID、workspace ID 和账户邮箱等信息。

它提升了多账户、企业工作区和共享环境中的身份可观测性。

[#65317](https://github.com/openai/codex/pull/65317)

### 9. 将 Guardian token 用量记录到发起请求的 turn

Guardian 审查、后台复核及相关调用产生的 token 用量，现在会写入请求线程的 rollout，包括没有产生可用结果的请求。

这为成本分析、异常消耗定位和代理质量评估提供了更完整的数据。

[#65312](https://github.com/openai/codex/pull/65312)

### 10. 继续记录 MCP 回调到 Guardian review 的调用链

当 Node REPL 支撑的 MCP 工具通过 elicitation callback 请求审批时，Guardian review span 会继承 callback 的父子追踪关系。

该改动强化了审批链路在 OpenTelemetry 中的可追踪性，有助于排查 MCP 工具、权限请求和拒绝原因。

[#65254](https://github.com/openai/codex/pull/65254)

---

## 功能需求趋势

### 1. 持续工程上下文与长期记忆

多个高热度 Issue 指向同一目标：

- 让 ChatGPT、Work、Codex 形成连续工程工作区；
- 在 ChatGPT 与本地 Codex 之间进行**双向、可选、可控的长期记忆同步**；
- 支持跨账户团队项目、共享代理上下文和交接。

相关讨论：

- [#61348](https://github.com/openai/codex/issues/61348)
- [#48339](https://github.com/openai/codex/issues/48339)
- [#52511](https://github.com/openai/codex/issues/52511)

### 2. AGENTS.md 模块化、引用展开与来源追踪

社区持续要求：

- `@include` 或 `@file` 引用；
- `AGENTS.local.md` 本地叠加层；
- 对实际进入模型上下文的文件显示来源与 provenance；
- 避免大型项目指令文件难以维护。

相关讨论：

- [#17401](https://github.com/openai/codex/issues/17401)
- [#28739](https://github.com/openai/codex/issues/28739)
- [#6038](https://github.com/openai/codex/issues/6038)

### 3. 桌面端稳定性与跨平台质量

高频问题包括：

- Windows ARM64 启动失败；
- Windows 消息通道崩溃；
- SQLite 只读数据库导致启动失败；
- Linux 全局搜索 404；
- 桌面端反复显示 `Reconnecting 5/5`；
- Windows 更新后丢失 Cloud Computer 入口；
- 内置浏览器控制能力在已有会话中消失。

相关讨论：

- [#63783](https://github.com/openai/codex/issues/63783)
- [#64707](https://github.com/openai/codex/issues/64707)
- [#13971](https://github.com/openai/codex/issues/13971)
- [#64114](https://github.com/openai/codex/issues/64114)
- [#53325](https://github.com/openai/codex/issues/53325)
- [#62673](https://github.com/openai/codex/issues/62673)
- [#62546](https://github.com/openai/codex/issues/62546)

### 4. Computer Use 的资源管理与会话隔离

社区不仅关注视觉操作是否成功，也关注任务结束后的后台资源回收：

- 关闭 ScreenCaptureKit 流；
- 清理悬浮光标；
- 避免旧 GPU/CPU 占用持续存在；
- 明确 Computer Use helper 的最小通知载荷。

相关讨论：

- [#35659](https://github.com/openai/codex/issues/35659)
- [#46847](https://github.com/openai/codex/issues/46847)

### 5. 沙箱与本地开发环境兼容性

开发者希望 Codex 沙箱能够正确访问：

- macOS Metal 设备；
- Windows Docker Desktop named pipe；
- WSL；
- 获得用户批准后需要提升权限的浏览器自动化测试；
- Electron 自动化测试所需的文件系统能力。

相关讨论：

- [#16931](https://github.com/openai/codex/issues/16931)
- [#41415](https://github.com/openai/codex/issues/41415)
- [#49344](https://github.com/openai/codex/issues/49344)

### 6. 配额策略与高峰工作流

除永久取消 5 小时限制外，社区还提出有限额度结转：

- 未使用的 5 小时额度可在重置后有限滚入下一周期；
- 保留周度上限，不要求无限累积；
- 重点解决集中发布、复杂调试等短时高强度场景。

相关讨论：

- [#34035](https://github.com/openai/codex/issues/34035)
- [#56450](https://github.com/openai/codex/issues/56450)

### 7. CLI 可配置性与安全策略

新增诉求包括：

- 在 Unix 上通过 `shell_path` 独立配置 agent shell；
- 减少 C++ ABI 调试过程中安全策略的重复中断；
- 在配置错误后提供更可操作、可恢复的诊断提示。

相关讨论：

- [#65300](https://github.com/openai/codex/issues/65300)
- [#65309](https://github.com/openai/codex/issues/65309)
- [#65018](https://github.com/openai/codex/issues/65018)

---

## 开发者关注点

1. **稳定性优先于新功能。** 桌面端启动崩溃、重连失败、资源未释放等问题，比新增界面能力更直接影响日常可用性。

2. **上下文“可组合、可解释、可继承”成为核心诉求。** AGENTS.md 文件引用、局部覆盖、来源追踪和长期记忆，实际上指向同一套上下文工程需求。

3. **多智能体必须具备清晰的安全隔离。** PR 中加强 session ownership、Guardian 审查、MCP handoff 识别和 token 记账，表明多代理协作正在从功能试验进入安全治理阶段。

4. **Computer Use 需要建立可靠的资源生命周期。** 任务结束不等于副作用结束；采集流、光标覆盖层及 GPU 占用都应纳入统一清理机制。

5. **沙箱仍需贴近真实工程环境。** Metal、Docker、WSL、Electron 和 named pipe 等场景说明，完全隔离并不总是适合复杂本地开发，需要更精细的授权和权限提升机制。

6. **Windows 与 Linux 的非核心路径需要加强回归测试。** ARM64、MSIX 安装、全局搜索、SQLite 权限及重连问题，体现出桌面端在系统、架构和安装方式之间仍存在质量落差。

7. **可观测性需求明显增强。** Guardian token 消耗、请求与响应 ID、失败审查、输入截断、OpenTelemetry 父子链路等需求，指向对代理决策、成本和失败原因的精细化运营。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-03**  
**数据范围：过去 24 小时更新的 Releases、Issues 与 Pull Requests**

## 1. 今日速览

过去 24 小时，Gemini CLI 社区继续围绕**子代理可靠性**展开讨论，关注点集中在任务中断被误报为成功、generalist 代理卡死、浏览器代理配置失效及 Wayland 兼容性等问题。  
与此同时，团队正在推进 `v0.72.1` 补丁版、`v0.73.0-preview.2` 与 nightly 版本，修复范围涵盖 Google Cloud 项目回退、MCP OAuth、Web 搜索超时、工具调用超时和沙箱策略容错。功能侧的明显趋势是：**工具超时控制、代理可观测性、AST 感知检索、持久化任务管理，以及更安全的命令执行机制**。

---

## 2. 版本发布

### `v0.72.0`（稳定版）

- 修复嵌套 `.gitignore` 中 `dir/**` 模式下的否定规则处理。
- 改进 Windows 命令处理逻辑。
- 相关发布记录：[Release v0.72.0](https://github.com/google-gemini/gemini-cli/releases)

### `v0.73.0-preview.2`

- 发布自动化 Changelog。
- 包含 IDE CLI 通信引用等修复。
- 相关 PR：[Changelog for v0.73.0-preview.2 #30580](https://github.com/google-gemini/gemini-cli/pull/30580)

### `v0.73.0-nightly.20261202.ge98c23e8a`

- `core` 与 `cli` 统一支持 `GOOGLE_CLOUD_PROJECT_ID` 回退逻辑。
- ACP 实现 `session/close`，并对外声明相应能力。
- 相关 PR：[版本升级 PR #30578](https://github.com/google-gemini/gemini-cli/pull/30578)

### `v0.72.1` 补丁准备

- 自动 PR 正在向 `v0.72.0` 分支回移修复提交并准备发布 `v0.72.1`。
- 相关 PR：[Prepare v0.72.1 #30593](https://github.com/google-gemini/gemini-cli/pull/30593)

---

## 3. 社区热点 Issues

### 1. 子代理达到 `MAX_TURNS` 后仍被报告为成功

**Issue：** [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)  
`codebase_investigator` 在未完成分析、达到最大轮次时，仍以 `status: success` 和 `Termination Reason: GOAL` 返回，容易让上层代理误判任务已经完成。该问题直接影响自动化流程的可靠性，已有 **14 条评论**，是本期讨论最活跃的议题之一。

### 2. Generalist agent 偶发无限挂起

**Issue：** [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)  
普通任务（例如创建文件夹）转交 generalist agent 后可能长期不返回，需要用户手动取消；显式要求不使用子代理则可规避。该问题获得 **8 条评论和 8 个赞**，说明用户对代理调用路径的稳定性有较强共识。

### 3. 提议引入零依赖操作系统沙箱与执行后意图路由

**Issue：** [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)  
社区希望利用 Gemini 3 对 Bash 和 POSIX 工具链的偏好，提高代码库探索与编辑效率，同时通过沙箱隔离降低命令执行风险。该提案具备 **9 条评论、1 个赞**，体现了“效率优先”与“安全边界”之间的核心张力。

### 4. 评估 AST 感知的文件读取、搜索与代码库映射

**Issue：** [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)  
AST 感知工具可精确读取函数边界、按语法结构搜索，减少无效 token 和工具轮次。社区已有 **7 条评论**，并拆分出 AST 搜索、文件读取及代码映射等专项研究议题，显示其已成为代理效率优化的重要候选方向。

### 5. Gemini 未主动使用自定义 Skills 和子代理

**Issue：** [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)  
用户反馈 CLI 在存在明确相关技能时仍很少主动调用 Skills 或子代理，通常需要人工提示。该问题已有 **7 条评论**，核心诉求是提升代理的自主规划与工具选择能力。

### 6. Browser Agent 未应用 `settings.json` 中的覆盖配置

**Issue：** [#22267](https://github.com/google-gemini/gemini-cli/issues/22267)  
Browser Agent 忽略了全局及项目级 `settings.json` 中的配置，例如 `maxTurns`。Agent 注册表虽读取并合并设置，但子代理执行阶段没有正确应用，影响限额控制和行为一致性，已有 **5 条评论**。

### 7. Browser Agent 在 Wayland 环境下失败

**Issue：** [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)  
浏览器子代理在 Wayland 环境中无法正常运行，并出现以 `GOAL` 结束的失败结果。该问题同时涉及终止状态误报，已有 **4 条评论和 1 个赞**。

### 8. 代理频繁在随机位置创建临时脚本

**Issue：** [#23571](https://github.com/google-gemini/gemini-cli/issues/23571)  
在限制模型仅使用 Shell 的场景中，代理可能在多个目录生成编辑脚本，增加工作区清理和生成干净提交的负担。该问题已有 **4 条评论**，反映出工具权限收敛后仍缺少集中、可追踪的临时文件机制。

### 9. 工具超过 128 个时触发 400 错误

**Issue：** [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)  
当环境中启用的工具数量过多时，Gemini CLI 可能收到 400 错误。用户希望代理能按任务动态缩小工具范围，而不是把所有工具一次性放入请求，目前已有 **3 条评论**。

### 10. 代理应避免破坏性 Git 与资源操作

**Issue：** [#22672](https://github.com/google-gemini/gemini-cli/issues/22672)  
复杂 Git 操作中，模型偶尔会使用 `git reset` 或 `--force`，即使存在更安全的方案。该问题获得 **3 条评论和 1 个赞**，反映出社区对**默认安全策略和可恢复操作**的明确需求。

---

## 4. 重要 PR 进展

### 1. 为单次工具调用增加可配置超时

**PR：** [#30590](https://github.com/google-gemini/gemini-cli/pull/30590)  
新增 `tools.callTimeout` 配置，以秒为单位，默认 `0` 表示关闭。超时后会触发 `AbortSignal`，返回可恢复的 `TOOL_CALL_TIMEOUT` 错误，并尽量保留部分结果，有助于解决代理长期卡死问题。

### 2. 为 Web 搜索增加时限并在中止后停止重试

**PR：** [#30415](https://github.com/google-gemini/gemini-cli/pull/30415)  
针对 `google_web_search` 请求无超时、服务端持续返回可重试错误的问题增加时间限制，并在取消后停止重试。该 PR 已关闭，但相关修复正通过 `v0.72.1` 准备发布。

### 3. WSL2 下支持图片粘贴

**PR：** [#30516](https://github.com/google-gemini/gemini-cli/pull/30516)  
修复 Windows 11、WSL2 Ubuntu 和 WSLg 环境中 `Alt+V` 图片粘贴静默失败的问题，包括 WSLg 剪贴板检测与 BMP 回退支持，属于当前较强的社区贡献型 PR。

### 4. MCP 存储 OAuth 凭据失效时中止动态注册回退

**PR：** [#30592](https://github.com/google-gemini/gemini-cli/pull/30592)  
当 MCP 服务器以 `401` 拒绝已存储的 OAuth 凭据时，不再继续触发 `.well-known` 发现和动态客户端注册，避免无效的 RFC 7591 请求，并清理已撤销凭据。

### 5. 将账户配额通过 ACP `_meta` 传递给客户端

**PR：** [#30584](https://github.com/google-gemini/gemini-cli/pull/30584)  
ACP 客户端现在可以获取 Gemini CLI 已拉取的 Code Assist 账户配额，不再只能依赖 token 数量估算使用情况，改善了 IDE 或其他 ACP 客户端中的额度展示能力。

### 6. 修复损坏沙箱策略文件导致限制丢失

**PR：** [#30579](https://github.com/google-gemini/gemini-cli/pull/30579)  
当 `~/.gemini/policies/sandbox.toml` 无法读取或解析时，不再静默回退到默认策略并丢失 `readonly = true`、`allowOverrides = false` 等操作员限制。这是重要的安全边界修复。

### 7. 修复 `/auth signout` 未清除已保存 API Key

**PR：** [#30585](https://github.com/google-gemini/gemini-cli/pull/30585)  
`/auth signout` 过去只清除 OAuth 凭据，没有清理 `HybridTokenStorage` 中的 Gemini API Key。该 PR 使登出行为与界面承诺一致，避免重新选择 API Key 认证时旧凭据仍被加载。

### 8. 将 `403 CONSUMER_INVALID` 转换为可操作的缺失项目提示

**PR：** [#30509](https://github.com/google-gemini/gemini-cli/pull/30509)  
当请求因缺失或无效的 Google Cloud 项目计费时，CLI 将原本晦涩的 `PERMISSION_DENIED` 信息转换为明确的项目配置提示，减少用户将其误判为认证或配额问题。

### 9. 保留 MCP 嵌入文本资源的 URI 与 MIME 类型

**PR：** [#30550](https://github.com/google-gemini/gemini-cli/pull/30550)  
修复 `transformResourceBlock` 丢弃 `resource.uri` 和 `resource.mimeType` 的问题，并通过轻量级来源头保留资源出处，增强不可信 MCP 内容的安全标记与可追踪性。

### 10. 修复 Claude Hook 触发器迁移后的正则分支

**PR：** [#30523](https://github.com/google-gemini/gemini-cli/pull/30523)  
Claude 的 `SessionStart` matcher 使用 `startup|resume|clear|compact|fork` 形式，而 Gemini CLI 按完整字符串匹配，导致迁移后的 Hook 无法触发。该 PR 在迁移阶段把简单分支拆分为独立字面量条目。

---

## 5. 功能需求趋势

### 子代理可靠性与可观测性

社区最强烈关注子代理的**终止状态准确性、卡死检测、失败上下文和执行轨迹**。代表性需求包括：

- 区分“目标完成”“轮次耗尽”“主动中止”和“异常退出”。
- 在 `/bug` 中包含子代理上下文。
- 通过 `/chat share` 分享子代理轨迹。
- 为代理超时、失败和异常轮次提供可恢复机制。

相关 Issues：  
[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) · [#21409](https://github.com/google-gemini/gemini-cli/issues/21409) · [#21763](https://github.com/google-gemini/gemini-cli/issues/21763) · [#22598](https://github.com/google-gemini/gemini-cli/issues/22598)

### 工具超时、取消与后台任务

新增单工具超时配置与 Web 搜索超时修复表明，社区需求正从“增加更多工具”转向“让工具调用可控”。与此同时，浏览器会话接管、锁恢复、本地代理后台化以及后台输出完整性也在升温。

相关 PRs：  
[#30590](https://github.com/google-gemini/gemini-cli/pull/30590) · [#30415](https://github.com/google-gemini/gemini-cli/pull/30415) · [#30587](https://github.com/google-gemini/gemini-cli/pull/30587)  
相关 Issues：  
[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) · [#22741](https://github.com/google-gemini/gemini-cli/issues/22741)

### AST 感知代码理解与上下文节省

AST 工具被视为减少 token 浪费、缩短探索轮次的重要方案。社区同时提出“Tactful Extraction”，主张以 grep 和局部读取代替整文件灌入上下文。

相关 Issues：  
[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) · [#22746](https://github.com/google-gemini/gemini-cli/issues/22746) · [#22747](https://github.com/google-gemini/gemini-cli/issues/22747) · [#19561](https://github.com/google-gemini/gemini-cli/issues/19561)

### 持久化任务管理

当前 `WriteToDo` 依赖模型上下文，容易出现 context rot、token 成本高及跨会话丢失。社区倾向使用原生文件工具实现持久化 CRUD，并将任务状态保存在工作区文件中。

相关 Issues：  
[#21000](https://github.com/google-gemini/gemini-cli/issues/21000) · [#18836](https://github.com/google-gemini/gemini-cli/issues/18836)

### 安全执行与策略继承

社区关注的不只是“能否执行命令”，还包括：

- 操作员沙箱策略不能因配置损坏而失效。
- 默认避免 `git reset`、`--force` 等破坏性命令。
- 每个工作区可拥有独立策略。
- 临时脚本集中管理，便于清理和审计。
- 工具数量按任务动态裁剪。

相关 PRs：  
[#30579](https://github.com/google-gemini/gemini-cli/pull/30579) · [#30552](https://github.com/google-gemini/gemini-cli/pull/30552)  
相关 Issues：  
[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) · [#18397](https://github.com/google-gemini/gemini-cli/issues/18397) · [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) · [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)

### IDE 与客户端协议集成

ACP 正在增强会话关闭、账户配额和协议兼容性；IDE 侧则持续修复 CLI 通信与 WSL2 跨环境体验。ACP 已逐步补齐标准会话生命周期与客户端元数据能力。

相关 PRs：  
[#30584](https://github.com/google-gemini/gemini-cli/pull/30584) · [#30504](https://github.com/google-gemini/gemini-cli/pull/30504)

---

## 6. 开发者关注点

1. **代理不能“假成功”。** 最大轮次耗尽、中断或无输出时必须明确失败，否则自动化脚本会基于错误结果继续执行。  
2. **任何长任务都应具备超时和取消路径。** 用户对 generalist、浏览器代理和 Web 搜索无限等待的容忍度很低，尤其希望通过 `AbortSignal` 保留可恢复状态和部分结果。  
3. **子代理配置必须真正生效。** `settings.json` 中的 `maxTurns` 等覆盖项未应用，以及符号链接代理无法识别，都会让用户难以预测实际行为。  
4. **代理需要更主动地使用 Skills 和子代理。** 当前行为更依赖提示词，理想状态应由代理根据任务类型自主选择专用能力。  
5. **工具暴露数量需要动态治理。** 工具过多会触发服务端 400，也增加模型选择难度和上下文成本；按任务裁剪工具集是明确需求。  
6. **跨平台兼容性仍是高频痛点。** Wayland、WSL2、Windows 剪贴板和图片粘贴均有待完善。  
7. **安全机制应“默认保守、故障安全”。** 策略文件损坏不能导致只读限制失效，破坏性 Git 命令和临时脚本也需要更明确的治理与清理策略。  
8. **调试与评估仍不够便利。** 子代理上下文缺失、轨迹分享困难、Agent 自我认知不足，均增加了生产环境定位问题和评估代理行为的成本。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报  
**日期：2026-12-03**

## 一、今日速览

过去 24 小时内，Copilot CLI 集中发布了 `v1.0.119` 系列及 `v1.0.120-0`，重点覆盖会话恢复、会话目录切换、Windows 沙箱兼容、插件更新和中断状态展示。社区 Issue 主要聚焦于 MCP 稳定性、权限与沙箱、BYOK 自定义模型、企业认证和遥测计量；其中部分高热度问题已关闭，表明近期修复正在集中落地。\n\n## 二、版本发布

### v1.0.120-0

**新增**
- 扩展授权可选择“一次授权、适用于所有仓库和目录”，或仅适用于当前目录父级下的文件夹。  
  [Release / v1.0.120-0](https://github.com/github/copilot-cli/releases/tag/v1.0.120-0)

**改进**
- 在 `/settings` 中按 `Esc` 时，会等待未完成的编辑保存后再关闭对话框。

**修复**
- 修复 Windows 沙箱环境下部分 `pip` 命令执行异常（原始摘要被截断）。

### v1.0.119 及预发布版本

**新增**
- 支持在设置中启用“更改会话目录”工具，让 Agent 在会话中迁移工具到另一个已存在目录，无需重新加载项目配置。
- 在支持 Program Resume Protocol（OSC 7577）的终端重启后，自动恢复已保存的本地 CLI 会话。
- Assisted Permissions 可对当前会话中仅包含 Copilot 文件工具改动的本地 Git 提交跳过确认。

**修复**
- 修复 `cd` 后读取 `~`、`$_` 或上一目录时取到旧终端目录值的问题。
- `/clear` 或 `/reset` 关闭会话时，不再静默丢失尚未发送的提示词。
- 插件更新会明确报告哪些插件发生更新、哪些已是最新，避免无意义重装。
- Ctrl+C 中断的子 Agent 和工具调用在简洁记录中显示为“已取消”，而非“失败”。
- 模型不可用或提示 Hook 阻止请求后，提示词与回复仍保持独立行展示。
- 提升工作区 MCP Server 与工具的加载可靠性。
- 修复 Windows 沙箱中 `pnpm 12` 安装、`uv tool` 命令及 `dotnet` 构建等待 MSBuild Server 超时的问题。
- 后台 Agent 失败后，Copilot CLI 可自动恢复等待该 Agent 的会话，无需用户再次输入提示词。  
  [Release / v1.0.119](https://github.com/github/copilot-cli/releases/tag/v1.0.119)

## 三、社区热点 Issues

> 以下依据过去 24 小时评论数、影响范围及开发者关注度选取。

1. **后台 Shell 完成通知触发 HTTP 400 `content[].thinking`**
   - 后台命令在新一轮请求中返回完成通知时，模型上下文可能包含非法 `thinking` 字段，导致请求直接失败。
   - Issue 有 **10 条评论**，是本周期讨论最活跃的问题；涉及会话、后台任务与模型请求链路。  
   [Issue #4946](https://github.com/github/copilot-cli/issues/4946)

2. **GHE.com 用户更新失败：凭据所有者未提供 Token**
   - Windows/PowerShell 环境下，企业用户在 `*.ghe.com` 主机更新 CLI 时可能因认证凭据不完整而失败。
   - 累计 **6 条评论**，直接影响企业安装、升级和内部推广。  
   [Issue #5571](https://github.com/github/copilot-cli/issues/5571)

3. **Assisted Permissions 约一小时后停止工作**
   - 自动审批模式运行一段时间后失效，必须新建会话才能恢复。
   - 累计 **6 条评论、1 个点赞**；权限状态可能与会话时长或令牌生命周期有关，对长任务影响明显。  
   [Issue #4764](https://github.com/github/copilot-cli/issues/4764)

4. **Agent Plugins 1.0 忽略 `.instructions.md` 与 `applyTo`**
   - 使用新版插件格式时，CLI 能加载部分 Skills、MCP 和 Agent，却静默忽略规则文件及 `applyTo` 前置元数据。
   - 累计 **6 条评论、2 个点赞**；规则未生效可能让 Agent 在不报错的情况下产生不符合项目预期的行为。  
   [Issue #5440](https://github.com/github/copilot-cli/issues/5440)

5. **macOS 上 Microsoft Entra 登录窗口无法输入或粘贴**
   - `/login` 选择“Your organization (Microsoft Entra)”后，认证窗口虽然显示光标，但键盘输入和 `Cmd+V` 均无效。
   - 累计 **5 条评论**；企业用户只能绕行其他认证方式，影响集中身份登录体验。  
   [Issue #5611](https://github.com/github/copilot-cli/issues/5611)

6. **重复 MCP 发现时，已加载命名空间错误显示“Found 0 tools”**
   - 二次发现可能返回零工具，Agent 因而误判原本可用的 MCP 集成不可用并跳过必要步骤。
   - 累计 **5 条评论、2 个点赞**；问题不仅影响展示，还可能改变 Agent 的执行路径。  
   [Issue #4773](https://github.com/github/copilot-cli/issues/4773)

7. **BYOK 自定义 Provider 被强制使用 `temperature=0`**
   - 对 OpenAI 兼容的自定义推理模型，CLI 固定发送贪心采样参数，可能导致推理退化、上下文溢出后静默挂起。
   - 累计 **5 条评论、1 个点赞**；这是第三方模型接入兼容性的核心问题。  
   [Issue #4950](https://github.com/github/copilot-cli/issues/4950)

8. **自定义 OpenAI 兼容端点收到错误的模型 ID**
   - 即使配置了自定义模型，请求体仍可能发送 `gpt-5.4-nano`，导致会话直接失败。
   - 累计 **5 条评论**；与上一 BYOK 问题共同说明自定义 Provider 适配仍有明显缺口。  
   [Issue #4680](https://github.com/github/copilot-cli/issues/4680)

9. **macOS VPN 重连后，HTTP MCP 初始化无法恢复**
   - 捆绑的 `copilot-runtime` 在 split-DNS 网络恢复后不会重新初始化 MCP；独立 CLI 则可立即重连。
   - 累计 **4 条评论**，Issue 已关闭，表明相关问题已有处理进展。  
   [Issue #5627](https://github.com/github/copilot-cli/issues/5627)

10. **远程 CLI 会话切换卡死，并伴随内存增长与认证日志风暴**
    - 从本地 CLI 切换到另一台机器上的远程会话时，交互界面可能失去响应，本地进程持续增长直至不可用。
    - 累计 **3 条评论、1 个点赞**；问题横跨会话路由、认证和资源管理。  
    [Issue #5577](https://github.com/github/copilot-cli/issues/5577)

## 四、重要 PR 进展

过去 24 小时仅检测到 **1 条更新的 PR**，暂无足够数量筛选 10 个重要 PR。

- **修订 `LICENSE.md`，新增法语版本并更新许可信息**
  - 目标包括补充法语翻译，并按魁北克法律要求调整许可条款内容。
  - 当前状态：**Open**；这是本周期唯一更新的 PR。  
  [PR #5634](https://github.com/github/copilot-cli/pull/5634)

## 五、功能需求趋势

1. **MCP 稳定性与可恢复性**
   - 社区集中反馈 MCP 工具重复发现、临时 `5xx` 后永久失败、VPN 重连不恢复、工作区加载不稳定等问题。
   - 核心诉求是重试与退避机制、网络恢复、清晰的错误归因，以及避免“0 tools”误导 Agent。  
   [Issue #4773](https://github.com/github/copilot-cli/issues/4773) · [Issue #4466](https://github.com/github/copilot-cli/issues/4466) · [Issue #5627](https://github.com/github/copilot-cli/issues/5627)

2. **权限、沙箱与企业安全**
   - 高频需求包括 Assisted Permissions 长时间运行后恢复、Windows 非系统盘目录访问、WSL 调用 VS Code Remote、凭据代理证书兼容，以及向 MCP Server 暴露会话 ID 和有效沙箱策略。  
   [Issue #4764](https://github.com/github/copilot-cli/issues/4764) · [Issue #5207](https://github.com/github/copilot-cli/issues/5207) · [Issue #5193](https://github.com/github/copilot-cli/issues/5193)

3. **BYOK 与新模型兼容**
   - 用户需要正确透传模型名称、采样参数和带 `tool_calls` 的 assistant `content`，尤其关注 Gemini 4 Neon 与本地推理模型接入。
   - 社区期待 CLI 提供更标准的 OpenAI-compatible 行为，而不是覆盖 Provider 特有参数。  
   [Issue #4950](https://github.com/github/copilot-cli/issues/4950) · [Issue #4680](https://github.com/github/copilot-cli/issues/4680) · [Issue #5647](https://github.com/github/copilot-cli/issues/5647)

4. **插件生态与规则系统**
   - `.instructions.md`、`applyTo`、Agent Plugins 1.0 和插件 Agent 选择能力受到关注。
   - 用户还希望 headless resume 正确加载 `--plugin-dir`，并保留 Hook 进度消息的终端颜色。  
   [Issue #5440](https://github.com/github/copilot-cli/issues/5440) · [Issue #5646](https://github.com/github/copilot-cli/issues/5646) · [Issue #5649](https://github.com/github/copilot-cli/issues/5649)

5. **企业认证与身份管理**
   - GHE.com 更新认证和 macOS Microsoft Entra 登录是两个最突出的企业落地障碍。
   - 社区期待身份提供方与企业托管设置在 CLI 中得到一致支持。  
   [Issue #5571](https://github.com/github/copilot-cli/issues/5571) · [Issue #5611](https://github.com/github/copilot-cli/issues/5611)

6. **OpenTelemetry 与用量计量**
   - 新 Issue 指出子 Agent 未被纳入 `nano_aiu` 和 Token 总量，短会话退出时指标可能丢失，且托管配置尚不支持 delta temporality。
   - 这些问题直接影响企业 AI 额度核算、预算治理和合规审计。  
   [Issue #5650](https://github.com/github/copilot-cli/issues/5650) · [Issue #5648](https://github.com/github/copilot-cli/issues/5648) · [Issue #5642](https://github.com/github/copilot-cli/issues/5642)

7. **跨平台与终端体验**
   - Windows 沙箱、`pnpm`、`uv`、`dotnet`，以及 WSL、Kitty 图形协议和终端时间线渲染均有反馈。
   - 开发者期望 CLI 在不同平台上的行为更一致，并提供更稳定的终端输出。  
   [Issue #5207](https://github.com/github/copilot-cli/issues/5207) · [Issue #5643](https://github.com/github/copilot-cli/issues/5643) · [Issue #5641](https://github.com/github/copilot-cli/issues/5641)

## 六、开发者关注点

- **稳定性优先于新功能**：MCP 断线恢复、权限状态失效、会话切换卡死和后台任务协议错误，都可能直接中断长任务。
- **企业环境必须可用**：GHE.com、Entra、托管遥测、OTLP 指标和 AI 用量核算，是团队规模化采用的主要门槛。
- **BYOK 不能被 CLI“代为优化”**：模型 ID、温度、采样参数及多模态消息历史应忠实透传，以兼容 Gemini、本地推理模型和其他 OpenAI-compatible 服务。
- **插件规则需要可观察、可诊断**：静默忽略 `.instructions.md` 或 `applyTo` 比直接报错更难排查；插件更新也应明确说明变更对象。
- **跨平台一致性仍不足**：Windows 沙箱与非系统盘、WSL、macOS VPN、Kitty 图片渲染等问题覆盖多个开发环境。
- **沙箱需要兼顾隔离与可操作性**：用户希望在保留凭据隔离的同时，支持非系统盘、VS Code Remote、严格 TLS 校验及可被 MCP Server 查询的会话策略。
- **计划模式需要临时分析空间**：只读任务若必须生成临时文件便无法继续，表明当前 Plan Mode 权限模型仍偏僵化。  
  [Issue #5645](https://github.com/github/copilot-cli/issues/5645)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-03

## 1. 今日速览

过去 24 小时没有新版本发布，社区主要围绕 **桌面端稳定性、MCP 工具注册、会话与插件扩展能力** 展开讨论。值得注意的是，多项 Issue 已有对应修复 PR：CLI API 流式输出、MCP 会话过期重试、符号链接路径解析，以及服务端插件无法回复表单等。

与此同时，免费额度、订阅可用性、启动性能和 fanout 无界递归等问题仍受到较多关注，部分已关闭的 Issue 反映出维护团队正在进行分诊或集中修复。

---

## 3. 社区热点 Issues

### 1. 免费额度问题统一反馈入口

- **Issue**：[ #59387 — Free tier issues: read this first, then post your report here ](https://github.com/anomalyco/opencode/issues/59387)
- **重要性**：免费额度耗尽提示、每日消息额度未重置、桌面端额度异常等问题集中到同一入口，便于维护团队追踪免费套餐限制和服务状态。
- **社区反应**：累计 **434 条评论、32 个赞**，是本期关注度最高的问题，说明免费层体验仍是用户最集中的痛点之一。

### 2. Windows 桌面端 MCP 已连接但工具未注册

- **Issue**：[ #67415 — MCP connected with 3 tools, but tools are not registered ](https://github.com/anomalyco/opencode/issues/67415)
- **重要性**：MCP 服务端显示已连接、工具数量也正确，但 OpenCode 会话中调用时出现 `Unknown tool`，直接影响外部工具接入。
- **社区反应**：**11 条评论**。问题集中出现在 Windows 11、OpenCode 2.4.3、Unreal Engine MCP 和 Streamable HTTP 场景。

### 3. Ollama 覆盖用户配置的上下文长度

- **Issue**：[ #63899 — Ollama provider overrides user-configured limit.context ](https://github.com/anomalyco/opencode/issues/63899)
- **重要性**：用户设置的 `limit.context` 会被 GGUF 元数据中的 `context_length` 覆盖，可能导致上下文压缩逻辑异常，影响长会话和受限上下文模型。
- **社区反应**：**6 条评论**，属于模型提供商集成与上下文管理之间的关键兼容性问题。

### 4. 服务端插件缺少表单回复能力

- **Issue**：[ #51108 — Server plugins can't reply to forms ](https://github.com/anomalyco/opencode/issues/51108)
- **重要性**：插件上下文提供权限回复接口，却没有提交表单会话的能力，限制了服务端插件实现交互式工作流。
- **社区反应**：**5 条评论、1 个赞**；已有 PR #67863 尝试补齐该能力。

### 5. fanout 子会话可递归调用自身

- **Issue**：[ #67820 — Children can re-invoke the fanout tool ](https://github.com/anomalyco/opencode/issues/67820)
- **重要性**：子代理可再次调用 fanout，形成无限自生成会话链；问题持续约 19 小时且可跨服务重启存在，涉及资源失控和递归防护。
- **社区反应**：**3 条评论**，Issue 刚创建即受到关注，属于高优先级安全与稳定性风险。

### 6. 桌面端停止生成后提示词恢复延迟

- **Issue**：[ #67809 — Stop takes about a second to put the prompt back in the composer ](https://github.com/anomalyco/opencode/issues/67809)
- **重要性**：按 Escape 或 Stop 后，输入内容需要约一秒才回到编辑框，破坏对话节奏，属于高频桌面交互体验问题。
- **社区反应**：**5 条评论**，虽然问题规模不大，但用户感知直接。

### 7. Windows 远程清理命令可能错误作用于盘符根目录

- **Issue**：[ #65495 — Guard remote recursive cleanup over SSH when PowerShell quoting introduces a drive-root operand ](https://github.com/anomalyco/opencode/issues/65495)
- **重要性**：PowerShell 引号与 SSH 命令组合可能将路径解析为盘符根节点，扩大递归删除范围，涉及数据安全。
- **社区反应**：**4 条评论**。社区重点关注代理生成破坏性命令时的防护边界。

### 8. macOS 文件监听器持续订阅/取消导致高 CPU

- **Issue**：[ #53811 — Watcher subscribes/unsubscribes skill directories in a tight loop ](https://github.com/anomalyco/opencode/issues/53811)
- **重要性**：原生文件监听后端进入自维持循环，可占用一个核心及 250%–320% CPU，直接影响 `opencode serve` 的稳定性和资源使用。
- **社区反应**：**4 条评论、1 个赞**，已被标记为可复现问题。

### 9. `opencode run` 每次启动完整 MCP 与插件栈

- **Issue**：[ #67389 — Add a minimal one-shot mode ](https://github.com/anomalyco/opencode/issues/67389)
- **重要性**：一次性无头代理继承父进程完整环境，每次都拉起全部 MCP 服务和插件；批量并发时可能产生大量额外进程。
- **社区反应**：**3 条评论**，体现了开发者在自动化、CI 和并发代理场景中对轻量启动模式的强烈需求。

### 10. 桌面端问题浮层丢失换行与 Markdown

- **Issue**：[ #67832 — Question dock drops line breaks and markdown ](https://github.com/anomalyco/opencode/issues/67832)
- **重要性**：问题文本被压缩为单一段落，列表无法按结构展示，影响用户阅读审批问题和复杂提示。
- **社区反应**：**3 条评论**；另有 MCP elicitation 消息同样丢失换行的相关报告（[#60282](https://github.com/anomalyco/opencode/issues/60282)），说明文本渲染问题具有共性。

---

## 4. 重要 PR 进展

### 1. 服务端插件开放 Session Forms

- **PR**：[ #67863 — feat(plugin): expose session forms to server plugins ](https://github.com/anomalyco/opencode/pull/67863)
- **进展**：向服务端插件暴露会话表单能力，使插件能够主动发起并完成表单交互。
- **关联**：对应 Issue [#51108](https://github.com/anomalyco/opencode/issues/51108)。

### 2. CLI API 改为流式输出响应体

- **PR**：[ #67856 — fix(cli): stream response bodies in opencode api ](https://github.com/anomalyco/opencode/pull/67856)
- **进展**：不再等待完整响应后再输出，使 `/api/event` 等长连接或无限响应能够实时显示。
- **关联**：对应 Issue [#67854](https://github.com/anomalyco/opencode/issues/67854)。

### 3. 修复会话移动时符号链接未解析

- **PR**：[ #67847 — fix(core): resolve symlinks in session move destinations ](https://github.com/anomalyco/opencode/pull/67847)
- **进展**：目标路径解析时处理符号链接，避免生成逃逸真实项目根目录的 `subpath`。
- **关联**：对应 Issue [#67846](https://github.com/anomalyco/opencode/issues/67846)。

### 4. MCP 会话过期后重试在途调用

- **PR**：[ #67852 — fix(core): retry in-flight MCP calls aborted by session-expiry reconnect ](https://github.com/anomalyco/opencode/pull/67852)
- **进展**：旧版 HTTP MCP 会话过期并触发重连时，对因客户端关闭而失败的其他在途调用进行重试，减少并发请求丢失。

### 5. 新增实验性审批与保存策略

- **PR**：[ #67687 — feat(core): add experimental approval and save policies ](https://github.com/anomalyco/opencode/pull/67687)
- **进展**：在保持 `ConfigPolicy.Effect` 为 `allow | deny` 的前提下，新增每次工具调用重新决策及管理审批保存的实验策略。

### 6. Goal 支持排队并自动启动下一目标

- **PR**：[ #67643 — feat(goal): queue goals and start the next when one is met ](https://github.com/anomalyco/opencode/pull/67643)
- **进展**：将 `/goal` 从单目标覆盖模式改为任务队列，当前目标完成后自动进入下一项，适合长流程自动执行。

### 7. Code Mode Shell 工具支持持久化

- **PR**：[ #67648 — feat(core): make Code Mode shell tool durable ](https://github.com/anomalyco/opencode/pull/67648)
- **进展**：扩展工具注册与运行时接口，为 Code Mode 内置 Shell 工具加入 durable 能力，支持启动、等待和取消等生命周期操作。

### 8. 使用持久化“门铃”重构会话唤醒状态

- **PR**：[ #67630 — refactor(core): replace split session wake state with durable doorbell ](https://github.com/anomalyco/opencode/pull/67630)
- **进展**：将分散在多个组件中的会话唤醒判断整合为统一、持久化的状态机制，降低并发调度复杂度。

### 9. TUI 动态重载快捷键

- **PR**：[ #66127 — fix(tui): reload textarea keybindings live ](https://github.com/anomalyco/opencode/pull/66127)
- **进展**：TUI 启动后修改 `cli.json` 时，可实时更新文本框快捷键，无需重启或替换当前编辑器。
- **关联**：对应 Issue [#64415](https://github.com/anomalyco/opencode/issues/64415)。

### 10. 桌面端支持关闭到托盘

- **PR**：[ #66784 — feat(desktop): add configurable close-to-tray behavior ](https://github.com/anomalyco/opencode/pull/66784)
- **进展**：Windows 和 Linux 可选择每次询问、隐藏到托盘或退出；隐藏后可从托盘菜单恢复，适合后台持续运行。

---

## 5. 功能需求趋势

### 语音与多语言输入

社区希望补齐桌面及移动端语音能力：

- 桌面端增加 Voice/Speech Input：[ #33300 ](https://github.com/anomalyco/opencode/issues/33300)
- Android 听写增加语言选择或遵循设备语言：[ #67819 ](https://github.com/anomalyco/opencode/issues/67819)

这类需求正从“能否录音输入”扩展到“非英语语言的可靠转写”。

### 模型与提供商兼容

- Ollama 上下文配置需要尊重用户覆盖：[ #63899 ](https://github.com/anomalyco/opencode/issues/63899)
- SAP AI Provider 包名兼容性修复正在双线推进：[ #67848 ](https://github.com/anomalyco/opencode/pull/67848)、[#67849](https://github.com/anomalyco/opencode/pull/67849)
- Google AI Ultra 与 Gemini API Key 已补充文档：[ #67859 ](https://github.com/anomalyco/opencode/pull/67859)
- QVAC 本地模型提供商配置文档持续补充：[ #61613 ](https://github.com/anomalyco/opencode/pull/61613)

用户对模型接入的关注点已从“能否调用”转向 **包名兼容、上下文限制、成本选择和配置一致性**。

### 桌面端交互与平台能力

高频方向包括：

- 在 Plan 与 Build 之间保留标签页模型：[ #54375 ](https://github.com/anomalyco/opencode/issues/54375)
- Windows 关闭到托盘的可配置行为：[ #66784 ](https://github.com/anomalyco/opencode/pull/66784)
- 修复问题浮层的换行和 Markdown：[ #67832 ](https://github.com/anomalyco/opencode/issues/67832)
- 修复停止生成后输入框恢复延迟：[ #67809 ](https://github.com/anomalyco/opencode/issues/67809)

整体诉求是让桌面应用更接近成熟 IDE：状态稳定、交互即时、文本结构可靠，并支持后台运行。

### 会话编排与插件扩展

- Goal 从单目标覆盖升级为队列执行：[ #67643 ](https://github.com/anomalyco/opencode/pull/67643)
- 服务端插件获得表单交互能力：[ #67863 ](https://github.com/anomalyco/opencode/pull/67863)
- 内置重试耗尽后调用 `session.retry` Hook：[ #54862 ](https://github.com/anomalyco/opencode/issues/54862)

开发者希望 OpenCode 的会话、目标和审批流程能够通过插件 API 编排，而不仅依赖内置 UI。

### 轻量与高性能运行模式

- 一次性 `opencode run` 不应加载完整 MCP/插件栈：[ #67389 ](https://github.com/anomalyco/opencode/issues/67389)
- macOS 文件监听器需避免高 CPU 循环：[ #53811 ](https://github.com/anomalyco/opencode/issues/53811)
- 多个启动缓慢问题虽已关闭，仍反映启动性能是长期痛点：[ #22227 ](https://github.com/anomalyco/opencode/issues/22227)、[#41477](https://github.com/anomalyco/opencode/issues/41477)

自动化、无头和并发场景尤其关注 **启动时间、进程数量与资源占用**。

---

## 6. 开发者关注点

1. **免费额度与计费可用性**  
   免费消息额度耗尽、额度未重置以及付费后仍无法使用等问题持续出现。相关反馈已明显从单点故障升级为产品信任问题。

2. **MCP 集成的“已连接但不可调用”**  
   用户不仅关心连接状态，更需要工具发现、注册、调用、审批和重连形成完整闭环。并发 MCP 调用在会话过期重连时的可靠性尤其值得关注。

3. **长上下文与压缩策略**  
   Ollama 上下文覆盖问题直接影响模型可用长度。开发者希望提供商元数据、用户配置和自动压缩逻辑之间有清晰、可预测的优先级。

4. **代理执行的安全边界**  
   fanout 无限递归和 SSH 远程递归清理表明，除了限制破坏性命令，还需要防止子代理重复触发自身、跨项目路径逃逸及错误扩大操作范围。

5. **自动化运行的成本**  
   批量启动 `opencode run` 时，每个子进程都初始化 MCP 和插件，可能导致进程爆炸。开发者期待类似 `--minimal` 或一次性模式的轻量化入口。

6. **插件无法完整参与交互流程**  
   Session Forms 能力开放后，服务端插件将能构建更完整的交互式 Agent 工作流；但这也要求表单提交、权限回复和会话状态保持稳定一致。

7. **桌面端基础体验仍需打磨**  
   启动慢、停止后输入框恢复慢、问题文本丢换行、侧栏无法打开等问题会直接影响日常使用频率。成熟度提升不仅依赖新能力，也依赖细节回归。

8. **流式接口与实时可观测性**  
   CLI API 改为流式输出是典型改进方向。开发者希望日志、事件订阅和调试命令都能实时反馈，而不是等待完整响应。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-12-03

## 1. 今日速览

过去 24 小时，jcode 发布 **v1.4.0**，重点完成 Antigravity 官方 ACP 集成，并加入图片附件、会话持久恢复及 Codemode 调用展示优化。  
社区焦点集中在 **ACP 稳定性、长会话恢复、Swarm/后台任务管理、浏览器安全隔离与账户身份绑定**；过去 24 小时共更新 16 个 Issue、50 个 PR，开发节奏密集。

---

## 2. 版本发布

### v1.4.0：ACP 图片、更快启动与可靠恢复

- **Antigravity 接入**
  - 通过官方 ACP 集成完成连接与登录。
- **ACP 会话能力**
  - 支持图片附件。
  - 支持持久化会话恢复。
- **界面与交互**
  - Codemode 工具调用以更紧凑的形式展示进度和结果。

> Release：[v1.4.0](https://github.com/1jehuang/jcode/releases/tag/v1.4.0)

### v1.3.0：Serverless HTTPS TUI、BYOK Vault 与多平台发布

- 新增 `jcode --serverless`，通过 HTTPS `/v1/auth/exchange` 连接，无需 SSH。
- 支持 BYOK OAuth 导入。
- 提供实时 BYOK Vault 标签页和 Dashboard 状态展示。
- 扩展多平台发布能力。

> Release：[v1.3.0](https://github.com/1jehuang/jcode/releases/tag/v1.3.0)

### v1.3.1 / v1.3.2

- v1.3.1 通过官方 ACP runtime 委派 Antigravity 任务。
- v1.3.2 调整 GPT 前沿模型的 fallback 排序，优先采用已发现的较新模型。

> Releases：[v1.3.1](https://github.com/1jehuang/jcode/releases/tag/v1.3.1) · [v1.3.2](https://github.com/1jehuang/jcode/releases/tag/v1.3.2)

---

## 3. 社区热点 Issues

### 1. Antigravity 模型在 v1.4.0 后无法使用

用户升级至 v1.4.0 后无法以 Antigravity 作为 provider，直接暴露了新版本 ACP 接入链路的兼容性问题。Issue 尚无评论和点赞，属于发布后需要优先跟踪的回归信号。

> [#2516 Antigravity models are not working](https://github.com/1jehuang/jcode/issues/2516)

### 2. 大型会话恢复超过 256 MiB 协议限制并静默退出

`jcode --resume <id>` 加载大型会话时，服务端将完整历史作为单帧发送，超过客户端协议上限；客户端随后停止重连并静默退出。该问题同时影响可靠性、可观测性和大型自动化会话的可用性。

> [#2515 Resume of large session exits silently: history frame exceeds 256 MiB protocol limit](https://github.com/1jehuang/jcode/issues/2515)

### 3. macOS 浏览器命令可能作用于错误浏览器或页面

显式 macOS 浏览器请求可能接收其他 Chromium 浏览器桥接层的回复，继承的 session/endpoint 环境变量也可能将页面操作重定向。Safari 还需要带会话归属的原生 handle，以避免跨窗口、跨标签页误操作。

> [#2512 Keep macOS browser commands scoped to the selected browser and owned pages](https://github.com/1jehuang/jcode/issues/2512)

### 4. Swarm 状态报告在重启后丢失

仅包含状态或空白内容的报告，以及与既有内容重复的报告，会被确认却未写入 checkpoint，导致重启后成员与协调器状态丢失。对无 todo plan 的 Swarm 尤其明显，属于持久化一致性问题。

> [#2508 Status-only and unchanged swarm reports disappear after restart](https://github.com/1jehuang/jcode/issues/2508)

### 5. TUI 缺少后台任务和托管 Agent 的可交互入口

当前 TUI 只显示紧凑的后台任务计数，用户无法查看 shell/Agent、近期输出、停止任务或安全跳转。Issue 提议增加 `/tasks` 和任务 pill 交互，是提升 Agent 可观测性的核心需求。

> [#2501 Expose observed background tasks and managed agents in an interactive TUI dialog](https://github.com/1jehuang/jcode/issues/2501)

### 6. 禁用自动重载后，客户端仍可能触发共享服务重载

带 `JCODE_RESUMING` 或 `JCODE_RELOAD_FAST_START` 的恢复客户端仍继承共享服务自动重载策略；History 的身份延迟与更新队列也忽略 `auto_server_reload=false`。该问题会破坏用户对重载策略的控制。

> [#2500 TUI handoff and disabled auto-reload policy still schedule shared daemon reloads](https://github.com/1jehuang/jcode/issues/2500)

### 7. 远程 review/judge 未遵循服务端模型默认值

远程 review、autoreview、judge 和 autojudge 命令可能使用请求端笔记本的模型默认值，并覆盖服务端刚确认的角色配置。问题涉及多端模型路由一致性，也会影响持久化 session 中的模型固定设置。

> [#2499 Honor server feedback defaults in remote review and judge splits](https://github.com/1jehuang/jcode/issues/2499)

### 8. Swarm 工具摘要遗漏未加载或更新的持久化历史

摘要目前只读取内存中的 Agent，未加载成员会显示为空；已恢复但空闲的 Agent 也可能落后于持久化 transcript。修复需要兼顾同 Swarm 授权、托管 Agent 的 busy 状态，以及更新的持久历史。

> [#2497 Swarm tool summaries omit unloaded or newer persisted history](https://github.com/1jehuang/jcode/issues/2497)

### 9. 认证代理的 Vault credential 接口未绑定 Provider

租户 grant 绑定了 `(tenant, provider, exp)`，通用代理也会拒绝冲突的 `X-Jcode-Provider`，但 `GET /v1/vault/credential` 未执行同等校验，存在跨 Provider 凭据获取风险，安全性优先级较高。

> [#2482 auth proxy /v1/vault/credential honors caller-supplied X-Jcode-Provider](https://github.com/1jehuang/jcode/issues/2482)

### 10. 交接到后台的 Bash 任务错误报告为成功退出

前台 Bash 超过自动交接预算后转为后台任务，即使最终以非零状态退出，任务仍被记录为 `Completed` 且退出码为 0。这会造成自动化系统误判执行成功，属于结果正确性问题。

> [#2481 Handed-off Bash tasks report success after a nonzero exit](https://github.com/1jehuang/jcode/issues/2481)

---

## 4. 重要 PR 进展

### 1. 支持从 checkpoint 恢复会话与文件状态

新增不可变 session checkpoint，让用户不仅能截断对话，还能选择持久化节点，并恢复该提示之后被修改的文件。同时处理 provider 历史、过期 continuation、草稿和附件等状态。

> [#2520 feat(session): restore conversation and files from checkpoints](https://github.com/1jehuang/jcode/pull/2520)

### 2. 增加 `/plugin` 插件目录管理界面

在共享对话框中加入 Discover、Installed、Marketplaces 和 Errors 标签，支持搜索、滚动诊断、按 scope 安装及卸载确认，补齐 TUI 对本地插件市场注册表的交互能力。

> [#2518 feat(tui): manage scoped plugin catalogs in the shared dialog](https://github.com/1jehuang/jcode/pull/2518)

### 3. 窗口账户选择与全局默认账户解耦

切换 Claude 或 OpenAI 账户不再直接改写共享默认项；每个窗口可选择“跟随默认”或固定账户，并在请求、刷新、模型切换及子会话中保留范围。

> [#2517 feat(accounts): keep window choices separate from saved defaults](https://github.com/1jehuang/jcode/pull/2517)

### 4. macOS 浏览器目标证明与 Safari 会话支持

显式浏览器请求会校验目标 native-host 进程和监听器，绑定正确页面及 session handle，并新增 session-owned Safari 后端，降低跨浏览器和跨标签页误操作风险。

> [#2513 feat(browser): attest macOS targets and add owned Safari sessions](https://github.com/1jehuang/jcode/pull/2513)

### 5. 新增 `/tasks` 后台任务检查与停止能力

为 shell 和托管 Agent 提供列表/详情对话框、近期输出、运行时间、状态及停止操作；用户也可从空输入框中的任务 pill 进入详情。

> [#2503 feat(tui): inspect and stop owned work in a Tasks dialog](https://github.com/1jehuang/jcode/pull/2503)

### 6. 在 resume 中列出并搜索 OpenCode SQLite 会话

支持读取 OpenCode 当前的 `opencode.db`，提供会话预览和全历史搜索；数据库 ID 优先于旧 JSON 存储，并识别仅存在于数据库中的历史。

> [#2505 feat(tui): list and search OpenCode SQLite sessions in resume](https://github.com/1jehuang/jcode/pull/2505)

### 7. SSH 客户端可在远端配置 Agent 模型

解除 SSH 会话中 `/agents` picker 的限制，通过 `SetAgentModel` 使用主机侧 session/global 配置，并支持 Ctrl+G 切换作用域、继承及指定模型。

> [#2504 feat(tui): configure host agent models from connected SSH clients](https://github.com/1jehuang/jcode/pull/2504)

### 8. Swarm 摘要读取持久化成员状态

修复未加载成员显示为空、恢复后空闲 Agent 落后于 transcript 的问题。实现包含同 Swarm 授权、在 I/O 前释放 registry guard，以及选择更新的持久历史。

> [#2509 fix(swarm): read durable summaries for unloaded or stale members](https://github.com/1jehuang/jcode/pull/2509)

### 9. 远程 review/judge 使用服务端反馈模型配置

通过 `Split.feedback_role` 传递 review/autoreview/judge/autojudge 角色，并由服务端结合父会话固定模型和最新设置选择子模型，避免请求端默认配置覆盖服务端策略。

> [#2506 fix(server): honor feedback models in remote review and judge splits](https://github.com/1jehuang/jcode/pull/2506)

### 10. 跨客户端保留 OAuth 账户身份

保存的 OAuth 路由将绑定更稳定的账户身份，避免删除、替换或重命名账户标签后，恢复会话或 fork 误选其他登录；当绑定订阅不可用时，改为 fail closed，避免错误消耗平台 API key。

> [#2407 fix(auth): preserve saved account identity across sessions and forks](https://github.com/1jehuang/jcode/pull/2407)

---

## 5. 功能需求趋势

### 1. ACP 与新模型集成成为首要方向

Antigravity 官方 ACP 接入、ACP 图片和持久会话恢复是本轮版本核心；与此同时，Antigravity 升级后不可用的问题表明，新集成仍需要更完善的兼容性验证和回归测试。

相关链接：

- [v1.4.0](https://github.com/1jehuang/jcode/releases/tag/v1.4.0)
- [#2516](https://github.com/1jehuang/jcode/issues/2516)
- [#2515](https://github.com/1jehuang/jcode/issues/2515)
- [#2476](https://github.com/1jehuang/jcode/issues/2476)

### 2. Agent 与 Swarm 管理走向产品化

需求不再局限于“能运行”，而是转向任务列表、输出检查、停止操作、成员钻取、返回路径、持久状态及跨重启恢复。Swarm 的授权边界和持久化一致性是当前高频主题。

相关链接：

- [#2501](https://github.com/1jehuang/jcode/issues/2501)
- [#2485](https://github.com/1jehuang/jcode/issues/2485)
- [#2484](https://github.com/1jehuang/jcode/issues/2484)
- [#2508](https://github.com/1jehuang/jcode/issues/2508)
- [#2497](https://github.com/1jehuang/jcode/issues/2497)

### 3. 会话恢复与持久化能力持续增强

社区希望恢复的不只是对话，还包括文件状态、附件、草稿、Swarm 成员报告和 provider 历史。大型会话还需解决 256 MiB 帧限制、分块传输和恢复失败时的可见错误。

相关链接：

- [#2515](https://github.com/1jehuang/jcode/issues/2515)
- [#2520](https://github.com/1jehuang/jcode/pull/2520)
- [#2508](https://github.com/1jehuang/jcode/issues/2508)
- [#2514](https://github.com/1jehuang/jcode/pull/2514)

### 4. 浏览器自动化强调安全隔离

需求包括浏览器进程证明、端口校验、session-owned handle、Safari 原生后端，以及严格限定命令只能操作选定浏览器和自有页面。这反映出浏览器 Agent 正从功能可用性转向安全可控。

相关链接：

- [#2512](https://github.com/1jehuang/jcode/issues/2512)
- [#2513](https://github.com/1jehuang/jcode/pull/2513)

### 5. 账户、凭据和多端模型路由一致性增强

需求集中于按窗口固定账户、保留 OAuth 身份、服务端角色模型优先、SSH 客户端配置远端 Agent，以及凭据接口严格绑定 Provider。

相关链接：

- [#2517](https://github.com/1jehuang/jcode/pull/2517)
- [#2407](https://github.com/1jehuang/jcode/pull/2407)
- [#2499](https://github.com/1jehuang/jcode/issues/2499)
- [#2492](https://github.com/1jehuang/jcode/issues/2492)
- [#2482](https://github.com/1jehuang/jcode/issues/2482)

### 6. 迁移兼容与可扩展协议

OpenCode SQLite 历史导入与统一搜索反映出跨工具迁移需求；session-owned MCP channel notifications 则说明用户希望 MCP 扩展能进入会话级实时交互，而不仅是暴露工具列表。

相关链接：

- [#2505](https://github.com/1jehuang/jcode/pull/2505)
- [#2350](https://github.com/1jehuang/jcode/pull/2350)
- [#2356](https://github.com/1jehuang/jcode/pull/2356)
- [#2476](https://github.com/1jehuang/jcode/issues/2476)

---

## 6. 开发者关注点

- **错误不能被静默吞掉**：大型会话恢复无提示退出、后台 Bash 非零退出却报告成功，均会直接破坏自动化判断。建议优先补充明确错误码、失败原因和可重试路径。
- **任务状态必须与真实执行结果一致**：handoff 后的退出码、实时输出和完成状态需要以底层 shell 结果为准。
- **持久化不应遗漏“看似无变化”的数据**：空白状态报告和重复报告也应在 checkpoint 中得到确认，避免重启后状态回退。
- **恢复大型会话需要分片或流式传输**：单帧发送完整历史不适合重度用户，应考虑 256 MiB 上限内的分页、增量加载与断点续传。
- **多窗口与远程运行必须保持配置作用域清晰**：窗口级账户、远端 Agent 模型、服务端 review/judge 默认值都应遵循明确优先级，避免客户端配置反向覆盖服务器策略。
- **浏览器与凭据操作需要 fail closed**：目标证明、handle 归属、Provider grant 校验应采用默认拒绝策略，防止跨浏览器、跨标签页或跨 Provider 泄露。
- **测试隔离仍是高频工程问题**：多个 TUI PR 集中处理环境变量、`JCODE_HOME`、终端 glyph、动画配置和本地构建时间戳造成的竞态，说明异步 TUI 测试稳定性已成为重要维护成本。
- **工具参数错误需要更友好的反馈**：`todo` 与 `edit` 的参数校验错误被高频模型触发，建议在错误消息中直接给出已填好的正确示例，降低大规模自动化中的无效重试。相关 Issue：[#2494](https://github.com/1jehuang/jcode/issues/2494)。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# pi 社区动态日报｜2026-12-03

## 今日速览

过去 24 小时无新版本发布，但社区集中讨论了 **长上下文压缩失稳**、**子代理与虚拟模型状态冲突**、**macOS 超时与睡眠后的请求挂起** 等稳定性问题。与此同时，Provider 扩展、压缩缓存复用、Skills 文档与 MCP 登录体验成为开发改进重点，并完成了 `cross-spawn` 关键安全漏洞升级。

---

## 社区热点 Issues

### 1. [#12572 — Compaction 在字符型 token 估算偏低时永久失败](https://github.com/earendil-works/pi/issues/12572)
在大 `maxTokens` 与 CJK 对话组合下，字符级 token 估算可能低估输入长度，导致压缩请求超过模型上下文上限并返回 400；失败后自动压缩持续不可用，属于高影响的长会话可靠性问题。

### 2. [#12686 — 1M 上下文模型压缩摘要触发 context-length 400](https://github.com/earendil-works/pi/issues/12686)
同类压缩问题再次出现：实际请求 token 超过模型限制，而估算结果仍偏低，最终使会话无法完成自动压缩、后续提示也无法正常发送，说明当前 token 估算与压缩保护机制需要统一修正。

### 3. [#12770 — 共享 ModelRuntime 导致虚拟模型注册失效](https://github.com/earendil-works/pi/issues/12770)
子代理与父代理共享 `ModelRuntime`，扩展重复加载并注册虚拟模型时会覆盖父代理中的注册，最终报 `extension ctx is stale`。这对模型别名、路由扩展和多代理工作流影响明显。

### 4. [#4180 — 终端中的 URL 与 Markdown 链接不可点击](https://github.com/earendil-works/pi/issues/4180)
该问题获得 24 条评论，是本期最活跃 Issue。报告称更新后终端的 alternate term mode 令完整 URL 和 Markdown 链接失去可点击能力，反映 TUI 交互兼容与链接显示存在回归。

### 5. [#11026 — pi-durable 支持永久删除会话](https://github.com/earendil-works/pi/issues/11026)
社区希望提供 `harness.deleteConversation(id, ctx)`，在运行中拒绝删除或先中止任务，并清理 entries、文档、收件箱和调度器状态。Issue 获得 9 个赞，说明持久化数据的生命周期管理是 durable 模式的重要需求。

### 6. [#10797 — macOS bash 超时遗留 Playwright Chrome 进程](https://github.com/earendil-works/pi/issues/10797)
工具超时后，macOS 上可能留下 detached process group 中的 Chrome 进程；该问题已在 `pi -ne` 及 Paseo 环境中复现，属于进程清理和资源泄漏风险。

### 7. [#12664 — 压缩摘要复用缓存的 prompt prefix](https://github.com/earendil-works/pi/issues/12664)
当前压缩流程会完全重建摘要请求，无法复用 system prompt、tools 与 sessionId 对应的缓存前缀。复用缓存有望降低压缩延迟和成本，是长上下文场景的重要性能诉求。

### 8. [#12648 — pi-env 静默 watchdog 早于 daemon hello 触发](https://github.com/earendil-works/pi/issues/12648)
连接在 session 创建时即启动 30 秒静默检查，但 daemon 的 `hello` 最长允许 60 秒；启动稍慢的 daemon 会被误判超时，反映超时状态机存在时序不一致。

### 9. [#12779 — pi-durable 缺少认证时返回误导性错误](https://github.com/earendil-works/pi/issues/12779)
用户已配置 Radius provider，却收到“Provider is not configured”错误，实际原因是缺少 API key。更准确的错误信息应区分 provider 未配置与凭据缺失。

### 10. [#12680 — 并行读取图片时 read 永久挂起](https://github.com/earendil-works/pi/issues/12680)
并行执行 3–5 个 PNG 读取时，图像 resize worker 偶尔失去响应，工具调用不返回也不报错，导致整个 turn 无限挂起。该问题涉及图片处理并发安全和 worker 故障恢复。

---

## 重要 PR 进展

### 1. [#12780 — 升级 cross-spawn 至 7.1.2，修复关键安全漏洞](https://github.com/earendil-works/pi/pull/12780)
修复 `GHSA-ghv9-86vm-4v8m`：Windows 下通过 `cmd.exe` 启动批处理文件可能遭受命令注入。原版本被精确锁定为 7.0.6，升级属于优先合入的安全事项。

### 2. [#11370 — 新增六个推理 Provider](https://github.com/earendil-works/pi/pull/11370)
加入 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow 和 StepFun，支持通过 models.dev 获取模型目录及对应环境变量密钥，体现 Provider 生态继续扩张。

### 3. [#12763 — 修复导出会话头部 usage 统计不完整](https://github.com/earendil-works/pi/pull/12763)
导出头部原先只统计 assistant message 的 usage；修复后纳入 cache warming、tool result、compaction 和 branch summary 等来源，使导出数据与会话统计及 footer 更一致。

### 4. [#12759 — 保留以 `@` 开头目录名的合法路径](https://github.com/earendil-works/pi/pull/12759)
内置文件工具的路径解析会无条件移除前导 `@`，导致 `@types` 一类目录无法访问。PR 调整路径处理，同时保留对模型生成的 `@file` 引用兼容。

### 5. [#12757 — 对齐 `/mcp` 与 CLI 的登录界面和提示](https://github.com/earendil-works/pi/pull/12757)
修正 `auth.provider` 类型 MCP 服务在 `/mcp` 扩展与 `pi mcp login/logout` CLI 之间的行为不一致，改善认证入口、状态展示及错误提示的一致性。

### 6. [#12782 — Groq 工具 Schema 不再全部使用 strict mode](https://github.com/earendil-works/pi/pull/12782)
内置 Groq 模型目录错误地将全部工具标记为 strict schema；修复后区分严格与非严格工具，避免可选字段被强制要求或置空，提升工具调用兼容性。

### 7. [#12783 — 修复 auth print 命令的模型凭据解析](https://github.com/earendil-works/pi/pull/12783)
`pi auth print-api-key` 或 `print-bearer-token` 仅带 `--model` 时，不再只检查 `auth.json`，也会识别环境变量和 `models.json` 中配置的 API key。

### 8. [#12784 — 明确 Pi 忽略 Skills 的 `allowed-tools`](https://github.com/earendil-works/pi/pull/12784)
文档此前将 `allowed-tools` 描述为实验性预批准列表，但实际 loader 只读取 `name`、`description` 和 `disable-model-invocation`。此次更新纠正文档，减少用户对工具权限行为的误解。

### 9. [#12781 — 避免加载 Skill 时长期保留完整 SKILL.md](https://github.com/earendil-works/pi/pull/12781)
复制 Skill 的名称和描述，解除 V8 substring 对原始 `SKILL.md` 内容的引用，从而减少长期驻留内存，尤其适合大量或大型 Skill 文件。

### 10. [#12557 — 通过 OSC 7577 报告会话恢复命令](https://github.com/earendil-works/pi/pull/12557)
实现 Program Resume Protocol 的程序侧：终端配置 `OSC7577_TOKEN` 后，可在终端重启、崩溃或重启系统后重新唤起 Pi 会话。

---

## 功能需求趋势

1. **长上下文与压缩稳定性**
   - 更准确的 token 估算，尤其是 CJK 内容。
   - 压缩失败后的自动恢复或降级机制。
   - 压缩阶段复用 prompt cache，降低延迟与成本。

2. **Provider 与模型生态扩展**
   - 持续增加 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun 等 Provider。
   - Google AI Ultra 等新模型计划仍在讨论。
   - 本地 llama.cpp 模型发现、加载及登录体验继续完善。

3. **多代理和扩展运行时**
   - 避免子代理共享 `ModelRuntime` 时重复注册模型造成状态污染。
   - 为虚拟模型、模型别名和扩展路由提供更稳定的生命周期管理。

4. **持久化与数据管理**
   - pi-durable 需要会话永久删除能力。
   - 调度器、收件箱、文档和会话条目应执行一致性清理。

5. **MCP 与认证体验**
   - MCP 请求支持自定义 HTTP headers。
   - CLI 与 `/mcp` 的登录、登出和错误提示保持一致。
   - 凭据缺失、provider 未配置等错误需要更准确区分。

6. **终端交互与可观测性**
   - 恢复 URL/Markdown 链接点击能力。
   - 终端 resize 后正确重排。
   - thinking-only 回复需要更明确的 UI 呈现。
   - 扩展 preflight 可观测 prompt 是否进入 paused 状态。

---

## 开发者关注点

- **压缩失败会锁死长会话**：低 token 估算不仅触发一次 400，还可能让后续所有请求持续失败，是当前最集中的风险点。
- **超时与进程清理不可靠**：macOS bash 超时、Chrome 残留、daemon 启动超时，以及系统睡眠后的 HTTP 请求挂起，都指向生命周期和超时状态机问题。
- **并发工具调用存在挂起风险**：并行图片读取可能导致 resize worker 无响应，工具层需要更强的隔离、检测和恢复机制。
- **扩展状态共享需要边界**：子代理共享 `ModelRuntime` 后，重复注册虚拟模型会污染父会话；扩展作者需要更明确的资源所有权约定。
- **Skills 文档与实际行为不一致**：`allowed-tools` 当前无效，而文档曾将其描述为可用能力，社区对此较敏感。
- **安全升级应优先处理**：`cross-spawn` 漏洞影响 Windows 批处理启动链路，且项目采用精确版本锁定，必须同步更新依赖与锁文件。
- **网络与 provider 兼容仍是长期议题**：Groq strict schema、keep-alive timeout、gzip 请求体和更多 Provider 接入，体现出不同 API 后端在协议细节上的持续适配需求。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*