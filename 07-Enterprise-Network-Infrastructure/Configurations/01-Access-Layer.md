# 01 — Access Layer Reference

Source basis: access-layer command notes and recorded switch snapshots. This is a sanitized reference, not a complete final configuration.

## Recorded functions

- Local device administration through SSH v2.
- Departmental access-port assignment for VLANs 10 through 80.
- Redundant 802.1Q trunk uplinks toward distribution.
- Explicit trunking and DTP suppression on documented uplinks.
- Sticky-MAC port security and shutdown violation mode in the recorded notes.
- BPDU Guard on edge access ports.

## Sanitized command patterns

```ios
hostname <DEVICE_NAME>
ip domain-name <LAB_DOMAIN>
crypto key generate rsa
ip ssh version 2

line console 0
 login local
line vty 0 3
 login local
 transport input ssh

! Credential commands intentionally omitted.
! Use an approved secret-based authentication policy.

vlan 10
 name Sales
vlan 20
 name Marketing

interface range fa0/1-10
 switchport mode access
 switchport access vlan 10

interface range gi0/1-2
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan <RELEVANT_VLAN_LIST>

interface range fa0/1-20
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree bpduguard enable
```

The evidence does not independently establish final operational status for port security, DHCP snooping, Dynamic ARP Inspection, or wireless controls.