<details>
<summary> VLAN SERVER_INTRA </summary>

### SW-02
```
hostname SW-02
vlan 20 
name SERVEUR_INTRA
int range g0/0-3
switchport mode access
switchport access vlan 20
int vlan 20
ip add 192.168.20.1 255.255.255.0
exit
ip default-gateway 192.168.20.254
int g1/0
switchport trunk encapsulation dot1q
sw mode trunk
```
### AD (Windows Server 2022)

* Nom du serveur : WindowsServer

* adresse Ipv4 : 192.168.20.4

* Rôles attribués : 
  - Active Directory Domain Service
  - DHCP Server
  - DNS Server


### WEB SERVER
```
config
```
### DB_INTRA
```
config
```
### FILE SERVER
```
config
```

</details>

<details>
<summary> FW-INTRA-02 </summary>

```
config
```

</details>