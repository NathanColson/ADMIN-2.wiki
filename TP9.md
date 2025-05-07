# TP9 :  High Throughput on Woodytoys

Noms des auteurs :  Nathan Colson

Date de réalisation : 07/05/2025


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build`ne convient pas dans le contexte Docker Swarm.
 
Dans un cluster Swarm, les nœuds ne partagent pas le contexte local de construction (le répertoire avec tes Dockerfiles). Donc la directive build: ne fonctionnera pas dans un docker stack deploy. Il faut alors construire une image en local avec build puis la push sur un DockerHub pour ensuite remplacer le build par l'image de DockerHub. 

Attention j'ai aussi du modifié le port du container (8081) pour qu'il ne soit pas le même sur le web (80).

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

![ChatGPT Image 7 mai 2025, 15_44_55](https://github.com/user-attachments/assets/64c47cab-a949-4e20-9d79-4cfb0f954bf0)




## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 
- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 
- Documentez votre campagne de mesure


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 
>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))


# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />