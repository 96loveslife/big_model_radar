# AI 开源趋势日报 2026-11-29

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-29 06:43 UTC

---

# AI 开源趋势日报

**日期：2026-11-29**  
**数据范围：GitHub 今日 Trending 榜单 + 7 天内活跃的 AI 主题项目**

> **筛选口径：**仅保留与 AI、机器学习、LLM、Agent、RAG、模型训练/推理明确相关的项目。Trending 榜单中的 `nginx`、`Ghost-Downloader-3` 等通用基础设施或工具已略过。  
> **数据说明：**Trending 项目使用“今日新增 stars”；主题搜索项目以累计 stars 为主，未提供当日增量。分类以项目最主要用途为准，同一项目可能兼具其他属性。

---

## 1. 今日速览

1. **Agent Skills 正成为最突出的爆发点。** Trending 前列出现多个面向 Claude Code、Codex、Cursor 等工具的技能包，涵盖漏洞挖掘、联网研究、合规检查和图表设计，显示竞争焦点正从“聊天模型”转向可复用、标准化的工作流能力。
2. **Agent 开始向软件工程全生命周期渗透。** `superpowers`、`CLI-Anything` 与 `opensre` 分别覆盖开发方法、软件操作接口和 CI/CD 可靠性，开发者工具正在从单点助手演变为端到端执行平台。
3. **上下文基础设施需求持续升温。** `firecrawl` 今日新增 **717 stars**；热门主题榜中，知识图谱、长期记忆、上下文压缩和向量检索项目同时活跃，表明“如何稳定地为 Agent 供给上下文”仍是核心痛点。
4. **轻量化与可自托管产品继续获得高关注。** `minimind` 今日新增 **395 stars**，`open-webui`、`Ollama`、`AnythingLLM`、Cognee 等累计关注度均处于高位，本地优先、隐私可控正成为重要产品路线。
5. **AI 视频创作完成从 Demo 到产品化落地。** `autoclip` 今日新增 **513 stars**，集成字幕、封面、文案生成及 MCP 服务，表明垂直内容生产工具仍是低成本传播和社区增长的重要方向。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具

| 项目 | Stars | 说明 |
|---|---:|---|
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | **212,462 累计；今日 +717** | 为 Agent 提供搜索、爬取和 550+ 数据源访问能力，是当前 Agent 外部信息获取与知识采集层的重要基础设施。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | **今日 +113** | 面向 AI 推理优化与部署的开源工具包，在端侧推理和硬件适配场景中具有持续关注度。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | **72,651 累计；今日 +395** | 主打“两小时从零训练 64M LLM”，以极低门槛推动大模型训练教学和轻量实验。 |
| [0xPlaygrounds/rig](https://github.com/0xPlaygrounds/rig) | **9,308 累计** | 使用 Rust 构建模块化、可扩展 LLM 应用的框架，反映 AI 应用后端向高性能系统语言迁移的趋势。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | **7,652 累计** | 覆盖知识、推理、编程、科学、长上下文和安全等能力的 LLM 评测平台，是模型选型与能力验证的重要基础工具。 |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | **565 累计** | 提供统一、多模型兼容的 LLM API 网关，包含负载均衡与供应商转换，降低多模型接入和运维复杂度。 |
| [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) | **13,455 累计** | Java 生态中的 LLM 应用开发库，支持工具调用、MCP、Agent 与 RAG，面向企业 JVM 栈集成。 |

### 🤖 AI 智能体／工作流

| 项目 | Stars | 说明 |
|---|---:|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | **266,834 累计** | 可随用户需求持续成长的个人智能体，累计 stars 在本批项目中居首，反映通用个人 Agent 的长期热度。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | **115,722 累计** | 为 Agent 提供跨 Twitter、Reddit、YouTube、Bilibili、小红书等平台的读取与搜索能力，是互联网访问工具层的代表。 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | **今日 +1,367** | 今日 Trending 增长最快的 AI 项目，提供 85 个安全技能和 681 种报告模式，将 AI 编码助手延伸至外部红队与漏洞研究。 |
| [obra/superpowers](https://github.com/obra/superpowers) | **今日 +819** | 面向智能体的技能框架与软件开发方法论，强调将编码过程组织为可复用、可验证的工作流。 |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | **今日 +561** | 目标是将任意软件改造成 Agent-Native 操作接口，代表“CLI 作为 Agent 工具协议”的基础设施方向。 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | **今日 +272** | 面向 CI/CD 可靠性的开源 Agent，尝试把自动化执行深入到软件交付和故障治理环节。 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | **41,222 累计** | Rust 编写的多终端编码 Agent，支持多 Agent 协作、MCP、插件、沙箱和会话审计，工程化特征突出。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | **85,420 累计** | 覆盖职位发现、简历定制、面试准备和申请跟踪的本地优先求职 Agent，垂直工作流闭环特征明显。 |

### 📦 AI 应用

| 项目 | Stars | 说明 |
|---|---:|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | **今日 +513** | 本地优先的 AI 长视频转短视频工具，集成字幕、封面、文案和 MCP，是今日垂直 AI 应用中的代表。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | **81,022 累计** | 将文档或主题转换为带原生形状、动画、图表和旁白的 PowerPoint，瞄准高价值办公自动化场景。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | **75,227 累计** | LLM 驱动的多市场股票分析系统，覆盖行情、新闻、决策看板和自动推送，是金融垂直 Agent 的热门项目。 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | **今日 +908** | 面向 AI 编码 Agent 的应用商店合规知识库与提交前检查工具，覆盖隐私、审核拒绝和监管期限。 |
| [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book) | **60,188 累计** | 开源的 AI Agent 原理与工程实践教材，兼具系统性学习资料和配套代码。 |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | **47,450 累计** | 隐私优先、自托管的知识工作空间，强调人类与多个 Agent 在同一环境中协作。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | **39,237 累计** | 个人交易 Agent，将投资研究流程产品化，代表“自然语言驱动专业决策”的应用方向。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | **81,022 累计** | 除通用生成外，还强调数据图表、模板继承及原生 Office 元素，避免简单 HTML 幻灯片式输出。 |

### 🧠 大模型／训练

| 项目 | Stars | 说明 |
|---|---:|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | **72,651 累计；今日 +395** | 以极小参数规模和短训练周期完成从零训练，是“小模型教育化、低门槛实验化”趋势的代表。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | **169,340 累计** | 覆盖文本、视觉、音频和多模态模型的基础框架，仍是模型训练、推理与适配的底层依赖。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | **109,228 累计** | 通过 PyTorch 逐步实现类 ChatGPT LLM，持续反映开发者理解模型内部机制和动手训练的高需求。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | **105,722 累计** | 通用深度学习与 GPU 加速框架，是训练、微调和研究型 AI 生态的核心基础设施。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | **201,813 累计** | 成熟的全栈机器学习框架，在生产部署、移动端和端侧推理中仍具广泛基础。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | **5,818 累计** | 面向 Apple Silicon 的系统级 LLM 推理实践，通过构建小型 vLLM + Qwen 展示服务化原理。 |
| [acon96/home-llm](https://github.com/acon96/home-llm) | **1,505 累计** | 将本地 LLM 与 Home Assistant 集成，体现小模型进入真实家庭设备控制场景的方向。 |
| [EgoAlpha/prompt-in-context-learning](https://github.com/EgoAlpha/prompt-in-context-learning) | **2,252 累计** | 系统整理上下文学习与提示工程资源，代表模型使用侧对效果控制和提示能力优化的持续关注。 |

### 🔍 RAG／知识库

| 项目 | Stars | 说明 |
|---|---:|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | **154,699 累计** | 将代码、文档、SQL Schema、配置和 PDF 转为可查询知识图谱，以本地 AST 解析替代单纯向量检索。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | **150,124 累计** | 面向 Agent 工程的应用开发平台，同时是 RAG、工具调用和模型编排的重要基础框架。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | **94,882 累计** | 从 RAG 引擎演化为 Agent-native 上下文基础设施，强调复杂文档处理与 Agent 知识服务。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | **81,095 累计** | 压缩工具输出、日志、文件及 RAG 片段，降低 Agent token 消耗，直击长上下文成本问题。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | **69,607 累计** | 面向生产环境的 Agent 持久记忆层，解决跨会话上下文延续和长期个性化问题。 |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | **68,743 累计** | 本地优先的一体化知识库与 Agent 工作区，强调数据所有权和隐私。 |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | **53,056 累计** | 面向 LLM 的文档处理和检索增强平台，是构建知识型 Agent 的主流底层组件。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | **42,991 累计** | 尝试统一 Agent Memory、知识 RAG 和技能，推动上下文数据库成为智能体核心组件。 |

---

## 3. 趋势信号分析

今日最明显的爆发性方向是 **Agent Skills 与编码代理工作流**：`Claude-BugHunter` 今日新增 1,367 stars，`superpowers` 新增 819，`app-store-compliance` 新增 908。多个独立项目同时采用“技能库 + slash command + 编码 Agent 兼容”格式，说明 Agent Skills 正在形成类似插件生态的标准化分发层。新兴技术栈方面，`CLI-Anything` 把任意软件 CLI 化，`opensre` 将 Agent 引入 CI/CD，呈现从辅助编程到操作软件和交付系统的纵深扩张。上下文层也出现新分化：`graphify` 走知识图谱路线，`headroom` 聚焦 token 压缩，`OpenViking` 统一记忆、RAG 与技能。近期大模型能力持续商品化并未削弱开源热度，开发者关注点已从模型参数竞赛转向技能封装、工具连接、成本控制和可审计执行。

---

## 4. 社区关注热点

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)：今日新增 1,367 stars**  
  安全技能包成为今日增长最快的 AI 项目，值得安全团队关注其漏洞分类、红队流程和报告模式能否直接用于实际审计。

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)：今日新增 717 stars**  
  搜索、爬取和 550+ 数据源统一接入已成为 Agent 获取实时信息的关键基础设施，也是构建研究型 Agent 的基础组件。

- **[obra/superpowers](https://github.com/obra/superpowers) 与 [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)**  
  前者关注可复用技能与开发方法论，后者关注所有软件的 Agent 原生化；二者共同指向“模型能力通过标准接口和流程封装成生产力”。

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)：今日新增 513 stars**  
  本地优先、订阅替代、MCP 接入和完整短视频工作流，使该项目成为垂直 AI 产品化的典型样本。

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)、[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) 与 [mem0ai/mem0](https://github.com/mem0ai/mem0)**  
  分别代表结构化知识图谱、上下文压缩和持久记忆三条技术路线，值得开发者重点评估其与现有 Agent 栈的集成价值。

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*