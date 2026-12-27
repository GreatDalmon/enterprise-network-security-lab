# Changelog

All notable project changes are recorded here.

## v3.1 — Security Audit and Remediation

### Security and configuration hardening
- Audited the Day 3 network configuration and documented identified gaps.
- Corrected the infrastructure server DHCP pool gateway and DNS settings to use the Server VLAN addresses.
- Narrowed the server DHCP pool to avoid overlap with statically assigned infrastructure addresses.
- Explicitly configured the identified core-to-IT access-switch uplink as a trunk.
- Standardized VLAN 999 as the native VLAN across trunk links.
- Restricted trunk allowed-VLAN lists to the VLANs required on each departmental uplink.
- Assigned unused switch ports to VLAN 999 and administratively shut them down.
- Enabled SSH version 2 on the Sales access switch.
- Secured the additional switch VTY range with local authentication, SSH-only transport and session timeout.
- Restricted remote device management to the IT subnet using standard ACL 10 on the VTY lines.
- Removed an unused RIP routing process.
- Removed the default FTP account and disabled TFTP and plain HTTP; HTTPS remained enabled.
- Confirmed NTP and Syslog roles were disabled because they were not in use.
- Reset device credentials following the documented password-recovery exercise; no usable credentials are published.

### Verification and documentation
- Rechecked trunk native VLANs and allowed-VLAN lists.
- Tested SSH access from IT and confirmed management attempts from HR and Sales were refused.
- Revalidated DHCP scope settings and security controls.
- Confirmed running configurations were saved to startup configurations on the router and four switches.
- Expanded deployment, validation and troubleshooting documentation.

## v3.0 — Network Security

- Enabled and verified SSH on the router and switches.
- Added port security to HR, Sales and IT access ports.
- Configured sticky MAC learning with a maximum of one secure MAC address per port.
- Set port-security violation mode to `restrict`.
- Tested port-security violations.
- Added the `BLOCK-HR-SALES` extended ACL to block direct communication between HR and Sales.
- Verified permitted IT connectivity and required server access.
- Corrected client PCs that had reverted from DHCP to static addressing.
- Added Day 3 screenshots and configuration snapshots.

## v2.0 — Enterprise Network

### Added
- Core switch and three departmental access switches.
- VLANs 10, 20, 30 and 99.
- Router-on-a-Stick inter-VLAN routing.
- Centralized DHCP and DHCP relay.
- DNS, HTTP, FTP and email services.

### Fixed
- Native VLAN mismatch encountered during implementation.
- DHCP relay configuration.
- DNS records and resolution.
- FTP and email authentication issues.

## v1.0 — Office Network

### Added
- Initial single-LAN office topology.
- Router, switch, server and client connectivity.
- DHCP and DNS.
- HTTP, FTP and email service configuration.
- Initial connectivity testing.
