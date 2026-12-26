---
schema_version: 1
uid: 01M02EX5B680S0W03CGD5JKN7H
titre: 'European digital identity: eIDAS 2 and EUDI wallet'
aliases:
- Identité numérique européenne
- EUDI Wallet
- European Digital Identity Wallet
- eIDAS 2
- eIDAS 2.0
type: cours
statut: actif
para: ressource
domaines:
- enseignement
- droit
- informatique
themes:
- identite-numerique
- eidas
- eudi-wallet
- europe
- droit
- securite
- cryptographie
- protection-des-donnees
- interoperabilite
resume: Course on the European digital identity framework established by the revised eIDAS Regulation, covering the EUDI Wallet, actors, PID and attestations of attributes, trust services, data protection, technical architecture, OpenID4VCI/OpenID4VP, mdoc, SD-JWT VC, certification, relying parties, and deployment in France.
niveau: intermediaire
prerequis:
- '[[OAuth OpenID]]'
- '[[Règlement Général sur la Protection des Données (RGPD)]]'
- '[[Sécurité avancée sous Linux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-08-01
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B69KMGTX5WF6WCRQWS
empreinte_source: 94228e8e5407a006da5b5856adddda35
---

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 650 to 14,376 words, complete replacement of previous text) verified on the same day: schema, titles, links, and dated statements checked. The previous version remains in the git repository history.

# European Digital Identity: eIDAS 2 and EUDI Wallet

> [!abstract] Objective
> Understand the modern European framework for digital identity: what the regulation **(EU) 2024/1183** changes, what the **European Digital Identity Wallet (EUDI Wallet)** really is, which actors are involved, how identity data and attestations circulate, what legal and technical guarantees are provided, and how a service must integrate into this ecosystem.

See also: [[OAuth OpenID]], [[Règlement Général sur la Protection des Données (RGPD)]], [[Droits d'auteur]], [[HTTP]], [[Les protocoles de communications]], [[Sécurité avancée sous Linux]].

> [!important] Update 2026
> The previous version of this sheet dated from August 2023, when the European wallet was still primarily described as a **legislative and technical project**.
>
> Since then:
>
> - the regulation **(EU) 2024/1183** has been adopted;
> - it entered into force on **May 20, 2024**;
> - several implementing regulations have set the technical rules;
> - the Architecture and Reference Framework, or **ARF**, has reached version **3.0.0 in July 2026**;
> - Member States must make at least one EUDI wallet available according to the schedule set by the texts, with deployment expected **by the end of 2026**.

# 1. The problem the European Union aims to solve

On the Internet, a person must constantly answer questions like:

```text
Qui êtes-vous ?
Êtes-vous majeur ?
Avez-vous le droit de conduire ?
Êtes-vous inscrit dans cette université ?
Êtes-vous diplômé ?
Résidez-vous dans ce pays ?
Êtes-vous habilité à exercer cette profession ?
Pouvez-vous signer juridiquement ce document ?
```

Today, these proofs are often fragmented across:

- local accounts;
- passwords;
- national electronic identity systems;
- FranceConnect or equivalents;
- physical cards;
- document scans;
- electronic certificates;
- administrative databases;
- private identity verification services.

The result is often:

```text
beaucoup de comptes
+ beaucoup de copies de documents
+ des données partagées en excès
+ peu d'interopérabilité transfrontière
+ des parcours différents selon les pays
```

The European project therefore aims to create a framework where a person can:

1. obtain reliable identification data;
2. receive verifiable digital attestations;
3. store them in a wallet;
4. present only what is necessary;
5. use them across multiple Member States;
6. electronically sign when necessary.

# 2. Do not confuse identity, authentication, and attributes

These concepts are related but distinct.

## 2.1 Identity

An **identity** represents a person or organization in a given context.

Examples:

```text
nom
prénom
date de naissance
identifiant administratif
identité d'une société
```

## 2.2 Identification

Identification answers:

> Who claims to be this person?

## 2.3 Authentication

Authentication rather answers:

> Can it prove it controls the means associated with this identity?

A password, a cryptographic key, or local biometric authentication can contribute to authentication.

## 2.4 Attribute

An attribute describes a property.

Examples:

```text
âge = 25
nationalité = française
diplôme = master
permis_B = valide
statut_etudiant = vrai
```

## 2.5 Attribute Proof

It is not always necessary to transmit the full identity.

A regulated sales service may need to know:

```text
âge >= 18
```

without needing to know:

```text
nom
adresse exacte
date de naissance complète
numéro de document
```

This is a key idea of the EUDI Wallet: **presenting useful proof rather than systematically copying the entire identity**.

# 3. eIDAS: the historical framework

## 3.1 The 2014 Regulation

The regulation **(EU) No 910/2014**, known as eIDAS for:

> electronic IDentification, Authentication and trust Services

creates a European framework for:

- electronic identification;
- electronic signatures;
- electronic seals;
- electronic time-stamping;
- electronic registered mail;
- website authentication;
- trusted service providers.

A central objective was the cross-border recognition of electronic identification means notified by the Member States.

## 3.2 A limitation of the first version

The first eIDAS relies heavily on national schemas and their interconnection.

This does not necessarily give the user a wallet in which they can:

```text
stocker plusieurs justificatifs
présenter des attributs choisis
utiliser les mêmes mécanismes dans de nombreux secteurs privés
signer directement depuis le portefeuille
```

Hence the revision of the framework.

# 4. What is referred to as "eIDAS 2.0"

"eIDAS 2.0" is a common expression but is not the exact legal title of the text.

The central text is:

> **Regulation (EU) 2024/1183 of the European Parliament and of the Council of 11 April 2024 amending Regulation (EU) No 910/2014 concerning the establishment of a European framework for a digital identity.**

It therefore does not fully replace eIDAS: it **amends and extends** the 2014 regulation.

Other expressions are also encountered:

```text
European Digital Identity Regulation
EUDI Regulation
European Digital Identity Framework
cadre européen relatif à une identité numérique
```

# 5. Essential timeline

| Date | Event |
|---|---|
| 2014 | Adoption of the initial eIDAS regulation, Regulation (EU) No 910/2014 |
| 2021 | Proposal for a new European digital identity framework |
| 2021 | Recommendation (EU) 2021/946 launching work on a common toolbox |
| 2023 | Launch of large-scale European EUDI pilots |
| 11 April 2024 | Adoption of Regulation (EU) 2024/1183 |
| 30 April 2024 | Publication in the Official Journal of the EU |
| 20 May 2024 | Entry into force of the new framework |
| 28 November 2024 | Commission adoption of the first set of technical rules for wallets |
| December 2024 | Publication of the main implementing regulations for the core wallet |
| 6 May 2025 | Adoption of the implementing regulation (EU) 2025/848 on relying party registration |
| July 2025 | Publication of a European privacy-preserving age verification blueprint |
| 2025–2026 | Continued specifications, pilots, standardization, and reference implementations |
| July 2026 | Publication of ARF 3.0.0 |
| End of 2026 | Political and regulatory deadline for national wallet availability |
| 24 December 2026 | Planned application date of Regulation 2025/848 on relying party registration |

> [!note]
> The exact legal timeline depends on the dates of entry into force and application of the various implementing acts. Therefore, deployment should not be reduced to a single date.

# 6. What is an EUDI Wallet?

EUDI stands for:

> **European Digital Identity**

A **European Digital Identity Wallet** is a digital identity wallet solution compliant with the European framework.

It must enable the user, depending on the case, to:

- identify themselves;
- authenticate;
- obtain personal identification data;
- obtain attribute attestations;
- store these data;
- present them to a service;
- present only certain attributes;
- use the wallet online;
- use certain attestations in proximity;
- electronically sign;
- manage the history and lifecycle of their attestations.

The wallet is therefore not merely:

```text
une photo de carte d'identité dans une application
```

It is based on:

```text
preuves cryptographiques
+ émetteurs identifiés
+ règles de confiance
+ formats interopérables
+ protocoles communs
+ certification
```

# 7. A European wallet, but not a single European application

It is common to imagine:

```text
Commission européenne
        │
        ▼
une application unique pour tous les Européens
```

This is not the model adopted.

Each Member State must provide **at least one EUDI Wallet solution**.

A solution may be provided:

- directly by the Member State;
- on behalf of a Member State;
- independently but recognized by a Member State, subject to the conditions of the regulation.

Interoperability must come from the common framework:

```text
Wallet français ─────┐
Wallet allemand ─────┼── mêmes règles d'interopérabilité ── service européen
Wallet italien ──────┤
Wallet finlandais ───┘
```

# 8. Voluntary use

The regulation provides that the use of the wallet by a person remains **voluntary**.

This implies an important distinction:

```text
État membre : obligation de proposer un wallet conforme
Utilisateur : pas d'obligation générale de l'utiliser
```

A user must be able to decide whether to use this identification method, subject to the specific rules applicable to the relevant service.

# 9. Actors of the ecosystem

The EUDI Wallet is not a two-party relationship.

It must be understood at a minimum:

```text
Utilisateur
Wallet Provider
PID Provider
Attestation Provider
Relying Party
Trust Service Provider
Authentic Source
Registre / Trust List / LoTE
```

# 10. Wallet User

The **Wallet User** is the person who controls their wallet unit.

In common usage:

```text
citoyen
résident
représentant d'une personne morale
```

The model emphasizes user control over the presentation process.

# 11. Wallet Provider

The **Wallet Provider** provides the wallet solution.

It is responsible for the compliance of this solution.

The provider must notably enable the wallet unit to meet the required security standards and the expected level of assurance.

In the ARF, the wallet relies on multiple components, and the Wallet Provider is responsible for their coherent integration.

# 12. Wallet Unit

A **Wallet Unit** represents the concrete environment controlled by a user.

Conceptually:

```text
┌──────────────────────────────┐
│ Wallet Unit                  │
│                              │
│  Wallet Instance             │
│  données / attestations      │
│  clés / fonctions crypto     │
│  composant sécurisé          │
│  attestations du wallet      │
└──────────────────────────────┘
```

Precise terminology is important in technical specifications.

# 13. Wallet Secure Cryptographic Device

The wallet must protect sensitive cryptographic operations.

The ARF notably refers to:

```text
WSCD = Wallet Secure Cryptographic Device
```

The WSCD may rely on hardware or software technology meeting applicable security requirements.

The general idea is not to treat sensitive private keys as simple strings that can be copied into a regular file.

# 14. Wallet Unit Attestation

A **Wallet Unit Attestation**, often abbreviated **WUA**, allows attesting properties of the wallet unit.

It contributes to the trust placed in the wallet itself.

This enables other actors to reason about:

```text
ce wallet est-il authentique ?
provient-il d'une solution reconnue ?
respecte-t-il les exigences attendues ?
```

# 15. Person Identification Data — PID

The **PID**, or **Person Identification Data**, corresponds to the reference personal identification data associated with the user.

It can be seen as the identity foundation of the wallet.

Conceptual examples:

```text
nom
prénom
date de naissance
identifiant ou données nationales pertinentes
```

The exact content is bounded by specifications and applicable rules.

The PID must not be confused with all the attestations the wallet may store.

# 16. Electronic Attestation of Attributes — EAA

An **Electronic Attestation of Attributes** proves one or more attributes.

Examples:

```text
permis de conduire valide
étudiant à l'université X
diplôme Y
qualification professionnelle Z
âge supérieur à 18 ans
adresse
statut social
```

The wallet may contain multiple categories of attestations.

# 17. Unqualified EAA

An unqualified EAA can be issued by a provider who is not necessarily a qualified trusted service provider.

Trust must therefore be established through mechanisms appropriate to the type of attestation.

It should not be inferred:

```text
signature cryptographique = vérité juridique absolue
```

A signature mainly proves that:

```text
quelqu'un contrôlant une clé donnée a signé des données données
```

The following question remains:

> Why do we trust this issuer for this specific attribute?

# 18. QEAA

**QEAA** stands for:

> Qualified Electronic Attestation of Attributes

A QEAA is provided by a **Qualified Trust Service Provider**, or QTSP.

The qualified status adds a stronger regulatory and supervisory framework.

Conceptual example:

```text
Attestation
    │
    ├── attributs
    ├── identité / statut de l'émetteur
    ├── preuve cryptographique
    └── chaîne de confiance qualifiée
```

# 19. PuB-EAA

The ARF also distinguishes attestations issued by or on behalf of a public body responsible for an **authentic source**.

The abbreviation is encountered:

```text
PuB-EAA
```

This mechanism particularly targets attributes whose reference value comes from an authentic public source.

# 20. Authentic Source

An **Authentic Source** is an authoritative reference source for certain information.

Conceptual examples:

```text
registre d'état civil
registre d'entreprise
registre de diplôme
registre professionnel
base officielle de permis
```

The wallet is not intended to become the sole source of truth for all this data.

It transports or presents evidence from authorized actors.

# 21. Relying Party

A **Relying Party** is an organization or service that requests and verifies information from the wallet.

Examples:

```text
administration
banque
université
hôtel
opérateur télécom
loueur de véhicules
plateforme en ligne
employeur
```

The French legal term for a wallet relying party is:

> partie utilisatrice du portefeuille

# 22. A Relying Party must not arbitrarily request all data

The European model provides for the registration of relying parties and their declared uses.

The implementing regulation **(EU) 2025/848** notably regulates:

- national relying party registries;
- identification information for these parties;
- their declared uses;
- the categories of data they intend to request;
- the certificates associated with access and registration.

The idea is important:

```text
Relying Party
    │
    ├── identité connue
    ├── usage déclaré
    └── données qu'elle prévoit de demander
```

rather than:

```text
site inconnu → donne-moi toutes tes données
```

# 23. National Relying Parties Register

Regulation 2025/848 provides that Member States establish and maintain at least one national relying party registry.

These registries must allow publishing the necessary information in a format that is:

- human-readable;
- machine-processable;
- accessible, notably via a common API according to the specified rules.

Regulation 2025/848 shall apply from **December 24, 2026**.

# 24. Trust Services

The European digital identity does not reduce to the wallet.

The eIDAS framework covers **trust services**, or trust services.

They serve to give technical and legal value to various digital operations.

# 25. Electronic Signatures

The regulation maintains the classic distinctions:

```text
signature électronique
signature électronique avancée
signature électronique qualifiée
```

A **Qualified Electronic Signature**, or QES, enjoys the highest legal level under eIDAS.

A qualified electronic signature has the legal effect of a handwritten signature within the Union according to the regulation.

# 26. Free Qualified Signature for Natural Persons

Regulation 2024/1183 provides that natural persons may, by default and free of charge, sign using a qualified electronic signature via the wallet.

Member States may regulate this free access to limit it to **non-professional** uses.

This is a major evolution.

The wallet therefore serves not only to:

```text
se connecter
```

but also potentially to:

```text
signer juridiquement un document
```

# 27. Electronic Seals

An **electronic seal** is primarily intended for legal entities.

This can be simplified as:

```text
signature électronique → personne physique
cachet électronique    → personne morale / organisation
```

This simplification helps memorize the difference, even though the precise legal rules must be consulted for a real case.

# 28. Other Trust Services

The framework includes or extends, notably:

- electronic time stamping;
- electronic registered mail;
- website authentication;
- electronic attribute attestations;
- electronic archiving;
- electronic registers.

> [!warning]
> This sheet is a computer science and architecture course, not a legal opinion. To qualify a service as "qualified" or determine a specific legal obligation, one must refer to the consolidated regulation and applicable implementing acts.

# 29. The Principle of Selective Disclosure

The wallet must allow limiting what is transmitted.

Suppose a service only wants to verify:

```text
âge >= 18
```

The wrong model would be:

```json
{
  "nom": "Alice Martin",
  "date_naissance": "1999-04-03",
  "adresse": "...",
  "nationalite": "FR",
  "numero_document": "..."
}
```

whereas the service only needs:

```json
{
  "age_over_18": true
}
```

Data reduction is consistent with the principle of minimization of [[Règlement Général sur la Protection des Données (RGPD)]].

# 30. Selective Disclosure Does Not Mean Total Anonymity

This is a common trap.

Even if a format allows presenting only certain attributes, it remains possible to create correlations through:

- metadata;
- stable identifiers;
- unique values;
- public keys;
- signatures;
- usage patterns;
- network information;
- collusion between services.

The ARF explicitly addresses the risk of **linkability**.

The correct reasoning is therefore:

```text
data minimisation ≠ anonymat automatique
selective disclosure ≠ unlinkability garantie
```

# 31. Unlinkability

**Unlinkability** means that a service should not be able to easily link multiple presentations together to conclude they originate from the same user, when such a link is not necessary.

This is an important property but technically challenging.

Example of threat:

```text
présentation A ─┐
présentation B ─┼── même valeur technique stable → corrélation
présentation C ─┘
```

Formats and protocols should therefore avoid unnecessary correlatable identifiers as much as possible.

# 32. User Consent and Control

The wallet must present necessary information to the user before disclosure.

A healthy flow looks like:

```text
service demande des attributs
        │
        ▼
wallet identifie le service
        │
        ▼
wallet affiche ce qui est demandé
        │
        ▼
utilisateur approuve ou refuse
        │
        ▼
wallet présente les données autorisées
```

The wallet must not become an invisible mechanism for attribute exfiltration.

# 33. High Assurance Level

The framework requires a high level of trust for the wallet.

The ARF aims for a **High Assurance Level** for the Wallet Unit.

This leads to requirements on:

- enrollment;
- keys;
- secure components;
- authentication;
- lifecycle;
- certification;
- resistance to certain attacks.

# 34. Simplified Ecosystem Architecture

```text
                         ┌────────────────────┐
                         │ Authentic Sources  │
                         └──────────┬─────────┘
                                    │
                   vérifie / obtient│des attributs
                                    ▼
┌───────────────┐           ┌────────────────────┐
│ PID Provider  │           │ EAA / QEAA Provider│
└───────┬───────┘           └──────────┬─────────┘
        │                               │
        │ délivrance                    │ délivrance
        ▼                               ▼
┌───────────────────────────────────────────────┐
│                   Wallet Unit                 │
│                                               │
│ PID │ attestations │ clés │ consentement      │
└───────────────────────┬───────────────────────┘
                        │ présentation
                        ▼
              ┌──────────────────────┐
              │    Relying Party     │
              └──────────────────────┘
```

# 35. Three Families of Operations

Wallet operations can be grouped into:

```text
1. émission / issuance
2. présentation / presentation
3. signature / signing
```

These operations do not necessarily use the same protocol.

# 36. Issuance

**Issuance** is the process by which the wallet receives a PID or an attestation from an issuer.

Conceptual flow:

```text
Wallet              Issuer
  │                    │
  │ demande credential │
  ├───────────────────►│
  │                    │ vérifie identité / droit
  │                    │ construit attestation
  │ credential signé   │
  │◄───────────────────┤
  │ vérifie signature  │
  │ demande accord     │
  │ stocke             │
```

# 37. Presentation

**Presentation** is the process by which the wallet transmits certain attributes to a Relying Party.

```text
Relying Party         Wallet
     │                  │
     │ demande          │
     ├─────────────────►│
     │                  │ vérifie la demande
     │                  │ informe utilisateur
     │                  │ consentement
     │ présentation     │
     │◄─────────────────┤
     │ vérifie preuve   │
```

# 38. Remote Presentation

A remote presentation can occur:

- on the same device;
- between two devices;
- via browser;
- via redirection;
- via Digital Identity API when the profile allows it.

EUDI specifications notably use **OpenID4VP** for remote presentations.

# 39. Proximity Presentation

Some attestations must work face-to-face, without a standard web service.

Example:

```text
contrôle d'un permis de conduire mobile
```

The standard **ISO/IEC 18013-5** plays a central role for mobile driving license, or mDL.

# 40. OpenID4VCI

**OpenID for Verifiable Credential Issuance**, often written:

```text
OpenID4VCI
OID4VCI
```

defines a protocol for issuing credentials to a wallet.

The current reference version used in the EUDI ecosystem is **OpenID4VCI 1.0**.

It builds on concepts similar to [[OAuth OpenID]]:

```text
authorization endpoint
token endpoint
credential endpoint
metadata
proof
```

## 40.1 Wallet Role

In an OpenID4VCI flow, the wallet acts as a client vis-à-vis the issuer.

## 40.2 Credential Offer

An issuer can offer the wallet to retrieve a credential.

Conceptually:

```text
Issuer
  │
  │ Credential Offer
  ▼
Wallet
  │
  │ autorisation
  ▼
Issuer
  │
  │ credential
  ▼
Wallet
```

# 41. OpenID4VP

**OpenID for Verifiable Presentations** defines mechanisms for presenting credentials to a verifier.

It is often written:

```text
OpenID4VP
OID4VP
```

In the EUDI ecosystem, OpenID4VP is central for remote presentations.

# 42. OpenID4VCI and OpenID4VP Are Not the Same

Remember:

```text
OpenID4VCI
    Issuer ─────► Wallet
    délivrer

OpenID4VP
    Wallet ─────► Verifier / Relying Party
    présenter
```

# 43. HAIP

**HAIP** stands for:

> High Assurance Interoperability Profile

It is a profile of the OpenID4VC ecosystem designed to reduce possible variations and achieve interoperability suitable for high-assurance environments.

The current ARF references **HAIP 1.0**.

# 44. DCQL

**Digital Credentials Query Language**, or **DCQL**, allows a verifier to express the credentials and attributes it requests in modern OpenID4VP flows.

Conceptually:

```json
{
  "credentials": [
    {
      "id": "age_proof",
      "format": "...",
      "claims": ["age_over_18"]
    }
  ]
}
```

The exact JSON depends on the protocol and profile used.

# 45. Formats Are Not Protocols

It is important to distinguish:

```text
protocole = comment les acteurs communiquent
format    = comment le credential est représenté
```

For example:

```text
OpenID4VCI ── peut transporter ──► mso_mdoc
                                └─► SD-JWT VC

OpenID4VP  ── peut présenter ─────► mso_mdoc
                                └─► SD-JWT VC
```

# 46. mso_mdoc

The **mso_mdoc** format originates from the ISO/IEC 18013-5 family.

It was designed around the mobile driving license but serves more broadly as a credential format in the EUDI ecosystem.

It uses, among other things:

- CBOR;
- signatures;
- Mobile Security Object;
- device binding mechanisms;
- selective data disclosure.

# 47. SD-JWT VC

**SD-JWT VC** stands for:

> Selective Disclosure JSON Web Token based Verifiable Credential

It is a format enabling selective disclosure of claims in a JSON/JWT environment.

Simplified idea:

```text
Issuer signe une structure
       │
       ├── claim A
       ├── claim B
       ├── claim C
       └── mécanismes de divulgation

Utilisateur présente seulement A et C
```

> [!warning]
> In 2026, the SD-JWT VC document referenced by EUDI tools remains an evolving IETF standardization effort. The exact version required by the EUDI profile must be verified at the time of product development.

# 48. Device binding

A credential can be cryptographically bound to a wallet unit or to a key controlled by that unit.

This aims to prevent the following scenario:

```text
Alice copie simplement le credential signé
                  │
                  ▼
Bob le présente comme s'il était Alice
```

The mechanism depends on the format:

```text
ISO mdoc   → mdoc authentication / device binding
SD-JWT VC  → key binding
```

# 49. Digital Credentials API

Browsers and operating systems are also working on APIs that allow websites to request digital credentials from a wallet.

In the EUDI architecture, the **Digital Credentials API** may be involved in certain flows.

However, it should not be assumed:

```text
EUDI Wallet = dépendance obligatoire à une API propriétaire de navigateur
```

The ARF also provides mechanisms based on redirection and OpenID4VP.

# 50. ISO/IEC 18013-7

ISO/IEC 18013-7 complements mobile driver's license scenarios with remote presentation capabilities.

The EUDI ecosystem therefore combines several families of standards:

```text
ISO
ETSI
OpenID Foundation
IETF
W3C / Web APIs selon les usages
```

# 51. EUDI is not simply "W3C Verifiable Credentials"

This is an oversimplification.

The current reference EUDI implementation supports, among other things:

```text
mso_mdoc
SD-JWT VC
```

The reference issuance service explicitly states that the W3C VC Data Model is not its default supported format in this profile.

Therefore:

```text
verifiable credential au sens générique
        ≠
obligatoirement W3C VC Data Model
```

# 52. Trust anchors

To verify a signature, having the raw public key is not always sufficient.

It is necessary to know:

```text
qui contrôle cette clé ?
pour quel rôle ?
cette autorité est-elle encore valide ?
peut-elle émettre ce type d'attestation ?
```

The EUDI ecosystem uses trust list mechanisms and **trust anchors**.

# 53. Trusted Lists and LoTEs

ARF 3.0.0 notably introduces and consolidates the use of:

```text
Trusted Lists
LoTEs = Lists of Trusted Entities
```

with ETSI references such as:

```text
ETSI TS 119 612
ETSI TS 119 602
```

The goal is to reliably distribute the trust anchors required by wallets, issuers, and verifiers.

# 54. Verifying a credential

A serious verification does not consist of doing:

```python
if signature_is_valid:
    accept()
```

It may be necessary to verify:

```text
signature
algorithme autorisé
chaîne de confiance
statut de l'émetteur
credential attendu
claims demandés
validité temporelle
révocation / statut
binding au wallet
contexte de présentation
identité de la Relying Party
```

# 55. Cryptographic algorithms

The ARF does not allow each implementation to choose any historical cryptographic algorithm.

It refers to cryptographic mechanisms approved at the European level.

An EUDI application should therefore not reason as follows:

```text
la bibliothèque supporte RSA-SHA1 → je peux l'utiliser
```

but rather:

```text
le profil EUDI autorise-t-il cet algorithme ?
```

# 56. Certification

An EUDI Wallet solution is not considered compliant simply because it:

```text
compile
+ parle OpenID4VP
+ affiche une carte
```

The framework provides certification and evaluation mechanisms.

This covers, among other things:

- security;
- compliance with requirements;
- critical components;
- lifecycle;
- interoperability.

# 57. Functional Conformance Assessment Framework

ARF 3.0.0 introduces a dedicated section for the:

```text
FCAF
Functional Conformance Assessment Framework
```

The FCAF provides common functional test cases.

A public compliance platform is published at:

```text
https://conformance.eudi.dev/
```

> [!important]
> Functional compliance does not replace security evaluation. These are two distinct dimensions.

# 58. Architecture and Reference Framework — ARF

The **Architecture and Reference Framework** is the central technical document of the EUDI ecosystem.

It describes, among other things:

- actors;
- architecture;
- flows;
- formats;
- protocols;
- security requirements;
- privacy requirements;
- trust anchors;
- use cases;
- interoperability rules.

It is not the sole legal regulation.

It is necessary to distinguish:

```text
règlement européen
        │ fixe le droit
        ▼
règlements d'exécution
        │ fixent des modalités obligatoires
        ▼
ARF / standards / spécifications
        │ décrivent l'architecture et les profils techniques
        ▼
implémentations
```

# 59. ARF 3.0.0

The **3.0.0** version, published in July 2026, aligns the architecture with the latest changes to the implementing regulations and notably introduces the FCAF.

It takes into account:

- PID/EAA evolution;
- core wallet functions;
- ecosystem notifications;
- protocols and interfaces;
- Relying Parties registration;
- wallet-to-wallet interactions;
- new trust anchor retrieval rules.

# 60. The main wallet execution regulations

The first core set of technical rules adopted at the end of 2024 includes:

| Regulation | Summary subject |
|---|---|
| (EU) 2024/2977 | Person Identification Data and Electronic Attestations of Attributes |
| (EU) 2024/2979 | Wallet integrity and essential features |
| (EU) 2024/2980 | Notifications in the ecosystem |
| (EU) 2024/2981 | Wallet solution certification |
| (EU) 2024/2982 | Protocols and interfaces |

Additionally, the following regulation has been added:

| Regulation | Subject |
|---|---|
| (EU) 2025/848 | Wallet relying party registration |

In 2026, additional implementing regulations further evolved this foundation, including:

```text
(UE) 2026/1730
(UE) 2026/1731
(UE) 2026/1735
```

> [!tip]
> For real development, never copy this list into code as if it were fixed. Use consolidated texts, current versions of the ARF, and compliance profiles.

# 61. Example: Proving you are over 18

A user wants to access a service that only requires majority age.

## Incorrect flow

```text
service
  │
  │ « envoyez une copie de votre carte d'identité »
  ▼
utilisateur envoie :
nom + prénom + photo + date de naissance + numéro + adresse...
```

## Target flow

```text
service
  │ demande « age_over_18 »
  ▼
wallet
  │ affiche la demande
  │ utilisateur accepte
  ▼
preuve : age_over_18 = true
```

The service receives less data.

# 62. European Age Verification Blueprint

In July 2025, the Commission published the first version of a **European Age Verification Blueprint**.

The goal is to allow proving an age threshold without unnecessarily revealing full identity.

The first countries announced to experiment with this solution include:

```text
Danemark
France
Grèce
Italie
Espagne
```

This solution is designed to be compatible with the future EUDI ecosystem.

# 63. Example: Opening a bank account

A bank must perform regulatory checks.

Conceptual flow:

```text
Banque                       Wallet
  │                            │
  │ demande PID + attributs    │
  ├───────────────────────────►│
  │                            │ utilisateur vérifie
  │                            │ et approuve
  │ présentation signée        │
  │◄───────────────────────────┤
  │ vérifie émetteurs          │
  │ vérifie validité           │
  │ poursuit le KYC            │
```

The wallet does not remove all KYC obligations from the bank.

It provides a reliable identity and attestation channel.

# 64. Example: Diploma

A university can issue an attestation:

```json
{
  "degree": "Master",
  "field": "Informatique",
  "issuer": "Université X",
  "graduation_year": 2026
}
```

An employer can then verify:

```text
signature
émetteur
validité
attribut demandé
```

without requesting an unverifiable PDF scan.

# 65. Example: Mobile driving license

The mobile driving license is an important case because it combines:

- identity;
- mobile credential;
- proximity presentation;
- remote presentation;
- ISO/IEC 18013-5;
- ISO/IEC 18013-7;
- OpenID4VP according to the flow.

# 66. Example: Electronic medical prescription

The wallet can participate in a scenario where a prescription is presented cross-border.

This does not mean all health data automatically becomes locally stored in the wallet.

It is necessary to distinguish between:

```text
preuve / attestation
        ≠
dossier médical complet
```

# 67. Example: Qualified Electronic Signature

A user receives a contract.

```text
contrat
   │
   ▼
service de signature
   │ demande authentification / autorisation
   ▼
wallet
   │ utilisateur confirme
   ▼
QES
   │
   ▼
document signé
```

ARF 3.0 contains several flows around QES, including local and remote scenarios.

# 68. European pilots

Before widespread deployment, the Commission funded major pilots to test the ecosystem.

Among the first major consortia:

```text
POTENTIAL
EWC
NOBID
DC4EU
```

They tested various use cases across many countries and organizations.

# 69. Use cases tested by pilots

Pilots have notably covered:

- public services;
- bank account opening;
- SIM card registration;
- mobile driving license;
- electronic signature;
- electronic prescription;
- payments;
- education;
- social security;
- travel documents.

# 70. Reference implementation

The Commission supports an **EUDI Wallet Reference Implementation** open source.

It serves to:

- experiment;
- validate specifications;
- provide libraries;
- build demonstration wallets;
- build issuers;
- build verifiers;
- test interoperability.

Documentation:

```text
https://docs.eudi.dev/
```

# 71. Do not confuse reference implementation with production product

A reference implementation serves to demonstrate and test the framework.

It is not necessarily:

```text
un service clé en main
+ certifié
+ durci
+ exploitable directement en production
```

The reference verifier documentation further specifies that certain operational aspects are not handled as they would be in a production product.

# 72. Relying Party: Integration Architecture

A service wishing to accept a wallet may have an architecture like:

```text
┌───────────────┐
│ Application   │
└───────┬───────┘
        │
        ▼
┌─────────────────┐
│ Backend / RP    │
│ OpenID4VP       │
└───────┬─────────┘
        │ request
        ▼
┌─────────────────┐
│ EUDI Wallet     │
└───────┬─────────┘
        │ vp_token / présentation
        ▼
┌─────────────────┐
│ Verifier        │
│ validation      │
└─────────────────┘
```

# 73. HTTPS Remains Mandatory

The wallet's cryptographic protocols do not exempt securing the network transport.

A remote verifier must be exposed over HTTPS.

Therefore:

```text
credential signé
        +
TLS correctement configuré
        +
authentification de la Relying Party
        +
validation stricte
```

# 74. Never Trust Claims Before Validation

Anti-pattern:

```python
payload = decode_without_verification(token)
if payload["age_over_18"]:
    allow_access()
```

This logic is dangerous.

First, the proof and context must be verified.

Conceptual pseudocode:

```python
presentation = verifier.verify(response)

if not presentation.is_valid:
    deny()

if presentation.issuer_not_trusted:
    deny()

if not presentation.matches_request:
    deny()

if presentation.claim("age_over_18") is True:
    allow()
```

# 75. Context Validation

Even a cryptographically correct presentation must be linked to the expected transaction.

Otherwise, a presentation could be:

```text
capturée dans transaction A
puis rejouée dans transaction B
```

Modern protocols typically use:

- nonce;
- state;
- audience;
- client identifiers;
- cryptographic binding;
- session context.

# 76. Replay Attacks

A replay attack consists of reusing a valid message outside its initial context.

```text
Utilisateur ── preuve valide ──► Service
                    │
                    └── attaquant la copie
                              │
                              ▼
                        rejeu ultérieur
```

The protocol must prevent the same proof from being accepted as a new transaction when not intended.

# 77. Relying Party Authentication

The wallet must know to whom it is transmitting data.

The ecosystem typically uses certificates associated with relying parties.

This avoids the following model:

```text
« je suis banque.example »
        │
        └── aucune preuve
```

# 78. Relying Party Registration and Certificates

Regulation 2025/848 defines, among other things:

```text
wallet-relying party access certificate
wallet-relying party registration certificate
```

These objects do not serve exactly the same purpose.

One contributes to authenticating the relying party's access; the other may describe its registration and declared usage.

# 79. Privacy Policy

Relying party registration also includes information related to declared usage and privacy policy.

A good service must be able to explain:

```text
qui demande ?
pourquoi ?
quels attributs ?
combien de temps sont-ils conservés ?
quelle base légale ?
```

The wallet does not replace the obligations of [[Règlement Général sur la Protection des Données (RGPD)]].

# 80. eIDAS and GDPR Are Complementary

GDPR addresses, among other things:

```text
pourquoi traiter une donnée ?
quelle base légale ?
combien de temps ?
quels droits pour la personne ?
```

eIDAS / EUDI addresses, among other things:

```text
comment identifier ?
comment vérifier ?
comment établir la confiance ?
comment rendre les identités interopérables ?
```

Both frameworks must be applied together.

# 81. Consent Is Not Always the Legal Basis for GDPR

Beware of a common confusion.

The fact that the wallet asks the user to approve a presentation does not automatically mean that:

```text
consentement UI du wallet
        =
consentement comme base légale RGPD
```

A processing operation may rely on another legal basis.

Wallet confirmation controls technical disclosure; the GDPR legal basis is a separate legal matter.

# 82. The Wallet Must Not Become a Universal Tracking Identifier

A poor design would be:

```text
un identifiant permanent unique
utilisé par tous les sites
        │
        ▼
profilage inter-services trivial
```

The architecture instead aims to reduce unjustified correlation possibilities.

# 83. Local Data and Remote Components

"Phone wallet" does not mean that everything is necessarily calculated or stored solely on the phone.

A solution may combine:

```text
Wallet Instance locale
secure hardware local
services provider distants
services de confiance distants
HSM distants selon architecture
issuers distants
```

Security must be analyzed at the level of the entire solution.

# 84. Biometrics

Biometrics can be used locally to unlock a phone or authorize an operation.

It is important to distinguish:

```text
biométrie locale de déverrouillage
        ≠
attribut biométrique envoyé au service
```

A service does not need to receive the user's fingerprint simply because the wallet is unlocked by fingerprint.

# 85. Phone Loss

A serious wallet must plan for the lifecycle:

```text
activation
utilisation
mise à jour
suspension éventuelle
révocation
perte
remplacement de terminal
récupération
```

Recovery must not weaken security to the point of making identity easily compromisable.

# 86. Revocation and Status

An attestation may become invalid before its expiration date.

Example:

```text
permis suspendu
diplôme révoqué pour fraude
habilitation professionnelle retirée
credential compromis
```

Systems must therefore provide appropriate status or revocation mechanisms.

# 87. Expiration

Even without revocation, a credential may have:

```text
issued_at
valid_from
valid_until
```

The verifier must check these constraints.

# 88. Attribute Update

A digital identity is not static.

Examples:

```text
changement de nom
changement d'adresse
nouveau permis
nouveau statut professionnel
expiration d'une carte
```

The wallet must manage the lifecycle of attestations, not just their initial import.

# 89. Legal Entities

The framework also covers use cases for legal entities and their representatives.

Example:

```text
Alice
  │ agit au nom de
  ▼
Entreprise X
```

It must then be possible to prove:

```text
identité d'Alice
+ identité de l'entreprise
+ pouvoir ou rôle d'Alice
```

# 90. Representation

A complex case is representation:

```text
parent → enfant
salarié → entreprise
mandataire → personne
avocat → client
```

A modern digital identity must allow distinguishing between:

```text
qui est la personne ?
au nom de qui agit-elle ?
avec quel pouvoir ?
```

# 91. Pseudonymous Identity

The regulation also protects the use of pseudonyms when no specific rule requires real identification.

This is important:

```text
identité numérique forte
        ≠
obligation de montrer son identité civile partout
```

# 92. Passwordless Authentication

A wallet can enable passwordless flows.

But it should not be simplified as:

```text
EUDI = Passkey
```

Passkeys/WebAuthn and the EUDI Wallet address different problems, even though they can coexist.

## 92.1 Passkey

A passkey primarily proves:

```text
je contrôle un authenticator enregistré pour ce service
```

## 92.2 Wallet

A wallet can prove:

```text
mon identité
mon âge
mon permis
mon diplôme
une qualité professionnelle
```

# 93. EUDI and OpenID Connect

[[OAuth OpenID|OpenID Connect]] remains widely used for standard web authentication.

EUDI adds credential presentation flows.

An architecture may therefore encounter:

```text
OIDC
OpenID4VCI
OpenID4VP
```

These protocols share family ties but have different objectives.

# 94. Comparison of OIDC / OpenID4VP

| OIDC | OpenID4VP |
|---|---|
| Authenticates via an OpenID Provider | Presents credentials via a wallet |
| ID Token | Verifiable Presentation / credential presentation |
| Claims provided by the OP | Claims from presented attestations |
| Authentication session | Presentation transaction |

This table simplifies intentionally.

# 95. France: France Identité

In France, the **France Identité** application is led by **France Titres**.

By 2026, the official website presents France Identité as:

- France's nationally notified digital identity solution at the European level;
- The future European digital identity wallet for France;
- An application preparing for full integration within the EUDI framework.

# 96. France Identité is not just FranceConnect

France Identité can be used with FranceConnect, but the application also has its own integration modes.

The official website announces in 2026 three modes for services:

```text
raccordement direct OIDC
raccordement EUDI Wallet / OID4VP
raccordement au Playground d'expérimentation
```

This is a good example of coexistence between current national digital identity and the future EUDI ecosystem.

# 97. Current Conditions for France Identité

As of August 2026, public use of France Identité requires, according to the official service:

- Being of legal age;
- Possessing a French national identity card in bank card format;
- Using an NFC-compatible smartphone;
- Having a sufficiently recent system version.

These national constraints are subject to change.

# 98. France Identité and the Future EUDI Wallet

It is necessary to distinguish between:

```text
France Identité aujourd'hui
        │
        ├── fonctions déjà disponibles
        └── identité numérique nationale

France Identité comme wallet EUDI
        │
        ├── exigences eIDAS révisées
        ├── protocoles EUDI
        ├── certification
        └── interopérabilité européenne
```

The product gradually evolves toward the second set.

# 99. Playground and Early Integration

For a French service provider, the existence of an EUDI playground allows beginning to test:

```text
OpenID4VP
requêtes d'attributs
flux wallet
validation
UX de consentement
```

before general adoption.

# 100. Example of French Service Integration

Suppose a vehicle rental service.

It needs:

```text
identité minimale
âge
permis B valide
```

It should not ask for:

```text
diplôme
adresse complète
numéro fiscal
historique de toutes les présentations
```

Architecture:

```text
Application web
     │
     ▼
Backend RP
     │ OpenID4VP
     ▼
Wallet
     │
     ├── PID minimal
     ├── âge
     └── mDL / permis
```

# 101. Designing a Minimal Request

Before writing an OpenID4VP request, ask:

> What decisions must my service actually make?

Then:

> What is the minimal set of attributes necessary for these decisions?

Example:

```text
Décision : autoriser accès à contenu +18
Besoin : âge >= 18
Pas besoin : nom, adresse, numéro de document
```

# 102. Do Not Turn the Wallet into a CRM Database

Anti-pattern:

```text
« Puisque le wallet donne des données fiables,
 stockons toutes les données reçues pour plus tard. »
```

Cryptographic reliability does not create a legally compliant GDPR database.

The service must always apply:

- purpose;
- minimization;
- retention period;
- security;
- information to the individual.

# 103. Logging

Logging for a verifier must be carefully considered.

Bad log:

```text
2026-08-31 user Alice Martin, DOB 1999-04-03, address ..., ID ...
```

Better principle:

```text
transaction_id=...
credential_type=age_proof
verification=success
policy=adult_access
```

without unnecessarily copying the full credential in logs.

# 104. Secrets

A backend EUDI may handle:

- private keys;
- certificates;
- OAuth secrets;
- service credentials;
- trust anchors;
- personal data.

These must be separated from the source code.

See [[Sécurité avancée sous Linux]].

# 105. Key Rotation

Certificates and keys have a lifecycle.

An implementation must provide:

```text
provisionnement
rotation
expiration
révocation
retrait
```

A service that "pins" a single key forever will eventually break during a legitimate rotation.

# 106. System Clock

Credential validation often depends on time.

A significant clock drift can produce:

```text
credential pas encore valide
credential déjà expiré
nonce expiré
certificat invalide
```

Servers must therefore have a reliable time synchronization mechanism.

# 107. Availability of Trust Lists

A production architecture must account for trust lists or anchors being:

- updated;
- cached;
- verified;
- temporarily unavailable.

Do not rely on a fragile network request for every authentication without a resilience strategy.

# 108. Fail Closed or Fail Open?

If the verifier cannot verify the status of a sensitive credential:

```text
fail open  → accepter quand même
fail closed → refuser / différer
```

For a high-assurance operation, **fail closed** is generally the expected security position.

However, the architecture must manage the impact on availability.

# 109. Protection Against Excessive Requests

The wallet may detect that a Relying Party requests data not aligned with its declared usage.

Example:

```text
RP enregistrée : preuve d'âge
requête réelle : nom + adresse + diplôme + numéro fiscal
```

This must be visible and handled according to ecosystem rules.

# 110. Consent UX

A poor UX:

```text
Autoriser ? [Oui] [Non]
```

without explaining the data.

A good UX must make it understandable:

```text
Qui demande ?
Pourquoi ?
Quelles données ?
Quel credential ?
```

Cryptographic security does not compensate for a misleading interface.

# 111. Dark Patterns

A Relying Party should not design:

```text
[ACCEPTER TOUT] gros bouton vert
[refuser] minuscule lien gris
```

User control assumes a genuinely understandable interface consent.

# 112. Accessibility

An identity wallet becomes a critical service.

It must be usable by:

- visually impaired people;
- users with motor disabilities;
- elderly people;
- users unfamiliar with digital technology;
- users with various devices.

Compliance must not be limited to cryptographic aspects.

# 113. Offline

Some scenarios must function with limited connectivity.

The typical case is proximity presentation of a mobile driver's license (mDL).

But "offline" does not mean:

```text
aucune vérification de confiance nécessaire
```

Design must account for what can be verified locally and what data freshness is acceptable.

# 114. Same-device Flow

Example: the user visits a site on their smartphone that contains their wallet.

```text
Browser
   │ demande credential
   ▼
Wallet
   │ consentement
   ▼
Browser / backend
```

The transition between browser and wallet must be secured against:

- interception;
- client confusion;
- open redirect;
- phishing;
- replay.

# 115. Cross-device Flow

Example:

```text
ordinateur affiche QR code
            │
            ▼
smartphone ouvre wallet
            │
            ▼
présentation liée à la session ordinateur
```

The session must be correctly correlated without exposing a reusable secret.

# 116. QR Codes

A QR code is not inherently a security mechanism.

It merely encodes data.

Verification must be performed:

```text
contenu signé ou lié à une transaction
origine
durée de validité
nonce
URL
contexte
```

# 117. Phishing

An attacker may display a fake page:

```text
« Connectez-vous avec votre EUDI Wallet »
```

Security therefore also relies on Relying Party authentication and a UX that clearly displays its identity.

# 118. Malware on the Terminal

The wallet operates on a general-purpose terminal that may be exposed.

Security cannot assume:

```text
Android/iOS compromis impossible
```

Hence the role of:

- secure components;
- binding;
- isolation;
- wallet attestations;
- certification;
- update policy.

# 119. Root / Jailbreak

A solution may apply terminal posture controls.

However, the exact policy falls under implementation and certification requirements.

Avoid simplistic statements:

```text
root = toujours refusé
```

or:

```text
root n'a aucun impact
```

The risk must be assessed according to the wallet's security model.

# 120. Backup

Backing up a wallet as a simple archive copied to the cloud can break device binding.

Recovery must distinguish between:

```text
données restaurables
clés non exportables
credentials à réémettre
preuves de récupération
```

# 121. Multi-device

A user may own multiple devices.

It is necessary to distinguish between:

```text
un même compte de Wallet Provider
plusieurs Wallet Units
plusieurs clés
plusieurs attestations liées aux unités
```

A bit-for-bit copy of the wallet is not necessarily the authorized model.

# 122. Wallet-to-wallet

ARF 3.0.0 also includes updates related to **wallet-to-wallet** interactions.

This case is useful when:

```text
un utilisateur présente directement une attestation
à un autre utilisateur équipé d'un wallet
```

Trust and confidentiality rules remain necessary.

# 123. Enterprise Cases

An enterprise may want to use the wallet for:

- authenticating a client;
- verifying authorization;
- requesting age verification;
- verifying a representative;
- accepting a qualified signature;
- receiving a diploma attestation.

It may be:

```text
Relying Party
Issuer
Trust Service Provider
ou plusieurs rôles selon ses services
```

# 124. European Business Wallets

Starting in 2025, the Commission has also proposed a framework for **European Business Wallets** to simplify certain business operations.

This project is linked to the European strategy for digital identity and documents, but it should not be confused with the EUDI wallet intended for the 2024 identity framework.

# 125. Choosing the Right Standards

For a new project in 2026:

```text
émission distante       → OpenID4VCI 1.0
présentation distante   → OpenID4VP 1.0 + profil EUDI/HAIP
mDL proximité           → ISO/IEC 18013-5
credential JSON EUDI    → SD-JWT VC selon version profilée
credential CBOR mdoc    → mso_mdoc
```

Then verify the exact version in the ARF and implementation acts.

# 126. Do Not Code Against a Random Draft

Anti-pattern:

```text
blog de 2023
   │
   └── OpenID4VP draft 18
          │
          └── implémenté en 2026
```

Standards have evolved.

Always start from:

1. applicable regulation;
2. implementation acts;
3. current version of the ARF;
4. compliance profile;
5. exact versions of referenced standards.

# 127. Versioning Protocol Dependencies

In a project, maintain a matrix:

```text
ARF:              3.0.0
OpenID4VCI:       1.0
OpenID4VP:        1.0
HAIP:             1.0
SD-JWT VC:        version exigée par profil
ISO 18013-5:      édition exigée
CIR:              versions consolidées
```

This makes migrations auditable.

# 128. Conformance Testing

At minimum, tests should cover:

- happy path;
- expired credential;
- invalid signature;
- unknown issuer;
- wrong audience;
- incorrect nonce;
- replay;
- wrong binding;
- missing attribute;
- extra attribute;
- unregistered Relying Party;
- consent denied;
- trust list unavailable;
- certificate rotation.

# 129. Conceptual Test Examples

```python
def test_reject_expired_credential():
    presentation = build_presentation(expired=True)
    assert verify(presentation).accepted is False


def test_reject_wrong_nonce():
    presentation = build_presentation(nonce="attacker")
    assert verify(presentation, expected_nonce="server").accepted is False


def test_accept_minimal_age_proof():
    presentation = build_age_proof(over_18=True)
    result = verify(presentation)
    assert result.claim("age_over_18") is True
```

These examples do not represent a real EUDI API.

# 130. Interoperability Testing

Avoid testing only:

```text
mon issuer
+ mon wallet
+ mon verifier
```

as three components containing the same error may appear compatible.

Also test:

```text
issuer A → wallet B → verifier C
issuer C → wallet A → verifier B
```

# 131. Fuzzing and Malicious Inputs

Presentation structures come from external systems.

They must be treated as malicious inputs.

Test:

- malformed JSON;
- malformed CBOR;
- abnormal sizes;
- unauthorized algorithms;
- pathological certificates;
- duplicated claims;
- unexpected encodings;
- malicious redirects.

# 132. Cryptographic Dependencies

A wallet library must stay up to date.

Monitor:

```text
OpenSSL / BoringSSL / platform crypto
bibliothèques JOSE
bibliothèques CBOR / COSE
X.509
OpenID protocol stack
```

A vulnerability in a dependency can invalidate part of the security model.

# 133. JOSE, COSE, and X.509

Depending on the format and protocol, you encounter:

```text
JOSE
JWT
JWS
COSE
CBOR
X.509
```

It is necessary to understand these building blocks before implementing a low-level verifier.

# 134. Do Not Reimplement Cryptography

Anti-pattern:

```python
def verify_signature(data, sig):
    # ma propre implémentation crypto maison
```

Use:

- recognized libraries;
- audited implementations;
- compliance profiles;
- official tests when available.

# 135. Role of ETSI

ETSI produces several important specifications for trust services and the EUDI ecosystem.

In 2026, EUDI specifications reference ETSI profiles for:

- certificates;
- attestations;
- Relying Parties;
- trusted lists;
- signatures.

# 136. Role of ISO

ISO intervenes notably on:

```text
mobile driving licence
mdoc
présentation en proximité
présentation distante mDL
```

with the ISO/IEC 18013 family.

# 137. Role of the OpenID Foundation

The OpenID Foundation standardizes notably:

```text
OpenID4VCI
OpenID4VP
HAIP
```

These standards are particularly important for web and mobile issuance and presentation flows.

# 138. Role of the IETF

The IETF intervenes on several Internet building blocks used directly or indirectly:

```text
OAuth
JWT
SD-JWT VC
Token Status List
HTTP
TLS
```

Some specifications may still be drafts in a given version of the ARF.

# 139. Documented Truth Source

Recommended order to verify information:

```text
1. EUR-Lex
2. Commission européenne / Digital Strategy
3. eudi.dev / ARF
4. conformance.eudi.dev
5. docs.eudi.dev
6. standards officiels ISO / ETSI / OIDF / IETF
7. documentation nationale
8. blogs secondaires
```

# 140. Why 2023 Articles Are Dangerous

In 2023, many articles described:

```text
proposal
future wallet
possible standards
prototype
```

In 2026, it's necessary to distinguish:

```text
ce qui a été adopté
ce qui a été modifié
ce qui reste en spécification
ce qui relève d'un pilote
```

# 141. EUDI Integration Audit Method

To audit a service, verify:

## Legal

```text
rôle de l'organisation
base légale des traitements
attributs nécessaires
obligation éventuelle d'accepter le wallet
registre Relying Party
politique de confidentialité
```

## Protocol

```text
versions OpenID
nonce/state
audience
HTTPS
redirections
binding
```

## Cryptography

```text
algorithmes autorisés
trust anchors
certificats
rotation
révocation
```

## Data

```text
minimisation
logs
rétention
chiffrement
accès
```

## UX

```text
identité de la RP visible
attributs demandés visibles
refus possible
accessibilité
```

# 142. Minimal Threat Model

Assets:

```text
PID
attestations
clés privées
historique
sessions
trust anchors
certificats
```

Adversaries:

```text
site de phishing
malware
Relying Party malveillante
issuer compromis
attaquant réseau
attaquant serveur
utilisateur frauduleux
```

# 143. Threat: Malicious Relying Party

Objective: collect more data than necessary.

Mitigations:

```text
enregistrement
usage déclaré
certificat
UX de consentement
minimisation
contrôle wallet
RGPD
```

# 144. Threat: Fake Issuer

Objective: issue fake diplomas.

Mitigations:

```text
trust anchors
rulebooks
statut QEAA / PuB-EAA
validation de chaîne
registre d'émetteurs
```

# 145. Threat: Phone Theft

Objective: use the victim's wallet.

Mitigations:

```text
authentification locale
secure hardware
device binding
révocation
cycle de vie wallet
```

# 146. Threat: Compromised Verifier Server

Objective: steal received data.

Mitigations:

```text
minimiser les données demandées
minimiser les logs
chiffrer
segmenter
contrôler les accès
rotation de secrets
supervision
```

# 147. Threat: Cross-Service Correlation

Objective: track a user across multiple services.

Mitigations:

```text
selective disclosure
identifiants non corrélables lorsque possible
formats/protocoles adaptés
limitation des métadonnées
règles juridiques
```

# 148. Threat: Replay

Mitigations:

```text
nonce
binding transactionnel
expiration courte
audience
état de session
```

# 149. Threat: Downgrade

An attacker may try to force:

```text
ancien algorithme
ancien profil
ancienne version
mode non sécurisé
```

Implementations must apply an explicit policy for versions and algorithms.

# 150. Observability

An EUDI platform in production must measure:

- issuance success rate;
- presentation success rate;
- validation errors;
- expired trust lists;
- certificates close to expiration;
- issuer latency;
- wallet version-specific errors;
- user rejections;
- protocol errors.

Without logging complete personal data.

# 151. Useful Metrics

Examples:

```text
eudi_verification_total{result="success"}
eudi_verification_total{result="invalid_signature"}
eudi_verification_total{result="expired"}
eudi_openid4vp_latency_seconds
eudi_trust_list_age_seconds
eudi_certificate_days_remaining
```

# 152. Alerts

Useful alerts:

```text
certificat expire bientôt
trust list trop ancienne
taux d'erreur > seuil
hausse de signatures invalides
issuer indisponible
latence anormale
```

# 153. High Availability

A service requiring an EUDI proof for a critical operation must plan for:

- multiple instances;
- cache of trust anchors;
- update strategy;
- management of external outages;
- incident recovery.

# 154. Server System Backups

Back up:

```text
configuration
certificats publics
configuration de confiance
règles métier
bases nécessaires
```

Particularly protect:

```text
clés privées
secrets
journaux contenant des données personnelles
```

# 155. Incident Management

Plan for response to:

```text
clé compromise
certificat compromis
issuer compromis
fuite de données
bug de validation
wallet malveillant
vulnérabilité de dépendance
```

The plan must allow for:

1. containment;
2. revocation;
3. update;
4. notification if necessary;
5. restoration;
6. analysis.

# 156. The wallet does not replace business authorization

An identity proof addresses:

```text
qui est cette personne ?
```

An attribute proof may address:

```text
possède-t-elle le diplôme X ?
```

But the application must still decide:

```text
peut-elle accéder à cette ressource ?
```

Therefore:

```text
authentication / identity
        ≠
authorization
```

# 157. Authorization Example

```python
identity = verify_wallet_presentation(request)

if not identity.valid:
    deny()

if not database.user_has_role(identity.subject, "admin"):
    deny()

allow()
```

The wallet should not become the engine for all internal permissions.

# 158. The wallet does not replace a business database either

A permit presented in the wallet does not transform the wallet into:

```text
base des contrats de location
base des paiements
base des sinistres
CRM
```

Each system retains its responsibilities.

# 159. Hexagonal Architecture for a Verifier

A good architecture can separate:

```text
Domain
  │
  ├── politique d'accès
  ├── besoins d'attributs
  └── décisions métier

Adapters
  │
  ├── OpenID4VP
  ├── trust store
  ├── RP registry
  └── HTTP
```

This avoids mixing business rules with protocol details.

# 160. Conceptual Interface

```python
from typing import Protocol

class IdentityPresentationVerifier(Protocol):
    def verify(self, response: bytes) -> "VerifiedPresentation": ...
```

Then the domain depends on the abstraction, not on the specific OpenID library.

# 161. Minimal Internal Data Model

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class VerifiedAttribute:
    name: str
    value: object
    issuer: str
    credential_type: str

@dataclass(frozen=True)
class VerifiedPresentation:
    attributes: tuple[VerifiedAttribute, ...]
    relying_party_id: str
    transaction_id: str
```

Avoid propagating the raw token throughout the application.

# 162. Do not store the raw token by default

Once validated and reduced to necessary data, the full token is often no longer useful.

Store only:

```text
les attributs nécessaires
la décision
les preuves d'audit strictement utiles
```

according to the retention policy.

# 163. Separate proof and business data

Example:

```text
preuve EUDI : age_over_18 = true

base métier : customer.age_verified_at = 2026-08-31
```

The business system may not need to retain the source credential.

# 164. Idempotence

Callback or protocol responses may be received multiple times.

The backend must avoid:

```text
même transaction validée deux fois
→ deux commandes créées
```

Use a transaction ID and idempotent logic.

# 165. Transaction state

Example:

```text
CREATED
REQUEST_SENT
PRESENTATION_RECEIVED
VERIFIED
REJECTED
EXPIRED
```

Transitions must be explicit.

# 166. Timeout

A wallet transaction must not remain valid indefinitely.

Plan for:

```text
expiration de session
expiration de nonce
expiration de request object
```

# 167. Backend correlation

Avoid putting personal data in the return URL:

```text
/callback?name=Alice&dob=...
```

Prefer opaque identifiers linked to a server session.

# 168. Redirects

Strictly validate redirect URIs.

Anti-pattern:

```text
redirect_uri=https://attacker.example
```

accepted because the code only checks:

```python
if "example" in redirect_uri:
    accept()
```

# 169. Deep links

Mobile wallets can be invoked via links or URL schemes.

These mechanisms must protect against:

- app impersonation;
- injection;
- open redirects;
- context loss;
- downgrade.

# 170. Same-origin and browser

When the browser participates in the flow, standard web rules remain relevant:

```text
origin
CSP
SameSite cookies
CSRF
XSS
TLS
```

EUDI does not make a web application immune to web vulnerabilities.

# 171. XSS

An XSS on the callback page can steal:

- displayed data;
- transaction IDs;
- user session.

See [[Sécurité avancée sous Linux]] and associated web courses.

# 172. CSRF

Flows must distinguish the session that initiated the request from the session receiving the response.

Mechanisms like `state` and equivalents contribute to this protection according to the protocol.

# 173. SSRF

A verifier or issuer that dynamically retrieves metadata or URLs must avoid SSRF.

Do not blindly allow:

```text
http://127.0.0.1:...
http://169.254.169.254/...
file://...
```

# 174. Metadata validation

OpenID and credential issuer metadata must be:

- retrieved via reliable channels;
- validated;
- reasonably cached;
- linked to the expected issuer.

# 175. Supply chain

A wallet is a critical security application.

Monitor:

```text
dépendances
build reproductible autant que possible
signatures de releases
SBOM
CI/CD
secrets de signature
```

# 176. Open source and auditability

The EUDI ecosystem publishes many open source components and a reference implementation.

This facilitates:

- audits;
- experimentation;
- interoperability;
- development of national solutions.

However:

```text
open source ≠ automatiquement sécurisé
```

Certification and operation remain necessary.

# 177. Continuous specification updates

The ARF is a living document.

Example:

```text
2.8.0 → février 2026
2.9.0 → mai 2026
3.0.0 → juillet 2026
```

Therefore, a team must plan for technical monitoring.

# 178. Recommended monitoring

Follow:

```text
EUR-Lex
Digital Strategy de la Commission
https://eudi.dev/
https://conformance.eudi.dev/
https://docs.eudi.dev/
GitHub eu-digital-identity-wallet
OpenID Foundation
ETSI
IETF OAuth WG
```

# 179. Service update policy

Example:

```text
mensuel : vérifier nouvelles releases ARF
trimestriel : revoir matrice de standards
à chaque CIR : analyse juridique et technique
avant expiration cert : rotation planifiée
à chaque CVE critique : analyse immédiate
```

# 180. What a developer must know

An EUDI developer must be comfortable with:

- HTTP/TLS;
- OAuth 2.0;
- OpenID Connect;
- OpenID4VCI;
- OpenID4VP;
- JWT/JWS;
- CBOR/COSE;
- X.509;
- PKI;
- JSON;
- asymmetric cryptography;
- GDPR;
- secret management.

# 181. What an architect must know

In addition:

- trust models;
- certification;
- high availability;
- observability;
- threat modeling;
- data minimization;
- version governance;
- interoperability;
- legal constraints.

# 182. What a DPO / lawyer must know

In addition:

- roles of controller and processor;
- purposes;
- legal bases;
- retention;
- sensitive data;
- individual rights;
- eIDAS obligations;
- declared uses by Relying Parties.

# 183. What an RSSI must know

In addition:

- PKI;
- wallet threat model;
- assurance levels;
- key lifecycle;
- certification;
- mobile security;
- incident response;
- supply chain;
- audits.

# 184. What a Product Owner must know

Especially:

```text
quelles preuves demander ?
pourquoi ?
à quel moment ?
quelle UX ?
quel fallback ?
quel niveau de confiance ?
```

# 185. Fallback

A service must plan for the case:

```text
utilisateur sans wallet
wallet incompatible
smartphone perdu
credential manquant
service EUDI indisponible
```

Then define an alternative mechanism compliant with the legal context.

# 186. Do not create a user excluded by design

If a mandatory service only works with a recent smartphone, it may create accessibility and inclusion issues.

The framework provides for voluntary use of the wallet and must be aligned with other necessary access methods.

# 187. Public service case

For a public service:

```text
identité EUDI
        │
        ├── peut simplifier l'accès transfrontière
        ├── réduire les justificatifs papier
        └── augmenter la fiabilité
```

but the administrative procedure remains governed by applicable law.

# 188. Private platform case

A private platform must determine:

```text
suis-je juridiquement tenu d'accepter EUDI ?
quels attributs sont nécessaires ?
dois-je m'enregistrer comme Relying Party ?
quel profil technique utiliser ?
```

Obligations vary depending on the sector and type of service.

# 189. Acceptance by certain services

The regulation provides for obligations to recognize the wallet in certain public and private contexts, particularly when strong authentication requirements apply and for certain categories of services.

It also provides provisions regarding certain very large online platforms.

> [!warning]
> Do not transform this sentence into a generic business rule. To determine whether a specific company is required to accept a wallet on a specific date, consult the consolidated regulation and applicable sector-specific provisions.

# 190. Difference between acceptance and blind trust

Accepting the EUDI protocol does not mean:

```text
accepter n'importe quel credential
```

The service may require a specific attestation issued by a particular category of issuers.

# 191. Policy example

```yaml
policy: car_rental
required:
  - age_over_21
  - driving_privilege_B
trusted_credential_types:
  - mDL
retention:
  age_over_21: decision_only
  driving_privilege_B: transaction_duration
```

This YAML is a pedagogical example, not an EUDI specification.

# 192. Decoupling policy and protocol

The business states:

```text
« permis B valide et âge >= 21 »
```

EUDI then translates this into an OpenID4VP request.

Thus, a protocol change does not require rewriting all business rules.

# 193. Rulebooks

The ARF uses the concept of **rulebook** for certain types of attestations.

A rulebook may specify:

- schema;
- issuance rules;
- authorized issuers;
- validation;
- trust;
- semantics of attributes.

# 194. Common semantics

Two countries may store the same concept under different names.

Without common semantics:

```text
birth_date
birthDate
dateOfBirth
geburtsdatum
```

services must multiply adapters.

Common schemas and rulebooks reduce this ambiguity.

# 195. Internationalization

A European wallet must be usable in multiple languages.

See [[Internationalisation]].

But technical claim names must not be dynamically translated like interface text.

# 196. Data localization

UI localization:

```text
« Date de naissance »
« Geburtsdatum »
```

differs from the stable technical key:

```text
birth_date
```

# 197. Encoding

European data contains:

```text
accents
alphabets multiples
noms composés
apostrophes
caractères non latins
```

Always work in Unicode and respect the normalization rules specified by the schemas.

# 198. Person names

Never assume:

```text
first_name + last_name
```

as a universal model for all human names.

Use the fields and rules defined by the PID specifications.

# 199. Dates

Do not represent a date using an ambiguous local format:

```text
03/04/2026
```

which can mean:

```text
3 avril
ou
4 mars
```

Use the normalized formats required by the schema.

# 200. Time zones

For timestamps:

```text
issued_at
expires_at
transaction_time
```

use dates with explicit time zones according to the specification.

# 201. Canonicalization

Cryptographic signatures often require a precise data representation.

Do not:

```text
parser → réordonner arbitrairement → vérifier signature sur nouvelle représentation
```

Use the rules of the signed format.

# 202. JSON is not always the wire format

mso_mdoc relies particularly on CBOR.

Therefore, even if the internal application converts to JSON objects:

```text
wire format
        ≠
modèle interne
```

# 203. CBOR

CBOR is a compact binary format used in several modern protocols.

It is particularly common in the mdoc/COSE ecosystem.

# 204. COSE

COSE plays for CBOR a role comparable to JOSE for JSON in several cryptographic uses.

Simplification:

```text
JSON  ↔ JOSE
CBOR  ↔ COSE
```

Details differ, but this parallel helps with memorization.

# 205. X.509

X.509 remains important for:

- trusted certificates;
- actor authentication;
- certificate chains;
- trust lists;
- Relying Party authentication.

Therefore, a solid understanding of PKI is still necessary even in a world of mobile wallets.

# 206. Authentic Sources and Caching

If an issuer consults an authentic source:

```text
Source authentique
       │
       ▼
Issuer
       │
       ▼
Credential
```

it must define:

```text
fraîcheur
cache
révocation
synchronisation
```

# 207. Derived Issuance

An attestation can be derived from a PID or another source.

Example:

```text
PID : date de naissance = 2000-01-01
        │
        ▼
attestation : age_over_18 = true
```

The final service does not need to know the full date.

# 208. Zero-knowledge proofs

Minimal attribute verification is sometimes media-described as "zero knowledge."

Precision is required:

```text
selective disclosure
        ≠
nécessairement protocole ZKP général
```

SD-JWT VC and mdoc use selective disclosure mechanisms; this does not mean all properties are proven via sophisticated ZKPs.

# 209. Predicate proof

A proof:

```text
age_over_18 = true
```

can be issued as a dedicated attribute rather than locally computed by a ZKP on the date of birth.

The exact design depends on the credential and profile.

# 210. Metadata and privacy

Even a transaction that transmits only one attribute can reveal:

```text
heure
adresse IP
service utilisé
type de credential
terminal
```

Therefore, privacy must be handled end-to-end.

# 211. Network privacy

The wallet is not a VPN.

A network service can still see certain connection metadata.

If additional network privacy is required, it must be handled separately.

# 212. Telemetry

A wallet application must be cautious with telemetry.

Avoid sending to a third-party analytics provider:

```text
credential utilisé
service consulté
attribut présenté
identité
```

without necessity and appropriate basis.

# 213. Crash reports

Crash dumps may contain sensitive data.

Clean:

- tokens;
- credentials;
- PII;
- keys;
- QR payloads.

# 214. Clipboard

Avoid copying secrets or full credentials to the clipboard.

The clipboard is often accessible to other system components.

# 215. Screenshots

Depending on the risk, an application may limit or report screenshots of certain sensitive screens.

This control is not absolute protection.

# 216. Notifications

A system notification should not display:

```text
« Votre preuve de maladie X a été présentée »
```

on a locked screen.

Minimize sensitive data in notifications.

# 217. Clipboard, logs, notifications: same principle

> A data point that is not necessary should not accidentally end up in a secondary channel.

# 218. API design

An internal verifier may expose:

```http
POST /eudi/transactions
GET  /eudi/transactions/{id}
POST /eudi/callback
```

but the public API must follow the exact protocol required by OpenID4VP and EUDI profiles.

# 219. Separate business API and wallet API

```text
Frontend métier
     │
     ▼
API métier
     │
     ▼
EUDI adapter
     │
     ▼
protocoles wallet
```

This limits coupling.

# 220. JSON Schema validation

Internal objects can be validated by schema.

But this does not replace cryptographic verification.

```text
schema valid
        ≠
signature valid
```

# 221. Cryptographic validation

Conversely:

```text
signature valid
        ≠
semantic valid
```

An issuer may sign:

```json
{"age": -400}
```

The signature may be valid while the data is inconsistent.

# 222. Business validation

Therefore, three levels are required:

```text
1. structure
2. cryptographie / confiance
3. sémantique / métier
```

# 223. Example pipeline

```text
bytes reçus
   │
   ▼
parse strict
   │
   ▼
validation protocole
   │
   ▼
validation crypto
   │
   ▼
validation confiance
   │
   ▼
validation claims
   │
   ▼
policy métier
```

# 224. Error handling

Do not return to the client:

```text
private key parsing failed at /etc/eudi/private.pem line ...
```

Return a generic error and log on the server side with caution.

# 225. Error codes

Define a taxonomy:

```text
invalid_request
invalid_presentation
untrusted_issuer
expired_credential
unsupported_format
user_cancelled
service_unavailable
```

Then map to protocol errors specified by standards.

# 226. User cancelled is not a security error

A user may refuse a presentation.

Do not log this as:

```text
SECURITY INCIDENT
```

This is a normal functional branch.

# 227. Rate limiting

A verifier endpoint may be attacked by volume.

Apply:

- rate limiting;
- quotas;
- timeouts;
- size limits;
- DDoS protection.

# 228. Size limits

A large CBOR token or object may cause:

- memory consumption;
- CPU consumption;
- parser bombs.

Define reasonable maximum sizes according to profiles.

# 229. Malicious Certificates

X.509 chains can be constructed to exploit:

- parsers;
- loops;
- deep chains;
- unexpected extensions.

Use a robust library and impose limits.

# 230. Revocation Checking

Status mechanisms themselves may be unavailable.

Plan for:

```text
cache
TTL
réponse inconnue
politique de repli
```

# 231. Sensitive Data

Some attestations may reveal particularly sensitive categories.

Potential examples:

```text
santé
handicap
appartenance professionnelle spécifique
situation sociale
```

The fact that a wallet can carry them does not mean a service can freely request them.

# 232. Principle of Purpose

Example:

```text
pharmacie → prescription
```

does not automatically justify:

```text
pharmacie → historique complet des diplômes
```

# 233. Principle of Minimization

Always request the minimum.

```text
besoin : vérifier résidence dans l'UE
mauvais : demander adresse complète
mieux : demander attribut de résidence adéquat
```

# 234. Privacy by Design

Data protection must influence architecture before code.

Questions:

```text
peut-on demander moins ?
peut-on dériver un booléen ?
peut-on ne rien stocker ?
peut-on supprimer plus tôt ?
peut-on éviter un identifiant stable ?
```

# 235. Security by Design

Questions:

```text
que se passe-t-il si ce composant est compromis ?
quelles clés peut-il voler ?
peut-il forger une présentation ?
peut-il corréler les utilisateurs ?
peut-il demander plus de données ?
```

# 236. Threat Modeling STRIDE

STRIDE can be used:

```text
Spoofing
Tampering
Repudiation
Information Disclosure
Denial of Service
Elevation of Privilege
```

to structure the analysis.

# 237. Threat Modeling LINDDUN

For confidentiality, LINDDUN can complement STRIDE with risks such as:

```text
Linkability
Identifiability
Non-repudiation
Detectability
Disclosure of information
Unawareness
Non-compliance
```

Particularly relevant for an identity wallet.

# 238. LINDDUN Risk Example

```text
Deux hôtels colludent
     │
     ├── même identifiant stable reçu
     └── même clé publique visible
             │
             ▼
       corrélation du voyageur
```

# 239. DPIA

Depending on processing and risks, a data protection impact assessment may be necessary.

See [[Règlement Général sur la Protection des Données (RGPD)]].

# 240. Compliance Audit

An audit must verify:

```text
code
configuration
certificats
processus
UX
documentation
organisation
sous-traitants
journalisation
rétention
```

Not just the SDK used.

# 241. Architecture Documentation

Maintain:

- actor diagrams;
- flow diagrams;
- trust matrix;
- data matrix;
- standards matrix;
- threat model;
- rotation procedures;
- incident plan.

# 242. Data Matrix

Example:

| Attribute | Source | Purpose | Stored? | Duration |
|---|---|---|---|---|
| age_over_18 | EAA | majority check | no | transaction |
| name | PID | contract | yes | legal duration |
| permit_B | mDL | rental | decision | contract |

# 243. Trust Matrix

| Credential | Acceptable Issuer | Trust Source |
|---|---|---|
| PID | Recognized PID Providers | LoTE / applicable list |
| QEAA | Authorized QTSP | Trusted List |
| mDL | Compliant issuer | rulebook / trust list |

# 244. Protocol Matrix

| Flow | Protocol | Format |
|---|---|---|
| PID issuance | OpenID4VCI | mdoc / SD-JWT VC |
| EAA issuance | OpenID4VCI | mdoc / SD-JWT VC |
| Remote presentation | OpenID4VP | mdoc / SD-JWT VC |
| Proximity mDL presentation | ISO 18013-5 | mdoc |

# 245. Responsibility Matrix

| Role | Primary Responsibility |
|---|---|
| Wallet Provider | wallet solution compliance |
| PID Provider | PID issuance |
| EAA Provider | attestation issuance |
| Relying Party | request/verify required attributes |
| QTSP | provide qualified trust service |
| Authentic Source | authoritative source |

# 246. Practical Case 1 — Age Proof

Objective: design a service that verifies only majority.

## Step 1 — Business Need

```text
Autoriser si âge >= 18
```

## Step 2 — Minimal Data

```text
age_over_18
```

## Step 3 — Avoid

```text
nom
date de naissance
adresse
numéro de carte
```

## Step 4 — Flow

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant RP as Service
    participant W as Wallet
    RP->>W: Demande age_over_18
    W->>U: Affiche la demande
    U->>W: Autorise
    W->>RP: Présente la preuve
    RP->>RP: Vérifie confiance et transaction
```

## Step 5 — Storage

Store only:

```text
age_check = passed
checked_at = timestamp
```

if the business actually requires a trace.

# 247. Practical Case 2 — Diploma

Objective: verify a diploma.

## Need

```text
degree = Master Informatique
issuer = université reconnue
```

## Verifications

```text
credential valide
issuer autorisé
signature valide
non expiré / non révoqué
champ degree conforme
```

# 248. Practical Case 3 — Driver's License

Objective: rent a car.

Need:

```text
âge minimal
catégorie B
permis valide
```

Do not request:

```text
tous les champs du mDL
```

if the service does not require it.

# 249. Practical Case 4 — Web Relying Party

Design:

```text
POST /login/eudi
    │
    ├── crée transaction
    ├── génère request
    └── renvoie URL / QR

POST /eudi/callback
    │
    ├── vérifie transaction
    ├── valide présentation
    ├── réduit claims
    └── crée session
```

# 250. Practical Case 5 — Key Incident

Scenario: a verifier's key is suspected compromised.

Procedure:

1. disable the key;
2. revoke the certificate if necessary;
3. publish / propagate the new trust material;
4. deploy a new key;
5. analyze the logs;
6. determine exposure;
7. notify according to applicable obligations.

# 251. Quiz

## Question 1

Is EUDI Wallet a single application developed by Brussels?

**Answer: no.** Member States provide solutions compliant with a common framework.

## Question 2

Does OpenID4VCI primarily serve for presenting to a service?

**Answer: no.** It serves for issuing credentials.

## Question 3

Does OpenID4VP serve for presenting credentials?

**Answer: yes.**

## Question 4

Does selective disclosure automatically guarantee anonymity?

**Answer: no.**

## Question 5

Is a valid signature sufficient to determine that a diploma is authentic?

**Answer: no.** It is also necessary to establish trust in the issuer and the context.

## Question 6

Does the wallet replace GDPR?

**Answer: no.**

## Question 7

Must a natural person necessarily use the wallet?

**Answer: no, its use is voluntary within the general framework provided by the regulation.**

## Question 8

What binary format is central for mDL?

**Answer: mso_mdoc / ISO 18013-5, based notably on CBOR/COSE.**

## Question 9

What protocol is central for remote issuance?

**Answer: OpenID4VCI.**

## Question 10

What protocol is central for remote presentation?

**Answer: OpenID4VP.**

# 252. Anti-patterns to remember

## Sending a scan of a document when an attribute suffices

```text
❌ copie de CNI
✅ preuve ciblée
```

## Decoding without verification

```text
❌ decode(token)
✅ verify(token, trust, transaction)
```

## Trusting all issuers

```text
❌ signature valide = issuer autorisé
✅ vérifier le rôle et la chaîne de confiance
```

## Using an old draft

```text
❌ blog 2023
✅ ARF + profils actuels
```

## Logging everything

```text
❌ credential complet dans logs
✅ résultat et métadonnées minimales
```

## Using the PID as a global CRM identifier

```text
❌ corrélation inutile
✅ identifiant interne du service
```

## Confusing consent UI and GDPR legal basis

```text
❌ l'utilisateur a cliqué Oui donc tout traitement est légal
✅ analyser la base légale séparément
```

# 253. Checklist for a Relying Party developer

- [ ] Identify the business need.
- [ ] Define minimal attributes.
- [ ] Determine registration obligations.
- [ ] Use the required OpenID4VP profile.
- [ ] Authenticate the Relying Party.
- [ ] Link the response to the transaction.
- [ ] Verify signature and trust.
- [ ] Verify expiration and status.
- [ ] Verify device/key binding when required.
- [ ] Reject unauthorized algorithms.
- [ ] Avoid storing raw tokens.
- [ ] Minimize logs.
- [ ] Test user refusal.
- [ ] Test network errors.
- [ ] Test certificate rotation.
- [ ] Test interoperability with multiple wallets.
- [ ] Follow ARF and standards versions.

# 254. Checklist for a Wallet Provider

- [ ] Wallet lifecycle defined.
- [ ] Key protection defined.
- [ ] High assurance level achieved.
- [ ] WUA managed.
- [ ] PID and attestations distinguished.
- [ ] Selective disclosure implemented according to formats.
- [ ] Relying Party authentication implemented.
- [ ] Clear user consent.
- [ ] Unlinkability analyzed.
- [ ] Recovery secured.
- [ ] Revocation / invalidation managed.
- [ ] Conformance tested.
- [ ] Certification prepared.
- [ ] Accessibility tested.
- [ ] Secure supply chain.

# 255. Checklist for a European project

- [ ] Consolidated legal texts verified.
- [ ] Current ARF verified.
- [ ] Exact, versioned standards.
- [ ] Applicable rulebooks identified.
- [ ] Trust lists/LoTEs defined.
- [ ] Organizational roles defined.
- [ ] Cross-border flows tested.
- [ ] Localization tested.
- [ ] Incident management documented.
- [ ] DPIA evaluated.

# 256. Summary in ten sentences

1. eIDAS 2014 established the European framework for electronic identification and trust services.
2. Regulation (EU) 2024/1183 has significantly expanded this framework and established the EUDI Wallet regime.
3. Each Member State must provide at least one compliant solution according to the regulatory timeline.
4. The use of the wallet by the user is voluntary.
5. The wallet carries a PID and various attribute attestations.
6. Presentations must limit data to the actual need.
7. OpenID4VCI primarily serves for issuance, and OpenID4VP for remote presentation.
8. The major formats of the ecosystem include mso_mdoc and SD-JWT VC.
9. Trust depends on issuers, certificates, trust anchors, lists, and certification rules—not solely on a cryptographic signature.
10. In 2026, ARF 3.0.0 and the implementing acts constitute the technical references to monitor for any new project.

# 257. Glossary

**ARF**
Architecture and Reference Framework.

**EAA**
Electronic Attestation of Attributes.

**eIDAS**
Electronic Identification, Authentication and Trust Services.

**EUDI**
European Digital Identity.

**FCAF**
Functional Conformance Assessment Framework.

**HAIP**
High Assurance Interoperability Profile.

**LoTE**
List of Trusted Entities.

**mDL**
Mobile Driving Licence.

**mdoc**
Mobile document format from the ISO 18013-5 family.

**OpenID4VCI**
OpenID for Verifiable Credential Issuance.

**OpenID4VP**
OpenID for Verifiable Presentations.

**PID**
Person Identification Data.

**PuB-EAA**
Publicly Associated Electronic Attestation of Attributes according to the EUDI framework.

**QEAA**
Qualified Electronic Attestation of Attributes.

**QES**
Qualified Electronic Signature.

**QTSP**
Qualified Trust Service Provider.

**Relying Party**
Service that requests and verifies information from a wallet.

**SD-JWT VC**
Selective Disclosure JWT-based Verifiable Credential.

**Trust anchor**
Cryptographic trust point used to establish the validity of a chain.

**Wallet Provider**
Organization responsible for providing a wallet solution.

**Wallet Unit**
User-controlled wallet instance, including the components necessary for secure operation.

**WUA**
Wallet Unit Attestation.

**WSCD**
Wallet Secure Cryptographic Device.

# 258. Official sources and documentation

## Legal texts

- Regulation (EU) 2024/1183: <https://eur-lex.europa.eu/eli/reg/2024/1183/oj>
- eIDAS Regulation (EU) No 910/2014 consolidated: <https://eur-lex.europa.eu/eli/reg/2014/910/oj>
- Implementing Regulation (EU) 2025/848 on relying parties: <https://eur-lex.europa.eu/eli/reg_impl/2025/848/oj>

## European Commission

- European Digital Identity Wallet: <https://digital-strategy.ec.europa.eu/en/factpages/european-digital-identity-wallet>
- Entry into force of the regulation: <https://digital-strategy.ec.europa.eu/en/news/entry-force-digital-identity-regulation>
- Implementing regulations: <https://digital-strategy.ec.europa.eu/en/library/implementing-regulation-european-digital-identity-wallets>
- Toolbox: <https://digital-strategy.ec.europa.eu/en/policies/eudi-wallet-toolbox>
- Pilots: <https://digital-strategy.ec.europa.eu/en/policies/eudi-wallet-implementation>

## Architecture and compliance

- ARF: <https://eudi.dev/>
- ARF releases: <https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/releases>
- Essential standards: <https://eudi.dev/latest/technical-specifications/>
- Conformance: <https://conformance.eudi.dev/>
- Reference implementation: <https://docs.eudi.dev/>

## France

- France Identity: <https://france-identite.gouv.fr/>
- Introduction to France Identity: <https://france-identite.gouv.fr/presenter-france-identite/>
- OIDC / EUDI OID4VP Integration: <https://france-identite.gouv.fr/authentification-france-identite/>
- Memorandum of Understanding for the European Wallet: <https://france-identite.gouv.fr/actualite/memorandum_entente.html>

# 259. Further Reading

Study the following next:

1. [[OAuth OpenID]] to master OAuth 2.0 and OpenID Connect;
2. [[Règlement Général sur la Protection des Données (RGPD)]] for the legal foundations and data protection;
3. X.509 and PKI;
4. JOSE/JWT;
5. CBOR/COSE;
6. OpenID4VCI 1.0;
7. OpenID4VP 1.0;
8. HAIP 1.0;
9. ISO/IEC 18013-5;
10. the current version of the ARF.

> [!summary] Key Takeaways
> The European digital identity wallet is not merely a digital version of an identity card. It is a **regulated ecosystem of wallets, issuers, attestations, trust services, and relying parties**, built on cryptographic standards and interoperable protocols. Its value stems as much from **trust governance** and **data minimization** as from the cryptography itself.
