# X 每小时 Top 5 精选（2027-01-02 07:23 MST） / X Hourly Top 5 Digest (Jan 2, 2027 · 7:23 AM MST)

**2027年1月2日 · 06:23 MST–07:23 MST（13:23 UTC–14:23 UTC）** · Jan 2, 2027 · 6:23 AM MST – 7:23 AM MST (13:23–14:23 UTC)  
生成时间 / Created: 2027-01-02T14:32:20+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> CGPL 把编程智能体的机器人教师蒸馏进小策略 · Resolv Edge V3 发布 · OpenCode 十二月约 1.5 千万亿 token · Voco 离线听写 · Noetix HERON-E0  
> CGPL distills a coding-agent robot teacher into a small policy · Resolv Edge V3 release · OpenCode about 1.5 quadrillion December tokens · Voco offline dictation · Noetix HERON-E0

_统计窗口：2027年1月2日 06:23 至 07:23 MST（2027-01-02T13:23:14Z - 2027-01-02T14:23:14Z）。已跳过此前已发过的同一事件，包括 Optimus Gen 3、TRELLIS.3、中国人工智能法草案及其开源免责条款、Akai Space 获 YC 支持、MimicNow、Arcee Neo、River-1-Base、MiniCPM-o 5.5、VoiceStudio、宇树 G1 滑板，以及中国人形机器人出货占比 97% 和川崎重工对人形机器人的评论。_  
_Window: Jan 2, 6:23 AM–7:23 AM MST (2027-01-02T13:23:14Z - 2027-01-02T14:23:14Z). Skipped repeats of stories already sent, including Optimus Gen 3, TRELLIS.3, China's draft AI law and its open-source liability shield, Akai Space's YC backing, MimicNow, Arcee Neo, River-1-Base, MiniCPM-o 5.5, VoiceStudio, Unitree G1 skateboarding, the China 97% humanoid-shipment figure, and Kawasaki's humanoid comments._

## 目录 / Contents

1. [loveCD 介绍 CGPL：把编程智能体写出的机器人教师策略，蒸馏进只看图像的小模型 / loveCD describes CGPL, which distills a coding agent's robot teacher into a small policy that sees only images](#item_01)
2. [Venkat 称正在发布 Resolv Edge V3，一个面向客服智能体决策层的 15 亿参数模型 / Venkat says he is releasing Resolv Edge V3, a 1.5B model for the decision layer of customer-support agents](#item_02)
3. [lemon👑 称 OpenCode 在 12 月处理了约 1.5 千万亿 token，比 11 月多近 40% / lemon👑 says OpenCode processed about 1.5 quadrillion tokens in December, nearly 40% more than November](#item_03)
4. [Luna 介绍 Voco：面向 Mac 和 Windows 的免费离线听写应用，使用本地 SenseVoice 模型 / Luna describes Voco, a free offline dictation app for Mac and Windows that uses a local SenseVoice model](#item_04)
5. [Singularity Larry 称 Noetix Robotics 于 12 月 30 日在 arXiv 发布 HERON-E0，并公开代码 / Singularity Larry says Noetix Robotics posted HERON-E0 on arXiv on Dec 30, with open code](#item_05)

---

<a id="item_01"></a>

## 1. loveCD 介绍 CGPL：把编程智能体写出的机器人教师策略，蒸馏进只看图像的小模型

### loveCD describes CGPL, which distills a coding agent's robot teacher into a small policy that sees only images

**来源 / Source:** loveCD (@loveCDaily) · [原帖 / Original post](https://x.com/loveCDaily/status/2139362073897537576) · **分类 / Category:** 机器人 · 具身智能 / Robotics · embodied AI

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：loveCD 发帖介绍香港大学、原力无限和同济大学提出的机器人策略学习框架 CGPL（Code-Guided Policy Learning）。帖文称，学生模型是约 310 万到 450 万参数的 CNN 加 MLP，只根据 RGB 图像和机器人自身状态预测动作；教师由编程智能体编写，可以直接读取仿真器中的物体位置和姿态。训练全部在仿真中完成，没有使用人类示范，部署到真机也没有微调。帖文称，在 DexJoCo 仿真基准上，把离线行为克隆换成在线蒸馏后，平均成功率从 57.6% 升到 97.3%。它还举例：汉诺塔任务中，教师在开发集上 150 次全对，学生测试成功率起初为 81.3%；根据失败案例让编程智能体修改教师代码后，学生成功率升到 98%。这些数字是帖文的说法。
- EN: loveCD described CGPL (Code-Guided Policy Learning), a robot policy-learning framework from the University of Hong Kong, 原力无限, and Tongji University. The post says the student is a CNN plus MLP of about 3.1 to 4.5 million parameters and predicts actions from RGB images and the robot's own state, while a teacher written by a coding agent can read object positions and poses in the simulator. It says training was entirely in simulation, with no human demonstrations, and that the policy was deployed on a real robot without fine-tuning. On the DexJoCo simulation benchmark, it says switching from offline behavior cloning to on-policy distillation raised average success from 57.6% to 97.3%. In a Tower of Hanoi example, the teacher was 150 for 150 on a development set while the student first scored 81.3% on the test; after the coding agent revised the teacher from the student's failures, the student reached 98%. These figures are the post's account.

**为什么重要 / Why it matters**

- 中文：这是一条关于具身智能训练方法的具体结果，涉及用小模型承接编程智能体的操作能力。
- EN: It is a concrete embodied-AI training result, about moving a coding agent's manipulation skill into a small model.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Venkat 称正在发布 Resolv Edge V3，一个面向客服智能体决策层的 15 亿参数模型

### Venkat says he is releasing Resolv Edge V3, a 1.5B model for the decision layer of customer-support agents

**来源 / Source:** Venkat (@Venkatpachalaa) · [原帖 / Original post](https://x.com/Venkatpachalaa/status/2139353638489534714) · **分类 / Category:** AI 智能体 · 小模型 / AI agents · small model

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Venkat 发帖称，今天发布 Resolv Edge V3，一个面向客服智能体决策层、可在本地运行的任务专用 15 亿参数语言模型。帖文称，它基于 Qwen2.5-1.5B-Instruct，用 1,878 条样本在 6GB 的 RTX 4050 上做了 QLoRA 后训练。在固定的 200 条留出集上，帖文列出从 V2 到 V3 的变化：操作准确率从 65.5% 到 75.5%，意图准确率从 76% 到 90%，错误转发从 14 次降到 1 次。它还称，Q8_0 模型大小为 1.65GB，在 216 个开发案例上的 GPU 推理延迟中位数为 1.84 秒。这些是作者自己的结果。
- EN: Venkat posted that he is releasing Resolv Edge V3, a task-specialized 1.5B language model meant to handle the decision layer of customer-support agents locally. The post says it is post-trained Qwen2.5-1.5B-Instruct, using 1,878 examples and QLoRA on a 6GB RTX 4050. On a frozen 200-example holdout, it lists changes from V2 to V3: operational accuracy from 65.5% to 75.5%, intent accuracy from 76% to 90%, and incorrect forwards from 14 to 1. It also says the Q8_0 model is 1.65GB, with a median GPU inference latency of 1.84 seconds across 216 development cases. These are the author's own results.

**为什么重要 / Why it matters**

- 中文：这是作者本人发布的小模型，针对智能体里的决策步骤，而不是再调用一个前沿大模型。
- EN: It is the author's own release of a small model for an agent's decision step, rather than another frontier-model call.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. lemon👑 称 OpenCode 在 12 月处理了约 1.5 千万亿 token，比 11 月多近 40%

### lemon👑 says OpenCode processed about 1.5 quadrillion tokens in December, nearly 40% more than November

**来源 / Source:** lemon👑 (@lemonDefi1) · [原帖 / Original post](https://x.com/lemonDefi1/status/2139354967349633222) · **分类 / Category:** AI · 编程智能体用量 / AI · coding-agent usage

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：lemon👑 发帖称，OpenCode 在 12 月处理了约 1.5 千万亿 token，比 11 月增长近 40%。帖文称，这是平台范围的用量，不是某一个模型或某一个开发者生成的文本量，反映开发者用 AI 写代码、分析仓库、调试和改文件的规模。它按近 40% 的增幅推算，11 月大约是 1.07 千万亿 token。这些是该帖的说法。该帖约有 3 个赞、约 1,040 次浏览。
- EN: lemon👑 posted that OpenCode processed about 1.5 quadrillion tokens in December, nearly 40% more than in November. The post says this is platform-wide usage, not the text generated by one model or one developer, and ties it to developers using AI to write code, analyze repositories, debug, and edit files. From the nearly 40% increase, it estimates November at about 1.07 quadrillion tokens. These figures are the post's account. The post had about 3 likes and about 1,040 views.

**为什么重要 / Why it matters**

- 中文：这是关于 AI 编程和编程智能体用量的一条规模数字，可用来观察开发者侧的使用变化。
- EN: It is a scale figure for AI coding and coding-agent workloads, useful as context on developer-side usage.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Luna 介绍 Voco：面向 Mac 和 Windows 的免费离线听写应用，使用本地 SenseVoice 模型

### Luna describes Voco, a free offline dictation app for Mac and Windows that uses a local SenseVoice model

**来源 / Source:** Luna (@Luna_Diii) · [原帖 / Original post](https://x.com/Luna_Diii/status/2139358652436005163) · **分类 / Category:** AI 语音 · 开源工具 / AI voice · open-source tool

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Luna 发帖介绍 Voco，称它是刚推出的 Mac 和 Windows 免费开源听写工具，说话后整理过的文字会出现在光标处。帖文称，Mac 用右 Option、Windows 用右 Ctrl，可在任意应用里听写；普通听写使用离线 SenseVoice 模型，不必走云端。它还提到语音标注、翻译、朗读，以及一个稍后取用的文本篮。帖文称项目以 AGPL-3.0 开源，仓库在 1 月 1 日创建，已有 97 次提交，并提醒 Windows 安装包尚未做 Authenticode 签名，应核对发布页上的 SHA-256。支持的系统写为 macOS 15 及以上，以及 Windows 10/11 x64。
- EN: Luna described Voco as a newly shipped free, open-source dictation tool for Mac and Windows, where cleaned-up text lands at the cursor. The post says Right Option on Mac or Right Ctrl on Windows starts dictation in any app, and that normal dictation uses an offline SenseVoice model without the cloud. It also mentions voice annotations, translation, read-aloud, and a basket for lines to reuse later. It says the project is AGPL-3.0 open source, the repo was created on Jan 1, and it already had 97 commits. It notes the Windows installer is not Authenticode-signed yet, so the SHA-256 on the release page should be checked. Supported systems are listed as macOS 15 or later and Windows 10/11 x64.

**为什么重要 / Why it matters**

- 中文：这是一个可本地运行的开源语音输入工具，和 AI 语音工具的使用有关。
- EN: It is an open-source voice-input tool that can run locally, relevant to AI voice tools.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Singularity Larry 称 Noetix Robotics 于 12 月 30 日在 arXiv 发布 HERON-E0，并公开代码

### Singularity Larry says Noetix Robotics posted HERON-E0 on arXiv on Dec 30, with open code

**来源 / Source:** Singularity Larry (@gosingularitygo) · [原帖 / Original post](https://x.com/gosingularitygo/status/2139363147467178437) · **分类 / Category:** 机器人 · 人形机器人 / Robotics · humanoid

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：Singularity Larry 发帖称，Noetix Robotics 在 12 月 30 日把 HERON-E0 放到 arXiv，并在 GitHub 公开代码。帖文列出约 1 万小时的人类与机器人动作预训练，以及包含 400 万条三维定位样本的 AFFORA-4M。它称真实人形机器人成功率从 72.0% 升到 90.0%，使用 E0-Ground 时从 86.7% 升到 100%。这些是帖文的说法，不是 Noetix 官方账号本身的帖文。该帖约有 6 次浏览。
- EN: Singularity Larry posted that Noetix Robotics put HERON-E0 on arXiv on Dec 30 and released open code on GitHub. The post lists about 10,000 hours of human and robot motion pretraining, and AFFORA-4M with 4.0 million 3D grounding examples. It says real-world humanoid success rose from 72.0% to 90.0%, and from 86.7% to 100% with E0-Ground. These figures are the post's account, and the post is not from Noetix's own account. It had about 6 views.

**为什么重要 / Why it matters**

- 中文：这是一条人形机器人研究动态，帖文给出了预训练规模和真实场景成功率的变化。
- EN: It is a humanoid-robotics research note, with the post's figures on pretraining scale and real-world success rates.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
