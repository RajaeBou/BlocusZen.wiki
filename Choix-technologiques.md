# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**Technologie choisie : Node.js avec Express.js** 

## 1.1 Justification du choix 

### Pourquoi ce choix ?
* Node.js permet de programmer en JavaScript, comme dans le frontend → même langage partout = plus simple pour nous.

* Express est léger et facile à apprendre pour faire des routes (API REST).

* Il y a beaucoup de documentation et d'exemples.

### Comparé à...
* Django (Python) : très bien aussi, mais plus strict et orienté projets lourds.

* Spring Boot (Java) : très complet, mais trop compliqué et verbeux pour un petit projet étudiant.

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

# 2. Backend : base de données

**Technologie choisie : MongoDB**

## 2.1 Justification du choix 
MongoDB est une base de données NoSQL, très pratique avec Node.js.

### Pourquoi ce choix ?
* Les données sont stockées en format JSON, donc très simple à manipuler.

* Il n'y a pas besoin de définir des structures fixes (comme en SQL).

* Facile à connecter avec Node.js grâce à Mongoose.

### Comparé à...
* PostgreSQL : très bon en SQL, mais demande plus de structure (moins flexible).

* Firebase : très rapide mais dépend de Google, moins de contrôle.

# 3. Frontend

**Technologie choisie : React.js**

## 3.1 Justification du choix 
### Pourquoi ce choix ?
* React est modulaire : on peut créer des composants réutilisables.

* Beaucoup de ressources disponibles pour apprendre.

* Compatible avec les appels API, notifications, et plus tard : appels vidéo (via WebRTC).

### Comparé à...
* Vue.js : très bien aussi, mais moins utilisé autour de nous.

* Angular : plus complet, mais aussi plus complexe pour débuter.

# 4. Autres choix

* Firebase Auth : pour gérer l’inscription / connexion des utilisateurs.

* WebRTC  : pour les appels entre binômes.

* Git + GitHub : pour travailler à plusieurs sur le code (avec des branches).

* GitHub Projects : pour organiser les tâches avec des colonnes.
