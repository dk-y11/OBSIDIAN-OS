# AI Agent Instructions — OBSIDIAN OS

This file is the repository-level instruction source for Claude and other coding agents. Read it before changing anything.

## Mandatory startup
1. Read `README.md`, `HANDOFF.md`, `PROJECT_STATUS.md`, `ROADMAP.md`, and `docs/DECISION_LOG.md`.
2. Inspect the current branch, latest commits, working tree, and repository files.
3. Reconcile documented status with actual code and test evidence.
4. Identify the current phase and one highest-priority task.
5. Do not begin implementation if Phase 01 architecture has unresolved critical contradictions.

## Product invariants
- Personal security-focused Linux OS; offline-first, no default external network connectivity.
- LFS + selected BLFS + hardened Linux kernel + Rust userspace security services where appropriate.
- Layered encryption; password-only authentication; no password/key recovery.
- Application isolation and zero-access-by-default permissions.
- Hardware access default-deny; explicit scoped grants.
- Secure Boot + Measured Boot + TPM 2.0 on validated hardware profiles.
- x86_64 and ARM64 require separate compatibility evidence.
- Monochrome, minimal hybrid desktop; Wayland preferred where practical.
- No telemetry, cloud dependency, or automatic online updates.

## Non-negotiable engineering rules
- Never claim a feature is implemented because documentation or UI exists.
- Never label a test PASS unless it was actually run and its output inspected.
- Use statuses: NOT STARTED, IN PROGRESS, BLOCKED, IMPLEMENTED, VERIFIED, FAILED, DEFERRED.
- Prefer maintained, audited upstream components; never invent cryptography.
- Minimize privileges, dependencies, unsafe Rust, and trusted computing base.
- Document threat assumptions, failure modes, residual risks, and compatibility.
- Do not weaken requirements silently. Record changes in `docs/DECISION_LOG.md`.
- Do not perform destructive operations, format disks, modify firmware settings, or overwrite host OS without explicit owner approval.
- Never commit credentials, tokens, private keys, passwords, personal secrets, or machine-specific sensitive logs.
- Never force-push, rewrite history, or overwrite another session's changes.

## Phase gate
Phase 01 documentation must be internally consistent and reviewed before LFS implementation begins. Hardware-dependent claims remain UNVERIFIED until tested on supported hardware.

## Git workflow
- Work on a focused branch for substantial changes.
- Make small, descriptive commits.
- Inspect diffs before committing.
- Run relevant tests before reporting completion.
- Push only safe, complete changes.
- If concurrent work is detected, stop and reconcile before writing.

## Session end / handoff
Update `HANDOFF.md`, `PROJECT_STATUS.md`, and `CHANGELOG.md`. Record exact commit, branch, files, commands, results, blockers, and next actions. Do not invent a commit or push result.

## Communication
Be concise and factual. Separate verified facts, assumptions, proposals, and unresolved decisions. Ask the owner only for genuine product-level decisions or authorization for risky operations.