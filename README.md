# Acme Corp – Enterprise Network Design & Implementation

A two-site enterprise network designed and implemented using **Cisco Packet Tracer**, featuring VLAN segmentation, inter-VLAN routing, network redundancy, dynamic routing, centralized network services, NAT and network security.

## Project Overview

This project simulates the network infrastructure of Acme Corporation, consisting of a Head Office (HQ) and a Branch Office connected through an ISP network.

The primary objective is to design a reliable, scalable and secure enterprise network that supports communication between departments while enforcing network segmentation and controlled access.

The project includes Layer 2 and Layer 3 technologies, network security mechanisms, centralized services and end-to-end connectivity testing.

## Network Topology

**Network environment:**
- Head Office (HQ)
- Branch Office
- ISP network
- Simulated Internet server

**Devices used:**
- Cisco 3560 Layer 3 switches
- Cisco 2960 Layer 2 switches
- Cisco 2911 routers
- PCs and servers

> **Topology diagram:**
<img width="698" height="559" alt="image" src="https://github.com/user-attachments/assets/f7c79cea-c86c-4d94-b577-9ba363322100" />
<img width="708" height="559" alt="image" src="https://github.com/user-attachments/assets/2aa6794f-3fcf-4727-8ee6-20bb0448399b" />


## VLAN and IP Addressing

The HQ network is divided into multiple VLANs to separate departments and services.

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | SALES | 10.10.10.0/24 | 10.10.10.1 |
| 20 | HR | 10.10.20.0/24 | 10.10.20.1 |
| 30 | IT | 10.10.30.0/24 | 10.10.30.1 |
| 40 | SERVERS | 10.10.40.0/24 | 10.10.40.1 |
| 50 | GUEST | 10.10.50.0/24 | 10.10.50.1 |
| 99 | MANAGEMENT | 10.10.99.0/24 | 10.10.99.1 |

**Branch Network:** `10.20.10.0/24`

## Technologies and Features Implemented

### 1. Layer 2 Switching
- VLAN creation and segmentation
- 802.1Q trunking
- LACP EtherChannel between core switches
- Spanning Tree Protocol (STP)
- Root bridge primary and secondary configuration
- PortFast and BPDU Guard

### 2. Layer 3 Routing and Redundancy
- Inter-VLAN routing using Layer 3 switches
- HSRP gateway redundancy
- OSPF dynamic routing – Area 0
- OSPF neighbor adjacency verification
- Default route propagation
- Redundant core-to-edge connectivity

### 3. Network Services
- DHCP for automatic IP allocation
- DNS for internal hostname resolution
- Syslog for centralized logging
- NTP for time synchronization
- HTTP web server

### 4. Network Security
- Extended ACLs for Guest VLAN isolation
- HR VLAN access restrictions
- SSH-only remote management
- SSH access restricted to the IT subnet
- Port Security with sticky MAC addresses
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Shutdown of unused switch ports

### 5. NAT and Internet Connectivity
- PAT (NAT Overload) for internal network Internet access
- Static NAT for publishing the internal web server
- Simulated Internet connectivity through an ISP router

## Network Security Policies

| Department | Access Policy |
|---|---|
| Sales | Normal internal and Internet connectivity |
| HR | Restricted access to IT and Management networks |
| IT | Authorized network device management through SSH |
| Guest | Internet access permitted; internal network access blocked |
| Servers | Hosts internal network services |
| Management | Dedicated network for infrastructure management |

## Testing and Verification

The implementation was tested using Cisco IOS commands and end-to-end connectivity tests.

| Test | Result |
|---|---|
| VLAN and trunk configuration | Passed |
| EtherChannel operation | Passed |
| STP root bridge configuration | Passed |
| HSRP gateway redundancy | Passed |
| OSPF neighbor adjacency | Passed |
| Inter-VLAN communication | Passed |
| HQ-to-Branch connectivity | Passed |
| DHCP address allocation | Passed |
| DNS name resolution | Passed |
| Syslog message collection | Passed |
| NTP synchronization | Verified on CORE-1 |
| Guest and HR ACL restrictions | Passed |
| IT-only SSH management | Passed |
| Port Security | Verified |
| DHCP Snooping | Verified |
| Dynamic ARP Inspection | Verified on configured access switches |
| PAT Internet connectivity | Passed |
| Static NAT web server access | Passed |
| Core connectivity failure and recovery simulation | Passed |

## High Availability Testing

A controlled failure simulation was performed by shutting down the connections and interfaces of HQ-CORE-1.

During the test:
- HQ-CORE-2 took over the HSRP Active role.
- End-to-end connectivity was maintained.
- Core routing recovered after HQ-CORE-1 interfaces were restored.
- HSRP roles returned to their configured primary and standby states.

This demonstrated gateway redundancy and recovery from a simulated core connectivity failure.

## Project Files

| File | Description |
|---|---|
| Packet Tracer project | Complete network topology and device configurations |
| Project report | Detailed project documentation |
| Screenshots | Implementation and verification evidence (to be added) |
| Presentation | Project presentation (to be added) |

## Limitations and Future Enhancements

The following improvements can be explored in future versions:

- Site-to-site IPsec VPN between HQ and Branch
- IPv6 implementation
- SNMP-based network monitoring
- Integration with network monitoring platforms
- Automated configuration backup and auditing
- More advanced network access control

**Note:** Branch DHCP is provided locally by the branch router, while HQ DHCP is provided by the central server. This was adopted after central DHCP relay testing encountered limitations in the Packet Tracer environment.

## Learning Outcomes

Through this project, I gained practical experience in:

- Enterprise network architecture and design
- Cisco IOS configuration and troubleshooting
- VLANs, trunking and EtherChannel
- Routing protocols and gateway redundancy
- Network security and access control
- Network services and NAT
- Failure simulation and connectivity verification

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Microsoft Word (project documentation)
- Git and GitHub

---

**Project:** Acme Corp – Enterprise Network Capstone

**Domain:** Computer Networking | Network Security | Network Administration

**Status:** Core implementation completed

