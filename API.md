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

##  Conventions et structuration

* Toutes les routes sont préfixées par /api/ (ex: /api/sessions, /api/messages)

* Les noms de fichiers, de routes et de modèles sont explicites et cohérents

* Chaque ressource REST possède ses propres fichiers : modèle Mongoose + route Express

##  Ressources exposées

* Profils utilisateur (/api/user-profile)

* Sessions d'étude (/api/sessions)

* Invitations (/api/invitations)

* Notifications (/api/notifications)

* Messages (/api/messages)

* Synthèses (/api/syntheses)

* IA (génération de résumés) (/api/ai)

* Session live (/api/liveSessions)

## 2. Documentation de l'API

###  **Profils utilisateur (/api/user-profile)**

* Description : Création, consultation et mise à jour de profil (nom, université, filière, niveau, bio...)

* Endpoints :

     - GET /api/profile/:userId ➔ consulter un profil
     - PUT /api/profile/:userId ➔ créer / modifier
     - POST /api/profile/:userId/photo ➔ upload de photo

* Paramètres : name, university, field, level, bio, photo

![get-profile](https://github.com/user-attachments/assets/17fe4688-91d7-4825-8d3a-2979bffcb91e)

![post-profil](https://github.com/user-attachments/assets/f5754b3c-aea9-453d-9745-ccc38c198bc5)

###  **Sessions d'étude (/api/sessions)**


* Description : Création, visualisation et gestion de sessions privées ou publiques

* Endpoints :

     - POST /api/sessions

     - GET /api/sessions/my

     - GET /api/sessions/public

     - PUT /api/sessions/:id

     - DELETE /api/sessions/:id

* Paramètres : subject, date, startTime, endTime, visibility, note
![post-session](https://github.com/user-attachments/assets/5004a77c-03d8-46d0-8289-33472c9f425d)
![get-sessionpub](https://github.com/user-attachments/assets/14d2c730-d486-4a7e-93fb-3963931f7547)
![get-session](https://github.com/user-attachments/assets/6475bed3-855b-4702-afd8-6c48b3542135)
![put-session](https://github.com/user-attachments/assets/ea390b09-6d1f-4f70-a4a4-e02a929f97cd)
![delet-session](https://github.com/user-attachments/assets/a4d04882-0cde-4f5b-ba4c-93d61e675821)

### **Invitations (/api/invitations)**

* Description : Gérer les invitations aux sessions

* Endpoints :

     - POST /api/invitations ➔ envoyer une invitation

     - GET /api/invitations/received/:userId ➔ invitations reçues

     - PATCH /api/invitations/:id/:status ➔ accepter ou refuser

* Paramètres : to, sessionId, status
![post-inv](https://github.com/user-attachments/assets/ab7ed952-41c2-4e4f-813d-5ab68fba14e7)
![get-invite](https://github.com/user-attachments/assets/3b958a68-ce59-42bc-9740-0dbfbb3dbce9)
![patch-invite](https://github.com/user-attachments/assets/739bca56-17bd-4618-a921-637bb0cf908e)
![get-invite-recu ](https://github.com/user-attachments/assets/ec1fd640-d1a9-4678-9bfb-4a9ddb9ec29d)


### **Notifications (/api/notifications)**
* Description : Notifications liées aux messages, rappels, invitations

* Endpoints :

    - GET /api/notifications/:userId

    - PATCH /api/notifications/:id/read

* Paramètres : type, isRead
![get-notif](https://github.com/user-attachments/assets/dbe40513-2ae5-40cf-bace-06ec8b9ce456)

![patch-notif isread](https://github.com/user-attachments/assets/22ef6871-f353-424a-bd56-a4c3bf3933da)


### **Messages (/api/messages)**

* Description : Messagerie entre utilisateurs

* Endpoints :

    - POST /api/messages

    - GET /api/messages/conversations

    - GET /api/messages/conversation/:id

    - PATCH /api/messages/:id/read

* Paramètres : to, content
![post-message](https://github.com/user-attachments/assets/e703acc6-41f9-4c2f-b33f-4218c0260f92)
![get-message](https://github.com/user-attachments/assets/5e339283-2b8d-439b-9031-2c686b8da635)
![get-conversation](https://github.com/user-attachments/assets/1b305daf-5415-49e5-8dbe-89a6b10f3536)
![get-conversation-read](https://github.com/user-attachments/assets/53239fcb-6437-490b-8420-b47084f394eb)
![patch-message-isread](https://github.com/user-attachments/assets/4e21d194-745b-4ad7-848a-8147752f3e4c)


### **LiveSession (/api/liveSessions)**

* Description : Interagir avec une session en direct (note, fin)

* Endpoints :

  - GET /api/liveSessions/:id

  - PUT /api/liveSessions/:id/note

  - POST /api/liveSessions/:id/finish

![get-livesession](https://github.com/user-attachments/assets/11345861-4d09-41ee-80e8-c1bf1bc35476)
![POST-SESION-FINISHED](https://github.com/user-attachments/assets/2825251c-9b12-413c-97df-bd00964d0bef)
![put-note](https://github.com/user-attachments/assets/c3917cd6-fd10-4209-a0f5-2b23b8d7728a)


### **IA Gemini (/api/ai/generate-summary)**

**Description : Génération automatique de résumés simples à partir d’un sujet**

**Endpoint : POST /api/ai/generate-summary**

**Body : { "subject": "La photosynthèse" }**






























[_Lien vers la doc, ou directement la documentation_
](https://github.com/RajaeBou/BlocusZen/wiki/Documentation-de-l'API)

## 3. Outils utilisés pour développer et tester l'API 


MongoDB Compass :  Visualisation des collections MongoDB
 
Navigateur Web (frontend) : Vérification visuelle des appels API côté client React

console.log() :  Debug simple et rapide ( exemple : recupérer le token ) 

 
Thunder Client  :  Requêtes de test manuelles



