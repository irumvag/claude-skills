---
name: pptx-pitch
description: Pitch an invention and write its justification, from Bridge Program Lesson 8 (Pitching and Writing a Justification) — pitch outline (problem with a hook, solution, tech, conclusion), the justification paragraph (topic sentence, development, evidence, summary), linking words, and IEEE-style referencing. Use with pptx-design when building a pitch deck.
argument-hint: "[outline|justify|linking|referencing] [topic]"
metadata:
  author: irumvag
  version: "1.0.0"
---

# Pitch and Justification Skills

Pitch an idea in a short presentation, and justify why it is needed in writing — based on Bridge Program Lesson 8: Pitching and Writing a Justification.

<args>$ARGUMENTS</args>

## When to Use

- Planning or reviewing a pitch deck for an invention or project
- Checking that a deck follows problem → solution → tech → conclusion
- Writing the justification: WHY the problem exists, with evidence
- Turning research findings into a topic sentence and a paragraph
- Citing sources in the text and in a reference list

Pair it with `pptx-design`: **pptx-pitch decides what the deck says and in what order; pptx-design decides how each slide looks.**

## Subcommands

| Subcommand | Description | Reference |
|------------|-------------|-----------|
| `outline` | Pitch outline: problem (hook), solution, tech, conclusion | `references/outline.md` |
| `justify` | Justification paragraph: topic sentence → development → evidence → summary | `references/justify.md` |
| `linking` | Linking words that join the paragraph's sentences | `references/linking.md` |
| `referencing` | In-text [n] citations and the reference list (IEEE style) | `references/referencing.md` |

## Core Rules (Always Apply)

1. **Four parts, in order:** the problem → the solution → the tech → conclusion.
2. **Open with a hook:** a question, a task, a story, or a surprising fact or statistic.
3. **Link every feature back to a benefit** for the customer or user.
4. **Justify WHY the problem exists** — an investor needs an explanation and evidence.
5. **Every fact from research carries a reference:** [n] in the text, full entry in the reference list at the end.
6. **End in a memorable way:** summarise each section in one line, then close.

## Routing

1. Parse subcommand from `$ARGUMENTS` (first word).
2. Load corresponding `references/{subcommand}.md`.
3. Execute with remaining arguments (the topic or the deck / draft to work on).
4. If no subcommand, load all four reference files and apply holistically: outline the pitch, write the justification paragraph, check the linking words and the references.

## Output

- **For a deck:** a slide-by-slide outline under the four section headings (one message per slide), the hook on the first slide, and the reference list slide last. Long explanations go in the speaker notes, not on the slide.
- **For a justification:** one paragraph labelled sentence by sentence (topic, development, example/evidence, summary), followed by its reference list.
- **For a review:** what is missing or out of order, quoted against the rules above, with the fix for each.
