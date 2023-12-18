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

```
config
```

</details>