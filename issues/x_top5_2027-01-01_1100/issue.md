# X 每小时 Top 5 精选（2027-01-01 04:20 MST） / X Hourly Top 5 Digest (Jan 1, 2027 · 4:20 AM MST)

**2027年1月1日 · 03:19–04:20 MST（10:19–11:20 UTC）** · Jan 1, 2027 · 3:19–4:20 AM MST (10:19–11:20 UTC)  
生成时间 / Created: 2027-01-01T11:26:18+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 阿里 Accio 开源 SkyCUA-27B · Claude 写出的记忆把开源 Kimi 智能体通过率从 6.7% 提到 77.8% · 港大 LocoMan 只用仿真训练人形机器人 · 何小鹏回顾 IRON 下线并展望 2027 机器人进入日常 · YouTube Shorts 增加 Edit in Canva  
> Alibaba Accio open-sources SkyCUA-27B · Claude-written memories lift an open-weight Kimi agent from 6.7% to 77.8% · HKU LocoMan trains a humanoid from simulation only · He Xiaopeng on IRON and robots in daily settings · YouTube Shorts adds Edit in Canva

_统计窗口：2027年1月1日 03:19 至 04:20 MST（2027-01-01T10:19:50Z - 2027-01-01T11:20:50Z）。已跳过 Optimus Gen 3、River-1-Base、Grok 5、Xiaomi-Robotics-2、Qwen-Audio-4、MiniCPM-o 5.5，以及现代汽车据报考虑向波士顿动力追加投资等此前已出现的故事。_  
_Window: Jan 1, 3:19–4:20 AM MST (2027-01-01T10:19:50Z - 2027-01-01T11:20:50Z). Skipped repeats of Optimus Gen 3, River-1-Base, Grok 5, Xiaomi-Robotics-2, Qwen-Audio-4, MiniCPM-o 5.5, and Hyundai's reported Boston Dynamics funding._

## 目录 / Contents

1. [404资源库：阿里 Accio 开源 SkyCUA-27B，把桌面操作拆成快慢两条道 / 404资源库: Alibaba's Accio team open-sourced SkyCUA-27B, a dual-speed computer-use agent](#item_01)
2. [The New Stack：在 Letta 的 FrontierMemory 测试中，Claude 写出的记忆把开源 Kimi 智能体通过率从 6.7% 提到 77.8% / The New Stack: on Letta's FrontierMemory benchmark, Claude-written memories lifted an open-weight Kimi agent from 6.7% to 77.8%](#item_02)
3. [Dark-德古拉：港大 LocoMan 只用仿真数据训练人形机器人，四项真机任务平均 47.5%，技能组合最高只有 5% / Dark-德古拉: HKU's LocoMan trained a humanoid only on simulation, averaging 47.5% on four real tasks but at most 5% on skill combinations](#item_03)
4. [何小鹏：2026 年 IRON 走下自动化产线，2027 年目标让机器人进入展厅、机场等日常场景 / Xiaopeng He: IRON walked off an automated production line in 2026, and XPENG aims to put robots into daily settings in 2027](#item_04)
5. [Daily AI Hacks：YouTube Shorts 增加“Edit in Canva”按钮，并称新增 2 万多个 Shorts 模板 / Daily AI Hacks: YouTube Shorts added an "Edit in Canva" button, with 20,000+ new Shorts templates](#item_05)

---

<a id="item_01"></a>

## 1. 404资源库：阿里 Accio 开源 SkyCUA-27B，把桌面操作拆成快慢两条道

### 404资源库: Alibaba's Accio team open-sourced SkyCUA-27B, a dual-speed computer-use agent

**来源 / Source:** 404资源库 (@404latitude) · [原帖 / Original post](https://x.com/404latitude/status/2138951295558205479) · **分类 / Category:** AI 智能体 · 开源 / AI agents · open source

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：404资源库发帖称，阿里 Accio 团队在 12 月 31 日开源 SkyCUA-27B。帖文说同一个模型分成两条道：快道看一眼屏幕，一次前向就给出下一个点击，不写推理；慢道在快道没把握或卡住时才介入，想一步并留下短计划。按作者口径，对照同底座、每步都推理的 Qwen3.8-27B：桌面任务 OSWorld-50 完成率从 57.6% 升到 65.6%，每任务从 307 秒降到 76 秒；网页任务 WebArena-282 从 54.3% 升到 62.8%，从 134 秒降到 33 秒。帖文称权重和训练数据以 Apache 2.0 开源，约 57GB。帖文也指出这些是作者自测，独立复现还没跟上；它不是装上就能用的桌面应用，而是要自己提供截图并执行鼠标键盘的推理后端，实测显存约 63GB；游戏类任务完成率反而从 63.6% 降到 54.6%。
- EN: 404资源库 posted that Alibaba's Accio team open-sourced SkyCUA-27B on December 31. The post says one model uses two paths: a fast path looks at the screen and predicts the next click in one forward pass, without writing a reasoning trace; a slow path steps in only when the fast path is unsure or stuck, reasons once, leaves a short plan, and hands control back. On the authors' figures, versus Qwen3.8-27B on the same base that reasons at every step, OSWorld-50 desktop completion rose from 57.6% to 65.6% and time per task fell from 307 seconds to 76 seconds; WebArena-282 rose from 54.3% to 62.8% and fell from 134 seconds to 33 seconds. The post says weights and training data are open under Apache 2.0, about 57GB. It also notes these are the authors' own tests, with no independent reproduction yet; the release is an inference backend rather than a ready desktop app; measured VRAM use was about 63GB; and game-task completion fell from 63.6% to 54.6%.

**为什么重要 / Why it matters**

- 中文：这是一个带作者自测和限制说明的开源电脑操作智能体结果，关系到智能体能否把常规点击做成不必逐步推理。
- EN: It is an open-source computer-use agent result, with the post's own limits, and it bears on whether routine clicks can skip step-by-step reasoning.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. The New Stack：在 Letta 的 FrontierMemory 测试中，Claude 写出的记忆把开源 Kimi 智能体通过率从 6.7% 提到 77.8%

### The New Stack: on Letta's FrontierMemory benchmark, Claude-written memories lifted an open-weight Kimi agent from 6.7% to 77.8%

**来源 / Source:** The New Stack (@thenewstack) · [原帖 / Original post](https://x.com/thenewstack/status/2138953431284953182) · **分类 / Category:** AI 智能体 · 记忆 / AI agents · memory

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：The New Stack 发帖称，Claude 在不重新训练的情况下，把一个开源权重 AI 智能体的成功率从 6.7% 提升到 77.8%。其链接文章写于 2026 年 12 月 24 日，说明这是 Letta 的 FrontierMemory v1.2 基准：下游解题模型固定为 Moonshot 的开源权重模型 Kimi。文章称，Kimi 在 45 次试验中通过 3 次；让 Kimi 自己从早期会话记录生成记忆时，只通过 2 次。改用 Anthropic 的 Claude Opus 5.6 根据同样记录生成记忆后，通过次数升到 35 次，即 77.8%。文章还称，用 Gemini 4 Neon 生成的记忆让 Kimi 通过 26/45，即 57.8%，并给出生成记忆的成本差异。
- EN: The New Stack posted that Claude boosted an open-weight AI agent's success rate from 6.7% to 77.8% without retraining it. The linked article, dated December 24, 2026, describes Letta's FrontierMemory v1.2 benchmark, where the downstream solver is Moonshot's open-weight Kimi. The article says Kimi passed 3 of 45 trials, and only 2 of 45 when Kimi wrote its own memories from earlier session transcripts. When Anthropic's Claude Opus 5.6 wrote memories from those same transcripts, Kimi passed 35 of 45, or 77.8%. It also says memories written by Gemini 4 Neon led to 26 of 45 passes, or 57.8%, and it compares the cost of generating those memories.

**为什么重要 / Why it matters**

- 中文：它说明智能体记忆由谁来写，可能比执行任务的模型本身更影响结果。
- EN: It suggests that who writes an agent's memory can matter more than the model that carries out the task.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Dark-德古拉：港大 LocoMan 只用仿真数据训练人形机器人，四项真机任务平均 47.5%，技能组合最高只有 5%

### Dark-德古拉: HKU's LocoMan trained a humanoid only on simulation, averaging 47.5% on four real tasks but at most 5% on skill combinations

**来源 / Source:** Dark-德古拉 (@Darkracula) · [原帖 / Original post](https://x.com/Darkracula/status/2138945524611043751) · **分类 / Category:** 机器人 · 研究 / Robotics · research

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Dark-德古拉发帖称，香港大学罗平等人做的 LocoMan 覆盖 121 项任务，训练数据全部来自仿真，没有使用真机遥操作。帖文称，四项任务的真机平均成功率是 47.5%；换物体那组最高 40%，把学过的技能组合起来时最高只有 5%。同一帖还提到 MM-Hand 1.0：物料成本控制在四位数以内，21 个自由度，每根手指可单独拆换；以及 PickMan 在超市采集上万种物品后抽 100 件测试，首次抓取 87%，三次内 95%。这些数字是帖文转述。
- EN: Dark-德古拉 posted that LocoMan, from Luo Ping and colleagues at the University of Hong Kong, covers 121 tasks and was trained entirely on simulation data, with no real-robot teleoperation. The post says the real-robot average success rate on four tasks was 47.5%; the object-change group reached at most 40%, and combining learned skills reached at most 5%. The same post mentions MM-Hand 1.0, with materials cost kept to four digits, 21 degrees of freedom, and fingers that can be replaced one by one, and PickMan, which collected over 10,000 supermarket items and, on a sample of 100, grasped 87% on the first try and 95% within three tries. These figures are as relayed in the post.

**为什么重要 / Why it matters**

- 中文：它把人形机器人单点技能和技能组合的差距摆出来，便于判断仿真训练离真实组合任务还有多远。
- EN: It separates single-skill transfer from simulation from the much lower success when skills are combined, which matters for humanoid progress.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 何小鹏：2026 年 IRON 走下自动化产线，2027 年目标让机器人进入展厅、机场等日常场景

### Xiaopeng He: IRON walked off an automated production line in 2026, and XPENG aims to put robots into daily settings in 2027

**来源 / Source:** Xiaopeng He (@xiaopenghexpeng) · [原帖 / Original post](https://x.com/xiaopenghexpeng/status/2138952094858023139) · **分类 / Category:** 机器人 · 公司动态 / Robotics · company update

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：何小鹏发布新年帖，称 2026 年是小鹏的突破之年：团队 3.5 万人，业务覆盖 85 个国家和地区；12 月交付 60,252 辆，同比增长 61%，并创下当月、当季和全年纪录。他称物理 AI 方面，IRON 走下自动化产线，并在广州车展亮相，小鹏 Robotaxi 也在广州向公众开放。他写道，2027 年将推出新的全球车型，目标海外销量翻倍以上，并在欧洲、东南亚、中东等地推出 NGP；机器人会进入日常生活，可能在展厅或机场看到它们工作。
- EN: Xiaopeng He posted a New Year note saying 2026 was a breakthrough year for XPENG: 35,000 team members, presence in 85 countries and regions, and 60,252 deliveries in December, up 61% from a year earlier, with records for the month, quarter, and year. On Physical AI, he said IRON walked off the automated production line and debuted at Guangzhou auto shows, and that XPENG Robotaxi opened to the public in Guangzhou. For 2027 he said XPENG will launch new global models, target overseas sales to more than double, and aim to roll out NGP across Europe, Southeast Asia, the Middle East, and beyond. He wrote that robots will step into daily life, and that one might be seen working in a showroom or at an airport.

**为什么重要 / Why it matters**

- 中文：这是小鹏负责人本人对人形机器人 IRON 产线和 2027 年落地场景的表述，属于机器人公司的一手动态。
- EN: It is XPENG's own account of the IRON humanoid leaving a production line and of where the company says robots may appear in 2027.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Daily AI Hacks：YouTube Shorts 增加“Edit in Canva”按钮，并称新增 2 万多个 Shorts 模板

### Daily AI Hacks: YouTube Shorts added an "Edit in Canva" button, with 20,000+ new Shorts templates

**来源 / Source:** Daily AI Hacks (@DailyAI_Hacks) · [原帖 / Original post](https://x.com/DailyAI_Hacks/status/2138955615208886328) · **分类 / Category:** 视频创作 · YouTube Shorts / Video creation · YouTube Shorts

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Daily AI Hacks 发帖称，YouTube Shorts 现在有“Edit in Canva”按钮：看到基于免费 Canva 模板制作的 Short，点一下就能打开该模板进行再创作，并可以从 Canva 一键发布回自己的频道。帖文还称新增了 20,000 多个 Shorts 模板，可以从现成样式开始，而不是空白画布。
- EN: Daily AI Hacks posted that YouTube Shorts now has an "Edit in Canva" button: if a Short was built on a free Canva template, tapping it opens that template ready to remix, and the result can be published back to the channel in one click from Canva. The post also says there are 20,000+ new Shorts templates, so a creator can start from a look rather than a blank canvas.

**为什么重要 / Why it matters**

- 中文：这直接关系到 Shorts 的制作流程：模板可以在 Canva 里改完再发回频道。
- EN: It is a Shorts production change: a template can be remixed in Canva and published back to the channel.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
