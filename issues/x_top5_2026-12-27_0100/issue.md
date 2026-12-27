# X 每小时 Top 5 精选（2026-12-26 18:14 MST） / X Hourly Top 5 Digest (Dec 26, 2026 · 6:14 PM MST)

**2026年12月26日 · 17:14 - 18:14 MST（12月27日 00:14 - 01:14 UTC）** · Dec 26, 2026 · 5:14 PM - 6:14 PM MST (Dec 27, 00:14 - 01:14 UTC)  
生成时间 / Created: 2026-12-27T01:19:34+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 宾大 CanonMimic 统一人形机器人接口 · 宇树 G1 成本与招股书拆解 · 韩国人形机器人 ETF 一个月涨超 10% · WEDex 双手机器人评测 · 德州农工 STARS 拆主板  
> Penn CanonMimic unifies humanoid interfaces · Unitree G1 cost and IPO prospectus breakdown · South Korean humanoid ETFs up over 10% in a month · WEDex dual-hand robot benchmark · Texas A&M STARS motherboard disassembly

_统计窗口：2026年12月26日 17:14 至 18:14 MST（2026-12-27 00:14 - 01:14 UTC），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接和已报道过的同一事件。_  
_Window: Dec 26, 5:14 PM - 6:14 PM MST (2026-12-27T00:14:04Z - 2026-12-27T01:14:04Z), selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues and stories already covered._

## 目录 / Contents

1. [loveCD：宾夕法尼亚大学 CanonMimic 统一人形机器人接口，仿真中同一策略控制 16 款未见过的人形机器人，零样本动作跟踪成功率 94.4% / loveCD: Penn's CanonMimic unifies humanoid interfaces so one policy controls 16 unseen humanoids in simulation, with 94.4% zero-shot motion-tracking success](#item_01)
2. [Mike (No Milk)：拆解宇树 G1 的制造成本与 2026 年招股书，称 23 个关节执行器合计约 3,840 美元，人形收入仍主要来自高校和实验室 / Mike (No Milk): breaks down Unitree G1 build cost and the 2026 IPO prospectus, saying 23 joint actuators cost about $3,840 and most humanoid revenue still comes from universities and labs](#item_02)
3. [John Koetsier：韩国每一只人形机器人 ETF 过去一个月都上涨超过 10%，散户在 CES 2027 前买入 / John Koetsier: every South Korean humanoid robot ETF gained over 10% in a month, with retail investors buying ahead of CES 2027](#item_03)
4. [Optimus Maximus：WEDex 用双手机器人测试 7 个前沿模型，覆盖 33 项日常任务和 4,305 次人工评判试验 / Optimus Maximus: WEDex tested seven frontier models on a dual-hand robot across 33 everyday tasks and 4,305 human-judged trials](#item_04)
5. [ROBOTICS.biz：德州农工 STARS 让前沿模型为自己编写拆主板手册，在五块未见过的主板上到达起始姿态的比例为 64.6% / ROBOTICS.biz: Texas A&M's STARS lets a frontier model write its own field manual for taking motherboards apart, reaching the start pose on 64.6% of approaches to five unseen boards](#item_05)

---

<a id="item_01"></a>

## 1. loveCD：宾夕法尼亚大学 CanonMimic 统一人形机器人接口，仿真中同一策略控制 16 款未见过的人形机器人，零样本动作跟踪成功率 94.4%

### loveCD: Penn's CanonMimic unifies humanoid interfaces so one policy controls 16 unseen humanoids in simulation, with 94.4% zero-shot motion-tracking success

**来源 / Source:** loveCD (@loveCDaily) · [原帖 / Original post](https://x.com/loveCDaily/status/2136993491628835173) · **分类 / Category:** 具身智能 · 跨本体控制 / Embodied AI · Cross-embodiment control

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：loveCD 发帖介绍宾夕法尼亚大学团队的论文 CanonMimic。帖文称，仅用两张 GPU、训练约一小时，同一个控制策略就能在仿真中控制 16 款从未训练过的人形机器人，零样本动作跟踪成功率达到 94.4%。帖文说，不同机器人连度量衡都没统一：同一网络输出下，一台手腕目标角度偏移 3.4°，另一台偏移 88.2°。团队统一动作尺度、传感器参考、关节零点和坐标系，并以 15 款现有机器人为模板生成 285 种虚拟本体，把关节映射到 29 个统一槽位。消融实验中，仅引入统一接口后平均成功率从 77.8% 升至 94.4%。帖文也写明，目前实验都在仿真中完成，尚未经过真机验证。
- EN: loveCD posted about CanonMimic, a paper from a University of Pennsylvania team. The post says that with two GPUs and about an hour of training, one control policy can operate 16 previously unseen humanoid robots in simulation, with a 94.4% zero-shot motion-tracking success rate. It says different robots do not even share the same measurement conventions: the same network output moved one robot's wrist target by 3.4° and another's by 88.2°. The team unified action scale, sensor reference, joint zeros, and body frames, generated 285 virtual bodies from 15 existing robots, and mapped joints into 29 shared slots. In the ablation, adding only the unified interface raised average success from 77.8% to 94.4%. The post notes that all experiments so far are in simulation and have not been verified on real robots.

**为什么重要 / Why it matters**

- 中文：跨本体泛化是人形机器人训练的核心难点。这篇帖文把“接口不统一”单独拎出来，并给出仿真消融数字，同时标明尚未真机验证。
- EN: Cross-embodiment generalization is a core humanoid-training problem. This post isolates mismatched interfaces and gives simulation ablation numbers, while noting there is no real-robot check yet.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Mike (No Milk)：拆解宇树 G1 的制造成本与 2026 年招股书，称 23 个关节执行器合计约 3,840 美元，人形收入仍主要来自高校和实验室

### Mike (No Milk): breaks down Unitree G1 build cost and the 2026 IPO prospectus, saying 23 joint actuators cost about $3,840 and most humanoid revenue still comes from universities and labs

**来源 / Source:** Mike (No Milk) (@MikewithoutMilk) · [原帖 / Original post](https://x.com/MikewithoutMilk/status/2136985825430970700) · **分类 / Category:** 人形机器人 · 成本与招股书 / Humanoid robots · Cost and IPO filing

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Mike (No Milk) 发帖称，在一段中文访谈里，宇树创始人王兴兴解释 G1 人形机器人制造成本为 5,800 美元，R1 售价 4,100 美元。帖文说作者核对了宇树 2026 年 IPO 招股书和 G1 硬件拆解：G1 的 23 个关节使用自研准直驱电机和两级行星齿轮，每个关节约 167 美元，23 个执行器合计约 3,840 美元。帖文称，2025 年宇树 516 名员工出货 5,215 台确认收入的人形机器人和约 23,000 台四足机器人，收入 2.37 亿美元，毛利率 60.1%，调整后净利润 8,250 万美元。帖文还称，人形收入的 73.6% 来自高校和 AI 实验室，17.4% 来自商业演出，纯工厂部署不足人形销售的 7%。
- EN: Mike (No Milk) posted that, in a Mandarin interview, Unitree founder Wang Xingxing explained why the G1 humanoid costs $5,800 to build and the R1 sells for $4,100. The post says the author audited Unitree's 2026 IPO prospectus and a G1 hardware teardown: all 23 G1 joints use in-house quasi-direct-drive motors and two-stage planetary gears, at about $167 per joint, or about $3,840 for all 23 actuators. It says that in 2025 a team of 516 shipped 5,215 revenue-recognized humanoids and about 23,000 quadrupeds, with $237 million in revenue, a 60.1% gross margin, and $82.5 million in adjusted net profit. It also says 73.6% of humanoid revenue came from universities and AI labs, 17.4% from commercial shows, and pure factory-floor deployment was under 7% of humanoid sales.

**为什么重要 / Why it matters**

- 中文：把宇树的硬件成本、毛利率和客户结构放在一起，是跟踪人形机器人公司和相关板块的事实背景。只作事实参考，不构成投资建议。
- EN: Puts Unitree's hardware cost, margins, and customer mix in one place, useful factual context for following humanoid companies. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. John Koetsier：韩国每一只人形机器人 ETF 过去一个月都上涨超过 10%，散户在 CES 2027 前买入

### John Koetsier: every South Korean humanoid robot ETF gained over 10% in a month, with retail investors buying ahead of CES 2027

**来源 / Source:** John Koetsier (@johnkoetsier) · [原帖 / Original post](https://x.com/johnkoetsier/status/2136983303081365569) · **分类 / Category:** 机器人投资 · 韩国 ETF / Robot investing · Korean ETFs

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：John Koetsier 发帖称，韩国每一只人形机器人 ETF 过去一个月都上涨超过 10%，散户投资者正在 CES 2027 之前买入。帖文列出的过去一个月涨幅包括：RISE Hyundai Motor Physical AI 上涨 23.36%，RISE AI & Robot 上涨 19.03%。
- EN: John Koetsier posted that every South Korean humanoid robot ETF gained over 10% in the past month, and that retail investors are buying ahead of CES 2027. The past-month gains listed in the post include RISE Hyundai Motor Physical AI at 23.36% and RISE AI & Robot at 19.03%.

**为什么重要 / Why it matters**

- 中文：韩国人形机器人 ETF 的近期涨幅，是机器人投资情绪的事实背景，可与用户关注的 562500、ROBT 和 KOID 对照着看。只作事实参考，不构成投资建议。
- EN: Recent gains in South Korean humanoid ETFs are factual context on robotics-market sentiment, alongside the 562500, ROBT, and KOID funds you follow. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Optimus Maximus：WEDex 用双手机器人测试 7 个前沿模型，覆盖 33 项日常任务和 4,305 次人工评判试验

### Optimus Maximus: WEDex tested seven frontier models on a dual-hand robot across 33 everyday tasks and 4,305 human-judged trials

**来源 / Source:** Optimus Maximus (@OptimusMXS) · [原帖 / Original post](https://x.com/OptimusMXS/status/2136983402725134819) · **分类 / Category:** 人形机器人 · 灵巧操作评测 / Humanoid robots · Dexterity benchmark

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Optimus Maximus 发帖称，WEDex 在一台双手、五指机器人上测试了 7 个前沿模型，覆盖 33 项日常任务和 4,305 次由人工评判的试验。帖文说，12 月 25 日的画面包括笔记本电脑打字和单手点击笔。帖文把灵巧操作称为这项评测的重点。
- EN: Optimus Maximus posted that WEDex tested seven frontier models on a dual-hand, five-fingered robot across 33 everyday tasks and 4,305 human-judged trials. The post says footage from December 25 shows laptop typing and one-handed pen clicks, and calls dexterity the benchmark.

**为什么重要 / Why it matters**

- 中文：双手灵巧操作是人形机器人从演示走向实用的关键能力，这项多模型评测提供了一个可对照的测试规模。
- EN: Two-handed dexterity is a key step from humanoid demos to useful work. This multi-model test gives a concrete scale for comparing that skill.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. ROBOTICS.biz：德州农工 STARS 让前沿模型为自己编写拆主板手册，在五块未见过的主板上到达起始姿态的比例为 64.6%

### ROBOTICS.biz: Texas A&M's STARS lets a frontier model write its own field manual for taking motherboards apart, reaching the start pose on 64.6% of approaches to five unseen boards

**来源 / Source:** ROBOTICS.biz (@robotics_biz) · [原帖 / Original post](https://x.com/robotics_biz/status/2136990623345377772) · **分类 / Category:** 机器人研究 · 拆解操作 / Robotics research · Disassembly

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：ROBOTICS.biz 发帖称，德州农工大学的研究者让一个前沿模型为自己编写拆卸主板的现场手册。帖文说，STARS 先在一块主板上练习，随后在五块未见过的主板上，到达起始姿态的比例为 64.6%，而微调策略基线为 3.2%。帖文注明这是预印本，尚未经过同行评审，来源为 Liu 等人的 arXiv:2612.40330。
- EN: ROBOTICS.biz posted that Texas A&M researchers let a frontier model write its own field manual for taking motherboards apart. The post says STARS practiced on one board, then reached the start pose in 64.6% of approaches on five unseen boards, versus 3.2% for a fine-tuned policy baseline. It notes the work is a preprint and not peer reviewed, citing Liu et al., arXiv:2612.40330.

**为什么重要 / Why it matters**

- 中文：让模型自己写操作手册再迁移到未见过的物体，是机器人操作研究里值得跟的一条路线。帖文也标明结果仍是预印本。
- EN: Having a model write its own manipulation manual and transfer it to unseen objects is a robotics line worth following. The post also flags that the result is still a preprint.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
