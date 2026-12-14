# Cisco Networking Labs

**Author:** Jamal Winder
**Context:** UMGC CMIT 351 — Cisco Packet Tracer labs

## CMIT 351 Project 2: VLAN & Inter-VLAN Routing

Configuration and validation of a segmented network in Cisco Packet Tracer:

- **VLANs 10/20/30/40** (plus management VLAN 99) with access-port assignments verified via `show vlan brief` and `show interfaces switchport`.
- **Router-on-a-stick:** R1 subinterfaces Fa0/0.10–Fa0/0.40 with dot1Q encapsulation serving as Layer 3 gateways, verified up/up with `show ip interface brief`.
- **Trunking:** S1 Fa0/1 trunk carrying all VLANs, confirmed with `show interfaces trunk` and CDP neighbor checks.
- **Troubleshooting:** Diagnosed and fixed a missing VLAN 40 subinterface and subinterfaces initially built on the wrong physical interface; documented evidence (0% packet-loss pings across all VLANs) where the autograder disagreed with the working configuration.

## Skills demonstrated

VLAN design and segmentation · Inter-VLAN routing · 802.1Q trunking · Cisco IOS verification commands · Systematic connectivity testing and troubleshooting

## CMIT 351 Project 1: Connectivity Troubleshooting

Systematic fault isolation in Packet Tracer: intra-VLAN switching confirmed working while gateway pings failed, localizing the fault to the router's VLAN 10 subinterface/trunk path; VLAN 20 gateway reachable but inter-VLAN and management VLAN 99 access failing — each result mapped to a specific likely cause and verification command.

## Deliverables

- [CMIT 351 Project 1 Connectivity Troubleshooting (PDF)](CMIT351-Project1-Connectivity-Troubleshooting.pdf) — 8 pages with screenshot evidence.
- [CMIT 351 Project 2 VLAN & Inter-VLAN Routing (PDF)](CMIT351-VLAN-InterVLAN-Routing.pdf) — 4 pages with screenshot evidence.
- [IPv4 Subnet Design (PDF)](CLCS635-IPv4-Subnet-Design.pdf) — 8 pages (CLCS 635): CIDR design dividing 172.16.64.0/18 into eight /21 subnets (2,046 usable hosts each) for six regional offices with two reserved for growth; binary representations, usable ranges, efficiency analysis.
- [CMIT 495 SDN & IBN Healthcare Proposal (PDF)](CMIT495-SDN-IBN-Healthcare-Proposal.pdf) — 5 pages: software-defined and intent-based networking modernization for a healthcare organization, evaluating OpenDaylight, Cisco DNA Center, and Juniper Tungsten Fabric against HIPAA compliance, automation, and scalability needs with a phased deployment strategy.
