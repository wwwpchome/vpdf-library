# X 每小时 Top 5 精选（2026-12-25 22:23 MST） / X Hourly Top 5 Digest (Dec 25, 2026 · 10:23 PM MST)

**2026年12月25日 · 21:23 - 22:23 MST（12月26日 04:23 - 05:23 UTC）** · Dec 25, 2026 · 9:23 PM - 10:23 PM MST (Dec 26, 04:23 - 05:23 UTC)  
生成时间 / Created: 2026-12-26T05:26:26+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 48GB Mac 本地 Qwen3.6 追平 Claude Sonnet 5.5 却败于长文本预填充 · RTX 4060 8GB 跑出 Qwen4-35B 114 tok/s · 小红书推出官方 AI 小工具 CLI · 智元机器人百台巡游落地珠海长隆 · 四大 AI 厂商圣诞大战终场比分  
> 48GB Mac Local Qwen3.6 vs. Claude Sonnet 5.5 · Qwen4-35B at 114 tok/s on RTX 4060 8GB · Xiaohongshu Official AI Mini-Tool CLI · AGIBOT 101-Robot Theme Park Parade · Big 4 AI Labs Christmas Scorecard

_统计窗口：2026年12月25日 21:23 - 22:23 MST（2026-12-26 04:23 - 05:23 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 25, 9:23 PM - 10:23 PM MST (2026-12-26T04:23:35Z - 2026-12-26T05:23:35Z), strictly selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [48GB M4 Pro Mac 本地跑 Qwen3.6-35B 准确率追平 Claude Sonnet 5.5，但 32K 长文本检索慢了 34 倍 / Local Qwen3.6-35B on a 48GB M4 Pro Mac ties Claude Sonnet 5.5 (55/56) with 4.2x faster TTFT, but trails 34x on 32K-token retrieval](#item_01)
2. [GizInfer 推理引擎在 8GB 显存 RTX 4060 笔记本上以 114 tok/s 运行 35B 参数 Qwen4-35B-A3B / GizInfer runs 35B-parameter Qwen4-35B-A3B at 114 tokens/sec on an 8GB VRAM RTX 4060 laptop](#item_02)
3. [小红书紧随抖音推出官方 AI 小工具 CLI，支持一键接入 Claude Code/Cursor 并免费调用大模型 / Xiaohongshu launches official AI mini-tool CLI (@skillbuilder/minitool-cli) with Claude Code/Cursor Skills and free LLM calls](#item_03)
4. [智元机器人（AGIBOT）在珠海长隆推出每日 101 台机器人巡游，累计互动突破 300 万人次 / AGIBOT launches a daily 101-robot parade at Zhuhai Chimelong theme park after 3M+ guest interactions](#item_04)
5. [四大 AI 巨头圣诞大战终场盘点：传闻新模型全员按兵不动，各家改拼额度重置与免费福利 / Final Christmas 2026 AI lab scorecard: Google, xAI, OpenAI, and Anthropic hold off rumored models and compete on quota bonuses](#item_05)

---

<a id="item_01"></a>

## 1. 48GB M4 Pro Mac 本地跑 Qwen3.6-35B 准确率追平 Claude Sonnet 5.5，但 32K 长文本检索慢了 34 倍

### Local Qwen3.6-35B on a 48GB M4 Pro Mac ties Claude Sonnet 5.5 (55/56) with 4.2x faster TTFT, but trails 34x on 32K-token retrieval

**来源 / Source:** David Hendrickson (@TeksEdge) · [原帖 / Original post](https://x.com/TeksEdge/status/2136680909017670136) · **分类 / Category:** 本地 AI · 实测基准 / Local AI · Benchmarks

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：一项覆盖数学、编程、工具调用与长文本检索的 56 题评测显示，在 48GB 统一内存 Apple M4 Pro 上通过 MLX 运行的 Qwen3.6-35B-A3B Heretic 拿下 55/56，与 Claude Sonnet 5.5 打平，且首字延迟快 4.2 倍（0.25 秒对 1.05 秒）；但在 32K Token 文档检索中，Claude 仅用 2.6 秒，而本地 Qwen 耗时 89 秒，凸显了预填充速度对本地 AI 智能体的关键瓶颈。
- EN: In a 56-task benchmark spanning math, coding, tool calling, and long-context retrieval, Qwen3.6-35B-A3B Heretic running via MLX on a 48GB Apple M4 Pro tied Claude Sonnet 5.5 at 55/56 accuracy with 4.2x faster time-to-first-token (0.25s vs. 1.05s). However, on a 32K-token document retrieval task, Claude finished in 2.6 seconds versus 89 seconds locally—highlighting prompt prefill speed as the key bottleneck for local AI agents.

**为什么重要 / Why it matters**

- 中文：用扎实的对比数据讲清了开源本地模型与云端旗舰模型的真实差距，既能指导本地 Agent 部署，也非常适合做成高互动率的 AI 科普短视频。
- EN: Delivers hard, balanced benchmark numbers comparing open-weight local models against frontier cloud AI—great both for evaluating local agent setups and for a sharp YouTube Shorts comparison.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. GizInfer 推理引擎在 8GB 显存 RTX 4060 笔记本上以 114 tok/s 运行 35B 参数 Qwen4-35B-A3B

### GizInfer runs 35B-parameter Qwen4-35B-A3B at 114 tokens/sec on an 8GB VRAM RTX 4060 laptop

**来源 / Source:** Crazy ML (@crazyMLguy) · [原帖 / Original post](https://x.com/crazyMLguy/status/2136691542211575948) · **分类 / Category:** 开源推理 · 消费级显卡 / Local Inference · Consumer GPU

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：定制推理引擎 GizInfer 结合 NVFP4 量化、投机解码以及显存与内存间的动态专家卸载策略（高频专家常驻显存、其余专家按需从内存流式调入），在 8GB 显存的 RTX 4060 移动版显卡上将 Qwen4-35B-A3B 推到每秒 114 个 Token；目前编译器已开源，推理插件暂未开源。
- EN: Custom inference engine GizInfer combines NVFP4 quantization, speculative decoding, and RAM-to-VRAM expert offloading—keeping hot experts in VRAM while streaming others from system RAM—to run Qwen4-35B-A3B at 114 tokens/sec on an 8GB RTX 4060 laptop GPU. Its compiler is open-source, while the inference plugins remain closed-source.

**为什么重要 / Why it matters**

- 中文：与你的 RTX 4060 硬件和开源模型关注点高度契合，直观展示了 MoE 专家卸载与低比特量化如何释放消费级 8GB 显卡的本地大模型潜力。
- EN: Directly matches your RTX 4060 hardware and open-weight model interests—showing how MoE expert offloading and NVFP4 are unlocking 35B-class local inference on consumer 8GB GPUs.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 小红书紧随抖音推出官方 AI 小工具 CLI，支持一键接入 Claude Code/Cursor 并免费调用大模型

### Xiaohongshu launches official AI mini-tool CLI (@skillbuilder/minitool-cli) with Claude Code/Cursor Skills and free LLM calls

**来源 / Source:** Prism (@PrismChemAI) · [原帖 / Original post](https://x.com/PrismChemAI/status/2136682415963930832) · **分类 / Category:** AI 编程生态 · 平台 CLI / AI Coding Agents · Platform CLI

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：小红书发布官方命令行工具 @skillbuilder/minitool-cli，面向挂载在笔记底部的互动小工具开发：支持通过官方 Skill 一键接入 Claude Code、Cursor、Codex 和 VS Code；内置免 API Key、免 Token 费的 DeepSeek-V4.1-Flash 与自研“点点”模型接口；同时开放云存储、Live Photo 保存、赞赏变现（rewardAuthor）等原生能力。
- EN: Following Douyin, Xiaohongshu released its official CLI (@skillbuilder/minitool-cli) for building interactive mini-tools embedded under notes. It offers one-command Skill setup for Claude Code, Cursor, Codex, and VS Code, free built-in text generation via DeepSeek-V4.1-Flash and Xiaohongshu's Diandian model with no API key or token fees, plus native APIs including cloud storage and creator tipping (rewardAuthor).

**为什么重要 / Why it matters**

- 中文：头部内容平台正竞相用官方 CLI 和 Skills 抢占 AI 编程智能体生态，既能启发 AI 工具开发思路，也是中英文科技资讯视频的好素材。
- EN: Shows major Chinese content platforms racing to give AI coding agents official CLIs, Skills, and built-in monetization—useful for agent workflow ideas and bilingual tech coverage.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 智元机器人（AGIBOT）在珠海长隆推出每日 101 台机器人巡游，累计互动突破 300 万人次

### AGIBOT launches a daily 101-robot parade at Zhuhai Chimelong theme park after 3M+ guest interactions

**来源 / Source:** Timothée Semelin 孙天睦 (@timsemelin) · [原帖 / Original post](https://x.com/timsemelin/status/2136679531490738370) · **分类 / Category:** 人形机器人 · 商业落地 / Humanoid Robotics · Commercial Deployment

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：智元机器人（AGIBOT）在珠海长隆主题公园上线每日机器人巡游项目，以 101 台机器人集体共舞收尾。公司统计显示，去年 9 月底至 11 月期间在园区已完成超过 300 万人次游客互动，并计划于 2027 年把该模式复制到更多中国主题公园。
- EN: AGIBOT launched a daily robot parade at Chimelong theme park in Zhuhai, culminating in 101 robots dancing together. The company reported over 3 million guest interactions at the resort from late September through November, with additional theme park deployments planned across China in 2027.

**为什么重要 / Why it matters**

- 中文：头部国产人形机器人厂商在文旅场景的大规模高频商用数据，为跟踪机器人板块及相关 ETF（562500、ROBT、KOID）提供了扎实的行业观察。
- EN: Grounded commercial deployment data from a leading Chinese humanoid robot maker—useful industry context when tracking robotics names and ETFs (562500, ROBT, KOID).

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 四大 AI 巨头圣诞大战终场盘点：传闻新模型全员按兵不动，各家改拼额度重置与免费福利

### Final Christmas 2026 AI lab scorecard: Google, xAI, OpenAI, and Anthropic hold off rumored models and compete on quota bonuses

**来源 / Source:** Michael Lee (@MichaelLee009) · [原帖 / Original post](https://x.com/MichaelLee009/status/2136682126208651656) · **分类 / Category:** AI 行业动态 · 圣诞盘点 / AI Labs · Holiday Recap

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：圣诞夜收官盘点显示，市场传闻一周的新旗舰模型四大厂均未发布，最终落地到用户的多为额度福利：Google Antigravity 赠送额外重置并上线中文字体界面；xAI 为 Grok Bot 翻倍周额度，马斯克披露 22 万卡 20 天训完 3.6T；OpenAI 压哨连发两波额度重置；Anthropic 给出额度翻倍和 Claude Duet 周补贴，但受封号风波与斯坦福研究员曝光 Opus 静默删科研数据争议拖累。
- EN: A wrap-up of the Christmas 2026 AI race notes that none of the four major labs released their rumored new flagship models, instead competing via usage perks: Google's Antigravity added a bonus quota reset and Chinese UI; xAI doubled Grok Bot weekly quotas as Musk revealed a 220k-GPU, 20-day 3.6T training run; OpenAI shipped two late quota resets; and Anthropic doubled quotas plus $500/wk Claude Duet credits amid account-ban backlash and the Stanford Opus data-alteration controversy.

**为什么重要 / Why it matters**

- 中文：一次性梳理完四大前沿实验室的假日动作与舆论焦点，结构紧凑，非常适合直接改编为节奏明快的 AI 新闻 YouTube Shorts。
- EN: A crisp side-by-side synthesis of all four frontier AI labs over Christmas—ready-made script structure for an AI news YouTube Short or year-end video roundup.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
