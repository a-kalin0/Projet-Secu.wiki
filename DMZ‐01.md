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

## Routage

* Système/routage/Passerelles

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/b6c07ac3-d990-4b59-8212-ff5bbfffa7ec)

* Système/routage/Routes statiques

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/7a5b3f39-f839-4574-b5c6-5bd93e48495a)

## Interfaces

* Interfaces/Interface Assignements

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/09ec36a2-b30e-49c3-a2c0-ab741afadc00)

* Interfaces/VLANs

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/292fb40d-d5b7-44dd-97e4-3bd9927e71e2)

## Règles

* pare-feu/Règles/Flottante(s)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/0226aebf-1b05-4ada-849f-b1cbb3785b55)

* pare-feu/Règles/SWL3

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/ccc72b7e-34ea-4e37-a06b-735907c8e6d6)

* pare-feu/Règles/PC

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/cc1fe359-9213-45e1-8dcd-1c44c91716d8)

* pare-feu/Règles/EM2

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/344cab39-7efd-4f7b-9f45-9f33acc5568f)

* pare-feu/Règles/EM3

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/5369d96a-f239-4c50-bb5e-6ec12c0ad407)

* pare-feu/Règles/VLAN50

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/b33351a4-d0bd-4d8f-b120-d43710a718d6)

* pare-feu/Règles/VLAN70

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/3d01e4e8-8213-4aa5-9e74-2e6cf67089f2)


</details>

