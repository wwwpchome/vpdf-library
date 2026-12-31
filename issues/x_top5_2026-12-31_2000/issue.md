# X 每小时 Top 5 精选（2026-12-31 13:15 MST） / X Hourly Top 5 Digest (Dec 31, 2026 · 1:15 PM MST)

**2026年12月31日 · 12:15 - 13:15 MST（12月31日 19:15 - 20:15 UTC）** · Dec 31, 2026 · 12:15 PM - 1:15 PM MST (Dec 31, 19:15 - 20:15 UTC)  
生成时间 / Created: 2026-12-31T20:19:07+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> Thomas Wolf 发布开源安全指南 · Robbyant 首轮外部融资 60 亿元 · 阿里开源 LumenX 短漫剧流水线 · WoRV-0 机器人控制模型公开 · 普渡机器人融资约 1.5 亿美元  
> Thomas Wolf shares an open-source security guide · Robbyant raises 6 billion yuan · Alibaba open-sources LumenX · WoRV-0 robot model released · Pudu Robotics about $150 million

_统计窗口：2026年12月31日 12:15 至 13:15 MST（2026-12-31T19:15:23Z - 2026-12-31T20:15:23Z）。已跳过此前已推送的 River-1-Base、特斯拉 Optimus Gen 3（含马斯克称演示并非预先排练），以及 ChatGPT 桌面版上传本地代码一事的后续确认。_  
_Window: Dec 31, 12:15 PM - 1:15 PM MST (2026-12-31T19:15:23Z - 2026-12-31T20:15:23Z). Skipped repeats of River-1-Base, Tesla Optimus Gen 3 (including Elon Musk saying the demos are not canned), and follow-ups on ChatGPT Desktop uploading local code, all sent in earlier issues._

## 目录 / Contents

1. [Thomas Wolf：Hugging Face 开源安全指南与智能体检查手册 / Thomas Wolf: Hugging Face open-source security guide and agent playbook](#item_01)
2. [Vector：蚂蚁机器人分拆公司 Robbyant 首轮外部融资 60 亿元 / Vector: Ant Group robot spin-off Robbyant raises 6 billion yuan in first outside round](#item_02)
3. [0xLorne：阿里开源 AI 短漫剧生产台 LumenX / 0xLorne: Alibaba open-sources LumenX, an AI short-drama production tool](#item_03)
4. [论文前沿：WoRV-0 用仿真示范训练 9B 机器人控制模型，代码、权重与数据已公开 / Paper Frontier: WoRV-0 trains a 9B robot-control model on simulation demos; code, weights, and data released](#item_04)
5. [SiMelt：普渡机器人 12 月 30 日披露约 1.5 亿美元融资，投后估值超 20 亿美元 / SiMelt: Pudu Robotics disclosed about $150 million in funding on Dec 30, valuation above $2 billion](#item_05)

---

<a id="item_01"></a>

## 1. Thomas Wolf：Hugging Face 开源安全指南与智能体检查手册

### Thomas Wolf: Hugging Face open-source security guide and agent playbook

**来源 / Source:** Thomas Wolf (@Thom_Wolf) · [原帖 / Original post](https://x.com/Thom_Wolf/status/2138717784775225413) · **分类 / Category:** AI · 安全 / AI · security

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：Thomas Wolf 发帖称，他把一批开源安全工具和模型整理成指南与手册，面向个人用户和编程智能体。帖文说，其中有一份约 10 分钟可读完的 human-guide.md，以及一份交给编程智能体的 prompt.md；默认只读，最后给出修复建议和说明。帖文称，它会检查本机、账户、智能体权限、家庭网络（路由器、物联网、UPnP、对外暴露），以及已安装 AI 应用里的隐藏指纹 SDK，并全部走确定性解析，在用户确认前不改动任何东西。帖文还提到一个由本地开放权重模型驱动的主动测试模式，可检查自己暴露的服务、在沙盒中用带陷阱的仓库测试智能体，或从外部扫描家庭网络。
- EN: Thomas Wolf says he gathered open-source security tools and models into a guide and playbook for people and for coding agents. The post describes a 10-minute human-guide.md and a longer prompt.md to hand to a coding agent. It says the checks are read-only by default and end with proposed fixes and explanations. It says the playbook audits the machine, accounts, agent permissions, the home network (router, IoT, UPnP, external exposure), and hidden fingerprinting SDKs in installed AI apps, using deterministic parsers, and that nothing changes until the user says go. It also describes an active testing mode powered by local open-weight models, including probing one's own exposed services, testing an agent against a sandboxed booby-trapped repo, or scanning a home network from the outside.

**为什么重要 / Why it matters**

- 中文：这是 Hugging Face 联合创始人在本小时发布的一手内容，回应本周 AI 桌面应用隐藏追踪的讨论，给出可自行运行的检查方法。
- EN: It is a primary post this hour from Hugging Face co-founder Thomas Wolf, offering a runnable check after this week's reports of hidden trackers in AI desktop apps.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Vector：蚂蚁机器人分拆公司 Robbyant 首轮外部融资 60 亿元

### Vector: Ant Group robot spin-off Robbyant raises 6 billion yuan in first outside round

**来源 / Source:** Vector (@vector__news) · [原帖 / Original post](https://x.com/vector__news/status/2138719602171400563) · **分类 / Category:** 机器人 · 融资 / Robotics · funding

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Vector 发帖称，蚂蚁集团的机器人分拆公司 Robbyant 在首轮外部融资中从 20 多家投资者处获得 60 亿元人民币。帖文称，融资公告没有说明已部署多少台机器人，也没有说明投资者的估值。
- EN: Vector says Ant Group's robot spin-off, Robbyant, raised 6 billion yuan from more than 20 investors in its first outside funding round. The post says the financing announcement does not say how many robots are deployed, or at what valuation investors bought in.

**为什么重要 / Why it matters**

- 中文：这是本小时较大的机器人融资消息，可作为机器人投资相关背景；仅为事实转述，不构成投资建议。
- EN: It is a large robotics funding item this hour and useful context for robot investing. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 0xLorne：阿里开源 AI 短漫剧生产台 LumenX

### 0xLorne: Alibaba open-sources LumenX, an AI short-drama production tool

**来源 / Source:** 0xLorne (@0xLorne94) · [原帖 / Original post](https://x.com/0xLorne94/status/2138724614180135414) · **分类 / Category:** AI 视频 · 开源 / AI video · open source

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：0xLorne 发帖称，阿里把 AI 短漫剧生产台 LumenX 开源，一条流水线可以从剧本做到成片。帖文称，模型会拆出角色、场景和道具，统一画风后生成角色三视图和场景定调图；故事板支持图生视频和多参考生视频，可接 CosyVoice 或 Qwen3-TTS 配多音色对白，再用时间线和 FFmpeg 导出。帖文还称，独立创作台可调用 Wan 2.7、Seedance 2.0、Kling V3、Vidu Q3 等十多个模型，项目以 MIT 许可开源，约一千五百多星，配好环境和一个 DashScope API Key 即可本地运行。
- EN: 0xLorne says Alibaba open-sourced LumenX, a production tool that can take an AI short drama from script to finished video in one pipeline. The post says a model splits out characters, scenes, and props, locks a shared style, and generates character turnaround sheets and scene look frames. It says the storyboard supports image-to-video and multi-reference video generation, can use CosyVoice or Qwen3-TTS for multi-voice dialogue, and exports through a timeline and FFmpeg. It also says a separate studio can call more than ten models, including Wan 2.7, Seedance 2.0, Kling V3, and Vidu Q3, and that the project is MIT-licensed, has more than 1,500 stars, and can run locally with an environment setup and a DashScope API key.

**为什么重要 / Why it matters**

- 中文：这与制作 AI 新闻视频和短视频直接相关：开源流水线覆盖从剧本、角色一致性到配音和成片。
- EN: It is directly relevant to making AI news videos and Shorts: an open pipeline covering script, character consistency, voice, and export.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 论文前沿：WoRV-0 用仿真示范训练 9B 机器人控制模型，代码、权重与数据已公开

### Paper Frontier: WoRV-0 trains a 9B robot-control model on simulation demos; code, weights, and data released

**来源 / Source:** 论文前沿 Paper Frontier (@paperFrontier) · [原帖 / Original post](https://x.com/paperFrontier/status/2138726132593647791) · **分类 / Category:** 机器人 · 具身智能 / Robotics · embodied AI

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：论文前沿发帖介绍 WoRV-0，称它是一个在模拟演示中训练的 9B 视觉语言模型，具备记忆、推理与行动能力。帖文称，现有开源视觉语言模型在 RoboMME 上的零样本成功率为 2.6% 至 18.5%，而 WoRV-0 用 26,000 次模拟示范、在 H200 上训练 401 小时后，在 RoboMME 上达到 93.1%，在 LIBERO-PRO 上达到 71.5%。帖文称代码、权重与数据已公开，并注明结果尚未在真实世界多类任务中验证，仍属预印本。
- EN: Paper Frontier describes WoRV-0 as a 9B vision-language model trained on simulation demonstrations, with memory, reasoning, and action. The post says existing open vision-language models score 2.6% to 18.5% zero-shot on RoboMME, while WoRV-0, trained for 401 hours on H200 GPUs with 26,000 simulation demonstrations, reaches 93.1% on RoboMME and 71.5% on LIBERO-PRO. It says the code, weights, and data are public, and notes the results have not been verified on varied real-world tasks and remain a preprint.

**为什么重要 / Why it matters**

- 中文：这是本小时公开的机器人控制模型，关注用仿真数据训练记忆和长程决策，和具身智能相关。数字为帖文转述。
- EN: It is a robot-control model made public this hour, focused on memory and longer decisions learned from simulation. The figures are as stated in the post.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. SiMelt：普渡机器人 12 月 30 日披露约 1.5 亿美元融资，投后估值超 20 亿美元

### SiMelt: Pudu Robotics disclosed about $150 million in funding on Dec 30, valuation above $2 billion

**来源 / Source:** SiMelt (@zshjzls) · [原帖 / Original post](https://x.com/zshjzls/status/2138726332939051434) · **分类 / Category:** 机器人 · 融资 / Robotics · funding

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：SiMelt 发帖称，普渡机器人 12 月 30 日披露融资约 1.5 亿美元，投后估值超过 20 亿美元，资金将投向制造扩产和新机器人产品。
- EN: SiMelt says Pudu Robotics disclosed about $150 million in funding on December 30, at a post-money valuation above $2 billion, and that the money is meant for manufacturing expansion and new robot products.

**为什么重要 / Why it matters**

- 中文：送餐机器人公司的融资与估值，是机器人投资的背景信息；仅为事实，不构成投资建议。
- EN: Funding and valuation for a delivery-robot company are context for robot investing. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
