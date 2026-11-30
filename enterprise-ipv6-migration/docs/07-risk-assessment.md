# Risk Assessment

## 1. Introduction

This document presents the risk assessment for the ABC Technologies Ltd. Enterprise IPv4-to-IPv6 Migration project.

The purpose of this assessment is to identify potential technical, operational, and security risks associated with introducing IPv6 into the existing enterprise network while maintaining IPv4 connectivity.

The project uses a dual-stack architecture implemented in Cisco Packet Tracer, consisting of one headquarters and two remote branches.

The assessment identifies potential vulnerabilities, evaluates their likelihood and impact, and proposes mitigation strategies to reduce the possibility of network disruption, unauthorized access, and configuration failures.

## 2. Network Environment

The risk assessment considers the following network components:

| Component | Implementation |
|---|---|
| Headquarters router | Cisco 2911 |
| Branch 1 router | Cisco 2911 |
| Branch 2 router | Cisco 2911 |
| Headquarters switch | Cisco 2960-24TT |
| Branch 1 switch | Cisco 2960-24TT |
| Branch 2 switch | Cisco 2960-24TT |
| Routing protocols | OSPFv2 and OSPFv3 |
| Network architecture | Dual-stack IPv4/IPv6 |
| Network segmentation | VLANs 10, 20, 30, 40, and 50 |
| WAN architecture | Two point-to-point connections |
| Device management | SSH version 2 |
| Access control | IPv4 standard ACLs |
| Layer 2 security | Port security and unused-port shutdown |

## 3. Risk Assessment Methodology

Risks are evaluated using two factors:

- **Likelihood:** The probability that a particular risk may occur.
- **Impact:** The potential effect of the risk on network availability, security, or functionality.

Both factors are rated on a scale of 1 to 5.

### 3.1 Likelihood Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to occur |
| 2 | Unlikely | Could occur under unusual circumstances |
| 3 | Possible | May occur during normal operations |
| 4 | Likely | Expected to occur under certain conditions |
| 5 | Almost Certain | Expected to occur frequently without mitigation |

### 3.2 Impact Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal operational effect |
| 2 | Minor | Limited disruption |
| 3 | Moderate | Noticeable service degradation |
| 4 | Major | Significant network disruption |
| 5 | Critical | Severe network outage or compromise |

### 3.3 Risk Score Calculation

Risk is calculated using:

**Risk Score = Likelihood × Impact**

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

The ratings represent qualitative assessments of the proposed network design, not measured incident probabilities.

## 4. Identified Network Risks

### R1. Incorrect IPv6 Address Configuration

**Description:**

Incorrect IPv6 addresses, prefix lengths, or default gateways may prevent devices from communicating across network segments.

**Potential Impact:**

- IPv6 connectivity failure.
- Inability to reach remote branches.
- Incorrect routing behavior.
- Increased troubleshooting complexity.

**Likelihood:** 3 – Possible  
**Impact:** 4 – Major  
**Risk Score:** 12 – High

**Mitigation:**

- Maintain a centralized IPv6 addressing plan.
- Use consistent /64 prefixes for LAN segments.
- Verify IPv6 interface addresses.
- Validate default gateway configurations.
- Perform end-to-end IPv6 connectivity testing.

**Verification Commands:**

```cisco
show ipv6 interface brief
show ipv6 route
```

### R2. OSPFv2 Routing Failure

**Description:**

Incorrect OSPFv2 configuration, interface activation, or network advertisement may prevent IPv4 routes from being exchanged between routers.

**Potential Impact:**

- Loss of IPv4 connectivity between branches.
- Missing remote network routes.
- Intermittent communication failures.

**Likelihood:** 3 – Possible  
**Impact:** 4 – Major  
**Risk Score:** 12 – High

**Mitigation:**

- Configure unique router IDs.
- Maintain consistent OSPF area assignments.
- Verify WAN interface configuration.
- Use passive interfaces on LAN segments.
- Monitor neighbor relationships and routing tables.

**Verification Commands:**

```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
```

### R3. OSPFv3 Routing Failure

**Description:**

Incorrect OSPFv3 configuration or failure to activate OSPFv3 on the relevant interfaces may prevent IPv6 route exchange.

**Potential Impact:**

- IPv6 networks become unreachable.
- Branch-to-branch IPv6 communication fails.
- Incomplete IPv6 routing tables.

**Likelihood:** 3 – Possible  
**Impact:** 4 – Major  
**Risk Score:** 12 – High

**Mitigation:**

- Enable IPv6 unicast routing.
- Configure unique router IDs.
- Activate OSPFv3 on the appropriate interfaces.
- Verify neighbor relationships.
- Confirm remote IPv6 prefixes are advertised.

**Verification Commands:**

```cisco
show ipv6 ospf neighbor
show ipv6 ospf interface
show ipv6 route ospf
```

### R4. VLAN Misconfiguration

**Description:**

Incorrect VLAN assignments, access-port configuration, or trunk configuration may cause departmental communication failures.

**Potential Impact:**

- Departmental isolation.
- Incorrect traffic forwarding.
- Loss of communication between end devices and gateways.

**Likelihood:** 3 – Possible  
**Impact:** 4 – Major  
**Risk Score:** 12 – High

**Mitigation:**

- Maintain documented VLAN assignments.
- Verify access-port membership.
- Verify trunk configuration and allowed VLANs.
- Use consistent VLAN IDs across the design.
- Test communication within and between VLANs.

**Verification Commands:**

```cisco
show vlan brief
show interfaces trunk
show interfaces status
```

### R5. Unauthorized Device Connection

**Description:**

An unauthorized device connected to an active switch access port may attempt to access the enterprise network.

**Potential Impact:**

- Unauthorized network access.
- Potential data exposure.
- Introduction of rogue devices.

**Likelihood:** 3 – Possible  
**Impact:** 4 – Major  
**Risk Score:** 12 – High

**Mitigation:**

- Enable switchport port security.
- Configure a maximum of one secure MAC address per user-facing port.
- Enable sticky MAC address learning.
- Configure the violation action as Restrict.
- Disable unused switch ports.
- Assign unused ports to VLAN 999.

**Verification Commands:**

```cisco
show port-security
show port-security address
show vlan brief
show interfaces status
```

### R6. Unauthorized Remote Management Access

**Description:**

An unauthorized user may attempt to access routers or switches through remote management services.

**Potential Impact:**

- Unauthorized configuration changes.
- Network disruption.
- Compromise of administrative access.

**Likelihood:** 3 – Possible  
**Impact:** 5 – Critical  
**Risk Score:** 15 – High

**Mitigation:**

- Enable SSH version 2.
- Disable Telnet access on VTY lines.
- Configure local administrative accounts.
- Apply VTY access-class restrictions.
- Permit SSH management only from the authorized workstation.
- Use strong administrative passwords.

**Verification Commands:**

```cisco
show ip ssh
show access-lists
show running-config
```

### R7. IPv4 and IPv6 Configuration Inconsistency

**Description:**

IPv4 and IPv6 may be configured inconsistently across interfaces, end devices, or routing protocols.

**Potential Impact:**

- IPv4 works while IPv6 fails, or vice versa.
- Partial application connectivity.
- Inconsistent network behavior.

**Likelihood:** 3 – Possible  
**Impact:** 4 – Major  
**Risk Score:** 12 – High

**Mitigation:**

- Maintain separate IPv4 and IPv6 addressing documentation.
- Configure both protocol stacks on the required devices.
- Verify OSPFv2 and OSPFv3 independently.
- Perform separate IPv4 and IPv6 connectivity tests.

**Verification Commands:**

```cisco
show ip interface brief
show ipv6 interface brief
show ip route
show ipv6 route
```

### R8. WAN Link Failure

**Description:**

A failure of either point-to-point WAN connection may isolate the corresponding branch from headquarters and the other branch.

**Potential Impact:**

- Loss of communication between the affected branch and HQ.
- Loss of branch-to-branch communication.
- Remote network routes become unavailable.

**Likelihood:** 2 – Unlikely  
**Impact:** 5 – Critical  
**Risk Score:** 10 – High

**Mitigation:**

- Monitor WAN interface status.
- Monitor OSPF neighbor relationships.
- Verify route withdrawal following a link failure.
- Consider redundant WAN connections in a future architecture.

**Verification Commands:**

```cisco
show ip interface brief
show ipv6 interface brief
show ip ospf neighbor
show ipv6 ospf neighbor
```

The current topology has no alternate WAN path. Therefore, OSPF alone cannot provide connectivity when a branch's only WAN link fails.

### R9. Management Plane Exposure

**Description:**

Network management services may be exposed to unauthorized network segments if access restrictions are incorrectly configured.

**Potential Impact:**

- Increased attack surface.
- Unauthorized administrative access attempts.
- Potential device compromise.

**Likelihood:** 3 – Possible  
**Impact:** 4 – Major  
**Risk Score:** 12 – High

**Mitigation:**

- Restrict VTY access using ACLs.
- Allow management access only from the authorized workstation.
- Disable unnecessary remote management protocols.
- Use SSH instead of Telnet.
- Review device management configurations regularly.

**Verification Commands:**

```cisco
show access-lists
show running-config
show ip ssh
```

### R10. Configuration Loss or Incorrect Changes

**Description:**

Unexpected device changes, configuration errors, or failure to save configurations may result in loss of network functionality.

**Potential Impact:**

- Network downtime.
- Loss of routing configuration.
- Additional troubleshooting and recovery time.

**Likelihood:** 3 – Possible  
**Impact:** 3 – Moderate  
**Risk Score:** 9 – Medium

**Mitigation:**

- Save configurations after successful implementation.
- Maintain configuration backups.
- Document configuration changes.
- Verify startup and running configurations.
- Preserve known-good Packet Tracer project files.

**Verification Commands:**

```cisco
show running-config
show startup-config
```

## 5. Risk Summary Matrix

| ID | Risk | Likelihood | Impact | Score | Level |
|---|---|---:|---:|---:|---|
| R1 | Incorrect IPv6 addressing | 3 | 4 | 12 | High |
| R2 | OSPFv2 routing failure | 3 | 4 | 12 | High |
| R3 | OSPFv3 routing failure | 3 | 4 | 12 | High |
| R4 | VLAN misconfiguration | 3 | 4 | 12 | High |
| R5 | Unauthorized device connection | 3 | 4 | 12 | High |
| R6 | Unauthorized remote management | 3 | 5 | 15 | High |
| R7 | IPv4/IPv6 inconsistency | 3 | 4 | 12 | High |
| R8 | WAN link failure | 2 | 5 | 10 | High |
| R9 | Management plane exposure | 3 | 4 | 12 | High |
| R10 | Configuration loss | 3 | 3 | 9 | Medium |

## 6. Implemented Security Controls

The following controls have been configured or implemented in the Packet Tracer environment.

| Security Control | Implementation | Status |
|---|---|---|
| Departmental segmentation | VLANs 10, 20, 30, 40, and 50 | Implemented |
| Unused-port isolation | VLAN 999 | Implemented |
| Unused-port shutdown | Administratively disabled | Implemented |
| Port security | Maximum one MAC address | Implemented |
| Sticky MAC learning | Enabled on user-facing ports | Configured |
| Port-security violation action | Restrict | Configured |
| Secure remote management | SSH version 2 | Implemented |
| Telnet restriction | SSH-only VTY access | Implemented |
| Administrative authentication | Local user accounts | Implemented |
| Management access restriction | IPv4 standard ACL 10 | Implemented |
| Dynamic IPv4 routing | OSPFv2 | Implemented |
| Dynamic IPv6 routing | OSPFv3 | Implemented |

Implementation status does not automatically mean every control has passed independent security testing. Verification evidence should be maintained for each control.

## 7. Residual Risks

Even after applying the proposed mitigation controls, certain risks remain.

| Residual Risk | Reason | Recommended Future Improvement |
|---|---|---|
| WAN single points of failure | Each branch has only one WAN link | Introduce redundant WAN paths |
| Limited management segmentation | Management currently uses existing LAN VLANs | Introduce a dedicated management VLAN |
| Local authentication dependency | Administrative accounts are configured locally | Consider centralized AAA |
| IPv6 management access | Current ACL configuration uses IPv4 | Implement IPv6-aware management restrictions |
| Physical access threats | Packet Tracer does not model physical security | Introduce physical access controls |
| Limited security monitoring | No centralized monitoring platform is configured | Deploy syslog, SNMPv3, and network monitoring |

## 8. Testing and Risk Validation

Risk mitigation should be validated through controlled testing.

The following validation activities are recommended:

1. Verify all IPv4 and IPv6 router interfaces.
2. Confirm OSPFv2 and OSPFv3 neighbor relationships.
3. Confirm expected remote routes are present.
4. Test inter-VLAN and inter-branch connectivity.
5. Verify unused ports are disabled.
6. Verify port-security MAC learning.
7. Verify SSH access from the authorized workstation.
8. Verify SSH attempts from unauthorized workstations are rejected.
9. Confirm ordinary network connectivity remains operational after management ACL application.
10. Simulate WAN link failure and observe routing behavior.

Testing should be performed in the isolated Packet Tracer environment.

## 9. Risk Management Recommendations

For a future production deployment, the following improvements are recommended:

- Implement a dedicated management network.
- Introduce redundant WAN connectivity.
- Deploy centralized authentication and authorization.
- Apply IPv6 ACLs to protect IPv6 management access.
- Enable centralized logging and monitoring.
- Implement regular configuration backups.
- Establish formal change-management procedures.
- Conduct periodic vulnerability assessments.
- Review network access policies regularly.
- Develop an incident response and recovery procedure.

## 10. Conclusion

The risk assessment identifies the primary technical and security risks associated with the ABC Technologies Ltd. dual-stack IPv4-to-IPv6 migration.

The identified risks include addressing errors, routing failures, VLAN misconfiguration, unauthorized device connections, management-plane exposure, and WAN link failures.

The implemented controls, including VLAN segmentation, port security, unused-port isolation, SSH-based management, and VTY access restrictions, reduce several of these risks.

However, additional improvements such as redundant WAN connections, dedicated management segmentation, IPv6-aware access controls, and centralized monitoring remain recommended for a production-grade enterprise environment.

This assessment provides a structured basis for evaluating network security, validating migration controls, and identifying future infrastructure improvements.
