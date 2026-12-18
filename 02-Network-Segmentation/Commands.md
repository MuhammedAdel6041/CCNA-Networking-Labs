# VLAN, Inter-VLAN Routing & DHCP — IOS Commands

Reference examples only; replace sample VLAN IDs, interface names and IP addresses with your lab values. These are not extracted configurations.

## vlan.pkt — VLANs and access ports
```cisco
enable
configure terminal
vlan 10
name USERS
exit
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit
interface fastEthernet 0/24
switchport mode trunk
end
show vlan brief
show interfaces trunk
```

## inter-vlan-routing.pkt — Router-on-a-stick example
```cisco
configure terminal
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
end
show ip interface brief
show ip route
```
Repeat with each VLAN's actual subnet and subinterface. If a multilayer switch is used instead, create the VLAN, configure its SVI with `interface vlan 10`, assign an IP, and enable `ip routing` on the supported switch.

## Conect Dhcp with Vlan and inter vlan.pkt — DHCP
```cisco
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool VLAN10
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
exit
end
show ip dhcp pool
show ip dhcp binding
```
If using a separate DHCP server, use `ip helper-address SERVER_IP` on the client-facing L3 interface when needed. PC: `ipconfig`, `ping DESTINATION_IP`.
