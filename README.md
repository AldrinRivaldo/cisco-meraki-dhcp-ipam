# Cisco Meraki DHCP & IP Address Management

[01 · Client VPN](https://github.com/AldrinRivaldo/cisco-meraki-client-vpn)  /  [02 · Group Policy](https://github.com/AldrinRivaldo/cisco-meraki-group-policy-traffic-shaping)  /  **03 · DHCP & IPAM**

I documented DHCP on **VLAN 80** with subnet `192.168.xxx.0/24`. The third octet is masked for privacy. The final capture also shows the next scope, **VLAN 201** with a **/28** prefix. Its DHCP settings are outside the captured view.

| VLAN | Subnet | Lease | DNS servers | Reserved ranges |
|---|---|---|---:|---:|
| 80 | `192.168.xxx.0/24` | 1 day | 2 | 0 |

## 01 · VLAN 80 and DHCP service

[![Full Meraki Dashboard showing VLAN 80, the /24 prefix, DHCP settings and first six mappings](evidence/01-dashboard.png)](evidence/01-dashboard.png)

The Dashboard shows **Run a DHCP server** with a one-day lease and two explicitly configured DNS resolvers. Mandatory DHCP and boot options are disabled. No special DHCP options are listed.

## 02 · Fixed IP assignments

The empty **Reserved IP ranges** section and the populated **Fixed IP assignments** table serve different purposes. A reserved range sets aside a block of addresses. A fixed assignment maps a specific client MAC address to a LAN IP. This scope uses individual mappings.

### Evidence index

| Dashboard capture | Visible rows | Running total |
|---|---:|---:|
| [01 · Table header and first entries](evidence/01-dashboard.png) | 6 | 6 |
| [02 · Continuation](evidence/02-dashboard.png) | 23 | 29 |
| [03 · Continuation](evidence/03-dashboard.png) | 23 | 52 |
| [04 · Continuation](evidence/04-dashboard.png) | 23 | 75 |
| [05 · End of table and VLAN 201](evidence/05-dashboard.png) | 19 | **94** |

The 94 visible rows include an overlapping entry at the boundary of captures 04 and 05. Active leases, unique devices and successful renewals cannot be established from this table alone.

## 03 · How I would verify a mapping

1. Compare an approved test device’s active MAC address with its fixed assignment in the private inventory.
2. Renew its DHCP lease and compare the assigned address, DNS servers and lease duration with the Dashboard settings.
3. Reconnect with the same MAC address and check that the device receives the intended IP again. Record only the pass or fail outcome in public notes.

These are proposed checks. The available evidence covers the Dashboard configuration only.

*All five captures retain their original dimensions. Site and VLAN names, client identifiers, MAC addresses, LAN IPs and portions of subnet addresses are masked.*
