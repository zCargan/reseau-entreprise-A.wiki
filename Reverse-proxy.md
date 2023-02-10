# Présentation
Le frontend est héberger sur le reverse proxy qui proxyra toutes les requêtes vers le backend. Pour se faire nous utiliseront nginx qui assurera les deux rôles.
## Installation et configuration reverse proxy et host
1. Installer Nginx ´sudo apt-get install nginx´
2. Importer le frontend sur le server dans `/var/www` avec par exemple git. 
3. Dans `/etc/nginx/sites-enable` rajouter le fichier de configuration nommé "Academox.com" suivant:    

```
upstream backend {
    server 10.0.100.6:5000;
}

server {
    server_tokens off;
    charset utf-8;

    # server_name localhost;
    server_name _;
    server_name academox.com;


    # back-end
    location /api/ {
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://10.0.100.6:5000/;
    }

    # front-end
    location / {
        root   /var/www/academox.com;
        index  index.html;
        try_files $uri $uri/ /index.html;
    }

}


server {
    listen 80 default_server;
    server_name _;
    server_name academox.com;
}
```

## Mise en place de https
Pour pouvoir mettre en place une connexion sécurisé nous allons aller chercher un certificat SSL chez "Let's encrypt" et pour nous facilité la vie nous allons installer certbot qui récupèrera les certificats et changera la configuration nginx à notre place.  
Attention il faut absolument que le site soit joignable de l'extérieur pour que certbot fonctionne.

### Installation certbot
1. Install certbot: `sudo apt-get install cerbot`  
2. Lancer certbot: `sudo certbot --nginx`
3. Choisissez le site que vous souhaitez sécurisé  
![image](https://user-images.githubusercontent.com/62069633/218062077-07e5ed89-f78e-4c0f-92d9-73937327bc1e.png)
4. Voilà vous devriez maintenant avoir votre fichier `/etc/nginx/sites-enable/academox.com` mis à jour:
```
upstream backend {
    server 10.0.100.6:5000;
}

server {
    server_tokens off;
    charset utf-8;

    # server_name localhost;
    server_name _;
    server_name academox.com;


    # back-end
    location /api/ {
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://10.0.100.6:5000/;
    }

    # front-end
    location / {
        root   /var/www/academox.com;
        index  index.html;
        try_files $uri $uri/ /index.html;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/academox.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/academox.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}


server {
    if ($host = academox.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80 default_server;
    server_name _;
    server_name academox.com;
    return 404; # managed by Certbot


}
```
 


