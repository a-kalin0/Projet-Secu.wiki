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

### Routage

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/bc87116c-b32b-45bb-aaf9-0c4a55a26029)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/5fba4c0b-c6fe-4ef8-bff9-dfbe7700ba84)

### Interfaces

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/103c76ec-3c5e-4bbf-a45c-efcb69380d5c)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/32271a6a-ccd6-4dcd-8468-6ca74db29e4c)

### Règles de parefeu

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/011c8198-6724-4b9b-89da-de42fb03e638)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/aee6c3c1-db45-4ad2-a4b1-2194d1597f2d)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/4987618c-fdf3-4e47-bec0-1a1093c84a96)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/5b53a155-9c7d-4ed1-8970-a0c9d260bb2b)

</details>