# Prompt log

One file per session or branch: `<YYYY-MM-DD>_<short-description>.md`. The newest file's **Handoff** is where the next agent starts. Redact secrets and personal data before committing. Full rules: `guides/project-memory.md` in kadeep47/agents-workflow.

```markdown
# <What this session was about>

- **Date:** YYYY-MM-DD
- **Tool and model:** e.g. Claude Code, Opus 5.6
- **Branch / PR:** …

## Prompts
1. > My exact words, redacted only where needed
2. > The next prompt, correction or change of mind

## Approach
What was tried, what failed, why it ended up this way.

## Outcome
What changed. Links to commits, decisions and changelog entries.

## Handoff
Done / not done / not verified / next step.
```
