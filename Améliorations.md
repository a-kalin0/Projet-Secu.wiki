# Améliorations
* Nous avons trop de Firewalls: nous aurions pu en mettre un au centre à la place du SL3 et mettre des switch à la place des FW à l'entrée des VLAN. Cela aurait posé un problème niveau redondance car s'il tombait, tous les réseau interne serait vulné rable.
Le grand nombre de FW nous oblige à dupliquer chaque règle sur 2 FW, ce qui complique la maintenance.
* Nous aurions pu implémenter les services manquants.