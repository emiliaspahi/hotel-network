# Hotel Network Lab – VLANs & Inter-VLAN Routing

A small hotel network designed and built in Cisco Packet Tracer.
The network is split into 4 departments, each in its own VLAN, with a router providing inter-VLAN routing (router-on-a-stick).

![Topology](topology.png)

## Network design

| Department | VLAN | Network | Gateway | Devices |
|---|---|---|---|---|
| RECEPTION | 10 | 10.0.10.0/24 | 10.0.10.1 | Laptop-01, PC-01 |
| GUEST | 20 | 10.0.20.0/24 | 10.0.20.1 | Laptop-02, Laptop-03 |
| STAFF | 30 | 10.0.30.0/24 | 10.0.30.1 | Printer-01 (static 10.0.30.5), Laptop-04 |
| IT | 99 | 10.0.99.0/24 | 10.0.99.1 | PC-02 |

## Devices
- **RTR-01** – Cisco 1941 router, subinterfaces G0/1.10, .20, .30, .99 (802.1Q)
- **SW-01** – Cisco 2960 switch, access ports Fa0/1–7, trunk on G0/1

## What I configured
- Created VLANs and assigned access ports on the switch
- Configured an 802.1Q trunk between the switch and the router
- Configured router-on-a-stick for inter-VLAN routing
- Assigned static IPs, /24 masks and default gateways to all hosts

## Troubleshooting
**Problem:** Inter-VLAN ping failed even though the router subinterfaces were configured correctly.
**Cause:** The cable was connected to G0/0 (administratively down), while the subinterfaces were configured on G0/1.
**Fix:** Found it with `show ip interface brief` and moved the cable to G0/1.

**Note:** Packet Tracer auto-filled the classful mask 255.0.0.0 for 10.x.x.x addresses. I changed it to 255.255.255.0 on every host, so that hosts send traffic for other VLANs to their default gateway.

## Files
- `hotel.pkt` – Packet Tracer file
- `RTR-01.txt`, `SW-01.txt` – running configurations

## Next steps
- [ ] DHCP on the router for each VLAN
- [ ] ACLs: Guest network cannot reach Reception and IT
- [ ] Port security on access ports
- [ ] SSH management from the IT VLAN
