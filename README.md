# Claude Skills

A collection of [Claude](https://claude.com) Agent Skills for design work: websites and presentations.

| Skill | Command | What it does |
|---|---|---|
| [web-craft](skills/web-craft) | `/web-craft` | Premium, emotional, 3D and motion-rich websites (Three.js/R3F, GSAP + Lenis, Smooothy, shaders, transitions) |
| [pptx-design](skills/pptx-design) | `/pptx-design` | PowerPoint design: structure, fonts, colours, animation, images, graphs, referencing |
| [pptx-pitch](skills/pptx-pitch) | `/pptx-pitch` | Pitch an invention and write its justification, with IEEE referencing |

## Install

```bash
git clone https://github.com/irumvag/claude-skills.git
cp -r claude-skills/skills/* ~/.claude/skills/
```

Or install one skill: `cp -r claude-skills/skills/web-craft ~/.claude/skills/`.
For a single project, copy into `<project>/.claude/skills/` instead. Restart Claude Code, then type `/web-craft`.

## Structure

```
skills/
  <skill-name>/
    SKILL.md        # frontmatter (name, description) + instructions
    README.md       # short human description
    references/     # detail files loaded on demand
```

## Contributing

Contributions are welcome — new skills, fixes and better references. Read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)
