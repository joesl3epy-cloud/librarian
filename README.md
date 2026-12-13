# Librarian

**The right book for the right reader, for the right reason.**

**Jolyon · v1.0.0 · AI-assisted development** · [Portfolio](https://github.com/joesl3epy-cloud)

Librarian is an [Agent Skill](https://agentskills.io/specification) for choosing a first book in an unfamiliar field of the humanities or social sciences. It maps the field, compares books for the same reading goal, verifies editions and translations, and helps plan a first reading.

## Install

1. Download [Librarian-v1.0.0.zip](https://github.com/joesl3epy-cloud/librarian/releases/download/v1.0.0/Librarian-v1.0.0.zip) from the [v1.0.0 release](https://github.com/joesl3epy-cloud/librarian/releases/tag/v1.0.0).
2. Extract it into your workspace's skill directory. The ZIP already contains the `librarian/` folder. When upgrading, replace the existing Librarian folder in your chosen location with the extracted folder. Keep a single active copy to avoid selecting an older version.
3. Open a new session in that workspace and invoke the skill.

| Client | Entry file relative to the workspace root | Invocation |
| --- | --- | --- |
| Codex | `.agents/skills/librarian/SKILL.md` | Mention `$librarian` in your prompt. |
| DeepSeek Harness | `.dsh/skills/librarian/SKILL.md` or `.agents/skills/librarian/SKILL.md` | Ask the agent to load the `librarian` skill by name. |

Use `.agents/skills/` for a workspace shared by both clients. Keep `references/` and `assets/` beside [SKILL.md](SKILL.md). If you want to verify the download, compare its SHA-256 with the checksum asset on the release page.

See the [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) and [DeepSeek Harness skill discovery](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/skills).

## Try it

> I know no economics and want to understand how supply and demand affect prices. I already own Mankiw's 10th-edition microeconomics volume and have two hours a week. Where should I start?

The volume you already own is a provisional candidate. Use its table of contents to locate the section on supply and demand and confirm it in your copy. Count the pages and time a short sample to estimate what fits in two hours. Confirming the contents, suitability, and evidence for a recommendation may require further checks.

You can also ask:

- “How is art history organised, and which part would help me understand museum collections?”
- “In Detailed mode, compare these two introductions for someone with no background in the subject.”
- “Which translation should I use? Check the edition and whether it is abridged.”

Quick is the default. Ask for Detailed when you want to see more of the evidence and trade-offs. You can switch among Chinese, English, and bilingual output at any point.

## How it works

Librarian checks book identity, contents, academic quality, fit for your goal, and reasonable alternatives. It distinguishes verified facts, bounded inferences, and open questions. A recommendation stays provisional when a decision-critical claim lacks evidence. Difficulty describes the book and its prerequisites.

The scope includes art history, art theory, and psychology as a field of study. Interdisciplinary questions are handled according to the reading goal. Studio practice and clinical training are outside the scope. Catalogue and file access depend on the host. Without external access, Librarian uses the available material and states what remains unverified. The skill does not find or distribute e-books.

Read more about [scope](references/topic-mapping.md), [classification and difficulty](references/reading-levels.md), [evidence and recommendation status](references/evidence-and-decisions.md), [editions](references/editions.md), [reading time](references/reading-time.md), and [output and language](references/output-and-language.md). See [CHANGELOG.md](CHANGELOG.md) for release changes.

## Project contribution

Jolyon defined the reading problem, product scope, recommendation principles, and acceptance criteria, working with AI assistants on design, implementation, and review. This is an AI-assisted product practice, not a claim of independently handwritten code or measured commercial impact.

## 中文简介

Librarian 帮你进入一个陌生的人文社科领域。它可以梳理学科范围，结合你的目标比较首读书，核对版次和译本，再按需给出试读与时间建议。默认快速模式，可随时切换精细模式和中英双语。证据不足时会说明哪些问题仍待核验。

从上方 Release 下载 ZIP，将 `librarian/` 解压到项目的 `.agents/skills/`。DeepSeek Harness 也可使用 `.dsh/skills/`。在新会话中调用技能，例如「我想从零了解西方艺术史，帮我确认范围，再推荐第一本书」。
