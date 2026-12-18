# FHRP & Routing — IOS Commands

Reference examples only; HSRP is illustrative, not a confirmed protocol in these files. Use the actual group, interface, IPs and routing method.

## FHRP-RECP.pkt — HSRP example
Active preferred gateway:
```cisco
configure terminal
interface gigabitEthernet 0/0
standby 10 ip 192.168.10.254
standby 10 priority 110
standby 10 preempt
end
show standby brief
```
On the other gateway, configure the same group and virtual IP, a lower priority, and its own unique real interface IP. Clients use the virtual IP as gateway.

## routing-fhrp.pkt — Routing and redundancy checks
```cisco
show ip interface brief
show ip route
show standby
show standby brief
```
PC: `ipconfig`, `ping DESTINATION_IP`. If using VRRP or GLBP rather than HSRP, use the relevant supported verification commands instead.
