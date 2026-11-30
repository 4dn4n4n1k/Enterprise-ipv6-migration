# Routing Design

## 1. Overview

This document describes the routing architecture implemented for the ABC Technologies Ltd. Enterprise IPv4-to-IPv6 Migration project.

The network uses a hub-and-spoke topology consisting of one headquarters (HQ) and two remote branches. HQ acts as the central routing point, connecting both branches through dedicated point-to-point WAN links.

To support the dual-stack migration strategy, two dynamic routing protocols are implemented:

- **OSPFv2:** Handles IPv4 route advertisement and routing.
- **OSPFv3:** Handles IPv6 route advertisement and routing.

Both protocols operate independently in Area 0 (Backbone Area).

## 2. Routing Architecture

### 2.1 Topology

The routing architecture consists of three routers:

| Router | Location | Router ID | Role |
|---|---|---|---|
| HQ-R1 | Headquarters | 1.1.1.1 | Central hub |
| BR1-R1 | Branch 1 | 2.2.2.2 | Remote branch router |
| BR2-R1 | Branch 2 | 3.3.3.3 | Remote branch router |

HQ-R1 maintains separate WAN connections to BR1-R1 and BR2-R1.

Branch-to-branch communication is routed through HQ-R1.

### 2.2 Routing Protocol Selection

**OSPFv2 for IPv4**

OSPFv2 was selected because it provides dynamic route discovery, link-state routing, and automatic route updates when network topology changes.

**OSPFv3 for IPv6**

OSPFv3 was selected to provide dynamic IPv6 routing. It supports IPv6 prefixes and establishes neighbor relationships using IPv6 link-local addressing.

Both protocols use Area 0 to simplify routing administration in this three-router lab topology.

### 2.3 Routing Design Principles

- Dynamic routing is used instead of manually maintaining static routes.
- OSPFv2 and OSPFv3 operate independently.
- All routers participate in Area 0.
- User-facing LAN interfaces are configured as passive interfaces where appropriate.
- WAN interfaces remain active for OSPF neighbor formation.
- Router IDs are manually configured for predictable identification.
- IPv4 and IPv6 routing tables are maintained independently.

## 3. IPv4 Routing Plan

### 3.1 IPv4 Network Prefixes

| Network | IPv4 Prefix | Connected Router |
|---|---|---|
| HQ Administration | 192.168.10.0/24 | HQ-R1 |
| HQ Engineering | 192.168.20.0/24 | HQ-R1 |
| HQ Sales | 192.168.30.0/24 | HQ-R1 |
| Branch 1 LAN | 192.168.40.0/24 | BR1-R1 |
| Branch 2 LAN | 192.168.50.0/24 | BR2-R1 |
| HQ to Branch 1 WAN | 10.0.0.0/30 | HQ-R1, BR1-R1 |
| HQ to Branch 2 WAN | 10.0.0.4/30 | HQ-R1, BR2-R1 |

### 3.2 OSPFv2 Configuration

OSPFv2 uses process ID 1 and Area 0.

Router IDs:

- HQ-R1: 1.1.1.1
- BR1-R1: 2.2.2.2
- BR2-R1: 3.3.3.3

**HQ-R1**

The headquarters router advertises its three internal LAN networks and both WAN networks.

The WAN interfaces are configured as non-passive to establish OSPF neighbor relationships with the branch routers. LAN interfaces remain passive.

**BR1-R1**

Advertises:

- 192.168.40.0/24
- 10.0.0.0/30

**BR2-R1**

Advertises:

- 192.168.50.0/24
- 10.0.0.4/30

Branch WAN interfaces are configured as non-passive to establish OSPF adjacency with HQ-R1.

## 4. IPv6 Routing Plan

### 4.1 IPv6 Network Prefixes

The project uses the documentation IPv6 prefix `2001:db8:1200::/48`.

| Network | IPv6 Prefix | Connected Router |
|---|---|---|
| HQ Administration | 2001:db8:1200:10::/64 | HQ-R1 |
| HQ Engineering | 2001:db8:1200:20::/64 | HQ-R1 |
| HQ Sales | 2001:db8:1200:30::/64 | HQ-R1 |
| Branch 1 LAN | 2001:db8:1200:40::/64 | BR1-R1 |
| Branch 2 LAN | 2001:db8:1200:50::/64 | BR2-R1 |
| HQ to Branch 1 WAN | 2001:db8:1200:ff01::/127 | HQ-R1, BR1-R1 |
| HQ to Branch 2 WAN | 2001:db8:1200:ff02::/127 | HQ-R1, BR2-R1 |

### 4.2 OSPFv3 Configuration

OSPFv3 uses process ID 10 and Area 0.

Router IDs:

- HQ-R1: 1.1.1.1
- BR1-R1: 2.2.2.2
- BR2-R1: 3.3.3.3

IPv6 routing is enabled using:

`ipv6 unicast-routing`

OSPFv3 is activated directly on the relevant IPv6 interfaces using:

`ipv6 ospf 10 area 0`

**HQ-R1**

OSPFv3 is enabled on:

- GigabitEthernet0/0.10
- GigabitEthernet0/0.20
- GigabitEthernet0/0.30
- GigabitEthernet0/1
- GigabitEthernet0/2

**BR1-R1**

OSPFv3 is enabled on:

- GigabitEthernet0/0
- GigabitEthernet0/1

**BR2-R1**

OSPFv3 is enabled on:

- GigabitEthernet0/0
- GigabitEthernet0/1

## 5. Routing Table Expectations

### 5.1 IPv4 Route Distribution

| Router | Expected OSPF-Learned Networks |
|---|---|
| HQ-R1 | 192.168.40.0/24, 192.168.50.0/24 |
| BR1-R1 | 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.50.0/24, 10.0.0.4/30 |
| BR2-R1 | 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24, 10.0.0.0/30 |

### 5.2 IPv6 Route Distribution

| Router | Expected OSPF-Learned Networks |
|---|---|
| HQ-R1 | 2001:db8:1200:40::/64, 2001:db8:1200:50::/64 |
| BR1-R1 | 2001:db8:1200:10::/64, 2001:db8:1200:20::/64, 2001:db8:1200:30::/64, 2001:db8:1200:50::/64 |
| BR2-R1 | 2001:db8:1200:10::/64, 2001:db8:1200:20::/64, 2001:db8:1200:30::/64, 2001:db8:1200:40::/64 |

These are the expected remote prefixes learned through OSPF. Directly connected networks appear separately as connected routes.

## 6. Verification and Testing

The routing implementation was verified using Cisco IOS show commands and end-to-end connectivity tests in Cisco Packet Tracer.

### 6.1 OSPFv2 Verification

Commands executed:

```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
```

Results:

- HQ-R1 successfully established OSPF neighbor relationships with BR1-R1 and BR2-R1.
- BR1-R1 successfully established an OSPF adjacency with HQ-R1.
- BR2-R1 successfully established an OSPF adjacency with HQ-R1.
- All expected remote IPv4 networks appeared in the routing tables.

All expected OSPF neighbor relationships reached the FULL state.

### 6.2 OSPFv3 Verification

Commands executed:

```cisco
show ipv6 ospf neighbor
show ipv6 ospf interface
show ipv6 route ospf
```

Results:

- HQ-R1 established OSPFv3 neighbor relationships with both branch routers.
- BR1-R1 established an OSPFv3 adjacency with HQ-R1.
- BR2-R1 established an OSPFv3 adjacency with HQ-R1.
- All expected remote IPv6 prefixes appeared in the routing tables.

All expected OSPFv3 neighbor relationships reached the FULL state.

### 6.3 End-to-End Connectivity

Connectivity was tested from HQ-PC1 to devices in other VLANs and remote branches.

| Source | Destination | Protocol | Result |
|---|---|---|---|
| HQ-PC1 | HQ-PC2 | IPv4 | Successful |
| HQ-PC1 | HQ-PC2 | IPv6 | Successful |
| HQ-PC1 | Engineering PC1 | IPv4 | Successful |
| HQ-PC1 | Engineering PC1 | IPv6 | Successful |
| HQ-PC1 | BR1-PC1 | IPv4 | Successful |
| HQ-PC1 | BR1-PC1 | IPv6 | Successful |
| HQ-PC1 | BR2-PC1 | IPv4 | Successful |
| HQ-PC1 | BR2-PC1 | IPv6 | Successful |

Initial packet loss during some IPv4 ping tests was attributed to ARP resolution. Subsequent replies confirmed connectivity.

## 7. Default Routing and Failover Considerations

No default route has been configured in the current lab implementation. All participating routers learn the required internal networks through OSPF.

The current hub-and-spoke design has one WAN link per branch. Therefore:

- A failure of the HQ-to-Branch 1 link isolates Branch 1 from HQ and Branch 2.
- A failure of the HQ-to-Branch 2 link isolates Branch 2 from HQ and Branch 1.
- The two existing WAN links do not provide an alternate path for each other.

OSPF can detect adjacency or link failures and remove affected routes, but it cannot provide WAN failover when no alternate physical or logical path exists.

A future enhancement could introduce redundant WAN links, an additional routing path, or an alternative WAN technology.

## 8. Conclusion

The routing architecture successfully implements dual-stack dynamic routing across the headquarters and two remote branches.

OSPFv2 provides IPv4 route distribution, while OSPFv3 provides IPv6 route distribution. Both protocols operate in Area 0, and all expected neighbor relationships reached the FULL state.

The routing tables contain the expected remote networks, and end-to-end IPv4 and IPv6 connectivity has been verified across departmental VLANs and remote branches.

This implementation establishes a functional dual-stack routing foundation for the enterprise IPv4-to-IPv6 migration project.
