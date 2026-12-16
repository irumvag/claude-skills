---
name: pptx-design
description: PowerPoint presentation design guide covering slide structure, fonts, colors, animation, images, graphs, and referencing — based on Bridge Program academic standards.
argument-hint: "[topic] [slide-count] [audience]"
metadata:
  author: irumvag
  version: "1.0.0"
---

# PowerPoint Design Skills

Academic and professional PowerPoint presentation design, from slide structure to referencing.

<args>$ARGUMENTS</args>

## When to Use

- Building any PowerPoint or slide deck from scratch
- Reviewing or improving an existing presentation
- Choosing fonts, colors, and layouts for slides
- Learning how to structure academic/technical presentations
- Adding graphs, pictures, and references correctly

## Subcommands

| Subcommand | Description | Reference |
|------------|-------------|-----------|
| `structure` | Slide structure and content rules | `references/structure.md` |
| `design` | Visual design — fonts, colors, backgrounds | `references/design.md` |
| `data` | Graphs, tables, and data display | `references/data.md` |
| `referencing` | In-slide citations and reference lists | `references/referencing.md` |

## Core Rules (Always Apply)

1. **1–2 slides per minute** of presentation time.
2. **Point form only** — never full sentences on slides.
3. **4–5 bullet points per slide** maximum.
4. **One clear message per slide.**
5. **Every slide needs a visual** — image, chart, icon, or shape.

## Routing

1. Parse subcommand from `$ARGUMENTS` (first word).
2. Load corresponding `references/{subcommand}.md`.
3. Execute with remaining arguments.
4. If no subcommand, load all four reference files and apply holistically.
