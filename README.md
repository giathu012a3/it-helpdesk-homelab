# IT Helpdesk Homelab & Troubleshooting SOPs

Personal hands-on lab documenting core IT Helpdesk, Windows administration, office networking, and L1 troubleshooting runbooks.

## Lab Environment

- **Virtualization & Remote Support:** VMware Workstation (`Windows 10/11` client VMs), RDP (`mstsc`), AnyDesk
- **Network Simulation:** Cisco Packet Tracer (VLAN segmentation, Static IP / DHCP)
- **Domain Lab *(In Progress)*:** Windows Server (`lab.local`) — Active Directory Domain Services (AD DS), DNS, DHCP, Group Policy
- **Ticketing & Asset Lab *(In Progress)*:** GLPI on Docker

## Completed Work (10/2026 – 11/2026)

- [x] **Workstation Provisioning & Remote Support:** Installed Windows 10/11 VMs on VMware and practiced remote support sessions via RDP (`mstsc`) and AnyDesk.
- [x] **Office Network & VLAN Lab:** Configured Static IP, DHCP leases, and office VLAN segmentation in Cisco Packet Tracer.
- [x] **Core L1 Troubleshooting Guides (6 SOPs):** Documented step-by-step fixes for offline LAN/USB printers, stalled `Print Spooler` services, APIPA (`169.254.x.x`) fallback issues, and DNS resolution drops using Windows CLI diagnostics.

## Active Pre-Tet Sprint (12/2026 – 02/2027)

- [ ] **01-network-diagnostics:** Export Cisco Packet Tracer topology files and CLI diagnostic cheatsheet (`ipconfig`, `ping`, `tracert`, `nslookup`, `netstat`, `Test-NetConnection`).
- [ ] **02-active-directory:** Deploy Windows Server Domain Controller (`lab.local`), organize OUs by department, join Windows 10/11 client to domain, and practice password resets / account unlocks.
- [ ] **03-file-share-gpo:** Configure department shared folders (Share + NTFS permissions) and core GPOs (network drive mapping, USB storage restriction, screen lock policy).
- [ ] **04-glpi-ticketing:** Deploy GLPI via Docker Compose, register workstation assets, and walk through ticket SLA lifecycles.
- [ ] **05-powershell-scripts:** Add tested PowerShell support scripts (bulk AD onboarding from CSV, hardware/disk inventory export, Print Spooler reset, network health check).
