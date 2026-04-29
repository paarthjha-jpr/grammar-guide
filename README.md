# Grammar Guide — a Claude skill

A Claude Code skill for generating grammar-chapter content as a **sectioned narrative story** interleaved with **MCQ checkpoints** and **speaking exercises**. The output is a single structured JSON document; storage and rendering are up to you.

Built originally for an Indian CBSE Grade 6–8 voice-practice platform, but the structural rules and MCQ design guidance generalise to any audience.

---

## What it does

Two modes:

- **Mode A — Reformat.** Give it an existing chapter (textbook prose, a story you wrote, scanned pages) and it restructures everything into the standard format.
- **Mode B — Create.** Give it a topic plus a grammar focus and it writes a brand-new chapter from scratch.

Either mode produces the same JSON shape:

```
sections   →  4 story sections (beginning, continuation_1, continuation_2, ending)
mcqs       →  5 grammar MCQs (2 in set_1, 3 in set_2)
flow       →  8-entry array that drives display order
```

The chapter is laid out as:

```
Story Beginning
  → 2 MCQs (grounded in the beginning)
  → Story Continuation 1
  → Quick speaking exercise
  → Story Continuation 2
  → 3 MCQs (grounded in the continuations)
  → Story Ending
  → Full speaking exercise
```

The flow array is the single source of truth for ordering — your renderer iterates through it.

---

## Install

Drop the skill into your Claude Code skills directory:

```bash
git clone https://github.com/paarthjha-jpr/grammar-guide ~/.claude/skills/grammar-guide
```

Or copy `SKILL.md` into `~/.claude/skills/grammar-guide/SKILL.md` manually.

Restart Claude Code (or start a new session) and the skill becomes available — Claude will invoke it whenever a request matches its trigger conditions, or you can invoke it explicitly.

---

## Use it

### Mode A — Reformat existing content

```
I have this chapter on handicrafts. Can you reformat it into the grammar-guide structure?
Grammar focus: Nouns, Pronouns and Adjectives.

[paste the original story text]
```

Claude will read the source, restructure into 4 sections, write 5 grammar MCQs grounded in those sections, assemble the flow array, and write the result to `<chapter-name>.json`.

### Mode B — Create from a topic

```
Create a new grammar chapter for me.
Topic: a monsoon week in a hill village.
Grammar focus: prepositions of place and time.
Audience: Grade 7, Indian CBSE.
```

Claude will invent characters, setting, and plot arc, then go through the same pipeline.

If the request is ambiguous about which mode you want, the skill will ask once.

---

## Output

A JSON file (default name: kebab-cased chapter name, e.g. `handicrafts.json`) with this shape:

```json
{
  "chapter_name": "Handicrafts",
  "grammar_focus": "Nouns, Pronouns and Adjectives",
  "sections": {
    "beginning":      { "blocks": [{ "type": "text", "text": "..." }] },
    "continuation_1": { "blocks": [{ "type": "text", "text": "..." }] },
    "continuation_2": { "blocks": [{ "type": "text", "text": "..." }] },
    "ending":         { "blocks": [{ "type": "text", "text": "..." }] }
  },
  "mcqs": {
    "set_1": [ /* 2 MCQs grounded in `beginning` */ ],
    "set_2": [ /* 3 MCQs grounded in continuations */ ]
  },
  "flow": [
    { "type": "story",         "id": "beginning"      },
    { "type": "mcq_set",       "id": "set_1"          },
    { "type": "story",         "id": "continuation_1" },
    { "type": "quick_exercise"                         },
    { "type": "story",         "id": "continuation_2" },
    { "type": "mcq_set",       "id": "set_2"          },
    { "type": "story",         "id": "ending"         },
    { "type": "full_exercise"                          }
  ]
}
```

A complete worked example is in [`examples/handicrafts.json`](examples/handicrafts.json).

### Story sections

Each section is a `blocks` array. The skill always emits text blocks:

```json
{ "type": "text", "text": "The morning sun filtered through..." }
```

Designers can later swap any text block for an `image-text` block (single image or multi-image, with positioning and size tokens). See `SKILL.md` for the full block-format reference.

### MCQs

Each MCQ has 4 short options (1–5 words each) and exactly one defensibly correct answer. The question is usually a fill-in-the-blank using a sentence directly from the story. Grammar jargon goes in the *explanation*, not the question. Distractors are designed to look like real student mistakes (overgeneralised rules, similar-word confusion, double comparatives, mother-tongue interference).

### Flow

8 entries, fixed order. Reordering or extending the chapter is a matter of editing this array — the renderer doesn't need new code.

---

## Storage

The skill writes a JSON file. Where it goes from there is up to you — Postgres, a CMS, a flat-file CDN, an LMS import, your own pipeline. The skill stays storage-agnostic on purpose.

---

## Adapting for your audience

The skill defaults to an Indian CBSE Grade 6–8 voice — Indian names, places, family dynamics, and distractors that map to common Indian-English learner errors. To adapt:

- Swap names and places to fit the locale.
- Adjust register (older students → longer sentences, more abstract themes).
- Recalibrate distractors to common errors in your target population.
- Keep the structural rules (4 sections, 5 MCQs, flow array) — those are audience-independent.

If you supply an explicit audience or cultural context in your prompt, the skill follows it.

---

## Why this shape?

A few opinions baked into the format:

- **Story-first.** Students see grammar embedded in a real narrative before they're tested on it. The story should read like a short story, not a textbook.
- **Contextual MCQs.** Every MCQ uses sentences and situations from the story they just read. No floating, generic grammar drills.
- **Short, scannable MCQs.** Questions are 1–2 lines, options are 1–5 words. Jargon-free questions, friendly explanations.
- **Modular content, indexed by flow.** Sections and MCQs are stored independently; the flow array links them. Reorder freely.

Full design rules — including the BAD/GOOD MCQ examples, distractor-design guidance, and the validation checklist — are in [`SKILL.md`](SKILL.md).

---

## Validation

Before you ship a chapter, run through the checklist at the bottom of `SKILL.md`. Among other things, it covers:

- Word counts per section (150–200 / 150–200 / 150–200 / 100–150)
- Exactly 5 MCQs (2 in set_1, 3 in set_2), each testing a different grammar concept
- All MCQ `correct` indices point to a valid option
- Flow array has exactly 8 entries with matching `id` references
- No grammar jargon in MCQ questions
- No emojis, no grade mentions in content

---

## License

[MIT](LICENSE).

---

## Contributing

Issues and PRs welcome. The places most likely to benefit from outside contributions:

- Audience presets (different grade levels, regional variants, ESL contexts)
- More worked examples in `examples/`
- Tightening the MCQ design rules with new BAD/GOOD pairs from real classroom use
