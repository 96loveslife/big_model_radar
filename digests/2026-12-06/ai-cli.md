# AI CLI 工具社区动态日报 2026-12-06

> 生成时间: 2026-12-06 06:50 UTC | 覆盖工具: 8 个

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

# AI CLI 生态横向对比分析报告

**观察周期：2026-12-06；范围：各项目 GitHub 过去 24 小时社区活动**

## 1. 生态全景

当前 AI CLI 已从“能否完成编码任务”进入“能否可靠、持续、可控地完成生产任务”的竞争阶段，核心矛盾从模型能力转向状态准确性、权限、安全、跨平台兼容和服务可观测性。各工具普遍在强化子代理、IDE 集成、动态配置及上下文效率，但后台任务“假成功”、模型容量误报、限额不透明和安装/升级回归仍是高频阻断点。技术路线正明显分化为两类：Codex、Gemini CLI、jcode 偏代理编排与动态自治，Claude Code、Copilot CLI、Pi 偏终端工作流与扩展生态，OpenCode 则同时强化 Core 性能、Desktop 和多 Provider 路由。与此同时，MCP、企业认证、OAuth、GitHub App 授权及跨端会话同步，正成为新的通用集成层和主要兼容性战场。

---

## 2. 各工具活跃度对比

> 活跃度数据按日报披露口径汇总；“Issue/PR 数”指过去 24 小时获得更新的条目数，不等同新建数量。

| 工具 | Issues 更新数 | PR 更新数 | Release 情况 | 今日活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 至少 11 条热点条目 | 1 条 | 无新版本 | **高**：热点集中，但仓库更新量偏低 |
| **OpenAI Codex** | 至少 14 条热点条目 | 13 条 | 8 个 Rust alpha 预发布版 | **极高**：代码与发布双高 |
| **Gemini CLI** | 50 条 | 28 条 | 1 个 Nightly | **极高**：当日最活跃之一 |
| **GitHub Copilot CLI** | 至少 10 条热点条目 | 1 条 | 无新版本 | **中**：问题反馈集中，代码活动较少 |
| **Kimi Code CLI** | 0 | 0 | 无 | **静默** |
| **OpenCode** | 至少 10 条热点条目 | 10 条 | 无新版本 | **高**：核心重构密集 |
| **jcode** | 49 条 | 27 条 | 未披露新版本 | **极高**：多代理与 CI 修复并行 |
| **pi** | 至少 10 条热点条目 | 6 条 | 无新版本 | **中高**：针对性修复活跃 |

### 活跃度解读

- **Gemini CLI、jcode、OpenAI Codex** 是当日工程活动最活跃的三项，分别达到 **28、27、13 条 PR**，表明这些项目正处于密集功能开发和缺陷收敛阶段。
- **OpenCode** 虽无新版本，但 10 条 PR 集中于会话搜索、Provider 快照、SQLite、OAuth、Relay 与文件监听，明显属于 Core 架构级重构。
- **Claude Code** 和 **Copilot CLI** 的主要矛盾是生产可用性回归：前者集中于 Chrome 安全策略误拦截、Linux 沙箱和会话异常；后者集中于 Windows 升级、Entra 登录和 MCP OAuth。
- **Kimi Code CLI** 当日无社区活动，样本不足以判断项目整体活跃度，但至少表明其近期公开迭代信号较弱。

---

## 3. 共同关注的功能方向

### 3.1 IDE 原生集成：从侧边栏工具走向完整工作区

多个工具都在补齐 VS Code 或编辑器原生能力：

- **OpenAI Codex**：支持将 Codex 会话作为完整编辑器标签打开，并增强文件变更摘要、Last Turn Diff 和内联审阅。
- **OpenCode**：官方 VS Code 扩展是当日最受期待的功能之一，获得 **168 个点赞、44 条评论**；诉求还包括侧边栏、选中代码上下文、Diff 审查和权限提示。
- **jcode**：通过 ACP 实现 `session/list`、会话恢复、子代理状态、后台通知和计划更新。
- **Claude Code**：原生 VS Code 扩展补齐当前会话文本搜索。
- **Pi**：扩展 API 关注 transcript 定位、书签和消息跳转。

**趋势判断：** IDE 扩展正在从“命令入口”升级为“会话、上下文、权限、Diff、后台任务”的统一控制面。

### 3.2 子代理可靠性与状态可观测性

- **Gemini CLI**：子代理达到 `MAX_TURNS` 后仍返回 `success/GOAL`，Generalist Agent 可能永久卡死。
- **jcode**：Swarm 成员可能永久停留在非终态；后台 Bash 非零退出仍被报告为成功。
- **Codex**：持续增加并发槽位可见性、任务级推理强度和子代理并发配置。
- **Claude Code**：Cowork/Remote Control 会话模式和插件生命周期不一致。
- **OpenCode**：关闭应用后后台 Agent 仍继续执行。
- **Pi**：子代理模型转发会破坏扩展动态注册的 Provider。

**共同诉求：** 子代理必须具备明确的终态、真实退出码、超时、取消、恢复和持久化状态，不能只依赖模型自行声明“完成”。

### 3.3 权限精细化与无人值守安全

- **Codex**：`codex exec` 希望仅批准 MCP 工具，而非关闭整个 sandbox。
- **Gemini CLI**：关注 OS 沙箱、破坏性 Git/数据库操作保护，以及常见命令的安全误报。
- **Claude Code**：Computer-use 与移动端权限流程需要预授权或更清晰的执行确认。
- **OpenCode**：审批弹窗抢占输入焦点，可能误选“始终允许”。
- **jcode**：修复 Vault 凭据接口未绑定授权 Provider 的安全漏洞。

**共同方向：** 从“全允许/全拒绝”转向按工具、网络、目录、操作类型和任务范围授权。

### 3.4 MCP 与企业认证兼容性

- **Gemini CLI**：补齐协议版本 Header、Session ID、`structuredContent`、环境变量单次展开。
- **Copilot CLI**：OAuth discovery 忽略自定义 headers，并需要自定义 redirect path。
- **Pi**：统一 `/mcp` 与 Provider 认证语义。
- **Codex**：MCP 工具非交互授权和细粒度沙箱。
- **jcode**：Provider 路由、授权绑定及 API Key 池。

**共同方向：** MCP 的难点已从“能否连接”转向企业网关、OAuth、动态注册、权限边界和多租户密钥治理。

### 3.5 上下文效率与长会话稳定性

- **Codex**：环境详情、`request_user_input` 和工具快照改为按需加载，减少初始提示词体积。
- **Gemini CLI**：增加低收益压缩收敛保护、`web_fetch` 总超时，并推动 AST 感知读取。
- **Claude Code**：希望压缩后保留常驻规则与任务状态，并显示 Token 占用来源。
- **OpenCode**：请求前需要裁剪过多图片，避免超过 Provider 数量限制。
- **Pi**：关注长上下文、推理强度以及压缩不中止当前 turn。

**共同方向：** 从“无限追加上下文”转向预算化、延迟加载、结构化读取和可恢复压缩。

### 3.6 跨端上下文与任务连续性

- **Claude Code**：希望 Claude.ai 对话、Artifacts 和任务上下文直接进入 Claude Code。
- **Codex**：云任务、本地任务与跨 Projects 体验继续融合。
- **jcode**：ACP 会话发现和恢复使终端会话可被 IDE 客户端接管。
- **OpenCode**：用户希望 Session Pause、后台任务和前台 Subagent 可控切换。

**共同诉求：** 用户希望同一任务可以跨 CLI、IDE、Desktop、云端和移动端继续执行，而不是重新描述上下文。

### 3.7 跨平台兼容与发布可靠性

- **Claude Code**：Linux seccomp、Nix、`/proc/self/setgroups`、macOS 睡眠断言。
- **Codex**：Windows 更新后本地命令完全失效，并伴随任务栏、Diff 消失等回归。
- **Copilot CLI**：Windows Desktop Sandbox 配置超时；macOS Entra 窗口无法输入。
- **OpenCode**：Windows 黑窗闪烁、旧 CPU 因 SSE4.2 无法启动。
- **jcode**：Windows 编译、`windows-sys` feature、Bash 环境继承。
- **Pi**：PowerShell 5.1 stdout 刷新、Windows Terminal RTL 排版。

多个项目同时出现平台专属回归，说明桌面端和 CLI 的跨平台测试仍是行业短板。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 主要技术路线与差异化 |
|---|---|---|---|
| **Claude Code** | 终端编码代理、Claude in Chrome、Desktop、Cowork、跨产品上下文 | 深度使用 Anthropic 生态、希望浏览器与仓库联动的开发者 | 以 Claude 产品矩阵为壁垒；强调 Claude.ai、Code、Desktop、Cowork、移动端协同。当前短板是安全策略误伤和会话一致性 |
| **OpenAI Codex** | 终端代理、Code Mode、云任务、多代理、桌面端 | 大规模使用 ChatGPT/Codex、需要 CI 与云端环境的团队 | 以 Code Mode、动态配置和上下文延迟加载推进“自主但可控”的代理架构；工程迭代极快，但限流和跨平台问题突出 |
| **Gemini CLI** | 多 Agent、Browser Agent、Skills、MCP、代码库探索 | Google AI/Cloud 用户、偏好 Gemini 模型和 MCP 扩展的开发者 | 强调 Agent 自治调度、AST 工具和 OS 沙箱；当前重点是把代理能力从“存在”提升到“自动发现、可靠完成” |
| **GitHub Copilot CLI** | GitHub 生态入口、远程会话、MCP、模型与子代理 | GitHub Copilot 用户、企业开发者和远程开发团队 | 依托 GitHub 身份、仓库和组织治理，重点补齐远程开发及企业 MCP；当前产品边界受策略和认证一致性制约 |
| **OpenCode** | 多 Provider、Desktop、CLI、会话管理、Relay 与本地服务 | 希望摆脱单一供应商、需要自托管或多模型切换的用户 | 开放 Provider 路线突出，Core 性能、OAuth、SQLite、Relay 与决策模型同步推进；自由度高，但生命周期和兼容性复杂度也高 |
| **jcode** | ACP 客户端、Swarm 多代理、移动端/API、共享服务 | ACP/IDE 集成用户、多代理编排及共享部署场景 | 以 ACP 状态同步、Swarm 生命周期、租户安全和 API Key 池为核心；更像面向编排平台的工程型代理运行时 |
| **pi** | 轻量终端代理、扩展 API、Provider 注入、TUI 编辑能力 | 重视可编程性、终端体验和自建 Provider 的个人开发者/极客 | 扩展驱动、Provider 动态注册和 TUI 热路径优化明显；创新灵活，但 provider 跨进程边界和文档一致性仍需加强 |
| **Kimi Code CLI** | 公开信息显示当日无活动 | 无法仅凭当前样本判断 | 当前缺少足够社区信号，暂不宜与其他项目做成熟度判断 |

### 定位差异总结

- **最强调生态闭环：Claude Code**
- **最强调自主配置与 Code Mode：OpenAI Codex**
- **最强调多 Agent/MCP/AST 工具链：Gemini CLI**
- **最强调 GitHub 企业入口与远程开发：GitHub Copilot CLI**
- **最强调 Provider 开放性与 Core 性能：OpenCode**
- **最强调 ACP、Swarm 和多租户编排：jcode**
- **最强调可编程扩展与终端交互：pi**

---

## 5. 社区热度与成熟度

### 5.1 社区热度

**第一梯队：Gemini CLI、jcode、OpenAI Codex**

- Gemini CLI：50 个 Issue 更新、28 个 PR 更新。
- jcode：49 个 Issue 更新、27 个 PR 更新。
- Codex：至少 14 个热点 Issue、13 个 PR，并在 24 小时内发布 8 个 alpha 版本。

这些项目的共同特征是：Issue 数量大、修复 PR 密集、架构变化快，社区处于高频开发期。

**第二梯队：OpenCode、Claude Code**

- OpenCode 核心重构密集，社区热点集中在免费额度、Desktop、Windows 和会话生命周期。
- Claude Code 的单个回归问题热度极高，如 Amazon/AWS 阻断达到 **85 条评论、75 个赞**，跨产品上下文需求达到 **33 条评论、142 个赞**。
- 两者都拥有明确且活跃的核心用户群，但 OpenCode 更偏工程重构，Claude Code 更偏产品生态反馈。

**第三梯队：Copilot CLI、pi**

- Copilot CLI 的热点问题较集中，但当日仅 1 条 PR 更新；社区仍在消化桌面升级、认证与远程策略问题。
- pi 当日 6 条 PR 更新，多项问题已快速关闭，说明小团队修复响应积极，但总体公开体量不及前三项。

**观察不足：Kimi Code CLI**

当日无 Issues、PR 或 Release 活动，不能将其直接判断为低成熟度，只能说明其近期公开社区信号较弱。

### 5.2 成熟度判断

| 成熟度层级 | 工具 | 依据 |
|---|---|---|
| **成熟产品、回归治理期** | Claude Code、Codex、Gemini CLI、Copilot CLI | 用户规模大、产品面广；问题主要集中于策略、升级、跨平台和生产可靠性 |
| **快速工程化阶段** | OpenCode、jcode | 架构重构和功能扩张快，状态机、性能、部署与协议兼容仍在快速收敛 |
| **小而灵活的快速迭代阶段** | pi | 针对性修复快、扩展导向强，但 provider 边界、错误语义和 API 一致性仍在建设 |
| **当前样本不足** | Kimi Code CLI | 当日无公开活动，暂不能评估 |

---

## 6. 值得关注的趋势信号

### 信号一：行业评价标准从“生成质量”转向“状态可信度”

多个项目同时出现“任务失败但报告成功”：

- Gemini CLI 的 `MAX_TURNS` 被包装成 `GOAL`。
- jcode 的后台 Bash 非零退出被记为成功。
- Codex 的模型容量错误可能被误判为账户限制。
- OpenCode 的异常 Tool Result 可使整个 Session 卡死。

**参考价值：** 评估代理工具时，应优先检查退出码、终态、错误分类和恢复机制，而不是只看最终文本是否流畅。

### 信号二：上下文优化正在从“压缩”转向“按需加载”

Codex 延迟加载环境信息和工具，Gemini CLI 推动 AST 读取与压缩收敛，其他项目也关注 Token 来源可视化。

**参考价值：** 新一代 CLI 的核心工程能力之一，是按任务动态构建最小工具集和工作区上下文，而不是把全部 schema、环境和历史永久注入提示词。

### 信号三：多代理成为标配，但代理生命周期仍是最大缺口

Swarm、Subagent、后台任务、Code Mode 和 Agent 并发控制正在快速普及。与此同时，永久卡死、假完成、状态不持久化、跨进程 Provider 不可见等问题密集出现。

**参考价值：** 企业采用时应将子代理状态机、租约、超时、幂等性、持久化和可观测性视为基础能力，而非后续增强项。

### 信号四：权限模型正在从二元开关走向细粒度策略

Codex 的 MCP 单独授权、Claude 的预授权、OpenCode 的焦点隔离，以及 Gemini 的破坏性操作保护，均指向同一方向。

**参考价值：** CI 和无人值守场景不能长期依赖 `dangerously bypass` 一类全局绕过，应采用“沙箱默认开启 + 工具级白名单 + 目录/网络/操作约束”。

### 信号五：MCP 已成为企业集成瓶颈

协议 Header、Session ID、结构化内容、OAuth discovery、自定义 redirect path、Provider 授权和 Key 池均出现实际问题。

**参考价值：** 评估 MCP 工具时，应重点验证企业 API Gateway、OAuth 动态注册、请求头注入、会话保持和多租户隔离，而不只是测试一个公共 MCP Server。

### 信号六：跨端连续性正成为用户留存核心

Claude.ai→Code、Codex Cloud→本地、ACP 会话接管、OpenCode Session Pause 等需求，都表明用户开始把代理视为持续任务系统，而非一次性聊天工具。

**参考价值：** 未来竞争重点可能从“单轮编码效果”转向任务迁移、断点恢复、跨设备审批和多端一致性。

### 信号七：桌面端升级质量成为信任风险区

Codex、Copilot CLI 和 OpenCode 均出现更新后命令失效、Sandbox 超时、旧 CPU 崩溃或任务栏异常。

**参考价值：** 对 CLI/Desktop 工具进行生产部署时，应采用灰度发布、可回滚二进制、版本兼容矩阵和启动自检，而不是直接跟随 latest/stable 自动升级。

### 信号八：免费额度与容量限制正成为用户信任问题

Codex 的账户级容量错误和 Plus 权益争议、OpenCode 的 Free Tier 重置失效，均获得高热度反馈。

**参考价值：** 模型路由必须向用户区分订阅额度、速率限制、模型容量、区域容量和账户故障，并给出预计恢复时间；模糊的“额度已用尽”或长退避会直接削弱生产可用性。

---

## 决策建议

- **优先关注生产稳定性**：Codex、Gemini CLI、Claude Code 的功能面已较完整，当前应重点评估容量错误、沙箱策略、任务终态和平台回归。
- **需要多 Provider 或自托管**：OpenCode 路线更开放，但需同步评估会话恢复、Windows 兼容、额度透明度和部署复杂度。
- **需要多代理编排或 ACP 集成**：jcode 的协议和状态同步投入最集中，但项目仍处快速收敛期，建议锁定版本并验证升级。
- **需要扩展驱动和终端定制**：pi 的扩展 API 与 TUI 路线灵活，适合技术型用户，但需自行补足部分企业集成和错误治理。
- **不建议仅依据短期社区热度选型**：Kimi Code CLI 当前样本不足；Codex、Gemini CLI 的高活跃度既代表执行力，也意味着版本变化和回归风险更高。

**总体结论：** AI CLI 生态已经越过“功能有没有”的早期阶段，进入“可靠性是否足以进入生产”的筛选阶段。下一轮竞争的决定性因素，将是**状态可信、权限精细、跨端连续、上下文高效以及跨平台升级可靠**，而不再只是模型能力或 Agent 功能数量。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据截至 **2026-12-06**。  
> 注意：PR 列表中的“评论数”显示为 `undefined`，因此无法按真实评论量精确排序；以下结合 PR 热度、持续更新时间和社区反馈筛选。另，“热门 PR”列表本身不等同于全仓库真实评论数 Top 50。

## 1. 热门 Skills 排行

### 1. `skill-creator`：Skill 生成与评测基础设施持续改进
- **相关 PR**：
  - [修复触发评测隔离、Windows 与运行时失败问题 #1298](https://github.com/anthropics/skills/pull/1298)
  - [支持直接运行 `package_skill.py` 并更新使用路径 #1681](https://github.com/anthropics/skills/pull/1681)
  - [正确解析 YAML frontmatter 标量 #1997](https://github.com/anthropics/skills/pull/1997)
- **功能**：用于创建、校验、打包和评测 Skills，是生态基础设施类核心 Skill。
- **社区热点**：
  - 并行评测 worker 相互干扰，导致触发率被错误判定；
  - Windows 环境下子进程管道处理不稳定；
  - YAML 描述解析与正式解析结果不一致；
  - 直接执行打包脚本时模块导入失败。
- **当前状态**：上述 PR 均为 **Open**。相关评测问题 [#556](https://github.com/anthropics/skills/issues/556) 仍开放，并获得 **13 条评论、7 个赞**；并行评测缺陷 [#1352](https://github.com/anthropics/skills/issues/1352) 获得 **6 条评论、3 个赞**。

### 2. `webapp-testing`：Web 应用自动化测试与安全加固
- **相关 PR**：
  - [移除 `shell=True` 降低命令注入风险 #1980](https://github.com/anthropics/skills/pull/1980)
  - [正确报告 textarea 与 select 元素 #1976](https://github.com/anthropics/skills/pull/1976)
- **功能**：启动测试服务、发现页面元素、模拟交互并验证 Web 应用行为。
- **社区热点**：
  - 服务启动命令直接进入系统 shell，存在 CWE-78 命令注入风险；
  - 元素发现逻辑对 `textarea`、`select` 使用错误回退值；
  - 测试结果需要从“命令成功”提升到“输出与行为均经过验证”。
- **当前状态**：两个 PR 均为 **Open**。

### 3. `docx`：文档修订、XML 正确性与输出验收
- **相关 PR**：
  - [LibreOffice 超时改为错误并验证修订标记 #1792](https://github.com/anthropics/skills/pull/1792)
  - [检测孤立 DOCX 批注 #1734](https://github.com/anthropics/skills/pull/1734)
- **功能**：编辑 DOCX、接受或拒绝修订、处理批注并验证生成文档。
- **社区热点**：
  - `soffice` 超时却报告成功；
  - 输出文件是否仍含修订标记缺少可靠验收；
  - XML 命名空间和孤立批注可能破坏文档完整性。
- **当前状态**：两个 PR 均为 **Open**。另有 XML 命名空间丢失问题 [#2018](https://github.com/anthropics/skills/issues/2018)，获得 **4 条评论**，尚待修复。

### 4. `xlsx`：电子表格公式与外链风险审计
- **相关 PR**：[修复工作表级定义名称和别名导致的外链漏检 #2019](https://github.com/anthropics/skills/pull/2019)
- **功能**：处理工作簿、公式、重算以及外部链接风险检查。
- **社区热点**：
  - 只扫描工作簿级 `defined_names` 会漏掉工作表级定义；
  - 公式通过别名间接引用外部链接时可能产生假阴性；
  - 审计结果是否覆盖所有 Excel 引用路径，比单纯支持更多命令更受关注。
- **当前状态**：**Open**，对应问题 [#2013](https://github.com/anthropics/skills/issues/2013)。

### 5. `claude-api`：SDK 文档准确性与上下文成本
- **相关 PR**：[更新 Python `pause_turn` runner 指南 #1950](https://github.com/anthropics/skills/pull/1950)
- **功能**：提供 Claude API、工具调用和 SDK 使用指导。
- **社区热点**：
  - 文档仍沿用旧版 SDK 的恢复机制，可能指导用户采用已经过时的重启循环；
  - Skill 被一次性注入约 **156k tokens**，存在挤占上下文窗口的风险；
  - 官方资料与版本演进是否同步，比新增一般性示例更关键。
- **当前状态**：PR 为 **Open**；上下文膨胀问题 [#1487](https://github.com/anthropics/skills/issues/1487) 仍开放，获得 **5 条评论**。

### 6. `pptx`：演示文稿渲染与参数校验
- **相关 PR**：[拒绝小于 1 的 `--cols` 参数 #1975](https://github.com/anthropics/skills/pull/1975)
- **功能**：生成、渲染和检查 PPTX 幻灯片。
- **社区热点**：
  - 无效参数此前直到 LibreOffice 渲染阶段才以无关的 `ValueError` 失败；
  - 社区期望参数错误能够提前、准确地暴露；
  - 反映文档类 Skills 正从“能生成”转向“可验证、可诊断”。
- **当前状态**：**Open**，且截至数据截止日仍在更新。

### 7. `algorithmic-art`：程序化图形生成算法正确性
- **相关 PR**：[修复 `wrapAround()` 越界与负数处理 #1977](https://github.com/anthropics/skills/pull/1977)
- **功能**：辅助生成算法艺术、图形和视觉效果。
- **社区热点**：
  - 旧实现无法正确环绕边界；
  - 负数输入产生错误结果；
  - 社区更重视输出是否严格满足区间约束，而不是仅有视觉效果。
- **当前状态**：**Open**，对应问题 [#1897](https://github.com/anthropics/skills/issues/1897)。

### 8. `document-skills`：安装分发与重复内容治理
- **相关 PR**：[澄清文档 Skills 快照状态及同步关系 #2108](https://github.com/anthropics/skills/pull/2108)
- **功能**：向 Claude Code 用户分发 DOCX、PPTX、XLSX 等文档处理能力。
- **社区热点**：
  - `document-skills` 与 `example-skills` 插件包含相同内容，安装后造成重复；
  - 仓库版本、Claude Code 本地同步副本及实际生效版本之间的关系不够清晰；
  - 文档类 Skills 更新频繁，版本和同步策略尤其重要。
- **当前状态**：PR 为 **Open**；重复安装问题 [#189](https://github.com/anthropics/skills/issues/189) 仍开放，获得 **6 条评论、9 个赞**。

---

## 2. 社区需求趋势

### A. 工作流自动化与组织级共享
社区希望把 Skill 从个人手工安装升级为团队资产：

- 组织内共享 Skill 库和直接分享链接；
- 企业统一分发、版本管理与权限控制；
- 减少通过 Slack/Teams 发送 `.skill` 文件再逐个上传的流程。

代表 Issue：[Enable org-wide skill sharing in Claude.ai #228](https://github.com/anthropics/skills/issues/228)  
**关注度：17 条评论、8 个赞。**

### B. 质量门禁与交付验证
最突出的方向不是“再加一个生成器”，而是建立完整质量门禁：

1. 执行前校准；
2. 对抗式复核；
3. 交付前验证。

社区希望 Skills 不仅生成内容，还能自动检查正确性、一致性、格式和可执行性。

代表 Issue：[Reasoning Quality Gate Pipeline #1385](https://github.com/anthropics/skills/issues/1385)  
**关注度：8 条评论。**

### C. Agent 治理、安全与信任边界
治理类需求覆盖策略执行、威胁检测、信任评分、审计日志，以及官方与社区 Skill 的身份隔离。尤其是社区 Skill 使用 `anthropic/` 命名空间，会让用户误以为它是官方能力。

代表 Issues：

- [社区 Skill 在 `anthropic/` 命名空间下造成信任边界滥用 #492](https://github.com/anthropics/skills/issues/492) — **46 条评论、3 个赞**
- [Agent Governance Skill 提案 #412](https://github.com/anthropics/skills/issues/412) — **6 条评论，已关闭**

### D. 评测、触发优化与 Skill 创建质量
社区明确要求建立可重复的触发评测：

- 修复 `run_eval.py` 的 0% 虚假触发率；
- 隔离并行 worker；
- 区分“不触发”与运行时失败；
- 正确解析 YAML；
- 让描述既说明“做什么”，也明确“何时使用”。

代表 Issues：

- [`run_eval.py` 触发率为 0% #556](https://github.com/anthropics/skills/issues/556)
- [并行 worker 交叉匹配导致假阴性 #1352](https://github.com/anthropics/skills/issues/1352)
- [`theme-factory` 描述缺少触发场景 #2064](https://github.com/anthropics/skills/issues/2064)

### E. 文档排版、审校与格式质量
社区对文档 Skills 的期待已从“内容生成”扩展到专业排版：

- 避免孤行、寡行和标题悬挂；
- 修正编号对齐；
- 验证 DOCX、PPTX、XLSX 输出是否有效；
- 保留 XML 命名空间、批注和修订标记等语义信息。

代表 PR：[添加 document-typography Skill #514](https://github.com/anthropics/skills/pull/514)，当前 **Open**。

### F. 垂直领域自动化
社区也在积极提出专业场景 Skills：

- [Notion 规格转实施计划与量化履约审计 #1245](https://github.com/anthropics/skills/pull/1245) — **Open**
- [ProofCore 智能合约静态审计与存证 #1771](https://github.com/anthropics/skills/pull/1771) — **Open**
- [SCNet HPC、SSH 与 Slurm 运维 #1615](https://github.com/anthropics/skills/pull/1615) — **Open**
- [Pyxel 复古游戏开发 #525](https://github.com/anthropics/skills/pull/525) — **Open**
- [Markdown 转视频与配音 #1703](https://github.com/anthropics/skills/pull/1703) — **Open**

### G. 长期运行 Agent 的紧凑记忆
`compact-memory` 反映了另一类需求：用符号化、结构化表示压缩 Agent 状态，降低长会话中持久记忆和笔记对上下文的占用。

代表 Issue：[compact-memory Skill 提案 #1329](https://github.com/anthropics/skills/issues/1329)  
**关注度：10 条评论。**

---

## 3. 高潜力待合并 Skills

> “高潜力”依据功能覆盖面、问题对应关系、持续更新时间和生态影响判断，不代表官方合并概率。

1. **[`notion-spec-to-implementation` + `quantitative-resume-auditor` #1245](https://github.com/anthropics/skills/pull/1245)**  
   将规格文档转换为可执行任务、验收标准和进度跟踪，覆盖“需求到交付”的完整链路；当前 **Open**。

2. **[`skill-creator` 触发评测与打包修复组合 #1298](https://github.com/anthropics/skills/pull/1298)、[#1681](https://github.com/anthropics/skills/pull/1681)、[#1997](https://github.com/anthropics/skills/pull/1997)**  
   修复评测假阴性、Windows 兼容、脚本执行和 YAML 解析问题，直接提升整个 Skill 创建生态的可靠性；均为 **Open**。

3. **[`webapp-testing` 安全与元素发现修复 #1980](https://github.com/anthropics/skills/pull/1980)、[#1976](https://github.com/anthropics/skills/pull/1976)**  
   同时解决命令注入和错误元素报告，且有明确对应 Issue；均为 **Open**。

4. **[`docx` 输出验证 #1792](https://github.com/anthropics/skills/pull/1792)**  
   将超时从伪成功改为真实错误，并检查修订标记是否残留，落地成本低、用户价值明确；**Open**。

5. **[`xlsx` 外链审计修复 #2019](https://github.com/anthropics/skills/pull/2019)**  
   补齐工作表级定义名称和别名引用路径，可减少安全审计漏报；**Open**。

6. **[`proofcore-contract-auditor` #1771](https://github.com/anthropics/skills/pull/1771)**  
   针对 Solidity/Rust 智能合约静态分析并生成可验证存证，垂直场景差异化明显；**Open**。

7. **[`scnet-hpc` #1615](https://github.com/anthropics/skills/pull/1615)**  
   标准化 HPC 集群连接、Slurm 作业和资源发现，适合研究及工程团队；**Open**。

8. **[`document-typography` #514](https://github.com/anthropics/skills/pull/514)**  
   直接解决 AI 文档普遍存在的孤行、寡行和编号错位问题，具备跨文档类型的普适性；**Open**。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能生成内容的工具包”升级为“可分发、可评测、可验证、可治理的团队级自动化资产”，尤其要解决触发不可靠、输出缺乏验收、版本与权限边界模糊这三类核心问题。**

---

# Claude Code 社区动态日报

**日期：2026-12-06**  
**数据范围：GitHub `anthropics/claude-code` 过去 24 小时更新**

## 1. 今日速览

今日社区讨论高度集中在 **Claude in Chrome 对 Amazon 全域及 AWS Console 的安全策略误拦截**，相关问题已形成多平台、多站点的集中反馈。与此同时，Linux 沙箱兼容性、Cowork/Remote Control 会话异常以及 Claude.ai 与 Claude Code 上下文协同，仍是开发者关注度较高的长期议题。

过去 24 小时没有新版本发布，GitHub 仅更新了 1 条 PR，因此今日重点是故障排查与功能需求反馈。

---

## 2. 版本发布

过去 24 小时内**无新版本发布**。

---

## 3. 社区热点 Issues

### 1. Claude in Chrome 全面阻断 Amazon.com
- **热度：** 85 条评论，75 个 👍
- **影响范围：** 亚马逊商品页、Amazon Ads、KDP、AWS Console 等多个入口在 2026-12-05 后统一出现 “not allowed due to safety restrictions”。
- **重要性：** 明显呈现为近期回归：此前可正常导航，12 月 5 日起突然失败，且“已批准网站”“Always allow”也无法覆盖。
- **社区反应：** 关注度最高，多位用户提交重复或相似复现信息；另有 issue 要求官方确认策略意图并完善文档。
- **链接：** [#114233](https://github.com/anthropics/claude-code/issues/114233)

### 2. 希望从 Claude.ai 向 Claude Code 共享会话上下文
- **热度：** 33 条评论，142 个 👍
- **功能诉求：** 将 Claude.ai 中的对话上下文直接带入 Claude Code，避免重复解释需求，并让跨产品工作流保持上下文连续。
- **重要性：** 这是连接 Claude.ai、Claude Code 与实际代码仓库的关键工作流能力，点赞数在今日热点中位居前列。
- **社区反应：** 长期需求，关注度高但尚未进入实现阶段。
- **链接：** [#13843](https://github.com/anthropics/claude-code/issues/13843)

### 3. Linux `apply-seccomp` 无法写入 `/proc/self/setgroups`
- **热度：** 31 条评论，60 个 👍
- **问题表现：** Claude Code 在 Linux 沙箱启动阶段应用 seccomp 过滤器失败，提示无法写入 `/proc/self/setgroups`。
- **重要性：** 问题发生在沙箱初始化环节，可能直接阻断工具调用和命令执行，对 Linux 开发环境与容器化使用影响较大。
- **社区反应：** 有明确复现，问题标签包含 `regression`、`reproduced` 和 `area:sandbox`，属于高优先级基础兼容性故障。
- **链接：** [#43454](https://github.com/anthropics/claude-code/issues/43454)

### 4. Cowork 云端会话随机进入 deprecated mode
- **热度：** 18 条评论
- **问题表现：** 相同账户、机器、插件和日期内，Cowork 会话有时仅启动 tool server，导致插件 hooks 与 slash commands 完全不运行，并出现额外 “Allow once” 提示。
- **重要性：** 直接影响 Cowork、插件和 hooks 的可预测性，也会使自动化任务间歇性失效。
- **社区反应：** 用户强调这不是随机抖动，而是存在两种确定的会话模式；截至日报数据仍为开放状态。
- **链接：** [#107077](https://github.com/anthropics/claude-code/issues/107077)

### 5. Max 计划额度重置优惠在未兑换时消失
- **热度：** 14 条评论
- **问题表现：** 用户称未过期的限额重置权益在未兑换前被移除，且缺乏明确的支持与处理渠道。
- **重要性：** 涉及订阅权益、计费规则和用户信任，可能直接影响 Max 计划续费与套餐选择。
- **社区反应：** 有多名受影响用户，但 issue 被标记为 `invalid`；是否属于产品政策调整或正式弃用，仍需官方澄清。
- **链接：** [#111743](https://github.com/anthropics/claude-code/issues/111743)

### 6. CAPTCHA 后 CLI 与 Desktop 登录失败
- **热度：** 12 条评论
- **问题表现：** CLI 和桌面端 `/login` 在完成 CAPTCHA 后仍显示 “Couldn't complete sign-in”，既无重定向也无授权码。
- **重要性：** 属于登录主链路故障，可能影响新装、凭据更新和多设备使用。
- **社区反应：** 跨 CLI 与 Desktop 同时出现，用户关注官方定位；截至日报数据尚未关闭。
- **链接:** [#103056](https://github.com/anthropics/claude-code/issues/103056)

### 7. macOS 睡眠抑制器存在无断言窗口
- **热度：** 10 条评论，9 个 👍
- **问题表现：** Claude Code 轮换短生命周期 `caffeinate` 进程时，先 SIGKILL 旧进程再启动新进程，导致两者之间系统可能没有任何 sleep assertion。
- **重要性：** 在屏幕关闭或长时间任务中可能让 macOS 提前休眠，使后台任务意外中断。
- **社区反应：** 用户提供了较清晰的进程时序分析，属于可定位但需要修复实现细节的稳定性问题。
- **链接：** [#81832](https://github.com/anthropics/claude-code/issues/81832)

### 8. Windows 上 Claude in Chrome 同样阻断 Amazon 与 AWS
- **热度：** 9 条评论，8 个 👍
- **问题表现：** Windows 环境中的 Claude in Chrome 同样无法访问 Amazon 全站及 AWS Console，已批准站点设置和 “Always allow” 无法覆盖。
- **重要性：** 进一步确认该问题并非单一 macOS 配置或用户环境所致，而是跨平台策略回归。
- **社区反应：** 与 macOS 报告相互印证，支持“近期统一安全策略变化或误判”的判断。
- **链接：** [#114246](https://github.com/anthropics/claude-code/issues/114246)

### 9. VS Code 扩展缺少当前会话内文本搜索
- **热度：** 9 条评论，17 个 👍
- **功能诉求：** 在原生 VS Code 扩展中支持 `Ctrl+F` 搜索当前对话、显示匹配结果并允许前后跳转。
- **重要性：** 属于 IDE 基础生产力能力，尤其适用于长会话和大量终端输出的检索。
- **社区反馈：** 关注度稳定，用户希望补齐与常规编辑器一致的会话内查找体验。
- **链接：** [#65858](https://github.com/anthropics/claude-code/issues/65858)

### 10. Linux 沙箱保护路径使用 `/dev/null` 设备导致工具失败
- **热度：** 1 条评论
- **问题表现：** 沙箱为不存在的受保护路径创建 `/dev/null` 字符设备，而非文档所述的只读零字节占位文件；Nix 无法读取 flake，`git add -A` 也会失败。
- **重要性：** 揭示的是沙箱占位语义与实际实现不一致，可能影响构建工具、版本控制及依赖管理流程。
- **社区反应：** 已有复现，关注者较少，但工程影响范围较广。
- **链接：** [#112497](https://github.com/anthropics/claude-code/issues/112497)

---

## 4. 重要 PR 进展

过去 24 小时仅有 **1 条 PR 更新**，未达到 10 条，因此不虚构额外 PR。

### 自动清理过期 Issue 时同步发布通知评论
- **状态：** 已关闭
- **改动：** Issue sweep 在添加 stale 标签时同步发布过期通知，并将单次处理数量限制为最多 100 个 Issue。
- **意义：** 提升 Issue 生命周期管理的透明度，同时通过单次上限控制清理任务对仓库的扰动。
- **链接：** [#112684](https://github.com/anthropics/claude-code/pull/112684)

---

## 5. 功能需求趋势

### 1. 跨产品上下文与仓库协同
社区希望 Claude.ai 对话、文档、Artifacts 能直接路由到 Claude Code，并携带代码仓库、记忆和任务状态，避免重复描述背景。

- [#13843](https://github.com/anthropics/claude-code/issues/13843)
- [#114330](https://github.com/anthropics/claude-code/issues/114330)

### 2. IDE 与编辑器体验增强
原生 VS Code 扩展正从基础命令执行向完整 IDE 体验发展，当前明确需求包括会话内搜索、上下文可视化和更顺畅的仓库交互。

- [#65858](https://github.com/anthropics/claude-code/issues/65858)

### 3. 后台任务可观测性与防静默卡死
开发者希望为后台 agent、子 agent 和工具调用增加默认超时、存活检测与可见心跳，避免夜间任务无期限挂起且没有反馈。

- [#114345](https://github.com/anthropics/claude-code/issues/114345)

### 4. 权限预授权与无人值守执行
Computer-use MCP 和移动端权限流程仍要求人工实时确认，社区希望在受控范围内预批准应用，并在手机上展示具体执行内容后一键允许或拒绝。

- [#86649](https://github.com/anthropics/claude-code/issues/86649)
- [#107999](https://github.com/anthropics/claude-code/issues/107999)

### 5. 上下文管理、长期规则与任务状态持久化
需求聚焦于压缩后保留常驻规则和任务状态，并显示上下文占用来源，以减少长会话中任务目标丢失及隐式 token 消耗。

- [#114343](https://github.com/anthropics/claude-code/issues/114343)

### 6. 更严格的默认 UI 验证
开发者希望默认覆盖全部路由、角色和视口宽度，并要求测试真实输入、能够证明旧版本确实失败，以减少 UI 回归漏检。

- [#114344](https://github.com/anthropics/claude-code/issues/114344)

### 7. 本地开发与浏览器权限便利性
Desktop 浏览器预览希望自动允许解析到 loopback 的 RFC 6761 保留 TLD（如 `*.test`），降低本地开发和测试中的重复授权。

- [#92698](https://github.com/anthropics/claude-code/issues/92698)

---

## 6. 开发者关注点

1. **Claude in Chrome 的站点安全策略误伤**  
   Amazon、AWS Console、KDP 和 Seller Central 的集中阻断，是今日最突出的生产级回归；用户尤其关注策略变更是否经过灰度，以及如何临时恢复访问。

2. **Linux 沙箱与系统工具兼容性**  
   seccomp 初始化失败、受保护路径使用 `/dev/null`、Nix 与 Git 行为异常，表明 Claude Code 在容器、纯 Linux 和 Nix 环境下仍存在基础兼容问题。

3. **Cowork、Remote Control 与插件行为不一致**  
   deprecated mode、SSH 会话中 `/clear` 后 Remote Control 关闭，以及 `start_session` 卡片不出现，指向会话状态、远程控制和插件生命周期之间缺乏稳定的一致性。

4. **权限确认阻碍自动化**  
   桌面与移动端仍需要人工实时批准应用或具体操作。对于定时 agent、远程运行和无人值守场景，这是直接的功能性阻断。

5. **长会话、后台任务和上下文透明度不足**  
   大上下文内存问题、后台任务静默停滞、压缩后规则丢失，以及缺少 token 占用可视化，共同反映了社区对“可控、可解释、可恢复”的强烈需求。

6. **跨 Claude 产品的上下文割裂**  
   用户希望在 Claude.ai、Claude Code、Desktop、Cowork 与移动端之间延续同一任务上下文，降低重复输入和跨设备切换成本。

7. **平台特定回归需要更快定位**  
   macOS 睡眠抑制、Vivaldi 扩展调试、Windows Remote Control、macOS Pages 导出等问题表明，Claude Code 的桌面和浏览器集成仍需要更系统的跨平台回归测试。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-06**  
**数据范围：GitHub `openai/codex` 过去 24 小时更新**

## 1. 今日速览

过去 24 小时，Codex Rust 客户端连续发布 `0.176.0-alpha.17` 至 `alpha.24` 共 8 个预发布版本，说明近期迭代非常密集，但公开 Release 说明未披露具体变更。社区关注点主要集中在 **模型容量与账户级限流、Windows/macOS 桌面端兼容性、Codex Cloud 授权与仓库接入、自动化执行中的 MCP 审批和安全策略** 等方向。

与此同时，Code Mode、配置工具和上下文管理继续快速完善：多项 PR 聚焦按任务动态调整模型推理强度与子代理并发、延迟加载工具和环境信息、修复 TUI 生命周期问题。

---

## 2. 版本发布

过去 24 小时发布以下 Rust 预发布版本：

- [`rust-v0.176.0-alpha.24`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.24)
- [`rust-v0.176.0-alpha.23`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.23)
- [`rust-v0.176.0-alpha.22`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.22)
- [`rust-v0.176.0-alpha.21`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.21)
- [`rust-v0.176.0-alpha.20`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.20)
- [`rust-v0.176.0-alpha.19`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.19)
- [`rust-v0.176.0-alpha.18`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.18)
- [`rust-v0.176.0-alpha.17`](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.17)

> Release 标题未提供详细变更日志，因此暂时无法从公开数据准确归纳单个版本的功能变化。需要注意，Issue 中仍有用户运行 `0.171.x` 或 `0.172.0` 等旧版本，最新 alpha 是否已经解决相关问题仍需结合后续 Release Notes 确认。

---

## 3. 社区热点 Issues

### 1. Plus 订阅希望保留 ChatGPT High 与 Codex/Work 权益

[#58530 — Preserve access to ChatGPT High and Codex/Work on Plus](https://github.com/openai/codex/issues/58530)

用户要求保留 Plus 订阅中的高级模型、Codex 和 Work 能力。该 Issue 获得 **128 个点赞、96 条评论**，是本轮最热门讨论，体现出订阅权益调整对高活跃开发者的直接影响。

### 2. 周额度充足，但各模型仍出现账户级容量错误

[#43337 — Account-specific capacity errors despite available weekly allowance](https://github.com/openai/codex/issues/43337)

Pro 用户报告多个 Codex 模型在额度未耗尽时仍被判定为容量受限，Issue 有 **82 条评论**。问题可能涉及账户、模型、地区或服务端容量路由，需要进一步区分“真实资源不足”和“限流状态误判”。

### 3. macOS Local Work 忽略已启用的网络访问设置

[#62967 — Local Work ignores enabled network access settings](https://github.com/openai/codex/issues/62967)

macOS 桌面端开启网络访问后，Local Work 仍强制设置 `CODEX_SANDBOX_NETWORK_DISABLED=1`，导致实际行为与界面配置不一致。该问题获得 **31 条评论、9 个点赞**，对依赖联网检索、依赖安装或远程 API 的工作流影响较大。

### 4. 希望在 VS Code 中将 Codex 会话作为完整编辑器标签打开

[#20951 — Support opening Codex sessions as full editor tabs](https://github.com/openai/codex/issues/20951)

用户希望 VS Code 扩展像 Claude Code 一样，把 Codex 会话直接作为编辑器标签管理。该需求获得 **64 个点赞、28 条评论**，是 IDE 集成方向最明确的热门诉求。

### 5. Windows 更新后，自动隐藏任务栏无法再次显示

[#52877 — Auto-hidden taskbar stops appearing when Codex is maximized](https://github.com/openai/codex/issues/52877)

Codex 更新并最大化后，Windows 自动隐藏任务栏不再出现，已有 **27 条评论、7 个点赞**。这是典型的桌面端升级回归问题，影响日常操作但通常不涉及核心代理能力。

### 6. 归档的 Codex Cloud 任务缺少删除入口

[#46182 — Archived Codex cloud tasks have no Delete action](https://github.com/openai/codex/issues/46182)

桌面端归档任务仅提供“取消归档”，无法永久删除单个任务，已有 **27 条评论、19 个点赞**。该问题涉及会话生命周期和隐私控制，对云端任务较多的用户尤其重要。

### 7. Windows 更新后所有本地命令均无法执行

[#59941 — CreateProcessSecurityEnvironment blocks all local commands](https://github.com/openai/codex/issues/59941)

自动更新后，Windows 桌面端在命令真正启动前即因 `0x8007000F` 失败，连简单的 `Get-Location` 也无法运行。该问题已有 **18 条评论**，严重程度高，可能涉及更新后的进程安全环境或权限配置。

### 8. `codex exec` 无法在非交互模式下单独批准 MCP 工具

[#24135 — Allow MCP tool calls non-interactively without bypassing sandbox](https://github.com/openai/codex/issues/24135)

用户希望在保留 `read-only` sandbox 的同时，只对 MCP 工具调用进行非交互式授权；目前可行方案只有 `--dangerously-bypass-approvals-and-sandbox`，安全粒度过粗。该需求获得 **9 条评论**，是 CLI 自动化安全和权限配置的重要议题。

### 9. Pro 用户遭遇持续模型容量限制和超长重试

[#65771 — Account effectively unusable for over a week](https://github.com/openai/codex/issues/65771)

多个模型持续返回“Selected model is at capacity”，请求成功率很低，并伴随 **302–371 秒**重试等待。该问题虽仅创建于 12 月 4 日，但已快速获得 **5 条评论、2 个点赞**，表明服务可用性问题正在集中爆发。

### 10. Codex Cloud 在仓库转移后无法创建或恢复环境

[#61474 — Environment creation fails after repository transfer](https://github.com/openai/codex/issues/61474)

仓库转移后，Codex Cloud 环境创建失败，恢复会话时还可能提示账户未授权，已有 **15 条评论**。这可能反映 GitHub App 安装范围、仓库绑定和会话授权之间存在状态同步问题。

### 其他值得关注

- [#63226](https://github.com/openai/codex/issues/63226)：Pro 用户已有 ChatGPT 会话被临时限制错误阻塞，17 条评论。
- [#65773](https://github.com/openai/codex/issues/65773)：使用 SHA-256 Git 对象格式的 GitHub/GitLab 仓库无法创建 Codex Cloud 环境。
- [#64251](https://github.com/openai/codex/issues/64251)：Windows 更新后原生文件变更摘要与 Last Turn Diff 消失。

---

## 4. 重要 PR 进展

> 下列 PR 多数由 `copyberry[bot]` 提交且已关闭；结合说明看，它们多为自动化生成、测试同步或内部投放到目标分支的工作流，应关注其描述中的实际改动方向。

### 1. 根据任务动态调整 Codex 设置

[#65982 — Make the settings update example task-specific](https://github.com/openai/codex/pull/65982)

让示例技能只提出当前任务需要的设置变更，并将这些变更传给 `codex_settings__update`，避免示例只固定调整子代理并发数。

### 2. TUI 正确处理模型强制的 Daybreak 访问权限

[#65973 — Honor model-required Daybreak access in the TUI](https://github.com/openai/codex/pull/65973)

避免仅支持 Daybreak 的模型因线程历史偏好而在 TUI 中显示为关闭，同时确保 side chat 正确携带访问程序。

### 3. 在角色指令中公开可配置的代理并发上限

[#65972 — Surface the configurable agent concurrency limit in role instructions](https://github.com/openai/codex/pull/65972)

让代理获知当前可用并发槽位；启用配置工具时，还可动态调整并发数以适应复杂任务。

### 4. 将 `message_user` 纳入延迟工具快照

[#65970 — Include `message_user` in deferred tool snapshots](https://github.com/openai/codex/pull/65970)

同步远程 zsh 凭据遮蔽快照和两种 Code Mode 环境信息快照，使其正确反映新的延迟工具命名空间。

### 5. 可发现时延迟加载 `request_user_input`

[#65952 — Defer loading the request_user_input tool when discoverable](https://github.com/openai/codex/pull/65952)

将用户提问工具移入 `message_user` 命名空间，仅在需要时发现和加载，减少无关轮次中的提示词上下文占用。

### 6. 环境信息改为按需查询

[#65950 — Defer environment details to an on-demand lookup](https://github.com/openai/codex/pull/65950)

初始提示只提供环境 ID，工作目录、Shell 和权限详情按需获取，以降低固定上下文开销并减少无关信息注入。

### 7. 修复 TUI 对 SIGINT 的优雅退出处理

[#9584 — Handle SIGINT in main event loop for graceful shutdown](https://github.com/openai/codex/pull/9584)

在 WSL2 等通过 SIGINT 传递 Ctrl+C 的环境中，避免 TUI 直接以状态码 130 退出，改为打印会话摘要和恢复提示。

### 8. 让配置工具能够修改推理强度

[#65909 — Let the Codex settings tool change reasoning effort](https://github.com/openai/codex/pull/65909)

扩展 `codex_settings__update`，允许代理提出当前模型支持的 reasoning effort 变更，而不只调整子代理数量。

### 9. 支持保存已批准的子代理并发数

[#65907 — Let users save approved subagent limits as defaults](https://github.com/openai/codex/pull/65907)

允许用户将当前会话确认的并发上限保存为后续会话默认值，减少重复手工修改配置文件。

### 10. 按任务匹配 Codex 设置的内置技能

[#65905 — Add a bundled skill for matching Codex settings to the task](https://github.com/openai/codex/pull/65905)

新增 `match-settings-to-the-task` 技能，指导 Codex 根据任务复杂度选择推理强度和并行度，同时保留用户确认机制。

### 11. Code Mode 暴露实时轮次设置并修复 V2 槽位计数

[#65895 — Expose live turn settings in Code Mode and fix V2 slot accounting](https://github.com/openai/codex/pull/65895)

向根代理公开下一轮将使用的推理强度、模型支持的等级及子代理限制，并修复启动完成前投递到 V2 worker 时的槽位计数偏差。

### 12. Windows 本地 Provider 选择时保留启动草稿

[#65900 — Preserve startup drafts around local provider selection on Windows](https://github.com/openai/codex/pull/65900)

防止打开本地 Provider 选择器时丢失已缓冲或粘贴中的草稿，也避免选择器残留的 Enter 键误提交草稿。

### 13. 分块传输大型远程 Hook 输入

[#65892 — Chunk large remote hook inputs](https://github.com/openai/codex/pull/65892)

远程 Hook JSON 经 Base64 编码后可能超过传输限制，新实现按换行终止、最多 10 MiB 分块发送，降低远程 Hook 失败概率。

---

## 5. 功能需求趋势

### 5.1 IDE 与编辑器原生集成

- 支持在 VS Code 中将 Codex 会话作为完整编辑器标签打开。
- 改善文件变更审阅、Last Turn Diff 和内联摘要。
- 社区期望 Codex 从侧边栏工具进一步发展为完整开发工作区。

代表 Issues：  
[#20951](https://github.com/openai/codex/issues/20951) · [#64251](https://github.com/openai/codex/issues/64251)

### 5.2 模型容量、限流与订阅权益透明化

- 额度未耗尽时仍出现“模型达到容量上限”。
- 不同账号之间出现显著不同的可用率和重试延迟。
- 用户希望明确区分周额度、速率限制、模型容量和账户级限制。
- Plus 订阅是否保留高级模型、Codex 和 Work 权益成为高热度政策议题。

代表 Issues：  
[#58530](https://github.com/openai/codex/issues/58530) · [#43337](https://github.com/openai/codex/issues/43337) · [#65771](https://github.com/openai/codex/issues/65771) · [#65943](https://github.com/openai/codex/issues/65943) · [#65901](https://github.com/openai/codex/issues/65901)

### 5.3 Codex Cloud 与仓库授权可靠性

- 仓库转移后环境创建和会话恢复失败。
- GitHub App 授权范围与仓库连接状态不一致。
- SHA-256 Git 对象格式仓库无法正常供应环境。
- 单一绑定 GitHub 账号出现环境创建失败。

代表 Issues：  
[#61474](https://github.com/openai/codex/issues/61474) · [#65773](https://github.com/openai/codex/issues/65773) · [#50228](https://github.com/openai/codex/issues/50228)

### 5.4 自动化权限与安全策略精细化

- 非交互 CLI 需要细粒度 MCP 授权，而不必关闭 sandbox。
- 网络开关与 Local Work 实际权限不一致。
- 合法的 C++ ABI 调试、SaaS 功能测试频繁被网络安全策略中断。
- 用户希望安全策略理解任务上下文，并减少误判。

代表 Issues：  
[#24135](https://github.com/openai/codex/issues/24135) · [#62967](https://github.com/openai/codex/issues/62967) · [#65309](https://github.com/openai/codex/issues/65309) · [#65956](https://github.com/openai/codex/issues/65956)

### 5.5 配置与并行代理控制

- 按任务动态选择 reasoning effort。
- 调整当前会话或保存默认的子代理并发数。
- 明确告诉模型当前并发槽位和可用设置。
- 配置变更需保持用户审批和可解释性。

代表 Issues/PR：  
[#65895](https://github.com/openai/codex/pull/65895) · [#65909](https://github.com/openai/codex/pull/65909) · [#65907](https://github.com/openai/codex/pull/65907) · [#65897](https://github.com/openai/codex/pull/65897)

### 5.6 会话、任务和跨端体验

- 支持永久删除已归档的云任务。
- 让 dot 作为跨 Projects、本地任务和云任务的统一助手。
- 为 iOS/Android 增加 Codex 回复的朗读功能。
- 改善 Linux 下会话删除、启动和图片显示问题。

代表 Issues：  
[#46182](https://github.com/openai/codex/issues/46182) · [#52881](https://github.com/openai/codex/issues/52881) · [#59106](https://github.com/openai/codex/issues/59106) · [#47517](https://github.com/openai/codex/issues/47517) · [#65828](https://github.com/openai/codex/issues/65828)

### 5.7 上下文与工具调用效率

从近期 PR 可以看到另一条明显路线：通过延迟加载用户提问工具、环境详情和部分工具快照，减少初始提示词体积，同时保留按需发现能力。这有助于降低 token 消耗，并提高多工具环境下的上下文利用率。

---

## 6. 开发者关注点

### 核心优先级

1. **服务可用性必须可预测**  
   多名 Pro 用户报告模型容量错误、约 5–6 分钟退避及额度未使用却仍无法调用。对生产工作流而言，这比新增功能更容易直接阻断任务。

2. **限流和容量错误需要可诊断**  
   社区反复区分“周额度用尽”“短周期速率限制”“模型容量不足”和“账户级故障”。期望 API/CLI 给出明确错误码、恢复时间和重试建议。

3. **自动化场景需要精细权限控制**  
   `codex exec` 用户希望在非交互模式下批准 MCP 工具，同时保留只读 sandbox 和其他安全限制。当前只能整体绕过审批与沙箱，难以安全用于 CI。

4. **Windows 桌面端升级回归影响严重**  
   本地命令完全失效、凭据保存失败、窗口超出屏幕、任务栏异常、文件审阅消失等问题集中出现，说明 Windows 更新通道的兼容性验证仍是短板。

5. **Codex Cloud 的授权状态管理需要一致性**  
   仓库转移、GitHub App 权限和 Git 对象格式都可能影响环境供应。社区需要更清晰的连接诊断、重新授权流程及错误提示。

6. **跨平台行为应保持一致**  
   macOS 网络开关与实际 sandbox 不一致，Linux 会话出现残留条目和启动问题，Windows 又存在大量专属回归，体现出不同桌面端实现之间的明显差异。

7. **代理配置应动态化，但不能失去控制**  
   开发者希望 Codex 根据任务自动选择推理强度和并行度，同时需要审批、作用域说明和默认值保存机制，避免“自动化配置”变成难以解释的隐式行为。

8. **提示词上下文需要更轻量**  
   工具和环境信息延迟加载已成为明确的开发方向，可减少无关 schema、工作目录与权限信息进入每一轮上下文，但需要确保按需检索始终可靠。

**今日结论：** Codex 当前最迫切的社区诉求不是单纯增加功能，而是提升 **限流与容量状态的透明度、跨平台可靠性、Codex Cloud 授权一致性，以及自动化场景下的细粒度安全控制**。与此同时，Code Mode 的动态设置和上下文延迟加载表明，Codex 正继续向“更自主、可配置且更节省上下文”的代理架构演进。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-12-06**  
**数据范围：google-gemini/gemini-cli 过去 24 小时 GitHub 活动**

## 1. 今日速览

- 今日发布 `v0.73.0-nightly.20261206.g8ba1fdb29`，同期有 28 个 PR 更新、50 个 Issue 获得更新，重点继续集中在 **Agent/Subagent 稳定性、沙箱安全、MCP 兼容性和上下文管理**。
- 社区最强烈关注的是子代理执行异常：达到最大轮数却仍被报告为成功、Generalist Agent 永久卡死，以及 Browser Agent 在 Wayland 或配置覆盖失效时异常。
- 近期 PR 开始集中修补 MCP 协议头、结构化输出、环境变量展开、设置校验、压缩收敛和工具取消语义等底层稳定性问题。

---

## 2. 版本发布

### `v0.73.0-nightly.20261206.g8ba1fdb29`

今日最新 Nightly 版本，对应自动版本升级 PR：

- **Release / Nightly 构建**
- **发布 PR：** [#30649](https://github.com/google-gemini/gemini-cli/pull/30649)
- **版本差异：** [查看完整 Changelog](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261205.g8ba1fdb29...v0.73.0-nightly.20261206.g8ba1fdb29)

> 今日数据未提供该版本逐项变更清单，因此无法仅依据版本号确认具体功能新增。该 Nightly 很可能包含下文所列尚处于开放状态的修复，但需以合并提交和正式 Changelog 为准。

---

## 3. 社区热点 Issues

### 1. Subagent 达到 `MAX_TURNS` 后仍被报告为成功

- **Issue：** [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)
- **优先级：** P1
- **讨论量：** 14 条评论，2 个赞
- **重要性：** `codebase_investigator` 实际因达到最大轮数而中断，却返回 `status: "success"` 和 `Termination Reason: "GOAL"`。这会让主 Agent 和用户误判任务完成，属于直接影响自动化流程可信度的状态语义缺陷。

### 2. Generalist Agent 可能永久卡死

- **Issue：** [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)
- **优先级：** P1
- **讨论量：** 8 条评论，8 个赞
- **重要性：** 委派给 Generalist Agent 的简单操作，例如创建目录，可能等待一小时以上。明确要求模型不使用 Subagent 后可规避，反映出委派路径存在超时、恢复或状态同步缺失。

### 3. 提议提供零依赖 OS 沙箱和执行后意图路由

- **Issue：** [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)
- **优先级：** P2
- **讨论量：** 9 条评论
- **重要性：** 社区希望保留 Gemini 模型擅长的 Bash、grep、sed、awk 工作流，同时通过零依赖沙箱控制文件系统和进程权限，并在命令执行后按意图路由结果。这是兼顾模型原生能力与安全性的架构级讨论。

### 4. Browser Agent 忽略 `settings.json` 中的 `maxTurns`

- **Issue：** [#22267](https://github.com/google-gemini/gemini-cli/issues/22267)
- **优先级：** P2
- **讨论量：** 5 条评论
- **重要性：** 全局或项目级设置虽然被 `AgentRegistry` 读取，但 Browser Agent 没有完整应用覆盖项。配置失效会直接导致任务无限执行、成本失控或行为不可预测。

### 5. Wayland 环境下 Browser Subagent 失败

- **Issue：** [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
- **优先级：** P1
- **讨论量：** 4 条评论
- **重要性：** 浏览器子代理在 Wayland 环境失败，却可能展示 `Termination Reason: GOAL`。问题同时涉及 Linux 桌面兼容性、浏览器启动方式和错误状态准确性。

### 6. 工具数量过多时出现 400 错误

- **Issue：** [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)
- **优先级：** P2
- **讨论量：** 3 条评论
- **重要性：** 在启用大量工具、Subagent 和 MCP 工具后，请求可能触发 400。社区期待 CLI 能按任务动态裁剪工具范围，而不是把全部定义无条件发送给模型。这直接影响扩展生态的可用性。

### 7. Agent 偶尔使用破坏性 Git 或数据库操作

- **Issue：** [#22672](https://github.com/google-gemini/gemini-cli/issues/22672)
- **优先级：** P2
- **讨论量：** 3 条评论
- **重要性：** 复杂 Git 或分支管理场景中，模型可能选择 `git reset`、强制参数等高风险路径。社区希望增加安全策略、替代方案提示及数据库资源保护。

### 8. Gemini 未主动使用自定义 Skills 和 Subagents

- **Issue：** [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)
- **优先级：** P2
- **讨论量：** 7 条评论
- **重要性：** 即使已经配置 Gradle、Git 等高度相关的技能，模型通常也要用户明确要求才会调用。问题核心是能力发现和自动路由不足，而不是功能完全缺失。

### 9. 评估 AST 感知的文件读取、搜索与代码库映射

- **Issue：** [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)
- **优先级：** P2
- **讨论量：** 7 条评论
- **重要性：** 社区正在评估以 AST 工具替代大段文件读取和普通文本搜索，目标是减少轮次、噪声和 Token 消耗，并更精确地识别函数边界及代码结构。

### 10. `get-shit-done` 输出 Hook 引发 CLI 崩溃

- **Issue：** [#22186](https://github.com/google-gemini/gemini-cli/issues/22186)
- **优先级：** P1
- **讨论量：** 3 条评论
- **重要性：** 在输出工作流总结、接近完成时触发崩溃，意味着第三方或扩展 Hook 与 CLI 最终输出阶段存在兼容性问题。虽然不是核心 Agent 缺陷，但会破坏长任务的最终结果输出。

---

## 4. 重要 PR 进展

### 1. MCP 合规传输层转发协议版本和 Session ID

- **PR：** [#30504](https://github.com/google-gemini/gemini-cli/pull/30504)
- **修复：** `McpComplianceTransport` 未转发 `setProtocolVersion` 和 `sessionId`，导致后续请求缺少 `MCP-Protocol-Version` 标头。
- **价值：** 提升 Streamable HTTP MCP 服务兼容性，尤其影响无状态服务器。

### 2. 修正系统设置与策略路径的加载顺序

- **PR：** [#30513](https://github.com/google-gemini/gemini-cli/pull/30513)
- **修复：** A2A Server 正确合并系统默认值、系统覆盖、用户设置和工作区设置，同时保留系统及用户级工具限制。
- **价值：** 修复多层配置未完整生效和策略边界被绕过的问题。

### 3. 修正 Shell 沙箱拒绝启发式中的空退出码判断

- **PR：** [#30512](https://github.com/google-gemini/gemini-cli/pull/30512)
- **修复：** 将错误的 `exitCode !== undefined` 判断改为正确处理 `null`。
- **价值：** 避免被信号终止或没有捕获信号的进程被误判为沙箱拒绝，属于 P1 安全与正确性修复。

### 4. 停止 MCP 工具调用后提示其可能已经生效

- **PR：** [#30507](https://github.com/google-gemini/gemini-cli/pull/30507)
- **修复：** Headless 模式收到 SIGINT 后，不再只记录“操作已取消”，而是说明工具调用可能已经产生副作用。
- **价值：** 防止恢复会话后模型或用户错误地重复执行非幂等操作。

### 5. 保留 MCP `structuredContent` 并报告仅含不支持内容块的响应

- **PR：** [#30622](https://github.com/google-gemini/gemini-cli/pull/30622)
- **修复：** 支持 MCP 2025-06-18 的 `structuredContent`，并妥善处理只返回不支持内容块的 MCP 响应。
- **价值：** 提升新版 MCP 服务兼容性，减少结构化结果丢失。

### 6. MCP 环境和请求头变量改为单次展开

- **PR：** [#30619](https://github.com/google-gemini/gemini-cli/pull/30619)
- **修复：** 避免环境变量替换结果被二次扫描，防止密码中的 `$`、嵌套变量等被错误展开。
- **价值：** 修复包含特殊字符的连接串、密码及 Header 配置被意外篡改的问题。

### 7. 修复 `settings.json` 中空值或非对象节点导致启动崩溃

- **PR：** [#30645](https://github.com/google-gemini/gemini-cli/pull/30645)
- **修复：** 对 `advanced: null`、`hooksConfig: null`、`security.auth: null` 等情况保留默认值并给出验证警告。
- **价值：** 避免用户配置中的单个无效字段导致 CLI 无法启动。

### 8. 改进 `/dev/null`、只读系统二进制和 `grep -e` 的安全告警误报

- **PR：** [#30608](https://github.com/google-gemini/gemini-cli/pull/30608)
- **修复：** 调整 `findUntrustedFlags()`，避免把常见无害命令误判为不可信参数。
- **价值：** 降低安全告警噪声，减少正常开发流程被打断。

### 9. 为反复低收益的自动上下文压缩增加收敛保护

- **PR：** [#30610](https://github.com/google-gemini/gemini-cli/pull/30610)
- **修复：** 当压缩几乎不能减少 Token 时停止重复尝试，避免进入低收益压缩循环。
- **价值：** 降低延迟和额外模型成本，提升长会话稳定性。

### 10. 为 `web_fetch` 增加总超时并停止超时后的回退处理

- **PR：** [#30638](https://github.com/google-gemini/gemini-cli/pull/30638)
- **修复：** 为重试、备用 HTTP 请求、响应体读取和摘要生成统一增加 120 秒截止时间，并响应调用方取消。
- **价值：** 避免网络调用长期占用 Agent，改善卡死和任务阻塞问题。

---

## 5. 功能需求趋势

### Agent 与 Subagent 能力

- **Agent 自治调度：** 希望模型自动识别何时应调用 Skills、Subagent、Browser Agent 或专用代码探索工具。
- **可靠性与可观测性：** 需要准确的完成/失败状态、超时恢复、上下文追踪，以及通过 `/chat share` 查看 Subagent trajectory。
- **并行与后台执行：** 支持多个 Subagent 共享记忆、并行协作，并允许用快捷键将本地 Agent 转入后台。
- **Agent 自描述：** 希望 CLI 能准确解释自身快捷键、参数和运行方式，减少配置错误。

### 工具与代码库理解

- **AST 感知工具：** 社区关注 AST grep、AST 文件读取和代码库映射，以减少大段文件读取、搜索噪声和 Token 消耗。
- **动态工具裁剪：** 工具超过模型或服务端限制时，应根据当前任务只暴露相关工具，而不是直接返回 400。
- **持久化任务跟踪：** 用文件型 CRUD 替代完全依赖对话上下文的 `WriteToDo`，降低跨会话“上下文腐烂”。

### 安全与沙箱

- **零依赖 OS 沙箱：** 在保留 Bash 原生效率的同时限制文件、网络和进程权限。
- **破坏性操作防护：** 对 `git reset --hard`、强制分支操作、数据库修改等设置更明确的禁止或确认策略。
- **工作区级策略：** 将安全策略从全局配置扩展到工作区范围。

### MCP 与扩展生态

- **协议兼容：** 修复协议版本、Session ID、结构化内容和请求 Header 的兼容问题。
- **Browser Agent 韧性：** 增加会话接管、锁恢复、Wayland 兼容及设置覆盖能力。
- **扩展加载稳定性：** 修复扩展 checkout 引用解析和完整性校验，并清理已删除命令的文档残留。

### 性能、成本与可观测性

- **上下文压缩效率：** 避免低收益压缩循环和超大文件导致上下文膨胀。
- **网络操作可控性：** `web_fetch` 等工具需要明确总超时、取消和回退边界。
- **Agent 评测：** 建立 Subagent 行为评测、基准集及单个有效用例的回归验证。

---

## 6. 开发者关注点

1. **Subagent 状态必须可信**  
   最大轮数、异常终止和浏览器启动失败不能被包装为 `GOAL`/`success`。自动化系统尤其依赖这一信号作出重试或放弃决策。

2. **委派路径容易出现“假完成”或永久卡死**  
   Generalist Agent 卡死、Browser Agent 在 Wayland 失败，以及交互式 Vite 创建任务停在提示处，都暴露出缺少统一超时、取消和恢复机制。

3. **MCP 是当前高优先级兼容性焦点**  
   社区同时关注协议版本 Header、Session ID、`structuredContent`、环境变量二次展开等问题，说明 Gemini CLI 的 MCP 实际部署兼容仍需持续加强。

4. **安全机制既要有效，也要减少误报**  
   沙箱退出码判断、不可信参数检测、破坏性 Git 操作和工作区策略受到关注；开发者希望系统保持谨慎，但不能因常见命令频繁误阻断工作。

5. **配置行为需要统一且可预测**  
   Browser Agent 忽略 `maxTurns`、系统策略路径合并错误、`settings.json` 空节点导致启动崩溃，均反映出配置加载、合并、验证和子代理应用之间存在不一致。

6. **长会话的 Token 和时间成本需要治理**  
   AST 精确读取、低收益压缩收敛、持久化任务跟踪、`web_fetch` 总超时，均指向同一个目标：减少无效轮次，避免 Agent 在长任务中卡死或浪费预算。

7. **开发者希望 Agent 更主动地使用已有能力**  
   自定义 Skills、代码探索 Agent 和 Browser Agent 已经存在，但自动发现与路由不足。核心需求是让模型根据任务类型主动组合工具，而不是完全依赖用户显式点名。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-06**

## 今日速览

过去 24 小时无新版本发布，社区重点集中在**认证与远程会话稳定性、安装性能、MCP OAuth 兼容性、模型与子代理支持**等方面。新增反馈显示，Windows 桌面端升级后出现会话启动超时，同时 `copilot --version` 在解析参数前仍会解压约 328 MB 内容，反映出 CLI 的性能与升级体验仍有明显改进空间。

---

## 社区热点 Issues

### 1. [#5686：Desktop app 1.6.x 新会话无法应用 Sandbox 配置](https://github.com/github/copilot-cli/issues/5686)

- **状态**：OPEN；2026-12-06 创建
- **重要性**：Windows 桌面应用从 1.5.0 自动升级至 1.6.1/1.6.2 后，约一半新会话因 `Timed out applying the Sandbox configuration` 启动失败，属于明确的版本回归。
- **社区反应**：目前暂无评论或点赞，但问题直接影响新会话创建，且重试有时可以恢复。

### 2. [#5685：`copilot --version` 无条件解压 328 MB 文件](https://github.com/github/copilot-cli/issues/5685)

- **状态**：OPEN；2026-12-06 更新
- **重要性**：在全新或隔离的 `HOME` 环境中，执行只读版本查询也会先解压 246 个文件、约 328 MB 内容，耗时约 0.98 秒，启动成本明显偏高。
- **社区反应**：暂无评论和点赞，但该问题影响所有 CLI 启动场景，尤其不利于脚本调用、CI 和低性能设备。

### 3. [#5283：Copilot Free 账户远程环境受 remote-control 策略阻止](https://github.com/github/copilot-cli/issues/5283)

- **状态**：OPEN；2026-12-06 更新
- **重要性**：个人 GitHub 账户启用 Copilot Free 后，即使本地 incoming-connection 设置已开启，远程访问仍因策略限制失败，暴露出账户能力、本地配置和实际服务策略之间的不一致。
- **社区反应**：已有 6 条评论、11 个点赞，是本期热度最高的问题之一，说明远程开发是用户高频需求。

### 4. [#5611：macOS 上 Microsoft Entra 登录窗口无法输入或粘贴](https://github.com/github/copilot-cli/issues/5611)

- **状态**：OPEN；2026-12-05 更新
- **重要性**：macOS 用户选择“Your organization (Microsoft Entra)”登录时，认证窗口虽显示输入光标，但键盘输入和 `Cmd+V` 均无效，直接阻塞组织账户认证。
- **社区反应**：已有 10 条评论，为当前评论数最多的 Issue；但尚无点赞，关注度主要来自实际问题反馈。

### 5. [#5666：恢复完整、持续显示推理输出的选项](https://github.com/github/copilot-cli/issues/5666)

- **状态**：OPEN；2026-12-05 更新
- **重要性**：近期更新后，Claude 模型的推理输出由完整内容改为两行滚动摘要，降低了开发者排查模型行为、工具调用和复杂任务过程的可见性。
- **社区反应**：已有 3 条评论、2 个点赞。该需求直接关系到 CLI 的可观测性和专业开发体验。

### 6. [#5674：MCP OAuth discovery 未携带服务器配置的 headers](https://github.com/github/copilot-cli/issues/5674)

- **状态**：OPEN；2026-12-05 更新
- **重要性**：`mcp-config.json` 中的自定义 headers 会用于普通 MCP 请求，却未用于 OAuth discovery，导致位于 Azure API Management 等网关后的远程 MCP 服务无法完成认证。
- **社区反应**：已有 1 条评论、1 个点赞；问题边界清晰，属于 MCP 企业部署场景中的兼容性缺陷。

### 7. [#5676：支持 MCP OAuth 自定义 redirect path](https://github.com/github/copilot-cli/issues/5676)

- **状态**：OPEN；2026-12-05 更新
- **重要性**：Copilot CLI 固定使用 `http://127.0.0.1:<port>/` 作为动态客户端注册回调，无法满足只允许特定 loopback redirect URI 路径的授权服务器。
- **社区反应**：已有 1 条评论。该功能请求与 OAuth 安全策略、企业网关和远程 MCP 接入紧密相关。

### 8. [#5413：子代理无法使用 `hydrafusion` 和 `hydrafusion-max`](https://github.com/github/copilot-cli/issues/5413)

- **状态**：OPEN；2026-12-05 更新
- **重要性**：`task` 工具和 `/model` 列表会展示这两个模型，但实际启动子代理时不可用，形成模型发现、参数校验与运行时能力不一致的问题。
- **社区反应**：已有 1 条评论。虽然热度不高，但会影响用户对模型目录和实验功能可靠性的判断。

### 9. [#5672：1.0.120 中 AHP 会话仍引发内存激增与遥测同意循环](https://github.com/github/copilot-cli/issues/5672)

- **状态**：CLOSED；2026-12-05 更新
- **重要性**：此前问题在 Windows x64 的 1.0.120 版本中仍可复现；打开 relay 模式 AHP 会话后，本地进程数秒内从约 500 MB 增长至 800 MB 以上，并产生大量日志。
- **社区反应**：已有 1 条评论。问题虽被关闭，但复现信息显示修复可能尚未完整覆盖相关会话场景。

### 10. [#4692：CLI 未正确采用组织默认 Enterprise model](https://github.com/github/copilot-cli/issues/4692)

- **状态**：CLOSED；2026-12-05 更新
- **重要性**：组织已将默认模型配置为 `MAI-Code-1.1-Flash`，但 CLI 提示该模型对账户不可用并回退到默认模型，与 VS Code 和 GitHub Desktop 的行为不一致。
- **社区反应**：已有 2 条评论。该问题影响企业模型治理、策略一致性和用户对默认模型的预期。

---

## 重要 PR 进展

> 过去 24 小时仅有 1 条 PR 更新，无足够条目凑满 10 项，以下按实际数量呈现。

### [#5684：安装失败时保留现有可用二进制文件](https://github.com/github/copilot-cli/pull/5684)

- **状态**：OPEN；2026-12-05 创建并更新
- **修复内容**：当前安装流程会直接覆盖 `$PREFIX/bin/copilot`；若归档解压中断或失败，旧的可用版本可能被部分可执行文件替换。
- **实现方案**：先在目标文件系统的临时目录中暂存新二进制，验证其为非空普通文件并设置可执行权限，再进行安全替换。
- **价值**：降低安装失败导致 CLI 无法启动的风险，增强升级过程的原子性和可靠性。
- **社区反应**：暂无评论或点赞，当前仍处于开放审查阶段。

---

## 功能需求趋势

### 1. 身份认证与组织账户接入

社区持续关注 Microsoft Entra、组织默认模型和 OAuth 认证流程。macOS 登录窗口无法输入、个人账户远程访问被策略拦截，以及 CLI 与其他 GitHub 客户端的模型选择不一致，均表明认证与组织策略需要更统一、可靠地落地。

相关 Issue：

- [#5611：macOS Microsoft Entra 登录输入失效](https://github.com/github/copilot-cli/issues/5611)
- [#5283：Copilot Free 远程访问受策略限制](https://github.com/github/copilot-cli/issues/5283)
- [#4692：Enterprise 默认模型不一致](https://github.com/github/copilot-cli/issues/4692)

### 2. MCP 生态与企业网关兼容

当前 MCP 需求已从“能够连接远程服务器”深入到 OAuth discovery、动态客户端注册、回调路径和自定义认证头等细节。社区希望 MCP 配置中的 headers 和 redirect URI 策略得到完整支持。

相关 Issue：

- [#5674：OAuth discovery 忽略自定义 headers](https://github.com/github/copilot-cli/issues/5674)
- [#5676：支持自定义 OAuth redirect path](https://github.com/github/copilot-cli/issues/5676)

### 3. 模型选择、子代理与推理可观测性

用户不仅要求模型被正确列出，还要求这些模型能实际用于子代理。同时，完整推理输出对复杂任务调试仍然重要。需求重点由“新增模型名称”转向“模型能力准确可用、过程可追踪”。

相关 Issue：

- [#5413：子代理不可用 `hydrafusion` 系列模型](https://github.com/github/copilot-cli/issues/5413)
- [#5666：恢复完整推理输出](https://github.com/github/copilot-cli/issues/5666)

### 4. 会话可靠性与桌面端升级质量

AHP 会话内存增长、遥测同意循环，以及桌面端升级后 Sandbox 配置超时，集中在会话生命周期、插件和升级兼容性上。版本发布前需要更充分的跨平台、跨客户端回归验证。

相关 Issue：

- [#5672：AHP 会话内存激增与遥测循环](https://github.com/github/copilot-cli/issues/5672)
- [#5686：Desktop 1.6.x 会话启动超时](https://github.com/github/copilot-cli/issues/5686)

### 5. CLI 启动性能与安装原子性

`--version` 等轻量命令触发大规模文件解压，说明 CLI 启动和包缓存策略仍有优化空间。安装 PR 强调原子替换，则反映出用户对“升级失败不破坏现有版本”的基本可靠性要求。

相关 Issue 与 PR：

- [#5685：版本查询前无条件解压 328 MB](https://github.com/github/copilot-cli/issues/5685)
- [#5684：安装失败时保留现有二进制](https://github.com/github/copilot-cli/pull/5684)

---

## 开发者关注点

- **认证流程必须可用且行为一致**：尤其是 macOS 图形登录、Microsoft Entra、个人账户和组织策略之间的组合。
- **远程访问不能只停留在“设置已开启”**：用户期望本地配置能够准确反映服务端的实际可用性，并获得明确的策略说明。
- **远程 MCP 接入需要兼容真实企业基础设施**：自定义 headers、OAuth discovery 和动态回调路径是当前最明确的集成障碍。
- **模型目录必须与运行时能力一致**：列表中出现但无法调用的模型会直接损害信任，应统一 `/model`、`task` 参数校验和后端路由。
- **复杂任务需要完整推理上下文**：两行滚动摘要不足以支持模型行为调试和任务复盘。
- **升级与安装过程应具备故障安全性**：安装失败时保留旧版本是底线；轻量命令也应避免不必要的数百 MB 解压。
- **桌面端与 CLI 的版本组合需要更严格的回归测试**：Sandbox 配置、AHP 会话和遥测流程应覆盖 Windows 等主要平台的端到端场景。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-06

## 今日速览

过去 24 小时没有新版本发布，但社区讨论高度集中在 **Free Tier 限额与恢复机制、Desktop 稳定性、Windows 兼容性以及会话生命周期管理**。代码侧则出现一轮密集的 Core 性能与架构重构，涵盖会话搜索、Provider 快照、MCP 启动、SQLite 映射、OAuth 流程与文件监听等热点路径，同时新增了面向决策模型的 `decide` 工具。

---

## 社区热点 Issues

1. **Free Tier 用量耗尽、重置失效成为最大讨论焦点**
   - 这是免费额度问题的统一反馈入口，涵盖“免费消息已用尽”“重置时间到了但额度未恢复”等高频现象。
   - Issue 累计 **441 条评论、32 个点赞**，远高于其他议题，反映免费用户对额度提示、重置准确性和 Desktop 行为一致性的强烈诉求。
   - 链接：[Issue #59387](https://github.com/anomalyco/opencode/issues/59387)

2. **官方 VS Code 扩展成为最受期待的功能之一**
   - 用户希望将 OpenCode 作为原生 VS Code 扩展运行，以便在编辑器中直接使用 Agent 能力。
   - 获得 **168 个点赞、44 条评论**，是本次列表中点赞数最高的 Issue，显示 IDE 集成仍是最明确的产品扩展方向。
   - 链接：[Issue #11176](https://github.com/anomalyco/opencode/issues/11176)

3. **Windows 每秒闪出黑窗口，影响桌面端使用体验**
   - OpenCode 启动的子进程未使用 `CREATE_NO_WINDOW`，包括频繁调用的 `git.exe`，导致控制台窗口不断闪现。
   - 累计 **22 条评论、8 个点赞**；该问题与旧版相关 Issue 重复出现，说明 Windows 进程创建策略仍未彻底修复。
   - 链接：[Issue #52266](https://github.com/anomalyco/opencode/issues/52266)

4. **Desktop 在不支持 SSE4.2 的旧 CPU 上启动即崩溃**
   - 新版 Bun 运行时依赖 SSE4.2，老处理器用户会遇到 Error 134，Desktop 无法启动。
   - 累计 **13 条评论**。这暴露了新版运行时对硬件兼容性的回归，也影响旧设备与低成本部署环境。
   - 链接：[Issue #59461](https://github.com/anomalyco/opencode/issues/59461)

5. **后台 Agent 在关闭应用后仍持续运行**
   - 用户关闭 OpenCode 后，Agent 仍在后台执行操作，重新打开才发现任务一直运行。
   - 累计 **8 条评论、5 个点赞**。问题涉及 Desktop 生命周期与进程清理，对代码修改、文件写入类任务尤其重要。
   - 链接：[Issue #55214](https://github.com/anomalyco/opencode/issues/55214)

6. **会话被单个异常 Tool Result 卡死，无法继续执行**
   - 一个格式错误的工具结果可能导致整个 Session 持续报 `Failed to drain Session`，新会话正常但旧会话无法恢复。
   - 已有 **5 条评论**，并被标记为可复现；“单条坏数据拖垮整个会话”的容错问题受到关注。
   - 链接：[Issue #50775](https://github.com/anomalyco/opencode/issues/50775)

7. **HTTP 413 图片请求未触发会话恢复**
   - V2 将通用 HTTP 413 分类为 `payload-too-large`，但恢复逻辑只处理 `context-overflow`，导致包含内联图片的会话无法继续。
   - 累计 **6 条评论**。问题同时涉及错误分类、图片负载管理和会话恢复策略。
   - 链接：[Issue #53107](https://github.com/anomalyco/opencode/issues/53107)

8. **单次请求累积 52 张图片，超过模型 50 张上限**
   - 用户遍历图片资产时，请求图片数量持续增加，最终触发 Provider 限制并使会话失败。
   - 累计 **6 条评论、2 个点赞**，与上一项共同指向多模态资源管理和请求裁剪能力不足。
   - 链接：[Issue #47721](https://github.com/anomalyco/opencode/issues/47721)

9. **共享回环地址上的硬编码端口阻止第二个客户端连接**
   - 后台服务默认固定绑定 `49374`，在共享设备、WSL 镜像或多用户场景中，第二个客户端可能只看到泛化超时错误。
   - 累计 **15 条评论**。问题暴露出服务发现、端口分配及错误诊断方面的不足。
   - 链接：[Issue #50672](https://github.com/anomalyco/opencode/issues/50672)

10. **CLI 审批弹窗抢占输入焦点，可能造成误点“始终允许”**
    - 用户正在输入时，Agent 发起的命令审批会中断输入，并把部分按键解释为审批选择。
    - 累计 **4 条评论**。该问题被标记为高严重度，涉及授权安全、焦点管理和 TUI 输入隔离。
    - 链接：[Issue #68565](https://github.com/anomalyco/opencode/issues/68565)

---

## 重要 PR 进展

1. **为 Code Mode 增加 `decide` 工具**
   - 新工具允许脚本调用低成本决策模型，以概率形式返回判断结果；通过 `search` 检索，不默认展示，仅在目录包含对应模型时注册。
   - 这是本日唯一明确的新功能型 Core PR，为分类、路由和结构化决策工作流提供了专门入口。
   - 链接：[PR #68644](https://github.com/anomalyco/opencode/pull/68644)

2. **优化 Session Search 归一化与批量行解码**
   - 将会话搜索中的归一化和数据库行解码改为更高效的批量路径，减少重复处理与 Schema 解码成本。
   - 对大量会话环境下的搜索延迟和资源占用具有直接改善。
   - 链接：[PR #68632](https://github.com/anomalyco/opencode/pull/68632)

3. **按 Revision 缓存 Provider 快照与集成列表**
   - 避免重复执行 SQLite 扫描、Effect Schema 解码以及完整 Provider/Integration 投影。
   - 目标是降低频繁调用 `Model.get()`、`Provider.list()` 等接口时的重复开销。
   - 链接：[PR #68639](https://github.com/anomalyco/opencode/pull/68639)

4. **引入机器控制优先级、Relay Governor 与自定义 Relay 配置**
   - 为 Relay 链路增加优先级与流量治理，防止 Relay Iroh 链路因资源占用而饿死其他工作。
   - 同时允许配置自定义 Relay，可提升复杂部署环境中的连接稳定性和资源隔离能力。
   - 链接：[PR #68625](https://github.com/anomalyco/opencode/pull/68625)

5. **减少 Shell 命令扫描中的无效词扫描和热循环切片**
   - 针对非目录命令跳过不必要的词扫描，并优化 Shell 扫描与输出辅助函数中的热路径分配。
   - 属于行为保持的性能优化，可降低高频工具调用中的 CPU 与 GC 压力。
   - 链接：[PR #68643](https://github.com/anomalyco/opencode/pull/68643)

6. **缓存归一化后的 models.dev Gzip 快照**
   - 避免每次读取约 9.8 MB 模型数据后重新执行完整 Schema 解码与归一化，改为在 KV 中缓存处理后的结果。
   - 有望显著减少启动或模型列表刷新时的 CPU、内存和延迟开销。
   - 链接：[PR #68631](https://github.com/anomalyco/opencode/pull/68631)

7. **统一 Provider 插件的 OAuth Loopback 流程**
   - 抽取并复用 PKCE 与 Loopback 回调样板代码，减少多个 Provider 插件中的重复实现。
   - PR 净减少约 71 行代码，有利于后续统一维护 OAuth 状态、回调与错误处理。
   - 链接：[PR #68640](https://github.com/anomalyco/opencode/pull/68640)

8. **合并重复的 Web Search Provider 插件并避免重复 SSE 解析**
   - 去重五个内置 Web Search Provider 插件，并消除 `WebSearchMcp.call` 中的双重 JSON/SSE 解析。
   - 可减少插件维护面并改善搜索工具调用的响应效率。
   - 链接：[PR #68638](https://github.com/anomalyco/opencode/pull/68638)

9. **复用 Drizzle SQLite Builder 与 Row Mapper**
   - 删除数据库目录中大量重复的查询构造和行映射代码，PR 净减少约 603 行。
   - 对提升 Core 数据访问层一致性和后续维护效率具有直接价值。
   - 链接：[PR #68634](https://github.com/anomalyco/opencode/pull/68634)

10. **按 Location 缓存 PluginHost 基础上下文**
    - 将插件宿主基础上下文构建提升到 Location 级别复用，避免每个插件重复创建公共状态。
    - 可减少多插件环境中的初始化开销与对象分配，同时保持插件接口行为不变。
    - 链接：[PR #68628](https://github.com/anomalyco/opencode/pull/68628)

---

## 功能需求趋势

### 1. IDE 与编辑器集成

- 用户最希望获得 **官方 VS Code 扩展**，将 Agent 调用、上下文获取和权限审批直接集成到日常编辑器工作流。
- 社区关注点不仅是命令面板入口，还包括原生侧边栏、选中代码上下文、快捷键、Diff 审查和权限提示。
- 代表议题：[Issue #11176](https://github.com/anomalyco/opencode/issues/11176)

### 2. Desktop 输入与交互体验

- 语音/语音输入需求持续升温：[Issue #33300](https://github.com/anomalyco/opencode/issues/33300)。
- 快捷键希望覆盖 Prompt 提交、换行和备用投递行为，而不只局限于已有编辑器：[Issue #43088](https://github.com/anomalyco/opencode/issues/43088)。
- Desktop 的侧栏、会话布局、焦点抢占和渲染冻结等问题，体现出 UI 生命周期管理仍需加强：
  - [Issue #67681](https://github.com/anomalyco/opencode/issues/67681)
  - [Issue #68565](https://github.com/anomalyco/opencode/issues/68565)
  - [Issue #68605](https://github.com/anomalyco/opencode/issues/68605)

### 3. 模型与 Provider 扩展

- 社区持续要求 OpenCode Go 纳入更多模型，近期代表请求为 Amazon Ergo 1.0：[Issue #68546](https://github.com/anomalyco/opencode/issues/68546)。
- 免费额度问题表明，“更多模型 + 可控额度 + 透明重置”正在成为套餐体验的核心竞争点。

### 4. 会话生命周期与可控性

- 社区希望增加可持久化的 Session Pause，并区分软暂停、硬暂停和终止：
  - [Issue #63875](https://github.com/anomalyco/opencode/issues/63875)
  - [Issue #60107](https://github.com/anomalyco/opencode/issues/60107)
- 后台 Shell、关闭应用后的 Agent、Worktree 残留 PTY 等问题，凸显了“任务必须随会话或应用一起停止”的需求。

### 5. 搜索、工具调用与 Agent 能力

- 官方 VS Code 扩展之外，Artifact 页面还希望支持对本地 Server 的全文检索：[Issue #67533](https://github.com/anomalyco/opencode/issues/67533)。
- `decide` 工具 PR 表明，社区和开发者正在探索更明确的决策模型接口，而不仅是通用文本生成。
- 恢复前台 Subagent 执行也是高关注需求：[Issue #64073](https://github.com/anomalyco/opencode/issues/64073)。

### 6. 稳定性、兼容性与跨平台支持

- Windows 子进程闪窗、旧 CPU 启动崩溃、Android/Termux 原生运行失败，说明桌面端、CLI 和服务端仍需更系统的兼容性测试。
- WSL、Kubernetes、共享回环地址和多用户部署问题，反映出服务端监听、端口分配和文件监听仍存在边界场景缺口。

---

## 开发者关注点

1. **额度规则必须透明且可恢复**
   - Free Tier 不只是“限额是否足够”，用户更在意额度耗尽提示是否准确、重置是否按时生效，以及 Desktop 与其他客户端表现是否一致。
   - 参考：[Issue #59387](https://github.com/anomalyco/opencode/issues/59387)

2. **会话必须可中断、可恢复、可终止**
   - 关闭应用后 Agent 继续运行、异常 Tool Result 卡死 Session、HTTP 413 无法恢复，均说明会话状态机仍缺少足够的容错和生命周期控制。
   - 参考：
     - [Issue #55214](https://github.com/anomalyco/opencode/issues/55214)
     - [Issue #50775](https://github.com/anomalyco/opencode/issues/50775)
     - [Issue #53107](https://github.com/anomalyco/opencode/issues/53107)

3. **多模态请求需要主动裁剪与错误分类**
   - 图片数量可能持续累积到超过 Provider 上限；HTTP 413 又不能被正确识别为可恢复上下文问题。
   - 期待改进方向包括资产去重、请求前预算、上下文压缩，以及更准确的错误分类与恢复策略。

4. **Windows 和老旧硬件兼容性不能被忽视**
   - `CREATE_NO_WINDOW`、SSE4.2 指令要求以及 Desktop IPC/渲染冻结都直接影响可用性。
   - Windows 用户还容易遇到 Worktree 目录被孤立 PTY 锁定的问题：
     - [Issue #52266](https://github.com/anomalyco/opencode/issues/52266)
     - [Issue #59461](https://github.com/anomalyco/opencode/issues/59461)
     - [Issue #64317](https://github.com/anomalyco/opencode/issues/64317)

5. **审批交互必须避免焦点劫持**
   - CLI 中审批弹窗抢占输入可能造成错误授权，这是安全体验问题，而不只是界面瑕疵。
   - 理想方案包括输入缓冲区隔离、焦点保持、非阻塞审批，以及更明确的高风险操作反馈。

6. **Core 性能优化开始进入系统化阶段**
   - 本轮 PR 集中处理会话搜索、模型快照、MCP 启动、OAuth、Web Search、Shell 扫描和数据库映射。
   - 优化重点从单点微调转向减少重复初始化、批量解码、延迟加载和热路径分配，表明 v2 Core 正进入架构收敛与性能治理阶段。

7. **服务部署需要摆脱硬编码假设**
   - 固定端口、共享 UID 容器中的文件监听阻塞，以及后台服务残留进程，都说明服务模式仍需强化动态分配、容器兼容和可靠清理。
   - 参考：
     - [Issue #50672](https://github.com/anomalyco/opencode/issues/50672)
     - [Issue #62687](https://github.com/anomalyco/opencode/issues/62687)

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-12-06

## 今日速览

过去 24 小时共更新 **49 个 Issue**、**27 个 PR**，社区重点明显集中在两条主线：一是 **ACP 客户端能力补齐**，包括会话发现、子代理状态、通知与内存活动同步；二是 **修复持续阻塞 CI 的基础问题**，覆盖 Cargo.lock、Windows 编译、rustfmt、Clippy 与 Bash 环境继承。

当前多起高优先级问题已关闭或进入修复 PR，说明主干分支的 CI 健康度正在恢复；不过 Swarm 状态机、后台任务结果准确性、跨平台安装与升级仍有较多未决事项。

## 社区热点 Issues

### 1. ACP 后台任务通知未发送给客户端
[#2559](https://github.com/1jehuang/jcode/issues/2559)  
ACP 客户端即使声明支持 `notices`，后台任务通知仍未映射为 `session/update` notice，客户端可能直接丢包或收到重复标题。该问题直接影响 IDE/编辑器端的异步任务可见性，已有 3 条讨论，并由 [PR #2560](https://github.com/1jehuang/jcode/pull/2560) 对应修复。

### 2. Swarm 成员状态可能永久卡在非终态
[#2563](https://github.com/1jehuang/jcode/issues/2563)  
已 spawn、running 或 queued 的成员可能没有正常退出路径，导致协调器 TUI、`swarm list` 和 ACP 客户端长期误报成员仍在运行。该问题属于高优先级状态机缺陷，已有 [PR #2564](https://github.com/1jehuang/jcode/pull/2564) 通过陈旧状态清扫机制修复。

### 3. 主分支 Cargo.lock 门禁失效
[#2561](https://github.com/1jehuang/jcode/issues/2561)  
新增 `jcode-provider-core` 依赖后未更新 Cargo.lock，导致所有使用 `cargo --locked` 的 CI 和本地门禁失败，直接影响主干及依赖分支构建。问题已关闭，并出现 [#2562](https://github.com/1jehuang/jcode/pull/2562) 与综合修复 [PR #2577](https://github.com/1jehuang/jcode/pull/2577)。

### 4. Windows 构建因 Tokio 导入条件错误失败
[#2567](https://github.com/1jehuang/jcode/issues/2567)  
`tokio::time::sleep` 导入被遗留的 `cfg` 条件错误限制，导致 Windows 编译出现 E0425。该问题造成全部相关 Windows CI 任务失败，已由 [PR #2568](https://github.com/1jehuang/jcode/pull/2568) 修复。

### 5. Windows 电源计划模块缺少 feature
[#2572](https://github.com/1jehuang/jcode/issues/2572)  
`jcode-sys` 使用的六个电源计划 API 在 `windows-sys 0.59` 中要求启用 `Win32_System_Registry`，但项目未配置对应 feature，造成 Windows 构建失败。问题已关闭，修复见 [PR #2573](https://github.com/1jehuang/jcode/pull/2573)。

### 6. 主分支同时出现格式、未使用导入及测试失败
[#2574](https://github.com/1jehuang/jcode/issues/2574)  
除 Cargo.lock 问题外，主干还在 rustfmt、Clippy 未使用导入和 setup-hints 测试上触发红灯，显示质量门禁存在叠加失效。社区通过 [PR #2575](https://github.com/1jehuang/jcode/pull/2575) 和综合修复 [PR #2576](https://github.com/1jehuang/jcode/pull/2576) 集中处理。

### 7. Bash 子进程未继承环境变量 overlay
[#2569](https://github.com/1jehuang/jcode/issues/2569)  
环境变量 overlay 迁移后，Bash 工具启动子进程时未按新契约继承配置，导致浏览器会话测试出现 `KeyError: JCODE_HOME`。这是影响工具链一致性和测试可信度的高优先级回归，已有 [PR #2570](https://github.com/1jehuang/jcode/pull/2570)。

### 8. 旧版客户端无法自动更新
[#2430](https://github.com/1jehuang/jcode/issues/2430)  
macOS、Windows、Linux aarch64 及 FreeBSD 上停留在 v1.0.1 或更早版本的客户端，无法识别 v1.1.2 为最新版本，`jcode update` 错误显示“Already up to date”。问题直接影响发布分发链路，且由项目作者本人跟踪。

### 9. Vault 凭据接口未绑定授权中的 provider
[#2482](https://github.com/1jehuang/jcode/issues/2482)  
`GET /v1/vault/credential` 没有像通用代理路径一样校验 `X-Jcode-Provider` 是否与租户 grant 一致，持有有效授权的租户可能读取其他 provider 的凭据。该问题带有明确安全属性，已有 [PR #2483](https://github.com/1jehuang/jcode/pull/2483) 修复。

### 10. 移交后的后台 Bash 任务错误报告成功
[#2481](https://github.com/1jehuang/jcode/issues/2481)  
前台 Bash 调用超过自动移交预算后转为后台任务，即使最终以非零状态退出，任务仍可能记录为 `Completed`、退出码为 0。这会让 Agent 和上层编排误判执行结果，属于影响自动化可靠性的关键缺陷。

## 重要 PR 进展

### 1. 综合修复六项 CI 阻断问题
[PR #2577](https://github.com/1jehuang/jcode/pull/2577)  
集中处理 Cargo.lock、Windows 编译、rustfmt、Bash 环境继承和 agentgrep 错误提示等问题，适合作为 CI 恢复的主线参考。另有已关闭的同类综合 PR [#2576](https://github.com/1jehuang/jcode/pull/2576)。

### 2. ACP 转发子代理状态、思考与计划更新
[PR #2553](https://github.com/1jehuang/jcode/pull/2553)  
将 `SwarmStatus` 映射为 `subagent_update`，并补齐推理、计划等事件转发，同时处理空闲会话事件未及时排空的问题，让 ACP 客户端行为更接近 TUI。

### 3. ACP 实现持久化会话列表
[PR #2571](https://github.com/1jehuang/jcode/pull/2571)  
实现 ACP v1 `session/list`，使客户端可以发现在终端中创建的既有会话，并通过 `session/load` 恢复。另有已关闭的重复实现 [#2565](https://github.com/1jehuang/jcode/pull/2565)。

### 4. ACP 通知映射为 notice 并去重标题
[PR #2560](https://github.com/1jehuang/jcode/pull/2560)  
补齐后台任务、Swarm 等通知到 ACP notice 的映射，同时解决映射正文重复标题的问题；依赖 notice 能力基础设施 [PR #2549](https://github.com/1jehuang/jcode/pull/2549) 先合并。

### 5. Bash 工具子进程应用环境 overlay
[PR #2570](https://github.com/1jehuang/jcode/pull/2570)  
恢复 Bash spawn 路径对进程环境 overlay 的继承，确保 `JCODE_HOME` 等配置在工具子进程中一致生效。

### 6. 修复 Vault 凭据与 grant provider 绑定
[PR #2483](https://github.com/1jehuang/jcode/pull/2483)  
让 `/v1/vault/credential` 拒绝与租户授权 provider 不一致的请求头，修复跨 provider 凭据读取风险。

### 7. Swarm 陈旧状态清扫与终态降级
[PR #2564](https://github.com/1jehuang/jcode/pull/2564)  
通过 staleness sweep 将卡住的 spawned、running 和 queued 成员转换为合适的终态，覆盖子进程死亡、未订阅、租约领取失败等异常路径。

### 8. API Key 池按 profile 管理并按 session 固定
[PR #2109](https://github.com/1jehuang/jcode/pull/2109)  
为命名 provider profile 引入 API key 池，每个 session 固定使用一个 key，以分散共享服务器上的预算和速率限制，对多租户部署尤其有价值。

### 9. Antigravity 识别 ACP 路由方法
[PR #2544](https://github.com/1jehuang/jcode/pull/2544)  
将 `api_method: "acp"` 作为 Antigravity 的一等路由类型处理，修复模型路由解析回退导致的 provider 调用异常。

### 10. macOS 剪贴板图片探测恢复
[PR #2452](https://github.com/1jehuang/jcode/pull/2452)  
修复 macOS `osascript` 脚本中的转义和 AppleScript 属性名问题，使图片剪贴板探测分支真正执行。

## 功能需求趋势

1. **ACP 与 IDE/编辑器集成持续深化**  
   社区最关注 ACP 的会话发现、后台通知、子代理生命周期、计划和记忆活动同步。目标是让 Zed 等客户端获得与 TUI 一致的可见性和可恢复性。代表问题：[#2559](https://github.com/1jehuang/jcode/issues/2559)、[#2558](https://github.com/1jehuang/jcode/issues/2558)、[#2552](https://github.com/1jehuang/jcode/issues/2552)。

2. **Swarm/多代理编排可靠性**  
   关注点包括成员终态、状态持久化、实时推送、历史恢复、移动端 API 和当前 TUI 内进入 worker。代表问题：[#2563](https://github.com/1jehuang/jcode/issues/2563)、[#2566](https://github.com/1jehuang/jcode/issues/2566)、[#2485](https://github.com/1jehuang/jcode/issues/2485)。

3. **跨平台发布与自动更新**  
   macOS、Windows、aarch64、FreeBSD 客户端升级失败，以及官网缺少 macOS/Windows 下载版本，反映发布元数据和分发渠道仍需加强。代表问题：[#2430](https://github.com/1jehuang/jcode/issues/2430)、[#2451](https://github.com/1jehuang/jcode/issues/2451)。

4. **后台任务输出与结果语义**  
   社区希望后台 Bash 的输出实时可见、非零退出码被正确传播、任务状态与持久化结果一致。代表问题：[#2481](https://github.com/1jehuang/jcode/issues/2481)、[#2480](https://github.com/1jehuang/jcode/issues/2480)。

5. **工具调用的可恢复性与 Agent UX**  
   参数错误应直接展示修正后的完整示例，减少模型重复失败；goal-based completion 则希望以可选验收条件决定任务能否进入 completed。代表问题：[#2494](https://github.com/1jehuang/jcode/issues/2494)、[#2445](https://github.com/1jehuang/jcode/issues/2445)。

6. **Provider 密钥隔离与模型路由**  
   除新 provider 适配外，共享环境中的 key 池化、按 session 固定、路由方法识别和 provider 授权绑定成为主要诉求。代表 PR：[#2109](https://github.com/1jehuang/jcode/pull/2109)、[#2544](https://github.com/1jehuang/jcode/pull/2544)。

## 开发者关注点

- **CI 可信度与主干健康度**：Cargo.lock 未同步、Windows 条件编译、rustfmt/Clippy 漂移和测试不稳定叠加出现，开发者希望基础门禁恢复为快速、确定且可复现的反馈。
- **多代理状态必须可终止、可持久化、可同步**：Swarm 成员卡死、重复等待旧结果、状态-only 报告在重启后丢失，以及移动端/ACP 收不到更新，是当前最高频的一致性问题。
- **后台执行结果不能“假成功”**：输出不可见、退出码被改写、状态与持久化记录脱节，会直接影响自动化编排和长时间运行任务。
- **工具错误信息应可直接指导重试**：错误信息不只应指出缺失字段，还应给出合法、已填充的参数示例，以降低 Agent 在大规模调用中的重复失误。
- **安全边界需要覆盖全部入口**：代理层已有 provider 绑定检查，但 Vault 凭据接口遗漏同等校验；开发者期待安全约束在所有路由和 HTTP 方法上保持一致。
- **客户端升级链路需要跨平台验证**：旧客户端无法识别新版 Release、官网平台版本信息缺失，说明发布标签、安装脚本和平台元数据之间仍缺少端到端校验。
- **跨平台细节仍是易发区**：Windows `windows-sys` feature、macOS AppleScript 脚本以及 Bash 环境传播等问题，均反映出平台分支覆盖和集成测试仍需加强。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi 社区动态日报｜2026-12-06

> 数据范围：`earendil-works/pi` 过去 24 小时更新的 Issues 与 PRs。  
> 过去 24 小时无新版本发布。

## 今日速览

- 社区讨论集中在**子代理模型转发、供应商错误语义、TUI 交互与扩展 API**。多个问题已通过针对性修复关闭，包括子代理继承不可解析 provider、Windows PowerShell 输出刷新等。
- 新需求继续向**长上下文模型、推理强度、实时引导与 TUI 编辑体验**延伸；同时，provider 注册刷新成本、OAuth 提示和错误分类等基础一致性问题仍待解决。
- PR 侧共有 **6 个更新项**，其中 3 个已关闭；仍开放的方向包括 Google AI Ultra 接入、推理别名去重和 TUI 热路径优化。

## 社区热点 Issues

1. **子代理无条件转发 `--model`，导致代码注册的 provider 在子进程中不可用**  
   父代理通过扩展注册 provider，但 `subagent` 示例无条件将 `provider/id` 传给以 `--no-extensions` 启动的子代理，最终破坏全部子代理。该问题已由修复 PR 跟进，是扩展生态与模型隔离机制之间兼容性的代表案例。  
   社区反应：2 条评论；Issue 已关闭。  
   [Issue #12856](https://github.com/earendil-works/pi/issues/12856)

2. **每次 `registerProvider` 都会触发完整模型运行时刷新**  
   注册、注销 provider 或 virtual model 时均同步更新后调用 `refresh({ allowNetwork: false })`。问题指出该流程可能造成不必要的重复刷新，是动态 provider、模型发现和多 provider 场景下的性能与架构隐患。  
   社区反应：3 条评论；Issue 仍开放且未分类。  
   [Issue #12807](https://github.com/earendil-works/pi/issues/12807)

3. **Bedrock Amazon Ergo-1.0 无法选择最大推理强度，推理参数未传给模型**  
   Pi 虽列出 `off` 至 `high` 等档位，但 `max` 被压低为 `high`，Converse 请求中也没有 effort 字段；通过 `thinkingLevelMap` 只能得到扁平映射。问题反映 UI 能力声明、provider 映射和模型实际参数之间存在不一致。  
   社区反应：3 条评论；Issue 已关闭。  
   [Issue #12855](https://github.com/earendil-works/pi/issues/12855)

4. **`openai-completions` 在重试前丢失 SSE 错误码和错误类型**  
   HTTP 200 的 SSE 流中包含 `code: 503` 时，错误被提前归类，无法触发重试；原始 `APIError` 的 status、code 和 retry 信息在适配层丢失。该问题直接影响瞬时故障恢复、配额控制和可观测性。  
   社区反应：4 条评论、1 个赞；Issue 已关闭。  
   [Issue #12169](https://github.com/earendil-works/pi/issues/12169)

5. **失败消息没有保留类型化的 provider 错误信息**  
   适配器捕获异常后只保存字符串 `errorMessage`，HTTP 状态、响应头中的 `retry-after`、限流重置时间及服务端错误码均被丢弃。调用方因此难以区分限流、认证失败、服务端错误和可重试故障。  
   社区反应：1 条评论；Issue 已关闭。  
   [Issue #12852](https://github.com/earendil-works/pi/issues/12852)

6. **运行过程中手动执行 `/compact` 会中止当前 turn**  
   `AgentSession.compact()` 首先调用 `abort()`，交互模式又绕过了“流式输出时排队”的处理逻辑，因此压缩上下文会取消当前生成和前台工具。开发者期望压缩请求被排队，在 agent 空闲后执行。  
   社区反应：1 条评论；Issue 已关闭。  
   [Issue #12854](https://github.com/earendil-works/pi/issues/12854)

7. **长时间工具调用期间，排队的 steering 消息无法及时送达**  
   例如执行耗时数分钟的安装命令时，用户通过 Enter 发送的消息会一直排队，直到工具调用结束，期间 agent 显得无响应。社区希望工具运行期间仍能注入方向调整，而不必按 Esc 中止工作。  
   社区反应：1 条评论；Issue 已关闭。  
   [Issue #12846](https://github.com/earendil-works/pi/issues/12846)

8. **Rex 普通 TUI 模式下不显示 Pi 的运行状态**  
   相同场景下，全屏模式可显示 working status，但普通 TUI 不显示，`PI_PROGRAM_STATUS=1` 也无法解决。多标签页使用时，用户难以判断哪些 Pi 会话仍在运行。  
   社区反应：5 条评论；Issue 已关闭。  
   [Issue #11519](https://github.com/earendil-works/pi/issues/11519)

9. **`/mcp` 对采用 provider 认证的服务器仍显示 OAuth 登录提示**  
   CLI 已支持通过 `auth.provider` 指向 Radius 等 provider 认证，但交互式 `/mcp` 仍显示 “Sign in” 和 MCP OAuth 提示，造成认证方式不一致并可能误导用户。  
   社区反应：2 条评论；Issue 仍开放且未分类。  
   [Issue #12756](https://github.com/earendil-works/pi/issues/12756)

10. **扩展无法实现“滚动到指定记录”，限制书签和消息跳转能力**  
    当前扩展 API 不能控制 transcript 滚动位置，因此无法构建书签、仅在用户消息间跳转，或定位到某条历史记录。该缺口直接限制了编辑器式导航和长期会话管理能力。  
    社区反应：2 条评论；Issue 以 no-action 关闭。  
    [Issue #12671](https://github.com/earendil-works/pi/issues/12671)

## 重要 PR 进展

> 过去 24 小时实际更新的 PR 共 6 个；以下按重要性列出全部条目。

1. **Google AI Ultra plan**  
   面向 Google AI Ultra 套餐的接入提案仍处于开放状态，目标是完善高价、高能力模型渠道的支持。由于尚未提供摘要，具体兼容模型、认证方式与限制仍需继续关注。  
   状态：OPEN。  
   [PR #12614](https://github.com/earendil-works/pi/pull/12614)

2. **修复子代理仅向可解析 provider 转发 `--model`**  
   不再无条件将父会话模型传给子代理，而是检查子进程能否解析相应 provider；由扩展在父进程中动态注册的 provider 将通过可解析路径处理。  
   状态：已关闭，对应修复 [#12856](https://github.com/earendil-works/pi/issues/12856)。  
   [PR #12859](https://github.com/earendil-works/pi/pull/12859)

3. **为编辑器加入 inline ghost-text 建议**  
   尝试以最小参考实现提供输入框内联补全建议，直接回应此前多次提出的编辑器需求。由于 PR 已关闭，该方案是否进入主线以及后续替代路线仍不明确。  
   状态：已关闭。  
   [PR #12858](https://github.com/earendil-works/pi/pull/12858)

4. **Windows PowerShell 5.1 下刷新 `Select-Object` stdout**  
   修复 PowerShell 对象管道中 stdout 未及时刷新的问题，避免命令输出延迟或无法正确传递至 agent 工具层。  
   状态：已关闭。  
   [PR #12857](https://github.com/earendil-works/pi/pull/12857)

5. **重放时避免生成重复的 reasoning alias**  
   将现有 `opencode-go` 重放归一化逻辑推广到所有需要 `reasoningContent` 的 OpenAI Completions 兼容后端，并加入双轮重放回归测试，防止 assistant reasoning 被重复附加。  
   状态：OPEN。  
   [PR #12848](https://github.com/earendil-works/pi/pull/12848)

6. **优化 TUI 中向前查找单词的标点正则性能**  
   将原本每次按键都重新编译的全局正则提升至模块作用域，避免编辑器热路径上的重复正则编译开销。  
   状态：OPEN。  
   [PR #12845](https://github.com/earendil-works/pi/pull/12845)

## 功能需求趋势

### 1. 模型与 Provider 扩展

- **新模型与服务商接入**：SubQ Savant 请求以内置 provider 形式接入，主打 4M token 上下文；Google AI Ultra 方案也持续推进。[Issue #12860](https://github.com/earendil-works/pi/issues/12860) · [PR #12614](https://github.com/earendil-works/pi/pull/12614)
- **推理强度参数准确映射**：Ergo-1.0 的 `max` reasoning effort 和 Bedrock 请求参数映射受到关注。[Issue #12855](https://github.com/earendil-works/pi/issues/12855)
- **动态 provider 生命周期**：注册、注销及 virtual model 操作需要更高效、可控的刷新机制。[Issue #12807](https://github.com/earendil-works/pi/issues/12807)
- **跨进程 provider 可用性**：父代理动态注册的 provider 与子代理的模型继承机制需要协调。[Issue #12856](https://github.com/earendil-works/pi/issues/12856)

### 2. TUI 与编辑器体验

- **内联 ghost-text 建议**：成为重复出现且关注度较高的编辑器需求。[PR #12858](https://github.com/earendil-works/pi/pull/12858)
- **选区文本转换 hook**：希望扩展能处理复制或粘贴前的选中文本，例如自动调整缩进。[Issue #12849](https://github.com/earendil-works/pi/issues/12849)
- **历史记录导航**：扩展需要 scroll-to-entry 能力，以支持书签、消息跳转和 transcript 定位。[Issue #12671](https://github.com/earendil-works/pi/issues/12671)
- **状态可见性**：普通 TUI 应稳定展示运行状态，尤其适用于多标签页和终端复用器。[Issue #11519](https://github.com/earendil-works/pi/issues/11519)
- **文本渲染与国际化**：Windows Terminal 中的 Arabic/Persian RTL 双向排版需求值得关注。[Issue #11579](https://github.com/earendil-works/pi/issues/11579)

### 3. Agent 生命周期与交互控制

- **运行中排队控制消息**：长工具调用期间应允许 steering 消息尽快送达。[Issue #12846](https://github.com/earendil-works/pi/issues/12846)
- **安全的上下文压缩**：`/compact` 应在空闲时执行，而不是中止正在运行的 turn。[Issue #12854](https://github.com/earendil-works/pi/issues/12854)
- **临时内存会话**：希望从运行中的 Pi 启动不落盘的临时 session。[Issue #12853](https://github.com/earendil-works/pi/issues/12853)
- **自定义消息事件语义**：文档称 `triggerTurn:false` 会触发 `message_end`，实际没有触发任何扩展事件，API 与文档需要统一。[Issue #12847](https://github.com/earendil-works/pi/issues/12847)

### 4. 错误处理、重试与认证

- **保留结构化错误**：错误对象需要保留 status、type、code、retry delay 和 reset time。[Issue #12852](https://github.com/earendil-works/pi/issues/12852)
- **准确的重试分类**：SSE 错误必须在适配器处理前保留原始状态码。[Issue #12169](https://github.com/earendil-works/pi/issues/12169)
- **统一认证提示**：CLI 与交互式 `/mcp` 应一致识别 provider auth 和 OAuth。[Issue #12756](https://github.com/earendil-works/pi/issues/12756)
- **重试参数透传**：`pi-messages` 需要接入 `maxRetries`、`maxRetryDelayMs` 和 `timeoutMs`。[Issue #12850](https://github.com/earendil-works/pi/issues/12850)

### 5. 扩展 API 与工具复用

- **导出语言无关 helper**：`codemode` 和 `tool_search` 中的 BM25、输出截断、图片保存、耗时/费用格式化等工具，希望可供其他代码工具复用。[Issue #12851](https://github.com/earendil-works/pi/issues/12851)
- **分支摘要完整性**：Code Mode 嵌套调用的文件路径可能从 branch summary 中丢失，需要增强变更追踪。[Issue #12843](https://github.com/earendil-works/pi/issues/12843)
- **会话恢复可靠性**：临时 overlay agent-dir 场景下，恢复提示中的路径可能已失效。[Issue #12844](https://github.com/earendil-works/pi/issues/12844)

## 开发者关注点

- **错误不能只靠字符串判断**：开发者希望以结构化方式处理限流、重试等待时间、认证失败和服务端错误，而不是解析 `errorMessage`。
- **流式执行期间的可控性**：长工具调用时需要可插入 steering；`/compact` 等命令不应意外取消正在执行的工作。
- **子代理与扩展 provider 的边界**：父进程动态注册的 provider 如何安全传递给子代理，是扩展生态当前的重要兼容问题。
- **扩展 API 的可组合性不足**：滚动定位、选区转换、事件触发和 helper 导出等能力缺失，使部分高级编辑器与自动化功能难以用扩展实现。
- **终端状态与兼容性**：Rex、Windows Terminal、PowerShell 5.1 等环境暴露出的状态显示、stdout 刷新和 RTL 排版问题受到关注。
- **热路径性能**：除 provider 全量刷新外，TUI 单词跳转中的重复正则编译也反映出社区对输入延迟和资源浪费的敏感度提升。
- **文档与实际行为需要一致**：自定义消息事件、认证提示、恢复命令和模型转发等场景中，多处存在文档、CLI 与交互界面行为不一致的问题。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*