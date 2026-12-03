# FilterTheAI

Install it, paste one snippet into your preferences, and keep using Claude as usual. Every email, post or document it writes comes out sounding like you, and its replies stop sounding like a chatbot. No special prompts.

The repo has two agent skills and a snippet. `filter-the-ai` writes, rewrites, audits and diagnoses text so it reads like a specific person wrote it. `filter-chat` (optional) shapes the assistant's own replies. `ALWAYS-ON.md` makes both apply to every conversation.

Most humanizer skills hand the model one list of patterns to delete. FilterTheAI also explains why text reads as machine-made, which model family produced it, and what the reader on the other end (a recruiter, a coworker, a LinkedIn feed) will conclude.

## What makes it different

- It checks moves before words. In one hand-labeled eval, a list of famous Claude phrases caught 9 of 153 real tells; the rest were rhetorical moves with varied wording, such as contrast reframes, salience flags, signposts and verdict intensifiers.
- It knows the models. Fingerprints cover ChatGPT (GPT-4 through GPT-6 Astra), Claude (3.5 through Opus 5.5), Gemini and others, including which old tells have faded. Em dashes, for example, now show up less in frontier-model output than in human writing.
- It knows the reader. Job applications, workplace email, LinkedIn, texts and research write-ups each get their own rules, based on studies of how people judge AI-written text in those settings.
- It writes straight away from what Claude already knows. It uses the conversation, your memory and saved preferences, and attached files, and marks any fact it doesn't have as a [placeholder] instead of inventing one.
- It picks up your voice on its own, from your memory, preferences and earlier messages. Your habits override every style rule, including em dashes.
- It never changes your facts. A final gate checks that every number, date, caveat and commitment survived the edit, unsoftened.
- It audits without touching. Audit mode quotes each flagged span with its evidence grade; Diagnose mode names the likely model family with hedged confidence and alternative explanations.
- The assistant's own habits are a separate, opt-in skill. `filter-chat` handles sycophantic openers, reflexive agreement, teaser endings and overconfident wording, so installing the writing skill doesn't change formatting in your coding or research chats.
- Every claim is graded Measured, Documented or Inference, with sources linked.
- It warns against overcorrecting, listing what is not a reliable tell (perfect grammar, formal tone, a single em dash) so you don't trade one tell for another.

## What it is not

It is not a detector-evasion tool. AI detectors are unreliable in both directions: OpenAI withdrew its own classifier after it caught only 26% of AI text, and popular detectors flagged most essays by non-native English writers as AI. FilterTheAI edits for human readers.

## What's inside

- `skills/filter-the-ai/SKILL.md`: modes, review procedure, fact gate (loads with the skill)
- `skills/filter-the-ai/references/catalog.md`: every tell by level, with evidence grade and fix
- `skills/filter-the-ai/references/models.md`: fingerprints by model family and era
- `skills/filter-the-ai/references/perception.md`: how readers judge AI text in hiring, email, LinkedIn and texting
- `skills/filter-the-ai/references/why-and-detection.md`: why models write this way, and what detectors and people can catch
- `skills/filter-the-ai/references/examples.md`: before and after rewrites
- `skills/filter-the-ai/references/voice-template.md`: where you paste samples of your own writing
- `skills/filter-chat/SKILL.md`: conversation rules for the assistant (opt-in)
- `ALWAYS-ON.md`: the snippet that applies FilterTheAI to every conversation
- `evals/`: blind evaluation protocol, test briefs and scoring sheet

## Install

**Any agent that supports the skills CLI (Claude Code, Codex, Cursor and others)**

```bash
npx skills add https://github.com/ssgulati-main/FilterTheAI --skill filter-the-ai
npx skills add https://github.com/ssgulati-main/FilterTheAI --skill filter-chat   # optional
```

**Claude Code, manually**

```bash
git clone https://github.com/ssgulati-main/FilterTheAI.git
cp -r FilterTheAI/skills/filter-the-ai ~/.claude/skills/
cp -r FilterTheAI/skills/filter-chat ~/.claude/skills/   # optional
```

**Claude apps (web and desktop)**

Download `filter-the-ai.zip` (and optionally `filter-chat.zip`) from the latest release and upload each as a custom skill in Claude's settings.

**Then make it always on**

A skill only loads when Claude decides a request matches it. Paste the block from [`ALWAYS-ON.md`](ALWAYS-ON.md) once into your personal preferences (Claude apps), `CLAUDE.md` (Claude Code) or `AGENTS.md` (Codex and others). After that, every reply follows the rules and every writing task uses the skill.

## Use

Ask for writing the way you normally would ("reply to this recruiter", "turn these notes into a LinkedIn post", "tighten my cover letter"). Nothing else is needed.

To ask for a specific mode:

```
/filter-the-ai audit: [paste text]       flags tells with quotes and evidence grades, no edits
/filter-the-ai diagnose: [paste text]    likely model family, with hedged confidence
```

What it can't do: invent specifics it doesn't have. Ask for "a cover letter" with no details and nothing in memory, and you get a clean letter with the gaps marked, not a personal one. The more Claude knows about you, the better the output.

## Status and roadmap

v1.2.0 (December 2026). Results are not in yet. The blind evaluation is defined in `evals/PROTOCOL.md`: 12 briefs, three conditions (plain model, `blader/humanizer`, FilterTheAI), scored on reader preference, meaning drift and structural tells per 1,000 words. All outputs and scores will be published in `evals/`.

Planned:

- Updates after each major model release, since model-specific tells shift every few months
- More before/after examples by context

Issues and pull requests with new tells are welcome. Please include a source, or mark the tell as Inference.

## License and attribution

The skills and reference files are licensed under [CC BY-SA 4.0](LICENSE). Any scripts added later will be MIT-licensed separately, since Creative Commons licenses are not meant for software.

The catalog adapts and extends material from Wikipedia's "Signs of AI writing" guide, maintained by WikiProject AI Cleanup and licensed CC BY-SA 4.0. Other research is credited in [`skills/filter-the-ai/references/sources.md`](skills/filter-the-ai/references/sources.md).

Maintained by Sukhjeet Gulati.
