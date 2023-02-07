# Pfsense 
1. choisir clavier
2. zpfs on s'en fout
3. pas configurer les vlans mtn
4. aller sur le pfsense
5. se co admin pfsense
6. lui mettre une ip 10.0.90.1/24

# Firewall
## Instalation





## Règles 
### Firewall externe
1. Accepte seulement les requête de l'extérieur vers la DMZ1 (10.x.100.8, 10.x.100.5, 10.x.100.5, 10.x.100.8)
### Firewall interne
1. N'accepte aucune requête de l'extérieur sauf 10.x.100.6(web) vers 10.x.100.8 (db web)
# VPN
##conf
7. server -> config -> edit -> vpn 10.0.89.0 /24
8. faire un user dans "system" -> "add user"
11. installer openvpn package system/package manager
9. créer un certificat dans wizard open vpn / add certificat  
cochez tout dans wizard open vpn / firewall rules
10. récupérer clé ssh system /certificate manager