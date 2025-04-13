# Résumé coaching 2a

```diff
+ Dans le wiki, le contexte du projet est présenté : présentation du client, son domaine d'activité, son métier,…
+ Dans le wiki, le besoin du client est bien décrit
+ L'objectif / la valeur ajoutée du projet pour le client est correctement identifiée dans le wiki. L'intérêt de ce projet est mis en avant.
+ Il est expliqué également comment il se débrouille actuellement.
+ Les alternatives existantes sont présentées  et comparées. 
+ Les contraintes sont listées dans le wiki

+ Des contacts réguliers ont été pris avec le client.
+ Les contacts avec le client et les décisions discutées sont décrits dans le wiki.
+ Le client a testé le site et donné son feedback, qui a été pris en compte.
```

# 1. Description du Client
## 1.1 Présentation du client 

Le client est un étudiant qui souhaite améliorer sa méthode de préparation pour les examens. Il rencontre souvent des difficultés à organiser son planning d'étude, à rester motivé, et à trouver un binôme pour réviser efficacement. 

## 1.2 Contacts avec le client

### 1.2.1 Organisation des interactions avec le client

### 1.2.2 Compte-rendu de tous les contacts avec le client
 
_[prises de notes importantes, à mettre sur le wiki, même si brouillonnes, sous quelque forme que ce soit]_


| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|              |                       |                    |
|              |                       |                    |
|              |                       |                    |


# 2. Description du Projet

## 2.1 Contexte
Pendant les blocus, de nombreux étudiants perdent du temps à essayer de s’organiser. Entre l’isolement, le stress et le manque de méthode, il est difficile d’étudier efficacement. Le projet BlocusZen répond à ce besoin.

## 2.2. Description du besoin 

Le client veut une application :

* où il peut planifier ses sessions,

* recevoir des rappels avant de commencer,

* étudier en binôme/groupe

* avoir un coin "Zen" avec une IA motivante,

centraliser son planning de blocus.
## 2.3. Solution imaginée avec le client 

* Planification intelligente : calendrier interactif permettant d’ajouter, visualiser et gérer des sessions d’étude quotidiennes.

*  Sessions privées ou publiques : possibilité d’organiser des sessions personnelles ou de les rendre visibles à d'autres étudiants pour créer des binômes de travail.

* Rappels automatiques : notifications configurées pour prévenir l’utilisateur 30 minutes et 2 minutes avant chaque session.

* Minuteur intégré + prise de notes : outil de concentration intégré avec chronomètre et espace pour noter ses idées, questions ou résumés.

* Coin IA motivant : une zone d’échange avec une IA encourageante, proposant des conseils bienveillants, des citations inspirantes et des astuces pour étudier efficacement.

* Espace binôme/froupe : un module dédié à la mise en relation entre étudiants souhaitant réviser ensemble .(fonctionnalité développée par un autre membre de l’équipe).

* Authentification sécurisée : intégration complète avec Firebase Authentication pour une gestion fluide et sécurisée des utilisateurs.

## 2.4. Objectif / valeur ajoutée du projet pour le client 
BlocusZen se distingue par sa capacité à répondre de manière précise, bienveillante et personnalisée aux besoins des étudiants pendant le blocus.

### Ce que l’application apporte concrètement :

* Sérénité : fini le stress de l’organisation, tout est centralisé et visuellement accessible.

* Motivation par la collaboration : grâce aux sessions publiques, l’étudiant peut trouver un partenaire d’étude et sortir de l’isolement.

* Optimisation du temps : chaque session est pensée pour être claire, bien structurée et sans chevauchement, avec rappel automatisé.

* Accompagnement émotionnel et mental : l’IA motivante agit comme un soutien psychologique léger mais présent.

* Engagement : les sessions passées et futures sont visibles, ce qui donne une vision d’ensemble de son progrès.
* Accessibilité : interface simple, responsive, et intuitive pour permettre à tout étudiant d’y accéder facilement, même sur mobile.

## 2.5. Contraintes 
###  Authentification & sécurité
* Utilisation de Firebase Authentication pour sécuriser l’accès des utilisateurs et centraliser la gestion des comptes.

* Les routes sensibles doivent être protégées côté backend via vérification du token Firebase.

* Le site est hébergé sur un VPS sécurisé, avec chiffrement HTTPS, pare-feu, Fail2Ban, et gestion des certificats Let’s Encrypt.

### Plateforme & technologies imposées
* Frontend : React.js, pour sa modularité, sa rapidité et son rendu dynamique.

* Backend : Node.js (Express) avec MongoDB pour une API REST rapide, extensible et orientée données.

* Déploiement : Docker + Docker Compose pour l’orchestration, MariaDB/Firebase/MongoDB comme services externes.

### Gestion des sessions d’étude
*  Un étudiant ne peut réserver qu’une seule session dans une même plage horaire (vérification des conflits).

*  Impossible de réserver à une date antérieure à aujourd’hui (gestion des dates invalides).

*  Les sessions en cours sont visibles, accessibles via un bouton, et supprimables si souhaité.

*  Une popup de rappel apparaît 2 minutes avant le début d'une session.

### Collaboration et échanges
* Sessions publiques : visibles par les autres utilisateurs pour permettre la recherche d’un binôme.

* Système d’invitations : possibilité d’envoyer une demande à un autre étudiant pour rejoindre une session publique.

* Notifications intégrées (et/ou mails Firebase) en cas d'invitation, d'acceptation ou de rappel de session.

* Coin messagerie : simple espace d’échange texte pour discuter avec son binôme dans une session.

* Intégration d'appels audio/vidéo avec partage d’écran.

### Suivi & expérience utilisateur
* L’utilisateur visualise facilement ses sessions passées, présentes et futures.

* La structure des sessions permet une motivation continue, avec affichage du progrès et des statistiques éventuelles.

* Assistance mentale légère : un coin IA dans chaque session en cours, avec un chatbot motivationnel ou générateur de conseils.

### Échéance
Le projet doit être finalisé et déployé pour le 24 avril 2025

## 2.6. Alternatives existantes
 
_[avec comparaisons d'autres applications similaires existantes + mise en valeur de ce projet-ci]_

## 2.7. Objectifs long terme de ce projet 
Le site sera mis en ligne de façon durable sur un serveur VPS sécurisé, avec nom de domaine propre. Il restera accessible depuis n’importe quel navigateur, sur ordinateur ou mobile, sans besoin de téléchargement.

### Analyse du parcours étudiant
* Intégration de statistiques de productivité permettant à chaque utilisateur de :

* Suivre l'évolution de son temps d’étude

* Visualiser ses sessions passées et à venir

* Identifier ses plages horaires les plus productives

* Recevoir un bilan mensuel ou hebdomadaire simple et clair

### Coaching léger par l'IA
L’espace IA du site pourra évoluer pour offrir :

* Des messages motivationnels personnalisés (selon l’historique d’étude)

* Des suggestions de révision basées sur les matières les plus fréquentes

### À long terme, le site pourrait intégrer :

* Des appels vocaux ou partages d’écran intégrés au navigateur 

* Un système d’invitations pour rejoindre des sessions

* Un fil d’actualité ou forum étudiant pour échanger des conseils



## 2.8. Présentation des principes de conception UI et du Design

### Navigation intuitive et épurée
Le site est conçu autour d'une structure simple, sans surcharge visuelle. La navigation est fluide et les pages sont clairement segmentées pour permettre une prise en main rapide

### Utilisation de React Calendar
Le choix de React Calendar permet une visualisation claire des sessions planifiées, avec des repères visuels immédiats (couleur, statut, interactions au clic), tout en gardant un design responsive et léger.

🟢🟡🔴 Statuts visuels explicites
Chaque session est associée à un code couleur clair :

🟢 À venir

🟡 En cours

🔴 Terminée
Ces statuts renforcent la compréhension immédiate et la hiérarchie visuelle de l’agenda.

### Popup de rappel discret et utile
* Un popup contextuel s’affiche 2 minutes avant chaque session. Il est volontairement non intrusif, avec deux actions possibles :

* "Ouvrir" pour rejoindre la session

* "X" pour ignorer sans supprimer
* Cela permet à l’utilisateur de rester maître de son attention.

### Affordance et hiérarchie visuelle
Les boutons, formulaires et tableaux utilisent des contrastes nets, des espaces aérés et des titres hiérarchisés pour guider l'œil sans confusion. Les éléments cliquables sont facilement identifiables.

 Palette et typographie apaisantes :
* Palette de couleurs douces (bleu clair, gris doux, blanc), favorisant la concentration

* Police moderne sans-serif (ex : Montserrat) assurant lisibilité et cohérence graphique.Ce choix de design vise à créer un espace propice à l’étude et à la sérénité mentale.

### Responsive Design
Le site est entièrement adapté à tous les formats d’écran, du desktop au smartphone. L’interface s’ajuste automatiquement pour garantir une expérience fluide, même en déplacement.