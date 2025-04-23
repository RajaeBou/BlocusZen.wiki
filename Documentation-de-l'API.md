## Ressources de l’API
### user-profile

Gère le profil public d’un étudiant.

* Créer ou modifier son profil

```
POST /api/user-profile

{
  "name": "Rajae",
  "university": "EPHEC",
  "field": "Informatique",
  "level": "Bachelier"
}
```


* Récupérer son propre profil


```
GET /api/user-profile/me
```
-----------------------------------------------

##  sessions
Gère les sessions d’étude personnelles.

* Créer une session

```
POST /api/sessions
```

Body : sujet, date, startTime, endTime, visibility ("public" ou "private")

* Voir ses sessions personnelles
```
GET /api/sessions/my
```

* Supprimer une session
```
DELETE /api/sessions/:id
```
## liveSessions

Gère l’interface de session en direct (prise de notes, appel, IA).

* Voir une session
```
GET /api/liveSessions/:id
```

* Mettre à jour les notes pendant une session

```
PUT /api/liveSessions/:id/note
```

Body : { "note": "texte" }

* Marquer une session comme terminée
```
POST /api/liveSessions/:id/finish
```

## notifications

* Voir toutes les notifications de l’utilisateur (à venir)

```
GET /api/notifications
```

## invites

Gère les invitations pour former des groupes de blocus.

* Envoyer une invitation
```
POST /api/invites
```

* Accepter/refuser une invitation
```
PUT /api/invites/:id
```


