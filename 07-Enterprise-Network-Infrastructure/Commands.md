# Command Reference Index

These references organize commands documented in the original notes, configuration exports, and technical report. They are sanitized learning references, not complete device backups or confirmed final running configurations.

- [01 — Access Layer](Configurations/01-Access-Layer.md): VLAN access ports, 802.1Q trunks, SSH management, port security, and BPDU Guard.
- [02 — Distribution Layer](Configurations/02-Distribution-Layer.md): multilayer switching, SVIs, HSRP, Rapid-PVST, and DHCP relay.
- [03 — Core Layer and WAN](Configurations/03-Core-Layer-WAN.md): OSPF process 10, EIGRP AS 10, redistribution, floating static routes, WAN transit, NAT/PAT, and simulated ISP reachability.

## Safety and evidence notes

- Authentication values, passwords, reversible Cisco type-7 values, and secrets have been removed.
- The original raw snapshots were intentionally not copied into this repository.
- Use the verified observations in [Verification Results](Documentation/Verification-Results.md) rather than assuming every historical command was active in the final Packet Tracer file.