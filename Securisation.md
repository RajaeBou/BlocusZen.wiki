# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

 **Le code source** (frontend React, backend Node/Express) :
  - Il est versionné sur GitHub et déployé via Docker. Seuls les développeurs du groupe y ont accès pour éviter les modifications non autorisées ou la divulgation.

 **La base de données (MongoDB)** :
  - Contient les données personnelles des utilisateurs (nom, université, sessions d’étude, messages...). Ces données doivent rester privées (confidentialité), exactes (intégrité) et toujours disponibles pour l’usage prévu.
  - L'accès aux routes API est protégé par l’authentification Firebase.
  - Seules les données utiles sont retournées dans les réponses (pas d’excès de données sensibles).

 **Serveur**:
  - Mise en place d’un pare-feu (UFW) et **Fail2Ban** pour bloquer les tentatives d'intrusion.(pas encore)
  - Seuls les ports **80 et 443** sont ouverts via NGINX, le reste est fermé.
  - Utilisation de **certificats HTTPS Let’s Encrypt** pour chiffrer les échanges.
  - Accès SSH protégé par une clé privée .




## 1.2 Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

| Élément        | Menace                          | Probabilité | Impact | Risque |
|----------------|----------------------------------|-------------|--------|--------|
| Code source    | Accès non autorisé (vol ou altération) | Moyenne     | Élevé  | Élevé  |
| Base de données| Fuite de données (injection, accès direct) | Moyenne | Élevé  | Élevé  |
| Base de données| Perte de données                | Moyenne     | Élevé  | Élevé  |
| Serveur VPS    | Intrusion ou contrôle total     | Faible      | Très élevé | Élevé  |
| Serveur VPS    | Déni de service (DDoS)          | Faible      | Moyen  | Moyen  |
| Utilisateur    | Usurpation d'identité (token falsifié) | Faible | Élevé  | Moyen  |
| Application Web| XSS ou injection de données     | Moyenne     | Moyen  | Moyen  |

## 1.3 Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

| Menace identifiée               | Contre-mesure(s) mise(s) en place                                  | Implémentée ? | Détails de configuration |
|--------------------------------|--------------------------------------------------------------------|----------------|---------------------------|
| Accès non autorisé au code     | Repo GitHub privé ou contrôlé                                     | ✅              | Accès restreint au groupe |
| Fuite de données MongoDB       | Auth via Firebase + Mongo non exposée en public                   | ✅              | verifyToken.js + réseau Docker(crush pour le moment) |
| Perte de données               | Possibilité de script de backup                                   | ⚠️ Partiel     | Sauvegarde manuelle via Mongo |
| Intrusion sur le VPS           | Fail2Ban + ports limités + firewall actif                         | ✅              | Ports 80/443, clé SSH     |
| DDoS                           | Protection passive (fail2ban + pare-feu)                          | ✅              | Limite de connexions      |
| Accès non autorisé avec un faux jeton            | Firebase Auth avec vérification serveur                           | ✅              | Middleware `verifyToken.js` |

## 1.4 Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? Quel est votre interprétation des résultats et quelles mesures ont alors été mises en place ?]

La surveillance de l’application repose sur plusieurs éléments :

-  **Logs serveur** : journalisation des erreurs backend dans les conteneurs Docker (access logs, errors).
-  **Firebase console** : détection de connexions suspectes, ou connexions multiples.
-  **Docker logs** : surveillance via `docker logs` pour le service NGINX.
-  **Fail2Ban** : journalise les tentatives de connexion bloquées sur le serveur VPS.

## 1.5 Diagramme de flux de données

Utilisateur (navigateur) → NGINX (HTTPS) → backend Express (via JWT vérifié) → MongoDB (réseau interne Docker)

# 2. Sécurisation

[Tout ce qui a été mis en place pour sécuriser l'application, le serveur, la DB, ... ]
- Authentification via Firebase : sécurisation des comptes utilisateurs avec email + mot de passe, gestion centralisée des tokens JWT.
- Middleware `verifyToken.js` dans Express : vérifie chaque requête API en validant le token Firebase, empêchant tout accès non autorisé.
-  Gestion des rôles : seules les personnes connectées peuvent créer/supprimer des sessions, envoyer des messages, consulter les profils, etc.
-  Restrictions d'accès selon les droits (ex: seul l'organisateur peut supprimer une session).

**Serveur (VPS)**
-  Accès SSH uniquement via clé privée ).
-  Pare-feu UFW activé : seuls les ports 22 (SSH), 80 (HTTP) et 443 (HTTPS) sont ouverts.
-  Déploiement via Docker pour isoler les services (frontend, backend, MongoDB, NGINX) dans des conteneurs séparés.
-  Pas d’accès direct au backend ou à la DB depuis Internet (seul NGINX est exposé).

# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]













