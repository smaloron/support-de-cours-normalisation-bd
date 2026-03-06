# Module 4 : La Troisième Forme Normale (3FN)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les critères de la Troisième Forme Normale
- Identifier les dépendances fonctionnelles transitives
- Transformer une table en 2FN vers la 3FN
- Reconnaître l'importance de la 3FN dans la conception de bases de données

## Rappel

Pour qu'une table soit en 3FN, elle doit d'abord être en 2FN. La 3FN s'attaque aux dépendances transitives entre attributs non-clés.

## 1. Définition de la Troisième Forme Normale

### 1.1 Critères de la 3FN

Une table est en Troisième Forme Normale si et seulement si :

1. **Elle est en 2FN** : Respect de tous les critères de la deuxième forme normale

2. **Aucun attribut non-clé ne dépend transitivement de la clé primaire** : Il ne doit pas exister de dépendance fonctionnelle entre attributs non-clés

### 1.2 Qu'est-ce qu'une dépendance transitive ?

Une dépendance transitive existe lorsqu'un attribut non-clé dépend d'un autre attribut non-clé, qui lui-même dépend de la clé primaire.

**Formellement** : Si A → B et B → C, alors A → C est une dépendance transitive.

**Exemple** :

```
EMPLOYES
NumEmploye → NumDepartement (dépendance directe)
NumDepartement → NomDepartement (dépendance directe)
Donc : NumEmploye → NomDepartement (dépendance transitive)
```

NomDepartement dépend de la clé primaire NumEmploye, mais de manière indirecte, via NumDepartement.

### 1.3 Analogie : La chaîne d'informations

Imaginez que vous cherchez l'adresse du responsable d'un employé. Vous commencez avec le numéro d'employé, qui vous donne le numéro de département, qui vous donne le numéro de responsable, qui vous donne enfin l'adresse.

Cette chaîne d'informations crée de la redondance : si plusieurs employés travaillent dans le même département, l'adresse du responsable sera répétée pour chacun d'eux. La 3FN consiste à briser cette chaîne en créant des tables séparées pour chaque niveau d'information.

### 1.4 Différence entre dépendance partielle et transitive

**Dépendance partielle (violation de 2FN)** :
- Concerne les clés primaires composées
- Un attribut dépend d'une partie seulement de la clé primaire

**Dépendance transitive (violation de 3FN)** :
- Concerne les attributs non-clés
- Un attribut non-clé dépend d'un autre attribut non-clé

## 2. Identification des dépendances transitives

### 2.1 Méthode d'analyse

Pour identifier les dépendances transitives dans une table :

1. Vérifier que la table est en 2FN
2. Identifier tous les attributs non-clés
3. Pour chaque attribut non-clé, vérifier s'il détermine d'autres attributs non-clés
4. Si oui, il existe une dépendance transitive

### 2.2 Exemple détaillé

Considérons la table suivante :

```
EMPLOYES (en 2FN mais pas en 3FN)
+------------+-------------+----------------+------------------+-------------------+
| NumEmploye | NomEmploye  | NumDepartement | NomDepartement   | BudgetDepartement |
+------------+-------------+----------------+------------------+-------------------+
| E001       | Dupont      | D01            | Informatique     | 500000            |
| E002       | Martin      | D01            | Informatique     | 500000            |
| E003       | Bernard     | D02            | Comptabilité     | 300000            |
| E004       | Durand      | D01            | Informatique     | 500000            |
+------------+-------------+----------------+------------------+-------------------+
Clé primaire : NumEmploye
```

**Analyse des dépendances** :

- NumEmploye → NomEmploye : dépendance directe (OK)
- NumEmploye → NumDepartement : dépendance directe (OK)
- NumDepartement → NomDepartement : dépendance directe entre non-clés (PROBLÈME)
- NumDepartement → BudgetDepartement : dépendance directe entre non-clés (PROBLÈME)
- NumEmploye → NomDepartement : dépendance transitive (via NumDepartement)
- NumEmploye → BudgetDepartement : dépendance transitive (via NumDepartement)

**Problèmes identifiés** :
- NomDepartement est répété pour tous les employés du même département
- BudgetDepartement est répété pour tous les employés du même département
- Si le budget d'un département change, il faut modifier plusieurs enregistrements

### 2.3 Diagramme des dépendances transitives

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "EMPLOYES (2FN, non 3FN)" as T {
  rectangle "NumEmploye\n(PK)" as NE #LightBlue
  rectangle "NomEmploye" as Nome #LightGreen
  rectangle "NumDepartement" as ND #LightYellow
  rectangle "NomDepartement" as Nomd #FFB6C1
  rectangle "BudgetDepartement" as BD #FFB6C1
}

NE -down-> Nome : dépendance\ndirecte
NE -down-> ND : dépendance\ndirecte
ND -down-> Nomd : dépendance\ntransitive
ND -down-> BD : dépendance\ntransitive

note right of ND
  Attribut non-clé qui
  détermine d'autres
  attributs non-clés
end note

note right of Nomd
  Violation de la 3FN :
  dépendance transitive
  via NumDepartement
end note

note bottom of T
  NumEmploye → NumDepartement → NomDepartement
  NumEmploye → NumDepartement → BudgetDepartement
end note

@enduml
```

## 3. Passage à la Troisième Forme Normale

### 3.1 Méthodologie générale

Pour transformer une table en 3FN :

1. Identifier toutes les dépendances transitives
2. Pour chaque attribut non-clé qui détermine d'autres attributs :
    - Créer une nouvelle table avec cet attribut comme clé primaire
    - Y déplacer tous les attributs qui en dépendent
3. Conserver dans la table d'origine :
    - La clé primaire
    - Les attributs qui dépendent directement de la clé primaire
    - Une référence (clé étrangère) vers la nouvelle table

### 3.2 Exemple de transformation : Employés

**Table initiale (2FN, non 3FN)** :

```
EMPLOYES
+------------+-------------+----------------+------------------+-------------------+
| NumEmploye | NomEmploye  | NumDepartement | NomDepartement   | BudgetDepartement |
+------------+-------------+----------------+------------------+-------------------+
| E001       | Dupont      | D01            | Informatique     | 500000            |
| E002       | Martin      | D01            | Informatique     | 500000            |
| E003       | Bernard     | D02            | Comptabilité     | 300000            |
+------------+-------------+----------------+------------------+-------------------+
Clé primaire : NumEmploye
```

**Transformation en 3FN** :

```
EMPLOYES
+------------+-------------+----------------+
| NumEmploye | NomEmploye  | NumDepartement |
+------------+-------------+----------------+
| E001       | Dupont      | D01            |
| E002       | Martin      | D01            |
| E003       | Bernard     | D02            |
| E004       | Durand      | D01            |
+------------+-------------+----------------+
Clé primaire : NumEmploye
Clé étrangère : NumDepartement référence DEPARTEMENTS

DEPARTEMENTS
+----------------+------------------+-------------------+
| NumDepartement | NomDepartement   | BudgetDepartement |
+----------------+------------------+-------------------+
| D01            | Informatique     | 500000            |
| D02            | Comptabilité     | 300000            |
+----------------+------------------+-------------------+
Clé primaire : NumDepartement
```

**Avantages de cette transformation** :
- Élimination de la redondance (NomDepartement et BudgetDepartement ne sont plus répétés)
- Modification simplifiée (changement de budget : une seule ligne à modifier)
- Pas d'anomalies d'insertion (on peut créer un département sans employés)
- Pas d'anomalies de suppression (supprimer un employé ne supprime pas le département)

### 3.3 Diagramme de transformation

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Table initiale (2FN, non 3FN)" as T1 #FFCCCC {
  rectangle "EMPLOYES" as E1 {
    rectangle "NumEmploye (PK)" as NE1
    rectangle "NomEmploye" as Nome1
    rectangle "NumDepartement" as ND1
    rectangle "NomDepartement" as Nomd1 #FFB6C1
    rectangle "BudgetDepartement" as BD1 #FFB6C1
  }
}

rectangle "Tables normalisées (3FN)" as T2 #CCFFCC {
  rectangle "EMPLOYES" as E2 {
    rectangle "NumEmploye (PK)" as NE2
    rectangle "NomEmploye" as Nome2
    rectangle "NumDepartement (FK)" as ND2
  }
  
  rectangle "DEPARTEMENTS" as D {
    rectangle "NumDepartement (PK)" as ND3
    rectangle "NomDepartement" as Nomd2
    rectangle "BudgetDepartement" as BD2
  }
}

T1 -down-> T2 : Normalisation 3FN

ND3 -down-> ND2 : référence

note right of Nomd1
  Dépendances transitives
  à éliminer
end note

note right of D
  Nouvelle table pour
  les attributs dépendant
  de NumDepartement
end note

@enduml
```

## 4. Cas pratique : Gestion des commandes avec clients

### 4.1 Situation initiale

Reprenons notre système de commandes et ajoutons des informations sur les clients :

```
COMMANDES (2FN, non 3FN)
+--------+------------+------------+-------------+------------------+------------+
| NumCde | DateCde    | NumClient  | NomClient   | VilleClient      | CodePostal |
+--------+------------+------------+-------------+------------------+------------+
| C001   | 2024-01-15 | CL001      | Dupont      | Paris            | 75001      |
| C002   | 2024-01-16 | CL002      | Martin      | Lyon             | 69001      |
| C003   | 2024-01-17 | CL001      | Dupont      | Paris            | 75001      |
| C004   | 2024-01-18 | CL003      | Bernard     | Paris            | 75002      |
+--------+------------+------------+-------------+------------------+------------+
Clé primaire : NumCde
```

### 4.2 Analyse des dépendances

**Dépendances identifiées** :

- NumCde → DateCde : dépendance directe (OK)
- NumCde → NumClient : dépendance directe (OK)
- NumClient → NomClient : dépendance transitive
- NumClient → VilleClient : dépendance transitive
- NumClient → CodePostal : dépendance transitive

**Problèmes** :
- Les informations du client sont répétées pour chaque commande
- Si un client change d'adresse, il faut modifier plusieurs enregistrements

**Note supplémentaire** : Il pourrait également exister une dépendance CodePostal → VilleClient, ce qui créerait une nouvelle dépendance transitive. Nous y reviendrons.

### 4.3 Transformation en 3FN - Première étape

```
COMMANDES
+--------+------------+------------+
| NumCde | DateCde    | NumClient  |
+--------+------------+------------+
| C001   | 2024-01-15 | CL001      |
| C002   | 2024-01-16 | CL002      |
| C003   | 2024-01-17 | CL001      |
| C004   | 2024-01-18 | CL003      |
+--------+------------+------------+
Clé primaire : NumCde
Clé étrangère : NumClient référence CLIENTS

CLIENTS
+------------+-------------+------------------+------------+
| NumClient  | NomClient   | VilleClient      | CodePostal |
+------------+-------------+------------------+------------+
| CL001      | Dupont      | Paris            | 75001      |
| CL002      | Martin      | Lyon             | 69001      |
| CL003      | Bernard     | Paris            | 75002      |
+------------+-------------+------------------+------------+
Clé primaire : NumClient
```

### 4.4 Analyse plus approfondie : Dépendance transitive imbriquée

Dans la table CLIENTS, nous avons potentiellement :
- NumClient → CodePostal
- CodePostal → VilleClient (dans certains pays)

Cela crée une nouvelle dépendance transitive : NumClient → CodePostal → VilleClient

**Question** : Faut-il normaliser davantage ?

**Réponse** : Cela dépend du contexte :
- Si la relation CodePostal → VilleClient est stable et univoque (un code postal = une ville), on peut créer une table CODES_POSTAUX
- Si plusieurs villes peuvent avoir le même code postal ou si cette relation n'est pas importante pour l'application, on peut garder la structure actuelle

**Normalisation complète (optionnelle)** :

```
CLIENTS
+------------+-------------+------------+
| NumClient  | NomClient   | CodePostal |
+------------+-------------+------------+
| CL001      | Dupont      | 75001      |
| CL002      | Martin      | 69001      |
| CL003      | Bernard     | 75002      |
+------------+-------------+------------+
Clé primaire : NumClient
Clé étrangère : CodePostal référence CODES_POSTAUX

CODES_POSTAUX
+------------+------------------+
| CodePostal | VilleClient      |
+------------+------------------+
| 75001      | Paris            |
| 75002      | Paris            |
| 69001      | Lyon             |
+------------+------------------+
Clé primaire : CodePostal
```

### 4.5 Modèle relationnel complet en 3FN

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

entity "CLIENTS" as C {
  * NumClient (PK)
  --
  NomClient
  CodePostal (FK)
}

entity "CODES_POSTAUX" as CP {
  * CodePostal (PK)
  --
  VilleClient
}

entity "COMMANDES" as CMD {
  * NumCde (PK)
  --
  DateCde
  NumClient (FK)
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
  PrixUnit
}

C ||--o{ CMD : "passe"
CMD ||--o{ LC : "contient"
P ||--o{ LC : "figure dans"
CP ||--o{ C : "localise"

note right of C
  Pas de dépendance
  transitive
end note

note right of CP
  Table créée pour
  éliminer la dépendance
  CodePostal → VilleClient
end note

@enduml
```

## 5. Cas pratiques supplémentaires

### 5.1 Exemple : Gestion de bibliothèque

**Table initiale (2FN, non 3FN)** :

```
EMPRUNTS
+------------+------------+------------+--------------+--------------+------------------+
| NumEmprunt | NumLivre   | NumLecteur | DateEmprunt  | NomLecteur   | EmailLecteur     |
+------------+------------+------------+--------------+--------------+------------------+
| EM001      | L001       | LE001      | 2024-01-10   | Dupont       | dupont@email.com |
| EM002      | L002       | LE001      | 2024-01-12   | Dupont       | dupont@email.com |
| EM003      | L003       | LE002      | 2024-01-15   | Martin       | martin@email.com |
+------------+------------+------------+--------------+--------------+------------------+
Clé primaire : NumEmprunt
```

**Dépendances transitives** :
- NumLecteur → NomLecteur
- NumLecteur → EmailLecteur

**Transformation en 3FN** :

```
EMPRUNTS
+------------+------------+------------+--------------+
| NumEmprunt | NumLivre   | NumLecteur | DateEmprunt  |
+------------+------------+------------+--------------+
| EM001      | L001       | LE001      | 2024-01-10   |
| EM002      | L002       | LE001      | 2024-01-12   |
| EM003      | L003       | LE002      | 2024-01-15   |
+------------+------------+------------+--------------+
Clé primaire : NumEmprunt
Clé étrangère : NumLivre référence LIVRES
Clé étrangère : NumLecteur référence LECTEURS

LECTEURS
+------------+--------------+------------------+
| NumLecteur | NomLecteur   | EmailLecteur     |
+------------+--------------+------------------+
| LE001      | Dupont       | dupont@email.com |
| LE002      | Martin       | martin@email.com |
+------------+--------------+------------------+
Clé primaire : NumLecteur
```

### 5.2 Exemple : Gestion des projets

**Table initiale (2FN, non 3FN)** :

```
AFFECTATIONS
+------------+------------+----------+---------------+----------------+
| NumEmploye | NumProjet  | NbHeures | NomResponsable| EmailResponsable|
+------------+------------+----------+---------------+----------------+
| E001       | P001       | 40       | Durand        | durand@mail.com|
| E002       | P001       | 30       | Durand        | durand@mail.com|
| E001       | P002       | 20       | Martin        | martin@mail.com|
+------------+------------+----------+---------------+----------------+
Clé primaire : (NumEmploye, NumProjet)
```

Supposons que : NumProjet → NomResponsable et NumProjet → EmailResponsable

**Transformation en 3FN** :

```
AFFECTATIONS
+------------+------------+----------+
| NumEmploye | NumProjet  | NbHeures |
+------------+------------+----------+
| E001       | P001       | 40       |
| E002       | P001       | 30       |
| E001       | P002       | 20       |
+------------+------------+----------+
Clé primaire : (NumEmploye, NumProjet)
Clé étrangère : NumEmploye référence EMPLOYES
Clé étrangère : NumProjet référence PROJETS

PROJETS
+------------+---------------+------------------+
| NumProjet  | NomResponsable| EmailResponsable |
+------------+---------------+------------------+
| P001       | Durand        | durand@mail.com  |
| P002       | Martin        | martin@mail.com  |
+------------+---------------+------------------+
Clé primaire : NumProjet
```

## 6. Cas particuliers et pièges

### 6.1 Dépendances transitives multiples

Une table peut contenir plusieurs chaînes de dépendances transitives.

**Exemple** :

```
VEHICULES
+---------------+----------+---------------+------------------+-------------+
| Immatriculation| Modele  | CodeCategorie | NomCategorie     | TarifJour   |
+---------------+----------+---------------+------------------+-------------+
| AB-123-CD     | Clio     | CAT1          | Citadine         | 30.00       |
| EF-456-GH     | 308      | CAT2          | Berline          | 45.00       |
+---------------+----------+---------------+------------------+-------------+
```

**Dépendances** :
- Immatriculation → CodeCategorie
- CodeCategorie → NomCategorie
- CodeCategorie → TarifJour

Deux dépendances transitives à éliminer.

### 6.2 Attention aux fausses dépendances transitives

Toutes les dépendances entre attributs non-clés ne sont pas problématiques.

**Exemple** :

```
PRODUITS
+------------+-------------+----------+-------------+
| NumProduit | PrixHT      | TauxTVA  | PrixTTC     |
+------------+-------------+----------+-------------+
| P001       | 100.00      | 20       | 120.00      |
+------------+-------------+----------+-------------+
```

Ici, PrixTTC est calculé à partir de PrixHT et TauxTVA. C'est une dépendance fonctionnelle, mais :
- Soit on ne stocke pas PrixTTC (on le calcule à la volée)
- Soit on le stocke pour des raisons de performance, mais on accepte cette "violation"

**Recommandation** : Éviter de stocker des données calculées sauf nécessité absolue (performance, historique).

### 6.3 Quand arrêter la normalisation ?

La 3FN représente généralement un bon équilibre entre :
- Élimination de la redondance
- Maintien de performances acceptables
- Complexité raisonnable des requêtes

**Cas où on peut s'arrêter à la 3FN** :
- La plupart des applications métier
- Systèmes transactionnels (OLTP)

**Cas où on peut aller au-delà** :
- Systèmes avec exigences d'intégrité très élevées
- Bases de données académiques ou de référence

## 7. Vérification de la conformité à la 3FN

### 7.1 Liste de contrôle

Pour vérifier qu'une table est en 3FN :

1. La table est-elle en 2FN ? (Si non, normaliser d'abord en 2FN)
2. Identifier tous les attributs non-clés
3. Pour chaque attribut non-clé A :
    - Vérifier si A détermine d'autres attributs non-clés
    - Si oui, il existe une dépendance transitive
4. S'il n'existe aucune dépendance transitive, la table est en 3FN

### 7.2 Exemples de vérification

**Exemple 1** :

```
PRODUITS
+------------+-------------+-------------+
| NumProduit | NomProduit  | PrixUnit    |
+------------+-------------+-------------+
Clé primaire : NumProduit
```

**Vérification** :
- En 2FN : OUI (clé simple)
- Attributs non-clés : NomProduit, PrixUnit
- NomProduit détermine-t-il PrixUnit ? NON
- PrixUnit détermine-t-il NomProduit ? NON

**Conclusion** : Table en 3FN

**Exemple 2** :

```
EMPLOYES
+------------+-------------+----------------+------------------+
| NumEmploye | NomEmploye  | NumDepartement | NomDepartement   |
+------------+-------------+----------------+------------------+
Clé primaire : NumEmploye
```

**Vérification** :
- En 2FN : OUI
- Attributs non-clés : NomEmploye, NumDepartement, NomDepartement
- NumDepartement → NomDepartement : OUI (dépendance transitive)

**Conclusion** : Table NON conforme à la 3FN

## 8. Exercices pratiques

### Exercice 1 : Identification des violations

Identifiez les violations de la 3FN dans les tables suivantes :

**Table A : FACTURES**
```
+------------+------------+-------------+--------------+------------------+
| NumFacture | NumClient  | DateFacture | NomClient    | VilleClient      |
+------------+------------+-------------+--------------+------------------+
| F001       | CL001      | 2024-01-15  | Dupont       | Paris            |
| F002       | CL002      | 2024-01-16  | Martin       | Lyon             |
| F003       | CL001      | 2024-01-20  | Dupont       | Paris            |
+------------+------------+-------------+--------------+------------------+
Clé primaire : NumFacture
```

**Table B : ARTICLES**
```
+------------+-------------+---------------+-----------------+------------------+
| NumArticle | TitreArticle| NumAuteur     | NomAuteur       | EmailAuteur      |
+------------+-------------+---------------+-----------------+------------------+
| A001       | SQL avancé  | AU001         | Dupont          | dupont@mail.com  |
| A002       | Python      | AU002         | Martin          | martin@mail.com  |
| A003       | NoSQL       | AU001         | Dupont          | dupont@mail.com  |
+------------+-------------+---------------+-----------------+------------------+
Clé primaire : NumArticle
```

**Table C : COURS**
```
+----------+-------------+-----------+--------------+------------------+
| NumCours | NomCours    | NumSalle  | Batiment     | Capacite         |
+----------+-------------+-----------+--------------+------------------+
| C101     | Mathématiques| S201     | Bâtiment A   | 30               |
| C102     | Physique    | S202      | Bâtiment A   | 40               |
| C103     | Chimie      | S201      | Bâtiment A   | 30               |
+----------+-------------+-----------+--------------+------------------+
Clé primaire : NumCours
```

### Exercice 2 : Transformation en 3FN

Transformez la table suivante pour qu'elle soit conforme à la 3FN :

```
LIVRAISONS
+----------+------------+---------------+------------------+-----------------+
| NumLivr  | DateLivr   | NumTransport  | NomTransporteur  | TelTransporteur |
+----------+------------+---------------+------------------+-----------------+
| L001     | 2024-01-15 | T001          | Express Delivery | 0601020304      |
| L002     | 2024-01-16 | T002          | Fast Shipping    | 0612345678      |
| L003     | 2024-01-17 | T001          | Express Delivery | 0601020304      |
+----------+------------+---------------+------------------+-----------------+
Clé primaire : NumLivr
```

### Exercice 3 : Analyse complète

Soit la table suivante :

```
RESERVATIONS_VOLS
+----------+----------+------------+-------------+---------------+-----------------+
| NumReserv| NumVol   | DateReserv | NumPassager | NomPassager   | VilleDepart     |
+----------+----------+------------+-------------+---------------+-----------------+
| R001     | V001     | 2024-06-01 | P001        | Dupont        | Paris           |
| R002     | V002     | 2024-06-02 | P002        | Martin        | Lyon            |
| R003     | V001     | 2024-06-01 | P003        | Bernard       | Paris           |
+----------+----------+------------+-------------+---------------+-----------------+
Clé primaire : NumReserv
```

Sachant que :
- NumPassager → NomPassager
- NumVol → VilleDepart

Questions :
1. La table est-elle en 2FN ?
2. Identifiez toutes les dépendances transitives
3. Proposez une normalisation en 3FN

### Exercice 4 : Cas complexe

Soit la table suivante :

```
EVALUATIONS
+------------+----------+----------+--------------+-------------+-----------------+
| NumEtudiant| NumCours | NumProf  | NomEtudiant  | NomCours    | NomProfesseur   |
+------------+----------+----------+--------------+-------------+-----------------+
| E001       | C101     | P001     | Dupont       | Mathématiques| Dr. Martin     |
| E002       | C101     | P001     | Martin       | Mathématiques| Dr. Martin     |
| E001       | C102     | P002     | Dupont       | Physique    | Dr. Durand      |
+------------+----------+----------+--------------+-------------+-----------------+
Clé primaire : (NumEtudiant, NumCours)
```

Questions :
1. La table est-elle en 2FN ? Justifiez
2. Si elle n'est pas en 2FN, transformez-la d'abord en 2FN
3. Vérifiez ensuite la conformité à la 3FN et normalisez si nécessaire

## 9. Corrections des exercices du Module 3

### Exercice 1 : Identification des violations de la 2FN

**Table A : EXAMENS**

**Violations identifiées** :
- NumEtudiant → NomEtudiant (dépendance partielle)
- NumCours → NomCours (dépendance partielle)
- NumCours → DateExam (dépendance partielle - si la date d'examen est la même pour tous les étudiants d'un cours)

La table n'est pas en 2FN car elle contient des dépendances partielles.

**Table B : VENTES**

**Violations identifiées** :
Aucune violation de la 2FN. La clé primaire est simple (NumVente), donc la table est automatiquement en 2FN si elle est en 1FN.

Cependant, il existe des dépendances transitives (violations de la 3FN) :
- NumVendeur → NomVendeur
- NumClient → NomClient

### Exercice 2 : Transformation en 2FN

**Table initiale** :
```
RESERVATIONS_CHAMBRES
+----------+----------+------------+--------------+-------------+----------------+
| NumHotel | NumChamb | DateReserv | NomHotel     | TypeChambre | NomClient      |
+----------+----------+------------+--------------+-------------+----------------+
Clé primaire : (NumHotel, NumChamb, DateReserv)
```

**Analyse des dépendances** :
- NumHotel → NomHotel (dépendance partielle)
- (NumHotel, NumChamb) → TypeChambre (dépendance partielle)
- (NumHotel, NumChamb, DateReserv) → NomClient (dépendance complète)

**Solution en 2FN** :

```
HOTELS
+----------+--------------+
| NumHotel | NomHotel     |
+----------+--------------+
| H001     | Grand Hotel  |
| H002     | Hotel Paris  |
+----------+--------------+
Clé primaire : NumHotel

CHAMBRES
+----------+----------+-------------+
| NumHotel | NumChamb | TypeChambre |
+----------+----------+-------------+
| H001     | 101      | Simple      |
| H001     | 102      | Double      |
| H002     | 201      | Suite       |
+----------+----------+-------------+
Clé primaire : (NumHotel, NumChamb)
Clé étrangère : NumHotel référence HOTELS

RESERVATIONS
+----------+----------+------------+------------+
| NumHotel | NumChamb | DateReserv | NomClient  |
+----------+----------+------------+------------+
| H001     | 101      | 2024-06-01 | Dupont     |
| H001     | 102      | 2024-06-01 | Martin     |
| H002     | 201      | 2024-06-02 | Bernard    |
+----------+----------+------------+------------+
Clé primaire : (NumHotel, NumChamb, DateReserv)
Clé étrangère : (NumHotel, NumChamb) référence CHAMBRES
```

### Exercice 3 : Analyse complète {id="exercice-3-analyse-compl-te_1"}

**Table initiale** :
```
LIVRAISONS
+----------+------------+------------+--------------+-------------+-------------+------------+
| NumCde   | NumProduit | NumLivr    | DateCde      | NomProduit  | DateLivr    | QteLivree  |
+----------+------------+------------+--------------+-------------+-------------+------------+
Clé primaire : (NumCde, NumProduit, NumLivr)
```

**1. Dépendances fonctionnelles identifiées** :
- NumCde → DateCde (dépendance partielle)
- NumProduit → NomProduit (dépendance partielle)
- NumLivr → DateLivr (dépendance partielle)
- (NumCde, NumProduit, NumLivr) → QteLivree (dépendance complète)

**2. Dépendances partielles identifiées** :
Toutes les dépendances ci-dessus sauf la dernière sont partielles.

**3. Normalisation en 2FN** :

```
COMMANDES
+----------+--------------+
| NumCde   | DateCde      |
+----------+--------------+
| C001     | 2024-01-10   |
| C002     | 2024-01-12   |
+----------+--------------+
Clé primaire : NumCde

PRODUITS
+------------+-------------+
| NumProduit | NomProduit  |
+------------+-------------+
| P001       | Laptop      |
| P002       | Souris      |
+------------+-------------+
Clé primaire : NumProduit

LIVRAISONS
+----------+-------------+
| NumLivr  | DateLivr    |
+----------+-------------+
| L001     | 2024-01-15  |
| L002     | 2024-01-17  |
+----------+-------------+
Clé primaire : NumLivr

DETAILS_LIVRAISONS
+----------+------------+----------+------------+
| NumCde   | NumProduit | NumLivr  | QteLivree  |
+----------+------------+----------+------------+
| C001     | P001       | L001     | 2          |
| C001     | P002       | L001     | 5          |
| C002     | P001       | L002     | 1          |
+----------+------------+----------+------------+
Clé primaire : (NumCde, NumProduit, NumLivr)
Clé étrangère : NumCde référence COMMANDES
Clé étrangère : NumProduit référence PRODUITS
Clé étrangère : NumLivr référence LIVRAISONS
```

## Résumé du module

Dans ce module, nous avons étudié la Troisième Forme Normale (3FN) :

- La 3FN élimine les dépendances transitives entre attributs non-clés
- Une dépendance transitive existe quand un attribut non-clé dépend d'un autre attribut non-clé
- La transformation en 3FN nécessite de créer des tables séparées pour chaque groupe d'attributs liés par dépendance
- La 3FN représente généralement un bon compromis entre normalisation et performance
- La plupart des applications métier s'arrêtent à la 3FN

Dans le module suivant, nous étudierons la Forme Normale de Boyce-Codd (FNBC) qui représente une version plus stricte de la 3FN.