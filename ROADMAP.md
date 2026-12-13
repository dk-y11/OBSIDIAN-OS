# Development Roadmap

## Phase 01 — Architecture and requirements
Status: IN PROGRESS  
Deliverables: product specification, threat model, trust boundaries, data-flow model, key hierarchy, boot design, network policy, isolation design, DLP design, storage decision, hardware matrix, risk register, test strategy.  
Exit gate: no unresolved critical contradictions; all assumptions and residual risks documented; owner review completed.

## Phase 02 — Repository and build infrastructure
Status: NOT STARTED  
Deliverables: build environment, source provenance, pinned manifests, CI, coding standards, SBOM generation, artifact signing plan, reproducibility strategy.  
Exit gate: clean reproducible documentation/tooling checks and documented build procedure.

## Phase 03 — Minimal LFS foundation
Status: NOT STARTED  
Deliverables: minimal cross/native build pipeline, bootable development image, minimal services, build logs and provenance.  
Exit gate: repeatable boot in a disposable VM; no host disk modification.

## Phase 04 — Boot trust
Status: NOT STARTED  
Deliverables: Secure Boot chain, measured components, TPM integration, signing-key lifecycle, tamper failure state.  
Exit gate: validated on named hardware profiles; VM-only tests are not hardware proof.

## Phase 05 — Cryptographic storage
Status: NOT STARTED  
Deliverables: full-disk encryption, vault, key hierarchy, password derivation, encrypted temporary/swap policy.  
Exit gate: recovery/loss behavior and failure modes tested and documented.

## Phase 06 — Rust security core
Status: NOT STARTED  
Deliverables: minimal privileged services, IPC contracts, policy engine, audit service, integrity checks.  
Exit gate: threat-reviewed interfaces, unit/integration/fuzz tests, least-privilege review.

## Phase 07 — Isolation and DLP
Status: NOT STARTED  
Deliverables: app confinement, file permissions, device authorization, network denial, controlled import/export.  
Exit gate: adversarial tests demonstrate enforcement and fail-closed behavior.

## Phase 08 — Desktop
Status: NOT STARTED  
Deliverables: Wayland-oriented desktop, Security Center, secure file manager, permission/device/encryption interfaces.  
Exit gate: UI state is backed by live verified system state.

## Phase 09 — Offline updates and integrity
Status: NOT STARTED  
Deliverables: signed offline update bundles, validation, transactional install, rollback and audit trail.  
Exit gate: tampered, incompatible, interrupted and valid updates tested.

## Phase 10 — Validation and release
Status: NOT STARTED  
Deliverables: compatibility matrix, security test results, documentation, SBOM, signed release artifacts, independent review readiness.  
Exit gate: every release claim has evidence; known limitations are published.

## Global rule
Phases may overlap only when dependencies are understood. No phase can be declared complete based on documentation alone.