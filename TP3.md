# TP3 : Sécurisation des VPS

Noms des auteurs :  Nathan Colson
Date de réalisation : 21/02/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation  <br>
Commande : ```$ sudo apt update && sudo apt upgrade``` <br>
Validation :
Le système a été mis à jour sans erreur. Les paquets sont à jour, comme confirmé par la commande apt list --upgradable.


- [ ] Modifier le port d'écoute SSH par défaut. (Fait) <br>
Il faut désormais explicitement indiquer le numéro de port lorsque l'on fait appel à la commande SSH. Admettons que l'on ait pris le port 44444, la commande de connexion sera ```$ ssh user@vps.ovh:44444```. <br>
- [ ] Créer un utilisateur avec des droits restreints (Fait) <br>
Utiliser la commande ```$ users``` pour lister tous les utilisateurs sur le système. Pour s'assurer que ce nouvel utilisateur ait des droits limités, on peut tenter de faire une commande ```$ sudo apt update```. Étant donné que ce nouvel utilisateur a des privilèges limités, il ne pourra pas exécuter cette commande car elle exige des permissions d'administrateur. <br>
- [ ] Désactiver l'accès SSH de l'utilisateur ```root``` (Fait) <br>
Tenter de se connecter au VPS par la commande ```$ ssh root@vps.ovh``` ne fonctionnera pas. <br>
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) (Fait) <br>
Utiliser la commande ```sudo ufw status``` pour vérifier l'état du pare-feu. <br>
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) (Normalement fait mais pas sur)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  

Fait.

D'abord, générer une clé sur "notre" machine :
```$ pwd``` → Vérifier que le résultat soit bien "/home/<utilisateur>".
```$ mkdir .ssh``` → Création du répertoire SSH.
```$ cd .ssh``` → Déplacement dans ce répertoire SSH.
```$ ssh-keygen``` → Création d'un clé. Il sera demandé de lui assigner un nom et une passphrase facultative.
```$ ssh-copy-id user@vps.ovh:44444``` → Upload de cette clé vers le VPS. Il faudra s'authentifier par mot de passe.

## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 
mkdir ~/mon-site-web
cd ~/mon-site-web
nano index.html
nano Dockerfile
docker build -t mon-site-web .
docker run -d -p 80:80 --name mon-site-web mon-site-web

Sur le VPS vps-f7e6d9fb.vps.ovh.net

[Lien du site](http://vps-f7e6d9fb.vps.ovh.net)
