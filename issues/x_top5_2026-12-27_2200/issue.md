# X 每小时 Top 5 精选（2026-12-27 15:15 MST） / X Hourly Top 5 Digest (Dec 27, 2026 · 3:15 PM MST)

**2026年12月27日 · 14:15 - 15:15 MST（12月27日 21:15 - 22:15 UTC）** · Dec 27, 2026 · 2:15 PM - 3:15 PM MST (Dec 27, 21:15 - 22:15 UTC)  
生成时间 / Created: 2026-12-27T22:19:47+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> MiniMax M4 协助设计稀疏注意力加速芯片 · 特朗普不签署但允许芯片出口管制法案生效 · BlueDiver 开源电脑操作智能体 · 特斯拉专利把 Optimus 电池壳做成结构脊柱 · StarDive 用中文语音控制电脑  
> MiniMax M4 helps design a sparse-attention accelerator · Trump will not sign a chip-export bill but lets it become law · BlueDiver open-source computer-use agent · Tesla patent makes Optimus's battery case a structural spine · StarDive controls a computer with Mandarin voice

_统计窗口：2026年12月27日 14:15 至 15:15 MST（2026-12-27T21:15:49Z - 2026-12-27T22:15:49Z）。已跳过此前推送过的帖文和同一事件，包括 Perplexity 限时免费用 DeepSeek Flash、优必选累计下线 5000 台、地平线与比亚迪合作、川崎重工 CEO 对工厂人形机器人的评论，以及 Telegram TinyASR。也跳过了没有来源的说法和营销帖。_  
_Window: Dec 27, 2:15 PM - 3:15 PM MST (2026-12-27T21:15:49Z - 2026-12-27T22:15:49Z). Posts and stories already sent were skipped, including Perplexity waiving fees for DeepSeek Flash, UBTECH's cumulative 5,000 industrial humanoids, the Horizon Robotics and BYD pact, Kawasaki's CEO on factory humanoids, and Telegram TinyASR. Unsourced claims and promotional posts were also skipped._

## 目录 / Contents

1. [David Hendrickson：MiniMax 用 M4 协助设计 55nm 稀疏注意力加速芯片，并在 FPGA 上验证 / David Hendrickson: MiniMax used M4 to help design a 55nm sparse-attention accelerator, then validated it on FPGAs](#item_01)
2. [阿纳多卢通讯社：特朗普不签署收紧对华芯片出口管制的法案，但允许其在没有签名的情况下生效 / Anadolu English: Trump will not sign a bill tightening chip export controls, but will let it become law without his signature](#item_02)
3. [Alberto 发布 BlueDiver：基于 Qwen4-35B-A3B 的开源电脑操作智能体，可部署在 Reactor Serve 上 / Alberto introduces BlueDiver, an open-source computer-use agent on Qwen4-35B-A3B, deployed on Reactor Serve](#item_03)
4. [Royden D'Souza：特斯拉专利申请把 Optimus 躯干电池壳做成承重脊柱 / Royden D'Souza: a Tesla patent application makes Optimus's torso battery case the load-bearing spine](#item_04)
5. [华林AI：starixs 开源 StarDive，可用中文语音控制 Mac 和 Windows / 华林AI: starixs open-sourced StarDive, which can control Mac and Windows with Mandarin voice](#item_05)

---

<a id="item_01"></a>

## 1. David Hendrickson：MiniMax 用 M4 协助设计 55nm 稀疏注意力加速芯片，并在 FPGA 上验证

### David Hendrickson: MiniMax used M4 to help design a 55nm sparse-attention accelerator, then validated it on FPGAs

**来源 / Source:** David Hendrickson (@TeksEdge) · [原帖 / Original post](https://x.com/TeksEdge/status/2137307548483264924) · **分类 / Category:** AI 新闻 · 芯片设计 / AI news · chip design

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：David Hendrickson 发帖称，MiniMax 与中国科学院合作，为其 MiniMax Sparse Attention 开发专用硬件加速器。人类工程师确定架构后，把论文和硬件规格交给 MiniMax M4。帖文称，M4 通过 MiniMax Code 编写 RTL、生成验证测试、操作七种芯片设计工具、分析验证和时序报告，并完成物理布局。设计目标为 55nm CMOS、百万门级、100MHz、估计功耗 308mW，并使用开源标准单元库。帖文称实现已在两种 FPGA 平台上验证：4920 万组测试输入的输出逐位一致；32K 上下文时，被加速的每层计算约 136 微秒。MiniMax 称，在这一特定稀疏注意力负载、延迟匹配的条件下，能效最高约为 NVIDIA RTX PRO 6000 Blackwell 的 7.86 倍。帖文还说，FPGA 与 GPU 组合后用 MiniMax H3 生成了一段 960×544、5.17 秒、带立体声音频的视频，其中 FPGA 加速部分注意力计算。
- EN: David Hendrickson posted that MiniMax worked with the Chinese Academy of Sciences on a hardware accelerator for MiniMax Sparse Attention. Human engineers set the architecture, then gave MiniMax M4 the paper and hardware specifications. The post says M4, using MiniMax Code, wrote RTL, generated verification tests, operated seven chip-design tools, analyzed verification and timing reports, and completed the physical layout. The design is described as 55nm CMOS, million-gate, a 100MHz operating point, 308mW estimated power, and an open-source standard-cell library. It says the implementation was validated on two FPGA platforms: 49.2 million test inputs produced bit-for-bit identical outputs, and at 32K context the accelerated computation took 136 microseconds per layer. MiniMax reports up to 7.86 times the energy efficiency of an NVIDIA RTX PRO 6000 Blackwell on this specific sparse-attention workload at matched latency. The post also says an FPGA plus a GPU generated a 960×544, 5.17-second MiniMax H3 video with stereo audio, with the FPGA accelerating part of the attention computation.

**为什么重要 / Why it matters**

- 中文：这是开源权重模型参与芯片设计、并给出 FPGA 验证细节的具体案例，和 AI 模型、算力硬件都相关。数字来自发帖转述的 MiniMax 说法，不是独立复测。
- EN: This is a concrete case of an open-weight model helping design a chip, with FPGA validation details. It sits between AI models and compute hardware. The figures are MiniMax's claims as relayed by the post, not an independent retest.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 阿纳多卢通讯社：特朗普不签署收紧对华芯片出口管制的法案，但允许其在没有签名的情况下生效

### Anadolu English: Trump will not sign a bill tightening chip export controls, but will let it become law without his signature

**来源 / Source:** Anadolu English (@anadoluagency) · [原帖 / Original post](https://x.com/anadoluagency/status/2137305535477096526) · **分类 / Category:** AI 政策 · 芯片出口 / AI policy · chip exports

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：阿纳多卢通讯社英文账号发帖称，特朗普表示将允许一项收紧美国芯片出口管制的法案在没有他签名的情况下成为法律，同时警告这将损害与中国的关系，并伤害美国农民。同一小时，Rohan Paul 转发了特朗普在 Truth Social 上的原话：“I am not going to sign the Export Controls Modernization Act of 2026 because it is not necessary, and does serious damage to our relationship with China”。
- EN: Anadolu English posted that Trump said he will let a bill tightening U.S. chip export controls become law without his signature, while warning it will damage ties with China and hurt American farmers. In the same hour, Rohan Paul quoted Trump on Truth Social: "I am not going to sign the Export Controls Modernization Act of 2026 because it is not necessary, and does serious damage to our relationship with China".

**为什么重要 / Why it matters**

- 中文：先进 AI 芯片出口规则会影响算力供应，也和 AI 与机器人相关的投资环境有关。这里只记录公开报道，不构成投资建议。
- EN: Rules on advanced AI chip exports affect compute supply and the backdrop for AI and robotics investing. This is a factual report, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Alberto 发布 BlueDiver：基于 Qwen4-35B-A3B 的开源电脑操作智能体，可部署在 Reactor Serve 上

### Alberto introduces BlueDiver, an open-source computer-use agent on Qwen4-35B-A3B, deployed on Reactor Serve

**来源 / Source:** Alberto (@taiuti) · [原帖 / Original post](https://x.com/taiuti/status/2137298459317133526) · **分类 / Category:** AI 智能体 · 电脑操作 / AI agents · computer use

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Alberto 发帖称，他把 FlashCUA 移植到 Reactor Serve，并发布开源电脑操作智能体 BlueDiver，运行在 Qwen4-35B-A3B 上，可自行私有部署在云端 GPU。他称在 Human Benchmark Aim Trainer 上，经互联网、单张 B200，每个目标约 230 毫秒，并对比报道中的 Skydive 为 504 毫秒。帖文称它根据屏幕实时视频工作，用户电脑不需要 GPU；有 Python 客户端和 Mac 应用，全部开源；也可在下拉菜单中选择 H Company 的 Holo4。他注明 FlashCUA 来自 CMU 的 Pranjal Aggarwal 和 Sean Welleck。
- EN: Alberto posted that he ported FlashCUA to Reactor Serve and released BlueDiver, an open-source computer-use agent running on Qwen4-35B-A3B that can be deployed privately on a cloud GPU. He reports about 230 ms per target in the Human Benchmark Aim Trainer, over the internet, on one B200, versus a reported 504 ms for Skydive. The post says it works from live video of the screen, the user's computer does not need a GPU, and there is a Python client and a Mac app, all open source. H Company's Holo4 can also be chosen from a dropdown. He credits FlashCUA to Pranjal Aggarwal and Sean Welleck at CMU.

**为什么重要 / Why it matters**

- 中文：电脑操作智能体是 AI 智能体的一条实用路线。FlashCUA 本身此前已介绍过，这条是把它做成可私有部署的 BlueDiver。
- EN: Computer-use agents are a practical branch of AI agents. FlashCUA itself was covered earlier; this post is about packaging it as BlueDiver for private deployment.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Royden D'Souza：特斯拉专利申请把 Optimus 躯干电池壳做成承重脊柱

### Royden D'Souza: a Tesla patent application makes Optimus's torso battery case the load-bearing spine

**来源 / Source:** Royden D'Souza (@roydendsouza) · [原帖 / Original post](https://x.com/roydendsouza/status/2137307551750291857) · **分类 / Category:** 机器人 · Optimus / Robotics · Optimus

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Royden D'Souza 发帖介绍 2026 年 12 月 17 日公布的专利申请 US 2026/0402895 A1。帖文称，该设计用竖直的躯干电池壳直接承载人形机器人的其余部分，而不是把电池装进沉重的金属骨架。主权利要求描述保护外壳与刚性壳体，壳体围绕中央舱，并为骨盆、手臂和颈部设置连接点。帖文还称，机载计算机直接贴在电池包上，共用一条冷却通道，同时带走电芯和 AI 计算芯片的热量。发明人列为 Rebecca Faith Silberman 和 Douglas Riley Nordman。这是专利申请的解读，不是量产公告。
- EN: Royden D'Souza posted about patent application US 2026/0402895 A1, published December 17, 2026. The post says the design uses a vertical torso battery case to carry the rest of the humanoid, instead of strapping a battery inside a heavy metal skeleton. The lead claim describes a protective covering and a rigid case around a central compartment, with attachment points for the pelvis, arms, and neck. It also says the onboard computer attaches directly to the battery pack to share a cooling duct that pulls heat from both the cells and the AI computer. The inventors are listed as Rebecca Faith Silberman and Douglas Riley Nordman. This is a reading of a patent application, not a production announcement.

**为什么重要 / Why it matters**

- 中文：这是 Optimus 结构设计的公开专利细节，有助于理解人形机器人如何减重和散热。专利公布日期是 12 月 17 日，不是本小时新公开。
- EN: This is a public patent detail on Optimus structure, useful for how a humanoid might cut weight and manage heat. The application was published December 17, not newly published this hour.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 华林AI：starixs 开源 StarDive，可用中文语音控制 Mac 和 Windows

### 华林AI: starixs open-sourced StarDive, which can control Mac and Windows with Mandarin voice

**来源 / Source:** 华林AI (@hualin_ai) · [原帖 / Original post](https://x.com/hualin_ai/status/2137309558330822982) · **分类 / Category:** 语音与智能体 · 开源 / Voice and agents · open source

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：华林AI 发帖称，starixs 开源了 StarDive，可以用中文语音控制 Mac 和 Windows，底层接字节 Seed 和通义千问。帖文称项目有 1033 个 Star、146 个 Fork。用法是按快捷键说一句指令，例如“在搜索框输入苹果并搜索”，它在后台点击和打字，鼠标仍由用户掌握；连按两次 Esc 可立刻停止。开源版免登录，并能挂 Ollama 跑本地模型。
- EN: 华林AI posted that starixs open-sourced StarDive, which can control Mac and Windows with Mandarin voice, using ByteDance Seed and Qwen underneath. The post says the project has 1,033 stars and 146 forks. The user presses a shortcut and speaks a command, such as typing “apple” in a search box and searching; it clicks and types in the background while the user keeps the mouse. Pressing Esc twice stops it immediately. The open-source version needs no login and can run a local model through Ollama.

**为什么重要 / Why it matters**

- 中文：中文语音控制桌面，把语音工具和电脑操作智能体放在一起，和做 AI 工具、语音相关内容都有关。
- EN: Mandarin voice control of a desktop combines voice tools with computer-use agents, which fits both voice tools and AI agents.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
