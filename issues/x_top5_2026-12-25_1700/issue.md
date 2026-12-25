# X 平台每小时 Top 5 精选 / Hourly Top 5 X Posts

**2026年12月25日 09:21 - 10:21 MST（16:21-17:21 UTC）** · Dec 25, 9:21 AM - 10:21 AM MST  
生成时间 / Created: 2026-12-25T17:21:45.526Z  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 英伟达开源三层隔离电脑操作代理 NOCA · Rust 重写 ffmpeg-skill 5.0 赋能 AI 短视频剪辑 · Mistral 5 Lite 26GB 本地离线跑出 85.4% GPQA · AI 机器人百亿美元估值提速至 2-3 年 · 物理 AI 真正瓶颈在于真实部署数据飞轮  
> NVIDIA open-sources 3-tier isolated computer-use agent NOCA · Rust ffmpeg-skill 5.0 for AI Shorts workflows · Mistral 5 Lite 26GB offline hits 85.4% GPQA · AI robotics $10B timelines compress to 2-3 years · Physical AI's closed-loop deployment data bottleneck

_统计窗口：2026年12月25日 09:21 - 10:21 MST（16:21-17:21 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 25, 9:21 AM - 10:21 AM MST (2026-12-25T16:21:45Z - 2026-12-25T17:21:45Z), strictly selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [英伟达以 Apache 2.0 协议悄悄开源电脑操作智能体 NVIDIA/NOCA，主打三层隔离与原生 MCP / NVIDIA quietly open-sources NOCA (NVIDIA Open Computer Agent) under Apache 2.0 with 3-tier isolation and native MCP](#item_01)
2. [开源工具 ffmpeg-skill 5.0 发布：单 Rust 二进制赋予 AI 智能体人脸追踪竖屏与本地字幕能力 / Open-source ffmpeg-skill 5.0 (Rust) gives AI agents face-tracking vertical Shorts framing and local Whisper captions](#item_02)
3. [Mistral 5 Lite（26GB + 视觉）在 Mac 本地完全离线跑出 85 tok/s 与 85.4% GPQA Diamond 成绩 / Mistral 5 Lite (26 GB + vision) hits 85.4% on GPQA Diamond at 85 tok/s completely offline on a Mac](#item_03)
4. [数据对比：新一代 AI 机器人公司仅用 2–3 年达到百亿美元估值，远快于传统机器人龙头 / AI-native robotics startups reach $10B valuations in 2–3 years vs. 12–16 years for earlier robotics leaders](#item_04)
5. [Karl Mehta 援引 Sergey Levine 观点：物理 AI 的真正壁垒是真实部署硬件的闭环数据飞轮 / Sergey Levine's physical AI bottleneck: deployed hardware collecting closed-loop real-world data beats flashy demos](#item_05)

---

<a id="item_01"></a>

## 1. 英伟达以 Apache 2.0 协议悄悄开源电脑操作智能体 NVIDIA/NOCA，主打三层隔离与原生 MCP

### NVIDIA quietly open-sources NOCA (NVIDIA Open Computer Agent) under Apache 2.0 with 3-tier isolation and native MCP

**来源 / Source:** Archive (@ArchiveExplorer) · [原帖 / Original post](https://x.com/ArchiveExplorer/status/2136509064670511418) · **分类 / Category:** AI 智能体 · 开源工具 / AI Agents · Open Source

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：开发者 Archive 拆解了英伟达在 GitHub 上以 Apache 2.0 协议开源的电脑操作智能体 NVIDIA/NOCA。它采用“假设失配”三层隔离架构（操作主机、Docker OpenShell 智能体沙箱、隔离目标机），确保浏览器 Cookie、SSH 密钥与密码管理器完全不可接触，同时原生内置 MCP（noca mcp add）并支持接入 Claude、GPT 或本地模型。
- EN: Archive broke down NVIDIA/NOCA (NVIDIA Open Computer Agent), quietly open-sourced on GitHub under Apache 2.0. Built on a strict 3-tier 'Assume Misalignment' split (Operator Host, Docker OpenShell Agent Sandbox, and isolated Target Machine), it keeps credentials off-limits while shipping native MCP support (noca mcp add) for frontier or local models.

**为什么重要 / Why it matters**

- 中文：为 AI 智能体开发者提供了一套可直接落地的安全隔离范式，让电脑操作型智能体与 MCP 工具链能在不暴露宿主凭据的前提下运行。
- EN: Gives AI agent builders a practical, Apache 2.0 credential-isolated architecture for running computer-use agents safely with MCP.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 开源工具 ffmpeg-skill 5.0 发布：单 Rust 二进制赋予 AI 智能体人脸追踪竖屏与本地字幕能力

### Open-source ffmpeg-skill 5.0 (Rust) gives AI agents face-tracking vertical Shorts framing and local Whisper captions

**来源 / Source:** shogo kajiyama (@kebura_P) · [原帖 / Original post](https://x.com/kebura_P/status/2136500227331002556) · **分类 / Category:** AI 视频制作 · 智能体技能 / AI Video · Agent Skills

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：作者 shogo kajiyama 发布 MIT 开源的 ffmpeg-skill 5.0，将原本 41 个 Python 脚本重写为单个 Rust 程序，适配 Claude Code、Cursor 与 Codex。它支持单次编码完成剪去停顿、人脸追踪竖屏裁切、本地 Whisper 语音识别加字幕与响度标准化：65 秒 1080p 视频全套处理耗时从 83.3 秒降至 17.3 秒，并大幅减少模型 Token 消耗，全程本地离线无需 API 密钥。
- EN: Creator shogo kajiyama released MIT-licensed ffmpeg-skill 5.0, rewriting 41 Python scripts into one Rust binary for Claude Code, Cursor, and Codex. It combines face-tracking vertical framing, local Whisper transcription/captions, pause removal, and loudness normalization in a single encode — cutting a 65s 1080p workflow from 83.3s to 17.3s with no API keys or uploads.

**为什么重要 / Why it matters**

- 中文：高度契合 AI 新闻视频与 YouTube Shorts 自动化制作需求，让编程智能体一句话即可在本地高速完成竖屏构图、去停顿和加字幕。
- EN: Directly accelerates making AI news videos and YouTube Shorts with coding agents — automating vertical framing, filler removal, and local captions on-device.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Mistral 5 Lite（26GB + 视觉）在 Mac 本地完全离线跑出 85 tok/s 与 85.4% GPQA Diamond 成绩

### Mistral 5 Lite (26 GB + vision) hits 85.4% on GPQA Diamond at 85 tok/s completely offline on a Mac

**来源 / Source:** Zeke (@zekeatra) · [原帖 / Original post](https://x.com/zekeatra/status/2136502826373456165) · **分类 / Category:** 开放权重模型 · 本地推理 / Open-Weight Models · Local AI

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：本地 AI 评测者 Zeke 在 64GB 内存的 MacBook Pro M5 Pro 上通过 OXIL v0.2.12 实测新版 Mistral 5 Lite（26.0 GB 主体加 1.6 GB 视觉编码器，较原先 44 GB 缩减 41%）。该模型在完全离线、零云端请求的环境下达到最高 85 tokens/s 的生成速度，并在 198 道博士级科学推理题 GPQA Diamond 中取得 85.4%（169/198）的得分。
- EN: Local AI tester Zeke benchmarked the new Mistral 5 Lite build (26.0 GB plus a 1.6 GB vision encoder, down 41% from 44 GB) running 100% offline via OXIL v0.2.12 on a 64 GB M5 Pro MacBook Pro. It reached up to 85 tok/s with zero cloud API calls and scored 85.4% (169/198) on GPQA Diamond plus 60/60 on a multimodal, coding, and agent suite.

**为什么重要 / Why it matters**

- 中文：直观展示了多模态开放权重模型向消费级本地硬件压缩的速度，为搭建隐私安全、零 API 成本的本地 AI 工作流提供重要参考。
- EN: Shows how quickly open-weight multimodal models are compressing into local hardware — practical signal for private, zero-API-cost AI workflows.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 数据对比：新一代 AI 机器人公司仅用 2–3 年达到百亿美元估值，远快于传统机器人龙头

### AI-native robotics startups reach $10B valuations in 2–3 years vs. 12–16 years for earlier robotics leaders

**来源 / Source:** AUTONOMOUS (@autonomousevent) · [原帖 / Original post](https://x.com/autonomousevent/status/2136499808538128629) · **分类 / Category:** 具身智能 · 机器人投融资 / Embodied AI · Robotics Market

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：机器人行业媒体 AUTONOMOUS 对比了两代机器人企业达到 100 亿美元估值所需的时间：新一代 AI 机器人公司明显提速，Physical Intelligence 约用 2 年、Skild AI 用 2.5 年、Figure 用 3 年；而上一代标杆企业 Intuitive Surgical 用了 12 年，Zipline 约 13 年，Symbotic 则用了 16 年。
- EN: Robotics media brand AUTONOMOUS compared how long robotics companies took to reach a $10B valuation: AI-native startups Physical Intelligence (~2 years), Skild AI (2.5 years), and Figure (3 years) scaled far faster than earlier leaders Intuitive Surgical (12 years), Zipline (~13 years), and Symbotic (16 years).

**为什么重要 / Why it matters**

- 中文：用清晰事实展示了资本向具身智能与人形机器人赛道的加速聚集，为跟踪机器人板块以及 562500、ROBT、KOID 等 ETF 提供估值周期背景。
- EN: Crisp factual benchmark of how capital timelines have compressed in embodied AI and humanoids — useful context when tracking robotics names and ETFs like 562500, ROBT, and KOID.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Karl Mehta 援引 Sergey Levine 观点：物理 AI 的真正壁垒是真实部署硬件的闭环数据飞轮

### Sergey Levine's physical AI bottleneck: deployed hardware collecting closed-loop real-world data beats flashy demos

**来源 / Source:** Karl Mehta (@karlmehta) · [原帖 / Original post](https://x.com/karlmehta/status/2136501944428728804) · **分类 / Category:** 物理 AI · 机器人商业化 / Physical AI · Robotics Thesis

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：连续创业者、前 Menlo Ventures 投资人 Karl Mehta 指出，Sergey Levine 点破了物理 AI 的核心瓶颈：仿真只能带你接近目标，真正能滚雪球形成持久护城河的，是已部署硬件在真实场景中持续采集结果数据的闭环飞轮。他建议评估机器人投资时穿透炫酷演示，重点追问哪类工业流程能在第一天就付费支撑这一数据飞轮。
- EN: Founder and former Menlo Ventures VC Karl Mehta highlighted Sergey Levine's argument that simulation only gets physical AI close — the durable moat is deployed hardware collecting real-world outcome data in a closed loop. He urged boards and investors evaluating robotics to look past flashy demos and ask which industrial workflow pays on day one to fund that data flywheel.

**为什么重要 / Why it matters**

- 中文：在跟踪人形机器人公司与 562500、ROBT、KOID 等机器人 ETF 时，提供了一个区分商业化落地能力与演示噱头的务实分析框架。
- EN: Sharp analytical lens for separating real-world commercial robotics traction from demo hype when monitoring humanoid and robotics investments (562500, ROBT, KOID).

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
