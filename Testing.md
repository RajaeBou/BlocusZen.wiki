# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

* Tests unitaires : pour tester les fonctions isolées et la logique métier.

* Tests d'intégration et d'API : pour vérifier le bon fonctionnement des routes Express et leur interaction avec la base de données MongoDB.

* Tests end-to-end (E2E) : prévus pour tester l'application dans son ensemble via une interface utilisateur (non implémentés à ce jour).

* Les technologies utilisées sont :

* Vitest pour les tests unitaires et d'intégration

* @testing-library/react pour les tests de composants React

* Supertest pour tester les routes API

* mongodb-memory-server pour isoler la base de test

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

### Outils :

* Vitest

* @testing-library/react

### Objectifs :

* Vérifier la logique du formulaire d'ajout de session : validation de dates, heures, champs requis.

* S'assurer que les messages d'erreur apparaissent correctement.

### Exemples testés :

* Alerte si la date est dans le passé

* Alerte si l'heure de début est supérieure à l'heure de fin

* Alerte si la durée est de 0 minute

* Alerte si la matière est vide ou mal formatée

### Bilan :

* Plus de 6 tests unitaires passés

* Couverture des cas principaux de saisie utilisateur

* Aucune régression constatée durant les tests

- l'outil de test : Jest pour écrire et exécuter les tests unitaires sur le modèle StudySession.
- le nombre de test: Un total de 5 tests unitaires ont été mis en place pour couvrir les cas les plus critiques liés à la création de sessions d’étude
- le code coverage : 
   + Dates dans le passé.
   + Horaires incohérents.
   + Conflits de planning.
   + Sessions nulles (0 minutes).


- la couverture des tests concernés.  
   + Validation des dates (pas dans le passé)
   + Validation horaire (start < end)
   + Absence de conflits horaires avec les sessions existantes
   + Durée minimale de la session (supérieure à 0 min)
   + Création correcte d’une session valide


## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

### Bilan :

* Outils : Vitest, Supertest, mongodb-memory-server
* Base utilisée : base MongoDB de test isolée (blocuszen-test)

Exemples de routes testées : 

* POST /api/sessions → Création d'une session

* GET /api/sessions/my → Récupération des sessions personnelles

* GET /api/sessions/public → Récupération des sessions publiques

* DELETE /api/sessions/:id → Suppression d'une session

### Bilan :

Authentification Firebase mockée avec succès

Comportement étudié dans le cas de création, récupération, suppression


## 2.3 Tests end-to-end : Bilan 

[Idem] 

# 3. Rapport de test et interprétation



# 4. Tests individuels : 

**US testée** : Ajout de session (formulaire `MesSessions.js`)  
**Fichier de test** : `src/components/__tests__/MesSessions.test.jsx`  
**Nombre de tests** : 6 tests unitaires sur le formulaire de création

##  Tableau des valeurs input / output

| Date         | Heure début | Heure fin | Matière   | Comportement attendu               |
|--------------|-------------|-----------|-----------|------------------------------------|
| 2022-01-01   | 10:00       | 11:00     | Math      | ❌ Erreur "passé"                  |
| 2099-01-01   | 14:00       | 13:00     | Physique  | ❌ Erreur "début > fin"            |
| 2099-01-01   | 10:00       | 10:00     | Histoire  | ❌ Erreur "durée nulle"            |
| 2099-01-01   | 10:00       | 11:00     | *(vide)*  | ❌ Erreur "matière vide"           |
| 2099-01-01   | 99:99       | 11:00     | Anglais   | ❌ Erreur "heure invalide"         |
| 2099-01-01   | 10:00       | 11:00     | Géo       | ✅ Session créée avec succès       |


_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_


