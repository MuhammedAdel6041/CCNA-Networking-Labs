# 03 — Core Layer and WAN Reference

Source basis: technical report, routing-table screenshots, and historical command exports. This is a sanitized reference, not a complete final configuration.

## Recorded functions

- OSPF process 10 for Branch 1.
- EIGRP AS 10 for Branch 2.
- Mutual redistribution on the central core.
- Floating static routes for Branch 1 resiliency.
- Serial WAN transit between Branch 2 and the main core.
- Central default-route distribution.
- NAT/PAT overload toward the simulated ISP endpoint at `5.1.1.2`.

## Sanitized command patterns

```ios
router ospf 10
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 redistribute eigrp 10 subnets
 default-information originate

router eigrp 10
 network 0.0.0.0 255.255.255.255
 no auto-summary
 passive-interface default
 no passive-interface fa0/10
 redistribute ospf 10 metric 1000000 1 255 255 1500

ip route <BRANCH_1_SUBNET> 255.255.255.0 <PRIMARY_NEXT_HOP> 200
ip route <BRANCH_1_SUBNET> 255.255.255.0 <BACKUP_NEXT_HOP> 210

ip nat inside source list <SANITIZED_ACL_NAME> pool <SANITIZED_POOL_NAME> overload
interface <INSIDE_INTERFACE>
 ip nat inside
interface <OUTSIDE_INTERFACE>
 ip nat outside
```

## Verified observations

- Branch 1 distribution evidence shows OSPF external routes for Branch 2 networks through `10.0.0.1`.
- Branch 2 distribution evidence shows EIGRP external routes for Branch 1 networks through `11.0.0.1`.
- The supplied PAT table shows `172.16.60.19` translated to `5.1.1.1`.
- Both branch traceroutes reached the simulated ISP endpoint; each related ping sample showed 25% loss.