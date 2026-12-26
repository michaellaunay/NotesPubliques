---
schema_version: 1
uid: 01M02EX5AT95KTA4FWCBFAR4JA
titre: Relational databases
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- bases-de-donnees
- sql
- modelisation
resume: 'Comprehensive course on relational databases: relational model, modern SQL, modeling, normalization, constraints, transactions, concurrency, indexes, optimization, security, migrations, backup, and operation.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-02
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5ATSDQA63DZAW1X8FXN
empreinte_source: 75f391158a0b112fe808af04fd76e83d
---

# Relational Databases

> [!abstract] Objective
> Understand the **relational model**, design a coherent schema, write robust SQL, master transactions and concurrency, diagnose performance, and operate a database in production.

This course primarily uses **PostgreSQL** for advanced examples, as it clearly demonstrates relational and transactional concepts. Key differences with **MySQL** and **SQLite** are noted when they impact behavior.

As of August 29, 2026, the references used in this course are:

- **SQL:2023** — ISO/IEC 9075:2023 standard;
- **PostgreSQL 18.6** as the reference stable version; PostgreSQL 19 is still in beta;
- **MySQL 8.4 LTS** for the long-term support branch and **MySQL 9.x** for the Innovation branch;
- **SQLite 3.53.4** for embedded examples.

A relational database is not simply "a set of tables." The relational model defines **relations**, **attributes**, **domains**, **keys**, **constraints**, and operations that allow producing new relations from existing ones.

---

# Table of Contents

1. Principles and history of the relational model
2. Relation, tuple, attribute, domain, and NULL
3. Keys and integrity constraints
4. Conceptual and logical modeling
5. Normalization and functional dependencies
6. DDL: Creating and evolving a schema
7. DML: INSERT, UPDATE, and DELETE
8. SELECT: Filtering, sorting, and projecting
9. Joins
10. Aggregates, GROUP BY, and HAVING
11. Subqueries and CTEs
12. Window functions
13. Sets and SQL logic
14. Views and materialized views
15. Transactions and ACID properties
16. Isolation levels, anomalies, and MVCC
17. Locks, concurrency, and deadlocks
18. Indexes
19. Execution plans and optimization
20. Security and access control
21. Dynamic SQL and SQL injection
22. Schema migrations
23. Backup, restore, and disaster recovery
24. Replication, high availability, and partitioning
25. Observability and maintenance
26. PostgreSQL, MySQL, and SQLite: Useful differences
27. Python and relational databases
28. ORM and explicit SQL
29. Application architecture and best practices
30. Practical exercises and final project

---

# 1. Principles and History of the Relational Model

## 1.1 Why a Database?

A database addresses several needs that quickly become difficult to manage with simple files:

- Storing data durably;
- Ensuring its consistency;
- Performing efficient searches;
- Allowing concurrent access;
- Controlling permissions;
- Restoring data after a failure;
- Evolving the schema without losing business history.

A **DBMS** — Database Management System — provides the mechanisms to ensure these properties.

## 1.2 Edgar F. Codd and the Relational Model

In 1970, Edgar F. Codd published *A Relational Model of Data for Large Shared Data Banks*. The fundamental idea was to separate:

- the **logical representation** of data;
- its **physical organization** on disk.

Applications work with relations and logical operations rather than storage details.

This separation remains essential today: an SQL query describes **what** you want to obtain, while the DBMS optimizer chooses **how** to obtain it.

## 1.3 SQL Is Not Exactly the Relational Model

Real SQL differs from the theoretical relational model in several ways:

- SQL results can contain duplicates;
- SQL uses `NULL`;
- Order can be observable with `ORDER BY`;
- DBMSs offer many types and extensions not originally envisioned by the model.

It remains deeply inspired by relational algebra.

## 1.4 Relational and NoSQL Are Not Simply Opposed

The following simplification is misleading:

> Relational = structured data; NoSQL = unstructured data.

A modern DBMS can store JSON, arrays, geometry, full text, or vectors. The real choice lies in:

- integrity constraints;
- access model;
- transactional guarantees;
- distribution needs;
- expected performance;
- operational ecosystem.

For example, PostgreSQL can combine traditional relational columns with JSONB documents.

---

# 2. Relation, tuple, attribute, domain, and NULL

## 2.1 Vocabulary

In the relational model:

| Relational theory | Common SQL |
|---|---|
| Relation | Table |
| Tuple | Row |
| Attribute | Column |
| Domain | Set of possible values / type |

A relation represents a **set of facts of the same type**.

Example:

```text
client(id, nom, email, date_creation)
```

## 2.2 Order is not a property of a table

Without `ORDER BY`, the DBMS does not guarantee the order of rows.

This query:

```sql
SELECT id, nom
FROM client;
```

does not promise a stable order.

To obtain a deterministic order:

```sql
SELECT id, nom
FROM client
ORDER BY nom, id;
```

The second criterion `id` is used here to break ties between identical names.

## 2.3 Data types

Common data type families include:

- integers: `SMALLINT`, `INTEGER`, `BIGINT`;
- exact numbers: `NUMERIC(p, s)` / `DECIMAL(p, s)`;
- floating-point numbers: `REAL`, `DOUBLE PRECISION`;
- text: `CHAR`, `VARCHAR`, `TEXT`;
- booleans: `BOOLEAN`;
- dates: `DATE`;
- times: `TIME`;
- timestamps: `TIMESTAMP`;
- binary data;
- UUID;
- JSON;
- arrays and SGBD-specific types.

For monetary values, it's generally preferable to use an **exact decimal type** over a binary floating-point type.

```sql
prix NUMERIC(12, 2)
```

## 2.4 `NULL` means "unknown or missing value"

`NULL` is neither:

- zero;
- an empty string;
- `false`;
- the string `'NULL'`.

The following comparison is incorrect:

```sql
WHERE email = NULL
```

It should be written as:

```sql
WHERE email IS NULL
```

or:

```sql
WHERE email IS NOT NULL
```

## 2.5 Three-valued logic

With `NULL`, SQL uses three-valued logic:

- true;
- false;
- unknown.

This can produce surprising results with `NOT IN`.

Often prefer:

```sql
WHERE NOT EXISTS (
    SELECT 1
    FROM blacklist b
    WHERE b.email = c.email
)
```

over a `NOT IN` when the subquery might return `NULL`.

---

# 3. Keys and integrity constraints

## 3.1 Candidate key

A **candidate key** is a minimal set of attributes capable of uniquely identifying a tuple.

Possible examples for a user:

- `id`;
- `email`, if business uniqueness is truly guaranteed.

The primary key is one of the candidate keys chosen as the main identifier.

## 3.2 Primary key

```sql
CREATE TABLE client (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nom TEXT NOT NULL
);
```

A primary key implies:

- uniqueness;
- absence of `NULL`.

## 3.3 Natural key or surrogate key?

### Natural key

Example: ISBN of a book.

Advantages:

- already has business meaning;
- sometimes avoids an extra column.

Disadvantages:

- can change;
- can be long;
- can depend on an external business rule.

### Surrogate key

Example: generated integer or UUID.

```sql
id UUID PRIMARY KEY
```

It does not replace business constraints: if `email` must be unique, you must **always** enforce this constraint.

```sql
CONSTRAINT client_email_unique UNIQUE (email)
```

## 3.4 Foreign keys

```sql
CREATE TABLE commande (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    client_id BIGINT NOT NULL,
    CONSTRAINT commande_client_fk
        FOREIGN KEY (client_id)
        REFERENCES client(id)
);
```

A foreign key ensures **referential integrity**.

## 3.5 Referential actions

Examples:

```sql
ON DELETE CASCADE
ON DELETE SET NULL
ON DELETE RESTRICT
```

`CASCADE` is not "better": you must choose the behavior that matches the business needs.

A poorly designed cascade can delete a large amount of data.

## 3.6 `CHECK`

```sql
CREATE TABLE produit (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nom TEXT NOT NULL,
    prix NUMERIC(12, 2) NOT NULL,
    stock INTEGER NOT NULL,
    CONSTRAINT produit_prix_positif CHECK (prix >= 0),
    CONSTRAINT produit_stock_positif CHECK (stock >= 0)
);
```

## 3.7 Domain constraints

When a rule can be enforced by the database, it's often preferable to place it in the database rather than relying solely on application code.

Example:

```sql
CREATE TABLE reservation (
    debut TIMESTAMP NOT NULL,
    fin TIMESTAMP NOT NULL,
    CHECK (fin > debut)
);
```

Application-side validation remains useful for user experience, but it does not replace database integrity.

---

# 4. Conceptual and logical modeling

## 4.1 Start from the business

Before writing SQL, you must identify:

- entities;
- their attributes;
- their identifiers;
- their relationships;
- their cardinalities;
- business invariants.

Example domain: a library.

Entities:

- author;
- book;
- copy;
- member;
- loan.

## 4.2 One-to-many relationship

A customer can own multiple orders.

```text
client 1 ---- N commande
```

The foreign key is placed on the `N` side:

```sql
commande.client_id REFERENCES client(id)
```

## 4.3 Many-to-many relationship

A book can have multiple authors, and an author can have multiple books.

An association table is created:

```sql
CREATE TABLE livre_auteur (
    livre_id BIGINT NOT NULL REFERENCES livre(id),
    auteur_id BIGINT NOT NULL REFERENCES auteur(id),
    position SMALLINT,
    PRIMARY KEY (livre_id, auteur_id)
);
```

## 4.4 One-to-one relationship

A 1:1 relationship is often materialized by a `UNIQUE` foreign key.

```sql
CREATE TABLE profil (
    utilisateur_id BIGINT PRIMARY KEY
        REFERENCES utilisateur(id),
    biographie TEXT
);
```

## 4.5 Multivalued value: avoid concatenated lists

Bad:

```text
tags = "python,sql,linux"
```

A relational representation typically uses a dedicated table:

```text
article
article_tag
tag
```

Exception: a JSON/array type may be relevant if the data is truly treated as an atomic value by the business.

## 4.6 Physical model

The transition to the physical model adds choices such as:

- exact types;
- indexes;
- partitioning;
- naming conventions;
- JSON storage;
- identifier strategy.

These decisions should not overly pollute the business modeling.

---

# 5. Normalization and functional dependencies

## 5.1 Why normalize?

Normalization aims to avoid:

- insertion anomalies;
- update anomalies;
- deletion anomalies;
- uncontrolled redundancies.

Poorly designed example:

```text
commande(
    commande_id,
    client_id,
    client_nom,
    client_email,
    produit_id,
    produit_nom,
    quantite
)
```

The customer name would be repeated for each order line.

## 5.2 Functional dependency

We write:

```text
A -> B
```

if a value of `A` determines a single value of `B`.

Example:

```text
client_id -> nom, email
```

## 5.3 First normal form — 1NF

A table must have atomic values with respect to the chosen model and must not contain repeating groups.

Poor conceptual example:

```text
client(id, telephone1, telephone2, telephone3)
```

Prefer:

```text
client(id, ...)
telephone(id, client_id, numero, type)
```

## 5.4 Second normal form — 2NF

A table in 1NF is in 2NF if each non-key attribute depends on the **entire** candidate key and not just a part of it.

The issue arises especially with composite keys.

## 5.5 Third normal form — 3NF

A table is in 3NF if non-key attributes do not transitively depend on a key via another non-key attribute.

Bad example:

```text
employe(id, departement_id, departement_nom)
```

If:

```text
id -> departement_id
departement_id -> departement_nom
```

then `departement_nom` belongs to the `departement` table.

## 5.6 BCNF

Boyce-Codd normal form requires that every determinant of a non-trivial functional dependency be a superkey.

It is stricter than 3NF.

## 5.7 Denormalization

Denormalization is a **conscious optimization**, not an excuse to avoid modeling.

Possible examples:

- precomputed counter;
- materialized view;
- analytical table;
- controlled duplication in a distributed system.

Before denormalizing:

1. measure;
2. identify the real bottleneck;
3. document the source of truth;
4. define how the copy remains consistent.

---

# 6. DDL: creating and evolving a schema

DDL stands for **Data Definition Language**.

## 6.1 `CREATE TABLE`

PostgreSQL example:

```sql
CREATE TABLE client (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    email TEXT NOT NULL,
    nom TEXT NOT NULL,
    actif BOOLEAN NOT NULL DEFAULT TRUE,
    cree_le TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT client_pk PRIMARY KEY (id),
    CONSTRAINT client_email_unique UNIQUE (email)
);
```

## 6.2 `IDENTITY` instead of historical mechanisms

The SQL standard provides identity columns:

```sql
GENERATED ALWAYS AS IDENTITY
```

or:

```sql
GENERATED BY DEFAULT AS IDENTITY
```

In a new PostgreSQL schema, they are generally preferred over the historical pseudo-type `SERIAL`.

## 6.3 `ALTER TABLE`

```sql
ALTER TABLE client
ADD COLUMN telephone TEXT;
```

```sql
ALTER TABLE client
ADD CONSTRAINT client_telephone_unique UNIQUE (telephone);
```

## 6.4 Renaming

```sql
ALTER TABLE client
RENAME COLUMN telephone TO telephone_principal;
```

## 6.5 Deletion

```sql
ALTER TABLE client
DROP COLUMN telephone_principal;
```

Dropping a column is a potentially destructive operation and must be deployed with a migration strategy.

## 6.6 `DROP TABLE`

```sql
DROP TABLE archive_temporaire;
```

`DROP` is DDL: it removes the object itself.

## 6.7 SQL schemas

In PostgreSQL:

```sql
CREATE SCHEMA comptabilite;
```

Then:

```sql
CREATE TABLE comptabilite.facture (...);
```

A schema allows, among other things:

- organizing objects;
- avoiding name collisions;
- segmenting permissions.

---

# 7. DML: INSERT, UPDATE, and DELETE

DML stands for **Data Manipulation Language**.

## 7.1 `INSERT`

Always prefer explicit columns:

```sql
INSERT INTO client (email, nom)
VALUES ('ada@example.org', 'Ada Lovelace');
```

Rather than:

```sql
INSERT INTO client
VALUES (...);
```

It depends heavily on the physical order of the columns.

## 7.2 Insert multiple lines

```sql
INSERT INTO produit (nom, prix)
VALUES
    ('Clavier', 79.90),
    ('Souris', 39.90),
    ('Écran', 349.00);
```

## 7.3 `RETURNING` with PostgreSQL

```sql
INSERT INTO client (email, nom)
VALUES ('grace@example.org', 'Grace Hopper')
RETURNING id, cree_le;
```

This avoids an additional query to retrieve the generated identifier.

## 7.4 `UPDATE`

```sql
UPDATE produit
SET prix = prix * 1.02
WHERE categorie_id = 12;
```

Before an important `UPDATE`, it is useful to test the same predicate with:

```sql
SELECT *
FROM produit
WHERE categorie_id = 12;
```

## 7.5 `DELETE`

```sql
DELETE FROM session_web
WHERE expire_le < CURRENT_TIMESTAMP;
```

Warning:

```sql
DELETE FROM session_web;
```

Remove all lines.

## 7.6 Upsert

PostgreSQL:

```sql
INSERT INTO compteur (cle, valeur)
VALUES ('visites', 1)
ON CONFLICT (cle)
DO UPDATE
SET valeur = compteur.valeur + 1;
```

The syntax varies depending on the DBMS.

---

# 8. SELECT: filter, sort, and project

## 8.1 Projection

Avoid using `SELECT *` in application code when only a few columns are needed.

```sql
SELECT id, nom, email
FROM client;
```

Advantages:

- More explicit contract;
- Fewer data transferred;
- Better stability when adding columns.

## 8.2 `WHERE`

```sql
SELECT id, nom
FROM client
WHERE actif = TRUE;
```

## 8.3 `AND`, `OR`, `NOT`

```sql
SELECT *
FROM produit
WHERE actif
  AND prix BETWEEN 10 AND 100
  AND stock > 0;
```

Parenthesize complex expressions:

```sql
WHERE actif
  AND (categorie = 'livre' OR categorie = 'magazine')
```

## 8.4 `LIKE`

```sql
WHERE nom LIKE 'Ada%'
```

PostgreSQL also offers `ILIKE` for case-insensitive comparison according to its own semantics.

## 8.5 `IN`

```sql
WHERE statut IN ('nouveau', 'paye', 'expedie')
```

## 8.6 `ORDER BY`

```sql
SELECT id, nom, cree_le
FROM client
ORDER BY cree_le DESC, id DESC;
```

## 8.7 Pagination: `LIMIT/OFFSET`

```sql
SELECT id, nom
FROM client
ORDER BY id
LIMIT 50 OFFSET 100;
```

This pagination becomes costly for large offsets and can be unstable when data changes.

## 8.8 Cursor-based pagination

```sql
SELECT id, nom
FROM client
WHERE id > :dernier_id
ORDER BY id
LIMIT 50;
```

This strategy is often referred to as **keyset pagination**.

---

# 9. Joins

## 9.1 `INNER JOIN`

```sql
SELECT
    c.id,
    c.nom,
    co.id AS commande_id
FROM client c
JOIN commande co
    ON co.client_id = c.id;
```

A line only appears if a match exists on both sides.

## 9.2 `LEFT JOIN`

```sql
SELECT
    c.id,
    c.nom,
    COUNT(co.id) AS nb_commandes
FROM client c
LEFT JOIN commande co
    ON co.client_id = c.id
GROUP BY c.id, c.nom;
```

Clients without orders remain present.

## 9.3 Trap with `LEFT JOIN` and `WHERE`

This query:

```sql
SELECT c.id, co.id
FROM client c
LEFT JOIN commande co
  ON co.client_id = c.id
WHERE co.statut = 'paye';
```

Remove lines where `co` is `NULL`, which often behaves like an `INNER JOIN` for this predicate.

If the filter belongs to the joined relation:

```sql
SELECT c.id, co.id
FROM client c
LEFT JOIN commande co
  ON co.client_id = c.id
 AND co.statut = 'paye';
```

## 9.4 `FULL OUTER JOIN`

```sql
SELECT ...
FROM a
FULL OUTER JOIN b ON ...;
```

Preserve unmatched lines on both sides.

## 9.5 `CROSS JOIN`

Cartesian product:

```sql
SELECT *
FROM couleur
CROSS JOIN taille;
```

Conscious use: the number of lines is multiplied.

## 9.6 Self join

For a simple hierarchy:

```sql
CREATE TABLE employe (
    id BIGINT PRIMARY KEY,
    nom TEXT NOT NULL,
    manager_id BIGINT REFERENCES employe(id)
);
```

Then:

```sql
SELECT
    e.nom AS employe,
    m.nom AS manager
FROM employe e
LEFT JOIN employe m
    ON m.id = e.manager_id;
```

---
# 10. Aggregates, GROUP BY, and HAVING

## 10.1 Common Aggregates
---

```sql
COUNT(*)
COUNT(colonne)
SUM(colonne)
AVG(colonne)
MIN(colonne)
MAX(colonne)
```

`COUNT(*)` counts the rows. `COUNT(colonne)` ignores `NULL`.

## 10.2 `GROUP BY`

```sql
SELECT
    client_id,
    COUNT(*) AS nb_commandes,
    SUM(total) AS chiffre_affaires
FROM commande
GROUP BY client_id;
```

## 10.3 `HAVING`

`WHERE` filters **before** aggregation. `HAVING` filters groups **after** aggregation.

```sql
SELECT client_id, SUM(total) AS total
FROM commande
WHERE statut = 'paye'
GROUP BY client_id
HAVING SUM(total) >= 1000;
```

## 10.4 Conditional Aggregation

Standard SQL:

```sql
SELECT
    COUNT(*) AS total,
    SUM(CASE WHEN statut = 'paye' THEN 1 ELSE 0 END) AS payees
FROM commande;
```

PostgreSQL also offers `FILTER`:

```sql
SELECT
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE statut = 'paye') AS payees
FROM commande;
```

---
# 11. Subqueries and CTEs

## 11.1 Scalar Subquery
---

```sql
SELECT nom
FROM produit
WHERE prix > (
    SELECT AVG(prix)
    FROM produit
);
```

## 11.2 `EXISTS`

```sql
SELECT c.id, c.nom
FROM client c
WHERE EXISTS (
    SELECT 1
    FROM commande co
    WHERE co.client_id = c.id
      AND co.statut = 'impaye'
);
```

To test for existence, `EXISTS` often better expresses the intention than a join followed by `DISTINCT`.

## 11.3 CTE

```sql
WITH ventes AS (
    SELECT client_id, SUM(total) AS total
    FROM commande
    WHERE statut = 'paye'
    GROUP BY client_id
)
SELECT c.nom, v.total
FROM ventes v
JOIN client c ON c.id = v.client_id
WHERE v.total >= 1000;
```

## 11.4 Recursive CTEs

```sql
WITH RECURSIVE hierarchie AS (
    SELECT id, nom, manager_id, 0 AS niveau
    FROM employe
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.nom, e.manager_id, h.niveau + 1
    FROM employe e
    JOIN hierarchie h
      ON e.manager_id = h.id
)
SELECT *
FROM hierarchie
ORDER BY niveau, id;
```

Recursive CTEs allow for traversing:

- trees;
- hierarchies;
- simple graphs.

---

# 12. Window functions

Window functions calculate a value over a set of rows **without reducing** that set, as `GROUP BY` would.

## 12.1 Numbering

```sql
SELECT
    client_id,
    id,
    total,
    ROW_NUMBER() OVER (
        PARTITION BY client_id
        ORDER BY total DESC
    ) AS rang
FROM commande;
```

## 12.2 Ranking

```sql
RANK()
DENSE_RANK()
ROW_NUMBER()
```

have different behaviors in case of equality.

## 12.3 Cumulative Sum

```sql
SELECT
    date_commande,
    total,
    SUM(total) OVER (
        ORDER BY date_commande, id
    ) AS cumul
FROM commande;
```

## 12.4 `LAG` and `LEAD`

```sql
SELECT
    mois,
    chiffre_affaires,
    LAG(chiffre_affaires) OVER (ORDER BY mois) AS mois_precedent
FROM vente_mensuelle;
```

Very useful for:

- time series;
- comparisons;
- change detection.

---

# 13. SQL Sets and Logic

## 13.1 `UNION`

```sql
SELECT email FROM client_fr
UNION
SELECT email FROM client_be;
```

`UNION` removes duplicates.

## 13.2 `UNION ALL`

```sql
SELECT email FROM client_fr
UNION ALL
SELECT email FROM client_be;
```

Keep duplicates and avoid the cost of deduplication when it is not necessary.

## 13.3 `INTERSECT`

```sql
SELECT email FROM newsletter
INTERSECT
SELECT email FROM client;
```

## 13.4 `EXCEPT`

```sql
SELECT email FROM newsletter
EXCEPT
SELECT email FROM client;
```

## 13.5 `DISTINCT`

```sql
SELECT DISTINCT pays
FROM client;
```

Do not use `DISTINCT` as a quick fix to correct a join that multiplies rows: first understand why duplicates exist.

---

# 14. Views and Materialized Views

## 14.1 View

```sql
CREATE VIEW client_actif AS
SELECT id, nom, email
FROM client
WHERE actif;
```

A view essentially stores a query definition.

## 14.2 Why use a view?

- encapsulate a query;
- present a stable SQL API;
- hide certain columns;
- centralize a read logic.

## 14.3 Materialized View

PostgreSQL:

```sql
CREATE MATERIALIZED VIEW ca_mensuel AS
SELECT
    date_trunc('month', date_commande) AS mois,
    SUM(total) AS total
FROM commande
WHERE statut = 'paye'
GROUP BY 1;
```

Then:

```sql
REFRESH MATERIALIZED VIEW ca_mensuel;
```

Unlike a regular view, the results are stored physically and can become outdated between refreshes.

---

# 15. Transactions and ACID Properties

## 15.1 Definition

A transaction groups multiple operations into a single logical unit.

```sql
BEGIN;

UPDATE compte
SET solde = solde - 100
WHERE id = 1;

UPDATE compte
SET solde = solde + 100
WHERE id = 2;

COMMIT;
```

If an operation fails:

```sql
ROLLBACK;
```

## 15.2 Atomicity

A transaction is applied entirely or not at all.

## 15.3 Consistency

A transaction transitions the database from one valid state to another, according to defined constraints.

ACID cannot invent business rules missing from the schema and code.

## 15.4 Isolation

Concurrent transactions must be sufficiently isolated to produce acceptable behavior.

## 15.5 Durability

After `COMMIT`, validated data must survive failures covered by the DBMS and its configuration.

## 15.6 Savepoints

```sql
BEGIN;

INSERT INTO commande (...) VALUES (...);
SAVEPOINT commande_creee;

INSERT INTO ligne_commande (...) VALUES (...);

-- En cas de problème :
ROLLBACK TO SAVEPOINT commande_creee;

COMMIT;
```

---

# 16. Isolation Levels, Anomalies, and MVCC

This is a crucial chapter for understanding errors that appear only in production under load.

## 16.1 Classic Anomalies

### Dirty Read

A transaction reads an uncommitted modification from another transaction.

### Non-Repeatable Read

Two successive reads of the same row within a transaction produce different values due to a concurrent committed `UPDATE`.

### Phantom Read

The same query by predicate sees rows appear or disappear due to a concurrent transaction.

### Lost Update

Two transactions read a value, each compute a new value, then one overwrites the other's modification.

### Write Skew

Two transactions modify different rows while collectively violating a global invariant.

## 16.2 SQL Isolation Levels

The standard levels are:

1. `READ UNCOMMITTED`;
2. `READ COMMITTED`;
3. `REPEATABLE READ`;
4. `SERIALIZABLE`.

The exact behavior must be verified in the DBMS documentation.

For example, PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`.

## 16.3 MVCC

PostgreSQL uses **Multi-Version Concurrency Control**.

Each transaction observes a snapshot corresponding to visible versions of rows.

The fundamental idea is that reading and writing can often proceed without a simple read needing to lock rows as in a generalized pessimistic locking model.

## 16.4 `READ COMMITTED`

This is PostgreSQL's default level.

Each statement receives its own snapshot at the start of the statement.

Two successive `SELECT` statements within the same transaction may therefore observe different states.

## 16.5 `REPEATABLE READ`

The snapshot remains stable throughout the transaction, subject to the precise semantics of the DBMS.

## 16.6 `SERIALIZABLE`

The result must be equivalent to a valid sequential execution of transactions.

In PostgreSQL, Serializable Snapshot Isolation can detect conflicts and trigger a **serialization error**.

An application using `SERIALIZABLE` must therefore be able to **retry a complete transaction**.

Pseudocode:

```python
for tentative in range(MAX_RETRIES):
    try:
        executer_transaction()
        break
    except SerializationFailure:
        attendre_avec_jitter()
```

---

# 17. Locks, Concurrency, and Deadlocks

## 17.1 Explicit Row Locking

```sql
SELECT id, solde
FROM compte
WHERE id = 42
FOR UPDATE;
```

This statement indicates that the row will be modified and prevents certain incompatible concurrent modifications until the end of the transaction.

## 17.2 `FOR NO KEY UPDATE`, `FOR SHARE`, etc.

PostgreSQL offers several row locking strengths. Select the weakest compatible with the need.

## 17.3 `SKIP LOCKED`

For a work queue:

```sql
SELECT id
FROM job
WHERE statut = 'en_attente'
ORDER BY id
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

Multiple workers can thus take work without waiting for the same rows.

This technique nevertheless requires careful design of the queue and recovery after failure.

## 17.4 Deadlock

Transaction A:

```text
verrouille ligne 1
attend ligne 2
```

Transaction B:

```text
verrouille ligne 2
attend ligne 1
```

The DBMS typically detects the cycle and aborts one transaction.

## 17.5 Avoiding Deadlocks

- Lock resources in a stable order;
- Keep transactions short;
- Avoid user interactions during a transaction;
- Plan for retrying transient errors.

## 17.6 Optimistic Locking

An application-level technique involves using a version number:

```sql
UPDATE document
SET contenu = :contenu,
    version = version + 1
WHERE id = :id
  AND version = :version_lue;
```

If no rows are modified, a concurrent transaction has won the race.

---

# 18. Indexes

An index accelerates certain reads at the cost of:

- disk space;
- write cost;
- maintenance;
- additional complexity.

## 18.1 B-tree

This is the most common general-purpose index.

```sql
CREATE INDEX commande_client_idx
ON commande (client_id);
```

It is suitable for many equality and ordering predicates.

## 18.2 Unique Index

```sql
CREATE UNIQUE INDEX client_email_uq
ON client (email);
```

For a business rule requiring uniqueness, a `UNIQUE` constraint is often more expressive.

## 18.3 Composite Index

```sql
CREATE INDEX commande_client_date_idx
ON commande (client_id, date_commande DESC);
```

The order of columns matters.

An index `(client_id, date_commande)` is not equivalent to `(date_commande, client_id)`.

## 18.4 Partial Index — PostgreSQL

```sql
CREATE INDEX commande_impayee_idx
ON commande (client_id)
WHERE statut = 'impaye';
```

Very useful when only a small fraction of rows match the relevant predicate.

## 18.5 Expression Index — PostgreSQL

```sql
CREATE INDEX client_email_lower_idx
ON client (lower(email));
```

A compatible query:

```sql
SELECT id
FROM client
WHERE lower(email) = lower(:email);
```

## 18.6 `INCLUDE` — PostgreSQL

```sql
CREATE INDEX commande_client_idx
ON commande (client_id)
INCLUDE (total, statut);
```

Included columns can enable index-only scans without participating in the search key.

## 18.7 Other PostgreSQL Index Families

- B-tree;
- Hash;
- GiST;
- SP-GiST;
- GIN;
- BRIN.

Examples:

- GIN: searching in JSONB, arrays, full text;
- GiST: geometry, ranges, extensions;
- BRIN: very large tables where values correlate with physical order.

## 18.8 Too Many Indexes Is a Problem

Each `INSERT`, `DELETE`, and often `UPDATE` must maintain the relevant indexes.

Before adding an index:

1. identify an important query;
2. measure its plan;
3. design the index;
4. remeasure;
5. verify the cost on writes and storage.

---

# 19. Execution Plans and Optimization

## 19.1 `EXPLAIN`

PostgreSQL:

```sql
EXPLAIN
SELECT *
FROM commande
WHERE client_id = 42;
```

The plan may show:

- `Seq Scan`;
- `Index Scan`;
- `Index Only Scan`;
- `Bitmap Heap Scan`;
- different join strategies.

## 19.2 `EXPLAIN ANALYZE`

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ...;
```

`ANALYZE` **executes the query in real time**.

Be cautious with:

```sql
DELETE
UPDATE
INSERT
```

A testing technique might be:

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS)
DELETE FROM ...;
ROLLBACK;
```

provided you understand any potential side effects.

## 19.3 Estimating Row Counts

The optimizer selects its plan based on statistics.

An essential indicator is the difference between:

```text
rows estimées
```

and:

```text
actual rows
```

A large discrepancy may indicate:

- insufficient statistics;
- highly correlated data;
- atypical distribution;
- a difficult-to-estimate predicate.

## 19.4 Sargability

A "sargable" condition allows efficient use of an index.

A potentially unfavorable example:

```sql
WHERE EXTRACT(YEAR FROM date_commande) = 2026
```

Often, a range is preferred:

```sql
WHERE date_commande >= DATE '2026-01-01'
  AND date_commande <  DATE '2027-01-01'
```

## 19.5 Avoiding N+1

An ORM might generate:

```text
1 requête pour les commandes
+ 1 requête par client
```

For 1,000 orders, this could result in 1,001 queries.

Solutions:

- join;
- eager loading;
- batch loading;
- specialized query.

## 19.6 Optimizing in the Right Order

1. verify the model's correctness;
2. measure the query;
3. examine the plan;
4. reduce unnecessary data;
5. check indexes;
6. revisit the query;
7. only then consider caching or denormalization.

---

# 20. Security and Access Control

## 20.1 Principle of Least Privilege

An application should not connect using a superuser.

Conceptual example:

```sql
CREATE ROLE app LOGIN PASSWORD '...';
GRANT CONNECT ON DATABASE boutique TO app;
GRANT USAGE ON SCHEMA public TO app;
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE client, commande, ligne_commande
TO app;
```

Details vary by DBMS.

## 20.2 Separating Roles

Examples:

- migration role;
- application role;
- read-only role;
- backup role;
- administrator role.

This limits the impact of a compromised secret.

## 20.3 Secrets

Never place a production password:

- in Git;
- in a Docker image;
- in plaintext in a shared notebook;
- in a URL that will be logged.

Use a secrets manager or an appropriate credentials mechanism.

## 20.4 Encryption in Transit

Use TLS for network connections when the network is not fully trusted.

Especially: **validate the certificate**.

Disabling TLS validation turns encryption into a very incomplete protection against an active attacker.

## 20.5 Encryption at Rest

Can be achieved through multiple layers:

- disk/LUKS;
- encrypted cloud storage;
- native database encryption;
- application-level encryption of certain columns.

The appropriate level depends on the threat model.

## 20.6 Row-Level Security — PostgreSQL

```sql
ALTER TABLE document ENABLE ROW LEVEL SECURITY;
```

Then a policy can limit visible rows based on the session identity or context.

RLS does not exempt you from understanding roles and privileges.

---

# 21. Dynamic SQL and SQL Injection

## 21.1 The Problem

Bad Python code:

```python
sql = f"SELECT * FROM utilisateur WHERE email = '{email}'"
cursor.execute(sql)
```

If `email` contains SQL, the query structure changes.

## 21.2 Parameterizing Values

With the `sqlite3` API:

```python
cursor.execute(
    "SELECT id, email FROM utilisateur WHERE email = ?",
    (email,),
)
```

With a PostgreSQL driver, the placeholder syntax depends on the driver used.

The idea remains the same:

> **values** are transmitted separately from the SQL text.

## 21.3 Parameters and Identifiers

A parameter typically does not represent a table or column name.

Bad reasoning:

```sql
SELECT * FROM ?
```

For a dynamic column name:

- use a whitelist;
- use the driver's SQL composition API.

## 21.4 Dynamic `ORDER BY`

Example of a whitelist:

```python
colonnes_autorisees = {
    "nom": "nom",
    "date": "cree_le",
}

colonne = colonnes_autorisees[tri_demande]
```

Then build only from predefined identifiers.

---

# 22. Schema Migrations

## 22.1 The Schema Is Code

A schema change must be:

- versioned;
- reviewed;
- tested;
- reproducible;
- accompanied by a rollback or recovery strategy.

Common tools:

- Alembic;
- Flyway;
- Liquibase;
- framework migrations.

## 22.2 Migration Compatible with Multiple Application Versions

For a zero-downtime deployment, a migration often follows the strategy:

```text
expand -> migrate -> contract
```

### Expand

Add a new structure compatible with the old code.

### Migrate

Copy or transform the data.

### Contract

Once all code is migrated, remove the old structure.

## 22.3 Example: Renaming a Column Without Downtime

Instead of a brute-force rename:

1. add the new column;
2. deploy code writing to both columns;
3. backfill;
4. switch to reading the new column;
5. stop writing to the old column;
6. remove the old column in a future migration.

## 22.4 Long Migrations

A DDL operation can:

- lock a table;
- rewrite a table;
- generate significant WAL/binlog;
- saturate I/O.

Always test major migrations on realistic volumes.

---

# 23. Backup, Restore, and Disaster Recovery

## 23.1 An Unrestored Backup Is Not a Verified Backup

Regularly test the restoration.

## 23.2 Logical PostgreSQL Backup

```bash
pg_dump -Fc -d boutique -f boutique.dump
```

Restoration:

```bash
createdb boutique_restoree
pg_restore -d boutique_restoree boutique.dump
```

## 23.3 Cluster Backup

For large-scale scenarios requiring precise recovery, physical mechanisms and WAL archiving become important.

## 23.4 RPO and RTO

### RPO — Recovery Point Objective

Maximum amount of data acceptable to lose.

Example:

```text
RPO = 5 minutes
```

### RTO — Recovery Time Objective

Maximum acceptable time to restore service.

```text
RTO = 30 minutes
```

The backup strategy must flow from these objectives, not the other way around.

## 23.5 PITR

**Point-in-Time Recovery** allows restoring a state and replaying the log to a specific point in time.

Common case:

```text
DELETE accidentel à 14:32:18
```

You can restore up to just before this operation if the backup and log chain is complete.

## 23.6 Back up what surrounds the database

- roles;
- configuration;
- secrets required for restoration;
- procedures;
- extensions;
- DBMS version;
- infrastructure scripts.

---

# 24. Replication, high availability, and partitioning

## 24.1 Replication is not backup

If a user executes:

```sql
DELETE FROM client;
```

the deletion may be immediately replicated.

Replication improves availability; it does not replace historical backups.

## 24.2 Physical replication

A replica reproduces the primary server's physical state according to the DBMS mechanisms.

Use cases:

- high availability;
- read-only replicas;
- failover.

## 24.3 Logical replication

Replicates logical modifications of selected objects.

It can be useful for:

- migrations;
- data subsets;
- integrations;
- certain upgrades.

## 24.4 High availability

An HA system must handle:

- failure detection;
- election/promotion;
- client routing;
- split-brain prevention;
- reconnection;
- observability.

"Two PostgreSQL servers" does not suffice for a complete HA solution.

## 24.5 Partitioning

A large table can be split into partitions.

PostgreSQL example:

```sql
CREATE TABLE evenement (
    id BIGINT NOT NULL,
    cree_le TIMESTAMPTZ NOT NULL,
    payload JSONB
) PARTITION BY RANGE (cree_le);
```

Then:

```sql
CREATE TABLE evenement_2026_08
PARTITION OF evenement
FOR VALUES FROM ('2026-08-01') TO ('2026-09-01');
```

Partitioning is useful for specific volumes and lifecycles, but does not automatically accelerate all queries.

---

# 25. Observability and maintenance

## 25.1 Key metrics

- p50/p95/p99 latency;
- queries per second;
- active connections;
- cache hit rate;
- I/O;
- table and index sizes;
- long-running transactions;
- locks;
- deadlocks;
- replication lag;
- checkpoint duration;
- available storage.

## 25.2 Connections

A DBMS connection carries a cost.

A web application typically uses a **connection pool**.

Sizing is not:

```text
plus de connexions = plus de performances
```

Too many connections can increase:

- memory usage;
- contention;
- scheduling costs.

## 25.3 Long-running transactions

They may hold:

- locks;
- dead row versions;
- resources;
- logs.

A transaction should not remain open while a user thinks about a form.

## 25.4 PostgreSQL: `VACUUM`

MVCC creates dead row versions.

PostgreSQL uses `VACUUM`, typically automatically triggered by **autovacuum**, to reclaim space and maintain internal invariants.

Do not disable autovacuum as a general "optimization."

## 25.5 `ANALYZE`

Updates statistics used by the optimizer.

```sql
ANALYZE commande;
```

Autovacuum can also trigger automatic analysis.

## 25.6 Slow queries

Procedure:

1. collect the query and representative parameters;
2. measure;
3. read the execution plan;
4. examine data volumes;
5. check statistics;
6. verify indexes;
7. inspect concurrency;
8. optimize;
9. remeasure.

---

# 26. PostgreSQL, MySQL, and SQLite: useful differences

## 26.1 PostgreSQL

PostgreSQL is a rich general-purpose client/server relational DBMS.

Common advantages:

- advanced SQL;
- robust MVCC;
- extensible types;
- JSONB;
- numerous index types;
- extensions;
- logical replication;
- advanced constraints.

As of August 29, 2026, the current stable version is **PostgreSQL 18.6**, released August 13, 2026. PostgreSQL 19 is still in development/beta.

PostgreSQL 18 notably introduced or enhanced:

- an asynchronous I/O subsystem;
- B-tree skip scans;
- `uuidv7()`;
- virtual generated columns;
- OAuth authentication.

## 26.2 MySQL

MySQL currently uses two release branches:

- **LTS**, for long-term stability;
- **Innovation**, for regular feature releases.

In 2026:

- MySQL 8.4 is the LTS branch;
- MySQL 9.x is the Innovation branch.

Therefore, avoid choosing a version solely because its number is higher: the lifecycle policy must align with the project's needs.

## 26.3 SQLite

SQLite is an embedded library: there is no mandatory separate server.

```text
application -> bibliothèque SQLite -> fichier .db
```

It is ideal for:

- desktop applications;
- mobile;
- application data files;
- testing;
- small single-instance services;
- CLI tools.

As of August 29, 2026, the stable version is **SQLite 3.53.4**, released on July 24, 2026.

SQLite 3.53 notably fixed the WAL reset bug and enhanced `ALTER TABLE`.

## 26.4 SQLite is not "a small PostgreSQL"

Notable differences:

- dynamic typing with type affinity;
- file-specific concurrency model;
- different feature set;
- different DDL and available functions.

An application tested only with SQLite may behave differently in production on PostgreSQL.

## 26.5 Choosing

| Need | Often Relevant Choice |
|---|---|
| General web application | PostgreSQL / MySQL |
| Local embedded database | SQLite |
| Advanced SQL and extensions | PostgreSQL |
| Existing MySQL ecosystem | MySQL |
| Simple unit tests | SQLite, with caution if production uses another DBMS |

The choice must remain grounded in concrete needs.

---

# 27. Python and Relational Databases

## 27.1 DB-API and Transactional Context

Modern SQLite example:

```python
import sqlite3

with sqlite3.connect("app.db") as connexion:
    connexion.execute("PRAGMA foreign_keys = ON")

    connexion.execute(
        """
        CREATE TABLE IF NOT EXISTS utilisateur (
            id INTEGER PRIMARY KEY,
            email TEXT NOT NULL UNIQUE,
            nom TEXT NOT NULL
        )
        """
    )

    connexion.execute(
        "INSERT INTO utilisateur (email, nom) VALUES (?, ?)",
        ("ada@example.org", "Ada"),
    )
```

The `with` block simplifies commit/rollback management based on the API's behavior.

## 27.2 Explicitly Enable SQLite Foreign Keys

Depending on the configuration, it is prudent to verify:

```python
connexion.execute("PRAGMA foreign_keys = ON")
```

before relying on referential integrity.

## 27.3 Reading Rows

```python
connexion.row_factory = sqlite3.Row

curseur = connexion.execute(
    "SELECT id, email, nom FROM utilisateur ORDER BY id"
)

for ligne in curseur:
    print(ligne["id"], ligne["email"], ligne["nom"])
```

## 27.4 Parameters

Correct:

```python
connexion.execute(
    "SELECT id FROM utilisateur WHERE email = ?",
    (email,),
)
```

Incorrect:

```python
connexion.execute(
    f"SELECT id FROM utilisateur WHERE email = '{email}'"
)
```

## 27.5 Explicit Transactions

For significant business logic, make the transaction boundary visible in the code.

Pseudocode:

```python
with transaction():
    reserver_stock()
    creer_commande()
    enregistrer_paiement()
```

Avoid scattering `commit()` calls within internal business functions: this makes atomicity difficult to reason about.

## 27.6 PostgreSQL in Python

Common drivers:

- Psycopg;
- asyncpg for certain asynchronous use cases;
- transitively via SQLAlchemy.

The choice depends on the synchronous/asynchronous model and architecture.

---

# 28. ORM and Explicit SQL

## 28.1 What is an ORM for?

An ORM can provide:

- object ↔ row mapping;
- unit of work management;
- SQL generation;
- relationships;
- migrations via associated tools.

Examples:

- SQLAlchemy;
- Django ORM;
- Hibernate;
- Entity Framework.

## 28.2 An ORM does not eliminate the need to understand SQL

Without relational knowledge, one risks:

- N+1;
- non-sargable queries;
- overly long transactions;
- poor indexing;
- unintended bulk loads;
- concurrency inconsistencies.

## 28.3 SQLAlchemy 2.x: Conceptual Style

```python
from sqlalchemy import select

stmt = (
    select(Client)
    .where(Client.actif.is_(True))
    .order_by(Client.nom)
)
```

It is important to know how to inspect the generated SQL and the query plan.

## 28.4 When to Write Explicit SQL?

- analytical queries;
- complex window functions;
- bulk operations;
- targeted optimization;
- use of DBMS extensions;
- migrations.

ORM and explicit SQL are not mutually exclusive approaches.

---

# 29. Application Architecture and Best Practices

## 29.1 The Database Should Protect Its Invariants

Do not rely solely on:

```text
if valeur_valide:
    INSERT ...
```

Also include in the schema:

- `NOT NULL`;
- `UNIQUE`;
- foreign keys;
- `CHECK`;
- more advanced constraints if the DBMS supports them.

## 29.2 Avoid Unnecessary Distributed Transactions

A local SQL transaction is robust.

An operation that must modify:

- PostgreSQL;
- a broker;
- an external service;

cannot simply assume a common `COMMIT` exists.

A common pattern is the **Transactional Outbox**:

```text
transaction SQL :
    données métier
    + événement outbox

puis :
    worker publie l'événement
```

## 29.3 Idempotency

For payments or APIs:

```text
idempotency_key UNIQUE
```

can allow the base to participate in protection against double processing.

## 29.4 Timestamps

For absolute server-side timestamps, PostgreSQL often uses:

```sql
TIMESTAMPTZ
```

Storing and comparing timestamps correctly is preferable to arbitrarily manipulating timezone strings.

## 29.5 Money

Prefer:

```sql
NUMERIC(12, 2)
```

or an integer representation in the smallest unit according to the domain.

Avoid using binary floating point for exact financial values.

## 29.6 Logical Deletion

Pattern:

```sql
deleted_at TIMESTAMPTZ NULL
```

It provides audit benefits but also incurs costs:

- all queries must handle the status;
- uniqueness constraints become more complex;
- data continues to occupy space;
- it does not replace a proper retention policy.

## 29.7 Audit

Depending on requirements:

- `created_at`, `updated_at` columns;
- event table;
- application logs;
- native audit/extension;
- CDC.

Be cautious about GDPR and data minimization in logs.

## 29.8 Database per Service?

In a microservices architecture, "database per service" primarily means **data ownership**.

This does not necessarily require a separate physical instance per microservice from day one.

The challenge is to prevent a service from directly modifying another service's private tables.

---

# 30. Practical Exercises

# Lab 1 — Design a Relational Model

Design the schema for a library with:

- authors;
- books;
- copies;
- members;
- loans.

Minimum constraints:

- ISBN must be unique when present;
- a copy belongs to a book;
- a loan has a start date;
- the return date cannot precede the start date.

Deliverables:

1. diagram;
2. tables;
3. keys;
4. constraints;
5. justification of normalization.

---

# Lab 2 — DDL and Constraints

Create the schema from Lab 1 in SQL.

Deliberately test:

- duplicate key;
- non-existent foreign key;
- `NULL` disallowed;
- violated `CHECK` constraint.

Document the resulting errors.

---

# Lab 3 — SQL Queries

Write queries to produce:

- all available books;
- all active loans;
- the number of loans per member;
- the top five most borrowed books;
- members with no loans;
- overdue loans.

Use at least:

- `JOIN`;
- `LEFT JOIN`;
- `GROUP BY`;
- `HAVING`;
- `EXISTS`.

---

# Lab 4 — Normalization

Start with the table:

```text
commande(
    commande_id,
    date,
    client_email,
    client_nom,
    produit_1,
    quantite_1,
    produit_2,
    quantite_2,
    ...
)
```

Gradually transform it to 3NF.

For each transformation:

- identify the anomaly;
- identify the functional dependency;
- explain the new table.

---

# Lab 5 — Concurrent Transactions

Open two SQL sessions.

Reproduce a stock reservation scenario:

```text
stock initial = 1
```

Both sessions attempt to reserve the last item.

Study:

- naive behavior;
- `SELECT ... FOR UPDATE`;
- conditional update:

```sql
UPDATE produit
SET stock = stock - 1
WHERE id = :id
  AND stock > 0;
```

Compare the strategies.

---

# Lab 6 — Isolation

With two PostgreSQL connections, experiment with:

- `READ COMMITTED`;
- `REPEATABLE READ`;
- `SERIALIZABLE`.

Observe snapshots and deliberately cause at least one serialization error.

Then write an application-level retry mechanism.

---

# Lab 7 — Indexes and `EXPLAIN`

Create a table containing at least hundreds of thousands of rows.

Compare:

```sql
SELECT ... WHERE client_id = ...;
```

before and after:

```sql
CREATE INDEX ...;
```

Measure:

- time;
- scan type;
- buffers;
- estimate vs actual rows.

Then test a multicolumn index.

---

# Lab 8 — SQL Injection

Write a deliberately vulnerable small application that constructs a query via concatenation.

Without exploiting external systems:

1. demonstrate locally why query structure can be altered;
2. replace with parameters;
3. create a dynamic `ORDER BY` with a whitelist;
4. add an automated test.

---

# Lab 9 — Zero-Downtime Migration

Initial situation:

```text
utilisateur.nom_complet
```

New target:

```text
utilisateur.prenom
utilisateur.nom
```

Design a `expand -> migrate -> contract` migration compatible with two simultaneously deployed application versions.

---

# Lab 10 — Backup and Restoration

With PostgreSQL:

1. create a database;
2. insert data;
3. perform a `pg_dump`;
4. deliberately delete the test database;
5. restore into a new database;
6. verify data and constraints.

Write a reproducible procedure.

---

# Lab 11 — SQLite in Python

Create a local Python application managing:

- users;
- projects;
- tasks.

Constraints:

- foreign keys enabled;
- all queries parameterized;
- at least one multi-statement transaction;
- automated tests;
- backup of the `.db` file outside of uncontrolled concurrent execution.

---

# Lab 12 — Audit of an Existing Database

For a demonstration database, produce a report containing:

- schema;
- missing constraints;
- unnecessary or candidate indexes;
- slow queries;
- excessive privileges;
- backup strategy;
- RPO/RTO;
- migrations;
- concurrency points;
- prioritized recommendations.

---

# Final Project — Mini Order System

Build an order application with:

```text
client
adresse
produit
commande
ligne_commande
paiement
stock
```

## Functional Constraints

- unique client email;
- strictly positive price;
- positive ordered quantity;
- consistent total;
- never negative stock;
- an order has a status history;
- a payment has an idempotency key.

## SQL Requirements

The project must use:

- PK/FK;
- `UNIQUE`;
- `CHECK`;
- transactions;
- at least one window function;
- a CTE;
- a multicolumn index;
- `EXPLAIN ANALYZE`;
- a migration;
- a non-superuser application role.

## Concurrency

Two concurrent orders must not be able to sell the last unit of a product twice.

The solution must clearly explain the chosen strategy:

- pessimistic locking;
- conditional atomic update;
- serializable isolation;
- another correctly justified strategy.

## Operations

Document:

- backup;
- restoration;
- monitoring;
- secret rotation;
- migration;
- failover testing.

---

# Design Checklist

Before validating a schema:

- [ ] Each table represents a clear concept.
- [ ] Each table has an appropriate key.
- [ ] Business foreign keys are present.
- [ ] Mandatory columns use `NOT NULL`.
- [ ] Simple rules use `CHECK`/`UNIQUE` where relevant.
- [ ] Data types match the domain.
- [ ] Financial values are not stored in binary floats without justification.
- [ ] `NULL` has a clear meaning.
- [ ] Normalization is sufficient.
- [ ] Any denormalization is measured and documented.

# Query Checklist

- [ ] Columns are explicit rather than `SELECT *` when it constitutes an application API.
- [ ] User values are parameterized.
- [ ] Joins do not unintentionally multiply rows.
- [ ] `NULL` handling is correct.
- [ ] Order is explicitly defined if the application depends on it.
- [ ] Pagination is appropriate for the volume.
- [ ] A slow query has been measured with an execution plan.

# Transactional Checklist

- [ ] Transaction boundaries correspond to a business operation.
- [ ] Transactions remain short.
- [ ] Isolation level is understood.
- [ ] Serialization/lock errors can be retried when necessary.
- [ ] Concurrent access to the same invariant has been tested.
- [ ] No long user calls occur with open locks.

# Production Checklist

- [ ] The application does not use a superuser.
- [ ] TLS is enabled when necessary and certificates are validated.
- [ ] Secrets are not stored in Git.
- [ ] Backups are automatic.
- [ ] Restoration is tested.
- [ ] RPO and RTO are defined.
- [ ] Migrations are versioned.
- [ ] Slow queries are observable.
- [ ] Connections are limited/pooled.
- [ ] Replication is not confused with backups.
- [ ] Disk space is monitored.
- [ ] Database version remains supported and patched.

---

# Common Mistakes

## "A primary key is sufficient to guarantee business logic"

False. A primary key only guarantees its own identity.

If an email must be unique:

```sql
UNIQUE (email)
```

is still necessary.

## "Constraints slow down the database, I'll handle them in Python"

An application may have multiple write paths, versions, or clients. The database is the last common point capable of protecting integrity.

## “`SELECT *` is always bad”

Not necessarily in interactive exploration or certain internal operations. It becomes problematic when it implicitly defines the data contract of an application.

## "Adding an index always makes the database faster"

False. It speeds up certain accesses and slows down writes/maintenance.

## “`SERIALIZABLE` prevents all errors without extra effort”

False. A serializable level may intentionally roll back a concurrent transaction: the application must be prepared to handle retries.

## "A replica is a backup"

False. Logical errors are also replicated.

## "SQLite does not support foreign keys"

SQLite does support foreign keys, but their activation and configuration must be correctly verified in the environment used.

## "NoSQL replaces relational databases at scale"

There is no general rule. Modern relational systems operate at a very large scale, and the choice depends on the problem.

---

# Glossary

**ACID**  
Atomicity, Consistency, Isolation, Durability.

**B-tree**  
A general-purpose ordered index structure.

**Cardinality**  
Number of rows in a set or multiplicity of a relationship, depending on context.

**CTE**  
Common Table Expression, a named subquery introduced by `WITH`.

**DDL**  
Data Definition Language: schema definition.

**DML**  
Data Manipulation Language: data manipulation.

**Foreign key**  
Constraint linking a value to a key in another relation.

**Index-only scan**  
Plan that can answer a query primarily from the index, provided tuple visibility and the DBMS allow it.

**MVCC**  
Multi-Version Concurrency Control.

**Normalization**  
Process of structuring to reduce problematic dependencies and redundancies.

**PITR**  
Point-In-Time Recovery.

**RPO**  
Recovery Point Objective.

**RTO**  
Recovery Time Objective.

**Sargable**  
Predicate that allows the optimizer to effectively use an appropriate access structure.

**SGBD / DBMS**  
Database Management System.

**Tuple**  
Row in relational terminology.

**WAL**  
Write-Ahead Log, a journal used notably for durability and replication in PostgreSQL.

---

# References

## Standard SQL

- ISO/IEC 9075-1:2023 — SQL/Framework: <https://www.iso.org/standard/76583.html>

## PostgreSQL

- PostgreSQL Documentation: <https://www.postgresql.org/docs/current/>
- PostgreSQL 18.6: <https://www.postgresql.org/docs/release/18.6/>
- Concurrency Control/MVCC: <https://www.postgresql.org/docs/current/mvcc.html>
- Index: <https://www.postgresql.org/docs/current/indexes.html>
- `EXPLAIN`: <https://www.postgresql.org/docs/current/using-explain.html>
- Backup: <https://www.postgresql.org/docs/current/backup.html>

## MySQL

- MySQL 8.4 Reference Manual: <https://dev.mysql.com/doc/refman/8.4/en/>
- LTS / Innovation Model: <https://dev.mysql.com/doc/refman/8.4/en/mysql-releases.html>

## SQLite

- Documentation: <https://www.sqlite.org/docs.html>
- Version history: <https://www.sqlite.org/changes.html>
- Foreign keys: <https://www.sqlite.org/foreignkeys.html>
- Transactions: <https://www.sqlite.org/lang_transaction.html>

---

# Conclusion

Relational databases remain a major foundation of information systems because they combine:

- a rigorous data model;
- strong constraints;
- a powerful declarative language;
- transactions;
- fine-grained concurrency control;
- decades of optimization and tooling.

The essential skill is not to memorize all the variations of SQL syntax. It consists in being able to reason about:

```text
modèle
  -> contraintes
  -> requêtes
  -> transactions
  -> concurrence
  -> performances
  -> exploitation
```

A good relational schema makes invalid states difficult to represent, a good SQL clearly expresses intent, and a good implementation considers backup, security, and concurrency as system properties from the very beginning of the design.
