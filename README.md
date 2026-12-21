# AIWS Skills

**English** · [Español](README.es.md)

Eight optional domain Skills for AI coding agents, in the [Agent Skills](https://agentskills.io) format (a folder with a `SKILL.md` whose frontmatter carries `name` and `description`). They were split out of [AIWS](https://github.com/icacerescai/aiws), a lightweight system for working with agents, so that AIWS stays small. They also work without it: any agent that reads Agent Skills can use them.

| Skill | Use it for |
|---|---|
| `aiws-development` | Implementing, debugging, reviewing and testing software changes |
| `aiws-infrastructure` | Service operations, deployment, reliability and incident recovery |
| `aiws-cybersecurity` | Scoped threat modeling, access review and hardening |
| `data-analysis` | Descriptive analytics, BI, metric definitions and dashboards |
| `data-dictionary` | Evidence-backed dictionaries of source and transformed data |
| `data-engineering` | Pipelines, incremental loads, dimensional models, data quality |
| `data-science` | Statistical inference, experiments and predictive models |
| `presentation-design` | Presentation briefs and slide plans built as editable decks |

Each Skill is a folder under [`skills/`](skills/). None of them grants permission by itself: they inherit the permissions, repository rules and human approvals of the project that uses them.

## Install

Copy the folders you want into the skills directory your agent reads, for example `.claude/skills/` (Claude Code) or `.agents/skills/` in a project, or the user-level equivalent:

```bash
git clone https://github.com/icacerescai/aiws-skills
cp -r aiws-skills/skills/data-analysis .claude/skills/
```

The Skills mention "AIWS Orchestration" as the owner of mission planning and human approvals. Read that as the AIWS Skill of that name if you use AIWS, or as your own project rules otherwise.

## Checks

[`evals/`](evals/) holds a `validate.py` per Skill (structure, portability, fixtures and rule anchors) plus a few unit tests. They need only Python 3 and the standard library. Run them from the repository root:

```bash
python -B evals/data-analysis/validate.py
python -B evals/it-triad/validate.py
```

CI runs all of them on every pull request. These checks are deterministic: they do not prove how an agent behaves.

## License

[MIT](LICENSE).
