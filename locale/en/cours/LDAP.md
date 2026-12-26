---
schema_version: 1
uid: 01M02EX5B81E8SSYQTXK59QGPH
titre: LDAP
aliases:
- OpenLDAP
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- annuaire
- ldap
- openldap
- administration-systeme
resume: 'Complete course on LDAPv3 and OpenLDAP: DIT, DN, schemas, filters, LDIF, TLS/SASL, ACL, passwords, replication, backup, monitoring, and application integration.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-05-22
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B8BJXXVVE3N14WEJ3R
empreinte_source: 518ae6886c90df76f3a6726ec3adcc1c
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 18 — Annuaire LDAP|18]].

# LDAP and OpenLDAP

> [!abstract] Objective
> Understand LDAPv3 and use OpenLDAP: directory tree, DN and schemas, filters and LDIF, TLS and SASL, access control, password policies, replication, backup and monitoring, then integrate the directory into applications and identity federations.

See also: [[OAuth OpenID]], [[InetOrgPerson]], [[Pyramid]], [[Sécurité avancée sous Linux]], [[Postfix]].

LDAP stands for **Lightweight Directory Access Protocol**. LDAPv3 is a standard protocol for querying and modifying a **directory service**.

A directory is not simply a SQL database exposed differently. It is particularly well-suited for data that is:

- highly structured;
- organized hierarchically;
- frequently read;
- shared among many applications;
- associated with identities, groups, machines, services, or policies.

Classic examples:

- user directory of an organization;
- address book;
- groups and roles;
- machine inventory;
- authentication parameters;
- identity backend for a SSO server.

> [!important]
> LDAP is a **directory protocol**, not a modern SSO protocol. For a web application, it is often preferable to expose identity via **OpenID Connect** and let the Identity Provider query LDAP in the background. See [[OAuth OpenID]].

## Reference Versions in 2026

As of August 29, 2026:

- **OpenLDAP 2.6.14** is the **LTS** branch;
- **OpenLDAP 2.7.0** is the **Feature Release** branch;
- LDAPv3 remains primarily defined by the RFC 4510–4519 family.

For a production server, the version provided and maintained by the distribution is generally the simplest choice. It is important to distinguish the *upstream* OpenLDAP version from the version maintained by Debian, Ubuntu, Red Hat, etc.

# Table of Contents

1. [[#1. Understanding a Directory Service]]
2. [[#2. The LDAP Model]]
3. [[#3. DIT, DN, RDN, and Attributes]]
4. [[#4. LDAP Schemas]]
5. [[#5. LDAP Operations]]
6. [[#6. Search with LDAP]]
7. [[#7. The LDIF format]]
8. [[#8. OpenLDAP installation]]
9. [[#9. cn=config and dynamic configuration]]
10. [[#10. Build a proper directory]]
11. [[#11. Manage users and groups]]
12. [[#12. LDAP Authentication]]
13. [[#13. TLS, StartTLS, and LDAPS]]
14. [[#14. Access Control Lists (ACLs)]]
15. [[#15. Passwords and Password Policies]]
16. [[#16. Indexes and Performance]]
17. [[#17. Uniqueness Constraints and Integrity]]
18. [[#18. Extending the Schema and Managing OIDs]]
19. [[#19. Syncrepl replication]]
20. [[#20. Backup and restoration]]
21. [[#21. Monitoring and diagnostics]]
22. [[#22. High availability and lloadd]]
23. [[#23. Linux Integration, Applications, and SSO]]
24. [[#24. LDAP in a Python Application]]
25. [[#25. Security and Hardening]]
26. [[#26. Migrating from an Old OpenLDAP]]
27. [[#27. Practical Exercises]]
28. [[#28. Final Project]]
29. [[#29. Production Checklist]]
30. [[#30. RFCs and References]]

# 1. Understanding a Directory Service

## 1.1 Directory vs Relational Database

A relational database primarily organizes data in tables linked to each other. LDAP organizes entries in a **tree structure**, the **DIT** (*Directory Information Tree*).

| Need | LDAP | Relational DBMS |
|---|---:|---:|
| Identity search | Excellent | Possible |
| Frequent reading | Excellent | Excellent |
| Natural hierarchy | Native | To model |
| Complex transactions | Limited | Excellent |
| Analytical aggregations | Low | Excellent |
| Arbitrary joins | No | Yes |
| Standard identity schema | Yes | Not imposed |
| Directory replication | Native by server | Variable |

LDAP is therefore not a universal replacement for PostgreSQL or MariaDB.

## 1.2 When LDAP is Relevant

LDAP is relevant when the same identity needs to be recognized by multiple systems:

```text
                       +------------------+
                       |   Identity       |
                       |   Provider       |
                       +---------+--------+
                                 |
                              LDAP
                                 |
                +----------------+----------------+
                |                                 |
        +-------v-------+                 +-------v-------+
        |   OpenLDAP    |                 | Replica LDAP  |
        +-------+-------+                 +---------------+
                |
       +--------+--------+----------------+
       |                 |                |
+------v------+   +------v------+  +------v------+
| application |   | Unix/PAM    |  | outils     |
| métier      |   | NSS         |  | internes   |
+-------------+   +-------------+  +-------------+
```

## 1.3 When LDAP Is Not the Best Choice

Avoid using LDAP as:

- a general business database;
- storage for large blobs;
- an analytical engine;
- a message queue;
- a direct replacement for OAuth 2.0/OIDC;
- secret storage without a dedicated architecture.

# 2. The LDAP Model

LDAPv3 defines a set of complementary models:

- **information model**: entries, attributes, schemas;
- **naming model**: DN and RDN;
- **functional model**: Search, Add, Modify, Delete, Bind…;
- **security model**: authentication, authorization, TLS, SASL.

An LDAP entry is a set of attributes identified by a DN.

Conceptual example:

```ldif
dn: uid=ada,ou=people,dc=example,dc=org
objectClass: inetOrgPerson
uid: ada
cn: Ada Lovelace
sn: Lovelace
givenName: Ada
mail: ada@example.org
```

# 3. DIT, DN, RDN, and Attributes

## 3.1 DIT

The **DIT** is the logical tree of entries.

```mermaid
graph TD
  A["dc=example,dc=org"]
  B["ou=people"]
  C["ou=groups"]
  D["uid=ada"]
  E["uid=grace"]
  F["cn=admins"]
  G["cn=developers"]
  A --> B
  A --> C
  B --> D
  B --> E
  C --> F
  C --> G
```

## 3.2 Distinguished Name

The **DN** identifies an entry in the DIT:

```text
uid=ada,ou=people,dc=example,dc=org
```

It is composed of multiple **RDN** (*Relative Distinguished Names*).

For the previous entry:

```text
RDN = uid=ada
parent = ou=people,dc=example,dc=org
DN = uid=ada,ou=people,dc=example,dc=org
```

The DN is not simply a concatenation of strings: escaping and normalization rules apply. LDAP libraries should be used to construct or parse DNs when values come from users.

## 3.3 Single- and Multi-Valued Attributes

An LDAP attribute can be multi-valued:

```ldif
cn: Jean Dupont
cn: Jean P. Dupont
cn: Dr Jean Dupont
```

Therefore, an LDAP entry should not be mentally modeled as a dictionary `key -> string`, but rather as:

```text
attribut -> ensemble ordonné ou non de valeurs selon les usages
```

## 3.4 `uid` Is Not Automatically Unique

The `uid` attribute is often used as a login identifier, but the LDAP protocol does not require a `uid` value to be globally unique across the entire DIT.

To achieve a true uniqueness constraint in OpenLDAP, use the **unique** overlay and choose its scope.

# 4. LDAP Schemas

A schema defines:

- **attribute types**;
- **object classes**;
- syntaxes;
- matching rules;
- inheritance relationships;
- `MUST` and `MAY` attributes.

## 4.1 STRUCTURAL, AUXILIARY, and ABSTRACT Classes

An objectClass can be:

- **ABSTRACT**: serves as a base for other classes;
- **STRUCTURAL**: represents the primary nature of the entry;
- **AUXILIARY**: adds supplementary attributes.

An entry has a consistent chain of structural classes and can receive multiple auxiliary classes.

## 4.2 `person`, `organizationalPerson`, `inetOrgPerson`

The standard hierarchy is:

```text
top
└── person
    └── organizationalPerson
        └── inetOrgPerson
```

`inetOrgPerson` therefore inherits from previous classes. In an LDIF, it is usually sufficient to write:

```ldif
objectClass: inetOrgPerson
```

The server knows the schema inheritance.

See also [[InetOrgPerson]].

## 4.3 MUST and MAY

Simplified example:

```schema
objectclass ( 2.5.6.6
    NAME 'person'
    SUP top
    STRUCTURAL
    MUST ( sn $ cn )
    MAY ( userPassword $ telephoneNumber $ seeAlso $ description ) )
```

`MUST` means the attribute must be present. `MAY` means it is allowed but optional.

## 4.4 OIDs

Schema definitions use **Object Identifiers** (OIDs) that are unique.

Example:

```text
1.3.6.1.4.1.<PEN>.<branche>.<objet>
```

The prefix `1.3.6.1.4.1` corresponds to **Private Enterprise Numbers** (PENs) from IANA.

> [!warning]
> Never choose an arbitrary PEN like `77777` for a published or production schema just because it seems free. Check the registry and request your own PEN, as allocation is free.

# 5. LDAP Operations

The main LDAPv3 operations are:

- **Bind**: establish an authentication identity;
- **Unbind**: properly terminate the session;
- **Search**: search for entries;
- **Compare**: test a value;
- **Add**: add an entry;
- **Delete**: delete an entry;
- **Modify**: modify attributes;
- **Modify DN**: rename or move an entry;
- **Extended Operation**: generic extension, such as StartTLS or Password Modify.

The OpenLDAP command is not the protocol itself:

| Operation | Current tool |
|---|---|
| Search | `ldapsearch` |
| Add | `ldapadd` |
| Modify | `ldapmodify` |
| Delete | `ldapdelete` |
| Modify DN | `ldapmodrdn` |
| Password Modify | `ldappasswd` |
| Who am I? | `ldapwhoami` |

# 6. Search with LDAP

## 6.1 Base and scope

A search typically includes:

- a **base DN**;
- a **scope**;
- a **filter**;
- a list of attributes to return.

The main scopes are:

```text
base      : l'entrée de base uniquement
one       : enfants directs
sub       : tout le sous-arbre
children  : descendants, sans l'entrée de base
```

Example:

```bash
ldapsearch -LLL -x \
  -H ldap://127.0.0.1 \
  -b 'ou=people,dc=example,dc=org' \
  -s sub \
  '(objectClass=inetOrgPerson)' \
  uid cn mail
```

## 6.2 LDAP filters

Basic syntax:

```text
(uid=ada)
(mail=*@example.org)
(&(objectClass=inetOrgPerson)(uid=ada))
(|(uid=ada)(uid=grace))
(!(accountStatus=disabled))
```

A more complete filter:

```text
(&(objectClass=inetOrgPerson)(|(uid=ada)(mail=ada@example.org)))
```

## 6.3 Never concatenate user filters

Bad:

```python
filterstr = f"(uid={username})"
```

A value controlled by the user must be **escaped according to LDAP filter syntax**. An LDAP injection is not an SQL injection, but the defense principle is similar.

With `ldap3`:

```python
from ldap3.utils.conv import escape_filter_chars

safe_uid = escape_filter_chars(username)
filterstr = f"(uid={safe_uid})"
```

## 6.4 Paginated search

Servers often impose a size limit. For large directories, prefer the **Simple Paged Results** control rather than indefinitely increasing `sizelimit`.

# 7. The LDIF format

LDIF stands for **LDAP Data Interchange Format** and is defined by RFC 2849.

It is used to:

- import/export entries;
- describe modifications;
- logically back up data;
- version configuration or schema changes.

## 7.1 Add an entry

```ldif
dn: uid=ada,ou=people,dc=example,dc=org
objectClass: inetOrgPerson
uid: ada
cn: Ada Lovelace
sn: Lovelace
givenName: Ada
mail: ada@example.org
```

## 7.2 Modify an entry

```ldif
dn: uid=ada,ou=people,dc=example,dc=org
changetype: modify
replace: mail
mail: ada.lovelace@example.org
-
add: description
description: Compte de démonstration
```

The dash `-` separates modifications for the same entry.

## 7.3 Delete an attribute

```ldif
dn: uid=ada,ou=people,dc=example,dc=org
changetype: modify
delete: telephoneNumber
```

## 7.4 Base64 in LDIF

A line using `::` contains a Base64-encoded value:

```ldif
description:: w4l0dWRlIGLDqW7DqWZpY2U=
```

Base64 **is not encryption**.

# 8. OpenLDAP installation

Exact commands depend on the distribution. On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install slapd ldap-utils
```

Service status:

```bash
systemctl status slapd
```

Enable at boot if necessary:

```bash
sudo systemctl enable --now slapd
```

On Debian/Ubuntu, the assistant can be restarted with:

```bash
sudo dpkg-reconfigure slapd
```

Carefully choose:

- the suffix, for example `dc=example,dc=org`;
- the organization name;
- administrative secrets;
- backup policy;
- TLS strategy.

> [!warning]
> Avoid building a new DIT from a legal name or organizational chart if those change frequently. A suffix based on a stable domain is generally more durable.

# 9. cn=config and dynamic configuration

Modern OpenLDAP primarily uses the **runtime** configuration `cn=config`.

`cn=config` is not "the name of the configuration directory." It is a **special configuration DIT**, persisted by `slapd` in LDIF files managed by the server.

## 9.1 Read local configuration

The Unix interface `ldapi:///` combined with SASL EXTERNAL generally allows administering `cn=config` locally without sending a password:

```bash
sudo ldapsearch -Q -LLL \
  -Y EXTERNAL \
  -H ldapi:/// \
  -b cn=config dn
```

## 9.2 Find the MDB base

Do not assume it is always named `{1}mdb`:

```bash
sudo ldapsearch -Q -LLL \
  -Y EXTERNAL \
  -H ldapi:/// \
  -b cn=config \
  '(olcDatabase=*)' \
  dn olcDatabase olcSuffix
```

The indices `{0}`, `{1}`, etc., depend on the actual configuration.

## 9.3 Modify `cn=config`

Prepare an LDIF:

```ldif
dn: olcDatabase={1}mdb,cn=config
changetype: modify
replace: olcSizeLimit
olcSizeLimit: 5000
```

Then, **after replacing the DN with the one discovered on the server**:

```bash
sudo ldapmodify -Q -Y EXTERNAL -H ldapi:/// -f change.ldif
```

> [!danger]
> Do not directly edit `slapd.d` internal files with an editor while `slapd` manages them. Use LDAP (`ldapmodify`) or the intended tools for offline restoration.

# 10. Build a proper directory

## 10.1 A simple structure

```text
dc=example,dc=org
├── ou=people
├── ou=groups
├── ou=services
└── ou=policies
```

LDIF:

```ldif
dn: dc=example,dc=org
objectClass: top
objectClass: dcObject
objectClass: organization
dc: example
o: Example Organization

dn: ou=people,dc=example,dc=org
objectClass: organizationalUnit
ou: people

dn: ou=groups,dc=example,dc=org
objectClass: organizationalUnit
ou: groups

dn: ou=services,dc=example,dc=org
objectClass: organizationalUnit
ou: services

dn: ou=policies,dc=example,dc=org
objectClass: organizationalUnit
ou: policies
```

## 10.2 Do not copy the organizational chart

A DIT too close to the human organization leads to DN renames with every restructuring.

Prefer sometimes:

```text
ou=people
ou=groups
ou=applications
```

and store organizational information in attributes.

## 10.3 Choose a stable RDN

For a person:

```text
uid=ada,ou=people,dc=example,dc=org
```

is often more stable than:

```text
cn=Ada Lovelace,ou=people,dc=example,dc=org
```

because a full name can change and may contain characters requiring escaping.

# 11. Manage users and groups

## 11.1 `inetOrgPerson`

Minimal example:

```ldif
dn: uid=ada,ou=people,dc=example,dc=org
objectClass: inetOrgPerson
uid: ada
cn: Ada Lovelace
sn: Lovelace
givenName: Ada
mail: ada@example.org
```

`inetOrgPerson` requires `cn` and `sn`, among others. `uid` is here a naming and identification convention for applications.

## 11.2 Adding an Entry

```bash
ldapadd -x \
  -H ldaps://ldap.example.org \
  -D 'cn=admin,dc=example,dc=org' \
  -W \
  -f ada.ldif
```

For remote administration, **TLS is practically mandatory** if a bind secret is used.

## 11.3 Groups

Two common schemas:

### `groupOfNames`

```ldif
dn: cn=developers,ou=groups,dc=example,dc=org
objectClass: groupOfNames
cn: developers
member: uid=ada,ou=people,dc=example,dc=org
member: uid=grace,ou=people,dc=example,dc=org
```

Members are DNs.

### `posixGroup`

Used in some Unix environments with `gidNumber` and optionally `memberUid`.

The choice depends on the clients: it should not be assumed that all software understands the same group classes.

## 11.4 Renaming an Entry

```bash
ldapmodrdn -x \
  -H ldaps://ldap.example.org \
  -D 'cn=admin,dc=example,dc=org' \
  -W \
  'uid=old,ou=people,dc=example,dc=org' \
  'uid=new'
```

Test the impact on references: attributes containing DNs are not necessarily all automatically rewritten.

# 12. LDAP Authentication

## 12.1 Anonymous Bind

A server may allow certain reads anonymously. In production, strongly limit what is visible without authentication.

## 12.2 Simple Bind

**Simple Bind** sends a DN/identifier and a password. The mechanism does not protect the secret against network sniffing.

Therefore, it must be used:

- on `ldapi:///` locally;
- or on a verified TLS session.

Test:

```bash
ldapwhoami -x \
  -H ldaps://ldap.example.org \
  -D 'uid=ada,ou=people,dc=example,dc=org' \
  -W
```

## 12.3 SASL

LDAP can use SASL for various authentication mechanisms.

The most useful local case with OpenLDAP is often:

```bash
sudo ldapwhoami -Q -Y EXTERNAL -H ldapi:///
```

The server can then use the Unix credentials of the local socket.

Other environments may use Kerberos/GSSAPI.

## 12.4 Service DN Bind

An application searching for a user can use a dedicated service account:

```text
uid=app-directory-reader,ou=services,dc=example,dc=org
```

This account must have:

- a distinct password or authentication mechanism;
- strictly necessary read permissions;
- no global administrative rights;
- secret rotation;
- appropriate logging.

# 13. TLS, StartTLS, and LDAPS

LDAP can be protected in two common ways:

### StartTLS

Initial LDAP connection followed by TLS negotiation:

```text
ldap://ldap.example.org:389
            |
         StartTLS
            v
      canal TLS
```

Command requiring successful StartTLS:

```bash
ldapsearch -x -ZZ \
  -H ldap://ldap.example.org \
  -b 'dc=example,dc=org' \
  '(objectClass=*)'
```

### LDAPS

TLS is established from the start:

```bash
ldapsearch -x \
  -H ldaps://ldap.example.org \
  -b 'dc=example,dc=org' \
  '(objectClass=*)'
```

## 13.1 Never Disable Certificate Verification in Production

Bad:

```text
TLS_REQCERT never
```

or any equivalent option bypassing the trust chain.

The certificate must:

- be issued by a CA recognized by the client;
- match the name used to connect to the server;
- normally include this name in the **Subject Alternative Name**;
- be renewed before expiration.

## 13.2 Server-Side TLS Configuration

Conceptual `cn=config` example:

```ldif
dn: cn=config
changetype: modify
replace: olcTLSCertificateFile
olcTLSCertificateFile: /etc/ldap/tls/ldap.example.org.crt
-
replace: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/ldap/tls/ldap.example.org.key
-
replace: olcTLSCACertificateFile
olcTLSCACertificateFile: /etc/ldap/tls/ca.crt
```

Exact paths, permissions, and options depend on the distribution and TLS library used.

## 13.3 Testing TLS

```bash
openssl s_client \
  -connect ldap.example.org:636 \
  -servername ldap.example.org \
  -showcerts
```

For StartTLS LDAP:

```bash
openssl s_client \
  -connect ldap.example.org:389 \
  -starttls ldap \
  -servername ldap.example.org
```

# 14. Access Control Lists (ACLs)

A successful authentication does not automatically grant the right to read or modify everything.

OpenLDAP applies **ACLs**.

## 14.1 Protecting `userPassword`

Conceptual example:

```ldif
olcAccess: to attrs=userPassword
  by self write
  by anonymous auth
  by * none
```

Anonymous users may have the `auth` permission necessary for binding without being able to read the value.

## 14.2 Reading One's Own Profile

```text
to dn.subtree="ou=people,dc=example,dc=org"
  by self read
  by dn.exact="uid=directory-reader,ou=services,dc=example,dc=org" read
  by * none
```

## 14.3 Order of ACLs

OpenLDAP ACLs are evaluated based on their order and their own logic. A too broad ACL placed too early may render subsequent rules ineffective.

Always:

1. document the intention;
2. test with multiple identities;
3. check sensitive attributes separately;
4. version the configuration LDIFs;
5. plan for local administrative access for recovery.

## 14.4 The rootDN Is Not an Ordinary User

The `olcRootDN` of a database has special privileges and is not subject to the normal ACLs of that database.

Never use it as an application account.

# 15. Passwords and Password Policies

## 15.1 Stored Hash vs Network Protection

Two distinct issues:

```text
mot de passe en transit  -> TLS / SASL protège le canal
mot de passe au repos    -> stockage / hash / contrôle d'accès
```

A good hash does not protect a password sent over an unencrypted LDAP connection.

## 15.2 `userPassword`

`userPassword` is a sensitive LDAP attribute. OpenLDAP can store various forms, often prefixed:

```text
{SSHA}...
{CRYPT}...
```

> [!warning]
> Historical quick schemas like SHA-1/SSHA, SHA, or MD5 no longer align with modern password derivation recommendations. Do not claim "SSHA is strong" simply because it is salted.

OpenLDAP offers varying mechanisms and modules depending on the version and distribution, including contrib modules for more modern schemas like Argon2. It is necessary to verify what **the actually deployed package** supports.

In a modern architecture, it may also be preferable to delegate interactive authentication to a dedicated Identity Provider, with LDAP remaining the identity directory.

## 15.3 Generating a hash

`slappasswd` generates a value recognized by the server:

```bash
slappasswd
```

Avoid:

```bash
slappasswd -s 'mot-de-passe-en-clair'
```

as the secret may appear in the shell history or in the process list depending on the context.

## 15.4 Modify password via the dedicated operation

```bash
ldappasswd -x \
  -H ldaps://ldap.example.org \
  -D 'uid=ada,ou=people,dc=example,dc=org' \
  -W \
  -S
```

To allow an administrator to reset another account:

```bash
ldappasswd -x \
  -H ldaps://ldap.example.org \
  -D 'cn=admin,dc=example,dc=org' \
  -W \
  -S \
  'uid=ada,ou=people,dc=example,dc=org'
```

## 15.5 `ppolicy` Overlay

The Password Policy overlay provides features such as:

- minimum/maximum age;
- minimum length;
- history;
- failure counter;
- lockout;
- expiration;
- mandatory change.

It does not replace:

- TLS;
- MFA;
- monitoring;
- upstream anti-brute-force protections;
- context-appropriate password policies.

OpenLDAP 2.7 adds improvements around rehashing passwords during a Simple Bind, but available parameters must be verified in the documentation of the deployed version.

# 16. Indexes and Performance

## 16.1 Why index

An index prevents the server from having to scan a large number of entries for certain searches.

Examples of frequently indexed attributes:

```text
objectClass
uid
mail
entryUUID
```

However, "indexing everything" is a poor strategy:

- disk consumption;
- additional cost during writes;
- maintenance time;
- unused indexes.

## 16.2 `olcDbIndex` Example

```ldif
dn: olcDatabase={1}mdb,cn=config
changetype: modify
replace: olcDbIndex
olcDbIndex: objectClass eq
olcDbIndex: uid eq
olcDbIndex: mail eq,sub
```

The DN `{1}mdb` should be replaced with that of the machine.

## 16.3 `slapindex`

`slapindex` rebuilds indexes offline in specific situations.

It **must not** be used by stopping `slapd` and running `slapindex` after every simple `ldapadd`. Normal writes maintain the indexes themselves.

A typical offline usage requires:

```bash
sudo systemctl stop slapd
sudo -u openldap slapindex
sudo systemctl start slapd
```

Options and user depend on the packaging. Always back up before performing a heavy maintenance operation.

## 16.4 Read logs and measure

A slow search may be caused by:

- unindexed filter;
- poor scope;
- missing pagination;
- missing index;
- complex ACLs;
- saturated backend;
- replication issues;
- resource limits.

# 17. Uniqueness Constraints and Integrity

## 17.1 `unique` Overlay

An attribute like `uid` or `mail` can be made unique within a subtree using the `unique` overlay.

The key point is the **scope** of the constraint:

```text
uid unique dans ou=people
mail unique dans ou=people
```

is not the same as uniqueness across the entire suffix.

## 17.2 References

Attributes containing DNs can become inconsistent during deletions/rename operations if no logic maintains them.

Depending on the need, consider overlays such as:

- `refint`;
- `memberof`;
- `unique`.

Only enable them after understanding their model and cost.

# 18. Extending the Schema and Managing OIDs

## 18.1 Before creating an attribute

First, verify whether a standard attribute already exists:

- RFC 4519;
- inetOrgPerson;
- POSIX schemas;
- recognized application schemas.

Reusing a standard definition improves interoperability.

## 18.2 Obtain a Private Enterprise Number

IANA assigns **PEN**s for free.

With a hypothetical PEN `12345`:

```text
1.3.6.1.4.1.12345.1       attributs
1.3.6.1.4.1.12345.2       objectClasses
1.3.6.1.4.1.12345.3       autres objets
```

Do not reuse a PEN from another organization.

## 18.3 Attribute Example

```schema
attributetype ( 1.3.6.1.4.1.12345.1.1
  NAME 'exampleAccountStatus'
  DESC 'Account lifecycle status'
  EQUALITY caseIgnoreMatch
  SUBSTR caseIgnoreSubstringsMatch
  SYNTAX 1.3.6.1.4.1.1466.115.121.1.15
  SINGLE-VALUE )
```

## 18.4 Auxiliary objectClass Example

When enriching a standard person, an `AUXILIARY` class may be more appropriate than a new `STRUCTURAL` class inheriting from `inetOrgPerson`:

```schema
objectclass ( 1.3.6.1.4.1.12345.2.1
  NAME 'examplePersonExtensions'
  DESC 'Example application attributes for a person'
  SUP top
  AUXILIARY
  MAY ( exampleAccountStatus ) )
```

This approach avoids unnecessarily redefining the structural nature of the entry.

## 18.5 `cn=config` and schemas

Dynamically loaded schemas appear under:

```text
cn=schema,cn=config
```

List:

```bash
sudo ldapsearch -Q -LLL \
  -Y EXTERNAL \
  -H ldapi:/// \
  -b 'cn=schema,cn=config' \
  '(objectClass=olcSchemaConfig)' \
  dn cn
```

> [!warning]
> Modifying an already used schema is delicate. OID and the semantic of published attributes must be considered as a durable interface.

# 19. Syncrepl replication

Modern OpenLDAP replication primarily uses **LDAP Sync / syncrepl**.

Current terminology prefers:

- **provider**;
- **consumer**;
- **multi-provider**.

Older terms *master/slave* and even *multimaster* are deprecated in OpenLDAP documentation in favor of these more precise roles.

## 19.1 Principle

```mermaid
graph LR
  P[Provider]
  C1[Consumer 1]
  C2[Consumer 2]
  P -->|syncrepl| C1
  P -->|syncrepl| C2
```

The consumer maintains a synchronization state and retrieves changes from the provider.

## 19.2 Modes

### `refreshOnly`

The consumer periodically queries the provider.

### `refreshAndPersist`

After the initial refresh, the connection remains active to receive changes.

## 19.3 Conceptual example

```text
olcSyncrepl: rid=001
  provider=ldaps://ldap1.example.org
  bindmethod=simple
  binddn="uid=replicator,ou=services,dc=example,dc=org"
  credentials=<secret>
  searchbase="dc=example,dc=org"
  type=refreshAndPersist
  retry="5 5 300 +"
```

In production:

- do not store secrets in plain text in shared documents;
- use TLS with certificate validation;
- grant the replication account only necessary rights;
- monitor replication lag;
- test failure scenarios.

## 19.4 Replication ≠ backup

An accidental deletion can be replicated immediately.

Therefore, **both** are required:

- replication;
- independent backups;
- tested restoration.

# 20. Backup and restoration

## 20.1 Logical backup with `slapcat`

```bash
sudo slapcat -n 1 -l data-$(date +%F).ldif
```

The base index must be verified:

```bash
sudo slapcat -n 0 | head
```

Depending on the packaging, `-n 0` may correspond to `cn=config` and other numbers to database instances; **do not guess**.

## 20.2 Back up the configuration as well

Example:

```bash
sudo slapcat -n 0 -l config-$(date +%F).ldif
```

A backup of data without schemas, ACLs, overlays, and TLS parameters may be insufficient to rebuild the service.

## 20.3 Offline restoration

Principle:

1. back up the current state;
2. stop `slapd`;
3. properly empty or move the target backend;
4. use `slapadd` with correct parameters;
5. restore ownership/perms;
6. restart;
7. verify indexes and replication;
8. test functionally.

Do not blindly copy a recipe: paths and database numbers vary by distribution.

## 20.4 LMDB and OpenLDAP 2.7

The **MDB** backend is the modern primary backend for OpenLDAP. OpenLDAP 2.7 relies on LMDB 1.0 and adds new backend capabilities, but a version migration must always be preceded by a tested logical backup.

# 21. Monitoring and diagnostics

## 21.1 Simple checks

```bash
systemctl status slapd
journalctl -u slapd --since today
ss -ltnp | grep -E ':(389|636)\b'
```

## 21.2 Check the Root DSE

```bash
ldapsearch -LLL -x \
  -H ldaps://ldap.example.org \
  -b '' \
  -s base \
  '(objectClass=*)' \
  namingContexts supportedLDAPVersion supportedExtension supportedControl
```

The **Root DSE** provides important server capabilities.

## 21.3 Test identity

```bash
ldapwhoami -x \
  -H ldaps://ldap.example.org \
  -D 'uid=ada,ou=people,dc=example,dc=org' \
  -W
```

## 21.4 Result codes

Common errors:

| Code / message | Common meaning |
|---|---|
| `Invalid credentials (49)` | incorrect identity/secret or locked account |
| `No such object (32)` | base DN or parent missing |
| `Insufficient access (50)` | ACL |
| `Object class violation (65)` | schema violation |
| `Already exists (68)` | DN already present |
| `Constraint violation (19)` | schema/overlay constraint |
| `Confidentiality required (13)` | operation requires a secure channel |

## 21.5 `ldapsearch -d`

For occasional client-side diagnostics:

```bash
ldapsearch -d 1 ...
```

Note: debug logs may expose sensitive information.

# 22. High availability and lloadd

OpenLDAP provides **`lloadd`**, a dedicated LDAP proxy/load balancer.

Possible architecture:

```mermaid
graph LR
  C[Clients]
  L[lloadd]
  P1[Provider A]
  P2[Provider B]
  C --> L
  L --> P1
  L --> P2
```

OpenLDAP 2.7 continues to evolve `lloadd`.

High availability requires a comprehensive design:

- Write placement;
- Replication;
- Expected consistency;
- Health checks;
- End-to-end TLS;
- Failover;
- DNS/VIP/load balancer;
- Client behavior during outages.

A load balancer does not automatically make two directories consistent.

# 23. Linux Integration, Applications, and SSO

## 23.1 PAM/NSS

A Linux system can use LDAP for certain Unix identities via components such as SSSD or nslcd depending on the architecture.

This requires, among other things:

- POSIX schemas (`uidNumber`, `gidNumber`, etc.);
- TLS;
- Offline cache as needed;
- Clear policy if LDAP is unavailable;
- Backup local accounts.

## 23.2 Web Applications

Two architectures:

### Direct LDAP Bind

```text
Application -> LDAP
```

Simple, but each application must handle:

- DN lookup;
- Bind;
- TLS;
- Groups;
- Errors;
- Optionally MFA outside LDAP.

### Identity Provider in Front of LDAP

```text
Application
    |
  OIDC
    |
Identity Provider
    |
  LDAP
    |
 OpenLDAP
```

This second architecture is generally preferable for modern web applications:

- SSO;
- MFA;
- Passkeys;
- Centralized sessions;
- Modern protocols;
- LDAP remains hidden behind the IdP.

See [[OAuth OpenID]].

# 24. LDAP in a Python Application

Two common libraries in the Python ecosystem are `ldap3` (pure Python) and `python-ldap` (native OpenLDAP bindings).

## 24.1 Example with `ldap3`

```python
import os
from ldap3 import Server, Connection, Tls
from ldap3.utils.conv import escape_filter_chars
import ssl

LDAP_URI = "ldap.example.org"
BIND_DN = "uid=app-reader,ou=services,dc=example,dc=org"
BASE_DN = "ou=people,dc=example,dc=org"


def find_user(username: str):
    tls = Tls(validate=ssl.CERT_REQUIRED)
    server = Server(LDAP_URI, port=636, use_ssl=True, tls=tls)

    with Connection(
        server,
        user=BIND_DN,
        password=os.environ["LDAP_BIND_PASSWORD"],
        auto_bind=True,
    ) as conn:
        safe = escape_filter_chars(username)
        conn.search(
            BASE_DN,
            f"(&(objectClass=inetOrgPerson)(uid={safe}))",
            attributes=["uid", "cn", "mail"],
            size_limit=2,
        )
        return conn.entries
```

Key points:

- Secrets outside code;
- TLS validation;
- Escaped filters;
- Explicitly requested attributes;
- Result limit;
- Read-only service account.

## 24.2 Verifying a User Password

A classic method involves:

1. Finding the DN with a service account;
2. Verifying exactly one result exists;
3. Performing a separate bind with that DN and the provided secret;
4. Never comparing `userPassword` directly.

```text
username
   |
search sécurisé
   v
DN exact
   |
bind avec secret utilisateur
   v
succès / échec
```

## 24.3 Pooling and Resilience

For a high-traffic application:

- Configure timeouts;
- Limit retries;
- Use pooling if the library supports it;
- Plan for directory downtime;
- Avoid heavy LDAP searches on every HTTP request if a secure identity cache suffices;
- Monitor latency.

# 25. Security and Hardening

## 25.1 Major Threats

- Interception of a Simple Bind without TLS;
- LDAP filter injection;
- Overly permissive ACLs;
- Administrative application account;
- `userPassword` leakage;
- Unnecessary public exposure of 389/636;
- Weak passwords;
- Brute force;
- Unencrypted replication;
- Unprotected backups;
- Unverified certificates;
- Poorly designed custom schema;
- DoS via expensive searches.

## 25.2 Hardening Checklist

- [ ] TLS with certificate verification;
- [ ] No sensitive Simple Bind in plaintext;
- [ ] Anonymous bind limited or disabled as needed;
- [ ] Minimal ACLs;
- [ ] `userPassword` not readable;
- [ ] Separate service accounts;
- [ ] Rotating secrets;
- [ ] Password policy;
- [ ] Anti-brute force protections;
- [ ] Size/time limits;
- [ ] Segmented network;
- [ ] Encrypted replication;
- [ ] Encrypted and tested backups;
- [ ] Logs without secrets;
- [ ] Security updates;
- [ ] Administrative access via privileged `ldapi:///` when possible.

See also [[Sécurité avancée sous Linux]].

## 25.3 Firewall

Publish LDAP only to networks and systems that genuinely need it.

Conceptual example:

```text
Internet
   X
   |
[firewall]
   |
réseau applicatif ----> LDAP
réseau administration -> LDAP
```

An internal directory generally has no reason to be accessible to the entire Internet.

# 26. Migrating from an Old OpenLDAP

A major upgrade is not reduced to replacing the package.

## 26.1 Before Migration

Inventory:

```text
version OpenLDAP
backend utilisé
schémas personnalisés
overlays
ACL
index
TLS
SASL
réplication
clients
bind DNs
extensions LDAP
sauvegardes
```

## 26.2 Old Backends

The **MDB** backend is the modern target. Some historical features have been removed over versions.

OpenLDAP 2.7 removes, among other things:

- `back-sql`;
- `back-perl`.

GnuTLS is also announced as deprecated in 2.7 upstream and scheduled for removal; this concerns how OpenLDAP is compiled and does not mean that TLS should be disabled.

## 26.3 General Procedure

1. update the old server to a supported version if necessary;
2. produce `slapcat` backups;
3. back up certificates and secrets separately;
4. document all modules;
5. build a test server;
6. load schemas;
7. restore configuration and data in a controlled manner;
8. verify ACLs;
9. test all clients;
10. test replication;
11. test performance;
12. plan for rollback.

# 27. Practical Exercises

## Exercise 1 — Explore a DIT

Objective: to read an directory without modifying it.

1. query the Root DSE;
2. identify the `namingContexts`;
3. search for the suffix;
4. compare the scopes `base`, `one`, `sub`;
5. limit returned attributes.

## Exercise 2 — Build a Mini-Directory

Create:

```text
dc=lab,dc=example
├── ou=people
├── ou=groups
└── ou=services
```

Add three users and two groups.

## Exercise 3 — Filters

Write filters for:

1. all `inetOrgPerson`;
2. an address `@example.org`;
3. `ada` or `grace`;
4. active accounts;
5. a combined search by group and service according to the chosen schema.

## Exercise 4 — LDIF Modification

Modify:

- `mail`;
- `description`;
- a multi-valued attribute;
- remove an old phone number.

Perform a rollback using a second LDIF.

## Exercise 5 — TLS

1. configure a lab CA;
2. generate a server certificate with SAN;
3. configure OpenLDAP;
4. test LDAPS;
5. test StartTLS with `-ZZ`;
6. verify that an invalid certificate is rejected.

## Exercise 6 — ACL

Create:

- a user;
- a reader account;
- an subtree administrator account.

Precisely verify what each can read/write.

## Exercise 7 — Password Security

1. protect `userPassword` with ACLs;
2. configure `ppolicy` in the lab;
3. trigger multiple failures;
4. observe the lockout;
5. document the differences between hash, TLS, and MFA.

## Exercise 8 — Indexing

1. create a meaningful dataset;
2. perform an unoptimized search;
3. add the relevant index;
4. measure the effect;
5. verify the write cost.

## Exercise 9 — Custom Schema

1. request or use a reserved lab PEN for the exercise;
2. define an attribute;
3. define an `AUXILIARY` class;
4. load the schema;
5. create an entry;
6. deliberately trigger a schema violation.

> [!warning]
> For a truly published schema, use an officially assigned PEN, not an invented value.

## Exercise 10 — Replication

Deploy two lab instances:

```text
provider -> consumer
```

Test:

- addition;
- modification;
- deletion;
- consumer failure;
- resynchronization;
- monitoring.

## Exercise 11 — Backup and Restoration

1. `slapcat` data;
2. `slapcat` `cn=config`;
3. deliberately destroy the lab instance;
4. rebuild;
5. restore;
6. compare entry counts;
7. verify ACLs and TLS.

## Exercise 12 — Python Application

Create a small API that:

- receives a `uid`;
- properly escapes the filter;
- searches for the user;
- returns only `uid`, `cn`, and `mail`;
- applies timeouts;
- logs no passwords;
- verifies TLS.

Add tests against a lab LDAP server.

# 28. Final Project

## Objective

Design an directory service for a fictional organization containing:

- 500 users;
- 50 groups;
- 10 applications;
- two LDAP servers;
- an OIDC Identity Provider;
- Linux workstations;
- a backup policy.

## Target Architecture

```mermaid
graph TD
  U[Utilisateurs]
  A1[Applications Web]
  L[Postes Linux]
  IDP[Identity Provider]
  LB[lloadd ou mécanisme HA]
  P[LDAP Provider]
  C[LDAP Consumer]
  B[Backups]

  U --> A1
  A1 -->|OIDC| IDP
  IDP -->|LDAP TLS| LB
  L -->|SSSD / LDAP TLS| LB
  LB --> P
  LB --> C
  P -->|syncrepl| C
  P --> B
  C --> B
```

## Deliverables

1. architecture diagram;
2. DIT description;
3. schema choices;
4. initial LDIF;
5. naming strategy;
6. ACL;
7. TLS;
8. service accounts;
9. password policy;
10. replication;
11. backup/restore;
12. monitoring;
13. migration procedure;
14. integration tests;
15. risk analysis.

## Success Criteria

- no plaintext secrets in Git;
- no unencrypted sensitive binds;
- minimal privileges;
- application filters escaped;
- `userPassword` not readable;
- tested restoration;
- node failure planned;
- schema documented;
- SSO separated from LDAP;
- reproducible operations procedure.

# 29. Production Checklist

## Design

- [ ] stable suffix;
- [ ] simple DIT;
- [ ] stable RDNs;
- [ ] preferred standard schemas;
- [ ] official OIDs for extensions;
- [ ] sensitive attributes identified.

## Security

- [ ] TLS enabled;
- [ ] certificate verified;
- [ ] unprotected Simple Bind refused or impossible;
- [ ] ACLs reviewed;
- [ ] rootDN never used by an application;
- [ ] separate service accounts;
- [ ] rotating secrets;
- [ ] LDAP filter escaped on application side;
- [ ] `userPassword` protected;
- [ ] anti-brute-force policy.

## Operations

- [ ] centralized logs;
- [ ] search limits;
- [ ] indexes matching real queries;
- [ ] capacity monitoring;
- [ ] replication monitoring;
- [ ] certificate monitoring;
- [ ] automatic backups;
- [ ] regular restoration testing;
- [ ] client dependency documentation.

## Updates

- [ ] supported OpenLDAP branch;
- [ ] changelog read before upgrade;
- [ ] modules/overlays verified;
- [ ] schema compatibility tested;
- [ ] rollback available.

# 30. RFCs and References

## LDAP Standards

- [RFC 4510 — LDAP Technical Specification Road Map](https://www.rfc-editor.org/rfc/rfc4510)
- [RFC 4511 — LDAP: The Protocol](https://www.rfc-editor.org/rfc/rfc4511)
- [RFC 4512 — Directory Information Models](https://www.rfc-editor.org/rfc/rfc4512)
- [RFC 4513 — Authentication Methods and Security Mechanisms](https://www.rfc-editor.org/rfc/rfc4513)
- [RFC 4514 — String Representation of Distinguished Names](https://www.rfc-editor.org/rfc/rfc4514)
- [RFC 4515 — String Representation of Search Filters](https://www.rfc-editor.org/rfc/rfc4515)
- [RFC 4516 — LDAP URLs](https://www.rfc-editor.org/rfc/rfc4516)
- [RFC 4517 — Syntaxes and Matching Rules](https://www.rfc-editor.org/rfc/rfc4517)
- [RFC 4519 — Schema for User Applications](https://www.rfc-editor.org/rfc/rfc4519)
- [RFC 2849 — LDIF](https://www.rfc-editor.org/rfc/rfc2849)
- [RFC 4533 — LDAP Content Synchronization Operation](https://www.rfc-editor.org/rfc/rfc4533)

## OpenLDAP

- [OpenLDAP Documentation](https://www.openldap.org/doc/)
- [OpenLDAP 2.7 Administrator's Guide](https://www.openldap.org/doc/admin27/)
- [OpenLDAP 2.6 Administrator's Guide](https://www.openldap.org/doc/admin26/)
- [OpenLDAP downloads and supported versions](https://www.openldap.org/software/download/)

## OIDs

- [IANA Private Enterprise Numbers](https://www.iana.org/assignments/enterprise-numbers/)
- [Request an IANA PEN](https://www.iana.org/assignments/enterprise-numbers/assignment/apply/)

# Conclusion

LDAP remains a highly relevant technology for **identity and resource directories**, but its proper use in 2026 requires placing it within a modern architecture:

```text
LDAP        = annuaire et protocole de directory
OpenLDAP    = implémentation serveur/client
TLS/SASL    = protection et authentification du transport/session
ACL         = autorisation LDAP
OIDC        = protocole moderne pour exposer l'identité aux applications Web
IdP         = couche SSO/MFA pouvant utiliser LDAP comme source d'identités
```

The key points to remember are:

1. design a stable and simple DIT;
2. use standard schemas before inventing new ones;
3. understand DN, RDN, scope, and filters precisely;
4. protect all secrets in transit with TLS;
5. apply the least privilege with ACLs;
6. never confuse password hashes with channel encryption;
7. back up `cn=config` as often as the data;
8. consider replication as availability, not as a backup;
9. test restorations and failure scenarios;
10. use OIDC/SSO over LDAP when modern web applications justify it.
