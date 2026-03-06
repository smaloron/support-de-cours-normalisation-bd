# Module 2 : La Première Forme Normale (1FN)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les critères de la Première Forme Normale
- Identifier les violations de la 1FN dans une table
- Transformer une table non conforme en table respectant la 1FN
- Reconnaître les groupes répétitifs et les valeurs non atomiques

## Rappel

Une table en 1FN constitue la première étape du processus de normalisation. C'est le fondement sur lequel reposent toutes les autres formes normales.

## 1. Définition de la Première Forme Normale

### 1.1 Critères de la 1FN

Une table est en Première Forme Normale si et seulement si :

1. **Tous les attributs contiennent des valeurs atomiques** : Chaque cellule de la table contient une valeur indivisible, élémentaire.

2. **Il n'existe pas de groupes répétitifs** : Pas de colonnes multiples contenant le même type d'information (comme Telephone1, Telephone2, Telephone3).

3. **Chaque ligne est unique** : Il existe une clé primaire qui identifie de manière unique chaque enregistrement.

4. **L'ordre des lignes et des colonnes n'a pas d'importance** : Les données ne dépendent pas de leur position physique dans la table.

### 1.2 Analogie : Le formulaire bien conçu

Imaginez un formulaire papier où chaque case doit contenir une seule information précise. Si une case contient "Paris, Lyon, Marseille", elle ne respecte pas le principe d'atomicité. De même, si le formulaire contient "Téléphone 1", "Téléphone 2", "Téléphone 3", il présente des groupes répétitifs.

Un formulaire en 1FN aurait une case unique pour chaque information élémentaire, et s'il peut y avoir plusieurs téléphones, on utiliserait un formulaire séparé pour les numéros de téléphone.

## 2. Violations courantes de la 1FN

### 2.1 Valeurs non atomiques (multivaluées)

**Exemple de violation** :

```
Table : EMPLOYES (non conforme)
+------------+-------------+------------------+-------------------------+
| NumEmploye | NomEmploye  | Adresse          | Competences             |
+------------+-------------+------------------+-------------------------+
| E001       | Dupont      | 12 rue de Paris  | Java, Python, SQL       |
| E002       | Martin      | 5 av. Victor Hugo| C++, JavaScript         |
| E003       | Bernard     | 8 bd Haussmann   | Python, R, SQL, Excel   |
+------------+-------------+------------------+-------------------------+
```

**Problème** : L'attribut "Competences" contient plusieurs valeurs dans une même cellule. Il n'est pas atomique.

**Conséquences** :
- Impossible de rechercher facilement tous les employés ayant une compétence spécifique
- Difficile de compter le nombre de compétences par employé
- Impossible d'établir des statistiques fiables sur les compétences

### 2.2 Groupes répétitifs (colonnes multiples du même type)

**Exemple de violation** :

```
Table : CLIENTS (non conforme)
+------------+-------------+------------+------------+------------+
| NumClient  | NomClient   | Telephone1 | Telephone2 | Telephone3 |
+------------+-------------+------------+------------+------------+
| C001       | Dupont      | 0601020304 | 0143567890 | NULL       |
| C002       | Martin      | 0612345678 | NULL       | NULL       |
| C003       | Bernard     | 0698765432 | 0145678901 | 0156789012 |
+------------+-------------+------------+------------+------------+
```

**Problèmes** :
- Limitation arbitraire du nombre de téléphones (3 maximum)
- Gaspillage d'espace pour les clients ayant moins de 3 téléphones
- Complexité des requêtes pour rechercher un numéro (il faut chercher dans 3 colonnes)
- Impossibilité d'ajouter un 4ème téléphone sans modifier la structure

### 2.3 Attributs composés

**Exemple de violation** :

```
Table : PERSONNES (non conforme)
+------------+------------------------+
| NumPersonne| NomComplet             |
+------------+------------------------+
| P001       | M. Jean Dupont         |
| P002       | Mme Marie Martin       |
| P003       | Dr. Pierre Bernard     |
+------------+------------------------+
```

**Problème** : "NomComplet" contient plusieurs informations (civilité, prénom, nom) qui devraient être séparées.

**Conséquences** :
- Impossible de trier par nom de famille
- Difficile de rechercher toutes les personnes avec un nom spécifique
- Complexe d'extraire uniquement le prénom ou le nom

## 3. Passage à la Première Forme Normale

### 3.1 Méthode 1 : Décomposition des valeurs multivaluées

**Table initiale (non conforme)** :

```
EMPLOYES
+------------+-------------+-------------------------+
| NumEmploye | NomEmploye  | Competences             |
+------------+-------------+-------------------------+
| E001       | Dupont      | Java, Python, SQL       |
| E002       | Martin      | C++, JavaScript         |
+------------+-------------+-------------------------+
```

**Solution : Créer une ligne par valeur** :

```
EMPLOYES (conforme 1FN)
+------------+-------------+-------------+
| NumEmploye | NomEmploye  | Competence  |
+------------+-------------+-------------+
| E001       | Dupont      | Java        |
| E001       | Dupont      | Python      |
| E001       | Dupont      | SQL         |
| E002       | Martin      | C++         |
| E002       | Martin      | JavaScript  |
+------------+-------------+-------------+
Clé primaire : (NumEmploye, Competence)
```

**Attention** : Cette solution crée de la redondance (NomEmploye répété). Nous verrons comment l'éliminer avec la 2FN.

**Meilleure solution : Créer deux tables distinctes** :

```
EMPLOYES
+------------+-------------+
| NumEmploye | NomEmploye  |
+------------+-------------+
| E001       | Dupont      |
| E002       | Martin      |
+------------+-------------+
Clé primaire : NumEmploye

COMPETENCES_EMPLOYES
+------------+-------------+
| NumEmploye | Competence  |
+------------+-------------+
| E001       | Java        |
| E001       | Python      |
| E001       | SQL         |
| E002       | C++         |
| E002       | JavaScript  |
+------------+-------------+
Clé primaire : (NumEmploye, Competence)
Clé étrangère : NumEmploye référence EMPLOYES
```

### 3.2 Méthode 2 : Élimination des groupes répétitifs

**Table initiale (non conforme)** :

```
CLIENTS
+------------+-------------+------------+------------+------------+
| NumClient  | NomClient   | Telephone1 | Telephone2 | Telephone3 |
+------------+-------------+------------+------------+------------+
| C001       | Dupont      | 0601020304 | 0143567890 | NULL       |
| C002       | Martin      | 0612345678 | NULL       | NULL       |
+------------+-------------+------------+------------+------------+
```

**Solution : Créer une table séparée pour les téléphones** :

```
CLIENTS
+------------+-------------+
| NumClient  | NomClient   |
+------------+-------------+
| C001       | Dupont      |
| C002       | Martin      |
+------------+-------------+
Clé primaire : NumClient

TELEPHONES_CLIENTS
+------------+------------+--------------+
| NumClient  | Telephone  | TypeTel      |
+------------+------------+--------------+
| C001       | 0601020304 | Mobile       |
| C001       | 0143567890 | Fixe         |
| C002       | 0612345678 | Mobile       |
+------------+------------+--------------+
Clé primaire : (NumClient, Telephone)
Clé étrangère : NumClient référence CLIENTS
```

**Avantages** :
- Nombre illimité de téléphones par client
- Pas de valeurs NULL inutiles
- Possibilité d'ajouter des informations supplémentaires (type de téléphone)
- Requêtes simplifiées

### 3.3 Méthode 3 : Décomposition des attributs composés

**Table initiale (non conforme)** :

```
PERSONNES
+------------+------------------------+
| NumPersonne| NomComplet             |
+------------+------------------------+
| P001       | M. Jean Dupont         |
| P002       | Mme Marie Martin       |
+------------+------------------------+
```

**Solution : Séparer les composants** :

```
PERSONNES (conforme 1FN)
+------------+----------+---------+-----------+
| NumPersonne| Civilite | Prenom  | Nom       |
+------------+----------+---------+-----------+
| P001       | M.       | Jean    | Dupont    |
| P002       | Mme      | Marie   | Martin    |
+------------+----------+---------+-----------+
Clé primaire : NumPersonne
```

## 4. Diagrammes de transformation

### 4.1 Transformation : Valeurs multivaluées

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Table initiale\n(NON conforme 1FN)" as T1 #FFCCCC {
  rectangle "EMPLOYES" as E1 {
    rectangle "NumEmploye (PK)" as N1
    rectangle "NomEmploye" as No1
    rectangle "Competences\n(Java, Python, SQL)" as C1 #FFB6C1
  }
}

rectangle "Tables normalisées\n(conforme 1FN)" as T2 #CCFFCC {
  rectangle "EMPLOYES" as E2 {
    rectangle "NumEmploye (PK)" as N2
    rectangle "NomEmploye" as No2
  }
  
  rectangle "COMPETENCES_EMPLOYES" as CE {
    rectangle "NumEmploye (PK, FK)" as N3
    rectangle "Competence (PK)" as C2
  }
}

T1 -down-> T2 : Normalisation 1FN

N2 -down-> N3 : référence

note right of C1
  Valeur non atomique
  Violation de la 1FN
end note

note right of CE
  Chaque compétence
  sur une ligne séparée
end note

@enduml
```

### 4.2 Transformation : Groupes répétitifs

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Table initiale\n(NON conforme 1FN)" as T1 #FFCCCC {
  rectangle "CLIENTS" as C1 {
    rectangle "NumClient (PK)" as NC1
    rectangle "NomClient" as NoC1
    rectangle "Telephone1" as Tel1 #FFB6C1
    rectangle "Telephone2" as Tel2 #FFB6C1
    rectangle "Telephone3" as Tel3 #FFB6C1
  }
}

rectangle "Tables normalisées\n(conforme 1FN)" as T2 #CCFFCC {
  rectangle "CLIENTS" as C2 {
    rectangle "NumClient (PK)" as NC2
    rectangle "NomClient" as NoC2
  }
  
  rectangle "TELEPHONES_CLIENTS" as TC {
    rectangle "NumClient (PK, FK)" as NC3
    rectangle "Telephone (PK)" as Tel4
    rectangle "TypeTel" as TT
  }
}

T1 -down-> T2 : Normalisation 1FN

NC2 -down-> NC3 : référence

note right of Tel1
  Groupes répétitifs
  Violation de la 1FN
end note

note right of TC
  Structure flexible
  Nombre illimité de téléphones
end note

@enduml
```

## 5. Cas pratique complet : Système de gestion de commandes

### 5.1 Situation initiale

Une petite entreprise utilise la table suivante pour gérer ses commandes :

```
COMMANDES (NON conforme 1FN)
+--------+-----------+------------------+------------------------------+------------+
| NumCde | DateCde   | Client           | Produits                     | Montant    |
+--------+-----------+------------------+------------------------------+------------+
| C001   | 2024-01-15| Dupont, 12 Paris | Laptop-1500€, Souris-25€     | 1525.00    |
| C002   | 2024-01-16| Martin, 8 Lyon   | Clavier-45€                  | 45.00      |
| C003   | 2024-01-17| Dupont, 12 Paris | Ecran-300€, Câble-15€, Hub-50€| 365.00    |
+--------+-----------+------------------+------------------------------+------------+
```

**Violations identifiées** :
1. Attribut "Client" contient deux informations (nom et adresse)
2. Attribut "Produits" contient plusieurs produits avec leurs prix
3. Groupes répétitifs implicites dans "Produits"

### 5.2 Première étape : Identifier les entités

Nous identifions trois entités principales :
- Les commandes
- Les clients
- Les produits

### 5.3 Transformation en 1FN

**Solution complète** :

```
CLIENTS
+------------+-------------+------------------+
| NumClient  | NomClient   | AdresseClient    |
+------------+-------------+------------------+
| CL001      | Dupont      | 12 Paris         |
| CL002      | Martin      | 8 Lyon           |
+------------+-------------+------------------+
Clé primaire : NumClient

PRODUITS
+------------+-------------+-------------+
| NumProduit | NomProduit  | PrixUnitaire|
+------------+-------------+-------------+
| P001       | Laptop      | 1500.00     |
| P002       | Souris      | 25.00       |
| P003       | Clavier     | 45.00       |
| P004       | Ecran       | 300.00      |
| P005       | Câble       | 15.00       |
| P006       | Hub         | 50.00       |
+------------+-------------+-------------+
Clé primaire : NumProduit

COMMANDES
+--------+-----------+------------+-------------+
| NumCde | DateCde   | NumClient  | Montant     |
+--------+-----------+------------+-------------+
| C001   | 2024-01-15| CL001      | 1525.00     |
| C002   | 2024-01-16| CL002      | 45.00       |
| C003   | 2024-01-17| CL001      | 365.00      |
+--------+-----------+------------+-------------+
Clé primaire : NumCde
Clé étrangère : NumClient référence CLIENTS

LIGNES_COMMANDES
+--------+------------+----------+-------------+
| NumCde | NumProduit | Quantite | PrixLigne   |
+--------+------------+----------+-------------+
| C001   | P001       | 1        | 1500.00     |
| C001   | P002       | 1        | 25.00       |
| C002   | P003       | 1        | 45.00       |
| C003   | P004       | 1        | 300.00      |
| C003   | P005       | 1        | 15.00       |
| C003   | P006       | 1        | 50.00       |
+--------+------------+----------+-------------+
Clé primaire : (NumCde, NumProduit)
Clé étrangère : NumCde référence COMMANDES
Clé étrangère : NumProduit référence PRODUITS
```

### 5.4 Diagramme du modèle normalisé

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

entity "CLIENTS" as C {
  * NumClient (PK)
  --
  NomClient
  AdresseClient
}

entity "COMMANDES" as CMD {
  * NumCde (PK)
  --
  DateCde
  NumClient (FK)
  Montant
}

entity "LIGNES_COMMANDES" as LC {
  * NumCde (PK, FK)
  * NumProduit (PK, FK)
  --
  Quantite
  PrixLigne
}

entity "PRODUITS" as P {
  * NumProduit (PK)
  --
  NomProduit
  PrixUnitaire
}

C ||--o{ CMD : "passe"
CMD ||--o{ LC : "contient"
P ||--o{ LC : "figure dans"

note right of C
  Table en 1FN :
  - Valeurs atomiques
  - Pas de groupes répétitifs
end note

note right of LC
  Table d'association
  Gère la relation
  plusieurs-à-plusieurs
end note

@enduml
```

## 6. Vérification de la conformité à la 1FN

### 6.1 Liste de contrôle

Pour vérifier qu'une table est en 1FN, posez-vous les questions suivantes :

1. Chaque cellule contient-elle une seule valeur ?
2. Existe-t-il des colonnes du type Attribut1, Attribut2, Attribut3 ?
3. Existe-t-il des attributs contenant des listes séparées par des virgules ou autres séparateurs ?
4. Tous les attributs composés ont-ils été décomposés ?
5. La table possède-t-elle une clé primaire ?

Si la réponse à la question 1 et 5 est OUI, et aux questions 2, 3 et 4 est NON, alors la table est en 1FN.

### 6.2 Exemples de vérification

**Exemple 1** :

```
ETUDIANTS
+------------+-------------+----------+--------------+
| NumEtudiant| NomEtudiant | DateNais | EmailPerso   |
+------------+-------------+----------+--------------+
| E001       | Dupont      | 15/03/00 | dupont@mail  |
| E002       | Martin      | 22/07/99 | martin@mail  |
+------------+-------------+----------+--------------+
```

**Vérification** :
- Valeurs atomiques : OUI
- Pas de groupes répétitifs : OUI
- Clé primaire définie : OUI (NumEtudiant)

**Conclusion** : Table conforme à la 1FN

**Exemple 2** :

```
PROJETS
+------------+-------------+---------------------------+
| NumProjet  | NomProjet   | Membres                   |
+------------+-------------+---------------------------+
| PRJ001     | Site Web    | Alice, Bob, Charlie       |
| PRJ002     | Application | David, Eve                |
+------------+-------------+---------------------------+
```

**Vérification** :
- Valeurs atomiques : NON (Membres contient plusieurs valeurs)
- Pas de groupes répétitifs : OUI
- Clé primaire définie : OUI

**Conclusion** : Table NON conforme à la 1FN (violation : valeurs multivaluées)

## 7. Exercices pratiques

### Exercice 1 : Identification des violations

Identifiez les violations de la 1FN dans les tables suivantes :

**Table A : FORMATIONS**
```
+------------+----------------+--------------------------------+
| CodeForm   | IntituleForm   | Participants                   |
+------------+----------------+--------------------------------+
| F001       | SQL Avancé     | Jean, Marie, Paul              |
| F002       | Python         | Sophie, Luc                    |
+------------+----------------+--------------------------------+
```

**Table B : EMPLOYES**
```
+------------+-------------+--------+--------+--------+
| NumEmploye | NomEmploye  | Langue1| Langue2| Langue3|
+------------+-------------+--------+--------+--------+
| E001       | Dupont      | FR     | EN     | ES     |
| E002       | Martin      | FR     | DE     | NULL   |
+------------+-------------+--------+--------+--------+
```

**Table C : LIVRES**
```
+----------+------------------+------------------------+
| ISBN     | Titre            | Auteurs                |
+----------+------------------+------------------------+
| 123456   | Base de données  | Dupont & Martin        |
| 789012   | Programmation    | Bernard, Sophie, Luc   |
+----------+------------------+------------------------+
```

### Exercice 2 : Transformation en 1FN

Transformez la table suivante pour qu'elle soit conforme à la 1FN :

```
RESERVATIONS_HOTEL
+----------+-----------+--------------+----------------------------------+
| NumReserv| DateArrive| NomClient    | Chambres                         |
+----------+-----------+--------------+----------------------------------+
| R001     | 2024-06-01| Dupont Jean  | 101-Simple, 102-Double           |
| R002     | 2024-06-05| Martin Marie | 205-Suite                        |
+----------+-----------+--------------+----------------------------------+
```

### Exercice 3 : Conception d'un modèle en 1FN

Concevez un modèle de base de données en 1FN pour gérer une bibliothèque avec les informations suivantes :
- Un livre peut avoir plusieurs auteurs
- Un livre peut avoir plusieurs exemplaires
- Un lecteur peut emprunter plusieurs livres
- Un emprunt concerne un exemplaire spécifique pour une période donnée

## Résumé du module

Dans ce module, nous avons étudié la Première Forme Normale (1FN) :

- La 1FN exige des valeurs atomiques et l'absence de groupes répétitifs
- Les violations courantes incluent les valeurs multivaluées, les groupes répétitifs et les attributs composés
- La transformation en 1FN nécessite généralement la création de tables supplémentaires
- La 1FN est la base nécessaire pour atteindre les formes normales supérieures

Dans le module suivant, nous étudierons la Deuxième Forme Normale (2FN) qui élimine les dépendances partielles.