# Network Implementation and Testing Report

## 1. Introduction

This document presents the implementation and testing results of the ABC Technologies Ltd. Enterprise IPv4-to-IPv6 Migration project.

The project demonstrates the implementation of a dual-stack enterprise network using Cisco Packet Tracer. The simulated infrastructure consists of one headquarters and two remote branches connected through a hub-and-spoke topology.

The testing process evaluates network connectivity, dynamic routing, VLAN segmentation, switch security, and secure remote device management.

Both IPv4 and IPv6 are tested independently to verify that the dual-stack architecture operates as expected.

## 2. Testing Environment

### 2.1 Network Infrastructure

| Component | Specification | Quantity |
|---|---|---:|
| Router | Cisco 2911 | 3 |
| Switch | Cisco 2960-24TT | 3 |
| End devices | PC | 10 |
| Simulation platform | Cisco Packet Tracer | 1 |

### 2.2 Network Architecture

The network consists of:

- Headquarters with Administration, Engineering, and Sales departments.
- Branch 1 with a dedicated LAN.
- Branch 2 with a dedicated LAN.
- Two point-to-point WAN connections.
- Five LAN network segments.
- Dual-stack IPv4 and IPv6 configuration.

### 2.3 Routing Protocols

| Protocol | Purpose | Process ID | Area |
|---|---|---:|---|
| OSPFv2 | IPv4 dynamic routing | 1 | 0 |
| OSPFv3 | IPv6 dynamic routing | 10 | 0 |

## 3. Test Objectives

The testing process aims to verify:

1. Correct IPv4 and IPv6 addressing.
2. Router interface availability.
3. VLAN segmentation and trunk configuration.
4. OSPFv2 neighbor formation and IPv4 route advertisement.
5. OSPFv3 neighbor formation and IPv6 route advertisement.
6. End-to-end IPv4 connectivity.
7. End-to-end IPv6 connectivity.
8. Switchport security configuration.
9. Unused-port isolation.
10. SSH-based secure device management.
11. Administrative access restrictions using ACLs.

## 4. Test Methodology

Testing was conducted through Cisco Packet Tracer using:

- Cisco IOS command-line verification.
- End-device IP configuration inspection.
- ICMP ping tests.
- Routing table inspection.
- OSPF neighbor verification.
- VLAN and switchport inspection.
- SSH connection tests.
- ACL configuration and access-control tests.

The results are categorized as:

| Status | Meaning |
|---|---|
| PASS | Test successfully completed and verified |
| PENDING | Additional verification or evidence required |
| NOT TESTED | Test has not yet been performed |

## 5. Network Interface and Addressing Tests

### 5.1 Router Interface Verification

**Objective:** Verify that all required router interfaces are configured and operational.

Commands:

```cisco
show ip interface brief
show ipv6 interface brief
```

Expected result:

- Required LAN interfaces are operational.
- Required WAN interfaces are operational.
- IPv4 and IPv6 addresses match the addressing plan.
- Unused interfaces remain administratively disabled where appropriate.

**Observed result:** Router interface configurations were verified on HQ-R1, BR1-R1, and BR2-R1. Required interfaces were reported as up/up.

**Status: PASS**

### 5.2 End-Device Address Verification

**Objective:** Confirm that end devices have correct IPv4 and IPv6 addresses and default gateways.

Example device: HQ-PC1.

IPv4 configuration:

- Address: `192.168.10.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.10.1`

IPv6 configuration:

- Address: `2001:db8:1200:10::10/64`
- Default gateway: `2001:db8:1200:10::1`

Verification:

```text
ipconfig /all
```

**Observed result:** HQ-PC1's IPv4 and IPv6 configurations were verified against the addressing plan.

**Status: PASS**

## 6. VLAN and Switching Tests

### 6.1 VLAN Assignment Verification

**Objective:** Verify departmental and branch network segmentation.

Expected VLAN assignments:

| VLAN ID | VLAN Name | Location |
|---:|---|---|
| 10 | ADMINISTRATION | Headquarters |
| 20 | ENGINEERING | Headquarters |
| 30 | SALES | Headquarters |
| 40 | BRANCH_1 | Branch 1 |
| 50 | BRANCH_2 | Branch 2 |
| 999 | UNUSED_PORTS | All switches |

Commands:

```cisco
show vlan brief
show interfaces status
```

**Observed result:**

- HQ-SW1 has VLANs 10, 20, and 30.
- BR1-SW1 has VLAN 40.
- BR2-SW1 has VLAN 50.
- VLAN 999 is configured for unused ports.
- User-facing ports and router connections retain their intended VLAN assignments.

**Status: PASS**

### 6.2 Trunk Configuration Verification

**Objective:** Verify the connection between HQ-R1 and HQ-SW1.

Command:

```cisco
show interfaces trunk
```

Expected result:

- HQ-SW1 Fa0/24 operates as a trunk.
- VLANs 10, 20, and 30 are allowed.
- IEEE 802.1Q encapsulation is used.

**Observed result:** The HQ-SW1 trunk configuration and VLAN assignments were verified.

**Status: PASS**

## 7. Dynamic Routing Tests

### 7.1 OSPFv2 Neighbor Verification

**Objective:** Verify IPv4 OSPF neighbor formation.

Command:

```cisco
show ip ospf neighbor
```

Expected neighbor relationships:

| Router | Neighbor | Expected State |
|---|---|---|
| HQ-R1 | BR1-R1 | FULL |
| HQ-R1 | BR2-R1 | FULL |
| BR1-R1 | HQ-R1 | FULL |
| BR2-R1 | HQ-R1 | FULL |

**Observed result:**

All expected OSPFv2 neighbor relationships were established and reached the FULL state.

**Status: PASS**

### 7.2 OSPFv2 Routing Table Verification

**Objective:** Confirm that routers learn remote IPv4 networks dynamically.

Command:

```cisco
show ip route ospf
```

Expected remote networks:

- HQ-R1 learns the Branch 1 and Branch 2 LANs.
- BR1-R1 learns the headquarters networks and Branch 2 LAN.
- BR2-R1 learns the headquarters networks and Branch 1 LAN.

**Observed result:** Expected remote IPv4 routes were present in the routing tables of all three routers.

**Status: PASS**

### 7.3 OSPFv3 Neighbor Verification

**Objective:** Verify IPv6 OSPFv3 neighbor formation.

Command:

```cisco
show ipv6 ospf neighbor
```

Expected neighbor relationships:

| Router | Neighbor | Expected State |
|---|---|---|
| HQ-R1 | BR1-R1 | FULL |
| HQ-R1 | BR2-R1 | FULL |
| BR1-R1 | HQ-R1 | FULL |
| BR2-R1 | HQ-R1 | FULL |

**Observed result:**

All expected OSPFv3 neighbor relationships were established and reached the FULL state.

**Status: PASS**

### 7.4 OSPFv3 Routing Table Verification

**Objective:** Confirm that IPv6 routes are exchanged dynamically.

Command:

```cisco
show ipv6 route ospf
```

Expected remote networks:

- HQ-R1 learns Branch 1 and Branch 2 IPv6 LAN prefixes.
- BR1-R1 learns headquarters and Branch 2 IPv6 LAN prefixes.
- BR2-R1 learns headquarters and Branch 1 IPv6 LAN prefixes.

**Observed result:** Expected remote IPv6 routes were present in the routing tables of all three routers.

**Status: PASS**

## 8. End-to-End Connectivity Tests

### 8.1 IPv4 Connectivity

**Objective:** Verify IPv4 communication across VLANs and remote branches.

Test source: HQ-PC1 (`192.168.10.10`).

| Source | Destination | Destination IP | Result |
|---|---|---|---|
| HQ-PC1 | HQ-PC2 | 192.168.10.11 | PASS |
| HQ-PC1 | Engineering PC1 | 192.168.20.10 | PASS |
| HQ-PC1 | BR1-PC1 | 192.168.40.10 | PASS |
| HQ-PC1 | BR2-PC1 | 192.168.50.10 | PASS |

Command example:

```text
ping 192.168.50.10
```

**Observed result:** All listed destinations were reachable. Some initial ping attempts experienced packet loss before subsequent successful replies, consistent with initial ARP resolution.

**Status: PASS**

### 8.2 IPv6 Connectivity

**Objective:** Verify IPv6 communication across VLANs and remote branches.

Test source: HQ-PC1 (`2001:db8:1200:10::10`).

| Source | Destination | Destination IPv6 | Result |
|---|---|---|---|
| HQ-PC1 | HQ-PC2 | 2001:db8:1200:10::11 | PASS |
| HQ-PC1 | Engineering PC1 | 2001:db8:1200:20::10 | PASS |
| HQ-PC1 | BR1-PC1 | 2001:db8:1200:40::10 | PASS |
| HQ-PC1 | BR2-PC1 | 2001:db8:1200:50::10 | PASS |

Command example:

```text
ping 2001:db8:1200:50::10
```

**Observed result:** All listed destinations were reachable through IPv6.

**Status: PASS**

## 9. Network Security Tests

### 9.1 Unused Switch Port Verification

**Objective:** Confirm that unused switch ports are isolated and administratively disabled.

Commands:

```cisco
show vlan brief
show interfaces status
```

Expected result:

- Unused ports belong to VLAN 999.
- Unused ports are administratively disabled.
- Active user-facing ports remain operational.
- Router connection ports remain operational.

**Observed result:** HQ-SW1, BR1-SW1, and BR2-SW1 were configured with VLAN 999 and unused-port shutdown.

**Status: PASS**

### 9.2 Port Security Verification

**Objective:** Verify port-security configuration on user-facing access ports.

Configuration parameters:

| Parameter | Configured Value |
|---|---|
| Maximum secure MAC addresses | 1 |
| MAC learning | Sticky |
| Violation action | Restrict |

Commands:

```cisco
show port-security
show port-security address
show port-security interface fastEthernet 0/1
```

**Observed result:** Port-security configuration was present on the user-facing ports of all three switches.

The initial verification showed zero learned secure MAC addresses on the reported ports. Therefore, the configuration was present, but successful sticky MAC learning still requires additional verification after generating traffic from each connected PC.

**Status: PENDING**

### 9.3 SSH Configuration Verification

**Objective:** Verify encrypted remote device management.

Commands:

```cisco
show ip ssh
show running-config
```

Expected result:

- SSH version 2 is enabled.
- Local administrative authentication is configured.
- VTY lines accept SSH only.
- Telnet access is disabled.

**Observed result:** SSH was configured on all three routers and all three switches. The user reported that SSH configuration and connection tests completed successfully.

**Status: PASS**

### 9.4 Administrative ACL Verification

**Objective:** Restrict remote administrative access to the authorized workstation.

Authorized workstation:

`192.168.10.10` (HQ-PC1)

ACL configuration:

```cisco
access-list 10 permit host 192.168.10.10
access-list 10 deny any
```

The ACL is applied to VTY lines using:

```cisco
access-class 10 in
```

Expected result:

- HQ-PC1 can establish SSH sessions to authorized network devices.
- Other IPv4 sources are denied VTY access.
- Ordinary routed network traffic remains unaffected.

**Observed result:** ACL configuration was applied across all six network devices. The user reported completion of this stage.

**Status: PASS**

Note: The IPv4 standard ACL does not provide equivalent IPv6 management restrictions. IPv6 management access requires separate IPv6-aware controls.

## 10. Consolidated Test Results

| Test ID | Test Description | Status |
|---|---|---|
| T01 | Router interface verification | PASS |
| T02 | End-device IP configuration | PASS |
| T03 | VLAN assignment verification | PASS |
| T04 | Trunk configuration verification | PASS |
| T05 | OSPFv2 neighbor verification | PASS |
| T06 | OSPFv2 route verification | PASS |
| T07 | OSPFv3 neighbor verification | PASS |
| T08 | OSPFv3 route verification | PASS |
| T09 | IPv4 end-to-end connectivity | PASS |
| T10 | IPv6 end-to-end connectivity | PASS |
| T11 | Unused-port isolation | PASS |
| T12 | Port-security MAC learning | PENDING |
| T13 | SSH configuration and access | PASS |
| T14 | Administrative ACL configuration | PASS |

## 11. Evidence Collection

The following screenshots and configuration outputs should be retained as project evidence.

| Evidence ID | Description | Suggested File Name |
|---|---|---|
| E01 | Complete network topology | `01-network-topology.png` |
| E02 | HQ-R1 OSPFv2 neighbor table | `02-ospfv2-neighbors.png` |
| E03 | HQ-R1 OSPFv3 neighbor table | `03-ospfv3-neighbors.png` |
| E04 | HQ-SW1 VLAN and trunk verification | `04-hq-vlan-trunk.png` |
| E05 | HQ-PC1 IPv4 and IPv6 configuration | `05-pc-ip-configuration.png` |
| E06 | Cross-VLAN and inter-branch connectivity | `06-dual-stack-connectivity.png` |
| E07 | IPv4 routing table | `07-ipv4-routing-table.png` |
| E08 | IPv6 routing table | `08-ipv6-routing-table.png` |
| E09 | Unused-port and VLAN 999 verification | `09-unused-port-security.png` |
| E10 | SSH successful login | `10-ssh-management.png` |
| E11 | ACL configuration and verification | `11-management-acl.png` |
| E12 | Port-security MAC learning | `12-port-security-learning.png` |

Only include screenshots after the corresponding test has actually been completed.

## 12. Outstanding Validation Activities

The following activities remain recommended before declaring the network security validation complete:

1. Generate traffic from all user PCs and verify sticky MAC learning on their switch ports.
2. Perform a controlled port-security violation test in the isolated simulation.
3. Configure and verify PortFast and BPDU Guard on user-facing access ports.
4. Verify unauthorized IPv6 management access is restricted using appropriate IPv6 controls.
5. Perform a controlled WAN link failure test and inspect OSPF route withdrawal.
6. Capture the final verification screenshots.

These activities will provide additional evidence of security enforcement and network resilience.

## 13. Conclusion

The ABC Technologies Ltd. Enterprise IPv4-to-IPv6 Migration project successfully demonstrates a dual-stack enterprise network implemented in Cisco Packet Tracer.

IPv4 and IPv6 connectivity have been verified across departmental VLANs and remote branches. OSPFv2 and OSPFv3 successfully established their expected neighbor relationships and exchanged remote network routes.

The implementation also includes VLAN segmentation, unused-port isolation, switchport port security, SSH-based remote management, and IPv4 ACL-based administrative access restrictions.

Additional validation activities remain to strengthen the security assessment, particularly sticky MAC learning, Layer 2 protection, and IPv6 management access control.

The project provides a practical demonstration of enterprise dual-stack networking, dynamic routing, network segmentation, and infrastructure security.
