# Module 6 : Formes normales supérieures, dénormalisation et études de cas

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les concepts de la 4FN et de la 5FN
- Identifier les situations où ces formes normales s'appliquent
- Comprendre quand et comment dénormaliser une base de données
- Appliquer l'ensemble des concepts de normalisation sur des cas pratiques complets

## Rappel

La plupart des bases de données s'arrêtent à la 3FN ou à la FNBC. Les formes normales supérieures (4FN et 5FN)
concernent des cas particuliers plus rares, mais importants dans certains contextes.

## 1. La Quatrième Forme Normale (4FN)

### 1.1 Définition

Une table est en Quatrième Forme Normale si et seulement si :

1. **Elle est en FNBC** : Respect de tous les critères de la forme normale de Boyce-Codd

2. **Elle ne contient pas de dépendances multivaluées non triviales** : Il ne doit pas exister de dépendances
   multivaluées entre attributs indépendants

### 1.2 Qu'est-ce qu'une dépendance multivaluée ?

Une dépendance multivaluée A ↠ B (se lit "A multi-détermine B") existe quand :

- Pour une valeur de A, il existe un ensemble de valeurs de B
- Cet ensemble de valeurs est indépendant des autres attributs de la table

**Différence avec la dépendance fonctionnelle** :

- Dépendance fonctionnelle A → B : une valeur de A donne UNE valeur de B
- Dépendance multivaluée A ↠ B : une valeur de A donne PLUSIEURS valeurs de B indépendantes

### 1.3 Exemple classique : Employés avec compétences et langues

Considérons une table qui stocke les compétences et les langues parlées par les employés :

```
EMPLOYES_COMPETENCES_LANGUES (FNBC mais non 4FN)
+------------+-------------+--------+
| NumEmploye | Competence  | Langue |
+------------+-------------+--------+
| E001       | Java        | FR     |
| E001       | Java        | EN     |
| E001       | Python      | FR     |
| E001       | Python      | EN     |
| E002       | SQL         | FR     |
| E002       | SQL         | DE     |
+------------+-------------+--------+
Clé primaire : (NumEmploye, Competence, Langue)
```

**Problème** :

- E001 a deux compétences : Java et Python
- E001 parle deux langues : FR et EN
- Ces deux informations sont INDÉPENDANTES l'une de l'autre
- Mais la structure nous force à créer toutes les combinaisons (produit cartésien)

**Dépendances multivaluées** :

- NumEmploye ↠ Competence (indépendant de Langue)
- NumEmploye ↠ Langue (indépendant de Competence)

**Anomalies** :

- Si on ajoute une nouvelle langue pour E001, il faut ajouter autant de lignes qu'il a de compétences
- Redondance importante
- Risque d'incohérence

### 1.4 Transformation en 4FN

**Solution** : Créer deux tables séparées pour les deux dépendances multivaluées indépendantes.

```
EMPLOYES_COMPETENCES
+------------+-------------+
| NumEmploye | Competence  |
+------------+-------------+
| E001       | Java        |
| E001       | Python      |
| E002       | SQL         |
+------------+-------------+
Clé primaire : (NumEmploye, Competence)
Clé étrangère : NumEmploye référence EMPLOYES

EMPLOYES_LANGUES
+------------+--------+
| NumEmploye | Langue |
+------------+--------+
| E001       | FR     |
| E001       | EN     |
| E002       | FR     |
| E002       | DE     |
+------------+--------+
Clé primaire : (NumEmploye, Langue)
Clé étrangère : NumEmploye référence EMPLOYES
```

**Avantages** :

- Plus de redondance
- Ajout d'une compétence sans impacter les langues
- Ajout d'une langue sans impacter les compétences
- Moins de lignes au total (4 + 4 = 8 au lieu de 6, mais évite l'explosion combinatoire)

### 1.5 Diagramme de transformation

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Table initiale (FNBC, non 4FN)" as T1 #FFCCCC {
  rectangle "EMPLOYES_COMPETENCES_LANGUES" as ECL {
    rectangle "NumEmploye (PK)" as NE1
    rectangle "Competence (PK)" as C1 #FFB6C1
    rectangle "Langue (PK)" as L1 #FFB6C1
  }
}

rectangle "Tables normalisées (4FN)" as T2 #CCFFCC {
  rectangle "EMPLOYES_COMPETENCES" as EC {
    rectangle "NumEmploye (PK, FK)" as NE2
    rectangle "Competence (PK)" as C2
  }
  
  rectangle "EMPLOYES_LANGUES" as EL {
    rectangle "NumEmploye (PK, FK)" as NE3
    rectangle "Langue (PK)" as L2
  }
}

T1 -down-> T2 : Normalisation 4FN

note right of ECL
  Dépendances multivaluées
  indépendantes créent
  un produit cartésien
end note

note right of T2
  Séparation des
  dépendances multivaluées
  indépendantes
end note

@enduml
```

### 1.6 Reconnaissance des violations de 4FN

**Signes qu'une table viole la 4FN** :

1. Produit cartésien de deux ensembles d'attributs indépendants
2. Beaucoup de répétitions dans les données
3. Ajout d'une valeur dans un ensemble nécessite de dupliquer toutes les valeurs de l'autre ensemble

**Test simple** :
Si on peut supprimer une colonne et que cela ne crée pas de perte d'information significative (juste moins de
combinaisons), alors il y a probablement une violation de 4FN.

## 2. La Cinquième Forme Normale (5FN)

### 2.1 Définition

Une table est en Cinquième Forme Normale (aussi appelée Forme Normale Projection-Jointure ou PJNF) si et seulement si :

1. **Elle est en 4FN** : Respect de tous les critères de la quatrième forme normale

2. **Toute dépendance de jointure est impliquée par les clés candidates** : La table ne peut pas être décomposée en
   tables plus petites sans perte d'information

### 2.2 Qu'est-ce qu'une dépendance de jointure ?

Une dépendance de jointure existe quand une table peut être décomposée en plusieurs tables qui, une fois jointes,
reconstruisent exactement la table originale.

**Note** : La 5FN est rarement utilisée en pratique, car les cas où elle s'applique sont très spécifiques.

### 2.3 Exemple : Relations ternaires

Considérons une table qui gère les relations entre fournisseurs, produits et projets :

```
APPROVISIONNEMENTS (4FN mais possiblement non 5FN)
+-------------+------------+------------+
| Fournisseur | Produit    | Projet     |
+-------------+------------+------------+
| F1          | Vis        | P1         |
| F1          | Vis        | P2         |
| F1          | Boulon     | P1         |
| F2          | Vis        | P1         |
+-------------+------------+------------+
Clé primaire : (Fournisseur, Produit, Projet)
```

**Règles métier complexes** :

- Un fournisseur peut fournir certains produits
- Un projet peut utiliser certains produits
- Un fournisseur peut travailler avec certains projets
- MAIS : Si un fournisseur F peut fournir un produit P, et si ce produit P est utilisé dans un projet Pr, et si le
  fournisseur F travaille avec le projet Pr, alors F peut fournir P pour Pr

**Si ces règles sont vraies**, la table peut être décomposée en 5FN :

```
FOURNISSEURS_PRODUITS
+-------------+------------+
| Fournisseur | Produit    |
+-------------+------------+
| F1          | Vis        |
| F1          | Boulon     |
| F2          | Vis        |
+-------------+------------+

PRODUITS_PROJETS
+------------+------------+
| Produit    | Projet     |
+------------+------------+
| Vis        | P1         |
| Vis        | P2         |
| Boulon     | P1         |
+------------+------------+

FOURNISSEURS_PROJETS
+-------------+------------+
| Fournisseur | Projet     |
+-------------+------------+
| F1          | P1         |
| F1          | P2         |
| F2          | P1         |
+-------------+------------+
```

**Reconstruction** : La jointure des trois tables redonne exactement la table originale si et seulement si les règles
métier sont respectées.

### 2.4 Quand s'arrêter dans la normalisation ?

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Niveau de normalisation" as NV {
  rectangle "1FN\nValeurs atomiques" as FN1 #E6F3FF
  rectangle "2FN\nPas de dépendances partielles" as FN2 #CCE6FF
  rectangle "3FN\nPas de dépendances transitives" as FN3 #B3D9FF
  rectangle "FNBC\nTout déterminant est une clé" as FNBC #99CCFF
  rectangle "4FN\nPas de dépendances multivaluées" as FN4 #80BFFF
  rectangle "5FN\nPas de dépendances de jointure" as FN5 #66B2FF
}

FN1 -down-> FN2
FN2 -down-> FN3
FN3 -down-> FNBC
FNBC -down-> FN4
FN4 -down-> FN5

note right of FN3
  RECOMMANDÉ
  pour la plupart
  des applications
end note

note right of FNBC
  Pour les applications
  critiques
end note

note right of FN4
  Cas spécifiques
  avec dépendances
  multivaluées
end note

note right of FN5
  Très rare
  Cas académiques
end note

@enduml
```

**Recommandations pratiques** :

- **Minimum** : 3FN pour toute base de données professionnelle
- **Standard** : 3FN ou FNBC selon les besoins
- **Cas particuliers** : 4FN si dépendances multivaluées identifiées
- **Rarement** : 5FN (cas très spécifiques)

## 3. La dénormalisation

### 3.1 Qu'est-ce que la dénormalisation ?

La dénormalisation consiste à réintroduire volontairement de la redondance dans une base de données normalisée pour
améliorer les performances.

**Principe** : Sacrifier l'intégrité parfaite pour gagner en vitesse d'exécution.

### 3.2 Quand dénormaliser ?

**Cas justifiant la dénormalisation** :

1. Requêtes complexes avec de nombreuses jointures
2. Requêtes très fréquentes sur des données rarement modifiées
3. Besoin de performances critiques (temps de réponse < 100ms)
4. Systèmes de reporting et d'analyse (datawarehouses)
5. Applications web à très fort trafic

**Cas où il ne faut PAS dénormaliser** :

1. Données fréquemment modifiées
2. Intégrité critique (données financières, médicales)
3. Petits volumes de données
4. Absence de problèmes de performance avérés

### 3.3 Techniques de dénormalisation

#### 3.3.1 Duplication de colonnes

**Avant (normalisé)** :

```
COMMANDES
+--------+------------+------------+
| NumCde | DateCde    | NumClient  |
+--------+------------+------------+

CLIENTS
+------------+-------------+
| NumClient  | NomClient   |
+------------+-------------+
```

**Après (dénormalisé)** :

```
COMMANDES
+--------+------------+------------+-------------+
| NumCde | DateCde    | NumClient  | NomClient   |
+--------+------------+------------+-------------+
```

**Avantage** : Évite une jointure pour afficher le nom du client
**Inconvénient** : Si le nom change, il faut mettre à jour toutes les commandes

#### 3.3.2 Colonnes calculées

**Exemple** :

```
LIGNES_COMMANDES
+--------+------------+-----------+----------+-----------+
| NumCde | NumProduit | Quantite  | PrixUnit | PrixLigne |
+--------+------------+-----------+----------+-----------+
```

PrixLigne = Quantite × PrixUnit

**Avantage** : Pas de calcul à faire lors des requêtes
**Inconvénient** : Redondance, risque d'incohérence

#### 3.3.3 Tables de synthèse

**Exemple** : Stocker des agrégations précalculées

```
VENTES_MENSUELLES
+------+------+---------------+
| Annee| Mois | TotalVentes   |
+------+------+---------------+
| 2024 | 01   | 150000.00     |
| 2024 | 02   | 175000.00     |
+------+------+---------------+
```

Au lieu de calculer `SUM(Montant) FROM VENTES GROUP BY Annee, Mois` à chaque fois.

**Avantage** : Gain de performance énorme sur les rapports
**Inconvénient** : Nécessite des mécanismes de mise à jour (triggers, batch)

#### 3.3.4 Ajout d'attributs redondants

**Exemple** :

```
COMMANDES (dénormalisé)
+--------+------------+------------+--------------+
| NumCde | DateCde    | NumClient  | MontantTotal |
+--------+------------+------------+--------------+
```

MontantTotal pourrait être calculé en sommant les lignes de commande.

**Avantage** : Affichage rapide du total
**Inconvénient** : Doit être recalculé à chaque modification des lignes

### 3.4 Gestion de la cohérence après dénormalisation

**Mécanismes pour maintenir la cohérence** :

1. **Triggers de base de données** :

```sql
CREATE TRIGGER update_nom_client
    AFTER UPDATE
    ON CLIENTS
    FOR EACH ROW
BEGIN
    UPDATE COMMANDES
    SET NomClient = NEW.NomClient
    WHERE NumClient = NEW.NumClient;
END;
```

2. **Procédures stockées** :
   Encapsuler les opérations de mise à jour pour garantir la cohérence.

3. **Batch de synchronisation** :
   Processus planifié qui resynchronise les données périodiquement.

4. **Vues matérialisées** :
   Certains SGBD offrent des vues matérialisées qui sont des snapshots de requêtes complexes.

### 3.5 Exemple complet : Système e-commerce

**Version normalisée (3FN)** :

```
PRODUITS
+------------+-------------+----------+
| NumProduit | NomProduit  | PrixUnit |
+------------+-------------+----------+

CATEGORIES
+-------------+---------------+
| NumCategorie| NomCategorie  |
+-------------+---------------+

PRODUITS_CATEGORIES
+------------+-------------+
| NumProduit | NumCategorie|
+------------+-------------+

COMMANDES
+--------+------------+------------+
| NumCde | DateCde    | NumClient  |
+--------+------------+------------+

LIGNES_COMMANDES
+--------+------------+-----------+
| NumCde | NumProduit | Quantite  |
+--------+------------+-----------+
```

**Version dénormalisée (pour performance)** :

```
PRODUITS
+------------+-------------+----------+---------------+-------------+
| NumProduit | NomProduit  | PrixUnit | NomCategorie  | NbVentes    |
+------------+-------------+----------+---------------+-------------+
```

Ajout de :

- NomCategorie (évite jointure avec CATEGORIES)
- NbVentes (compteur mis à jour, évite COUNT(*))

```
COMMANDES
+--------+------------+------------+-------------+--------------+
| NumCde | DateCde    | NumClient  | NomClient   | MontantTotal |
+--------+------------+------------+-------------+--------------+
```

Ajout de :

- NomClient (évite jointure avec CLIENTS)
- MontantTotal (évite calcul sur LIGNES_COMMANDES)

### 3.6 Diagramme : Normalisation vs Dénormalisation

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

rectangle "Base de données normalisée" as BDN #CCFFCC {
  rectangle "Avantages" as AN {
    rectangle "Intégrité maximale" as AN1
    rectangle "Pas de redondance" as AN2
    rectangle "Facile à maintenir" as AN3
  }
  
  rectangle "Inconvénients" as IN {
    rectangle "Nombreuses jointures" as IN1
    rectangle "Requêtes complexes" as IN2
    rectangle "Performances moindres" as IN3
  }
}

rectangle "Base de données dénormalisée" as BDD #FFCCCC {
  rectangle "Avantages" as AD {
    rectangle "Requêtes rapides" as AD1
    rectangle "Moins de jointures" as AD2
    rectangle "Meilleure performance" as AD3
  }
  
  rectangle "Inconvénients" as ID {
    rectangle "Redondance" as ID1
    rectangle "Risque incohérence" as ID2
    rectangle "Maintenance complexe" as ID3
  }
}

note bottom of BDN
  Privilégier pour :
  - Applications transactionnelles
  - Données critiques
  - Mises à jour fréquentes
end note

note bottom of BDD
  Privilégier pour :
  - Datawarehouses
  - Reporting
  - Lectures majoritaires
end note

@enduml
```

## 4. Étude de cas complète : Système de gestion de bibliothèque

### 4.1 Analyse des besoins

**Entités identifiées** :

- Livres
- Auteurs
- Éditeurs
- Exemplaires
- Lecteurs
- Emprunts
- Réservations

**Règles métier** :

- Un livre peut avoir plusieurs auteurs
- Un livre est publié par un éditeur
- Un livre peut avoir plusieurs exemplaires
- Un lecteur peut emprunter plusieurs exemplaires
- Un lecteur peut réserver un livre
- Un exemplaire ne peut être emprunté que par un lecteur à la fois

### 4.2 Modèle conceptuel (normalisé en 3FN)

```
LIVRES
+----------+-------------------+------------+--------------+
| ISBN     | Titre             | NumEditeur | AnneePubli   |
+----------+-------------------+------------+--------------+
Clé primaire : ISBN
Clé étrangère : NumEditeur référence EDITEURS

AUTEURS
+------------+-------------+--------------+
| NumAuteur  | NomAuteur   | PrenomAuteur |
+------------+-------------+--------------+
Clé primaire : NumAuteur

AUTEURS_LIVRES
+----------+------------+
| ISBN     | NumAuteur  |
+----------+------------+
Clé primaire : (ISBN, NumAuteur)
Clé étrangère : ISBN référence LIVRES
Clé étrangère : NumAuteur référence AUTEURS

EDITEURS
+------------+-------------+------------------+
| NumEditeur | NomEditeur  | VilleEditeur     |
+------------+-------------+------------------+
Clé primaire : NumEditeur

EXEMPLAIRES
+------------+----------+--------------+------------+
| NumExemp   | ISBN     | Etat         | DateAchat  |
+------------+----------+--------------+------------+
Clé primaire : NumExemp
Clé étrangère : ISBN référence LIVRES

LECTEURS
+------------+-------------+--------------+-----------------+
| NumLecteur | NomLecteur  | PrenomLecteur| EmailLecteur    |
+------------+-------------+--------------+-----------------+
Clé primaire : NumLecteur

EMPRUNTS
+------------+------------+------------+--------------+--------------+
| NumEmprunt | NumExemp   | NumLecteur | DateEmprunt  | DateRetour   |
+------------+------------+------------+--------------+--------------+
Clé primaire : NumEmprunt
Clé étrangère : NumExemp référence EXEMPLAIRES
Clé étrangère : NumLecteur référence LECTEURS

RESERVATIONS
+------------+----------+------------+---------------+
| NumReserv  | ISBN     | NumLecteur | DateReserv    |
+------------+----------+------------+---------------+
Clé primaire : NumReserv
Clé étrangère : ISBN référence LIVRES
Clé étrangère : NumLecteur référence LECTEURS
```

### 4.3 Diagramme entité-relation

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

entity "LIVRES" as L {
  * ISBN (PK)
  --
  Titre
  NumEditeur (FK)
  AnneePubli
}

entity "AUTEURS" as A {
  * NumAuteur (PK)
  --
  NomAuteur
  PrenomAuteur
}

entity "AUTEURS_LIVRES" as AL {
  * ISBN (PK, FK)
  * NumAuteur (PK, FK)
}

entity "EDITEURS" as E {
  * NumEditeur (PK)
  --
  NomEditeur
  VilleEditeur
}

entity "EXEMPLAIRES" as EX {
  * NumExemp (PK)
  --
  ISBN (FK)
  Etat
  DateAchat
}

entity "LECTEURS" as LE {
  * NumLecteur (PK)
  --
  NomLecteur
  PrenomLecteur
  EmailLecteur
}

entity "EMPRUNTS" as EM {
  * NumEmprunt (PK)
  --
  NumExemp (FK)
  NumLecteur (FK)
  DateEmprunt
  DateRetour
}

entity "RESERVATIONS" as R {
  * NumReserv (PK)
  --
  ISBN (FK)
  NumLecteur (FK)
  DateReserv
}

L }o--|| E : "édité par"
L ||--o{ AL : "écrit par"
A ||--o{ AL : "écrit"
L ||--o{ EX : "possède"
EX ||--o{ EM : "emprunté"
LE ||--o{ EM : "emprunte"
L ||--o{ R : "réservé"
LE ||--o{ R : "réserve"

@enduml
```

### 4.4 Requêtes courantes et optimisations

**Requête 1** : Trouver tous les livres d'un auteur

```sql
SELECT L.Titre, L.AnneePubli
FROM LIVRES L
         JOIN AUTEURS_LIVRES AL ON L.ISBN = AL.ISBN
         JOIN AUTEURS A ON AL.NumAuteur = A.NumAuteur
WHERE A.NomAuteur = 'Dupont';
```

**Optimisation** : Index sur NomAuteur

**Requête 2** : Trouver les livres disponibles (non empruntés)

```sql
SELECT L.Titre, COUNT(EX.NumExemp) as NbDisponibles
FROM LIVRES L
         JOIN EXEMPLAIRES EX ON L.ISBN = EX.ISBN
         LEFT JOIN EMPRUNTS EM ON EX.NumExemp = EM.NumExemp
    AND EM.DateRetour IS NULL
WHERE EM.NumEmprunt IS NULL
GROUP BY L.ISBN, L.Titre;
```

**Dénormalisation possible** : Ajouter une colonne NbDisponibles dans LIVRES, mise à jour par trigger.

### 4.5 Dénormalisation pour reporting

Pour des statistiques rapides, on peut créer une table dénormalisée :

```
STATS_EMPRUNTS_MENSUELS
+------+------+----------+------------+
| Annee| Mois | ISBN     | NbEmprunts |
+------+------+----------+------------+
| 2024 | 01   | 123456   | 15         |
| 2024 | 01   | 789012   | 8          |
| 2024 | 02   | 123456   | 12         |
+------+------+----------+------------+
```

Mise à jour par batch mensuel ou trigger temps réel.

## 5. Étude de cas : Système de gestion de cours en ligne

### 5.1 Cahier des charges

**Fonctionnalités** :

- Gestion des cours et des modules
- Inscription des étudiants aux cours
- Suivi de la progression
- Évaluations et notes
- Forums de discussion

### 5.2 Modèle normalisé (3FN)

```
COURS
+----------+-------------+----------------+
| NumCours | NomCours    | Description    |
+----------+-------------+----------------+

MODULES
+------------+----------+-------------+--------+
| NumModule  | NumCours | TitreModule | Ordre  |
+------------+----------+-------------+--------+

CONTENUS
+------------+------------+--------------+----------+
| NumContenu | NumModule  | TypeContenu  | Contenu  |
+------------+------------+--------------+----------+

INSTRUCTEURS
+---------------+-----------------+-----------------+
| NumInstructeur| NomInstructeur  | EmailInstructeur|
+---------------+-----------------+-----------------+

COURS_INSTRUCTEURS
+----------+---------------+
| NumCours | NumInstructeur|
+----------+---------------+

ETUDIANTS
+------------+-------------+--------------+
| NumEtudiant| NomEtudiant | EmailEtudiant|
+------------+-------------+--------------+

INSCRIPTIONS
+------------+------------+---------------+
| NumEtudiant| NumCours   | DateInscript  |
+------------+------------+---------------+

PROGRESSIONS
+------------+------------+----------+--------------+
| NumEtudiant| NumModule  | Statut   | DateComplete |
+------------+------------+----------+--------------+

EVALUATIONS
+------------+------------+----------+----------+------+
| NumEval    | NumModule  | NumEtud  | DateEval | Note |
+------------+------------+----------+----------+------+
```

### 5.3 Optimisations par dénormalisation

**Pour l'interface étudiant** (consultation fréquente, mise à jour rare) :

```
COURS (version dénormalisée)
+----------+-------------+----------------+--------------+------------+
| NumCours | NomCours    | Description    | NbInscrits   | NbModules  |
+----------+-------------+----------------+--------------+------------+
```

**Pour le suivi de progression** :

```
INSCRIPTIONS (version dénormalisée)
+------------+------------+---------------+-----------------+--------+
| NumEtudiant| NumCours   | DateInscript  | TauxProgression | Statut |
+------------+------------+---------------+-----------------+--------+
```

TauxProgression = (Modules complétés / Total modules) × 100

## 6. Exercices pratiques de synthèse

### Exercice 1 : Conception complète - Système de réservation de restaurant

Concevez un modèle de base de données normalisé (3FN) pour un système de réservation de restaurant avec les besoins
suivants :

**Besoins** :

- Gestion des restaurants (plusieurs restaurants dans la chaîne)
- Tables avec capacité et emplacement
- Clients avec historique
- Réservations avec date, heure, nombre de personnes
- Menus et plats
- Commandes pendant le repas
- Système de fidélité avec points

**Livrables attendus** :

1. Liste des tables avec attributs et clés
2. Diagramme entité-relation
3. Identification des dépendances fonctionnelles
4. Justification de la conformité à la 3FN

### Exercice 2 : Optimisation - Dénormalisation d'un système

Soit le modèle normalisé suivant pour un site e-commerce :

```
PRODUITS (NumProduit, NomProduit, Description, PrixUnit, Stock)
CATEGORIES (NumCategorie, NomCategorie)
PRODUITS_CATEGORIES (NumProduit, NumCategorie)
CLIENTS (NumClient, NomClient, EmailClient, DateInscription)
COMMANDES (NumCommande, NumClient, DateCommande, Statut)
LIGNES_COMMANDES (NumCommande, NumProduit, Quantite, PrixLigne)
AVIS (NumAvis, NumProduit, NumClient, Note, Commentaire, DateAvis)
```

**Questions** :

1. Quelles sont les 3 requêtes les plus fréquentes probables ?
2. Proposez 3 dénormalisations pertinentes pour optimiser ces requêtes
3. Pour chaque dénormalisation, expliquez comment maintenir la cohérence
4. Évaluez le compromis performance/intégrité

### Exercice 3 : Identification de forme normale

Pour chaque table suivante, identifiez la forme normale la plus élevée respectée (1FN, 2FN, 3FN, FNBC, 4FN) et
justifiez :

**Table A** :

```
PROJETS_RESSOURCES
+------------+------------+-----------+----------------+
| NumProjet  | NumEmploye | Fonction  | NomEmploye     |
+------------+------------+-----------+----------------+
Clé : (NumProjet, NumEmploye)
NumEmploye → NomEmploye
```

**Table B** :

```
FORMATIONS_PARTICIPANTS
+-------------+-------------+--------------+
| NumFormation| Participant | Competence   |
+-------------+-------------+--------------+
Clé : (NumFormation, Participant, Competence)
NumFormation ↠ Participant
NumFormation ↠ Competence
(indépendants)
```

**Table C** :

```
VENTES
+----------+----------+----------+
| Vendeur  | Produit  | Client   |
+----------+----------+----------+
Clé : (Vendeur, Produit, Client)
Vendeur → Produit (un vendeur vend un produit spécifique)
```

## 7. Corrections des exercices du Module 5

### Exercice 1 : Identification des violations de FNBC

**Table A : CONSULTATIONS**

**Clés candidates identifiées** :

- (Patient, DateHeure)
- (Medecin, DateHeure)

**Dépendances fonctionnelles** :

- (Patient, DateHeure) → Medecin
- (Medecin, DateHeure) → Patient

**Analyse** :
Toutes les dépendances ont des clés candidates comme déterminants.

**Conclusion** : Table conforme à la FNBC

**Table B : PROJETS_EMPLOYES**

**Clé candidate** :

- (NumEmploye, NumProjet)

**Dépendances fonctionnelles** :

- (NumEmploye, NumProjet) → Role

**Analyse** :
La seule dépendance a une clé candidate comme déterminant.

**Conclusion** : Table conforme à la FNBC

### Exercice 2 : Transformation en FNBC

**Table initiale** :

```
COURS_INSTRUCTEURS
+----------+-------------+--------------+---------------+
| Etudiant | Cours       | Instructeur  | BureauInstr   |
+----------+-------------+--------------+---------------+
Clés candidates : (Etudiant, Cours), (Etudiant, Instructeur)
```

**Dépendances fonctionnelles** :

- (Etudiant, Cours) → Instructeur
- (Etudiant, Instructeur) → Cours
- Instructeur → Cours (violation FNBC)
- Instructeur → BureauInstr (violation FNBC)

**Transformation en FNBC** :

```
INSTRUCTEURS
+--------------+-------------+---------------+
| Instructeur  | Cours       | BureauInstr   |
+--------------+-------------+---------------+
Clé primaire : Instructeur

INSCRIPTIONS_COURS
+----------+--------------+
| Etudiant | Instructeur  |
+----------+--------------+
Clé primaire : (Etudiant, Instructeur)
Clé étrangère : Instructeur référence INSTRUCTEURS
```

### Exercice 3 : Analyse complète

**Table initiale** :

```
EXAMENS_SURVEILLANCE
+------------+----------+--------------+------------+
| NumExamen  | Salle    | Surveillant  | DateExamen |
+------------+----------+--------------+------------+
```

**1. Clés candidates identifiées** :

- NumExamen (un examen unique)
- (Salle, DateExamen) (une salle ne peut avoir qu'un examen par date)
- (Surveillant, DateExamen) (un surveillant ne peut surveiller qu'un lieu à la fois)

**2. Dépendances fonctionnelles** :

- NumExamen → Salle
- NumExamen → Surveillant
- NumExamen → DateExamen
- (Salle, DateExamen) → NumExamen
- (Salle, DateExamen) → Surveillant
- (Surveillant, DateExamen) → NumExamen
- (Surveillant, DateExamen) → Salle

**3. Analyse FNBC** :

Toutes les dépendances ont des clés candidates comme déterminants.

**Conclusion** : Table conforme à la FNBC

**4. Pas de normalisation nécessaire**

La table est déjà optimale pour cette structure de données.

## Résumé général du cours

### Récapitulatif des formes normales

**1FN** : Valeurs atomiques, pas de groupes répétitifs
**2FN** : 1FN + pas de dépendances partielles
**3FN** : 2FN + pas de dépendances transitives
**FNBC** : 3FN + tout déterminant est une clé candidate
**4FN** : FNBC + pas de dépendances multivaluées
**5FN** : 4FN + pas de dépendances de jointure

### Arbre de décision pour la normalisation

```plantuml
@startuml
skinparam defaultFontSize 11
skinparam maxMessageSize 800

start

:Analyser la structure;

if (Valeurs atomiques ?) then (non)
  :Normaliser en 1FN;
else (oui)
  :Déjà en 1FN;
endif

if (Clé composée ?) then (oui)
  if (Dépendances partielles ?) then (oui)
    :Normaliser en 2FN;
  else (non)
    :Déjà en 2FN;
  endif
else (non)
  :Automatiquement en 2FN;
endif

if (Dépendances transitives ?) then (oui)
  :Normaliser en 3FN;
else (non)
  :Déjà en 3FN;
endif

if (Application critique ?) then (oui)
  if (Déterminants non-clés ?) then (oui)
    :Normaliser en FNBC;
  else (non)
    :Déjà en FNBC;
  endif
else (non)
  :S'arrêter à 3FN;
  stop
endif

if (Dépendances multivaluées ?) then (oui)
  :Normaliser en 4FN;
else (non)
  :Déjà en 4FN;
endif

stop

@enduml
```

### Bonnes pratiques

1. **Toujours normaliser jusqu'à la 3FN au minimum**
2. **Documenter toutes les décisions de dénormalisation**
3. **Utiliser des contraintes d'intégrité** (clés étrangères, contraintes CHECK)
4. **Créer des index sur les clés étrangères**
5. **Tester les performances avant de dénormaliser**
6. **Utiliser des vues pour simplifier les requêtes complexes**
7. **Mettre en place des triggers pour maintenir la cohérence si dénormalisation**

## Conclusion

La normalisation des bases de données est un processus fondamental qui garantit la qualité, l'intégrité et la
maintenabilité des données. Bien que la théorie puisse sembler complexe, l'application pratique suit généralement ces
étapes :

1. Concevoir en respectant la 3FN
2. Identifier les problèmes de performance
3. Dénormaliser de manière ciblée, et documentée
4. Mettre en place des mécanismes de cohérence

La maîtrise de ces concepts vous permettra de concevoir des bases de données robustes et performantes, adaptées aux
besoins réels des applications.

Pour conclure en une phrase :

> The key, the whole key, nothing but the key,  
> so help me Codd