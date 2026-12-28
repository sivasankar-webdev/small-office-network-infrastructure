# Small Office Network Infrastructure

## Project Overview

Designed and implemented a small-office network infrastructure using Cisco Packet Tracer.

The project simulates a company network with four departments: Testing, Development, HR and Marketing. Each department operates in a separate VLAN to provide network segmentation and controlled communication.

The network also includes employee Wi-Fi, guest Wi-Fi, a shared printer, a dedicated management VLAN and a simulated ISP connection.

## Project Objectives

- Design a structured small-office network.
- Configure VLANs for different departments.
- Implement inter-VLAN routing using Router-on-a-Stick.
- Configure DHCP services on the company router.
- Isolate departments using Access Control Lists (ACLs).
- Provide shared printer access.
- Configure employee and guest wireless networks.
- Implement SSH remote management.
- Configure NAT/PAT for simulated external connectivity.
- Apply switch port security.
- Perform network testing and troubleshooting.

## Network Topology

The network contains the following major components:

- R1-COMPANY – Main company router.
- R2-ISP – Simulated ISP router.
- SW1-OFFICE – Main access switch.
- 12 wired employee PCs.
- Office printer.
- Employee wireless access point.
- Guest wireless access point.
- IT administrator workstation.
- Wireless test clients.
- ISP test server.

### Network Architecture

![Network Topology](screenshots/01-Network-Topology.png)

## VLAN and IP Addressing Plan

| VLAN | Department / Network | Network Address | Gateway |
|---|---|---|---|
| 10 | Testing | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Development | 192.168.20.0/24 | 192.168.20.1 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Marketing | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Printer | 192.168.50.0/24 | 192.168.50.1 |
| 60 | Employee Wi-Fi | 192.168.60.0/24 | 192.168.60.1 |
| 61 | Guest Wi-Fi | 192.168.61.0/24 | 192.168.61.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

## Technologies and Concepts

- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN configuration
- 802.1Q trunking
- Router-on-a-Stick
- DHCP
- Extended and Standard ACLs
- NAT/PAT
- SSH
- Port Security
- IPv4 addressing and subnetting
- Network troubleshooting

## Security Implementation

The following security measures were implemented:

1. Departmental network isolation using VLANs and ACLs.
2. Shared printer access for authorized department networks.
3. Guest Wi-Fi restrictions to prevent access to internal company networks.
4. SSH management access restricted to the IT administrator workstation.
5. Port security with sticky MAC address learning and a maximum of one MAC address on employee access ports.
6. Unused switch ports administratively disabled.

## Testing and Results

The following functions were tested successfully:

| Test | Result |
|---|---|
| DHCP address assignment | Passed |
| Department VLAN connectivity | Passed |
| Department-to-department isolation | Passed |
| Shared printer connectivity | Passed |
| Guest Wi-Fi restrictions | Passed |
| Employee Wi-Fi connectivity | Passed |
| SSH router management | Passed |
| SSH switch management | Passed |
| NAT/PAT operation | Passed |
| Simulated ISP server connectivity | Passed |
| Switch port security verification | Passed |

## Troubleshooting Experience

During implementation, two important ACL-related problems were identified and resolved:

- DHCP requests were initially blocked by the security ACLs. DHCP permit rules were added before the deny rules.
- Guest clients could not ping their own default gateway. An explicit ICMP permit rule was added before the internal-network deny rule.

These corrections restored DHCP operation and guest gateway connectivity while preserving the intended network security policies.

## Project Documentation

Detailed project documentation is available in the `Documentation` folder:

1. `01-Project-Overview.md`
2. `02-Network-Architecture.md`
3. `03-IP-Addressing-and-VLANs.md`
4. `04-Router-and-Switch-Configuration.md`
5. `05-DHCP-and-NAT.md`
6. `06-ACL-and-Network-Security.md`
7. `07-Testing-and-Troubleshooting.md`

## Project Structure

```text
Small-Office-Network-Project/
│
├── Documentation/
│   ├── 01-Project-Overview.md
│   ├── 02-Network-Architecture.md
│   ├── 03-IP-Addressing-and-VLANs.md
│   ├── 04-Router-and-Switch-Configuration.md
│   ├── 05-DHCP-and-NAT.md
│   ├── 06-ACL-and-Network-Security.md
│   └── 07-Testing-and-Troubleshooting.md
│
├── Screenshots/
│   ├── 01-Network-Topology.png
│   └── Additional testing and configuration screenshots
│
├── Small-Office-Network.pkt
│
└── README.md
```

## How to Open the Project

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open `Small-Office-Network.pkt` in Cisco Packet Tracer.
4. Inspect the network topology and device configurations.
5. Review the Documentation and Screenshots folders.

## Conclusion

This project demonstrates practical knowledge of small-office network design, Cisco router and switch configuration, network segmentation, access control, wireless networking, remote administration and troubleshooting.

The network was implemented and functionally tested using Cisco Packet Tracer.
