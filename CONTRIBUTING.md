# Contributing

## Before changes
Read `CLAUDE.md`, `HANDOFF.md`, `PROJECT_STATUS.md`, and the relevant architecture/security documents.

## Change requirements
- Keep changes focused and reviewable.
- Explain the requirement and threat addressed.
- Prefer upstream, maintained components.
- Include tests for behavior changes.
- Document failure modes and residual risks.
- Update status and handoff documents when project state changes.
- Never add secrets, credentials, personal data, or unreviewed binaries.

## Security-sensitive changes
Changes to boot, cryptography, authentication, policy enforcement, kernel configuration, device access, or DLP require explicit threat analysis and tests. Do not merge based solely on a passing build.

## Git
Use descriptive commits and feature branches. Never force-push or rewrite shared history. Do not commit incomplete work as verified.

## Reporting
State what changed, exact tests run, results, and what remains unverified.