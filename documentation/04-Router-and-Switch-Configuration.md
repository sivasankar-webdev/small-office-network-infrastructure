# 04 – Router and Switch Configuration

## 1. Overview

The network uses a Cisco 2911 router and Cisco 2960-24TT switch to provide routing, VLAN segmentation and network connectivity.

The router handles inter-VLAN routing using router-on-a-stick, while the switch connects all office devices through VLAN-based access ports.

## 2. Router Configuration – R1-COMPANY

### Device Information

- Device: Cisco 2911
- Hostname: R1-COMPANY
- Main LAN interface: GigabitEthernet0/0
- WAN interface: GigabitEthernet0/1

### Router-on-a-Stick

The physical GigabitEthernet0/0 interface connects to the switch trunk.

The following subinterfaces provide VLAN gateways:

| Subinterface | VLAN | IP Address |
|---|---:|---|
| G0/0.10 | 10 | 192.168.10.1 |
| G0/0.20 | 20 | 192.168.20.1 |
| G0/0.30 | 30 | 192.168.30.1 |
| G0/0.40 | 40 | 192.168.40.1 |
| G0/0.50 | 50 | 192.168.50.1 |
| G0/0.60 | 60 | 192.168.60.1 |
| G0/0.61 | 61 | 192.168.61.1 |
| G0/0.99 | 99 | 192.168.99.1 |

Each subinterface uses 802.1Q encapsulation with its corresponding VLAN ID.

### WAN Configuration

- Interface: GigabitEthernet0/1
- IP address: 203.0.113.2
- Subnet mask: 255.255.255.252
- Connected device: R2-ISP

A default static route forwards external traffic to 203.0.113.1.

## 3. Switch Configuration – SW1-OFFICE

### Device Information

- Device: Cisco 2960-24TT
- Hostname: SW1-OFFICE
- Management VLAN: 99
- Management IP: 192.168.99.2
- Default gateway: 192.168.99.1

### VLAN Configuration

Eight VLANs were created:

- VLAN 10 – TESTING
- VLAN 20 – DEVELOPMENT
- VLAN 30 – HR
- VLAN 40 – MARKETING
- VLAN 50 – PRINTER
- VLAN 60 – EMPLOYEE_WIFI
- VLAN 61 – GUEST_WIFI
- VLAN 99 – MANAGEMENT

### Trunk Configuration

Switch interface GigabitEthernet0/1 connects to R1-COMPANY GigabitEthernet0/0.

The link uses 802.1Q trunking and carries VLANs:

10, 20, 30, 40, 50, 60, 61 and 99.

### Access Port Configuration

Each department and infrastructure device is connected to an access port assigned to its respective VLAN.

## 4. Secure Remote Administration

SSH version 2 was configured on R1-COMPANY and SW1-OFFICE.

A local administrative user account was created for remote management.

SSH access is restricted using a standard access list that permits the IT administrator workstation at 192.168.99.10.

## 5. Switch Port Security

Port security was configured on employee access ports Fa0/1–Fa0/12.

Configuration features:

- Maximum one learned MAC address per port.
- Sticky MAC address learning.
- Restrict violation mode.

Unused switch ports Fa0/17–Fa0/24 and Gi0/2 were administratively disabled.

## 6. Configuration Verification

The following commands were used during verification.

### Router

```cisco
show ip interface brief
show ip route
show ip ssh
show running-config
```

### Switch

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show port-security
show ip ssh
show interfaces status
```

## 7. Result

The router and switch provide the core network connectivity, routing, VLAN segmentation and administrative access required for the small-office infrastructure.