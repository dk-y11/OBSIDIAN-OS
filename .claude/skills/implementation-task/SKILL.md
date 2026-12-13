---
name: implementation-task
description: Implement a bounded OBSIDIAN OS engineering task with tests, minimal scope and accurate status reporting.
---

# Implementation Task Skill

1. Confirm Phase 01 exit gate or verify that the task is explicitly allowed before it.
2. Read relevant architecture and security specifications.
3. Define a small task with acceptance criteria.
4. Inspect existing implementation before editing.
5. Prefer maintained upstream components and minimal dependencies.
6. Implement the smallest correct change; do not add unrequested features.
7. Add unit/integration/security tests appropriate to the change.
8. Run formatting, static checks and tests; inspect actual output.
9. Review the diff for secrets, privilege expansion and unintended scope.
10. Update documentation, status and changelog.
11. Commit only safe, complete work; report unverified items honestly.

Do not format disks, modify firmware, overwrite host OS or perform destructive tests without explicit owner authorization.