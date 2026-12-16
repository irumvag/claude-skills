# Contributing

Thanks for helping improve these skills!

## Ways to contribute
- Fix mistakes or unclear instructions in an existing skill
- Add recipes / references (e.g. a new motion pattern in `web-craft/references/motion.md`)
- Propose a new skill (open an issue first using the **New skill** template)

## Workflow
1. Fork the repo and create a branch: `git checkout -b feat/<skill>-<short-topic>`
2. Make your change (see rules below)
3. Test it locally: copy the skill to `~/.claude/skills/` and run it in Claude Code on a real task
4. Commit with [Conventional Commits](https://www.conventionalcommits.org/): `feat(web-craft): add marquee recipe`, `fix(pptx-pitch): ...`, `docs: ...`
5. Open a pull request and fill in the template

## Skill rules
- Folder name = `name` in frontmatter, kebab-case, under `skills/`
- `SKILL.md` must start with YAML frontmatter containing `name` and `description`
- `description` says **what** the skill does and **when** to use it (it's how Claude decides to load it)
- Keep `SKILL.md` short (< ~300 lines); move detail to `references/*.md` and link to it
- Each skill has a `README.md` with a one-paragraph summary and the invoke command
- Code snippets must run; prefer modern, dependency-light code
- Don't copy copyrighted text, brand assets or code from other sites — describe patterns in your own words
- No personal data (emails, phone numbers, keys) in any file
- Update the skills table in the root `README.md` when adding a skill

## Bump versions
Change `metadata.version` in the skill's frontmatter (semver) and add a line to `CHANGELOG.md`.

## Reviews
A maintainer reviews every PR. CI checks that every `SKILL.md` has valid frontmatter. Be patient and kind — see the [Code of Conduct](CODE_OF_CONDUCT.md).
