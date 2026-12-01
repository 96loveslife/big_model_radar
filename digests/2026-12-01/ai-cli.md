# AI CLI 工具社区动态日报 2026-12-01

> 生成时间: 2026-12-01 15:20 UTC | 覆盖工具: 8 个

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

**分析日期：2026-12-01｜范围：各项目 GitHub 过去 24 小时动态**

## 1. 生态全景

1. **竞争焦点已从“能否编码”转向“能否可靠运营”**：会话恢复、后台任务状态、模型路由、额度与成本、权限沙箱、跨端连续工作，成为多个项目共同暴露的核心问题。  
2. **Agent 编排进入工程化阶段**：Claude Code、Codex、Gemini CLI、OpenCode 和 pi 均在推进多 Agent、子 Agent、后台任务和生命周期事件，但状态语义与可观测性仍不稳定。  
3. **平台一致性依然是主要短板**：Windows、WSL、Wayland、macOS 登录与剪贴板等问题高频出现，跨平台回归测试明显落后于功能扩张速度。  
4. **生态接口趋于标准化**：MCP、ACP、JSON Schema、遥测与成本回执逐渐成为基础设施，但 CLI、IDE、Desktop 与插件宿主之间仍存在配置和行为不一致。  
5. **安全修复优先级明显上升**：命令注入、令牌外泄、路径穿越、OAuth 凭据污染、沙箱权限不一致等问题，显示出 Agent 工具已从开发者试用阶段走向真实生产环境。

---

## 2. 各工具活跃度对比

> Issues、PR 数为所给摘要中的明确统计；部分项目未提供完整当日总数，以“已知”标注。

| 工具 | 今日 Issues | 今日 PR | Release | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 至少 10 条热点更新 | 1 条更新 | **v2.1.333** | 正式版本节奏稳定，更新量较低但高价值需求集中 |
| **OpenAI Codex** | 至少 10 条热点更新 | 10 条重点 PR，均已关闭 | **5 个 Rust Alpha**：alpha.10–.14 | 高频开发迭代，工程投入与生态关注度最高之一 |
| **Gemini CLI** | 10 条热点更新 | 10 条重点 PR | `v0.73.0-nightly.20261201...` | Nightly 高频迭代，安全与 Subagent 工程化并行推进 |
| **GitHub Copilot CLI** | **23 条 Issue 更新** | **0 条** | **v1.0.118**、v1.0.118-3 | Issue 流量高，但当日缺少 PR 进展，回归修复值得关注 |
| **Kimi Code CLI** | 0 | 0 | 无 | 当日无活动，暂不能据此判断项目整体活跃度 |
| **OpenCode** | 至少 10 条热点更新 | 10 条重点 PR | 无 | 无发布但修复密集，平台与状态管理迭代活跃 |
| **jcode** | 4 条更新 | **39 条更新** | 无 | PR 数量最高，工程迭代最快，但 Issues 样本较少 |
| **pi** | 至少 10 条热点更新 | 10 条重点 PR | 无 | 长会话、Provider 兼容和 Windows 修复并重 |

### 活跃度解读

- **按 PR 更新量**：jcode 39 > Codex 25 > Gemini CLI、OpenCode、pi 各 10 > Copilot CLI 0。
- **按明确 Issues 更新量**：Copilot CLI 23 > Gemini CLI 10 > jcode 4；其余项目摘要仅列出热点，未提供完整总数。
- **按发布频率**：Codex 与 Gemini CLI 处于高频预发布迭代；Claude Code 采用正式版本发布；Copilot CLI 保持稳定版本节奏。
- **需注意**：PR“已关闭”可能表示已合并、被替代或撤回，不能直接等同于代码已上线。

---

## 3. 共同关注的功能方向

### 3.1 会话同步、恢复与项目隔离

| 工具 | 具体诉求 |
|---|---|
| **Claude Code** | Desktop、Mobile、CLI 共享会话、项目和配置；手机端创建 Desktop 会话；Chrome 多会话隔离 |
| **Codex** | VS Code 按 workspace/project 隔离聊天；iOS Remote 项目可见性；云端与本地线程恢复 |
| **OpenCode** | 提示词历史按会话隔离；重启后恢复标签；子 Agent 会话重新显示在侧栏 |
| **Gemini CLI** | Subagent 轨迹可查看、分享；后台运行与会话状态恢复 |
| **GitHub Copilot CLI** | 推理模型长会话上下文压缩准确；OTel 中子 Agent 模型与 usage 归因准确 |

**共性结论**：会话列表只是基础能力，用户真正需要的是**端到端、跨设备、可恢复、可命名、可审计的连续工作流**。

### 3.2 多 Agent、后台任务与生命周期可观测性

- **Claude Code**：v2.1.333 已支持停止单个工作流 Agent；仍需明确后台 Agent 是否运行、何时真正完成。
- **Codex**：区分模型回复结束与任务完成；支持 worker 槽位释放；需要结构化事件、成本回执和资源治理。
- **Gemini CLI**：MAX_TURNS 不得误报为 `success/GOAL`；generalist 挂起；Subagent 后台执行、共享内存与轨迹分享。
- **OpenCode**：Inbox 模式需保留后台脚本运行状态；ACP 需输出结构化完成事件；子 Agent 需可见、可追踪。
- **pi**：扩展 RPC 需要支持启动期 UI 请求和响应。
- **jcode**：ACP 扩展覆盖 steer、subagents、background tasks 和 usage。

**共性结论**：下一阶段竞争点不是“能否启动多个 Agent”，而是能否提供**统一状态机、取消机制、完成事件、失败原因和成本归因**。

### 3.3 模型路由、额度与成本透明化

- **Codex**：用户要求展示实际模型、请求次数、token、单次成本、重置时间；社区报告容量不足、HTTP 200 后断流和 429。
- **Copilot CLI**：推理 token 被重复计入上下文估算；OTel 子 Agent Span 丢失 `gen_ai.usage.*`。
- **OpenCode**：免费模型被错误路由至付费模型；ChatGPT 订阅额度充足却误报共享额度超限。
- **Claude Code**：定时任务的 `Default` 模型没有稳定遵循 `settings.json`。
- **jcode**：逐模型配置显示名、reasoning override 与 effort。

**共性结论**：模型名称、计费主体和额度状态必须与**真实上游请求**一致，不能只反映 UI 选择或本地缓存。

### 3.4 权限、沙箱与安全边界

- **Codex**：UI 显示 Full Access，但恢复会话后实际为 workspace-write；Local Work 无视已启用网络。
- **Copilot CLI**：Windows AppContainer 中 shell/git 失败；凭据代理证书不满足严格 X.509 校验。
- **Gemini CLI**：A2A 认证、Host/Origin 校验、路径穿越、MCP 模拟令牌外泄与 scope 限制。
- **OpenCode**：多文件权限提示只显示首个文件；受保护插件可能被同名包覆盖。
- **pi**：Windows `cross-spawn` 命令注入漏洞；Windows 长命令静默截断。
- **jcode**：Serverless Gateway 在鉴权前无限缓冲超长请求行与 Header。

**共性结论**：安全控制必须覆盖**认证前输入、工具执行、插件供应链、凭据代理、路径解析和权限恢复**全过程，而不能只依赖最终 UI 提示。

### 3.5 MCP、插件与 IDE 集成一致性

- **Claude Code**：VS Code 插件 MCP Server 因 URL 冲突被静默丢弃；CLI 与 IDE 行为不一致。
- **Copilot CLI**：Agent Plugins 1.0 忽略 `.instructions.md` 与 `applyTo`；Windows Hooks 回归；MCP OAuth 凭据堆积。
- **Gemini CLI**：MCP 服务账号令牌需要 host allowlist 与 scope；Browser Agent 配置继承失效。
- **pi**：发布 MCP JSON Schema，并持续扩展 Prompts/Skills。
- **jcode**：扩展 ACP 私有扩展协议。
- **OpenCode**：插件身份隔离与 Code Mode 目录选择持续修复。

**共性结论**：MCP/插件已从“能加载”进入“必须跨宿主一致、冲突可见、凭据可清理、配置可校验”的阶段。

### 3.6 跨平台稳定性

- **Windows**：Codex 桌面端崩溃循环；Copilot CLI Hooks/AppContainer/Entra 登录异常；OpenCode 黑窗；pi 命令注入和截断。
- **WSL**：OpenCode 图片与文本粘贴失败。
- **Wayland**：Gemini Browser Agent 无法运行。
- **macOS**：Codex Computer Use 重复按键；Copilot CLI 登录与 VPN 重连问题；OpenCode 模型映射错误。

**共性结论**：平台适配已不是边缘兼容性工作，而是决定企业采用规模的核心质量指标。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线与竞争壁垒 |
|---|---|---|---|
| **Claude Code** | 多端 Browser Agent、代码审查、多 Agent 编排、长期规则 | 跨设备重度用户、团队协作及复杂代码库开发者 | Claude 模型生态、Chrome/Desktop/CLI/IDE 多端联动；优势在 Anthropic 能力和工作流整合，短板是状态同步及 Windows 碎片化 |
| **OpenAI Codex** | 桌面端、远程开发、云端会话、CLI/TUI、沙箱、Agent 平台接口 | 大型团队、远程开发者、CI/CD 与 Agent 平台集成者 | Rust 核心、高频 Alpha、App Server/API 化与强观测性；技术深度最高，但桌面稳定性和权限一致性压力大 |
| **Gemini CLI** | Subagent、Browser Agent、本地 Google 生态、A2A、安全执行 | AI 工作流实验者、多模态和浏览器自动化用户、多代理开发者 | Nightly 快速迭代，强调 MCP/A2A、本地模型和子 Agent；创新快，但状态语义和超时治理仍不成熟 |
| **GitHub Copilot CLI** | GitHub 生态、插件、企业身份认证、非交互自动化、终端体验 | GitHub 订阅用户、企业开发者和脚本/CI 用户 | 与 GitHub、VS Code、Entra、Agent Plugins 深度结合；上手和生态优势明显，但回归管理、凭据生命周期及跨平台质量需加强 |
| **OpenCode** | 开源、多 Provider、本地模型、Desktop/TUI/Web、Code Mode | 多模型用户、开源偏好者、桌面与 TUI 重度用户 | Provider 灵活、UI 形态丰富、插件和本地扩展能力强；代价是状态、平台和插件边界复杂 |
| **jcode** | Serverless、ACP、TUI、本地模型、记忆治理 | 远程部署者、ACP 集成开发者、Apple Silicon 本地推理用户 | Rust/TypeScript 混合、开放 ACP 扩展、Serverless 方向激进；PR 吞吐高，但测试覆盖和协议健壮性需同步建设 |
| **pi** | 轻量编码 Agent、多 Provider、本地 llama.cpp、扩展与 RPC | 极客型用户、自动化脚本开发者、本地模型和 MCP 用户 | 轻量、嵌入和可编程性强，模型及扩展生态灵活；当前主要风险在长会话压缩、Windows 与 Provider 兼容 |
| **Kimi Code CLI** | 当日资料不足 | 暂无法判断 | 无公开活动数据，不宜仅凭单日零活动作产品能力结论 |

### 定位差异总结

- **“平台化”最强**：Codex、Claude Code。
- **“插件与生态整合”最强**：Copilot CLI、Gemini CLI。
- **“开源多模型与桌面体验”突出**：OpenCode。
- **“轻量可编程与本地模型”突出**：pi、jcode。
- **“企业适配”潜力**：Copilot CLI；但当前 Windows 企业环境故障较多。
- **“Apple Silicon 本地推理”潜力**：jcode 的 Rapid-MLX Profile 路线较明确，但尚属早期需求。

---

## 5. 社区热度与成熟度

### 社区热度

#### 第一梯队：Codex、Gemini CLI、Copilot CLI、Claude Code

- **Codex**：高热度需求覆盖桌面稳定性、权限、远程开发、额度、CI/CD 和可观测性；PR 方向系统化，工程规模最大。
- **Gemini CLI**：Subagent、Browser Agent、安全和上下文控制同时升温；Nightly 与大量 PR 表明迭代极快。
- **Copilot CLI**：23 条 Issue 更新为明确最高值；插件 Hooks、AppContainer、Entra、OTel 等问题集中指向企业化成熟度。
- **Claude Code**：热点 Issue 点赞和评论较高，尤其 Chrome 多会话与跨端连续性；正式发布节奏稳定。

#### 第二梯队：OpenCode、pi

- **OpenCode**：无 Release，但 PR 覆盖会话、插件、ACP、跨平台与模型路由，活跃且具较强自愈能力。
- **pi**：长会话性能 Issue 达 21 条评论；Provider、Windows 与压缩问题形成鲜明技术焦点。
- 两者都处于高强度工程打磨期，版本成熟度和跨平台稳定性弱于主线产品。

#### 高吞吐但需谨慎评估：jcode

- **39 条 PR 更新**显示极高开发速度，功能覆盖也广；但只有 4 条 Issues 更新，且 Serverless Gateway、SDK 协议边界、CI 覆盖存在明显缺口。
- 更接近“快速构建中的工程平台”，成熟度需结合测试、发布节奏和真实用户反馈判断。

#### 数据不足：Kimi Code CLI

- 过去 24 小时无活动，无法与上述项目进行可信的横向活跃度比较。

### 成熟度分层

| 成熟度层级 | 工具 | 判断 |
|---|---|---|
| **相对成熟** | Claude Code、Copilot CLI | 正式版本节奏稳定，用户基础与生态较大，但企业级、跨平台和插件规范仍有明显债务 |
| **成熟但高压迭代** | Codex、Gemini CLI | 功能与架构成熟度较高，处于高频开发期；主要风险来自桌面回归、状态语义和安全边界 |
| **快速成熟中** | OpenCode、pi | 功能丰富且活跃，但长会话、Provider、跨平台和状态管理尚未完全稳定 |
| **早期高速建设** | jcode | 迭代量高、方向鲜明，但测试覆盖、协议健壮性和发布成熟度仍待验证 |
| **暂无法判断** | Kimi Code CLI | 当日无活动数据 |

---

## 6. 值得关注的趋势信号

### 6.1 Agent CLI 正从“交互式助手”演变为“运行时平台”

Codex 的 App Server、OpenCode 的 ACP、jcode 的 `_jcode/*` 扩展、pi 的 RPC/MCP，以及 Claude Code 的单 Agent 控制，都说明竞争边界已扩展到：

- 任务生命周期；
- 子 Agent 调度；
- 结构化事件；
- 工具与插件注册；
- 成本和遥测；
- 外部 IDE 编排。

**参考价值**：开发者选型时应评估其**协议和可嵌入性**，而不只是交互体验。

### 6.2 状态一致性成为比新功能更重要的质量指标

多个项目都出现“界面显示成功但实际失败”“主回复结束但后台仍在运行”“模型选择与真实请求不一致”“恢复后权限变化”等问题。

**参考价值**：建议将以下项目纳入采购或技术选型验收：

- 状态与真实运行态是否一致；
- 中断、超时、重试是否幂等；
- 恢复后模型、权限、工具是否保持；
- 成本能否按任务和子 Agent 归因。

### 6.3 多模型路由需要“可解释性”

未来竞争不只是支持多少 Provider，而是能否说明：

- 实际调用了哪个上游模型；
- 使用哪个账户或额度池；
- 路由依据是什么；
- 是否发生降级、缓存命中或重试；
- 用户选择与实际请求是否一致。

**参考价值**：自建 Agent 平台应优先建设统一路由元数据和请求回执，而不是仅维护模型别名。

### 6.4 上下文压缩正在成为长会话核心基础设施

Codex、Copilot CLI 和 pi 都暴露了压缩链路问题：错误成功、重复摘要、旧模型 usage、过早压缩及工具循环中止。

**参考价值**：压缩系统至少应具备：

1. 幂等键与 in-flight 锁；
2. 基于当前模型重新估算 token；
3. 明确状态：成功、失败、达到上限、人工取消；
4. 摘要落盘与恢复策略；
5. 压缩前后的成本与缓存指标。

### 6.5 安全边界正向工具链上下游扩展

安全风险已从模型输出扩展到：

- 命令执行与依赖；
- 插件身份和签名；
- MCP OAuth 凭据；
- A2A/HTTP 入口；
- Gateway 解析；
- Windows Shell 封装；
- 本地 Artifact 与浏览器 CSP。

**参考价值**：企业部署应增加**插件供应链审计、凭据生命周期管理、认证前输入限制、Windows 回归测试及权限恢复一致性测试**。

### 6.6 跨端同步正在取代单端功能成为核心留存能力

Claude Code、Codex、OpenCode 的反馈共同表明，用户期待在 Desktop、CLI、Web、Mobile、VS Code 之间无缝创建、恢复、重命名和继续任务。

**参考价值**：未来生态竞争可能围绕**统一会话对象与状态协议**展开，而不只是各自提供独立客户端。

### 6.7 Windows 与企业环境将成为重要分水岭

多个项目的主要故障都集中在 Windows：Hooks、AppContainer、凭据管理器、黑窗、命令截断、命令注入和桌面崩溃。macOS 的登录、VPN、Computer Use，Linux 的 Wayland 与剪贴板也构成次级分水岭。

**参考价值**：若面向团队落地，应要求供应商提供：

- Windows CI 矩阵；
- Git Bash、MSYS2、Cygwin、PowerShell、ConPTY 测试；
- 企业身份认证与 Credential Manager 回归；
- 沙箱网络与权限恢复测试。

---

## 决策建议

- **追求成熟多端工作流**：优先评估 Claude Code 与 Codex，重点验证跨端状态同步和 Windows 稳定性。
- **深度使用 GitHub/Entra 与非交互自动化**：Copilot CLI 潜力较高，但应等待 Windows Hooks、MCP 凭据和非交互工具契约稳定。
- **构建多 Provider、本地模型与桌面工作流**：OpenCode 和 pi 更灵活，但需接受更多状态及平台维护成本。
- **需要 Subagent、Browser Agent 与开放协议**：Gemini CLI、jcode 值得跟踪；Gemini 更成熟，jcode 迭代更快但风险更高。
- **企业采购通用验收项**：建议把权限一致性、任务完成语义、模型与费用归因、MCP/插件安全、跨平台恢复及无期限阻塞列为硬性指标。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据截止：2026-12-01**  
> 说明：数据中热门 PR 的评论数与点赞数未正确抓取（均为 `undefined` / `0`），因此以下排行主要依据 PR 状态、持续更新时间、Issue 关联度和社区反馈综合判断；“高潜力”不代表已获得官方承诺合并。

## 1. 热门 Skills 排行

### 1. `mcp-builder` 修复：兼容新版 MCP SDK 与自定义 Header
- **PR**：[anthropics/skills#1742](https://github.com/anthropics/skills/pull/1742)
- **功能/改动**：适配 `mcp>=2.0.0` 中 `streamablehttp_client` → `streamable_http_client` 的重命名，并改用 `create_mcp_http_client` / `http_client` 配置自定义 HTTP Header。
- **社区热点**：直接修复 Issue [#1668](https://github.com/anthropics/skills/issues/1668)，反映 MCP SDK 升级对现有 Skill 的兼容风险，以及企业代理、鉴权和自定义传输场景的实际需求。
- **状态**：**Open**
- **判断**：属于高优先级基础兼容性修复，落地成本低、影响面明确。

### 2. `skill-creator` 触发评测与运行时可靠性改进
- **PR**：[anthropics/skills#1298](https://github.com/anthropics/skills/pull/1298)
- **功能/改动**：隔离不同 worker 的命令探测，修复 Windows 下对 subprocess pipe 使用 `select()` 的问题，并避免无关工具中断扫描；同时区分“正常未触发”和“运行时失败”。
- **社区热点**：与热门 Issues [#556](https://github.com/anthropics/skills/issues/556) 和 [#1352](https://github.com/anthropics/skills/issues/1352) 直接对应。社区集中反馈触发率为 0、并行 worker 串扰 UUID、负例被错误判为通过等问题。
- **状态**：**Open**
- **判断**：这是当前生态最关键的“基础设施型 Skill”改进之一，直接决定第三方 Skill 的触发描述能否被可靠评估。

### 3. `webapp-testing` 安全加固：移除 `shell=True`
- **PR**：[anthropics/skills#1980](https://github.com/anthropics/skills/pull/1980)
- **功能/改动**：在 `with_server.py` 中避免通过系统 shell 执行用户或 Agent 提供的启动命令，以降低命令注入风险。
- **社区热点**：同批热门 PR 还涉及 textarea/select 元素识别错误（[#1976](https://github.com/anthropics/skills/pull/1976)），显示 Web 测试 Skill 的关注点已从“能启动服务器”转向“安全执行”和“测试语义准确性”。
- **状态**：**Open**
- **判断**：安全修复属性强，合并优先级应高于一般功能增强。

### 4. `docx` 修订接受结果验证
- **PR**：[anthropics/skills#1792](https://github.com/anthropics/skills/pull/1792)
- **功能/改动**：LibreOffice 转换超时时明确返回错误；仅在输出 DOCX 已不存在 `w:ins`、`w:del`、`w:moveFrom`、`w:moveTo` 等修订标记后，才报告接受修订成功。
- **社区热点**：社区不仅关注“能否生成文件”，更关注“结果是否真的正确”。相关 Issue [#2018](https://github.com/anthropics/skills/issues/2018) 还指出 XML namespace 丢失会产生无效文档。
- **状态**：**Open**
- **判断**：体现文档类 Skill 正从格式生成转向可验证交付，成熟度提升明显。

### 5. `xlsx` 外部链接风险检测增强
- **PR**：[anthropics/skills#2019](https://github.com/anthropics/skills/pull/2019)
- **功能/改动**：修复 `external_links_at_risk` 仅检查工作簿级 `defined_names` 的问题，补充工作表级作用域、别名及间接引用识别。
- **社区热点**：来自 Issue [#2013](https://github.com/anthropics/skills/issues/2013)，关注 Excel 审计场景中隐藏外部引用和公式链路导致的漏报。
- **状态**：**Open**
- **判断**：对财务、审计和企业表格工作流有直接价值，属于精确修复型改进。

### 6. `pyxel` 复古游戏开发
- **PR**：[anthropics/skills#525](https://github.com/anthropics/skills/pull/525)
- **功能/改动**：指导使用 Python/Pyxel 创建、调试和验证复古游戏，包括无头运行、输入驱动测试、逐帧检查和基于任务的状态验证。
- **社区热点**：强调证据化验证，而不只是生成代码；PR 自 3 月创建后持续更新至 11 月，关注周期明显长于一般新增 Skill。
- **状态**：**Open**
- **判断**：垂直但完整，代表“小众领域 + 强验证工作流”的 Skill 方向。

### 7. `document-typography` 文档排版质量控制
- **PR**：[anthropics/skills#514](https://github.com/anthropics/skills/pull/514)
- **功能/改动**：检查并预防孤行、寡行、标题孤置、编号错位等 AI 生成文档常见的排版问题。
- **社区热点**：不局限于“生成内容”，而是系统化改善最终交付物的视觉质量；问题具有跨行业普适性。
- **状态**：**Open**
- **判断**：可与现有 DOCX、PDF、PPTX Skill 形成质量控制层，但提交时间较早，仍需确认维护活跃度。

### 8. `scnet-hpc` 高性能计算集群操作
- **PR**：[anthropics/skills#1615](https://github.com/anthropics/skills/pull/1615)
- **功能/改动**：支持通过 SSH profile 管理 SCNet HPC 集群，包括 Slurm 作业生成、模块加载、分区与加速器配置、集群发现及计算节点操作。
- **社区热点**：反映社区希望 Skill 从通用开发助手扩展到真实基础设施操作，尤其需要领域知识和集群安全边界。
- **状态**：**Open**
- **判断**：专业场景价值较高，但对外部环境和 profile 的依赖也提高了评审与验证成本。

---

## 2. 社区需求趋势

### A. Skill 触发与评测必须可复现
- [#556](https://github.com/anthropics/skills/issues/556)：`claude -p` 评测出现 0% 触发率。
- [#1352](https://github.com/anthropics/skills/issues/1352)：并行 worker 交叉匹配 UUID，产生系统性假阴性。
- [#2064](https://github.com/anthropics/skills/issues/2064)：description 只说明“能做什么”，没有说明“何时使用”，影响自动触发。
- **趋势**：社区最需要的是可信的触发评测、明确的 frontmatter 规范和隔离稳定的测试环境，而不仅是生成更多 Skill。

### B. 统一验证与交付质量门禁
- [#1385](https://github.com/anthropics/skills/issues/1385)：提出“任务前校准 → 对抗式审查 → 交付验证”的三阶段质量门禁。
- DOCX、PPTX、XLSX、webapp-testing 等热门 PR 普遍加强输出验证、错误传播和安全检查。
- **趋势**：社区正从“让 Claude 做出来”转向“确保结果正确、安全、可复现”。

### C. 文档生成后的专业排版与细节控制
- [#514 PR](https://github.com/anthropics/skills/pull/514) 聚焦孤行、寡行、编号等排版缺陷。
- [#2018](https://github.com/anthropics/skills/issues/2018) 暴露 DOCX XML namespace 丢失问题。
- [#1792 PR](https://github.com/anthropics/skills/pull/1792) 强化修订接受后的内容验证。
- **趋势**：用户期待的不只是 Markdown/DOCX/PPTX 内容生成，而是达到出版级质量的最终文档。

### D. Agent 记忆、状态压缩与长期上下文管理
- [#1329](https://github.com/anthropics/skills/issues/1329) 提出 `compact-memory`，用符号化表示压缩 Agent 状态和长期记忆。
- **趋势**：社区开始关注长任务中的上下文成本、状态保真和跨会话记忆，而不只是单次任务执行。

### E. 企业级 Skill 分发、共享和生命周期管理
- [#228](https://github.com/anthropics/skills/issues/228)：希望支持组织内共享、共享链接或统一 Skill 库。
- [#189](https://github.com/anthropics/skills/issues/189)：多个插件包含相同 Skill，造成上下文重复。
- [#2108 PR](https://github.com/anthropics/skills/pull/2108)：需要明确仓库快照与用户端同步副本之间的关系。
- **趋势**：企业用户需要版本管理、去重、同步、权限控制和团队分发能力。

### F. 社区 Skill 的信任边界与官方身份标识
- [#492](https://github.com/anthropics/skills/issues/492)：社区 Skill 使用 `anthropic/` namespace，可能被误认为官方 Skill，进而诱导用户授予更高权限。
- **趋势**：社区贡献仍很活跃，但官方来源标识、权限提示和供应链安全必须先于规模化扩张。

### G. 垂直领域自动化继续增长
- [#1245 PR](https://github.com/anthropics/skills/pull/1245)：规格文档到 Notion 实现计划与任务拆分。
- [#1771 PR](https://github.com/anthropics/skills/pull/1771)：智能合约静态分析与审计证明。
- [#1615 PR](https://github.com/anthropics/skills/pull/1615)：HPC 集群与 Slurm 作业操作。
- [#1703 PR](https://github.com/anthropics/skills/pull/1703)：Markdown 转视频和配音。
- **趋势**：热门需求逐渐从通用生产力扩展到研发管理、Web3、科研基础设施和多媒体生产。

---

## 3. 高潜力待合并 Skills

### 第一梯队：基础修复，建议优先落地
1. **MCP SDK 兼容修复**  
   [#1742](https://github.com/anthropics/skills/pull/1742)  
   解决明确的 API 重命名和 Header 配置问题，影响现有 MCP Skill 用户。

2. **`skill-creator` 触发评测可靠性**  
   [#1298](https://github.com/anthropics/skills/pull/1298)  
   同时覆盖 Windows、worker 隔离、异常识别等多个社区痛点，可能显著改善第三方 Skill 的开发质量。

3. **`webapp-testing` 命令注入修复**  
   [#1980](https://github.com/anthropics/skills/pull/1980)  
   属于明确安全问题，修复范围集中。

4. **DOCX 修订结果验证**  
   [#1792](https://github.com/anthropics/skills/pull/1792)  
   防止“实际失败却报告成功”，直接提升文档交付可信度。

5. **XLSX 外部链接漏报修复**  
   [#2019](https://github.com/anthropics/skills/pull/2019)  
   对审计和财务场景有明确价值，且与既有 Issue 直接关联。

### 第二梯队：新增垂直 Skill
6. **Notion 规格到实现工作流**  
   [#1245](https://github.com/anthropics/skills/pull/1245)  
   将规格拆解为实现计划、验收条件和进度跟踪，产品化程度较高，但需确认 Notion API 依赖与权限模型。

7. **智能合约审计与存证**  
   [#1771](https://github.com/anthropics/skills/pull/1771)  
   创新性高，但涉及链上写入、安全责任和外部服务，建议先完成纯审计模式与供应链审查。

8. **Pyxel 复古游戏开发**  
   [#525](https://github.com/anthropics/skills/pull/525)  
   工作流完整、验证导向明确；因创建时间较长，需评估当前维护意愿。

9. **SCNet HPC 操作**  
   [#1615](https://github.com/anthropics/skills/pull/1615)  
   专业壁垒明显，适合定向场景；合并前应重点审查 SSH、凭据和集群操作安全。

10. **Markdown 转视频与配音**  
    [#1703](https://github.com/anthropics/skills/pull/1703)  
    展示需求热度，但涉及 TTS、视频渲染、外部工具链与“zero-cost”承诺，实际落地前需验证可复现性。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求，是建立一套“可信触发、可验证交付、可安全分发”的 Skill 工程体系——在继续增加垂直场景 Skill 的同时，优先解决评测失真、官方身份混淆、企业共享去重和输出质量验证问题。**

---

# Claude Code 社区动态日报｜2026-12-01

## 今日速览

- **v2.1.333 发布**：`/code-review` 开始遵循仓库默认分支根目录的 `REVIEW.md`，并支持单独停止工作流中的一个运行中 Agent，团队协作与代理编排能力进一步增强。
- 社区讨论集中在**跨端会话与 Chrome 多会话隔离**，同时暴露了 Windows 桌面端、定时任务和 MCP 插件配置、OAuth 授权等方面的问题。
- 今日仅有 **1 条更新的 PR**，社区投入主要仍集中在 Issues 讨论与功能反馈。

---

## 版本发布

### v2.1.333

主要更新：

- `/code-review` 支持 `REVIEW.md`：本地代码审查将遵循仓库默认分支根目录中的审查规范。
- Claude 现在可以**停止工作流中的单个 Agent**，其他 Agent 继续运行。
- Gateway 错误响应新增 `error.details.error_code: spend_limit_rea…`，预计用于更明确地反馈消费额度限制。

发布链接：  
https://github.com/anthropics/claude-code/releases/tag/v2.1.333

---

## 社区热点 Issues

### 1. Chrome 多会话支持与标签页组隔离

**Issue：** [#15193](https://github.com/anthropics/claude-code/issues/15193)  
**状态：** Open｜**评论：** 29｜**点赞：** 38

用户希望 Claude in Chrome 支持多个并行会话，并通过浏览器标签页组隔离各自的上下文，避免不同任务之间互相干扰。评论和点赞均处于本日最高水平，说明“浏览器 Agent 多任务并行”是当前最受关注的功能方向之一。

---

### 2. 跨平台统一会话、设置与项目

**Issue：** [#42050](https://github.com/anthropics/claude-code/issues/42050)  
**状态：** Open｜**评论：** 7｜**点赞：** 34

用户希望 Desktop、Mobile 和 CLI 共享会话列表、项目和配置，并能在不同端继续任务。该 Issue 获得了较高的社区点赞，表明跨端连续工作已成为明确的核心诉求。

---

### 3. Windows Desktop 定时任务未采用默认模型配置

**Issue：** [#100317](https://github.com/anthropics/claude-code/issues/100317)  
**状态：** Open｜**评论：** 9

Desktop 定时任务将模型设为 `Default` 时，不会严格使用 `settings.json` 中的模型及 effort，而会沿用最近一次交互会话的模型。这可能造成自动化任务执行成本、输出质量或策略不可控，属于配置优先级方面的可靠性问题。

---

### 4. 为 Agent 提供会话重命名工具

**Issue：** [#75733](https://github.com/anthropics/claude-code/issues/75733)  
**状态：** Open｜**评论：** 10｜**点赞：** 21

用户希望 Agent 能通过 `ccd_session_mgmt` 等工具重命名云同步会话，以提升长期项目的可检索性。该需求与 Desktop 端会话重命名相关 Issue 相互印证，表明自动标题已难以满足多任务管理需求。

---

### 5. Windows 浏览器面板仍拦截本地同源子资源

**Issue：** [#96508](https://github.com/anthropics/claude-code/issues/96508)  
**状态：** Open｜**评论：** 10｜**点赞：** 8

此前修复被标记完成，但问题仍可复现：解析到 `127.0.0.1` 的主机名会触发 `ERR_BLOCKED_BY_CLIENT`。这会直接影响本地开发服务、代理调试以及浏览器面板测试，Issue 也被标记为回归问题。

---

### 6. VS Code 插件 MCP Server 因 URL 冲突被静默丢弃

**Issue：** [#97677](https://github.com/anthropics/claude-code/issues/97677)  
**状态：** Open｜**评论：** 3

当插件 MCP Server 与 claude.ai connector 使用相同 URL 时，VS Code 环境中的插件服务会被静默移除，而 CLI 中仍然保留。相同配置在不同宿主中行为不一致，增加了 MCP 调试和部署难度。

---

### 7. Routines 无法管理 Connector，且配置未被强制执行

**Issue：** [#104370](https://github.com/anthropics/claude-code/issues/104370)  
**状态：** Open｜**评论：** 2

定时任务缺少选择或移除 Connector 的界面，同时已保存的 Connector 列表可能没有被实际执行。该问题横跨 Routines、MCP 与安全边界，意味着自动化任务可能使用错误或非预期的数据源。

---

### 8. Claude in Chrome 重新登录后仍处于永久禁用状态

**Issue：** [#113251](https://github.com/anthropics/claude-code/issues/113251)  
**状态：** Open｜**评论：** 2

完整退出并重新进行 OAuth 登录后，Claude in Chrome 仍因 token scope 停留在 `user:inference` 而无法使用。问题涉及 VS Code 扩展与 CLI 的重新认证流程，恢复步骤未能解除功能禁用。

---

### 9. 手机端无法直接从 Desktop 环境启动新会话

**Issue：** [#111370](https://github.com/anthropics/claude-code/issues/111370)  
**状态：** Open｜**评论：** 2｜**点赞：** 2

当前 Remote Control 可以让手机接管 Desktop 中启动的会话，但用户不能在手机上选择 Mac 环境并新建会话。该缺口削弱了 Remote Control 的实际移动端价值，也是跨端统一工作流的一部分。

---

### 10. 记忆中的常驻规则未被可靠执行

**Issue：** [#113304](https://github.com/anthropics/claude-code/issues/113304)  
**状态：** Open｜**评论：** 2

用户通过 Memory 设置了“每次收到纠正先写入问题文件”的常驻指令，但 Claude 在未记录的情况下连续回复。该问题反映出记忆/规则的存在与实际执行之间缺少可靠保障，对依赖固定工作流的用户影响较大。

---

## 重要 PR 进展

今日数据中仅有 **1 条更新的 Pull Request**，不足 10 条。

### Claude/automatizar inventario insumos w4n98s

**PR：** [#82981](https://github.com/anthropics/claude-code/pull/82981)  
**状态：** Open

该 PR 标题与库存物料自动化有关，但当前摘要为空，无法可靠判断具体实现范围、功能目标或代码质量。其更新时间显示为 2026-11-30，因此不计入严格意义上的过去 24 小时更新。

---

## 功能需求趋势

### 1. 跨端统一工作流

相关 Issues： [#42050](https://github.com/anthropics/claude-code/issues/42050)、[#111370](https://github.com/anthropics/claude-code/issues/111370)、[#104284](https://github.com/anthropics/claude-code/issues/104284)

Desktop、Mobile、CLI 之间的会话、项目、配置和任务启动体验仍较割裂。用户不仅希望“跨端查看”，还希望能够从任意端创建、恢复、重命名并继续任务。

### 2. 浏览器 Agent 的多会话与上下文隔离

相关 Issues： [#15193](https://github.com/anthropics/claude-code/issues/15193)、[#113251](https://github.com/anthropics/claude-code/issues/113251)

Chrome 集成正从单会话工具走向常驻、多任务工作流，需求集中在：

- 多会话并行与标签页组隔离
- 会话重命名
- 可靠的 OAuth scope 与重新认证
- 本地开发资源的浏览器安全策略

### 3. 自动化任务的模型与连接器控制

相关 Issues： [#100317](https://github.com/anthropics/claude-code/issues/100317)、[#104370](https://github.com/anthropics/claude-code/issues/104370)

用户希望定时任务具备明确、可预测的配置语义，包括：

- `Default` 模型的稳定解析规则
- 模型与 effort 的显式配置
- Connector 的选择、删除与强制执行
- 自动化行为不受最近交互会话影响

### 4. MCP 与插件生态的一致性

相关 Issues： [#97677](https://github.com/anthropics/claude-code/issues/97677)、[#82122](https://github.com/anthropics/claude-code/issues/82122)

社区期待 CLI、VS Code、Desktop 使用一致的 MCP/插件生命周期，减少同名 URL 冲突、服务静默丢失、恢复后 Agent 未注册等非确定性行为。

### 5. Agent 生命周期与可控编排

相关 Issues： [#82151](https://github.com/anthropics/claude-code/issues/82151)、[#82171](https://github.com/anthropics/claude-code/issues/82171)、[#110445](https://github.com/anthropics/claude-code/issues/110445)

用户希望更清楚地知道：

- 后台 Agent 是否仍在运行
- 单个 Agent 如何停止或唤醒
- 状态区是否准确展示后台任务
- “主回复结束”和“全部工作完成”能否明确区分

v2.1.333 支持停止单个工作流 Agent，正是在这一方向上的重要进展。

### 6. 可发现、可管理的持久规则

相关 Issues： [#113304](https://github.com/anthropics/claude-code/issues/113304)、[#81920](https://github.com/anthropics/claude-code/issues/81920)

社区希望 Memory、常驻指令和快捷键能够：

- 被可靠执行，而非仅保存
- 在 UI 中可查看和验证
- 配套明确的操作说明与反馈机制

---

## 开发者关注点

- **配置优先级必须可预测**：定时任务、交互会话和 `settings.json` 之间的模型选择逻辑存在争议；自动化用户尤其关注成本与行为是否稳定。
- **跨端状态同步仍是核心缺口**：会话、标题、项目和 Remote Control 的能力分布不一致，长期任务很难在不同设备间顺畅迁移。
- **MCP 服务冲突缺少可见反馈**：服务被“静默丢弃”比直接报错更难排查，CLI 与 IDE 行为也需要统一。
- **后台 Agent 状态不够透明**：任务完成通知、底部状态区与实际运行状态可能不同，用户难以判断何时可以安全结束会话。
- **本地开发兼容性影响 Browser 功能**：本地主机名、子资源加载及同源策略问题可能阻断真实项目中的浏览器调试工作流。
- **规则执行缺乏确定性**：Memory 中的长期指令可能被忽略，说明用户需要更清晰的规则生效反馈、确认机制或审计记录。
- **Windows 桌面端问题较集中**：包括浏览器面板、定时任务、VS Code 插件 MCP、认证和更新流程，Windows 用户体验仍有明显碎片化。

---

**总体判断：** 今日社区主线不是单一新功能，而是 Claude Code 向“多端、多会话、多 Agent、自动化”演进后暴露出的状态管理与一致性问题。v2.1.333 的单 Agent 停止能力改善了编排控制；下一阶段的关键将落在跨端同步、后台状态透明度、配置确定性以及 MCP/插件行为的统一。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-01**  
**数据范围：GitHub `openai/codex` 过去 24 小时更新**

## 今日速览

过去 24 小时集中发布了 `rust-v0.174.0-alpha.10` 至 `.14` 五个 Rust 预览版本，但公开 Release 说明较为简略，未披露完整变更清单。社区焦点明显集中在**桌面端稳定性、权限/沙箱一致性、模型容量与限流透明度、远程及多端会话管理**；与此同时，CLI/TUI 正在加强云端恢复、工具可观测性、OAuth 与沙箱安全能力。

---

## 版本发布

### Rust v0.174.0 Alpha 系列

过去 24 小时连续发布：

- [`rust-v0.174.0-alpha.14`](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.14)
- [`rust-v0.174.0-alpha.13`](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.13)
- [`rust-v0.174.0-alpha.12`](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.12)
- [`rust-v0.174.0-alpha.11`](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.11)
- [`rust-v0.174.0-alpha.10`](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.10)

**观察：**这是高频率的 Alpha 迭代序列，适合 CLI、App Server 和 TUI 开发者进行兼容性测试。Release 页面未提供详细变更说明，建议结合同日已关闭 PR 判断主要改动方向，重点包括任务中断与 worker 槽位释放、沙箱路径解析、Code Mode 工具类型签名、TUI 大图预览及会话恢复机制。

---

## 社区热点 Issues

### 1. iOS Remote 仅显示近期有聊天的项目

- **Issue：** [#36040](https://github.com/openai/codex/issues/36040)
- **重要性：**直接影响 iPhone 端 Remote Control 的项目可见性和跨设备使用体验。
- **社区反应：**134 条评论、7 个赞，为当日讨论度最高的问题，反映该回归影响面较大。
- **典型场景：**iOS 端连接 macOS Codex/ChatGPT 桌面主机后，只能看到近期产生聊天的项目。

### 2. VS Code 聊天应按当前工作区或项目隔离

- **Issue：** [#25319](https://github.com/openai/codex/issues/25319)
- **重要性：**项目级上下文隔离是 IDE 集成可用性的核心，尤其适合多仓库、多项目并行开发。
- **社区反应：**66 条评论、149 个赞，是当日社区支持度最高的功能请求之一。
- **诉求：**聊天和线程历史按当前 workspace/project 展示，减少跨项目内容混杂。

### 3. macOS Local Work 无视已启用的网络访问设置

- **Issue：** [#62967](https://github.com/openai/codex/issues/62967)
- **重要性：**涉及沙箱权限与实际执行环境不一致，可能导致任务运行失败或用户误判安全边界。
- **社区反应：**29 条评论、7 个赞。
- **问题表现：**用户已启用网络访问，但 Local Work 仍强制设置 `CODEX_SANDBOX_NETWORK_DISABLED=1`。

### 4. Windows 快速重启出现 “Connection for host ID local not found”

- **Issue：** [#62722](https://github.com/openai/codex/issues/62722)
- **重要性：**影响 Windows App 的会话重连和快速恢复流程，属于高频桌面端可用性问题。
- **社区反应：**27 条评论、7 个赞。
- **问题表现：**退出后重新启动 Codex 时，无法找到 `local` host 对应的连接。

### 5. 桌面端显示 Full Access，但恢复会话后实际为 workspace-write

- **Issue：** [#25590](https://github.com/openai/codex/issues/25590)
- **重要性：**权限 UI 与真实沙箱策略不一致，会带来越权预期或频繁授权中断。
- **社区反应：**20 条评论、3 个赞。
- **问题表现：**恢复线程后执行权限回落至 `workspace-write`/`on-request`，但界面仍显示 Full Access。

### 6. Computer Use 导致后台应用按键被系统级重复输入

- **Issue：** [#53861](https://github.com/openai/codex/issues/53861)
- **重要性：**属于高影响安全与交互风险，可能误触其他应用或造成不可逆操作。
- **社区反应：**13 条评论、3 个赞。
- **问题表现：**macOS 上驱动后台应用时，每次物理按键被重复触发两次。

### 7. HTTP 200 后流中断，提示模型容量不足并等待约 300 秒重试

- **Issue：** [#64598](https://github.com/openai/codex/issues/64598)
- **重要性：**涉及模型容量、连接稳定性与退避策略，长重试会直接拖慢长任务。
- **社区反应：**12 条评论、2 个赞。
- **数据反馈：**用户称六天内成功率仅约 46%，并持续遭遇约 300 秒的自动重试等待。

### 8. Remote SSH 不支持同时要求公钥和 keyboard-interactive/PAM 的服务器

- **Issue：** [#23037](https://github.com/openai/codex/issues/23037)
- **重要性：**限制 Codex Desktop 在企业 SSH、堡垒机和强认证环境中的远程开发能力。
- **社区反应：**11 条评论、10 个赞。
- **问题表现：**普通终端 SSH 可连接，但 Codex Desktop 的 Remote SSH 在交互式认证阶段失败。

### 9. Windows 桌面端渲染器每 1–2 分钟崩溃并重载

- **Issue：** [#55037](https://github.com/openai/codex/issues/55037)
- **重要性：**严重破坏工作连续性，且 Crashpad 元数据显示为 renderer crash loop。
- **社区反应：**6 条评论。
- **问题表现：**Windows 11 上整个 Codex 窗口周期性消失并重新加载。

### 10. 桌面端无法恢复本地线程：上下文最小值合计异常

- **Issue：** [#64863](https://github.com/openai/codex/issues/64863)
- **重要性：**属于当天新出现且直接影响会话恢复的回归。
- **社区反应：**5 条评论、0 个赞，讨论尚在早期。
- **问题表现：**macOS 恢复本地线程时报错，实际最小值合计为 126000，而非预期的 128000。

### 其他值得关注

- Windows 聊天更新或任务完成时，视口会跳到顶部：[ #55025](https://github.com/openai/codex/issues/55025)
- VS Code 五小时额度在 34 分钟内耗尽，即使 99.49% 输入 token 命中缓存：[ #64353](https://github.com/openai/codex/issues/64353)
- GPT-6 Astra 在周额度仍剩 78% 时持续返回 429：[ #64747](https://github.com/openai/codex/issues/64747)
- CLI 实现会话可能在任务未完成时过早终止：[ #63325](https://github.com/openai/codex/issues/63325)

---

## 重要 PR 进展

> 下列 PR 在过去 24 小时内更新，但当前均已关闭；这通常表示相关改动可能已合并，也可能被替代或撤回，具体仍应以目标分支合并记录为准。

### 1. 停止 V3 worker 时等待槽位释放

- **PR：** [#65008](https://github.com/openai/codex/pull/65008)
- **内容：**新增 `CodexThread::stop_worker`，在中断路径中等待 worker 清理完成。
- **价值：**避免单一 worker 槽位尚被旧任务占用时，替换任务启动失败，提升并发调度可靠性。

### 2. TUI 侧栏支持大型 JPEG 预览

- **PR：** [#65007](https://github.com/openai/codex/pull/65007)
- **内容：**完整 JPEG 解码超出 32 MiB 预算时，改用 JPEG block average 生成缩略预览。
- **价值：**降低 TUI 在大图场景下的内存峰值和解码失败率。

### 3. 修复 Linux 文件系统沙箱中的相对 `TMPDIR` 解析

- **PR：** [#64976](https://github.com/openai/codex/pull/64976)
- **内容：**相对 `TMPDIR` 不再被错误地相对于文件系统根目录解析。
- **价值：**防止 `:tmpdir` 规则指向错误路径，增强 Linux 沙箱隔离的确定性。

### 4. 多次拒绝命令审批后正确处理 Stop

- **PR：** [#64960](https://github.com/openai/codex/pull/64960)
- **内容：**对连续的命令审批拒绝事件进行排队处理，确保 Stop 最终到达活动 turn。
- **价值：**解决桌面端批量关闭审批窗口后无法停止任务的竞态问题。

### 5. HTTPS 代理钩子绑定 JWT Bearer Grant

- **PR：** [#64942](https://github.com/openai/codex/pull/64942)
- **内容：**代理可使用 guest bearer alias 换取仅绑定请求环境和精确资源路径的 JWT。
- **价值：**避免上游 JWT 泄露给沙箱客户端，同时支持细粒度资源授权。

### 6. Code Mode 的 `ALL_TOOLS` 暴露 TypeScript 类型签名

- **PR：** [#64939](https://github.com/openai/codex/pull/64939)
- **内容：**工具参数和返回类型可直接通过 `ALL_TOOLS` 获取。
- **价值：**改善工具元数据发现、代码生成与 IDE 类型提示，减少解析工具描述字符串的脆弱逻辑。

### 7. 为 turn 里程碑增加关键路径快照

- **PR：** [#64935](https://github.com/openai/codex/pull/64935)
- **内容：**通过 `codex-core-api` 暴露 `turn_milestones`，记录中间事件耗时和关键路径。
- **价值：**让宿主可以定位 assistant 文本、工具调用等中间阶段的延迟来源。

### 8. 使用分页 TUI 历史恢复 Cloud Session

- **PR：** [#64932](https://github.com/openai/codex/pull/64932)
- **内容：**允许基于已绑定分页历史恢复 Cloud 会话，不再要求一次性取得完整 transcript。
- **价值：**提升长会话重连能力，减少历史过大导致的恢复失败。

### 9. Agents Overview 同时发现本地与云端任务

- **PR：** [#64930](https://github.com/openai/codex/pull/64930)
- **内容：**打开总览时刷新已连接后端，并同时展示本地与云端任务。
- **价值：**减少从本地会话进入总览后遗漏云端任务的问题。

### 10. 记录 Responses WebSocket 回退到 HTTP 的原因

- **PR：** [#64923](https://github.com/openai/codex/pull/64923)
- **内容：**在回退警告和指标中加入触发错误的类型及可用的 HTTP 状态码。
- **价值：**增强传输降级、容量波动和连接故障的诊断能力。

### 补充：安全与观测性

- 技能依赖 OAuth 使用当前 MCP Runtime Context：[ #64899](https://github.com/openai/codex/pull/64899)
- Windows 上拒绝包含冒号的插件归档路径，降低解压目录穿越风险：[ #64893](https://github.com/openai/codex/pull/64893)
- 转录布局缓存按终端视口动态扩容，改善高终端分页性能：[ #64882](https://github.com/openai/codex/pull/64882)

---

## 功能需求趋势

### 1. IDE 与工作区集成

社区希望 VS Code 聊天按项目或工作区隔离，并增强工具类型信息、任务完成反馈及会话导航。相关需求包括：

- [项目级聊天隔离 #25319](https://github.com/openai/codex/issues/25319)
- [CLI `/history` 会话导航 #36847](https://github.com/openai/codex/issues/36847)
- [暴露 app-server 模型、请求次数和 token 用量 #33880](https://github.com/openai/codex/issues/33880)

### 2. 限流、额度与成本透明化

用户不只关心额度是否耗尽，更希望知道**为何耗尽、实际使用了什么模型、重置时间以及单次任务成本**：

- [统一额度、重置计时器和上下文窗口面板 #58673](https://github.com/openai/codex/issues/58673)
- [托管 Codex 提供单次用量与成本回执 #53113](https://github.com/openai/codex/issues/53113)
- [定时任务披露运行模式、模型与 effort #53022](https://github.com/openai/codex/issues/53022)
- [原生资源治理、预算和有界推理升级 #55990](https://github.com/openai/codex/issues/55990)

### 3. 长任务、CI/CD 与多 Agent 编排

社区希望代理在配额耗尽、事件到达或子任务结束后自动暂停和恢复，避免持续占用资源：

- [事件驱动休眠与自动恢复 #62611](https://github.com/openai/codex/issues/62611)
- [区分模型完成与任务完成 #58889](https://github.com/openai/codex/issues/58889)
- [原生资源治理 #55990](https://github.com/openai/codex/issues/55990)

### 4. 跨设备、远程开发与会话迁移

需求从单纯同步代码扩展到完整迁移 Codex 项目上下文，并改善 Remote SSH、iOS Remote 和多端恢复：

- [无损、可移植的项目/会话导出导入 #47196](https://github.com/openai/codex/issues/47196)
- [Remote SSH 的 PAM 兼容性 #23037](https://github.com/openai/codex/issues/23037)
- [iOS Remote 项目列表回归 #36040](https://github.com/openai/codex/issues/36040)

### 5. 权限与沙箱一致性

当前用户尤其关注界面权限、持久化线程权限和实际执行策略必须一致：

- [Full Access 与 workspace-write 不一致 #25590](https://github.com/openai/codex/issues/25590)
- [Local Work 无视网络访问设置 #62967](https://github.com/openai/codex/issues/62967)
- [Full Access 生成矛盾写入规则 #44605](https://github.com/openai/codex/issues/44605)
- [自定义沙箱配置权限变化后禁用所有命令 #45953](https://github.com/openai/codex/issues/45953)

### 6. 可观测性、评测与自动化接口

开发者希望获得更细的请求、token、模型、里程碑和中断信息，以便构建评测和代理编排系统：

- [单次运行成本回执 #53113](https://github.com/openai/codex/issues/53113)
- [中断 turn 的模型、请求次数与最终 token 用量 #33880](https://github.com/openai/codex/issues/33880)
- [app-server v2 指标 #33880](https://github.com/openai/codex/issues/33880)

---

## 开发者关注点

1. **权限状态必须可预测**  
   多个高热度 Issue 均指向同一问题：UI 显示、持久化配置和实际沙箱行为可能不一致。这会直接破坏自动化流程的可靠性。

2. **容量与限流策略需要更透明、更快速恢复**  
   模型容量不足可能表现为 HTTP 200 后断流，并伴随约 300 秒重试；另有额度未耗尽却持续 429、缓存命中率很高但额度快速消耗等情况。

3. **桌面端稳定性仍是主要痛点**  
   Windows renderer 崩溃循环、快速重启断连、视口跳转，以及 macOS Computer Use 重复按键，均属于高影响问题。

4. **远程和多端体验尚未完全成熟**  
   iOS Remote 项目过滤、Remote SSH 的 PAM 支持、跨设备完整会话迁移，是当前 Remote 与多端工作的关键短板。

5. **长任务和 Agent 编排需要精细的资源治理**  
   用户希望 Codex 能区分“模型回复结束”和“任务真正完成”，并在配额、子 Agent 或外部事件阻塞时自动挂起和恢复。

6. **CLI/TUI 的可编程性持续增强**  
   类型化工具元数据、turn 里程碑、分页云会话恢复、传输回退原因和成本/用量暴露，正在把 Codex 从交互式编码工具推进为更可观测、可嵌入的 Agent 平台。

7. **沙箱安全需要兼顾可用性与隔离强度**  
   今日 PR 同时覆盖相对 `TMPDIR` 路径、JWT 最小授权、Windows 插件解压路径穿越等问题，说明沙箱、网络代理和插件供应链仍是核心工程方向。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-01**  
**数据范围：github.com/google-gemini/gemini-cli 过去 24 小时更新**

## 1. 今日速览

过去 24 小时发布了 `v0.73.0-nightly.20261201.g60f8082b1`，当日社区讨论仍高度集中在 **Subagent 的可靠性、调度与可观测性**：MAX_TURNS 被误报成功、generalist 挂起、Browser Agent 配置失效等问题持续获得关注。与此同时，安全和稳定性修复明显增多，涵盖 A2A Server 认证与路径穿越、MCP 服务账号令牌外泄、Web Search 超时以及 YOLO 模式安全检查。

## 2. 版本发布

### v0.73.0-nightly.20261201.g60f8082b1

- 自动化 nightly 版本发布。
- 相比前一日 nightly，公开变更说明有限；当日主要功能与修复工作集中体现在下述开放 PR 中。
- [Release / Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1)
- [版本发布 PR #30556](https://github.com/google-gemini/gemini-cli/pull/30556)

## 3. 社区热点 Issues

1. **Subagent 达到 MAX_TURNS 后仍被报告为成功**  
   `codebase_investigator` 实际因轮次耗尽中断，却返回 `status: success` 和 `Termination Reason: GOAL`，会掩盖真实失败并误导上层 Agent。该问题获得 **14 条评论**，是当日讨论最充分的 Issue 之一。  
   [Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323)

2. **Generalist Agent 陷入无限挂起**  
   委派给 generalist agent 的简单任务可能永久卡住，包括创建目录；禁用子 Agent 后可绕过。该 P1 缺陷有 **8 条评论、8 个点赞**，表明影响范围和用户痛感较强。  
   [Issue #21409](https://github.com/google-gemini/gemini-cli/issues/21409)

3. **Browser Agent 忽略 `settings.json` 中的 `maxTurns` 等覆盖配置**  
   `AgentRegistry` 初始化时会合并配置，但 Browser Agent 后续执行并未正确使用这些设置，可能导致轮次失控、任务异常中止或成本增加。  
   [Issue #22267](https://github.com/google-gemini/gemini-cli/issues/22267)

4. **Browser Agent 在 Wayland 环境下失败**  
   浏览器子 Agent 在 Wayland 会话中无法正常工作，属于明确的 P1 平台兼容性问题；目前评论数量不多，但 Linux 用户受影响的概率较高。  
   [Issue #21983](https://github.com/google-gemini/gemini-cli/issues/21983)

5. **工具数量过多导致 Gemini API 返回 400**  
   当可用工具超过一定规模时，Gemini CLI 可能发出 400 请求。Issue 标题提到“>128 tools”，摘要中又出现“超过 400 个工具”，具体阈值需进一步核实，但核心诉求是智能裁剪当前任务所需工具。  
   [Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246)

6. **Gemini CLI 创建 Vite 应用时卡在交互式提示**  
   CLI Agent 在执行常见脚手架命令时未能妥善处理交互提示，反映出自动化任务对 stdin 交互和超时终止支持不足。该问题还计划补充行为评测。  
   [Issue #22465](https://github.com/google-gemini/gemini-cli/issues/22465)

7. **Agent 不主动使用 Skills 和 Subagents**  
   用户反馈，即使任务明显适合 `gradle`、`git` 等自定义 Skill，模型通常仍不会主动调用，必须由用户明确指定，说明 Skill 路由和自动触发机制尚未成熟。  
   [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968)

8. **模型频繁在随机目录创建临时脚本**  
   当 shell 执行受限时，模型会生成多个编辑脚本并散落在不同目录，增加工作区清理和生成干净提交的负担，凸显文件写入策略缺少集中管理。  
   [Issue #23571](https://github.com/google-gemini/gemini-cli/issues/23571)

9. **`~/.gemini/agents/filename.md` 为符号链接时无法识别为 Agent**  
   本地 Agent 发现机制没有正确处理 symlink，影响共享 Agent 配置或通过链接复用 Agent 定义。该问题已有 **5 条评论**，仍在等待进一步信息。  
   [Issue #20079](https://github.com/google-gemini/gemini-cli/issues/20079)

10. **Agent 应停止或约束破坏性行为**  
    在复杂 Git 操作、分支管理及数据库维护中，模型可能使用 `git reset`、`--force` 等高风险命令。社区希望引入更明确的破坏性操作约束与更安全的替代策略。  
    [Issue #22672](https://github.com/google-gemini/gemini-cli/issues/22672)

## 4. 重要 PR 进展

1. **Web Search 增加超时，并在中止后停止重试**  
   修复 `google_web_search` 模型请求可能长时间阻塞、服务端持续返回可重试错误时 Agent 无限等待的问题。这是近期稳定性修复中的重点 P1 PR。  
   [PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415)

2. **YOLO 模式在 taint 与构建文件检查中得到正确尊重**  
   当用户明确启用受信任的 YOLO 模式时，安全检查不再产生冲突式阻断，避免合法自动化流程被错误拦截。该 PR 替换了此前因自动关闭而未完成分流的版本。  
   [PR #30552](https://github.com/google-gemini/gemini-cli/pull/30552)

3. **A2A Server 强制 HTTP 认证并修复路径穿越风险**  
   为 HTTP/JSON-RPC 和 REST 接口强制 Bearer Token，并增加 `Host`、`Origin` 本地地址校验；同时加固 `createTask` 信任边界、阻止 restore 路径穿越，是本批次重要安全修复。  
   [PR #30417](https://github.com/google-gemini/gemini-cli/pull/30417)

4. **限制 MCP 服务账号模拟令牌的接收方与权限范围**  
   服务账号模拟生成的 ID Token 原先可被发送给 MCP 配置中的任意 URL，且未显式限制 scopes。新版本增加 host allowlist 和 scope 要求，降低令牌外泄风险。  
   [PR #30456](https://github.com/google-gemini/gemini-cli/pull/30456)

5. **后台 Shell 任务返回有限初始输出与查看提示**  
   Shell 命令转入后台后，不再仅返回“输出隐藏”，而是携带受长度约束的初始输出，并提示用户按 `Ctrl+B` 查看，修复输出上下文丢失问题。  
   [PR #30557](https://github.com/google-gemini/gemini-cli/pull/30557)

6. **为 simple-git 不安全配置标志增加回归测试**  
   对应生产修复已经落地，本 PR 补齐真实 simple-git guard 的测试覆盖，防止 Git 环境变量和扩展选项再次退化。  
   [PR #30459](https://github.com/google-gemini/gemini-cli/pull/30459)

7. **文件夹未完全扫描时明确标记为 truncated**  
   当目录结构的 `maxItems` 预算恰好耗尽于某个文件夹时，输出现在会正确展示截断状态，避免让用户误以为已查看完整目录。  
   [PR #30419](https://github.com/google-gemini/gemini-cli/pull/30419)

8. **修复追加提示时对非字符串文本的隐式字符串化**  
   `appendToLastTextPart()` 在部分 prompt part 的 `text` 字段并非字符串时会产生错误结果；修复后可避免构造出非法的模型请求内容。  
   [PR #30418](https://github.com/google-gemini/gemini-cli/pull/30418)

9. **Windows 下准确描述实际选中的 Shell**  
   面向模型的 `run_shell_command` 描述不再始终声称使用 `powershell.exe -NoProfile -Command`，而是准确反映 Windows PowerShell 5.1 等实际 shell 及其参数转义规则。该 PR 已关闭。  
   [PR #30312](https://github.com/google-gemini/gemini-cli/pull/30312)

10. **保留自定义模型别名的生成设置**  
    修复自定义别名指向或扩展 `flash-lite` 等模型层级时，`applyModelSelection()` 因比较具体模型名与层级名不相等而覆盖生成配置的问题。该 PR 已关闭。  
    [PR #30316](https://github.com/google-gemini/gemini-cli/pull/30316)

补充：Windows IDE CLI 路径引用修复已关闭，用于解决 VS Code、Positron 或 Antigravity 安装路径含空格时 `/ide install` 失败的问题。  
[PR #30390](https://github.com/google-gemini/gemini-cli/pull/30390)

## 5. 功能需求趋势

### Subagent 编排成为第一主线

社区正在从“是否支持 Subagent”转向更深入的工程化需求：

- 正确区分成功完成、达到 MAX_TURNS、异常退出和人工中止。
- 修复 generalist 委派后挂起的问题。
- 支持将本地 Subagent 放入后台运行，避免阻塞主会话。
- 探索并行 Subagent 与共享记忆。
- 通过 `settings.json` 自动发现或注册 Agent。
- 支持自定义 Agent 文件使用符号链接。
- 让 Subagent 轨迹可以通过 `/chat share` 查看和分享。  
  [后台运行需求 #22741](https://github.com/google-gemini/gemini-cli/issues/22741) · [共享内存 #18287](https://github.com/google-gemini/gemini-cli/issues/18287) · [轨迹分享 #22598](https://github.com/google-gemini/gemini-cli/issues/22598)

### 上下文控制与代码检索效率

- 评估 AST-aware 文件读取、搜索和代码库映射，以减少无效读取和轮次消耗。  
  [总览 #22745](https://github.com/google-gemini/gemini-cli/issues/22745) · [代码库映射 #22746](https://github.com/google-gemini/gemini-cli/issues/22746) · [AST 搜索与读取 #22747](https://github.com/google-gemini/gemini-cli/issues/22747)
- 引入“Tactful Extraction”，以分层、精确的检索替代整文件上下文倾倒；反馈显示单轮上下文基线约 36.6k tokens，大文件读取可能额外增加约 15k tokens。  
  [Issue #19561](https://github.com/google-gemini/gemini-cli/issues/19561)
- 工具数量过多时自动裁剪工具集合，避免触发 API 400。  
  [Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246)

### Browser Agent 能力与可靠性

- 配置继承：`settings.json` 必须真正作用于 Browser Agent。
- 会话恢复：浏览器 profile 被锁定时自动接管或恢复，而不是直接失败。
- 平台兼容：解决 Wayland 环境中的启动失败。
- CLI 交互：避免 Vite 等工具的交互式提示卡住 Agent。  
  [会话恢复 #22232](https://github.com/google-gemini/gemini-cli/issues/22232) · [Wayland #21983](https://github.com/google-gemini/gemini-cli/issues/21983)

### 安全与执行策略

- Browser Agent 和 MCP 服务的认证边界、令牌接收方及 scope 限制。
- A2A Server 的本地接口校验与路径穿越防护。
- 抑制 `git reset --hard`、`--force` 等破坏性命令。
- 在保留原生 Bash 能力的同时，引入零依赖 OS 沙箱和执行后意图路由。  
  [OS 沙箱与意图路由 #19873](https://github.com/google-gemini/gemini-cli/issues/19873)

### 任务管理与可观测性

- 用持久化文件 CRUD 替代仅存在于对话上下文中的 `WriteToDo`，缓解 context rot 和跨会话状态丢失。
- 在 `/bug` 报告中加入 Subagent 上下文。
- 增强 Agent 对 CLI 参数、快捷键及自身运行方式的“自我认知”。  
  [文件化任务跟踪 #18836](https://github.com/google-gemini/gemini-cli/issues/18836) · [Bug 报告上下文 #21763](https://github.com/google-gemini/gemini-cli/issues/21763) · [CLI 自我认知 #21432](https://github.com/google-gemini/gemini-cli/issues/21432)

### 模型与 IDE 体验

- 保留自定义模型别名及其生成参数配置。
- Windows IDE companion 安装需兼容含空格路径。
- Agent 需要准确理解实际 Shell，避免给用户错误命令或执行策略。  
  [Windows IDE 修复 #30390](https://github.com/google-gemini/gemini-cli/pull/30390)

## 6. 开发者关注点

1. **状态语义必须可信**  
   MAX_TURNS、异常退出或挂起不能被包装成 `GOAL/success`。错误状态会直接影响上层 Agent 决策、评测结果及用户信任。

2. **避免无期限阻塞**  
   Web Search、generalist 委派、Vite 交互提示以及浏览器锁都可能无限等待。超时、取消传播、重试终止和明确的失败原因成为刚需。

3. **配置继承不一致**  
   `settings.json` 中的 `maxTurns` 等关键参数未传递给 Browser Agent，反映配置系统存在定义、注册与执行层之间的断层。

4. **工具暴露规模需要治理**  
   工具过多会触发 API 400，同时也会稀释模型选择能力。社区期待按任务动态裁剪、工具分组或优先级机制。

5. **上下文和 token 成本持续受到关注**  
   大文件读取、AST 检索、精确提取和持久化任务跟踪，指向同一目标：减少无效上下文，同时保留可恢复状态。

6. **Agent 自主行为需要更安全的护栏**  
   除阻止破坏性 Git 命令外，社区还希望安全机制尊重用户主动选择的 YOLO 模式，避免“安全检查”与“明确授权”互相冲突。

7. **Subagent 调试与评估仍不便利**  
   用户无法方便查看 Subagent 轨迹，`/bug` 报告也缺少内部上下文。社区期待更透明的任务生命周期、失败原因和共享机制。

8. **跨平台细节仍会造成明显故障**  
   Wayland、Windows 路径含空格、Windows PowerShell 参数规则等兼容问题，分别影响浏览器 Agent、IDE 集成和命令执行。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-01**  
**数据范围：过去 24 小时内更新的 Releases、Issues 与 Pull Requests**

## 1. 今日速览

- 今日发布 **v1.0.118**，重点是默认折叠工具调用记录，并允许 SDK 会话排除会话自有扩展，改善终端可读性与扩展隔离。
- 过去 24 小时共有 **23 条 Issue 更新**，问题集中在 **Windows 兼容性、插件与 MCP 稳定性、认证与凭据安全、上下文管理**；同时没有新的 PR 更新。
- 今日新问题暴露了多个关键回归，包括 **Windows 插件 Hooks 失效、非交互模式缺少 `edit` 工具、AppContainer 无法执行 shell/git、Entra 登录窗口无法输入**。

---

## 2. 版本发布

### [v1.0.118](https://github.com/github/copilot-cli/releases/tag/v1.0.118)

**主要更新：**

- **工具调用记录默认采用简洁模式**
  - 每轮工具调用会折叠为一行。
  - 可通过 `Ctrl+O` 在折叠、分组和详细视图之间切换。
  - 可通过 `/settings` 中的 `timelineExpansion` 设置默认展开级别。

- **新增 SDK 会话选项**
  - 支持排除当前会话拥有的扩展，同时保留其他扩展来源，便于进行更细粒度的扩展隔离与测试。

### [v1.0.118-3](https://github.com/github/copilot-cli/releases/tag/v1.0.118-3)

该版本主要同步了以下变更：

- 默认展示简洁的工具调用记录，并支持不同时间线展开级别。
- 增加排除会话自有扩展的 SDK 会话选项。

---

## 3. 社区热点 Issues

> 本期没有新的 Pull Requests。以下按过去 24 小时内的关注价值与社区热度，选取 10 个值得跟踪的 Issue。

### 1. [Windows：插件 Hooks 自 1.0.114 起停止运行](https://github.com/github/copilot-cli/issues/5621)

- **状态：** OPEN
- **重要性：** 明确涉及从 **1.0.112 升级至 1.0.114 后出现的版本回归**，并在 1.0.115、1.0.117 中持续存在。
- **影响范围：** `sessionStart`、`preToolUse`、`Stop` 等插件 Hooks 无法执行，可能直接影响插件自动化、策略拦截和工作流编排。
- **社区反应：** 已有 1 个 👍，Issue 获得了首个关注。

### 2. [Windows AppContainer 中 shell 与 git 因“拒绝访问”而失败](https://github.com/github/copilot-cli/issues/5623)

- **状态：** OPEN
- **重要性：** 直接影响 Windows 沙箱和隔离代理场景。问题与全局命名空间中的 named pipe 权限有关，可能造成 CLI 在企业安全策略下无法执行基本开发命令。
- **影响范围：** Windows 11、Copilot CLI 1.0.117、AppContainer、`shell` 和 `git` 工具。
- **社区反应：** 今日新建，尚无评论和点赞，但属于基础执行链路问题，值得高优先级关注。

### 3. [Windows Credential Manager 被 MCP OAuth 条目填满](https://github.com/github/copilot-cli/issues/5591)

- **状态：** OPEN
- **重要性：** 大量 `copilot-mcp-oauth` / `copilot-keychain-chunk` 条目未清理，最终导致凭据库不可写，连带影响 `az devops login` 和 `cmdkey /add` 等其他应用。
- **影响范围：** Windows 凭据存储、OAuth/MCP 登录与跨应用稳定性。
- **社区反应：** 当前有 1 条评论、暂无点赞；问题已获得关注且有明确复现症状。

### 4. [macOS 上 Microsoft Entra 登录窗口无法输入或粘贴](https://github.com/github/copilot-cli/issues/5611)

- **状态：** OPEN
- **重要性：** 企业用户常用的 Entra 组织登录流程受阻，属于认证主链路上的高影响体验问题。
- **细节：** 输入框虽然显示光标，但键盘输入和 `Cmd+V` 均无效；用户仍可能绕过登录页进入组织登录对话框。
- **社区反应：** 3 条评论、暂无点赞，发布后已有一定讨论。

### 5. [Agent Plugins 1.0 中的 `.instructions.md` 与 `applyTo` 被忽略](https://github.com/github/copilot-cli/issues/5440)

- **状态：** OPEN
- **重要性：** Agent Plugins 1.0 虽能加载部分 skills、MCP servers、agents 和 hooks，但项目规则指令没有生效，可能导致代理行为与插件声明不一致。
- **影响范围：** `com.github.copilot/rules/`、`.instructions.md`、frontmatter `applyTo`。
- **社区反应：** 4 条评论、1 个 👍；属于插件规范兼容性问题，对插件作者影响较大。

### 6. [推理模型上下文在窗口的 30%–40% 处提前压缩](https://github.com/github/copilot-cli/issues/5607)

- **状态：** OPEN
- **重要性：** 上下文估算重复计入旧 reasoning tokens，导致 BYOK 推理模型频繁压缩。用户报告在 107 分钟内发生 19 次压缩。
- **影响范围：** 推理模型、长会话、工具密集型任务、上下文缓存与成本控制。
- **社区反应：** 3 条评论、暂无点赞；问题频率高，可能显著降低长会话效率。

### 7. [非交互模式即使显式允许 `edit`，模型工具目录中仍缺少它](https://github.com/github/copilot-cli/issues/5620)

- **状态：** OPEN
- **重要性：** `--available-tools` 的显式配置未被正确反映到模型请求中，破坏非交互脚本的可预期性。
- **影响范围：** Copilot CLI 1.0.117、`--available-tools`、临时 fixture 修改及自动化任务。
- **社区反应：** 今日更新，尚无评论和点赞，但属于参数契约与工具可用性问题。

### 8. [macOS VPN 分流 DNS 重连后，HTTP MCP 初始化无法恢复](https://github.com/github/copilot-cli/issues/5627)

- **状态：** OPEN
- **重要性：** 桌面应用中的长驻 `copilot-runtime --server --stdio` 进程在 VPN 切换后不能恢复 HTTP MCP 连接；独立 CLI 1.0.114 可以立即重连。
- **影响范围：** macOS VPN、split-DNS、桌面应用运行时、HTTP MCP。
- **社区反应：** 今日新建、1 条评论；报告附带了桌面应用侧的关联问题，信息较完整。

### 9. [OTel 子代理 Span 丢失 `gen_ai.usage.*` 并上报父模型名](https://github.com/github/copilot-cli/issues/5622)

- **状态：** OPEN
- **重要性：** 影响后台子代理的可观测性与成本核算。初始化阶段后的 Span 丢失 token usage，并错误报告父模型名称，可能造成遥测和账单分析失真。
- **影响范围：** OpenTelemetry、`task(..., mode: "background")`、子代理模型、token 计费统计。
- **社区反应：** 1 条评论、暂无点赞；属于较新的可观测性质量问题。

### 10. [沙箱凭据代理叶证书缺少 AKI，Python 3.13+ 严格校验失败](https://github.com/github/copilot-cli/issues/5619)

- **状态：** OPEN
- **重要性：** 启用沙箱并对指定主机注入凭据时，HTTPS 代理证书不符合严格 X.509 校验要求，导致 Python 3.13+ 应用在 `VERIFY_X509_STRICT` 下拒绝连接。
- **影响范围：** 沙箱凭据代理、TLS、Python 3.13+、企业安全验证。
- **社区反应：** 今日更新，尚无评论和点赞；问题涉及安全基础设施与兼容性，建议关注后续修复。

**其他值得留意的已关闭问题：**

- [SHIFT+ENTER 意外执行提示词，而非换行](https://github.com/github/copilot-cli/issues/1481)：28 条评论、19 个 👍，是本轮社区热度最高的键盘交互需求之一。
- [自定义主题与主题分享](https://github.com/github/copilot-cli/issues/1504)：9 条评论、26 个 👍，仍是高热度功能需求。
- [强制删除 Git 分支被错误归类且无需权限确认](https://github.com/github/copilot-cli/issues/4156)：已关闭，反映出破坏性操作的权限分类仍需严格审查。
- [iTerm2 中 Cmd+V 无法粘贴](https://github.com/github/copilot-cli/issues/4296)：已关闭，终端粘贴兼容性问题仍具普遍性。

---

## 4. 重要 PR 进展

过去 24 小时内 **没有新的 Pull Request 更新**，因此本期无 PR 功能或修复进展可汇总。

---

## 5. 功能需求趋势

### 5.1 插件系统兼容性与规范一致性

相关 Issues：

- [Agent Plugins 1.0 规则文件被忽略](https://github.com/github/copilot-cli/issues/5440)
- [Windows 插件 Hooks 回归](https://github.com/github/copilot-cli/issues/5621)

社区不仅关注“插件能否安装”，更关注插件规范中的 **rules、instructions、hooks、agents、MCP servers 是否被完整、跨平台地执行**。Windows Hooks 回归尤其说明插件生态仍需要更完善的跨平台测试矩阵。

### 5.2 MCP 连接、OAuth 与凭据生命周期管理

相关 Issues：

- [Windows Credential Manager 被 MCP OAuth 条目填满](https://github.com/github/copilot-cli/issues/5591)
- [Google Workspace MCP OAuth issuer 尾斜杠不匹配](https://github.com/github/copilot-cli/issues/4606)
- [macOS VPN 重连后 HTTP MCP 无法恢复](https://github.com/github/copilot-cli/issues/5627)
- [MCP 协议 ping 与刷新令牌复用问题](https://github.com/github/copilot-cli/issues/5079)

核心诉求是 MCP 生命周期管理：包括 **OAuth 标准化、令牌轮换、凭据清理、网络变化后的重连，以及跨服务兼容性**。

### 5.3 Windows 企业环境与沙箱支持

相关 Issues：

- [AppContainer 中 shell/git 拒绝访问](https://github.com/github/copilot-cli/issues/5623)
- [Windows 插件 Hooks 失效](https://github.com/github/copilot-cli/issues/5621)
- [Windows Credential Manager 写满](https://github.com/github/copilot-cli/issues/5591)

Windows 用户持续关注 **AppContainer、企业凭据库、插件 Hooks、命名管道权限** 等企业级部署条件。这些问题对个人使用影响有限，但对安全审计和大规模自动化具有较高优先级。

### 5.4 上下文管理、推理模型与成本可观测性

相关 Issues：

- [推理 token 被重复计入上下文估算](https://github.com/github/copilot-cli/issues/5607)
- [OTel 子代理 usage 属性丢失](https://github.com/github/copilot-cli/issues/5622)

社区需要更准确的 **上下文占用估算、推理 token 生命周期管理、子代理模型归因以及 token 使用统计**。这直接影响长会话稳定性、成本预算和故障排查。

### 5.5 自动化与非交互模式的可预测性

相关 Issues：

- [非交互模式缺少显式允许的 `edit` 工具](https://github.com/github/copilot-cli/issues/5620)
- [`--allow-tool` 规则文档不清晰](https://github.com/github/copilot-cli/issues/1482)
- [强制删除分支的权限分类错误](https://github.com/github/copilot-cli/issues/4156)

开发者希望 CLI 在脚本模式下做到 **配置即真实行为、权限边界清晰、危险操作不可绕过**。

### 5.6 终端交互、输入与个性化体验

相关 Issues：

- [SHIFT+ENTER 应换行](https://github.com/github/copilot-cli/issues/1481)
- [自定义主题支持](https://github.com/github/copilot-cli/issues/1504)
- [iTerm2 Cmd+V 粘贴异常](https://github.com/github/copilot-cli/issues/4296)
- [会话列表分隔条阻止选择最左侧文本](https://github.com/github/copilot-cli/issues/5624)

社区持续要求改善 **快捷键一致性、终端兼容性、主题扩展和无障碍体验**。

---

## 6. 开发者关注点

1. **升级后功能是否仍然可靠**  
   插件 Hooks 从 1.0.114 起失效，以及非交互模式工具目录变化，都表明开发者对版本升级后的回归非常敏感。

2. **权限与安全边界必须透明且不可绕过**  
   破坏性 Git 操作、非交互工具参数、凭据代理证书和 Credential Manager 污染等问题，核心诉求都是让系统行为可审计、可预测。

3. **MCP 必须在真实企业网络中稳定运行**  
   OAuth issuer、令牌轮换、VPN/DNS 变化、凭据清理等不再是边缘场景，而是 MCP 投入生产后的核心稳定性要求。

4. **长会话应减少无效压缩并准确统计成本**  
   推理 token 重复计数和子代理 usage 丢失，可能带来不必要的上下文压缩、额外模型成本以及错误的遥测结论。

5. **Windows 与 macOS 平台一致性仍需加强**  
   AppContainer、Hook 执行、登录窗口、粘贴和快捷键等问题显示，跨平台体验仍存在明显差异。

6. **CLI 的交互效率与可读性持续改善**  
   v1.0.118 默认折叠工具调用记录正契合这一需求；与此同时，简洁模式必须兼顾展开、排查和权限审计体验。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-01

## 1. 今日速览

过去 24 小时无新版本发布，但社区讨论集中在 **Windows/WSL 兼容性、会话隔离、模型路由与额度识别、Desktop/TUI 交互体验** 等方向。多个高关注问题已有对应修复 PR，包括按会话隔离提示词历史、正确识别 `localhost.`、避免 GUI 连续点击误触停止，以及保留导入会话的 fork 来源信息。

---

## 2. 版本发布

过去 24 小时内没有新的 OpenCode Release。近期 Issue 中涉及 **2.0.x、2.1.3、2.2.5、2.2.6、2.4.1**，显示当前问题分散在多个版本，Windows、WSL2 与 macOS 用户仍需关注版本差异。

---

## 3. 社区热点 Issues

### 1. ChatGPT 订阅额度充足，却仍提示共享额度超限
- **Issue**：[OpenCode 2.2.5 出现 ChatGPT 订阅共享限制错误](https://github.com/anomalyco/opencode/issues/62529)
- 用户在 macOS 上发送简单消息也收到 `subscription_sharing_usage_limit_exceeded`，但 ChatGPT Usage 页面显示 5 小时额度仍剩余 89%。
- 该 Issue 获得 **20 条评论、11 个赞**，是当日讨论热度最高的问题。
- **重要性**：涉及订阅共享策略、额度状态同步和请求路由判断，可能直接影响 ChatGPT 订阅用户的可用性。

### 2. Windows 每秒弹出黑窗口
- **Issue**：[Windows 启动的控制台进程持续闪黑窗](https://github.com/anomalyco/opencode/issues/52266)
- `git.exe` 等子进程约每秒创建一次可见控制台窗口，原因是 Windows `spawn` 未传入 `CREATE_NO_WINDOW`。
- 已有 **15 条评论、8 个赞**，且被指为旧问题 #22414、#31629 的重复反馈。
- **重要性**：这是长期存在且直接影响 Windows 日常使用体验的问题，表明进程启动策略仍缺乏系统级测试。

### 3. 提示词历史没有按会话隔离
- **Issue**：[message history isolation per session](https://github.com/anomalyco/opencode/issues/52154)
- 在不同 OpenCode 会话中按上箭头时，会召回其他会话最近发送的提示词。
- 获得 **12 条评论、13 个赞**。当天已有对应修复 PR：[fix: scope prompt history to the session](https://github.com/anomalyco/opencode/pull/67531)。
- **重要性**：历史串线可能把敏感上下文带入错误会话，属于会话隔离和隐私边界问题。

### 4. WSL2 粘贴图片静默失败
- **Issue**：[TUI 在 WSL 无剪贴板工具时粘贴图片失败](https://github.com/anomalyco/opencode/issues/49895)
- 未安装 `wl-clipboard`、`xclip` 时，Ctrl+V 无反应，也没有安装提示。
- 获得 **9 条评论、3 个赞**；相关纯文本粘贴超时问题也持续出现。
- **重要性**：WSL2 是 OpenCode 的重要开发环境，剪贴板兼容直接影响图像输入和多终端工作流。

### 5. Desktop 侧边栏终端输入延迟与 API 设计不足
- **Issue**：[Desktop sidebar terminal 输入延迟及 API 缺失](https://github.com/anomalyco/opencode/issues/67293)
- 报告称每次按键约有 **80 ms** 延迟，同时终端 API 缺少写入说明、仅支持文本读取且没有 scrollback。
- 该 Issue 创建于 11 月 30 日，已有 **8 条评论**，属于新出现但讨论迅速升温的问题。
- **重要性**：Desktop 内嵌终端是 OpenCode 与 IDE、Shell 工作流融合的关键入口，当前实现尚不足以支持可靠的 Agent 驱动。

### 6. Artifact 页面无法查询本地服务器
- **Issue**：[让 artifact 页面具备会话全文搜索能力](https://github.com/anomalyco/opencode/issues/67533)
- 本地服务器返回的 artifact 页面受到 sandbox CSP 和 opaque origin 限制，认证 Cookie 不会随请求发送，最终得到 `401`。
- 已有 **7 条评论**。
- **重要性**：本地 Web 页面与本地服务之间的安全隔离阻断了搜索、检索等可扩展能力，是 Desktop/Web 插件体系的重要架构问题。

### 7. Windows 重启后 Desktop 会话标签全部丢失
- **Issue**：[PC 重启后 session tabs 丢失](https://github.com/anomalyco/opencode/issues/64591)
- 冷启动时 tab strip 被裁剪为空，但会话本身仍保存在侧栏和搜索中。
- 获得 **7 条评论、1 个赞**。
- **重要性**：问题并非会话数据丢失，而是恢复顺序和状态加载竞态；会直接影响桌面端连续使用体验。

### 8. macOS 所选免费模型与实际请求模型不一致
- **Issue**：[Hy4 flash Free 被错误映射为 Step 5 并消耗 Go 配额](https://github.com/anomalyco/opencode/issues/67525)
- 用户明确选择免费模型，Desktop UI 也显示其已选中，但请求实际按 Step 5 发出，并触发 OpenCode Go 配额上限提示。
- 已有 **6 条评论**。
- **重要性**：这是模型选择、路由映射和额度展示之间的严重一致性问题，可能造成意外计费和配额消耗。

### 9. 子代理会话重新进入侧栏
- **Issue**：[Bring subagents back to the session sidebar](https://github.com/anomalyco/opencode/issues/57097)
- 用户希望 TUI、Desktop 和 Web 中恢复可点击的子代理会话列表。
- 获得 **6 条评论、5 个赞**；作者指出 V1 曾有相关实现，V2 迁移后反而丢失。
- **重要性**：随着后台 subagent 和 Code Mode 增强，子代理状态的可观测性正成为核心需求。

### 10. ACP 后台 Shell 命令缺少结构化完成事件
- **Issue**：[ACP emit structured lifecycle/completion updates](https://github.com/anomalyco/opencode/issues/67491)
- `shell` 工具将命令转为后台执行后，ACP 侧缺少清晰、结构化的生命周期与完成通知。
- 已有 **3 条评论**，但问题创建于当天。
- **重要性**：直接影响 IDE 集成中的任务状态跟踪、自动化编排和 Agent 对后台任务结果的可靠消费。

---

## 4. 重要 PR 进展

### 1. 按会话隔离提示词历史
- **PR**：[fix: scope prompt history to the session](https://github.com/anomalyco/opencode/pull/67531)
- 修复编辑器上下键会遍历全局提示词历史的问题，改为只使用当前会话的历史。
- 直接关联 [#52154](https://github.com/anomalyco/opencode/issues/52154)，是当日最直接的社区问题修复之一。

### 2. 修复导入会话时的 fork 来源信息
- **PR**：[fix(core): preserve fork provenance when importing sessions](https://github.com/anomalyco/opencode/pull/67541)
- 导入消息时恢复源会话 ID 和消息边界，使统计信息能区分复制历史与 fork 会话。
- **价值**：改善会话溯源、统计准确性和长工作流可审计性。

### 3. 修复 GUI 中连续点击 Send/Stop 的误操作
- **PR**：[fix(app): ignore Stop right after a Send click](https://github.com/anomalyco/opencode/pull/67542)
- 当发送按钮因输入框清空而切换成 Stop 时，短时间内的第二次点击不再立即停止任务。
- 对应需求 [#67443](https://github.com/anomalyco/opencode/issues/67443)，提升了 Desktop/Web GUI 的操作确定性。

### 4. 正确识别带尾点 localhost
- **PR**：[fix(cli): correctly identify localhost loopback URLs](https://github.com/anomalyco/opencode/pull/67420)
- 修复 `localhost.` 被错误判定为远程主机的问题。
- 另有并行实现：[fix(cli): treat trailing-dot localhost as loopback](https://github.com/anomalyco/opencode/pull/67539)，说明该缺陷近期获得了集中修复。

### 5. 展示多文件编辑权限中的所有文件
- **PR**：[fix(tui): show every file in a multi-file edit permission](https://github.com/anomalyco/opencode/pull/67535)
- 修复权限提示只读取 `metadata.files[0]`、遗漏其余文件的问题。
- **价值**：让用户能完整审查 Agent 的批量修改范围，降低误授权风险。

### 6. 保留被同名包占用的受保护插件
- **PR**：[fix(core): keep guarded plugins when a package reuses their ID](https://github.com/anomalyco/opencode/pull/67537)
- 当外部 package 使用受保护内部插件的 ID 时，不再错误移除 policy plugin 和 Console。
- 修复对应 [#58922](https://github.com/anomalyco/opencode/issues/58922)，增强插件身份隔离和内部安全机制可靠性。

### 7. Code Mode 更新逻辑使用目录中的选择结果
- **PR**：[fix(core): use catalog selections in updates](https://github.com/anomalyco/opencode/pull/67483)
- 确保更新命名空间时沿用 catalog 已选内容，并正确处理签名变化和超大 pinned 条目。
- **价值**：降低 Code Mode 更新过程中的状态漂移与条目遗漏。

### 8. 修复导入会话的 Code Mode 目录选择
- **PR**：[fix: use catalog selections in updates](https://github.com/anomalyco/opencode/pull/67483)
- 当新建或重开 Code Mode 命名空间时，更新循环可能生成与存储目录不同的签名，导致后续签名无法追踪。
- 该 PR 已关闭，预计已进入合并或维护者处理流程。

### 9. 在 Inbox 模式保留后台脚本运行状态
- **PR**：[fix(app): show sessions with running background scripts under Working in Inbox mode](https://github.com/anomalyco/opencode/pull/67536)
- 当 Code Mode 脚本仍在后台运行时，即使主会话 turn 已结束，Inbox 模式也不会把会话移出 “Working”。
- **价值**：提高后台任务状态可见性，避免用户误以为所有任务已经结束。

### 10. 改善会话目录被删除时的 Shell 错误提示
- **PR**：[fix(core): explain a removed session directory in shell errors](https://github.com/anomalyco/opencode/pull/65046)
- 在 `git worktree remove` 等外部操作删除工作目录后，Shell 错误会明确说明会话目录已经不存在。
- **价值**：减少模糊的 “Working directory does not exist” 类错误，便于用户恢复环境。

---

## 5. 功能需求趋势

### 会话管理与可观测性
- 子代理重新显示在侧栏；
- 会话按项目分组；
- 支持 `/handoff`，在全新上下文中继续长会话；
- 支持定时暂停、唤醒会话；
- 保留 fork 来源和消息边界；
- 导入会话保留正确的 provenance。

### Desktop、Web 与 IDE 集成
- Desktop 内嵌终端需要更低延迟和更完整的 SDK/API；
- Artifact 页面需要安全访问本地服务器；
- ACP 需要后台命令的结构化生命周期和完成事件；
- Desktop 会话需要稳定恢复、深链接打开及更完整的任务状态展示。

### 模型与 Provider 路由
- 明确展示 auto/fusion 路由最终选择的真实上游模型；
- 修复 Desktop 免费模型与实际请求模型不一致；
- 改进 ChatGPT 订阅共享额度的识别；
- 改善 OpenAI-compatible provider 在 `finish_reason` 后出现并行 tool call 时的兼容性。

### 剪贴板与跨平台兼容
- WSL2 需要支持图片、纯文本粘贴；
- Windows 需要消除子进程黑窗；
- Windows 权限提示需要恢复完整路径；
- macOS/iOS 需要完善语音识别语言设置。

### Agent 编排与扩展能力
- 子代理需要可见、可追踪、可等待；
- 插件需要提供交互式 HTML/JS；
- Code Mode 需要可靠的后台脚本状态和执行详情；
- 本地页面与插件生态需要更安全、明确的能力边界。

---

## 6. 开发者关注点

1. **跨平台稳定性仍是首要痛点**  
   Windows 黑窗、WSL 剪贴板、macOS 模型映射、iOS 语音识别等问题同时出现，说明 OpenCode v2 在多平台功能一致性上仍有明显缺口。

2. **会话隔离与状态恢复必须达到“可信赖”水平**  
   提示词历史串线、重启后标签丢失、后台任务提前退出、Desktop 响应慢于 TUI，均指向状态管理和客户端生命周期问题。

3. **用户需要知道 Agent 实际做了什么**  
   社区持续要求展示真实上游模型、所有待修改文件、后台脚本运行状态、子代理会话以及后台命令完成事件。核心诉求是增强执行过程的透明度和可审计性。

4. **Agent 操作权限与本地安全边界受到重视**  
   多文件权限提示不完整、本地 artifact 页面请求被拒绝、受保护插件可被同名包干扰，说明权限提示、插件隔离和 CSP 设计需要进一步加强。

5. **SDK/API 完整性影响生态扩展**  
   Desktop 终端 API 缺少写入协议和 scrollback，ACP 缺少后台任务事件，本地服务器页面又无法通过既定认证访问。插件和 IDE 集成开发者需要更稳定、文档化的接口。

6. **长会话与大型任务的管理成本上升**  
   `/handoff`、会话休眠、子代理侧栏、fork 来源保留等需求表明，用户开始把 OpenCode 用于更长、更复杂的任务，而不仅是单轮代码生成。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-12-01

## 今日速览

今日无新版本发布，过去 24 小时新增 **4 个 Issue**、更新 **39 个 PR**。讨论重点集中在 **serverless 网关安全、TypeScript SDK 稳定性、CI 覆盖缺口与本地模型接入**；PR 则集中完善 **TUI 交互、模型与 Provider 配置、记忆管理及 ACP 扩展能力**。

---

## 社区热点 Issues

> 过去 24 小时仅有 4 个 Issue 更新，以下按安全性、稳定性与工程覆盖率排序。

1. **Serverless Gateway 在鉴权前无限缓冲请求行与 Header**
   - 网关使用 `BufReader::read_line` 解析请求行和 Header，未限制单行长度。现有 `MAX_HEADER_LINES=64` 与 `MAX_BODY_BYTES=1 MiB` 分别限制 Header 数量和请求体大小，但无法阻止攻击者通过超长单行消耗内存。
   - 由于解析发生在路由与鉴权之前，攻击面暴露在认证边界之外，风险较高。
   - Issue 已有 **1 条评论**，其余 Issue 暂无评论。
   - [Issue #2459](https://github.com/1jehuang/jcode/issues/2459)

2. **TypeScript SDK 遇到 JSON `null` 帧时发生未捕获异常**
   - `JSON.parse("null")` 是合法输入，`NdjsonDecoder.push()` 因此返回 `null`；客户端随后将其强制转换为 `ServerFrame` 并访问 `reply_to`，触发 `TypeError`。
   - 该问题可能直接中断 socket 数据处理流程，说明 SDK 对服务端异常帧或协议边界缺少防御性处理。
   - [Issue #2460](https://github.com/1jehuang/jcode/issues/2460)

3. **`jcode-serverless-tui` 缺少 CI、Clippy 与测试覆盖**
   - 该 crate 已加入 workspace，但并非 workspace default member，根包也不依赖它，导致从仓库根目录执行的 `cargo check --all-targets` 等命令会静默跳过该模块。
   - 问题不只是“缺测试”，而是现有 CI 拓扑无法保证 Serverless TUI 持续可构建，可能引入回归与维护盲区。
   - [Issue #2457](https://github.com/1jehuang/jcode/issues/2457)

4. **将 Rapid-MLX 添加为内置本地 Provider Profile**
   - Rapid-MLX 是面向 Apple Silicon MLX 模型的本地 OpenAI 兼容服务，默认监听 `http://127.0.0.1:8000/v1`，无需 API Key，并可通过 `/v1/models` 查询模型。
   - 需求反映社区对 **Apple Silicon 本地推理、低门槛接入及离线开发体验** 的持续需求。
   - Issue 暂无评论。
   - [Issue #2463](https://github.com/1jehuang/jcode/issues/2463)

---

## 重要 PR 进展

1. **ACP 增加可选 `_jcode/*` 扩展协议**
   - 扩展覆盖运行中会话转向、子代理线程、后台任务以及用量信息展示，协议说明位于 `docs/acp-jcode-extension.md`。
   - 这为第三方 ACP 客户端接入 jcode 的运行时能力提供了标准化接口。
   - PR 状态：**已关闭**，具体合并状态需结合仓库提交记录确认。
   - [PR #2466](https://github.com/1jehuang/jcode/pull/2466)

2. **新增 `/memory_optimize`，压缩、合并并清理记忆存储**
   - 在当前会话中以正常模型回合调用既有记忆工具，对冗长、近重复和陈旧记忆进行优化，不新增宿主机侧写协议。
   - 目标是控制长期运行会话中的记忆膨胀，提升检索质量与上下文利用率。
   - [PR #2437](https://github.com/1jehuang/jcode/pull/2437)

3. **TUI 动画按可服务能力节流**
   - 仅当轻量级局部重绘能够跟上时，才按动画频率唤醒运行循环，避免已发布行较少时仍持续触发无效刷新。
   - 该改动直接面向 TUI 性能、耗电与“菜单看似卡住”的问题。
   - [PR #2284](https://github.com/1jehuang/jcode/pull/2284)

4. **信息面板、记忆强度与运行时模型行统一完善**
   - 新增 Overview 折叠组件、`agents.memory_effort` sidecar 配置，以及运行时模型行展示；同时支持环境变量 `JCODE_MEMORY_EFFORT`。
   - 改动将记忆提取的推理强度从模型选择中解耦，便于针对不同后端精细控制成本与质量。
   - [PR #1709](https://github.com/1jehuang/jcode/pull/1709)

5. **安装流程同步 `builds/manifest.json` 的稳定版本字段**
   - 为 `install.sh` 等三条安装路径加入 `sync_manifest_stable`，修复自开发晋级流程移除后稳定版本字段长期陈旧、可能指向已清理版本的问题。
   - 这是影响发布分发可靠性的重要修复。
   - [PR #1392](https://github.com/1jehuang/jcode/pull/1392)

6. **新增 `/theme` 命令与自定义主题调色板**
   - 支持浅色、深色及自定义主题文件，并可根据终端偏好自动选择。
   - 主题被改为数据驱动，而非在样式代码中硬编码，有利于后续扩展更多主题能力。
   - [PR #1877](https://github.com/1jehuang/jcode/pull/1877)

7. **自定义 OpenAI 兼容 Provider 支持逐模型配置**
   - Provider 可为每个模型设置 `display_name`、reasoning override 和 effort，解决混合模型层级网关中所有模型都只显示原始 ID 的问题。
   - 该能力增强了 jcode 对自建网关及多模型路由的适配性。
   - [PR #1879](https://github.com/1jehuang/jcode/pull/1879)

8. **TUI 模型切换持久化至 `config.toml`**
   - 模型选择不再仅在当前会话有效，本地与远程模式均会写回配置，重启后可恢复。
   - 改动覆盖本地、远程及重新启动路径测试，修复了影响日常使用连续性的基础体验问题。
   - [PR #1881](https://github.com/1jehuang/jcode/pull/1881)

9. **修复 Herdr WebUI 面板中的 Mermaid 与数学公式字形泄漏**
   - 浏览器终端无法绘制 Kitty 协议使用的 Unicode 占位符，导致私有使用区字形与组合字符直接泄漏到界面。
   - 修复后，Mermaid 图和数学块在相关面板中使用面板安全的渲染路径。
   - [PR #2455](https://github.com/1jehuang/jcode/pull/2455)

10. **Bedrock 默认模型不再降级到旧目录模型**
    - 引入 `bedrock_promoted_default` 下限，只有在目录中出现严格更新的 Claude 前沿版本时才替换旗舰默认模型。
    - 该修复避免目录刷新意外降低默认模型能力。
    - [PR #1946](https://github.com/1jehuang/jcode/pull/1946)

---

## 功能需求趋势

1. **本地模型与多 Provider 接入**
   - Rapid-MLX 需求与自定义 OpenAI 兼容 Provider 配置共同表明，社区希望 jcode 更顺畅地支持本地推理、Apple Silicon、混合模型网关和逐模型策略。
   - [Issue #2463](https://github.com/1jehuang/jcode/issues/2463) · [PR #1879](https://github.com/1jehuang/jcode/pull/1879)

2. **Serverless 与远程运行能力**
   - Serverless Gateway 安全、TUI CI 覆盖和 ACP 扩展是今日最集中的工程方向，目标是让远程部署、客户端集成和持续交付更加可靠。
   - [Issue #2459](https://github.com/1jehuang/jcode/issues/2459) · [Issue #2457](https://github.com/1jehuang/jcode/issues/2457) · [PR #2466](https://github.com/1jehuang/jcode/pull/2466)

3. **TUI 可用性与信息密度**
   - 主题、折叠面板、文件提及选择器、恢复会话排序、内联问答、模型选择器快捷键及 TPS 开关，反映出用户对终端交互效率的关注。
   - [PR #1877](https://github.com/1jehuang/jcode/pull/1877) · [PR #1709](https://github.com/1jehuang/jcode/pull/1709) · [PR #1889](https://github.com/1jehuang/jcode/pull/1889) · [PR #1815](https://github.com/1jehuang/jcode/pull/1815) · [PR #1852](https://github.com/1jehuang/jcode/pull/1852) · [PR #1875](https://github.com/1jehuang/jcode/pull/1875) · [PR #1708](https://github.com/1jehuang/jcode/pull/1708)

4. **长期会话的记忆治理**
   - `/memory_optimize` 与可配置的 memory effort 显示，社区关注点正从“能记住”转向“记忆质量、成本、推理强度和可维护性”。
   - [PR #2437](https://github.com/1jehuang/jcode/pull/2437) · [PR #1709](https://github.com/1jehuang/jcode/pull/1709) · [PR #1875](https://github.com/1jehuang/jcode/pull/1875)

5. **配置持久化与生态兼容性**
   - 模型切换持久化、Manifest 同步、Cursor ACP、Provider Header 覆盖等需求共同指向更稳定的配置生命周期和更广泛的第三方工具兼容。
   - [PR #1881](https://github.com/1jehuang/jcode/pull/1881) · [PR #1392](https://github.com/1jehuang/jcode/pull/1392) · [PR #1873](https://github.com/1jehuang/jcode/pull/1873) · [PR #1872](https://github.com/1jehuang/jcode/pull/1872)

---

## 开发者关注点

- **认证前资源限制仍是高优先级问题**：请求行和 Header 的单行长度未受限，可能造成内存耗尽；建议加入明确行长上限、读取超时及超限后的安全响应。
  - [Issue #2459](https://github.com/1jehuang/jcode/issues/2459)

- **SDK 需要建立严格的协议边界**：合法 JSON 不等于合法协议帧。TypeScript 客户端应在解码后校验对象结构，并对 `null`、非对象及缺失字段进行显式处理。
  - [Issue #2460](https://github.com/1jehuang/jcode/issues/2460)

- **CI 必须覆盖所有实际发布组件**：仅声明 workspace membership 不足以保证质量，应将 Serverless TUI 纳入默认检查、Clippy 和测试矩阵。
  - [Issue #2457](https://github.com/1jehuang/jcode/issues/2457)

- **本地 AI 推理体验需要更低配置成本**：Rapid-MLX 的无 Key、OpenAI 兼容设计降低了接入门槛，内置 Profile 可显著减少手工配置。
  - [Issue #2463](https://github.com/1jehuang/jcode/issues/2463)

- **远程协议扩展正在加速**：ACP 的 steer、subagents、background tasks 与 usage 能力表明，jcode 正从单机终端客户端向可被其他 Agent 平台编排的运行时演进。
  - [PR #2466](https://github.com/1jehuang/jcode/pull/2466)

- **性能优化开始关注“有界刷新”而非单纯提高刷新率**：TUI 动画节流说明开发者更重视帧预算、输入响应和低负载表现。
  - [PR #2284](https://github.com/1jehuang/jcode/pull/2284)

- **配置项需要可预测且可恢复**：模型选择持久化、主题切换、逐模型推理参数及发布 Manifest 同步，体现出用户对配置不丢失、升级后行为一致的强烈诉求。
  - [PR #1881](https://github.com/1jehuang/jcode/pull/1881) · [PR #1877](https://github.com/1jehuang/jcode/pull/1877) · [PR #1879](https://github.com/1jehuang/jcode/pull/1879) · [PR #1392](https://github.com/1jehuang/jcode/pull/1392)

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# pi 社区动态日报｜2026-12-01

## 今日速览

过去 24 小时无新版本发布，但社区集中处理了两类高优先级问题：一是 `cross-spawn 7.0.6` 暴露 Windows 命令注入漏洞（GHSA-GHV9-86VM-4V8M），涉及当前 `latest` 版本，影响范围较大；二是上下文压缩、模型切换及大 transcript 重渲染等稳定性与性能问题持续发酵。同期，llama.cpp 模型发现、Google Vertex 流式工具调用、GitHub Copilot 模型刷新和 MCP 配置 Schema 等能力正在推进。

---

## 社区热点 Issues

### 1. Windows 依赖 `cross-spawn` 存在严重命令注入漏洞
- **Issue**： [#12729](https://github.com/earendil-works/pi/issues/12729) / [#12722](https://github.com/earendil-works/pi/issues/12722)
- **重要性**：当前 `pi-coding-agent 1.7.0` 与 `pi-mcp` 精确锁定 `cross-spawn 7.0.6`，命中 critical 级漏洞 GHSA-GHV9-86VM-4V8M；Windows 上通过批处理文件存在命令注入风险。
- **社区反应**：两个 Issue 均在 12 月 1 日快速建立，并已有对应升级至 `cross-spawn 7.1.x` 的修复 PR。

### 2. 大型 transcript 每帧重渲染，resize 会重新发送全部内容
- **Issue**： [#9549](https://github.com/earendil-works/pi/issues/9549)
- **重要性**：在 Windows 11、双逻辑核心环境下，大 transcript 会持续占满一个 CPU 核；终端缩放还可能触发整份 transcript 重发，直接影响长会话的交互性能。
- **社区反应**：以 21 条评论成为本期热度最高的 Issue，修复被标记为 `inprogress` 和 `fullscreen`，说明社区对长会话性能问题关注度很高。

### 3. Compaction 工具循环会静默结束，而非继续压缩
- **Issue**： [#12076](https://github.com/earendil-works/pi/issues/12076)
- **重要性**：接近上下文窗口上限时，Pi 可能反复尝试 compaction，却不给出明确错误，导致任务无提示中止。该问题直接影响长任务能否稳定执行。
- **社区反应**：已有 5 条评论，主要围绕工具循环、vLLM 行为和压缩失败后的恢复策略展开讨论。

### 4. 压缩后模型切换仍沿用上一模型的 usage
- **Issue**： [#12723](https://github.com/earendil-works/pi/issues/12723)
- **重要性**：从代理模型切换至 1M 上下文模型后，Pi 仍使用旧模型 token 统计进行预请求压缩检查，可能误判上下文过长并触发不必要压缩，甚至导致请求被提供商拒绝。
- **社区反应**：Issue 当日关闭，表明已有可落地修复；它揭示了多模型工作流中 token 统计与压缩状态绑定过紧的问题。

### 5. 同一消息切片可能产生两份压缩摘要
- **Issue**： [#12716](https://github.com/earendil-works/pi/issues/12716)
- **重要性**：阈值压缩缺少 in-flight 防护，9 秒内对相同 `firstKeptEntryId` 和 `tokensBefore` 发起两次总结，不仅浪费费用，还可能造成重复或不一致的会话状态。
- **社区反应**：Issue 当日关闭。社区重点反馈是压缩逻辑需要具备并发锁和幂等性。

### 6. OpenAI 偶发丢弃 reasoning items
- **Issue**： [#12367](https://github.com/earendil-works/pi/issues/12367)
- **重要性**：升级至 Pi 1.6.0 后，部分会话出现 `prefix_mismatch`，导致 OpenAI reasoning items 被丢弃，影响推理连续性及会话恢复。
- **社区反应**：累计 6 条评论并已关闭，属于 Provider 兼容性与会话状态同步问题。

### 7. 第三方 Anthropic 代理返回空 thinking block 时触发 400
- **Issue**： [#12718](https://github.com/earendil-works/pi/issues/12718)
- **重要性**：部分 Anthropic-compatible 代理会保留有效 `signature`，但清空 `thinking` 文本；Pi 下一轮原样回传该块后被 Anthropic 拒绝。
- **社区反应**：Issue 当日关闭。核心诉求是对空 thinking 内容进行过滤或规范化，提高对第三方代理的兼容性。

### 8. Windows Git Bash 会静默截断长 RPC bash 命令
- **Issue**： [#12340](https://github.com/earendil-works/pi/issues/12340)
- **重要性**：超过约 8,336 字符的 RPC 命令可能只执行前半段，并错误返回 `exitCode: 0`、`truncated: false`，造成严重的数据一致性与误判风险。
- **社区反应**：已有 4 条评论；相关修复通过环境变量传递 Windows Bash 命令，Issue 已关闭。

### 9. Bedrock “Too many tokens” 节流未自动重试
- **Issue**： [#12573](https://github.com/earendil-works/pi/issues/12573)
- **重要性**：Pi 只重试 “Too many requests”，没有覆盖同为 HTTP 429 的 token 限流，长任务容易因此中断。
- **社区反应**：2 条评论，已有对应修复 PR，并已合并关闭。

### 10. RPC 模式启动阶段的扩展对话框无法响应
- **Issue**： [#12147](https://github.com/earendil-works/pi/issues/12147)
- **重要性**：`session_start` 期间弹出的扩展 UI 会收到 `extension_ui_request`，但 RPC 客户端没有机会返回 `extension_ui_response`，Pi 随后直接退出。
- **社区反应**：3 条评论。该问题暴露出 RPC 模式与扩展交互协议之间缺少完整的生命周期衔接。

---

## 重要 PR 进展

### 1. 修复 Windows `cross-spawn` 严重漏洞
- **PR**： [#12722](https://github.com/earendil-works/pi/pull/12722)
- 将依赖升级到 `cross-spawn 7.1.x`，修复 GHSA-GHV9-86VM-4V8M 涉及的 Windows 命令注入风险。
- **状态**：已关闭，属于当天最高优先级的安全修复。

### 2. 修复 Input 与 `/tree` 搜索遗漏 shifted/CSI-u 字符
- **PR**： [#12728](https://github.com/earendil-works/pi/pull/12728)
- 在输入框和树搜索中接入 `decodePrintableKey()`，支持 xterm、tmux、VS Code、GNOME Terminal、Apple Terminal 等环境中的大写字母及 shifted 可打印字符。
- **状态**：开放中，对应 [#12727](https://github.com/earendil-works/pi/issues/12727)。

### 3. OAuth 回调服务器关闭时清理残留 socket
- **PR**： [#12725](https://github.com/earendil-works/pi/pull/12725)
- 在 OAuth callback 响应中发送 `Connection: close`，并在关闭时清理剩余 socket，避免同一进程后续 `/login` 受浏览器预连接残留影响。
- **状态**：开放中。

### 4. Durable 索引字段改为纯文本存储
- **PR**： [#12682](https://github.com/earendil-works/pi/pull/12682)
- 修复 SQLite 索引字段被写成 JSON 字符串字面量的问题，例如 `tasks.kind` 实际保存为 `"pi.tool"`，降低手工查询和数据迁移成本。
- **状态**：开放中，标记为 `inprogress`。

### 5. `/model` 显示可自动加载的未加载 llama.cpp 模型
- **PR**： [#12730](https://github.com/earendil-works/pi/pull/12730)
- 从 Hugging Face cache 和 `--models-dir` 展示未加载模型；启用自动加载时，路由器会在首次请求时加载所选模型。
- **状态**：开放中，与 llama.cpp 路由体验改进直接相关。

### 6. 简化 llama.cpp 安装配置指南
- **PR**： [#12005](https://github.com/earendil-works/pi/pull/12005)
- 补充桌面端配置路径与直接的 `llama serve` 启动方式，并明确默认按需加载及 `--no-models-autoload` 的用途。
- **状态**：开放中。

### 7. 修复 GitHub Copilot 模型刷新后仍被隐藏
- **PR**： [#12325](https://github.com/earendil-works/pi/pull/12325)
- 调整 `filterModels` 与模型目录刷新逻辑，使新发布、管理员新启用或 token 刷新后出现的 Copilot 模型能正确显示。
- **状态**：开放中，对应 [#11006](https://github.com/earendil-works/pi/issues/11006)。

### 8. 发布 `mcp.json` JSON Schema
- **PR**： [#12706](https://github.com/earendil-works/pi/pull/12706)
- 在 `https://pi.dev/schemas/mcp.schema.json` 发布 MCP 配置 Schema，并新增共享的 `./config-schema` 导出，便于编辑器校验和配置复用。
- **状态**：开放中，对应 [#12563](https://github.com/earendil-works/pi/issues/12563)。

### 9. 修复 Bedrock token 节流自动重试
- **PR**： [#12574](https://github.com/earendil-works/pi/pull/12574)
- 将 `Too many tokens` 纳入可重试限流条件，与 `Too many requests` 保持一致。
- **状态**：已关闭。

### 10. 改进 Windows 长 Bash 命令传递方式
- **PR**： [#12707](https://github.com/earendil-works/pi/pull/12707) / [#12369](https://github.com/earendil-works/pi/pull/12369)
- 通过环境变量向 `pi-env` daemon 和 coding agent 传递 Windows Bash 命令，避免 Git Bash、MSYS2、Cygwin 命令行长度及换行解析导致静默截断。
- **状态**：均已关闭，是 Windows 远程执行稳定性的关键修复。

---

## 功能需求趋势

### 1. Provider 与新模型生态
- 社区持续要求扩展模型来源和模型目录能力：
  - 将 OpenCode Go 决策模型加入分类器：[ #12484](https://github.com/earendil-works/pi/issues/12484)
  - 修复 `opencode-go` 模型目录漂移及模型无法删除：[ #12717](https://github.com/earendil-works/pi/issues/12717)
  - 支持 Google AI Ultra 计划：[PR #12614](https://github.com/earendil-works/pi/pull/12614)
  - 修复 Google Vertex 流式函数参数处理：[ #12621](https://github.com/earendil-works/pi/issues/12621)
- 总体方向是：模型发现、账户权益识别、动态目录同步和流式协议兼容需要形成统一机制。

### 2. 上下文压缩与长会话可靠性
- 热门 Issue 几乎都指向压缩链路的边界条件：
  - 工具循环中静默终止：[ #12076](https://github.com/earendil-works/pi/issues/12076)
  - 切换模型后使用旧 usage：[ #12723](https://github.com/earendil-works/pi/issues/12723)
  - 同一摘要切片重复压缩：[ #12716](https://github.com/earendil-works/pi/issues/12716)
  - 压缩切点未等待 assistant turn 完成：[ #12514](https://github.com/earendil-works/pi/issues/12514)
- 需求已经从“能否压缩”转向“压缩是否幂等、并发安全、模型切换后是否准确、失败是否可恢复”。

### 3. TUI 性能与终端兼容性
- 大 transcript 高 CPU 重绘：[ #9549](https://github.com/earendil-works/pi/issues/9549)
- shifted/CSI-u 输入兼容：[ #12727](https://github.com/earendil-works/pi/issues/12727)
- `@` 文件自动补全解析以 `-` 开头的路径：[PR #12720](https://github.com/earendil-works/pi/pull/12720)
- Windows 终端 EIO/EPIPE 后代理直接退出：[ #12317](https://github.com/earendil-works/pi/issues/12317)
- 社区希望 TUI 在超长会话、resize、复杂终端和 Windows 环境下都能稳定工作。

### 4. 工具调用、Codemode 与 Prompt Cache
- Codemode 隐藏工具重新声明会破坏 prompt cache：[ #11114](https://github.com/earendil-works/pi/issues/11114)
- Codemode 解析错误缺少源码上下文，模型只能盲目重试：[ #12510](https://github.com/earendil-works/pi/issues/12510)
- Codemode 本地变量与隐藏参数冲突已有修复：[PR #11878](https://github.com/earendil-works/pi/pull/11878)
- 核心需求是：提高工具声明稳定性、缓存命中率，并让错误输出足以支持模型自主修复。

### 5. MCP 能力扩展
- 社区希望支持 MCP Prompts / Skills：[ #11439](https://github.com/earendil-works/pi/issues/11439)
- `mcp.json` 正在补齐 JSON Schema：[PR #12706](https://github.com/earendil-works/pi/pull/12706)
- 方向包括标准协议完整性、配置校验、编辑器集成，以及与扩展系统的进一步融合。

### 6. 扩展与自动化工作流
- RPC 模式无法回答启动期扩展对话框：[ #12147](https://github.com/earendil-works/pi/issues/12147)
- `ui.custom` 的 blocked 信息未进入 `ui_prompt_start`：[ #11924](https://github.com/earendil-works/pi/issues/11924)
- 显式 prompt template 因后缀不匹配被跳过时缺少诊断：[ #12731](https://github.com/earendil-works/pi/issues/12731)
- 社区更关注扩展协议的一致性、可诊断性和自动化可操作性。

### 7. 本地模型与沙箱
- llama.cpp 模型发现和配置体验持续改进：[PR #12730](https://github.com/earendil-works/pi/pull/12730)、[PR #12005](https://github.com/earendil-works/pi/pull/12005)
- 社区提出在 Windows 上集成 OpenShell sandbox：[ #12715](https://github.com/earendil-works/pi/issues/12715)
- 本地推理与安全执行环境的结合，是后续重要演进方向。

---

## 开发者关注点

1. **安全依赖必须快速升级**  
   `cross-spawn` 漏洞直接影响 Windows 用户，且当前 `latest` 版本即受影响。依赖精确锁定使安全更新传播更慢，值得关注后续 `1.7.x` 修复版本发布。

2. **长会话压缩缺乏可靠的状态边界**  
   多个压缩问题都涉及模型切换、并发触发、切点判定和 usage 统计。开发者需要更明确的压缩状态机、in-flight 锁，以及按当前模型重新计算上下文。

3. **Provider 差异正在成为主要兼容成本**  
   OpenAI reasoning prefix、Anthropic thinking block、Gemini/Vertex 流式参数、Bedrock 限流文案均存在差异。统一错误元数据和规范化消息转换，比逐 Provider 打补丁更具长期价值，相关契约需求见 [#11071](https://github.com/earendil-works/pi/issues/11071)。

4. **Windows 是问题集中区**  
   长命令截断、终端错误退出、进程树清理、批处理命令注入以及 sandbox 支持均指向 Windows。相关修复需要持续回归测试，尤其应覆盖 Git Bash、MSYS2、Cygwin、ConPTY 和 PowerShell。

5. **性能问题不能只靠降低重绘频率**  
   大 transcript 问题涉及全量重渲染及 resize 时整份重发。更理想的方案可能包括虚拟化渲染、增量更新、事件合并和重放去重，而不仅是节流。

6. **缓存稳定性直接影响成本和延迟**  
   Codemode 工具声明变化、DeepSeek system message 合并、重复 compaction 都会破坏或浪费 prompt cache。模型目录和工具 schema 应尽量保持稳定、局部变化且可预测。

7. **配置与状态应进一步规范化**  
   社区希望把机器写入状态从 `settings.json` 分离到独立文件：[ #12158](https://github.com/earendil-works/pi/issues/12158)；同时 `mcp.json` Schema 正在补齐。配置校验、状态隔离和自动迁移将提升可维护性。

8. **错误信息需要真正帮助模型恢复**  
   Codemode 缺少源码片段、prompt template 被静默跳过、压缩循环无提示退出，都会迫使模型或用户盲目重试。社区期待错误信息携带上下文、候选修复及明确状态。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*