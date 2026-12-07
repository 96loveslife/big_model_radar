# AI CLI 工具社区动态日报 2026-12-07

> 生成时间: 2026-12-07 07:21 UTC | 覆盖工具: 8 个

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

**观察日期：2026-12-07**

## 1. 生态全景

当前 AI CLI 正从“聊天式代码助手”转向可持续运行的多 Agent 开发平台，核心竞争维度已扩展为 **会话管理、上下文压缩、MCP 生命周期、权限治理和跨平台稳定性**。各项目今日均暴露出一类共同问题：工具可以调用，但**失败、完成、取消和重试缺乏可信且一致的语义**。同时，Windows、Linux、Wayland、终端渲染和移动端权限等非核心体验，正在成为实际落地的瓶颈。

社区需求也明显从“增加功能”转向“保证确定性”——包括明确项目隔离、状态可恢复、配置可热更新、工具调用可审计，以及错误时不得误报成功。整体来看，Claude Code、Codex 和 Gemini CLI 处于功能与平台化扩张期；OpenCode、pi、jcode 更聚焦开放扩展、上下文编排和 CLI 精细化；Copilot CLI 则强调 GitHub 生态整合与企业工作流一致性。

---

## 2. 各工具活跃度对比

> Issue、PR 数按摘要中可明确识别的当日更新项统计；部分日报仅提供热点或重要条目，因此适合用于相对活跃度判断，不等同于仓库全部新增数量。

| 工具 | 今日 Issues | 今日 PR | Release 情况 | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 至少 10 个热点 Issue，另有多个需求 Issue | 0 | 无新 Release | 社区讨论量高，问题覆盖面广 |
| **OpenAI Codex** | 至少 10 个热点 Issue | 16 个更新 PR，均为 CLOSED | 7 个 Rust alpha 预发布版 | 最高频工程迭代，发布节奏激进 |
| **Gemini CLI** | 至少 10 个热点 Issue | 至少 10 个重要 PR | 1 个 Nightly | 功能扩张快，安全与 Subagent 并重 |
| **GitHub Copilot CLI** | 11 个更新 Issue，其中 10 个有技术内容 | 0 | 无新 Release | 聚焦模型兼容、认证与终端可靠性 |
| **OpenCode** | 至少 10 个热点 Issue | 至少 10 个重要 PR | 无新 Release | 修复密度高，围绕 v2 稳定性集中收敛 |
| **jcode** | 至少 10 个热点 Issue | 至少 10 个重要 PR | 无新 Release | 活跃且修复吞吐快，重视 ACP 与 TUI |
| **pi** | 至少 10 个热点 Issue | 至少 9 个重要 PR | 无新 Release | 扩展生态与长任务可靠性并进 |
| **Kimi Code CLI** | 0 | 0 | 无 | 当日无活动，暂无法判断整体活跃度 |

### 活跃度解读

- **发布活跃度最高：Codex**。24 小时内连续发布 7 个 alpha，说明核心分支和发布流水线处于高速实验状态。
- **工程质量最集中：OpenCode、jcode、pi**。三者都有较高密度的缺陷修复 PR，重点覆盖会话恢复、进程取消、TUI、扩展 API 和上下文压缩。
- **社区议题最广泛：Claude Code**。热点从 Chrome、Desktop、iOS、Windows 延伸到 MCP、Skills、计费和长期指令遵循。
- **企业集成导向明显：Copilot CLI**。热点更集中于认证、模型路由、工具 Schema、ACP 会话一致性和 GitHub/后台 Agent 工作流。
- **Kimi Code CLI** 当日无活动，数据不足以判断其项目成熟度或真实用户规模。

---

## 3. 共同关注的功能方向

### 3.1 MCP 从“能连接”走向“可配置、可热更新、可观察”

这是覆盖面最广的共同方向：

- **Claude Code**：需要 CLI 动态启停 MCP、工具 Schema 自动刷新、服务重启后重新监听并遵守 `ttlMs`，同时解决 GitHub App 授权与定时任务工具注入不一致。
- **Gemini CLI**：MCP 刷新时保留服务器超时配置，工具过多时动态裁剪工具范围；社区还要求自动发现 Skills 与 Subagents。
- **Copilot CLI**：`/skills reload` 后发现、加载和展示状态不一致，Skill 超出预算时缺少结构化警告。
- **jcode**：希望通过 `/mcp` 交互开关 Server，并将状态持久化到 `~/.jcode/mcp.json`。
- **OpenCode、pi**：MCP 生命周期、OAuth 凭据和工具扩展能力同样构成核心扩展基础。

**共同诉求：**MCP 配置应具备统一生命周期，包括发现、启用、刷新、超时、认证、预算、错误传播和状态事件。

### 3.2 会话隔离、恢复与项目边界

- **Codex**：VS Code 聊天需要按 workspace/project 隔离，这是当日热度最高的需求。
- **OpenCode**：HTTP 413 后会话无法恢复、跨项目上下文压缩、TUI 撤销导致消息不可逆丢失。
- **pi**：新会话偶发忽略扩展注册的默认 Provider/Model，影响会话可复现性。
- **Copilot CLI**：ACP 与非 ACP 模式生成不同标题，跨入口会话追踪不一致。
- **jcode**：原生会话、外部 transcript 和 Swarm 状态需要保持正确归属。
- **Claude Code**：长时 Agent 任务的长期指令、记忆和会话状态持续性不足。

**共同诉求：**会话不仅需要保存聊天文本，还应绑定项目、模型、入口、线程身份、工具状态和恢复点。

### 3.3 上下文压缩与 Token 成本治理

- **Claude Code**：Skills 启动时完整加载、Max Plan 用量异常增长 3–5 倍，均指向上下文与计费可观测性问题。
- **Gemini CLI**：提出 AST 感知的文件读取、搜索和代码库映射，以减少整文件倾倒和无效 Token。
- **OpenCode**：子代理首次响应前被误压缩、压缩跨模型形成无限循环、大文件读取后压缩失败。
- **pi**：摘要模型与 thinking level 可配置，循环保护和重试副作用成为重点。
- **jcode**：Swarm Agent 应继承当前会话模型，记忆 sidecar 也应遵循当前 Provider。

**共同诉求：**压缩必须可解释、可配置、可恢复，并避免因错误估算造成任务提示丢失或无限循环。

### 3.4 权限、安全与仓库级治理

- **Codex**：推进权限请求工具化、设置应用前可编辑，并提出仓库治理成为 Agent 原生能力。
- **Gemini CLI**：加强零依赖 OS 沙箱、破坏性 Git/数据库操作防护，并让安全检查尊重可信 YOLO 模式。
- **Claude Code**：移动端权限通知缺少 Approve，Windows MSIX 文件系统虚拟化影响工具安装。
- **OpenCode**：Patch 审批期间可能静默覆盖外部修改，属于数据安全问题。
- **pi**：`beforeRequest` Hook 不能真正阻止请求，削弱审批和策略拦截能力。

**共同诉求：**权限体系需要同时满足可发现、可编辑、可阻断、可审计，并在 CLI、Desktop、IDE 和远程入口间保持一致。

### 3.5 终端与跨平台体验成为实际采用瓶颈

- **Codex**：TUI 主题切换后输入不可读、Sixel resize 擦除文本、WSL 尺寸检测异常。
- **Gemini CLI**：Browser Agent 在 Wayland 失败。
- **Copilot CLI**：ANSI 序列跨 PTY 块泄漏、滚动位置被新输出强制拉回底部、Windows 历史输入卡死。
- **pi**：Unicode 宽度、Tab、软硬换行、复制可执行代码、原生 scrollback 均有专项问题。
- **jcode**：TUI HUD 跳动闪烁、Windows 键盘布局下 Ctrl 快捷键识别错误。
- **Claude Code**：Linux Snap、iOS、Chrome 和 Windows MSIX 均有回归。

**共同诉求：**终端 Agent 必须按真实终端环境设计，不能只验证标准 Linux/macOS 交互环境。

### 3.6 Agent 完成状态必须可信

- **Gemini CLI**：达到 `MAX_TURNS` 仍报告 `success/GOAL`。
- **Codex**：模型提前停止、SDK 将致命错误误报为空 turn、`review` 失败后进程不退出。
- **OpenCode**：`opencode run` 响应结束后不退出，压缩可导致原任务丢失。
- **Copilot CLI**：`task` 先返回 Agent 已启动，随后因非法模型立即失败。
- **pi**：自动重试可能重复执行已计费的托管工具调用。

**共同诉求：**完成、失败、中断、超时和重试必须拥有稳定、可区分、可供 SDK 与编排系统消费的状态契约。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 主要目标用户 | 技术路线与差异化 |
|---|---|---|---|
| **Claude Code** | MCP、Skills、浏览器、Desktop/移动远程控制、长任务 | 深度使用 Claude、需要扩展与远程 Agent 的开发者 | 生态与工具集成强，但跨平台权限、会话和配置一致性仍是主要负担 |
| **OpenAI Codex** | IDE、TUI、Cloud 任务、权限工具化、仓库治理 | OpenAI 生态用户、IDE/CI 重度用户、多项目开发者 | 云端与本地任务融合明显；当前发布激进，Windows 与终端稳定性欠债较多 |
| **Gemini CLI** | Subagent、Browser Agent、AST 工具、安全沙箱、Headless/ACP | Google/Gemini 用户、自动化与多 Agent 开发者 | 原生工具链和多 Agent 能力强，但终止状态、配置传播和工具数量上限需加强 |
| **Copilot CLI** | GitHub、后台 Agent、ACP、Skills、模型路由 | GitHub 用户、企业开发者、IDE/自动化集成方 | 与 GitHub 工作流结合紧密；重点在跨模型兼容和企业入口语义统一 |
| **OpenCode** | 开放扩展、v2 服务端、子代理、桌面连接、上下文压缩 | 重视可定制性、多服务器和自托管能力的开发者 | 架构激进、迭代密集；当前主要任务是修复 v2 迁移带来的稳定性与数据安全问题 |
| **jcode** | ACP、Swarm、多模型 Provider、TUI、后台进程 | 需要 IDE/客户端集成、多 Agent 调度和精细 CLI 体验的开发者 | 工程质量提升明显，ACP 和进程生命周期投入突出；生态规模仍弱于头部项目 |
| **pi** | 扩展 API、模型 Provider、TUI、摘要、多模态、长任务 | 重视终端定制、脚本化、模型兼容和可扩展架构的个人开发者 | 扩展系统灵活，强调本地模型、工具和 UI 可编程；规模化性能和重试安全是短板 |
| **Kimi Code CLI** | 当日无足够动态可判断 | 暂无法判断 | 当日无 Issues、PR 或 Release 数据，不宜作横向功能判断 |

### 定位差异总结

- **企业生态整合**：Copilot CLI、Codex 更强。
- **多 Agent 与 Subagent 编排**：Gemini CLI、OpenCode、jcode 更突出。
- **Claude 专属扩展深度**：Claude Code 更强，尤其是 Skills、MCP、浏览器和移动 Remote Control。
- **终端可编程性**：pi、OpenCode、jcode 更激进。
- **云端任务统一**：Codex 的本地/Cloud TUI 方向最明确。
- **开放性与自托管**：OpenCode 和 pi 更符合开发者自定义需求。

---

## 5. 社区热度与成熟度

### 社区热度

1. **Codex**  
   当日 7 个预发布版本、16 个更新 PR；VS Code 工作区隔离 Issue 获 **151 赞、68 评论**。兼具发布活跃度、讨论热度和工程吞吐。

2. **Claude Code**  
   Amazon 全域误拦截 Issue 获 **184 赞、156 评论**，Max Plan 异常消耗获 **59 评论**。问题影响面广，但多集中在体验回归和生态一致性。

3. **OpenCode**  
   “恢复前台子代理执行”获 **41 评论、17 赞**；多个 PR 直接修复上下文压缩、413 恢复、审批覆盖和 OAuth 错误传播。社区目标明确，修复响应较快。

4. **Gemini CLI**  
   Subagent 终止状态误报为 P1；当日 Nightly 发布并有多项安全、Headless、MCP 和 ACP 修复。功能热度高，但错误语义仍有明显债务。

5. **pi**  
   音频/视频 RPC、模型注册漂移、重复工具调用和 TUI 复制问题均获较多讨论；扩展能力丰富，技术讨论密度较高。

6. **jcode**  
   MCP 开关、主题、`@file` 补全、Provider 行为均有 9–15 条评论；大量高讨论 Issue 已关闭，显示维护吞吐较快。

7. **Copilot CLI**  
   Ubuntu keychain 获 **23 赞、8 评论**，其余热点多为新近模型兼容和后台 Agent 问题，整体更新量低于其他活跃项目。

### 成熟度判断

- **成熟度最高、同时回归风险明显**：Codex、Claude Code。功能广、用户规模大，但跨平台和状态管理复杂度也随之上升。
- **快速迭代与工程收敛阶段**：Gemini CLI、OpenCode、jcode、pi。近期 PR 数量高，重点已从单纯加功能转向修状态、生命周期和协议一致性。
- **相对成熟但受新模型冲击**：Copilot CLI。整体结构较稳，但 Gemini 4 Neon 等模型接入暴露 Schema 兼容问题。
- **数据不足**：Kimi Code CLI；当日无活动，不能据此判断低成熟度。

---

## 6. 值得关注的趋势信号

### 信号一：Agent 工具链进入“状态机可靠性”阶段

行业重点正从“Agent 能否调用工具”转向：

- 是否真正完成；
- 是否因轮次耗尽而中断；
- 是否在失败后被误报为成功；
- 重试是否会产生重复费用或副作用；
- 审批或 Hook 是否真的能阻止动作。

**参考价值：**构建 Agent 产品时，应优先设计统一的任务状态、错误类型、幂等键、重试策略和副作用恢复机制，而不是仅依赖自然语言判断。

### 信号二：上下文压缩正在成为 Agent 可靠性的核心基础设施

多个项目同时出现首次响应前误压缩、摘要丢失任务、跨模型压缩循环、Skills 全文加载等问题。压缩已不只是省 Token 功能，而是决定长任务能否闭环的核心机制。

**参考价值：**需要把任务提示、关键决策、未完成事项与普通历史分层保存；压缩过程应可观测、可回滚，并为压缩模型、thinking level 和触发阈值提供独立配置。

### 信号三：MCP 与 Skills 正从插件机制演变为运行时操作系统

工具定义刷新、TTL、OAuth、预算、配置热更新和工具裁剪已成为共同议题。随着工具数量增加，单纯“全部塞进上下文”已不可持续。

**参考价值：**MCP/Skill 管理应具备类似包管理器和运行时服务的能力：版本、依赖、权限、超时、Schema 版本、预算、失效和可观测性缺一不可。

### 信号四：会话隔离将成为 IDE 插件的基础竞争力

Codex 的工作区隔离需求获得最高热度，OpenCode、pi、Copilot CLI、jcode 也分别暴露会话身份、恢复、标题和模型路由不一致的问题。

**参考价值：**多项目并行开发场景中，聊天历史、凭据、模型配置和工具权限都应按 workspace/project 建立明确边界，避免上下文串线和数据泄露。

### 信号五：权限系统需要从二元开关升级为可编排控制面

社区期望同时具备：

- 展示即将执行的具体内容；
- 一键批准或拒绝；
- 在应用设置前修改；
- 仓库级规则；
- Hook 强制阻断；
- 审计和自动化通知。

**参考价值：**CLI、IDE、Desktop 和移动端应共享同一权限协议，不应各自实现独立的审批逻辑。

### 信号六：Windows 与 Linux 桌面环境成为新的测试债务中心

Codex Windows 更新路径失效、Claude Code Windows MSIX/Snap/iOS 回归、Gemini Wayland 失败、Copilot Windows 输入卡死、jcode 进程树清理等，说明终端与桌面端的非理想运行环境已成为主要故障来源。

**参考价值：**AI CLI 的发布门禁应覆盖自动更新、安装迁移、Unicode 键盘布局、Wayland、Snap/MSIX、PTY 分块、终端 resize 和多显示器，而不只是标准 Linux/macOS 环境。

### 信号七：多模型生态要求协议级兼容测试

Gemini 4 Neon 的 `additionalProperties` 异常、Codex 模型列表与服务层级不一致、pi 的 llama.cpp reasoning 映射问题，都说明“模型可被选中”不代表“工具调用可用”。

**参考价值：**应针对嵌套对象、动态属性、枚举标签、数组对象、thinking/reasoning 参数和工具结果格式建立跨 Provider 的契约测试矩阵。

### 信号八：开放扩展正在成为差异化核心，但也会放大治理成本

OpenCode、pi、jcode 和 Claude Code 都在加强插件、Provider、Editor、Footer、Skill、Subagent 与 MCP 扩展。扩展提升了可塑性，也带来模型注册漂移、默认配置覆盖、OAuth 凭据破坏和工具数量超限。

**参考价值：**扩展系统需要优先定义稳定契约：注册时机、优先级、作用域、继承规则、卸载语义、错误传播和预算控制。

---

## 决策建议

- **追求完整企业开发生态**：优先评估 Codex 与 Copilot CLI，并重点验证 Windows、权限治理及多项目隔离。
- **深度使用 Claude 并需要 MCP/Skills/远程控制**：Claude Code 能力最完整，但需建立回归测试并关注上下文计费。
- **构建多 Agent 或 Subagent 编排**：Gemini CLI、OpenCode、jcode 更值得跟踪，同时必须验收终止状态和错误传播。
- **重视终端定制、开放扩展和本地模型**：pi 与 OpenCode 更契合，但需重点验证规模化性能、重试安全和上下文压缩。
- **无论选择哪款工具，建议统一落实五项验收**：任务状态可信、项目级会话隔离、压缩可恢复、权限可阻断、跨平台回归自动化。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据截止：2026-12-07  
> 注：所给 PR 数据中的评论数均为 `undefined`、点赞数均为 0，因此以下 PR 排名主要依据**问题影响面、持续更新活跃度、功能代表性及关联 Issue 的社区关注度**，不等同于严格评论数排行。

## 1. 热门 Skills 排行

### 1. mcp-builder

- **PR**：[fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers](https://github.com/anthropics/skills/pull/1742)
- **功能**：帮助 Claude Code 创建、调试和配置 MCP 服务；本 PR 适配 MCP 2.x，将 `streamablehttp_client` 更新为 `streamable_http_client`，并通过 `create_mcp_http_client` / `http_client` 配置自定义请求头。
- **社区热点**：
  - MCP SDK 升级兼容性；
  - 自定义鉴权与企业代理接入；
  - 修复后能否保持现有连接脚本向后兼容。
- **状态**：**Open**
- **判断**：属于高优先级基础能力修复。若上游 MCP 2.x 已成为主流，该 PR 很可能因影响面广而加速合并。

### 2. skill-creator

- **PRs**：
  - [修复触发评测、Windows 及运行时失败](https://github.com/anthropics/skills/pull/1298)
  - [支持直接执行 package_skill.py](https://github.com/anthropics/skills/pull/1681)
  - [正确解析 YAML frontmatter 标量](https://github.com/anthropics/skills/pull/1997)
- **功能**：生成、校验、打包和评测 Skills，优化触发描述与元数据。
- **社区热点**：
  - `run_eval.py` 触发率为 0 的系统性误判；
  - 多 worker 并发时 UUID 串扰、命令探测竞争；
  - Windows 兼容性和 subprocess 失败处理；
  - YAML 解析与实际 `SKILL.md` 语义不一致。
- **状态**：三个 PR 均为 **Open**
- **判断**：`skill-creator` 是整个生态的质量基础设施。目前的问题直接影响 Skill 的触发率、可移植性和评测可信度，属于近期最值得优先落地的方向。

### 3. webapp-testing

- **PRs**：
  - [避免 with_server.py 使用 shell=True](https://github.com/anthropics/skills/pull/1980)
  - [正确报告 textarea 和 select 元素](https://github.com/anthropics/skills/pull/1976)
- **功能**：启动 Web 应用、执行交互测试、检查 DOM 和元素状态，并验证浏览器端行为。
- **社区热点**：
  - `shell=True` 导致命令注入风险；
  - 不同 HTML 元素的状态报告准确性；
  - 浏览器自动化中的安全性、兼容性和结果可验证性。
- **状态**：两个 PR 均为 **Open**
- **判断**：社区诉求已从“能否测试网页”转向“测试过程是否安全、结果是否可信”。安全修复尤其可能优先合并。

### 4. docx

- **PRs**：
  - [超时后正确报错并验证修订标记](https://github.com/anthropics/skills/pull/1792)
  - [检测孤立批注](https://github.com/anthropics/skills/pull/1734)
- **功能**：创建、修改、审阅和验证 Word 文档，包括修订接受、批注处理及 LibreOffice 转换。
- **社区热点**：
  - LibreOffice 超时不能被误报为成功；
  - 成功结果必须通过输出文件复核；
  - 批注、修订标记和孤立 XML 节点的清理。
- **状态**：两个 PR 均为 **Open**
- **判断**：文档类 Skill 的核心痛点不是生成内容，而是“操作成功”的可靠验证。该方向具有明确、可测试的验收标准，落地概率较高。

### 5. xlsx

- **PR**：[解析工作表级 defined names 与 external link 别名](https://github.com/anthropics/skills/pull/2019)
- **功能**：创建和修改 Excel 文件，执行公式重算，并检查外部链接风险。
- **社区热点**：
  - 工作表级命名范围和别名导致外部链接漏检；
  - 公式重算及跨平台稳定性；
  - Windows 上 `AF_UNIX` 不可用引起崩溃。
- **状态**：PR 为 **Open**；相关 Windows 问题 [#1120](https://github.com/anthropics/skills/issues/1120) 仍为 **Open**
- **判断**：外部链接漏检会造成真实安全风险，而 Windows 崩溃影响使用覆盖率，均属于适合快速修复的高价值事项。

### 6. pptx

- **PR**：[拒绝 thumbnail.py 中小于 1 的 --cols 参数](https://github.com/anthropics/skills/pull/1975)
- **功能**：生成和编辑 PowerPoint，包括渲染缩略图与版式预览。
- **社区热点**：
  - 参数错误应在渲染前快速失败，而不是在 LibreOffice 阶段产生无关异常；
  - 更清晰的 CLI 校验和错误信息。
- **状态**：**Open**
- **判断**：单个修复范围较小，但可直接提升工具链可靠性，适合快速进入合并队列。

### 7. Notion 规格到实现工作流

- **PR**：[新增 notion-spec-to-implementation 与 quantitative-resume-auditor Skills](https://github.com/anthropics/skills/pull/1245)
- **功能**：
  - `notion-spec-to-implementation`：读取产品或技术规格，拆解为可执行的 Notion 任务、验收条件和进度跟踪；
  - `quantitative-resume-auditor`：对量化简历进行结构化审计。
- **社区热点**：
  - 从自然语言规格直接进入工程任务执行；
  - Notion 与 Claude Code 工作流集成；
  - 需求、任务、验收标准之间的可追踪性。
- **状态**：**Open**
- **判断**：与“需求到交付自动化”的社区趋势高度一致，但因同时加入两个 Skill，范围较大，合并节奏可能慢于单功能 PR。

### 8. md2video-audio

- **PR**：[新增 md2video-audio Skill](https://github.com/anthropics/skills/pull/1703)
- **功能**：将 Markdown 转换为演示幻灯片、配音和 MP4 视频，定位为零成本内容生产工作流。
- **社区热点**：
  - Markdown 到视频的一站式自动化；
  - 自然语音旁白及专业视觉效果；
  - 对外部工具、字体和媒体依赖的可复现性。
- **状态**：**Open**
- **判断**：展示类增长潜力较强，但需进一步关注输出质量、生成稳定性和依赖声明是否充分。

---

## 2. 社区需求趋势

### 2.1 企业级共享与组织治理

- **组织级共享**：[Enable org-wide skill sharing in Claude.ai](https://github.com/anthropics/skills/issues/228)
- **需求重点**：
  - 共享链接、统一 Skill 库；
  - 权限、发布流程和版本管理；
  - 减少通过 Slack/Teams 手工传递 `.skill` 文件。
- **趋势判断**：社区正在从“个人拥有 Skill”转向“团队可运营 Skill”。

### 2.2 安全、信任边界与供应链治理

- **信任边界问题**：[Community skills distributed under anthropic/ namespace enable trust boundary abuse](https://github.com/anthropics/skills/issues/492)
- **代理治理提案**：[Skill proposal: agent-governance](https://github.com/anthropics/skills/issues/412)
- **需求重点**：
  - 官方与社区 Skill 的清晰区分；
  - 命名空间、来源、签名和权限声明；
  - 审计轨迹、策略执行及风险评分。
- **趋势判断**：安全不再只是脚本漏洞修复，而是 Skill 分发和执行全链路的治理问题。

### 2.3 质量门禁、推理验证与交付校验

- **质量门禁提案**：[Reasoning Quality Gate Pipeline](https://github.com/anthropics/skills/issues/1385)
- **需求重点**：
  - 任务前校准；
  - 对抗式复核；
  - 交付前验证；
  - 区分“生成成功”和“结果正确”。
- **趋势判断**：社区希望通过专门 Skill 把最佳实践变成默认执行流程。

### 2.4 Agent 记忆与上下文管理

- **紧凑记忆提案**：[Proposing a second skill: compact-memory](https://github.com/anthropics/skills/issues/1329)
- **需求重点**：
  - 用紧凑符号表示长期 Agent 状态；
  - 降低记忆对上下文的占用；
  - 支持长任务中的持续规划与恢复。
- **趋势判断**：上下文成本正推动“记忆压缩、状态恢复”成为独立 Skill 类别。

### 2.5 可测试、可恢复的研发工作流

- **开发测试能力**：[webapp-testing 安全修复](https://github.com/anthropics/skills/pull/1980)
- **规格驱动执行**：[Notion Spec to Implementation](https://github.com/anthropics/skills/pull/1245)
- **需求重点**：
  - 从需求拆分、实现、测试到验收；
  - 浏览器和文档产物的自动验证；
  - 失败可诊断、结果可复核。
- **趋势判断**：社区期待的不再是单次代码生成，而是端到端研发流水线。

### 2.6 Skill 生命周期管理

- **Skill 消失问题**：[All my skills have disappeared](https://github.com/anthropics/skills/issues/62)
- **重复安装问题**：[document-skills and example-skills plugins install identical content](https://github.com/anthropics/skills/issues/189)
- **需求重点**：
  - 可靠安装、迁移、备份和恢复；
  - 插件内容去重；
  - 本地、同步目录与插件版本之间的一致性。
- **趋势判断**：用户已经进入规模化使用阶段，生命周期管理成为基础体验短板。

---

## 3. 高潜力待合并 Skills

以下 PR 均为 **Open**，且兼具较高社区影响或明确落地价值：

1. **[mcp-builder：适配 MCP 2.x 与自定义 HTTP headers](https://github.com/anthropics/skills/pull/1742)**  
   兼容性修复覆盖面广，直接影响 MCP 用户的连接与鉴权配置。

2. **[skill-creator：修复触发评测、Windows 与运行时失败](https://github.com/anthropics/skills/pull/1298)**  
   关联高热度 Issues [#556](https://github.com/anthropics/skills/issues/556) 和 [#1352](https://github.com/anthropics/skills/issues/1352)，修复评测可信度与跨平台问题。

3. **[webapp-testing：移除 shell=True](https://github.com/anthropics/skills/pull/1980)**  
   属于明确的安全漏洞修复，且改动集中，合并动机充分。

4. **[docx：超时正确报错并验证修订标记](https://github.com/anthropics/skills/pull/1792)**  
   验收标准明确，可防止文档工具“假成功”。

5. **[xlsx：识别工作表级 defined names 和外部链接别名](https://github.com/anthropics/skills/pull/2019)**  
   修复实际漏检，直接提升外部链接风险扫描的完整性。

6. **[skill-creator：直接执行 package_skill.py](https://github.com/anthropics/skills/pull/1681)**  
   改善安装、打包和日常使用体验，范围较小、收益直接。

7. **[skill-creator：正确解析 YAML frontmatter 标量](https://github.com/anthropics/skills/pull/1997)**  
   可避免描述、引号和转义字符被错误解析，影响评测与优化流程。

8. **[pptx：校验缩略图列参数](https://github.com/anthropics/skills/pull/1975)**  
   小而明确的稳定性修复，适合快速合并。

> 特别值得关注：**[md2video-audio](https://github.com/anthropics/skills/pull/1703)**、**[Pyxel 复古游戏开发](https://github.com/anthropics/skills/pull/525)** 和 **[SCNet HPC](https://github.com/anthropics/skills/pull/1615)** 属于新增垂直领域 Skill，代表内容生成、游戏开发和科研基础设施方向；它们具有产品想象力，但“近期合并”确定性低于基础兼容性修复。

---

## 4. Skills 生态洞察

**社区当前最集中的诉求，是把 Skills 从“能完成一次任务的提示词集合”升级为可发现、可共享、可评测、可验证且具备安全治理能力的生产级 Agent 工作流基础设施。**

补充观察：社区热度呈现两条主线：

- **生态层**：组织共享、命名空间信任、插件去重、记忆压缩和生命周期管理；
- **执行层**：跨平台兼容、真实触发评测、安全执行、输出验证和端到端质量门禁。

---

# Claude Code 社区动态日报

**日期：2026-12-07**  
**数据范围：** `anthropics/claude-code` 过去 24 小时更新的 Issues；Releases 与 PRs 均无新增

## 今日速览

过去 24 小时没有新版本或 PR 更新，开发者讨论主要集中在 **Claude in Chrome 的 Amazon 域名误拦截**、**MCP 配置与热更新机制**、**技能上下文消耗**以及 **Desktop/移动端权限体验回归**。  
其中 Amazon 全域拦截问题关注度最高，相关主 Issue 获 **156 条评论、184 个赞**；长期运行的 Max Plan 令牌消耗异常则以 **59 条评论**位居其后。

---

## 版本发布

过去 24 小时无新 Release，暂无可汇总的版本更新。

---

## 社区热点 Issues

### 1. Claude in Chrome 自 12 月 5 日起拦截全部 Amazon 页面

- **Issue：** [#114233](https://github.com/anthropics/claude-code/issues/114233)
- 大量 `amazon.com` 地址突然被判定为 “not allowed due to safety restrictions”，影响 Amazon Ads、KDP 报表和商品页；此前至 12 月 4 日均正常。
- 被标记为 macOS、Chrome 区域回归问题，是当日关注度最高的 Issue：**156 条评论、184 个赞**。
- 另有独立报告 [#114273](https://github.com/anthropics/claude-code/issues/114273)，表明问题可能并非单一账号或浏览器配置导致。

### 2. Max Plan 用户的令牌用量在没有配置变更时增长 3–5 倍

- **Issue：** [#41506](https://github.com/anthropics/claude-code/issues/41506)
- 用户报告自 2026 年 3 月底开始，$100 Max Plan 的令牌消耗较此前增加约 3–5 倍；此前可持续进行多小时编码并并行使用多个终端。
- **59 条评论、29 个赞**，是成本和用量可观测性方向的代表性问题。
- 该问题持续时间较长，可能涉及上下文管理、隐藏重试、工具调用或计费行为变化，值得官方进一步拆分用量来源。

### 3. Skills 启动时加载完整内容，违背渐进披露设计

- **Issue：** [#14882](https://github.com/anthropics/claude-code/issues/14882)
- 报告称 Skills 在启动时消耗完整令牌预算，而官方文档描述的机制应仅先读取 frontmatter 元数据，并在真正需要时再加载正文。
- **23 条评论、20 个赞**，且附有复现步骤。
- 如果属实，将直接影响大型技能库的启动效率，是 CLI、Agent 与 Skills 体系中的关键成本问题。

### 4. MCP 工具描述变更后，现有会话无法获取新 Schema

- **Issue：** [#97369](https://github.com/anthropics/claude-code/issues/97369)
- 延迟加载的 MCP 工具一旦进入会话，其描述或输入 Schema 即使发生变化，也不会同步给模型；`/mcp reconnect`、禁用后启用乃至恢复会话均无法解决。
- **10 条评论**，问题边界清晰，反映出 MCP 工具发现、会话生命周期和缓存失效机制之间存在脱节。

### 5. MCP 2026-07-28：关闭 `subscriptions/listen` 后不重新监听，且忽略 `ttlMs`

- **Issue：** [#114767](https://github.com/anthropics/claude-code/issues/114767)
- HTTP MCP 服务重新部署后，Claude Code 没有重新建立监听，因此无法获知工具列表变化；同时 `tools/list` 返回的 `ttlMs` 也被忽略。
- 这是当日新建的协议兼容性问题，可能造成服务端更新后客户端长期使用过期工具定义。
- 对采用动态工具注册、远程 MCP 或热更新服务的团队尤其重要。

### 6. GitHub 定时云任务丢失 `mcp__github__*` 工具

- **Issue：** [#113092](https://github.com/anthropics/claude-code/issues/113092)
- 设置界面显示 GitHub 已连接、Claude GitHub App 已安装且仓库状态正常，但定时 Routines 中仍没有 GitHub MCP 工具。
- 另有一个当日已关闭的关联报告 [#114748](https://github.com/anthropics/claude-code/issues/114748)，其中提到重新绑定组织时仅显示 owner。
- 问题表明“应用安装状态”“用户授权状态”和“定时任务实际注入的工具集”之间可能缺少一致性检查。

### 7. Claude Desktop 的 Linux `no_new_privs` 回归导致链接无法在 Snap 浏览器中打开

- **Issue：** [#102029](https://github.com/anthropics/claude-code/issues/102029)
- 曾在 2.31226.1 修复的问题在 2.37337.1 中回归：桌面主进程及其子进程重新启用 `NoNewPrivs`，导致链接无法在 Snap 浏览器中打开。
- **8 条评论、2 个赞**。
- 事件表明已关闭修复需要在后续桌面版本中建立明确的回归测试，尤其应覆盖 Linux 沙箱和 Snap 集成。

### 8. iOS 权限通知不再提供“Approve”

- **Issue：** [#106486](https://github.com/anthropics/claude-code/issues/106486)
- Claude Code Remote Control 的 Bash 权限通知长按后只剩 “Deny” 和 “Deny with comment”，此前存在的 “Approve” 选项消失。
- **4 条评论、7 个赞**。
- 这直接削弱移动端远程代理的可用性，也让用户无法在通知层快速批准低风险操作。

### 9. Windows MSIX 应用中的会话继承 AppData 文件系统虚拟化

- **Issue：** [#93152](https://github.com/anthropics/claude-code/issues/93152)
- MSIX 包启用了文件系统写入虚拟化，导致会话内安装的 `uv`、Python 工具和缓存被写入 `LocalCache`，在应用外不可见或无法正常工作。
- **4 条评论、3 个赞**。
- 问题对 Windows 沙箱环境中的依赖管理、工具链预装和缓存复用具有普遍影响。

### 10. 长时 Agent 任务中，用户长期指令未被应用到后续工作

- **Issue：** [#114759](https://github.com/anthropics/claude-code/issues/114759)
- Claude 在后续任务中反复偏离用户已明确给出的长期要求，并倾向于将违反要求的事项记录为 issue、例外或后续估算，而不是直接修正。
- 与模型偏离显式指令的另两份报告相关：
  - [#114766](https://github.com/anthropics/claude-code/issues/114766)
  - [#114769](https://github.com/anthropics/claude-code/issues/114769)
- 这类反馈反映用户对 **指令一致性、持久记忆和任务闭环** 的要求，正在从“模型能力问题”演变为实际工程可靠性问题。

---

## 重要 PR 进展

过去 24 小时无新增或更新的 Pull Request，因此暂无可列出的重要 PR。

---

## 功能需求趋势

### 1. MCP 配置、授权与动态更新

社区希望 MCP 从“能连接”走向“可运维”：

- 支持在 `~/.claude/settings.json` 中配置 MCP 服务  
  [#32145](https://github.com/anthropics/claude-code/issues/32145)
- 提供 CLI 命令动态启用或禁用 MCP 服务，以便与 Hook 自动化联动  
  [#10447](https://github.com/anthropics/claude-code/issues/10447)
- 工具描述或 Schema 变化后，应在会话中可靠刷新  
  [#97369](https://github.com/anthropics/claude-code/issues/97369)
- MCP 服务重启后，应重新监听并遵守 `ttlMs`  
  [#114767](https://github.com/anthropics/claude-code/issues/114767)
- GitHub App、仓库授权和定时任务中的工具注入需要保持一致  
  [#113092](https://github.com/anthropics/claude-code/issues/113092)

### 2. 上下文与令牌成本治理

- Skills 应严格采用渐进披露，减少启动上下文开销  
  [#14882](https://github.com/anthropics/claude-code/issues/14882)
- Max Plan 用量异常要求更透明的成本归因和异常检测  
  [#41506](https://github.com/anthropics/claude-code/issues/41506)
- 长时任务应持续保存工作状态，而不是只在会话结束前写入  
  [#114641](https://github.com/anthropics/claude-code/issues/114641)

### 3. 浏览器能力与站点访问策略

- Claude in Chrome 对 Amazon 的全域误拦截需要快速修复  
  [#114233](https://github.com/anthropics/claude-code/issues/114233)  
  [#114273](https://github.com/anthropics/claude-code/issues/114273)
- 社区关注点不只是“网站能否打开”，还包括误拦截原因、站点白名单机制及策略透明度。

### 4. 桌面端与移动端权限体验

- iOS 权限通知应展示待执行的具体命令，并支持一键允许或拒绝  
  [#107999](https://github.com/anthropics/claude-code/issues/107999)
- 恢复 iOS 通知中的快速批准能力  
  [#106486](https://github.com/anthropics/claude-code/issues/106486)
- Windows Remote Control 在自动更新重启后应保持连接  
  [#110598](https://github.com/anthropics/claude-code/issues/110598)
- `/rename` 与 `/remote-control <name>` 应同步更新 iOS 会话标题  
  [#104749](https://github.com/anthropics/claude-code/issues/104749)

### 5. 可访问性、国际化与界面控制

- Desktop/Cowork 对希伯来语、阿拉伯语等 RTL 布局支持不足  
  [#38005](https://github.com/anthropics/claude-code/issues/38005)
- 社区同时要求恢复或保留旧版 Claude Code 界面，以降低新界面的迁移成本  
  [#114765](https://github.com/anthropics/claude-code/issues/114765)
- macOS Desktop 插件事件及布局渲染也受到关注  
  [#100116](https://github.com/anthropics/claude-code/issues/100116)

### 6. Agent 行为一致性

- 长期指令需要在后续所有任务中持续生效，而不是仅记录偏差  
  [#114759](https://github.com/anthropics/claude-code/issues/114759)
- 模型应避免擅自改写用户明确指定的行动  
  [#114769](https://github.com/anthropics/claude-code/issues/114769)
- 结束会话前应可靠保存记忆和工作追踪信息  
  [#114641](https://github.com/anthropics/claude-code/issues/114641)

---

## 开发者关注点

1. **稳定性回归影响面广**  
   Chrome、Amazon、Linux Desktop、iOS 权限、Windows MSIX 和 Desktop 会话阅读位置均出现回归问题。开发者希望官方提高跨平台测试覆盖，并确保已修复问题不会在新版本中重新出现。  
   相关问题：[#114233](https://github.com/anthropics/claude-code/issues/114233)、[#102029](https://github.com/anthropics/claude-code/issues/102029)、[#106486](https://github.com/anthropics/claude-code/issues/106486)、[#93152](https://github.com/anthropics/claude-code/issues/93152)、[#113854](https://github.com/anthropics/claude-code/issues/113854)

2. **“配置可发现”与“运行时可更新”不足**  
   MCP 用户尤其希望服务能够通过 CLI、用户级配置和 Hook 自动启停，并在工具定义变化后自动刷新。当前恢复、重连和重新加载并不足以保证新 Schema 生效。  
   相关问题：[#10447](https://github.com/anthropics/claude-code/issues/10447)、[#32145](https://github.com/anthropics/claude-code/issues/32145)、[#97369](https://github.com/anthropics/claude-code/issues/97369)、[#114767](https://github.com/anthropics/claude-code/issues/114767)

3. **上下文成本与长任务稳定性紧密相关**  
   用户既关注 Max Plan 的异常消耗，也关注 Skills 启动加载和会话结束前记忆丢失。社区希望官方提供更清晰的上下文、缓存、重试和工具调用账单归因。  
   相关问题：[#41506](https://github.com/anthropics/claude-code/issues/41506)、[#14882](https://github.com/anthropics/claude-code/issues/14882)、[#114641](https://github.com/anthropics/claude-code/issues/114641)

4. **移动端权限确认流程需要更安全且高效**  
   当前既缺少快捷批准，又没有展示实际命令内容。理想方案应同时满足“明确展示执行内容”和“一键允许/拒绝”，减少进入 App 检查的成本。  
   相关问题：[#106486](https://github.com/anthropics/claude-code/issues/106486)、[#107999](https://github.com/anthropics/claude-code/issues/107999)

5. **长时间 Agent 执行的指令遵循仍不够可靠**  
   用户希望 Claude 在整个任务生命周期内持续遵守既定约束，并在发现偏差时主动修复，而不是把问题转写为 issue、例外或估算。  
   相关问题：[#114759](https://github.com/anthropics/claude-code/issues/114759)、[#114766](https://github.com/anthropics/claude-code/issues/114766)、[#114769](https://github.com/anthropics/claude-code/issues/114769)

6. **本地化与无障碍仍属功能缺口**  
   RTL 支持获得较高社区认可，说明国际化已从展示层问题深入到 Desktop/Cowork 的实际工作流。  
   相关问题：[#38005](https://github.com/anthropics/claude-code/issues/38005)

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-07**  
**数据范围：GitHub `openai/codex` 过去 24 小时更新**

## 1. 今日速览

- 过去 24 小时连续发布 `rust-v0.176.0-alpha.25` 至 `alpha.31` 共 **7 个 Rust 预发布版本**，显示 Codex CLI 核心迭代仍处于高频开发阶段，但公开 Release Note 未披露具体变更。
- 社区焦点集中在 **Windows 桌面端稳定性、TUI 终端渲染、Cloud 会话恢复、权限与沙箱机制，以及 IDE 工作区隔离**；其中 VS Code 按工作区管理会话的 Issue 获得 **68 条评论、151 个赞**，热度最高。
- 当日 16 个更新 PR 均已关闭，重点工作覆盖 TUI 稳定性、权限工具化、设置确认流程、多图粘贴和 TypeScript SDK 工具链升级。

---

## 2. 版本发布

过去 24 小时发布 7 个 Rust 预发布版本：

- [`rust-v0.176.0-alpha.25`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.25)
- [`rust-v0.176.0-alpha.26`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.26)
- [`rust-v0.176.0-alpha.27`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.27)
- [`rust-v0.176.0-alpha.28`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.28)
- [`rust-v0.176.0-alpha.29`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.29)
- [`rust-v0.176.0-alpha.30`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.30)
- [`rust-v0.176.0-alpha.31`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.31)

这些版本均属于 `0.176.0` alpha 通道。由于 Release Note 仅提供版本标题，无法据此确认新增功能或修复范围；建议关注后续正式版汇总及 alpha 期间的回归问题。

---

## 3. 社区热点 Issues

### 1. VS Code 会话应按当前工作区或项目隔离

[#25319 — Scope Codex VS Code chats to the current workspace/project](https://github.com/openai/codex/issues/25319)

- **为何重要：** 当前会话历史可能跨项目混杂，工作区隔离是 IDE 集成可用性的核心能力，也直接影响多仓库并行开发。
- **社区反应：** **68 条评论、151 个赞**，为本期热度最高 Issue。
- **关注点：** 希望按当前 workspace/project 过滤聊天和线程历史，避免不同项目的上下文串线。

### 2. TUI 在系统明暗主题切换后无法正常显示输入

[#45163 — TUI startup-only palette cache leaves input unreadable after theme changes](https://github.com/openai/codex/issues/45163)

- **为何重要：** 调色板仅在启动时缓存，系统主题切换后可能造成输入不可读，是直接阻断终端使用的严重渲染问题。
- **社区反应：** **44 条评论、51 个赞**。
- **技术细节：** 影响 `codex-cli 0.154.0`，报告指出 upstream `main` 中也仍可复现。

### 3. 提议将仓库级治理规范升级为 Agent 原生能力

[#65305 — RFC: Make repository-owned governance a first-class agent primitive](https://github.com/openai/codex/issues/65305)

- **为何重要：** `AGENTS.md` 主要承担项目指令功能；该 RFC 希望进一步支持仓库自有的审批、策略和治理规则。
- **社区反应：** **25 条评论**，是本期最活跃的新架构讨论之一。
- **关注点：** 治理机制不能只依赖提示词，而应成为跨 CLI、Desktop 和 app-server 一致执行的系统能力。

### 4. Windows 自动更新后 MCP 路径失效

[#26011 — config.toml MCP paths stale after auto-update](https://github.com/openai/codex/issues/26011)

- **为何重要：** Windows Desktop 自动更新后，`config.toml` 可能保留已删除版本的二进制目录，导致 `node_repl` MCP 无法启动。
- **社区反应：** **20 条评论、10 个赞**。
- **技术细节：** 报错为 `os error 3`，反映安装目录迁移与配置重写之间存在同步问题。

### 5. Windows Desktop 线程卡在“thinking”且新消息无法执行

[#34026 — Completed threads remain “thinking” on Windows Desktop](https://github.com/openai/codex/issues/34026)

- **为何重要：** 线程已完成却持续显示 thinking，新消息只进入本地队列，属于影响任务连续性的核心工作流故障。
- **社区反应：** **18 条评论**。
- **技术细节：** 在 `26.715.4045.0` 与 `26.715.2305.0` 均有复现，呈现跨版本持续存在的迹象。

### 6. 交互式 CLI 缺少创建时指定线程名称的参数

[#14482 — Allow setting thread name at session start with codex --name](https://github.com/openai/codex/issues/14482)

- **为何重要：** `--name` 能让 CLI 在任务启动时直接建立可检索、可恢复的命名线程，提升多任务管理效率。
- **社区反应：** **13 条评论、24 个赞**。
- **建议用法：** `codex --name "issue AAA"`，并与现有线程重命名和恢复行为兼容。

### 7. GPT-6.2 SOL 未完成可执行任务便提前停止

[#63434 — GPT-6.2 SOL repeatedly stops before completing approved tasks](https://github.com/openai/codex/issues/63434)

- **为何重要：** 即使任务已获批准且仍有明确可执行步骤，模型仍可能提前终止，直接影响任务完成率和自动化可靠性。
- **社区反应：** **11 条评论、10 个赞**。
- **影响范围：** 报告基于 `codex-cli 0.171.0` 与 GPT-6.2 SOL，属于模型行为与执行闭环问题。

### 8. ChatGPT/Codex App 界面频繁闪烁

[#32055 — ChatGPT App screen flickering / flashing issue](https://github.com/openai/codex/issues/32055)

- **为何重要：** 持续闪烁会破坏阅读、输入和演示体验，也可能导致界面状态异常。
- **社区反应：** **11 条评论**。
- **环境信息：** macOS arm64，报告版本为 `26.707.31428`。

### 9. `codex exec review` 遇到 Git 失败后进程永久挂起

[#41984 — `codex exec review` hangs after reporting a failed Git command](https://github.com/openai/codex/issues/41984)

- **为何重要：** 命令已报告失败却没有结束 turn，会破坏 CI、脚本调用和非交互执行。
- **社区反应：** **10 条评论**；该 Issue 目前已关闭。
- **技术细节：** 在 `0.151.0` 和 `0.152.0` 上复现，表明失败路径上的 turn 生命周期处理不完整。

### 10. Windows 应用内浏览器控制超时，但手动浏览正常

[#60543 — In-app browser control times out while manual browsing works](https://github.com/openai/codex/issues/60543)

- **为何重要：** 自动化浏览器与普通浏览能力出现分裂，会影响依赖网页操作的 Agent 工作流。
- **社区反应：** **10 条评论**。
- **技术细节：** Windows 10、Codex App `26.1103.60933`；问题集中在自动化控制层，而非页面加载或账户权限。

---

## 4. 重要 PR 进展

> 本期展示的 10 个 PR 状态均为 **CLOSED**，具体是已合并、关闭还是被替代，仅凭当前数据无法确认。

### 1. 权限请求进入独立 `permissions` 工具命名空间

[#66134 — Move permission requests into the `permissions` tool namespace](https://github.com/openai/codex/pull/66134)

- 将 `request_permissions` 暴露为 `tools.permissions__request_permissions`。
- Code Mode 可通过 `ALL_TOOLS` 发现该能力，非 Code Mode 也可通过原生工具搜索发现。
- 体现权限系统正向可发现、可组合的工具接口演进。

### 2. 延迟解析 Bubblewrap 场景下的文件系统策略

[#66132 — Defer filesystem policy resolution during Bubblewrap lookup](https://github.com/openai/codex/pull/66132)

- 避免在宿主权限已能保护 Bubblewrap 可执行文件时，仍提前执行完整文件系统沙箱策略解析。
- 属于沙箱启动路径的性能和条件化优化。

### 3. 允许用户在应用设置前编辑建议值

[#66127 — Let users edit proposed settings before applying them](https://github.com/openai/codex/pull/66127)

- 设置确认流程不再只有接受或拒绝。
- 用户可直接修改 Codex 提议的配置值，减少额外往返对话。
- 对权限、模型和运行参数等高影响设置尤其有价值。

### 4. TUI 支持一次粘贴多张剪贴板图片

[#66122 — Paste multiple copied image files into the TUI at once](https://github.com/openai/codex/pull/66122)

- 修复一次粘贴多张图片时仅附加第一张可解码文件的问题。
- 按剪贴板顺序附加全部可解码图片，并保持原始粘贴位置。
- 提升了多模态调试和视觉开发效率。

### 5. Cloud TUI 重连后恢复回复与排队输入

[#66115 — Recover Cloud TUI replies and queued input after reconnecting](https://github.com/openai/codex/pull/66115)

- 处理 Cloud turn 已完成但事件流中途断开的场景。
- 重连后恢复最终回复和待发送输入，避免“任务完成但记录不完整”。
- 是 Cloud 会话可靠性和 transcript 完整性的关键修复。

### 6. Sixel pet 终端缩放时保留 TUI 文本

[#66114 — Preserve TUI text when resizing with a Sixel pet](https://github.com/openai/codex/pull/66114)

- 修复终端 resize 时清除旧坐标 Sixel 内容可能擦除新布局文本的问题。
- 保护 `Ask Codex` 等关键提示区域。
- 对使用 Sixel、终端宠物和图像预览的用户尤其重要。

### 7. TUI 退出命令支持 Tab 补全

[#66111 — Enable Tab completion for shutdown commands in the TUI](https://github.com/openai/codex/pull/66111)

- 为 `/exit`、`/quit`、`/logout` 等关闭命令提供 Tab 补全。
- 在保留防误触设计的同时，提高命令发现和输入效率。

### 8. 修复 TUI 面板切换时的历史分页

[#66092 — Fix transcript history pagination across TUI pane switches](https://github.com/openai/codex/pull/66092)

- 修复旧会话历史请求晚于新会话回放完成时，被错误路由至当前面板的问题。
- 避免跨会话 transcript 混合或历史页错乱。
- 属于多线程、多面板工作流中的竞态修复。

### 9. 在 TUI 实验菜单中展示本地与 Cloud 任务

[#66091 — Expose local and Cloud tasks in the TUI experimental menu](https://github.com/openai/codex/pull/66091)

- 为本地 TUI 增加 `/agents` 的显式入口。
- 同时修正 Cloud discovery 的 originator 过滤问题。
- 目标是降低本地与 Cloud 任务之间的发现和切换成本。

### 10. TUI 分离事件通道时保留当前显示线程

[#66086 — Preserve the displayed thread when the TUI detaches its event channel](https://github.com/openai/codex/pull/66086)

- 不再在事件通道分离时立即丢弃当前 thread key。
- 改为显式跟踪已显示线程，避免依赖聊天组件恢复身份。
- 可减少断线、组件重建后界面仍显示旧 transcript 的情况。

---

## 5. 功能需求趋势

### 1. IDE 工作区与会话隔离

代表 Issue：[#25319](https://github.com/openai/codex/issues/25319)

- 社区希望 VS Code 扩展按 workspace/project 管理聊天与线程历史。
- 需求已从“增加聊天能力”转向“建立清晰的项目边界和上下文隔离”。

### 2. 权限、审批与沙箱精细化

代表 Issue：[#65305](https://github.com/openai/codex/issues/65305)、[#28833](https://github.com/openai/codex/issues/28833)

- 仓库级治理希望成为 Agent 原生能力，而不仅是 `AGENTS.md` 指令。
- `PermissionRequest` hook 需要可供用户感知或通知的审批状态信号。
- PR 同时推动权限请求工具化和设置值可编辑，反映权限体验持续演进。

### 3. TUI 可靠性与终端兼容

代表 Issue：[#45163](https://github.com/openai/codex/issues/45163)、[#63099](https://github.com/openai/codex/issues/63099)、[#66116](https://github.com/openai/codex/issues/66116)

- 主题切换、终端 resize、WSL/Terminal 尺寸检测和 transcript 滚动均出现回归。
- 用户期待 TUI 能适应真实终端环境，而不仅是在标准配置下运行。

### 4. Cloud 与本地任务统一体验

代表 Issue：[#61700](https://github.com/openai/codex/issues/61700)

代表 PR：[#66115](https://github.com/openai/codex/pull/66115)、[#66091](https://github.com/openai/codex/pull/66091)

- 社区希望本地与 Cloud 任务在 TUI 中统一发现、切换和恢复。
- 断线恢复、事件流完整性和任务来源识别成为重点。

### 5. Windows Desktop 稳定性和更新迁移

代表 Issue：[#26011](https://github.com/openai/codex/issues/26011)、[#34026](https://github.com/openai/codex/issues/34026)、[#32078](https://github.com/openai/codex/issues/32078)、[#65653](https://github.com/openai/codex/issues/65653)

- 自动更新后配置失效、线程状态卡死、链接无法打开和性能下降同时受到关注。
- Windows 已成为本期 Issue 反馈最集中的平台。

### 6. 模型选择、服务层级与新模型可用性

代表 Issue：[#65426](https://github.com/openai/codex/issues/65426)、[#65696](https://github.com/openai/codex/issues/65696)、[#63434](https://github.com/openai/codex/issues/63434)

- Windows 与 Web 模型列表不一致。
- Pro 用户反馈 priority/ultrafast 层级未正确应用。
- GPT-6.2 SOL 提前停止任务，表明新模型接入不仅要“可用”，还要保证执行可靠性。

### 7. 浏览器自动化与身份状态

代表 Issue：[#60543](https://github.com/openai/codex/issues/60543)、[#62748](https://github.com/openai/codex/issues/62748)

- 手动浏览可用不代表 Agent 控制可用。
- 重新认证或替换 executor 后权限未恢复，说明浏览器控制状态与会话身份绑定仍不稳定。

### 8. SDK 稳定性与可观测性

代表 Issue：[#22470](https://github.com/openai/codex/issues/22470)、[#58431](https://github.com/openai/codex/issues/58431)

- TypeScript SDK 将致命流错误误报为成功空 turn。
- 托管 daemon 模式下缺少客户端进程与线程的关联信息，妨碍状态诊断。

---

## 6. 开发者关注点

1. **端到端任务不能“看似成功”**  
   SDK 的致命错误被当成空 turn、CLI review 失败后不结束、模型提前停止，都指向同一痛点：调用方难以可靠判断任务究竟是完成、失败还是中断。

2. **Windows 桌面端的更新升级路径不够可靠**  
   自动更新后旧路径残留、完成线程卡在 thinking、链接处理和性能下降等问题相互叠加。用户需要更强的配置迁移、状态恢复和回归测试。

3. **多项目、多会话场景需要强隔离**  
   VS Code 会话按工作区隔离是最高热度需求；与此同时，TUI 的线程切换、分页和事件通道竞态也说明会话身份管理仍是薄弱环节。

4. **Agent 权限必须可理解、可控制、可自动化**  
   社区不仅关心权限能否工作，还关心审批是否可见、配置是否可在应用前修改、仓库规则是否能够跨客户端执行。

5. **终端兼容性不能只依赖标准尺寸信息**  
   主题变化、resize、Sixel、WSL `TIOCGWINSZ` 和 overlay 滚动均暴露 TUI 对终端环境变化处理不足。

6. **新模型支持需要同步解决可见性与执行质量**  
   用户关注模型是否出现在列表中、服务层级是否生效，也关注模型能否持续执行到任务真正完成。

7. **Cloud 任务必须具备断线恢复语义**  
   回复、排队输入和线程身份都应在重连后可靠恢复，否则 Cloud 模式会失去对长任务和无人值守场景的吸引力。

8. **工具调用错误需要更清晰的可观测性**  
   开发者希望知道具体错误、所属线程和关联客户端。统一错误模型、状态查询及更稳定的 SDK 事件契约是高优先级工程需求。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-07**  
**项目：**[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

## 1. 今日速览

- 今日发布 Nightly 版本 `v0.73.0-nightly.20261207.g8ba1fdb29`，版本说明未披露具体变更，建议结合夜间构建进行回归验证。
- 社区讨论高度集中在 **Subagent 能力与可靠性**：终止状态误报、通用 Agent 卡死、Browser Agent 配置失效及 Wayland 兼容问题最受关注。
- 工程侧近期重点推进 **安全边界、Headless/ACP 稳定性、MCP 生命周期管理及错误语义准确性**；同时已有 PR 开始清理 ESLint 抑制项并完善类型安全。

---

## 2. 版本发布

### v0.73.0-nightly.20261207.g8ba1fdb29

- **发布时间**：2026-12-07
- **完整变更对比**：[20261206 → 20261207](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261206.g8ba1fdb29...v0.73.0-nightly.20261207.g8ba1fdb29)
- **观察**：本次发布未提供摘要。由于当前重点 PR 涉及安全检查、YOLO 模式、Headless 输出、MCP、Session 删除及 ACP，建议 Nightly 用户重点验证这些路径。

---

## 3. 社区热点 Issues

### 1. Subagent 达到 `MAX_TURNS` 后仍被报告为成功

- **Issue**：[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)
- **优先级**：P1｜**评论数**：14
- `codebase_investigator` 实际因最大轮次耗尽而中断，却被标记为 `status: "success"`、`Termination Reason: "GOAL"`。
- **重要性**：错误的成功状态会掩盖未完成任务，影响上层编排、评测和用户判断，是当前 Agent 可靠性中的高优先级问题。
- **社区反应**：评论数居今日首位，问题受到持续关注。

### 2. 通用 Agent 在简单任务中无限挂起

- **Issue**：[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)
- **优先级**：P1｜**评论数**：8｜**👍**：8
- 调用 generalist agent 时，创建文件夹等简单操作可能永久卡住；明确禁止使用子 Agent 后可规避。
- **重要性**：直接破坏核心任务执行链路，且用户无法获得有效失败结果。
- **社区反应**：获赞数与评论数比例较高，是今日最明确的用户痛点之一。

### 3. 无依赖 OS 沙箱与执行后意图路由

- **Issue**：[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)
- **优先级**：P2｜**评论数**：9
- 提议在保留模型原生 Bash、POSIX 工具链优势的同时，通过零依赖沙箱及执行后意图路由强化安全控制。
- **重要性**：指向 Agent 执行安全与原生工具能力之间的核心平衡，对企业采用尤其关键。
- **社区反应**：讨论较多，方案价值获得关注，但涉及较大的实现工作量。

### 4. AST 感知的文件读取、搜索与代码库映射

- **Issue**：[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)
- **优先级**：P2｜**评论数**：7
- 评估 AST 工具能否减少无效读取和 Token 噪声，并提高方法边界定位与代码库映射精度。
- **重要性**：可能显著改善大型仓库中的 Agent 检索效率、上下文质量与轮次消耗。
- **社区反应**：已成为架构性 EPIC，并拆分为代码库映射、搜索和文件读取等专项调查。

### 5. Browser Agent 忽略 `settings.json` 中的 `maxTurns`

- **Issue**：[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)
- **优先级**：P2｜**评论数**：5
- Browser Agent 未正确应用全局或项目级 `settings.json` 配置覆盖，包括 `maxTurns`。
- **重要性**：配置在主 Agent 中有效、在子 Agent 中失效，会导致行为不可预测，也增加资源失控风险。
- **社区反应**：问题得到持续讨论，暴露了 AgentRegistry 与 Browser Agent 配置传递链路的不一致。

### 6. Browser Agent 在 Wayland 环境下失败

- **Issue**：[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
- **优先级**：P1｜**评论数**：4｜** 👍**：1
- Browser subagent 在 Wayland 环境中无法正常工作，却可能显示完成或 `GOAL` 终止原因。
- **重要性**：Linux 桌面环境覆盖不足，而且错误状态具有误导性。
- **社区反应**：问题仍为 P1 并处于待复测状态，显示 Browser Agent 的跨平台可靠性尚未成熟。

### 7. Gemini 未主动使用自定义 Skills 和 Subagents

- **Issue**：[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)
- **优先级**：P2｜**评论数**：7
- 用户反馈，即使任务明显适合 Gradle、Git 等自定义 Skill，模型也很少主动调用，通常需要显式指示。
- **重要性**：这会削弱 Agent 的主动规划能力，也降低 Skill 和多 Agent 体系的实际收益。
- **社区反应**：问题获得较多讨论，说明“功能已存在但模型不会主动使用”已成为重要体验问题。

### 8. 工具数量过多时触发 Gemini API 400 错误

- **Issue**：[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)
- **优先级**：P2｜**评论数**：3
- 当环境中启用大量工具时，Gemini CLI 收到 400 请求错误；用户期望 Agent 能按场景动态缩小工具范围。
- **重要性**：MCP、自定义工具与 Skills 快速扩展后，工具数量将成为真实使用瓶颈，并影响上下文和请求稳定性。
- **社区反应**：问题仍在收集信息阶段，但与 AST 工具、Agent 自动发现等需求相互关联。

### 9. Agent 可能执行破坏性 Git 或数据库操作

- **Issue**：[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)
- **优先级**：P2｜**评论数**：4｜** 👍**：1
- 在复杂 Git 或数据库维护任务中，模型可能选择 `git reset`、`--force` 等高风险命令，而不是更安全的方案。
- **重要性**：Agent 的自主执行能力越强，越需要明确的风险分级、替代策略和安全护栏。
- **社区反应**：该议题与 OS 沙箱、YOLO 模式及命令检查相关 PR 形成同一安全治理主线。

### 10. `/bug` 报告缺少 Subagent 内部上下文

- **Issue**：[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)
- **优先级**：P1｜**评论数**：2
- `/bug` 报告主要包含主会话，缺少 Subagent 执行过程和内部状态。
- **重要性**：在复杂多 Agent 工作流中，不完整的诊断信息会显著增加问题定位和社区复现成本。
- **社区反应**：目前评论不多，但属于影响 Agent 可观测性和维护效率的关键缺陷。

---

## 4. 重要 PR 进展

### 1. 安全检查尊重当前生效的 YOLO 模式

- **PR**：[#30552](https://github.com/google-gemini/gemini-cli/pull/30552)
- 调整 taint 与文件构建检查，使其识别已启用且受信任的 YOLO 模式。
- **意义**：防止用户已明确授权的情况下仍被额外安全检查阻断，同时避免 YOLO 状态与执行策略不一致。

### 2. Headless 模式跳过终端兼容性警告

- **PR**：[#30660](https://github.com/google-gemini/gemini-cli/pull/30660)
- 在非交互或无头模式下，不再显示“未检测到 256 色”等终端 UI 警告。
- **意义**：改善 `--prompt`、`--output-format json`、CI 和无 `TERM` 环境的可用性与日志整洁度。

### 3. 支持删除短 ID 或带连字符的 Session

- **PR**：[#30661](https://github.com/google-gemini/gemini-cli/pull/30661)
- 修复 `--session-id` 使用短名称或前 8 位包含 `-` 时，`--delete-session` 与 `/resume` 无法匹配的问题。
- **意义**：提升会话管理的可预测性，对脚本化使用尤其重要。

### 4. 文档补充“委托外部 CLI Agent”

- **PR**：[#30603](https://github.com/google-gemini/gemini-cli/pull/30603)
- 扩展 Custom Commands 文档，说明通过 `!{...}` 调用另一个终端 Agent 的方式及潜在风险。
- **意义**：为 Gemini CLI 与其他编码 Agent 协作提供官方用法，同时提醒交互式阻塞和无限输出问题。

### 5. ACP 模式在沙箱切换前跳过管道 stdin 读取

- **PR**：[#30400](https://github.com/google-gemini/gemini-cli/pull/30400)
- 修复启用沙箱时，`gemini --acp` 可能无法响应初始化请求并导致客户端挂起的问题。
- **状态**：已关闭。
- **意义**：改善 ACP 客户端与沙箱组合场景下的启动兼容性。

### 6. 修复 A2A Server 中 fire-and-forget 调度拒绝导致进程退出

- **PR**：[#30405](https://github.com/google-gemini/gemini-cli/pull/30405)
- 为 `scheduler.schedule()` 被拒绝的情况附加 rejection handler，避免未处理 Promise 拒绝终止整个 a2a-server。
- **状态**：已关闭。
- **意义**：避免单个任务调度失败影响其他并行任务，提高 Agent 服务整体韧性。

### 7. Checkpoint 恢复仅移除末尾 `.json`

- **PR**：[#30404](https://github.com/google-gemini/gemini-cli/pull/30404)
- 修复 `package.json` 等文件名包含 `.json` 时，Checkpoint 名称被错误改写、`/restore` 找不到文件的问题。
- **状态**：已关闭。
- **意义**：消除字符串替换过于激进造成的恢复功能缺陷。

### 8. MCP 工具刷新时保留已配置的超时时间

- **PR**：[#30401](https://github.com/google-gemini/gemini-cli/pull/30401)
- 在 MCP 工具列表刷新和重试时继续使用既有服务器超时配置，而不是恢复为默认值。
- **状态**：已关闭。
- **意义**：避免慢 MCP 服务导致刷新无限等待或超时行为突变。

### 9. npm 12 下允许安装远程 Tarball

- **PR**：[#30526](https://github.com/google-gemini/gemini-cli/pull/30526)
- 通过 `.npmrc` 设置 `allow-remote=root`，解决 npm 12 默认拒绝远程包而造成 `npm ci` 失败的问题。
- **意义**：保障新版本 npm 环境中的项目安装和 CI 构建兼容性。

### 10. Headless Stream JSON 正确报告 Shell 命令失败

- **PR**：[#30521](https://github.com/google-gemini/gemini-cli/pull/30521)
- `run_shell_command` 非零退出时，`tool_result` 不再错误标记为 `success`，并补充错误对象和退出码。
- **意义**：修复自动化调用方最依赖的结果语义，避免失败被上层系统误判为成功。

---

## 5. 功能需求趋势

### 5.1 Subagent 从“能调用”走向“可靠编排”

社区需求已明显从单纯增加子 Agent，转向终止状态、轮次限制、错误传播、上下文共享和并行协作：

- 准确区分 `GOAL`、最大轮次耗尽、异常中断：[ #22323](https://github.com/google-gemini/gemini-cli/issues/22323)
- 调查通用 Agent 挂起：[ #21409](https://github.com/google-gemini/gemini-cli/issues/21409)
- 探索共享内存与并行 Subagent：[ #18287](https://github.com/google-gemini/gemini-cli/issues/18287)
- 支持将本地 Agent 转入后台：[ #22741](https://github.com/google-gemini/gemini-cli/issues/22741)
- 改进 Agent 自我认知及 CLI 参数准确性：[ #21432](https://github.com/google-gemini/gemini-cli/issues/21432)

### 5.2 AST 感知工具与代码库语义导航

多条专项 Issue 聚焦 AST 读取、AST 搜索和代码库映射：

- 总体评估：[ #22745](https://github.com/google-gemini/gemini-cli/issues/22745)
- 代码库映射：[ #22746](https://github.com/google-gemini/gemini-cli/issues/22746)
- 搜索与文件读取：[ #22747](https://github.com/google-gemini/gemini-cli/issues/22747)

**趋势判断**：社区希望减少“整文件倾倒式读取”，用结构化搜索和符号级导航降低 Token 消耗与轮次。

### 5.3 Agent 执行安全与沙箱化

- 零依赖 OS 沙箱及意图路由：[ #19873](https://github.com/google-gemini/gemini-cli/issues/19873)
- 防止破坏性行为：[ #22672](https://github.com/google-gemini/gemini-cli/issues/22672)
- 限制临时脚本随意落盘：[ #23571](https://github.com/google-gemini/gemini-cli/issues/23571)
- 修正 YOLO 模式安全检查：[PR #30552](https://github.com/google-gemini/gemini-cli/pull/30552)

**趋势判断**：安全需求已从“是否允许执行”升级为“执行上下文、命令意图和风险分级”的细粒度治理。

### 5.4 Skills、Subagent 与 MCP 的自动发现及上下文管理

- 模型不主动使用 Skills/Subagents：[ #21968](https://github.com/google-gemini/gemini-cli/issues/21968)
- 支持通过 `settings.json` 发现 Subagent：[ #18285](https://github.com/google-gemini/gemini-cli/issues/18285)
- 工具数量过多导致 400：[ #24246](https://github.com/google-gemini/gemini-cli/issues/24246)
- MCP Server 指令保留在 Tier 1：[PR #30524](https://github.com/google-gemini/gemini-cli/pull/30524)

**趋势判断**：重点正在从“用户手动配置”转向“Agent 自动识别、按需加载并动态裁剪工具”。

### 5.5 Browser Agent 的可靠性与跨平台支持

- 配置覆盖失效：[ #22267](https://github.com/google-gemini/gemini-cli/issues/22267)
- Wayland 失败：[ #21983](https://github.com/google-gemini/gemini-cli/issues/21983)
- Session 锁恢复与自动接管：[ #22232](https://github.com/google-gemini/gemini-cli/issues/22232)

**趋势判断**：浏览器子 Agent 仍需加强配置一致性、锁恢复、错误报告及 Linux 环境兼容性。

### 5.6 持久化任务管理与上下文优化

- 使用原生文件工具维护 Task Tracker：[ #21000](https://github.com/google-gemini/gemini-cli/issues/21000)
- 用持久化文件 CRUD 替代 `WriteToDo`：[ #18836](https://github.com/google-gemini/gemini-cli/issues/18836)
- “Tactful Extraction”精准读取：[ #19561](https://github.com/google-gemini/gemini-cli/issues/19561)

**趋势判断**：降低上下文腐化、跨会话记忆丢失及高 Token 成本，是下一阶段 Agent 工具设计的重要方向。

### 5.7 Agent 可观测性与评测体系

- Subagent 轨迹可通过 `/chat share` 查看：[ #22598](https://github.com/google-gemini/gemini-cli/issues/22598)
- 调查 Subagent 评测策略：[ #22601](https://github.com/google-gemini/gemini-cli/issues/22601)
- Bug 报告补充 Subagent 上下文：[ #21763](https://github.com/google-gemini/gemini-cli/issues/21763)

**趋势判断**：社区希望建立可复现、可比较、可分享的 Agent 行为评测和调试链路。

---

## 6. 开发者关注点

1. **终止状态必须可信**  
   达到 `MAX_TURNS`、异常退出或环境失败不能显示为 `GOAL/success`。错误状态会直接污染自动化编排和评测结果。

2. **子 Agent 卡死和失败诊断不足**  
   通用 Agent 挂起、Browser Agent 在 Wayland 失败，以及 `/bug` 缺少 Subagent 内部上下文，均增加排查难度。

3. **配置传播不一致**  
   `settings.json` 中 `maxTurns` 等设置在 Browser Agent 中失效，表明主会话、子 Agent 和浏览器执行层的配置合并仍不统一。

4. **工具扩张开始触及请求上限**  
   MCP、Skills 和自定义工具数量增加后，Agent 需要动态选择和裁剪工具，否则可能触发 API 400 并放大上下文成本。

5. **大型仓库读取仍偏粗粒度**  
   AST 感知读取、搜索与映射受到持续关注，核心诉求是减少无差别文件读取、降低 Token 消耗并提升定位精度。

6. **安全与自主性需要更细致地平衡**  
   社区既希望保留 Bash 优势，又要求提供沙箱、破坏性操作抑制、可信 YOLO 模式和更安全的替代路径。

7. **Headless 与 CI 语义仍需完善**  
   失败 Shell 命令被标记成功、终端警告污染日志、npm 12 安装失败及 ACP 沙箱启动挂起，均说明自动化场景的边界行为仍需加固。

8. **可观测性和评测能力滞后于功能扩张**  
   Subagent 轨迹共享、上下文报告、行为评测和 AST 工具效果评估正在起步，但尚未形成完整体系。

9. **代码质量治理开始进入主线**  
   [PR #27684](https://github.com/google-gemini/gemini-cli/pull/27684) 开始移除全部 `no-unsafe-return` ESLint 抑制项，反映项目正从功能扩张逐步转向类型安全和长期维护性。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-07**  
**数据范围：过去 24 小时更新的 Issues 与 Pull Requests**

## 今日速览

过去 24 小时无新版本发布，也无更新的 Pull Request；社区讨论主要集中在 **Linux 认证、模型与工具调用兼容性、终端渲染、后台 Agent 稳定性** 等方向。  
其中，Ubuntu keychain 支持异常获得最多关注（23 个 👍、8 条评论）；新模型 Gemini 4 Neon 的工具参数结构化异常，以及 `task` 工具接受未声明模型导致后台 Agent 立即失败，是较新的高优先级问题。

## 社区热点 Issues

> 过去 24 小时共更新 11 个 Issue。以下列出全部 10 个具有实际技术内容或值得关注的问题；另 1 个误提交 Issue 未纳入热点。

1. **[OPEN] Ubuntu keychain support is broken**  
   文档中的 Ubuntu 密钥环配置与实际行为不一致；缺少 `secret-tool` 或配置不当时可能影响登录凭据保存。该问题已有 **23 个 👍、8 条评论**，是本期关注度最高的问题。  
   链接：[Issue #2165](https://github.com/github/copilot-cli/issues/2165)

2. **[OPEN] Gemini 4 Neon：`additionalProperties` 下的数组对象被转换为 null、布尔值或数字**  
   Gemini 4 Neon 在处理包含 `additionalProperties` 的工具参数时存在结构化输出异常，导致 `ask_user` 的带标签选项无法正常工作，反映出新模型与工具调用协议之间的兼容性问题。  
   链接：[Issue #5690](https://github.com/github/copilot-cli/issues/5690)

3. **[OPEN] `task` 工具可启动不在自身模型列表中的后台 Agent，随后立即失败**  
   `task` 工具接受未被 Schema 枚举的 `model` 值，并先返回“Agent 已启动”，之后才报错。这既暴露了参数校验不足，也造成误导性的成功响应，对自动化工作流影响较大。  
   链接：[Issue #5689](https://github.com/github/copilot-cli/issues/5689)

4. **[OPEN] 建议在页脚显示 Copilot Fusion（Auto）当前实际使用的模型**  
   用户希望在 Auto 模式下实时查看当前路由模型，并在模型切换时更新。该需求直接关系到模型可观测性，尤其适用于需要确认输出来源与模型行为的开发者。  
   链接：[Issue #5688](https://github.com/github/copilot-cli/issues/5688)

5. **[OPEN] ACP 与非 ACP 模式下，同一会话生成了不同标题**  
   ACP 模式使用首条用户提示作为标题，而非 ACP 模式采用不同规则。会话标题不一致会影响会话识别、恢复和跨工作流追踪。  
   链接：[Issue #5687](https://github.com/github/copilot-cli/issues/5687)

6. **[CLOSED] `/skills reload` 未能始终刷新新增 Skill**  
   新 Skill 虽被写入全局目录，reload 也会报告检测到新增项，但 `/skills list` 中仍不可见。该问题体现了插件/Skill 生命周期中“发现、加载、展示”状态不一致。  
   链接：[Issue #3643](https://github.com/github/copilot-cli/issues/3643)

7. **[CLOSED] 聊天历史中的 `@(filename)` 可能导致上下方向键卡死**  
   在 Windows 上浏览包含 `@(filename)` 的历史记录时，终端可能无响应。该问题影响历史检索和输入编辑，属于较严重的交互可靠性缺陷。  
   链接：[Issue #2145](https://github.com/github/copilot-cli/issues/2145)

8. **[CLOSED] ANSI 转义序列跨 PTY 读取边界时导致输出乱码**  
   Bash 工具的 ANSI 清理逻辑未完整处理被拆分到多个读取块中的转义序列，`1m`、OSC 8 的 `]8;;` 及 URL 文本可能泄漏到输出中，且表现具有非确定性。  
   链接：[Issue #2103](https://github.com/github/copilot-cli/issues/2103)

9. **[CLOSED] 用户向上滚动时，新输出会强制将时间线跳转到最新位置**  
   在 Linux 和 Windows 终端中，查看历史消息或 Ctrl+T 推理信息时，Agent 持续输出会破坏用户阅读位置，需要手动重新定位。  
   链接：[Issue #5533](https://github.com/github/copilot-cli/issues/5533)

10. **[CLOSED] Skill 目录被 `SKILL_CHAR_BUDGET` 截断时缺少结构化警告事件**  
    当可用 Skill 超过默认 30,000 字符预算后，运行时无法完整输出 `<available_skills>`。Issue 建议发出明确的结构化 warning/session event，帮助客户端识别截断及进行降级处理。  
    链接：[Issue #5488](https://github.com/github/copilot-cli/issues/5488)

## 功能需求趋势

1. **模型选择与可观测性**  
   社区希望明确显示 Fusion/Auto 当前路由到的具体模型，同时需要更严格的模型参数校验，避免后台 Agent 启动后立即失败。

2. **模型与工具调用兼容性**  
   Gemini 4 Neon 的嵌套 Schema、`additionalProperties`、数组对象及带标签选项异常，显示模型接入层需要更全面的结构化输出测试。

3. **插件与 Skill 管理可靠性**  
   热点集中在 Skill 的刷新、列表同步、超预算截断提示及可编程事件输出，开发者希望 Skill 的发现、加载和状态反馈保持一致。

4. **终端渲染与交互稳定性**  
   ANSI 序列跨 PTY 块处理、自动跟随输出与滚动位置、历史输入中的文件名引用，均指向终端渲染器和输入控制器的稳定性要求。

5. **认证与跨平台支持**  
   Ubuntu keychain 问题仍受关注，同时 Windows 输入历史问题表明认证和终端交互都需要持续加强跨平台验证。

6. **会话一致性与自动化集成**  
   ACP 与非 ACP 模式标题不一致，反映出 CLI 正在扩展为多入口、自动化环境时，需要统一会话元数据和生命周期规范。

## 开发者关注点

- **认证不能“看似成功但实际失败”**：Ubuntu 密钥环安装、配置和文档必须与真实运行条件一致。  
  参考：[Issue #2165](https://github.com/github/copilot-cli/issues/2165)

- **工具调用参数需要严格校验**：模型名称应限制在 Schema 允许范围内，并在启动后台 Agent 前完成验证。  
  参考：[Issue #5689](https://github.com/github/copilot-cli/issues/5689)

- **复杂 JSON Schema 必须可靠映射**：嵌套对象、动态属性、数组对象及枚举标签不应被模型适配层破坏。  
  参考：[Issue #5690](https://github.com/github/copilot-cli/issues/5690)

- **长会话中的终端体验不能被 Agent 输出打断**：应保留用户的滚动位置，并正确处理跨读取边界的 ANSI 转义序列。  
  参考：[Issue #5533](https://github.com/github/copilot-cli/issues/5533)、[Issue #2103](https://github.com/github/copilot-cli/issues/2103)

- **Skill 加载状态需要透明且可恢复**：用户需要明确知道 Skill 是否已发现、加载、截断或因预算限制而不可用。  
  参考：[Issue #3643](https://github.com/github/copilot-cli/issues/3643)、[Issue #5488](https://github.com/github/copilot-cli/issues/5488)

- **不同运行模式应共享一致语义**：ACP、headless 与 stdio 模式下的会话标题和元数据应统一，以便自动化系统追踪会话。  
  参考：[Issue #5687](https://github.com/github/copilot-cli/issues/5687)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-07

## 今日速览

过去 24 小时无新版本发布，社区重点集中在 **v2 核心稳定性、子代理/上下文压缩、桌面端连接与搜索、CLI 生命周期** 等方向。多个高关注度缺陷已有对应修复 PR，包括覆盖审批期间外部修改、首次响应前误压缩、HTTP 413 会话恢复及插件 OAuth 错误保留等。

## 社区热点 Issues

1. **恢复前台子代理执行**  
   用户希望子代理重新以前台方式运行，便于实时观察执行过程、输出及上下文变化，是当前讨论最热烈的功能需求。  
   [#64073](https://github.com/anomalyco/opencode/issues/64073) · 41 条评论 · 17 赞

2. **`OPENCODE_CONFIG_DIR` 意外替换全局配置目录**  
   v2 新旧配置加载器语义不一致：旧版将其视为额外目录，新版则可能替代 XDG 全局目录，导致用户配置无提示消失。已有 PR 增加警告，但兼容策略仍值得讨论。  
   [#32825](https://github.com/anomalyco/opencode/issues/32825) · 12 条评论 · 2 赞

3. **子代理在上下文压缩时持续失败**  
   子代理读取较大文件后频繁触发压缩失败，直接影响长上下文任务和代理编排的稳定性。  
   [#56862](https://github.com/anomalyco/opencode/issues/56862) · 11 条评论 · 4 赞

4. **macOS 原生应用无法添加 2.4+ 服务器**  
   同版本服务器之间使用密码或配对连接失败，影响桌面端统一管理云端 OpenCode 实例。  
   [#68725](https://github.com/anomalyco/opencode/issues/68725) · 8 条评论

5. **HTTP 413 后会话无法恢复**  
   内联图片等请求触发通用 `payload-too-large` 后，系统未按上下文溢出恢复，导致每次续聊均失败，即使仍有充足 token 容量。  
   [#53107](https://github.com/anomalyco/opencode/issues/53107) · 6 条评论 · 1 赞

6. **TUI 撤销操作可能不可逆提交回滚**  
   在 2.4.4 中，Esc 撤回和暂存撤销的某些路径会物理删除会话消息，且无法通过 `/redo` 恢复，属于高严重度数据可恢复性风险。  
   [#68216](https://github.com/anomalyco/opencode/issues/68216) · 6 条评论

7. **子代理首次执行前自动压缩并丢失任务提示**  
   子代理启动约 38ms 后即被压缩，摘要误判为“无对话”，导致原始任务丢失并执行无关操作；现有修复 PR 专门阻止首次响应前压缩。  
   [#68782](https://github.com/anomalyco/opencode/issues/68782) · 4 条评论

8. **`opencode run` 响应完成后不退出**  
   默认非 standalone 模式在请求完成后仍保持进程运行，而 `--standalone` 可正常退出，明显影响 CLI 自动化和 CI 集成。  
   [#68833](https://github.com/anomalyco/opencode/issues/68833) · 3 条评论

9. **Patch 审批期间静默覆盖外部编辑**  
   审批弹窗等待期间若用户或其他工具修改文件，批准后旧快照会覆盖新内容且仍报告成功，存在数据丢失风险。对应修复 PR 已提交。  
   [#60595](https://github.com/anomalyco/opencode/issues/60595) · 3 条评论

10. **禁用自动化后仍占用调度器租约**  
    `"automations": false` 虽停止任务执行，进程却继续续租 SQLite 调度器 leader lease，可能导致启用自动化后没有实例实际触发任务。  
    [#66713](https://github.com/anomalyco/opencode/issues/66713) · 2 条评论

## 重要 PR 进展

1. **防止 Patch 覆盖审批等待期间发生的修改**  
   记录更新或删除目标的精确字节内容，在应用前检测文件是否发生变化，避免静默丢弃外部编辑。  
   [#68837](https://github.com/anomalyco/opencode/pull/68837)

2. **保留 Promise 插件 OAuth 授权与刷新错误**  
   避免 `authorize`、`refresh` 的 Promise rejection 被包装成 Effect defect，使接口能够返回插件原始错误及正确错误类型。  
   [#68821](https://github.com/anomalyco/opencode/pull/68821)

3. **修复压缩 Hook 跨模型引发的无限自动压缩循环**  
   将 `native.messages` 窗口绑定到会话模型，而非压缩代理模型，避免恢复时模型不匹配而反复触发压缩。  
   [#68836](https://github.com/anomalyco/opencode/pull/68836)

4. **阻止会话在首次响应前自动压缩**  
   调整压缩估算逻辑，避免将完整请求及工具定义过早计入，从而保留子代理原始任务。  
   [#68805](https://github.com/anomalyco/opencode/pull/68805)

5. **从媒体数量及请求过大错误中恢复会话**  
   对 provider 返回的媒体过多和 `payload-too-large` 错误增加非破坏性恢复路径，覆盖 #53107 与相关媒体附件场景。  
   [#68824](https://github.com/anomalyco/opencode/pull/68824)

6. **为 `OPENCODE_CONFIG_DIR` 替换用户配置增加警告**  
   当该变量指向不同于用户级 XDG 配置目录的路径时记录警告，降低配置被静默替换的困惑。  
   [#62383](https://github.com/anomalyco/opencode/pull/62383)

7. **恢复 v2 的 doom-loop 检测能力**  
   将循环检测重新作为内部插件提供给 v2，帮助识别代理反复执行相同无效操作的场景，目前处于设计评审阶段。  
   [#61328](https://github.com/anomalyco/opencode/pull/61328)

8. **为 TUI Home 增加年度活动视图**  
   新增紧凑的贡献图式活动日历，并展示累计 token 和会话数量，提升长期使用统计能力。  
   [#68834](https://github.com/anomalyco/opencode/pull/68834)

9. **使用操作系统处理器打开本地文件链接**  
   TUI 中的本地绝对路径和 `file://` Markdown 链接不再只走 HTTP opener，可正确调用系统默认应用。  
   [#55769](https://github.com/anomalyco/opencode/pull/55769)

10. **按 TTL 回收空闲 Code Mode REPL**  
    为常驻内存解释器增加无损失空闲驱逐，并在 Location teardown 时清理资源，降低长期运行服务的内存占用。  
    [#68830](https://github.com/anomalyco/opencode/pull/68830)

## 功能需求趋势

- **子代理可观测性与前台执行**：社区希望实时查看子代理运行、取消过程及上下文，前台恢复是当前最突出的需求。  
  [#64073](https://github.com/anomalyco/opencode/issues/64073)

- **多服务器与跨设备会话管理**：桌面端配对、云端服务器接入、跨服务器 Recent 聚合，以及 iOS 端统一会话列表均受到关注。  
  [#68725](https://github.com/anomalyco/opencode/issues/68725) · [#65815](https://github.com/anomalyco/opencode/issues/65815)

- **桌面端搜索与导航增强**：完整的服务端会话搜索、消息前后导航自动聚焦，以及模型选择器的 Provider 分组折叠，反映出桌面信息架构持续完善。  
  [#68723](https://github.com/anomalyco/opencode/issues/68723) · [#66769](https://github.com/anomalyco/opencode/issues/66769) · [#68724](https://github.com/anomalyco/opencode/issues/68724)

- **模型与多模态能力**：视觉模型图片输入已关闭该需求，同时社区希望无会话生成接口支持 `system`、`messages` 和生成参数，以增强插件模型调用能力。  
  [#22469](https://github.com/anomalyco/opencode/issues/22469) · [#49549](https://github.com/anomalyco/opencode/issues/49549)

- **Git 工作流与变更安全**：审批期间外部修改保护、Review 标签明确 diff 左右侧，以及桌面会话使用 detached HEAD worktree 的可控性，是高频开发工作流诉求。  
  [#60595](https://github.com/anomalyco/opencode/issues/60595) · [#68814](https://github.com/anomalyco/opencode/issues/68814) · [#65784](https://github.com/anomalyco/opencode/issues/65784)

- **CLI 自动化可靠性**：进程退出、远程服务器无效目录报错、SDK 依赖安全，以及插件 OAuth 错误传播，直接影响脚本和 CI 使用。  
  [#68833](https://github.com/anomalyco/opencode/issues/68833) · [#62682](https://github.com/anomalyco/opencode/issues/62682) · [#68513](https://github.com/anomalyco/opencode/issues/68513) · [#68819](https://github.com/anomalyco/opencode/issues/68819)

## 开发者关注点

- **上下文压缩可靠性是首要风险**：首次响应前误压缩、压缩后丢失任务、跨模型 Hook 无限循环，以及大文件读取触发压缩失败，说明压缩估算、摘要生成和恢复机制仍需系统性加固。
- **会话可恢复性与数据安全**：HTTP 413、媒体过多、取消压缩和 TUI 不可逆撤销等问题反复出现；开发者普遍要求错误发生后会话能够无损续接。
- **并发编辑必须显式检测**：Patch 审批期间覆盖外部修改被列为高严重度缺陷，社区期待工具在执行前验证文件版本，并在冲突时停止而非静默写入。
- **桌面端与远程服务器体验存在断层**：配对、二维码、服务添加、跨平台搜索和服务器会话聚合等问题集中出现，表明桌面 UI 与 v2 服务端协议仍需加强兼容。
- **插件与 SDK 的错误语义需要稳定**：OAuth rejection 被转换为 defect、依赖版本触发安全告警，反映插件作者希望获得可区分、可传播且向后兼容的错误接口。
- **CLI 需要更适合自动化**：响应完成后不退出、无效 cwd 无限等待等问题会直接拖慢 CI；开发者期待命令具备确定性的退出行为和明确的错误提示。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-12-07

## 今日速览

过去 24 小时没有新版本发布，但仓库集中推进了 ACP 集成、进程取消、TUI 稳定性与 CI 质量治理。Issue 热点主要围绕 Provider/模型配置、测试隔离与 flaky 测试、TUI 交互和跨平台兼容性展开，其中多数高讨论 Issue 已被关闭，显示近期问题处理与合并节奏较快。

## 社区热点 Issues

1. **Memory sidecar 后端应支持当前 Provider**
   - 记忆 sidecar 原本优先选择 OpenAI/Claude，未充分尊重用户当前 Provider；过期 Codex OAuth 凭据还可能干扰选择。
   - 评论 15、点赞 1，讨论度居首，直接影响后台记忆任务的成本、稳定性和凭据兼容性。
   - [Issue #679](https://github.com/1jehuang/jcode/issues/679)

2. **通过 `/mcp` 交互启用或禁用 MCP Server**
   - 拟在 TUI 中提供 MCP 开关，并将状态持久化到 `~/.jcode/mcp.json`，同时即时刷新运行时配置。
   - 评论 14、点赞 2，是提升 MCP 可发现性和日常管理效率的核心需求。
   - [Issue #835](https://github.com/1jehuang/jcode/issues/835)

3. **`/theme` 命令与自定义主题**
   - 支持内置主题切换，以及从 `~/.jcode/themes/<name>.toml` 加载自定义配色。
   - 评论 13，反映用户对主题个性化、跨环境一致性的持续需求。
   - [Issue #836](https://github.com/1jehuang/jcode/issues/836)

4. **Master 上存在 5 个环境变量隔离导致的测试失败**
   - Provider profile 和 OpenRouter 环境变量会污染测试，涉及 5 个预先存在的失败。
   - 评论 11；问题虽主要属于测试债务，但直接影响开发环境与 CI 的可信度。
   - [Issue #978](https://github.com/1jehuang/jcode/issues/978)

5. **`@file` 补全与 frecency 排序**
   - 在 Prompt 中输入 `@` 后提供文件路径选择，结合 Git 跟踪文件、忽略目录懒扫描及使用频率排序。
   - 评论 11、点赞 1，是提升大型代码仓库中上下文引用效率的重要交互。
   - [Issue #837](https://github.com/1jehuang/jcode/issues/837)

6. **TUI 信息组件滚动时跳动、隐藏和闪烁**
   - 模型、上下文、用量与 KV Cache 信息由多个显示系统分别渲染，滚动时产生位置冲突和视觉闪烁。
   - 评论 11，反映 TUI 信息架构需要统一，而不仅是单独修补某个组件。
   - [Issue #583](https://github.com/1jehuang/jcode/issues/583)

7. **Swarm Agent 未继承当前会话模型**
   - 未显式配置 `agents.swarm_model` 时，Swarm Agent 可能使用硬编码或随机模型，而非当前会话模型。
   - 评论 10；模型继承不一致会直接影响成本、输出质量及多 Agent 行为可预测性。
   - [Issue #981](https://github.com/1jehuang/jcode/issues/981)

8. **共享网关下重试策略过于激进**
   - 默认仅重试 3 次、退避为 2/4/6 秒，遇到共享网关 `429` 时可能过早终止 Agent。
   - 评论 10；需求聚焦于可配置最大尝试次数、退避策略及 `Retry-After` 支持。
   - [Issue #677](https://github.com/1jehuang/jcode/issues/677)

9. **自定义 OpenAI-compatible Provider 配置能力不足**
   - 拟补齐每模型 `display_name`、reasoning 覆盖与 effort 映射、`max_output_tokens`、成本以及 Provider 显示名。
   - 评论 9、点赞 2，显示兼容 OpenCode 配置语义和自托管网关仍是重要需求。
   - [Issue #571](https://github.com/1jehuang/jcode/issues/571)

10. **TUI 测试存在锁顺序导致的间歇性死锁**
    - 固定 todo 测试先获取渲染锁，而 idle-animation 测试先持有环境锁并等待渲染锁，形成 ABBA 死锁。
    - 评论 6；这是全量 TUI 测试偶发卡住的关键根因，也暴露出测试锁顺序缺少统一约束。
    - [Issue #1828](https://github.com/1jehuang/jcode/issues/1828)

## 重要 PR 进展

1. **ACP：纯文本通知、子 Agent 状态、历史会话与会话过滤**
   - 整合四项 ACP 修复：通知改为纯文本并保留会话上下文，向宿主转发子 Agent 状态，为新会话增加来源标记，并支持会话过滤。
   - 当前仍为 **OPEN**，是当日最值得持续跟踪的 PR。
   - [PR #2590](https://github.com/1jehuang/jcode/pull/2590)

2. **清理 Master 的 Clippy、可见性、恢复测试契约与预算棘轮**
   - 集中处理 Clippy `-D warnings`、恢复附加逻辑可见性、resume 测试契约以及代码规模预算回退。
   - 有助于恢复主分支质量门槛，降低后续 PR 因存量问题持续变红的风险。
   - [PR #2586](https://github.com/1jehuang/jcode/pull/2586)

3. **Windows 取消后台进程时清理完整进程树**
   - 在保留协作式取消的同时修复 `taskkill` 竞态，避免后台 Shell 的子进程残留或误报失败。
   - [PR #2006](https://github.com/1jehuang/jcode/pull/2006)

4. **Unix 超时命令转为后台后支持取消进程组**
   - 将既有进程组保护复用于前台超时命令，避免超时 Shell 的子进程继续运行。
   - [PR #2114](https://github.com/1jehuang/jcode/pull/2114)

5. **ACP 工具结果中的图片转发给客户端**
   - 将工具生成的图片从 `SidePaneImages` 映射为原生 ACP 图片内容，同时保留工具结果文本。
   - 提升了 ACP 客户端读取图片及多模态工具结果的完整性。
   - [PR #2113](https://github.com/1jehuang/jcode/pull/2113)

6. **Swarm 等待与历史响应匹配**
   - `GetHistory` 请求不再误接收先到达的 Swarm 状态广播，而是等待匹配的历史或错误响应。
   - 修复本地传输场景下的协议竞态。
   - [PR #2007](https://github.com/1jehuang/jcode/pull/2007)

7. **保留服务端上报的真实上下文窗口**
   - 防止后续客户端刷新用模型族估算值覆盖服务端实际值，例如把 196,608 token 错显示为 262,144 token。
   - [PR #2128](https://github.com/1jehuang/jcode/pull/2128)

8. **TUI 原生会话按来源正确标识**
   - 将原生快照标记为 Jcode，外部 transcript 由各自加载器提供标签，避免将 Jcode 会话误归类为 OpenCode。
   - [PR #2218](https://github.com/1jehuang/jcode/pull/2218)

9. **Swarm Worker 模型目录显示配置的 `swarm_effort`**
   - 修复 Worker 会话记录为 `medium`、但模型选择器和状态栏显示 `low` 的不一致问题。
   - [PR #2349](https://github.com/1jehuang/jcode/pull/2349)

10. **Windows 键盘布局下正确识别 Ctrl 快捷键**
    - 将西里尔字母等非拉丁字符映射到对应 Latin 快捷键，修复俄语布局下 Ctrl+C 无法中断流式输出等问题。
    - [PR #2255](https://github.com/1jehuang/jcode/pull/2255)

## 功能需求趋势

- **Provider 与模型生态**：支持 GPT-6.1 Terra、Bedrock 目录选择、OpenAI-compatible Provider 配置、模型显示名、reasoning effort、成本和上下文窗口准确展示。
- **Agent 与多 Agent 编排**：Swarm Agent 继承会话模型，配置 `swarm_effort`，改进历史请求协议竞态，并转发子 Agent 状态。
- **MCP 可管理性**：提供 `/mcp` 动态开关与持久化，提升 MCP Server 的启停和状态可见性。
- **TUI 交互效率**：`@file` 文件补全与 frecency 排序、`/theme` 自定义主题、运行时模型信息展示、隐藏 TPS 行。
- **后台任务可靠性**：记忆 sidecar 的后端与 reasoning effort 可配置，重试退避策略可配置，共享网关下避免过早终止。
- **跨平台与协议兼容**：Windows 进程树清理、macOS/iTerm2 键盘输入修复、Unix 进程组取消、ACP 图片转发与 herdr-webui 安全字形渲染。
- **可观测性与集成**：通过 OSC 9 输出 Agent 进度，支持 herdr 状态检测，并避免依赖脆弱的屏幕文本抓取。

## 开发者关注点

- **Provider 行为必须可预测**：用户希望记忆、Swarm 和当前会话遵循一致的模型与凭据策略，不应因残留 OAuth 或硬编码回退而静默切换后端。
- **共享网关的稳定性不足**：固定 3 次重试和短退避无法应对 `429`；重试次数、退避、`Retry-After` 与网关限流策略成为实际部署痛点。
- **TUI 测试稳定性是当前工程重点**：环境变量污染、`JCODE_HOME` 竞态、锁顺序死锁、平台专属断言和旧断言漂移频繁拖累全量测试。
- **主分支质量门槛需要持续维护**：格式漂移、Clippy、依赖安全告警、预算回退和主机安装器测试问题多次导致 CI 变红。
- **信息展示应统一且稳定**：模型、上下文、用量、TPS、effort 等信息需要来自单一可信来源，避免估算值覆盖真实值或多套 HUD 相互竞争。
- **后台进程生命周期不可泄漏**：Windows 子进程树、Unix 超时进程组以及并发工作区锁都要求在取消、超时和并发场景下可靠清理。
- **ACP 正在补齐完整代理体验**：图片、通知、子 Agent 状态、会话来源及过滤能力，是外部宿主集成近期最集中的建设方向。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# pi 社区动态日报｜2026-12-07

> 数据范围：`earendil-works/pi` 过去 24 小时更新的 Issues 与 Pull Requests。

## 1. 今日速览

今日社区重点集中在 **TUI 渲染与复制正确性、扩展 API 能力、模型/供应商兼容性，以及长任务可靠性**。多个已关闭问题已有对应修复进入或完成开发，包括 Unicode 宽度计算、Tab 换行、OpenAI Responses API 工具结果归一化等。

同时，1.8.0 相关反馈暴露了启动性能、SSE 超时、自动重试计费风险、类型声明兼容和 MCP OAuth 等问题；此外，社区继续推动多模态输入、可配置摘要模型、扩展化编辑器与原生终端滚动体验。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **扩展注册的模型供应商在新会话中偶发不生效**  
   新会话可能忽略 `defaultProvider/defaultModel`，转而使用其他供应商的默认模型，影响会话可复现性与模型路由。讨论持续、关注度较高。  
   [#8810](https://github.com/earendil-works/pi/issues/8810)

2. **`prompt` RPC 尚不支持音频和视频内容**  
   现有 `images` 能力无法覆盖视频、音频输入，直接限制 Gemma 4、GPT-4o 等多模态模型在 RPC 工作流中的使用。Issue 获得 16 条评论和 8 个赞，讨论热度最高。  
   [#3200](https://github.com/earendil-works/pi/issues/3200)

3. **自定义模型数量过多导致启动时间呈平方级增长**  
   `models.json` 中约 6,600 个模型时，Raspberry Pi 4 启动 TUI 超过 3 分钟，CPU 持续占满，暴露模型默认值查找的扩展性瓶颈。  
   [#12867](https://github.com/earendil-works/pi/issues/12867)

4. **自动重试可能重复执行已计费的托管工具调用**  
   流中断后自动重试可能再次触发 OpenAI `web_search` 等托管工具，带来重复费用和副作用，属于可靠性与成本控制问题。  
   [#12884](https://github.com/earendil-works/pi/issues/12884)

5. **Agent 缺少针对“等价重复工作”的循环保护**  
   模型通过改变调用表面形式，重复执行同一类搜索，实测出现 390 次 grep 调用；当前机制只拦截连续完全相同的调用，无法识别语义上的循环。  
   [#12879](https://github.com/earendil-works/pi/issues/12879)

6. **TUI 复制长代码块后会得到被破坏的命令**  
   渲染阶段硬换行使复制结果包含额外换行，粘贴后不再是可执行命令；相关软换行与硬换行语义问题已通过多个 Issue 持续追踪。  
   [#11660](https://github.com/earendil-works/pi/issues/11660)  
   [#8019](https://github.com/earendil-works/pi/issues/8019)

7. **`beforeRequest` Hook 无法真正阻止请求发送**  
   Hook 抛出异常后仍会继续执行后续处理器并发送请求，开发者无法通过 `GenerationHooks.beforeRequest` 实现审批、策略拦截或取消。  
   [#11055](https://github.com/earendil-works/pi/issues/11055)

8. **llama.cpp Provider 的推理等级与卸载后 thinking 支持不完整**  
   `reasoning_effort` 等级未正确映射，模型卸载时还会丢失 thinking 状态，影响本地模型与分级推理场景。  
   [#10702](https://github.com/earendil-works/pi/issues/10702)

9. **MCP OAuth 授权失败会清除原本有效的凭据**  
   `authorizeMcp` 在 `invalid_client` 等错误下仍重试授权码交换，可能擦除可用 Token 并掩盖真实错误，降低 MCP 集成的可恢复性。  
   [#12873](https://github.com/earendil-works/pi/issues/12873)

10. **终端原生滚动体验退化，扩展选择器还缺少阻塞状态豁免**  
    1.8.0 中原生 scrollback 出现卡顿，用户希望恢复默认原生滚动；扩展选择器则无法选择不报告 OSC 7501 “blocked” 状态，限制自动化 UI 集成。  
    [#12862](https://github.com/earendil-works/pi/issues/12862)  
    [#12292](https://github.com/earendil-works/pi/issues/12292)

## 4. 重要 PR 进展

1. **扩展加载时注册编辑器和 Footer 组件**  
   新增 `registerEditor()`、`registerFooter()` API，并在首个 UI 帧前应用自定义组件，避免内置组件闪现；现有运行时设置接口继续保留。  
   [#12885](https://github.com/earendil-works/pi/pull/12885)

2. **优化 Unicode 宽度计算快速路径**  
   将框线字符和块元素纳入 `visibleWidth` 快速路径，减少 framed transcript 对 `Intl.Segmenter` 的依赖及缓存抖动。  
   [#12883](https://github.com/earendil-works/pi/pull/12883)

3. **Tab 按可见宽度正确展开**  
   修复 `wrapTextWithAnsi` 中 Tab 与三个空格换行结果不一致的问题，修复 TUI 换行后出现多余空行。  
   [#12882](https://github.com/earendil-works/pi/pull/12882)

4. **OpenAI Responses API 工具结果归一化**  
   对非数组或格式异常的工具结果内容进行标准化，避免上游触发“必须为字符串或数组”的验证错误。  
   [#12877](https://github.com/earendil-works/pi/pull/12877)

5. **Subagent 仅向子进程转发其可解析的模型**  
   避免向使用 `--no-extensions` 的子 Agent 转发由父进程扩展注册的模型，改善 Provider/model 参数解析与启动稳定性。  
   [#12859](https://github.com/earendil-works/pi/pull/12859)

6. **摘要模型与思考等级可配置**  
   允许分别配置上下文压缩和分支摘要所使用的模型及 thinking level，并处理压缩阶段的上下文窗口限制错误。  
   [#7602](https://github.com/earendil-works/pi/pull/7602)

7. **交互式 `/reload` 刷新 scoped models**  
   `enabledModels` 变化无需重启即可生效；显式传入 `--models` 时仍保持启动参数的优先级。  
   [#12278](https://github.com/earendil-works/pi/pull/12278)

8. **通过 Onboarding 从备份恢复新 Pi**  
   在首次配置流程中引入备份恢复能力，属于安装、迁移与灾难恢复体验的重要增强。  
   [#12825](https://github.com/earendil-works/pi/pull/12825)

9. **修复 TUI ANSI 长度计算吞掉可见文本**  
   修正 CSI 序列扫描逻辑，避免在非 `m/G/K/H/J` 结尾的控制序列后错误丢弃正常文本。  
   [#12872](https://github.com/earendil-works/pi/issues/12872)

10. **思考块支持流式展示、完成时折叠**  
    提议新增 `hideThinkingBlock: "after-stream"`，让 thinking 在流式阶段实时显示、结束后自动折叠，同时保持点击和 `Ctrl+T` 行为。  
    [#12871](https://github.com/earendil-works/pi/issues/12871)

## 5. 功能需求趋势

- **多模态能力扩展**：RPC `prompt` 需要支持音频、视频，与现有图片输入形成统一的多模态接口。
- **扩展 API 增强**：编辑器、Footer、Picker 可定制；Hook 需要能够真正中止请求；阻塞工具调用需要携带详细结果。
- **TUI 渲染与复制可靠性**：Unicode 宽度、Tab 展开、ANSI 解析、软硬换行、相对 Markdown 链接及代码块复制是持续热点。
- **长会话与上下文管理**：社区希望在压缩、分支摘要和跨会话交接中提供更可控、可恢复且尽量无损的机制。
- **模型与 Provider 生态兼容性**：重点包括 llama.cpp、OpenAI Responses/Codex、扩展注册 Provider，以及运行时刷新模型配置。
- **长任务可靠性与成本控制**：需要更智能的循环检测，并区分网络错误、工具副作用和可安全重试的操作。
- **性能与可扩展性**：大量自定义模型导致启动退化，厂商网关和大型模型目录需要更高效的索引与默认模型查找。
- **原生终端体验**：恢复流畅 scrollback，并改善关闭、恢复命令和终端集成的退出状态语义。
- **企业级扩展能力**：备份恢复、无损归档交接及确定性的上下文转移受到关注。

## 6. 开发者关注点

开发者反馈集中在以下痛点：

1. **状态正确性优先于“看起来可用”**：默认模型偶发漂移、Hook 无法中止请求、有效 OAuth Token 被清除，均可能让自动化流程产生不可预测行为。
2. **重试必须有副作用意识**：尤其是 OpenAI 托管搜索等可能计费或执行外部操作的工具，不能仅依据“连接错误可重试”统一处理。
3. **TUI 的显示、宽度与复制语义需要统一**：渲染层中的硬换行、软换行、Tab、ANSI 和 Unicode 宽度处理，必须与最终复制结果保持一致。
4. **扩展系统需要明确、可预测的生命周期**：Provider、Editor、Footer 和 Hook 的注册、加载及执行时机应稳定，且失败应真正阻止后续动作。
5. **规模增长不能带来明显启动惩罚**：数千模型、大量 MCP 工具和长上下文场景，需要避免平方级查找、全量扫描和无差别建议。
6. **本地与第三方模型兼容性仍需加强**：重点诉求是完整支持 reasoning/thinking 参数、模型模板差异、扩展注册模型及供应商特定协议。
7. **会话连续性受到重视**：社区希望跨重启、压缩、分支及子 Agent 传递上下文时，保留可审计记录并减少信息损失。
8. **安全与依赖治理同步升温**：1.8.0 依赖存在 `ws` 与 `minimatch` 安全公告，同时 Node 25/26 类型升级暴露了声明文件兼容问题。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*