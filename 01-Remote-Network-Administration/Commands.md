# Remote Network Administration — IOS Commands

Reference examples only; original lab settings have not been extracted. Replace uppercase placeholders with your own lab values. Use a separate lab copy if configuring. Never publish real credentials.

## Admin-Role.pkt — Console access
```cisco
enable
configure terminal
enable secret YOUR_LAB_SECRET
line console 0
password YOUR_LAB_CONSOLE_PASSWORD
login
exit
end
show privilege
show users
```

## TELNET-RECAP.pkt — Telnet (training only)
```cisco
configure terminal
line vty 0 4
password YOUR_LAB_VTY_PASSWORD
login
transport input telnet
end
show users
```
PC: `telnet DEVICE_IP`

## SSH.pkt — SSH
```cisco
configure terminal
hostname R1
ip domain-name lab.local
username LAB_USER secret YOUR_LAB_SECRET
crypto key generate rsa
ip ssh version 2
line vty 0 4
login local
transport input ssh
end
show ip ssh
show users
show ip interface brief
```
Choose a supported RSA key size (2048 bits or higher where supported). PC: `ssh -l LAB_USER DEVICE_IP`. Telnet is unencrypted and is not recommended for production.
