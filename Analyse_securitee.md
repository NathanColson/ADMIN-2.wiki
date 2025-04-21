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
