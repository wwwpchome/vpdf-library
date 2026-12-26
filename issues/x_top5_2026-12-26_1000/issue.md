# X 每小时 Top 5 精选（2026-12-26 03:17 MST） / X Hourly Top 5 Digest (Dec 26, 2026 · 3:17 AM MST)

**2026年12月26日 · 02:17 MST - 03:17 MST（12月26日 09:17 - 10:17 UTC）** · Dec 26, 2026 · 2:17 AM - 3:17 AM MST (Dec 26, 09:17 - 10:17 UTC)  
生成时间 / Created: 2026-12-26T10:21:23+00:00  
格式 / Format: 标准 Markdown + HTML + JSON + SVG + MP3（Voice Anything） · [HTML 版 / HTML version](./index.html) · [清单 / Manifest](./issue.json)

> DeepSeek Search API 新增图片搜索 · 不出镜 AI 短视频流程 · 广东鸿图机器人题材上涨与订单澄清 · RUABench 实时具身评测 · Dify v1.21.1  
> DeepSeek Search API adds image search · Faceless AI Shorts workflow · Guangdong Hongtu robot-theme rally and order clarification · RUABench realtime embodied evaluation · Dify v1.21.1

_统计窗口：2026年12月26日 02:17 至 03:17 MST（2026-12-26 09:17 - 10:17 UTC），筛选自过去 1 小时内的真实原帖，每条主题仅选一条，并剔除历史已推送链接。_  
_Window: Dec 26, 2:17 AM - 3:17 AM MST (2026-12-26T09:17:30Z - 2026-12-26T10:17:30Z), selected from original posts in the last 1 hour, one post per story, and deduplicated against earlier issues._

## 目录 / Contents

1. [DeepSeek Search API 新增图片搜索：支持以文搜图、以图搜图和局部搜索，价格与文本搜索相同，每 1,000 次 0.75 美元 / DeepSeek's Search API adds image search: text-to-image, image-to-image, and region search, at the same $0.75 per 1,000 requests as text search](#item_01)
2. [一套不出镜竖屏短视频流程：4 到 5 张照片加 20 到 30 秒录音，再抓异常热题、测开头，发布前由人批准 / A faceless vertical-video workflow: 4–5 photos plus 20–30 seconds of audio, topic outliers, hook tests, and human approval before publishing](#item_02)
3. [广东鸿图在 12 月 21 日至 25 日一周上涨 49.72%，公司同时表示机器人零部件业务尚无量产订单和收入 / Guangdong Hongtu rose 49.72% in the Dec 21–25 week, while the company said it had no mass-production orders or revenue from robot parts](#item_03)
4. [RUABench 在模型思考时仍让仿真世界继续运行；单臂夹爪任务中，π0.5 反超 GPT-6.2 Astra 和 Claude Opus 5.5 / RUABench keeps the simulated world running while a model thinks; on single-arm gripper tasks, π0.5 moved ahead of GPT-6.2 Astra and Claude Opus 5.5](#item_04)
5. [Dify v1.21.1 可从 Claude Code 或 Codex 构建和测试应用，新增按智能体划分的 MCP 权限，并提醒暂停检查点兼容问题 / Dify v1.21.1 lets Claude Code or Codex build and test Dify apps, adds per-agent MCP scopes, and warns about pause-checkpoint compatibility](#item_05)

---

<a id="item_01"></a>

## 1. DeepSeek Search API 新增图片搜索：支持以文搜图、以图搜图和局部搜索，价格与文本搜索相同，每 1,000 次 0.75 美元

### DeepSeek's Search API adds image search: text-to-image, image-to-image, and region search, at the same $0.75 per 1,000 requests as text search

**来源 / Source:** 長沢 翼 (@nagasawatsubasa) · [原帖 / Original post](https://x.com/nagasawatsubasa/status/2136756699868340649) · **分类 / Category:** AI 接口 · 搜索 / AI APIs · Search

![illustration 1](assets/item_01.svg)

**摘要 / Summary**

- 中文：帖文称，DeepSeek 的 Search API 已支持图片搜索，分为以文搜图 text_to_image 和以图搜图 image_to_image，也可以指定图片中的局部区域。价格与文本搜索相同，每 1,000 次请求 0.75 美元；结果为空不收费；QPS 上限 100，与文本搜索共用。同一小时还有其他帖文描述同一更新，并把价格写成每 1,000 次成功请求 5 元。
- EN: The post says DeepSeek's Search API now supports image search in two modes, text_to_image and image_to_image, and can search a specified region inside an image. It says the price matches text search at $0.75 per 1,000 requests, empty results are not billed, and the QPS limit of 100 is shared with text search. Other posts in the same hour describe the same update and put the price at 5 CNY per 1,000 successful requests.

**为什么重要 / Why it matters**

- 中文：低成本的图片和局部搜索接口，对智能体，以及从截图查找商品、配件或来源页面的工具，都比较实用。
- EN: A low-cost image and region search API is useful for agents and for tools that look up products, parts, or source pages from a screenshot.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_01_zh.mp3) · [English MP3](audio/item_01_en.mp3)

---

<a id="item_02"></a>

## 2. 一套不出镜竖屏短视频流程：4 到 5 张照片加 20 到 30 秒录音，再抓异常热题、测开头，发布前由人批准

### A faceless vertical-video workflow: 4–5 photos plus 20–30 seconds of audio, topic outliers, hook tests, and human approval before publishing

**来源 / Source:** GokuiMax (@GokuiMax) · [原帖 / Original post](https://x.com/GokuiMax/status/2136768260850975050) · **分类 / Category:** AI 视频 · YouTube Shorts / AI Video · YouTube Shorts

![illustration 2](assets/item_02.svg)

**摘要 / Summary**

- 中文：帖文拆解 Tech With Tim 的演示，并注明那是 Higgsfield 的赞助视频。流程用本地开源 Hermes agent，由 GPT-6.3 Astra 指挥，出片用 Higgsfield 上的 Meta Muse Video 2.0，单次支持 4 到 30 秒带声音的竖屏。可复用的顺序是：先做出一条能看的成片并保存为技能；扫描最近 7 天里播放至少达到账号平时 3 倍的视频；正文不动只换开头；生成前先估算积分；发布前由人批准。帖文说画面和头发比较接近，但手机细节和声音仍能看出是 AI，演示里对 X 的扫描也没有成功。
- EN: The post walks through a Tech With Tim demo, which it notes was sponsored by Higgsfield. The setup uses a local open-source Hermes agent, GPT-6.3 Astra to direct it, and Meta Muse Video 2.0 on Higgsfield for 4–30 second vertical clips with sound. The reusable order is: finish one watchable clip and save it as a skill; scan the last 7 days for videos at least 3 times an account's usual views; keep the body and vary only the opening; estimate credit cost before generating; and have a person approve before publishing. The post says the picture and hair looked close, but phone details and the voice still read as AI, and that the X scan did not work in the demo.

**为什么重要 / Why it matters**

- 中文：这是一套可照着拆的不出镜 AI 短视频制作顺序，包含成本核对和人工发布把关，和制作 AI 新闻视频、Shorts 的兴趣直接相关。
- EN: This is a concrete production order for faceless AI Shorts, including cost checks and a human publish gate, which matches the interest in making AI news videos and Shorts.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_02_zh.mp3) · [English MP3](audio/item_02_en.mp3)

---

<a id="item_03"></a>

## 3. 广东鸿图在 12 月 21 日至 25 日一周上涨 49.72%，公司同时表示机器人零部件业务尚无量产订单和收入

### Guangdong Hongtu rose 49.72% in the Dec 21–25 week, while the company said it had no mass-production orders or revenue from robot parts

**来源 / Source:** Mr_Sun (@Mr_sun15) · [原帖 / Original post](https://x.com/Mr_sun15/status/2136760943480590692) · **分类 / Category:** 机器人股票 · A股 / Robotics Stocks · A-shares

![illustration 3](assets/item_03.svg)

**摘要 / Summary**

- 中文：帖文援引新浪财经和 Wind：广东鸿图是 12 月 21 日至 25 日这一周的 A 股涨幅第一，累计上涨 49.72%，后四个交易日连续涨停，周五一字涨停。人形机器人、量子科技和网络安全是主要题材。帖文援引财联社：公司在异动公告中表示，未取得机器人零部件相关业务的量产订单及收入；此前公开信息显示，其机器人关节模组项目预计 2027 年才投产。帖文也提到公司的一体化压铸主业在增长。
- EN: Citing Sina Finance and Wind, the post says Guangdong Hongtu was the best A-share performer in the week of Dec 21–25, up 49.72%, with limit-up closes on the last four sessions and a one-line limit-up on Friday. It says humanoid robots, quantum technology, and cybersecurity were the main themes. Citing CLS, it says the company's abnormal-trading notice stated that it had not obtained mass-production orders or revenue from robot-parts business, and that earlier public information put production of its robot joint-module project in 2027. The post also says the company's die-casting business is growing.

**为什么重要 / Why it matters**

- 中文：机器人题材大涨，同时公司自己说明机器人零部件尚无订单和收入，是跟踪中国机器人板块（包括 562500）的事实背景。不构成投资建议。
- EN: A sharp robot-theme rally paired with the company's own statement of no robot-parts orders or revenue is factual context for following China's robot sector, including 562500. Not investment advice.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_03_zh.mp3) · [English MP3](audio/item_03_en.mp3)

---

<a id="item_04"></a>

## 4. RUABench 在模型思考时仍让仿真世界继续运行；单臂夹爪任务中，π0.5 反超 GPT-6.2 Astra 和 Claude Opus 5.5

### RUABench keeps the simulated world running while a model thinks; on single-arm gripper tasks, π0.5 moved ahead of GPT-6.2 Astra and Claude Opus 5.5

**来源 / Source:** loveCD (@loveCDaily) · [原帖 / Original post](https://x.com/loveCDaily/status/2136757913528021294) · **分类 / Category:** 具身智能 · 基准 / Embodied AI · Benchmarks

![illustration 4](assets/item_04.svg)

**摘要 / Summary**

- 中文：帖文称，清华大学等多家机构推出 RUABench，包含 73 种动态任务配置和 4 种机器人形态，比较 VLA（π0.5、GR00T N1.7）、WAM（FastWAM），以及使用 GPT-6.2 Astra、Claude Opus 5.5、DeepSeek 等的 RUA。许多仿真会在模型思考时暂停世界，这个基准让环境继续运行。单臂夹爪任务从暂停模式到实时模式的成功率：Claude Opus 5.5 从 16.67% 到 4.76%，GPT-6.2 Astra 从 13.81% 到 2.22%，π0.5 从 5.71% 到 5.87%，FastWAM 从 2.22% 到 2.38%。帖文说明这只是特定动态仿真结果，还不能给三条路线下结论。
- EN: The post says Tsinghua and other institutions released RUABench, with 73 dynamic task settings and 4 robot morphologies, comparing VLA models (π0.5, GR00T N1.7), the WAM model FastWAM, and RUA setups using GPT-6.2 Astra, Claude Opus 5.5, and DeepSeek. Unlike many simulations that pause the world while a model reasons, this benchmark keeps the environment running. On single-arm gripper tasks, success from paused mode to realtime mode changed from 16.67% to 4.76% for Claude Opus 5.5, 13.81% to 2.22% for GPT-6.2 Astra, 5.71% to 5.87% for π0.5, and 2.22% to 2.38% for FastWAM. The post says these are specific dynamic simulation results and do not settle the three approaches.

**为什么重要 / Why it matters**

- 中文：模型思考时场景仍继续运动，是更接近真实的具身智能测试；排名变化也说明延迟对机器人控制很重要。
- EN: Letting the scene keep moving while a robot model thinks is a more realistic embodied-AI test, and the ranking change shows why latency matters for robot control.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_04_zh.mp3) · [English MP3](audio/item_04_en.mp3)

---

<a id="item_05"></a>

## 5. Dify v1.21.1 可从 Claude Code 或 Codex 构建和测试应用，新增按智能体划分的 MCP 权限，并提醒暂停检查点兼容问题

### Dify v1.21.1 lets Claude Code or Codex build and test Dify apps, adds per-agent MCP scopes, and warns about pause-checkpoint compatibility

**来源 / Source:** Long Penguin (@longpenguin6) · [原帖 / Original post](https://x.com/longpenguin6/status/2136766466615812323) · **分类 / Category:** AI 智能体 · 开发工具 / AI Agents · Developer Tools

![illustration 5](assets/item_05.svg)

**摘要 / Summary**

- 中文：帖文概括 Dify 官方 v1.21.1 发布：可以从 Claude Code 或 Codex 构建和测试 Dify 应用；每个接入的 MCP 智能体可限制在允许的访问范围；Point and Talk 支持在工作流画布上用语音或文字修改；Studio 启动更快，并修复长时间运行的 Celery worker 的 Redis 内存泄漏。帖文转述发布说明的警告：应先升级 workflow resume workers，回滚时最后处理它们，因为 Graphon 0.10.0 会写入 1.21.0 worker 无法读取的 v4 暂停检查点。自定义 Web 部署也从 Next.js/vinext 换成了 Vite、React Router v8 和 Hono。
- EN: The post summarizes the official Dify v1.21.1 release: apps can be built and tested from Claude Code or Codex; each connected MCP agent can be limited to allowed access scopes; Point and Talk lets users speak or type edits on the workflow canvas; and Studio startup is faster, with a Redis memory-leak fix for long-running Celery workers. It relays a release-note warning: upgrade workflow resume workers first and roll them back last, because Graphon 0.10.0 writes v4 pause checkpoints that 1.21.0 workers cannot read. Custom web deployments also moved from Next.js/vinext to Vite, React Router v8, and Hono.

**为什么重要 / Why it matters**

- 中文：从编程智能体搭建工作流，并收紧 MCP 权限，和 AI 智能体工具相关。升级生产环境的 Dify 之前，需要注意检查点兼容警告。
- EN: Building agent workflows from coding agents, with tighter MCP permissions, is relevant to AI-agent tooling. The checkpoint warning matters before upgrading a production Dify setup.

**🎧 朗读 / Listen:** [中文 MP3](audio/item_05_zh.mp3) · [English MP3](audio/item_05_en.mp3)
