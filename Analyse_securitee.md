# Analyse de Sécurité
Thomas CISERANE: ShiSui97x

Nathan Colson : NathanColson

## Schéma réseau de l’infrastructure

![Schéma réseau](https://github.com/NathanColson/ADMIN-2/blob/thomas/analyse_securitee_schema_reseau.drawio.png?raw=true)

## 4.1.1. Identification des biens

Dans le cadre de notre infrastructure (mise en place entre le TP3 et le TP7), plusieurs biens critiques ont été identifiés. Ces biens sont répartis entre couches hôtes (VPS) et couches conteneurisées (Docker), et sont essentiels au bon fonctionnement, à la confidentialité et à l’intégrité des services.

### Liste des biens à protéger

| Type de bien        | Détail                                                                |
|---------------------|-----------------------------------------------------------------------|
| VPS                 |     |
| Images Docker       |     |
| Service DNS         |     |
| Service Web         |     |
| Service Mail        |     |
| Fichiers de config  |     |
| Données utilisateurs|     |
| Accès SSH           |     |



## 4.1.3 Analyse des risques 

### Tableau des risques

| #  | Menace                          | Probabilité | Impact | Estimation du risque | Contre-mesure                                                                 |
|----|---------------------------------|-------------|--------|-----------------------|------------------------------------------------------------------------------------------------|
| 1  | **Perte de données** (panne matérielle, incendie, etc.) | Moyenne     | Fort   | Élevé                 | ✅ **À faire** : Mettre en place des backups hors site (ex: AWS S3, BorgBase) et tester la restauration.          |
| 2  | **Exposition du socket Docker** (accès non sécurisé) | Moyenne     | Fort   | Élevé                 | ✅ **Déjà fait** : Utilisation d’utilisateurs non-root.<br>⚠️ **À renforcer** : Restreindre les permissions du socket Docker (`chmod 660 /var/run/docker.sock`). |
| 3  | **Injections SQL/XSS** (Service Web/PHP)          | Moyenne     | Fort   | Élevé                 | ✅ **Déjà fait** : Environnements isolés via Docker.<br>⚠️ **À faire** : Validation des entrées, requêtes paramétrées, WAF (ex: ModSecurity). |
| 4  | **Images Docker obsolètes/vulnérables** (nginx, PHP, MariaDB) | Forte       | Moyen  | Moyen                 | ✅ **Déjà fait** : Utilisation d’images officielles.<br>⚠️ **À faire** : Scanner régulièrement avec Trivy/Clair, activer les mises à jour automatiques. |
| 5  | **Fuites de données via les fichiers .env**       | Moyenne     | Fort   | Élevé                 | ✅ **Déjà fait** : Utilisation de fichiers .env.<br>⚠️ **À faire** : Vérifier qu’ils ne sont pas commit dans Git, permissions `600`, chiffrement (ex: Docker Secrets). |
| 6  | **Spam/Phishing via le service Mail** (faux négatifs de SpamAssassin) | Moyenne     | Moyen  | Moyen                 | ✅ **Déjà fait** : SPF/DKIM/DMARC configurés.<br>⚠️ **À faire** : Optimiser SpamAssassin, ajouter Rspamd ou greylisting. |
| 7  | **Attaque DDoS** (sur le service Web ou Mail)     | Moyenne     | Moyen  | Moyen                 | ✅ **Déjà fait** : Fail2ban pour SSH.<br>⚠️ **À faire** : Activer le rate limiting dans nginx, utiliser Cloudflare. |
| 8  | **Exposition de MariaDB** (accès non sécurisé)    | Faible      | Fort   | Moyen                 | ✅ **Déjà fait** : Isolation dans Docker.<br>⚠️ **À faire** : Vérifier que le port n’est pas exposé sur Internet, utiliser un réseau Docker interne. |
| 9  | **Brute-force sur le service Mail** (SMTP, IMAP) | Faible      | Moyen  | Faible                | ✅ **Déjà fait** : Fail2ban actif.<br>⚠️ **À faire** : Limiter les tentatives d’authentification côté service Mail (ex: Postfix). |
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
| **Éléments informatiques** | Mise en place d’un WAF (ModSecurity) pour le service Web                         | 3, 10                 | Moyen    | Élevée         | À implémenter    | Configuration ModSecurity, règles mises à jour via OWASP CRS.                                |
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
  - **Monitoring** : Alertes en cas d’échec de backup (ex: Cronitor).  

#### **3. Éléments informatiques**
- **WAF (ModSecurity)** :  
  - **Objectif** : Bloquer les injections SQL/XSS et attaques OWASP Top 10.  
  - **Actions** :  
    - Intégration de ModSecurity dans le conteneur nginx.  
    - Utilisation des règles OWASP Core Rule Set (CRS).  
  - **Complexité** : Configuration des règles pour éviter les faux positifs.  
  - **Maintenance** : Mises à jour mensuelles des règles CRS.  

- **Chiffrement des secrets (.env)** :  
  - **Objectif** : Éviter l’exposition des mots de passe et clés API.  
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
   - Isolation de MariaDB (éviter l’exposition en cas de faille Docker).  

3. **Priorité Moyenne** :  
   - Mises à jour automatiques (RenovateBot).  
   - Optimisation de SpamAssassin (ajout de Rspamd).  

4. **Long terme** :  
   - Migration vers Rootless Docker (réduction de la surface d’attaque).  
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
