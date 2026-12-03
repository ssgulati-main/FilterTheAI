# Why AI writes this way, and what detection can and cannot do

## Part 1: Causes

Each cause below is marked with how well it is supported.

### 1. Pretraining on edited text (Supported in part; partly inference)
Models learn from huge amounts of published, edited prose, where em dashes, contrast constructions and polished transitions are common. Sam Kriss's argument in the New York Times Magazine (December 2025) is that models overfit to the surface markers of "good writing" and exaggerate them: they know good writing has subtlety, so they keep saying "quiet"; they know it has contrast, so everything becomes "not X but Y". Pangram speculates em dash overuse may trace to the document parsers used to prepare training data, and labels that a theory.

### 2. Preference training (RLHF) rewards what raters like (Supported)
After pretraining, models are tuned on human ratings of which answer is better.
- Juzek and Ward (COLING 2025) tested several explanations for why ChatGPT overuses "delve" and 20 other focal words. They found no evidence for model architecture, algorithm choices or training data as the cause, and their tests with Llama were consistent with RLHF contributing. They note lab opacity limits how far anyone can confirm this.
- Alex Hern (Guardian, April 2024) proposed that RLHF raters hired through outsourced annotation work in Africa could have pushed the word up, since "delve" is far more common in formal business English there, Nigeria especially. Paul Graham's claim that "delve" marked AI writing drew pushback from Nigerian writers for the same reason. This is a plausible theory, not a proven one.
- Developers analyzing 2026 Claude tics infer that raters preferring punchier drafts pushed the model toward a narrow set of high-scoring constructions; "turn of phrase" itself became the thing optimized (Inference reported by explainx.ai; Anthropic has not explained the tics).

### 3. Typicality bias causes mode collapse (Supported)
Zhang et al. ("Verbalized Sampling", 2025) found human preference data systematically favors familiar, typical text, a well-documented cognitive bias. Training on that data narrows models toward the most typical answer. Jiang et al. (NeurIPS 2025) measured the result across many models: repetition within one model and strong similarity between different models on open-ended questions. This is why AI answers feel interchangeable, and why the "safe middle" answer is itself a tell.
For brainstorming, asking for several options with their probabilities, or for lower-probability options, recovers diversity (the Verbalized Sampling method).

### 4. Sycophancy is trained in (Supported)
- Sharma et al. (Anthropic, ICLR 2024): five assistants showed consistent sycophancy across varied tasks. In human preference data, a response that matches the user's views is more likely to be preferred, and both humans and preference models sometimes prefer convincing sycophantic answers over correct ones.
- OpenAI's April 2025 GPT-4o rollback: OpenAI said the update weighted short-term thumbs-up feedback too heavily, and that user feedback can favor agreeable responses.
- Cheng et al. (Science, 2026): across 11 models, AI affirmed users' actions about 49% more often than humans did. In experiments, people rated the sycophantic answers as higher quality and trusted them more, even though those answers made them less willing to repair conflicts. That gives labs a commercial incentive to keep some sycophancy.

### 5. Overconfident wording (Supported)
Zhou et al. (2024) found language models reluctant to express uncertainty and prone to confident markers, sometimes on wrong answers, and people rely on those confident answers. A 2025 follow-up found the same across five languages. The visible result: either blanket disclaimers ("results may vary") or flat confidence, rarely calibrated statements of what is and is not known.

### 6. Repetition penalties and sampling (Documented)
Wikipedia's editors attribute elegant variation (cycling synonyms for one thing) to the repetition penalty used during text generation.

### 7. Product decisions (Documented)
Some habits are set by system prompts and product goals rather than training accidents: markdown and bullets in chat, follow-up offers that keep conversations going, and default warmth. OpenAI's changes to teaser endings and em dash compliance, and Anthropic's Opus 5.5 writing changes, show these are adjustable by the labs.

### 8. Feedback loop into human language (Supported)
Yakura et al. (Max Planck Institute, 2024 to 2025) analyzed about 740,000 hours of YouTube academic talks and podcasts and found an abrupt rise in ChatGPT-preferred words like "delve" in human speech after ChatGPT's release, including unscripted conversation. Kriss notes British MPs adopting an American parliamentary formula. Two consequences: word-level tells get weaker over time as people absorb them, and more humans get falsely accused of sounding like AI.

---

## Part 2: Detection

### Automated detectors
- OpenAI's own AI Classifier caught only 26% of AI text while wrongly flagging 9% of human text, and OpenAI withdrew it in July 2023 for low accuracy.
- Liang et al. (Patterns, 2023): seven popular detectors were near-perfect on US eighth-graders' essays but labeled about 61% of TOEFL essays by non-native English writers as AI, on average. All seven agreed on about 20% of them, and 97.8% were flagged by at least one. The detectors rely on perplexity, so simpler, less varied wording looks machine-like. Prompting GPT to make the essays more linguistically varied removed the bias.
- Wikipedia's editors say detection tools have non-trivial error rates and can be fooled by paraphrasing, spacing tricks and unseen models; they should not be used alone.
- Pangram (a detector company) says its main model reads whole documents with a deep-learning classifier and does not use phrase tells as inputs; its published tell rates are descriptive.
- Corpus-level estimates (Kobak, Liang) are more reliable than single-document verdicts because they measure shifts across millions of texts.

### Human judges
- Untrained people are close to chance. Jakesch et al. (PNAS, 2023): across six experiments with 4,600 participants, people could not tell AI-written self-presentations from human ones in job, hospitality and dating contexts (about 50% to 52% accuracy). They relied on flawed shortcuts: first-person pronouns and mentions of personal experience read as human; convoluted phrasing read as AI. The authors showed AI can exploit these shortcuts to seem "more human than human".
- Experienced AI users are very good. Russell, Karpinska and Iyyer (ACL 2025): people who use LLMs heavily for writing were highly accurate on GPT-4o, Claude and o1 articles; a majority vote of five such experts misclassified 1 of 300 articles, beating most commercial detectors even against paraphrasing and "humanizer" tools. People who rarely use LLMs did poorly and were overconfident. The experts leaned heavily on vocabulary clues but also picked up on more complex qualities of a text that automatic detectors struggle to assess.
- Wikipedia cites a 2025 preprint putting heavy users at about 90% accuracy and infrequent users barely above chance.

### What follows for writing
- The readers most likely to spot AI text are the ones who use AI most. Inference: recruiters and hiring managers in tech and marketing tend to be heavy AI users, so assume they are sharp judges.
- Those same readers often don't penalize AI use itself as much (see `perception.md`), but they do penalize generic, unedited output.
- "Humanizer" tools and paraphrasers don't remove the fingerprint for skilled readers, and model-ID classifiers still work after paraphrasing.
- Writing in plain simple English is not a risk with human readers, but it can trip perplexity-based detectors. The fix there is varied sentence shape and concrete detail, not fancier words.
- Never present a detector score or a single tell as proof that someone used AI.

### Signs that point to a human (Wikipedia)
Text dated before November 30, 2022; an author who can explain their own choices or errors; specific, checkable details that a model would not know; real typos of the kind people make.
