---
name: repo-audit
description: Inspect OBSIDIAN OS repository state and reconcile documentation with actual implementation before continuing work.
---

# Repository Audit Skill

Use at the start of every new session or before a substantial change.

1. Read CLAUDE.md, HANDOFF.md, PROJECT_STATUS.md, ROADMAP.md and docs/DECISION_LOG.md.
2. Inspect branch, recent commits, changed files and uncommitted work.
3. Inventory source, build scripts, tests and generated artifacts.
4. Compare each claimed feature with actual code and enforcement points.
5. Run only safe, relevant baseline checks.
6. Classify every feature using the repository status vocabulary.
7. Report discrepancies, blockers and the highest-priority next task.
8. Do not modify files during an audit unless explicitly asked.

Never infer that a feature works from a README, UI label or configuration option alone.