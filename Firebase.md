# Résumé coaching 5.a
```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données 
```
## 1. Les données dans Firebase
* Nous utilisons Firebase Authentication pour la gestion des utilisateurs. Chaque utilisateur a un identifiant unique (UID) géré par Firebase. Les données complémentaires (profil, université, sessions, etc.) sont liées dans MongoDB via ce UID.

## 2. Enregistrement de données
* Lors de l'inscription ou de la première connexion, un document utilisateur est créé dans la base MongoDB à partir des infos Firebase (email, UID), grâce à un middleware d'authentification personnalisé.

## 3. Récupération de données
* Pour chaque requête protégée, le frontend envoie un token Firebase. Le backend le vérifie via le SDK Firebase Admin.

## 4. Infos utiles pour comprendre le travail effectué et l'utilisation de Firebase au sein de votre projet

* Firebase est utilisé uniquement pour l'authentification sécurisée et la gestion des sessions utilisateurs.
* L'auth est utilisée dans toutes les routes.
* Cela permet de ne pas stocker de mot de passe dans notre base, tout en gardant la flexibilité d'une DB propre (MongoDB).