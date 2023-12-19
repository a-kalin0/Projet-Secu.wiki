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

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/a2e292fd-9d3d-40bc-a591-f7b235f04839)

Explications : Tout ce qui est requête ping vers 1.1.1.1 ou 8.8.8.8 afin qu'on puisse tester le routage de nos devices.

</details>

<details>
<summary>PORT 22 : SSH</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/e6557818-9f71-4dd9-ac9d-ea1ac59dbb7c)

Explications : Pour le partage de fichiers et une connexion sécurisée, le protocole ssh est une référence dans son milieu.  

</details>

<details>
<summary>PORT 53 : DNS</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/6c5c0c54-3fcf-434b-9bab-0ec3250f70ef)

Explications : Le port 53 (connu pour le service DNS) est une des bases à configurer au niveau des pfsenses. 

</details>

<details>
<summary>PORT 67 : DHCP</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/3593891d-e888-43f5-ae6c-eb7805effa50)

Explications : Attribue dynamiquement des adresses IP aux clients (Médecin et secrétariat).

</details>

<details>
<summary>PORT 80 : HTTP</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/728ed3d3-ce8d-47d9-b775-c0815c389f01)

Explications : Pour accéder aux pages Web de l'intranet et récupérer des informations.

</details>

<details>
<summary>PORT 443 : HTTPS</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/6d04d3ba-4e00-4223-a54a-a0e39fc1b744)

Explications : La même chose que pour le port 80 mais de manière sécurisé sur internet. 

</details>

<details>
<summary>PORT 1196 : VPN</summary>

Explications : Pour le client VPN et la consultation sécurisée des dossiers médicaux

</details>

<details>
<summary>PORT 3306 : DB</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/2131f07c-ebf6-45af-952a-7f32413ca34c)

Explications : Les serveurs webs récupèrent des données grâce à la base de données. 

</details>

<details>
<summary>Tout ce qui sera bloqué</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/2093b9e5-3742-4d3b-9501-25991ac52d74)

Explications : Tout ce qui est requête ping extérieure, etc... sera bloqué

</details>

</details>


# Méthodologie de travail 

<details>
<summary>Cliquez ici</summary>

Étant donné que ce quadri a été très chargé en termes de projets (5) sans parler de la recherche de stage et la préparation de nos TFE, nous avons pris trop de retard dans la réalisation du projet.

Nous avons commencé par réfléchir à toute notre logique en termes de topologie du réseau tous ensemble à l’ephec la semaine qui précède la remise. Ensuite, nous avons configuré le réseau sur la VM dédiée au projet dans gns3 en 1 weekend en tâchant de nous répartir les tâches. 

De plus, comme la vm ne nous permet pas de tous travailler dessus simultanément, une fois les tâches réparties nous avons travaillé dessus à tour de rôle en réunion via teams.

</details>