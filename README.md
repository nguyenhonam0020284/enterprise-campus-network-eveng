# EEnterprise Campus and WAN Network (EVE-NG) 
## Information
A multi-site enterprise network designed and built in EVE-NG. The headquarters uses a redundant collapsed-core campus, and two branch offices connect to it through a DMVPN overlay across a simulated ISP. The project focuses on network design: Layer 2/Layer 3 redundancy, routing, WAN connectivity, VLAN segmentation, and traffic control between VLANs and sites.

## Overview
| Item     |                            Description                                  |
|----------|-------------------------------------------------------------------------|
| Sites    | 1 headquarters, 2 branches (BR1, BR2)                                   |
| Platform | EVE-NG with Cisco IOSv (routers), IOSvL2 (switches), and one Linux node |
| WAN      | PPPoE to a simulated ISP, DMVPN hub-and-spoke (mGRE + IPsec)            |
| Internet | NAT overload on each edge router                                        |
| Routing  | OSPF area 0, default route originated by the HQ edge router             |
| Layer 2  | VLANs, 802.1Q trunks, PVST+, LACP, DHCP snooping, DAI                   |
| Layer 3  | redundancy HSRP on the HQ core switches                                 |

## Highlights
- Redundant HQ campus: two Layer 3 core switches with HSRP, an LACP port-channel between them, and dual uplinks from every access switch.
- Per-VLAN load sharing: HSRP active roles and STP root bridges are split between the two cores.
- DMVPN WAN: hub-and-spoke mGRE tunnels protected by IPsec, running over PPPoE links from a simulated ISP.
- Dynamic routing: OSPF (area 0) across the LAN, the routed core-to-edge links, and the tunnel.
- Segmentation: dedicated VLANs for users, servers, and management, with ACLs controlling traffic between them.
- Controlled management access: SSH-only access restricted by source, so HQ can manage branch devices but not the other way around.
## Network Topology
### EVE_NG Topology
![EVE_NG Topology](Topology/EVE_NG_Topo.drawio.png)
### Logical Topology
![Logical Topology](Topology/Logical_topo.drawio.png)

### Physical Topology
![Physical Topology](Topology/Physical_topo.drawio.png)