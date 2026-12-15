# claude-marketplace

Private plugin marketplace synced into Claude Enterprise.

## Layout
- `.claude-plugin/marketplace.json`: catalog of plugins
- `plugins/<name>/`: one folder per plugin, each with `.claude-plugin/plugin.json` and `skills/<skill>/SKILL.md`
- `settings/managed-settings.json`: Claude Code guardrails to paste into **Organization settings > Claude Code > Managed settings** (replace `your-org`)

## Test locally
```
claude plugin validate .
claude --plugin-dir ./plugins/core-engineering
```

## Sync into claude.ai
Organization settings > Plugins & skills > Add > Sync from GitHub. Set the marketplace Default access to **Not available**, then grant each plugin to a group via Group access.

## Rules
- Changes go through pull requests approved by the CODEOWNERS.
- One plugin per optional skill that may be granted to individuals.
