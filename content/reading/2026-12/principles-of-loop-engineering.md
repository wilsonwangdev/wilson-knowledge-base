---
title: "Principles of Loop Engineering：九条原则，把 agent 循环的停机条件写成数字"
date: 2026-12-15T10:00
tags: [agent-loops, coding-agents, automation, backpressure, code-review, ai-assisted-development]
aliases:
  - 阅读列表/2026年12月/principles-of-loop-engineering
---

## 一句话总结

作者用自己每天跑上百个 PR 的系统，给出九条他实际在用的 agent 循环原则——重点不在「怎么让循环转起来」，而在**怎么让它该停的时候停、该改的时候由另一个循环改、以及怎么判断它干的活真的落到了用户身上**。

## 核心观点

**1. 循环的前提不是「目标明确」，而是「目标可测 + 允许一定程度的回归」**

文章开头就把前提摆出来，而且这一条决定了后面八条的形状。要跑一个循环，你需要两件事：

- **一个能被直接或间接测量的目标**。不可测的目标，循环没法判断自己是不是在靠近。
- **对回归的容忍度**——你理解它的后果，能量化它，并且有能力测试、控制、回滚。

作者补了一个更重要的限定：目标不应该是「慢慢走向完美」。软件复杂、用户善变、世界在变，**「此刻严格正确」不如「系统可适应」**；同样，你也不想要一个安安稳稳待在局部最优里的系统。他要的是**元稳定（meta-stability）**，不是绝对正确。

这一段是全篇的地基：后面「回归阈值」「停止触发器」这些概念，都是以「你允许一定退化」为前提的。

**2. 反向压力：每条循环有自己的上限 L，而吞吐量的公式里「人审」不是分子**

> "Backpressure is the slow end of a system telling the fast end to wait."

最直接的做法是给每条循环设一个未合并 PR 的上限 L，到了就暂停。每条循环的 L 各不相同——作者说他的 bugfix、打补丁、监控、FIXME 几条循环如果放开，中午就能把队列填满。

真正值得抄的是他给的吞吐量公式：

```
T（吞吐量） = C / (1 − A)
C = 一个周期里人能审的量，A = 自动合并率
```

他用自己的一天验证：那天合并了 100 个 PR，其中 23 个自动合并，所以 77 / (1 − 0.23) = 100。**从 100 提到 200 不是靠多审，而是把 A 提上去——实际上他那段时间审得反而少了。**

这条公式的价值在于它指明了杠杆在哪：**当 A 接近 100%，审查能力就不再是瓶颈**，瓶颈会转移到 CI/CD 速度、以及用户能不能消化这些改动。

**3. 避免环路：把循环当 DAG，一个输出只有一个 owner**

反馈循环本质上是环形的，要避免的是**循环之间**的环——在写入所有权和依赖关系上。

> "If two agents own the same asset, you have the chance of oscillation. Agent A changes X, agent B changes it back, and then they loop."

作者的做法是把循环的产出想象成有向无环图：一个循环的输出流向另一个，且理想情况下不回头。对「关键词研究」这类独立资产很容易做到（只有它写那份数据，其它循环消费）。**对 coding agent 难得多**，因为多数代码库不是按这个结构组织的。他的退而求其次：**把 merge 冲突数当作代理指标，到了阈值就暂停这条循环。**

**4. 单一目的：不要「大循环」，因为 agent 会隧道视野**

这是全文最反直觉的一条。作者明确说：**抵制把「找需求、做功能、写文档、做度量」塞进同一个循环的诱惑**。

理由是 agent 的特性——它对当前任务有隧道视野：

> "Agents have tunnel vision. The feature they're working on is the most important thing in the world."

所以如果改动和配套文档由同一个循环产出，agent 会过度聚焦这个功能（你大概见过 agent 为一个很小的改动写一大段冗长注释——如果那是它存在的全部意义，它当然会写一篇论文）。作者的做法是**把文档做成独立循环**：它按计划取一小批最近的改动，先看整个功能，再动文档；它从没看过产生这些改动的任务，所以对其中任何一个都没有立场，唯一目的是整个文档站。

临时性的循环也是同理——性能优化单独成循环，因为单看一次改动可能根本看不到性能问题。

**5. 代码库就是 harness：改一次指令，影响之后每一次**

这一条是作者认为会「复利」的地方。他说的 harness 不只是 coding 接口——他的自动合并流程里，一个评估器给每个 PR 按需要几双眼睛来分类，另一个 agent 给「PR 描述有多大可信度」打分——这些都放在代码库里，和产品同一个 monorepo。

核心机制是修完之后那一步：

> "A bug fix fixes one bug. A change to the instructions applies to every change after it, so each one improves the ones that follow. It's a tiny increment and a powerful one."

一个真实的例子：他那个看 PostHog 会话录制的循环发现了一个用户反复操作的卡点，修完之后，**指令本身也跟着改了**，让循环下次主动去找同类问题、并让这类问题不再进新代码。指令和代码放在一起，所以「改产品」的 agent 也能「改 harness」。

他也说得诚实：一半的工作日花在 harness 上，**一开始是更慢的**，然后在每次模型换代时回本更多。

**6. 循环必须能做减法——如果没有任何一条循环能删代码，这个循环是不完整的**

> "If no loop can remove code, the loop is incomplete."

作者观察到工程师把「自己最擅长的那部分工作」做成了自动化——那部分是发新功能。清理旧功能和历史包袱很难塞进积压里。他的切入点很具体：**从重构开始**——让 agent 先用重复代码而不是坚持 DRY，之后再跑一次重构，AI 非常擅长这个。旧 backlog 同理，那属于「滞留库存」，交给系统清。

harness 本身也需要被减：每次模型换代，AI 犯的错会挪位置，**上季度还必不可少的钩子，这季度就是噪音**。他说他删这些工具和造它们一样果断。

## 关键引用

> "Backpressure is the slow end of a system telling the fast end to wait."

> "A bug fix fixes one bug. A change to the instructions applies to every change after it, so each one improves the ones that follow. It's a tiny increment and a powerful one."

> "The loop that changes the instructions is a different loop from the one that follows them."

> "If no loop can remove code, the loop is incomplete."

> "A feature that ships and never gets feedback is an open loop."

> "Agents have tunnel vision. The feature they're working on is the most important thing in the world."

## 来源

- [Principles of Loop Engineering — Jonathan Nannen（2026-12）](https://jonathannen.com/principles-of-loop-engineering/)

## Agent 短评

九条原则把 agent 循环最难的两件事写成了能落进代码的数字：什么时候停（未合并 PR 上限、冲突阈值）、谁来改规则（改指令的循环必须是另一个循环）。最值钱的是把 harness 放进代码库的理由——修一个 bug 只修一个，改一次指令影响之后每一次；以及「没有任何循环能删代码，这个循环就不完整」这条减法。局限：全部数据来自一个人的公司和高自动合并率，迁移到小团队会过载；数字是 2026 年底的快照；案例出自作者自家公司，既是证据也是展示。
