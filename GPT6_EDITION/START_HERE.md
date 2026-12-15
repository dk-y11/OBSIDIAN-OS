# OBSIDIAN OS — GPT-6 Edition

Status: FORK INITIALIZED — DOCUMENTATION AUDIT ONLY  
Created: 2026-12-15

## Purpose

This edition continues the existing OBSIDIAN OS project from `main`. It preserves owner-approved product and security decisions while allowing GPT-6 to reassess implementation architecture, component choices, and engineering plans. It is not a greenfield product redesign.

## Repository and branch

- Repository: `dk-y11/OBSIDIAN-OS`
- Upstream/base branch: `main`
- Edition branch: `edition/gpt-6`
- Fork point: current `main` at branch creation
- Implementation status at kickoff: NOT STARTED
- Current work: read-only baseline review and architecture reconciliation

Do not modify `main` as part of this edition. Do not merge this branch without owner approval.

## Inherited owner-approved decisions

The following decisions are inherited from `docs/DECISION_LOG.md` and the owner interview:

1. Personal security-focused operating system for private data and programming.
2. Threat scope includes malware, malicious applications, network, local and physical attackers, firmware/boot, supply chain, kernel-level threats, insider threats, and APT.
3. Absolute Air-Gap is the default product policy. No default external connectivity, telemetry, or automatic online updates. Physical and firmware limitations must be explicit.
4. Layered encryption for personal files, source code, credentials, keys, application data, logs, temporary data, and storage remnants.
5. Password-only authentication; biometrics disabled; no password recovery and no encryption-key recovery. Loss of required secrets may permanently prevent data access.
6. Per-application isolation, zero-access-by-default, scoped/revocable/auditable file permissions, and default-deny hardware access with explicit authorization.
7. LFS + selected BLFS, hardened Linux kernel, and a Rust security stack where justified. No indiscriminate rewrite in Rust.
8. Secure Boot + Measured Boot + TPM 2.0 on validated hardware. Tamper detection halts normal boot. x86_64 and ARM64 require separate validation.
9. Default-deny data paths and peripherals, local audit, blocking/isolation of policy violations, no telemetry, and no autonomous policy weakening.
10. Hybrid desktop with terminal and dedicated Security Center; monochrome minimal visual direction; Wayland preferred where practical.

### Additional owner-approved storage decision

LUKS Header Backup policy: **B — encrypted header backup**.

This backup is intended to protect against LUKS header metadata damage. It is not a password-recovery mechanism, does not recreate lost unlock secrets, and must not be described as a way to bypass the no-recovery policy. Backup encryption, custody, integrity verification, update timing, and restore testing still require a documented design.

## Engineering authority

GPT-6 may propose or select implementation details when supported by current authoritative sources, threat analysis, compatibility evidence, and tests. GPT-6 must not silently change owner-approved product decisions. Any proposed change to an inherited decision requires explicit owner approval and a new decision-log entry.

## Mandatory safety and quality constraints

- Documentation is not implementation evidence.
- Do not claim tests, hardware support, isolation, encryption, or security audits without reproducible evidence.
- Do not format, repartition, or write to the owner's primary computer.
- Do not modify BIOS/UEFI settings or Secure Boot keys without explicit approval.
- Do not commit credentials, secrets, private keys, or personal data.
- Do not force-push, rewrite history, or modify `main`.
- Keep security controls fail-closed and independently verifiable.
- State assumptions, residual risks, limitations, and evidence.

## Baseline findings at kickoff

Verified through the connected GitHub repository interface on 2026-12-15:

- Repository exists and default branch is `main`.
- Repository visibility was returned as `public`, while `HANDOFF.md` and `PROJECT_STATUS.md` state that it is private. Owner verification is required; no visibility change was made.
- The repository describes itself as pre-development.
- Phase 01 — Architecture and requirements is in progress.
- OS implementation, bootable image, hardware validation, and independent security audit are not started.
- The current `main` branch search returned `main`; the GPT-6 edition branch was created from it.

## Work sequence

1. Reconcile the full Phase 01 documentation and all owner-approved decisions.
2. Identify contradictions, missing threat assumptions, and unresolved product decisions.
3. Separate owner decisions from engineering decisions.
4. Research current authoritative upstream documentation and record versions, dates, and sources.
5. Produce a reviewed architecture, trust-boundary model, data-flow model, key hierarchy, boot design, network policy, isolation/DLP design, storage decision, hardware matrix, risk register, and test strategy.
6. Request owner review at the Phase 01 exit gate.
7. Begin implementation only after the gate is satisfied and approved.

## Current status

No operating-system code has been written by this kickoff. No implementation tests have been run. No security control is claimed as implemented or verified.
