# 更新记录

### 2026-12-26
- 新增译文：为什么只靠 AI 做不出好的评测（Why you can't build great evals using only AI，Morgan Linton，2026-12-23）
- 收录 Morgan's Blog 第 9 篇短文全文翻译，置于 `docs/articles/why-you-cant-build-great-evals-using-only-ai-zh.md`；原文为 Astro 静态页，`<main id="main">` 内 `div.prose` 服务端完整渲染，结构化为 13 段正文 + 1 个推文 `figure`（`blockquote` + 署名 `figcaption`）+ 1 个 3 项列表 + 1 个 3 段引用块（首段加粗小标题）+ 4 个正文链接，Inline 逐块翻译，无删节
- 引用块的 `**AI-Generated Instructions**` 按原文保留为段首加粗，未擅自提升为 `##`；原文无 H2 小节，末段 `∎` 结尾装饰符按原样保留
- 导航：智能体工程 > 独立译文（新增一篇，紧接《Harness、记忆、循环与图》）；`docs/index.md` 首页智能体工程区块同步补入口
- 配图本地化：原文 `figure.quote` 的 `cite` 与 `figcaption` 指向的推文 WebP 截图下载至 `docs/assets/images/articles/why-you-cant-build-great-evals-using-only-ai/01-tweet.webp`（23KB），嵌入正文，图内英文未改动，另补中文引文与中文图注并标注为译者补充；`og:image`、`favicon` 与站脚导航属站点装饰，未本地化
- 完整保真：保留一千道测试题、100% 的把握、另外十样东西、709 words、No. 9、近乎完美的 RSI、3 项列表与 3 段引用块结构、末段三个并列感受；4 个正文链接按 §6.4 保留原目标（3 个原站内链由相对路径补全为绝对 URL，`#principle-3-grade-the-outcome-read-straight-from-disk` 锚点原样保留），2 处可译锚文本译为中文，引用文章标题保留英文
- 译者注 6 条：抓取与逐块结构化方式、图片本地化边界、术语首现对照、口语缩写与断句、数据清单、链接与许可核对
- 版权：原文页面正文、站脚、Colophon 页与 `<head>` 元数据均未标注开放许可，按作者保留所有权利如实记录；署名原作者并链接原文，非官方中文翻译、仅作学习交流
- 引号规范化：按术语表 §6.8，中文语境统一使用中文弯引号，直角引号清零；行内代码、HTML 标签名与英文标题不作改动
- 校验：逐块结构顺序比对通过；4 链接 URL 与原文逐字匹配、推文截图相对路径与落盘文件对齐；`mkdocs build --strict` 与本地链接检查通过

### 2026-12-19
- 新增译文：代码生成的边界（Limits of code generation，Jaana Dogan，2026-12-17）
- 收录 rakyll.org 个人博客短文全文翻译，置于 `docs/articles/limits-of-code-generation-zh.md`；正文结构化为 1 个 H1 + 17 段 `<p>`（7 段导语 + 6 个以 `<strong>` 小标题开头的段落 + "Recap" 小节下 4 段）+ 1 个 H2，Inline 逐块翻译，无删节
- 6 个加粗小标题（写代码、串联线索、什么值得构建、约束，以及哪里会断、删东西、说不）按原文保留为段首 `**…**`，未擅自提升为 `##`；唯一 H2 "Recap" 映射为 `## 小结`
- 导航：智能体工程 > 独立译文（新增一篇，紧接《你的野心是智能体的瓶颈》）；`docs/index.md` 首页智能体工程区块同步补入口
- 配图本地化：`<article>` 内唯一封面 SVG 下载至 `docs/assets/images/articles/limits-of-code-generation/00-cover.svg`（90KB），保留图内 `<title>` "Limits of code generation" 与 `<desc>` 英文文字，另补中文图注；favicon 与 `og:image` 属页面装饰，未本地化
- 完整保真：保留 90 年代中期拨号上网、过去十二个月、4-8 小时会议、10s of 想法、`O(billion) 美元级` 机会、每季度重写项目、2027 年、无限量 token 等数量与时间表述；原文 `collobrate`（collaborate）、`oppurtunities`（opportunities）两处笔误按语义译出并在译者注说明
- 译者注 6 条：抓取与逐块结构化方式（17 P + 1 H2）、图片本地化边界、原文笔误与口语、术语首现对照、数据清单、链接处理（原文正文无外链，站点导航按惯例不译入）
- 版权：原文页面正文、站脚导航与 `<head>` 元数据均未标注开放许可，按作者保留所有权利如实记录；署名原作者并链接原文，非官方中文翻译、仅作学习交流
- 引号规范化：按术语表 §6.8，正文 2 处中文语境引号改用中文弯引号；引用英文原文标题（"Limits of code generation" / "Recap"）与 HTML 标签属性保留 ASCII 直双引号，直角引号清零
- 全站引号规范化（按术语表 §6.8）：33 篇文档共 697 对中文语境 ASCII 直引号统一为中文弯引号 “ ”；CHANGELOG 历史条目 2 处直角引号改为弯引号；`mkdocs.yml` nav 的 2 处中文语境引号同步调整
- 规范化保留边界：1499 对纯英文/数字引号（含 218 对纯数字/符号，如 "60%"）、410 处 HTML 属性 `title="英文原版第 ii 页"`、18 处 admonition 标题、代码块与行内代码、YAML 键名与 CSS 媒体查询，以及术语表 §6.8 条文中说明禁止用法的直角引号示例，均保留 ASCII 直双引号不动
- 校验：逐块结构顺序比对通过；封面图相对路径与落盘文件对齐；全站 diff 复核仅引号字符变化、代码块与行内代码逐字不变、中文语境 ASCII 引号残留 0；`mkdocs build --strict` 通过
- 新增译文：2027 年 AI 的 10 倍加速（AI 10X acceleration in 2027，Elad Gil，2026-12-17）
- 收录 X Article 全文翻译，置于 `docs/articles/ai-10x-acceleration-in-2027-zh.md`；用户给出的推文 URL 为引导推文，其正文经公开镜像 API 的 `article.content.blocks` + `entityMap` 取得，结构化为 111 个块（63 P + 24 H2 + 12 FIG + 10 UL + 2 OL），Inline 逐块翻译，无删节
- 导航：智能体工程 > 独立译文（新增一篇，紧接《代码生成的边界》）；`docs/index.md` 首页智能体工程区块同步补入口
- 配图本地化：下载正文全部 12 张 pbs.twimg.com 配图至 `docs/assets/images/articles/ai-10x-acceleration/`，编号 01–12 与 atomic 块出现顺序对应；原图英文文字未改动，另补中文描述性图注；X Article 封面图（`cover_media`）属页面装饰，未本地化
- 完整保真：保留全部 32 个 LINK 实体 URL（去重 30；`?a=`/`?s=20` 分享参数、`#:~:text=` 文本片段、`&t=720s` 时间戳、`?utm_source=` 均原样保留）与全部量化数据（10X、2 or 3 years、6 months、3-5 years、99%/1%/0.0001%、10,000 agents、30+ years、2.2× above trend、500x/330x/2.7x、11x/17x/9x/10x/8x、$1B ARR、36.7%/45.6%、732 tests、2 to 3 quarters、9,800 Nov 2026、~5 months 等）
- 译者注 6 条：抓取与 111 块结构化方式、图片本地化边界、原文笔误与口语、术语首现对照、数据清单、链接处理
- 版权：X Article 页面与作者推文均未声明开放许可，按作者保留所有权利如实记录；署名原作者并链接原文，非官方中文翻译、仅作学习交流
- 校验：111 块结构顺序与类型逐块比对通过；32 链接 URL 与 entityMap 精确匹配、12 个图片相对路径与落盘文件对齐；§6.8 引号规范检查中文语境 ASCII 直引号 0；`mkdocs build --strict` 通过
- 新增译文：Harness、记忆、循环与图：可靠 AI 智能体的架构（Harness, Memory, Loops & Graphs: The Architecture of Reliable AI Agents，bubbdex，2026-12-06）
- 收录 X Article 全文翻译，置于 `docs/articles/harness-memory-loops-graphs-zh.md`；用户给出的推文 URL 为引导推文，正文经公开镜像 API 的 `article.content.blocks` + `entityMap` 取得，结构化为 179 个块（127 P + 11 H2 + 23 atomic + 15 UL + 3 OL），采用 Subagent-Driven 按 11 个小节分 4 组翻译、逐组复核后拼装，无删节
- 23 个 atomic 块：14 个 MARKDOWN（11 个代码块按《Harness 工程手册》惯例原样注入、3 个表格译中文并保留英文标签对照）、6 个 MEDIA（3 图 + 3 视频）、3 个 TWEET（抓全文译作引用块并保留原推文链接）
- 导航：智能体工程 > 独立译文（新增一篇，紧接《2027 年 AI 的 10 倍加速》）；`docs/index.md` 首页智能体工程区块同步补入口
- 媒体本地化：3 张图至 `docs/assets/images/articles/harness-memory-loops-graphs/`、3 个 480x270 mp4（44s/78s/44s）至 `docs/assets/videos/articles/harness-memory-loops-graphs/`，按 atomic 出现顺序编号；视频以 HTML5 `<video>` 嵌入，路径沿用 `../../assets/videos/…` 惯例；封面图属页面装饰未本地化
- 完整保真：11 个代码块逐字、3 个表格逐格、8 个组件、11 条架构课、3 种停止条件、7 行最小完整系统清单、1 个月 11,000 个 PR 与不到 20%、视频时间戳 02:35–1:01:19 等全部保留；原文无 LINK 实体，3 个 TWEET 原推文 URL 按 §6.4 保留
- 译者注 6 条：抓取与 179 块结构化、代码块/表格/嵌入内容处理、术语、数据保真、媒体本地化边界、链接处理
- 版权：X Article 页面与作者推文均未声明开放许可，按作者保留所有权利如实记录；署名原作者并链接原文，非官方中文翻译、仅作学习交流
- 校验：156 文本块与 14 个 MARKDOWN 逐块比对通过；3 图/3 视频路径与构建产物对齐、3 个 TWEET 引用块齐全；§6.8 引号规范中文语境 ASCII 直引号 0；`mkdocs build --strict` 通过
- 部署工作流：在 `Build site` 与 `Upload artifact` 之间新增 `Check local links` 步骤，内联 Python 标准库脚本校验 `site/**/*.html` 的全部本地 `src`/`href` 引用（按页面 URL 基准解析相对路径，忽略外链、mailto、锚点与实体编码），失效即 `exit 1` 阻断上传与部署；基线 104 页 / 10866 引用 / 0 失效。不纳入源侧 md 的 16 个计划文档示例路径与线上 4 个 `.gitignore` 幽灵条目，均为预期差异

### 2026-12-13
- 新增译文：你的野心是智能体的瓶颈（Your Ambition is your Agent's Bottleneck.，Addy Osmani，2026-12-02，16 min read）
- 收录 X 长文全文翻译（导语 + 13 个小节、65 段正文、12 条列表项、18 张配图、3 个正文外链），置于 `docs/articles/your-ambition-is-your-agents-bottleneck-zh.md`；正文结构化为 108 个块（13 H3 + 65 P + 12 LI + 18 FIG），Inline 逐块翻译，无删节
- 导航：智能体工程 > 独立译文（新增一篇，紧接《大象、金鱼与软件工程的黄金新时代（EGM）》）；`docs/index.md` 首页智能体工程区块同步补入口
- 配图本地化：下载正文全部 18 张 pbs.twimg.com 大图至 `docs/assets/images/articles/ambition-bottleneck/`，编号 01–18 与原文 FIG 顺序一一对应；原图英文文字未改动，保留作对照
- 图内文字补译：6 张表格图（04/06/07/10/13/15）按原图转写为中文 Markdown 表格；17 号 Prompt 图按术语表 §6.3 逐字转写 3 段英文 Prompt 并补中文解释；其余 11 张补中文描述性图注与英文标签中译。中文补充均标注“译者补充的中文对照，以原图英文为准”
- 完整保真：保留全部链接（Felix Rieseberg 文章 1 次、Booking.com 2 次，原 URL 不变）与全部量化数据（10-100x、2x/5x/10x/100x、1000x、3x、1900/1920s/1990、30 天/90 天、除以 30、40 小时、十三个月、50 项 backlog 与 45/5、20 次实验、10→5→2-3→1 漏斗、5 用户测试、1000 多个测试、15%/30 天、1985 Intel、1x/10x、回滚率、AI 1% / AI-assisted 0% / Human 99% 等）
- 译者注 6 条：抓取与 108 块结构化方式、图片本地化边界、原文笔误与口语、术语首现对照、数据清单、链接处理
- 版权：X 文章页未声明开放许可（无 CC 标注），按作者保留所有权利如实记录；署名原作者并链接原文，非官方中文翻译、仅作学习交流
- 校验：108 块结构顺序逐块比对通过；18 个图片相对路径与落盘文件完全对齐；`mkdocs build --strict` 通过

### 2026-11-08
- 新增译文：大象、金鱼与软件工程的黄金新时代（Elephants, Goldfish and the New Golden Age of Software Engineering，Dave Rensin，2026-04-27，2026-10-21 更新）
- 收录 Medium 长文（标注 27 min read）全文翻译，置于 `docs/articles/elephants-goldfish-model-zh.md`；含 3 个部分、4 个阶段、Step 1–9、10 余段完整 Prompt、6 条译者注
- 导航：智能体工程 > 独立译文（新增一篇，紧接《Harness 工程手册》）
- 配图本地化：原文正文唯一配图（大象 / 金鱼封面插画）下载至 `docs/assets/images/articles/elephants-goldfish/00-cover.jpeg`；作者头像属页面装饰，未本地化
- 完整保真：全部示例 Prompt 译为中文且保留 `<INSERT …>` 占位符、`— — — — — —` 分隔符、`README.md` / `auth.py` / `AUTH.md` / `sizeof(docs) << sizeof(code)` 等标识符；保留全部链接（egm.dev、Coursera 人员管理课程、Jevons 维基百科）与数字（10x、15–20 分钟 ×2、2–3 页 ×2、20–30 分钟、2–3 天、100,000 名 Googler、30 秒、30%、70%–80%、50%、5–10 分钟、约一周、3–5 人、30–45 分钟、2 小时、10K、连续 10 行无注释、100% 覆盖率）
- 抓取说明：原站返回 Cloudflare 403，经阅读器代理取得正文；代理输出中夹带的 Medium 订阅组件文字已剔除，紧随其后的正文段落完整保留
- 译者注 6 条：抓取方式、Prompt 处理与规范 URL（不插入 `?sk=`）、原文笔误与排版、术语（EGM / 设计就是新的代码 / shift left / slop / Jevons 悖论等）、数据清单、外部链接
- 版权：Medium 页面未声明开放许可，按保留所有权利如实记录
- 首页补齐：`docs/index.md` 的“专题阅读”为手工维护列表，此前只更新导航与 CHANGELOG、未同步首页，累计缺 13 篇文章链接；本次按 `mkdocs.yml` nav 分组顺序全部补齐
- 首页区块调整：智能体工程 +4（软件工厂为何失败、构建 AI 智能体实用指南、Jev 决策模型、大象金鱼）、深度学习 +5（苦涩的教训、引导式解码、两篇 einsum、SynthID），另新增 4 个板块——训练系统与集群、编程语言与 AI、智能时代（Intelligence Age）、数学与 AI（各 1 篇）
- 校验：首页正文文章链接数由 22 → 35，与 nav 中 `articles/` 条目数一致；`mkdocs build --strict` 通过
- 首页新增《向量（中译本）》入口：📘 区块置于“数学考证”之后，含整书简介、落地页按钮（`books/vector-zh/index.md`）与 A4 330 页 PDF 下载链接；此前该书仅在导航有专门板块、首页无入口

### 2026-11-07
- 新增译文：用 SynthID 标记 AI 生成图像（Tagging AI-generated images with SynthID，Radosław Kołacki，2026-01-21）
- 收录 kolacki.eu 英文版长文全文翻译（导语 + 7 章 + 9 条脚注 + 译者注），置于 `docs/articles/tagging-ai-generated-images-with-synthid-zh.md`
- 导航：深度学习（新增一篇，紧随《Diffusion Transformer（DiT）模型：初学者指南》）
- 配图本地化：下载原文全部 6 张图（封面、原始照片、4×4 区域截图、微改动示意、Comfy 工作流、黑色方块色阶校正）至 `docs/assets/images/articles/synthid/`，并保留两张原文图注
- 完整保真：两段 4×4 HEX 矩阵原样保留（原始 / 玩具演示加水印后）、`#C6B19C → #C7B09C` 通道分析（R +1 / G −1 / B 不变）、`#000000`、超过 100 亿张图像与视频帧、2023 年三级置信度、arXiv:2510.09263 / 2305.20030 / 2303.15435、DOI 10.48550/arXiv.2510.09263、C2PA v1.3 等
- 脚注：9 条全部保留；正文实际引用 1/2/3/4/9，5–8 仅在列表中出现；原文正文 [^4] 指向 SynthID Detector、脚注 [^4] 却是 C2PA 规范，编号按原样保留并在译者注说明
- 译者注 6 条：波兰语连接词残留（i / a）、"youngest bit"= 最低有效位、MathML `vol` 与 TeX `x_t` 不一致及原句缺主语、脚注编号错位、toy demo 性质、术语与数据清单
- 版权：原文页面与站脚仅标"©2026"，无开放许可声明，按保留所有权利如实记录

### 2026-10-31
- 新增译文：Harness 工程手册（The Harness Playbook，Can Bölük / Stencil，2026-09-02）
- 收录 Stencil 博客长文《The Harness Playbook》中文全文翻译（9 章 + 2 附录，约 2600 行），置于 `docs/articles/harness-playbook-zh.md`；导航：智能体工程 > 独立译文（新增一篇，紧接 Jev 决策模型）；首页智能体工程区块新增入口
- 配图本地化：下载原文全部 11 张图（meme、plan-goal-mutex、leaked-toolcall-wild、compaction-wait、compaction-async、component-model-lint、component-markup-render、theme-gradient-markup、tui-debug-tool、tui-flex、elastic-slots-p1）至 `docs/assets/images/articles/harness-playbook/`
- 视频本地化：附录 A 全部 9 个 bug 复现视频（mp4，合计约 1.8MB）下载至 `docs/assets/videos/articles/harness-playbook/`，以 HTML5 `<video>` 嵌入
- Mermaid：原文 11 张 SVG 图按原图文字标签重绘为 mermaid 代码块（基准测试条形图转写为 Markdown 数据表 + 保留图注）；mkdocs 启用 mermaid 渲染——`pymdownx.superfences` 加 `custom_fences`（fence_div_format）+ mermaid@11 CDN + `assets/javascripts/mermaid.js` 初始化脚本，仿 KaTeX 先例；原文 CPU profile treemap 为交互式 canvas，无法静态保存，以图注 + 原文链接代替
- 完整保真：保留全部链接（Dijkstra EWD498、Ousterhout 讲义、复杂性守恒定律、ConVar wiki、ANSI 注入 4 条 CVE/issue 链接、9 条 Pi 扩展源码行号锚点、pi-mono PR #1084、minutiae 前文、image-models、Snapcompact、TLA+ 主页、elastic-slots.pdf、X 帖）与全部数字（86.2/59.5/45.4/36.6/42.2/37.0s、25.1k/20.6k/15.1k/9.6–12.3k/5.6k tok、267s→90ms、13%、98.7s、78/60/17/2、880/977/1776 行、dd57045396 等）
- 代码：全部 42 个代码块（TypeScript/Python/bash/KDL/cfg/控制台命令/XML）从原站 HTML 原样提取注入，未做任何改写；附录 B 完整保留 ElasticSlots.tla（TLA+，约 1020 行，代码原样不译）；另 1 个 ASCII 栈示意（candidate yield 流程）按原图结构译为中文
- 校对修订（逐章对照原文复核）：修正误译“实时代价”→“实时值”、“努力路径”→“尽力而为”路径；修正脱字“以为自己在于什么”→“在干什么”；`i`（intent）参数与 `force_tool("write")` 补代码标记；术语统一（fold→折叠、视口分配空间、“Bounded work”作“有界的工作”）；补全 2 张 mermaid 图遗漏标签（VM 内 driver 需自行托管网关、Claude 工具地图的 system-reminder 异步通知）；终端一节“wrapping”统一为“折行”、committed finals 统一为“最终快照（final）”、resize 统一为“调整大小（resize）”；命令与标识符（`/force`、`--help`、`/add-echo-tool`、`--continue`、`getBranch()`、`tool_search`、`session_shutdown` 等）补代码标记；页首去掉多余括注以对齐项目头部格式；42 个代码块逐字比对通过；术语表再补 best-effort / fold / candidate yield 3 行
- 译者注 5 条：omp/omp²/Pi 背景、起源引擎与 .dem、异星工厂（Factorio）、TSA 安检隐喻、TLA+
- 术语表追加 The Harness Playbook / Source Engine / journal / convar / Director / 设计包络 / 控制面 / 工具面 / 弹性投机槽位 等 25 条术语
- 修复线上渲染：Mermaid 与 KaTeX 改为本地托管（`assets/javascripts/vendor/mermaid.min.js` 11.17.2、`assets/javascripts/vendor/katex*.js` 与 `assets/stylesheets/katex/` 0.16.11 含 woff2 字体），移除 jsdelivr 依赖，避免 CDN 不可达时图表/公式显示为源码；`mermaid.js` 改用 `document$` 订阅并显式 `run()`；修正附录 A 9 个视频相对路径（`../assets` → `../../assets`，此前被解析为 `/articles/assets/…` 而 404）

### 2026-10-09
- 新增译文：Jev 带来了一种新形态的 LLM——System One，也就是决策模型（Jev introduces a new shape of LLM—System One, aka Decision Models，Simon Willison，2026-09-21，9-22 更新）
- 收录 Simon Willison 博客文章全文翻译，置于 `docs/articles/jev-decision-models-zh.md`
- 导航：智能体工程 > 独立译文（新增一篇，紧接《构建 AI 智能体实用指南》）
- 完整保真：保留全部链接（TypeSafe AI/Jev、GPT-5 Nano、llm-prices、Bernoulli 分布、Jev 1.13 jaggedness、jevchat、jev-leftpad 含行号锚点、jev-2048、Kev、JevBench、llm-typesafe README）与全部数字（$0.042/M Token、GPT-5 Nano $0.05/M、100 条 BM25 候选、0.8B/4B/9B、Qwen 3.5）
- 代码块：`llm -m jev … -s …` Shell 示例原样保留
- 译者注 6 条：System One 命名（不作断言）、Noul = Bernoulli 缩写、jaggedness、left-pad 事件、death crystal 出处、术语首现英文对照
- 版权：原文页面正文、站脚与 `/about/` 均未标注开放许可，已按“保留所有权利”如实记录

### 2026-10-05
- 新增译文：引导式解码在 vLLM 与 SGLang 上的性能（Guided Decoding Performance on vLLM and SGLang，Eunik Park / SqueezeBits，2025-09-16）
- 收录 SqueezeBits Tech Blog 文章《Guided Decoding Performance on vLLM and SGLang》中文全文翻译，置于 `docs/articles/guided-decoding-performance-vllm-sglang-zh.md`
- 导航：深度学习（新增一篇，紧随《Transformer 推理算术》）
- 配图本地化：下载原文全部 8 张图（Figure 1–7 与 Table 1）至 `docs/assets/images/articles/guided-decoding-performance/`，源站返回 webp，统一转为 PNG
- 表 1（JSONSchemaBench 语法创建结果）原为图片，另按原图转写为 Markdown 表格附于文中；原图数据集名印作 `JsomSchemaStore`（疑为 `JsonSchemaStore` 缺字）按原样保留，并在译者注中说明
- 完整保真：保留全部量化数据（72% / 100%、90–94% / 96% / 98.2%、2.21%、0.12%、61.1%、20–25 个百分点、并发 1→512、10 秒超时、1,000 条请求、Qwen3-8B/32B TP2、H100 80GB HBM3、Xeon 8480+、480 GiB、vLLM `v0.10.0`、SGLang `0.5.0rc0`、xgrammar `0.1.21`、llguidance `0.7.30` 等）
- 译者注：记录原文“数据集”一节末尾的孤立字样 "Grammar Compilation Robustness"（疑为排版残留，未予保留）与 `"h"overing`/`withzero`/`lowerTPOT` 等原文粘连拼写（按语义修正）
- 术语首现附英文：引导式解码（guided decoding / structured output / constrained decoding）、语法后端（grammar backend）、token 掩码（token mask）、DFA、前缀树（trie）、预计算、预填充（prefill）、TPOT、输出退化（degeneration）

### 2026-09-27
- 新增全书中译：《向量：一个关于空间、时间与数学变换的惊奇故事》（*Vector: A Surprising Story of Space, Time, and Mathematical Transformation*，Robyn Arianrhod，UNSW Press / NewSouth Publishing，2024）
- 收录 23 篇译稿（译本说明、名家推荐、作者简介、献词、序言、第 1–13 章、结语、时间线、致谢、注释 353 条、索引 639 条），置于 `docs/books/vector-zh/`；汉字 26.3 万字
- 导航：新增“向量（中译本）”板块；配图 57 张置于 `docs/assets/images/vector/`
- 公式用 KaTeX 渲染（`$…$` / `$$…$$`），脚注、知识框、原版页码（页边灰字）均已本地化；图按“章.序号”编号且正文引用可跳转
- 另有 PDF 版（A4，330 页）可下载；落地页含原书版权与非商业声明

### 2026-09-05
- 补充《理解 NumPy 的 `einsum`》：翻译 MathWorld《Einstein Summation》的三条约定规则，并说明其与 NumPy `einsum` 维度标签的关系
- 新增译文：理解 NumPy 的 `einsum`（Understanding Numpy's einsum，Eli Bendersky，2025-03-22）
- 收录 Eli Bendersky 文章《Understanding Numpy's einsum》中文全文翻译，置于 `docs/articles/understanding-numpys-einsum-zh.md`
- 导航：深度学习（新增一篇）
- 保留完整 Python 代码、LaTeX 公式、脚注和原始链接；原文未包含图片

- 新增译文：NumPy `einsum` 基础指南（A basic introduction to NumPy's einsum，ajcr，2015-05-02）
- 收录 ajcr 文章《A basic introduction to NumPy's einsum》中文全文翻译，置于 `docs/articles/basic-guide-to-einsum-zh.md`
- 导航：深度学习（新增一篇）
- 配图本地化：下载原文两张矩阵乘法示意图至 `docs/assets/images/articles/basic-guide-to-einsum/`
- 代码、表格、原始链接和省略号语法示例均保留；译文覆盖原文全部章节

- 新增译文：构建 AI 智能体实用指南（A practical guide to building agents，OpenAI，2025）
- 收录 OpenAI 官方指南《A practical guide to building agents》中文译文，置于 `docs/articles/a-practical-guide-to-building-agents-zh.md`
- 原文 PDF：`https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf`（34 页，2025-04-11 版）；网页版：`https://openai.com/business/guides-and-resources/a-practical-guide-to-building-agents/`。译文以 PDF 为权威原文（网页版省略了 `Runner.run()` 等 SDK 方法名，PDF 完整给出）
- 导航：智能体工程 > 独立译文（新增一篇，紧接《软件工厂为何失败》之后）
- 配图本地化：从 PDF 矢量图裁切 4 张关键示意图至 `docs/assets/images/articles/a-practical-guide-to-building-agents/`（single-agent-systems、manager-pattern、decentralized-pattern、guardrails-layered-defense），与 `why-software-factories-fail` 风格一致——保留英文标签
- 代码：5 段 Agents SDK Python 代码块原样保留（weather_agent、search_agent + save_results、`Runner.run` 调用、管理器模式、去中心化模式）；1 段用于自动生成指令的示例 Prompt 原样保留并附中文释义
- 完整性复核（第二轮）：依据 PDF 补回“为人工介入留出空间”一节中网页版缺失的 3 段正文（人工介入作为安全屏障的价值、客服/编码两种交接方式、两类触发条件的引导句），网页版仅有 2 个要点
- 译者注 2 处：① 原文正文写 `Runner.run()`、示例代码却调用 `Agents.run(...)`，属原文自身不一致，均按原样保留；② `math_homework_tripwire` 示例与上方 `churn_detection_tripwire` 代码并非同一护栏，属原文行文安排
- 术语使用：智能体（agent）、工具（tool）、护栏（guardrail）、交接（handoff）、人在回路（human-in-the-loop）等统一中文；Agents SDK、Runner.run、WebSearchTool、function_tool、`@input_guardrail`、`GuardrailTripwireTriggered`、tripwire、as_tool 等保留英文；与既有项目术语表协调一致
- 原文外链：保留 Agents SDK 文档（https://openai.github.io/openai-agents-python/）与模型选择指南（https://platform.openai.com/docs/guides/model-selection）两条原始 URI；并在文末“延伸阅读”补充 GitHub 仓库与原文 PDF 下载地址

### 2026-07-29
- 新增译文：软件工厂为何失败（Why Software Factories Fail，HumanLayer / Dex，2026）
- 收录 HumanLayer 文章《Why Software Factories Fail》中文译文，置于 `docs/articles/why-software-factories-fail-zh.md`
- 导航：智能体工程 > 独立译文（新增一篇）；首页智能体工程区块新增入口
- 配图本地化：下载原文全部 29 张图至 `docs/assets/images/articles/why-software-factories-fail/`（含 loop-engineering、ryan-lop、faros-code-review/incidents-and-bugs、software-factory 系列、software-factory-lights-off 系列、better-dimensions、claude-code-revenue、swe-agent-tools、bench-task、bad-code 1/2、sota-backprop、sota-changes、frontier-code、lights-on-agentic-1、product-review 系列、dillon_tweet 等）
- 配置：mkdocs.yml 启用 `footnotes` 扩展，以渲染原文 [^1]…[^6] 脚注
- 视频（4 个 GitHub user-attachments 演示 + 多个 YouTube）保留原始外链；YouTube 缩略图保留外链
- 术语表追加 software factory / lights-off software factory / vertical slices / tracer bullets / front-loading alignment / shotgun surgery / brownfield / maintainability / RLVR 等术语
- 原文外链（约 60+ 条，含 OpenAI、StrongDM、Faros AI、FT、arXiv、Wikipedia、X 等）全部保留

### 2026-07-21
- 新增译文：苦涩的教训（Rich Sutton, 2019-03-13）
- 术语表追加 8 项 AI/强化学习术语
- 保留原文所有外链

### 2026-07-15
- 新增译文：TPU 与 GPU 集群内部：集合通信剖析（Aleksa Gordić, 2026-07-14）
- 导航新增“训练系统与集群”栏目
- 术语表追加 32 项集合通信/硬件术语
- 保留原文所有外链；配图落地本地化
- 译文纳入 MkDocs 站点严格构建

## 2026-07-09

**新增《面向自我提升的 Harness 工程（Harness Engineering for Self-Improvement）》译文**

- 收录 Lilian Weng 博文《Harness Engineering for Self-Improvement》（2026-07-04，约 6,400 词）中文译文，置于 `docs/articles/harness-engineering-zh.md`
- 导航：智能体工程 > 独立译文（第 5 篇）；首页智能体工程区块新增入口
- 配图本地化：下载原文全部 17 张图至 `docs/assets/images/articles/harness-engineering/`（openai-agent-loop、coding-harness-loop、ace、mce、meta-harness 系列、ai-scientist、autodata、adas、aflow 系列、STOP 系列、self-harness、alphaevolve 系列、SIA 等）
- 数学：ACE/MCE 双层优化、STOP 元效用与递归更新等 LaTeX 公式按原文重建并由 arithmatex 渲染
- 代码：BibTeX 引用块、工具名（`glob`/`spawn_agent`/`# EVOLVE-BLOCK-START` 等）、模型代号（`Claude 3.5 Sonnet`、`GLM-5` 等）原样保留
- 术语表追加 harness、RSI、上下文工程、ACE、MCE、元 harness、Self-Harness、STOP、奖励作弊、进化搜索、AlphaEvolve/AFlow/ADAS/DGM/SIA 等术语
- 原文外链（含 arXiv、Nature、LessWrong 等约 70 条）与 35 条参考文献全部保留

## 2026-07-08

**新增《从零实现浮点运算：困难模式（Floating point from scratch: Hard Mode）》译文**

- 收录 Julia Desmazes 博文《Floating point from scratch: Hard Mode》（2026-04-03，约 9,355 词）中文译文，置于 `docs/articles/floating-point-from-scratch-hard-mode-zh.md`
- 导航：新增顶层板块“浮点与芯片设计”；首页新增对应区块入口
- 配图本地化：下载原文全部 18 张图至 `docs/assets/images/articles/floating-dragon/`（含 sky130 原理图/版图 SVG、各 floorplan/芯片渲染、placement.gif、waffles.webp 等）
- 数学：保留原文 LaTeX 公式，交由本站 arithmatex 渲染（bfloat16 表示、ulp、误差公式等）
- 代码：C / C++ / Verilog / x86 汇编 / 纯文本代码块原样保留
- 术语：浮点领域术语在文末“术语对照”表中统一，未污染智能体工程术语表
- 原文外链（约 31 条）与 mailto 全部保留

## 2026-07-07

**新增《循环入门（Getting started with loops）》译文**

- 收录 Claude Code 团队（Delba de Oliveira & Michael Segner）博文《Getting started with loops》（2026-06-30）中文译文，置于 `docs/articles/getting-started-with-loops-zh.md`
- 导航：智能体工程 > 独立译文（第 4 篇）；首页智能体工程区块新增入口
- 术语表追加 turn-based / goal-based / time-based / proactive loop、stop condition、evaluator model、auto 模式、dynamic workflows、research preview 等循环类型术语
- 保留原文外链（Claude Code 文档 skills / agents / goal / routines / workflows / code-review）与全部命令（`/goal`、`/loop`、`/schedule` 等）

## 2026-07-06

**新增《智能体式代码审查（Agentic Code Review）》译文**

- 收录 Addy Osmani 博文《Agentic Code Review》（2026-06-15）中文译文，置于 `docs/articles/agentic-code-review-zh.md`
- 配图本地化至 `docs/assets/images/articles/agentic-code-review/code-review.jpg`
- 导航：智能体工程 > 综合概览；首页智能体工程区块新增入口
- 术语表追加 Agentic Code Review / blast radius / verification bottleneck / triage / heterogeneous reviewers 等
- 保留原文 21 个外链（经与实时原文逐条 diff，全部精确匹配；站点外壳链接正确排除）；无配图远程依赖

**调整导航结构（智能体工程板块）**

- 将“综合概览”重命名为“独立译文”，集中放置三篇非系列单篇译文（30 概念、循环工程、智能体式代码审查），与 Simon Willison《Agentic Engineering Patterns》系列各主题子项明确区分“系列 vs 单篇”

## 2026-07-05

**新增《循环工程（Loop Engineering）》译文**

- 收录 Addy Osmani 博文《Loop Engineering》（2026-06-07）中文译文，置于 `docs/articles/loop-engineering-zh.md`
- 导航：智能体工程 > 综合概览（与 30 概念并列）；首页智能体工程区块新增入口
- 术语表追加 Loop Engineering / Automations / cognitive surrender / comprehension debt / intent debt / orchestration tax / Maker-Checker 等 coined 术语
- 保留原文 18 个外链（X 引用、Addy 博客、Codex 文档）；原文无配图

**修订《30 个智能体工程核心概念》译文（v0.1 → v0.2）**

- 第二轮句级准确性复核：补全 15 处遗漏（量化数据、工具名、示例句），无事实性误译
  - §9 补回 GPT-5.5（98.1%/74.0%）、Claude Opus 4.7（59.2%→32.2%）及 arxiv 2602.11988 研究
  - §10 补回延迟加载 token 对比（607 / 5,500 / 300）及 Exa 工具栈
  - §12 补回 Exa 作为首选 AI 原生搜索引擎
  - §6 SkillsBench（11 领域 / 86 任务，27.7% vs 22.0%）、§7 Superpowers HARD-GATE、§17 Ralph loop、§20 Cloudflare Dynamic Workers、§25 Ruff/Bandit 等
- 链接：按术语表 §6.4 补回 25 个原始 URL（含 Ralph loop）；跳过 Medium 付费绕行 `?sk=` 链接（决策：不插入正文）
- 链接基准来源说明：Medium 抓取截断，权威原文基准采用作者 newsletter 重发版（newsletter.systemdesign.one）+ teamstation.dev 镜像交叉校验
- 结构调整：移除译文头部元信息块（原文标题/链接/作者/日期/版本/译者/审校）与“译文说明”节；两处原文缺口说明已内联于正文 [译者注]

## 2026-07-04

**新增“智能体工程 > 综合概览”**

- 收录《30 Core Agentic Engineering Concepts Every Developer Should Know》中文译文，置于 `docs/articles/30-core-agentic-engineering-concepts-zh.md`
- 导航新增“综合概览”子项，首页智能体工程区块新增入口
- 术语表追加 Observability / Tracing / Logging / Metrics / Replay / Hook / Permission / Orchestration / Prompt Caching / Context Rot 共 10 个术语
- 备注：第 26 节（可观测性）原文仅一段引导语；第 29 节（回放）依据 teamstation.dev 镜像补全（Medium 抓取缺失）

## 2026-05-25

**新增“数学考证”栏目**

- 收录《“齐次”一词在中文数学术语中的形成》一文，置于 `docs/articles/homogeneous-chinese-translation-etymology-zh.md`
- 导航与首页增加“数学考证”入口

## 2026-04-06

**个人站点化改造**

- 站点名称从“技术专题与研究笔记”更名为"Barry's Tech Notes"
- 首页重写为面向读者的欢迎页，不再是项目说明文档
- 导航结构精简为三大板块：智能体工程 / 深度学习 / 关于
- 移除导航中的内部维护文档（站点结构约定、公式约定、发布说明、研究报告），改为仅供仓库维护参考
- 添加亮色/暗色模式切换、配色方案、社交链接和页脚信息
- 各索引页从面向维护者的语气重写为面向读者的语气

**仓库清理**（同日早些时候完成）

- 删除根目录 15 个 `*_demo_zh.md` 旧副本（正式版在 `docs/series/`）
- 迁移 5 篇研究报告到 `docs/resources/research-reports/`
- 删除根目录重复的 BILINGUAL_LINK_MAP.md、术语表模板和 CHANGELOG.md
- 确保 Single Source of Truth：所有正式内容统一位于 `docs/` 下

## 2026-03-26

站点化骨架落地：MkDocs 配置、GitHub Actions 工作流、内容迁移到 `docs/` 目录。

完成 Pages 排障：确认必须在 GitHub 仓库 Settings → Pages 中将 Source 切换为 GitHub Actions。

## 2026-03-25

首个可发布中文示范译文包草案：统一 15 篇译文的页头信息与结构、按 6 大主题组织、新增双语链接映射表。
