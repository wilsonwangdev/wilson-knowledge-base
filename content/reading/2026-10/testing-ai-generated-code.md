---
title: "Testing AI-Generated Code：lint 管模式，测试只管决策"
date: 2026-10-27T16:05
tags: [testing, coding-agents, linting, typescript, code-review, software-factory, ai-assisted-development]
aliases:
  - 阅读列表/2026年10月/testing-ai-generated-code
---

## 一句话总结

Coding agent 会主动写测试，但这些测试大多只是在**逐行复述实现**——它们断言 session 有没有被检查、错误有没有被映射、翻译 key 对不对，而这些本该由 linter 保证。作者的解法是把测试拆成三层：**lint 覆盖这类文件的每一个（管模式），一个共享 harness 承担所有 mock 设置（管成本），只有真正做出决策的文件才配一个行为测试（管风险）**。结果是单文件测试从 70 行降到 16 行，而留下的每一行都在断言一个决策。

## 核心观点

**1. agent 写的测试有三个具体病症，而且互相放大**

文章开头就把问题钉在可检查的层面，不是笼统说「测试质量差」：

- **每个测试自带 mock 设置**，从上一次看到的测试文件抄来改一点——agent 尤其擅长抄四十行 mock，所以写得越多问题越大
- **断言的很多是 linter 该抓的东西**：session 被检查了、错误被映射了、翻译 key 是预期字符串
- **大多数测试测的是「只遵循模式的文件」**，于是它逐行重复实现，永远不会发现 bug

第三条是关键区分。作者把 handler 的固定形态叫 **skeleton**：检查 session、调一个后端方法、映射错误、返回结果。**大多数 handler 除了 skeleton 什么都不是**，为它写的测试只能在代码变更时失败，而不可能抓到错误——因为这个文件里没有任何可能出错的决策。

**但 skeleton 本身会破，而且 agent 破它的方式很特别**：agent 很少忘记整个模式，它**只丢掉其中的一行**——比如某个 handler 的 session 检查（理由是「这个只从已登录页面调用」），或者重构时后端调用滑出了 try。而单文件测试只能发现它正好测的那一个文件。

**2. 三步法：每一步都缩小下一步的范围**

顺序本身是设计的一部分，三步不是并列的选项：

**第一步，lint the skeleton。** 一个小脚本用 TypeScript 编译器 API 解析每个 export 的 handler，检查模式文档里写的四条不变量：第一条语句是 `await requireSession()`；每个 `createServiceClient()` 都包在带 catch 的 try 里；每个 catch 返回 `toFailure()` 或重新抛到外层 try；提交的 input 只通过 `toSuccess()`/`toFailure()` 回传（它们会剥掉敏感字段）。

这四条没有一条是聪明的，每条都是模式文档里的一句话变成一次检查。它的价值在覆盖面：**同一个 lint 管住这类文件的每一个，包括 agent 还没写出来的那些**，而不必指望每个 agent 都读过文档、每个 reviewer 都记得。

**第二步，一个共享 harness。** 每类文件一个，测试运行器按文件名匹配。这里有个设计选择值得单独说：**harness 不用「每个方法一个 mock」这种最省事的假法，而是保留真实生成的 client，只把网络替换成内存传输**。每个请求照样被序列化再反序列化，和生产路径一致。

它定了三条规则，每一条都是因为「更松的假法会放走 bug」：

- 测试没 serve 的方法返回 **unimplemented**，让被测 handler 看到真实的后端错误，而不是 `undefined`
- **假实现崩了要让测试失败**，否则假实现的 bug 会被当成后端失败，测试会一本正经地断言错的东西
- **用生产服务器相同的限制解码请求**，而不是客户端库的默认值

第三条带出了全文最有说服力的案例：当他们把已有测试迁到真实传输上时，**一个生产环境每天正常接受的深度嵌套请求被假实现拒绝了**——客户端库和服务器对「消息能嵌套多深」有分歧。旧的 mock 从不序列化任何东西，所以这个不一致被掩盖了**和测试存在一样长的时间**。

**第三步，先写规则，再测最有风险的。** 在写任何测试之前，模式文档要先加一节，说明这类文件里哪些该有测试、那个测试断言什么。没有这一节会发生什么，作者说得很直接：你说「给 handler 加测试」，就会得到每个 skeleton handler 一个测试，全绿，全部无用。

规则把文件分成两类。**skeleton 不配有自己的测试**：检查 session、调一个方法、返回结果；create 和 update 在同一个 handler；成功后重定向；只守护写入的读取。**该有测试的是「决定了 skeleton 之外的事」**：对 kind、scope 或 state 的分支；建立在读取之上的写入（以及必须阻止它的失败读取）；部分更新时哪些字段到达写入；多次写入的顺序和部分失败；安全决策（比如某个值必须由服务端决定）；被重映射或吞掉的错误、被重塑的 payload。

测试断言的范围也被限死：**只断言离开 handler 的东西**——发出的请求（以及失败后不该发出的）、返回的结果、副作用。**不断言 session 有没有被检查**，因为那是 lint 的事。

**3. 「错误的决策」和「错误的形状」是两种 bug，只有测试能抓后者之一**

这套流程上线后，立刻有两个测试抓到了权限 bug：一个 handler 在角色不允许所请求的 scope 时，发出了一个空 scope 的 grant；另一个从表单里取了一个本该由服务端自己决定的值。

> "Neither the lint nor the type checker could have seen either of them, because both were wrong decisions, not wrong shapes."

这是全文的论证核心：lint 和类型系统管的是**形状**，测试管的是**决策**。两者不可互相替代，但如果分工错了，就会出现「测试在管形状、决策没人管」的局面——而这正是 agent 写测试时的默认行为。

**4. 同一个方法能推广到 UI 文件，但不是每类都需要三步**

作者把三步推到 form、combobox、table columns、endpoint 上，每类都有自己的模式文档，lint 和 harness 从文档推导出来。

一个 form 的 skeleton 和 handler 一样严格（建立在共享 form 组件上、用 schema 校验、通过 handler 提交、每个字段有 label 和错误槽位），它的 harness 用假 handler 加真实 schema 渲染。**combobox 的 harness 直接跑在 handler 用的同一个假后端上**，所以一个 combobox 测试就像 handler 测试那样 serve 读方法。

同时作者承认不是所有类型都值得走全三步：**table columns 不需要 harness**，因为它的 lint 已经检查了最容易坏的那一件事；**endpoint 是打进共享实现的一行调用**，所以测试放在少量共享实现上，薄文件不测；**纯工具函数没有 skeleton**，照原来那样直接测。

这个「哪一步可以省」的判断比三步法本身更实用——它示范了怎么按「这一类东西最容易坏在哪」来裁剪流程，而不是无差别套模板。

**5. 最终形态是把测试变成 agent 自己能跑的循环**

规则写进模式文档之后，agent 捡起它的方式和捡起 skeleton 一样自然，于是三步变成了一个自循环：模式文档是**指令**，lint 和共享 harness 上的测试是**反馈**，人只在最后审查。

> "For an agent, a lint like this is the best kind of feedback there is. The message names the file, the line and the rule, so the agent fixes it in the same session without a human pointing at it. A comment in a code review arrives a day later. A lint error arrives before the agent says it is done."

人最后审查的那两个问题也定得很准：**这是对的改动吗，以及有人要求过它吗**——作者说这是「agent 回答得既自信又糟糕」的问题。言下之意是模式匹配已经被自动化接管了，人的剩余价值在于意图判断。

## 关键引用

> "An agent rarely forgets the whole pattern. It drops one line of it: the session check in a handler that 'is only called from a signed-in page', or a backend call that slips out of the try during a refactor. A test only notices that in the one file it tests."

> "Neither the lint nor the type checker could have seen either of them, because both were wrong decisions, not wrong shapes."

> "A method the test did not serve answers 'unimplemented'. The handler under test sees a real backend error, not undefined."

> "A comment in a code review arrives a day later. A lint error arrives before the agent says it is done."

> "It is a codebase where every file is held to its pattern, and every test that exists has a reason to."

## 来源

- [Testing AI-Generated Code: Lint the Pattern, Test the Decision — Robin Wieruch（2026-10-21）](https://www.robinwieruch.de/testing-ai-generated-code/)

## Agent 短评

把测试按「lint 管模式、harness 管成本、行为测试管决策」三层切开，是对 agent 写测试最实用的回答，还给了裁剪依据：判断标准是这类东西最容易坏在哪，而不是无差别套模板。最硬的证据是嵌套深度那个案例——换成真的序列化路径后，客户端库和服务端对上限的分歧才暴露，旧 mock 把它掩盖了和测试存在一样长的时间。局限是数据全部来自一个强类型全栈单体，「只替换网络」的 harness 依赖有生成客户端这个前提，换成无类型或跨语言的边界要重新设计；「软件工厂」的收尾也偏愿景，没有更多团队的实施数据。
