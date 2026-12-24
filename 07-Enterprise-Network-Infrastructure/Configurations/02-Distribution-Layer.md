# 02 — Distribution Layer Reference

Source basis: distribution-layer command notes, configuration exports, and the technical report. This is a sanitized reference, not a complete final configuration.

## Recorded functions

- Multilayer-switch SVIs for VLANs 10, 20, 30, 40, 50, 60, 70, and 80.
- Inter-VLAN routing with `ip routing`.
- Rapid-PVST root-primary and root-secondary roles.
- HSRP virtual gateways using the `.100` address pattern.
- Primary and backup gateway roles.
- DHCP relay toward the central DHCP/DNS service at `192.168.70.70`.
- Routed uplinks from distribution to the core.

## Sanitized command patterns

```ios
ip routing

interface vlan 10
 ip address <PRIMARY_OR_BACKUP_SVI_ADDRESS> 255.255.255.0
 no shutdown
 standby 1 ip <VLAN_10_HSRP_VIRTUAL_IP>
 standby 1 preempt

interface range fa0/23-24
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface fa0/10
 no switchport
 ip address <CORE_TRANSIT_ADDRESS> 255.255.255.252
 no shutdown

spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,50,60,70,80 root <primary|secondary>

interface vlan <CLIENT_VLAN>
 ip helper-address 192.168.70.70
```

A Branch 2 DHCP client was shown using gateway `172.16.60.100`, consistent with the documented HSRP convention. This does not independently prove a failover event, uplink tracking, or final active/standby state.