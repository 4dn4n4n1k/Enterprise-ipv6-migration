# Enterprise IPv4-to-IPv6 Migration
## 02. Logical Network Architecture

**Organization:** ABC Technologies Ltd.  
**Architecture:** Hub-and-Spoke  
**Network Model:** Enterprise Dual-Stack  
**Simulation Platform:** Cisco Packet Tracer

---

## 1. Architecture Overview

The proposed network follows a hub-and-spoke architecture in which the headquarters serves as the central routing location for two remote branch offices.

The network consists of three routers, three Layer 2 switches, and ten end-user devices.

Headquarters contains three separate departmental VLANs: Administration, Engineering, and Sales. Each remote branch contains an independent local area network.

IPv4 and IPv6 will operate simultaneously across the network as part of the dual-stack migration strategy.

## 2. Physical Network Components

| Device Name | Device Model | Location | Responsibility |
|---|---|---|---|
| HQ-R1 | Cisco 2911 | Headquarters | Central routing |
| BR1-R1 | Cisco 2911 | Branch 1 | Branch routing |
| BR2-R1 | Cisco 2911 | Branch 2 | Branch routing |
| HQ-SW1 | Cisco 2960-24TT | Headquarters | Departmental switching |
| BR1-SW1 | Cisco 2960-24TT | Branch 1 | Branch access switching |
| BR2-SW1 | Cisco 2960-24TT | Branch 2 | Branch access switching |

Total infrastructure:
- 3 routers
- 3 switches
- 10 end-user PCs

## 3. Logical Network Segmentation

| Location | Network Segment | VLAN ID | End Devices |
|---|---|---|---:|
| Headquarters | Administration | 10 | 2 |
| Headquarters | Engineering | 20 | 2 |
| Headquarters | Sales | 30 | 2 |
| Branch 1 | General Office | 40 | 2 |
| Branch 2 | General Office | 50 | 2 |

Each network segment will receive its own IPv4 and IPv6 subnet.

## 4. Physical Connection Architecture

### 4.1 Headquarters

The headquarters router connects to the headquarters switch using a VLAN trunk.

The router will use router-on-a-stick configuration to provide Layer 3 gateways for the three departmental VLANs.

| Source | Interface | Destination | Interface |
|---|---|---|---|
| HQ-R1 | GigabitEthernet 0/0 | HQ-SW1 | FastEthernet 0/24 |

Departmental access ports:

| Device | Switch Interface | VLAN |
|---|---|---|
| HQ-ADMIN-PC1 | Fa0/1 | 10 |
| HQ-ADMIN-PC2 | Fa0/2 | 10 |
| HQ-ENG-PC1 | Fa0/3 | 20 |
| HQ-ENG-PC2 | Fa0/4 | 20 |
| HQ-SALES-PC1 | Fa0/5 | 30 |
| HQ-SALES-PC2 | Fa0/6 | 30 |

### 4.2 Branch 1

| Source | Interface | Destination | Interface |
|---|---|---|---|
| BR1-R1 | GigabitEthernet 0/0 | BR1-SW1 | FastEthernet 0/24 |
| BR1-R1 | GigabitEthernet 0/1 | HQ-R1 | GigabitEthernet 0/1 |

Branch 1 access ports:

| Device | Switch Interface | VLAN |
|---|---|---|
| BR1-PC1 | Fa0/1 | 40 |
| BR1-PC2 | Fa0/2 | 40 |

### 4.3 Branch 2

| Source | Interface | Destination | Interface |
|---|---|---|---|
| BR2-R1 | GigabitEthernet 0/0 | BR2-SW1 | FastEthernet 0/24 |
| BR2-R1 | GigabitEthernet 0/1 | HQ-R1 | GigabitEthernet 0/2 |

Branch 2 access ports:

| Device | Switch Interface | VLAN |
|---|---|---|
| BR2-PC1 | Fa0/1 | 50 |
| BR2-PC2 | Fa0/2 | 50 |

## 5. Network Routing Architecture

The headquarters router will act as the central routing point for both branch offices.

The routing architecture will consist of:

- OSPFv2 for IPv4 dynamic routing.
- OSPFv3 for IPv6 dynamic routing.
- Point-to-point Ethernet WAN connections between headquarters and branches.
- Router-on-a-stick at headquarters.
- Dedicated physical LAN interfaces at the branch routers.

The WAN links will use separate point-to-point IPv4 and IPv6 subnets.

## 6. VLAN Architecture

VLAN segmentation will provide logical separation between the different organizational departments.

The headquarters switch will carry VLANs 10, 20, and 30 over a trunk connection to HQ-R1.

The branch switches will use VLAN 40 and VLAN 50 respectively.

Each branch router will provide the default gateway for its local network.

## 7. Dual-Stack Deployment

All five LAN segments will support both IPv4 and IPv6.

The migration will retain existing IPv4 functionality while introducing IPv6 connectivity.

The implementation will demonstrate:

- IPv4 and IPv6 addressing.
- IPv4 and IPv6 routing.
- IPv6 host autoconfiguration.
- Inter-site communication.
- DNS compatibility.
- IPv4 and IPv6 security policies.

## 8. Architecture Assumptions

1. Headquarters acts as the central routing location.
2. Both remote branches connect directly to headquarters.
3. Each department operates in a dedicated VLAN.
4. Each LAN receives an independent IPv4 and IPv6 subnet.
5. Router-on-a-stick is used for headquarters departmental routing.
6. Branch routers use dedicated LAN interfaces.
7. WAN links use routed Ethernet interfaces.
8. The IPv6 prefix supplied in the project scenario is used within the isolated simulation environment.
9. The initial implementation does not include a public Internet or production ISP connection.
10. Routing and addressing will be validated before the migration is considered complete.

## 9. Scalability Considerations

The architecture allows additional departments and branch offices to be introduced without redesigning the entire network.

Additional VLANs and IPv6 `/64` subnets can be allocated from the organization's `/48` prefix.

The hub-and-spoke topology also allows centralized routing and security policy management.

## 10. Project Status

**Architecture Status:** Design documented.  
**Simulation Platform:** Cisco Packet Tracer.  
**Next Milestone:** IPv4 and IPv6 addressing plan.

