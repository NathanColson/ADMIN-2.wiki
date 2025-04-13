# 1. Bug report

## SpamAssassin ne tag pas le spam

### Description

L'outil intégré au serveur mail "SpamAssassin" ne fonctionne pas. Il devrait effectivement filtrer les mails qu'il identifie comme spam mais ce n'est pas le cas.

En envoyant un e-mail contenant la string GTUBE (soit `XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X`) vers une adresse mail du domaine, le mail est malgré tout livré.

E-mail envoyé depuis le service ProtonMail vers une adresse de notre serveur :
![](./Attachments/Troubleshooting.md/external_domain_sent_spam.png)

Le mail est malgré tout arrivé dans la boîte de l'adresse alors que ça ne devrait pas être le cas :
![](./Attachments/Troubleshooting.md/received_spam.png)

### Spécifications de l'environnement

Spécifications de la machine hôte, soit la machine qui fait tourner le conteneur Docker dans lequel fonctionne le serveur mail :  
![](./Attachments/Troubleshooting.md/specs_host.png)

Illustration de l'infrastructure :  
🚧 _Ajouter illustration de l'infrastructure_

Image utilisée pour le serveur mail :  
mailserver/docker-mailserver (https://github.com/docker-mailserver/docker-mailserver)

Fichiers de configuration impliqués :

compose.yaml : [compose.yaml](https://github.com/NathanColson/ADMIN-2/blob/main/mail/compose.yaml)
mailserver.env : [mailserver.env](https://github.com/NathanColson/ADMIN-2/blob/main/mail/mailserver.env)
🚧 _Ajouter des pointeurs vers les fichiers de configuration dans le repository_

### Étapes de reproduction du bug

Envoyer un mail depuis un domaine externe vers une adresse du domaine ayant pour contenu la string GTUBE, soit `XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X`.

# 2. Analyse du problème

- Envoyer un mail depuis une adresse externe contenant la string GTUBE vers une adresse interne.
- Résultat : Le mail arrive dans la boîte mail de l'adresse interne sans être marquée comme spam, donc sans avoir activé SpamAssassin.
  ![](./Attachments/Troubleshooting.md/received_spam.png)
- Conclusion : SpamAssassin ne fonctionne pas et est donc mal configuré ou pas proprement activé.

# 3. Explication du problème

Le bug est encore non résolu. Se référer à l'issue #2 pour voir quelles démarches et diagnostics ont déjà été effectués dans une tentative de résoudre celui-ci.

# 4. Correction du bug

Le bug est encore en cours de résolution.

# 5. Validation

## Procédure

/

## Vérification

/
