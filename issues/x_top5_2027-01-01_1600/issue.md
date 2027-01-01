# X 每小时 Top 5 精选（2027-01-01 09:20 MST） / X Hourly Top 5 Digest (Jan 1, 2027 · 9:20 AM MST)

**2027年1月1日 · 08:20–09:20 MST（15:20–16:20 UTC）** · Jan 1, 2027 · 8:20–9:20 AM MST (15:20–16:20 UTC)  
生成时间 / Created: 2027-01-01T16:29:04+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 马斯克谈人形机器人实时控制的难点 · 微软 Freehand 论文称精简智能体框架更适合前沿模型 · 腾讯开源 BrowserSkill · Interject 研究机器人策略被打断的代价 · CES 2027 公开标价的机器人  
> Musk on the hard part of real-time humanoid control · Microsoft's Freehand paper on lean agent harnesses · Tencent open-sources BrowserSkill · Interject on the cost of interrupting a robot policy · Public robot prices at CES 2027

_统计窗口：2027年1月1日 08:20 至 09:20 MST（2027-01-01T15:20:45Z - 2027-01-01T16:20:45Z）。已跳过 Optimus Gen 3、River-1-Base、Grok 5、小米折箱、Qwen-Audio-4、Vesoma、中国《人工智能法》草案，以及芯片出口管制法律等此前已出现的故事。_  
_Window: Jan 1, 8:20–9:20 AM MST (2027-01-01T15:20:45Z - 2027-01-01T16:20:45Z). Skipped repeats of Optimus Gen 3, River-1-Base, Grok 5, Xiaomi box folding, Qwen-Audio-4, Vesoma, China's draft AI law, and the chip export-control law._

## 目录 / Contents

1. [马斯克：实时控制人形机器人，难点在于压缩海量视频并约每 50 毫秒处理一次 / Elon Musk: real-time humanoid control hinges on compressing vast video and processing it about every 50 ms](#item_01)
2. [How To Prompt：微软 Freehand 论文称，精简框架在前沿模型上胜过更重的编程智能体框架 / How To Prompt: Microsoft's Freehand paper says a lean harness beat heavier coding-agent harnesses on frontier models](#item_02)
3. [Suraj R. Singh：腾讯开源 BrowserSkill，让智能体使用已登录的浏览器 / Suraj R. Singh: Tencent open-sources BrowserSkill so agents can use an already logged-in browser](#item_03)
4. [cyborgsnews：Interject 仿真研究称，打断机器人策略可能毁掉的成功多于挽回的失败 / cyborgsnews: Interject simulation study says interrupting a robot policy can undo more successes than it rescues](#item_04)
5. [Coco with Robots：CES 2027 上 21 款公开标价的机器人，从 390 万元到 899 美元 / Coco with Robots: 21 robots at CES 2027 with a public price, from 3.9 million yuan to $899](#item_05)

---

<a id="item_01"></a>

## 1. 马斯克：实时控制人形机器人，难点在于压缩海量视频并约每 50 毫秒处理一次

### Elon Musk: real-time humanoid control hinges on compressing vast video and processing it about every 50 ms

**来源 / Source:** Elon Musk (@elonmusk) · [原帖 / Original post](https://x.com/elonmusk/status/2139032942047318245) · **分类 / Category:** 机器人 · 具身智能 / Robotics · embodied AI

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：埃隆·马斯克回复杨立昆。杨立昆此前问，Optimus 演示背后是哪类 AI 架构，并说如果 2030 年机器人的“大脑”基于离散 token 的大模型、世界模型或 JEPA，他会分别承认自己错了或对了。马斯克说对方的说法部分正确：目前没有大模型能以足够低的功耗和延迟实时控制机器人。他认为真正难的问题，是对海量视频上下文做语义压缩，并大约每 50 毫秒处理一次，生成足以驱动高自由度通用人形机器人的输出。他没有说明 Optimus 演示用的是哪种架构。
- EN: Elon Musk replied to Yann LeCun, who had asked what kind of AI architecture powers the Optimus demo and said he would call himself wrong or right depending on whether 2030 robot brains use discrete-token LLMs, world models, or JEPA. Musk said LeCun is partly correct, in that no large model could run with low enough power and latency to control a robot in real time. He said the actually hard problem is semantically compressing a vast amount of video context and processing it every ~50 ms to produce an output complex enough for a high-DoF general-purpose humanoid. He did not say which architecture the Optimus demo uses.

**为什么重要 / Why it matters**

- 中文：这是马斯克本人对人形机器人实时控制瓶颈的说明，也接上了杨立昆关于机器人智能架构的提问。
- EN: It is Musk's own statement of the real-time control bottleneck for humanoids, answering Yann LeCun's question about robot AI architecture.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. How To Prompt：微软 Freehand 论文称，精简框架在前沿模型上胜过更重的编程智能体框架

### How To Prompt: Microsoft's Freehand paper says a lean harness beat heavier coding-agent harnesses on frontier models

**来源 / Source:** How To Prompt (@HowToPrompt__) · [原帖 / Original post](https://x.com/HowToPrompt__/status/2139027718474002745) · **分类 / Category:** AI · 智能体 / AI · agents

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：How To Prompt 介绍微软论文《Freehand: The Bitter Lesson Comes to Agent Harnesses》。帖文称，Freehand 只有约 200 词的系统提示、唯一工具 Bash、可由模型自行删减的 transcript.json，以及一行用量显示。帖文称，在 5 个基准、11 种设置中，Freehand 对比 Codex、Claude Code 和 Gemini CLI 全部获胜；在 Terminal-Bench 4 上，Claude Opus 5.5 提高 7.0 分，Gemini 4 Carbon 提高 7.6 分，平均任务成本下降 45%，从 7.14 美元降至 3.89 美元。帖文又称，换成较小模型 GPT-6 Sol、Claude Sonnet 5.5 和 DeepSeek V4.1 Flash 后结果相反，更重的官方框架领先 5 到 6.7 分。研究者把这概括为“拐杖与笼子”。这些是该帖对论文的转述。
- EN: How To Prompt summarizes Microsoft's paper "Freehand: The Bitter Lesson Comes to Agent Harnesses." The post says Freehand uses a roughly 200-word system prompt, a single Bash tool, an editable transcript.json the model can prune, and a one-line usage meter. It says Freehand beat Codex, Claude Code, and Gemini CLI in all 11 settings across 5 benchmarks. On Terminal-Bench 4, it says Claude Opus 5.5 gained 7.0 points and Gemini 4 Carbon gained 7.6 points, while average task cost fell 45%, from $7.14 to $3.89. It also says the result reversed on smaller models GPT-6 Sol, Claude Sonnet 5.5, and DeepSeek V4.1 Flash, where the heavier first-party harnesses led by 5 to 6.7 points. The researchers call this "crutch vs. cage." These figures are the post's account of the paper.

**为什么重要 / Why it matters**

- 中文：它关系到 Codex、Claude Code 这类编程智能体怎么搭框架，而且结论会随模型强弱反过来。
- EN: It bears on how coding agents such as Codex and Claude Code are scaffolded, and the reported result flips between frontier and smaller models.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Suraj R. Singh：腾讯开源 BrowserSkill，让智能体使用已登录的浏览器

### Suraj R. Singh: Tencent open-sources BrowserSkill so agents can use an already logged-in browser

**来源 / Source:** Suraj R. Singh (@imrsinghh) · [原帖 / Original post](https://x.com/imrsinghh/status/2139027666363900196) · **分类 / Category:** AI · 智能体 / AI · agents

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Suraj R. Singh 发帖称，腾讯开源了 BrowserSkill，让 AI 智能体使用用户已经登录的浏览器，而不必反复登录。帖文称它有 1.13 万 GitHub star，可配合 Claude Code、Codex 和 Cursor 使用；智能体在单独的浏览器窗口中读页面、点击、填表、提取数据和测试网站，遇到验证码或需要人工确认时可以交还用户。帖文称项目免费、MIT 许可，支持 Windows、macOS 和 Linux，并提醒付款、发布内容、删除数据等敏感操作应先经人工批准。GitHub 上确有 Tencent/BrowserSkill 仓库，描述为让智能体使用真实的已登录浏览器。
- EN: Suraj R. Singh posted that Tencent open-sourced BrowserSkill, which lets AI agents operate a browser the user is already logged into, without signing in again. The post says it has 11.3K GitHub stars and works with Claude Code, Codex, and Cursor. It says the agent works in a separate browser window to read pages, click, fill forms, extract data, and test sites, and that a person can take over for CAPTCHAs or confirmation. The post says it is free, MIT licensed, and supports Windows, macOS, and Linux, and it advises requiring human approval before payments, publishing, or deleting data. GitHub lists a Tencent/BrowserSkill repository described as letting agents use a real, logged-in browser.

**为什么重要 / Why it matters**

- 中文：这是面向智能体的开源浏览器工具，能复用已有登录状态，和构建 AI 智能体直接相关。
- EN: It is an open-source browser tool for agents that reuses existing logins, which is directly relevant to building AI agents.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. cyborgsnews：Interject 仿真研究称，打断机器人策略可能毁掉的成功多于挽回的失败

### cyborgsnews: Interject simulation study says interrupting a robot policy can undo more successes than it rescues

**来源 / Source:** cyborgsnews (@cyborgsnews) · [原帖 / Original post](https://x.com/cyborgsnews/status/2139021544667947303) · **分类 / Category:** 机器人 · 研究 / Robotics · research

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：cyborgsnews 介绍 12 月 30 日发布在 arXiv 的预印本 Interject，作者共 11 人，由新加坡南洋理工大学的 Ziying Song 领衔。帖文称，在 RoboCasa365 厨房基准的 2,500 次配对运行中，机械臂停滞就重置的规则把 180 次失败变成成功，但其中 109 次来自并未重置的回合，同时又把 199 次成功变成失败，总体成功率从 58.04% 降到 57.28%。帖文称，在三个仿真基准上，没有一种被测监督方式稳定胜过“按同一任务以往最有效的纠正来做”的简单查表；所有测试都在仿真中，没有实体机器人。
- EN: cyborgsnews reports on Interject, a preprint posted to arXiv on December 30 by 11 authors led by Ziying Song of Nanyang Technological University. The post says that in 2,500 paired runs on the RoboCasa365 kitchen benchmark, a rule that reset the arm whenever it stalled turned 180 failures into successes, but 109 of those came from episodes where it never reset, and it turned 199 successes into failures. Overall success slipped from 58.04% to 57.28%. It says that across three simulated benchmarks, no tested supervisor reliably beat a simple lookup of whichever correction had worked best before on the same task. All tests were in simulation, with no physical robot.

**为什么重要 / Why it matters**

- 中文：它讨论机器人卡住时监督者该不该介入，并提醒要把打断造成的破坏和挽回一起报告；结果仅限仿真。
- EN: It asks when a supervisor should step in on a stuck robot, and says disruptions should be reported alongside rescues. The results are simulation only.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Coco with Robots：CES 2027 上 21 款公开标价的机器人，从 390 万元到 899 美元

### Coco with Robots: 21 robots at CES 2027 with a public price, from 3.9 million yuan to $899

**来源 / Source:** Coco with Robots (@cocowithrobots) · [原帖 / Original post](https://x.com/cocowithrobots/status/2139028891989626951) · **分类 / Category:** 机器人 · 价格 / Robotics · prices

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Coco with Robots 称，在 CES 2027 的 410 家机器人公司中，找到 21 款公开标价的机器人。帖文列出的例子包括：宇树 GD01 起价 390 万元，人可以坐进去；FF Futurist 全尺寸人形机器人起价 89,900 美元；Lumos LUS2 全尺寸人形机器人起价 19.9 万元；Noetix Bumi 小型人形机器人起价 9,998 元；Hengbot Sirius 机器狗起价 899 美元。帖文说，家用机器人的价格已接近手机或笔记本电脑，而商用机器人仍多写“联系我们”。这些是作者自己的整理，不是厂商统一报价。
- EN: Coco with Robots says that of 410 robotics companies at CES 2027, it found 21 robots with a public price. Examples in the post include Unitree GD01 from 3.9 million yuan, which a person sits inside; FF Futurist, a full-size humanoid, from $89,900; Lumos LUS2, a full-size humanoid, from 199,000 yuan; Noetix Bumi, a small humanoid, from 9,998 yuan; and Hengbot Sirius, a robot dog, from $899. The post says home robots now cost about as much as a phone or a laptop, while business robots still say "contact us." These are the author's own tally, not a single official price list.

**为什么重要 / Why it matters**

- 中文：公开的机器人价格，是了解机器人公司和用户关注的机器人 ETF 时可用的事实背景，不构成投资建议。
- EN: Public robot prices are factual context for robotics companies and the robot ETFs the user follows. This is not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
