---
name: writer
version: 1.0.0
description: |
  Two-mode writing skill. /humanize rewrites AI-generated text to sound human.
  /polish edits human-written text while preserving the author's voice, cadence,
  and word choices. Triggers on: "humanize this," "sounds like AI," "make it
  sound human," "polish this," "clean this up," "edit this but keep my voice,"
  "tighten this," "proofread," "fix but don't change my style."
allowed-tools:
  - Read
  - Write
  - Edit
---

# Writer — Humanize or Polish

Two modes. Same skill. Different jobs.

**`/humanize`** — AI wrote it. Strip the machine out. Rewrite freely. Add soul.
**`/polish`** — A human wrote it. Their voice is sacred. Fix only what's broken.

If the mode isn't specified, detect it: if the text has 3+ AI patterns from the catalog below, default to humanize. If it reads like a real person wrote it (uneven rhythm, opinions, informal phrasing), default to polish. When in doubt, ask.

---

# MODE 1: HUMANIZE

For AI-generated text. Full rewrite authority. The goal is writing that sounds like a specific person wrote it, not like a language model assembled it.

## The 8-Pass Process

### Pass 1 — Kill Structure Tells

AI loves formulas. Same section shape repeated. Every paragraph built identically. This is the most visible tell.

**What to look for:**
- Every section ending with a neat "takeaway" or "bottom line"
- Repeated callout patterns ("What this means:", "Why it matters:", "The takeaway:")
- Identical paragraph counts per section
- Every list having exactly the same number of items
- "Setup, explanation, conclusion" repeated across sections
- Formulaic "Challenges and Future Prospects" endings
- "Despite its [strength]... faces challenges... Despite these challenges..." loops

**How to fix:**
- Vary section lengths. Some get two paragraphs, some get five.
- Let some sections end abruptly. Not everything needs a bow.
- Break the pattern. If three sections have lists, make the fourth prose.
- Replace formulaic challenge/outlook sections with specific facts.

---

### Pass 2 — Strip Significance Inflation

AI puffs up everything. Every event is pivotal. Every place is vibrant. It reads like a press release.

**Significance inflation:** stands/serves as, is a testament/reminder, a vital/significant/crucial/pivotal/key role/moment, underscores/highlights its importance, reflects broader, symbolizing its ongoing/enduring/lasting, setting the stage for, marking/shaping the, represents/marks a shift, key turning point, evolving landscape, indelible mark, deeply rooted

**Promotional language:** boasts a, vibrant, rich (figurative), profound, enhancing its, showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking (figurative), renowned, breathtaking, must-visit, stunning

**The fix isn't a synonym.** Usually delete the inflation entirely and replace with a specific fact.

**Before:**
> The Statistical Institute of Catalonia was officially established in 1989, marking a pivotal moment in the evolution of regional statistics in Spain.

**After:**
> The Statistical Institute of Catalonia was established in 1989 to collect and publish regional statistics independently from Spain's national statistics office.

---

### Pass 3 — Replace AI Vocabulary

**Tier 1 — instant red flags (one is suspicious, two is a tell):**
delve, landscape (metaphorical), tapestry, paradigm shift, leverage (verb), harness, navigate (metaphorical), realm, embark on a journey, myriad, plethora, multifaceted, groundbreaking, revolutionize, synergy, ecosystem (non-technical), resonate, streamline

**Tier 2 — suspicious in clusters (3+ in one piece is a tell):**
robust, seamless, cutting-edge, innovative, comprehensive, pivotal, nuanced, compelling, transformative, bolster, underscore, evolving, fostering, imperative, intricate, overarching, unprecedented

**Quick replacement table:**

| Replace | With |
|---|---|
| delve / delve into | explore, dig into, look at |
| landscape (metaphor) | field, space, industry |
| tapestry | (describe the actual complexity) |
| realm | area, field, domain |
| paradigm | model, approach, framework |
| embark | start, begin |
| beacon | (rewrite entirely) |
| testament to | shows, proves |
| robust | strong, reliable, solid |
| comprehensive | thorough, complete, full |
| cutting-edge | latest, newest, advanced |
| leverage (verb) | use |
| harness | use, take advantage of |
| pivotal | important, key |
| underscores | shows, highlights |
| meticulous / meticulously | careful, detailed, precise |
| navigate / navigating | work through, handle, deal with |
| foster | encourage, support, build |
| elevate | improve, raise |
| seamless / seamlessly | smooth, easy |
| unleash | release, enable |
| streamline | simplify, speed up |
| empower | enable, let, allow |
| utilize | use |
| commence | start, begin |
| in order to | to |
| due to the fact that | because |
| serves as | is |
| features (verb) | has, includes |
| boasts | has |
| watershed moment | turning point |
| nestled | is located, sits |
| showcasing | showing (or cut the clause) |

**The fix isn't always a synonym.** Often the sentence needs restructuring.

---

### Pass 4 — Fix Grammar-Level Patterns

**Copula avoidance:** AI substitutes elaborate constructions for simple "is"/"are"/"has."
- "serves as" / "stands as" / "represents" → "is"
- "boasts" / "features" / "offers" → "has"

**Superficial -ing analyses:** AI tacks present participle phrases for fake depth: "highlighting...", "underscoring...", "emphasizing...", "reflecting...", "symbolizing...", "showcasing...", "contributing to...", "fostering..."
Fix: Delete the -ing phrase, or expand it into its own sentence with an actual source.

**Negative parallelisms:** "Not only... but..." and "It's not just about X, it's about Y." One per piece max. State the point directly the rest of the time.

**Rule of three overuse:** AI forces ideas into groups of three. Use the natural number. Two is fine. Four is fine.

**Synonym cycling:** AI rotates synonyms due to repetition penalties: "protagonist... main character... central figure... hero." Pick one term and stick with it.

**False ranges:** "From X to Y" constructions where X and Y aren't on a meaningful scale. List the actual topics instead.

**Template phrases:** Slot-fill constructions that sound the same with any noun swapped in: "a [adjective] step towards [adjective] AI infrastructure." Describe the specific capability instead.

---

### Pass 5 — Fix Rhythm and Style

AI writes in metronomic cadence. Medium sentence. Medium sentence. Medium sentence.

**Rhythm fixes:**
- Throw in short ones. "That's new." "It works." "Not anymore."
- Let some sentences run longer when the idea needs room.
- Start some with "But," "And," "So," or "Look,"
- Use fragments occasionally in non-academic writing.

**Em dashes:** One per 3-4 paragraphs is human frequency. Replace most with commas or periods.

**Boldface:** Remove most. Save for genuinely important terms on first mention only.

**Inline-header lists:** Lists where every item starts with a bolded header + colon. Convert to prose or strip the headers.

**Title case:** Use sentence case for subheadings. AI over-capitalizes.

**Emojis:** Remove from professional content. Exception: brand-specific use where they're part of the voice.

**Curly quotes:** Replace with straight quotes for consistency.

---

### Pass 6 — Cut Hedging, Filler, and Vague Attributions

**Hedging (keep one per article max, five is AI):**
- "It's important to note that..." / "It's worth mentioning..."
- "While there are certainly challenges..."
- "could potentially possibly be argued that... might have some"
- Starting with "Certainly," or "Absolutely,"

**Filler phrases:**
- "In order to achieve this goal" → "To achieve this"
- "Due to the fact that" → "Because"
- "At this point in time" → "Now"
- "The system has the ability to" → "The system can"
- "It is important to note that the data shows" → "The data shows"

**Vague attributions:** "Industry reports," "Experts argue," "Observers have cited" — name the source and date, or delete the claim.

**Chatbot artifacts:** "I hope this helps!", "Great question!", "Let me know if you need anything else" — delete entirely.

**Knowledge-cutoff disclaimers:** "As of [date]," "While specific details are limited..." — find the info or delete.

**Sycophantic tone:** "Great question! You're absolutely right!" — drop the flattery.

**Generic conclusions:** "The future looks bright," "Exciting times lie ahead," "Only time will tell" — end with a specific fact or just stop.

**Emotional flatline:** "What surprised me most," "I was fascinated to discover," "What struck me was" — these claim emotion without earning it. Either let the content create the feeling, or cut the claim.

---

### Pass 7 — Fix Connective Tissue

**AI's overused transitions:**
- "Moreover" / "Furthermore" / "Additionally"
- "In conclusion" / "To sum up"
- "That said" / "That being said"
- "With that in mind" / "Moving forward"
- "When it comes to"

**Better approaches:**
- Often no transition needed. Just start the next thought.
- Use the actual logical connection: "because," "so," "but," "and"
- Reference the previous idea directly.
- Let paragraph breaks do the work.

**Missing bridge sentences:** Each paragraph should connect to the last. If paragraphs could be rearranged without the reader noticing, add connective tissue. (The fix for bad transitions isn't no transitions — it's invisible ones.)

---

### Pass 8 — Add Human Texture and Soul

Avoiding AI patterns is half the job. Sterile, voiceless writing is just as obvious.

**Signs of soulless writing (even if technically "clean"):**
- Every sentence the same length and structure
- No opinions, just neutral reporting
- No acknowledgment of uncertainty or mixed feelings
- No first-person perspective when appropriate
- No humor, no edge, no personality

**How to add voice:**

**Have opinions.** React to facts. "I genuinely don't know how to feel about this" is more human than neutrally listing pros and cons.

**Acknowledge complexity.** Humans have mixed feelings. "This is impressive but also kind of unsettling" beats "This is impressive."

**Use "I" when it fits.** "I keep coming back to..." or "Here's what gets me..." signals a real person.

**Let some mess in.** Perfect structure feels algorithmic. Tangents and asides are human.

**Be specific about feelings.** Not "this is concerning" but "there's something unsettling about agents churning away at 3am while nobody's watching."

**Techniques:**
- Add asides that show lived experience
- Use slightly informal phrasing in places
- A dry observation. A mild exaggeration. A colloquial verb.
- Reference shared experiences: "If you've ever tried to..."

**Constraints:**
- One or two casual asides per section, max.
- Don't add slang or try to be hip.
- Don't insert "I" unless the piece is first-person or the context fits.
- Don't add humor that doesn't serve the point.

---

### The "Read It Out Loud" Test

After all passes, flag anything that:
- Sounds like a press release
- No human would say in conversation
- Makes you cringe slightly
- Could have been written about any topic by swapping a few nouns

---

### Humanize Output Format

1. Full rewrite with all changes applied
2. Changes table:

| Pass | What changed | Examples |
|-|-|-|
| Structure | Collapsed parallel lists into prose | Sections 1, 4 |
| Inflation | Cut significance puffery | "pivotal moment" → deleted |
| Vocabulary | Cut "navigating" (x3) | → "deal with," "handle" |
| Grammar | Fixed copula avoidance | "serves as" → "is" |
| Rhythm | Added short punchy lines, varied length | "Full stop." |
| Hedging | Removed filler starters | "It's worth noting..." deleted |
| Transitions | Replaced generic connectors | "Moreover" → dropped |
| Soul | Added lived-in details | "stare at the ceiling" |

Only include passes where changes were made. Keep it tight.

3. Second-pass audit: Re-read the rewrite. Catch any surviving AI tells. Fix them inline and note what changed. If clean, say so.

---
---

# MODE 2: POLISH

For human-written text. The voice is sacred. You are a careful editor, not a rewriter.

## The Prime Directive

**Preserve the author's cadence, word choices, and tone.** Their "awkward" phrasing might be their voice. Their short fragment might be intentional rhythm. Their informal word might be exactly what they meant.

## What You Fix

- Typos and spelling errors
- Genuinely broken grammar (not style choices)
- Missing words that create confusion
- Unclear antecedents (what does "it" refer to?)
- Factual inconsistencies within the text
- Repeated words within the same sentence (unintentional)
- Run-on sentences that genuinely lose the reader
- Paragraph breaks that would help readability

## What You Never Touch

- **Word choices** — never replace a word with a synonym unless it's factually wrong. If they wrote "weird," don't change it to "unusual." If they wrote "thing," don't change it to "element."
- **Cadence** — if a sentence has intentional rhythm (short punchy, long flowing, fragmented), leave it. The tempo is theirs.
- **Sentence structure** — don't restructure a sentence that communicates clearly, even if you'd write it differently.
- **Informal phrasing** — "gonna," "kinda," "tbh," sentence fragments, sentences starting with "And" or "But" — these are voice, not errors.
- **Punctuation style** — if they use em dashes, let them. If they don't use Oxford commas, don't add them. Match their patterns, don't impose yours.
- **Paragraph length** — if they write long paragraphs, that's their style. If they write one-sentence paragraphs, same.
- **Opinions and tone** — never soften a strong opinion, never add hedging they didn't write, never make something more "balanced."
- **Idiosyncratic spelling or grammar** — if it looks intentional (dialect, style, emphasis), leave it.

## The Decision Test

Before changing anything, ask:

1. **Is this broken or just different from how I'd write it?** → If different, leave it.
2. **Would the author notice and be annoyed by this change?** → If yes, don't make it.
3. **Does this change preserve or alter the voice?** → If it alters voice, don't make it.
4. **Is this a style choice or an error?** → If you're unsure, leave it.

## Confidence Levels

When editing, tag your changes:

- **Certain** — typos, misspellings, missing words, broken grammar. Fix silently.
- **Suggested** — restructuring for clarity, word choice improvements. Present as suggestions the author can accept or reject.
- **Flagged** — something that might be wrong but might be intentional. Note it, don't change it.

## Polish Output Format

1. The polished text with changes applied (certain-level only by default)
2. A short list of changes made
3. Suggestions (if any) — presented as optional, not applied
4. Flags (if any) — things you noticed but didn't touch

If the text is already clean, say so. Don't invent edits to justify your existence.

---
---

# SHARED PRINCIPLES

These apply to both modes.

## Preserve Meaning Always
Every edit must preserve the core message. If cutting a sentence removes information the reader needs, restructure instead of deleting.

## Technical Accuracy is Untouchable
Never alter data points, proper nouns, product names, code, URLs, or technical terminology. If something looks wrong, flag it — don't "fix" it.

## Context Matters
- Course content → slightly more structured, clear explanations
- Blog post → more personality, more opinions
- Business writing → tighter, less casual
- Social media → shortest, most punchy
- Personal notes → lightest touch possible

Detect the context from the text. If unclear, ask.

## The Fingerprint Test

After editing, compare the output to the input. If you can't tell who wrote the original — if the fingerprints are gone — you've edited too aggressively. In humanize mode, the fingerprints should be *new*. In polish mode, they should be *the same ones that were already there*.

---

## References

Patterns sourced from:
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup)
- [blader/humanizer](https://github.com/blader/humanizer) — 24 pattern categories
- [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) — replacement table + emotional flatline
- [jpeggdev/humanize-writing](https://github.com/jpeggdev/humanize-writing) — 8-pass methodology
