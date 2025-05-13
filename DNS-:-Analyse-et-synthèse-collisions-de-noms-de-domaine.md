# Fonctionnement du DNS et collisions de noms de domaine

Autheur : **Nathan Colson** 

Date : 13/05/2025

## Introduction : rôle et fonctionnement du DNS

Le Domain Name System (DNS) est un service essentiel qui permet d’associer des noms de domaine lisibles par des humains à des adresses IP utilisées par les machines. Le DNS offre ainsi une traduction des noms en adresses IP, mais pas seulement : il permet aussi de localiser différents services au sein d’un domaine (serveurs mail, serveurs web, etc.).

Le DNS fournit également un service de résolution inverse (reverse DNS) permettant, à partir d’une adresse IP donnée, de retrouver le nom de domaine associé (en utilisant des enregistrements PTR).

Le DNS est structuré de manière hiérarchique et distribuée. Un nom de domaine complet (Fully Qualified Domain Name ou FQDN) se compose d’un nom d’hôte éventuellement suivi de plusieurs sous-domaines et d’un domaine de premier niveau (TLD).

![e3e58915-bc57-44ce-bbb8-f42397e94b33](https://github.com/user-attachments/assets/5662d2e0-b26e-43e9-8447-86bf579cea96)

La résolution d’un nom DNS se fait typiquement via un client récursif (le résolveur) interrogeant successivement plusieurs serveurs DNS. Ce mécanisme d’interrogations itératives et de délégation se répète pour chaque niveau de la hiérarchie jusqu’à trouver le serveur faisant autorité sur le nom recherché.

## Collisions de noms de domaine et nouveaux TLD : l’article “What’s in a name?”

Avec l’introduction régulière de nouveaux TLD sur Internet, le DNS a dû faire face à un problème de collisions de noms (name collisions). Une collision de nom survient lorsqu’un nom de domaine utilisé dans un contexte privé (par exemple un intranet ou une configuration locale) se retrouve identique à un nom existant dans le DNS public. 

Cela peut conduire à des confusions et des fuites d’information involontaires vers l’extérieur. Ce risque de collision a été mis en lumière de manière frappante en mai 2023, lorsque Google a introduit le nouveau TLD générique .zip. 

Ce TLD a provoqué une controverse immédiate : de nombreux acteurs de la sécurité ont alerté sur la confusion possible entre les liens URL utilisant .zip et les fichiers archives portant l’extension “.zip”
. Par exemple, un utilisateur qui clique sur un lien terminant par “.zip” souhaite-t-il ouvrir un fichier compressé ou naviguer vers un site web ? Ce genre de confusion entre une extension de fichier bien connue et un nom de domaine peut entraîner des erreurs ou être exploité à des fins malveillantes
.

### Le cadre ICANN et la « interruption contrôlée » des collisions

L’ICANN a mis en place un plan de gestion des collisions, formalisé dans le « Name Collision Occurrence Management Framework ». L’une des mesures phares de ce cadre est l’_interruption contrôlée_ (controlled interruption). Le but ici est d'enregistré des DNS spéciaux par un TLD pour aider les administrateurs réseaux en cas de problèmes. 

 Concrètement, pendant une période transitoire suivant la délégation d’un nouveau TLD, le registre doit insérer dans le DNS des enregistrements spéciaux pour tout nom de domaine non encore enregistré dans ce TLD. Ces enregistrements font pointer le nom vers l’adresse IP _127.0.53.53_ et un nom symbolique du type `your-dns-needs-immediate-attention.<TLD>`

Ensuite le nom de domaine explicite `your-dns-needs-immediate-attention` sert d’avertissement flagrant incitant l’administrateur à prendre des mesures pour corriger la collision. Cependant ce mécanisme n’est pas infaillible et peut lui-même présenter des failles si mal implémenté par les registres. L’un des cas étudiés est celui du TLD `.kids`.

![image](https://github.com/user-attachments/assets/53c8aa39-1510-47e2-8ce3-2f51b89337fd)


### Le TLD .kids 

Avec l’absence de protection sur ce nom spécial, Cisco Talos a enregistré le domaine your-dns-needs-immediate-attention.kids pour mener des tests. Les résultats ont été immédiats et édifiants : ils ont reçu un déluge de requêtes HTTP en provenance de multiples systèmes cherchant à contacter ce domaine.

En enregistrant ce domaine, Talos a pu se faire passer pour un système de confiance aux yeux de ces machines. Par conséquent, des réseaux utilisant des noms en .kids se sont retrouvés à faire confiance au serveur de Talos, qui aurait pu – s’il avait été malveillant – envoyer des instructions potentiellement dangereuses aux agents SCCM de ces réseaux ou intercepter des informations sensibles.

![image](https://github.com/user-attachments/assets/94e9bacd-6a54-42b6-9afd-3a6cf34877a8)

Talos a aussi observé que des systèmes tentaient d’envoyer des emails vers des adresses en .kids en passant par le domaine qu’ils avaient enregistré. Ça illustre un risque d’interception de mails internes si un nom de domaine réservé au sein d’une organisation se retrouve délégué publiquement et qu’un tiers en prend le contrôle.

Cisco Talos a rapporté ces problèmes aux opérateurs du registre .kids. Suite à cela, le registre a corrigé sa configuration DNS en supprimant les enregistrements TXT, MX et SRV incriminés pour les noms non enregistrés. Ca souligne a quelle point une collision de nom DNS peut avoir de grandes répercutions.

### TLD « zombies » : comportements inattendus de .ws, .vg, etc. 

Au-delà des collisions de noms pures, l’article de Talos met en lumière un autre type de comportement DNS inhabituel, rencontré surtout avec certains domaines de premier niveau nationaux (ccTLD). Dans un fonctionnement DNS normal, lorsqu’un nom de domaine n’existe pas (ou a expiré), les serveurs faisant autorité retournent une réponse NXDOMAIN signifiant que le nom de domaine demandé est inexistant.

Sauf que certains TLD adoptent une stratégie différente : plutôt que de renvoyer NXDOMAIN pour un domaine inexistant, ils répondent tout de même avec une adresse IP par défaut. Ces domaines fantômes agissent comme des « wildcards » au niveau TLD, attrapant tout nom non enregistré dans leur zone. On peut les qualifier de TLD “zombies” car ils font vivre artificiellement des noms de domaine qui devraient être « morts » (non alloués).

Certains TLD adoptent une stratégie différente : plutôt que de renvoyer NXDOMAIN pour un domaine inexistant, ils répondent tout de même avec une adresse IP par défaut, et parfois même un serveur de mail. Ces domaines fantômes agissent comme des « wildcards » au niveau TLD, attrapant tout nom non enregistré dans leur zone.

Pour exemple ici, pour tout nom en .ws qui n’est pas enregistré (ou expiré), le DNS de .ws ne renvoie pas NXDOMAIN : il retourne une adresse IP par défaut, accompagnée d’un enregistrement MX pointant vers un serveur mail prêt à accepter les courriels.

Concrètement, cela signifie que si par erreur un utilisateur envoie un mail à `alice@domaine-inexistant.ws`, au lieu d’un échec immédiat, le DNS de `.ws` fournira un serveur de messagerie (par exemple mail.hope-mail.com qui accepte le message destiné à ce domaine inexistant. Le mail ne parviendra pas à Alice (puisque le domaine n’est pas réellement attribué), mais il a été capturé par un serveur tiers. Ce comportement pose un problème de confidentialité : des emails potentiellement sensibles, destinés à un domaine mal orthographié ou plus enregistré, ne retournent pas à l’expéditeur mais finissent stockés (peut-être analysés) sur un serveur inconnu.

![image](https://github.com/user-attachments/assets/aa44d6d4-fc0a-4bc0-bf25-0d3d98e405f9)

