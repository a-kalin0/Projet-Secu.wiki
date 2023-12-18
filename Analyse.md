# Analyse des besoins du client

<details>
<summary>Cliquez ici</summary>

- **Consultations Médicales Personnalisées** : Une équipe de trois médecins généralistes travaille en collaboration pour répondre aux besoins des clients.

- **Services d'Accueil et de Secrétariat Médical** : Deux secrétaires médicales sont nécessaires pour répondre aux besoins des patients et assurer un fonctionnement efficace de l'établissement.

- **Gestion Administrative Efficace** : Les secrétaires médicales gèrent les tâches administratives, y compris la gestion des dossiers, la facturation et la coordination des rendez-vous.

- **Accès Facile en Ligne pour les Rendez-vous** : Un site web sécurisé est disponible pour que les clients prennent rendez-vous.

- **Connectivité Internet** : Un accès WiFi gratuit et sécurisé.

- **Partage sécurisé des Dossiers Médicaux** : Un système informatisé de gestion des dossiers médicaux permettant un accès sécurisé et à distance est requis pour que les médecins collaborent et communiquent efficacement.

- **Infrastructure Informatique Robuste** : Les clients bénéficient indirectement d'une infrastructure informatique fiable, incluant un service de messagerie via Office 365, des serveurs pour l'intranet et l'extranet, ainsi qu'une authentification interne gérée par un Active Directory avec des services DHCP et DNS intégrés.

</details>

# Topologie Logique

<details>
<summary>Cliquez ici</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/92320485/e5418d49-1aa8-4316-8012-ca31794a338b)

### Explication de la topologie

- **INTRANET_01** - Espace Opérationnel Médical et Administratif :

Le VLAN des médecins et celui du secrétariat dans l'INTRANET_01 sont conçus pour garantir l'efficacité opérationnelle et la sécurité des données. Les postes de travail des médecins sont isolés pour préserver la confidentialité patient, tandis que le secrétariat dispose de son propre VLAN pour optimiser les tâches administratives.

- **INTRANET_02** - Cœur des Services Réseau :

L'INTRANET_02 héberge le VLAN SERVER_INTRA, qui contient des serveurs critiques tels que l'Active Directory pour la gestion des identités, un serveur Web pour les applications internes, un serveur de fichiers et une base de données. Un pare-feu dédié assure la sécurité de ces services essentiels.

- **DMZ_01** - Interface avec le Monde Extérieur :

La DMZ_01 offre un niveau de sécurité supplémentaire pour les services accessibles depuis Internet, tels que le WiFi pour les invités, le serveur Web et de messagerie. Elle agit comme un tampon entre l'Internet et le réseau interne, filtrant le trafic pour protéger les données sensibles.

- **DMZ_02** - Protection des Données Externes :

La DMZ_02 est spécialement conçue pour sécuriser l'accès à la base de données externe, avec un pare-feu dédié pour contrôler le trafic entrant et sortant. Cette zone empêche les menaces directes contre le cœur du réseau interne et les données critiques.

- **VLAN WIFI_GUEST** - Connectivité pour les Invités :

Le VLAN WIFI_GUEST est isolé pour fournir un accès Internet aux invités sans compromettre la sécurité du réseau interne. Cela permet à MediTech Belgica d'offrir un service important tout en maintenant un environnement réseau sécurisé.

- **VLAN SERVER_EXTRA et DB_EXTRA** - Redondance et Sécurité :

Les VLANs SERVER_EXTRA et DB_EXTRA sont des mesures proactives pour la redondance et la sécurité. Ces réseaux supplémentaires offrent une flexibilité pour des services étendus et assurent que les systèmes critiques restent opérationnels même en cas de défaillance.

</details>

# Schéma de flux 

<details>

<summary>Voir les différents schémas</summary>

<details>
<summary>ICMP REQUEST</summary>

Explications : 

</details>

<details>
<summary>PORT 22 : SSH</summary>

Explications : 

</details>

<details>
<summary>PORT 53 : DNS</summary>

Explications : 

</details>

<details>
<summary>PORT 67 : DHCP</summary>

Explications : 

</details>

<details>
<summary>PORT 80 : HTTP</summary>

Explications : 

</details>

<details>
<summary>PORT 443 : HTTPS</summary>

Explications : 

</details>

<details>
<summary>PORT 1196 : VPN</summary>

Explications : 

</details>

<details>
<summary>PORT 3306 : DB</summary>

Explications : 

</details>



</details>

# Sécurité à mettre en place 

<details>

<summary>Intranet 01</summary>

### VLAN MÉDECIN



### VLAN SECRÉTAIRE


### SWITCH 

### FIREWALL

</details>

<details>

<summary>Intranet 02</summary>

### ACTIVE DIRECTORY

**Serveur Windows Server 2022**

### WEB SERVER 

* **Redirection vers le protocole HTTPS** : la redirection permanente vers HTTPS garanti la sécurité des données, renforce la confiance des utilisateurs.

* **Certificat SSL/TLS** : Générer un certificats SSL/TLS pour chiffrer les données transitant entre le serveur et les clients. Pour garantir la confidentialité des informations échangées.

### DB 

### FILE SERVER

### SWITCH 

### FIREWALL

</details>

<details>

<summary>DMZ 01</summary>

### WEB SERVER

### FILE SERVER

### WIFI

### SWITCH

### FIREWALL

</details>

<details>

<summary>DMZ 02</summary>

### DB

### SWITCH

### FIREWALL

</details>


# Méthodologie de travail 

<details>
<summary>Cliquez ici</summary>

Étant donné que ce quadri a été très chargé en termes de projets (5) sans parler de la recherche de stage et la préparation de nos TFE, nous avons pris trop de retard dans la réalisation du projet.

Nous avons commencé par réfléchir à toute notre logique en termes de topologie du réseau tous ensemble à l’ephec la semaine qui précède la remise. Ensuite, nous avons configuré le réseau sur la VM dédiée au projet dans gns3 en 1 weekend en tâchant de nous répartir les tâches. 

De plus, comme la vm ne nous permet pas de tous travailler dessus simultanément, une fois les tâches réparties nous avons travaillé dessus à tour de rôle en réunion via teams.

</details>