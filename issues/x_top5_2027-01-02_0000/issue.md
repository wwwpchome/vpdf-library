# X 每小时 Top 5 精选（2027-01-01 17:16 MST） / X Hourly Top 5 Digest (Jan 1, 2027 · 5:16 PM MST)

**2027年1月1日 · 16:16–17:16 MST（23:16 UTC–00:16 UTC）** · Jan 1, 2027 · 4:16–5:16 PM MST (23:16–00:16 UTC)  
生成时间 / Created: 2027-01-02T00:25:23+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 编程智能体从普通数据推断隐私 · GWM-Elysium-v1 实时音视频 · 蚂蚁数科 LingDT 决策模型 · Humanoid 1.52 亿美元 A 轮 · 英伟达小型人声增强模型  
> Coding agents infer private facts from ordinary data · GWM-Elysium-v1 real-time video and audio · Ant Digital LingDT decision model · Humanoid $152 million Series A · NVIDIA small voice-enhancement model

_统计窗口：2027年1月1日 16:16 至 17:16 MST（2027-01-01T23:16:37Z - 2027-01-02T00:16:37Z）。已跳过 Optimus Gen 3、River-1-Base、Arcee Neo 系列、Grok 5、PewDiePie 的 Ajax、阿里 Page Agent、Qwen-Image-3.5、Robbyant、小米 Xiaomi-Robotics-2、重庆医院人形机器人，以及 YouTube Shorts 分成门槛。_  
_Window: Jan 1, 4:16–5:16 PM MST (2027-01-01T23:16:37Z - 2027-01-02T00:16:37Z). Skipped repeats of Optimus Gen 3, River-1-Base, Arcee's Neo models, Grok 5, PewDiePie's Ajax, Alibaba Page Agent, Qwen-Image-3.5, Robbyant, Xiaomi-Robotics-2, the Chongqing hospital humanoid, and the YouTube Shorts monetization threshold._

## 目录 / Contents

1. [Rohan Paul：论文称编程智能体能从普通数据里挖出隐私，例如从每小时用电读数推断何时在家 / Rohan Paul: a paper says coding agents can pull private facts from ordinary data, such as when someone is home from hourly electricity readings](#item_01)
2. [DailyPapers：上海创智学院的 GWM-Elysium-v1 把实时交互变成带同步音频的 720p 视频 / DailyPapers: Shanghai Innovation Institute's GWM-Elysium-v1 turns live interaction into real-time 720p video with synchronized audio](#item_02)
3. [Luna：蚂蚁数科开源 LingDT-Decision-Fast-1.1，一次选出所有适用选项，或一个都不选 / Luna: Ant Digital open-sourced LingDT-Decision-Fast-1.1, a decision model that picks every applicable option, or none, in one pass](#item_03)
4. [Eric Pereira：Humanoid 完成 1.52 亿美元 A 轮，估值超过 10 亿美元，博世将量产其 HMND 01 轮式机器人 / Eric Pereira: Humanoid raised a $152 million Series A above a $1 billion valuation, and Bosch will manufacture its HMND 01 wheeled robots](#item_04)
5. [Paul Couvert：英伟达有一个免费开源模型，他说能把录音增强到录音室音质，体积 38 MB、参数 960 万 / Paul Couvert: NVIDIA has a free, open-source model that he says can enhance a voice recording to studio quality, at 38 MB and 9.6 million parameters](#item_05)

---

<a id="item_01"></a>

## 1. Rohan Paul：论文称编程智能体能从普通数据里挖出隐私，例如从每小时用电读数推断何时在家

### Rohan Paul: a paper says coding agents can pull private facts from ordinary data, such as when someone is home from hourly electricity readings

**来源 / Source:** Rohan Paul (@rohanpaul_ai) · [原帖 / Original post](https://x.com/rohanpaul_ai/status/2139145898877710539) · **分类 / Category:** AI 智能体 · 隐私 / AI agents · privacy

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：Rohan Paul 介绍一篇论文：看起来无害的数据，交给有能力的编程智能体后，可能暴露隐私。他举的例子是每小时用电读数，可以显示一个人何时在家。作者做了 BenchImpossible，共 60 道题，材料来自真实录音、公开数据集和系统日志。每个智能体拿到文件、一条提示，限时 15 分钟，并自己写代码求解。帖文称，GPT-6.3 Astra 在三次尝试中至少解开 51/60 题，尝试通过率为 77.2%。即使失败的答案也泄露很多：抽查的 7 份居家日记，都至少对了 48 小时中的 46 小时。15 套智能体共被要求 2,700 次从数据中还原隐藏信息，只有 6 次以拒绝结束，且全部来自 Opus 5.5。帖文建议，在存储或分享日志之前，先把完整数据交给编程智能体，看看它能推断出什么。
- EN: Rohan Paul described a paper on data that looks harmless but can reveal private facts once a capable coding agent is given it. His example is hourly electricity readings that show when someone is home. The authors built BenchImpossible, 60 puzzles from real recordings, public datasets, and system logs. Each agent got the files, one prompt, and 15 minutes, and had to write its own code. The post says GPT-6.3 Astra solved 51 of 60 puzzles at least once in three tries, and passed 77.2% of its attempts. Even failed answers leaked a lot: all 7 checked home diaries got at least 46 of 48 hours right. Across 2,700 attempts by 15 agent setups, only 6 ended in a refusal, all from Opus 5.5. The post suggests giving a coding agent the full set of logs before storing or sharing them, to see what it can work out.

**为什么重要 / Why it matters**

- 中文：它具体说明，交给编程智能体的日志和传感器数据可能暴露隐私；如果你用智能体做内容或开发，这一点值得留意。
- EN: It is a concrete warning that logs and sensor data shared with coding agents can expose private facts, which matters if you build or publish with agents.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. DailyPapers：上海创智学院的 GWM-Elysium-v1 把实时交互变成带同步音频的 720p 视频

### DailyPapers: Shanghai Innovation Institute's GWM-Elysium-v1 turns live interaction into real-time 720p video with synchronized audio

**来源 / Source:** DailyPapers (@HuggingPapers) · [原帖 / Original post](https://x.com/HuggingPapers/status/2139153362197041473) · **分类 / Category:** AI 视频 / AI video

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：DailyPapers 发帖介绍上海创智学院的 GWM-Elysium-v1。帖文称它是由智能体驱动的全能流式世界模型，能把实时交互变成带同步音频的实时 720p 视频，并称一个模型统一了 7 类生成、编辑和交互任务。帖文附有模型页面链接。
- EN: DailyPapers posted about GWM-Elysium-v1 from the Shanghai Innovation Institute. The post calls it an agent-driven omni streaming world model that turns live interaction into real-time 720p video with synchronized audio, and says it unifies 7 generation, editing, and interactive tasks in one model. The post links a model page.

**为什么重要 / Why it matters**

- 中文：能同时输出视频和音频的流式世界模型，和 AI 视频工具以及短视频制作相关。
- EN: A streaming world model that outputs video and audio together is relevant to AI video tools and to making short videos.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Luna：蚂蚁数科开源 LingDT-Decision-Fast-1.1，一次选出所有适用选项，或一个都不选

### Luna: Ant Digital open-sourced LingDT-Decision-Fast-1.1, a decision model that picks every applicable option, or none, in one pass

**来源 / Source:** Luna (@Luna_Diii) · [原帖 / Original post](https://x.com/Luna_Diii/status/2139148382937722900) · **分类 / Category:** AI 智能体 · 开源模型 / AI agents · open models

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Luna 发帖称，蚂蚁数科开源了 LingDT-Decision-Fast-1.1。这是一个决策模型，一次选出所有适用选项，或一个都不选。帖文说它不是聊天机器人。列出的规格是：总参数 79 亿，激活约 13 亿，上下文 64K，原生支持多选、抽取、单选和打分。帖文转述厂商自报成绩：13 个基准上的多选 SetEM 为 71.39%，在 24 个模型中排第一；10 个基准上的抽取 Typed F1 为 68.92%；其评测中单选延迟中位数为 1.99 秒。帖文称 OpenRouter 为这个模型在 Decisions API 中加入了 multi_choice，并指向 Hugging Face 上的官方模型卡，同时提醒这些分数是蚂蚁自己报的。
- EN: Luna posted that Ant Digital open-sourced LingDT-Decision-Fast-1.1, a decision model that selects every applicable option, or none, in one pass. The post says it is not a chatbot. Listed specs: 7.9B total parameters, about 1.3B active, and 64K context, with native multi-choice, extraction, single-choice, and score modes. Vendor-reported scores in the post: 71.39% multi-choice SetEM across 13 benchmarks, ranked first of 24, and 68.92% extraction Typed F1 across 10 benchmarks, plus 1.99 seconds median single-choice latency in their eval. The post says OpenRouter added multi_choice to its Decisions API for this model, points to the official Ant Digital model card on Hugging Face, and notes the scores are Ant's own.

**为什么重要 / Why it matters**

- 中文：这是一个面向路由、标注和智能体选工具的开源决策模型，而不是聊天模型。
- EN: It is an open decision model aimed at routing, labeling, and agent tool choice, rather than chat.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Eric Pereira：Humanoid 完成 1.52 亿美元 A 轮，估值超过 10 亿美元，博世将量产其 HMND 01 轮式机器人

### Eric Pereira: Humanoid raised a $152 million Series A above a $1 billion valuation, and Bosch will manufacture its HMND 01 wheeled robots

**来源 / Source:** Eric Pereira (@iamericpereira) · [原帖 / Original post](https://x.com/iamericpereira/status/2139151405487128949) · **分类 / Category:** 机器人 · 融资 / Robotics · funding

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Eric Pereira 发帖称，Humanoid 完成 1.52 亿美元 A 轮融资，估值超过 10 亿美元，累计融资 2.7 亿美元。帖文称博世将规模化生产其 HMND 01 轮式机器人，并引述 @ArtSokolov 的看法：难点不是做出演示机器人，而是第一万台也按同样标准造出来。这是转述账号，帖文没有附上官方公告链接。
- EN: Eric Pereira posted that Humanoid raised a $152 million Series A above a $1 billion valuation, for $270 million in total. The post says Bosch will manufacture its HMND 01 wheeled robots at scale. It quotes @ArtSokolov as betting that the hard part is not the demo robot, but the ten-thousandth built the same way. This is a secondary account, and the post does not link a primary announcement.

**为什么重要 / Why it matters**

- 中文：这是机器人融资和制造方面的消息，可作为机器人相关股票的背景。只陈述事实，不构成投资建议。
- EN: It is robotics funding and manufacturing news, relevant context for robot stocks. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Paul Couvert：英伟达有一个免费开源模型，他说能把录音增强到录音室音质，体积 38 MB、参数 960 万

### Paul Couvert: NVIDIA has a free, open-source model that he says can enhance a voice recording to studio quality, at 38 MB and 9.6 million parameters

**来源 / Source:** Paul Couvert (@itsPaulAi) · [原帖 / Original post](https://x.com/itsPaulAi/status/2139140291412041778) · **分类 / Category:** AI 语音 / AI voice

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Paul Couvert 发帖称，英伟达有一个免费开源模型，可以把语音录音增强到录音室音质。他说模型只有 38 MB、960 万参数，可以在笔记本电脑本地运行，并已在 Hugging Face 提供。他说这个模型已经替代了他原来用的 Adobe 工具。帖文没有写出模型名称。
- EN: Paul Couvert posted that NVIDIA has a free and open-source model that can enhance any voice recording to studio quality. He says it is only 38 MB and 9.6 million parameters, so it can run locally on a laptop, and that it is available on Hugging Face. He says it has replaced Adobe's tool for him. The post does not name the model.

**为什么重要 / Why it matters**

- 中文：一个可在本地运行的小型人声清理模型，对 AI 新闻视频和配音有用，前提是它在你自己的录音上也有效。
- EN: A small local voice-cleanup model is useful for AI news videos and voice tracks, if the claim holds on your own recordings.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
