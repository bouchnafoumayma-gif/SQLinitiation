# 🗄️ Cours SQL – Séance 2 : SQL niveau supérieur

**Club informatique 01** · Deuxième et dernière séance · Durée : environ 2 h 30


---

## 🎯 Objectifs de la séance

À la fin de cette séance, tu sauras :

- repérer les erreurs classiques dans une requête SQL ;
- expliquer pourquoi on utilise **plusieurs tables** et ce qu'est une **clé étrangère** ;
- relier des tables avec `INNER JOIN` et `LEFT JOIN` ;
- compter selon une condition avec `CASE WHEN` (agrégation conditionnelle) ;
- écrire une **sous-requête** (une requête dans une requête) ;
- créer et utiliser une **vue** (une requête enregistrée sous un nom).

## 🗺️ Programme

| Partie | Contenu | Durée |
|---|---|---|
| 1 | Défi d'ouverture : « Trouve l'erreur » | 15 min |
| 2 | Pourquoi plusieurs tables ? (clé étrangère) | 10 min |
| 3 | Les jointures | 35 min |
| 4 | L'agrégation conditionnelle | 20 min |
| 5 | Les sous-requêtes | 25 min |
| 6 | Les vues | 15 min |
| 7 | Défi final : « Le tableau de bord du club » | 20 min |
| 8 | Conclusion et suite | 10 min |

---




---

## 1. Défi d'ouverture : « Trouve l'erreur » (15 min)

### Règles du jeu

- On forme des **équipes de 2 à 3 personnes**.
- Je projette **5 requêtes**. Chacune contient **une erreur** et on connaît la question qu'elle devait résoudre.
- Pour chaque requête : **1 point** si l'équipe trouve l'erreur, **+1 point** si elle donne la requête corrigée.
- ⚠️ **Piège :** certaines requêtes affichent un message d'erreur, d'autres **s'exécutent sans erreur mais donnent un mauvais résultat**. C'est le plus difficile à repérer !
- On n'utilise que ce qu'on a vu à la séance 1, sur la table `membres` :

| id | prenom | nom | age | filiere | ville |
|---|---|---|---|---|---|
| 1 | Salma | Alaoui | 19 | Informatique | Rabat |
| 2 | Yassine | Bennani | 21 | Réseaux | Salé |
| 3 | Imane | Tazi | 18 | Informatique | Rabat |
| 4 | Omar | Idrissi | 22 | Data | Temara |
| 5 | Khadija | Fassi | 20 | Robotique | Rabat |
| 6 | Hamza | Berrada | 18 | Informatique | Salé |
| 7 | Sara | Chraibi | 19 | Data | Rabat |
| 8 | Mehdi | Lahlou | 23 | Réseaux | Kénitra |
| 9 | Nada | Amrani | 18 | Robotique | Temara |
| 10 | Ayoub | Zniber | 20 | Informatique | Rabat |

*(la colonne `date_inscription` n'est pas affichée pour gagner de la place)*

### 🔍 Les 5 requêtes à corriger

**Requête A** — *Question : « Affiche le prénom et l'âge des membres de Rabat, du plus âgé au plus jeune. »*

```sql
SELECT prenom, age FROM membres ORDER BY age DESC WHERE ville = 'Rabat';
```

**Requête B** — *Question : « Affiche les villes qui ont au moins 2 membres, avec leur nombre de membres. »*

```sql
SELECT ville, COUNT(*) AS nb_membres
FROM membres
WHERE COUNT(*) >= 2
GROUP BY ville;
```

**Requête C** — *Question : « Affiche les membres de plus de 18 ans qui habitent à Rabat ou à Salé. »*

```sql
SELECT prenom, ville, age
FROM membres
WHERE ville = 'Rabat' OR ville = 'Salé' AND age > 18;
```

**Requête D** — *Question : « Affiche les filières qui ont plus de 2 membres. »*

```sql
SELECT filiere, COUNT(*) AS nb_membres
FROM membres
GROUP BY filiere
HAVING COUNT(*) >= 2;
```

**Requête E** — *Question : « Affiche les membres qui ont 18 ou 19 ans. »*

```sql
SELECT prenom, age FROM membres WHERE age = 18 OR 19;
```

### ✅ Corrigé du défi

#### Requête A : les clauses sont dans le mauvais ordre

- **Ce qui se passe :** SQLite affiche une **erreur de syntaxe** près du mot `WHERE`.
- **Pourquoi :** l'ordre d'écriture est imposé : `SELECT` → `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `ORDER BY` → `LIMIT`. Le `WHERE` doit venir **avant** le `ORDER BY`.
- **Correction :**

```sql
SELECT prenom, age FROM membres WHERE ville = 'Rabat' ORDER BY age DESC;
```

| prenom | age |
|---|---|
| Khadija | 20 |
| Ayoub | 20 |
| Salma | 19 |
| Sara | 19 |
| Imane | 18 |

*(entre deux personnes du même âge, l'ordre peut changer)*

#### Requête B : `COUNT(*)` utilisé dans un `WHERE`

- **Ce qui se passe :** SQLite affiche une erreur du type « **misuse of aggregate** » (mauvais usage d'une fonction de calcul).
- **Pourquoi :** le `WHERE` s'exécute **avant** le `GROUP BY`, quand les groupes n'existent pas encore. Pour filtrer des **groupes**, il faut `HAVING`.
- **Correction :**

```sql
SELECT ville, COUNT(*) AS nb_membres
FROM membres
GROUP BY ville
HAVING COUNT(*) >= 2;
```

| ville | nb_membres |
|---|---|
| Rabat | 5 |
| Salé | 2 |
| Temara | 2 |

*(Kénitra n'a qu'un membre, donc elle est éliminée.)*

#### Requête C : `AND` passe avant `OR` (aucune erreur affichée !)

- **Ce qui se passe :** la requête **s'exécute**, mais renvoie **6 lignes** au lieu de 5. **Imane (18 ans)** apparaît alors qu'elle n'a pas plus de 18 ans.
- **Pourquoi :** SQL évalue `AND` **avant** `OR`, comme en maths où la multiplication passe avant l'addition. La requête est comprise ainsi : « membres de Rabat, **OU** (membres de Salé **ET** de plus de 18 ans) ». Donc tous les membres de Rabat sont gardés, quel que soit leur âge.
- **Correction :** mettre des **parenthèses**.

```sql
SELECT prenom, ville, age
FROM membres
WHERE (ville = 'Rabat' OR ville = 'Salé') AND age > 18;
```

| prenom | ville | age |
|---|---|---|
| Salma | Rabat | 19 |
| Yassine | Salé | 21 |
| Khadija | Rabat | 20 |
| Sara | Rabat | 19 |
| Ayoub | Rabat | 20 |

#### Requête D : `>=` au lieu de `>` (aucune erreur affichée !)

- **Ce qui se passe :** la requête renvoie **les 4 filières**, alors qu'on voulait celles qui ont **plus de 2** membres.
- **Pourquoi :** `>= 2` veut dire « 2 ou plus », donc les filières à 2 membres sont gardées. « Plus de 2 » s'écrit `> 2`.
- **Correction :**

```sql
SELECT filiere, COUNT(*) AS nb_membres
FROM membres
GROUP BY filiere
HAVING COUNT(*) > 2;
```

| filiere | nb_membres |
|---|---|
| Informatique | 4 |

> 💡 **Réflexe à avoir :** vérifie toujours « plus de » (`>`), « au moins » (`>=`), « moins de » (`<`) et « au plus » (`<=`).

#### Requête E : `OR 19` n'est pas une comparaison (aucune erreur affichée !)

- **Ce qui se passe :** la requête renvoie **tous les 10 membres** !
- **Pourquoi :** `age = 18 OR 19` est lu comme « (`age = 18`) OU (`19`) ». Or `19`, tout seul, est un nombre différent de zéro, donc SQLite le considère comme **vrai**. La condition est donc toujours vraie. Il faut répéter la colonne à chaque comparaison. *(Selon l'outil, d'autres SGBD affichent plutôt une erreur.)*
- **Correction :**

```sql
SELECT prenom, age FROM membres WHERE age = 18 OR age = 19;
-- ou, plus court :
SELECT prenom, age FROM membres WHERE age IN (18, 19);
```

| prenom | age |
|---|---|
| Salma | 19 |
| Imane | 18 |
| Hamza | 18 |
| Sara | 19 |
| Nada | 18 |

### 🏆 Bilan du défi

| Type d'erreur | Requêtes | Leçon |
|---|---|---|
| Erreur **affichée** | A, B | SQL te le dit, lis le message |
| Erreur **silencieuse** | C, D, E | SQL ne dit rien : **vérifie toujours le résultat** (nombre de lignes, cas limites) |

> 🧠 **Message clé de la séance :** une requête qui s'exécute sans erreur n'est pas forcément **correcte**.

---

## 2. Pourquoi plusieurs tables ? (10 min)

### Le problème

Imagine qu'on veuille noter les **ateliers** auxquels les membres participent. Si on mettait tout dans une seule table :

| prenom | ville | atelier | theme |
|---|---|---|---|
| Salma | Rabat | Python pour débutants | Programmation |
| Salma | Rabat | Initiation à la Data | Data |
| Imane | Rabat | Python pour débutants | Programmation |

On voit tout de suite les problèmes :

- on **répète** la ville de Salma et le titre de l'atelier à chaque ligne ;
- si Salma déménage, il faut **modifier plusieurs lignes** (et on risque d'en oublier) ;
- une faute de frappe (« Pyton ») crée un atelier fantôme.

### La solution : une information, un seul endroit

On sépare en **trois tables**, et chacune parle d'**une seule chose** :

- `membres` : les personnes du club ;
- `ateliers` : les ateliers organisés ;
- `participations` : qui a participé à quel atelier.

### La clé étrangère

La table `participations` ne répète pas les noms. Elle garde seulement les **numéros** (les `id`) :

- `membre_id` renvoie vers `membres.id` ;
- `atelier_id` renvoie vers `ateliers.id`.

Une colonne qui contient l'`id` d'**une autre table** s'appelle une **clé étrangère** (en anglais : *foreign key*, abrégé **FK**).

```
 membres                 participations                 ateliers
┌────────────┐        ┌──────────────────┐        ┌───────────────┐
│ id  (PK)   │◄───────│ membre_id  (FK)  │        │ id  (PK)      │
│ prenom     │        │ atelier_id (FK)  │───────►│ titre         │
│ ville ...  │        │ note             │        │ theme, duree  │
└────────────┘        └──────────────────┘        └───────────────┘
```

> 🔑 **À retenir :** la **clé primaire** (PK) identifie une ligne dans **sa** table. La **clé étrangère** (FK) fait le lien avec **une autre** table.

### Les nouvelles tables (à afficher)

**Table `ateliers`**

| id | titre | theme | duree_h |
|---|---|---|---|
| 1 | Python pour débutants | Programmation | 2 |
| 2 | Les bases des réseaux | Réseaux | 3 |
| 3 | Initiation à la Data | Data | 2 |
| 4 | Robotique avec Arduino | Robotique | 4 |
| 5 | Créer un site web | Web | 3 |

**Table `participations`** (`note` = la satisfaction du membre, de 1 à 5)

| id | membre_id | atelier_id | note |
|---|---|---|---|
| 1 | 1 | 1 | 5 |
| 2 | 1 | 3 | 4 |
| 3 | 2 | 2 | 4 |
| 4 | 3 | 1 | 3 |
| 5 | 4 | 3 | 5 |
| 6 | 4 | 1 | 4 |
| 7 | 5 | 4 | 5 |
| 8 | 7 | 3 | 4 |
| 9 | 7 | 1 | 5 |
| 10 | 8 | 2 | 3 |
| 11 | 9 | 4 | 4 |
| 12 | 10 | 1 | 4 |
| 13 | 10 | 2 | 5 |

> 👀 **Question à poser à la salle :** « Qui est le membre numéro 4 ? Et l'atelier numéro 3 ? » Pour répondre, on doit **chercher dans l'autre table**. Les jointures vont faire ce travail automatiquement.
>
> Remarque : **Hamza** (id 6) n'apparaît dans aucune participation, et l'atelier **Créer un site web** (id 5) n'a aucun participant. Ça servira plus tard.

### Le script de création (à afficher et à expliquer)

```sql


CREATE TABLE ateliers (
    id INTEGER PRIMARY KEY,
    titre TEXT,
    theme TEXT,
    duree_h INTEGER
);

CREATE TABLE participations (
    id INTEGER PRIMARY KEY,
    membre_id INTEGER,
    atelier_id INTEGER,
    note INTEGER,
    FOREIGN KEY (membre_id) REFERENCES membres(id),
    FOREIGN KEY (atelier_id) REFERENCES ateliers(id)
);

INSERT INTO ateliers VALUES (1, 'Python pour débutants',  'Programmation', 2);
INSERT INTO ateliers VALUES (2, 'Les bases des réseaux',  'Réseaux',       3);
INSERT INTO ateliers VALUES (3, 'Initiation à la Data',   'Data',          2);
INSERT INTO ateliers VALUES (4, 'Robotique avec Arduino', 'Robotique',     4);
INSERT INTO ateliers VALUES (5, 'Créer un site web',      'Web',           3);

INSERT INTO participations VALUES (1,  1, 1, 5);
INSERT INTO participations VALUES (2,  1, 3, 4);
INSERT INTO participations VALUES (3,  2, 2, 4);
INSERT INTO participations VALUES (4,  3, 1, 3);
INSERT INTO participations VALUES (5,  4, 3, 5);
INSERT INTO participations VALUES (6,  4, 1, 4);
INSERT INTO participations VALUES (7,  5, 4, 5);
INSERT INTO participations VALUES (8,  7, 3, 4);
INSERT INTO participations VALUES (9,  7, 1, 5);
INSERT INTO participations VALUES (10, 8, 2, 3);
INSERT INTO participations VALUES (11, 9, 4, 4);
INSERT INTO participations VALUES (12, 10, 1, 4);
INSERT INTO participations VALUES (13, 10, 2, 5);
```

- `FOREIGN KEY (membre_id) REFERENCES membres(id)` veut dire : « la colonne `membre_id` fait référence à la colonne `id` de la table `membres` ».
- Les `DROP ... IF EXISTS` en haut permettent de **relancer le script** sans erreur. Les vues sont supprimées en premier, car elles dépendent des tables.

---

## 3. Les jointures (35 min)

### 3.1 Le problème : une table illisible

```sql
SELECT * FROM participations;
```

On obtient des **numéros** (`membre_id = 4`, `atelier_id = 3`), mais pas les noms. On veut voir « Omar a suivi Initiation à la Data ». Il faut **relier** les tables : c'est le rôle d'une **jointure** (*JOIN* en anglais).

### 3.2 `INNER JOIN` : relier deux tables

```sql
SELECT m.prenom, p.atelier_id
FROM participations AS p
INNER JOIN membres AS m ON p.membre_id = m.id;
```

Explication ligne par ligne :

- `FROM participations AS p` : on part de la table `participations`, qu'on **renomme `p`** pour écrire moins (un *alias de table*) ;
- `INNER JOIN membres AS m` : on lui **colle** la table `membres`, renommée `m` ;
- `ON p.membre_id = m.id` : **la règle de correspondance** : on associe chaque participation au membre dont l'`id` est égal à son `membre_id` ;
- `m.prenom` : le préfixe `m.` dit dans quelle table prendre la colonne.

💡 **Image à donner :** c'est comme des **badges de conférence**. Chaque participation porte un numéro de badge (`membre_id`), et on cherche ce numéro dans la liste des membres pour retrouver le nom.

👉 **Résultat :** 13 lignes (une par participation).

| prenom | atelier_id |
|---|---|
| Salma | 1 |
| Salma | 3 |
| Yassine | 2 |
| Imane | 1 |
| Omar | 3 |
| Omar | 1 |
| Khadija | 4 |
| Sara | 3 |
| Sara | 1 |
| Mehdi | 2 |
| Nada | 4 |
| Ayoub | 1 |
| Ayoub | 2 |

`INNER JOIN` ne garde que les lignes qui ont **une correspondance des deux côtés**. *(On peut écrire `JOIN` tout court : c'est la même chose.)*

### 3.3 Relier trois tables

On ajoute `ateliers` pour avoir les **titres** :

```sql
SELECT m.prenom, a.titre, p.note
FROM participations AS p
INNER JOIN membres  AS m ON p.membre_id  = m.id
INNER JOIN ateliers AS a ON p.atelier_id = a.id;
```

👉 **Résultat :** 13 lignes lisibles.

| prenom | titre | note |
|---|---|---|
| Salma | Python pour débutants | 5 |
| Salma | Initiation à la Data | 4 |
| Yassine | Les bases des réseaux | 4 |
| Imane | Python pour débutants | 3 |
| Omar | Initiation à la Data | 5 |
| Omar | Python pour débutants | 4 |
| Khadija | Robotique avec Arduino | 5 |
| Sara | Initiation à la Data | 4 |
| Sara | Python pour débutants | 5 |
| Mehdi | Les bases des réseaux | 3 |
| Nada | Robotique avec Arduino | 4 |
| Ayoub | Python pour débutants | 4 |
| Ayoub | Les bases des réseaux | 5 |

### 3.4 Jointure + `WHERE` + `ORDER BY`

Une jointure se combine avec tout ce qu'on a déjà vu :

```sql
SELECT m.prenom, m.ville
FROM participations AS p
INNER JOIN membres  AS m ON p.membre_id  = m.id
INNER JOIN ateliers AS a ON p.atelier_id = a.id
WHERE a.titre = 'Python pour débutants';
```

👉 **Résultat :** les participants à l'atelier Python.

| prenom | ville |
|---|---|
| Salma | Rabat |
| Imane | Rabat |
| Omar | Temara |
| Sara | Rabat |
| Ayoub | Rabat |

> 🧠 Dans l'ordre d'exécution, la jointure se fait dès le `FROM` : SQL **construit d'abord le grand tableau relié**, puis applique le `WHERE`, etc.

### 3.5 `LEFT JOIN` : garder tout le monde

**Question :** « Affiche tous les membres avec leurs ateliers. »

Avec `INNER JOIN`, **Hamza disparaît**, car il n'a aucune participation. Pour garder **tous les membres**, même sans correspondance, on utilise `LEFT JOIN` :

```sql
SELECT m.prenom, p.atelier_id
FROM membres AS m
LEFT JOIN participations AS p ON p.membre_id = m.id;
```

👉 **Résultat :** 14 lignes (13 participations + Hamza).

| prenom | atelier_id |
|---|---|
| Salma | 1 |
| Salma | 3 |
| Yassine | 2 |
| Imane | 1 |
| Omar | 3 |
| Omar | 1 |
| Khadija | 4 |
| **Hamza** | **NULL** |
| Sara | 3 |
| Sara | 1 |
| Mehdi | 2 |
| Nada | 4 |
| Ayoub | 1 |
| Ayoub | 2 |

`NULL` veut dire « **pas de valeur** » : Hamza n'a aucune participation, donc la colonne reste vide.

| | `INNER JOIN` | `LEFT JOIN` |
|---|---|---|
| Garde | seulement les lignes qui ont une correspondance | **toutes** les lignes de la table de gauche (celle après `FROM`) |
| Sans correspondance | la ligne disparaît | la ligne reste, avec des `NULL` |
| Exemple ici | 13 lignes | 14 lignes |



### 3.6 Le détecteur : « qui n'a jamais participé ? »

Les lignes qui ont `NULL` à droite sont justement celles **sans correspondance**. On les trouve avec `IS NULL` :

```sql
SELECT m.prenom
FROM membres AS m
LEFT JOIN participations AS p ON p.membre_id = m.id
WHERE p.id IS NULL;
```

| prenom |
|---|
| Hamza |

> ⚠️ **On écrit `IS NULL`, jamais `= NULL`.** `NULL` n'est pas une valeur : `= NULL` ne renvoie jamais rien.

Même idée dans l'autre sens : **quel atelier n'a eu aucun participant ?**

```sql
SELECT a.titre
FROM ateliers AS a
LEFT JOIN participations AS p ON p.atelier_id = a.id
WHERE p.id IS NULL;
```

| titre |
|---|
| Créer un site web |



---

## 3 bis. Exercices 3 : les jointures (sur papier)

1. Affiche, pour chaque participation, le **prénom du membre** et le **titre de l'atelier**.
2. Affiche les **prénoms des participants** à l'atelier « Les bases des réseaux ».
3. Affiche le **prénom** et le **titre de l'atelier** pour les membres qui habitent à **Temara**.
4. Quel membre n'a participé à **aucun atelier** ?
5. **Bonus :** quel atelier n'a eu **aucun participant** ?

### ✅ Corrigé des exercices 3

**1.**

```sql
SELECT m.prenom, a.titre
FROM participations AS p
INNER JOIN membres  AS m ON p.membre_id  = m.id
INNER JOIN ateliers AS a ON p.atelier_id = a.id;
```

👉 Le tableau de 13 lignes de la partie 3.3 (sans la colonne `note`).

**2.**

```sql
SELECT m.prenom
FROM participations AS p
INNER JOIN membres  AS m ON p.membre_id  = m.id
INNER JOIN ateliers AS a ON p.atelier_id = a.id
WHERE a.titre = 'Les bases des réseaux';
```

| prenom |
|---|
| Yassine |
| Mehdi |
| Ayoub |

**3.**

```sql
SELECT m.prenom, a.titre
FROM participations AS p
INNER JOIN membres  AS m ON p.membre_id  = m.id
INNER JOIN ateliers AS a ON p.atelier_id = a.id
WHERE m.ville = 'Temara';
```

| prenom | titre |
|---|---|
| Omar | Initiation à la Data |
| Omar | Python pour débutants |
| Nada | Robotique avec Arduino |

**4.**

```sql
SELECT m.prenom
FROM membres AS m
LEFT JOIN participations AS p ON p.membre_id = m.id
WHERE p.id IS NULL;
```

| prenom |
|---|
| Hamza |

**5. (bonus)**

```sql
SELECT a.titre
FROM ateliers AS a
LEFT JOIN participations AS p ON p.atelier_id = a.id
WHERE p.id IS NULL;
```

| titre |
|---|
| Créer un site web |

---

## 4. L'agrégation conditionnelle (20 min)

### 4.1 Le `CASE WHEN` : un « si... alors... sinon » en SQL

`CASE WHEN` permet de **choisir une valeur selon une condition**, comme un `si ... alors ... sinon`.

```sql
SELECT prenom, age,
       CASE WHEN age >= 20 THEN 'Senior' ELSE 'Junior' END AS categorie
FROM membres;
```

- `WHEN age >= 20 THEN 'Senior'` : si l'âge est 20 ou plus, on écrit `Senior` ;
- `ELSE 'Junior'` : sinon, on écrit `Junior` ;
- `END` : fin du `CASE` ; `AS categorie` : le nom de la nouvelle colonne.

👉 **Résultat :**

| prenom | age | categorie |
|---|---|---|
| Salma | 19 | Junior |
| Yassine | 21 | Senior |
| Imane | 18 | Junior |
| Omar | 22 | Senior |
| Khadija | 20 | Senior |
| Hamza | 18 | Junior |
| Sara | 19 | Junior |
| Mehdi | 23 | Senior |
| Nada | 18 | Junior |
| Ayoub | 20 | Senior |

### 4.2 Compter selon une condition

**Problème :** « Pour chaque filière, combien de membres au total, combien à Rabat, combien ailleurs ? »

Avec ce qu'on connaît, il faudrait **trois requêtes**. Avec `CASE WHEN` dans un `SUM`, on y arrive en **une seule** :

```sql
SELECT filiere,
       COUNT(*) AS total,
       SUM(CASE WHEN ville = 'Rabat'  THEN 1 ELSE 0 END) AS a_rabat,
       SUM(CASE WHEN ville <> 'Rabat' THEN 1 ELSE 0 END) AS ailleurs
FROM membres
GROUP BY filiere;
```

**Comment ça marche ?**

1. Pour **chaque membre**, `CASE WHEN` donne `1` si la condition est vraie, `0` sinon.
2. `SUM(...)` **additionne** ces 1 et ces 0 pour chaque groupe. Additionner des 1, c'est donc **compter** les lignes qui respectent la condition.

👉 **Résultat :**

| filiere | total | a_rabat | ailleurs |
|---|---|---|---|
| Informatique | 4 | 3 | 1 |
| Réseaux | 2 | 0 | 2 |
| Data | 2 | 1 | 1 |
| Robotique | 2 | 1 | 1 |

*(l'ordre des lignes d'un `GROUP BY` peut être différent à l'écran, ce n'est pas grave)*

> 💡 On appelle ça de l'**agrégation conditionnelle** : une fonction de calcul (`SUM`, `COUNT`...) qui ne prend en compte que certaines lignes, grâce à un `CASE WHEN`. Le résultat ressemble à un petit **tableau de statistiques**.


### Exercices 4 

1. Pour chaque **ville**, affiche le nombre de membres de **20 ans et plus** et le nombre de membres de **moins de 20 ans**.
2. **Piège (bonus) :** pour chaque **membre** (même Hamza), affiche le nombre d'ateliers suivis et le nombre de notes égales à 5.

### ✅ Corrigé des exercices 4

**1.**

```sql
SELECT ville,
       SUM(CASE WHEN age >= 20 THEN 1 ELSE 0 END) AS vingt_et_plus,
       SUM(CASE WHEN age <  20 THEN 1 ELSE 0 END) AS moins_de_20
FROM membres
GROUP BY ville;
```

| ville | vingt_et_plus | moins_de_20 |
|---|---|---|
| Rabat | 2 | 3 |
| Salé | 1 | 1 |
| Temara | 1 | 1 |
| Kénitra | 1 | 0 |

**2.**

```sql
SELECT m.prenom,
       COUNT(p.id) AS nb_ateliers,
       SUM(CASE WHEN p.note = 5 THEN 1 ELSE 0 END) AS nb_notes_5
FROM membres AS m
LEFT JOIN participations AS p ON p.membre_id = m.id
GROUP BY m.id, m.prenom;
```

| prenom | nb_ateliers | nb_notes_5 |
|---|---|---|
| Salma | 2 | 1 |
| Yassine | 1 | 0 |
| Imane | 1 | 0 |
| Omar | 2 | 1 |
| Khadija | 1 | 1 |
| Hamza | 0 | 0 |
| Sara | 2 | 1 |
| Mehdi | 1 | 0 |
| Nada | 1 | 0 |
| Ayoub | 2 | 1 |

> ⚠️ **Le piège :** il faut écrire `COUNT(p.id)` et **pas** `COUNT(*)`. Avec le `LEFT JOIN`, Hamza a **une ligne** (avec des `NULL`) : `COUNT(*)` compterait cette ligne et afficherait `1` au lieu de `0`. `COUNT(p.id)` ne compte que les valeurs **non vides** (non `NULL`).

---

## 5. Les sous-requêtes (25 min)

### C'est quoi ?

Une **sous-requête** est une **requête écrite entre parenthèses, à l'intérieur d'une autre requête**. SQL exécute **d'abord l'intérieur**, puis s'en sert pour la requête principale.

💡 **Image à donner :** comme en maths, `3 × (2 + 4)` : on calcule **d'abord la parenthèse**.

### 5.1 Une sous-requête qui renvoie **une valeur**

**Question :** « Qui est plus âgé que la moyenne du club ? »

On a deux étapes : 1) calculer la moyenne ; 2) comparer. On les met dans **une seule** requête :

```sql
SELECT prenom, age
FROM membres
WHERE age > (SELECT AVG(age) FROM membres);
```

- **Étape 1 (l'intérieur) :** `SELECT AVG(age) FROM membres` renvoie `19.8` ;
- **Étape 2 (l'extérieur) :** la requête devient `WHERE age > 19.8`.

👉 **Résultat :**

| prenom | age |
|---|---|
| Yassine | 21 |
| Omar | 22 |
| Khadija | 20 |
| Mehdi | 23 |
| Ayoub | 20 |

> ❓ **Pourquoi ne pas écrire `WHERE age > AVG(age)` ?** Parce qu'on ne peut pas utiliser une fonction de calcul dans un `WHERE` (rappel de la séance 1). La sous-requête est **la solution**.

### 5.2 Une sous-requête qui renvoie **une liste** : `IN`

**Question :** « Quels membres ont participé à au moins un atelier ? »

```sql
SELECT prenom
FROM membres
WHERE id IN (SELECT membre_id FROM participations);
```

- La sous-requête renvoie la **liste** des `membre_id` : `1, 1, 2, 3, 4, 4, 5, 7, 7, 8, 9, 10, 10` ;
- `IN` veut dire « fait partie de cette liste ».

👉 **Résultat :** 9 membres (tous sauf Hamza).

| prenom |
|---|
| Salma |
| Yassine |
| Imane |
| Omar |
| Khadija |
| Sara |
| Mehdi |
| Nada |
| Ayoub |

Avec `NOT IN`, on obtient **ceux qui ne sont pas dans la liste** :

```sql
SELECT prenom
FROM membres
WHERE id NOT IN (SELECT membre_id FROM participations);
```

| prenom |
|---|
| Hamza |

> 🔁 On a trouvé Hamza de **deux façons** : avec un `LEFT JOIN ... IS NULL` (partie 3.6) et avec un `NOT IN`. En SQL, il y a souvent **plusieurs chemins** vers le même résultat.

### 5.3 Une sous-requête « intelligente »

**Question :** « Qui a participé à l'atelier qui a eu **le plus de participants** ? »

```sql
SELECT m.prenom
FROM participations AS p
INNER JOIN membres AS m ON m.id = p.membre_id
WHERE p.atelier_id = (
    SELECT atelier_id
    FROM participations
    GROUP BY atelier_id
    ORDER BY COUNT(*) DESC
    LIMIT 1
);
```

**Lecture, de l'intérieur vers l'extérieur :**

1. La sous-requête **compte les participants de chaque atelier**, les trie du plus grand au plus petit et garde le premier avec `LIMIT 1` : c'est l'atelier `1` (Python, 5 participants) ;
2. La requête principale devient `WHERE p.atelier_id = 1` et affiche ses participants.

👉 **Résultat :**

| prenom |
|---|
| Salma |
| Imane |
| Omar |
| Sara |
| Ayoub |

> ⚠️ S'il y avait **deux ateliers à égalité**, `LIMIT 1` en choisirait un seul. À garder en tête.


```


### Exercices 5 

1. Affiche les membres **plus jeunes que la moyenne**.
2. Affiche le(s) membre(s) **le plus âgé**, avec une sous-requête.
3. Affiche les **titres des ateliers** qui n'ont aucune participation, avec `NOT IN`.


### ✅ Corrigé des exercices 5

**1.**

```sql
SELECT prenom, age FROM membres WHERE age < (SELECT AVG(age) FROM membres);
```

| prenom | age |
|---|---|
| Salma | 19 |
| Imane | 18 |
| Hamza | 18 |
| Sara | 19 |
| Nada | 18 |

**2.**

```sql
SELECT prenom, age FROM membres WHERE age = (SELECT MAX(age) FROM membres);
```

| prenom | age |
|---|---|
| Mehdi | 23 |

**3.**

```sql
SELECT titre FROM ateliers WHERE id NOT IN (SELECT atelier_id FROM participations);
```




---

## 6. Les vues (15 min)

### Le problème

La requête qui relie les 3 tables est **longue** (partie 3.3). Si on en a besoin 10 fois, on va la **réécrire 10 fois**, et risquer des fautes.

### La solution : la vue

Une **vue** (*VIEW*) est une **requête enregistrée sous un nom**. On l'appelle ensuite comme si c'était une table.

💡 **Images à donner :** un **raccourci** sur le bureau, ou une **recette** enregistrée dans un carnet : on n'a plus qu'à dire son nom.

```sql
CREATE VIEW v_participations AS
SELECT p.id AS id_participation,
       m.prenom, m.nom, m.ville, m.filiere,
       a.titre AS atelier, a.theme,
       p.note
FROM participations AS p
INNER JOIN membres  AS m ON p.membre_id  = m.id
INNER JOIN ateliers AS a ON p.atelier_id = a.id;
```

Rien ne s'affiche : la vue est **créée**. On l'utilise maintenant avec un simple `SELECT` :

```sql
SELECT prenom, atelier, note FROM v_participations WHERE note = 5;
```

👉 **Résultat :**

| prenom | atelier | note |
|---|---|---|
| Salma | Python pour débutants | 5 |
| Omar | Initiation à la Data | 5 |
| Khadija | Robotique avec Arduino | 5 |
| Sara | Python pour débutants | 5 |
| Ayoub | Les bases des réseaux | 5 |

Et on peut même faire des calculs dessus :

```sql
SELECT atelier, COUNT(*) AS nb, ROUND(AVG(note), 1) AS moyenne
FROM v_participations
GROUP BY atelier;
```

| atelier | nb | moyenne |
|---|---|---|
| Python pour débutants | 5 | 4.2 |
| Les bases des réseaux | 3 | 4.0 |
| Initiation à la Data | 3 | 4.3 |
| Robotique avec Arduino | 2 | 4.5 |

### Ce qu'il faut bien comprendre

| Question | Réponse |
|---|---|
| Une vue **stocke-t-elle des données** ? | **Non.** Elle stocke seulement la **requête**. À chaque utilisation, SQL la **relance**. |
| Si les données changent ? | La vue est **toujours à jour**. |
| Si je supprime la vue ? | Les tables et les données **ne sont pas touchées**. |

### 🎬 Démonstration : une vue toujours à jour

```sql
-- Hamza s'inscrit à l'atelier « Créer un site web » (note 4)
INSERT INTO participations VALUES (14, 6, 5, 4);

SELECT prenom, atelier, note FROM v_participations WHERE prenom = 'Hamza';
```

| prenom | atelier | note |
|---|---|---|
| Hamza | Créer un site web | 4 |

On n'a pas touché à la vue, et pourtant la nouvelle participation **apparaît** ! Puis on remet les données comme avant :

```sql
DELETE FROM participations WHERE id = 14;
```

> ⚠️ N'oublie pas ce `DELETE` : les corrigés de la suite supposent qu'il n'y a que **13 participations**.

### À quoi servent les vues ?

- **Simplifier** : une longue requête devient un simple nom ;
- **Réutiliser** : on écrit la requête une fois ;
- **Protéger** : on peut montrer seulement certaines colonnes ;
- **Clarifier** : un nom parlant (`v_participations`) rend le code plus lisible.

> 💡 Convention : on commence souvent le nom d'une vue par `v_`.

### Commandes à retenir

```sql
CREATE VIEW nom_de_la_vue AS SELECT ... ;   -- créer
SELECT * FROM nom_de_la_vue;                -- utiliser
DROP VIEW IF EXISTS nom_de_la_vue;          -- supprimer
```

*(Dans DB Browser, les vues apparaissent dans l'onglet **Structure de la base de données**, puis **Parcourir les données**.)*




## 7. Défi final : « Le tableau de bord du club » (20 min)

Le bureau du club veut un **tableau de bord** pour analyser les ateliers. On joue par **équipes** : chaque mission combine **plusieurs notions** de la séance.

### Règles

| Mission | Notions | Points |
|---|---|---|
| 1 | Jointure + agrégation | 2 |
| 2 | Jointure + agrégation conditionnelle | 3 |
| 3 | Jointure + `HAVING` + sous-requête | 4 |
| 4 | Vues + sous-requête | 5 |

- 🥇 L'**équipe qui répond juste en premier** gagne **+1 point** bonus.
- Une explication correcte de **l'ordre d'exécution** rapporte **+1 point**.

### Les missions

**Mission 1** : *« Pour chaque filière, combien de participations aux ateliers y a-t-il eu ? »*

**Mission 2** : *« Pour chaque ville, combien de participations, et combien d'entre elles ont reçu la note 5 ? »*

**Mission 3** : *« Quels membres ont une note moyenne **supérieure à la moyenne de toutes les notes** ? Affiche-les du mieux noté au moins bien noté. »*

### ✅ Corrigés

**Mission 1**

```sql
SELECT m.filiere, COUNT(*) AS nb_participations
FROM participations AS p
INNER JOIN membres AS m ON m.id = p.membre_id
GROUP BY m.filiere;
```

| filiere | nb_participations |
|---|---|
| Informatique | 5 |
| Réseaux | 2 |
| Data | 4 |
| Robotique | 2 |

*(5 + 2 + 4 + 2 = 13 participations : le total est bon.)*

**Mission 2**

```sql
SELECT m.ville,
       COUNT(*) AS nb_participations,
       SUM(CASE WHEN p.note = 5 THEN 1 ELSE 0 END) AS nb_notes_5
FROM participations AS p
INNER JOIN membres AS m ON m.id = p.membre_id
GROUP BY m.ville;
```

| ville | nb_participations | nb_notes_5 |
|---|---|---|
| Rabat | 8 | 4 |
| Salé | 1 | 0 |
| Temara | 3 | 1 |
| Kénitra | 1 | 0 |

*(8 + 1 + 3 + 1 = 13 participations.)*

**Mission 3**

```sql
SELECT m.prenom, ROUND(AVG(p.note), 2) AS moyenne
FROM participations AS p
INNER JOIN membres AS m ON m.id = p.membre_id
GROUP BY m.id, m.prenom
HAVING AVG(p.note) > (SELECT AVG(note) FROM participations)
ORDER BY moyenne DESC;
```

| prenom | moyenne |
|---|---|
| Khadija | 5.0 |
| Salma | 4.5 |
| Omar | 4.5 |
| Sara | 4.5 |
| Ayoub | 4.5 |

*(entre deux membres à 4.5, l'ordre peut changer)*




### 🧠 Débrief : l'ordre d'exécution de la Mission 3

Quand il y a une sous-requête, SQL commence par **l'intérieur**, puis exécute la requête principale dans l'ordre habituel :

| Étape | Ce que fait SQL |
|---|---|
| 0 | **Sous-requête** : calcule la moyenne de toutes les notes (≈ 4.23) |
| 1 | `FROM` + `INNER JOIN` : relie `participations` et `membres` (13 lignes) |
| 2 | `WHERE` : il n'y en a pas ici |
| 3 | `GROUP BY` : fait un groupe par membre |
| 4 | `HAVING` : garde les membres dont la moyenne dépasse 4.23 |
| 5 | `SELECT` : calcule le prénom et la moyenne arrondie |
| 6 | `ORDER BY` : trie du mieux noté au moins bien noté |
| 7 | `LIMIT` : il n'y en a pas ici |

> 🔑 **Rappel : FROM (et JOIN) → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.**

---

## 8. Conclusion et suite (10 min)

### 🧠 Le parcours des deux séances

| Notion | Rôle | Séance |
|---|---|---|
| `SELECT`, `FROM`, `WHERE` | Lire et filtrer | 1 |
| `ORDER BY`, `LIMIT` | Trier et limiter | 1 |
| `INSERT`, `UPDATE`, `DELETE` | Ajouter, modifier, supprimer | 1 |
| `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` | Calculer | 1 |
| `GROUP BY`, `HAVING` | Regrouper et filtrer les groupes | 1 |
| Clé étrangère | Relier les tables | 2 |
| `INNER JOIN`, `LEFT JOIN` | Combiner plusieurs tables | 2 |
| `CASE WHEN` | Compter selon une condition | 2 |
| Sous-requête | Une requête dans une requête | 2 |
| `CREATE VIEW` | Enregistrer une requête sous un nom | 2 |

### ✍️ Mini-quiz final (à l'oral)

1. Quelle clause filtre les **groupes** ? **→ `HAVING`**
2. Quelle jointure garde **tous les membres**, même sans atelier ? **→ `LEFT JOIN`**
3. Comment trouve-t-on les lignes **sans correspondance** après un `LEFT JOIN` ? **→ `WHERE ... IS NULL`**
4. Une sous-requête s'exécute **avant ou après** la requête principale ? **→ Avant**
5. Une vue **stocke-t-elle** des données ? **→ Non, seulement la requête**
6. Dans quel ordre SQL exécute-t-il ses clauses ? **→ FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT**
7. Une requête **sans message d'erreur** est-elle forcément correcte ? **→ Non !**

### 🏠 Défi à faire à la maison

Crée une base `bibliotheque` avec **3 tables** : `livres` (id, titre, auteur), `lecteurs` (id, nom, ville) et `emprunts` (id, livre_id, lecteur_id, date_emprunt). Puis :

1. Affiche le **nom du lecteur** et le **titre du livre** pour chaque emprunt (jointure).
2. Affiche les **livres jamais empruntés** (`LEFT JOIN` + `IS NULL`).
3. Affiche, pour chaque lecteur, le **nombre de livres empruntés**.
4. Affiche les lecteurs qui ont **emprunté plus que la moyenne** (sous-requête).
5. Crée une **vue** `v_emprunts` qui rassemble les 3 tables, puis utilise-la.

### 🔜 Et après ?

- **S'entraîner** : refaire les exercices sans regarder les corrigés, puis inventer ses propres requêtes sur sa base ;
- **Découvrir d'autres SGBD** : **MySQL** ou **PostgreSQL** (de vrais serveurs de bases de données), où presque tout ce qu'on a appris fonctionne de la même façon ;
- **Relier SQL à un langage** : utiliser SQLite avec **Python** (module `sqlite3`) pour qu'un programme lise et écrive dans une base ;
- **Chercher des sites d'entraînement SQL en ligne** (par exemple SQLBolt ou SQLZoo) pour continuer à pratiquer.

---

## 📝 Aide-mémoire de la séance 2

```sql
-- Jointure (relier deux tables)
SELECT m.prenom, a.titre
FROM participations AS p
INNER JOIN membres  AS m ON p.membre_id  = m.id
INNER JOIN ateliers AS a ON p.atelier_id = a.id;

-- Garder tout le monde + trouver les absents
SELECT m.prenom
FROM membres AS m
LEFT JOIN participations AS p ON p.membre_id = m.id
WHERE p.id IS NULL;

-- Agrégation conditionnelle
SELECT ville,
       SUM(CASE WHEN age >= 20 THEN 1 ELSE 0 END) AS vingt_et_plus
FROM membres
GROUP BY ville;

-- Sous-requête
SELECT prenom FROM membres WHERE age > (SELECT AVG(age) FROM membres);

-- Vue
CREATE VIEW v_exemple AS SELECT ... ;
SELECT * FROM v_exemple;
DROP VIEW IF EXISTS v_exemple;
```

**Ordre d'écriture :** `SELECT` → `FROM` → `JOIN ... ON` → `WHERE` → `GROUP BY` → `HAVING` → `ORDER BY` → `LIMIT`

**Ordre d'exécution :** `FROM` + `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

---

- **Dernière séance 