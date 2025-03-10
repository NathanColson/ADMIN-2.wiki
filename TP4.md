# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  ....................................
Date de réalisation : ....................................

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

/ 
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp4_screenshots/dig_result.png?raw=true" alt="dig_result" width="41%">

Sur l'image ci-dessus, on peut voir:

- Le ```status: NOERROR``` dans le HEADER de la requête, indiquant que la requête a fonctionnée sans aucune erreur.

-  ```;; ANSWER SECTION: www.google.com.         300     IN      A       142.250.74.228```, indiqaunt le TTL (Time To Live, ici = 300s), le type de classe IN (Internet), le type d'enregistrement A (Adresse IPv4) et la valeur de l'adresse IP du serveur web de Google.

Mais également le temps de réponse du serveur, la date et l'heure de la requête.

En conclusion, le serveur Bind fonctionne comme attendu.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre?

A. Interdiction de la récursion et de la mise en cache:

    recursion no;
    allow-query-cache { none; };

B. Requêtes acceptées depuis tout l’Internet (zone publique):

    allow-query { any; };

C. Définition du serveur en tant que maître + fichier de zone + désactivation du transfert:

    zone "l1-7.ephec-ti.be." {
        type master;
        file "/etc/bind/l1-7.zone";
        allow-transfer { none; };
    };
    
- Pourquoi interdit-on la récursion ?

    Cela protège contre certaines attaques et évite une surcharge du serveur.

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?

    Ici, on ne gère pas notre propre plage IP publique, donc on n’a pas l’autorité pour créer la zone inverse.  

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.

Fichier ```named.conf``` :
[Voir sur GitHub](https://github.com/NathanColson/ADMIN-2/blob/main/dns/named.conf)

Fichier ```l1-7.zone```:
[Voir sur GitHub](https://github.com/NathanColson/ADMIN-2/blob/main/dns/l1-7.zone)

Faites le bilan de la validation :

- Quelles commandes avez-vous utilisées?

Les commandes suivantes :
```
docker run -d --name=dns2 -p 53:53/udp -p 53:53/tcp --mount type=bind,source=/home/user/dns/named.conf,target=/etc/bind/named.conf --mount type=bind,source=/home/user/dns/l1-7.zone,target=/etc/bind/l1-7.zone --mount type=bind,source=/home/user/dns/cache,target=/var/cache/bind internetsystemsconsortium/bind9:9.20
```
(Il y avait un problème de permission du container pour l'écriture dnas '/var/cache/bind' alors j'ai fais un bind mount de plus pour contouner le problème)

`docker exec -it dns2 /bin/sh` puis `named -g` pour voir les logs

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?

Après un `dig @localhost www.google.com` on a effectivement plus la même réponse, un warning apparait et l'IP du serveur web de Google n'apparait pas.

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp4_screenshots/dig_after_conf.png?raw=true" width="41%"> 

Et maintenant, avec un `dig @localhost l1-7.ephec-ti.be` on peut voir que l'IP du serveur comme attendu.

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp4_screenshots/dig_l1-7.png?raw=true" width="41%">

Je conclus que  notre serveur DNS fonctionne comme attendu.

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ?

Je n’ai pas configuré explicitement de fichiers de logs dans `named.conf`.

Cependant, en lançant `named` avec l’option `-g` dans le conteneur (`named -g`), les logs s’affichent directement dans le terminal (stdout/stderr), ce qui permet de les consulter facilement.

Les messages affichés concernent principalement la gestion des clés DNSSEC, qui n’a pas encore été configurée. À ce stade, c'est normal.

<img src="https://github.com/ShiSui97x/EphecCourses/blob/main/docs/images/tp4_screenshots/named_logs.png?raw=true" width="65%">

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile.

```FROM internetsystemsconsortium/bind9:9.20

ADD named.conf /etc/bind/named.conf
ADD l1-7.zone /etc/bind/l1-7.zone

RUN chown -R bind:bind /etc/bind/

ENTRYPOINT ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

J'ai repris l'exemple donné en remplaçant `CMD` par `ENTRYPOINT` car le container plantait au démarrage. Je pense que c’est dû au fait que l’image `internetsystemsconsortium/bind9:9.20` lance déjà named automatiquement. En mettant **ENTRYPOINT**, ça remplace complètement la commande par défaut, ce qui évite les conflits.

- Comment avez-vous validé votre image ?

J'ai réeffectué les mêmes tests que précédement après avoir créer le fichier `named.conf` et `l1-7.zone`.

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici.

# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous?

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

- Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés.

## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




