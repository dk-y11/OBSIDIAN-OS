# Supply-Chain Security

Status: POLICY REQUIRED; pipeline NOT IMPLEMENTED.

## Source trust
Use authoritative upstream sources. Record project, source URL, version, release date, checksum/signature, retrieval date, patches and rationale.

## Dependencies
Pin versions where appropriate, audit dependency trees, minimize transitive dependencies, monitor advisories and review maintainer/project health.

## Build integrity
Record toolchain versions, build environment, compiler flags, source hashes, build logs and provenance. Generate an SBOM for release artifacts. Evaluate reproducible builds and independent rebuild comparison.

## Artifact integrity
Sign release artifacts with protected offline signing keys. Verify signatures before installation. Separate build credentials from release-signing authority.

## Important distinction
A reproducible build does not prove the source is trustworthy. Source authenticity, review, build integrity and artifact signing are separate controls.