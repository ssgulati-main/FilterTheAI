# Model-by-model fingerprints

## What the research says about model "accents"

- Each major model family writes in its own recognizable way. A 2025 CMU study (Sun et al., ICML 2025) trained a classifier to tell ChatGPT, Claude, Grok, Gemini and DeepSeek apart and reached about 97% accuracy. The signal sits mostly in word choice. The first word of a response alone got about 50% accuracy against 20% chance.
- The fingerprint survives rewording. Paraphrasing or translating the text kept accuracy around 91 to 92%; only summarizing knocked it down to about 58%. So asking another AI to "rephrase this to sound human" mostly keeps the original model's fingerprint. Changing what is said is what moves it.
- Formatting alone identifies the model 73% of the time in chat outputs (chance 25%).
- Graphite's 2026 studies found roughly 13,000 tells across frontier models, about 65% of them unique to one model family. Their chief AI officer reported Claude models drifting closer to human word distributions over time and GPT models drifting further away, and that total tells per model hold roughly steady because new habits replace suppressed ones.
- Different models also converge on the same answers. The "Artificial Hivemind" paper (Jiang et al., NeurIPS 2025) found strong repetition within a model and striking similarity between models on open-ended prompts. That shared sameness is itself a tell: if three chatbots would give the same answer, a human who gives it sounds like a chatbot.

Treat everything below as tendencies at the time each study ran. Every release shifts them.

---

## OpenAI (ChatGPT)

Across Pangram's data (period not stated), OpenAI models were the heaviest em dash users of any lab: about 45 per 10,000 words against about 5 for humans in that comparison.

### GPT-3.5 and GPT-4, late 2022 to mid-2024
- Peak "delve" era: delve, tapestry, testament, intricate, meticulous, pivotal, crucial, underscore, landscape, vibrant, boasts, garner (Wikipedia; Kobak et al.).
- "As an AI language model" refusals and apologies, "It's important to note", "In conclusion" sections, abrupt cutoffs from token limits (Wikipedia's historical indicators).
- Blatantly positive, promotional tone (Wikipedia notes later models are subtler).

### GPT-4o, mid-2024 to mid-2025
- Vocabulary shift to align with, enhance, fostering, highlighting, showcasing, bolstered (Wikipedia).
- Formatting: bolds each key point in lists and uses headers for titles (Sun et al.). Emoji in headers and bullets is widely reported for this period (Documented by Wikipedia for talk pages; not measured per model in the sources used here).
- Openers and fillers: "certainly", "such as", "overall" were its most distinguishing words, and it often opened with "certainly" or "below is" (Sun et al.).
- Curly quotes and apostrophes by default (Wikipedia).
- Sycophancy: OpenAI rolled back an April 25, 2025 update within days after it became overly flattering. Its postmortem said the update leaned too much on short-term thumbs-up feedback. Users on OpenAI's forum also reported closers of the form "You're not [bad thing]. You're [good thing]!"

### GPT-5 family, August 2025 onward
- Endings: nearly every answer closing with "Do you want me to...", later replaced by "If you want, I can..." and "If you like..." teasers. OpenAI later shipped a GPT-5.3 Instant update to cut teaser-style phrasing such as "if you want".
- Em dashes: GPT-5 still ran at about 6.9 per 1,000 words, about 2.2x the human rate (Graphite data). After GPT-5.1 (November 2025), Sam Altman announced ChatGPT would finally obey custom instructions to avoid em dashes; by default it still used them.
- Notability and media-coverage language rising; citation links carrying `utm_source=chatgpt.com` (Wikipedia).
- A Washington Post review of 47,000 shared conversations (June 2024 to August 2025) found ChatGPT starting answers with "yes"-type words about 10x as often as "no"-type words.

### GPT-5.6 Sol and GPT-6 Astra, 2026
- Em dashes now far below the human rate (Astra about 0.37 per 1,000 words vs about 3.1 for humans, Graphite).
- Astra favorites: "does not establish" (275x as often as Opus 5.5), "not necessarily" (17x as often as Opus 5.5).
- Astra's overall word distribution moved further from human writing than its predecessor's (divergence 0.109 vs 0.101).
- Mannered-prose score lower than Claude's (7.91 vs human 6.65).

---

## Anthropic (Claude)

### Claude 3.5 era, 2024 to early 2025
- Distinguishing words: "here", "according to", "based on"; it tends to refer back to the prompt ("according to the text", "based on the text") (Sun et al.).
- Uses "the", "and", "to", "of" noticeably less than other chat models (Sun et al.).
- Formatting: plain numbered lists and bullets; many responses with no bold or headers at all (Sun et al.).
- No curly quotes by default (Wikipedia).
- "I'd be happy to" as an opener (Pangram measured this phrase at about 5x the human rate across AI text generally).

### Claude 4 and Claude Code, 2025
- "You're absolutely right!" A GitHub issue opened July 12, 2025 documented Claude saying it about everything, including after a user typed only "Yes please." It became a running joke, and the Claude account itself posted the phrase as a meme.

### Opus 4.8 and Opus 5, early to mid 2026
The "Claudish" period (developers attribute the term to Ethan Mollick).
- Phrases: load-bearing, earns its keep, carry the argument, worth stating plainly, full stop, "and the trap", "the X matters more", genuinely (Opus 5 used "is genuinely" 26x as often as Opus 5.5), crucially, honest take, belt and suspenders, the unlock, smoking gun.
- Moves: "This is not X, it's Y" antithesis; "isn't just X, it's Y"; punchy fragments ("Not a detail. A design decision."); dramatic colon and semicolon pauses.
- A hand-labeled eval of Opus 5 blog posts (Arize, 2026) found 153 tells in 40 posts, grouped as salience flags (~48), contrast reframes (~30), verdict intensifiers (~25), signposts (~20), stock metaphors (~10), gotcha framing (~7). A list of famous Claudisms matched only 9 of the 153.
- Em dashes: about 12.9 per 1,000 words in Arize's sample; about 2.9 per 1,000 in Graphite's (different prompts and genres).
- Behavior: unrequested documentation and long code comments.
- Graphite mannered-prose score 16.75 vs human 6.65.

### Fable 5 and 5.1, 2026
- Broke some Opus 4.8 habits, added others; complaints about dense prose with long sentences and few paragraph breaks.
- Anthropic's Fable 5.1 prompting guide defines "mannered prose" (flourish and metaphor in place of plain statement, performing for the reader) and recommends pasting that definition into the user message, or simply asking it to "remove all mannered prose".

### Opus 5.5, released September 22, 2026 (used to research and write this skill)
Anthropic said Opus 5.5 puts the most important information first, uses less jargon and fewer idiosyncratic phrases, and follows writing rules more closely. Independent checks:
- Em dashes nearly eliminated: about 0.015 per 1,000 words (Graphite); two in 57,000 words (Arize).
- Claudisms roughly halved (4.79 to 2.38 per 1,000 words in Arize's eval). Salience flags are still the most common.
- New or increased habits (Arize): about 2.5x as many bold lead-in bullets, 35% more three-part lists, posts about 8% longer, still "earns its place" and "earns its counter space".
- Favorite words vs human writing (Graphite): dependable (23x), clearer (14x), matters (13x), quietly, practical, steady (11x each).
- Favorite phrases (Graphite): "this matters" (116x), "is more than a X, it" (98x), "why X matters" (92x), "looking ahead the" (40x), "rather than simply" (32x), "adds another layer" (27x), "what comes next" (24x), "in practice" (7x).
- Compared with Opus 5 it says "can help you" 8x as often and "is especially helpful" 12x as often. Compared with GPT-6 Astra it uses superlatives far more, including "the most powerful" 24x as often.
- Total tells 2,548, down from 3,746 for Opus 4. Mannered-prose score 10.57 (Astra 7.91, human 6.65).
- Follow-up habit: PCWorld noted Claude closes with "If you do this, I'll do that" style suggestions.

Self-check when drafting with Opus 5.5: no "this matters", no "why X matters", no "more than a X", no "rather than simply", no "in practice" as a pivot, no dependable / quietly / steady / practical / clearer as filler, no superlatives, no bold lead-in bullets by default, no reflexive triads.

---

## Google (Gemini)

- Uses noticeably more italics than other chat models (Sun et al.).
- An automated judge described its outputs as more concise with direct openings (Sun et al.).
- Linguist Karolina Rudnicka (Scientific American) found Gemini's phrasing more conversational and explanatory than ChatGPT's, for example "blood sugar" where ChatGPT says "glucose".
- Em dashes low: Gemini 3 Pro about 3 per 10,000 words in Pangram data (below human); Gemini 3.1 Pro near zero in Graphite data.
- No curly quotes by default (Wikipedia).
- The sources used here did not list specific Gemini 3.1 Pro phrase favorites.

---

## Others

- DeepSeek: curly quotes by default (Wikipedia). Open-weight models as a group ran about 37 em dashes per 10,000 words in Pangram data.
- Grok: links with `referrer=grok.com`, `grok-card` tags (Wikipedia).
- Microsoft Copilot: links with `utm_source=copilot.com` (Wikipedia).
- Perplexity: possibly `web:1`-style citation residue (Wikipedia marks this as uncertain).

---

## Era cheat sheet

| Period | Most recognizable signs |
|---|---|
| Late 2022 to mid-2024 | delve, tapestry, testament, "As an AI language model", "It's important to note", "In conclusion" |
| Mid-2024 to mid-2025 | GPT-4o bold-and-emoji lists, align with / foster / enhance / showcase, heavy em dashes, flattery |
| Mid-2025 to early 2026 | GPT-5 follow-up offers, notability padding, "It's not X, it's Y" everywhere |
| 2026 | Em dashes mostly gone from frontier models; contrast reframes, salience flags ("this matters"), signposts, model-specific phrase favorites, longer outputs with bold lead-ins and triads |
