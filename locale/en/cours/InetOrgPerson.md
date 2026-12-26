---
schema_version: 1
uid: 01M02EX5B6ADQ92TAJJ4T3SQE3
titre: InetOrgPerson
aliases:
- inetOrgPerson
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- annuaire
- ldap
- inetorgperson
resume: 'Comprehensive course on inetOrgPerson: LDAP schema, inheritance, attributes, syntaxes, naming, constraints, security, interoperability, and usage with OpenLDAP.'
niveau: intermediaire
prerequis:
- '[[LDAP]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-09-25
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B62FJ5N6D6XE7KZC04
empreinte_source: 0661696d33bbacfa9f2f049f73c60285
---
# inetOrgPerson in LDAP

> [!abstract] Objective
> Master the inetOrgPerson object class (RFC 2798) and its inheritance from person / organizationalPerson to represent people in an LDAP directory: attributes and schemas, entry and DIT design, LDIF, password and group management, integration with OpenLDAP, Keycloak, and applications, and identity best practices.

See also: [[LDAP]], [[OAuth OpenID]], [[Pyramid]], [[Règlement Général sur la Protection des Données (RGPD)]].

## Course Objectives

By the end of this course, you should be able to:

- explain the role of the `inetOrgPerson` object class in an LDAP directory;
- distinguish between an **object class**, an **attribute**, a **syntax**, a **matching rule**, and an **application constraint**;
- understand the inheritance `top → person → organizationalPerson → inetOrgPerson`;
- know the actually available mandatory and optional attributes;
- correctly choose the DN and RDN for a person;
- understand why `uid`, `mail`, or `employeeNumber` are **not automatically unique**;
- write, search, and modify `inetOrgPerson` entries in LDIF;
- design appropriate indexes and constraints in OpenLDAP;
- protect personal data contained in the directory;
- integrate `inetOrgPerson` into an identity architecture, SSO, or application;
- avoid the most common modeling errors.

> [!important]
> `inetOrgPerson` is a **data schema for representing a person**. It is neither an authentication protocol, nor a Unix account system, nor a complete HR database, nor an OIDC provider.

## Prerequisites

This course assumes knowledge from [[LDAP]]:

- DIT;
- DN and RDN;
- object classes;
- attributes;
- LDIF;
- LDAP operations;
- search filters.

---

# Table of Contents

1. Positioning and standards
2. Recap: How does an LDAP schema work?
3. Inheritance of `inetOrgPerson`
4. Mandatory attributes
5. Identity and display attributes
6. Organizational attributes
7. Email addresses and URIs
8. Phone and location
9. Photos and binary data
10. Preferred language
11. Certificates and cryptographic attributes
12. Choosing the DN and RDN
13. Minimal entry
14. Realistic complete entry
15. Adding an entry with OpenLDAP
16. Searching for people
17. Modifying an entry
18. Uniqueness: What the schema does not do
19. Indexing
20. Matching rules and comparison pitfalls
21. LDAP filters and security
22. Access control and confidentiality
23. `inetOrgPerson` and authentication
24. `inetOrgPerson` and Unix accounts
25. Groups and permissions
26. Provisioning and lifecycle
27. Modeling a complementary business schema
28. Schema introspection
29. Python with `ldap3`
30. Application validation
31. Interoperability
32. Migrating from an old directory
33. Anti-patterns
34. Recommended model for an organization
35. Lab 1 — Read the schema definition
36. Lab 2 — Create a minimal person
37. Lab 3 — Single or multi-valued attribute
38. Lab 4 — Uniqueness of `uid`
39. Lab 5 — Searches and indexes
40. Lab 6 — `manager` and DN references
41. Lab 7 — Confidentiality
42. Lab 8 — OIDC integration
43. Lab 9 — Secure Python client
44. Lab 10 — Auxiliary business schema
45. Lab 11 — Audit of an old directory
46. Lab 12 — Full lifecycle
47. Final project — Design an identity directory
48. Design checklist
49. Cheat sheet
50. Glossary
51. References

# 1. Positioning and Standards

## 1.1 What is `inetOrgPerson`?

`inetOrgPerson` is an LDAP **structural** object class designed to represent a person associated with an organization.

It was published in April 2000 in the **RFC 2798**.

Its OID is:

```text
2.16.840.1.113730.3.2.2
```

Its historical definition is:

```text
( 2.16.840.1.113730.3.2.2
  NAME 'inetOrgPerson'
  SUP organizationalPerson
  STRUCTURAL
  MAY (
    audio $ businessCategory $ carLicense $ departmentNumber $
    displayName $ employeeNumber $ employeeType $ givenName $
    homePhone $ homePostalAddress $ initials $ jpegPhoto $
    labeledURI $ mail $ manager $ mobile $ o $ pager $
    photo $ roomNumber $ secretary $ uid $ userCertificate $
    x500uniqueIdentifier $ preferredLanguage $
    userSMIMECertificate $ userPKCS12
  )
)
```

RFC 2798 is an **Informational** RFC. It has since been updated by several RFCs, notably:

- RFC 3698 for certain matching rules;
- RFC 4519 for the LDAP schema intended for user applications;
- RFC 4524 for the historical COSINE elements, particularly `mail`.

Therefore, `inetOrgPerson` must be read in the context of modern LDAPv3, not in isolation as if all details from the year 2000 were still the best operational reference.

## 1.2 Why does this class exist?

The historical X.500 classes `person` and `organizationalPerson` did not contain all the attributes that became useful in Internet and intranet directories:

- electronic address;
- user identifier;
- employee number;
- JPEG photo;
- preferred language;
- mobile number;
- manager;
- URI associated with the person.

`inetOrgPerson` therefore completes the existing model rather than starting from scratch.

## 1.3 A very stable class

The age of the RFC does not mean the schema is obsolete.

An LDAP schema is intentionally stable: changing the meaning of an existing attribute would break interoperability for many systems.

The best strategy is usually:

1. keep standard attributes when they match the need;
2. add **AUXILIARY** classes or a private schema for specific needs;
3. do not reinterpret a standard attribute with a local meaning that is incompatible.

---

# 2. Recap: How does an LDAP schema work?

## 2.1 Object class

An object class defines:

- its name;
- its OID;
- its optional parent class (`SUP`);
- its type (`STRUCTURAL`, `AUXILIARY`, or `ABSTRACT`);
- the allowed or mandatory attributes.

Conceptual example:

```text
objectClass
    ├── attributs MUST
    └── attributs MAY
```

## 2.2 Attribute

An attribute has its own independent definition, separate from the object class:

- OID;
- name;
- syntax;
- matching rules;
- whether it is single or multi-valued;
- optionally, a supertype.

For example, `employeeNumber` is defined as `SINGLE-VALUE`.

This means:

> an entry can contain only one `employeeNumber` value.

This **does not mean**:

> different entries cannot have the same `employeeNumber`.

Cardinality and uniqueness are two different concepts.

## 2.3 Syntax

The syntax determines the form of the LDAP value.

Examples:

| Syntax | Example |
|---|---|
| Directory String | `Élodie Martin` |
| IA5 String | `elodie@example.org` |
| Telephone Number | `+33 3 20 00 00 00` |
| DN | `uid=alice,ou=people,dc=example,dc=org` |
| JPEG | binary content |
| Octet String | binary content |

An LDAP syntax should not be confused with full business validation.

## 2.4 Matching rule

A matching rule specifies how the server compares values.

Examples:

```text
caseIgnoreMatch
caseExactMatch
telephoneNumberMatch
distinguishedNameMatch
```

Thus, two strings can be considered equal by LDAP even if their bytes are not strictly identical.

## 2.5 Schema vs business rules

The schema answers questions like:

- is this attribute allowed?
- is it multi-valued?
- what syntax does it have?

It does not automatically answer:

- must `uid` be unique across the entire organization?
- must the mail belong to the `example.org` domain?
- must `employeeNumber` match an HR record?
- can an intern have two managers?

These rules belong to the directory policy or to the applications.

---

# 3. Inheritance of `inetOrgPerson`

## 3.1 Hierarchy

```mermaid
classDiagram
    top <|-- person
    person <|-- organizationalPerson
    organizationalPerson <|-- inetOrgPerson

    class person {
      +cn MUST
      +sn MUST
      +userPassword MAY
      +telephoneNumber MAY
    }

    class organizationalPerson {
      +title MAY
      +ou MAY
      +postalAddress MAY
      +street MAY
    }

    class inetOrgPerson {
      +uid MAY
      +mail MAY
      +displayName MAY
      +employeeNumber MAY
      +jpegPhoto MAY
      +preferredLanguage MAY
    }
```

## 3.2 The `person` class

The `person` class provides, among other things:

```text
MUST: sn, cn
MAY: userPassword, telephoneNumber, seeAlso, description
```

Thus, an `inetOrgPerson` entry must indirectly provide at a minimum:

- `objectClass`;
- `cn`;
- `sn`.

## 3.3 `organizationalPerson`

`organizationalPerson` enriches `person` with organization-related information:

- `title`;
- `ou`;
- `postalAddress`;
- `postalCode`;
- `street`;
- `facsimileTelephoneNumber`;
- and so on.

## 3.4 `inetOrgPerson`

`inetOrgPerson` adds Internet/intranet and light HR information:

- `uid`;
- `mail`;
- `displayName`;
- `givenName`;
- `employeeNumber`;
- `employeeType`;
- `departmentNumber`;
- `manager`;
- `jpegPhoto`;
- `preferredLanguage`;
- etc.

## 3.5 Should all parent classes be listed in `objectClass`?

It is common to see:

```ldif
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
```

This is extremely common and very readable.

However, the inheritance semantics mean that `inetOrgPerson` already inherits from `organizationalPerson`, which inherits from `person`.

It is important to respect the conventions of the server and the software ecosystem with which you are interoperating.

---

# 4. Mandatory Attributes

## 4.1 `cn`

`cn`, *common name*, represents a usual name or designation for a person.

Example:

```ldif
cn: Alice Martin
```

`cn` can be multivalued.

Example:

```ldif
cn: Alice Martin
cn: Alice M. Martin
```

Do not assume that `cn` constitutes a stable technical identifier.

A name change may modify it.

## 4.2 `sn`

`sn`, *surname*, corresponds to the family name.

```ldif
sn: Martin
```

This attribute is required by `person`.

For real-world usage, consider international cases:

- multiple names;
- compound names;
- absence of simple first name/surname separation;
- name changes;
- Unicode characters.

## 4.3 `objectClass`

`objectClass` describes the classes to which the entry belongs.

Example:

```ldif
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
```

The `objectClass` attribute is not an arbitrary business field: its value determines the schema applicable to the entry.

---

# 5. Identity and Display Attributes

## 5.1 `givenName`

```ldif
givenName: Alice
```

The given name is not mandatory.

Do not automatically reconstruct all human identities by assuming:

```text
givenName + " " + sn
```

This assumption fails in many cultures and situations.

## 5.2 `displayName`

`displayName` represents the preferred name for display.

```ldif
displayName: Alice Martin
```

It is `SINGLE-VALUE` in the historical definition.

Best practice:

```text
Interface utilisateur → displayName
Identifiant technique → uid ou identifiant applicatif
Nom légal/RH → attribut métier dédié si nécessaire
```

## 5.3 `initials`

```ldif
initials: AM
```

This attribute is mainly useful for historical or specific business applications.

Do not use it as an identifier.

## 5.4 `uid`

```ldif
uid: alice
```

`uid` is often used as:

- login;
- short identifier;
- RDN;
- application matching key.

However:

> [!danger]
> LDAP does not automatically guarantee that `uid` is unique.

An attribute definition does not constitute a global uniqueness constraint.

It is perfectly possible to have, without additional policies:

```text
uid=alice,ou=employees,dc=example,dc=org
uid=alice,ou=contractors,dc=example,dc=org
```

If the organization requires global uniqueness, it must enforce it explicitly.

## 5.5 Immutable Identifier

A good directory typically distinguishes between:

- human-readable identifier: `displayName`;
- login: `uid`;
- HR identifier: `employeeNumber`;
- immutable technical identifier: internal attribute or operational UUID.

The DN itself should not necessarily serve as a permanent application identifier, since a `Modify DN` operation can change it.

---

# 6. Organizational Attributes

## 6.1 `employeeNumber`

```ldif
employeeNumber: 004281
```

The RFC defines it as a `SINGLE-VALUE` attribute intended to numerically identify an employee within an organization.

Two clarifications:

1. its LDAP syntax is a **Directory String**, not an integer;
2. `SINGLE-VALUE` does not guarantee uniqueness across entries.

Therefore, it is valid to retain leading zeros:

```text
004281
```

Do not convert this identifier to an integer if those leading zeros have business significance.

## 6.2 `employeeType`

```ldif
employeeType: permanent
```

or:

```ldif
employeeType: contractor
```

This attribute is free-form in the schema.

To ensure internal interoperability, define a controlled taxonomy:

```text
permanent
fixed-term
contractor
intern
external
```

Avoid mixing types like:

```text
CDI
Permanent
permanent employee
full-time
salarié
```

if these values represent the same business category.

## 6.3 `departmentNumber`

```ldif
departmentNumber: IT-OPS
```

It can be multivalued.

The name may be misleading: it is not necessarily a number in the arithmetic sense.

## 6.4 `title`

Inherited from `organizationalPerson`:

```ldif
title: Ingénieure plateforme
```

A job title is generally not a good authorization attribute.

Do not do:

```text
si title == "Administrateur" alors accès root
```

Prefer dedicated groups, roles, or claims.

## 6.5 `manager`

`manager` contains a **DN**, not a `uid`.

Correct:

```ldif
manager: uid=bob,ou=people,dc=example,dc=org
```

Incorrect:

```ldif
manager: bob
```

The server compares this attribute with the matching rule of the DN.

## 6.6 `secretary`

Same logic: it is a reference in the form of a DN.

```ldif
secretary: uid=chloe,ou=people,dc=example,dc=org
```

---
# 7. Email Addresses and URIs

## 7.1 `mail`

Example:
---

```ldif
mail: alice@example.org
```

The standard schema defines `mail` with an **IA5 String** syntax and case-insensitive comparison.

RFC 4524 specifies an important point:

> The LDAP server does not guarantee that the value actually adheres to the full grammar of an email address.

Therefore, format validation remains an application responsibility.

### Poor Assumption

```text
"le serveur a accepté mail, donc l'adresse est valide"
```

False.

### Practical Validation

Verify at a minimum:

- syntax accepted by the messaging policy;
- chosen normalization;
- authorized domain;
- uniqueness if required;
- provisioning status of the mailbox.

## 7.2 `mail` can be multivalued

A person can have multiple addresses:

```ldif
mail: alice@example.org
mail: a.martin@example.org
```

If an application needs to distinguish between:

- primary address;
- alias;
- personal address;
- notification address;

`mail` alone may be insufficient.

A more robust convention or schema must then be defined.

## 7.3 `labeledURI`

Example:

```ldif
labeledURI: https://people.example.org/alice Profil public
```

It may contain a URI and a label.

Use cases:

- personal page;
- directory profile;
- documentation;
- associated resource.

Do not include a secret or a URL containing an access token.

---

# 8. Phone and Location

## 8.1 Phones

Useful attributes:

```text
telephoneNumber
mobile
homePhone
facsimileTelephoneNumber
pager
```

Example:

```ldif
telephoneNumber: +33 3 20 00 00 00
mobile: +33 6 12 34 56 78
```

For modern system interoperability, a representation close to E.164 generally facilitates exchanges:

```text
+33612345678
```

The LDAP schema does not automatically convert numbers into this format.

## 8.2 Professional Address

Inherited attributes:

```text
street
l
st
postalCode
postalAddress
physicalDeliveryOfficeName
postOfficeBox
```

Example:

```ldif
street: 42 rue des Réseaux
l: Lille
postalCode: 59000
```

## 8.3 Personal Data

The following are personal data:

- home address;
- personal phone number;
- mobile number;
- photo;

The fact that an attribute is permitted by `inetOrgPerson` does not mean it is relevant to collect or make readable by all directory users.

See [[Règlement Général sur la Protection des Données (RGPD)]].

---

# 9. Photos and Binary Data

## 9.1 `jpegPhoto`

`jpegPhoto` directly contains JPEG bytes.

In an LDIF file, binary data is typically represented in Base64.

Example of principle:

```ldif
jpegPhoto:: /9j/4AAQSkZJRgABAQ...
```

Two `:` after the attribute name indicate a Base64-encoded value in LDIF.

## 9.2 Referencing a file with `ldapmodify`

Some LDIF implementations/tools allow a file URL:

```ldif
jpegPhoto:< file:///tmp/alice.jpg
```

The client then reads the file and transmits its value.

## 9.3 Should photos be stored in LDAP?

It depends:

### Reasons for

- small profile pictures;
- replication with identity;
- traditional directory applications.

### Reasons against

- significant increase in the database size;
- more expensive replication;
- direct CDN caching impossible;
- access rights more difficult to manage;
- large files.

For a modern platform, you can store:

```text
LDAP → métadonnées / identifiant
Object storage → image
```

rather than transforming LDAP into a general-purpose blob storage.

## 9.4 `photo` historical

`photo` is a historical attribute using a G3/X.500 fax format.

For a modern photo, prefer `jpegPhoto` when LDAP interoperability allows.

---

# 10. Preferred Language

## 10.1 `preferredLanguage`

Simple example:

```ldif
preferredLanguage: fr
```

Weighted preferences example:

```ldif
preferredLanguage: fr, en-GB;q=0.8, en;q=0.7
```

RFC 2798 defined this attribute based on the logic of the HTTP `Accept-Language` field from its time.

For modern applications:

- use standardized language tags;
- respect the casing/normalization chosen by the application;
- do not invent local codes if a BCP 47 tag is suitable;
- plan for an application-side fallback.

## 10.2 Old Model Error

`preferredLanguage` is not limited to a two-character ISO 639-1 code.

Values such as:

```text
fr-FR
en-GB
zh-Hant
```

can be much more expressive than a simple `fr`, `en`, or `zh`.

---

# 11. Cryptographic Certificates and Attributes

`inetOrgPerson` historically allows:

```text
userCertificate
userSMIMECertificate
userPKCS12
x500UniqueIdentifier
```

## 11.1 `userCertificate`

It may contain an X.509 public certificate.

The LDAP management of certificates was later specified by specialized RFCs such as RFC 4523.

## 11.2 `userPKCS12`

PKCS#12 can contain highly sensitive identity information, potentially including private keys depending on the container's contents.

> [!danger]
> The fact that an attribute exists in the schema does not mean it is advisable to store private keys in a general-purpose directory.

By 2026, it is often preferable to manage:

- private keys in an HSM, TPM, secure element, or dedicated keystore;
- secrets in a secrets manager;
- public certificates in a directory if the use case justifies it.

## 11.3 Legacy Data

Some attributes reflect PKI and S/MIME usage from the late 1990s.

It is important to distinguish between:

- compatibility with a historical system;
- relevance of a new design.

---

# 12. Choosing the DN and RDN

## 12.1 Example Based on `uid`

```text
uid=alice,ou=people,dc=example,dc=org
```

Advantages:

- readable;
- short;
- stable if the login never changes.

Disadvantage:

- if the login changes, the entry must be renamed.

## 12.2 Example Based on `cn`

```text
cn=Alice Martin,ou=people,dc=example,dc=org
```

Very readable, but fragile in cases of:

- name changes;
- homonyms;
- accents or escaping conventions;
- internationalization.

## 12.3 Example Based on an Opaque Identifier

```text
entryUUID=...
```

Note: `entryUUID` is typically an **operational** attribute generated by the server, and is not necessarily available as a direct RDN choice depending on the directory design.

Instead, a dedicated business identifier can be introduced:

```text
personId=01J...
```

with a well-defined private schema.

## 12.4 The DN Is Not a SQL Primary Key

An LDAP entry is named within a DIT.

A rename operation can transform:

```text
uid=alice,ou=people,dc=example,dc=org
```

into:

```text
uid=alice.martin,ou=people,dc=example,dc=org
```

An application that stores the DN as an immutable identifier may therefore encounter issues.

---

# 13. Minimal Entry

Here is a simple `inetOrgPerson` entry:

```ldif
version: 1

dn: uid=alice,ou=people,dc=example,dc=org
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
cn: Alice Martin
sn: Martin
uid: alice
```

## 13.1 Why This Works

The `cn` and `sn` attributes satisfy the inherited requirements of `person`.

`uid` is useful for naming, but it is not a MUST attribute of `inetOrgPerson`.

---

# 14. Realistic Full Entry

```ldif
version: 1

dn: uid=alice,ou=people,dc=example,dc=org
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
cn: Alice Martin
sn: Martin
givenName: Alice
displayName: Alice Martin
uid: alice
mail: alice@example.org
mail: a.martin@example.org
employeeNumber: 004281
employeeType: permanent
departmentNumber: PLATFORM
title: Ingénieure plateforme
telephoneNumber: +33 3 20 00 00 00
mobile: +33 6 12 34 56 78
preferredLanguage: fr, en;q=0.8
manager: uid=bob,ou=people,dc=example,dc=org
labeledURI: https://people.example.org/alice Profil public
```

## 14.1 What Is Not Intentionally Stored

For example:

- plain-text passwords;
- OAuth tokens;
- private SSH keys;
- API secrets;
- credit card numbers;
- unnecessary health data;
- personal information without purpose.

The schema should never become an excuse to collect all possible data.

---

# 15. Adding an Entry with OpenLDAP

File `alice.ldif`:

```ldif
dn: uid=alice,ou=people,dc=example,dc=org
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
cn: Alice Martin
sn: Martin
uid: alice
mail: alice@example.org
```

Add:

```bash
ldapadd -x \
  -H ldaps://ldap.example.org \
  -D 'cn=provisioner,dc=example,dc=org' \
  -W \
  -f alice.ldif
```

In automation, avoid `-w password`, which easily exposes the secret in:

- shell history;
- process lists;
- logs;
- scripts.

Prefer an appropriate secret mechanism or SASL/certificate authentication when possible.

---

# 16. Searching for People

## 16.1 By `uid`

```bash
ldapsearch -LLL -x \
  -H ldaps://ldap.example.org \
  -b 'ou=people,dc=example,dc=org' \
  '(&(objectClass=inetOrgPerson)(uid=alice))' \
  dn cn displayName mail employeeNumber
```

## 16.2 By Email

```bash
ldapsearch -LLL -x \
  -H ldaps://ldap.example.org \
  -b 'ou=people,dc=example,dc=org' \
  '(&(objectClass=inetOrgPerson)(mail=alice@example.org))' \
  dn uid cn mail
```

## 16.3 Partial Search

```bash
ldapsearch -LLL -x \
  -H ldaps://ldap.example.org \
  -b 'ou=people,dc=example,dc=org' \
  '(&(objectClass=inetOrgPerson)(cn=*Martin*))' \
  dn cn uid
```

## 16.4 Always Limit the Search to the Correct Type

A filter:

```text
(uid=alice)
```

may also match other classes containing `uid`.

A more explicit filter:

```text
(&(objectClass=inetOrgPerson)(uid=alice))
```

often makes the intention clearer.

---

# 17. Modifying an Entry

File `change-mail.ldif`:

```ldif
dn: uid=alice,ou=people,dc=example,dc=org
changetype: modify
replace: mail
mail: alice.martin@example.org
mail: alice@example.org
-
replace: displayName
displayName: Alice Martin
```

Application:

```bash
ldapmodify -x \
  -H ldaps://ldap.example.org \
  -D 'cn=provisioner,dc=example,dc=org' \
  -W \
  -f change-mail.ldif
```

## 17.1 `add`, `delete`, `replace`

Example adding a value:

```ldif
dn: uid=alice,ou=people,dc=example,dc=org
changetype: modify
add: mail
mail: a.martin@example.org
```

Deleting a value:

```ldif
dn: uid=alice,ou=people,dc=example,dc=org
changetype: modify
delete: mail
mail: a.martin@example.org
```

---

# 18. Uniqueness: What the Schema Does Not Do

## 18.1 `uid`

Nothing in `inetOrgPerson` declares:

```text
UNIQUE uid
```

LDAP does not have a direct universal equivalent to:

```sql
UNIQUE(uid)
```

in the standard class definition.

## 18.2 `employeeNumber`

It is `SINGLE-VALUE`, so:

```ldif
employeeNumber: 001
employeeNumber: 002
```

on the **same entry** is not compliant.

However:

```text
Alice → employeeNumber=001
Bob   → employeeNumber=001
```

is not prohibited by the attribute definition alone.

## 18.3 OpenLDAP's `unique` overlay

OpenLDAP provides the `unique` overlay to enforce certain uniqueness constraints.

Conceptual example:

```text
overlay unique
unique_uri ldap:///?uid?sub?
unique_uri ldap:///?mail?sub?
```

The exact syntax must be adapted to the backend and the server's dynamic `cn=config` configuration.

## 18.4 Designing the uniqueness domain

Questions to ask:

- Unique within an OU?
- Unique across the entire suffix?
- Unique only for active people?
- Should service accounts be included?
- Should mail aliases be unique?

Example:

```text
uid unique dans dc=example,dc=org
employeeNumber unique parmi les employés
mail unique parmi toutes les identités actives
```

---

# 19. Indexing

An application can often search by:

```text
uid
mail
employeeNumber
cn
sn
```

These attributes may merit indexing.

Conceptual OpenLDAP example:

```text
olcDbIndex: objectClass eq
olcDbIndex: uid eq
olcDbIndex: mail eq,sub
olcDbIndex: employeeNumber eq
olcDbIndex: cn,sn eq,sub
```

> [!warning]
> Adding all possible indexes does not automatically improve performance.

An index costs:
- space;
- write time;
- maintenance.

Choose indexes based on actual queries.

---

# 20. Matching rules and comparison pitfalls

## 20.1 `mail`

The historical matching rule for `mail` is case-insensitive.

This means the server may consider:

```text
Alice@example.org
alice@example.org
```

equal for an LDAP search.

RFC 4524 warns that these LDAP comparison rules do not necessarily reproduce all semantic nuances of email boxes.

## 20.2 `uid`

`uid` also uses a case-insensitive comparison in the standard schema.

Before creating a case-sensitive login convention, verify the end-to-end consequences.

## 20.3 DN

Attributes such as:

```text
manager
secretary
seeAlso
```

are DNs.

They should not be compared as simple strings.

---

# 21. LDAP filters and security

## 21.1 LDAP injection

Never construct:

```python
filter_str = f"(uid={user_input})"
```

with an unescaped user input.

An attacker could introduce metacharacters such as:

```text
*
(
)
\\
NUL
```

## 21.2 With `ldap3`

```python
from ldap3.utils.conv import escape_filter_chars

uid = escape_filter_chars(user_input)
search_filter = f"(&(objectClass=inetOrgPerson)(uid={uid}))"
```

Always use the escaping function corresponding to the **context**:
- LDAP filter;
- DN/RDN;
- LDAP URL.

These are not the same rules.

---

# 22. Access control and confidentiality

## 22.1 Not all attributes should be public

You may want to make visible:

```text
cn
displayName
mail professionnel
telephoneNumber professionnel
```

but restrict:

```text
homePhone
homePostalAddress
employeeNumber
manager
jpegPhoto
userCertificate
userPassword
```

depending on the context.

## 22.2 ACLs

LDAP does not impose a universal ACL model: access control is server-dependent.

With OpenLDAP, you define `olcAccess` rules tailored to the DIT.

Conceptual example:

```text
to attrs=userPassword
  by self write
  by anonymous auth
  by * none
```

Then separate rules for profile attributes.

## 22.3 Least privilege

A public directory service does not need to read:

```text
employeeNumber
homePostalAddress
userPKCS12
```

An HR application does not necessarily need to write `userPassword`.

Create service accounts with minimal rights.

## 22.4 GDPR

For each attribute, ask:
1. What is the purpose?
2. What is the legal basis?
3. Who can read it?
4. Who can modify it?
5. How long is it retained?
6. Is it replicated outside the intended zone?
7. Does it appear in logs or exports?

See [[Règlement Général sur la Protection des Données (RGPD)]].

---

# 23. `inetOrgPerson` and authentication

## 23.1 A person is not automatically a user account

An entry can represent a person in the directory without enabling any authentication.

Example:

```ldif
objectClass: inetOrgPerson
cn: Alice Martin
sn: Martin
mail: alice@example.org
```

No `userPassword` is required.

## 23.2 `userPassword`

`userPassword` is inherited from `person`, but:
- it is not an attribute introduced by `inetOrgPerson`;
- a server may authenticate differently;
- the presence of the attribute does not guarantee a specific hash mechanism;
- it must be strongly protected by ACL;
- simple authentication must be protected by TLS.

RFC 4513 strongly discourages sending unencrypted passwords and specifies the protection of authentication via TLS.

## 23.3 Modern SSO Architecture

A common architecture:

```mermaid
flowchart LR
    App[Application] -->|OIDC / OAuth| IdP[Identity Provider]
    IdP -->|LDAP| LDAP[(OpenLDAP)]
    LDAP --> Person[inetOrgPerson]
```

The application does not directly handle the LDAP password.

Instead, it receives OIDC claims such as:

```json
{
  "sub": "01JXYZ...",
  "preferred_username": "alice",
  "name": "Alice Martin",
  "email": "alice@example.org"
}
```

See [[OAuth OpenID]].

---

# 24. `inetOrgPerson` and Unix Accounts

`inetOrgPerson` does not contain by itself:

```text
uidNumber
gidNumber
homeDirectory
loginShell
```

These attributes belong to other schemas, for example the POSIX/NIS classes used by some Unix environments.

An entry can combine multiple classes if the schema allows it:

```ldif
objectClass: inetOrgPerson
objectClass: posixAccount
```

with the required additional attributes.

## 24.1 Schema Composition

Conceptually:

```text
inetOrgPerson
    → identité humaine

posixAccount
    → compte Unix

classe auxiliaire métier
    → informations spécifiques à l'organisation
```

Do not overload `employeeNumber` to contain a numeric Unix UID.

---

# 25. Groups and Permissions

## 25.1 The Person Is Not the Group

`inetOrgPerson` represents a person.

Groups typically use other classes:

```text
groupOfNames
groupOfUniqueNames
posixGroup
```

as needed.

## 25.2 Members by DN

Example:

```ldif
dn: cn=developers,ou=groups,dc=example,dc=org
objectClass: top
objectClass: groupOfNames
cn: developers
member: uid=alice,ou=people,dc=example,dc=org
member: uid=bob,ou=people,dc=example,dc=org
```

## 25.3 Application Roles

Do not automatically use:

```text
title
employeeType
departmentNumber
```

as security roles.

Prefer groups or role attributes explicitly designed for authorization.

---

# 26. Provisioning and Lifecycle

## 26.1 Source of Truth

Before writing to LDAP, determine the source of truth:

```text
SIRH ?
IAM ?
LDAP ?
Application métier ?
```

A healthy design avoids uncontrolled bidirectional updates.

## 26.2 Example Flow

```mermaid
flowchart LR
    HR[SIRH] --> IAM[Provisioning / IAM]
    IAM --> LDAP[(LDAP)]
    LDAP --> IdP[Identity Provider]
    IdP --> Apps[Applications]
```

## 26.3 Creation

Upon a person's arrival:

1. generate the immutable identifier;
2. assign `employeeNumber` if applicable;
3. create `uid`;
4. create the LDAP entry;
5. assign groups;
6. provision email;
7. synchronize with the IdP;
8. log the operations.

## 26.4 Name Change

Do not create a new identity solely because:

```text
sn
cn
displayName
mail
```

change.

Maintain a stable identity and update the appropriate attributes.

## 26.5 Departure

Upon departure:

- disable authentication;
- revoke sessions/tokens;
- remove group memberships;
- process the mailbox according to policy;
- retain or delete data as required;
- avoid reassigning a stable identifier too quickly;
- manage references to `manager`, groups, and applications.

---

# 27. Modeling a Complementary Business Schema

## 27.1 Do Not Misuse a Standard Attribute

Bad example:

```text
employeeType = niveau de permission Kubernetes
```

`employeeType` represents an employment type, not a Kubernetes role.

## 27.2 Add an AUXILIARY Class

Suppose an internal need:

```text
personId
costCenter
accountStatus
```

A private schema can be created with an organization's PEN/OID.

Conceptual example:

```text
objectClass: inetOrgPerson
objectClass: examplePerson
personId: 01JABC...
costCenter: CC-042
accountStatus: active
```

## 27.3 Why AUXILIARY?

An LDAP entry typically has only one consistent structural class.

An auxiliary class allows properly adding a set of attributes without replacing `inetOrgPerson` as the structural class of the person.

See [[LDAP]] for creating a custom schema and assigning an OID.

---

# 28. Schema Inspection

## 28.1 Root DSE

Discover the subschema entry:

```bash
ldapsearch -LLL -x \
  -H ldaps://ldap.example.org \
  -b '' -s base \
  '(objectClass=*)' subschemaSubentry
```

Typically, the result is:

```text
subschemaSubentry: cn=Subschema
```

## 28.2 Read the Definition

```bash
ldapsearch -LLL -x \
  -H ldaps://ldap.example.org \
  -b 'cn=Subschema' -s base \
  '(objectClass=*)' objectClasses attributeTypes
```

Then search for the OID or name:

```text
inetOrgPerson
2.16.840.1.113730.3.2.2
```

## 28.3 Do Not Assume the Exact Schema

A server may:

- support extensions;
- have private classes;
- not load all available schemas;
- impose local overlays and ACLs.

Schema inspection allows verifying the actual server.

---

# 29. Python with `ldap3`

## 29.1 Secure Search

```python
from ldap3 import Connection, Server, Tls, ALL
from ldap3.utils.conv import escape_filter_chars
import ssl

server = Server(
    "ldap.example.org",
    port=636,
    use_ssl=True,
    get_info=ALL,
)

conn = Connection(
    server,
    user="cn=reader,dc=example,dc=org",
    password="SECRET_FROM_VAULT",
    auto_bind=True,
)

user_input = "alice"
uid = escape_filter_chars(user_input)

conn.search(
    "ou=people,dc=example,dc=org",
    f"(&(objectClass=inetOrgPerson)(uid={uid}))",
    attributes=["cn", "displayName", "mail", "employeeNumber"],
)

for entry in conn.entries:
    print(entry.entry_dn)
    print(entry.displayName)
```

In production:

- validate the TLS certificate;
- obtain the secret from a secrets manager;
- configure timeouts;
- use a read-only account if writing is not necessary;
- never log passwords.

## 29.2 Add an Entry

```python
attributes = {
    "objectClass": [
        "top",
        "person",
        "organizationalPerson",
        "inetOrgPerson",
    ],
    "cn": "Alice Martin",
    "sn": "Martin",
    "givenName": "Alice",
    "uid": "alice",
    "mail": ["alice@example.org"],
}

conn.add(
    "uid=alice,ou=people,dc=example,dc=org",
    attributes=attributes,
)

if not conn.result["description"] == "success":
    raise RuntimeError(conn.result)
```

## 29.3 Do Not Concatenate a DN

If a user value participates in a DN, it must be escaped using a dedicated function for DNs.

Escaping an LDAP filter is not interchangeable with escaping a DN.

---

# 30. Application Validation

## 30.1 LDAP Schema

The server can verify:

```text
attribut autorisé
syntaxe LDAP
single/multivalué
MUST/MAY
classe structurelle
```

## 30.2 Application

The application must often verify:

```text
format du mail
valeur employeeType autorisée
unicité métier
cohérence departmentNumber
existence du manager
politique de nommage uid
normalisation téléphone
```

## 30.3 HR Source

The HRIS may impose:

```text
employeeNumber immutable
manager valide
centre de coût existant
contrat actif
```

The validation model is therefore multi-layered.

---

# 31. Interoperability

## 31.1 Why Use Standard Attributes?

A third-party application often understands:

```text
cn
sn
givenName
displayName
uid
mail
telephoneNumber
```

It does not necessarily understand:

```text
myCorpFancyLogin
primaryElectronicPostbox
staffHumanIdentifier
```

without adaptation.

## 31.2 Standard Does Not Mean Perfect Semantics

`uid` can be:

- login;
- employee number;
- application identifier;

depending on deployments.

The organization must precisely document its convention.

## 31.3 Schema Contract

Document at minimum:

| Attribute | Locally Required? | Unique? | Source | Mutable? | Public? |
|---|---:|---:|---|---:|---:|
| `uid` | yes | yes | IAM | sometimes | yes |
| `cn` | yes | no | HR | yes | yes |
| `sn` | yes | no | HR | yes | yes |
| `mail` | yes | yes | mail | yes | yes |
| `employeeNumber` | employees only | yes | HR | no | no |
| `manager` | no | no | HR | yes | internal |

This table is often more operationally useful than a simple list of RFC attributes.

---

# 32. Migrating an Old Directory

## 32.1 Inventory

Identify:

- classes actually used;
- private attributes;
- attributes repurposed;
- duplicate `uid` values;
- duplicate `mail` values;
- unstable DNs;
- invalid values;
- large photos/blobs;
- passwords and hash mechanisms;
- ACLs.

## 32.2 Duplicate Search

Export identifiers:

```bash
ldapsearch -LLL -x \
  -H ldaps://ldap.example.org \
  -b 'ou=people,dc=example,dc=org' \
  '(objectClass=inetOrgPerson)' uid \
  > people.ldif
```

Then analyze values with a controlled script.

## 32.3 Progressive Migration

Approach:

```text
1. documenter le modèle cible
2. ajouter les attributs nouveaux
3. backfill des données
4. valider
5. faire migrer les consommateurs
6. imposer les contraintes
7. supprimer les anciens attributs seulement en dernier
```

Do not start by removing historical fields that still depend on applications.

---

# 33. Anti-patterns

## 33.1 `uid` = Magic Primary Key

False.

The schema does not make `uid` unique or immutable.

## 33.2 Put Everything in `description`

```ldif
description: contractor;admin;CC42;Paris;active
```

This is difficult to query, validate, and evolve.

Create appropriate semantic attributes.

## 33.3 `title` as Authorization

An HR title should not be used as an implicit security role.

## 33.4 Store Secrets in Free Attributes

Catastrophic example:

```ldif
description: github_token=ghp_...
```

A directory is not a secrets manager.

## 33.5 Expose the Entire Directory Anonymously

The fact that the directory is queryable does not mean all attributes should be published.

## 33.6 Simple Authentication Without TLS

Prohibited.

## 33.7 Use DN as Immutable Identifier in All Applications

A DN can change during a rename or move.

## 33.8 Duplicate Data Without a Single Source of Truth

If:

```text
RH → LDAP → application → LDAP → RH
```

each party writes the same fields, convergence becomes difficult.

## 33.9 Create a Private Schema for an Already Standard Attribute

Before inventing:

```text
corpEmail
```

check if:

```text
mail
```

already meets the need.

## 33.10 Reuse a Standard Attribute with a New Meaning

This is worse than a private attribute, as it creates false interoperability.

---

# 34. Recommended Model for an Organization

Example of a local profile:

## Identity

```text
personId        obligatoire, unique, immutable
uid             obligatoire, unique, mutable sous contrôle
cn              obligatoire
sn              obligatoire
givenName       recommandé
displayName     recommandé
```

## Contact

```text
mail            obligatoire pour comptes humains actifs, unique
telephoneNumber optionnel
mobile          optionnel, accès restreint
```

## Organization

```text
employeeNumber  unique pour employés
employeeType    vocabulaire contrôlé
departmentNumber référentiel contrôlé
manager         DN existant
```

## Security

```text
aucun secret applicatif
userPassword protégé par ACL si utilisé
TLS obligatoire pour authentification simple
lecture minimale par compte de service
```

---

# 35. Lab 1 — Read the Schema Definition

## Objective

Identify the characteristics of `inetOrgPerson` on a real server.

## Task

1. query the Root DSE;
2. find `subschemaSubentry`;
3. search for `inetOrgPerson` in `objectClasses`;
4. retrieve its OID;
5. identify its parent class;
6. list its `MAY` attributes;
7. compare with RFC 2798.

## Questions

- Does the server definition exactly match the historical text?
- What local extensions are loaded?

# 36. Lab 2 — Create a minimal person

Create:

```text
uid=student01,ou=people,dc=example,dc=org
```

with:

```text
cn
sn
uid
mail
```

Then verify with `ldapsearch`.

Intentionally test a creation without `sn` and observe the schema error.

---

# 37. Lab 3 — Single or multi-valued attribute

Test:

```ldif
mail: a@example.org
mail: alias@example.org
```

then:

```ldif
employeeNumber: 1
employeeNumber: 2
```

Compare the results.

Explain why:

```text
multi-valué ≠ non unique
single-valued ≠ unique
```

---

# 38. Lab 4 — Uniqueness of `uid`

Create two entries in different OUs with:

```text
uid=alex
```

Observe the behavior without a uniqueness overlay.

Then design a global uniqueness policy.

Deploy the constraint on a production directory only after analyzing existing duplicates.

---

# 39. Lab 5 — Searches and indexes

Prepare filters:

```text
(&(objectClass=inetOrgPerson)(uid=alice))
(&(objectClass=inetOrgPerson)(mail=*@example.org))
(&(objectClass=inetOrgPerson)(departmentNumber=PLATFORM))
(&(objectClass=inetOrgPerson)(cn=*Martin*))
```

For each:

1. determine the relevant index;
2. measure before/after on a test set;
3. explain the write cost of the index.

---

# 40. Lab 6 — `manager` and DN references

Create:

```text
Alice → manager=DN de Bob
Bob   → manager=DN de Chloé
```

Then write a query or script displaying:

```text
Alice → Bob → Chloé
```

Test what happens if Bob is renamed or deleted according to the server's overlays/configurations.

---

# 41. Lab 7 — Confidentiality

Classify the following attributes:

```text
cn
mail
mobile
homePhone
employeeNumber
title
jpegPhoto
userPassword
manager
```

by visibility:

```text
public annuaire
interne authentifié
RH seulement
self seulement
jamais exposé
```

Then design the corresponding ACLs.

---

# 42. Lab 8 — OIDC integration

Architecture:

```text
OpenLDAP → Keycloak/IdP → OIDC → application
```

Define the mapping:

| LDAP | OIDC Claim |
|---|---|
| immutable identifier | `sub` |
| `uid` | `preferred_username` |
| `displayName` | `name` |
| `mail` | `email` |
| groups | `groups` or dedicated roles |

Explain why `employeeType` should not automatically become an administrator role.

---

# 43. Lab 9 — Secure Python client

Write a program that:

1. receives a `uid`;
2. correctly escapes the value;
3. performs an LDAP search;
4. returns only `displayName` and `mail`;
5. rejects multiple results when a single one is expected;
6. uses TLS;
7. logs no secrets.

Add tests for:

```text
alice
*
*)(uid=*)
alice\\2a
```

---

# 44. Lab 10 — Auxiliary business schema

Design a class:

```text
examplePerson
```

with:

```text
personId
costCenter
accountStatus
```

Constraints:

- OID under the organization's PEN;
- class `AUXILIARY`;
- `personId` single-valued;
- `accountStatus` vocabulary documented;
- no redefinition of `mail`, `uid`, or `employeeNumber`.

---

# 45. Lab 11 — Audit of an old directory

From an anonymized LDIF export, search for:

- duplicated `uid`;
- duplicated emails;
- entries without `sn`;
- empty or inconsistent `employeeNumber`;
- non-existent managers;
- sensitive data overly exposed;
- free attributes misused;
- overly large blobs.

Produce a remediation plan without breaking consumer applications.

---

# 46. Lab 12 — Full lifecycle simulation

Simulate:

1. Alice's arrival;
2. LDAP creation;
3. addition to the `developers` group;
4. manager change;
5. name change;
6. email change;
7. account suspension;
8. departure from the organization.

For each step, distinguish between:

- identity data;
- authentication;
- authorizations;
- external resources;
- audit;
- retention.

---

# 47. Final project — Design an identity directory

## Context

An organization has:

- 2,000 employees;
- 500 contractors;
- several internal applications;
- an OIDC Identity Provider;
- Linux servers;
- a mail system;
- an HR system.

## Expected work

Design:

1. the DIT;
2. the local `inetOrgPerson` profile;
3. the DN/RDN policy;
4. uniqueness constraints;
5. public and private attributes;
6. groups;
7. an auxiliary schema if necessary;
8. ACLs;
9. indexes;
10. provisioning flows;
11. the OIDC mapping;
12. the offboarding procedure;
13. backup/restore;
14. GDPR controls;
15. automated consistency tests.

## Deliverables

```text
architecture.md
schema.md
DIT.mmd
people-example.ldif
groups-example.ldif
acl.md
indexes.md
provisioning.md
security.md
tests/
```

---

# 48. Design checklist

## Schema

- [ ] `inetOrgPerson` is used for people.
- [ ] Supplementary classes have documented roles.
- [ ] No standard attribute is repurposed.
- [ ] Private attributes use controlled OIDs.

## Identity

- [ ] The immutable identifier is defined.
- [ ] `uid` has a documented policy.
- [ ] Uniqueness is not assumed implicitly.
- [ ] Changing names is supported.

## Data

- [ ] Multivalued attributes are treated as such.
- [ ] `mail` is validated on the application side.
- [ ] `employeeNumber` is treated as a string.
- [ ] `manager` contains a DN.

## Security

- [ ] TLS is used.
- [ ] Passwords do not transit in plaintext.
- [ ] Service accounts apply the principle of least privilege.
- [ ] Secrets are not stored in free attributes.
- [ ] Sensitive attributes are protected by ACLs.

## Operations

- [ ] Indexes match actual queries.
- [ ] Constraints are tested before activation.
- [ ] Backups are tested.
- [ ] DN references are managed during renames/deletions.
- [ ] Provisioning has a clear source of truth.

## GDPR

- [ ] Each data point has a purpose.
- [ ] Visibility is minimized.
- [ ] Retention duration is defined.
- [ ] Exports and logs are controlled.
- [ ] Offboarding is documented.

---

# 49. Cheat Sheet

## Class

```text
NAME       inetOrgPerson
OID        2.16.840.1.113730.3.2.2
TYPE       STRUCTURAL
SUP        organizationalPerson
RFC        2798
```

## Effective Fundamental Attributes

```text
cn           requis via person
sn           requis via person
objectClass  requis par le modèle LDAP
uid          optionnel dans inetOrgPerson
mail         optionnel
```

## Reminders

```text
SINGLE-VALUE ≠ UNIQUE
uid ≠ clé primaire LDAP
DN ≠ identifiant forcément immutable
mail accepté par LDAP ≠ adresse mail métier valide
inetOrgPerson ≠ compte Unix
inetOrgPerson ≠ protocole d'authentification
inetOrgPerson ≠ fournisseur OIDC
```

## Commands

```bash
# Lire une personne
ldapsearch -LLL -x -H ldaps://ldap.example.org \
  -b 'ou=people,dc=example,dc=org' \
  '(&(objectClass=inetOrgPerson)(uid=alice))'

# Ajouter
ldapadd -x -H ldaps://ldap.example.org -D 'cn=admin,dc=example,dc=org' -W -f alice.ldif

# Modifier
ldapmodify -x -H ldaps://ldap.example.org -D 'cn=admin,dc=example,dc=org' -W -f change.ldif
```

---

# 50. Glossary

**Attribute**
: A named data type in the LDAP schema.

**DIT**
: *Directory Information Tree*, the tree structure of entries.

**DN**
: *Distinguished Name*, the full name of an entry in the DIT.

**RDN**
: *Relative Distinguished Name*, the local component of a DN.

**Object class**
: Definition determining permitted/required attributes of an entry.

**STRUCTURAL**
: Class participating in the primary structural nature of the entry.

**AUXILIARY**
: Class allowing additional attributes to be added.

**MUST**
: Attribute required by the class schema.

**MAY**
: Attribute permitted but not required.

**LDAP Syntax**
: Representation and form constraints of a value.

**Matching rule**
: Rule used to compare values during searches and operations.

**SINGLE-VALUE**
: Only one value per entry for this attribute; does not mean unique in the directory.

**OID**
: *Object Identifier*, a global numeric identifier for a schema element.

**LDIF**
: Text-based format for exchanging and modifying LDAP data.

**ACL**
: Access control rules implemented by the server.

---

# 51. References

## Main Standards

- RFC 2798 — *Definition of the inetOrgPerson LDAP Object Class* : https://www.rfc-editor.org/rfc/rfc2798
- RFC 4510 — *LDAP: Technical Specification Road Map* : https://www.rfc-editor.org/rfc/rfc4510
- RFC 4511 — *LDAP: The Protocol* : https://www.rfc-editor.org/rfc/rfc4511
- RFC 4512 — *LDAP: Directory Information Models* : https://www.rfc-editor.org/rfc/rfc4512
- RFC 4513 — *LDAP: Authentication Methods and Security Mechanisms* : https://www.rfc-editor.org/rfc/rfc4513
- RFC 4514 — *LDAP: String Representation of Distinguished Names* : https://www.rfc-editor.org/rfc/rfc4514
- RFC 4515 — *LDAP: String Representation of Search Filters* : https://www.rfc-editor.org/rfc/rfc4515
- RFC 4517 — *LDAP: Syntaxes and Matching Rules* : https://www.rfc-editor.org/rfc/rfc4517
- RFC 4519 — *LDAP: Schema for User Applications* : https://www.rfc-editor.org/rfc/rfc4519
- RFC 4523 — *LDAP Schema Definitions for X.509 Certificates* : https://www.rfc-editor.org/rfc/rfc4523
- RFC 4524 — *COSINE LDAP/X.500 Schema* : https://www.rfc-editor.org/rfc/rfc4524

## OpenLDAP

- OpenLDAP Administrator's Guide : https://www.openldap.org/doc/admin26/
- Overlays, particularly `unique` : https://www.openldap.org/doc/admin26/overlays.html

## Related Courses

- [[LDAP]]
- [[OAuth OpenID]]
- [[Règlement Général sur la Protection des Données (RGPD)]]
- [[Sécurité avancée sous Linux]]

---

# Conclusion

`inetOrgPerson` is an old but still very useful object class because it provides a **common and stable vocabulary** for representing people in LDAP.

The challenge is not to learn a list of attributes. It lies in understanding the separation between:

```text
schéma LDAP
    ↓
ce qui est techniquement autorisé

politique d'annuaire
    ↓
ce qui est obligatoire, unique ou visible dans l'organisation

applications / IAM
    ↓
ce qui est utilisé pour l'identité, l'authentification et l'autorisation
```

A good implementation retains standard attributes when they are appropriate, precisely documents their local semantics, adds explicit constraints when necessary, and protects personal data according to the principle of least privilege.
