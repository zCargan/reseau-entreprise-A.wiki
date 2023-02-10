# LibreNMS
Pour le monitoring avec `SNMP`pour sa simplicité et ça facilité à mettre en place.

# Insatallation

Nous avons utiliser l'image `docker` et télécharger les fichiers requis avec cette commande wget:
```
wget https://github.com/librenms/docker/archive/refs/heads/master.zip
``` 
Nous avons créer un dossier librenms dans lequel nous allons placer les fichiers de LibreNMS:  
```  
mkdir librenms  
cd librenms  
``` 
Ensuite, nous allons télécharger les fichiers de configuration docker et le décompresser:  
```  
wget https://github.com/librenms/docker/archive/refs/heads/master.zip  
unzip master.zip  
``` 
![Capture d’écran du 2023-01-07 12-50-31](https://user-images.githubusercontent.com/92374656/211150873-7e5c4a22-6e1d-4953-9e2b-bd1d6e39f9a3.png)  
Nous pouvons donc voir que nous avons bien les bons fichiers: 
```  
cd ./docker-master/examples/compose  
ls -a  
``` 
![Capture d’écran du 2023-01-07 12-55-17](https://user-images.githubusercontent.com/92374656/211150885-55d6162d-feef-4949-b05d-9210eb86780b.png)  
**ATTENTION:** n'oubliez pas de changer le mot de passe de MYSQL dans le `.env`.  
![Capture d’écran du 2023-01-07 13-37-51](https://user-images.githubusercontent.com/92374656/211151038-278dee1a-18e4-49a6-9d26-34c8af4a3e87.png)  
**ATTENTION:** nous avons eu un problème. La version de Docker que nous utilisons n'était pas la même version que celle attendue par LibreNMS. Nous avons  dû donc adapter certaines choses.  
![Capture d’écran du 2023-01-07 13-01-04](https://user-images.githubusercontent.com/92374656/211150896-c656f506-e842-4d7e-9f29-5b4e43dffa40.png)  
Tout d'abord, nous avons dû exporter le nom du projet:   
```  
export COMPOSE_PROJECT_NAME=librenms  
``` 
![Capture d’écran du 2023-01-07 13-31-54](https://user-images.githubusercontent.com/92374656/211150918-7f741916-4f3e-43c7-8c78-1fb16f0ddb6e.png)  
Nous avons dû renommer le dossier dans lequel ce trouve le docker-compose:  
```  
mv compose librenms  
```   
![Capture d’écran du 2023-01-07 13-32-57](https://user-images.githubusercontent.com/92374656/211150922-41199dba-ad19-4de5-95d1-2052a9c88822.png)  
Nous avons dû enlever la première ligne du `docker-compose.yml` qui était `name: librenms` :  
![Capture d’écran du 2023-01-07 13-33-27](https://user-images.githubusercontent.com/92374656/211150925-c13937b3-d0ec-42e2-836d-bd3abed315f3.png)  
Finalement, nous avons lancé le Docker:  
``` 
docker-compose up -d  
``` 
![Capture d’écran du 2023-01-07 13-33-49](https://user-images.githubusercontent.com/92374656/211150928-5fe3d887-523d-4b8a-9062-d7c09e6bd32f.png)  
Une fois tout ceci fait, nous allons sur l'interface web de la machine (http://10.128.3.21:8000/). Contrairement à la façon de le faire à la main, ici, nous devons juste configurer l'utilisateur.  
![Capture d’écran du 2023-01-07 13-24-31](https://user-images.githubusercontent.com/92374656/211150934-5e2d2a78-acb6-40e7-9e07-6353ecc58609.png)  

## Installer SNMP sur les machines
### Serveur Ubuntu
installer le service SNMP : 
```
apt install snmpd
```

Éditer le fichier `/etc/snmp/snmpd.conf` et y mettre : 

```
agentAddress udp:161,udp6:[::1]:161
```

et changer la `community string` référencer à côté du `rocommunity`.

Enfin, redémarrer le service avec : 

```
service snmpd restart
```

### Switch/router Cisco
En mode de `config` nous avons entré la commande 
```
snmp-server community *comunity string* RO
```
RO sert à mettre en `Read Only`
 



## Ajouter une machine à monitorer

Pour ce faire, sur l'interface de LibreNMS, aller dans devices -> add device


![image](https://user-images.githubusercontent.com/92374656/218030957-dddcc6c4-5970-4e0c-93ad-f5146c7d090d.png)


Compléter champs `ip`, `port` et `community`. 


![image](https://user-images.githubusercontent.com/92374656/218032969-d97bdb63-b006-451b-bc65-1b001a4e4284.png)

Les machines sont à présent disponibles sûr dans le menu `Device` de LibreNMS. 

![image](https://user-images.githubusercontent.com/92374656/218037584-0500e262-0ed3-4073-932a-003649859876.png)
