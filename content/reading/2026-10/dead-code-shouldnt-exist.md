---
title: "Dead Code Shouldn't Exist：为什么死代码会留下来，以及如何清掉 28k 行"
date: 2026-10-27T16:00
tags: [code-quality, typescript, tooling, dead-code, coding-agents, refactoring]
aliases:
  - 阅读列表/2026年10月/dead-code-shouldnt-exist
---

## 一句话总结

Sentry 设计工程团队用 Knip 清掉了 28,000 行死代码，但演讲真正有价值的部分不是工具而是诊断：**死代码之所以长期存在，是因为工程实践全靠错误驱动**——TypeScript、lint、测试、CI 只要不报错，人就默认自己还在合规范围内，而死代码的特征恰恰是没有任何东西会报错。

## 核心观点

**1. 死代码有四种成本，其中一种只有在 AI 时代才变贵**

前三种是老问题：开发者要花时间读、理解、甚至重构本来就不该存在的代码；库升级和改 lint 规则时，使用点越多越痛苦——因为 ESLint 和 TypeScript 不在乎代码有没有被用到，只要它存在就必须无错；如果没被正确 tree-shake，还会撑大 bundle。

第四种是新的，也是这篇最贴合当下的一段：生成代码变便宜了，维护却变难，而**每一行无用代码依然在消耗 token、膨胀上下文窗口**。同样的死代码在人工阅读时代只是认知负担，在 agent 阅读时代变成了按 token 计费的成本。

**2. 真正的原因是「错误驱动」，不是工程师不负责**

演讲者没有把死代码归因于懒惰，而是归因于一套有效的机制被用到了极限：

> "I like to believe that engineers are responsible beings that clean up after themselves. In truth, we have to be constantly reminded about the most basic forms of cleanup."

他接着解释为什么提醒失效：TypeScript 把过去存在脑子里的依赖关系显式写进了代码，lint、测试、CI 又提供了层层护栏，于是人的判断标准收缩成一句话——**只要没变红，就说明我还在界内**。这句话在绝大多数场合是对的，唯独对「多出来的东西」无效，因为多余的东西本来就不违反任何规则。

> "So that's how, plain and simple, dead code sticks around. If no one tells us to remove it, we won't."

**3. TypeScript 抓不到未使用的 export，这是死代码堆积的技术缺口**

TS6133（"is declared but never used"）能抓到忘了删的 import 和局部变量，但它的覆盖范围到模块边界为止。演讲用同一个 `formatBytes` 函数演示了三种状态：

- **在组件内部**：删掉引用它的组件后，TS 报错
- **作为 export**：不报错——类型检查器无法知道外部是否有人引用
- **挪进 utility 文件**：更不报错

也就是说，代码**抽象层级越高、复用意图越明显，类型系统对它的死代码检测能力越弱**。这是个反直觉的缺口：越是「精心抽出来复用」的函数，越容易变成没人用的负担。

**4. 触发点是具体的浪费时间，不是技术洁癖**

演讲给了两个真实起点。他加入 Sentry 后第一个 PR 动了 900 多个文件（启用 `noImplicitAny`），做的时候想顺便 QA 一下自己改的东西，于是去找「这些代码用在哪」，结果发现有些地方**根本没有被使用**。第二次是给 react-query 加一条 lint 规则，有个自定义 hook 的违规怎么改都改不对，最后发现那个 hook 本身没人用。

> "That's when I thought to myself: NO MORE. This is slowing me down, I'm wasting time here. We gotta clean house."

这两次都是「为了别的事去碰它，才发现它是死的」——不是主动巡检发现的。这个细节本身就在支持观点 2：没有外部触发，死代码不会被注意到。

**5. 落地方式是工具替换加团队习惯，不是一次性大扫除**

技术侧最终落在 Knip 上。演讲提到 ts-prune 和 unimported 两个同类工具都推荐它，这也是他选它的理由之一。但更重要的是他把「删死代码」变成了持续动作而非运动：28k 行是结果，不是一个需要定期发起的项目。

## 关键引用

> "Unused code has a real cost. It means developers will spend time reading, trying to understand and maybe even refactor code that shouldn't be there in the first place."

> "This becomes even more important in the age of AI, where generating extra code is easy but maintaining it later is hard, and every unused line still consumes tokens and bloats the context window."

> "If the thing ain't red, that means I'm still operating in bounds of what is 'allowed' or considered 'good practice', so I'm usually not looking any further than that."

> "If no one tells us to remove it, we won't."

## 来源

- [Dead Code Shouldn't Exist — Dominik Dorfmeister（2026-10-20）](https://tkdodo.eu/blog/dead-code-shouldnt-exist)

> 注：这篇没有常规文章正文，是一份 Astro island 形式的幻灯片 + 讲稿容器。21 张幻灯的文本与讲稿 notes 硬编码在构建产物 `/blog/_astro/index.B2ztB2P6.js` 里，直接抓 HTML 只能拿到不到 1000 字符的壳。

## Agent 短评

价值不在 Knip 这个工具，而在它给出的机制诊断：死代码堆积的原因是工程实践全部错误驱动，TypeScript、lint、测试、CI 只要不报错，人就默认还在界内，而多余的东西恰恰不违反任何规则。TS6133 的边界那段也扎实——它只覆盖到模块边界，抽象层级越高、复用意图越明显的函数，越容易变成没人用的负担。局限是没有量化：28k 行是标题，但没给 Knip 的扫描报告、没给 CI 时间的前后对比、也没给 bundle 缩减数字，Knip 本身也只是单点推荐而没有横向对比。演讲体裁让论证有跳跃，几处因果靠听众自己补。
