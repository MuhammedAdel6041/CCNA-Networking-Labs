# OSPF, ACL & NAT — IOS Commands

Reference examples only; actual IP addresses, interfaces, and policies differ by lab. Do not paste these over an existing configuration.

## OSPF.pkt / OSPF-RECP.pkt
```cisco
configure terminal
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
passive-interface gigabitEthernet 0/0
end
show ip ospf neighbor
show ip route
show ip protocols
```
Adjust all network statements and make only LAN-facing interfaces passive.

## ACL-Session.pkt / ACL-Session5.pkt — ACL examples
Standard ACL (source-only example):
```cisco
configure terminal
access-list 10 deny host 192.168.10.3
access-list 10 permit any
end
```
Extended ACL (example of blocking specific inter-LAN traffic):
```cisco
configure terminal
access-list 110 deny ip host 192.168.10.3 192.168.20.0 0.0.0.255
access-list 110 permit ip any any
interface gigabitEthernet 0/0
ip access-group 110 in
end
show access-lists
show ip interface gigabitEthernet 0/0
```
Apply only the ACL required by the actual policy and direction.

## NAT-Session.pkt — PAT/overload example
```cisco
configure terminal
access-list 5 permit 192.168.10.0 0.0.0.255
interface gigabitEthernet 0/0
ip nat inside
exit
interface gigabitEthernet 0/1
ip nat outside
exit
ip nat inside source list 5 interface gigabitEthernet 0/1 overload
end
show ip nat translations
show ip nat statistics
```
Generate inside-to-outside traffic; ensure the outside route exists.

## REVISION TASK (OSPF, ACL, NAT).pkt — Combined verification
```cisco
show ip interface brief
show ip ospf neighbor
show ip route
show access-lists
show ip nat translations
show ip nat statistics
```
If VLANs are present: `show vlan brief`, `show interfaces trunk` on switches. PC: ping permitted and denied remote endpoints according to policy.
