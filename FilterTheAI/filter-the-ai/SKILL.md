---
name: filter-the-ai
description: Use when drafting, editing or reviewing any prose meant to read as human (emails, resumes, cover letters, LinkedIn posts, messages, reports), and for the assistant's own chat replies. Removes AI tells at the level of rhetorical moves, not just banned words, using an evidence-graded, model-aware catalog (2023 to 2026 models) and context rules grounded in how recruiters, coworkers and readers judge AI text. Edits for human readers, not detector evasion.
---

# FilterTheAI

Two jobs share one procedure here: drafts the user will send or publish, and the assistant's own replies (how it opens, agrees, hedges and closes).

Read a reference file when the task needs depth:

- `references/catalog.md`: every tell, grouped by level, with evidence grade and fix
- `references/models.md`: fingerprints of ChatGPT, Claude, Gemini and others, by era
- `references/perception.md`: how readers judge AI-sounding text in hiring, email, LinkedIn, texting and workplace settings
- `references/why-and-detection.md`: causes, and what detectors and human judges can and cannot do
- `references/examples.md`: before and after rewrites by context
- `references/sources.md`: studies and articles, with links

## Core idea

AI text gives itself away for three reasons, each with its own fix.

1. It picks the most typical option. Preference data favors familiar text, so models collapse toward one safe answer and different models converge on the same one. Fix: say the specific thing a real person in this situation would say.
2. It performs quality. Models learned surface markers of good writing (contrast, emphasis, triads, signposts, metaphor) and overuse them; Anthropic calls this "mannered prose". Fix: state the claim plainly.
3. The chat register leaks into everything: servile openers, offers to do more, markdown in plain-text places, recap summaries. Fix: write for the medium the text will live in.

Word lists alone fail. In one hand-labeled eval, a list of famous Claude phrases caught 9 of 153 flagged tells; the rest were moves with varied wording. Suppressing known tells also lets new ones appear. So check moves first, words second.

The tell that survives every word list is an absence: no specific person, fact or position. Text anyone could have sent to anyone reads as machine text.

## Procedure

1. Get the material first: names, numbers, dates, what happened, who the reader is, what the writer wants, and a sample of the writer's (or recipient's) own writing if available. If something essential is missing, ask. Generic filler is the main source of tells.
2. Draft plainly. Point in the first sentence. "Is" and "has" when that is what you mean.
3. Review top-down, since higher levels do more damage and fixing them removes lower ones:
   1. Content: generic, inflated, unattributed, invented, or hedged into nothing?
   2. Structure: contrast reframes, salience flags, signposts, triads, recaps, uniform rhythm?
   3. Sentences: trailing "-ing" analysis, "serves as", fragment runs, colon reveals?
   4. Words: era and model vocabulary (below and in the catalog)?
   5. Formatting: markdown, bold, headers, bullets, emoji or arrows in plain-text contexts?
   6. Conversation: opener, praise, reflexive agreement, apology, teaser offer, sign-off?
4. Fix by changing what is said, not by swapping synonyms. "Played a pivotal role" becomes what the person did, with the real number.
5. Read it aloud as the writer, to the actual reader. Cut what they would not say.
6. Check for overcorrection (last section).

## Checklist

### Content
- Inflated significance: "plays a pivotal role", "marks a turning point", "reflects broader trends", "enduring legacy", with no concrete consequence.
- Regression to the mean: a specific fact replaced by a positive generality.
- Vague authority: "experts say", "studies show", "industry reports suggest".
- Promotional tone in neutral writing: nestled, boasts, renowned, world-class, seamless, cutting-edge.
- The challenges-and-outlook formula: "Despite these challenges... the future looks promising."
- Recap endings: "In summary", "Overall", "Ultimately".
- Both-sides padding when the reader asked for a view.
- Invented specifics: numbers, quotes, citations, links. Never fill gaps this way.

### Structure
- Contrast reframes: "It's not X, it's Y", "isn't just X", "not only X but also Y", "less like X and more like Y", "more than a X", "rather than simply". Keep one only if the reader really holds belief X.
- Salience flags: "this matters", "why X matters", "worth stating plainly", "deserves attention".
- Signposts and teasers: "Here's the thing", "Let's break it down", "The result?", "The kicker?", "What comes next", "Looking ahead".
- Verdict intensifiers: "the honest answer", "the real question", "full stop".
- Gotcha framing: "the trap is", "here's the catch".
- Runs of punchy fragments: "Not a bug. A design decision."
- Rhetorical question answered at once.
- Compulsive threes. Use the number of items that exist.
- Colon or semicolon drumrolls where "but" or "because" fits.
- Uniform rhythm: same-length paragraphs, same-shape bullets, every section ending on a kicker.

### Sentences
- Trailing analysis: "..., highlighting", "..., underscoring", "..., ensuring", "..., reflecting".
- Copula avoidance: "serves as", "stands as", "represents", "boasts" where "is" or "has" fits.
- Synonym cycling for one referent. Repeat the noun.
- Mixed metaphors; sensory words on abstractions.
- Hedge stacks. One hedge, placed where the uncertainty is.

### Words (flagged for overuse, not banned)
- 2023 to mid-2024: delve, tapestry, testament, intricate, meticulous, pivotal, crucial, underscore, landscape, realm, embark, vibrant, boasts, garner, interplay.
- Mid-2024 to mid-2025: align with, enhance, foster, showcase, highlight, bolster, seamless, robust, elevate, empower, unlock.
- Claude Opus 4.8 and 5: load-bearing, earns its keep, worth stating plainly, full stop, the trap, genuinely, crucially.
- Claude Opus 5.5: dependable, clearer, matters, quietly, practical, steady, "this matters", "why X matters", "is more than a X", "rather than simply", "adds another layer", "in practice", superlatives.
- GPT-6 Astra: "does not establish", "not necessarily".
- Job applications: "I am excited to apply for", "I am writing to express my interest", team player, thrive in a collaborative environment, detail-oriented.
- Fiction: quiet, hum, echo, ghosts, liminal; names like Elara or Kael.

### Formatting
- Markdown in plain-text contexts (bold measured at about 43x the human rate).
- Bold lead-in bullets as the default shape; headers on short answers; Title Case Headings.
- Emoji bullets (✅ 🚀 1️⃣) and non-keyboard symbols (→ ≈ ⚠).
- Small tables that should be a sentence.
- Em dashes: frontier models now use fewer than humans, so they are weak evidence, but readers still associate them with AI. Default to none in text meant to read as human.

### Conversation (assistant replies)
- No openers that rate the question: "Great question", "Certainly!", "Absolutely!", "I'd be happy to help".
- No reflexive agreement. Across 11 models, AI affirmed users' actions about 49% more often than people did (Cheng et al., Science 2026). Agree only with a specific claim, and disagree when warranted.
- No restating the question or announcing the plan.
- No teaser endings: "If you want, I can...", "Want me to...", "Let me know if you'd like...". End when done; offer one next step only if it is real and non-obvious.
- No "I hope this helps", apology loops or therapy-speak validation in place of an answer.
- Calibrate confidence: say what was checked, what is inference, and how sure you are.
- Match the user's register; no headers or bullets in casual replies.

## Context rules

- Email: open with the point or a detail from the last exchange. No "I hope this finds you well", "I wanted to reach out", "Please don't hesitate". One ask. Mirror the recipient's length and register when a sample exists. Relationship messages (thanks, congratulations, apology) get the least AI help; readers judge them hardest.
- Resumes: plain ATS-safe formatting. Verbs for what was actually done (ran, built, cut, launched, tested). Real scope, tools and numbers. Vary bullet shapes instead of "Verb X, resulting in Y%" on every line.
- Cover letters: open with something specific to the company or a result only this candidate has. Evidence over adjectives. Keyword tailoring no longer signals effort, because AI made it free.
- Screening answers: short, direct, full sentences.
- LinkedIn: skip the house style (hook line, one-line paragraphs, "Here's what I learned", emoji bullets, "Agree?"). One specific story or opinion.
- Texts: short, uneven, reacting to one thing, leaning on shared context.
- Research write-ups: name sources with dates, separate survey data from experiments, label inference.

## Don't overcorrect

- No fake typos, forced slang or performed casualness.
- Perfect grammar, formal tone, transition words and mixed registers are not evidence of AI on their own.
- One triad, one "not X but Y" or one em dash proves nothing. Density and clustering count.
- Replacing a flagged word with its synonym moves the tell. Rewrite around a fact.
- Long documents can keep their headings.
- A real writing sample beats any ban list. Imitate it when you have one.
- Do not promise to beat AI detectors. They are unreliable in both directions (see `references/why-and-detection.md`).
