# Librarian

**Find the right first book.**

Librarian is an [Agent Skill](https://agentskills.io/specification) for adults entering a field from scratch. It looks for a serious book that a reader with general university-level reading ability can use without subject prerequisites. The goal is to understand the field's main questions, basic concepts, and branches before deciding where to go deeper.

## Use it

Download and extract the release ZIP into the shared user skills directory so the entry point is `~/.agents/skills/librarian/SKILL.md`. With default discovery paths, Codex and DeepSeek Harness can load the same folder. For a shared workspace, use `.agents/skills/librarian/` at its root. DeepSeek Harness can also use its own `.dsh/skills/librarian/` directory. Use one copy per scope to avoid a stale copy taking precedence.

| Client | How to use |
| --- | --- |
| Codex | Choose `$librarian` in a prompt, or ask a matching reading question and let Codex select the skill. |
| DeepSeek Harness | Use `/librarian` in a client with skill commands, or ask the agent to load the `librarian` skill by name. |

See the [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) and [DeepSeek Harness skill discovery](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/skills). You can also follow [SKILL.md](SKILL.md) directly as a Markdown guide.

> I want to understand how prices change when supply or demand changes. I have Mankiw's 10th-edition microeconomics volume, know no economics, and have two hours a week. What should I read first?

A good first plan uses the existing book. Start with Chapter 4 of the microeconomics volume. If the graphs get in the way, use the relevant background in Chapter 2. After reading, explain with one example how a shift in supply or demand affects equilibrium. Estimate the hours after checking the assigned pages and timing a representative sample. The publisher lists both chapters in the specific volume. [Publisher's contents](https://detail.youzan.com/show/goods?alias=3epbujlr2x8anvg&from_source=gbox_seo)

## Method

1. [Confirm the reading scope](references/topic-mapping.md). For example, buying a book on sexual psychology may be the first attempt to learn about human sexuality as a whole. A request about human sexuality may instead mean a specific interest in desire and attraction. Ask one focused question when the choice would change the first book, then wait for the answer.
2. [Recommend books by L1–L4 reading function](references/reading-levels.md) within that scope. Start with a serious L1 introduction by default and use the [reading time guide](references/reading-time.md) to budget the assigned sections. When asked which book fits best, compare credible alternatives with the same coverage goal.
3. [Verify the edition](references/editions.md) after the reader chooses a work. Check that the volume, translation, or selection covers what they intend to read. Report content currency separately from the translation or reprint date.

Optional templates: [book note](assets/book-note.md) and [edition check](assets/edition-check.md).

### 中文简介

Librarian 帮已经具备一般大学阅读能力、但没有该领域先修背景的读者，找到第一本能建立领域脉络的严肃入门书。它先校准你想了解的范围，再按 L1–L4 推荐读物和首读章节，最后核对选中的书该读哪个版本。支持 Agent Skills 的客户端可加载 `SKILL.md`，也可以直接按这些 Markdown 文档使用。
