# v3.1 Final Configuration Exports

These files are sanitized text exports prepared from the device `show running-config`
outputs supplied for the v3.1 review.

## Files
- `R1-CORE-v3.1-Final.txt` — router-on-a-stick, DHCP relay, inter-VLAN ACLs and SSH/VTY controls.
- `CORE-SW1-v3.1-Final.txt` — core switching, trunk restrictions, management SVI and unused-port shutdown.
- `HR-SW1-v3.1-Final.txt` — HR access switch, sticky port security and management access controls.
- `SALES-SW1-v3.1-Final.txt` — Sales access switch, sticky port security and management access controls.
- `IT-SW1-v3.1-Final.txt` — IT access switch, sticky port security and management access controls.

## Sanitization and handling
- Enable-secret and local-user secret hashes are replaced with `<REDACTED>`.
- The router's hardware UDI/serial line is intentionally omitted.
- Sticky secure MAC addresses are retained because they are part of the observed port-security configuration.
- These are documentation copies, not ready-to-paste deployment scripts. Replace each `<REDACTED>` value with a newly chosen secret before loading a configuration onto a device.
- Do not publish real passwords, secret hashes, or other device-identifying information.

## Accuracy notes
- Device hostnames are preserved exactly as shown by the supplied configurations (`HR_SW1`, `SALES_SW1`, `IT_SW1`).
- The repeated partial HR configuration text was consolidated into one complete configuration.
- The Sales output supplied ended after the final VTY command; the standard closing `end` marker has been added to make the export readable.
- No network settings or security controls have been added or changed in these exports. They reflect the supplied running-config text, with the sanitization and formatting changes above.
- Operational validation outputs are separate evidence. A configuration line alone does not prove that a control was successfully tested.
