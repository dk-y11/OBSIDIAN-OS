# OBSIDIAN OS

**A security-first, offline-first personal Linux operating system.**

OBSIDIAN OS is a pre-development operating-system engineering project built around a custom Linux From Scratch (LFS) foundation, selected BLFS components, a hardened Linux kernel, and a Rust-based userspace security stack.

## Project status

**Current phase:** Phase 01 — Architecture and requirements  
**Implementation status:** Not started  
**Release status:** No release artifacts exist  
**Security audit status:** Not audited

This repository currently contains the project specification, engineering rules, AI handoff protocol, and development workflows. Documentation is not evidence that a security control has been implemented.

## Product goals

- Protect personal files, documents, source code, credentials, and private keys.
- Use layered encryption and an explicitly designed key hierarchy.
- Default to no external network connectivity.
- Enforce application and device permissions using real operating-system controls.
- Use Secure Boot, Measured Boot, and TPM 2.0 on validated hardware profiles.
- Minimize the trusted computing base and unnecessary services.
- Support offline development and controlled offline updates.
- Make security state observable and verifiable.

## Core architecture direction

- Linux From Scratch + selected Beyond Linux From Scratch.
- Hardened Linux kernel.
- Rust security services where appropriate.
- Kernel-enforced isolation and access control.
- Immutable or transactional base-system design.
- Wayland-oriented hybrid desktop and Security Center.
- x86_64 and ARM64 as separate hardware-validation targets.

## Non-goals and limitations

OBSIDIAN OS does not claim perfect security. Software controls cannot fully defend against every compromised firmware, hardware implant, malicious peripheral, physical observation, or compromised kernel scenario. Air-gapping reduces network exposure but does not prevent physical data transfer.

## Repository guide

- `AI_START_HERE.md` — entrypoint for Claude Web and other chat-based AI sessions.
- `CLAUDE.md` — instructions for AI coding agents.
- `HANDOFF.md` — current session handoff.
- `PROJECT_STATUS.md` — verified project status.
- `ROADMAP.md` — phases and gates.
- `docs/` — specifications and engineering decisions.
- `.claude/skills/` — reusable Claude Code project skills.
- `.github/` — contribution and issue workflows.

## Working rule

Read `CLAUDE.md`, `HANDOFF.md`, `PROJECT_STATUS.md`, `ROADMAP.md`, and `docs/DECISION_LOG.md` before making changes. Verify repository state and tests; never infer implementation from documentation.

## License

No license has been selected. All rights are reserved by default unless the owner adds a license.