# 06 – ACL and Network Security Configuration

## 1. Overview

This document explains the Access Control List (ACL) and network security configuration implemented in the Small Office Network Infrastructure project.

The main security objectives are:

- Separate the four company departments using VLANs.
- Prevent communication between different departments.
- Allow all departments to access the shared office printer.
- Restrict guest Wi-Fi access to internal company networks.
- Allow guest users to access external networks.
- Restrict switch management access to the authorized IT administrator.
- Protect switch access ports using port security.

## 2. VLAN-Based Network Segmentation

The office network is divided into separate VLANs.

| VLAN | Name | Network |
|---|---|---|
| 10 | TESTING | 192.168.10.0/24 |
| 20 | DEVELOPMENT | 192.168.20.0/24 |
| 30 | HR | 192.168.30.0/24 |
| 40 | MARKETING | 192.168.40.0/24 |
| 50 | PRINTER | 192.168.50.0/24 |
| 60 | EMPLOYEE_WIFI | 192.168.60.0/24 |
| 61 | GUEST_WIFI | 192.168.61.0/24 |
| 99 | MANAGEMENT | 192.168.99.0/24 |

VLAN segmentation separates devices into logical networks. Router ACLs control communication between these networks.

## 3. Department Isolation

Separate extended ACLs are configured for the Testing, Development, HR and Marketing networks.

The security policy allows:

- Communication within the same department subnet.
- ICMP connectivity to the shared printer.
- Printing traffic using TCP ports 9100, 631 and 515.
- DHCP client requests.

The policy blocks communication with other internal networks.

### Department ACL Policy

| Traffic | Action |
|---|---|
| Same department subnet | Permit |
| DHCP requests | Permit |
| Access to printer | Permit |
| Access to other department networks | Deny |
| Access to management network | Deny |
| Other permitted external traffic | Permit |

The ACLs are applied inbound to their respective router VLAN subinterfaces.

For example, the Testing ACL is applied to:

```cisco
interface GigabitEthernet0/0.10
 ip access-group TESTING_ACL in
```

Equivalent ACLs are used for Development, HR and Marketing.

## 4. Shared Printer Access

The office printer is connected to VLAN 50.

### Printer Network Details

| Setting | Value |
|---|---|
| Device | PRINTER-OFFICE |
| VLAN | 50 |
| IP Address | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.50.1 |

All four departments are permitted to communicate with the printer.

The ACL policy allows:

- ICMP traffic to the printer for connectivity testing.
- TCP port 9100 for raw printing.
- TCP port 631 for IPP printing.
- TCP port 515 for LPD printing.

Other internal network communication remains restricted.

## 5. Guest Wi-Fi Security

Guest wireless devices are placed in VLAN 61.

### Guest Network Details

| Setting | Value |
|---|---|
| VLAN | 61 |
| Network | 192.168.61.0/24 |
| Default Gateway | 192.168.61.1 |
| Access Point | AP-GUEST |

The GUEST_WIFI_ACL provides the following security policy:

| Traffic | Action |
|---|---|
| DHCP requests | Permit |
| Ping to guest gateway | Permit |
| Access to internal company networks | Deny |
| Access to simulated external network | Permit |

The guest ACL includes these important rules before the internal-network deny rule:

```cisco
5 permit udp any eq 68 any eq 67
6 permit icmp 192.168.61.0 0.0.0.255 host 192.168.61.1
```

The guest ACL is applied inbound to the guest VLAN subinterface:

```cisco
interface GigabitEthernet0/0.61
 ip access-group GUEST_WIFI_ACL in
```

This allows guest devices to obtain IP addresses, reach their own gateway and access the simulated external network without accessing internal company resources.

## 6. Management Network Security

The management network uses VLAN 99.

### Management Network Details

| Device | IP Address |
|---|---|
| Router Management Gateway | 192.168.99.1 |
| Switch Management SVI | 192.168.99.2 |
| IT Administrator PC | 192.168.99.10 |

SSH access to the switch is restricted to the authorized IT administrator workstation.

The standard access list is:

```cisco
ip access-list standard SSH-MANAGEMENT
 permit host 192.168.99.10
 deny any
```

The ACL is applied to the VTY lines:

```cisco
line vty 0 15
 access-class SSH-MANAGEMENT in
 transport input ssh
```

This prevents unauthorized IP addresses from accessing the switch through remote terminal connections.

## 7. Switch Port Security

Port security is configured on employee access ports Fa0/1 through Fa0/12.

### Port Security Policy

| Setting | Configuration |
|---|---|
| Maximum MAC addresses | 1 |
| MAC learning | Sticky |
| Violation mode | Restrict |
| Protected ports | Fa0/1–Fa0/12 |

The configuration prevents an access port from accepting more than one learned MAC address under the configured policy.

The `restrict` violation mode drops traffic from unauthorized MAC addresses and records the violation.

Unused switch ports are administratively disabled.

## 8. Network Security Verification

The following router commands are used to verify ACL configuration:

```cisco
show access-lists
show ip interface
show running-config
```

To verify switch port security:

```cisco
show port-security
show port-security interface fa0/1
show port-security address
```

To verify SSH configuration:

```cisco
show ip ssh
show running-config
```

## 9. Security Testing Results

The following security tests were performed:

| Test | Expected Result |
|---|---|
| Testing PC accesses Development PC | Blocked |
| Testing PC accesses HR PC | Blocked |
| Development PC accesses Marketing PC | Blocked |
| HR PC accesses Testing PC | Blocked |
| Marketing PC accesses Development PC | Blocked |
| Department PC accesses shared printer | Allowed |
| Guest client accesses printer | Blocked |
| Guest client accesses management IP | Blocked |
| Guest client accesses ISP test server | Allowed |
| IT administrator accesses switch using SSH | Allowed |
| Unauthorized IP accesses switch using SSH | Blocked |

The results confirmed that the configured access policies were working as intended.

## 10. Conclusion

ACLs, VLAN segmentation, SSH restrictions and switch port security were implemented to improve the security of the small-office network.

The four departments are isolated from each other while retaining access to the shared printer. Guest wireless devices are restricted from internal company networks, and switch management access is limited to the authorized IT administrator.

These configurations demonstrate practical knowledge of network segmentation, access control, SSH management and Layer 2 switch security.