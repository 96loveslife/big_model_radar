# AI 开源趋势日报 2026-12-01

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-01 15:20 UTC

---

# AI 开源趋势日报｜2026-12-01

## 1. 今日速览

1. **Agent Skills 与智能体工作流成为今日最明显的爆点**：Claude-BugHunter、superpowers、CLI-Anything、stitch-skills 等项目集中上榜，关注点已从“调用模型”转向“如何让模型稳定完成真实任务”。
2. **AI 编程代理开始向基础设施和垂直工具链扩张**：Firecrawl 提供智能体所需的网络知识层，opensre 聚焦 CI/CD 可靠性，AutoClip 则把 AI 延伸到本地化视频生产。
3. **小模型教育与端侧 AI 持续升温**：MiniMind 以“两小时训练 64M 模型”降低 LLM 入门门槛，OpenVINO 继续承接本地推理和部署需求。
4. **RAG 正加速演化为 Agent 的上下文与记忆层**：向量数据库、长期记忆、上下文压缩和代码知识图谱成为主题搜索中最密集的技术板块。
5. **模型层创新开始下沉到系统工程**：主题搜索同时出现嵌入式向量数据库、动态评测、MoE 零停顿推理和低成本 RAG 等方向。

---

## 2. 各维度热门项目

> Trending 项目以“今日新增 stars”反映短期爆发；主题搜索项目以累计 stars 反映社区基础。  
> 一个项目可能同时涉及多个方向，以下优先放入最主要类别。

### 🔧 AI 基础工具

| 项目 | Stars | 一句话说明 |
|---|---:|---|
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 今日 **+617** | 将现有软件封装为 Agent 可调用的 CLI，强调“让所有软件 Agent-Native”，是今日 Agent 工具链基础设施的重要信号。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 总计 **214,240**；今日 **+814** | 面向 AI Agent 的网页抓取、搜索与知识基础设施，既可自托管，也有云端 API。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | 今日 **+165** | 用于优化和部署 AI 推理模型的 C++ 工具包，代表端侧推理与模型部署基础设施的持续需求。 |
| [cursor/plugins](https://github.com/cursor/plugins) | 今日 **+231** | Cursor 官方插件规范和插件集合，反映 AI IDE 正从模型能力竞争转向插件生态竞争。 |
| [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) | 总计 **565** | 提供 OpenAI/Anthropic 兼容接口的多模型网关，提供商转换与智能负载均衡，适合统一企业模型接入层。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 总计 **81,245** | 在工具输出、日志和 RAG 内容进入模型前进行压缩，直接解决 Agent 长上下文成本与延迟问题。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 总计 **124,160** | 通过 Skill 与本地代理缩短编码 Agent 输出、压缩工具结果，体现 Agent 上下文效率优化热潮。 |

### 🤖 AI 智能体 / 工作流

| 项目 | Stars | 一句话说明 |
|---|---:|---|
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 今日 **+1,590** | 面向漏洞发现和外部红队测试的 Claude Code Skill 套件，今日新增 stars 为全榜最高。 |
| [obra/superpowers](https://github.com/obra/superpowers) | 今日 **+1,020** | 将技能、软件开发方法论和 Agent 执行流程结合起来的框架，代表“Agent 工程化方法论”快速升温。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 今日 **+754** | 聚合 Reddit、X、YouTube、HN、Polymarket 与网页数据并生成有依据的近期研究总结，是实时研究型 Skill 的代表。 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 今日 **+316** | 面向 CI/CD 可靠性的开源 Agent，开始把自主执行能力引入软件交付基础设施。 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 总计 **45,663** | 面向可靠、可恢复 Agent 的状态图编排框架，是生产级 Agent 工作流的重要底层组件。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 总计 **267,456** | 强调持续成长和自我扩展的通用 Agent，代表从固定工作流向长期运行型 Agent 演进。 |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | 总计 **41,218** | Rust 编写的终端、Web 和桌面编码 Agent，支持多 Agent、MCP、插件及操作系统沙箱。 |
| [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | 总计 **39,076** | 面向前端和生成式 UI 的 Agent 技术栈，并通过 AG-UI 协议连接智能体与用户界面。 |

### 📦 AI 应用

| 项目 | Stars | 一句话说明 |
|---|---:|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 今日 **+796** | 本地优先的 AI 长视频转短视频工具，集成字幕、封面、文案生成和 MCP Server，垂直应用增长突出。 |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 今日 **+569** | 将 App Store、Google Play 拒审规则、隐私检查和合规期限整理为 AI 编码 Agent 可调用的技能包。 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 今日 **+893** | 为 Claude Code、Codex、Copilot、Cursor 等提供结构化图表设计 Skill，是 AI 生成设计质量的专用工具层。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | 总计 **81,688** | 将文档或主题转换为带原生图形、动画、图表和旁白的 PowerPoint，聚焦高质量办公内容生产。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 总计 **75,589** | LLM 驱动的多市场股票分析系统，整合行情、新闻、决策看板和自动推送。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | 总计 **85,889** | 扫描职位、按简历评分并生成 ATS 简历和面试材料的求职 Agent，展示垂直 Agent 的产品化能力。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 总计 **147,048** | 根据主题或关键词自动生成高清短视频，是成熟 AI 内容工作流的代表。 |

### 🧠 大模型 / 训练

| 项目 | Stars | 一句话说明 |
|---|---:|---|
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 总计 **74,158**；今日 **+696** | 主打“两小时从零训练 64M LLM”，以极低门槛推动模型训练教学、个人实验和端侧探索。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 总计 **169,470** | 覆盖文本、视觉、音频和多模态模型的基础框架，仍是多模态模型开发与部署的重要底座。 |
| [open-compass/opencompass](https://github.com/open-compass/opencompass) | 总计 **7,660** | 支持百种以上数据集的 LLM 评测平台，覆盖推理、代码、长上下文与安全能力。 |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | 总计 **5,825** | 在 Apple Silicon 上构建 mini-vLLM 与 Qwen，聚焦端侧推理系统教学和工程实践。 |
| [SeekingDream/Static-to-Dynamic-LLMEval](https://github.com/SeekingDream/Static-to-Dynamic-LLMEval) | 总计 **492** | 研究如何以动态评测应对基准数据污染，反映模型评测从静态榜单向持续验证演进。 |
| [FonaTech/Project_Chronos](https://github.com/FonaTech/Project_Chronos) | 总计 **209** | 通过前瞻预测和异步 DMA 预取实现零停顿 MoE 推理，聚焦 SSD I/O 与注意力机制优化。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 总计 **109,387** | 以 PyTorch 从零实现类 ChatGPT 模型，是系统学习大模型训练与推理原理的高热度项目。 |

### 🔍 RAG / 知识库

| 项目 | Stars | 一句话说明 |
|---|---:|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 总计 **155,741** | 将代码、文档、SQL Schema 和 PDF 转成可查询知识图谱，无需向量库，强调可解释的图谱式 RAG。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 总计 **121,081** | 捕获、压缩并跨会话注入 Agent 上下文，直接瞄准编码 Agent 的长期记忆痛点。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | 总计 **69,865** | 面向 Agent 的持久化记忆基础设施，RAG、记忆与上下文管理正在加速产品化。 |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | 总计 **43,100** | 面向 AI Agent 的自演化上下文数据库，统一长期记忆、知识 RAG 与技能管理。 |
| [alibaba/zvec](https://github.com/alibaba/zvec) | 总计 **16,311** | 轻量级进程内向量数据库，瞄准本地 AI 应用低延迟、低部署成本的检索需求。 |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | 总计 **13,847** | 主打私有化、轻量存储与快速检索，将 RAG 进一步推向个人设备。 |
| [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) | 总计 **40,858** | 使用推理式、无向量索引的 RAG 路线，直接挑战“所有知识库都必须依赖向量数据库”的既有范式。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 总计 **95,009** | 从 RAG 引擎演进为 Agent-native 数据库和上下文基础设施，覆盖企业级知识处理与检索。 |

---

## 3. 趋势信号分析

今日爆发性关注最集中在 **Agent Skills、Agent Harness 与 AI 编程工具链**。Claude-BugHunter、superpowers、last30days-skill、stitch-skills、diagram-design 同时登榜，说明社区不再只追求“更强模型”，而是转向把模型能力封装成可复用、可组合、可验证的技能。新兴技术栈方面，**Skills + MCP + CLI/Plugin** 首次形成清晰的组合：CLI-Anything 提供软件接口层，Firecrawl 提供知识入口，Cursor 与 stitch-skills 扩展插件协议，opensre 则把 Agent 推向 CI/CD。MiniMind 显示模型训练正在小型化和教学化，OpenVINO、zvec、LEANN 则延续端侧与私有化部署热潮。行业关联上，这一趋势与近期模型厂商强化编码 Agent、工具调用及 Agent 协作能力的方向一致：竞争焦点已从模型参数规模，转向上下文、执行能力、成本效率与可验证交付。

---

## 4. 社区关注热点

- **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)：今日 +1,590 stars**  
  Agent 安全与红队测试成为最热方向之一。其漏洞分类、攻击矩阵和披露报告模式可沉淀为结构化安全知识，值得安全团队及 Agent 开发者重点研究。

- **[superpowers](https://github.com/obra/superpowers)：今日 +1,020 stars**  
  Skill 框架与开发方法论结合，表明社区正在探索如何从“提示词提示”升级为可重复执行的 Agent 工程流程。

- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)：今日 +617 stars**  
  “所有软件 Agent-Native”是极具想象力的基础设施方向；CLI、浏览器和 MCP 可能成为传统软件进入 Agent 生态的重要接口层。

- **[AutoClip](https://github.com/zhouxiaoka/autoclip)：今日 +796 stars**  
  本地优先、零订阅、自动生成字幕与文案，完整体现了垂直 AI 应用从 Demo 走向可用产品。

- **[Agent 记忆与上下文基础设施](https://github.com/mem0ai/mem0)：累计 69,865 stars**  
  `claude-mem`、`mem0`、OpenViking、Headroom、Caveman 同时活跃，说明“减少上下文成本、保留长期记忆、压缩工具输出”已成为独立且增长迅速的技术赛道。

---
*本日报由 [Big Model Radar](https://github.com/96loveslife/big_model_radar) 自动生成。*