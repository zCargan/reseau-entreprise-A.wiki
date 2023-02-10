# Pfsense 
1. choisir clavier
2. zpfs n'est pas important
3. il ne faut pas configurer les vlans maintenant
4. aller sur le pfsense
5. se connecter en administrateur sur le pfsense
6. lui mettre une ip (10.0.90.1/24)

# Firewall

## mise en place du side2side ( connection entre les deux firewall )

Premierement il faut créer un tunnel layer 2 entre les 2 firewall

firewall 2

![image](https://user-images.githubusercontent.com/64147824/217884320-f18ecaa4-ed4e-4456-ac90-a4da433dc304.png)

firewall 1

![image](https://user-images.githubusercontent.com/64147824/217884477-b4845d1a-7d79-4876-ad86-399e4f76d4ef.png)

Mise en place du tunnel layer 3 dans le tunnel layer 2








### Firewall externe
1. Accepte seulement les requête de l'extérieur vers la DMZ1 (10.x.100.8, 10.x.100.5, 10.x.100.5, 10.x.100.8)
![image](https://user-images.githubusercontent.com/92374656/217858233-f897a873-3f88-4c55-bd6c-1c179738d542.png)

### Firewall interne
1. N'accepte aucune requête de l'extérieur sauf 10.x.100.6(web) vers 10.x.100.8 (db web)
![image](https://user-images.githubusercontent.com/92374656/217858486-179f26e5-9f29-456a-9c44-8203230843bd.png)

# VPN
## configuration
7. server -> config -> edit -> vpn 10.0.89.0 /24 <br>
8. faire un user dans "system" -> "add user"<br>
9. installer openvpn package system/package manager<br>
10. créer un certificat dans wizard open vpn / add certificat  
cochez tout dans wizard open vpn / firewall rules<br>
11. récupérer clé ssh system /certificate manager<br>

# Sécurité Web


# Injection XSS
Vulnérabilité de sécurité qui permet à un attaquant d'injecter de code malveillant dans une page web visitée par un utilisateur.

Protection Sequelize

# CORS
Méthode utilisée par les navigateurs pour déterminer si une requête HTTP peut être effectuée entre deux domaines différents.
CORS est un mécanisme de sécurité qui permet aux serveurs web de déterminer si une requête provenant d'un autre domaine peut être autorisée ou non.

# Le Cross-Site Request Forgery (CSRF):
C'est une attaque informatique qui vise à forcer un utilisateur à exécuter une action malveillante en imitant une requête légitime d'un utilisateur authentifié.

# Request limiter 
Mécanisme utilisé pour contrôler le nombre de requêtes ou d'actions effectuées sur un système ou une application dans une période.
Il peut être utilisé pour prévenir les défaillances de surcharge, la défense contre les attaques DDoS et pour garantir une utilisation raisonnable des ressources.

# 