
# Introduction

Le but est de créer un Domain Contrôler (DC) sur le site en France et d'y installer un Active Directory (AD). Nous avons installé un Windows server et nous avons mis en place plusieurs fonctionnalités sur ce DC : AD, DNS...

Nous avons installé un autre windows server sur le site au Canada et nous avons activé la réplication entre les deux AD, ainsi toute modification sur un AD (par exemple l'ajout d'un utilisateur) sera automatiquement répliquée sur l'autre AD. 


# Installation d'un Domain contrôler sur un Windows Server

## Installation de la machine Windows server

On va installer notre AD sur une machine virtuelle Windows Server 2022. Pour cela : 

1) Créer une nouvelle machine virtuelle sur notre Proxmox. 
2) Indiquer comme :
 - Famille d'OS invité : Windows
 - Version de l'OS : Microsoft Windows Server 2022 (64 bits)
3) Au suivant panel, sélectionner le datastore .
4) Sélectionner ensuite le fichier .iso "SERVER_EVAL_x64FRE_en-us.iso".
5) Mettre comme paramètres de matériel virtuel : 2 CPU, 2Go de Mémoire et 60 Go de stockage.

Démarrez ensuite l'installation.

6) Sélectionnez l'OS Windows server 2022 standard avec "Desktop experience". Desktop experiencee nous permets d'avoir une interface graphique pour configurer notre machine.

![Capture d'écran_20221109_133810](https://user-images.githubusercontent.com/92374656/200833432-a535706a-cf41-4a3e-b78e-d28500638e55.png)

7) Lisez et acceptez les conditions d'utilisations. Choisissez "Upgrade" et sélectionnez l'emplacement d'installation de l'OS.
8) Après avoir attendu le temps d'installation, fournissez un mot de passe pour le compte administrateur de la machine.

<details>
<summary>  <h1>📷</h1> </summary>
<br>


![Capture d'écran_20221109_134814](https://user-images.githubusercontent.com/92374656/200834520-b77ee612-bab8-4e13-93b9-6e76637684dd.png)  

![Capture d'écran_20221109_132900](https://user-images.githubusercontent.com/92374656/200833413-5a53f966-b527-4373-8fe3-5d2897cf98de.png)   
**ATTENTION:**  Dans la capture c'est noté "WinClient" mais le nom est "DC-13". Ceci est une faute de notre part.  

  
![Capture d'écran_20221109_133022](https://user-images.githubusercontent.com/92374656/200833416-f30e2368-0f15-4990-b7df-3d18c6da9b2c.png)  

![Capture d'écran_20221109_133435](https://user-images.githubusercontent.com/92374656/200833417-56ad97a7-d507-4551-be21-7c36ec99181f.png)  

![Capture d'écran_20221109_133539](https://user-images.githubusercontent.com/92374656/200833419-6194a75d-bf85-4376-8ca8-37a4a17a3043.png)  

![Capture d'écran_20221109_133547](https://user-images.githubusercontent.com/92374656/200833421-eb56c203-317e-40a4-be88-f77031af5d98.png)  
  
![Capture d'écran_20221109_133615](https://user-images.githubusercontent.com/92374656/200833422-a0ecd260-5019-453e-b7dd-6aab5ee41592.png)  
  
![Capture d'écran_20221109_133658](https://user-images.githubusercontent.com/92374656/200833427-3c9bab87-f246-458c-b769-ff1eecf35cf6.png)  

![Capture d'écran_20221109_133704](https://user-images.githubusercontent.com/92374656/200833429-efa43371-e93c-4bd5-9334-f2924b147840.png)  

![Capture d'écran_20221109_133718](https://user-images.githubusercontent.com/92374656/200833430-72a6f455-ef5c-409a-a3af-c8e12278ad3f.png)  
  
![Capture d'écran_20221109_133832](https://user-images.githubusercontent.com/92374656/200833435-4901500b-c3fd-4142-b243-33820fc8462f.png)

![Capture d'écran_20221109_133844](https://user-images.githubusercontent.com/92374656/200833438-069d3ac4-09b8-4673-ad7f-d0cb8e4d57ab.png)  
 
![Capture d'écran_20221109_133902](https://user-images.githubusercontent.com/92374656/200833441-1cf8f8b5-00f3-4c26-b138-053355e1138d.png)  

![Capture d'écran_20221109_133913](https://user-images.githubusercontent.com/92374656/200833443-05bd1935-e3ff-42a2-b55f-9f63e3da7f24.png)  
  
![Capture d'écran_20221109_133920](https://user-images.githubusercontent.com/92374656/200833444-f0687ef2-3463-497a-90f0-53a535355d39.png)  

![Capture d'écran_20221109_133926](https://user-images.githubusercontent.com/92374656/200833446-41f50254-6b05-4387-9dab-c1aac89480b2.png)   

![Capture d'écran_20221109_135207](https://user-images.githubusercontent.com/92374656/200845995-5a51e272-dd9c-4740-aa99-e2f7acf5e411.png)  

![Capture d'écran_20221109_135322](https://user-images.githubusercontent.com/92374656/200845997-70cd655f-58a0-46c6-a878-17351e476e55.png)

![Capture d'écran_20221109_135654](https://user-images.githubusercontent.com/92374656/200846001-d44fd2de-67fe-4711-a6c9-c69ce4f46241.png) 

</details> 


## Configuration de la machine Windows server

Une fois l'installation terminée nous devons : 
- Changer le nom de la machine
- Modifier la date et l'heure
- Configurer l'adresse IPv4, la passerelle par défaut et le serveur DNS

# Configuration du Domain Controller sur Windows Server 



Après l'installation du serveur Windows, nous devons configurer le contrôleur de domaine.

Pour ce faire, depuis l'application "Server Manager", cliquez sur "Manage" > "Add Roles And Features".

![image](https://user-images.githubusercontent.com/71373221/204136610-d918ec4c-a12b-4d66-a609-07ce5fe89af7.png)

Dans notre cas, sélectionnez la première option car nous voulons un "Domain Controller".

![image](https://user-images.githubusercontent.com/71373221/204136676-0ae88007-d07f-404b-bbe8-f2567eb4bafb.png)

Dans les serveurs rôles, choisissez DNS Server car un DC est toujours un DNS et cliquez sur suivant.

![image](https://user-images.githubusercontent.com/71373221/204136692-acb078b6-d1e5-47ce-a5da-7b09bb455d6e.png)

Une fenêtre va s'ouvrir, cochez la case qui inclue les outils de management, ceux-ci nous permettront de plus facilement gérer le serveur DNS. Cliquez sur "Add Features". 

![image](https://user-images.githubusercontent.com/71373221/204136707-b91cce7e-f0e4-4b17-ac68-8ee08a985ef5.png)

Cochez la case "Active Directory Domain Services", c'est celle-ci qui va nous permettre de mettre en place l'Active Directory.

![image](https://user-images.githubusercontent.com/71373221/204136712-0d8e2e31-0aaf-446b-9bcf-42c19d8cf432.png)

Une fenêtre va s'ouvrir, cochez la case qui inclue les outils de management, celle-ci nous permettra de plus facilement géré le serveur d'Active Directory. Cliquez sur "Add Features". 

![image](https://user-images.githubusercontent.com/71373221/204136723-1a6d8563-a052-46d9-b4b1-aa6b778cc1f2.png)

Cochez la case "DHCP Server", celle-ci va de paire avec le DNS dans la mise en place de notre DC.

![image](https://user-images.githubusercontent.com/71373221/204136736-7076a015-88fd-4e5f-915b-df70e7cbd55c.png)

Dans "File and Storage Services" > "File and iSCSI Services", cochez "DFS Namespaces" et "DFS Replication". 

**DFS Namespaces** va nous permettre de regrouper des fichiers partager sur plusieurs machines sous le même nom de domaine.

**DFS Replication** va nous permettre de répliquer les dossiers d'un serveur sur plusieurs serveurs et domaines. 

![image](https://user-images.githubusercontent.com/71373221/204136749-9ec639ae-cf05-402b-a326-7328e351aed2.png)

Cliquez sur "Next" et, cette fois-ci, nous allons pouvoir installer tout ce que nous avons coché.

![image](https://user-images.githubusercontent.com/71373221/204136753-ed32585f-9216-4fe3-a924-e87eecab6077.png)

Pour promouvoir le serveur en tant que **domain controller**, cliquez sur le drapeaux jaunes et sur "Promote server to domain controller".

![image](https://user-images.githubusercontent.com/71373221/204136764-1d3ab927-5d47-409b-8df7-73c4a6994a9d.png)

Nous allons à présent ajouter une forêt en lui donnant le nom de domaine principale 

Après avoir cliqué plusieurs fois sur "Next", cliquez sur "Install".

![image](https://user-images.githubusercontent.com/71373221/204136813-41b51d64-68a0-46d9-88e2-ae448e229dc1.png)

Redémarrez le serveur.

# Gestion de l'AD avec la console ADUC

 Gestion de l'AD, ajout des nouvelles OU (utilisateurs, groupes, ordinateurs)

![image](https://user-images.githubusercontent.com/71373221/204136841-36670706-64d1-46df-b202-18fdecfade2f.png)

Ajoutez ces trois "Organizational Unit" : 

* **Utilisateurs**

* **groupes**

* **ordinateurs**

Pour ce faire, faites un clic droit sur le domaine > **New** > **Organizational Unit**.

![image](https://user-images.githubusercontent.com/71373221/204136857-bf204572-a307-4e7a-89cc-11d7702d6f61.png)


![image](https://user-images.githubusercontent.com/71373221/204136869-66994b97-0a48-4379-9a4b-06cad60aa931.png)


![image](https://user-images.githubusercontent.com/71373221/204136875-a0b685c3-e02a-4aa1-b8a8-f0dbd961f60e.png)



![image](https://user-images.githubusercontent.com/71373221/204136882-8162295a-266e-43d1-8c0a-5a69b6b4642d.png)

Création d'un utilisateur dans l'OU, pour ce faire, dans votre domaine, faites un clic droit sur l'organisation **utilisateurs** > **New** > **User**.

![image](https://user-images.githubusercontent.com/71373221/204136886-f57b2670-117f-4672-a705-a31471aae8d6.png)

Entrez les données de l'utilisateur puis "Next".

![image](https://user-images.githubusercontent.com/71373221/204136894-8fcb310b-244f-49a2-ace5-f28f5adaa1d2.png)

Création d'un groupe dans l'OU, pour ce faire, dans votre domaine, faites un clic droit sur l'organisation **groupes** > **New** > **Group**.

![image](https://user-images.githubusercontent.com/71373221/204136904-53df71ae-8a2c-435c-961c-69ac6f818678.png)

Entrez les données du groupes puis "Ok".

![image](https://user-images.githubusercontent.com/71373221/204136910-681c4d0f-9ea1-47f3-8870-6701af928557.png)

Ajout de notre utilisateur dans le groupe.

Pour ce faire rendez-vous dans le groupe utilisateur puis selectionnez l'utilisateur et faite un clic droit > **Add to a group**.

![image](https://user-images.githubusercontent.com/71373221/204136917-330c8676-eb33-4cc5-b829-87560dcc2e2f.png)

Sélectionnez le groupe > **Ok**

![image](https://user-images.githubusercontent.com/71373221/204136938-bd267111-8aa1-4ba1-88d2-61742e581c0a.png)


![image](https://user-images.githubusercontent.com/71373221/204136949-737f0a5f-0c76-417d-9a46-63d83d8e464a.png)
  
## Changez le règlement des mots de passe sur l'AD
Ceci peut servir pour dire, par exemple, que l'utilisateur doit changer de mot de passe tout les x jours etc...  
Pour ce faire, allez dans l'onglet de recherche et rechercher **gpmc.msc**.  
![image](https://user-images.githubusercontent.com/93135833/205446870-a6b0ff51-a30e-451b-bc1b-0f94dd5caf6d.png)  
Allez ensuite dans l'option **Group Policy Management > Forest: l1-3.lab  > Domains > l1-3.lab > Default Domain Policy** et faites un clic droit pour sélectionner **Edit**:  
![image](https://user-images.githubusercontent.com/93135833/205447768-27e2b536-8875-4f58-8827-ac45ef715d55.png)  
![image](https://user-images.githubusercontent.com/93135833/205447667-bdfa2152-3837-4ab7-a911-7bab04c7c1f2.png)  
Allez ensuite dans **Policies > Windows Settings > Security Settings > Password Policy**.
![image](https://user-images.githubusercontent.com/93135833/205447809-d4bcdd07-121c-4af7-aabe-f44dc9ad8818.png)  
Depuis cet onglet, changez l'option que vous voulez en fonction de vos besoins.  

## RDP
RDP (Remote Desktop Protocol) va vous permettre de vous connectez depuis votre ordinateur (connecté avec un VPN) à l'ordinateur distant.  
Quand nous sommes sur le **Serveur Manager** (sur l'AD), nous pouvons voir que le Remote Desktop est en **Disabled**. Pour l'activez, cliquez sur **Disabled**.  
![image](https://user-images.githubusercontent.com/93135833/205447990-aea912e1-937f-456a-9812-19f9e8f3a1cf.png)  
![image](https://user-images.githubusercontent.com/93135833/205448022-3df7b16c-ba26-4445-8b2e-cef451f67db2.png)  
Cela vous ouvre une nouvelle fenêtre. Allez dans l'onglet **Remote**. Vous pouvez voir que de base, il est inscrit **Don't allow remote connections to this computer**. Cliquez sur **Allow remote connections to this computer** pour activer RDP.  
![image](https://user-images.githubusercontent.com/93135833/205448032-bb0987da-4b15-4cfe-ba2e-672540f8ab86.png)  
![image](https://user-images.githubusercontent.com/93135833/205448040-04626756-e32c-4dfe-ad77-a15a7fd8fc27.png)  
Par défaut, juste le compte **Administrator** a la possibilité de se connecter en RDP. Pour autoriser un autre compte, cliquez sur **Select Users**. Cliquez sur **Add**.  
![image](https://user-images.githubusercontent.com/93135833/205448122-0b89c3e3-af98-46b9-931e-6b5fd800bdad.png)  
Entrez le nom de l'utilisateur (vous pouvez appuyez sur **Check Names** pour vérifier qu'il est bien reconnu dans l'AD. Une fois cela fini, appuyez sur **OK**.  
![image](https://user-images.githubusercontent.com/93135833/205451571-b0d4daaa-ee00-4564-8204-1ad8a7805c9a.png)  
![image](https://user-images.githubusercontent.com/93135833/205451588-db801c80-a0d2-4268-b6cb-ee884118fcce.png)  
