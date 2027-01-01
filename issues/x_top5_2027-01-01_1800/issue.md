# X 每小时 Top 5 精选（2027-01-01 11:19 MST） / X Hourly Top 5 Digest (Jan 1, 2027 · 11:19 AM MST)

**2027年1月1日 · 10:19–11:19 MST（17:19–18:19 UTC）** · Jan 1, 2027 · 10:19–11:19 AM MST (17:19–18:19 UTC)  
生成时间 / Created: 2027-01-01T18:23:15+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> Arcee 公开 Neo-Lite-Base 与 Neo-Flash-Base · 阿里开源 Page Agent · SoftSkill 气动软体手 · PoolBot 模拟台球 · Vocula 微型语音合成  
> Arcee releases Neo-Lite-Base and Neo-Flash-Base · Alibaba open-sources Page Agent · SoftSkill air-powered hand · PoolBot simulated pool · Vocula tiny text-to-speech

_统计窗口：2027年1月1日 10:19 至 11:19 MST（2027-01-01T17:19:00Z - 2027-01-01T18:19:00Z）。已跳过 Optimus Gen 3、River-1-Base、Grok 5、Gemini Flash API 涨价、中国《人工智能法》草案、PewDiePie 的 Ajax、Clone Torso 4，以及马斯克与杨立昆关于机器人控制的讨论等此前已出现的故事。_  
_Window: Jan 1, 10:19–11:19 AM MST (2027-01-01T17:19:00Z - 2027-01-01T18:19:00Z). Skipped repeats of Optimus Gen 3, River-1-Base, Grok 5, the Gemini Flash API price increase, China's draft AI law, PewDiePie's Ajax, Clone Torso 4, and the Musk–LeCun robot-control exchange._

## 目录 / Contents

1. [Arcee 公开第二代基座模型 Neo-Lite-Base 与 Neo-Flash-Base，采用 OpenMDW 许可 / Arcee releases second-generation base models Neo-Lite-Base and Neo-Flash-Base under the OpenMDW license](#item_01)
2. [Suraj R. Singh：阿里开源 Page Agent，可在不改后端的情况下给现有网站加上自然语言助手 / Suraj R. Singh: Alibaba open-sources Page Agent to add a natural-language assistant to an existing website without rewriting its backend](#item_02)
3. [cyborgsnews：气动 SoftSkill 软体手在在线学习后，对六种新表面的 180 次实物抓取全部成功 / cyborgsnews: air-powered SoftSkill hand succeeds in 180 of 180 physical grasps on six new surfaces after online learning](#item_03)
4. [机器之心：北京大学 PoolBot 在模拟中让人形机器人规划并打完一局台球，清台率为 79.1% / Jiqizhixin: Peking University's PoolBot plans and plays full racks of pool as a humanoid in simulation, clearing 79.1%](#item_04)
5. [Denis：Vocula 是可针对任意语言训练的微型语音合成模型，约 300 万参数、12 MB / Denis: Vocula is a tiny text-to-speech model that can be trained on any language, with 3 million parameters and 12 MB](#item_05)

---

<a id="item_01"></a>

## 1. Arcee 公开第二代基座模型 Neo-Lite-Base 与 Neo-Flash-Base，采用 OpenMDW 许可

### Arcee releases second-generation base models Neo-Lite-Base and Neo-Flash-Base under the OpenMDW license

**来源 / Source:** Arcee.ai (@arcee_ai) · [原帖 / Original post](https://x.com/arcee_ai/status/2139048862539010536) · **分类 / Category:** AI · 开源权重 / AI · open weights

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：Arcee 官方账号以首席技术官 Lucas Atkins 的口吻发帖，称公司此前训练了 206B 和 426B 参数的基座模型却没有公开，并为此道歉。帖文说，今天以完全宽松的 OpenMDW 许可发布 Neo-Lite-Base 和 Neo-Flash-Base，并会审计私有 Hugging Face 仓库、公开其他发现。同日 Lucas Atkins 的帖文补充：Flash 是循环 Transformer，总参数 426B，每个 token 激活 7.0B，开启循环后权重激活为 13.2B，用 18 万亿 token 训练了 19 天；Lite 总参数 206B，每个 token 激活 4.07B，训练了 65 万亿 token。这些是发布方自己的说明。
- EN: Arcee's official account, writing as CTO Lucas Atkins, says the company trained 206B and 426B parameter base models and did not share them, and apologizes for withholding those weights. The post says Neo-Lite-Base and Neo-Flash-Base are released today under the fully permissive OpenMDW license, and that Arcee will audit its private Hugging Face repositories and disclose further findings. A same-day post from Lucas Atkins adds that Flash is a looped transformer with 426B total parameters, 7.0B active per token, and 13.2B weight activations per token with looping, trained on 18 trillion tokens in 19 days; Lite has 206B total parameters, 4.07B active per token, and was trained on 65 trillion tokens. These figures are the company's own account.

**为什么重要 / Why it matters**

- 中文：这是美国开源模型实验室当天的一手发布，给出两个大参数开源基座模型及其训练规模，和开源权重进展直接相关。
- EN: This is a same-day first-party release from a US open-model lab, with two large open base models and their stated training scale.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Suraj R. Singh：阿里开源 Page Agent，可在不改后端的情况下给现有网站加上自然语言助手

### Suraj R. Singh: Alibaba open-sources Page Agent to add a natural-language assistant to an existing website without rewriting its backend

**来源 / Source:** Suraj R. Singh (@imrsinghh) · [原帖 / Original post](https://x.com/imrsinghh/status/2139054392041144487) · **分类 / Category:** AI · 智能体 / AI · agents

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Suraj R. Singh 发帖称，阿里开源了 Page Agent，用来给现有网站加上 AI 助手，而不必重写后端。帖文称项目接近 3 万 GitHub star，MIT 许可，用户可以用自然语言操作网页应用。它读取网页 DOM，用文本模型理解和操作界面，而不是依赖截图和视觉模型。帖文称可通过 JavaScript 接入，支持点击按钮、填写表单、Chrome 扩展和多页流程，也支持主流模型和本地模型以及 MCP。安装方式写为 npm install page-agent。帖文建议删除记录、支付和重要数据变更仍保留人工批准。
- EN: Suraj R. Singh posted that Alibaba open-sourced Page Agent, a way to add an AI assistant to an existing website without rewriting its backend. The post says the project has nearly 30,000 GitHub stars and an MIT license, and lets users control web apps with natural-language instructions. It reads the page DOM and uses a text model to understand and operate the interface, rather than relying on screenshots and vision models. The post says it can be added with JavaScript, can click buttons and fill forms, supports Chrome extensions and multi-page workflows, and supports mainstream and local models plus MCP. The install command given is npm install page-agent. It recommends keeping human approval for deleting records, payments, and important data changes.

**为什么重要 / Why it matters**

- 中文：它把网页智能体做成可嵌入现有网站的开源组件，和 AI 智能体、以及在现有产品上加助手的做法有关。
- EN: It is an open-source way to embed a web agent into sites that already exist, which is relevant to AI agents and to adding assistants without a rebuild.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. cyborgsnews：气动 SoftSkill 软体手在在线学习后，对六种新表面的 180 次实物抓取全部成功

### cyborgsnews: air-powered SoftSkill hand succeeds in 180 of 180 physical grasps on six new surfaces after online learning

**来源 / Source:** cyborgsnews (@cyborgsnews) · [原帖 / Original post](https://x.com/cyborgsnews/status/2139055395670823398) · **分类 / Category:** 机器人 · 灵巧手 / Robotics · robot hands

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：cyborgsnews 报道上海交通大学等机构的 SoftSkill 预印本（2026 年 12 月 29 日上传 arXiv，未经同行评审）。一只用空气弯曲手指的五指软体手装在小型六轴机械臂上，在真实机器人上短暂学习后，对六种训练中未出现的表面共 180 次实物抓取全部成功。手指由软硅胶气腔驱动，控制器把整只手的姿态收成一个指令。论文没有报告气腔寿命、持续负载时间、质量或成本。报道还指出，5.5 公斤包裹抓取与机械臂厂商列出的 1.5 公斤负载并不容易对上，论文也没有说明更重的负载如何被支撑。代码以 Apache 2.0 发布。
- EN: cyborgsnews reports the SoftSkill preprint from Shanghai Jiao Tong University and partners, posted to arXiv on Dec 29, 2026, and not peer reviewed. A five-fingered soft hand that bends its fingers with air, mounted on a small six-axis arm, succeeded in all 180 physical grasping attempts on six surfaces that were not in the training demonstrations, after a short period of learning on the real robot. The fingers use soft silicone air chambers, and the controller reduces a whole hand posture to one command. The paper does not report chamber life, how long a load can be held, mass, or cost. The report also notes that a wrapping grasp on a 5.5 kg load is hard to square with the arm maker's listed 1.5 kg payload, and the paper does not say how the heavier load was supported. The code is released under Apache 2.0.

**为什么重要 / Why it matters**

- 中文：它是软体灵巧手在真实抓取上的新结果，同时写明了论文没测的耐久性，适合跟踪机器人手的进展。
- EN: It is a new real-robot result for a soft dexterous hand, and it also spells out the durability tests the paper did not run.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 机器之心：北京大学 PoolBot 在模拟中让人形机器人规划并打完一局台球，清台率为 79.1%

### Jiqizhixin: Peking University's PoolBot plans and plays full racks of pool as a humanoid in simulation, clearing 79.1%

**来源 / Source:** 机器之心 JIQIZHIXIN (@jiqizhixin) · [原帖 / Original post](https://x.com/jiqizhixin/status/2139063103530717359) · **分类 / Category:** 机器人 · 具身智能 / Robotics · embodied AI

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：机器之心介绍北京大学的 PoolBot 预印本。系统把击球选择和站位一起规划，排除运动学上做不到的方案，并在走位后再检查一次可行性。击球动作以逆运动学给出的基本动作为起点，再用强化学习补残差修正。在模拟的宇树 G1 测试中，击球方向误差中位数为 0.10 度，速度误差约 5 毫米/秒。在 512 个留出布局中，PoolBot 清掉全部 8 个目标球的有 405 局，即 79.1%；去掉规划阶段的运动学检查后，同一策略降到 55.7%。这些是包含自主走位的模拟对局，不是实体机器人打台球的证据。
- EN: Jiqizhixin describes Peking University's PoolBot preprint. The planner jointly selects a shot and a standing position, rejects kinematically infeasible options, and checks feasibility again after walking. An inverse-kinematics stroke supplies the basic movement, and reinforcement learning adds residual corrections. On simulated Unitree G1 tests, median launch-direction error is 0.10 degrees and speed error is about 5 mm/s. PoolBot clears all eight target balls in 405 of 512 held-out layouts, or 79.1%. Removing the planning-stage kinematic checks lowers that rate to 55.7% with the same policies. These are simulated games with autonomous walking between shots, not evidence of a physical robot playing pool.

**为什么重要 / Why it matters**

- 中文：它展示人形机器人把规划、行走和精细操作串成完整任务的模拟结果，并明确这些还不是实体机器人成绩。
- EN: It shows a simulated humanoid chaining planning, walking, and precise cue control into a full task, and it is clear that this is not yet a physical-robot result.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Denis：Vocula 是可针对任意语言训练的微型语音合成模型，约 300 万参数、12 MB

### Denis: Vocula is a tiny text-to-speech model that can be trained on any language, with 3 million parameters and 12 MB

**来源 / Source:** Denis (@tg_bomze) · [原帖 / Original post](https://x.com/tg_bomze/status/2139049709205705189) · **分类 / Category:** AI · 语音 / AI · voice

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Denis 发帖介绍 Vocula，称它是可以针对任意语言训练的微型文本转语音模型。帖文给出的数字是：300 万参数，12 MB；在一个 CPU 核心上用 128 毫秒生成 10 秒语音，约为实时的 80 倍；用 1 小时录音可以从头训练一个新声音。帖文附有代码和演示链接。这些性能数字是帖文自己的说法。
- EN: Denis posted about Vocula, described as a tiny text-to-speech model that can be trained on any language. The post gives these figures: 3 million parameters and 12 MB; 10 seconds of speech in 128 ms on one CPU core, about 80 times real time; and 1 hour of recordings to train a new voice from scratch. The post links to code and a demo. These performance figures are the post's own claims.

**为什么重要 / Why it matters**

- 中文：它是一个很小、可在 CPU 上跑、并能用少量录音训练新声音的语音合成模型，和 AI 语音工具相关。
- EN: It is a small text-to-speech model that the post says runs on a CPU and can learn a new voice from a short recording, which is relevant to AI voice tools.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
