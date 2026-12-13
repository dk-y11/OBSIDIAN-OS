---
name: security-review
description: Threat-review a proposed OBSIDIAN OS change, identify trust boundaries, failure modes and required evidence.
---

# Security Review Skill

For every proposed security-sensitive change:

1. Identify assets and attacker capabilities.
2. Identify trust boundaries and enforcement point.
3. State the security property being added or changed.
4. Check whether enforcement is kernel-backed, privileged-service-backed or UI-only.
5. Analyze fail-open/fail-closed behavior.
6. Analyze privilege, IPC, input validation and dependency risks.
7. Identify interactions with air-gap, encryption, boot trust and DLP.
8. Define positive, negative and adversarial tests.
9. Record residual risks and hardware assumptions.
10. Update the decision log if an approved architectural decision changes.

Do not approve a security claim without implementation evidence and tests. Prefer established upstream mechanisms over custom security primitives.