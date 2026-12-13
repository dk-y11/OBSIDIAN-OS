# Architecture Decision Log

Decisions below originate from the product-owner interview. Implementation details remain open unless explicitly stated.

## Approved product decisions

### D-001 — Product direction
APPROVED: personal security OS for a personal computer, private data storage and programming.

### D-002 — Threat scope
APPROVED: malware, malicious apps, network, local and physical attackers, firmware/boot, supply chain, kernel-level threats, insider threats and APT.

### D-003 — Network posture
APPROVED: Absolute Air-Gap as default product policy: no default external connectivity, telemetry or automatic online updates. Physical and firmware limitations must be documented.

### D-004 — Data protection
APPROVED: layered encryption for personal files, code, credentials, keys, application data, logs, temporary data and storage remnants.

### D-005 — Authentication
APPROVED: password-only; biometrics disabled; no password recovery and no encryption-key recovery. Data may become permanently inaccessible after loss of required secrets.

### D-006 — Application permissions
APPROVED: per-app isolation, permission-based access and zero-access-by-default. Permanent file permissions are scoped, revocable and auditable. Hardware is locked by default with temporary authorization.

### D-007 — Base architecture
APPROVED: Linux From Scratch + selected BLFS + hardened Linux kernel + custom Rust security stack. Rust is used where appropriate, not for an indiscriminate rewrite.

### D-008 — Boot trust
APPROVED: Secure Boot + Measured Boot + TPM 2.0 on supported hardware. Tamper detection halts normal boot. Target x86_64 and ARM64 with separate validation.

### D-009 — DLP
APPROVED: default-deny peripherals and data paths; local monitoring/audit; block and isolate violations; no telemetry; no autonomous policy weakening.

### D-010 — Desktop
APPROVED: hybrid desktop with terminal and dedicated Security Center; monochrome minimal visual direction; Wayland preferred where practical.

## Open decisions
- Exact bootloader and verified-root mechanism.
- Signing-key enrollment, rotation and revocation.
- TPM sealing behavior versus no-recovery policy.
- Filesystem, partition layout and immutable base technology.
- Init system and service manager.
- Desktop environment/compositor.
- Cryptographic formats, KDF parameters and vault design.
- Offline import/export workflow.
- Hardware reference profiles.
- Package/build manifest format.

Changes to approved decisions require owner approval and a new decision-log entry.