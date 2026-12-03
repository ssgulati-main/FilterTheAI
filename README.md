# FilterTheAI

An agent skill that makes AI-assisted writing read like a specific person wrote it, and makes your assistant's own replies stop sounding like a chatbot.

Most humanizer skills hand the model one list of patterns to delete. FilterTheAI also explains why text reads as machine-made, which model family produced it, and what the reader on the other end (a recruiter, a coworker, a LinkedIn feed) will conclude.

## What makes it different

- It checks moves before words. In one hand-labeled eval, a list of famous Claude phrases caught 9 of 153 real tells; the rest were rhetorical moves with varied wording, such as contrast reframes, salience flags, signposts and verdict intensifiers.
- It knows the models. Fingerprints cover ChatGPT (GPT-4 through GPT-6 Astra), Claude (3.5 through Opus 5.5), Gemini and others, including which old tells have faded. Em dashes, for example, now show up less in frontier-model output than in human writing.
- It knows the reader. Job applications, workplace email, LinkedIn, texts and research write-ups each get their own rules, based on studies of how people judge AI-written text in those settings.
- It fixes the assistant too. Sycophantic openers, reflexive agreement, teaser endings ("If you want, I can..."), apology loops and overconfident wording are covered, so it applies to chat replies as well as drafts.
- Every claim is graded Measured, Documented or Inference, with sources linked.
- It warns against overcorrecting, listing what is not a reliable tell (perfect grammar, formal tone, a single em dash) so you don't trade one tell for another.

## What it is not

It is not a detector-evasion tool. AI detectors are unreliable in both directions: OpenAI withdrew its own classifier after it caught only 26% of AI text, and popular detectors flagged most essays by non-native English writers as AI. FilterTheAI edits for human readers.

## What's inside

- `filter-the-ai/SKILL.md`: the procedure and condensed checklist (loads with the skill)
- `references/catalog.md`: every tell by level, with evidence grade and fix
- `references/models.md`: fingerprints by model family and era
- `references/perception.md`: how readers judge AI text in hiring, email, LinkedIn and texting
- `references/why-and-detection.md`: why models write this way, and what detectors and people can catch
- `references/examples.md`: before and after rewrites for email, cover letters, resumes, LinkedIn and chat
- `references/sources.md`: the studies and articles, with links

## Install

**Claude Code**

```bash
git clone https://github.com/<your-username>/FilterTheAI.git
cp -r FilterTheAI/filter-the-ai ~/.claude/skills/
```

**Any agent that supports the skills CLI**

```bash
npx skills add https://github.com/<your-username>/FilterTheAI --skill filter-the-ai
```

**Claude apps (web and desktop)**

Download `filter-the-ai.zip` from the latest release and upload it as a custom skill in Claude's settings.

## Use

The skill loads on its own for writing and editing tasks. You can also call it directly:

```
/filter-the-ai Rewrite this cover letter so it reads like me: [paste]
/filter-the-ai Review this LinkedIn post for AI tells and explain each one.
/filter-the-ai Which model probably wrote this, and what gives it away? [paste]
```

Best results come from giving it a sample of your own writing to match.

## Status and roadmap

v1.0.0 (December 2026). Not yet benchmarked. Planned:

- A blind reader test comparing original AI drafts with FilterTheAI rewrites, published in this repo
- Updates after each major model release, since model-specific tells shift every few months
- More before/after examples by context

Issues and pull requests with new tells are welcome. Please include a source, or mark the tell as Inference.

## License and attribution

Licensed under [CC BY-SA 4.0](LICENSE).

The catalog adapts and extends material from Wikipedia's "Signs of AI writing" guide, maintained by WikiProject AI Cleanup and licensed CC BY-SA 4.0. Other research is credited in [`filter-the-ai/references/sources.md`](filter-the-ai/references/sources.md).

Maintained by Sukhjeet Gulati.
