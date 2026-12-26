---
schema_version: 1
uid: 01M02EX5C7N07HE8Q8JE9HYZ8J
titre: Solid (Social Linked Data)
aliases:
- SOLID
- Solid Project
- Social Linked Data
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- web-semantique
- decentralisation
- solid
- rdf
- vie-privee
resume: 'Comprehensive course on Solid: Pods, WebID, RDF/Linked Data, HTTP protocol, Solid-OIDC, WAC/ACP, Community Solid Server, application development, notifications, security, and interoperability.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-25
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C743KQCWZ60WYSHSWN
empreinte_source: 099cb3599acca96cdbdea0fb1eab843b
---
# Solid (Social Linked Data)

> [!abstract] Objective
> Understand the Solid (Social Linked Data) project: separate data from applications into personal pods, describe this data using RDF and Linked Data, authenticate with Solid-OIDC, control access with WAC and ACP, then develop a client application and deploy a community server (Community Solid Server) while being aware of the actual state of the ecosystem in 2026.

See also: [[HTTP]], [[OAuth OpenID]], [[SPARQL et RDF]], [[Javascript]], [[Identité numérique européenne]].

> [!important]
> This course covers the **Solid** project initiated by Tim Berners-Lee around the decentralized Web and linked data. It should not be confused with the five object-oriented design principles **SOLID**, covered in [[Principes SOLID en COO]].

## Table of Contents

1. [[#1. Understanding Solid]]
2. [[#2. Project status and specifications as of 2026]]
3. [[#3. General architecture]]
4. [[#4. RDF, Linked Data, and vocabularies]]
5. [[#5. The Solid Protocol and HTTP Resources]]
6. [[#6. WebID and Identity]]
7. [[#7. Authentication with Solid-OIDC]]
8. [[#8. Authorization: WAC and ACP]]
9. [[#9. Installing a Modern Solid Server]]
10. [[#10. Manipulate a Pod with HTTP]]
11. [[#11. Develop a Solid application in JavaScript]]
12. [[#12. Structure application data]]
13. [[#13. Notifications and Synchronization]]
14. [[#14. Security, Privacy, and Threat Model]]
15. [[#15. Interoperability and Portability]]
16. [[#16. Deployment and Operations]]
17. [[#17. Limitations, Maturity, and Architecture Choices]]
18. [[#18. Use Cases]]
19. [[#19. Practical Work]]
20. [[#20. Final Project]]
21. [[#21. Checklist]]
22. [[#22. Glossary]]
23. [[#23. Sources and references]]

---

# 1. Understanding Solid

## 1.1 What is Solid?

**Solid** is a decentralized Web project aiming to separate:

- the **applications**;
- the **data**;
- the **identity**;
- and the **access rules**.

In a traditional Web application, the application provider typically controls all of these at the same time:

```text
Application
    |
    +-- interface
    +-- logique métier
    +-- base de données
    +-- compte utilisateur
    +-- autorisations
```

Users may occasionally export their data, but it usually remains tied to the provider.

The idea behind Solid is different:

```text
                  +-------------------+
                  |   Application A   |
                  +---------+---------+
                            |
                            | HTTP + autorisation
                            v
+-------------+      +------+-------+      +-------------+
| Application | ---> |     Pod      | <--- | Application |
|      B      |      | de l'utilisateur    |      C      |
+-------------+      +------+-------+      +-------------+
                            |
                            v
                     données contrôlées
                     indépendamment
                     des applications
```

A Solid application must be able to work with data hosted elsewhere than its publisher.

## 1.2 What does "Solid" mean?

The name is historically associated with **Social Linked Data**.

In modern documentation, the project is generally written as **Solid** rather than as an acronym in capital letters.

The goal is not to create a "new Internet," but to extend Web principles with:

- Web identifiers;
- independently controlled storage spaces;
- linked data;
- authentication mechanisms;
- interoperable authorization mechanisms.

## 1.3 Goals

Solid aims to improve, among other things:

### Data Control

Users choose where their data is hosted.

### Portability

Switching applications should not require abandoning one's data.

### Interoperability

Multiple applications can theoretically understand and manipulate the same data through shared vocabularies.

### Decoupling

Applications are not necessarily the owners of the database.

### Decentralized Identity

User identifiers can be independent of any particular application.

### Privacy

The model facilitates an architecture where data is not automatically centralized with each application provider.

> [!warning]
> Solid does not guarantee privacy on its own. A poor server, overly permissive application, token leak, incorrect ACL, or vocabulary containing too much information can still expose data.

## 1.4 Solid is not a blockchain

Solid does not rely on a blockchain.

The essential properties are based on Web technologies:

- HTTP;
- URI/IRI;
- RDF;
- Linked Data;
- OpenID Connect;
- OAuth;
- access controls;
- Web Linking.

There is no need for:

- distributed consensus;
- proof of work;
- crypto token;
- immutable global ledger.

## 1.5 Solid is not just a personal cloud

A Pod resembles a personal Web storage space, but the model goes further.

Resources can be:

- addressable by URI;
- described in RDF;
- linked to each other;
- shared with agents or applications;
- discovered from a Web identity.

Therefore, the Pod is part of a **Linked Data** architecture, and not just a remote disk.

---

# 2. Project status and specifications as of 2026

## 2.1 A key point: Solid is not a finalized W3C standard

As of August 29, 2026, the main Solid documents are published by the **W3C Solid Community Group**.

They should not be presented as finalized **W3C Recommendations**.

The **Solid Protocol** is, for example:

```text
Version : 0.11.0
Statut  : Community Group Draft
```

A Community Group specification can be very useful and implemented, but its status differs from that of a normative W3C Recommendation.

## 2.2 Main documents

Among the important documents:

| Item | Role |
|---|---|
| Solid Protocol | behavior of Solid servers and clients |
| Solid WebID Profile | profile associated with a WebID |
| Solid-OIDC | OpenID Connect-based authentication |
| Web Access Control (WAC) | RDF ACL model |
| Access Control Policy (ACP) | richer authorization model |
| Solid Notifications Protocol | modification notifications |
| Solid Application Interoperability | work on application interoperability |

## 2.3 Versions and maturity

It is always important to distinguish:

```text
standard Web stable
        +
spécification Solid communautaire
        +
implémentation serveur
        +
bibliothèque cliente
```

For example:

- HTTP is a mature IETF standard;
- RDF is a mature W3C standard;
- OpenID Connect is widely deployed;
- Solid Protocol remains a Community Group Draft;
- a Solid server may support only a subset of optional features.

## 2.4 Do not confuse Solid Project and SolidJS

There is also a JavaScript framework named **SolidJS**.

```text
Solid Project    -> données décentralisées / Pods / WebID
SolidJS          -> framework d'interface JavaScript
```

These are two different projects.

---

# 3. General architecture

## 3.1 Actors

A Solid architecture involves several roles.

### Agent

A person, organization, program, or entity acting on resources.

### WebID

Web identifier of the agent.

Example:

```text
https://alice.example/profile/card#me
```

### Pod

Storage space containing the user's resources.

### Resource Server

HTTP server hosting Solid resources.

### Identity Provider / OpenID Provider

Service that authenticates the user and participates in the Solid-OIDC mechanism.

### Client

Application accessing the Pod.

## 3.2 Decoupling identity, storage, and application

Conceptually:

```text
+----------------+
|     WebID      |
| identité Web   |
+--------+-------+
         |
         | référence
         v
+----------------+          +----------------+
| Identity       |          |      Pod       |
| Provider       |          | Resource Server|
+-------+--------+          +-------+--------+
        ^                           ^
        | OIDC                      | HTTP
        |                           |
        +------------+--------------+
                     |
              +------+------+
              | Application |
              +-------------+
```

These components can be provided by the same operator, but the model does not require it conceptually.

## 3.3 Resources and containers

Solid follows a Web resources model.

A Pod may resemble:

```text
https://pod.example/alice/
├── profile/
│   └── card
├── private/
│   ├── notes/
│   └── finance/
├── public/
│   └── about
└── contacts/
    ├── bob
    └── claire
```

A path ending in `/` represents a **container**.

Example:

```text
https://pod.example/alice/contacts/
```

A resource:

```text
https://pod.example/alice/contacts/bob
```

## 3.4 Linked Data Platform

Solid adopts many principles from the **Linked Data Platform (LDP)**.

A container can describe its members via RDF.

Conceptually:

```turtle
@prefix ldp: <http://www.w3.org/ns/ldp#>.

<> a ldp:Container ;
   ldp:contains <bob>, <claire> .
```

> [!important]
> Do not manually modify the containment triples of a container as if they were ordinary RDF resources. Their management is handled by the server.

---

# 4. RDF, Linked Data, and vocabularies

See also courses dedicated to the Semantic Web if present in the notes.

## 4.1 Why RDF?

Solid does not aim solely to store files.

For structured data, RDF allows expressing explicit relationships:

```text
sujet -- prédicat --> objet
```

Example:

```text
Alice -- connaît --> Bob
```

In RDF:

```turtle
@prefix foaf: <http://xmlns.com/foaf/0.1/>.

<#me> foaf:knows <https://bob.example/profile/card#me> .
```

## 4.2 URI as identifiers

An RDF value can reference another Web resource.

Example:

```turtle
<#me>
    a foaf:Person ;
    foaf:name "Alice" ;
    foaf:knows <https://bob.example/profile/card#me> .
```

The link to Bob is not a simple opaque string: it is an IRI.

## 4.3 Turtle

Turtle is particularly convenient for reading and writing RDF by hand.

Example:

```turtle
@prefix schema: <https://schema.org/>.
@prefix foaf: <http://xmlns.com/foaf/0.1/>.

<#me>
    a schema:Person, foaf:Person ;
    schema:name "Alice Dupont" ;
    schema:email <mailto:alice@example.org> .
```

## 4.4 JSON-LD

The same idea can be represented in JSON-LD:

```json
{
  "@context": {
    "schema": "https://schema.org/"
  },
  "@id": "#me",
  "@type": "schema:Person",
  "schema:name": "Alice Dupont"
}
```

The Solid Protocol specifically provides for RDF representations in:

```text
text/turtle
application/ld+json
```

## 4.5 Vocabulary

A vocabulary defines reusable terms.

Examples:

- RDF;
- RDFS;
- OWL;
- FOAF;
- Schema.org;
- vCard;
- Dublin Core;
- ActivityStreams.

A good model avoids inventing new terms:

```text
https://mon-app.example/vocabulaire/name
```

if an appropriate interoperable term already exists.

## 4.6 Avoid overusing vocabularies

Interoperability does not mean stacking as many ontologies as possible.

It is necessary to choose:

- stable terms;
- understood by the ecosystem;
- adapted to the business need.

## 4.7 SPARQL: the real role in Solid

SPARQL is the standard query language for RDF graphs.

Example:

```sparql
PREFIX schema: <https://schema.org/>

SELECT ?name
WHERE {
  ?person a schema:Person ;
          schema:name ?name .
}
```

However, a common simplification needs to be corrected:

> [!important]
> **A Solid Pod is not necessarily a SPARQL endpoint.**

The fundamental Solid API is **HTTP resource-oriented**.

Documents are retrieved:

```http
GET /contacts/bob
```

then their RDF is processed.

Some servers, backends, or tools may expose SPARQL, but a portable application should not assume that a Pod automatically provides:

```text
/sparql
```

## 4.8 N3 Patch

To modify an RDF resource, the Solid Protocol mandates support for **N3 Patches**.

Example:

```n3
@prefix solid: <http://www.w3.org/ns/solid/terms#>.
@prefix schema: <https://schema.org/>.

_:patch
    a solid:InsertDeletePatch ;
    solid:where {
        ?person schema:name "Alice" .
    } ;
    solid:deletes {
        ?person schema:name "Alice" .
    } ;
    solid:inserts {
        ?person schema:name "Alice Dupont" .
    } .
```

Request:

```http
PATCH /profile/card HTTP/1.1
Content-Type: text/n3
```

N3 Patch reuses triple patterns similar to SPARQL, but **N3 Patch and SPARQL Update are not the same interface**.

---

# 5. The Solid Protocol and HTTP Resources

## 5.1 HTTP remains central

A Solid application uses standard HTTP methods:

| Method | Usage |
|---|---|
| `GET` | read |
| `HEAD` | metadata without body |
| `OPTIONS` | discover certain capabilities |
| `POST` | create within a container |
| `PUT` | create/replace a resource |
| `PATCH` | modify a resource |
| `DELETE` | delete |

## 5.2 Reading a resource

```bash
curl \
  -H 'Accept: text/turtle' \
  https://pod.example/alice/public/profile
```

Possible response:

```http
HTTP/1.1 200 OK
Content-Type: text/turtle
ETag: "abc123"
```

## 5.3 Creating with PUT

```bash
curl \
  -X PUT \
  -H 'Content-Type: text/turtle' \
  --data-binary '@note.ttl' \
  https://pod.example/alice/notes/note-001
```

## 5.4 Creating within a container with POST

```bash
curl \
  -X POST \
  -H 'Content-Type: text/turtle' \
  -H 'Slug: note-001' \
  --data-binary '@note.ttl' \
  https://pod.example/alice/notes/
```

The server remains free to determine the final URI.

It may respond, for example:

```http
Location: https://pod.example/alice/notes/note-001
```

## 5.5 Conditional updates

Concurrent updates are a real problem.

Client A:

```text
GET resource -> version 1
```

Client B:

```text
GET resource -> version 1
PUT resource -> version 2
```

Then A:

```text
PUT copie de version 1
```

A risks overwriting B's changes.

HTTP mechanisms such as:

```text
ETag
If-Match
If-None-Match
```

allow avoiding part of these conflicts.

Example:

```http
If-Match: "abc123"
```

## 5.6 Discovering capabilities

A Solid response may contain various `Link` headers.

Conceptual example:

```http
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
```

The application must learn to read HTTP metadata rather than hardcode assumptions about the server.

## 5.7 Containers

A path ending with `/` denotes a container.

```text
/notes/       -> conteneur
/notes/123    -> ressource
```

A Solid server must maintain hierarchy consistency.

## 5.8 RDF resources and binary resources

A Pod can contain:

### RDF

```text
profile
contacts
préférences
métadonnées
```

### Non-RDF

```text
image.jpg
archive.zip
document.pdf
model.safetensors
```

Solid does not require all content to be converted to RDF.

A good architecture can store:

```text
/document.pdf
/document-metadata
```

with metadata in RDF and content in binary.

---

# 6. WebID and Identity

## 6.1 Definition

A **WebID** is an HTTP(S) URI identifying an agent.

Example:

```text
https://alice.example/profile/card#me
```

This URI can be dereferenced to obtain an RDF document.

## 6.2 Fragment `#me`

In:

```text
https://alice.example/profile/card#me
```

the HTTP resource is:

```text
https://alice.example/profile/card
```

and the RDF fragment is:

```text
#me
```

The document may contain:

```turtle
@prefix foaf: <http://xmlns.com/foaf/0.1/>.
@prefix solid: <http://www.w3.org/ns/solid/terms#>.

<#me>
    a foaf:Person ;
    foaf:name "Alice" ;
    solid:oidcIssuer <https://id.example/> .
```

## 6.3 WebID is not a password

A WebID is an **identifier**, not proof of identity.

Knowing:

```text
https://alice.example/profile/card#me
```

does not allow impersonating Alice.

## 6.4 WebID and public profile

The profile document can contain useful information for discovery.

However, it should not be published without reflection:

- date of birth;
- personal address;
- phone number;
- private relationships;
- internal identifiers;
- secrets.

## 6.5 URI Stability

A Web identity benefits from a durable URI.

Changing domains or URI structure can break many links.

Principle:

```text
Cool URIs don't change
```

---

# 7. Authentication with Solid-OIDC

See also [[OAuth OpenID]].

## 7.1 Authentication and Authorization Are Different

### Authentication

> Who are you?

### Authorization

> Do you have permission to read or modify this resource?

Solid separates these two issues.

## 7.2 Solid-OIDC

Solid-OIDC extends OpenID Connect/OAuth mechanisms for the Solid environment.

It notably uses:

- Authorization Code Flow;
- PKCE;
- WebID;
- DPoP;
- issuer discovery.

## 7.3 Simplified Flow

```text
Application
    |
    | 1. login
    v
Identity Provider
    |
    | 2. authentification utilisateur
    |
    | 3. redirection
    v
Application
    |
    | 4. requête authentifiée
    v
Resource Server
```

## 7.4 DPoP

DPoP allows binding a token to a cryptographic key held by the client.

This reduces the risk that a stolen token can be reused directly as a simple bearer token.

Conceptually:

```text
token
  +
preuve signée
  +
clé du client
```

## 7.5 Never Manually Implement Solid-OIDC Without Reason

OAuth/OIDC contains numerous security details:

- PKCE;
- state;
- nonce;
- issuer validation;
- audience validation;
- rotation;
- expiration;
- DPoP proof.

In practice, using a maintained library is preferable.

---

# 8. Authorization: WAC and ACP

## 8.1 Two Models

The Solid ecosystem has notably worked on:

- **WAC** — Web Access Control;
- **ACP** — Access Control Policy.

They should not be mixed as if they were the same format.

## 8.2 WAC

WAC relies on ACLs described in RDF.

Conceptual example:

```turtle
@prefix acl: <http://www.w3.org/ns/auth/acl#>.

<#alice>
    a acl:Authorization ;
    acl:agent <https://alice.example/profile/card#me> ;
    acl:accessTo <./document> ;
    acl:mode acl:Read, acl:Write .
```

## 8.3 WAC Modes

Notable modes include:

```text
acl:Read
acl:Write
acl:Append
acl:Control
```

## 8.4 Container ACLs

Access to a container can define rules for:

- the container itself;
- its members;
- descendants according to applicable mechanisms.

It is necessary to test the actual behavior of the server used.

## 8.5 ACP

ACP proposes a richer model around:

- Access Control Resources;
- Access Controls;
- Policies;
- Matchers;
- allow;
- deny.

Conceptually:

```text
resource
   |
   v
Access Control
   |
   v
Policy
   |
   +-- allow Read
   +-- matcher agent = Alice
   +-- matcher client = Application X
```

## 8.6 Why ACP Might Be Useful

WAC efficiently expresses many common ACLs.

ACP aims to allow more composable and contextual policies.

Conceptual example:

```text
autoriser lecture
SI
    agent = Alice
ET
    client = Application Notes
```

## 8.7 Do Not Hardcode Access Models

A portable application must detect supported mechanisms on the server or use an appropriate client layer.

Avoid:

```javascript
const aclUrl = resourceUrl + ".acl";
```

as a universal assumption.

## 8.8 Principle of Least Privilege

A notes application typically does not need:

```text
Control sur tout le Pod
```

It should request only the necessary access.

Example:

```text
/notes/
    Read
    Write
```

rather than:

```text
/
    Read
    Write
    Control
```

---

# 9. Installing a Modern Solid Server

## 9.1 Old Recommendation to Abandon

The old course recommended:

```bash
npm install -g solid-server
```

This command corresponds to the old **Node Solid Server** and should no longer be the default recommendation for starting a new lab.

By 2026, a reference choice for learning and testing is:

**Community Solid Server (CSS)**.

## 9.2 Reference Version

As of August 29, 2026:

```text
Community Solid Server 7.2.0
```

Version 7.2.0 was released on July 22, 2026.

## 9.3 Preparing Node.js

The server requires Node.js 18 or higher.

For a new environment, prefer a maintained LTS version of Node.js.

Verify:

```bash
node --version
npm --version
```

## 9.4 Quickly Launching CSS

```bash
npx @solid/community-server
```

Then:

```text
http://localhost:3000/
```

The default server can use in-memory storage.

> [!warning]
> In-memory storage is suitable for labs, not for data preservation.

## 9.5 Persistent File Storage

```bash
npx @solid/community-server \
  -c @css:config/file.json \
  -f .data
```

Data is then stored in:

```text
.data/
```

## 9.6 Installing as a Project Dependency

```bash
mkdir solid-lab
cd solid-lab
npm init -y
npm install @solid/community-server
```

Then use the project's scripts.

This avoids depending on a global npm installation.

## 9.7 Docker

A containerized installation may be useful for:

- isolate the server;
- reproduce environments;
- automate tests.

Conceptually:

```bash
docker run --rm \
  -p 3000:3000 \
  -v "$PWD/data:/data" \
  solidproject/community-server
```

> [!note]
> The exact options depend on the image configuration and version used. Always verify the documentation of the deployed version.

## 9.8 CSS Configuration

The Community Solid Server is modular.

It allows modifying, for example:

- storage;
- authentication;
- authorization;
- identity;
- notifications;
- logging;
- routing.

It uses **Components.js** for composing its modules.

## 9.9 Never use an "unsafe" configuration in production

Some tutorials show how to disable authorization to understand the server.

This is acceptable only in an isolated lab.

```text
Internet
   |
   X  configuration sans autorisation
```

---

# 10. Manipulate a Pod with HTTP

## 10.1 Start with raw HTTP

Before using a client library, it's useful to understand the protocol.

## 10.2 OPTIONS

```bash
curl -i -X OPTIONS http://localhost:3000/
```

Observe:

- `Allow`;
- `Accept-Patch`;
- `Accept-Post`;
- `Link`.

## 10.3 Create an RDF resource

Create `note.ttl`:

```turtle
@prefix schema: <https://schema.org/>.

<#note>
    a schema:CreativeWork ;
    schema:name "Première note Solid" ;
    schema:text "Bonjour depuis mon Pod" .
```

Then:

```bash
curl -i \
  -X PUT \
  -H 'Content-Type: text/turtle' \
  --data-binary '@note.ttl' \
  http://localhost:3000/notes/note-001
```

## 10.4 Read

```bash
curl -i \
  -H 'Accept: text/turtle' \
  http://localhost:3000/notes/note-001
```

## 10.5 Delete

```bash
curl -i \
  -X DELETE \
  http://localhost:3000/notes/note-001
```

## 10.6 Authentication

The previous examples are simple when a resource is public or in a lab configuration.

For a protected resource, it's not sufficient to arbitrarily add:

```http
Authorization: Bearer ...
```

The application must follow the server's authentication mechanism, particularly Solid-OIDC when it is used.

---

# 11. Develop a Solid application in JavaScript

## 11.1 Inrupt Libraries

The Inrupt ecosystem provides several useful JavaScript libraries:

```text
@inrupt/solid-client
@inrupt/solid-client-authn-browser
@inrupt/solid-client-authn-node
@inrupt/solid-client-access-grants
@inrupt/solid-client-notifications
```

These libraries offer a practical choice, but **Solid is not limited to Inrupt**.

## 11.2 Install

```bash
npm install \
  @inrupt/solid-client \
  @inrupt/solid-client-authn-browser \
  @inrupt/vocab-common-rdf
```

## 11.3 Browser session

```javascript
import {
  getDefaultSession,
  handleIncomingRedirect,
  login,
  logout,
} from "@inrupt/solid-client-authn-browser";

const session = getDefaultSession();

await handleIncomingRedirect({
  restorePreviousSession: true,
});

if (!session.info.isLoggedIn) {
  await login({
    oidcIssuer: "https://idp.example/",
    redirectUrl: window.location.href,
    clientName: "Mon application Solid",
  });
}

console.log(session.info.webId);
```

## 11.4 Authenticated `fetch`

Once the session is open:

```javascript
const authenticatedFetch = session.fetch;
```

This is the `fetch` that should be passed to functions accessing protected resources.

## 11.5 Read an RDF dataset

```javascript
import {
  getSolidDataset,
} from "@inrupt/solid-client";

const dataset = await getSolidDataset(
  "https://pod.example/alice/notes/note-001",
  {
    fetch: session.fetch,
  },
);
```

## 11.6 Read a Thing

A `Thing` represents a set of RDF properties related to a subject.

```javascript
import {
  getThing,
  getStringNoLocale,
} from "@inrupt/solid-client";

const resourceUrl =
  "https://pod.example/alice/notes/note-001";

const note = getThing(
  dataset,
  `${resourceUrl}#note`,
);

const title = getStringNoLocale(
  note,
  "https://schema.org/name",
);

console.log(title);
```

> [!warning]
> `getThing()` may return nothing. Production code must handle this case.

## 11.7 Create a dataset

```javascript
import {
  createSolidDataset,
  createThing,
  setStringNoLocale,
  setThing,
  saveSolidDatasetAt,
} from "@inrupt/solid-client";

const SCHEMA = "https://schema.org/";

let dataset = createSolidDataset();

let note = createThing({
  name: "note",
});

note = setStringNoLocale(
  note,
  `${SCHEMA}name`,
  "Cours Solid",
);

note = setStringNoLocale(
  note,
  `${SCHEMA}text`,
  "Une note stockée dans un Pod",
);

dataset = setThing(dataset, note);

await saveSolidDatasetAt(
  "https://pod.example/alice/notes/note-002",
  dataset,
  {
    fetch: session.fetch,
  },
);
```

## 11.8 Error handling

```javascript
try {
  const dataset = await getSolidDataset(url, {
    fetch: session.fetch,
  });
} catch (error) {
  console.error("Impossible de lire la ressource", error);
}
```

In production, distinguish between:

```text
401 -> authentification nécessaire/incorrecte
403 -> accès refusé
404 -> absent ou éventuellement masqué
409 -> conflit
412 -> précondition échouée
5xx -> problème serveur
```

## 11.9 Do not naively concatenate URIs

Avoid:

```javascript
const url = pod + "/notes/" + id;
```

if `pod` might already end with `/`.

Use:

```javascript
const url = new URL(`notes/${id}`, podUrl);
```

## 11.10 Logout

```javascript
await logout();
```

An application must provide a clear UX for:

- the connected state;
- the current identity;
- the current Pod;
- logout. 

---

# 12. Structure application data

## 12.1 The real challenge: the data model

Making a `GET` or `PUT` is simple.

The challenge is to allow multiple applications to understand the same content.

## 12.2 Example of poor modeling

```turtle
@prefix app: <https://mon-app.example/ns#>.

<#note>
    app:t "Mon titre" ;
    app:c "Mon contenu" ;
    app:d "2026-08-29" .
```

Another application has no way of knowing what the following terms mean:

```text
app:t
app:c
app:d
```


## 12.3 More interoperable example

```turtle
@prefix schema: <https://schema.org/>.

<#note>
    a schema:CreativeWork ;
    schema:name "Mon titre" ;
    schema:text "Mon contenu" ;
    schema:dateCreated "2026-08-29" .
```

## 12.4 Separate the application domain

Avoid making data depend on the interface.

Bad:

```turtle
<#task>
    app:displayInRed true .
```

Better:

```turtle
<#task>
    schema:status "blocked" .
```

Then the application decides that:

```text
blocked -> rouge
```

## 12.5 Stable URIs

A data item can be referenced from multiple documents.

Example:

```text
https://pod.example/alice/tasks/01#task
```

Changing this URI without redirection can break references.

## 12.6 Document distribution

Two strategies:

### One large document

```text
/tasks
```

Advantages:

- fewer requests;
- simple to start.

Disadvantages:

- more frequent conflicts;
- less granular authorization;
- large document to reload.

### One resource per object

```text
/tasks/001
/tasks/002
/tasks/003
```

Advantages:

- granular sharing;
- independent updates;
- better concurrency.

Disadvantages:

- more requests;
- more complex discovery.

## 12.7 Private and public data

Avoid mixing:

```text
profil public
+
données médicales privées
```

in the same RDF document if their access rules differ.

The resource boundaries must take into account authorization boundaries.

---

# 13. Notifications and Synchronization

## 13.1 Why Notifications?

An application could refresh a resource every second:

```text
GET
GET
GET
GET
GET
```

This is polling and it wastes:

- bandwidth;
- CPU;
- battery;
- quotas.

## 13.2 Solid Notifications Protocol

The notifications protocol defines a way to:

1. discover capabilities;
2. create a subscription;
3. establish a channel;
4. receive changes.

The model is extensible and can use different channel types.

## 13.3 A Notification Is Not Necessarily the Data

A notification can simply indicate:

```text
la ressource X a changé
```

The application then retrieves the current state.

This separation facilitates:

- access control;
- consistency;
- recovery after disconnection.

## 13.4 Do Not Assume WebSocket

Older Solid implementations relied heavily on specific WebSocket mechanisms.

A modern application should prefer server capability discovery over assuming:

```text
ws://pod.example
```

## 13.5 Robust Strategy

```text
notification reçue
        |
        v
invalidation du cache
        |
        v
GET conditionnel
        |
        v
mise à jour UI
```

## 13.6 Deduplication

Distributed systems can produce:

- duplicate notifications;
- delayed events;
- reconnections.

The client should be as idempotent as possible.

---

# 14. Security, Privacy, and Threat Model

## 14.1 Solid Does Not Eliminate the Need for Application Security

The fact that the user controls a Pod does not automatically make applications secure.

Classic threats:

- XSS;
- CSRF depending on architecture;
- injection;
- token leakage;
- SSRF on the server side;
- compromised dependencies;
- overly permissive ACLs;
- CORS errors;
- uncontrolled OAuth redirects;
- logging of sensitive data.

## 14.2 XSS and Tokens

If malicious JavaScript executes in the context of an authenticated application, it could potentially exploit the session.

XSS defense remains essential:

- escaping;
- CSP;
- no untrusted HTML injection;
- controlled dependencies.

## 14.3 Principle of Least Privilege

An application should request:

```text
uniquement les conteneurs nécessaires
uniquement les modes nécessaires
uniquement pendant la durée nécessaire
```

## 14.4 Separate Sensitivity Categories

Example:

```text
/public/
    profil public

/shared/
    documents partagés

/private/
    notes personnelles

/health/
    données sensibles
```

This facilitates access policies.

## 14.5 RDF Data and Inferences

The risk is not only explicit content.

Links can reveal information through correlation.

Example:

```text
Alice -> membre de -> groupe X
Alice -> consulte -> clinique Y
```

Even without explicit diagnosis, inferences can be sensitive.

## 14.6 Metadata

Metadata can reveal:

- timing;
- access frequency;
- resource structure;
- relationships;
- file sizes.

Transport encryption does not hide everything from the server.

## 14.7 HTTPS

In production:

```text
HTTP -> interdit pour les identités et données sensibles
HTTPS -> obligatoire
```

TLS protects the transport.

It does not protect against:

- compromised server;
- compromised application;
- malicious authorized user.

## 14.8 Backup

Controlling your data also involves the responsibility of not losing it.

Plan for:

- backup;
- tested restoration;
- versioning if necessary;
- appropriate replication;
- encrypted backups.

## 14.9 Deletion

A `DELETE` request does not necessarily guarantee immediate disappearance of:

- backups;
- caches;
- logs;
- third-party copies already authorized.

Retention policies remain necessary.

## 14.10 Third-Party Applications

Before authorizing an application:

- identify its publisher;
- understand the permissions;
- limit resources;
- know how to revoke access.

---

# 15. Interoperability and Portability

## 15.1 Syntax and Semantic Portability

Two applications can read the same Turtle without actually understanding the same concepts.

It is necessary to distinguish between:

### Syntax Interoperability

```text
les deux savent lire RDF
```

### Semantic Interoperability

```text
les deux comprennent la signification des termes
```

### Behavioral Interoperability

```text
les deux interprètent correctement les workflows
```

## 15.2 Application Interoperability

The **Solid Application Interoperability** effort aims to improve the ability of applications and social agents to share and understand data from a Pod.

As of 2026, this effort remains a **Draft Community Group Report** and should not be assumed universally implemented.

## 15.3 Discovery

Avoid coding:

```javascript
const contacts = `${pod}/contacts/`;
```

as universal truth.

Two users may organize their Pods differently.

Discovering resources and data conventions is an important challenge.

## 15.4 Provider Migration

One goal of Solid is to enable:

```text
Pod Provider A
      |
      | migration
      v
Pod Provider B
```

However, a real migration must handle:

- data;
- URIs;
- WebID;
- ACL/policies;
- incoming links;
- authorized clients;
- notifications.

## 15.5 URIs Make Migration Tricky

If all data uses:

```text
https://provider-a.example/alice/...
```

a migration to:

```text
https://provider-b.example/alice/...
```

may break links.

Hence, depending on the architecture, it's beneficial to control your domain or plan for a durable identifier strategy.

---

# 16. Deployment and Operations

## 16.1 Separate Lab and Production

Lab:

```text
localhost
stockage mémoire
utilisateur de test
```

Production:

```text
HTTPS
stockage persistant
sauvegardes
monitoring
rotation des secrets
durcissement
mises à jour
```

## 16.2 Reverse Proxy

A common architecture:

```text
Internet
   |
   v
Nginx / Caddy / Traefik
   |
   | HTTPS / reverse proxy
   v
Community Solid Server
   |
   v
stockage
```

## 16.3 Proxy Headers

Verify:

- `Host`;
- `X-Forwarded-Proto`;
- client address;
- maximum request size;
- timeouts.

Misconfiguration can lead to:

- incorrect URLs;
- HTTP redirects;
- OIDC errors;
- proxy trust issues.

## 16.4 Backups

A backup must include all data necessary for actual operation:

- Pod resources;
- metadata;
- configuration;
- identity state according to the architecture;
- secrets separately and securely.

## 16.5 Monitoring

Monitor:

```text
latence HTTP
5xx
401/403 anormaux
espace disque
CPU
RAM
nombre de connexions
expiration certificats
backups
```

## 16.6 Logging

Do not log unnecessarily:

- Authorization headers;
- tokens;
- cookies;
- personal RDF data;
- URLs containing sensitive information.

## 16.7 Updates

Before a major update:

1. read release notes;
2. back up;
3. test on staging;
4. verify OIDC;
5. verify WAC/ACP;
6. verify notifications;
7. verify clients;
8. plan for rollback.

## 16.8 Community Solid Server 7.2.0

The 7.x branch remains active as of 2026.

The 7.2.0 release notably strengthened certain security behaviors, including controls related to SSRF risks in token property validation.

This is a good reason not to freeze an older server simply because it works.

---

# 17. Limitations, Maturity, and Architecture Choices

## 17.1 Solid Is Not a Magic Solution

Solid brings interesting properties but also complexity.

A conventional application:

```text
frontend -> API -> DB
```

may be simpler to build and operate.

A Solid application must handle:

- remote data;
- external identities;
- distributed authorization;
- vocabularies;
- Pod availability;
- server compatibility;
- migrations.

## 17.2 The Cost of Interoperability

Interoperability requires thinking about:

- models;
- URIs;
- versions;
- vocabularies;
- policies;
- conventions.

This cost exists from the design phase.

## 17.3 Availability

If the user's Pod is unavailable:

```text
application disponible
+
données indisponibles
=
fonctionnalité indisponible
```

Decide:

- local cache?
- offline mode?
- replication?
- sync queue?
- recovery?

## 17.4 Performance

A distributed graph across many documents may require many requests.

```text
GET profil
GET préférences
GET contacts
GET document A
GET document B
...
```

Possible solutions:

- caching;
- smart grouping;
- progressive loading;
- conditional requests;
- notifications.

## 17.5 Consistency

Distributed ACID transactions across multiple resources and Pods are not necessarily available.

Example:

```text
PUT Pod Alice -> succès
PUT Pod Bob   -> échec
```

The workflow must handle partial states.

## 17.6 When Solid Is Relevant

Solid is interesting when:

- data control is central;
- multiple applications must share data;
- users must be able to choose their storage;
- the organization wants to avoid a proprietary silo;
- the domain benefits from Linked Data.

## 17.7 When a Classic Architecture May Suffice

For:

- simple internal application;
- data strictly specific to an application;
- highly transactional workflow;
- very strong latency constraints;
- team without interoperability needs;

a classic architecture may be more appropriate.

---

# 18. Use Cases

## 18.1 Decentralized Social Network

Profile and certain relationships are stored outside the application.

Applications:

```text
Client A
Client B
Client C
```

can theoretically work on the same authorized data.

## 18.2 Education

A student could maintain:

- learning path;
- skills;
- assignments;
- badges;
- preferences;

in a controlled space independently of a learning platform.

Institutions would have access only to necessary elements.

## 18.3 Health

A Pod may be considered to facilitate patient data control.

However, the medical domain imposes:

- regulation;
- audit;
- encryption;
- availability;
- traceability;
- governance;
- clinical responsibility.

Solid does not replace any of these requirements.

## 18.4 Scientific Research

Solid may be interesting for:

- consent;
- controlled sharing;
- provenance;
- linked data;
- multi-organization collaborations.

## 18.5 Enterprises

Possibilities:

- employees' personal data spaces;
- inter-organization sharing;
- professional profiles;
- federated access control.

## 18.6 Personal Applications

Realistic example tasks:

- notes;
- bookmarks;
- contacts;
- tasks;
- book library;
- recipes;
- sports journal.

---

# 19. Practical Work

# TP 1 — Read and Write Turtle

## Objective

Understand RDF independently of Solid.

Create:

```text
person.ttl
```

containing:

```turtle
@prefix schema: <https://schema.org/>.

<#me>
    a schema:Person ;
    schema:name "Alice" ;
    schema:knows <https://example.org/bob#me> .
```

Identify:

- subject;
- predicates;
- literal;
- IRI.

---

# TP 2 — Launch Community Solid Server

## Objective

Launch a modern local server.

```bash
mkdir solid-lab
cd solid-lab

npx @solid/community-server
```

Verify:

```text
http://localhost:3000/
```

Then restart with persistent storage:

```bash
npx @solid/community-server \
  -c @css:config/file.json \
  -f .data
```

Stop and restart.

Verify that data persists.

---

# TP 3 — Explore HTTP with curl

Test:

```bash
curl -i -X OPTIONS http://localhost:3000/
```

Then:

```bash
curl -i \
  -H 'Accept: text/turtle' \
  http://localhost:3000/
```

Note:

- status;
- `Content-Type`;
- `Allow`;
- `Link`;
- `Accept-Patch`.

---

# TP 4 — Create a Mini Notes Space

Create:

```text
/notes/
```

then:

```text
/notes/001
/notes/002
```

Each note must be in RDF.

Example:

```turtle
@prefix schema: <https://schema.org/>.

<#it>
    a schema:CreativeWork ;
    schema:name "Note 1" ;
    schema:text "Contenu" .
```

---

# TP 5 — WebID

Create or use a test WebID.

Identify:

```text
document du profil
fragment du WebID
OIDC issuer
storage
```

Draw the RDF graph of the profile.

---

# TP 6 — Browser Authentication

Create a small JavaScript application.

Install:

```bash
npm install \
  @inrupt/solid-client \
  @inrupt/solid-client-authn-browser
```

Implement:

- login button;
- WebID display;
- logout;
- session status.

> [!important]
> Use a lab Pod and Identity Provider. Do not develop the OAuth/OIDC flow manually.

---

# TP 7 — Notes Application

Implement:

```text
liste
création
lecture
modification
suppression
```

Data must remain in the Pod.

The application does not have its own notes database.

---

# TP 8 — Authorization

Create two test identities:

```text
Alice
Bob
```

Objective:

```text
Alice -> contrôle
Bob   -> lecture seule
```

Test:

- `GET`;
- `PUT`;
- `DELETE`.

Document whether the server uses WAC or ACP in the chosen configuration.

---

# TP 9 — Concurrency

Scenario:

1. read a resource;
2. keep its `ETag`;
3. modify the resource from a second client;
4. attempt a conditional update with the first.

Understand:

```text
If-Match
412 Precondition Failed
```

---

# TP 10 — Security

Perform a mini audit:

- server only local or HTTPS;
- minimal permissions;
- no token in logs;
- no secret in Git;
- private data separated;
- up-to-date dependencies;
- production configuration different from lab.

---

# 20. Final Project

## 20.1 Topic

Develop a **Todo Solid** application.

The user must be able to choose their Pod and keep their tasks outside the application.

## 20.2 Model

A task:

```turtle
@prefix schema: <https://schema.org/>.

<#task>
    a schema:Action ;
    schema:name "Relire le cours Solid" ;
    schema:description "Valider le chapitre OIDC" ;
    schema:startTime "2026-08-29" ;
    schema:actionStatus schema:PotentialActionStatus .
```

## 20.3 Architecture

```text
+-------------------------+
|      Todo Solid         |
| navigateur              |
+------------+------------+
             |
             | Solid-OIDC
             v
+-------------------------+
|     Identity Provider   |
+-------------------------+

             |
             | authenticated fetch
             v

+-------------------------+
|          Pod            |
| /todo/                  |
|   001                   |
|   002                   |
|   003                   |
+-------------------------+
```

## 20.4 Functions

Mandatory:

- login;
- display WebID;
- choose container;
- create;
- read;
- update;
- delete;
- logout;
- display errors.

## 20.5 Constraints

The application must not:

- store tasks in a proprietary database;
- request control over the entire Pod;
- assume a fixed Pod domain;
- insert untrusted HTML;
- store tokens in the Git repository.

## 20.6 Bonus

- offline mode;
- cache with ETag;
- notifications;
- share a task;
- documented vocabulary;
- automated tests;
- Docker;
- CI.

## 20.7 Evaluation

| Criterion | Points |
|---|---:|
| Understanding of RDF | 15 |
| Correct use of HTTP/Solid | 15 |
| Authentication | 15 |
| Authorization | 15 |
| Data model | 15 |
| Security | 10 |
| Code quality | 10 |
| Documentation | 5 |

---

# 21. Checklist

## Architecture

- [ ] Data is separated from the application.
- [ ] The Pod is not assumed to belong to the application provider.
- [ ] URIs are treated as URIs, not simple paths.
- [ ] Sensitive resources are separated.

## RDF

- [ ] Existing vocabularies are preferred.
- [ ] URIs are stable.
- [ ] Literals have required types.
- [ ] The model is documented.
- [ ] The application does not assume a universal SPARQL endpoint.

## HTTP

- [ ] `Content-Type` is correct.
- [ ] `Accept` is used.
- [ ] HTTP errors are handled.
- [ ] Concurrent updates are accounted for.
- [ ] Capabilities are discovered when necessary.

## Identity

- [ ] WebID is treated as an identifier.
- [ ] Solid-OIDC is implemented using a maintained library.
- [ ] The issuer is correctly used.
- [ ] Sessions can be revoked/logged out.

## Authorization

- [ ] The server's mechanism is identified.
- [ ] Permissions follow the least privilege principle.
- [ ] The application does not request `Control` without reason.
- [ ] Code does not construct ACL URLs based on fragile assumptions.

## Security

- [ ] HTTPS in production.
- [ ] No tokens in logs.
- [ ] No secrets in frontend or Git.
- [ ] CSP and XSS prevention.
- [ ] Dependencies are maintained.
- [ ] Backups are tested.
- [ ] Monitoring.
- [ ] Update procedure.

## Operations

- [ ] Persistent storage.
- [ ] Certificates monitored.
- [ ] Reverse proxy correctly configured.
- [ ] Backups encrypted if necessary.
- [ ] Rollback tested.
- [ ] Resources and identity documented.

---

# 22. Glossary

**ACP**
Access Control Policy. RDF authorization policy model.

**Agent**
Entity acting on resources: person, application, or other actor.

**Community Solid Server (CSS)**
Modular open source Solid server, particularly used for development, research, and testing.

**DPoP**
Demonstrating Proof of Possession. OAuth mechanism binding a token to a key.

**IRI**
Internationalized Resource Identifier. Generalization of URI used in RDF.

**LDP**
Linked Data Platform.

**Linked Data**
Principles for publishing and linking identified data on the Web.

**N3 Patch**
RDF patch format supported by the Solid Protocol for `PATCH` operations.

**OIDC**
OpenID Connect.

**Pod**
Solid data storage space.

**RDF**
Resource Description Framework.

**Resource Server**
HTTP server hosting protected resources.

**Solid-OIDC**
OIDC profile designed for the Solid environment.

**Thing**
Term used by some client libraries to represent an RDF subject and its properties.

**Turtle**
RDF textual syntax.

**WAC**
Web Access Control.

**WebID**
HTTP(S) Web identifier for an agent, dereferenceable to an RDF profile.

---

# 23. Sources and references

## Solid Project

- https://solidproject.org/
- https://solidproject.org/faq
- https://solidproject.org/TR/
- https://solidproject.org/for_developers/getting_started

## Solid Specifications

- Solid Protocol: https://solidproject.org/TR/protocol
- Web Access Control: https://solidproject.org/TR/wac
- Access Control Policy: https://solidproject.org/TR/acp
- Solid-OIDC: https://solidproject.org/TR/oidc
- Solid Notifications Protocol: https://solidproject.org/TR/notifications-protocol
- Solid Application Interoperability: https://solidproject.org/TR/sai

## Community Solid Server

- https://github.com/CommunitySolidServer/CommunitySolidServer
- https://communitysolidserver.github.io/CommunitySolidServer/latest/docs/
- https://github.com/CommunitySolidServer/tutorials

## JavaScript Libraries

- https://docs.inrupt.com/sdk/javascript-sdk
- https://docs.inrupt.com/guides/authentication-in-solid/authentication-from-browser

## Related Web Standards

- RDF: https://www.w3.org/TR/rdf11-concepts/
- Turtle: https://www.w3.org/TR/turtle/
- JSON-LD: https://www.w3.org/TR/json-ld11/
- Linked Data Platform: https://www.w3.org/TR/ldp/
- HTTP: https://www.rfc-editor.org/rfc/rfc9110
- OAuth 2.0: https://www.rfc-editor.org/rfc/rfc6749
- OpenID Connect: https://openid.net/specs/openid-connect-core-1_0.html
- DPoP: https://www.rfc-editor.org/rfc/rfc9449

---

# Conclusion

Solid proposes a foundational idea:

> **Applications should not necessarily own their users' data.**

Its architecture is based on standard, interoperable Web technologies:

```text
HTTP
+
RDF / Linked Data
+
WebID
+
OIDC
+
contrôle d'accès
+
Pods
```

The challenge is not merely reading and writing a remote document. The real challenge lies in building a system where:

- identities remain portable;
- data remains understandable;
- permissions remain manageable;
- URIs remain durable;
- multiple applications can truly interoperate;
- users retain effective control over their data.

By 2026, Solid remains an active and technically interesting ecosystem, but its main specifications are still Community Group work. Therefore, a Solid architecture must be designed with particular attention to **specification maturity, server compatibility, and real interoperability**, rather than assuming all features are uniformly implemented.
