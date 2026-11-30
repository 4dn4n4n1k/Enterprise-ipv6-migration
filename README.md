# Enterprise IPv4-to-IPv6 Migration

A Cisco Packet Tracer enterprise networking project demonstrating a dual-stack IPv4/IPv6 network across a headquarters and two remote branches. The project covers network architecture, VLAN segmentation, inter-VLAN routing, OSPFv2/OSPFv3, secure device management, Layer 2 hardening, and connectivity validation.

> **Simulation environment:** Cisco Packet Tracer  
> **Organization:** ABC Technologies Ltd. (fictional)  
> **Network design:** Hub-and-spoke, dual-stack IPv4/IPv6

---

## 1. Network Topology

The simulated enterprise network consists of one headquarters and two remote branches. HQ provides WAN connectivity to both branches.

![Enterprise network topology](enterprise-ipv6-migration/evidence/screenshots/topology.png)

### Devices

| Device type | Model | Quantity |
|---|---|---:|
| Router | Cisco 2911 | 3 |
| Switch | Cisco Catalyst 2960-24TT | 3 |
| End-user PCs | Packet Tracer PC-PT | 10 |

### Sites and network segments

| Site | Segment | VLAN | IPv4 subnet | IPv6 subnet |
|---|---|---:|---|---|
| Headquarters | Administration | 10 | `192.168.10.0/24` | `2001:DB8:1200:10::/64` |
| Headquarters | Engineering | 20 | `192.168.20.0/24` | `2001:DB8:1200:20::/64` |
| Headquarters | Sales | 30 | `192.168.30.0/24` | `2001:DB8:1200:30::/64` |
| Branch 1 | Branch LAN | 40 | `192.168.40.0/24` | `2001:DB8:1200:40::/64` |
| Branch 2 | Branch LAN | 50 | `192.168.50.0/24` | `2001:DB8:1200:50::/64` |

WAN links:

| Link | IPv4 subnet | IPv6 subnet |
|---|---|---|
| HQ–Branch 1 | `10.0.0.0/30` | `2001:DB8:1200:FF01::/127` |
| HQ–Branch 2 | `10.0.0.4/30` | `2001:DB8:1200:FF02::/127` |

The `2001:DB8::/32` prefix is reserved for documentation and lab examples. These IPv6 addresses are for simulation and should not be used as globally routable production addresses.

---

## 2. Project Objectives

- Design a multi-site enterprise network.
- Introduce IPv6 alongside the existing IPv4 addressing plan.
- Segment headquarters departments using VLANs.
- Configure inter-VLAN routing using router-on-a-stick.
- Establish dynamic IPv4 and IPv6 routing using OSPFv2 and OSPFv3.
- Enable secure remote device administration using SSH.
- Restrict management access using IPv4 and IPv6 access control lists where supported.
- Apply Layer 2 protections on access switches.
- Validate addressing, routing, and end-to-end connectivity.

---

## 3. Technologies and Concepts

| Area | Technologies / concepts |
|---|---|
| Network simulation | Cisco Packet Tracer |
| Routing | OSPFv2, OSPFv3 |
| Addressing | IPv4, IPv6 dual-stack |
| Switching | VLANs, IEEE 802.1Q trunking |
| Inter-VLAN routing | Router-on-a-stick |
| Remote administration | SSH version 2 |
| Access control | IPv4 standard ACLs, IPv6 ACLs |
| Layer 2 security | Port Security, sticky MAC learning, restrict mode |
| STP protections | PortFast, BPDU Guard |
| Switch hygiene | Unused VLAN and shutdown of unused ports |

---

## 4. Implementation Highlights

### Dual-stack routing

IPv4 and IPv6 were configured on the router interfaces. OSPFv2 advertises IPv4 networks, while OSPFv3 advertises IPv6 networks. The routers form a hub-and-spoke topology with HQ connected to each branch.

### VLAN segmentation and trunking

HQ uses three departmental VLANs (10, 20, and 30). Each branch uses a separate LAN VLAN (40 and 50). The HQ router connection uses an 802.1Q trunk to support router-on-a-stick inter-VLAN routing.

**HQ VLAN verification**

![HQ VLAN verification](enterprise-ipv6-migration/evidence/screenshots/hq-vlan-validation.png)

**HQ trunk verification**

![HQ trunk verification](enterprise-ipv6-migration/evidence/screenshots/hq-trunk-validation.png)

### Dynamic routing

OSPFv2 and OSPFv3 were configured in Area 0. The captured HQ router output shows both branch routers in the `FULL` neighbor state.

![OSPF neighbor verification](enterprise-ipv6-migration/evidence/screenshots/ospf-neighbor-validation.png)

### End-to-end IPv4 and IPv6 connectivity

The screenshots below show successful IPv4 and IPv6 ping tests from the HQ administration PC, including connectivity to the local subnet and a remote IPv6 destination.

![IPv4 and IPv6 connectivity tests](enterprise-ipv6-migration/evidence/screenshots/ipv4-ipv6-connectivity.png)

The HQ administration PC's configured IPv4 and IPv6 addresses and default gateways are shown here:

![HQ PC addressing](enterprise-ipv6-migration/evidence/screenshots/hq-pc-ipv6-configuration.png)

An additional capture shows the PC addressing details in the Packet Tracer command prompt:

![HQ PC addressing details](enterprise-ipv6-migration/evidence/screenshots/hq-pc-ipv6-configuration-detail.png)

---

## 5. Security Controls

### SSH management

SSH version 2 and local user authentication were configured on the routers and switches. IPv4 SSH access was tested successfully from the authorized HQ administration PC.

### Management-plane access control

An IPv4 standard ACL was applied to VTY lines to permit the authorized administration host (`192.168.10.10`) and deny other IPv4 management sources.

An IPv6 management ACL was configured on the three routers to permit SSH from the authorized HQ administration PC's IPv6 address (`2001:DB8:1200:10::10`) and deny other IPv6 SSH sources.

**IPv6 SSH limitation:** IPv6 reachability was verified with ping, but IPv6 SSH sessions from the Packet Tracer PC command prompt closed before successful authentication, including during a test with the IPv6 VTY ACL temporarily removed. Therefore, IPv6 SSH is documented as configured but not successfully validated.

The simulated Catalyst 2960 IOS on BR1-SW1 did not recognize the IPv6 ACL commands. IPv4-based management access control was retained for that switch. Switch IPv6 ACL support should not be inferred for devices where it was not verified.

### Port Security

Port Security was configured on PC-facing access ports with a maximum of one MAC address, sticky MAC learning, and `restrict` violation mode.

The HQ-SW1 output below shows one learned MAC address on each of its six protected access ports and zero recorded violations in that capture.

![HQ switch port security](enterprise-ipv6-migration/evidence/screenshots/hq-port-security.png)

BR1-SW1 VLAN membership, interface status, and port-security summary were also captured. The shown port-security output reports zero current learned addresses at the time of that capture, so it is configuration/status evidence rather than proof of sticky MAC learning on those ports.

![BR1 switch VLAN, status, and port-security output](enterprise-ipv6-migration/evidence/screenshots/br1-switch-vlan-status-port-security.png)

### PortFast, BPDU Guard, and unused ports

PortFast and BPDU Guard were configured on PC-facing access ports. Unused switch ports were assigned to VLAN 999 and administratively disabled. These controls were configured as part of the Layer 2 hardening work. A BPDU-triggered shutdown test was not performed.

---

## 6. Validation Summary

| Validation area | Recorded result |
|---|---|
| IPv4 addressing and gateway configuration | Implemented and tested |
| IPv6 addressing and gateway configuration | Implemented and tested |
| HQ VLAN membership | Verified |
| HQ 802.1Q trunk | Verified |
| OSPFv2 neighbor relationships | Verified during implementation |
| OSPFv3 neighbor relationships | Verified during implementation |
| IPv4 inter-site connectivity | Tested successfully |
| IPv6 inter-site connectivity | Tested successfully |
| IPv4 SSH management | Tested successfully |
| IPv4 management ACL | Configured and tested |
| IPv6 router ACL configuration | Configured and inspected |
| IPv6 SSH | Not successfully validated |
| HQ-SW1 port security | One learned MAC per protected port in captured output |
| BR1-SW1 port security | Configured; captured summary showed zero learned addresses |
| BR2-SW1 port security | Configured; final evidence should be added if available |
| Port-security violation behavior | Controlled violation test not confirmed in the recorded evidence |
| PortFast and BPDU Guard | Configured; BPDU-triggered behavior not tested |
| Unused-port shutdown | Configured and inspected |

### Useful verification commands

```cisco
show ip interface brief
show ipv6 interface brief
show vlan brief
show interfaces trunk
show ip ospf neighbor
show ipv6 ospf neighbor
show ip route
show ipv6 route
show ip ssh
show access-lists
show ipv6 access-list
show port-security
show port-security address
show spanning-tree summary
```

---

## 7. Repository Structure

```text
Enterprise-ipv6-migration/
├── README.md
├── assets/
│   ├── topology.png
│   ├── hq-port-security.png
│   ├── ospf-neighbor-validation.png
│   ├── hq-vlan-validation.png
│   ├── hq-trunk-validation.png
│   ├── ipv4-ipv6-connectivity.png
│   └── ...
├── docs/
│   ├── 01-requirements.md
│   ├── 02-network-architecture.md
│   ├── 03-ipv4-addressing.md
│   ├── 04-ipv6-addressing.md
│   ├── 05-routing-design.md
│   ├── 06-migration-plan.md
│   ├── 07-risk-assessment.md
│   └── 08-testing-report.md
├── topology/
│   ├── diagrams/
│   └── packet-tracer/
├── configurations/
│   ├── headquarters/
│   ├── branch-1/
│   └── branch-2/
└── evidence/
    ├── screenshots/
    ├── packet-captures/
    └── test-results/
```

The `assets/` folder in this README package contains the screenshots embedded above. You can keep these images in the repository root's `assets/` directory so the relative image links render correctly on GitHub.

---

## 8. Project Deliverables

- Cisco Packet Tracer topology.
- IPv4 and IPv6 addressing plan.
- Router and switch configurations.
- VLAN and routing implementation.
- Management access controls.
- Layer 2 security configurations.
- Network validation screenshots.
- Architecture, migration, risk, and testing documentation.

---

- GitHub: [4dn4n4n1k](https://github.com/4dn4n4n1k)

---

## 10. Disclaimer

This project is an educational network simulation built with Cisco Packet Tracer. Device feature availability and protocol behavior in Packet Tracer may differ from physical Cisco hardware and production IOS releases. The IPv6 documentation prefix is intended for laboratory use only.
