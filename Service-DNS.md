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


# resolve.conf

```

# --- BEGIN PVE ---
search academix.com
nameserver 1.1.1.1
nameserver 127.0.0.1
# --- END PVE ---

```

# Glue Record

![image](https://user-images.githubusercontent.com/64147824/217580937-7db6427f-3409-4c6b-83c2-172459fa35ce.png)

