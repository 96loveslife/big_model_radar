# OpenClaw 生态日报 2026-12-08

> Issues: 500 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-08 10:30 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [OpenHuman](https://github.com/tinyhumansai/openhuman)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报

**日期：2026-12-08**  
**数据范围：过去 24 小时**  
**项目健康度：中等偏活跃，但稳定性与维护积压压力较高**

## 1. 今日速览

过去 24 小时共更新 **500 条 Issues**（新开或活跃 281 条、关闭 219 条）和 **500 条 PR**（待合并 239 条、已合并或关闭 261 条），另有 **2 个 Beta 版本发布**，整体开发吞吐量很高。当前主线集中在**会话可靠性、重启恢复、内存占用、SQLite 稳定性及多智能体交付**。安全方面出现多项待审查改动，包括配置审批展示、Claude 原生 worktree 授权和执行审批策略兼容。  
项目当前呈现出典型的“高吞吐、高并发积压”状态：大量修复快速进入评审或关闭，但仍有较多高优先级问题缺少明确修复 PR，且部分 Issue 带有 `stale`、`needs-maintainer-review` 或 `needs-product-decision` 标签，说明维护压力正在积累。

---

## 2. 版本发布

### v2026.12.6-beta.3

**发布时间：过去 24 小时**  
**Release 链接：** [v2026.12.6-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.3)

主要更新集中在会话可靠性：

- 修复新建云端会话时首个排队回合可能丢失的问题。
- 子智能体等待在请求方结束后仍会保持关闭状态。
- 大型会话列表能够返回完整分页数据。

**对应修复：**

- [#214186](https://github.com/openclaw/openclaw/issues/214186)
- [#213880](https://github.com/openclaw/openclaw/issues/213880)
- [#212095](https://github.com/openclaw/openclaw/issues/212095)

### v2026.12.6-beta.2

**发布时间：过去 24 小时**  
**Release 链接：** [v2026.12.6-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.2)

主要更新为提升重启期间的会话连续性：

- 保留已确认的后续消息和子智能体结果。
- 恢复执行时，任务继续受原请求方权限约束。
- 降低 Gateway 重启后重复派发、结果丢失或权限扩大的风险。

**对应修复：**

- [#211352](https://github.com/openclaw/openclaw/issues/211352)
- [#212145](https://github.com/openclaw/openclaw/issues/212145)
- [#212137](https://github.com/openclaw/openclaw/issues/212137)
- Related: [#211337](https://github.com/openclaw/openclaw/issues/211337)

### 破坏性变更与迁移注意事项

根据当前发布说明，两个版本未明确宣布破坏性配置或 API 变更。不过，升级前仍建议：

1. **先备份 SQLite 状态库**，尤其是 WAL 模式部署；近期存在 WAL sidecar 损坏报告。
2. 对自定义心跳配置进行升级前检查，旧版 `agents.defaults.heartbeat` 的迁移行为仍有争议。
3. 大型多智能体部署应验证重启后的权限边界，确保子任务仍由原请求方授权。
4. 对会话数量较大的实例，重点回归会话分页、首回合入队和子智能体结算流程。

---

## 3. 项目进展

### 3.1 会话与后台任务可靠性继续加强

今日 PR 和发布版本共同指向会话生命周期治理：

- [#215683](https://github.com/openclaw/openclaw/pull/215683) 修复模型目录启动时连接已过期却无法恢复的问题。该 PR 已关闭，属于当日明确完成的稳定性修复。
- [#215680](https://github.com/openclaw/openclaw/pull/215680) 压缩 actor pending rows 的常驻数据结构，避免大量待处理输入把完整消息 JSON 一次性载入内存。
- [#215640](https://github.com/openclaw/openclaw/pull/215640) 避免 transcript snapshot 同时保留原始 JSON 和解析后事件，降低大型会话快照的瞬时内存放大。
- [#212763](https://github.com/openclaw/openclaw/pull/212763) 将发布流程改为浅克隆，目标是避免多个发布任务重复下载完整 Git 历史；该 PR 仍待处理。

**推进程度：** 会话可靠性已有两个 Beta 版本落地，核心方向明确；但长期会话、pending input 和大型 transcript 的内存与恢复问题仍大量存在，尚未形成全面闭环。

### 3.2 安装、更新与 Gateway 启动流程得到集中修复

- [#215660](https://github.com/openclaw/openclaw/pull/215660) 调整 shell 升级的安装验证时机，避免 Gateway 已正常启动但端口尚未监听时误报“service unhealthy”。
- [#215592](https://github.com/openclaw/openclaw/pull/215592) 修复 Android 环境没有 PID namespace 时，渠道配置无法完成的问题。
- [#215669](https://github.com/openclaw/openclaw/pull/215669) 修复同版本更新不会恢复插件缺失依赖的问题。
- [#215683](https://github.com/openclaw/openclaw/pull/215683) 修复模型目录连接过期导致的启动失败。
- [#215677](https://github.com/openclaw/openclaw/pull/215677) 调整一次性恢复检查与重启节奏，修复检查任务误把保留的调度实例当作未来唤醒时间。

**推进程度：** 更新链路和跨平台启动体验改善明显，尤其适合自托管和插件化部署；但 macOS、Windows 和 npm/LaunchAgent 场景仍存在独立更新阻塞问题。

### 3.3 Web UI 与交互细节持续优化

- [#215678](https://github.com/openclaw/openclaw/pull/215678) 延迟非必要的 Unicode emoji 校验，以缩短已保存聊天打开时间；生产 UI 采样显示约可减少 **53.9–57.4 ms** 主线程自耗时。
- [#215589](https://github.com/openclaw/openclaw/pull/215589) 防止 TUI 启动查询失败后把 Home 错误写回，覆盖原本记忆中的聊天。
- [#215064](https://github.com/openclaw/openclaw/pull/215064) 让已排队消息在重新连接后继续保留 Steer 操作。
- [#215344](https://github.com/openclaw/openclaw/pull/215344) 提前启动录音流程，降低语音输入连接期间丢失首词的概率。
- [#215682](https://github.com/openclaw/openclaw/pull/215682) 减少 iOS 流式回复中重复且无意义的状态通知。
- [#215652](https://github.com/openclaw/openclaw/pull/215652) 修复聊天记录重排后 MCP App 卡片失效的问题。
- [#215675](https://github.com/openclaw/openclaw/pull/215675) 和已关闭的 [#215221](https://github.com/openclaw/openclaw/pull/215221) 均关注模型输出达到 token 上限时的截断提示。

**推进程度：** Web/iOS/TUI 的“可见性和细节体验”改进较多，但多数 PR 仍待维护者审查或补充证明，尚未全部进入稳定版。

### 3.4 安全与权限成为显著主线

- [#215688](https://github.com/openclaw/openclaw/pull/215688) 改善委派配置审批的可审查性，避免凭据、MCP 可执行文件及参数被完整隐藏。
- [#215636](https://github.com/openclaw/openclaw/pull/215636) 拟要求 Claude 原生 worktree 操作获得主机级审批，属于安全敏感改动，目前等待作者处理且存在兼容性风险。
- [#215666](https://github.com/openclaw/openclaw/pull/215666) 修复执行审批从旧版默认 agent 配置迁移时的策略合并问题，同样需要安全审查。
- [#213079](https://github.com/openclaw/openclaw/pull/213079) 防止 Claude CLI 在执行原生网页搜索后，将外部内容直接作为可信记忆写入 `MEMORY.md` 或 `USER.md`。

**推进程度：** 安全边界正在从“是否允许执行”扩展到“审批信息是否充分”“记忆写入是否可信”“子任务能否突破主机边界”。但其中多项 PR 尚未合并，短期内不能视为风险已经完全收敛。

### 3.5 Knowledge 与产品能力继续扩展

- [#214877](https://github.com/openclaw/openclaw/pull/214877) 提议让 Knowledge 从 Notion 页面学习，仍在等待证明材料。
- [#215689](https://github.com/openclaw/openclaw/pull/215689) 让隐藏 helper 继承当前共享会话的工作区，以支持更自然的代理委派。
- [#215685](https://github.com/openclaw/openclaw/pull/215685) 提议在核心 npm 发布验证成功后自动向 Discord 发布版本公告。
- [#215381](https://github.com/openclaw/openclaw/pull/215381) 提议从标准版移除 Dreaming 后台综合功能，同时保留普通记忆、搜索、笔记和转录；这是范围较大的产品调整，存在自动化与兼容性风险。

**推进程度：** 产品方向仍较活跃，但“大功能拆分”和“Dreaming 移除”尚未形成明确发布计划。

---

## 4. 社区热点

### 4.1 高热度 Issues

1. **Gateway 在受限 ARM64 主机上的启动内存过高**
   - [#192547](https://github.com/openclaw/openclaw/issues/192547)
   - **32 条评论，P2，影响 crash-loop**
   - 诉求：Gateway 在 1 GiB cgroup、768 MiB 服务限制下虽然能启动，却在首次模型响应前 OOM。用户需要低内存部署能力，而不仅是更高并发能力。

2. **SQLite WAL sidecar 被替换后可能造成 B-tree 损坏和进程被杀**
   - [#207162](https://github.com/openclaw/openclaw/issues/207162)
   - **26 条评论，P0，影响 data-loss / crash-loop**
   - 诉求：确保运行中的 SQLite WAL 文件不会被替换、重建或错误清理；需要独立复现、文件生命周期约束和更安全的存储实现。

3. **Beta 版本拒绝已退役的心跳配置**
   - [#200224](https://github.com/openclaw/openclaw/issues/200224)
   - **20 条评论，P0，影响升级与 UX**
   - 诉求：明确 `agents.defaults.heartbeat` 的迁移策略，既不能让升级失败，也不能在删除配置后意外重新启用心跳。

4. **2026.10.5 启动 RSS 升至约 1.9 GB，并伴随 SQLite 超时**
   - [#181432](https://github.com/openclaw/openclaw/issues/181432)
   - **18 条评论，P1，影响 crash-loop**
   - 诉求：定位内存增长来源，并避免长事务阻塞消息处理。

5. **子智能体最终答案丢失、重复结算和 delivery 状态卡住**
   - [#155119](https://github.com/openclaw/openclaw/issues/155119)
   - **17 条评论，P2，影响 message-loss**
   - 诉求：建立清晰的子智能体完成事件协议，保证最终答案只结算一次、可投递且状态最终一致。

6. **大会话在应用上下文限制前仍扫描完整 transcript**
   - [#185111](https://github.com/openclaw/openclaw/issues/185111)
   - **16 条评论，P1**
   - 诉求：在读取阶段即按模型上下文预算裁剪，避免每次快照读取耗时 19–25 秒。

7. **前台 WebChat 长任务缺少可执行 checkpoint 与 yield**
   - [#138990](https://github.com/openclaw/openclaw/issues/138990)
   - **16 条评论，P2**
   - 诉求：按静默时间或工具调用预算主动汇报状态并让出执行权，改善长任务的可观察性和响应能力。

8. **Windows 升级后启动和事件循环严重退化**
   - [#171831](https://github.com/openclaw/openclaw/issues/171831)
   - **14 条评论，P2，影响 crash-loop**
   - 诉求：Windows 自托管用户需要稳定的启动时间、插件注册事务和事件循环性能。

### 4.2 高热度 PR

1. [#215688](https://github.com/openclaw/openclaw/pull/215688)——委派配置审批可审查性，涉及凭据和 MCP 命令信息。
2. [#215636](https://github.com/openclaw/openclaw/pull/215636)——Claude 原生 worktree 主机级授权。
3. [#215666](https://github.com/openclaw/openclaw/pull/215666)——旧版执行审批默认 agent 策略迁移。
4. [#214877](https://github.com/openclaw/openclaw/pull/214877)——Knowledge 接入 Notion 页面学习。
5. [#215381](https://github.com/openclaw/openclaw/pull/215381)——从标准版移除 Dreaming。
6. [#213079](https://github.com/openclaw/openclaw/pull/213079)——阻止不可信网页搜索内容进入可信记忆。
7. [#215064](https://github.com/openclaw/openclaw/pull/215064)——排队消息保留 Steer 能力。
8. [#212763](https://github.com/openclaw/openclaw/pull/212763)——发布流程使用浅克隆以降低 CI 时间和资源占用。

**社区关注核心：** 当前用户诉求已不只是“增加模型和渠道”，而是更关注**可靠性、可恢复性、资源占用、权限安全以及长任务反馈**。

---

## 5. Bug 与稳定性

### 严重级别：P0 / 数据与发布阻断

| 问题 | 状态与影响 | Fix PR |
|---|---|---|
| [#207162](https://github.com/openclaw/openclaw/issues/207162) SQLite WAL inode 被替换导致 B-tree 损坏、SIGKILL | P0；data-loss、crash-loop；仍缺独立复现 | **未见明确 fix PR** |
| [#200224](https://github.com/openclaw/openclaw/issues/200224) Beta 拒绝退役心跳配置，删除后稳定版又恢复心跳 | P0；升级阻断、配置语义不稳定 | **未见明确 fix PR** |
| [#178441](https://github.com/openclaw/openclaw/issues/178441) Telegram owner 会话被 `providerReview` 无限占用 | P0；会话不可用且缺少恢复动作 | **未见明确 fix PR** |
| [#214065](https://github.com/openclaw/openclaw/issues/214065) Control UI 连接模型时无法选择已保存 secrets | P0；UX 发布阻断 | **未见明确 fix PR** |

### 高严重度：P1 / 崩溃、消息丢失与安全

- [#181432](https://github.com/openclaw/openclaw/issues/181432)：启动 RSS 约 1.9 GB、SQLite 事务超时；**未见明确 fix PR**。
- [#196512](https://github.com/openclaw/openclaw/issues/196512)：Matrix E2EE 启动期间 reload/stop 可留下不可恢复的 crypto store 状态；**未见明确 fix PR**。
- [#155119](https://github.com/openclaw/openclaw/issues/155119)：子智能体答案截断、重复结算、delivery 卡住；**未见明确 fix PR**。
- [#101793](https://github.com/openclaw/openclaw/issues/101793)：Signal 中工具调用前的 assistant 文本被静默丢弃；**未见明确 fix PR**。
- [#142116](https://github.com/openclaw/openclaw/issues/142116)：Telegram 重启恢复卡在 claim→adoption，随后无 payload 重派；**未见明确 fix PR**。
- [#133296](https://github.com/openclaw/openclaw/issues/133296)：Secrets 可能把共享认证配置错误路由到 agent store；**未见明确 fix PR**。
- [#141017](https://github.com/openclaw/openclaw/issues/141017)：dashboard-channel subagent 因工具权限继承不匹配而 100% 失败；**未见明确 fix PR**。
- [#200148](https://github.com/openclaw/openclaw/issues/200148)：macOS `/restart` 在 Gateway close 失败后永久挂起；**未见明确 fix PR**。

### 中等严重度：P2 / 性能与行为回归

- [#192547](https://github.com/openclaw/openclaw/issues/192547)：受限 ARM64 主机内存不足；无明确 fix PR。
- [#185111](https://github.com/openclaw/openclaw/issues/185111)：大型会话读取扫描完整 transcript；无明确 fix PR。
- [#196505](https://github.com/openclaw/openclaw/issues/196505)：memory index 达到 worker 容量后直接中止而非重试；无明确 fix PR。
- [#205202](https://github.com/openclaw/openclaw/issues/205202)：2026.11.9→11.10 更新被 legacy session store 迁移错误阻断；无明确 fix PR。
- [#182143](https://github.com/openclaw/openclaw/issues/182143)：sqlite-vec KNN 后重复计算余弦距离，约 1 秒/查询；无明确 fix PR。
- [#188377](https://github.com/openclaw/openclaw/issues/188377)：孤儿 running session 持续数周且无归档命令；无明确 fix PR。
- [#212774](https://github.com/openclaw/openclaw/issues/212774)：长会话 pre-compaction memory flush 在超过 64 MiB/10,000 事件后永久失败；无明确 fix PR。
- [#213148](https://github.com/openclaw/openclaw/issues/213148)：过期或不完整 checkpoint 导致本轮工具不可用；无明确 fix PR。
- [#185452](https://github.com/openclaw/openclaw/issues/185452)：session-sqlite worker open 阻塞超过 5 秒；无明确 fix PR。

### 已有明确修复 PR 的稳定性问题

- [#215683](https://github.com/openclaw/openclaw/pull/215683)：模型目录启动连接过期恢复；**已关闭**。
- [#215660](https://github.com/openclaw/openclaw/pull/215660)：升级时 Gateway 健康检查过早导致误报；**待合并**。
- [#215592](https://github.com/openclaw/openclaw/pull/215592)：Android 无 PID namespace 时渠道安装失败；**待合并**。
- [#214672](https://github.com/openclaw/openclaw/pull/214672)：慢本地模型导致 memory flush 静默并卡住回复；**待合并**。
- [#215666](https://github.com/openclaw/openclaw/pull/215666)：执行审批旧配置迁移策略错误；**待合并，待安全审查**。
- [#215636](https://github.com/openclaw/openclaw/pull/215636)：Claude worktree 缺少主机审批；**待合并，存在兼容性风险**。

**稳定性判断：** 今日修复速度较快，但高严重度存量问题中，明确有对应修复 PR 的比例仍然偏低。内存、SQLite、会话恢复和多智能体结算仍是主要风险面。

---

## 6. 功能请求与路线图信号

### 6.1 有对应 PR、较可能进入近期版本

1. **Knowledge 接入 Notion**
   - 需求 Issue/PR：[#214877](https://github.com/openclaw/openclaw/pull/214877)
   - 判断：功能边界清晰，但标记为 `needs proof`。若补齐数据源授权、增量同步和删除语义验证，较可能进入后续 Knowledge 版本。

2. **长任务 checkpoint 与 bounded yield**
   - 需求：[#138990](https://github.com/openclaw/openclaw/issues/138990)
   - 判断：与今日多项会话可靠性 PR 方向一致，是用户呼声较高的运行时能力；但需要产品确定默认阈值及中断语义。

3. **Control UI 复用已保存 secrets**
   - 需求：[#214065](https://github.com/openclaw/openclaw/issues/214065)
   - 判断：属于明显的配置体验缺口，优先级较高；若与 [#133296](https://github.com/openclaw/openclaw/issues/133296) 的 auth-profile 路由问题一起处理，可能成为下一批 UI/安全修复的一部分。

4. **允许沙箱代理使用 Skill Workshop**
   - 需求：[#91676](https://github.com/openclaw/openclaw/issues/91676)
   - 判断：已有明确 opt-in 配置设想，但涉及代理安全边界，需安全评审后再排期。

5. **恢复 Workboard 会话菜单入口**
   - 需求：[#183966](https://github.com/openclaw/openclaw/issues/183966)
   - 判断：属于 UI 回归恢复，工程风险低，适合近期 Web UI 小版本。

6. **mcp-events 回调 URL 支持路径**
   - 需求：[#184684](https://github.com/openclaw/openclaw/issues/184684)
   - 判断：已关闭 Issue 且标记有开放关联 PR，属于明确的小型兼容性增强。

### 6.2 尚无直接 PR、路线图信号较强

- **空闲 worker 主动释放内存**：[#159858](https://github.com/openclaw/openclaw/issues/159859)
- **未完成/取消 pending input 的 TTL 与手动清理**：[#141295](https://github.com/openclaw/openclaw/issues/141295)
- **更深的受限主机内存优化**：[#192547](https://github.com/openclaw/openclaw/issues/192547)
- **Discord 自动发布验证后的版本公告**：[#215685](https://github.com/openclaw/openclaw/pull/215685)
- **更稳定的 Windows/macOS 服务更新流程**：[#207674](https://github.com/openclaw/openclaw/issues/207674)、[#205202](https://github.com/openclaw/openclaw/issues/205202)、[#200148](https://github.com/openclaw/openclaw/issues/200148)

### 6.3 路线图中的重大不确定项

- **从 stock OpenClaw 移除 Dreaming**：[#215381](https://github.com/openclaw/openclaw/pull/215381)
  - 涉及 memory-core、memory-lancedb、memory-wiki、UI、CLI、Docker 和脚本等多模块。
  - 尚不能判断会进入下一稳定版；需要维护者明确产品定位、迁移方案及兼容承诺。

---

## 7. 用户反馈摘要

### 7.1 真实使用痛点

- **小型自托管主机成为最突出的部署场景。**  
  用户在 ARM64、1 GiB 内存、Windows 8 GB 内存等环境中频繁遇到 OOM、启动变慢或 SQLite 阻塞，而不是单纯的功能缺失。参见 [#192547](https://github.com/openclaw/openclaw/issues/192547)、[#181432](https://github.com/openclaw/openclaw/issues/181432)、[#159858](https://github.com/openclaw/openclaw/issues/159858)。

- **多智能体工作流已经进入真实生产使用，但对结果一致性要求很高。**  
  用户依赖子智能体完成长任务、并行研究和跨模型委派，因此“最终答案丢失”“重复结算”“delivery pending”“权限不匹配”会直接破坏工作流。参见 [#155119](https://github.com/openclaw/openclaw/issues/155119)、[#173650](https://github.com/openclaw/openclaw/issues/173650)、[#141017](https://github.com/openclaw/openclaw/issues/141017)。

- **渠道行为一致性仍是痛点。**  
  Signal 丢失工具调用前文本、Telegram 空回复错误回帖、群聊误发兜底提示，均表明不同渠道对空文本、工具调用和 `NO_REPLY` 的处理尚未统一。参见 [#101793](https://github.com/openclaw/openclaw/issues/101793)、[#192688](https://github.com/openclaw/openclaw/issues/192688)、[#195397](https://github.com/openclaw/openclaw/issues/195397)。

- **升级流程破坏了用户信任。**  
  多个用户明确表示 CLI 更新可用，但 Control UI 更新失败；或更新过程中因 Doctor、旧 session store、任务计划程序权限错误而失败。参见 [#211931](https://github.com/openclaw/openclaw/issues/211931)、[#205202](https://github.com/openclaw/openclaw/issues/205202)、[#207674](https://github.com/openclaw/openclaw/issues/207674)。

- **长会话和记忆功能价值高，但规模扩大后性能明显下降。**  
  用户希望保留长期上下文，同时期待检索、压缩和 flush 快速完成。当前实现中，完整 transcript 扫描、重复 KNN 距离计算和大型 memory corpus 容量中止均影响实际使用。参见 [#185111](https://github.com/openclaw/openclaw/issues/185111)、[#182143](https://github.com/openclaw/openclaw/issues/182143)、[#196505](https://github.com/openclaw/openclaw/issues/196505)。

### 7.2 满意点与积极反馈

- 最新 Beta 版本对**首回合保留、重启后续接和子任务恢复**的改进受到关注，说明现有用户高度认可会话连续性方向。
- [#214877](https://github.com/openclaw/openclaw/pull/214877) 获得较多关注，表明 Knowledge 与 Notion 的结合有明确使用需求。
- [#138990](https://github.com/openclaw/openclaw/issues/138990) 的 checkpoint/yield 请求体现了用户对**长任务可观察性**的认可：他们不是要求 OpenClaw 无限制阻塞，而是希望系统主动汇报并让出控制权。
- UI 和移动端细节修复——如聊天启动延迟、语音首词、Steer 操作保留、iOS 重复状态通知——虽然单项影响有限，但直接影响日常使用体验。

### 7.3 主要不满意点

- 一些用户已经明确标记问题为 `stale`，说明他们认为维护响应不足。
- 多项问题需要产品决策或维护者审查，而不是单纯代码修复。
- 症状与根因之间常有“错位”：例如 session writer claim 错误掩盖实际认证失败，stub 错误掩盖子智能体截断原因。参见 [#152659](https://github.com/openclaw/openclaw/issues/152659)。
- 对高风险配置和凭据操作，审批摘要不充分；用户不仅需要“能否执行”，还需要看清究竟会执行什么。参见 [#215688](https://github.com/openclaw/openclaw/pull/215688)。

---

## 8. 待处理积压

### 8.1 建议优先处理的高优先级 Issue

1. **[#207162](https://github.com/openclaw/openclaw/issues/207162) — SQLite WAL 损坏 / P0**
   - `no-new-fix-pr`、`needs-maintainer-review`
   - 建议：优先完成最小复现，明确 WAL 文件所有权、轮转和恢复策略。

2. **[#200224](https://github.com/openclaw/openclaw/issues/200224) — 心跳配置迁移 / P0**
   - `no-new-fix-pr`、`needs-maintainer-review`
   - 建议：明确稳定版与 Beta 的兼容矩阵，并补充配置迁移测试。

3. **[#181432](https://github.com/openclaw/openclaw/issues/181432) — 1.9 GB RSS / P1**
   - `no-new-fix-pr`、`needs-maintainer-review`
   - 建议：提供可复现的 heap/SQLite profile，分别处理启动常驻对象和消息后增长。

4. **[#155119](https://github.com/openclaw/openclaw/issues/155119) — 子智能体交付丢失 / P2**
   - `no-new-fix-pr`、`needs-maintainer-review`
   - 建议：建立 completion event 幂等键、统一 delivery 状态机，并覆盖权限撤销场景。

5. **[#196512](https://github.com/openclaw/openclaw/issues/196512) — Matrix E2EE 不安全终态 / P1**
   - `no-new-fix-pr`、`needs-maintainer-review`
   - 建议：将启动中断与停止流程改为可回滚操作，避免 crypto store 被永久拒绝。

6. **[#185111](https://github.com/openclaw/openclaw/issues/185111) — 大型会话全量扫描 / P1**
   - `no-new-fix-pr`、`needs-maintainer-review`
   - 建议：让读取层直接使用上下文窗口和分页预算，避免先读取再裁剪。

7. **[#142116](https://github.com/openclaw/openclaw/issues/142116) — Telegram 重启恢复卡死 / P1**
   - 标记 `stale`
   - 建议：重新确认复现环境；恢复流程至少应保证最终收敛而非永久等待。

8. **[#188377](https://github.com/openclaw/openclaw/issues/188377) — 长期孤儿 running session**
   - 标记 `stale`
   - 建议：提供安全的归档、取消或 lease recovery 命令。

### 8.2 需要维护者或产品决策的 PR

- [#215636](https://github.com/openclaw/openclaw/pull/215636)：等待作者处理；原生 Claude worktree 需要主机审批，涉及兼容边界。
- [#215666](https://github.com/openclaw/openclaw/pull/215666)：等待维护者安全审查；旧执行审批配置迁移不可静默改变安全策略。
- [#215381](https://github.com/openclaw/openclaw/pull/215381)：等待作者处理；移除 Dreaming 属于大规模产品与兼容性调整。
- [#214877](https://github.com/openclaw/openclaw/pull/214877)：需要补充证明；Notion Knowledge 集成应验证权限和删除同步。
- [#212763](https://github.com/openclaw/openclaw/pull/212763)：仍开放；建议尽快验证浅克隆不会破坏发布解析、标签或回滚流程。
- [#215652](https://github.com/openclaw/openclaw/pull/215652)：需要补充证明；涉及 MCP App iframe 生命周期。

### 8.3 积压风险判断

- 过去 24 小时关闭 219 个 Issue、关闭或合并 261 个 PR，吞吐很高。
- 但 239 个 PR 仍待合并，且高热 Issue 中大量仍标记 `needs-maintainer-review`。
- “高吞吐”尚未完全转化为“低积压”：尤其是会话、记忆、SQLite 和升级链路问题往往跨版本反复出现。
- 建议维护者优先清理 **P0 数据安全、P1 崩溃/消息丢失、安全审批和明确已有 PR 的修复**，再处理 UI 细节与大型功能需求。

## 总结

OpenClaw 今日开发活动非常活跃，两个 Beta 版本集中改善了会话恢复和重启连续性，PR 侧也覆盖了启动、升级、Web UI、移动端和安全审批。但项目健康度的关键风险仍集中在**大型会话内存、SQLite 数据安全、子智能体结果一致性、跨平台升级以及长期 Issue 响应**。若下一阶段能够优先闭环 P0/P1 存量问题并完成安全敏感 PR 审查，项目将从“高频创新”进一步转向“可放心生产部署”；否则，快速迭代规模仍可能放大回归和维护压力。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析报告

**分析日期：2026-12-08｜统计口径：过去 24 小时 GitHub 活动**

## 1. 生态全景

个人 AI 助手与自主智能体生态正处于**“功能扩张向生产可靠性收敛”**的关键阶段：各项目普遍在加强长会话管理、上下文压缩、多智能体委派、渠道集成与审批机制，而不是继续堆叠模型或 Provider。OpenClaw、LobsterAI、QwenPaw、Hermes Agent 保持高吞吐开发，但待合并 PR 分别为 239、34、39 条，显示社区供给充足而集成消化能力承压。与此同时，SQLite/WAL、会话恢复、内存膨胀、任务取消和凭据泄露成为跨项目共性风险，说明下一阶段的竞争壁垒将主要来自**状态一致性、可恢复性和权限可审计性**。整体看，生态仍处于快速迭代期，但只有 OpenClaw、NanoBot 等少数项目已形成稳定版本节奏，多数项目仍需先解决数据安全与发布门禁问题。

---

## 2. 各项目活跃度对比

> “Issue/PR 数”均为过去 24 小时更新量；“待合并”单列，避免将关闭项误判为交付。

| 项目 | Issues | PR | 其中待合并 | Release | 24h 合并/关闭率 | 健康度 |
|---|---:|---:|---:|---|---:|---|
| **OpenClaw** | 500 | 500 | 239 | 2 个 Beta | Issues 43.8%；PR 52.2% | **中高活跃，维护压力高** |
| **NanoBot** | 4 | 20 | 6 | `v0.5.0` | 70% | **良好，最高交付效率** |
| **PicoClaw** | 1 | 6 | 2 | 无 | 66.7% | **中等偏低，stale 积压** |
| **IronClaw** | 1 | 0 | 0 | 无 | — | **稳定但低活跃** |
| **LobsterAI** | 0 | 21 | 1 | 无 | 95.2% | **健康，工程收敛期** |
| **QwenPaw** | 30 | 47 | 34 | 无 | 27.7% | **中高活跃，积压明显** |
| **Hermes Agent** | 50 | 50 | 39 | 无 | 22% | **高活跃，稳定性欠收敛** |
| **OpenHuman** | 2 | 34 | 34 | 无 | 0% | **开发强，交付承压** |

### 活跃度解读

- **吞吐最高：** OpenClaw 以 500 Issue、500 PR 遥遥领先，Hermes Agent、QwenPaw、LobsterAI 构成第二梯队。
- **交付效率最高：** LobsterAI 达到 95.2% 的 PR 合并/关闭率，NanoBot 为 70%。二者更接近“有效收敛”，而非仅增加提交量。
- **积压压力最大：** OpenHuman 34/34、QwenPaw 34/47、Hermes Agent 39/50 的 PR 尚未合并；OpenClaw 绝对积压最大。
- **发布成熟度：** 仅 OpenClaw 和 NanoBot 当日有发布；其中 OpenClaw 发布两个 Beta，NanoBot 发布正式版 `v0.5.0`。

---

## 3. OpenClaw 在生态中的定位

### 3.1 核心优势

1. **生态规模与关注度显著领先**  
   OpenClaw 单日更新 1,000 条 Issue/PR 事件，约为 QwenPaw、Hermes Agent 的十倍量级，是当前个人 Agent 生态中最活跃的参考实现之一。

2. **能力覆盖最完整**  
   已覆盖多渠道、SQLite 会话存储、Web/iOS/TUI、多智能体委派、Skill、MCP、Knowledge、审批、安全策略和自动更新，产品形态更接近“通用 Agent 操作系统”。

3. **发布节奏与生态兼容性较强**  
   当日连续发布 `v2026.12.6-beta.2` 与 `beta.3`，集中改善重启恢复、首回合排队、子智能体结算及分页；并持续提供迁移和升级建议。

4. **社区议题具有生产代表性**  
   小内存 ARM64、Windows/macOS 自托管、跨平台渠道、长任务 checkpoint 等问题，表明用户已进入真实部署阶段，而不只是体验 Demo。

### 3.2 与同类相比的差异

| 维度 | OpenClaw | 同类项目 |
|---|---|---|
| 产品定位 | 通用、多渠道、高度可扩展的 Agent 平台 | NanoBot 偏轻量个人助理；LobsterAI 偏桌面协作与视觉陪伴；OpenHuman 强调本地优先与可审计安全 |
| 技术路线 | 高度模块化，Session/SQLite、MCP、Skills、渠道、审批并行发展 | NanoBot 正快速收敛 SQLite-only；QwenPaw 强调 Runtime/Hub；Hermes 强调 Awareness、Cron 与连接器 |
| 社区规模 | 明显领先，议题与 PR 数量最大 | Hermes、QwenPaw 为高活跃第二梯队；其余更偏小而集中 |
| 优势 | 功能广度、生产场景覆盖、生态反馈量 | 同类项目通常交付更集中，合并率和维护噪声更低 |
| 短板 | 积压严重、P0/P1 闭环不足、跨模块回归压力高 | 同类项目往往发布不足、核心路径仍有未修复阻断 |

### 3.3 生态角色判断

OpenClaw 已是该领域的**事实级基准与能力参照**，但当前更像“高吞吐创新平台”，尚未完全达到“低风险生产基线”。其最大价值是暴露真实生态问题：会话协议、审批语义、SQLite 生命周期和跨渠道一致性；最大风险则是高速变化造成的回归和迁移负担。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求与共同信号 |
|---|---|---|
| **长会话可靠性与上下文压缩** | OpenClaw、NanoBot、LobsterAI、QwenPaw | 避免压缩“假成功”、历史重放、token 成本失控、压缩后仍携带过多上下文；统一压缩事务、checkpoint 与恢复语义。 |
| **会话存储与内存治理** | OpenClaw、NanoBot、LobsterAI、QwenPaw | OpenClaw 面临 1.9 GB RSS 与 WAL 损坏；NanoBot RSS 随完整 transcript 线性增长；LobsterAI 开始限制长期会话资源；QwenPaw 出现迁移后约 30 倍膨胀。 |
| **多智能体结果一致性** | OpenClaw、LobsterAI、QwenPaw、Hermes Agent | 关注最终答案丢失、重复结算、权限继承、任务取消、幂等投递，以及子任务完成事件协议。 |
| **安全审批与可审计执行** | OpenClaw、Hermes Agent、OpenHuman、IronClaw | 不仅要“允许/拒绝”，还要展示实际命令、凭据、MCP 参数和影响范围；Shell、Browser、Worktree 等执行入口必须统一审批。 |
| **渠道可靠性与消息幂等** | OpenClaw、PicoClaw、QwenPaw、Hermes Agent、LobsterAI | Telegram/Signal/Feishu/DingTalk/Weixin/QQ 存在静默丢失、重复投递、重连失效、限流冷却不一致和引用消息丢失。 |
| **跨平台部署与更新** | OpenClaw、PicoClaw、QwenPaw、Hermes Agent | Windows/macOS/ARM64、Docker、容器 readiness、Nix/LaunchAgent 等安装和升级路径成为主要摩擦点。 |
| **长任务可观察性与主动让权** | OpenClaw、NanoBot、Hermes Agent | 用户需要 checkpoint、bounded yield、进度反馈和可取消执行，而不是让 Agent 长时间无反馈阻塞。 |
| **开放协议与工具生态** | NanoBot、QwenPaw、OpenHuman | ACP、stdio、本地客户端、MCP 按需工具说明等正在成为编辑器、CLI 与桌面端接入的标准路径。 |

### 共性结论

生态正在形成四项统一技术原则：

1. **状态机优先于临时修补**：会话、任务、审批与投递都需要显式状态和幂等键。
2. **恢复能力必须可验证**：仅“支持重启恢复”不够，还需覆盖断电、锁竞争、取消和部分提交。
3. **权限必须按能力而非工具名称划分**：Shell、浏览器、MCP、Worktree 等拥有副作用的入口应共享审批模型。
4. **长会话必须按预算读取**：不能先物化完整 transcript，再依靠后置压缩控制成本。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键特征 |
|---|---|---|---|
| **OpenClaw** | 通用个人 Agent、渠道聚合、多智能体、MCP/Skills、Knowledge | 高级个人用户、自托管团队、Agent 开发者 | 高度模块化、多渠道、SQLite 会话体系；能力广但治理复杂 |
| **NanoBot** | 轻量个人助理、ACP、多会话 WebUI、渠道续接 | 个人开发者、极简部署用户、IDE/CLI 用户 | SQLite-only 演进、队列式多轮调度；架构更轻，修复集中 |
| **PicoClaw** | 轻量 Agent、Telegram 场景、Codex 编排探索 | Telegram/嵌入式设备用户、小型自托管用户 | 上游同步与定制前移；代码收敛明显，但发布和维护节奏较弱 |
| **IronClaw** | 通用工具执行与工作区操作 | 重视工具契约和安全边界的个人用户 | 内置 Shell/File 工具；今日几乎无开发活动，安全边界仍待确认 |
| **LobsterAI** | 桌面助手、DSH 多智能体、IM/飞书、动态桌面形象 | 桌面重度用户、远程办公及陪伴型用户 | 桌面客户端、IPC、遥测、远程同步、模型兼容；产品化程度高 |
| **QwenPaw** | Runtime/Hub、Provider 生态、插件链、多 Agent | 容器化部署、Agent 平台和插件开发者 | Core/Console/Channels/Hub 分层；扩展性强，但任务生命周期复杂 |
| **Hermes Agent** | 主动自动化、Awareness、Cron、连接器、Desktop | 自动化重度用户、任务运营者 | Gateway/Cron/Kanban/Profile/SessionDB 分层；后台控制面问题集中 |
| **OpenHuman** | 本地优先、隐私、审批、桌面 Core、Web3 | 注重隐私与可控性的个人用户 | 显式本地策略、审批版本绑定、渠道隔离；安全设计突出但尚未合并交付 |

### 定位差异的本质

- **OpenClaw** 追求“能力最多、入口最广”。
- **NanoBot** 追求“小而完整、标准化接入”。
- **LobsterAI** 追求“桌面产品化与用户体验闭环”。
- **QwenPaw** 追求“可扩展 Runtime 与平台生态”。
- **Hermes Agent** 追求“主动运行、监控和自动任务”。
- **OpenHuman** 追求“本地优先、显式授权和可审计执行”。
- **IronClaw/PicoClaw** 更接近轻量运行层或特定渠道实现。

---

## 6. 社区热度与成熟度

### 6.1 社区热度分层

#### 第一层：高吞吐、强关注

- **OpenClaw**：单日 1,000 条 Issue/PR 更新，社区规模与议题广度领先；高热度伴随高维护压力。
- **Hermes Agent**：50 Issue、50 PR，热点集中在 Canary、Pause、Cron、SessionDB 和 Profile 生命周期。
- **QwenPaw**：30 Issue、47 PR，功能提案与生产缺陷同时高速进入。

#### 第二层：集中冲刺、健康度较好

- **LobsterAI**：21 PR 中 20 个合并或关闭，合并率 95.2%，但无 Issue 和 Release 数据，真实社区反馈仍不足。
- **NanoBot**：20 PR 中 14 个合并或关闭，发布 `v0.5.0`；问题数量少但长会话架构问题较深。

#### 第三层：低频维护或交付转化不足

- **PicoClaw**：6 PR、1 Issue，两项待处理修复均带 `stale`；历史分支在清理，但核心修复合并不足。
- **OpenHuman**：34 PR 全部待合并，安全与隐私改动密集，尚未转化为正式版本。
- **IronClaw**：仅 1 个开放 Issue，无 PR 和 Release，处于稳定观察状态。

### 6.2 项目成熟阶段

| 阶段 | 项目 | 特征 |
|---|---|---|
| **快速迭代期** | OpenClaw、QwenPaw、Hermes Agent、OpenHuman | 功能与架构同时扩张，PR 大量积压，跨模块回归风险高 |
| **质量巩固期** | NanoBot、LobsterAI | 已进入版本化、压缩/存储收敛、专项 Bug 修复阶段 |
| **维护追赶期** | PicoClaw | 上游同步和历史清理推进，但 stale PR 与发布节奏不足 |
| **稳定观察期** | IronClaw | 迭代很少，等待明确安全契约或下一轮功能启动 |

---

## 7. 值得关注的趋势信号

### 7.1 “个人助理”正在变成“长期运行的 Agent 操作系统”

用户期待的不再是一次问答，而是持续数周或数月的常驻 Agent：自动监控、跨渠道接入、定时执行、恢复运行和长期记忆。由此，核心指标从“回答质量”转向：

- 能否可靠恢复；
- 能否解释当前状态；
- 能否安全停止；
- 能否限制成本和资源；
- 能否证明操作范围。

### 7.2 长会话成本将成为核心产品指标

多个项目同时暴露 transcript 物化、压缩失败、迁移膨胀和图片重复上传，说明上下文治理将比增加模型更影响真实体验。未来竞争点包括：

- 按上下文预算分页读取；
- 压缩事务与幂等 checkpoint；
- 历史附件去重；
- 会话内存硬上限；
- 存储迁移的容量预估与回滚。

### 7.3 审批从“功能开关”升级为“可解释的安全界面”

OpenClaw、OpenHuman、Hermes Agent 的共同演进表明，用户要求看到完整命令、MCP 参数、凭据来源和路径影响。审批 UI 将成为 Agent 产品的基础设施，而非附属功能；版本绑定、冲突检测和调用—回复一一对应尤其重要。

### 7.4 主动自动化先于可靠性落地，风险可能放大

Hermes 的 Awareness、Cron，OpenHuman 的 Web3 自动操作，以及各项目的后台子智能体都在推动 Agent 从“等待指令”转向“主动执行”。但 Pause/ESTOP、幂等恢复和权限撤销尚不成熟，短期内不宜在高风险场景启用无人值守写操作。

### 7.5 渠道数量不再是差异化，渠道一致性才是

各项目已广泛接入 Telegram、飞书、钉钉、微信、Signal、Discord 等渠道。下一步价值来自统一语义：空文本、工具调用、引用、限流、断线重连、重放和 `NO_REPLY` 必须跨渠道一致。

### 7.6 ACP 与 MCP 正形成双协议生态

- **MCP** 主要解决 Agent 如何发现和调用工具；
- **ACP** 主要解决外部客户端如何驱动 Agent、查看状态、取消和续接会话。

NanoBot 的 ACP over stdio、QwenPaw 的外部 ACP Runner、OpenHuman 的 ACP Issue 均表明，标准协议接入可能成为下一阶段 Agent 生态连接个人工具、企业 IDE 和自动化平台的关键路径。

### 7.7 开源 Agent 的竞争壁垒正在从模型调用迁移到“工程一致性”

模型和 Provider 已相对商品化。真正形成护城河的是：

1. 状态与数据模型；
2. 恢复与幂等协议；
3. 权限与审批；
4. 观测和成本治理；
5. 跨端、跨渠道的一致体验；
6. 安全且可回滚的升级体系。

---

## 决策建议

### 对技术决策者

- **生产部署优先选择有正式版本、存储迁移明确且修复闭环较快的项目**；OpenClaw 与 NanoBot 当前更接近这一状态，但 OpenClaw 仍需重点验证 SQLite/WAL、升级和子智能体交付。
- **高风险或无人值守场景暂缓依赖主动自动化、Cron、Web3 和 Shell 写操作**，除非已部署统一审批、审计与停止机制。
- 选型时应重点实测：异常重启、重复投递、取消、权限撤销、磁盘膨胀、升级回滚，而不是只比较模型列表和 UI 功能。

### 对 Agent 开发者

建议按以下顺序建设：

1. 定义会话、任务、审批和投递的显式状态机；
2. 所有副作用操作提供幂等键和可审计摘要；
3. 长会话采用分页、预算化读取和资源上限；
4. 将压缩、迁移、恢复设计为可回滚事务；
5. 建立跨渠道语义一致性测试；
6. 最后再扩展主动触发、多智能体和视觉陪伴能力。

**综合结论：** 该生态已从“个人聊天机器人”快速演化为多渠道、多智能体、可执行且长期运行的软件系统。当前真正的分水岭不是功能数量，而是能否把**可靠性、安全边界和一致性**做成平台级默认能力。OpenClaw 仍是规模最大、能力最广的基准，但 NanoBot 与 LobsterAI 已表现出更好的工程收敛效率；QwenPaw、Hermes Agent 和 OpenHuman 则代表未来在 Runtime、主动自动化、本地安全三个方向的高增长路线。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-08

> 数据范围：2026-12-07 ~ 2026-12-08 24 小时窗口 | 数据源：HKUDS/nanobot GitHub Issues / PRs / Releases

---

## 一、今日速览

1. **版本节点落地**：`v0.5.0 "Brand New Day"` 已正式发布（[#7055](https://github.com/HKUDS/nanobot/pull/7055) 合并并打标），README 版本号与发布说明链接同步更新（[#7059](https://github.com/HKUDS/nanobot/pull/7059)）。
2. **合并节奏极高**：24 小时内 PR 更新 20 条，其中 14 条已合并/关闭、6 条待合并；**Issues 仅 4 条（3 活跃 / 1 关闭）**，供给侧产出远高于需求侧，呈现典型的「维护者/核心贡献者驱动的密集冲刺」形态。
3. **今日主线是"会话可靠性"**：多个已合并 PR 集中在**上下文压缩（compaction）失败恢复、长度截断处理、会话持久化（SQLite 替代 JSONL）、WebUI 会话连续性**四个方向，本质是让长会话在生产场景下"不出错、可恢复"。
4. **性能议题首次进入 Issues**：#7062 提出长会话 RSS 随**整份 transcript** 而非缓存条目线性增长，是典型的结构性问题（架构级而非补丁级），社区暂无对应修复 PR。
5. **健康度评估：整体良好偏高**。合并率 70%（14/20），核心贡献者 @chengyongru 单日产出 10+ 条 PR 覆盖 memory/session/webui/runner/mcp 多条线；风险点在于**单点贡献集中度高**，且 #5234（mst 搜索 provider）自 2026-08-03 起挂起近 4 个月无人推进。

---

## 二、版本发布

### 🆕 v0.5.0 — "Brand New Day"

| 项目 | 内容 |
|---|---|
| Release | [v0.5.0](https://github.com/HKUDS/nanobot/releases/tag/v0.5.0) |
| 发布 PR | [#7055 release: prepare nanobot 0.5.0](https://github.com/HKUDS/nanobot/pull/7055)（@Re-bin） |
| 文档同步 | [#7059 docs(readme): link to the v0.5.0 release notes](https://github.com/HKUDS/nanobot/pull/7059) |

**发布主轴：多会话并行（"Keep several conversations moving"）**

- 发行说明以「工作区里同时跑着多条对话」为核心叙事：一条会话在审阅补丁、另一条在规划发布，两条都不阻塞彼此。
- 暗示的能力组合：**Chats 面板 → 通道会话可从 WebUI 继续 → 队列式（queued）多轮调度 → 停止标记与搜索回溯**。

**配套文档更新**
- [#7060 docs(readme): refresh community contributor credits](https://github.com/HKUDS/nanobot/pull/7060)：社区贡献者墙从 **392 → 481** 个独立账号（新增 43 位名单贡献者 + 47 位共同作者），并移除历史遗留的 `claude` 条目。

**⚠️ 前瞻性破坏性变更（已合入、面向 0.5.1）**

[#7052 refactor(storage)!: retire JSONL chat history and per-feature proxy migration for 0.5.1](https://github.com/HKUDS/nanobot/pull/7052)（@Re-bin，标记为 breaking）：

- **0.5.0 曾由 [#6573](https://github.com/HKUDS/nanobot/pull/6573) 恢复 history/proxy 迁移**；自 **0.5.1 起，模型侧与 WebUI 会话统一仅使用 SQLite**。
- **迁移注意**：启动时**不再扫描、不再移动、也不删除**任何旧 JSONL 文件（含分段式 WebUI transcript）。旧数据不会自动清理，需用户自行处理，避免误删。
- 另有 #7049 关于 WebUI 上下文环位置、`#7055` 发布准备等配套收尾。

---

## 三、项目进展（今日已合并 / 关闭的重要 PR）

### 🧠 记忆与上下文压缩（今日最大主线）

| PR | 说明 |
|---|---|
| [#7063 fix(memory): recover from length-truncated archive checkpoints](https://github.com/HKUDS/nanobot/pull/7063) | **p1**。长会话中 reasoning 模型（高/最大 `reasoning_effort`，thinking 与可见输出共享 `max_tokens`）在 `MemoryArchiver.archive()` 触发自动压缩时可能收到 `finish_reason="length"`，导致压缩检查点写入失败。修复后长会话的自动归档不再中途断链。 |
| [#7064 fix(runner): harden length recovery for reasoning exhaustion and truncated tool calls](https://github.com/HKUDS/nanobot/pull/7064) | **仍 OPEN**。#7063 的后续，针对**正常执行循环**（`AgentRunner.run`，覆盖交互式 chat、`/goal`、subagent、Dream），处理 `finish_reason="length"` 的 4 种失败模式：纯推理耗尽、工具调用被截断等。 |
| [#7057 fix(memory): use saved context usage for idle compaction](https://github.com/HKUDS/nanobot/pull/7057) | 空闲压缩原先会用**全量 prompt 重新估算**，长会话在发出摘要请求前就被判定超预算而拒绝。改用会话已保存的 `_last_usage.context_tokens`（恢复时用更小的压缩后 `provider_state` 测量值）作为基线，显著降低长会话被误拒的概率。 |
| [#7056 fix(webui): refresh context estimate after manual and idle compaction](https://github.com/HKUDS/nanobot/pull/7056) | `/compact` 或空闲压缩后，WebUI 输入框的上下文占用估算会**卡在旧快照**上，直到下一次模型请求才更新。修复后手动与空闲压缩均即时刷新估算。 |
| [#7066 fix(session): preserve compaction progress and unblock edits after failure](https://github.com/HKUDS/nanobot/pull/7066) | **仍 OPEN**。此前一次长轮次可能"报告压缩成功、随后归档请求失败"，继续聊天会重放模型已总结过的历史；编辑消息在运行结束后仍报 "busy"。修复方案：保存成功的便携摘要及其 transcript。 |

### ⚙️ 会话与存储性能

| PR | 说明 |
|---|---|
| [#7067 perf(session): avoid redundant transcript drafts on queued turns](https://github.com/HKUDS/nanobot/pull/7067) | 恢复一个已保存的 WebUI 会话，在一次正常成功的队列轮次中原本会发出**四份独立的完整 transcript 草稿**（recovery admission、dispatch、processing、completion）。现在 dispatch 复用 admission 已通过校验的草稿，recovery 只读 header。**队列式会话吞吐显著改善，磁盘/IO 压力下降**。 |
| [#7052 refactor(storage)!: retire JSONL chat history…](https://github.com/HKUDS/nanobot/pull/7052) | 见「破坏性变更」节。 |

### 🖥️ WebUI 体验

| PR | 说明 |
|---|---|
| [#7044 feat(webui): search persisted conversation text and jump to the matching message](https://github.com/HKUDS/nanobot/pull/7044) | Ctrl+K 原先只能搜**已加载**会话的标题/句柄/正文；重载后旧对话中的答案即从搜索中消失。现支持检索持久化存档中的用户消息与回答文本，返回高亮摘要，Enter 直接跳转到匹配行（即使不在最近加载列表内）。 |
| [#7065 feat(webui): mark stopped responses in the conversation](https://github.com/HKUDS/nanobot/pull/7065) | 停止生成后，界面只留下最后一条 prompt 或半截回答而无任何说明。修复后在被终止轮次末尾添加低调的 **"Response stopped"** 分隔线（沿用上下文压缩的视觉样式），且仅在网关确认取消后显示。 |
| [#7049 fix(webui): keep composer context ring inside input unless very narrow](https://github.com/HKUDS/nanobot/pull/7049) | 将上下文环位置（`usageInMeta`）与旧的 `compactControls`（≤512px）阈值解耦，20px 上下文环在常规及中等窄桌面布局下保持在输入框内，仅在极窄时下沉至 `.thread-composer-meta`。 |
| [#7061 feat(webui): add compact group-by and filter toolbar to active chats panel](https://github.com/HKUDS/nanobot/pull/7061) | **仍 OPEN**。活跃对话面板标题与右侧 pin 按钮之间新增 Linear 风格紧凑工具栏：**Group by**（专用 `group-by` 图标）与 **Filter** 两个轻量图标按钮，带 tooltip 与无障碍名称。 |
| [#6714 feat(webui): continue channel conversations from Overview](https://github.com/HKUDS/nanobot/pull/6714) | **仍 OPEN（跨 20 天）**。对应 Linear **NAN-463**「从 WebUI 打开并继续原渠道会话」。修复 Telegram 等渠道发起的会话无法在 WebUI 续接、且回复回原通道会惊扰用户的问题。 |

### 🔌 集成与协议

| PR | 说明 |
|---|---|
| [#7050 feat(acp): let local ACP clients drive nanobot over stdio](https://github.com/HKUDS/nanobot/pull/7050) | 本地 ACP 客户端现在可将 `nanobot acp --workspace <project>` 作为子进程启动：线程内发送 prompt、流式接收回答与工具状态、中途取消、继续同一会话。**无需网关或网络监听**。CLI 参考文档已补充可执行文件与参数。 |
| [#7051 perf(mcp): return server instructions with tool search matches](https://github.com/HKUDS/nanobot/pull/7051) | MCP 工具 schema 本已按需加载，但**每个初始系统提示仍包含所有可达 server 的使用说明**——一个本地文件任务也会收到 issue tracker 指引。改为在 service 描述中保留名称与简短描述，仅在工具搜索命中时才附带完整指引。**显著削减首轮 token 开销**。 |
| [#7069 fix(audio): default OpenAI transcription to gpt-transcribe](https://github.com/HKUDS/nanobot/pull/7069) | OpenAI 转写默认模型由 `whisper-1` 改为 `gpt-transcribe`（`whisper-1` 将于 **2027-02-26** 下线），同时覆盖配置项与适配器直连两种路径。Groq 仍为默认 provider，OpenRouter 保持自身默认。 |

### 📊 整体前进度量

- 已合并/关闭 14 条 PR，覆盖 **6 个功能域**（memory、session/storage、webui、runner、mcp/acp、audio）与 **3 个发布类**。
- 至少 **5 条 PR 直接服务于"长会话可靠性"**（#7063 / #7057 / #7056 / #7066 / #7067），这是 v0.5.0 之后最集中的攻坚方向。
- 相比 v0.4.2 → v0.5.0 的版本跃迁，本轮改动属**质量与可运维性深化**，而非新增大功能面；v0.5.1 大概率以 SQLite 收敛 + 上述修复为主。

---

## 四、社区热点

### 🥇 #7062 — 长会话 RSS 随完整 transcript 线性增长（评论 6 条，24h 内最热）

- 链接：[Issue #7062](https://github.com/HKUDS/nanobot/issues/7062)
- 作者：@LuaRobot | 创建/更新：2026-12-08 | 评论：6
- **信号**：Issue 明确披露由 AI 助手代实例运维方撰写，欢迎此类 AI 报告但可关闭。
- **诉求本质**：会话加载时物化整份 transcript，导致网关常驻内存（RSS）**与历史长度成正比**，而非与缓存条目数成正比。这是**数据结构/架构层问题**，不是调参能解决的。

> **分析**：这是典型的「日志/会话持久层缺少索引与分页」形态。结合今日 #7067（消除冗余 transcript 草稿）与 #7052（SQLite 收敛）看，维护者正处在会话存储重构窗口期——**#7062 极可能成为 0.5.1 存储层重构的下一个主战场**。

### 🥈 #7058 — 让默认 exec 等待时长（`yield_time_ms`）可配置（评论 1 条）

- 链接：[Issue #7058](https://github.com/HKUDS/nanobot/issues/7058)
- 作者：@victor23d | 创建：2026-12-07 → 更新：2026-12-08
- **诉求**：自 [#6385](https://github.com/HKUDS/nanobot/issues/6385) 起，exec 未指定 `yield_time_ms` 时最多等待 1000ms，仍在运行的命令以 session 形式交还。设计意图（不让 agent 卡死在永不返回的工具调用）是合理的，但**后台/非交互场景**被迫承担额外的轮询开销。
- **诉求方向**：提供全局/会话级默认等待时长配置，而不是每次调用硬编码。

### 🥉 #7053 — 整数 message_id 仍破坏 subagent 重载（NapCat / cron 场景）

- 链接：[Issue #7053](https://github.com/HKUDS/nanobot/issues/7053)
- 作者：@shakewingo | 创建：2026-12-07 | 评论：1
- **诉求**：#6882 让 Telegram 发出文本型 id，但核心仍在 [`agent/loop.py#L706`](https://github.com/HKUDS/nanobot/blob/b75e8f749/nanobot/agent/loop.py#L706) **原样透传 `message_id`**，导致整数 id 仍会写入 `SubagentStatus.origin_message_id`，进而破坏 **NapCat 与 cron 任务保存的会话**在重载时的一致性。
- **性质**：典型的**半修复回归**——上游改了，下游类型契约没跟上。

### 其他值得留意

- [#7068 — OpenAI `whisper-1` 将于 2027-02-26 下线](https://github.com/HKUDS/nanobot/issues/7068)（已 CLOSED）：由自动化 agent 提交。**已有修复 PR [#7069](https://github.com/HKUDS/nanobot/pull/7069)**，且 #7068 与 #7069 在 24 小时内完成「报告 → 修复 → 关闭」闭环，是**今日响应效率最高的一组**。
- [#5234 — mst-python 元搜索 provider](https://github.com/HKUDS/nanobot/pull/5234)：自 2026-08-03 开放至今，**近 4 个月零更新**，是全站最长的挂起 PR（详见第八节）。

---

## 五、Bug 与稳定性

按严重程度排列：

| 级别 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 🔴 **高** | [#7053](https://github.com/HKUDS/nanobot/issues/7053) 整数 message_id 未透传规范化，**NapCat 与 cron 保存的会话重载失败**（subagent 状态 `origin_message_id` 类型污染） | OPEN，1 评论 | ❌ **无** |
| 🔴 **高（架构级）** | [#7062](https://github.com/HKUDS/nanobot/issues/7062) 长会话加载物化整份 transcript，RSS 随历史长度线性膨胀 | OPEN，6 评论 | ❌ **无** |
| 🟠 **中高** | 压缩链路 `finish_reason="length"` 导致归档检查点损坏/压缩"假成功" | 已缓解 | ✅ [#7063](https://github.com/HKUDS/nanobot/pull/7063)（已合并）；延伸 #7064（OPEN） |
| 🟠 **中高** | 空闲压缩因全量 prompt 估算超预算而**拒绝压缩长会话** | 已修 | ✅ [#7057](https://github.com/HKUDS/nanobot/pull/7057) |
| 🟠 **中** | 压缩成功后归档请求再失败 → 续聊重放已总结历史；运行结束后编辑仍报 "busy" | OPEN | 🔶 [#7066](https://github.com/HKUDS/nanobot/pull/7066)（待合并） |
| 🟠 **中** | WebUI 上下文占用估算在手动/空闲压缩后不刷新 | 已修 | ✅ [#7056](https://github.com/HKUDS/nanobot/pull/7056) |
| 🟡 **中低** | 队列轮次重复发出 4 份完整 transcript 草稿（IO 放大） | 已修 | ✅ [#7067](https://github.com/HKUDS/nanobot/pull/7067) |
| 🟡 **中低** | 停止生成后界面无终止提示，用户无法判断响应为何中断 | 已修 | ✅ [#7065](https://github.com/HKUDS/nanobot/pull/7065) |
| 🟡 **中低** | OpenAI 默认转写模型 `whisper-1` 将于 2027-02-26 下线 | 已关闭 | ✅ [#7069](https://github.com/HKUDS/nanobot/pull/7069) |
| 🟢 **低（UI）** | 20px 上下文环在中等窄布局下溢出输入框 | 已修 | ✅ [#7049](https://github.com/HKUDS/nanobot/pull/7049) |
| 🟢 **低（可用性）** | Ctrl+K 搜索无法命中未加载会话中的存档文本 | 已修 | ✅ [#7044](https://github.com/HKUDS/nanobot/pull/7044) |

**稳定性判断**：今日 bug 修复**全部围绕长会话与压缩链路**，且多数附带根因分析（#7063/#7066/#7057 均说明"问题 → 为何 → 改了什么"）。**未发现崩溃/安全类事故**，无 P0 级缺陷。当前的真实风险是 **#7053（数据一致性）与 #7062（内存）两项尚无修复**。

---

## 六、功能请求与路线图信号

| 需求 | 来源 | 落地可能性评估 |
|---|---|---|
| **WebUI 继续渠道会话**（从 Overview 打开 Telegram 等渠道对话并续接） | [#6714](https://github.com/HKUDS/nanobot/pull/6714) / NAN-463 | 🔺 **高**。2026-11-18 提 PR，2026-12-08 仍在更新，是与 v0.5.0「多会话并行」主轴**直接对齐**的功能，几乎确定进入 0.5.1。 |
| **活跃对话面板 Group by / Filter 工具栏** | [#7061](https://github.com/HKUDS/nanobot/pull/7061) | 🔺 **高**。纯前端改动、与「多会话并行」叙事同频，今日新建；待 review。 |
| **`yield_time_ms` 默认值可配置** | [#7058](https://github.com/HKUDS/nanobot/issues/7058) | 🟨 **中高**。改动面小（配置项 + 默认值），诉求具体且合理；但会与 #6385 的「防卡死」默认策略产生语义分歧，需维护者裁定默认值（建议保留 1000ms 为默认、允许上调而非下调）。 |
| **长会话内存与 transcript 物化解耦** | [#7062](https://github.com/HKUDS/nanobot/issues/7062) | 🟨 **中高（但工作量大）**。评论数最多（6），且与 #7052 的 SQLite 收敛窗口重叠；预计以架构 issue 形式进入 0.5.1/0.6 路线图，但短期难有完整实现。 |
| **ACP over stdio 本地驱动** | [#7050](https://github.com/HKUDS/nanobot/pull/7050) | ✅ **已合入 v0.5.0**。为后续 IDE/编辑器集成打开口子。 |
| **mst-python 元搜索 provider**（RRF 聚合 DuckDuckGo/Google/Brave/Bing） | [#5234](https://github.com/HKUDS/nanobot/pull/5234) | 🟦 **低（现状受阻）**。P1 标签、4 个月零更新，属外部依赖型集成；需要维护者重新激活或社区接管。 |
| **google-browser-scraper 作为 web_search provider** | [#6499](https://github.com/HKUDS/nanobot/pull/6499) | 🟦 **低**。2026-10-27 提 PR，至今仅一次更新；同属外部 provider 集成，与 mst 呈同类停滞模式。 |
| **MCP 按需下发 server 指引（降低首轮 token）** | [#7051](https://github.com/HKUDS/nanobot/pull/7051) | ✅ **已合入**。为 MCP 场景直接节省系统提示 token，属高 ROI 优化。 |

**0.5.1 路线图预判**：SQLite-only 存储收敛（#7052）+ 会话可靠性修复（#7063/#7064/#7066/#7057）+ WebUI 多会话能力补完（#6714/#7061）+ 检索与停止标记（#7044/#7065）。**#7062 与 #7053 更可能进入 0.6 里程碑**，因为分别涉及存储层重构与跨模块类型契约。

---

## 七、用户反馈摘要

### 真实痛点

1. **长会话是最大的成本项**（[#7062](https://github.com/HKUDS/nanobot/issues/7062)，6 条评论）
   - 运维方视角：网关内存占用随对话历史无限增长，**缓存条目数并非真正的成本驱动因素**。
   - 隐含场景：个人助理的"常驻长期会话"（如每日复盘、持续跟进的客户线程）是这类架构缺陷的典型触发环境。
   - 社区反馈呈现**建设性 + 包容**：报告人主动声明"由 AI 代运维方提交，若不接受可关闭，不会上诉"——社区对 AI 代写 issue 已形成**容忍并规范化**的风气。

2. **agent 不应被工具调用无限期阻塞**（[#7058](https://github.com/HKUDS/nanobot/issues/7058)）
   - 用户**认可** #6385 的设计方向（"我理解为什么：agent 不该困在永不结束的工具调用里"），不满的是**缺少旋钮**。
   - 具体场景：**后台、non-interactive 使用**——无人值守任务每次都要手动补 `yield_time_ms`，配置碎片化成本高。

3. **跨渠道 id 类型不一致导致"存得进、读不回"**（[#7053](https://github.com/HKUDS/nanobot/issues/7053)）
   - 使用场景明确：**NapCat + cron 作业**保存的会话在重载时失败。
   - 核心不满是**"上游改了但下游没跟上"**——#6882 已让 Telegram 发文本 id，用户却仍被整数 id 卡住，怀疑修复不彻底。

4. **压缩链路的"假成功"最伤信任**（[#7064](https://github.com/HKUDS/nanobot/pull/7064) / [#7066](https://github.com/HKUDS/nanobot/pull/7066)）
   - 用户可感知的症状：**系统提示"压缩成功"，但继续聊天时模型又把已总结的内容重放一遍**；运行已结束，编辑消息仍报 "busy"。
   - 这类问题直接摧毁"长会话可信度"，是个人助理场景的核心体验红线。

### 满意度信号

- **#7068 → #7069 在 24h 内完成「上报 → 修复 → 关闭」**，且修复由不同贡献者完成（@joelp22-maker 上报 / @chengyongru 修复），显示**跨贡献者接力顺畅**。
- 多条 PR 主动撰写"问题 → 为何 → 改了什么"三段式说明，说明**维护方重视可复现性与根因归因**，而非打补丁式修复。
- 今日 6 条 Issue 全部带有明确场景、版本锚点（如 #6385、#6882、#6879）与代码行号引用（`agent/loop.py#L706`），**issue 质量显著高于开源项目平均水平**。

### 潜在不满点

- **内部配置缺少全局旋钮**（#7058）：用户被迫在调用点硬编码，属于"框架未暴露策略"的共性抱怨。
- **外部 provider 集成长期停滞**（#5234 近 4 个月、#6499 近 6 周）：PR 提交者体验可能是"提了没人接"，对扩展生态是**负向信号**。

---

## 八、待处理积压

| 项目 | 挂起时长 | 风险 | 建议 |
|---|---|---|---|
| [#5234 feat(agent): integrate mst-python as metasearch provider](https://github.com/HKUDS/nanobot/pull/5234) | **自 2026-08-03，约 4 个月** | 🔴 **最高**。P1 标签的新 provider，零更新无评论；要么重新激活，要么明确关闭并转交社区 | 维护者本周内给出明确状态；若依赖外部包停滞，建议转交社区或降级为实验性 provider |
| [#6499 feat(web): add google-browser-scraper as a web_search provider](https://github.com/HKUDS/nanobot/pull/6499) | **自 2026-10-27，约 6 周** | 🟠 高。同类外部 provider 集成，与 #5234 形成"外部集成停滞簇" | 统一评估：设定 provider 准入标准与响应时限，避免长期占用 PR 位 |
| [#7062 长会话 RSS 随 transcript 线性增长](https://github.com/HKUDS/nanobot/issues/7062) | 24h（但为架构级） | 🟠 高。评论最多，**无对应修复 PR** | 打上 `performance` / `architecture` 标签，与 #7052 SQLite 收敛路线合并规划 |
| [#7053 整数 message_id 破坏 subagent 重载](https://github.com/HKUDS/nanobot/issues/7053) | 24h | 🟠 高。**数据一致性类，无修复 PR** | 优先处理：这是 #6882 的收尾，修复面小（`agent/loop.py` 一处类型归一化），性价比最高 |
| [#6714 feat(webui): continue channel conversations from Overview](https://github.com/HKUDS/nanobot/pull/6714) | **自 2026-11-18，约 20 天** | 🟡 中。与 v0.5.0 主轴强相关，且绑定 Linear NAN-463 | 尽快 review；建议纳入 0.5.1 里程碑 |
| [#7064 fix(runner): harden length recovery…](https://github.com/HKUDS/nanobot/pull/7064) | 24h | 🟡 中 | 与 #7063 成对，需一并合入以闭环 `finish_reason="length"` 处理 |
| [#7066 fix(session): preserve compaction progress…](https://github.com/HKUDS/nanobot/pull/7066) | 24h | 🟡 中 | 同上 |
| [#7061 feat(webui): group-by / filter toolbar](https://github.com/HKUDS/nanobot/pull/7061) | 24h | 🟢 低 | 前端改动，风险小 |

---

### 📌 今日结论

**项目健康度：良好（7.5 / 10）**

- ✅ **优势**：v0.5.0 版本节奏稳定；20 条 PR / 4 条 Issue 的产出结构显示维护侧投入充足；今日 6 条 PR 覆盖 6 个功能域且根因分析充分；bug 修复闭环率高（#7068→#7069 为代表）。
- ⚠️ **关注**：① 长会话可靠性是当前唯一的主战场，压缩链路 bug 仍在连续暴露；② #7062（内存）与 #7053（id 类型）两项高价值 issue **尚无修复 PR**，是今日最大缺口；③ 外部 provider 集成（#5234 停滞 4 个月、#6499 停滞 6 周）形成积压簇；④ 单日贡献高度集中于 @chengyongru（10+ PR），存在 bus factor 风险。
- 🔭 **下一版本信号**：0.5.1 将以 **SQLite-only 收敛 + 长会话可靠性 + WebUI 多会话并行补完** 为主线，架构级优化（#7062）与跨模块类型契约治理（#7053）建议提前立项。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**日期：2026-12-08**  
**统计窗口：过去 24 小时**  
**数据来源：PicoClaw GitHub**

## 今日速览

- 过去 24 小时共更新 **1 条 Issue、6 条 PR**，其中 **1 条 Issue 已关闭，4 条 PR 已关闭或合并，2 条 PR 仍待处理**。
- 项目当前没有新版本发布；主要活动集中在历史 PR 收尾、代码同步，以及 Telegram、OpenAI 登录国际化等稳定性与体验修复。
- 今日没有新开 Issue 或 PR，用户直接反馈和社区讨论热度较低；但仍有 **2 条带 `[stale]` 标记的 PR** 长期未获有效处理，反映出积压治理仍有压力。
- 综合来看，项目处于**低发布频率、维护动作有限但存在合并清理进展**的状态。短期健康度评估为**中等偏低**，需关注 stale 积压及 Telegram 消息异常修复能否真正落地。

---

## 版本发布

过去 24 小时无新版本发布。

因此今日没有新增的破坏性变更、迁移要求或版本级功能说明。

---

## 项目进展

### 1. 批量合并历史修复 PR

- [PR #1546 — fix: merge PR #1480 #1479 #1478 #1473 #1467](https://github.com/sipeed/picoclaw/pull/1546)  
  **状态：已关闭**  
  汇总并合并多组既有修复，涉及 5 个历史 PR，属于集中式代码清理，有助于减少长期分散的修复分支。

- [PR #1559 — fix: merge PR #1327 #1319 #1318 #1313](https://github.com/sipeed/picoclaw/pull/1559)  
  **状态：已关闭**  
  汇总并合并另外 4 个历史修复 PR。此次批量收尾显示维护者正在推动旧修复进入主线，但也说明此前 PR 分支管理较为松散。

**进展判断：**  
两个批量 PR 合计覆盖 **9 个历史修复分支**，对代码收敛和降低维护复杂度有正面作用。不过，批量合并本身不等同于已验证新增功能，实际价值仍取决于各子 PR 的测试完整性和回归覆盖。

### 2. 同步上游主线并前移定制改动

- [PR #2810 — Sync with upstream/main (1095 commits) + forward-port magicform customizations](https://github.com/sipeed/picoclaw/pull/2810)  
  **状态：已关闭**  
  该 PR 同步约 **1,095 个上游提交**，并将 6 个 magicform 定制提交适配到上游重构后的目录与模块结构中。涉及 Agent Loop 拆分、`pkg/tools` 重组以及 channel 配置迁移等工作。

**进展判断：**  
这是今日变更范围最大的 PR。其价值主要是提升代码基线新鲜度、降低分叉维护成本，并保持定制功能的连续性。风险在于大规模同步容易引入隐性回归，尤其需要验证 Agent Loop、工具调用、渠道配置和定制逻辑之间的兼容性。

### 3. Telegram Codex 编排功能 PR 关闭

- [PR #2379 — Feature/telegram codex orchestrator](https://github.com/sipeed/picoclaw/pull/2379)  
  **状态：已关闭**  
  该 PR 涉及 Telegram 场景下的 Codex 编排能力，但当前摘要未提供具体实现细节，也没有明确说明关闭原因或功能是否已由其他实现替代。

**进展判断：**  
关闭该 PR 本身不代表对应能力进入主线，也无法仅凭关闭状态确认功能已废弃。更合理的解读是：该提案未以当前形式完成合并，后续仍需由维护者确认需求是否继续保留。

### 今日整体推进程度

- 共关闭或合并 **4 条 PR**，其中 **2 条为批量修复汇总 PR，1 条为大规模上游同步，1 条为功能提案**。
- 可以确认的是，历史分支清理和上游同步工作取得进展。
- 但两条仍开放的核心修复——Telegram 消息与限流问题、巴西葡萄牙语本地化——尚未显示合并结果，实际用户侧改善暂不能计入已发布能力。

---

## 社区热点

### Issue #3470：LLMTR 作为内置 OpenAI 兼容提供商

- [Issue #3470 — Add LLMTR as an OpenAI-compatible provider](https://github.com/sipeed/picoclaw/issues/3470)  
  **状态：已关闭｜标签：stale、Feature｜评论：3｜点赞：0**

**诉求：**  
用户希望 PicoClaw 在模型目录中提供具名的 `llmtr` provider。LLMTR 提供 OpenAI 兼容端点 `https://llmtr.com/v1`，用户虽然可以通过自定义 OpenAI-compatible endpoint 使用，但希望获得更直接的内置支持。

**社区意义：**  
这是过去 24 小时唯一更新的 Issue，也是评论数最多的条目。该请求反映出用户对**多模型、多网关统一接入**的需求：除了“技术上能配置”，还希望 PicoClaw 提供更完整的服务目录与开箱即用体验。

**处理结果与限制：**  
Issue 因 stale 被关闭；当前数据没有显示已有关联 PR，也没有任何 LLMTR 内置 provider 的合并证据。因此该需求目前应视为**尚未实现或至少未确认落地**。

### PR #3482：Telegram 孤儿反馈与限流冷却修复

- [PR #3482 — fix(telegram): stop orphaned feedback and honor flood cooldowns](https://github.com/sipeed/picoclaw/pull/3482)  
  **状态：待合并｜标签：stale｜评论与点赞数据未提供**

**关注原因：**  
这是今日两个待处理 PR 中更直接影响运行稳定性的一个。PR 针对：

- 已完成任务完成后，工具反馈动画仍持续编辑 Telegram 消息；
- 独立发送者忽略 Telegram flood-control 冷却时间；
- 曾出现定时任务结束后，进度消息仍持续编辑近 **9 小时** 的异常现象。

虽然数据没有显示该 PR 的点赞或评论数，但从技术影响面看，它属于今日最值得维护者优先复核的开放事项。

---

## Bug 与稳定性

### 严重：Telegram 完成后仍持续编辑消息，可能形成近 9 小时孤儿反馈

- [PR #3482 — stop orphaned feedback and honor flood cooldowns](https://github.com/sipeed/picoclaw/pull/3482)  
  **状态：开放、stale｜已有修复 PR：是**

**影响：**  
任务或对话回合已经完成，但进度消息仍持续被编辑，可能造成资源浪费、消息状态混乱及用户困扰。PR 描述还指出，独立发送者可能绕过 Telegram 的 flood-control 限制，带来无效 API 请求和限流风险。

**评估：**  
这是当前数据中最明确的稳定性问题。虽然已有针对性 PR，但尚未合并，应视为**已定位、修复待落地**。

### 中等：大规模上游同步带来的潜在回归风险

- [PR #2810 — Sync with upstream/main (1095 commits)](https://github.com/sipeed/picoclaw/pull/2810)  
  **状态：已关闭｜已有专门同步 PR：是**

**影响：**  
约 1,095 个提交及多个模块结构变化带来较高回归风险，重点涉及：

- Agent Loop 拆分后的执行与取消流程；
- 文件系统、集成工具的重组兼容性；
- 渠道配置迁移；
- magicform 定制逻辑前移后的行为一致性。

**评估：**  
这是潜在回归面，而非已确认 Bug。由于相关同步 PR 已关闭，实际结果需要以主线测试、CI 和发布后反馈为准。

### 低：巴西葡萄牙语 OpenAI 登录文案不完整

- [PR #3478 — translate device code labels into Brazilian Portuguese](https://github.com/sipeed/picoclaw/pull/3478)  
  **状态：开放、stale｜已有修复 PR：是**

**影响：**  
OpenAI 登录界面中的设备代码相关文案存在部分英文残留，涉及操作项和对话框标签。用户可以理解，但会降低本地化完整度与使用流畅性。

**评估：**  
属于非阻断性 UI/i18n 问题，已有明确修复 PR，但仍未合并。

### 今日新增崩溃或回归报告

过去 24 小时没有新开的 Bug Issue，也没有新的崩溃报告记录。当前问题主要来自存量 Issue/PR 的更新与关闭。

---

## 功能请求与路线图信号

### 1. 增加 LLMTR 具名 provider

- [Issue #3470 — Add LLMTR as an OpenAI-compatible provider](https://github.com/sipeed/picoclaw/issues/3470)  
  **当前状态：已关闭，未见实现 PR**

用户提出在模型目录中内置 `llmtr`，并通过 OpenAI-compatible endpoint 提供统一访问。其核心诉求不是引入新的协议，而是：

- 扩充内置模型与网关目录；
- 降低自定义端点配置成本；
- 为多供应商用户提供一致的配置体验。

**下一版本可能性：中等偏低。**  
需求明确且实现技术上可复用 OpenAI-compatible provider，但 Issue 已因 stale 关闭，且没有对应 PR 或维护者承诺。建议维护者明确：是否支持“社区 provider 目录”、是否优先建设通用自定义 provider 机制，或仅选择性增加特定服务商。

### 2. Telegram Codex 编排能力

- [PR #2379 — Feature/telegram codex orchestrator](https://github.com/sipeed/picoclaw/pull/2379)  
  **当前状态：已关闭**

该提案释放出 PicoClaw 正在探索“Telegram + Codex/Agent 编排”的产品方向。不过，由于缺少完整描述、评论和合并记录，无法确认该能力是否进入后续路线图。

**下一版本可能性：待确认。**  
若未来重新推进，优先级可能高于单一服务商接入，因为它更接近差异化场景能力；但当前没有足够证据表明已进入开发排期。

### 3. Telegram 生命周期与限流治理

- [PR #3482 — Telegram 消息生命周期与 flood cooldown 修复](https://github.com/sipeed/picoclaw/pull/3482)  
  **当前状态：开放、stale**

**下一版本可能性：较高。**  
问题边界清晰、已有修复实现，且直接涉及消息 API 成本、任务结束后的状态一致性和限流合规。维护者应优先完成复核与回归测试。

### 4. 巴西葡萄牙语设备登录体验

- [PR #3478 — 巴西葡萄牙语设备代码标签翻译](https://github.com/sipeed/picoclaw/pull/3478)  
  **当前状态：开放、stale**

**下一版本可能性：较高。**  
变更范围小、风险低，适合随下一次国际化或 UI 修复版本快速发布。

---

## 用户反馈摘要

### 明确的使用场景

- [Issue #3470](https://github.com/sipeed/picoclaw/issues/3470) 显示，用户会通过 LLMTR 等 OpenAI-compatible 网关统一访问模型目录。其实际痛点并非“无法连接”，而是**缺少内置 provider 名称与标准化配置**。
- [PR #3482](https://github.com/sipeed/picoclaw/pull/3482) 暴露了 Telegram 定时任务和长回合场景下的真实问题：任务完成后反馈动画没有及时停止，且不同发送者之间的限流冷却未被可靠遵守。

### 满意度与不满意点

- 对 LLMTR 接入而言，用户对“自定义 OpenAI-compatible endpoint 可用”基本满意，但认为缺少具名 provider 会增加配置和发现成本。
- 对 Telegram 体验而言，孤儿式持续编辑和 flood-control 处理不佳，可能直接影响资源消耗、消息可读性和机器人稳定性。
- 巴西葡萄牙语用户已能完成 OpenAI 登录流程，因此问题主要影响体验完整性，而非功能阻断。

### 数据局限

今日没有新 Issue，只有 1 条存量 Issue 含 3 条评论；未提供评论正文，因此无法进一步判断用户是否满意、是否已验证修复，或是否存在替代方案反馈。

---

## 待处理积压

### 1. Telegram 稳定性修复长期停留

- [PR #3482 — fix(telegram): stop orphaned feedback and honor flood cooldowns](https://github.com/sipeed/picoclaw/pull/3482)  
  **开放天数：自 2026-11-30 起约 8 天｜带 stale 标签｜尚未合并**

这是当前积压中优先级最高的事项。问题包含近 9 小时持续编辑消息和限流处理异常，且已有明确修复，建议维护者尽快完成代码审查、测试和合并决策。

### 2. 巴西葡萄牙语本地化修复未处理

- [PR #3478 — translate device code labels into Brazilian Portuguese](https://github.com/sipeed/picoclaw/pull/3478)  
  **开放天数：自 2026-11-29 起约 9 天｜带 stale 标签｜尚未合并**

变更小、风险低，但长期未获处理。建议与下一轮 i18n 清理合并，避免零散小 PR 持续占用积压空间。

### 3. LLMTR provider 请求被 stale 关闭

- [Issue #3470 — Add LLMTR as an OpenAI-compatible provider](https://github.com/sipeed/picoclaw/issues/3470)  
  **创建于 2026-11-14｜关闭于过去 24 小时｜无明确实现 PR**

该 Issue 代表一类潜在共性需求：用户希望以开箱即用方式接入更多 OpenAI-compatible 服务。建议不要仅以关闭处理，而应明确是否通过通用 provider 插件机制、模型目录扩展或供应商白名单来满足。

### 4. 多个历史功能与修复 PR 已关闭，但功能状态不透明

- [PR #2379 — Feature/telegram codex orchestrator](https://github.com/sipeed/picoclaw/pull/2379)
- [PR #2810 — 上游同步及 magicform 定制前移](https://github.com/sipeed/picoclaw/pull/2810)
- [PR #1546 — 合并 5 个历史修复](https://github.com/sipeed/picoclaw/pull/1546)
- [PR #1559 — 合并 4 个历史修复](https://github.com/sipeed/picoclaw/pull/1559)

这些条目表明历史 PR 清理正在推进，但也暴露出提交长期滞留、分支策略不统一的问题。建议维护者在关闭旧 PR 时记录其替代 PR、合并提交或放弃原因，降低贡献者判断成本。

---

## 项目健康度结论

**综合评估：中等偏低**

- **正面信号：** 今日关闭了 4 条 PR，完成两批历史修复分支的集中收尾，并推进了约 1,095 个提交的上游同步；没有新版本，也没有新增崩溃报告。
- **主要风险：** 两条仍开放的关键修复均被标记为 stale，其中 Telegram 问题直接涉及长期运行稳定性和 API 限流；LLMTR 功能请求则在未明确落地路径的情况下关闭。
- **维护建议：** 优先复核并合并 [PR #3482](https://github.com/sipeed/picoclaw/pull/3482)，随后处理 [PR #3478](https://github.com/sipeed/picoclaw/pull/3478)；同时建立明确的 stale 清理规则，并在关闭功能 Issue 时补充后续实现或替代方案。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报

**日期：2026-12-08**  
**数据范围：过去 24 小时 GitHub Issues、PR 与 Releases 更新**

## 今日速览

过去 24 小时内，IronClaw 共更新 **1 条 Issue**，无新增或更新的 Pull Request，也未发布新版本。  
唯一活跃事项为 Issue **#8175**，反馈 `shell` 工具可以写入工作区之外，而 `write_file` 会拒绝该操作，且文档未明确这一限制仅适用于文件工具。  
当前开发活动较低，暂无合并、关闭或待合并 PR，也无版本发布可供评估。  
项目整体健康度暂评为 **稳定但低活跃**：今日没有明确推进中的代码变更，主要风险集中在工具权限边界不一致及文档说明不完整。

---

## 项目进展

过去 24 小时内：

- **合并 PR：0 条**
- **关闭 PR：0 条**
- **待合并 PR：0 条**
- 今日没有可确认的功能新增、Bug 修复或重构进展。

当前唯一活跃 Issue 是 QA 对内置工具写入范围行为的核验，尚未形成对应修复 PR：

- [Issue #8175 — Shell tool writes outside the workspace where write_file refuses](https://github.com/nearai/ironclaw/issues/8175)

该问题若确认属于设计偏差，可能需要同步处理工具实现、权限策略和用户文档；目前还不能计入已解决进展。

---

## 社区热点

### Issue #8175：Shell 与文件写入工具的工作区限制不一致

- **状态：** Open
- **作者：** [@Android-Login-Analysis](https://github.com/Android-Login-Analysis)
- **最近更新：** 2026-12-07
- **评论数：** 1
- **反应数：** 0
- **链接：** [nearai/ironclaw#8175](https://github.com/nearai/ironclaw/issues/8175)

**背景与诉求：**

该 Issue 指出，在 `ironclaw-v1.4.1`、提交 `b011eb3` 环境中：

- `builtin__write_file` 会拒绝写入工作区之外的路径；
- `builtin__shell` 却能够执行工作区之外的写入操作；
- 文档没有明确说明工作区路径限制仅对 file tools 生效。

**社区信号：**

- 这是过去 24 小时唯一更新的 Issue，贡献了全部 Issue 活跃度。
- 只有 1 条评论、0 个 👍，尚未形成广泛讨论，因此更准确的定性是 **唯一活跃问题**，而不是高热度热点。
- 用户核心诉求不是单纯扩展 Shell 能力，而是要求明确、可预测且可审计的工具安全边界：同名或相近的写入能力不应产生未文档化的行为差异。

---

## Bug 与稳定性

### 中等：`shell` 与 `write_file` 的工作区写入限制不一致

- **Issue：** [#8175](https://github.com/nearai/ironclaw/issues/8175)
- **影响范围：** 内置 `builtin__shell` 与 `builtin__write_file` 的路径权限行为
- **严重程度：** **中等**
- **类型：** 权限边界不一致 / 文档与实际行为不匹配
- **是否有修复 PR：** **暂无**

**风险分析：**

1. 用户可能误以为所有文件写入工具均受工作区限制。
2. Shell 绕过限制会扩大 Agent 可修改的文件范围，可能影响宿主环境、项目目录或用户数据。
3. 如果这是有意设计，则主要缺陷在文档；如果并非设计意图，则需要修复 Shell 工具的路径校验。
4. Issue 尚未获得 👍 或更多评论，暂不能据此判断影响面，但涉及安全边界，仍建议维护者优先确认预期行为。

今日未收到崩溃、进程异常、数据损坏或明确版本回归报告。

---

## 功能请求与路线图信号

今日没有独立提出新功能的需求，也没有关联 PR 可用于判断版本规划。

不过，Issue [#8175](https://github.com/nearai/ironclaw/issues/8175) 隐含了以下改进方向：

1. **统一工具权限模型**  
   明确 `shell`、文件工具及其他具有文件副作用的工具是否共享同一工作区边界。

2. **增加路径安全校验**  
   对 Shell 中的重定向、常见写文件命令及脚本触发的写入行为进行限制或显式授权。

3. **补充安全文档**  
   在工具说明中明确：
   - 哪些操作受工作区限制；
   - Shell 是否允许访问工作区外路径；
   - 用户应如何配置额外授权目录。

4. **增加 QA 回归用例**  
   同时覆盖 `builtin__write_file` 与 `builtin__shell`，验证两者在路径穿越、绝对路径、符号链接及子进程写入等场景下的行为。

由于当前 **无待合并 PR、无新 Release**，无法判断这些事项是否已进入下一版本开发计划。可视为下一轮修复或文档更新的候选信号，但尚无明确排期证据。

---

## 用户反馈摘要

Issue [#8175](https://github.com/nearai/ironclaw/issues/8175) 暴露出的主要用户痛点是：

- **安全预期不清晰：** 用户无法从现有文档判断工作区限制是否只适用于 `write_file`。
- **工具行为不一致：** 两个内置工具都能写入文件，但路径约束不同，增加误用和越界操作风险。
- **可预测性不足：** 对 Agent 工具而言，明确的权限边界比单纯提供更多能力更重要。
- **QA 关注实际语义：** 报告直接对比两个内置工具，体现出用户希望工具能力有统一、明确且可验证的契约。

当前评论样本仅有 1 条，尚不足以总结更广泛的满意度趋势；也没有足够反馈证明用户对 `ironclaw-v1.4.1` 整体体验满意或不满意。

---

## 待处理积压

过去 24 小时没有新增 PR，也没有提供足够的历史 Issue 列表来可靠识别长期未响应的积压事项。

当前可确认的待处理事项为：

- [Issue #8175 — Shell tool writes outside the workspace where write_file refuses](https://github.com/nearai/ironclaw/issues/8175)
  - 状态：Open
  - 自 2026-11-29 创建，至 2026-12-07 仍有更新；
  - 仅 1 条评论、0 个 👍；
  - 暂无修复 PR；
  - 建议维护者尽快确认这是预期设计还是权限漏洞，并明确给出文档修订或代码修复方案。

---

## 项目健康度结论

**综合状态：稳定、低活跃，存在一个待确认的工具权限边界问题。**

今日没有代码合入与版本发布，因此不能报告明确的功能迭代速度。Issue [#8175](https://github.com/nearai/ironclaw/issues/8175) 涉及文件写入安全与文档一致性，虽然尚未形成社区热点，但优先级可能高于一般 QA 报告。建议下一步优先完成行为确认、补齐文档或修复实现，并增加跨工具的权限回归测试。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**日期：2026-12-08**  
**数据范围：过去 24 小时 GitHub 更新**  
**仓库：** [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

---

## 1. 今日速览

LobsterAI 今日保持高强度开发，过去 24 小时共更新 **21 个 PR**，其中 **20 个已合并或关闭、1 个仍待合并**，整体推进节奏较快。  
今日没有新增或活跃 Issue，也没有发布新版本，说明当前工作主要集中在代码合并、功能完善和稳定性收尾，而不是社区问题处理。  
主要进展覆盖 **DSH 子智能体委派、模型选择与上下文压缩、飞书消息链路、远程同步、长期会话资源治理、桌面动态形象** 等方向。  
其中 [PR #3312](https://github.com/netease-youdao/LobsterAI/pull/3312) 是唯一待合并的功能型 PR，包含自定义动态桌面形象等较大范围的能力建设。  
综合来看，项目技术活跃度较高、功能面继续扩张，但今日缺少公开 Issue 和 Release 数据，暂不能据此判断正式版本的发布节奏及真实用户反馈强度。

---

## 2. 版本发布

过去 24 小时**无新版本发布**。

今日出现多个名称为 `Liuzhq/2026.12.4` 的分支型 PR，包括：

- [PR #3332](https://github.com/netease-youdao/LobsterAI/pull/3332)
- [PR #3325](https://github.com/netease-youdao/LobsterAI/pull/3325)
- [PR #3322](https://github.com/netease-youdao/LobsterAI/pull/3322)
- [PR #3318](https://github.com/netease-youdao/LobsterAI/pull/3318)

这些 PR 名称显示项目可能正在围绕 **2026.12.4** 分支进行集成或发布准备，但数据中尚无对应 Release，因此不能确认具体发布时间、版本内容或升级要求。

---

## 3. 项目进展

### 3.1 DSH 智能体与模型运行机制

- [PR #3334](https://github.com/netease-youdao/LobsterAI/pull/3334)  
  **feat(dsh): unify subagent delegation, anchor standing rules, and surface file sync issues**  
  统一 DSH 的同智能体和专业智能体委派路径，将调用统一收敛到 `subagent` 工具，并强化常驻规则与文件同步异常提示。这有助于减少委派行为不一致，提高代理执行的可控性。

- [PR #3333](https://github.com/netease-youdao/LobsterAI/pull/3333)  
  **fix(dsh): harden model selection, compaction pressure, and legacy context**  
  改进模型选择配置的持久化和并发保护，清理旧模型预设偏好，并广播模型变更事件；同时强化上下文压缩压力处理及旧上下文兼容。

- [PR #3330](https://github.com/netease-youdao/LobsterAI/pull/3330)  
  **fix(compaction): cap default retain budget and calibrate CJK tail pricing**  
  为默认上下文保留预算设置上限，并校准中文尾部内容的计费估算。该调整直接针对压缩后上下文过大、额外积分消耗偏高的问题。

- [PR #3320](https://github.com/netease-youdao/LobsterAI/pull/3320)  
  **perf(dsh): reuse visible images for repeated reads**  
  重复读取相同图片时复用当前请求中已经可见的图片，避免反复上传像素数据，缓解图像请求预算过早淘汰缓存的问题。

- [PR #3317](https://github.com/netease-youdao/LobsterAI/pull/3317)  
  **fix(dsh): unify session deletion receipts and safe native file cleanup**  
  合并重复的会话删除与排除清理路径，并强化原生文件清理的安全性，降低重复删除记录和残留文件风险。

### 3.2 决策模型与多模型兼容

- [PR #3287](https://github.com/netease-youdao/LobsterAI/pull/3287)  
  **feat(decision-model): 支持 Clef 等兼容模型的配置、拉取与测试**  
  将自定义决策接口固定的 `jev-latest` 改为可配置模型 ID，支持拉取模型列表、测试当前草稿，并为 TypeSafe、OpenRouter 和自定义接口复用模型发现逻辑。

- [PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)  
  **feat(decision-model): support configurable System One models and discovery**  
  在 #3287 基础上继续完善 System One 决策模型配置、模型发现、界面交互及旧配置迁移，支持 Jev、Clef 和其他兼容模型，不再受厂商白名单限制。

### 3.3 IM、飞书与桌面协作链路

- [PR #3326](https://github.com/netease-youdao/LobsterAI/pull/3326)  
  **fix(im): restore image generation and delivery after a session reset**  
  修复 IM 会话通过 `/new` 重置后图片生成及交付失效的问题；绑定登录账户的媒体偏好，并返回经验证的文件链接，使智能体能够继续完成生成结果交付。

- [PR #3324](https://github.com/netease-youdao/LobsterAI/pull/3324)  
  **fix(im): restore scoped Feishu history and quoted links**  
  恢复飞书历史消息读取和引用内容传递，让模型能够获取连接前的消息、引用起点及富文本链接，同时保留原始用户指令。

- [PR #3327](https://github.com/netease-youdao/LobsterAI/pull/3327)  
  **perf(cowork): improve follow-up delivery, history prefetch, and sync stability**  
  为后续任务引入乐观提交状态、桌面端确定性请求 ID、提交回执查询与幂等重试去重，并改善历史预取和同步稳定性，降低 IPC 结果不确定导致的重复提交。

- [PR #3323](https://github.com/netease-youdao/LobsterAI/pull/3323)  
  **feat(remote): improve legacy batch sync details and file retry**  
  完善历史任务批量同步的分类和状态说明，区分可同步、本地独占及不兼容记录，并改进文件同步重试。

### 3.4 资源治理、遥测与体验优化

- [PR #3319](https://github.com/netease-youdao/LobsterAI/pull/3319)  
  **fix(memory): bound resource retention in long-running sessions**  
  为长期会话增加资源上限：历史文件按需读取，产物缓存最多保留 4 个会话，非当前会话内容最多保留 16 MiB；空闲 DSH 会话按活跃顺序回收，并释放后台页面资源。

- [PR #3321](https://github.com/netease-youdao/LobsterAI/pull/3321)  
  **fix(telemetry): throttle remote memory snapshots and idle tree polls**  
  降低远程内存快照与空闲进程树轮询频率，避免遥测量额外增长约 53%～150%，并修正高负载冷却机制中的缺陷。

- [PR #3328](https://github.com/netease-youdao/LobsterAI/pull/3328)  
  **fix(artifacts): center the deploy button icon and label**  
  修复产物部署按钮图标和文字未居中的视觉问题。

- [PR #3331](https://github.com/netease-youdao/LobsterAI/pull/3331)  
  **fix(renderer): remove the automatic new-user trial popup**  
  移除“新用户专享 ¥0.01 解锁 1000 积分”的自动弹窗及其触发、展示频控和点击埋点，但保留用户主动从侧栏或账号菜单进入试用活动的路径。

### 3.5 桌面动态形象

- [PR #3312](https://github.com/netease-youdao/LobsterAI/pull/3312) — **OPEN**  
  **feat(companion): add custom animated desktop companions**  
  新增自定义动态桌面形象能力，包括角色设定确认、九组动作动画生成、本地图集管理、透明背景与底色处理、生图模型偏好，以及与悬浮球和套件市场的联动。

---

## 4. 社区热点

今日数据中所有 PR 的评论数均为 `undefined`、点赞数均为 `0`，且**没有 Issue 更新**，因此无法形成严格意义上的“评论最多”榜单。按功能影响范围和社区参与价值，值得关注的项目如下：

1. [PR #3312 — 自定义动态桌面 companions](https://github.com/netease-youdao/LobsterAI/pull/3312)  
   - 今日唯一仍开放的 PR，功能覆盖形象设计、动作动画、悬浮球菜单和素材管理。  
   - 背后的核心诉求是将 AI 助手从纯对话界面延伸为可定制的桌面角色，增强陪伴感、视觉个性化和用户黏性。  
   - 该 PR 涉及本地存储、动画生成、透明图处理、模型偏好和套件联动，验收范围较大，预计仍需进一步收敛边界条件。

2. [PR #3334 — 统一子智能体委派](https://github.com/netease-youdao/LobsterAI/pull/3334)  
   - 代表用户对多智能体协作一致性、权限边界和执行透明度的需求。  
   - “防冒充”和文件同步异常显式化，也反映出重点已从“能委派”转向“委派可控、结果可信”。

3. [PR #3319 — 长期会话资源治理](https://github.com/netease-youdao/LobsterAI/pull/3319)  
   - 直接对应长时间使用、频繁切换会话后的内存增长、页面残留和大型工具产物占用问题。  
   - 这是桌面端稳定性的基础性改进，对重度用户价值较高。

4. [PR #3287](https://github.com/netease-youdao/LobsterAI/pull/3287) / [PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)  
   - 社区诉求集中于摆脱固定模型绑定，允许接入 Clef 等协议兼容模型。  
   - 两个 PR 的连续推进说明多模型兼容被列为明确的近期工程方向。

> 今日没有可量化的点赞或评论热点，因此以上排名主要依据 PR 影响范围和潜在用户价值，而非真实社区互动热度。

---

## 5. Bug 与稳定性

按影响范围和严重程度归类如下：

### 严重：上下文压缩导致额外积分消耗

- [PR #3330](https://github.com/netease-youdao/LobsterAI/pull/3330)  
  DSH 在大上下文场景下保留的压缩后上下文明显高于 OpenClaw，可能导致压缩完成后继续产生较高 token 消耗。  
  **修复状态：已有 fix PR，已关闭。**

### 严重：长期会话资源无界增长

- [PR #3319](https://github.com/netease-youdao/LobsterAI/pull/3319)  
  历史文件预读、闲置浏览器页面、DSH 会话及大型工具图片可能持续占用内存，影响桌面客户端长期稳定性。  
  **修复状态：已有 fix PR，已关闭。**

### 严重：会话删除与原生文件清理重复或不安全

- [PR #3317](https://github.com/netease-youdao/LobsterAI/pull/3317)  
  多次变基后形成重复删除回执和清理路径，增加残留文件、重复操作和状态不一致风险。  
  **修复状态：已有 fix PR，已关闭。**

### 中等：IM 重置后图片生成结果无法交付

- [PR #3326](https://github.com/netease-youdao/LobsterAI/pull/3326)  
  通过 `/new` 重置会话后，媒体偏好可能未绑定，图片生成状态也无法向模型返回有效文件链接。  
  **修复状态：已有 fix PR，已关闭。**

### 中等：飞书历史消息和引用链接丢失

- [PR #3324](https://github.com/netease-youdao/LobsterAI/pull/3324)  
  飞书回复可能缺少引用文本及富文本目标，机器人也无法读取连接前的历史消息。  
  **修复状态：已有 fix PR，已关闭。**

### 中等：模型选择配置竞争及跨窗口缓存陈旧

- [PR #3333](https://github.com/netease-youdao/LobsterAI/pull/3333)  
  模型偏好更新与旧配置清理缺乏原子性，多个窗口可能继续使用缓存中的旧模型。  
  **修复状态：已有 fix PR，已关闭。**

### 中等：重复图片读取造成带宽和请求预算浪费

- [PR #3320](https://github.com/netease-youdao/LobsterAI/pull/3320)  
  相同图片被反复读取时可能重复上传像素，直至旧图片被预算淘汰。  
  **修复状态：已有 performance PR，已关闭。**

### 中等：遥测量可能显著膨胀

- [PR #3321](https://github.com/netease-youdao/LobsterAI/pull/3321)  
  内存快照和进程树轮询原本缺少充分采样或降频，预计可能使日事件量增加 53%～150%。  
  **修复状态：已有 fix PR，已关闭。**

### 低：桌面界面细节

- [PR #3328](https://github.com/netease-youdao/LobsterAI/pull/3328)：部署按钮图标与文字未居中。  
  **修复状态：已有 fix PR，已关闭。**

### 产品体验：新用户自动试用弹窗引发干扰

- [PR #3331](https://github.com/netease-youdao/LobsterAI/pull/3331)：自动弹出低价积分试用活动可能打断首次使用体验。  
  **修复状态：已有调整 PR，已关闭；用户仍可主动进入活动。**

---

## 6. 功能请求与路线图信号

### 明确进入开发阶段

#### 决策模型可配置与兼容模型接入

- [PR #3287](https://github.com/netease-youdao/LobsterAI/pull/3287)
- [PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)

支持 Jev、Clef 以及其他协议兼容模型，允许配置模型 ID、发现候选模型并测试连接，释放了原先固定 `jev-latest` 的限制。该方向很可能进入下一批版本。

#### 自定义动态桌面形象

- [PR #3312](https://github.com/netease-youdao/LobsterAI/pull/3312)

该功能是今日唯一开放 PR，已形成较完整的产品流程，包括形象生成、动作图集、本地管理、悬浮球菜单和生图模型偏好。由于功能范围较大，其最终合入时间和拆分方式仍存在不确定性。

### 高概率进入后续版本

#### 更统一、可靠的多智能体委派

- [PR #3334](https://github.com/netease-youdao/LobsterAI/pull/3334)

统一委派入口、明确常驻规则并展示文件同步问题，说明多智能体协作正在成为核心能力，而非附属功能。

#### 模型选择和上下文治理继续完善

- [PR #3333](https://github.com/netease-youdao/LobsterAI/pull/3333)
- [PR #3330](https://github.com/netease-youdao/LobsterAI/pull/3330)
- [PR #3320](https://github.com/netease-youdao/LobsterAI/pull/3320)

模型配置、压缩成本、图片复用被连续调整，表明下一版本可能重点降低长会话成本，并提升模型切换的可靠性。

#### IM 与飞书链路成熟度提升

- [PR #3326](https://github.com/netease-youdao/LobsterAI/pull/3326)
- [PR #3324](https://github.com/netease-youdao/LobsterAI/pull/3324)
- [PR #3327](https://github.com/netease-youdao/LobsterAI/pull/3327)

图片交付、历史引用、后续任务回执及重试去重连续推进，显示远程使用场景正在从基础聊天向复杂任务执行延伸。

### 尚需进一步验证

- [PR #3312](https://github.com/netease-youdao/LobsterAI/pull/3312)  
  动态形象功能涉及图像资产、动画帧、存储与生图流程，可能需要进一步拆分，以降低单次合入风险。

- [PR #3323](https://github.com/netease-youdao/LobsterAI/pull/3323)  
  历史批量同步的分类更加精细，但用户能否清晰理解“跳过原因”和文件重试结果，仍需界面和文档配合。

---

## 7. 用户反馈摘要

今日没有新增 Issue，也没有可提取的 Issue 评论，因此**无法总结真实用户评论中的满意点、不满点或具体使用反馈**。

根据已合并 PR 的问题描述，可间接归纳出以下高价值使用场景：

1. **长会话与大上下文场景**  
   用户持续使用智能体时，关注上下文压缩后的积分成本、重复图片读取、模型切换和历史会话资源占用。对应：
   - [PR #3330](https://github.com/netease-youdao/LobsterAI/pull/3330)
   - [PR #3333](https://github.com/netease-youdao/LobsterAI/pull/3333)
   - [PR #3320](https://github.com/netease-youdao/LobsterAI/pull/3320)
   - [PR #3319](https://github.com/netease-youdao/LobsterAI/pull/3319)

2. **通过 IM 和飞书远程使用智能体**  
   用户需要可靠访问历史消息、引用链接、图片生成结果及后续任务状态。对应：
   - [PR #3326](https://github.com/netease-youdao/LobsterAI/pull/3326)
   - [PR #3324](https://github.com/netease-youdao/LobsterAI/pull/3324)
   - [PR #3327](https://github.com/netease-youdao/LobsterAI/pull/3327)

3. **使用非固定厂商模型**  
   用户希望接入 Clef 等兼容模型，并自行选择和测试模型。对应：
   - [PR #3287](https://github.com/netease-youdao/LobsterAI/pull/3287)
   - [PR #3329](https://github.com/netease-youdao/LobsterAI/pull/3329)

4. **桌面陪伴与视觉个性化**  
   用户希望定制角色形象、动作动画及悬浮球菜单。对应：
   - [PR #3312](https://github.com/netease-youdao/LobsterAI/pull/3312)

5. **首次使用体验干扰**  
   自动弹出积分试用活动可能影响开箱体验，维护者选择保留主动入口、移除自动打扰。对应：
   - [PR #3331](https://github.com/netease-youdao/LobsterAI/pull/3331)

以上属于维护者根据产品行为所作的间接归纳，**不应视为已获得用户评论验证的反馈**。

---

## 8. 待处理积压

### 当前明确待合并

- [PR #3312 — feat(companion): add custom animated desktop companions](https://github.com/netease-youdao/LobsterAI/pull/3312)  
  创建于 2026-12-07，今日仍有更新；是当前唯一开放 PR，也是数据范围内最值得维护者关注的积压项。  
  建议关注：功能验收是否完整、动画资源和透明背景处理是否稳定、本地图集存储容量与清理机制、模型偏好继承及多套件场景。

### 今日没有可报告的长期未响应 Issue

过去 24 小时 Issues 更新为 **0**，数据中也没有历史 Issue 列表，因此无法识别长期未响应的 Issue 或陈旧 PR。建议补充以下字段后再进行积压审计：

- Issue/PR 创建时间与最后更新时间
- 当前标签中的 `stale`、长周期讨论或高优先级标记
- 维护者响应间隔
- 关联里程碑与 Release 目标

---

## 今日健康度评估

| 维度 | 评价 | 依据 |
|---|---|---|
| 开发活跃度 | **高** | 24 小时更新 21 个 PR |
| 合并推进率 | **高** | 20 个已合并或关闭，1 个开放 |
| 功能覆盖度 | **高** | 覆盖智能体、模型、IM、飞书、桌面形象、远程同步 |
| 稳定性治理 | **高** | 集中修复内存、上下文成本、遥测、文件清理和消息链路 |
| 社区互动可见度 | **偏低/数据不足** | 无 Issue 更新，PR 评论与点赞数据缺失 |
| 发布状态 | **无正式发布** | 24 小时内无 Release，存在 2026.12.4 分支迹象 |
| 综合判断 | **健康、偏工程收敛期** | 功能扩张迅速，当前主要压力来自多链路集成、稳定性与发布验证 |

**结论：** LobsterAI 今日呈现高强度、快节奏开发特征，项目重点已从单点功能开发逐步转向多智能体执行、长会话资源治理、模型兼容和远程协作可靠性。短期主要风险是功能面扩张后各链路的组合回归，以及动态桌面形象这一大范围 PR 的验收与拆分；后续应重点观察 `2026.12.4` 是否形成正式 Release，以及 #3312 的合并进度。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**统计日期：2026-12-08**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**  
**数据来源：github.com/agentscope-ai/QwenPaw**

---

## 1. 今日速览

过去 24 小时项目保持高频活跃，共更新 **30 条 Issues** 和 **47 条 PR**，其中 Issue 新开/活跃 **22 条**、关闭 **8 条**，PR 待合并 **34 条**、合并或关闭 **13 条**；**当日没有新版本发布**。  
社区贡献较为活跃，新增了 Desearch 网页搜索、飞书位置消息解析、多 Agent 并行调用、外部 ACP Runner 模型选择等方向的功能提案或实现。  
问题反馈集中在**容器部署、模型参数覆盖、会话存储膨胀、任务取消与异常恢复、凭据泄露**等生产稳定性环节，说明项目正从功能快速扩展进入可靠性加固阶段。  
当前 PR 数量显著高于 Issues 关闭数量，积压较高；结合已有实现判断，下一阶段可能优先推进存储与任务生命周期修复、渠道健壮性、模型配置修正和 Console 体验优化。  
整体健康度评估：**中高活跃、研发吞吐较高，但回归与稳定性压力明显上升，发布节奏偏慢。**

---

## 2. 版本发布

过去 24 小时**无新版本发布**。

近期问题反馈仍主要基于 **2.3.0.post1、2.3.1b2、2.3.1b3** 等开发版本。多个已关闭 Issue 和 PR 显示候选版本正在修复关键缺陷，但在没有正式 Release 的情况下，暂不建议生产环境直接追踪开发分支。

---

## 3. 项目进展

### 3.1 已关闭的重要 PR

以下 PR 已在过去 24 小时内合并或关闭，代表相应修复已进入当前开发链路：

- **修复 Windows 下 pre-commit 的 mypy 检查失败**  
  为 `local_sandbox.py` 的 subprocess options 类型补充 `Any`，修复 Windows 环境出现 10 个 `arg-type` 错误的问题，使 Windows 贡献者能够正常执行文档约定的本地质量门禁。  
  PR：[ #9049](https://github.com/agentscope-ai/QwenPaw/pull/9049) ｜ Issue：[ #9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)

- **自定义 OpenAI-compatible 网关支持 Prompt Cache 参数**  
  允许网关显式声明 `prompt_cache_key`、`prompt_cache_retention` 等缓存能力，解决兼容提供商无法使用相关参数的问题。  
  PR：[ #8061](https://github.com/agentscope-ai/QwenPaw/pull/8061) ｜ Issue：[ #8058](https://github.com/agentscope-ai/QwenPaw/issues/8058)

- **识别网关返回的上下文溢出 400 错误**  
  兼容 Strata 等 OpenAI-compatible 网关对“输入加最大输出超过上下文窗口”的明确报错，避免被误判为普通请求失败。  
  PR：[ #8615](https://github.com/agentscope-ai/QwenPaw/pull/8615)

- **修复 Linux 浏览器探测误选非浏览器程序**  
  默认 URL handler 可能只是桌面环境的链接分发器；修复后 Playwright 不会再将 `kfmclient` 等程序误当作 Chromium。  
  PR：[ #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078) ｜ Issue：[ #9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)

- **支持解析飞书位置消息**  
  将飞书位置卡片转换为包含位置名称、地址和经纬度的可读文本，避免位置消息被内容解析器静默丢弃。  
  PR：[ #9029](https://github.com/agentscope-ai/QwenPaw/pull/9029)

### 3.2 仍在推进的重要 PR

- **Web 搜索新增 Desearch Provider**  
  用户可在 Agent → Tools → Web Search 中选择 Desearch，并使用每个 Agent 独立的凭据存储；搜索结果会映射到 QwenPaw 内置格式。这是今日较明确的新能力扩展。  
  PR：[ #9141](https://github.com/agentscope-ai/QwenPaw/pull/9141)

- **修复异常恢复失败时 Transcript SQLite 连接未关闭**  
  修复孤儿回合恢复失败后未登记连接无法释放的问题，并增加真实临时数据库回归测试。  
  PR：[ #9142](https://github.com/agentscope-ai/QwenPaw/pull/9142) ｜ 对应 Issue：[ #9136](https://github.com/agentscope-ai/QwenPaw/issues/9136)

- **飞书忽略 @所有人消息并恢复配置热加载**  
  拟在高级设置中提供“忽略 @所有人”开关，避免群内广播无差别触发 Bot，同时恢复相关配置重载能力。  
  PR：[ #9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)

- **限制查询错误转储的体积与保留时间**  
  当前查询失败会反复写入完整会话快照，可能在临时目录生成数百 MB 文件；PR 将引入大小、数量、保留期和频率限制。  
  PR：[ #8678](https://github.com/agentscope-ai/QwenPaw/pull/8678)

- **Console Markdown 删除线解析修正**  
  要求使用双波浪号，避免 `600~1500 t/s` 等数值区间被错误解析成删除线并吞掉字符。  
  PR：[ #8961](https://github.com/agentscope-ai/QwenPaw/pull/8961)

- **OpenAI-compatible 模型发现识别 `max_input_tokens`**  
  扩展上下文窗口元数据识别字段，改善第三方网关模型列表的兼容性。  
  PR：[ #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)

- **网站从 Vite SPA 迁移到 Next.js 静态导出**  
  构建产物由 `website/dist` 改为 `website/out`，部署目标仍为 GitHub Pages；这是体量较大的基础设施重构。  
  PR：[ #9110](https://github.com/agentscope-ai/QwenPaw/pull/9110)

此外，Creator / Video Memory 方向有一组集中修复，覆盖 JSON 提取、根主题类型、视频分片尾段限制、JSON Pointer 数组索引校验、空文本块跳过等，体现出插件链正在快速补齐健壮性。相关 PR 包括：[ #8917](https://github.com/agentscope-ai/QwenPaw/pull/8917)、[#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933)、[#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932)、[#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915)、[#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905)、[#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907)。

**整体推进程度：** 今日有 **13 条 PR 合并或关闭**，覆盖部署兼容、渠道、Provider、浏览器、沙箱类型检查和诊断文件治理等多个层面；另有 **34 条待合并 PR**，说明代码吞吐高，但发布整合与审查压力同样显著。

---

## 4. 社区热点

> 数据中 Issue 的 👍 均为 0，因此本节主要依据评论数、开放状态和方案完整性判断热度。

### 4.1 频道在线/离线状态提醒

- **Issue [#9107](https://github.com/agentscope-ai/QwenPaw/issues/9107)**：4 条评论，今日最活跃 Issue。
- 用户希望内置一个可开关的上下线通知：连接成功后发送“QwenPaw 已在线✅”，关闭、重启或掉线时发送“已下线❌”。
- 背后诉求是降低消息发送后的不确定性，帮助用户区分“Agent 正在忙”与“Agent 根本没有运行”。
- 该需求横跨 Core、Console 和 Channels，可能形成独立的通知状态机及配置项。

### 4.2 容器内 Hub readiness 探测失败

- **Issue [#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359)**：3 条评论。
- Docker 容器中的 Hub 因 readiness 探测硬编码 `127.0.0.1` 而触发 `Errno 111`。
- 这是部署链路的核心问题：用户即便按维护者建议覆盖镜像入口并手动安装 Hub，也无法正常启动。
- 诉求集中在探测地址可配置化，以及容器网络语义与宿主机语义解耦。

### 4.3 `qwenpaw task --model` 参数被静默忽略

- **Issue [#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)**：3 条评论。
- CLI 传入的模型覆盖值在 Builder 重新加载 Agent 配置时被丢弃。
- 用户无法可靠地让单次任务使用指定模型，自动化调度和模型路由因此受到影响。
- 这是明确的配置优先级缺陷，可能通过“运行时覆盖层不可被配置重载覆盖”快速修复。

### 4.4 Transcript 存储膨胀约 30 倍

- **Issue [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)**：3 条评论。
- 旧版 `history.db` 为 **203 MB**，迁移至按聊天拆分的 transcript 后，总体积达到约 **6.0 GB**，单个聊天达到 **5.7 GB**。
- 背后是长生命周期实例升级后的数据迁移和存储模型风险，可能造成磁盘耗尽、备份失败及性能退化。
- 该问题应视为高优先级数据安全与容量治理事项。

### 4.5 企业级 Runtime 与远程工具能力

- **Issue [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)**：提出为 Runtime 提供通用远程工具执行能力。
- **Issue [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)**：提议将现有共享空间迁移为 Hub 团队 Runtime。
- 两者均来自已有企业实践拆分，说明社区需求正在从单体本地 Agent 转向**团队级 Runtime、权限隔离、身份保留和远程执行**。
- 这是今日最有路线图意义的方向，但涉及较大的架构调整，短期落地概率低于修复类 PR。

---

## 5. Bug 与稳定性

### 严重级别：S1 / 高优先级

#### 1. API 密钥明文进入对话和工具回显

- **Issue [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)**
- Agent 会在对话回报或工具回显中直接输出渠道 API Key，可能被写入会话记录、截图或转发。
- 当前 File Guard 只能限制文件读取，无法阻止模型复述已读取内容。
- **Fix PR：暂无明确对应 PR。**
- 建议列为最高优先级安全问题：输出出口脱敏、Provider 配置默认掩码、最小化日志暴露，并提供密钥轮换指引。

#### 2. Transcript 迁移后数据体积膨胀约 30 倍

- **Issue [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)**
- 203 MB 旧历史膨胀至约 6.0 GB，单聊天 5.7 GB。
- **Fix PR：暂未见直接对应 PR。**
- 需核查重复索引、附件/base64、事件快照和迁移幂等性，并提供压缩、清理与升级前容量预警。

#### 3. Hub 在 Docker 容器内无法启动

- **Issue [#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359)**
- readiness 探测硬编码 `127.0.0.1`，在容器环境中连接错误端点。
- **Fix PR：当前数据中未见明确对应 PR。**
- 直接影响官方推荐的容器部署路径，属于发布阻断级问题。

### 严重级别：S2 / 稳定性与数据一致性

#### 4. 取消调用仍消耗模型每分钟配额

- **Issue [#9140](https://github.com/agentscope-ai/QwenPaw/issues/9140)**
- 等待并发槽位的请求即使在分发前取消，也可能占用限流配额。
- **Fix PR：暂无明确对应 PR。**

#### 5. 临时读取错误可能在关闭时清空 Token 使用历史

- **Issue [#9139](https://github.com/agentscope-ai/QwenPaw/issues/9139)**
- 存在持久化数据被临时 I/O 异常覆盖的风险。
- **Fix PR：暂无明确对应 PR。**

#### 6. 已取消后端操作会阻塞后续自动记忆写入

- **Issue [#9138](https://github.com/agentscope-ai/QwenPaw/issues/9138)**
- 首个异步记忆任务被取消后，后续队列任务可能无法继续。
- **Fix PR：暂无明确对应 PR。**

#### 7. 通道投递失败会丢失同会话后续请求

- **Issue [#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137)**
- 合批 drain 中首个投递失败，可能影响同一会话已出队的后续请求。
- **Fix PR：暂无明确对应 PR。**

#### 8. 异常回合恢复失败后 SQLite 连接未关闭

- **Issue [#9136](https://github.com/agentscope-ai/QwenPaw/issues/9136)**
- 长期运行可能造成文件描述符和 SQLite 资源泄漏。
- **Fix PR：有，[#9142](https://github.com/agentscope-ai/QwenPaw/pull/9142)，当前待合并。**

#### 9. 取消 Cron 注册可能造成调度器与 `jobs.json` 不一致

- **Issue [#9135](https://github.com/agentscope-ai/QwenPaw/issues/9135)**
- 文件写入后、注册返回前取消任务时，持久化状态与内存调度器可能分叉。
- **Fix PR：暂无明确对应 PR。**

#### 10. 飞书长连接轮换后可能长期失联

- **Issue [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991)**
- 飞书服务端轮换连接后，约 14 分钟没有重连，所有回复报 `CHANNEL_NOT_CONNECTED`。
- **Fix PR：当前数据中未展示明确、完整的重连修复；[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) 主要处理 @所有人与配置重载。**

### 严重级别：S3 / 功能正确性与体验回归

- **CLI 模型覆盖被忽略**：[#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)，暂无明确 fix PR。
- **已输出部分内容后遇到 30 秒流空闲即终止且不重试**：[#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)，暂无明确 fix PR。
- **旧版 `chats.json` 无时区时间导致会话查找和 completion 报错**：[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)，暂无明确 fix PR。
- **Linux 浏览器工具因误判 URL handler 无法启动**：[#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)，已有 fix PR [#9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)，已关闭。
- **Windows pre-commit mypy 失败**：[#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)，已有 fix PR [#9049](https://github.com/agentscope-ai/QwenPaw/pull/9049)，已关闭。
- **自定义 OpenAI-compatible Provider 拒绝 `prompt_cache_key`**：[#8058](https://github.com/agentscope-ai/QwenPaw/issues/8058)，已有 fix PR [#8061](https://github.com/agentscope-ai/QwenPaw/pull/8061)，已关闭。

---

## 6. 功能请求与路线图信号

### 6.1 多个 Chat Agent 并行协作

- **Issue [#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134)**
- 用户希望一个 Agent 在单次请求中并行调用多个 `chat_agents`，无需等待前一个完成。
- 这表明工作流需求正从单 Agent 对话转向**多 Agent 并行任务编排**。
- 目前仅有需求 Issue，缺少后端调度模型、结果合并、取消和失败隔离设计，短期进入正式版本的概率中等。

### 6.2 外部 ACP Agent 支持按 Runner 选择模型

- **Issue [#9128](https://github.com/agentscope-ai/QwenPaw/issues/9128)**
- `delegate_external_agent` 当前总是使用 Runner 默认模型，即使 Runner 已声明模型列表并支持 ACP `session/set_model`。
- 实现边界清晰，已有协议支持基础，短期较适合进入下一版本。

### 6.3 OpenAI Responses API 服务端续传

- **Issue [#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117)**
- 请求支持 `previous_response_id` 与 `store`，避免多轮图像修改反复上传 base64 历史。
- 价值明确，尤其适用于图像密集型 Agent，但需处理会话标识、兼容 Provider、隐私和恢复逻辑，进入下一版本的概率中等。

### 6.4 通用远程工具执行与团队 Runtime

- **Issue [#9143](https://github.com/agentscope-ai/QwenPaw/issues/9143)**
- **Issue [#9130](https://github.com/agentscope-ai/QwenPaw/issues/9130)**
- 目标是让 Agent Runtime 与工具执行环境分离，并将现有共享空间演进为团队拥有的 Runtime。
- 这是一个清晰的架构方向：普通 Runtime 与 Hub Runtime 共用底层能力，团队成员保留真实操作者身份。
- 由于涉及权限、身份、租户隔离和执行沙箱，属于中长期路线图信号，下一版本直接落地的概率较低，但应形成 RFC。

### 6.5 频道上下线提醒

- **Issue [#9107](https://github.com/agentscope-ai/QwenPaw/issues/9107)**
- 需求简单明确，但需要跨 Core 生命周期、Console 配置和 Channels 通知实现。
- 如果拆分为“状态事件 + 可配置通知”，有较高机会进入下一版本。

### 6.6 多项可靠性修复

以下已有明确 PR，最有可能随下一开发版本或补丁版本发布：

- Transcript 恢复失败时关闭连接：[#9142](https://github.com/agentscope-ai/QwenPaw/pull/9142)
- 飞书忽略 @所有人及配置重载：[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)
- 查询错误转储限额：[#8678](https://github.com/agentscope-ai/QwenPaw/pull/8678)
- Desearch 搜索 Provider：[#9141](https://github.com/agentscope-ai/QwenPaw/pull/9141)
- Console Markdown 删除线修正：[#8961](https://github.com/agentscope-ai/QwenPaw/pull/8961)
- OpenAI-compatible 模型元数据修正：[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)

---

## 7. 用户反馈摘要

### 7.1 真实使用场景

- **容器化与平台托管成为主流部署方式**  
  用户不仅在本地 pip / Desktop 环境运行，也将 Hub 部署于 Docker、AgentScope Platform 等环境。容器内 readiness、平台认证和内置终端接入的问题直接影响可用性。  
  相关反馈：[#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359)、[#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)

- **免费模型用户高度关注请求预算**  
  用户反馈免费渠道通常限制在约 20–40 次/分钟，而 `llm_max_qpm` 默认 600 与实际限速严重不匹配；默认重试还会进一步放大请求量。  
  相关反馈：[#9120](https://github.com/agentscope-ai/QwenPaw/issues/9120)、[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)

- **图像与多媒体 Agent 对带宽成本敏感**  
  多轮修改图片时重复上传历史图像造成显著流量浪费，推动 Responses API 增量续传需求。  
  相关反馈：[#9117](https://github.com/agentscope-ai/QwenPaw/issues/9117)

- **长生命周期实例承担更多历史数据**  
  用户已经遇到 Transcript 迁移后数据库放大约 30 倍，说明实际使用并非只停留在短期体验验证阶段。  
  相关反馈：[#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)

### 7.2 主要不满意点

- **配置结果与用户预期不一致**  
  包括 `task --model` 被忽略、Agent 未遵循 `AGENTS.md`、平台终端认证前置条件无法满足、默认 QPM 与免费渠道限制不匹配。  
  链接：[#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)、[#9119](https://github.com/agentscope-ai/QwenPaw/issues/9119)、[#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)、[#9120](https://github.com/agentscope-ai/QwenPaw/issues/9120)

- **生产可靠性细节仍不充分**  
  取消、超时、并发队列、异常恢复等边界场景暴露了多个资源泄漏和状态一致性问题。  
  链接：[#9135](https://github.com/agentscope-ai/QwenPaw/issues/9135)、[#9137](https://github.com/agentscope-ai/QwenPaw/issues/9137)、[#9138](https://github.com/agentscope-ai/QwenPaw/issues/9138)、[#9140](https://github.com/agentscope-ai/QwenPaw/issues/9140)

- **安全边界不足**  
  用户发现密钥可经模型输出泄露，说明“文件读取受保护”并不等同于“敏感信息不会外泄”。  
  链接：[#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)

- **跨平台体验不一致**  
  包括 Windows pre-commit、Linux 浏览器探测、ARM64 UOS Console 卡顿等问题。  
  链接：[#9044](https://github.com/agentscope-ai/QwenPaw/issues/9044)、[#9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)、[#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116)

### 7.3 正向信号

- 首次贡献者 PR 已进入核心功能与质量修复流程，例如 Desearch、飞书行为修复和 Console 解析修复，说明外部贡献通道活跃。  
  链接：[#9141](https://github.com/agentscope-ai/QwenPaw/pull/9141)、[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)、[#8961](https://github.com/agentscope-ai/QwenPaw/pull/8961)
- Windows mypy 与 Linux 浏览器问题均出现对应修复，说明已关闭 Issue 多数有可追踪的代码变更。  
  链接：[#9049](https://github.com/agentscope-ai/QwenPaw/pull/9049)、[#9078](https://github.com/agentscope-ai/QwenPaw/pull/9078)

---

## 8. 待处理积压

### 8.1 长期未关闭且影响较大的 Issue

- **容器内 Hub readiness 硬编码 `127.0.0.1`**  
  创建于 2026-10-21，至今仍未关闭，且属于官方推荐部署路径。  
  Issue：[#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359)

- **Transcript 存储放大约 30 倍**  
  创建于 2026-12-04，目前尚无明确修复 PR，存在磁盘耗尽风险。  
  Issue：[#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)

- **飞书长连接轮换后无法自动恢复**  
  创建于 2026-11-30，经历约 14 分钟无响应，属于渠道可用性问题。  
  Issue：[#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991)

- **旧会话时间戳兼容问题**  
  创建于 2026-12-02，涉及 naive/aware datetime 比较，可能影响旧数据升级后的会话检索和 completion。  
  Issue：[#9024](https://github.com/agentscope-ai/QwenPaw/issues/9024)

- **ARM64 UOS Console 严重卡顿**  
  创建于 2026-12-07，尚无修复 PR 或性能分析结论。  
  Issue：[#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116)

### 8.2 长时间待审 PR

- **飞书忽略 @所有人并恢复配置重载**：2026-12-02 创建，仍待审查，属于用户可感知行为变更。  
  PR：[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)

- **查询错误转储限额与保留策略**：2026-11-11 创建，涉及磁盘占用治理。  
  PR：[#8678](https://github.com/agentscope-ai/QwenPaw/pull/8678)

- **Console 删除线解析修复**：2026-11-27 创建，属于低风险用户体验修复。  
  PR：[#8961](https://github.com/agentscope-ai/QwenPaw/pull/8961)

- **OpenAI-compatible 模型发现上下文窗口修复**：2026-11-29 创建。  
  PR：[#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974)

- **网站迁移至 Next.js 静态导出**：2026-12-07 创建，属于大型基础设施变更，需重点检查构建产物路径、GitHub Pages 部署和搜索/路由回归。  
  PR：[#9110](https://github.com/agentscope-ai/QwenPaw/pull/9110)

### 8.3 维护建议

1. **优先处理安全与容量问题**：API Key 泄露 [#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)、Transcript 膨胀 [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)。  
2. **尽快恢复容器部署主路径**：[#8359](https://github.com/agentscope-ai/QwenPaw/issues/8359)。  
3. **合并已有明确 fix PR，降低开发分支长期漂移风险**：重点关注 [#9142](https://github.com/agentscope-ai/QwenPaw/pull/9142)、[#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022)、[#8678](https://github.com/agentscope-ai/QwenPaw/pull/8678)。  
4. **为连续取消/异常恢复问题建立统一回归套件**：今日至少 6 条问题集中在相同的后端生命周期和队列边界，呈现明显的系统性而非孤立缺陷特征。  
5. **控制 PR 积压并安排正式 Release**：当前 **34 条待合并 PR** 且 **无新版本发布**，建议按安全修复、数据兼容、核心功能、体验优化分批整合和发布。

---

**总体判断：** QwenPaw 今日保持高活跃，代码贡献和需求供给充足，功能边界正快速扩展至多 Agent、远程执行、团队 Runtime 和多 Provider。与此同时，容器化、数据存储、取消语义、异常恢复和敏感信息处理暴露出明显生产风险。项目下一阶段的关键不只是继续增加功能，而是完成稳定性收敛、回归测试和稳定版本发布。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：2026-12-08**  
**统计口径：过去 24 小时 GitHub 数据**  
**仓库：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**

---

## 1. 今日速览

过去 24 小时共更新 **50 条 Issues**（36 条新开或仍活跃，14 条关闭）和 **50 条 PRs**（39 条待合并，11 条已合并或关闭），但 **没有新版本发布**。  
今日讨论热度主要集中在 **Desktop 重构回归、网关与消息平台可靠性、任务调度状态安全、配置/凭据生命周期**，以及可插拔 SessionDB、Awareness、Cron 自动化等产品方向。  
已关闭事项显示，团队在 Windows 安装测试、DingTalk/Feishu/Weixin 消息投递、桌面并发渲染及 Kanban 任务执行等方面持续收敛问题；与此同时，仍有 **P1 安全审批、P2 核心稳定性及多项长期兼容性问题** 待处理。  
整体活跃度可评为 **高**：Issue 和 PR 流量都达到 50 条，功能创新与缺陷治理并行；但 39 条 PR 尚未合并、Canary 流水线仍红，说明项目推进较快，发布质量和合并消化能力仍是当前主要压力。

---

## 3. 项目进展

今日无新版本发布。以下为已关闭或已合并 PR 中值得关注的进展。

### 已完成的重要修复

- **DingTalk 入站消息可恢复**  
  修复适配器在懒加载 SDK 期间发生导入竞态后，消息处理器永久退化为 `object`、导致所有入站消息静默丢失的问题。  
  PR：[ #82357](https://github.com/NousResearch/hermes-agent/pull/82357)  
  对应 Issue：[ #78597](https://github.com/NousResearch/hermes-agent/issues/78597)

- **DingTalk Stream 握手阻塞事件循环**  
  修复同步、无超时的 `requests.post()` 在网关事件循环中执行，可能触发 watchdog 退出及重启风暴的问题。  
  PR：摘要中未给出对应 PR 编号  
  对应 Issue：[ #144992](https://github.com/NousResearch/hermes-agent/issues/144992)

- **Windows Kanban Worker 控制帧死锁**  
  通过从复制的 stdin 读取控制帧，避免 Windows 原生导入时进程静默卡死并泄漏；这是影响所有 Kanban 卡片执行的严重路径。  
  PR：[ #144287](https://github.com/NousResearch/hermes-agent/pull/144287)

- **Windows 应用内更新测试误报**  
  修复测试在旧安装目录已被 Windows 删除后读取空路径、导致实际成功的更新被判定为失败的问题。  
  PR：[ #166115](https://github.com/NousResearch/hermes-agent/pull/166115)

- **Provider Catalog E2E 测试消除外部干扰**  
  避免临时测试目录在后台刷新模型目录并访问 OpenRouter 等外部主机，降低发布测试偶发失败。  
  PR：[ #166114](https://github.com/NousResearch/hermes-agent/pull/166114)

- **图标仓库守卫降低非业务性 Flake**  
  改为比较解码后的图像内容，避免 PNG 重新编码后字节不同但视觉一致时 CI 错误变红。  
  PR：[ #166116](https://github.com/NousResearch/hermes-agent/pull/166116)

- **Hermes 语言包插件升级**  
  `hermes-lang-no` 插件目录条目升级至 0.3.0，PR 已关闭。  
  PR：[ #164648](https://github.com/NousResearch/hermes-agent/pull/164648)

### 当前正在推进的重要功能

这些 PR 尚待合并，因此不能视为已发布能力，但显示下一阶段重点明显集中在 **低成本自动化、连接器生态、桌面可观测性和安全审批**：

- **Awareness：账户监控与每日预算内唤醒 Agent**  
  监控连接账户变化，以较低成本批量分诊，并在每日预算内决定是否唤醒 Agent。  
  PR：[ #165747](https://github.com/NousResearch/hermes-agent/pull/165747)

- **Desktop Awareness 控制面板**  
  在 Desktop Connections 页面提供账户级“Let Hermes watch this”开关和 Awareness 状态面板。  
  PR：[ #165938](https://github.com/NousResearch/hermes-agent/pull/165938)

- **只读连接器调用**  
  为检查脚本和 `execute_code` 提供只读连接器调用，避免每次轮询都启动完整 Agent Turn。  
  PR：[ #165733](https://github.com/NousResearch/hermes-agent/pull/165733)

- **Cron 按能力分级审批模型创建的任务**  
  调整模型主动创建任务的审批策略，目标是减少“用户已经明确提出要求但仍重复弹审批”的问题。  
  PR：[ #158289](https://github.com/NousResearch/hermes-agent/pull/158289)

- **浏览器执行纳入代码审批**  
  将 `browser_exec` 视同 `execute_code` 进入审批门，降低浏览器工具绕过主机代码审批的风险。  
  PR：[ #159303](https://github.com/NousResearch/hermes-agent/pull/159303)

- **本地 `execute_code` 可选择整脚本审批**  
  为本地 CLI、TUI、Desktop、ACP 会话提供可选的整脚本审批机制。  
  PR：[ #166113](https://github.com/NousResearch/hermes-agent/pull/166113)

### 总体推进判断

今日已关闭 PR 主要解决的是**发布链路、平台适配器、Windows 兼容性和测试稳定性**，属于必要的工程收敛工作；功能侧则开始从“单纯对话式 Agent”向 **账户监控、连接器、Cron 主动自动化、安全审批和桌面控制面**扩展。  
不过，39 条待合并 PR 中存在多项堆叠依赖和 `hold` 状态，功能交付节奏仍受审查与合并积压影响；同时 Canary 仍为红色，说明提交活跃并不等同于当前可发布质量完全就绪。

---

## 4. 社区热点

### 1. Canary 发布流水线持续变红

- Issue：[ #163973](https://github.com/NousResearch/hermes-agent/issues/163973)
- 评论数：**46**
- 严重度：P2
- 状态：OPEN

`canary.20261208T064730Z-v0.23.6` 有 **10 个 Red Job**。该 Issue 由 Stable Release 工作流原地重写，因此评论数持续累积。

**背后诉求：**  
用户和维护者需要的是“候选版本可被可靠判断是否具备发布条件”。在无新版本发布且 Canary 仍红的情况下，热点本质是发布门禁透明度与稳定性信号不足。

---

### 2. 可插拔 SessionDB Provider RFC

- Issue：[ #23717](https://github.com/NousResearch/hermes-agent/issues/23717)
- 评论数：**30**
- 👍：**11**
- 严重度：P2 / needs-decision
- 状态：OPEN

提议支持 PostgreSQL、MySQL 等外部 SessionDB，核心动机是解决 Hermes 热更新时 SQLite `state.db` 共享及锁竞争问题。

**背后诉求：**  
这是典型的“单机默认架构向生产级持久化演进”需求。用户希望：

- 更新 Hermes 时不破坏或锁死会话状态；
- 支持多实例、容器化和远程数据库；
- 保留 SQLite 的开箱即用体验；
- 建立稳定的数据迁移与兼容层。

11 个点赞说明该方向具有较强社区共识，但涉及会话、迁移和兼容风险，仍需明确决策。

---

### 3. Profile 创建与生命周期统一跟踪

- Issue：[ #155595](https://github.com/NousResearch/hermes-agent/issues/155595)
- 评论数：**24**
- 状态：OPEN

该 Issue 作为统一交接跟踪器，涵盖 Profile 创建、网关归属与恢复、凭据共享、模型继承、克隆安全、Honcho 清理及 Provider 抽象边界。

**背后诉求：**  
社区希望 Profile 从“命令式创建对象”转变为可验证、可恢复、可继承且不泄漏凭据的完整生命周期。热点背后不是单一功能诉求，而是多 Profile、多 Provider、多会话环境下的身份与配置治理问题。

---

### 4. `hermes pause` 未能可靠阻止任务派发

- Issue：[ #127468](https://github.com/NousResearch/hermes-agent/issues/127468)
- 评论数：**8**
- 状态：OPEN

报告称 **6 个 `dispatch_once` 调用方中有 5 个忽略 ESTOP sentinel**，暂停后的主机仍可能继续派生任务。

**背后诉求：**  
暂停必须是强一致、可验证的控制面能力，尤其适用于 Cron、Kanban、Gateway 和插件等后台任务。忽略哨兵值反映出控制协议覆盖不完整，可能导致用户认为任务已停止，实际上仍在消耗资源和调用模型。

---

### 5. Cron Worker 因瞬时 Gateway 故障退出

- Issue：[ #157341](https://github.com/NousResearch/hermes-agent/issues/157341)
- 评论数：**8**
- 严重度：P2
- 状态：OPEN

在 `state.db` 锁竞争和一次瞬时 Gateway WebSocket 故障下，重启安全的 Cron Worker 会退出，并留下“已暂停但 admission 未验证”的任务状态；预运行脚本却可能继续执行。

**背后诉求：**  
用户需要任务状态具备原子性：Worker、Gateway 和任务准入不能分别停留在不同状态。核心诉求是幂等恢复、明确重试语义和“未验证”状态不能被误判为安全暂停。

---

### 6. Desktop 重构回归总跟踪

- Issue：[ #163051](https://github.com/NousResearch/hermes-agent/issues/163051)
- 评论数：**6**
- 👍：**1**
- 状态：OPEN

集中跟踪新版 Desktop 成为默认界面后出现的 Bug、UX 问题和回归，包括聊天、会话、设置、Shell 和压缩路径。

**背后诉求：**  
Desktop 已成为 Hermes 的重要入口，当前需求已从“功能是否存在”转向“新版界面是否可靠、是否保留旧版高效工作流”。该总跟踪 Issue 也承担合并同类问题、减少重复报告的作用。

---

## 5. Bug 与稳定性

### P1 / 高风险

#### 浏览器执行代码绕过审批

- Issue：当前数据中未列出对应 Issue
- PR：[ #159303](https://github.com/NousResearch/hermes-agent/pull/159303)
- 状态：PR 待合并

`browser_exec` 在宿主进程中执行 Python `exec()`，此前未经过与 `execute_code` 相同的审批门。  
**已有修复 PR：是。**

---

### P2 / 高优先级

#### 断电或非正常重启后，会话恢复不可靠

- Issue：[ #166028](https://github.com/NousResearch/hermes-agent/issues/166028)
- 状态：OPEN
- 今日新建

异常关机时，飞行中的会话可能静默丢失，或被不可用的 Pause Gate 隔离，无法可靠恢复。  
**已有明确 fix PR：当前数据中未见。**

#### Canary 候选版本 10 个 Job 失败

- Issue：[ #163973](https://github.com/NousResearch/hermes-agent/issues/163973)
- 状态：OPEN
- **已有明确 fix PR：当前数据中未见。**

#### `hermes pause` 未阻止任务派发

- Issue：[ #127468](https://github.com/NousResearch/hermes-agent/issues/127468)
- 状态：OPEN
- **已有明确 fix PR：当前数据中未见。**

#### Cron Worker 瞬时故障后任务状态不一致

- Issue：[ #157341](https://github.com/NousResearch/hermes-agent/issues/157341)
- 状态：OPEN
- **已有明确 fix PR：当前数据中未见。**

#### 配置文件校验器误判大量有效键

- Issue：[ #96715](https://github.com/NousResearch/hermes-agent/issues/96715)
- 状态：OPEN

`hermes config set` 只遍历 `DEFAULT_CONFIG`，而运行时实际读取约 **242 条路径**，导致 `stt.provider`、`image_gen.*` 等有效键被错误提示为“不识别”。  
**已有明确 fix PR：当前数据中未见。**

#### 编号环境变量凭据重新保存后仍被抑制

- Issue：[ #146059](https://github.com/NousResearch/hermes-agent/issues/146059)
- PR：[ #166119](https://github.com/NousResearch/hermes-agent/pull/166119)
- 状态：Issue OPEN，PR 待合并

类似 `DEEPSEEK_API_KEY_2` 的编号凭据删除后重新保存，仍保留 `env:<VAR>_2` 抑制状态，导致表面保存成功但实际不使用。  
**已有修复 PR：是。**

#### Nix 构建版本显示为 0.0.0

- Issue：[ #144616](https://github.com/NousResearch/hermes-agent/issues/144616)
- 👍：3
- 状态：OPEN

Nix 安装环境无法正确生成 Hermes 版本号，使要求 `>=0.21.5` 的 Home Assistant 插件被跳过。  
**已有明确 fix PR：当前数据中未见。**

#### Raft Adapter 启动即退出

- Issue：[ #166024](https://github.com/NousResearch/hermes-agent/issues/166024)
- 状态：OPEN
- 今日新建

当前 Raft CLI 要求 `RAFT_EXPECTED_AGENT_ID`，但 Hermes 启动命令既不传参也未文档化，导致 `raft agent bridge` 立即退出。  
**已有明确 fix PR：当前数据中未见。**

---

### P3 / 中等优先级

- **Desktop 并行会话造成全局渲染卡顿**  
  Issue：[ #163919](https://github.com/NousResearch/hermes-agent/issues/163919)  
  状态：CLOSED；说明修复已合入或关闭。  
  **已有修复：是。**

- **Windows 在模型回复期间发送新消息会发生视觉重叠**  
  Issue：[ #84590](https://github.com/NousResearch/hermes-agent/issues/84590)  
  状态：OPEN  
  **已有明确 fix PR：当前数据中未见。**

- **Webapp/移动端群聊输入体验不完整**  
  Issue：[ #157389](https://github.com/NousResearch/hermes-agent/issues/157389)  
  状态：OPEN  
  涉及 Return 直接发送、Reply 仅支持 hover、缺少 Copy、移动端 Header 操作尺寸偏小。  
  **已有明确 fix PR：当前数据中未见。**

- **Webapp/iOS 多行输入不可用**  
  Issue：[ #156562](https://github.com/NousResearch/hermes-agent/issues/156562)  
  状态：OPEN  
  Return 和 Shift+Return 均发送，无法插入换行。  
  **已有明确 fix PR：当前数据中未见。**

- **Desktop 忙碌期间发送的消息气泡不立即显示**  
  Issue：[ #159771](https://github.com/NousResearch/hermes-agent/issues/159771)  
  状态：OPEN  
  消息实际已送达并得到回答，但 UI 气泡缺失，重载后才出现。  
  **已有明确 fix PR：当前数据中未见。**

- **Desktop 语音会话产生无人说话的 Turn**  
  Issue：[ #165406](https://github.com/NousResearch/hermes-agent/issues/165406)  
  状态：OPEN  
  麦克风可能把静音或播放中的回复音频转写为用户语音。  
  **已有明确 fix PR：当前数据中未见。**

- **Reasoning 等价内容被当作最终回答流式输出并持久化**  
  Issue：[ #109664](https://github.com/NousResearch/hermes-agent/issues/109664)  
  状态：OPEN  
  Provider 同时在 `reasoning_content` 和 `content` 返回相同文本时，Hermes 可能输出重复或伪造的最终答案。  
  **已有明确 fix PR：当前数据中未见。**

- **Interim Commentary 中的 MEDIA 指令未投递**  
  Issue：[ #99409](https://github.com/NousResearch/hermes-agent/issues/99409)  
  状态：OPEN  
  媒体指令被从可见评论中剥离，但最终回答未重复时不会进入附件投递流程。  
  **已有明确 fix PR：当前数据中未见。**

- **Feishu 引用消息并仅 @Bot 时被静默丢弃**  
  Issue：[ #156999](https://github.com/NousResearch/hermes-agent/issues/156999)  
  状态：CLOSED  
  **已有修复：是。**

- **QQ Bot WebSocket 静默死亡**  
  Issue：[ #19821](https://github.com/NousResearch/hermes-agent/issues/19821)  
  状态：CLOSED  
  TCP 看似存活但服务端已断开，适配器等待 18 小时以上而不重连。  
  **已有修复：是。**

- **Weixin 容器重启后重放旧消息**  
  Issue：[ #56026](https://github.com/NousResearch/hermes-agent/issues/56026)  
  状态：CLOSED  
  `docker compose up` 未先 `down` 时可能重新投递历史消息并重复执行任务。  
  **已有修复：是。**

- **Windows 安装脚本因证书链失败**  
  Issue：[ #135551](https://github.com/NousResearch/hermes-agent/issues/135551)  
  状态：CLOSED  
  下载 Python 3.14 时出现 `UnknownIssuer`。  
  **已有修复：是。**

- **Desktop 活跃会话点击后显示“session not found”**  
  Issue：[ #118061](https://github.com/NousResearch/hermes-agent/issues/118061)  
  状态：CLOSED  
  **已有修复：是。**

- **Desktop GUI 工具延迟且无法到达 `desktop_preview`**  
  Issue：[ #139652](https://github.com/NousResearch/hermes-agent/issues/139652)  
  状态：CLOSED  
  **已有修复：是。**

---

## 6. 功能请求与路线图信号

### 6.1 SessionDB Provider 抽象

- Issue：[ #23717](https://github.com/NousResearch/hermes-agent/issues/23717)
- 讨论度：30 条评论、11 个点赞

**路线图判断：高概率进入中远期架构规划。**  
该方向直接回应热更新锁竞争、容器部署、多实例和外部数据库需求，但必须先解决会话兼容、迁移及故障恢复，因此短期未必直接发布。

---

### 6.2 1Password 信用卡支持

- Issue：[ #122547](https://github.com/NousResearch/hermes-agent/issues/122547)
- 状态：OPEN，needs-decision

`browser_vault_list` 与 `browser_vault_fill` 当前无法列出 1Password 中的信用卡，导致既有支付填充流程无法覆盖该凭据来源。

**路线图判断：中等概率。**  
需求边界清晰，且与现有 browser vault 工具链一致；主要阻力在于敏感金融数据的安全边界与 Provider 能力差异。

---

### 6.3 Raft Adapter 正式集成

- Issue：[ #166024](https://github.com/NousResearch/hermes-agent/issues/166024)
- 今日新建

当前缺少 `RAFT_EXPECTED_AGENT_ID` 传递和文档，桥接进程无法启动。

**路线图判断：短期修复概率高。**  
更像适配器与上游 CLI 契约漂移，修复成本低于新增完整平台能力；短期应优先恢复基本可用性。

---

### 6.4 Awareness 与连接器自动化

- PR：[ #165747](https://github.com/NousResearch/hermes-agent/pull/165747)
- PR：[ #165733](https://github.com/NousResearch/hermes-agent/pull/165733)
- PR：[ #165938](https://github.com/NousResearch/hermes-agent/pull/165938)

这组 PR 显示 Hermes 正从“用户主动提问后响应”转向：

- 主动观察连接账户；
- 免费收集变化；
- 用低成本模型分诊；
- 在预算内批量唤醒 Agent；
- Desktop 提供账户级开关和成本状态。

**路线图判断：下一版本重点候选。**  
三项功能互相配套，且已经形成较完整的产品设计。不过 #165938 堆叠于 #165747 之上，合并顺序和预算语义需要仔细审查。

---

### 6.5 Cron 主动任务与能力分级审批

- PR：[ #158289](https://github.com/NousResearch/hermes-agent/pull/158289)
- Issue：[ #127468](https://github.com/NousResearch/hermes-agent/issues/127468)
- Issue：[ #157341](https://github.com/NousResearch/hermes-agent/issues/157341)

PR 已形成“按任务能力决定审批强度”和 `cron.proactive` 开关的设计，但当前 Pause/ESTOP 和 Worker 恢复问题仍未解决。

**路线图判断：功能方向明确，但发布前必须先补控制面可靠性。**  
否则主动 Cron 越多，重复任务、错误暂停和后台失控的风险越高。

---

### 6.6 Desktop 移动端输入体验

- Issue：[ #157389](https://github.com/NousResearch/hermes-agent/issues/157389)
- Issue：[ #156562](https://github.com/NousResearch/hermes-agent/issues/156562)
- PR：[ #155182](https://github.com/NousResearch/hermes-agent/pull/155182)

已有 Android 真机验证的 PR，目标覆盖发送、换行、编辑及软键盘场景。

**路线图判断：短期合入概率较高。**  
问题属于典型 Webapp 触控回归，范围清晰，且已有可复现修复。

---

### 6.7 CarPlay 支持

- Issue：[ #103504](https://github.com/NousResearch/hermes-agent/issues/103504)
- 状态：OPEN，needs-decision

用户希望官方 iOS Companion 支持 CarPlay 语音交互。

**路线图判断：中长期。**  
属于生态扩展而非当前核心稳定性修复，需先明确 Apple API、音频会话和语音模型集成方案。

---

## 7. 用户反馈摘要

### 核心痛点：任务“暂停”和“恢复”不可信

在 `hermes pause` 和 Cron Worker 两个高热度 Issue 中，用户最担心的是后台任务状态不可信：

- 暂停后仍可能派发；
- 网关瞬时断连导致 Worker 永久退出；
- 任务显示暂停，但 admission 实际未验证；
- 断电后飞行中会话可能丢失或被 Pause Gate 阻断。

相关链接：

- [ #127468](https://github.com/NousResearch/hermes-agent/issues/127468)
- [ #157341](https://github.com/NousResearch/hermes-agent/issues/157341)
- [ #166028](https://github.com/NousResearch/hermes-agent/issues/166028)

这表明用户对 Hermes 的主要不滿并非“功能缺失”，而是**后台自动化无法保证可控、可恢复和可解释**。

### Desktop 已能完成核心任务，但重构后的细节体验退步

用户反馈显示新版 Desktop 的功能框架基本可用，但存在：

- 并行会话时全局卡顿；
- 忙碌时发送的消息气泡不显示；
- 移动端无法方便换行；
- 群聊 Reply/Copy/Header 操作不适配触控；
- 语音模式可能自行转写无人说话的音频。

相关链接：

- [ #163051](https://github.com/NousResearch/hermes-agent/issues/163051)
- [ #163919](https://github.com/NousResearch/hermes-agent/issues/163919)
- [ #159771](https://github.com/NousResearch/hermes-agent/issues/159771)
- [ #157389](https://github.com/NousResearch/hermes-agent/issues/157389)
- [ #165406](https://github.com/NousResearch/hermes-agent/issues/165406)

社区的正面信号是核心消息链路仍能工作，部分高频回归已经快速关闭；不满意点主要集中在**重构后的交互一致性、并发性能和移动端细节**。

### 配置体验存在“保存成功但可能不生效”的信任问题

编号环境变量重新保存后仍被抑制，以及有效配置键被误报为不识别，都会让用户无法确认设置是否真正生效：

- [ #146059](https://github.com/NousResearch/hermes-agent/issues/146059)
- [ #96715](https://github.com/NousResearch/hermes-agent/issues/96715)

虽然编号凭据问题已有修复 PR，但配置校验与运行时读取路径仍未统一，用户需要更可靠的反馈机制。

### 消息平台适配器的静默失败是主要负面体验

DingTalk、Feishu、Weixin、QQ Bot 的多个问题具有共同模式：

- UI 或日志看起来仍然在线；
- 实际消息已经丢失；
- 没有可靠重连；
- 消息可能被重复投递或永远不投递。

相关链接：

- [ #78597](https://github.com/NousResearch/hermes-agent/issues/78597)
- [ #144992](https://github.com/NousResearch/hermes-agent/issues/144992)
- [ #19821](https://github.com/NousResearch/hermes-agent/issues/19821)
- [ #160384](https://github.com/NousResearch/hermes-agent/issues/160384)
- [ #56026](https://github.com/NousResearch/hermes-agent/issues/56026)
- [ #156999](https://github.com/NousResearch/hermes-agent/issues/156999)

这些问题直接影响机器人作为“可靠入口”的价值。用户期待的是**失败可见、连接可恢复、消息具备幂等性**。

### 安装与包管理兼容性仍有摩擦

Nix 版本显示为 `0.0.0` 会直接导致插件被跳过，Windows 安装则受到证书链影响：

- [ #144616](https://github.com/NousResearch/hermes-agent/issues/144616)
- [ #135551](https://github.com/NousResearch/hermes-agent/issues/135551)

这说明非标准安装渠道仍是用户采用过程中的常见障碍。

---

## 8. 待处理积压

### 8.1 长期高热 SessionDB 架构议题

- Issue：[ #23717](https://github.com/NousResearch/hermes-agent/issues/23717)
- 创建时间：2026-05-11
- 评论数：30，点赞：11

讨论充分、共识较强，但仍处于 needs-decision。建议维护者尽快明确：

1. 是否进入 1.x/2.0 架构路线；
2. SQLite 兼容期多长；
3. SessionDB 最小接口；
4. 数据迁移和回滚策略；
5. Provider 插件化边界。

---

### 8.2 Profile 生命周期交接跟踪

- Issue：[ #155595](https://github.com/NousResearch/hermes-agent/issues/155595)
- 创建时间：2026-11-14
- 评论数：24

作为跨 Profile、凭据、模型继承和 Honcho 清理的统一跟踪项，事项复杂且持续时间较长。建议拆分剩余工作为可交付子任务，否则容易成为难以关闭的“总 Issue”。

---

### 8.3 Pause/ESTOP 覆盖不完整

- Issue：[ #127468](https://github.com/NousResearch/hermes-agent/issues/127468)
- 创建时间：2026-09-29
- 评论数：8

问题已存在较长时间，且涉及 Cron、Gateway、CLI、插件和 Agent 多层。建议优先统一派发入口和强制哨兵检查，避免各调用方自行解释控制状态。

---

### 8.4 配置校验器只覆盖默认配置

- Issue：[ #96715](https://github.com/NousResearch/hermes-agent/issues/96715)
- 创建时间：2026-08-27
- 评论数：7

涉及约 **242 条运行时读取路径**，持续时间超过三个月。建议建立单一配置 Schema/Registry，避免 CLI 校验和运行时行为长期分叉。

---

### 8.5 1Password 信用卡能力缺口

- Issue：[ #122547](https://github.com/NousResearch/hermes-agent/issues/122547)
- 创建时间：2026-09-25
- 评论数：4
- 点赞：1

处于 needs-decision 状态。建议明确安全边界及 Provider 差异后，拆分“列出卡”和“填充卡”两个可独立交付的任务。

---

### 8.6 Windows Kanban 执行路径修复仍未合并

- PR：[ #144287](https://github.com/NousResearch/hermes-agent/pull/144287)
- 创建时间：2026-10-25
- 状态：CLOSED

虽然当前状态为关闭，但原问题严重：在常见 `mem0` 或 `holographic` 配置下，Windows Kanban 卡片可能全部无法运行并泄漏进程。建议确认修复是否已由其他 PR 覆盖，避免修复链路中断。

---

### 8.7 `execute_code` 与 `browser_exec` 审批一致性

- PR：[ #159303](https://github.com/NousResearch/hermes-agent/pull/159303)
- 创建时间：2026-11-23
- 状态：OPEN
- 严重度：P1

这是当前积压中安全优先级最高的事项之一。`browser_exec` 具备宿主代码执行能力，却缺少与 `execute_code` 等价的审批门。建议优先完成安全审查、测试和合并。

---

### 8.8 Kanban 审核者无法完成 Goal Card

- PR：[ #135144](https://github.com/NousResearch/hermes-agent/pull/135144)
- 创建时间：2026-10-08
- 状态：OPEN

审核者的批准会被错误地作为“实现者完成目标”的文本交给 Judge，阻碍人工审核闭环。该 PR 虽无评论热度，但影响 Goal Mode 的核心交互语义，建议明确排期。

---

## 今日健康度结论

| 维度 | 评价 | 依据 |
|---|---|---|
| 社区与开发活跃度 | **高** | 24 小时内 50 条 Issue、50 条 PR |
| 功能推进 | **中高** | Awareness、连接器、Cron 审批、插件生态同时推进 |
| 缺陷收敛 | **中高** | 14 条 Issue 关闭，多个平台与 Windows 关键问题已修复 |
| 发布状态 | **偏弱** | 无新版本，Canary 10 个 Job 失败 |
| 稳定性风险 | **中高** | 会话恢复、Pause、Cron 状态一致性仍未解决 |
| 安全态势 | **需关注** | `browser_exec` 审批绕过 PR 尚未合并 |
| 合并消化能力 | **偏弱** | 50 条 PR 中 39 条待合并，存在堆叠和长期开放项 |

**综合判断：项目处于“高活跃、强演进、稳定性欠收敛”阶段。**  
下一阶段的关键不只是继续增加功能，而是优先关闭 Canary 红线、保证 Pause/Cron/会话恢复的一致性，并完成浏览器代码执行的安全审批闭环。若这三条主线得到收敛，Awareness、连接器和主动 Cron 将有机会成为下一版本最具代表性的能力。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报（2026-12-08）

## 1. 今日速览

过去 24 小时共更新 **2 个 Issues**、**34 个 Pull Requests**，所有 PR 均处于待合并状态，今日无版本发布。  
从更新内容看，项目当前主要围绕 **安全加固、隐私边界、桌面端稳定性、审批机制和渠道隔离** 推进，变更面较广。  
不过，数据中的 PR 评论数均未提供具体值，无法可靠判断社区讨论热度；同时 **34 个 PR 全部未合并**，说明开发活动较高，但交付和评审吞吐量尚未体现。  
综合评估：项目处于**高强度开发、审慎集成阶段**，短期健康度良好，但存在明显的合并积压与回归验证压力。

---

## 3. 项目进展

> 今日没有已合并或已关闭的 PR，因此以下进展均来自仍待合并的 PR，不代表已经进入正式版本。

### 桌面端与本地服务稳定性

- **核心 RPC 监听器生命周期调整**：桌面 Shell 负责绑定核心 RPC 监听端口，并在应用生命周期内保持该端口；嵌入服务器复用同一 Socket，以减少重启期间端口被意外释放或抢占的问题。  
  [PR #8788](https://github.com/tinyhumansai/openhuman/pull/8788)

- **登录回调监听器加固**：回调端口在应用生命周期内持续监听，同时覆盖 IPv4 与 IPv6 回环地址，只接受当前已发起登录的回调；Linux 下还会校验回调进程归属。  
  [PR #8830](https://github.com/tinyhumansai/openhuman/pull/8830)

- **本地调用与 Deep Link 安全强化**：桌面端访问本地 Core 时统一使用忽略系统代理、禁止重定向的客户端；Linux Deep Link 转发改为非阻塞连接，并处理 Socket 繁忙场景。  
  [PR #8827](https://github.com/tinyhumansai/openhuman/pull/8827)

### 审批、工作流与权限控制

- **工作流审批绑定具体版本**：审批清单返回流程的 `updated_at` 版本号，启用流程及预授权时可用 `expected_version` 检测审批后被修改的流程，并返回 `version_conflict`。  
  [PR #8811](https://github.com/tinyhumansai/openhuman/pull/8811)

- **工作流评审展示原地变更**：Copilot 工作流评审会列出被原地修改的步骤、旧值与新值，并在画布上高亮；连接关系变化也将单独呈现。  
  [PR #8831](https://github.com/tinyhumansai/openhuman/pull/8831)

- **审批回复与目标调用严格对应**：存在多个待审批项时，聊天中的文字确认不再误批准其他调用；单审批场景保持原行为，并支持在审批卡片中查看参数。  
  [PR #8816](https://github.com/tinyhumansai/openhuman/pull/8816)

- **Shell 命令分类及超长参数处理收紧**：带 heredoc 且涉及受保护路径的命令将被拒绝；审批参数文档过长时保留全部字段，并限制超长字符串。  
  [PR #8829](https://github.com/tinyhumansai/openhuman/pull/8829)

### 隐私、安全与数据边界

- **本地隐私模式覆盖更多 Embedding 提供商**：在 `local_only` 模式下，会拒绝把文本发送到非本机端点的托管、OpenAI、Voyage、Cohere、自定义远端及非回环 Ollama 服务，并提示改用本地 Ollama。  
  [PR #8806](https://github.com/tinyhumansai/openhuman/pull/8806)

- **MCP 凭据及临时目录权限收紧**：MCP Bearer Token 改由 `OPENHUMAN_MCP_AUTH_TOKEN` 提供或自动生成仅所有者可读的文件保存；临时目录和配置写入也限制为所有者访问。  
  [PR #8795](https://github.com/tinyhumansai/openhuman/pull/8795)

- **下载、导出与托管目录防止路径逃逸及符号链接写入**：相关操作拒绝链接形式的下载目录，并在目标文件或导出路径存在链接时进行替换而非穿透写入。  
  [PR #8808](https://github.com/tinyhumansai/openhuman/pull/8808)

- **Web3 操作限定桌面聊天入口并强制审批**：代理发起的 Swap、Bridge 和 Dapp 执行只允许从桌面聊天触发，并通过强制审批卡片确认，同时写入 Web3 支出账本。  
  [PR #8783](https://github.com/tinyhumansai/openhuman/pull/8783)

### 工具、渠道与记忆系统

- **聊天会话遵循已保存的工具选择**：关闭默认启用的工具后，聊天 Agent 不再加载该工具；显式保存的“全部关闭”配置也会得到尊重。  
  [PR #8812](https://github.com/tinyhumansai/openhuman/pull/8812)

- **渠道访问策略更明确**：新建 Yuanbao 连接必须指定允许访问的用户 ID，或显式允许任何人私聊；断开渠道后会停止监听。  
  [PR #8805](https://github.com/tinyhumansai/openhuman/pull/8805)

- **托管 Relay 按账户共享回调运行时**：同一账户的多个 Relay Turn 共享单一回调运行时，通过 Turn ID 分发；资源额度耗尽时等待可用槽位。  
  [PR #8802](https://github.com/tinyhumansai/openhuman/pull/8802)

- **Repository、Link 和 RSS 记忆源固定状态目录**：相关 Reader 的工作目录统一锚定到 `<workspace>/memory`，但 Folder 和 File 来源继续以工作目录为基准。  
  [PR #8799](https://github.com/tinyhumansai/openhuman/pull/8799)

### 安装、环境变量与界面体验

- **安装脚本降低环境注入风险**：JSON 辅助脚本改用 `python3 -I` 执行，忽略当前目录模块和 `PYTHON*` 环境变量；CLI 发布包统一记录 root UID/GID。  
  [PR #8801](https://github.com/tinyhumansai/openhuman/pull/8801)

- **仅从显式路径加载 `.env`**：移除从当前目录隐式读取 `.env` 的行为，只使用 `OPENHUMAN_DOTENV_PATH` 指定文件。  
  [PR #8785](https://github.com/tinyhumansai/openhuman/pull/8785)

- **浏览器密钥链填写更安全**：存在 Frame 或缺少当前页面快照时拒绝填写密钥链密码，并覆盖 JSON 转义、引号等文本形态的密码脱敏。  
  [PR #8814](https://github.com/tinyhumansai/openhuman/pull/8814)

- **Hook 与模型获得一致输入**：Relay 记录线程增加 `sessionTurn` 标记，避免被当作历史消息导入；`subagentStart` Hook 同时获得转交上下文和 Prompt。  
  [PR #8807](https://github.com/tinyhumansai/openhuman/pull/8807)

- **聊天 Markdown 内容限制在消息框内**：长公式改为气泡内横向滚动，高内容不再覆盖下方元素。  
  [PR #8798](https://github.com/tinyhumansai/openhuman/pull/8798)

### 整体推进判断

这些待合并 PR 显示，项目正在从“功能扩张”转向“可控、可审计、可隔离”的系统化加固，尤其集中在桌面端、审批、隐私和本地服务边界。  
不过，由于 **今日合并数为 0**，项目实际向前推进的幅度目前仍处于“代码已准备、尚未交付”的状态。

---

## 4. 社区热点

### OpenClaw 导入预览失败

- **Issue**：[ #8832 — Import > OpenClaw > Preview fails with “unknown method: openhuman.migrate_openclaw”](https://github.com/tinyhumansai/openhuman/issues/8832)
- **状态**：开放，0 评论，0 点赞
- **诉求**：用户在设置页点击 OpenClaw 记忆与笔记迁移的“预览”时，前端调用了后端未注册的 `openhuman.migrate_openclaw` 方法，导致预览流程完全不可用。
- **分析**：这很像前后端 RPC 方法注册不一致或迁移能力尚未完整接通，属于导入链路的功能性阻断。当前未展示直接对应的 fix PR。

### 增加 ACP（Agent Client Protocol）支持

- **Issue**：[ #8828 — Add support for ACP](https://github.com/tinyhumansai/openhuman/issues/8828)
- **状态**：开放，0 评论，0 点赞
- **诉求**：支持 [Agent Client Protocol](https://agentclientprotocol.com/get-started/introduction)，让 OpenHuman 能更顺畅地接入其他工具、编辑器和现有工作流。
- **分析**：需求与项目“library-first harness”的定位一致，可能成为下一阶段生态互操作的重点。当前没有直接关联 PR。

### PR 讨论热度

今日展示的 20 条热门 PR 均未提供可量化的评论数，因此无法按评论数、点赞数建立可靠排名。按内容影响范围看，最值得评审关注的主题是：

- 本地服务与登录安全：[ #8830](https://github.com/tinyhumansai/openhuman/pull/8830)、[ #8788](https://github.com/tinyhumansai/openhuman/pull/8788)、[ #8827](https://github.com/tinyhumansai/openhuman/pull/8827)
- 审批与流程一致性：[ #8811](https://github.com/tinyhumansai/openhuman/pull/8811)、[ #8816](https://github.com/tinyhumansai/openhuman/pull/8816)
- 本地隐私模式：[ #8806](https://github.com/tinyhumansai/openhuman/pull/8806)
- Web3 强制审批：[ #8783](https://github.com/tinyhumansai/openhuman/pull/8783)

这些 PR 的共同诉求是：用户希望 OpenHuman 在自动化能力增强后，仍能保持明确的权限边界、可追溯性和可预测行为。

---

## 5. Bug 与稳定性

### 高严重度

#### OpenClaw 导入预览被未知 RPC 方法阻断
- **Issue**：[ #8832](https://github.com/tinyhumansai/openhuman/issues/8832)
- **影响**：OpenClaw 迁移的预览阶段无法执行，用户无法在正式迁移前检查待导入内容。
- **状态**：**未发现直接 fix PR**。
- **建议**：优先核对 `openhuman.migrate_openclaw` 的前端调用、后端方法注册和桌面端 Core 版本兼容性，并补充端到端测试。

#### 桌面端核心 RPC 监听器可能被提前释放
- **PR**：[ #8788](https://github.com/tinyhumansai/openhuman/pull/8788)
- **影响**：若原实现存在监听器生命周期竞态，应用重启或嵌入服务器切换时可能出现连接失败、端口占用或间歇性 RPC 不可达。
- **状态**：**已有待合并 fix PR**，但尚未进入正式版本。
- **风险点**：涉及端口接管、旧 Core 清理和多服务器复用，需覆盖重启、端口冲突及异常退出场景。

#### 登录回调监听器安全边界不足
- **PR**：[ #8830](https://github.com/tinyhumansai/openhuman/pull/8830)
- **影响**：回调监听若长期存活或仅绑定单一回环地址，可能增加本地进程劫持、非预期回调或状态串线风险。
- **状态**：**已有待合并 fix PR**。
- **风险点**：IPv4/IPv6 双栈行为、并发登录和进程归属校验需在 Linux、macOS、Windows 上分别验证。

### 中严重度

#### Yuanbao 私聊访问策略默认过宽
- **PR**：[ #8805](https://github.com/tinyhumansai/openhuman/pull/8805)
- **影响**：旧行为可能在创建连接时隐式开放直接消息权限；断开后继续监听也会造成意外接收消息。
- **状态**：**已有待合并 fix PR**。

#### 本地隐私模式未阻止部分远端 Embedding
- **PR**：[ #8806](https://github.com/tinyhumansai/openhuman/pull/8806)
- **影响**：在 `local_only` 下仍可能把文本发送至远端 Provider，与用户隐私预期不一致。
- **状态**：**已有待合并 fix PR**。

#### Web3 代理执行缺少统一入口限制和审批
- **PR**：[ #8783](https://github.com/tinyhumansai/openhuman/pull/8783)
- **影响**：代理可能从非桌面聊天路径发起 Swap、Bridge 或 Dapp 执行，增加误操作及资产风险。
- **状态**：**已有待合并 fix PR**。

#### MCP、路径及 Shell 操作存在权限或链接绕过风险
- **PR**：[ #8795](https://github.com/tinyhumansai/openhuman/pull/8795)、[ #8808](https://github.com/tinyhumansai/openhuman/pull/8808)、[ #8829](https://github.com/tinyhumansai/openhuman/pull/8829)
- **影响**：凭据泄露、符号链接穿透、受保护路径访问或审批信息截断。
- **状态**：**均已有待合并 fix PR**。

### 中低严重度

- **Hook 与模型上下文不一致**：[ #8807](https://github.com/tinyhumansai/openhuman/pull/8807)，可能导致 Hook 判断与模型实际输入不同。  
- **工具选择配置未应用于聊天会话**：[ #8812](https://github.com/tinyhumansai/openhuman/pull/8812)，可能导致用户关闭的工具仍被加载。  
- **浏览器密码填写可能作用于 Frame 或过期页面**：[ #8814](https://github.com/tinyhumansai/openhuman/pull/8814)，可能产生错误填写或敏感信息泄漏。  
- **Relay 回调并发与资源争用**：[ #8802](https://github.com/tinyhumansai/openhuman/pull/8802)，高并发下可能出现槽位等待或回调路由异常。  
- **聊天公式及长消息覆盖内容**：[ #8798](https://github.com/tinyhumansai/openhuman/pull/8798)，影响阅读体验但通常不造成数据损坏。

---

## 6. 功能请求与路线图信号

### ACP 生态互操作

- **需求来源**：[Issue #8828](https://github.com/tinyhumansai/openhuman/issues/8828)
- **可能方向**：将 OpenHuman 接入支持 ACP 的编辑器、CLI 和 Agent 工具，补齐“library-first harness”的标准接口层。
- **纳入下一版本的概率评估**：**中等偏高**。该议题与项目定位高度一致，但当前没有对应 PR 或实现范围说明；更可能先以实验性支持进入后续版本。

### OpenClaw 导入体验修复

- **需求来源**：[Issue #8832](https://github.com/tinyhumansai/openhuman/issues/8832)
- **可能方向**：补齐迁移 RPC、补齐前后端版本协商，并提供可预览、可取消、可报告失败原因的迁移流程。
- **纳入下一版本的概率评估**：**高**。这是明确的现有功能阻断，修复成本通常低于引入全新协议支持。

### 工作流可审计性

- **相关 PR**：[ #8831](https://github.com/tinyhumansai/openhuman/pull/8831)、[ #8811](https://github.com/tinyhumansai/openhuman/pull/8811)
- **路线图信号**：项目正在强化“变更可见、审批与版本绑定”的设计模式，预计会继续扩展到更多自动化流程和执行入口。

### 隐私模式成为一等配置

- **相关 PR**：[ #8806](https://github.com/tinyhumansai/openhuman/pull/8806)
- **路线图信号**：隐私策略正从单一模块扩展到模型、Embedding、工具、渠道和 Web3 的全局能力，倾向于构建可验证的统一策略层。

### 桌面端统一本地 Core 生命周期

- **相关 PR**：[ #8788](https://github.com/tinyhumansai/openhuman/pull/8788)、[ #8827](https://github.com/tinyhumansai/openhuman/pull/8827)、[ #8830](https://github.com/tinyhumansai/openhuman/pull/8830)
- **路线图信号**：桌面端正在从多个组件分别管理端口，转向由 Shell 统一持有 Core、回调及单实例资源。

---

## 7. 用户反馈摘要

今日两个 Issue 均没有评论，因而可提炼的真实用户反馈有限，不能据此判断满意度。

### 已确认的用户痛点

- **迁移流程不可用**：OpenClaw 用户无法完成导入预览，说明跨产品迁移是用户实际尝试使用的能力，而非尚未曝光的理论功能。  
  [Issue #8832](https://github.com/tinyhumansai/openhuman/issues/8832)

- **生态连接不足**：用户希望 OpenHuman 不只是独立应用，而是能嵌入现有 Agent、编辑器和开发工作流。ACP 是其中较明确的标准化接入方式。  
  [Issue #8828](https://github.com/tinyhumansai/openhuman/issues/8828)

### 暂无法确认

- 没有评论、点赞或关闭反馈，无法判断用户对导入失败的普遍性、影响范围及优先级分歧。
- PR 的评论和点赞数据缺失，无法判断社区对安全加固方案的态度。
- 在没有新版本发布的情况下，也没有版本升级或迁移体验方面的直接反馈。

---

## 8. 待处理积压

### 关键开放 Issue

#### OpenClaw 迁移 RPC 不匹配
- **Issue**：[ #8832](https://github.com/tinyhumansai/openhuman/issues/8832)
- **积压判断**：创建于今日，尚未形成讨论或修复链接。
- **建议关注**：这是当前最明确的功能阻断，应确认是否已有开发中分支或待公开 PR，并尽快补充可复现版本信息。

#### ACP 支持
- **Issue**：[ #8828](https://github.com/tinyhumansai/openhuman/issues/8828)
- **积压判断**：创建于 2026-12-07，当前无评论、无点赞、无关联 PR。
- **建议关注**：维护者应给出范围判断，例如仅支持标准会话初始化与 Prompt/Update 流，还是同时覆盖工具调用、权限和取消协议。

### 待合并 PR 积压

- 过去 24 小时共有 **34 个 PR 更新，全部待合并**，没有 PR 被合并或关闭。当前待展示的热门 PR 中，最早创建于 **2026-12-01**，部分持续更新至 **2026-12-08**。
- **较早已创建但仍开放的 PR**：
  - [ #8783 — Web3 执行限制与强制审批](https://github.com/tinyhumansai/openhuman/pull/8783)，创建于 2026-12-01。
  - [ #8785 — 仅从显式路径加载 dotenv](https://github.com/tinyhumansai/openhuman/pull/8785)，创建于 2026-12-01。
  - [ #8788 — 桌面端持有核心 RPC 监听器](https://github.com/tinyhumansai/openhuman/pull/8788)，创建于 2026-12-02。
- **建议关注**：按安全影响和依赖关系建立合并顺序，优先处理认证回调、Core 生命周期、隐私模式、Web3 审批和路径安全，再合并依赖这些基础行为的工具与体验类变更。
- 由于数据仅提供 34 条中的 20 条热门 PR，完整积压规模和最早已创建 PR 仍需通过 GitHub PR 列表进一步核对。

---

**综合健康度判断：良好但交付承压。**  
项目开发活跃，安全与稳定性投入明显，且大量 PR 指向真实生产场景中的权限和一致性问题；主要风险不是缺少开发活动，而是 **PR 数量高、合并数低、关键 Issue 尚无可见修复链**。维护者应优先完成关键安全与阻断性 Bug 的评审、合并和回归验证，避免积压进一步扩大。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*