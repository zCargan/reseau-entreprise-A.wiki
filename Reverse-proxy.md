# Installation
1. Installer Nginx ´sudo apt-get install nginx´  
2. Ouvrir le fichier de configuration de Nginx "/etc/nginx/nginx.conf"  
3. Modifier le fichier en y mettant la config si dessous:  
´´´
http {
    server {
        listen 80;
        server_name academox.com;

        location / {
            proxy_pass http://backend-server;
        }
    }
}
´´´