# Hotel Network Lab – VLANs, Inter-VLAN Routing & DHCP

A two-floor hotel network designed and built in Cisco Packet Tracer.
Devices are grouped into 4 VLANs by role, a router provides inter-VLAN routing (router-on-a-stick) and DHCP, and the VLANs extend across both floors over an 802.1Q trunk.

![Topology](topology.png)

## Network design

| Department | VLAN | Network | Gateway |
|---|---|---|---|
| RECEPTION | 10 | 10.0.10.0/24 | 10.0.10.1 |
| GUEST | 20 | 10.0.20.0/24 | 10.0.20.1 |
| STAFF | 30 | 10.0.30.0/24 | 10.0.30.1 |
| IT | 99 | 10.0.99.0/24 | 10.0.99.1 |

## Topology
- **RTR-01** (Cisco 1941) – router-on-a-stick on G0/1 (subinterfaces .10, .20, .30, .99) and DHCP server
- **SW-01** (Cisco 2960, ground floor) – core switch: Reception, Guest, Staff, IT. G0/1 trunk to router, G0/2 trunk to SW-02
- **SW-02** (Cisco 2960, 1st floor) – guest rooms (VLAN 20) and a staff access point (VLAN 30)
- **Access Point-01** – SSID "Hotel-Staff" with WPA2, used by the housekeeping tablet

## What I configured
- VLANs and access ports on both switches
- 802.1Q trunks: router ↔ SW-01 ↔ SW-02
- Inter-VLAN routing with router-on-a-stick
- DHCP server on the router with one pool per VLAN; addresses .1–.10 excluded in every subnet for static devices
- Printer-01 kept on a static IP (10.0.30.5) inside the excluded range
- Wireless access point for staff devices (WPA2)

## Design decisions
- **Star topology:** floor switches connect to the core switch (SW-01), not to the router, so the same VLANs and subnets span all floors and a failure on one floor does not affect the others.
- **VLANs by role, not location:** a housekeeping tablet on the 1st floor is in the same STAFF network as the printer on the ground floor.

## Troubleshooting
- **Inter-VLAN ping failed:** the cable was on router G0/0 (shut down) while the subinterfaces were on G0/1. Found with `show ip interface brief` and moved the cable.
- **Wrong subnet mask:** Packet Tracer auto-filled the classful mask 255.0.0.0 for 10.x.x.x addresses. I changed it to 255.255.255.0 so hosts send other-VLAN traffic to their gateway.
- **Verifying routing:** a ping between VLANs returned TTL=127, confirming the traffic passed through one router hop.

## Files
- `hotel.pkt` – Packet Tracer file
- `RTR-01.txt`, `SW-01.txt`, `SW-02.txt` – running configurations

## Next steps
- [x] VLANs and inter-VLAN routing
- [x] DHCP
- [x] Second floor with trunk
- [ ] Guest Wi-Fi access point
- [ ] Internet access with NAT
- [ ] ACLs: Guest network cannot reach Reception and IT
- [ ] Port security and SSH management
