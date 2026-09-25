# Agent Skills

A collection of [Agent Skills](https://agentskills.io) — reusable instructions for AI coding agents.

| Skill | Purpose |
| --- | --- |
| `coding` | Clarify the problem, use TDD, commit atomic units of work |
| `conventional-git-commit` | Write commit messages per Conventional Commits 1.0.0 |
| `epistemic-writing` | Present reasoned thinking and concrete emotion clearly |
| `publish-agent-skills` | Validate and publish skills with `gh skill publish` |
| `thoughts-weaver` | Turn jumpy dictated thoughts into a public article |
| `three-level-note-taking` | Distill a text into three levels of notes |

## Install

Install with either CLI. Both read the `skills/*/SKILL.md` layout of this repository, and `<skill>` below is any name in the table above.

### open agent skills CLI — installs from the default branch

```bash
npx skills add HenryZhang-ZHY/agents                  # choose skills interactively
npx skills add HenryZhang-ZHY/agents --skill <skill>  # install one skill
npx skills add HenryZhang-ZHY/agents --list           # list without installing
```

`-g` installs globally instead of into the current project. `-a <name>` picks the target agent.

### GitHub CLI (preview) — resolves to the latest tagged release

```bash
gh skill install HenryZhang-ZHY/agents                 # choose a skill interactively
gh skill install HenryZhang-ZHY/agents <skill>         # install one skill
gh skill install HenryZhang-ZHY/agents <skill>@v1.2.0  # install a specific version
```

`--scope user` installs for your user account instead of the current project. `--agent <name>` picks the target agent.
