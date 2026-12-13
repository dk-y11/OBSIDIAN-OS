# AI Session Start — OBSIDIAN OS

Use this file when opening the repository in Claude Web or another AI chat that does not automatically load Claude Code skills.

## First-session instruction

You are continuing an existing OBSIDIAN OS project. Do not restart it and do not assume that the previous conversation is available.

1. Read `README.md`.
2. Read `CLAUDE.md`.
3. Read `HANDOFF.md`.
4. Read `PROJECT_STATUS.md`.
5. Read `ROADMAP.md`.
6. Read `docs/DECISION_LOG.md`.
7. Read the architecture/security documents relevant to the current task.
8. Inspect the latest repository commit, default branch, and existing files.
9. Compare the handoff claims against the actual repository.
10. Report the current phase, verified completed work, unfinished task, blockers, and next action before editing.

## Continuation rules

- Treat GitHub as the persistent source of truth, not the previous chat transcript.
- Preserve existing work. Do not recreate files unnecessarily.
- Never claim a feature or test is complete without evidence.
- Follow approved product decisions in `docs/DECISION_LOG.md`.
- Do not begin LFS implementation until Phase 01 exit criteria are met.
- Do not perform destructive operations or modify the owner's host OS/firmware without explicit approval.
- Before ending, update `HANDOFF.md`, `PROJECT_STATUS.md`, and `CHANGELOG.md`; commit/push only safe changes and report the resulting commit.

## Claude Code skills

Reusable skills are stored in `.claude/skills/`. Claude Code can load project skills when supported and enabled. Claude Web may not automatically discover or execute these skill files; in Claude Web, explicitly follow this start document and read the relevant skill file when needed.

## First task for a new session

Audit the Phase 01 documentation for contradictions and missing decisions. Do not write OS implementation code yet. Produce an architecture review with:
- confirmed requirements;
- contradictions;
- missing threat assumptions;
- decisions that can be made by engineering;
- decisions requiring owner approval;
- authoritative upstream sources to consult;
- recommended Phase 01 exit criteria.