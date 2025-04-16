# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code
Le backend se trouve dans le dossier blocus-backend. Il est structuré comme suit :
```
blocus-backend/
├── config/               # Configuration MongoDB
├── models/               # Schémas Mongoose (User, Session, etc.)
├── routes/               # Fichiers d'API REST pour chaque fonctionnalité (sessions, auth, etc.)
├── scripts/              # (optionnel) Scripts utiles (seeds, etc.)
├── server.js             # Point d'entrée principal
├── package.json          # Dépendances et scripts
```

## 1.2 Diagramme de classes UML

Un diagramme UML représente les entités suivantes :

* User : contient nom, email, password, firebaseId

* StudySession : matière, date, heure début/fin, note, visibilité

* SessionBinome : lien entre deux utilisateurs pour une session commune

* Synthese : prise de notes sauvegardées durant les sessions

* University, Field, Invite, Notification : relations et données liées


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)
![image](https://github.com/user-attachments/assets/1e43fda3-ea2c-4aa6-8e08-58ffa422c147)


## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles): 


# 3. Frontend

## 3.1 Organisation du code

Le frontend se trouve dans blocus-frontend et contient :

```
blocus-frontend/
├── src/
│   ├── components/      # Composants réutilisables (Calendrier, Header, Formulaires...)
│   ├── pages/           # Pages principales : MesSessions, Accueil, Login, etc.
│   ├── helpers/         # Auth, outils
│   ├── App.js           # App principale
│   ├── index.js         # Point d'entrée
├── public/index.html   # HTML principal
├── package.json
```



## 3.2 Apparence (UI) 

![image](https://github.com/user-attachments/assets/048f9cb4-3fcc-46d3-ad92-064d2fccfd36)

![image](https://github.com/user-attachments/assets/f29c675b-5732-4b84-933a-50f2f6bf5f09)




