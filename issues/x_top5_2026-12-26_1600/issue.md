# X 每小时 Top 5 精选（2026-12-26 09:22 MST） / X Hourly Top 5 Digest (Dec 26, 2026 · 9:22 AM MST)

**2026年12月26日 · 08:22 MST - 09:22 MST（12月26日 15:22 - 16:22 UTC）** · Dec 26, 2026 · 8:22 AM - 9:22 AM MST (Dec 26, 15:22 - 16:22 UTC)  
生成时间 / Created: 2026-12-26T16:24:48+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> Arena.ai 回顾 Arena API · 清华与 Velabot 开源 OneFlow · 优必选与茉莉奶白拟开机器人奶茶店 · 海克斯康称许多人形技能属娱乐机器人 · 商汤开源 SenseNova Decision 4B  
> Arena.ai recaps the Arena API · Tsinghua and Velabot open-source OneFlow · UBTECH and Molly Tea plan a robot milk-tea shop · Hexagon says many humanoid skills are entertainment robots · SenseTime open-sources SenseNova Decision 4B

_统计窗口：2026年12月26日 08:22 至 09:22 MST（2026-12-26 15:22 - 16:22 UTC），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接和已报道过的同一事件。_  
_Window: Dec 26, 8:22 AM - 9:22 AM MST (2026-12-26T15:22:50Z - 2026-12-26T16:22:50Z), selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues and stories already covered._

## 目录 / Contents

1. [Arena.ai 回顾上周推出的 Arena API：一把密钥调用前沿模型和开源模型 / Arena.ai recaps the Arena API launched last week: one key for frontier and open models](#item_01)
2. [清华与 Velabot AI 开源 OneFlow，帖文称机器人动作推理最高提速 30.3 倍 / Tsinghua and Velabot AI open-source OneFlow; the post says robot action inference is up to 30.3 times faster](#item_02)
3. [优必选与茉莉奶白拟于 12 月 28 日在深圳开设机器人奶茶店 / UBTECH and Molly Tea plan a robot milk-tea shop in Shenzhen on Dec 28](#item_03)
4. [海克斯康机器人总裁称，许多人形机器人技能属于娱乐机器人，而非工业机器人 / Hexagon Robotics president says many humanoid skills are entertainment robots, not industrial robots](#item_04)
5. [商汤发布开源权重模型 SenseNova Decision 4B，按指令返回概率、框或时间段 / SenseTime released open-weights SenseNova Decision 4B, which returns probabilities, boxes, or time spans](#item_05)

---

<a id="item_01"></a>

## 1. Arena.ai 回顾上周推出的 Arena API：一把密钥调用前沿模型和开源模型

### Arena.ai recaps the Arena API launched last week: one key for frontier and open models

**来源 / Source:** Arena.ai (@arena) · [原帖 / Original post](https://x.com/arena/status/2136845215465886119) · **分类 / Category:** AI 智能体 · API / AI Agents · API

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：Arena.ai 发帖回顾上周推出的 Arena API。帖文说，用户可以用它给智能体接入最新的前沿模型，在模型之间切换，并在一处查看用量和花费。可选模型包括 Claude Opus 5.6、GPT-6.3 Astra，以及开源模型 DeepSeek-V4.1-Flash；Kimi K3.2 Flash 也已可用，开源权重即将推出。帖文称所有模型共用一把 API 密钥和一份余额，仪表盘可查看每次请求的用量和成本，并可用一条设置命令接入 Claude Code、Codex、OpenCode 或 Pi。其他工具只要兼容 OpenAI 或 Anthropic 客户端，也可以使用这把密钥。这是对上周发布的回顾，不是本小时的新发布。
- EN: Arena.ai posted a recap of the Arena API it launched last week. The post says users can power agents with recent frontier models, switch between them, and track usage and spend in one place. Listed models include Claude Opus 5.6 and GPT-6.3 Astra, plus the open-source model DeepSeek-V4.1-Flash. Kimi K3.2 Flash is also available, with open weights coming soon. The post says one API key and one balance cover all models, the dashboard shows usage and cost for every request, and a single setup command works for Claude Code, Codex, OpenCode, or Pi. The key also works with any OpenAI- or Anthropic-compatible client. This is a recap of last week's launch, not a new release in this hour.

**为什么重要 / Why it matters**

- 中文：这是官方账号对智能体多模型接入和费用追踪的说明，和做 AI 智能体、比较模型调用成本有关。
- EN: This is the official account describing how agents can switch models and track spend, which matters for building AI agents and comparing model costs.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 清华与 Velabot AI 开源 OneFlow，帖文称机器人动作推理最高提速 30.3 倍

### Tsinghua and Velabot AI open-source OneFlow; the post says robot action inference is up to 30.3 times faster

**来源 / Source:** 秀儿哥 (@LiuGuang710820) · [原帖 / Original post](https://x.com/LiuGuang710820/status/2136854717892616586) · **分类 / Category:** 具身智能 · 动作推理 / Embodied AI · Action Inference

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：帖文介绍清华与 Velabot AI 开源的 OneFlow。作者说，原生 Flow 机器人策略每一步都要串行做多步去噪，面对高速球和滚瓶会慢半拍；以往加速多半靠减少去噪步数，动作一快精度就下降。OneFlow 把不同噪声层级的动作块错峰排进同一轮前向计算里并行推进，每次重规划只算一次就能给出完整动作，并且不用重新训练。帖文称现成的 GR00T N1.7、Fast-WAM 和 Xiaomi Robotics 0 可以直接套用，单次前向推理最高提速 30.3 倍；GR00T N1.7 延迟压到 9.77 毫秒，Fast-WAM 从 503.5 毫秒降到 16.62 毫秒。这些数字来自该帖。
- EN: The post describes OneFlow, open-sourced by Tsinghua and Velabot AI. The author says a native flow robot policy denoises serially at each step, so it lags on a fast ball or a rolling bottle, and earlier speedups mostly cut denoising steps, which hurt accuracy when motion is fast. OneFlow instead staggers action chunks at different noise levels into one forward pass and advances them in parallel, so each replan produces a full action in one computation, without retraining. The post says existing GR00T N1.7, Fast-WAM, and Xiaomi Robotics 0 policies can use it, with up to a 30.3x speedup on a single forward pass. It says GR00T N1.7 latency falls to 9.77 ms, and Fast-WAM falls from 503.5 ms to 16.62 ms. Those figures are as stated in the post.

**为什么重要 / Why it matters**

- 中文：动作推理变快，关系到机器人能不能跟上移动物体。这是具身智能和开源机器人策略的具体进展。
- EN: Faster action inference affects whether a robot can keep up with moving objects. This is a concrete open-source step for embodied robot policies.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 优必选与茉莉奶白拟于 12 月 28 日在深圳开设机器人奶茶店

### UBTECH and Molly Tea plan a robot milk-tea shop in Shenzhen on Dec 28

**来源 / Source:** Adrian（戒色版） (@Adrian_XBT) · [原帖 / Original post](https://x.com/Adrian_XBT/status/2136848544321638848) · **分类 / Category:** 人形机器人 · 商业落地 / Humanoid Robots · Commercial Trial

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：帖文说，优必选和茉莉奶白将于 12 月 28 日在深圳开业，并称这是全球首家全机器人奶茶店。Walker C1 和 U1 Pro 负责接待、迎宾和互动，后面三条机械臂做茶，一杯大约 2 分钟。店里还能接外卖订单，按月付租金，并单独核算一家店的盈亏。作者指出，补料、运维和处理异常仍需要人。帖文还称，优必选上半年营收 12.69 亿元，增长 104.2%，人形机器人卖了 921 台，带来 5.90 亿元收入，但同期仍亏损 3.39 亿元。这些数字来自该帖，不构成投资建议。
- EN: The post says UBTECH and Molly Tea will open a shop in Shenzhen on Dec 28, and calls it the world's first fully robotic milk-tea shop. Walker C1 and U1 Pro handle reception, greeting, and interaction, while three robot arms in the back make tea, at about 2 minutes a cup. The shop can also take delivery orders, is rented monthly, and tracks profit and loss for that one store. The author notes that restocking, maintenance, and exceptions still need people. The post also says UBTECH's first-half revenue was 1.269 billion yuan, up 104.2%, and that it sold 921 humanoid robots for 590 million yuan, while still losing 339 million yuan in the same period. Those figures are as stated in the post, and are not investment advice.

**为什么重要 / Why it matters**

- 中文：这是优必选机器人进入零售场景的一个有日期的试点，帖文同时给出营收和亏损数字，可作为机器人公司落地的事实背景。不构成投资建议。
- EN: This is a dated retail trial for UBTECH robots, and the post also cites revenue and loss figures. It is factual context on robot deployment, not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 海克斯康机器人总裁称，许多人形机器人技能属于娱乐机器人，而非工业机器人

### Hexagon Robotics president says many humanoid skills are entertainment robots, not industrial robots

**来源 / Source:** RFAChinese (@RFAChinese) · [原帖 / Original post](https://x.com/RFAChinese/status/2136860100597821751) · **分类 / Category:** 人形机器人 · 工业与娱乐 / Humanoid Robots · Industrial vs Entertainment

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：帖文援引海克斯康机器人（Hexagon Robotics）总裁阿诺·罗伯特的话：这类技能毋庸置疑，但其中许多，尤其是在人形机器人领域，属于他们所说的娱乐机器人，而不是工业机器人。帖文说，这家瑞士公司正与宝马在莱比锡的一家工厂开展试点合作。罗伯特还说，这给欧洲公司留下了空间。
- EN: The post quotes Arnaud Robert, president of Hexagon Robotics, saying the skills are undeniable, but many of them, especially in humanoid robots, are what the company calls entertainment robots rather than industrial robots. The post says the Swiss company is running a pilot with BMW at a plant in Leipzig. Robert also said this leaves room for European companies.

**为什么重要 / Why it matters**

- 中文：一家正在和宝马做工厂试点的机器人公司负责人，把展示技能和工业用途分开，有助于判断人形机器人是否真的进入生产。不构成投资建议。
- EN: A robotics executive whose company is piloting with BMW separates demo skills from industrial use, which helps judge whether humanoids are actually entering production. Not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 商汤发布开源权重模型 SenseNova Decision 4B，按指令返回概率、框或时间段

### SenseTime released open-weights SenseNova Decision 4B, which returns probabilities, boxes, or time spans

**来源 / Source:** PapersWithCode (@paperswithcodee) · [原帖 / Original post](https://x.com/paperswithcodee/status/2136854999774699540) · **分类 / Category:** 开源模型 · 决策 / Open-Weight Models · Decisions

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：帖文说，商汤发布了开源权重模型 SenseNova Decision 4B，可在毫秒级根据文本、图像和视频做决策。它不写开放式长文，而是按自然语言指令返回概率、边界框或时间段。帖文列举的用途包括阻止 AI 智能体做出非预期动作、在长视频里找出特定时刻，以及产品质量检测。
- EN: The post says SenseTime released SenseNova Decision 4B, an open-weights model that makes decisions from text, images, and video in milliseconds. Instead of writing open-ended text, it follows a natural-language instruction and returns probabilities, bounding boxes, or time spans. Listed uses include stopping AI agents from taking unintended actions, finding specific moments in long videos, and product quality inspection.

**为什么重要 / Why it matters**

- 中文：这是一个新的开源权重小模型，用途包括智能体动作约束和视频片段定位，和 AI 智能体、视频工具都有关。
- EN: This is a new small open-weights model, aimed at constraining agent actions and locating moments in video, which touches both AI agents and video tools.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
