# X 每小时 Top 5 精选（2026-12-26 01:20 MST） / X Hourly Top 5 Digest (Dec 26, 2026 · 1:20 AM MST)

**2026年12月26日 · 00:17 MST - 01:20 MST（12月26日 07:17 - 08:20 UTC）** · Dec 26, 2026 · 12:17 AM - 1:20 AM MST (Dec 26, 07:17 - 08:20 UTC)  
生成时间 / Created: 2026-12-26T08:23:23+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> MimicNow 单卡训练人形动作库 · OpenMOSS 开源 OpenETA-RL · 小鹏动力总成副总裁转任 IRON · CMU 开源 FlashCUA · 日本 NII 开源 LLM-jp-4.2  
> MimicNow trains a humanoid motion library on one GPU · OpenMOSS open-sources OpenETA-RL · XPeng powertrain VP moves to IRON · CMU open-sources FlashCUA · Japan's NII releases LLM-jp-4.2

_统计窗口：2026年12月26日 00:17 至 01:20 MST（2026-12-26 07:17 - 08:20 UTC），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 26, 12:17 AM - 1:20 AM MST (2026-12-26T07:17:33Z - 2026-12-26T08:20:03Z), selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [MimicNow 在一张 RTX 5090 上用 15 分钟训练 129,514 个人形动作，并零样本迁移到真实宇树 G1 / MimicNow trains 129,514 humanoid motions in 15 minutes on one RTX 5090 and transfers zero-shot to a real Unitree G1](#item_01)
2. [OpenMOSS 以 Apache-2.0 开源 OpenETA-RL：从 Qwen3.8-27B 强化学习得到的机器人使用智能体 / OpenMOSS open-sources OpenETA-RL under Apache-2.0, a robot-use agent trained by reinforcement learning from Qwen3.8-27B](#item_02)
3. [小鹏动力总成中心负责人顾捷转任机器人硬件与量产，IRON 人形机器人目标 2027 年 1 月量产 / XPeng's Gu Jie leaves the EV powertrain center to lead robotics hardware and mass production, with IRON humanoid production targeted for January 2027](#item_03)
4. [CMU 开源 FlashCUA：不重训模型，电脑操作智能体单步约 100 毫秒，帖文称比 OpenAI Skydive 快约 2.3 倍 / CMU open-sources FlashCUA: without retraining, a computer-use agent runs at about 100 ms per step, which the post says is about 2.3 times faster than OpenAI Skydive](#item_04)
5. [日本国立信息学研究所开源 LLM-jp-4.2-8b-thinking：约 86 亿参数，Apache 2.0，综合分从 55.45 升到 67.14 / Japan's NII open-sources LLM-jp-4.2-8b-thinking, about 8.6B parameters under Apache 2.0, with its overall score rising from 55.45 to 67.14](#item_05)

---

<a id="item_01"></a>

## 1. MimicNow 在一张 RTX 5090 上用 15 分钟训练 129,514 个人形动作，并零样本迁移到真实宇树 G1

### MimicNow trains 129,514 humanoid motions in 15 minutes on one RTX 5090 and transfers zero-shot to a real Unitree G1

**来源 / Source:** TAAFT Research (@TAAFTResearch) · [原帖 / Original post](https://x.com/TAAFTResearch/status/2136723950407242048) · **分类 / Category:** 人形机器人 · 运动控制 / Humanoid Robots · Motion Control

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：帖文称，加州大学伯克利分校和芝加哥大学的研究者提出 MimicNow，用一个学习到的世界模型训练人形动作跟踪策略。世界模型课程比物理仿真快十倍以上地筛查整个动作库，并用基于碰撞几何的间隙约束避开腿部自碰撞。帖文称，在一张 RTX 5090 上的十次独立运行中，MimicNow 在全部动作上模拟失败为零，GPU 小时比 SuperMimic 少 78.4 倍。一个策略零样本迁移到真实宇树 G1，完成户外跑动空翻、旋转落地、起身、跳舞和网球挥拍。
- EN: The post says researchers at UC Berkeley and the University of Chicago built MimicNow, which trains one humanoid motion-tracking policy with a learned world model. A world-model curriculum screens the full motion library more than ten times faster than physics simulation, and a clearance barrier from the robot's collision geometry steers rollouts away from leg self-contact. Across ten runs on one RTX 5090, the post says MimicNow had zero simulated failures on every clip and used 78.4 times fewer GPU-hours than SuperMimic. One policy transferred zero-shot to a real Unitree G1, including an outdoor running flip, a spinning landing, standing up, dancing, and a tennis swing.

**为什么重要 / Why it matters**

- 中文：把完整人形动作库的训练压到一张消费级显卡上，并在真实 G1 上零样本跑通，直接关系到具身智能的训练成本和动作泛化。
- EN: Training a full humanoid motion library on one consumer GPU, then running it zero-shot on a real G1, speaks directly to the cost and transfer problem in embodied AI.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. OpenMOSS 以 Apache-2.0 开源 OpenETA-RL：从 Qwen3.8-27B 强化学习得到的机器人使用智能体

### OpenMOSS open-sources OpenETA-RL under Apache-2.0, a robot-use agent trained by reinforcement learning from Qwen3.8-27B

**来源 / Source:** rosclaw (@rosclaw_io) · [原帖 / Original post](https://x.com/rosclaw_io/status/2136724301566894301) · **分类 / Category:** 具身智能 · 开源机器人智能体 / Embodied AI · Open Robot Agent

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：帖文称，OpenMOSS 以 Apache-2.0 发布 η₀-RL（OpenETA-RL），首次公开提交在 12 月 25 日。它接在 OpenETA 和 ETA0-27B 之后：从 Qwen3.8-27B 出发，在仿真中用强化学习训练机器人使用智能体，不用人类示范。智能体通过编码框架工作，每轮在隔离工作区里通过 observe、set_controller、execute、submit 接口操作。README 自称：在 438 个多仿真任务上，Qwen3.8-27B 从 11.2% 升到 79.3%；未见过的套件上 LIBERO-Pro 为 82.2%，VLABench 零样本为 76.0%；在真实 Franka Research 3 上、不做真机微调，报告 86.7%，基座模型为 13.3%。
- EN: The post says OpenMOSS released η₀-RL (OpenETA-RL) under Apache-2.0, with the first public commit on Dec 25. It follows OpenETA and ETA0-27B: a robot-use agent trained from Qwen3.8-27B by reinforcement learning in simulation, with no human demonstrations. The agent works through a coding harness, and each episode uses an isolated workspace with observe, set_controller, execute, and submit. The README's own results say Qwen3.8-27B rises from 11.2% to 79.3% across 438 multi-simulator tasks, reaches 82.2% on unseen LIBERO-Pro and 76.0% zero-shot on VLABench, and scores 86.7% on a physical Franka Research 3 with no real-robot fine-tuning, versus 13.3% for the base model.

**为什么重要 / Why it matters**

- 中文：开源的仿真强化学习机器人智能体，并给出从仿真到真实机械臂的迁移数字，是具身智能工具链里值得核对的一条进展。数字来自项目自己的 README。
- EN: An open reinforcement-learning stack for robot use, with reported sim-to-real numbers on a Franka arm, is a concrete embodied-AI release. The scores are the project's own README figures.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 小鹏动力总成中心负责人顾捷转任机器人硬件与量产，IRON 人形机器人目标 2027 年 1 月量产

### XPeng's Gu Jie leaves the EV powertrain center to lead robotics hardware and mass production, with IRON humanoid production targeted for January 2027

**来源 / Source:** Nikola (@Nik03598910) · [原帖 / Original post](https://x.com/Nik03598910/status/2136724374426149097) · **分类 / Category:** 机器人公司 · 量产准备 / Robot Companies · Production Prep

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：帖文称，小鹏把动力总成副总裁调去全职负责 IRON，并把量产目标定在 1 月，认为难点已从再做一次演示，变成把同一台人形机器人稳定地造出来。该帖引用的较早帖文补充：副总裁顾捷卸任电动车动力总成中心负责人，全职负责机器人硬件与量产；团队目标是 2027 年把机器人研发人员扩到 1000 人以上，公司目标是 2027 年 1 月实现 IRON 人形机器大量产。资金来自小鹏机器人子公司 Dogotix 8 月完成的 9 亿美元融资，当时估值 63 亿美元。
- EN: The post says XPeng moved its powertrain vice president onto IRON full-time, with mass production targeted for January, and argues the hard part is now building the same humanoid twice rather than another demo. The earlier post it quotes adds that Vice President Gu Jie stepped down as head of the EV powertrain center to lead robotics hardware and mass production. His team targets growing robotics R&D past 1,000 engineers and researchers in 2027, and the company targets IRON humanoid mass production in January 2027. The hiring push draws on the $900 million round that XPeng robotics subsidiary Dogotix closed in August at a $6.3 billion valuation.

**为什么重要 / Why it matters**

- 中文：把动力总成负责人调去做人形机器大量产，是机器人公司从演示走向制造的组织信号，也是跟踪机器人板块时的产业事实，不构成投资建议。
- EN: Moving a powertrain leader onto humanoid mass production is an organizational signal that a robot maker is shifting from demos toward manufacturing. It is industry context only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. CMU 开源 FlashCUA：不重训模型，电脑操作智能体单步约 100 毫秒，帖文称比 OpenAI Skydive 快约 2.3 倍

### CMU open-sources FlashCUA: without retraining, a computer-use agent runs at about 100 ms per step, which the post says is about 2.3 times faster than OpenAI Skydive

**来源 / Source:** yupengfei (@yupengfei990919) · [原帖 / Original post](https://x.com/yupengfei990919/status/2136734909460860964) · **分类 / Category:** AI 智能体 · 电脑操作 / AI Agents · Computer Use

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：帖文称，CMU 的 Pranjal Aggarwal 开源 FlashCUA，不重新训练模型。单卡 B300 跑 Qwen4-35B 时，单步约 100 毫秒，对比测试为 219 毫秒对 504 毫秒。换成 DeepSeek-V4.1-Flash 后，OSWorld-50 与 Skydive 的 87.6% 打平，中位耗时从 13.4 秒降到 7.83 秒。但单卡只有 75.8%，要打平需要 4 张 B300，帖文认为瓶颈已经在显卡成本。
- EN: The post says CMU's Pranjal Aggarwal open-sourced FlashCUA without retraining the model. On one B300 running Qwen4-35B, a step takes about 100 ms, and a comparison is 219 ms versus 504 ms. With DeepSeek-V4.1-Flash, OSWorld-50 ties Skydive at 87.6%, while median time falls from 13.4 seconds to 7.83 seconds. A single card reaches only 75.8%, and matching the score takes four B300s, so the post says the bottleneck is now GPU cost.

**为什么重要 / Why it matters**

- 中文：电脑操作智能体的速度和硬件成本，直接影响这类工具能不能实际用起来，也和开源智能体进展有关。
- EN: Speed and GPU cost decide whether computer-use agents are practical, which matters for following AI agent tools and open releases.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 日本国立信息学研究所开源 LLM-jp-4.2-8b-thinking：约 86 亿参数，Apache 2.0，综合分从 55.45 升到 67.14

### Japan's NII open-sources LLM-jp-4.2-8b-thinking, about 8.6B parameters under Apache 2.0, with its overall score rising from 55.45 to 67.14

**来源 / Source:** JOHN (@JOHNHORE1234) · [原帖 / Original post](https://x.com/JOHNHORE1234/status/2136725711838745042) · **分类 / Category:** 开源模型 · 日本 / Open-Weight Models · Japan

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：帖文称，日本国立信息学研究所 12 月 25 日开源 LLM-jp-4.2-8b-thinking，采用 Apache 2.0，约 86 亿参数。底座没有更换，后训练加入了分领域强化学习。综合分从 55.45 升到 67.14，上一代 33B 为 65.16，与 Qwen3.5-9B 的 67.02 基本持平。FP8、GGUF 和后训练数据已经公开。
- EN: The post says Japan's National Institute of Informatics open-sourced LLM-jp-4.2-8b-thinking on Dec 25, under Apache 2.0, with about 8.6 billion parameters. The base model was not changed; post-training added domain-specific reinforcement learning. The overall score rose from 55.45 to 67.14, above the previous 33B model's 65.16 and about even with Qwen3.5-9B at 67.02. FP8, GGUF, and the post-training data are public.

**为什么重要 / Why it matters**

- 中文：一个可下载的 8B 推理模型，在自报综合分上超过自家上一代 33B，是开源权重模型里值得知道的一次发布。分数是发布方口径。
- EN: A downloadable 8B reasoning model whose reported overall score beats its own previous 33B is a notable open-weight release. The scores are the publisher's figures.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
