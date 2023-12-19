# Niveau infrastrcuture

<details>
<summary>Cliquez ici</summary>

### Limite 1 : Intranet-02

Comme vous pouvez le voir sur ce schéma : 

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/46b20bf4-5550-4fa0-b04e-b3c3fc2e5f8d)

* Dans l'intranet-02, notre DB n'est pas séparée de son serveur web interne par un firewall ou une zone. C'est un risque niveau sécurité car si le site web interne tombe, la db tombera d'office (bon, il faudrait déjà que les 2 firewalls précédents tombent certes mais ça reste un risque)
* Nous avons 5 Firewalls, ce coutera cher à l'entreprise et sera plus difficile à maintenir.
* Le grand nombre de Firewall augmentent le nombre de "barrières" à passer, ce qui diminue fort notre débit de connexion internet sur les clients DHCP.
* Si un des Firewalls interne tombe, le VLAN protégé par le FW en question sera vulnérable.
* SI le Firewall connecté à internet tombe, les réseaux internes seront vulnérables.
* Les 2DB et les serveurs web n'ont pas pu être implémentée.
</details>


# Niveau projet 
Nous avons manqué de temps, ce qui nous a empêché de pouvoir terminé l'entièreté du projet.
