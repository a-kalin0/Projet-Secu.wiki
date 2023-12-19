## 1. Choix du VPN

Nous avons pris la décision d'utiliser OpenVPN en tant que VPN pour notre projet. Cela pour plusieurs raisons : 

* **Autorité de Certification (CA) Intégrée** : OpenVPN intègre nativement la possibilité de configurer une Autorité de Certification (CA), renforçant l'authentification des utilisateurs et la gestion des certificats.

* **Gestion des Utilisateurs intégrée** : La capacité d'OpenVPN à gérer les utilisateurs de manière centralisée contribue à renforcer la sécurité de l'accès au VPN.

* **Liste de Révocation de Certificats (CRL)** : Il prend en charge la gestion des listes de révocation de certificats, permettant de révoquer rapidement les certificats compromis, renforçant ainsi la sécurité du système.

Nous utilisons un pare-feu en tant que serveur VPN, car il permet d'assumer les rôles cités ci-dessus.


## 2. Configuration

<details>
<summary> 
Création du CA (Autorité de Certification) avec les paramètres suivant : 

* Type de clé : RSA
* Taille de clé : 4096 bits
* Algorithme : SHA512
* Durée de validité : 365 jours

Et en utilisant le port 1194
</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/9c1ba5a0-f25a-4061-a166-919245c9ae8e)

Donc grâce au CA créer précédemment, on peut créer un certificat pour le serveur et le client qui sont signés par le CA

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/d84601c4-bb1c-48ba-8d50-74e506904a27)

</details>

<details>
<summary>
Création du serveur qui utilise le certificat du serveur
</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/32f2b950-cca9-48cd-98d7-386e23669652)

</details>

<details>
<summary> 
Création d'un utilisateur qui utilise le certificat du client
</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/5ffc218d-0ba7-4f60-bf3a-d330dee7d770)

</details>

<details>
<summary> 
Création du Révocation de Certificats (CRL)
</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/344cc351-bacf-4250-b88c-690d0e607eb2)

</details>

<details>
<summary> 
Installation du package 'openvpn-client-export' pour exporter une config .ovpn
</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/9f6227e9-e8ca-41b1-924c-99d8ee146fe7)

</details>

<details>
<summary>Configuration OpenVPN du client </summary>

```
dev tun
persist-tun
persist-key
data-ciphers AES-256-GCM:AES-128-GCM:CHACHA20-POLY1305:AES-256-CBC
data-ciphers-fallback AES-256-CBC
auth SHA512
tls-client
client
resolv-retry infinite
remote 192.168.122.81 1194 udp4
nobind
verify-x509-name "VPN Server Certificate" name
auth-user-pass
remote-cert-tls server
explicit-exit-notify

<ca>
-----BEGIN CERTIFICATE-----
MIIFMzCCAxugAwIBAgIIeUbN3iqsXL4wDQYJKoZIhvcNAQENBQAwFjEUMBIGA1UE
AxMLaW50ZXJuYWwtY2EwHhcNMjMxMjE3MjM0NDQ3WhcNMzMxMjE0MjM0NDQ3WjAW
MRQwEgYDVQQDEwtpbnRlcm5hbC1jYTCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCC
AgoCggIBAK92I+Jaa4kiP10PUjWpmd0SLAbwOxP0AMLFdiOTZHgEIu6yd7oIca3k
2lxv17J4EdxLDXUpJXBZq+FqNQ2yFbm2PWptFVNpIXQET7EpVQTAEagIrj/7/ZQY
/UkSmbVYfaXFu6Zvw9Ck4y6BuxBgMr4Ummt0ecvnUfscFaoLNHd/XmttJTpsh5sj
G9Ekimh/k6Ww+VMmsb6riAeWVaqDTrVOUZAYxCSfWFsy4HwaXhlHywU3sAPUtwTW
0Hnikg+NdtNxprhlOm3BH2eaUhCO7aNxnV1Buwr78a4EsXrAkKulOW9oW0anYg2O
1D8U/eZkrTCAuVa9DRMCZpgnnncpUEStYiIWwbQJbkkvihLXvaw/zJ3/B2NIZdY5
mM/EmADzi853kf1zp6bUxD7X8sbSAFY8g3DHd9KbRyNOViS6+vrQXpVAIE3WyzJO
dNlDn8CEWKLjncBJZ7d0ERGXLkcBTATy/gewbog1Q+xIXfDjewBTUQK0HMm/yn9M
gCjBLd0xLdrDwOHJPJ9OUqMYmvlIf3DoR1UIfJrD9nGaX1ptByoJff0F3Cxuu8Cs
KJd38BZ2ldno+oYmYq+VXgTqkEbrFaxWGe1Oe87aJJLcfvI/aBpNalaEkRzGzegX
GprT8bIiifUt4ajhZLd6DcgVflcQP/9VyeT5M4aJILNMSo5GUvGNAgMBAAGjgYQw
gYEwHQYDVR0OBBYEFP0TYgYEWvUMBi7W5kmDi+ZU4CFOMEUGA1UdIwQ+MDyAFP0T
YgYEWvUMBi7W5kmDi+ZU4CFOoRqkGDAWMRQwEgYDVQQDEwtpbnRlcm5hbC1jYYII
eUbN3iqsXL4wDAYDVR0TBAUwAwEB/zALBgNVHQ8EBAMCAQYwDQYJKoZIhvcNAQEN
BQADggIBAKfXUIzPKiYbMhchUKJ36x5PoqQn6sjfBgZMR0qMgT1p1Uq/dydc964y
Wfl7x/e3DLWuAwxtF9pdnIPgf8Emd45O6SOC/EunOdacl05jnb2l74+FtHITtSZa
i8j79cYgg7OyooK0LDSzcIyLyW1GJMxlKyfHcUNqhcloKb7MSfo1mEN9Xc95mvR1
K7eYxjzfXUxNjShAajwZC0MqlFKSiXb1T+zEomxupQ/BzOj+FNQ5WfifGIqJPPkP
8QgcGUqGahsY4FLproCw5SniI1RAJTMTt2ZXtmq4IWZf8LQNRxexKHle0YTJO+e+
W0wyvAWlrFle795U16+F5Q7FOise0OGzDXutQWR/Oh//rJiKVyUAh4O+dc7VwpkE
G144UZJMh/CJ6TRDTB1Q16TyNgBlEcagoYILZ9CkdXEwQGjnrKnezpBHqVMaizwR
nFdcOHlU9L/+1AwtzGTsc34iuQvcoZHpz0445UnvbPtUm4L6RjZ+Sjs9ig0nwopg
37YgMDjG1bayVQbI6f0i+x49jdjAgosZ18E7CKnbjW/sQR0gOKunWyERsJc1NKCz
vzsJbkzLLH90R9r4Wu5OAB7hs1M2ALN22/D1Hhc8htiXRfZGnO+yyKekeeZvSUcG
RpezucLwvasnvvYQxBRF6k5ZtYZYyOzX1OEmxysU2zFinO9RM6rr
-----END CERTIFICATE-----
</ca>
<cert>
-----BEGIN CERTIFICATE-----
MIIFnTCCA4WgAwIBAgIBAzANBgkqhkiG9w0BAQ0FADAWMRQwEgYDVQQDEwtpbnRl
cm5hbC1jYTAeFw0yMzEyMTcyMzQ4NTBaFw0yNDEyMTYyMzQ4NTBaMCAxHjAcBgNV
BAMUFW1lZGVjaW4wMV9jZXJ0aWZpY2F0ZTCCAiIwDQYJKoZIhvcNAQEBBQADggIP
ADCCAgoCggIBAK7HWWBnH5sdgOW+XkByiiU6acDcDxr7/JnJTaZ72uGKOjdeX7Ks
EBcVuqpcuu+rr0Bc+OheC2t2rgRO2cY4GewH9A9Nw7mu7/bPgwfQ4vI4HSKHFrec
H3uzSCtYEomQP9wz84U6suFlnAh124XVTt1cwu6oNz+LNytaZt1frQLBJfz/JCox
h9qvPzxatjIJPuk3PH6/B+9EaEL2/by9dndrvotiawDrqW6rxAdWZGqkyjE+4np/
RKGN0GAuaU5Pd5KpsQuXH9dfvuMX+BREeXbEhg5s/3c89O1nvShkRQohl4hm/JMM
B6sA2KuL+fCk6xSvAqiPcWRSL2aCOCGibKhGe8IRPmkvlcSBqmiVx5gpkpcE2TQR
07nNj3lMfXMwxFh9UGE4MR2cQqIrjpwLDyqj78kKAi24uFjeMMHEfBuOzTWb1J5l
dxcCikrYLgOV0zB1H4Sxadn99UIp+6fSq9RgbxnEIkBfr3iWOCQgir9J+8nN1A19
lx6meMYTKCsmEBEaAQQrIXud08Yo9GGze+aD09AUXwcxGTboOpMn+yG6gogA1pSy
OLY9Tg1fgcjhCAvi54PmcBbZN3108imWTfoDxP+Rpd16sYiQ2Eebk5aOfknQ7TA7
4dfeARQFeT4V5PvitxQL3frAC5+It1poG0X8rLaSmiTJIz9JVUQ8hKtnAgMBAAGj
geswgegwCQYDVR0TBAIwADALBgNVHQ8EBAMCBeAwMQYJYIZIAYb4QgENBCQWIk9w
ZW5TU0wgR2VuZXJhdGVkIFVzZXIgQ2VydGlmaWNhdGUwHQYDVR0OBBYEFNbv/Z08
UdvaYRSUPcmdKgHrXD2LMEUGA1UdIwQ+MDyAFP0TYgYEWvUMBi7W5kmDi+ZU4CFO
oRqkGDAWMRQwEgYDVQQDEwtpbnRlcm5hbC1jYYIIeUbN3iqsXL4wEwYDVR0lBAww
CgYIKwYBBQUHAwIwIAYDVR0RBBkwF4IVbWVkZWNpbjAxX2NlcnRpZmljYXRlMA0G
CSqGSIb3DQEBDQUAA4ICAQBone0Zfhq6ogLavstoJbQn1fYhkxziAgBvzxQuilr0
M+8vCSr3dMqxnSEp2s0/LgqNoMU+t9EqOlRayBwJh9u/cSuqi4/5EwXraCJS2ohU
yg4L3p6EXuNrdTCDtg7NOAGCY7s4FbciOS92GWilMzJ+aKRNhiljK7notmIG9HDk
LZYJ+9f2GgkevYk/SCVJj7VkUls/FG9VVEMBF7FGRuV28XlhLAdeIQlCOu6ZzIrt
9WMajRAeM/eE+U4qxxwwR3I5k52E5rS+Sw+9uzdbMJ2yA/yhy6bMKa+WF9WhtZii
XKZFb1dLrlhaAaCdFHHDzfn3Q3Kkrf2k0rFuaUTgJ5Lhr3BiHLvrR8hC38SGSa0I
SP7sDnc6cb2AXizA7LI6To+zBpVgW+LXtH3838dPjN4nCZVMy/Tad4RAB9dvQW5f
ShWJlntpE/Zcd9Eqiap6JQDHe2hwPDjwXfq8oLjtjIxDgqJpp2RpBTElZaUtG2r0
SwWiFSlwKzWdrPNVwJXjRfMsC0tytnkY0rC9CpuSvBCfavO58zI/C9ofT3sZGX1K
YKim5us0+ls36wRApcXUCxA9UQGRuzKQHztbpih7s59v4Q4T3dSCC7HjJ7TLgZoa
mfZYD8mfNASljAueQDOeXSAuzRzHkI7g3RVsk/fWwIgteyYL0it46WkbpZC+XYTz
3Q==
-----END CERTIFICATE-----
</cert>
<key>
-----BEGIN PRIVATE KEY-----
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
URxzRY0QIunABcXxnF8JqfI4xZ6X
-----END PRIVATE KEY-----
</key>
key-direction 1
<tls-auth>
#
# 2048 bit OpenVPN static key
#
-----BEGIN OpenVPN Static key V1-----
6abe067d19c0b630fde7a4e95bd8134a
523bb5d1d3cedd0c529d8bd3c6b8f67d
2e826facd4294d9fc5ac1734d4cb23cd
8fd1ade1c5feeed21c916b644a12361a
3a89c05e135b1479a96740c8fe0b1b9b
4e50e2ac55aa397efda61b08e3f5c0e1
9b3c60b05067e65adfd396a8261f90bf
402b66d58e0f997d47b30354e4fe1aad
70160222c206743fa17a99d5b96b9384
a1babc28d28e0916421eff0893e1aede
c77ba85c51956fcaf885a56b5ea8b801
5da5f6e0d3c0739ca8fe336b9cb6e6d4
f7fd414dbe7399b4c7fb636b2fa88f7a
b4c64e695b6d9bb0a61d71f3d4fb8d21
9299dae67f521989d895ce6dce7ea36f
e1c164915a72ac607e2bc6e0d5ed9561
-----END OpenVPN Static key V1-----
</tls-auth>
```
</details>

## 3. Vérification du VPN

Commande pour se connecter au VPN depuis le client :  

```
openvpn --config /home/openvpn/config.ovpn
```

Sur le pfsense, on peut voir qu'il y a bien un utilisateur qui est connecter sur le VPN
![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/0dfbff98-1454-4744-a80d-2a9159ce6364)
