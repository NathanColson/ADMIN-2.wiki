# TP8 :  Docker Swarm & High availability

## 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement.

Tout d'abord, nous avons créé un `Dockerfile` basique avec la configuration suivante:

```Dockerfile
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```

Le fichier `index.html` :

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>WoodyToys Swarm Gang🐝</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

</head>
<body style="text-align:center; font-family:sans-serif;">
    <h1>🔥 Hello from Swarm-ready Web Server 🔥</h1>
    <p>Made with love by the l1-7 hive. Bzzzzzz🐝</p>
</body>
</html>
```

Puis nous avons build l'image avec la commande

```bash
docker build -t goatuser17/woodytoys-web:v1 .
```

Enfin nous avons créer un conteneur avec la commande `docker run --rm --name woodytoys -d -p 8080:80 goatuser17/woodytoys-web:v1`, et constater qu'il est bien accessible sur l'adresse `http://www.l1-7.ephec-ti.be:8080/`.

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp8_screenshots/woodytoys_web.png?raw=true" width="50%">

Une fois le compte docker créé, nous avons utilisé la commande `docker login <username>` et entré le mot de passe, puis nous avons publié l'image sur le Docker Hub avec la commande `docker push goatuser17/woodytoys-web:v1`.

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp8_screenshots/docker_push.png?raw=true" width="50%">

Sur **Docker Hub**:

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp8_screenshots/dockerhub.png?raw=true" width="50%">

Sur une machine en local, on a testé également le bon fonctionnement de l'image:

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp8_screenshots/woodytoys_web_local.png?raw=true" width="50%">

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp8_screenshots/woodytoys_web_local2.png?raw=true" width="50%">

## 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

### Mise en place du Swarm

Sur le VPS principal, qui a **main-manager** pour hostname, nous avons exécuté la commande `docker swarm init`, celle-ci  créé le cluster, initialisé le node comme 'manager' et fourni le token pour les 'workers'.

Suite à cela, nous avons exécuté la commande `docker info` et regardé la partie **Swarm**:

```bash
Swarm: active
  NodeID: 00df17ej56jnwvx2fps2hqpoq
  Is Manager: true
  ClusterID: 2af11tamjbifs48roetsmkvrl
  Managers: 1
  Nodes: 2
  Data Path Port: Y
  Orchestration:
   Task History Retention Limit: 5
```

** Remarque : `Nodes` ici est à 2 car j'ai rajouté mon PC à défaut d'avoir accès à un autre VPS avec la commande `docker swarm join --token <token> <IP_VPS>:X`

Les ports X et Y on été overts sur le VPS principal sur aux commandes `sudo ufw allow Y/tcp` et `sudo ufw allow X/tcp`.

Nous avons ensuite exécuté la commande `docker node ls`:

```bash
ID                            HOSTNAME         STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
asgm2wa3kkhovux4atvtyhng4     docker-desktop   Ready     Active                          27.5.1
00df17ej56jnwvx2fps2hqpoq *   main-manager     Ready     Active         Leader           28.0.2
```

Celle-ci montre les informations clés de tous les noeuds, notamment leur statut, leur disponibilité et leur role.

### Réponses aux questions

- Comment changer le type d'un node?

Pour changer le type d'un d'un node, on utilise `docker node promote node1 nodeN` ou `docker node demote node1 nodeN` pour la gestion rapide des types ou `docker node update --[role, avilability, etc.] node1` pour une gestion plus avancée.

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ?

Celles qui seront le plus utiles à notre avis sont `docker node ls` pour un aperçu rapide des nodes, `docker node ps` pour voir les tâches en cours, `docker node inspect` pour voir les informations sur un node en particulier et `docker node update` pour modifier certains paramètres d'un node.

- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?

- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ?
- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

## 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.

## 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  

### 4.1. Sécurité

### 4.2. Configuration (et secrets)

### 4.3 Woodytoys
