# Enterprise Network & Security Lab

**Author:** Okedele Abdulsamad (Samad)  
**Platform:** Cisco Packet Tracer  
**Project status:** Completed network implementation and security hardening (v3.1)

A multi-stage enterprise network design and security lab built in Cisco Packet Tracer. The project progresses from a basic office LAN to a segmented enterprise network, then applies and validates network-device and access-layer security controls. A follow-up configuration audit identified additional weaknesses, which were remediated and documented in version 3.1.

![Day 3 enterprise network topology](Screenshots/DAY%203/topology%20view%20day%203.png)

---

## Project objectives

- Design and implement a small enterprise network topology.
- Separate departments and infrastructure using VLANs.
- Enable inter-VLAN communication with Router-on-a-Stick.
- Provide centralized network services.
- Secure device administration and switch access ports.
- Apply traffic restrictions between selected departments.
- Test connectivity and security controls, troubleshoot faults, and document corrective actions.
- Establish a documented foundation for future, separately scoped cybersecurity testing.

## Network architecture

The simulated environment contains:

- One Cisco 1941 router (`R1-CORE`)
- One core switch (`CORE-SW1`)
- Three departmental access switches (`HR-SW1`, `SALES-SW1`, and `IT-SW1`)
- One infrastructure server (`SRV1-INFRA`)
- Client PCs in the departmental VLANs

Inter-VLAN routing is implemented using **Router-on-a-Stick**. The router uses 802.1Q subinterfaces on a single physical interface to provide the default gateway for each routed VLAN.

### VLAN and IP addressing plan

| VLAN | Purpose | Network | Default gateway |
|---:|---|---|---|
| 10 | HR | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Sales | `192.168.20.0/24` | `192.168.20.1` |
| 30 | IT | `192.168.30.0/24` | `192.168.30.1` |
| 99 | Servers and management | `192.168.99.0/24` | `192.168.99.1` |
| 999 | Unused / native trunk VLAN | No user subnet | — |

The infrastructure server is documented at `192.168.99.2`, and the core switch management SVI at `192.168.99.3`. VLAN 999 is used as the native VLAN on trunk links and as a parking VLAN for unused switch ports.

### Network services

The infrastructure server was used for centralized services during implementation and testing:

- DHCP, including relay from the departmental VLANs
- DNS
- FTP
- SMTP and POP3 email
- Web service

Following the v3.1 hardening review, **plain HTTP and TFTP were disabled; HTTPS remained enabled**. The default FTP account was removed. Refer to the deployment log for the final documented service changes. Historical configuration snapshots may show earlier service states.

## Security controls

### Secure device administration

- SSH version 2 enabled on the router and switches.
- Local user authentication configured.
- Telnet excluded from VTY remote access.
- VTY lines secured with local authentication and an SSH-only transport policy.
- Standard ACL 10 permits remote management from the IT subnet (`192.168.30.0/24`) and is applied inbound to the VTY lines.
- An executive timeout was configured as part of management-session hardening.

### Switch port security

Departmental endpoint access ports were configured with:

```text
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation restrict
spanning-tree portfast
```

Sticky MAC learning records the connected endpoint's MAC address. The maximum of one secure MAC address limits the port to one learned device, while `restrict` drops frames from violating MAC addresses and records the violation without placing the port into the shutdown state.

A replacement/unauthorized endpoint test was performed and the violation counter was checked.

### Inter-department ACL

The extended ACL `BLOCK-HR-SALES` enforces the policy that HR and Sales must not communicate directly with one another:

```text
ip access-list extended BLOCK-HR-SALES
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
```

The ACL is applied inbound on the router's HR and Sales subinterfaces. The explicit deny statements block traffic in both directions; the final permit statement allows other traffic not matched by those entries.

### Trunk and unused-port hardening

The v3.1 audit and remediation included:

- Explicit trunk mode on the identified core-to-access uplink.
- VLAN 999 standardized as the native VLAN on trunk links.
- Allowed-VLAN lists restricted on departmental uplinks.
- Unused switch ports assigned to VLAN 999 and administratively shut down.

## Implementation stages

| Stage | Work completed |
|---|---|
| Day 1 — Office network | Initial topology, router and switch connectivity, server addressing, DHCP, DNS, web, FTP and email service setup, and basic connectivity tests. |
| Day 2 — Enterprise expansion | Hierarchical topology, core and departmental access switches, department/server VLANs, trunking, Router-on-a-Stick, DHCP relay, and inter-VLAN/service testing. |
| Day 3 — Network security | SSH, local device accounts, port security, sticky MAC learning, extended ACL, and security/connectivity validation. |
| v3.1 — Security audit remediation | Configuration review and correction of DHCP scope, trunk configuration, native/allowed VLAN settings, VTY access, management-source restrictions, unused services/accounts, and configuration persistence. |

The detailed activity record, including the issues found and the changes made to resolve them, is in [Documentation/Deployment Log.md](Documentation/Deployment%20Log.md).

## Validation and evidence

The project documentation records successful checks for:

- DHCP address assignment and corrected server-pool gateway/DNS settings.
- DNS resolution and required server connectivity.
- Web, FTP and email service operation at the relevant implementation stages.
- Inter-VLAN routing and permitted IT connectivity.
- HR-to-Sales and Sales-to-HR traffic being blocked by the ACL.
- SSH access from the IT subnet and rejection of SSH attempts from HR and Sales.
- SSH version, ACL entries and ACL match counters.
- Port-security status, sticky MAC learning and violation counters.
- Trunk native-VLAN consistency and allowed-VLAN restrictions.
- VTY authentication and startup-configuration persistence.

See [Documentation/Validation and Troubleshooting.md](Documentation/Validation%20and%20Troubleshooting.md) and the [Screenshots](Screenshots/) directory for the recorded test results and visual evidence.

## Repository structure

```text
.
├── README.md
├── CHANGELOG.md
├── Configurations/
│   ├── Day1/
│   ├── Day2/
│   └── Day3/
├── Documentation/
│   ├── Project Overview.md
│   ├── Network Design.md
│   ├── Deployment Log.md
│   └── Validation and Troubleshooting.md
├── Packet Tracer/
│   ├── Day_1.pkt
│   ├── Day_2.pkt
│   └── Day_3.pkt
└── Screenshots/
    ├── DAY 1/
    ├── DAY 2/
    └── DAY 3/
```

The configuration files are staged exports associated with their respective implementation days. They should be read alongside the v3.1 Deployment Log; they are not represented as a complete export of every final running configuration after remediation.

## Limitations and future development

The network implementation and documented security validation were completed in Packet Tracer. Direct integration of the simulated Packet Tracer network with an external Kali Linux virtual machine running in VMware was not completed. Packet Tracer's simulated environment did not provide a straightforward direct bridge for that setup, so external penetration testing was deferred rather than presented as completed work.

Possible future extensions include:

- Rebuilding the topology in GNS3 or EVE-NG to support external VM connectivity.
- Connecting a Kali Linux VM to an isolated, controlled lab network.
- Performing authorized vulnerability assessment and traffic analysis.
- Expanding monitoring, logging and network access-control capabilities.

These are future development ideas, not deliverables claimed as completed in this repository.

## Security and credential handling

Passwords, plaintext credentials and usable secret values are intentionally excluded from the repository. Configuration examples use placeholders where credentials would otherwise appear. Do not commit live credentials, private keys, or sensitive production configuration.

## Author

**Okedele Abdulsamad (Samad)**  
Computer Engineering undergraduate | Aspiring Cybersecurity Professional  
GitHub: [@GreatDalmon](https://github.com/GreatDalmon)

---

*This repository is a learning project built in a simulated environment. It demonstrates practical networking, configuration, troubleshooting, and security-hardening exercises; it is not a claim of production deployment or a substitute for testing on physical enterprise infrastructure.*
