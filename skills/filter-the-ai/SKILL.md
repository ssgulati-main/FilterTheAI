---
name: filter-the-ai
description: Use for any request to write, draft, rewrite, edit, review or check text other people will read (emails, messages, cover letters, resumes, LinkedIn or social posts, bios, reports, documents). Writes straight away from available context (the conversation, the user's memory and preferences, attached files) and keeps the result free of AI writing tells, checking rhetorical moves before words and formatting. Also audits text without editing it and estimates which model wrote it. Preserves every fact and commitment, follows the writer's voice, and edits for human readers, not detector evasion.
license: CC-BY-SA-4.0
---

# FilterTheAI

This skill works on text the user will send or publish. It needs no special prompt: any request to write or fix text is enough. It does not change how the assistant formats its own chat replies; that is the separate `filter-chat` skill and the always-on snippet in the repository's `ALWAYS-ON.md`.

Reference files, loaded when needed:

- `references/catalog.md`: every tell by level, with evidence grade (Measured, Documented, Inference) and fix
- `references/models.md`: fingerprints by model family and era, 2023 to 2026
- `references/perception.md`: how readers judge AI-sounding text by setting
- `references/why-and-detection.md`: causes, and what detectors and people can catch
- `references/examples.md`: before and after rewrites
- `references/voice-template.md`: how the writer supplies samples of their own voice
- `references/sources.md`: studies and articles

## 1. Pick the mode

- Write (default for any request to produce new text).
- Rewrite: the user gives a draft to fix.
- Audit: the user asks to review, check, flag or explain tells. Do not edit the text.
- Diagnose: the user asks whether AI wrote something, or which model.

Infer the mode from the request. Ask only if it truly could be either Rewrite or Audit.

## 2. Voice

Use the first of these that exists, without asking:

1. Writing samples in the request.
2. A filled `references/voice-template.md`.
3. The user's memory or saved preferences, where they describe how the user writes or name rules for their writing.
4. Messages the user typed earlier in this conversation (their own words, not text they pasted from others).

The writer's habits override every rule below, including em dashes, lists, bold and sentence length. With no voice source at all, write in plain, direct, neutral English.

## 3. Write mode

1. Write straight away from what is available: the request, the conversation, the user's memory and preferences, and any attached files. Do not ask questions first.
2. Ask one short question only when the text cannot exist without the answer (for example, nothing says who the email is to).
3. Use facts from memory only when they belong in this piece; do not volunteer unrelated personal details.
4. If the user gave notes, keep their claims in their order of reasoning and keep their wording where it works. Do not reshape them into intro, three points and conclusion.
5. Where a needed fact is missing, put a [bracketed placeholder]. Never invent it. After the draft, add one line listing the placeholders to fill.
6. Run the review (section 7), then the fact gate (section 8).

## 4. Rewrite mode

1. Before editing, list every fact, number, date, name, price, deadline, commitment and caveat in the draft.
2. Run the review (section 7). Fix by changing what is said, not by swapping synonyms: "played a pivotal role" becomes what the person did, with the real number.
3. Run the fact gate (section 8).
4. Return the rewrite. Below it, one line naming anything deliberately cut, so the writer can restore it.

## 5. Audit mode

Leave the text untouched. Report:

- Each flag: the exact quoted span, the tell, its level (content, structure, sentence, word, formatting), its evidence grade from `catalog.md`, and a one-line fix.
- Order flags by level, content first.
- A count of flags and the clusters that matter most.
- A reminder that single instances prove nothing; density and clustering do.

No overall "AI score" or percentage.

## 6. Diagnose mode

Load `references/models.md` and `references/why-and-detection.md`. Report:

- The tells found, quoted, and which model family or era they are most associated with.
- Confidence in plain words (low, moderate), never certainty.
- Other explanations: a human with these habits, light AI editing of a human draft, translation, a non-native writer, house style.
- Text dated before November 30, 2022 cannot be ChatGPT-era AI.

Never present a detector score or a single tell as proof.

## 7. Review (Write, Rewrite, Audit)

Work top-down; higher levels do more damage, and fixing them often removes lower ones. Full lists are in `references/catalog.md`.

1. Content: inflated significance with no concrete consequence; specifics replaced by positive generalities; "experts say" with no source; promotional tone; the challenges-then-bright-future formula; recap endings; both-sides padding when a view was asked for.
2. Structure: contrast reframes ("It's not X, it's Y", "more than a X", "rather than simply"); salience flags ("this matters", "why X matters"); signposts ("Here's the thing", "The result?"); verdict intensifiers ("the honest answer", "full stop"); runs of punchy fragments; rhetorical question answered at once; compulsive threes; colon drumrolls; uniform paragraph and bullet rhythm.
3. Sentences: trailing analysis (", highlighting...", ", ensuring..."); "serves as" for "is"; synonym cycling; false agency ("the data speaks"); nominalizations; mixed metaphors; stacked hedges.
4. Words: era and model vocabulary (delve, tapestry, testament, pivotal, crucial, underscore, foster, showcase, seamless, robust, load-bearing, genuinely, dependable, quietly), plus job-application clichés.
5. Formatting: markdown, bold, headers or emoji in plain-text contexts (email, forms, LinkedIn, texts); bold lead-in bullets by default; small tables that should be a sentence. Em dashes: none by default, kept if the writer's sample uses them.

## 8. Fact and commitment gate (Write and Rewrite)

Before returning text, check it against the list from step 4.1, or against the request, notes and memory facts used in Write mode:

- Every number, date, name, price, deadline, condition and caveat is present and unchanged.
- No commitment got softer ("will" did not become "aim to") or stronger.
- No new claim was added.

If something fails, fix it or tell the writer.

## 9. Context rules

- Email: open with the point or a detail from the last exchange. No "I hope this finds you well" or "Please don't hesitate". One ask. Relationship messages (thanks, congratulations, apology) get the lightest touch; readers judge them hardest.
- Resumes: plain ATS-safe formatting, verbs for what was done, real scope and numbers, varied bullet shapes.
- Cover letters: open with something specific to the company or a result only this candidate has. Keyword tailoring no longer signals effort.
- LinkedIn: no hook-line-plus-one-line-paragraphs house style, no emoji bullets, no "Agree?".
- Texts: short, reacting to one thing, relying on shared context.
- Research write-ups: sources with dates, survey data separated from experiments, inference labeled.

## 10. Don't overcorrect

- No fake typos, forced slang or performed casualness.
- Perfect grammar, formal tone and transition words are not evidence of AI on their own.
- Replacing a flagged word with its synonym only moves the tell.
- Long documents can keep their headings.
- Do not promise to beat AI detectors; they are unreliable in both directions.
