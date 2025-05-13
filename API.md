# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

* Backend : Node.js + Express.js

* Base de données : MongoDB avec Mongoose

* Authentification : Firebase Auth (vérification via token)

* IA : API Gemini (Google) pour la génération de résumés

## 2. Conventions et structuration

* Toutes les routes sont préfixées par /api/ (ex: /api/sessions, /api/messages)

* Les noms de fichiers, de routes et de modèles sont explicites et cohérents

* Chaque ressource REST possède ses propres fichiers : modèle Mongoose + route Express

## 3. Ressources exposées

* Profils utilisateur (/api/user-profile)

* Sessions d'étude (/api/sessions)

* Invitations (/api/invitations)

* Notifications (/api/notifications)

* Messages (/api/messages)

* Synthèses (/api/syntheses)

* IA (génération de résumés) (/api/ai)

* Session live (/api/liveSessions)

## 4. Documentation par ressource

###  **Profils utilisateur (/api/user-profile)**

* Description : Création, consultation et mise à jour de profil (nom, université, filière, niveau, bio...)

* Endpoints :

     - GET /api/profile/:userId ➔ consulter un profil
     - PUT /api/profile/:userId ➔ créer / modifier
     - POST /api/profile/:userId/photo ➔ upload de photo

* Paramètres : name, university, field, level, bio, photo

* Exemple CURL :
```
curl -X GET http://localhost:5000/api/profile/abc123 \
 -H "Authorization: Bearer <TOKEN>"
```
* Eexemple réponse : 
```
{ "userId": "abc123", "name": "Sarah", "university": "ULB", ... }
```

###  **Sessions d'étude (/api/sessions)**


* Description : Création, visualisation et gestion de sessions privées ou publiques

* Endpoints :

     - POST /api/sessions

     - GET /api/sessions/my

     - GET /api/sessions/public

     - PUT /api/sessions/:id

     - DELETE /api/sessions/:id

* Paramètres : subject, date, startTime, endTime, visibility, note

* Exemple cURL :
```
curl -X POST http://localhost:5000/api/sessions \
 -H "Authorization: Bearer <TOKEN>" \
 -H "Content-Type: application/json" \
 -d '{"subject":"Math", "date":"2025-05-15", ...}'
```

* Exemple réponse : 
```
{ "_id": "663f...", "subject": "Math", "visibility": "public", ... }
```

### **Invitations (/api/invitations)**

* Description : Gérer les invitations aux sessions

* Endpoints :

     - POST /api/invitations ➔ envoyer une invitation

     - GET /api/invitations/received/:userId ➔ invitations reçues

     - PATCH /api/invitations/:id/:status ➔ accepter ou refuser

* Paramètres : to, sessionId, status

* Exemple cURL :
```
curl -X PATCH http://localhost:5000/api/invitations/xyz123/accepted \
 -H "Authorization: Bearer <TOKEN>"
```

* Exemple réponse : 
```
"✅ Ton invitation a été acceptée par un participant !"
```
### **Notifications (/api/notifications)**
* Description : Notifications liées aux messages, rappels, invitations

* Endpoints :

    - GET /api/notifications/:userId

    - PATCH /api/notifications/:id/read

* Paramètres : type, isRead

### **Messages (/api/messages)**

* Description : Messagerie entre utilisateurs

* Endpoints :

    - POST /api/messages

    - GET /api/messages/conversations

    - GET /api/messages/conversation/:id

    - PATCH /api/messages/:id/read

* Paramètres : to, content

### **Synthèses (/api/synthese/upload, /api/syntheses)**

**Description : Partage de synthèses d'études (upload fichier ou texte)**

**Endpoints :**

    - POST /api/synthese/upload

    - GET /api/syntheses

**Paramètres : title, subject, level, tags, university, file**


### **LiveSession (/api/liveSessions)**

* Description : Interagir avec une session en direct (note, fin)

* Endpoints :

  - GET /api/liveSessions/:id

  - PUT /api/liveSessions/:id/note

  - POST /api/liveSessions/:id/finish


### **IA Gemini (/api/ai/generate-summary)**

**Description : Génération automatique de résumés simples à partir d’un sujet**

**Endpoint : POST /api/ai/generate-summary**

**Body : { "subject": "La photosynthèse" }**






























| Ressource          | Endpoint                       | Description                                          |
|--------------------|--------------------------------|------------------------------------------------------|
| Profil utilisateur | `/api/user-profile`           | Création, modification, consultation des profils     |
| Sessions d'étude   | `/api/sessions`               | Création, consultation des sessions perso/public     |
| Session en direct  | `/api/liveSessions`           | Timer, prise de notes, IA, appel audio/vidéo         |
| Synthèses          | `/api/synthese`               | Ajout et lecture de synthèses filtrables             |
| Partage binôme     | `/api/sessions/public`        | Voir toutes les sessions publiques (trouver un binôme) |
| Notifications      | `/api/notifications`          | Envoi et réception de notifications                  |
| Invitations        | `/api/invites`                | Envoi/acceptation/refus d'invitations                |
| Assistant IA       | `/api/ai/generate-summary`    | Résumé par sujet via IA (OpenAI ou Gemini)           |

## 2. Documentation de l'API

[_Lien vers la doc, ou directement la documentation_
](https://github.com/RajaeBou/BlocusZen/wiki/Documentation-de-l'API)

## 3. Outils utilisés pour développer et tester l'API 


MongoDB Compass :  Visualisation des collections MongoDB
 
Nodemon       :  Redémarrage automatique du serveur


console.log()   :   Debug simple et rapide 

 
curl            :     Requêtes de test manuelles



