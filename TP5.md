# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services?

VPS de Thomas : Héberge le service web public (Nginx, PHP-FPM, MariaDB).

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web?

Les fichiers de configuration sont stockés dans un dépôt GitHub pour la gestion des versions.

Sur le VPS, les fichiers sont organisés comme suit :

```
/home/user/tps/tp5/
├── docker-compose.yaml
├── nginx.conf
├── html/
│   ├── www/               # Fichiers du site catalogue
│   │   ├── index.html
│   │   ├── catalogue.php
|   |   |── products.php
│   ├── blog/              # Fichiers du site blog
│   │   ├── index.html
├── php/
│   ├── Dockerfile         # Configuration PHP-FPM
```

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec :

## la configuration de base pour le premier site
### 1. nginx.conf
```
events {
}

http {
    server {
        listen 80;
        server_name www.l1-7.ephec-ti.be;
        index index.html index.php;
        root /var/www/html/www;

   }
}
```
### 2. Fichier index.html (dans html/www/) :
```
<!DOCTYPE html>
<html>
<head>
    <title>Welcome to Our Site</title>
</head>
<body>
    <h1>Hello, this is group 7's website!</h1>
</body>
</html>
```

### 3. DockerFile :
```
FROM nginx:latest
COPY nginx.conf /etc/nginx/nginx.conf
COPY ./html /var/www/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 4. Le visuel :

![wwwStatique](https://github.com/user-attachments/assets/4b02890c-717a-493e-aef0-fdba371c99c9)

## le Virtual Hosting

### 1.nginx.conf
```
events {
}

http {
    server {
        listen 80;
        server_name www.l1-7.ephec-ti.be;
        index index.html index.php;
        root /var/www/html/www;

   }
    server {
    listen 80;
    server_name blog.l1-7.ephec-ti.be;
    index index.html index.php;
    root /var/www/html/blog;
   }
}
```
### 2. Fichier index.html (dans html/blog/) :
```
<!DOCTYPE html>
<html>
<head>
    <title>Blog</title>
</head>
<body>
    <h1>Welcome to the Blog!</h1>
</body>
</html>
```

### 3. Le visuel :
![blogVirtualHosting](https://github.com/user-attachments/assets/1035a10d-1e04-4fad-9898-316708d8e028)


## 3. la configuration des logs : 

### 1. Modification de nginx.conf pour personnaliser les logs :

```
http {
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
                                  '"$request" $body_bytes_sent';

    server {
        listen 80;
        server_name www.l1-7.ephec-ti.be;
        index index.html index.php;
        root /var/www/html/www;
        access_log /dev/stdout log_per_virtualhost;

        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    server {
        listen 80;
        server_name blog.l1-7.ephec-ti.be;
        index index.html index.php;
        root /var/www/html/blog;
        access_log /dev/stdout log_per_virtualhost;

        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
}
```
![loggin](https://github.com/user-attachments/assets/57bc5695-b7c5-4529-a115-398ba7f3e037)


Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.

# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu.
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  
