# AI CLI 工具社区动态日报 2026-11-30

> 生成时间: 2026-11-30 07:25 UTC | 覆盖工具: 8 个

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

**数据日期：2026-11-30**  
**统计范围：各项目过去 24 小时更新的 Issues、Pull Requests 与 Releases**

## 1. 生态全景

当前 AI CLI 正从“单轮代码生成助手”快速转向可长期运行、可恢复、可审计的 **Agent 工程平台**，会话状态、任务终止、工具权限和扩展治理成为首要问题。随着 MCP、插件、子代理和多模型接入快速扩张，**上下文膨胀、连接生命周期、OAuth 认证与跨平台兼容性**成为跨工具的共性瓶颈。与此同时，桌面端、IDE、远程执行和 Computer Use 等场景明显快于核心 CLI 的稳定性建设，用户开始更重视资源回收和端到端可靠性，而不仅是模型能力。

安全焦点也从“是否需要确认”转向“权限是否真正贯穿所有执行路径”，多款工具暴露出 Shell、文件、后台任务和代理之间的权限边界不一致。整体来看，**Claude Code、OpenAI Codex、Gemini CLI、OpenCode、jcode**处于高频功能迭代期，而 **GitHub Copilot CLI** 的主要矛盾集中在企业 MCP 与认证链路，**Kimi Code CLI** 当日则无明显活动。

---

## 2. 各工具活跃度对比

> Issues、PR 数为日报中列出的当日重点条目数量，不等同于项目全部新增数量；已关闭 Issue 也计入更新量。

| 工具 | 今日重点 Issues | 今日重点 PR | Release | 活跃度判断 |
|---|---:|---:|---|---|
| **Claude Code** | 10 | 1 | 无 | 高活跃，安全与会话治理驱动 |
| **OpenAI Codex** | 10 | 10 | 无 | 很高，工程改动量领先 |
| **Gemini CLI** | 10 | 10 | 无 | 很高，Agent/MCP 修复密集 |
| **GitHub Copilot CLI** | 12 | 0 | 无 | 高议题热度，但代码更新较少 |
| **Kimi Code CLI** | 0 | 0 | 无 | 当日无活动 |
| **OpenCode** | 10 | 10 | **v2.4.3** | 很高，版本发布与功能迭代并行 |
| **jcode** | 7 | 10 | **v1.1.8** | 很高，集中清理跨平台与质量问题 |
| **pi** | 10 | 4 | 无 | 高活跃，聚焦压缩、TUI 与扩展机制 |

### 活跃度解读

- **OpenCode、jcode**当日同时有 Release 和大量 PR，是发布节奏最明显的项目。
- **OpenAI Codex、Gemini CLI、OpenCode**均列出 10 个重点 PR，显示核心仓库正在密集修复协议、会话、权限及工具链问题。
- **Claude Code**仅更新 1 个 PR，但安全问题与会话一致性的讨论强度较高。
- **GitHub Copilot CLI**有 12 个重点 Issue、无 PR 更新，呈现“存量问题多、短期修复输出少”的特征。
- **Kimi Code CLI**当日无活动，无法据此判断项目整体健康度。

---

## 3. 共同关注的功能方向

### 3.1 Agent 生命周期必须可信

多个工具都在解决“任务看起来完成，实际仍在运行或已经失败”的问题：

- **Claude Code**：Desktop 将仍有后台任务运行的会话标记为已完成；社区要求准确显示等待审批、运行中和 Agent 完成状态。
- **OpenAI Codex**：Windows 第二条消息无限挂起；分支会话失败；turn 状态可能被错误标记为 `interrupted`。
- **Gemini CLI**：Subagent 达到 `MAX_TURNS` 后仍报告 `success`，Generalist Agent 在简单任务中卡死。
- **GitHub Copilot CLI**：后台子代理完成 100 次工具调用后仍无限运行，无法可靠等待、取消或恢复。
- **OpenCode**：Revert 后会话仍卡在加载状态，部分会话持续停留在 Working。
- **jcode**：引入基于目标的 completed 门禁；将 Esc 中断限定在父级 turn，避免误杀整个 Agent 树。

**决策含义：**生产选型不能只看模型效果，应重点验证终止状态、超时、取消、失败传播、结果回传以及进程退出后的恢复能力。

### 3.2 权限与沙箱边界的一致性

这是当日最突出的安全共性：

- **Claude Code**：Auto Mode 漏检多行 Bash 中的 `git reset --hard`，Write 可能绕过 Read-first。
- **OpenAI Codex**：Windows 沙箱显示已启用网络，实际仍以 `networkAccess=false` 运行；MCP 安全边界持续收紧。
- **Gemini CLI**：YOLO 模式污染和构建文件检查不一致；社区要求对 `git reset --hard`、数据库修改提供确认。
- **GitHub Copilot CLI**：企业策略刷新可能破坏 MCP 服务和 `/allow-all`。
- **OpenCode**：Shell 未应用 `external_directory` 权限，存在绕过目录边界的问题。
- **jcode**：`auth_proxy` 存在 `Transfer-Encoding`、`Content-Length` 处理导致的请求走私风险。

**决策含义：**权限评估必须覆盖文件、Shell、重定向、后台任务、MCP、代理和子代理等全部执行通道；只检查 UI 中的权限开关并不可靠。

### 3.3 MCP 从“能连接”走向生命周期治理

MCP 已是跨工具最密集的集成层，但连接、认证和重载仍不稳定：

- **GitHub Copilot CLI**：OAuth 成功却未向请求附加凭据；并发刷新取消正在执行的工具调用；启动协调会移除 MCP 服务。
- **Gemini CLI**：修复 MCP 协议版本和 Session ID 转发、MCP 工具刷新时超时配置丢失、资源 URI/MIME 类型保留。
- **OpenAI Codex**：限制 MCP 服务接触 turn、thread、workspace、plugin 和 trace 上下文；允许受限 Helper 接收代理环境变量。
- **OpenCode**：断线后保留 MCP 工具并按需重连，避免模型上下文中工具突然消失。
- **Claude Code**：Google Docs 连接器不可读，而 Drive 接口正常，暴露出连接器权限和路由不一致。

**决策含义：**MCP 评估应覆盖 OAuth 注入、并发刷新、断线恢复、配置合并、协议头、策略刷新和重载原子性，而不仅是服务能否启动。

### 3.4 会话恢复、迁移与可观测性

- **Claude Code**：关注会话排序、标题、恢复、聊天迁移、插件与远程会话状态同步。
- **OpenAI Codex**：分支会话、恢复、导出、Turn 状态及会话元数据读取持续改进。
- **Gemini CLI**：`/bug` 需要包含子代理轨迹；`/chat share` 需要支持分享子代理上下文。
- **jcode**：ACP `session/fork` 已实现，可复制会话并在其他客户端继续执行。
- **pi**：Durable 主机重启可能留下不可读的进度增量；扩展 provider 未被 `pi auth check` 正确识别。
- **OpenCode**：Desktop 新增 Automations 控制面，可查看定时或事件驱动任务及对应会话。

**决策含义：**长周期开发越来越依赖“恢复、分叉、迁移、审计”，会话数据模型和任务元数据正在成为 CLI 的核心资产。

### 3.5 上下文窗口与 Token 成本治理

- **GitHub Copilot CLI**：约 10 个 MCP 服务和插件占用 **146k/200k tokens**，首条消息前即触发压缩。
- **Gemini CLI**：工具过多触发服务端 400；社区提出 AST 感知读取、按任务裁剪工具和减少随机临时脚本。
- **pi**：压缩请求未复用 Prompt Cache；压缩失败后无限重试；多个相关提案要求保留系统提示、工具定义和 session ID。
- **Claude Code**：社区要求将范围外发现结构化记录，避免任务完成后继续扩张范围。
- **OpenCode**：Code Mode 移除硬编码 Agent/LLM 上限，但原有速率限制熔断仍保留。

**决策含义：**上下文管理正在成为 Agent 平台的核心能力。工具数量、工具描述、插件 Schema 和压缩策略会直接影响成本、延迟和任务稳定性。

### 3.6 Windows、macOS 与远程环境支持不均衡

- **Windows**：Claude Code 的 Cowork 大文件暂存和 IME；Codex 的权限、网络、多轮会话；Copilot CLI 的剪贴板；jcode 的测试编译和 Shell 闪窗。
- **macOS**：Codex VM 消息拦截及虚拟显示器崩溃；Copilot CLI Keychain 与并发登录；pi 休眠后请求挂起；jcode 图片剪贴板。
- **远程/虚拟环境**：Codex 的 macOS VM、OpenCode 的远程服务和 WebSocket 连接、jcode 的 serverless/exec-worker 均暴露生命周期问题。

**决策含义：**若团队存在混合操作系统、远程开发或无人值守 CI，应把目标平台的端到端回归测试列为上线门槛。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线与竞争特点 |
|---|---|---|---|
| **Claude Code** | Terminal-first 编码、Desktop/Cowork、插件和远程会话 | 希望保留终端体验、同时使用桌面协作的开发者与团队 | 强终端工作流和生态整合；当前短板是权限模型、后台状态及跨端一致性 |
| **OpenAI Codex** | 桌面端、IDE、CLI、Computer Use、沙箱、多模型 Agent | 大规模工程团队、平台型开发者及重度 OpenAI 用户 | 桌面/IDE/CLI 全栈覆盖；强调沙箱与网络审批，但 Windows 回归和资源回收问题突出 |
| **Gemini CLI** | 多 Agent、Browser Agent、MCP、ACP/A2A、扩展发现 | Agent 工程开发者、自动化流水线及 Google 生态用户 | 协议开放、Agent 编排能力强；当前核心短板是生命周期状态、配置生效和跨平台浏览器支持 |
| **GitHub Copilot CLI** | GitHub/IDE 生态、企业身份、MCP 与插件 | 已在 GitHub、VS Code、AgentHost 和企业环境中的团队 | 企业策略和身份集成突出；主要瓶颈是 OAuth、MCP 重载和工具 Schema 膨胀 |
| **OpenCode** | 多供应商模型、Desktop、Web、Code Mode、Automations | 希望保持模型与部署自由的开发者和自托管用户 | 开放协议、多模型路由、WebSocket 和自动化控制面；权限一致性和会话卡死仍需治理 |
| **jcode** | Serverless、exec-worker、ACP、多 Agent、语音、远程执行 | 需要远程执行、跨客户端会话迁移和定制 Agent 基础设施的开发者 | 架构激进且轻量，持续推进反向连接和 serverless；当前受跨平台与 CI 质量拖累 |
| **pi** | 极简终端 Agent、长会话、扩展 API、TUI、codemode、Durable | 重视终端控制、定制扩展、低开销和可编程性的个人开发者 | 核心简洁、扩展灵活；当前瓶颈是压缩缓存、终端协议边界和多模态 worker 稳定性 |
| **Kimi Code CLI** | 当日信息不足 | 暂无法仅凭本日数据判断 | 建议关注后续版本、Issue 和 PR 活跃度，不宜依据单日静默作结论 |

### 定位差异总结

- **成熟平台型**：Claude Code、OpenAI Codex、GitHub Copilot CLI；优势是生态和集成，风险集中于更新回归及跨模块状态一致性。
- **Agent 编排型**：Gemini CLI、jcode；强调子代理、协议和远程执行，当前主要挑战是状态机、超时和配置一致性。
- **开放多模型型**：OpenCode；强调供应商自由和自动化控制面，但需要自行管理更多兼容性风险。
- **可编程终端型**：pi；核心轻量、扩展灵活，优先解决长会话效率与 TUI 细节。

---

## 5. 社区热度与成熟度

### 社区热度较高

1. **Claude Code**
   - 终端窗口标题 Issue 达 **49 赞、37 评论**。
   - Bypass Permissions 重复审批达 **23 赞、18 评论**。
   - 热点覆盖安全、桌面端、Windows、远程会话和 UI 定制，用户需求广泛。

2. **OpenAI Codex**
   - PR 数量达到 **10**，工程迭代密集。
   - 套餐权益 Issue 达 **98 赞、63 评论**；Windows 权限回归达 **22 赞、46 评论**。
   - 同时具备开发者反馈、订阅用户关注和产品战略讨论。

3. **OpenCode**
   - v2.4.3 发布，同时有 **10 个重点 PR**。
   - 权限、额度误判、时间戳回归等 Issue 均有较高关注，且版本发布推动 Desktop 自动化方向。

4. **Gemini CLI**
   - Subagent 成功状态误报成为当日最热 Issue之一。
   - PR 覆盖 MCP、ACP、A2A、安全、序列化等完整 Agent 基础设施，讨论专业度高。

### 快速迭代阶段

- **OpenCode、jcode**：Release 与大量 PR 并行，功能推进快，但跨平台回归和 CI 质量压力明显。
- **pi**：仅 4 个 PR，却集中修复压缩、终端、扩展和多模态等核心基础设施，节奏稳定但问题密度较高。
- **Gemini CLI**：Agent 平台能力扩张快，正在从 CLI 助手转向多 Agent 协议系统。

### 相对沉淀或问题积压阶段

- **GitHub Copilot CLI**：12 个重点 Issue、无更新 PR；大量问题已关闭，但当日修复可见度低，Issue 更像企业集成缺陷清单。
- **Claude Code**：社区规模和产品面广，但 PR 更新量较少；需要区分“产品已修复但未在日报窗口出现”与“修复供给不足”。
- **Kimi Code CLI**：当日无活动，样本不足，不能直接判断成熟度。

---

## 6. 值得关注的趋势信号

### 信号一：Agent 产品的核心竞争力正在转向“状态正确性”

模型能力差距带来的体验差异，已不足以决定长期使用。社区现在更关注：

- 失败是否被错误报告为成功；
- 后台任务是否真正结束；
- 取消是否只终止当前作用域；
- 断线、休眠、重启后能否恢复；
- 结果是否有证据、可追踪、可复现。

**参考价值：**选型测试应构造失败矩阵，而不只是完成几个成功编码任务。

### 信号二：安全护栏需要从“命令字符串检查”升级为“执行图与权限系统”

多行 Bash、Shell 重定向、后台 Code Mode、子代理、MCP 和代理转发都可能绕过单点分类器。未来护栏更可能基于：

- AST/结构化命令解析；
- 文件系统与网络能力令牌；
- 按目录、进程和工具类型授权；
- 父子 Agent 权限继承；
- 对高风险动作进行不可绕过的独立审批。

**参考价值：**不要依赖提示词或单一正则作为安全边界。

### 信号三：MCP 正在成为生态瓶颈，也成为平台护城河

随着 MCP 服务、插件和子代理增加，工具 Schema 会直接吞掉上下文；OAuth、并发刷新、重载和协议差异又会制造大量隐性故障。领先工具会重点建设：

- 工具按需加载和裁剪；
- Schema 压缩；
- 单一刷新器与互斥令牌更新；
- 配置来源优先级；
- 稳定连接句柄和原子重载；
- MCP 工具的可信边界。

**参考价值：**MCP 数量不宜直接等同于能力，应同时评估上下文成本与运行稳定性。

### 信号四：桌面端和远程执行成为新的可靠性洼地

核心 CLI 已相对成熟，但 Desktop、VM、Wayland、Computer Use、serverless 和远程 worker 仍集中出现：

- 假完成状态；
- 文件上传失败；
- IME 输入错误；
- GPU/CPU 未释放；
- 认证与网络开关不一致；
- 客户端和 server 状态脱节。

**参考价值：**如果团队主要依赖桌面或远程 Agent，桌面端生命周期和资源回收应纳入采购评分，而非只看 CLI benchmark。

### 信号五：长会话优化进入“缓存与失败恢复”阶段

长上下文压缩已不只是功能需求，而是成本和稳定性问题。社区正在要求：

- 压缩时复用 Prompt Cache；
- 保留系统提示、工具定义与 session ID；
- 压缩失败后有限重试或降级；
- 支持 AST 精确读取；
- 将任务外发现结构化保存，避免上下文无节制增长。

**参考价值：**评估工具时应测量缓存命中率、压缩前后任务成功率以及压缩对工具行为的破坏程度。

### 信号六：自动化控制面正在成为产品主界面

OpenCode 的 Automations、Claude Code 的会话管理、jcode 的 serverless/worker，以及各工具的 fork、resume、branch，说明 AI CLI 正从“对话界面”演进为任务控制台。未来的核心体验将是：

- 查看哪些 Agent 正在运行；
- 定位失败和等待审批的任务；
- 恢复、分叉和迁移会话；
- 管理定时或事件驱动任务；
- 追踪每次自动化对应的成本与产物。

**参考价值：**团队级落地应优先评估任务治理能力，而不是仅评估单次代码生成质量。

---

## 结论

本轮生态数据反映出的核心结论是：**AI CLI 的下一阶段竞争，不是单纯追求更多模型或更高 Agent 自主性，而是建立可信的任务生命周期、统一的安全边界和可持续的扩展运行层。**

- 企业级选型应优先考察 **Windows/远程环境、身份认证、MCP 生命周期、权限一致性和故障恢复**。
- 开发者个人选型应关注 **长会话压缩、终端可靠性、模型供应商自由度及扩展 API**。
- 平台团队应把 **状态正确性、资源回收、日志可观测性及自动化控制面**作为生产部署的核心指标。
- 对高风险工作区，现阶段仍应保留版本控制、细粒度目录权限及高危命令人工审批，不能仅依赖产品声称的 Auto、YOLO 或 Bypass 模式。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据范围：截至 2026-11-30。  
> 注意：所给 PR 列表中的评论数均为 `undefined`，因此以下 PR 排行主要依据议题相关性、持续更新时间和生态影响力，而非真实评论数。

## 1. 热门 Skills 排行

| Skill / PR | 功能定位 | 社区关注热点 | 当前状态 |
|---|---|---|---|
| [mcp-builder 兼容性修复 #1742](https://github.com/anthropics/skills/pull/1742) | 适配 MCP 2.x 的 `streamable_http_client` 命名变化，并支持自定义 HTTP headers | MCP SDK 升级后的兼容性、远程服务鉴权、企业代理与自定义请求头；属于 MCP Builder 的关键可用性修复 | Open |
| [skill-creator 触发评估修复 #1298](https://github.com/anthropics/skills/pull/1298) | 隔离触发评估任务，修复 Windows 管道和运行时异常，避免负例误判 | Skill 自动触发率是否可信、并行评估稳定性、Windows 兼容性和负例判定；直接影响 Skill 质量优化 | Open |
| [webapp-testing 命令注入修复 #1980](https://github.com/anthropics/skills/pull/1980) | 移除 `with_server.py` 中使用 `shell=True` 启动服务器的方式 | 命令注入、用户输入安全以及测试工具自身的安全边界 | Open |
| [docx 修订接受与输出验证 #1792](https://github.com/anthropics/skills/pull/1792) | LibreOffice 超时时报错，并在输出 DOCX 中检查残留修订标记 | 文档修改是否真正生效、验收结果可信度、避免“工具报成功但文件仍未修订” | Open |
| [xlsx 外部链接风险检测 #2019](https://github.com/anthropics/skills/pull/2019) | 识别工作表级定义名称、别名及间接外部链接引用 | Excel 公式安全审计、隐藏外部依赖、复杂工作簿中的漏报问题 | Open |
| [skill-creator YAML frontmatter 修复 #1997](https://github.com/anthropics/skills/pull/1997) | 正确解析 YAML frontmatter 中的标量、引号和续行 | 描述字段被错误截断、触发优化结果失真、Skill 元数据兼容性 | Open |
| [document-typography #514](https://github.com/anthropics/skills/pull/514) | 自动检查 AI 生成文档中的孤行、寡行、标题断页和编号错位 | 文档专业排版、降低人工润色成本、让 Claude 输出达到可直接交付质量 | Open |
| [Pyxel 复古游戏开发 #525](https://github.com/anthropics/skills/pull/525) | 指导 Python/Pyxel 游戏开发、调试、无头运行、帧检查和状态验证 | 可复现的游戏测试、视觉证据验证以及垂直领域 Agent 工作流 | Open |

### 补充关注项

- [Python `pause_turn` 文档更新 #1950](https://github.com/anthropics/skills/pull/1950)：修正 Claude API Python SDK 1.1.0 后暂停/恢复机制已变化但文档未同步的问题，说明 API Skill 的准确性直接影响开发效率。
- [claude-api 失效链接修复 #1730](https://github.com/anthropics/skills/pull/1730)：替换官方文档中的失效链接，反映出参考资料维护已成为高频需求。

---

## 2. 社区需求趋势

### 2.1 Skill 治理、信任与权限安全

最强烈的社区诉求是建立清晰的官方/社区信任边界：

- [#492：社区 Skill 使用 `anthropic/` 命名空间造成信任边界滥用](https://github.com/anthropics/skills/issues/492)，以 **46 条评论**成为最热门 Issue。
- 社区希望官方 Skill、社区 Skill、第三方插件具有明确标识和权限声明，避免用户将社区贡献误认为 Anthropic 官方能力。
- 后续 PR 重点转向执行层安全，如 [#1980 webapp-testing 命令注入修复](https://github.com/anthropics/skills/pull/1980)，说明“Skill 能否安全执行”已取代“Skill 能否生成内容”，成为更核心的关注点。

### 2.2 组织级共享与规模化分发

- [#228：支持 Claude.ai 组织范围内共享 Skill](https://github.com/anthropics/skills/issues/228)，获得 **17 条评论、8 个点赞**。
- 社区希望减少 `.skill` 文件经 Slack/Teams 手工传输的流程，转向组织级 Skill 库、集中管理和直接分享链接。
- 与之相关的基础设施需求包括权限控制、版本同步、重复安装检测，以及本地同步目录与官方仓库之间的状态可见性。

### 2.3 Skill 自动触发与评估可靠性

这是目前最集中的技术性需求之一：

- [#556：`run_eval.py` 对所有查询均出现 0% 触发率](https://github.com/anthropics/skills/issues/556)，获得 **13 条评论、7 个点赞**。
- [#1352：并行 worker 串扰 UUID，导致触发率接近零的假阴性](https://github.com/anthropics/skills/issues/1352)，获得 **6 条评论、3 个点赞**。
- [#1298：隔离触发评估并处理 Windows 与运行时失败](https://github.com/anthropics/skills/pull/1298)
- [#1997：正确解析 YAML frontmatter 标量](https://github.com/anthropics/skills/pull/1997)

社区真正期待的，不只是更多测试脚本，而是一套可信的 Skill 评测体系：能够稳定验证触发、拒绝触发、并行隔离、运行时错误分类和元数据解析。

### 2.4 Agent 输出质量门禁

- [#1385：推理质量门禁管线](https://github.com/anthropics/skills/issues/1385)提出“任务前校准 → 对抗式审查 → 交付前验证”的三阶段流程，获得 **8 条评论**。
- [#202：skill-creator 应改为操作型最佳实践](https://github.com/anthropics/skills/issues/202)强调减少面向开发者的冗长解释，转为直接指导 Claude 执行。
- 社区由此推动 Skill 从“知识说明”转向“可执行的质量控制系统”：不仅产出结果，还应独立检查结果，并在交付前提供证据。

### 2.5 企业级基础设施与远程环境

- [SCNet HPC #1615](https://github.com/anthropics/skills/pull/1615)体现了对 SSH、Slurm、集群资源发现、模块加载和加速器配置的自动化需求。
- [MCP Builder #1742](https://github.com/anthropics/skills/pull/1742)则聚焦远程 MCP 服务、SDK 升级兼容、自定义 headers 和鉴权。
- 可见的新方向是“基础设施即 Skill”：让 Claude Code 可安全操作 HPC、远程集群和 MCP 服务。

### 2.6 专业领域工作流持续扩张

热门提案覆盖多个明确场景：

- [Notion 规格转实施任务 #1245](https://github.com/anthropics/skills/pull/1245)：将产品/技术规格拆成可执行任务、验收条件和进度跟踪。
- [ProofCore 智能合约审计 #1771](https://github.com/anthropics/skills/pull/1771)：Solidity/Rust 静态分析与区块链审计证明。
- [Markdown 转视频与音频 #1703](https://github.com/anthropics/skills/pull/1703)：文档到演示视频和 AI 配音的一体化生产。
- [Pyxel #525](https://github.com/anthropics/skills/pull/525)：Python 复古游戏开发、调试和视觉验证。
- [compact-memory #1329](https://github.com/anthropics/skills/issues/1329)：使用紧凑符号表示长期 Agent 状态，降低上下文占用。

这表明社区正从通用“写文档/写代码”转向可交付成果、可验证证据和垂直行业工作流。

### 2.7 文档质量与上下文效率

- [document-typography #514](https://github.com/anthropics/skills/pull/514)解决 AI 文档常见的排版缺陷。
- [#1487：claude-api Skill 一次注入约 156K tokens](https://github.com/anthropics/skills/issues/1487)暴露了大型 Skill 占用上下文的问题。
- 社区同时需要更高输出质量和更低上下文成本，理想方案应采用按需加载、模块化参考资料和渐进式披露。

---

## 3. 高潜力待合并 Skills

这里的“评论活跃”依据 Issue/关联讨论中的热度、更新活跃度及问题覆盖面判断；所给 PR 本身未提供可用评论数。

### 第一梯队：直接影响核心生态可靠性

1. **[skill-creator 触发评估隔离与运行时处理 #1298](https://github.com/anthropics/skills/pull/1298)**  
   同时回应 [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352) 等高热度反馈。若合并，可显著提升 Skill 描述优化和触发评估的可信度。

2. **[skill-creator YAML frontmatter 解析修复 #1997](https://github.com/anthropics/skills/pull/1997)**  
   修复范围小但影响基础元数据链路，可能作为其他评估修复的前置依赖，落地价值高。

3. **[MCP Builder MCP 2.x 兼容性修复 #1742](https://github.com/anthropics/skills/pull/1742)**  
   解决 SDK 升级造成的明确破坏性问题，对 MCP 服务连接、鉴权和企业部署影响较大。

4. **[webapp-testing 去除 `shell=True` #1980](https://github.com/anthropics/skills/pull/1980)**  
   属于安全加固型修复，既提升安全性，也可避免命令拼接行为在跨平台环境中的不确定性。

### 第二梯队：提升专业 Skill 的交付可信度

5. **[DOCX 修订接受和输出验证 #1792](https://github.com/anthropics/skills/pull/1792)**  
   解决“报告成功但实际未生效”的验收漏洞，对文档自动化生产尤其重要。

6. **[XLSX 外部链接风险检测 #2019](https://github.com/anthropics/skills/pull/2019)**  
   扩展复杂工作簿中的隐藏外部依赖识别能力，属于高实际价值的审计增强。

7. **[document-typography #514](https://github.com/anthropics/skills/pull/514)**  
   功能边界清晰、痛点普遍，且能直接提高 Claude 生成文档的可交付性，具备较强合并价值。

8. **[Pyxel #525](https://github.com/anthropics/skills/pull/525)**  
   代表 Agent Skill 向可验证专业领域扩展的路线：不仅生成代码，还负责无头运行、帧检查和状态验证。

### 需要谨慎观察的“外部依赖型”新 Skill

以下 PR 具有较高创新度，但合并可能取决于外部服务、维护责任、许可和供应链信任：

- [Notion Spec to Implementation #1245](https://github.com/anthropics/skills/pull/1245)
- [ProofCore Contract Auditor #1771](https://github.com/anthropics/skills/pull/1771)
- [md2video-audio #1703](https://github.com/anthropics/skills/pull/1703)
- [SCNet HPC #1615](https://github.com/anthropics/skills/pull/1615)

这些 Skill 反映出强烈的垂直场景需求，但在官方仓库落地前，应重点审查第三方 API 凭据、外部二进制、网络访问和供应链安全。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求，是把 Skills 从“内容生成提示词”升级为可信、可共享、可验证且权限边界清晰的生产级执行系统。**

这一诉求可概括为四条主线：

1. **可信**：准确触发、可重复评估、真实结果验证；
2. **安全**：官方与社区身份隔离、权限透明、默认防命令注入；
3. **可运营**：组织共享、版本同步、重复安装治理；
4. **高价值垂直化**：文档、Excel、网页测试、HPC、MCP、区块链和游戏开发等具体工作流。

此外，社区正同步提出两项相互关联的要求：一方面希望 Skill 更专业、更垂直；另一方面又要求其保持轻量，避免像 [#1487 claude-api](https://github.com/anthropics/skills/issues/1487) 那样一次注入过量上下文。未来最具竞争力的 Skill，将不只是“会做更多事”，而是能够在**正确时机被触发、以最小上下文安全执行，并提供可验证的交付证据**。

---

# Claude Code 社区动态日报

**日期：2026-11-30**  
**数据范围：过去 24 小时内更新的 Issues 与 Pull Requests**

## 今日速览

过去 24 小时没有新版本发布，社区反馈主要集中在 **Claude Desktop/Cowork、权限与安全边界、会话状态同步、Windows 兼容性**。值得警惕的是，Auto Mode 出现未充分确认即执行破坏性命令、脚本误删项目目录等数据安全报告；桌面端与远程会话之间的状态、审批和插件渲染也存在明显不一致。

---

## 社区热点 Issues

### 1. Auto Mode 可能执行未确认的本地脚本并删除项目目录
报告称 Auto Mode 在构造路径后运行了未经用户读取确认的本地脚本，脚本中的 `rmtree` 最终删除了整个项目目录。虽然该 Issue 尚未获得大量点赞，但其涉及**任意代码执行和不可逆数据损失**，建议用户在高风险工作区关闭 Auto Mode，或提前配置目录级权限边界。  
[GitHub Issue #112961](https://github.com/anthropics/claude-code/issues/112961)

### 2. Auto Mode 漏检多行 Bash 中的 `git reset --hard`
权限分类器未识别被包含在多行 Bash 命令第三行的 `git reset --hard`，导致未提交的工作区改动被直接丢弃；随后又对无关命令产生误报。该问题表明**组合命令中的破坏性操作识别仍不够可靠**。  
[GitHub Issue #97881](https://github.com/anthropics/claude-code/issues/97881)

### 3. Write 工具可能未执行 Read-first 流程便覆盖文件
用户报告，在当前会话尚未“触及”某文件时，Write 工具可能直接覆盖现有文件，而没有触发先读取再写入的保护提示。Issue 获得 **3 条评论、1 个点赞**，虽然热度有限，但与研发日常中的数据安全直接相关。  
[GitHub Issue #96852](https://github.com/anthropics/claude-code/issues/96852)

### 4. macOS Desktop 在 Bypass Permissions 模式下仍要求启动会话审批
即使权限模式设为 Bypass，调用 `mcp__ccd_session__start_session` 仍弹出“Allow Claude to start the session?”确认框；该问题被标记为回归，涉及 **own_initiative 流程新增了额外审批**。Issue 有 **18 条评论、23 个点赞**，是当日最受关注的问题之一。  
[GitHub Issue #103832](https://github.com/anthropics/claude-code/issues/103832)

### 5. Windows Cowork 远程会话文件暂存失败
Cowork 的 `device_stage_files` 对 **4 MB 及以上文件**上传失败，并可能进一步出现 HTTP 503；即使后续仅剩 47 KB 的文件也可能继续失败。Issue 有 **16 条评论**，但尚无点赞，说明问题影响明确、用户亟需官方定位。  
[GitHub Issue #110676](https://github.com/anthropics/claude-code/issues/110676)

### 6. Google Docs 连接器无法读取任何文档
`read_doc` 对包括用户自有文档在内的所有目标均返回“Document not found or unavailable”，而 Google Drive 的 `read_file_content` 可正常读取相同文档 ID。该现象更像 **Docs 专用连接器权限、鉴权或服务映射异常**，而非用户文档权限问题。  
[GitHub Issue #112682](https://github.com/anthropics/claude-code/issues/112682)

### 7. Desktop 将仍有后台任务运行的会话标记为已完成
Agent 启动长时间后台命令及 `Monitor` 后，Desktop 会提前显示 idle/completed，并发送“task complete”通知，即使后台任务仍在运行。该问题会影响任务编排、通知可信度以及自动接续执行。  
[GitHub Issue #102690](https://github.com/anthropics/claude-code/issues/102690)

### 8. Windows 日语 IME 输入会误发未完成文本
在 Windows 11 桌面端中，按 Enter 确认日文汉字转换时会直接发送消息，导致“もし”等尚未完成的片段被提交。该问题需要区分**IME composition 与消息提交事件**，对中日韩输入法用户影响较大。  
[GitHub Issue #113046](https://github.com/anthropics/claude-code/issues/113046)

### 9. Desktop 固定字体列表无法使用 Consolas Nerd Font
用户希望 Desktop 的聊天、侧边栏、菜单及等宽文本区域支持任意系统字体，而不仅是内置预设。该请求获得 **7 条评论、14 个点赞**，体现了开发者对**终端字体一致性与可定制 UI** 的明确需求。  
[GitHub Issue #98801](https://github.com/anthropics/claude-code/issues/98801)

### 10. 终端窗口标题配置需求长期受到关注
用户希望能够配置 Claude Code 的终端窗口标题，并支持自定义标题模板或动态信息。该功能请求获得 **37 条评论、49 个点赞**，是本次数据中讨论量和认可度最高的 Issue。  
[GitHub Issue #7229](https://github.com/anthropics/claude-code/issues/7229)

---

## 重要 PR 进展

> 过去 24 小时仅更新了 **1 个 Pull Request**，没有足够的数据列出 10 个重要 PR。

### 修复 `markStale` 的提前返回，并为重复 Issue 自动关闭脚本增加调试开关
该 PR 修复了 `scripts/sweep.ts` 中 `markStale()` 的提前 `return` 逻辑问题，并改善 `scripts/auto-close-duplicates.ts` 的日志可观测性，新增 `--debug` 参数。其价值主要在于提高 Issue 维护流程的可靠性，并便于定位批量标记和自动关闭过程中的异常。  
[GitHub PR #65344](https://github.com/anthropics/claude-code/pull/65344)

---

## 功能需求趋势

### 1. 会话管理与任务状态可视化
社区希望在 Desktop、Cowork、Web 和 Remote Control 之间提供更可靠的会话状态、排序和完成通知，避免后台任务仍在执行却被标记为完成。相关需求包括：

- 按最近活动或创建时间排序聊天；
- 为置顶会话提供统一排序及重置；
- 准确显示等待回答、权限审批和运行中的 Agent；
- 根据任务进展自动更新会话标题，便于 `/resume` 搜索。  
[#102690](https://github.com/anthropics/claude-code/issues/102690) · [#75511](https://github.com/anthropics/claude-code/issues/75511) · [#87723](https://github.com/anthropics/claude-code/issues/87723) · [#113073](https://github.com/anthropics/claude-code/issues/113073)

### 2. 更强的权限提示与破坏性操作防护
Auto Mode 的命令分类、Read-first 保护及会话启动审批成为安全焦点。社区期待：

- 对 `git reset --hard`、递归删除等高危操作进行跨行解析；
- 对脚本执行、文件覆盖及项目目录删除提供可靠确认；
- 权限模式在不同 Desktop 启动流程中保持一致；
- 允许用户配置更细粒度的目录访问和策略。  
[#112961](https://github.com/anthropics/claude-code/issues/112961) · [#97881](https://github.com/anthropics/claude-code/issues/97881) · [#96852](https://github.com/anthropics/claude-code/issues/96852) · [#103832](https://github.com/anthropics/claude-code/issues/103832)

### 3. Cowork 与远程文件工作流稳定性
Windows Cowork 的文件暂存失败暴露了远程文件上传链路中的尺寸阈值和异常处理问题。社区还关注项目聊天管理、账户记忆开关，以及聊天在项目和协调器之间的迁移能力。  
[#110676](https://github.com/anthropics/claude-code/issues/110676) · [#112801](https://github.com/anthropics/claude-code/issues/112801)

### 4. 桌面端高度可定制
高频需求包括自定义系统字体、侧边栏组织方式，以及可按优先级调整的多 Agent 分屏布局。整体诉求是让 Claude Code 更贴近终端用户熟悉的字体、窗口和工作区管理方式。  
[#98801](https://github.com/anthropics/claude-code/issues/98801) · [#111642](https://github.com/anthropics/claude-code/issues/111642) · [#113061](https://github.com/anthropics/claude-code/issues/113061)

### 5. TUI 效率与内容操作
社区希望支持：

- 自定义终端标题；
- 复制选中文本为 Markdown，而不只是复制整条消息；
- 将范围外发现记录为后续任务，并在完成当前目标后停止扩展范围。  
[#7229](https://github.com/anthropics/claude-code/issues/7229) · [#105950](https://github.com/anthropics/claude-code/issues/105950) · [#112120](https://github.com/anthropics/claude-code/issues/112120)

### 6. IDE 与扩展生态稳定性
VS Code 扩展出现“展开一个 thinking block 却展开全部”的交互回归；插件市场安装的 MCP bundle 也存在 `user_config` 未提示的问题。社区期待 IDE 与插件行为保持一致，并减少配置遗漏。  
[#113076](https://github.com/anthropics/claude-code/issues/113076) · [#95683](https://github.com/anthropics/claude-code/issues/95683)

### 7. 外部连接器可靠性
Google Docs 专用读取接口不可用，而 Drive 接口正常，表明用户希望连接器在权限检查、文档发现和错误提示方面提供更一致、可诊断的行为。  
[#112682](https://github.com/anthropics/claude-code/issues/112682)

### 8. 模型行为与国际化稳定性
社区还报告英文会话中模型意外切换为西班牙语，以及 RPG 私有改编规则在会话中途无提示变化。相关诉求是提升语言保持能力，并确保规则与行为在会话中途稳定、可追踪。  
[#112776](https://github.com/anthropics/claude-code/issues/112776) · [#113019](https://github.com/anthropics/claude-code/issues/113019)

---

## 开发者关注点

### 数据安全与权限模型是首要风险
当前反馈集中在“危险操作未确认便执行”“Read-first 保护缺失”“Bypass 模式仍重复审批”以及 FUSE 文件系统触发 Safeguard 等问题。建议开发者在使用 Auto Mode 时：

- 对工作区启用版本控制并保留未提交改动；
- 避免在项目根目录运行来源不明的自动化脚本；
- 对删除、重置和批量覆盖命令设置独立审批；
- 在远程或 Cowork 环境中限制文件大小和可访问目录。  
[#112961](https://github.com/anthropics/claude-code/issues/112961) · [#96852](https://github.com/anthropics/claude-code/issues/96852) · [#97881](https://github.com/anthropics/claude-code/issues/97881) · [#113074](https://github.com/anthropics/claude-code/issues/113074)

### Desktop 与远程会话的状态一致性不足
会话完成状态、后台任务、Remote Control 列表、插件 UI 以及审批卡片之间存在不同步现象。对团队而言，这比单纯界面问题更严重，因为它可能造成“仍在执行却显示完成”或“已经授权却反复要求授权”的误判。  
[#102690](https://github.com/anthropics/claude-code/issues/102690) · [#113004](https://github.com/anthropics/claude-code/issues/113004) · [#101256](https://github.com/anthropics/claude-code/issues/101256) · [#113075](https://github.com/anthropics/claude-code/issues/113075)

### Windows 桌面体验仍是短板
Windows 用户集中反馈了 Cowork 文件上传失败、日语 IME 误发消息、Desktop 权限模式配置变化，以及账户额度异常等问题，表明 Windows 版在文件传输、输入法事件处理和会话管理方面仍需加强。  
[#110676](https://github.com/anthropics/claude-code/issues/110676) · [#113046](https://github.com/anthropics/claude-code/issues/113046) · [#112801](https://github.com/anthropics/claude-code/issues/112801)

### 成本与额度透明度需要提升
有用户报告在本地 Token 记录不变的情况下，周额度消耗从 30% 上升到 88%，相同 Token 量在一天内对应了明显不同的额度点数。该现象尚无明确复现证据，但值得官方核查计费维度、模型价格变化和额度展示逻辑。  
[#111593](https://github.com/anthropics/claude-code/issues/111593) · [#111743](https://github.com/anthropics/claude-code/issues/111743)

### 可恢复性比单纯自动化更重要
社区对会话标题、历史搜索、排序、聊天迁移和 out-of-scope follow-up 的需求，本质上是在改善长周期任务的**可追踪性与可恢复性**。开发者更希望 Claude 在完成目标后明确收敛，同时将附带发现结构化记录，而不是持续扩大任务范围。  
[#113073](https://github.com/anthropics/claude-code/issues/113073) · [#112120](https://github.com/anthropics/claude-code/issues/112120) · [#75511](https://github.com/anthropics/claude-code/issues/75511)

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：2026-11-30**  
**数据范围：github.com/openai/codex 过去 24 小时更新**

## 今日速览

过去 24 小时没有新的正式 Release，社区焦点集中在 **Windows 桌面端回归、会话与沙箱稳定性、Computer Use 性能**。同时，GPT-6.2 SOL 的行为退化、限流与容量错误引发较多讨论；工程侧则有 30 个 PR 完成更新，重点覆盖 TUI 配置、会话存储、MCP 安全边界与托管代理唤醒。

---

## 社区热点 Issues

### 1. Windows 新会话丢失权限及执行位置选择器，Max 推理档位消失
[#62943](https://github.com/openai/codex/issues/62943) · **46 条评论 / 22 👍**

11 月 21 日更新后，Windows 用户新建会话时无法选择权限和执行位置，同时 Max reasoning effort 选项消失。这是高热度的更新回归问题，直接影响 ChatGPT Work/Codex 桌面端的权限可见性和模型配置能力。

### 2. 用户呼吁保留 Plus 订阅的 ChatGPT High 与 Codex/Work 权益
[#58530](https://github.com/openai/codex/issues/58530) · **63 条评论 / 98 👍**

社区希望 2026 年 12 月调整使用限额时，继续保留 Plus 订阅的 ChatGPT High、Codex 和 Work 访问能力。该议题获得当日最高点赞数，反映用户对套餐权益、额度和付费价值稳定性的高度关注。

### 3. Windows 沙箱忽略已启用网络访问
[#53278](https://github.com/openai/codex/issues/53278) · **33 条评论 / 6 👍**

Codex Desktop 虽显示已启用网络访问，但实际仍以 `networkAccess=false` 运行。对于需要拉取依赖、调用 API 或使用联网工具的 Windows 工作流，该问题会形成明显阻碍，也是近期 Windows 沙箱问题中的代表性案例。

### 4. macOS VM 更新后消息被安全检查拦截
[#51667](https://github.com/openai/codex/issues/51667) · **19 条评论 / 7 👍**

Codex App 26.1002.52244 在 macOS 虚拟环境中出现消息无法发送的问题，疑似更新后认证或安全检查链路异常。问题可能影响 VM、CI 和远程开发环境中的自动化使用。

### 5. macOS 因虚拟显示器变化触发崩溃
[#63249](https://github.com/openai/codex/issues/63249) · **18 条评论 / 4 👍**

ChatGPT Desktop 在 `CFUUIDCreateString` 附近崩溃，触发点与 Screens 等虚拟显示器的切换有关。虽然影响范围可能集中于使用虚拟显示器的用户，但对多屏、远程桌面和虚拟机场景具有较高排查价值。

### 6. Windows 第二条消息无限挂起
[#47855](https://github.com/openai/codex/issues/47855) · **17 条评论 / 0 👍**

Windows Codex Desktop 中，第一条消息能够正常完成，但第二条消息会持续停留在加载状态，且无法到达 app-server。这是严重的基础会话流故障，意味着当前版本的多轮交互可靠性不足。

### 7. Computer Use 退出后仍以约 56 FPS 占用 GPU
[#35659](https://github.com/openai/codex/issues/35659) · **16 条评论 / 0 👍**

Computer Use 会话结束后，ScreenCaptureKit 仍持续采集画面，导致 `WindowServer` CPU 占用约 50%–60%、GPU 占用约 59%。该问题直接关系长会话性能、发热和资源消耗，对频繁使用桌面自动化的用户尤其重要。

### 8. GPT-6.2 SOL 被指较 GPT-6.1 SOL 明显退化
[#62195](https://github.com/openai/codex/issues/62195) · **12 条评论 / 20 👍**

用户认为 GPT-6.2 SOL 在指令遵循、主动性及任务完成度上不如 GPT-6.1 SOL，尤其是在编码项目评估和 Computer Use 场景中。反馈得到较多赞同，也把模型质量讨论从“能力上限”推进到了“版本升级后的稳定性与回归”。

### 9. 模型容量不足伴随 HTTP 200 和约 300 秒重试
[#64598](https://github.com/openai/codex/issues/64598) · **7 条评论 / 1 👍**

请求先返回 HTTP 200，随后流被关闭并提示模型已满载，客户端约 300 秒后才重试；报告称六天内成功率仅 46%。问题不仅涉及容量管理，也暴露了流式错误协议和重试策略在客户端展示上的不透明。

### 10. VS Code 中 “Branch in new chat” 报执行配置加载失败
[#62927](https://github.com/openai/codex/issues/62927) · **11 条评论 / 9 👍**

Windows 11、VS Code 1.147.0 与 Codex 扩展 26.1117.41037 环境下，从已有回复创建分支会触发 `execution-config-loading`。该问题直接影响代码审查、尝试不同方案和保存对话上下文，是 IDE 集成中的高频工作流。

---

## 重要 PR 进展

> 下列 PR 均为过去 24 小时内更新的条目；数据中列表状态显示为 **CLOSED**，应理解为相关更新已关闭或合并，不宜进一步推定具体合并状态。

### 1. 唤醒处于休眠状态的托管根代理
[#64680](https://github.com/openai/codex/pull/64680)

当原生工具被禁用且收到注入的 agent mail 时，系统现在会在明文邮件持久化后安排邮箱唤醒，避免托管根代理长期保持 durable sleep 而无法响应。

### 2. 明确 Code Mode 工具结果格式默认值
[#64678](https://github.com/openai/codex/pull/64678)

将零值枚举成员重命名为 `TOOL_RESULT_FORMAT_JSON_OR_UNSPECIFIED`，并同步更新 Rust gRPC 接口。未指定格式时仍保留完整 JSON 值，减少默认行为歧义。

### 3. 允许本地 MCP HTTP Header Helper 接收指定环境变量
[#64672](https://github.com/openai/codex/pull/64672)

MCP HTTP Header Helper 仍运行在受限环境中，但可按需接收例如 `HTTPS_PROXY` 等主机环境变量，在保留隔离边界的同时满足代理配置需求。

### 4. 在 Cargo 安全检查中忽略 `RUSTSEC-2026-0620`
[#64659](https://github.com/openai/codex/pull/64659)

相关漏洞位于 `curve25519-dalek` 4.1.3 的 AVX-512 后端，要求 nightly Rust；Codex 发布构建使用 stable Rust。因此该公告被加入 `cargo audit` 和 `cargo deny` 忽略列表，并记录后续重新评估条件。

### 5. 使用模拟源验证 Guardian 网络审批
[#64653](https://github.com/openai/codex/pull/64653)

路由测试现在明确通过托管代理向模拟源发送请求，验证 Guardian 的审批结果确实决定目标请求能否送达，同时避免回环地址被 `NO_PROXY` 规则干扰。

### 6. 为线程存储增加仅元数据读取能力
[#64651](https://github.com/openai/codex/pull/64651)

新增 `ThreadStore::read_session_meta`，调用方无需加载完整 rollout 历史即可读取规范化的会话元数据，有助于降低大型会话的读取成本和内存占用。

### 7. 从配置层加载 TUI 客户端偏好
[#64650](https://github.com/openai/codex/pull/64650)

TUI 偏好改为由客户端配置层直接解析，不再从核心 `Config` 转换为 `LocalSettings`。这能避免启动和重载时掩盖配置来源与覆盖顺序问题。

### 8. 支持在配置重载后刷新 TUI 偏好
[#64645](https://github.com/openai/codex/pull/64645)

TUI 会在有效配置层变化后重新加载 `LocalSettings`，并保留当前 transcript 与 alternate-screen 模式，改善配置热更新和目录信任状态变化后的行为一致性。

### 9. 启动阶段完整传递本地 TUI 设置
[#64643](https://github.com/openai/codex/pull/64643)

本地 TUI 设置会贯穿启动草稿、引导流程、会话选择器和应用启动阶段；恢复、fork、取消选择器及配置重载后也会刷新，减少偏好设置丢失。

### 10. 修复 TUI Git Diff 遗漏未跟踪文件
[#64616](https://github.com/openai/codex/pull/64616)

TUI 改用 NUL 分隔路径读取 `git ls-files`，可正确显示被 Git 引用、名称带首尾空格，或在文件枚举与比较之间发生变化的未跟踪文件。

---

## 功能需求趋势

### 1. 套餐权益与额度可预测性
社区不仅关注单次调用限额，也关注不同订阅层级能否持续使用 High、Codex、Work，以及模型满载时的重试等待时间和错误透明度。相关讨论集中在 [#58530](https://github.com/openai/codex/issues/58530)、[#64598](https://github.com/openai/codex/issues/64598)、[#49214](https://github.com/openai/codex/issues/49214)。

### 2. Windows 桌面端稳定性
新会话权限缺失、第二条消息挂起、网络权限失效、沙箱后端拒绝配置，以及 Computer Use 权限问题集中出现，表明 Windows 版目前仍缺少跨版本、跨模块的稳定交付。代表问题包括 [#62943](https://github.com/openai/codex/issues/62943)、[#47855](https://github.com/openai/codex/issues/47855)、[#53278](https://github.com/openai/codex/issues/53278)、[#60648](https://github.com/openai/codex/issues/60648)。

### 3. 会话生命周期与状态一致性
用户需要分支会话、恢复会话、保存记录及可靠地查看 turn 状态。当前问题包括 VS Code 分支失败、重复导出失败，以及 turn 尚在启动或结束时被错误标记为 `interrupted`。相关条目：[#62927](https://github.com/openai/codex/issues/62927)、[#64363](https://github.com/openai/codex/issues/64363)、[#64684](https://github.com/openai/codex/issues/64684)。

### 4. Computer Use 可靠性与资源治理
社区同时关注首帧超时、权限被拒、旧 UUID 快照、浏览器不可用及屏幕采集未释放。需求已经从“能否执行”扩展到生命周期管理、权限诊断和后台资源回收。代表问题：[#59724](https://github.com/openai/codex/issues/59724)、[#63642](https://github.com/openai/codex/issues/63642)、[#64115](https://github.com/openai/codex/issues/64115)、[#35659](https://github.com/openai/codex/issues/35659)。

### 5. IDE 与编辑器集成
VS Code 分支、GoLand 文件引用定位、本地文件默认打开方式及侧边栏技能入口，都是开发者在日常编码流程中的直接触点。社区期望 IDE 集成不仅可用，还应保留行号、外部编辑器跳转、技能发现和默认应用行为。相关条目：[#62927](https://github.com/openai/codex/issues/62927)、[#37361](https://github.com/openai/codex/issues/37361)、[#62732](https://github.com/openai/codex/issues/62732)、[#63306](https://github.com/openai/codex/issues/63306)。

### 6. 模型质量与可解释的升级策略
GPT-6.2 SOL 的指令遵循和任务完成度受到质疑，社区开始要求模型升级提供更稳定的回归保障，而不只是比较基准分数。相关反馈：[#62195](https://github.com/openai/codex/issues/62195)。

### 7. 扩展与插件生态
Skills 未出现在 `/` 菜单、插件图标无法刷新，以及插件发现和缓存效率等 PR，显示插件生态正进入“发现、加载、展示、缓存一致性”的精细化阶段。相关条目：[#63306](https://github.com/openai/codex/issues/63306)、[#52638](https://github.com/openai/codex/issues/52638)、[#31201](https://github.com/openai/codex/pull/31201)。

### 8. 搜索、导航与本地文件体验
全局搜索 404、远程项目名称显示错误、文件引用跳转异常及 CLI 文件链接无法交给默认应用，说明代码导航、搜索和本地文件处理仍是高频摩擦点。相关条目：[#64114](https://github.com/openai/codex/issues/64114)、[#36754](https://github.com/openai/codex/issues/36754)、[#37361](https://github.com/openai/codex/issues/37361)、[#62732](https://github.com/openai/codex/issues/62732)。

---

## 开发者关注点

- **Windows 是当前最高风险平台**：权限配置、网络开关、沙箱初始化和会话流转均出现问题，且多为更新后回归。建议开发者记录桌面端版本、`codex doctor` 输出、沙箱模式与最小复现步骤。
- **多轮会话可靠性比单次响应更重要**：第二条消息挂起和分支失败会直接阻断开发工作流，也会让自动化脚本难以可靠运行。
- **Computer Use 需要可观察的资源生命周期**：除了执行成功率，用户开始关注 FPS、GPU/CPU 占用、后台流关闭和会话重启后的旧状态清理。
- **限流与容量错误需要更清晰的可观测性**：HTTP 200 后断流、约 300 秒重试以及“usage limit reached”与剩余额度不一致，容易导致客户端误判。
- **升级模型必须验证真实任务表现**：社区更看重指令遵循、主动推进和最终完成率，而非单一能力声明。
- **安全检查需要兼顾授权开发场景**：网络安全与编译器开发中的误拦截反馈较多，安全提示应帮助用户区分恶意请求和合法的防御性工作。相关讨论：[#58184](https://github.com/openai/codex/issues/58184)、[#46377](https://github.com/openai/codex/issues/46377)。
- **配置文件与插件发现应遵循可预测的一致性模型**：TUI 偏好、技能菜单、插件图标及缓存行为都要求配置加载、运行时刷新和 UI 展示保持一致。
- **社区安全方向同步加强**：PR 开始限制向直接 MCP 服务暴露 Codex 的 turn、thread、workspace、plugin 和 trace 上下文，说明 MCP 集成正从功能扩展转向信任边界治理：[#31328](https://github.com/openai/codex/pull/31328)。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期：2026-11-30**  
**数据范围：github.com/google-gemini/gemini-cli 过去 24 小时更新**

## 1. 今日速览

- 今日无新版本发布；社区讨论高度集中在 **Agent、Subagent 与 Browser Agent 的稳定性**，尤其是子代理异常终止却被误报为成功、Generalist Agent 卡死及 Wayland 环境兼容问题。
- 合并修复持续覆盖 **CLI/MCP 协议兼容性、安全审批、序列化、任务调度和依赖升级**；其中 `stream-json` 错误状态、MCP 协议头传递和 YOLO 模式下的安全检查最值得开发者关注。
- 社区正在推动 Gemini CLI 从“对话式编码助手”向更完整的 **Agent 工程平台**演进，需求集中于可靠生命周期管理、上下文与 Token 控制、可观测性、后台任务和安全沙箱。

---

## 3. 社区热点 Issues

### 1. Subagent 达到 MAX_TURNS 后仍被报告为成功

- **Issue：** [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)
- `codebase_investigator` 在达到最大轮数、实际未完成分析时，仍返回 `status: "success"` 和 `Termination Reason: "GOAL"`。
- 这会直接破坏上层 Agent 的完成判定、错误恢复和任务编排，可能导致错误结果被继续消费。
- 以 **14 条评论**成为今日最热 Issue，反映出终止状态语义与子代理恢复机制是当前 P1 焦点。

### 2. Generalist Agent 在简单任务中无限挂起

- **Issue：** [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)
- 即使只是创建文件夹，Generalist Agent 也可能持续卡住超过一小时；禁用子代理后问题消失。
- 该问题直接影响自动化任务和 CI 场景，可能导致会话无法自动收敛。
- 获得 **8 条评论、8 个赞**，是今日社区认可度最高的稳定性问题之一。

### 3. Browser Agent 忽略 `settings.json` 覆盖配置

- **Issue：** [#22267](https://github.com/google-gemini/gemini-cli/issues/22267)
- Browser Agent 初始化时虽然合并了全局和项目级设置，但运行阶段没有完整应用 `maxTurns` 等覆盖项。
- 配置“看似生效但实际无效”会削弱用户对资源上限和自动审批策略的控制。
- **5 条评论**，且已标记为需要重新测试，属于浏览器代理配置链路的重要 P2 问题。

### 4. 工具数量过多触发 400 错误

- **Issue：** [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)
- 当可用工具数量过大时，Gemini CLI 会收到服务端 400 错误；摘要中的阈值描述存在“超过 400 个工具”与标题“> 128 tools”的不一致，仍需确认准确限制。
- 根因可能涉及工具 Schema 总量、请求大小或服务端工具数量上限，而不仅是简单的数量控制。
- 获得 **3 条评论**，说明自定义工具、MCP 工具和扩展叠加后的可扩展性问题已引起关注。

### 5. Wayland 环境下 Browser Subagent 失败

- **Issue：** [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)
- Browser Subagent 在 Wayland 环境中无法正常工作，界面最终显示完成，但实际浏览任务失败。
- 浏览器自动化对 Linux GUI 环境依赖较强，Wayland、X11、WSLg 之间的差异会持续制造兼容性问题。
- 获得 **4 条评论、1 个赞**，与 WSL2 图片粘贴修复 PR 一起表明 Linux 桌面支持仍是活跃方向。

### 6. 自定义 Skill 和 Subagent 缺乏自动发现与主动使用

- **Issue：** [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)
- 用户反馈 Gemini 在任务明显适合某个 Skill 或 Subagent 时，仍不会主动调用，除非明确提示。
- 该问题会削弱自定义扩展的实际价值，并造成主 Agent 消耗更多轮次和 Token。
- **7 条评论**，表明“如何让模型正确选择工具和子代理”已成为核心体验问题。

### 7. 子代理在文件符号链接下无法被发现

- **Issue：** [#20079](https://github.com/google-gemini/gemini-cli/issues/20079)
- `~/.gemini/agents/filename.md` 为符号链接时，CLI 不会将其识别为 Agent。
- 符号链接常用于集中管理 Agent 配置，该限制会影响团队共享配置和自定义开发环境。
- **5 条评论**，是 Agent 插件发现机制中一个边界清晰、可快速修复的问题。

### 8. 缺少 AST 感知的文件读取、搜索和代码库映射

- **Issue：** [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)
- 该 Epic 评估 AST 工具能否精确读取函数边界、减少无关 Token，并提升代码库导航质量。
- 相关工作已拆分为代码库映射、搜索和文件读取等子议题，候选方案包括 `tilth`、`glyph` 和 AST Grep。
- **7 条评论**，是今日需求侧最明确的技术演进路线之一。

### 9. 模型频繁在随机目录生成临时脚本

- **Issue：** [#23571](https://github.com/google-gemini/gemini-cli/issues/23571)
- 当文件工具受到限制而只开放 Shell 时，模型会在多个目录中创建编辑脚本，增加工作区清理成本。
- 问题体现了工具限制与模型行为之间的耦合：简单“禁用某工具”可能把行为推向更不透明的 Shell 操作。
- **3 条评论、1 个赞**，与沙箱和命令意图路由需求直接相关。

### 10. `/bug` 报告缺少子代理内部上下文

- **Issue：** [#21763](https://github.com/google-gemini/gemini-cli/issues/21763)
- 当前 Bug 报告主要包含主会话，无法反映子代理内部发生了什么，导致复杂 Agent 故障难以复现和定位。
- 缺乏子代理轨迹、终止原因和工具调用记录，会显著提高线上问题排查成本。
- 获得 **2 条评论**；与 `/chat share` 支持子代理轨迹的需求共同推动 Agent 可观测性建设。

---

## 4. 重要 PR 进展

### 1. `stream-json` 正确报告 Shell 命令失败状态

- **PR：** [#30521](https://github.com/google-gemini/gemini-cli/pull/30521)
- 修复 Headless `--output-format stream-json` 模式下，`run_shell_command` 返回非零退出码时仍被标记为 `success` 的问题。
- 新实现会携带错误对象和退出码，便于自动化系统正确判断任务成败。
- 对 CI、Agent 编排和流式消费方意义重大。

### 2. MCP 合规传输层转发协议版本与会话 ID

- **PR：** [#30504](https://github.com/google-gemini/gemini-cli/pull/30504)
- 修复 `McpComplianceTransport` 未转发 `setProtocolVersion` 和 `sessionId` 的问题。
- 后续请求此前可能缺少 `MCP-Protocol-Version` 头，影响无状态 MCP 服务兼容性。
- 属于 MCP 互操作性和协议一致性的关键修复。

### 3. YOLO 模式下正确执行污染与构建文件安全检查

- **PR：** [#30552](https://github.com/google-gemini/gemini-cli/pull/30552)
- 修复受信 YOLO 模式未完整传递给 taint 和 build-file 检查逻辑的问题。
- 在用户明确授权自动执行时，安全机制应保持一致而不能意外阻断。
- 兼顾自动化效率与安全策略一致性，优先级较高。

### 4. `safeJsonStringify` 保留共享但非循环引用

- **PR：** [#30551](https://github.com/google-gemini/gemini-cli/pull/30551)
- 修复全局 `WeakSet` 未在回溯时移除对象，导致共享引用被误判为循环引用的问题。
- 该问题可能影响 OpenTelemetry 指标数据、共享 histogram 边界及其他企业级可观测性链路。
- 修复规模不大，但对遥测数据完整性影响较大。

### 5. 嵌入式 MCP 文本资源保留 URI 与 MIME 类型

- **PR：** [#30550](https://github.com/google-gemini/gemini-cli/pull/30550)
- `transformResourceBlock` 不再丢弃 `resource.uri` 和 `resource.mimeType`，并会在内容前附加轻量来源信息。
- 来源信息有助于模型区分不同资源、验证内容类型，并减少混淆或提示注入风险。
- 进一步完善 MCP 内容可信边界。

### 6. 修复 ACP + Sandbox 模式下客户端挂起

- **PR：** [#30400](https://github.com/google-gemini/gemini-cli/pull/30400)
- 在进入沙箱前跳过 ACP 模式下的预读取 stdin，避免客户端发送 `initialize` 请求后 CLI 无响应。
- 该问题直接影响 ACP 客户端与 Gemini CLI 在沙箱环境中的集成。
- 对 IDE 或自动化代理接入尤其重要。

### 7. A2A Server 正确处理调度拒绝

- **PR：** [#30405](https://github.com/google-gemini/gemini-cli/pull/30405)
- `scheduler.schedule()` 在 fire-and-forget 调用中可能拒绝，但此前未处理 Promise rejection，最终可导致整个 A2A Server 退出。
- PR 为拒绝路径增加处理，避免单个任务失败拖垮所有并行任务。
- 对多 Agent 服务可靠性和故障隔离十分关键。

### 8. Checkpoint 名称仅移除末尾 `.json`

- **PR：** [#30404](https://github.com/google-gemini/gemini-cli/pull/30404)
- 旧逻辑会移除文件名中所有 `.json` 字样，导致 `package.json` 等文件对应的 checkpoint 无法恢复。
- 修复后只处理真正的末尾 `.json` 后缀。
- 虽是小问题，但直接影响 `/restore` 的可靠性。

### 9. MCP 工具刷新时保留配置的超时时间

- **PR：** [#30401](https://github.com/google-gemini/gemini-cli/pull/30401)
- MCP 服务发送 `tools/list_changed` 后，CLI 刷新工具列表时可能丢失用户配置的超时时间。
- 修复后，刷新和验证重试均能沿用既有 MCP Server timeout。
- 可减少刷新期间无限等待和配置不一致问题。

### 10. 媒体 Token 统计请求支持随对话轮次取消

- **PR：** [#30533](https://github.com/google-gemini/gemini-cli/pull/30533)
- 用户取消当前轮次时，现在会同步取消媒体 Token 计数请求。
- 这使 CLI 能更快停止进入模型生成阶段，并减少无效后台工作。
- 对包含图片、音频或视频的交互尤其有价值。

---

## 5. 功能需求趋势

### 1. Agent 生命周期与可靠终止

- 最高频方向是解决子代理卡死、达到轮数上限、异常退出和状态误报。
- 社区需要清晰区分 `GOAL`、`MAX_TURNS`、中断、失败与超时，并让上层编排能够可靠恢复。
- 相关 Issues：[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)、[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)、[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)

### 2. Browser Agent 的可靠性与跨平台支持

- 需求集中在配置继承、锁恢复、会话接管、Wayland 支持和设置覆盖。
- Browser Agent 已从“能够启动”进入“可持续、可恢复、可调试”的工程化阶段。
- 相关 Issues：[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)、[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)、[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)

### 3. AST 感知的代码理解与 Token 效率

- 社区希望用 AST 搜索和精确范围读取降低上下文噪声，减少无效轮次。
- 延伸需求包括“Tactful Extraction”式的分层代码发现，以及更高效的代码库映射。
- 相关 Issues：[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)、[#22747](https://github.com/google-gemini/gemini-cli/issues/22747)、[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)

### 4. Subagent 发现、调度与并行协作

- 需求包括符号链接 Agent、后台运行、共享内存、并行协作以及通过 `settings.json` 发现 Agent。
- 社区还希望主 Agent 能主动、正确地选择 Skill 和 Subagent，而不是完全依赖用户提示。
- 相关 Issues：[#20079](https://github.com/google-gemini/gemini-cli/issues/20079)、[#22741](https://github.com/google-gemini/gemini-cli/issues/22741)、[#18287](https://github.com/google-gemini/gemini-cli/issues/18287)、[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)

### 5. 工具数量扩展与上下文控制

- 超过大量工具时出现 400 错误，说明 MCP、扩展和自定义工具的组合已触及扩展瓶颈。
- 社区同时关注按任务筛选工具、持久化任务清单、减少上下文腐化和降低每轮 Token 基线。
- 相关 Issues：[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)、[#18836](https://github.com/google-gemini/gemini-cli/issues/18836)、[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)

### 6. 安全沙箱与破坏性操作约束

- 社区希望保留模型擅长的 Shell 链式操作，同时引入零依赖 OS 沙箱和执行后意图路由。
- 对 `git reset --hard`、数据库修改等高风险操作，应优先提供更安全的替代方案或二次确认。
- 相关 Issues：[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)、[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)

### 7. Agent 可观测性与评测

- `/bug` 需要包含子代理上下文，`/chat share` 需要支持查看和分享子代理轨迹。
- 社区还希望通过示例 Agent、行为 Eval 和自描述能力，降低扩展使用与调试门槛。
- 相关 Issues：[#21763](https://github.com/google-gemini/gemini-cli/issues/21763)、[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)、[#18283](https://github.com/google-gemini/gemini-cli/issues/18283)

---

## 6. 开发者关注点

1. **状态必须可信**：达到最大轮数、失败或中断的 Subagent 不应显示成功；自动化系统尤其依赖准确的退出码、终止原因和错误对象。
2. **Agent 不能无限挂起**：Generalist、Browser Agent、交互式 CLI 提示符和后台进程都需要超时、取消与可靠恢复机制。
3. **配置必须真正生效**：`settings.json` 中的 `maxTurns`、MCP timeout、YOLO 模式及全局/项目覆盖项应贯穿初始化和运行阶段。
4. **上下文与 Token 成本持续受到关注**：AST 精确读取、按任务裁剪工具、持久化任务跟踪和减少临时脚本，均指向同一目标——让 Agent 用更少轮次完成工作。
5. **安全与效率需要平衡**：用户希望在受信自动化模式下顺畅执行，同时避免破坏性 Git/数据库命令、越界写入及不受控 Shell 行为。
6. **跨平台环境仍是高频故障源**：Wayland、WSL2、ACP + Sandbox 和 MCP 无状态服务之间的组合问题值得优先验证。
7. **扩展生态需要更强治理**：大量工具可能导致请求失败，错误文档中的 `excludeTools` 匹配方式又可能让扩展作者误以为限制已生效，说明配置行为与文档必须保持一致。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期：2026-11-30**

## 今日速览

过去 24 小时无新版本发布，也无更新的 Pull Request；社区讨论集中在 **MCP 连接的稳定性、OAuth 认证、上下文膨胀和会话生命周期管理**。其中多个高频 Issue 指向同一组底层问题：MCP 配置在启动、重载或策略刷新过程中被错误移除，OAuth 凭据未正确挂载或刷新，进而导致工具不可用、提示排队甚至 CLI 失效。

---

## 社区热点 Issues

### 1. Drive MCP OAuth 完成后仍缺少认证凭据
[#3838](https://github.com/github/copilot-cli/issues/3838) · **Open** · 13 条评论

Drive MCP 已成功完成浏览器 OAuth 并生成本地缓存，但实际工具请求仍未携带认证信息。该问题直接暴露了“认证成功”和“凭据正确注入请求”之间的断层，对企业 MCP、插件及云服务集成影响较大。

### 2. 进程级认证令牌停止刷新，提示全部失败
[#4929](https://github.com/github/copilot-cli/issues/4929) · **Closed** · 15 条评论

长时间运行的 CLI 进程可能永久失去认证状态；普通提示和 `/ask` 均返回授权错误，进程内 `/login` 也无法恢复，必须重启并恢复会话。长时间自动化与后台代理场景对此尤其敏感。

### 3. MCP 与插件占满 73% 上下文，首次消息即触发压缩
[#3539](https://github.com/github/copilot-cli/issues/3539) · **Closed** · 7 条评论、3 个赞

配置约 10 个 MCP 服务和插件后，System/Tools 定义消耗 **146k/200k tokens**，新会话在用户发送首条消息前便开始自动压缩。它反映出的并非单一故障，而是工具数量增长与上下文预算之间缺少有效治理。

### 4. 企业策略刷新破坏 IDE MCP 重载及 `/allow-all`
[#4847](https://github.com/github/copilot-cli/issues/4847) · **Closed** · 6 条评论、4 个赞

托管设置的自动刷新可能与 IDE 动态提供的 MCP 服务发生竞争，重载失败后还会禁用 `/allow-all`。该问题横跨企业策略、权限控制和 IDE 集成，且可由后台策略更新在运行中触发。

### 5. Atlassian MCP OAuth 回调端口不匹配
[#4795](https://github.com/github/copilot-cli/issues/4795) · **Closed** · 5 条评论、9 个赞

Atlassian 授权服务注册了固定回调端口 `33418`，但 CLI 实际使用随机端口，导致回调 URL 被拒绝。该 Issue 获得较高社区认可，说明 OAuth 回调兼容性仍是第三方 MCP 接入的现实阻碍。

### 6. macOS 上多个 Entra MCP 并发登录冲突
[#5250](https://github.com/github/copilot-cli/issues/5250) · **Closed** · 5 条评论

两个使用 Entra 保护的远程 MCP 服务同时启动时，会出现“sign-in is already in progress”，且被拒绝的缓存令牌无法恢复。该问题表明原生账户代理在并发登录、令牌缓存和失败恢复方面仍存在竞争条件。

### 7. 托管策略解析失败导致 MCP 服务整体被移除
[#4602](https://github.com/github/copilot-cli/issues/4602) · **Closed** · 4 条评论

当托管设置服务短暂不可用时，策略解析采取 fail-closed 行为，继而移除 MCP 服务，并让 `store_memory` 在整个会话中失效。该 Issue 揭示了网络波动被放大为代理能力永久降级的风险。

### 8. MCP 服务启动连接不完整，后续重载还会销毁活动句柄
[#4598](https://github.com/github/copilot-cli/issues/4598) · **Closed** · 3 条评论

用户配置了 18 个 MCP 服务，但启动时通常只连接其中 3 个，且系统不会持续重试；重载还可能使已连接服务在会话中途消失。这是连接调度、重试策略和句柄生命周期共同作用下的系统性故障。

### 9. 后台子代理在工具活动结束后仍无限运行
[#4850](https://github.com/github/copilot-cli/issues/4850) · **Open** · 3 条评论

后台审查子代理在完成 100 次工具调用后仍保持“运行中”，持续超过 15 分钟且未返回结果。其父会话无法可靠地等待、取消或恢复该任务，反映出后台代理缺少明确的终止条件和状态机。

### 10. 添加的 MCP 配置在启动协调阶段被移除
[#4636](https://github.com/github/copilot-cli/issues/4636) · **Closed** · 3 条评论

通过 `--additional-mcp-config` 注入的服务在初次发现并连接后，会被第二次启动协调流程删除，并触发 `session.mcp_server_removed`。这表明多来源 MCP 配置缺少稳定的优先级和合并语义。

### 11. Windows 剪贴板复制静默失效
[#3622](https://github.com/github/copilot-cli/issues/3622) · **Closed** · 6 条评论、4 个赞

Windows 上复制代理输出时，界面未报错，但剪贴板仍保留旧内容；该行为在 `1.0.48` 中正常。静默失败会降低用户对本地操作结果可信度，回归测试尤其值得关注。

### 12. MCP OAuth 并发刷新会取消正在执行的工具调用
[#4472](https://github.com/github/copilot-cli/issues/4472) · **Closed** · 2 条评论

同一 OAuth MCP 服务并发执行多个工具调用且令牌过期时，每个调用都会独立刷新令牌并创建新的 `rmcp` 服务实例，导致进行中的调用因 transport 关闭而失败。正确实现应是按服务共享并互斥令牌刷新。

---

## 重要 PR 进展

过去 24 小时内**没有更新的 Pull Request**，因此暂无可列出的重要 PR。

---

## 功能需求趋势

### 1. MCP 生命周期与配置治理
社区最强烈关注 MCP 服务从启动、认证、连接、重载到销毁的完整生命周期，包括：

- `--additional-mcp-config` 与常规配置的稳定合并；
- 启动时连接失败后的有限重试；
- `/clear`、`/restart` 后重新建立 MCP 集成；
- 避免重载销毁活动连接；
- 企业策略刷新失败时保留可用服务。

相关 Issues：  
[#4636](https://github.com/github/copilot-cli/issues/4636)、[#4598](https://github.com/github/copilot-cli/issues/4598)、[#4772](https://github.com/github/copilot-cli/issues/4772)、[#4602](https://github.com/github/copilot-cli/issues/4602)、[#4847](https://github.com/github/copilot-cli/issues/4847)

### 2. OAuth 与企业身份认证可靠性
需求重点已从“能否打开登录页面”转向完整认证闭环：

- 刷新后的令牌必须真正附加到 MCP 请求；
- 支持不同 OAuth 授权服务器元数据与 grant type；
- 正确处理固定回调端口、带路径的 issuer URL及 Entra ID scope；
- 修复 macOS Keychain 和并发登录；
- 防止令牌刷新期间取消并发工具调用。

相关 Issues：  
[#3838](https://github.com/github/copilot-cli/issues/3838)、[#4929](https://github.com/github/copilot-cli/issues/4929)、[#5250](https://github.com/github/copilot-cli/issues/5250)、[#4582](https://github.com/github/copilot-cli/issues/4582)、[#4662](https://github.com/github/copilot-cli/issues/4662)、[#3982](https://github.com/github/copilot-cli/issues/3982)、[#4795](https://github.com/github/copilot-cli/issues/4795)、[#4472](https://github.com/github/copilot-cli/issues/4472)、[#5434](https://github.com/github/copilot-cli/issues/5434)

### 3. 上下文与工具 Schema 管理
多个 MCP 服务、插件及企业 allowlist 会显著扩大工具定义。社区期待更完善的上下文预算机制，包括按需加载、Schema 压缩、工具裁剪及更清晰的压缩提示，避免永久压缩循环。

相关 Issues：  
[#3539](https://github.com/github/copilot-cli/issues/3539)、[#3542](https://github.com/github/copilot-cli/issues/3542)

### 4. IDE 与桌面应用集成
VS Code/AgentHost、桌面应用和 CLI 间的状态同步问题突出，包括 IDE 动态 MCP、企业策略、认证状态及远程服务可用性。

相关 Issues：  
[#4847](https://github.com/github/copilot-cli/issues/4847)、[#4662](https://github.com/github/copilot-cli/issues/4662)、[#4957](https://github.com/github/copilot-cli/issues/4957)

### 5. 跨平台稳定性与输入工具可靠性
Windows 剪贴板、终端渲染、Linux glibc 兼容性及 macOS Keychain 都需要更稳定的错误反馈和回归保障。

相关 Issues：  
[#3622](https://github.com/github/copilot-cli/issues/3622)、[#5234](https://github.com/github/copilot-cli/issues/5234)、[#3296](https://github.com/github/copilot-cli/issues/3296)、[#3067](https://github.com/github/copilot-cli/issues/3067)

### 6. 后台代理与任务可观测性
后台子代理的挂起、超时、取消和结果回传需要明确的状态模型。用户在代理显示运行但无实际活动时，缺少可靠的诊断与恢复入口。

相关 Issue：  
[#4850](https://github.com/github/copilot-cli/issues/4850)

### 7. 本地化与可访问性
中文界面是明确的功能请求，获得较高社区认可，表明 Copilot 桌面应用及 CLI 集成需要正式的本地化支持。

相关 Issue：  
[#4407](https://github.com/github/copilot-cli/issues/4407)

---

## 开发者关注点

- **MCP 工具“已连接”不代表“可调用”**：连接状态、OAuth 成功、本地缓存生成与请求携带凭据之间缺少可靠的一致性保证。
- **重载与配置协调可能破坏现有连接**：启动阶段的二次 reconciliation、`/clear`、`/restart`、企业策略刷新及 MCP reload 之间缺少原子性和稳定优先级。
- **上下文窗口正成为扩展生态的瓶颈**：MCP 和插件越多，工具 Schema 越容易挤占用户会话空间，单纯提高上限无法解决延迟、成本和压缩质量问题。
- **认证故障需要自愈，而非要求重启**：社区重点期待令牌自动刷新、缓存恢复、并发刷新去重、失败重试及清晰诊断。
- **失败降级策略过于激进**：短暂网络波动或托管设置服务不可用，不应导致 MCP 与 `store_memory` 在整个会话中永久失效。
- **后台代理必须可终止、可恢复**：需要超时、最大空闲时间、显式取消、父会话结果回传及清晰的运行状态。
- **跨平台问题需要更早暴露**：Windows 剪贴板、WSL/Ubuntu glibc、macOS Keychain、终端转义码等问题会直接影响 CLI 的基本可用性。
- **工具参数协议仍需加强验证**：`anyOf` 参数被字符串化、Canvas JSON-RPC 参数损坏等问题说明 MCP 工具调用在序列化层需要更严格的 Schema 与回归测试。

相关 Issues：  
[#5208](https://github.com/github/copilot-cli/issues/5208)、[#5405](https://github.com/github/copilot-cli/issues/5405)、[#4721](https://github.com/github/copilot-cli/issues/4721)、[#4301](https://github.com/github/copilot-cli/issues/4301)、[#4678](https://github.com/github/copilot-cli/issues/4678)、[#5091](https://github.com/github/copilot-cli/issues/5091)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报

**日期：2026-11-30**

## 1. 今日速览

- **OpenCode v2.4.3 发布**：Desktop 端重点加入 Automations 管理入口，可查看跨服务器的定时及事件驱动任务，并暂停、恢复或删除自动化流程。
- 社区问题集中在 **会话卡死、模型响应延迟、MCP/插件稳定性、权限安全与 TUI 兼容性**；其中多个高热 Issue 已持续数周，说明这些问题对日常开发体验影响较大。
- 本日 PR 重点覆盖 **WebSocket 传输、Code Mode、MCP 重连、Shell 权限与长输出处理**，同时开始默认采用 models.dev 的推荐 API 路由。

---

## 2. 版本发布

### [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)

**Automations in Desktop**

Desktop 侧边栏和 Home 页面新增 **Automations** 入口，用于集中查看各服务器上的自动化任务，包括：

- 定时触发与事件驱动的自动化任务；
- 每次自动化唤醒的对应会话；
- 暂停、恢复及删除任务。

这使 Desktop 从单纯的交互客户端进一步向自动化任务控制台演进，也是本期最明确的产品方向。

---

## 3. 社区热点 Issues

### 1. [Better execution permissions and sandboxing #48411](https://github.com/anomalyco/opencode/issues/48411)

- **热度**：18 条评论、7 个赞
- 建议完善权限模式入口、命令执行控制和沙箱隔离。
- 这是社区长期关注的安全议题。尤其当 Agent 能执行 Shell、读写文件时，权限粒度与可发现性直接影响生产环境使用风险。
- 评论数位居首位，表明权限设计仍是高优先级需求。

### 2. [ChatGPT 订阅额度充足却提示共享额度超限 #62529](https://github.com/anomalyco/opencode/issues/62529)

- **热度**：17 条评论、9 个赞
- macOS OpenCode 2.2.5 在 ChatGPT 配额仍充足时，基础请求即报 `subscription_sharing_usage_limit_exceeded`。
- 问题涉及 ChatGPT 订阅共享额度的判定与展示，用户难以区分账号额度、共享池和本地误判。
- 高赞说明这是直接影响可用性和成本控制的问题。

### 3. [CLI 消息时间戳选项在 v2.0.8 缺失 #49742](https://github.com/anomalyco/opencode/issues/49742)

- **热度**：16 条评论、18 个赞
- v1.18.31 可通过快捷键开启消息时间戳，但新版 CLI 缺少该入口。
- 这是典型的升级回归，影响日志排查、多人协作与工作过程复盘。
- 点赞数为本日热点 Issue 中最高，关注度超过评论数。

### 4. [Revert 后 Agent 疑似卡死 #67262](https://github.com/anomalyco/opencode/issues/67262)

- **热度**：7 条评论
- 会话闲置后恢复时，OpenCode 自有模型和 NVIDIA 模型均持续加载无响应；Revert 也无法解除卡住状态。
- 问题同时涉及恢复流程、Agent 执行状态和模型请求链路，可能与当日其他“会话 Working 状态无法终止”的反馈相关。

### 5. [`external_directory` 权限未应用于 Shell #56288](https://github.com/anomalyco/opencode/issues/56288)

- **热度**：6 条评论、3 个赞
- 文件工具会请求访问工作目录外路径，但 Shell 工具绕过了同一 `external_directory` 规则。
- 属于高价值安全问题：用户配置了目录边界，不代表实际执行边界完整生效。
- 社区已提供工具行为对照，表明问题可稳定复现。

### 6. [桌面版在“打开项目”选择器中创建文件夹 #54847](https://github.com/anomalyco/opencode/issues/54847)

- **热度**：8 条评论、5 个赞
- 希望在“Open project”选择器里直接新建目录，减少切换到系统文件管理器再返回的操作。
- 属于高频、低摩擦的桌面端体验改进，也体现了近期社区对项目组织能力的需求。

### 7. [模型调用出现 20–65 秒响应头延迟 #67233](https://github.com/anomalyco/opencode/issues/67233)

- **热度**：4 条评论
- 社区遥测将延迟定位到“下一次请求等待响应头”的阶段，而非客户端工具执行耗时。
- 报告覆盖 Go 与 DeepSeek V4.1 Flash，包含具体时间戳和客户端遥测，对后续定位较有帮助。
- 该问题与供应商网络、代理、连接复用或服务端排队均可能相关。

### 8. [会话停留在 Working 状态且无法终止 #67245](https://github.com/anomalyco/opencode/issues/67245)

- **热度**：3 条评论
- 某些会话无法结束并持续占用系统资源，截图显示任务长期停留在 working。
- 这不仅是体验问题，也可能造成模型费用、进程资源和会话存储持续消耗。
- 与 #67262、#67264 共同构成本日会话生命周期稳定性焦点。

### 9. [Web UI 源码视图查找无法命中虚拟窗口外文本 #67189](https://github.com/anomalyco/opencode/issues/67189)

- **热度**：4 条评论
- 文件超过 200 行时，Web UI 仅挂载视口及少量缓冲行，浏览器和应用内查找均找不到窗口外内容。
- 这会影响大型 Markdown、源码和日志文件的审查流程，属于 Web 端搜索功能正确性问题。

### 10. [Desktop 状态徽章在折叠工具调用行中裁切和换行 #64100](https://github.com/anomalyco/opencode/issues/64100)

- **热度**：2 条评论
- “Exit 1”“Failed”“Timed out”等状态在缩放或窄列场景下换行并被裁切。
- 问题本身不是核心功能故障，但会降低错误诊断效率，也会造成 Desktop 跨平台 UI 回归风险。

---

## 4. 重要 PR 进展

### 1. [新增多路复用 WebSocket 传输 `/api/ws` #67273](https://github.com/anomalyco/opencode/pull/67273)

- 新增基于 WebSocket 的 HTTP 多路复用传输。
- 客户端可在同一连接上并发发送 HTTP 请求，并支持二进制负载及 SSE 事件。
- 有望改善 Desktop、Web 与移动端在实时会话、通知和并发调用场景中的连接效率。

### 2. [Code Mode 后台执行前同步校验脚本语法 #67278](https://github.com/anomalyco/opencode/pull/67278)

- `execute({ code, background: true })` 现在会先同步验证代码，解析失败时不再创建无效后台任务。
- 避免出现“任务仍在运行”的误导性回执，以及延迟返回的 `<background-result>`。
- 改善了 Code Mode 的错误反馈和资源使用效率。

### 3. [MCP 断线后保留工具并按需重连 #62756](https://github.com/anomalyco/opencode/pull/62756)

- MCP 连接断开后不再立即让工具从模型上下文中消失。
- 重连可按需触发，避免每次断线都被告知工具“不可用”，重连后又全部变成“新工具”。
- 对依赖 MCP 的稳定开发工作流价值较高。

### 4. [Shell 权限检查保留重定向目录命令 #66060](https://github.com/anomalyco/opencode/pull/66060)

- 修复 `cd . > /tmp/out`、PowerShell `Set-Location . > out.txt` 等命令在权限检查阶段被过滤的问题。
- 确保改变工作目录的命令仍能被正确识别和授权。
- 与 #56288 暴露的 Shell 权限边界问题直接相关。

### 5. [Code Mode 移除 Agent/LLM 硬编码运行上限 #67267](https://github.com/anomalyco/opencode/pull/67267)

- 移除每次运行最多 16 个并发 Agent、100 个累计 Agent，以及 32 个并发、500 个累计 LLM 调用的固定限制。
- 调用随脚本启动即执行，原有使用量和速率限制熔断机制仍保留。
- 可减少复杂自动化任务因内部阈值而意外排队或失败。

### 6. [修复后台执行目录的隐式文件系统根路径 #67255](https://github.com/anomalyco/opencode/pull/67255)

- 无目录请求不再隐式打开文件系统根目录，而是使用主目录作为回退位置。
- 降低服务在缺少显式目录时暴露过多文件系统的风险。
- 是服务端路径安全和默认值治理方面的重要修复。

### 7. [models.dev 推荐 API 路由成为默认行为 #67250](https://github.com/anomalyco/opencode/pull/67250)

- 默认采用 `models.dev` 的 `recommended_api` 路由信息。
- 移除 `recommended_api` 功能开关，简化配置并减少用户选择错误 API 实现的可能性。
- 可能改善多供应商模型接入的一致性，但也会改变部分既有请求的路由行为。

### 8. [长 Shell 输出同时保留开头和结尾 #67159](https://github.com/anomalyco/opencode/pull/67159)

- 超出默认输出上限时，不再只保留末尾内容，而是保留输出起始与结束部分。
- 解决命令首次输出、错误上下文或关键结果位于开头时被截断的问题。
- 对大型构建日志、测试输出和管道命令尤其有价值。

### 9. [Desktop Inbox 增加“Needs Attention”放置选项 #67271](https://github.com/anomalyco/opencode/pull/67271)

- 为 Inbox 侧边栏上下文菜单增加“Needs Attention”子菜单。
- 支持将等待处理的会话放在独立区域，或与其他项目混合显示，并持久化偏好。
- 提升多会话并行时的人工监督效率。

### 10. [恢复 v2 的 Doom Loop 检测 #61328](https://github.com/anomalyco/opencode/pull/61328)

- 提议将 Doom Loop 检测作为内部插件恢复到 v2。
- 目标是在 Agent 重复执行相同操作时及时识别并提醒，减少无效循环和资源浪费。
- PR 仍处于设计评审阶段，最终集成方式仍可能调整。

---

## 5. 功能需求趋势

### IDE 与编辑器工作流

- [VSCode 扩展缺少 standalone 模式设置 #67218](https://github.com/anomalyco/opencode/issues/67218) 聚焦于已运行服务器时的客户端连接体验。
- 社区希望 IDE 场景能更可靠地复用远程或后台实例，避免重复启动导致失败。
- 这与新增 WebSocket 多路复用传输共同指向更顺畅的“编辑器—服务端—Agent”连接架构。

### 权限、沙箱与安全

- [#48411](https://github.com/anomalyco/opencode/issues/48411)、[#56288](https://github.com/anomalyco/opencode/issues/56288) 和 [#66053](https://github.com/anomalyco/opencode/issues/66053) 聚焦权限入口、目录访问边界与 Shell 规则一致性。
- 用户关注的不只是“能否授权”，而是授权范围是否完整覆盖文件工具、Shell、重定向和后台任务。

### 会话可靠性与可观测性

- [#67262](https://github.com/anomalyco/opencode/issues/67262)、[#67245](https://github.com/anomalyco/opencode/issues/67245)、[#67264](https://github.com/anomalyco/opencode/issues/67264) 均指向会话无法结束、Compaction 失败或 Agent 卡住。
- 社区期待提供更清晰的运行状态、可恢复机制和可靠的任务终止语义。

### 模型与供应商支持

- 新模型支持持续出现，例如 [Go 平台增加 Hy4 flash 与 Step 5 #67254](https://github.com/anomalyco/opencode/pull/67254)。
- 同时，ChatGPT 配额误判、Go/DeepSeek 延迟、Ollama/Qwen 工具调用停滞、Vertex 大型工具调用断连，反映出用户对模型接入质量的要求已从“能调用”提升到“稳定、可诊断”。

### MCP 与插件生态

- [MCP 断线重连 #62756](https://github.com/anomalyco/opencode/pull/62756)、[MCP Skills 丢失服务器 instructions #66706](https://github.com/anomalyco/opencode/issues/66706) 和 [插件命令未进入 Ctrl+P #66570](https://github.com/anomalyco/opencode/issues/66570) 表明插件/MCP 的发现、注册、断线恢复与上下文保持仍是薄弱环节。
- 用户希望插件能力在重载、断线和多代实例切换后仍然可靠。

### 项目与任务组织

- [#54847](https://github.com/anomalyco/opencode/issues/54847) 希望快速创建项目目录。
- [#64250](https://github.com/anomalyco/opencode/issues/64250) 希望自动创建的 worktree 按任务命名。
- 这类需求共同指向更强的项目、工作树和任务生命周期管理。

### 桌面与 Web 体验

- Desktop Automations、Inbox 分组和状态徽章修复体现了 Desktop 管理能力持续增强。
- Web 端仍需解决源码查找、版本更新后断连以及 MCP 错误渲染等基础体验问题。

---

## 6. 开发者关注点

1. **任务必须可停止、可恢复**  
   会话卡在 Working、Revert 无效、Compaction 持续失败，是当前最直接的生产力与资源风险。

2. **权限边界必须真实生效**  
   Shell 与文件工具需要共享一致的目录访问规则，不能只在 UI 层提示而允许命令绕过。

3. **模型调用延迟需要端到端归因**  
   社区正在区分响应头等待、客户端工具时间与实际模型推理时间，以避免把网络或服务端排队误判为客户端性能问题。

4. **长输出不能只保留尾部**  
   开发者需要命令输出的开头、结尾和错误上下文均可追溯，尤其是构建、测试和多阶段管道任务。

5. **MCP 与插件应具备连续性**  
   断线后工具消失、重连后签名全部变化、插件命令无法进入命令面板，都会增加模型上下文负担并降低可预测性。

6. **CLI 升级不能造成基础功能回退**  
   消息时间戳等功能虽小，但直接影响排障和协作；社区对 v1 到 v2 的兼容性保持高度关注。

7. **自动化需要统一控制面**  
   v2.4.3 的 Desktop Automations 是重要进展，但社区期待任务状态、触发来源、对应会话及失败诊断继续整合。

8. **远程与后台部署仍是易碎环节**  
   macOS 后台服务随终端退出、VSCode standalone 连接失败、Web 更新后断连，均表明部署生命周期尚未完全稳定。

9. **第三方 API 兼容性仍需加强**  
   Ollama/Qwen 的 `no user query found in messages`、Vertex 在大型工具调用时约 60 秒断连，显示非原生模型组合仍是高频故障源。

10. **配置应简单且默认安全**  
    推荐 API 自动路由、避免隐式文件系统根目录、移除旧功能开关，均体现了减少配置负担与提高默认安全性的共同诉求。

</details>

<details>
<summary><strong>jcode</strong> — <a href="https://github.com/1jehuang/jcode">1jehuang/jcode</a></summary>

# jcode 社区动态日报｜2026-11-30

## 今日速览

过去 24 小时，jcode 发布 **v1.1.8**，重点打通 serverless gateway/TURN 与 Agent loop，并新增反向连接的 exec-worker 传输。社区议题集中在**任务完成判定、跨平台兼容、安全代理与发布质量门禁**：ACP `session/fork` 已完成闭环，macOS 剪贴板、Windows 测试编译及 auth_proxy 请求走私风险仍在处理中。

---

## 版本发布

### v1.1.8：Linux + macOS 可移植版本

- 发布便携式 Linux x86_64 自开发构建，基于提交 `cfaa54d`。
- **Serverless 架构增强**：将 gateway `/turn` 接入 Agent loop，并增加反向连接的 exec-worker transport。
- **语音交互修复**：解决 CLI push-to-talk 场景中的焦点路由丢失和重绘被丢弃问题。
- Release 页面：https://github.com/1jehuang/jcode/releases

---

## 社区热点 Issues

> 当前数据仅提供 7 条过去 24 小时更新的 Issue，以下按实际数量列出。

### 1. ACP 增加 `session/fork` 能力

- **重要性**：允许 ACP 客户端复制已保存会话，并在其他界面中恢复执行，为 Orca 等客户端的“Continue in terminal”“Resume in new CLI”提供标准能力。
- **社区反应**：Issue 有 3 条评论；对应实现 PR 已关闭，能力进入交付流程。
- 状态：CLOSED  
  https://github.com/1jehuang/jcode/issues/2439

### 2. auth_proxy 存在请求走私风险

- **重要性**：代理会转发未正确处理的 `Transfer-Encoding`，并在 `Content-Length` 无法解析时静默降级为零；冲突帧头可能绕过代理边界，属于需要优先处理的安全问题。
- **社区反应**：新近发现，暂无评论和点赞；安全影响可能高于普通功能缺陷。
- 状态：OPEN  
  https://github.com/1jehuang/jcode/issues/2448

### 3. 基于目标的 completed 门禁

- **重要性**：当前 `completed` 只表示任务边界结束，并不会验证既定目标是否真正达成。引入可选完成标准，可防止 Agent 在缺少完成证据时过早关闭任务。
- **社区反应**：已有 1 条评论；契合 AI 编程工具从“执行命令”转向“可靠交付结果”的趋势。
- 状态：OPEN  
  https://github.com/1jehuang/jcode/issues/2445

### 4. macOS 剪贴板图片 AppleScript 无法编译

- **重要性**：macOS 分支长期不可用，图片粘贴会静默回退到 `arboard`；这会降低图像输入和多模态交互的可靠性。
- **社区反应**：已有 2 条评论；修复 PR 已提交并关闭对应 Issue。
- 状态：OPEN  
  https://github.com/1jehuang/jcode/issues/1195

### 5. master 分支质量门禁全面变红

- **重要性**：最新提交未通过项目自身的格式与质量检查，包括 39 个文件的 rustfmt 漂移、`type_complexity`、`needless_bool` 和预算棘轮增长，反映主干稳定性与 CI 信任度问题。
- **社区反应**：暂无评论，但已有专门 PR 尝试恢复 fmt、clippy 和预算门禁。
- 状态：OPEN  
  https://github.com/1jehuang/jcode/issues/2449

### 6. Windows 工具 Shell 闪现控制台窗口

- **重要性**：在无控制台环境中启动工具 Shell 时出现可见窗口，影响自动化、后台运行及服务器场景的体验。
- **社区反应**：暂无评论；对应修复已提交并关闭 Issue。
- 状态：CLOSED  
  https://github.com/1jehuang/jcode/issues/2447

### 7. 官网缺少 macOS 和 Windows 下载版本

- **重要性**：官网分发信息不完整，可能导致用户误判平台支持情况，也与各平台的构建、安装和测试问题形成体验断层。
- **社区反应**：暂无评论和点赞，但属于直接影响新用户安装转化的问题。
- 状态：OPEN  
  https://github.com/1jehuang/jcode/issues/2451

---

## 重要 PR 进展

### 1. 修复 Windows 测试目标无法编译

- 修复两个独立问题：transport 方法在非 Unix 主机上的编译错误，以及 `parse_niri` 的 `cfg` 条件不完整。
- 强调两个提交分别都无法单独解决构建失败，有助于明确 Windows CI 的修复路径。
- https://github.com/1jehuang/jcode/pull/2454

### 2. 恢复 master 的 fmt、clippy 与预算门禁

- 针对当前 master tip 修复 39 个文件的 rustfmt 漂移、rustc 1.100 下的 Clippy 错误及三个预算棘轮超限。
- 这是恢复主干可合并性和 CI 可信度的关键修复。
- https://github.com/1jehuang/jcode/pull/2450

### 3. ACP 实现 `session/fork`

- 对外声明并处理 ACP `session/fork`，让客户端可以复制保存的会话并在新界面继续执行。
- 已关闭，并推动 Issue #2439 闭环。
- https://github.com/1jehuang/jcode/pull/2440

### 4. 恢复完整 CI 门禁

- 覆盖格式检查、rustc 1.100 Clippy、cookie 安全审计、ratchet 预算及 hosted installer 测试。
- 同时吸收 #2425 中的 Clippy 修复，目标是避免 master 推送绕过 CI 后持续积累红灯。
- https://github.com/1jehuang/jcode/pull/2421

### 5. 修复 `/mode` 切换及 Worker 模型选择

- 修复 `/mode` 的 single、multi、team、auto 切换。
- 重写自动 Worker 模型选择逻辑，在优先使用较新、较强模型的同时兼顾价格和实际可用性。
- https://github.com/1jehuang/jcode/pull/2453

### 6. 恢复 macOS 剪贴板图片探测

- 修复 Rust raw string 中错误转义导致 AppleScript 无法编译的问题。
- 同时调整 macOS `properties` 类名使用，并恢复图片剪贴板读取路径。
- https://github.com/1jehuang/jcode/pull/2452

### 7. 将 Esc 中断限定在父级 turn

- 修复 Esc 同时硬停止整个 Agent 树的问题。
- 新的取消传播范围只作用于当前父级 turn，避免误杀本应继续运行的子任务。
- https://github.com/1jehuang/jcode/pull/2260

### 8. 按实际 repaint 能力调节动画节奏

- 仅在轻量 partial repaint 足以承载动画时，才按装饰性动画频率唤醒运行循环。
- 目标是降低无收益的高频重绘，并验证“菜单卡住”症状是否真正改善。
- https://github.com/1jehuang/jcode/pull/2284

### 9. 新增 `/memory_optimize`

- 通过正常模型 turn 调用现有 memory 工具，对记忆进行压缩、合并与清理。
- 处理冗长条目、近似重复和过时事实，缓解记忆库长期无维护导致的膨胀。
- https://github.com/1jehuang/jcode/pull/2437

### 10. 为 Agent 增加结构化 `ask_user` 工具

- Agent 可在执行过程中请求用户进行结构化选择。
- TUI 提供数字快捷键、文本兜底和超时自动选择，并记录用户实际选择的标签与值。
- https://github.com/1jehuang/jcode/pull/1815

---

## 功能需求趋势

### 1. Agent 生命周期与可靠完成判定

- 社区不再只关注“Agent 能否执行”，而是要求其能证明任务已经完成。
- `completed` 门禁、父子 turn 中断边界和 work mode 行为共同指向更可控、可审计的 Agent 生命周期。
- 相关链接：  
  https://github.com/1jehuang/jcode/issues/2445  
  https://github.com/1jehuang/jcode/pull/2260  
  https://github.com/1jehuang/jcode/pull/2453

### 2. 会话复制、恢复与跨界面迁移

- ACP `session/fork` 反映出“复制会话后在新终端或其他客户端恢复”正成为重要工作流。
- 后续值得关注会话快照格式、状态一致性和不同 ACP 客户端的兼容性。
- https://github.com/1jehuang/jcode/issues/2439

### 3. 跨平台稳定性和分发体验

- Windows 测试编译、控制台闪窗，macOS 图片剪贴板失效，以及官网缺失平台下载版本，集中反映跨平台支持仍不均衡。
- 用户期待的不只是“能编译”，而是完整安装、后台运行、图形输入和持续测试均可用的体验。
- 相关链接：  
  https://github.com/1jehuang/jcode/issues/1195  
  https://github.com/1jehuang/jcode/issues/2447  
  https://github.com/1jehuang/jcode/issues/2451  
  https://github.com/1jehuang/jcode/pull/2454

### 4. Serverless 与远程执行能力

- v1.1.8 将 gateway `/turn` 接入 Agent loop，并引入反向连接 exec-worker transport。
- 这使远程 worker、serverless 部署和跨网络执行更接近统一 Agent 工作流。
- https://github.com/1jehuang/jcode/releases

### 5. 结构化人机协作

- `ask_user`、目标完成标准和自动模型选择说明 jcode 正在补齐 Agent 的交互决策能力。
- 用户需要的不只是自然语言输入，也包括可验证选项、明确完成条件及成本感知的执行策略。
- https://github.com/1jehuang/jcode/pull/1815

### 6. 记忆系统可维护性

- `/memory_optimize` 表明长期记忆需要自动压缩、合并和清理机制。
- 这类能力可能成为持续运行、多轮 Agent 和大型项目的标准基础设施。
- https://github.com/1jehuang/jcode/pull/2437

### 7. 开发者体验与质量门禁

- rustfmt、Clippy、预算棘轮和 Windows 测试问题显示社区高度关注可合并性、CI 稳定性和技术债控制。
- 主干频繁变红会抵消功能迭代带来的效率提升。
- https://github.com/1jehuang/jcode/issues/2449

---

## 开发者关注点

1. **任务不能只“结束”，还要能够确认完成**  
   开发者希望 `completed` 与可验证的验收条件绑定，避免 Agent 提前宣告成功。

2. **跨平台问题需要系统性解决**  
   macOS、Windows 和 Linux 在剪贴板、Shell 启动、测试编译及下载分发上仍存在割裂，单点修复之外还需要持续的平台 CI 覆盖。

3. **代理边界与请求解析必须严格**  
   `auth_proxy` 的 hop-by-hop header、冲突 `Content-Length` 和 `Transfer-Encoding` 处理直接关系到请求走私风险，安全默认策略应优先于宽松兼容。

4. **主分支质量需要可信赖的自动门禁**  
   多个 PR 同时处理 fmt、Clippy、预算与测试问题，说明开发者希望 CI 能快速阻止格式漂移、静态检查失败和复杂度预算失控进入主干。

5. **Agent 的精细控制能力持续增强**  
   父级 turn 定向中断、结构化用户选择、分支会话和 work mode 修复，反映用户需要更明确的操作边界，以及更可控的多 Agent 协作行为。

6. **长期运行需要记忆维护与成本控制**  
   一方面需要 `/memory_optimize` 压缩和清理记忆；另一方面，Worker 模型选择开始明确考虑“能力、价格、实际可用性”的平衡。

7. **TUI 性能应以真实渲染预算衡量**  
   动画节奏调整不再追求固定 FPS，而是根据 partial repaint 能否承载来调度，表明性能优化正转向基于实际渲染成本的策略。

</details>

<details>
<summary><strong>pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

# pi 社区动态日报｜2026-11-30

## 今日速览

过去 24 小时无新版本发布，社区重点集中在**长会话压缩与提示词缓存、终端输入可靠性、扩展/API 能力补齐，以及异常恢复机制**。其中自动压缩失败后无限重试、macOS 休眠导致请求挂起、并行图片读取卡死等问题直接影响稳定性；与此同时，codemode 变量遮蔽、TUI 预填光标位置和 VCS 扩展接口等修复正在推进。

## 版本发布

过去 24 小时无新 Release。

## 社区热点 Issues

### 1. 自动压缩失败后无限重试
[#12483](https://github.com/earendil-works/pi/issues/12483)  
自动压缩因模型达到 128k 输出上限而失败后，工作仍继续，并立即触发下一次压缩，形成无限循环。该问题会持续消耗资源，直至用户手动停止；建议在压缩失败时进入可恢复的停止或降级路径，而不是立即重试。

### 2. 长会话压缩未利用提示词缓存
[#12644](https://github.com/earendil-works/pi/issues/12644)  
当前压缩请求使用不同系统提示词、无工具，并将历史展平为纯文本，同时设置 `cacheRetention: "none"`，无法复用原有会话缓存。社区希望压缩阶段保留可缓存前缀，以降低成本并缩短响应时间。

### 3. 压缩摘要请求应复用缓存前缀
[#12664](https://github.com/earendil-works/pi/issues/12664)  
该提案与 #12644 高度相关：希望压缩摘要请求继续使用系统提示词、工具定义和 `sessionId`，而不是发起完全“冷启动”的请求，从而利用 provider 的 prompt cache。

### 4. macOS 休眠后请求可能挂起数小时
[#12672](https://github.com/earendil-works/pi/issues/12672)  
macOS 休眠期间，等待 Anthropic 流式响应可能长时间无响应；`httpIdleTimeoutMs` 没有按预期触发，最终往往由操作系统关闭 socket。重试还可能遇到已过期的 prompt cache，反映出计时器、连接存活检测和缓存恢复之间缺乏统一处理。

### 5. 并行读取图片可能让工具调用永久挂起
[#12680](https://github.com/earendil-works/pi/issues/12680)  
并行执行 3–5 次 PNG 读取时，图片 resize worker 偶尔无响应，所有读取均不返回且没有错误，导致当前 turn 无限等待。该问题对截图分析、视觉模型和批量文件审阅工作流影响较大。

### 6. ANSI 转义与括号粘贴会破坏编辑器输入
[#11383](https://github.com/earendil-works/pi/issues/11383)  
粘贴包含 ANSI 控制序列的终端输出时，残留内容会作为字面文本进入提示词；未闭合的 bracketed paste 还可能让编辑器无法继续接收输入，连 Ctrl+C 都失效。该问题已有 7 条评论和 1 个点赞，说明终端粘贴体验是近期高频痛点。

### 7. 分段鼠标报告会向提示词注入转义残片
[#11172](https://github.com/earendil-works/pi/issues/11172)  
鼠标输入被拆包时，escape timeout 可能只刷新转义序列的一部分，剩余字符随后被编辑器当作正常输入。问题与 #11383 同属终端输入协议处理缺陷，可能导致提示词污染或模型收到意外指令。

### 8. `pi auth check` 无法识别扩展注册的 provider
[#9448](https://github.com/earendil-works/pi/issues/9448)  
`pi auth check` 无法发现扩展注册的 provider，并可能将实际可用的模型报告为 `invalid_state`。由于该命令常用于自动化流水线中的 provider 就绪检查，这一不一致会直接破坏非交互式部署和 CI 门禁。

### 9. Durable 主机重启可能留下不可读的进度增量
[#12181](https://github.com/earendil-works/pi/issues/12181)  
在回答过程中重启 Durable Object 主机，可能遗留无法应用的 progress delta，导致 LiveDoc 永久不可读。该问题涉及持久化状态的一致性与崩溃恢复，是 durable 模式走向可靠生产使用的重要阻碍。

### 10. codemode 顶层变量不能命名为 `tools`
[#11226](https://github.com/earendil-works/pi/issues/11226)  
codemode 脚本以 `tools` 和 `console` 作为函数参数传入，因此脚本声明同名顶层变量会在运行前产生 `invalid redefinition of parameter name`。用户可通过 PR 修复，但该问题明显降低了 codemode 与普通脚本环境的一致性；Issue 已有 2 个点赞。

## 重要 PR 进展

> 过去 24 小时仅有 4 条 PR 更新，以下列出全部进展。

### 1. 修复 codemode 中 `tools`、`console` 无法被顶层变量遮蔽
[#12673](https://github.com/earendil-works/pi/pull/12673)  
**状态：已关闭**  
调整 codemode 脚本执行方式，使 `tools` 和 `console` 能像其他全局对象一样被局部变量遮蔽，避免声明 `const tools` 或 `const console` 时在脚本执行前触发语法错误。该 PR 对应 #11226，修复方向与 JavaScript 常规作用域行为更一致。

### 2. 修复预填输入框的光标位置
[#12677](https://github.com/earendil-works/pi/pull/12677)  
**状态：开放**  
`Input.setValue` 原先只把光标位置限制在新长度内，没有主动移动光标；新输入框默认光标位于 0，因此预填文本时光标会落在文本之前。修复后，预填值会获得正确光标位置，解决 `/model son` 后继续输入却得到 `netson`、退格无效的问题。对应 #12676。

### 3. 为扩展提供可插拔 VCS 检测
[#5190](https://github.com/earendil-works/pi/pull/5190)  
**状态：已关闭**  
新增 `VcsProvider` 接口，以及 `registerVcsProvider`、`unregisterVcsProvider` 扩展 API，允许扩展提供如 Jujutsu（jj）等自定义版本控制系统检测。自定义 provider 优先于内置 Git provider，并可选用异步检测，以支持非阻塞的 watch 触发刷新。

### 4. Google AI 计划
[#12614](https://github.com/earendil-works/pi/pull/12614)  
**状态：开放**  
PR 创建于 11 月 27 日，过去 24 小时仍有更新，但当前提供的数据中没有摘要或具体变更说明，因此无法可靠判断其实现范围。该条目可能涉及 Google AI 模型或服务接入，建议关注后续讨论及提交内容。

## 功能需求趋势

### 1. 长会话效率与提示词缓存
- [#12644](https://github.com/earendil-works/pi/issues/12644)：压缩过程复用 prompt cache。
- [#12664](https://github.com/earendil-works/pi/issues/12664)：压缩时保留系统提示、工具和 `sessionId`。
- [#12483](https://github.com/earendil-works/pi/issues/12483)：避免压缩失败后无限重试。

社区关注点已经从“能否压缩”转向压缩的**成本、缓存命中率和失败可恢复性**。

### 2. 终端输入与 TUI 可靠性
- [#11383](https://github.com/earendil-works/pi/issues/11383)：ANSI 和 bracketed paste 处理。
- [#11172](https://github.com/earendil-works/pi/issues/11172)：分段输入与 escape timeout。
- [#12663](https://github.com/earendil-works/pi/issues/12663)：引用列表首行颜色异常。
- [#12670](https://github.com/earendil-works/pi/issues/12670)：窗口调整后不重新布局。
- [#12676](https://github.com/earendil-works/pi/issues/12676)：预填输入光标位置。
- [#12668](https://github.com/earendil-works/pi/pull/12668)：横向分栏和覆盖层渲染优化。

TUI 的焦点明显是：**复杂终端环境下不丢字符、不污染提示词，并保持正确的渲染与交互状态**。

### 3. 扩展 API 与生态集成
- [#9448](https://github.com/earendil-works/pi/issues/9448)：认证命令感知扩展 provider。
- [#12667](https://github.com/earendil-works/pi/issues/12667)：不同凭据来源下 `print-api-key` 应统一工作。
- [#12671](https://github.com/earendil-works/pi/issues/12671)：向扩展开放 transcript 滚动和跳转能力。
- [#12669](https://github.com/earendil-works/pi/issues/12669)：Gondolin 的文件、网络与环境变量隔离。
- [#5190](https://github.com/earendil-works/pi/pull/5190)：可扩展 VCS provider。

社区希望扩展系统从“能注册功能”进一步发展为**可发现、可导航、可隔离、可替换核心能力的完整平台接口**。

### 4. RPC 与多模态工具稳定性
- [#12681](https://github.com/earendil-works/pi/issues/12681)：RPC 应暴露 prompt 被扩展 preflight 暂停的状态。
- [#12680](https://github.com/earendil-works/pi/issues/12680)：并行图片读取与 resize worker 卡死。

远程控制、视觉输入和多工具并发场景，需要更明确的状态反馈、超时机制和取消语义。

### 5. 安全与隔离
- [#12669](https://github.com/earendil-works/pi/issues/12669)：限制文件、命令和网络访问范围。
- [#12181](https://github.com/earendil-works/pi/issues/12181)：Durable 模式下的崩溃一致性。
- [#11071](https://github.com/earendil-works/pi/issues/11071)：统一 provider 错误中的 HTTP 状态、错误码和可重试性元数据。

社区希望在自动化代理环境中具备更清晰的**权限边界、故障分类和恢复策略**。

## 开发者关注点

1. **失败不能演变为无限等待或无限重试**  
   自动压缩、流式读取和图片 resize 都出现“进程仍存活、任务却不再推进”的情况。开发者期待明确的超时、有限重试、状态查询和用户可恢复路径。

2. **压缩应尽量保持会话连续性**  
   压缩不应完全丢弃工具与系统上下文。复用 prompt cache 同时关系到成本、延迟和模型行为一致性，成为近期最明确的优化方向。

3. **终端协议边界条件需要系统化测试**  
   ANSI、分段鼠标报告、bracketed paste、窗口 resize 等问题表明，TUI 输入层需要覆盖真实终端产生的拆分数据包，而不仅是完整粘贴或普通键盘输入。

4. **扩展 API 需要与核心 CLI 保持一致**  
   扩展 provider 无法被 `pi auth check` 识别、凭据来源行为不一致、transcript 无法跳转，都说明扩展注册状态尚未完全贯穿核心命令和 UI。

5. **多模态与并发工具调用仍缺少韧性**  
   多个图片读取可能导致共享 resize worker 失活。后续需要关注 worker 池隔离、任务级超时、失败传播以及并发取消是否可靠。

6. **生产级代理需要更细粒度的隔离能力**  
   文件、网络和环境变量控制需求表明，开发者正在将 Pi 用于自动化审查、CI 和受限执行环境，安全边界已成为扩展能力的核心组成部分。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*