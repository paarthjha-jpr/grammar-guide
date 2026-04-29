---
name: grammar-guide
description: Use when generating or restructuring grammar chapters into a sectioned-story + interleaved-MCQ + flow-array format. Two modes — (A) reformat an existing chapter the user provides, or (B) create a new chapter from a topic + grammar focus. Outputs structured JSON; storage is the user's responsibility.
---

# Grammar Guide Skill

Generate grammar-chapter content as a sectioned narrative story interleaved with MCQ checkpoints and speaking exercises. The output is a single JSON document that any downstream renderer can consume.

## When to use

This skill runs in one of two modes:

- **Mode A — Reformat**: The user has an existing chapter (textbook story, prose, or partial JSON) and wants it restructured into the standard format.
- **Mode B — Create**: The user gives a topic, a grammar focus, and (optionally) a target audience. The skill writes a brand-new chapter from scratch.

If the user's request is ambiguous about which mode they want, ask once before generating.

---

## What this produces

A single JSON object with three top-level content fields and a few metadata fields:

```json
{
  "chapter_name": "Handicrafts",
  "grammar_focus": "Nouns, Pronouns and Adjectives",
  "sections": { "beginning": {...}, "continuation_1": {...}, "continuation_2": {...}, "ending": {...} },
  "mcqs":     { "set_1": [...], "set_2": [...] },
  "flow":     [ { "type": "story", "id": "beginning" }, ... ]
}
```

`sections` holds the four story parts. `mcqs` holds two grammar-MCQ sets. `flow` is the index that drives display order — the renderer iterates through it to lay out the chapter.

The output is written to a JSON file (default: `<chapter-name>.json` in the working directory) using the Write tool. The skill does **not** push to any database — that's the caller's job.

---

## Chapter flow

```
Story Beginning
    -> 2 MCQs (grammar, based on beginning content)
    -> Story Continuation 1
    -> Quick Exercise (short speaking task)
    -> Story Continuation 2
    -> 3 MCQs (grammar, based on continuation content)
    -> Story Ending
    -> Full Exercise (longer speaking task)
```

This sequence is encoded in the `flow` array, so the renderer can reorder steps without touching content.

---

## Inputs

### Mode A — Reformat
The user provides any of:
- The full original story (prose, scanned pages, or text)
- A chapter name and grammar focus
- An audience (grade level, region, or "default" — see Adaptation below)

If audience or grammar focus is missing, ask before generating.

### Mode B — Create
The user provides:
- A topic (e.g. "handicrafts," "agriculture," "monsoon week in a hill village")
- A grammar focus (e.g. "Nouns, Pronouns and Adjectives")
- A chapter name (optional — derive one if absent)
- An audience (optional — see Adaptation below)

---

## Process

### Step 1 — Establish source material

**Mode A**: Read the original chapter thoroughly. Extract:

| Element | What to extract |
|---------|-----------------|
| Characters | Names, roles, relationships |
| Setting | Location, time period, context |
| Plot arc | Beginning, complications, resolution |
| Theme | Central topic |
| Grammar moments | Sentences that naturally demonstrate the target grammar |
| Cultural context | Local references, traditions, idiom |

**Mode B**: Invent the same elements from the topic. Choose names, a setting, and a small cast that fit the audience and topic naturally. Sketch a short plot arc before writing prose.

### Step 2 — Write the sectioned story (600–800 words total)

Split the narrative into four sections.

| Section | ID | Words | Purpose |
|---------|----|-------|---------|
| Beginning | `beginning` | 150–200 | Introduce characters, setting, situation. Hook the reader. |
| Continuation 1 | `continuation_1` | 150–200 | Develop the story. Introduce a challenge or new element. |
| Continuation 2 | `continuation_2` | 150–200 | Deepen the plot. Build toward resolution. |
| Ending | `ending` | 100–150 | Resolve. Satisfying conclusion. |

Each section uses the **block-based format**:

```json
{
  "blocks": [
    { "type": "text", "text": "The morning sun filtered through..." }
  ]
}
```

Always emit `{ "type": "text", "text": "..." }` blocks. Never the legacy `{ "content": "..." }` shape. Designers can later add `image-text` blocks alongside text blocks (see Block format reference below) — the skill itself emits text-only blocks.

**Writing guidelines:**
- Each section must feel complete enough to pause after — MCQs and exercises happen *between* sections.
- Embed target grammar structures densely and naturally throughout the prose.
- Keep characters, setting, and tone consistent across sections.
- Use dialogue where natural.
- Show, don't tell — demonstrate grammar through usage, not exposition.
- Vary sentence length and structure.
- End sections at natural pause points, not mid-thought cliffhangers.
- Read like a short story, not a textbook.

**Critical:** Students must encounter target grammar organically in prose *before* being tested on it.

### Step 3 — Create grammar MCQs (5 total)

Five MCQs, each with four options and exactly one defensibly correct answer.

- **Set 1 (2 MCQs):** Tied to the `beginning` section.
- **Set 2 (3 MCQs):** Tied to `continuation_1` and `continuation_2`.

Each MCQ tests a **grammar concept** through **story context**:

```json
{
  "id": "mcq_1",
  "question": "Choose the correct word: 'There wasn't _____ dye left in the pot.'",
  "options": ["many", "much", "few", "a lot"],
  "correct": 1,
  "grammar_concept": "Much vs Many",
  "explanation": "'Dye' is something we cannot count, so we use 'much' with it. We use 'many' for things we can count, like blocks or patterns.",
  "story_reference": "beginning"
}
```

**Field reference:**
- `id` — Unique identifier (`mcq_1` … `mcq_5`).
- `question` — Short, direct. Ideally a fill-in-the-blank using a story sentence.
- `options` — Exactly 4 strings, 1–5 words each. Only one is correct.
- `correct` — Zero-based index of the correct option (0–3).
- `grammar_concept` — Short label for what's being tested.
- `explanation` — 1–2 friendly sentences. Teach the rule like a teacher, not a textbook.
- `story_reference` — Which section the MCQ pulls from (`beginning`, `continuation_1`, or `continuation_2`).

#### Language simplicity rules

These are non-negotiable. The MCQs must be instantly understandable.

1. **Short questions** — 1–2 lines max. Get to the point. Prefer fill-in-the-blank with a sentence from the story.
2. **Short options** — Each 1–5 words. Never paragraph-length options. Students should scan all four in seconds.
3. **No grammar jargon in questions** — Do not use "reflexive pronoun," "superlative form," "reciprocal," "determiner," "uncountable noun" in the question text. Just ask them to pick the right word/sentence.
4. **Jargon only in explanations** — After they answer, the explanation can introduce the grammar term. That's where learning happens.
5. **One sentence from the story** — Take a story sentence (or a slight variation), put a blank in it, give 4 short options. This is the default format — use it for at least 3–4 of the 5 MCQs.
6. **No "which type of X is Y"** — Never ask students to classify or categorise grammar. Ask them to *use* grammar correctly.
7. **Simple explanation language** — Friendly teacher voice. "We use X when…" not "X is employed in contexts where…"

#### Good vs bad MCQ examples

| BAD (too complex) | GOOD (simple) |
|---|---|
| "What is the difference between 'few' and 'a few' as determiners?" | "Dadu said: 'Only _____ blocks are carved fresh.' Which fits better?" — options: `few` / `a few` / `little` / `a little` |
| "'Himself' is reflexive, 'each other' is reciprocal — which statement is correct?" | "He taught _____ this craft when he was young." — options: `himself` / `herself` / `themselves` / `each other` |
| "Why does 'authentic' use 'most' while 'neat' uses '-est' for the superlative form?" | "Dadu's prints are the _____ in the district." — options: `more finer` / `most finest` / `finest` / `finer` |

#### Other MCQ design rules

1. **Unambiguous** — Exactly one defensible answer. No "could be either."
2. **Grammar-focused** — Tests a grammar rule, not reading comprehension.
3. **Story-contextual** — Uses sentences/situations from the story.
4. **Plausible distractors** — Wrong options are common student mistakes, not absurd ones.
5. **Varied concepts** — Each MCQ tests a *different* grammar concept. No repeats inside a chapter.
6. **No trick questions** — Straightforward grammar application.

#### Distractor design

For each wrong option, ask: *"Would a real student in this audience pick this?"* Good distractors come from:
- Overgeneralising a rule (adding `-s` to the wrong part of a compound noun)
- Confusing similar words (much/many, few/a few, himself/each other)
- Using the wrong form (more finer, most prettiest — double comparatives)
- Mother-tongue interference common in the target audience (e.g. "myself" instead of "I")

### Step 4 — Assemble the flow array

```json
[
  { "type": "story", "id": "beginning" },
  { "type": "mcq_set", "id": "set_1" },
  { "type": "story", "id": "continuation_1" },
  { "type": "quick_exercise" },
  { "type": "story", "id": "continuation_2" },
  { "type": "mcq_set", "id": "set_2" },
  { "type": "story", "id": "ending" },
  { "type": "full_exercise" }
]
```

**Entry types:**
- `story` — Renders a story section. `id` maps to a key in `sections`.
- `mcq_set` — Renders a set of MCQs. `id` maps to a key in `mcqs`.
- `quick_exercise` — Triggers a short speaking exercise.
- `full_exercise` — Triggers a longer speaking exercise.

The flow array is the single source of truth for content order. Reordering or extending the chapter only requires editing this array.

### Step 5 — Write the JSON file

Write the assembled object to `<chapter-name>.json` (kebab-case from the chapter name) in the current working directory using the Write tool. Print the path to the user when done.

If the user has indicated a different storage strategy (their own DB, a CMS, etc.), hand them the JSON and let them route it.

---

## Complete output schema

```json
{
  "chapter_name": "string",
  "grammar_focus": "string",
  "sections": {
    "beginning":      { "blocks": [{ "type": "text", "text": "..." }] },
    "continuation_1": { "blocks": [{ "type": "text", "text": "..." }] },
    "continuation_2": { "blocks": [{ "type": "text", "text": "..." }] },
    "ending":         { "blocks": [{ "type": "text", "text": "..." }] }
  },
  "mcqs": {
    "set_1": [
      { "id": "mcq_1", "question": "...", "options": ["...","...","...","..."], "correct": 0, "grammar_concept": "...", "explanation": "...", "story_reference": "beginning" },
      { "id": "mcq_2", "question": "...", "options": ["...","...","...","..."], "correct": 0, "grammar_concept": "...", "explanation": "...", "story_reference": "beginning" }
    ],
    "set_2": [
      { "id": "mcq_3", "question": "...", "options": ["...","...","...","..."], "correct": 0, "grammar_concept": "...", "explanation": "...", "story_reference": "continuation_1" },
      { "id": "mcq_4", "question": "...", "options": ["...","...","...","..."], "correct": 0, "grammar_concept": "...", "explanation": "...", "story_reference": "continuation_2" },
      { "id": "mcq_5", "question": "...", "options": ["...","...","...","..."], "correct": 0, "grammar_concept": "...", "explanation": "...", "story_reference": "continuation_2" }
    ]
  },
  "flow": [
    { "type": "story", "id": "beginning" },
    { "type": "mcq_set", "id": "set_1" },
    { "type": "story", "id": "continuation_1" },
    { "type": "quick_exercise" },
    { "type": "story", "id": "continuation_2" },
    { "type": "mcq_set", "id": "set_2" },
    { "type": "story", "id": "ending" },
    { "type": "full_exercise" }
  ]
}
```

---

## Block format reference (for downstream renderers)

The skill emits text-only blocks. A renderer or designer can later replace any `text` block with an `image-text` block to add illustration. Both shapes are valid content blocks.

**Single image (legacy, still supported):**
```json
{
  "type": "image-text",
  "image": { "src": "chapter-images/1/girl.png", "alt": "Girl" },
  "image_position": "left",
  "image_size": "s5",
  "text": "..."
}
```

**Multi-image:**
```json
{
  "type": "image-text",
  "images": [
    { "src": "chapter-images/1/banner.png", "alt": "Banner", "position": "top",  "size": "l6" },
    { "src": "chapter-images/1/girl.png",   "alt": "Girl",   "position": "left", "size": "s4" }
  ],
  "text": "..."
}
```

**Positions:** `left`, `right`, `top`, `bottom`. Top/bottom render above/below the text. Left/right float beside the text.

**Sizes:**
- Portrait `s1`–`s10`: square or tall, width scales 50px–480px (mobile→desktop)
- Landscape `l1`–`l10`: 3:2 ratio, width scales 75px–720px (mobile→desktop)
- `full`: 100% width

---

## Design principles

1. **Story-first.** The narrative reads like a short story, not a textbook. Grammar is embedded, not announced.
2. **Contextual MCQs.** Every MCQ uses story sentences/situations. Students recognise the context from what they just read.
3. **Flow-driven.** The `flow` array is the single source of truth for ordering.
4. **Modular sections.** Story sections and MCQ sets are stored independently. The flow array links them.
5. **No grade mentions in content.** Internal calibration only — students never see a grade label.
6. **No emojis** anywhere in content.
7. **Grammar density.** Story sections should be saturated with target grammar examples — students see many natural uses before the test.

---

## Adaptation

The skill defaults to an **Indian CBSE Grade 6–8** voice — Indian names, places, family dynamics, and distractors that map to common Indian-English learner errors. This is the audience the skill was originally calibrated for.

To adapt for a different audience:
- Swap names and places to fit the locale.
- Adjust register (e.g. older students → longer sentences, more abstract themes).
- Recalibrate distractors to common errors in the target population.
- Keep the structural rules (4 sections, 5 MCQs, flow array) — those are audience-independent.

If the user supplies an explicit audience or cultural context, follow it. If not, use the default.

---

## Validation checklist

Run through this before handing the JSON back.

### Story sections
- [ ] Total word count is 600–800 across all four sections
- [ ] `beginning` is 150–200 words
- [ ] `continuation_1` is 150–200 words
- [ ] `continuation_2` is 150–200 words
- [ ] `ending` is 100–150 words
- [ ] Each section ends at a natural pause point
- [ ] Target grammar structures appear organically in the prose
- [ ] Characters and setting are consistent across sections
- [ ] No emojis, no grade mentions

### MCQs
- [ ] Exactly 5 MCQs (2 in `set_1`, 3 in `set_2`)
- [ ] Each MCQ has exactly 4 options
- [ ] Each MCQ has exactly one defensibly correct answer
- [ ] `correct` index (0–3) points to the right option
- [ ] Each MCQ tests a *different* grammar concept
- [ ] All MCQs use story context (characters, sentences, situations)
- [ ] `set_1` MCQs reference `beginning`
- [ ] `set_2` MCQs reference `continuation_1` or `continuation_2`
- [ ] No grammar jargon in questions; jargon only in explanations
- [ ] Distractors are plausible learner mistakes

### Flow
- [ ] Flow array has exactly 8 entries
- [ ] Order: `story(beginning)` → `mcq_set(set_1)` → `story(continuation_1)` → `quick_exercise` → `story(continuation_2)` → `mcq_set(set_2)` → `story(ending)` → `full_exercise`
- [ ] All `id` references match keys in `sections` / `mcqs`

### Technical
- [ ] `chapter_name` and `grammar_focus` are set
- [ ] `sections`, `mcqs`, `flow` are present and correctly shaped
- [ ] JSON is valid (parses cleanly)

---

## Worked example (abbreviated)

```json
{
  "chapter_name": "Handicrafts",
  "grammar_focus": "Nouns, Pronouns and Adjectives",
  "sections": {
    "beginning": {
      "blocks": [{ "type": "text", "text": "The morning sun filtered through the workshop windows as Aanya walked into her grandfather's block-printing studio in Bhuj. Wooden blocks of every size lined the shelves — some older than her grandmother herself.\n\n\"Dadu, how many blocks do you have?\" she asked, running her fingers over the intricate carvings.\n\n\"I have a few hundred,\" he smiled, \"but only a few are truly precious. These belonged to my father.\"\n\nHe taught himself this craft when he was younger than Aanya. Now, watching her curiosity, he reminded himself why this work mattered. The artisans in the village had helped each other through difficult times, sharing dyes and techniques with one another." }]
    },
    "continuation_1": {
      "blocks": [{ "type": "text", "text": "Aanya picked up a carved block — it was heavier than she expected. \"This one is more beautiful than the others,\" she said. \"The pattern is the finest I've seen!\"\n\n\"That's the oldest block in our collection,\" Dadu replied proudly. \"Your great-grandmother carved it herself. She was better at carving than anyone in the district.\"\n\nThere wasn't much indigo dye left in the workshop, but there was enough fabric to start a new batch. Dadu explained that few artisans still used natural dyes these days — most had switched to chemical ones. \"A few of us remain,\" he said quietly. \"We keep the old ways alive.\"" }]
    },
    "continuation_2": {
      "blocks": [{ "type": "text", "text": "Aanya watched as Dadu pressed the block onto the cloth with practised precision. Each impression had to align perfectly with the previous one — the passers-by who visited the workshop always marvelled at how the patterns connected seamlessly.\n\n\"Can I try it myself?\" she asked.\n\n\"Of course. But remember — the craft speaks for itself when you give it patience.\"\n\nAanya pressed the block carefully. Her first attempt wasn't perfect, but Dadu encouraged her. \"Every master craftsperson started exactly where you are now. The mothers-in-law of this village used to say: the cloth remembers every hand that touches it.\"" }]
    },
    "ending": {
      "blocks": [{ "type": "text", "text": "By evening, Aanya and her grandfather had created something together — a small piece of Ajrakh fabric that connected them to generations of artisans who had worked with each other to keep this tradition alive. Aanya held it up to the fading light, admiring the deep indigo patterns.\n\n\"This is the most beautiful thing I've ever made,\" she whispered.\n\nDadu placed his hand on her shoulder. \"And it is only the beginning.\"" }]
    }
  },
  "mcqs": {
    "set_1": [
      {
        "id": "mcq_1",
        "question": "Choose the correct word: 'There wasn't _____ dye left in the pot.'",
        "options": ["many", "much", "few", "a lot"],
        "correct": 1,
        "grammar_concept": "Much vs Many",
        "explanation": "'Dye' is something we cannot count (uncountable noun), so we use 'much' with it. We use 'many' for things we can count, like blocks or patterns.",
        "story_reference": "beginning"
      },
      {
        "id": "mcq_2",
        "question": "Fill in the blank: 'She taught _____ the art when she was young.'",
        "options": ["herself", "themselves", "each other", "myself"],
        "correct": 0,
        "grammar_concept": "Reflexive pronouns",
        "explanation": "When one person does something to the same person (she taught she), we use 'herself'. This is called a reflexive pronoun — the action reflects back to the doer.",
        "story_reference": "beginning"
      }
    ],
    "set_2": [
      {
        "id": "mcq_3",
        "question": "Pick the correct sentence:",
        "options": [
          "This block is more finer than that one.",
          "This block is finer than that one.",
          "This block is most fine than that one.",
          "This block is finest than that one."
        ],
        "correct": 1,
        "grammar_concept": "Comparative adjectives",
        "explanation": "When comparing two things, short adjectives add -er: fine → finer. Don't add 'more' as well — 'more finer' is wrong because you're doubling up. Just say 'finer than'.",
        "story_reference": "continuation_1"
      },
      {
        "id": "mcq_4",
        "question": "What is the plural of 'passer-by'?",
        "options": ["passer-bys", "passers-by", "passers-bys", "passer-bies"],
        "correct": 1,
        "grammar_concept": "Compound noun plurals",
        "explanation": "In words like passer-by, the main word is 'passer' (the person who passes). We add -s to that main word: passers-by. Same rule: mother-in-law → mothers-in-law.",
        "story_reference": "continuation_2"
      },
      {
        "id": "mcq_5",
        "question": "Fill in the blank: 'The artisans helped _____ through many seasons.'",
        "options": ["themselves", "himself", "each other", "ourselves"],
        "correct": 2,
        "grammar_concept": "Reciprocal pronouns",
        "explanation": "When two or more people do the same action back and forth, we use 'each other' (for two) or 'one another' (for more than two). The artisans helped each other — they all gave and received help.",
        "story_reference": "continuation_1"
      }
    ]
  },
  "flow": [
    { "type": "story", "id": "beginning" },
    { "type": "mcq_set", "id": "set_1" },
    { "type": "story", "id": "continuation_1" },
    { "type": "quick_exercise" },
    { "type": "story", "id": "continuation_2" },
    { "type": "mcq_set", "id": "set_2" },
    { "type": "story", "id": "ending" },
    { "type": "full_exercise" }
  ]
}
```

---

## Workflow recap

**Mode A — Reformat existing chapter:**
1. Read the source chapter and extract characters, setting, plot arc, grammar moments.
2. Restructure into 4 sections (600–800 words total), preserving voice and key beats.
3. Write 5 MCQs grounded in the rewritten sections.
4. Assemble the flow array.
5. Write the JSON to `<chapter-name>.json` and report the path.

**Mode B — Create new chapter:**
1. From the topic + grammar focus, invent characters, setting, and a plot arc.
2. Write 4 sections (600–800 words total), embedding target grammar densely.
3. Write 5 MCQs grounded in the sections.
4. Assemble the flow array.
5. Write the JSON to `<chapter-name>.json` and report the path.
