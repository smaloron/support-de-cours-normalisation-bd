# Module 3 : La Deuxième Forme Normale (2FN)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les critères de la Deuxième Forme Normale
- Identifier les dépendances fonctionnelles partielles
- Transformer une table en 1FN vers la 2FN
- Reconnaître les situations où la 2FN s'applique

## Rappel

Pour qu'une table soit en 2FN, elle doit d'abord être en 1FN. La 2FN s'attaque spécifiquement aux problèmes liés aux clés primaires composées.

## 1. Définition de la Deuxième Forme Normale

### 1.1 Critères de la 2FN

Une table est en Deuxième Forme Normale si et seulement si :

1. **Elle est en 1FN** : Respect de tous les critères de la première forme normale

2. **Tous les attributs non-clés dépendent de la totalité de la clé primaire** : Il ne doit pas exister de dépendance fonctionnelle partielle

### 1.2 Qu'est-ce qu'une dépendance partielle ?

Une dépendance partielle se produit lorsqu'un attribut non-clé dépend seulement d'une partie de la clé primaire composée, et non de la clé primaire complète.

**Exemple** :

Si la clé primaire est (NumCommande, NumProduit) :
- (NumCommande, NumProduit) → Quantité : dépendance complète (OK)
- (NumCommande, NumProduit) → DateCommande : dépendance partielle (PROBLÈME)

DateCommande ne dépend que de NumCommande, pas de NumProduit.

### 1.3 Analogie : Le classeur mal organisé

Imaginez un classeur où chaque fiche est identifiée par deux informations : le numéro de projet ET le numéro d'employé. Sur chaque fiche, vous notez des informations sur la tâche effectuée par cet employé sur ce projet.

Si vous ajoutez sur cette même fiche le budget total du projet (qui ne dépend que du numéro de projet, pas de l'employé), vous créez une redondance : cette information sera répétée sur toutes les fiches concernant le même projet.

La 2FN consiste à créer un classeur séparé pour les informations qui ne dépendent que du projet, et un autre pour les informations qui dépendent de la combinaison projet-employé.

### 1.4 Cas particulier important

**Si la clé primaire est simple (un seul attribut), la table est automatiquement en 2FN** (à condition d'être en 1FN).

La 2FN ne concerne que les tables ayant une clé primaire composée de plusieurs attributs.

## 2. Identification des dépendances partielles

### 2.1 Méthode d'analyse

Pour identifier les dépendances partielles dans une table :

1. Identifier la clé primaire
2. Si la clé primaire est composée, examiner chaque attribut non-clé
3. Pour chaque attribut non-clé, déterminer s'il dépend de toute la clé ou seulement d'une partie
4. Les attributs qui dépendent d'une partie seulement créent une dépendance partielle

### 2.2 Exemple détaillé

Considérons la table suivante :

```
INSCRIPTIONS (en 1FN mais pas en 2FN)
+------------+----------+--------------+-------------+-----------------+---------------+
| NumEtudiant| NumCours | NomEtudiant  | NomCours    | NomProfesseur   | DateInscript  |
+------------+----------+--------------+-------------+-----------------+---------------+
| E001       | C101     | Dupont       | Mathématiques| Dr. Martin     | 2024-01-15    |
| E001       | C102     | Dupont       | Physique    | Dr. Durand      | 2024-01-16    |
| E002       | C101     | Martin       | Mathématiques| Dr. Martin     | 2024-01-15    |
| E003       | C102     | Bernard      | Physique    | Dr. Durand      | 2024-01-17    |
+------------+----------+--------------+-------------+-----------------+---------------+
Clé primaire : (NumEtudiant, NumCours)
```

**Analyse des dépendances** :

- (NumEtudiant, NumCours) → DateInscript : dépendance complète (OK)
- NumEtudiant → NomEtudiant : dépendance partielle (PROBLÈME)
- NumCours → NomCours : dépendance partielle (PROBLÈME)
- NumCours → NomProfesseur : dépendance partielle (PROBLÈME)

**Problèmes identifiés** :
- NomEtudiant est répété pour chaque cours suivi par un étudiant
- NomCours et NomProfesseur sont répétés pour chaque étudiant inscrit au cours

### 2.3 Diagramme des dépendances

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "INSCRIPTIONS (1FN, non 2FN)" as T {
  rectangle "NumEtudiant\n(PK partielle)" as NE #LightBlue
  rectangle "NumCours\n(PK partielle)" as NC #LightBlue
  rectangle "NomEtudiant" as Nome #FFB6C1
  rectangle "NomCours" as Nomc #FFB6C1
  rectangle "NomProfesseur" as Nomp #FFB6C1
  rectangle "DateInscript" as DI #LightGreen
}

NE -down-> Nome : dépendance\npartielle
NC -down-> Nomc : dépendance\npartielle
NC -down-> Nomp : dépendance\npartielle

NE -[hidden]-> NC
NC -[hidden]-> DI

note right of Nome
  Violation de la 2FN :
  dépend uniquement
  de NumEtudiant
end note

note right of Nomc
  Violation de la 2FN :
  dépend uniquement
  de NumCours
end note

note right of DI
  Dépendance complète :
  dépend de la clé
  primaire entière
end note

@enduml
```

## 3. Passage à la Deuxième Forme Normale

### 3.1 Méthodologie générale

Pour transformer une table en 2FN :

1. Identifier toutes les dépendances partielles
2. Pour chaque partie de la clé primaire qui crée une dépendance partielle :
    - Créer une nouvelle table avec cette partie de clé comme clé primaire
    - Y déplacer tous les attributs qui en dépendent
3. Conserver dans la table d'origine uniquement :
    - La clé primaire complète
    - Les attributs qui dépendent de la clé primaire complète

### 3.2 Exemple de transformation : Inscriptions

**Table initiale (1FN, non 2FN)** :

```
INSCRIPTIONS
+------------+----------+--------------+-------------+-----------------+---------------+
| NumEtudiant| NumCours | NomEtudiant  | NomCours    | NomProfesseur   | DateInscript  |
+------------+----------+--------------+-------------+-----------------+---------------+
| E001       | C101     | Dupont       | Mathématiques| Dr. Martin     | 2024-01-15    |
| E001       | C102     | Dupont       | Physique    | Dr. Durand      | 2024-01-16    |
| E002       | C101     | Martin       | Mathématiques| Dr. Martin     | 2024-01-15    |
+------------+----------+--------------+-------------+-----------------+---------------+
Clé primaire : (NumEtudiant, NumCours)
```

**Transformation en 2FN** :

```
ETUDIANTS
+------------+--------------+
| NumEtudiant| NomEtudiant  |
+------------+--------------+
| E001       | Dupont       |
| E002       | Martin       |
| E003       | Bernard      |
+------------+--------------+
Clé primaire : NumEtudiant

COURS
+----------+-------------+-----------------+
| NumCours | NomCours    | NomProfesseur   |
+----------+-------------+-----------------+
| C101     | Mathématiques| Dr. Martin     |
| C102     | Physique    | Dr. Durand      |
+----------+-------------+-----------------+
Clé primaire : NumCours

INSCRIPTIONS
+------------+----------+---------------+
| NumEtudiant| NumCours | DateInscript  |
+------------+----------+---------------+
| E001       | C101     | 2024-01-15    |
| E001       | C102     | 2024-01-16    |
| E002       | C101     | 2024-01-15    |
| E003       | C102     | 2024-01-17    |
+------------+----------+---------------+
Clé primaire : (NumEtudiant, NumCours)
Clé étrangère : NumEtudiant référence ETUDIANTS
Clé étrangère : NumCours référence COURS
```

**Avantages de cette transformation** :
- Élimination de la redondance
- Chaque information n'existe qu'à un seul endroit
- Mise à jour simplifiée (changement de nom d'étudiant ou de professeur)
- Pas d'anomalies d'insertion ou de suppression

### 3.3 Diagramme de transformation

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Table initiale (1FN, non 2FN)" as T1 #FFCCCC {
  rectangle "INSCRIPTIONS" as I1 {
    rectangle "NumEtudiant (PK)" as NE1
    rectangle "NumCours (PK)" as NC1
    rectangle "NomEtudiant" as Nome1 #FFB6C1
    rectangle "NomCours" as Nomc1 #FFB6C1
    rectangle "NomProfesseur" as Nomp1 #FFB6C1
    rectangle "DateInscript" as DI1
  }
}

rectangle "Tables normalisées (2FN)" as T2 #CCFFCC {
  rectangle "ETUDIANTS" as E {
    rectangle "NumEtudiant (PK)" as NE2
    rectangle "NomEtudiant" as Nome2
  }
  
  rectangle "COURS" as C {
    rectangle "NumCours (PK)" as NC2
    rectangle "NomCours" as Nomc2
    rectangle "NomProfesseur" as Nomp2
  }
  
  rectangle "INSCRIPTIONS" as I2 {
    rectangle "NumEtudiant (PK, FK)" as NE3
    rectangle "NumCours (PK, FK)" as NC3
    rectangle "DateInscript" as DI2
  }
}

T1 -down-> T2 : Normalisation 2FN

NE2 -down-> NE3 : référence
NC2 -down-> NC3 : référence

note right of Nome1
  Dépendances partielles
  à éliminer
end note

note right of I2
  Ne contient que les attributs
  dépendant de la clé complète
end note

@enduml
```

## 4. Cas pratique : Gestion des commandes

### 4.1 Situation initiale

Une entreprise utilise la table suivante pour gérer les lignes de commande :

```
LIGNES_COMMANDES (1FN, non 2FN)
+--------+------------+------------+-------------+-------------+-----------+----------+
| NumCde | NumProduit | DateCde    | NomProduit  | PrixUnit    | Quantite  | PrixLigne|
+--------+------------+------------+-------------+-------------+-----------+----------+
| C001   | P001       | 2024-01-15 | Laptop      | 1500.00     | 2         | 3000.00  |
| C001   | P002       | 2024-01-15 | Souris      | 25.00       | 5         | 125.00   |
| C002   | P001       | 2024-01-16 | Laptop      | 1500.00     | 1         | 1500.00  |
| C002   | P003       | 2024-01-16 | Clavier     | 45.00       | 3         | 135.00   |
+--------+------------+------------+-------------+-------------+-----------+----------+
Clé primaire : (NumCde, NumProduit)
```

### 4.2 Analyse des dépendances

**Dépendances identifiées** :

- NumCde → DateCde : dépendance partielle
- NumProduit → NomProduit : dépendance partielle
- NumProduit → PrixUnit : dépendance partielle
- (NumCde, NumProduit) → Quantite : dépendance complète
- (NumCde, NumProduit) → PrixLigne : dépendance complète

**Problèmes** :
- DateCde est répétée pour chaque produit de la commande
- NomProduit et PrixUnit sont répétés pour chaque commande contenant ce produit

### 4.3 Transformation en 2FN

```
COMMANDES
+--------+------------+
| NumCde | DateCde    |
+--------+------------+
| C001   | 2024-01-15 |
| C002   | 2024-01-16 |
+--------+------------+
Clé primaire : NumCde

PRODUITS
+------------+-------------+-------------+
| NumProduit | NomProduit  | PrixUnit    |
+------------+-------------+-------------+
| P001       | Laptop      | 1500.00     |
| P002       | Souris      | 25.00       |
| P003       | Clavier     | 45.00       |
+------------+-------------+-------------+
Clé primaire : NumProduit

LIGNES_COMMANDES
+--------+------------+-----------+-------------+
| NumCde | NumProduit | Quantite  | PrixLigne   |
+--------+------------+-----------+-------------+
| C001   | P001       | 2         | 3000.00     |
| C001   | P002       | 5         | 125.00      |
| C002   | P001       | 1         | 1500.00     |
| C002   | P003       | 3         | 135.00      |
+--------+------------+-----------+-------------+
Clé primaire : (NumCde, NumProduit)
Clé étrangère : NumCde référence COMMANDES
Clé étrangère : NumProduit référence PRODUITS
```

### 4.4 Modèle relationnel en 2FN

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

entity "COMMANDES" as CMD {
  * NumCde (PK)
  --
  DateCde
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

CMD ||--o{ LC : "contient"
P ||--o{ LC : "figure dans"

note right of CMD
  Attributs dépendant
  uniquement de NumCde
end note

note right of P
  Attributs dépendant
  uniquement de NumProduit
end note

note bottom of LC
  Attributs dépendant de
  la clé complète
  (NumCde, NumProduit)
end note

@enduml
```

## 5. Cas particuliers et pièges

### 5.1 Table déjà en 2FN

Si une table a une clé primaire simple (non composée), elle est automatiquement en 2FN (si elle est en 1FN).

**Exemple** :

```
CLIENTS
+------------+-------------+------------------+----------------+
| NumClient  | NomClient   | AdresseClient    | TelephoneClient|
+------------+-------------+------------------+----------------+
| C001       | Dupont      | 12 rue de Paris  | 0601020304     |
| C002       | Martin      | 8 av. Victor Hugo| 0612345678     |
+------------+-------------+------------------+----------------+
Clé primaire : NumClient (simple)
```

Cette table est automatiquement en 2FN car il ne peut pas y avoir de dépendance partielle avec une clé simple.

### 5.2 Attention aux attributs calculés

Dans l'exemple des commandes, PrixLigne pourrait être calculé : PrixLigne = Quantite × PrixUnit

Cela soulève une question : faut-il stocker PrixLigne ou le calculer à la volée ?

**Arguments pour le stocker** :
- Le prix peut changer : on veut conserver le prix au moment de la commande
- Performance : évite de faire le calcul à chaque requête

**Arguments pour le calculer** :
- Évite la redondance
- Garantit la cohérence

**Solution pratique** : Stocker PrixLigne dans LIGNES_COMMANDES pour conserver le prix historique, même si le prix unitaire change dans PRODUITS.

### 5.3 Clés primaires composées de trois attributs ou plus

Le principe de la 2FN s'applique de la même manière avec des clés composées de trois attributs ou plus.

**Exemple** :

```
AFFECTATIONS
Clé primaire : (NumEmploye, NumProjet, DateDebut)
```

Un attribut est en violation de la 2FN s'il dépend de :
- NumEmploye seulement
- NumProjet seulement
- (NumEmploye, NumProjet) seulement
- ou toute autre combinaison partielle

## 6. Vérification de la conformité à la 2FN

### 6.1 Liste de contrôle

Pour vérifier qu'une table est en 2FN :

1. La table est-elle en 1FN ? (Si non, normaliser d'abord en 1FN)
2. La clé primaire est-elle simple (un seul attribut) ? (Si oui, la table est automatiquement en 2FN)
3. Si la clé primaire est composée :
    - Lister toutes les dépendances fonctionnelles
    - Vérifier que chaque attribut non-clé dépend de la totalité de la clé primaire
    - S'il existe des dépendances partielles, la table n'est pas en 2FN

### 6.2 Exemples de vérification

**Exemple 1** :

```
EMPLOYES
+------------+-------------+---------------+
| NumEmploye | NomEmploye  | NumDepartement|
+------------+-------------+---------------+
Clé primaire : NumEmploye
```

**Vérification** :
- En 1FN : OUI
- Clé simple : OUI

**Conclusion** : Table automatiquement en 2FN

**Exemple 2** :

```
AFFECTATIONS
+------------+------------+----------+---------------+-------------+
| NumEmploye | NumProjet  | NbHeures | NomEmploye    | NomProjet   |
+------------+------------+----------+---------------+-------------+
Clé primaire : (NumEmploye, NumProjet)
```

**Analyse des dépendances** :
- NumEmploye → NomEmploye : dépendance partielle
- NumProjet → NomProjet : dépendance partielle
- (NumEmploye, NumProjet) → NbHeures : dépendance complète

**Conclusion** : Table NON conforme à la 2FN (présence de dépendances partielles)

## 7. Exercices pratiques

### Exercice 1 : Identification des violations

Identifiez les violations de la 2FN dans les tables suivantes :

**Table A : EXAMENS**
```
+------------+----------+----------+--------------+-------------+----------+
| NumEtudiant| NumCours | DateExam | NomEtudiant  | NomCours    | Note     |
+------------+----------+----------+--------------+-------------+----------+
| E001       | C101     | 15/01/24 | Dupont       | Mathématiques| 15       |
| E001       | C102     | 18/01/24 | Dupont       | Physique    | 14       |
| E002       | C101     | 15/01/24 | Martin       | Mathématiques| 16       |
+------------+----------+----------+--------------+-------------+----------+
Clé primaire : (NumEtudiant, NumCours)
```

**Table B : VENTES**
```
+----------+------------+------------+-------------+-------------+-------------+
| NumVente | NumVendeur | NumClient  | DateVente   | NomVendeur  | NomClient   |
+----------+------------+------------+-------------+-------------+-------------+
| V001     | VD01       | CL01       | 2024-01-15  | Dupont      | Martin      |
| V002     | VD01       | CL02       | 2024-01-16  | Dupont      | Bernard     |
| V003     | VD02       | CL01       | 2024-01-17  | Sophie      | Martin      |
+----------+------------+------------+-------------+-------------+-------------+
Clé primaire : NumVente
```

### Exercice 2 : Transformation en 2FN

Transformez la table suivante pour qu'elle soit conforme à la 2FN :

```
RESERVATIONS_CHAMBRES
+----------+----------+------------+--------------+-------------+----------------+
| NumHotel | NumChamb | DateReserv | NomHotel     | TypeChambre | NomClient      |
+----------+----------+------------+--------------+-------------+----------------+
| H001     | 101      | 2024-06-01 | Grand Hotel  | Simple      | Dupont         |
| H001     | 102      | 2024-06-01 | Grand Hotel  | Double      | Martin         |
| H002     | 201      | 2024-06-02 | Hotel Paris  | Suite       | Bernard        |
+----------+----------+------------+--------------+-------------+----------------+
Clé primaire : (NumHotel, NumChamb, DateReserv)
```

### Exercice 3 : Analyse complète

Soit la table suivante :

```
LIVRAISONS
+----------+------------+------------+--------------+-------------+-------------+------------+
| NumCde   | NumProduit | NumLivr    | DateCde      | NomProduit  | DateLivr    | QteLivree  |
+----------+------------+------------+--------------+-------------+-------------+------------+
| C001     | P001       | L001       | 2024-01-10   | Laptop      | 2024-01-15  | 2          |
| C001     | P002       | L001       | 2024-01-10   | Souris      | 2024-01-15  | 5          |
| C002     | P001       | L002       | 2024-01-12   | Laptop      | 2024-01-17  | 1          |
+----------+------------+------------+--------------+-------------+-------------+------------+
Clé primaire : (NumCde, NumProduit, NumLivr)
```

Questions :
1. Identifiez toutes les dépendances fonctionnelles
2. Identifiez les dépendances partielles
3. Proposez une normalisation en 2FN

## 8. Corrections des exercices du Module 2

### Exercice 1 : Identification des violations de la 1FN

**Table A : FORMATIONS**

**Violations identifiées** :
- L'attribut "Participants" contient plusieurs valeurs séparées par des virgules (valeurs non atomiques)

**Table B : EMPLOYES**

**Violations identifiées** :
- Groupes répétitifs : Langue1, Langue2, Langue3

**Table C : LIVRES**

**Violations identifiées** :
- L'attribut "Auteurs" contient plusieurs valeurs (valeurs non atomiques)

### Exercice 2 : Transformation en 1FN

**Table initiale** :
```
RESERVATIONS_HOTEL
+----------+-----------+--------------+----------------------------------+
| NumReserv| DateArrive| NomClient    | Chambres                         |
+----------+-----------+--------------+----------------------------------+
| R001     | 2024-06-01| Dupont Jean  | 101-Simple, 102-Double           |
| R002     | 2024-06-05| Martin Marie | 205-Suite                        |
+----------+-----------+--------------+----------------------------------+
```

**Solution en 1FN** :

```
CLIENTS
+------------+---------+-----------+
| NumClient  | Prenom  | Nom       |
+------------+---------+-----------+
| CL001      | Jean    | Dupont    |
| CL002      | Marie   | Martin    |
+------------+---------+-----------+
Clé primaire : NumClient

RESERVATIONS
+----------+------------+------------+
| NumReserv| DateArrive | NumClient  |
+----------+------------+------------+
| R001     | 2024-06-01 | CL001      |
| R002     | 2024-06-05 | CL002      |
+----------+------------+------------+
Clé primaire : NumReserv
Clé étrangère : NumClient référence CLIENTS

CHAMBRES_RESERVEES
+----------+------------+-------------+
| NumReserv| NumChambre | TypeChambre |
+----------+------------+-------------+
| R001     | 101        | Simple      |
| R001     | 102        | Double      |
| R002     | 205        | Suite       |
+----------+------------+-------------+
Clé primaire : (NumReserv, NumChambre)
Clé étrangère : NumReserv référence RESERVATIONS
```

### Exercice 3 : Conception d'un modèle en 1FN pour une bibliothèque

**Solution** :

```
LIVRES
+----------+-------------------+--------------+
| ISBN     | Titre             | Editeur      |
+----------+-------------------+--------------+
| 123456   | Base de données   | TechBooks    |
| 789012   | Programmation     | CodePress    |
+----------+-------------------+--------------+
Clé primaire : ISBN

AUTEURS
+------------+-------------+--------------+
| NumAuteur  | NomAuteur   | PrenomAuteur |
+------------+-------------+--------------+
| A001       | Dupont      | Jean         |
| A002       | Martin      | Marie        |
+------------+-------------+--------------+
Clé primaire : NumAuteur

AUTEURS_LIVRES
+----------+------------+
| ISBN     | NumAuteur  |
+----------+------------+
| 123456   | A001       |
| 123456   | A002       |
| 789012   | A001       |
+----------+------------+
Clé primaire : (ISBN, NumAuteur)
Clé étrangère : ISBN référence LIVRES
Clé étrangère : NumAuteur référence AUTEURS

EXEMPLAIRES
+------------+----------+--------------+------------+
| NumExemp   | ISBN     | Etat         | DateAchat  |
+------------+----------+--------------+------------+
| EX001      | 123456   | Bon          | 2023-01-10 |
| EX002      | 123456   | Bon          | 2023-01-10 |
| EX003      | 789012   | Abimé        | 2023-02-15 |
+------------+----------+--------------+------------+
Clé primaire : NumExemp
Clé étrangère : ISBN référence LIVRES

LECTEURS
+------------+-------------+-----------------+
| NumLecteur | NomLecteur  | AdresseLecteur  |
+------------+-------------+-----------------+
| L001       | Durand      | 10 rue Paris    |
| L002       | Bernard     | 5 av. Hugo      |
+------------+-------------+-----------------+
Clé primaire : NumLecteur

EMPRUNTS
+------------+------------+------------+--------------+--------------+
| NumEmprunt | NumExemp   | NumLecteur | DateEmprunt  | DateRetour   |
+------------+------------+------------+--------------+--------------+
| EM001      | EX001      | L001       | 2024-01-10   | 2024-01-24   |
| EM002      | EX002      | L002       | 2024-01-12   | NULL         |
| EM003      | EX003      | L001       | 2024-01-15   | NULL         |
+------------+------------+------------+--------------+--------------+
Clé primaire : NumEmprunt
Clé étrangère : NumExemp référence EXEMPLAIRES
Clé étrangère : NumLecteur référence LECTEURS
```

## Résumé du module

Dans ce module, nous avons étudié la Deuxième Forme Normale (2FN) :

- La 2FN élimine les dépendances partielles dans les tables avec clés primaires composées
- Une dépendance partielle se produit quand un attribut dépend d'une partie seulement de la clé primaire
- La transformation en 2FN nécessite de créer des tables séparées pour les attributs dépendant de chaque partie de la clé
- Les tables avec clé primaire simple sont automatiquement en 2FN
- La 2FN améliore l'intégrité des données et réduit la redondance

Dans le module suivant, nous étudierons la Troisième Forme Normale (3FN) qui élimine les dépendances transitives.