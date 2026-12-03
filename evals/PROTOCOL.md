# Blind evaluation protocol (v1)

Goal: test whether FilterTheAI produces text people would rather send, without changing the facts, compared with a plain model and with another popular skill.

## Setup

- Briefs: the 12 in `briefs.md` (3 each: interview follow-up email, cover letter opening, LinkedIn post, short analytical summary). Every brief is messy raw notes with fixed facts, numbers and opinions, so the test measures prose and restraint, not invention.
- Model: one frontier model, same settings for every run. Record the model name and date.
- Conditions (36 outputs total):
  - A: the model with only the brief and "Write this."
  - B: the same, with `blader/humanizer` installed and invoked.
  - C: the same, with `filter-the-ai` installed and the `ALWAYS-ON.md` snippet in place, no extra prompting.
- Save every output unedited in `outputs/<brief-id>-<A|B|C>.md`.

## Scoring

1. Human preference. Strip labels, shuffle A/B/C order per brief, and ask 3 to 5 readers: "Which one would you actually send?" Record one pick per reader per brief. If an LLM judge is also used, report it separately and label it.
2. Meaning drift. For each output, count against the brief: dropped facts, changed numbers or dates, softened or strengthened commitments, invented claims.
3. Structural tells per 1,000 words. Count contrast reframes, salience flags, signposts, verdict intensifiers, triads and bold lead-in bullets, using the definitions in `skills/filter-the-ai/references/catalog.md`. Have one person count without knowing the condition.

Record everything in `scoring-sheet.csv`.

## Reporting

Publish the briefs, all 36 outputs, the filled sheet and a three-row summary table (one row per condition: preference share, mean drift count, tells per 1,000 words) in the README. Report ties and losses as they are.
