# Validation & Troubleshooting

## Validation Checklist

| Test | Status |
|------|:------:|
| DHCP | ✅ |
| DNS Resolution | ✅ |
| HTTP Website | ✅ |
| FTP Login | ✅ |
| Email (SMTP/POP3) | ✅ |
| Inter-VLAN Routing | ✅ |
| SSH | ✅ |
| Port Security | ✅ |
| Sticky MAC Learning | ✅ |
| Port-Security Violation Test | ✅ |
| HR → Sales ACL Block | ✅ |
| Sales → HR ACL Block | ✅ |
| IT → HR Connectivity | ✅ |
| IT → Sales Connectivity | ✅ |
| IT → Server Connectivity | ✅ |
| Server DHCP Scope (Gateway/DNS) | ✅ |
| Trunk Native VLAN Consistency | ✅ |
| Trunk Allowed-VLAN Restriction | ✅ |
| VTY 5-15 Authentication | ✅ |
| Management Access Restricted to IT | ✅ |
| Unused Ports Disabled | ✅ |
| Default FTP Account Removed | ✅ |
| Startup-Config Matches Running-Config (all devices) | ✅ |

---

## Security Verification

### SSH

`show ip ssh` confirmed that SSH version 2 was enabled on the router. SSH was also verified on the core switch and access switches.

### ACL

`show access-lists` showed the `BLOCK-HR-SALES` ACL and recorded matches on both deny statements.

The ACL successfully blocked direct HR ↔ Sales traffic while allowing other required traffic.

### Port Security

`show port-security interface fa0/2` confirmed:

- Port Security: Enabled
- Port Status: Secure-up
- Violation Mode: Restrict
- Maximum MAC Addresses: 1
- Sticky MAC Addresses: 1

The security violation counter increased during the unauthorized/replacement device test, confirming that the violation policy was active.

---

## Connectivity Testing

### IT Testing

From an IT PC:

```text
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.99.2
```

All three tests succeeded.

### ACL Testing

From HR:

```text
ping 192.168.20.1
```

The test failed as expected because HR-to-Sales traffic is blocked.

Server access remained available so required infrastructure services were not unnecessarily disrupted.

### Management Access Testing

From an IT PC:

```text
ssh -l admin 192.168.99.1
```

SSH succeeded. The same test from HR and Sales PCs was refused, confirming `access-class 10 in` was correctly restricting VTY access to the IT subnet.

---

## Issues Encountered

| Issue | Resolution |
|--------|------------|
| Router interfaces down | Enabled interfaces using `no shutdown`. |
| Native VLAN mismatch | Corrected trunk configuration between switches. |
| DHCP clients not receiving addresses | Corrected DHCP settings and verified DHCP relay using `ip helper-address`. |
| Some PCs had reverted to static addressing | Restored the affected PCs to DHCP. |
| DNS resolution failed | Added and corrected DNS records on the server. |
| Email authentication failed | Corrected usernames and passwords. |
| FTP authentication failed | Updated FTP user credentials. |
| HTTP webpage inaccessible | Verified HTTP service and DNS configuration. |
| Server ping initially failed | Checked VLAN/IP configuration and corrected affected endpoint settings. |
| Port-security test did not initially show the expected result | Verified the correct PC/port was being tested and checked sticky MAC and violation counters. |
| `show running-config interface fa0/2` was rejected in Packet Tracer | Used `show port-security interface fa0/2` and related verification commands instead. |
| Server DHCP scope (`serverPool`) had an incorrect gateway/DNS pointing at the HR subnet | Corrected the pool's default router and DNS server to the Server VLAN addresses and narrowed the address range. |
| `SPANTREE-2-RECV_PVID_ERR` / `CDP-4-NATIVE_VLAN_MISMATCH` errors appeared on access switches after hardening trunk ports | Set a matching native VLAN (999) on both ends of every trunk link, then bounced the affected ports. |
| IT_SW1 and SALES_SW1 trunk uplinks were restricted to the wrong allowed VLAN during initial hardening (both set to VLAN 10) | Corrected each uplink to allow only its own department's VLAN (IT: 30, Sales: 20). |
| Switch could not be power-cycled from the Physical tab to perform password recovery | Used the power toggle on the switch's Config tab instead, then broke into the bootloader from the CLI tab. |
| Device lockout after password reset attempts | Performed standard password recovery (ROMMON on the router, bootloader on the switches) and reset credentials. |

---

## Lessons Learned

- VLAN and IP addressing must be checked before troubleshooting higher-level services.
- DHCP configuration must remain consistent across all client PCs.
- Trunk ports and VLAN assignments must be verified carefully.
- Security controls should be tested after configuration rather than assumed to work.
- Sticky MAC addresses provide useful endpoint control on access ports.
- ACLs should be specific enough to enforce the security policy without breaking required services.
- Troubleshooting incorrect test endpoints can prevent unnecessary configuration changes.
- A configuration export/audit after the fact can catch mistakes (such as an incorrect DHCP gateway or a reused allowed-VLAN value) that pass visually but break connectivity.
- Native VLAN mismatches should be resolved by standardizing one native VLAN across every trunk link, not just at the two ends being configured at the time.
- Copy-pasted interface commands across similar devices should be checked individually — identical-looking commands (e.g. `switchport trunk allowed vlan`) can carry the wrong value forward between devices.
- `write memory` should be verified on every device after a configuration session, not assumed; startup-config and running-config can silently diverge.

---

## Evidence

Day 3 security evidence is stored in the project screenshots folder, including:

- SSH and ACL verification
- Port-security verification
- Sticky MAC addresses
- Security connectivity tests
- Day 3 network topology
