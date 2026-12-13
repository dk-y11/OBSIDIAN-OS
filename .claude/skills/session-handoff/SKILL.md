---
name: session-handoff
description: Prepare a verified GitHub handoff so another independent AI session can continue OBSIDIAN OS safely.
---

# Session Handoff Skill

1. Stop starting new tasks and safely pause unfinished work.
2. Inspect git status and current branch.
3. Run relevant tests for completed changes.
4. Separate complete, incomplete, failed and unverified work.
5. Check staged and unstaged diffs for secrets and sensitive data.
6. Commit/push only safe, complete work; never force-push.
7. Update HANDOFF.md with exact branch, commit, files, tests, blockers and next actions.
8. Update PROJECT_STATUS.md and CHANGELOG.md.
9. Verify the remote commit exists before saying it was pushed.
10. Leave explicit instructions for the next session to inspect repository state before coding.

Never invent test results, commits, pushes or completed tasks.