# pptx-design — PowerPoint Design Skill for Claude Code

A Claude Code skill for building and reviewing PowerPoint presentations, based on Bridge Program academic standards (Lesson 11: Preparing a Presentation).

**Author:** irumvag

---

## What it covers

| Subcommand | Topic |
|------------|-------|
| `/pptx-design structure` | Slide count, point form, hooks, audience |
| `/pptx-design design` | Fonts, colors, animation, layouts |
| `/pptx-design data` | Graphs, tables, pictures |
| `/pptx-design referencing` | In-slide citations and reference lists |

---

## Install on any machine

Skills are local — copy this folder to every machine where you use Claude Code:

```bash
# Clone the repo
git clone https://github.com/irumva223000471/claude-skills.git

# Copy the skill into Claude's skills directory
cp -r claude-skills/pptx-design ~/.claude/skills/
```

Then restart Claude Code (or open a new session) — the skill loads automatically.

---

## Usage

```
/pptx-design                    # full guide (all four topics)
/pptx-design structure          # slide structure and content rules
/pptx-design design             # fonts, colors, animation
/pptx-design data               # graphs, tables, pictures
/pptx-design referencing        # citations and reference list
```

---

## Files

```
pptx-design/
├── SKILL.md                    ← skill definition (loaded by Claude)
├── README.md                   ← this file
└── references/
    ├── structure.md
    ├── design.md
    ├── data.md
    └── referencing.md
```
