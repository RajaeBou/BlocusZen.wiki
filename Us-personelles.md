# Résumé coaching 5.b
```diff
+ Chaque étudiant a bien décrit entièrement et soigneusement sa User story personnelle, comme attendu. 
+ Chaque étudiant indique ici quelle est sa US personnelle et indique le lien pour pouvoir accéder à sa description.
```

Pour rappel, les **US individuelles**, à valider avec un coach, sont :
* spécifiques à votre projet (pas générique comme une page de login ou de changement de mot de passe par exemple)
* "intéressantes", c'est-à-dire qui fait intervenir des compétences pertinentes, avec backend et frontend
* pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)
* décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences
* relativement prioritaires, pour qu'elle soit réalisées tôt dans le projet
* pour lesquelles l'analyse et le testing seront particulièrement soignés
* pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)
(voir : https://github.com/EphecLLN/Dev-Web-2024/wiki/US-personelles-videos)

Pour rappel, une **US analysée** comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code ou numéro ou nom unique permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un (et un seul) ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également (probablement dans le gestionnaire de tâches) avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, ...
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté

# 1. Liste des US personnelles par étudiant avec les liens pour y accéder

https://github.com/RajaeBou/BlocusZen/wiki/Epic-Us-Backlog#3-user-stories-

## US0 - Authentification avec Firebase

En tant qu'étudiant·e, je souhaite m'inscrire et me connecter via Firebase afin de sécuriser l'accès à mes données personnelles.

### Valeur : Sécurisation de l'accès aux données utilisateurs.

### Critères d'acceptation :

* L'utilisateur peut s'enregistrer via e-mail/password

* Il peut se connecter/déconnecter

* Un token Firebase est utilisé pour les appels API

### Tâches techniques :

* Configuration Firebase Auth

* Frontend : LoginRegister.js

* Middleware backend pour vérifier le token (verifyToken.js)

* En-tête Authorization : Bearer

## US1 - Planification de mes sessions d'étude

En tant qu'étudiant·e, je souhaite créer, voir et supprimer mes sessions d'étude afin de mieux m'organiser pendant le blocus.

### Valeur : Aide à la gestion du temps de travail

### Critères d'acceptation :

* Un formulaire permet de planifier une session (date, heure, visibilité)

* L'utilisateur peut voir toutes ses sessions

* Il peut supprimer une session

### Tâches techniques :

* Modèle MongoDB StudySession

* Routes : POST /api/sessions, GET /api/sessions/my, DELETE /api/sessions/:id

* Frontend : composants MesSessions.js, SessionForm.js


## US2 - Trouver un binôme

En tant qu'étudiant·e, je souhaite voir les sessions publiques d'autres étudiants afin de m'y joindre et étudier ensemble.

### Valeur : Faciliter l'étude en binôme

### Critères d'acceptation :

* Une page liste les sessions publiques

* On peut envoyer une invitation

* On peut accepter/refuser une invitation

### Tâches techniques :

* Modèle Invite, routes /api/invites

* GET /api/sessions/public

* Frontend : TrouverBinome.js, Invitation.js

## US3 - Participer à une session en direct

En tant qu'étudiant·e, je souhaite participer en direct à ma session d'étude avec prise de notes, IA, et appel vidéo.

### Valeur : Améliorer la concentration en direct

### Critères d'acceptation :

* Minuteur affiché et mis à jour automatiquement

* Espace pour noter des remarques

* Appel audio/vidéo possible (si session publique)

### Tâches techniques :

* WebRTC ou Web API pour appel

* Route GET /api/liveSessions/:id

* PUT /api/liveSessions/:id/note

* Composant React : SessionLive.js, VideoChat.js

## US4 - Recevoir une notification avant la session

En tant qu'étudiant·e, je souhaite recevoir une notification 30 minutes avant chaque session afin de ne pas l'oublier.

### Valeur : Rappel utile et automatique

### Critères d'acceptation :

* Notification automatique 30 min avant

* Visible dans l'interface Notifications.js

### Tâches techniques :

## US5 - Partager et consulter des synthèses

En tant qu'étudiant·e, je souhaite partager des synthèses de cours et consulter celles des autres.

### Valeur : Mutualisation des ressources

### Critères d'acceptation :

* Upload de fichier (PDF)

* Liste des fichiers par matière

* Téléchargement

### Tâches techniques :

* Route POST /api/synthese avec Multer

* GET /api/synthese

## US6 - Gérer mon profil étudiant

En tant qu'étudiant·e, je souhaite créer et modifier mon profil afin qu'il soit visible lors des recherches de binômes.

### Valeur : Renforce la confiance et la mise en relation

### Critères d'acceptation :

* Formulaire de création/modification du profil

* Affichage public du profil dans /profile/:id

### Tâches techniques :

* Modèle MongoDB UserProfile

* Routes POST /api/user-profile, GET /api/user-profile/me, GET /api/user-profile/:id

* Frontend : ProfileForm.js, ProfilePage.js









































