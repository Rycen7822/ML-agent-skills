# Security Scan Report

This fork was pruned from the full `scientific-agent-skills` catalog to a 23-skill ML/agent subset.

The previous upstream full-catalog `SECURITY.md` report listed many skills that no longer exist in this fork, so it has been removed to avoid presenting stale scan results as current facts.

To generate a fresh report for the reduced subset, run:

```bash
uv sync --python 3.13
uv run python scan_skills.py
```

Or trigger the `Weekly Security Scan` workflow in GitHub Actions.

Security reminders:

- Agent skills can instruct an AI coding agent to run commands, install packages, call APIs, or modify files.
- Review every retained `skills/<name>/SKILL.md` before installing it.
- Prefer installing only the specific skills needed for the current workflow.