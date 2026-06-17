# Project Claude Code Skills

Vendored skills available in every Claude Code session for this repo (including
Claude Code on the web, where `~/.claude/plugins` is not persisted).

## `ui-ux-pro-max`
UI/UX design intelligence (styles, color palettes, font pairings, UX guidelines,
chart types across many stacks). Self-contained: `SKILL.md` + `scripts/` + `data/`.
The search script requires Python 3:

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system
```

Source: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (MIT).

## `code-review` and `autofix` (CodeRabbit)
AI code review and PR review-thread autofix workflow powered by CodeRabbit.

> **Prerequisite:** these skills drive the CodeRabbit CLI. Install and
> authenticate it before use:
> ```bash
> curl -fsSL https://cli.coderabbit.ai/install.sh | sh
> coderabbit auth login
> ```

Also installed: `../commands/coderabbit-review.md` (`/coderabbit-review`) and
`../agents/code-reviewer.md`.

Source: https://github.com/coderabbitai/skills (MIT).
