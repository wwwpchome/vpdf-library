# X 平台每小时 Top 5 精选 / Hourly Top 5 X Posts

**2026年12月25日 02:21 - 03:21 MST（09:21-10:21 UTC）** · Dec 25, 2:21 AM - 3:21 AM MST  
生成时间 / Created: 2026-12-25T10:21:07.179Z  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> 编程智能体变身 3D 视频编辑器 · 英伟达开源 SkillSpector 扫描工具 · 开发者反制协议获 2.4 万星 · Antseed 免费开放 16 款开源模型 · 美光谈人形机器人内存与存储需求  
> Coding agents as 3D video editors · NVIDIA open-sources SkillSpector · Developer anti-restriction license hits 24k GitHub stars · Antseed makes 16 open-weight models free · Micron on humanoid memory and storage demand

_统计窗口：2026年12月25日 02:21 - 03:21 MST（09:21-10:21 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接与已报道过的同一事件。投资与公司相关数据标注为原帖引用，仅陈述事实，不构成投资建议。_  
_Window: Dec 25, 2:21 AM - 3:21 AM MST (2026-12-25T09:21:07Z - 2026-12-25T10:21:07Z), strictly selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues. Company and market details are attributed as cited in the posts; facts only, not investment advice._

## 目录 / Contents

1. [开源研究项目让编程智能体通过 Blender 操控 3D 场景并编辑视频 / Open-Source Research Turns AI Coding Agents Into Blender-Based 3D Video Editors](#item_01)
2. [英伟达以 Apache 2.0 开源 SkillSpector，用于安装前扫描 AI 智能体技能包 / NVIDIA Open-Sources SkillSpector Under Apache 2.0 to Audit AI Agent Skills](#item_02)
3. [针对模型训练限制条款的开发者协议五天收获 2.4 万 GitHub 星标 / Developer License Responding to AI Training-Research Restrictions Hits 24,000 GitHub Stars](#item_03)
4. [Antseed 官方宣布圣诞期间免费开放 16 款开源权重模型 / Antseed Makes 16 Open-Weight Models Free on Its Platform for Christmas](#item_04)
5. [美光财报会提及物理 AI：客户预计 2030 年人形与先进工业机器人年销量达数百万台 / Micron Highlights Physical AI and Humanoid Memory Needs on Its Earnings Call](#item_05)

---

<a id="item_01"></a>

## 1. 开源研究项目让编程智能体通过 Blender 操控 3D 场景并编辑视频

### Open-Source Research Turns AI Coding Agents Into Blender-Based 3D Video Editors

**来源 / Source:** Mark Kretschmann (@mark_k) · [原帖 / Original post](https://x.com/mark_k/status/2136404104142315784) · **分类 / Category:** AI 视频 · 编程智能体 / AI Video · Coding Agents

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：帖文介绍了一项最新开源研究项目，可将 Codex、Claude Code 等 AI 编程智能体变成 3D 视频编辑器。其流程是先把原始视频重建为 Blender 中可编辑的 3D 场景，再由智能体编写 Python 代码操控物体、计算镜头轨迹并模拟物理效果，自我检查并调试后再交由视频生成模型完成最终渲染。帖文称，研究人员使用 DeepSeek V4.1 Flash 作为编程智能体，在不改动底层视频模型的情况下，将 MiniMax H3 的指令遵循分数从 78.7 提升至 95.7，并在测试的全部四项基准中位列通用视频编辑器第一。
- EN: The post highlights a new open-source research project that turns AI coding agents such as Codex and Claude Code into 3D video editors. The system reconstructs source footage as an editable 3D scene in Blender, writes Python code to manipulate objects, camera trajectories, and physics, inspects and debugs its own output, and then hands the scene to a video generation model for final rendering. According to the post, using DeepSeek V4.1 Flash as the coding agent raised MiniMax H3's instruction-following score from 78.7 to 95.7 without modifying the underlying video model, ranking first among general-purpose video editors across all four benchmarks tested.

**为什么重要 / Why it matters**

- 中文：把编程智能体与视频生成结合，提供了更可控的镜头与场景编辑思路，直接关联 AI 新闻视频与 YouTube Shorts 制作。
- EN: Combines AI coding agents with video generation for tighter camera and scene control, directly relevant to making AI news videos and YouTube Shorts.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 英伟达以 Apache 2.0 开源 SkillSpector，用于安装前扫描 AI 智能体技能包

### NVIDIA Open-Sources SkillSpector Under Apache 2.0 to Audit AI Agent Skills

**来源 / Source:** Daily Dose of Data Science (@DailyDoseOfDS_) · [原帖 / Original post](https://x.com/DailyDoseOfDS_/status/2136394025116803431) · **分类 / Category:** AI 智能体 · 开源安全 / AI Agents · Open-Source Security

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：帖文介绍了英伟达以 Apache 2.0 协议开源的智能体技能安全扫描工具 SkillSpector，支持扫描 Claude Code、Codex CLI 和 Gemini 的技能包。帖文指出，第三方技能包不只包含文本说明，还打包了可执行代码，一旦运行就拥有与用户相同的权限；并引述研究称约四分之一的公开技能存在漏洞。SkillSpector 支持本地目录、单个 .md 文件、GitHub 链接或压缩包，先通过静态扫描排查凭据窃取、数据外泄、提示词注入与实时 CVE 依赖风险，再可选用大模型进行意图复核，最终给出 0 到 100 的风险分和“安全 / 谨慎 / 勿安装”结论。
- EN: The post covers SkillSpector, an Apache 2.0 open-source security scanner from NVIDIA for auditing AI agent skills used with Claude Code, Codex CLI, and Gemini. It notes that third-party skills bundle executable code that runs with the user's own permissions, citing research that roughly 1 in 4 public skills carry a vulnerability. SkillSpector accepts a local folder, single skill .md file, GitHub URL, or zip archive, runs a fast static pass for credential harvesting, data leaks, prompt injection, and live CVE dependency checks, plus an optional LLM pass to filter false positives, outputting a 0–100 risk score and a safe, caution, or do-not-install verdict.

**为什么重要 / Why it matters**

- 中文：随着开发者频繁从 GitHub 拉取智能体技能包，英伟达这套开源扫描工具具有很强的日常实用价值。
- EN: Practical open-source security tooling from NVIDIA for anyone building or installing third-party AI agent skills.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 针对模型训练限制条款的开发者协议五天收获 2.4 万 GitHub 星标

### Developer License Responding to AI Training-Research Restrictions Hits 24,000 GitHub Stars

**来源 / Source:** 0xMarioNawfal (@RoundtableSpace) · [原帖 / Original post](https://x.com/RoundtableSpace/status/2136397790687133910) · **分类 / Category:** AI 实验室 · 开源协议 / AI Labs · Open-Source Licensing

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：帖文梳理了近期围绕 AI 实验室限制条款的开发者争议：12 月 18 日 Anthropic 表示其下一代 Claude 模型将阻止关于如何训练语言模型的研究，但内部模型不受此限；次日开发者发布“MIT + NO CLAUDE”协议，允许除 Anthropic 外的所有人免费使用代码，五天内在 GitHub 上获得 2.4 万颗星。帖文称，目前的 1.1 版本已去掉单一公司名称，改为限制所有采取同样做法的 AI 实验室，同时也引发了关于此类定向排他条款是否仍属开源的争论。
- EN: The post recaps a fast-moving developer controversy over AI lab restrictions: on December 18, Anthropic said its next Claude model would block research on how to train language models while its own internal models would not carry the block; on December 19, developers published "MIT + NO CLAUDE," offering free code to everyone except Anthropic, which reached 24,000 GitHub stars in five days. Version 1.1 now drops the company name to cover any AI lab imposing the same restriction, sparking debate over both the restriction itself and whether targeted exclusions still count as open source.

**为什么重要 / Why it matters**

- 中文：反映了前沿模型限制与开源社区之间日益升温的摩擦，是值得关注的 AI 实验室动态与新闻选题。
- EN: Captures rising friction between frontier-lab restrictions and the open-source developer community—high-signal AI industry news.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. Antseed 官方宣布圣诞期间免费开放 16 款开源权重模型

### Antseed Makes 16 Open-Weight Models Free on Its Platform for Christmas

**来源 / Source:** Antseed (@Antseed) · [原帖 / Original post](https://x.com/Antseed/status/2136403346961654160) · **分类 / Category:** 开源模型 · 平台动态 / Open-Weight Models · Platform Release

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：Antseed 官方账号发帖宣布，圣诞节期间平台上的 16 款开源权重模型全部免费开放使用。清单涵盖 DeepSeek V4.1 Flash、DeepSeek V4 Flash 0423、GLM 5.3 Flash、GLM 4.7 Flash、Google Gemma 4（E4b、26B A4B、31B）、GPT OSS 120B、Llama 3.1 8B、MiMo-V2.6-Flash、MiniMax M3.1 Flash、Mistral Nemo、Mistral Small 3.2 24B、NVIDIA Nemotron 3.5 Lightning 30B、Qwen 2.5 7B 以及 Qwen 3 235B A22B。
- EN: Antseed's official account announced that 16 open-weight models are free on its platform right now as a Christmas release. The list includes DeepSeek V4.1 Flash, DeepSeek V4 Flash 0423, GLM 5.3 Flash, GLM 4.7 Flash, Google Gemma 4 (E4b, 26B A4B, and 31B), GPT OSS 120B, Llama 3.1 8B, MiMo-V2.6-Flash, MiniMax M3.1 Flash, Mistral Nemo, Mistral Small 3.2 24B, NVIDIA Nemotron 3.5 Lightning 30B, Qwen 2.5 7B, and Qwen 3 235B A22B.

**为什么重要 / Why it matters**

- 中文：一手官方发布，方便零成本横向测试多款热门开源权重模型。
- EN: A primary-source release giving immediate free access to test a broad lineup of current open-weight models side by side.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 美光财报会提及物理 AI：客户预计 2030 年人形与先进工业机器人年销量达数百万台

### Micron Highlights Physical AI and Humanoid Memory Needs on Its Earnings Call

**来源 / Source:** 美股叮丹铛 (@DINGDANDANG) · [原帖 / Original post](https://x.com/DINGDANDANG/status/2136399588328370624) · **分类 / Category:** 人形机器人 · 硬件供应链 / Humanoids · Hardware Supply Chain

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：帖文梳理了美光 CEO 在 12 月 17 日财报电话会上的表态：客户预计到 2030 年，人形机器人与先进工业机器人的年销量将达到数百万台，而一台高端人形机器人可能需要超过 100GB DRAM 与数 TB 存储，以支持环境感知、多传感器数据处理和本地低延迟边缘 AI 推理。帖文同时提到美光此前退出 Crucial 消费级业务、将产能转向战略与高增长市场，并提醒“数百万台”属于客户对 2030 年的远期预测，而非已签订单，量产节奏与降本仍需时间验证。以上内容为原帖转述，仅陈述事实。
- EN: The post summarizes Micron's CEO remarks from its December 17 earnings call: customers project annual sales of humanoid and advanced industrial robots reaching millions of units by 2030, and a high-end humanoid robot can require over 100GB of DRAM plus terabytes of storage for perception, sensor processing, and low-latency on-device AI inference. It notes Micron's earlier exit from the consumer Crucial line to refocus capacity on strategic growth markets and cautions that the multi-million-unit figure is a 2030 customer forecast rather than booked near-term orders. Details are as reported in the post; facts only.

**为什么重要 / Why it matters**

- 中文：提供人形机器人放量对上游内存与存储需求的具体硬件背景，有助于跟踪机器人板块基本面；不构成投资建议。
- EN: Concrete supply-chain context connecting humanoid-robot scaling to memory and storage demand, useful for tracking robotics sector fundamentals; not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
