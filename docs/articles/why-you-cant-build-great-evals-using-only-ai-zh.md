> 原文：[Why you can’t build great evals using only AI](https://blog.morganlinton.com/essays/why-you-cant-build-great-evals-using-only-ai/)
> 作者：[Morgan Linton](https://blog.morganlinton.com/about/) · 发布时间：2026 年 12 月 23 日

# 为什么只靠 AI 做不出好的评测

*模型能写出一千道测试题。构建 VulcanBench 让我明白，挑出真正要紧的那些，为什么非得由人来做。*

这周我看到一条很棒的推文，让我更深入地想了想评测（evals），以及在很多方面，它们所代表的那样一种东西：很可能还要在很长时间里继续需要人参与。先放推文，再谈几点感想。

![Ryan D’Onofrio 推文截图：You cannot automate all of evals because the act of evals is the act of human alignment.](../assets/images/articles/why-you-cant-build-great-evals-using-only-ai/01-tweet.webp)

> 你无法把评测全部自动化，因为做评测这件事本身就是人类对齐。
>
> — [Ryan D’Onofrio (@rsdgpt)](https://blog.morganlinton.com/essays/ryan-donofrio-evals-human-alignment-tweet.webp)

*推文截图（原图英文未改动）：图中为 Ryan D’Onofrio (@rsdgpt) 的推文，正文即上方引用的英文原句；中文引文与中文图注为译者补充的对照说明，不属于原文内容，遇有出入以原图为准。*

先给 Ryan 鼓个掌，这一句话极有力量。下面谈几点感想。

做评测这件事在很多方面让我着迷的是：作为一个人，它让我比单纯使用模型所能到达的更靠近前沿。我想这很大程度上归结于一点：评测并不是一个技术性的度量问题，它真正要做的，是设法把人希望／期待模型做什么说清楚。

说到这里其实就可以打住了。即便有了 RSI（递归自我改进），而且假设是近乎完美的 RSI，模型仍然无法以 100% 的把握知道：自己给出的回答是否绝对就是一个人——更确切地说，是提出问题的那个人——在所有其他可能的回答中最偏爱的那一个。

眼下，要判定这一点，唯一的办法是动用我们所能获得的最强大的智能：人脑。

做评测时，你要同时看好些不同的东西；就我而言，我常想的是下面这类问题：

- [成功／失败长什么样？](https://blog.morganlinton.com/essays/a-very-early-look-at-the-design-principles-for-my-computer-use-eval-suite/#principle-3-grade-the-outcome-read-straight-from-disk)
- 你怎么定义质量？是效率、安全性、准确性、风格？还是这些加上另外十样东西的某种加权组合？
- 还有歧义，作为人我们经常要应对它，模型却尤其不擅长

而大概最难的一条是：所谓“与人类意图对齐”，到底意味着什么？

我亲身看到这一点的场景之一，是在构建我给 VulcanBench 做的[早期评测](https://blog.morganlinton.com/essays/benchmarks-for-the-work-engineers-actually-do/)时，发现连最好的模型写任务说明都写得很糟。Ivan Bercovich 在他的文章“[What Makes a Good Terminal Bench Task](https://github.com/harbor-framework/terminal-bench/discussions/224)”里也谈到过这个问题

> **AI 生成的任务说明（AI-Generated Instructions）**
>
> 最普遍、也最一目了然的问题。有人让 LLM（大语言模型）替自己写任务说明，然后把生成出来的东西原样提交。一眼就能认出来：语气不对、啰嗦、结构过度，读起来就像是为了把智能体成功的概率最大化而写出来的。
>
> 好的说明是手写的，或者是在 LLM 给出的东西上大幅改出来的。它们不该是一段靠强调与重复强行施压、逼注意力头听你话的提示词。直接、切中要点。具体且充分，但不冗余、不抢注意力。

凡是做过评测、又真去看过当今最强模型写出的任务描述的人，都懂：你要么得彻底重写，要么得大改特改。

在很多方面，这还只是冰山一角。模型能写出一千道题，还能给每一份答案打分。但我仍然认为，只有人才能真正告诉你：这些题里哪些才算数，以及对于你的用例来说，“够好”意味着什么。所以到头来，这并不是一个等我们“活在奇点里”就会弥合的能力差距，而是必须由人说出自己到底想要什么的那一部分。

我还可以接着往下说，说实话，大概还能拐个有意思的弯，去讲讲 LLM、RSI 背后的数学，以及局限在哪些地方会变得更明显，不过这个留到以后再说。话虽如此，考虑到我们甚至还没弄懂人脑、也无法解释我们是怎么用数学方式思考的，我确实觉得可以公平地说一句：我们自己仍然能做出一些相当特别的事。

人们谈 AI 取代人类时，说的往往是那些容易被数学化定义的任务。拿开车来说。我很清楚为什么 AI 能比我做得更好，尤其是它能调用摄像头和传感器，以我的大脑永远处理不过来的速度把数据送进来。

但评测不一样。嗯，这也许是人类最后几片前沿之一。对我来说，它是一种比大多数人所能企及的更贴近前沿模型的方式，而这件事，同时让人上瘾、让人害怕，又美得不可思议。 ∎

---

## 原文信息

- 原文标题：*Why you can’t build great evals using only AI*
- 作者：Morgan Linton · 发布：2026-12-23
- 站点信息：Morgan's Blog 第 9 篇（No. 9），分类 AI evaluations，709 words；原文标签：evals、benchmarks、human-alignment
- 原文篇幅：13 段正文 + 1 个推文 `figure`（`blockquote` + 署名 `figcaption`）+ 1 个 3 项列表 + 1 个 3 段引用块（首段为加粗小标题）+ 4 个正文链接；无 H2 小节、无代码块、无表格、无脚注
- 原文配图：推文截图本地化至 `docs/assets/images/articles/why-you-cant-build-great-evals-using-only-ai/01-tweet.webp`（WebP，23KB）；`og:image` 属站点装饰，未本地化
- 原文摘要（`og:description` 中译）：模型能写出一千道测试题。构建 VulcanBench 让作者明白，挑出真正要紧的那些，为什么非得由人来做

## 版权与许可

- **原文**：Morgan Linton，《Why you can’t build great evals using only AI》，2026-12-23 — [原文链接](https://blog.morganlinton.com/essays/why-you-cant-build-great-evals-using-only-ai/)
- **原文许可**：原文页面正文、站脚导航、Colophon 页与 `<head>` 元数据均未标注任何开放许可协议（无 CC 或其他版权声明），默认视为作者保留所有权利；本站按译文站惯例收录全文翻译，署名原作者并链接原文
- **本译文**：非官方中文翻译，仅作学习与交流用途；如权利人提出异议将即时下架
- **配图**：推文截图来自 `https://blog.morganlinton.com/essays/ryan-donofrio-evals-human-alignment-tweet.webp`，版权归原作者及原推文作者所有，此处为配合译文说明而本地化引用，未改动图内英文文字，亦未声明图片有任何开放许可。中文引文、中文图注与图片嵌入为译者新增，不属于原文内容，遇有出入以原图为准

## 译者注

1. **抓取与结构化**：原文为 Astro 静态页面，正文位于 `<main id="main">` 内 `article.entry > div.prose`，服务端已完整渲染。按出现顺序结构化为 13 个正文 `<p>`、1 个 `figure.quote`（内含 1 个 `<p>` 的 `blockquote` 与署名 `figcaption`）、1 个 3 项 `<ul>`、1 个 3 段 `<blockquote>`（首段 `<strong>` 小标题）；采用 Inline 逐块翻译，逐块对应、无删节。原文引用块里的 `**AI-Generated Instructions**` 是段内加粗而非标题层级，译文保留为段首 `**…**`，未擅自提升为 `##`；原文没有 H2 小节。末段的 `∎` 是原文结尾装饰符（HTML 中带 `aria-hidden`），按原样保留。
2. **图片本地化边界**：原文的推文以 `figure.quote` 呈现，`blockquote` 的 `cite` 与 `figcaption` 的链接均指向同一张 WebP 截图。按本站惯例把该截图下载至 `docs/assets/images/articles/why-you-cant-build-great-evals-using-only-ai/01-tweet.webp`，嵌入正文并保留图内英文文字不变，另补中文引文与中文图注，均已显式标注为译者补充。页面 `og:image`、`favicon` 与站脚导航属站点装饰，未本地化、未译入正文。
3. **术语**：评测（evals）、人类对齐（human alignment）、递归自我改进（RSI）、前沿／前沿模型（frontier / frontier models）、用例（use case）、能力差距（capability gap）、任务说明（task instructions）、任务描述（task descriptions）、质量（quality）、歧义（ambiguity）、注意力头（attention heads）、提示词（prompt）、加权组合（weighted combination）、够好（good enough）。产品名与缩写按 §6.6 保留原文：VulcanBench、Terminal Bench、LLM、RSI、AI、WebP、`og:image`。`AI-Generated Instructions` 与 `What Makes a Good Terminal Bench Task` 是被引用的原文小标题与文章标题，采用中文／英文对照或保留英文标题，不另行意译。
4. **口语、缩写与断句**：作者原文有大量口语逗号与断句（`First, go Ryan`、`Well, this might be`、`and that, is addicting`）、缩写 `esp.`（especially）、以及 `want/expect`、`success/failure` 一类斜杠并列，译文按中文习惯补足最小衔接，未擅自补写事实、未把口语改写成书面论断。`sucked at writing task instructions`、`edit them like crazy`、`the tip of the iceberg` 按作者第一人称口吻译出。引用块中的 `Direct and to the point. Specific and sufficient, but not redundant and attention grabbing.` 保留原文的短句节奏。
5. **数据保真**：一千道测试题、一千道题、100% 的把握、另外十样东西、709 words、第 9 篇（No. 9）、2026-12-23 日期、近乎完美的 RSI、以及开车例子中的摄像头与传感器等数量、时间与量级表述全部按原文保留；3 项列表的顺序与问句形式、引用块 3 段的结构、末段三个并列感受（上瘾／害怕／美得不可思议）亦逐句译出。
6. **链接与许可核对**：4 个正文链接按 §6.4 保留原始目标地址，其中 3 个原站内链在原文中为相对路径，译文补全为绝对 URL 以便点击；锚文本可翻成中文者已翻（`成功／失败长什么样？`、`早期评测`），引用文章标题保留英文。`#principle-3-grade-the-outcome-read-straight-from-disk` 锚点原样保留。原文页面正文、站脚、Colophon 与 `<head>` 元数据逐处检查后未见开放许可声明，故按“原文未声明开放许可”如实记录，未套用其他文章的授权或同许可表述。
