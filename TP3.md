# TP3 : Sécurisation des VPS

Noms des auteurs :  ....................................
Date de réalisation : ....................................
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation (Fait)
- [ ] Modifier le port d'écoute SSH par défaut. (Fait)
- [ ] Créer un utilisateur avec des droits restreints (Fait)
- [ ] Désactiver l'accès SSH de l'utilisateur ```root``` (Fait)
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) (Fait)
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) (Normalement fait mais pas sur)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  

Fait 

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

