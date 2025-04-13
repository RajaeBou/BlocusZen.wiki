# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

 Étudiant connecté
### Description :
L’utilisateur principal de la plateforme. C’est un étudiant du supérieur en période de blocus qui souhaite mieux s’organiser, trouver un binôme d’étude, se motiver, et suivre ses progrès.

### Besoins :

* Ajouter ses propres sessions d’étude.

* Trouver un partenaire d’étude via les sessions publiques.

* Participer à des sessions avec appel vidéo, prise de notes, IA.

* Être notifié des rappels de session.

* Consulter ses sessions passées et ses progrès.

* Modifier son profil, voir ceux des autres.

### Droits d’accès :

* Accès complet à toutes les fonctionnalités du site web après authentification via Firebase.

* Lecture/écriture sur ses propres données.

* Lecture sur les sessions publiques.

 Administrateur (optionnel pour MVP)
Description :
Ce rôle pourrait être ajouté plus tard pour surveiller les usages, modérer certains contenus (notes, messages), ou gérer la base de données.

Besoins :

* Voir toutes les sessions.

* Supprimer une session abusive.

* Visualiser l'activité de la plateforme.

* Droits d’accès :

* Accès complet à toutes les données en lecture.

* Accès à certaines actions d’administration.

# 2. EPICs
### EPIC 0 – Authentification & Gestion de compte
Description :
Cette fonctionnalité permet aux utilisateurs de s’inscrire, se connecter et de sécuriser l’accès à leurs données personnelles via Firebase. Elle inclut également la gestion du profil utilisateur avec les informations complémentaires (université, niveau, filière…).

### EPIC 1 – Gérer mes sessions d’étude (Rajae)
Description :
Objectif : Permettre à l’étudiant de s’organiser efficacement en planifiant ses sessions d’étude (privées ou publiques), en les visualisant dans un calendrier et en évitant les chevauchements.
Cela inclut les rappels, le statut des sessions (à venir, en cours, terminées) et la gestion de l’historique.

### EPIC 2 – Trouver un binôme et collaborer en session publique (Hassan)
Objectif : Offrir un espace collaboratif où les étudiants peuvent rejoindre ou créer des sessions publiques, discuter via chat/audio/vidéo, partager leur écran et s’entraider pendant le blocus.

### EPIC 3 – Participer à une session en direct
Objectif : Lorsqu’une session est en cours, l’étudiant peut la rejoindre dans un espace dédié incluant un minuteur, une zone de prise de notes, un coin IA pour motivation ou aide, et les outils de collaboration si c’est une session publique.

### EPIC 4 – Notifications et rappels intelligents
Objectif : Notifier l’étudiant avant ses sessions (30 min, 2 min), prévenir en cas de conflits horaires, et rappeler les sessions récurrentes ou importantes.

### EPIC 5 – Gestion du profil étudiant
Objectif : Permettre à l’étudiant de compléter son profil (nom, filière, université, niveau), voir les profils publics des autres, et ajuster sa visibilité (publique ou privée).
Faciliter la communication et la collaboration entre étudiants pendant la période de blocus. Cet EPIC permet aux utilisateurs de s’envoyer des messages privés, de consulter leurs conversations passées, et de s’inviter mutuellement à des sessions d’étude collectives. Il contribue à renforcer le sentiment de communauté et à sortir de l’isolement.

### EPIC 5 – Consulter des synthèses de cours
Objectif : Offrir aux étudiants un espace pour consulter les résumés/synthèses postés par d’autres, avec filtres (matière, université, année, mots-clés), pour mieux réviser.

### EPIC 6 – Gestion du profil étudiant
Objectif : Permettre à l’étudiant de compléter son profil (nom, filière, université, niveau), voir les profils publics des autres, et ajuster sa visibilité (publique ou privée).
Faciliter la communication et la collaboration entre étudiants pendant la période de blocus. Cet EPIC permet aux utilisateurs de s’envoyer des messages privés, de consulter leurs conversations passées, et de s’inviter mutuellement à des sessions d’étude collectives. Il contribue à renforcer le sentiment de communauté et à sortir de l’isolement.
# 3. User Stories : 

### EPIC 0 – Authentification & Gestion de compte

US0.01 – En tant qu’étudiant, je souhaite pouvoir m’inscrire avec mon adresse e-mail et un mot de passe afin de créer un compte personnel sur la plateforme.

US0.02 – En tant qu’étudiant, je souhaite pouvoir m’inscrire en un clic avec mon compte Google afin de gagner du temps et éviter de créer un nouveau mot de passe.

US0.03 – En tant qu’étudiant, je souhaite pouvoir me connecter à mon compte pour accéder à mes sessions, mes notes et mon espace personnalisé.

US0.04 – En tant qu’étudiant, je souhaite recevoir un message clair si mes identifiants sont incorrects afin de savoir quoi corriger.

US0.05 – En tant qu’étudiant, je souhaite pouvoir me déconnecter de mon compte afin d'assurer la confidentialité de mes données.

US0.06 – En tant qu’étudiant, je souhaite que mon compte reste connecté tant que je ne me déconnecte pas moi-même, sauf si j’efface mes cookies.

US0.07 – En tant qu’étudiant, je souhaite pouvoir réinitialiser mon mot de passe en cas d’oubli afin de récupérer l’accès à mon compte.

US0.08 – En tant qu’étudiant, je souhaite que mes données soient protégées et que mon mot de passe ne soit jamais visible ou stocké en clair.


### EPIC 1 : Gérer mes sessions d’étude

* US1.01 – En tant qu’étudiant, je souhaite pouvoir ajouter une session d’étude afin de structurer mon planning.

* US1.02 – En tant qu’étudiant, je souhaite visualiser mes sessions sur un calendrier afin d’avoir une vue d’ensemble.

* US1.03 – En tant qu’étudiant, je souhaite être alerté 30 minutes et 2 minutes avant une session afin de ne pas l’oublier.

* US1.04 – En tant qu’étudiant, je souhaite que mes sessions soient automatiquement classées comme “à venir”, “en cours” ou “terminées” selon l’heure actuelle.

* US1.05 – En tant qu’étudiant, je souhaite voir un rappel pop-up s’afficher juste avant ma session pour y accéder facilement.

* US1.06 – En tant qu’étudiant, je veux pouvoir supprimer une session même si elle est en cours.

* US1.07 – En tant qu’étudiant, je veux être empêché de réserver deux sessions qui se chevauchent dans le temps.

* US1.08 – En tant qu’étudiant, je veux être empêché de créer une session dans le passé pour éviter les erreurs de saisie.


### EPIC 2 : Trouver un binôme d’étude

* US2.01 – En tant qu’étudiant, je souhaite créer une session publique pour permettre à d’autres de me rejoindre.

* US2.02 – En tant qu’étudiant, je souhaite voir les sessions publiques disponibles selon ma disponibilité.

* US2.03 – En tant qu’étudiant, je souhaite rejoindre une session publique d’un autre étudiant.

* US2.04 – En tant qu’étudiant, je souhaite voir les informations du profil des étudiants proposant des sessions publiques.

### EPIC 3 : Participer à une session en ligne

* US3.01 – En tant qu’étudiant, je souhaite accéder à une interface dédiée à la session en cours.

* US3.02 – En tant qu’étudiant, je souhaite prendre des notes personnelles pendant la session.

* US3.03 – En tant qu’étudiant, je souhaite pouvoir démarrer un appel vidéo ou vocal avec mon binôme.

* US3.04 – En tant qu’étudiant, je souhaite partager mon écran pendant la session pour collaborer efficacement.

* US3.05 – En tant qu’étudiant, je souhaite utiliser un chat écrit pendant la session en plus ou à la place du micro.
* US3.06 – En tant qu’étudiant, je souhaite pouvoir poser une question à l’IA (ex: définition, formule, explication) pendant ma session afin d’être aidé en temps réel dans ma compréhension.

### EPIC 4 : Gérer mon profil étudiant

* US4.01 – En tant qu’étudiant, je souhaite renseigner mon nom, mon université, ma filière et mon niveau d’étude.

* US4.02 – En tant qu’étudiant, je souhaite pouvoir modifier mes informations de profil à tout moment.

* US4.03 – En tant qu’étudiant, je souhaite pouvoir consulter mon propre profil et celui des autres étudiants dans les sessions publiques.

###  EPIC 5 – Consulter et partager des synthèses d’études

* * US5.01 – En tant qu’étudiant, je souhaite pouvoir consulter les synthèses de notes publiées par d’autres étudiants afin de compléter ma révision avec des ressources fiables

* * US5.02 – En tant qu’étudiant, je souhaite pouvoir rechercher une synthèse par mot-clé afin de trouver rapidement un sujet spécifique.

* * US5.03 – En tant qu’étudiant, je souhaite pouvoir exporter une synthèse au format PDF afin de la conserver ou de l’imprimer pour une lecture hors ligne.

* * US5.04 – En tant qu’étudiant, je souhaite pouvoir publier mes propres synthèses afin de les partager avec d’autres étudiants qui révisent la même matière.

* * US5.06 – En tant qu’étudiant, je souhaite filtrer les synthèses par matière, université, niveau et filière afin de trouver celles qui me correspondent.

* * US5.07 – En tant qu’étudiant, je souhaite visualiser les synthèses sous forme de cartes ou de liste afin d’avoir une interface claire et agréable à parcourir.

* * US5.08 – En tant qu’étudiant, je souhaite pouvoir signaler une synthèse inappropriée ou incorrecte afin d’améliorer la qualité du contenu partagé.

###  EPIC 6 – Gestion du profil étudiant
Objectif : Permettre à l’étudiant de gérer ses informations personnelles et de visualiser des profils publics.

US5.01 – Compléter son profil : nom, université, filière, niveau.

US5.02 – Modifier ses informations de profil.

US5.03 – Voir son propre profil.

US5.04 – Voir le profil public d’un autre étudiant.