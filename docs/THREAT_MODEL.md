# Threat Model

Status: INITIAL BASELINE — detailed analysis pending.

## In-scope threat categories
1. Malware, viruses and trojans.
2. Malicious applications.
3. Network attacks.
4. Local attackers.
5. Physical attackers.
6. Firmware and boot attacks.
7. Supply-chain attacks.
8. Kernel-level attacks.
9. Insider threats.
10. Advanced Persistent Threats.

## Assets
Personal files, photos/videos, documents, source code, credentials, private keys, encryption keys, application state, system integrity, audit records and availability of encrypted data.

## Security objectives
- Confidentiality of data at rest and in use within stated trust assumptions.
- Integrity of boot, base system, updates and security policy.
- Isolation between applications and protected resources.
- Prevention of unauthorized external network communication.
- Controlled peripheral and data-transfer access.
- Auditability without telemetry.

## Attacker capability levels
Model separately: unprivileged local process, malicious application, compromised user session, local unprivileged user, physical access, malicious peripheral, compromised firmware, compromised kernel, malicious supplier and targeted persistent attacker.

## Required analysis per threat
For each threat, document preconditions, attack surface, attack path, preventive controls, detection, containment, recovery, test evidence and residual risk.

## Explicit residual risks
- A compromised kernel can undermine many userspace protections.
- Compromised firmware or hardware may evade OS-level controls.
- Air-gap does not prevent physical copying, photography or human-mediated transfer.
- Unlocked data can be exposed by malicious processes with authorized access.
- TPM and Secure Boot do not prove all hardware/firmware is trustworthy.
- No recovery means loss of password/key may permanently destroy access to data.
- Denial of service and destructive physical attacks cannot be fully prevented.

## Method
Use STRIDE or another documented methodology, supplemented by attack-surface and trust-boundary analysis. Do not assign severity without recording likelihood assumptions and impact rationale.