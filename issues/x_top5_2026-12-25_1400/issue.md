# X 平台每小时 Top 5 精选 / Hourly Top 5 X Posts

**2026年12月25日 06:17 - 07:17 MST（13:17-14:17 UTC）** · Dec 25, 6:17 AM - 7:17 AM MST  
生成时间 / Created: 2026-12-25T14:17:36.197Z  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 蚂蚁百灵开源多模态 MoE 模型 Ling-3.3-flash · 牛津研究者开源全模态感知框架 Omni-Agent · llama.cpp 本地完整语音智能体方案 · 宇树 G1-D 汽配工厂实测细节核查 · 编程智能体上下文精简工具 LeanCTX  
> Ant Ling open-weight Ling-3.3-flash MoE · Omni-Agent multimodal harness · Local voice agent stack in llama.cpp · Unitree G1-D factory deployment reality check · LeanCTX for AI coding agents

_统计窗口：2026年12月25日 06:17 - 07:17 MST（13:17-14:17 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 25, 6:17 AM - 7:17 AM MST (2026-12-25T13:17:07Z - 2026-12-25T14:17:36Z), strictly selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [蚂蚁百灵发布 MIT 协议开源多模态 MoE 模型 Ling-3.3-flash / Ant Ling releases Ling-3.3-flash, an MIT-licensed open-weight multimodal MoE](#item_01)
2. [牛津 OATML 研究者开源 Omni-Agent：无需训练让任意大模型感知全模态文件 / Oxford OATML researcher open-sources Omni-Agent for training-free any-modality LLM perception](#item_02)
3. [llama.cpp 完整本地语音智能体技术栈：Transcribe 2 + Realtime1-Mini + Phonon 31M / Full local voice agent stack running end-to-end in llama.cpp](#item_03)
4. [宇树 G1-D 人形机器人进驻汽车内饰供应商产线：披露细节核查 / Reality check on Unitree's G1-D humanoid loading parts at a car-interior supplier](#item_04)
5. [免费本地工具 LeanCTX：帮 Claude Code、Cursor 与 Codex 按需读取代码上下文 / LeanCTX cuts wasted file reads for Claude Code, Cursor, and Codex](#item_05)

---

<a id="item_01"></a>

## 1. 蚂蚁百灵发布 MIT 协议开源多模态 MoE 模型 Ling-3.3-flash

### Ant Ling releases Ling-3.3-flash, an MIT-licensed open-weight multimodal MoE

**来源 / Source:** Aran Komatsuzaki (@arankomatsuzaki) · [原帖 / Original post](https://x.com/arankomatsuzaki/status/2136461624244687336) · **分类 / Category:** 开源权重 · 多模态大模型 / Open-Weight Models · Multimodal AI

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：AI 研究者 Aran Komatsuzaki 分享了蚂蚁百灵发布的开源多模态 MoE 模型 Ling-3.3-flash（MIT 协议）：总参数 560B、激活参数 25B，支持 100 万上下文及文本、图像与视频输入；在 Artificial Analysis 综合指数达 41 分（领先 DeepSeek V4.1 Flash 1214 与 GLM 5.4），并在 Terminal-Bench 4.1 与 AutomationBench-AA 上超越 Opus 5.5。
- EN: AI researcher Aran Komatsuzaki highlighted Ant Ling's release of Ling-3.3-flash, an MIT-licensed open-weight multimodal MoE with 560B total / 25B active parameters, 1M context, and text, image, and video input—scoring 41 on the AA Intelligence Index (ahead of DeepSeek V4.1 Flash 1214 and GLM 5.4) and beating Opus 5.5 on Terminal-Bench 4.1 and AutomationBench-AA.

**为什么重要 / Why it matters**

- 中文：兼具原生视频理解、超长上下文与强势智能体基准表现的 MIT 开源模型，值得在 AI 新闻播报与多模态工作流中重点关注。
- EN: A major MIT-licensed open-weight release combining native video input with strong agentic benchmark results, directly relevant to AI news coverage and multimodal workflows.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 牛津 OATML 研究者开源 Omni-Agent：无需训练让任意大模型感知全模态文件

### Oxford OATML researcher open-sources Omni-Agent for training-free any-modality LLM perception

**来源 / Source:** Scofield Hao Fei (@ScottNLP) · [原帖 / Original post](https://x.com/ScottNLP/status/2136453713908605048) · **分类 / Category:** AI 智能体 · 开源研究 / AI Agents · Open-Source Research

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：牛津 OATML 研究者 Scofield Hao Fei 开源了多模态智能体框架 Omni-Agent，通过 Sense 读取原始信号、音频、视频、3D、医学影像与卫星数据，并由 Mind 在多智能体意见分歧时重新验证文件；无需微调即可在 10 个主流大模型上将高难度感知任务平均提升 10.1 分，支持 CLI、网页、Python 以及 Claude Code、Codex 和 Cursor。
- EN: Oxford OATML researcher Scofield Hao Fei open-sourced Omni-Agent, a training-free harness where Sense inspects raw signals, audio, video, 3D, medical volumes, and satellite files and Mind re-verifies answers when agents disagree—boosting hard-task perception by 10.1 points on average across 10 LLMs, with CLI, web, Python, Claude Code, Codex, and Cursor support.

**为什么重要 / Why it matters**

- 中文：来自一线研究者的一手开源发布，展示了无需重训模型即可扩展 AI 智能体音频与视频理解能力的新思路。
- EN: Primary-source open-source release showing how agent harnesses can expand existing LLMs to audio, video, and raw sensor files without retraining.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. llama.cpp 完整本地语音智能体技术栈：Transcribe 2 + Realtime1-Mini + Phonon 31M

### Full local voice agent stack running end-to-end in llama.cpp

**来源 / Source:** Lukas Wesemann (@lukasletsgo) · [原帖 / Original post](https://x.com/lukasletsgo/status/2136461965711331616) · **分类 / Category:** AI 语音工具 · 本地部署 / AI Voice Tools · Local Inference

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：本地 AI 开发者 Lukas Wesemann 梳理了现已全部可在 llama.cpp 中运行的端到端本地语音智能体组合：语音转文字采用 Cohere Transcribe 2（Apache 2.0，2B 为 4.00 GiB、450M Nano 仅 0.85 GiB），核心对话采用 Fish Audio Realtime1-Mini（35B-A3B 音频直入，Q4_K_M 占 19.14 GiB），语音合成采用 Gradium Phonon 31M（Apache 2.0，仅 22.4 MB，英文无克隆）。
- EN: Local AI builder Lukas Wesemann mapped out a full on-device voice agent pipeline running in llama.cpp: Cohere Transcribe 2 (Apache 2.0 STT, 0.85–4.00 GiB), Fish Audio Realtime1-Mini (35B-A3B direct audio-in, 19.14 GiB at Q4_K_M), and Gradium Phonon 31M (Apache 2.0, 22.4 MB English TTS).

**为什么重要 / Why it matters**

- 中文：为在本地电脑搭建离线语音识别与配音流水线提供了清晰的参数与显存参考，贴合 AI 音频与短视频制作需求。
- EN: Gives a concrete, size-checked blueprint for running offline speech-to-text and TTS components in llama.cpp for local AI voice and video narration workflows.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 宇树 G1-D 人形机器人进驻汽车内饰供应商产线：披露细节核查

### Reality check on Unitree's G1-D humanoid loading parts at a car-interior supplier

**来源 / Source:** The Displacement Papers (@bry1050) · [原帖 / Original post](https://x.com/bry1050/status/2136465285674623209) · **分类 / Category:** 人形机器人 · 产业追踪 / Humanoid Robotics · Industry Context

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：人形机器人专栏作者 The Displacement Papers 指出，宇树称其 G1-D 人形机器人已在一家汽车内饰供应商产线执行上下料作业，但相关报道未披露客户名称、部署台数、任务成功率及测试工位数量，仅表示精度、速度与使用寿命“基本满足”所测工位需求。
- EN: Humanoid robotics writer The Displacement Papers noted that while Unitree says its G1-D humanoid is loading and unloading parts at a car-interior supplier, reports omit customer name, robot count, success rate, and station count, stating only that accuracy, speed, and service life 'basically meet' tested station needs.

**为什么重要 / Why it matters**

- 中文：去伪存真地拆解头部人形机器人厂商的工厂落地披露口径，为跟踪机器人产业与相关 ETF（562500 / ROBT / KOID）提供冷静的事实背景。
- EN: Separates verifiable factory deployment details from headline hype—useful factual context when tracking humanoid robotics leaders and ETFs like 562500, ROBT, and KOID.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 免费本地工具 LeanCTX：帮 Claude Code、Cursor 与 Codex 按需读取代码上下文

### LeanCTX cuts wasted file reads for Claude Code, Cursor, and Codex

**来源 / Source:** Blum (@Blum_OG) · [原帖 / Original post](https://x.com/Blum_OG/status/2136458034301857866) · **分类 / Category:** AI 编程智能体 · 开发工具 / AI Coding Agents · Dev Tools

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Blum 介绍了免费本地工具 LeanCTX，旨在解决 AI 编程智能体为查 10 行代码而通读 770 行整文件的问题；它先向 Claude Code、Cursor 或 Codex 返回函数列表，再仅发送任务所需的代码行区间（如第 117 至 126 行）和终端输出。
- EN: Blum highlighted LeanCTX, a free local tool that stops AI coding agents like Claude Code, Cursor, and Codex from reading entire 770-line files just to inspect 10 lines—sending the function list first and opening only the exact line range (such as lines 117–126) and terminal output needed.

**为什么重要 / Why it matters**

- 中文：直击编程智能体 Token 消耗与上下文噪声痛点，适合日常用智能体开发工具与自动化脚本时参考。
- EN: Directly addresses token bloat and context noise in daily AI coding agent workflows when building automation scripts or X API tools.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
