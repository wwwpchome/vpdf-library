# X 每小时 Top 5 精选（2026-12-28 01:18 MST） / X Hourly Top 5 Digest (Dec 28, 2026 · 1:18 AM MST)

**2026年12月28日 · 00:18 - 01:18 MST（12月28日 07:18 - 08:18 UTC）** · Dec 28, 2026 · 12:18 AM - 1:18 AM MST (Dec 28, 07:18 - 08:18 UTC)  
生成时间 / Created: 2026-12-28T08:20:31+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 原力灵机开源 50 亿参数机器人模型 DM1-Flash · 港股智谱、MiniMax 盘中下跌 · SHADOW 让宇树 G1 适应楼梯和扰动 · 灵童机器人近亿元 Pre-A · Isolate-Bench 测试化工厂阀门隔离规划  
> Dexmal open-sources the 5B robot model DM1-Flash · Zhipu and MiniMax fall in Hong Kong trading · SHADOW adapts a Unitree G1 to stairs and disturbances · Lingtong Robotics raises a Pre-A of nearly 100 million yuan · Isolate-Bench tests valve-isolation planning for chemical plants

_统计窗口：2026年12月28日 00:18 至 01:18 MST（2026-12-28T07:18:08Z - 2026-12-28T08:18:08Z）。已跳过此前推送过的同一事件，包括宇树 G1-D 西班牙车间、优必选累计 5000 台、MIT + No Claude 许可、黄仁勋称英伟达要做前沿模型公司、Figure 400 台机器人循环，以及蚂蚁 Ling-3.3-flash。_  
_Window: Dec 28, 12:18 AM - 1:18 AM MST (2026-12-28T07:18:08Z - 2026-12-28T08:18:08Z). Stories already sent were skipped, including the Unitree G1-D workshop in Spain, UBTech's 5,000th industrial humanoid, the MIT + No Claude license, Jensen Huang saying NVIDIA will become a frontier model company, Figure's 400-robot loop, and Ant Group's Ling-3.3-flash._

## 目录 / Contents

1. [Fajar M Reza：原力灵机今日开源约 50 亿参数机器人模型 DM1-Flash / Fajar M Reza: Dexmal open-sourced the roughly 5B robot model DM1-Flash today](#item_01)
2. [思维怪怪：港股大模型股下跌，智谱盘中跌超 15%，MiniMax 跌超 9% / 思维怪怪: Hong Kong model stocks fell, with Zhipu down more than 15% intraday and MiniMax down more than 9%](#item_02)
3. [智东西：香港具身智能实验室的 SHADOW 让宇树 G1 完成楼梯翻滚和抗扰动动作 / 智东西: Hong Kong Embodied AI Lab's SHADOW puts a Unitree G1 through stair flips and disturbance recovery](#item_03)
4. [XiaoDong：桌面人形机器人公司灵童机器人完成近亿元 Pre-A 轮 / XiaoDong: Desktop humanoid maker Lingtong Robotics closed a Pre-A round of nearly 100 million yuan](#item_04)
5. [Yuqing Dai：Isolate-Bench 测试模型能否为化工厂泄漏规划安全的阀门隔离 / Yuqing Dai: Isolate-Bench tests whether models can plan safe valve isolation for a chemical-plant leak](#item_05)

---

<a id="item_01"></a>

## 1. Fajar M Reza：原力灵机今日开源约 50 亿参数机器人模型 DM1-Flash

### Fajar M Reza: Dexmal open-sourced the roughly 5B robot model DM1-Flash today

**来源 / Source:** Fajar M Reza (@FReza1984) · [原帖 / Original post](https://x.com/FReza1984/status/2137455762754744579) · **分类 / Category:** 机器人 · 开源模型 / Robotics · open model

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：Fajar M Reza 介绍原力灵机（Dexmal）12 月 28 日发布并开源的 DM1-Flash，称其为约 50 亿参数、Apache-2.0 的机器人基础模型，推理放在控制回路里。同一检查点可在 Thinking 模式（每个动作块前先做短规划）或 Non-Thinking 模式（更低延迟）下运行。帖文援引 Dexmal 自测：178 项真机任务、每项三种布局、共 534 次试验，成功 336 次，成功率 62.92%，高于 DM0.5 的 24.16% 和 Skydive 的 34.27%；GPT-6.3 Astra 仍以 74.16% 领先。DM1-Flash 每次成功平均 64.25 秒、每小时 24.86 次成功，Astra 为 1,028.37 秒和每小时 2.26 次。关闭推理后成功率降至 54.87%。作者写明这些评测和数据配比是厂商自报，自己没有运行模型或机器人。
- EN: Fajar M Reza describes DM1-Flash, which Dexmal released and open-sourced on December 28, as a roughly 5B-parameter Apache-2.0 robot foundation model with reasoning inside the control loop. The same checkpoint can run in Thinking mode, making a short plan before each action chunk, or Non-Thinking mode for lower latency. Citing Dexmal's own tests, the post says that across 178 real-robot tasks, three layouts each, and 534 trials, DM1-Flash succeeded 336 times, or 62.92%, versus 24.16% for DM0.5 and 34.27% for Skydive, while GPT-6.3 Astra still led at 74.16%. DM1-Flash averaged 64.25 seconds per success and 24.86 successes per hour, against 1,028.37 seconds and 2.26 per hour for Astra. Turning reasoning off dropped DM1-Flash to 54.87%. The author says the evaluations and data mix are maker-reported and that they have not run the model or the robots.

**为什么重要 / Why it matters**

- 中文：这是本小时新出现的开源机器人基础模型，带有真机成功率和速度对比，属于具身智能和机器人模型进展。数字来自厂商自测。
- EN: It is a new open robot foundation model from this hour, with maker-reported real-robot success and speed comparisons relevant to embodied AI.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 思维怪怪：港股大模型股下跌，智谱盘中跌超 15%，MiniMax 跌超 9%

### 思维怪怪: Hong Kong model stocks fell, with Zhipu down more than 15% intraday and MiniMax down more than 9%

**来源 / Source:** 思维怪怪 (@0xLogicrw) · [原帖 / Original post](https://x.com/0xLogicrw/status/2137450074074747177) · **分类 / Category:** AI 公司 · 市场 / AI companies · market

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：思维怪怪称，12 月 28 日港股大模型股普跌，智谱盘中跌超 15%，MiniMax 跌超 9%。帖文把智谱的压力与 2027 年 1 月 8 日上市一周年解禁，以及市场押注的约 3 万亿参数新旗舰迟迟未发布联系起来。帖文援引公众号「长焦 Focus」转述的卖方电话会消息称，这款原定 10 月底推出的模型已多次延期，公司目前预计 2027 年春节前后发布，命名在 GLM-5.5 与 6.0 之间未定。帖文还称，延期与海外算力租赁受政策影响有关，并提到具身智能训练数据不足。据帖文，智谱内部把 2027 年 ARR 目标定为 100 亿美元、毛利率目标 50%，并称 11 月底 ARR 已达 28 亿至 29 亿美元。这些内部说法来自帖文转述，不是公司公告。
- EN: 思维怪怪 says Hong Kong-listed model stocks fell broadly on December 28, with Zhipu down more than 15% intraday and MiniMax down more than 9%. The post links the pressure on Zhipu to a lockup expiry on January 8, 2027, one year after listing, and to a roughly 3-trillion-parameter flagship the market expected this month that has not appeared. Citing a WeChat account, 长焦 Focus, which relayed a sell-side call, the post says people inside Zhipu indicated the model originally planned for late October has been delayed several times and is now expected around the 2027 Spring Festival, with the name still unsettled between GLM-5.5 and 6.0. The post also ties the delay to policy limits on overseas compute leasing and to a shortage of embodied-AI training data. It says Zhipu internally set a 2027 ARR target of $10 billion and a 50% gross-margin target, and that ARR at the end of November was $2.8 billion to $2.9 billion. Those internal figures are the post's relay, not a company filing.

**为什么重要 / Why it matters**

- 中文：这是本小时关于 AI 模型公司股价和未发布旗舰延期的事实转述，可作为行业背景。不是投资建议。
- EN: It relays this hour's reported drop in AI-model stocks and a delayed flagship, as factual industry context. It is not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 智东西：香港具身智能实验室的 SHADOW 让宇树 G1 完成楼梯翻滚和抗扰动动作

### 智东西: Hong Kong Embodied AI Lab's SHADOW puts a Unitree G1 through stair flips and disturbance recovery

**来源 / Source:** 智东西China AI News (@Chinazhidx) · [原帖 / Original post](https://x.com/Chinazhidx/status/2137455050209513762) · **分类 / Category:** 机器人 · 具身智能 / Robotics · embodied AI

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：智东西 China AI News 介绍香港具身智能实验室的 SHADOW，称它让宇树 G1 做出楼梯上翻滚、多次被踢后恢复、在全身遥操作下搬运变化负载，以及被拉或被踢时仍保持抓握等动作。帖文说，SHADOW 只用 44 段平地参考动作训练，借助地形感知奖励和接触信息梯度适应楼梯和粗糙地形，没有使用针对特定地形的动作数据。
- EN: 智东西 China AI News describes SHADOW from Hong Kong Embodied AI Lab, saying it puts a Unitree G1 through flipping on stairs, recovering from repeated kicks, carrying changing loads under whole-body teleoperation, and keeping its grip while being pulled or kicked. The post says SHADOW was trained on just 44 flat-ground reference clips and adapts to stairs and rough terrain using terrain-aware rewards and contact-informed gradients, with no terrain-specific motion data.

**为什么重要 / Why it matters**

- 中文：这是人形机器人在复杂地形和外部扰动下的控制演示，和具身智能、宇树相关进展有关。
- EN: It is a humanoid-control demo on stairs and under outside disturbances, relevant to embodied AI and Unitree.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. XiaoDong：桌面人形机器人公司灵童机器人完成近亿元 Pre-A 轮

### XiaoDong: Desktop humanoid maker Lingtong Robotics closed a Pre-A round of nearly 100 million yuan

**来源 / Source:** XiaoDong (@haishenling) · [原帖 / Original post](https://x.com/haishenling/status/2137455332724981805) · **分类 / Category:** 机器人 · 融资 / Robotics · funding

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：XiaoDong 援引 36氪称，做桌面人形机器人的灵童机器人刚完成近亿元 Pre-A 轮，投资方为西湖科创投和清智资本。帖文说，首款产品「念」高约 60 厘米，能站、走、蹲、跳舞，并可换脸换装；新款 FR-NIA 更小，是 11 英寸半身，硅胶脸会动，没有屏幕。帖文称资金将用于建厂和 IP 合作，并表示下一步要看能否真正交付。
- EN: XiaoDong, citing 36Kr, says Lingtong Robotics, which makes desktop humanoid robots, has closed a Pre-A round of nearly 100 million yuan, backed by Westlake Innovation Capital and Qingzhi Capital. The post says its first product, 「念」, is about 60 cm tall and can stand, walk, squat, and dance, and can change faces and outfits. A newer model, FR-NIA, is smaller: an 11-inch half-body with a moving silicone face and no screen. The post says the money will go to building a factory and IP partnerships, and that the next test is whether the company can actually deliver.

**为什么重要 / Why it matters**

- 中文：这是桌面人形机器人公司的融资消息，属于机器人公司和产业链的事实背景。不是投资建议。
- EN: It is funding news about a desktop humanoid company, factual context on robotics companies. It is not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Yuqing Dai：Isolate-Bench 测试模型能否为化工厂泄漏规划安全的阀门隔离

### Yuqing Dai: Isolate-Bench tests whether models can plan safe valve isolation for a chemical-plant leak

**来源 / Source:** Yuqing Dai (@YuqingDai98) · [原帖 / Original post](https://x.com/YuqingDai98/status/2137463088454701559) · **分类 / Category:** 机器人 · 评测 / Robotics · evaluation

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Yuqing Dai 称团队在做人形机器人，用于操作化工厂阀门。在机器人于泄漏时接触阀门之前，AI 规划器需要判断哪些阀门真正能切断流动，同时避免让泵憋压、误信止回阀或调节阀，或派机器人去够不到的高处阀门。帖文介绍 Isolate-Bench，并给出早期 20 题切片上 6 个模型的结果：6 个模型在 L1 拓扑查询上都是 5/5。在 L2+L3 安全隔离率（n=15）上，Kimi-K3.1-Pro 和 Qwen4-Max 为 15/15，GLM-5.4 为 14/15，Gemini Robotics ER 2 为 13/15，朴素止回/调节基线为 9/15，DeepSeek-V4-Pro 为 8/15，Gemini-3.5-Flash-Lite 为 3/15。漏掉一条未关闭通路即记 0%。
- EN: Yuqing Dai says the team is building humanoid robots to operate valves in chemical plants. Before a robot touches a valve during a leak, an AI planner has to figure out which valves actually stop the flow, without dead-heading pumps, trusting check or control valves, or sending a robot to an overhead valve it cannot reach. The post introduces Isolate-Bench and reports six models on an early 20-item slice. All six scored 5/5 on L1 topology queries. On the L2+L3 safe isolation rate (n=15), Kimi-K3.1-Pro and Qwen4-Max scored 15/15, GLM-5.4 14/15, Gemini Robotics ER 2 13/15, a naive check/control baseline 9/15, DeepSeek-V4-Pro 8/15, and Gemini-3.5-Flash-Lite 3/15. Missing one open path scores 0%.

**为什么重要 / Why it matters**

- 中文：这是面向人形机器人工业操作的规划评测，比较了多个模型在安全隔离任务上的表现，属于具身智能的具体进展。
- EN: It is a planning benchmark for industrial humanoid work, comparing models on safe valve isolation, a concrete embodied-AI result.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
