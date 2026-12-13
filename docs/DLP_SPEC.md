# Data Loss Prevention Specification

Status: REQUIRED product goal; enforcement NOT IMPLEMENTED.

## Data paths in scope
Network; USB storage; tethering; Bluetooth; NFC; clipboard; drag/drop; screen capture/recording; printing; file sharing; IPC; browser upload/download; external drives; SD cards; Thunderbolt; logs; crash reports; swap; hibernation; backups and explicit exports.

## Default policy
Deny unapproved external data paths. Device authorization is explicit and scoped. Sensitive operations must be attributable to an application, user action and policy decision.

## Monitoring
Observe security-relevant process, file, device, permission, network-state and data-transfer events. Avoid indiscriminate recording of private content.

## Response
Block first; isolate the relevant application/device when justified; record locally; notify the user. Lock the session only for defined high-severity conditions. The system must not autonomously weaken policy.

## Offline import/export
Imported media is untrusted. Define quarantine, scanning/inspection, signature verification where applicable, content-type handling and explicit approval. Export is a deliberate, user-mediated exception with clear destination and audit event.

## Limitations
No OS can prevent a person photographing a screen or guarantee prevention of all physical transfer. Kernel compromise and malicious firmware are major residual risks.