# Application Isolation and Permissions

Status: REQUIRED product goal; enforcement NOT IMPLEMENTED.

## Default
Zero-access by default. Applications receive only the resources required to run and explicitly authorized resources.

## Candidate enforcement primitives
Linux namespaces, seccomp, Landlock, cgroups, SELinux, capabilities, filesystem permissions and restricted IPC. Select a coherent model rather than layering controls without clear ownership.

## File permissions
Grants may be permanent but must be resource-scoped, revocable, auditable and revalidated when application identity or security-relevant package contents change. Permanent must never mean unrestricted access to the whole disk.

## Hardware permissions
Default deny for camera, microphone, USB storage, Bluetooth, network interfaces, printers, SD cards, Thunderbolt and other peripherals. Temporary grants expire automatically. Essential keyboard/mouse support requires narrowly scoped trusted-device policy.

## Violation response
Block the operation, record a local security event, isolate the app when appropriate, notify the user and require explicit review for policy changes.

## Security requirements
The UI is not the enforcement point. Authorization must be enforced by kernel mechanisms or a trusted privileged broker with narrow interfaces. Define broker compromise and fail-closed behavior.