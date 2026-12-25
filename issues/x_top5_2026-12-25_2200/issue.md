# X 每小时 Top 5 精选（2026-12-25 15:22 MST） / X Hourly Top 5 Digest (Dec 25, 2026 · 3:22 PM MST)

**2026年12月25日 · 14:22 - 15:22 MST（21:22 - 22:22 UTC）** · Dec 25, 2026 · 2:22 PM - 3:22 PM MST (21:22 - 22:22 UTC)  
生成时间 / Created: 2026-12-25T22:24:54+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> Agent 沙箱安全 · 多模型编程工作流 · NVIDIA SuperSONIC 人形机器人 · Qwen 27B 低成本微调 · 开源与闭源模型市场格局  
> Agent Sandbox Security · Multi-Model Coding Agents · NVIDIA SuperSONIC Humanoid · $10 Qwen 27B Fine-Tuning · Open vs. Closed Weights

_统计窗口：2026年12月25日 14:22 - 15:22 MST（21:22 - 22:22 UTC），严格筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 25, 2:22 PM - 3:22 PM MST (2026-12-25T21:22:12Z - 2026-12-25T22:22:12Z), strictly selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [UC Berkeley RDI 审计 9 款开源 AI Agent 沙箱发现 198 处安全问题，XERJ 推出本地 Rust MCP 审计工具 / UC Berkeley RDI finds 198 security issues across 9 open-source AI agent sandboxes; XERJ ships a local Rust MCP auditor](#item_01)
2. [Claude Code 多模型协同配置：Sonnet 5.5 主写代码、Haiku 5.5 并行检索审计、Opus 5.5 关键节点把关 / Multi-model Claude Code workflow splits tasks across Sonnet 5.5, Haiku 5.5 subagents, and Opus 5.5 as advisor](#item_02)
3. [NVIDIA Research 在宇树 Unitree G1 上发布 SuperSONIC：Jetson Thor 端侧全自主完成 9 分钟清理与上下楼梯 / NVIDIA Research releases SuperSONIC on Unitree G1: 9-minute uncut autonomous cleanup and stairs onboard Jetson Thor](#item_03)
4. [学者仅花 10 美元用个人推文微调开源 Qwen 27B 模型，认为个人微调将迅速改变科研写作 / Researcher fine-tunes open-weight Qwen 27B on his own posts for $10, predicting a shift in scientific writing](#item_04)
5. [回应 ARK Invest 2027 预测：闭源模型占领企业分发，但成本效益与主权需求仍为开源权重留出生产级空间 / Countering ARK Invest's 2027 open-weight bear case: cost-to-output and sovereignty still anchor production inference](#item_05)

---

<a id="item_01"></a>

## 1. UC Berkeley RDI 审计 9 款开源 AI Agent 沙箱发现 198 处安全问题，XERJ 推出本地 Rust MCP 审计工具

### UC Berkeley RDI finds 198 security issues across 9 open-source AI agent sandboxes; XERJ ships a local Rust MCP auditor

**来源 / Source:** Ivan Novikov (@d0znpp) · [原帖 / Original post](https://x.com/d0znpp/status/2136582666019307736) · **分类 / Category:** AI Agent 安全 · MCP 工具 / AI Agent Security · MCP Tooling

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：Ivan Novikov 分享了 UC Berkeley RDI 对包括 NVIDIA OpenShell 和 Anthropic sandbox-runtime 在内的 9 款开源 AI Agent 沙箱的安全审计结果：共发现 198 处安全问题和 63 个高危或严重沙箱逃逸漏洞，其中 170 处位于 Linux 内核之外、73 处源于同一类路径绕过模式。针对此类边界漏洞，其团队开源了 Apache-2.0 的本地 Rust 二进制工具 XERJ，默认在 localhost:9200 作为只读 MCP 服务运行，支持 0.32 毫秒本地混合检索并一键接入 16 种编程 Agent 框架。
- EN: Ivan Novikov highlights UC Berkeley RDI's audit of 9 open-source AI agent sandboxes—including NVIDIA OpenShell and Anthropic sandbox-runtime—which uncovered 198 security issues and 63 high or critical sandbox escapes (170 outside the Linux kernel, 73 from checks guarding one route while missing another). To catch these locally before shipping, his team built XERJ, an Apache-2.0 Rust binary running as a read-only local MCP server with 0.32 ms hybrid symbol/caller search across 16 coding harnesses.

**为什么重要 / Why it matters**

- 中文：直接揭示主流 AI Agent 沙箱的真实安全隐患，并给出可本地接入的开源 MCP 代码审计方案，兼具技术实操与 AI 新闻选题价值。
- EN: Surfaces concrete security gaps in major open-source AI agent sandboxes alongside an Apache-2.0 local MCP tool for safer agent workflows.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. Claude Code 多模型协同配置：Sonnet 5.5 主写代码、Haiku 5.5 并行检索审计、Opus 5.5 关键节点把关

### Multi-model Claude Code workflow splits tasks across Sonnet 5.5, Haiku 5.5 subagents, and Opus 5.5 as advisor

**来源 / Source:** xsmryze (@xsmryze) · [原帖 / Original post](https://x.com/xsmryze/status/2136575631789801621) · **分类 / Category:** AI 编程 Agent · 多模型工作流 / AI Coding Agents · Multi-Model Workflow

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：xsmryze 拆解了一套面向 Claude Code 的多模型分层执行方案：通过 claude --model sonnet --advisor opus 启动，由 Sonnet 5.5 负责主会话编排与代码修改，三个 Haiku 5.5 子 Agent 分别在独立上下文或隔离 worktree 中并行完成仓库映射、grep 调用查找与 diff 审计，Opus 5.5 仅在锁定方案前、同一错误连续出现两次以及最终交付前介入把关，在保证质量的同时大幅降低高价模型 Token 消耗。
- EN: xsmryze details a tiered Claude Code setup launched with `claude --model sonnet --advisor opus`: Sonnet 5.5 runs the main session and edits, three Haiku 5.5 subagents handle read-only repo mapping, grep, and worktree diff audits in parallel, and Opus 5.5 steps in as advisor only before locking a plan, after repeated errors, and at final sign-off—cutting token burn without sacrificing quality.

**为什么重要 / Why it matters**

- 中文：为高强度使用编程 Agent 构建工具和自动化脚本提供了可复用的省 Token 多模型路由范式，也适合做成实用向 AI 短视频。
- EN: Actionable blueprint for cutting AI coding agent token costs across multi-model setups and a strong tutorial angle for AI Shorts.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. NVIDIA Research 在宇树 Unitree G1 上发布 SuperSONIC：Jetson Thor 端侧全自主完成 9 分钟清理与上下楼梯

### NVIDIA Research releases SuperSONIC on Unitree G1: 9-minute uncut autonomous cleanup and stairs onboard Jetson Thor

**来源 / Source:** Antonio Giugno (@aiwithantonio) · [原帖 / Original post](https://x.com/aiwithantonio/status/2136587256366330245) · **分类 / Category:** 具身智能 · 人形机器人 / Embodied AI · Humanoid Robots

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：Antonio Giugno 汇总了 NVIDIA Research 在宇树科技 Unitree G1 人形机器人上推出的 SuperSONIC 成果：机器人完全依托机载 Jetson Thor 算力（无云端依赖、无遥操作）连续完成 9 分钟未剪辑的自主清理任务，包含 4 次垃圾箱往返和 2 段楼梯通行，实测桌面任务成功率 94%、楼梯通行 97.2%、地面抓取 78%，且后续将开源。
- EN: Antonio Giugno highlights NVIDIA Research's SuperSONIC running on a Unitree G1 humanoid: a 9-minute uncut autonomous cleanup with 4 bin trips and 2 flights of stairs, executed entirely onboard Jetson Thor with no cloud or teleoperation—hitting 94% tabletop, 97.2% stairs, and 78% floor-catch success rates, with open-source release planned.

**为什么重要 / Why it matters**

- 中文：将英伟达 Jetson Thor 端侧算力与宇树 G1 人形机器人直接结合，精准对应你关注的人形机器人、具身智能及机器人产业链动向。
- EN: Directly connects NVIDIA Jetson Thor onboard compute with Unitree's G1 humanoid—high-signal progress for robotics tracking and ETF context.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. 学者仅花 10 美元用个人推文微调开源 Qwen 27B 模型，认为个人微调将迅速改变科研写作

### Researcher fine-tunes open-weight Qwen 27B on his own posts for $10, predicting a shift in scientific writing

**来源 / Source:** Mushtaq Bilal, PhD (@MushtaqBilalPhD) · [原帖 / Original post](https://x.com/MushtaqBilalPhD/status/2136584047539408935) · **分类 / Category:** 开源权重模型 · 低成本微调 / Open-Weight Models · Fine-Tuning

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：学术写作博主 Mushtaq Bilal 分享了个人实测：他仅花费 10 美元，用自己的历史 X 推文微调了开源权重模型 Qwen 27B，即可稳定生成贴近其自然表达风格的文本。他据此判断，低门槛个人微调将比外界预期更快地重塑科研与学术写作流程。
- EN: Academic writing educator Mushtaq Bilal shares a first-hand experiment: he fine-tuned the open-weight Qwen 27B model on his own X posts for $10 to generate natural-sounding prose in his voice, arguing accessible fine-tuning will reshape scientific writing sooner than expected.

**为什么重要 / Why it matters**

- 中文：展示了开源权重模型极低成本的个性化微调门槛，对自建个人风格的 AI 新闻脚本与短视频文案工作流很有启发。
- EN: Shows how cheaply open-weight models like Qwen 27B can be personalized—useful for tailoring AI news scripts and YouTube Shorts voice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. 回应 ARK Invest 2027 预测：闭源模型占领企业分发，但成本效益与主权需求仍为开源权重留出生产级空间

### Countering ARK Invest's 2027 open-weight bear case: cost-to-output and sovereignty still anchor production inference

**来源 / Source:** Nebulizer (@SMASIMHO) · [原帖 / Original post](https://x.com/SMASIMHO/status/2136580773142733239) · **分类 / Category:** AI 市场格局 · 开源与闭源 / AI Market Context · Open vs. Closed Weights

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：针对 ARK Invest 首席未来学家关于“2027 年开源权重模型将不可逆地落后”的观点，Nebulizer 指出，尽管政策变化与企业全员订阅正帮助闭源模型（尤其是 Anthropic 相对 OpenAI 的企业分发优势）扩大领先，但在大规模生产推理场景中，特定任务存在智能边际收益递减，叠加单位产出成本与数据主权诉求，闭源模型仍难以吞噬全部市场。
- EN: Responding to ARK Invest's chief futurist predicting open-weight models will fall behind in 2027, Nebulizer notes that while enterprise-wide seats favor closed-weight labs (with Anthropic gaining distribution edge over OpenAI), diminishing marginal returns on intelligence for targeted workloads, cost-to-output economics, and sovereignty keep open-weight inference compelling at production scale.

**为什么重要 / Why it matters**

- 中文：提供了 AI 模型商业化、企业分发与算力推理成本的结构性行业视角，可作为跟踪 AI 产业链与相关板块的背景参考（仅作事实与观点记录，非投资建议）。
- EN: Useful industry framing on enterprise AI distribution versus open-weight inference economics for AI sector tracking (context only, not investment advice).

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
