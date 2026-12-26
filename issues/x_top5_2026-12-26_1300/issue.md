# X 每小时 Top 5 精选（2026-12-26 06:20 MST） / X Hourly Top 5 Digest (Dec 26, 2026 · 6:20 AM MST)

**2026年12月26日 · 05:20 MST - 06:20 MST（12月26日 12:20 - 13:20 UTC）** · Dec 26, 2026 · 5:20 AM - 6:20 AM MST (Dec 26, 12:20 - 13:20 UTC)  
生成时间 / Created: 2026-12-26T13:22:27+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> SIMON 写代码控制宇树 G1 · 潜界开源 Versal 具身基座模型 · 因时科技灵巧手 C3 轮融资 · 高端谐波减速器涨价约 20% · vLLM v0.36.0  
> SIMON writes code to control a Unitree G1 · Qianjie open-sources Versal · Inspire Robots dexterous-hand C3 round · High-end harmonic reducer prices up about 20% · vLLM v0.36.0

_统计窗口：2026年12月26日 05:20 至 06:20 MST（2026-12-26 12:20 - 13:20 UTC），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接和已报道过的同一事件。_  
_Window: Dec 26, 5:20 AM - 6:20 AM MST (2026-12-26T12:20:07Z - 2026-12-26T13:20:07Z), selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues and stories already covered._

## 目录 / Contents

1. [SIMON 让编程智能体直接写代码控制宇树 G1，新场景首次操作成功率从 34.7% 升到 77.3% / SIMON has a coding agent write the control code for a Unitree G1, lifting first-try success in new scenes from 34.7% to 77.3%](#item_01)
2. [潜界科技开源具身基座模型 Versal，同一套权重可部署到未见过的机器人，平均成功率 52.5% / Qianjie open-sources the Versal embodied base model; the same weights run on unseen robots, with a 52.5% average success rate](#item_02)
3. [因时科技完成数亿元 C3 轮融资，公司称 2025 年灵巧手交付量突破 1 万台 / Inspire Robots closes a C3 round of several hundred million yuan; the company says 2025 dexterous-hand deliveries topped 10,000](#item_03)
4. [帖文称高端谐波减速器新订单价格上涨约 20%，并点名三花、优必选和双环传动 / A post says new-order prices for high-end harmonic reducers rose about 20%, and names Sanhua, UBTECH and Shuanghuan Driveline](#item_04)
5. [vLLM v0.36.0 发布：Rust 前端原生支持 Anthropic /v1/messages，并加入 Qwen4 MoE / vLLM v0.36.0 ships native Anthropic /v1/messages support in its Rust frontend, plus Qwen4 MoE](#item_05)

---

<a id="item_01"></a>

## 1. SIMON 让编程智能体直接写代码控制宇树 G1，新场景首次操作成功率从 34.7% 升到 77.3%

### SIMON has a coding agent write the control code for a Unitree G1, lifting first-try success in new scenes from 34.7% to 77.3%

**来源 / Source:** 秀儿哥 (@LiuGuang710820) · [原帖 / Original post](https://x.com/LiuGuang710820/status/2136801974754619414) · **分类 / Category:** 人形机器人 · 具身智能 / Humanoid Robots · Embodied AI

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：帖文介绍斯坦福、伊利诺伊大学厄巴纳-香槟分校与 Amazon FAR 的 SIMON。它不做遥操作采集，也不微调模型权重，而是让编程智能体现场写出 50Hz 的全身关节控制 Python 代码，再交给底层追踪器 HERO-S 在物理环境中执行。若抓空或碰倒物体，智能体会对比规划轨迹与实际执行的偏差，把教训写成文字经验再改代码。帖文称，新场景首次操作成功率从 34.7% 升到 77.3%，在 1,856 个仿真场景中从零通关率达到 98.4%。视频里还展示了宇树 G1 插花、钻过矮桌和上楼梯。
- EN: The post describes SIMON, from Stanford, the University of Illinois Urbana-Champaign, and Amazon FAR. It skips teleoperation data collection and weight fine-tuning. A coding agent writes 50 Hz whole-body joint-control Python on the spot, and a low-level tracker called HERO-S runs that code in the physical environment. When a grasp misses or an object is knocked over, the agent compares the planned path with what the robot actually did, stores the lesson as text, and revises the code. The post says first-try success in new scenes rose from 34.7% to 77.3%, and that the from-scratch pass rate across 1,856 simulated scenes reached 98.4%. The video shows a Unitree G1 arranging flowers, crawling under a low table, and climbing stairs.

**为什么重要 / Why it matters**

- 中文：这是一条具体的人形机器人研究方法：用写代码、改代码代替端到端微调，并给出了成功率和场景数量，和具身智能、编程智能体都直接相关。
- EN: It is a concrete humanoid-robot method: writing and revising code instead of end-to-end fine-tuning, with success rates and a scene count attached. It sits at the overlap of embodied AI and coding agents.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 潜界科技开源具身基座模型 Versal，同一套权重可部署到未见过的机器人，平均成功率 52.5%

### Qianjie open-sources the Versal embodied base model; the same weights run on unseen robots, with a 52.5% average success rate

**来源 / Source:** Chen (@chenYijl) · [原帖 / Original post](https://x.com/chenYijl/status/2136808027357372857) · **分类 / Category:** 具身智能 · 开源模型 / Embodied AI · Open Models

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：帖文称潜界科技开源具身基座模型 Versal，公开了三个版本的权重并开放 API。同一份权重不用针对机型微调，就能部署在天机、逐际动力 LimX 等机器人上。预训练数据全部来自公开数据集，清洗后保留 21,446 小时示范数据。评测覆盖多款机器人和多项真机任务。在没见过的天机和 LimX 上，平均成功率为 52.5%，团队自报比第二名 Poke Aurora 的 33.4% 高 19.1 个百分点。帖文也指出，五成出头的成功率意味着近半数任务仍会失败。
- EN: The post says Qianjie open-sourced Versal, an embodied base model, releasing weights for three versions and an API. The same weights can be deployed on robots such as Tianji and LimX without per-robot fine-tuning. Pretraining data came entirely from public datasets, and 21,446 hours of demonstrations remained after cleaning. Evaluation covered several robots and real-robot tasks. On the unseen Tianji and LimX robots, the average success rate was 52.5%, which the team says is 19.1 percentage points above the runner-up, Poke Aurora, at 33.4%. The post also notes that a success rate just over half means nearly half of tasks still fail.

**为什么重要 / Why it matters**

- 中文：跨机型、不微调就能部署的开源具身模型，关系到机器人基础模型能否降低换硬件的成本；帖文同时给出了成功率和局限。
- EN: An open embodied model that runs across robot bodies without fine-tuning bears on whether robot foundation models can cut the cost of changing hardware. The post gives both the success rate and the limitation.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 因时科技完成数亿元 C3 轮融资，公司称 2025 年灵巧手交付量突破 1 万台

### Inspire Robots closes a C3 round of several hundred million yuan; the company says 2025 dexterous-hand deliveries topped 10,000

**来源 / Source:** arraby (@arraby4joy) · [原帖 / Original post](https://x.com/arraby4joy/status/2136804176822935603) · **分类 / Category:** 机器人零部件 · 融资 / Robot Components · Funding

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：帖文称，因时科技 12 月 25 日宣布完成数亿元 C3 轮融资，由中国互联网投资基金和中金资本旗下基金联合领投。按公司口径，2025 年灵巧手交付量突破 1 万台，产能超过 5 万台，客户超过 2000 家，北美和欧洲已经批量出货。帖文认为，人形机器人整机还在拼演示，灵巧手这类零部件已经在拼交付。
- EN: The post says Inspire Robots (因时科技) announced on December 25 that it had closed a C3 funding round of several hundred million yuan, jointly led by the China Internet Investment Fund and a fund under CICC Capital. On the company's own figures, dexterous-hand deliveries in 2025 passed 10,000 units, capacity exceeded 50,000 units, customers numbered more than 2,000, and volume shipments had reached North America and Europe. The post argues that humanoid makers are still competing on demos, while component makers such as dexterous-hand suppliers are already competing on deliveries.

**为什么重要 / Why it matters**

- 中文：灵巧手是人形机器人供应链里的关键零部件，这笔融资和交付数字是机器人产业链的事实信息，和跟踪机器人板块有关。这不是投资建议。
- EN: Dexterous hands are a key part of the humanoid supply chain, and this funding and delivery figures are factual context for the robotics chain the user follows. This is not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 帖文称高端谐波减速器新订单价格上涨约 20%，并点名三花、优必选和双环传动

### A post says new-order prices for high-end harmonic reducers rose about 20%, and names Sanhua, UBTECH and Shuanghuan Driveline

**来源 / Source:** We Know China | China Stocks (@WeKnowCHS) · [原帖 / Original post](https://x.com/WeKnowCHS/status/2136801706805428326) · **分类 / Category:** 机器人供应链 · 零部件价格 / Robot Supply Chain · Component Prices

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：帖文称，据 12 月 24 日以来的上海供应链调研，中国精密制造企业正把高端谐波减速器的新订单价格上调约 20%，原因包括特斯拉 Optimus 试点目标推向每周 2,500 台、交期收紧。帖文点名的相关公司包括特斯拉、三花（港股 2050 / 深市 002050）、优必选（港股 9880），以及双环传动（深市 002472）。它还提出后续要看这次涨价能否维持到 2027 年一季度续约，以及 Optimus 试点出货与精密磨齿机 10 到 12 个月交付周期。这些是帖文作者的供应链说法，未见独立核实。
- EN: The post says that, based on Shanghai supply-chain checks since December 24, Chinese precision makers are raising new-order prices by about 20% on high-end harmonic reducers, as Tesla Optimus pilot targets move toward 2,500 units a week and lead times tighten. Companies it names include Tesla, Sanhua (2050 HK / 002050 SZ), UBTECH (9880 HK), and Shuanghuan Driveline (002472 SZ). It says the next things to watch are whether the increase holds into first-quarter 2027 contract renewals, and Optimus pilot shipments versus 10-to-12-month delivery times for precision gear grinders. These are the author's supply-chain claims, not independently verified here.

**为什么重要 / Why it matters**

- 中文：谐波减速器是人形机器人的核心传动件，价格和交期变化会影响机器人供应链成本。这是帖文中的事实性说法，不是投资建议。
- EN: Harmonic reducers are a core transmission part in humanoid robots, so price and lead-time changes matter for supply-chain costs. This reports what the post claims; it is not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. vLLM v0.36.0 发布：Rust 前端原生支持 Anthropic /v1/messages，并加入 Qwen4 MoE

### vLLM v0.36.0 ships native Anthropic /v1/messages support in its Rust frontend, plus Qwen4 MoE

**来源 / Source:** reyansh (@r7yansh) · [原帖 / Original post](https://x.com/r7yansh/status/2136800319631736881) · **分类 / Category:** 开源推理 · 开发工具 / Open Inference · Developer Tools

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：帖文称 vLLM v0.36.0 发布，包含 1,055 次提交、427 位贡献者。最大的开发者改动是 Rust 前端原生支持 Anthropic /v1/messages 接口，这样兼容 Claude 的编程智能体可以直接连接自托管的开放权重模型，不必再经过代理。该版本还在 NVIDIA、AMD ROCm 和 Intel XPU 上加入 Qwen4 MoE，并通过 FlashAttention 4 提供 Hopper 原生 FP8-KV 注意力。
- EN: The post says vLLM v0.36.0 is out, with 1,055 commits from 427 contributors. The biggest developer change is native Anthropic /v1/messages support in the Rust frontend, so Claude-compatible coding agents can talk directly to self-hosted open-weight models without a proxy. The release also adds Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU, plus native Hopper FP8-KV attention via FlashAttention 4.

**为什么重要 / Why it matters**

- 中文：vLLM 是常用的开放权重模型推理服务。原生兼容 Anthropic 接口，会让自托管模型和编程智能体更容易接在一起。
- EN: vLLM is a widely used serving stack for open-weight models. Native Anthropic-API compatibility makes it easier to connect self-hosted models to coding agents.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
