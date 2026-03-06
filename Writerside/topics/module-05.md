# Module 5 : La Forme Normale de Boyce-Codd (FNBC)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les critères de la Forme Normale de Boyce-Codd
- Identifier les différences entre la 3FN et la FNBC
- Reconnaître les situations où une table en 3FN n'est pas en FNBC
- Transformer une table en 3FN vers la FNBC

## Rappel

La FNBC (ou BCNF - Boyce-Codd Normal Form) est une version plus stricte de la 3FN. Toute table en FNBC est
nécessairement en 3FN, mais l'inverse n'est pas toujours vrai.

## 1. Définition de la Forme Normale de Boyce-Codd

### 1.1 Critères de la FNBC

Une table est en Forme Normale de Boyce-Codd si et seulement si :

1. **Elle est en 3FN** : Respect de tous les critères de la troisième forme normale

2. **Pour toute dépendance fonctionnelle non triviale A → B, A est une clé candidate** : Tout déterminant doit être une
   clé candidate

### 1.2 Définition formelle

**Dépendance fonctionnelle non triviale** : Une dépendance A → B est non triviale si B n'est pas un sous-ensemble de A.

**Exemples** :

- (NumEmploye, Nom) → Nom : dépendance triviale (Nom est dans la partie droite)
- NumEmploye → Nom : dépendance non triviale

**Règle FNBC** : Pour chaque dépendance non triviale A → B, A doit être une clé candidate (ou une superclé).

### 1.3 Différence entre 3FN et FNBC

**3FN** : Pas de dépendances transitives entre attributs non-clés

- Permet qu'un attribut non-clé détermine un autre attribut non-clé dans certains cas particuliers

**FNBC** : Tout déterminant doit être une clé candidate

- Plus restrictive que la 3FN
- Élimine certaines anomalies que la 3FN ne traite pas

### 1.4 Analogie : Le système de responsabilité

Imaginez une organisation où seuls les managers (clés candidates) peuvent prendre des décisions (déterminer d'autres
informations). La 3FN permet qu'un employé ordinaire prenne certaines décisions dans des cas spécifiques. La FNBC, plus
stricte, exige que TOUTES les décisions soient prises par des managers, sans exception.

## 2. Cas où 3FN ≠ FNBC

### 2.1 Conditions pour qu'une table en 3FN ne soit pas en FNBC

Une table peut être en 3FN mais pas en FNBC dans les cas suivants :

1. La table possède plusieurs clés candidates qui se chevauchent
2. Une partie d'une clé candidate détermine une partie d'une autre clé candidate
3. Un attribut qui ne fait pas partie d'aucune clé candidate est déterminé par un attribut qui n'est pas une clé
   candidate complète

### 2.2 Exemple classique : Enseignants et matières

Considérons une table qui gère l'attribution des enseignants aux matières :

```
ENSEIGNEMENTS (3FN mais non FNBC)
+------------+-------------+--------------+
| Etudiant   | Matiere     | Professeur   |
+------------+-------------+--------------+
| Alice      | Maths       | Dr. Dupont   |
| Alice      | Physique    | Dr. Martin   |
| Bob        | Maths       | Dr. Dupont   |
| Charlie    | Chimie      | Dr. Bernard  |
| Bob        | Physique    | Dr. Martin   |
+------------+-------------+--------------+
```

**Règles métier** :

- Un étudiant ne peut suivre une matière qu'avec un seul professeur
- Un professeur enseigne une seule matière (mais plusieurs étudiants peuvent suivre cette matière avec ce professeur)
- Plusieurs professeurs peuvent enseigner la même matière

**Clés candidates** :

- (Etudiant, Matiere) : identifie de manière unique chaque ligne
- (Etudiant, Professeur) : identifie également de manière unique chaque ligne (car un professeur n'enseigne qu'une
  matière)

**Dépendances fonctionnelles** :

- (Etudiant, Matiere) → Professeur
- (Etudiant, Professeur) → Matiere
- Professeur → Matiere (VIOLATION FNBC : Professeur n'est pas une clé candidate)

**Analyse** :

- La table est en 3FN (pas de dépendances transitives entre attributs non-clés)
- Mais Professeur → Matiere viole la FNBC car Professeur n'est pas une clé candidate

**Problème** :
Si on veut enregistrer qu'un nouveau professeur (Dr. Durand) enseigne les Mathématiques sans avoir encore d'étudiant,
c'est impossible (anomalie d'insertion).

### 2.3 Diagramme des dépendances

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "ENSEIGNEMENTS (3FN, non FNBC)" as T {
  rectangle "Etudiant\n(partie de clé)" as E #LightBlue
  rectangle "Matiere\n(partie de clé)" as M #LightBlue
  rectangle "Professeur\n(partie de clé)" as P #LightYellow
}

E -down-> P : avec Matiere
M -down-> P : avec Etudiant
P -down-> M : VIOLATION FNBC\nProfesseur n'est pas\nune clé candidate

note bottom of T
  Clés candidates :
  - (Etudiant, Matiere)
  - (Etudiant, Professeur)
  
  Violation FNBC :
  Professeur → Matiere
end note

note right of P
  Professeur détermine Matiere
  mais n'est pas une clé candidate
end note

@enduml
```

## 3. Passage à la Forme Normale de Boyce-Codd

### 3.1 Méthodologie générale

Pour transformer une table en FNBC :

1. Identifier toutes les dépendances fonctionnelles
2. Identifier toutes les clés candidates
3. Pour chaque dépendance A → B où A n'est pas une clé candidate :
    - Créer une nouvelle table avec A comme clé primaire et B comme attribut
    - Retirer B de la table originale
    - Conserver A dans la table originale comme clé étrangère

### 3.2 Transformation de l'exemple ENSEIGNEMENTS

**Table initiale (3FN, non FNBC)** :

```
ENSEIGNEMENTS
+------------+-------------+--------------+
| Etudiant   | Matiere     | Professeur   |
+------------+-------------+--------------+
| Alice      | Maths       | Dr. Dupont   |
| Alice      | Physique    | Dr. Martin   |
| Bob        | Maths       | Dr. Dupont   |
+------------+-------------+--------------+
Clés candidates : (Etudiant, Matiere), (Etudiant, Professeur)
```

**Dépendance violant la FNBC** : Professeur → Matiere

**Transformation en FNBC** :

```
PROFESSEURS_MATIERES
+--------------+-------------+
| Professeur   | Matiere     |
+--------------+-------------+
| Dr. Dupont   | Maths       |
| Dr. Martin   | Physique    |
| Dr. Bernard  | Chimie      |
+--------------+-------------+
Clé primaire : Professeur

INSCRIPTIONS
+------------+--------------+
| Etudiant   | Professeur   |
+------------+--------------+
| Alice      | Dr. Dupont   |
| Alice      | Dr. Martin   |
| Bob        | Dr. Dupont   |
| Charlie    | Dr. Bernard  |
| Bob        | Dr. Martin   |
+------------+--------------+
Clé primaire : (Etudiant, Professeur)
Clé étrangère : Professeur référence PROFESSEURS_MATIERES
```

**Avantages** :

- Possibilité d'enregistrer un professeur sans étudiant
- Pas de redondance de la matière enseignée par chaque professeur
- Modification simplifiée si un professeur change de matière

**Pour retrouver la matière d'un étudiant** :

```sql
SELECT I.Etudiant, PM.Matiere, PM.Professeur
FROM INSCRIPTIONS I
         JOIN PROFESSEURS_MATIERES PM ON I.Professeur = PM.Professeur
```

### 3.3 Diagramme de transformation

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Table initiale (3FN, non FNBC)" as T1 #FFCCCC {
  rectangle "ENSEIGNEMENTS" as E1 {
    rectangle "Etudiant (clé)" as Et1
    rectangle "Matiere (clé)" as M1
    rectangle "Professeur (clé)" as P1 #FFB6C1
  }
}

rectangle "Tables normalisées (FNBC)" as T2 #CCFFCC {
  rectangle "PROFESSEURS_MATIERES" as PM {
    rectangle "Professeur (PK)" as P2
    rectangle "Matiere" as M2
  }
  
  rectangle "INSCRIPTIONS" as I {
    rectangle "Etudiant (PK)" as Et2
    rectangle "Professeur (PK, FK)" as P3
  }
}

T1 -down-> T2 : Normalisation FNBC

P2 -down-> P3 : référence

note right of P1
  Violation FNBC :
  Professeur → Matiere
  Professeur n'est pas
  une clé candidate
end note

note right of PM
  Nouvelle table créée
  pour éliminer la violation
end note

@enduml
```

## 4. Autres exemples de transformation

### 4.1 Exemple : Réservations de salles

**Contexte** :

- Une réunion a lieu dans une salle à une heure donnée
- Chaque réunion a un organisateur
- Un organisateur ne peut organiser qu'une réunion à la fois (à une heure donnée)

**Table initiale (3FN, non FNBC)** :

```
REUNIONS
+------------+----------+-------------+
| Salle      | Heure    | Organisateur|
+------------+----------+-------------+
| S101       | 09:00    | Alice       |
| S102       | 09:00    | Bob         |
| S101       | 14:00    | Alice       |
| S103       | 09:00    | Charlie     |
+------------+----------+-------------+
```

**Clés candidates** :

- (Salle, Heure)
- (Organisateur, Heure)

**Dépendances fonctionnelles** :

- (Salle, Heure) → Organisateur
- (Organisateur, Heure) → Salle
- Aucune violation FNBC évidente ici

**Conclusion** : Cette table est en FNBC (toutes les dépendances ont des clés candidates comme déterminants).

### 4.2 Exemple : Locations de véhicules

**Contexte** :

- Un client loue un véhicule pour une période
- Chaque véhicule a un type
- Un type de véhicule a un tarif journalier unique

**Table initiale (3FN, non FNBC)** :

```
LOCATIONS
+------------+---------------+------------+-------------+-----------+
| NumClient  | Immatriculation| DateDebut | TypeVehicule| TarifJour |
+------------+---------------+------------+-------------+-----------+
| C001       | AB-123-CD     | 2024-01-10 | Citadine    | 30.00     |
| C002       | EF-456-GH     | 2024-01-12 | Berline     | 45.00     |
| C001       | IJ-789-KL     | 2024-01-15 | Citadine    | 30.00     |
+------------+---------------+------------+-------------+-----------+
```

**Supposons** :

- Clé candidate : (NumClient, Immatriculation, DateDebut)
- Immatriculation → TypeVehicule (un véhicule a un seul type)
- TypeVehicule → TarifJour (un type a un tarif unique)

**Violations FNBC** :

- Immatriculation → TypeVehicule (Immatriculation n'est pas une clé candidate seule)
- TypeVehicule → TarifJour (TypeVehicule n'est pas une clé candidate)

**Transformation en FNBC** :

```
TYPES_VEHICULES
+-------------+-----------+
| TypeVehicule| TarifJour |
+-------------+-----------+
| Citadine    | 30.00     |
| Berline     | 45.00     |
| SUV         | 60.00     |
+-------------+-----------+
Clé primaire : TypeVehicule

VEHICULES
+---------------+-------------+
| Immatriculation| TypeVehicule|
+---------------+-------------+
| AB-123-CD     | Citadine    |
| EF-456-GH     | Berline     |
| IJ-789-KL     | Citadine    |
+---------------+-------------+
Clé primaire : Immatriculation
Clé étrangère : TypeVehicule référence TYPES_VEHICULES

LOCATIONS
+------------+---------------+------------+
| NumClient  | Immatriculation| DateDebut |
+------------+---------------+------------+
| C001       | AB-123-CD     | 2024-01-10 |
| C002       | EF-456-GH     | 2024-01-12 |
| C001       | IJ-789-KL     | 2024-01-15 |
+------------+---------------+------------+
Clé primaire : (NumClient, Immatriculation, DateDebut)
Clé étrangère : Immatriculation référence VEHICULES
Clé étrangère : NumClient référence CLIENTS
```

## 5. Compromis et limitations de la FNBC

### 5.1 Perte de dépendances fonctionnelles

Dans certains cas, la normalisation en FNBC peut entraîner la perte de certaines dépendances fonctionnelles.

**Exemple** : Dans notre table ENSEIGNEMENTS transformée en FNBC, nous avons perdu la dépendance directe (Etudiant,
Matiere) → Professeur. Elle doit maintenant être reconstruite par une jointure.

### 5.2 Complexité accrue des requêtes

La FNBC peut nécessiter plus de jointures pour récupérer des informations, ce qui peut impacter les performances.

**Comparaison** :

**Avant FNBC (3FN)** :

```sql
-- Trouver le professeur d'Alice en Maths
SELECT Professeur
FROM ENSEIGNEMENTS
WHERE Etudiant = 'Alice'
  AND Matiere = 'Maths'
```

**Après FNBC** :

```sql
-- Même requête
SELECT PM.Professeur
FROM INSCRIPTIONS I
         JOIN PROFESSEURS_MATIERES PM ON I.Professeur = PM.Professeur
WHERE I.Etudiant = 'Alice'
  AND PM.Matiere = 'Maths'
```

### 5.3 Quand s'arrêter à la 3FN ?

**Privilégier la 3FN dans les cas suivants** :

- Les anomalies résiduelles sont rares ou acceptables
- Les performances sont critiques
- La complexité des requêtes doit rester faible

**Pousser jusqu'à la FNBC dans les cas suivants** :

- Intégrité des données absolument critique
- Anomalies d'insertion/suppression inacceptables
- Base de données de référence ou académique

## 6. Vérification de la conformité à la FNBC

### 6.1 Liste de contrôle

Pour vérifier qu'une table est en FNBC :

1. La table est-elle en 3FN ? (Si non, normaliser d'abord)
2. Identifier toutes les clés candidates
3. Identifier toutes les dépendances fonctionnelles non triviales
4. Pour chaque dépendance A → B :
    - Vérifier si A est une clé candidate
    - Si non, la table n'est pas en FNBC

### 6.2 Algorithme de vérification

```
Pour chaque dépendance fonctionnelle A → B :
    Si B n'est pas un sous-ensemble de A (dépendance non triviale) :
        Si A n'est pas une clé candidate :
            VIOLATION FNBC détectée
            Retourner FAUX
Retourner VRAI (table en FNBC)
```

### 6.3 Exemples de vérification

**Exemple 1** :

```
EMPLOYES
+------------+-------------+----------------+
| NumEmploye | NomEmploye  | NumDepartement |
+------------+-------------+----------------+
Clé candidate : NumEmploye
```

**Dépendances** :

- NumEmploye → NomEmploye (NumEmploye est une clé candidate : OK)
- NumEmploye → NumDepartement (NumEmploye est une clé candidate : OK)

**Conclusion** : Table en FNBC

**Exemple 2** :

```
ENSEIGNEMENTS
+------------+-------------+--------------+
| Etudiant   | Matiere     | Professeur   |
+------------+-------------+--------------+
Clés candidates : (Etudiant, Matiere), (Etudiant, Professeur)
```

**Dépendances** :

- (Etudiant, Matiere) → Professeur (clé candidate : OK)
- (Etudiant, Professeur) → Matiere (clé candidate : OK)
- Professeur → Matiere (Professeur n'est PAS une clé candidate : VIOLATION)

**Conclusion** : Table NON conforme à la FNBC

## 7. Modèle relationnel complet

Voici un exemple de modèle complet en FNBC pour un système de gestion académique :

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

entity "ETUDIANTS" as ET {
  * NumEtudiant (PK)
  --
  NomEtudiant
  PrenomEtudiant
}

entity "PROFESSEURS" as PR {
  * NumProfesseur (PK)
  --
  NomProfesseur
  PrenomProfesseur
}

entity "MATIERES" as MA {
  * CodeMatiere (PK)
  --
  NomMatiere
  NbHeures
}

entity "ENSEIGNEMENTS" as EN {
  * NumProfesseur (PK, FK)
  * CodeMatiere (PK, FK)
  --
  Semestre
}

entity "INSCRIPTIONS" as IN {
  * NumEtudiant (PK, FK)
  * NumProfesseur (PK, FK)
  * CodeMatiere (PK, FK)
  --
  DateInscription
}

ET ||--o{ IN : "s'inscrit"
PR ||--o{ EN : "enseigne"
MA ||--o{ EN : "est enseignée"
EN ||--o{ IN : "concerne"

note right of EN
  Un professeur peut enseigner
  plusieurs matières
  Une matière peut être enseignée
  par plusieurs professeurs
end note

note right of IN
  Garantit qu'un étudiant
  ne peut s'inscrire qu'à un
  enseignement existant
end note

@enduml
```

## 8. Exercices pratiques

### Exercice 1 : Identification des violations

Pour chacune des tables suivantes, déterminez si elle est en FNBC. Si non, identifiez la violation.

**Table A : CONSULTATIONS**

```
+------------+-----------+------------+
| Patient    | DateHeure | Medecin    |
+------------+-----------+------------+
| Dupont     | 10/01 10h | Dr. Martin |
| Martin     | 10/01 10h | Dr. Durand |
| Dupont     | 10/01 14h | Dr. Martin |
+------------+-----------+------------+
```

Règles métier :

- Un patient ne peut avoir qu'un rendez-vous à une heure donnée
- Un médecin ne peut voir qu'un patient à une heure donnée
- Clés candidates : (Patient, DateHeure), (Medecin, DateHeure)

**Table B : PROJETS_EMPLOYES**

```
+------------+------------+----------+
| NumEmploye | NumProjet  | Role     |
+------------+------------+----------+
| E001       | P001       | Chef     |
| E002       | P001       | Dev      |
| E001       | P002       | Dev      |
+------------+------------+----------+
```

Règles métier :

- Un employé peut travailler sur plusieurs projets
- Un employé a un seul rôle par projet
- Clé candidate : (NumEmploye, NumProjet)

### Exercice 2 : Transformation en FNBC

Transformez la table suivante pour qu'elle soit conforme à la FNBC :

```
COURS_INSTRUCTEURS
+----------+-------------+--------------+---------------+
| Etudiant | Cours       | Instructeur  | BureauInstr   |
+----------+-------------+--------------+---------------+
| Alice    | Bases SQL   | Dr. Dupont   | B201          |
| Bob      | Bases SQL   | Dr. Dupont   | B201          |
| Alice    | Python      | Dr. Martin   | B305          |
| Charlie  | Bases SQL   | Dr. Bernard  | B402          |
+----------+-------------+--------------+---------------+
```

Règles métier :

- Un étudiant ne peut suivre un cours qu'avec un seul instructeur
- Un instructeur enseigne un seul cours
- Chaque instructeur a un bureau fixe
- Plusieurs instructeurs peuvent enseigner le même cours

Clés candidates : (Etudiant, Cours), (Etudiant, Instructeur)

### Exercice 3 : Analyse complète

Soit la table suivante :

```
EXAMENS_SURVEILLANCE
+------------+----------+--------------+------------+
| NumExamen  | Salle    | Surveillant  | DateExamen |
+------------+----------+--------------+------------+
| EX001      | S101     | Prof. A      | 15/01/2024 |
| EX002      | S102     | Prof. B      | 15/01/2024 |
| EX003      | S101     | Prof. A      | 16/01/2024 |
+------------+----------+--------------+------------+
```

Règles métier :

- Un examen se déroule dans une salle unique
- Une salle ne peut accueillir qu'un examen à la fois (par date)
- Un surveillant ne peut surveiller qu'une salle à la fois
- Un examen a un seul surveillant

Questions :

1. Identifiez toutes les clés candidates
2. Identifiez toutes les dépendances fonctionnelles
3. La table est-elle en FNBC ? Justifiez
4. Si non, proposez une normalisation

## 9. Corrections des exercices du Module 4

### Exercice 1 : Identification des violations de la 3FN

**Table A : FACTURES**

**Violations identifiées** :

- NumClient → NomClient (dépendance transitive)
- NumClient → VilleClient (dépendance transitive)

**Transformation en 3FN** :

```
FACTURES
+------------+------------+-------------+
| NumFacture | NumClient  | DateFacture |
+------------+------------+-------------+
Clé primaire : NumFacture
Clé étrangère : NumClient référence CLIENTS

CLIENTS
+------------+--------------+------------------+
| NumClient  | NomClient    | VilleClient      |
+------------+--------------+------------------+
Clé primaire : NumClient
```

**Table B : ARTICLES**

**Violations identifiées** :

- NumAuteur → NomAuteur (dépendance transitive)
- NumAuteur → EmailAuteur (dépendance transitive)

**Transformation en 3FN** :

```
ARTICLES
+------------+-------------+---------------+
| NumArticle | TitreArticle| NumAuteur     |
+------------+-------------+---------------+
Clé primaire : NumArticle
Clé étrangère : NumAuteur référence AUTEURS

AUTEURS
+---------------+-----------------+------------------+
| NumAuteur     | NomAuteur       | EmailAuteur      |
+---------------+-----------------+------------------+
Clé primaire : NumAuteur
```

**Table C : COURS**

**Violations identifiées** :

- NumSalle → Batiment (dépendance transitive)
- NumSalle → Capacite (dépendance transitive)

**Transformation en 3FN** :

```
COURS
+----------+-------------+-----------+
| NumCours | NomCours    | NumSalle  |
+----------+-------------+-----------+
Clé primaire : NumCours
Clé étrangère : NumSalle référence SALLES

SALLES
+-----------+--------------+------------------+
| NumSalle  | Batiment     | Capacite         |
+-----------+--------------+------------------+
Clé primaire : NumSalle
```

### Exercice 2 : Transformation en 3FN

**Table initiale** :

```
LIVRAISONS
+----------+------------+---------------+------------------+-----------------+
| NumLivr  | DateLivr   | NumTransport  | NomTransporteur  | TelTransporteur |
+----------+------------+---------------+------------------+-----------------+
Clé primaire : NumLivr
```

**Dépendances transitives identifiées** :

- NumTransport → NomTransporteur
- NumTransport → TelTransporteur

**Solution en 3FN** :

```
LIVRAISONS
+----------+------------+---------------+
| NumLivr  | DateLivr   | NumTransport  |
+----------+------------+---------------+
Clé primaire : NumLivr
Clé étrangère : NumTransport référence TRANSPORTEURS

TRANSPORTEURS
+---------------+------------------+-----------------+
| NumTransport  | NomTransporteur  | TelTransporteur |
+---------------+------------------+-----------------+
Clé primaire : NumTransport
```

### Exercice 3 : Analyse complète {id="exercice-3-analyse-compl-te_1"}

**Table initiale** :

```
RESERVATIONS_VOLS
+----------+----------+------------+-------------+---------------+-----------------+
| NumReserv| NumVol   | DateReserv | NumPassager | NomPassager   | VilleDepart     |
+----------+----------+------------+-------------+---------------+-----------------+
Clé primaire : NumReserv
```

**1. La table est-elle en 2FN ?**
Oui, car la clé primaire est simple (NumReserv). Pas de dépendances partielles possibles.

**2. Dépendances transitives identifiées** :

- NumPassager → NomPassager
- NumVol → VilleDepart

**3. Normalisation en 3FN** :

```
PASSAGERS
+-------------+---------------+
| NumPassager | NomPassager   |
+-------------+---------------+
Clé primaire : NumPassager

VOLS
+----------+-----------------+
| NumVol   | VilleDepart     |
+----------+-----------------+
Clé primaire : NumVol

RESERVATIONS
+----------+----------+------------+-------------+
| NumReserv| NumVol   | DateReserv | NumPassager |
+----------+----------+------------+-------------+
Clé primaire : NumReserv
Clé étrangère : NumVol référence VOLS
Clé étrangère : NumPassager référence PASSAGERS
```

### Exercice 4 : Cas complexe

**Table initiale** :

```
EVALUATIONS
+------------+----------+----------+--------------+-------------+-----------------+
| NumEtudiant| NumCours | NumProf  | NomEtudiant  | NomCours    | NomProfesseur   |
+------------+----------+----------+--------------+-------------+-----------------+
Clé primaire : (NumEtudiant, NumCours)
```

**1. La table est-elle en 2FN ?**

Non. Dépendances partielles identifiées :

- NumEtudiant → NomEtudiant
- NumCours → NomCours
- NumCours → NumProf (si un cours est toujours donné par le même professeur)
- NumProf → NomProfesseur

**2. Transformation en 2FN** :

```
ETUDIANTS
+------------+--------------+
| NumEtudiant| NomEtudiant  |
+------------+--------------+
Clé primaire : NumEtudiant

COURS
+----------+-------------+----------+
| NumCours | NomCours    | NumProf  |
+----------+-------------+----------+
Clé primaire : NumCours

PROFESSEURS
+----------+-----------------+
| NumProf  | NomProfesseur   |
+----------+-----------------+
Clé primaire : NumProf

EVALUATIONS
+------------+----------+
| NumEtudiant| NumCours |
+------------+----------+
Clé primaire : (NumEtudiant, NumCours)
Clé étrangère : NumEtudiant référence ETUDIANTS
Clé étrangère : NumCours référence COURS
```

**3. Vérification de la 3FN** :

Dans la table COURS, il existe une dépendance transitive :

- NumCours → NumProf
- NumProf → NomProfesseur (maintenant dans la table PROFESSEURS)

La table COURS est en 3FN si NumProf dépend directement de NumCours sans transitivité. Avec les tables séparées
ci-dessus, toutes les tables sont en 3FN.

## Résumé du module

Dans ce module, nous avons étudié la Forme Normale de Boyce-Codd (FNBC) :

- La FNBC est une version plus stricte de la 3FN
- Elle exige que tout déterminant soit une clé candidate
- Une table peut être en 3FN mais pas en FNBC dans certains cas particuliers
- La FNBC élimine des anomalies résiduelles que la 3FN ne traite pas
- Le passage à la FNBC peut entraîner une complexité accrue des requêtes
- La plupart des applications s'arrêtent à la 3FN, la FNBC étant réservée aux cas critiques

Dans le module suivant, nous aborderons les formes normales supérieures (4FN et 5FN) et la dénormalisation.