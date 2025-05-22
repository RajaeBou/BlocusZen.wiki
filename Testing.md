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

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test : Jest pour écrire et exécuter les tests unitaires sur le modèle StudySession.
- le nombre de test: Un total de 5 tests unitaires ont été mis en place pour couvrir les cas les plus critiques liés à la création de sessions d’étude
- le code coverage : 
   + Dates dans le passé.
   + Horaires incohérents.
   + Conflits de planning.
   + Sessions nulles (0 minutes).

Cas valide de création
- la méthodologie pour le choix des valeurs d'input, 

Les valeurs de test ont été choisies de manière à couvrir les cas limites et les erreurs fréquentes (ex. : horaire inversé, session en conflit, date passée) ainsi que le cas normal (session valide avec créneau libre).
Cela garantit que les règles de validation du modèle fonctionnent correctement dans toutes les situations critiques.

- les tableaux input/output utilisés pour construire les tests 

| Cas de test                          | Inputs (extraits)                                      | Comportement attendu |
|--------------------------------------|---------------------------------------------------------|------------------------|
| Session dans le passé                | `date: hier`, `startTime: "10:00"`                     | ❌ Rejetée             |
| startTime > endTime                  | `startTime: "15:00"`, `endTime: "10:00"`               | ❌ Rejetée             |
| Conflit horaire                      | Session existante `10:00-11:00`, nouvelle `10:30-11:30`| ❌ Rejetée             |
| Durée nulle                          | `startTime: "10:00"`, `endTime: "10:00"`               | ❌ Rejetée             |
| Session correcte avec créneau libre | `date: demain`, `startTime: "14:00"`, `endTime: "15:30"`, `userId: "user1"` | ✅ Acceptée   |

- si possible la couverture des tests concernés.  
   + Validation des dates (pas dans le passé)
   + Validation horaire (start < end)
   + Absence de conflits horaires avec les sessions existantes
   + Durée minimale de la session (supérieure à 0 min)
   + Création correcte d’une session valide


## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

[Idem]


## 2.3 Tests end-to-end : Bilan 

[Idem] 

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_


