# 05 – DHCP and NAT Configuration

## 1. Overview

This document explains the DHCP and Network Address Translation (NAT) configuration implemented in the Small Office Network Infrastructure project.

The Cisco 2911 router (R1-COMPANY) provides:

- Automatic IP address assignment using DHCP.
- Default gateway information for client devices.
- DNS server information for DHCP clients.
- NAT/PAT for communication with the simulated ISP network.
- Static IP addressing for infrastructure devices such as the printer and network management interface.

## 2. DHCP Configuration

DHCP (Dynamic Host Configuration Protocol) automatically assigns IP configuration to client devices.

In this project, R1-COMPANY acts as the DHCP server for six networks.

### DHCP Network Details

| Department / Network | VLAN | Network | Default Gateway |
|---|---:|---|---|
| Testing | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Development | 20 | 192.168.20.0/24 | 192.168.20.1 |
| HR | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Marketing | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Employee Wi-Fi | 60 | 192.168.60.0/24 | 192.168.60.1 |
| Guest Wi-Fi | 61 | 192.168.61.0/24 | 192.168.61.1 |

### DHCP Address Allocation

The router reserves the first 100 addresses in each DHCP-enabled subnet.

- Reserved range: 192.168.X.1 – 192.168.X.100
- DHCP client range: 192.168.X.101 – 192.168.X.254
- Subnet mask: 255.255.255.0
- DNS server: 8.8.8.8

The router gateway address is reserved and is not assigned to clients.

### DHCP Configuration Example

The following is an example of the DHCP configuration for the Testing department:

```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.100

ip dhcp pool TESTING
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

Equivalent DHCP pools are configured for Development, HR, Marketing, Employee Wi-Fi and Guest Wi-Fi using their respective network addresses and gateways.

### Static IP Address Devices

The following devices use static IP addresses instead of DHCP:

| Device | IP Address |
|---|---|
| Office Printer | 192.168.50.10 |
| Switch Management | 192.168.99.2 |
| IT Admin PC | 192.168.99.10 |
| Employee Access Point | 192.168.60.2 |
| Guest Access Point | 192.168.61.2 |

## 3. DHCP Verification

The following commands were used to verify DHCP operation on R1-COMPANY.

```cisco
show ip dhcp binding
show ip dhcp pool
```

On client PCs, the following command can be used:

```text
ipconfig
```

The client should receive:

- An IP address from its VLAN subnet.
- Subnet mask 255.255.255.0.
- The correct default gateway.
- DNS server information.

## 4. DHCP and ACL Compatibility

During testing, DHCP clients initially failed to obtain addresses because the department security ACLs blocked DHCP discovery traffic.

This was corrected by adding the following permit rule before the deny rules in the department and guest ACLs:

```cisco
5 permit udp any eq 68 any eq 67
```

This permits DHCP client requests to reach the router's DHCP service.

An additional guest-network rule allows the guest network to ping its own default gateway:

```cisco
6 permit icmp 192.168.61.0 0.0.0.255 host 192.168.61.1
```

After these corrections, DHCP operation was successfully tested.

## 5. WAN Configuration

The project includes a simulated ISP connection using a second Cisco 2911 router.

### WAN Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1-COMPANY | GigabitEthernet0/1 | 203.0.113.2/30 |
| R2-ISP | GigabitEthernet0/0 | 203.0.113.1/30 |
| R2-ISP | GigabitEthernet0/1 | 198.51.100.1/24 |
| ISP Test Server | Network Interface | 198.51.100.10/24 |

The ISP test server uses 198.51.100.1 as its default gateway.

These addresses are documentation ranges used for network simulation, not public Internet addresses.

## 6. Default Route Configuration

R1-COMPANY uses a default route to forward traffic destined for external networks to the ISP router.

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

This allows internal networks to reach the simulated external network through R2-ISP.

## 7. NAT/PAT Configuration

NAT (Network Address Translation) translates private internal IP addresses into an external address.

PAT (Port Address Translation) allows multiple internal devices to share the WAN interface IP address.

### NAT Configuration

The following configuration is used on R1-COMPANY:

```cisco
access-list 1 permit 192.168.0.0 0.0.255.255

ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

The internal router interfaces, including the VLAN subinterfaces, are configured with:

```cisco
ip nat inside
```

The WAN interface is configured with:

```cisco
interface GigabitEthernet0/1
 ip nat outside
```

The `overload` keyword enables PAT.

## 8. NAT Verification

The following commands are used to verify NAT operation:

```cisco
show ip nat translations
show ip nat statistics
show access-lists 1
```

When an internal device communicates with the ISP test server, NAT translations should appear on R1-COMPANY.

## 9. Connectivity Testing

The following tests were performed:

| Test | Expected Result |
|---|---|
| Testing PC receives DHCP address | Successful |
| Development PC receives DHCP address | Successful |
| HR PC receives DHCP address | Successful |
| Marketing PC receives DHCP address | Successful |
| Employee Wi-Fi client receives DHCP address | Successful |
| Guest Wi-Fi client receives DHCP address | Successful |
| Internal client reaches its gateway | Successful |
| Internal client reaches ISP test server | Successful |
| NAT translations appear on router | Successful |

### Client Connectivity Commands

On a client PC:

```text
ipconfig
ping 192.168.X.1
ping 198.51.100.10
```

Replace `X` with the client's VLAN number.

## 10. Conclusion

DHCP and NAT/PAT were successfully configured and tested in the Small Office Network Infrastructure project.

The router automatically assigns IP configuration to employee and guest clients. NAT/PAT allows internal devices to communicate with the simulated ISP network through the WAN interface.

The project demonstrates practical experience with DHCP pools, address exclusions, default routing, NAT overload, and network connectivity troubleshooting.