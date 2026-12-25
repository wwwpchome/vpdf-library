# X 平台每小时 Top 5 精选 / Hourly Top 5 X Posts

**2026年12月25日 11:19 - 12:19 MST（18:19-19:19 UTC）** · Dec 25, 11:19 AM - 12:19 PM MST  
生成时间 / Created: 2026-12-25T19:19:42Z  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> SteerWBC 人形机器人全身控制接口 · 蚂蚁 Ling 3.3-Flash 开源模型登榜 · Hako 纯 Rust 手机推理引擎 · Hugging Face CEO 谈开源定价权 · 20 个编码智能体软件工厂仓库  
> SteerWBC humanoid whole-body control · Ant Ling 3.3-Flash open-weight debut · Hako pure-Rust mobile engine · HF CEO on open-source pricing · 20 coding-agent repos

_统计窗口：2026年12月25日 11:19 - 12:19 MST（18:19-19:19 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 25, 11:19 AM - 12:19 PM MST (2026-12-25T18:19:42Z - 2026-12-25T19:19:42Z), strictly selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [BIGAI 团队发布 SteerWBC：让大模型像控制机械臂一样操控人形机器人 / SteerWBC introduces a unified, steerable whole-body control interface for humanoids](#item_01)
2. [蚂蚁 Ling 3.3-Flash 圣诞节发布，跻身 Singularity Index 开源榜第二 / Ant Group's Ling 3.3-Flash debuts at #2 on the Singularity Index open-weight leaderboard](#item_02)
3. [纯 Rust 打造的 3.17 MB 手机推理引擎 Hako 开源，加载提速 13.4 倍 / Hako launches as a 3.17 MB pure-Rust, zero-llama.cpp mobile LLM engine](#item_03)
4. [Hugging Face CEO：没有开源，闭源大模型实验室将拥有近乎无限的定价权 / Hugging Face CEO Clem Delangue on how open source caps frontier AI pricing](#item_04)
5. [20 个 GitHub 开源仓库清单：把单个编码智能体改造成五阶段软件工厂 / 20 GitHub repos that turn a solo coding agent into a 5-stage software factory](#item_05)

---

<a id="item_01"></a>

## 1. BIGAI 团队发布 SteerWBC：让大模型像控制机械臂一样操控人形机器人

### SteerWBC introduces a unified, steerable whole-body control interface for humanoids

**来源 / Source:** Siyuan Huang (@siyuanhuang95) · [原帖 / Original post](https://x.com/siyuanhuang95/status/2136533567236964497) · **分类 / Category:** 具身智能 · 人形机器人 / Embodied AI · Humanoid Robotics

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：北京通用人工智能研究院（BIGAI）机器人中心主任黄思远介绍新研究 SteerWBC，提供单一策略、多种指令模式与毫米级手腕追踪的统一全身控制（WBC）接口，支持无机器人示范到闭环 VLA 控制，让 System 1/System 2 与智能体模型可直接接入人形机器人。
- EN: BIGAI robotics director Siyuan Huang introduced SteerWBC, a unified whole-body control interface offering one policy across diverse command modes, millimeter-level wrist tracking, and closed-loop VLA control so S1/S2 and agentic models can plug into humanoids as easily as bimanual arms.

**为什么重要 / Why it matters**

- 中文：高精度、可转向的全身控制是具身大模型落地人形机器人的关键基础设施，对跟踪机器人技术演进很有参考价值。
- EN: Standardizing precise whole-body control is a core bridge between high-level embodied AI models and commercial humanoid deployment.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 蚂蚁 Ling 3.3-Flash 圣诞节发布，跻身 Singularity Index 开源榜第二

### Ant Group's Ling 3.3-Flash debuts at #2 on the Singularity Index open-weight leaderboard

**来源 / Source:** Cservid Zsombor (@follistatindev) · [原帖 / Original post](https://x.com/follistatindev/status/2136533051031367708) · **分类 / Category:** 开源模型 · 基准评测 / Open-Weight Models · Benchmarks

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Singularity Index 评测者 Cservid Zsombor 披露，蚂蚁集团 @AntLingAGI 于圣诞节发布的开源权重模型 Ling 3.3-Flash 已完成初步评测，SI 估算分约 163.77，仅略低于 DeepSeek-V4.1-Flash-1214，拿下开源权重榜单第二名。
- EN: Singularity Index researcher Cservid Zsombor reported that Ant Group's Ling 3.3-Flash released on Christmas and already posted an SI estimate of ~163.77, taking second place on the open-weight leaderboard just behind DeepSeek-V4.1-Flash-1214.

**为什么重要 / Why it matters**

- 中文：国产开源权重模型竞争持续提速，节假日新模型直接刷新榜单前列，是制作 AI 新闻双语短视频的鲜活素材。
- EN: Another major Chinese open-weight release narrowing the gap with DeepSeek right on Christmas — strong, timely material for AI news coverage.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 纯 Rust 打造的 3.17 MB 手机推理引擎 Hako 开源，加载提速 13.4 倍

### Hako launches as a 3.17 MB pure-Rust, zero-llama.cpp mobile LLM engine

**来源 / Source:** VARIEN (@varien) · [原帖 / Original post](https://x.com/varien/status/2136540666251321786) · **分类 / Category:** 端侧 AI · 开源推理 / Edge AI · Open-Source Inference

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：开发者 VARIEN 以 MIT 协议开源从零编写的纯 Rust、零 llama.cpp 手机推理引擎与 Android 应用 Hako。在 Pixel 10 Pro XL 运行同款 Qwen3-4B-Q4_K_M GGUF 对比 PocketPal AI：APK 缩小 66 倍（3.17 MB 对 209 MB）、加载快 13.4 倍（428 ms 对 5.76 s）、私有脏内存降 19 倍（174 MB 对 3.3 GB），且解码略快（8.9 对 8.67 tok/s）。
- EN: Developer VARIEN open-sourced Hako under MIT, a from-scratch pure-Rust, zero-llama.cpp inference engine and Android app. On a Pixel 10 Pro XL running Qwen3-4B-Q4_K_M GGUF vs. PocketPal AI, it cut APK size 66x (3.17 MB vs. 209 MB), loaded 13.4x faster (428 ms vs. 5.76 s), used 19x less private dirty RAM (174 MB vs. 3.3 GB), and decoded slightly faster (8.9 vs. 8.67 tok/s).

**为什么重要 / Why it matters**

- 中文：超轻量纯 Rust 引擎大幅降低端侧部署门槛，展示开源小模型在消费级移动硬件上完全离线运行的最新进展。
- EN: Dramatic footprint and memory cuts for running Qwen3-4B offline on phones highlight how fast edge AI inference is maturing.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Hugging Face CEO：没有开源，闭源大模型实验室将拥有近乎无限的定价权

### Hugging Face CEO Clem Delangue on how open source caps frontier AI pricing

**来源 / Source:** dnap (@dnapway) · [原帖 / Original post](https://x.com/dnapway/status/2136535556230394167) · **分类 / Category:** AI 产业 · 开源经济学 / AI Industry · Open-Source Economics

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：dnap 分享了 Hugging Face CEO Clément Delangue 的访谈片段。Delangue 引用 OpenRouter 研究指出，开源模型贡献了近 80% 的 Token 调用量，却仅占约 31% 的支出；这并非商业短板，而是压低 AI 成本并制衡闭源巨头定价的核心机制。
- EN: dnap shared a clip of Hugging Face CEO Clément Delangue citing an OpenRouter study where open-source models account for nearly 80% of tokens but only about 31% of spend, arguing open source acts as a counteroffer that keeps frontier labs from having 'almost infinite pricing power.'

**为什么重要 / Why it matters**

- 中文：用具体的 Token 份额与支出数据刻画开源与闭源的商业博弈，有助于理解 AI 基础设施与模型层的利润率变化。
- EN: Concrete OpenRouter token-share vs. spend numbers (~80% of tokens, ~31% of spend) give sharp market context on AI margins and open-weight economics.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 20 个 GitHub 开源仓库清单：把单个编码智能体改造成五阶段软件工厂

### 20 GitHub repos that turn a solo coding agent into a 5-stage software factory

**来源 / Source:** Dep (@0xDepressionn) · [原帖 / Original post](https://x.com/0xDepressionn/status/2136537451229593848) · **分类 / Category:** AI 智能体 · 工程工作流 / AI Agents · Engineering Workflows

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Dep 梳理了 20 个面向编码智能体的开源仓库，按“规则与技能（agents.md、harness-engineering）、编排（symphony、openai-agents）、并行构建（codex、crabbox、mcporter）、审查与安全（codex-security、oracle）、发布与监控（codex-action、CodexBar）”五阶段分组，并建议先从 agents.md、symphony 与 codex-security 入手。
- EN: Dep organized 20 GitHub repos into a five-stage pipeline—rules and skills (agents.md, harness-engineering), orchestration (symphony, openai-agents), parallel build (codex, crabbox, mcporter), review and QA (codex-security, oracle), and ship and watch (codex-action, CodexBar)—recommending agents.md, symphony, and codex-security as the starting trio.

**为什么重要 / Why it matters**

- 中文：涵盖规则规范、MCP 封装与多智能体编排的完整开源工具图谱，对搭建自动化内容与代码工作流直接实用。
- EN: A practical, structured map of agent harnesses, MCP wrappers, and multi-agent orchestration tools directly useful for building automated workflows.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
