# Network Isolation Policy

Status: REQUIRED product goal; enforcement NOT IMPLEMENTED.

## Default
No external network connectivity. No telemetry, cloud synchronization, automatic online update checks or background reporting.

## Interfaces in scope
Wi-Fi, Ethernet, Bluetooth, cellular modems, USB tethering, NFC, USB network adapters, virtual interfaces, bridges, tunnels, VPNs, IPv4, IPv6 and raw sockets.

## Enforcement strategy
Use defense in depth: firmware/hardware profile where possible, device authorization, kernel/network controls, default-deny firewall, service restrictions, application confinement and independent runtime verification. Candidate mechanisms include nftables and Linux namespaces; final choices require research and tests.

## Fail-closed behavior
If enforcement cannot be verified, the system must not report network isolation as active. Define boot and runtime failure behavior.

## Exceptions
No general-purpose network exception is currently approved. Offline import/export is a separate controlled workflow, not network permission.

## Limitations
Software interface disabling is not physical radio removal. Compromised firmware or hardware may bypass OS controls. Air-gap does not prevent physical data transfer.