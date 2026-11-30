# 人生卡点问诊

把“我知道该做什么，却总是做不到”这类模糊困惑，收窄成一个可验证的问题。它不是心理诊断工具，也不急着给建议。

## 它解决什么

适合用于：拖延、长期项目推进困难、学习难以转化、反复换方向，以及职业、创作、健康、关系或金钱决策中的持续卡点。

核心目标不是解释一个人的人格或成长经历，而是找出：在什么条件下，哪个变量变化会让行为也变化。

不适合用于紧急安全风险、医疗或法律判断，或用户只想直接获得一个方案的场景。

## 工作原理

问诊最多进行 6 问，并始终一次只问一个问题：

1. 从“我懒”“我执行力差”等标签回到近期、可还原的事件。
2. 补全当时的选择：本来要做什么、实际做了什么、什么取代了原任务。
3. 找反例，避免把情境问题误判为人格问题。
4. 比较成功与失败场景，寻找会改变行为的变量。
5. 至少进行一次只改变一个变量的反事实测试。
6. 信息足够即停止，输出诊断报告，不为了凑题而继续追问。

报告严格区分四类信息：

- 已确认事实：可观察的事件、行为、时间与结果。
- 未验证假设：对原因的暂定解释，并写明可能推翻它的证据。
- 关键变量：当前最可能改变结论的一个条件。
- 新问题：下一步可由现实实验验证的问题。

只有用户确认“新问题”准确后，才进入处方阶段。处方只包含一个暂定机制和一个最小现实实验，不堆叠方法、书单或励志口号。

## 如何使用

将 `SKILL.md` 和 `agents/openai.yaml` 安装到 Codex Skills 目录后，直接说：

```text
请用人生卡点问诊帮我分析。不要先给建议，一次只问一个问题。
我现在的困扰是：[一句话描述]。
最近一次具体发生在：[时间]；我本来要做[任务]，实际做了[行为]，结果是[结果]。
```

回答时优先给事实，不必急着解释原因。每次只处理一个卡点；例如先研究“为什么重要却不行动”，不要同时把学习、家庭、金钱和职业方向混在一轮问诊里。

## 交付物

默认交付文字诊断报告，包含原问题、真正问题、已确认事实、未验证假设、关键变量和新问题。你确认新问题后，问诊会给出一个最小、可验证的现实实验。

需要打印时，可以要求生成其中一张或两张竖版 A4 图片。

- **核心诊断**在文字报告完成后可生成，呈现已确认事实和明确标注的假设。
- **验证处方**在你确认问题、实验方案完成后可生成，呈现实验的最小动作、记录项和结果判断。

图片报告必须使用本次问诊证据，不添加未经验证的动机、病因或人格判断。

## 安装

复制以下结构到本机 Codex Skills 目录：

```text
life-blocker-diagnosis/
├── SKILL.md
└── agents/
    └── openai.yaml
```

重启或刷新 Codex 后，可使用 `$life-blocker-diagnosis`，或直接说“请用人生卡点问诊”。

## 隐私

本仓库只包含通用方法、匿名化示例与配置文件；不包含个人对话原文、身份信息、本机路径或任何私人案例资料。

## English

### Get Unstuck — Turn a Recurring Block into a Testable Question

If you keep putting off a task or getting stuck at the same step, this skill helps you figure out what to test. It asks up to six Socratic questions, one at a time, to compare a recent setback with a time you made progress. You get a concise written report that separates observations from hypotheses. Once you confirm the question, it proposes one small real-world experiment.

**Example input**

> I keep putting off my newsletter draft. Last Friday I spent my writing hour tweaking the layout and ended the session without a draft. The week before, I finished a draft of the same target length in an hour after promising a colleague they could read it.

**Example text report after follow-up questions**

- **Original concern** — I keep putting off newsletter drafts.
- **Refined problem** — I switched to layout work during a planned writing session, though I have finished a comparable draft on time.
- **Observations** — Both drafts had a one-hour writing slot and the same length target. Only the earlier draft had a reader expecting it.
- **Unverified hypothesis** — Telling a colleague they can read the draft may make on-time completion more likely. Similar completion rates with and without that commitment would weaken the hypothesis.
- **Key variable** — Whether I commit to sharing the draft before I start writing.
- **Question to test** — With the same writing time, scope and deadline, am I more likely to finish if I tell a colleague they can read the draft?

> Is this the question you want to test?
