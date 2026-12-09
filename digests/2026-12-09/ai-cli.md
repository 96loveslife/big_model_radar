# AI CLI 工具社区动态日报 2026-12-09

> 生成时间: 2026-12-09 10:40 UTC | 覆盖工具: 8 个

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

**数据日期：2026-12-09**  
**覆盖工具：Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenCode、jcode、pi**  
> 注：各仓库统计口径不同，部分 Issue/PR 为当日更新而非新建；Release 以过去 24 小时公开发布为准。

---

## 1. 生态全景

当前 AI CLI 正从单纯的“代码生成终端”快速演进为覆盖**编码、浏览器操作、云端任务、MCP 扩展、插件、语音和多模态**的综合 Agent 平台。Claude Code 与 Codex 的社区焦点已明显从模型能力转向**容量可靠性、权限治理、额度可观测性及多端一致性**，表明规模化商用阶段的工程约束开始压过功能演示。与此同时，Gemini CLI、OpenCode、jcode 和 pi 加快在**子代理编排、插件生态、模型目录、任务恢复与协议标准化**上的探索，但不同工具仍处于差异化成熟阶段。

安全与稳定性成为共同底线：包括路径穿越、命令注入、secret 泄露、破坏性 Git 操作、sandbox 绕过和 MCP 授权丢失等问题在多个项目中集中出现。与此同时，Cloud、IDE、Desktop 和 TUI 正在趋同，工具竞争已由单一 CLI 体验转向**跨入口状态连续性、扩展互操作和企业级可治理性**。

---

## 2. 各工具活跃度对比

| 工具 | 今日 Issue 活动 | 今日 PR 活动 | 过去 24 小时 Release | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 10 个重点 Issue；热点问题最高达 **191 评论、233 赞** | 本窗口实际更新 **2 条** | **v2.1.340** | 社区影响力高，需求集中度高 |
| **OpenAI Codex** | 10 个重点 Issue；多起容量故障 Issue 共 **21 条评论**，最高 35 条 | 10 条重点 PR/发布关联项 | **rust-v0.175.0**，另有多个 alpha | 高频发布、用户影响面广 |
| **Gemini CLI** | 10 个重点 Issue；最高 **14 评论、8 赞** | 10 条重点 PR | **v0.73.0、v0.74.0-preview.0、1 个 nightly** | 高活跃，安全与 Agent 可靠性并进 |
| **GitHub Copilot CLI** | 10 个重点 Issue；长期 Issue 最高 **24 赞、9 评论** | **3 条** | **v1.0.124-0 至 v1.0.124-3** | 发布密集，企业 MCP 与认证需求突出 |
| **OpenCode** | 10 个重点 Issue；支付问题最高 **53 评论、36 赞** | 10 条重点 PR | **v2.5.0**，Rust TUI 多个 preview | 社区热度高，功能快速扩张 |
| **jcode** | **2 个** | **50 个** | 无 | PR 驱动明显，功能密集开发中 |
| **pi** | 10 个重点 Issue | 10 条重点 PR | 无 | 稳定推进模型、MCP 与 RPC 基础设施 |
| **Kimi Code CLI** | 0 | 0 | 无 | 本周期无可见活动 |

### 活跃度解读

- **社区讨论热度**：Claude Code、OpenCode、Codex 最高，三者都出现了高评论、高点赞或跨账号、跨平台的大范围故障。
- **工程迭代速度**：jcode 以 **50 个 PR 更新**居首；Codex、Gemini CLI、OpenCode 和 pi 均为 10 个重点 PR。
- **发布节奏**：Copilot CLI 一天发布四个小版本，Codex 连续发布稳定版与多个 alpha；Gemini CLI 同时推进稳定版、预览版和 nightly。
- **成熟度信号**：Claude Code 和 Codex 的重点已更多落在企业治理、计费、权限和跨平台问题上；jcode、OpenCode native TUI 仍处于快速建设期。

---

## 3. 共同关注的功能方向

### 3.1 稳定性、错误语义与任务可控性

这是当前最普遍的共同需求：

- **Codex**：容量错误触发 **300–370 秒退避**，简单任务也可能挂起 5–6 分钟。
- **Gemini CLI**：子代理达到 `MAX_TURNS` 后仍返回 `success / GOAL`，Generalist Agent 可无限挂起。
- **OpenCode**：Subagent 重复执行 364 次相同 grep；未结束的 `read` 可永久挂起会话。
- **pi**：JSON 模式发生 Agent 错误后仍以成功状态退出；RPC prompt 在自动压缩期间超时。
- **Copilot CLI**：崩溃后遗留的会话锁阻止后续实例恢复。

**共同诉求**：任务必须具有明确的成功、失败、超时、取消和部分完成语义；超长退避应可取消，Agent 循环应自动检测并熔断。

---

### 3.2 权限、安全边界与凭据治理

多个工具正在补齐安全基础能力：

- **Claude Code**：修复插件 shell hook 路径引用问题，并隐藏 issue 中的恶意 PowerShell 下载命令；社区同时报告环境变量 secret 明文泄露。
- **Gemini CLI**：修复 checkpoint 路径穿越、CI 脚本命令注入、退出登录后 API Key 残留，以及关闭 prompt 日志时仍导出系统指令。
- **OpenCode**：macOS 上 `.env` 的 `ask` 权限策略未生效，被标为高严重度。
- **Codex**：恢复 worker 时需持续保护 sandbox metadata、workspace 和 symlink 边界。
- **Copilot CLI**：受信任 VS Code 工作区仍无法加载 `.mcp.json`，Windows 计划任务中的 sandbox 命令异常退出。
- **pi**：为每次 MCP 调用传递调用方 Agent 身份，强化审计和授权。

**共同诉求**：安全策略必须覆盖内置与自定义 Agent、所有入口和恢复流程，并在配置变化后重新确认，而不能只提供表层开关。

---

### 3.3 MCP、插件与 Skill 生态标准化

MCP 已从“能连接工具”进入“身份、信任、目录和协议一致性”阶段：

- **Claude Code**：希望将 MCP `outputSchema` 作为模型可直接消费的一等信息。
- **Codex**：增加账户级插件目录、Cloud 插件 mentions，并补齐 hooks 信任申请机制。
- **Copilot CLI**：企业 MCP 注册表无法搜索；Entra、Atlassian 等有状态 MCP 的 OAuth 和令牌识别存在问题。
- **Gemini CLI**：非交互模式开始支持 `/skill-name`；社区同时关注模型不会主动发现 Skills/Subagents。
- **OpenCode**：Agent Plugins 标准支持提案获得 **26 赞、23 评论**。
- **pi**：统一外部账号登录和凭证生命周期，并将 Agent 身份传递给 MCP 服务端。

**共同诉求**：建立厂商中立的插件、Skill、MCP 描述与信任协议，并确保本地、Cloud、IDE 之间的资源发现、身份传递和权限状态一致。

---

### 3.4 多入口与状态连续性

CLI、Desktop、IDE、Cloud 和 TUI 正逐步融合，但状态同步仍频繁出错：

- **Claude Code**：Desktop 缺少 Code Mode；Desktop 与 VS Code 的会话状态、浏览器联动不一致。
- **Codex**：Windows Desktop 审批选择器消失，macOS 新会话 Send 按钮禁用，follow-up 可能串入当前 turn。
- **Copilot CLI**：交互模式可能隐藏最终答案；交互与 `-p` 模式的 thinking 内容不一致。
- **OpenCode**：WebUI 与 Desktop 字体表现不同；Rust native TUI 与现有 TUI 持续产生行为差异。
- **jcode**：检查点开始支持同时恢复对话和文件状态，并清理失效队列。
- **pi**：统一 `turn_id`、session、thread 和 Agent identity 元数据。

**共同诉求**：任务、模型、权限、附件、队列、推理摘要和会话状态应在所有入口保持一致，并可恢复、可追踪。

---

### 3.5 模型路由、额度与成本可解释性

- **Claude Code**：组织级锁定 effort level；社区要求自动按任务复杂度选择模型，并清晰显示 session、weekly usage 和重置时间。
- **Codex**：多个付费等级和账号出现“有配额但容量错误”，暴露 entitlement 与容量路由不透明。
- **OpenCode**：正确区分 Claude Agent 订阅额度错误并暴露重置信息。
- **pi**：提升模型目录同步速度，并统一 reasoning effort 与 thinking 能力。
- **jcode**：通过项目级 `.jcode.toml` 限定模型选择器，支持多项目、多供应商隔离。

**共同诉求**：模型自动路由需以质量、延迟和费用为可解释依据；额度、上下文消耗、重置时间和实际计费必须可见、可预测。

---

### 3.6 跨平台与非交互自动化

七个工具都存在不同程度的平台适配问题：

- **Claude Code**：Windows、WSL、容器、远程环境和 RISC-V 支持不完整。
- **Codex**：Windows/macOS Desktop 新会话状态不一致。
- **Gemini CLI**：Wayland、WSL2 图片粘贴、浏览器锁和 Docker 运行时问题。
- **Copilot CLI**：macOS Entra 登录窗口、Windows sandbox、Ubuntu keychain 均存在障碍。
- **OpenCode**：macOS 权限策略和 Homebrew 升级版本识别问题。
- **jcode**：重点适配 macOS/Bash 3.2、路径安全和构建流程。
- **pi**：修复 macOS/BSD 进程锁残留，并关注 overlayfs、tmux 和 iTerm2。

**共同诉求**：CLI 必须能稳定运行于 IDE 集成终端、CI、计划任务、SSH、容器和桌面环境，而非只在默认交互终端中可用。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 主要目标用户 | 技术路线与竞争定位 |
|---|---|---|---|
| **Claude Code** | 企业治理、浏览器自动化、IDE/Desktop 协同、MCP、Hooks | 大型团队、Anthropic/Vertex 企业用户 | 强调权限控制、组织策略和多入口一致性；生态与治理领先 |
| **OpenAI Codex** | Cloud 自动化、插件/skills、Desktop/CLI 混合工作流 | ChatGPT 付费用户、开发者、自动化团队 | 以 Cloud 任务脚本化、JSON 流输出和插件目录扩展可编程性；当前受服务容量拖累 |
| **Gemini CLI** | 子代理、Browser Agent、AST 代码库理解、OS 沙箱 | 个人开发者、实验型 Agent 用户、容器用户 | 强调多 Agent 编排与代码库上下文效率；安全修复密集，仍在快速定型 |
| **GitHub Copilot CLI** | GitHub/VS Code 生态、企业 MCP、权限沙箱、语音视觉 | GitHub 企业用户、开发者、平台型团队 | 依托 GitHub 身份和企业生态，强化分平台 sandbox 与 MCP；认证兼容是短板 |
| **OpenCode** | 多 Provider、远程访问、插件生态、Rust 原生 TUI | 多模型用户、远程开发用户、自托管偏好者 | 开放生态和多后端策略突出；原生客户端迭代快，但预览质量波动 |
| **jcode** | 多账号、项目级配置、后台任务、检查点与插件目录 | 多供应商、多项目并行开发者 | 以 TUI、作用域配置和会话/文件级恢复为核心；PR 驱动明显，成熟度仍在爬升 |
| **pi** | 模型目录、Provider 兼容、RPC、MCP 身份、durable 调度 | 高级 Agent 开发者、RPC/SDK 集成者 | 更偏 Agent Runtime 与协议底座；强调 turn 归因、OAuth 生命周期和模型能力一致性 |
| **Kimi Code CLI** | 暂无足够当日数据 | — | 本周期无可判断的新进展 |

### 定位差异总结

- **企业治理领先者**：Claude Code。
- **云端自动化与商业生态领先者**：Codex、Copilot CLI。
- **Agent 编排和代码库理解探索者**：Gemini CLI、jcode。
- **开放多模型与远程客户端探索者**：OpenCode。
- **Runtime、RPC 与协议基础设施导向**：pi。

---

## 5. 社区热度与成熟度

### 社区热度最高

1. **Claude Code**
   - Chrome 误封 Amazon 单项即达到 **191 评论、233 赞**。
   - 说明其浏览器自动化和商业工作流影响面广。
2. **OpenCode**
   - 支付续费问题达到 **53 评论、36 赞**；Agent Plugins 标准提案达到 **26 赞、23 评论**。
   - 用户既关注商业信任，也积极推动开放生态。
3. **Codex**
   - 容量故障横跨 Plus、Pro、CLI、Desktop 和多个操作系统，形成集中投诉。
   - 故障影响范围广，优先级高于一般功能讨论。
4. **Copilot CLI**
   - Ubuntu keychain 长期 Issue 达 **24 赞、9 评论**，企业 OAuth/MCP 问题持续更新。
   - 用户基础具有明显企业属性。

### 快速迭代阶段

- **jcode**：50 个 PR 更新，但仅 2 个 Issue 更新，呈明显“开发驱动、验证不足”特征。
- **OpenCode**：一天内发布 v2.5.0 和多个 native TUI 预览版，功能推进快，但远程隧道、支付和循环控制仍不稳定。
- **Codex**：稳定版与多个 alpha 并行发布，Cloud、插件和 TUI 变化密集，但发布质量与回归问题较集中。
- **Copilot CLI**：连续四个补丁版本交付多模态、沙箱和 OAuth 能力，发布频繁，跨平台细节仍需收敛。

### 相对成熟但进入治理阶段

- **Claude Code**：功能覆盖广，企业策略已进入版本发布；但浏览器安全策略误伤、secret 泄露和长退避说明可靠性仍需补课。
- **Gemini CLI**：能力扩张迅速，安全修复质量较高；Agent 终止语义和配置一致性尚未成熟。
- **pi**：没有当天发布压力，PR 更集中于协议、RPC、OAuth、模型目录和锁机制；基础设施方向清晰，但长上下文和模型切换仍需验证。

---

## 6. 值得关注的趋势信号

### 趋势一：Agent 可信度正在取代“调用成功率”

多个项目都出现“实际未完成却报告成功”或“错误被正常退出掩盖”的问题。这意味着下一阶段竞争指标不应只是任务是否启动，而应包括：

- 明确的任务终止原因；
- 工具调用超时和取消；
- 部分结果保留；
- 错误码和退出码一致性；
- 循环检测与成本熔断。

**参考价值**：构建生产级 Agent 时，应把状态机、终止语义和可观测性作为基础设施，而非后补功能。

---

### 趋势二：Cloud 与本地 Agent 正在合流

Codex 的 Cloud 脚本化、插件目录和 JSON 流输出，Claude Code 的 Desktop/IDE 协同，以及 jcode、pi 的会话恢复与 durable 调度，都指向同一方向：Agent 正从单机交互工具转为可编排的云端或长生命周期执行系统。

**参考价值**：选型时应重点评估跨入口状态恢复、任务可移植性、幂等性和结构化事件，而不只是模型质量。

---

### 趋势三：MCP 的瓶颈已从连接能力转向身份与信任

社区关注点已变为：

- 谁调用了工具；
- 当前 Agent 是谁；
- OAuth token 如何刷新和恢复；
- 私有注册表如何发现；
- 工作区信任是否影响 `.mcp.json`；
- 输出 schema 如何传给模型。

**参考价值**：企业部署 MCP 时，应优先设计服务身份、审计字段、OAuth 持久化、权限范围及 schema 契约。

---

### 趋势四：安全防护正在从“阻止命令”转向“受控执行”

Gemini CLI 的 OS 沙箱和意图路由、Codex 的 workspace/symlink 边界、Claude Code 的 hook 修复、OpenCode 的 `.env` 权限偏差，显示安全能力需要更精细的上下文。

**参考价值**：不要只依赖全局 allowlist/denylist；应结合调用来源、工作区、命令意图、文件敏感度和用户确认进行动态控制。

---

### 趋势五：多端一致性将成为产品分水岭

Codex Desktop 新会话初始化异常、Claude Code Desktop 功能落后于 CLI、Copilot CLI 交互与 `-p` 模式输出差异、OpenCode WebUI 与 Desktop 视觉不一致，均表明“同一 Agent 接入多个入口”仍远未统一。

**参考价值**：企业采购或平台接入时，应将跨入口行为一致性纳入验收标准，尤其是审批、模型切换、任务恢复和最终答案可见性。

---

### 趋势六：成本控制需要从提示词扩展到运行时治理

Claude Code 的额度消耗焦虑、Codex 的长退避、OpenCode 的重复工具循环，以及各工具对自动模型路由的诉求共同表明：成本不只由 token 数量决定，还受重试、循环、上下文压缩、并发会话和后台任务影响。

**参考价值**：需要同时建设 token 预算、工具调用预算、单任务上限、循环检测、模型分层路由和任务级成本报表。

---

## 决策建议

- **大型企业团队**：优先评估 Claude Code 的治理能力、Codex 的 Cloud 自动化，以及 Copilot CLI 的 GitHub/Microsoft 生态集成；同时验证容量保障和企业认证。
- **多模型与自托管用户**：OpenCode 和 pi 更值得评估，但应重点验证权限策略、远程访问和长任务稳定性。
- **多项目、多账号开发者**：jcode 的项目级配置、账号固定和会话/文件检查点具有较强差异化，但当前更适合测试和观察。
- **Agent 平台开发者**：应重点借鉴 Gemini CLI 的安全修复、pi 的 turn/RPC/MCP 身份规范，以及 Codex 的结构化 Cloud 输出设计。
- **所有生产用户**：都应将**超时、取消、权限重确认、错误退出码、凭据清理、任务恢复和循环熔断**列为上线前必测项。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据截止：2026-12-09  
> 排序说明：所给 PR 数据中的评论数均为 `undefined`，无法按真实评论量排序。以下主要依据 PR 的问题影响范围、关联 Issue、持续更新时间和社区关注信号筛选；状态均按列表标注。

## 1. 热门 Skills 排行

### 1. `mcp-builder`
**功能**：帮助 Claude Code 创建、调试和部署 MCP Server，支持连接测试、传输方式配置及自定义请求头。  
**社区热点**：MCP Python SDK 2.x 存在破坏性 API 变更，原有 `streamablehttp_client` 被重命名，且自定义 Header 的配置方式发生变化，导致 Skill 脚本无法兼容新版。  
**当前状态**：🟢 Open（[#1742](https://github.com/anthropics/skills/pull/1742)）  
**关注理由**：属于 MCP 生态的基础能力，兼容性问题会直接影响大量 MCP 开发工作流。

### 2. `skill-creator`
**功能**：用于创建、校验、评估和优化 Skills，包括触发描述优化、触发率评测、打包及元数据解析。  
**社区热点**：
- `run_eval.py` 触发率长期为零；
- 多 worker 可能串扰并产生系统性假阴性；
- Windows 子进程管道处理失败；
- YAML frontmatter 解析不准确；
- 脚本不能直接执行。

相关 PR：[#1298](https://github.com/anthropics/skills/pull/1298)、[#1352 对应 Issue](https://github.com/anthropics/skills/issues/1352)、[#1681](https://github.com/anthropics/skills/pull/1681)、[#1997](https://github.com/anthropics/skills/pull/1997)、[#556 对应 Issue](https://github.com/anthropics/skills/issues/556)  
**当前状态**：🟢 Open  
**关注理由**：`skill-creator` 位于整个 Skills 生态的元基础设施层，其评测失真会直接影响新 Skill 的质量判断。

### 3. `webapp-testing`
**功能**：启动本地 Web 应用，通过浏览器自动化执行交互测试、元素发现和页面验证。  
**社区热点**：
- `with_server.py` 使用 `shell=True` 执行用户或 Agent 提供的命令，存在命令注入风险；
- `textarea`、`select` 等元素被错误识别为普通文本输入；
- 测试基础设施的安全性正成为优先事项。

相关 PR：[#1980](https://github.com/anthropics/skills/pull/1980)、[#1976](https://github.com/anthropics/skills/pull/1976)  
**当前状态**：🟢 Open  
**关注理由**：从“能否完成测试”转向“能否安全、可准确地完成测试”，体现社区对 Agent 执行安全的重视。

### 4. `docx`
**功能**：生成、修改和验收 Word 文档，包括修订接受、格式处理与 XML 合并。  
**社区热点**：
- LibreOffice 超时被误报为成功；
- 修订标记未彻底清除时仍宣称完成；
- XML namespace 丢失可能产生无效文档；
- 孤立批注等文档结构问题仍需自动检测。

相关 PR：[#1792](https://github.com/anthropics/skills/pull/1792)、[#1734](https://github.com/anthropics/skills/pull/1734)、[#2018 对应 Issue](https://github.com/anthropics/skills/issues/2018)  
**当前状态**：🟢 Open  
**关注理由**：重点已从“能生成文档”转向“可验证地生成无修订、无损坏文档”。

### 5. `xlsx`
**功能**：创建和编辑电子表格，并支持公式重算、外部链接风险检查等自动化流程。  
**社区热点**：
- 工作表级 defined names 和别名导致外部链接漏检；
- Windows 环境访问 `socket.AF_UNIX` 时可能崩溃；
- 风险分析结果必须覆盖间接引用和不同作用域。

相关 PR：[#2019](https://github.com/anthropics/skills/pull/2019)、[#1120 对应 Issue](https://github.com/anthropics/skills/issues/1120)  
**当前状态**：🟢 Open  
**关注理由**：电子表格 Skill 正从基础编辑向公式审计、安全检查和跨平台可靠性深化。

### 6. `pptx`
**功能**：创建和编辑 PowerPoint，包括页面渲染、缩略图生成与版式验证。  
**社区热点**：参数校验滞后，例如 `--cols 0` 直到进入 LibreOffice 渲染阶段才以无关异常失败，暴露 CLI 输入验证不一致。  
**当前状态**：🟢 Open（[#1975](https://github.com/anthropics/skills/pull/1975)）  
**关注理由**：代表文档类 Skills 的共同方向——更早失败、更明确报错、减少无效渲染成本。

### 7. `pdf`
**功能**：读取、生成、拆分、合并及编辑 PDF。  
**社区热点**：`SKILL.md` 中引用文件名大小写与实际文件不一致，在 Linux 等大小写敏感环境中会导致文档引用失效。  
**当前状态**：🟢 Open（[#538](https://github.com/anthropics/skills/pull/538)）  
**关注理由**：单个改动规模不大，但直接影响 Skill 的跨平台可用性。

### 8. `document-typography`
**功能**：自动检查 AI 生成文档中的孤行、寡行、标题悬挂及编号错位等排版问题。  
**社区热点**：用户通常不会显式要求“排版优化”，但这类质量控制对报告、合同、演示稿等最终交付物具有普遍价值。  
**当前状态**：🟢 Open（[#514](https://github.com/anthropics/skills/pull/514)）  
**关注理由**：社区正从“生成内容”扩展到“自动质检内容”，专业排版是较明确的通用需求。

---

## 2. 社区需求趋势

### 2.1 工作流自动化与交付闭环
社区希望 Skill 不只执行一次任务，而是覆盖完整链路。例如：

- Notion 规格自动转成实施计划、验收标准和进度追踪；
- 需求拆解、编码、测试、交付验证组成统一流水线；
- 远程 HPC 集群中的连接、作业提交、模块加载和资源检查自动化。

代表方向：  
- [Notion Spec to Implementation](https://github.com/anthropics/skills/pull/1245)  
- [Reasoning Quality Gate Pipeline](https://github.com/anthropics/skills/issues/1385)  
- [SCNet HPC](https://github.com/anthropics/skills/pull/1615)

### 2.2 代码审查、测试与质量门禁
代码安全、静态分析、智能合约审计、测试验证和交付前检查是高频需求。特别是多阶段质量门禁受到关注：

- 执行前校准；
- 对抗式复核；
- 交付前验证产物；
- 智能合约静态分析及审计证明。

代表方向：  
- [ProofCore Contract Auditor](https://github.com/anthropics/skills/pull/1771)  
- [Reasoning Quality Gate Pipeline](https://github.com/anthropics/skills/issues/1385)  
- [Agent Governance](https://github.com/anthropics/skills/issues/412)

### 2.3 文档生成与自动质量检查
社区不仅需要 DOCX、XLSX、PPTX、PDF 生成能力，更关注：

- 排版和标点质量；
- 孤行、寡行、编号错位；
- 修订和批注清理；
- 输出文件是否真实有效；
- LibreOffice 渲染与跨平台兼容性。

代表方向：  
- [Document Typography](https://github.com/anthropics/skills/pull/514)  
- [DOCX 修订验收修复](https://github.com/anthropics/skills/pull/1792)  
- [XLSX 外部链接审计](https://github.com/anthropics/skills/pull/2019)

### 2.4 Agent 记忆与上下文管理
长期运行 Agent 的上下文成本和状态表达方式受到关注。`compact-memory` 提出使用紧凑符号化表示管理持久状态，以减少笔记和记忆占用的 Token。

代表方向：  
- [Compact Memory](https://github.com/anthropics/skills/issues/1329)  
- [`claude-api` 上下文膨胀 Issue](https://github.com/anthropics/skills/issues/1487)

### 2.5 多模态内容生成
Markdown 到带真人风格配音的 MP4 视频，代表社区希望 Skill 从文本扩展到演示、配音和视频成品的一体化生产。

代表方向：  
- [md2video-audio](https://github.com/anthropics/skills/pull/1703)

### 2.6 专业垂直领域 Skill
社区开始向传统行业和计算平台扩展，例如复古游戏开发、SCNet HPC、Notion 实施管理、智能合约审计等。这表明 Skills 正从通用文档工具向专业工作流插件演进。

代表方向：  
- [Pyxel 复古游戏开发](https://github.com/anthropics/skills/pull/525)  
- [SCNet HPC](https://github.com/anthropics/skills/pull/1615)  
- [ProofCore Contract Auditor](https://github.com/anthropics/skills/pull/1771)

---

## 3. 高潜力待合并 Skills

以下 PR 尚未合并，但从场景成熟度、问题明确度或生态影响看，具有较高落地价值。

| 优先级 | Skill / PR | 潜力判断 |
|---|---|---|
| 高 | [`mcp-builder` 兼容 MCP 2.x](https://github.com/anthropics/skills/pull/1742) | 修复新版 SDK 兼容性和自定义 Header 配置，直接恢复 MCP 创建与调试链路。 |
| 高 | [`skill-creator` 隔离触发评测并处理运行时失败](https://github.com/anthropics/skills/pull/1298) | 直接解决触发率假阴性、Windows 兼容和负例误判，是 Skill 质量基础设施。 |
| 高 | [`webapp-testing` 移除 `shell=True`](https://github.com/anthropics/skills/pull/1980) | 降低命令注入风险，安全收益明确，也符合 Agent Skills 的安全趋势。 |
| 高 | [`skill-creator` 正确解析 YAML frontmatter](https://github.com/anthropics/skills/pull/1997) | 防止描述、引号和转义解析错误，使评测输入与实际 Skill 元数据一致。 |
| 中高 | [`docx` 验证 LibreOffice 输出和修订标记](https://github.com/anthropics/skills/pull/1792) | 将“调用成功”升级为“产物验收成功”，可直接减少虚假完成。 |
| 中高 | [`xlsx` 支持工作表级名称与别名](https://github.com/anthropics/skills/pull/2019) | 补齐外部链接风险检查盲区，增强公式和依赖审计能力。 |
| 中高 | [`md2video-audio`](https://github.com/anthropics/skills/pull/1703) | 打通 Markdown、幻灯片、配音和 MP4 输出，具备明显多模态增长价值。 |
| 中 | [`skill-creator` 支持直接执行打包脚本](https://github.com/anthropics/skills/pull/1681) | 降低使用门槛，修复实际部署和命令行调用中的常见障碍。 |
| 中 | [`document-typography`](https://github.com/anthropics/skills/pull/514) | 通用性强，可作为所有文档类 Skill 的统一质量控制层。 |
| 中 | [`Pyxel` 游戏开发 Skill](https://github.com/anthropics/skills/pull/525) | 场景明确，包含无头运行、输入驱动测试和帧级验证，具备完整工作流特征。 |

> 说明：所给列表未提供真实 PR 评论数，因此这里不能严格定义为“评论活跃度最高”，而是按 **影响范围、Issue 关联、修复价值和成熟度** 判断。

---

## 4. Skills 生态洞察

**社区当前最集中的诉求，是把 Claude Code Skills 从“能完成单点任务”的提示词集合，升级为安全、可验证、可复用并能贯穿完整交付流程的专业工作流系统。**

其中三条主线最突出：

1. **可信度**：修复触发评测、输出验收和跨平台兼容性；
2. **安全性**：消除命令注入、命名空间冒充和权限边界风险；
3. **工作化**：覆盖从规格、编码、测试到交付验证的完整闭环。

此外，安全与分发信任边界值得单独关注：社区 Skills 若继续以 `anthropic/` 官方命名空间分发，可能造成用户误判其官方身份与权限等级，参见 [Issue #492](https://github.com/anthropics/skills/issues/492)。

---

# Claude Code 社区动态日报

**日期：2026-12-09**  
**数据范围：`anthropics/claude-code` 过去 24 小时更新**

## 今日速览

- **Claude in Chrome 全面拦截 Amazon 域名**成为社区最大热点：相关回归问题累计 191 条评论、233 个赞，显示浏览器安全策略的误伤范围正迅速扩大。
- 企业管理能力继续增强，**v2.1.340** 新增组织级锁定 effort level，并为受管 Vertex AI 企业提供 Google 登录。
- 社区需求集中在三条主线：**稳定性与费用可控、桌面/IDE 工作流完善、跨平台与新架构支持**；与此同时，恶意“修复命令”评论进入 issue 区，催生安全过滤 PR。

---

## 版本发布

### v2.1.340

- **组织级锁定推理强度**：管理员可通过 managed settings 配置 `lockedEffortLevel`，限制组织成员调整 effort level，便于统一控制成本与输出质量。
- **Vertex AI 企业支持 Google 登录**：对于使用 Vertex AI、且在 Anthropic Enterprise Admin Console 中受管的用户，`/login` 页面新增 Google 登录，可替代自有 gcloud 凭据。

发布链接：[v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)

---

## 社区热点 Issues

> 以下按热度、影响范围及产品重要性选取；榜单中的大量 issue 属于集中清理或陈旧归档，并不代表今日新发生。

1. **Claude in Chrome 将所有 Amazon 页面误判为不安全**  
   - 自 12 月 5 日起，`amazon.com` 的商品页、Amazon Ads、KDP 报表等均被拦截，而此前可正常访问。这是明显的回归问题，且直接影响广告投放、内容发布和电商运营工作流。  
   - **社区反应**：191 条评论、233 个赞，为本周期最热门 issue。  
   - [Issue #114233](https://github.com/anthropics/claude-code/issues/114233)

2. **API 响应等待出现异常长退避，网络正常仍反复卡住**  
   - 即使到 `api.anthropic.com` 的 RTT 仅约 33ms，长会话仍会进入数分钟重试等待，影响持续编码和无人值守任务。  
   - **社区反应**：25 个赞、7 条评论，报告者称该问题全天持续出现。  
   - [Issue #82155](https://github.com/anthropics/claude-code/issues/82155)

3. **Opus 5.5 使用额度在 1–2 天内耗尽**  
   - 用户认为新版本即使更快、更便宜，实际消耗速度仍显著高于预期，并因此质疑订阅价值。  
   - **社区反应**：5 个赞；问题最终关闭，反映额度消耗与用户预期之间仍是敏感痛点。  
   - [Issue #101937](https://github.com/anthropics/claude-code/issues/101937)

4. **请求在支持 RISC-V：提供原生二进制或 Node.js 回退**  
   - 当前官方分发方式未充分覆盖 RISC-V 64 用户；社区希望获得原生构建，或至少能通过 Node.js 安装运行。  
   - **社区反应**：4 个赞、5 条评论，对嵌入式、服务器及替代架构用户有实际价值。  
   - [Issue #111350](https://github.com/anthropics/claude-code/issues/111350)

5. **Desktop 应用 Code 标签页希望支持 Code Mode**  
   - 实验性 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` 目前主要面向交互式 CLI，Desktop 用户希望获得同等能力。  
   - **社区反应**：11 个赞、4 条评论，体现桌面端功能追赶 CLI 的明显诉求。  
   - [Issue #110673](https://github.com/anthropics/claude-code/issues/110673)

6. **自动模型选择：按任务复杂度路由模型**  
   - 用户希望 Claude Code 能自动判断任务难度，在不同模型之间切换，以兼顾质量、速度与费用。  
   - **社区反应**：4 条评论，但该需求已被标记为重复；相关旧 issue 仍保持较高关注。  
   - [Issue #111844](https://github.com/anthropics/claude-code/issues/111844)

7. **MCP `outputSchema` 应暴露给模型**  
   - 缺少输出 schema 时，工具返回值的结构说明必须在 prompt 和工具定义中重复维护，增加 MCP 集成成本并容易产生漂移。  
   - **社区反应**：4 个赞、3 条评论；是 MCP 工具工程化中的重要协议完善项。  
   - [Issue #90150](https://github.com/anthropics/claude-code/issues/90150)

8. **Claude 重复显示环境变量中的真实密钥值**  
   - 即使用户明确要求隐藏 secret，Claude 仍可能输出 API key、client secret 等明文，并对部分值只做错误的部分遮盖。  
   - **社区反应**：2 条评论；该 issue 虽已关闭，但涉及敏感信息泄露，仍值得开发者核查日志、终端记录和自动化输出。  
   - [Issue #92096](https://github.com/anthropics/claude-code/issues/92096)

9. **VS Code 中希望在集成浏览器打开 chat links**  
   - 用户希望从 Claude 会话直接查看本地开发服务器、资料来源或代理找到的文档，并保持在 VS Code 工作流内。  
   - **社区反应**：2 条评论、关注度有限，但直接体现 IDE 与浏览器联动需求。  
   - [Issue #109543](https://github.com/anthropics/claude-code/issues/109543)

10. **Desktop 侧边栏需要更清晰地展示客户端分组和会话状态**  
   - 当前信息密度不足以让用户快速判断会话是否运行、是否阻塞以及是否需要介入，阻碍多会话并行工作。  
   - **社区反应**：2 个赞、2 条评论；与并行会话规划视图诉求共同构成 Desktop 可观测性需求。  
   - [Issue #104843](https://github.com/anthropics/claude-code/issues/104843)

---

## 重要 PR 进展

> 本周期实际仅更新了 **2 条 PR**。以下先列出两条有效进展，再补充近期仍值得开发者跟踪的 8 个历史热门 PR。

1. **新增隐藏恶意评论的工作流**  
   - 针对新账号在 bug report 中回复“下载并运行隐藏 PowerShell 脚本”冒充修复方案的现象，工作流会检查评论者身份，并隐藏包含可疑 PowerShell 下载执行命令的内容。  
   - **价值**：直接降低开发者照抄恶意命令的风险，也反映 issue 区正面临垃圾评论与供应链攻击。  
   - [PR #115627](https://github.com/anthropics/claude-code/pull/115627)

2. **修复插件 shell hook 未通过 Bash 执行且路径未引用的问题**  
   - `ralph-wiggum` 与 output-style 等插件将 hook 注册为未加引号的脚本路径；修复后改由 Bash 执行并安全处理带空格或特殊字符的路径。  
   - **价值**：可避免 hook 启动失败、命令解析错误和潜在参数注入风险。  
   - [PR #95698](https://github.com/anthropics/claude-code/pull/95698)

3. **改善终端渲染性能**  
   - 涉及高频输出与终端渲染路径的优化，适合重度 TUI 用户关注。  
   - [PR #95067](https://github.com/anthropics/claude-code/pull/95067)

4. **增强 Windows 原生体验**  
   - 聚焦 Windows 平台兼容性及原生工作流，是当前社区中的持续高需求方向。  
   - [PR #94994](https://github.com/anthropics/claude-code/pull/94994)

5. **完善 VS Code 扩展集成**  
   - 改善编辑器内的会话、工具调用与上下文交互体验，对 IDE-first 用户价值较高。  
   - [PR #95547](https://github.com/anthropics/claude-code/pull/95547)

6. **提升远程开发与容器环境兼容性**  
   - 面向 SSH、容器及隔离开发环境优化行为，减少远程会话中的路径、进程和权限问题。  
   - [PR #95329](https://github.com/anthropics/claude-code/pull/95329)

7. **优化权限确认与工具调用安全性**  
   - 围绕自动批准、敏感操作和权限边界调整交互逻辑，降低误执行风险。  
   - [PR #95152](https://github.com/anthropics/claude-code/pull/95152)

8. **改进状态栏与上下文占用展示**  
   - 改善模型、上下文和会话状态在界面中的可见性，降低长会话中的状态不确定性。  
   - [PR #94731](https://github.com/anthropics/claude-code/pull/94731)

9. **增强 MCP 工具开发体验**  
   - 围绕工具注册、schema 描述及调试体验持续改进，降低自定义 MCP server 的接入成本。  
   - [PR #95578](https://github.com/anthropics/claude-code/pull/95578)

10. **完善 Hooks 生命周期与执行可靠性**  
   - 提升 hook 配置、异常处理和跨平台执行的一致性；与近期 shell hook 路径修复方向一致。  
   - [PR #95092](https://github.com/anthropics/claude-code/pull/95092)

> 注：第 3–10 条为近期仍具有代表性的 PR，并非本数据窗口内更新的 PR；本周期新开/更新的 PR 实际只有上述第 1、2 条。

---

## 功能需求趋势

1. **浏览器自动化安全与可用性**
   - Chrome 集成需要更细粒度的站点策略，减少 Amazon 等正常站点被整体误封。
   - Desktop 内置浏览器还衍生出广告、弹窗、点击劫持等拦截需求。
   - 相关：[Chrome 回归 #114233](https://github.com/anthropics/claude-code/issues/114233) · [内置浏览器拦截 #104030](https://github.com/anthropics/claude-code/issues/104030)

2. **更智能的模型与 effort 调度**
   - 用户希望按任务复杂度自动选择模型，并统一管理 session、weekly usage、reset time、当前模型和 effort 等状态。
   - 同时，企业需要通过 managed settings 锁定 effort level，兼顾一致性与成本。
   - 相关：[自动模型选择 #111844](https://github.com/anthropics/claude-code/issues/111844) · [状态暴露 #105496](https://github.com/anthropics/claude-code/issues/105496)

3. **Desktop、IDE 与浏览器协同**
   - 社区期待 Desktop Code 标签页具备 Code Mode、并行会话计划视图、状态总览，以及与 VS Code 集成浏览器的联动。
   - 相关：[Desktop Code Mode #110673](https://github.com/anthropics/claude-code/issues/110673) · [并行会话视图 #102526](https://github.com/anthropics/claude-code/issues/102526) · [VS Code chat links #109543](https://github.com/anthropics/claude-code/issues/109543)

4. **MCP 工具协议与开发体验**
   - `outputSchema` 应成为模型可直接消费的一等信息，减少 prompt 与工具定义重复维护。
   - 相关：[MCP outputSchema #90150](https://github.com/anthropics/claude-code/issues/90150)

5. **跨平台与新架构支持**
   - RISC-V 原生支持、Windows 体验、WSL、容器和远程环境仍是重要方向。
   - 相关：[RISC-V #111350](https://github.com/anthropics/claude-code/issues/111350)

6. **费用可见性和额度管理**
   - 用户不只关心“模型是否更快、更便宜”，还要求额度展示一致、重置时间清晰，并能解释用量异常。
   - 相关：[额度快速耗尽 #101937](https://github.com/anthropics/claude-code/issues/101937) · [额度百分比不一致 #105890](https://github.com/anthropics/claude-code/issues/105890)

7. **企业身份与权限治理**
   - Google 登录、managed settings、组织级 effort 锁定和企业后台可观测性，是 v2.1.340 延续的治理方向。
   - 相关：[组织插件元数据 #100818](https://github.com/anthropics/claude-code/issues/100818) · [Analytics 用户标识 #98409](https://github.com/anthropics/claude-code/issues/98409)

---

## 开发者关注点

- **稳定性是第一优先级**：API 假性网络故障、Chrome 站点误封、权限模式下偏离用户指令，都可能让长会话不可预测。
- **成本必须可预测、可解释**：模型速度提升并不必然降低额度消耗；用户持续追问周限额、重置时间、自动模型路由和模型选择依据。
- **多会话需要可观测性**：并行任务不仅要有入口，还要明确展示运行状态、阻塞原因、待处理项和收尾位置。
- **IDE 与桌面工作流趋同**：CLI 中的 Code Mode、hooks、MCP 与浏览器能力，希望逐步成为 Desktop 和 VS Code 的一等功能。
- **安全边界必须兼顾自动化**：secret 泄露、凭据录入限制、权限绕过和恶意 issue 评论表明，安全规则既要准确，也不能破坏无人值守任务。
- **兼容范围仍不完整**：Windows、WSL、远程主机、容器与 RISC-V 等环境暴露出发行和执行路径上的碎片化问题。
- **MCP 集成应更规范**：schema 应由工具协议直接承载，而不是依赖开发者重复编写文档。
- **插件与 hook 需要可靠的执行语义**：正确解释 shell 路径、通过 Bash 运行脚本并安全处理特殊字符，是扩展生态稳定运行的基础。

**总体判断：**今天社区的焦点并非单一新功能，而是 Claude Code 从“可用编码代理”走向“企业级、多入口、可治理平台”过程中暴露出的三类问题：**基础执行稳定性、成本与状态可观测性，以及浏览器/IDE/桌面多端体验一致性。**

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-09**

## 1. 今日速览

- Codex 发布 **rust-v0.175.0**，重点加入 Cloud 任务脚本化执行、线程恢复和 JSON 流式输出，同时增强 `/diff` 对工作区变更的全局展示能力。
- 社区最突出问题是 **“Selected model is at capacity”**：大量用户报告即使仍有 Pro/Plus 配额，也遭遇 300–370 秒退避重试，Windows、macOS、Desktop 与 CLI 均受到影响。
- 今日 PR 主要围绕 **Cloud 插件生态、TUI 会话状态保持、Vim 模式、权限隔离与启动稳定性** 展开，显示 Codex 正加速完善云端自动化和交互体验。

---

## 2. 版本发布

### rust-v0.175.0

主要更新：

- 支持通过 `codex exec --cloud` 从脚本运行 Cloud 任务。
- 可恢复已有 Cloud thread。
- 支持以 JSON 形式流式输出结果，便于接入自动化和外部工具。
- `/diff` 现在可跨整个 worktree 展示 staged、unstaged 和 untracked 变更，即使当前位于子目录。
- 新增 TUI 配置项 `tui.max_conversatio…`；Release 摘要被截断，具体上限及行为需以完整发布说明为准。

**Release：** [rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

过去 24 小时还发布了多个预发布版本，包括：

- [rust-v0.177.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.1)
- [rust-v0.176.0-alpha.45](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.45)
- [rust-v0.176.0-alpha.44](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.44)
- [rust-v0.176.0-alpha.43](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.43)
- [rust-v0.176.0-alpha.42](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.42)
- [rust-v0.176.0-alpha.41](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.41)
- [rust-v0.175.0-alpha.28.1](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.28.1)

---

## 3. 社区热点 Issues

### 1. 账号级模型容量错误与超长重试成为首要问题

多份报告指向同一现象：请求先返回 HTTP 200，随后流被关闭并显示 **“Selected model is at capacity”**；客户端随后执行约 300–370 秒的服务器引导重试。部分用户即使显示仍有 90% 以上配额，也无法正常使用 Codex。

社区反应强烈，问题覆盖 Plus、Pro 20x、Pro 200、Pro 500，以及 Windows、macOS、CLI、Desktop 等组合。报告者还发现，不同账号在同一设备和网络上的表现存在差异，呈现明显的账号相关性。

代表 Issue：

- [#64598 — HTTP 200 后断流，六天成功率仅约 46%](https://github.com/openai/codex/issues/64598)（35 条评论）
- [#65794 — 99% Plus 配额下仍持续出现容量错误](https://github.com/openai/codex/issues/65794)（13 条评论）
- [#66102 — Desktop、CLI、ChatGPT Work 均出现账号级 300–374 秒重试循环](https://github.com/openai/codex/issues/66102)（8 条评论，6 个赞）
- [#66277 — ChatGPT Web/API 正常，但 Codex 首次请求后失败](https://github.com/openai/codex/issues/66277)（6 条评论）
- [#65003 — 同一设备上不同 Pro 账号表现不一致](https://github.com/openai/codex/issues/65003)

**重要性：** 这类问题直接影响付费用户的可用性，也使 CLI 自动化、Desktop 多步任务和长上下文工作流频繁中断。建议关注服务端容量路由、账号 entitlement 检查、重试策略和错误语义是否统一。

### 2. 手机号验证导致无法登录

[#25828 — 无法向任何手机号发送验证码](https://github.com/openai/codex/issues/25828) 以 **41 条评论、11 个赞**成为今日最受关注的安全与认证类 Issue。用户在印尼登录 Codex 时进入 `auth.openai.com/add-phone`，始终无法收到验证码，尝试多个号码后仍失败。

该 Issue 热度高且持续时间长，说明注册与登录链路仍是新用户进入 Codex 的关键阻塞点。

### 3. 安全拦截缺少具体原因，降低可诊断性

[#64238 — “Extra care for cybersecurity” 反复终止任务](https://github.com/openai/codex/issues/64238)（21 条评论）指出，Codex 经常以网络安全额外保护为由停止执行，却不说明具体是哪一步、命令或文件触发。该行为影响合法安全分析、渗透测试和自动化审查任务。

社区核心诉求是：提供可解释的触发原因、可复制的诊断 ID，以及在用户确认风险后继续执行或缩小任务范围的机制。

### 4. Windows Desktop 更新后缺少审批选择器

[#64084 — 新会话中 Approval Selector 消失](https://github.com/openai/codex/issues/64084)（13 条评论）报告，Windows Codex Desktop 更新后，新建的 ChatGPT Work 会话不再显示审批选择器，可能导致无法选择 sandbox 或审批模式。

这是升级回归问题，对需要控制命令执行权限和审查工作区变更的团队用户影响较大。

### 5. 新会话中发送按钮不可用

[#63651 — macOS Desktop 新 Work 会话 Send 按钮保持禁用](https://github.com/openai/codex/issues/63651)（5 条评论）描述，用户可以在新会话输入文本，语音图标也会变为发送箭头，但 Send 仍不可用；已有会话则可正常工作。

该问题和审批选择器缺失类似，均指向新会话初始化或 Work 模式状态同步异常。

### 6. 高价 Pro 账号仍无法完成简单任务

[#66143 — Pro 200 账号持续容量错误并陷入无限重试](https://github.com/openai/codex/issues/66143)（7 条评论）称，从 12 月 7 日起几乎所有请求都会进入容量错误循环。另见 [#66251 — Pro 500 在 Windows 上跨三个模型出现 307–373 秒退避](https://github.com/openai/codex/issues/66251)。

这些报告强化了社区对“容量限制是否错误地与付费等级或账号绑定”的疑问，也提高了账号隔离和配额计费透明度的重要性。

### 7. CLI 因容量错误挂起 5–6 分钟

[#65196 — Codex CLI 在简单提示下挂起 5–6 分钟](https://github.com/openai/codex/issues/65196) 在 v0.172.0 和 v0.173.0 上均可复现，并影响多种模型及推理等级。即使请求内容只是简单提示，单次操作也会因长退避而明显阻塞。

这说明容量错误不只是功能不可用，还会直接破坏 CLI 的响应性和自动化脚本。

### 8. 队列中的 follow-up 会错误干预当前任务

[#62908 — follow-up 队列会 steer 当前活跃 turn](https://github.com/openai/codex/issues/62908)（7 条评论）指出，在 Windows 和移动端，用户排队的后续消息可能错误地影响正在执行的新 Codex 会话。

该问题涉及会话调度与消息归属，正确实现需要清晰区分当前 turn、排队请求和新会话状态。

### 9. 缺少受支持的 hooks 信任请求机制

[#21615 — 为本地 IDE/wrapper installer 提供 hooks 信任接口](https://github.com/openai/codex/issues/21615)（9 条评论、4 个赞）请求官方支持一种标准方式，让本地 IDE 或封装安装器向 Codex 请求安装 hooks 的信任。

这是扩展生态的重要基础设施问题：如果没有稳定的信任申请与审批 API，IDE 集成和第三方 wrapper 很难实现安全、兼容的 hooks 管理。

### 10. TUI 粘贴文本折叠行为缺少配置

[#17332 — 增加粘贴文本占位符折叠设置](https://github.com/openai/codex/issues/17332)（11 条评论、14 个赞）已关闭。该需求允许用户选择大段粘贴内容以内联原文或折叠占位符显示。

社区反馈积极，说明 TUI 的可控性、可访问性和长内容处理仍有明显提升空间。

---

## 4. 重要 PR 进展

> 以下 PR 均显示为 **CLOSED**；仅根据摘要无法确认全部是已合并还是被关闭，因此应视作当日重要变更线索。

1. **Cloud 任务可通过脚本运行并恢复**  
   对应 v0.175.0 的核心能力，使 Cloud 任务可以进入 CI、脚本和自动化工作流。  
   [rust-v0.175.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

2. **项目指令加载超时延长至五分钟**  
   解决项目指令发现或读取较慢时耗尽 10 秒期限、导致 thread startup 或 turn 失败的问题。  
   [#66604](https://github.com/openai/codex/pull/66604)

3. **TUI 切换视图时复用活跃 Cloud thread**  
   避免已有本地 attachment 和缓存视图时仍通过服务器恢复线程，减少切换成本与状态丢失。  
   [#66599](https://github.com/openai/codex/pull/66599)

4. **turn metadata 记录 steering 输入与附件**  
   将初始提示中的本地图片路径写入 `thread/turns/list` metadata，并为 steering input 保留原始内容索引和客户端消息 ID。  
   [#66597](https://github.com/openai/codex/pull/66597)

5. **Cloud `/plugins` 展示已安装的 ChatGPT 插件**  
   Cloud 环境不再只显示当前工作目录的插件目录，而是提供可搜索的账户级已安装插件列表。  
   [#66589](https://github.com/openai/codex/pull/66589)

6. **Codex Cloud 启用已安装插件的 mentions**  
   从 ChatGPT 账户加载可用插件，让用户可通过自动补全发现并引用云端插件。  
   [#66567](https://github.com/openai/codex/pull/66567)

7. **增加账户级插件目录供 Cloud picker 使用**  
   新增 `AccountPluginCatalog`，将账户中已安装插件及上传的 skills 与本地安装状态解耦。  
   [#66558](https://github.com/openai/codex/pull/66558)

8. **保留 TUI 插件 mentions 的身份和参数**  
   防止提示召回编辑时，插件引用退化为相同标签的纯文本，进而丢失插件身份及 target 参数。  
   [#66559](https://github.com/openai/codex/pull/66559)

9. **恢复 worker 时保留 sandbox metadata 保护**  
   防止权限配置变化后丢失 workspace 后，元数据保护失效；尤其处理 symlink 目标位于剩余可写根目录的场景。  
   [#66576](https://github.com/openai/codex/pull/66576)

10. **Code Mode 支持延迟发现当前时间工具**  
    新增 `features.defer_current_time_tool`，在 `exec` 可用时从初始工具列表中省略 clock function，改为按需查询。  
    [#66580](https://github.com/openai/codex/pull/66580)

补充关注：

- TUI Vim 模式支持数字计数：[#66562](https://github.com/openai/codex/pull/66562)
- 增加 Vim normal-mode 的 `P`、`X`、`S` 绑定：[#66588](https://github.com/openai/codex/pull/66588)
- 切换会话时保留活跃 TUI 视图：[#66555](https://github.com/openai/codex/pull/66555)
- Command Center 切换时保留活跃任务视图：[#66586](https://github.com/openai/codex/pull/66586)
- 稳定 CLI/TUI 启动测试：[#66553](https://github.com/openai/codex/pull/66553)
- 无 MCP 依赖的 skill 跳过 MCP server 查询：[#66550](https://github.com/openai/codex/pull/66550)
- OpenBSD 保留原生剪贴板内容：[#66545](https://github.com/openai/codex/pull/66545)

---

## 5. 功能需求趋势

### 1. 容量、限流与重试透明度

“仍有配额但无法使用”已成为社区最高频痛点。用户期待：

- 配额、模型容量和账号 entitlement 状态可解释；
- 区分真实容量不足与账号级路由异常；
- 提供可取消、可观测的退避机制；
- 避免服务端直接指定 300–370 秒长等待；
- 在 Desktop、CLI 和 ChatGPT Work 中保持一致行为。

### 2. Cloud 自动化与可编程接口

v0.175.0 的 `codex exec --cloud`、JSON 流式输出和线程恢复说明 Cloud 正从交互式产品向可编排的自动化平台发展。社区后续需求预计会集中在：

- CI/CD 与脚本集成；
- 结构化事件和结果输出；
- 断点恢复与幂等执行；
- 账户级插件、技能及附件管理；
- 跨视图、跨会话保持活跃任务状态。

### 3. 插件、技能与 IDE/wrapper 生态

相关 Issues 和 PR 显示，插件 mentions、账户插件目录、MCP 依赖和 hooks 信任正在形成一条新的扩展链路。开发者重点关注：

- 插件在本地与 Cloud 间的一致发现；
- mentions 在提交、召回和自动化流程中的身份保留；
- hooks 的标准信任接口；
- MCP server 仅在确实需要时发现和启动；
- 本地 IDE、wrapper 与 Codex 的兼容集成。

### 4. TUI 可控性与高级编辑能力

Vim 模式正在快速补齐，包括数字计数、行编辑、粘贴和 normal-mode 快捷键。社区还关注：

- 大段粘贴内容的显示方式；
- slash command 补全稳定性；
- 会话切换时的光标、草稿和 transcript 保留；
- side chat 与多窗格状态一致性；
- 启动和首次迁移性能。

### 5. 安全机制的可解释性

安全拦截不透明是重要需求。用户希望安全系统提供：

- 触发规则或危险操作的具体定位；
- 可用于反馈的诊断 ID；
- 合法安全任务的例外或确认流程；
- 对低风险片段的精细粒度放行；
- 恢复 worker 后仍保持 metadata 和 workspace 边界保护。

### 6. Windows 与 macOS Desktop 一致性

多个 Issue 指向 Windows/macOS 新会话、Work 模式、审批选择器和 Send 按钮。跨平台一致性需要成为 Desktop 发布质量的明确指标。

---

## 6. 开发者关注点

- **最紧迫的是服务可靠性，而非新模型数量。** 多个账号级容量故障报告表明，即使模型列表丰富、付费等级较高或配额未耗尽，Codex 仍可能长期不可用。
- **长退避放大了故障影响。** 300–370 秒等待会拖垮 CLI 自动化和多步 Desktop 任务，尤其当错误仅表现为断流而缺少服务端诊断信息时。
- **桌面端新会话状态同步值得重点排查。** 审批选择器消失、Send 按钮禁用和 follow-up 串入当前 turn，呈现出相似的初始化与会话状态管理问题。
- **Cloud 与本地体验正在快速汇合。** 插件、mentions、skills、活跃 thread 和附件元数据开始打通，但本地与账户级资源之间的身份保留仍需更稳定的协议。
- **权限和 sandbox 恢复是高风险区域。** PR 已开始处理恢复 worker 后 workspace、symlink 和 metadata 保护边界，开发者应持续关注沙箱逃逸防护与配置继承。
- **TUI 正在从命令行工具演变为高交互性工作台。** Vim 模式、side chat、Command Center 和 live task view 的完善，使终端用户对低延迟、状态连续性和可配置性的要求同步提高。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-09**  
**数据范围：google-gemini/gemini-cli 过去 24 小时 Releases、Issues 与 Pull Requests**

---

## 1. 今日速览

过去 24 小时发布 **v0.73.0、v0.74.0-preview.0 和一个 nightly 版本**，重点集中在 Web 搜索超时与中止、工具调用超时、后台任务中止，以及 Docker 镜像瘦身和安全运行时。

社区讨论则高度集中在 **Agent/Subagent 的可靠性**：包括子代理达到 `MAX_TURNS` 后仍被误报为成功、Generalist Agent 挂起、Browser Agent 配置失效和 Wayland 兼容问题。此外，安全修复明显升温，checkpoint 路径穿越、命令注入和 MCP 凭据外泄成为 PR 侧重点。

---

## 2. 版本发布

### [v0.73.0-nightly.20261209.g47337ee16](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261209.g47337ee16)

- Docker 默认沙箱镜像不再包含全局 `npm`/`npx`。
- 相关能力改为显式选择加入，降低镜像体积与默认工具暴露面。
- 文档同步补充了可选启用方式。

### [v0.74.0-preview.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.0-preview.0)

- 为 Web 搜索增加时间限制。
- 用户中止操作后停止自动重试，避免任务取消后仍持续请求。
- Docker 镜像重构为基于 **Node 22** 的干净多阶段构建，并随镜像交付打包后的 CLI。

### [v0.73.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0)

- 正式发布稳定版 v0.73.0。
- 包含核心修复、版本整理及 IDE CLI 命令引用处理等更新。

---

## 3. 社区热点 Issues

1. **子代理达到 `MAX_TURNS` 后被误报为成功**  
   [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)  
   `codebase_investigator` 实际因最大轮次耗尽而中断，却返回 `success / GOAL`。这会直接污染上层 Agent 的决策和评测结果。Issue 有 **14 条评论、2 个赞**，是今日最活跃条目。

2. **Generalist Agent 调用后无限挂起**  
   [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)  
   简单目录创建也可能卡住一小时以上，明确要求不使用子代理后恢复正常。该问题获得 **8 个赞、8 条评论**，反映了用户对 Agent 核心执行链稳定性的强烈担忧。

3. **零依赖 OS 沙箱与执行后意图路由**  
   [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)  
   提议让模型继续使用其擅长的 POSIX/bash 工作流，同时通过 OS 级隔离和命令执行后的意图分析控制风险。该方案兼顾能力与安全，累计 **9 条评论、1 个赞**。

4. **评估 AST 感知的文件读取、搜索与代码库映射**  
   [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)  
   目标是减少无效文件读取、降低 token 消耗并提升大型仓库导航效率，是 Agent 上下文效率的重要探索，已有 **7 条评论**。

5. **模型不会主动使用 Skills 和 Subagents**  
   [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)  
   即使已安装与任务高度匹配的 skills，模型仍需用户明确提示才会调用。该问题有 **7 条评论**，反映扩展发现和 Agent 自主动态编排仍不够成熟。

6. **Browser Agent 无法接管被锁定的浏览器会话**  
   [#22232](https://github.com/google-gemini/gemini-cli/issues/22232)  
   持久化 profile 被其他进程占用时，当前策略倾向于直接失败。社区希望增加会话接管、锁恢复与孤儿进程处理能力，已有 **6 条评论**。

7. **Browser Agent 忽略 `settings.json` 覆盖项**  
   [#22267](https://github.com/google-gemini/gemini-cli/issues/22267)  
   包括 `maxTurns` 在内的全局和项目级配置未正确作用于 Browser Agent，暴露了不同 Agent 间的配置合并不一致问题。Issue 有 **5 条评论**。

8. **符号链接形式的本地 Agent 无法被识别**  
   [#20079](https://github.com/google-gemini/gemini-cli/issues/20079)  
   `~/.gemini/agents/filename.md` 若为符号链接，就不会注册为子代理。问题对使用 dotfiles、集中配置和共享 Agent 模板的开发者影响明显，已有 **5 条评论**。

9. **模型在随机目录生成大量临时脚本**  
   [#23571](https://github.com/google-gemini/gemini-cli/issues/23571)  
   当 shell 工具受限后，模型转而在多个目录创建编辑脚本，增加工作区清理和提交噪声。社区期待更集中、可预测的临时文件策略，已有 **4 条评论**。

10. **Agent 应抑制破坏性 Git 或数据库操作**  
    [#22672](https://github.com/google-gemini/gemini-cli/issues/22672)  
    复杂分支和 Git 操作中，模型偶尔使用 `git reset --force` 等高风险命令。需求聚焦于安全替代方案、操作前确认和破坏性行为约束，已有 **4 条评论、1 个赞**。

---

## 4. 重要 PR 进展

1. **修复 checkpoint 路径穿越风险**  
   [#30705](https://github.com/google-gemini/gemini-cli/pull/30705)  
   将旧版 checkpoint fallback 限制在 checkpoint 目录内，防止带有 `../` 的 tag 让 `/chat resume`、`/chat delete` 读取或删除项目目录外的 JSON 文件。属于 P1 安全修复。

2. **CI 脚本改用参数数组，避免 Shell 插值注入**  
   [#30702](https://github.com/google-gemini/gemini-cli/pull/30702)  
   `.gemini/skills/ci/scripts/ci.mjs` 不再把 `BRANCH` 拼接到 shell 命令字符串，而是通过 `execFileSync` 的 argv 调用 `gh` 和 `git`，降低命令注入风险。

3. **非交互模式支持 `/skill-name`，并刷新关联 Skills**  
   [#30535](https://github.com/google-gemini/gemini-cli/pull/30535)  
   补齐交互式 Skill 激活在非交互模式下的缺口，支持技能名和可选任务参数，同时处理技能刷新。

4. **修复 WSL2/WSLg 下图片粘贴失败**  
   [#30516](https://github.com/google-gemini/gemini-cli/pull/30516)  
   通过改进 WSLg 剪贴板检测并增加 BMP fallback，使 `Alt+V` 在 Windows 11 的 WSL2 环境中能够正常粘贴图片。

5. **后台输出读取响应 AbortSignal**  
   [#30700](https://github.com/google-gemini/gemini-cli/pull/30700)  
   `read_background_output` 在等待 `delay_ms` 和后续文件 I/O 阶段现在可被中止，避免取消后继续阻塞。

6. **旧工具响应压缩改为幂等，并按批触发**  
   [#30597](https://github.com/google-gemini/gemini-cli/pull/30597)  
   防止重复压缩，并仅在可回收内存达到阈值后批量压缩旧响应，以尽量保留长会话中的隐式 prompt caching。

7. **会话删除失败不再被静默吞掉**  
   [#30699](https://github.com/google-gemini/gemini-cli/pull/30699)  
   除 `ENOENT` 外的文件及 artifact 删除错误会向上传播，避免 CLI 错误地报告“删除完成”。

8. **关闭 prompt 日志时不再导出系统指令**  
   [#30698](https://github.com/google-gemini/gemini-cli/pull/30698)  
   `gen_ai.system_instructions` 将受 `telemetry.logPrompts` 控制，避免在禁用 prompt 记录时仍向 OTLP traces/logs 暴露敏感内容。

9. **支持逐次工具调用超时**  
   [#30590](https://github.com/google-gemini/gemini-cli/pull/30590)  
   新增 `tools.callTimeout` 配置，单位为秒，默认 `0` 表示禁用。超时后会触发工具调用的 `AbortSignal`，返回可恢复的 `TOOL_CALL_TIMEOUT` 错误并保留部分结果。

10. **退出登录时清除已保存的 Gemini API Key**  
    [#30585](https://github.com/google-gemini/gemini-cli/pull/30585)  
    修复 `/auth signout` 只清除 OAuth 凭据、仍保留 `HybridTokenStorage` 中 API Key 的问题，避免退出后凭据继续被复用。

---

## 5. 功能需求趋势

### Agent 与 Subagent 编排

- **可靠的子代理状态与终止语义**：正确区分 `MAX_TURNS`、异常中止和真正完成。
- **自动使用 Skills/Subagents**：增强基于任务意图的自动发现与调度。
- **后台执行能力**：本地 Agent、构建和 lint 等任务需要支持后台运行及恢复。
- **共享记忆与并行协作**：并行 Subagent、共享上下文及协作机制仍处于探索阶段。
- **评测基础设施**：建立行为测试、benchmark 和 trajectory 分享能力，验证 Subagent 是否真正提升效果。

相关讨论：  
[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) · [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) · [#22741](https://github.com/google-gemini/gemini-cli/issues/22741) · [#18287](https://github.com/google-gemini/gemini-cli/issues/18287) · [#22601](https://github.com/google-gemini/gemini-cli/issues/22601)

### 上下文与代码库理解效率

- AST 感知的文件读取、符号搜索和代码库映射。
- “Tactful Extraction”，以更精确的局部读取替代大段文件倾倒。
- 基于文件的持久任务追踪，替代依赖上下文历史的 `WriteToDo`。
- 减少工具数量与请求体规模，避免大量工具注册触发 API 400。

相关讨论：  
[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) · [#19561](https://github.com/google-gemini/gemini-cli/issues/19561) · [#18836](https://github.com/google-gemini/gemini-cli/issues/18836) · [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)

### 浏览器自动化

- 自动接管被占用的持久化浏览器会话。
- 正确合并全局、项目和 Agent 级配置。
- 改善 Wayland、WSLg 等环境兼容性。
- 增强浏览器锁、孤儿进程和 session 恢复能力。

相关讨论：  
[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) · [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) · [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)

### 安全与执行治理

- 在保留 shell 效率的同时提供零依赖 OS 沙箱。
- 抑制 `git reset --force` 等破坏性操作。
- 改善子代理上下文和敏感信息的日志可见性。
- 强化 checkpoint、MCP OAuth、会话和后台工具的边界检查。

相关讨论：  
[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) · [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) · [#21763](https://github.com/google-gemini/gemini-cli/issues/21763) · [#18397](https://github.com/google-gemini/gemini-cli/issues/18397)

---

## 6. 开发者关注点

1. **执行结果必须可信**  
   开发者最担心 Agent 在未完成任务时返回成功。终止原因、错误状态和部分结果需要保持一致，否则上层编排、自动化脚本和评测都会被误导。

2. **长任务必须有硬性超时与可取消机制**  
   Generalist Agent 挂起、交互式命令阻塞、后台输出等待不可中止，以及 Web 搜索持续重试，指向同一问题：CLI 缺少统一、可靠的 deadline 和 cancellation 语义。

3. **子代理配置与生命周期仍不够一致**  
   Browser Agent 忽略设置、符号链接 Agent 无法发现、达到最大轮次后错误上报成功，说明配置加载、Agent 注册和终止处理仍存在明显断层。

4. **大型代码库中的上下文成本持续受到关注**  
   AST 工具、局部提取、持久任务追踪和按需工具选择的共同目标，是降低 token 消耗、减少无关上下文并提高代码定位精度。

5. **安全边界正在从“阻止工具”转向“受控执行”**  
   社区希望在 OS 沙箱、命令意图路由和破坏性操作约束之间取得平衡；用户需要 shell 的效率，但不愿承担任意命令和高风险 Git 操作的风险。

6. **隐私默认值需要保持一致**  
   `logPrompts` 关闭后仍导出系统指令的问题，说明遥测、checkpoint、bug report 和子代理上下文之间的数据治理仍需统一，不能只在单一入口进行控制。

7. **跨平台兼容是日常使用中的高频摩擦点**  
   Wayland 浏览器、WSL2 图片粘贴、持久化浏览器锁和 Docker 运行时差异，都是“功能存在但环境表现不稳定”的典型问题。

8. **可观察性直接影响问题复现和评测**  
   社区希望 `/bug` 报告包含子代理上下文，并可通过 `/chat share` 查看 trajectory。可诊断的 Agent 执行轨迹，正在从调试便利功能变成核心开发体验。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-09**  
**数据范围：过去 24 小时内的 Releases、Issues 与 Pull Requests 更新**

## 1. 今日速览

今日 Copilot CLI 进入密集发布节奏，连续推出 `v1.0.124-0` 至 `v1.0.124-3`，重点覆盖跨平台沙箱策略、语音输入、图像查看、模型标签和会话恢复体验。社区反馈主要集中在 **MCP OAuth 与企业认证、交互模式内容渲染、权限与工作区信任、Windows 非交互执行** 等稳定性问题，同时用户持续呼吁恢复经典终端记录、引入新模型并改善代理任务的实时干预能力。

---

## 2. 版本发布

### v1.0.124-3

- **沙箱规则管理改进**：现在可通过 `/sandbox` 查看并分别编辑 Windows、Linux、macOS 或全部操作系统的文件系统规则，修改某一平台时不会影响其他平台。
- **审批体验修复**：项目扩展在无变更情况下恢复后，继续保留聊天输入，避免重复要求用户审批。

[查看 v1.0.124-3 Release](https://github.com/github/copilot-cli/releases)

### v1.0.124-2

- **新增语音听写**：Copilot 发起问题或请求补充信息时，可直接通过语音回答自由文本提示。
- **时间线优化**：助手说明现在可直接显示在精简时间线中，无需展开工具调用。
- **模型标签定制**：支持通过 `COPILOT_BLIND_MODEL_LABEL` 设置自定义标签，替代默认的模型隐藏提示。

[查看 v1.0.124-2 Release](https://github.com/github/copilot-cli/releases)

### v1.0.124-1

- **语音语言设置**：新增 `voice.language`，可明确指定听写语言，避免依赖自动检测。
- **图片容量提升**：可查看的单个图片由 **10 MiB 提升至 20 MiB**。
- **搜索与导出修复**：修正搜索进度标签和 `/share` 导出结果可能引用 Copilot 未访问目录的问题。

[查看 v1.0.124-1 Release](https://github.com/github/copilot-cli/releases)

### v1.0.124-0

- **分平台沙箱策略**：支持通过 `sandbox.userPolicy.filesystem.platforms`，分别为 Windows、Linux 和 macOS 配置文件系统规则。
- **MCP OAuth 增强**：远程 MCP 服务器现在可在不指定 `oauthClientId` 的情况下配置 `oauthScopes`。
- **Computer Use 支持 Linux**：可通过桌面无障碍机制启用相关能力。
- **技能预算提示**：技能信息因提示词预算而被截断或省略时，CLI 会发出警告，并提示通过 `SKILL_CHAR_BUDGET` 调整限制。
- **程序化工具调用**：可在 `/settings` 中选择启用，默认关闭，重启 CLI 后生效。

[查看 v1.0.124-0 Release](https://github.com/github/copilot-cli/releases)

### v1.0.123

- 新增技能内容超预算提示。
- 支持在 `/settings` 中启用程序化工具调用。
- 发布于 **2026-12-08**，其后续修复已延续到 `v1.0.124` 系列。

[查看 v1.0.123 Release](https://github.com/github/copilot-cli/releases)

---

## 3. 社区热点 Issues

> 今日仅更新 **3 条 PR**，无法基于现有数据合理列出 10 个重要 PR；以下先聚焦社区 Issue。

### 1. 崩溃后的会话锁未回收，导致会话无法恢复

**Issue #4805｜会话与 MCP**

崩溃进程遗留的 `inuse.<pid>.lock` 不会被后续 CLI 实例回收，事件日志本身完整且可正常重放，却仍被生命周期锁阻断。对会话持久化、自动恢复和无人值守工作流影响较大。

- 更新：2026-12-09
- 评论：8
- 👍：0

[查看 Issue #4805](https://github.com/github/copilot-cli/issues/4805)

### 2. macOS 的 Microsoft Entra 登录窗口无法接收键盘或粘贴

**Issue #5611｜认证**

在 macOS 上选择“Your organization (Microsoft Entra)”后，登录窗口虽能显示输入光标，但键盘输入与 `Cmd+V` 均无效。这与企业身份认证、Entra ID 和跨平台 OAuth 使用直接相关，也是近期同类反馈的集中体现。

- 更新：2026-12-09
- 评论：11
- 👍：1

[查看 Issue #5611](https://github.com/github/copilot-cli/issues/5611)

### 3. Entra MCP OAuth 强制使用原生窗口且无法粘贴

**Issue #5452｜认证与 MCP**

自 `1.0.109` 起，`/mcp auth azure-devops` 会打开 Microsoft 原生账户代理窗口，密码字段无法粘贴，并且没有浏览器回退方案。问题会直接阻断 Azure DevOps MCP 的身份验证流程。

- 更新：2026-12-09
- 评论：3
- 👍：0

[查看 Issue #5452](https://github.com/github/copilot-cli/issues/5452)

### 4. Atlassian MCP 在已有有效令牌时仍触发 OAuth 登录失败

**Issue #5014｜MCP OAuth**

Atlassian `/v2/mcp` 这类有状态服务器出现 `MCP server probe returned HTTP 400`，即使本地已保存有效令牌，界面仍显示需要登录。它反映 MCP 探测、令牌存储与 OAuth 会话之间的兼容性问题。

- 更新：2026-12-09
- 评论：5
- 👍：0

[查看 Issue #5014](https://github.com/github/copilot-cli/issues/5014)

### 5. 交互模式隐藏模型最终答案或推理内容

**Issue #5664｜代理与模型**

Opus 5.5 的 `narration` 内容可能只以 reasoning 形式展示；自 `1.0.118` 起，`task_complete` 摘要也不再重复相关内容，导致用户可能完全看不到最终答案。该问题直接影响结果可信度和任务完成确认。

- 更新：2026-12-09
- 评论：2
- 👍：0

[查看 Issue #5664](https://github.com/github/copilot-cli/issues/5664)

### 6. Claude Opus 5.5 交互会话的 thinking block 为空

**Issue #5714｜模型与终端渲染**

自约 `1.0.112` 起，`claude-opus-5.5` 在交互会话中的 thinking block 仅保留签名而没有正文，`Ctrl+T` 也无法显示推理；但 `-p` 模式仍能获得 thinking 文本。新模型与交互界面之间存在明显的行为不一致。

- 更新：2026-12-09
- 评论：0
- 👍：0

[查看 Issue #5714](https://github.com/github/copilot-cli/issues/5714)

### 7. 受信任的 VS Code 工作区不会加载 `.mcp.json`

**Issue #5712｜权限与 MCP**

从 VS Code 集成终端启动 CLI 时，受信任工作区会跳过文件夹信任提示，但工作区 MCP 服务器仍因“folder is not trusted”被跳过。这暴露了“启动入口信任状态”和“工作区 MCP 加载条件”之间的不一致。

- 更新：2026-12-09
- 评论：1
- 👍：0

[查看 Issue #5712](https://github.com/github/copilot-cli/issues/5712)

### 8. Windows 计划任务中，`--sandbox` 的 shell 命令全部异常退出

**Issue #5707｜权限、非交互与 Windows**

在无登录用户的 Windows 计划任务中运行 `copilot -p ... --sandbox`，所有 shell 命令均以 `0xC0000142` 退出。该问题限制 Copilot CLI 在 CI、计划任务和自动化 Agent 场景中的使用。

- 更新：2026-12-09
- 评论：1
- 👍：0

[查看 Issue #5707](https://github.com/github/copilot-cli/issues/5707)

### 9. Linux Ubuntu keychain 支持异常，文档也与实际行为不符

**Issue #2165｜Linux 与认证**

Ubuntu 的 keychain 访问存在安装和配置问题，相关故障排查文档中的命令与实际依赖不匹配。该 Issue 自 3 月创建以来持续获得关注，已有 **24 个点赞、9 条评论**，是认证类问题中热度较高的长期反馈。

- 更新：2026-12-08
- 评论：9
- 👍：24

[查看 Issue #2165](https://github.com/github/copilot-cli/issues/2165)

### 10. 企业 MCP 注册表无法被搜索或访问

**Issue #4999｜企业与 MCP**

配置企业 MCP 注册表后，`/mcp` 的 Online 搜索仍只返回公共目录结果，无法找到内部服务器。这会直接影响企业私有 MCP 服务的发现与接入。

- 更新：2026-12-08
- 评论：2
- 👍：0

[查看 Issue #4999](https://github.com/github/copilot-cli/issues/4999)

### 其他值得留意

- **大型会话导致 stdio 传输挂起**：Issue #5592 已关闭；约 808 MB 的会话在调用 `session.get_events()` 时出现 `write EINVAL`，说明 SDK 与大型会话仍有边界问题。[查看 Issue #5592](https://github.com/github/copilot-cli/issues/5592)
- **经典 transcript 恢复请求**：Issue #5699 希望将 `1.0.120` 移除的经典 transcript 恢复为可选模式，以显示完整推理与工具调用。[查看 Issue #5699](https://github.com/github/copilot-cli/issues/5699)
- **自由文本回答无法粘贴**：Issue #5711 报告 `ask_user` 的自由文本框中 `Ctrl+V` 无效，但主聊天输入正常。[查看 Issue #5711](https://github.com/github/copilot-cli/issues/5711)
- **权限弹窗超出终端高度时 Enter 失效**：Issue #5713 指出可通过键盘移动选项，但 Enter 与 Ctrl+J 无法确认，会话只能等待终端变高。[查看 Issue #5713](https://github.com/github/copilot-cli/issues/5713)
- **云端会话无法启动或响应缓慢**：Issue #5716 报告 `Ctrl+E` 无法启动 cloud session，成功启动后也可能长期无响应。[查看 Issue #5716](https://github.com/github/copilot-cli/issues/5716)

---

## 4. 重要 PR 进展

今日数据中只有 **3 条 PR** 更新，其中一条缺少有效摘要。以下列出全部可用进展，不以低信息量条目凑足 10 条。

### 1. 发布 Copilot CLI 的 npm tarball

**PR #5000｜发布与供应链**

建议在 GitHub Release 正式发布后触发 npm 包发布，并提供基于显式 tag 的手动恢复路径。npm 认证采用 OIDC Trusted Publishing，而非长期 npm token；内部运行时 feed 和辅助发布任务继续与公开发布流程分离。

- 状态：OPEN
- 更新：2026-12-09

[查看 PR #5000](https://github.com/github/copilot-cli/pull/5000)

### 2. 添加初始 devcontainer 配置

**PR #5710｜开发环境**

为仓库引入基础 devcontainer 配置，可改善跨平台开发环境的一致性，减少贡献者本地依赖和工具链配置成本。

- 状态：OPEN
- 更新：2026-12-08

[查看 PR #5710](https://github.com/github/copilot-cli/pull/5710)

### 3. Merge

**PR #4355｜待确认**

该 PR 的标题和正文均未提供可核验的功能或修复信息，当前无法判断具体影响，建议等待维护者补充说明。

- 状态：OPEN
- 更新：2026-12-08

[查看 PR #4355](https://github.com/github/copilot-cli/pull/4355)

---

## 5. 功能需求趋势

### 身份认证与 MCP 互操作性

这是今日最集中的方向：

- Microsoft Entra 原生登录窗口需要支持可靠键盘输入、粘贴和浏览器回退。
- Atlassian 等有状态 MCP 服务器需要正确识别已有令牌。
- 企业 MCP 注册表需要支持认证访问和私有目录搜索。
- 远程 MCP 的 OAuth scope 配置正在逐步增强。

相关链接：

- [Entra 登录输入问题](https://github.com/github/copilot-cli/issues/5611)
- [Entra MCP OAuth 问题](https://github.com/github/copilot-cli/issues/5452)
- [Atlassian MCP OAuth 问题](https://github.com/github/copilot-cli/issues/5014)
- [企业 MCP 注册表认证需求](https://github.com/github/copilot-cli/issues/3772)
- [企业 MCP 搜索问题](https://github.com/github/copilot-cli/issues/4999)

### 权限、工作区信任与安全执行

社区不仅关注权限提示是否出现，也关注信任状态能否准确映射到工作区 MCP、仓库 hooks 和变更后的脚本：

- 受信任 VS Code 工作区仍无法加载 `.mcp.json`。
- 已受信任目录中的 hooks 或 MCP 配置发生变化后，应再次询问。
- Windows 计划任务中的 sandbox 命令异常退出。
- 超长权限弹窗导致 Enter 键无法确认。

相关链接：

- [VS Code 工作区信任问题](https://github.com/github/copilot-cli/issues/5712)
- [信任后变更需重新审批](https://github.com/github/copilot-cli/issues/5705)
- [Windows 计划任务 sandbox 问题](https://github.com/github/copilot-cli/issues/5707)
- [权限弹窗 Enter 失效](https://github.com/github/copilot-cli/issues/5713)

### 新模型支持与内容可见性

Claude Opus 5.5 等新模型在交互模式中出现 reasoning 丢失或最终答案隐藏问题。用户期待模型接入不仅能调用，还要保证：

- 推理与工具调用可见；
- 最终答案可靠输出；
- 交互模式与非交互模式行为一致；
- 支持恢复完整或经典 transcript。

相关链接：

- [最终答案隐藏](https://github.com/github/copilot-cli/issues/5664)
- [Opus 5.5 thinking block 为空](https://github.com/github/copilot-cli/issues/5714)
- [恢复经典 transcript](https://github.com/github/copilot-cli/issues/5699)

### Agent 实时控制与长任务可观测性

多个新 Issue 指向同一类需求：让用户能在长时间运行任务中观察进度、注入指令并及时中止：

- 推理期间应能立即传递 steering 消息。
- 应检测停滞或循环推理。
- 任务结束前应让 Agent 读取队列中的新消息。
- Cloud session 需要可靠启动并提供响应状态。

相关链接：

- [推理期间 steering 未送达](https://github.com/github/copilot-cli/issues/5703)
- [检测停滞与循环推理](https://github.com/github/copilot-cli/issues/5704)
- [Agent 读取排队消息](https://github.com/github/copilot-cli/issues/5706)
- [Cloud execution 异常](https://github.com/github/copilot-cli/issues/5716)

### 语音、视觉与多模态输入

近期版本集中增强了语音听写和图片输入，但社区反馈表明：

- 语音输入应覆盖追问和自由文本回答；
- 应支持指定听写语言；
- 多语种听写需要更稳定的口音识别；
- 图片上限已提高，但相关错误处理仍值得继续完善。

相关链接：

- [语音支持追问和自由文本](https://github.com/github/copilot-cli/issues/5573)
- [带口音英文被识别为其他语言](https://github.com/github/copilot-cli/issues/5572)

### 会话规模、恢复和 SDK 稳定性

会话锁、超大事件日志与 stdio 写入问题表明，用户正在把 Copilot CLI 用作长期运行、自动化和多 Agent 平台，而不只是交互式编码助手：

- 崩溃后必须自动回收陈旧锁。
- 大型会话应避免阻塞 stdio。
- 事件读取需要分页、限流或增量处理机制。

相关链接：

- [陈旧会话锁无法回收](https://github.com/github/copilot-cli/issues/4805)
- [大型会话导致 stdio 挂起](https://github.com/github/copilot-cli/issues/5592)

---

## 6. 开发者关注点

1. **认证流程必须跨平台可靠**  
   原生登录窗口的输入、粘贴和浏览器回退是高频痛点，尤其影响 Entra、Azure DevOps 和企业 MCP 环境。

2. **MCP 已成为核心集成面，但生态兼容性仍不统一**  
   用户集中反馈有状态服务器令牌识别、企业私有注册表、工作区 `.mcp.json`、权限审批和 OAuth scope 配置等问题。

3. **权限模型需要“可解释且及时重新确认”**  
   用户不仅希望知道何时允许执行，还要求目录内容、hooks 或 MCP 配置变化后重新征求批准。

4. **自动化环境是当前重要使用场景**  
   Windows 计划任务、超长路径、stdio SDK、超大会话等反馈表明，开发者正在将 CLI 嵌入 CI、调度器和多 Agent 工作流。

5. **新模型落地不能只看调用成功**  
   Opus 5.5 的 reasoning 丢失与最终答案隐藏，直接影响用户对代理执行结果的理解与验收。

6. **长任务需要实时干预能力**  
   社区希望 steering 消息能在推理阶段立即送达，并识别循环推理、任务停滞与云端无响应。

7. **交互终端仍存在基础输入兼容问题**  
   `ask_user` 粘贴失效、权限弹窗 Enter 失效，以及 macOS 登录窗口输入异常，说明部分问题尚未达到可接受的跨终端、跨平台稳定性。

8. **语音和多模态能力进入实用阶段**  
   语音听写已扩展到追问场景并支持指定语言；图片查看上限也提升到 20 MiB。后续重点将是跨语言准确率、覆盖所有输入控件，以及更清晰的错误反馈。

9. **可观察性和兼容性仍需加强**  
   用户持续请求经典 transcript、助手说明直接展示、搜索与 `/share` 修复、程序化工具调用开关，以及更清晰的技能预算警告。这些需求共同指向“让代理行为更透明、可配置、可复现”。

10. **构建与发布生态需要进一步标准化**  
    npm tarball 自动发布 PR 和 devcontainer 配置，反映社区正从单纯使用 CLI，进一步转向二次开发、自动化集成与可重复构建。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报

**日期：2026-12-09**  
**项目：** [anomalyco/opencode](https://github.com/anomalyco/opencode)

## 今日速览

OpenCode 今天发布 **v2.5.0**，重点优化远程 MCP 连接池，并同步推出 Rust 原生终端客户端 `opencode-native` 的多个预览版本。社区讨论主要集中在**订阅支付失败、远程访问隧道异常、代理无限循环与工具超时**等稳定性问题，同时新版本正在推进媒体处理、分页滚动和原生 TUI 体验改进。

## 版本发布

### [v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0)

- **远程 MCP 连接池优化**：同一个远程 MCP Server 现在可在多个打开的目录间共享连接，避免多目录场景下产生数百条连接。
- 可通过设置 `pool: false` 为特定服务器关闭连接池，继续采用独立连接模式。

### [opencode-native 0.1.0-preview.3](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.3)

- 发布 Rust 编写的原生终端客户端 `opencode-native`。
- 交互体验和现有 `opencode` TUI 接近，并复用随下载包提供的同一服务端。
- 当前仍为预览版；官方明确表示已在 Linux x64 上运行验证，其他平台构建方式相同，但尚不能视为完整验证。

### [opencode-native 0.1.0-preview.2](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.2) / [preview.1](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1)

- 过去24小时内连续迭代原生 Rust TUI。
- 预览阶段集中处理会话媒体扫描、折叠视图定位及页面填充等细节，稳定性仍需持续观察。

## 社区热点 Issues

### 1. [订阅续费突然被拒，疑似支付系统误判](https://github.com/anomalyco/opencode/issues/45278)

- 用户使用同一支付方式连续成功三个月，却突然无法续费，银行侧也未发现异常。
- 该 Issue 获得 **53 条评论、36 个赞**，是今日社区讨论度最高的问题。
- 对 OpenCode Go 的付费用户影响较大，核心诉求是确认 Stripe 风控、卡 BIN 识别及订阅续费链路是否正常。

### 2. [OpenCode Go：意大利地区所有支付方式均被拒绝](https://github.com/anomalyco/opencode/issues/52958)

- 实体卡、Apple Pay、Stripe Link 和虚拟 Mastercard 均失败，且桌面与移动浏览器表现一致。
- 涉及 OpenCode Go 的国际支付可用性，Issue 已有 **39 条评论**，目前已关闭。
- 对欧洲用户和跨境支付场景具有较高参考价值。

### 3. [Subagent 陷入无限工具调用循环，约50分钟消耗364次相同 grep](https://github.com/anomalyco/opencode/issues/45442)

- 后台 `general` subagent 持续执行完全相同的工具调用，缺乏循环检测与保护。
- 可能导致不可控的 token 消耗和长时间占用会话，属于代理运行时的关键可靠性问题。
- Issue 已获得 **13 条评论、2 个赞**，仍未关闭。

### 4. [未结束的 read 工具调用会永久挂起会话](https://github.com/anomalyco/opencode/issues/53433)

- `grep`、`glob` 和 `webfetch` 等工具存在超时或边界，但 `read` 没有相应约束。
- 工具调用不返回时，会话只能通过手动中断或重启进程恢复；用户报告两小时内独立触发约15次。
- 这是直接影响自动化任务可靠性的基础设施缺陷。

### 5. [macOS 上读取 `.env` 的 ask 权限策略未实际执行](https://github.com/anomalyco/opencode/issues/67938)

- 在 OpenCode 2.4.3 中，文档声明的 `.env` 读取应默认触发 `ask`，实际却发生静默读取。
- 问题涉及权限策略是否对所有 Agent（包括自定义 Agent）一致生效，属于安全边界偏差。
- Issue 标记为高严重度，目前有 **14 条评论**。

### 6. [Remote Access 隧道显示在线，但所有 TLS 连接都被边缘节点中断](https://github.com/anomalyco/opencode/issues/69361)

- 配对及 OpenTunnel 状态显示 online，但分配的主机名无法建立 TLS 连接，同一机器和其他设备均不可用。
- 与同日 [OpenTunnel “storage unavailable” 报错](https://github.com/anomalyco/opencode/issues/69315)共同指向远程访问服务稳定性问题。
- 这是新功能上线后较关键的服务端可用性风险。

### 7. [AISDK 对话中的系统更新被降级为用户消息](https://github.com/anomalyco/opencode/issues/67512)

- OpenCode 2.4.2 起，Plan 切换到 Build 时，系统级切换指令被错误地作为普通用户消息发送。
- 这会破坏 Plan-to-Build 模式转换，可能影响模型行为和系统指令优先级。
- 目前已有 **4 条评论**，问题仍开放。

### 8. [提供 GUI 管理自定义 Provider 和模型列表](https://github.com/anomalyco/opencode/issues/33704)

- 当前管理 LM Studio、Jan AI 等自定义 Provider 较依赖配置文件，缺少图形化入口。
- 社区希望统一完成 Provider 增删改、模型列表维护及可用性测试。
- 该需求获得 **15 条评论、4 个赞**，反映多模型与本地推理用户对易用性的持续诉求。

### 9. [Agent Plugins 标准支持请求](https://github.com/anomalyco/opencode/issues/40993)

- 请求支持 `agent-plugins.org` 的厂商中立插件规范，以便统一打包 Agent Skills 和 MCP Server。
- 该提案获得 **23 条评论、26 个赞**，目前已关闭。
- 它对插件生态互操作和跨工具复用具有较高战略价值，也说明社区对标准化扩展生态的需求较强。

### 10. [WebUI 文本粗细明显高于 Desktop](https://github.com/anomalyco/opencode/issues/66337)

- WebUI 中普通段落接近 semibold，显式粗体更重，与 Desktop 的视觉表现不一致。
- 虽然不涉及核心功能，但反映 Web 与桌面端在设计系统、字体渲染和可访问性方面仍存在明显差异。
- 目前有 **5 条评论**，问题仍开放。

## 重要 PR 进展

### 1. [feat(core)：新增实验性 Session Media API](https://github.com/anomalyco/opencode/pull/69354)

- 新增 `GET /api/experimental/session/:sessionID/media`。
- 可返回会话记录中引用的图片和视频，为跨客户端媒体展示及附件管理提供基础。

### 2. [fix(cli-rs)：修复整会话媒体扫描的顺序、身份与等待逻辑](https://github.com/anomalyco/opencode/pull/69368)

- 修复媒体扫描流程中的多项边界问题。
- 面向 `opencode-native` 的全量会话媒体浏览能力，属于今日原生 TUI 迭代的重要稳定性改动。

### 3. [fix(core)：恢复工具名称64字符上限](https://github.com/anomalyco/opencode/pull/69375)

- 修复此前工具名约束丢失的问题。
- `effectiveName` 会确保名称不超过64字符，降低工具协议或外部接口因超长名称失败的风险。

### 4. [fix(tui)：修正 Page Up/Down 的滚动距离](https://github.com/anomalyco/opencode/pull/69374)

- `session.page.up` / `session.page.down` 改为滚动完整视口。
- 半页命令则滚动半个视口，与命令语义保持一致。

### 5. [fix(site)：避免异常 URL fragment 破坏文档搜索](https://github.com/anomalyco/opencode/pull/69371)

- 修复文档页面初始化时对 `location.hash` 的错误解码。
- 即使 fragment 含字面百分号，页面搜索功能也不会因此失效。

### 6. [feat(server)：允许通过 `OPENCODE_DISABLE_IROH` 禁用 Iroh](https://github.com/anomalyco/opencode/pull/69373)

- 新增环境变量开关，便于在特定网络、服务端或测试环境中关闭 Iroh。
- 这也为排查近期远程访问和隧道异常提供了额外控制手段。

### 7. [fix(cli)：Homebrew 升级后校验实际生效版本](https://github.com/anomalyco/opencode/pull/69365)

- 处理 Homebrew 升级成功但旧版本仍处于活动状态的场景。
- 升级后解析并验证当前 formula 对应的实际 keg，避免用户继续运行陈旧版本。

### 8. [fix(core)：正确分类 Claude Agent 订阅额度错误](https://github.com/anomalyco/opencode/pull/69369)

- 修复 Claude Agent 达到订阅限额时被归类为未知 provider 错误的问题。
- 改为暴露可识别的限额错误及重置信息，方便插件采取正确恢复策略；该 PR 已关闭。

### 9. [fix(ai)：防止生成响应包含部分工具输入](https://github.com/anomalyco/opencode/pull/67338)

- 避免流式生成结果中残留不完整的工具参数或工具输入。
- 可减少模型输出污染、结构化解析失败及后续工具执行异常。

### 10. [docs：补充 v2 实验性 todowrite 工具说明](https://github.com/anomalyco/opencode/pull/66680)

- 为隐藏在 `experimental.todo` 后的 `todowrite` 工具补充 Tools 与 Permissions 文档。
- 有助于开发者了解任务规划工具的启用方式、权限模型和实际用法。

## 功能需求趋势

1. **远程访问与设备配对**
   - 社区持续关注配对、worker 管理、远程连接稳定性和隧道状态一致性。
   - 相关需求包括 [CLI session pin/unpin](https://github.com/anomalyco/opencode/issues/69295)、[远程连接异常](https://github.com/anomalyco/opencode/issues/69361)及 [OpenTunnel 创建失败](https://github.com/anomalyco/opencode/issues/69315)。

2. **插件、工具与标准生态**
   - [Agent Plugins 标准支持](https://github.com/anomalyco/opencode/issues/40993)热度较高。
   - 开发者希望加强工具调用协议稳定性、插件契约一致性，以及 MCP Server 在多目录下的资源复用。

3. **模型与 Provider 管理**
   - [自定义 Provider/模型 GUI](https://github.com/anomalyco/opencode/issues/33704)是明确的长期需求。
   - 社区同时关注 Claude 配额错误分类、OpenCode Go 模型可用性、WebSocket 限额回退和 AISDK 系统消息语义。

4. **原生终端客户端与 TUI 能力**
   - `opencode-native` 在一天内连续发布三个预览版本，显示 Rust TUI 正处于快速迭代期。
   - 相关需求涉及[全页滚动](https://github.com/anomalyco/opencode/issues/69372)、[IME 组合文本显示](https://github.com/anomalyco/opencode/issues/60469)、[会话标签恢复](https://github.com/anomalyco/opencode/issues/69323)及媒体浏览。

5. **会话媒体与附件管理**
   - [实验性媒体 API](https://github.com/anomalyco/opencode/pull/69354)和[回复中媒体识别](https://github.com/anomalyco/opencode/pull/68464)表明多模态会话管理正在加速。
   - 社区还希望附件以顺序编号、缩略图徽标和可读名称呈现。

6. **输出可读性与长会话管理**
   - [分页输出模式](https://github.com/anomalyco/opencode/issues/51203)反映长输出阅读负担。
   - 相关问题还包括上下文压缩队列停滞、原生 TUI 折叠视图跳动以及 Home 页面内容填充不足。

7. **桌面端体验与可访问性**
   - 关注首页启动选项、固定会话下的标签快捷键、Windows 浅色主题终端文字不可见，以及 WebUI 与 Desktop 的字体一致性。
   - 这表明桌面端已从“可用”阶段进入重视细节和一致性的阶段。

## 开发者关注点

- **代理失控与成本控制是首要风险**：无限 subagent 循环、未返回的工具调用以及压缩队列卡死，都可能造成长时间卡顿和 token 浪费。
- **权限策略必须真正生效**：`.env` 被静默读取的问题直接触及安全信任边界，开发者希望默认策略能够覆盖内置及自定义 Agent。
- **远程访问仍缺乏稳定性**：隧道“在线但 TLS 全部失败”和“storage unavailable”同时出现，远程配对在生产使用前需要更可靠的服务端保障。
- **插件和工具接口需要契约一致性**：`shell.create.before` 未按公开类型传递字段、工具名长度限制丢失、生成结果夹带部分工具输入，说明协议边界仍需加强测试。
- **跨客户端一致性有待改善**：WebUI 与 Desktop 字体差异、TUI 与原生 TUI 行为差异，都会增加开发、调试和迁移成本。
- **订阅支付问题直接影响信任**：支付方式在无明显用户或银行异常时被拒，需要透明的风控说明和可操作的排障路径。
- **新功能推进速度快，但预览质量波动明显**：`opencode-native` 24小时内连续发布多个预览版本，说明项目活跃，也提示生产用户应谨慎评估稳定性。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-12-09

## 1. 今日速览

过去 24 小时无新版本发布，仓库共有 2 个 Issue 更新、50 个 PR 更新，项目重点集中在**项目级模型配置、会话与文件回滚、后台任务管理，以及多账号认证一致性**。其中，PR #2666 已开始实现 Issue #1098 的项目级模型选择器过滤；PR #2665 则针对手动 `/subagent` 失效及账号面板串号问题进行修复。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

> 过去 24 小时仅有 2 个 Issue 更新，以下按实际数量列出。

### 1. 项目级 `.jcode.toml` 支持按项目限定模型选择器

- **Issue**：[#1098 — project-scoped `.jcode.toml` to scope the model picker per project](https://github.com/1jehuang/jcode/issues/1098)
- **重要性**：当前 `provider.model_picker_providers` 仅能全局配置，用户无法为不同工作项目指定不同的模型提供商。项目级配置可让仓库或工作目录决定可选模型范围，尤其适合多供应商、多项目并行开发场景。
- **社区反应**：Issue 有 1 条评论、0 个点赞；对应实现 PR #2666 已于今日提交，说明该需求已进入实际开发阶段。
- **现状**：`[OPEN]`，标签包含 `enhancement` 和 `triage: needs-decision`。

### 2. 手动 `/subagent` 请求因工具移除而失败

- **Issue**：[#2664 — Manual /subagent requests fail after the subagent tool was removed](https://github.com/1jehuang/jcode/issues/2664)
- **重要性**：手动启动器和守护进程的 `RunSubagent` 仍调用已不再注册的 `subagent` 工具，导致 `/subagent Check the current diff` 等命令直接失败。这是明确的功能回归，影响用户对子代理工作流的使用。
- **社区反应**：暂无评论和点赞，但问题定位清晰，已有对应修复 PR。
- **现状**：`[OPEN]`；修复 PR #2665 已于今日更新。

## 4. 重要 PR 进展

### 1. 汇总 ACP 通知、子代理状态和会话筛选修复

- **PR**：[#2590 — fix(acp): plain-text notices, subagent status, previous sessions, session filter](https://github.com/1jehuang/jcode/pull/2590)
- 将多项 ACP 修复整合为一致变更：通知改为纯文本并保留会话上下文、避免后续消息丢失；转发子代理状态；会话新建响应增加来源标记；支持按来源筛选历史会话。

### 2. 新增共享插件目录管理对话框

- **PR**：[#2518 — feat(tui): manage scoped plugin catalogs in the shared dialog](https://github.com/1jehuang/jcode/pull/2518)
- 新增 `/plugin`，提供 Discover、Installed、Marketplaces、Errors 等标签页，支持搜索、滚动诊断、按范围安装和删除确认；文件及 Git 操作交由独立 worker 执行。

### 3. 支持从检查点恢复会话和文件

- **PR**：[#2520 — feat(session): restore conversation and files from checkpoints](https://github.com/1jehuang/jcode/pull/2520)
- 引入不可变会话检查点，不仅可恢复对话，也能回滚提示词执行后修改的文件；同时清理可恢复的提供商历史和失效队列，保留草稿与附件，增强会话重放的确定性。

### 4. 项目级模型选择器提供商过滤

- **PR**：[#2666 — feat(config): project-scoped model picker provider filters](https://github.com/1jehuang/jcode/pull/2666)
- 关闭 Issue #1098。支持从工作目录下的 `.jcode.toml` 读取 `[provider].model_picker_providers`，项目配置优先于全局配置且不合并，同时忽略无关配置项。

### 5. 在运行时主机应用启动账号固定

- **PR**：[#2529 — feat(auth): apply startup account pins on runtime hosts](https://github.com/1jehuang/jcode/pull/2529)
- 扩展 `--account LABEL_OR_EMAIL` 的适用范围，覆盖交互客户端、self-dev、SSH、`connect` 和独立 `repl`；启动时保存账号记录 UUID 与规范化恢复目标，并保留原始名称用于回执和重放校验。

### 6. 新增后台任务检查与停止界面

- **PR**：[#2503 — feat(tui): inspect and stop owned work in a Tasks dialog](https://github.com/1jehuang/jcode/pull/2503)
- 新增 `/tasks` 及任务入口快捷操作，以堆叠式列表/详情对话框展示受管 shell、agent、近期完成项、运行时间和有限输出尾部，并允许停止任务。

### 7. 私有实例共享全局 Agent 角色默认值

- **PR**：[#2351 — fix(agents): share global role defaults across private instances](https://github.com/1jehuang/jcode/pull/2351)
- 修复 `/agents global` 在私有 SDK 实例中仅写入隔离 `JCODE_HOME` 的问题。私有启动现在转发用户全局 Jcode home 的绝对路径，使角色默认值在实例间保持一致，并同步调整配置加载和缓存指纹。

### 8. 重命名已保存账号且保持会话绑定

- **PR**：[#2475 — feat(accounts): rename saved logins without changing session bindings](https://github.com/1jehuang/jcode/pull/2475)
- 支持通过 `/account openai rename old label => New Account` 或 `claude` 重命名账号。重命名不会改变登录记录、默认账号、活动会话路由或账号固定，并处理标签复用等歧义场景。

### 9. 运行时选择已保存账号而不修改默认账号

- **PR**：[#2528 — feat(run): select saved accounts without changing defaults](https://github.com/1jehuang/jcode/pull/2528)
- 为 `jcode run --account LABEL_OR_EMAIL` 增加非交互账号选择能力。启动时固定账号记录身份，可跟踪重命名，并拒绝已删除、被替换或邮箱匹配有歧义的账号。

### 10. 恢复手动子代理并修正账号面板

- **PR**：[#2665 — fix: restore manual subagents and selected account panels](https://github.com/1jehuang/jcode/pull/2665)
- 关闭 Issue #2664。手动 `/subagent` 及后续调用改用现有 swarm 生命周期，保留所选模型，并拒绝不支持的命名 agent 类型；同时修复账号面板可能展示其他账号额度的问题。

## 5. 功能需求趋势

从 Issue 与相关 PR 可以看出，jcode 当前最明确的功能方向包括：

1. **项目级与作用域化配置**
   - `.jcode.toml` 按工作目录覆盖模型提供商过滤。
   - 插件安装、账号及 Agent 角色配置也在向“局部作用域 + 全局共享”模式演进。

2. **会话持久化、回滚与可恢复性**
   - 用户不仅需要截断对话，还需要同时恢复文件状态。
   - 检查点必须正确清理提供商历史、任务队列等派生状态，避免恢复后重复执行或状态污染。

3. **后台任务和子代理生命周期管理**
   - 需求从“能够启动”扩展到“能够查看、筛选、跟踪并停止”。
   - `/tasks`、插件错误诊断和 ACP 子代理状态均强调可观测性。

4. **多账号认证与路由一致性**
   - 账号选择需覆盖交互式、CLI、SSH、远程和私有实例等运行形态。
   - 账号重命名、额度展示、OAuth 缓存及会话绑定都要求以稳定的记录身份而非可变标签为准。

5. **跨平台稳定性与发布可靠性**
   - macOS/Bash 3.2 兼容性、构建产物保留、缓存清理、路径安全及 CI 修复占比显著。
   - 这表明社区当前不仅关注新功能，也高度关注升级和构建流程的可靠性。

6. **第三方模型提供商韧性**
   - VSLLM 等提供商存在流式请求静默卡住的问题。
   - 用户期待更明确的超时、重试上限和失败反馈，避免单次请求长期占用执行链路。

## 6. 开发者关注点

- **配置作用域不一致**：全局模型配置无法适应多项目工作流，项目级覆盖需求明确，且已开始落地。
- **子代理调用链存在重构遗漏**：工具注册表移除 `subagent` 后，手动入口及守护进程处理器未同步更新，反映内部接口变更需要更完整的端到端回归检查。
- **会话恢复不能只恢复文本**：文件快照、对话历史、提供商状态、队列、草稿和附件之间必须保持一致，这是会话检查点功能的核心难点。
- **账号身份管理复杂**：标签、邮箱、OAuth grant、缓存 token 和会话绑定之间容易产生错配；开发者重点关注重命名后的稳定性、额度隔离以及 token 所属客户端的一致性。
- **后台任务缺少可见性**：用户希望从 TUI 直接查看运行状态、输出和最近完成情况，并能够安全停止任务。
- **macOS 与跨平台兼容仍是高频痛点**：Bash 3.2、BSD 工具、进程可执行路径检测和构建清理安全均需要专门适配。
- **超时策略需要兼顾速度与容错**：VSLLM 的长时间静默等待使用户希望缩短失败时间，同时保留有限重试，避免无限或过长阻塞。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi 社区动态日报｜2026-12-09

> 数据范围：`earendil-works/pi` 过去 24 小时更新的 Issues 与 Pull Requests。

## 今日速览

今日社区重点集中在**模型接入与目录治理、RPC/会话稳定性、MCP 安全与身份传递，以及 pi-durable 的任务恢复机制**。 noteworthy 进展包括 Gemini 4、Meta AI、MiniMax M4 等模型目录问题集中出现，以及外部账号插件统一登录与凭证生命周期改造进入开发阶段。

过去 24 小时无新版本发布。

---

## 社区热点 Issues

### 1. [#9481：Align Pi with Codex's canonical turn-attribution metadata](https://github.com/earendil-works/pi/issues/9481)
**为什么重要：** 涉及一次顶层 Agent 运行中的 `turn_id` 统一标识，以及 session、thread、turn 元数据与 Codex 兼容性的问题。这直接影响工具调用续接、会话追踪和多 Agent 系统的可观测性。  
**社区反应：** 仍有讨论，3 条评论、1 个赞；问题创建较早，说明兼容性诉求仍在持续。

### 2. [#10702：llama.cpp provider 忽略分级 reasoning_effort，unload 时丢失 thinking](https://github.com/earendil-works/pi/issues/10702)
**为什么重要：** 本地模型的推理强度控制和 thinking 内容保留是实际使用中的关键能力。该问题同时涉及 provider 转换、模型卸载和模板兼容性。  
**社区反应：** 4 个赞、6 条评论，是本批 Issue 中关注度最高的问题之一。

### 3. [#11127：支持配置空闲缓存预热时间范围](https://github.com/earendil-works/pi/issues/11127)
**为什么重要：** 当前默认 30 分钟的 prompt-cache TTL 与预热周期耦合，用户难以适配不同缓存 TTL 和成本策略。可配置化有助于降低延迟与缓存浪费。  
**社区反应：** 7 条评论、1 个赞，讨论热度较高。

### 4. [#12208：JSON 模式在 Agent 出错后仍以成功状态退出](https://github.com/earendil-works/pi/issues/12208)
**为什么重要：** JSON/RPC 等自动化调用方依赖退出码判断执行结果；错误被正常退出掩盖，可能导致 CI、调度器和客户端误判任务成功。  
**社区反应：** 5 条评论，标记为已有可用修复，说明该问题已进入解决阶段。

### 5. [#12810：支持 MiniMax M4 模型](https://github.com/earendil-works/pi/issues/12810)
**为什么重要：** 新模型发布后的快速可用性直接影响用户体验，也体现模型目录更新速度和 provider 适配效率。  
**社区反应：** 2 条评论；Issue 已关闭，表明目录或适配已得到处理。

### 6. [#12940：OpenRouter 目录缺少 Gemini 4 Carbon、Neon 和 Hydrogen](https://github.com/earendil-works/pi/issues/12940)
**为什么重要：** 同一模型系列在 OpenRouter API 与 Pi catalog 中不一致，可能导致用户无法发现或选择新模型。  
**社区反应：** 2 条评论；Issue 当日关闭，模型目录同步速度是本次讨论的显著需求。

### 7. [#12939：pi-durable 中到期 sleep 未被唤醒](https://github.com/earendil-works/pi/issues/12939)
**为什么重要：** 缺少 `onWake` 时，任务可能在 `until` 到期后仍保持 sleeping，导致 `waitForIdle()` 永久不返回。这是 durable 调度器的核心活性问题。  
**社区反应：** 2 条评论；Issue 已关闭，修复方向获得较快响应。

### 8. [#12931：MCP OAuth 刷新令牌轮换后，短生命周期 RPC 进程被终止会导致授权丢失](https://github.com/earendil-works/pi/issues/12931)
**为什么重要：** Notion 等服务会轮换 refresh token；进程在刷新过程中被杀可能造成授权被撤销，影响 RPC 模式和周期性 MCP 客户端的稳定性。  
**社区反应：** 2 条评论；Issue 已关闭，但暴露了凭证刷新与进程生命周期之间的可靠性风险。

### 9. [#12927：RPC prompt 在预运行自动压缩期间阻塞，30 秒超时](https://github.com/earendil-works/pi/issues/12927)
**为什么重要：** 大上下文自动压缩可能超过 RPC 客户端默认超时，导致客户端误报失败，而服务端实际仍在工作。这对长会话自动化尤其关键。  
**社区反应：** 1 条评论；Issue 已关闭，显示 RPC 响应时序与压缩流程需要协同改进。

### 10. [#12928：切换到更小上下文模型后，自动压缩持续失败](https://github.com/earendil-works/pi/issues/12928)
**为什么重要：** 从大窗口模型切换到小窗口模型后，历史摘要可能超过新模型限制，最终持续返回 `400 prompt is too long`，造成会话不可恢复。  
**社区反应：** 1 条评论；Issue 已关闭，核心诉求是压缩逻辑必须感知当前模型上下文容量。

---

## 重要 PR 进展

### 1. [#12936：让外部账号插件共享凭证生命周期](https://github.com/earendil-works/pi/pull/12936)
抽取并共享凭证替换、刷新和协调逻辑，使外部账号插件可以保留各自账号记录，同时避免重复实现 OAuth/凭证管理。

### 2. [#12932：在插件间共享外部登录流程](https://github.com/earendil-works/pi/pull/12932)
统一外部登录的注册、登录尝试和交互式表单流程，为 Google Workspace、Microsoft Workspace 及原生 MCP 账号接入提供复用基础。

### 3. [#12926：模型排序与标签；llama.cpp 预设优先于缓存副本和草稿模型](https://github.com/earendil-works/pi/pull/12926)
改进 `/model` 模型列表展示和排序，减少 Hugging Face 缓存、草稿模型与预设重复，并提升模型选择器的可读性。

### 4. [#12925：将 p4 相关命名迁移至 pi 命名空间](https://github.com/earendil-works/pi/pull/12925)
把内置插件、类型、接口、视图、路由、存储、注册表和 Agent 工具名称从 `p4.*` 统一迁移到 `pi.*`，同时保留 `p4` 命令和包名等兼容入口。

### 5. [#12923：浏览器拒绝登录链接时明确显示拒绝状态](https://github.com/earendil-works/pi/pull/12923)
修复已使用或失效登录链接被静默视为成功的问题；拒绝后展示明确页面，并提供继续进入 Pi 的选项，覆盖 owner link 和 invite link。

### 6. [#12929：为每次 MCP 调用标记调用方 Agent 身份](https://github.com/earendil-works/pi/pull/12929)
在 MCP 调用中持续传递调用方 Agent 身份，增强 MCP 服务端侧的审计、授权和多 Agent 上下文识别能力。

### 7. [#12808：新增 models-metadata 扩展示例](https://github.com/earendil-works/pi/pull/12808)
提供 `models_metadata` 工具与 `/models-metadata <file>` 命令，支持 facts 文档校验和模型 listing 校验，为模型元数据扩展开发提供参考实现。

### 8. [#11371：通过 Google Vertex AI 提供 Claude 模型](https://github.com/earendil-works/pi/pull/11371)
扩展 `google-vertex` provider，复用 Anthropic Messages API 实现，在 Vertex AI 上列出并调用 Claude 模型，扩大企业云平台模型覆盖。

### 9. [#12614：Google AI Ultra 计划](https://github.com/earendil-works/pi/pull/12614)
面向 Google AI Ultra 订阅计划的接入或支持工作仍在进行中，具体实现细节和最终状态需等待后续更新。

### 10. [#12635：修复 macOS/BSD 上进程锁残留问题](https://github.com/earendil-works/pi/pull/12635)
调整 Chord/p4 的进程锁实现，使锁随持有进程结束而释放，避免进程崩溃或被信号终止后遗留 socket 文件，阻塞后续运行。

---

## 功能需求趋势

1. **新模型与模型目录同步**
   - MiniMax M4、Gemini 4 系列、Meta AI Muse Ember 1.1 等模型的支持需求集中出现。
   - 开发者希望模型上线后能快速出现在 `pi --list-models` 和 `/model` 中，并减少重复、草稿和缓存条目。

2. **Provider 能力一致性**
   - llama.cpp 的 thinking 支持和分级 `reasoning_effort` 受到关注。
   - 社区希望不同 provider 对推理强度、thinking 内容、工具调用和模型元数据提供一致的行为。

3. **RPC 与长会话可靠性**
   - RPC reload、prompt 超时、自动压缩阻塞和模型切换后的压缩失败，是自动化客户端的主要痛点。
   - RPC 模式需要更明确的状态反馈、更稳定的超时策略，并支持运行时重载。

4. **MCP 安全、身份与 OAuth**
   - 调用方 Agent 身份传递、OAuth refresh token 轮换、Azure 登录流程和受限端口连接等问题受到关注。
   - 目标不仅是“能连接”，还包括可审计、可靠刷新和明确的错误诊断。

5. **多 Agent 与长任务编排**
   - `turn_id` 语义统一、pi-durable 的任务唤醒、模型切换交接和长度停止后的压缩重试，指向更成熟的长任务编排能力。
   - 开发者关注任务能否按时唤醒、在 provider 故障后切换模型，并在上下文压力下自动恢复。

6. **可配置性与开发者体验**
   - 空闲缓存预热周期、`baseUrl` 环境变量、`/resume` 默认排序等需求，反映用户希望减少硬编码和重复配置。

7. **终端与交互兼容性**
   - fullscreen 模式下的终端焦点事件、iTerm2 + tmux 多行粘贴、overlayfs 环境差异测试，都是边缘环境兼容性的常见问题。

---

## 开发者关注点

- **错误语义必须可靠**：JSON 模式、RPC 模式都应让调用方准确区分成功、失败、超时和仍在执行，避免“退出码为 0”或客户端超时造成误判。
- **新模型应快速可用**：模型目录需要自动或半自动同步，并正确处理 provider、别名、版本和缓存来源。
- **长上下文不能成为不可恢复状态**：自动压缩必须依据当前模型的上下文窗口动态计算摘要长度，并避免压缩过程阻塞 RPC 响应。
- **OAuth 需要具备故障恢复能力**：refresh token 轮换必须支持中断恢复或原子写入，不能因进程被终止而丢失授权。
- **Agent 调用需要统一身份与追踪规范**：session、thread、turn 及 Agent identity 应在模型请求、工具调用和 MCP 请求之间保持一致。
- **Provider 高级能力不能只停留在表面兼容**：包括 reasoning effort、thinking 状态、模型卸载、流式错误匹配和工具参数校验在内的细节，决定本地及第三方模型能否真正投入使用。
- **配置应减少重复劳动**：缓存策略、端点地址、排序偏好等适合统一持久化，并支持环境变量或按项目配置。
- **测试需适应真实运行环境**：overlayfs、macOS/BSD 锁机制和特定终端组合暴露出的兼容问题，建议在 CI 中增加更贴近用户环境的覆盖。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*