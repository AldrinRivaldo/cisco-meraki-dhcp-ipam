# Cisco Meraki DHCP & IP Address Management

[01 · Client VPN](https://github.com/AldrinRivaldo/cisco-meraki-client-vpn)  /  [02 · Group Policy](https://github.com/AldrinRivaldo/cisco-meraki-group-policy-traffic-shaping)  /  **03 · DHCP & IPAM**

I documented how one Meraki DHCP scope combines automatic addressing with fixed assignments for devices that need a predictable LAN address.

| Fixed assignment rows | Lease time | DNS servers | Reserved IP ranges |
|---:|---|---:|---:|
| **94** | 1 day | 2 | 0 |

## 01 · DHCP service

[![Dashboard showing the DHCP server, one-day lease, custom DNS and no reserved ranges](evidence/01-dhcp.png)](evidence/01-dhcp.png)

The Dashboard shows **Run a DHCP server** with a one-day lease and two explicitly configured DNS resolvers. Mandatory DHCP and boot options are disabled. No special DHCP options are listed.

## 02 · Fixed IP assignments

[![Six fixed assignment rows with client names, MAC addresses and LAN IPs concealed individually](evidence/02-assignments.png)](evidence/02-assignments.png)

The empty **Reserved IP ranges** section and the populated **Fixed IP assignments** table serve different purposes. A reserved range sets aside a block of addresses. A fixed assignment maps a specific client MAC address to a LAN IP. This scope uses individual mappings.

### Evidence index

| Dashboard capture | Visible rows | Running total |
|---|---:|---:|
| [01 · Table header and first entries](evidence/02-assignments.png) | 6 | 6 |
| [02 · Continuation](evidence/03-assignments.png) | 23 | 29 |
| [03 · Continuation](evidence/04-assignments.png) | 23 | 52 |
| [04 · Continuation](evidence/05-assignments.png) | 23 | 75 |
| [05 · End of table](evidence/06-assignments.png) | 19 | **94** |

The count reflects visible configuration rows across five captures. Active leases, unique devices and successful renewals cannot be established from this table alone.

## 03 · How I would verify a mapping

1. Compare an approved test device’s active MAC address with its fixed assignment in the private inventory.
2. Renew its DHCP lease and compare the assigned address, DNS servers and lease duration with the Dashboard settings.
3. Reconnect with the same MAC address and check that the device receives the intended IP again. Record only the pass or fail outcome in public notes.

These are proposed checks. The available evidence covers the Dashboard configuration only.

*Site names, VLAN identifiers, client names, MAC addresses and internal IPs have been removed from the published images.*
