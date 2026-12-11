# Ad-ops skills for Claude Code

Two skills for running paid campaigns with an AI agent that has API access:

- **telegram-ads-api**: Telegram Ads through the Ads API (promoteapi.telegram.org). Create, edit, pause and delete ads, budgets, channel targeting, platform policy checks, stop rules.
- **meta-lead-ads**: Meta (Facebook/Instagram) lead-generation campaigns through the Marketing API. Lead-form lead path, launch checklist, creative rules, reading insights correctly, change discipline.

They are written from real launches. Each contains checklists, known API quirks and mistakes to avoid. They do not contain account data, results or product code.

## Install

Copy the folders into your Claude Code skills directory:

```
mkdir -p ~/.claude/skills
cp -r telegram-ads-api meta-lead-ads ~/.claude/skills/
```

If a skill with the same name exists in your skills directory, cp will overwrite it.

Claude Code loads a skill when the task matches its `description`. Project-local install: use `.claude/skills/` inside your repository instead.

## Before you use them

- Keep API tokens in environment variables or a secrets file, never in the skill or the repository.
- Spending money and publishing should stay behind an explicit human approval. The skills are written that way.
- Statements marked **verify** are not confirmed against current docs. Platform APIs change; check the official reference first.
- This is not legal advice. Advertising rules differ by country and platform; read the current platform policies.

## License

MIT, see LICENSE.
