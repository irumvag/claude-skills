# pptx-pitch — Pitch & Justification Skill for Claude Code

A Claude Code skill for pitching an invention and writing its justification, based on Bridge Program academic standards (Lesson 8: Pitching and Writing a Justification). The companion of `pptx-design` (Lesson 11: Preparing a Presentation).

**Author:** irumvag

---

## What it covers

| Subcommand | Topic |
|------------|-------|
| `/pptx-pitch outline` | Pitch outline: problem (hook), solution, tech, conclusion |
| `/pptx-pitch justify` | Justification paragraph: topic sentence, development, evidence, summary |
| `/pptx-pitch linking` | Linking words |
| `/pptx-pitch referencing` | IEEE in-text citations and reference list |

---

## Install on any machine

Skills are local — copy this folder to every machine where you use Claude Code:

```bash
cp -r pptx-pitch ~/.claude/skills/
```

Then restart Claude Code (or open a new session) — the skill loads automatically.

---

## Usage

```
/pptx-pitch                          # full guide (all four topics)
/pptx-pitch outline my-invention     # plan a pitch in the four-part order
/pptx-pitch justify                  # write or review the justification paragraph
/pptx-pitch linking                  # linking words
/pptx-pitch referencing              # citations and reference list
/pptx-pitch outline + /pptx-design   # plan the content, then design the slides
```

---

## Files

```
pptx-pitch/
├── SKILL.md                    ← skill definition (loaded by Claude)
├── README.md                   ← this file
└── references/
    ├── outline.md
    ├── justify.md
    ├── linking.md
    └── referencing.md
```
