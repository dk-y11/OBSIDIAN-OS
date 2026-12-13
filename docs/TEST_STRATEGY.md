# Test Strategy

Status: PLANNED; no OS implementation tests exist.

## Evidence vocabulary
- NOT STARTED: no work performed.
- IN PROGRESS: work underway.
- BLOCKED: cannot proceed; reason recorded.
- IMPLEMENTED: code/config exists, but verification may be incomplete.
- VERIFIED: required tests executed successfully with evidence.
- FAILED: a required test failed.
- DEFERRED: explicitly postponed with rationale.

## Test layers
1. Static analysis and formatting.
2. Unit tests.
3. Integration tests.
4. VM boot and functional tests.
5. Physical hardware tests.
6. Adversarial security tests.
7. Fuzzing/property tests.
8. Reproducibility and supply-chain checks.

## Security scenarios
Unauthorized file access; cross-app data access; policy modification; network interface creation; raw socket/network escape; unapproved device access; unauthorized kernel module loading; boot tampering; update tampering; key access; IPC abuse; sandbox escape attempts.

## Safety
Use disposable VMs and dedicated test hardware. Never run destructive tests against the owner's primary machine or personal data.

## Reporting
Record exact commit, environment, command, exit status, relevant output, expected result, actual result and limitations. A test not run is NOT VERIFIED.