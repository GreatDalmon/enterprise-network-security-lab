# Deployment Log

## Day 1 — Office Network

### Tasks Completed

- Built the initial network topology.
- Connected router, switch, server, and client PCs.
- Configured router interfaces.
- Assigned a static IP to the server.
- Configured DHCP.
- Configured DNS records.
- Enabled HTTP service.
- Configured FTP.
- Configured SMTP and POP3 email services.
- Tested network connectivity.

---

## Day 2 — Enterprise Expansion

### Tasks Completed

- Redesigned the network into a hierarchical topology.
- Added a core switch and departmental access switches.
- Created VLANs for HR, Sales, IT, and Servers.
- Configured trunk links.
- Implemented Router-on-a-Stick.
- Configured DHCP relay.
- Updated DNS records.
- Verified HTTP, FTP, and Email services.
- Validated inter-VLAN routing.

---

## Day 3 — Network Security

### SSH

- Enabled SSH version 2.
- Configured the local `admin` user.
- Configured the domain name required for SSH.
- Restricted VTY access to SSH.
- Verified SSH using `show ip ssh`.

### Port Security

Port security was implemented on HR, Sales, and IT access switches.

Configuration included:

```text
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation restrict
spanning-tree portfast
```

Sticky MAC addresses were learned and verified.

A replacement/unauthorized endpoint test was performed on an HR access port. The violation counter increased while the port remained `Secure-up`, confirming that `restrict` mode was working.

### ACL

An extended ACL named `BLOCK-HR-SALES` was created:

```text
deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
permit ip any any
```

The ACL was applied inbound to the HR and Sales router subinterfaces.

Testing confirmed:

- HR → Sales: blocked
- Sales → HR: blocked
- IT → HR: allowed
- IT → Sales: allowed
- IT → Server: allowed
- Required server connectivity remained available

### Key Verification Commands

```text
show ip ssh
show access-lists
show ip interface brief
show vlan brief
show interfaces trunk
show port-security address
show port-security interface fa0/2
ping
ftp
```

---

## Day 3 (continued) — Security Audit Remediation

A configuration audit of the Day 3 security build identified several misconfigurations and hardening gaps. The following corrective actions were completed:

### Server / DHCP

- Corrected the `serverPool` DHCP scope on SRV1-INFRA: default gateway and DNS server were pointing at the HR subnet; both now correctly reference the Server VLAN (`192.168.99.1` / `192.168.99.2`).
- Narrowed the `serverPool` address range to `192.168.99.200–192.168.99.249` so it no longer overlaps statically-assigned infrastructure addresses.

### Switching / Trunking

- Added the missing `switchport mode trunk` on CORE-SW1 Fa0/5 (link to IT_SW1), which had previously relied on DTP negotiation rather than an explicit configuration.
- Standardized the native VLAN to VLAN 999 (`UNUSED`) on all trunk links, resolving `SPANTREE-2-RECV_PVID_ERR` / `CDP-4-NATIVE_VLAN_MISMATCH` errors raised during verification.
- Restricted `switchport trunk allowed vlan` on each access-switch uplink to only the VLAN present on that switch (HR_SW1: 10, SALES_SW1: 20, IT_SW1: 30), and on CORE-SW1 per downstream link, reducing unnecessary broadcast propagation.
- Shut down all unused switch ports and assigned them to VLAN 999.

### SSH / Management Access

- Enabled `ip ssh version 2` on SALES_SW1 (missed in the initial Day 3 pass).
- Secured `line vty 5 15` on all switches to match `vty 0 4` (local login, SSH transport only, 5-minute exec-timeout) — previously open with no authentication.
- Added standard access-list 10 (permit IT subnet, 192.168.30.0/24) and applied `access-class 10 in` to all VTY lines on the router and all switches, restricting remote management to the IT department only.

### Routing

- Removed an unused `router rip` process found enabled on R1-CORE.

### Credentials

- Reset the `username admin` secret and the `enable` secret on all four switches following a lockout recovery (switch-level password recovery via bootloader; router via ROMMON `confreg 0x2142`).
- `enable secret` on R1-CORE intentionally left at its original value.

### Server Services

- Removed the default `cisco/cisco` FTP account (full read/write/delete/navigate/list permissions).
- Disabled TFTP and plain HTTP services on SRV1-INFRA; HTTPS remains enabled for the company website.
- NTP and Syslog server roles on SRV1-INFRA were confirmed disabled (no device was configured to use them).

### Verification

- Confirmed via `show interfaces trunk` that all trunk links report matching native VLANs and the correct allowed-VLAN lists.
- Re-tested SSH access: permitted from an IT PC, refused from HR and Sales PCs.
- Confirmed `write memory` committed on all five devices (router + 4 switches); startup-config now matches running-config on every device.

---

## Current Version

**Version:** 3.1

**Status:** Stable, security-tested, and hardened following configuration audit
