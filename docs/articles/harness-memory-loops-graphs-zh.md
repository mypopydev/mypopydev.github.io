> 原文：[Harness, Memory, Loops & Graphs: The Architecture of Reliable AI Agents](https://x.com/i/article/2129562293901889536)
> 作者：[bubbdex](https://x.com/bubbubbdex) · 发布时间：2026 年 12 月 6 日

# Harness、记忆、循环与图：可靠 AI 智能体的架构

*如何设计能够保留上下文、协调工作、从故障中恢复，并产出可验证结果的智能体。*

智能体可能通过了测试，却仍然没完成真正的任务。它可能依据过期信息给出正确答案。它也可能在一次超时后通过重复某个已经成功过的动作来完成恢复。

这类失效很难只靠提示词修复，因为它们涉及的远不止模型的下一个决策。它们涉及运行环境、工作的状态、检查的质量，以及决定接下来发生什么的规则。

无论你使用 ChatGPT、Claude 还是 Grok Bot，把更长的任务委派出去，都会让那些外围机制成为工作流的一部分。

实际的问题是：如何把一个请求转化为一串动作，让你能够检查它的进展、从它的失效中恢复，并且接受它的结果。

这需要几个相互关联的组成部分：

| 组件（Component） | 职责（Responsibility） |
| --- | --- |
| **契约（Contract）** | 定义预期结果、约束与验收条件 |
| **Harness** | 提供工具、执行边界、上下文投递与观察 |
| **记忆与状态（Memory and state）** | 跨步骤、跨会话保留所需的知识与决策 |
| **循环（Loops）** | 用证据引导修正，并决定何时停止 |
| **图（Graphs）** | 组织依赖、交接、并行工作与状态转换 |
| **恢复（Recovery）** | 把已保存的进度与实际发生的情况对齐 |
| **验证（Verification）** | 判定结果是否满足契约 |
| **学习（Learning）** | 通过对系统做经过验证的改动来改进未来的运行 |

这些是职责划分，并不是要求你采用八个独立的服务。一个小型实现可能只用一个智能体、几个文件、一个测试运行器和一个脚本。要求更高的工作，才值得引入可持久化的工作流引擎和独立的执行环境。

架构应当随着你能识别出的失效而演进。

来看一个贯穿全文的例子：智能体收到一份报告，说部分用户无法登录。它必须调查问题、准备修复、验证受影响的行为、更新相关文档，并产出一个 pull request。

有意思的问题在于：当第一个解释是错的、会话结束了，或者某个工具返回了含糊的结果时，是什么让这项工作仍能保持连贯。

## 1. 从系统能够评估的契约开始

“修复登录问题”把几个重要决定悬而未决。

哪个行为是错的？哪个行为必须保持不变？智能体可以修改认证 schema 吗？完成是指存在一份补丁、测试通过，还是指所报告的故障已被复现并消除？

一份有用的契约会把这些区别明确写出来。

```yaml
objective:
  Existing users can sign in regardless of email capitalization.

constraints:
  - Preserve the public API.
  - Do not change the database schema.
  - Preserve existing SSO behavior.

acceptance:
  - Reproduce the reported failure before changing production code.
  - The reproduction passes after the fix.
  - Relevant authentication and SSO checks pass.
  - The final diff contains only changes necessary for this issue.

delivery:
  - Pull request with evidence and unresolved limitations.
```

这样的结构足以指导工作，又不必规定每一次改动。

过于详尽的契约反而可能成为另一个失效来源。调查之前就写好的文件清单，可能会把真正的成因排除在外。实现计划可能在不经意间比期望的行为更具权威性。

把**需求**与**工作假设**分开。

![图 1：单轮评测与智能体评测的对比](../assets/images/articles/harness-memory-loops-graphs/01.jpg)

*图 1：Comparison: Single-Turn vs Agent Evaluations。上半部分 "Single-turn"：Prompt（"How many toes does a {ANIMAL} have?"）与 Data（"ANIMAL = Cat"）汇入 LLM，输出 Response 交给 "Grading logic"（"response == 18"）；下半部分 "Agent"：Tools（web_search_tool()、file_edit_tool()、database_mcp_tool()）、Environment（python installed、dev environment set up、internet access、sandboxed）、Task（"Write an MCP server to connect to my app"）输入 Agent，Agent 执行 read_file、web_search(MCP Docs)、edit_file、bash(pytest) 等并回报 "I did it!"，输出端 "Grading logic" 为 "Run a bunch of tests to make sure the MCP server is actually working"，另有 "Environment update" 回环。（中文图注为译者补充的对照说明，原图英文文字未改动，以原图为准）*

需求定义什么必须成立。假设描述智能体当前预期如何达成它。系统应当允许假设发生变化，同时保留需求不变。

当某个拟议方案会改动需求时，智能体就到达了一个决策边界。这个边界应当是可见的，而不是被悄悄吸收进修订后的计划里。

契约还需要定义什么叫未完成的工作。被阻塞的运行、受预算限制的运行，以及成功的运行，是三种不同的结果。把三者都报告成“已完成”，会毁掉有用的信息。

## 2. 构建让工作可观测的 Harness

Harness 是模型外围的运行时：即那些交付上下文、执行工具调用、施加权限、记录事件并暴露结果的机制。

好的 Harness 让有用的动作直截了当，让重要的失效清晰可见。

对于这个登录问题，智能体需要的不只是仓库访问权。它需要一个可复现的环境、一种运行应用的方式、一种走通受影响登录路径的方式，以及能区分应用故障与测试环境损坏的输出。

如果数据库根本没启动，那么一条失败的认证测试说明不了关于拟议修复的多少问题。

工具接口应当保留这种区分：

```json
{
  "status": "environment_failure",
  "step": "start_test_database",
  "reason": "port_unavailable",
  "checks_executed": 0
}
```

拿它和泛泛的“命令失败”响应比较一下。结构化的结果为智能体选择下一个动作提供了证据。

同样的原则也适用于成功的调用。有用的响应会指明发生了什么、哪个资源受到影响，以及结果可以如何查验。

创建资源的工具应当返回资源标识符。修改文件的工具应当暴露相关改动。运行检查的工具应当保留退出码、失败信息，以及足以排查这些失败的诊断上下文。

摘要有助于管理上下文，但必须保留下一个决策所需的证据。把完整日志单独存放，并返回一个带有指向这些日志引用的简洁结果。

权限同样属于这个运行时。写在文字里的指令可以传达意图，但执行边界必须强制执行那些即便模型出错也要成立的限制。

如果智能体不得修改生产数据，它的环境中就不应包含允许它这么做的凭据。

## 3. 区分上下文、记忆、状态与历史

这些术语常常被当成可以互换的。它们的用途各不相同。

**上下文**是模型为当前决策所接收到的内容。

**记忆**是留存下来的、可能跨任务有用的知识。

**任务状态**记录某项具体工作进行到了哪里。

**事件历史**记录执行过程中发生了什么。

对于这次登录问题调查：

| 信息（Information） | 合适的归属（Appropriate home） |
| --- | --- |
| 认证架构与约定 | 持续维护的文档 |
| 当前失败的复现 | 任务状态与测试产物 |
| 被否定的假设及支撑证据 | 决策记录 |
| 已执行的命令及其结果 | 事件历史 |
| 当前部署配置 | 实时来源，按需查询 |
| 与下一次编辑相关的文件 | 当前上下文 |

上下文窗口只是这些来源的一个工作视图。它不该成为它们唯一的存放位置。

一条可持久化的任务记录可能包含：

```yaml
phase: implement

confirmed:
  - Password login fails for mixed-case email input.
  - The affected account exists.

rejected:
  - hypothesis: Account lookup fails because of whitespace.
    evidence: Whitespace-only variation passes the reproduction.

next:
  - Inspect normalization at the authentication service boundary.

unverified:
  - SSO behavior after the proposed change.
```

被否决的假设很重要，因为从同样的初始证据重新展开调查，往往会产生同样的第一个想法。

然而，把每一条观察都存下来会带来另一个问题。旧假设变得难以与已确认的事实区分，检索提供的材料也多到模型用不完。

有用的记忆需要作用域、来源出处，以及一种让自己过时失效的机制。

*嵌入推文 1：Andrej Karpathy（@karpathy），2025-06-25 — [原推文](https://x.com/karpathy/status/1937902205765607626)*

> 我支持 "context engineering" 胜过 "prompt engineering"。
>
> 人们把 prompt 联想到日常使用 LLM 时给出的简短任务描述。而在每一个工业级 LLM 应用里，上下文工程是一门精细的艺术与科学：为下一步把恰如其分的信息填进上下文窗口。说它是科学，因为做对这件事涉及任务描述与解释、few shot 示例、RAG、相关的（可能是多模态的）数据、工具、状态与历史、压缩……太少或形式不对，LLM 就得不到最优表现所需的上下文；太多或太不相关，LLM 成本可能上升、表现可能下降。做好这件事绝非易事。说它是艺术，则是因为围绕 “LLM 心理学”（人们的精神气质）所形成的引导性直觉。
>
> 在上下文工程本身之上，一个 LLM 应用还必须：把问题恰当地拆解成控制流；恰当地打包上下文窗口；把调用分派给类型与能力合适的 LLM；处理生成—验证的 UIUX 流程；以及更多——护栏、安全、evals、并行、预取……
>
> 所以上下文工程只是一个正在形成的、厚重的非平凡软件层里的一小块，这一层把单次 LLM 调用（以及更多东西）协调成完整的 LLM 应用。"ChatGPT wrapper" 这个说法已经陈旧，而且大错特错。

一条仓库约定可能数月内都有效。关于当前部署状况的某个说法可能在几分钟内就过期。针对某一个问题的决定，不应自动变成全局规则。

对于共享的任务状态，要明确归属。可以由协调者持有当前摘要，而工作单元返回拟议的更新。在更大尺度上，使用版本机制或事务式更新，防止并发写入彼此无声覆盖。

<video controls muted src="../../assets/videos/articles/harness-memory-loops-graphs/01.mp4"></video>

*视频 1（78 秒）：承接第 3 课 “区分上下文、记忆、状态与历史”，演示智能体工作流中的状态与记录问题。视频为原文自带，中文说明为译者补充，视频内英文内容未改动。*

共享文件只有在其更新纪律也足够可靠时，才足够用。

## 4. 围绕证据设计循环

纠正循环有一个简单的形态：

```
Produce → Check → Interpret failure → Correct → Check again
```

它的质量取决于检查，以及带入下一次尝试的信息。

“再努力一点”几乎不包含有用的反馈。

“大小写混合密码的登录通过了，但 SSO 回调现在会拒绝一个已有的会话”既指出了进展，也指出了回归。

每个循环都应定义：

- 它所追求的结果。

- 它可以采取的行动。

- 用于评估进展的证据。

- 失败后提供的反馈。

- 它在何种条件下停止。

有三种常见的停止条件。

**成功：**所需证据满足验收条件。

**预算：**运行达到时间、尝试次数或花费上的明确上限。

**停滞：**反复尝试不再带来有用的进展。

这些结果在最终报告中仍应彼此区分。

进展并不总是错误数的下降。剩下的一处失败，可能比十个已解决的警告更重要。在调查过程中，即便没有任何测试发生变化，否掉一个看似合理的假设也可能是有意义的进展。

选择与工作阶段相匹配的进展度量。

对于实现阶段，通过验收检查和稳定的回归测试套件可能是有用的度量；对于研究阶段，新的相关证据和已解决的矛盾可能是更好的信号。

当循环停滞时，要重新审视直接产出之外的东西：诊断、环境、任务拆解，或者检查本身是否充分。

*嵌入推文 2：Ado（@adocomplete），2026-12-03 — [原推文](https://x.com/adocomplete/status/2128638993021710526)*

> Advent of Claude 2026 - Day 3 - Claude Platform - Outcomes (beta)
>
> 给 Managed Agents 会话一份评分标准（rubric），而不是一段 prompt。一个带有自己上下文的独立评分器，会按你的标准给工作打分，并把智能体连同修改意见退回去，直到它通过或用完尝试次数。

反复让同一个智能体拿着同样的证据去修复同一个产物，很少是有效的升级策略。

## 5. 用图把依赖关系显式化

图描述的是工作单元，以及这些单元之间的关系。

对于这个登录问题：

```
Investigate
    ↓
Reproduce
    ↓
Implement
    ↓
Verify ──failure──→ Implement
    ↓
Prepare delivery
    ↓
Approval
```

有些阶段可以包含并行工作。在环境支持的情况下，测试、类型检查和彼此独立的静态检查可以并发运行。

另一些阶段则确实依赖先前的结果。可靠的回归测试需要理解失败本身；最终交付摘要取决于实际的验证结果。

<video controls muted src="../../assets/videos/articles/harness-memory-loops-graphs/02.mp4"></video>

*视频 2（44 秒）：承接第 5 课 “用图让依赖显式化”，演示并行工作与依赖关系的处理。视频为原文自带，中文说明为译者补充，视频内英文内容未改动。*

在把工作并行化之前，要同时检查数据依赖和副作用。

两个任务可能并不消费彼此的输出，却仍会相互干扰，因为它们修改同一个文件、使用同一个数据库，或者要求独占访问某个浏览器会话。

*嵌入推文 3：swyx（@swyx），2026-12-04 — [原推文](https://x.com/swyx/status/2128724609763877013)*

> 🆕 Grok Bot 1.0 深度解析
>
> @poteto 让她的 bot 去 Slack 里找同事的 bot 聊聊，弄清改动内容，然后带着一个 PR 回来。
>
> 我们请到 AI Engineer CODE 的 Lauren 和 @mattyp，展示当团队里每人都有一个 bot 时会发生什么。
>
> 02:35 为什么智能体以 bot 的形态出现
> 04:10 Atlassian 的 Jira
> 07:22 当整个团队在 Slack 里都有 bot 会发生什么
> 09:05 在 Cursor 里完成入职，而不用去 Slack 找经理
> 09:38 你工作的哪一部分会想雇个 bot 来做？
> 09:49 把 X 上的反馈变成 bot 的活
> 11:36 Grok Bot 1.0 发了什么
> 12:37 bot 抓到了 Lauren 在会上漏掉的一个性能点子
> 13:45 那个带刀来开会的 bot
> 15:28 一个月 11,000 个 PR，其中新功能也许不到 20%
> 17:24 Lauren 那句一句话的 "In Your Own Words" skill
> 24:13 把过去的会话变成 skills
> 26:58 如何跨模型给同一个 skill 打分
> 31:44 Harness 还有哪些事要做
> 34:24 两位同事的 bot 一起搞定一个 PR
> 44:00 为什么 bot 要有自己的 VM
> 51:38 为什么 Matt 的边走边讲演示胜过更精致的视频
> 58:05 为什么重写能收获团队学到的东西
> 1:01:19 反馈如何直达工程师

一次有用的依赖审查会问：

1. 这个任务需要什么信息？

1. 它读取或修改哪些资源？

1. 它运行期间什么必须保持稳定？

交接应携带一个紧凑的工作包：

```yaml
objective: Verify the authentication fix.
artifact: commit-or-diff-reference
criteria: acceptance-contract-reference

known_limitations:
  - Production identity provider is unavailable in this environment.

requested_output:
  - Verdict for each criterion.
  - Evidence references.
  - Unverified behavior.
```

把整段会话传下去，会迫使下一个工作者从被放弃的想法和已被取代的指令中重建当前意图。

应该改传权威的产物和相关的决策。

图还需要一条明确的结果合并规则。是否每个分支都必须成功？可选分支失败时运行能否继续？如果某个工作者一直不返回，会发生什么？

这些都是工作流决策，不应等到失败发生之后才临时发明。

## 6. 退回失败单元而不动摇已成功的工作

假设实现阶段产出三处改动：一处归一化修复、一个回归测试，以及一次文档更新。

文档检查失败，因为它描述的是这个补丁并未提供的行为。

把三份产物全部退回进行一次大范围重写，会带来不必要的不确定性。正确的代码和测试也可能被改动，尽管它们都没有造成这次驳回。

一次有针对性的退回应包含：

```yaml
unit: authentication-documentation
verdict: rejected

reason:
  The text claims that stored email values are rewritten.
  The implementation only normalizes lookup input.

evidence:
  - documentation-reference
  - implementation-reference

scope:
  - Correct the behavioral description.
  - Preserve the verified implementation and regression test.
```

范围只是默认边界，并不是要你无视真正共有的原因。

如果调查表明失败源自上游的某个假设，工作流就应当让受影响的下游结果失效，并重新审视那个假设。

这正是显式依赖发挥作用的地方：它能指出在一次变更之后，哪些先前的结论仍然可用。

局部修正之后，要再次验证组装后的结果。各自独立正确的组件，在彼此的边界处仍可能不一致。

## 7. 把恢复当作对账

检查点记录的是系统在某个特定时刻所相信的东西。恢复则必须确定现在什么是真实的。

假设智能体请求某个工具创建一个 PR。请求成功了，但连接在响应到达之前就断开了。

保存的状态显示 "creation requested."，而外部系统中这个 PR 已经存在。

盲目重试可能会创建出重复项。

对于会产生外部影响的操作，要区分：

```
Planned → Submitted → Confirmed
                 ↘ Outcome unknown
```

结果未知时需要进行对账：用稳定的标识符查询外部系统，确认该操作是否已经发生，然后从观察到的结果继续推进。

在支持的情况下，使用幂等键。否则，就要针对具体操作构建一种方法，用来找出此前的尝试并与之对账。简单的存在性检查仍可能与另一个并发运行产生竞争，因此重要的保证应当由拥有该资源的系统来强制执行。

恢复还必须把变化考虑在内。

自检查点以来：

- 分支可能已经向前推进。

- 可能有人改过产物。

- 凭据可能已经过期。

- 此前已验证的来源可能发生了变化。

- 验收条件可能已被修订。

重启时应当校验下一步操作所依赖的那些假设。

这就是为什么持久化状态应当引用产物版本和证据，而不只是记录 "verification passed."。一次通过只适用于特定条件下的特定产物。

## 8. 让验证具备足够的独立性才有意义

验证把工作重新接回契约。

它通常需要几种形式的证据：

| 验证类型（Verification type） | 能确立什么（What it can establish） |
| --- | --- |
| **结构性检查（Structural checks）** | 必需字段、合法 schema、允许的文件改动 |
| **行为性检查（Behavioral checks）** | 相关工作流产生预期结果 |
| **集成性检查（Integration checks）** | 各组件在指定条件下协同工作 |
| **来源检查（Source checks）** | 论断有被引材料支撑 |
| **基于判断的评审（Judgment-based review）** | 依据明确评分标准识别歧义、遗漏与权衡 |

每一种都有其局限。

来源链接并不能证明该来源支持这一论断。通过的测试只能证明它所覆盖的条件范围内的行为。截图可以展示可见状态，却可能漏掉已经损坏的交互。

让 Claude 审查由 ChatGPT 生成的补丁，或者让 Grok Bot 检查另一个智能体的输出，都能带来有用的视角。但审查方仍然需要明确的验收条件和接触证据的权限；换一个工具并不会自动让审查变得可靠。

“这个补丁是否满足每一条验收条件？”比“检查一下质量”更可操作。

独立性同样重要。如果同一个主体可以随意改写实现、验收条件和最终结论，评估就可能漂向最容易通过的那个方向。

![图 2：质量的瑞士奶酪模型](../assets/images/articles/harness-memory-loops-graphs/02.jpg)

*图 2：Zooming Out: The Swiss Cheese of Quality。三片带孔的奶酪片层叠，红色箭头穿过孔洞，右侧三组标注：Automated evals（提供一致的度量、建立基线性能基准、在部署前捕捉回归）、Manual transcript review, early access programs（捕捉细微失败与意外的用户或智能体行为）、Production monitoring, A/B testing, user feedback（暴露规模化下的罕见边界情况与真实使用模式）。（中文图注为译者补充的对照说明，原图英文文字未改动，以原图为准）*

这并不意味着现有的测试绝不能改动。测试可能编码了过时的需求。这类改动应当是显式的，并且要对照预期行为接受审查。

对于后果重大的工作流，要把关键的验收检查放在执行者无法随意掌控的范围之外。

最后，要把批准绑定到被检查过的那个产物上。如果代码在验证之后又发生变化，先前的结论可能就不再适用。

## 9. 把人的决策放在能改变结果的位置

当系统走到一个需要授权、意图尚未厘清、或者要接受重大风险的决策点时，人的介入最有用。

在此之前，常规准备工作通常可以照常推进。

智能体可以先排查问题、准备补丁、运行检查并整理出审查材料包，然后再请求批准发布。

批准请求应当包含：

- 拟执行操作的确切内容。

- 被批准的是哪个产物或版本。

- 支持它的证据。

- 仍存的不确定性。

- 预期后果以及可用的恢复选项。

模型的置信度可以作为一项输入，但不能替代这些证据。

更关键的是出错的后果：可能影响什么、错误多快能被发现、以及该操作是否可以撤销。

只有当此前的所有动作都留在已获授权的范围内时，一次性的最终批准才合适。有些工作流包含多个后果重大的边界。

目标是让必要的决策易于评估，并避免那些不带来任何信息的打断。

## 10. 把运行证据变成经过验证的改进

当观察到的失败促成了能够减少未来失败的改动时，系统就得到了改进。

这需要一个单独的循环：

```
Collect runs
    ↓
Identify recurring failure
    ↓
Establish likely cause
    ↓
Propose a targeted change
    ↓
Evaluate against representative cases
    ↓
Adopt or reject
```

改进可能落在某个工具、某项检查、某份文档、某个权限边界，或者工作流本身之中。

如果智能体反复误解某个工具的响应，把接口做得更清晰可能比再加一条指令更有用。如果执行者之间持续出现工作重叠，任务归属可能需要修订。如果审查者漏掉某一类缺陷，可能是它的评分标准或证据不够充分。

避免把每一次事件都变成一条永久规则。

一个局部的权宜之计可能损害无关的任务。为某个模型或环境引入的规则，日后可能变得多余。

记录一条规则存在的原因，以及哪些情形能证明它合理。当系统发生变化时，检验这条规则是否仍值得它所带来的成本。

<video controls muted src="../../assets/videos/articles/harness-memory-loops-graphs/03.mp4"></video>

*视频 3（44 秒）：承接第 10 课 “把运行证据变成经过验证的改进”，演示从运行记录中提炼改进。视频为原文自带，中文说明为译者补充，视频内英文内容未改动。*

有用的评估既包括改动应该修复的失败，也包括它必须保住的成功案例。

在完整运行上衡量被接受的结果、人工修复投入、运行时间和成本。一次更便宜的模型调用，并不等于完成后的任务更便宜；如果增加了审查负担，更快的工作流也不一定是更好的工作流。

对权限、检查和验收规则的改动值得格外谨慎，因为它们改变的是用来评判系统本身的机制。

## 11. 先构建最小的完整系统

一个切实可行的起点是：

```
One task contract
One agent
A reproducible environment
A durable task record
A bounded correction loop
A verification command
A delivery artifact with evidence
```

这已经能覆盖相当大一部分有用的工作。

当任务包含足够独立的单元时，再增加并行执行者。当中断和长时间等待确实需要时，再增加持久化的编排。当专门的审查能捕捉到现有检查漏掉的失败时，再增加它。

每个组件都应当针对一种你能描述出来的失败，并带来一种你能观察到的改进。

对于登录问题，最终得到的架构是这样的：

```
Contract
   ↓
Investigate → Reproduce → Implement
                              ↓
                           Verify
                         ↙        ↘
                  Correct          Prepare delivery
                     ↑                    ↓
                     └────────       Approval
```

Harness 统管整个工作流中的执行。任务状态保存当前的进度与决策。事件历史记录发生过什么。恢复对未完成的动作做对账。评估用已完成的运行来检验改进。

模型在这个结构内部提供推理：解读证据、提出解释、选择工具、产出交付物。

具体实现在 ChatGPT、Claude 和 Grok Bot 之间会有所不同。无论哪一种，工作流都必须保留决策、暴露失败，并让结果可验证。

![图 3：抱着一摞编程书的动漫角色梗图](../assets/images/articles/harness-memory-loops-graphs/03.png)

*图 3：书架前一位动漫角色抱着《RACKET PROGRAMMING THE FUN WAY》《THE C PROGRAMMING LANGUAGE》《PYTHON PROGRAMMING》《C++ PRIMER》等书，书架上可见《Programming》《C#》《Learning C# 3.0》《C++ 2008》《Cocoa》等书名。图为原文自带的梗图，无文字论点。（中文图注为译者补充的对照说明，原图英文文字未改动，以原图为准）*

委托的标准是具体的：一次运行成功时，你能看出结果为什么可以接受；失败时，你能指出还有哪些尚未解决的部分；恢复时，它能继续下去，而不必让你重新还原此前的工作。

---

## 原文信息

- 原文标题：*Harness, Memory, Loops & Graphs: The Architecture of Reliable AI Agents*
- 作者：bubbdex · 发布：2026-12-06
- 引导推文：[bubbdex 的推文](https://x.com/bubbubbdex/status/2129596721445454323)（"Your AI agents still need a babysitter?" · 11 architecture lessons · Memory, loops & graphs · Recovery & verification），附 X Article 链接
- 原文篇幅：179 个内容块（127 段正文、11 个 H2 小节、23 个 atomic 块、15 个无序列表项、3 个有序列表项）、14 个 MARKDOWN 实体、6 个 MEDIA 实体、3 个 TWEET 实体、10 处行内样式；约 16,400 字符
- 原文配图与视频：正文 3 张图本地化至 `docs/assets/images/articles/harness-memory-loops-graphs/`，3 个 mp4 本地化至 `docs/assets/videos/articles/harness-memory-loops-graphs/`，均按 atomic 块出现顺序编号；X Article 封面图（`cover_media`）属页面装饰，按本站惯例未本地化

## 版权与许可

- **原文**：bubbdex，《Harness, Memory, Loops & Graphs: The Architecture of Reliable AI Agents》，2026-12-06 — [原文链接](https://x.com/i/article/2129562293901889536)
- **原文许可**：X Article 页面与作者推文均未声明任何开放许可协议（无 CC 标注），默认视为作者保留所有权利；本站按译文站惯例收录全文翻译，署名原作者并链接原文
- **本译文**：非官方中文翻译，仅作学习与交流用途；如权利人提出异议将即时下架
- **配图与视频**：3 张配图来自 `pbs.twimg.com`、3 个视频来自 `video.twimg.com`，版权归原作者所有，此处为配合译文说明而本地化引用；未改动图内/视频内英文内容，亦未声明任何开放许可。中文图注、中文说明与中文表格均为译者新增的对照说明，不属于原文内容，遇有出入以原文为准

## 译者注

1. **抓取与结构化**：用户给出的 `https://x.com/bubbubbdex/status/2129596721445454323` 是引导推文，其 `t.co` 短链解析为 X Article `https://x.com/i/article/2129562293901889536`《Harness, Memory, Loops & Graphs: The Architecture of Reliable AI Agents》，本文译的是该 Article 全文。X 页面本身为 JS 壳，官方 oEmbed 只返回引导推文；全文经公开镜像 API 的 `article.content.blocks` + `entityMap` 取得，按出现顺序结构化为 179 个块（127 `unstyled` + 11 `header-two` + 23 `atomic` + 15 `unordered-list-item` + 3 `ordered-list-item`），采用 Subagent-Driven 按 11 个小节分 4 组翻译、逐组复核后拼装，逐块对应、无删节。原文 `header-two` 在本站统一映射为 `##`；10 处行内样式（1 处 Italic 导语、9 处 Bold 段首）按 `*` / `**` 保留。
2. **代码块、表格与嵌入内容**：23 个 `atomic` 块承载 14 个 MARKDOWN 实体、6 个 MEDIA 实体与 3 个 TWEET 实体。其中 11 个 ` ``` ` 代码块（yaml / json / 纯文本箭头流程示意）按站内《Harness 工程手册》惯例原样注入、未做任何改写；3 个 Markdown 表格译为中文并保留英文标签对照；6 个 MEDIA 按出现顺序编号（3 张图 `01.jpg`/`02.jpg`/`03.png` + 3 个视频 `01.mp4`/`02.mp4`/`03.mp4`），视频以 HTML5 `<video>` 嵌入；3 个 TWEET 嵌入推文抓取全文后译作引用块，署原作者并保留原推文链接。
3. **术语**：契约（contract）、Harness（按站内惯例保留英文）、上下文（context）、记忆（memory）、任务状态（task state）、事件历史（event history）、循环（loop）、图（graph）、恢复（recovery）、对账（reconciliation）、验证（verification）、证据（evidence）、验收条件（acceptance criteria）、交付物（artifact）、决策边界（decision boundary）、移交包（work package）、幂等键（idempotency key）、检查点（checkpoint）、评分标准（rubric）、人在回路。产品名与标识符按 §6.6 保留原文：ChatGPT、Claude、Grok Bot、Managed Agents、LLM、SSO、PR、API、schema、RAG、evals、MCP、pytest、Slack、Jira、Cursor、VM。
4. **数据保真**：8 个组件、11 条架构课、3 种停止条件、4 个组成部分、7 行最小完整系统清单、1 个月 11,000 个 PR 与不到 20%、视频时间戳 02:35 至 1:01:19、44s / 78s / 44s 时长、`acceptance-contract-reference`、`environment_failure` / `port_unavailable` / `checks_executed: 0`、`authentication-documentation` 等标识符全部按原文保留；代码块与表格逐字或逐格对照。
5. **媒体本地化边界**：3 张正文图与 3 个视频全部保留作对照，图内英文原样未改，另补中文描述性图注与视频说明，均显式标注为译者补充；封面图与作者头像属页面装饰，未本地化。视频取最低码率 480x270 mp4 变体本地化，路径用 `../../assets/videos/…`（与《Harness 工程手册》附录 A 一致，避免被解析为 `/articles/assets/…`）。
6. **链接**：原文无 LINK 实体，正文无外链；3 个 TWEET 嵌入按 §6.4 保留原推文 URL，锚文本译为中文。头部元信息（原文链接、作者页、引导推文）与页脚原文链接另计。原文不涉及 `?sk=` 一类付费绕行参数。
