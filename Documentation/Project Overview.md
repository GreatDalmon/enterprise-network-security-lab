# Enterprise Network & Cybersecurity Lab

## Overview

This project documents the design, implementation, security hardening and testing of a simulated enterprise network built in Cisco Packet Tracer. It was developed in stages, progressing from a basic office LAN to a segmented enterprise topology and then through a security implementation and follow-up configuration audit.

The completed scope is the Packet Tracer network build and its documented security validation. Integration with an external Kali Linux VM for penetration testing was not completed and remains a possible future extension.

---

## Objectives

- Design a small, structured enterprise network.
- Implement VLAN segmentation and inter-VLAN routing.
- Deploy centralized network services.
- Practice network troubleshooting and technical documentation.
- Secure network devices using SSH and local authentication.
- Secure switch access ports using port security and sticky MAC learning.
- Control inter-department traffic using extended ACLs.
- Audit the configuration and remediate identified weaknesses.
- Record validation evidence and distinguish completed work from future plans.

---

## Technologies and concepts

### Implemented

- Cisco Packet Tracer
- Cisco IOS configuration
- VLANs and 802.1Q trunking
- Router-on-a-Stick
- DHCP and DHCP relay
- DNS
- FTP
- SMTP / POP3
- Web services (HTTPS retained after hardening; plain HTTP disabled)
- SSH version 2 and local authentication
- Switch port security and sticky MAC addresses
- Extended ACLs and standard VTY access ACL
- Native VLAN and allowed-VLAN hardening
- Unused-port shutdown

### Considered for future extensions

- VMware Workstation and Kali Linux integration
- GNS3 or EVE-NG for a topology that can connect to external virtual machines
- Wireshark and authorized vulnerability assessment
- Windows Server, Active Directory and Group Policy

These future technologies are not represented as completed components of the current Packet Tracer project.

---

## Project status

### Completed — Day 1: Network foundation

- Built the initial office network topology.
- Connected the router, switch, server and client PCs.
- Configured router interfaces and server addressing.
- Configured DHCP, DNS, HTTP, FTP and email services.
- Performed initial connectivity checks.

### Completed — Day 2: Enterprise expansion

- Redesigned the topology with a core switch and departmental access switches.
- Created HR, Sales, IT and Server VLANs.
- Configured trunk links and Router-on-a-Stick.
- Configured DHCP relay and updated DNS records.
- Tested inter-VLAN routing and server services.

### Completed — Day 3: Network security

- Enabled SSH version 2 and local user authentication.
- Restricted remote access to SSH.
- Configured port security and sticky MAC learning on departmental access ports.
- Tested port-security violation handling.
- Applied the `BLOCK-HR-SALES` ACL to block direct HR-to-Sales and Sales-to-HR traffic.
- Tested permitted and denied connectivity.

### Completed — v3.1: Security audit remediation

- Audited the Day 3 configuration and corrected the server DHCP pool.
- Hardened trunk mode, native VLAN and allowed-VLAN settings.
- Parked and disabled unused switch ports.
- Secured additional VTY lines and restricted device management to the IT subnet.
- Removed an unused routing process and the default FTP account.
- Disabled TFTP and plain HTTP while retaining HTTPS.
- Verified the required connectivity and security behavior.
- Saved running configurations to startup configurations on the router and four switches.

See the [Deployment Log](Deployment%20Log.md) and [Validation and Troubleshooting](Validation%20and%20Troubleshooting.md) for the detailed activity and test records.

---

## Deferred work and future development

Direct connectivity between the Packet Tracer simulation and an external Kali Linux VM running in VMware was not completed. The simulated network did not provide a straightforward direct bridge for that setup. Rather than claim an uncompleted penetration-testing phase, the project was concluded at network implementation, hardening and security validation.

A future lab could recreate the topology in GNS3 or EVE-NG, connect an isolated Kali VM, and conduct authorized vulnerability assessment and traffic analysis.

---

## Project deliverables

- Cisco Packet Tracer project files for Day 1, Day 2 and Day 3.
- Staged device configuration snapshots.
- Network design and project overview documentation.
- Deployment and remediation log.
- Validation, troubleshooting and screenshot evidence.

The Day 3 configuration files are staged snapshots from that implementation stage. Consult the v3.1 Deployment Log for subsequent hardening changes; the staged files should not be interpreted as complete final running-config exports.

## Credential handling

Usable passwords and secret values are intentionally excluded from the repository. Configuration snapshots use placeholders where required.

