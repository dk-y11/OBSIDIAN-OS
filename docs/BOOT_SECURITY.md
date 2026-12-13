# Boot Security

Status: REQUIRED product goal; boot chain NOT IMPLEMENTED.

## Target chain
UEFI Secure Boot → trusted bootloader → verified kernel → verified initramfs → verified root/base system → security services → user session.

The exact components, signatures, measurement events and verification mechanism remain open decisions.

## TPM 2.0 and Measured Boot
Evaluate PCR measurements, sealing policies, attestation, firmware event logs and key-release conditions. TPM presence alone does not establish platform trust.

## Signing-key lifecycle
Specify owner-controlled key generation, offline custody, enrollment, rotation, revocation, recovery from signing-key loss and release signing. Never embed private signing keys in the repository or build logs.

## Tamper response
On verification failure: halt normal boot, do not automatically unlock ordinary user data, do not delete/overwrite user data, preserve evidence where possible and display an understandable failure state. Any recovery environment must itself be verified.

## Hardware profiles
Maintain separate x86_64 and ARM64 profiles. Validate firmware, Secure Boot implementation, TPM availability, bootloader behavior and kernel support per device.

## Limitations
Secure Boot verifies signatures against configured trust; it does not prove firmware or hardware is benign.