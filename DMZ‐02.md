<details>
<summary> VLAN DB_EXTRA </summary>

### SW-06
```
hostname SW-06
vlan 60
name DB_EXTRA
int g0/1
switchport mode access
switchport access vlan 60
int vlan 60
ip add 192.168.60.1 255.255.255.0
exit
ip default-gateway 192.168.60.254
int g0/0
switchport trunk encapsulation dot1q
switchport mode trunk
```
### DB_EXTRA
```
config
```

</details>

<details>
<summary> FW-DMZ-02 </summary>

```
config
```

</details>