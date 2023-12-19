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
```

</details>

<details>
<summary>FW-ZI</summary> 

### NAT

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/ca272cfe-ca2d-479c-9e9f-f7eb51586e84)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/59b07f26-fca9-4a61-b2d3-9b625885e6bf)

### Routage

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/504f5c8f-9bdb-4745-a38c-4e5c45adf41f)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/65201c7a-75a6-422b-be5f-b69310c1c171)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/7fcc9801-8673-4161-b2d6-d839df2db079)


### Interfaces

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/a24ceb57-6b61-4544-8077-422c4db6bd07)



### Règles de parefeu

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/4efc5c5c-520b-4bed-aee4-e2226b4f1505)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/61feff07-2bf1-4c32-ab56-24abfa928a33)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/fe6b9886-e5f7-4c4b-8c4d-89549c71ff93)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/fe45140d-95b4-4261-b05f-79e76551a8eb)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/bd903130-d036-41ef-8517-92002d42939d)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/f8c4a326-f2ea-444c-98e7-40589fcc3a7d)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/55900631-508d-404c-879d-1091ab9c008a)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/58e97e1b-a048-499d-ac1c-a734f03c3ac2)

</details>