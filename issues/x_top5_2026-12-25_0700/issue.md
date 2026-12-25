# X 平台每小时 Top 5 精选 / Hourly Top 5 X Posts

**2026年12月24日 23:17 - 12月25日 00:17 MST（06:17-07:17 UTC）** · Dec 24, 11:17 PM - Dec 25, 12:17 AM MST  
生成时间 / Created: 2026-12-25T07:17:18.466Z  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> ModelScope 开源 Sage-NCP-Preview-9B（Apache-2.0，18 个检查点） · Fortune 500 企业级 AI 智能体落地复盘 · 本地硬件感知榜单 Telperion Capabilities Index · 中国具身智能 2026 洗牌分析 · KOID 与 HUMN 机器人 ETF 结构对比  
> ModelScope Sage-NCP-Preview-9B · Fortune 500 AI Agent Field Notes · Telperion Local AI Leaderboard · China Embodied AI 2026 Shakeout · KOID vs HUMN Robotics ETFs

_统计窗口：2026年12月24日 23:17 - 12月25日 00:17 MST（06:17-07:17 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。投资与 ETF 相关数据标注为原帖引用，仅陈述事实，不构成投资建议。_  
_Window: Dec 24, 11:17 PM - Dec 25, 12:17 AM MST (2026-12-25T06:17:18Z - 2026-12-25T07:17:18Z), strictly selected from original posts in the last 1 hour and deduplicated against prior issues. ETF figures are attributed as cited in the post; facts only, not investment advice._

## 目录 / Contents

1. [ModelScope 开源 Sage-NCP-Preview-9B：基于下一概念预测（NCP）的 18 检查点模型家族 / ModelScope Open-Sources Sage-NCP-Preview-9B: 18-Checkpoint Dense Family Built on NCP](#item_01)
2. [Mark Ajzenstadt 复盘 Fortune 500 企业 AI 智能体落地现状与架构瓶颈 / Field Notes From Fortune 500 AI Agent Builds: Beyond Generic Vector RAG](#item_02)
3. [Telperion Capabilities Index（TCI）上线：覆盖 300+ 模型的硬件感知本地 AI 榜单 / Telperion Capabilities Index (TCI): Hardware-Aware Leaderboard for 300+ Local AI Models](#item_03)
4. [Tech Buzz China：中国具身智能与人形机器人赛道 2026 年或迎泡沫出清与洗牌 / Tech Buzz China: China's Embodied AI Sector Faces a 2026 Shakeout](#item_04)
5. [KOID 与 HUMN 两只美股人形机器人 ETF 的费率、规模与重仓股对比 / Side-by-Side Breakdown of KOID vs HUMN Humanoid Robotics ETFs](#item_05)

---

<a id="item_01"></a>

## 1. ModelScope 开源 Sage-NCP-Preview-9B：基于下一概念预测（NCP）的 18 检查点模型家族

### ModelScope Open-Sources Sage-NCP-Preview-9B: 18-Checkpoint Dense Family Built on NCP

**来源 / Source:** ModelScope (@ModelScope2022) · [原帖 / Original post](https://x.com/ModelScope2022/status/2136350159072330050) · **分类 / Category:** 开源模型 · Agent / 3D / Open-Weight · Agents & 3D

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：ModelScope 官方发布 8.9B 稠密开源模型家族 Sage-NCP-Preview-9B（Apache-2.0 权重与代码），采用 Next Concept Prediction 同时预测下一 token 及后续 4 个 token 的概念表征。共 18 个检查点，涵盖 Base（8K）以及支持 262K 上下文的 Instruct、Agent 和 Blender 5.0 Python 变体。团队自报 Base 均值对比 Qwen3.5-9B-Base：代码 49.97 vs 45.36、数学 71.34 vs 67.46、知识常识 74.76 vs 77.52，在 H200 BF16 测试中解码速度快 1.23–2.60 倍。
- EN: ModelScope announces Sage-NCP-Preview-9B, an Apache-2.0 8.9B dense model family built on Next Concept Prediction (predicting both the next token and a concept representation of the next four tokens). The 18 checkpoints cover Base (8K) plus 262K-context Instruct, Agent, and Blender 5.0 Python variants. Team-reported Base means vs Qwen3.5-9B-Base: Code 49.97 vs 45.36, Math 71.34 vs 67.46, Knowledge 74.76 vs 77.52, with 1.23x–2.60x faster decode on H200 BF16 across 61 workloads.

**为什么重要 / Why it matters**

- 中文：一手官方开源发布，兼顾多步工具调用与 Blender 3D 脚本能力；9B 体量经量化后也具本地部署参考价值（如 RTX 4060），并适合作为 AI 新闻短视频素材。
- EN: Primary-source Apache-2.0 release spanning multi-step agent tool use and Blender 3D scripting; its 9B size is practical for quantized local testing (e.g., RTX 4060) and a crisp AI-news Short.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Mark Ajzenstadt 复盘 Fortune 500 企业 AI 智能体落地现状与架构瓶颈

### Field Notes From Fortune 500 AI Agent Builds: Beyond Generic Vector RAG

**来源 / Source:** Mark Ajzenstadt (@mardehaym) · [原帖 / Original post](https://x.com/mardehaym/status/2136356771535167664) · **分类 / Category:** 企业 AI · 智能体架构 / AI Agents · Architecture

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：本小时 AI 实质讨论度最高的帖子之一（15 收藏、8 赞、8 回复、700 浏览）。作者总结 Fortune 500 AI 项目一线观察：通用向量 RAG 在复杂企业工作流中遭遇瓶颈，能稳定运行的团队正转向基于 AST 代码图与领域知识图的按需检索（JIT）、统一版本化且只读优先的内部 MCP 工具注册中心、面向 7×24 后台智能体的 Docker/gVisor VPC 沙盒与 Temporal/DBOS 检查点，以及自建黄金评测集、Langfuse/ClickHouse 全链路追踪和带预算上限的内部 LLM 网关。
- EN: One of the highest-engagement substantive AI posts this hour (15 bookmarks, 8 likes, 8 replies, 700 views). Summarizes Fortune 500 AI deployment patterns: generic vector RAG stalls on complex workflows, while production teams move to JIT retrieval over AST code and domain knowledge graphs, one versioned read-only-first internal MCP registry, gVisor/Docker VPC sandboxes with Temporal/DBOS checkpoints for 24/7 background agents, and in-house eval suites, Langfuse/ClickHouse traces, and hard-capped LLM gateways.

**为什么重要 / Why it matters**

- 中文：一线工程经验干货，直接揭示生产级 AI 智能体与 MCP 工具链的真正落地难点与设计范式。
- EN: Practitioner-level blueprint for what actually survives enterprise review in production AI agents and MCP pipelines.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Telperion Capabilities Index（TCI）上线：覆盖 300+ 模型的硬件感知本地 AI 榜单

### Telperion Capabilities Index (TCI): Hardware-Aware Leaderboard for 300+ Local AI Models

**来源 / Source:** David Hendrickson (@TeksEdge) · [原帖 / Original post](https://x.com/TeksEdge/status/2136348719867896005) · **分类 / Category:** 本地 AI · 基准评测 / Local AI · Benchmarks

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：作者展示并点评 TelperionAI 推出的交互式榜单 Telperion Capabilities Index（TCI），涵盖 300 多个模型与 5,500 余项评测（支持 GGUF、GSQ-RCO、EXL3 量化）。用户可按自身显存、系统内存、SSD 卸载及目标上下文长度检索最佳本地模型组合，还可指定 MoE 专家、视觉/音频编码器与 KV 缓存的存放位置。据介绍其方法融合 Artificial Analysis 覆盖度与 Epoch ECI 统计校准，并附 17 秒演示视频及一键 Agent 配置提示词。
- EN: Highlights TelperionAI's interactive Telperion Capabilities Index (TCI), spanning 300+ models and 5,500+ evaluations across GGUF, GSQ-RCO, and EXL3 quantizations. Users can input GPU VRAM, system RAM, SSD offloading, and target context length—and assign placement for MoE experts, vision/audio encoders, and KV cache—to find the smartest model that fits their hardware. Notes statistical alignment near Epoch's ECI (0.35-point reported mean difference) and includes a 17s demo video.

**为什么重要 / Why it matters**

- 中文：非常贴合在消费级显卡（如 RTX 4060）上选型本地开源大模型与量化方案，同时也具备不错的短视频可视化演示价值。
- EN: Directly practical for choosing quantized open-weight models on constrained GPU VRAM like an RTX 4060, and visually strong for a YouTube Short.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Tech Buzz China：中国具身智能与人形机器人赛道 2026 年或迎泡沫出清与洗牌

### Tech Buzz China: China's Embodied AI Sector Faces a 2026 Shakeout

**来源 / Source:** Tech Buzz China (@TechBuzzChina) · [原帖 / Original post](https://x.com/TechBuzzChina/status/2136356297628909874) · **分类 / Category:** 具身智能 · 行业观察 / Embodied AI · Robotics

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Tech Buzz China 摘要一篇针对中国具身智能与机器人行业的深度报告称，2026 年行业在真实增长的同时可能迎来泡沫与弱者出清，人形机器人及具身智能初创公司将加速整合。报道指出，仅靠硬件演示里程碑难以拉开差距，真正决定存活率的是 AI 能力成熟度、精密制造与软硬件一体化整合水平。
- EN: Summarizes a new deep-dive arguing China's embodied-AI and robotics sector faces both real growth and a 2026 bubble-and-shakeout phase, driving consolidation among weaker startups. Emphasizes that hardware milestones alone won't separate winners from the pack; AI sophistication, precision manufacturing, and software-hardware integration will decide who survives.

**为什么重要 / Why it matters**

- 中文：为中国人形机器人与具身智能产业提供理性事实背景，有助于跟踪 562500、ROBT、KOID 相关赛道动态（仅陈述事实，不构成投资建议）。
- EN: Measured industry backdrop on China's humanoid robotics cycle—factual context for tracking 562500, ROBT, and KOID (facts only, not investment advice).

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. KOID 与 HUMN 两只美股人形机器人 ETF 的费率、规模与重仓股对比

### Side-by-Side Breakdown of KOID vs HUMN Humanoid Robotics ETFs

**来源 / Source:** mark (@cherryPayment) · [原帖 / Original post](https://x.com/cherryPayment/status/2136355166018510871) · **分类 / Category:** 机器人 ETF · 结构对比 / Robotics ETFs · Facts

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：作者对两只美股机器人 ETF 进行结构拆解（以下数据均为原帖引用）：KraneShares 旗下 KOID 采用接近等权的供应链分散配置，减免后年费率 0.69%，规模约 3.19 亿美元，持仓 50 只、前十大约 25%（列示前五为宇树 2.82%、双环传动 2.74%、柯力传感 2.56%、恒立液压 2.53%、双林股份 2.53%）；Roundhill 旗下主动管理型 HUMN 费率 0.75%、规模约 9,090 万美元，前十大集中度约 55%（列示宇树互换 8.63%、Agility Robotics 8.06%、Harmonic Drive 6.39% 等）。
- EN: Compares two U.S.-listed robotics ETFs (all figures as cited by the author): KraneShares KOID (0.69% fee after waiver, ~$319M AUM, 50 holdings, top 10 ~25%, equal-weighted supply-chain exposure incl. Unitree 2.82%, Zhejiang Shuanghuan 2.74%, Keli Sensing 2.56%, Jiangsu Hengli Hydraulic 2.53%, Shuanglin 2.53%) vs actively managed Roundhill HUMN (0.75% fee, ~$90.9M AUM, top 10 ~55%, incl. Unitree 8.63% via swap, Agility Robotics 8.06%, Harmonic Drive 6.39%).

**为什么重要 / Why it matters**

- 中文：直接涉及用户关注的 KOID ETF，直观对比“供应链分散”与“整机厂集中”两类配置结构（数据来自原帖引用，仅陈述事实，不构成投资建议）。
- EN: Directly examines KOID—one of the user's tracked ETFs—contrasting diversified supply-chain exposure against concentrated humanoid pure-plays (author-cited figures; facts only, not investment advice).

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
