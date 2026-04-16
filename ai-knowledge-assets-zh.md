# 用 AI 从零生成一份设计文档——以及我从中学到的一件事

---

## 一、我是怎么做的

最近我有一个任务：为我们系统的某个新功能写一份设计文档。

以前这种事情要花我半天——翻 codebase、查内部文档、整理思路、写草稿、反复改。这次我决定换一种方式。

我先问 AI：*"我现在要做这件事，你觉得我应该怎么设计一个 skill 来帮我？"* AI 给了我一套建议。我根据这个建议，做了一个专门的 skill——它会启动多个 sub-agent 并行工作，有的负责在我们的 codebase 里搜索相关实现，有的负责查询我们内部的 knowledge base，最后由一个 orchestrator 把所有结果汇总，输出结构化的设计文档。

然后我用这个 skill，一步一步生成了最终的文档。

*[这里可以补充你的具体截图或输出片段]*

---

## 二、这背后是什么

表面上看，我只是用了一个 skill。

但这个 skill 能 work，是因为它背后有东西：我们项目积累下来的文档——为什么这个系统和普通系统不一样，哪些历史决策影响了我们今天的设计，哪些地方是坑……这些都被写进了 markdown 文件，作为 context 嵌入进去。

这些文档和这个 skill，加在一起，就是我们项目的 **knowledge assets**。

---

## 三、AI 不只是 Intern

我们组里很多人用 AI 的方式是这样的：遇到问题，打开对话框，说清楚需求，拿到输出，关掉窗口。下次遇到同类问题，重新开始。

这种用法没有错，但它把 AI 当成了一次性工具。

Intern 有个特点：**你培养它，它会成长。**

你写的每一份项目文档、打磨出来的每一个 skill，都是在给你的 AI 注入你们系统的知识。这些 knowledge assets 积累得越多、越精准，你的 AI 给出的输出就越贴近你们的实际情况——它会从一个什么都不懂的 intern，慢慢成长为懂你系统的 senior engineer，再到能参与架构讨论的 staff/architect。

这不是夸张。YC CEO Garry Tan 打造了一套专属于自己工作方式的 skill 系统（他叫它 gstack），60 天写了 60 万行生产代码，同时全职运营 YC。他的结论和我的一样：不是 AI 本身变强了，是他建立了一套**专属于他的 knowledge assets**。Andrej Karpathy 也在做同样的事——他用 AI 把自己的原始资料持续编译成结构化知识库，他的原话是：*"the wiki is a persistent, compounding artifact。"*

值得注意的是：积累不等于堆砌。skill 文件写得又长又乱，反而会让 AI 变笨（这在社区里有个专有名词叫 context rot）。真正有用的是**精心打磨、持续维护**的 knowledge assets，而不是什么都往里塞。

---

## 鲤鱼王的比喻

你的 AI 一开始是鲤鱼王——没有 context，不懂你的系统，给出的回答似是而非。

很多人在这个阶段放弃，觉得 AI 没用。

但如果你愿意培养它，它会进化成暴鲤龙。你把几只不同方向上、各自进化到最终形态的宝可梦组成一支精英队伍——它们各有所长，协同作战——这才是拿联盟冠军的方式。

---

## 四、What's Coming Next

这是我想持续分享的系列。下一篇，我打算聊：

**Specification-Driven Development（规格驱动开发）**——先写规格文档，让 AI 根据文档生成代码，而不是凭感觉让 AI 写。同样会结合具体案例来讲。

后续还在规划的方向：
- **团队 Context 工程**：怎么给团队 codebase 建共享的 context 体系，让所有人用 AI 都有好的起点
- **Team Skill Library**：把团队里最好的 AI workflow 标准化成可复用的共享资产

如果你对这些话题感兴趣，欢迎留言告诉我——你的反馈会影响我接下来分享的优先级。

---

## 参考资料

- Garry Tan gstack：[TechCrunch 报道](https://techcrunch.com/2026/03/17/why-garry-tans-claude-code-setup-has-gotten-so-much-love-and-hate/)
- Andrej Karpathy LLM Knowledge Base：[原推](https://x.com/karpathy/status/2039805659525644595) · [GitHub Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- Simon Willison，Agentic Engineering Patterns：[原文](https://simonw.substack.com/p/agentic-engineering-patterns)
- Anthropic Engineering，Context Engineering：[原文](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
