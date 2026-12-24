# Verification Results

This record reports only what is visible in the supplied screenshots. It does not convert historical configuration notes into claims about the final running configuration.

| Screenshot | Observed evidence |
|---|---|
| `01-Full-Network-Topology.webp` | Two branch layouts, redundant gateway/distribution paths, departmental VLAN blocks, and a WAN path are visible. |
| `02-Branch-1-Topology.webp` | Branch 1 shows main and backup gateway roles, VLANs 10–80, redundant access-to-distribution links, core transit, and simulated ISP connectivity. |
| `03-Branch-2-Topology.webp` | Branch 2 shows main and backup gateway roles, VLANs 10–80, redundant access-to-distribution links, and the WAN-facing path. |
| `04-Inter-Branch-Connectivity.webp` | `ping 172.16.10.20` returned 3 replies from 4 sent (25% loss). A subsequent `ping 172.16.10.21` returned 4 replies from 4 sent (0% loss). The screenshot does not establish the source host. |
| `05-OSPF-Routing-Table.webp` | OSPF external type-2 routes for Branch 2 `172.16.10.0/24` through `172.16.80.0/24`, learned via `10.0.0.1` on FastEthernet0/10; an OSPF external default route is also visible. |
| `06-DHCP-IP-Configuration.webp` | DHCP assigned `172.16.60.19/24`; default gateway `172.16.60.100`; DNS `192.168.70.70`. |
| `07-DHCP-Server-Verification.webp` | `ipconfig /all` records DHCP server `192.168.70.70` and DNS server `192.168.70.70`. |
| `08-EIGRP-Routing-Table.webp` | EIGRP external routes for Branch 1 `192.168.10.0/24` through `192.168.80.0/24`, learned via `11.0.0.1` on FastEthernet0/10; an EIGRP external default route is also visible. |
| `09-Core-Routing-Table.webp` | The core table contains EIGRP-learned Branch 2 routes through serial WAN transit and OSPF-learned Branch 1 routes through routed distribution links. |
| `10-Branch-1-ISP-Connectivity.webp` | Ping to `5.1.1.2`: 3 replies from 4 sent, 25% loss. Traceroute reached the endpoint through `192.168.50.1` and `10.0.0.1`. |
| `11-Branch-2-ISP-Connectivity.webp` | Ping to `5.1.1.2`: 3 replies from 4 sent, 25% loss. Traceroute reached the endpoint through `172.16.60.1`, `11.0.0.1`, and `11.0.0.9`. |
| `12-NAT-PAT-Translations.webp` | The core NAT table shows PAT from inside-local `172.16.60.19` to inside-global `5.1.1.1`. |

## Verified conclusions

- OSPF external routes make Branch 2 networks visible to Branch 1.
- EIGRP external routes make Branch 1 networks visible to Branch 2.
- The core table contains both routing domains, consistent with bidirectional redistribution.
- Centralized DHCP assigned the documented Branch 2 client address and service settings.
- Both branch traceroutes reached the simulated ISP endpoint.
- The supplied ISP ping samples show 25% packet loss, not zero packet loss.
- PAT was observed translating `172.16.60.19` to `5.1.1.1`.

## Evidence discrepancy

The copied technical report records a separate historical NAT observation for `10.0.0.2` translated to `5.1.1.1`. Screenshot `12-NAT-PAT-Translations.webp` instead shows `172.16.60.19` translated to `5.1.1.1`. This portfolio treats the supplied screenshot as the verified observation and does not claim both values come from the same test.

## Not independently verified

- HSRP failover event or uplink tracking.
- Wireless operation.
- DHCP snooping, Dynamic ARP Inspection, or port-security operational status.
- Windows Server role-specific connectivity or service behavior.
- Embedded credentials inside the Packet Tracer binary.