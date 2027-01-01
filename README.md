# khoobsoorat

Agent skills for designing interfaces. They work with any AI agent that reads skills. *Khoobsoorat* is Urdu for "beautiful".

## Skills

| Skill | What it does |
| --- | --- |
| [form-ui](plugins/form-ui) | Designs forms that read clearly and feel responsive: floating labels, thumb-sized targets, a vertical spacing rhythm, motion that keeps people oriented, and a submit button that follows progress. |

## Install

One command installs a skill into any AI agent that reads skills: Claude Code, Cursor, Codex, GitHub Copilot, Gemini CLI, Windsurf, OpenCode and more.

```
npx skills add meesa-makes-sense/khoobsoorat --skill form-ui
```

khoobsoorat is a collection, not one bundle. Each skill installs on its own: `--skill form-ui` installs only form-ui and nothing else from this repo. Swap in the name of any skill from the table above to install just that one.

The command detects the agents on your machine and asks where to install. Useful options:

```
npx skills add meesa-makes-sense/khoobsoorat --skill form-ui -g       # every project, not just this one
npx skills add meesa-makes-sense/khoobsoorat --skill '*'              # all skills in this repo at once
npx skills add meesa-makes-sense/khoobsoorat --list                   # see what's available first
```

To get updates later:

```
npx skills update
```

Needs Node.js 22.20 or later.

### By hand

Each skill is a plain folder with a `SKILL.md`. Copy `plugins/<skill>/skills/<skill>/` into your agent's skills folder, for example `~/.claude/skills/` or `~/.cursor/skills/`.

## Layout

```
.claude-plugin/marketplace.json     list of every plugin in this repo
plugins/<skill>/
├── .claude-plugin/plugin.json      plugin manifest
├── README.md
└── skills/<skill>/
    ├── SKILL.md
    └── references/                 detail the skill loads when it needs it
```

## License

[Apache 2.0](LICENSE)
