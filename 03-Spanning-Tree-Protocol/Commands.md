# STP — IOS Commands

Reference examples only; use your actual VLANs and switch roles.

## STP-RECP.pkt
```cisco
enable
configure terminal
spanning-tree vlan 10 root primary
end
show spanning-tree
show spanning-tree vlan 10
show interfaces status
```
On the designated secondary switch (if intended):
```cisco
configure terminal
spanning-tree vlan 10 root secondary
end
```
An alternate/blocking port can be expected with redundant paths. Verify before and after a link failure only in a lab copy, and restore the connection.
