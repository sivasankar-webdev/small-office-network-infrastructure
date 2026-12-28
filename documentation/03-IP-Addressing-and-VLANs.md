# 03 – IP Addressing and VLAN Configuration

## 1. Overview

The office network uses VLAN segmentation to separate departments, wireless users, printer traffic and network management.

Each VLAN has its own /24 IPv4 subnet and default gateway configured on the R1-COMPANY router.

Subnet mask: 255.255.255.0

## 2. VLAN and IP Addressing Table

| VLAN ID | VLAN Name | Network | Default Gateway |
|---|---|---|---|
| 10 | TESTING | 192.168.10.0/24 | 192.168.10.1 |
| 20 | DEVELOPMENT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 |
| 40 | MARKETING | 192.168.40.0/24 | 192.168.40.1 |
| 50 | PRINTER | 192.168.50.0/24 | 192.168.50.1 |
| 60 | EMPLOYEE_WIFI | 192.168.60.0/24 | 192.168.60.1 |
| 61 | GUEST_WIFI | 192.168.61.0/24 | 192.168.61.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

## 3. Static IP Address Allocation

| Device | IP Address | VLAN |
|---|---|---|
| R1-COMPANY subinterface | 192.168.99.1 | 99 |
| SW1-OFFICE management | 192.168.99.2 | 99 |
| IT-ADMIN-PC | 192.168.99.10 | 99 |
| PRINTER-OFFICE | 192.168.50.10 | 50 |
| AP-EMPLOYEE | 192.168.60.2 | 60 |
| AP-GUEST | 192.168.61.2 | 61 |

## 4. DHCP Address Allocation

DHCP is configured on R1-COMPANY for the following networks:

| DHCP Pool | Network | Default Gateway |
|---|---|---|
| TESTING | 192.168.10.0/24 | 192.168.10.1 |
| DEVELOPMENT | 192.168.20.0/24 | 192.168.20.1 |
| HR | 192.168.30.0/24 | 192.168.30.1 |
| MARKETING | 192.168.40.0/24 | 192.168.40.1 |
| EMPLOYEE_WIFI | 192.168.60.0/24 | 192.168.60.1 |
| GUEST_WIFI | 192.168.61.0/24 | 192.168.61.1 |

The DHCP excluded range is 192.168.x.1–192.168.x.100 for each configured subnet.

Client addresses are dynamically assigned from the available DHCP range.

Printer and management devices use static IP addresses.

## 5. Switch Port Allocation

| Switch Port | Connected Device | VLAN |
|---|---|---|
| Fa0/1–Fa0/3 | Testing PCs | 10 |
| Fa0/4–Fa0/6 | Development PCs | 20 |
| Fa0/7–Fa0/9 | HR PCs | 30 |
| Fa0/10–Fa0/12 | Marketing PCs | 40 |
| Fa0/13 | Office Printer | 50 |
| Fa0/14 | Employee AP | 60 |
| Fa0/15 | Guest AP | 61 |
| Fa0/16 | IT Administrator PC | 99 |
| Gi0/1 | R1-COMPANY G0/0 | Trunk |
| Gi0/2 | Reserved | Unused |

Unused FastEthernet ports Fa0/17–Fa0/24 are disabled.

## 6. WAN and ISP Addressing

| Device Interface | IP Address | Subnet Mask |
|---|---|---|
| R1-COMPANY G0/1 | 203.0.113.2 | 255.255.255.252 |
| R2-ISP G0/0 | 203.0.113.1 | 255.255.255.252 |
| R2-ISP G0/1 | 198.51.100.1 | 255.255.255.0 |
| ISP-TEST-SERVER | 198.51.100.10 | 255.255.255.0 |

ISP test server default gateway: 198.51.100.1

These addresses use documentation-only IP ranges for lab simulations.

## 7. Routing

R1-COMPANY uses router-on-a-stick with 802.1Q subinterfaces to route between VLANs.

A default static route forwards external traffic to the ISP router:

203.0.113.1

## 8. Summary

The VLAN and IP addressing plan provides separate logical networks for departments, wireless clients, printer services and management. DHCP simplifies client configuration, while static addressing is used for infrastructure devices.