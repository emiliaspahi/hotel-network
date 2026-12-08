# Hotel Network Lab – VLANs, Inter-VLAN Routing, DHCP & ACLs

A two-floor hotel network designed and built in Cisco Packet Tracer.
Devices are grouped into VLANs by role, a router provides inter-VLAN routing (router-on-a-stick) and DHCP, the VLANs extend across both floors over 802.1Q trunks, and a separate server network is protected with an ACL.

![Topology](topology.png)

## Network design

| Network | VLAN | Subnet | Gateway | Access to servers |
|---|---|---|---|---|
| RECEPTION | 10 | 10.0.10.0/24 | 10.0.10.1 | ✅ |
| GUEST | 20 | 10.0.20.0/24 | 10.0.20.1 | ❌ |
| STAFF | 30 | 10.0.30.0/24 | 10.0.30.1 | ❌ |
| IT | 99 | 10.0.99.0/24 | 10.0.99.1 | ✅ |
| SERVERS | – | 10.0.50.0/24 | 10.0.50.1 | – |

## Topology
- **RTR-01** (Cisco 1941) – G0/1: router-on-a-stick (subinterfaces .10, .20, .30, .99), DHCP server. G0/0: server network
- **SW-01** (Cisco 2960, ground floor) – core switch: Reception, Guest, Staff, IT. Trunks to RTR-01 and SW-02
- **SW-02** (Cisco 2960, 1st floor) – guest rooms (VLAN 20) and a staff access point (VLAN 30)
- **SW-SRV** (Cisco 2960) – server room switch
- **SRV-BOOKING** (10.0.50.10) – booking system
- **SRV-FILES** (10.0.50.11) – file server
- **Access Point-01** – SSID "Hotel-Staff" with WPA2-PSK/AES, used by the housekeeping tablet

## What I configured
- VLANs and access ports on both floor switches
- 802.1Q trunks: RTR-01 ↔ SW-01 ↔ SW-02
- Inter-VLAN routing with router-on-a-stick
- DHCP server on the router with one pool per VLAN; addresses .1–.10 excluded for static devices
- Static IPs for the printer (10.0.30.5) and the servers
- Wireless access point for staff devices (WPA2)
- Standard ACL on RTR-01 G0/0 (outbound): only Reception and IT can reach the servers

## Design decisions
- **IP plan:** 10.0.0.0/8 private range, with the third octet matching the VLAN number (VLAN 10 → 10.0.10.0/24). Leaves room to grow, e.g. more hotels in the chain.
- **Star topology:** floor switches connect to the core switch (SW-01), not to the router, so the same VLANs span all floors.
- **VLANs by role, not location:** a housekeeping tablet on the 1st floor is in the same STAFF network as the printer on the ground floor.
- **Separate server network:** the servers have their own routed interface (G0/0), since their subnet exists in only one place.
- **Least privilege:** only the departments that need the servers can reach them. The ACL permits whole VLAN subnets instead of single hosts, so new devices in Reception or IT get access automatically, even with DHCP addresses.
- **ACL placement:** a standard ACL only checks the source, so it is placed close to the destination (G0/0 outbound) to avoid blocking other traffic.

## Troubleshooting
- **Inter-VLAN ping failed:** the cable was on router G0/0 (shut down) while the subinterfaces were on G0/1. Found with `show ip interface brief` and moved the cable.
- **Wrong subnet mask:** Packet Tracer auto-filled the classful mask 255.0.0.0 for 10.x.x.x addresses. Changed it to 255.255.255.0 so hosts send other-VLAN traffic to their gateway.
- **Verifying routing:** a ping between VLANs returned TTL=127, confirming one router hop.
- **Verifying the ACL:** `show access-lists` shows the match counters for permitted and denied traffic.

## Files
- `hotel.pkt` – Packet Tracer file
- `RTR-01.txt`, `SW-01.txt`, `SW-02.txt`, `SW-SRV.txt` – running configurations

## Next steps
- [x] VLANs and inter-VLAN routing
- [x] DHCP
- [x] Second floor with trunk
- [x] Staff Wi-Fi (WPA2)
- [x] Server network with standard ACL
- [ ] Extended ACL: Guest network cannot reach Reception, Staff and IT
- [ ] Guest Wi-Fi access point
- [ ] Internet access with NAT
- [ ] Port security and SSH management
