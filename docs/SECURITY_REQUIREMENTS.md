# Security Requirements

Status labels: REQUIRED, PROPOSED, DEFERRED, VERIFIED. All requirements below are REQUIRED product goals unless explicitly marked otherwise; none are currently implemented.

## Identity and access
- SR-001: Password-only user authentication; biometric authentication disabled.
- SR-002: No password or encryption-key recovery mechanism.
- SR-003: Passwords are never stored or used directly as raw encryption keys.
- SR-004: Privileged actions require explicit authorization and least privilege.

## Storage
- SR-010: Protect system and user storage with layered encryption.
- SR-011: Sensitive personal data can reside in a separately locked encrypted vault.
- SR-012: Swap, hibernation, temporary files and crash dumps must be included in data-at-rest analysis.

## Network
- SR-020: Default policy denies external network connectivity.
- SR-021: No telemetry or automatic online update checks.
- SR-022: Network denial must be enforced and independently verified, not merely hidden in UI.

## Isolation and devices
- SR-030: Applications receive zero access by default beyond required runtime resources.
- SR-031: File grants are scoped, auditable and revocable; permanent grants remain resource-scoped.
- SR-032: Hardware access defaults to deny and requires explicit authorization.
- SR-033: Policy violations are blocked and recorded locally.

## Boot and integrity
- SR-040: Secure Boot and Measured Boot are required on supported hardware profiles.
- SR-041: TPM 2.0 is required for the strict supported profile.
- SR-042: Boot-integrity failure halts normal boot and does not automatically unlock ordinary user data.
- SR-043: Failure handling must not delete or overwrite user data.

## Privacy and audit
- SR-050: No telemetry.
- SR-051: Security logs remain local by default and avoid indiscriminate collection of private content.
- SR-052: Security Center status must be derived from live verifiable evidence.

## Engineering
- SR-060: Use maintained, audited cryptographic libraries.
- SR-061: Security controls require tests and documented residual risks.
- SR-062: No destructive host operations without explicit authorization.