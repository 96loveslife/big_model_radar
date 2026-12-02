# AI 开源趋势日报 2026-12-03

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-02 20:59 UTC

---

# AI 开源趋势日报｜2026-12-03

## 1. 今日速览

今日 AI 开源热点明显集中在 **Agent Skills、编码智能体基础设施与可复用开发工作流**：Claude-BugHunter、superpowers、CLI-Anything、stitch-skills 等项目集中登顶，体现出开发者正从“直接调用模型”转向“给智能体装配技能、工具、规范与安全护栏”。  
Web 数据基础设施同步升温，Firecrawl 今日新增 **842 stars**，而 Agent Memory、Context Database、Vectorless RAG 等项目显示上下文工程正成为新的基础设施主线。  
应用层则保持垂直化与本地化趋势，AutoClip 以本地优先的 AI 视频剪辑获得 **793 stars**，OpenVINO 代表模型推理部署持续受到关注。  
此外，Graphify、OpenViking、LEANN、PageIndex 等项目表明 RAG 正从“向量检索范式”向知识图谱、长期记忆和低存储成本方案演进。

---

## 2. 各维度热门项目

> stars 数据依据题目提供的 Trending 今日增量及主题搜索总量整理；主题搜索项目未提供今日增量，以下以“总量”表示。

### 🔧 AI 基础工具

| 项目 | Stars | 说明 |
|---|---:|---|
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 今日 **+578** | 将任意软件封装为可供智能体调用的 CLI，强调“Agent-Native”软件接口，是今日最明确的智能体工具标准化项目之一。 |
| [cursor/plugins](https://github.com/cursor/plugins) | 今日 **+232** | Cursor 官方插件规范与插件集合，为编码智能体扩展工具、上下文和团队工作流提供基础协议层。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | **215,281**；今日 **+842** | 面向智能体的网页抓取、结构化提取和搜索基础设施，使 Agent 能稳定获取实时 Web 上下文。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | 今日 **+157** | 跨平台 AI 推理优化与部署工具包，代表模型从开发环境进入 CPU、GPU、边缘设备的生产部署趋势。 |
| [ollama/ollama](https://github.com/ollama/ollama) | **188,879** | 简化本地大模型安装与运行，是本地推理、个人智能体和隐私优先 AI 应用的底层工具。 |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | **565** | 提供兼容主流接口的模型网关，支持多供应商转换和智能负载均衡，适合统一管理模型调用。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | **81,383** | 在工具输出、日志和 RAG 片段进入模型前进行压缩，直接优化编码智能体的上下文成本与 token 消耗。 |

### 🤖 AI 智能体／工作流

| 项目 | Stars | 说明 |
|---|---:|---|
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 今日 **+1,593** | 面向漏洞挖掘和外部红队工作的 Claude Code 技能包，以大规模规则、命令和攻击矩阵推动“AI 安全审计智能体”落地。 |
| [obra/superpowers](https://github.com/obra/superpowers) | 今日 **+975** | 面向软件开发的智能体技能框架与工程方法论，强调把最佳实践封装成 Agent 可调用的能力。 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 今日 **+399** | 为 Stitch MCP Server 设计的 Agent Skills 库，并遵循开放标准，折射出跨工具技能互操作趋势。 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 今日 **+303** | 面向 CI/CD 可靠性的开源智能体，代表 Agent 从通用任务执行进入软件生产运维链路。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | **267,776** | 可持续成长和扩展的个人智能体，突出长期运行、技能积累与自我增强能力。 |
| [Codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | **41,215** | 支持终端、Web、桌面端的 Rust 编码智能体，提供多智能体、MCP、插件和沙箱能力。 |
| [langgenius/dify](https://github.com/langgenius/dify) | **162,302** | 面向生产环境的 Agent 工作流、RAG 与模型工具平台，可云端或自托管部署。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | **122,585** | 通用浏览器智能体基础设施，是 Web 操作自动化和多步研究任务的重要底座。 |

### 📦 AI 应用

| 项目 | Stars | 说明 |
|---|---:|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 今日 **+793** | 本地优先的 AI 长视频转短视频工具，覆盖字幕、封面和发布文案生成，直接对标商业剪辑产品。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 今日 **+691** | 跨 Reddit、X、YouTube、HN、Polymarket 和 Web 的近期研究智能体，将多源信息整理为可追溯摘要。 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 今日 **+807** | 为 Claude Code、Codex、Copilot、Cursor 等生成编辑级图表的技能包，展示了垂直设计 Agent 的新方向。 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 今日 **+395** | 面向移动应用上架合规的检查手册与预提交守卫，并提供面向编码 Agent 的技能实现。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | **147,276** | 通过大模型与自动化工作流将主题或关键词一键生成高清短视频。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | **124,424** | 面向金融研究的多智能体系统，展示了专业领域角色化协作的发展方向。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | **75,717** | 结合多市场行情、实时新闻和 LLM 分析的股票智能系统，并支持定时运行与自动推送。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | **86,162** | 覆盖职位搜索、简历定制和申请跟踪的求职智能体，可在本地 AI CLI 中运行。 |

### 🧠 大模型／训练

| 项目 | Stars | 说明 |
|---|---:|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | **74,760**；今日 **+557** | 强调以低成本、短时间从零训练 64M 小模型，兼具教学价值与本地端侧实验价值。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | **109,467** | 以 PyTorch 逐步实现 ChatGPT 类 LLM，是理解模型训练和推理栈的高热度学习项目。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | **169,539** | 覆盖文本、视觉、音频和多模态模型的基础框架，仍是开源模型开发的核心入口。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | **7,661** | 面向多厂商模型的综合评测平台，覆盖知识、推理、编码、长上下文和安全等能力。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | **5,831** | 面向 Apple Silicon 的小型 LLM 推理系统教学项目，涉及 vLLM 与 Qwen 等工程实践。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | **201,981** | 通用机器学习框架，为模型训练、推理及多模态应用提供长期稳定的生态基础。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | **105,919** | 主流深度学习与模型训练框架，在研究、端侧部署和生成式模型生态中持续占据核心位置。 |

### 🔍 RAG／知识库

| 项目 | Stars | 说明 |
|---|---:|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | **156,266** | 将代码、文档、SQL Schema 和 PDF 转换为可解释知识图谱，并提供面向主流编码 Agent 的技能。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | **95,065** | 从 RAG 引擎演进为 Agent-native 数据库，将文档处理、检索和上下文基础设施结合。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | **69,953** | 面向生产环境的 Agent 持久化记忆层，为跨会话上下文提供基础设施。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | **43,150** | 统一 Agent Memory、知识 RAG 与 Skills 的自演化上下文数据库，代表上下文平台化趋势。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | **40,870** | 以推理型、Vectorless RAG 构建文档索引，探索不依赖传统向量数据库的检索路线。 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | **33,808** | 面向智能体的长期记忆平台，通过知识图谱化数据组织持久上下文。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | **13,853** | 强调本地隐私和最高 **97% 存储节省** 的 RAG 方案，聚焦轻量级个人设备部署。 |
| [lancedb/lancedb](https://github.com/lancedb/lancedb) | **12,027** | 面向多模态 AI 的嵌入式检索库，强调开发者体验与低运维成本。 |

---

## 3. 趋势信号分析

今日热榜最显著的爆发点是 **Agent Skills 与编码智能体工程化**。Claude-BugHunter 单日新增 1,593 stars，superpowers、CLI-Anything、stitch-skills、diagram-design 和 last30days-skill 同时出现，说明社区关注点已由通用聊天界面转向可复用技能包、工具封装、任务规范和安全工作流。Firecrawl 今日新增 842 stars，则表明 Web 抓取与知识供给仍是智能体扩展外部能力的关键瓶颈。技术栈上，Graphify 的确定性 AST 解析、PageIndex 的 Vectorless RAG、OpenViking 的上下文数据库首次形成较完整的新路线：知识图谱化、长期记忆与结构化上下文正在替代单纯“文档切块＋向量检索”。本地小模型训练、低成本推理和本地优先应用也持续升温。结合近期行业对 Agent Skills 开放标准、可组合工具协议以及低成本上下文工程的关注，本轮热点并非单纯模型发布驱动，而是围绕模型之上的技能、记忆、安全与执行基础设施加速成熟。

---

## 4. 社区关注热点

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)**：今日新增 **1,593 stars**，是 AI 编程安全、漏洞审计与红队 Agent 融合的高热代表。
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)**：今日新增 **842 stars**；实时网页数据、结构化提取和 Agent 搜索基础设施需求继续快速增长。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)**：用可解释知识图谱替代黑盒向量检索，适合代码库理解和复杂 RAG 场景，值得重点跟踪。
- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)**：今日新增 **793 stars**；“本地优先＋无订阅＋MCP”体现垂直 AI 产品向可控、可集成方向演进。
- **[volcengine/OpenViking](https://github.com/volcengine/OpenViking)**：将记忆、知识 RAG 和 Skills 统一到上下文数据库，可能成为 Agent 上下文基础设施的重要新兴范式。

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*