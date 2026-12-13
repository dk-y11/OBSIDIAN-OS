# Hardware Compatibility

Status: NOT VALIDATED.

## Target architectures
- x86_64
- ARM64

Do not claim equal support across all devices. Maintain a tested device matrix.

## Strict profile requirements
- UEFI boot support.
- Secure Boot capability and controllable trust enrollment.
- TPM 2.0 or a documented architecture-appropriate equivalent approved by the owner.
- Supported kernel and device drivers.
- DMA/IOMMU protections where available.
- Storage compatible with the selected encryption and boot design.

## Per-device record
Manufacturer/model; CPU/SoC; firmware version; architecture; Secure Boot mode; TPM type/version; IOMMU status; storage controller; GPU; network hardware; input devices; boot test; encryption test; isolation test; known limitations; test date.

## Validation levels
- L0: source/build compatibility only.
- L1: boots in VM.
- L2: boots on physical device.
- L3: security features tested on physical device.
- L4: repeatable regression suite on supported hardware.

VM success is not proof of firmware, TPM, DMA or peripheral security.