# Mini Networking Lab

A self-built enterprise network simulation in Cisco Packet Tracer 9.0.1, built to practise core networking and troubleshooting skills.

> This is a lab simulation, not production experience.

## What this lab covers

- Router and switch configuration
- IP addressing and subnetting
- VLANs and 802.1Q trunking
- Inter-VLAN routing (router-on-a-stick)
- DHCP (one pool per VLAN) and DNS
- Packet analysis in Packet Tracer Simulation mode (ARP, ICMP)
- Troubleshooting: interface down, wrong IP

## Topology

- 1 x Cisco 1941 router
- 2 x Cisco 2960 switches (Switch0 = left, Switch0(1) = right)
- 4 x PCs, 1 x Server

| Link | Ports |
|---|---|
| Router to Switch0 (trunk) | Router Gig0/0 <-> Switch0 Gig0/1 |
| Switch0 to Switch0(1) (trunk) | Fa0/3 <-> Fa0/3 |
| Server0 to Switch0 | Fa0/4 (VLAN 20) |
| PC1 / PC2 to Switch0 | Fa0/1 (VLAN 10) / Fa0/2 (VLAN 20) |
| PC3 / PC4 to Switch0(1) | Fa0/1 (VLAN 10) / Fa0/2 (VLAN 20) |

Router Gig0/1 is shut down (unused after moving to router-on-a-stick).

## IP addressing

| VLAN | Name | Subnet | Gateway | DHCP range |
|---|---|---|---|---|
| 10 | USERS | 192.168.1.0/24 | 192.168.1.1 | .21 onwards |
| 20 | IT_SUPPORT | 192.168.20.0/24 | 192.168.20.1 | .21 onwards |

| Device | Address | Type |
|---|---|---|
| Router Gig0/0.10 | 192.168.1.1/24 | Static (dot1Q 10) |
| Router Gig0/0.20 | 192.168.20.1/24 | Static (dot1Q 20) |
| Server0 (DNS) | 192.168.20.10/24 | Static |
| PCs | from DHCP | Dynamic |

Excluded from DHCP: 192.168.1.1-.20 and 192.168.20.1-.20.
DNS record: `noc.local` -> 192.168.20.10 (DHCP hands out 192.168.20.10 as DNS server).

## Verification highlights

- `show interfaces trunk` on both switches: trunking, VLANs 1,10,20 active
- `show ip route` on router: 192.168.1.0/24 (Gig0/0.10) and 192.168.20.0/24 (Gig0/0.20)
- `show ip dhcp binding`: all four PCs received addresses from the correct pool
- Inter-VLAN ping between all PCs: successful (TTL 127 shows the router hop)
- `nslookup noc.local` and `ping noc.local`: resolved to 192.168.20.10
- Simulation mode: ARP request is a broadcast (FFFF.FFFF.FFFF); inter-VLAN ICMP travels PC -> switch -> router -> switch -> destination

## Incident reports

### Incident 1: Interface down

| | |
|---|---|
| Symptom | PC1 could not ping its gateway 192.168.1.1 (Request timed out) |
| Diagnosis | `show ip interface brief` showed Gig0/0 and subinterfaces .10 / .20 as administratively down |
| Root cause | `shutdown` on router interface Gig0/0 |
| Fix | `interface gigabitEthernet 0/0` then `no shutdown` |
| Verification | Interfaces up/up, ping to gateway succeeded |

### Incident 2: Wrong IP address

| | |
|---|---|
| Symptom | PC1 could not ping its gateway (100% loss) |
| Diagnosis | `ipconfig` showed IP 192.168.50.22 with gateway 192.168.1.1, different subnets |
| Root cause | PC configured with a static IP outside the VLAN 10 subnet |
| Fix | Set PC1 back to DHCP, received 192.168.1.22 |
| Verification | `ipconfig` showed correct IP and gateway, ping succeeded |

## Screenshots

### Topology
![Topology](topology.png.png)

### Routing table and DHCP bindings
![show ip route and DHCP binding](show-ip-route-dhcp-binding.png.png)

### Router interface status
![show ip interface brief](show-ip-interface-brief.png.png)

### DNS test from PC1
![ping and nslookup](dns-ping-nslookup.png.png)

## Repository contents

- `router-config.txt`
- `left-switch-config.txt`
- `right-switch-config.txt`
- Screenshots (`.png` files above)
- Packet Tracer project file (`.pkt`)

## Not covered yet

Wireshark real-capture analysis, TCP handshake analysis, and the wrong-gateway, VLAN mismatch and DNS failure scenarios.
