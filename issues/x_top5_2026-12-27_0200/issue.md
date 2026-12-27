# X 每小时 Top 5 精选（2026-12-26 19:18 MST） / X Hourly Top 5 Digest (Dec 26, 2026 · 7:18 PM MST)

**2026年12月26日 · 18:18 - 19:18 MST（12月27日 01:18 - 02:18 UTC）** · Dec 26, 2026 · 6:18 PM - 7:18 PM MST (Dec 27, 01:18 - 02:18 UTC)  
生成时间 / Created: 2026-12-27T02:21:53+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> Skyfall 在 Mac 神经网络引擎上做本地语音电脑操作 · 东方精工子公司签约人形订单仅约 32% 确认收入 · 谐波减速器新签订单涨价约 20% · yoyo 在 FrontierHarness 上 89 分对 Claude Code 84 分 · MiniMax H3 的 ncnn Vulkan 本地视频  
> Skyfall runs local voice computer-use on the Mac Neural Engine · Dongfang Precision unit recognized about 32% of signed humanoid orders · Harmonic-reducer new orders up about 20% · yoyo scores 89 vs Claude Code 84 on FrontierHarness · MiniMax H3 ncnn Vulkan local video

_统计窗口：2026年12月26日 18:18 至 19:18 MST（2026-12-27 01:18 - 02:18 UTC），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接和已报道过的同一事件。_  
_Window: Dec 26, 6:18 PM - 7:18 PM MST (2026-12-27T01:18:55Z - 2026-12-27T02:18:55Z), selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues and stories already covered._

## 目录 / Contents

1. [David Hendrickson：开源 Skyfall 把 Gemma 4 E2B 微调成 macOS 本地电脑操作智能体，可语音控制，开发者基准中完成 52 项任务里的 49 项 / David Hendrickson: open-source Skyfall fine-tunes Gemma 4 E2B into a local macOS computer-use agent, with voice control, completing 49 of 52 tasks in the developer's benchmark](#item_01)
2. [Sky Wang：东方精工子公司东方元启签约人形订单约 8,300 万元，实际确认收入 2,666 万元，约为签约额的 32% / Sky Wang: Dongfang Precision subsidiary Dongfang Yuanqi signed about ¥83 million in humanoid orders, but recognized ¥26.66 million, about 32% of the signed amount](#item_02)
3. [TFFHMR：称人形机器人关节谐波减速器新签订单涨价约 20%，并引用绿的谐波和来福谐波的营收与出货数据 / TFFHMR: says new orders for humanoid-joint harmonic reducers rose about 20% in price, and cites revenue and shipment figures from Leaderdrive and Laifual](#item_03)
4. [Yuanhao：自演化开源编程智能体 yoyo 在 FrontierHarness Arena 上得 89 分，高于 Claude Code 的 84 分 / Yuanhao: self-evolving open-source coding agent yoyo scores 89 on the FrontierHarness Arena board, ahead of Claude Code at 84](#item_04)
5. [张金宝：nihui 公开 MiniMax H3 的 ncnn Vulkan 推理版本，称 4GB 内存加 6GB 显存即可在本机生成带立体声音频的视频 / Zhang Jinbao: nihui published an ncnn Vulkan build of MiniMax H3, saying 4GB of RAM plus 6GB of VRAM can generate video with stereo audio locally](#item_05)

---

<a id="item_01"></a>

## 1. David Hendrickson：开源 Skyfall 把 Gemma 4 E2B 微调成 macOS 本地电脑操作智能体，可语音控制，开发者基准中完成 52 项任务里的 49 项

### David Hendrickson: open-source Skyfall fine-tunes Gemma 4 E2B into a local macOS computer-use agent, with voice control, completing 49 of 52 tasks in the developer's benchmark

**来源 / Source:** David Hendrickson (@TeksEdge) · [原帖 / Original post](https://x.com/TeksEdge/status/2136998751138914695) · **分类 / Category:** AI 智能体 · 本地电脑操作 / AI agents · Local computer use

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：David Hendrickson 发帖介绍开源项目 gemma-4-E2B-skyfall-coreai，也就是面向 macOS 的本地电脑操作智能体 Skyfall。帖文称，有人微调 Google 的 Gemma 4 E2B，让它在 Apple 神经网络引擎上做电脑操作决策，模型约 3GB，推理完全在本地，并支持语音控制。开发者基准中，它完成了 52 项电脑操作任务里的 49 项。帖文列出微调前后对比：选对动作从 53.1% 到 99.4%，选对界面元素从 89.3% 到 100%，知道何时拒绝从 15.4% 到 100%，知道何时追问从 0% 到 90%。评估覆盖 660 个未见过的 macOS 界面决策，并称是在神经网络引擎上实际部署的模型测得。分工是神经网络引擎负责文本解码和决策，GPU 负责视觉，CPU 负责音频。Skyfall 优先读取 macOS 辅助功能树，应用不暴露控件时再用视觉定位。语音优化后，决策延迟从 2,276 毫秒降到 293 毫秒，从说完到动作预览从 2,393 毫秒降到 337 毫秒。帖文写明需要 Apple Silicon 和 macOS 27 及以上。
- EN: David Hendrickson posted about the open-source project gemma-4-E2B-skyfall-coreai, a local computer-use agent for macOS called Skyfall. The post says someone fine-tuned Google's Gemma 4 E2B to make computer-use decisions on Apple's Neural Engine. It describes a model of about 3GB, fully local inference, and voice control. In the developer's benchmark, it completed 49 of 52 computer-use tasks. The post lists before-and-after figures: selecting the correct action rose from 53.1% to 99.4%, selecting the correct UI element from 89.3% to 100%, knowing when to decline from 15.4% to 100%, and knowing when to ask for clarification from 0% to 90%. It says 660 decisions on previously unseen macOS screens were evaluated on the deployed model running on the Neural Engine. The Neural Engine handles text decoding and decisions, the GPU handles vision, and the CPU handles audio. Skyfall reads the macOS Accessibility Tree first, and uses vision when an app does not expose its controls. After voice optimizations, decision latency fell from 2,276 ms to 293 ms, and end of speech to action preview fell from 2,393 ms to 337 ms. The post says Apple Silicon and macOS 27 or later are required.

**为什么重要 / Why it matters**

- 中文：这是本地、可语音控制的电脑操作智能体，贴近用户关注的 AI 智能体和语音工具。数字来自开发者自己的基准，不是独立评测。
- EN: A local, voice-controlled computer-use agent, close to the AI agents and voice tools you follow. The numbers are the developer's own benchmark, not an independent test.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Sky Wang：东方精工子公司东方元启签约人形订单约 8,300 万元，实际确认收入 2,666 万元，约为签约额的 32%

### Sky Wang: Dongfang Precision subsidiary Dongfang Yuanqi signed about ¥83 million in humanoid orders, but recognized ¥26.66 million, about 32% of the signed amount

**来源 / Source:** Sky Wang (@SKYLAR_ANSIOLAB) · [原帖 / Original post](https://x.com/SKYLAR_ANSIOLAB/status/2137001416275235244) · **分类 / Category:** 机器人投资 · 订单与收入 / Robot investing · Orders and revenue

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Sky Wang 发帖称，东方精工子公司东方元启的签约人形机器人订单约 8,300 万元人民币（约 1,180 万美元），实际确认收入为 2,666 万元，签约额里大约只有 32% 变成了收入。帖文区分签约、交付、验收和回款，并说新闻稿往往停在第一步。帖文还提到，京东物流称其“一郎”机械臂在真实仓库拣选了 1,700 万件包裹、每小时 300 多件，并计划再增加 1,000 台，但作者指出这是京东在自有仓库的自我披露，没有公布单次拣选成本。英国公司 Humanoid 称 12 台 Alpha 机器人在西门子埃尔朗根工厂完成 22.2 万次任务，成功率超过 90%，但作者称这仍是概念验证，首次商业部署要到 2027 年第一季度、在舍弗勒开始。作者的看法是，在有财报证明之前，应对物理 AI 的“签约订单”打折看待。以上是帖文中的数字和作者观点，只作事实参考，不构成投资建议。
- EN: Sky Wang posted that Dongfang Precision's subsidiary Dongfang Yuanqi signed about ¥83 million (about $11.8 million) in humanoid orders, while revenue actually recognized was ¥26.66 million, so about 32% of the signed amount became revenue. The post separates signed, delivered, accepted, and paid, and says press releases often stop at the first step. It also notes that JD Logistics says its Yilang arm has picked 17 million parcels in live warehouses, at more than 300 an hour, and plans 1,000 more, while the author says this is JD reporting on its own warehouses with no per-pick cost disclosed. UK company Humanoid says 12 Alpha robots logged 222,000 task runs, with over 90% success, at Siemens' Erlangen plant, but the author calls that still a proof of concept, with first commercial deployments starting in Q1 2027 at Schaeffler. The author's view is to discount Physical AI "signed order" headlines until a filing proves otherwise. These are the post's figures and the author's opinion, factual context only, not investment advice.

**为什么重要 / Why it matters**

- 中文：把签约订单和确认收入拆开，是跟踪机器人公司和 562500、ROBT、KOID 相关板块时有用的事实背景。只作事实参考，不构成投资建议。
- EN: Separates signed robot orders from recognized revenue, useful factual context for following robot companies and the 562500, ROBT, and KOID theme. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. TFFHMR：称人形机器人关节谐波减速器新签订单涨价约 20%，并引用绿的谐波和来福谐波的营收与出货数据

### TFFHMR: says new orders for humanoid-joint harmonic reducers rose about 20% in price, and cites revenue and shipment figures from Leaderdrive and Laifual

**来源 / Source:** TFFHMR (@daxiniu1) · [原帖 / Original post](https://x.com/daxiniu1/status/2136999820963586180) · **分类 / Category:** 机器人产业链 · 谐波减速器 / Robot supply chain · Harmonic reducers

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：TFFHMR 发帖称，马斯克周末表示未来特斯拉大约 80% 的营收会靠人形机器人，并称核心关节谐波减速器的新签订单涨价了 20%。帖文说，一台传统工业机器人大约用 10 到 12 个减速器，一台人形机器人全身关节大约要 14 个；若按年产 100 万台估算，仅这一项就要约 1,400 万套。帖文引用绿的谐波 2026 年三季报：前三季度营收 5.91 亿元，同比增加 45.3%；并引用来福谐波 2026 年中报：上半年出货 23.9 万台，同比增加 112%，产能利用率 95.1%。帖文还称，加工高端谐波齿轮的海外高精度滚齿机交付周期已到 10 到 12 个月，并提到特斯拉收购德国机床资产。帖文同时说，国内具身智能单月融资额从年中高点明显回落。这些是帖文中的说法，只作事实参考，不构成投资建议。
- EN: TFFHMR posted that Musk said over the weekend that roughly 80% of Tesla's future revenue would come from humanoid robots, and that new orders for core joint harmonic reducers rose 20% in price. The post says a traditional industrial robot uses about 10 to 12 reducers, while a humanoid uses about 14 across its joints, and that a target of 1 million units a year would need about 14 million reducers for this part alone. It cites Leaderdrive's 2026 third-quarter report: revenue of ¥591 million for the first three quarters, up 45.3% year over year. It cites Laifual's 2026 interim report: first-half shipments of 239,000 units, up 112%, with capacity utilization of 95.1%. It also says delivery times for overseas high-precision gear hobbing machines used on high-end harmonic gears have reached 10 to 12 months, and mentions Tesla buying German machine-tool assets. The post also says monthly funding for embodied AI in China has fallen sharply from the mid-year peak. These are claims in the post, factual context only, not investment advice.

**为什么重要 / Why it matters**

- 中文：减速器是人形机器人的关键零件，价格和出货变化是观察产业链的事实线索。只作事实参考，不构成投资建议。
- EN: Reducers are a key humanoid part, so price and shipment changes are a factual supply-chain signal. Facts only, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Yuanhao：自演化开源编程智能体 yoyo 在 FrontierHarness Arena 上得 89 分，高于 Claude Code 的 84 分

### Yuanhao: self-evolving open-source coding agent yoyo scores 89 on the FrontierHarness Arena board, ahead of Claude Code at 84

**来源 / Source:** Yuanhao (@yuanhao) · [原帖 / Original post](https://x.com/yuanhao/status/2136996347718856795) · **分类 / Category:** AI 智能体 · 编程智能体 / AI agents · Coding agents

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Yuanhao 发帖称，FrontierHarness Arena 榜单显示 yoyo 得 89 分，Claude Code 得 84 分。帖文说两者使用同一模型和同一批任务，并由他人评分，且 yoyo 在通过率、每次通过成本、每项任务成本和每次通过时间四项排名上都领先。帖文称，yoyo 最初是约 200 行的示例，现在是 119,000 行 Rust，另有 197,000 行测试，其中 99.95% 由它自己写成，按一次一个会话的方式自我演化。作者说，三个月前他拿掉了“做成能与 Claude Code 匹敌的开源编程智能体”这个目标。
- EN: Yuanhao posted that the FrontierHarness Arena board shows yoyo at 89/100 and Claude Code at 84/100. The post says both used the same model and the same tasks, were graded by someone else, and that yoyo was ahead on all four rankings: pass rate, cost per pass, cost per task, and time per pass. It says yoyo started as a roughly 200-line example and is now 119,000 lines of Rust, with another 197,000 lines of tests, and that it wrote 99.95% of all of it itself, evolving one session at a time. The author says that three months ago he took away the goal of becoming an open-source coding agent that rivals Claude Code.

**为什么重要 / Why it matters**

- 中文：这是一个自称几乎完全由自己改写的开源编程智能体，并给出同一模型下与 Claude Code 的对比分数，和 AI 智能体进展相关。
- EN: A coding agent the author says rewrote almost all of itself, with a same-model comparison against Claude Code, relevant to AI agent progress.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 张金宝：nihui 公开 MiniMax H3 的 ncnn Vulkan 推理版本，称 4GB 内存加 6GB 显存即可在本机生成带立体声音频的视频

### Zhang Jinbao: nihui published an ncnn Vulkan build of MiniMax H3, saying 4GB of RAM plus 6GB of VRAM can generate video with stereo audio locally

**来源 / Source:** 张金宝 (@zhangjinbao88) · [原帖 / Original post](https://x.com/zhangjinbao88/status/2137008816747094183) · **分类 / Category:** AI 视频 · 本地推理 / AI video · Local inference

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：张金宝发帖称，开源开发者 nihui 公开了 MiniMax H3 的 ncnn Vulkan 推理版本。帖文称，最低需要 4GB 内存和 6GB 显存，可在本机运行非量化版本，并同时输出画面和立体声音频。帖文说该版本保持 BF16 精度，不做量化或蒸馏，支持 Vulkan 的 AMD 和 Intel 显卡也能运行，不需要 CUDA、PyTorch、Python 或 FFmpeg。功能包括文生视频加音频、首尾帧和多模态参考输入，并提到 LoRA 以及加速选项。帖文给出命令示例，称 Windows、Linux 和 macOS 都能本地运行。它也提醒，基础模型大约占用 128GB 磁盘，显存低能跑起来不代表生成速度快。
- EN: Zhang Jinbao posted that open-source developer nihui published an ncnn Vulkan inference build of MiniMax H3. The post says the minimum is 4GB of RAM and 6GB of VRAM, and that the non-quantized version can run locally and output both video and stereo audio. It says the build keeps BF16 precision without quantization or distillation, can run on AMD and Intel GPUs that support Vulkan, and does not need CUDA, PyTorch, Python, or FFmpeg. Listed features include text-to-video with audio, first-and-last-frame input, and multimodal reference input, plus LoRA and acceleration options. The post gives a sample command and says Windows, Linux, and macOS can run it locally. It also warns that the base model takes about 128GB of disk, and that fitting in low VRAM does not mean generation is fast.

**为什么重要 / Why it matters**

- 中文：本地生成带音频的视频，和制作 AI 新闻视频、YouTube Shorts 的工具链相关。帖文里的硬件门槛是作者转述，实际速度未给出。
- EN: Local video generation with audio is relevant to making AI news videos and YouTube Shorts. The hardware floor is as the post describes it, and no generation speed is given.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
