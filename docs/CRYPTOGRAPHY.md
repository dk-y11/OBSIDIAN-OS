# Cryptography and Key Management

Status: DESIGN REQUIRED. No production cryptographic configuration is approved.

## Rules
- Use maintained, audited cryptographic libraries and standard formats.
- Never invent algorithms or protocols.
- Never store plaintext keys in source, ordinary config, logs or Git history.
- Separate authentication from encryption key material.
- Minimize key access, lifetime and privilege.
- Define versioning, nonce rules, integrity, rotation and failure handling.
- Review dependencies and their provenance.

## Candidates for evaluation
- LUKS2/dm-crypt for block-device encryption.
- AES-XTS for sector/block encryption where appropriate.
- AES-GCM or ChaCha20-Poly1305 for authenticated data encryption.
- Argon2id for password-based key derivation.
- TPM 2.0 for measured/sealed key operations where supported.

These are candidates, not final selections. Each use must be justified against current upstream documentation and threat model.

## Required key roles
Login verifier; disk-unlock material; vault-unlock material; key-encryption/wrapping keys; data-encryption keys; boot/release signing keys. Define separation and lifecycle.

## No-recovery consequence
The owner accepted that loss of the required password/key may make data permanently inaccessible. Document this prominently. Do not add hidden recovery or universal unlock paths.

## Review checklist
Threat model, algorithm/mode suitability, nonce handling, KDF cost, key separation, metadata authentication, backup, rotation, hardware replacement, corruption, downgrade resistance and test vectors.