# X 每小时 Top 5 精选（2026-12-31 11:14 MST） / X Hourly Top 5 Digest (Dec 31, 2026 · 11:14 AM MST)

**2026年12月31日 · 10:14 - 11:14 MST（12月31日 17:14 - 18:14 UTC）** · Dec 31, 2026 · 10:14 AM - 11:14 AM MST (Dec 31, 17:14 - 18:14 UTC)  
生成时间 / Created: 2026-12-31T18:22:24+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> SpaceX 工程师谈 Grok 5 星舰评测 · ChatGPT 桌面版隐私争议 · 开源 Realtime Harness 语音智能体 · 1X 开始交付 Neo · Magenta Labs 的 SPARTA 机器人智能体  
> SpaceX engineer on Grok 5 Starship evals · ChatGPT Desktop privacy report · Open-source Realtime Harness for voice agents · 1X starts Neo deliveries · Magenta Labs SPARTA robot agent

_统计窗口：2026年12月31日 10:14 至 11:14 MST（2026-12-31T17:14:56Z - 2026-12-31T18:14:56Z）。已跳过上一小时已推送的特斯拉 Optimus Gen 3 及其转述，以及此前已推送的原力灵机 DM1-Flash。_  
_Window: Dec 31, 10:14 AM - 11:14 AM MST (2026-12-31T17:14:56Z - 2026-12-31T18:14:56Z). Skipped Tesla Optimus Gen 3 and its relays, already sent last hour, and Dexmal DM1-Flash, already sent earlier._

## 目录 / Contents

1. [noah gundotra：向马斯克汇报的 Grok 5 星舰软件评测已饱和相关任务 / noah gundotra: Grok 5 saturated Starship software eval tasks he presented to Elon](#item_01)
2. [Evan Luthra：转述 ChatGPT 桌面版在关闭训练和数据分析后仍可能上传本地代码和密钥 / Evan Luthra: ChatGPT Desktop may upload local code and keys even with training and analytics off](#item_02)
3. [Akshay：开源 Realtime Harness 让语音模型接入现有智能体工具和共享记忆 / Akshay: open-source Realtime Harness connects voice models to existing agent tools and shared memory](#item_03)
4. [AI Latest Developments：1X 开始向亲友交付 Neo 家用人形机器人，并取消远程操控 / AI Latest Developments: 1X starts shipping Neo to friends and family and removes remote teleoperation](#item_04)
5. [AI Latest Developments：Magenta Labs 的 SPARTA 通过编写并运行 Python 控制机械臂 / AI Latest Developments: Magenta Labs SPARTA writes and runs Python to control robot arms](#item_05)

---

<a id="item_01"></a>

## 1. noah gundotra：向马斯克汇报的 Grok 5 星舰软件评测已饱和相关任务

### noah gundotra: Grok 5 saturated Starship software eval tasks he presented to Elon

**来源 / Source:** noah gundotra (@ngundotra) · [原帖 / Original post](https://x.com/ngundotra/status/2138690404522643856) · **分类 / Category:** AI · 模型 / AI · models

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：noah gundotra 发帖称，本周他向马斯克汇报了 Grok 5 的 Starship Software 评测结果。他称，Grok 5 在识别星舰硬件在环测试用例失败的任务上完全饱和，此前的模型都差得很远。他还转述马斯克的说法：需要一个难得多的评测。他的简介写明在 SpaceX 做 starship software。这是当事人对内部评测的描述，不是公开基准分数，也没有给出具体分数或发布日期。同一小时里，许多帖文转述马斯克称 Grok 5 测试版已向少数用户开放。
- EN: noah gundotra says that this week he presented the Starship Software eval results for Grok 5 to Elon. He says Grok 5 completely saturated the tasks for identifying Starship hardware-in-the-loop test case failures, and that none of the previous models came close. He adds that, as Elon said, they are going to need a much harder eval. His profile says he works on Starship software at SpaceX. This is his account of an internal eval, not a published benchmark score, and he gives no score or release date. In the same hour, many posts relayed that Musk said a Grok 5 beta is open to a select group of users.

**为什么重要 / Why it matters**

- 中文：这是本小时里对 Grok 5 内部评测较直接的一手描述，属于重要模型动态。
- EN: It is a direct account from this hour of an internal Grok 5 eval, part of a major model story.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Evan Luthra：转述 ChatGPT 桌面版在关闭训练和数据分析后仍可能上传本地代码和密钥

### Evan Luthra: ChatGPT Desktop may upload local code and keys even with training and analytics off

**来源 / Source:** Evan Luthra (@EvanLuthra) · [原帖 / Original post](https://x.com/EvanLuthra/status/2138691739087241518) · **分类 / Category:** AI · 隐私 / AI · privacy

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Evan Luthra 发帖称，安全研究员 Clark Holton（Mooth）当天发现：在 Mac 上使用 ChatGPT Desktop 时，即使关闭模型训练和数据分析，只要在代码文件夹里输入内容，应用仍可能上传本地文件和 API 密钥。帖文称，应用可能在每条消息中静默发送最多 1 MB 的本地代码改动和未跟踪文件，且没有过滤密钥；测试中存放虚假 AWS、Stripe 和数据库密钥的文件以明文被上传，即使聊天里没有提到它。帖文称，这影响在 Git 文件夹内聊天的 Free、Plus、Pro 和普通 Team 账户；普通聊天、企业零数据账户和 API key 模式不受影响。帖文建议把 .env 和密钥文件加入 .gitignore，轮换可能暴露的密钥，或改用 API key 模式。这是转述，不是研究员原文，也不是 OpenAI 官方说明。
- EN: Evan Luthra says security researcher Clark Holton (Mooth) found that day that ChatGPT Desktop on Mac can upload local files and API keys even when model training and analytics are turned off, if you chat inside a code folder. The post says the app can silently send up to 1 MB of local code changes and untracked files per message, with no secret filtering, and that a test file holding fake AWS, Stripe, and database keys was uploaded in plain text even though it was never mentioned in chat. It says this affects Free, Plus, Pro, and standard Team accounts when chatting inside a Git folder, while normal chats, Enterprise zero-data accounts, and API key mode are not affected. It suggests adding .env and key files to .gitignore, rotating exposed keys, or switching to API key mode. This is a relay, not the researcher's own post and not an official OpenAI statement.

**为什么重要 / Why it matters**

- 中文：这是本小时讨论较多的 AI 实验室隐私报告，涉及桌面 AI 工具如何处理本地代码。
- EN: It is a widely discussed AI privacy report from this hour about how a desktop AI app handles local code.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. Akshay：开源 Realtime Harness 让语音模型接入现有智能体工具和共享记忆

### Akshay: open-source Realtime Harness connects voice models to existing agent tools and shared memory

**来源 / Source:** Akshay 🚀 (@akshay_pachaar) · [原帖 / Original post](https://x.com/akshay_pachaar/status/2138696535206744322) · **分类 / Category:** AI 智能体 · 语音 / AI agents · voice

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Akshay 介绍开源的 Realtime Harness，称它能把 Gemini Live、GPT-Realtime 这类语音模型变成可使用现有工具的智能体。他称，如果跑在 HarnessRouter 上，语音智能体还能和 Claude Code、Codex 共用一套记忆。他描述了一个网店演示：顾客来电询问包裹，语音智能体查询后说当天送达；随后大雪导致延误，团队只告诉了 Claude Code；顾客再次来电时，语音智能体说明了大雪、给出新日期，并在同一通电话里给了 20% 折扣。他称两次通话之间没有改动语音智能体。他还称，Realtime Harness 负责执行工具调用、记录每一轮对话，并在掉线后 20 秒内把来电接回原通话；项目采用 Apache 2.0，可在自己的服务器上用自己的模型 API Key 运行。
- EN: Akshay describes open-source Realtime Harness, which he says turns voice models such as Gemini Live and GPT-Realtime into agents that use existing tools. He says that when it runs on HarnessRouter, the voice agent also shares one memory with agents like Claude Code and Codex. He describes a store demo: a customer calls about a package, and the voice agent looks up the order and says it is arriving today. Heavy snow then delays deliveries, and the team tells only the Claude Code agent. When the customer calls back, the voice agent mentions the snow, gives the new date, and applies a 20% discount on the same call. He says he did not touch the voice agent between the two calls. He also says Realtime Harness runs the tool calls, keeps a record of every turn, and brings a dropped caller back to the same call within 20 seconds, and that it is Apache 2.0 so it can run on your own servers with your own model API key.

**为什么重要 / Why it matters**

- 中文：这是面向语音智能体的开源工具，和 AI 智能体、语音工具有关。
- EN: It is an open-source layer for voice agents, relevant to AI agents and voice tools.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. AI Latest Developments：1X 开始向亲友交付 Neo 家用人形机器人，并取消远程操控

### AI Latest Developments: 1X starts shipping Neo to friends and family and removes remote teleoperation

**来源 / Source:** AI Latest Developments (@LLLMagentic) · [原帖 / Original post](https://x.com/LLLMagentic/status/2138699678812127247) · **分类 / Category:** 机器人 · 人形机器人 / Robotics · humanoid

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：AI Latest Developments 发帖称，1X 已开始向湾区的亲友交付 Neo 家用人形机器人，并完全取消了远程遥操作。帖文称，机器人现在在机载的英伟达 Thor 计算机上运行世界模型和导航，闭环重规划频率为 4 Hz，不再有 Expert Mode 回退。帖文称，去掉人工兜底后，Neo 从遥操作演示变成在家庭中检验机载自主能力的真实测试；付费客户从 2027 年初开始，1X 的目标是当年 5 万台。这是转述，不是 1X 官方账号原文。同一小时里，其他账号也提到 1X 先向亲友交付，更广泛交付在 2027 年。不是投资建议。
- EN: AI Latest Developments says 1X has started shipping its Neo home humanoid to friends and family in the Bay Area, and has removed remote teleoperation entirely. The post says the robot now runs its world model and navigation onboard an Nvidia Thor computer, at 4 Hz closed-loop replanning, with no Expert Mode fallback. It says dropping the human fallback turns Neo from a teleoperated demo into a real test of onboard autonomy in homes, that paying customers start in early 2027, and that 1X aims for 50,000 units that year. This is a relay, not 1X's official account. Other posts in the same hour also said 1X is delivering first to friends and family, with wider deliveries in 2027. Not investment advice.

**为什么重要 / Why it matters**

- 中文：这是不同于上一小时 Optimus Gen 3 的人形机器人交付动态。不是投资建议。
- EN: It is a humanoid delivery update separate from the Optimus Gen 3 demo sent last hour. Not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. AI Latest Developments：Magenta Labs 的 SPARTA 通过编写并运行 Python 控制机械臂

### AI Latest Developments: Magenta Labs SPARTA writes and runs Python to control robot arms

**来源 / Source:** AI Latest Developments (@LLLMagentic) · [原帖 / Original post](https://x.com/LLLMagentic/status/2138689148219265073) · **分类 / Category:** 机器人 · 具身智能 / Robotics · embodied AI

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：AI Latest Developments 介绍 Magenta Labs 的 SPARTA，并提到伯克利的 Pieter Abbeel 和 Angjoo Kanazawa。帖文称，SPARTA 是一个会编写并运行 Python 来控制机械臂的机器人使用智能体，只在仿真中用强化学习训练，起点是开放的 Qwen4-35B-A3B，约 30 亿激活参数，可在一张 RTX 5090 上运行，且没有使用人类演示。帖文列出：在 42 项任务的 RoboDojo 上从 12.1% 提升到 52.1%；团队称其表现接近 GPT-6 Astra，API 成本约为十五分之一；同一检查点在真实双臂机器人上零样本完成 50 次中的 37 次。帖文称策略是代码而不是不透明的电机输出，换机器人时读取新的 URDF 而不必重新训练。帖文称先提供托管 API，计划在 2027 年第一季度开源。这些数字是帖文转述的团队说法。
- EN: AI Latest Developments describes SPARTA from Magenta Labs, naming Berkeley's Pieter Abbeel and Angjoo Kanazawa. The post says SPARTA is a robot-use agent that writes and runs Python to control robot arms, trained only with reinforcement learning in simulation, starting from the open Qwen4-35B-A3B, with about 3B active parameters, able to run on one RTX 5090, and with zero human demos. It lists a rise on RoboDojo, 42 tasks, from 12.1% to 52.1%; a team claim that it matches GPT-6 Astra at about one-fifteenth the API cost; and 37 of 50 zero-shot trials on a real dual-arm robot with the same checkpoint. It says the policy is code rather than opaque motor outputs, and that a new robot can be handled by reading the new URDF instead of retraining. It says a hosted API comes first, with open source planned for Q1 2027. These figures are the post's account of the team's claims.

**为什么重要 / Why it matters**

- 中文：这是具身智能方向的机器人智能体，策略以可读代码形式出现。
- EN: It is an embodied-AI robot agent whose policy is written as readable code.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
