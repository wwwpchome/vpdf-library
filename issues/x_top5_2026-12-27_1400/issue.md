# X 每小时 Top 5 精选（2026-12-27 07:17 MST） / X Hourly Top 5 Digest (Dec 27, 2026 · 7:17 AM MST)

**2026年12月27日 · 06:17 - 07:17 MST（12月27日 13:17 - 14:17 UTC）** · Dec 27, 2026 · 6:17 AM - 7:17 AM MST (Dec 27, 13:17 - 14:17 UTC)  
生成时间 / Created: 2026-12-27T14:21:01+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> GPT-6.3 Astra 写围棋程序 · Steinberger 谈 OpenAI 智能体 · Astra 可能漏看低对比度画面变化 · IBM Granite 移动端表现 · NVIDIA SimReady 3D 素材  
> GPT-6.3 Astra writes a Go program · Steinberger on agents at OpenAI · Astra may miss low-contrast video changes · IBM Granite on phones · NVIDIA SimReady 3D assets

_统计窗口：2026年12月27日 06:17 至 07:17 MST（2026-12-27T13:17:05Z - 2026-12-27T14:17:42Z），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接和已报道过的同一事件。_  
_Window: Dec 27, 6:17 AM - 7:17 AM MST (2026-12-27T13:17:05Z - 2026-12-27T14:17:42Z), selected from posts in the last 1 hour, one post per story, and deduplicated against earlier issues and stories already covered._

## 目录 / Contents

1. [沙龙 Cris：GPT-6.3 Astra 直接下围棋不敌 Pachi，写出的 C++ 程序却在 512 盘中赢了 384 盘 / 沙龙 Cris: GPT-6.3 Astra lost at Go when playing directly, then its C++ program won 384 of 512 games](#item_01)
2. [Julian：OpenClaw 创始人 Peter Steinberger 在斯坦福商学院谈 OpenAI 内部编码和智能体可靠性 / Julian: OpenClaw founder Peter Steinberger talks at Stanford GSB about coding inside OpenAI and agent reliability](#item_02)
3. [Real Python：LMMs-Lab 测试中，GPT-6.3 Astra 在 12 段低对比度视频里一次也没找到灰色方块 / Real Python: In LMMs-Lab tests, GPT-6.3 Astra found a gray square in 0 of 12 low-contrast clips](#item_03)
4. [Adam McDaniel：IBM Granite 开源模型在 Artificial Analysis 手机端友好度指数中进入前列 / Adam McDaniel: IBM Granite open-source models place near the top of Artificial Analysis's Mobile Friendliness index](#item_04)
5. [阿阳：NVIDIA 免费开放约 506GB、3,285 个 SimReady 3D 模型，可用于机器人训练和物理仿真 / 阿阳: NVIDIA freely opens about 506GB and 3,285 SimReady 3D models, usable for robot training and physics simulation](#item_05)

---

<a id="item_01"></a>

## 1. 沙龙 Cris：GPT-6.3 Astra 直接下围棋不敌 Pachi，写出的 C++ 程序却在 512 盘中赢了 384 盘

### 沙龙 Cris: GPT-6.3 Astra lost at Go when playing directly, then its C++ program won 384 of 512 games

**来源 / Source:** 沙龙 Cris (@CrisSL0617) · [原帖 / Original post](https://x.com/CrisSL0617/status/2137190526021410979) · **分类 / Category:** AI 新闻 · 模型能力 / AI news · Model capability

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：沙龙 Cris 转述 OpenAI 研究工程师翁家翌 12 月 24 日的实验记录：GPT-6.3 Astra 在最高设置下直接对阵 Pachi 500 下 19×19 围棋，32 盘赢 6 盘。模型随后反复改写一个不用神经网络的 C++ 围棋程序，经过 300 轮、约 3.6 万盘自弈。定稿后关闭模型，该程序在 512 盘留出对局中赢了 Pachi 500 共 384 盘（75.0%），对 GNU Go 10 赢了 279 盘（54.5%）。同一程序对只做一次搜索的 KataGo S65M 只赢了 64 盘（12.5%）。帖文还提到，同一份研究里模型写出的非神经网络 ImageNet-1K 分类器 top-1 准确率为 66.0%，高于 AlexNet 的 56.5%。这是转述，不是翁家翌本人发帖。
- EN: 沙龙 Cris recounts a December 24 experiment by OpenAI research engineer Jiayi Weng. GPT-6.3 Astra, at its max setting, played 19×19 Go directly against Pachi 500 and won 6 of 32 games. The model then rewrote a C++ Go program with no neural network, over 300 rounds and about 36,000 self-play games. After the model was switched off, that program won 384 of 512 held-out games against Pachi 500 (75.0%) and 279 of 512 against GNU Go 10 (54.5%). Against KataGo S65M limited to one search visit, it won only 64 of 512 (12.5%). The post also says the same research release included a non-neural ImageNet-1K classifier at 66.0% top-1, ahead of AlexNet's 56.5%. This is a secondary account, not a post by Weng.

**为什么重要 / Why it matters**

- 中文：它对比了模型逐步作答和先写成程序再运行的差别，并写明对更强神经引擎仍然落后，便于判断这类代码合成的实际边界。
- EN: It contrasts answering move by move with writing a program first, and it notes the program still loses to a stronger neural engine, which shows the limit of this kind of code synthesis.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Julian：OpenClaw 创始人 Peter Steinberger 在斯坦福商学院谈 OpenAI 内部编码和智能体可靠性

### Julian: OpenClaw founder Peter Steinberger talks at Stanford GSB about coding inside OpenAI and agent reliability

**来源 / Source:** Julian (@tyay2015) · [原帖 / Original post](https://x.com/tyay2015/status/2137178926200115630) · **分类 / Category:** AI 智能体 / AI agents

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Julian 发帖回顾 OpenClaw 创始人 Peter Steinberger 在斯坦福商学院的分享。帖文称 Steinberger 已加入 OpenAI，负责个人智能体。帖文转述他说 OpenAI 内部基本不再手写代码，并称大约 30% 的 PR 由智能体自动合并，人工重点审查其余部分。他还说可靠性才是产品，普通人并不想自己部署和更新智能体。帖文附有约 49 分钟的视频。这是对分享的转述。
- EN: Julian recaps a Stanford Graduate School of Business talk by OpenClaw founder Peter Steinberger. The post says Steinberger has joined OpenAI to work on personal agents. It reports him saying almost nobody inside OpenAI writes code by hand, and that about 30% of pull requests are merged automatically by agents while people review the rest more closely. It also reports his view that reliability is the product, and that ordinary users do not want to deploy and update agents themselves. The post includes a video of about 49 minutes. This is a recap of the talk.

**为什么重要 / Why it matters**

- 中文：这是智能体产品负责人对编码流程和产品可靠性的一线说法，和关注 AI 智能体的兴趣直接相关。
- EN: It is a firsthand account, as relayed here, of how an agent builder describes coding practice and product reliability, which fits the AI-agents interest.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Real Python：LMMs-Lab 测试中，GPT-6.3 Astra 在 12 段低对比度视频里一次也没找到灰色方块

### Real Python: In LMMs-Lab tests, GPT-6.3 Astra found a gray square in 0 of 12 low-contrast clips

**来源 / Source:** Real Python (@realpython) · [原帖 / Original post](https://x.com/realpython/status/2137186992840462844) · **分类 / Category:** AI 视频 · 模型评测 / AI video · Model evaluation

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Real Python 在一条串帖中写道，LMMs-Lab 的测试里，GPT-6.3 Astra 在 12 段视频中找到灰色方块的次数是 0，关闭压缩后是 12 段中的 11 段。帖文建议把压缩设为 0。帖文称实验室推断模型会跳过几乎相同的画面块，并注明 OpenAI 尚未确认这一点。
- EN: Real Python wrote in a thread that, in LMMs-Lab's tests, GPT-6.3 Astra found a gray square in 0 of 12 clips, versus 11 of 12 with compression off. The post says to ask for compression 0. It says the lab infers that the model skips near-identical blocks, and notes that OpenAI has not confirmed this.

**为什么重要 / Why it matters**

- 中文：如果要把视频交给模型分析或用于 AI 视频流程，低对比度变化可能被漏掉，而且这一推断尚未得到 OpenAI 确认。
- EN: If video is sent to a model for analysis or an AI-video workflow, low-contrast changes may be missed, and the explanation is still unconfirmed by OpenAI.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Adam McDaniel：IBM Granite 开源模型在 Artificial Analysis 手机端友好度指数中进入前列

### Adam McDaniel: IBM Granite open-source models place near the top of Artificial Analysis's Mobile Friendliness index

**来源 / Source:** Adam McDaniel (@adammcdan) · [原帖 / Original post](https://x.com/adammcdan/status/2137180293006016521) · **分类 / Category:** AI 新闻 · 开源模型 / AI news · Open-source models

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Adam McDaniel 发帖称，IBM Granite 开源大模型在 Artificial Analysis 的 Mobile Friendliness 指数中，64k 上下文拿到第 2 和第 3，16k 上下文在 iPhone 18 Pro 上拿到第 2。他祝贺排名第一的 Liquid AI。帖文说这类成绩反映边缘计算潜力，并称 Granite 更适合文档解析、边缘计算和幻觉防护等专项企业场景，而不是单纯追求最大模型的原始性能。他还称 Granite 是首个获得 ISO/IEC 42001 认证的开源模型家族。作者简介写的是 IBM Bob 的产品营销，帖文也说他去年主要关注 Granite，现在仍和该团队保持联系，因此这不是 Granite 团队自己的发布帖。
- EN: Adam McDaniel posted that IBM's Granite open-source LLMs placed #2 and #3 in the 64k-context Mobile Friendliness index from Artificial Analysis, and #2 in the 16k-context benches on an iPhone 18 Pro. He congratulated Liquid AI for topping those benches. The post says such results indicate edge-computing potential, and that Granite is stronger on specialty enterprise uses such as document parsing, edge computing, and hallucination guardrails than on raw performance against larger models. It also says Granite is the first open-source model family to receive ISO/IEC 42001 certification. His bio says product marketing for IBM Bob, and the post says he focused on Granite last year and still talks with that team, so this is not a release post from the Granite team itself.

**为什么重要 / Why it matters**

- 中文：手机和边缘设备上的开源模型表现，关系到本地运行模型的选择，属于开源模型兴趣。
- EN: How open-source models do on phones and edge devices matters for choosing models that run locally.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 阿阳：NVIDIA 免费开放约 506GB、3,285 个 SimReady 3D 模型，可用于机器人训练和物理仿真

### 阿阳: NVIDIA freely opens about 506GB and 3,285 SimReady 3D models, usable for robot training and physics simulation

**来源 / Source:** 阿阳 (@2363yzzy) · [原帖 / Original post](https://x.com/2363yzzy/status/2137180951377477854) · **分类 / Category:** 机器人 · 仿真素材 / Robotics · Simulation assets

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：阿阳发帖称，NVIDIA 免费开放 SimReady Assets，共 3,285 个 3D 模型、约 506GB，格式为 USD，协议为 CC BY 4.0，遵守署名等许可要求即可商用。帖文列举汽车零件、医疗器械、工业设备和日常用品，并称模型带有物理属性和语义标签。帖文说这些素材除了做 3D 游戏，也可用于机器人训练、虚拟工厂、物理仿真和合成训练数据，并建议不必一次下载全部 506GB。这是转述，不是 NVIDIA 官方账号。
- EN: 阿阳 posted that NVIDIA freely opened SimReady Assets: 3,285 3D models, about 506GB, in USD format, under CC BY 4.0, which allows commercial use if attribution and the other license terms are followed. The post lists car parts, medical devices, industrial equipment, and everyday objects, and says the models include physics properties and semantic labels. It says the assets can be used for robot training, virtual factories, physics simulation, and synthetic training data, as well as 3D games, and that the full 506GB does not need to be downloaded at once. This is a secondary account, not NVIDIA's own account.

**为什么重要 / Why it matters**

- 中文：带物理属性的开源 3D 素材可以直接用于机器人仿真和合成数据，和机器人、具身智能兴趣相关。
- EN: Open 3D assets with physics properties can feed robot simulation and synthetic data, which fits the robotics and embodied-AI interest.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
