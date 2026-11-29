# Enterprise IPv4-to-IPv6 Migration
## 04. IPv6 Addressing and Subnet Allocation Plan

**Organization:** ABC Technologies Ltd.  
**IPv6 Address Space:** 2001:db8:1200::/48  
**LAN Prefix Length:** /64  
**WAN Prefix Length:** /127  
**Addressing Model:** Global Unicast IPv6 (documentation prefix)

---

## 1. Addressing Strategy

The enterprise network will introduce IPv6 using the address prefix assigned in the project scenario:

`2001:db8:1200::/48`

The allocated prefix will be divided into individual `/64` subnets for LAN segments and `/127` subnets for point-to-point WAN connections.

The addressing architecture will provide:

- Separate IPv6 subnets for all organizational departments.
- Dedicated IPv6 subnets for both remote branches.
- Independent IPv6 addressing for WAN connections.
- Consistent gateway addressing.
- Support for SLAAC and DHCPv6.
- Sufficient address space for future network expansion.

## 2. IPv6 Prefix Structure

An IPv6 address contains 128 bits.

The assigned `/48` prefix provides:

- 48 bits for the organization prefix.
- 16 bits for subnet identification.
- 64 bits for the interface identifier.

The organization can allocate up to 65,536 individual `/64` subnets from its `/48` allocation.

## 3. LAN IPv6 Subnet Allocation

| Location | Network Segment | VLAN ID | IPv6 Prefix |
|---|---|---|---|
| Headquarters | Administration | 10 | 2001:db8:1200:10::/64 |
| Headquarters | Engineering | 20 | 2001:db8:1200:20::/64 |
| Headquarters | Sales | 30 | 2001:db8:1200:30::/64 |
| Branch 1 | General Office | 40 | 2001:db8:1200:40::/64 |
| Branch 2 | General Office | 50 | 2001:db8:1200:50::/64 |

## 4. IPv6 Default Gateway Allocation

The first interface address in each LAN subnet will be reserved for its router gateway.

| Network Segment | Router | IPv6 Gateway |
|---|---|---|
| Administration | HQ-R1 | 2001:db8:1200:10::1 |
| Engineering | HQ-R1 | 2001:db8:1200:20::1 |
| Sales | HQ-R1 | 2001:db8:1200:30::1 |
| Branch 1 | BR1-R1 | 2001:db8:1200:40::1 |
| Branch 2 | BR2-R1 | 2001:db8:1200:50::1 |

## 5. WAN IPv6 Address Allocation

Separate `/127` prefixes will be allocated for the two point-to-point WAN connections.

### 5.1 Headquarters to Branch 1

**IPv6 Prefix:** 2001:db8:1200:ff01::/127

| Device | Interface | IPv6 Address |
|---|---|---|
| HQ-R1 | GigabitEthernet0/1 | 2001:db8:1200:ff01::0/127 |
| BR1-R1 | GigabitEthernet0/1 | 2001:db8:1200:ff01::1/127 |

### 5.2 Headquarters to Branch 2

**IPv6 Prefix:** 2001:db8:1200:ff02::/127

| Device | Interface | IPv6 Address |
|---|---|---|
| HQ-R1 | GigabitEthernet0/2 | 2001:db8:1200:ff02::0/127 |
| BR2-R1 | GigabitEthernet0/1 | 2001:db8:1200:ff02::1/127 |

IPv6 does not use broadcast addresses. Both addresses in each `/127` subnet are usable endpoint addresses.

## 6. Router IPv6 Interface Allocation

### 6.1 Headquarters Router (HQ-R1)

| Interface | IPv6 Address | Purpose |
|---|---|---|
| Gi0/0 | No global address | VLAN trunk |
| Gi0/0.10 | 2001:db8:1200:10::1/64 | Administration gateway |
| Gi0/0.20 | 2001:db8:1200:20::1/64 | Engineering gateway |
| Gi0/0.30 | 2001:db8:1200:30::1/64 | Sales gateway |
| Gi0/1 | 2001:db8:1200:ff01::0/127 | Branch 1 WAN |
| Gi0/2 | 2001:db8:1200:ff02::0/127 | Branch 2 WAN |

### 6.2 Branch 1 Router (BR1-R1)

| Interface | IPv6 Address | Purpose |
|---|---|---|
| Gi0/0 | 2001:db8:1200:40::1/64 | Branch 1 LAN gateway |
| Gi0/1 | 2001:db8:1200:ff01::1/127 | Headquarters WAN |

### 6.3 Branch 2 Router (BR2-R1)

| Interface | IPv6 Address | Purpose |
|---|---|---|
| Gi0/0 | 2001:db8:1200:50::1/64 | Branch 2 LAN gateway |
| Gi0/1 | 2001:db8:1200:ff02::1/127 | Headquarters WAN |

## 7. End-User IPv6 Address Allocation

Static IPv6 addressing will initially be used for predictable testing.

| Device | IPv6 Address | Prefix Length | Default Gateway |
|---|---|---|---|
| HQ-ADMIN-PC1 | 2001:db8:1200:10::10 | /64 | 2001:db8:1200:10::1 |
| HQ-ADMIN-PC2 | 2001:db8:1200:10::11 | /64 | 2001:db8:1200:10::1 |
| HQ-ENG-PC1 | 2001:db8:1200:20::10 | /64 | 2001:db8:1200:20::1 |
| HQ-ENG-PC2 | 2001:db8:1200:20::11 | /64 | 2001:db8:1200:20::1 |
| HQ-SALES-PC1 | 2001:db8:1200:30::10 | /64 | 2001:db8:1200:30::1 |
| HQ-SALES-PC2 | 2001:db8:1200:30::11 | /64 | 2001:db8:1200:30::1 |
| BR1-PC1 | 2001:db8:1200:40::10 | /64 | 2001:db8:1200:40::1 |
| BR1-PC2 | 2001:db8:1200:40::11 | /64 | 2001:db8:1200:40::1 |
| BR2-PC1 | 2001:db8:1200:50::10 | /64 | 2001:db8:1200:50::1 |
| BR2-PC2 | 2001:db8:1200:50::11 | /64 | 2001:db8:1200:50::1 |

## 8. Link-Local Addressing

IPv6 link-local addresses use the prefix:

`FE80::/10`

These addresses are automatically generated on IPv6-enabled interfaces and are used for communication within the local network segment.

Link-local addresses support:

- Neighbor Discovery Protocol (NDP).
- Router Advertisements (RA).
- Router Solicitation (RS).
- Local IPv6 communication.

Automatic link-local address generation will be used during the initial implementation.

## 9. IPv6 Host Configuration Strategy

The project will demonstrate two IPv6 host configuration mechanisms.

### 9.1 Stateless Address Autoconfiguration (SLAAC)

SLAAC will allow hosts to configure their own IPv6 addresses using network prefix information advertised by routers.

The process includes:

1. Router Advertisement transmission.
2. Prefix information delivery.
3. IPv6 address generation by the host.
4. Duplicate Address Detection.
5. Default router discovery.

### 9.2 DHCPv6

DHCPv6 will be used to demonstrate centralized distribution of additional IPv6 configuration information.

The initial design will use SLAAC for host addressing and stateless DHCPv6 for DNS information.

Router Advertisements will provide default-router information because DHCPv6 does not normally provide the IPv6 default gateway.

## 10. IPv6 Routing Considerations

OSPFv3 will be used for dynamic IPv6 route exchange between headquarters and both remote branches.

The routing implementation must advertise the five LAN prefixes and maintain reachability across both WAN connections.

Routing validation will include:

- OSPFv3 neighbor establishment.
- IPv6 routing table inspection.
- Inter-site IPv6 connectivity.
- WAN link failure testing.

## 11. IPv6 Addressing Validation

The following tests will be conducted:

1. Verify IPv6 interface configuration.
2. Verify link-local address generation.
3. Verify LAN IPv6 connectivity.
4. Verify IPv6 default gateway reachability.
5. Verify WAN IPv6 connectivity.
6. Verify OSPFv3 route exchange.
7. Verify end-to-end communication between headquarters and branches.
8. Verify SLAAC and DHCPv6 functionality.

## 12. Documentation and Production Considerations

The prefix `2001:db8::/32` is reserved for documentation and examples.

The supplied prefix `2001:db8:1200::/48` will therefore be used only within the isolated simulation environment.

A real production deployment would require the organization's actual ISP-assigned IPv6 prefix.

## 13. Project Status

**IPv6 Addressing Design:** Completed.  
**IPv6 Implementation:** Pending.  
**Next Milestone:** Routing Architecture and Route Exchange Design.

