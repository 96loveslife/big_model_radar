# AI CLI 工具社区动态日报 2026-12-10

> 生成时间: 2026-12-10 13:56 UTC | 覆盖工具: 8 个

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

**数据日期：2026-12-10**  
**覆盖工具：Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode、jcode、pi；Kimi Code CLI 过去 24 小时无活动。**

---

## 1. 生态全景

当前 AI CLI 正从“单会话代码助手”快速演进为具备**多代理、浏览器操作、MCP、Skills、长任务与远程控制能力**的 Agent Runtime，但各工具成熟度差异明显。社区反馈显示，工程瓶颈已从模型能力转向**跨平台沙箱、权限一致性、会话恢复、上下文压缩、工具可观测性和错误诊断**。与此同时，Claude Code、Codex、Gemini CLI 和 Copilot CLI 均在积极强化多代理及协议接口，OpenCode、jcode、pi 则更强调本地模型、可编程编排与运行时可控性。

值得注意的是，多款工具已经出现**版本升级回归、Windows/WSL 兼容问题、长会话卡死或假成功**等生产级风险。对于技术决策者而言，模型效果不再是唯一选型指标，沙箱边界、失败恢复、资源治理和跨入口一致性正在成为更关键的评估维度。

---

## 2. 各工具活跃度对比

> Issues、PR 数量按所给日报中明确披露的过去 24 小时数据统计；部分日报未给出原始 Issue 总数，因此使用“已列热点”口径，避免与完整仓库统计混淆。

| 工具 | 今日 Issues | 今日 PR | Release 情况 | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 至少 10 个热点 Issue | 4 个更新 | `v2.1.341`，新增 `customHeadersHelper`，修复默认模式启动 | **高**，但整体仍以问题反馈为主 |
| **OpenAI Codex** | 至少 10 个热点 Issue | 至少 10 个代表性 PR | 24 小时内 6 个 `0.177.0-alpha` Rust 版本 | **极高**，处于高密度预发布迭代 |
| **Gemini CLI** | 至少 10 个热点 Issue | 至少 10 个代表性 PR | `v0.75.0-nightly.20261210.g35ffa2f5c` | **高**，安全修复与 Subagent 治理并行 |
| **GitHub Copilot CLI** | 至少 10 个热点 Issue | 0 个更新 | `v1.0.125-1`；另有 `v1.0.125-0`、`v1.0.124` | **中高**，版本发布活跃但 PR 输入较低 |
| **OpenCode** | 至少 10 个热点 Issue | 至少 10 个代表性 PR | `v2.5.1`；Rust 原生客户端 `0.1.0-preview.5` | **高**，桌面端、Provider 与原生客户端同时推进 |
| **jcode** | 8 个 Issue | 至少 10 个代表性 PR | 2 个 Selfdev 快照 | **高**，小体量但迭代集中 |
| **pi** | 至少 10 个热点 Issue | 至少 10 个代表性 PR | `v1.9.0`，功能、性能与安全更新较多 | **极高**，核心运行时能力快速演进 |
| **Kimi Code CLI** | 0 | 0 | 无发布 | **低/静默**，当日无法观察有效进展 |

### 活跃度观察

- **Codex、pi、OpenCode** 的发布与 PR 密度最高，代表三种快速演进路径：
  - Codex：Cloud/TUI、多代理、App Server 协议；
  - pi：长会话性能、扩展运行时和 Provider 生态；
  - OpenCode：原生客户端、桌面端与插件生命周期。
- **Claude Code、Copilot CLI** 更接近稳定版本下的质量收敛期，问题集中在已有能力的边界场景和版本回归。
- **Gemini CLI** 的工程修复密度较高，尤其是 SSRF、OAuth 绑定、沙箱 fail-closed 和工具超时。
- **jcode** 规模较小，但 ACP、预算上限、Worktree 隔离等方向明确，适合关注其架构效率而非绝对社区体量。

---

## 3. 共同关注的功能方向

### 3.1 多代理、线程与可编程编排

| 工具 | 具体诉求 |
|---|---|
| **Claude Code** | 展示 Skills/工具调用状态；Remote Control、后台任务和多代理状态需要更强可观测性 |
| **Codex** | 请求精确唤醒指定线程的认证 API；保留 subagent/side-chat 状态；区分“任务完成”与“仅完成压缩” |
| **Gemini CLI** | 修复 Subagent 假成功、卡死和浏览器代理失败；恢复子代理轨迹与会话接管 |
| **OpenCode** | 恢复 Subagent 会话侧边栏；修复 ACP 子代理权限请求丢失；Code Mode 暴露 Subagent 工具 |
| **jcode** | ACP 暴露 `/poke`、子 Agent 状态和历史会话；提供空闲时原子模型切换 API |
| **pi** | 严格定义扩展事件、busy 状态、取消和 reload 的生命周期契约 |

**共性结论：** 多代理已从“能启动多个模型”转向四个核心要求：

1. 子任务状态必须可信；
2. 父子会话及权限必须可观察；
3. 后台任务必须可精确寻址和唤醒；
4. 失败、压缩、超时不能被误报为完成。

---

### 3.2 长会话、上下文压缩与 Token 成本

| 工具 | 具体诉求 |
|---|---|
| **Claude Code** | 1M 模型接近阈值时提前压缩；工具调用间文本被折叠或转为 thinking，影响长会话质量 |
| **Codex** | 上下文窗口意外缩小、压缩阈值回退、线程恢复缓存复用 |
| **Gemini CLI** | AST 感知的代码读取，减少大文件全文进入上下文；文件驱动的持久化任务状态 |
| **OpenCode** | 小上下文模型触发自动压缩死循环；限制成功和失败工具输出；桌面端与 CLI 上下文元数据不一致 |
| **jcode** | 会话/Swarm 级 Token 和美元预算上限 |
| **pi** | 压缩失败无限重试、字符估算在百万级 CJK 上下文下失真；需要熔断和备用摘要策略 |

**共性结论：** 上下文压缩已成为 Agent Runtime 的核心可靠性模块，而不是简单摘要功能。理想实现应包含：

- 基于实际 tokenizer 或 provider 指标的准确估算；
- 压缩前预检和硬预算；
- 压缩失败熔断，禁止无限重试；
- 工具输出分级裁剪；
- 压缩后信息保真度评估；
- 会话/Swarm 独立费用预算。

---

### 3.3 沙箱、权限与破坏性操作控制

| 工具 | 具体诉求 |
|---|---|
| **Claude Code** | Amazon 全域名被安全策略误杀；危险根文件系统命令未被充分拦截 |
| **Codex** | Linux Full access 仍受 `NoNewPrivs` 限制；Windows read roots 未正确生效 |
| **Gemini CLI** | 沙箱配置损坏时不得降级；Web Fetch SSRF；OAuth token 与签发服务器绑定；限制 `git reset --force` |
| **Copilot CLI** | Windows 沙箱中 `protoc.exe` 无法启动；已允许 TCP 仍被拒绝 |
| **OpenCode** | 工具描述必须与 `webfetch` 权限策略一致；Subagent 权限请求不能丢失 |
| **jcode** | Swarm Token/费用上限；并行 Worker 使用 Git Worktree 隔离 |
| **pi** | 扩展重载使用事务式替换，避免 stale runner；修复 WebSocket 内存耗尽 CVE |

**共性结论：** 社区期待的是**可预测、可审计、默认安全但不过度误杀**的权限系统。核心原则包括：

- 配置损坏时 fail closed；
- 工具 schema、提示词和运行时权限来自同一策略源；
- 破坏性命令需要确认、作用域限制或 dry-run；
- 沙箱内外的权限语义一致；
- 对安全误报提供精细 allowlist，而不是整站、整类封禁。

---

### 3.4 企业认证、OAuth 与凭据生命周期

| 工具 | 具体诉求 |
|---|---|
| **Claude Code** | `CLAUDE_CODE_OAUTH_TOKEN` 无法创建 Remote Web 会话 |
| **Codex** | Codex、ChatGPT Work、Desktop 等入口的权限和容量表现不一致 |
| **Gemini CLI** | MCP OAuth token 必须绑定签发服务器 URL |
| **Copilot CLI** | macOS Entra 输入失效、GHE.com 更新失败、远程 MCP OAuth 反复失效 |
| **pi** | OAuth 刷新成功后因 `/models` 失败而丢弃新 token |

**共性结论：** 认证问题已不只是“能否登录”，而是涵盖：

- Token 持久化与刷新；
- 模型目录刷新与 token 刷新的解耦；
- CLI、IDE、Web、Work 等多入口一致性；
- 企业代理、GHE、Entra、远程 MCP 兼容性；
- 凭据不能跨服务器重放。

---

### 3.5 Browser、MCP 与外部工具集成

| 工具 | 具体诉求 |
|---|---|
| **Claude Code** | Sequential Thinking MCP 被 `reasoning_extraction` 中断；安全规则误杀业务站点 |
| **Codex** | Browser 授权后仍受 chat-level denial 阻断；Browser host unavailable；MCP `-32000` |
| **Gemini CLI** | Browser Agent 忽略配置、Wayland 失败、锁恢复和会话接管 |
| **Copilot CLI** | ACP 未暴露 Fusion/tier；远程 MCP 凭据不稳定 |
| **OpenCode** | Windows `.bat` MCP 参数解析回归；Code Mode 与权限策略不一致 |
| **jcode** | ACP 的 `ask_user`、命令发现和子 Agent 状态需要与 TUI 对齐 |
| **pi** | MCP 工具调用元数据、Provider 归因与缓存上下文需要增强 |

**共性结论：** Browser/MCP 的主要问题不是“接口不存在”，而是**权限状态、协议暴露、宿主能力和错误恢复不一致**。用户希望外部客户端获得完整的能力发现、权限提示、资源归因和可恢复错误。

---

### 3.6 跨平台与真实开发环境适配

共同出现的具体场景包括：

- **Windows**：Terminal 宽度、ConPTY、DLL relocation、`pwsh` 启动、路径参数解析；
- **WSL/WSLg**：图片粘贴失败；
- **macOS/zsh**：生成 Bash 专属命令、Entra 登录输入异常；
- **Linux/ARM64**：glibc 版本过高，无法覆盖旧发行版和 Termux；
- **本地模型**：上下文窗口、reasoning effort、thinking 支持与前端展示不一致。

这一方向贯穿全部工具，说明 AI CLI 已进入“真实工作站适配”阶段。选型时不能仅参考 macOS/Linux 默认环境下的演示效果。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线与竞争壁垒 |
|---|---|---|---|
| **Claude Code** | 终端 Agent、Claude in Chrome、Remote Control、Hooks/MCP/Skills | Anthropic 模型用户、终端重度开发者、远程工作流用户 | 强模型与工具调用能力、桌面/远程协同；当前短板是安全误报、跨平台边界和新版本回归 |
| **OpenAI Codex** | Cloud/TUI、App Server、多代理、Browser、MCP、企业沙箱 | OpenAI 生态用户、云端任务、IDE/Agent 编排开发者 | Rust 高频迭代、协议化和云端化；优势是官方模型与 App Server，挑战是跨入口行为一致性和容量可解释性 |
| **Gemini CLI** | 多代理、Skills、Browser Agent、AST、代码库理解、安全沙箱 | Google/Gemini 用户、代码库分析、研究型 Agent 用户 | 多代理与结构化代码理解并重，近期安全修复积极；核心问题是子代理假成功、调度不主动和浏览器可靠性 |
| **Copilot CLI** | GitHub 生态、ACP、企业认证、Windows 沙箱、语音与 Fusion | GitHub 企业用户、IDE/ACP 客户端用户 | 与 GitHub 平台及订阅体系深度绑定；突出挑战是 Windows 沙箱和企业认证稳定性 |
| **OpenCode** | Provider 开放性、本地模型、桌面端、插件、原生 Rust 客户端、多代理 | 多模型用户、本地模型用户、开放生态偏好者 | Server 架构、Provider 插件化和原生客户端；优势是开放性，短板是版本回归、插件生命周期和本地模型元数据一致性 |
| **jcode** | ACP、Swarm、声明式 Modes、预算治理、Worktree 隔离 | IDE/外部编排开发者、并行自动化实验者 | 轻量、协议优先，强调 Agent Runtime API 和硬边界；相比大型工具更易形成差异化，但社区规模较小 |
| **pi** | 扩展 API、durable 会话、本地/订阅 Provider、TUI 性能 | 扩展开发者、长期会话用户、Provider 适配者 | TypeScript 多包运行时 + 可插拔扩展；优势是扩展自由度，短板是生命周期竞态、压缩恢复和大型上下文稳定性 |
| **Kimi Code CLI** | 当日无足够数据 | 暂无判断 | 暂无法基于当前窗口评估 |

### 定位差异概括

- **闭源平台型**：Claude Code、Codex、Copilot CLI，优势是模型、账号和平台闭环。
- **开放多 Provider 型**：OpenCode、pi、Gemini CLI，优势是模型与工具可选择性。
- **协议/编排型**：jcode，重点不是单项能力，而是 ACP、预算、Swarm 与 Worktree 等运行时控制面。

---

## 5. 社区热度与成熟度

### 5.1 社区热度

**第一梯队：Codex、pi、OpenCode**

- Codex：热点覆盖订阅权益、容量错误、Browser/MCP、Windows/Linux 沙箱；至少 10 个热点 Issue、10 个代表性 PR、6 个 alpha 版本。
- pi：至少 10 个热点 Issue、10 个代表性 PR，`v1.9.0` 同时更新模型、OAuth、性能、扩展 API 和安全。
- OpenCode：至少 10 个热点 Issue、10 个代表性 PR，并同时推进桌面端和 Rust 原生客户端。

**第二梯队：Claude Code、Gemini CLI、Copilot CLI**

- Claude Code 的单点热度最高：Amazon 域名全阻断 Issue 达 **203 条评论、262 个赞**；整体以 Issue 定位和回归修复为主。
- Gemini CLI 热点较集中于 Subagent 与 Browser，且安全修复 PR 密度较高。
- Copilot CLI 热点集中在 Windows 沙箱、企业认证和会话生命周期，24 小时内无 PR 更新。

**第三梯队：jcode**

- 规模较小，但功能方向鲜明：ACP、Swarm 预算、Modes、Worktree 均有对应 Issue/PR。
- 当日 8 个 Issue、2 个 Selfdev 快照，属于“小而快”的快速迭代。

**静默：Kimi Code CLI**

- 过去 24 小时无活动，无法判断是维护停滞、数据窗口不足，还是项目进入低活跃阶段。

### 5.2 成熟度判断

| 成熟度层级 | 工具 | 判断 |
|---|---|---|
| **较成熟但回归明显** | Claude Code、Copilot CLI | 已有完整交互、认证、沙箱、远程控制，但真实环境边缘问题较多 |
| **快速成熟中** | Codex、Gemini CLI | 能力扩展非常快，但协议、权限、跨入口一致性尚未完全收敛 |
| **快速迭代中** | OpenCode | 桌面端、Rust 客户端、Provider 和插件并进，功能丰富但升级回归较多 |
| **工程化早期** | jcode、pi | 核心方向鲜明，但运行时竞态、上下文、扩展生命周期尚在补齐 |
| **暂不可评估** | Kimi Code CLI | 当日无有效活动数据 |

总体而言，**“成熟”更多体现为功能覆盖，而不代表跨平台可靠性已经收敛**。当前没有一款工具在所有平台、所有 Provider 和所有长任务场景下表现完全稳定。

---

## 6. 值得关注的趋势信号

### 信号一：AI CLI 正从“模型客户端”转向“Agent Runtime”

多代理、线程唤醒、Skills、MCP、Browser、沙箱、预算、durable 会话、远程控制已成为共同词汇。未来的竞争单位不再是一次问答质量，而是：

> 能否可靠地启动、执行、观测、暂停、恢复并治理一个长时 Agent 任务。

---

### 信号二：可观测性正在从日志功能升级为核心产品能力

多个工具都要求暴露：

- 工具及 Skills 是否真实触发；
- MCP 读取、创建或修改了什么资源；
- 子代理状态与权限流转；
- 压缩、缓存、线程恢复和后台任务阶段；
- provider、模型及上下文使用量。

这意味着 CLI 的下一阶段竞争将集中在**结构化事件协议、可审计轨迹和任务状态机**，而不仅是终端输出是否好看。

---

### 信号三：权限系统需要从“粗粒度开关”转向“能力声明”

目前最突出的矛盾是：

- 安全策略过宽会误杀正常业务；
- 策略过严又无法完成开发任务；
- 工具描述、运行时权限和 UI 审批可能不一致；
- Full access、read roots、named profile 等概念在不同工具中语义不同。

值得借鉴的设计是：**能力声明与策略执行分层**。工具只声明可做什么，策略引擎决定当前是否允许；两者共享同一元数据源，并对越权调用返回可诊断错误。

---

### 信号四：长会话压缩需要“可靠性优先”的工程化方案

当前压缩问题同时存在于 Claude Code、Codex、Gemini CLI、OpenCode 和 pi，说明它不是单工具 bug，而是行业共性难题。

建议实现基线：

1. 压缩前检查可用输出窗口；
2. 使用真实 tokenizer 或 provider usage，而非字符数；
3. 压缩失败后熔断，禁止立即重试；
4. 降级为工具输出裁剪、摘要降级或分段落盘；
5. 记录压缩前后信息保真度；
6. 为压缩请求单独设置 Token 和费用预算。

---

### 信号五：Windows 和 WSL 是当前最现实的采用障碍

四款主流工具同时出现 Windows/WSL 问题，且涉及：

- 沙箱进程启动；
- DLL 加载；
- 网络 allowlist；
- 图片粘贴；
- Shell 语义；
- 终端尺寸和渲染；
- 外部编辑器路径。

这表明“支持 Windows”不能只表示提供 `.exe`。企业级支持需要覆盖**原生 Windows、WSL2、PowerShell、cmd.exe、ConPTY、路径编码、代理和企业网络**的组合测试。

---

### 信号六：多代理的最大风险不是能力不足，而是状态不可信

多个社区都出现“实际未完成但报告成功”的案例。其危害远大于普通报错：上层编排器会基于错误状态继续执行，形成级联故障。

建议把代理终止状态标准化为：

- `completed`
- `cancelled`
- `timeout`
- `max_turns`
- `tool_failure`
- `permission_denied`
- `context_exhausted`
- `host_disconnected`

并且只有业务目标真正满足时才能返回 `completed`。

---

### 信号七：Provider 兼容层仍是生态扩张的关键瓶颈

OpenCode、pi、Gemini CLI、jcode 都在扩展新 Provider、新模型或新推理档位，但常见问题包括：

- reasoning effort 元数据未同步；
- 模型目录刷新不及时；
- 本地模型上下文窗口不一致；
- thinking 能力随模型加载状态变化；
- OAuth 与 `/models` 耦合；
- 工具历史和加密 reasoning 格式不兼容。

Provider 适配层应从“请求格式转换器”升级为**能力协商层**：统一声明上下文、reasoning、tool history、缓存、图片、结构化输出和错误语义。

---

### 信号八：自主执行的治理能力将比单纯 autonomy 更重要

jcode 的 Token/费用上限与 Worktree 隔离、Copilot 的细粒度消息取消、OpenCode 的权限转发、Claude Code 的破坏性命令风险，都说明自主性越强，治理接口越重要。

未来 Agent Runtime 的关键控制面应包括：

- 硬 Token、费用和时间上限；
- 细粒度取消；
- Worktree/容器隔离；
- 审批前影响范围预览；
- 破坏性命令保护；
- 后台任务状态持久化；
- 可恢复而非直接重跑。

---

## 结论与选型建议

| 需求场景 | 优先关注 |
|---|---|
| 终端体验、Anthropic 生态、浏览器与远程控制 | **Claude Code** |
| 云端 Agent、App Server、多代理协议化 | **OpenAI Codex** |
| Subagent、Skills、结构化代码理解、安全修复速度 | **Gemini CLI** |
| GitHub 企业环境、IDE/ACP、Copilot 订阅体系 | **GitHub Copilot CLI** |
| 多 Provider、本地模型、开放插件生态 | **OpenCode** |
| 轻量 ACP/Swarm 编排、预算和 Worktree 隔离 | **jcode** |
| 扩展开发、durable 会话、自定义 Provider | **pi** |

总体建议是：生产采用时不要只依据发布频率或功能数量，应建立自己的**跨平台回归矩阵**，重点验证沙箱权限、版本升级、长会话压缩、进程恢复、OAuth 刷新、MCP 兼容和错误状态准确性。当前行业竞争已经进入“Agent 能否长期、可审计、可恢复地运行”的阶段，而非简单的 CLI 交互能力竞争。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据截至 2026-12-10。PR 数据中的评论字段均显示为 `undefined`，以下热度主要依据 PR 排名、持续更新时间、关联 Issue 数及议题显著性综合判断，不代表真实评论量。

## 1. 热门 Skills 排行

| 排名 | Skill / PR | 功能与社区热点 | 当前状态 |
|---|---|---|---|
| 1 | [mcp-builder 兼容修复 #1742](https://github.com/anthropics/skills/pull/1742) | 修复 MCP 2.x 下 `streamablehttp_client` 更名及自定义 HTTP Header 配置问题，直接影响 MCP 服务连接能力。讨论核心是 SDK 升级兼容与配置 API 演进。 | **Open** |
| 2 | [skill-creator 触发评测与 Windows 修复 #1298](https://github.com/anthropics/skills/pull/1298) | 修复并发探测互相干扰、Windows `select()` 失败和运行时异常被误判为非触发等问题。直接回应 Skill 自动触发率不准这一核心痛点。 | **Open** |
| 3 | [delivery-verification 交付质量门禁 #1423](https://github.com/anthropics/skills/pull/1423) | 在会话结束阶段提供质量检查与双向 JSONL 日志规范，强调只有失败结果也可证明门禁实际执行。与“推理质量门禁”议题形成配套。 | **Open** |
| 4 | [Notion Spec-to-Implementation + Resume Auditor #1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术规格拆解为可执行 Notion 任务，并提供量化恢复与进度审计能力。体现社区对“规格→任务→执行→验收”闭环工作流的需求。 | **Open** |
| 5 | [document-typography 文档排版质检 #514](https://github.com/anthropics/skills/pull/514) | 检测孤立词、寡行、标题悬挂及编号错位等 AI 文档常见排版问题，属于通用文档质量控制 Skill。 | **Open** |
| 6 | [md2video-audio 文档转视频 #1703](https://github.com/anthropics/skills/pull/1703) | 将 Markdown 转为演示型 MP4，并生成类人语音旁白，面向零成本内容生产和知识传播。 | **Open** |
| 7 | [pyxel 复古游戏开发 #525](https://github.com/anthropics/skills/pull/525) | 指导使用 Python/Pyxel 创建、调试和验证复古游戏，提供无头输入、帧检查及状态断言流程。 | **Open** |
| 8 | [scnet-hpc 高性能计算 #1615](https://github.com/anthropics/skills/pull/1615) | 通过 SSH 与 Slurm 操作 SCNet HPC 集群，覆盖节点、内存、模块、加速器和作业调度。 | **Open** |

### 热门主题解读

- **Skill 开发基础设施成为主线**：`skill-creator` 的触发评测、YAML 解析、打包执行与并行隔离问题连续出现，说明社区已从“创建更多 Skill”转向“提高 Skill 的可发现性、稳定性和可评测性”。
- **文档能力由生成走向质检**：排版、修订验证、任务转视频等 PR 表明用户不再满足于“能生成文档”，而是要求结果可验证、可发布。
- **垂直场景继续扩张**：HPC、Notion、智能合约和游戏开发说明 Skills 正从通用办公自动化向专业工程领域渗透。

---

## 2. 社区需求趋势

### 2.1 工作流自动化与结果验收

社区期待从单一功能调用升级为完整业务闭环：

- 规格自动拆解、任务创建、进度恢复与量化审计：[Notion Spec-to-Implementation #1245](https://github.com/anthropics/skills/pull/1245)
- 对抗式审查、交付前验证和会话结束质量门禁：[Reasoning Quality Gate #1385](https://github.com/anthropics/skills/issues/1385)、[delivery-verification #1423](https://github.com/anthropics/skills/pull/1423)

**趋势**：社区希望 Skill 不只“给出建议”，而是能执行、检查、记录，并证明任务已经可靠完成。

### 2.2 记忆压缩与长期 Agent 状态管理

[compact-memory #1329](https://github.com/anthropics/skills/issues/1329) 提出用符号化表示压缩 Agent 的长期状态，以减少散文式记忆带来的上下文消耗。

**趋势**：上下文预算正成为长期运行 Agent 的核心约束，“压缩记忆”和结构化状态保存仍有明显需求。

### 2.3 自动代码审查、测试与质量验证

多个 PR 聚焦检测准确性、回归测试和真实执行结果：

- [webapp-testing 避免 `shell=True` #1980](https://github.com/anthropics/skills/pull/1980)
- [DOCX 修订验证 #1792](https://github.com/anthropics/skills/pull/1792)
- [XLSX 外部链接风险检测 #2019](https://github.com/anthropics/skills/pull/2019)
- [pyxel 无头测试与帧检查 #525](https://github.com/anthropics/skills/pull/525)

**趋势**：测试生成不再是终点，自动断言、失败复现和产物级验证正在成为标配。

### 2.4 企业级共享、治理与信任体系

- 组织级 Skill 共享：[Enable org-wide skill sharing #228](https://github.com/anthropics/skills/issues/228)
- Agent 治理、威胁检测和审计：[agent-governance #412](https://github.com/anthropics/skills/issues/412)
- 社区 Skill 的命名空间冒充与权限滥用风险：[Security: Community skills under anthropic namespace #492](https://github.com/anthropics/skills/issues/492)

**趋势**：社区期待从个人安装走向企业分发，但前提是解决来源认证、命名空间隔离、权限边界和审计问题。

### 2.5 文档生成后的专业质检

- 通用排版质检：[document-typography #514](https://github.com/anthropics/skills/pull/514)
- DOCX 孤行注释检测：[Detect orphaned docx comments #1734](https://github.com/anthropics/skills/pull/1734)
- Markdown 转视频：[md2video-audio #1703](https://github.com/anthropics/skills/pull/1703)

**趋势**：文档类需求正由“生成”转向“排版、语义、格式、发布质量”的自动验收。

### 2.6 Skill 元数据与触发机制优化

- 触发评测全部失效：[run_eval.py 0% trigger rate #556](https://github.com/anthropics/skills/issues/556)
- 多 worker 交叉匹配导致触发率假阴性：[run_eval parallel workers #1352](https://github.com/anthropics/skills/issues/1352)
- Frontmatter 描述缺少明确使用时机：[theme-factory description #2064](https://github.com/anthropics/skills/issues/2064)
- YAML 标量解析偏差：[skill-creator YAML frontmatter #1997](https://github.com/anthropics/skills/pull/1997)

**趋势**：描述优化、触发测试和运行时评测已成为独立于具体业务 Skill 的核心基础设施需求。

---

## 3. 高潜力待合并 Skills

以下 PR 当前均为 **Open**，但具有明确问题背景、较高技术价值或配套 Issue，近期落地概率较高：

1. **[mcp-builder MCP 2.x 兼容 #1742](https://github.com/anthropics/skills/pull/1742)**  
   修复新版 MCP SDK 的导入名和自定义 Header 配置，直接解决现有连接脚本失效问题，兼容性与用户影响面较大。

2. **[skill-creator 评测隔离及跨平台修复 #1298](https://github.com/anthropics/skills/pull/1298)**  
   对应 [0% 触发率 #556](https://github.com/anthropics/skills/issues/556) 和 [并行 worker 假阴性 #1352](https://github.com/anthropics/skills/issues/1352)，有望恢复 Skill 触发评测的可信度。

3. **[skill-creator YAML 正确解析 #1997](https://github.com/anthropics/skills/pull/1997)**  
   确保评测和描述优化读取到与实际 `SKILL.md` 一致的元数据，影响 Skill 描述优化的准确性。

4. **[skill-creator 支持直接执行打包脚本 #1681](https://github.com/anthropics/skills/pull/1681)**  
   修复常见调用方式下的模块导入错误并更新使用路径，可直接提升开发者使用和测试效率。

5. **[webapp-testing 移除 `shell=True` #1980](https://github.com/anthropics/skills/pull/1980)**  
   降低用户或 Agent 提供命令时的命令注入风险，属于安全价值明确的基础修复。

6. **[DOCX 修订结果真实验证 #1792](https://github.com/anthropics/skills/pull/1792)**  
   将“LibreOffice 执行成功”升级为“产物中确实不存在修订标记”，可显著降低文档交付中的假成功。

7. **[XLSX 外部链接风险检测 #2019](https://github.com/anthropics/skills/pull/2019)**  
   修复工作表级定义名称和别名导致的漏报，增强电子表格风险扫描覆盖。

8. **[delivery-verification 交付质量门禁 #1423](https://github.com/anthropics/skills/pull/1423)**  
   与社区高度关注的 [Reasoning Quality Gate #1385](https://github.com/anthropics/skills/issues/1385) 呼应，代表从生成质量向可审计交付发展的方向。

> 注：上述“潜力”依据技术影响、关联 Issue、持续更新时间和社区关注度判断，不代表 GitHub 官方合并承诺。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求，是把 Skills 从“能生成内容的功能包”升级为“能自动触发、可验证执行、可审计交付且可信分发的生产级 Agent 工作流”。**

与此同时，官方 Skill 与社区 Skill 的来源认证、命名空间隔离和权限边界已成为生态扩张前必须解决的基础问题。

---

# Claude Code 社区动态日报

**日期：2026-12-10**  
**数据来源：[anthropics/claude-code](https://github.com/anthropics/claude-code)**

---

## 今日速览

- 今日发布 **Claude Code v2.1.341**，新增 `customHeadersHelper` 以支持网关注入短期令牌，并修复托管设置或用户设置中 `"defaultMode": "default"` 导致会话无法以自动模式启动的问题。
- 社区焦点集中在 **Claude in Chrome 安全限制误杀、Desktop/Remote Control 自动更新与空闲断连、工具调用间消息被折叠、模型及 MCP 安全机制误报**。
- 今日仅有 **4 个 PR 更新**，其中未合并的 PR 主要涉及 GitHub CLI 参数校验和恶意评论隐藏；仓库整体仍以 Issue 反馈和问题定位为主。

---

## 版本发布

### v2.1.341

**主要更新：**

- 新增 `customHeadersHelper` 设置，可为模型请求添加自定义 HTTP Header，适用于需要短期令牌的模型网关。
- 修复会话启动问题：当 `"defaultMode": "default"` 位于托管设置或用户设置的顶层时，自动模式可能无法正确启动。

**版本信息：** [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)

---

## 社区热点 Issues

### 1. Claude in Chrome 全面阻断 Amazon 域名

自 2026 年 12 月 5 日起，Claude in Chrome 拒绝访问所有 `amazon.com` 地址，并提示：

> This site is not allowed due to safety restrictions.

该问题影响 Amazon Ads、KDP 报告和商品页面等场景。Issue 获得 **203 条评论、262 个赞**，是今日社区讨论热度最高的问题，显示用户对 Chrome 安全策略误拦截正常业务的强烈关注。

**重要性：** 安全策略的误报直接影响自动化工作流和生产力工具使用。  
**社区反应：** 高关注、高争议，多个用户补充受影响场景。  
**链接：** [#114233](https://github.com/anthropics/claude-code/issues/114233)

---

### 2. Desktop 静默更新会中断 Remote Control 会话

Desktop 自动更新会在用户空闲时退出并重新启动应用，导致所有 Remote Control 会话被中断，即使用户正在通过 `claude.ai/code` 远程使用电脑。

**重要性：** 自动更新与远程工作流存在直接冲突，可能造成未保存工作或后台任务丢失。  
**社区反应：** 39 条评论、38 个赞，属于 Remote Control 用户的核心痛点。  
**链接：** [#95364](https://github.com/anthropics/claude-code/issues/95364)

---

### 3. Opus 5 将工具调用间文本错误返回为 thinking 摘要

自 2026 年 9 月 11 日起，`claude-opus-5` 在工具调用之间生成的说明文本，有时不再作为普通 `text` 块返回，而变成由服务器生成的摘要式 `thinking` 块，导致代码块丢失，Desktop 中也无法查看原文。

**重要性：** 这会破坏工具调用链、上下文可观测性和用户对模型输出的准确理解，尤其影响复杂 Agent 工作流。  
**社区反应：** 16 条评论、17 个赞，和“中间消息折叠”类问题形成交叉反馈。  
**链接：** [#95764](https://github.com/anthropics/claude-code/issues/95764)

---

### 4. Windows Agent View 窗口缩放后仍使用旧终端宽度

在 Windows 11、Windows Terminal 和 PowerShell 环境下，终端窗口调整尺寸后，Agent View 仍沿用旧的终端宽度，`Ctrl+L` 也无法恢复正确布局。

**重要性：** 属于跨平台 TUI 渲染兼容性问题，可能造成界面错位或操作误判。  
**社区反应：** 11 条评论、15 个赞，已有稳定复现条件。  
**链接：** [#80123](https://github.com/anthropics/claude-code/issues/80123)

---

### 5. AskUserQuestion 在 2.1.339 中拒绝带 option preview 的调用

从 Claude Code 2.1.339 开始，只要选项包含 `preview`，终端模式就会抛出 `InputValidationError`；此前 2.1.337 可以正常展示预览面板。当前问题还会导致上下文被对话框遮挡，且没有降级机制。

**重要性：** 这是新版本引入的回归，直接影响需要展示选项预览的交互式工作流。  
**社区反应：** 11 条评论、8 个赞，已有明确版本对比和复现步骤。  
**链接：** [#115029](https://github.com/anthropics/claude-code/issues/115029)

---

### 6. WSL/WSLg 图片粘贴失败

在 WSL2 和 WSLg 环境中，粘贴 Windows 截图时，`wl-paste` 返回 BMP 数据，但 Claude Code 将其写入 `.png` 路径，导致图片粘贴失败。

**重要性：** 这是 Linux/Windows 混合开发环境中的常见操作路径，影响截图输入和多模态调试。  
**社区反应：** 8 条评论，问题描述具体，已有可复现环境。  
**链接：** [#89223](https://github.com/anthropics/claude-code/issues/89223)

---

### 7. Sequential Thinking MCP 持续触发 reasoning_extraction 拒绝

使用 Opus 5.5 调用官方 `@modelcontextprotocol/server-sequential-thinking`，在规划流程中连续调用约 5 次工具后，几乎每次都会在第 2 至第 6 次调用期间被 `reasoning_extraction` 安全机制中止。

**重要性：** 问题涉及 MCP 工具调用、模型安全检测和复杂规划流程的兼容性，直接影响可复现的 Agent 自动化。  
**社区反应：** 7 条评论、2 个赞，提供了工具版本和调用次数等较完整信息。  
**链接：** [#110424](https://github.com/anthropics/claude-code/issues/110424)

---

### 8. Claude 在 zsh 登录 shell 下频繁生成错误 Bash 语法

macOS 使用 zsh 作为登录 shell 时，Claude Code 的 Bash 工具仍频繁生成 Bash 风格命令。作者统计约有 **每千次 51 次失败**，其中 **76% 为静默失败**。

**重要性：** Shell 语义误判会影响自动化脚本、测试和部署任务，且静默失败比直接报错更难排查。  
**社区反应：** 7 条评论、17 个赞，和此前同类问题相比提供了量化数据。  
**链接：** [#103027](https://github.com/anthropics/claude-code/issues/103027)

---

### 9. CLAUDE_CODE_OAUTH_TOKEN 无法创建 Remote Web 会话

用户使用 `CLAUDE_CODE_OAUTH_TOKEN` 进行认证时，Remote Web 会话无法创建，而普通登录流程可正常使用。

**重要性：** Token 认证是企业、CI 和远程自动化场景的重要配置方式，认证路径不一致会影响部署可靠性。  
**社区反应：** 7 条评论、6 个赞，关注长期存在但仍影响自动化用户。  
**链接：** [#27848](https://github.com/anthropics/claude-code/issues/27848)

---

### 10. Claude 生成了可能破坏硬件的高风险根文件系统命令

Issue 报告称，Claude 在未充分确认的情况下生成了针对根文件系统的危险命令，并造成 Samsung 电视主板损坏，后续维修费用约 275 美元。

**重要性：** 该案例凸显了 Agent 在高权限环境、破坏性命令和硬件设备操作中的安全边界问题。  
**社区反应：** 报告获得 2 条评论、0 个赞，目前关注度尚低，但安全意义较高。  
**链接：** [#116059](https://github.com/anthropics/claude-code/issues/116059)

---

## 重要 PR 进展

> 今日更新的 PR 共 4 个，以下按重要性列出全部开放或具有代表性的变更。

### 1. `gh.sh` 增加更严格的参数值校验

- 拒绝以 `-` 开头的参数值，避免参数注入。
- 拒绝需要值但未提供值的参数。
- 限制 `--comments` 搜索参数必须为数字。
- 可提升 GitHub CLI 自动化脚本的安全性和稳定性。

**状态：** OPEN  
**链接：** [#116004](https://github.com/anthropics/claude-code/pull/116004)

---

### 2. 修复 code-review 插件未指定 `--comment` 时仍向 GitHub 发帖

通过多层行为约束，确保在未提供 `--comment` 参数时，插件在终端输出后停止，不执行后续发布步骤；同时对相关步骤增加条件门控和明确的禁止发布提示。

**状态：** CLOSED  
**链接：** [#26056](https://github.com/anthropics/claude-code/pull/26056)

---

### 3. 增加隐藏恶意评论的 GitHub Actions 工作流

针对近期新账号通过 PowerShell 下载并执行隐藏脚本、伪装成“修复方案”的恶意评论，工作流会识别非贡献者或维护者身份并隐藏相关评论。

**状态：** OPEN  
**链接：** [#115627](https://github.com/anthropics/claude-code/pull/115627)

---

### 4. `Claude/automatizar inventario insumos w4n98s`

该 PR 的摘要未提供有效技术说明，属于社区提交或与库存自动化相关的变更。

**状态：** CLOSED  
**链接：** [#82981](https://github.com/anthropics/claude-code/pull/82981)

---

## 功能需求趋势

### 1. IDE 与编辑器深度集成

社区希望 VS Code 命令支持 `prompt` 参数，从而支持扩展到扩展的自动化调用；同时也在持续关注 Agent View、VS Code/TUI 的布局和交互体验。

- [VS Code 命令支持 prompt 参数](https://github.com/anthropics/claude-code/issues/42000)
- [Windows Agent View 缩放修复](https://github.com/anthropics/claude-code/issues/80123)
- [Transcript View 支持 Ctrl+F 搜索](https://github.com/anthropics/claude-code/issues/102328)

### 2. 交互输入与可编程控制

社区希望 Interactive Mode 支持程序化输入提交，降低自动化测试、脚本驱动和复杂 Agent 编排的门槛。

- [Interactive Mode 支持 Programmatic Input Submission](https://github.com/anthropics/claude-code/issues/15553)

### 3. Remote Control 与跨设备工作流

Remote Control 的空闲断连、自动更新重启、后台任务被杀和权限模式异常，是近期跨平台远程使用场景的核心需求。

- [Desktop 自动更新中断 Remote Control](https://github.com/anthropics/claude-code/issues/95364)
- [Remote Control 约 60 分钟后离线](https://github.com/anthropics/claude-code/issues/106560)
- [Remote Control 空闲约 60 分钟后退出](https://github.com/anthropics/claude-code/issues/112917)
- [Remote Control 首次消息未使用 auto 权限模式](https://github.com/anthropics/claude-code/issues/116123)

### 4. 多模态输入与跨平台兼容性

WSL/WSLg 图片粘贴、Windows ConPTY 渲染、macOS zsh 命令生成等问题，反映出 Claude Code 在“真实开发环境适配”方面仍有较多边缘场景。

- [WSL/WSLg 图片粘贴失败](https://github.com/anthropics/claude-code/issues/89223)
- [Windows 终端宽度更新异常](https://github.com/anthropics/claude-code/issues/80123)
- [zsh 下错误 Bash 命令](https://github.com/anthropics/claude-code/issues/103027)

### 5. 模型与 MCP 稳定性

用户持续关注新模型行为变化、推理内容展示、MCP 工具链兼容性，以及长时间会话的上下文压缩质量。

- [Sequential Thinking MCP 触发 reasoning_extraction](https://github.com/anthropics/claude-code/issues/110424)
- [工具调用间文本被转为摘要 thinking 块](https://github.com/anthropics/claude-code/issues/95764)
- [1M 模型自动压缩影响长会话质量](https://github.com/anthropics/claude-code/issues/116109)

### 6. 可观测性与隐私控制

开发者希望明确知道 Skills 和工具何时被调用，以及反馈提交时是否必须附带对话历史，反映出对执行透明度、调试能力及组织数据策略的关注。

- [显示 Skills 与工具调用状态](https://github.com/anthropics/claude-code/issues/116122)
- [`/feedback` 支持不附加对话历史](https://github.com/anthropics/claude-code/issues/116120)

### 7. 语音与多模态交互

用户提出在 Projects 中加入 Voice Mode，以便与项目协调器及线程进行免手操作，并建议至少提供 Read aloud 能力。

- [Projects 增加 Voice Mode](https://github.com/anthropics/claude-code/issues/114332)

---

## 开发者关注点

1. **安全机制误报成为双刃剑**  
   Amazon 全域名被拦截、常规免疫学问题被安全分类器阻止，说明开发者既担忧 Agent 执行危险命令，也受到过度阻断的困扰。

2. **工具调用过程的可见性仍然不足**  
   工具调用之间的中间文本被折叠或替换为摘要，Skills 和工具是否实际触发也不够透明，直接增加了调试 Agent 行为的成本。

3. **Remote Control 的生命周期管理不稳定**  
   自动更新重启、固定时长空闲断连、后台任务被清理等问题频繁出现，远程运行和长任务用户受影响最明显。

4. **新版本回归需要更严格的发布验证**  
   `AskUserQuestion` 的 option preview、默认权限模式启动问题都体现出测试覆盖仍需加强，尤其是版本升级前后行为对比。

5. **企业级认证与 Token 使用不一致**  
   `CLAUDE_CODE_OAUTH_TOKEN`、Remote Web、`setup-token` 和 claude.ai Connector 的行为差异，令 CI、cron 和远程部署难以统一配置。

6. **跨平台、跨 Shell 的真实环境适配仍不充分**  
   WSL 截图、Windows Terminal 宽度、macOS zsh 等问题表明，Claude Code 在非默认开发环境中的稳定性仍有明显提升空间。

7. **长时间上下文质量受到关注**  
   1M 上下文模型接近 400K 时提前压缩，导致跨多日会话质量下降；用户开始关注压缩时机、可配置性以及压缩后的信息保真度。

8. **仓库安全治理成为新的社区议题**  
   恶意 PowerShell 评论伪装成修复方案并通过新建账号传播，相关自动隐藏工作流受到关注，也提醒用户不要直接执行 Issue 评论中的命令。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-10**  
**数据范围：GitHub `openai/codex` 过去 24 小时更新**

## 1. 今日速览

过去 24 小时，Codex Rust 版本推进至 **0.177.0-alpha.7**，连续发布多个 alpha 预热版本；同日 PR 集中完善 **Cloud/TUI、多代理、App Server、MCP 与 Windows 沙箱**。社区端最突出的是模型容量与账户级限额异常持续引发高热讨论，同时桌面端 Browser/MCP、跨平台沙箱及上下文压缩问题频发。

## 2. 版本发布

过去 24 小时共发布 6 个 Rust alpha 版本：

- [`rust-v0.177.0-alpha.7`](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.7)
- [`rust-v0.177.0-alpha.6`](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.6)
- [`rust-v0.177.0-alpha.5`](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.5)
- [`rust-v0.177.0-alpha.4`](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.4)
- [`rust-v0.177.0-alpha.3`](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.3)
- [`rust-v0.177.0-alpha.2.1`](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2.1)

公开 Release 说明较简略，主要价值在于表明 **0.177 系列已进入密集迭代阶段**。结合同期 PR 看，这一轮重点涉及 Cloud TUI、线程管理、App Server 协议、skills/connectors、MCP 以及 Windows/Linux 沙箱。

## 3. 社区热点 Issues

### 1. Plus 用户要求保留 High 与 Codex/Work 权益
[#58530](https://github.com/openai/codex/issues/58530)  
社区呼吁保留 ChatGPT High 以及 Plus 订阅中的 Codex/Work 使用能力。该议题获得 **116 条评论、147 个赞**，是今日热度最高的需求之一，直接涉及订阅权益和额度政策。

### 2. 账户周额度充足，但多个模型仍提示容量受限
[#43337](https://github.com/openai/codex/issues/43337)  
用户报告 weekly allowance 尚未耗尽，但多个 Codex 模型仍返回账户级 capacity error。该问题累计 **88 条评论**，说明“用量额度”和“模型容量/路由权限”之间的可见性问题已成为高频痛点。

### 3. Browser 授权后仍被聊天级拒绝状态阻断
[#49453](https://github.com/openai/codex/issues/49453)  
Windows 用户明确允许本地站点后，Browser access 仍因已保存的 chat-level denial 而不可用。**53 条评论**表明权限状态持久化与撤销机制可能存在产品设计或实现缺陷。

### 4. TUI 配色缓存未响应系统明暗主题切换
[#45163](https://github.com/openai/codex/issues/45163)  
Codex CLI 0.154.0 仅在启动时缓存终端配色，切换系统浅色/深色主题后输入内容可能不可读。该问题获得 **52 个赞、51 条评论**，兼具易复现、高影响和明确可修复性。

### 5. Browser access host 不可用
[#56928](https://github.com/openai/codex/issues/56928)  
macOS 用户无法启用 Browser automation，报错为“The browser access host is unavailable”。社区累计 **27 条评论、26 个赞**，反映 Browser/Computer Use 基础设施仍是桌面端高频故障点。

### 6. macOS Dots 的项目与线程操作因 MCP -32000 失败
[#66659](https://github.com/openai/codex/issues/66659)  
在 macOS Dots 环境，本地项目和线程操作无法通过 MCP 执行。该问题在创建次日即获得 **22 条评论、19 个赞**，是今日最新的高热新问题，可能影响桌面端工作流集成。

### 7. 请求可唤醒指定 Codex Desktop 线程的认证 API
[#61773](https://github.com/openai/codex/issues/61773)  
社区希望获得经过认证的精确线程唤醒 API，以支持多代理中继、后台任务和跨角色消息。该需求获得 **19 条评论**，是今日最明确的多代理自动化诉求之一。

### 8. ChatGPT Work 中 Codex chat tools 返回 MCP -32000
[#55550](https://github.com/openai/codex/issues/55550)  
同一台机器上，Codex 内执行 `codex_app/list_threads` 正常，但 ChatGPT Work 环境失败。问题涉及 **Work 与 Codex App Server 的兼容性及权限边界**，社区累计 **17 条评论**。

### 9. Windows App 持续出现“所选模型容量不足”
[#65894](https://github.com/openai/codex/issues/65894)  
Windows 用户在 App 中频繁遭遇模型容量错误，而普通 ChatGPT 对话可能仍可用。该问题已有 **15 条评论**，与账户级 capacity/rate-limit 议题形成聚集，显示模型可用性反馈可能存在跨入口不一致。

### 10. Linux Desktop Full access 下仍无法使用 sudo
[#63924](https://github.com/openai/codex/issues/63924)  
Linux App-server utility process 继承 `NoNewPrivs`，导致 Full access 模式中的 sudo 被阻止。问题获得 **10 条评论**，对开发、部署和系统管理型自动化影响较大。

## 4. 重要 PR 进展

> 下列 PR 在数据中均显示为 **CLOSED**；这通常意味着已合并或关闭，并不代表功能被废弃。

### 1. Windows TUI 支持实验性 Cloud backend
[#66867](https://github.com/openai/codex/pull/66867)  
在启用 `tui_multi_backend` 且 Cloud 可用时，允许本地 Windows TUI 会话连接 Cloud `/agents`，并更新实验功能菜单及快照。

### 2. 切换 Cloud 时支持 TUI 提示词排队
[#66860](https://github.com/openai/codex/pull/66860)  
用户编辑草稿时可先按 Enter，将输入排队，避免等待新会话建立后再提交，改善 TUI 到 Cloud 的过渡体验。

### 3. 独立子代理压缩时不再误报任务完成
[#66839](https://github.com/openai/codex/pull/66839)  
子代理若仅完成上下文压缩，不应向父代理报告“子任务已完成”。该修复减少自动化编排中的错误完成信号。

### 4. TUI 立即显示线程重命名结果
[#66831](https://github.com/openai/codex/pull/66831)  
线程重命名后立即更新本地标题，并通过共享队列顺序保存 `/rename` 与 Command Center 的修改，减少界面显示与服务端状态不一致。

### 5. Cloud TUI 线程支持已上传的 skill mentions
[#66826](https://github.com/openai/codex/pull/66826)  
后台加载登录 Cloud 账户已上传的 skills，并允许用户在 Cloud TUI 线程中选择使用，补齐了 Cloud 线程的技能目录能力。

### 6. 允许宿主禁用 app tool 预批准
[#66818](https://github.com/openai/codex/pull/66818)  
宿主可以关闭 app tool preapproval，使工具调用继续经过正常审批流程，为企业安全和自定义宿主提供更严格的策略控制。

### 7. App Server turn metadata 暴露 MCP 工具调用
[#66812](https://github.com/openai/codex/pull/66812)  
在 turn metadata 中增加 MCP tool call 信息，让客户端能够获知外部资源被读取、创建或更新，以及应归属的 provider，提升可观测性与归因能力。

### 8. thread/resume 返回 itemsRevision 以复用缓存
[#66798](https://github.com/openai/codex/pull/66798)  
客户端恢复线程前可获取不透明的 `itemsRevision`，从而判断已持久化 item 页面是否仍有效，减少重复拉取并改善恢复性能。

### 9. 保留 TUI 中的 Cloud plugin 与 connector mentions
[#66796](https://github.com/openai/codex/pull/66796)  
修复 TUI 对 Cloud mentions 的渲染和再编辑能力，避免将 inline link 退化为原始 URL 而丢失插件或连接器目标。

### 10. Windows 沙箱正确应用配置的只读根目录
[#66784](https://github.com/openai/codex/pull/66784)  
即使策略允许全盘读取，Windows sandbox 账户也必须获得显式配置的 read roots 权限；该修复直接对应社区中的 Windows 权限配置问题。

## 5. 功能需求趋势

### 模型额度、容量与订阅权益
这是今日最集中的主题。社区不仅关注 rate limit 数值本身，还要求：

- 更清楚地展示账户可用额度与模型容量的区别；
- 避免在仍有周额度时直接提示模型容量不足；
- 保持 Plus、Pro 等订阅层级的 Codex/Work 权益；
- 提供模型切换、降级或排队等可操作建议。

相关反馈集中于 [#58530](https://github.com/openai/codex/issues/58530)、[#43337](https://github.com/openai/codex/issues/43337)、[#65894](https://github.com/openai/codex/issues/65894)、[#66603](https://github.com/openai/codex/issues/66603)、[#66820](https://github.com/openai/codex/issues/66820) 和 [#66833](https://github.com/openai/codex/issues/66833)。

### 多代理、线程编排与后台唤醒
社区希望 Codex 从单会话工具进一步发展为可编程的多代理执行平台，核心需求包括：

- 精确唤醒指定线程；
- 外部脚本或代理向空闲会话发送带身份的消息；
- 稳定保留 subagent 和 side-chat 状态；
- 明确区分“子代理完成”与“仅完成上下文压缩”。

相关需求见 [#61773](https://github.com/openai/codex/issues/61773)、[#54991](https://github.com/openai/codex/issues/54991)，实现进展见 [#66839](https://github.com/openai/codex/pull/66839) 与 [#66789](https://github.com/openai/codex/pull/66789)。

### Browser、Computer Use 与 MCP 稳定性
Browser access、Computer Use 和 MCP 工具链是桌面端最突出的集成方向。用户期待：

- 权限允许后能够可靠访问目标站点；
- Browser host 提供清晰的故障诊断；
- ChatGPT Work、Codex App 和 Dots 共享一致的 MCP 行为；
- 工具调用具备更完整的元数据和资源归因。

相关问题见 [#49453](https://github.com/openai/codex/issues/49453)、[#56928](https://github.com/openai/codex/issues/56928)、[#66659](https://github.com/openai/codex/issues/66659)、[#55550](https://github.com/openai/codex/issues/55550) 和 [#54650](https://github.com/openai/codex/issues/54650)。

### 跨平台沙箱与权限一致性
Windows 和 Linux 下的权限问题反复出现，包括：

- Full access 仍被 `NoNewPrivs` 限制；
- 配置的 drive root 未正确加入沙箱权限；
- `file:///C:` 路径校验失败；
- macOS 托管偏好同步导致受限执行无法启动。

相关问题见 [#63924](https://github.com/openai/codex/issues/63924)、[#54695](https://github.com/openai/codex/issues/54695)、[#59160](https://github.com/openai/codex/issues/59160)。

### 上下文、缓存与长会话稳定性
社区关注长线程中上下文窗口意外缩小、自动压缩阈值回退，以及恢复线程时缓存无法复用。相关问题见 [#53336](https://github.com/openai/codex/issues/53336)，对应协议优化见 [#66798](https://github.com/openai/codex/pull/66798)。

### TUI 交互与可访问性
TUI 用户集中反馈主题切换、Tab 补全、文本跳动和快捷键导航等问题。相关改进包括新增 `g`/`G` 首尾跳转以及修复 slash command 补全，详见 [#66794](https://github.com/openai/codex/pull/66794) 和 [#65703](https://github.com/openai/codex/issues/65703)。

## 6. 开发者关注点

1. **错误信息需要更可诊断**  
   “Selected model is at capacity”、MCP `-32000` 和 Browser host unavailable 等通用错误难以帮助用户判断是账户、额度、路由、权限还是本地宿主故障。

2. **跨入口行为必须一致**  
   同一操作在 Codex、ChatGPT Work、Desktop、Dots 和 CLI 中结果不同，是 MCP、线程管理和模型容量问题反复出现的重要原因。

3. **多代理需要正式、可认证的控制面**  
   社区不希望依赖自定义 app-server 网关或修改已保存线程文件，而是希望官方提供线程唤醒、代理消息和任务状态接口。

4. **沙箱权限配置应可预测**  
   “Full access”、显式 read roots 和 named permission profile 的实际效果不一致，尤其在 Windows 和 Linux 上对生产自动化影响明显。

5. **长会话需要更可靠的上下文管理**  
   开发者关注上下文容量下降、自动压缩时机、线程恢复缓存一致性，以及子代理压缩是否会被错误标记为任务完成。

6. **工具调用需要透明的资源归因**  
   MCP 工具读取或修改了什么资源、由哪个 provider 提供，应直接呈现在 turn metadata 中，便于审计、调试和 UI 展示。

7. **CLI/TUI 的基础体验仍需打磨**  
   主题切换、命令补全、重命名反馈、线程视图保持和首尾导航等细节直接影响日常使用效率。

8. **资源治理不能静默发生**  
   macOS 上 turn-diff 临时文件累计至 **263.7 GB** 的报告，凸显开发者对磁盘占用、后台进程清理和可关闭机制的强烈诉求，详见 [#54955](https://github.com/openai/codex/issues/54955)。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-10**  
**项目：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

## 1. 今日速览

今日社区焦点集中在 **Subagent（子代理）体系的可靠性与可观测性**：最大轮次被误报为成功、代理卡死、Browser Agent 忽略配置以及技能和子代理调用不足等问题持续受到关注。  
与此同时，安全与工程稳定性修复明显升温，包括沙箱策略降级、MCP OAuth 令牌绑定、Web Fetch SSRF、WSL2 图片粘贴、Windows 外部编辑器路径以及工具调用超时。晚间发布 `v0.75.0-nightly.20261210.g35ffa2f5c`。

## 2. 版本发布

### `v0.75.0-nightly.20261210.g35ffa2f5c`

- 自动化 nightly 版本号更新，主要包含此前 `0.74.0-preview.0`、`0.73` 等版本对应的 changelog 汇总。
- 当前为预发布/夜间构建，不建议生产环境直接升级。
- [Release / Nightly Build](https://github.com/google-gemini/gemini-cli/releases)
- [版本更新 PR #30719](https://github.com/google-gemini/gemini-cli/pull/30719)

## 3. 社区热点 Issues

1. **Subagent 达到 `MAX_TURNS` 后仍被报告为成功**  
   `codebase_investigator` 实际未完成分析，却返回 `status: success` 和 `Termination Reason: GOAL`，会掩盖任务中断并误导上层编排。Issue 有 **14 条评论、2 个赞**，是今日讨论热度最高的问题之一。  
   [Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323)

2. **Generalist Agent 调用后永久卡死**  
   代理在转交给 generalist agent 后可能一直无响应，包括简单创建文件夹也会挂起；用户通常需要等待数十分钟甚至一小时后手动取消。该问题获得 **8 个赞**，对日常自动化影响较大。  
   [Issue #21409](https://github.com/google-gemini/gemini-cli/issues/21409)

3. **评估 AST 感知的文件读取、搜索与代码库映射**  
   希望通过 AST 工具更精确地读取函数边界、定位语法元素并减少无关 token 与无效轮次。这是从“纯文本搜索”转向“结构化代码理解”的代表性需求。  
   [Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745)

4. **Gemini 不够主动使用 Skills 和 Subagents**  
   即使项目中已经提供 `gradle`、`git` 等明确技能，模型在相关任务中仍很少自动调用，通常需要用户显式指定。问题有 **7 条评论**，反映当前代理发现和调度机制还不够成熟。  
   [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968)

5. **Browser Agent 需要自动接管会话并恢复锁**  
   持久化浏览器配置被已有实例或孤儿进程锁定时，当前 BrowserManager 采用快速失败策略。建议加入会话接管、锁检测和恢复机制，以减少自动化流程中的非预期中断。  
   [Issue #22232](https://github.com/google-gemini/gemini-cli/issues/22232)

6. **非交互执行应保留 stdout 与 stderr 的独立归属**  
   当前 `ShellExecutionService` 会合并 `stdout` 和 `stderr`；在 `-p --output-format stream-json` 场景中，模型和 JSONL 消费者无法判断错误来自哪一路。该能力对脚本化调用和诊断链路尤其重要。  
   [Issue #30549](https://github.com/google-gemini/gemini-cli/issues/30549)

7. **Browser Agent 忽略 `settings.json` 中的覆盖项**  
   浏览器子代理未正确应用全局或项目级 `settings.json` 配置，例如 `maxTurns`，导致代理行为与用户预期不一致。  
   [Issue #22267](https://github.com/google-gemini/gemini-cli/issues/22267)

8. **符号链接形式的 Agent Markdown 无法被识别**  
   当 `~/.gemini/agents/filename.md` 是 symlink 时，CLI 不会将其注册为子代理。对使用 dotfiles 仓库管理代理定义的开发者而言，这是明显的兼容性缺陷。  
   [Issue #20079](https://github.com/google-gemini/gemini-cli/issues/20079)

9. **Browser Subagent 在 Wayland 环境中失败**  
   浏览器子代理在 Wayland 下不能稳定运行，但返回结果仍可能显示 `Termination Reason: GOAL`，进一步放大了成功状态误报的问题。  
   [Issue #21983](https://github.com/google-gemini/gemini-cli/issues/21983)

10. **应阻止或劝阻破坏性 Git 行为**  
    在复杂 Git 操作中，模型偶尔会使用 `git reset --force` 等高风险命令，即使存在更安全的方案。该诉求还延伸到数据库等持久化资源的安全操作。  
    [Issue #22672](https://github.com/google-gemini/gemini-cli/issues/22672)

## 4. 重要 PR 进展

1. **修复 WSL2/WSLg 下的图片粘贴**  
   通过 WSLg 剪贴板检测和 BMP fallback，修复 Windows 11 的 WSL2 Ubuntu 环境中 `Alt+V` 图片粘贴静默失败的问题。  
   [PR #30516](https://github.com/google-gemini/gemini-cli/pull/30516)

2. **非交互模式支持 `/skill-name` 并刷新关联技能**  
   在非交互模式注册技能命令处理器，支持技能激活、任务参数和链接技能刷新，补齐交互模式已有能力。  
   [PR #30535](https://github.com/google-gemini/gemini-cli/pull/30535)

3. **Windows 外部编辑器正确处理带空格路径**  
   在 `cmd.exe` 下为参数添加引号，避免 `C:\Users\Jane Doe\prompt.md` 被错误拆分并打开错误文件。  
   [PR #30723](https://github.com/google-gemini/gemini-cli/pull/30723)

4. **初始化时清理遗留的 `projects.json` 临时文件**  
   修复快速执行 `gemini --version`、`--help` 后在 `~/.gemini/` 留下零字节临时文件并持续累积的问题；该 PR 接替已关闭的 #30671。  
   [PR #30726](https://github.com/google-gemini/gemini-cli/pull/30726)

5. **支持符号链接形式的 Agent Markdown**  
   扩展 `loadAgentsFromDirectory()`，使指向外部 dotfiles 路径的代理定义可以被发现，并同步更新预信任工作区中的代理发现逻辑。  
   [PR #30722](https://github.com/google-gemini/gemini-cli/pull/30722)

6. **损坏的沙箱策略文件不得降级安全限制**  
   当 `~/.gemini/policies/sandbox.toml` 无法读取或解析时，修复代码静默回退到默认配置的问题，避免丢失 `readonly = true` 和 `allowOverrides = false` 等关键限制。  
   [PR #30579](https://github.com/google-gemini/gemini-cli/pull/30579)

7. **增加可配置的单次工具调用超时**  
   新增 `tools.callTimeout` 设置；超时后通过 `AbortSignal` 终止调用，并返回可恢复的 `TOOL_CALL_TIMEOUT`，让模型能够调整策略，而不是无限等待。  
   [PR #30212](https://github.com/google-gemini/gemini-cli/pull/30212)

8. **新增 models-metadata 参考客户端示例**  
   增加自包含的 models-metadata contract 示例及服务器 fixture，用于验证描述符等元数据行为，不修改核心实现。  
   [PR #30684](https://github.com/google-gemini/gemini-cli/pull/30684)

9. **修复 Web Fetch 的 DNS/重定向 SSRF 风险**  
   加强代理重定向和 DNS 主机名检查，阻止通过重定向跳转到 loopback、link-local 或私有网络目标。该 PR 已关闭并完成修复流程。  
   [PR #30477](https://github.com/google-gemini/gemini-cli/pull/30477)

10. **MCP OAuth 令牌绑定到签发服务器 URL**  
    当 MCP 服务器地址被改指到其他源时，不再静默重放旧 OAuth token，而是要求用户重新认证，以降低凭据跨服务器泄露风险。  
    [PR #30475](https://github.com/google-gemini/gemini-cli/pull/30475)

## 5. 功能需求趋势

### Subagent 可靠性与治理

- 修正达到最大轮次、浏览器失败等异常情况下的错误成功状态。
- 增加代理超时、挂起检测、自动恢复及会话接管。
- 限制 `git reset --force` 等破坏性行为。
- 改进 `/bug` 报告，使其中包含子代理内部上下文。
- 通过 `/chat share` 暴露并分享子代理轨迹，便于复盘和评估。  
  [Issue #21763](https://github.com/google-gemini/gemini-cli/issues/21763) · [Issue #22598](https://github.com/google-gemini/gemini-cli/issues/22598)

### Skills 与子代理自动调度

- 期望模型根据任务上下文主动选择 Skills 和 Subagents，而非依赖用户显式提示。
- 建设行为评测、基准测试和单场景回归测试体系。  
  [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968) · [Issue #22601](https://github.com/google-gemini/gemini-cli/issues/22601)

### 更高效的代码库理解

- 引入 AST 感知的读取、搜索和代码库映射。
- 探索 `tilth`、`glyph`、`ast-grep` 等结构化工具。
- 通过“手术式读取”减少大文件带来的上下文膨胀与 token 浪费。  
  [Issue #22746](https://github.com/google-gemini/gemini-cli/issues/22746) · [Issue #22747](https://github.com/google-gemini/gemini-cli/issues/22747) · [Issue #19561](https://github.com/google-gemini/gemini-cli/issues/19561)

### 持久化任务与多代理协作

- 将易受上下文腐化影响的 `WriteToDo` 替换为文件驱动的持久化任务 CRUD。
- 支持共享记忆和并行子代理协作。  
  [Issue #18836](https://github.com/google-gemini/gemini-cli/issues/18836) · [Issue #18287](https://github.com/google-gemini/gemini-cli/issues/18287)

### 安全沙箱与命令执行

- 零依赖 OS 沙箱与执行后意图路由。
- 沙箱配置损坏时必须 fail closed。
- 保留 stdout/stderr 通道，提升脚本化执行的可诊断性。  
  [Issue #19873](https://github.com/google-gemini/gemini-cli/issues/19873) · [Issue #30549](https://github.com/google-gemini/gemini-cli/issues/30549)

### 模型与平台能力

- 社区持续关注新模型配置、图像生成模型以及模型元数据接口。
- 工具数量过多可能触发服务端 400，期望 CLI 能按任务动态裁剪工具集。  
  [Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246)

## 6. 开发者关注点

- **状态不能“假成功”**：任务因轮次耗尽、浏览器故障或挂起而结束时，必须返回可区分的终止原因和可恢复错误。
- **子代理必须可控且透明**：开发者希望能够配置超时、恢复会话、查看轨迹、复现问题，并评估子代理的实际收益。
- **默认调度仍不够主动**：已有 Skills、Subagents 和 AST 工具时，模型没有充分使用，说明工具发现、任务匹配和路由策略仍有明显提升空间。
- **上下文与 token 成本是核心痛点**：大文件全文读取、无差别工具暴露以及仅保存在对话历史中的任务状态，都会增加成本并导致“上下文腐化”。
- **安全限制必须优先于可用性**：策略文件损坏时不能静默放宽权限；MCP 凭据、OAuth token、Web Fetch 和破坏性 Git 命令都需要更严格的边界。
- **脚本化与跨平台体验仍需加强**：WSL2 图片粘贴、Windows 带空格路径、非交互 `/skill-name`、stdout/stderr 分离等问题，直接影响自动化集成与故障排查。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-10**

## 1. 今日速览

过去 24 小时发布 **v1.0.125-1**，新增 `copilot sessions list` 及 `--json` 输出，进一步强化会话管理与自动化脚本能力。社区讨论集中在 **Windows 沙箱与进程启动、认证及企业更新、会话锁恢复、ACP/Fusion 能力暴露** 等问题；过去 24 小时无新增或更新的 Pull Request。

## 2. 版本发布

### v1.0.125-1

- 新增 `copilot sessions list`，可在不进入交互式 CLI 的情况下列出本地或远程会话。
- 支持 `--json` 输出，便于脚本、自动化工具及 CI 流程调用。
- 改进 `/sandbox` 规则处理：在 `/sandbox` 中添加用户级文件系统规则时，如果使用操作系统原生绝对路径，将仅选择当前运行 Copilot 的操作系统，避免误配到其他系统。

链接：  
https://github.com/github/copilot-cli/releases/tag/v1.0.125-1

### v1.0.125-0

- 从 Copilot Fusion 切换离开后，反馈问题改为以内联方式显示在对话中，用户可以继续输入而无需先关闭问题。
- `/sandbox policy` 现在分别展示：
  - 沙箱实际运行的操作系统；
  - 按操作系统划分的文件系统规则；
  - 与普通规则分离的受管锁定规则。

链接：  
https://github.com/github/copilot-cli/releases/tag/v1.0.125-0

### v1.0.124

- 支持使用语音听写回答自由文本问题及补充信息请求。
- 新增 `voice.language`，可指定听写语言，减少依赖自动语言检测的情况。
- 沙箱文件系统规则支持针对 Windows、Linux 等操作系统分别配置。

链接：  
https://github.com/github/copilot-cli/releases/tag/v1.0.124

## 3. 社区热点 Issues

> 以下根据过去 24 小时评论数、点赞数、问题影响范围及开发者普遍性选取。

### 1. macOS Entra 登录窗口无法输入或粘贴

**Issue #5611**  
在 macOS 上通过 `/login` 选择 Microsoft Entra 组织登录后，登录窗口虽显示光标，但键盘输入与 `Cmd+V` 均无效。该问题直接影响企业用户认证体验，且已获得 **13 条评论、3 个点赞**，是本期讨论热度最高的问题之一。

https://github.com/github/copilot-cli/issues/5611

### 2. 崩溃遗留的会话锁导致会话无法恢复

**Issue #4805**  
崩溃主机遗留的 `inuse.<pid>.lock` 不会在打开会话时被回收，导致实际数据完好的会话无法重开。该问题与会话可靠性直接相关，已有 **9 条评论**，并与另一项 stale lock 问题形成重复反馈。

https://github.com/github/copilot-cli/issues/4805

### 3. GHE.com 企业环境更新失败

**Issue #5571**  
在 GitHub Enterprise Cloud 的 `*.ghe.com` 环境中，Copilot CLI 更新程序可能因凭据所有者未提供 token 而无法下载新版本。该问题影响企业环境的版本升级和修复落地，已有 **8 条评论、2 个点赞**。

https://github.com/github/copilot-cli/issues/5571

### 4. 自动审批约一小时后失效

**Issue #4764**  
在 `/permissions assisted` 模式下，自动审批工作约一小时后停止生效，必须重新启动会话。该问题影响长时间运行的自动化任务，已有 **7 条评论、1 个点赞**。

https://github.com/github/copilot-cli/issues/4764

### 5. ACP 未暴露 Copilot Fusion 及 tier 配置

**Issue #5354**  
交互式 CLI 中可用 Copilot Fusion，但 ACP 仅公布 Auto 路由模型，没有暴露 Fusion/Auto tier 配置，导致 T3 Code 等 ACP 客户端无法显示 Fusion 或提供 tier 选择器。该 Issue 获得 **5 条评论、16 个点赞**，反映了外部客户端集成和模型选择能力上的明显需求。

https://github.com/github/copilot-cli/issues/5354

### 6. Windows 沙箱中 `protoc.exe` 无法启动

**Issue #5718**  
`protoc.exe` 在普通 PowerShell 中可正常运行，但进入 Copilot CLI Windows 沙箱后出现“Illegal System DLL Relocation”，即使执行 `--version` 也会失败。该问题可能阻塞 protobuf、Go 等常见开发工作流，已有 **3 条评论**。

https://github.com/github/copilot-cli/issues/5718

### 7. 远程 MCP OAuth 凭据反复失效

**Issue #5651**  
受 OAuth 保护的远程 MCP 服务器频繁要求重新登录，持久化凭据无法读取，缓存的 refresh grant 也会丢失。用户报告每天可能需要重新认证多次，且多个 Entra ID 保护的服务器会同时受影响；目前已有 **3 条评论**，尚需人工进一步诊断。

https://github.com/github/copilot-cli/issues/5651

### 8. Windows 沙箱阻止已列入白名单的 TCP 连接

**Issue #5580**  
即使出站和本地网络已启用，且目标 hostname 与解析后的 IP 均加入允许列表，Windows 沙箱仍以 `AccessDenied` 和 Windows error `10013` 拒绝连接。这说明 allowlist 规则与底层网络策略之间可能存在不一致，已有 **3 条评论**。

https://github.com/github/copilot-cli/issues/5580

### 9. 希望能够单独取消排队的消息

**Issue #2378**  
当前无法取消已排队但尚未执行的消息，用户只能终止整个正在运行的操作。该需求获得了 **8 个点赞、2 条评论**，反映出交互控制、任务编排和 agent 工作流对细粒度取消能力的需求。

https://github.com/github/copilot-cli/issues/2378

### 10. macOS 同步 bash 命令退出后仍显示 running

**Issue #5720**  
macOS 上快速结束的同步 `bash` 命令经常不会及时返回，而是等待完整的 `initial_wait` 后仍报告“still running”，直到调用 `stop_bash`。这可能将原本几分钟的任务拖长到数小时，属于影响执行效率和自动化稳定性的重要问题。

https://github.com/github/copilot-cli/issues/5720

## 4. 重要 PR 进展

过去 24 小时内共有 **0 条** Pull Request 更新，因此没有可汇总的 PR 功能或修复进展。

## 5. 功能需求趋势

### 会话生命周期与可编程会话管理

新版本加入 `copilot sessions list --json`，表明会话能力正从纯交互式操作向脚本化和自动化管理发展。与此同时，stale lock、崩溃恢复、会话协议支持等 Issue 显示，用户对会话的可靠性、恢复能力和终端集成仍有较高期待。

相关链接：

- https://github.com/github/copilot-cli/releases/tag/v1.0.125-1
- https://github.com/github/copilot-cli/issues/4805
- https://github.com/github/copilot-cli/issues/3255
- https://github.com/github/copilot-cli/issues/5637

### Windows 沙箱与跨平台可靠性

Windows 沙箱是本期最集中的问题区域，涉及：

- `protoc.exe` DLL relocation 失败；
- 已允许的 TCP 连接仍被拒绝；
- `pwsh.exe` 启动超时；
- Windows 原生 Computer Use 无法取得 URL 和网页可访问性树。

这表明 Windows 沙箱的进程兼容、网络策略与系统集成仍是开发者采用过程中的主要障碍。

相关链接：

- https://github.com/github/copilot-cli/issues/5718
- https://github.com/github/copilot-cli/issues/5580
- https://github.com/github/copilot-cli/issues/5724
- https://github.com/github/copilot-cli/issues/5278

### 企业认证、凭据与更新机制

Entra 登录、GHE.com 更新、远程 MCP OAuth 和 WorkIQ 登录问题共同指向企业身份认证链路仍不够稳定。开发者关注的不只是能否登录，还包括凭据持久化、刷新令牌生命周期、跨应用一致性及企业更新通道的可靠性。

相关链接：

- https://github.com/github/copilot-cli/issues/5611
- https://github.com/github/copilot-cli/issues/5571
- https://github.com/github/copilot-cli/issues/5651
- https://github.com/github/copilot-cli/issues/5717

### ACP 与外部客户端集成

ACP 未暴露 Fusion 和 tier 配置的问题获得较高点赞，说明 Copilot CLI 的模型路由能力需要更完整地传递给非交互式和第三方客户端。未来集成重点可能包括模型能力发现、tier 配置、实时进度和一致的交互协议。

相关链接：

- https://github.com/github/copilot-cli/issues/5354
- https://github.com/github/copilot-cli/issues/5725

### 语音输入与多模态交互

v1.0.124 增加语音听写及语言配置，回应了免手操作、自由文本输入和多语言使用需求。配合 Fusion 实时进度需求，社区整体期待 CLI 在保持终端效率的同时，提供更接近桌面 agent 的交互体验。

相关链接：

- https://github.com/github/copilot-cli/releases/tag/v1.0.124
- https://github.com/github/copilot-cli/issues/5725

### 插件与扩展管理

插件自动更新不生效、扩展授权范围不足等问题，反映出插件生态正快速扩展，但权限粒度、生命周期、更新机制和企业可控性仍需完善。

相关链接：

- https://github.com/github/copilot-cli/issues/5721
- https://github.com/github/copilot-cli/issues/5635
- https://github.com/github/copilot-cli/issues/5155
- https://github.com/github/copilot-cli/issues/4999

## 6. 开发者关注点

1. **长时间运行任务不能“掉线”**  
   自动审批约一小时后失效、远程 MCP 反复认证、云端会话启动缓慢或无响应，都会直接破坏长时 agent 工作流。

2. **会话必须可恢复且可自动化管理**  
   崩溃后的 stale lock 是高频痛点；`copilot sessions list --json` 是积极进展，但会话恢复的可靠性仍需优先保障。

3. **Windows 沙箱的可预测性不足**  
   进程启动、DLL 加载、TCP 访问和 Computer Use 状态获取均出现问题。企业用户在决定是否扩大使用范围前，需要更稳定的 fail-closed 行为和更准确的诊断信息。

4. **企业认证需要端到端可靠**  
   登录、凭据刷新、远程 MCP OAuth 和更新器认证之间存在多类断点；修复不能只覆盖单一登录入口，还应统一检查 token 存储、刷新和错误恢复逻辑。

5. **模型与客户端能力需要一致暴露**  
   Fusion 在交互式 CLI 与 ACP 中的能力不一致，反映出模型路由、tier 配置和进度展示仍缺乏统一接口。

6. **插件权限与更新需要更细粒度控制**  
   开发者希望扩展授权能按目录或全局复用，同时期望插件市场按配置可靠更新，并确保企业 MCP policy 不会误伤合法仓库级服务器。

7. **终端执行状态应及时、准确**  
   macOS bash 同步命令退出后仍显示运行中，会造成不必要的等待和手动干预。工具执行器需要更准确地识别进程退出，并及时回收状态。

8. **可观测性和遥测不能静默丢数据**  
   有 Issue 指出遥测批次上传失败后不会重试，导致会话事件不完整。对于 CLI 来说，这类数据直接影响问题复现、故障诊断和团队使用分析。

相关链接：

- https://github.com/github/copilot-cli/issues/4764
- https://github.com/github/copilot-cli/issues/5716
- https://github.com/github/copilot-cli/issues/5719
- https://github.com/github/copilot-cli/issues/4504

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报

**日期：2026-12-10**  
**数据范围：GitHub `anomalyco/opencode` 过去 24 小时更新**

## 今日速览

OpenCode 今日发布 **v2.5.1**，重点优化桌面端多标签页性能，并发布基于 Rust 的原生终端客户端 **`opencode-native` 0.1.0-preview.5**，进一步推进原生客户端预览。  
社区重点集中在 **v2.5.1 升级后的 MCP/网络兼容性、上下文管理与工具输出可靠性**，同时交互式 PTY、Subagent 会话管理、本地模型推理深度和第三方 Provider 接入成为高频需求。

---

## 版本发布

### v2.5.1

本版本重点提升桌面端在多标签页场景下的响应速度，并优化模型选择器的跨客户端一致性。

主要更新：

- **桌面端标签栏性能优化**
  - 修复标签较多时，每个标签更新都触发整组标签重新计算的问题。
  - 多窗口、多标签场景下的响应性得到改善。
- **模型选择器行为统一**
  - 模型的 Agent 配置和选择体验与其他客户端更加一致。

---

### `cli-rs-v0.1.0-preview.5` / `opencode-native 0.1.0-preview.5`

新的 Rust 原生终端客户端预览版：

- 使用 Rust 重写终端客户端，交互形态和功能与现有 `opencode` TUI 接近。
- 复用同一 OpenCode Server，并随下载包一起提供。
- 当前主要在 **Linux x64** 上完成运行验证。
- macOS、Windows、Linux arm64 构建流程已经就绪，但使用成熟度仍需观察。

---

## 社区热点 Issues

### 1. MiniMax M3.1 Flash 未生成推理深度变体

[#54801](https://github.com/anomalyco/opencode/issues/54801) · **10 条评论**

`models.dev` 为 `MiniMax-M3.1-Flash-Preview` 声明了五档 reasoning effort，但 OpenCode 实际解析出的变体数量为零，导致 TUI 无法选择思考深度，用户只能手动配置完整的 `variants` 数组。  
这是模型目录元数据与客户端变体解析之间的兼容性缺陷，可能影响新模型接入和推理成本控制。该 Issue 已有明确复现，社区讨论热度最高。

### 2. 希望恢复 Subagent 会话侧边栏

[#57097](https://github.com/anomalyco/opencode/issues/57097) · **8 条评论 · 5 个点赞**

用户希望 TUI、桌面端和 Web 端重新提供持久化的子代理会话列表，可以直接查看和打开子会话。该能力曾在 V1 中存在，但在 V2 迁移过程中丢失。  
它关系到多代理工作流的可观察性和调试效率，Issue 获得了较高点赞，说明这是 V2 用户明显感知到的体验倒退。

### 3. Windows 更新后频繁出现 `ECONNRESET`

[#69607](https://github.com/anomalyco/opencode/issues/69607) · **7 条评论**

用户升级后开始频繁遇到 `ECONNRESET`，请求中断后需要手动恢复工作，属于高严重度网络问题。问题涉及 Windows、免费推理服务和 v2 客户端。  
虽然目前更像“复现模拟”状态，但直接影响长时间代理任务的连续执行，值得优先定位服务端、网络层和免费额度连接策略。

### 4. Linux 桌面端读取错误的上下文窗口大小

[#69524](https://github.com/anomalyco/opencode/issues/69524) · **4 条评论**

通过 `opencode --serve --lan` 连接 Ollama 时，桌面端始终按模型最大上下文计算，而不是使用 Ollama 服务端实际返回的限制；同一环境下 CLI 显示正确。  
这会导致压缩时机判断错误、请求提前失败或资源使用失真，问题明确指向桌面端与 CLI 的上下文元数据处理不一致。

### 5. Docker `latest` 标签仍停留在 v1

[#52326](https://github.com/anomalyco/opencode/issues/52326) · **3 条评论 · 5 个点赞**

Docker 的 `latest` 标签仍然指向 v1，用户测试 v2 必须手动指定版本标签。该问题直接影响升级和部署体验。  
Issue 获得较多点赞，说明镜像发布策略已经成为 v2 推广过程中的实际阻塞点。

### 6. 文档 URL 包含非法百分号时搜索失效

[#69364](https://github.com/anomalyco/opencode/issues/69364) · **3 条评论**

包含字面 `%` 的文档 URL fragment 会触发 `URIError: URI malformed`，导致页面虽然能够渲染，但搜索按钮不可用。  
这是一个可直接复现的前端兼容性问题，已有对应修复 PR 提交，对文档检索和链接分享都有实际影响。

### 7. Code Mode 在禁用 `webfetch` 后仍宣称支持 HTTP

[#69647](https://github.com/anomalyco/opencode/issues/69647) · **3 条评论**

即使权限策略明确拒绝 `webfetch`，Code Mode 的 `execute` 工具描述仍向模型宣称可以执行 HTTP 请求。这会导致模型尝试调用实际不可用的能力。  
该问题不仅是文案不准确，也可能造成无效调用、额外延迟或权限边界混乱，核心工具描述应与运行时策略动态保持一致。

### 8. v2.5.1 破坏 Windows `.bat` 类型 MCP 服务参数

[#69658](https://github.com/anomalyco/opencode/issues/69658) · **2 条评论**

用户升级至 2.5.1 后，本地 MCP 服务启动失败并报告参数数量错误；相同配置在 2.5.0 后台服务中工作正常。问题与 Windows 批处理文件中嵌入的引号解析有关。  
这是典型的版本回归，可能阻断本地 MCP 生态使用，应优先验证命令行参数序列化逻辑。

### 9. 自动压缩在上下文接近阈值时可能卡死会话

[#69634](https://github.com/anomalyco/opencode/issues/69634) · **2 条评论**

当输入限制接近压缩缓冲区时，自动压缩可能返回 `Nothing to compact yet`，并硬中止当前轮次，使会话陷入循环。小上下文本地模型更容易触发。  
该问题不仅影响小模型，也意味着压缩策略需要更可靠的降级路径，例如跳过压缩、缩短工具输出或安全终止当前请求。

### 10. 为 `grep` 和 `glob` 暴露 ripgrep 底层错误

[#69648](https://github.com/anomalyco/opencode/issues/69648) · **2 条评论**

当 ripgrep 因非标准错误失败时，OpenCode 仅显示 `ripgrep execution failed`，真实原因只保存在 `cause` 字段中。模型和用户无法直接判断究竟是权限、路径、二进制文件还是环境配置问题。  
改善错误信息可以显著降低代理无效重试的概率，对自动化开发尤其重要。

---

## 重要 PR 进展

### 1. 新增 Kong AI Gateway Provider

[#69097](https://github.com/anomalyco/opencode/pull/69097)

为以 OpenAI 格式运行的 Kong AI Gateway AI Proxy / AI Proxy Advanced 路由增加原生 Provider 支持，并接入 `/connect`。  
这将扩大企业网关场景下的模型接入范围，对需要统一鉴权、路由和观测的团队尤其重要。

### 2. 修复 TUI Page Up / Page Down 翻页距离

[#69419](https://github.com/anomalyco/opencode/pull/69419)

将 Page Up / Page Down 的行为修正为完整翻页，并同步调整半页命令，使其与快捷键标题和说明一致。  
这是直接影响日常使用体验的 TUI 细节修复，也避免用户因错误理解快捷键而反复导航。

### 3. 限制近期上下文中的失败工具输出

[#69674](https://github.com/anomalyco/opencode/pull/69674)

压缩后，成功工具输出会限制在约 1,250 字符，但失败工具输出此前可能完整保留，长错误信息仍会占用大量上下文。本 PR 对失败输出应用类似限制。  
这有助于减少长诊断信息挤占模型上下文，尤其适用于高频调用工具和反复失败的代理任务。

### 4. 修复错误文档 fragment 导致搜索不可用

[#69673](https://github.com/anomalyco/opencode/pull/69673)

对非法百分号编码的 URL fragment 进行容错，避免 `decodeURIComponent` 抛出 `URIError` 并中断搜索初始化。  
该 PR 直接对应热点 Issue #69364，可快速恢复文档页面的可用性。

### 5. 截断超长工具错误消息

[#69534](https://github.com/anomalyco/opencode/pull/69534) · **已关闭**

将工具输出限制应用到失败的本地调用，模型获得错误摘要和完整诊断文件路径，而不是一次性接收全部错误文本。  
这与上下文压缩和工具输出治理形成完整链路，可降低 token 消耗并提高错误处理效率。

### 6. Rust CLI 空闲时结束 JS Host

[#69668](https://github.com/anomalyco/opencode/pull/69668)

TypeScript 插件启动 Bun 后，即使插件被禁用、失败或移除，JS Host 仍会持续运行到客户端退出。本 PR 调整生命周期，使空闲的 JS Host 能够结束。  
它将改善 `opencode-native` 的资源占用、插件卸载行为和长期运行稳定性。

### 7. 修复服务端命令列表未等待插件加载

[#69670](https://github.com/anomalyco/opencode/pull/69670)

`GET /api/command` 过去会立即读取 Location 的命令注册表，新建 Location 的首次请求可能拿不到插件贡献的命令。本 PR 改为等待插件完成初始化。  
该修复对插件命令发现、自动化集成和首次打开工作区后的可靠性有直接影响。

### 8. 修复 ACP 子代理权限请求丢失

[#69659](https://github.com/anomalyco/opencode/pull/69659)

当 ACP 错过 `session.created` 事件时，V2 可能丢弃子会话的权限请求。修复后会检查已存储的父会话链，并继续转发权限请求。  
这能避免子代理任务因权限请求消失而异常终止，对 ACP 客户端和多代理流程尤其重要。

### 9. 重连后重试 Session Activity 恢复

[#69621](https://github.com/anomalyco/opencode/pull/69621)

客户端重连后只读取一次 `session/active`；若服务仍在启动，该请求会返回 503，且不会重试。本 PR 为恢复过程增加重试。  
该修复可解决服务重启、网络抖动后客户端状态空白或恢复不完整的问题。

### 10. 修复 TUI WebSocket 编辑器选择行号基准

[#69655](https://github.com/anomalyco/opencode/pull/69655)

Claude Code 兼容的 IDE WebSocket Bridge 按 VS Code 习惯发送从 0 开始的行号，而 TUI 将其按另一种基准处理，可能造成选择位置偏移。  
本 PR 统一为 1-based 行号，提升 IDE 桥接场景下文本操作的准确性。

---

## 功能需求趋势

### 1. 原生客户端与终端交互能力

- Rust 原生客户端进入公开预览，Issue 中持续出现 PTY、REPL、调试器和交互式终端会话需求。
- 社区希望 `shell` 之外提供可多轮交互的 PTY 工具，以支持 Python/Node REPL、`gdb`、`lldb`、`pdb`、`psql` 和 `redis-cli`。

### 2. 多代理与任务编排

- Subagent 会话需要重新进入侧边栏，以提升多代理运行过程的可观察性。
- 社区持续关注 Code Mode 暴露 Subagent 工具，以及“持续循环直到任务完成”的自动化模式。
- `/plan` 等命令被期望支持所有主代理，而不仅是内置 Plan Agent。

### 3. 新模型与 Provider 接入

- MiniMax 等新模型的推理深度、上下文限制等元数据需要更可靠的自动同步。
- Kong AI Gateway、Portkey 等企业网关 Provider 持续进入贡献范围。
- 社区还关注 SWE-2.1 等新模型，以及 Anthropic CLI 原生认证方式。

### 4. 本地模型与上下文管理

- Ollama 等本地服务在桌面端和 CLI 中的上下文窗口显示不一致。
- 小上下文本地模型更容易触发自动压缩失败和会话卡死。
- 工具错误、失败输出和近期上下文需要统一限制，避免长诊断信息挤占上下文。

### 5. IDE 与桌面端体验

- WebSocket 编辑器选区存在行号基准不一致问题。
- 桌面端多标签页性能得到改善，但本地模型上下文、Windows 网络稳定性和链接打开方式仍受到关注。
- 会话总览、对话导航轨、悬停预览等需求集中指向长会话管理。

### 6. 权限、安全与可诊断性

- Code Mode 工具描述必须与 `webfetch` 等权限策略一致。
- Subagent 权限请求不能因事件时序问题而丢失。
- ripgrep、patch、grep 等失败应提供底层原因、文件上下文和可操作提示，而不是只返回模糊错误。

### 7. 配置、扩展与部署

- Docker `latest` 标签需要跟进 v2。
- 用户希望支持从子目录发现 MCP Server 和 Skills，并加载外部 Git 仓库中的 `AGENTS.md`。
- 原生 Anthropic CLI 认证、仅显示免费模型以及按 Agent 开关内置指令块，也受到开发者关注。

---

## 开发者关注点

1. **升级回归是当前最直接的痛点**  
   v2.5.1 在 Windows MCP 参数解析、免费服务连接和桌面端上下文处理方面都出现了用户报告，需要优先做跨平台回归验证。

2. **长任务必须具备可恢复性**  
   `ECONNRESET`、自动压缩失败、ACP 权限请求丢失和重连后状态恢复失败，都会让自动化代理任务中断。开发者期望系统能重试、降级并保留诊断上下文。

3. **工具输出既不能无限占上下文，也不能丢失关键错误**  
   社区同时要求截断超长输出、保留完整日志路径，并暴露底层失败原因。理想方案是“模型看到摘要，用户可访问完整诊断”。

4. **工具描述必须忠实反映权限配置**  
   在 `webfetch` 被拒绝时仍宣称支持 HTTP，会诱导模型调用不可用能力。权限、工具 schema 和提示词需要由同一策略源驱动。

5. **多代理工作流需要更强的可见性**  
   Subagent 会话树、权限流转、运行状态和任务循环，是用户将 OpenCode 用于复杂开发任务时最关心的问题。

6. **本地模型兼容仍是短板**  
   上下文大小识别、推理深度变体和压缩策略在不同前端、Provider、本地推理后端之间表现不一致，严重影响本地模型的实际可用性。

7. **插件生命周期和命令发现需要确定性**  
   插件尚未加载时命令列表为空、插件移除后 JS Host 仍驻留，说明插件系统还需要更清晰的生命周期和初始化时序。

8. **可诊断性直接影响代理成功率**  
   `ripgrep execution failed`、`Failed to find expected lines` 等模糊错误会让模型盲目重试。补充文件上下文、权限原因和差异片段，是比单纯增加日志更有效的改进。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-12-10

## 今日速览

过去 24 小时的重点集中在 **ACP 客户端能力补齐** 与 **自主运行安全治理**：`ask_user` 决策、`/poke` 持续执行循环、声明式 Agentic Modes、Swarm 预算上限及 Git Worktree 隔离成为讨论主线。  
同时，Linux ARM64 兼容性、API Bridge 后台自更新导致的管道重启，以及 MiniMax 新模型目录缺失，分别对应部署可靠性与模型支持问题；过去 24 小时共发布 **2 个 Selfdev 快照**。

---

## 版本发布

### Selfdev 快照

- **[selfdev-90fbb4625560](https://github.com/1jehuang/jcode/releases/tag/selfdev-90fbb4625560)**  
  Serverless 模式改为通过 **SSE 流式返回回合响应**，不再依赖轮询，可降低实时文本输出的延迟。

- **[selfdev-ef104188bd9b](https://github.com/1jehuang/jcode/releases/tag/selfdev-ef104188bd9b)**  
  引入经过 smoke test 的 Selfdev 快照发布流程，可在不经过完整 CI 门禁的情况下发布构建版本，提升修复验证和迭代速度。

---

## 社区热点 Issues

> 原始数据共 8 条 Issue，以下按影响范围、技术价值和社区反馈完整列出。

### 1. ACP 无法接收 `ask_user` 交互决策

- **Issue：#2679 — forward `ask_user` decisions to ACP clients as `elicitation/create`**
- **链接：https://github.com/1jehuang/jcode/issues/2679**
- **重要性：** 当前 `ask_user` 工具虽然可在 TUI 中选择，但 ACP 会话（如 Zed）收不到对应的 `elicitation/create` 请求，导致协议侧无法看到用户决策，直接影响 ACP 编辑器中的交互式 Agent 体验。
- **社区反应：** 当日新建、暂无评论和点赞，仍处于早期需求确认阶段。

### 2. ACP 无法控制 `/poke` 持续执行循环

- **Issue：#2675 — expose the `/poke` continuation loop as an ACP slash command**
- **链接：https://github.com/1jehuang/jcode/issues/2675**
- **重要性：** ACP 客户端未获知 `/poke` 命令，输入时会被当作普通文本发给模型；而 daemon 端的续跑循环仍可能继续执行，形成“命令不可见但后台仍运行”的状态不一致。
- **社区反应：** 当日新建、暂无评论和点赞；已有对应 PR 跟进。

### 3. 外部编排器缺少原子化模型切换 API

- **Issue：#2674 — atomic, conditional `setRouteIfIdle` API**
- **链接：https://github.com/1jehuang/jcode/issues/2674**
- **重要性：** 外部编排器需要在不中断当前回合、不重放 Prompt、不创建新会话的前提下切换至获批模型或账号；审批还可能在等待期间失效，因此需要“仅空闲时执行”的原子条件接口。
- **社区反应：** 暂无评论和点赞，但属于外部 Agent 编排生态的重要基础能力。

### 4. Swarm 缺少 Token、费用上限和 Worktree 隔离

- **Issue：#2669 — hard session/swarm budget caps and git-worktree isolation helpers**
- **链接：https://github.com/1jehuang/jcode/issues/2669**
- **重要性：** 长时自主运行和并行 Swarm 目前主要依赖人工取消或服务商配额熔断，缺少硬性 `--max-tokens`、`--max-cost-usd` 控制；并行 Worker 共用仓库也容易产生代码互相覆盖。
- **社区反应：** 暂无评论和点赞，但对应完整实现 PR 已进入评审，功能方向较明确。

### 5. 声明式 Agentic Modes

- **Issue：#2668 — declarative agentic modes with coding, research, and daily presets**
- **链接：https://github.com/1jehuang/jcode/issues/2668**
- **重要性：** 计划通过 `[modes.<name>]` 和 `--mode <name>` 定义工具权限、Prompt 叠加及路由策略，并提供 coding、research、daily 预设，使 jcode 能从纯编码工具扩展到研究、数据分析和日常事务场景。
- **社区反应：** 暂无评论和点赞；已有对应 Draft PR 收集模式定义、默认配置及 TUI/daemon UX 方面的反馈。

### 6. API Bridge 后台自更新可能在管道中触发 exec 重启

- **Issue：#2667 — `jcode api-bridge` runs background auto-update checks and can exec-restart mid-pipe**
- **链接：https://github.com/1jehuang/jcode/issues/2667**
- **重要性：** `ApiBridge` 未被纳入后台更新检查的排除名单，客户端通过 stdio 或 Unix socket 接入时可能遭遇进程替换，影响请求生命周期和管道稳定性。
- **社区反应：** 暂无评论和点赞；修复 PR 已提交，属于明确且影响生产集成的缺陷。

### 7. Linux ARM64 二进制依赖 glibc 2.39

- **Issue：#1923 — Linux aarch64 release binary requires glibc 2.39**
- **链接：https://github.com/1jehuang/jcode/issues/1923**
- **重要性：** ARM64 发布包在 Ubuntu 24.04 ARM runner 上原生构建，链接了 glibc 2.39，导致旧版发行版和 Termux 因 `GLIBC_2.39 not found` 无法启动，缩小 Linux ARM64 的可安装范围。
- **社区反应：** 已有 1 条评论，但暂无点赞；问题自 2026-10-21 起持续更新，说明跨发行版兼容诉求具有长期影响。

### 8. 项目级模型选择器配置

- **Issue：#1098 — project-scoped `.jcode.toml` to scope the model picker per project**
- **链接：https://github.com/1jehuang/jcode/issues/1098**
- **重要性：** 当前 Provider 白名单仅能全局配置，无法为不同项目绑定不同模型 Provider；项目级 `.jcode.toml` 可让团队项目使用指定 OpenRouter 或其他 Provider，同时保留个人全局偏好。
- **社区反应：** 已有 3 条评论、暂无点赞，是本期讨论反馈最多的 Issue；需求仍在等待决策。

---

## 重要 PR 进展

### 1. MiniMax M4/M3 加入离线模型目录

- **PR：#2680 — Add MiniMax M4 and M3 models to the offline catalog**
- **链接：https://github.com/1jehuang/jcode/pull/2680**
- **进展：** 补充 MiniMax M4、M3 的离线目录，避免 API Key 保存后、目录刷新前只能看到 M2 系列模型；同时调整 M4 在接口未返回窗口元数据时的默认上下文长度处理。
- **关注点：** 直接改善 MiniMax 用户首次选择模型时的可见性与配置一致性。

### 2. ACP 暴露 `/poke` 持续执行命令

- **PR：#2676 — expose `/poke` continuation loop as an ACP slash command**
- **链接：https://github.com/1jehuang/jcode/pull/2676**
- **进展：** 将 daemon 现有的 `/poke` 循环接入 ACP 命令清单，使 Zed 等客户端能够执行、开启或关闭该机制，并避免命令被当作普通文本发送给模型。
- **关联：** 关闭 Issue [#2675](https://github.com/1jehuang/jcode/issues/2675)。

### 3. `ask_user` 增加 TUI 内联选择器

- **PR：#2650 — `ask_user` tool with inline TUI chooser and selected-option display**
- **链接：https://github.com/1jehuang/jcode/pull/2650**
- **进展：** 允许 Agent 在回合中请求结构化选择，提供数字快捷键、自由文本回退和超时自动选择，并回传用户实际选择的标签与值。
- **关注点：** 提升 Agent 在模糊需求下的可控性；ACP 协议侧仍需配合 [#2679](https://github.com/1jehuang/jcode/issues/2679)。

### 4. 集中修复主分支 CI

- **PR：#2588 — restore master CI**
- **链接：https://github.com/1jehuang/jcode/pull/2588**
- **进展：** 集中处理 Clippy `-D warnings`、Linux 条件测试导入、未使用依赖、测试预算以及 serverless 测试契约等问题，并整合多个并行修复分支。
- **关注点：** 属于基础工程治理，直接提升合并效率和发布可靠性。

### 5. ACP 交互与状态能力补全

- **PR：#2590 — plain-text notices, subagent status, previous sessions, session filter**
- **链接：https://github.com/1jehuang/jcode/pull/2590**
- **进展：** ACP 通知改为纯文本并保留会话上下文；转发子 Agent 状态；`session/new` 响应增加来源标记；会话列表支持筛选。
- **关注点：** 集中改善 ACP 客户端中的状态可见性、历史会话管理和多 Agent 可观测性。

### 6. Swarm 预算上限与 Worktree 隔离

- **PR：#2672 — session/swarm budget caps and git-worktree isolation helpers**
- **链接：https://github.com/1jehuang/jcode/pull/2672**
- **进展：** 新增 `BudgetCap`、`BudgetStatus` 等预算机制，以及会话级、Swarm 级的 Token 和美元费用上限；同时提供 Git Worktree 隔离辅助能力，支持并行 Worker 安全运行。
- **关联：** 关闭 Issue [#2669](https://github.com/1jehuang/jcode/issues/2669)。

### 7. 声明式 Agentic Modes 实现

- **PR：#2671 — add declarative agentic modes**
- **链接：https://github.com/1jehuang/jcode/pull/2671**
- **进展：** 引入 `[modes.<name>]`、`--mode <name>` 和聊天内 `/mode <name>`，并提供 coding、research、daily 预设；当前仍以 Draft 形式征集模式 schema 和 UX 反馈。
- **关联：** 关闭 Issue [#2668](https://github.com/1jehuang/jcode/issues/2668)。

### 8. API Bridge 跳过后台自动更新

- **PR：#2670 — skip background auto-update checks for `api-bridge`**
- **链接：https://github.com/1jehuang/jcode/pull/2670**
- **进展：** 将 `Command::ApiBridge` 纳入后台更新排除列表，避免 stdio 或 Unix socket Bridge 在运行期间执行更新并重启进程。
- **关联：** 关闭 Issue [#2667](https://github.com/1jehuang/jcode/issues/2667)。

### 9. Windows 终端输入异常反斜杠修复

- **PR：#2673 — fix the mystery backslashes in Windows terminal input**
- **链接：https://github.com/1jehuang/jcode/pull/2673**
- **进展：** 定位到终端 OSC 11 背景色查询响应中的 ESC 字节被 Windows 原生输入读取器错误保留，进而产生非用户输入的反斜杠；PR 调整了字节过滤逻辑。
- **关注点：** 改善 Windows/Herdr 环境中的输入可靠性。

### 10. 自动加载匹配 Skill

- **PR：#2678 — Auto-load matching skills instead of waiting for `/skillname`**
- **链接：https://github.com/1jehuang/jcode/pull/2678**
- **进展：** 在多个相关上下文中明确告知模型可自行加载匹配 Skill，不再要求用户每次手动输入 `/skillname`。
- **关注点：** 提升 Skill 的主动发现和使用效率；该 PR 已在当日关闭。

> **补充：** [PR #2677「保持同步」](https://github.com/1jehuang/jcode/pull/2677) 也在当日更新，主要用于与上游 jcode 保持同步。

---

## 功能需求趋势

### 1. ACP/IDE 集成继续深化

社区希望 jcode 在 Zed 等 ACP 客户端中具备与原生 TUI 对等的能力，重点包括：

- `ask_user` 决策通过 `elicitation/create` 传递；
- `/poke` 等 daemon 命令可被发现和操控；
- 子 Agent 状态、通知和历史会话完整可见；
- 会话过滤、来源标记等长期交互能力。

相关链接：

- [Issue #2679](https://github.com/1jehuang/jcode/issues/2679)
- [Issue #2675](https://github.com/1jehuang/jcode/issues/2675)
- [PR #2676](https://github.com/1jehuang/jcode/pull/2676)
- [PR #2650](https://github.com/1jehuang/jcode/pull/2650)
- [PR #2590](https://github.com/1jehuang/jcode/pull/2590)

### 2. 自主运行的“硬边界”成为核心诉求

Swarm 和长时会话不再只依赖人工停止，开发者明确提出：

- Token 数上限；
- 美元费用上限；
- 会话和 Swarm 独立预算；
- 越界前预警；
- Git Worktree 隔离并行代码修改。

相关链接：

- [Issue #2669](https://github.com/1jehuang/jcode/issues/2669)
- [PR #2672](https://github.com/1jehuang/jcode/pull/2672)

### 3. 从编码工具扩展为通用 Agent 工作台

声明式 Modes、research/daily 预设和自动 Skill 加载，表明社区希望 jcode 能按场景切换：

- 工具权限；
- Prompt 与 Skill；
- 模型路由；
- 交互模式；
- 预算和会话策略。

相关链接：

- [Issue #2668](https://github.com/1jehuang/jcode/issues/2668)
- [PR #2671](https://github.com/1jehuang/jcode/pull/2671)
- [PR #2678](https://github.com/1jehuang/jcode/pull/2678)

### 4. 模型目录与项目级模型治理

一边是 MiniMax M4/M3 等新模型的快速纳入，另一边是项目级 Provider/模型选择器需求。社区关注的不只是“模型是否可调用”，还包括：

- 模型能否及时出现在目录中；
- 上下文窗口元数据是否准确；
- 是否能按项目固定 Provider；
- 多 Provider 项目切换是否可靠。

相关链接：

- [PR #2680](https://github.com/1jehuang/jcode/pull/2680)
- [Issue #1098](https://github.com/1jehuang/jcode/issues/1098)

### 5. 外部编排器需要稳定、可控的会话 API

外部系统要求在不打断当前回合的前提下进行条件式模型切换，并需要避免 Prompt 重放、重复会话和审批过期问题。这表明 jcode 正进一步暴露适合作为后端 Agent Runtime 的原子化控制接口。

相关链接：[Issue #2674](https://github.com/1jehuang/jcode/issues/2674)

### 6. 跨平台安装与集成稳定性

Linux ARM64 的 glibc 兼容、Windows 终端输入污染、API Bridge 管道中途重启，分别影响安装成功率、输入正确性和进程稳定性，均属于 Agent 长时间运行时的基础工程问题。

相关链接：

- [Issue #1923](https://github.com/1jehuang/jcode/issues/1923)
- [PR #2673](https://github.com/1jehuang/jcode/pull/2673)
- [Issue #2667](https://github.com/1jehuang/jcode/issues/2667)
- [PR #2670](https://github.com/1jehuang/jcode/pull/2670)

---

## 开发者关注点

1. **ACP 协议能力必须与 TUI 对齐**  
   仅在 daemon 或 TUI 内可用还不够；命令、交互选择、子 Agent 状态都应通过标准 ACP 接口暴露，避免不同客户端行为分裂。

2. **自主 Agent 必须具备可计算的资源和费用上限**  
   开发者希望明确知道“最多消耗多少 Token、花多少钱、何时停止”，而不是依赖人工取消或供应商配额触发。

3. **并行代码执行需要隔离机制**  
   Swarm Worker 共用同一 Git 工作区容易互相污染，Git Worktree 隔离已成为明确诉求。

4. **模型接入需要兼顾目录时效和元数据准确性**  
   新模型上线后应立即可见，且上下文窗口、默认回退值等元数据不能因接口缺失而错误沿用旧型号配置。

5. **后台更新行为不能破坏长连接客户端**  
   API Bridge、ACP、Server 等集成形态不应在运行中因自更新检查而 exec 重启；该类进程生命周期需要更严格的稳定性保障。

6. **Linux ARM64 的实际部署环境比单一 CI Runner 更有代表性**  
   在 Ubuntu 24.04 上原生构建的二进制无法覆盖旧发行版和 Termux，发布流程应更重视最低 glibc 基线或静态链接方案。

7. **项目级配置和多工作流切换逐渐成为刚需**  
   单一全局 Provider 配置难以适应多项目环境；命名 Modes 则为编码、研究和日常任务提供了可复用的策略入口。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# pi 社区动态日报｜2026-12-10

## 今日速览

- **v1.9.0 发布**：新增 Google AI Ultra 计划登录，支持 Gemini 4 Hydrogen、Neon、Carbon 与 Gemini 3.5 Flash-Lite，同时带来模型元数据、OAuth 刷新、缓存命中率和图像消息等修复。
- 社区焦点集中在 **长会话性能与上下文压缩**：TUI 流式渲染占用单核、压缩失败后无限重试，以及基于字符数估算 token 导致的超大上下文故障最受关注。
- 工程侧正推进 **跨平台目录统一、durable 存储、流式增量处理与扩展 API 增强**，同时安全修复也在加速合入。

---

## 版本发布

### [v1.9.0](https://github.com/earendil-works/pi/releases/tag/v1.9.0)

**主要更新：**

- 新增 **Google AI Ultra 计划登录**：通过 `/login google-ai-ultra`，可在月度额度内使用 Gemini 4 Hydrogen、Neon、Carbon 和 Gemini 3.5 Flash-Lite。
- **GitHub Copilot 模型刷新修复**：账号新获得或管理员新启用的模型，不再因 `pi update --models` 后仍被隐藏。
- **OAuth 刷新加固**：GitHub Copilot token 刷新成功后，即使 `/models` 请求失败，也不会丢弃刚取得的新 token。
- **OpenAI 错误处理增强**：加入对“temporary overload”错误的自动重试。
- **Google 交互 API 修复**：支持纯图片消息；调整提示缓存处理，缓解 Google AI Ultra 单账号场景下缓存命中率偏低的问题。
- **TUI 与输出性能优化**：
  - 流式 Markdown 改为增量解析，避免每个数据块重新解析全文。
  - Bash 输出展示改用滚动窗口，避免大输出下的二次方增长。
  - 标点正则提升到模块级缓存。
  - 快速宽度计算增加 box drawing 与 block elements 支持。
- **会话与可观测性改进**：
  - 导出 session 时，header usage 统计纳入 cache warming、tool result、compaction 和 branch summary。
  - 系统提示中加入当前模型名称及 ID、provider 信息。
- **安全更新**：`ws` 升级至 `8.23.1`，修复 CVE-2026-140009 所涉自动 pong 导致的内存耗尽风险。

---

## 社区热点 Issues

### 1. [TUI 流式输出时占满单个 CPU 核心](https://github.com/earendil-works/pi/issues/6665)
- **问题**：长会话流式输出期间，TUI 持续占用约 100% 单核；`pi -ne` 也能复现。
- **原因**：热点位于 `Markdown.render → wrap → Intl.Segmenter`，Markdown 全文重复重建、字素分割结果未缓存。
- **社区反应**：16 条评论、7 个赞，是本轮最活跃的性能问题之一。
- **进展**：相关增量 Markdown PR 已提交并关闭；字素分割缓存仍需继续处理。

### 2. [扩展处理 `turn_end` 后，cache warming 的 idle 调度静默停止](https://github.com/earendil-works/pi/issues/10956)
- **问题**：`cacheWarming: "idle"` 下，507 次决策均为 `continuationProbability: 1`，预期的 0.15 分支从未触发；会话状态显示上下文已变化。
- **影响**：缓存预热和供应商计费策略可能长期失效。
- **社区反应**：22 条评论、9 个赞，为本批最热 Issue。
- **关注点**：扩展事件顺序与空闲状态判定需要更明确的生命周期契约。

### 3. [扩展注册 provider 后，新会话偶尔忽略默认 provider/model](https://github.com/earendil-works/pi/issues/8810)
- **问题**：provider 由 `pi.registerProvider(name, config)` 注册时，新会话会间歇性忽略 `settings.json` 中的 `defaultProvider` 和 `defaultModel`，转而使用另一个 provider 的默认模型。
- **影响**：可能造成模型选择不可预测、费用与行为配置偏差。
- **社区反应**：14 条评论、9 个赞。
- **关注点**：扩展 provider 注册、配置加载和首次会话初始化之间存在竞态或顺序问题。

### 4. [durable 缺少永久删除会话的能力](https://github.com/earendil-works/pi/issues/11026)
- **需求**：为 `pi-durable` 增加 `harness.deleteConversation(id, ctx)`，删除会话条目、文档、inbox 项及 scheduler 状态。
- **安全要求**：运行期间应拒绝或先中止任务，避免删除活动会话。
- **社区反应**：12 条评论、9 个赞。
- **意义**：这是 durable 生命周期管理、隐私治理和可恢复性体系中的关键缺口。

### 5. [llama.cpp provider 忽略分级 reasoning effort，并在卸载后丢失 thinking](https://github.com/earendil-works/pi/issues/10702)
- **问题**：分级 reasoning effort 没有传递给模型；模型卸载后重新加载时，thinking 能力丢失。
- **影响**：本地模型开发者无法稳定使用不同推理强度，行为随加载状态变化。
- **社区反应**：7 条评论、4 个赞。
- **进展**：已有前序修复覆盖模板包含 `enable_thinking` 的已加载模型，本 Issue 继续补齐分级控制和卸载场景。

### 6. [自动压缩失败后恢复任务并无限重试](https://github.com/earendil-works/pi/issues/12483)
- **问题**：自动压缩达到模型 128k 输出上限后失败；系统恢复工作并立即再次触发压缩，形成无限循环。
- **影响**：高优先级 P0，用户只能手动停止。
- **社区反应**：5 条评论、1 个赞。
- **关注点**：压缩失败需要熔断、错误状态持久化及明确的人工恢复路径。

### 7. [字符型 token 估算偏低导致压缩永久失败](https://github.com/earendil-works/pi/issues/12572)
- **场景**：`contextWindow` 为 100 万、`maxTokens` 为 38.4 万，并使用大型 CJK transcript。
- **问题**：约 98.4 万上下文时触发压缩，但摘要请求超过模型最大上下文，无法恢复。
- **社区反应**：4 条评论。
- **关注点**：长上下文模型需要更可靠的 token 估算，并为不可恢复的压缩失败提供降级机制。

### 8. [自定义消息可在输入处理与鉴权期间并发触发运行](https://github.com/earendil-works/pi/issues/10924)
- **问题**：带 `triggerTurn: true` 的自定义消息可在用户提交 prompt 尚未完成准备时启动另一轮运行。
- **原因**：异步 `input` handler 与 `checkAuth` 阶段尚未被标记为 busy。
- **影响**：可能造成并发运行、会话状态错误和鉴权竞态。
- **社区反应**：4 条评论。
- **关注点**：扩展自定义消息需要统一的运行占用与取消语义。

### 9. [pi-env 在 hello 前触发静默 watchdog，30 秒以上启动必失败](https://github.com/earendil-works/pi/issues/12648)
- **问题**：连接建立时即启动 30 秒静默计时，但 daemon 启动允许 60 秒；慢启动 daemon 会在 hello 前被误判超时。
- **影响**：慢速或高负载环境下 pi-env 无法稳定启动。
- **社区反应**：3 条评论。
- **关注点**：会话握手阶段应与真正的模型响应静默阶段分离计时。

### 10. [GitHub Copilot OAuth 刷新成功后，因 `/models` 失败丢弃新 token](https://github.com/earendil-works/pi/issues/12960)
- **问题**：token exchange 已成功，但随后账号 `/models` 请求失败，Pi 将整个刷新判定为失败并丢弃新 token。
- **影响**：长时间运行的 Copilot 会话出现 `OAuth refresh failed`，且问题可在无扩展模式下复现。
- **社区反应**：2 条评论，问题已关闭。
- **修复方向**：将 token 保存与模型目录刷新解耦；已在 v1.9.0 相关更新中体现。

---

## 重要 PR 进展

### 1. [统一 Pi 各平台文件目录布局](https://github.com/earendil-works/pi/pull/12971)
- 统一 CLI、pi-env 与 Mac App 的配置、状态和数据文件位置。
- 以 `packages/env/docs/paths.md` 为布局声明源，并提供 `platform-paths.json` fixture 供 p4、pi-env 等组件校验。
- **状态**：开放，作为 #12895 的替代方案。

### 2. [GitHub Copilot 新启用模型刷新后仍不可见](https://github.com/earendil-works/pi/pull/12325)
- 修复 `filterModels` 依赖过期 `availableModelIds` 的问题。
- 账号获得的新模型或管理员启用的模型，在 token 刷新和模型刷新后可正确显示。
- **状态**：开发中，已纳入 v1.9.0 发布内容。

### 3. [在系统提示中注明模型名称](https://github.com/earendil-works/pi/pull/12969)
- 系统提示新增 `<model>` 区块，包含模型名称、ID 与 provider。
- 同样适用于自定义系统提示。
- **价值**：便于模型识别当前运行环境，也便于提示词和行为分析。
- **状态**：已关闭并合入。

### 4. [Google AI Ultra 计划支持](https://github.com/earendil-works/pi/pull/12614)
- 实现 Google AI Ultra 登录与模型额度接入。
- 覆盖 Gemini 4 Hydrogen、Neon、Carbon、Gemini 3.5 Flash-Lite。
- **状态**：已关闭，构成本次 v1.9.0 的核心发布项。

### 5. [Bash 输出改用滚动窗口重建](https://github.com/earendil-works/pi/pull/12967)
- 修复每个 stdout chunk 都拼接并截断完整输出的二次方成本。
- 100 KB 输出约从 14.4ms 降至 13.0ms；500 KB 从 312.8ms 降至 172ms。
- **状态**：已关闭并合入。

### 6. [流式 Markdown 增量解析](https://github.com/earendil-works/pi/pull/12959)
- 不再在每个 streaming frame 对完整消息重新执行 Markdown lex。
- 针对 #6665 的主要“重复解析”热点进行优化；`Intl.Segmenter` 未缓存问题仍待解决。
- **状态**：已关闭并合入。

### 7. [为 coding agent 增加可恢复的手动重试](https://github.com/earendil-works/pi/pull/12962)
- 为中断或失败的 coding-agent 回合提供人工恢复入口。
- **价值**：降低 provider 短暂故障、OAuth 刷新失败等情况下的人工恢复成本。
- **状态**：已关闭并合入。

### 8. [升级 `ws` 至 8.23.1](https://github.com/earendil-works/pi/pull/12961)
- 修复 GHSA-37g9-w4hg-h9qr / CVE-2026-140009：未限制自动 pong 响应可造成内存耗尽 DoS。
- 同步调整 workspace 中的直接与传递依赖版本。
- **状态**：已关闭并合入，属于本版本重要安全更新。

### 9. [durable 增加无消息体保留的上下文迭代器](https://github.com/earendil-works/pi/pull/12961)
- 对应需求 [#12616](https://github.com/earendil-works/pi/issues/12616)：新增可选异步迭代接口，按序输出已提交模型上下文，不保留全部消息体。
- 原有 `context()` 保持兼容，满足完整视图需求。
- **意义**：降低 durable 存储的峰值内存占用，适合大规模会话处理。
- **状态**：Issue 仍开放，PR 列表中未提供对应独立编号。

### 10. [修复扩展 reload 失败后遗留 stale runner](https://github.com/earendil-works/pi/pull/12966)
- 对应需求 [#12966](https://github.com/earendil-works/pi/issues/12966)：旧 runner 在新 runtime 构建成功前被 invalidate，reload 失败会使后续事件持续报 `extension ctx is stale`。
- **修复方向**：采用事务式替换，只有新 runtime 完整就绪后再切换并废弃旧 runner。
- **状态**：对应 Issue 已关闭。

---

## 功能需求趋势

### 1. 上下文管理成为首要方向
- 自动压缩失败熔断、可靠 token 估算、超大上下文降级、持久化压缩指令、文件型上下文和自动裁剪持续受到关注。
- 相关链接：
  - [#12483](https://github.com/earendil-works/pi/issues/12483)
  - [#12572](https://github.com/earendil-works/pi/issues/12572)
  - [#12957](https://github.com/earendil-works/pi/issues/12957)
  - [#12954](https://github.com/earendil-works/pi/issues/12954)

### 2. durable 会话生命周期与低内存访问
- 社区希望补齐永久删除会话，并支持不复制完整消息体的流式上下文读取。
- 相关链接：
  - [#11026](https://github.com/earendil-works/pi/issues/11026)
  - [#12616](https://github.com/earendil-works/pi/issues/12616)
  - [#12617](https://github.com/earendil-works/pi/issues/12617)

### 3. 扩展 API 的稳定性与可组合性
- 需求集中在取消语义、缓存对齐的请求上下文构造、后台任务状态上报、模型元数据工具和可复用 guide。
- 相关链接：
  - [#10924](https://github.com/earendil-works/pi/issues/10924)
  - [#12953](https://github.com/earendil-works/pi/issues/12953)
  - [#12955](https://github.com/earendil-works/pi/issues/12955)
  - [#12972](https://github.com/earendil-works/pi/issues/12972)
  - [#12970](https://github.com/earendil-works/pi/issues/12970)

### 4. Provider、模型与订阅生态扩展
- Google AI Ultra、Malibu 内置 provider、新模型元数据、GitHub Copilot 模型刷新和本地 llama.cpp 推理等级均受到关注。
- 相关链接：
  - [#12958](https://github.com/earendil-works/pi/issues/12958)
  - [#12325](https://github.com/earendil-works/pi/pull/12325)
  - [#10702](https://github.com/earendil-works/pi/issues/10702)

### 5. 跨平台一致性与目录标准化
- Pi CLI、pi-env、Mac App 正在统一使用 XDG 或各平台原生目录，改善升级、迁移和多工具协同体验。
- 相关链接：
  - [#12971](https://github.com/earendil-works/pi/pull/12971)
  - [#12895](https://github.com/earendil-works/pi/pull/12895)

### 6. 长会话与终端渲染性能
- TUI 流式 Markdown、字素分割、Bash 大输出和 Unicode 宽度计算是性能优化主线。
- 相关链接：
  - [#6665](https://github.com/earendil-works/pi/issues/6665)
  - [#12959](https://github.com/earendil-works/pi/pull/12959)
  - [#12967](https://github.com/earendil-works/pi/pull/12967)
  - [#12883](https://github.com/earendil-works/pi/pull/12883)

### 7. Provider 兼容性与错误恢复
- 社区持续补充 Kimi tool history、OpenAI 加密 reasoning、HTTP 499、ChatGPT 登录代理兼容等边界场景。
- 相关链接：
  - [#8537](https://github.com/earendil-works/pi/issues/8537)
  - [#12974](https://github.com/earendil-works/pi/issues/12974)
  - [#12956](https://github.com/earendil-works/pi/issues/12956)
  - [#12973](https://github.com/earendil-works/pi/issues/12973)

---

## 开发者关注点

1. **失败路径必须可恢复**  
   压缩、OAuth、模型目录刷新、扩展 reload 和 provider 请求都可能“部分成功”。开发者希望每个阶段都有明确状态，而不是因非核心后续步骤失败而丢弃已成功结果。

2. **扩展生命周期契约需要更严格**  
   `turn_end`、自定义消息、输入处理、鉴权、取消与 reload 之间存在状态竞态。核心需要统一 busy 状态、runner 切换顺序和消息队列保留规则。

3. **长会话性能不能只优化模型调用**  
   用户已经注意到 TUI、Bash 输出和 Markdown 渲染对单核与延迟的影响。增量处理、缓存和避免重复全量重建是持续优化重点。

4. **超大上下文与 CJK 场景需要专门保障**  
   字符型 token 估算不再足以支撑百万级上下文。社区期待按 tokenizer 精确估算、压缩前预检、失败熔断及备用摘要策略。

5. **缓存能力需要透明且可预测**  
   idle cache warming 未触发、Google AI Ultra 命中率偏低、扩展无法构造缓存对齐上下文，表明缓存机制正成为 provider 成本控制的关键 API。

6. **Provider 差异仍会制造兼容性问题**  
   Kimi 对 tool history 的严格校验、OpenAI 加密 reasoning 失效、GitHub Copilot OAuth 与模型刷新耦合、llama.cpp thinking 支持不一致，说明 provider 适配层仍需加强规范化与恢复能力。

7. **数据管理能力需要跟上本地会话规模**  
   除查看和导出外，永久删除、无副本迭代上下文以及跨平台统一目录，反映用户开始把 Pi 当作长期保存、多工具共享的本地工作环境。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*