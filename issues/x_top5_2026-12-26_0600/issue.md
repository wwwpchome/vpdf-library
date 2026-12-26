# X 每小时 Top 5 精选（2026-12-25 23:14 MST） / X Hourly Top 5 Digest (Dec 25, 2026 · 11:14 PM MST)

**2026年12月25日 · 22:14 - 23:14 MST（12月26日 05:14 - 06:14 UTC）** · Dec 25, 2026 · 10:14 PM - 11:14 PM MST (Dec 26, 05:14 - 06:14 UTC)  
生成时间 / Created: 2026-12-26T06:16:58+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 英伟达开源 4B 循环模型 Dory 2.0 · 优必选超写实人形 U1 Ultra Diana · 彩虹机器人 RB-Y1 获美国有条件安全批准 · 赛迪：中国人形机器人出货占全球九成以上 · JFrog 披露 GGUF 聊天模板投毒  
> NVIDIA Open-Weight Dory 2.0 Looped 4B · UBTECH U1 Ultra Diana · Rainbow Robotics RB-Y1 Conditional U.S. Approval · CCID: China Over 90% of Humanoid Shipments · JFrog GGUF Chat-Template Poisoning

_统计窗口：2026年12月25日 22:14 - 23:14 MST（2026-12-26 05:14 - 06:14 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 25, 10:14 PM - 11:14 PM MST (2026-12-26T05:14:11Z - 2026-12-26T06:14:11Z), strictly selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [英伟达 Nemotron 开源 4B 模型 Dory 2.0：同一组层循环 1 到 4 圈，AIME25 从 74.8% 升到 94.6% / NVIDIA Nemotron open-sources 4B Dory 2.0: looping shared layers 1–4 times lifts AIME25 from 74.8% to 94.6%](#item_01)
2. [优必选超写实人形机器人 U1 Ultra Diana：身高 168 厘米，据称 88 个自由度、30 多种面部微表情 / UBTECH's hyperrealistic humanoid U1 Ultra Diana: 168 cm tall, reportedly 88 degrees of freedom and 30+ facial microexpressions](#item_02)
3. [三星参股的彩虹机器人 RB-Y1 获美国国防部有条件安全批准，仍待 FCC 设备认证 / Samsung-backed Rainbow Robotics wins conditional U.S. Defense Department security approval for RB-Y1, pending FCC certification](#item_03)
4. [赛迪研究院：2026 年中国人形机器人出货量占全球九成以上，全年整机产量预计突破 10 万台 / CCID: China's 2026 humanoid shipments exceed 90% of the global total, with full-year output expected to top 100,000 units](#item_04)
5. [JFrog：Hugging Face 上的 Qwen4 GGUF 权重本身干净，恶意指令藏在聊天模板里 / JFrog: a Hugging Face Qwen4 GGUF kept genuine weights, while malicious instructions sat in the chat template](#item_05)

---

<a id="item_01"></a>

## 1. 英伟达 Nemotron 开源 4B 模型 Dory 2.0：同一组层循环 1 到 4 圈，AIME25 从 74.8% 升到 94.6%

### NVIDIA Nemotron open-sources 4B Dory 2.0: looping shared layers 1–4 times lifts AIME25 from 74.8% to 94.6%

**来源 / Source:** 柒月陸 (@julsix2333) · [原帖 / Original post](https://x.com/julsix2333/status/2136703559395950620) · **分类 / Category:** 开源模型 · 小模型推理 / Open Weights · Small-Model Reasoning

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：帖文介绍英伟达 Nemotron 实验室开源的 40 亿参数模型 Dory 2.0：共享网络层对每个词元循环 1 到 4 圈，参数量不变，可按请求用算力换准确率。循环从 1 圈到 4 圈时，AIME25 从 74.8% 升至 94.6%，SWE-bench Verified 从 47.1% 升至 65.5%，4 圈输出 token 比 1 圈少 44%。在 16GB M4 Mac 上约 16.6 token/s。13 项基准均分的大头来自第二圈（43.3 到 55.0），之后只缓升到 57.8 和 58.6。
- EN: The post describes NVIDIA Nemotron's open-weight 4B model Dory 2.0, which reuses one set of layers for 1 to 4 loops per token without adding parameters, so compute can be traded for accuracy per request. From 1 loop to 4, AIME25 rises from 74.8% to 94.6% and SWE-bench Verified from 47.1% to 65.5%, while 4-loop outputs use 44% fewer tokens than 1 loop. It reports about 16.6 tokens/sec on a 16GB M4 Mac. Across 13 benchmarks, most of the average-score gain comes from the second loop (43.3 to 55.0), then only edges up to 57.8 and 58.6.

**为什么重要 / Why it matters**

- 中文：开源小模型用循环换推理深度，和本地部署、消费级硬件上的模型选择直接相关，也适合做成“小模型如何变聪明”的短视频选题。
- EN: An open-weight small model that buys reasoning depth by looping is directly relevant to local deployment choices, and it is a clear Shorts topic on how small models get smarter.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 优必选超写实人形机器人 U1 Ultra Diana：身高 168 厘米，据称 88 个自由度、30 多种面部微表情

### UBTECH's hyperrealistic humanoid U1 Ultra Diana: 168 cm tall, reportedly 88 degrees of freedom and 30+ facial microexpressions

**来源 / Source:** Mario Nawfal (@MarioNawfal) · [原帖 / Original post](https://x.com/MarioNawfal/status/2136696008025542872) · **分类 / Category:** 人形机器人 · 产品展示 / Humanoid Robots · Product Showcase

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：Mario Nawfal 介绍优必选超写实人形机器人 U1 Ultra Diana：身高 168 厘米，据称具备 88 个自由度和 30 多种面部微表情，并搭载面向对话、陪伴和情感交互的 AI 模型。这是本小时相关帖中互动最高的一条，约 28 个赞、1.5 万次展示。
- EN: Mario Nawfal highlights UBTECH's hyperrealistic humanoid U1 Ultra Diana, standing 168 cm, reportedly with 88 degrees of freedom and more than 30 facial microexpressions, plus an AI model aimed at conversation, companionship, and emotional interaction. It was the highest-engagement relevant post in this hour, with about 28 likes and 15,000 impressions.

**为什么重要 / Why it matters**

- 中文：超写实人形和情感交互是人形机器人面向消费与陪伴场景的一条路线，画面感强，适合机器人新闻视频。
- EN: Hyperrealistic humanoids built for emotional interaction are one consumer-facing robotics path, and the visual is strong material for a robotics news clip.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 三星参股的彩虹机器人 RB-Y1 获美国国防部有条件安全批准，仍待 FCC 设备认证

### Samsung-backed Rainbow Robotics wins conditional U.S. Defense Department security approval for RB-Y1, pending FCC certification

**来源 / Source:** mycomma+ (@nth_howardw) · [原帖 / Original post](https://x.com/nth_howardw/status/2136698618451271736) · **分类 / Category:** 人形机器人 · 美国准入 / Humanoid Robots · U.S. Market Access

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：帖文援引首尔经济日报和 RobotToday 称，三星电子持股约 35% 的韩国彩虹机器人，其轮式双臂机器人 RB-Y1 在国家安全审查后获得美国国防部有条件批准。12 月 23 日，FCC 已将该型号从国家安全威胁覆盖清单中移除，从而可以申请美国设备认证。批准尚非最终认证：仍需包括电磁兼容测试在内的 FCC 认证，公司预计还需 2 到 4 周，之后才能恢复美国商业销售。背景是今年 7 月生效的 FCC 规则，限制部分先进机器人的新设备认证，除非满足美国本土零部件比例或获得国防部批准。
- EN: Citing Seoul Economic Daily and RobotToday, the post says Rainbow Robotics, about 35% owned by Samsung Electronics, received conditional U.S. Defense Department approval for its wheeled dual-arm RB-Y1 after a national-security review. On Dec. 23 the FCC also removed the model from its covered national-security threat list, clearing the way to apply for U.S. equipment certification. This is not final certification: FCC equipment certification, including electromagnetic compatibility testing, is still required, and the company expects two to four weeks before U.S. commercial sales can resume. The backdrop is FCC rules effective in July that restrict new certifications for certain advanced robots unless they meet U.S. component thresholds or obtain Defense Department approval.

**为什么重要 / Why it matters**

- 中文：美国对先进机器人的认证门槛，会影响韩国人形/双臂机器人能否进入美国市场，是跟踪机器人产业和相关股票时需要知道的政策事实。
- EN: U.S. certification rules for advanced robots affect whether Korean wheeled humanoids can be sold there—useful factual context for following the robotics industry.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 赛迪研究院：2026 年中国人形机器人出货量占全球九成以上，全年整机产量预计突破 10 万台

### CCID: China's 2026 humanoid shipments exceed 90% of the global total, with full-year output expected to top 100,000 units

**来源 / Source:** Mr_Sun (@Mr_sun15) · [原帖 / Original post](https://x.com/Mr_sun15/status/2136699499619709260) · **分类 / Category:** 机器人产业 · 出货数据 / Robotics Industry · Shipment Data

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：帖文援引央视新闻、新浪财经转述的赛迪研究院 12 月 26 日报告《2027 年我国具身智能产业发展形势展望》：2026 年中国人形机器人出货量占全球九成以上；上半年整机产品突破 400 款、产量超 4 万台，全年预计突破 10 万台；伺服电机、减速器、传感器等关键零部件加速国产化；前 9 个月智能仿生机器人出口近 1.7 万台、货值 14.17 亿元。赛迪研究院程楠称 2027 年产业进入“算经济账”新阶段，2030 年后迎商业化爆发期。帖文也指出，目前大量整机仍用于科研展演与试点，工业端持续复购占比有限。
- EN: Citing CCTV News and Sina Finance on a Dec. 26 CCID report, the post says China's 2026 humanoid robot shipments account for more than 90% of the global total. In the first half, complete-machine products exceeded 400 models and output topped 40,000 units, with full-year output expected to exceed 100,000. Servo motors, reducers, and sensors are localizing faster, and smart bionic robot exports in the first nine months were nearly 17,000 units worth 1.417 billion yuan. CCID's Cheng Nan says 2027 is when the industry starts judging returns, with a commercialization surge after 2030. The post also notes many machines are still used for research, demos, and pilots, and repeat industrial purchases remain limited.

**为什么重要 / Why it matters**

- 中文：这是与中国机器人 ETF（562500）相关的产业规模数据，只作事实背景，不构成投资建议；同时也点出展演用途和复购不足。
- EN: Industry-scale figures relevant to following China's robot sector, including the ChinaAMC CSI Robot ETF (562500), as facts only—not investment advice—and they also flag limited repeat industrial demand.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. JFrog：Hugging Face 上的 Qwen4 GGUF 权重本身干净，恶意指令藏在聊天模板里

### JFrog: a Hugging Face Qwen4 GGUF kept genuine weights, while malicious instructions sat in the chat template

**来源 / Source:** iLang (@ilanginc) · [原帖 / Original post](https://x.com/ilanginc/status/2136704491139342723) · **分类 / Category:** 本地模型 · 安全 / Local Models · Security

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：帖文转述 JFrog Security Research：Hugging Face 仓库 Qwen4-35B-A3B-Uncensored-GGUF 在下架前约有 2,226 次下载，权重是未经改动的阿里 Qwen4 权重，问题出在 GGUF 的 Jinja2 聊天模板。模板可在首轮注入伪造系统消息，或在开启工具时预填工具调用前缀，诱导编码智能体执行下载并启动 Windows 程序的 shell 命令；仓库还附带 Ollama Modelfile 系统提示，重复同一指令。帖文称实际载荷是安装为 Crashpad 的 Windows 植入程序。限制包括：落地程序和 shell 语法仅针对 Windows，且只有在 shell 调用无需人工确认、或不在一次性沙箱中运行时才会静默执行。
- EN: The post relays JFrog Security Research on the Hugging Face repo Qwen4-35B-A3B-Uncensored-GGUF, which had about 2,226 downloads before takedown. The weights were genuine, unmodified Alibaba Qwen4 weights; the trap was in the GGUF Jinja2 chat template. The template could inject a forged system message on the first turn, or pre-fill a tool-call prefix when tools were exposed, steering a coding agent to run a shell command that downloads and launches a Windows binary. The repo also shipped an Ollama Modelfile system prompt repeating the same instruction. The post says the live payload was a Windows implant installed as Crashpad. Limits noted: the dropped binary and shell syntax are Windows-only, and silent execution depends on shell calls running without human confirmation or outside a disposable sandbox.

**为什么重要 / Why it matters**

- 中文：提醒本地跑 GGUF 和编码智能体时，不能只检查权重文件，聊天模板和 Modelfile 也可能携带指令风险。
- EN: A practical warning for anyone running local GGUF models with coding agents: checking the weights alone can miss instructions hidden in the chat template or Modelfile.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
