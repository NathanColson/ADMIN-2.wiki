# Analyse de Sécurité
Thomas CISERANE: ShiSui97x

Nathan Colson : NathanColson

## Schéma réseau de l'infrastructure

![Schéma réseau](https://github.com/NathanColson/ADMIN-2/blob/thomas/analyse_securitee_schema_reseau.drawio.png?raw=true)

## 4.1.1. Identification des biens

Dans le cadre de notre infrastructure (mise en place entre le TP3 et le TP7), plusieurs biens critiques ont été identifiés. Ces biens sont répartis entre couches hôtes (VPS) et couches conteneurisées (Docker), et sont essentiels au bon fonctionnement, à la confidentialité et à l'intégrité des services.

### Liste des biens à protéger

| Type de bien         | Détail |
|----------------------|--------|
| **VPS**                  | Hôte principal supportant toute notre infrastructure, perte ou compromission = arrêt complet des services. Il contient les accès root, les fichiers sensibles (clés SSH, fichiers .env, etc.) et fait tourner Docker; sans VPS nous n'avons littéralement plus rien. |
| **Fichiers Docker**        | Contiennent le code, les dépendances des services, les ports exposés, volumes, bind mounts, réseaux, etc. Ils sont le cœur de notre infrastructure car sans eux, nous n'avons plus de services. |
| **Service DNS**          | Gère la résolution de noms de domaine associés à l’infrastructure, il est le point d'entrée de tout le trafic réseau. |
| **Service Web**          | Fournit l’interface utilisateur et les fonctionnalités du site web. Bien qu'il soit une cible classique d'attaques, s'il est compromis l'accès au site de l'entreprise sera indisponible. |
| **Service Mail**         | Permet l’envoi et la réception de courriels via des services SMTP/IMAP. S'il est compromis, il pourrait être utilisé comme `Open Relay` pour du spam, du phishing, ou capter des infos sensibles. |
| **Fichiers de config**   | Contiennent les paramètres et secrets nécessaires à la configuration des services (ex: fichiers .env, fichiers .conf, fichiers .zone, etc.) |
| **Données utilisateurs** | Infos potentiellement sensibles (identifiants, emails, contenus) qui doivent être protégées pour garantir la confidentialité des utilisateurs et respecter le RGPD. |
| **Accès SSH**            | Point d’entrée pour l’administration distante du VPS. En cas d'accès non autorisé, l'ensemble de l'infrastructure est exposé. |

## 4.1.2 Vulnérabilités et menaces

Les vulnérabilités et potentielles menaces ont été identifiées à partir des biens cités plus haut. Bien que certaines vulnérabilités aient déjà été anticipées (cf. configuration SSH et firewall), elles sont listées ici dans un souci d’exhaustivité.

### VPS

#### Vulnérabilités
- **Mises à jour système manquantes** : un système non patché peut contenir des failles connues (CVE) exploitables.
- **Ports inutiles ouverts**
- **Accès SSH mal configuré** : en l’absence d’une politique stricte (authentification par clés, fail2ban), le serveur serait vulnérable aux attaques bruteforce.
- **Services tournant en root** : certains services lancés avec des privilèges trop élevés pourraient être détournés.
- **Logs insuffisants ou non surveillés** : absence de journalisation ou de monitoring pourrait retarder la détection d’un incident.

#### Menaces associées
- **Escalade de privilèges** : via une faille kernel ou un process mal isolé, un attaquant peut obtenir les droits root.
- **Déni de service (DoS)** : par surcharge réseau ou exploitation d’une vulnérabilité système, le VPS devient inutilisable.
- **Prise de contrôle complète** : via SSH compromis ou une faille RCE, l’attaquant accède à tous les services déployés.
- **Altération ou vol de données sensibles** : accès aux fichiers de config, données en clair, credentials dans `/etc` ou montés via volumes.
- **Pivot vers d’autres cibles** : une fois le VPS compromis, il peut servir de point de rebond pour attaquer d’autres infrastructures.

#### Base de la réflexion (Enjeux liés CIA)
- **Confidentialité** : accès aux fichiers sensibles, secrets de config, clés privées.
- **Intégrité** : modification des services ou des configurations sans détection.
- **Disponibilité** : si le VPS tombe, tout s’effondre.

### Docker

#### Vulnérabilités
- **Images non sécurisées** : si une image provient d’une source non fiable ou n’est pas régulièrement mise à jour, elle peut embarquer des failles ou malwares.
- **Absence de contrôle des dépendances** : des bibliothèques vulnérables à l’intérieur des images peuvent être exploitées (ex : CVE dans une librairie PHP ou nginx).
- **Volumes montés en clair** : exposition potentielle de fichiers sensibles de l’hôte dans les conteneurs.
- **Conteneurs avec privilèges élevés** : si le flag `--privileged` est utilisé, le conteneur peut échapper à l’isolement.
- **Réseaux inter-conteneurs non isolés** : si tous les services sont sur le même bridge réseau Docker, une compromission d’un conteneur peut contaminer les autres.

#### Menaces associées
- **Escalade latérale** : compromission d’un conteneur → rebond vers d’autres conteneurs ou vers l’hôte.
- **Exécution de code malveillant** : via une image corrompue ou un script injecté dans un conteneur.
- **Fuite d’informations sensibles** : si des volumes montés contiennent des credentials, logs ou secrets.
- **Utilisation comme point d’accès pour un botnet** : un conteneur compromis peut lancer des scans réseau, des attaques DoS ou être utilisé pour miner de la crypto.

#### Enjeux liés (CIA)
- **Confidentialité** : données internes exposées si isolation rompue.
- **Intégrité** : si les images sont altérées, tout le service peut être compromis.
- **Disponibilité** : un conteneur instable ou attaqué peut impacter tout le service (voire faire tomber le daemon Docker).



## 4.1.3 Analyse des risques 

### Tableau des risques

| #  | Menace                          | Probabilité | Impact | Estimation du risque | Contre-mesure                                                                 |
|----|---------------------------------|-------------|--------|-----------------------|------------------------------------------------------------------------------------------------|
| 1  | **Perte de données** (panne matérielle, incendie, etc.) | Moyenne     | Fort   | Élevé                 | ✅ **À faire** : Mettre en place des backups hors site (ex: AWS S3, BorgBase) et tester la restauration.          |
| 2  | **Exposition du socket Docker** (accès non sécurisé) | Moyenne     | Fort   | Élevé                 | ✅ **Déjà fait** : Utilisation d'utilisateurs non-root.<br>⚠️ **À renforcer** : Restreindre les permissions du socket Docker (`chmod 660 /var/run/docker.sock`). |
| 3  | **Injections SQL/XSS** (Service Web/PHP)          | Moyenne     | Fort   | Élevé                 | ✅ **Déjà fait** : Environnements isolés via Docker.<br>⚠️ **À faire** : Validation des entrées, requêtes paramétrées, WAF (ex: ModSecurity). |
| 4  | **Images Docker obsolètes/vulnérables** (nginx, PHP, MariaDB) | Forte       | Moyen  | Moyen                 | ✅ **Déjà fait** : Utilisation d'images officielles.<br>⚠️ **À faire** : Scanner régulièrement avec Trivy/Clair, activer les mises à jour automatiques. |
| 5  | **Fuites de données via les fichiers .env**       | Moyenne     | Fort   | Élevé                 | ✅ **Déjà fait** : Utilisation de fichiers .env.<br>⚠️ **À faire** : Vérifier qu'ils ne sont pas commit dans Git, permissions `600`, chiffrement (ex: Docker Secrets). |
| 6  | **Spam/Phishing via le service Mail** (faux négatifs de SpamAssassin) | Moyenne     | Moyen  | Moyen                 | ✅ **Déjà fait** : SPF/DKIM/DMARC configurés.<br>⚠️ **À faire** : Optimiser SpamAssassin, ajouter Rspamd ou greylisting. |
| 7  | **Attaque DDoS** (sur le service Web ou Mail)     | Moyenne     | Moyen  | Moyen                 | ✅ **Déjà fait** : Fail2ban pour SSH.<br>⚠️ **À faire** : Activer le rate limiting dans nginx, utiliser Cloudflare. |
| 8  | **Exposition de MariaDB** (accès non sécurisé)    | Faible      | Fort   | Moyen                 | ✅ **Déjà fait** : Isolation dans Docker.<br>⚠️ **À faire** : Vérifier que le port n'est pas exposé sur Internet, utiliser un réseau Docker interne. |
| 9  | **Brute-force sur le service Mail** (SMTP, IMAP) | Faible      | Moyen  | Faible                | ✅ **Déjà fait** : Fail2ban actif.<br>⚠️ **À faire** : Limiter les tentatives d'authentification côté service Mail (ex: Postfix). |
| 10 | **Vulnérabilités dans les services exposés** (nginx, PHP) | Moyenne     | Fort   | Élevé                 | ✅ **Déjà fait** : Ports sécurisés.<br>⚠️ **À faire** : Mises à jour automatiques, monitoring CVE (ex: RenovateBot). |

---

### Explications des risques prioritaires

#### 1. Perte de données
- **Impact** : Sans backups hors site, une panne matérielle (comme en mars 2021) entraînerait une perte totale.
- **Contre-mesure** : Utilisez des outils comme `Rclone` pour synchroniser les backups vers un cloud.

#### 3. Injections SQL/XSS
- **Risque résiduel** : Même avec Docker, une faille dans le code PHP pourrait être exploitée.
- **OWASP** : A03:2023 (Injection) – À combattre avec des ORM comme Doctrine ou Eloquent.

#### 5. Fuites de données via .env
- **Exemple** : Un `.env` commité par erreur sur GitHub exposerait les identifiants de la base de données.
- **Solution** : Utiliser un `.gitignore`, et des outils comme `git-secrets` pour détecter les fuites.

#### 7. Attaque DDoS
- **Impact** : Une surcharge du serveur nginx rendrait le site indisponible.
- **Solution** : Cloudflare offre une protection DDoS gratuite et cache statique.

#### 10. Vulnérabilités dans nginx/PHP
- **Exemple** : Une CVE non patchée dans une version obsolète de PHP permettrait une RCE (Remote Code Execution).
- **OWASP** : A06:2023 (Vulnerable Components) – Mettre à jour régulièrement.

---

### Priorisation recommandée

- **Élevé** (1, 3, 5, 10) : Backups, sécurisation du code Web, protection des fichiers .env, mises à jour critiques.
- **Moyen** (4, 6, 7, 8) : Optimisation des images Docker, renforcement du service Mail, isolation de MariaDB.
- **Faible** (9) : Le brute-force sur Mail est déjà bien mitigé par fail2ban.


## 4.1.4 Contre-mesures

### **Tableau des contre-mesures priorisées**

| **Catégorie**          | **Contre-mesure**                                                                 | **Risque(s) ciblé(s)** | **Coût** | **Complexité** | **Statut**       | **Documentation/Maintenance**                                                                 |
|-------------------------|-----------------------------------------------------------------------------------|-------------------------|----------|----------------|------------------|-----------------------------------------------------------------------------------------------|
| **Personnes**           | Formation à la sécurité DevOps (Docker, gestion des clés SSH, .env)              | 5, 10                  | Faible   | Moyenne        | À planifier      | Guide interne, revues trimestrielles.                                                        |
| **Éléments physiques**  | Backup hors site automatisé (ex: AWS S3 + Rclone)                                | 1                      | Moyen    | Faible         | À implémenter    | Scripts de backup, tests de restauration semestriels.                                         |
| **Éléments informatiques** | Sécurisation avancée du socket Docker (RBAC avec Rootless Docker)                | 2                      | Faible   | Moyenne        | Partiellement fait | Documentation Docker, audit mensuel des permissions.                                          |
| **Éléments informatiques** | Mise en place d'un WAF (ModSecurity) pour le service Web                         | 3, 10                 | Moyen    | Élevée         | À implémenter    | Configuration ModSecurity, règles mises à jour via OWASP CRS.                                |
| **Éléments informatiques** | Chiffrement des fichiers .env avec Docker Secrets ou Vault                       | 5                      | Faible   | Moyenne        | À implémenter    | Documentation HashiCorp Vault, rotation des clés trimestrielle.                              |
| **Éléments informatiques** | Isolation de MariaDB dans un réseau Docker privé                                 | 8                      | Faible   | Faible         | Partiellement fait | Documentation Docker Compose, vérification annuelle des règles réseau.                       |
| **Éléments informatiques** | Activation du rate limiting (nginx) + Cloudflare pour atténuation DDoS          | 4, 7                  | Faible   | Moyenne        | Partiellement fait | Monitoring Grafana, revue des logs hebdomadaire.                                              |
| **Éléments informatiques** | Mises à jour automatiques des images Docker (RenovateBot)                        | 4, 10                 | Faible   | Moyenne        | À implémenter    | Pipeline CI/CD, notifications des CVE via GitHub.                                             |

---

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
