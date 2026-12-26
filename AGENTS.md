# AGENTS.md

## Git Workflow

- Overrides the topic-branch and push approval rules in `git-pr-workflow`: always commit and push directly to `master` in this repository.
- Keep commit subjects concise (under 50 characters).
- Split commits by changed configuration (one commit per app/config area).
- Delete backup files (e.g., `*.bak.*`) before pushing; only commit and push after new configs are tested.
- Do not create standalone commits for Omarchy theme changes, as they are temporary and change frequently.
