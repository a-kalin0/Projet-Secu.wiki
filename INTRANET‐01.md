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
### SEC-01
```
config
```

### SEC-02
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
