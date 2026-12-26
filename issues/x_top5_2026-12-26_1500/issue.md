# X 每小时 Top 5 精选（2026-12-26 08:15 MST） / X Hourly Top 5 Digest (Dec 26, 2026 · 8:15 AM MST)

**2026年12月26日 · 07:15 MST - 08:15 MST（12月26日 14:15 - 15:15 UTC）** · Dec 26, 2026 · 7:15 AM - 8:15 AM MST (Dec 26, 14:15 - 15:15 UTC)  
生成时间 / Created: 2026-12-26T15:18:49+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 南开与天工发布 REARVIEW 人形机器人记忆 · 波士顿动力称 Atlas 仍做不了多数日常家务 · 中国人形机器人数据采集中心超过 90 个 · 超轻量端侧语音 sanoTTS · Pydantic 发布开源编程智能体 Pax 1.0  
> Nankai and Tien Kung publish REARVIEW humanoid memory · Boston Dynamics says Atlas still cannot do most daily chores · China has more than 90 humanoid data-collection centers · Tiny on-device sanoTTS · Pydantic ships open-source coding agent Pax 1.0

_统计窗口：2026年12月26日 07:15 至 08:15 MST（2026-12-26 14:15 - 15:15 UTC），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接和已报道过的同一事件。_  
_Window: Dec 26, 7:15 AM - 8:15 AM MST (2026-12-26T14:15:10Z - 2026-12-26T15:15:10Z), selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues and stories already covered._

## 目录 / Contents

1. [南开与北京人形创新中心的 REARVIEW：只记住关键事件，实机均分 82.1% / REARVIEW from Nankai and the Beijing humanoid center keeps only key events, with an 82.1% real-robot average](#item_01)
2. [波士顿动力研究负责人称，Atlas 仍做不了多数日常家务 / Boston Dynamics research head says Atlas still cannot do most everyday household tasks](#item_02)
3. [Interact Analysis：中国已有 90 多个人形机器人数据采集中心在运行，另有至少 50 个在建 / Interact Analysis: more than 90 humanoid data-collection centers are operating in China, with at least 50 more under construction](#item_03)
4. [超轻量开源语音 sanoTTS：最小约 2.6 万参数，可在 ESP32-S3 和浏览器里运行 / Tiny open-source sanoTTS: as small as about 26,000 parameters, and able to run on an ESP32-S3 or in a browser](#item_04)
5. [Pydantic 发布开源编程智能体 Pax 1.0，整套智能体按可替换插件来组织 / Pydantic ships Pax 1.0, an open-source coding agent organized as replaceable plugins](#item_05)

---

<a id="item_01"></a>

## 1. 南开与北京人形创新中心的 REARVIEW：只记住关键事件，实机均分 82.1%

### REARVIEW from Nankai and the Beijing humanoid center keeps only key events, with an 82.1% real-robot average

**来源 / Source:** 秀儿哥 (@LiuGuang710820) · [原帖 / Original post](https://x.com/LiuGuang710820/status/2136837167766991278) · **分类 / Category:** 人形机器人 · 记忆 / Humanoid Robots · Memory

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：帖文介绍南开大学与北京人形机器人创新中心的 REARVIEW。作者说，传统世界动作模型把整段历史帧塞进去，延迟很高，线索移出视野或画面重复时容易原地循环。REARVIEW 改用选择性流式记忆，并只前瞻关键瞬间的一帧。帖文称实机均分 82.1%，比 MemoryVLA 高 24.3 分；单卡 RTX 5090 上的阻塞重规划延迟从 1051.7 毫秒降到 369.8 毫秒。煮饭单项完成分从 GR00T N1.7 的 26.7% 升到 82.5%。这些数字来自该帖。
- EN: The post describes REARVIEW, from Nankai University and the Beijing Innovation Center of Humanoid Robotics. The author says older world-action models stuff in the whole history of frames, which is slow, and can loop when a cue leaves view or the scene repeats. REARVIEW instead keeps a selective streaming memory and looks ahead only at the next key moment. The post says the real-robot average is 82.1%, 24.3 points above MemoryVLA, and that blocking replanning latency on one RTX 5090 fell from 1051.7 ms to 369.8 ms. On the rice-cooking task, the completion score rose from 26.7% for GR00T N1.7 to 82.5%. Those figures are as stated in the post.

**为什么重要 / Why it matters**

- 中文：长程家务里，人形机器人容易忘记做到哪一步。这篇给出了记忆方法和实机数字，和具身智能进展直接相关。
- EN: On long household tasks, a humanoid can forget which step it already did. This post gives a memory method and real-robot numbers, which is directly relevant to embodied AI.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 波士顿动力研究负责人称，Atlas 仍做不了多数日常家务

### Boston Dynamics research head says Atlas still cannot do most everyday household tasks

**来源 / Source:** Furkan Gözükara (@FurkanGozukara) · [原帖 / Original post](https://x.com/FurkanGozukara/status/2136834607857500267) · **分类 / Category:** 人形机器人 · 能力边界 / Humanoid Robots · Capability Limits

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：帖文援引波士顿动力机器人研究负责人 Scott Kuindersma 的说法：Atlas 仍做不了多数日常任务，例如早上穿衣服，或倒一杯咖啡并端着在屋里走动。帖文附有一段约 26 秒的视频。这是对能力边界的表述，不是新的产品发布。
- EN: The post quotes Boston Dynamics robotics research head Scott Kuindersma saying Atlas still cannot do most daily tasks, such as putting on clothes in the morning, or pouring a cup of coffee and walking around the house with it. The post includes a video of about 26 seconds. It is a statement about current limits, not a new product launch.

**为什么重要 / Why it matters**

- 中文：来自波士顿动力研究负责人的能力边界判断，有助于区分演示动作和真正的日常操作，也是观察人形机器人落地进度的事实背景。不构成投资建议。
- EN: A capability limit stated by Boston Dynamics' research head helps separate demo moves from everyday manipulation, and is factual context on how far humanoids have gotten. It is not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Interact Analysis：中国已有 90 多个人形机器人数据采集中心在运行，另有至少 50 个在建

### Interact Analysis: more than 90 humanoid data-collection centers are operating in China, with at least 50 more under construction

**来源 / Source:** RFAChinese (@RFAChinese) · [原帖 / Original post](https://x.com/RFAChinese/status/2136841389690257475) · **分类 / Category:** 人形机器人 · 数据 / Humanoid Robots · Data

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：帖文援引咨询公司 Interact Analysis 的统计：中国各地已有 90 余个人形机器人数据采集中心投入运行，至少还有 50 个场所正在建设。帖文把这和政府支持、替换退休工人的需求联系起来，并引用一种说法：学游泳不能只看视频，必须下水。数字来自该帖转述的咨询统计。
- EN: The post cites consultancy Interact Analysis: more than 90 humanoid-robot data-collection centers are already operating across China, and at least 50 more sites are under construction. The post links this to government support and the need to replace retiring workers, and quotes a comparison that learning to swim takes getting in the water, not only watching video. The counts are as the post reports them from the consultancy.

**为什么重要 / Why it matters**

- 中文：数据采集中心的数量是具身智能训练供给的一项产业事实，和用户关注的机器人产业链背景相关。仅作资讯，不构成投资建议。
- EN: The number of data-collection centers is an industry fact about the supply of embodied-AI training data, and is context for the robotics chain the user follows. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 超轻量开源语音 sanoTTS：最小约 2.6 万参数，可在 ESP32-S3 和浏览器里运行

### Tiny open-source sanoTTS: as small as about 26,000 parameters, and able to run on an ESP32-S3 or in a browser

**来源 / Source:** Nathan AI Lab ｜ AI Agent 实战 (@KOF97AI) · [原帖 / Original post](https://x.com/KOF97AI/status/2136828879063118204) · **分类 / Category:** AI 语音 · 端侧 / AI Voice · On-device

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：帖文介绍超轻量开源语音合成 sanoTTS。作者称，Koel Labs 12 月 25 日公开的英文 TTS 发音控制排行榜里，sanoTTS Nano 在单词重音切换专项排第 2（17 个系统）。同系列在 Hugging Face Open TTS Leaderboard 的 CPU 流式首包延迟排第一，中位 2.1 毫秒。作者核对仓库后说，参数量从约 2.6 万到约 227 万，覆盖约 50 种语言，可在约 3 美元的 ESP32-S3 或浏览器 WebAssembly 中实时输出 24 kHz 语音。授权并不统一：Python 核心运行时是 MIT，模型仓库整体为 GPL-3.0，部分音色另有限制，例如泰语音色为禁止商用的 CC-BY-NC-SA-3.0。
- EN: The post covers the tiny open-source speech synthesizer sanoTTS. The author says that on Koel Labs' English TTS pronunciation-control leaderboard published Dec 25, sanoTTS Nano ranked second of 17 systems on word-stress switching. The same family ranked first for CPU streaming first-packet latency on the Hugging Face Open TTS Leaderboard, with a median of 2.1 ms. After checking the model repo, the author says parameter counts run from about 26,000 to about 2.27 million, coverage is about 50 languages, and it can speak 24 kHz audio in real time on a roughly $3 ESP32-S3 board or in browser WebAssembly. Licenses are not uniform: the Python runtime is MIT, the model repo as a whole is GPL-3.0, and some voices have extra limits, such as the Thai voice under non-commercial CC-BY-NC-SA-3.0.

**为什么重要 / Why it matters**

- 中文：很小的端侧语音模型如果能离线跑在单片机上，对语音工具和本地播报有参考价值；帖文也提醒商用前要逐个核对音色授权。
- EN: A very small on-device voice model that can run offline on a microcontroller is relevant to voice tools and local narration. The post also warns that each voice license should be checked before commercial use.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Pydantic 发布开源编程智能体 Pax 1.0，整套智能体按可替换插件来组织

### Pydantic ships Pax 1.0, an open-source coding agent organized as replaceable plugins

**来源 / Source:** Jack (@Jack2g0) · [原帖 / Original post](https://x.com/Jack2g0/status/2136832678183760014) · **分类 / Category:** AI 智能体 · 编程 / AI Agents · Coding

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：帖文称，Pydantic 发布开源编程智能体 Pax 1.0，基于 Pydantic AI 和 Pydantic AI Harness 1.0，可用 `uvx pydantic-ai-pax` 在终端启动。帖文说，它可以在会话中途编写并热加载新的斜杠命令，在内部运行自己的 Pydantic AI 智能体，接续已有的 Claude Code 会话，并在 diff 上留下逐行评审意见。它带有 100 多项可组合能力，支持多家模型以及已有的 Copilot、Codex 或 Claude Code 订阅，并支持 Modal、E2B、Daytona、Kubernetes 等十个远程沙箱。这些功能描述来自该帖。
- EN: The post says Pydantic shipped Pax 1.0, an open-source coding agent built on Pydantic AI and Pydantic AI Harness 1.0, started from the terminal with `uvx pydantic-ai-pax`. It says Pax can write and hot-reload a new slash command mid-session, run a user's own Pydantic AI agent inside it, continue an existing Claude Code session, and leave line-by-line review notes on diffs. It ships with more than 100 composable capabilities, works with major model providers and existing Copilot, Codex, or Claude Code subscriptions, and supports ten remote sandboxes including Modal, E2B, Daytona, and Kubernetes. Those feature claims are as stated in the post.

**为什么重要 / Why it matters**

- 中文：这是一个可扩展的开源编程智能体发布，和 AI 智能体、开发者工具相关，也可对照现有的 Claude Code 与 Codex 工作流。
- EN: It is a release of an extensible open-source coding agent, relevant to AI agents and developer tools, and a point of comparison with Claude Code and Codex workflows.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
