# X 每小时 Top 5 精选（2027-01-01 02:18 MST） / X Hourly Top 5 Digest (Jan 1, 2027 · 2:18 AM MST)

**2027年1月1日 · 01:18–02:18 MST（08:18–09:18 UTC）** · Jan 1, 2027 · 1:18–2:18 AM MST (08:18–09:18 UTC)  
生成时间 / Created: 2027-01-01T09:23:34+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> Runpei Dong 用 SIMON 写出无神经网络的全身跟踪器 · MIT 韩松实验室开源 PEAR 仿真训练 · Vulcan Robotics 推出开源双臂移动机器人 Sourccey · Claude Opus 5.6 在 RoboColosseum 实物评分领先 · 2026 人形机器人融资前十中国占六席  
> Runpei Dong uses SIMON to write a whole-body tracker with no neural network · MIT's Song Han lab open-sources PEAR simulation training · Vulcan Robotics launches the open-source dual-arm mobile robot Sourccey · Claude Opus 5.6 leads RoboColosseum's physical ratings · China takes six of the top 10 humanoid funding rounds of 2026

_统计窗口：2027年1月1日 01:18 至 02:18 MST（2027-01-01T08:18:11Z - 2027-01-01T09:18:11Z）。已跳过 Optimus Gen 3、River-1-Base、Grok 5、重庆肿瘤医院人形机器人值守、小米 20 小时折箱、Donut Robotics 与 Emotiv 的 CES 演示、MiniCPM-o 5.5、Xiaomi-Robotics-2、AGIBOT NORA 等此前已发过的故事。本小时官方实验室账号没有新的原创帖。_  
_Window: Jan 1, 1:18–2:18 AM MST (2027-01-01T08:18:11Z - 2027-01-01T09:18:11Z). Skipped repeats of Optimus Gen 3, River-1-Base, Grok 5, the Chongqing cancer-hospital humanoid watch, Xiaomi's 20-hour box folding, the Donut Robotics and Emotiv CES demo, MiniCPM-o 5.5, Xiaomi-Robotics-2, AGIBOT NORA, and other stories already sent. Official lab accounts had no new original posts in this hour._

## 目录 / Contents

1. [Runpei Dong：用 SIMON 让智能体改写跟踪器代码，得到无需神经网络和 GPU 的全身跟踪器 / Runpei Dong: SIMON agents rewrote a tracker into a whole-body controller with no neural network and no GPU](#item_01)
2. [薛猫：MIT 韩松实验室开源 PEAR，用 270 亿参数推理模型在仿真里训练机器人技能再迁到真机 / 薛猫: MIT's Song Han lab open-sources PEAR, which trains robot skills in simulation with a 27B reasoning model and transfers them to real robots](#item_02)
3. [The AI Engineers：Vulcan Robotics 推出开源双臂移动机器人 Sourccey，售价 1,999 美元 / The AI Engineers: Vulcan Robotics launches Sourccey, an open-source dual-arm mobile robot priced at $1,999](#item_03)
4. [cyborgsnews：Claude Opus 5.6 在 RoboColosseum 双臂实物评分中排第一，但完成率不是最高 / cyborgsnews: Claude Opus 5.6 ranks first on RoboColosseum's physical dual-arm ratings, without the best completion rate](#item_04)
5. [robotps：AI Insider 盘点 2026 人形机器人融资前十，中国企业占六席 / robotps: AI Insider's 2026 humanoid funding top 10 includes six Chinese companies](#item_05)

---

<a id="item_01"></a>

## 1. Runpei Dong：用 SIMON 让智能体改写跟踪器代码，得到无需神经网络和 GPU 的全身跟踪器

### Runpei Dong: SIMON agents rewrote a tracker into a whole-body controller with no neural network and no GPU

**来源 / Source:** Runpei Dong (@RunpeiDong) · [原帖 / Original post](https://x.com/RunpeiDong/status/2138923164969398400) · **分类 / Category:** 机器人 · 学习 / Robotics · learning

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：研究者 Runpei Dong 发帖称，他让 SIMON 改写全身跟踪器本身。SIMON 通过写代码学习：智能体在物理仿真里尝试，查看失败，并共享笔记。这次从 Xie、Wang 与 Yue 的开源程序出发，用了 6.5 小时，尝试 51 处改动，保留 21 处，得到 3,866 行代码的全局全身跟踪器 SIMON（Heuristic HERO-S），没有神经网络，也不用 GPU。仿真中，受到 40 N·s 推撞后 3 秒内回到原位 10 厘米以内的比例为 76%，对照的 HERO-S 为 22%；MimicNow 仍更难被推倒。它在精确基座位姿下命中全部 704 个末端到达目标，在有噪声的里程计下命中 699 个；在随机化条件下完成 232 次翻转中的 132 次，是他试过的六个跟踪器里最多的。作者写明尚未上真机，并公开了代码、会话日志和本次运行的共享经验。
- EN: Researcher Runpei Dong posted that he let SIMON rewrite a whole-body tracker itself. SIMON learns by writing code: agents try things in physics, look at what failed, and share notes. Starting from an open-source program by Xie, Wang, and Yue, the run took 6.5 hours, tried 51 changes, and kept 21. The result is a global whole-body tracker, SIMON (Heuristic HERO-S), with 3,866 lines of code, no neural network, and no GPU. In simulation, after a 40 N·s shove it was within 10 cm of its place 3 seconds later in 76% of runs, versus 22% for HERO-S; MimicNow is still harder to knock over. It hit all 704 end-effector reach targets with exact base position, and 699 with noisy odometry, and finished 132 of 232 flips with randomization, the most of the six trackers he tried. He says it is not on a real robot yet, and that the code, session logs, and shared lessons from the run are open.

**为什么重要 / Why it matters**

- 中文：这是研究者本人对一种用写代码代替神经网络训练人形全身控制的公开实验，结果目前只在仿真里。
- EN: It is the researcher's own account of using code-writing agents, rather than a neural network, for humanoid whole-body control, and the results so far are simulation only.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 薛猫：MIT 韩松实验室开源 PEAR，用 270 亿参数推理模型在仿真里训练机器人技能再迁到真机

### 薛猫: MIT's Song Han lab open-sources PEAR, which trains robot skills in simulation with a 27B reasoning model and transfers them to real robots

**来源 / Source:** 薛猫 (@EeAkkzdtv) · [原帖 / Original post](https://x.com/EeAkkzdtv/status/2138915576525545768) · **分类 / Category:** 机器人 · 开源 / Robotics · open source

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：薛猫发帖介绍 PEAR，称其来自麻省理工学院韩松实验室，GitHub 约有 1500 颗星，以 Apache 2.0 开源。帖文称，项目让一个 270 亿参数的推理模型完全在虚拟环境中训练机器人技能，不依赖真人操作示范，再把学到的能力迁移到真实机器人。它支持 MuJoCo 和 Isaac Sim，用强化学习训练，支持 YAM 双臂和 SO-101 单臂，并支持分布式 GPU 训练、NVFP4 量化和在 RTX 5090 上部署。帖文称最新快速版本把思维链长度缩短约 60%，同时保持测试准确率，NVFP4 版本在单张 RTX 5090 上解码速度为每秒 410 个 token。帖文也说完整训练仍需要大规模 GPU 集群。这些是转述帖中的说法。
- EN: 薛猫 introduced PEAR, which the post says comes from Song Han's lab at MIT, has about 1,500 GitHub stars, and is open source under Apache 2.0. The post says the project trains a 27-billion-parameter reasoning model entirely in simulation, without human demonstrations, and then transfers the skills to a real robot. It supports MuJoCo and Isaac Sim, trains with reinforcement learning, supports the YAM dual-arm robot and the SO-101 single-arm robot, and supports distributed GPU training, NVFP4 quantization, and deployment on an RTX 5090. The post says the latest fast version shortens the chain of thought by about 60% while keeping its tested accuracy, and that the NVFP4 build decodes at 410 tokens per second on one RTX 5090. It also says full training still needs a large GPU cluster. These figures are from the retelling.

**为什么重要 / Why it matters**

- 中文：它介绍一套面向具身智能的开源仿真训练项目，和减少真机示范、把技能迁到真实机器人有关。
- EN: It covers an open-source simulation-training project for embodied AI, aimed at cutting human demonstrations and moving skills onto real robots.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. The AI Engineers：Vulcan Robotics 推出开源双臂移动机器人 Sourccey，售价 1,999 美元

### The AI Engineers: Vulcan Robotics launches Sourccey, an open-source dual-arm mobile robot priced at $1,999

**来源 / Source:** The AI Engineers (@theaiengineers) · [原帖 / Original post](https://x.com/theaiengineers/status/2138916701542482182) · **分类 / Category:** 机器人 · 产品 / Robotics · product

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：The AI Engineers 发帖称，Vulcan Robotics 推出 Sourccey，一台带两只手臂的开源移动机器人，售价 1,999 美元。帖文称 2026 年 12 月 30 日开始发货，首批限量 50 台。设计、原理图和软件公开，开发者可以遥操作它，并用示范训练任务。
- EN: The AI Engineers posted that Vulcan Robotics launched Sourccey, an open-source mobile robot with two arms, priced at $1,999. The post says shipping started on December 30, 2026, and the first batch is limited to 50. Designs, schematics, and software are public, and developers can teleoperate it and train tasks from demonstrations.

**为什么重要 / Why it matters**

- 中文：它是一台标价公开、资料开源的双臂移动机器人，适合关注可获得的机器人硬件和开发平台。
- EN: It is a dual-arm mobile robot with a published price and public designs, relevant to accessible robot hardware and developer platforms.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. cyborgsnews：Claude Opus 5.6 在 RoboColosseum 双臂实物评分中排第一，但完成率不是最高

### cyborgsnews: Claude Opus 5.6 ranks first on RoboColosseum's physical dual-arm ratings, without the best completion rate

**来源 / Source:** cyborgsnews (@cyborgsnews) · [原帖 / Original post](https://x.com/cyborgsnews/status/2138919423863922785) · **分类 / Category:** 机器人 · 评测 / Robotics · evaluation

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：cyborgsnews 发帖梳理 RoboColosseum 的实物双臂评测。帖文称，RoboColosseum 在 12 月 30 日宣布 Claude Opus 5.6 在 22 个模型的 Bimanual YAM Open Track 中排第一，比 Opus 5.5 高 301 个 DCR 分，任务完成率从 Opus 5.5 的 17% 升到 38%。按 12 月 31 日 10:24 UTC 的评分，Opus 5.6 为 2175.36，其后是 Claude Fable 5.2 的 1974.34、Dream Labs 的 dream-1 的 1926.94 和 Opus 5.5 的 1866.66。按完成率，dream-1 为 40.2%，Fable 5.2 为 39.1%，Opus 5.6 为 38.4%；Opus 5.6 有 177 次记录，Fable 5.2 有 379 次，dream-1 有 1,737 次。帖文说明 DCR 是难度校准的评分，不宜当成普通 Elo。
- EN: cyborgsnews reviewed RoboColosseum's physical dual-arm evaluation. The post says RoboColosseum announced on December 30 that Claude Opus 5.6 ranked first among 22 models on its Bimanual YAM Open Track, 301 DCR points above Opus 5.5, and that task completion rose from 17% with Opus 5.5 to 38% with Opus 5.6. In ratings computed at 10:24 UTC on December 31, Opus 5.6 led at 2175.36, followed by Claude Fable 5.2 at 1974.34, Dream Labs' dream-1 at 1926.94, and Opus 5.5 at 1866.66. On completion, dream-1 fully completed 40.2% of runs, Fable 5.2 39.1%, and Opus 5.6 38.4%. Opus 5.6 had 177 recorded runs, against 379 for Fable 5.2 and 1,737 for dream-1. The post notes that DCR is a difficulty-calibrated rating and should not be read as an ordinary Elo score.

**为什么重要 / Why it matters**

- 中文：它把大模型在真实双臂机器人上的评分和完成率分开看，有助于理解具身智能评测，而不是只看第一名。
- EN: It separates a model's rating from its completion rate on real dual-arm robots, which helps read embodied-AI evaluations beyond the top rank.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. robotps：AI Insider 盘点 2026 人形机器人融资前十，中国企业占六席

### robotps: AI Insider's 2026 humanoid funding top 10 includes six Chinese companies

**来源 / Source:** robotps-追图机器人导航 (@aigcooer) · [原帖 / Original post](https://x.com/aigcooer/status/2138925497228894657) · **分类 / Category:** 机器人 · 融资 / Robotics · funding

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：该账号发帖称，AI Insider 年终盘点显示，2026 年前十大已确认人形本体厂商单轮融资总额约 46.6 亿美元，中国企业占六席。帖文列出 NEURA Robotics 14 亿美元、小鹏机器人超过 9 亿美元且估值超过 63 亿美元、Apptronik 5.2 亿美元、Agile Robots 5 亿美元且估值 85 亿美元，以及银河通用、自变量机器人、星动纪元、逐际动力、智平方等中国企业。这是融资事实的转述，不是投资建议。
- EN: The account posted that AI Insider's year-end roundup puts the combined largest confirmed single rounds of the top 10 humanoid makers in 2026 at about $4.66 billion, with six Chinese companies on the list. It names NEURA Robotics at $1.4 billion, XPeng Robotics at over $900 million with a valuation above $6.3 billion, Apptronik at $520 million, and Agile Robots at $500 million with a valuation of $8.5 billion, plus Chinese companies including 银河通用, 自变量机器人, 星动纪元, 逐际动力, and 智平方. This is a retelling of funding figures, not investment advice.

**为什么重要 / Why it matters**

- 中文：它汇总 2026 年人形机器人大额融资和中国厂商占比，是机器人产业和相关投资的背景事实，不是投资建议。
- EN: It summarizes large 2026 humanoid funding rounds and the share of Chinese makers, as industry context for robotics investing. It is not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
