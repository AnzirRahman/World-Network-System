# WorldLink Network Design (Continental Network System)

A global computer network simulation that connects **six continents** (Asia, Europe, Africa, Australia, North America, and South America) using a structured, hierarchical design. The project demonstrates how large-scale networks can be planned with proper **routing, IP addressing, NAT, DHCP, and DNS** to ensure smooth intercontinental communication.

## Project Highlights
- 🌍 **6 Continents Connected**: Asia, Europe, Africa, Australia, North America, South America  
- 🧠 **Hierarchical + Hybrid Topology**: LAN + WAN + interconnection backbone  
- 🔁 **Dynamic Routing**: RIP used (report also discusses upgrading to RIP v2 / OSPF for better scalability)  
- 🌐 **NAT Support**: Private networks communicate across the global network  
- 🧩 **Central Services**: DHCP + DNS for automated IP allocation and domain resolution  
- 🔐 **Security Focus (Recommended/Planned)**: ACL, VPN, monitoring, and firewall concepts discussed  

## Network Overview
This project simulates a real-world style global network:
- Each continent contains multiple country sub-networks.
- Continents connect through an interconnection layer.
- A central server network provides shared services for the full system.

## Components Used
| Component | Quantity |
|----------|----------|
| Routers (Cisco 2620XM) | 45 |
| Routers used for NAT | 6 |
| Switches (2950-24) | 126 |
| DNS Server | 1 |
| HTTP Server | 1 |
| End Devices (PC/Laptop/Printer) | Many |

### Continent-wise Router & Switch Count
| Continent | Routers | Switches |
|----------|---------|----------|
| Asia | 12 | 29 |
| Europe | 3 | 9 |
| Africa | 9 | 26 |
| North America | 9 | 27 |
| South America | 9 | 26 |
| Australia | 9 | 9 |

## IP Addressing Plan (Summary)
- **Server Network**: `192.168.100.0/24`
- **Main LAN Networks**: `192.168.1.0` to `192.168.45.0` (per network)
- **Sub-network port IPs**: `1.0.0.0` to `45.0.0.0`
- **Sub-network interconnection ports**: `50.0.0.0` to `62.0.0.0`
- **Main intercontinental backbone ports**: `63.0.0.0` to `68.0.0.0`

## Services Implemented
### DHCP
- Dynamic IP assignment for devices
- Uses DNS server address from server network (example: `192.168.100.2`)

### DNS
- Central name resolution for the full network

### NAT
- Enables private IP networks to communicate beyond internal segments
- Implemented using access-lists + NAT overload on selected routers

## Implementation Notes
The report includes sample Cisco router configuration steps:
- Interface IP assignment + `no shutdown`
- RIP routing advertisement for network ranges
- NAT inside/outside interfaces and overload configuration
- DHCP pool setup with default gateway + DNS server

## Results (From Report)
- Designed for **scalability, reliability, and intercontinental connectivity**
- Includes redundancy concepts to reduce downtime
- Report claims the infrastructure can handle increased traffic and maintain performance (simulated scenario)

## Limitations
- Large-scale configuration is complex and error-prone (manual configuration risk)
- Hardware and time constraints can limit testing depth
- Future scaling may require upgrades and better routing/security policies

## Future Improvements
- Upgrade routing to **RIP v2 / OSPF**
- Add stronger security: **ACL policies, VPN/IPsec, firewall rules**
- Add centralized monitoring (example: SolarWinds concept)
- Improve scalability with better IP summarization and automated management

## Team
- Anzir Rahman Khan (221-15-5832)  
- Mehraj Hossain Mahi (221-15-4723)  
- Mobashsher Hasan Anik (221-15-5470)  
- Mehbub Hasan (221-15-5457)  
- Shadhin Ahmed Remon (221-15-5611)

---

> This repository documents a global network design project created for academic purposes using simulation-based networking tools and Cisco-style configurations.
