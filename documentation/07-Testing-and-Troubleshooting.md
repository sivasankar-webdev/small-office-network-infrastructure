# 07 – Network Testing and Troubleshooting

## 1. Overview

This document describes the testing and troubleshooting performed during the implementation of the Small Office Network Infrastructure project.

The purpose of testing was to verify:

- VLAN connectivity and network segmentation.
- DHCP address assignment.
- Inter-VLAN communication restrictions.
- Shared printer connectivity.
- Guest Wi-Fi security.
- SSH remote management.
- NAT/PAT and simulated ISP connectivity.
- Switch port security.

## 2. Testing Environment

| Component | Configuration |
|---|---|
| Network Simulator | Cisco Packet Tracer |
| Main Router | Cisco 2911 – R1-COMPANY |
| ISP Router | Cisco 2911 – R2-ISP |
| Main Switch | Cisco 2960-24TT – SW1-OFFICE |
| Network Design | VLANs and Router-on-a-Stick |
| DHCP Server | R1-COMPANY |
| NAT/PAT Device | R1-COMPANY |

## 3. Connectivity Testing

The following tests were performed to verify connectivity.

| Test | Expected Result | Status |
|---|---|---|
| Testing PC to Testing gateway | Successful | Passed |
| Development PC to Development gateway | Successful | Passed |
| HR PC to HR gateway | Successful | Passed |
| Marketing PC to Marketing gateway | Successful | Passed |
| Employee Wi-Fi to gateway | Successful | Passed |
| Guest Wi-Fi to gateway | Successful | Passed |
| Department PC to shared printer | Successful | Passed |
| Internal PC to ISP test server | Successful | Passed |

## 4. VLAN Isolation Testing

The four departments were tested to verify that unauthorized communication between departments was blocked.

| Source | Destination | Expected Result |
|---|---|---|
| Testing | Development | Blocked |
| Testing | HR | Blocked |
| Development | Marketing | Blocked |
| HR | Testing | Blocked |
| Marketing | Development | Blocked |

The tests confirmed that department isolation was working as intended.

## 5. DHCP Testing

DHCP was tested on wired and wireless client devices.

Verification commands on client PCs:

```text
ipconfig
```

Verification commands on R1-COMPANY:

```cisco
show ip dhcp binding
show ip dhcp pool
```

The clients successfully received IP addresses, subnet masks, default gateways and DNS information from the router.

## 6. Printer Connectivity Testing

The office printer was configured with a static IP address.

| Setting | Value |
|---|---|
| Printer IP | 192.168.50.10 |
| VLAN | 50 |
| Gateway | 192.168.50.1 |

Testing command:

```text
ping 192.168.50.10
```

The four departments were able to reach the shared printer, while guest Wi-Fi clients were blocked.

## 7. Guest Wi-Fi Security Testing

Guest Wi-Fi clients were tested to verify that they could access the simulated external network but could not access internal company resources.

| Test | Expected Result |
|---|---|
| Guest client to guest gateway | Allowed |
| Guest client to office printer | Blocked |
| Guest client to management IP | Blocked |
| Guest client to ISP test server | Allowed |

These tests confirmed the guest network security policy.

## 8. SSH Remote Management Testing

SSH access was tested from the authorized IT administrator workstation.

| Device | Management IP | Expected Result |
|---|---|---|
| R1-COMPANY | 192.168.99.1 | SSH allowed |
| SW1-OFFICE | 192.168.99.2 | SSH allowed |

The IT administrator PC uses:

```text
192.168.99.10
```

SSH connection commands:

```text
ssh -l admin 192.168.99.1
ssh -l admin 192.168.99.2
```

An unauthorized workstation was also tested and denied access by the SSH management ACL.

## 9. NAT/PAT Testing

NAT/PAT was tested by generating traffic from internal PCs to the simulated ISP test server.

ISP test server:

```text
198.51.100.10
```

Client testing command:

```text
ping 198.51.100.10
```

Router verification commands:

```cisco
show ip nat translations
show ip nat statistics
```

The internal clients successfully reached the simulated external server through the router's WAN interface.

## 10. Troubleshooting Activities

### Issue 1: DHCP Clients Could Not Obtain IP Addresses

**Problem:**

Client PCs initially failed to receive DHCP addresses.

**Cause:**

The department and guest ACLs blocked DHCP discovery traffic.

**Solution:**

Added the following rule before the deny rules in the relevant ACLs:

```cisco
5 permit udp any eq 68 any eq 67
```

**Result:**

DHCP clients successfully received IP configuration from the router.

### Issue 2: Guest Client Could Not Ping Its Default Gateway

**Problem:**

The guest wireless client could not ping its own gateway.

**Cause:**

The guest ACL blocked traffic to internal IP addresses, including the guest gateway.

**Solution:**

Added an ICMP permit rule before the internal-network deny rule:

```cisco
6 permit icmp 192.168.61.0 0.0.0.255 host 192.168.61.1
```

**Result:**

Guest clients could successfully reach their own gateway while remaining blocked from internal company resources.

## 11. Verification Commands Reference

### Router Commands

```cisco
show ip interface brief
show ip route
show ip dhcp binding
show ip dhcp pool
show access-lists
show ip nat translations
show ip nat statistics
show ip ssh
```

### Switch Commands

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show port-security
show mac address-table
show ip ssh
```

### Client Commands

```text
ipconfig
ping 192.168.X.1
ping 192.168.50.10
ping 198.51.100.10
```

## 12. Final Testing Summary

The Small Office Network Infrastructure project was fully tested in Cisco Packet Tracer.

The following features were verified:

- VLAN-based network segmentation.
- Router-on-a-Stick inter-VLAN routing.
- DHCP configuration for wired and wireless clients.
- Department isolation using extended ACLs.
- Shared printer access.
- Guest Wi-Fi restrictions.
- SSH-based router and switch management.
- NAT/PAT and simulated ISP connectivity.
- Switch port security.

All planned network functions were successfully tested after resolving the DHCP and guest gateway ACL issues.

## 13. Conclusion

The project demonstrates practical networking knowledge through the design, configuration, testing and troubleshooting of a small-office network.

The implementation provides separate departmental networks, controlled access to shared resources, secure management access and simulated external connectivity.