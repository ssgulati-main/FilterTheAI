---
name: filter-the-ai
description: Use when writing, rewriting, auditing or diagnosing prose meant to read as written by a person (emails, cover letters, resumes, LinkedIn posts, messages, reports). Four modes - Write from the writer's own notes, Rewrite a draft, Audit (flag tells without editing), Diagnose (likely model family, hedged). Checks rhetorical moves before words, preserves every fact and commitment, follows the writer's voice sample, and draws on an evidence-graded, model-aware catalog. Edits for human readers, not detector evasion. Does not change the assistant's chat formatting.
license: CC-BY-SA-4.0
---

# FilterTheAI

This skill works on text the user will send or publish. It does not change how the assistant formats its own chat replies; that is the separate `filter-chat` skill.

Reference files, loaded when needed:

- `references/catalog.md`: every tell by level, with evidence grade (Measured, Documented, Inference) and fix
- `references/models.md`: fingerprints by model family and era, 2023 to 2026
- `references/perception.md`: how readers judge AI-sounding text by setting
- `references/why-and-detection.md`: causes, and what detectors and people can catch
- `references/examples.md`: before and after rewrites
- `references/voice-template.md`: how the writer supplies samples of their own voice
- `references/sources.md`: studies and articles

## 1. Pick the mode

- Write: the user wants new text.
- Rewrite: the user gives a draft to fix.
- Audit: the user asks to review, check, flag or explain tells. Do not edit the text.
- Diagnose: the user asks whether AI wrote something, or which model.

If the request fits more than one, ask which.

## 2. Voice comes first

If the writer has given samples of their own writing (pasted, or a filled `voice-template.md`), their habits override every rule below, including em dashes, lists, bold and sentence length. If the text will go out under their name and there is no sample, ask for two or three real messages they sent.

## 3. Write mode: notes first

1. Ask for raw material before drafting: a brain dump, bullet notes or voice-memo transcript with the facts, numbers, opinions, the reader and the ask. Do not write from a one-line prompt; generic filler is the main source of tells.
2. Keep the writer's claims in their own order of reasoning. Do not reshape them into intro, three points and conclusion.
3. Keep their wording where it works. Add only what connects it.
4. If a needed fact is missing, leave a [bracketed placeholder]. Never invent it.
5. Run the review (section 7), then the fact gate (section 8).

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

Before returning text, check it against the list from step 4.1 or the notes from step 3.1:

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
