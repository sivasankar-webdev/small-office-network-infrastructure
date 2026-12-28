# 02 – Network Architecture

## 1. Overview

The small-office network uses a centralized router and switch architecture. The Cisco 2960 switch connects department computers, the printer, wireless access points and IT administrator workstation.

The Cisco 2911 company router provides inter-VLAN routing, DHCP services, ACL-based traffic filtering and NAT/PAT. A second Cisco 2911 router simulates the ISP connection.

## 2. Network Devices

| Device Name | Model | Purpose |
|---|---|---|
| R1-COMPANY | Cisco 2911 | Main office router |
| R2-ISP | Cisco 2911 | ISP simulation |
| SW1-OFFICE | Cisco 2960-24TT | Office access switch |
| PRINTER-OFFICE | Network Printer | Shared office printer |
| AP-EMPLOYEE | Access Point | Employee wireless |
| AP-GUEST | Access Point | Guest wireless |
| IT-ADMIN-PC | PC | Network administration |
| ISP-TEST-SERVER | Server | External connectivity testing |

## 3. Physical Connections

### Company Network

- R1-COMPANY GigabitEthernet0/0 connects to SW1-OFFICE GigabitEthernet0/1.
- The connection uses an IEEE 802.1Q trunk.
- Employee PCs connect to switch access ports according to department VLANs.
- The printer connects to Fa0/13.
- Employee access point connects to Fa0/14.
- Guest access point connects to Fa0/15.
- IT administrator PC connects to Fa0/16.

### ISP Network

- R1-COMPANY GigabitEthernet0/1 connects to R2-ISP GigabitEthernet0/0.
- R2-ISP GigabitEthernet0/1 connects to ISP-TEST-SERVER.

## 4. Department Segmentation

The office network contains four department VLANs:

- VLAN 10 – Testing
- VLAN 20 – Development
- VLAN 30 – HR
- VLAN 40 – Marketing

Additional VLANs:

- VLAN 50 – Printer
- VLAN 60 – Employee Wi-Fi
- VLAN 61 – Guest Wi-Fi
- VLAN 99 – Management

## 5. Routing Architecture

Router-on-a-stick is implemented on R1-COMPANY.

The physical GigabitEthernet0/0 interface connects to the switch trunk. Separate 802.1Q subinterfaces provide default gateways for the eight VLANs.

## 6. Network Security Design

- Department VLANs are isolated using extended ACLs.
- Authorized department users can access the shared printer.
- Guest wireless users are restricted from internal office networks.
- SSH access is restricted to the IT administrator workstation.
- Switch port security is enabled on employee access ports.
- Unused switch ports are disabled.

## 7. ISP Simulation

The ISP router and test server simulate an external network.

NAT/PAT is configured on R1-COMPANY to allow office clients to reach the simulated external server.

Note: This is a Packet Tracer simulation, not a real Internet connection.