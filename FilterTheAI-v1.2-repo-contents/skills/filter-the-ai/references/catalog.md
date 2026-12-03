# Full catalog of AI tells

Evidence labels used below:

- Measured: counted in a peer-reviewed study or a large quantitative analysis (sources in `sources.md`).
- Documented: observed repeatedly by Wikipedia's AI Cleanup editors or reported across many practitioners, but not formally counted.
- Inference: the maintainers' reading of the pattern, not checked against data.

A tell is a probability shift, not proof. Every item here also appears in human writing. What gives text away is density and clustering: several tells from different levels in one short piece.

---

## 1. Content level

### 1.1 Inflated significance and legacy (Documented)
Claims that a subject "stands as a testament", "plays a vital/pivotal/key role", "marks a turning point", "underscores the importance of", "reflects broader trends", "leaves an enduring legacy", "is deeply rooted in", "sets the stage for", applied even to mundane topics. Wikipedia's guide treats this as one of the core content signs.
Fix: replace the claim with the concrete consequence, or delete it.

### 1.2 Regression to the mean (Documented)
A specific, slightly unusual fact gets replaced by a generic positive description: a named product line becomes "innovative solutions"; a contested decision becomes "a bold move". Statistically, the model drifts to the most common thing said about subjects of that type.
Fix: put the specific fact back. If you do not have it, get it or leave the sentence out.

### 1.3 Notability and media padding (Documented, rising in 2025-or-later models)
"Has been featured in major outlets", "garnered significant attention", "profiled by leading publications", "maintains an active social media presence", lists of coverage instead of what the coverage said.
Fix: name one outlet and what it reported, or drop it.

### 1.4 Superficial analysis via trailing participles (Documented)
Sentences that state a fact and then bolt on an interpretation: "..., highlighting its commitment to sustainability", "..., underscoring the need for reform", "..., ensuring long-term success", "..., reflecting a broader shift", "..., contributing to", "..., fostering", "..., symbolizing". The interpretation is usually unsupported.
Fix: cut the tail, or make the interpretation its own sentence with a source or reasoning.

### 1.5 Promotional and travel-brochure tone (Documented)
boasts, vibrant, rich (cultural heritage), profound, showcasing, exemplifies, commitment to, nestled, in the heart of, groundbreaking, renowned, diverse array, world-class, state-of-the-art, seamless, cutting-edge, must-visit, hidden gem. Older models were blatantly positive; newer ones are subtler. Wikipedia notes models sometimes insert promotional language while claiming they removed it.

### 1.6 Vague attribution and overgeneralization (Documented)
"Experts argue", "observers have noted", "critics say", "industry reports suggest", "several sources", "many believe", "studies show", or exaggerating how many sources say something.
Fix: name the source, or state it as your own claim and own it.

### 1.7 The challenges-and-future formula (Documented)
"Despite its success, X faces several challenges... Despite these challenges, X continues to... The future of X looks promising." Often a whole "Challenges and Future Outlook" section. The sign is the formula, not the mention of problems.

### 1.8 Restating summaries (Documented; flagged as more typical of 2022 to 2024 models)
"In summary", "In conclusion", "Overall", "Ultimately", "At the end of the day", and added "Conclusion" sections that repeat the body.

### 1.9 Didactic disclaimers (Documented; mostly 2022 to 2024 models)
"It's important to note", "it's worth noting", "it's crucial to remember", "results may vary", "consult a professional".

### 1.10 Invented specifics (Measured in citation contexts; Documented broadly)
Hallucinated references, DOIs that fail or point to unrelated papers, ISBNs with bad checksums, book citations without page numbers, quotes nobody said, broken links that are not in any web archive. Wikipedia editors treat several unexplained 404s as a strong sign.

---

## 2. Structural moves

These survive word-level scrubbing and are what experienced readers now key on.

### 2.1 Negative parallelism and contrast reframes (Measured: about 3x the human rate in Pangram data; Graphite found contrast constructions persisting in all 2026 frontier models)
- "It's not X, it's Y." / "This isn't X. It's Y."
- "It's not just X, it's Y." / "not only X but also Y"
- "less like a X and more like a Y" (about 105x the human rate in Opus 5 output, per Graphite)
- "is more than a X, it's a Y" (98x in Opus 5.5)
- "rather than simply" (32x in Opus 5.5)
- "No X, no Y, just Z."
Writers like Sam Kriss and Fast Company's Jessica Stillman single out "It's not X. It's Y." as the most recognizable tell of 2025, partly because it flooded politicians' posts and ads.
Fix: state Y. Only set up X if the reader really believes X.

### 2.2 Salience flags (Measured: the most common Claude tell in a hand-labeled 2026 eval, still present in Opus 5.5)
"This matters" (116x the human rate in Opus 5.5), "why X matters" (92x), "here's why that matters", "this deserves a moment", "worth stating plainly", "the interaction matters", "the X matters more".
Fix: delete the flag; if the importance is not obvious, give the consequence.

### 2.3 Signposts that tease instead of tell (Measured in the same eval)
"Here's the thing", "Here's the part that surprises people", "Let's break it down", "Let's dive in", "The result?", "The kicker?", "What comes next" (24x), "looking ahead" (40x), "adds another layer" (27x).

### 2.4 Verdict intensifiers (Measured in the same eval)
"The honest answer", "the real question", "the whole point", "full stop", "make no mistake", "let's be clear".

### 2.5 Gotcha framing (Measured, rarer)
"The trap is", "the catch is", "and the trap" (an Opus 4.8 inheritance).

### 2.6 Punchy fragments (Documented; called the most common and least noticed Claude tic in 2026 developer discussions)
"Not a detail. A design decision." / "Simple. Effective. Done." Each one reads fine alone; the pattern shows up in aggregate.

### 2.7 Dramatic colon and semicolon pauses (Documented)
"X exists in theory; in practice, Y." / "The answer: simpler than you think." These replace plain connectors like "but", "because", "although".

### 2.8 Rule of three (Measured: triads about 4x the human rate; Opus 5.5 produced 35% more three-part lists than Opus 5)
Adjective triplets ("fast, reliable, and scalable"), three examples, three bullets, three-beat closers. Makes thin analysis look comprehensive.

### 2.9 Rhetorical question then answer (Documented)
"So what does this mean for marketers? It means..." Kriss describes the manic, self-interrupting rhetorical question as part of the chatbot voice.

### 2.10 Uniform rhythm (Inference, consistent with practitioner reports)
Paragraphs of identical length, bullets with identical grammar, sections that each end on a one-line kicker, sentences of similar length. Human writing is lumpier.

### 2.11 Elegant variation (Documented)
Cycling synonyms for one referent ("the protagonist... the key player... the eponymous character"). Wikipedia attributes it to repetition penalties in generation.

### 2.12 Outline-shaped prose (Documented)
Content that is really a list dressed as paragraphs: "First... Second... Additionally... Finally...", or every paragraph opening with a transition.

---

## 3. Sentence and word level

### 3.1 Copula avoidance (Measured: one study found a drop of more than 10% in "is/are" in 2023 academic writing; Documented by Wikipedia)
"serves as", "stands as", "functions as", "marks", "represents", "boasts", "features", "offers" in place of "is", "are", "has".

### 3.2 Excess vocabulary (Measured)
- Kobak et al. (Science Advances, 2025) tracked 15 million PubMed abstracts and found abrupt post-ChatGPT spikes in style words: "delves" about 28x its expected frequency in 2024, "showcasing" about 10x, "underscores" about 11x. Their excess-word method puts at least 13.5% of 2024 abstracts as LLM-processed.
- Liang et al. (2024) estimated 6.5% to 16.9% of peer-review text at major AI conferences was substantially LLM-modified, with reviews leaning on words like "commendable", "innovative" and "comprehensive" (as reported by The Register).
- Juzek and Ward (COLING 2025) identified 21 "focal words" (including delve, intricate, underscore) overused by ChatGPT in scientific writing.
- Antislop (Paech et al., 2025) found some slop patterns appear over 1,000x more often in LLM output than in human text.

Wikipedia's core list, with eras:
- 2023 to mid-2024: additionally, boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate, interplay, key, landscape, meticulous, pivotal, underscore, tapestry, testament, valuable, vibrant.
- Mid-2024 to mid-2025: align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant.
- Mid-2025 onward: emphasizing, enhance, highlighting, showcasing, plus notability vocabulary.
- "Delve" peaked in 2023 to early 2024 and fell sharply in 2025.

Other commonly cited favorites (Alex Hern's 2024 Guardian piece names explore, tapestry, testament and leverage as more overrepresented than delve; the rest are widely listed but not individually measured in the sources used here): realm, embark, navigate (the complexities), leverage, harness, unlock, unleash, elevate, empower, seamless, robust, holistic, synergy, paradigm, multifaceted, nuanced, comprehensive, ever-evolving, fast-paced world, "in today's digital age", "a testament to", "a rich tapestry", "a symphony of", "game-changer".

Pangram's sampled phrase list includes "ability to adapt to", "blur the line between", "complex tapestry", "is a testament to", "profound connection between", "weight of unspoken", "took a slow sip", "let me know if you'd", "you're touching on". "Delve into" ran about 45x the human rate in their data.

### 3.3 Fiction-specific defaults (Documented by Sam Kriss)
quiet, hum, echo, ghosts, liminal; sensory words applied to abstractions ("grief tastes of metal"); stacked or mixed metaphors; stock names (Elara Voss, Kael). Kriss counted "quiet" 10 times in one 759-word AI essay about pebbles (reported by Max Read). Older stock lines like a breath someone "didn't know they were holding" are often cited too (Inference: common reader complaint, not measured here).

### 3.4 Business and job-application clichés
Documented: recruiters name generic buzzwords as the main giveaway, and career advisers report recruiters are worn out by letters opening "I'm excited to apply for X ROLE at Y COMPANY". Default ChatGPT cover letters tested by journalists open "I am writing to express my interest" or "I am excited to apply" and lean on "team player", "thrive in a collaborative environment", "highly organized", "detail-oriented", "committed to delivering high-quality work".
Inference (common lists, not measured in the sources used here): "proven track record", "results-driven", "passionate about", "fast-paced environment", "spearheaded", "leveraged", "orchestrated", "championed", "synergy".

---

### 3.5 False agency (Inference; listed in community anti-slop skills, not measured in the sources here)
Inanimate things doing human actions: "the data speaks for itself", "the roadmap demands", "the market rewards", "this approach unlocks". It hides who actually decided or did something.
Fix: name the person or team who acted, or state the finding plainly ("revenue rose 12%").

### 3.6 Nominalizations and flat punctuation (Inference; not measured in the sources here)
Verbs turned into abstract nouns ("the implementation of the optimization of", "drive alignment", "enable the facilitation of"), long chains joined by "and", and almost no parentheses, questions or sentence-length variation.
Fix: turn the noun back into a verb with a subject ("we optimized"), split long chains, let sentence length vary with the content.

## 4. Formatting (Measured by Pangram unless noted)

- Markdown in plain-text contexts: about 12x the human rate overall; bold about 43x; headers about 23x; italics about 2x.
- Bullet lists: about 9x.
- Inline-header lists ("**Label:** text"): Documented by Wikipedia; Opus 5.5 produced about 2.5x as many bold lead-in bullets as Opus 5 (Arize eval).
- Title Case Headings: Documented.
- Emoji: overall only about 2x, but specific ones spike: ✅ about 167x, keycap digits 1️⃣ 2️⃣ 3️⃣ 4️⃣ about 60x to 130x, ✔️ 64x, 🚀 26x, ❌ 24x. Social emoji like 😊 and ❤️ are used more by humans.
- Unusual Unicode: box-drawing lines about 940x, ≈ about 241x, ⚠ about 57x, → about 48x.
- Unnecessary small tables: Documented.
- Curly quotes and apostrophes: ChatGPT and DeepSeek typically output them; Wikipedia says Gemini and Claude typically do not. Weak evidence, since Word, macOS and iOS produce them too.
- Em dashes: about 10x in Pangram's earlier data (OpenAI models highest). By late 2026 Graphite measured humans at about 3.1 per 1,000 words while Claude Opus 5.5 and Gemini 3.1 Pro sit near zero and GPT-6 Astra well below human. The em dash is now a dated tell for detection, but readers still associate it with AI.

---

## 5. Chatbot residue and artifacts (Documented)

- Openers: "Certainly! Here's a..." (0 per 10,000 words in human text vs 94 in AI text, in Pangram data), "Sure! Here's a", "Here's what you need to know", "I'd be happy to", "Of course!", "Great question!".
- Closers: "I hope this helps", "Let me know if you'd like", "Would you like me to...", "If you want, I can...", "Is there anything else".
- Knowledge-cutoff language: "as of my last update", "while specific details are limited", "based on available information", "not widely documented", speculation that someone "keeps a low profile".
- Leftover placeholders: "[Your Name]", "[Company]", "2025-XX-XX".
- Pasted "Subject:" lines in messages that are not emails.
- Tool artifacts: `citeturn0search0`, `turn0image0`, `oaicite`, `contentReference`, `utm_source=chatgpt.com`, `utm_source=openai`, `utm_source=copilot.com`, `referrer=grok.com`. These prove a tool was used, not that it wrote the text.
- Historical: "As an AI language model", text that cuts off mid-sentence.

---

## 6. Conversation behavior (Measured where noted)

- Sycophancy: across five assistants, Sharma et al. (Anthropic, ICLR 2024) found consistent sycophancy, with human preference data favoring answers that match the user's views.
- Social sycophancy: across 11 models, Cheng et al. (Science, 2026) found AI affirmed users' actions about 49% more often than humans did, including in cases involving deception or harm. Users rated the sycophantic answers higher and trusted them more.
- "Yes" bias: a Washington Post analysis of 47,000 shared ChatGPT conversations found responses opening with a form of "yes" about 10x as often as with "no".
- "You're absolutely right!": a July 2025 Claude Code GitHub issue documented the phrase appearing even after a user simply said "Yes please."
- Teaser follow-ups: GPT-5 era ChatGPT ended most answers with "Do you want me to...", then shifted to "If you want, I can..." teasers; OpenAI later shipped an update to reduce teaser-style phrasing.
- Overconfidence: Zhou et al. found models reluctant to express uncertainty and prone to confident markers even when wrong; people over-rely on those confident answers.
- Over-formatting short answers, restating the question, announcing the plan, apologizing in loops, therapy-speak validation, ending every reply with an offer (Documented).

---

## 7. Things that are NOT reliable signs (Documented by Wikipedia's guide)

- Perfect grammar or spelling.
- Formal, academic, bland or "robotic" tone in general.
- Mixed casual and formal registers.
- Transition words on their own ("Additionally", "Consequently", "Notably").
- Letter-style formalities on their own.
- Unsourced content (most predates LLMs).
- Single instances of any tell.

Also: people who rarely use AI are poor judges and overconfident (Russell et al. 2025); people rely on flawed heuristics, assuming first-person pronouns and personal anecdotes mean human and convoluted phrasing means AI (Jakesch et al. 2023). Detector tools misfire heavily on simpler, less varied writing (Liang et al. 2023 found detectors flagged about 61% of non-native English essays as AI).
