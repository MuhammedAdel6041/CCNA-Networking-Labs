# CCNA Capstone: Multi-Branch Enterprise Network

Author: Mohamed Adel El-Menshawy

This capstone models a two-branch enterprise network in Cisco Packet Tracer using access, distribution, and core layers. The main branch is designed for 50 employees. Both branches use eight VLANs for departmental and service segmentation.

## Architecture and services

- Access layer: VLAN assignment, 802.1Q trunks, SSH management, and recorded LAN protections.
- Distribution layer: multilayer switching, inter-VLAN routing, Rapid-PVST, HSRP primary and backup gateways, and DHCP relay.
- Core and WAN: routed uplinks, floating static-route resilience, OSPF and EIGRP domains, bidirectional redistribution, NAT/PAT, and simulated ISP reachability.
- Branch 1 uses OSPF process 10. Branch 2 uses EIGRP AS 10. A serial WAN path connects Branch 2 to the main core.
- Centralized DHCP, DNS, and HTTP services are documented at `192.168.70.70` in the Packet Tracer lab.

## Evidence boundaries

The supplied evidence verifies cross-branch routing, DHCP allocation, traceroute to the simulated ISP, and a PAT translation. ISP ping samples show 25% packet loss; traceroute reaches the simulated ISP endpoint from both branches.

This portfolio does not claim independently verified HSRP failover, wireless behavior, DHCP snooping, Dynamic ARP Inspection, or port-security operational state. Historical configuration snapshots are reference material, not confirmed final running configurations.

## Windows Server experience

The project was connected to prior Windows Server learning completed on a company device. Company configurations, screenshots, credentials, internal infrastructure details, and service-specific evidence are intentionally excluded. Eng. Jonathan supervised the Windows Server portion.

## Contents

- [Central command reference](Commands.md)
- [Access-layer reference](Configurations/01-Access-Layer.md)
- [Distribution-layer reference](Configurations/02-Distribution-Layer.md)
- [Core and WAN reference](Configurations/03-Core-Layer-WAN.md)
- [Verified results](Documentation/Verification-Results.md)
- [Technical report](Documentation/CCNA_Final_Project_Technical_Report.pdf)
- [Packet Tracer lab](Labs/Final-Project.pkt)
- [Screenshots](Screenshots/)

## Security note

All published command references are sanitized. Raw source configuration exports remain outside this repository. The Packet Tracer `.pkt` binary could not be decoded with available non-invasive tooling, so embedded credentials could not be independently reviewed. The copied PDF contains a historic statement that no real passwords are included; that statement does not clear the unreviewed binary.