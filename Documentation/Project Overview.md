# Enterprise Network & Cybersecurity Lab

## Overview

This project documents the design, implementation, security, and testing of a simulated enterprise network using Cisco Packet Tracer. The project is being developed in phases, with each phase introducing new networking, systems administration, and cybersecurity concepts.

The final aim is to build a realistic, fully documented enterprise environment that can later be used as a controlled cybersecurity lab for security testing, vulnerability assessment, and hardening.

---

## Objectives

- Design a scalable enterprise network.
- Implement VLAN segmentation and inter-VLAN routing.
- Deploy centralized network services.
- Practice network troubleshooting and documentation.
- Secure network devices using SSH.
- Secure switch access ports using port security and sticky MAC addresses.
- Control inter-VLAN traffic using ACLs.
- Build a foundation for later cybersecurity testing using Kali Linux and VMware.
- Document configuration, testing, problems, and solutions.

---

## Technologies Used

### Implemented

- Cisco Packet Tracer
- Cisco IOS
- VLANs
- Router-on-a-Stick
- DHCP
- DNS
- HTTP
- FTP
- SMTP / POP3
- SSH
- Switch Port Security
- Sticky MAC Addresses
- Extended ACLs

### Planned

- VMware Workstation
- Windows Server
- Active Directory
- Group Policy
- Kali Linux
- Wireshark
- Vulnerability assessment
- Network security testing

---

## Project Status

### ✅ Phase 1 — Network Foundation

- Basic office network
- Enterprise topology
- VLAN segmentation
- Inter-VLAN routing
- Centralized network services

### ✅ Phase 2 — Enterprise Expansion

- Hierarchical topology
- Core and departmental access switches
- DHCP relay
- Department VLANs
- Server VLAN
- Service and connectivity testing

### ✅ Phase 3 — Network Security

- SSH enabled on network devices
- Port security implemented on departmental access switches
- Sticky MAC addresses configured
- Port-security violation testing completed
- ACL implemented to block direct HR ↔ Sales traffic
- Security and connectivity testing completed

### ✅ Phase 3.1 — Security Audit Remediation

- Configuration audit performed against the Day 3 security build
- Corrected DHCP scope misconfiguration on the infrastructure server
- Hardened trunk links (explicit trunk mode, consistent native VLAN, restricted allowed-VLAN lists)
- Closed an unauthenticated VTY range (`vty 5 15`) on all switches
- Restricted remote device management to the IT subnet via standard ACL
- Removed an unused routing process and a default FTP account
- Disabled unused server services (TFTP, plain HTTP)
- Device credentials reset following a lockout/password-recovery exercise

### 🔄 Next Phase

- Prepare the controlled cybersecurity lab
- Integrate VMware and Kali Linux
- Perform security testing and vulnerability assessment
- Apply further defensive controls

---

## Final Goal

The final objective is to create a fully documented enterprise lab that represents a small real-world business network. The completed environment will provide a safe platform for demonstrating networking, systems administration, security hardening, and cybersecurity testing skills.
