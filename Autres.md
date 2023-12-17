<details>
<summary> SWL3-01 </summary>

```
hostname SWL3-01
ip routing
vlan 20
name SERVEUR_INTRA
vlan 30
name MEDECIN
vlan 40
name SECRETARIAT
vlan 50
name SERVEUR_EXTRA
vlan 60
name DB_EXTRA
vlan 70
name WIFI_GUEST
int g0/0
no switchport
ip add 192.168.10.1 255.255.255.0
int g0/1
no switchport
ip add 192.168.21.1 255.255.255.0
int g0/2
no switchport
ip add 192.168.31.1 255.255.255.0
int g0/3
no switchport
ip add 192.168.51.1 255.255.255.0
int g1/0
no switchport
ip add 192.168.61.1 255.255.255.0
exit
ip route 0.0.0.0 0.0.0.0 192.168.10.2
ip route 192.168.20.0 255.255.255.0 192.168.21.254
ip route 192.168.22.0 255.255.255.0 192.168.21.254
ip route 192.168.30.0 255.255.255.0 192.168.31.254
ip route 192.168.40.0 255.255.255.0 192.168.31.254
ip route 192.168.50.0 255.255.255.0 192.168.51.254
ip route 192.168.70.0 255.255.255.0 192.168.51.254 
ip route 192.168.60.0 255.255.255.0 192.168.61.254
ip route 192.168.22.0 255.255.255.0 192.168.21.254
```

</details>