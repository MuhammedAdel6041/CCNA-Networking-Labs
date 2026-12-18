# Site-to-Site IPsec VPN — IOS Commands

Reference example based on the discussed Packet Tracer lab; actual saved configurations were not inspected. Replace LAB_PSK with a private lab-only key. Do not publish it. Legacy IKEv1/SHA-1/DH group 2 settings shown for simulator practice, not production recommendations.

## VPN.pkt — Example left endpoint
```cisco
configure terminal
crypto isakmp policy 10
encryption aes
hash sha
authentication pre-share
group 2
exit
crypto isakmp key LAB_PSK address 192.168.4.1
crypto ipsec transform-set vpn-set esp-aes esp-sha-hmac
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
crypto map vpn-map 10 ipsec-isakmp
set peer 192.168.4.1
set transform-set vpn-set
match address 110
exit
interface gigabitEthernet 0/1
crypto map vpn-map
end
```
Right endpoint: same IKE parameters and key, peer 192.168.3.1, reverse ACL (192.168.2.0 to 192.168.1.0), apply to its actual peer-facing interface. Ensure routing between peers and LANs.

## Verification
```cisco
show ip route
show crypto map
show access-lists
show crypto isakmp sa
show crypto ipsec sa
```
Left PC: `ping 192.168.2.2`. IKEv1 commonly shows QM_IDLE after successful negotiation; verify IPsec counters increase with matching traffic. Ping alone is not proof of encryption.
