# X 每小时 Top 5 精选（2027-01-01 22:19 MST） / X Hourly Top 5 Digest (Jan 1, 2027 · 10:19 PM MST)

**2027年1月1日 · 21:19–22:19 MST（04:19 UTC–05:19 UTC）** · Jan 1, 2027 · 9:19–10:19 PM MST (04:19–05:19 UTC)  
生成时间 / Created: 2027-01-02T05:21:52+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> Code as Causality 视频生成 · 英伟达 ASTER 视频世界模拟器 · Decapod Abaxi 9B · 亚马逊提前置信度论文 · 具身智能重新定价  
> Code as Causality for video · NVIDIA ASTER world simulator · Decapod Abaxi 9B · Amazon early-confidence paper · embodied-AI repricing

_统计窗口：2027年1月1日 21:19 至 22:19 MST（2027-01-02T04:19:23Z - 2027-01-02T05:19:45Z）。已跳过 Optimus Gen 3、River-1-Base、Arcee Neo、Grok 5、CES 2027 机器人展商、Nemotron 传闻、小米 Robotics-2、蚂蚁 LLaDA3.0-Live、Lumos Robotics 上市目标、谷歌 SpannerCG、Youtu-VL-GUI，以及 Canva Shorts 模板。_  
_Window: Jan 1, 9:19–10:19 PM MST (2027-01-02T04:19:23Z - 2027-01-02T05:19:45Z). Skipped repeats of Optimus Gen 3, River-1-Base, Arcee Neo, Grok 5, CES 2027 robot exhibitors, Nemotron rumors, Xiaomi Robotics-2, Ant Group LLaDA3.0-Live, Lumos Robotics' IPO target, Google SpannerCG, Youtu-VL-GUI, and Canva Shorts templates._

## 目录 / Contents

1. [Yunfei Xie 介绍 Code as Causality：大模型写 Python 画出草稿，冻结的视频模型再渲染成片 / Yunfei Xie introduces Code as Causality: an LLM writes Python for a draft, and a frozen video model renders the final video](#item_01)
2. [转述：英伟达 Cosmos Lab 发布 ASTER，80 亿参数视频世界模拟器，权重在 Hugging Face / Relay: NVIDIA Cosmos Lab released ASTER, an 8-billion-parameter video world simulator, with weights on Hugging Face](#item_02)
3. [Decapod Labs 创始人发布 Abaxi 9B，该公司首个开源权重推理模型 / Decapod Labs founder introduces Abaxi 9B, the lab's first open-weight reasoning model](#item_03)
4. [Rohan Paul 介绍亚马逊论文：模型可以学会在动手前估计自己解题的把握 / Rohan Paul covers an Amazon paper: models can learn to estimate their chance of solving a problem before they try](#item_04)
5. [理财助手转发《科创板日报》特稿：具身智能的订单、估值和模型正在重新定价 / 理财助手 shares a 科创板日报 feature: embodied-AI orders, valuations, and models are being repriced](#item_05)

---

<a id="item_01"></a>

## 1. Yunfei Xie 介绍 Code as Causality：大模型写 Python 画出草稿，冻结的视频模型再渲染成片

### Yunfei Xie introduces Code as Causality: an LLM writes Python for a draft, and a frozen video model renders the final video

**来源 / Source:** Yunfei Xie (@xiynfi1520580) · [原帖 / Original post](https://x.com/xiynfi1520580/status/2139216601249374623) · **分类 / Category:** AI 视频 · 研究 / AI video · research

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：Yunfei Xie 发帖介绍 Code as Causality: Language Model Programs for Better Video Diffusion and World Modeling。帖文认为，有人把编程智能体加三维模拟器当成视频扩散的替代，是把引擎和渲染器混在一起。帖文称，代码可以表达因果、几何和状态变化，而不必靠很重的三维物理引擎决定物体怎么动；视频扩散负责画出最终像素，是最便宜的照片级渲染器。方法是让大模型写 Python，算出像素空间里的草稿，再由冻结的视频模型渲染成最终视频。帖文称不需要三维重建、物理引擎、微调或潜空间编辑。这是作者对自己方法的介绍。
- EN: Yunfei Xie posted about Code as Causality: Language Model Programs for Better Video Diffusion and World Modeling. The post says people who expect coding agents plus 3D simulators to replace video diffusion are mixing up the engine with the renderer. It says code can express causality, geometry, and state transitions without a heavy 3D physics engine deciding where objects move, and that video diffusion paints the final pixels as the cheapest photorealistic renderer. In the method, an LLM writes Python to compute a pixel-space draft, and a frozen video model renders the final video. The post says this needs no 3D reconstruction, physics engine, fine-tuning, or latent-space editing. This is the author's own description of the method.

**为什么重要 / Why it matters**

- 中文：它把运动逻辑和像素渲染分开，和做 AI 视频、关注视频生成的人直接相关。
- EN: It separates motion logic from pixel rendering, which matters for people making or following AI video.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 转述：英伟达 Cosmos Lab 发布 ASTER，80 亿参数视频世界模拟器，权重在 Hugging Face

### Relay: NVIDIA Cosmos Lab released ASTER, an 8-billion-parameter video world simulator, with weights on Hugging Face

**来源 / Source:** The Future Is Bright (@aBrightFuture69) · [原帖 / Original post](https://x.com/aBrightFuture69/status/2139216691657683351) · **分类 / Category:** AI 视频 · 机器人 / AI video · robotics

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：The Future Is Bright 转述 The AI Signal 称，英伟达 Cosmos Lab 发布了 ASTER，一个视频世界模拟器，权重在 Hugging Face。帖文称，这个 80 亿参数的视频 Transformer 基于 Cosmos 3，从起始图像、文字说明、运动物体或身体的三维运动路径，以及相机路径来预测后续画面。帖文称，英伟达说这种统一格式让它能在 13 个机器人、人类和仿真数据集上训练同一个模型，合计约 8 万小时。完整检查点为 29.1 GB，参考配置使用 80 GB 英伟达显卡，没有托管版本。目前结果来自英伟达自己的论文。这些是转述，不是独立复测。
- EN: The Future Is Bright, relaying The AI Signal, posted that NVIDIA's Cosmos Lab released ASTER, a video world simulator with weights on Hugging Face. The post says the 8-billion-parameter video transformer is built on Cosmos 3 and predicts future frames from a starting image, a caption, three-dimensional motion paths for the object or body doing the moving, and a camera path. It says NVIDIA said that shared format let it train one model across 13 robot, human, and simulated datasets, totaling about 80,000 hours. The full checkpoint is 29.1 gigabytes, the reference setup uses an 80-gigabyte NVIDIA graphics processor, and there is no hosted version. Results so far are from NVIDIA's own paper. These are relayed figures, not an independent retest.

**为什么重要 / Why it matters**

- 中文：可下载的世界模拟权重能按运动路径和相机路径预测画面，同时关系到 AI 视频和机器人仿真。
- EN: Downloadable world-simulator weights that follow motion and camera paths matter for both AI video and robot simulation.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Decapod Labs 创始人发布 Abaxi 9B，该公司首个开源权重推理模型

### Decapod Labs founder introduces Abaxi 9B, the lab's first open-weight reasoning model

**来源 / Source:** Alex H. Raber (@alexhraber) · [原帖 / Original post](https://x.com/alexhraber/status/2139223993332773329) · **分类 / Category:** 开源权重 · 推理模型 / Open weights · reasoning

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Alex H. Raber 发帖介绍 Abaxi 9B，称这是 Decapod Labs 的第一个开源权重推理模型，面向数学与计算智能、神经符号推理，以及可持续、受治理的分层学习，并称它能在消费级硬件上做专项推理。帖文称，开发只用了两小时，只训练了 806 万个适配器参数，约占底座参数的 0.09%。其初步评估称：比 Qwen 3.5 底座高 23.6 个百分点；参数化数学准确率是基线的 5.7 倍；在 72 项推理评估中，每次验证通过的完成所用 token 少 61.7%；推理显存低于 6 GiB。帖文还称，在另一套未见过的 24 项发布资格评估上，准确率与底座持平，每次验证通过的完成少用 32.1% 的 token，完成速度快 2.58 倍，并且全部在一台 Apple M1 Max MacBook 上本地微调。这些是发布方自己的评估。
- EN: Alex H. Raber posted an introduction to Abaxi 9B, described as Decapod Labs' first open-weight reasoning model, aimed at mathematical and computational intelligence, neural-symbolic reasoning, and continual, governed, layered learning, and at specialized reasoning on consumer hardware. The post says development took two hours and trained only 8.06 million adapter parameters, about 0.09% of the foundation's parameter count. Its initial evaluations claim 23.6 percentage points over its Qwen 3.5 foundation, 5.7 times the baseline accuracy on parametric mathematics, 61.7% fewer tokens per verified completion across a 72-task reasoning evaluation, and under 6 GiB of measured inference memory. It also says that on a separate, previously unseen 24-task release qualification, Abaxi matched its foundation's accuracy while using 32.1% fewer tokens per verified completion and finishing 2.58 times faster, and that it was fine-tuned entirely locally on a single Apple M1 Max MacBook. These are the publisher's own evaluations.

**为什么重要 / Why it matters**

- 中文：这是发布方本人宣布的开源权重推理模型，而且面向自己拥有的硬件，和关注开源模型的人相关。
- EN: It is a primary-source open-weight reasoning release aimed at hardware people own.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Rohan Paul 介绍亚马逊论文：模型可以学会在动手前估计自己解题的把握

### Rohan Paul covers an Amazon paper: models can learn to estimate their chance of solving a problem before they try

**来源 / Source:** Rohan Paul (@rohanpaul_ai) · [原帖 / Original post](https://x.com/rohanpaul_ai/status/2139226943522275656) · **分类 / Category:** AI 研究 · 智能体 / AI research · agents

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Rohan Paul 发帖称，一篇新的亚马逊论文发现，AI 模型可以学会在动手前估计自己解题的把握，从而可以提前做路由。帖文称，置信度需要训练，因为直接问普通模型有多确定，得到的答案往往不准；模型答错时也常常表现得百分之百确定。多数得到诚实置信度的办法要等完整答案出来，那时成本已经花掉了。研究者用名为 RLCC 的额外奖励训练模型：模型先说出置信度，再解题，当这个数字接近它 8 次尝试的正确比例时获得奖励。帖文称，在 Qwen2.5-7B 的 6 项测试上，这个提前分数的平均误差从 0.33 降到 0.18。准确率略低，为 57.2%，普通强化训练为 60.5%，而且这个分数区分对错的能力只是一般。帖文建议，如果要在便宜模型和昂贵模型之间分配问题，可以试试提前置信度，但先在自己的问题上测。这些是帖文转述的论文数字。
- EN: Rohan Paul posted that a new Amazon paper finds AI models can learn to estimate their chance of solving a problem before they try, which makes early routing possible. The post says confidence has to be trained, because asking an ordinary model how sure it is gives poor answers, and models often sound 100% sure when they are wrong. Most ways to get an honest confidence score need the full answer first, so the cost is already paid. The researchers trained models with an extra reward called RLCC: the model states its confidence first, solves the problem, and is rewarded when that number matches how often its group of 8 attempts is right. On Qwen2.5-7B across 6 tests, the post says the average error of this early score fell from 0.33 to 0.18. Accuracy was slightly lower, at 57.2% against 60.5% for normal reinforcement training, and the score was only fair at telling right answers from wrong ones. The post suggests trying an upfront confidence score when routing between a cheap and an expensive model, and testing it on your own questions first. These are the paper figures as relayed in the post.

**为什么重要 / Why it matters**

- 中文：提前的置信度可能用来把简单问题交给更便宜的模型，但帖文也写明准确率有所下降。
- EN: An early confidence score could route easier questions to a cheaper model, and the post notes a small accuracy tradeoff.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 理财助手转发《科创板日报》特稿：具身智能的订单、估值和模型正在重新定价

### 理财助手 shares a 科创板日报 feature: embodied-AI orders, valuations, and models are being repriced

**来源 / Source:** 理财助手 (@najoygo) · [原帖 / Original post](https://x.com/najoygo/status/2139220389230506070) · **分类 / Category:** 机器人 · 投资背景 / Robotics · investing context

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：理财助手转发《科创板日报》1月2日特稿《具身智能2027：订单、估值及模型全面重新定价》。帖文称，2026年上半年行业火热：人形机器人整机口径下，国内整机产品超过400款、产量超过4万台，全年预计突破10万台；具身智能赛道国内融资322起、金额约935亿元。下半年开始遇冷，9月起交易数和金额回落。帖文称，9月国内具身智能融资60起、金额110.28亿元，10月降到33起、101.05亿元，11月金额再降到67.2亿元。一位创业者称，已完成融资的公司在老股转让时折价出手。帖文举例：12月20日柯力传感拟投资普渡科技，部分资金接手老股，估值较同期增资估值折价约34.62%。帖文还称，中国信通院报告显示上半年融资额前20家企业拿走约550亿元，占59%。这些是报道转述的行业数据，不是投资建议。
- EN: 理财助手 shared a Jan. 2 feature from 科创板日报 titled as a 2027 look at embodied AI, saying orders, valuations, and models are being repriced. The post says the first half of 2026 was hot: on a humanoid-robot maker basis, China had more than 400 complete-robot products and output above 40,000 units, with the full year expected to pass 100,000; embodied AI in China saw 322 funding deals worth about 93.5 billion yuan. It says the second half cooled, with deal counts and amounts falling from September. The post says September had 60 embodied-AI deals worth 11.028 billion yuan, October fell to 33 deals and 10.105 billion yuan, and November's amount fell further to 6.72 billion yuan. A founder quoted in the piece said companies that had already raised were selling older shares at a discount. One example in the post: on Dec. 20, 柯力传感 planned to invest in Pudu Technology, partly to take older shares, at a valuation about 34.62% below the valuation of a concurrent new share issue. The post also says a China Academy of Information and Communications Technology report found the top 20 funded companies in the first half took about 55 billion yuan, or 59%. These are industry figures as relayed from the article, not investment advice.

**为什么重要 / Why it matters**

- 中文：它给出具身智能融资降温、老股折价的事实，可作为机器人投资背景，不是投资建议。
- EN: It reports cooling embodied-AI funding and discounted older shares, useful context for robot investing, and not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
