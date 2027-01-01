# khoobsoorat

Agent skills for designing interfaces, packaged as Claude Code plugins. *Khoobsoorat* is Urdu for "beautiful".

## Skills

| Skill | What it does |
| --- | --- |
| [form-ui](plugins/form-ui) | Designs forms that read clearly and feel responsive: floating labels, thumb-sized targets, a vertical spacing rhythm, motion that keeps people oriented, and a submit button that follows progress. |

## Install

Add this repo as a plugin marketplace once:

```
claude plugin marketplace add meesa-makes-sense/khoobsoorat
```

Then install any skill from the table:

```
claude plugin install form-ui@khoobsoorat
```

Inside Claude Code you can use the slash commands instead: `/plugin marketplace add meesa-makes-sense/khoobsoorat`, then `/plugin install form-ui@khoobsoorat`.

To get new skills and updates later:

```
claude plugin marketplace update khoobsoorat
```

### Without the plugin system

Each skill is a plain folder with a `SKILL.md`. Copy `plugins/<skill>/skills/<skill>/` into `~/.claude/skills/` (every project) or `<project>/.claude/skills/` (one project). Other agents that read skills can use the same folder.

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
