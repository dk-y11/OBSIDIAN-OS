# Data Protection Architecture

Status: PROPOSED — key hierarchy and storage design are not finalized.

## Protected data classes
Personal photos/videos; documents; source code and projects; credentials; private/encryption keys; application data; activity/security logs; caches; clipboard; temporary files; swap; hibernation; backups and storage remnants.

## Intended layers
1. Full-disk encryption for supported storage.
2. Separate encrypted personal vault for highly sensitive files.
3. File-level authenticated encryption only where it adds a justified boundary.
4. Key hierarchy with distinct roles and narrowly scoped key access.
5. Runtime controls to minimize exposure of unlocked secrets.

## Cryptographic policy
Evaluate established formats and maintained libraries. Candidate primitives such as AES-XTS for block-device encryption, and AES-GCM or ChaCha20-Poly1305 for authenticated data encryption, require context-specific review. Argon2id is a candidate password-based KDF; parameters must be benchmarked and documented. These are candidates, not final configuration decisions.

Never design custom cryptographic primitives. Never reuse nonces where the selected algorithm forbids it. Define authenticated metadata, versioning, rotation, backup and corruption behavior.

## Key hierarchy
Must distinguish login authentication, disk unlock, vault unlock, wrapping keys and data-encryption keys. Do not use a password directly as an encryption key. Avoid one master secret that unnecessarily exposes every resource. TPM sealing must be reconciled with no-recovery requirements and hardware replacement behavior.

## Runtime exposure
Evaluate memory locking, core-dump restrictions, process access controls, clipboard lifetime, temporary storage, swap and hibernation. A compromised kernel or privileged process may still access plaintext.

## Deletion limitations
Do not promise secure overwrite on SSDs, copy-on-write filesystems, snapshots or wear-leveling devices. Prefer encryption lifecycle management and carefully analyzed cryptographic erasure.

## Required decisions
Select storage layout, encryption stack, KDF parameters, key custody, vault format, backup policy and failure semantics only after threat analysis and current upstream research.