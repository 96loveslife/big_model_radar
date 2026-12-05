# AI CLI 工具社区动态日报 2026-12-05

> 生成时间: 2026-12-05 06:59 UTC | 覆盖工具: 8 个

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

**数据日期：2026-12-05｜范围：过去 24 小时 GitHub Issues、PRs 与 Releases**

## 1. 生态全景

AI CLI 正从“单轮代码生成器”加速转向**可扩展、可远程控制、可长期运行的软件工程 Agent 平台**，插件、MCP、子代理、Hooks、会话生命周期和跨端同步成为共同主线。与此同时，工具数量增长并未完全转化为稳定性，**Windows/WSL/Wayland 兼容、进程回收、权限边界、会话状态恢复**成为各项目集中暴露的短板。

不同生态已形成差异化路线：Claude Code 强在桌面端、Remote Control 与插件体验；Codex 聚焦云端、多模型、企业网关与事件驱动 Agent；Gemini CLI 强调子代理和 AST 级代码库理解；Copilot CLI 围绕 GitHub 企业治理和 MCP 生命周期展开；OpenCode 突出本地、多 Provider 和多代理；Pi 与 jcode 更偏可嵌入、可定制和开发者基础设施。

值得注意的是，今日多数工具的实质性功能进展来自 **PR 与 Issue 修复**，而非完整 Release Notes。社区反馈显示，下一阶段的竞争重点将从“模型能调用多少工具”转向“**能否可信、可控、可恢复地运行**”。

---

## 2. 各工具活跃度对比

> Issues、PR 按日报公开活动口径统计；同一 Issue 可能包含多条后续评论。

| 工具 | 今日 Issues | 今日 PR | Release 情况 | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 10 个热点 Issue | 0 个更新 | 1 个稳定版：`v2.1.337` | 社区关注度高，工程发布偏保守 |
| **OpenAI Codex** | 10 个热点 Issue | 10 个重要 PR | 9 个 Rust Alpha 预发布版本 | 极高，处于高频核心迭代期 |
| **Gemini CLI** | 10 个热点 Issue | 10 个重要 PR | 1 个 Nightly | 极高，功能与平台适配并行推进 |
| **GitHub Copilot CLI** | 10 个热点 Issue + 5 个其他 | 1 个更新 | 3 个版本：`v1.0.122-1`、`v1.0.122-0`、`v1.0.121` | 高，企业兼容与版本维护并重 |
| **Kimi Code CLI** | 0 | 0 | 无 | 当日无公开活动 |
| **OpenCode** | 10 个热点 Issue | 10 个重要 PR | 1 个版本：`v2.4.5` | 极高，处于高频开发期 |
| **jcode** | 2 个更新 Issue | 7 个更新 PR | 无 | 中低量、高聚焦 |
| **Pi** | 10 个热点 Issue | 9 个重要 PR | 无 | 极高，长会话与扩展运行时推进明显 |

### 活跃度解读

- **Codex、Gemini CLI、OpenCode** 的 PR 密度最高，属于典型快速迭代阶段。
- **Claude Code** 当日无 PR 更新，但社区议题数量与参与度很高，说明需求压力主要沉淀在 Issues。
- **Copilot CLI** 发布节奏稳定，但当日 PR 极少，更多表现为成熟版本持续修补企业环境缺口。
- **jcode** 规模较小，但 7 个 PR 对 2 个 Issue，呈现小团队集中打磨特征。
- **Kimi Code CLI** 当日无活动，不能据此判断整体成熟度或用户规模。

---

## 3. 共同关注的功能方向

### 3.1 MCP 从“能连接”转向“可靠、可治理、可观测”

多个项目都在修复 MCP 的最后一公里问题：

- **OpenCode**：发布 `v2.4.5`，断线后保留已加载工具并自动重连；修复旧版顶层配置丢失 `protocol` 字段。
- **Copilot CLI**：推动 OAuth discovery 携带自定义 Headers、动态客户端注册、自定义 redirect path、MCP 生命周期遥测和跨工作区加速。
- **Pi**：要求支持 MCP `2026-07-28` 无状态模式及 Streamable HTTP；社区持续追踪 Windows 强制退出后 MCP 子进程无法回收。
- **Gemini CLI**：工具数量超过约 400 个触发 HTTP 400，反映 MCP 规模扩大后的上下文与请求治理问题。
- **Claude Code**：Windows 本地 MCP 60 秒 readiness 超时，而远程连接成功。

**共同诉求**：MCP 必须具备一致的认证、超时、断线恢复、进程回收、工具裁剪、来源追踪和失败提示能力。

### 3.2 子代理进入生产化阶段，但“状态可信”仍是短板

- **Gemini CLI**：子代理达到 `MAX_TURNS` 仍报告 `GOAL` 成功；通用子代理可能永久挂起；浏览器子代理在 Wayland 下失败。
- **OpenCode**：希望限制并行子代理数量，并在上下文压缩时准确记录仍在运行的子代理。
- **Codex**：提出 Agent 可调用的后台事件 `monitor` 工具，以支持日志、文件、构建和 CI 驱动的事件型 Agent。
- **Copilot CLI**：要求将子代理消耗纳入根调用的 AI credit 统计。
- **Pi**：推进 Durable 扩展运行时、恢复任务调度、并发准入和单任务释放。

**共同诉求**：用户需要知道子代理是否真正完成、用了多少资源、是否仍运行，以及发生失败后如何恢复，而不仅是获得一个“最终答案”。

### 3.3 会话生命周期与远程控制成为长期任务基础设施

- **Claude Code**：网络短暂中断后错误归档活跃会话；Remote Control 权限弹窗与 TTS 需求升温。
- **Codex**：iOS 任务列表为空但历史会话可搜索；CLI 与 Desktop 会话所有权冲突；Windows 重启后连接丢失。
- **Copilot CLI**：归档会话不可恢复，希望增加暂停、恢复、配置继承及 Worktree 会话发现。
- **OpenCode**：修复会话删除后遗留 V1 数据，并新增实验性会话上下文用量接口。
- **Pi**：Durable 扩展、任务恢复调度和长会话性能成为重点。

**共同诉求**：会话必须具备可恢复、可迁移、可归档、可观测、可跨端发现的能力，而不是一次性聊天记录。

### 3.4 权限和配置必须在所有入口保持一致

- **Claude Code**：VS Code 中 `bypassPermissions` 不生效；Hooks 被要求暴露实际解析后的 manifest 以供审计。
- **OpenCode**：MCP、插件和自定义工具可绕过内置“读后写”保护。
- **Copilot CLI**：ACP 模式未将 `--add-dir` 纳入可信路径；组织级 allow-all 必须同时强制沙箱。
- **Gemini CLI**：Browser Agent 忽略 `settings.json` 中的覆盖配置。
- **Pi**：管理员托管设置和 MDM 策略开始进入核心设计。

**共同诉求**：配置即契约。CLI、IDE、Desktop、插件、MCP 和 ACP 的权限及配置语义必须统一，并应提供可审计的实际生效结果。

### 3.5 上下文与 Token 成本治理

- **Codex**：默认省略技能描述、精简 Web Search 指令，释放上下文预算。
- **Gemini CLI**：提出 AST 感知读取、搜索和代码库映射，以减少轮次和 Token 噪声。
- **Copilot CLI**：大型工具目录触发自动压缩反复抖动。
- **OpenCode**：增加会话上下文使用量接口，修复压缩检查点遗漏运行中子代理。
- **Pi**：修复长会话每轮随历史增长的开销，并排查 `cacheWarming: "idle"` 静默失效。
- **Claude Code**：插件 API 缺少模型级周额度数据。

**共同诉求**：上下文预算需要成为一等资源指标，不能只依赖粗略的 Token 计数，而应覆盖工具描述、技能、压缩、子代理和缓存预热。

### 3.6 跨平台一致性成为基础门槛

| 平台问题 | 涉及工具 |
|---|---|
| Windows 进程、路径、沙箱、终端兼容 | Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Pi、jcode |
| WSL2 剪贴板与 Wayland 浏览器 | Gemini CLI |
| macOS 登录、锁、桌面布局 | Claude Code、Copilot CLI、Pi |
| RISC-V 等非主流架构 | jcode |

**共同诉求**：Windows 已成为最大兼容缺口；macOS 次之。Linux 社区则更关注 Wayland、WSL2、ARM/RISC-V 等细分环境。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术与生态路线 |
|---|---|---|---|
| **Claude Code** | Remote Control、Desktop 多面板、插件 UI、Hooks、安全治理 | 重视终端、桌面协同、插件扩展和 Anthropic 生态的开发者 | Anthropic API + Claude Code 插件/桌面工作流；强交互与扩展性 |
| **OpenAI Codex** | 云端线程、多模型、Web Search、目标管理、事件驱动、app-server | OpenAI 生态、自动化编排及企业自定义 Provider 用户 | Rust 核心、多 Provider/Responses API、云端线程与服务端状态管理 |
| **Gemini CLI** | 子代理、代码库理解、Docker 沙箱、Skills | 希望深度整合 Google 模型、代码库调查和多代理的开发者 | Gemini 模型 + 自定义 Agent/Skill + AST 工具链 |
| **GitHub Copilot CLI** | GitHub 组织治理、MCP、企业认证、Browser Use、OpenTelemetry | GitHub Enterprise/Codespaces 用户及受管企业环境 | GitHub 平台集成 + 组织策略 + 沙箱 + 可观测性 |
| **OpenCode** | 本地/桌面、多 Provider、MCP、插件、多代理 | 本地模型用户、桌面用户及偏好开放扩展的开发者 | Provider 无关层 + MCP/插件 + ACP/Responses 兼容 |
| **Pi** | 可嵌入 Agent SDK、扩展运行时、Durable、MCP、自定义 Provider | 构建 Agent 产品、自动化平台及 SDK 集成开发者 | TypeScript SDK、事件/扩展接口、Provider 注入与生命周期治理 |
| **jcode** | TUI、远程会话、Provider Profile、API Key 池、Memory Sidecar | 偏终端体验、共享服务器和远程会话的开发者 | Rust/终端优先，Profile 与会话级凭据隔离 |
| **Kimi Code CLI** | 当日无足够公开活动 | 暂无基于当日数据判断 | 应继续观察其发布节奏、Provider 兼容和工具链投入 |

### 定位判断

1. **Claude Code 是“桌面与远程协同型”**：Remote Control、Desktop 和插件安装体验形成组合优势，但跨终端配置一致性仍需加强。
2. **Codex 是“云端 Agent 基础设施型”**：围绕 thread、turn、app-server、网关和搜索后端构建完整运行时，版本成熟度仍受 Alpha 高频发布影响。
3. **Gemini CLI 是“代码库智能与子代理型”**：AST 工具和子代理方向具有差异化，但当前可靠性明显落后于功能扩张速度。
4. **Copilot CLI 是“企业治理型”**：强项在 GitHub 组织、策略、遥测和受管终端；短板集中在 MCP 认证、上下文压缩与 Windows。
5. **OpenCode 是“开放本地型”**：多 Provider、桌面端、插件和 ACP 兼容覆盖广，但安全一致性、跨平台细节和 V2 迁移是主要风险。
6. **Pi 与 jcode 更偏 SDK/工具基础设施**：Pi 强调可嵌入和扩展生命周期，jcode 强调 TUI、远程会话与凭据治理。

---

## 5. 社区热度与成熟度

### 社区热度

**第一梯队：高密度、高关注**

- **Codex**：10 个热点 Issue、10 个重要 PR、9 个 Alpha 发布；容量错误、iOS 会话、Windows 沙箱等均有明确复现。
- **Gemini CLI**：10 个热点 Issue、10 个重要 PR、1 个 Nightly；讨论几乎全部围绕子代理可靠性，工程迭代密集。
- **OpenCode**：10 个热点 Issue、10 个重要 PR、1 个稳定版本；权限、桌面兼容和 Provider 接入同时推进。
- **Pi**：10 个热点 Issue、9 个重要 PR；Windows、Durable、MCP 与长会话性能形成系统性问题。

**第二梯队：高关注、发布稳定**

- **Claude Code**：Passkey Issue 达 **253 赞、58 评论**；TTS 达 **83 赞、45 评论**；但当日无 PR 更新，Release Notes 简略。
- **Copilot CLI**：功能稳定发布，热点集中在企业环境，但缺少大量代码级动态。

**小而精或低活动**

- **jcode**：体量小、PR 聚焦，但 Windows Kitty 键盘回归仍直接影响核心交互。
- **Kimi Code CLI**：当日没有公开活动，暂不能评价短期趋势。

### 成熟度判断

| 成熟度层级 | 工具 | 判断 |
|---|---|---|
| **相对成熟、持续修补** | Claude Code、Copilot CLI | 版本节奏稳定、企业和桌面场景丰富，但配置与跨端一致性仍有明显债务 |
| **快速迭代、尚未完全收敛** | Codex、Gemini CLI、OpenCode | 功能扩张快，Release/Alpha 和 PR 密度高，核心架构仍在变化 |
| **基础设施化建设中** | Pi | 扩展、Durable、MCP 和 Provider 能力快速铺开，生命周期语义仍在形成 |
| **小规模精修** | jcode | 团队规模较小，聚焦 TUI、远程和凭据管理 |
| **当日数据不足** | Kimi Code CLI | 需结合更长周期判断 |

> 热度不等于成熟度。Codex、Gemini CLI 和 OpenCode 的 Issue 数量高，一部分来自快速发布与功能扩张；Claude Code、Copilot CLI 的用户场景更成熟，因此少量回归问题也可能造成更广泛影响。

---

## 6. 值得关注的趋势信号

### 信号一：Agent CLI 的竞争单位已从“模型”变为“运行时”

模型调用只是基础层。真正的竞争维度已扩展为：

- MCP 与插件生命周期；
- 子代理调度；
- Hooks 和权限策略；
- 会话持久化与恢复；
- 远程控制；
- 跨端同步；
- 观测、审计和计费。

**决策价值**：选型时不应只比较模型质量和单次编码能力，还要评估运行时是否适合 CI、无人值守任务、远程执行和企业治理。

### 信号二：多 Agent 已进入“可控性”阶段

需求重点已从“能否创建多个 Agent”转向：

- 并发上限；
- 子代理计量；
- 运行中状态；
- 压缩时状态保留；
- 失败传播；
- 权限继承；
- 任务恢复。

**决策价值**：在生产环境启用多代理前，应优先验证失败路径和资源上限，而不是只验证成功演示。

### 信号三：MCP 已成为生态集成主通道，也成为权限边界盲区

MCP 带来工具扩展速度，同时引入 OAuth、工具裁剪、配置继承、进程回收和协议升级问题。OpenCode 的“扩展工具绕过读后写保护”尤其值得警惕。

**决策价值**：企业部署应把 MCP Server 当作不可信代码处理，实施 allowlist、签名/SHA 追踪、沙箱隔离、版本固定和审计日志。

### 信号四：上下文压缩正在成为长会话的核心可靠性机制

多个项目同时处理压缩抖动、遗漏子代理、技能描述膨胀、工具定义过大和缓存预热失效。压缩不只是节省 Token 的功能，而是会话状态机的一部分。

**决策价值**：应将压缩前后状态完整性纳入标准测试，包括模型、MCP 配置、工具权限、运行中子代理、checkpoint 和客户端 Turn ID。

### 信号五：跨平台问题会直接转化为企业采用阻力

Windows ConstrainedLanguage、Windows MCP readiness、WSL2 剪贴板、Wayland 浏览器、Windows 子进程残留等问题，均不是边缘体验。

**决策价值**：企业部署前应建立真实的 Windows/WSL/macOS/Linux 测试矩阵，而不是只在开发者的 macOS/Linux 环境验证。

### 信号六：可观测性从“日志更详细”升级为“状态可证明”

社区越来越关注：

- 实际生效的 Hook manifest；
- MCP 来源、路径和哈希；
- Turn ID；
- 上下文使用量；
- 子代理状态；
- OAuth 和认证来源；
- 任务恢复链路。

**决策价值**：未来的 Agent CLI 选型标准将包括：能否证明“谁在什么权限下、基于哪个配置、调用了什么工具、消耗了多少上下文”。

### 信号七：远程控制正在成为独立产品形态

Claude Code、Codex 和 Copilot CLI 都在推进移动端或远程入口，但会话所有权、断线恢复、权限提示和任务发现仍是主要障碍。

**决策价值**：远程 Agent 落地不能只验证“能打开会话”，还必须验证断网、并发登录、权限审批、后台任务及主机重启后的恢复。

---

## 结论

当前 AI CLI 生态的主线不是继续叠加模型或工具，而是把已有能力提升为**可靠、可治理、可持续运行的 Agent 平台**。

- **短期最值得跟踪**：Codex、Gemini CLI、OpenCode 的高频迭代及核心稳定性。
- **企业落地最值得跟踪**：Copilot CLI 的 MCP 治理、Claude Code 的权限一致性与桌面回归。
- **平台/SDK 建设最值得跟踪**：Pi 的 Durable 扩展运行时与 Provider 注入能力。
- **使用前必须验证**：Windows/WSL 兼容、子代理失败语义、MCP 权限边界、会话恢复和上下文压缩完整性。

总体而言，生态已经进入“**功能竞赛转向可靠性竞赛**”阶段；谁能最早让用户准确知道 Agent 做了什么、为何失败、如何恢复，谁就更有可能赢得长期工程工作流。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据范围：截至 2026-12-05**

> **数据口径说明：**题目称热门 PR“按评论数排序”，但所给 PR 的 `评论: undefined`，且 👍 均为 0，无法直接进行有效评论数排行。以下主要依据 PR 的社区议题热度、Issue 关联度、跨 Issue 重复出现频率及更新活跃度排序。状态均按提供数据记录为 **Open**；因未提供完整 PR 状态字段，不能确认是否存在后续合并。

---

## 1. 热门 Skills 排行

### 1. `mcp-builder`：适配 MCP 2.x，并支持自定义请求头

- **功能**：帮助 Claude Code 创建、配置和调试 MCP Server。
- **社区热点**：
  - MCP Python SDK 升级后，`streamablehttp_client` 更名为 `streamable_http_client`，导致现有 Skill 不兼容。
  - 自定义 HTTP Header 的配置方式发生变化，需要通过 `create_mcp_http_client` / `http_client` 传递。
  - 这是典型的“底层 SDK 版本漂移”问题，直接影响 MCP 集成能否运行。
- **当前状态**：**Open**
- **PR**：[anthropics/skills#1742](https://github.com/anthropics/skills/pull/1742)

### 2. `skill-creator`：修复触发评测失真、并行隔离与 Windows 兼容性

- **功能**：用于创建、评估和优化新的 Skill。
- **社区热点**：
  - 触发测试出现“近似 0% 触发率”，而实际请求显然应该命中 Skill。
  - 多 worker 会相互干扰、错误匹配 UUID，造成系统性假阴性。
  - Windows 下对 subprocess pipe 使用 `select()` 可能失败。
  - 工具运行失败会被误判为“非触发”，导致负例错误通过。
- **当前状态**：**Open**
- **PR**：[anthropics/skills#1298](https://github.com/anthropics/skills/pull/1298)
- **关联 Issue**：
  - [#556：claude -p 从不触发 Skills](https://github.com/anthropics/skills/issues/556)
  - [#1352：并行 worker 导致错误触发率](https://github.com/anthropics/skills/issues/1352)

### 3. `webapp-testing`：消除命令注入风险并提高元素发现准确性

- **功能**：启动 Web 应用、执行浏览器交互测试并检查页面元素。
- **社区热点**：
  - `with_server.py` 使用 `shell=True` 执行用户或 Agent 提供的命令，存在命令注入风险。
  - `textarea` 和 `select` 被错误识别为普通 `text` 元素，影响测试定位。
  - 社区关注点从“能不能测试”转向“测试是否安全、结果是否可信”。
- **当前状态**：**Open**
- **PR**：
  - [#1980：避免在 with_server.py 中使用 shell=True](https://github.com/anthropics/skills/pull/1980)
  - [#1976：正确报告 textarea 和 select](https://github.com/anthropics/skills/pull/1976)

### 4. `docx`：加强文档修订验收、避免无效 XML

- **功能**：创建、编辑、合并和验证 Word 文档。
- **社区热点**：
  - LibreOffice 超时后仍可能报告成功，需要超时错误处理。
  - 验收时应检查输出文件是否仍含 `w:ins`、`w:del` 等修订标记。
  - `merge_runs.py` 合并文本 run 时可能丢失 namespace 声明并生成无效 XML。
  - DOCX Skill 的竞争焦点已从基础生成能力转向可靠性和可验证交付。
- **当前状态**：**Open**
- **PR**：
  - [#1792：超时报错并验证修订状态](https://github.com/anthropics/skills/pull/1792)
  - [#1734：检测孤立 DOCX 注释](https://github.com/anthropics/skills/pull/1734)
- **关联 Issue**：[#2018：merge_runs.py 生成无效 XML](https://github.com/anthropics/skills/issues/2018)

### 5. `xlsx`：增强外部链接和公式风险检查

- **功能**：处理 Excel 文件、公式、定义名称和外部工作簿链接。
- **社区热点**：
  - 原实现只检查 workbook 级 `defined_names`。
  - 未覆盖 worksheet scope、外部链接别名和间接引用，导致 `external_links_at_risk` 假阴性。
  - 社区需求集中在复杂工作簿的真实风险识别，而不是只支持基础读写。
- **当前状态**：**Open**
- **PR**：[anthropics/skills#2019](https://github.com/anthropics/skills/pull/2019)
- **关联 Issue**：[#2013](https://github.com/anthropics/skills/issues/2013)

### 6. `notion-spec-to-implementation` + `quantitative-resume-auditor`：垂直工作流扩展

- **功能**：
  - 将产品或技术规格拆解为可执行的 Notion 任务、验收标准和进度跟踪。
  - 对量化简历进行自动审计。
- **社区热点**：
  - 代表社区从通用“生成文档”转向“连接业务系统并形成端到端交付闭环”。
  - 这类 Skill 同时涉及外部 API、任务拆解和结构化验证，落地门槛高于单工具型 Skill。
- **当前状态**：**Open**
- **PR**：[anthropics/skills#1245](https://github.com/anthropics/skills/pull/1245)

### 7. `proofcore-contract-auditor`：智能合约静态审计与存证

- **功能**：分析 Solidity 和 Rust 智能合约，并将审计证明锚定到 TON 区块链。
- **社区热点**：
  - 兼具代码审计、区块链存证和 Web3 专业性。
  - 具备较强垂直行业标签，但依赖外部服务、链上写入和特定生态。
- **当前状态**：**Open**
- **PR**：[anthropics/skills#1771](https://github.com/anthropics/skills/pull/1771)

### 8. `md2video-audio`：将 Markdown 转换为带配音的视频

- **功能**：通过 Marp 等工具把 Markdown 转成演示视频和类人语音旁白。
- **社区热点**：
  - 关注低成本、自动化的内容生产流水线。
  - 价值点明确，但输出质量高度依赖排版、字体、TTS 和渲染环境。
- **当前状态**：**Open**
- **PR**：[anthropics/skills#1703](https://github.com/anthropics/skills/pull/1703)

---

## 2. 社区需求趋势

### 2.1 Agent 记忆与上下文压缩

- 用户希望把长期运行 Agent 的上下文、笔记和状态转换为紧凑、结构化、可检索的表示。
- 社区不仅需要“记忆”，还需要控制上下文成本并避免信息逐步膨胀。
- 代表需求：
  - [`compact-memory` 提案](https://github.com/anthropics/skills/issues/1329)
  - [`claude-api` 单次注入约 156k tokens 的上下文压力](https://github.com/anthropics/skills/issues/1487)

### 2.2 推理质量门禁与交付验证

- 社区期待把校准、对抗式审查和最终验证组成完整流水线。
- 重点不是增加更多生成步骤，而是让 Agent 在交付前识别逻辑错误、遗漏和“看似完成”的伪成功。
- 相关提案：
  - [`Reasoning Quality Gate Pipeline`](https://github.com/anthropics/skills/issues/1385)
  - [`agent-governance` Skill 提案](https://github.com/anthropics/skills/issues/412)
  - [`skill-creator` 应改为可执行的最佳实践](https://github.com/anthropics/skills/issues/202)

### 2.3 企业级组织共享与统一治理

- 社区希望支持组织级 Skill 库、直接共享链接和集中分发，减少手动上传 `.skill` 文件。
- 这表明 Skills 正从个人插件走向团队级基础设施。
- 相关需求：
  - [在 Claude.ai 中启用组织级 Skill 共享](https://github.com/anthropics/skills/issues/228)
  - [社区 Skill 使用 Anthropic 命名空间造成信任边界问题](https://github.com/anthropics/skills/issues/492)

### 2.4 自动化测试与可信评测

- `run_eval.py` 的 0% 触发率、并行 worker 假阴性和运行时误判，暴露了 Skill 评测基础设施的不成熟。
- 社区需要可重复、跨平台、能区分“未触发”和“执行失败”的测试体系。
- 相关 Issue：
  - [触发率为 0](https://github.com/anthropics/skills/issues/556)
  - [并行 worker 错误匹配](https://github.com/anthropics/skills/issues/1352)

### 2.5 文档质量控制与专业排版

- 社区希望自动处理孤行、寡行、编号错位等 AI 生成文档常见问题。
- 这类需求强调“最后 1% 的交付质量”，而不只是内容生成。
- 相关 PR：
  - [`document-typography`](https://github.com/anthropics/skills/pull/514)
  - [`theme-factory` 的触发描述应包含使用时机](https://github.com/anthropics/skills/issues/2064)

### 2.6 垂直行业 Skill 与专业工作流

- 新需求正在向智能合约审计、量化简历审计、SCNet HPC、科研计算等垂直领域扩展。
- 社区期待 Skill 不只是“调用一个工具”，而是能封装行业知识、诊断规则、证据要求和验收流程。
- 相关 PR：
  - [`proofcore-contract-auditor`](https://github.com/anthropics/skills/pull/1771)
  - [`scnet-hpc`](https://github.com/anthropics/skills/pull/1615)
  - [`Pyxel` 复古游戏开发](https://github.com/anthropics/skills/pull/525)

---

## 3. 高潜力待合并 Skills

> 由于所有 PR 的评论数均缺失，以下按“问题明确度、Issue 关联度、跨用户影响及近期维护活跃度”判断潜力。

| 优先级 | Skill / PR | 潜力判断 | 状态 |
|---|---|---|---|
| 高 | [`skill-creator` 触发评测修复 #1298](https://github.com/anthropics/skills/pull/1298) | 同时解决 0% 触发率、并行污染、Windows 兼容和失败误判，直接影响所有 Skill 的开发与质量保障 | Open |
| 高 | [`mcp-builder` MCP 2.x 兼容 #1742](https://github.com/anthropics/skills/pull/1742) | 属于版本升级造成的明确阻塞问题，修复范围集中、用户影响直接 | Open |
| 高 | [`webapp-testing` 移除 shell=True #1980](https://github.com/anthropics/skills/pull/1980) | 涉及 CWE-78 命令注入，安全动机充分，验收标准清晰 | Open |
| 高 | [`docx` 修订验收修复 #1792](https://github.com/anthropics/skills/pull/1792) | 把“执行成功”升级为“产物经验证无修订”，直接改善交付可信度 | Open |
| 中高 | [`xlsx` 外部链接风险检测 #2019](https://github.com/anthropics/skills/pull/2019) | 修复复杂工作簿中的系统性假阴性，对企业财务和数据分析场景有实际价值 | Open |
| 中高 | [`skill-creator` 支持直接打包 #1681](https://github.com/anthropics/skills/pull/1681) | 修复独立脚本执行失败及文档路径过期，降低使用和贡献门槛 | Open |
| 中高 | [`skill-creator` 正确解析 YAML frontmatter #1997](https://github.com/anthropics/skills/pull/1997) | 手工解析 YAML 导致元数据失真，可能影响触发评估和描述优化结果 | Open |
| 中高 | [`notion-spec-to-implementation` / `quantitative-resume-auditor` #1245](https://github.com/anthropics/skills/pull/1245) | 展现垂直业务自动化的强需求，但需进一步确认外部依赖、维护责任和通用性 | Open |
| 中 | [`md2video-audio` #1703](https://github.com/anthropics/skills/pull/1703) | 需求直观、传播性强，适合内容生产场景；落地取决于渲染和 TTS 的可复现性 | Open |

---

## 4. Skills 生态洞察

**当前社区最集中的诉求，是让 Skills 从“能调用的提示词模板”升级为“可发现、可验证、可治理且能安全接入真实业务系统的生产级 Agent 工作流”。**

重点包括：

1. 修复触发评测和 Skill 创建工具链；
2. 保持 MCP、SDK 和运行环境兼容；
3. 对输出结果进行可验证的验收；
4. 建立组织共享、命名空间和权限信任边界；
5. 通过垂直 Skill 将 Agent 接入实际业务闭环。

---

# Claude Code 社区动态日报

**日期：2026-12-05**  
**数据范围：过去 24 小时更新的 GitHub Issues 与 Releases**

## 今日速览

今日发布 **Claude Code v2.1.337**，主要增强终端端插件安装流程，并为插件面板补充滚动、运行状态和 Markdown 文件路径等交互能力。社区讨论集中在 **Remote Control、桌面端权限与回归问题、Windows/MCP 兼容性，以及无障碍和插件扩展能力**；过去 24 小时没有 Pull Request 更新。

---

## 版本发布

### v2.1.337

本次版本更新聚焦于插件和终端交互：

- 插件面板支持 `overflowY="scroll"`，可以滚动查看超出面板高度的内容。
- `ui.key` 支持未绑定的快捷键组合。
- 正在运行的 `Progress` 组件现在会显示加载指示器。
- 插件 Markdown 内容中的文件路径变为可点击链接。
- 终端新增 `/plugin install <git address>`：
  - 支持 `git@` SSH 地址；
  - 支持 `https://` Git 地址；
  - 支持 `owner/repo` 简写格式。

**影响评估：**  
该版本继续扩展插件系统的 UI 能力，并降低从 Git 仓库安装插件的门槛。对插件开发者和需要自定义交互界面的用户较有价值，但 Release notes 较为简略，官方页面未提供完整变更清单。

**链接：**  
https://github.com/anthropics/claude-code/releases/tag/v2.1.337

---

## 社区热点 Issues

### 1. 为 Claude 账号增加 Passkey/WebAuthn 登录

社区呼吁在所有 Claude 使用入口支持 Passkey，包括 Claude Code、Desktop 和 Web，以改善登录安全并减少对传统 OAuth 流程的依赖。

该需求获得了本次数据中最高的社区参与度，共 **58 条评论、253 个赞**，是当天最受关注的功能提案之一。

**链接：**  
https://github.com/anthropics/claude-code/issues/84862

---

### 2. Remote Control 增加 TTS 朗读与语音模式

该提案希望远程控制会话支持语音输入和响应朗读，尤其面向视障用户、注意力障碍用户及免提工作流。

Issue 有 **45 条评论、83 个赞**，评论量仅次于 Passkey 提案，说明无障碍与多模态交互正在成为社区高频需求。

**链接：**  
https://github.com/anthropics/claude-code/issues/42700

---

### 3. macOS 截图工具复制的剪贴板图片无法被解析

用户反馈，Claude Code 通过 macOS 截图工具将图片复制到剪贴板后，图片读取经常失败，影响截图分析、视觉调试和 UI 协作。

问题自 2025 年持续存在，已有 **18 条评论和 6 个赞**，属于影响时间较长的 macOS/TUI 稳定性问题。

**链接：**  
https://github.com/anthropics/claude-code/issues/2102

---

### 4. Windows 下本地 MCP 服务器 60 秒未就绪，但远程连接成功

Windows 11 Enterprise 环境中的 Cowork Desktop 会出现本地 MCP 启动超时，错误为：

> Not ready after 60 seconds

而远程 MCP 连接可能正常，反映出本地与远程连接在进程池、生命周期或 readiness 检测方面可能存在差异。该问题会直接阻断工具调用，Issue 已有 **15 条评论**。

**链接：**  
https://github.com/anthropics/claude-code/issues/92758

---

### 5. VS Code 扩展中的 `bypassPermissions` 不生效

即使在 `~/.claude/settings.json` 或 `settings.local.json` 中启用 `bypassPermissions`，VS Code 扩展仍会对每条命令弹出权限确认。

该问题横跨 CLI 与 IDE 的配置一致性，影响自动化和无人值守开发，已有 **11 条评论、21 个赞**。

**链接：**  
https://github.com/anthropics/claude-code/issues/20536

---

### 6. Desktop 18.19841.1 回归：Side Session 无法写入 `.claude/` 目录

桌面端更新后，Code 标签页中的 side session 无法创建或修改项目 `.claude/` 下的文件。错误来自 `PreToolUse:Write` hook，指向 `.claude/seats/.occupancy/*.json`。

该问题直接破坏 session 元数据、seat 状态及项目级 Claude 配置的维护，属于明确标记的回归问题，已有 **6 条评论、4 个赞**。

**链接：**  
https://github.com/anthropics/claude-code/issues/113588

---

### 7. Desktop 打开 Split Pane 后 Activity 面板无法保持固定

此前用户可以在开启分屏时将 Activity/Session Rail 固定在对话记录旁，新版本中这一行为发生回退。

该问题已积累 **6 条评论和 15 个赞**，表明桌面端多面板布局和会话导航体验仍有较大用户群依赖。

**链接：**  
https://github.com/anthropics/claude-code/issues/111239

---

### 8. Remote Control 在短暂网络故障后错误归档活跃会话

网络连接短暂放弃后，Remote Control 会归档仍处于活动状态的会话，且绕过了 shutdown 时保留会话的正常路径。

该问题可能造成远程任务丢失或上下文中断。Issue 有 **5 条评论**，并补充了相关 issue 未覆盖的故障机制，因此对排查数据保留问题较有价值。

**链接：**  
https://github.com/anthropics/claude-code/issues/92194

---

### 9. `AskUserQuestion` 隐藏同一轮中助手已输出的文本

当助手先输出多行 Markdown，再调用 `AskUserQuestion`，TUI 只显示问题弹窗，用户看不到此前的说明或差异内容。

这会造成上下文丢失和用户误判，已有 **5 条评论、2 个赞**。该问题对 diff、配置解释和交互式确认流程尤其不利。

**链接：**  
https://github.com/anthropics/claude-code/issues/108098

---

### 10. 插件 API 的 `session.usage().rateLimits` 缺少模型级周额度

`/usage` 会显示各模型的每周使用窗口，但插件 API 当前仅返回 `five_hour`、`seven_day` 和网关 `spend_limit`，插件无法获得与 CLI 一致的模型级周额度数据。

这会影响第三方插件的用量展示、额度预警和自动化控制，已有 **4 条评论、5 个赞**。

**链接：**  
https://github.com/anthropics/claude-code/issues/101847

---

## 重要 PR 进展

过去 24 小时内，仓库 **没有新增或更新的 Pull Request**，因此暂无重要 PR 可供跟踪。

**PR 列表：**  
https://github.com/anthropics/claude-code/pulls

---

## 功能需求趋势

### 1. 身份验证与账户安全

Passkey/WebAuthn 是讨论度最高的新功能方向，同时 Windows OAuth 缺少 `user:profile` scope 的问题也受到关注。社区正在推动更安全、统一且跨终端一致的登录体验。

相关 Issues：

- https://github.com/anthropics/claude-code/issues/84862
- https://github.com/anthropics/claude-code/issues/93967

### 2. Remote Control 成为功能完善重点

远程控制相关问题覆盖权限弹窗、会话归档、网络恢复、语音模式及后台任务启动，说明 Remote Control 已从辅助功能逐渐演变为独立工作模式，但仍存在生命周期和交互缺口。

相关 Issues：

- https://github.com/anthropics/claude-code/issues/42700
- https://github.com/anthropics/claude-code/issues/92194
- https://github.com/anthropics/claude-code/issues/90606
- https://github.com/anthropics/claude-code/issues/109778

### 3. 插件与扩展生态继续扩展

v2.1.337 集中增强插件 UI 和安装体验；社区则继续提出额度 API、项目外文件预览、Remote Control 下 `ui.render`、SessionStart 上下文缓存断点等需求。

相关 Issues：

- https://github.com/anthropics/claude-code/issues/101847
- https://github.com/anthropics/claude-code/issues/80807
- https://github.com/anthropics/claude-code/issues/114154
- https://github.com/anthropics/claude-code/issues/114146

### 4. 桌面端多面板与无障碍能力

桌面端关注点集中于 Activity 面板固定、项目外文件预览、浏览器入口恢复，以及 TTS/语音模式。总体方向是改善信息密度、长时导航和可访问性。

相关 Issues：

- https://github.com/anthropics/claude-code/issues/111239
- https://github.com/anthropics/claude-code/issues/80807
- https://github.com/anthropics/claude-code/issues/114117
- https://github.com/anthropics/claude-code/issues/42700

### 5. IDE 与跨平台一致性

VS Code 的 `bypassPermissions` 配置失效、Windows MCP readiness 异常、Vivaldi/Chrome 扩展兼容问题表明，CLI、IDE、Desktop 和浏览器扩展之间仍存在明显的配置与运行时行为差异。

相关 Issues：

- https://github.com/anthropics/claude-code/issues/20536
- https://github.com/anthropics/claude-code/issues/92758
- https://github.com/anthropics/claude-code/issues/113660

### 6. Hooks 与安全治理体系

社区开始提出更结构化的 hook 治理方案，包括由宿主签名并暴露实际解析后的 `PreToolUse` hook manifest，以提升权限审计和供应链安全透明度。

相关 Issues：

- https://github.com/anthropics/claude-code/issues/113230
- https://github.com/anthropics/claude-code/issues/113588

---

## 开发者关注点

- **权限机制必须跨终端保持一致。** `bypassPermissions` 在 VS Code 中无效，会直接破坏自动化工作流；Remote Control 中权限弹窗仅显示在主机终端，也会让远程会话无法继续。
- **远程任务需要可靠的状态与故障恢复。** 社区希望网络短暂中断后保留活跃会话，并为无人值守的 `start_session` 提供可预授权机制。
- **桌面端回归影响明显。** Activity 面板固定能力丢失，以及 side session 无法写入 `.claude/`，都说明桌面端每次更新都需要更充分的回归测试和 Release Notes。
- **MCP 本地启动可靠性仍不足。** Windows 环境中的 readiness 超时可能与连接复用、进程池或初始化状态管理有关，是影响工具调用的关键问题。
- **插件 API 与原生 CLI 能力存在缺口。** 额度数据不完整、Remote Control 下 `ui.render` 不显示，说明插件 API 尚未完全覆盖桌面端和远程场景。
- **无障碍是高频且高价值需求。** TTS、语音模式和语音辅助流程的讨论热度很高，反映出 Claude Code 正在从开发者终端向更广泛的无障碍工作流拓展。
- **安全与凭据治理受到重视。** 用户关注对话过程中凭据泄露风险，也开始要求 hooks 的宿主证明和可审计 manifest，说明企业用户对执行链路透明度的要求正在提高。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-12-05**  
**数据范围：github.com/openai/codex 过去 24 小时更新**

## 1. 今日速览

过去 24 小时内，Codex Rust 版本密集发布 `0.176.0-alpha` 预发布版本，显示核心工具链正处于快速迭代阶段。社区讨论主要围绕“**Selected model is at capacity**”、Windows/macOS 沙箱兼容性及跨端会话同步展开；与此同时，Goals、Web Search 后端选择、Hook 返回信息和 TUI 状态展示等 PR 集中合入。

---

## 2. 版本发布

过去 24 小时共出现 **9 个 Rust 预发布版本**：

- `rust-v0.176.0-alpha.16`
- `rust-v0.176.0-alpha.15`
- `rust-v0.176.0-alpha.14`
- `rust-v0.176.0-alpha.9`
- `rust-v0.176.0-alpha.8`
- `rust-v0.176.0-alpha.7`
- `rust-v0.176.0-alpha.6`
- `rust-v0.176.0-alpha.5`
- `rust-v0.176.0-alpha.4`

> Release Notes 仅提供版本标题，未披露具体变更内容。其中 `alpha.4` 至 `alpha.9` 存在跳号，不能据此确认中间版本是否发布。

---

## 3. 社区热点 Issues

### 1. iOS 显示“No tasks yet”，但历史会话仍可通过搜索访问

[#60778](https://github.com/openai/codex/issues/60778)

iOS Codex 明明显示已连接 Mac 主机，任务列表却为空；历史会话只能通过搜索找到。Issue 获得 **42 条评论、22 个赞**，是今日社区关注度最高的问题，直接影响跨端任务发现、Remote Control 的可用性与用户对数据是否丢失的判断。

### 2. 提议增加可由 Agent 调用的后台事件 `monitor` 工具

[#29922](https://github.com/openai/codex/issues/29922)

该功能建议让 Codex 在日志变化、文件更新、构建完成或 CI 事件发生时主动唤醒，而不依赖轮询。Issue 有 **26 条评论、12 个赞**，准确指出了当前 Codex“回合驱动、回合之间完全静默”的核心限制，是事件驱动自动化方向的重要需求。

### 3. HTTP 200 后流中断，并进入约 300 秒容量错误重试循环

[#64598](https://github.com/openai/codex/issues/64598)

Windows 桌面端请求先返回 HTTP 200，随后流被关闭并提示模型容量不足；客户端约 300 秒后才自动重试，报告者称六天成功率仅 46%。该问题获得 **21 条评论**，涉及容量判断、流式连接和退避策略，是当前影响 Codex 可用性的关键稳定性问题。

### 4. Windows 使用 zstd 压缩重复图片输入时返回 HTTP 400

[#60594](https://github.com/openai/codex/issues/60594)

相同图片输入在 Windows 下启用 zstd 请求压缩后持续返回 HTTP 400，而未压缩请求可成功。该问题有 **13 条评论**，与当天 `zstd-sys` 依赖升级 PR 同时出现，值得持续关注其是否涉及请求压缩兼容性或客户端编码回归。

### 5. macOS Remote Control 所有权冲突，iOS 无法打开 CLI 会话

[#39547](https://github.com/openai/codex/issues/39547)

桌面端或 CLI 已占用会话时，iOS Remote Control 请求返回 HTTP 409，导致移动端无法打开 CLI 对话。该问题获得 **10 条评论、8 个赞**，说明“单一会话所有权”和跨端并发访问仍是远程控制落地的关键障碍。

### 6. `send_message_to_thread` 缺少 `call_id`，不兼容严格 Responses API Provider

[#45914](https://github.com/openai/codex/issues/45914)

跨线程异步工具结果被持久化为 `function_call_output` 时缺少 `call_id`，严格遵循 Responses API 的第三方模型提供商会拒绝请求。该问题有 **10 条评论**，直接影响 Codex 与自定义模型、严格协议 Provider 及子 Agent 编排的互操作性。

### 7. macOS Sites 私有项目因 Git 主机 DNS 解析失败而无法同步

[#56576](https://github.com/openai/codex/issues/56576)

已有和新建的私有 Site 都因 `git.chatgpt-team.site` DNS 解析失败而无法同步，涉及 macOS 桌面执行环境。该问题获得 **9 条评论**，说明 Sites 功能对内部 DNS、证书及沙箱网络配置存在较强环境依赖。

### 8. Windows 既有会话间歇性无响应，重启后可能丢失本地连接

[#64186](https://github.com/openai/codex/issues/64186)

Windows 11 上现有 Codex 会话会间歇性停止响应，重启应用有时能够恢复，但首次启动可能报 `Connection for host ID local not found`。Issue 有 **9 条评论**，直接关系到会话持久化、app-server 连接恢复和桌面端可靠性。

### 9. 多个账号、多个模型持续出现“Selected model is at capacity”

[#56373](https://github.com/openai/codex/issues/56373)

用户报告在两个独立账号和全部模型上均遇到容量错误，Issue 将其标记为 Critical，并获得 **3 条评论**。结合今日多个类似报告可见，容量提示可能并非单纯由用户额度耗尽造成，还可能涉及账号级路由、模型供给或服务端熔断。

### 10. Windows 沙箱阻止 pytest-xdist 访问 Python 3.14 创建的临时目录

[#19791](https://github.com/openai/codex/issues/19791)

`pytest-xdist` 在 Python 3.14 下创建的 `0700` 临时目录被 Windows 沙箱拦截，导致测试无法运行。该问题获得 **6 条评论、12 个赞**，是 Windows 原生沙箱兼容性和真实工程工作流中的高频阻塞点。

---

## 4. 重要 PR 进展

### 1. 将目标管理工具统一到 `goals` 命名空间

[#65829](https://github.com/openai/codex/pull/65829)

把 `create_goal`、`get_goal`、`update_goal` 统一注册为 `goals.*`，并同步调整工具执行、内部控制及目标进度跟踪。该变化使目标管理接口更一致，也更适合在多 Agent 场景中区分通用工具与任务级目标。

### 2. app-server 支持按线程选择 Web Search 后端

[#65815](https://github.com/openai/codex/pull/65815)

在 `thread/start`、`thread/resume` 和 `thread/fork` 中加入实验性 `useSearchMcp` 参数：开启后使用 Search MCP，关闭后使用原生 Web Search，省略则沿用现有路由。该能力允许不同线程采用不同搜索后端，对企业代理、合规及搜索质量控制有实际价值。

### 3. 默认从模型侧技能目录中省略技能描述

[#65812](https://github.com/openai/codex/pull/65812)

将 `omit_skill_descriptions` 设为稳定配置并默认启用，目录仍保留技能名称及文件路径或 executor locator，但减少描述文本占用。可为技能与描述释放更多上下文预算，显著降低大型技能目录带来的 Token 开销。

### 4. TUI 状态栏展示已暂存的 Cloud 模型选择

[#65816](https://github.com/openai/codex/pull/65816)

当用户暂存了下一回合使用的 Cloud 模型时，状态栏不再继续显示旧模型；新的模型与 reasoning effort 会同步出现在状态栏、终端标题及状态栏 JSON 中。这修复了模型切换状态反馈不及时的问题，尤其适合频繁调试多模型的开发者。

### 5. `UserPromptSubmit` Hook 支持在允许提示通过时返回消息

[#65814](https://github.com/openai/codex/pull/65814)

此前 Hook 在阻止提示时可以报告原因，但允许继续执行时缺少等价消息通道。此次补齐“允许通过并附带提示”的返回能力，使 Hook 可用于审计、通知和策略说明，而不只是拦截请求。

### 6. 在生命周期事件及历史中保留客户端 Turn ID

[#65807](https://github.com/openai/codex/pull/65807)

Turn 开始、完成和中止事件现在携带可选 `client_turn_id`，避免请求发起后因恢复或序列化丢失关联标识。该改动提升了客户端请求与后台 Turn 的可追踪性，对幂等处理、恢复、日志关联和协议兼容性都很重要。

### 7. 将 TUI 历史记录编辑统一迁移至 `ThreadView`

[#65808](https://github.com/openai/codex/pull/65808)

`ThreadView` 统一负责插入回复、计划、启动警告及活动单元，并维护保留的 transcript 和原生历史队列。该重构减少 TUI 状态分散，便于处理流式输出、修正已 flush 回复和重新组织活动记录。

### 8. 支持托管网关与已批准推理提供商共存

[#65810](https://github.com/openai/codex/pull/65810)

托管网关不再强制将推理固定到网关自身；企业可以在继续使用网关执行策略下发的同时提供其他推理提供商。该调整扩大了企业部署的模型灵活性，使网关更适合作为策略与治理层，而不是单一流量入口。

### 9. 升级 `zstd-sys` 至 `2.2.0+zstd.1.6.0`

[#65803](https://github.com/openai/codex/pull/65803)

同步更新 Cargo 与 Bazel 锁文件中的 `zstd-sys` 版本。它可能改善压缩实现及构建稳定性，但考虑到当天存在 Windows zstd 压缩请求返回 HTTP 400 的反馈，发布后应重点进行 Windows 请求压缩回归测试。

### 10. 默认使用精简版独立 Web Search 指令

[#65811](https://github.com/openai/codex/pull/65811)

Web Search 描述改为根据当前步骤的模型 slug 选择，并为特定模型保留示例与使用提示，其他模型使用紧凑描述。该方向旨在降低工具描述 Token 消耗，同时保持模型适配能力，尤其覆盖带 provider 前缀的模型标识。

---

## 5. 功能需求趋势

1. **事件驱动与长期运行 Agent**  
   [#29922](https://github.com/openai/codex/issues/29922) 的 `monitor` 工具体现社区希望 Codex 能响应文件、日志、构建和 CI 事件，而不是只在用户回合间被动等待。

2. **跨端会话与 Remote Control**  
   iOS 任务列表、CLI/桌面会话所有权、伴侣设备控制等需求集中出现，说明“桌面作为执行主机、移动端作为交互入口”的产品形态正在快速形成。

3. **Web Search 与企业路由控制**  
   [#65815](https://github.com/openai/codex/pull/65815) 和 [#65810](https://github.com/openai/codex/pull/65810) 表明开发者不仅需要搜索能力，还需要按线程、模型和网关精细选择后端。

4. **多模型及 Provider 兼容性**  
   [#45914](https://github.com/openai/codex/issues/45914) 暴露严格 Responses API 的协议差异；与此同时，社区持续测试不同模型在容量、代理行为和上下文消耗上的表现。

5. **沙箱与原生工程工具链兼容**  
   pytest-xdist、FSEvents、Windows 长路径等需求说明，Codex 的沙箱隔离正从“基本可用”进入“必须兼容真实开发环境”的阶段。

6. **上下文与 Token 效率优化**  
   技能描述压缩、独立 Web Search 指令精简，以及大型继承上下文导致的额度消耗问题，表明上下文管理已成为高频诉求。

7. **可观测性与任务审计**  
   客户端 Turn ID、Guardian 消息板导出、用户报告附件等 PR，显示社区越来越重视请求关联、安全审查证据和故障恢复后的可追踪性。

---

## 6. 开发者关注点

- **容量错误影响实际可用性**：多个 Issue 报告额度充足仍出现“Selected model is at capacity”，并伴随 300–360 秒重试等待；社区需要更准确的错误分类、更好的重试退避和有效降级路径。
- **跨平台沙箱兼容仍是主要阻塞点**：Windows 临时目录、macOS FSEvents、DNS 访问、Computer Use helper 缺失等问题，覆盖测试、文件监听、私有仓库和桌面自动化等核心场景。
- **会话状态需要更可靠**：Windows 重启后连接丢失、iOS 列表为空、Desktop/CLI 所有权冲突，表明会话索引、连接恢复和所有权仲裁是下一阶段重点。
- **自定义模型与 Provider 的协议严谨性**：缺少 `call_id` 会直接破坏严格 Responses API 集成；开发者希望工具调用记录在跨线程、重试和恢复场景中始终可验证。
- **多 Agent 编排仍缺乏稳定语义**：子 Agent 丢失授权、任务范围和上下文，以及继承大上下文快速消耗额度的问题，反映出委派、权限继承和上下文隔离尚不成熟。
- **TUI 与远程终端体验需要细节完善**：模型状态展示、剪贴板转发和 transcript 状态管理持续收到反馈；这些虽非阻断性，但会直接影响长时间、高频 Codex 工作的效率。
- **隐私与安全机制需要可解释、可恢复**：持续网络安全拦截导致整个开发会话不可用，以及 Guardian 审核证据仅存在于内存的问题，提示社区需要更清晰的阻断原因和更完善的证据导出机制。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-05

> 数据源：github.com/google-gemini/gemini-cli（过去 24 小时）

---

## 1. 今日速览

今日 Gemini CLI 发布 `v0.73.0-nightly.20261205.g8ba1fdb29`，核心变更集中在 **Docker 沙箱运行时重构**（改为多阶段 Node 22 镜像，直接内置 CLI bundle 与 node-pty 原生模块）与依赖/沙箱版本锁定。社区讨论热度则几乎全部倾注在 **Subagent（子代理）体系**：从「达到 MAX_TURNS 却报 GOAL 成功」的正确性缺陷，到浏览器子代理在 Wayland/WSL2 下失效、配置被忽略，再到工具数量超过 400 触发 400 错误等，构成一条清晰的**子代理可靠性与可观测性**主线。

---

## 2. 版本发布

**v0.73.0-nightly.20261205.g8ba1fdb29**（nightly，2026-12-05）

| 变更 | 说明 |
|---|---|
| `refactor(docker)` | 沙箱 Docker 镜像改为干净的多阶段 Node 22 运行时，直接内置 esbuild 打包的 CLI 与预编译 `@lydell/node-pty` 原生模块，不再安装 workspace tarball 与完整 `node_modules`（[PR #30601](https://github.com/google-gemini/gemini-cli/pull/30601)，@DavidAPierce） |
| `chore(deps)` | 更新 workspace 依赖与沙箱运行时版本锁定（[PR #30594](https://github.com/google-gemini/gemini-cli/pull/30594)） |

> 补充：同日合并的 GCP 发布流水线变更会为被取代的旧沙箱镜像自动打上 `update-available` 生命周期标签，便于回滚与镜像治理（[PR #30629](https://github.com/google-gemini/gemini-cli/pull/30629)）。

---

## 3. 社区热点 Issues（Top 10）

**1. 子代理达到 MAX_TURNS 却报告 GOAL 成功，掩盖了中断** — [Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323) · P1 · 14 评论 · 👍2
`codebase_investigator` 子代理在撞上最大轮次限制、实际未做任何分析的情况下，仍返回 `status: "success"` / `Termination Reason: "GOAL"`。这是**状态语义错误**，会直接误导上层调度与用户判断，是今日讨论最集中的 P1 正确性问题。

**2. 通用子代理（Generalist agent）永久挂起** — [Issue #21409](https://github.com/google-gemini/gemini-cli/issues/21409) · P1 · 8 评论 · 👍8
只要委派给 generalist agent，简单的建目录操作也会无限期挂起（用户等待长达 1 小时后手动取消），显式要求「不要使用子代理」才恢复正常。这是**社区点赞率最高**的条目之一，说明挂起问题影响面广且直观。

**3. 零依赖 OS 级沙箱 + 执行后意图路由** — [Issue #19873](https://github.com/google-gemini/gemini-cli/issues/19873) · P2 · 9 评论 · 👍1
提出利用 Gemini 3 模型对 bash（`grep`/`sed`/`awk`）的原生亲和力，在**不引入重型依赖**的前提下做 OS 级沙箱隔离，并在命令执行后按意图自动路由后续动作。设计取向明确：不牺牲安全与 UX 去换取模型能力，是目前最具架构野心的提案之一。

**4. AST 感知的文件读取、搜索与代码库映射** — [Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745) · P2 · 7 评论 · 👍1（EPIC）
系列调查的父议题：验证 AST 感知工具能否更精确地按方法边界读取、单次工具调用完成定位，从而**降低轮次与 token 噪声**。配套子议题包括代码库映射（[#22746](https://github.com/google-gemini/gemini-cli/issues/22746)）与搜索/读取（[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)）。

**5. Gemini 不会主动使用 skills 与 sub-agents** — [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968) · P2 · 7 评论
用户反馈：配置了 `gradle`、`git` 等自定义 skill 后，模型在高度相关场景下**仍不主动调用**，必须显式点名才生效。这是「能力存在但调度不足」的典型问题，直接影响功能价值感知。

**6. 浏览器子代理在 Wayland 环境下失败** — [Issue #21983](https://github.com/google-gemini/gemini-cli/issues/21983) · P1 · 4 评论 · 👍1
`browser` 子代理在 Wayland 会话下直接失败（输出停在 `Termination Reason: GOAL`），Linux 桌面用户的高频阻塞项。与下列 WSL2 剪贴板问题同属「跨环境兼容性」簇。

**7. 浏览器代理忽略 settings.json 配置（如 maxTurns）** — [Issue #22267](https://github.com/google-gemini/gemini-cli/issues/22267) · P2 · 5 评论
`AgentRegistry` 初始化时正确读取并合并了全局/项目级 `settings.json`，但 **Browser Agent 实际运行时不消费这些覆盖项**，导致用户设置形同虚设。

**8. 浏览器代理的会话接管与锁恢复缺失** — [Issue #22232](https://github.com/google-gemini/gemini-cli/issues/22232) · P2 · 6 评论
`BrowserManager.ts` 采用「fail-fast」策略，遇到被锁定的浏览器 profile（如 `sessionMode: 'persistent'` 且已有残留进程）直接报错退出，缺乏自动接管与锁回收机制。

**9. `~/.gemini/agents/filename.md` 为符号链接时不被识别为代理** — [Issue #20079](https://github.com/google-gemini/gemini-cli/issues/20079) · P2 · 5 评论
自定义 agent 目录中的软链接文件无法被扫描为子代理，阻碍了配置复用与 dotfiles 管理的常见用法。

**10. 工具数量超过阈值触发 400 错误** — [Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246) · P2 · 3 评论
工具超过约 400 个时请求返回 400，期望代理能**按任务自动裁剪可用工具集**。这是规模化使用（大量 MCP 工具 + 多个子代理）下的硬性天花板问题。

---

## 4. 重要 PR 进展（Top 10）

| PR | 状态 | 内容 |
|---|---|---|
| [#30632](https://github.com/google-gemini/gemini-cli/pull/30632) `fix(cli): support JSONC in terminal setup` | OPEN | `/terminal-setup` 接受含注释与尾随逗号的 VS Code keybindings，新增多行快捷键并保留既有绑定与注释（修复此前严格 JSON 解析导致的失败） |
| [#29859](https://github.com/google-gemini/gemini-cli/pull/29859) `fix(cli): show executing subagent tool calls in the task tree` | CLOSED | 修复子代理工具调用在执行中「从任务树消失」：非 root 调度更新现在保留 `executing` 状态，CLI UI 可正确展示活跃子代理工作，直接改善子代理可观测性 |
| [#30526](https://github.com/google-gemini/gemini-cli/pull/30526) `fix(build): allow remote tarballs so npm ci works on npm 12` | OPEN | npm 12 默认 `allow-remote=none`，配合内部 Wombat registry 与公共 registry 混用会导致 `npm ci` 以 `EALLOWREMOTE` 失败；在 `.npmrc` 设定 `allow-remote=root` 修复 |
| [#30491](https://github.com/google-gemini/gemini-cli/pull/30491) `feat(hooks): include tool_call_id in BeforeTool/AfterTool hook input` | OPEN | 为 Hook 输入加入与模型 `functionCall/functionResponse` 一致的 `tool_call_id`（即 `gen_ai.tool.call.id`），Hook 可按 id 配对 before/after 事件，而不必依赖工具名 + 参数到达顺序 |
| [#30489](https://github.com/google-gemini/gemini-cli/pull/30489) `fix(core): normalize CRLF when computing write_file diffs and diffStat` | OPEN | 计算确认 diff、执行结果 diff 与 `getDiffStat` 前统一将 `\r\n` 归一化为 `\n`（与 `edit.ts` 对齐），同时保留原始内容供 `detectLineEnding` 使用 |
| [#30496](https://github.com/google-gemini/gemini-cli/pull/30496) `fix(cli): preserve history and stop replay when checkpoint restore fails` | OPEN | checkpoint 恢复失败时保留当前 UI 与模型历史，并阻止 CLI 在报错后重放 checkpoint 中的工具调用 |
| [#30490](https://github.com/google-gemini/gemini-cli/pull/30490) `fix(cli): pass config to getDisplayString in Footer` | OPEN | Footer 未向 `getDisplayString(model, config)` 传入 `config`，导致自定义模型定义的 `displayName` 无法在状态栏正确解析 |
| [#30516](https://github.com/google-gemini/gemini-cli/pull/30516) `fix(cli): make image paste work on WSL2` | OPEN | 修复 WSL2（Windows 11 + WSLg）下 `Alt+V` 图片粘贴静默失败：补充 WSLg 剪贴板探测并加入 BMP 回退方案 |
| [#30535](https://github.com/google-gemini/gemini-cli/pull/30535) `feat(cli): support /skill-name in non-interactive mode and refresh linked skills` | OPEN | 补齐交互式 `/skill-name` 激活之外的缺口：非交互模式下注册 `SkillCommandLoader` 并处理 `activate_skill`（支持技能名与可选任务参数），同时刷新关联技能 |
| [#30609](https://github.com/google-gemini/gemini-cli/pull/30609) `fix(core): propagate non-ENOENT errors during session deletion` | OPEN | `deleteSessionFileAndArtifacts` 等函数吞掉了 `EACCES`/`EPERM` 等非 `ENOENT` 错误导致删除失败却无感知，现改为正确抛出 |

> 补充关注：依赖维护侧 [#30628](https://github.com/google-gemini/gemini-cli/pull/30628)（65 项依赖升级）、[#30359](https://github.com/google-gemini/gemini-cli/pull/30359) 与 [#30626](https://github.com/google-gemini/gemini-cli/pull/30626)（zod 3 → 4 大版本迁移，release note 中含供应链安全提示）值得留意。

---

## 5. 功能需求趋势

**① Subagent 可靠性与可观测性（最热主线）**
终止状态语义错误（[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)）、挂起（[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)）、执行中工具调用不可见（[PR #29859](https://github.com/google-gemini/gemini-cli/pull/29859)）、子代理上下文缺失于 `/bug` 报告（[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)）、轨迹无法通过 `/chat share` 分享（[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)）——社区要求的不只是「能委派」，而是**可诊断、可复盘、可分享**。

**② 上下文与 Token 成本治理**
AST 感知读取/搜索/映射（[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)、[#22746](https://github.com/google-gemini/gemini-cli/issues/22746)、[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)）、「Tactful Extraction」分层代码发现（[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)，基线约 36.6k tokens/turn）、用持久化文件任务追踪替代 WriteToDo（[#18836](https://github.com/google-gemini/gemini-cli/issues/18836)、[#21000](https://github.com/google-gemini/gemini-cli/issues/21000)），共同指向**降低轮次、缓解 context rot**。

**③ 沙箱与执行安全**
零依赖 OS 级沙箱 + 执行后意图路由（[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)）、阻止/劝阻破坏性 Git 操作（[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)）、限制模型在任意目录散落临时脚本（[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)）、Docker 多阶段运行时精简（[PR #30601](https://github.com/google-gemini/gemini-cli/pull/30601)）——沙箱既是**安全边界**也是**部署效率**议题。

**④ Agent 能力发现与调度**
`settings.json` 中的子代理发现（[#18285](https://github.com/google-gemini/gemini-cli/issues/18285)）、symlink agent 识别（[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)）、主动调用 skills/subagents（[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)）、仓库内自带实用 agent 示例（[#18283](https://github.com/google-gemini/gemini-cli/issues/18283)）、本地子代理后台化（[#22741](https://github.com/google-gemini/gemini-cli/issues/22741)）。

**⑤ 平台与集成适配**
Linux/Wayland 与 WSL2 兼容（[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)、[PR #30516](https://github.com/google-gemini/gemini-cli/pull/30516)）、VS Code 集成（keybindings、终端设置 JSONC，[PR #30632](https://github.com/google-gemini/gemini-cli/pull/30632)）、按工作区而非全局应用策略（[#18397](https://github.com/google-gemini/gemini-cli/issues/18397)）。

**⑥ 规模扩展与并发**
工具数量上限（[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)）、并行子代理与共享内存（[#18287](https://github.com/google-gemini/gemini-cli/issues/18287)）、让 generalist 承担构建修复类任务（[#22602](https://github.com/google-gemini/gemini-cli/issues/22602)）。

---

## 6. 开发者关注点

**子代理是当前最大的「信任瓶颈」**
用户反馈高度一致：功能面已经铺开，但**失败时不可见、成功时不可信**。终止原因误报 GOAL、generalist 无限挂起、browser 子代理在 Wayland 直接崩溃、`/bug` 报告不含子代理上下文——这些都指向同一诉求：**在关键路径上给出真实状态与足够诊断信息**，否则无法放心在生产工作流中开启自动委派。

**「装了但不生效」的配置与能力落差**
skills 不被主动调用（[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)）、browser agent 无视 `settings.json`（[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)）、symlink agent 不被识别（[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)）——开发者对**「配置即契约」**的预期很强，配置未被消费比功能缺失更让人失望。

**规模化的硬限制开始浮现**
400 工具触发 400 错误（[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)）、大文件读取造成 token 暴涨（[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)）、交互式提示卡死（[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)）、output hook 触发崩溃（[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)）——随着 MCP 工具链与 agent 数量增长，**工具治理、上下文预算、非交互鲁棒性**成为新的痛点。

**跨平台「能用」成为及格线**
Wayland、WSL2 剪贴板、Windows/npm 12 构建链、Windows 路径与 shell 兼容性——这些是 Linux/Windows 混合开发团队的实际摩擦点，修复类 PR（[PR #30516](https://github.com/google-gemini/gemini-cli/pull/30516)、[PR #30526](https://github.com/google-gemini/gemini-cli/pull/30526)）的热度印证了这一点。

**可复现与可共享的评估需求**
从 `/chat share` 暴露子代理轨迹（[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)）到仓库内 agent 示例（[#18283](https://github.com/google-gemini/gemini-cli/issues/18283)）、行为 eval 补充（[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)），社区正在系统性建设**面向 agent 行为的评估基础设施**，这将是下一阶段的核心工程投入。

---

*本报数据基于仓库 Issues / PRs / Releases 在 2026-12-05 的公开活动整理，不代表官方立场。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-12-05**  
**数据范围：过去 24 小时更新的 Release、Issue 与 PR**

## 1. 今日速览

- **v1.0.122 系列连续发布**：重点强化企业组织级沙箱策略、MCP 跨工作区可用性、OpenTelemetry 本地导出以及 Browser Use 稳定性。
- **社区焦点集中于企业兼容性与上下文管理**：Windows ConstrainedLanguage、GHEC 数据驻留、Azure BYOK、会话压缩、插件加载和 MCP OAuth 是当日高频问题。
- **会话管理成为功能主线**：归档恢复、暂停/恢复、模型与 MCP 配置继承、Worktree 会话发现等需求，反映 CLI 正加速向长期运行和多代理工作流演进。

---

## 2. 版本发布

### v1.0.122-1

- **组织级权限控制**：组织可以启用 allow-all 模式，但必须同时强制执行沙箱；外部工具仍需单独授权，以降低企业环境中的越权风险。
- **Browser Use 升级至 0.3.0**：
  - 提示词支持浏览器配置名称；
  - 改善 iframe 与截图处理可靠性；
  - 修复浏览器前进、后退功能。

[查看 Release](https://github.com/github/copilot-cli/releases)

### v1.0.122-0

- **MCP 跨工作区加速**：在 MCP 配置中设置 `workspaceIndependent: true`，符合条件的本地 MCP 工具可更快地在不同工作区中使用。
- **OpenTelemetry 本地导出改进**：新增 `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES`，允许按文件大小滚动导出归档；归档文件不会被自动删除。

[查看 Release](https://github.com/github/copilot-cli/releases)

### v1.0.121

- **终端主题优化**：`/settings` 新增 `transparentBackground`，使用 GitHub 主题时可保留终端背景和透明效果。
- **插件安装扩展**：支持从 HTTPS ZIP 归档安装 Marketplace 插件，并可选择使用 SHA-256 校验。
- **问题展示优化**：改进部分此前失败的追问问题在界面中的显示效果。

[查看 Release](https://github.com/github/copilot-cli/releases)

---

## 3. 社区热点 Issues

### 1. Windows ConstrainedLanguage 下所有 Shell 命令产生虚假错误

在由 AppLocker 或 WDAC 强制启用 PowerShell ConstrainedLanguage 的企业环境中，Copilot CLI 的退出状态处理调用 `$host.SetShouldExit()`，导致每条成功执行的命令也显示错误。这是影响企业 Windows 用户的稳定性问题，且已有多个相关报告。

- 评论：5
- 👍：1
- [Issue #4683](https://github.com/github/copilot-cli/issues/4683)
- 新增相关报告：[Issue #5679](https://github.com/github/copilot-cli/issues/5679)

### 2. 静态上下文过大时自动压缩反复抖动

嵌入 CLI SDK 的桌面应用注册了数百个工具，静态系统提示词和工具定义占据大部分上下文预算。升级至 1.0.108 后，自动压缩可能反复发生，影响长会话稳定性。该问题是 1.0.86 与 1.0.108 之间的明显回归。

- 评论：1
- [Issue #5675](https://github.com/github/copilot-cli/issues/5675)

### 3. Agent Plugins 1.0 的 `.instructions.md` 与 `applyTo` 被静默忽略

采用 Agent Plugins 1.0 格式的插件可以加载 skills、MCP servers、自定义代理和 hooks，但 `com.github.copilot/rules/` 下的 `.instructions.md` 以及 `applyTo` frontmatter 没有生效。由于问题以“静默忽略”形式出现，插件作者很难及时发现规则未加载。

- 评论：7
- 👍：2
- [Issue #5440](https://github.com/github/copilot-cli/issues/5440)

### 4. GHEC 数据驻留环境下 MCP Registry 策略请求返回 401/403

在启用了 GHEC 数据驻留的实例中，Cloud Agent 获取 MCP Registry 策略失败后，会静默移除所有用户配置的 MCP Server，只保留 GitHub 与 Playwright 等默认服务。这可能直接导致代理能力缺失，同时又没有清晰错误提示。

- 评论：3
- [Issue #4378](https://github.com/github/copilot-cli/issues/4378)

### 5. Azure BYOK 对 GPT-5.1、Sol 6.1 发送不兼容的 `max_tokens`

Azure BYOK 默认使用 Chat Completions API 时，GPT-5.1 和 Sol 6.1 会因 `max_tokens` 参数不受支持而返回 400；切换到 Responses API 后正常。该问题直接影响用户自带 Azure 模型密钥的调用链路。

- 评论：0
- 👍：0
- [Issue #5677](https://github.com/github/copilot-cli/issues/5677)

### 6. MCP OAuth discovery 未携带自定义请求头

远程 MCP Server 配置中的 `headers` 会用于普通 MCP 请求，但不会用于 OAuth discovery 请求。部署在需要 API Key Header 的网关之后时，发现流程失败并导致认证无法完成，是典型的“配置正确但链路中断”问题。

- 评论：0
- 👍：1
- [Issue #5674](https://github.com/github/copilot-cli/issues/5674)

### 7. 归档会话无法恢复

用户误归档长期项目会话后，目前无法解除归档并恢复原有上下文、checkpoint 及子会话关系。该功能对于使用会话作为编排器、积累大量上下文的用户尤其重要。

- 评论：5
- 👍：12
- [Issue #3518](https://github.com/github/copilot-cli/issues/3518)

### 8. 需要 `/ask` 纯问答模式

当前 CLI 始终处于 Agent 模式，即使用户只是提出问题，代理仍可能修改代码或执行终端命令。社区希望通过 `/ask` 提供无副作用的问答模式，也是当日评论最多的需求之一。

- 评论：9
- 👍：10
- [Issue #92](https://github.com/github/copilot-cli/issues/92)

### 9. macOS 上 Microsoft Entra 登录窗口无法输入或粘贴

在 macOS 的 `/login` 流程中选择 Microsoft Entra 后，登录窗口虽然显示输入光标，但键盘输入和 `Cmd+V` 均无效。涉及身份认证入口，会直接影响采用企业账号登录的用户。

- 评论：6
- [Issue #5611](https://github.com/github/copilot-cli/issues/5611)

### 10. AHP 托管会话触发内存暴涨及认证遥测循环

根据 #5577 的后续报告，在 Windows x64 的 1.0.120 版本中，打开 AHP 托管会话仍会让本地 `copilot.exe` 在数秒内从约 500 MB 增长到 800 MB 以上，同时产生大量 `auth_change` 遥测同意相关日志，表明此前修复尚未完全解决问题。

- 评论：0
- [Issue #5672](https://github.com/github/copilot-cli/issues/5672)

### 其他值得跟踪的问题

- ACP 模式下 `--add-dir` 未被纳入可信路径：[Issue #5678](https://github.com/github/copilot-cli/issues/5678)
- MCP OAuth 动态客户端注册无法配置自定义重定向路径：[Issue #5676](https://github.com/github/copilot-cli/issues/5676)
- Windows `--server --stdio` 会持续遗留扩展宿主进程：[Issue #4468](https://github.com/github/copilot-cli/issues/4468)
- Sessions 侧栏无法恢复同一仓库其他 Git Worktree 中的会话：[Issue #5683](https://github.com/github/copilot-cli/issues/5683)

---

## 4. 重要 PR 进展

> 过去 24 小时仅检测到 1 条更新的 PR，因此本节列出全部可用重要进展。

### Debian 容器基础镜像更新

- **PR**：[#5680](https://github.com/github/copilot-cli/pull/5680)
- **状态**：已关闭
- **内容**：Dependabot 将 `/container` 中的 Debian 基础镜像从 `a72b443` 更新至 `8aa5a7b`，两者均基于 `trixie-slim`。
- **影响**：属于常规供应链维护，有助于跟进容器安全更新与镜像修订；未显示功能性代码变更。

---

## 5. 功能需求趋势

### 5.1 会话生命周期与长期任务管理

社区希望补齐完整的会话生命周期：

- 恢复已归档会话；
- 增加 `resume_session`、`suspend_session` 工具；
- 支持暂停后释放资源、稍后继续；
- 保留 `/clear` 前的 `/model` 与 `/mcp enable` 设置；
- 从同一仓库的其他 Git Worktree 发现会话。

相关 Issues：

- [恢复归档会话](https://github.com/github/copilot-cli/issues/3518)
- [暂停与恢复会话](https://github.com/github/copilot-cli/issues/5549)
- [跨 `/clear` 保留模型和 MCP 配置](https://github.com/github/copilot-cli/issues/5629)
- [发现 Worktree 会话](https://github.com/github/copilot-cli/issues/5683)

### 5.2 MCP 连接、认证与可观测性

MCP 需求主要围绕稳定性、企业认证和供应链可观测性：

- 支持自定义 OAuth redirect path；
- OAuth discovery 携带配置中的 Headers；
- 为已加载 hooks、skills、agents、plugins 和 MCP 配置记录来源、路径及 SHA-256；
- 在生命周期事件中记录 transport、command 和 remote host；
- 改善跨工作区本地 MCP 工具的发现速度。

相关 Issues：

- [自定义 MCP OAuth 重定向路径](https://github.com/github/copilot-cli/issues/5676)
- [OAuth discovery Headers](https://github.com/github/copilot-cli/issues/5674)
- [插件与 MCP 来源追踪](https://github.com/github/copilot-cli/issues/5658)
- [MCP 生命周期遥测增强](https://github.com/github/copilot-cli/issues/5659)

### 5.3 插件、规则与上下文管理

- Agent Plugins 1.0 规则需要正确加载；
- 工具定义较多时，自动压缩需要避免抖动；
- 长会话中的 “Thought for…” 块应自动折叠，减少视觉噪声；
- `askUser: false` 等 CLI 配置应被桌面宿主一致读取。

相关 Issues：

- [插件规则被忽略](https://github.com/github/copilot-cli/issues/5440)
- [自动压缩回归](https://github.com/github/copilot-cli/issues/5675)
- [自动折叠推理块](https://github.com/github/copilot-cli/issues/5531)
- [桌面端忽略 `askUser: false`](https://github.com/github/copilot-cli/issues/4260)

### 5.4 企业环境兼容性与权限治理

- 兼容 Windows AppLocker/WDAC 与 ConstrainedLanguage；
- ACP 模式正确信任 `--add-dir`；
- GHEC 数据驻留环境下恢复用户 MCP；
- 组织级 allow-all 必须配合强制沙箱；
- 桌面端提供关闭 `ask_user` 工具的配置入口。

相关 Issues：

- [Windows ConstrainedLanguage](https://github.com/github/copilot-cli/issues/4683)
- [ACP `--add-dir`](https://github.com/github/copilot-cli/issues/5678)
- [GHEC 数据驻留 MCP 策略](https://github.com/github/copilot-cli/issues/4378)

### 5.5 模型与多提供商兼容

- Azure BYOK 需要根据模型正确选择 token 参数；
- 子代理消耗必须纳入根调用 AI credit 统计；
- 模型退役后，模型切换压缩不能继续调用已退役模型；
- 社区仍期待更多模型与新 API 协议支持。

相关 Issues：

- [Azure BYOK 参数不兼容](https://github.com/github/copilot-cli/issues/5677)
- [子代理 AI credit 统计](https://github.com/github/copilot-cli/issues/5650)
- [模型退役导致会话卡死](https://github.com/github/copilot-cli/issues/5673)

---

## 6. 开发者关注点

### 企业安全与受管终端兼容性是首要痛点

多个高关注问题集中在 AppLocker、WDAC、ConstrainedLanguage、ACP 权限目录和 GHEC 数据驻留。开发者不仅要求功能可用，还要求失败可见、权限边界明确，并能在企业策略下稳定运行。

### MCP 的“最后一公里”仍存在明显断点

问题不只在 MCP Server 本身能否运行，还包括 Registry 策略、OAuth discovery、自定义 Header、动态客户端注册、遥测来源信息和跨工作区加载。企业采用 MCP 的主要阻力正在从协议兼容转向认证、治理与可观测性。

### 上下文压缩与长期会话可靠性直接影响代理体验

大型工具目录、模型切换和长历史都会触发压缩。压缩策略不稳定可能造成额外 token 开销、上下文丢失甚至会话永久卡住，因此开发者关注的不只是“能否压缩”，而是压缩时机、子代理计量和失败恢复。

### 会话管理正从临时对话转向持久化工作空间

用户希望 CLI 像任务编排器一样管理归档、暂停、恢复、配置继承和 Worktree 会话。这说明社区正在探索 Copilot CLI 在多会话、多代理和长时间后台任务中的使用方式。

### 输入体验和模式控制仍是高频基础需求

`/ask` 纯问答模式获得最多讨论；Shift+Arrow、Ctrl+A 等文本选择快捷键也持续受到关注。虽然这些功能不直接涉及模型能力，但会明显影响日常交互效率与终端使用体验。

### 模型质量反馈需要更可靠的诊断路径

已有用户报告 GPT/Opus 在基础架构设计和软件设计原则方面表现不佳。与此类主观反馈相比，当前更可复现、可定位的模型问题主要集中在 Azure 参数兼容、模型退役切换和子代理计量，社区期待 CLI 提供更清晰的错误提示与兼容性保障。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报｜2026-12-05

## 1. 今日速览

今日社区重点集中在 **Windows 桌面端稳定性、插件权限安全、MCP 兼容性与子代理控制**：其中 MCP 工具绕过“读后写”保护、Windows 控制台进程频繁闪窗，以及 V2 插件无法操作 TUI 输入框，是讨论度最高的议题。

代码侧进展活跃，围绕 **Antigravity/ACP 接入、Responses API 推理流、MCP 配置兼容和会话存储清理** 的多个修复集中进入 PR；同时发布 **v2.4.5**，重点提升 MCP 断线后的工具可用性。

---

## 2. 版本发布

### v2.4.5

本次版本的核心更新是增强 MCP 断线恢复能力：

- MCP 服务器连接中断后，已加载的工具仍保持可用；
- 下一次调用时自动尝试重连，而非立即丢失工具；
- 新会话可直接从已保存的工具列表启动，无需等待服务器重新连接。

这能减少临时网络波动或 MCP 服务重启对智能体工作流的干扰。

- Release / PR：[v2.4.5 · #67926](https://github.com/anomalyco/opencode/pull/67926)

---

## 3. 社区热点 Issues

### 1. MCP、插件工具及自定义工具绕过读后写保护

MCP 工具、插件工具和自定义本地工具可以直接修改磁盘文件，却没有遵循内置 `write`、`edit`、`apply_patch` 的“先读后写”机制。该问题意味着用户依赖的保护策略可能无法覆盖扩展工具，属于较严重的安全边界问题；Issue 已关闭，但修复质量和后续一致性仍值得持续关注。

- [#30777](https://github.com/anomalyco/opencode/issues/30777)

### 2. Windows 下每个子进程都会闪现黑色控制台窗口

OpenCode 启动 `git.exe` 等控制台进程时未传入 `CREATE_NO_WINDOW`，在 Windows 上会频繁弹出并关闭黑色窗口，报告中约为每秒一次。问题已有多次关联报告，热度较高，明显影响桌面端使用体验。

- [#52266](https://github.com/anomalyco/opencode/issues/52266)

### 3. V2 插件无法向 TUI 输入框追加内容

V1 插件可通过 `client.tui.appendPrompt()` 向输入框写入内容，而 V2 暂时没有等价能力。提案关注插件生态的向后兼容与扩展能力，获得 **16 条评论、9 个赞**，是当天讨论最充分的插件需求之一。

- [#51209](https://github.com/anomalyco/opencode/issues/51209)

### 4. 限制并行子代理数量

社区希望提供可配置的并行子代理上限，以避免本地模型因上下文、内存或算力不足而同时运行过多任务。该功能对于本地模型、多代理工作流和成本控制都很重要，获得 **45 个赞**，是当天最受支持的功能需求之一。

- [#27110](https://github.com/anomalyco/opencode/issues/27110)

### 5. Windows Web UI 中 Caps Lock 导致 Ctrl 快捷键误触发

开启 Caps Lock 后，Web UI 的 `Ctrl+<key>` 被错误识别为 `Ctrl+Shift+<key>`，例如本应全选的 `Ctrl+A` 会触发“自动接受权限”。这不仅是快捷键问题，也可能改变权限相关操作的行为，优先级较高。

- [#68237](https://github.com/anomalyco/opencode/issues/68237)

### 6. 撤销提示词时意外粘贴剪贴板内容

用户点击 revert 后，当前剪贴板中的文本或图片可能被自动粘贴，甚至重复粘贴。该行为可能造成敏感内容意外进入对话，也破坏了提示词回退流程的确定性。

- [#68312](https://github.com/anomalyco/opencode/issues/68312)

### 7. 删除会话后遗留 V1 数据库记录

删除 V2 会话时，数据库中由 V1 迁移产生的 `session`、`message`、`part` 和 `todo` 记录不会被清理。这些记录虽不再显示，却会永久占用空间，`VACUUM` 也无法回收；对应修复 PR 已关闭合入。

- [#50260](https://github.com/anomalyco/opencode/issues/50260)

### 8. AVIF 图片在 V2 中被静默丢弃

用户粘贴或通过 `@` 引用 AVIF 图片时，TUI 会显示图片占位标签，但构建模型请求时仅转发 PNG、JPEG、GIF 和 WebP，导致 AVIF 图片无声消失。问题易被误认为模型不支持图片，属于上下文完整性缺陷。

- [#41722](https://github.com/anomalyco/opencode/issues/41722)

### 9. 工具参数校验错误未显示具体失败字段

工具输入校验失败时，错误信息主要展示完整输入或总体结构，无法直观看出究竟是哪个字段、哪个值不符合约束。相关 PR 拟改为直接标出失败字段及其值，便于模型和开发者更快修正调用。

- [#67770](https://github.com/anomalyco/opencode/issues/67770)

### 10. V1 顶层 MCP 配置丢失 `protocol` 字段

旧版顶层配置 `mcp.<name>` 会丢失 `protocol` 设置，而新版 `mcp.servers.<name>` 可以保留。该差异会影响 MCP 协议固定和兼容性配置，已有对应修复 PR 提交。

- [#68432](https://github.com/anomalyco/opencode/issues/68432)

---

## 4. 重要 PR 进展

### 1. 新增 Antigravity ACP Turn 后端

新增 `antigravity` Provider，将交互式会话回合转交给用户本地安装的 `agy acp` Agent 执行。该方向使 OpenCode 能以 ACP 方式接入新的本地智能体后端。

- [#68406](https://github.com/anomalyco/opencode/pull/68406)

### 2. 新增 Google Antigravity Provider

另一项独立 PR 同样引入 Google Antigravity Provider，并将范围限定为 ACP 路由，避免与无关改动混合。两个并行实现意味着团队可能正在比较不同集成方案。

- [#65489](https://github.com/anomalyco/opencode/pull/65489)

### 3. 修复所有 Responses 路由的推理文本流式输出

此前 `response.reasoning_text.done` 被处理，但 `response.reasoning_text.delta` 被忽略，导致 vLLM 等兼容服务无法实时展示推理内容，只能等待请求结束。两个 PR 分别从通用 Responses 层和兼容路由层推进修复。

- [#68433](https://github.com/anomalyco/opencode/pull/68433)
- [#68431](https://github.com/anomalyco/opencode/pull/68431)

### 4. 修复顶层 MCP 配置丢失协议设置

确保使用旧版 `mcp.<name>` 布局时仍保留 `protocol`，提升 V1 配置与 `mcp.servers.<name>` 布局之间的兼容性。

- [#68434](https://github.com/anomalyco/opencode/pull/68434)

### 5. 清理删除会话后的遗留数据

在移除 V2 会话时同步清理数据库中的旧版 `session`、`message`、`part` 和 `todo` 记录，避免孤儿数据永久占用空间。该 PR 已关闭，指向修复已完成。

- [#66960](https://github.com/anomalyco/opencode/pull/66960)

### 6. 报告压缩检查点中遗漏的运行中子代理

启用 `compaction_jobs` 后，检查点可能只记录部分运行中的直接子代理，却不标明还有多少代理未被纳入。修复将记录遗漏数量，避免压缩后上下文信息静默缺失。

- [#68439](https://github.com/anomalyco/opencode/pull/68439)

### 7. 保留嵌套 Code Mode 的权限上下文

修复 Code Mode 脚本内部发起权限请求时，上下文在传递到 ACP 后丢失的问题。修复后，嵌套工具调用能够继续继承正确的权限和执行环境。

- [#67581](https://github.com/anomalyco/opencode/pull/67581)

### 8. 增加实验性的会话上下文使用量接口

新增 `GET /api/experimental/session/:sessionID/context/usage`，用于返回精确的每会话上下文使用信息。该接口有望为压缩策略、模型切换和上下文利用率分析提供基础数据。

- [#68429](https://github.com/anomalyco/opencode/pull/68429)

### 9. 修复桌面端拖入文件夹失败

macOS 桌面端将文件夹拖入编辑器时曾提示“Request failed”。修复改为按路径附加目录，不再依赖即时文件查找，使目录附件行为符合现有文档。

- [#68426](https://github.com/anomalyco/opencode/pull/68426)

### 10. 在工具校验错误中显示失败字段

不再把完整工具输入重复附加到错误消息中，而是直接指出校验失败的字段和值，可减少上下文噪声并加快模型自我修正。

- [#68423](https://github.com/anomalyco/opencode/pull/68423)

---

## 5. 功能需求趋势

### 插件与 TUI 扩展能力

- 恢复 V2 中向 TUI 输入框追加提示词的能力；
- 增强插件工具的读写权限保护；
- 支持插件、新建文件消息中的相对路径链接。

相关链接：[插件 API 提案](https://github.com/anomalyco/opencode/issues/51209) · [工具权限问题](https://github.com/anomalyco/opencode/issues/30777)

### 多代理调度与资源治理

- 限制最大并行子代理数量；
- 准确记录压缩时仍在运行的子代理；
- 改善 Plan Agent 与自定义 Plan 提示词之间的冲突。

相关链接：[并行子代理限制](https://github.com/anomalyco/opencode/issues/27110) · [压缩检查点修复](https://github.com/anomalyco/opencode/pull/68439)

### MCP 可靠性与兼容迁移

- 断线后保留工具并自动重连；
- 修复顶层旧配置丢失 `protocol`；
- 明确 MCP、插件及本地工具的权限边界。

相关链接：[v2.4.5](https://github.com/anomalyco/opencode/pull/67926) · [MCP 配置修复](https://github.com/anomalyco/opencode/pull/68434)

### 新模型与 Provider 接入

- 通过 ACP 接入 Antigravity；
- 改善 OpenAI-compatible Responses 服务中的实时推理输出；
- 修复特定免费 Provider 在工具结果后的请求格式错误。

相关链接：[Antigravity ACP](https://github.com/anomalyco/opencode/pull/68406) · [推理流修复](https://github.com/anomalyco/opencode/pull/68431)

### 桌面端体验与项目管理

- 恢复会话滚动位置；
- 支持项目分组和命名分组；
- 允许关闭 Windows 任务栏进度条；
- 修复拖入文件夹、中文翻译和快捷键问题。

相关链接：[项目分组](https://github.com/anomalyco/opencode/issues/39284) · [任务栏进度设置](https://github.com/anomalyco/opencode/pull/66039)

### 上下文、缓存与成本可观测性

- 避免一次性提示词破坏缓存前缀；
- 提供实验性的会话上下文用量接口；
- 改进压缩后的子代理状态记录。

相关链接：[缓存断点问题](https://github.com/anomalyco/opencode/issues/62554) · [上下文用量接口](https://github.com/anomalyco/opencode/pull/68429)

---

## 6. 开发者关注点

1. **权限机制必须覆盖所有工具入口**  
   社区不只关注内置编辑工具，也要求 MCP、插件和自定义本地工具遵循一致的读后写限制，避免出现“表面受控、扩展通道绕过”的安全缺口。

2. **Windows 桌面端质量仍是明显短板**  
   控制台窗口闪动、快捷键误判、任务栏进度、文件夹拖放、滚动位置丢失等问题集中在 Windows 和 macOS 桌面端，说明跨平台体验仍有较多细节需要完善。

3. **V2 迁移必须保持插件与旧配置兼容**  
   TUI 插件 API 缺口以及 MCP 顶层配置字段丢失，都表明 V2 在功能升级过程中仍需提供更稳定的兼容层和迁移说明。

4. **多代理需要可控制、可观测**  
   用户不仅希望限制并行数量，也需要准确知道哪些子代理正在运行、哪些在压缩时被省略。子代理调度正从“能运行”转向“资源可控、状态透明”。

5. **缓存与上下文管理直接影响成本和稳定性**  
   一次性提醒提示破坏缓存前缀、AVIF 附件丢失、推理流缺失等问题表明，模型请求链路中的上下文完整性仍是高频关注点。

6. **兼容服务需要更严格的流式协议处理**  
   vLLM 及 OpenAI-compatible Responses 服务在推理增量事件上存在差异。OpenCode 需要针对不同兼容实现扩大事件兼容范围，而不能只覆盖官方 OpenAI 行为。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报

**日期：2026-12-05**  
**数据范围：过去 24 小时 GitHub 更新**

## 1. 今日速览

- 过去 24 小时没有新版本发布；社区重点集中在 **TUI 体验、Provider 凭据管理、远程会话命令兼容性及终端回归问题**。
- 7 个 PR 获得更新，覆盖 API Key 池化、会话分叉、Markdown 配色、动画性能优化等功能；同时仍有关键 Issue 未解决，尤其是 **Windows/VS Code 焦点恢复后 Kitty CSI u 键盘序列泄漏**。
- 今日更新数据共包含 **2 个 Issue、7 个 PR**，其中 1 个 PR 已关闭，6 个仍处于开放状态。

---

## 2. 版本发布

过去 24 小时内暂无新版本发布。

---

## 3. 社区热点 Issues

> 当前数据仅包含 2 个过去 24 小时更新的 Issue，以下按关注价值排序。

### [#1064：Windows/VS Code 焦点恢复后，Kitty CSI u 序列无法被 crossterm 解码](https://github.com/1jehuang/jcode/issues/1064)

- **状态**：Open
- **类型**：Bug / Regression
- **重要性**：这是影响日常输入的终端兼容性问题。焦点恢复后 jcode 会启用 Kitty CSI u 模式，导致每次按键泄漏 `[97;1;3u`，直接破坏交互体验。
- **关键进展**：问题在 jcode v0.81.4 上仍可复现；回归由 v0.80.1 中提交 `2eaadca31`（焦点恢复后重新应用终端模式）引入，v0.80.0 不受影响。
- **社区反应**：Issue 已有 **5 条评论**，但尚无点赞；关注度主要体现在持续复现和版本验证上。

### [#1406：jcode 在 Milk-V Titan RISC-V Fedora Linux 44 Server 上运行](https://github.com/1jehuang/jcode/issues/1406)

- **状态**：Open
- **类型**：Question / Linux / RISC-V
- **重要性**：体现 jcode 向 RISC-V 服务器和非 x86 环境的扩展能力，也涉及 Fedora 44、Linux 7.3 RC 等较新平台组合。
- **关键进展**：用户提供了 RISC-V64 主机环境信息，当前 Issue 已有 **3 条评论**，主要围绕实际运行、兼容性和配置反馈展开。
- **社区反应**：暂无点赞，但该问题对嵌入式、边缘计算及服务器平台用户具有较高参考价值。

---

## 4. 重要 PR 进展

### [#2109：为命名 Profile 增加 API Key 池，并在会话级固定一个 Key](https://github.com/1jehuang/jcode/pull/2109)

- **状态**：Open
- **内容**：允许 Provider Profile 配置多个 API Key，并为每个会话固定其中一个 Key。
- **价值**：可避免共享服务器上的所有会话集中使用同一凭据，同时配合各 Key 独立的预算与限流，降低限流风险并改善凭据隔离。

### [#2108：分叉会话时保留 Anthropic 兼容 Profile](https://github.com/1jehuang/jcode/pull/2108)

- **状态**：Open
- **内容**：修复 `MultiProvider::fork` 处理 Anthropic 兼容 Profile 时，将 `claude:<model>` 等凭据前缀错误传入 `set_model` 的问题。
- **价值**：避免分叉后的会话丢失正确的 Provider 配置或模型路由，提升远程及多 Provider 工作流的可靠性。

### [#1709：新增总览折叠控件、Memory Effort 配置与运行时模型行](https://github.com/1jehuang/jcode/pull/1709)

- **状态**：Open
- **内容**：
  - 增加 TUI overview folding widget；
  - 支持通过 `agents.memory_effort` 或 `JCODE_MEMORY_EFFORT` 固定记忆提取 Sidecar 的推理强度；
  - 展示运行时模型信息；
  - 根据不同后端适配 OpenAI reasoning、Claude thinking budget 或 output config effort。
- **价值**：同时改善信息密度、模型可观测性和跨 Provider 的记忆提取行为一致性。

### [#2546：支持配置 Markdown 链接、行内代码及代码背景色](https://github.com/1jehuang/jcode/pull/2546)

- **状态**：Open
- **内容**：将原先硬编码的 `link`、`inline_code` 和 `code_bg` 颜色提升为可配置角色，默认值保持现状。
- **价值**：用户可通过 `/colors` 调整 Markdown 显示效果，尤其适用于暗色终端、高对比度主题和无障碍场景。

### [#2284：仅在局部重绘可服务时调整动画节奏](https://github.com/1jehuang/jcode/pull/2284)

- **状态**：Open
- **内容**：避免在动画行已发布后仍按装饰性动画频率唤醒运行循环，改为结合局部重绘能力进行节奏控制。
- **价值**：目标是减少无效唤醒和重复绘制，缓解 TUI “菜单看起来卡住”的问题及潜在资源消耗。

### [#2106：将已发送 Transcript 中的斜杠命令路由至远程 Enter 处理器](https://github.com/1jehuang/jcode/pull/2106)

- **状态**：Open
- **内容**：修复 `jcode transcript --mode send` 中以 `/` 开头的文本进入本地 `App::submit_input`，而非远程 Enter 处理路径的问题。
- **价值**：确保远程会话中的斜杠命令与用户手动按 Enter 的行为一致，避免命令执行上下文错误。

### [#2477：续期 13 项即将到期的提取例外](https://github.com/1jehuang/jcode/pull/2477)

- **状态**：Closed
- **内容**：将 `architecture/extraction-decisions.json` 中 13 条于 2026-12-07 至 12-09 到期的 `bounded-exception` 记录续期至 2026-12-09，并更新审核日期、检查点及相关元数据。
- **价值**：不修改源码字节，现有 `sha256` 保持有效；该 PR 已完成并关闭，主要属于持续维护工作。

---

## 5. 功能需求趋势

### 5.1 Provider 凭据隔离与密钥池管理

[#2109](https://github.com/1jehuang/jcode/pull/2109) 和 [#2108](https://github.com/1jehuang/jcode/pull/2108) 表明，社区正重点关注多 Provider 场景下的：

- API Key 轮换、预算和限流隔离；
- 会话级凭据固定；
- Anthropic 兼容接口的模型路由；
- 分叉、远程会话中的配置一致性。

### 5.2 TUI 可配置性与可读性

[#2546](https://github.com/1jehuang/jcode/pull/2546) 反映出用户不再满足于固定配色，而希望通过 `/colors` 或配置系统定制：

- Markdown 链接；
- 行内代码；
- 代码块背景；
- 暗色终端与高对比度主题。

### 5.3 信息密度与运行时可观测性

[#1709](https://github.com/1jehuang/jcode/pull/1709) 聚焦总览折叠、运行时模型展示和 Memory Sidecar 推理强度，说明开发者希望在不牺牲上下文的前提下，更直观地了解：

- 当前运行模型；
- Agent/Sidecar 配置；
- 推理资源消耗；
- 可折叠的信息面板。

### 5.4 性能与资源调度

[#2284](https://github.com/1jehuang/jcode/pull/2284) 聚焦 TUI 动画节奏和无效重绘，反映出社区对以下问题日益关注：

- 动画期间 CPU 与唤醒频率；
- 局部重绘的适配能力；
- “界面卡住”症状的量化验证；
- 不同终端环境下的流畅度。

### 5.5 终端兼容性与非主流平台支持

[#1064](https://github.com/1jehuang/jcode/issues/1064) 涉及 Kitty CSI u 与 crossterm 的兼容问题，[#1406](https://github.com/1jehuang/jcode/issues/1406) 则验证 RISC-V Fedora 环境。整体需求方向是提高 jcode 在：

- VS Code 集成终端；
- Kitty 键盘协议；
- SSH/远程终端；
- RISC-V 服务器和边缘设备；

等环境中的稳定性与可移植性。

### 5.6 远程会话命令一致性

[#2106](https://github.com/1jehuang/jcode/pull/2106) 表明，Transcript、SSH 和远程 Enter 的命令处理需要统一。核心诉求是让自动发送与人工输入遵循完全相同的命令解析和执行路径。

---

## 6. 开发者关注点

1. **输入可靠性是当前最直接的痛点**  
   [#1064](https://github.com/1jehuang/jcode/issues/1064) 中每次按键泄漏 CSI u 序列，会显著影响编码和终端交互，应优先确认是否能安全回退或禁用 Kitty 模式。

2. **共享服务器需要更细粒度的 API Key 管理**  
   [#2109](https://github.com/1jehuang/jcode/pull/2109) 反映了用户在多会话、多用户环境中对凭据隔离、预算分配和限流错峰的明确需求。

3. **Provider 与会话分叉行为必须保持一致**  
   [#2108](https://github.com/1jehuang/jcode/pull/2108) 和 [#2106](https://github.com/1jehuang/jcode/pull/2106) 都指向同一问题：自动分叉、远程发送与手动输入之间存在行为分叉，容易产生隐蔽错误。

4. **TUI 性能和可读性需要同时兼顾**  
   [#2284](https://github.com/1jehuang/jcode/pull/2284) 关注动画重绘成本，[#2546](https://github.com/1jehuang/jcode/pull/2546) 关注内容可读性；开发者期望获得更流畅且主题友好的终端体验。

5. **Agent 内部行为需要更透明**  
   [#1709](https://github.com/1jehuang/jcode/pull/1709) 提议展示运行时模型并固定 Memory Extraction 的推理强度，体现社区对模型选择、推理成本和 Agent 可观测性的持续关注。

6. **新平台兼容验证仍有价值**  
   [#1406](https://github.com/1jehuang/jcode/issues/1406) 表明 RISC-V 等平台用户愿意提供真实环境反馈；维护者可通过收集启动日志、依赖需求和终端表现，进一步完善平台兼容说明。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# Pi 社区动态日报｜2026-12-05

## 今日速览

过去 24 小时没有新版本发布，49 条 Issue 更新集中暴露了 **Windows 兼容性、进程清理、MCP 生命周期、模型运行时和长会话性能** 等问题。9 个 PR 中最值得关注的是减少长会话每轮开销、引入管理员托管设置，以及修复 Bedrock 自定义 `fetch` 被忽略等事项。

## 社区热点 Issues

1. **Windows 使用体验与问题征集仍是社区最大热点**  
   该讨论累计获得 **101 条评论**，集中反映终端、剪贴板、缩放、进程树清理等 Windows 原生体验问题。它不仅是个别缺陷，更在推动社区梳理 Pi 应在核心层解决哪些跨平台能力。  
   [#7547](https://github.com/earendil-works/pi/issues/7547)

2. **`cacheWarming: "idle"` 在特定上下文下静默失效**  
   报告称扩展处理 `turn_end` 且上下文包含自定义或压缩消息后，闲置缓存预热不再触发；已有 507 次决策记录未出现预期的低概率预热。问题得到 **6 个赞、20 条评论**，涉及缓存命中率、推理成本与扩展事件语义。  
   [#10956](https://github.com/earendil-works/pi/issues/10956)

3. **MCP 无状态模式与最新协议兼容性需求升温**  
   社区希望 `pi-mcp` 支持 MCP `2026-07-28`，并通过 stdio 与 Streamable HTTP 保留对既有服务器的兼容。该需求获得 **9 个赞**，是本轮数据中点赞最高的 Issue，说明协议演进和扩展互操作仍是高优先级方向。  
   [#10416](https://github.com/earendil-works/pi/issues/10416)

4. **Durable 扩展运行时与任务调度能力持续完善**  
   社区希望 Durable 能承载基于 `AgentSession` 的编码代理扩展，或提供与 `ExtensionAPI` 对等的 hooks。另一个相关需求是在恢复旧任务时暂缓执行，同时允许新请求进入同一 Harness，体现生产级任务编排需求。  
   [Durable 扩展宿主 #10386](https://github.com/earendil-works/pi/issues/10386)  
   [Durable 恢复任务调度 #12306](https://github.com/earendil-works/pi/issues/12306)

5. **Windows 下 Bash 超时会遗留孤儿进程**  
   Git for Windows/MSYS2 的管道子进程未随 Bash 主进程完整终止，可能造成后台任务继续运行、资源占用甚至命令失控。该问题已有 **6 条评论**，是典型的跨平台进程生命周期缺陷。  
   [#9129](https://github.com/earendil-works/pi/issues/9129)

6. **Windows 强制关闭 Pi 后 MCP stdio 服务无法回收**  
   MCP 服务及其孙进程会在宿主退出后继续存活。正常 `close()` 无法覆盖强制终止场景，而现有进程树终止机制也不足以稳定处理 Windows 管道子进程，暴露了扩展宿主的清理可靠性问题。  
   [#12749](https://github.com/earendil-works/pi/issues/12749)

7. **`wrapUIPromptContext` 复制 UI 对象时丢失原型方法**  
   当前 spread 复制只保留对象自身可枚举属性，class 实例的原型方法会消失，可能导致 TUI、RPC 或自定义 UI 集成失效。该问题有 **8 条评论**，说明 SDK 对不同 UI 实现的兼容性是开发者实际痛点。  
   [#8829](https://github.com/earendil-works/pi/issues/8829)

8. **Mistral API 未遵循 `Retry-After`，加剧 429 限流**  
   Provider 重试逻辑没有正确读取服务端返回的 `Retry-After`，可能触发过早重试并进一步加重限流。Issue 已关闭，显示相关修复已进入处理流程。  
   [#9815](https://github.com/earendil-works/pi/issues/9815)

9. **JSON 模式在代理发生错误时仍返回成功退出码**  
   `pi --mode json` 在 assistant 的 `stopReason` 为 `error` 时仍以状态码 0 退出，与文本模式行为不一致。问题影响 CI、脚本和自动化编排对失败的可靠检测，已有可用的修复方案。  
   [#12208](https://github.com/earendil-works/pi/issues/12208)

10. **Provider 注册操作触发完整模型运行时刷新**  
    `registerProvider`、`unregisterProvider` 及虚拟模型注册/注销都会触发全量刷新，即使实际变更很小。这可能影响启动速度、扩展动态注册和大规模 provider 配置场景，反映运行时架构仍有优化空间。  
    [#12807](https://github.com/earendil-works/pi/issues/12807)

## 重要 PR 进展

1. **减少长会话中随历史长度增长的每轮开销**  
   修复 `emitBoundary()` 重复构建完整 `SessionManager` 的问题，避免每个工具轮次都对整条分支执行与历史长度成正比的工作。这是本轮最直接的性能改进，可改善长会话的延迟和内存消耗。  
   [#12837](https://github.com/earendil-works/pi/pull/12837)

2. **引入管理员托管设置**  
   新增系统级设置和 macOS MDM managed-preferences 支持，使管理员配置可覆盖用户、项目及 override 设置，适合企业批量部署和治理。  
   [#12831](https://github.com/earendil-works/pi/pull/12831)

3. **Bedrock 适配器不再静默忽略自定义 `fetch`**  
   `bedrock-converse-stream` 遇到自定义 fetch 时改为明确拒绝，避免请求绕过用户的代理、追踪或注入逻辑；该 PR 已关闭。  
   [#12822](https://github.com/earendil-works/pi/pull/12822)

4. **修复 macOS 与 BSD 上进程锁残留问题**  
   将原 socket 文件锁调整为随持有进程生命周期结束的内核锁，避免持有者被信号终止后遗留失效锁、导致后续操作持续失败。  
   [#12635](https://github.com/earendil-works/pi/pull/12635)

5. **在 onboarding 阶段支持从备份恢复新 Pi**  
   为全新安装加入备份恢复流程，并调整底层存储抽象以承接恢复数据，属于新用户初始化和企业迁移体验的重要增强。  
   [#12825](https://github.com/earendil-works/pi/pull/12825)

6. **补齐 MCP 配置 schema 的 TypeScript 路径映射**  
   修复 examples 子项目中无法解析 `@earendil-works/pi-mcp/config-schema` 的问题，恢复 `npm run check` 全量通过；PR 已关闭。  
   [#12819](https://github.com/earendil-works/pi/pull/12819)

7. **无效 `keybindings.json` 现在会给出警告**  
   此前配置解析失败会被静默忽略并回退默认键位，容易导致用户误判。新行为会在启动时明确提示格式错误，提升可诊断性；PR 已关闭。  
   [#12818](https://github.com/earendil-works/pi/pull/12818)

8. **修复项目级 `autoload: false` 包错误覆盖全局包**  
   更新逻辑不再把项目过滤项误认为独立项目包，从而避免克隆或更新本应继续使用全局安装的扩展；PR 已关闭。  
   [#12817](https://github.com/earendil-works/pi/pull/12817)

9. **Google AI Ultra 套餐支持**  
   PR 旨在为 Google AI Ultra 计划提供模型接入或账号支持，但公开摘要较少，仍需结合后续实现与测试情况评估。  
   [#12614](https://github.com/earendil-works/pi/pull/12614)

## 功能需求趋势

- **MCP 协议演进与生命周期管理**：包括新版无状态 MCP、Streamable HTTP 兼容、OAuth 凭据轮换、扩展重新注册后保留用户禁用状态，以及 Windows 子进程回收。  
  [#10416](https://github.com/earendil-works/pi/issues/10416) · [#12713](https://github.com/earendil-works/pi/issues/12713) · [#12749](https://github.com/earendil-works/pi/issues/12749)

- **模型与 Provider 扩展能力**：社区要求支持 Google AI Studio Interactions API、Google AI Ultra，以及更灵活的 provider 注册、请求地址、请求转换和内存配置。  
  [#12769](https://github.com/earendil-works/pi/issues/12769) · [#12807](https://github.com/earendil-works/pi/issues/12807) · [#12748](https://github.com/earendil-works/pi/issues/12748) · [#12745](https://github.com/earendil-works/pi/issues/12745)

- **Durable 任务与扩展运行时**：关注恢复任务调度、并发准入、单项释放，以及 AgentSession/hooks 与 ExtensionAPI 的能力对齐。  
  [#12306](https://github.com/earendil-works/pi/issues/12306) · [#10386](https://github.com/earendil-works/pi/issues/10386)

- **企业治理与部署**：管理员托管设置、MDM 策略、onboarding 备份恢复，以及项目级与全局扩展配置一致性成为明显需求。  
  [#12831](https://github.com/earendil-works/pi/pull/12831) · [#12825](https://github.com/earendil-works/pi/pull/12825)

- **性能与缓存优化**：除长会话每轮开销外，`cacheWarming` 失效也直接关系到模型调用成本和响应速度。  
  [#12837](https://github.com/earendil-works/pi/pull/12837) · [#10956](https://github.com/earendil-works/pi/issues/10956)

- **可靠自动化接口**：JSON 模式退出码、裸模型 ID 鉴权、错误重试和脚本兼容成为 CI 与代理工作流的重要基础能力。  
  [#12208](https://github.com/earendil-works/pi/issues/12208) · [#12826](https://github.com/earendil-works/pi/issues/12826) · [#9815](https://github.com/earendil-works/pi/issues/9815)

## 开发者关注点

1. **Windows 是一致性最明显的短板**：剪贴板、缩放、Bash 超时、MCP 进程回收等均需要系统级治理。  
   [#11273](https://github.com/earendil-works/pi/issues/11273) · [#11217](https://github.com/earendil-works/pi/issues/11217) · [#9129](https://github.com/earendil-works/pi/issues/9129)

2. **长会话性能受到更多关注**：开发者开始关注与历史长度成比例的重复计算、上下文复制和运行时刷新，而不只是单次请求延迟。  
   [#12837](https://github.com/earendil-works/pi/pull/12837) · [#12807](https://github.com/earendil-works/pi/issues/12807)

3. **扩展接口必须具备稳定、可预测的生命周期语义**：缓存预热、扩展重注册、MCP 凭据更新和宿主退出清理都暴露出事件顺序及清理保障不足。  
   [#10956](https://github.com/earendil-works/pi/issues/10956) · [#12713](https://github.com/earendil-works/pi/issues/12713)

4. **SDK 可组合性受到重视**：开发者希望注入 `fetch`、地址、请求转换器及内存配置，但现有实现中存在选项被忽略或缺少统一注入点的现象。  
   [#12746](https://github.com/earendil-works/pi/issues/12746) · [#12748](https://github.com/earendil-works/pi/issues/12748) · [#12747](https://github.com/earendil-works/pi/issues/12747)

5. **错误必须可被脚本可靠识别**：退出码、重试退避、鉴权状态和配置解析警告直接影响自动化系统的稳定性与可观测性。  
   [#12208](https://github.com/earendil-works/pi/issues/12208) · [#12826](https://github.com/earendil-works/pi/issues/12826) · [#12818](https://github.com/earendil-works/pi/pull/12818)

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*