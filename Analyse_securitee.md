# Analyse de Sécurité

Thomas CISERANE: ShiSui97x, Shi

Nathan Colson : NathanColson

Julien Willems : jwillems202415

## Schéma réseau de l'infrastructure

![Schéma réseau](https://github.com/NathanColson/ADMIN-2/blob/thomas/analyse_securitee_schema_reseau.drawio.png?raw=true)

### **Description et justification du schéma réseau**

Le schéma ci-dessus représente l'architecture Docker déployée sur notre VPS sécurisé via UFW et Fail2Ban, celui-ci héberge plusieurs conteneurs que nous avons décidés d'organiser en deux zones distinctes :

* **DMZ** : Contient les services exposés à Internet, donc l'extérieur : Un serveur web (ports 80/tcp, 443/tcp) qui est dans le sous-réseaux `172.22.0.0/16` avec l'IP `172.22.0.3/16`, un serveur de messagerie (ports 25/tcp, 143/tcp, 465/tcp, 587/tcp, 993/tcp, 995/tcp, 110/tcp, 4190/tcp) qui est dans le le sous-réseaux `172.23.0.0/16` avec l'IP `172.23.0.2/16`, et un serveur DNS (ports 53 TCP/UDP et celui exposé par docker 953/tcp) qui est dans le le sous-réseaux `172.18.0.0/16` avec l'IP `172.18.0.2/16` .

* **Zone sécurisée (172.21.0.0/16)** : Cette zone contient les services internes, comme le conteneur MariaDB (base de données) avec l'IP `172.21.0.2/16` et la partie de PHP non exposée non exposée à l'extérieur, avec l'IP `172.21.0.3/16`, qui intéragit avec la base de données.
* **Admin/Host (poste d'administration)** : Machine de gestion accédant au VPS via SSH clé uniquement (port 8139, elle sert uniquement à l’administration.

Chaque service critique est dans un bridge Docker dédié pour éviter les fuites inter-conteneurs et es IP affichées dans le schéma sont issues de ces réseaux Docker personnalisés.

### **Pourquoi deux conteneurs PHP ?**

* **PHP (DMZ)** : La partie accessible publiquement pour gérer l’interface web.
* **PHP (zone sécurisée)** : Le backend qui interagit directement avec la base, uniquement en réseau privé, pour limiter les accès directs à la base de donées depuis l'extérieur.

### Clarifications des ports ouverts

| Port     | Service     | Exposé à Internet ? |
| -------- | ----------- | ------------------- |
| 80/tcp   | Web         | ✅ Oui              |
| 443/tcp  | Web         | ✅ Oui              |
| 25/tcp   | Mail        | ✅ Oui              |
| 465/tcp  | Mail        | ✅ Oui              |
| 587/tcp  | Mail        | ✅ Oui              |
| 993/tcp  | Mail        | ✅ Oui              |
| 995/tcp  | Mail        | ❌ Non              |
| 143/tcp  | Mail        | ✅ Oui              |
| 110/tcp  | Mail        | ❌ Non              |
| 4190/tcp | Mail        | ❌ Non              |
| 53/tcp   | DNS         | ✅ Oui              |
| 53/udp   | DNS         | ✅ Oui              |
| 953/tcp  | DNS (BIND)  | ❌ Non              |
| 3306/tcp | MariaDb     | ❌ Non              |
| 9000/tcp | PHP         | ❌ Non              |

## 4.1.1. Identification des biens

Dans le cadre de notre infrastructure (mise en place entre le TP3 et le TP7), plusieurs biens critiques ont été identifiés. Ces biens sont répartis entre couches hôtes (VPS) et couches conteneurisées (Docker), et sont essentiels au bon fonctionnement, à la confidentialité et à l'intégrité des services.

### Liste des biens à protéger

| Type de bien             | Détail                                                                                                                                                                                                                                                               |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VPS**                  | Hôte principal supportant toute notre infrastructure, perte ou compromission = arrêt complet des services. Il contient les accès root, les fichiers sensibles (clés SSH, fichiers .env, etc.) et fait tourner Docker; sans VPS nous n'avons littéralement plus rien. |
| **Fichiers Docker**      | Contiennent le code, les dépendances des services, les ports exposés, volumes, bind mounts, réseaux, etc. Ils sont le cœur de notre infrastructure car sans eux, nous n'avons plus de services.                                                                      |
| **Service DNS**          | Gère la résolution de noms de domaine associés à l’infrastructure, il est le point d'entrée de tout le trafic réseau.                                                                                                                                                |
| **Service Web**          | Fournit l’interface utilisateur et les fonctionnalités du site web. Bien qu'il soit une cible classique d'attaques, s'il est compromis l'accès au site de l'entreprise sera indisponible.                                                                            |
| **Service Mail** | Permet l’envoi et la réception de courriels via des services SMTP/IMAP. Les messages sont stockés dans des mailboxes locales sur le conteneur (typiquement dans `/var/mail` ou via `Dovecot/IMAP`), contenant des informations confidentielles (contenu de mails, pièces jointes, identifiants, échanges internes, etc.). S'il est compromis, il pourrait servir d’Open Relay pour spam/phishing ou exposer directement des communications sensibles. |
| **Fichiers de config**   | Contiennent les paramètres et secrets nécessaires à la configuration des services (ex: fichiers .env, fichiers .conf, fichiers .zone, etc.)                                                                                                                          |
| **Données utilisateurs** | Infos potentiellement sensibles (identifiants, emails, contenus) qui doivent être protégées pour garantir la confidentialité des utilisateurs et respecter le RGPD.                                                                                                  |
| **Accès SSH**            | Point d’entrée pour l’administration distante du VPS. En cas d'accès non autorisé, l'ensemble de l'infrastructure est exposé.                                                                                                                                        |

## 4.1.2 Vulnérabilités et menaces

Les vulnérabilités et potentielles menaces ont été identifiées à partir des biens cités plus haut.

| Bien                          | Vulnérabilités                                                                                                                                                                                                                                 | Menaces                                                                                                                                                    | CIA impactés |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **VPS**                       | - OS non patché<br>- Services exposés mal configurés<br>- Logs absents ou insuffisants<br>- Process lancés avec trop de privilèges                                                                                                             | - Escalade de privilèges<br>- Compromission totale du serveur<br>- DoS par surcharge ou crash système                                                      | C, I, D      |
| **Docker**                    | - Images non vérifiées, obsolètes ou non stables<br>- Dépendances vulnérables<br>- Conteneurs trop permissifs (`--privileged`)<br>- Volumes partagés non isolés<br>- Réseau entre conteneurs peu cloisonné                                     | - Propagation d’une compromission<br>- Exécution de code malveillant<br>- Fuite de fichiers sensibles<br>- Utilisation du conteneur comme pivot            | C, I, D      |
| **Service DNS**               | - Configuration non optimale<br>- Logs absents ou insuffisants<br>- Process lancés avec trop de privilèges<br>- Pas de DNSSEC<br>- Transfert de zone autorisé par défaut (`AXFR`)                                                              | - Compromission du service<br>- DoS par surcharge ou crash système<br>- Fuite de fichiers sensibles<br>- DNS poisoning<br>- Fuite d’informations via AXFR  | C, I, D      |
| **Service Web**               | - Failles applicatives (OWASP)<br>- Mauvaise gestion des permissions des fichiers (ex: `.env`, `.git` exposés)<br>- Absence de header de sécurité <br>- Service PHP mal configuré<br>- Logs accessibles publiquement                           | - Injection (SQL, XSS, etc.)<br>- Vol de sessions, escalade de privilèges<br>- Altération du site<br>- RCE via vulnérabilité PHP/app                       | C, I, D      |
| **Service Mail**              | - Relais ouvert non configuré (risque de spam)<br>- Manque d’authentification (SPF, DKIM, DMARC absents ou mal réglés)<br>- Interfaces d’admin exposées<br>- Services en clair (absence de TLS/STARTTLS)<br>- Mauvaise gestion des quotas/logs | - Utilisation comme relais de spam<br>- Phishing via usurpation de domaine<br>- Interception de mails sensibles<br>- DoS par flooding de boîtes mail       | C, I, D      |
| **Fichiers de configuration** | - Mal attribution des permissions<br>- Présence de credentials en clair<br>- Sauvegardes non sécurisées<br>- Inclusion dans l’image Docker ou dans le repo Git                                                                                 | - Exfiltration de secrets (BDD, mail, API)<br>- Reconfiguration malveillante<br>- Rejouabilité d’accès si leak de credentials                              | C, I         |
| **Accès SSH**                 | - Clés SSH non protégées (passphrase absente)<br>- Mauvais contrôle des utilisateurs autorisés<br>- Accès root non restreint                                                                                                                   | - Brute force<br>- Prise de contrôle du VPS<br>- Mouvement latéral depuis un poste compromis                                                               | C, I, D      |
| **Données utilisateurs**      | - Données stockées en clair<br>- Absence de chiffrement<br>- Manque de politique de rétention<br>- Mauvaise séparation entre utilisateurs                                                                                                      | - Fuite d’informations personnelles<br>- Altération ou suppression de données<br>- Usurpation d’identité ou revente de données                             | C, I         |

## 4.1.3 Analyse des risques

### Tableau des risques

| #   | Menace                                                                | Probabilité | Impact | Estimation du risque | Contre-mesure                                                                                                                                                          |
| --- | --------------------------------------------------------------------- | ----------- | ------ | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Perte de données** (panne matérielle, incendie, etc.)               | Moyenne     | Fort   | Élevé                | ✅ **À faire** : Mettre en place des backups hors site (ex: AWS S3, BorgBase) et tester la restauration.                                                               |
| 2  | Transfert de zone DNS non sécurisé          | Moyenne     | Fort   | Élevé               | ✅ DNSSEC configuré. <br> ⚠️ Restriction avec `allow-transfer` + TSIG |
| 3   | **Exposition du socket Docker** (accès non sécurisé)                  | Moyenne     | Fort   | Élevé                | ✅ **Déjà fait** : Utilisation d'utilisateurs non-root.<br>⚠️ **À renforcer** : Restreindre les permissions du socket Docker (`chmod 660 /var/run/docker.sock`).       |
| 4  | Conteneur Docker en mode `--privileged`     | Forte       | Fort   | Élevé               | ✅ Utilisation d’utilisateurs non-root. <br> ⚠️ Supprimer les privilèges + `security_opt: no-new-privileges` |
| 5   | **Injections SQL/XSS** (Service Web/PHP)                              | Moyenne     | Fort   | Élevé                | ✅ **Déjà fait** : Environnements isolés via Docker.<br>⚠️ **À faire** : Validation des entrées, requêtes paramétrées, WAF (ex: ModSecurity).                          |
| 6  | Relais mail ouvert                          | Faible      | Fort   | Moyen               | ✅ SPF/DKIM/DMARC. <br> ⚠️ Vérifier `postconf -n smtpd_relay_restrictions` |
| 7  | Clés SSH sans passphrase                    | Moyenne     | Fort   | Élevé               | ✅ Désactivation de l'accès root. <br> ⚠️ Forcer passphrase avec `ssh-keygen -o -a 100` |
| 8  | Données utilisateurs non chiffrées          | Moyenne     | Fort   | Élevé               | ✅ Aucun chiffrement. <br> ⚠️ Chiffrement AES-256 + gestion des clés via Vault |
| 9 | OS/services non patchés (CVE critiques)     | Forte       | Fort   | Élevé               | ✅ Mises à jour manuelles. <br> ⚠️ Automatisation avec `unattended-upgrades` + monitoring CVE |
| 10  | Headers de sécurité manquants (CSP, HSTS)   | Forte       | Moyen  | Moyen               | ✅ Aucun header configuré. <br> ⚠️ Ajouter headers dans nginx + test via [SecurityHeaders.com](https://securityheaders.com) |
| 11  | Service PHP avec `allow_url_include=On`     | Moyenne     | Fort   | Élevé               | ✅ Isolation Docker. <br> ⚠️ Désactiver les fonctions dangereuses dans `php.ini` |
| 12   | **Images Docker obsolètes/vulnérables** (nginx, PHP, MariaDB)         | Forte       | Moyen  | Moyen                | ✅ **Déjà fait** : Utilisation d'images officielles.<br>⚠️ **À faire** : Scanner régulièrement avec Trivy/Clair, activer les mises à jour automatiques.                |
| 13   | **Fuites de données via les fichiers .env**                           | Moyenne     | Fort   | Élevé                | ✅ **Déjà fait** : Utilisation de fichiers .env.<br>⚠️ **À faire** : Vérifier qu'ils ne sont pas commit dans Git, permissions `600`, chiffrement (ex: Docker Secrets). |
| 14   | **Spam/Phishing via le service Mail** (faux négatifs de SpamAssassin) | Moyenne     | Moyen  | Moyen                | ✅ **Déjà fait** : SPF/DKIM/DMARC configurés.<br>⚠️ **À faire** : Optimiser SpamAssassin, ajouter Rspamd ou greylisting.                                               |
| 15   | **Attaque DDoS** (sur le service Web ou Mail)                         | Moyenne     | Moyen  | Moyen                | ✅ **Déjà fait** : Fail2ban pour SSH.<br>⚠️ **À faire** : Activer le rate limiting dans nginx, utiliser Cloudflare.                                                    |
| 16   | **Exposition de MariaDB** (accès non sécurisé)                        | Faible      | Fort   | Moyen                | ✅ **Déjà fait** : Isolation dans Docker.<br>⚠️ **À faire** : Vérifier que le port n'est pas exposé sur Internet, utiliser un réseau Docker interne.                   |
| 17   | **Brute-force sur le service Mail** (SMTP, IMAP)                      | Faible      | Moyen  | Faible               | ✅ **Déjà fait** : Fail2ban actif.<br>⚠️ **À faire** : Limiter les tentatives d'authentification côté service Mail (ex: Postfix).                                      |
| 18  | **Vulnérabilités dans les services exposés** (nginx, PHP)             | Moyenne     | Fort   | Élevé                | ✅ **Déjà fait** : Ports sécurisés.<br>⚠️ **À faire** : Mises à jour automatiques, monitoring CVE (ex: RenovateBot).                                                   |

---

### Explications des risques prioritaires

#### 1. Perte de données

- **Impact** : Sans backups hors site, une panne matérielle (comme en mars 2021) entraînerait une perte totale.
- **Contre-mesure** : Utilisez des outils comme `Rclone` pour synchroniser les backups vers un cloud.

#### 2. Ajout des risques DNS manquants

- **Menace #2** : Transfert de zone DNS non sécurisé  
  → Impact : Exposition de la totalité des enregistrements DNS (sous-domaines, etc.)

**Contre-mesure :**
```bash
# Dans named.conf
zone "example.com" {
    type master;
    file "example.com.zone";
    allow-transfer { 192.168.1.10; }; # IP autorisées uniquement
};
```

#### 5. Injections SQL/XSS

- **Risque résiduel** : Même avec Docker, une faille dans le code PHP pourrait être exploitée.
- **OWASP** : A03:2023 (Injection) – À combattre avec des ORM comme Doctrine ou Eloquent.

#### 13. Fuites de données via .env

- **Exemple** : Un `.env` commité par erreur sur GitHub exposerait les identifiants de la base de données.
- **Solution** : Utiliser un `.gitignore`, et des outils comme `git-secrets` pour détecter les fuites.

#### 15. Attaque DDoS

- **Impact** : Une surcharge du serveur nginx rendrait le site indisponible.
- **Solution** : Cloudflare offre une protection DDoS gratuite et cache statique.

#### 18. Vulnérabilités dans nginx/PHP

- **Exemple** : Une CVE non patchée dans une version obsolète de PHP permettrait une RCE (Remote Code Execution).
- **OWASP** : A06:2023 (Vulnerable Components) – Mettre à jour régulièrement.


---

### Priorisation recommandée
| Niveau   | Menaces concernées                                                                                       | Justification                                                                                                      |
|----------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
|  **Élevé**  | 1, 2, 3, 4, 5, 7, 8, 9, 11, 13, 18                                                                      | Risques critiques impactant la **confidentialité**, **intégrité**, ou **disponibilité**. CVE, RCE, fuites, accès non sécurisé. |
|  **Moyen**  | 6, 10, 12, 14, 15, 16                                                                                  | Risques modérés, souvent partiellement couverts par des contre-mesures existantes ou atténués par leur probabilité. |
| **Faible** | 17                                                                                                     | Risque à faible probabilité et impact limité, déjà atténué par les mécanismes de sécurité existants (Fail2ban, etc). |

## 4.1.4 Contre-mesures

### **Tableau des contre-mesures priorisées**

| **Catégorie**              | **Contre-mesure**                                                      | **Risque(s) ciblé(s)** | **Coût** | **Complexité** | **Statut**         | **Documentation/Maintenance**                                          |
| -------------------------- | ---------------------------------------------------------------------- | ---------------------- | -------- | -------------- | ------------------ | ---------------------------------------------------------------------- |
| **Personnes**              | Formation à la sécurité DevOps (Docker, gestion des clés SSH, .env)    | 5, 10                  | Faible   | Moyenne        | À planifier        | Guide interne, revues trimestrielles.                                  |
| **Éléments physiques**     | Backup hors site automatisé (ex: AWS S3 + Rclone)                      | 1                      | Moyen    | Faible         | À implémenter      | Scripts de backup, tests de restauration semestriels.                  |
| **Éléments informatiques** | Sécurisation avancée du socket Docker (RBAC avec Rootless Docker)      | 2                      | Faible   | Moyenne        | Partiellement fait | Documentation Docker, audit mensuel des permissions.                   |
| **Éléments informatiques** | Mise en place d'un WAF (ModSecurity) pour le service Web               | 3, 10                  | Moyen    | Élevée         | À implémenter      | Configuration ModSecurity, règles mises à jour via OWASP CRS.          |
| **Éléments informatiques** | Chiffrement des fichiers .env avec Docker Secrets ou Vault             | 5                      | Faible   | Moyenne        | À implémenter      | Documentation HashiCorp Vault, rotation des clés trimestrielle.        |
| **Éléments informatiques** | Isolation de MariaDB dans un réseau Docker privé                       | 8                      | Faible   | Faible         | Partiellement fait | Documentation Docker Compose, vérification annuelle des règles réseau. |
| **Éléments informatiques** | Activation du rate limiting (nginx) + Cloudflare pour atténuation DDoS | 4, 7                   | Faible   | Moyenne        | Partiellement fait | Monitoring Grafana, revue des logs hebdomadaire.                       |
| **Éléments informatiques** | Mises à jour automatiques des images Docker (RenovateBot)              | 4, 10                  | Faible   | Moyenne        | À implémenter      | Pipeline CI/CD, notifications des CVE via GitHub.                      |

---
### Contre mesure appliqué pendant le cours d'admin 2 

| **Catégorie**              | **Contre-mesure**                                                                 | **Risque(s) ciblé(s)** | **Coût** | **Complexité** | **Statut**         | **Documentation/Maintenance**                                              |
| -------------------------- | ---------------------------------------------------------------------------------- | ---------------------- | -------- | -------------- | ------------------ | -------------------------------------------------------------------------- |
| **Éléments informatiques** | Sécurisation SSH : port personnalisé, clés, désactivation root                    | 5, 6                   | Faible   | Moyenne        | Fait                | Documentation interne, audit semestriel des accès.                         |
| **Éléments informatiques** | Mise en place de Fail2Ban                                                         | 4, 6                   | Faible   | Faible         | Fait                | Logs des bannissements, alertes mail automatisées.                         |
| **Éléments informatiques** | Firewall UFW pour limiter les ports ouverts                                       | 2, 6                   | Faible   | Faible         | Fait                | Règles sauvegardées, validation mensuelle via scan Nmap.                   |
| **Éléments informatiques** | Certificats TLS automatisés (Let's Encrypt + cron + certbot)                     | 3, 9                   | Faible   | Moyenne        | Fait                | Cron job documenté, emplacement du cert, vérification automatique 6h.      |
| **Éléments informatiques** | Déploiement DNSSEC sur bind9                                                      | 9                      | Moyen    | Élevée         | Fait                | Procédure signée, zone parente avec DS, documentation DNSSEC.              |
| **Éléments informatiques** | Sécurisation email : SPF, DKIM, DMARC, alignement MX/PTR/A                        | 3, 9                   | Faible   | Moyenne        | Fait                | Fiches de configuration par domaine, vérification DNS automatisée.         |
| **Éléments informatiques** | Chiffrement mail avec PGP sur tous les clients                                    | 9                      | Moyen    | Moyenne        | Fait                | Clés renouvelées annuellement, manuel utilisateur, vérification GPG.       |
| **Éléments informatiques** | Anti-spam SpamAssassin sur serveurs mail                                          | 3, 9                   | Faible   | Faible         | Fait                | Logs filtrage mail, règles ajustées trimestriellement.                     |
| **Organisation**           | Politique de moindre privilège (physique et logique)                              | 5, 8                   | Faible   | Moyenne        | Fait            | Liste des accès documentée, audit des privilèges semestriel.              |
| **Organisation**           | Procédures de prévention sociale + formation anti-escroquerie                     | 5                      | Faible   | Faible         | À renforcer         | Procédures internes disponibles, revue annuelle, sessions de rappel.       |
| **Organisation**           | Audits des changements système par un gestionnaire référent                      | 2, 6                   | Faible   | Moyenne        | En place            | Checklist pré-déploiement, suivi versionné.                               |
| **Organisation**           | Diversification des hébergeurs (multi-VPS, multi-cloud)                           | 1, 6                   | Moyen    | Moyenne        | En réflexion        | Liste des prestataires alternatifs, critères de sélection en cours.       |


### **Explications détaillées par catégorie**

#### **1. Personnes**

- **Formation sécurité DevOps** :
  - **Objectif** : Éviter les erreurs humaines (ex: commit de fichiers `.env`, mauvaise configuration Docker).
  - **Actions** :
    - Ateliers pratiques sur la gestion des secrets (ex: utilisation de `git-secret`).
    - Sensibilisation aux attaques courantes (phishing, injections).
  - **Budget** : Faible (utiliser des ressources gratuites comme OWASP Cheat Sheets).
  - **Validation** : Quiz de validation des connaissances après formation.

#### **2. Éléments physiques**

- **Backup hors site** :
  - **Objectif** : Garantir la récupération des données en cas de panne ou compromission.
  - **Actions** :
    - Automatisation avec `Rclone` pour chiffrer et sauvegarder vers AWS S3.
    - Test de restauration tous les 6 mois.
  - **Budget** : Coût du stockage cloud (∼5€/mois pour 100 Go).
  - **Monitoring** : Alertes en cas d'échec de backup (ex: Cronitor).

#### **3. Éléments informatiques**

- **WAF (ModSecurity)** :

  - **Objectif** : Bloquer les injections SQL/XSS et attaques OWASP Top 10.
  - **Actions** :
    - Intégration de ModSecurity dans le conteneur nginx.
    - Utilisation des règles OWASP Core Rule Set (CRS).
  - **Complexité** : Configuration des règles pour éviter les faux positifs.
  - **Maintenance** : Mises à jour mensuelles des règles CRS.

- **Chiffrement des secrets (.env)** :

  - **Objectif** : Éviter l'exposition des mots de passe et clés API.
  - **Actions** :
    - Remplacer les fichiers `.env` par Docker Secrets ou HashiCorp Vault.
    - Audit des repositories Git avec `truffleHog` pour détecter les fuites.
  - **Documentation** : Exemple de configuration Vault dans le wiki GitHub.

- **Mises à jour automatiques (RenovateBot)** :
  - **Objectif** : Corriger les CVE critiques dans les images Docker (nginx, PHP).
  - **Actions** :
    - Intégration de RenovateBot dans le pipeline GitHub.
    - Validation des mises à jour en environnement de test avant déploiement.

---

### **Plan de mise en œuvre priorisé**

1. **Critique (Impact Élevé)** :

   - Backup hors site (risque de perte totale de données).
   - WAF + Rate limiting (protection immédiate contre les attaques web).

2. **Haute priorité** :

   - Chiffrement des secrets (.env).
   - Isolation de MariaDB (éviter l'exposition en cas de faille Docker).

3. **Priorité Moyenne** :

   - Mises à jour automatiques (RenovateBot).
   - Optimisation de SpamAssassin (ajout de Rspamd).

4. **Long terme** :
   - Migration vers Rootless Docker (réduction de la surface d'attaque).
   - Monitoring Grafana/Prometheus (surveillance proactive).

---

### **Checklist de validation des contre-mesures**

Pour chaque contre-mesure déployée, vérifiez :

- [ ] **Fonctionnement** : Testée en environnement de test (ex: backup restauré avec succès).
- [ ] **Documentation** : Ajoutée au wiki GitHub (étapes clés, commandes, dépannage).
- [ ] **Maintenance** : Processus défini (ex: RenovateBot notifie les mises à jour).
- [ ] **Monitoring** : Alertes configurées (ex: Healthchecks.io pour les backups).
- [ ] **Audit** : Revue annuelle avec un outil comme Lynis ou OpenVAS.

---

### **Exemple concret de documentation (à inclure dans votre wiki)**

#### **Backup hors site avec Rclone**

```bash
# Configuration de Rclone pour AWS S3
rclone config  # Créer un profil "s3-backup"

# Script de backup quotidien (crontab -e)
rclone sync /var/lib/docker/volumes s3-backup:/vps-backup --password-file=/etc/rclone/pass.txt
```

**Validation** :

```bash
# Test de restauration
rclone copy s3-backup:/vps-backup/config.env /restore/config.env
```

## 4.1.5 Gestion des risques résiduels et procédures de détection/réaction/récupération

Disclaimer : Un outil d'intelligence artificielle a été employé pour aider à la rédaction de cette partie, principalement pour fournir des exemples ou des pistes à envisager mais encore pour aider à la structuration de l'écrit.

### A. Risques résiduels identifiés

Voici une liste non exhaustive des risques résiduels :

| **Risque résiduel** | **Explication** | **Mesures** |
| --- | --- | --- |
| Perte de données |L'infrastructure n'est que partiellement protégée contre la perte de données. Seules les images Docker ont été upload sur Docker hub. Le système d'exploitation, la machine sur laquelle toute l'infrastructure tourne, n'a pas d'outil de sauvegarde complète configuré. Ces solutions de backup n'ont pas été implantées pour des raisons de manque de temps mais surtout car il faudrait trouver où stocker ces sauvegardes, soit hors du VPS lui-ême. | BorgBackup serait une solution élégante pour sauvegarder tout le contenu du répertoire home/ de l'utilisateur non-privilégié, dans lequel tous les fichiers de configuration sont stockés tandis que Timeshift pourrait s'avérer utile pour sauvegarder le file system / le vps lui-même. |
| Exposition du socket Docker | Le socket docker est accessible à tout utilisateur non-privilégié faisant partie du groupe "docker". Ce choix de fonctionnement est justifié par le fait que nous n'utilisons pas un utilisateur faisant partie du groupe "sudo" (soit le groupe privilégié) pour des raisons de sécurité, or nous avions tout de même besoin de pouvoir utiliser la commande "docker" en mode non-privilégié pour ne pas devoir constamment basculer sur un utilisateur privilégié à la moindre opération. | Une fois l'infrastructure stable et en place, le socker pourrait à nouveau être uniquement accessible aux utilisateurs privilégiés. |
| Injections SQL/XSS | Des mesures de protection contres ces attaques n'ont pas été adoptées étant donné qu'il n'y a pas d'utilisateurs sur notre infrastructure, donc le temps investi pour mettre en place cette sécurité n'aurait pas été rentabilisé. | Procéder à du filtrage des données soumises par les utilisateurs via un formulaire servi par notre serveur web. |
| Données utilisateurs non chiffrées | Les fichiers présents dans les différents répertoirs home/ sur le file system ne font pas appel à un système de chiffrement. Cela n'a pas été fait car le VPS n'offrait pas ce service par défaut comme certaines distributions Linux le proposent lors de l'installation (ce qui simplifie grandement la tâche) et le faire manuellement est une opération fastidieuse pouvant venir avec son lot de problèmes et il a été estimé que dans ce cadre-ci, l'énergie dépensée à le faire ne serait pas rentabilisée étant donné que notre infrastructure sert purement à des fins d'apprentissage et supposément ne sera jamais mise à la disposition de vrais utilisateurs. | Chiffrer la partition du VPS avec LUKS ou encore utiliser ecryptfs. |
| Images Docker compromises ou obsolètes | Notre infrastructure repose sur l'utilisation d'images Docker. Celles-ci pourraient être trafiquées ou même corrompues et donc apporteraient leur lot de vulnérabilités. | Mise en place d'un mécanisme visant à assurer l'authenticité des images Docker utilisées. Il existe des outils comme Clair, Trivy, etc. permettant de remplir cette fonction. |
| Fuites de données par des fichiers .env | Si un fichier .env est rendu public, cela pourrait compromettre la sécurité de l'infrastructure étant donné que ces fichiers contiennent bien souvent des informations ou même des clés d'accès en clair. | Configurer le repository Git de sorte à ce qu'il ignore les fichiers .env, rendre le remote repository privé au lieu de public et faire vérifier un commit par plusieurs personnes avant son uploade sur le remote repository |
| Spam ou phishing par mail | Des mails malveillants pourraient être envoyés sur le serveur mail de l'infrastructure, un "employé" pourrait se faire avoir et entrer sur un formulaire des données confidentielles. | Configurer une whitelist de domaines mail, renforcer SpamAssassin, interdire tout mail venant d'un open relay. |
| Attaque DDoS | Les attaques DDoS restent aujourd'hui un problèe majeur pour beaucoup d'infrastructures à faibles moyens et donc avec un manque de ressources. Dans notre cas, le manque de ressources fait que nous n'avons pas pu étendre notre infrastructure au-delà de 2 VPS, eux-mêmes aux ressources limitées et que nous sommes donc vulnérables aux attaques DDoS. | Avoir recours à des machines plus puissantes, assurer la redondance de l'infrastructure. |
| Exposition de la base de données | Si le port de connexion à la base de donnée venait à être exposé sur internet, cela poserait un risque pour les données qu'elle contient. | Assurer le chiffrement des données dans la base de données et assurer que la base de donnée ne puisse être accédée qu'en interne. |
| Brute-force du service mail | Le service mail pourrait être ciblé par des attaques brute-force. | Instaurer un système anti-robot, bannir les adresses IP qui tentent de se connecter trop souvent et trop vite au service. |
| Vulnérabilités des services exposés | Les services dont un ou plusieurs ports sont exposés sur internet pourraient être sujets à des failles. Pour palier à ce problème, le meilleur moyen est de mettre fréquemment à jour les différents programmes que nous utilisons afin de corriger les éventuelles failles. Dans notre cas, les images Docker utilisées sont les dernières versions disponibles. Quant au file system, les packages sont quant à eux les derniers pour Debian, or Debian utilise des packages plus anciens pour assurer sa stabilité. | Faire des mises à jour fréquemment, quitte à les automatiser. Si les packages trop anciens sont problématiques, mettre à jour Debian ou alors changer de distribution pour une qui utilise des packages plus récents. |

### B. Disaster Recovery Plan

#### i. Objectifs

**Recovery Point Objective:** 30 minutes.  
Puisque notre infrastructure utilise notamment un service mail, nous considérons que c'est une durée acceptable de perte de données pour notre infrastructure. Cependant, celle-ci n'ayant pas de réels utilisateurs, cela ne sera pas problématique si ce temps est dépassé.
**Recovery Time Objective:** 3 heures.  
Notre infrastructure étant relativement petite, une durée maximale de trois heure pour restaurer son entièreté devrait être suffisante. si nous devions repartir de 0, il faudrait d'abord une bonne demi-heure voir plus pour configurer une machine sous Debian puis ensuite mettre à jour ses packages, ajouter un utilisateur non-privilégié, installer les outils dont nous avons besoin.

Une fois le file system Debian prết, il faut lancer notre infrastructure. Nos images sont pour la majorité disponibles sur Docker hub donc nous pourrons simplement les pull (estimons une dizaine de minutes), or les Dockerfile ou les différents compose.yml ne sont quant à eux sauvegardés nulle part, donc nous devrons les recréer de toute pièce. Cela passera pas des essais et erreurs constants et peut prendre plus ou moins longtemps en fonction de si la personne s'occupant de restaurer l'infrastructure connaissait bien l'ancienne.

On peut donc compter un temps de restauration satisfaisant allant autour des trois heures. Il n'est pas à exclure que ce temps visé soit dépassé en fonction de si nous rencontrons des difficultés.

#### ii. Risques couverts

- Perte totale ou partielle du serveur (incendie, panne matérielle) ;
- Compromission par ransomware ou attaque critique ;
- Effacement accidentel (humain) ;
- Défaillance de services tiers critiques (ex : DNS, email, cloud de sauvegarde).

#### iii. Mesures préventives

1. Sauvegardes régulières
   - Des fichiers de configuration des services et données critiques :
     - Service mail ;
     - Service web ;
     - Service DNS...
   - De la configuration de l'infrastructure Docker complète :
     - docker-compose.yml ;
     - Dockerfile ;
     - Volumes Docker...
2. Test de restauration réguliers
   - Réaliser sur une infrastructure dédiée des tests de restauration qui consisteraient à partir de zéro et lancer le tout avant expiration du RTO.
3. Documenter
   - Avoir de la documentation claire, compréhensible, à jour et de préférence versionnée sur la procédure de lancement de l'infrastructure ;
   - Mettre en place des accès d'urgence via SSH.
4. Image de l'infrastructure préconfigurée
   - Utiliser une image de l'OS pour tout relancer sur quasiment n'importe quelle machine en un temps relativement rapide.

#### iv. Procédures de reprise

1. Évaluation  
    - Évaluer l'ampleur des dégâts ;  
    - Notifier les différents intervenants, aussi bien internes qu'externes ;  
    - Prise de décision quant au fait de restaurer partiellement ou entièrement l'infrastructure.  
2. Reprise  
    - Redéploiement de l’infrastructure
        - Nouveau VPS ou serveur dédié ;
        - Installation minimale (Debian, Docker, fail2ban, etc.) ;
        - Déploiement via docker-compose.  
    - Restauration des données
        - Restaurer les différents volumes Docker s'il y en a ;
        - Vérifier l'intégrité des données via des hash ou autres tests applicatifs.

#### v. Surveillance continue

- Alertes automatisées (fail2ban, UptimeRobot, Prometheus) ;
- Vérification quotidienne des sauvegardes ;
- Audit mensuel de la procédure de reprise.

## 4.1.6 Amélioration continue

Pour conclure, voici quelques suggestions d'amélioration continue qui pourraient être mises en place dans un but de parfaire notre stratégie en cas d'attaque sur l'infrastructure :
- Mettre en place un tableau de sécurité / une interface centrale afin de centraliser l'état des sauvegardes, des mises à jour, des incidents ;
- Effectuer les tests réguliers de restauration mentionnés de multiples fois dans ce document ;
- Renforcer la gestion secrets en se passant de fichiers .env pour utiliser des Docker Secrets ;
- Mettre en place un système permettant la détection d'anomalies afin de renfocer l'anticipation d'attaques ;
- Instaurer un processus de mises à jour des différents éléments sollicités par l'infrastructure (images, programmes etc.) ;
- Documenter de façon consciencieuse et claire les procédures et protocoles à suivre lorsqu'une situation spécifique se présente ;
- Former le "personnel" afin de le mettre au courant des bonnes pratiques actuelles.