# Fichier named.conf

![image](https://user-images.githubusercontent.com/64147824/217556373-03f56320-8ffc-401a-aaac-44cf220e4bdd.png)

* listen-on-v6 { any };

écoute des ipv6

* listen-on port 53 { any };

écoute sur tous les ports

* allow-recursion {none;};

empeche la recursion car ce n'est pas le résolveur

* recursion no;


# Fichier db.academox

![image](https://user-images.githubusercontent.com/64147824/217583319-08905af1-1267-481f-b28e-a8fb83d1c241.png)

Permet de faire le lien entre les différentes IP et les machines s'y rapportant. Ici par exemple, nous précisons que notre Name Server se trouve sur 193.190.65.83. Vu que nous n'avons qu'une IP publique, toutes les machines auront la même IP publique, c'est à dire la 193.190.65.83.

# resolv.conf

```

# --- BEGIN PVE ---
search academix.com
nameserver 1.1.1.1
nameserver 127.0.0.1
# --- END PVE ---

```

Le fichier /etc/resolv.conf est un fichier texte qui stocke les adresses des serveurs DNS du système.
Chaque ligne du fichier représente un serveur DNS différent.

# Glue Record

![image](https://user-images.githubusercontent.com/64147824/217580937-7db6427f-3409-4c6b-83c2-172459fa35ce.png)

Configuration nécessaire à ajouter au domaine afin de préciser l'adresse du Name Server de notre zone. (193.190.83.65)

# DNSSEC

