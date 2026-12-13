# System Architecture

Status: PROPOSED — not implemented.

## Product
OBSIDIAN OS is a personal security-focused Linux OS for private data storage and local software development.

## Layered model
1. Hardware and firmware trust: approved UEFI devices, Secure Boot, TPM 2.0, IOMMU where supported.
2. Boot trust: signed bootloader, verified kernel/initramfs/root integrity, measured boot evidence.
3. Minimal base: LFS foundation, selected BLFS components, hardened kernel, minimal services.
4. Storage protection: full-disk encryption, separately managed encrypted vault, carefully scoped key hierarchy.
5. Enforcement plane: kernel mechanisms, MAC policy, namespaces, seccomp, Landlock, cgroups and device controls as selected.
6. Security services: narrowly privileged Rust services for policy coordination, audit, integrity, device/network control.
7. Desktop: Wayland-oriented environment, Security Center and permission-aware file manager.
8. User workflows: offline development, controlled import/export, signed offline updates.

## Trust boundaries
- Firmware ↔ bootloader.
- Bootloader ↔ kernel/initramfs.
- Kernel ↔ privileged security services.
- Privileged services ↔ unprivileged applications.
- Application ↔ user data/vault.
- Host ↔ peripheral.
- Internal system ↔ imported media.
- Immutable base ↔ mutable user/application data.

Each boundary needs an explicit identity, authorization, integrity and failure model.

## Design constraints
- Security enforcement must be below or outside the UI being controlled.
- Security Center reads verified state; it does not define truth.
- Privileged services expose narrow, authenticated IPC interfaces.
- No default external network path.
- Offline import/export is a deliberate exception and must be auditable.
- x86_64 and ARM64 are separate validation targets.

## Open architecture decisions
See `DECISION_LOG.md` and `HANDOFF.md`. No filesystem, bootloader, init system, desktop shell, or immutable-image technology is locked until comparative research and tests justify it.