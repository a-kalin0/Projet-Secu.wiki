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

* Fuseau horaire : (UTC+01:00) Bruxelles, Copenhague, Madrid, Paris

* adresse Ipv4 : 192.168.20.4

* Rôles attribués : 
  - Active Directory Domain Service
  - DHCP
  - DNS

* DHCP : 2 pools créés :
   - 192.168.30.0 (pour les médecins)
   - 192.168.40.0 (pour les secrétariat)

### WEB SERVER

* **Redirection vers le protocole HTTPS** : la redirection permanente vers HTTPS garanti la sécurité des données, renforce la confiance des utilisateurs.

* **Certificat SSL/TLS** : Générer un certificats SSL/TLS pour chiffrer les données transitant entre le serveur et les clients. Pour garantir la confidentialité des informations échangées.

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

### Routage

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/a6b64d19-5f08-48cc-becf-97eb2dc233fe)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/c8cf4c8c-e79f-4da7-bfa4-e5ac9951ba1f)

### Interfaces

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/6b88e856-245a-4ff5-9ef8-8253e647321f)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/338989e3-6247-4715-a5f3-2247a99fafdb)

### Règles de Parefeu

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/43536458-5599-40bc-b6d5-cfe2d8c96fd5)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/ff64e4b9-9f17-4585-a9ba-30ffb8b13c1a)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/afdc4cfe-2dbc-4438-96b8-2106e05ceae0)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/c042b99e-e18b-418a-b06a-21a345f564e2)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/51cc8460-4bea-4d44-9f05-443623754091)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/f21ad6ce-c667-4671-b8b3-8f884c5c2fca)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/7b7bbfc5-5fcd-40a6-91c6-a7974b17ef64)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/b1d87fb6-d785-4639-bb42-b8281b00021f)


</details>