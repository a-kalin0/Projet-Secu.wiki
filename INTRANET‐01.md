<details>
<summary> VLAN MEDECIN </summary>

### SW-03
```
host SW-03
vlan 30
name MEDECN
int vlan 30
ip add 192.168.30.1 255.255.255.0
exit
ip default-gateway 192.168.30.254
int range g0/1-3
sw mo acc
sw acc vlan 30
int g0/0
switchport trunck encapsulation dot1q
sw mo trunk
sw trunk allowed vlan 30

```
### MED-01
```
config
```
### MED-02
```
config
```
### MED-03
```
config
```

</details>

<details>
<summary> VLAN SECRETARIAT </summary>

### SW-04
```
host SW-04
vlan 40
name SECRETARIAT
int vlan 40
ip add 192.168.40.1 255.255.255.0
exit
ip default-gatway 192.168.40.254
int range g0/1-2
sw mo acc
sw acc vlan 40
switchport trunck encapsulation dot1q
sw mo trunk
sw trunk allowed vlan 40
```

</details>

<details>
<summary> FW-INTRA-01 </summary>

**Les interfaces** 
![image](https://github.com/a-kalin0/Projet-Secu/assets/71372332/043b46e8-a870-4eff-b5be-fd6c578bb5e1)

**Le routage**
![image](https://github.com/a-kalin0/Projet-Secu/assets/71372332/77d30cd4-e5ba-46a1-b7f2-8f3dfbe25548)
![image](https://github.com/a-kalin0/Projet-Secu/assets/71372332/1ee65263-c828-46e2-9838-08d2b41ebcdf)

**Relai DHCP**

Nous avons paramétrer un relai DHCP afin que le FW puisse relayer les requêtes DHCP des clients à l'Active Directory (qui est notre serveur DHCP et DNS).
![image](https://github.com/a-kalin0/Projet-Secu/assets/71372332/4165a602-87f4-4bfc-9875-e9e68b7d7bbb)

</details>
