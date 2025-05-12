# Fonctionnement du DNS et collisions de noms de domaine

Autheur : **Nathan Colson** 

Date : 12/05/2025

## Introduction : rôle et fonctionnement du DNS

Le Domain Name System (DNS) est un service essentiel qui permet d’associer des noms de domaine lisibles par des humains à des adresses IP utilisées par les machines. Le DNS offre ainsi une traduction des noms en adresses IP, mais pas seulement : il permet aussi de localiser différents services au sein d’un domaine (serveurs mail, serveurs web, etc.).

Le DNS fournit également un service de résolution inverse (reverse DNS) permettant, à partir d’une adresse IP donnée, de retrouver le nom de domaine associé (en utilisant des enregistrements PTR).

Le DNS est structuré de manière hiérarchique et distribuée. Un nom de domaine complet (Fully Qualified Domain Name ou FQDN) se compose d’un nom d’hôte éventuellement suivi de plusieurs sous-domaines et d’un domaine de premier niveau (TLD).

![e3e58915-bc57-44ce-bbb8-f42397e94b33](https://github.com/user-attachments/assets/5662d2e0-b26e-43e9-8447-86bf579cea96)

La résolution d’un nom DNS se fait typiquement via un client récursif (le résolveur) interrogeant successivement plusieurs serveurs DNS. Ce mécanisme d’interrogations itératives et de délégation se répète pour chaque niveau de la hiérarchie jusqu’à trouver le serveur faisant autorité sur le nom recherché.

## Collisions de noms de domaine et nouveaux TLD : l’article “What’s in a name?”

Avec l’introduction régulière de nouveaux TLD sur Internet, le DNS a dû faire face à un problème de collisions de noms (name collisions). Une collision de nom survient lorsqu’un nom de domaine utilisé dans un contexte privé (par exemple un intranet ou une configuration locale) se retrouve identique à un nom existant dans le DNS public
. 

Cela peut conduire à des confusions et des fuites d’information involontaires vers l’extérieur. Ce risque de collision a été mis en lumière de manière frappante en mai 2023, lorsque Google a introduit le nouveau TLD générique .zip
. 

Ce TLD a provoqué une controverse immédiate : de nombreux acteurs de la sécurité ont alerté sur la confusion possible entre les liens URL utilisant .zip et les fichiers archives portant l’extension “.zip”
. Par exemple, un utilisateur qui clique sur un lien terminant par “.zip” souhaite-t-il ouvrir un fichier compressé ou naviguer vers un site web ? Ce genre de confusion entre une extension de fichier bien connue et un nom de domaine peut entraîner des erreurs ou être exploité à des fins malveillantes
.

### Le cadre ICANN et la « interruption contrôlée » des collisions

L’ICANN a mis en place un plan de gestion des collisions, formalisé dans le « Name Collision Occurrence Management Framework ». L’une des mesures phares de ce cadre est l’_interruption contrôlée_ (controlled interruption). Le but ici est d'enregistré 

 Concrètement, pendant une période transitoire suivant la délégation d’un nouveau TLD, le registre doit insérer dans le DNS des enregistrements spéciaux pour tout nom de domaine non encore enregistré dans ce TLD. Ces enregistrements font pointer le nom vers l’adresse IP _127.0.53.53_ et un nom symbolique du type `your-dns-needs-immediate-attention.<TLD>`

Ensuite le nom de domaine explicite `your-dns-needs-immediate-attention` sert d’avertissement flagrant incitant l’administrateur à prendre des mesures pour corriger la collision. Cependant ce mécanisme n’est pas infaillible et peut lui-même présenter des failles si mal implémenté par les registres. L’un des cas étudiés est celui du TLD `.kids`