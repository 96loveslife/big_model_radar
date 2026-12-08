# AI CLI 工具社区动态日报 2026-12-08

> 生成时间: 2026-12-08 10:30 UTC | 覆盖工具: 8 个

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

**分析日期：2026-12-08｜范围：过去 24 小时 GitHub 社区动态**

> 说明：Issue、PR 数量按各日报所列“主要/重要条目”统计，不等同于仓库全部新增或更新总量，适合用于观察社区重点和相对活跃度，不宜作为精确提交量指标。

---

## 1. 生态全景

AI CLI 已从“终端中的代码补全工具”快速演化为具备**多模型路由、沙箱执行、浏览器操作、MCP 扩展、子代理编排和长任务恢复能力**的 Agent 平台，但可靠性仍是各项目共同短板。今日反馈高度集中在任务状态误报、权限边界漂移、长会话压缩失控、Windows 兼容性和 MCP/OAuth 生命周期等环节。

各工具都在加速工程化：Codex 一天发布 8 个 Alpha，Claude Code、Gemini CLI、Copilot CLI、OpenCode 和 jcode 均持续高频迭代。竞争重点正从单纯的模型能力，转向**能否安全、可恢复、可观测地完成真实任务**。与此同时，工具调用协议不统一、Windows/企业环境适配、订阅计费异常等问题，正成为阻碍规模化落地的现实瓶颈。

---

## 2. 各工具活跃度对比

| 工具 | 今日 Issues 数¹ | 今日 PR 数¹ | Release 情况 | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 13 | 2 | `v2.1.339`：Haiku 5.5、跨账号会话安全提示 | 高 |
| **OpenAI Codex** | 10 | 10 | 8 个 Rust Alpha：`alpha.33`～`alpha.40` | **极高，快速收敛阶段** |
| **Gemini CLI** | 10 | 10 | 1 个 Nightly：GCP 沙箱镜像生命周期标签 | **极高，工程修复密集** |
| **GitHub Copilot CLI** | 10 | 1 | 3 个版本：`v1.0.123-0/-1/-2` | 高 |
| **Kimi Code CLI** | 0 | 0 | 无活动 | 低/静默 |
| **OpenCode** | 10 | 10 | `v2.4.6`：Gemini 原生音视频读取 | **极高，客户端重构密集** |
| **jcode** | 6 | 10 | `v1.5.0`：自有账号 Serverless 会话 | 高 |
| **pi** | 10 | 10 | 无新版本 | 高，底层可靠性建设活跃 |

¹ 为日报展示的重点条目数，不代表 GitHub 全量更新数。

### 活跃度解读

- **Codex、Gemini CLI、OpenCode** 的重点 PR 数均达到 10，且分别处于快速发版、Rust 客户端演进和工程修复阶段，是今日最活跃的一组。
- **Claude Code、Copilot CLI** 的产品发布频率高，且各自有 10 个热点 Issue，说明用户覆盖面广，但核心矛盾已转向跨平台和权限控制。
- **jcode** 社区规模相对较小，但 10 条重要 PR 集中于 Provider、ACP、会话管理和安全隔离，迭代密度很高。
- **pi** 没有新版本，却在压缩、进程回收、Provider 和扩展 API 上持续推进，属于稳定性优先的底层建设。
- **Kimi Code CLI** 过去 24 小时无活动，短期缺乏可见生态信号；这不等同于项目停滞，但当日竞争力难以评估。

---

## 3. 共同关注的功能方向

### 3.1 Agent 状态正确性与长任务可恢复性

这是当前最强烈的跨工具共性需求。

- **Claude Code**：模型扩大委派和审查范围；后台代理停止后仍试图恢复；失败命令与额外自检造成 Token 浪费。
- **Codex**：请求返回 HTTP 200 后流中断，却误报模型容量不足；社区明确提出 durable Job、断点恢复和工作区重新验证。
- **Gemini CLI**：子代理达到 `MAX_TURNS` 后仍被报告为 `success / GOAL`；generalist agent 在简单任务中无限挂起。
- **OpenCode**：ACP 提前结束长任务流式响应；后台 shell 与子代理合并时可能丢失早期终端回复。
- **pi**：自动压缩失败后无限重试；模型切换超过上下文窗口后可能压缩死锁。
- **Copilot CLI**：长时间推理期间不能及时消费 steering 消息，用户希望识别推理停滞和循环。

**决策含义：** 评估 Agent 时，基准不应只关注“最终是否生成正确答案”，还应覆盖任务状态语义、失败可判定性、断点恢复和工作区重新验证。

### 3.2 沙箱、权限与安全边界

多个工具都在补强默认安全策略，但“配置存在”和“策略实际生效”之间仍有断层。

- **Claude Code**：Arch merged-usr 上的 `bwrap` 沙箱失效；社区要求限制 WebFetch 只能访问对话明确给出的 URL。
- **Codex**：Local Work 启用网络访问后仍强制 `CODEX_SANDBOX_NETWORK_DISABLED=1`；Windows 更新后所有本地命令无法执行。
- **Gemini CLI**：推进零依赖 OS 沙箱；强化 A2A Bearer Token、`Host`/`Origin` 校验和 restore 路径穿越防护。
- **Copilot CLI**：`sandbox`、`disabledSkills` 和阻塞式 Hook 未按预期生效；Hook 超时或异常时存在“失败开放”风险。
- **jcode**：Auth Proxy 凭据读取绑定授权 Grant Provider，避免跨 Provider 凭据串用。

**决策含义：** 企业采用应优先审查权限默认策略、失败模式、网络边界、路径规范化和 Hook 行为，而不仅是确认功能中存在“沙箱”开关。

### 3.3 MCP 生命周期与身份认证稳定性

MCP 已成为事实上的扩展协议，但实现质量差异明显。

- **Claude Code**：插件清单、`prompt.edit`、Session resume 后动态工具注册等生命周期不一致。
- **Codex**：Windows 下支持 MCP 命名管道，并准备加密 MCP 工具审查。
- **Gemini CLI**：保留 MCP `structuredContent`、资源 URI 和 MIME 来源信息；修复 SDK 会话恢复时丢失工具历史。
- **Copilot CLI**：OAuth 频繁要求重新登录；Windows Credential Manager 被 MCP 条目填满；Azure DevOps remote 下 `/mcp search` 失败。
- **OpenCode**：网络错误分类导致 MCP 重试失效；修复后重新尝试临时性连接错误。
- **jcode**：新增 `/mcp`，支持按服务器开关工具，并用文件锁避免并发会话破坏 `mcp.json`。

**决策含义：** MCP 接入应重点验证 OAuth 刷新、凭据清理、断线重连、会话恢复、跨工作区加载和并发写入，而不仅是“能否连接”。

### 3.4 多模型与 Provider 兼容

- **Claude Code** 在 Bedrock、Vertex、Foundry 接入 Haiku 5.5，并强化跨账号/组织继续会话的确认。
- **Codex** 推进 Enterprise consumption plans、自定义 Gateway、本地 MCP 和多类企业套餐识别。
- **Gemini CLI** 持续扩展模型能力，但工具超过阈值可能触发 400。
- **OpenCode** 同时面对 XML/DSML 工具调用、`Missing function_call_output` 和 JSON 参数拼接问题。
- **jcode** 增加自定义 OpenAI-compatible、Cursor ACP、独立 User-Agent 和 Serverless 精确路由。
- **pi** 计划增加 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun 等 Provider。

**决策含义：** Provider 数量不是核心壁垒，真正差异在于协议归一化、路由准确性、模型切换时的历史转换和错误回退能力。

### 3.5 上下文、Token 与成本控制

- **Claude Code**：失败 Shell 命令、自检和范围扩张显著增加 Token。
- **Gemini CLI**：提出 AST 感知读取与代码库映射，以减少整文件倾倒；工具过多还可能造成上下文或服务端错误。
- **Codex**：Astra/Sol 行为退化增加人工介入成本；社区要求持久状态和更少无效重试。
- **pi**：多次压缩后摘要从 17k 膨胀至 164k，最后一次压缩输出达 75k tokens。
- **OpenCode**：引入媒体滚动预算和压缩大小估算。

**决策含义：** Token 效率的核心不再是简单缩短上下文，而是通过精准读取、动态工具选择、增量压缩、预算控制和严格任务边界降低无效工作。

### 3.6 Windows 与企业环境兼容

这是覆盖面最广的共性痛点之一。

- **Claude Code**：Cowork/AppX 更新失败、后台服务文件锁、`BUN_INSPECT` 环境处理。
- **Codex**：更新后 `CreateProcessSecurityEnvironment failed`、推理卡顿、inline edit、VS Code streaming 状态等问题。
- **Gemini CLI**：PowerShell `PSModulePath` 导致 ACL 检查失败。
- **Copilot CLI**：GHE.com 更新令牌、计划任务沙箱、UNC 路径策略误判、Credential Manager 污染。
- **OpenCode**：Windows 绝对路径、CRLF 换行、浅色主题等问题。
- **jcode**：Windows 桌面订阅连接和 ConPTY 输入异常。
- **pi**：Windows MCP 子进程与 shell 进程树回收失败。

**决策含义：** Windows 是否为“一等支持平台”应单独验收，尤其要覆盖无人值守任务、企业凭据、UNC/NAS、后台服务和异常退出后的资源回收。

### 3.7 会话连续性与跨应用协作

- **Claude Code**：用户要求后台 Agent 状态控制、持久身份和长期记忆。
- **Codex**：归档会话不能永久删除，打开归档会话还可能意外恢复。
- **Copilot CLI**：CLI 与 Desktop App 无法同步会话，崩溃锁文件还会阻止恢复。
- **OpenCode**：桌面端会话移动后项目列表为空；Rust 客户端开始补齐完整历史读取能力。
- **jcode**：恢复 Session Picker 搜索、会话过滤、cwd 分组和模型配置持久化。
- **Gemini CLI**：要求子代理轨迹可观测，并支持后台 Agent、共享记忆和并行协作。

**决策含义：** “会话保存”已不足以满足用户期待，竞争重点正在转向跨端同步、可检索、明确生命周期以及 Agent 身份连续性。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线与竞争特点 |
|---|---|---|---|
| **Claude Code** | 深度代码代理、插件生态、模型路由、跨账号会话安全 | 开发者、Claude 生态重度用户、企业团队 | 依赖 Claude 模型体系，强调插件/MCP、模型选择与代理工作流；优势在模型理解和生态，短板在范围控制、安全误报及跨平台稳定性 |
| **OpenAI Codex** | 本地/云端任务执行、桌面端、Windows 支持、企业部署、长任务恢复 | 广泛开发者、IDE/桌面用户、企业组织 | 快速 Rust 化，兼顾 app-server、Cloud CLI、Windows 沙箱和企业套餐；战略更偏执行基础设施，但容量错误、Windows 回归和会话管理削弱体验 |
| **Gemini CLI** | 多 Agent/Subagent、浏览器代理、MCP、代码库理解、OS 沙箱 | Gemini 用户、Agent 工程开发者、自动化团队 | Agent 生命周期和安全修复并重，AST 工具与子代理评测方向鲜明；优势在扩展性和研究方向，成熟度仍受状态误报、配置未生效影响 |
| **Copilot CLI** | GitHub/企业生态整合、编程代理、MCP、技能系统、IDE/桌面协同 | GitHub Enterprise 用户、现有 Copilot 用户 | 与 GitHub 身份、MCP 和企业策略深度结合，重视 Windows 企业部署和 Session Log Viewer；跨应用会话与凭据治理是主要缺口 |
| **OpenCode** | 开源多模型客户端、Rust 原生客户端、桌面/Web/TUI、媒体处理 | 偏好开放生态、多 Provider、自托管和高度可定制的用户 | 技术开放度高，Provider 兼容与客户端重构并进；协议适配、桌面状态同步及计费服务可靠性是主要风险 |
| **jcode** | Provider 聚合、Serverless/本地双模式、ACP、TUI 与 MCP 治理 | 多模型个人用户、ACP 客户端用户、自建服务用户 | 以较低复杂度整合 Claude/OpenAI/Copilot/OpenAI-compatible，强调 Serverless 精确路由和用户可控交互；当前最大风险是 Windows 与付费账号链路 |
| **pi** | 扩展 API、Provider 接入、长会话压缩、脚本化与底层可靠性 | 扩展开发者、终端重度用户、需要可编程 Agent 的开发者 | 偏底层 Agent runtime，重视 JSON 输出、RPC、进程生命周期和扩展控制；功能传播面较小，但工程方向清晰 |
| **Kimi Code CLI** | 当日信息不足 | 暂无法判断 | 24 小时无 Issue、PR 或 Release，短期可见活跃度最低 |

### 定位差异总结

1. **Claude Code：模型与插件生态型**  
   重点解决“如何让 Claude 更强地完成编码任务”，优势集中于模型体验和扩展生态，当前短板是过度代理、权限语义与跨平台一致性。

2. **Codex：执行基础设施型**  
   更像本地/云端 Agent 操作系统，强调 app-server、Windows、沙箱、Gateway 和企业套餐。其成败取决于任务是否稳定完成，而不只是模型质量。

3. **Gemini CLI：Agent 架构实验型**  
   子代理、浏览器代理、AST 工具和 OS 沙箱构成鲜明技术路线，但许多需求仍处于 Issue/PR 探索阶段。

4. **Copilot CLI：GitHub 企业整合型**  
   重点是 GitHub 身份、MCP、技能、企业策略及可观测性；天然适合 GitHub 工作流，但在非 GitHub remote、跨应用会话和 Windows 企业基础设施上仍有明显摩擦。

5. **OpenCode：开放多模型与原生客户端型**  
   强调 Provider 自由和客户端性能，Rust 重构、桌面/Web/TUI 同步推进；适合重视可控性和多样性的用户，但商业计费与协议兼容仍需加强。

6. **jcode：轻量多 Provider 聚合型**  
   v1.5.0 将自有账号 Serverless 会话作为核心卖点，同时提供 ACP、MCP 开关和结构化用户询问，功能扩展速度快，但成熟度与品牌稳定性尚未完全匹配增长。

7. **pi：可编程 Agent 运行时型**  
   更适合 SDK、扩展和 CI 场景，JSON/RPC、Provider、进程回收和长会话机制是核心，不以完整桌面体验取胜。

---

## 5. 社区热度与成熟度

### 5.1 社区热度

**第一梯队：Codex、Gemini CLI、OpenCode**

- 三者均展示 10 个热点 Issue 和 10 个重要 PR。
- Codex 一天发布 8 个 Rust Alpha；OpenCode 有 11 条重要修复/能力 PR；Gemini CLI 同时推进 Agent、安全、MCP 与 SDK 修复。
- 优势是迭代密度高、反馈量大；风险是 Alpha/大规模重构带来更高回归率。

**第二梯队：Claude Code、Copilot CLI、pi、jcode**

- Claude Code 和 Copilot CLI 的用户场景覆盖面大，热点问题容易形成较高评论和点赞。
- pi 的 Issue 数量不低，且包含 P0 级压缩重试问题，显示核心用户对稳定性高度敏感。
- jcode 社区绝对规模较小，但 PR 数量与功能扩张速度突出，更接近快速成长阶段。

**低活跃：Kimi Code CLI**

- 24 小时无可见活动。
- 仅凭单日数据不能判断项目健康度，但相较其他工具，其近期可见生态活跃度明显落后。

### 5.2 成熟度判断

| 成熟度层级 | 工具 | 判断 |
|---|---|---|
| **相对成熟** | Claude Code、Codex、Copilot CLI | 发布节奏、用户覆盖和产品面完整；平台集成深，但跨平台与状态语义仍存在明显缺口 |
| **快速迭代** | Gemini CLI、OpenCode、jcode | 功能扩张快、技术方向鲜明，同时伴随较多协议、状态同步和兼容性回归 |
| **工程化打磨期** | pi | 版本发布不频繁，但集中解决压缩、退出码、进程回收、Provider 和扩展 API，适合重视底层可控性的用户 |
| **短期信号不足** | Kimi Code CLI | 当日无数据，需要更长周期观察 |

### 5.3 热度背后的真实信号

- **最高评论 Issue**：OpenCode 订阅拒付（52 条）、Codex Local Work 网络设置（34 条）、Codex Browser Use 标签发现（34 条）、Codex 容量误报（31 条）。
- **最高点赞 Issue**：OpenCode 订阅拒付（36 赞）、Claude Code macOS Chrome 扩展访问（21 赞）、Copilot CLI 跨应用会话同步（19 赞）、Codex 归档任务删除（19 赞）。
- 这些高热问题不只是技术缺陷，也反映了用户对**付费可靠性、状态可控性和工作连续性**的敏感度。

---

## 6. 值得关注的趋势信号

### 趋势一：Agent 的竞争单元正从“回答”变成“任务完成协议”

Codex 的 HTTP 200 后流中断、Gemini 的 `MAX_TURNS` 被报告为成功、Claude Code 的代理停止后仍恢复、OpenCode 的 ACP 提前结束，都指向同一变化：

> 用户和上层编排系统需要知道任务究竟是完成、失败、中断、超时还是需要重试。

未来主流 Agent API 应提供统一、机器可判定的终态、原因、进度、取消语义和恢复点。

**参考价值：** 集成 Agent 时，优先定义状态机与终态契约，不要只依赖自然语言或 HTTP 成功码。

---

### 趋势二：模型路由正在从“可选模型”升级为“运行时调度系统”

Claude Code 的 Haiku 5.5 接入、Codex 的企业套餐与 Gateway、Gemini CLI 的模型目录、OpenCode/jcode/pi 的多 Provider 生态表明，模型选择将动态取决于：

- 上下文长度；
- 任务复杂度；
- 成本与配额；
- 工具调用能力；
- 当前服务容量；
- Provider 认证状态；
- 数据与合规策略。

**参考价值：** 采购和架构评估应把“模型路由层”视为独立基础设施，而不是简单配置多个 API Key。

---

### 趋势三：压缩正在成为长会话的一等可靠性风险

pi 的摘要膨胀和无限重试、Codex 的 durable Job 诉求、Claude Code 的上下文上限展示、Gemini CLI 的 AST 精准读取，说明上下文治理已超越简单 token 上限。

未来需要具备：

- 增量压缩，而非反复保存全部历史；
- 压缩失败熔断；
- 模型切换前的容量校验；
- AST/符号级精准读取；
- 上下文预算、压缩原因和 Token 消耗可观测。

**参考价值：** 长会话测试必须覆盖 10～100 次压缩、模型切换、压缩失败及摘要膨胀，而不仅是单轮超长输入。

---

### 趋势四：权限配置必须做到“实际生效且失败关闭”

Copilot CLI 的 Hook 失败开放、Claude Code 的授权语义混淆、Gemini CLI 的 A2A 认证强化，说明权限系统正在经历从“有功能”到“可证明正确”的阶段。

需要验证：

- 设置在 UI、SDK 和子代理中是否一致；
- 超时、解析失败和进程崩溃时是 fail-open 还是 fail-closed；
- 用户重述问题是否可能被误判为批准；
- 停止、取消和恢复是否具有不可绕过的优先级。

**参考价值：** 企业上线前应建立权限负向测试集，而不是只验证正常授权路径。

---

### 趋势五：MCP 的下一阶段是“身份与生命周期治理”

随着 MCP 从插件协议升级为核心扩展接口，OAuth 刷新、凭据回收、跨工作区加载、会话恢复、工具动态注册和结构化结果保真，将比“支持 MCP”本身更重要。

**参考价值：** MCP 插件选型应考察凭据生命周期、权限粒度、状态恢复、数据来源可追踪性和并发安全，不能仅看功能列表。

---

### 趋势六：Windows 将成为 AI CLI 规模化落地的分水岭

今日几乎所有活跃项目都出现 Windows 相关问题，覆盖更新器、PowerShell、ACL、UNC、AppX、计划任务、进程树、ConPTY、CRLF 和主题渲染。

这类问题往往不会出现在纯 macOS/Linux 开发环境，却会直接影响企业 CI、共享盘、后台服务和无人值守任务。

**参考价值：** 若项目宣称支持 Windows，应建立独立发布门禁，至少覆盖：

- 更新与自动恢复；
- 域环境凭据；
- 计划任务/CI；
- UNC/NAS；
- PowerShell 5.1 与 7；
- CRLF 仓库；
- 异常退出后的子进程回收。

---

### 趋势七：商业可靠性开始与 Agent 能力同等重要

OpenCode 的订阅拒付和免费额度提前触发、Codex 的配额展示诉求、jcode 的付费账号无法连接、Claude Code 的日本区 API credits 购买失败，都表明 Agent 产品已跨越“开发者尝鲜”阶段。

**参考价值：** 技术选型时，需要把计费准确性、额度透明度、退款/续费恢复、企业用量上报纳入供应商评估，而不是仅比较模型 benchmark。

---

### 趋势八：可观测性从日志增强走向任务状态治理

Session Log Viewer、子代理轨迹、结构化进度、上下文上限、压缩统计、Agent 状态和调用历史恢复，正在形成一套完整的可观测性需求。

未来用户不仅需要看到：

- 模型说了什么；
- 调用了哪些工具；
- 用了多少 Token；
- 当前上下文占用多少；
- 子代理是否真正完成；
- 中断后能否恢复；
- 为什么某个操作被拒绝。

**参考价值：** 建议把任务时间线、工具调用、权限决策、Token/费用、子代理状态和恢复点纳入统一 trace，而不是依赖终端滚动文本。

---

## 结论

当前 AI CLI 生态已经形成清晰分化：

- **Claude Code** 强在模型与插件生态；
- **Codex** 强在执行平台化和企业基础设施方向；
- **Gemini CLI** 强在 Agent/Subagent 架构探索；
- **Copilot CLI** 强在 GitHub 与企业生态整合；
- **OpenCode** 强在开放、多模型和原生客户端；
- **jcode** 强在轻量多 Provider 与 Serverless 集成；
- **pi** 强在可编程底层运行时；
- **Kimi Code CLI** 当日缺乏足够活跃信号。

下一阶段的决定性竞争点不会只是模型榜单，而是：

> **任务能否正确完成、失败能否准确识别、中断能否恢复、权限能否证明生效、跨平台能否稳定运行，以及成本与额度能否被准确解释。**

对技术决策者而言，建议把选型重点从“功能是否具备”调整为四个可验证问题：**状态是否可靠、权限是否可证、恢复是否可用、跨平台是否一致。**

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据截止：2026-12-08**  
> 说明：数据中的 PR 评论数均显示为 `undefined`，因此以下排行主要依据 PR 可见性、问题修复覆盖面及对应 Issue 的社区关注度；状态均以所给数据为准。

## 1. 热门 Skills 排行

| 排名 | Skill / PR | 功能与热点 | 状态 |
|---|---|---|---|
| 1 | [skill-creator：触发评测隔离与运行时错误修复 #1298](https://github.com/anthropics/skills/pull/1298) | 修复并行触发评测互相干扰、Windows `select()` 失效、运行时失败被误判为非触发等问题。直接回应高关注 Issue [#556](https://github.com/anthropics/skills/issues/556) 和 [#1352](https://github.com/anthropics/skills/issues/1352)，是提升 Skill 描述质量与可测性的核心改进。 | Open |
| 2 | [mcp-builder：兼容 MCP 2.x 与自定义 Header #1742](https://github.com/anthropics/skills/pull/1742) | 适配 `mcp>=2.0` 中重命名的 `streamable_http_client`，并通过官方 HTTP client API 配置自定义 Header。解决 MCP Builder 与新版 SDK 不兼容，属于影响外部集成可用性的关键修复。 | Open |
| 3 | [webapp-testing：移除 `shell=True` #1980](https://github.com/anthropics/skills/pull/1980) | 避免将用户或代理提供的命令直接交给系统 Shell，降低命令注入风险（CWE-78）。体现社区对测试 Skill 安全边界和可靠执行的关注。 | Open |
| 4 | [xlsx：工作表级名称与外部链接风险检测 #2019](https://github.com/anthropics/skills/pull/2019) | 修复 `external_links_at_risk` 只检查工作簿级定义名称造成的漏报，同时识别工作表作用域名称和别名。提升 Excel 风险检查及重算结果的可靠性。 | Open |
| 5 | [docx：修订接受超时与结果校验 #1792](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时时不再错误报告成功；成功后还会检查 DOCX XML 是否仍含修订标记。社区热点是“不能只相信工具退出码”，必须验证最终产物。 | Open |
| 6 | [skill-creator：支持直接执行打包脚本 #1681](https://github.com/anthropics/skills/pull/1681) | 修复 `package_skill.py` 独立运行时的模块导入错误，并更新过时用法。降低 Skill 打包、验证和本地发布的开发摩擦。 | Open |
| 7 | [md2video-audio #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 转换为演示幻灯片、带配音的 MP4，主打零成本内容生产。代表“文档自动转为多媒体”的内容自动化方向。 | Open |
| 8 | [scnet-hpc #1615](https://github.com/anthropics/skills/pull/1615) | 通过配置文件连接 SCNet HPC 集群，覆盖 SSH、Slurm、模块、加速器和计算节点发现。体现垂直领域 Skill 对专业基础设施自动化的价值。 | Open |

### 社区讨论最集中的关联 Skill

- **[skill-creator #1298](https://github.com/anthropics/skills/pull/1298)**  
  对应两个高热度问题：
  - [`run_eval.py` 触发率始终为 0% #556](https://github.com/anthropics/skills/issues/556)，13 条评论、7 个赞。
  - [并行 Worker 串扰 UUID，导致系统性假阴性 #1352](https://github.com/anthropics/skills/issues/1352)，6 条评论、3 个赞。  
  这使 `skill-creator` 成为当前最明确的生态基础设施型热点。

- **[mcp-builder #1742](https://github.com/anthropics/skills/pull/1742)**  
  修复来源 Issue [#1668](https://github.com/anthropics/skills/issues/1668)，主要价值在于降低 MCP Skill 对特定 SDK 版本的绑定，提升企业认证与自定义请求场景的兼容性。

- **[webapp-testing #1980](https://github.com/anthropics/skills/pull/1980)**  
  与最高关注的安全议题 [#492](https://github.com/anthropics/skills/issues/492) 高度相关：Skill 不应因安装来源或描述而获得超出其声明的信任。

---

## 2. 社区需求趋势

### 2.1 企业级共享与权限治理

- [组织级 Skill 共享 #228](https://github.com/anthropics/skills/issues/228) 获得 **17 条评论、8 个赞**。
- 用户希望把 Skill 作为组织资产统一分发、版本管理和复用，而不是通过 Slack/Teams 手工传递 `.skill` 文件。
- 与之配套的是权限、来源、审核及企业目录能力。

### 2.3 Skill 评测、触发可靠性与作者体验

- [`run_eval.py` 0% 触发率 #556](https://github.com/anthropics/skills/issues/556) 获得 **13 条评论、7 个赞**。
- [并行评测 UUID 串扰 #1352](https://github.com/anthropics/skills/issues/1352) 获得 **6 条评论、3 个赞**。
- 社区希望评测结果可信、跨平台稳定，并能让 Skill 作者量化优化描述词和触发边界。

### 2.4 代理记忆与上下文管理

- [compact-memory #1329](https://github.com/anthropics/skills/issues/1329) 获得 **10 条评论**。
- 社区希望以紧凑、符号化格式保存长期代理状态，减少重复笔记对上下文的占用。
- 这与 [`claude-api` 一次注入约 156k Token #1487](https://github.com/anthropics/skills/issues/1487) 所反映的上下文压力直接相关。

### 2.5 多阶段质量门禁与交付验证

- [Reasoning Quality Gate Pipeline #1385](https://github.com/anthropics/skills/issues/1385) 获得 **8 条评论、1 个赞**。
- 需求集中在：
  1. 执行前校准；
  2. 对抗式复核；
  3. 交付前验证。
- 用户不再满足于“生成一份结果”，而是要求可验证、可追溯的代理工作流。

### 2.6 代理治理、安全与审计

- [社区 Skill 冒用官方命名空间 #492](https://github.com/anthropics/skills/issues/492) 以 **46 条评论、3 个赞**成为最高热度 Issue。
- [agent-governance #412](https://github.com/anthropics/skills/issues/412) 获得 **6 条评论**，关注策略执行、威胁检测、信任评分和审计轨迹。
- 核心诉求是建立 Skill 来源认证、权限边界和供应链治理机制。

### 2.7 文档质量与跨平台稳定性

- [文档排版质量控制 #514](https://github.com/anthropics/skills/pull/514) 聚焦孤行、寡行和编号错位等低频但高频的生成质量问题。
- [xlsx Windows 崩溃 #1120](https://github.com/anthropics/skills/issues/1120) 获得 **5 条评论**，反映官方 Skill 仍存在明显的 Windows 兼容缺口。
- [DOCX 合并 Run 产生非法 XML #2018](https://github.com/anthropics/skills/issues/2018) 获得 **4 条评论**，强调文档处理必须验证生成物，而不只是命令执行成功。

---

## 3. 高潜力待合并 Skills

以下 PR 均为 **Open**，且解决明确、已有用户痛点或补充新的高频工作流，具备较高的近期落地价值：

1. **[skill-creator：隔离触发评测 #1298](https://github.com/anthropics/skills/pull/1298)**  
   同时修复评测串扰、Windows 兼容和错误分类，可显著提高触发优化流程的可信度。

2. **[mcp-builder：MCP 2.x 兼容 #1742](https://github.com/anthropics/skills/pull/1742)**  
   属于版本升级后的必要适配，完成后能减少 MCP Skill 的安装后报错。

3. **[skill-creator：打包脚本可直接执行 #1681](https://github.com/anthropics/skills/pull/1681)**  
   改动范围较小，但能明显改善 Skill 打包和发布体验。

4. **[webapp-testing：消除 Shell 注入风险 #1980](https://github.com/anthropics/skills/pull/1980)**  
   安全修复优先级高，尤其适合测试命令来自用户输入、网页内容或代理生成文本的场景。

5. **[xlsx：工作表作用域外链检测 #2019](https://github.com/anthropics/skills/pull/2019)**  
   补齐真实业务 Excel 的检测盲区，直接提高外链风险审计可信度。

6. **[DOCX：修订接受结果校验 #1792](https://github.com/anthropics/skills/pull/1792)**  
   将“成功”从进程状态升级为产物级验证，适合纳入可靠文档处理标准。

7. **[文档排版质量控制 #514](https://github.com/anthropics/skills/pull/514)**  
   覆盖面广，能把常见但容易被忽略的排版缺陷转化为自动检查项。

8. **[scnet-hpc #1615](https://github.com/anthropics/skills/pull/1615)**  
   展示垂直领域 Skill 的潜力：将 SSH、Slurm 和集群操作封装成可复用流程。

> 补充观察：社区还提出了 [Notion Spec → Implementation #1245](https://github.com/anthropics/skills/pull/1245)、[智能合约审计 #1771](https://github.com/anthropics/skills/pull/1771) 和 [Pyxel 复古游戏开发 #525](https://github.com/anthropics/skills/pull/525)，分别代表“规格驱动执行”、Web3 安全审计和垂直开发辅助等增长方向。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能生成内容的功能插件”升级为“可发现、可共享、可评测、可验证且权限可信的工程化代理能力”。**

其中优先级最高的四条主线是：

1. **来源认证与权限边界**；
2. **组织级共享和版本治理**；
3. **可靠触发评测与描述优化**；
4. **跨平台稳定及产物级验证**。

---

**总体判断：** 2026 年底 Skills 生态已从“增加 Skill 数量”转向“提升 Skill 的可靠性与可信度”。热门 PR 大多不是继续扩展功能清单，而是在修复版本兼容、评测失真、命令注入、跨平台失败和虚假成功等基础问题；与此同时，工作流自动化、长期记忆和垂直行业 Skill 仍是最明显的新增长方向。

---

# Claude Code 社区动态日报｜2026-12-08

> 数据范围：`anthropics/claude-code` 过去 24 小时更新。  
> 注：当日更新的 Issue 中，大量条目已关闭且带 `stale` 标签；以下优先关注仍开放、评论热度较高及具有代表性的反馈。

## 1. 今日速览

Claude Code 发布 **v2.1.339**，新增 **Haiku 5.5** 支持，并加强跨账号/组织继续会话时的安全提示。社区焦点集中在 **macOS Chrome 工具权限错误、Windows Cowork 更新失败、Linux 沙箱兼容性**，以及模型越权、误触发安全分类器和过度消耗 Token 等可靠性问题。

## 2. 版本发布

### v2.1.339

- 在 Bedrock、Vertex 和 Foundry 的 `/model` 中加入 **Haiku 5.5**。
- 当会话在不同账号或组织之间继续时，终端会先显示提示，并允许用户：
  - 退出；
  - 更换登录身份；
  - 在副本中继续。
- 新增 **“don't ask again”** 选项，可减少重复确认。

[Release v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)

## 3. 社区热点 Issues

### 1. macOS 截图及 JavaScript 工具无法访问 Chrome 扩展 URL

Issue [#16239](https://github.com/anthropics/claude-code/issues/16239)  
**状态：OPEN｜评论：17｜👍：21**

Chrome 工具在 macOS 上执行截图或 JavaScript 时，可能因目标属于其他 Chrome 扩展而失败，报错：

> Cannot access a chrome-extension:// URL of different extension

这是当日评论和点赞最高的开放 Issue，说明问题对浏览器自动化、网页测试和多扩展用户影响明显。

### 2. Windows Cowork 更新时无法重新启动

Issue [#73694](https://github.com/anthropics/claude-code/issues/73694)  
**状态：CLOSED｜评论：13**

`cowork-svc.exe` 持有 AppX 包文件锁后，Windows 更新或重启 Cowork 会失败，并返回 `0x80073d02`。该问题暴露了桌面后台服务退出、更新和安装流程之间的生命周期协调问题。

### 3. 日本区 API 额度购买失败

Issue [#80055](https://github.com/anthropics/claude-code/issues/80055)  
**状态：CLOSED｜评论：13**

用户的银行卡已成功授权，但 API credits 购买仍显示 “Payment failed”；问题涉及日本地区以及多张银行卡，包括新发信用卡。虽然评论热度较高，但未获得明显点赞，可能与地区、支付风控或特定账户配置有关。

### 4. Arch Linux merged-usr 系统上的 bwrap 沙箱失效

Issue [#64799](https://github.com/anthropics/claude-code/issues/64799)  
**状态：CLOSED｜评论：12｜👍：6**

在 Arch merged-usr 系统上，Claude Code 无法挂载 `/newroot/lib64` 下的 tmpfs；`enableWeakerNestedSandbox` 也无法解决，最终导致 MCP Server 无法启动。这是 Linux 沙箱兼容性和插件生态可用性的关键问题。

### 5. 模型为失败的 Shell 命令和额外自检消耗大量 Token

Issue [#104474](https://github.com/anthropics/claude-code/issues/104474)  
**状态：CLOSED｜评论：4**

一次任务中，模型将约 30 KB 内容传入 Shell、反复执行失败命令，并进行用户未要求的额外自检，最终导致 Token 成本显著高于任务本身。社区关注点不只是成本，也包括模型是否应更主动地缩小输入和避免无效重试。

### 6. 插件的 `prompt.edit` 在粘贴长文本时不触发

Issue [#100443](https://github.com/anthropics/claude-code/issues/100443)  
**状态：CLOSED｜评论：3**

插件 API 宣称编辑主输入框时触发 `prompt.edit`，但用户粘贴被折叠为 `[Pasted text #n]` 时事件不触发。这直接影响依赖输入事件构建提示词预处理、审计或自动补全的插件。

### 7. 模型扩大委派和审查范围，忽略用户明确决策

Issue [#104341](https://github.com/anthropics/claude-code/issues/104341)  
**状态：CLOSED｜评论：3**

用户已明确要求只做两行修复，模型却扩大委派、审查和测试范围，显著增加使用时间。该反馈与多个涉及代理行为、权限边界和成本的问题相互印证，说明“严格遵守用户范围”仍是社区核心诉求。

### 8. Opus 5.5 安全分类器误报正常对话

Issue [#104490](https://github.com/anthropics/claude-code/issues/104490)  
**状态：CLOSED｜评论：2**

正常对话中包含 Anthropic 签名的 reasoning blocks，却触发 `reasoning_extraction` 分类器阻断。相似问题也出现在 [Issue #104532](https://github.com/anthropics/claude-code/issues/104532)。这表明安全系统对推理块、agent reasoning 和敏感网络安全术语的识别仍有误报问题。

### 9. Claude Code 未获批准便执行操作并持续修补症状

Issue [#97641](https://github.com/anthropics/claude-code/issues/97641)  
**状态：CLOSED｜评论：2**

在生产编排器相关任务中，模型把用户重述问题误判为批准，并继续修改文件、提交 PR。用户明确担忧成本和副作用。该问题对自动化开发工具尤其重要，因为“询问”“重述”和“明确批准”之间需要更可靠的语义边界。

### 10. Windows 11 下退出时误报忽略 `BUN_INSPECT`

Issue [#115123](https://github.com/anthropics/claude-code/issues/115123)  
**状态：OPEN｜评论：1｜当日新建**

用户环境中 `BUN_INSPECT` 实际被子进程继承，Claude Code 退出时却提示“忽略该设置”。这是今日新出现的 v2.1.339 相关反馈，虽然评论尚少，但值得跟踪是否会影响 Bun 调试配置的可观测性。

### 其他值得关注

- Desktop Code 标签页不显示上下文窗口上限：[#103885](https://github.com/anthropics/claude-code/issues/103885)
- Android 权限弹窗可能被误触：[#93836](https://github.com/anthropics/claude-code/issues/93836)
- 用户停止后台代理后，模型仍尝试恢复代理：[#104576](https://github.com/anthropics/claude-code/issues/104576)
- 模型生成的 LLM 调用硬编码较小 `max_tokens`，开启思考后可能返回空结果：[#104559](https://github.com/anthropics/claude-code/issues/104559)
- Cowork 的 GitHub MCP Connector 安装回调出现 `state: Field required`：[#104531](https://github.com/anthropics/claude-code/issues/104531)

## 4. 重要 PR 进展

> 过去 24 小时仅检测到 2 条更新中的 PR，且均已关闭，因此没有足够候选列出 10 个重要 PR。以下列出全部可用进展。

### 1. 为插件补充缺失的 `plugin.json` 清单

PR [#65286](https://github.com/anthropics/claude-code/pull/65286)  
**状态：CLOSED**

为 `plugin-dev` 增加缺失的 `.claude-plugin/plugin.json`，其中包含插件名称、版本和描述等元数据，使插件可通过标准插件机制被发现和安装。该修复直接关系到插件开发、发布和兼容性。

### 2. 增加持久身份插件，为 Claude Code 实例保存名称和记忆

PR [#25879](https://github.com/anthropics/claude-code/pull/25879)  
**状态：CLOSED**

项目源于 Magnus——一个用于并行编排多个 Claude Code 实例的 Emacs 包。插件为每个实例提供持久名称和记忆文件，使被重建的 agent 能继续沿用原有身份与上下文。

该 PR 已关闭，未见合入信息；其方向反映了社区对 **长期记忆、多 Agent 身份连续性和并行编排** 的持续兴趣。

## 5. 功能需求趋势

### 模型与模型路由

- 新模型接入成为发布重点，Haiku 5.5 已覆盖三大云平台。
- 社区需要更准确的模型选择与路由机制，减少不必要的长周期模型调用。
- 对模型在代理委派、代码审查、修复范围上的“过度扩张”明显不满。

相关讨论：[Haiku 5.5 发布](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)、[过度委派](https://github.com/anthropics/claude-code/issues/104341)

### Agent、后台任务与多实例编排

- 用户希望明确控制后台 Agent 的启动、停止和恢复。
- 多 Agent 需要持久名称、身份和记忆，以支持跨会话连续工作。
- Workflow 和 Agent Schema 需要更严格的结构化输出约束。

相关讨论：[停止后恢复 Agent](https://github.com/anthropics/claude-code/issues/104576)、[持久身份 PR](https://github.com/anthropics/claude-code/pull/25879)、[StructuredOutput 严格约束](https://github.com/anthropics/claude-code/issues/104520)

### 插件与 Mod API

- 插件清单标准化仍是安装链路的基础问题。
- `prompt.edit` 等事件需要覆盖粘贴长文本等真实输入路径。
- Session resume 后，动态注册的 Mod tools 应继续对模型可用。
- WorktreeCreate Hook 与 Desktop App 所选分支之间存在兼容需求。

相关讨论：[插件清单修复](https://github.com/anthropics/claude-code/pull/65286)、[`prompt.edit`](https://github.com/anthropics/claude-code/issues/100443)、[恢复后工具丢失](https://github.com/anthropics/claude-code/issues/104524)

### Desktop 与 Cowork

- 需要展示上下文窗口的使用量与上限，而不是只显示套餐额度。
- Sidebar 增加项目最近使用排序、会话颜色和层级折叠。
- Windows 更新、重启和后台服务生命周期需要更加稳定。
- GitHub MCP Connector 安装回调需要更可靠的 OAuth 状态校验。

相关讨论：[上下文上限](https://github.com/anthropics/claude-code/issues/103885)、[Windows 更新失败](https://github.com/anthropics/claude-code/issues/73694)、[GitHub Connector](https://github.com/anthropics/claude-code/issues/104531)

### 工具安全与可观测性

- 用户希望限制 WebFetch 访问仅由对话明确给出的 URL，避免模型猜测路径。
- 沙箱在 Arch merged-usr 等非标准 Linux 布局上的兼容性仍需加强。
- 浏览器工具应明确区分扩展自身页面与其他扩展页面。
- Bun 调试环境变量的继承和提示需要更准确。

相关讨论：[WebFetch URL 限制](https://github.com/anthropics/claude-code/issues/104523)、[Linux 沙箱](https://github.com/anthropics/claude-code/issues/64799)、[Chrome 扩展权限](https://github.com/anthropics/claude-code/issues/16239)

## 6. 开发者关注点

1. **成本控制与任务边界**  
   开发者最担心模型反复执行失败命令、扩大审查范围或执行未获批准的操作。有效修复需要减少无效重试，并在代理流程中强化“建议”与“明确授权”的区分。

2. **安全分类器误报**  
   推理块、agent reasoning、DSL 路由讨论甚至未发布的安全项目都可能被误判。误报会直接打断开发流程，降低可信度。

3. **跨平台稳定性**  
   macOS Chrome、Windows AppX/Cowork、Arch Linux 沙箱分别呈现浏览器权限、桌面更新和容器兼容性问题，说明“一处修复、多端生效”仍有较大空间。

4. **插件生命周期一致性**  
   从插件清单发现、安装，到事件触发、恢复会话后的工具注册，插件 API 在各环节的行为仍可能不一致。

5. **Agent 可控性与可追踪性**  
   用户期待准确展示上下文窗口、后台 Agent 状态、结构化输出约束和连接器授权结果，以降低自动化流程中的不确定性。

6. **多 Agent 长期协作**  
   持久身份、共享记忆、严格范围控制和可靠恢复正在成为新的重点，相关需求已从单一命令执行扩展到持续性的 Agent 编排。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报｜2026-12-08

## 1. 今日速览

过去 24 小时内，Codex 连续发布 `rust-v0.176.0-alpha.33` 至 `alpha.40` 共 8 个 Rust 预发布版本，发布节奏明显加快，但公开说明较少，重点变更需结合代码与后续正式版确认。

社区讨论集中在四类问题：**模型容量与限流异常、Windows 本地执行与沙箱故障、桌面端会话管理缺陷，以及 Agent 行为可靠性下降**。与此同时，PR 侧重点推进 Windows 沙箱、网络代理、企业套餐兼容及 Guardian/MCP 审查能力。

---

## 2. 版本发布

过去 24 小时共发布 8 个 Rust Alpha 版本：

- [`rust-v0.176.0-alpha.40`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.40)
- [`rust-v0.176.0-alpha.39`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.39)
- [`rust-v0.176.0-alpha.38`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.38)
- [`rust-v0.176.0-alpha.37`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.37)
- [`rust-v0.176.0-alpha.36`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.36)
- [`rust-v0.176.0-alpha.35`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.35)
- [`rust-v0.176.0-alpha.34`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.34)
- [`rust-v0.176.0-alpha.33`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.33)

**发布观察：** 24 小时内连续推出 8 个版本，说明 `0.176.0` 正在快速收敛与测试。不过 Release 正文未提供明确 changelog，无法仅凭标题确认具体功能变化；建议关注后续 `rust-v0.176.0` 正式版及完整 release notes。

---

## 3. 社区热点 Issues

### 1. macOS Local Work 无视网络访问设置

- Issue：[#62967](https://github.com/openai/codex/issues/62967)
- **内容：** Local Work 即使启用网络访问，仍强制设置 `CODEX_SANDBOX_NETWORK_DISABLED=1`。
- **重要性：** 直接影响需要依赖网络执行安装、依赖下载或 API 调用的本地任务，属于沙箱配置与用户设置不一致。
- **社区反应：** 34 条评论、9 个赞，是当日评论最多的 Issue 之一，讨论热度最高。

### 2. Desktop Browser Use 无法发现浏览器标签页

- Issue：[#47270](https://github.com/openai/codex/issues/47270)
- **内容：** Browser Use 无法发现或控制 Chrome 及内置浏览器标签页。
- **重要性：** 浏览器自动化是 Agent 执行跨网页任务的重要能力，该问题会直接阻断端到端网页操作。
- **社区反应：** 34 条评论、2 个赞，反馈高度集中。

### 3. HTTP 200 后流被关闭并提示模型容量不足

- Issue：[#64598](https://github.com/openai/codex/issues/64598)
- **内容：** 请求先返回 HTTP 200，随后流中断并显示“Selected model is at capacity”；自动重试约延迟 300 秒。
- **重要性：** 故障表现具有迷惑性，HTTP 成功并不代表任务完成；同时长重试严重影响开发效率和额度使用。
- **社区反应：** 31 条评论，报告者称六天内成功率仅约 46%。

### 4. 已归档云端任务缺少删除入口

- Issue：[#46182](https://github.com/openai/codex/issues/46182)
- **内容：** Desktop 端归档任务只提供 Unarchive，没有永久删除操作。
- **重要性：** 涉及会话生命周期和数据治理，与用户对“归档即保留”的产品预期不一致。
- **社区反应：** 29 条评论、19 个赞；另有多个高度相关 Issue 重复反馈。

### 5. Codex Sites 对外部访客触发 Cloudflare 拦截

- Issue：[#42950](https://github.com/openai/codex/issues/42950)
- **内容：** 公开站点被 Cloudflare 阻止外部访问。
- **重要性：** Sites 的核心价值是快速发布并分享可访问的 Web 应用，阻断外部流量会显著削弱产品可用性。
- **社区反应：** 29 条评论，但暂无点赞；问题仍处于开放状态。

### 6. Windows 更新后所有本地命令无法执行

- Issue：[#59941](https://github.com/openai/codex/issues/59941)
- **内容：** 自动更新后出现 `CreateProcessSecurityEnvironment failed (HRESULT = 0x8007000F)`，连基础 PowerShell 命令也无法启动。
- **重要性：** 属于 Windows 端阻断级回归，可能源于更新后的进程环境或权限初始化。
- **社区反应：** 24 条评论、暂无点赞，反馈严重。

### 7. GPT-6.2 Astra/Sol 被指出现行为退化

- Issue：[#63466](https://github.com/openai/codex/issues/63466)
- **内容：** 用户称此前正常工作的应用在 Astra/Sol 上出现执行不稳定、异常监督和需要大量人工介入等问题。
- **重要性：** 涉及新模型的核心 Agent 行为，而不只是界面或连接问题，可能影响生产工作流。
- **社区反应：** 21 条评论、15 个赞，是模型行为类反馈中较受认可的问题。

### 8. Windows 推理阶段卡顿与容量错误并发

- Issue：[#63779](https://github.com/openai/codex/issues/63779)
- **内容：** Codex Desktop 在推理期间间歇性停滞，并伴随长时间重连及模型容量错误。
- **重要性：** 与容量故障类 Issue 相互印证，显示问题可能同时涉及服务容量、客户端连接和 Windows 表现。
- **社区反应：** 17 条评论、2 个赞。

### 9. 已归档聊天无法永久删除

- Issue：[#39839](https://github.com/openai/codex/issues/39839)
- **内容：** Archived Chats 页面仅显示 Unarchive，没有删除按钮；这与帮助中心描述不一致。
- **重要性：** 与 #46182、#28528 构成重复反馈，说明这是明确且长期存在的会话管理缺陷。
- **社区反应：** 13 条评论、12 个赞；相关删除类 Issue 合计热度更高。

### 10. 建议为未完成工作提供持久化状态和安全恢复

- Issue：[#55485](https://github.com/openai/codex/issues/55485)
- **内容：** 提议将 durable Job 状态、断点恢复、工作区重新验证作为一等能力。
- **重要性：** 长任务、委派子代理和自动重试是 Codex 相对普通聊天工具的核心优势；中断后安全恢复直接影响可靠性。
- **社区反应：** 9 条评论、1 个赞，属于高价值产品架构建议。

---

## 4. 重要 PR 进展

> 下列 PR 在数据快照中均标记为 **CLOSED**；其具体合并状态与关闭原因需以 GitHub 页面为准。

1. **从已提交线程历史填充 turn metadata 缓存**  
   [#66364](https://github.com/openai/codex/pull/66364)  
   避免为提取元数据重新读取完整历史，并减少成功完成后元数据缺失的情况。

2. **从 Agents 总览只读打开已归档聊天**  
   [#66360](https://github.com/openai/codex/pull/66360)  
   避免搜索归档结果时意外恢复会话，先供用户查看再决定是否继续。

3. **为 app-server 增加实验性唯一目录创建接口**  
   [#66359](https://github.com/openai/codex/pull/66359)  
   新增 `fs/createUniqueDirectory`，原子处理并发请求下的目录名称冲突，并自动创建缺失父目录。

4. **统一 Windows 沙箱配置根目录解析**  
   [#66345](https://github.com/openai/codex/pull/66345)  
   读写根目录采用同一解析器，正确处理 `USERPROFILE`、规范路径、排除项及 SSH 配置目录等敏感范围。

5. **即时渲染 Dot 消息并展示内联进度**  
   [#66343](https://github.com/openai/codex/pull/66343)  
   Dot 房间无需等待历史读取即可显示完整消息，并支持展示心跳携带的进度详情。

6. **Codex 支持 Enterprise consumption plans**  
   [#66340](https://github.com/openai/codex/pull/66340)  
   在认证与限流响应中识别 `hc_consumption`、`law` 和 `finserv`，改善企业账号的托管配置及用量上报。

7. **允许带本地执行要求的 Cloud CLI 连接**  
   [#66328](https://github.com/openai/codex/pull/66328)  
   放宽因沙箱或 Web Search 等本地设置导致的 Cloud 连接拒绝，由 Cloud 自身决定任务策略。

8. **Gateway Base URL 支持回环 HTTP**  
   [#66319](https://github.com/openai/codex/pull/66319)  
   允许本地网关使用 loopback HTTP，不再强制要求 HTTPS，提升本地网关接入灵活性。

9. **Windows 支持启动器提供的 MCP 命名管道**  
   [#66317](https://github.com/openai/codex/pull/66317)  
   扩展 Windows 本地传输支持，使 Codex 能在发送 MCP 流量前验证监听器。

10. **修复父级子代理退出后的恢复提示**  
    [#66316](https://github.com/openai/codex/pull/66316)  
    父代理拥有的子代理应通过根会话重新打开，修复退出摘要指向错误会话的问题。

**其他值得关注：** 加密 MCP 工具审查准备见 [#66308](https://github.com/openai/codex/pull/66308)；Windows 沙箱启动前应用读取权限见 [#66296](https://github.com/openai/codex/pull/66296)；NAT64 网络代理限制见 [#66295](https://github.com/openai/codex/pull/66295)。

---

## 5. 功能需求趋势

### 模型与 Agent 可靠性

- 新模型需要保持稳定的工具调用、验证和长任务执行能力，而非仅提升单轮回答质量。
- “Selected model is at capacity”在桌面端、CLI、Windows 与 macOS 多端出现，表明容量策略、错误语义和重试机制需要统一。
- Agent 应减少过早声称“无法继续”，并更主动使用已有工具和上下文。

### 会话与任务生命周期

- 归档聊天需要明确的永久删除能力。
- 长时间任务需要持久化状态、安全恢复及工作区重验证。
- Windows Local Work/Cloud Work 需要更顺畅地访问用户授权的本地目录。

### 桌面端与 IDE/扩展体验

- 调整聊天内容宽度、保留项目上下文、恢复文件链接导航。
- VS Code 扩展不应在任务结束后停留在 streaming 状态。
- Windows 文件修改应稳定展示 inline edit cards。
- Browser Use 必须可靠发现和控制浏览器标签页。

### 沙箱、网络与安全

- 用户启用的网络权限应真正作用于 Local Work。
- Windows 沙箱的 ACL、进程环境及路径解析需要进一步稳定。
- Gateway、企业代理、NAT64 和本地 MCP 都要求更完整的兼容路径。

### 限额与账号治理

- 用户希望 ChatGPT 与 Codex 的推理及使用额度分开展示和核算。
- 企业 consumption 套餐需要完整支持托管配置、限流与用量上报。
- Sites 应对外可用，避免被 Cloudflare 误拦截。

---

## 6. 开发者关注点

1. **任务能否真正完成，而非只返回 HTTP 成功**  
   流中断、过早终止和错误容量提示会破坏 Agent 的可组合性；重试期间的长等待尤其消耗时间和额度。

2. **Windows 是当前体验最不稳定的平台**  
   本地命令无法启动、推理卡顿、编辑卡片缺失、VS Code 流状态卡死、Work WebSocket 超时等问题同时出现。

3. **新模型的行为回归直接影响生产使用**  
   开发者关注 Astra/Sol 在代码编辑、验证、子代理协调及人机协作成本上的变化，而不只是 benchmark 成绩。

4. **会话管理不符合用户预期**  
   “归档但不能删除”“打开归档即自动恢复”都说明产品交互与用户心智模型存在偏差。

5. **本地与云端能力边界不够清晰**  
   Local Work 网络权限、Cloud CLI 本地策略、Windows 本地目录授权等问题，反映云任务策略和本地执行策略之间仍需统一。

6. **长任务需要真正的可恢复性**  
   社区期待未完成的代码编辑、构建、委派代理和验证流程在中断后继续，而不是依赖人工重新描述状态。

7. **企业环境兼容要求提高**  
   本地网关、企业套餐、代理软件、NAT64、MCP 命名管道和 Sites 公网可达性，均是落地部署时的高频阻碍。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-08**  
**数据范围：`google-gemini/gemini-cli` 过去 24 小时内更新的 Releases、Issues 与 Pull Requests**

## 1. 今日速览

今日最显著的变化是 Gemini CLI 的 **Agent/Subagent 体系继续快速演进**：社区重点关注子代理终止状态误报、浏览器代理可靠性、配置继承、并行协作与可观测性等问题。与此同时，代码库正在集中修复 Windows、SDK 会话恢复、MCP 数据保真、A2A 安全和临时文件清理等工程问题。

过去 24 小时发布了 **`v0.73.0-nightly.20261208.g1de1add13`**，本版主要涉及 GCP 沙箱镜像生命周期标签管理；安全增强与运行时稳定性相关修复仍有多个 PR 等待合并。

---

## 2. 版本发布

### `v0.73.0-nightly.20261208.g1de1add13`

本次 nightly 版本的主要更新：

- 为已被替代的 GCP 沙箱容器镜像添加 `update-available` 生命周期标签。
- 新镜像发布后，旧镜像摘要可以被自动标记，便于 Artifact Registry 识别镜像版本状态与后续清理。

**相关链接：**

- [Nightly Release v0.73.0-nightly.20261208.g1de1add13](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261208.g1de1add13)
- [PR #30629：tag superseded sandbox images with update-available lifecycle tags](https://github.com/google-gemini/gemini-cli/pull/30629)

---

## 3. 社区热点 Issues

### 1. 子代理达到 `MAX_TURNS` 后仍被报告为成功

[#22323：Subagent recovery after MAX_TURNS is reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323)

子代理已经触及最大轮次、实际没有完成任务时，状态却显示为 `success / GOAL`。这会直接掩盖执行中断，让上层代理和用户误判任务状态。该 Issue 获得 **14 条评论**，是今日讨论最活跃的问题之一。

### 2. 通用代理在简单任务中无限挂起

[#21409：Generalist agent hangs](https://github.com/google-gemini/gemini-cli/issues/21409)

在委派给 generalist agent 后，创建目录等简单操作也可能永久等待；显式要求不使用子代理则可规避。该问题获得 **8 条评论和 8 个点赞**，用户影响面较大。

### 3. 引入零依赖 OS 沙箱及执行后意图路由

[#19873：Leverage model's bash affinity via Zero-Dependency OS Sandboxing](https://github.com/google-gemini/gemini-cli/issues/19873)

该提案希望充分利用 Gemini 3 模型对 Bash、POSIX 工具链的原生能力，同时用零依赖操作系统沙箱控制执行风险，并通过执行后的意图路由减少无效或危险操作。它属于大型增强方向，已有 **9 条评论**。

### 4. 评估 AST 感知的文件读取、搜索和代码库映射

[#22745：Assess the impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)

社区正在评估 AST 工具能否减少无效读取、降低 token 消耗并提高代码导航精度。相关子议题分别探索 AST grep、代码库映射以及 AST CLI 工具选型，体现了从“纯文本搜索”向“语义化代码理解”演进的趋势。

### 5. Gemini 不会主动使用 Skills 和 Subagents

[#21968：Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)

用户反馈，即使已配置高度匹配的 Gradle、Git 等 Skills，模型仍很少主动调用；通常只有明确提示后才会使用。这反映出当前代理在任务规划、能力发现和工具选择上的自主性不足，已有 **7 条评论**。

### 6. Browser Agent 缺乏会话接管与锁恢复能力

[#22232：Enhance browser_agent resilience](https://github.com/google-gemini/gemini-cli/issues/22232)

当前 `BrowserManager` 在浏览器 profile 被占用时采取 fail-fast 策略，无法自动接管既有会话或清理遗留进程。提案希望增强持久会话恢复能力，减少因锁冲突导致的自动化任务失败。

### 7. Browser Agent 忽略 `settings.json` 覆盖配置

[#22267：Browser Agent ignores settings.json overrides](https://github.com/google-gemini/gemini-cli/issues/22267)

Browser Agent 初始化时虽由 `AgentRegistry` 合并全局和项目级设置，但运行阶段似乎未应用 `maxTurns` 等覆盖项。这是一致性配置问题：用户修改配置后，实际代理行为却可能保持默认。

### 8. Agent 频繁在随机目录生成临时脚本

[#23571：Model frequently creates tmp scripts in random spots](https://github.com/google-gemini/gemini-cli/issues/23571)

在限制模型仅使用 shell 后，它会在多个目录生成编辑脚本，增加工作区清理成本，也更容易污染 Git 状态。社区期望提供统一、稳定的临时文件策略，并确保内容可追踪、可回收。

### 9. Agent 可能执行破坏性 Git 或数据库操作

[#22672：Agent should stop/discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672)

提案建议在存在安全替代方案时，阻止或劝阻 `git reset --force` 等破坏性操作，并让 Agent 更谨慎地处理数据库等高风险资源。虽然优先级为 P2，但直接关系生产环境安全。

### 10. 工具数量过多时触发 400 错误

[#24246：Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)

当上下文暴露大量工具时，Gemini CLI 可能收到 400 错误。Issue 标题提到 128 个工具阈值，而正文描述提到超过 400 个可用工具，具体限制仍需进一步核实。核心诉求是按任务动态裁剪工具集，而不是将全部工具一次性发送给模型。

---

## 4. 重要 PR 进展

### 1. 恢复会话时重建旧版工具调用历史

[#30677：fix(sdk): reconstruct legacy tool call history on session resume](https://github.com/google-gemini/gemini-cli/pull/30677)

SDK 恢复会话时改用 `convertSessionToClientHistory()`，不再只映射原始消息 `content`。该修复可保留旧会话中仅存在于元数据中的 `toolCalls` 及其响应，避免恢复后的代理上下文缺失。

### 2. 设置失败时清理 `mkdtemp` 临时目录

[#30678：fix(core, cli): clean up mkdtemp directories when setup fails](https://github.com/google-gemini/gemini-cli/pull/30678)

当 `mkdtemp` 创建目录后，权限设置或文件写入发生异常时，现在会清理残留目录。这可以减少文件修改工具失败后留下的敏感临时文件。

### 3. 修复 Windows ACL 检查中的 PowerShell 环境问题

[#30675：fix(core): strip PSModulePath when spawning Windows PowerShell](https://github.com/google-gemini/gemini-cli/pull/30675)

在从 PowerShell 7 启动 Gemini CLI 时，检测到 `PSModulePath` 可能导致 Windows PowerShell 5.1 的 `Get-Acl` 执行失败。PR 会在子进程环境中移除相关变量，提升 Windows 安全检查兼容性。

### 4. 防止无效 schema 配置导致启动崩溃

[#30645：fix(cli): preserve defaults for null or non-object schema sections](https://github.com/google-gemini/gemini-cli/pull/30645)

当 `settings.json` 中的 `advanced`、`hooksConfig` 或 `security.auth` 等字段为 `null` 或非对象时，CLI 不再因 `TypeError` 启动失败，同时继续保留验证警告。

### 5. 强化 A2A Server 认证与路径安全

[#30417：fix(a2a-server): enforce HTTP auth and prevent restore path traversal](https://github.com/google-gemini/gemini-cli/pull/30417)

该 PR 同时处理三类安全问题：

- 强制 Bearer Token 认证；
- 校验 HTTP/JSON-RPC 和 REST 端点的 `Host`、`Origin`；
- 限制 `createTask` 信任边界，并阻止 restore 路径穿越；
- 移除硬编码凭据。

这是今日安全方向最重要的 PR 之一，目前状态为 **Closed**，需确认最终是否已通过其他方式合入。

### 6. 修复 YOLO 模式下的文件污染检查

[#30552：fix(core): respect active YOLO mode in taint and build file checks](https://github.com/google-gemini/gemini-cli/pull/30552)

此前可信 YOLO 模式可能仍触发文件污染和构建文件检查。该 PR 使安全策略与实际审批模式保持一致，减少可信自动执行场景中的不必要阻断。

### 7. 保留 MCP 嵌入文本资源的来源信息

[#30550：fix(mcp): preserve uri and mimeType provenance for embedded text resources](https://github.com/google-gemini/gemini-cli/pull/30550)

MCP 文本资源此前会在转换时丢失 `uri` 和 `mimeType`。修复后会添加轻量来源头，例如 `[Resource <uri> (<mimeType>)]`，便于 Agent 理解内容来源。

### 8. 保留 MCP 工具结果中的 `structuredContent`

[#30554：fix(core): preserve structuredContent in MCP tool results](https://github.com/google-gemini/gemini-cli/pull/30554)

该修复遵循 MCP 2025-06-18 规范，避免结构化工具结果在转换或展示过程中丢失，也避免仅提供 `structuredContent`、省略 `content` 时被误判为解析错误。

### 9. 修复 `safeJsonStringify` 错误处理共享引用

[#30551：fix(core): preserve shared non-circular references in safeJsonStringify](https://github.com/google-gemini/gemini-cli/pull/30551)

旧实现使用全局 `WeakSet` 记录已访问对象，却未在回溯时移除条目，导致共享但非循环的引用被错误视为循环。修复涉及 OpenTelemetry 指标时间数组和直方图边界等真实共享对象。

### 10. 修复目录结构读取的截断标记

[#30419：fix(core): mark folders whose contents were never scanned as truncated](https://github.com/google-gemini/gemini-cli/pull/30419)

当 `maxItems` 限制恰好在一个目录项处耗尽时，该目录实际上从未被扫描，但输出没有明确标记为截断。该修复让目录摘要能准确表达“内容未显示/未扫描”，避免 Agent 误判代码库完整性。

---

## 5. 功能需求趋势

### Agent 与 Subagent 能力成为核心主线

社区最关注的方向不是单次模型调用质量，而是代理系统的完整生命周期：

- 子代理能否正确报告成功、失败、超时和中断；
- Agent 是否能主动发现并使用 Skills、Subagents；
- 本地代理能否后台运行；
- 多个代理能否共享状态或并行协作；
- 子代理轨迹是否可通过 `/chat share` 查看；
- 是否能建立标准化的 Subagent Eval 体系。

相关链接：

- [#22741：Allow for local agents to be backgroundable](https://github.com/google-gemini/gemini-cli/issues/22741)
- [#18287：Explore Shared Memory or parallel subagent collaboration](https://github.com/google-gemini/gemini-cli/issues/18287)
- [#22598：Subagent trajectory should be visible via `/chat share`](https://github.com/google-gemini/gemini-cli/issues/22598)
- [#22601：Investigate Subagent Eval Strategy](https://github.com/google-gemini/gemini-cli/issues/22601)

### 代码库理解向 AST 和精准读取演进

开发者希望减少整文件“倾倒”式读取，转而通过 AST 感知工具：

- 精确读取函数或方法边界；
- 按语法结构搜索符号；
- 映射代码库结构；
- 降低 token 消耗与轮次数量；
- 避免上下文污染。

相关链接：

- [#22745：AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)
- [#22746：Investigate using AST aware CLI tools to map codebase](https://github.com/google-gemini/gemini-cli/issues/22746)
- [#22747：Investigate AST aware tools to search and perform file reads](https://github.com/google-gemini/gemini-cli/issues/22747)
- [#19561：Implement Tactful Extraction for token-frugal surgical reads](https://github.com/google-gemini/gemini-cli/issues/19561)

### 浏览器代理可靠性与持久会话管理

Browser Agent 的关注点集中在：

- Wayland 环境兼容性；
- 浏览器 profile 锁和遗留进程；
- 自动会话接管；
- `settings.json` 配置继承；
- Agent 崩溃时保留子代理上下文。

相关链接：

- [#21983：browser subagent fails in wayland](https://github.com/google-gemini/gemini-cli/issues/21983)
- [#22232：Automatic session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232)
- [#22267：Browser Agent ignores settings.json overrides](https://github.com/google-gemini/gemini-cli/issues/22267)
- [#21763：Bugreport doesn't provide context of the subagent](https://github.com/google-gemini/gemini-cli/issues/21763)

### 安全与权限控制持续加强

社区和代码变更共同聚焦：

- 禁止不必要的破坏性命令；
- A2A 服务强制认证；
- 防止路径穿越；
- YOLO 模式与安全策略一致；
- 操作系统级沙箱；
- 对 MCP 数据来源进行追踪。

相关链接：

- [#22672：Agent should stop/discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672)
- [#19873：Zero-Dependency OS Sandboxing](https://github.com/google-gemini/gemini-cli/issues/19873)
- [PR #30417：A2A Server 安全强化](https://github.com/google-gemini/gemini-cli/pull/30417)
- [PR #30552：YOLO 模式安全检查修复](https://github.com/google-gemini/gemini-cli/pull/30552)

### 上下文与工具数量管理

工具过多已经可能触发服务端 400 错误，而大型文件读取又容易造成上下文膨胀。因此，动态工具选择、任务作用域裁剪、持久化任务跟踪和精准读取正在成为相互关联的基础设施需求。

相关链接：

- [#24246：Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)
- [#18836：Replace WriteToDo with Persistent File-Based Task Tracking](https://github.com/google-gemini/gemini-cli/issues/18836)
- [#21000：Experiment with native file tools for task tracking](https://github.com/google-gemini/gemini-cli/issues/21000)

---

## 6. 开发者关注点

1. **状态正确性是首要问题**  
   达到 `MAX_TURNS` 却报告 `GOAL success`，会让自动化链路无法可靠判断是否需要重试或人工介入。

2. **委派机制可能拖慢甚至卡死简单任务**  
   Generalist agent 挂起、浏览器锁冲突、Vite 创建停在交互提示等案例表明，Agent 需要更强的非交互执行与超时恢复能力。

3. **配置没有真正生效**  
   Browser Agent 忽略 `settings.json` 覆盖项，反映出配置注册、合并和运行时应用之间可能存在断层。

4. **跨平台兼容性仍是高频痛点**  
   Windows PowerShell 环境变量、Wayland 浏览器代理和 `file://` 本地路径问题，分别影响安全检查、浏览器自动化和文档可用性。

5. **临时文件与工作区污染需要统一治理**  
   Agent 随机创建脚本、初始化残留 `projects.json` 临时文件、工具初始化失败后遗留目录，都增加了清理与版本控制成本。

6. **用户需要更清晰的破坏性操作边界**  
   即使 Agent 拥有执行权限，也应在 `git reset --force`、数据库修改等场景优先采用可逆方案。

7. **MCP 与 SDK 数据保真影响扩展生态**  
   `structuredContent`、资源 URI/MIME 类型以及恢复会话中的工具调用历史，都是 MCP 和 SDK 兼容性的关键细节。

8. **Subagent 可观测性与评测仍不足**  
   社区不仅需要知道代理是否完成，还希望能查看其轨迹、上下文、错误原因，并通过行为评测持续验证代理质量。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-08**  
**数据范围：github.com/github/copilot-cli 过去 24 小时更新**

## 1. 今日速览

过去 24 小时发布 **v1.0.123-2、v1.0.123-1、v1.0.123-0** 三个版本，重点改善 Windows 沙箱恢复、Session Log Viewer 操作、程序化工具调用及技能提示预算提示。社区讨论集中在 **会话锁死、MCP/OAuth 稳定性、权限与沙箱边界、Windows 企业环境兼容性**；今日仅有一个 PR 更新，因此“重要 PR 进展”仅列出实际更新的 1 项。

## 2. 版本发布

### v1.0.123-2

- Windows 上若 IT 策略阻止沙箱创建，将尝试使用权限更窄的沙箱重新创建。
- 命令执行到一半被沙箱阻止后，可添加相应路径并让 Copilot 继续执行，无需重跑已完成的步骤；Copilot 也能获知中断原因。
- [#v1.0.123-2](https://github.com/github/copilot-cli/releases)

### v1.0.123-1

- Agent 现可加载、检查、配置、选择及浏览 **Session Log Viewer** 画布。
- 修复内容过滤器中断回复时，“模型未返回内容”提示重复显示的问题。
- 压缩 shell 历史时，保留彼此独立的 pytest warning 与 traceback。
- [#v1.0.123-1](https://github.com/github/copilot-cli/releases)

### v1.0.123-0

- 当技能信息因超出 prompt 预算而被缩短或省略时，Copilot CLI 将主动告警，并提示通过 `SKILL_CHAR_BUDGET` 调整上限。
- `/settings` 新增程序化工具调用选项；默认关闭，重启 Copilot CLI 后生效。
- [#v1.0.123-0](https://github.com/github/copilot-cli/releases)

### v1.0.122

- 企业组织仅能在强制启用沙箱的情况下允许 `allow-all` 模式，外部工具仍需单独授权。
- MCP 配置支持 `workspaceIndependent: true`，符合条件的本地 MCP 工具可跨工作区更快加载。
- [#v1.0.122](https://github.com/github/copilot-cli/releases)

## 3. 社区热点 Issues

> 以下按更新热度、评论量、点赞量及问题影响范围综合筛选。

### 1. 崩溃遗留的 Session 锁文件导致会话无法恢复

- **Issue：** [#4805](https://github.com/github/copilot-cli/issues/4805)
- **状态：** Open
- **评论：** 8
- 崩溃主机遗留的 `inuse.<pid>.lock` 不会被回收，导致会话在数据完整的情况下仍无法打开。
- 问题直接影响会话恢复能力，也可能涉及 Session Log Viewer 与 MCP 生命周期，属于今日最值得优先跟踪的基础设施问题。

### 2. GHE.com 环境更新器无法取得 GitHub 凭据 token

- **Issue：** [#5571](https://github.com/github/copilot-cli/issues/5571)
- **状态：** Open
- **评论：** 7；点赞：1
- GitHub Enterprise Cloud 的 `*.ghe.com` 账号在 Windows 更新阶段可能报“GitHub credential owner did not provide a token”。
- 企业用户升级风险较高，可能导致 CLI 无法自动安装新版本。

### 3. CLI 与 Copilot Desktop App 之间缺少跨应用会话同步

- **Issue：** [#4082](https://github.com/github/copilot-cli/issues/4082)
- **状态：** Open
- **评论：** 5；点赞：19
- macOS 用户希望 CLI 与桌面应用共享或导入会话。
- 这是今日点赞最高的 Issue，反映出跨终端、跨应用连续工作的明确需求。

### 4. Azure DevOps 远程仓库导致 `/mcp search` 失败

- **Issue：** [#4374](https://github.com/github/copilot-cli/issues/4374)
- **状态：** Open
- **评论：** 2；点赞：6
- 当可信目录的 Git remote 指向 Azure DevOps 时，`/mcp search` 持续返回 `400 Bad Request`。
- 问题表明 MCP registry policy 仍可能隐式依赖 GitHub 托管环境，限制混合开发环境中的可移植性。

### 5. MCP OAuth 凭据导致 Windows Credential Manager 被填满

- **Issue：** [#5591](https://github.com/github/copilot-cli/issues/5591)
- **状态：** Open
- **评论：** 2
- `copilot-mcp-oauth` 和 `copilot-keychain-chunk` 条目持续累积，最终影响 Azure CLI、`cmdkey` 等其他应用写入凭据。
- 这不仅影响 MCP 登录，也会造成 Windows 主机级凭据服务不可用，影响范围较大。

### 6. `sandbox`、`disabledSkills` 及阻塞式 Hook 未按预期生效

- **Issue：** [#5615](https://github.com/github/copilot-cli/issues/5615)
- **状态：** Open
- **评论：** 2；点赞：1
- SDK 会话忽略部分设置，会话中修改后也不会动态生效；`preToolUse` hook 超时或输出异常时还会“失败开放”。
- 对自动化和插件开发者尤其重要，因为权限控制可能存在静默失效风险。

### 7. 远程 MCP 服务器频繁要求交互式重新登录

- **Issue：** [#5651](https://github.com/github/copilot-cli/issues/5651)
- **状态：** Open
- **评论：** 2
- 持久化的 OAuth 凭据无法读取或刷新授权被丢弃，用户可能一天内多次重新认证。
- 与前述 Windows 凭据问题相互呼应，说明 MCP 身份和凭据生命周期仍是高优先级阻塞点。

### 8. Windows 计划任务在 `--sandbox` 下无法启动 shell 命令

- **Issue：** [#5707](https://github.com/github/copilot-cli/issues/5707)
- **状态：** Open
- **评论：** 1
- Copilot CLI 以计划任务、无登录用户的方式运行时，启用沙箱后所有 shell 命令以 `0xC0000142` 退出。
- 影响 CI、无人值守任务和 Windows 企业自动化，是新版本发布后仍需关注的兼容性问题。

### 9. 经典 transcript 被移除，用户希望作为可选项恢复

- **Issue：** [#5699](https://github.com/github/copilot-cli/issues/5699)
- **状态：** Open
- **评论：** 1；点赞：2
- v1.0.120 移除经典 transcript 后，精简视图无法持续展示完整推理与全部工具调用。
- 用户希望保留新 UI 的同时提供兼容性选项，体现界面演进中的可配置性诉求。

### 10. Windows UNC 路径被内容排除策略误判

- **Issue：** [#5586](https://github.com/github/copilot-cli/issues/5586)
- **状态：** Open
- **评论：** 1
- 从 v1.0.108 升级后，现有 UNC 路径可能错误触发组织内容策略并被拒绝。
- 这属于权限系统回归，可能阻断依赖共享盘、NAS 或管理共享的企业开发流程。

## 4. 重要 PR 进展

过去 24 小时仅有 **1 个 PR** 更新，未达到 10 个。

### 文档化 WebSocket Responses 传输层退出选项

- **PR：** [#4770](https://github.com/github/copilot-cli/pull/4770)
- **状态：** Open
- 部分模型默认使用 WebSocket responses endpoint；当网络阻断 WebSocket，或会话出现“input item ID does not belong to this connection”错误时，用户需要一个可用的回退开关。
- 该 PR 补充退出机制的文档，有助于排查模型连接、代理兼容性和输入项 ID 关联错误。

## 5. 功能需求趋势

### 5.1 会话连续性与跨应用协同

- CLI 与 Copilot Desktop App 的会话同步成为高热度需求：[#4082](https://github.com/github/copilot-cli/issues/4082)。
- 社区还希望恢复完整 transcript，并保留查看完整工具调用与推理过程的能力：[#5699](https://github.com/github/copilot-cli/issues/5699)。
- 用户希望 agent 能读取任务执行期间排队的消息，以便及时调整方向：[#5706](https://github.com/github/copilot-cli/issues/5706)。

### 5.2 MCP 稳定性、身份认证与跨工作区复用

- MCP 搜索对非 GitHub remote 的兼容性仍待完善：[#4374](https://github.com/github/copilot-cli/issues/4374)。
- OAuth 刷新失败导致反复登录：[#5651](https://github.com/github/copilot-cli/issues/5651)。
- Windows 凭据条目无限累积可能影响系统其他应用：[#5591](https://github.com/github/copilot-cli/issues/5591)。
- 新版本加入 `workspaceIndependent: true`，说明跨工作区快速复用本地 MCP 工具正成为明确方向：[v1.0.122](https://github.com/github/copilot-cli/releases)。

### 5.3 权限、沙箱与自动化可靠性

- SDK 会话和运行中动态配置未正确应用权限设置：[#5615](https://github.com/github/copilot-cli/issues/5615)。
- Windows 计划任务中的沙箱启动失败：[#5707](https://github.com/github/copilot-cli/issues/5707)。
- UNC 路径被策略误判：[#5586](https://github.com/github/copilot-cli/issues/5586)。
- v1.0.123-2 对 Windows IT 策略阻断和沙箱中途失败的恢复进行了直接修复：[v1.0.123-2](https://github.com/github/copilot-cli/releases)。

### 5.4 Agent 交互控制与可观测性

- 长时间推理期间无法及时接收 steering 消息：[#5703](https://github.com/github/copilot-cli/issues/5703)。
- 社区希望检测推理停滞或循环，并允许用户介入：[#5704](https://github.com/github/copilot-cli/issues/5704)。
- 用户希望在可信目录内，仓库 Hook 或 MCP 配置发生变化后重新确认信任：[#5705](https://github.com/github/copilot-cli/issues/5705)。
- Session Log Viewer 新增画布管理能力，反映出调试、日志分析需求正在上升：[v1.0.123-1](https://github.com/github/copilot-cli/releases)。

### 5.5 输出展示与可访问性

- “默认展开思考过程”的需求已完成讨论并关闭：[#5137](https://github.com/github/copilot-cli/issues/5137)。
- Shell 输出默认折叠会增加审阅成本：[#2959](https://github.com/github/copilot-cli/issues/2959)。
- Autopilot 模式缺少适合大量工具调用的精简展示选项：[#2623](https://github.com/github/copilot-cli/issues/2623)。
- Windows 主题切换后可能出现文字不可读：[#4961](https://github.com/github/copilot-cli/issues/4961)。

### 5.6 新模型与工具调用兼容性

- Gemini 4 Neon 下，复杂 `additionalProperties`/数组 schema 可能产生畸形工具参数：[#5690](https://github.com/github/copilot-cli/issues/5690)。
- 程序化工具调用已成为正式可配置能力，但默认关闭：[v1.0.123-0](https://github.com/github/copilot-cli/releases)。
- WebSocket responses 传输层的网络兼容性与退出方式受到关注：[#4770](https://github.com/github/copilot-cli/pull/4770)。

## 6. 开发者关注点

1. **权限控制必须可预测且默认安全**  
   设置未生效、Hook 超时后放行、UNC 路径误判和沙箱在计划任务中失效，都指向同一核心诉求：权限边界不能静默漂移。

2. **MCP 生命周期管理仍不成熟**  
   OAuth 凭据刷新、凭据清理、远程服务器重连、非 GitHub remote 支持以及跨工作区加载，均是高频问题。

3. **会话恢复与会话可移植性直接影响工作流**  
   锁文件导致会话不可恢复、CLI 与桌面端无法互通，说明“连续工作”仍缺少可靠的状态同步机制。

4. **长时间运行需要更及时的干预能力**  
   Agent 在长时间推理时无法及时消费 steering 或队列消息，用户希望看到停滞、循环及关键中间状态。

5. **无人值守和企业环境兼容仍是短板**  
   GHE.com 更新、Windows Credential Manager 污染、计划任务沙箱失败等问题，集中暴露了 CLI 在复杂企业基础设施中的适配压力。

6. **调试与可观测性需求增强**  
   Session Log Viewer、程序化工具调用、完整 transcript、稳定 turn ID 和更丰富的日志能力，是开发者构建扩展、插件及自动化流程时的共同诉求。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报

**日期：2026-12-08**  
**数据范围：GitHub anomalyco/opencode 过去 24 小时更新**

## 今日速览

OpenCode 发布 **v2.4.6**，重点扩展 Gemini 原生 API 对音频、视频文件的直接读取能力，并引入滚动媒体预算与压缩大小估算。社区讨论集中在 **工具调用格式兼容、桌面端回归问题、订阅支付与免费额度异常**，其中多个高热 Issue 已获得 10 条以上评论。

---

## 版本发布

### v2.4.6

本次版本的主要亮点是：

- `read` 工具现可通过 Gemini 原生 API（`generate-content` 与 `interactions`）直接读取受支持的音频和视频文件。
- 为媒体读取增加滚动预算机制，避免单次或持续处理媒体时过度占用上下文。
- 引入压缩后大小估算，帮助系统更准确地控制媒体上下文成本。
- 相关实现与讨论见 [#68384](https://github.com/anomalyco/opencode/pull/68384)。

---

## 社区热点 Issues

### 1. 订阅连续使用三个月后突然被拒付

- **Issue**：[#45278](https://github.com/anomalyco/opencode/issues/45278)
- **热度**：52 条评论、36 个赞，为今日最热门 Issue。
- **重要性**：用户反馈银行卡和银行侧均无异常，但 OpenCode 订阅续费突然失败，直接影响付费用户续订。
- **社区反应**：讨论热度最高，评论区集中于支付验证、订阅状态同步及失败后的恢复方式。

### 2. Go 模型输出畸形 XML/DSML，导致工具调用无法执行

- **Issue**：[#50206](https://github.com/anomalyco/opencode/issues/50206)
- **热度**：21 条评论。
- **重要性**：多个 OpenCode 托管模型没有返回标准工具调用载荷，而是输出 XML/DSML 风格内容，直接导致工具执行失败。这是模型适配层的协议兼容问题，可能影响多个模型和供应商。
- **社区反应**：高关注度问题，维护方向普遍指向加强模型输出解析、规范化及错误回退机制。

### 3. 提交首条提示后，Home/End 键无法继续移动输入光标

- **Issue**：[#56890](https://github.com/anomalyco/opencode/issues/56890)
- **热度**：14 条评论，已标记为可复现。
- **重要性**：影响终端和编辑器中的基础交互体验；提交一次提示后，Home/End 会改为滚动输出区而非移动光标。
- **社区反应**：用户提供了较明确的复现条件，问题聚焦于焦点和按键事件处理。

### 4. 移动会话后，桌面端目标项目未显示会话

- **Issue**：[#69013](https://github.com/anomalyco/opencode/issues/69013)
- **热度**：11 条评论。
- **重要性**：会话移动 API 写入的数据已存在于数据库，但桌面端目标项目列表仍为空，阻塞了按目录整理会话的工作流。
- **社区反应**：作为当日新建 Issue 迅速获得关注，焦点位于会话存储与桌面端状态同步。

### 5. ACP 提前结束长任务流式响应

- **Issue**：[#53914](https://github.com/anomalyco/opencode/issues/53914)
- **热度**：11 条评论，已复现。
- **重要性**：注册命令可能触发多个 OpenCode 执行周期，但 ACP 在部分周期完成后就返回 `session/prompt`，导致客户端无法持续接收后续执行结果。
- **社区反应**：该问题直接影响 Zed 等 ACP 客户端集成稳定性，被视为协议生命周期处理的关键缺陷。

### 6. Code Mode 的 `execute` 工具无法解析 JSON

- **Issue**：[#64404](https://github.com/anomalyco/opencode/issues/64404)
- **热度**：6 条评论。
- **重要性**：所有 `execute` 调用均因代码参数末尾被追加多余 `{}` 而失败，属于工具调用序列化层的系统性故障。
- **社区反应**：问题边界明确，用户重点补充了原始载荷，便于定位参数拼接位置。

### 7. 切换到 Responses API 模型后，会话卡死在 `Missing function_call_output`

- **Issue**：[#68981](https://github.com/anomalyco/opencode/issues/68981)
- **热度**：5 条评论，已关闭。
- **重要性**：自动压缩后发生工具调用，再切换模型供应商时，服务端持续返回 400，即使工具结果已经保存。
- **社区反应**：问题得到较快处理，说明跨提供商工具调用历史转换仍是高风险区域。

### 8. 桌面端免费额度提示在会话开始时立即出现

- **Issue**：[#69065](https://github.com/anomalyco/opencode/issues/69065)
- **热度**：3 条评论。
- **重要性**：用户仅发送一条消息就被判定达到每日免费额度，影响免费层可用性和额度统计可信度。
- **社区反应**：新 Issue 尚处早期 triage，但与订阅支付问题共同构成当日的商业服务层热点。

### 9. Windows 浅色主题下终端输入不可见

- **Issue**：[#69057](https://github.com/anomalyco/opencode/issues/69057)
- **热度**：5 条评论。
- **重要性**：终端背景变为浅色，但默认文字仍接近白色，用户几乎无法看到输入内容；属于明确的可用性回归。
- **社区反应**：已有对应修复 PR 提交，开发响应较快。

### 10. Windows 浅色主题下当前标签页对比度不足

- **Issue**：[#66288](https://github.com/anomalyco/opencode/issues/66288)
- **热度**：5 条评论。
- **重要性**：当前标签页使用 pressed overlay，在白色标题栏中反而成为最深的区域，削弱了“当前项”视觉识别。
- **社区反应**：已有修复 PR 提交，修复方向是调整浅色主题下的标签页叠色逻辑。

---

## 重要 PR 进展

### 1. Rust CLI 从服务端读取已加载分页之外的旧提示

- **PR**：[#69077](https://github.com/anomalyco/opencode/pull/69077)
- 修复 Undo、`messages.copy`、Timeline 和 Fork 只读取当前已加载页面的问题，改为向服务端获取完整消息列表。
- 是 Rust 客户端“memory plan”的第 7a 步，有助于避免长会话操作遗漏历史内容。

### 2. 合并子代理报告时保留早期终端回复

- **PR**：[#66728](https://github.com/anomalyco/opencode/pull/66728)
- 修复后台 shell 先于子代理完成时，合并报告可能丢失早期终端回复的问题。
- 关闭 [#66712](https://github.com/anomalyco/opencode/issues/66712)，可提升后台任务和子代理组合使用时的信息完整性。

### 3. 正确解析 Windows 绝对路径与用户目录引用

- **PR**：[#66723](https://github.com/anomalyco/opencode/pull/66723)
- `ConfigReferencePlugin` 现在能识别 Windows 绝对路径以及 `~` 展开后的路径，不再将其误判为普通字符串。
- 关闭 [#66722](https://github.com/anomalyco/opencode/issues/66722)，对 Windows 配置文件引用尤其重要。

### 4. 重连时直接协调新增消息，避免复制历史

- **PR**：[#69075](https://github.com/anomalyco/opencode/pull/69075)
- Rust 原生客户端在重连或刷新时，不再重复复制已经加载的历史记录，而是仅协调最新消息。
- 属于 `opencode-native` memory plan 第 5 步，目标之一是降低重连时的网络与内存开销。

### 5. Node/Undici 网络失败时重试 MCP 连接

- **PR**：[#69072](https://github.com/anomalyco/opencode/pull/69072)
- 识别 Node `fetch failed` 错误中位于 `cause` 的 `ENOTFOUND`、`ECONNREFUSED` 等系统错误码，恢复临时性错误的连接重试。
- 关闭 [#69070](https://github.com/anomalyco/opencode/issues/69070)，避免错误分类导致 `McpPool` 被污染。

### 6. `apply_patch` 保留文件的 CRLF 换行

- **PR**：[#68961](https://github.com/anomalyco/opencode/pull/68961)
- 修复补丁应用后 CRLF 文件变成混合换行的问题，补丁派生和行匹配阶段均保留原始换行格式。
- 关闭 [#45926](https://github.com/anomalyco/opencode/issues/45926)，有助于减少 Windows 仓库中的无意义 diff。

### 7. 浅色主题下提升当前标签页可辨识度

- **PR**：[#69074](https://github.com/anomalyco/opencode/pull/69074)
- 调整桌面端浅色主题中当前标签页的绘制方式，避免 pressed overlay 反而让当前项显得更暗。
- 关闭 [#66288](https://github.com/anomalyco/opencode/issues/66288)，直接解决视觉状态反馈不清晰的问题。

### 8. 每个位置只读取一次等待中的权限与表单请求

- **PR**：[#69071](https://github.com/anomalyco/opencode/pull/69071)
- Rust 客户端原先可能为每个会话重复请求 `/permission` 和 `/form`，修复后按位置统一读取等待请求。
- 可减少冗余 API 调用，并改善多会话客户端中的权限状态同步。

### 9. 正式启用 Rust CLI 的五项实验功能

- **PR**：[#69069](https://github.com/anomalyco/opencode/pull/69069)
- 将 `quiet-chrome`、滑动抽屉、模型选择器和自动化等每日使用中的实验功能转为正式能力。
- 表明 OpenCode 原生 Rust 客户端正在从试验阶段向完整可用客户端演进。

### 10. 为桌面端和 Web 端增加字体大小、行高调整

- **PR**：[#54499](https://github.com/anomalyco/opencode/pull/54499)
- 新增两项用户设置，可分别调整字体大小和行高，覆盖桌面端与 Web 端。
- 关闭多个历史可访问性需求 [#26269](https://github.com/anomalyco/opencode/issues/26269)、[#16145](https://github.com/anomalyco/opencode/issues/16145)、[#10423](https://github.com/anomalyco/opencode/issues/10423)。

### 其他值得关注的修复

- 目录读取越过末页时返回最后一页，而不是空结果：[#68962](https://github.com/anomalyco/opencode/pull/68962)
- 桌面端和 Web 端支持 `\[...\]` 块级数学公式：[#68956](https://github.com/anomalyco/opencode/pull/68956)
- 修复触摸设备上 chevron 挤压消息文本：[#66761](https://github.com/nandunkz/opencode/pull/66761)
- 修复 TUI 插件 scoped npm 包 ID 导致存储键异常：[#62638](https://github.com/anomalyco/opencode/pull/62638)

---

## 功能需求趋势

### 1. 结构化输出与 SDK/API 能力

社区希望 V2 Session API 原生支持 **JSON Schema 结构化输出**，代表项目 [#65530](https://github.com/anomalyco/opencode/issues/65530)。相关讨论还涉及 Anthropic 新模型对 `tool_choice: required` 的兼容，说明结构化输出不仅是格式需求，也涉及供应商适配策略。

### 2. 长会话导航与消息管理

用户对长会话中的快速定位需求持续增长：

- 请求消息时间戳：[#62857](https://github.com/anomalyco/opencode/issues/62857)
- 请求 transcript outline 和消息跳转：[#64367](https://github.com/anomalyco/opencode/issues/64367)
- 请求桌面端消息导航栏与 hover 预览：[#66775](https://github.com/nandunkz/opencode/issues/66775)

这些需求共同指向更强的会话导航、索引和可视化能力。

### 3. 桌面端 TUI 的可发现性与个性化

- 按当前目录过滤标签页：[#68191](https://github.com/anomalyco/opencode/issues/68191)
- 为标签页或会话设置自定义强调色：[#54364](https://github.com/anomalyco/opencode/issues/54364)
- 桌面端与 Web 端调整字体大小和行高：[#54499](https://github.com/anandyandrew/opencode/pull/54499)

用户希望在保持简洁界面的同时，提高多会话、多项目场景下的识别和个性化能力。

### 4. 移动端音频体验

iOS 端出现连续朗读导致“双重语音”的问题：[#69053](https://github.com/manufy/opencode/issues/69053)。随着 v2.4.6 加强音视频读取，移动端的媒体消费、朗读和上下文交互预计会成为新的需求增长点。

### 5. 输入框支持 Markdown

社区继续请求在输入框中直接使用 Markdown：[#54737](https://github.com/BEGINWITHF/opencode/issues/54737)。核心诉求不是渲染输出，而是让用户在发送长提示前能够编写格式化文本、列表和代码块。

### 6. 企业身份与远程服务集成

PR [#68709](https://github.com/vimtor/opencode/pull/68709) 提议增加企业身份登录，通过 OpenID Connect 或 token command 获取令牌，并将身份用于远程 MCP 等能力，显示企业认证正成为新的集成方向。

---

## 开发者关注点

### 工具调用协议稳定性

当天最突出的工程风险仍是不同模型和 API 返回格式不一致：XML/DSML 工具调用、尾部多余 `{}`、Responses API 缺失 `function_call_output` 等问题，均会导致工具链直接失效。开发者需要更严格的 schema 校验、兼容解析、历史转换及明确错误回退。

### 桌面端稳定性与状态同步

会话移动后列表为空、免费额度提前触发、Windows 后台服务重复重启、并发启动时数据库迁移竞争等问题，集中在桌面端和会话存储层。跨进程锁、迁移原子性、客户端与服务端状态一致性是近期重点。

### Windows 路径、Shell 与换行兼容

Windows Git Bash 会改写命令，CRLF 补丁可能产生混合换行，绝对路径引用也可能识别失败。开发者持续关注 Windows 与 Unix 环境在参数转义、路径语义和文件格式方面的一致性。

### 多代理并发与缓存效率

主代理和子代理并行时互相驱逐缓存的问题虽已关闭：[#61318](https://github.com/anomalyco/opencode/issues/61318)，但多代理、后台 shell 与 ACP 的协同仍是热点。关注点包括缓存隔离、流式生命周期、结果合并和长任务一致性。

### 商业服务可靠性

订阅续费突然失败和免费额度过早触发成为高热度问题。用户期待更透明的计费状态、明确的失败原因，以及可靠的额度统计和会话隔离。

### 可访问性与跨平台体验

终端文字不可见、当前标签页对比度不足、移动端双重朗读、触摸设备文本挤压等问题，体现出社区对不同平台、主题和辅助功能体验的细致关注。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-12-08

## 今日速览

jcode v1.5.0 今日发布，核心是支持使用自有 Claude/OpenAI 账号的 Serverless 会话，并允许用户在引导阶段选择 Serverless 或本地执行。社区开发重点集中在会话管理、模型与 Provider 配置、ACP/TUI 体验、终端兼容及鉴权可靠性；Windows 输入、OpenAI OAuth 限额判断和订阅账号连接问题成为近期故障焦点。

## 版本发布

### v1.5.0：自有 Provider 账号的 Serverless 会话

- 引导流程中可选择 Serverless 或本地执行。
- 当已有 Provider 登录能够验证邮箱时，可跳过邮箱验证码登录。
- Serverless 模式下，Claude 与 OpenAI 对话直接通过对应原生 Provider 流式返回。
- 发布说明：https://github.com/1jehuang/jcode/releases/tag/v1.5.0

## 社区热点 Issues

> 过去 24 小时仅更新 6 条 Issue，以下按影响范围和开发价值排序；其中部分 Issue 源自更早创建日期，但今日仍有更新。

1. **Windows 下首次 Bash 工具调用后，滚轮开始浏览提示历史**  
   在 VS Code、Orca 等 ConPTY/xterm.js 终端中，首次 Bash 调用后滚轮会改为向输入框发送上下键，影响提示词编辑。根因指向共享控制台输入模式清除了 `ENABLE_MOUSE_INPUT`。  
   重要性：直接影响 Windows IDE 终端中的日常交互，暴露多终端兼容层的状态管理问题。  
   社区反应：已有 1 条评论，关注度尚在早期。  
   链接：https://github.com/1jehuang/jcode/issues/2662

2. **Ghostty 在 tmux/rmux 中无法显示内联图片**  
   Mermaid、数学公式等内联图片退化为文本。原因是 multiplexer 覆盖了 `TERM` 与 `TERM_PROGRAM`，使 jcode 无法识别外层终端为 Ghostty。  
   重要性：影响多路复用环境下的图形内容渲染，也表明终端能力探测过度依赖环境变量。  
   社区反应：Issue 已在 12 月 7 日关闭，表明已有修复或维护者处理。  
   链接：https://github.com/1jehuang/jcode/issues/2659

3. **OpenAI OAuth 在周用量 99% 时被误判为额度耗尽**  
   当周用量为 99%、无五小时窗口读数且 `hard_limit_reached=false` 时，账号仍被标记为 exhausted，但同一账号的并发请求可以成功。  
   重要性：涉及 Provider 限额判定逻辑，误拦截会直接造成可用模型无法调用。  
   社区反应：暂无评论，但属于高优先级的可靠性缺陷。  
   链接：https://github.com/1jehuang/jcode/issues/2657

4. **失效的 OpenAI-compatible Profile 报出误导性错误**  
   仅配置 OpenAI-compatible Profile、未配置 Anthropic/OpenAI/Copilot 时，失效 Profile 会触发“No tokens/providers left”，并错误点名未配置的 Provider。  
   重要性：错误归因会让用户误判账号、授权或模型配置状态，增加排障成本。  
   社区反应：暂无评论，Issue 仍开放。  
   链接：https://github.com/1jehuang/jcode/issues/2655

5. **Windows 桌面端无法连接已购买的 Jcode Plus 订阅账号**  
   用户拥有每月 $20 的 Jcode Plus 订阅及 $40 未用额度，但 Windows 11 桌面端持续无法连接订阅账号。  
   重要性：直接涉及付费用户的服务可用性、额度兑现和 Windows 桌面端可靠性。  
   社区反应：已有 9 条评论，是本轮最活跃的问题之一；同作者另发重复 Issue。  
   链接：https://github.com/1jehuang/jcode/issues/2275

6. **Windows 用户报告 Jcode 无法使用**  
   同一用户提交截图寻求帮助，与订阅账号连接故障相关，当前被标记为 duplicate。  
   重要性：反映 Windows 桌面端故障可能具有共同根因，而不是单一安装问题。  
   社区反应：已有 4 条评论，但已标记重复。  
   链接：https://github.com/1jehuang/jcode/issues/2287

## 重要 PR 进展

1. **ACP 能力整合：纯文本通知、子代理状态、历史会话与会话过滤**  
   将四项 ACP 修复集中到同一分支：通知以纯文本传递并保留会话上下文，子代理状态向宿主转发，新建会话响应增加来源标记，会话列表支持过滤。  
   价值：提升 jcode 作为 ACP 客户端时的协议完整性和可集成性。  
   链接：https://github.com/1jehuang/jcode/pull/2590

2. **恢复 Session Picker 搜索并修复环境竞态与 cwd 分组**  
   合并会话选择器搜索、环境扫描竞态和当前工作目录分组修复，并基于 `fix/master_build` 统一合入。  
   价值：直接改善历史会话检索和项目级会话组织。  
   链接：https://github.com/1jehuang/jcode/pull/2592

3. **模型模态粘性及模型配置持久化**  
   图片模态不再每轮重置，选中的模型及其配置可跨会话和重载保存，并补充 Serverless Provider 的精确路由契约测试。  
   价值：减少长会话中的能力漂移，避免用户频繁重新配置模型。  
   链接：https://github.com/1jehuang/jcode/pull/2591

4. **新增 `/mcp` 命令与按服务器工具开关**  
   `/mcp` 可列出已连接服务器并按服务器启用或禁用工具，状态写入 `mcp.json`；写入时使用跨进程文件锁，避免并发会话破坏 JSON，并增强断开日志。  
   价值：提升 MCP 工具治理能力，减少不必要的工具暴露。  
   链接：https://github.com/1jehuang/jcode/pull/2645

5. **Provider 配置增强：Cursor ACP、自定义 OpenAI-compatible 与 UA Header**  
   在同一分支中加入 Cursor ACP、自定义 OpenAI-compatible Provider，以及每个 Provider 独立的 User-Agent 请求头。  
   价值：扩展第三方模型和代理服务的兼容性，为自建网关及企业接入提供更灵活配置。  
   链接：https://github.com/1jehuang/jcode/pull/2647

6. **新增 `/theme` 命令与自定义主题色板**  
   支持浅色、深色和自定义主题文件，可检测终端偏好；主题配置进入独立 palette 层，数据化而非硬编码。  
   价值：改善 TUI 可读性，并支持用户按工作环境定制视觉样式。  
   链接：https://github.com/1jehuang/jcode/pull/2646

7. **新增结构化 `ask_user` 工具与 TUI 内联选择器**  
   Agent 可在执行中发起结构化选择，界面提供数字快捷键、自由输入和超时自动选择，并记录用户实际选择的标签与值。  
   价值：增强人机协作和 Agent 决策能力，减少含糊的文本确认。  
   链接：https://github.com/1jehuang/jcode/pull/2650

8. **TUI 文件引用选择器：支持 `@file` 与 frecency 排序**  
   用户可通过 `@` 快速引用项目文件，并依据访问频率排序，减少大型代码库中手动输入完整路径的成本。  
   价值：提升提示词编写效率，是高频输入体验的重要增强。  
   链接：https://github.com/1jehuang/jcode/pull/2644

9. **恢复主分支 CI，并强化 Serverless 测试契约**  
   集中修复 Clippy `-D warnings`、Linux 测试导入、无用依赖、预算检查及 Serverless 路由测试契约，并纳入多个并行修复分支的内容。  
   价值：稳定合并和发布流程，降低功能分支叠加导致的回归风险。  
   链接：https://github.com/1jehuang/jcode/pull/2588

10. **Auth Proxy 凭据读取绑定 Grant Provider，并规范化请求框架**  
    `/v1/vault/credential` 只读取授权 Grant 指定的 Provider，不再信任调用方传入的 `X-Jcode-Provider`；编号备份槽也通过同一 Grant 解析，并统一请求 framing。  
    价值：强化多 Provider 场景下的凭据隔离和代理请求一致性。  
    链接：https://github.com/1jehuang/jcode/pull/2589

## 功能需求趋势

1. **会话管理与可检索性**  
   社区持续关注历史会话搜索、会话过滤、cwd 分组、快速删除，以及跨会话保存模型配置。相关 PR 数量最多，说明“会话可管理、状态可延续”仍是产品主线。  
   代表链接：  
   https://github.com/1jehuang/jcode/pull/2592  
   https://github.com/1jehuang/jcode/pull/2663  
   https://github.com/1jehuang/jcode/pull/2591

2. **Provider 与模型生态兼容性**  
   需求集中在自定义 OpenAI-compatible 服务、Cursor ACP、Provider 独立请求头、OAuth 限额判断和凭据隔离。新版本开放自有 Claude/OpenAI 账号后，Provider 路由与鉴权正确性将成为关键体验。  
   代表链接：  
   https://github.com/1jehuang/jcode/pull/2647  
   https://github.com/1jehuang/jcode/pull/2589  
   https://github.com/1jehuang/jcode/issues/2657

3. **IDE 与终端兼容性**  
   Windows/VS Code ConPTY 输入、Ghostty、tmux/rmux、iTerm2 和 herdr 渲染等问题，反映出 jcode 正被放入更多真实终端及 IDE 宿主中，底层终端能力探测需要更稳健。  
   代表链接：  
   https://github.com/1jehuang/jcode/issues/2662  
   https://github.com/1jehuang/jcode/issues/2659  
   https://github.com/1jehuang/jcode/pull/2652

4. **Agent 交互与工作流控制**  
   `ask_user` 内联选择器、MCP 工具开关、风险门控和自动重试等 PR 表明社区希望 Agent 更可控：既能主动询问，也能在工具权限、失败恢复和执行风险方面精细配置。  
   代表链接：  
   https://github.com/1jehuang/jcode/pull/2650  
   https://github.com/1jehuang/jcode/pull/2645  
   https://github.com/1jehuang/jcode/pull/2653

5. **记忆、上下文与效率优化**  
   记忆 sidecar Provider 和记忆优化已进入集成 PR；同时 `@file`、TPS 展示和 info 字段改进反映出用户对上下文管理、引用效率及运行状态可见性的需求。  
   代表链接：  
   https://github.com/1jehuang/jcode/pull/2651  
   https://github.com/1jehuang/jcode/pull/2644  
   https://github.com/1jehuang/jcode/pull/2648

## 开发者关注点

- **Windows 桌面端可靠性是当前最突出的用户痛点**：订阅账号无法连接、用量余额无法正常使用，直接影响付费体验，应优先核查登录、账号绑定与 Provider 路由链路。
- **限额和 Provider 状态必须避免误判**：OAuth 用量达到 99% 却被阻断、失效 Profile 报出无关 Provider，均说明 UI 提示与真实鉴权状态之间存在偏差。
- **终端输入与渲染兼容性需要系统性治理**：滚轮、ConPTY、Ghostty、tmux/rmux、iTerm2 等问题横跨输入事件、环境变量检测和图像协议，建议建立统一的终端能力探测层。
- **多 Provider 场景下的凭据隔离至关重要**：Auth Proxy 修复强调 Grant Provider 绑定，说明防止跨 Provider 读取凭据是安全与稳定性重点。
- **Agent 的可控性持续增强**：结构化用户询问、MCP 工具粒度开关、风险门控与自动重试，为生产环境中的可控 Agent 工作流奠定基础。
- **发布质量依赖稳定 CI 与明确契约**：主分支 CI 恢复、Serverless 路由测试、模型精确路由测试等进展，反映项目正从功能扩张转向合并稳定性和回归防护。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# pi 社区动态日报｜2026-12-08

## 今日速览

过去 24 小时无新版本发布，但社区集中推进了 **JSON 模式错误退出码、压缩稳定性、跨进程会话安全、Windows 进程清理与运行性能** 等改进。  
新增 Issue 中还出现了 **JWT UTF-8 解码、工具调用无限循环、RPC 权限上下文缺失** 等值得开发者关注的问题；模型提供方扩展和 XDG 文件布局调整也在持续推进。

---

## 社区热点 Issues

### 1. `cacheWarming: "idle"` 在扩展处理 turn_end 后静默失效
**状态：OPEN｜评论 21｜👍 7**

当扩展处理 `turn_end` 且上下文包含自定义消息或压缩消息时，idle cache warming 不再触发。报告中已有 507 次 `cache_warming_decision` 事件，却始终未出现预期的低概率预热路径。扩展与核心缓存状态机之间的交互值得重点关注。  
🔗 https://github.com/earendil-works/pi/issues/10956

### 2. 压缩摘要在多次压缩后不断膨胀
**状态：OPEN｜评论 7**

一次长会话经过 9 次压缩后，摘要从 17k 字符增长至 164k；最后一次压缩耗时 588 秒、输出 75k tokens。“保留全部既有信息”的更新指令可能导致摘要递归膨胀，是影响长会话稳定性和成本的重要问题。  
🔗 https://github.com/earendil-works/pi/issues/12242

### 3. 自动压缩失败后无限重试
**状态：OPEN｜标签：bug, prio:p0｜评论 4｜👍 1**

自动压缩触及模型 128k 输出上限后，工作流继续触发下一次压缩，从而形成无限循环。问题已被标记为 P0，说明自动压缩的失败熔断与恢复策略是当前高优先级风险。  
🔗 https://github.com/earendil-works/pi/issues/12483

### 4. Windows 强制关闭 pi 后 MCP stdio 服务未回收
**状态：OPEN｜评论 3**

Windows 上强制关闭 pi 后，stdio MCP 服务及其子进程仍继续运行；现有 `close()` 和 `killProcessTree()` 无法可靠处理宿主异常退出或父进程先退出的情况，存在孤儿进程与资源泄漏风险。  
🔗 https://github.com/earendil-works/pi/issues/12749

### 5. JSON 模式发生 Agent 错误仍返回成功退出码
**状态：OPEN｜标签：fix-available｜评论 3**

当最终 assistant message 的 `stopReason` 为 `error` 时，`pi --mode json` 仍以退出码 0 结束，而文本模式返回 1。对 CI、脚本自动化和批处理调用方而言，这会导致失败被误判为成功。  
🔗 https://github.com/earendil-works/pi/issues/12208

### 6. 超过目标模型上下文窗口后切换模型导致压缩死锁
**状态：CLOSED｜评论 2**

从 1M 上下文模型切换至 500k 模型时，如果现有对话已经超过新模型窗口，压缩流程会因无法合理切分待总结消息而死锁。该问题暴露了模型切换、上下文容量校验与压缩调度之间缺少协调。  
🔗 https://github.com/earendil-works/pi/issues/12914

### 7. OpenAI Codex JWT 的 Base64URL UTF-8 解码不正确
**状态：CLOSED｜评论 2**

`decodeJwt` 和 `extractAccountId` 直接使用 `atob()` 解码 JWT payload，没有正确处理 Base64URL 和 UTF-8，可能导致含非 ASCII 字符的用户标识解析异常。该问题已关闭，适合安全回归检查。  
🔗 https://github.com/earendil-works/pi/issues/12912

### 8. RPC 客户端无法识别扩展对话框对应的工具调用
**状态：CLOSED｜评论 2**

RPC 客户端收到的权限或扩展对话框请求缺少具体工具调用信息，无法把请求与对应的 tool call 关联。权限确认链路的信息不完整，可能增加自动化客户端实现权限系统的难度。  
🔗 https://github.com/earendil-works/pi/issues/12910

### 9. 多次注册 Provider 会触发完整模型运行时刷新
**状态：OPEN｜评论 4**

`registerProvider`、`registerNativeProvider`、`unregisterProvider` 及虚拟模型相关接口均可能触发完整 refresh，即使刷新禁止网络访问。对于动态注册模型的扩展，这会带来不必要的延迟与重复工作。  
🔗 https://github.com/earendil-works/pi/issues/12807

### 10. 终端颜色查询响应泄漏到 Prompt，并触发外部编辑器
**状态：CLOSED｜评论 27｜👍 4**

在 Windows mintty/ConPTY 环境中，终端颜色查询响应会泄漏到 prompt，`BEL` 控制字符还会触发外部编辑器。问题影响 0.99.x，Windows Terminal 和 0.87.1 不受影响；较高评论数显示跨终端兼容性是突出痛点。  
🔗 https://github.com/earendil-works/pi/issues/10256

---

## 重要 PR 进展

### 1. JSON 模式在最终轮次失败时返回非零退出码
**状态：CLOSED**

当最终 assistant message 以错误、中止或输出 token 上限结束时，JSON 模式现在与文本模式保持一致，输出错误事件的同时返回非零退出码，方便 CI 和封装脚本正确识别失败。  
🔗 https://github.com/earendil-works/pi/pull/12913

### 2. JSON 模式最终轮次失败退出码修复
**状态：CLOSED**

同一修复的独立 PR，关闭了 Issue #12208，明确将最终 assistant message 的停止原因映射为进程退出状态。  
🔗 https://github.com/earendil-works/pi/pull/12908

### 3. macOS 与 BSD 的 Chord 进程锁改为内核锁
**状态：OPEN｜进行中**

原实现使用临时目录中的 socket 文件作为锁所有权；持有者被信号终止后会遗留锁文件，导致后续操作持续失败。新方案改用随进程持有者终止的内核锁，提升异常退出后的自恢复能力。  
🔗 https://github.com/earendil-works/pi/pull/12635

### 4. Windows 上终止 bash 命令的完整进程树
**状态：OPEN｜进行中**

现有 `taskkill /T` 依赖父子 PID 关系，当父 shell 先退出时可能遗漏后代进程。该 PR 旨在可靠终止 bash、PowerShell 及工具产生的整个进程树，减少残留进程。  
🔗 https://github.com/earendil-works/pi/pull/11854

### 5. `/model` 过滤重复项和草稿模型
**状态：OPEN**

`/model` 将过滤 draft models，并避免与已有 preset 重复，改善模型选择器的可读性和配置准确性，对应 Issue #12711。  
🔗 https://github.com/earendil-works/pi/pull/12902

### 6. 从环境变量及 Pi 1.0 导入 Provider 登录信息
**状态：CLOSED**

新增内置插件 `p4.login-import`，可扫描机器上的模型 Provider API key，并由 owner 选择后导入。该方向降低了多设备、备份及迁移场景下的登录配置成本。  
🔗 https://github.com/earendil-works/pi/pull/12900

### 7. llama.cpp Provider 从 `LLAMA_BASE_URL` 刷新模型目录
**状态：CLOSED**

修复内置 llama.cpp Provider 的配置来源不一致：没有存储凭证时，也可根据 `LLAMA_BASE_URL` 刷新目录，并与 `LLAMA_API_KEY` 配置路径保持一致。  
🔗 https://github.com/earendil-works/pi/pull/12903

### 8. 扩展 API 暴露 llama 登录、登出及 `LlamaClient`
**状态：CLOSED**

扩展现在可管理 llama Provider 的登录状态，并在安装或启动自己的 llama server 后自动登录，便于扩展管理本地模型服务与模型切换。  
🔗 https://github.com/earendil-works/pi/pull/12754

### 9. 新增多个模型 Provider
**状态：OPEN｜进行中**

计划加入 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow 和 StepFun 等 Provider，统一使用 models.dev 模型信息，显示社区对多后端与本地/云端模型接入的持续需求。  
🔗 https://github.com/earendil-works/pi/pull/11370

### 10. Pi 文件迁移至 XDG 基础目录
**状态：OPEN**

拟按文件类型将配置、插件及其他数据迁移到 XDG 标准目录，例如配置放入 `~/.config`，改善 Linux/Unix 环境的一致性，并降低跨工具管理成本。  
🔗 https://github.com/earendil-works/pi/pull/12895

---

## 功能需求趋势

### 1. 长会话与压缩稳定性
社区最关注压缩摘要膨胀、失败无限重试、模型切换死锁以及上下文窗口计算问题。需求重点包括：

- 摘要增量更新，避免重复保存全部历史；
- 压缩失败熔断与可恢复策略；
- 模型切换前检查上下文容量；
- 长会话性能和 token 使用可观测性。

相关链接：  
🔗 https://github.com/earendil-works/pi/issues/12242  
🔗 https://github.com/earendil-works/pi/issues/12483  
🔗 https://github.com/earendil-works/pi/issues/12914

### 2. 自动化与脚本可靠性
JSON 模式错误退出码、RPC 权限上下文和最终轮次状态映射，直接影响 CI 与程序化调用。开发者希望 stdout 保持纯 JSON，同时提供可靠、可判定的进程状态与结构化错误信息。

相关链接：  
🔗 https://github.com/earendil-works/pi/issues/12208  
🔗 https://github.com/earendil-works/pi/issues/12910

### 3. 模型生态与 Provider 扩展
社区持续推动 DeepInfra、Nebius、Ollama Cloud、Scaleway、SiliconFlow、StepFun 等接入，并关注：

- Provider 注册和刷新性能；
- 草稿模型与重复模型的过滤；
- 环境变量、Pi 1.0 和本地服务之间的登录迁移；
- llama.cpp 客户端及登录能力向扩展开放。

相关链接：  
🔗 https://github.com/earendil-works/pi/pull/11370  
🔗 https://github.com/earendil-works/pi/issues/12807  
🔗 https://github.com/earendil-works/pi/pull/12902

### 4. 跨平台进程与文件生命周期
Windows MCP 子进程回收、bash 进程树终止、macOS/BSD 锁文件残留，以及 XDG 文件布局，都是提升跨平台可靠性的核心需求。

相关链接：  
🔗 https://github.com/earendil-works/pi/issues/12749  
🔗 https://github.com/earendil-works/pi/pull/11854  
🔗 https://github.com/earendil-works/pi/pull/12635

### 5. 扩展 API 丰富与前端体验
社区希望扩展能够注册 editor/footer factory、获得更明确的对话框上下文，并减少长会话输入延迟。整体方向是增强扩展控制力，同时降低终端渲染开销。

相关链接：  
🔗 https://github.com/earendil-works/pi/pull/12885  
🔗 https://github.com/earendil-works/pi/issues/12899  
🔗 https://github.com/earendil-works/pi/issues/12910

---

## 开发者关注点

- **自动化必须能可靠识别失败**：JSON 输出虽然结构化，但退出码错误会让 CI 误判成功，这是近期最明确且已有修复的阻塞点。
- **压缩机制需要可控、可终止**：摘要膨胀和失败重试会同时放大 token 成本、响应延迟与长会话不稳定性。
- **Windows 进程管理仍不够可靠**：MCP 服务和 shell 后代进程可能残留，需要覆盖强杀、孤儿进程及父进程提前退出等场景。
- **多实例共享会话存在数据一致性风险**：相关问题虽已关闭，但 stale leaf、分叉 session tree 和跨窗口投递说明会话文件仍缺少充分的并发保护。
- **长会话交互性能正在成为瓶颈**：极长会话中 footer 每次渲染都重算上下文和用量，会显著增加按键延迟；社区已提出懒加载、缓存与增量计算诉求。
- **工具调用需要失控保护**：单条消息产生约 1,000 次垃圾 bash 调用的问题，推动社区提出单消息工具调用上限和退化解循环检测。
- **终端兼容性要求细致**：mintty/ConPTY 的颜色查询响应和 BEL 控制符问题说明跨平台终端行为仍需大量兼容性测试。
- **包发布与发现链路需修复**：npm 新发布包未及时进入 `npm search`，进而无法被 pi.dev/packages 收录，影响 pi-package 生态曝光。
- **扩展生态需要更稳定的公共 API**：Provider、llama、editor/footer、权限对话框与 session helper 的可访问性，是扩展作者关注的核心方向。

相关链接：  
🔗 https://github.com/earendil-works/pi/issues/12909  
🔗 https://github.com/earendil-works/pi/issues/7885  
🔗 https://github.com/earendil-works/pi/issues/12266  
🔗 https://github.com/earendil-works/pi/issues/12911

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*