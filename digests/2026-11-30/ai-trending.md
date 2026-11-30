# AI 开源趋势日报 2026-11-30

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-30 07:25 UTC

---

# AI 开源趋势日报

**数据日期：2026-11-30**  
**数据范围：GitHub Trending 今日榜单 + AI 主题搜索近 7 天活跃项目**  
> 说明：Trending 中的“今日新增”是实时增量；“⭐0”表示抓取时未返回历史总 Stars。主题搜索数据中的 Stars 为抓取时累计值，两类口径不可直接横向比较。

---

## 1. 今日速览

1. **Agent Skills 正成为今日最强热点**：Claude-BugHunter、superpowers、Google Stitch Skills、last30days-skill 等集中登榜，开发者关注点正从“调用模型”转向“可复用、可组合、可审计的智能体能力包”。
2. **软件 Agent 化继续扩张**：CLI-Anything、Cursor Plugins、Firecrawl 分别切入工具封装、插件生态和 Agent 数据基础设施，显示 AI 正从独立聊天框渗透到整个软件工具链。
3. **轻量模型与端侧 AI 升温**：MiniMind 今日新增 353 Stars，OpenVINO、Ollama、tiny-llm 等共同指向低成本训练、边缘部署和本地推理需求。
4. **垂直应用仍在快速产品化**：AutoClip 以本地优先的 AI 视频剪辑获得 557 Stars；求职、PPT、交易、教学等 Agent 应用也形成较成熟的开源供给。
5. **上下文基础设施成为长期主线**：主题搜索中，向量数据库、RAG 引擎、Agent Memory、代码知识图谱和上下文压缩项目密集出现，竞争重点正从模型能力转向上下文质量与成本控制。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具

| 项目 | Stars | 今日关注点 |
|---|---:|---|
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | ⭐0（今日 **+622**） | 将任意软件封装成 Agent 可调用的 CLI 接口，试图建立跨软件的 Agent-Native 工具体系；今日热度和工程影响力突出。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐213,190（今日 **+655**） | 为 Agent 提供搜索、网页抓取和 550+ 数据源访问能力，是当前 Web Agent 基础设施中的代表性项目。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | ⭐0（今日 **+101**） | 面向 AI 推理优化的开源工具包，在本地部署、硬件适配和边缘 AI 场景具有重要基础价值。 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐188,569 | 简化本地大模型运行与分发，覆盖主流开源及新型模型，是端侧 AI 开发者最常用的基础工具之一。 |
| [cursor/plugins](https://github.com/cursor/plugins) | ⭐0（今日 **+175**） | 发布 Cursor 插件规范及官方插件，反映代码编辑器正快速演进为可扩展的 Agent 运行平台。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐81,174 | 在工具输出、日志和 RAG 内容进入模型前进行压缩，主打降低 Coding Agent 的 Token 消耗。 |
| [zilliztech/claude-context](https://github.com/zilliztech/claude-context) | ⭐12,746 | 为 Claude Code 提供代码库搜索 MCP，解决大型仓库上下文获取效率问题。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | ⭐7,656 | 覆盖多模型、多数据集和多能力维度的 LLM 评测平台，是模型选型与上线验证的重要基础工具。 |

### 🤖 AI 智能体 / 工作流

| 项目 | Stars | 今日关注点 |
|---|---:|---|
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | ⭐0（今日 **+1,221**） | 提供 85 个安全审计技能、16 个斜杠命令及覆盖 24 类漏洞的攻击矩阵，是今日增量最高的 AI 项目。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐267,094 | 以“随用户成长”为核心定位的通用个人 Agent，兼具工具使用、记忆和自主任务执行能力。 |
| [obra/superpowers](https://github.com/obra/superpowers) | ⭐0（今日 **+826**） | 将 Agent Skills 与软件开发方法论结合，代表编码 Agent 从临时提示词向规范化工程流程演进。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | ⭐0（今日 **+552**） | 可跨 Reddit、X、YouTube、HN、Polymarket 等来源进行近期研究并生成有依据的综合摘要。 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | ⭐0（今日 **+332**） | 面向 Stitch MCP 的 Agent Skills 库，并强调与 Claude Code、Cursor、Gemini CLI 等工具兼容。 |
| [HKUDS/nanobot](https://github.com/HKUDS/nanobot) | ⭐50,452 | 轻量级个人 Agent，适合本地化、自托管和定制化部署。 |
| [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | ⭐48,143 | 支持任务规划、工具调用、记忆、自进化及多模型、多智能体协作的个人 Agent Harness。 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | ⭐41,218 | Rust 编写的 Coding Agent，支持多 Agent、MCP、插件和 OS 沙箱，突出安全与可审计执行。 |

### 📦 AI 应用

| 项目 | Stars | 今日关注点 |
|---|---:|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | ⭐0（今日 **+557**） | 本地优先的 AI 长视频转短视频工具，覆盖字幕、封面、发布文案及 MCP 服务。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐81,283 | 将文档或主题转换为可编辑的原生 PowerPoint，包含动画、图表、旁白和模板支持。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐85,593 | 覆盖职位发现、简历定制、面试准备和申请跟踪的本地化求职 Agent。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐75,403 | 结合实时行情、新闻、决策看板与自动推送的 LLM 多市场分析系统。 |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | ⭐64,391 | 强调长期个性化与持续辅导，展示了教育 Agent 从一次性问答走向连续学习陪伴。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐124,158 | 面向金融研究的多智能体协作框架，是垂直 Agent 研究与决策自动化的代表。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐146,684 | 根据主题或关键词自动生成高清短视频，展示了生成式 AI 与内容流水线的成熟结合。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐159,841 | 支持 Ollama 与 OpenAI API 的用户友好 AI 工作台，是本地模型生态的重要交互入口。 |

### 🧠 大模型 / 训练

| 项目 | Stars | 今日关注点 |
|---|---:|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐73,227（今日 **+353**） | 宣称两小时从零训练 64M LLM，以极低门槛展示完整训练流程，今日重新进入热榜。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐169,404 | 覆盖文本、视觉、音频和多模态模型的基础框架，仍是多模型生态的重要底层依赖。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐109,314 | 通过 PyTorch 从零实现类 ChatGPT LLM，适合开发者系统理解模型训练和推理机制。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐201,858 | 通用机器学习框架，覆盖训练、推理与生产部署，是成熟 AI 工程生态的代表。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | ⭐105,766 | 研究与产业应用最广泛深度学习框架之一，持续支撑模型训练和推理创新。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | ⭐5,822 | 面向 Apple Silicon 构建 tiny-vLLM 与 Qwen，聚焦小模型推理系统教学和工程实践。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | ⭐9,316 | Rust 语言的模块化、可扩展 LLM 应用框架，补充了 Python 生态之外的 Agent 开发路径。 |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | ⭐565 | 提供 OpenAI/Anthropic 兼容端点、多模型转换和负载均衡，是统一模型网关方向的轻量实现。 |

### 🔍 RAG / 知识库

| 项目 | Stars | 今日关注点 |
|---|---:|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐155,118 | 将代码、文档、数据库 Schema 和 PDF 转换为可查询知识图谱，并提供 Agent Skill 入口。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | ⭐43,044 | 统一 Agent Memory、知识 RAG 与 Skills，瞄准自演化上下文数据库。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | ⭐40,847 | 采用无向量、基于推理的文档索引路线，代表 RAG 检索架构的差异化探索。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | ⭐33,733 | 面向 Agent 长期记忆的知识与记忆平台，强调以较低模型成本保存持久上下文。 |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | ⭐53,080 | 成熟的数据处理与 LLM 应用平台，是构建 Agent 和 RAG 系统的常用基础层。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐94,922 | 从 RAG 引擎扩展为 Agent-native 数据库，强调文档解析、检索与上下文基础设施。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐120,717 | 捕获并压缩 Agent 会话内容，在后续会话中注入相关上下文，跨多种 Coding Agent 兼容。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐69,656 | 可嵌入应用和 Agent 的持久记忆层，解决跨会话上下文连续性与长期个性化问题。 |

---

## 3. 趋势信号分析

今日热榜最明显的爆发性方向是 **Agent Skills 与软件工程方法论**：Claude-BugHunter 单日新增 1,221 Stars，superpowers、last30days-skill、Stitch Skills 均进入榜单，说明社区正将过去零散的提示词、工具调用和最佳实践封装为标准化、可移植能力包。CLI-Anything、Cursor Plugins 与 Firecrawl 同时升温，表明竞争焦点进一步转向“让现有软件可被 Agent 操作”，工具调用协议、插件生态和数据接入层成为新基础设施。

技术栈方面，**Rust、Dart、TypeScript 与 Shell 并存**：Rust 项目强调沙箱、安全和并发，Dart 项目探索手机端 Agent 遥控，TypeScript 则主导插件、UI 和工作流层，显示 Agent 正快速进入传统工程生态。**端侧小模型**同样升温，MiniMind 以 64M 参数和两小时训练形成传播点，结合 Ollama、OpenVINO 与 tiny-llm，反映开发者对低成本、可私有化模型的需求持续增强。虽然榜单未直接呈现新基础模型发布，但近期开放模型密集迭代正推动适配、评测、压缩、推理和 Agent 封装成为主要增长方向。

---

## 4. 社区关注热点

- **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)：AI 安全技能标准化**  
  今日新增 1,221 Stars，说明安全审计、漏洞模式和红队流程正成为 Agent Skill 的高价值场景。

- **[superpowers](https://github.com/obra/superpowers) 与 [stitch-skills](https://github.com/google-labs-code/stitch-skills)：跨工具 Agent Skills 生态**  
  Skill 包开始摆脱对单一模型的绑定，更强调开放标准、跨 IDE 兼容和工作流复用。

- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)：传统软件的 Agent 化改造**  
  今日新增 622 Stars。若其封装模式可泛化，将显著降低 Agent 集成非 AI 软件的门槛。

- **[MiniMind](https://github.com/jingyaogong/minimind) + [OpenVINO](https://github.com/openvinotoolkit/openvino)：小型模型与端侧推理**  
  一端降低模型训练门槛，另一端强化部署优化，“小模型可训练、可本地运行”正在形成完整链路。

- **[OpenViking](https://github.com/volcengine/OpenViking)、[mem0](https://github.com/mem0ai/mem0) 与 [graphify](https://github.com/Graphify-Labs/graphify)：Agent 上下文层**  
  市场关注点正从模型参数规模转向长期记忆、知识组织、检索质量和跨会话连续性。

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*