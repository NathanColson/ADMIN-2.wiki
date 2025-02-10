
Noms des auteurs :  Nathan Colson
Date de réalisation : 10/02/2025


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

En exécutant la commande, Docker a d'abord vérifier si je possédais déjà l'image qui allait permettre de créer le container hello-world. Puisque je ne l'avais pas, il l'a téléchargé et a lancer un container hello-world, qui nous explique les bases de Docker.  

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 27374735499c
2. Quel est son nom ? flamboyant_archimedes
3. Quel est son état ? Exited (0) 5 minutes ago
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  hello-world, il provient d'une librairie d'image pour créer des containers
5. Quelle commande le container a-t-il exécuté? le container a lancé un ls -a pour avoir des informations sur lui même
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? Oui je peux retrouver les mêmes informations qu'en ligne de commandes

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? On a des informations sur l'image qui permet de créer plusieurs containers les mêmes, ici le hello-world
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique. C'est exactement les mêmes informations 
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! La commande c'est docker rmi <nomDeImage> et avant il faut bien supprimer les containers de ses images docker rm <nomContainer>

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? Permet de créer un container interactif avec un terminal
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? Ici bash qui ouvre un terminal
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? On a bash avec un PID 1 et ps aux avec un PID 2
4. Avec quel utilisateur êtes-vous loggé? A Root
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 192.168.65.7, Oui il a accès a internet

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 172.17.0.2
2.  Votre container a-t'il des **ports** ouverts?  Non


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. On a donc dit au container qui est sur le port 80 de ce mettre sur notre port 80 avec la commande -p80:80

![Capture d’écran 2025-02-03 162611](https://github.com/user-attachments/assets/68dea0cc-2a44-4f7b-a575-075735f562d8)

![Capture d’écran 2025-02-03 162759](https://github.com/user-attachments/assets/64809433-78ed-4dd8-8bea-063f4c3ef29a)

![Capture d’écran 2025-02-03 162826](https://github.com/user-attachments/assets/cd6cd84d-cdfb-41fc-a6dc-eaa980217dc7)

## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python