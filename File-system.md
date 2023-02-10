# TrueNAS
Nous avons choisi `TrueNAS` pour la gestionnaire de fichier sur le réseau.
`TrueNAS` permet de créer des serveurs de fichier dans plusieurs protocoles comme appletalk, iSCSI,... nous avons choissi SMB pour le protocole.  
# installation
![image](https://user-images.githubusercontent.com/92374656/217805114-7d4491f9-4626-4977-94c3-c299be277607.png)
L'installation est plus-tôt classique à la différence ou l'adresse de la machine et la gateway doivent être introduite.


![3](https://user-images.githubusercontent.com/64147824/217789015-18482408-893b-4abb-bea7-719027cacbd0.png)

Mettre l'adresse du serveur.

![5](https://user-images.githubusercontent.com/64147824/217789723-860185ab-117b-40a5-9c6d-2382bc7840c6.png)

Mettre la gateway.

![4](https://user-images.githubusercontent.com/64147824/217789392-e7d1e80e-6c23-429f-8c83-2e6f8d3701c3.png)

Nous avons ajouté un second disque virtuel dédié au partage.

![1](https://user-images.githubusercontent.com/64147824/217788881-eeb4b58a-086a-4eda-ad78-d0e533d406fd.png)


![2](https://user-images.githubusercontent.com/64147824/217788958-d92f73f6-fd14-4ff2-8232-d5b434e9c38c.png)

Nous nous sommes connectés à l'interface web à l'interface web pour pouvoir configurer le service.

![6](https://user-images.githubusercontent.com/64147824/217789796-45ab5003-1c93-4b6d-9e9e-d4ad08d5508e.png)

Création d'un pool pour pouvoir utiliser le disk


![7](https://user-images.githubusercontent.com/64147824/217790216-786cc5e2-7a5d-41f4-87b8-f6d69314fd26.png)

Selection du disk et du layout

Pour la création du disk il faut selectionner ADD VDEV

![8](https://user-images.githubusercontent.com/64147824/217790310-ecd2307a-90f1-4646-94f6-3e97a0e1b144.png)


Création partage 

Dans catégorie sharing

selection windows shares (SMB)

Selection du pool précédemment créé 

Activation du service

![9](https://user-images.githubusercontent.com/64147824/217790369-37e0a678-9041-4d09-887d-296dbc4b36dc.png)


![10](https://user-images.githubusercontent.com/64147824/217790429-a7fd8ef6-7d6c-4588-b7cd-661e7c300738.png)



![11](https://user-images.githubusercontent.com/64147824/217790489-52254c8c-fbac-4193-a269-8f1ba50c8a89.png)

Création d’un nouvel utilisateur

Donne la permission de pouvoir lire et écrire dans le Pool créé précédemment

![12](https://user-images.githubusercontent.com/64147824/217790523-d0d4f1f3-045a-4456-9226-e17f5c0368d6.png)

Pour se connecter au serveur, ajouter le dans Windows avec l'explorateur de fichier.

![13](https://user-images.githubusercontent.com/64147824/217790565-358c5a14-6f0c-4fb1-86d0-50e243821003.png)

![14](https://user-images.githubusercontent.com/64147824/217790605-c6d5c4c0-d2e1-4bd3-9545-525b589a8a62.png)

![15](https://user-images.githubusercontent.com/64147824/217790632-91af3388-ed7b-4bc8-9bd8-edd9edd85820.png)

## Ajout du `FS` sur le `DC`
### Paramètres du RDS
![image](https://user-images.githubusercontent.com/92374656/218045120-1be14189-f242-41e9-847e-4cca03e392b4.png)
### RDS01 user profile sur FS directement connecter au 'file' user
![image](https://user-images.githubusercontent.com/92374656/218045663-5387efe2-fcaa-4c26-9e98-3f2e5f230feb.png)



