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

* Technologie backend : Node.js + Express.js + MongoDB (via Mongoose).

* Authentification : sécurisation des routes via Firebase , avec un middleware verifyToken qui vérifie le Bearer Token dans le header.

* Organisation claire des routes :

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



