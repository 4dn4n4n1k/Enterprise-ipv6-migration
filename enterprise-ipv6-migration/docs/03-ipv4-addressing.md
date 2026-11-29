# Enterprise IPv4-to-IPv6 Migration
## 03. IPv4 Addressing and Subnetting Plan

**Organization:** ABC Technologies Ltd.  
**Addressing Type:** Private IPv4  
**Address Space:** 192.168.0.0/16  
**WAN Address Space:** 10.0.0.0/30 and 10.0.0.4/30

---

## 1. Addressing Strategy

The enterprise network will use private IPv4 addressing based on the RFC 1918 address space.

The addressing architecture separates headquarters departments and remote branch networks into independent IPv4 subnets.

The following allocation strategy will be used:

- `/24` subnets for all five LAN segments.
- `/30` subnets for point-to-point WAN connections.
- Static IPv4 addressing for the initial end-user devices.
- Dedicated router interface addresses as default gateways.

The `/24` LAN allocations provide additional capacity for future network expansion.

## 2. LAN Subnet Allocation

| Location | Network Segment | Network Address | Subnet Mask | CIDR |
|---|---|---|---|---|
| HQ | Administration | 192.168.10.0 | 255.255.255.0 | /24 |
| HQ | Engineering | 192.168.20.0 | 255.255.255.0 | /24 |
| HQ | Sales | 192.168.30.0 | 255.255.255.0 | /24 |
| Branch 1 | General Office | 192.168.40.0 | 255.255.255.0 | /24 |
| Branch 2 | General Office | 192.168.50.0 | 255.255.255.0 | /24 |

## 3. Subnet Calculation

Each LAN uses a `/24` subnet.

| Parameter | Value |
|---|---|
| Network bits | 24 |
| Host bits | 8 |
| Subnet mask | 255.255.255.0 |
| Total addresses | 256 |
| Usable host addresses | 254 |
| Broadcast address | Last address in subnet |

### 3.1 Detailed Subnet Information

| Network | Network Address | First Usable | Last Usable | Broadcast |
|---|---|---|---|---|
| Administration | 192.168.10.0 | 192.168.10.1 | 192.168.10.254 | 192.168.10.255 |
| Engineering | 192.168.20.0 | 192.168.20.1 | 192.168.20.254 | 192.168.20.255 |
| Sales | 192.168.30.0 | 192.168.30.1 | 192.168.30.254 | 192.168.30.255 |
| Branch 1 | 192.168.40.0 | 192.168.40.1 | 192.168.40.254 | 192.168.40.255 |
| Branch 2 | 192.168.50.0 | 192.168.50.1 | 192.168.50.254 | 192.168.50.255 |

## 4. Default Gateway Allocation

| Network Segment | Default Gateway | Gateway Device |
|---|---|---|
| Administration | 192.168.10.1 | HQ-R1 |
| Engineering | 192.168.20.1 | HQ-R1 |
| Sales | 192.168.30.1 | HQ-R1 |
| Branch 1 | 192.168.40.1 | BR1-R1 |
| Branch 2 | 192.168.50.1 | BR2-R1 |

The headquarters router will use router-on-a-stick configuration to provide gateways for the three departmental VLANs.

The branch routers will use dedicated LAN interfaces.

## 5. WAN Point-to-Point Address Allocation

The headquarters and branch routers will communicate through two independent point-to-point Ethernet connections.

A `/30` subnet is allocated to each WAN connection.

### 5.1 Headquarters to Branch 1

**Network:** 10.0.0.0/30

**Subnet Mask:** 255.255.255.252

| Device | Interface | IPv4 Address |
|---|---|---|
| HQ-R1 | GigabitEthernet0/1 | 10.0.0.1/30 |
| BR1-R1 | GigabitEthernet0/1 | 10.0.0.2/30 |

Additional subnet information:

- Network address: 10.0.0.0
- First usable address: 10.0.0.1
- Last usable address: 10.0.0.2
- Broadcast address: 10.0.0.3

### 5.2 Headquarters to Branch 2

**Network:** 10.0.0.4/30

**Subnet Mask:** 255.255.255.252

| Device | Interface | IPv4 Address |
|---|---|---|
| HQ-R1 | GigabitEthernet0/2 | 10.0.0.5/30 |
| BR2-R1 | GigabitEthernet0/1 | 10.0.0.6/30 |

Additional subnet information:

- Network address: 10.0.0.4
- First usable address: 10.0.0.5
- Last usable address: 10.0.0.6
- Broadcast address: 10.0.0.7

## 6. Router Interface Addressing

### 6.1 Headquarters Router (HQ-R1)

| Interface | IPv4 Address | Purpose |
|---|---|---|
| Gi0/0 | No IP assigned | VLAN trunk |
| Gi0/0.10 | 192.168.10.1/24 | Administration gateway |
| Gi0/0.20 | 192.168.20.1/24 | Engineering gateway |
| Gi0/0.30 | 192.168.30.1/24 | Sales gateway |
| Gi0/1 | 10.0.0.1/30 | Branch 1 WAN |
| Gi0/2 | 10.0.0.5/30 | Branch 2 WAN |

### 6.2 Branch 1 Router (BR1-R1)

| Interface | IPv4 Address | Purpose |
|---|---|---|
| Gi0/0 | 192.168.40.1/24 | Branch 1 LAN gateway |
| Gi0/1 | 10.0.0.2/30 | HQ WAN connection |

### 6.3 Branch 2 Router (BR2-R1)

| Interface | IPv4 Address | Purpose |
|---|---|---|
| Gi0/0 | 192.168.50.1/24 | Branch 2 LAN gateway |
| Gi0/1 | 10.0.0.6/30 | HQ WAN connection |

## 7. End-User IPv4 Address Allocation

The initial implementation will use static IPv4 addressing.

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| HQ-ADMIN-PC1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| HQ-ADMIN-PC2 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| HQ-ENG-PC1 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| HQ-ENG-PC2 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| HQ-SALES-PC1 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| HQ-SALES-PC2 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| BR1-PC1 | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |
| BR1-PC2 | 192.168.40.11 | 255.255.255.0 | 192.168.40.1 |
| BR2-PC1 | 192.168.50.10 | 255.255.255.0 | 192.168.50.1 |
| BR2-PC2 | 192.168.50.11 | 255.255.255.0 | 192.168.50.1 |

## 8. Address Reservation Policy

The following address allocation convention will be maintained:

- `.1`: Default gateway.
- `.2` to `.9`: Reserved for infrastructure devices and servers.
- `.10` onward: End-user devices.
- Remaining usable addresses: Available for future expansion.

## 9. Routing Considerations

The IPv4 routing architecture will use OSPFv2.

The headquarters router will exchange IPv4 routing information with both branch routers.

The following networks must become reachable through dynamic routing:

- 192.168.10.0/24
- 192.168.20.0/24
- 192.168.30.0/24
- 192.168.40.0/24
- 192.168.50.0/24

The WAN networks will provide connectivity between the routing devices.

## 10. Addressing Validation Requirements

The IPv4 implementation will be validated through:

1. Verification of router interface addressing.
2. Verification of end-user IP configurations.
3. Local subnet connectivity tests.
4. Default gateway reachability tests.
5. Inter-VLAN connectivity tests.
6. Inter-branch connectivity tests.
7. OSPFv2 neighbor and routing table verification.

## 11. Project Status

**Addressing Design:** Completed.  
**Implementation Status:** Pending.  
**Next Milestone:** IPv6 Addressing and Subnet Allocation.

