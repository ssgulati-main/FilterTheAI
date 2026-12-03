# Changelog

## 1.2.0 (December 2026)

- Works with no special prompting: Write mode now drafts straight away from the conversation, the user's memory and preferences, and attached files, asking a question only when the text can't exist without the answer. Missing facts become [placeholders].
- Voice is picked up automatically from samples, memory, saved preferences or the user's earlier messages; the voice template is now optional.
- Broader trigger description so the skill loads for any writing or editing request.
- Added `ALWAYS-ON.md`, a snippet for personal preferences, CLAUDE.md or AGENTS.md that applies FilterTheAI to every conversation.
- Eval protocol now tests the skill with the always-on snippet and no extra prompting.

## 1.1.0 (December 2026)

- Moved to the standard `skills/` layout with two skills: `filter-the-ai` (writing) and `filter-chat` (assistant conversation habits, opt-in), so the writing skill no longer changes chat formatting.
- `filter-the-ai`: added Write, Rewrite, Audit and Diagnose modes; notes-first drafting that keeps the writer's order of reasoning; a fact and commitment gate; writer samples now override every style rule, including em dashes.
- Added `references/voice-template.md`.
- Catalog: added false agency and nominalizations / flat punctuation.
- Added `license` to skill frontmatter.
- Added `evals/` with a blind evaluation protocol, 12 test briefs and a scoring sheet.
- Fixed a first-person heading in `examples.md` and removed a self-reference in `models.md`.

## 1.0.0 (December 2026)

- First release.
