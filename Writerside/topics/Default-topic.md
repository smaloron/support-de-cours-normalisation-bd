# Module 1 : Introduction aux formes normales et fondamentaux de la normalisation

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre ce qu'est la normalisation et pourquoi elle est essentielle
- Identifier les anomalies dans les bases de données non normalisées
- Maîtriser les concepts fondamentaux nécessaires à la normalisation
- Reconnaître les dépendances fonctionnelles

## Prérequis

- Notions de base en modélisation de données
- Compréhension des concepts de tables, attributs, lignes
- Connaissance des clés primaires et clés étrangères

## 1. Qu'est-ce que la normalisation ?

### 1.1 Définition

La normalisation est un processus systématique de structuration des données dans une base de données relationnelle. Elle consiste à organiser les tables et les attributs de manière à :

- Minimiser la redondance des données
- Éviter les anomalies de manipulation des données
- Garantir l'intégrité et la cohérence des informations
- Faciliter la maintenance et l'évolution de la base

### 1.2 Analogie : La bibliothèque bien rangée

Imaginez une bibliothèque où les livres sont rangés de manière désorganisée. Un même livre pourrait être présent à plusieurs endroits, les informations sur les auteurs seraient répétées pour chaque livre, et si un auteur change de nom, il faudrait modifier cette information à de nombreux endroits.

La normalisation, c'est comme établir un système de catalogage rigoureux :
- Un catalogue pour les livres
- Un catalogue pour les auteurs
- Un catalogue pour les éditeurs
- Des liens clairs entre ces catalogues

Cette organisation évite les doublons et garantit que chaque information n'existe qu'à un seul endroit.

### 1.3 Histoire et contexte

Le concept de normalisation a été introduit par Edgar F. Codd en 1970 dans son article fondateur sur le modèle relationnel. Il a ensuite développé les trois premières formes normales. D'autres chercheurs ont étendu ce travail pour définir des formes normales supplémentaires.

## 2. Les anomalies dans les bases non normalisées

Une base de données mal conçue peut présenter trois types d'anomalies qui compromettent l'intégrité des données.

### 2.1 Anomalie de mise à jour

**Définition** : Lorsqu'une même information est stockée à plusieurs endroits, sa modification peut conduire à des incohérences.

**Exemple pratique** :

Considérons une table non normalisée pour gérer des commandes :

```
Table : COMMANDES_CLIENT
+------------+-------------+------------------+--------------+----------+
| NumCde     | NomClient   | AdresseClient    | Produit      | Quantité |
+------------+-------------+------------------+--------------+----------+
| C001       | Dupont      | 12 rue de Paris  | Ordinateur   | 2        |
| C002       | Dupont      | 12 rue de Paris  | Souris       | 5        |
| C003       | Martin      | 8 av. Victor Hugo| Clavier      | 3        |
| C004       | Dupont      | 12 rue de Paris  | Écran        | 1        |
+------------+-------------+------------------+--------------+----------+
```

**Problème** : Si M. Dupont déménage, il faut modifier son adresse dans trois enregistrements différents. Si on oublie d'en modifier un, la base devient incohérente.

### 2.2 Anomalie d'insertion

**Définition** : Impossibilité d'ajouter certaines informations sans disposer d'autres informations non liées.

**Exemple pratique** :

Avec la même table COMMANDES_CLIENT, supposons que nous voulions enregistrer un nouveau client qui n'a pas encore passé de commande.

**Problème** : Impossible d'insérer les informations du client sans avoir au moins un produit commandé, car NumCde fait partie de la clé primaire. On ne peut pas stocker l'information "client" indépendamment de "commande".

### 2.3 Anomalie de suppression

**Définition** : La suppression d'une information entraîne la perte involontaire d'autres informations utiles.

**Exemple pratique** :

Si M. Martin annule sa commande C003 et que nous supprimons cette ligne :

**Problème** : Nous perdons toutes les informations concernant M. Martin (nom, adresse), alors que nous voudrions peut-être les conserver pour de futures commandes.

### 2.4 Illustration des anomalies

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

card "Base de données non normalisée" as BD {
  rectangle "Table unique avec redondance" as T1 #LightCoral
}

card "Anomalies" as ANOM {
  rectangle "Mise à jour\n(Incohérences)" as A1 #FFB6C1
  rectangle "Insertion\n(Données incomplètes)" as A2 #FFB6C1
  rectangle "Suppression\n(Perte de données)" as A3 #FFB6C1
}

card "Conséquences" as CONS {
  rectangle "Données incorrectes" as C1 #FFCCCC
  rectangle "Impossibilité de stocker\ncertaines informations" as C2 #FFCCCC
  rectangle "Perte d'informations\nimportantes" as C3 #FFCCCC
}

BD --> ANOM
A1 --> C1
A2 --> C2
A3 --> C3

@enduml
```

## 3. Concepts fondamentaux

Avant d'aborder les formes normales, il est essentiel de maîtriser certains concepts clés.

### 3.1 Dépendance fonctionnelle

**Définition** : Un attribut B dépend fonctionnellement d'un attribut A si, pour chaque valeur de A, il existe une et une seule valeur de B associée.

**Notation** : A → B (se lit "A détermine B" ou "B dépend fonctionnellement de A")

**Exemple** :

Dans une table EMPLOYES :
- NumEmploye → NomEmploye (le numéro d'employé détermine le nom)
- NumEmploye → DateNaissance (le numéro d'employé détermine la date de naissance)
- CodePostal → Ville (un code postal détermine une ville)

**Contre-exemple** :
- Ville → CodePostal (FAUX : une ville peut avoir plusieurs codes postaux)

### 3.2 Dépendance fonctionnelle complète

Une dépendance fonctionnelle A → B est complète si B dépend de tout A et non pas seulement d'une partie de A.

**Exemple** :

Si la clé primaire est (NumCommande, NumProduit) :
- (NumCommande, NumProduit) → Quantité : dépendance complète
- (NumCommande, NumProduit) → DateCommande : dépendance partielle (DateCommande ne dépend que de NumCommande)

### 3.3 Dépendance fonctionnelle transitive

Une dépendance A → C est transitive s'il existe un attribut B tel que A → B et B → C.

**Exemple** :

```
NumEmploye → NumDepartement
NumDepartement → NomDepartement
Donc : NumEmploye → NomDepartement (dépendance transitive)
```

### 3.4 Clés et déterminants

**Clé candidate** : Attribut ou ensemble d'attributs qui identifie de manière unique chaque ligne d'une table et dont aucun sous-ensemble ne possède cette propriété.

**Clé primaire** : Clé candidate choisie pour identifier les lignes de la table.

**Clé étrangère** : Attribut ou ensemble d'attributs faisant référence à la clé primaire d'une autre table.

**Déterminant** : Partie gauche d'une dépendance fonctionnelle (l'attribut qui détermine).

### 3.5 Diagramme des dépendances fonctionnelles

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

package "Table EMPLOYES" {
  rectangle "NumEmploye" as NE #LightBlue
  rectangle "NomEmploye" as Nome #LightGreen
  rectangle "NumDepartement" as ND #LightGreen
  rectangle "NomDepartement" as Nomd #LightYellow
  rectangle "BudgetDepartement" as BD #LightYellow
}

NE -down-> Nome : détermine
NE -down-> ND : détermine
ND -down-> Nomd : détermine
ND -down-> BD : détermine

note right of NE
  Clé primaire
  (déterminant principal)
end note

note right of Nomd
  Dépendance transitive
  NumEmploye → NumDept → NomDept
end note

@enduml
```

## 4. Pourquoi normaliser ?

### 4.1 Avantages de la normalisation

**Intégrité des données** : Chaque fait n'est stocké qu'une seule fois, ce qui élimine les risques d'incohérence.

**Économie d'espace** : La réduction de la redondance diminue l'espace de stockage nécessaire.

**Maintenance facilitée** : Les modifications sont plus simples car chaque information n'existe qu'à un seul endroit.

**Flexibilité** : La structure normalisée s'adapte plus facilement aux évolutions des besoins.

### 4.2 Inconvénients potentiels

**Complexité des requêtes** : Les données étant réparties sur plusieurs tables, les requêtes peuvent nécessiter de nombreuses jointures.

**Performance** : Dans certains cas, les jointures multiples peuvent ralentir les performances.

**Compromis** : Il est parfois nécessaire de dénormaliser partiellement pour des raisons de performance (nous verrons cela dans un module ultérieur).

## 5. Le processus de normalisation

La normalisation se fait de manière progressive, en passant par différentes "formes normales", chacune ayant des exigences plus strictes que la précédente.

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Table non normalisée\n(avec redondance et anomalies)" as T0 #FFCCCC

rectangle "1ère Forme Normale (1FN)\n(Valeurs atomiques)" as T1 #FFE6CC

rectangle "2ème Forme Normale (2FN)\n(Pas de dépendance partielle)" as T2 #FFFFCC

rectangle "3ème Forme Normale (3FN)\n(Pas de dépendance transitive)" as T3 #E6FFCC

rectangle "Forme Normale de Boyce-Codd (FNBC)\n(Tous les déterminants sont des clés)" as TFNBC #CCFFCC

rectangle "Formes normales supérieures\n(4FN, 5FN...)" as T4 #CCFFFF

T0 -down-> T1 : Normalisation
T1 -down-> T2 : Normalisation
T2 -down-> T3 : Normalisation
T3 -down-> TFNBC : Normalisation
TFNBC -down-> T4 : Normalisation

note right of T3
  La 3FN est généralement
  suffisante pour la plupart
  des applications
end note

@enduml
```

## 6. Exercices de réflexion

### Exercice 1 : Identifier les anomalies

Soit la table suivante pour gérer les inscriptions à des cours :

```
Table : INSCRIPTIONS
+------------+-------------+----------+-------------+-----------------+
| NumEtudiant| NomEtudiant | NumCours | NomCours    | NomProfesseur   |
+------------+-------------+----------+-------------+-----------------+
| E001       | Alice       | C101     | Mathématiques| Dr. Durand     |
| E001       | Alice       | C102     | Physique    | Dr. Martin      |
| E002       | Bob         | C101     | Mathématiques| Dr. Durand     |
| E003       | Charlie     | C102     | Physique    | Dr. Martin      |
+------------+-------------+----------+-------------+-----------------+
```

Questions :
1. Identifiez les anomalies de mise à jour possibles
2. Identifiez les anomalies d'insertion possibles
3. Identifiez les anomalies de suppression possibles

### Exercice 2 : Dépendances fonctionnelles

Pour la table INSCRIPTIONS ci-dessus, listez toutes les dépendances fonctionnelles.

### Exercice 3 : Reconnaître les dépendances transitives

Dans la table suivante :

```
VEHICULES (NumImmatriculation, Marque, Modèle, CodeCategorie, NomCategorie, TarifJournalier)
```

Sachant que :
- NumImmatriculation → Marque, Modèle, CodeCategorie
- CodeCategorie → NomCategorie, TarifJournalier

Identifiez les dépendances transitives.

## Résumé du module

Dans ce module, nous avons posé les fondations de la normalisation :

- La normalisation est un processus visant à structurer les données pour éviter la redondance et les anomalies
- Les trois types d'anomalies (mise à jour, insertion, suppression) causent des problèmes d'intégrité
- Les concepts de dépendance fonctionnelle, de clés et de déterminants sont essentiels pour comprendre les formes normales
- La normalisation se fait progressivement, en appliquant successivement différentes règles

Dans le module suivant, nous étudierons la Première Forme Normale (1FN) en détail.