<details>
<summary> VLAN SERVER_EXTRA </summary>

### SW-05
```
hostname SW-05
vlan 50 
name SERVEUR_EXTRA
int range g0/1-2
switchport mode access
switchport access vlan 50
int g0/0
switchport trunk encapsulation dot1q
switchport mode trunk
int vlan 50
ip add 192.168.50.1 255.255.255.0
exit
ip default-gateway 192.168.50.254
```
### WEB SERVER
```
config
```
### FILE SERVER
```
config
```
</details>

<details>
<summary> VLAN WIFI_GUEST </summary>

### WIFI
```
config
```

</details>

<details>
<summary> FW-DMZ-01 </summary>

```
config
```

</details>

