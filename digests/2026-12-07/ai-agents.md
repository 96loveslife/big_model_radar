# OpenClaw 生态日报 2026-12-07

> Issues: 500 | PRs: 500 | 覆盖项目: 8 个 | 生成时间: 2026-12-07 07:21 UTC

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

**日期：2026-12-07**  
**统计窗口：过去 24 小时**  
**仓库：[openclaw/openclaw](https://github.com/openclaw/openclaw)**

---

## 1. 今日速览

OpenClaw 今日保持极高开发活跃度：过去 24 小时共更新 **500 条 Issues**、**500 条 PRs**，并发布 **v2026.12.4**，待处理 PR 达 **255 条**。  
今日议题主要集中在 **Gateway 更新与重启可靠性、SQLite/状态存储安全、会话编排、权限控制及启动性能**，反映出项目已进入功能密集但稳定性压力较高的阶段。  
社区反馈中既有明确的生产环境故障，包括 SQLite WAL 损坏、升级后 Gateway 长时间不可用和 OAuth 登录失败，也有多项被用户标记为 P0/P1 的问题。  
新版本修复了共享会话重启恢复和模型权限应用范围等问题，但当前仍有至少 **5 项 P0/P1 级高优先级 Issue 缺乏明确修复 PR**，其中部分涉及数据丢失、会话阻断和发布级故障。  
综合判断：**项目迭代速度很强，但发布稳定性、升级链路和状态存储仍是当前主要健康风险，维护者需要优先收敛 P0/P1 问题。**

---

## 2. 版本发布

### v2026.12.4

- **Release**：[v2026.12.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.4)

#### 重点更新

- **共享会话中的重启恢复更加安全**
  - 如果原始请求者身份没有被保存，且已有其他用户加入会话，中断任务不再使用会话所有者的权限恢复执行。
  - 解决共享聊天场景下潜在的权限越界风险。
  - 对应修复：[Issue #212137](https://github.com/openclaw/openclaw/issues/212137)。

- **模型权限不再局限于聊天场景**
  - Release Notes 强调模型权限策略开始应用到聊天之外的运行路径。
  - 对自动化、子代理、Cron 和多代理任务具有重要安全意义。

#### 破坏性变更与迁移注意事项

- 当前提供的 Release Notes 片段没有显示显式的 breaking changes，但权限策略扩大应用后，依赖旧有隐式授权行为的自动化任务可能需要重新检查：
  - 模型调用权限；
  - 子代理和工具访问范围；
  - Cron 任务使用的身份凭据；
  - 共享会话恢复后的请求者绑定。
- 升级前建议备份 `~/.openclaw/state/`，特别是 SQLite、WAL/SHM 文件及旧版会话数据。
- 目前仍存在与更新和重启相关的未关闭问题，建议生产环境不要直接在首个可用时间升级：
  - [Windows 启动性能回归 #168955](https://github.com/openclaw/openclaw/issues/168955)
  - [npm 更新期间 Gateway 长时间停止 #181662](https://github.com/openclaw/openclaw/issues/181662)
  - [Control UI 对 npm 安装发起更新失败 #211931](https://github.com/openclaw/openclaw/issues/211931)
  - [升级候选 Doctor 读取旧会话存储失败 #205202](https://github.com/openclaw/openclaw/issues/205202)

---

## 3. 项目进展

今日共有 **500 条 PR 更新**，其中 **255 条待合并、245 条已合并或关闭**。由于展示列表按评论数排序，而多数 PR 评论数为 `undefined`，以下以描述中明确包含修复、关闭关系或已进入合并流程的高价值 PR 为主。

### 更新与发布链路

- **[#214555] 从安装器入口启动已准备好的 Release**
  - 修复 Windows Git 更新后，新版本已准备完成但 Gateway 仍从旧构建启动的问题。
  - 与更新后长期停留在 `activating` 的现象直接相关。
  - 状态：待维护者审查，P1。  
    链接：[PR #214555](https://github.com/openclaw/openclaw/pull/214555)

- **[#214600] 更新检查时直接读取状态数据库**
  - 避免为读取 schema 版本和少量元数据而复制整个状态数据库。
  - 可降低更新验证耗时以及运行中 Gateway 与副本之间的状态偏差。
  - 状态：开放中，P2。  
    链接：[PR #214600](https://github.com/openclaw/openclaw/pull/214600)

- **[#214595] 避免兼容更新在启动阶段回滚**
  - 修复从已发布的 2026.12.4 更新到版本号较低但兼容的候选包后，启动器因配置写入版本检查而回滚的问题。
  - 状态：开放中，P1。  
    链接：[PR #214595](https://github.com/openclaw/openclaw/pull/214595)

- **[#214334] npm 替换安装包时保存 Gateway 重启状态**
  - 防止运行中的 Gateway 被 npm 替换包后，关闭 worker 加载新代码并因缺少新状态字段失败。
  - 状态：开放中，已有充分验证证据。  
    链接：[PR #214334](https://github.com/openclaw/openclaw/pull/214334)

- **[#214583] 为旧 Gateway 升级提供明确收尾指引**
  - 修复新 CLI 拒绝重启旧 Gateway 后，仍提示用户等待就绪而没有实际解决旧进程问题的文档/交互缺陷。
  - 状态：开放中，P2。  
    链接：[PR #214583](https://github.com/openclaw/openclaw/pull/214583)

- **[#214591] 允许输入 `/reset` 解除预防性暂停的聊天**
  - 解决聊天在渠道中被预防性暂停后，提示用户 `/reset`，但命令又因渠道路径被拒绝的问题。
  - 状态：开放中，P2。  
    链接：[PR #214591](https://github.com/openclaw/openclaw/pull/214591)

### 会话、代理与编排

- **[#214492] 将零等待消息并入忙碌会话的当前轮次**
  - 多个 worker 向同一协调会话发送 `sessions_send` 消息时，不再逐条串行消耗模型轮次。
  - 可改善多代理协作效率，但涉及安全边界，合并前需重点审查。
  - 状态：开放中，等待作者。  
    链接：[PR #214492](https://github.com/openclaw/openclaw/pull/214492)

- **[#214571] 修复 Claude CLI 在中途 note 后丢失最终回答**
  - 根因是仅依据 turn 的最终结果判断是否发送回复；中途 `NO_REPLY` 会错误丢弃已完成的答案。
  - 状态：开放中，已有充分验证证据。  
    链接：[PR #214571](https://github.com/openclaw/openclaw/pull/214571)

- **[#214580] 沙箱流重启时保留原始访问权限**
  - 持久化沙箱流在重启进程后保留请求者 profile、scope 和登录来源，避免现有自动化恢复时被拒绝。
  - 属于安全敏感变更。
  - 状态：开放中，等待作者。  
    链接：[PR #214580](https://github.com/openclaw/openclaw/pull/214580)

- **[#214560] 为紧上下文窗口预留压缩输出空间**
  - 调整输入、输出上限和压缩请求的预算关系，降低长工具回合出现“conversation no longer fits”的概率。
  - 状态：开放中，P2。  
    链接：[PR #214560](https://github.com/openclaw/openclaw/pull/214560)

- **[#214596] 防止并发浏览器会话互相劫持隐式标签页**
  - 多个会话共享浏览器配置且未指定 `targetId` 时，不再依赖全局 `runtime.lastTargetId`。
  - 状态：开放中，P2。  
    链接：[PR #214596](https://github.com/openclaw/openclaw/pull/214596)

### 性能与产品演进

- **[#214579] 在 worker 启动前准备 Gateway 连接**
  - 将 Gateway WebSocket 建连与 custody/runtime 启动并行化，缩短云会话首轮延迟。
  - 已关闭，描述显示为已落地或完成本轮处理。  
    链接：[PR #214579](https://github.com/openclaw/openclaw/pull/214579)

- **[#214581] 将初始输入提交与推理流水线化**
  - 避免等待初始 transcript ACK 后才发起首个模型请求，减少一次网络往返。
  - 状态：开放中，等待作者。  
    链接：[PR #214581](https://github.com/openclaw/openclaw/pull/214581)

- **[#214575] 缩小云 worker 启动帧**
  - 原始启动帧约 **485 KB**，从发送到接收约 **539 ms**；该 PR 尝试压缩负载。
  - 已关闭。  
    链接：[PR #214575](https://github.com/openclaw/openclaw/pull/214575)

- **[#214576] 在 Gateway hello 过程中并行加载 turn runtime**
  - 避免等待 `hello-ok` 后才导入运行时模块。
  - 已关闭。  
    链接：[PR #214576](https://github.com/openclaw/openclaw/pull/214576)

- **[#213579] 退役内置 Dreaming，同时保留已有记忆**
  - 停止默认启动 Dreaming 及其调度，不再展示对应控制项，但不丢弃现有记忆和自动化。
  - 这是今日跨度最大的产品方向变更，涉及 CLI、Gateway、多个记忆扩展、文档和脚本。
  - 状态：开放中，XL/P2。  
    链接：[PR #213579](https://github.com/openclaw/openclaw/pull/213579)

- **[#214587] 将 Settings → Updates 改为时间线式界面**
  - 聚合版本状态、提交、尝试记录和失败步骤，替代分散的状态行、弹窗及历史组件。
  - 状态：开放中，等待作者。  
    链接：[PR #214587](https://github.com/openclaw/openclaw/pull/214587)

### 整体推进评价

今日 PR 数量与待合并规模都很高，且覆盖更新、会话、浏览器、安全、UI 和性能多个核心层面。  
其中更新链路、启动性能和会话编排已形成较完整的修复组合，说明维护团队正在系统性处理 v2026.12.x 后的生产问题。  
但 **255 条待合并 PR** 也意味着审查吞吐和集成风险较高；尤其是安全敏感、会话状态和自动压缩相关改动，不宜仅依赖批量合并。

---

## 4. 社区热点

### Issues

1. **[#168955] Windows 启动从约 410 秒退化至约 1030 秒**
   - 24 条评论，P1。
   - `sidecars.control-ui-assets` 阶段阻塞约 **477 秒**，是启动变慢的主要线索。
   - 反映 NAS、Docker、插件树和大资源环境下的启动性能已成为长期痛点。  
     链接：[Issue #168955](https://github.com/openclaw/openclaw/issues/168955)

2. **[#207162] Linux ext4 下 SQLite WAL inode 被替换后发生 B-tree 损坏**
   - 24 条评论，P0，标记 `impact:data-loss`、`impact:crash-loop`。
   - 事件发生在运行中的 Gateway 持有 WAL 文件期间，属于严重数据完整性风险。
   - 讨论核心是原子替换 WAL 时的文件描述符、inode 与 SQLite 并发写入安全。  
     链接：[Issue #207162](https://github.com/openclaw/openclaw/issues/207162)

3. **[#114414] 2026-12-07 到期 TODO 清扫**
   - 21 条评论。
   - 汇总 CI 认证、Zizmor 安全扫描等过期任务。
   - 反映项目在快速扩张后出现技术债和自动化维护债务。  
     链接：[Issue #114414](https://github.com/openclaw/openclaw/issues/114414)

4. **[#150238] Skill Workshop Experience Review 缺少上下文预算/跳过策略**
   - 19 条评论，1 个赞，P2。
   - 超大前台会话下，评审复用前台模型上下文，可能导致成本、延迟和上下文溢出不可控。
   - 是功能需求，但本质上也是上下文治理与资源控制问题。  
     链接：[Issue #150238](https://github.com/openclaw/openclaw/issues/150238)

5. **[#40001] Write 工具缺少 append 模式，Cron 隔离会话可能覆盖共享文件**
   - 19 条评论，1 个赞，P2，标记 `impact:data-loss`。
   - 多个会话写 `memory/YYYY-MM-DD.md` 时可能静默覆盖已有内容。
   - 这是自动化长期运行中的高可信数据丢失风险。  
     链接：[Issue #40001](https://github.com/openclaw/openclaw/issues/40001)

6. **[#181662] npm 更新期间 Gateway 停止约 19 分钟**
   - 15 条评论，P2。
   - 用户明确报告 `openclaw update` 在 `activating` 阶段长时间保持 Gateway 停止。
   - 与今日多个更新/启动修复 PR 高度相关。  
     链接：[Issue #181662](https://github.com/openclaw/openclaw/issues/181662)

7. **[#6615] 为 exec-approvals 增加 denylist**
   - 15 条评论，8 个赞。
   - 社区希望支持“允许全部，但明确阻止某类危险命令”的策略。
   - 是今日功能讨论中较明确、易产品化的需求。  
     链接：[Issue #6615](https://github.com/openclaw/openclaw/issues/6615)

8. **[#194664] Codex protected continuation 阻断所有后续消息**
   - 13 条评论，P0，标记发布阻塞。
   - 前台回复后若 CLI OAuth 登录进程仍在等待，后续消息和 Retry 均无法进入推理。
   - 状态表现为“Stop 无活动任务”，但会话实际不可用。  
     链接：[Issue #194664](https://github.com/openclaw/openclaw/issues/194664)

### Pull Requests

- **[#213579] 退役 bundled Dreaming**
  - 今日最受关注的架构性 PR 之一。
  - 核心诉求是降低默认后台负担，同时避免升级时删除用户已有记忆和自动化。  
    链接：[PR #213579](https://github.com/openclaw/openclaw/pull/213579)

- **[#214492] 零等待消息并入忙碌会话**
  - 反映当前多代理编排中“每个报告占用一个模型轮次”的效率瓶颈。
  - 社区希望提升协调器与 worker 之间的消息吞吐。  
    链接：[PR #214492](https://github.com/openclaw/openclaw/pull/214492)

- **[#214587] 更新页面时间线化**
  - 直接回应用户对更新过程不可见、失败原因难理解、状态分散的抱怨。  
    链接：[PR #214587](https://github.com/openclaw/openclaw/pull/214587)

---

## 5. Bug 与稳定性

### P0：数据完整性、发布与会话阻断

1. **[#207162] SQLite WAL inode 被替换后 B-tree 损坏并触发 SIGKILL**
   - Linux ext4、生产稳定版环境。
   - 涉及潜在数据丢失和 Gateway 崩溃循环。
   - **修复 PR：未发现明确对应 PR。**  
     链接：[Issue #207162](https://github.com/openclaw/openclaw/issues/207162)

2. **[#194664] Codex protected continuation 使会话后续消息全部失败**
   - P0、发布阻塞。
   - Issue 标记 `linked-pr-open`，但摘要中未提供明确 PR 号。
   - **修复状态：疑似已有关联 PR，需维护者确认。**  
     链接：[Issue #194664](https://github.com/openclaw/openclaw/issues/194664)

3. **[#211931] Control UI 更新 npm 安装失败**
   - P0、发布阻塞。
   - UI 发起更新时错误提示“无 Git release”，实际 npm registry 已存在目标版本。
   - **修复 PR：未发现明确对应 PR。**  
     链接：[Issue #211931](https://github.com/openclaw/openclaw/issues/211931)

4. **[#210913] Google AI Ultra OAuth 返回 403**
   - P0、认证提供方阻塞。
   - Google 侧提示应用未完成验证或仍处于 Testing 模式。
   - **修复 PR：未发现明确对应 PR；可能需要外部 OAuth 配置或发布流程配合。**  
     链接：[Issue #210913](https://github.com/openclaw/openclaw/issues/210913)

### P1：启动性能、安全与消息路由

5. **[#168955] Windows 启动性能回归**
   - Gateway ready 从约 410 秒增至约 1030 秒，`control-ui-assets` 阻塞约 477 秒。
   - **修复 PR：未发现明确对应 PR。**  
     链接：[Issue #168955](https://github.com/openclaw/openclaw/issues/168955)

6. **[#90840] 子代理完成内容被直接发送到用户聊天**
   - P1，标记回归、消息丢失和安全影响。
   - `sessions_spawn mode="run"` 的子代理原始输出绕过父代理摘要，直接进入 QQBot 私聊。
   - **修复 PR：未发现明确对应 PR。**  
     链接：[Issue #90840](https://github.com/openclaw/openclaw/issues/90840)

7. **[#133296] Secrets 将共享 auth-profile 错误路由到 agent store**
   - P1，安全与认证相关。
   - `secrets configure/apply` 未保留 auth profile 来源，可能把共享凭据路由到错误存储。
   - **修复 PR：未发现明确对应 PR。**  
     链接：[Issue #133296](https://github.com/openclaw/openclaw/issues/133296)

8. **[#210881] 编辑被隔离的 MEMORY.md/USER.md 后无法恢复**
   - P1。
   - v2026.12.1 中文档化的人工编辑恢复路径失效。
   - **修复 PR：未发现明确对应 PR。**  
     链接：[Issue #210881](https://github.com/openclaw/openclaw/issues/210881)

### P2：重要可靠性与体验问题

9. **[#40001] Write 无 append 模式导致共享文件被覆盖**
   - 已有复现、数据丢失风险。
   - **修复 PR：未发现明确对应 PR。**  
     链接：[Issue #40001](https://github.com/openclaw/openclaw/issues/40001)

10. **[#205202] 更新到 2026.11.10 时 candidate Doctor 读取旧会话存储失败**
    - 更新阻塞。
    - 标记 `queueable-fix`，但未提供明确 PR 号。
    - **修复状态：可能已有队列修复，需维护者核对。**  
      链接：[Issue #205202](https://github.com/openclaw/openclaw/issues/205202)

11. **[#165663] Gateway 启动的子进程未可靠清理**
    - 长期运行后出现高 CPU、高 RSS、SQLite 锁竞争和 WhatsApp 待投递通知。
    - **修复 PR：未发现明确对应 PR。**  
      链接：[Issue #165663](https://github.com/openclaw/openclaw/issues/165663)

12. **[#158144] Claude CLI 长会话固定使用已触发周限额的 Anthropic profile**
    - 不会切换到 `auth.order` 中下一个可用 profile，而是每轮模型 fallback。
    - **修复 PR：未发现明确对应 PR。**  
      链接：[Issue #158144](https://github.com/openclaw/openclaw/issues/158144)

13. **[#137710] Native Codex 完成但不唤醒 `sessions_yield` 父会话**
    - 子任务完成已写入记录，父会话承诺的后续轮次却未启动。
    - Issue 标记 `linked-pr-open`，未提供明确 PR 号。
    - **修复状态：疑似已有关联 PR。**  
      链接：[Issue #137710](https://github.com/openclaw/openclaw/issues/137710)

14. **[#138528] Cron 被 exec approval 阻塞后，恢复机制丢失失败原因**
    - 用户只能看到“aborted”和泛化提示，无法获知真正原因是 `blocked_tool_call`。
    - 标记 `fix-shape-clear`，但未提供明确 PR 号。
    - **修复状态：可能有排队中的修复。**  
      链接：[Issue #138528](https://github.com/openclaw/openclaw/issues/138528)

15. **[#203398] 子代理浏览器标签页没有数量上限与回收**
    - 子代理、Cron、ACP 会话被排除在周期清理之外。
    - **修复 PR：未发现明确对应 PR。**  
      链接：[Issue #203398](https://github.com/openclaw/openclaw/issues/203398)

16. **[#182143] Memory search 的 sqlite-vec KNN 重复计算余弦距离**
    - 650 向量索引单次查询约 **1.1 秒**。
    - **修复 PR：未发现明确对应 PR。**  
      链接：[Issue #182143](https://github.com/openclaw/openclaw/issues/182143)

17. **[#194164] Gateway 启动后不自动开始 Memory indexing**
    - 直到某次 agent 调用 `memory_search` 才创建索引管理器。
    - **修复 PR：未发现明确对应 PR。**  
      链接：[Issue #194164](https://github.com/openclaw/openclaw/issues/194164)

### 已关闭或已有明确修复迹象

- 模型 fallback 通知曾泄漏到外部频道，现已关闭：  
  [Issue #92473](https://github.com/openclaw/openclaw/issues/92473)
- Exec approval 未识别 mount point 的问题已关闭：  
  [Issue #124306](https://github.com/openclaw/openclaw/issues/124306)
- CLI 配置含 `plugins` 时帮助命令慢约 **35 倍**的问题已关闭：  
  [Issue #114067](https://github.com/openclaw/openclaw/issues/114067)
- Feishu 工具行 emoji 前缀回归已关闭：  
  [Issue #177277](https://github.com/openclaw/openclaw/issues/177277)
- 大型会话 snapshot 与 compact 失败问题已关闭：  
  [Issue #181084](https://github.com/openclaw/openclaw/issues/181084)

---

## 6. 功能请求与路线图信号

### 高概率进入近期版本

1. **Exec approvals denylist**
   - 用户希望既保持日常命令免审批，又能针对发送邮件、删除数据等危险操作强制阻断。
   - 与现有 allowlist 互补，产品定义清晰，较适合快速纳入安全策略层。  
     需求：[Issue #6615](https://github.com/openclaw/openclaw/issues/6615)

2. **Write append 模式**
   - 多会话和 Cron 写共享 memory/日志文件已是常见场景，继续只提供覆盖写入风险过高。
   - 可能与文件权限、原子写入和多会话协调一并设计。  
     需求：[Issue #40001](https://github.com/openclaw/openclaw/issues/40001)

3. **Cron 生命周期与预算**
   - 用户希望支持 `--until`、`--max-runs`、累计运行次数和磁盘回收。
   - 与 [#179698](https://github.com/openclaw/openclaw/issues/179698) 的 `usageFamilySessionIds` 引用泄漏问题相互关联，应作为统一调度生命周期设计处理。  
     需求：[Issue #130247](https://github.com/openclaw/openclaw/issues/130247)

4. **单模型 usage/cost 汇总**
   - 当前数据存在于 JSONL，但缺少聚合视图；用户希望按模型分析成本与使用组合。
   - 可作为费用预算、限流和模型路由优化的基础设施。  
     需求：[Issue #13219](https://github.com/openclaw/openclaw/issues/13219)

5. **Context budget 与压缩策略**
   - Skill Workshop 评审缺少上下文预算，紧窗口下的自动压缩失败也正在修复。
   - [#214560](https://github.com/openclaw/openclaw/pull/214560) 与 [#214597](https://github.com/openclaw/openclaw/pull/214597) 表明上下文预算将成为下一阶段重点。  
     需求：[Issue #150238](https://github.com/openclaw/openclaw/issues/150238)

6. **文件系统沙箱配置**
   - 用户希望通过 `tools.fileAccess` 配置允许和拒绝路径。
   - 需求热度高，但涉及复杂平台差异和安全边界，预计需分阶段实现。  
     需求：[Issue #7722](https://github.com/openclaw/openclaw/issues/7722)

### 中期路线图信号

7. **运行时 checkpoint 与 bounded yield**
   - 对长时间前台任务设置静默时间或工具调用预算，超限后先发布状态并有序让出执行。
   - 与多代理编排、消息合并和 Cron 生命周期高度相关。  
     需求：[Issue #138990](https://github.com/openclaw/openclaw/issues/138990)

8. **Reaction 触发代理轮次**
   - 用户希望通过 emoji reaction 主动唤醒代理，实现投票、确认和交互式选择。
   - 适合作为 opt-in 渠道能力。  
     需求：[Issue #17840](https://github.com/openclaw/openclaw/issues/17840)

9. **语音通话语言配置**
   - 经典语音通话目前固定使用英语识别和 `<Say>`，用户希望支持其他语言。
   - 需同步考虑 Twilio、实时语音和其他提供商差异。  
     需求：[Issue #164965](https://github.com/openclaw/openclaw/issues/164965)

10. **Dreaming 退役后的记忆产品形态**
    - [#213579](https://github.com/openclaw/openclaw/pull/213579) 已给出明确方向：停止默认 Dreaming，但保留用户现有记忆。
    - 后续预计需要明确哪些记忆能力由 `memory-core`、LanceDB、wiki 或 Knowledge 插件承担，避免功能空档。  
      PR：[PR #213579](https://github.com/openclaw/openclaw/pull/213579)

---

## 7. 用户反馈摘要

### 主要真实痛点

- **升级不可靠且恢复路径不清晰**
  - 用户遇到 Gateway 长时间停止、版本回滚、Control UI 更新失败、CLI 与 Gateway 版本不一致等问题。
  - 现有更新 UI 分散显示步骤码和历史，用户难以判断“当前运行什么版本、卡在哪一步、是否可回滚”。  
    示例：[Issue #181662](https://github.com/openclaw/openclaw/issues/181662)、[Issue #211931](https://github.com/openclaw/openclaw/issues/211931)、[PR #214587](https://github.com/openclaw/openclaw/pull/214587)

- **长会话和 Cron 场景下状态管理不可靠**
  - 大型会话造成 snapshot 延迟，Cron 隔离会话会覆盖共享 memory 文件，任务无法设置结束条件，历史也可能无法回收。
  - 用户真正需要的是可预测的并发、写入和生命周期语义。  
    示例：[Issue #40001](https://github.com/openclaw/openclaw/issues/40001)、[Issue #130247](https://github.com/openclaw/openclaw/issues/130247)、[Issue #179698](https://github.com/openclaw/openclaw/issues/179698)

- **多代理结果路由可能丢失或泄露**
  - 子代理原始输出可能直接发送给用户，父代理摘要无法接管；Codex 完成也可能无法唤醒父会话。
  - 这不仅是体验问题，也会影响隐私边界和编排正确性。  
    示例：[Issue #90840](https://github.com/openclaw/openclaw/issues/90840)、[Issue #137710](https://github.com/openclaw/openclaw/issues/137710)、[Issue #173650](https://github.com/openclaw/openclaw/issues/173650)

- **启动速度无法满足生产环境要求**
  - Windows 从约 410 秒增至 1030 秒，NAS/Docker 插件扫描也曾耗时约 58 秒。
  - 对于 Gateway、桌面端和自托管用户，这直接决定升级可用性与服务恢复时间。  
    示例：[Issue #168955](https://github.com/openclaw/openclaw/issues/168955)、[Issue #187350](https://github.com/openclaw/openclaw/issues/187350)

- **认证与额度切换不稳定**
  - Google OAuth 403、Anthropic profile 周限额后不切换、OAuth refresh 无重试，均会造成会话突然不可用。
  - 用户期待 agent 能自动从暂时性或限额故障中恢复。  
    示例：[Issue #210913](https://github.com/openclaw/openclaw/issues/210913)、[Issue #158144](https://github.com/openclaw/openclaw/issues/158144)、[Issue #8673](https://github.com/openclaw/openclaw/issues/8673)

### 满意与正向信号

- v2026.12.4 对共享会话恢复权限的修复获得明确认可，社区欢迎更严格的所有权绑定。
- 多代理、Cron、记忆索引和浏览器并发说明项目已进入真实生产编排阶段，用户正在围绕高阶工作流提出需求。
- [#213579](https://github.com/openclaw/openclaw/pull/213579) 的方向受到关注：减少默认后台功能，同时承诺不删除已有记忆，降低升级迁移阻力。
- 今日 PR 中有多项直接改善首轮延迟、worker 启动和会话吞吐的优化，显示维护团队开始以可量化延迟指标推进性能工作。

---

## 8. 待处理积压

### 长期或高热度、仍需维护者关注

1. **[#114414] 2026-12-07 到期 TODO sweep**
   - 包含过期 CI 认证、Zizmor 配置等自动化债务。
   - 建议将安全扫描和 CI 认证清理单独拆分并设定负责人。  
     链接：[Issue #114414](https://github.com/openclaw/openclaw/issues/114414)

2. **[#168955] Windows 启动性能回归**
   - 自 2026-10-11 起持续存在，评论热度高，当前未发现明确修复 PR。
   - 建议以 `control-ui-assets` 为首要 profiling 目标。  
     链接：[Issue #168955](https://github.com/openclaw/openclaw/issues/168955)

3. **[#207162] SQLite WAL/B-tree 损坏**
   - P0、数据丢失、崩溃循环，且为生产现场事故。
   - 建议尽快建立最小复现、核对 WAL inode 替换逻辑，并提供数据库恢复指引。  
     链接：[Issue #207162](https://github.com/openclaw/openclaw/issues/207162)

4. **[#40001] Write 工具无 append**
   - 长期存在且持续新增评论，对共享 memory 和 Cron 工作流影响直接。  
     链接：[Issue #40001](https://github.com/openclaw/openclaw/issues/40001)

5. **[#6615] Exec approvals denylist**
   - 高赞、高评论的功能请求，同时带有安全审查标签。
   - 建议明确默认拒绝语义、glob/路径匹配和命令别名处理。  
     链接：[Issue #6615](https://github.com/openclaw/openclaw/issues/6615)

6. **[#7722] 文件系统沙箱配置**
   - 早期提出但仍持续活跃，直接对应多租户、插件和工具执行安全。  
     链接：[Issue #7722](https://github.com/openclaw/openclaw/issues/7722)

7. **[#13219] 按模型统计使用量**
   - 成本分析是高频生产需求，也是限流、预算和路由策略的基础。  
     链接：[Issue #13219](https://github.com/openclaw/openclaw/issues/13219)

8. **[#13615] 外部 API 限流与退避**
   - 需求从 2026-02 起未关闭，涉及稳定性与成本控制。
   - 建议与 OAuth refresh 重试和供应商 fallback 统一设计。  
     链接：[Issue #13615](https://github.com/openclaw/openclaw/issues/13615)

9. **[#165663] 子进程清理**
   - 影响长期运行 Gateway 的 CPU、RSS、SQLite 锁和消息投递。
   - 属于资源生命周期积压，不宜长期标记为普通 Issue。  
     链接：[Issue #165663](https://github.com/openclaw/openclaw/issues/165663)

10. **[#187350] 插件元数据扫描拖慢启动**
    - Issue 已关闭，但性能结论值得保留为回归测试基线：约 6,495 文件树耗时 58.1 秒。  
    链接：[Issue #187350](https://github.com/openclaw/openclaw/issues/187350)

### PR 审查积压

今日仍有 **255 条待合并 PR**。建议维护者优先审查：

- 更新和重启链路：
  - [PR #214555](https://github.com/openclaw/openclaw/pull/214555)
  - [PR #214600](https://github.com/openclaw/openclaw/pull/214600)
  - [PR #214595](https://github.com/openclaw/openclaw/pull/214595)
  - [PR #214334](https://github.com/openclaw/openclaw/pull/214334)

- 会话状态与安全边界：
  - [PR #214492](https://github.com/openclaw/openclaw/pull/214492)
  - [PR #214580](https://github.com/openclaw/openclaw/pull/214580)
  - [PR #214571](https://github.com/openclaw/openclaw/pull/214571)

- 上下文压缩：
  - [PR #214560](https://github.com/openclaw/openclaw/pull/214560)
  - [PR #214597](https://github.com/openclaw/openclaw/pull/214597)

- 插件与发布兼容性：
  - [PR #214594](https://github.com/openclaw/openclaw/pull/214594)
  - [PR #213579](https://github.com/openclaw/openclaw/pull/213579)

---

## 项目健康度结论

**开发活跃度：高**  
**版本发布节奏：快**  
**社区讨论强度：高**  
**稳定性健康度：偏弱**  
**发布就绪度：需谨慎**

OpenClaw 当前的主要优势是迭代速度、功能覆盖和真实生产反馈充足；主要风险集中在 **Gateway 更新链路、SQLite 状态完整性、子代理/父会话编排、OAuth 凭据治理和长时间运行资源清理**。  
建议下一阶段优先将 v2026.12.4 后的 P0/P1 回归修复打包为补丁版本，并为 SQLite WAL、更新重启和 Codex continuation 建立稳定版阻断测试。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向分析报告

**分析日期：2026-12-07**  
**数据口径：各仓库过去 24 小时 GitHub Issues、Pull Requests 与 Releases 更新**

---

## 1. 生态全景

当前生态呈现“**高强度开发、稳定性承压、交付节奏分化**”的总体态势：OpenClaw、QwenPaw、Hermes Agent 日均处理量分别达到 500/18/50 和 500/32/50 条 Issue/PR，明显高于其他项目；NanoBot、LobsterAI、OpenHuman 则处于功能打磨或定向修复阶段。与此同时，生态重心已从“是否具备 Agent 能力”转向**长会话一致性、状态存储、权限隔离、渠道可靠投递、升级恢复与多 Agent 编排**。

各项目普遍面临“修复 PR 数量高于实际交付”的矛盾：OpenClaw 有 255 条待合并 PR，QwenPaw 有 31 条，Hermes Agent 有 34 条，而多数项目今日均未发布新版本。安全治理成为共同主旋律，OpenClaw、PicoClaw、QwenPaw、OpenHuman 都集中暴露了跨工具入口的权限绕过、凭据路由、子代理越权或策略不一致问题。

---

## 2. 各项目活跃度对比

| 项目 | 今日 Issues | 今日 PR | Release | 待合并 PR | 核心态势 | 健康度 |
|---|---:|---:|---|---:|---|---|
| **OpenClaw** | 500 | 500 | **v2026.12.4** | 255 | 超级活跃，但发布与状态存储风险突出 | **活跃度高，稳定性偏弱** |
| **Hermes Agent** | 50 | 50 | 无 | 34 | 压缩、Docker、Windows、Desktop 回归并行收敛 | **中高，交付偏慢** |
| **QwenPaw** | 18 | 32 | 无 | 31 | 远程访问、Memory、频道可靠性高密度修复 | **中高活跃，发布成熟度偏低** |
| **NanoBot** | 4 | 38 | 无 | 3 | WebUI 打磨、CI 加速、测试瘦身 | **高活跃、低积压** |
| **OpenHuman** | 1 | 9 | 无 | 9 | 聚焦安全门、隐私模式和 Agent 权限隔离 | **良好，闭环偏慢** |
| **LobsterAI** | 1 | 4 | 无 | 1 | 桌面回合结算与压缩恢复修复 | **中等，修复集中** |
| **PicoClaw** | 4 | 3 | 无 | 1 | 安全边界问题突出，维护治理承压 | **中低，安全风险偏高** |
| **IronClaw** | 1 | 0 | 无 | 0 | 仅新增 Provider 提案，无实现活动 | **低活跃** |

### 活跃度分层

- **超高速迭代层：OpenClaw**
  - 500 Issues + 500 PR，且有正式 Release。
  - 但高吞吐没有完全转化为稳定性，SQLite WAL 损坏、更新后 Gateway 停止等 P0/P1 问题仍突出。
- **高密度修复层：Hermes Agent、QwenPaw**
  - 都有 50 条以上 PR，但待合并数量高、无新版本。
  - 当前重心是把 beta/主分支中的大量修复真正收敛成稳定发行。
- **体验与工程效率层：NanoBot**
  - 38 条 PR 中大量已关闭/合并，待合并仅 3 条。
  - 正在从 WebUI“可运行”走向“细节成熟”，同时显著优化 CI。
- **定向治理层：OpenHuman、LobsterAI、PicoClaw**
  - 更新量较少，但主要集中在安全边界、会话状态和部署体验等高价值问题。
- **低变更层：IronClaw**
  - 今日只有一个 Provider 集成提案，没有实现或发布活动。

---

## 3. OpenClaw 在生态中的定位

### 3.1 优势

1. **生态规模明显领先**
   - 今日 Issue/PR 更新量均为其他项目的数倍至数十倍。
   - 同时具备正式版本发布、更新渠道、WebUI、CLI、Gateway、插件、多渠道和多 Agent 编排，是本组项目中产品形态最完整的运行时之一。

2. **生产场景覆盖广**
   - 已深入 NAS、Docker、Windows、自托管、OAuth、多模型 fallback、Cron、浏览器和共享会话等真实场景。
   - 其问题不只是概念验证缺陷，而是大规模长期运行后的状态、升级和资源生命周期问题。

3. **安全修复方向明确**
   - v2026.12.4 强化共享会话恢复时的请求者身份绑定，并将模型权限策略扩展到聊天之外的自动化、子代理和 Cron 路径。
   - 相比只提供轻量聊天或单 Agent 工具的项目，OpenClaw 更接近“个人 Agent 操作系统”。

4. **性能优化开始量化**
   - Gateway 连接与 worker 启动并行化、初始输入流水线化、首轮延迟优化等 PR 表明项目正从功能扩张转向延迟和吞吐治理。

### 3.2 技术路线差异

| 维度 | OpenClaw | 其他项目侧重 |
|---|---|---|
| 产品形态 | 完整个人 Agent Runtime / Gateway | 多为单 Agent、桌面助手或渠道机器人 |
| 编排能力 | 强：子代理、Cron、共享会话、工具调用 | 普遍较弱或尚在补齐 |
| 状态层 | SQLite、会话存储、Gateway 生命周期 | 有的轻量无状态，有的仅内存/JSONL |
| 扩展方式 | 插件、模型 Provider、工具、渠道 | 以 MCP、Provider、Skill、WebUI 为主 |
| 当前核心矛盾 | 高吞吐下的状态完整性与升级可靠性 | 多数是权限边界、交付闭环或产品体验 |

### 3.3 社区规模对比

OpenClaw 的 500/500 更新量远超其余项目总和，处于**第一梯队且差距显著**。但待合并 PR 达 255 条，也意味着：

- 社区供给极大；
- 审查吞吐、集成测试和发布纪律成为瓶颈；
- “Issue/PR 很多”不能直接等同于“成熟度高”。

Hermes Agent 与 QwenPaw构成第二梯队；NanoBot 虽体量更小，但合并效率较高，属于“小而精”的快速迭代型项目。

---

## 4. 共同关注的技术方向

### 4.1 长会话、压缩与状态一致性

涉及：**OpenClaw、Hermes Agent、QwenPaw、LobsterAI**

- **OpenClaw**
  - SQLite WAL/B-tree 损坏。
  - 长会话 snapshot、compact 失败。
  - 子代理/父会话终态传递不一致。
- **Hermes Agent**
  - 自动压缩三次后仍超过上下文限制。
  - 压缩后停止守卫误报协议违规。
  - Desktop 重启后继续读取旧 ancestor session。
- **QwenPaw**
  - `history.db` 迁移后从 203 MB 膨胀至约 6 GB。
  - `full_history=true` 导致无界增长。
- **LobsterAI**
  - 压缩摘要被中断后需要从已保存 chunks 恢复。

**共同诉求：** 压缩不能只生成摘要，还必须保证消息链、会话 rollover、持久化终态和重启恢复的一致性；需要容量上限、迁移清理及可观测指标。

### 4.2 工具权限与沙箱边界统一

涉及：**OpenHuman、PicoClaw、QwenPaw、OpenClaw**

- **OpenHuman**：实时语音、组合工具、MCP、子 Agent、定时任务均需要进入统一安全门。
- **PicoClaw**：工作区限制、符号链接、命令引用、MCP 和 `edit_file/append_file` 路径覆盖不一致。
- **QwenPaw**：MCP/Driver 需要强制经过 Policy、File Guard、Tool Guard。
- **OpenClaw**：模型权限开始覆盖自动化、Cron 和子代理；共享会话恢复需绑定原请求者。

**共同诉求：** 权限判定应从“入口类型”下沉到统一执行层，不能仅靠每个工具单独维护规则；组合工具必须能看见真实子工具。

### 4.3 更新、启动与恢复链路可靠性

涉及：**OpenClaw、Hermes Agent、NanoBot、PicoClaw**

- OpenClaw：npm 更新期间 Gateway 停止约 19 分钟，Control UI 更新失败。
- Hermes Agent：Windows 更新后 host Gateway 停止；Docker 每次执行命令提示 pnpm 安装失配。
- NanoBot：准备让 WebUI 直接停止当前 Gateway。
- PicoClaw：用户要求明确上游维护与 Fork 分流关系。

**共同诉求：** 用户需要知道“当前运行哪个版本、更新卡在哪一步、失败如何回滚、Gateway 是否真正恢复”，而不是只看到一个 activating/success 状态。

### 4.4 渠道可靠投递与消息可恢复

涉及：**QwenPaw、OpenClaw、Hermes Agent、NanoBot**

- QwenPaw：频道投递失败会取消整个 Agent Turn，导致已生成回答丢失；QQ 群消息可被静默丢弃。
- OpenClaw：子代理原始输出直接进入用户聊天、Codex 完成不能唤醒父会话。
- Hermes Agent：Discord 语音回复发送到错误频道。
- NanoBot：Slack thread 上下文重复注入。

**共同诉求：** 模型生成、工具执行和渠道投递需要解耦；投递失败应保留结果并提供重试，而不是取消整轮任务。

### 4.5 多模型与多 Provider 兼容

涉及：**NanoBot、IronClaw、PicoClaw、QwenPaw、OpenClaw**

- NanoBot：Groq 拒绝含其他 Provider `reasoning_content` 的历史。
- IronClaw：请求将 OpenAny 纳入内置 OpenAI-compatible Provider。
- PicoClaw：LLMTR Provider PR 长期无结论。
- QwenPaw：agent2api 的 usage 空值导致校验失败；国产决策模型接入需求升温。
- OpenClaw：OAuth、额度切换和 Provider fallback 不稳定。

**共同诉求：** Provider 层不能只兼容“单个模型的干净请求”，还要处理历史消息清洗、usage 缺省、流式工具调用、鉴权刷新和多供应商切换。

### 4.6 成本、预算与生命周期治理

涉及：**OpenClaw、QwenPaw、Hermes Agent**

- OpenClaw：Cron 需要 `--until`、`--max-runs`、成本统计、上下文预算和磁盘回收。
- QwenPaw：Memory 写入模型、reranker 和检索预算持续演进。
- Hermes Agent：Gateway 已结算结果未清理，`state.db` 可增长到约 1 GB。

**共同诉求：** Agent 成本不能只统计单轮 token，还应覆盖长期存储、子代理、Cron、压缩重试和后台任务。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构与关键差异 |
|---|---|---|---|
| **OpenClaw** | Gateway、多渠道、插件、Cron、子代理、浏览器、模型路由 | 高级个人用户、自托管团队、Agent 开发者 | 完整运行时；能力广但状态、升级和多租户边界复杂 |
| **Hermes Agent** | 终端 Agent、Desktop、Docker、Gateway、多渠道、工具生态 | 开发者、远程/NAS 用户、桌面重度用户 | Desktop 与 Gateway 并重；当前主要债务是压缩、部署和改版回归 |
| **QwenPaw** | 多渠道接入、Console、Memory、远程设备、国产模型 | 需要桌面/手机协同、长期记忆和多渠道的个人用户 | Memory 与远程访问是差异化核心；数据膨胀和频道可靠性是短板 |
| **NanoBot** | 轻量 WebUI/TUI、模型配置、Skills、触发器 | 个人用户、小型自托管、追求简洁体验的开发者 | Python/前端工程化程度高；CI/TIA 和测试瘦身突出，积压低 |
| **OpenHuman** | 实时语音、隐私模式、多 Agent、宿主工具、本地/远程模型 | 注重隐私、人机交互和本地运行的家庭/个人用户 | 安全门与权限继承是核心；多 Agent 隔离方向鲜明 |
| **LobsterAI** | 桌面多轮对话、插件上下文、DSH 自动化、压缩 | 桌面端生产力用户 | 回合协议和状态结算主导；重点是修复连续会话与任务收敛 |
| **PicoClaw** | 轻量设备 Agent、MCP、电视/IoT 控制、本地工具 | 旧手机、IoT、本地设备及边缘设备用户 | Go/嵌入式倾向明显；MCP、安全护栏和 Provider 扩展待完善 |
| **IronClaw** | Provider 目录、Agent Gateway 集成 | 多模型服务和 Agent 基础设施用户 | Rust 核心、Provider 资产目录化；今日停留在生态提案层 |

### 定位差异总结

- **完整平台型**：OpenClaw。
- **桌面与远程工程型**：Hermes Agent、QwenPaw、LobsterAI。
- **轻量 WebUI/CLI 型**：NanoBot。
- **隐私与实时交互型**：OpenHuman。
- **边缘设备与 IoT 型**：PicoClaw。
- **Provider/模型基础设施型**：IronClaw。

---

## 6. 社区热度与成熟度

### 6.1 社区热度

**第一梯队：OpenClaw**

- 500 Issues、500 PR、255 条待合并 PR。
- 热点覆盖更新重启、SQLite、会话编排、权限、浏览器、Cron、性能。
- 优势是反馈密度和生产场景丰富；风险是维护负担和集成复杂度最高。

**第二梯队：Hermes Agent、QwenPaw**

- 两者均出现 50 条 Issue/PR 更新。
- Hermes 的高热问题集中在 `state.db`、压缩和 Windows Gateway。
- QwenPaw 的高热问题集中在 Memory 启动、历史膨胀、远程授权和消息投递。
- 特点是问题描述具体，且不少已有直接修复 PR。

**第三梯队：NanoBot**

- 38 条 PR、仅 4 条 Issue、3 条待合并。
- 社区热度和外部讨论不高，但工程推进与合并效率优于其绝对规模所显示的水平。

**第四梯队：OpenHuman、LobsterAI、PicoClaw、IronClaw**

- OpenHuman 的 9 条 PR 集中且方向重要，但尚无合并和发布。
- LobsterAI 聚焦一个高影响桌面 Bug 与两项稳定性修复。
- PicoClaw 的安全问题和 stale 状态使维护信号偏弱。
- IronClaw 仅有单个 Provider 提案，社区参与最弱。

### 6.2 成熟度分层

#### 快速迭代阶段

- **OpenClaw**：功能扩张最快，但发布稳定性和 PR 审查吞吐是核心瓶颈。
- **QwenPaw**：高密度提交 beta 修复，尚未完成稳定版收敛。
- **Hermes Agent**：处于 Desktop 重设计后的集中回归期。

#### 质量巩固阶段

- **NanoBot**：CI、测试瘦身、模型配置和 WebUI 细节同时推进，已经表现出收敛倾向。
- **LobsterAI**：围绕回合状态、压缩恢复和 DSH 无进展检测进行定向加固。

#### 架构治理阶段

- **OpenHuman**：统一安全门、权限继承、隐私模式和 Agent 隔离。
- **PicoClaw**：需要从功能扩展转向统一安全执行层和明确维护策略。

#### 生态扩展准备阶段

- **IronClaw**：以 Provider 目录和兼容接口为主，目前仍缺少足够实现活动。

---

## 7. 值得关注的趋势信号

### 趋势一：Agent 项目的核心竞争点正在转向“状态正确性”

用户越来越不满足于“模型能回答”，而要求：

- 压缩后不丢终态；
- 重启后读取最新会话；
- 子代理完成后能唤醒父会话；
- 工具执行结果在渠道失败后仍可恢复；
- 状态库不会无限膨胀。

这意味着未来项目的关键指标不只是模型效果，还包括**会话一致性、持久化可靠性、恢复时间和数据可解释性**。

### 趋势二：安全模型正从入口授权升级为统一执行治理

跨入口绕过已成为最普遍的问题类型：语音、组合工具、MCP、子 Agent、Cron、文件编辑和 Shell 各自执行不同的权限逻辑。

下一代 Agent 框架需要具备：

1. 统一安全门；
2. 真实子工具可见的规则求值；
3. 身份、凭据、工作区和沙箱的可验证继承；
4. 策略不可绕过且可审计；
5. 工具名称相同也不会发生注册覆盖。

### 趋势三：多模型路由正在暴露“历史不兼容”问题

模型切换和 fallback 已进入日常使用，但多数适配层仍默认历史消息来自同一 Provider。`reasoning_content`、usage 空值、流式工具调用拆分和模型清单差异，会在长会话中集中暴露。

对开发者的启示是：**Provider 适配层必须成为一等数据模型边界**，不能只在请求发出前临时改 URL 或 API Key。

### 趋势四：更新器正在成为 Agent 产品的关键用户界面

更新不是传统桌面软件的附属功能，而是会重启 Gateway、迁移状态库、切换模型权限并改变自动化执行环境的核心操作。理想更新器应提供：

- 当前运行版本与目标版本；
- 每一步状态和预计耗时；
- 原子切换与失败回滚；
- 数据库迁移前备份；
- 更新后健康检查；
- 明确的 Gateway 恢复结果。

### 趋势五：可观测性必须覆盖“后台隐式工作”

Agent 的运行成本和风险越来越多来自不可见部分：Dreaming、Memory indexing、Cron、子代理、浏览器标签页、Gateway worker 和数据库清理。需要统一的运行时仪表盘，展示：

- 当前任务树；
- 各 Agent 身份；
- 工具调用和审批；
- 上下文/Token/费用；
- 后台任务与资源占用；
- 会话、压缩及存储生命周期。

### 趋势六：单维护者项目的巴士系数风险需要被纳入选型

NanoBot 今日多数 PR 来自同一维护者，虽然积压低、效率高，但集中度显著。相反，OpenClaw 和 Hermes/QwenPaw 虽然维护吞吐更大，却面临审查与集成瓶颈。

对技术决策者而言，应同时评估：

- 代码吞吐；
- 独立 Reviewer 数量；
- 发布纪律；
- Issue 响应闭环；
- 安全修复是否有回归测试；
- 长期维护者与组织资源。

---

## 结论

生态已经进入“**从功能可用走向可靠运行**”的关键阶段。OpenClaw 以最大的社区规模和最完整的产品形态占据核心位置，但其 P0/P1 问题、255 条待合并 PR 和状态存储风险表明，绝对活跃度尚未转化为发布成熟度。

Hermes Agent、QwenPaw、OpenHuman 正围绕长会话、远程访问和权限治理建立各自的差异化壁垒；NanoBot 以更低积压和更高工程效率快速打磨 WebUI；LobsterAI、PicoClaw 需要优先完成关键缺陷闭环与安全治理；IronClaw 则仍处于 Provider 生态扩展早期。

**短期技术决策重点不应是选择“功能最多”的项目，而应评估：**
1. 数据与会话状态是否可靠；
2. 工具权限能否统一执行；
3. 更新失败是否可恢复；
4. 修复是否真正进入正式版本；
5. 维护团队是否有足够的审查与发布能力。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-07

> 数据窗口：2026-12-06 ~ 2026-12-07（过去 24 小时）
> 仓库：[HKUDS/nanobot](https://github.com/HKUDS/nanobot)

---

## 1. 今日速览

过去 24 小时项目保持**高强度、单维护者主导的集中式开发节奏**：Issues 更新 4 条（新开/活跃 3、已关闭 1），PR 更新 38 条（待合并 3、已合并/关闭 35），无新版本发布。

核心信号是 **PR 吞吐量远高于 Issue 输入量**（38 : 4，约 9.5:1），说明维护者正处在"清理与收敛"阶段而非"需求爆发"阶段——大量 PR 为同一作者 [@chengyongru](https://github.com/chengyongru) 提交，主题高度集中于 WebUI 视觉/交互打磨、CI 提速与测试套件瘦身。

值得注意的是今日出现两条**质量工程类 PR**：测试用例从 17,565 精简至 6,149（-65%），以及 CI 双层并行 + Test Impact Analysis 改造，这通常出现在版本发布前的收敛窗口。

活跃度评估：**高（开发活跃度高，外部贡献与社区讨论度偏低）**。待合并 PR 仅 3 条，积压风险低；但 Issue 与 PR 的比例失衡，暗示 issue 分诊与用户反馈闭环仍有空间。

---

## 2. 版本发布

**本周期无新版本发布。**

结合今日 PR 内容判断，项目正处在一个**未发布的功能累积阶段**：

- WebUI 侧新特性已合入多项（[停止当前网关 #7042](https://github.com/HKUDS/nanobot/pull/7042)、[浏览器通知回复预览 #6988](https://github.com/HKUDS/nanobot/pull/6988)、[TUI 双击 Esc 编辑历史消息 #7001](https://github.com/HKUDS/nanobot/pull/7001)、[移除聊天 @ 提及数量上限 #7031](https://github.com/HKUDS/nanobot/pull/7031)）
- 工程侧有 [CI 加速 #6999](https://github.com/HKUDS/nanobot/pull/6999) 与 [测试套件合并 #7039](https://github.com/HKUDS/nanobot/pull/7039) 两项基础设施变更

这两类改动合并后通常需要一次完整回归验证，因此"暂缓发版、先收敛测试与 CI"是合理节奏。**迁移注意**：暂无线上版本发布，无破坏性变更需迁移；但测试用例数量下降 65%，建议下游贡献者在本地运行测试时留意用例 ID/名称变化对 CI 缓存键的影响。

---

## 3. 项目进展

今日 35 条 PR 关闭/合并，项目整体向前推进明显，主要集中在四条主线：

### 3.1 WebUI 交互与视觉一致性（占比最高）

| PR | 内容 |
|---|---|
| [#7042 feat(webui): stop the current gateway from settings](https://github.com/HKUDS/nanobot/pull/7042) | 在设置中新增"停止当前实例"，桌面与移动端均可用；确认弹窗明确提示所有客户端将断开。**待合并** |
| [#7024 fix(webui): unify capsule optical alignment and liquid-glass rim reattachment (NAN-639)](https://github.com/HKUDS/nanobot/pull/7024) | 修复顶栏切换视图时 Liquid Glass 描边丢失、`leftCapsuleRef` 重挂载问题 |
| [#7043 fix(webui): restore backdrop blur in the subagent drawer](https://github.com/HKUDS/nanobot/pull/7043) | 修复子智能体抽屉遮罩模糊失效（`clip-path` 创建 backdrop root 导致 filter 无法采样会话层）。**待合并** |
| [#7041 fix(webui): prevent SidebarPanel slot from clipping side panel drop shadow](https://github.com/HKUDS/nanobot/pull/7041) | 修复侧栏浮层投影被 `overflow-hidden` 硬裁切 |
| [#7022 fix(webui): center the top-bar breadcrumb with the home mark](https://github.com/HKUDS/nanobot/pull/7022) | 顶栏面包屑视觉居中校正 |
| [#7025 fix(webui): remove row-level hover and focus highlights on non-clickable settings rows](https://github.com/HKUDS/nanobot/pull/7025) | 清理不可点击设置行的误导性悬停/焦点高亮 |
| [#7021 fix(webui): clarify the session title prompt](https://github.com/HKUDS/nanobot/pull/7021) | 明确会话命名提示词时机；MCP 与 WebSocket 标题测试通过 |
| [#7017 feat(webui): streamline topbar navigation and polish multi-pane workbench UX (NAN-625/626)](https://github.com/HKUDS/nanobot/pull/7017) | 顶栏"做减法"导航重构 + 多面板工作台体验 |

### 3.2 模型接入与配置可用性（对用户价值最高）

- [#7003 fix(webui): improve model setup validation, save flow, provider ordering, and local model loading (NAN-618)](https://github.com/HKUDS/nanobot/pull/7003) — 修复 **401/403 被误报为 "not_configured"**、ModelIdPicker 丢弃 `payload.message` 等问题，是典型的"新用户上手即受挫"修复。
- [#7006 fix(webui): add model setup & disconnect feedback, hashchange auth, and recovery guidance (NAN-619)](https://github.com/HKUDS/nanobot/pull/7006) — 解决未配置模型时静默发送失败、hashchange 认证、连接断开无反馈四类静默故障。
- [#7002 fix(cli): surface static websocket errors, preserve host, clarify lifecycle and PATH (NAN-621)](https://github.com/HKUDS/nanobot/pull/7002) — WebSocket 安全校验错误改为 JSON camelCase 输出、保留 host、厘清生命周期与 PATH。

### 3.3 触发器、技能与 Skills 权限

- [#6998 feat(trigger): copy commands for the right gateway and show the latest message](https://github.com/HKUDS/nanobot/pull/6998) — 修复跨工作区触发器生成的命令指向错误队列的问题。
- [#6990 fix(skills): support symlinked user skills in restricted projects](https://github.com/HKUDS/nanobot/pull/6990) — `~/.agents/skills` 指向共享集合时此前每次扫描都被跳过并刷警告；现已纳入只读技能根。

### 3.4 工程效能与架构收敛

- [#6999 perf(ci): speed up CI execution and add fail-closed module-level Test Impact Analysis](https://github.com/HKUDS/nanobot/pull/6999) — 执行层并行 + 缓存 + 模块级 TIA，同时保留回归防护、哈希校验与 `PRAGMA synchronous = FULL`、`os.fsync` 等耐久写入。
- [#7039 test: consolidate test suites across Python, WebUI, and TUI (-65% cases)](https://github.com/HKUDS/nanobot/pull/7039) — 用例 **17,565 → 6,149（-11,416）**，净减测试代码 **34,404 LOC**，涉及 414 个测试文件，声明零生产代码改动。
- [#7036 refactor: remove retired history formatter and redundant paths](https://github.com/HKUDS/nanobot/pull/7036) — 清理 #7016 后已无调用方的 `history_message_text`。
- [#6843 test(session): verify SQLite readers while a writer is blocked](https://github.com/HKUDS/nanobot/pull/6843) — 调查 Windows 3.14 CI 首次跨会话读取超时（线程 dump 显示双 session executor 空闲、辅助线程锁超时）。

**推进幅度判断**：以"功能—体验—效能"三线并行计，本日完成度约为一个**中等规模迭代（1 个 minor release 量级）**。WebUI 成熟度显著提升（从"能跑"到"细节可打磨"），工程基建（CI/TIA）为下一次大规模并行开发扫清了成本障碍。

---

## 4. 社区热点

> 本日所有 Issue 的 👍 反应数均为 **0**，评论数 0–1 条，讨论热度整体偏低；以下按关注价值排序。

### 4.1 [#7033 [bug] 模型会@自己和自己对话，重复了几轮后都没有意识到](https://github.com/HKUDS/nanobot/issues/7033) — 已关闭
- **作者**：[wuyan1232132](https://github.com/wuyan1232132)｜创建/更新：2026-12-07｜评论 1
- **诉求**：模型在回复中自触发提及，与自身形成多轮自我对话且缺乏自我察觉——这是 **agent 循环失控（self-mention loop）** 类的可用性/成本双重风险。
- **状态**：1 条评论后即关闭，疑似维护者判定为已知行为或配置问题。**该关闭缺少说明，属于本日报中值得关注的响应质量缺口。**

### 4.2 [#7037 [Slack] Thread context injection fires redundantly on the first reply when the bot witnessed the thread's birth](https://github.com/HKUDS/nanobot/issues/7037)
- **作者**：[optman](https://github.com/optman)｜创建/更新：2026-12-07｜评论 0
- **诉求**：技术定位清晰——`nanobot/channels/slack/runtime.py:656` 的 `_with_thread_context()` 在 `current_ts == thread_ts` 分支提前 return，但**未标记 `_thread_context_attempted` 去重集合**，导致 bot 亲眼见证 thread 诞生后，首条回复仍会重复注入 thread 上下文。
- **价值**：这是高质量的最小复现式缺陷报告，含精确文件行号与分支逻辑，指出的是**幂等性/去重状态机**缺陷，而非表面症状。

### 4.3 [#7019 [bug] Groq: request fails when history contains reasoning_content from another provider](https://github.com/HKUDS/nanobot/issues/7019)
- **作者**：[last-dinosaur](https://github.com/last-dinosaur)｜创建/更新：2026-12-06｜评论 1
- **诉求**：Groq 的 OpenAI 兼容端点**拒绝携带 `reasoning_content` 的 assistant 消息**。当 Groq 被用作 `fallback_models` 兜底或经 `/model` 切换后，会话历史中已含其他厂商产生的 `reasoning_content`，导致请求直接失败。
- **价值**：暴露**跨供应商 fallback 的消息清洗缺口**——多模型路由场景下的真实痛点，影响所有混用 reasoning 模型的部署。

### 4.4 [#7030 [WebUI] Top-bar tooltips can show the previous action while hovering an adjacent button](https://github.com/HKUDS/nanobot/issues/7030)
- **作者**：[IndigoC](https://github.com/IndigoC)｜创建/更新：2026-12-07｜评论 1
- **诉求**：桌面 WebUI 顶栏工具栏（Automations / Add pane / New topic / Search）**提示框滞留**，鼠标移到相邻按钮时仍显示上一个动作的说明。
- **价值**：与今日大量顶栏 PR（[#7024](https://github.com/HKUDS/nanobot/pull/7024)、[#7022](https://github.com/HKUDS/nanobot/pull/7022)、[#7017](https://github.com/HKUDS/nanobot/pull/7017)）直接相关，属同一改动面的回归暴露。

---

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | 问题 | 严重度判断 | 已有 fix PR？ |
|---|---|---|---|
| 🔴 高 | [#7033 模型自我 @ 循环对话](https://github.com/HKUDS/nanobot/issues/7033) | **循环失控 + token 成本放大 + 用户无法自愈**，但因有明确截图与复现，危害可控 | ❌ 已关闭，未见对应 fix PR（关闭原因未在数据中说明） |
| 🔴 高 | [#7019 Groq 拒绝含 reasoning_content 的历史](https://github.com/HKUDS/nanobot/issues/7019) | **跨供应商 fallback 场景下请求彻底失败**，等同功能不可用 | ❌ 未见对应 PR；属 provider 层适配缺失 |
| 🟠 中 | [#7037 Slack thread 上下文重复注入](https://github.com/HKUDS/nanobot/issues/7037) | 幂等性缺陷；导致上下文冗余与 token 浪费，偶发 | ❌ 未见对应 PR（报告 0 评论，暂无回应） |
| 🟡 低 | [#7030 顶栏 tooltip 滞留](https://github.com/HKUDS/nanobot/issues/7030) | 纯视觉/体验缺陷，无功能影响 | ⚠️ 部分相关（顶栏改动 [#7017](https://github.com/HKUDS/nanobot/pull/7017)、[#7024](https://github.com/HKUDS/nanobot/pull/7024) 已合入，但未明示覆盖此 tooltip 逻辑） |

**同时被 PR 侧修复的历史 Bug（已闭环）**：

- [#7003](https://github.com/HKUDS/nanobot/pull/7003) — 401/403 被误映射为 `not_configured`（**认证失败被误报为"未配置"**，属高误导性缺陷）
- [#7006](https://github.com/HKUDS/nanobot/pull/7006) — 未配置模型时静默发送失败、连接断开无任何反馈
- [#7002](https://github.com/HKUDS/nanobot/pull/7002) — WebSocket 安全校验错误未透出、host 丢失
- [#7041](https://github.com/HKUDS/nanobot/pull/7041) — 侧栏投影被裁切
- [#7043](https://github.com/HKUDS/nanobot/pull/7043) — 子智能体抽屉模糊失效
- [#6843](https://github.com/HKUDS/nanobot/pull/6843) — Windows CI 跨会话读取超时（并发读写阻塞复现）
- [#6990](https://github.com/HKUDS/nanobot/pull/6990) — 符号链接技能目录在受限项目中每次扫描被跳过

**稳定性结论**：**中高**。PR 侧对"静默失败 / 错误误报"类缺陷的修复覆盖度高（[#7003](https://github.com/HKUDS/nanobot/pull/7003)、[#7006](https://github.com/HKUDS/nanobot/pull/7006)），这是明显的可靠性意识提升。但新开 Issue 中仍有 **2 个高severity问题未获任何响应或修复**，尤其 [#7019](https://github.com/HKUDS/nanobot/issues/7019) 涉及多模型路由这一核心场景。

---

## 6. 功能请求与路线图信号

### 6.1 已进入实现阶段（下一版本大概率包含）

| 需求 | 状态 | 版本信号 |
|---|---|---|
| 设置页**停止当前网关实例**（桌面 + 移动） | [#7042](https://github.com/HKUDS/nanobot/pull/7042) **待合并** | 高。补齐"重启网关 / 退出登录"之间的操作闭环，是自托管用户高频诉求 |
| 浏览器通知内**显示回复预览**（默认关闭） | [#6988](https://github.com/HKUDS/nanobot/pull/6988) 已关闭 | 中高。直击长任务场景痛点，且默认关闭说明设计上有意规避隐私顾虑 |
| **TUI 双击 Esc 编辑历史消息**并重开会话 | [#7001](https://github.com/HKUDS/nanobot/pull/7001) 已关闭 | 中。替代"重开会话或事后补一句"的纠错模式 |
| 移除**每条消息聊天 @ 引用数量上限**（原 8 个） | [#7031](https://github.com/HKUDS/nanobot/pull/7031) 已关闭 | 中高。周报类场景一次引用 9+ 会话此前直接阻断发送 |
| **触发器命令复制**对齐正确网关 + 展示最近消息 | [#6998](https://github.com/HKUDS/nanobot/pull/6998) 已关闭 | 中 |
| 多面板工作台 UX + 顶栏导航信息架构（NAN-625/626） | [#7017](https://github.com/HKUDS/nanobot/pull/7017) 已关闭 | 中高。WebUI 下一阶段主线 |

### 6.2 尚未响应、但极可能被排入下一版本

- **跨供应商 reasoning_content 清洗**（[#7019](https://github.com/HKUDS/nanobot/issues/7019)）——随着 `fallback_models` 与 `/model` 切换使用频率上升，这属于**平台级适配债务**，几乎必然进入下一版 provider 层重构。
- **Slack thread 上下文注入幂等性**（[#7037](https://github.com/HKUDS/nanobot/issues/7037)）——报告质量高、改动面小（单文件单分支），适合作为快速修复批次。
- **Agent 自我提及循环防护**（[#7033](https://github.com/HKUDS/nanobot/issues/7033)）——若确认为真实缺陷，将演化为"循环检测/最大轮次"机制，属路线图级能力。

### 6.3 路线图推断

近期 PR 标签体系高度一致地指向 **P2 优先级 + `webui`/`fix`/`enhancement` 组合**，并大量引用 Linear 工单（NAN-618/619/621/625/626/639）。这表明项目采用 **WebUI 体验深化 + 工程效能前置** 的双轨迭代：

1. **体验轨**：顶栏/多面板/液态玻璃视觉一致性 → 已在 [#7017](https://github.com/HKUDS/nanobot/pull/7017)、[#7024](https://github.com/HKUDS/nanobot/pull/7024) 收口
2. **可靠轨**：配置/认证/错误透出 → [#7002](https://github.com/HKUDS/nanobot/pull/7002)、[#7003](https://github.com/HKUDS/nanobot/pull/7003)、[#7006](https://github.com/HKUDS/nanobot/pull/7006)
3. **效能轨**：CI TIA + 测试合并 → [#6999](https://github.com/HKUDS/nanobot/pull/6999)、[#7039](https://github.com/HKUDS/nanobot/pull/7039)

**发版预测**：下一版本大概率是 **WebUI 大版本 + 多供应商路由修复** 的组合，且 CI/测试瘦身将显著缩短发版验证周期。

---

## 7. 用户反馈摘要

> 本日 Issue 评论量偏低（合计仅 3 条），因此以下内容以报告正文与 PR 描述中的用户场景还原为主，可信度中等。

### 真实痛点

1. **新用户上手即撞墙（PR 侧证据充分）**
   - [#7003](https://github.com/HKUDS/nanobot/pull/7003) 明确指出 401/403 被报为 `not_configured`、ModelIdPicker 丢弃 `payload.message`，用户看到的是 `"Config..."` 而非真实原因。
   - [#7006](https://github.com/HKUDS/nanobot/pull/7006) 列出四条"静默/不透明"失败路径：`setupBeforeSending` 藏在 `sr-only`、禁用按钮无 tooltip/点击反馈、仅 300ms 微提示。
   - **痛点本质**：失败信息不可见 → 用户无法自助排查 → 转而开 Issue。

2. **多模型 / 多供应商工作流断裂**（[#7019](https://github.com/HKUDS/nanobot/issues/7019)）
   - 用户在 `fallback_models` 或 `/model` 切换场景中真实踩坑，说明**"一个会话跨多个 reasoning 供应商"已成常见用法**，而适配层未跟上。

3. **长任务与批量引用场景受限**（[#7031](https://github.com/HKUDS/nanobot/pull/7031)）
   - "周报需要引用 9 个以上会话"——典型真实业务流。此前第 9 个引用即阻断发送、选择器与拖拽均拒绝、后端只保留前 8 个，属**三端同时设限**。

4. **Slack 协作场景下的上下文冗余**（[#7037](https://github.com/HKUDS/nanobot/issues/7037)）
   - 报告者精确指出"bot 亲历 thread 诞生"这一边界条件，说明是**真实 Slack 部署者**在日常使用中发现。

5. **自托管运维动作缺失**（[#7042](https://github.com/HKUDS/nanobot/pull/7042)）
   - "设置能重启网关、能退出登录，但停止后台实例还得开终端"——明确指向**非技术用户被排除在实例生命周期管理之外**。

### 满意/不满意信号

- **不满意（明确）**：失败路径的"静默"是最大公约数投诉点；跨供应商切换导致直接失败（[#7019](https://github.com/HKUDS/nanobot/issues/7019)）；模型自循环无自我察觉（[#7033](https://github.com/HKUDS/nanobot/issues/7033)）。
- **部分满意（隐含）**：多数 PR 采用 `## Why / ## What changed / ## Verification` 三段式并附前后对比截图（[#7022](https://github.com/HKUDS/nanobot/pull/7022) 给出 1280×720 @2x 对比），说明维护者对**可验证的体验改进**有明确偏好；用户对通知预览、TUI 编辑等能力的需求被即时接纳，响应意愿良好。
- **响应质量待改进**：4 条 Issue 全部 👍=0，评论 ≤1；[#7033](https://github.com/HKUDS/nanobot/issues/7033) 与 [#7030](https://github.com/HKUDS/nanobot/issues/7030) 各仅 1 条评论，#7037 完全无回应。**外部贡献者未获得实质性对话闭环**，长期会削弱社区参与意愿。

---

## 8. 待处理积压

### 8.1 无响应 Issue（需维护者立即关注）

| Issue | 状态 | 风险 |
|---|---|---|
| [#7037 Slack thread 上下文重复注入](https://github.com/HKUDS/nanobot/issues/7037) | 0 评论、0 👍，2026-12-07 创建 | 报告已给出精确文件行号与分支逻辑，**修复成本极低、不应搁置**；同时与今日"高 PR 低 Issue"节奏形成反差 |
| [#7019 Groq reasoning_content 报错](https://github.com/HKUDS/nanobot/issues/7019) | 1 评论、0 👍 | **高严重度 + 高频场景**，若不在下一版本修复，将持续产生重复 Issue |
| [#7033 模型自我循环](https://github.com/HKUDS/nanobot/issues/7033) | **已关闭但无公开说明** | 关闭 ≠ 修复。若为"设计如此"应加注释/文档；若为已知缺陷应转 issue tracker；否则用户问题将沉默重现 |
| [#7030 顶栏 tooltip 滞留](https://github.com/HKUDS/nanobot/issues/7030) | 1 评论、0 👍 | 低severity，但**与今日顶栏改动簇直接相关**，建议合并至 [#7017](https://github.com/HKUDS/nanobot/pull/7017)/[#7024](https://github.com/HKUDS/nanobot/pull/7024) 同批处理 |

### 8.2 待合并 PR（仅 3 条，积压风险低）

| PR | 创建 | 停留时长 | 备注 |
|---|---|---|---|
| [#7042 feat(webui): stop the current gateway from settings](https://github.com/HKUDS/nanobot/pull/7042) | 2026-12-07 | 当日 | 新功能，建议尽快评审以便纳入下一版本 |
| [#7043 fix(webui): restore backdrop blur in the subagent drawer](https://github.com/HKUDS/nanobot/pull/7043) | 2026-12-07 | 当日 | 修复类，优先级可高于新功能 |
| [#6843 test(session): verify SQLite readers while a writer is blocked](https://github.com/HKUDS/nanobot/pull/6843) | 2026-11-30 | **7 天** | **唯一长停留 PR**，源自 Windows 3.14 CI 超时；涉及 SQLite 并发读写阻塞，**属稳定性关键路径**，建议优先收敛 |

### 8.3 结构性积压风险

- **单一贡献者集中度**：今日展示的 20 条 PR 中 18 条来自 [@chengyongru](https://github.com/chengyongru)，仅 [@Re-bin](https://github.com/Re-bin) 贡献 2 条。**巴士系数风险显著**——若该维护者休假，38 PR/日的节奏将完全停摆。建议在 README/CONTRIBUTING 中显式标注模块 Owner 与 Reviewer。
- **Issue 分诊缺口**：38 条 PR 对 4 条 Issue，比例失衡，部分真实缺陷（[#7019](https://github.com/HKUDS/nanobot/issues/7019)、[#7033](https://github.com/HKUDS/nanobot/issues/7033)）可能在精力全投 PR 的节奏中被降级处理。
- **发版节奏**：功能累积已达一定规模而**无版本发布**，建议在下一次 CI/TIA 收益兑现后安排发布，以缩短用户等待与回归累积。

---

## 📌 今日健康度总评

| 维度 | 评分 | 依据 |
|---|---|---|
| 开发活跃度 | ★★★★★ | 38 PR / 日，含大量高难度 CI 与测试工程 |
| 功能推进 | ★★★★☆ | WebUI 体验轨 + 可靠性轨双线收敛，落地清晰 |
| 稳定性 | ★★★★☆ | PR 侧修复扎实，但 2 个高severity Issue 未闭环 |
| 社区参与 | ★★☆☆☆ | Issue 点赞全 0、外部贡献占比极低、#7037 零回应 |
| 发版节奏 | ★★★☆☆ | 累积充足但无版本发布，需择机释放 |

**核心建议（面向维护者）**
1. 优先合并 [#7043](https://github.com/HKUDS/nanobot/pull/7043) 与 [#7042](https://github.com/HKUDS/nanobot/pull/7042)，并将 [#7030](https://github.com/HKUDS/nanobot/issues/7030) 并入顶栏修复批次。
2. 为 [#7019](https://github.com/HKUDS/nanobot/issues/7019) 与 [#7033](https://github.com/HKUDS/nanobot/issues/7033) 建立明确责任人并给出预计版本，避免多供应商场景持续产生重复 Issue。
3. 收敛长停留 PR [#6843](https://github.com/HKUDS/nanobot/pull/6843)，其 SQLite 并发读写验证直接关系数据层稳定性。
4. 借 [#6999](https://github.com/HKUDS/nanobot/pull/6999) 的 TIA 收益，安排一次正式版本发布，释放已累积的 WebUI 改进。

*本日报基于 GitHub 公开数据自动汇总；Issue 点赞数、评论明细等指标样本量较小，社区热度结论存在一定局限。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报

**统计日期：2026-12-07**  
**数据范围：过去 24 小时 GitHub Issues、PR 与 Releases 更新**

---

## 1. 今日速览

过去 24 小时共更新 **4 个 Issues、3 个 PR**，其中 **1 个 PR 仍待合并，2 个 PR 已关闭**，暂无新版本发布。  
今日议题主要集中在两个方向：一是**安全边界可能失效**，涉及 MCP、工作区隔离、文件编辑和命令拦截；二是**维护状态与社区治理**，包括活跃 Fork 提议及长期未响应的功能 PR。  
当前 Issue 更新全部来自已有讨论的延续，且多个条目带有 `stale` 标记；今日没有新增崩溃或回归报告。  
整体活跃度评估为：**中等偏低**。项目仍有持续讨论和代码提交，但安全类高优先级问题尚未形成明确修复 PR，维护响应和积压治理值得关注。

---

## 2. 版本发布

过去 24 小时**无新版本发布**。

因此今日没有可报告的：

- 功能更新
- 破坏性变更
- 配置迁移要求
- 升级注意事项

社区中已有用户明确提到正在使用 **PicoClaw v0.3.1** 作为旧 Android 手机语音助手运行时，但该信息不代表今日发布了新版本。  
参考：[Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

---

## 3. 项目进展

### PR #1543：集中合并多项修复，但最终关闭

该 PR 尝试合并以下既有 PR：

- #1520：Launcher Dockerfile
- #1519：配置文档
- #1518：Cron 服务
- #1515：Cron 命令
- #1517：Steering spec

该 PR 于 2026-03-14 创建，今日更新后处于 **CLOSED** 状态。由于条目没有说明具体关闭原因，无法确认这些改动是否已通过其他方式进入主分支，也无法仅凭状态认定对应功能已经上线。

**推进价值：**

- 覆盖 Launcher、配置文档和 Cron 等多个子系统，潜在影响面较广。
- 若相关修复已通过其他 PR 合入，则可视为功能与文档层面的间接推进。
- 由于合并入口 PR 已关闭，建议维护者明确标注各子 PR 的处置结果，避免贡献者误判。

链接：[PR #1543](https://github.com/sipeed/picoclaw/pull/1543)

### PR #2810：大规模上游同步与定制前移，最终关闭

该 PR 原计划：

- 同步上游 `main` 约 **1095 个提交**
- 将维护方的 **6 个定制提交**前移到重构后的代码结构
- 适配拆分后的 `agent_*.go`
- 适配 `pkg/tools/{fs,integration}/` 工具目录
- 适配 Channel 配置等结构调整

今日该 PR 已关闭。其内容规模较大，但关闭不代表变更已进入主线；结合其他数据看，项目当前更像是处于**代码维护、问题沉淀但同步转化不足**的状态。

链接：[PR #2810](https://github.com/sipeed/picoclaw/pull/2810)

### 今日项目推进结论

今日没有明确标记为“已合并”的 PR，也没有新版本交付。可确认的推进主要是：

- 一个跨多个子系统的集中合并 PR 被关闭；
- 一个涉及约 1095 个提交的上游同步 PR 被关闭；
- 1 个新增 Provider 集成 PR 仍待处理；
- 安全问题已形成较完整描述，但尚无对应修复 PR。

因此，今日项目在**可交付进展层面偏弱**，更多变化发生在存量问题和维护讨论上。

---

## 4. 社区热点

### 热点一：活跃 Fork 与后续维护归属

- **Issue：#3417**
- **状态：OPEN**
- **评论数：7**
- **创建时间：2026-10-06**
- **今日更新：2026-12-06**
- **链接：** [Issue #3417](https://github.com/sipeed/picoclaw/issues/3417)

这是今日社区中评论最多的条目。发起人认为上游仓库可能已缺乏积极维护，而社区仍有明显需求，因此建立并继续维护 Fork：

- Fork：[afjcjsbx/picoclaw](https://github.com/afjcjsbx/picoclaw)

**背后诉求：**

1. 用户希望项目能够持续响应 Issue 和 PR。
2. 安全修复、MCP 支持等功能请求需要明确的维护窗口。
3. 社区担心上游停止维护后形成功能停滞。
4. Fork 可能成为问题分流、持续发布和贡献者迁移的集中点。

**判断：**  
这是今日最强的治理信号。它反映的不是单一功能需求，而是社区对**项目维护连续性和响应机制**的担忧。Fork 的存在能够降低项目失维护的总体风险，但也会带来贡献者分流、版本分叉和关键修复回流上游的协调成本。

---

### 热点二：MCP 延迟工具需要支持按精确名称调用

- **Issue：#3481**
- **状态：OPEN / stale**
- **评论数：2**
- **创建时间：2026-11-29**
- **今日更新：2026-12-06**
- **链接：** [Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

用户将 PicoClaw v0.3.1 用于**旧 Android 手机上的语音助手**，并通过延迟加载 MCP 工具避免电视控制工具的 schema 干扰无关请求。实际运行时，模型已生成正确工具名，但运行时没有按预期调用该延迟工具。

**背后诉求：**

- 支持对 deferred MCP tools 进行**精确名称调用**。
- 在降低上下文 token 消耗的同时，保留特定设备控制能力。
- 提升语音助手场景下工具选择的确定性。

**维护价值：**  
这是具体、可验证且边界清晰的功能需求，若能够在 MCP 调度层修正，预计比大规模架构改动更容易进入下一版本。

---

### 热点三：安全护栏在不同执行路径间不一致

相关 Issues：

- [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)
- [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479)

两个 Issue 均由同一报告者提交，且均带 `stale` 标记。核心共同点是：**文档描述的安全边界比实际执行路径覆盖范围更严格**，某些限制可被绕开或只作用于部分调用路径。

这类问题直接影响本地文件、命令执行及 MCP 权限模型的安全可信度，其重要性高于一般体验类功能请求。

---

### 热点四：新增 OpenAI 兼容 Provider

- **PR：#3471**
- **状态：OPEN / stale**
- **创建时间：2026-11-14**
- **今日更新：2026-12-06**
- **链接：** [PR #3471](https://github.com/sipeed/picoclaw/pull/3471)

该 PR 增加 `llmtr` 作为具名的 OpenAI-compatible provider，使 `model_list` 可以使用 LLMTR，而无需覆盖其他 provider 的配置：

- 默认 API Base：`https://llmtr.com/v1`
- 不预置目录模型，用户需在 `model_list` 中显式固定模型
- 目标是避免不同供应商配置互相覆盖

**社区信号：**  
Provider 配置需要更强的多供应商并存能力，这是 AI Agent 项目常见的扩展需求。该 PR 已存在近一个月仍处于 `stale` 状态，说明测试、归属确认或维护者审核可能是当前主要阻塞点。

---

## 5. Bug 与稳定性

### 严重程度：高

#### 1. 工作区与路径限制存在多类绕过条件

- **Issue：#3479**
- **状态：OPEN / stale**
- **评论数：1**
- **链接：** [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479)

在 `restrict_to_workspace: true` 默认配置下，文档声称 Agent 只能访问工作区文件，但报告指出以下情况可能绕过路径检查：

- allow-path 的相邻兄弟路径
- 通过符号链接指向的目录
- Shell 执行前后的路径替换
- `.git` 指针形式
- 文件工具与 exec 路径判断不一致

**影响：**

- 可能读取或修改工作区外文件。
- 可能绕过“只能访问工作区”的安全承诺。
- 若项目运行在共享设备或不可信环境中，风险进一步放大。

**是否有 fix PR：**  
今日提供的 PR 列表中，**未见针对 #3479 的明确修复 PR**。

**处理优先级建议：最高。**  
建议先统一文件工具、exec 和 MCP 的路径解析与 canonicalization，再补充针对符号链接、竞态替换、兄弟路径和 `.git` 指针的回归测试。

---

#### 2. 安全护栏在不同工具或语法路径上覆盖不一致

- **Issue：#3480**
- **状态：OPEN / stale**
- **评论数：1**
- **链接：** [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)

报告指出三类不一致：

1. 工作区限制未覆盖 MCP tools；
2. subprocess isolation 未覆盖 `edit_file` / `append_file`；
3. exec deny patterns 在命令词被引号包裹后失效。

**影响：**

- MCP 可能绕过工作区限制。
- 文件编辑接口可能绕过 subprocess 隔离。
- 命令拒绝规则可能因简单引用形式而被规避。
- 用户无法可靠地依据配置判断操作是否受到限制。

**是否有 fix PR：**  
今日 PR 列表中，**未见针对 #3480 的明确修复 PR**。

**处理优先级建议：最高。**  
这类问题本质上是安全策略没有形成统一的执行入口。建议将策略校验下沉到共享工具执行层，而非分别维护在 exec、文件工具和 MCP 适配器中。

---

### 严重程度：中

#### 3. Deferred MCP tool 的精确名称调用失败

- **Issue：#3481**
- **状态：OPEN / stale**
- **评论数：2**
- **链接：** [Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

模型生成的 MCP 工具名称正确，但延迟工具没有按预期执行。该问题会影响依赖延迟 schema 的设备控制流程，尤其是电视、IoT 和语音助手场景。

**是否有 fix PR：**  
截至今日提供的数据，**未发现明确关联的 fix PR**。

**处理优先级建议：中高。**  
它不一定是安全漏洞，但会直接破坏工具调用链的功能正确性，且已有明确复现场景。

---

### 严重程度：低

今日没有新的崩溃、性能回退、依赖升级回归或数据损坏报告。已有 Bug 主要是**权限边界和工具调度正确性**问题，而非服务可用性故障。

---

## 6. 功能请求与路线图信号

### 高概率进入下一版本：MCP 精确名称调用

**需求来源：** [Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)  
**可能实现方向：** 调整 deferred MCP 工具的注册与调度机制，允许模型通过完整且精确的工具名触发指定工具。

**判断依据：**

- 用户已经提供真实使用场景；
- 需求边界明确；
- 属于 MCP 能力补全，不要求大规模架构重构；
- 与 PicoClaw 的设备控制、Agent 工具调用定位一致。

如果维护资源有限，该项应与 MCP 路径限制修复一起进入下一版本，以形成一个完整的 MCP 安全与可用性更新。

### 中等概率：LLMTR Provider 接入

**候选 PR：** [PR #3471](https://github.com/sipeed/picoclaw/pull/3471)

**可能价值：**

- 扩充 OpenAI-compatible provider 目录；
- 支持多供应商配置并存；
- 为用户提供更灵活的模型后端选择。

**阻塞信号：**

- PR 已存在近一个月并被标记为 `stale`；
- 尚无测试结果、维护者结论或合并记录；
- Provider 接入还涉及目录数据、配置解析和凭据管理，不应仅凭代码存在就推定即将发布。

### 高优先级但尚无路线图：安全护栏统一

**需求来源：**

- [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479)
- [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)

这两项可能成为下一版本的核心维护内容，原因包括：

1. 涉及用户本地文件与命令执行权限；
2. 文档承诺与实际行为不一致；
3. 问题横跨多个工具层，修复后能显著提升稳定性；
4. 目前没有可见的 fix PR，安全修复尚处早期阶段。

### 路线图判断

从当前数据看，下一版本最合理的主题应是：

> **MCP 安全边界统一 + Deferred MCP 精确调用 + Provider 配置补全**

不过，#3479 和 #3480 尚无修复 PR，#3481 也无明确实现任务，因此只能判断为**高价值候选**，不能视为已确认排期。

---

## 7. 用户反馈摘要

### 真实使用场景

- **旧 Android 手机语音助手：** 用户将 PicoClaw v0.3.1 作为语音助手运行时，并通过 MCP 控制电视。
- **IoT / 电视控制：** 用户希望延迟加载设备工具 schema，避免无关请求携带过多工具描述，同时确保点名调用时能够准确执行。
- **本地文件与 Shell 操作：** 用户高度依赖工作区限制、subprocess isolation 和 exec deny patterns，并期待这些配置对所有工具路径一致生效。

### 主要痛点

1. **安全承诺与实际行为不一致。**  
   用户不仅发现了单个绕过点，更担心不同工具入口采用不同的校验逻辑。这会降低本地运行 Agent 的可信度。

2. **延迟工具调度不稳定。**  
   工具名已正确生成却未被调用，说明问题可能位于模型输出到工具注册表之间的解析、延迟加载或名称匹配环节。

3. **维护响应不足。**  
   多个 Issues 和 PR 被标记为 `stale`，Fork 提议的出现进一步强化了社区对维护状态的担忧。

4. **功能扩展缺少落地节奏。**  
   LLMTR Provider PR 已提交较长时间，但没有明确审核结论；其他功能需求也缺少对应实现 PR 或版本排期。

### 满意度信号

从现有摘要中，没有明显的“已解决”“升级后改善”或版本满意度反馈。现有讨论主要反映的是**未解决问题**，而不是对既有能力的正面评价。因此不宜据此判断整体用户满意度正在上升或下降。

---

## 8. 待处理积压

### 1. Fork 与上游维护关系需要明确

- **Issue：#3417**
- **状态：OPEN**
- **评论数：7**
- **停留时间：约 2 个月
- **链接：** [Issue #3417](https://github.com/sipeed/picoclaw/issues/3417)

这是今日评论最多、且最值得维护者明确回应的条目。建议上游说明：

- 当前维护状态与响应频率；
- 安全问题是否优先处理；
- Fork 修复如何回流；
- 是否建立 issue triage 或 release cadence。

---

### 2. 安全 Issue 已长期挂起且无修复 PR

- [Issue #3479](https://github.com/sipeed/picoclaw/issues/3479)
- [Issue #3480](https://github.com/sipeed/picoclaw/issues/3480)
- [Issue #3481](https://github.com/sipeed/picoclaw/issues/3481)

三项均创建于 2026-11-29，并于今日更新时带有 `stale` 标记。安全问题的优先级不应仅由评论热度决定；即使讨论不多，它们仍可能影响部署安全。

**建议：**

- 至少确认问题是否可复现；
- 为 #3479、#3480 建立对应修复 PR 或里程碑；
- 优先设计统一策略校验层和回归测试；
- 在修复前更新文档，避免用户误以为所有路径均受限制。

---

### 3. LLMTR Provider PR 长期无结论

- **PR：#3471**
- **状态：OPEN / stale**
- **创建时间：2026-11-14
- **链接：** [PR #3471](https://github.com/sipeed/picoclaw/pull/3471)

该 PR 技术目标清晰，建议维护者给出明确的测试反馈、合并计划或关闭理由，避免同类 Provider 贡献继续等待。

---

### 4. 大规模上游同步 PR 的处置结果不透明

- **PR：#2810**
- **状态：CLOSED**
- **链接：** [PR #2810](https://github.com/sipeed/picoclaw/pull/2810)

该 PR 涉及约 1095 个提交和定制功能前移。如此规模的同步关闭通常需要说明：

- 哪些定制最终已进入主线；
- 哪些内容被放弃；
- 是否已有替代 PR；
- 后续是否继续维护定制分支。

否则，贡献者难以判断其工作是否被吸收。

---

### 5. 集中合并 PR 缺少逐项结论

- **PR：#1543**
- **状态：CLOSED**
- **链接：** [PR #1543](https://github.com/sipeed/picoclaw/pull/1543)

建议维护者补充 #1520、#1519、#1518、#1515、#1517 各自的合并、替代或关闭状态，避免批量关闭掩盖已经解决但未同步的事项。

---

## 今日结论

PicoClaw 今日的社区关注点已明显从一般功能扩展转向**维护连续性与安全边界**。项目仍有代码和讨论活动，但过去 24 小时没有新版本、没有明确合并结果，安全类 Issue 也未出现对应修复 PR。

项目健康度可概括为：

- **社区活跃度：中等**
- **安全风险信号：偏高**
- **版本交付：本周期无**
- **维护响应：偏慢，多项 stale**
- **治理信号：需明确**
- **近期最可能落地的功能：MCP 精确调用与 LLMTR Provider**
- **最应优先处理的事项：#3479、#3480 的统一安全护栏修复**

**总体评估：中等偏低。** 项目没有出现崩溃或大规模失控迹象，但维护积压、策略覆盖不一致和 Fork 分流正在成为影响社区信心的主要因素。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报

**统计日期：2026-12-07**  
**数据范围：过去 24 小时**  
**项目地址：[github.com/nearai/ironclaw](https://github.com/nearai/ironclaw)**

## 今日速览

- 过去 24 小时共更新 **1 条 Issue**，无新增 Pull Request，也无版本发布。
- 唯一动态为新增功能请求 **#8176**：建议将 **OpenAny** 纳入内置的 OpenAI-compatible LLM Provider 目录。
- 社区讨论热度较低：该 Issue 暂无评论、点赞或反应，尚未形成广泛讨论。
- 今日没有可验证的代码合并、缺陷修复或发布活动；项目状态可评估为**低活跃度推进中**，暂未出现明确的版本交付。

## 项目进展

过去 24 小时没有新增或更新 Pull Request，因此没有已合并、关闭的重要 PR，也没有可确认的功能落地或修复交付。

当前主要推进信号来自新增 Provider 集成提案：

- **Issue [#8176](https://github.com/nearai/ironclaw/issues/8176)：新增 OpenAny 作为内置 OpenAI-compatible LLM Provider**
  - 提议在 [`crates/domains/ironclaw_llm/assets/providers.json`](https://github.com/nearai/ironclaw/blob/main/crates/domains/ironclaw_llm/assets/providers.json) 中，将 OpenAny 与 io.net、Together、MiniMax 并列加入内置 Provider 目录。
  - OpenAny 被定位为面向 AI Agent 的 **B2A Gateway**，可通过统一密钥连接模型、数据 API 与工具。
  - 当前仍处于需求提出阶段，尚无对应实现 PR，因而**不能计入已交付功能**。

## 社区热点

### 1. [Issue #8176：feat: add OpenAny as a built-in OpenAI-compatible LLM provider](https://github.com/nearai/ironclaw/issues/8176)

- **状态**：Open
- **作者**：[@siopenany](https://github.com/siopenany)
- **创建/更新时间**：2026-12-06
- **评论数**：0
- **点赞数**：0

**热点分析：**

这是过去 24 小时唯一更新的 Issue，也是今日唯一社区动态。由于没有评论、点赞或其他 reaction，其“热度”主要体现为**议题新增**，尚未形成实质性社区讨论。

该提案反映的核心诉求是：

1. 降低 OpenAny 用户接入 IronClaw 的配置成本；
2. 将更多 OpenAI-compatible 服务纳入统一 Provider 管理；
3. 通过统一入口访问模型、数据 API 和 Agent 工具；
4. 推动 IronClaw 从单一模型客户端向更通用的 Agent Gateway 集成平台扩展。

目前没有对应 PR，也没有维护者公开表态，因此纳入下一版本的概率只能评估为**中等偏高**：该改动与现有 Provider 目录机制一致，技术范围较明确，但仍需确认 Provider 行为兼容性、配置规范、凭据管理方式及维护承诺。

## Bug 与稳定性

过去 24 小时没有新增 Bug、崩溃、回归或稳定性相关 Issue，也没有与此类问题对应的修复 PR。

| 严重程度 | 问题 | 状态 | 修复 PR |
|---|---|---|---|
| 无 | 今日未报告 Bug、崩溃或回归问题 | — | 无 |

因此，今日没有证据表明项目出现新的稳定性风险；同样，由于缺乏修复与测试活动，也没有可用于评估稳定性改善的变更。

## 功能请求与路线图信号

### OpenAny 内置 Provider 集成

- **请求链接**：[Issue #8176](https://github.com/nearai/ironclaw/issues/8176)
- **目标目录**：[providers.json](https://github.com/nearai/ironclaw/blob/main/crates/domains/ironclaw_llm/assets/providers.json)
- **需求性质**：Provider 生态扩展 / OpenAI-compatible 接口接入
- **当前进展**：仅有功能提案，无实现 PR、无评论、无正式排期
- **下一版本可能性**：**中等偏高**

支持其进入下一版本的信号：

- 请求与现有 Provider 目录的扩展方式一致；
- OpenAI-compatible Provider 可降低统一接入与切换成本；
- OpenAny 除模型服务外，还强调数据 API 和工具网关能力，与 Agent 场景匹配；
- 改动可能主要集中在 Provider 元数据和默认配置，影响面相对可控。

需要维护者进一步确认：

- OpenAny 的 API 基址、模型发现方式与兼容协议细节；
- 鉴权字段及密钥是否能够复用现有 Provider 配置；
- 是否支持流式响应、工具调用、结构化输出等 Agent 核心能力；
- Provider 目录更新是否需要附带测试、文档和示例配置；
- 是否具备长期维护与版本跟踪机制。

## 用户反馈摘要

今日唯一 Issue 没有评论、点赞或 reaction，无法从社区反馈中提炼已验证的真实用户痛点、满意程度或不满意点。

从提案内容可以确认的**潜在使用诉求**包括：

- 希望减少手动填写第三方服务地址、模型名称或协议参数的负担；
- 希望以统一 OpenAI-compatible 接口接入多个模型及数据、工具服务；
- 希望通过内置 Provider 目录提升 Agent 工作流的即开即用体验；
- 可能存在多供应商路由、密钥集中管理与能力统一抽象的长期需求。

以上属于提案方描述的目标，并非已有用户评论验证的普遍反馈。建议维护者在 [Issue #8176](https://github.com/nearai/ironclaw/issues/8176) 中补充实际接入场景、兼容性验证和测试结果。

## 待处理积压

仅依据所提供的过去 24 小时数据，无法识别长期未响应的重要 Issue 或 PR，也无法判断完整 Issue/PR 积压规模。

当前可直接跟进的未处理事项为：

- **[Issue #8176](https://github.com/nearai/ironclaw/issues/8176)**：尚无评论、无对应实现 PR，需维护者判断是否接受、拆分或排期。
- 建议明确是否创建实现 PR，并在 PR 中覆盖 Provider 配置解析、API 兼容性、错误处理和相关测试。
- 建议补充 OpenAny 的官方文档链接、接入示例及模型、数据 API、工具调用能力的兼容性说明。

## 今日结论

IronClaw 今日整体处于**低变更、低讨论、无发布**状态。唯一明确的路线图信号是 OpenAny Provider 集成提案 [#8176](https://github.com/nearai/ironclaw/issues/8176)，其方向与 IronClaw 的多 Provider、Agent Gateway 定位一致。由于目前没有实现 PR、测试结果或维护者确认，今日尚不能将该需求视为已进入下一版本。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报

**统计日期：2026-12-07**  
**数据范围：过去 24 小时 GitHub Issues、PR 与 Releases 更新**

## 1. 今日速览

- 过去 24 小时共更新 **1 条 Issue、4 条 PR**，其中 **1 条 PR 仍待合并，3 条已关闭**，整体开发活动较集中。
- 今日修复重点集中在**桌面端回合状态判定、会话压缩恢复，以及 DSH 无进展编辑控制**，主要指向会话稳定性和任务执行可靠性。
- Issue #3306 暴露了一个高影响桌面端 Bug：插件注入上下文可能导致回合归属失败，使会话在首条消息完成后持续停留在 `reconciling`。
- 当前有对应的修复 PR #3307 尚待合并，说明问题已有明确修复方向，但尚未形成已发布版本，用户仍可能受到影响。
- 今日无新版本发布；按当前公开数据，项目健康度可评估为**开发活跃、缺陷修复推进较快，但关键桌面端问题仍需尽快落地并验证**。

---

## 3. 项目进展

### PR #3307：修复包含插件注入上下文的桌面回合状态结算

- **状态：** OPEN / 待合并
- **作者：** @dcn-autotest-team
- **链接：** [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307)

该 PR 针对插件注入上下文以 `user/message` 行写入会话日志、且不包含 `rpcId` 的情况，调整回合归属与结束状态识别逻辑。

核心问题是：现有 `inspectRemoteTurn()` 无法正确识别这类上下文投影，流程进入 `claim()` 的其他分支后，可能将真实由 `reason: { kind: 'completed' }` 结束的回合误判为 `sharedTurn + foreignInput`，最终得到 `status: 'unknown'`。这与 Issue #3306 中任务卡在 `reconciling` 的现象直接相关。

**进展评价：**

- 为 Issue #3306 提供了直接对应的修复实现；
- 有望恢复桌面端连续发送消息和回合正常结算能力；
- 当前仍待合并，且今日无发布记录，因此实际用户侧修复尚未确认上线。

### PR #3308：停止 DSH 中无进展的重复编辑

- **状态：** CLOSED
- **作者：** @btc69m979y-dotcom
- **链接：** [PR #3308](https://github.com/netease-youdao/LobsterAI/pull/3308)

该 PR 处理 DSH 编辑流程中的两类低效情况：

1. 目标文本变化后，字面量编辑仍然反复重试；
2. 每次调用都显示成功，但实际持续撤销前一次修改，任务始终无法完成。

修复方向是在匹配失败时建议重新读取目标，并对“成功但无实际进展”的编辑进行暂停，以减少无效模型调用和任务空转。

**进展评价：**

- 改善了自动化编辑任务的收敛性和资源利用效率；
- 降低模型重复调用、无意义重试及长期无法完成任务的概率；
- PR 已关闭；现有摘要未说明是合并后关闭还是未采纳关闭，但该方向反映项目正在强化 DSH 的稳定性控制。

### PR #3310：从已保存分块恢复被中断的压缩摘要

- **状态：** CLOSED
- **作者：** @liuzhq1986
- **链接:** [PR #3310](https://github.com/netease-youdao/LobsterAI/pull/3310)

该 PR 面向 compaction 流程的容错恢复：当摘要生成被中断时，尝试利用已保存的 chunks 继续恢复摘要，避免因单次中断导致会话压缩状态丢失或需要从头处理。

**进展评价：**

- 提升长会话摘要生成的抗中断能力；
- 减少压缩阶段失败后的人工介入和重复处理成本；
- PR 已关闭，公开摘要没有提供具体恢复细节或合入状态。

### PR #3309：版本分支更新

- **状态：** CLOSED
- **作者：** @liuzhq1986
- **链接：** [PR #3309](https://github.com/netease-youdao/LobsterAI/pull/3309)

该 PR 标题为 `Liuzhq/2026.12.4`，更像版本或发布分支相关更新。现有数据未提供具体变更摘要，也没有对应的新 Release。

**进展评价：**

- 可能与 2026.12.4 版本整理或分支同步有关；
- 由于没有公开 Release，不能据此确认已有正式版本向用户发布；
- 建议维护者补充 PR 描述或关联 Release，降低发布轨迹的可追踪性。

### 总体推进程度

今日 4 条 PR 覆盖了**回合状态结算、压缩恢复、DSH 编辑收敛**三个稳定性方向。相关 PR 均已关闭，仅 #3307 仍待处理，因此今日的主要成果更接近“完成候选修复与代码收敛”，而不是已面向用户交付。考虑到关键 Bug 尚有开放 PR，今日可判断项目在持续修复阶段，但发布闭环仍偏弱。

---

## 4. 社区热点

### Issue #3306：插件注入上下文导致桌面会话只能发送一次消息

- **评论数：** 1
- **状态：** OPEN
- **链接：** [Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306)

这是今日唯一 Issue，也是评论最多的公开讨论项。由于过去 24 小时仅有 1 条 Issue 更新，它构成了当日社区关注焦点。

**用户诉求：**

- 修复桌面端连续对话中，第二条及后续消息无法发送的问题；
- 避免任务长期停留在 `reconciling`；
- 确保插件注入上下文不会破坏正常回合的归属、结束判定与任务状态同步。

**热度判断：** 绝对评论量不高，但影响范围较大，且已有自动测试团队提交对应 PR，属于高优先级缺陷。

### PR #3307：对应回合结算修复

- **状态：** OPEN
- **链接:** [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307)

这是今日唯一待合并 PR，也是后续最值得关注的社区事项。

**关注价值：**

- 与 #3306 一一对应，可直接观察核心问题是否真正修复；
- 涉及插件上下文、`sharedTurn`、`foreignInput`、回合结束状态等关键链路；
- 合并前需要重点验证普通回合、插件注入回合和多轮连续对话是否均能正常完成。

### PR #3308：无进展重复编辑控制

- **状态：** CLOSED
- **链接:** [PR #3308](https://github.com/netease-youdao/LobsterAI/pull/3308)

该 PR 的摘要信息相对完整，说明社区贡献正从单纯功能开发转向任务可靠性与执行成本控制。

---

## 5. Bug 与稳定性

### P0 / 高严重度：桌面端连续消息发送失败，任务卡在 `reconciling`

- **Issue：** [#3306](https://github.com/netease-youdao/LobsterAI/issues/3306)
- **修复 PR：** [#3307](https://github.com/netease-youdao/LobsterAI/pull/3307)，**待合并**
- **当前状态：** 未确认修复发布

**影响场景：**

- 桌面端连续对话；
- 使用会向会话注入上下文的插件；
- 首条任务执行完成后，发送第二条消息时提示“任务执行或模型设置尚未确认”；
- 日志出现 `Blocked by pending recovery`，运行状态保持 `reconciling`；
- 单个会话可能因此只能成功发送第一条消息。

**风险：**

- 直接破坏桌面端核心多轮对话体验；
- 会话被错误阻塞后，用户可能需要新建任务才能继续；
- 若插件使用范围较广，影响可能从单用户问题扩大为通用会话链路问题。

**处理建议：**

1. 优先评审并合并 #3307；
2. 增加“插件注入上下文 + completed reason + 无 rpcId”的回归测试；
3. 验证修复后 `runStatus` 能从 `reconciling` 正常进入终态；
4. 在发布说明中明确该修复的适用范围。

### P1 / 中高严重度：DSH 重复编辑无进展，持续消耗模型调用

- **PR：** [#3308](https://github.com/netease-youdao/LobsterAI/pull/3308)
- **当前状态：** PR 已关闭

当编辑目标发生变化时，字面量替换可能持续失败重试；另有一种“每次都成功、但不断撤销此前改动”的循环。两者都会让任务无法收敛，并造成额外模型调用成本。

**修复状态：** 已有明确修复 PR；但因 PR 已关闭，需要确认是已合入、未采纳，还是被替代。关闭状态下不能视为用户侧问题已经解决。

### P1 / 中严重度：摘要压缩被中断后缺少可靠恢复

- **PR：** [#3310](https://github.com/netease-youdao/LobsterAI/pull/3310)
- **当前状态：** PR 已关闭

中断后的压缩摘要可能无法从已有 chunks 恢复，影响长会话上下文维护。该问题通常不会立即造成完全不可用，但可能增加会话恢复时间、摘要质量波动和重复计算成本。

**修复状态：** 已有恢复方案 PR；需进一步确认其是否已经合入其他分支或被后续实现取代。

### P2 / 低严重度：发布分支与 Release 状态不透明

- **PR：** [#3309](https://github.com/netease-youdao/LobsterAI/pull/3309)
- **链接：** [PR #3309](https://github.com/netease-youdao/LobsterAI/pull/3309)

PR 标题暗示存在 `2026.12.4` 分支更新，但当日没有新 Release。对用户而言，无法确认当前稳定版是否包含 #3307、#3308、#3309 等修复。

**修复状态：** 属于发布流程可追踪性问题，建议通过关联 Release、标签或清晰的合并说明解决。

---

## 6. 功能请求与路线图信号

今日没有明确以“功能请求”形式新开的需求条目，但现有 Issue 和 PR 已释放出以下路线图信号：

### 1. 插件上下文与桌面回合协议需要正式化

Issue [#3306](https://github.com/netease-youdao/LobsterAI/issues/3306) 与 PR [#3307](https://github.com/netease-youdao/LobsterAI/pull/3307) 表明，插件注入上下文并非普通附加文本，而是会话协议中的特殊消息类型。项目后续可能需要：

- 明确插件上下文的 `source`、身份与结束语义；
- 区分系统投影、插件上下文和真实用户输入；
- 避免仅依赖 `rpcId` 判断回合归属；
- 为第三方插件建立兼容性测试矩阵。

这一方向很可能进入近期修复版本，因为已有直接对应的开放 PR。

### 2. DSH 需要更强的“无进展检测”与终止机制

PR [#3308](https://github.com/netease-youdao/LobsterAI/pull/3308) 体现了对以下场景的强化：

- 编辑目标变化后的重新读取；
- 对重复成功但没有净进展的修改进行暂停；
- 防止模型调用在无效循环中持续消耗资源。

如果该方案未被合入，也很可能被拆分、重写或纳入后续 DSH 稳定性版本。

### 3. 会话压缩应支持断点续跑与增量恢复

PR [#3310](https://github.com/netease-youdao/LobsterAI/pull/3310) 指向长会话可靠性方向：从已保存 chunks 恢复中断摘要，比单纯重新生成更具成本和体验优势。后续值得加入：

- 分块校验；
- 中断恢复测试；
- 摘要完成与回合状态的一致性保证；
- 恢复失败时的显式降级路径。

### 4. 发布透明度可能需要补强

PR [#3309](https://github.com/netease-youdao/LobsterAI/pull/3309) 与“无新 Release”的组合显示，版本整理和对外发布之间可能存在信息缺口。下一版本应明确列出回合结算、DSH 稳定性及 compaction 修复的合入状态。

---

## 7. 用户反馈摘要

今日 Issue 数量有限，且仅 #3306 有 1 条评论，因此反馈样本较少，暂不足以判断整体满意度。

### 真实使用场景

- 用户在桌面端进行连续多轮对话；
- 插件会在任务过程中注入召回或辅助上下文；
- 第一条消息可以正常执行，但第二条消息发送时被阻塞；
- 用户遇到的不是一次性请求失败，而是**会话状态无法恢复**，实际使用中可能被迫新建任务。

### 核心痛点

1. **多轮对话被中断。** 用户无法在同一会话中继续追问，明显影响工作连续性。
2. **错误提示与根因不完全匹配。** 界面提示模型设置或任务状态未确认，但日志表明真正问题是 pending recovery 和回合归属异常。
3. **恢复成本高。** “新建任务继续”意味着用户需要重新组织上下文，降低插件与桌面端组合场景的可用性。
4. **状态不可见。** 用户只看到发送失败，难以判断是模型配置、网关启动还是回合同步问题。

### 满意度判断

- 今日没有点赞或正面评价数据；
- 该 Issue 反映用户对当前桌面连续对话体验不满意；
- 因评论样本仅 1 条，不宜据此推断整体口碑。

---

## 8. 待处理积压

### PR #3307：关键修复仍待合并

- **链接：** [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307)
- **优先级：** 最高

这是当前最明确的待处理项，直接对应 #3306 的高影响故障。建议维护者尽快完成代码审查、合并和回归验证，并确认发布版本包含该修复。

### Issue #3306：关键 Bug 尚未关闭

- **链接：** [Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306)
- **优先级：** 最高

即便 #3307 合并，Issue 也应在完成版本发布和用户侧验证后再关闭。若需要临时规避，可考虑在 Issue 中补充已知影响插件和可行绕过方式。

### 已关闭 PR 的合入状态需要确认

- [PR #3308](https://github.com/netease-youdao/LobsterAI/pull/3308)
- [PR #3310](https://github.com/netease-youdao/LobsterAI/pull/3310)
- [PR #3309](https://github.com/netease-youdao/LobsterAI/pull/3309)

这些 PR 均显示关闭，但数据没有说明其是“已合并后关闭”还是“未采纳后关闭”。对于涉及稳定性修复的 PR，建议通过提交记录、关联分支或 Release 明确最终去向，避免修复成果无法追踪。

---

**今日结论：** LobsterAI 今日开发活动集中在桌面会话与自动化执行稳定性。代码侧已形成多项候选修复，但唯一待合并 PR #3307 正是当前高影响 Bug 的直接修复，且尚无新 Release。下一阶段的关键不是继续扩展议题，而是完成 #3307 的合入、回归测试和发布闭环，并确认其余三个已关闭 PR 的实际合入状态。

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw 项目动态日报

**日报日期：2026-12-07**  
**数据范围：过去 24 小时 GitHub Issues / Pull Requests 更新**  
**总体判断：活跃度高，但稳定性与发布治理承压**

---

## 1. 今日速览

过去 24 小时共更新 **18 条 Issues** 和 **32 条 PR**，其中 **17 条 Issue 仍开放、31 条 PR 待合并**，仅 **1 条 PR 关闭、1 条 Issue 关闭**，整体吞吐明显高于合并速度。

当前工作集中在 **Memory 后端稳定性、频道与远程访问可靠性、Console 历史记录恢复、Linux Browser 启动、模型流式解析** 等方向；其中多个关键修复已经提交 PR，但大多仍处于 Open 或 Under Review 状态。

项目今日没有发布新版本，主要 Bug 和功能增强尚未形成可交付版本。与此同时，**PR 工作流启动失败、历史存储膨胀、频道消息静默丢失、远程访问授权失败** 等问题显示，当前工程健康度为**中高活跃、偏低发布成熟度**。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此暂无对应的更新说明、破坏性变更或迁移指南。

不过，Issues 与 PR 中已有多个影响 `2.3.0.post1`、`2.3.1-beta.2` 的修复提案，说明 `2.3.1` 后续版本可能正在进行密集的稳定性收敛。建议维护者尽快对高风险修复进行归类，并评估是否发布 beta 或 RC 版本。

---

## 3. 项目进展

### 已合并或关闭的重要 PR

过去 24 小时仅显示 **1 条 PR 已合并/关闭**：

- **#9065 — `fix(remote-access): retry auth failures and sanitize no_proxy`**（已关闭）  
  链接：https://github.com/agentscope-ai/QwenPaw/pull/9065  
  该 PR 尝试处理远程访问中的认证失败重试、IPv6 `NO_PROXY` 规范化，以及连接失败时的 HTTP 状态日志。  
  **推进意义**：改善了远程节点重新绑定后的恢复能力，减少因临时 401/403/404 导致的永久退出；但 PR 当前并未显示为已合并，其后续替代工作由 **#9105** 继续推进。

### 已提交、待合并的重要进展

尽管当日实际合并量较低，但 PR 提交非常活跃：

- **#9105 — 恢复 HTTP / WebSocket 代理下的 Relay 连接**  
  https://github.com/agentscope-ai/QwenPaw/pull/9105  
  覆盖远程连接票据、WebSocket Relay 和 Console 连接失败恢复，是今日最直接的远程访问稳定性改进。

- **#9106 — 启动期等待 Memory 插件注册后再创建工作区**  
  https://github.com/agentscope-ai/QwenPaw/pull/9106  
  针对已配置的 OpenViking 后端在启动竞态中静默回退到 ReMeLight 的问题，直接对应 **#8867**。

- **#9078 — Linux 浏览器探测忽略非浏览器 URL Handler**  
  https://github.com/agentscope-ai/QwenPaw/pull/9078  
  避免将 KDE 的 `kfmclient` 等 URL 分发程序误判为 Chromium，直接对应 **#9076**。

- **#9052 — 恢复跨流式 delta 拆分的工具调用**  
  https://github.com/agentscope-ai/QwenPaw/pull/9052  
  修复 `<tool_call>` 标记跨多个模型流片段时无法解析的问题，对 Agent 工具调用稳定性有直接影响。

- **#9090 — 保护乐观历史游标并限制恢复重试次数**  
  https://github.com/agentscope-ai/QwenPaw/pull/9090  
  修复随机 UUID 触发 `400 Invalid history cursor`、前端无限重试及聊天面板间歇性空白，直接对应 **#9071**。

- **#9097 — 恢复浏览器标签页 favicon 运行指示器**  
  https://github.com/agentscope-ai/QwenPaw/pull/9097  
  恢复运行中蓝点、未读绿点状态，解决 **#9096** 所述回归。

- **#9022 — 飞书忽略 @全体并恢复配置热重载**  
  https://github.com/agentscope-ai/QwenPaw/pull/9022  
  一方面避免飞书群组广播误触发机器人，另一方面恢复频道配置热重载行为。

- **#8992 — 消除暴露工具名称冲突**  
  https://github.com/agentscope-ai/QwenPaw/pull/8992  
  防止多个 MCP 或 Driver 工具同名时后注册项覆盖前一项，避免调用到错误实现。

- **#8989 — 对 MCP 工具强制执行治理策略并保留自定义规则**  
  https://github.com/agentscope-ai/QwenPaw/pull/8989  
  修复 MCP / Driver 绕过 Policy、File Guard、Tool Guard 的安全问题，并避免有效 `custom_rules` 丢失。

- **#9050 — 备份时将归档成员时间限制到 ZIP 纪元**  
  https://github.com/agentscope-ai/QwenPaw/pull/9050  
  修复早于 1980 年的文件修改时间导致整个备份任务中止的问题。

- **#9012 — Hub 管理员可为成员账号添加私有备注**  
  https://github.com/agentscope-ai/QwenPaw/pull/9012  
  支持记录账号归属部门、负责人或用途，并限制备注仅由管理员读取和修改。

- **#8996 — 改善自托管 System One 决策模型配置说明**  
  https://github.com/agentscope-ai/QwenPaw/pull/8996  
  重命名内置 TypeSafe provider，并处理普通自定义 provider 中不可选择决策模型的问题。

### 进展评估

今日代码活动覆盖 **远程访问、Memory、模型协议、Console、多频道、安全治理、备份、Hub 管理** 等核心模块，功能广度较高。与此同时，32 条 PR 中仅 1 条关闭/合并，说明项目当前更像是进入“高密度修复与评审阶段”，而非已经完成交付的版本阶段。

---

## 4. 社区热点

> 今日 Issues/PR 列表中没有提供点赞数据，且 PR 评论数显示为 `undefined`；因此以下主要依据更新量、Issue 评论数、问题影响范围及 PR 关注度排序。

### 4.1 接入国产决策模型 zleap

- **Issue #9019**：https://github.com/agentscope-ai/QwenPaw/issues/9019  
- 4 条评论，今日 Issues 中评论最多。  
- 关联 PR：**#8996**  
  https://github.com/agentscope-ai/QwenPaw/pull/8996

用户希望将国产决策模型 zleap 接入 QwenPaw，反映出用户对**本地化模型、国产模型生态和决策模型统一接入**的需求。相关 PR 已从“发现与配置体验”角度推进，但 Issue 尚未关闭，说明完整接入方案可能仍在讨论。

### 4.2 Memory 后端启动竞态与静默回退

- **Issue #8867**：https://github.com/agentscope-ai/QwenPaw/issues/8867  
- 3 条评论。  
- 修复 PR：**#9106**  
  https://github.com/agentscope-ai/QwenPaw/pull/9106

用户配置 OpenViking，却可能在启动时静默退回 ReMeLight，并在整个进程生命周期内不自愈。该问题同时影响**配置可信度、Memory 成本和用户对系统实际运行状态的认知**。

### 4.3 2.3.1b2 历史记录膨胀约 30 倍

- **Issue #9061**：https://github.com/agentscope-ai/QwenPaw/issues/9061  
- 3 条评论。  
- 203 MB 的旧 `history.db` 在迁移为按聊天存储后膨胀至约 6.0 GB，单个聊天达到 5.7 GB。

这是当前最突出的数据规模与迁移风险之一，直接关系磁盘占用、备份成本、迁移耗时和实例稳定性。

### 4.4 频道上下线状态提醒

- **Issue #9107**：https://github.com/agentscope-ai/QwenPaw/issues/9107  
- 2 条评论。  
- 请求增加可开关的内置提醒：
  - 在线：“QwenPaw 已在线 ✅”
  - 下线：“QwenPaw 已下线 ❌”

该需求直接对应用户对**消息未响应究竟是“处理中”还是“服务未运行”**的困惑。现有 favicon 修复 PR **#9097** 只能部分改善 Web Console，不能完全覆盖各聊天频道。

### 4.5 agent2api 模型 usage 空值导致校验失败

- **Issue #9077**：https://github.com/agentscope-ai/QwenPaw/issues/9077  
- 2 条评论。

即使只发送“你好”，模型调用也会因 `input_tokens/output_tokens` 为 null 抛出 `ValidationError`。问题影响特定 provider 的基础可用性，且具有“所有轮次均失败”的系统性特征。

### 4.6 历史游标异常与前端无限重试

- **Issue #9071**：https://github.com/agentscope-ai/QwenPaw/issues/9071  
- 2 条评论。  
- 修复 PR：**#9090**  
  https://github.com/agentscope-ai/QwenPaw/pull/9090

用户报告聊天记录间歇性空白，根因是客户端生成的随机 UUID 被作为历史游标使用，触发 400 后前端持续重试。该问题直接破坏核心聊天体验。

### 4.7 远程访问连接恢复能力持续升温

- PR **#9065**：https://github.com/agentscope-ai/QwenPaw/pull/9065  
- PR **#9105**：https://github.com/agentscope-ai/QwenPaw/pull/9105  
- Issue **#9108**：https://github.com/agentscope-ai/QwenPaw/issues/9108

云端 `2.3.1b2` 添加到手机时出现 `unauthorized: invalid or missing access token`，而多个远程访问 PR 正集中处理代理、Relay 和认证恢复，表明**跨网络访问和设备授权是当前远程使用场景的核心痛点**。

---

## 5. Bug 与稳定性

### 严重级别：高

#### 1. 频道投递失败会取消整个 Agent Turn，已生成回答丢失

- **Issue #9098**：https://github.com/agentscope-ai/QwenPaw/issues/9098  
- 影响：`CHANNEL_NOT_CONNECTED`、`MEDIA_FILE_NOT_FOUND` 等投递错误会让整轮 Agent 执行被取消。  
- **已有 fix PR：未在所展示数据中明确对应。**

这属于核心数据与任务结果丢失问题，不应仅被视为普通发送错误。建议将频道投递错误与模型生成结果解耦，并保留失败回复供重试或回显。

#### 2. QQ 群消息在 `require_mention=true` 时被静默丢弃

- **Issue #9101**：https://github.com/agentscope-ai/QwenPaw/issues/9101  
- 原因包括未设置 `bot_mentioned`，且不支持 `GROUP_MESSAGE_CREATE`。  
- **已有 fix PR：未在所展示数据中明确对应。**

群聊是高频真实场景，当前表现是“机器人看似在线但完全不响应”，属于高影响可用性问题。

#### 3. `pull_request_target` 工作流全部无法启动

- **Issue #9095**：https://github.com/agentscope-ai/QwenPaw/issues/9095  
- 所有相关工作流均出现 `startup_failure`，且 0 jobs、无 Check Run。  
- **已有 fix PR：未在所展示数据中明确对应。**

该问题可能破坏分支保护、CI 结果可见性和安全检查流程。由于使用 `pull_request_target`，还应检查其权限边界与外部 PR 上下文是否安全。

#### 4. 2.3.1b2 Transcript Store 膨胀约 30 倍

- **Issue #9061**：https://github.com/agentscope-ai/QwenPaw/issues/9061  
- 旧 `history.db`：203 MB；迁移后 `transcripts/`：约 6.0 GB；单聊天约 5.7 GB。  
- **已有 fix PR：未在所展示数据中明确对应。**

潜在后果包括磁盘耗尽、备份膨胀、迁移时间增加和检索性能下降。涉及数据格式变更，应优先提供迁移、压缩或清理方案。

#### 5. `full_history=true` 无界增长导致后端饱和

- **Issue #9086**：https://github.com/agentscope-ai/QwenPaw/issues/9086  
- 大型 QQ 会话无法通过 `/new` 恢复。  
- **已有 fix PR：未在所展示数据中明确对应。**

建议为历史上下文设置总量、单会话或 token 上限，并保证 `/new` 能终止旧会话负载。

#### 6. Cloud Agent / 手机授权失败

- **Issue #9108**：https://github.com/agentscope-ai/QwenPaw/issues/9108  
- 错误：`unauthorized: invalid or missing access token`。  
- **相关 PR：#9065、#9105**，但 Issue 本身未关闭，修复覆盖范围尚不明确。

这可能直接影响云端部署的移动端使用链路。

### 严重级别：中高

#### 7. 优雅重载失败，配置修改必须重启才能生效

- **Issue #9099**：https://github.com/agentscope-ai/QwenPaw/issues/9099  
- 错误：`SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT`。  
- **已有 fix PR：#9022** 部分涉及配置重载：  
  https://github.com/agentscope-ai/QwenPaw/pull/9022

#### 8. Scroll 默认工作区在保存频道配置后不热重载

- **Issue #8969**：https://github.com/agentscope-ai/QwenPaw/issues/8969  
- API 返回 200，但运行中的 Scroll 仍使用旧配置。  
- **已有 fix PR：#9022** 部分涉及：  
  https://github.com/agentscope-ai/QwenPaw/pull/9022

“保存成功但未生效”会显著降低用户对配置功能的信任。

#### 9. Windows `send_file_to_user` 文件投递失败

- **Issue #9100**：https://github.com/agentscope-ai/QwenPaw/issues/9100  
- 扩展路径前缀 `\\?\` 被破坏为 `/?/`，且传递了 staging 目录而非真实文件。  
- **已有 fix PR：未在所展示数据中明确对应。**

与 **#9098** 存在关联，可能将投递失败进一步放大为整轮任务取消。

#### 10. agent2api usage 字段为 null 时模型调用失败

- **Issue #9077**：https://github.com/agentscope-ai/QwenPaw/issues/9077  
- **已有 fix PR：未在所展示数据中明确对应。**

建议 provider 适配层在 schema 校验前对缺失 usage 字段进行兼容归一化。

#### 11. 随机历史游标触发 400 与无限前端重试

- **Issue #9071**：https://github.com/agentscope-ai/QwenPaw/issues/9071  
- **已有 fix PR：#9090**  
  https://github.com/agentscope-ai/QwenPaw/pull/9090

### 严重级别：中

#### 12. Linux 默认浏览器识别错误

- **Issue #9076**：https://github.com/agentscope-ai/QwenPaw/issues/9076  
- **已有 fix PR：#9078**  
  https://github.com/agentscope-ai/QwenPaw/pull/9078

#### 13. 浏览器 favicon 运行状态指示器回归

- **Issue #9096**：https://github.com/agentscope-ai/QwenPaw/issues/9096  
- **已有 fix PR：#9097**  
  https://github.com/agentscope-ai/QwenPaw/pull/9097

#### 14. runner_process 插件日志不可用且 UTF-8 被破坏

- **Issue #9102**：https://github.com/agentscope-ai/QwenPaw/issues/9102  
- **已有 fix PR：未在所展示数据中明确对应。**

插件排障困难会显著拉长线上问题定位时间。

### 已关闭或已有明确修复

- Console 宽 Markdown 表格右侧裁切  
  **Issue #9103（已关闭）**：https://github.com/agentscope-ai/QwenPaw/issues/9103  
  该问题已关闭，但所展示 PR 列表中未明确对应修复来源。

---

## 6. 功能请求与路线图信号

### 6.1 国产决策模型接入

- **Issue #9019**：https://github.com/agentscope-ai/QwenPaw/issues/9019  
- **相关 PR #8996**：https://github.com/agentscope-ai/QwenPaw/pull/8996

用户明确提出接入 zleap。现有 PR 表明项目正在统一“决策模型 / 自托管 System One / 自定义 provider”的发现与选择体验，因此该需求**较可能进入下一版本**，但具体 zleap API 适配仍需进一步确认。

### 6.2 频道上下线提醒

- **Issue #9107**：https://github.com/agentscope-ai/QwenPaw/issues/9107  
- **相关 PR #9097**：https://github.com/agentscope-ai/QwenPaw/pull/9097

Web favicon 状态恢复说明团队认可“用户需要明确感知 Agent 是否在运行”。若进一步扩展为内置频道上线/下线通知，该功能**具备进入下一版本的现实基础**，尤其适合结合频道连接生命周期实现。

### 6.3 远程连接失败可视化与自动恢复

- **PR #9105**：https://github.com/agentscope-ai/QwenPaw/pull/9105  
- **PR #9065**：https://github.com/agentscope-ai/QwenPaw/pull/9065  
- **Issue #9108**：https://github.com/agentscope-ai/QwenPaw/issues/9108

PR 已明确提出让 Console 展示并恢复 Relay 连接失败。结合手机授权失败反馈，远程访问韧性很可能成为近期版本重点。

### 6.4 Memory 模型与检索能力升级

- **PR #7719**：ReMeLight Memory 使用独立写入模型  
  https://github.com/agentscope-ai/QwenPaw/pull/7719
- **PR #8472**：Reranker 模型中心、多查询精度历史与自动验证  
  https://github.com/agentscope-ai/QwenPaw/pull/8472
- **PR #8376**：PowerContext prepared context 与 Artifact APIs  
  https://github.com/agentscope-ai/QwenPaw/pull/8376
- **PR #8588**：OpenViking 清理、兼容与关闭修复  
  https://github.com/agentscope-ai/QwenPaw/pull/8588

这些 PR 表明 Memory 仍是项目的长期重点方向，且正从“能接入”向“成本可控、检索可评估、生命周期稳定”演进。不过部分 PR 规模为 XXL/XXXL，短期全部合入并发布的可能性较低。

### 6.5 Hub 管理员私有备注

- **PR #9012**：https://github.com/agentscope-ai/QwenPaw/pull/9012

这是范围清晰、数据边界明确的小型增强，具备较高合入和随版本发布的可能性。

### 6.6 Console UI 贡献规范与图标门禁

- **PR #9104**：https://github.com/agentscope-ai/QwenPaw/pull/9104

这是工程治理信号，不代表终端用户功能，但有助于减少 UI 回归，并为后续频繁的 Console 修复建立统一标准。

---

## 7. 用户反馈摘要

### 核心用户痛点

1. **“配置成功但实际没有生效”**  
   频道配置保存返回 200，但 Scroll 仍运行旧配置；agent.json 热重载也失败，最终只能重启。  
   相关链接：  
   https://github.com/agentscope-ai/QwenPaw/issues/8969  
   https://github.com/agentscope-ai/QwenPaw/issues/9099

2. **“机器人在线，却没有任何响应”**  
   QQ 群消息被静默丢弃，用户难以判断是未触发、掉线还是仍在处理。  
   https://github.com/agentscope-ai/QwenPaw/issues/9101  
   https://github.com/agentscope-ai/QwenPaw/issues/9107

3. **“答案生成了，但因发送失败而消失”**  
   投递层错误取消整个 Agent Turn，用户只看到回答中断。  
   https://github.com/agentscope-ai/QwenPaw/issues/9098

4. **“历史数据不可控，升级后占用暴增”**  
   旧库 203 MB 迁移后变成 6 GB，用户同时关注升级稳定性与长期存储成本。  
   https://github.com/agentscope-ai/QwenPaw/issues/9061

5. **“跨代理、跨网络使用时授权或连接不稳定”**  
   手机授权报 token 错误，代理环境下 Relay 又需要恢复机制。  
   https://github.com/agentscope-ai/QwenPaw/issues/9108  
   https://github.com/agentscope-ai/QwenPaw/pull/9105

6. **“Linux 桌面环境的 Browser 工具完全不可用”**  
   KDE 环境把 URL Handler 误判为浏览器，说明平台兼容性仍需加强。  
   https://github.com/agentscope-ai/QwenPaw/issues/9076

7. **“界面状态提示与真实运行状态不一致”**  
   favicon 运行指示器回归、聊天面板间歇性空白，都会让用户失去对系统状态的信任。  
   https://github.com/agentscope-ai/QwenPaw/issues/9096  
   https://github.com/agentscope-ai/QwenPaw/issues/9071

### 满意与积极信号

- 用户愿意提交详细版本号、环境、复现步骤和诊断材料，说明社区具有较强的技术参与能力。
- 多位用户对 ReMeLight 写入模型独立配置、Reranker、PowerContext 等 Memory 高级能力提出具体且可落地的建议。
- 频道上下线提醒、国产模型接入等需求均指向实际使用，而非纯概念性建议。
- 今日已有较多问题获得对应修复 PR，说明反馈可以较快进入工程处理链路。

---

## 8. 待处理积压

### 8.1 长期开放且影响核心体验的 Issue

- **#9019 — 国产决策模型 zleap 接入**  
  创建于 2026-12-02，仍开放。  
  https://github.com/agentscope-ai/QwenPaw/issues/9019

- **#8867 — Memory 后端启动竞态与永久回退**  
  创建于 2026-11-23；已有 PR #9106，但 Issue 未关闭。  
  https://github.com/agentscope-ai/QwenPaw/issues/8867

- **#8969 — Scroll 默认工作区配置热重载失败**  
  创建于 2026-11-28；已有部分相关 PR #9022。  
  https://github.com/agentscope-ai/QwenPaw/issues/8969

### 8.2 长期评审、规模较大的 PR

- **#7719 — ReMeLight 独立写入模型**  
  创建于 2026-09-12，评审周期长，涉及成本与行为配置。  
  https://github.com/agentscope-ai/QwenPaw/pull/7719

- **#8376 — PowerContext prepared context / Artifact API**  
  创建于 2026-10-22，属于 XXXL 变更。  
  https://github.com/agentscope-ai/QwenPaw/pull/8376

- **#8472 — Reranker 模型中心与精度验证体系**  
  创建于 2026-10-28，属于 XXXL 变更。  
  https://github.com/agentscope-ai/QwenPaw/pull/8472

- **#8588 — OpenViking 后续清理与关闭修复**  
  创建于 2026-11-05，涉及插件生命周期与自动召回预算。  
  https://github.com/agentscope-ai/QwenPaw/pull/8588

- **#8934 — 媒体省略语义与超长截图保留**  
  创建于 2026-11-26，属于 XXL 变更。  
  https://github.com/agentscope-ai/QwenPaw/pull/8934

这些 PR 多数已停留数周，且规模较大，容易形成维护与评审瓶颈。建议维护者明确拆分计划，将安全修复、稳定性修复和大型功能增强分别排期，避免关键 PR 被大规模变更长期阻塞。

### 8.3 建议维护者优先处理

1. **先恢复 CI 可信度**：处理 **#9095** 的 `pull_request_target` 启动失败。  
   https://github.com/agentscope-ai/QwenPaw/issues/9095

2. **阻断数据膨胀与磁盘风险**：优先推进 **#9061** 和 **#9086** 的容量上限、迁移与清理方案。  
   https://github.com/agentscope-ai/QwenPaw/issues/9061  
   https://github.com/agentscope-ai/QwenPaw/issues/9086

3. **优先合入已有修复 PR**：  
   - #9106：Memory 启动竞态  
     https://github.com/agentscope-ai/QwenPaw/pull/9106  
   - #9090：历史游标与无限重试  
     https://github.com/agentscope-ai/QwenPaw/pull/9090  
   - #9078：Linux Browser 探测  
     https://github.com/agentscope-ai/QwenPaw/pull/9078  
   - #9097：favicon 状态回归  
     https://github.com/agentscope-ai/QwenPaw/pull/9097  

4. **为无明确修复 PR 的高风险 Issue 指定负责人**：重点关注 #9098、#9101、#9100、#9077、#9102。  
   这些问题均直接影响消息可靠性或核心功能可用性。

---

## 项目健康度结论

**综合健康度：中等偏上，但发布成熟度偏低。**

- **活跃度：高**——单日 50 条 Issue/PR 更新，贡献方向广泛。
- **问题发现能力：强**——用户反馈详细，许多问题有复现环境与明确根因。
- **修复产出：中等偏高**——大量 PR 已提交，但当日合并/关闭数低。
- **稳定性：承压**——Memory 数据膨胀、频道静默丢消息、热重载失效、远程授权和 CI 失效等问题相互叠加。
- **发布节奏：偏慢**——无新版本，beta 中仍暴露基础链路问题。

**今日最值得关注的信号**：项目并非缺少功能开发，而是需要把当前大量待审 PR 转化为经过验证的稳定版本。下一阶段应优先聚焦 **数据容量、频道可靠性、远程访问、CI 恢复与 Memory 启动一致性**，并尽快形成可验证的 `2.3.1` 稳定版。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**统计日期：2026-12-07**  
**数据范围：过去 24 小时**  
**数据源：GitHub Issues / Pull Requests**

---

## 1. 今日速览

过去 24 小时 Hermes Agent 共更新 **50 条 Issue、50 条 PR**，其中 Issue 新开或活跃 **40 条**、关闭 **10 条**，PR 待合并 **34 条**、合并或关闭 **16 条**，项目整体保持较高活跃度。  
讨论重点明显集中在 **上下文压缩与长会话稳定性、Desktop 重设计回归、Windows/Gateway 配置恢复、Docker 安装与性能** 四条主线。  
当日出现了针对本地模型 tokenizer 偏密、Docker 重复安装告警、Gateway profile 恢复、Desktop 插件页与 IME 交互的修复 PR，说明多条用户反馈已进入工程收敛阶段。  
不过仍有 **34 条 PR 尚未合并**，且若干高影响问题——例如 `state.db` 无界增长、压缩后停止守卫失效、长会话重启后 transcript 冻结——尚无明确修复 PR。  
综合评估：**开发活跃度较高、问题响应及时，但压缩/会话一致性、Docker 部署和 Desktop 回归仍是当前主要稳定性风险**。

---

## 2. 版本发布

过去 24 小时 **无新版本发布**，因此暂无 Release 更新说明、破坏性变更或升级迁移注意事项。

当前代码修复仍主要通过 PR 流转，建议用户避免仅依据“主分支已有修复 PR”判断生产环境是否已包含修复，应确认对应 PR 已合并并进入正式镜像或发布版本。

---

## 3. 项目进展

### 3.1 已合并或关闭的重要 PR

过去 24 小时共有 **16 条 PR 合并或关闭**。由于数据未提供逐条合并时间与最终状态，以下以高相关度关闭项及当日可确认的关闭项为主。

1. **Desktop 窄视口下 Agents 目录栏布局修复**
   - PR [#165413](https://github.com/NousResearch/hermes-agent/pull/165413)
   - 修复窗口较窄时，Agents 页面标题及操作按钮互相挤压的问题。
   - 代表意义：Desktop 重设计后的响应式适配继续推进。

2. **Desktop 项目聊天显示 worktree 分支标签**
   - PR [#165369](https://github.com/NousResearch/hermes-agent/pull/165369)
   - 当项目聊天跨多个 worktree lane 时，在聊天标签中展示分支信息，并支持查看 worktree 路径。
   - 代表意义：增强多项目、多 worktree 并行开发场景的可辨识性。

3. **自动格式化 PR 关闭**
   - PR [#165393](https://github.com/NousResearch/hermes-agent/pull/165393)
   - 属于 `pnpm run fix` 自动修复流程产生的格式化提交。
   - 当日另有仍待合并的同类 PR [#165415](https://github.com/NousResearch/hermes-agent/pull/165415)，说明自动化代码质量流水线持续运行。

### 3.2 当日待合并的重要修复进展

以下 PR 尚未合并，但已经直接覆盖高关注度问题：

- **本地模型 tokenizer 密度校准，避免每次压缩后再次溢出**
  - PR [#165414](https://github.com/NousResearch/hermes-agent/pull/165414)
  - 针对 Qwen 等本地模型实际 token 密度明显高于 Hermes 估算的情况，改为利用服务端返回的 token 统计校准估算。
  - 预期影响：减少“刚压缩完又超上下文”及会话重置问题。

- **修复 Docker 中每次执行 Hermes 命令都提示 pnpm 安装失配**
  - PR [#165402](https://github.com/NousResearch/hermes-agent/pull/165402)
  - 同时覆盖 Docker 镜像中 `hermes pm doctor` 失败、`hermes pm install --extra mcp` 无法执行的问题。
  - 对应 Issue：[#161394](https://github.com/NousResearch/hermes-agent/issues/161394)、[#152519](https://github.com/NousResearch/hermes-agent/issues/152519)。

- **修复 PUID/PGID 容器重启时全量遍历数据卷**
  - PR [#165405](https://github.com/NousResearch/hermes-agent/pull/165405)
  - 避免大型数据目录每次启动都执行全量权限扫描；有用户报告原流程可能耗时 35–50 分钟。
  - 对 Docker/NAS 用户价值较高。

- **修复 Gateway 在选定 profile 后更新或重启时身份错误**
  - PR [#165409](https://github.com/NousResearch/hermes-agent/pull/165409)
  - 防止主 Gateway 被错误地以其他 profile 重启，导致机器人服务静默失效。
  - 相关 Issue：[#132645](https://github.com/NousResearch/hermes-agent/issues/132645)。

- **Windows multiplex host Gateway 固定使用 default profile**
  - PR [#132647](https://github.com/NousResearch/hermes-agent/pull/132647)
  - 针对 Windows 更新后 host Gateway 无法恢复的问题，在 restart watcher 中显式指定 profile。

- **修复 Desktop 插件、Connections 页面交互**
  - PR [#165412](https://github.com/NousResearch/hermes-agent/pull/165412)
  - 集中修复：
    - Connections 分类显示为空；
    - 插件截图查看器缩放漂移、关闭区域失效、无法翻页；
    - 插件 Repo/Docs 链接错误地打开聊天侧边浏览器。
  - 一次覆盖多个新 Desktop UI 回归。

- **本地、沙箱及工具截图内联渲染**
  - PR [#165356](https://github.com/NousResearch/hermes-agent/pull/165356)
  - 改善 Markdown、本地路径、沙箱截图和工具截图在 Desktop 中的可见性。

- **Desktop IME 输入行为统一**
  - PR [#165204](https://github.com/NousResearch/hermes-agent/pull/165204)
  - Escape 取消输入法候选时，不再意外关闭弹窗、菜单或对话框。
  - PR [#154522](https://github.com/NousResearch/hermes-agent/pull/154522)
  - 修复 CJK 输入法确认候选时误触发表单提交。
  - 对应 Issues：[#165400](https://github.com/NousResearch/hermes-agent/issues/165400)、[#154450](https://github.com/NousResearch/hermes-agent/issues/154450)。

- **Discord 语音回复发送到错误频道**
  - PR [#165001](https://github.com/NousResearch/hermes-agent/pull/165001)
  - 修复后台完成或恢复语音回合时，音频附件被发送到文字频道而非语音通话的问题。

- **OpenRouter preset 模型 Prompt Cache 匹配**
  - PR [#158147](https://github.com/NousResearch/hermes-agent/pull/158147)
  - 对 `@preset` 模型按其解析后的实际 head model 匹配缓存策略，避免 Claude/Kimi 系列缓存命中率被错误判定为 0%。

- **宿主机插件后端读取宿主图片**
  - PR [#158144](https://github.com/NousResearch/hermes-agent/pull/158144)
  - 修复声明可访问宿主文件系统的插件后端，在 `vision_analyze` 中被误判为远程环境的问题。

- **后台进程存活感知**
  - PR [#162684](https://github.com/NousResearch/hermes-agent/pull/162684)
  - SSH isolated backend 在 idle-exit 或 reconnect-supersede 时，不再遗失仍在运行且需要通知的 `notify_on_complete` 后台进程。

**整体推进评估：** 当日修复覆盖了部署、长会话、Gateway、多渠道消息、Desktop UI、输入法与模型缓存等核心路径。若这些 PR 顺利合并，项目会显著改善生产可用性；但由于多数仍处于 OPEN 状态，暂不宜视为已完成交付。

---

## 4. 社区热点

### 4.1 评论最多的 Issues

1. **Gateway 已结算 admission 结果未删除，`state.db` 可增长至约 1 GB**
   - Issue [#158976](https://github.com/NousResearch/hermes-agent/issues/158976)
   - **14 条评论，为当日最活跃讨论。**
   - 诉求：Gateway 在完成 admission 结算后，应清理 `state_meta` 中的完整 turn 结果，避免数据库无界增长。
   - 背景：每条记录包含 messages、final response、reasoning 和 pre-transform response，数据体积较大。
   - 判断：这是目前最明确的基础设施级长期稳定性风险之一；所给数据中未见直接对应 fix PR。

2. **Windows 更新后 host Gateway 停止**
   - Issue [#132645](https://github.com/NousResearch/hermes-agent/issues/132645)
   - **9 条评论。**
   - 诉求：使用 named profile 作为 sticky `active_profile` 时，`hermes update` 应正确重启 multiplex host Gateway。
   - 已有修复：
     - PR [#132647](https://github.com/NousResearch/hermes-agent/pull/132647)
     - PR [#165409](https://github.com/NousResearch/hermes-agent/pull/165409)

3. **Desktop 重设计回归问题总追踪**
   - Issue [#163051](https://github.com/NousResearch/hermes-agent/issues/163051)
   - **6 条评论。**
   - 诉求：集中追踪新 Desktop shell 自 [#152168](https://github.com/NousResearch/hermes-agent/pull/152168) 成为默认后的配置、会话、压缩、聊天和设置回归。
   - 判断：Desktop 改版已从“功能发布期”进入密集回归收敛阶段。

4. **自动压缩三次后仍未低于 context length**
   - Issue [#62605](https://github.com/NousResearch/hermes-agent/issues/62605)
   - **5 条评论。**
   - 诉求：粗略 token 估算偏小时，压缩机制应能按真实上下文规模收敛，而不是最终 HTTP 400。
   - 相关 PR：[#165414](https://github.com/NousResearch/hermes-agent/pull/165414) 覆盖本地模型 tokenizer 偏密场景，但并非该 Issue 的全部根因。

5. **Docker v0.23.1 无法安装 MCP extra**
   - Issue [#152519](https://github.com/NousResearch/hermes-agent/issues/152519)
   - **5 条评论。**
   - 诉求：官方 Docker 镜像不应因构建期 pnpm 状态导致 `hermes pm install --extra mcp` 失败。
   - 已有修复 PR：[#165402](https://github.com/NousResearch/hermes-agent/pull/165402)

6. **Kanban PR acceptance 将 skipped required check 误判为基础设施失败**
   - Issue [#143824](https://github.com/NousResearch/hermes-agent/issues/143824)
   - **5 条评论。**
   - 诉求：GitHub 已视为满足的 `skipped` required check，不应导致合并后的 PR 卡片永远无法完成。

### 4.2 新出现且值得关注的 Issue

- **压缩摘要引用 end marker 时被静默截断**
  - Issue [#165277](https://github.com/NousResearch/hermes-agent/issues/165277)
  - 4 条评论，为当日新 Issue 中讨论最多。
  - 诉求：结束标记的解析应识别合法引用，而不是匹配到文本中第一次出现的任意位置。

- **长会话重启后 transcript 永久读取旧 ancestor session**
  - Issue [#165359](https://github.com/NousResearch/hermes-agent/issues/165359)
  - 诉求：发生 compaction session rollover 后，Desktop 应读取最新子会话，而不是继续读取压缩前祖先会话。

- **上下文压缩移除终止交接调用后，Kanban 停止守卫误报 protocol violation**
  - Issue [#165251](https://github.com/NousResearch/hermes-agent/issues/165251)
  - 诉求：停止守卫应依据持久化的终止状态，而不能只扫描当前进程内 messages。

### 4.3 反应较多或诉求较明确的功能请求

- **Desktop 文件浏览面板禁用 hover reveal**
  - Issue [#45928](https://github.com/NousResearch/hermes-agent/issues/45928)
  - 2 个赞。
  - 用户希望将该行为从硬编码改为设置项。

- **Desktop 左侧边栏禁用 hover reveal**
  - Issue [#132480](https://github.com/NousResearch/hermes-agent/issues/132480)
  - 1 个赞。
  - 与上项共同表明，Desktop hover-reveal 应成为可配置能力。

- **工具预览改为声明式 schema**
  - Issue [#28621](https://github.com/NousResearch/hermes-agent/issues/28621)
  - 诉求：移除逐工具硬编码，新增工具可自动生成有意义的飞书、Telegram 等渠道进度预览。

- **Telegram 入站 reaction 转为 session event**
  - Issue [#79057](https://github.com/NousResearch/hermes-agent/issues/79057)
  - 已关闭。
  - 表明 Hermes 正尝试把平台交互行为纳入统一会话事件体系。

---

## 5. Bug 与稳定性

### P0 / 基础设施级高风险

1. **`state.db` 无界增长**
   - Issue [#158976](https://github.com/NousResearch/hermes-agent/issues/158976)
   - Gateway 长期运行时可能累计到约 1 GB 甚至更大。
   - **修复 PR：未见明确对应项。**

2. **压缩后 Kanban 停止协议误判**
   - Issue [#165251](https://github.com/NousResearch/hermes-agent/issues/165251)
  - 压缩会删除终止交接工具调用，停止守卫仅扫描 live messages，可能导致合法任务被标记为 `protocol_violation`。
   - **修复 PR：未见明确对应项。**

3. **Desktop 长会话重启后 transcript 冻结**
   - Issue [#165359](https://github.com/NousResearch/hermes-agent/issues/165359)
   - compaction rollover 后仍读取旧 ancestor session，重启也无法恢复。
   - **修复 PR：未见明确对应项。**

### P2 / 高影响

1. **自动压缩无法使请求低于上下文限制**
   - Issue [#62605](https://github.com/NousResearch/hermes-agent/issues/62605)
   - **部分修复：**
     - PR [#165414](https://github.com/NousResearch/hermes-agent/pull/165414) 针对本地模型 tokenizer 偏密；
     - 其余通用估算与重试问题仍需继续验证。

2. **压缩摘要因 end marker 被错误截断**
   - Issue [#165277](https://github.com/NousResearch/hermes-agent/issues/165277)
   - **修复 PR：未见明确对应项。**

3. **Windows 更新后 Gateway 停止**
   - Issue [#132645](https://github.com/NousResearch/hermes-agent/issues/132645)
   - **已有修复 PR：**
     - [#132647](https://github.com/NousResearch/hermes-agent/pull/132647)
     - [#165409](https://github.com/NousResearch/hermes-agent/pull/165409)

4. **Docker 安装失配与 MCP extra 失败**
   - Issues：
     - [#152519](https://github.com/NousResearch/hermes-agent/issues/152519)
     - [#161394](https://github.com/NousResearch/hermes-agent/issues/161394)
   - **已有修复 PR：**
     - [#165402](https://github.com/NousResearch/hermes-agent/pull/165402)

5. **Docker PUID/PGID 启动扫描整个数据卷**
   - 关联 PR [#165405](https://github.com/NousResearch/hermes-agent/pull/165405)
   - **已有修复 PR：是。**

6. **IME Enter 误提交**
   - Issues：
     - [#165400](https://github.com/NousResearch/hermes-agent/issues/165400)
     - [#154450](https://github.com/NousResearch/hermes-agent/issues/154450)
   - **已有修复 PR：**
     - [#154522](https://github.com/NousResearch/hermes-agent/pull/154522)

7. **IME Escape 误关闭弹窗或菜单**
   - PR [#165204](https://github.com/NousResearch/hermes-agent/pull/165204)
   - **已有修复 PR：是。**

8. **Gateway profile 切换后主 Gateway 身份错误**
   - PR [#165409](https://github.com/NousResearch/hermes-agent/pull/165409)
   - **已有修复 PR：是。**

9. **Desktop 新聊天替换当前聊天而非新开标签**
   - Issue [#164718](https://github.com/NousResearch/hermes-agent/issues/164718)
   - 已关闭，说明相关问题已处理或已有替代实现。

### P3 / 中低影响及 UI 回归

- Desktop 插件截图查看器缩放漂移、按钮错位、关闭和翻页异常：
  - Issue [#165379](https://github.com/NousResearch/hermes-agent/issues/165379)
  - 已有修复 PR：[#165412](https://github.com/NousResearch/hermes-agent/pull/165412)

- 插件 Repo/Docs 链接打开到错误页面：
  - Issue [#165380](https://github.com/NousResearch/hermes-agent/issues/165380)
  - 已有修复 PR：[#165412](https://github.com/NousResearch/hermes-agent/pull/165412)

- Connections 分类显示为空：
  - Issue [#165376](https://github.com/NousResearch/hermes-agent/issues/165376)
  - 已有修复 PR：[#165412](https://github.com/NousResearch/hermes-agent/pull/165412)

- Desktop 右键菜单出现失效或不适用的操作：
  - Issue [#163615](https://github.com/NousResearch/hermes-agent/issues/163615)
  - 已关闭。

- 新 Desktop 窗口拖拽区域过窄：
  - Issue [#163421](https://github.com/NousResearch/hermes-agent/issues/163421)
  - 已关闭。

- Desktop 新版缺少 Classic 的字号预设：
  - Issue [#163311](https://github.com/NousResearch/hermes-agent/issues/163311)
  - 已关闭。

- 本地项目或 detached 旧会话刷新后未出现在侧栏：
  - Issue [#163511](https://github.com/NousResearch/hermes-agent/issues/163511)
  - 已关闭。

- Marketplace 对 subdir 插件错误显示 “no README”：
  - Issue [#149607](https://github.com/NousResearch/hermes-agent/issues/149607)
  - **所给数据中未见明确修复 PR。**

- 新 checkout/worktree 的 pre-commit hook 错误操作默认 Hermes home：
  - Issue [#163833](https://github.com/NousResearch/hermes-agent/issues/163833)
  - **所给数据中未见明确修复 PR。**

---

## 6. 功能请求与路线图信号

### 6.1 近期合并概率较高

1. **Desktop hover reveal 可配置**
   - Issues：
     - [#45928](https://github.com/NousResearch/hermes-agent/issues/45928)
     - [#132480](https://github.com/NousResearch/hermes-agent/issues/132480)
   - 两个独立请求指向同一配置项，且属于低风险设置页改动。
   - **判断：较可能进入下一版本。**

2. **工具预览声明式 schema**
   - Issue [#28621](https://github.com/NousResearch/hermes-agent/issues/28621)
   - 可降低新增工具的接入成本，并改善多聊天平台显示。
   - **判断：中期路线图候选；当前数据中未见对应 PR。**

3. **Desktop 截图查看器增强**
   - Issue [#165379](https://github.com/NousResearch/hermes-agent/issues/165379)
   - 已有集中修复 PR [#165412](https://github.com/NousResearch/hermes-agent/pull/165412)。
   - **判断：近期合并概率高。**

4. **插件链接使用系统浏览器打开**
   - Issue [#165380](https://github.com/NousResearch/hermes-agent/issues/165380)
   - 已有 PR [#165412](https://github.com/NousResearch/hermes-agent/pull/165412)。
   - **判断：近期合并概率高。**

5. **本地模型 token 密度自适应**
   - PR [#165414](https://github.com/NousResearch/hermes-agent/pull/165414)
   - 解决真实用户长期运行会话时反复溢出的核心问题。
   - **判断：若 CI 顺利，近期进入版本概率高。**

### 6.2 具备明确演进方向但需进一步设计

1. **Telegram reaction 纳入统一会话事件**
   - Issue [#79057](https://github.com/NousResearch/hermes-agent/issues/79057)
   - 已关闭，说明方向可能已实现或已被路线调整覆盖。
   - 长期价值：让平台事件与 session timeline 更一致。

2. **Discord access groups 按用户或角色映射 profile**
   - PR [#164604](https://github.com/NousResearch/hermes-agent/pull/164604)
   - 支持一个机器人服务多个 Discord server，同时按成员映射 Hermes profile。
   - **判断：属于 Gateway 多租户能力的重要增强，仍需审查合并结果。**

3. **Vietnamese UI 与 Claude 原生视觉输入**
   - Issue [#128928](https://github.com/NousResearch/hermes-agent/issues/128928)
   - 同时包含国际化需求和 provider/tooling bug。
   - **判断：国际化可分批推进；视觉内容兼容性需单独修复。**

4. **Kanban completion contract 对 skipped required check 的正确处理**
   - Issue [#143824](https://github.com/NousResearch/hermes-agent/issues/143824)
   - 属于自动化工作流可靠性改进。
   - **判断：问题边界清晰，具备进入近期修复队列的条件。**

---

## 7. 用户反馈摘要

### 7.1 主要真实痛点

- **长时间运行后数据库体积失控**
  - 用户关注点不只是磁盘增长，而是 Gateway 长期运行后的可维护性。
  - 代表 Issue：[#158976](https://github.com/NousResearch/hermes-agent/issues/158976)

- **本地模型“刚压缩就再次超限”**
  - Qwen 等模型在 65K 本地服务上实际 token 数约为 Hermes 估算的两倍，导致压缩后立即再次溢出，并触发会话重置。
  - 相关 PR：[#165414](https://github.com/NousResearch/hermes-agent/pull/165414)

- **Desktop 改版后出现大量小型但高频的交互回归**
  - 包括 IME、右键菜单、新聊天标签、侧栏旧会话、字体缩放、窗口拖拽、插件页面等。
  - 总追踪 Issue：[#163051](https://github.com/NousResearch/hermes-agent/issues/163051)

- **Docker 用户遭遇“每次命令都报安装失配”**
  - 问题影响的不只是提示噪音，还会阻断 `hermes pm doctor` 与 MCP extra 安装。
  - 相关 Issue：[#161394](https://github.com/NousResearch/hermes-agent/issues/161394)

- **NAS/Docker 大数据卷启动极慢**
  - 有用户报告权限调整阶段约 35 分钟、完整启动约 50 分钟，严重影响容器运维。
  - 相关 PR：[#165405](https://github.com/NousResearch/hermes-agent/pull/165405)

- **Windows + profile 用户在更新后遭遇机器人静默离线**
  - 更新器显示 Gateway 已重启，但实际 host gateway 已停止，且 profile 恢复逻辑存在混淆。
  - 相关 Issue：[#132645](https://github.com/NousResearch/hermes-agent/issues/132645)

### 7.2 积极信号

- Desktop 改版后的功能反馈并不局限于问题；用户也在提出可落地的新体验，例如：
  - hover-reveal 开关：[#45928](https://github.com/NousResearch/hermes-agent/issues/45928)、[#132480](https://github.com/NousResearch/hermes-agent/issues/132480)
  - 文件浏览面板配置：[#45928](https://github.com/NousResearch/hermes-agent/issues/459459)
  - 插件与截图体验改进：[#165379](https://github.com/NousResearch/hermes-agent/issues/165379)、[#165380](https://github.com/NousResearch/hermes-agent/issues/165380)

- 多 worktree 开发场景已有明确需求和实现：
  - PR [#165369](https://github.com/NousResearch/hermes-agent/pull/165369)
  - 表明 Hermes Desktop 正从通用聊天界面继续向项目与 agent 运维工作台演进。

### 7.3 不满与风险信号

- 用户对“压缩会破坏协议状态”和“重启后读取旧会话”的不满，本质是**持久化状态与实时内存状态不一致**。
- Docker 问题表明构建工具依赖与运行时依赖边界仍不够清晰。
- Desktop 回归密度较高，可能对重设计版本的采用率和用户信任造成负面影响。
- 多数高热度修复仍处于待合并状态，Issue 关闭并不一定等同于所有用户环境已获得正式版本修复。

---

## 8. 待处理积压

### 8.1 长期活跃且高影响 Issue

1. **Gateway `state.db` 持续增长**
   - [#158976](https://github.com/NousResearch/hermes-agent/issues/158976)
   - 创建于 2026-11-22，持续讨论且达到 14 条评论。
   - 建议：明确 admission 结果的生命周期、清理策略、迁移兼容方案，并为数据库大小增加监控指标。

2. **自动压缩低估真实 token**
   - [#62605](https://github.com/NousResearch/hermes-agent/issues/62605)
   - 创建于 2026-07-11，已跨数月。
   - 相关 PR [#165414](https://github.com/NousResearch/hermes-agent/pull/165414) 尚未合并，需确认是否覆盖通用 tokenizer 偏差，而不仅是本地模型。

3. **Windows named profile 更新后 Gateway 停止**
   - [#132645](https://github.com/NousResearch/hermes-agent/issues/132645)
   - 创建于 2026-10-04。
   - 已有两个修复 PR：[#132647](https://github.com/NousResearch/hermes-agent/pull/132647)、[#165409](https://github.com/NousResearch/hermes-agent/pull/165409)，应尽快收敛为单一修复并安排回归验证。

4. **Kanban required check 为 skipped 时任务永久无法完成**
   - [#143824](https://github.com/NousResearch/hermes-agent/issues/143824)
   - 创建于 2026-10-24。
   - 建议补充 GitHub check-run conclusion 语义测试，避免将 `skipped` 与 `pending` 或真实失败混淆。

5. **Desktop 文件 hover reveal 缺少配置**
   - [#45928](https://github.com/NousResearch/hermes-agent/issues/45928)
   - 创建于 2026-06-14。
   - 与 [#132480](https://github.com/NousResearch/hermes-agent/issues/132480) 重复度较高，适合合并为一个统一需求处理。

### 8.2 待合并 PR 积压

- 当日共有 **34 条待合并 PR**，主要积压风险在于：
  1. 同类问题存在多个修复 PR，可能产生重复实现或冲突；
  2. 高影响修复尚未进入正式版本；
  3. 自动格式化 PR 会增加审查噪声；
  4. Windows profile、Docker pnpm 与本地模型 tokenizer 三条关键路径均依赖待合并 PR。

重点建议优先评审并合并：

- [#165414](https://github.com/NousResearch/hermes-agent/pull/165414)
- [#165402](https://github.com/NousResearch/hermes-agent/pull/165402)
- [#165405](https://github.com/NousResearch/hermes-agent/pull/165405)
- [#165409](https://github.com/NousResearch/hermes-agent/pull/165409)
- [#132647](https://github.com/NousResearch/hermes-agent/pull/132647)
- [#165412](https://github.com/NousResearch/hermes-agent/pull/165412)
- [#165356](https://github.com/NousResearch/hermes-agent/pull/165356)
- [#165204](https://github.com/NousResearch/hermes-agent/pull/165204)
- [#154522](https://github.com/NousResearch/hermes-agent/pull/154522)

---

## 总体健康度结论

**项目健康度：中高，活跃但仍有明显稳定性债务。**

- **活跃度：高。** 24 小时内 100 条 Issue/PR 更新，修复覆盖范围广。
- **响应速度：较高。** 多个热点问题已有对应 PR，Desktop 重设计问题还有集中 tracker。
- **发布节奏：偏慢。** 当日无新版本，34 条 PR 待合并，修复成果尚未转化为正式可用版本。
- **主要风险：**
  - Gateway 持久化数据无界增长；
  - 压缩、会话 rollover 与协议状态不一致；
  - Docker/Windows 部署与升级路径不稳定；
  - Desktop 重设计回归密度较高。
- **下一步建议：**
  1. 优先合并并发布本地模型 tokenizer、Docker pnpm、Gateway profile 三类高影响修复；
  2. 为 `state.db` 建立 admission 结果 TTL/清理机制；
  3. 将压缩与 Kanban stop-guard 改为读取持久化终态，而非仅依赖 live messages；
  4. 对 Desktop 重设计进行一轮统一回归测试，重点覆盖 IME、会话标签、侧栏、插件页和截图查看器；
  5. 合并重复的 hover-reveal 需求，并统一配置项设计。

</details>

<details>
<summary><strong>OpenHuman</strong> — <a href="https://github.com/tinyhumansai/openhuman">tinyhumansai/openhuman</a></summary>

# OpenHuman 项目动态日报

**统计日期：2026-12-07**  
**数据范围：过去 24 小时 GitHub Issues 与 Pull Requests 更新**

## 1. 今日速览

过去 24 小时项目共更新 **1 条 Issue**、**9 条 PR**，所有 PR 均处于待合并状态，未见已合并或关闭记录；今日没有新版本发布。  
当前开发重点集中在**安全策略一致性、工具权限隔离、隐私模式与运行时能力边界**：包括实时语音工具调用统一接入安全门、登录态切换后重载安全策略、组合工具正确应用子工具规则，以及 MCP 工具按 Agent 工具带过滤。  
Windows 安装器 Issue 暴露了 **GitHub API 限流导致裸 403、32 位 PowerShell 被拒绝、MSI 遗留临时目录**三个安装体验问题，目前尚无对应修复 PR。  
整体活跃度较高：单日产生 9 个 PR，但以“集中提出、尚未审阅合并”的状态为主，因此更准确的判断是**开发吞吐活跃，交付与闭环活跃度一般**。

---

## 3. 项目进展

> 今日没有已合并或关闭的重要 PR。以下为过去 24 小时有更新的待合并 PR。

### 3.1 实时语音工具调用统一经过宿主安全门

- **PR：** [#8820 — live tool calls go through the host security gate](https://github.com/tinyhumansai/openhuman/pull/8820)
- **更新日期：** 2026-12-07
- **推进内容：**
  - 实时语音会话触发的工具调用，现与普通文本回合使用同一套宿主安全门。
  - 统一覆盖 autonomy tier、action budget、channel tool policy 和 approval park。
  - 需要审批的调用不再绕过原有审批流程。
- **意义：** 修复语音入口与文本入口之间潜在的安全策略不一致，是当前最重要的安全边界收敛项之一。
- **状态：** 待合并。

### 3.2 登录用户变化后重建实时安全策略

- **PR：** [#8825 — rebuild the live security policy when the signed-in user changes](https://github.com/tinyhumansai/openhuman/pull/8825)
- **更新日期：** 2026-12-07
- **推进内容：**
  - 登录或登出后，无需重启 Core 即可加载新用户配置。
  - 新策略包含 Privacy Mode、自主性设置和审批行为。
  - 修复进程在启动后持续沿用旧用户策略的问题。
- **意义：** 避免多用户或账户切换场景中的权限残留，降低“旧策略继续生效”的安全风险。
- **状态：** 待合并。

### 3.3 隐私模式下禁止远程附件请求

- **PR：** [#8826 — keep remote attachment fetch off under local-only privacy mode](https://github.com/tinyhumansai/openhuman/pull/8826)
- **更新日期：** 2026-12-07
- **推进内容：**
  - Local-only 隐私模式下，远程附件 URL 会在发起网络请求前被拒绝。
  - 通过统一 helper 判断是否允许远程抓取，并覆盖所有附件读取入口。
- **意义：** 将隐私模式从界面配置进一步落实为运行时网络访问约束。
- **状态：** 待合并。

### 3.4 组合工具对实际子工具应用规则

- **PR：** [#8823 — tool rules apply to the tool reached through cron and composio_execute](https://github.com/tinyhumansai/openhuman/pull/8823)
- **更新日期：** 2026-12-07
- **推进内容：**
  - 工具规则不再只检查 `cron` 或 `composio_execute` 组合工具本身。
  - `cron` 会报告实际选中的成员工具，例如 `cron_add`、`cron_update`、`cron_run` 等。
  - 规则判断可同时看到成员工具及相关参数。
- **意义：** 降低通过组合工具绕过工具权限规则的可能性。
- **状态：** 待合并。

### 3.5 MCP 工具按 Agent 工具带过滤

- **PR：** [#8824 — configured MCP tools follow each agent's tool belt](https://github.com/tinyhumansai/openhuman/pull/8824)
- **更新日期：** 2026-12-07
- **推进内容：**
  - 每个 Agent 只加载其工具带允许的 MCP 工具。
  - 通配符工具带或 `searches_connected_mcp` 仍可包含全部已配置 MCP 工具。
  - 指定工具带时，仅加载匹配项。
- **意义：** 改善多 Agent 环境中的能力隔离，防止一个 Agent 意外继承其他 Agent 的外部工具。
- **状态：** 待合并。

### 3.6 Web Chat 不再选择仅在宿主侧运行的模型提供方

- **PR：** [#8822 — keep a profile's chat model on the operator providers](https://github.com/tinyhumansai/openhuman/pull/8822)
- **更新日期：** 2026-12-07
- **推进内容：**
  - 多用户模式下，Web Chat 的模型选择不能指向只在宿主运行的提供方。
  - 受限示例包括 Ollama、LM Studio、MLX、OMLX、本地 OpenAI-compatible server，以及 Claude Code、Claude Agent SDK 子进程。
  - 对此类选择返回已有的“提供方不可用”类结果。
- **意义：** 明确远程 Web Chat 与宿主本地运行时之间的能力边界，避免配置可保存但请求无法正确执行。
- **状态：** 待合并。

### 3.7 定时任务按所属 Agent 身份执行

- **PR：** [#8794 — run an agent's scheduled jobs as that agent](https://github.com/tinyhumansai/openhuman/pull/8794)
- **最近更新：** 2026-12-06
- **推进内容：**
  - 计划任务使用调度器所属 Agent 的定义、模型、路由、工具和工作区。
  - 未指定 Agent 的嵌入式调度任务按调度器 Agent 执行。
  - 指定其他 Agent 的任务会被拒绝。
- **意义：** 强化任务身份、工作区及工具权限的一致性。
- **状态：** 待合并。

### 3.8 子 Agent 继承父 Agent 的 Shell jail

- **PR：** [#8791 — a sub-agent's shell stays jailed under a jailed parent](https://github.com/tinyhumansai/openhuman/pull/8791)
- **最近更新：** 2026-12-06
- **推进内容：**
  - 受限父 Agent 创建的子 Agent 会继续继承父级 shell jail。
  - 修复子 Agent 的 shell 命令可能逃逸父级 jail 的问题。
  - 子 Agent 自身的 sandbox mode 仍控制其他权限。
- **意义：** 属于明确的沙箱边界修复，可防止权限通过子 Agent 层级被意外放大。
- **状态：** 待合并。

### 3.9 补充 Linux Debian 包 glibc 最低版本文档

- **PR：** [#8779 — document the glibc floor for the Linux desktop deb](https://github.com/tinyhumansai/openhuman/pull/8779)
- **最近更新：** 2026-12-07
- **推进内容：**
  - 记录 OpenHuman v0.64.15 x64 Debian 包的最低 glibc 版本为 2.39。
  - 增加安装前检查方法。
  - 说明 Ubuntu 22.04 上的动态链接器失败现象。
- **意义：** 改善 Linux 桌面端兼容性预期和安装排障效率。
- **状态：** 待合并。

### 进展评估

这些 PR 集中补强了项目的**权限治理与运行时隔离**：语音入口、组合工具、MCP、定时任务、子 Agent、登录态切换和隐私模式等关键路径均在统一安全语义。  
不过，过去 24 小时没有 PR 合并，因此这些改进目前更多体现为“待交付方案”，尚不能计入已发布能力。

---

## 4. 社区热点

今日数据中没有评论数、点赞数或关闭记录可供比较；以下按最近更新时间及议题重要性列出重点讨论项。

### 4.1 Windows 安装器问题

- **Issue：** [#8819 — Windows installer shows a bare 403 on the GitHub rate limit, rejects 32-bit PowerShell and leaves the MSI in temp](https://github.com/tinyhumansai/openhuman/issues/8819)
- **作者：** @senq1337
- **状态：** Open；0 评论、0 点赞
- **热点原因：** 一个 Issue 同时揭示 API 限流处理、PowerShell 架构兼容性和安装文件清理三个用户直通问题。
- **背后诉求：** 安装器应提供可诊断的错误信息，支持仍常见的 32 位 PowerShell 环境，并保证失败或成功后妥善处理临时 MSI。

### 4.2 实时语音安全门

- **PR：** [#8820](https://github.com/tinyhumansai/openhuman/pull/8820)
- **状态：** Open；暂无评论及点赞数据
- **热点原因：** 涉及语音工具调用是否绕过审批、预算和渠道策略，属于高风险入口的一致性问题。

### 4.3 登录切换后的权限策略刷新

- **PR：** [#8825](https://github.com/tinyhumansai/openhuman/pull/8825)
- **状态：** Open；暂无评论及点赞数据
- **热点原因：** 直接关联多用户环境下“退出后仍保留旧权限”的用户信任问题。

### 4.4 MCP 工具按 Agent 隔离

- **PR：** [#8824](https://github.com/tinyhumansai/openhuman/pull/8824)
- **状态：** Open；暂无评论及点赞数据
- **热点原因：** 反映多 Agent 与外部工具组合时的最小权限诉求。

> **数据限制：** 今日没有可识别的“评论最多”或“反应最多”项目；无法仅依据当前快照确认社区讨论热度排名。

---

## 5. Bug 与稳定性

### 严重：高——Windows 安装器存在三重故障面

- **Issue：** [#8819](https://github.com/tinyhumansai/openhuman/issues/8819)
- **问题：**
  1. 查询最新 Release 时使用未认证 GitHub API，遇到限流只显示裸 `403`，缺少可操作提示；
  2. 安装脚本拒绝 32 位 PowerShell；
  3. MSI 被留在临时目录，文件生命周期和清理行为不明确。
- **影响：** Windows 用户可能无法完成安装，且失败原因难以判断。
- **已有修复 PR：** **否**。数据中未发现明确对应此 Issue 的修复 PR。
- **建议优先级：** 高。建议至少拆分错误呈现、PowerShell 兼容性和 MSI 临时文件处理三个可独立验收的修复项。

### 高——实时语音工具调用可能绕过宿主安全策略

- **PR：** [#8820](https://github.com/tinyhumansai/openhuman/pull/8820)
- **性质：** 安全边界不一致。
- **影响：** 若修复缺失，语音入口可能不完整应用自主性级别、动作预算、渠道策略或审批流程。
- **已有修复 PR：** **是，待合并**。

### 高——组合工具可能绕过细粒度工具规则

- **PR：** [#8823](https://github.com/tinyhumansai/openhuman/pull/8823)
- **性质：** 权限规则与实际执行工具不一致。
- **影响：** 通过 `cron`、`composio_execute` 到达的成员工具可能未被正确授权或限制。
- **已有修复 PR：** **是，待合并**。

### 高——子 Agent 可能逃逸父级 Shell jail

- **PR：** [#8791](https://github.com/tinyhumansai/openhuman/pull/8791)
- **性质：** 沙箱边界问题。
- **影响：** 子 Agent 的 Shell 执行范围可能大于父 Agent 原本授予的范围。
- **已有修复 PR：** **是，待合并**。

### 中高——账户切换后继续使用旧安全策略

- **PR：** [#8825](https://github.com/tinyhumansai/openhuman/pull/8825)
- **性质：** 多用户权限状态陈旧。
- **影响：** 登录或登出后，Privacy Mode、自主性设置和审批策略可能无法立即生效。
- **已有修复 PR：** **是，待合并**。

### 中高——Local-only 模式下远程附件请求边界不够明确

- **PR：** [#8826](https://github.com/tinyhumansai/openhuman/pull/8826)
- **性质：** 隐私模式执行一致性。
- **影响：** 若各附件读取入口缺乏统一拦截，理论上可能出现不应发生的远程访问。
- **已有修复 PR：** **是，待合并**。

### 中——MCP 工具未按 Agent 工具带隔离

- **PR：** [#8824](https://github.com/tinyhumansai/openhuman/pull/8824)
- **性质：** 多 Agent 工具暴露范围过宽。
- **影响：** Agent 可能获得并非分配给它的 MCP 工具。
- **已有修复 PR：** **是，待合并**。

### 中——定时任务身份与 Agent 归属不一致

- **PR：** [#8794](https://github.com/tinyhumansai/openhuman/pull/8794)
- **性质：** 执行上下文和工作区隔离问题。
- **影响：** 定时任务可能使用错误模型、工具、路由或工作区。
- **已有修复 PR：** **是，待合并**。

### 低至中——Linux Debian 兼容性提示不足

- **PR：** [#8779](https://github.com/tinyhumansai/openhuman/pull/8779)
- **性质：** 文档与兼容性体验问题。
- **影响：** 用户可能在 glibc 版本不满足时遭遇难以理解的 loader 错误。
- **已有修复 PR：** **是，待合并**；该项主要是文档修复，而非运行时缺陷。

---

## 6. 功能请求与路线图信号

### 6.1 改进 Windows 安装器的错误处理与兼容性

- **来源：** [#8819](https://github.com/tinyhumansai/openhuman/issues/8819)
- **可能进入下一版本的方向：**
  - 对 GitHub API 限流返回可读提示及重试建议；
  - 支持 32 位 PowerShell，或在拒绝时明确说明系统要求；
  - 统一清理临时 MSI；
  - 区分网络错误、限流、架构不兼容和下载失败。
- **判断：** **较高概率近期处理。** Issue 集中描述实际安装阻断点，且修复范围相对独立；但当前尚无对应 PR。

### 6.2 Web Chat 对宿主本地模型提供方进行更明确的能力提示

- **来源：** [#8822](https://github.com/tinyhumansai/openhuman/pull/8822)
- **可能进入下一版本的方向：**
  - 在模型选择阶段过滤不可用提供方；
  - 明确区分“仅远程可用的 Chat 提供方”和“仅宿主本地可用的运行时”；
  - 改善多用户配置同步时的模型兼容提示。
- **判断：** **较可能进入下一版本。** PR 已直接覆盖核心行为，剩余可能主要是 UI 提示和配置校验增强。

### 6.3 持续强化隐私模式与工具权限的统一治理

- **关联 PR：**
  - [#8826](https://github.com/tinyhumansai/openhuman/pull/8826)
  - [#8825](https://github.com/tinyhumansai/openhuman/pull/8825)
  - [#8823](https://github.com/tinyhumansai/openhuman/pull/8823)
  - [#8824](https://github.com/tinyhumansai/openhuman/pull/8824)
  - [#8820](https://github.com/tinyhumansai/openhuman/pull/8820)
- **路线图信号：**
  - 权限策略将从入口级判断转向统一的 host security gate；
  - 组合工具、MCP 和子 Agent 都应继承一致的最小权限原则；
  - Privacy Mode 将从配置项转变为可验证的网络与工具执行约束。
- **判断：** **高概率成为下一版本安全主题。** 多个相互关联的 PR 已同时待审，显示这不是单一缺陷，而是近期架构治理方向。

### 6.4 Agent 定时任务与子 Agent 上下文继承继续规范化

- **关联 PR：**
  - [#8794](https://github.com/tinyhumansai/openhuman/pull/8794)
  - [#8791](https://github.com/tinyhumansai/openhuman/pull/8791)
- **可能进入下一版本的方向：**
  - 明确 Agent 身份继承规则；
  - 统一调度、子 Agent 和普通会话的模型、工具、工作区和沙箱策略；
  - 增加拒绝越权 Agent 路由的诊断信息。
- **判断：** **中高概率。** 两项修复均已形成 PR，但需确认是否已完成评审并与安全门改造一起发布。

---

## 7. 用户反馈摘要

今日唯一 Issue 暂无评论，无法从社区讨论中提炼满意点、复现步骤的进一步补充或多人确认情况。可确认的真实痛点来自 [#8819](https://github.com/tinyhumansai/openhuman/issues/8819)：

1. **安装失败不可诊断。** 用户只能看到裸 `403`，无法判断是 GitHub 限流、网络问题、权限问题还是版本查询失败。
2. **旧版 Windows 环境兼容性不足。** 32 位 PowerShell 被直接拒绝，限制了部分存量 Windows 环境的可安装性。
3. **临时文件处理不完整。** MSI 留在 temp 中既可能造成资源遗留，也可能让用户不清楚应从哪里继续或清理。
4. **用户预期是“安装流程可靠且能解释失败原因”。** 当前实现更偏向直接阻断，缺少面向终端用户的恢复建议与状态提示。

除该 Issue 外，今日 PR 主要来自维护者侧的安全与隔离修复，未提供足够的用户评论数据来判断实际采用满意度。

---

## 8. 待处理积压

### 高优先级：Windows 安装器综合问题

- **Issue：** [#8819](https://github.com/tinyhumansai/openhuman/issues/8819)
- **积压状态：** 2026-12-06 创建，2026-12-06 更新；今日仍为 Open，0 评论、0 点赞，无明确修复 PR。
- **风险：** 属于新用户安装阻断问题，并包含 32 位 PowerShell 兼容性和临时文件管理缺陷。
- **建议：** 尽快确认拆分方案，并分别关联错误处理、架构支持与 MSI 生命周期的修复 PR。

### 高优先级：安全与权限类 PR 尚未进入合并状态

- **PR：**
  - [#8820](https://github.com/tinyhumansai/openhuman/pull/8820)
  - [#8825](https://github.com/tinyhumansai/openhuman/pull/8825)
  - [#8823](https://github.com/tinyhumansai/openhuman/pull/8823)
  - [#8824](https://github.com/tinyhumansai/openhuman/pull/8824)
  - [#8826](https://github.com/tinyhumansai/openhuman/pull/8826)
- **积压状态：** 均于 2026-12-07 创建或更新，当前全部待合并。
- **风险：** 这些改动横跨语音、隐私、账户切换、MCP 与组合工具，若缺少统一测试，可能出现策略实现不一致或合并冲突。
- **建议：** 优先进行交叉评审，并以“安全门语义一致、权限继承一致、回归测试覆盖”作为合并标准。

### 中优先级：Agent 调度与子 Agent 沙箱修复等待闭环

- **PR：**
  - [#8794](https://github.com/tinyhumansai/openhuman/pull/8794)
  - [#8791](https://github.com/tinyhumansai/openhuman/pull/8791)
- **积压状态：** 自 2026-12-03 创建，已持续约 4 天，最近更新为 2026-12-06，仍待合并。
- **风险：** 两者均涉及执行身份和沙箱边界，延迟合并意味着相关风险仍可能存在于主分支。
- **建议：** 与统一安全门 PR 联合验证，减少多次修改同一策略构建逻辑造成的冲突。

### 中低优先级：Linux Debian 文档修复

- **PR：** [#8779](https://github.com/tinyhumansai/openhuman/pull/8779)
- **积压状态：** 自 2026-12-01 创建，已持续约 6 天，最近更新为 2026-12-07，仍待合并。
- **风险：** 不直接导致运行时故障，但会持续增加 Linux 用户的安装失败率与支持成本。
- **建议：** 文档变更范围较小，可独立快速审阅合并。

---

## 项目健康度结论

**综合健康度：良好，但交付闭环偏慢。**

- **开发活跃度：高。** 单日 9 个 PR，更新集中在安全、权限、隐私和多 Agent 隔离等核心架构问题。
- **社区讨论度：偏低至中等。** 今日仅 1 条 Issue，且无评论、点赞数据；缺少更广泛的用户反馈。
- **稳定性风险：中等。** 多项潜在权限与沙箱问题已有修复 PR，但尚未合并。
- **安装体验风险：偏高。** Windows 安装器问题尚无对应修复，且涉及三个用户阻断点。
- **发布节奏：偏慢。** 今日没有新版本，近期修复尚未形成可交付版本。  
  **建议下一版本优先纳入：** [#8820](https://github.com/tinyhumansai/openhuman/pull/8820)、[#8823](https://github.com/tinyhumansai/openhuman/pull/8823)、[#8825](https://github.com/tinyhumansai/openhuman/pull/8825)、[#8791](https://github.com/tinyhumansai/openhuman/pull/8791)，并尽快为 [#8819](https://github.com/tinyhumansai/openhuman/issues/8819) 建立修复 PR。

</details>

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*