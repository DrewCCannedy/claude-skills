# claude-skills

A collection of custom [Claude](https://claude.com/claude-code) skills.

Skills extend Claude with specialized, on-demand capabilities. Each skill lives
in its own directory and is described by a `SKILL.md` file that Claude loads when
the skill is relevant.

## Layout

```
skills/
  <skill-name>/
    SKILL.md        # skill definition (name, description, instructions)
    ...             # optional bundled scripts, templates, references
```

## Installing a skill

Copy (or symlink) a skill directory into your Claude skills folder:

```bash
# Copy
cp -r skills/<skill-name> ~/.claude/skills/<skill-name>

# ...or symlink so it stays in sync with this repo
ln -s "$(pwd)/skills/<skill-name>" ~/.claude/skills/<skill-name>
```

Claude will pick the skill up automatically and invoke it when its description matches your request.

## Skills

| Skill | Description |
|-------|-------------|
| [`new-project`](skills/new-project/) | Bootstrap a fresh project in any stack from its latest official installer — scaffolds official AI tooling, dev tooling (format/lint, pre-commit, GitHub Actions, Dependabot), git, and a GitHub remote, then smoke-tests it. |

## License

[MIT](LICENSE)
