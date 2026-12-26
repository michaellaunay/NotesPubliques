---
schema_version: 1
uid: 01M02EX5C7K7TZWQZ5S5VJKMA1
titre: General Data Protection Regulation (GDPR)
aliases:
- RGPD
- GDPR
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- droit
- donnees-personnelles
- rgpd
- conformite
- vie-privee
resume: 'Comprehensive and up-to-date course on the GDPR: scope of application, personal data, legal bases, rights, accountability, processing on behalf of a controller, security, breaches, data protection impact assessments (DPIAs), international transfers, cookies, AI, and operational compliance.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-21
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C70HV6DMYWV6S30YEB
empreinte_source: f57ceb9ff785af746ac4ab0a9851ea00
---
# General Data Protection Regulation — GDPR

> [!abstract] Objective
> Understand the GDPR as an operational framework, not as a list of formalities: concepts and actors, principles and legal bases, rights of individuals, accountability, security and breaches, data protection impact assessments (DPIAs), international transfers, cookies, software development, cloud, artificial intelligence and the AI Act, sanctions — up to the reforms currently under discussion in 2026.

See also: [[Droits d'auteur]], [[Sécurité avec Python]], [[LLM]], [[Identité numérique européenne]], [[SEO]].

> [!important]
> This course presents the GDPR from a pedagogical and operational perspective, with a focus on France and the European Union. It does not constitute personalized legal advice. For high-risk processing, litigation, or a regulated sector-specific situation, it is necessary to verify the applicable texts and, if necessary, consult a DPO or a specialized lawyer.

The **General Data Protection Regulation** is Regulation (EU) 2016/679 of April 27, 2016. It has been applicable since **May 25, 2018**.

The GDPR is not reduced to consent, cookie banners, or cybersecurity. It establishes a comprehensive governance system for personal data processing based on three key ideas:

1. A processing must have a **purpose and a legal basis**;
2. Individuals must have **effective rights**;
3. Organizations must be able to **demonstrate** their compliance.

This last concept is known as **accountability** or responsibilization.

---

# Table of Contents

1. Foundations, history, and scope
2. Personal data, anonymization, and pseudonymization
3. Actors and responsibilities
4. Fundamental principles of the GDPR
5. Legal bases for processing
6. Sensitive data and special categories
7. Transparency and information for individuals
8. Rights of individuals
9. Profiling and automated decisions
10. Accountability, register, and privacy by design
11. Processors, contracts, and suppliers
12. Security and data breaches
13. Data protection impact assessments (DPIAs) and high-risk processing
14. Retention periods and lifecycle
15. International transfers
16. Cookies, trackers, and ePrivacy
17. GDPR and software development
18. Cloud, SaaS, and external services
19. Artificial intelligence, models, and the AI Act
20. Employment relationships, monitoring, and video surveillance
21. Sanctions, controls, and litigation
22. Building a compliance program
23. Practical cases
24. Practical exercises
25. Final project
26. Compliance checklist
27. Glossary
28. Official references

---

# 1. Foundations, History, and Scope

## 1.1 From Directive 95/46/EC to the GDPR

Before the GDPR, the protection of personal data in the European Union was primarily based on the **Directive 95/46/EC**. A directive must be transposed into national law, which led to differences between member states.

The GDPR is a **regulation**: it is directly applicable throughout the European Union and the European Economic Area, while allowing some flexibility for national legislation.

In France, it is closely linked to the **Law on Information Technology and Liberties** of January 6, 1978, as amended.

## 1.2 The GDPR Protects Individuals, Not Abstract Data

The purpose of the GDPR is to protect **natural persons** in relation to the processing of their personal data.

It does not protect, as such:

- data related to a legal entity;
- a truly anonymous statistic;
- information that no longer reasonably allows the identification of a person.

However, a mundane piece of data can become personal when combined with other information.

## 1.3 Material Scope

The GDPR applies to the processing of personal data:

- when automated;
- or when not automated but contained in or intended to be contained in a structured file.

The term **processing** is very broad. It includes, among other things:

- collecting;
- storing;
- organizing;
- consulting;
- modifying;
- matching;
- transmitting;
- making available;
- archiving;
- deleting;
- destroying.

A simple consultation of personal data can therefore constitute processing.

## 1.4 Territorial Scope

The GDPR applies, among other things:

1. to processing carried out in the context of the activities of an establishment located in the Union;
2. to certain processing carried out by a non-Union entity when it concerns **persons located within the Union** and is related to:
   - the offer of goods or services to those persons;
   - or the monitoring of their behavior within the Union.

> [!warning]
> Stating that the GDPR applies to "all data of European residents" is a misleading simplification. Article 3, for example, reasons primarily based on the establishment of the organization, and in certain extraterritorial cases, on **persons concerned who are located within the Union**.

## 1.5 Important Exclusions

The GDPR does not apply in the same way to all processing activities. Among the exclusions or specific regimes are:

- strictly personal or domestic activities;
- certain processing related to national security;
- processing by competent authorities for criminal purposes, governed notably by the "Police-Justice" Directive 2016/680.

---

## 1.6 A Reform Under Discussion: the "Digital Omnibus"

On November 19, 2025, the European Commission presented the **Digital Omnibus** package, a proposal for a regulation modifying the GDPR, the ePrivacy Directive, the Data Act, the NIS 2 Directive, and Regulation 2018/1725 as a single package, in the name of simplification and competitiveness. Among the proposed changes for the GDPR:

- a **definition of personal data** to be assessed from the perspective of each data controller, with specific re-identification criteria specified by implementing acts, which would narrow the scope of application for pseudonymized data;
- integration of rules on **cookies and trackers** into the GDPR: refusal as simple as acceptance, prohibition of requesting consent again within six months after a refusal, taking into account preferences expressed in the browser;
- for **data breaches**, a notification threshold raised to only high-risk breaches, a deadline extended from 72 to 96 hours, and a single reporting portal common to the GDPR, NIS 2, and DORA;
- simplification of **DPIAs** and the associated documentation;
- explicit recognition of **legitimate interest** for training AI systems, subject to conditions.

On February 11, 2026, the European Data Protection Board (EDPB) and the European Data Protection Supervisor (EDPS) issued a joint opinion (2/2026). They support the goal of simplification but consider that several measures would lower the level of protection and create legal uncertainty. Digital rights groups such as noyb are much more critical.

> [!important]
> The Digital Omnibus is a **proposal** currently under review by the European Parliament and the Council. As of the date of this course update (August 2026), no GDPR obligations have changed; the first effects, if the text is adopted, are not expected before the end of 2026 or 2027. For a project, continue to apply the GDPR as it is, following the legislative procedure.

# 2. Personal Data, Anonymization, and Pseudonymization

## 2.1 What is Personal Data?

A **personal data** is information relating to an identified or identifiable natural person.

Clear examples:

- name and first name;
- postal address;
- an email address identifying an individual;
- phone number;
- photograph of a person;
- social security number.

Examples that are sometimes less obvious:

- client identifier;
- advertising identifier;
- IP address;
- cookie identifier;
- device identifier;
- location data;
- browsing history;
- combination of characteristics allowing a person to be distinguished.

Identification can be **direct** or **indirect**.

## 2.2 "Identifiable" does not mean "known name"

A person can be identifiable even if their name never appears in the database.

Example:

```text
utilisateur = 4f93c7
ville = Lille
âge = 47
profession = chirurgien pédiatrique
```

If the combination of information reasonably allows the person to be identified, the data remains personal.

## 2.3 Pseudonymization

**Pseudonymization** replaces or separates direct identifiers, for example:

```text
Jean Dupont -> patient_008471
```

The table allowing the identification of Jean Dupont is stored separately.

Pseudonymization is a very useful security and minimization measure, but:

> [!important]
> Pseudonymized data remains **personal data** as long as re-identification remains reasonably possible using additional information.

## 2.4 Anonymization

A truly **anonymized** data no longer allows identifying a person using reasonably likely means.

Anonymization must be evaluated in context:

- Possible singling out?
- Ability to link multiple records?
- Ability to infer identity or attributes?
- Existence of external databases enabling re-identification?

Simply removing the name and first name is generally **not** anonymization.

## 2.5 Encryption

Encryption protects data against certain unauthorized access, but encrypted data is not necessarily anonymous.

If the organization can decrypt it, it generally remains personal data.

---

# 3. Actors and Responsibilities

## 3.1 Data subject

The **data subject** is the natural person to whom the data relates.

Examples:

- client;
- employee;
- candidate;
- app user;
- patient;
- website visitor.

## 3.2 Controller

The **controller** determines the purposes and essential means of the processing.

Questions to ask:

- Why are we processing this data?
- Who decides on this purpose?
- Who sets the structuring choices of the processing?

## 3.3 Processor

The **processor** processes personal data **on behalf of** the controller.

Possible examples depending on context:

- hosting provider;
- SaaS provider;
- payroll provider;
- email sending company;
- support center;
- IT management provider.

A provider is not automatically a processor. If it determines its own purposes, it may be a controller for all or part of the operations.

## 3.4 Joint controller

When multiple actors jointly determine the purposes and essential means of a processing, they may be joint controllers.

Article 26 then requires transparently allocating their obligations, without preventing the data subject from exercising their rights against them when the GDPR permits.

## 3.5 Data Protection Officer — DPO

The DPO advises, monitors, and supports compliance.

Their appointment is mandatory, for example, when:

- processing is carried out by a public authority or body, except for certain jurisdictions;
- core activities involve regular and systematic large-scale monitoring;
- core activities involve large-scale processing of special categories of data or certain criminal data.

The DPO must benefit from:

- sufficient independence;
- resources;
- access to necessary information;
- absence of conflicts of interest.

The DPO is not "responsible for compliance on behalf of the company": legal responsibility remains with the actors designated by the regulation.

# 4. Fundamental Principles of the GDPR

Article 5 forms the backbone of the regulation.

## 4.1 Lawfulness, Loyalty, and Transparency

A processing operation must:

- be based on a legal basis;
- not unjustly deceive or surprise individuals;
- be explained in an accessible manner.

## 4.2 Limitation of Purpose

Data must be collected for purposes that are:

- determined;
- explicit;
- legitimate.

Data collected for a specific purpose cannot be freely reused for any other objective.

## 4.3 Data Minimization

Data should be limited to what is **adequate, relevant, and necessary**.

Example: Requesting a full birth date, phone number, and profession to send a newsletter is generally difficult to justify if these details do not serve the purpose.

## 4.4 Accuracy

Data must be accurate and, where necessary, kept up to date.

Inaccurate data can lead to incorrect decisions, sometimes with significant consequences for the individual.

## 4.5 Limitation of Storage Period

Data should not be stored in an identifiable form longer than necessary.

Therefore, it is necessary to define:

- a duration;
- or criteria to determine this duration;
- and automate archiving, deletion, or anonymization as much as possible.

## 4.6 Integrity and Confidentiality

Processing must be protected against:

- unauthorized access;
- disclosure;
- modification;
- loss;
- destruction;
- accidental unavailability.

Security therefore concerns **confidentiality, integrity, and availability**.

## 4.7 Accountability

The data controller must comply with the principles **and be able to demonstrate that compliance**.

This requirement transforms compliance into an ongoing, documented process:

```text
identifier -> décider -> documenter -> mettre en œuvre -> contrôler -> améliorer
```

---

# 5. Legal Bases for Processing

## 5.1 A Legal Basis per Purpose

Each processing purpose must be based on an appropriate legal basis.

Article 6 provides six main bases:

1. consent;
2. contract or pre-contractual measures;
3. legal obligation;
4. protection of vital interests;
5. public interest mission or exercise of public authority;
6. legitimate interest.

> [!warning]
> **Consent is not the default legal basis under the GDPR.** In many processing operations, another basis is more appropriate.

## 5.2 Consent

For consent to be valid, it must, among other things, be:

- freely given;
- specific;
- informed;
- unambiguous;
- demonstrable;
- as easily withdrawable as it was given.

A pre-ticked box does not constitute valid consent.

A refusal should not result in unjustified consequences when the processing is not necessary for the requested service.

## 5.3 Performance of a Contract

This basis covers processing that is **objectively necessary**:

- for the performance of a contract to which the individual is a party;
- or for pre-contractual measures taken at their request.

Simply including an operation in general terms does not automatically make it "necessary for the contract."

## 5.4 Legal Obligation

Example: Retaining certain documents to comply with accounting or tax obligations.

The basis must be linked to an obligation under Union law or applicable national law.

## 5.5 Vital Interests

This basis primarily applies to situations where processing is necessary to protect the life or integrity of a person when other bases are not suitable.

## 5.6 Public Interest Mission

It concerns processing necessary for the performance of a public interest mission or the exercise of public authority, based on an appropriate legal basis.

## 5.7 Legitimate Interest

Legitimate interest requires a structured analysis:

1. **legitimate purpose** : what real interest does the organization or a third party pursue?
2. **necessity** : is the processing truly necessary for that interest?
3. **balancing** : do the rights and freedoms of the individual prevail?

It is especially important to examine:

- reasonable expectations of the individual;
- nature of the data;
- context of collection;
- potential impact;
- safeguards implemented;
- possibility to object.

A legitimate interest is not a clause that allows justifying any processing retroactively.

## 5.8 Changing the legal basis

The legal basis must be chosen **before** processing. Replacing it opportunistically after a compliance issue is generally poor practice and may render the information provided to individuals inconsistent.

---

# 6. Sensitive data and special categories

## 6.1 Article 9

Certain categories of data benefit from enhanced protection:

- racial or ethnic origin;
- political opinions;
- religious or philosophical beliefs;
- trade union membership;
- genetic data;
- biometric data processed to uniquely identify a person;
- health data;
- sex life;
- sexual orientation.

Their processing is **generally prohibited**, unless an exception under Article 9(2) applies.

> [!important]
> An Article 6 basis and an appropriate condition under Article 9 may be required together.

## 6.2 Biometric data

Not all photos are automatically considered "sensitive biometric data."

They become so, particularly when they result from a specific technical processing related to physical, physiological, or behavioral characteristics and are used to uniquely identify or authenticate a person.

## 6.3 Criminal data

Data related to criminal convictions and offenses fall under Article 10 and specific national rules.

In France, their processing is strongly regulated by the Data Protection Act.

## 6.4 Minors

For information society services where processing is based on consent, the GDPR generally sets the threshold at 16 years, but allows Member States to lower it to 13 years.

In France, Article 45 of the Data Protection Act sets the threshold at **15 years**. Below this age, consent must, in this context, be obtained jointly from the minor and the holder(s) of parental authority.

Information intended for minors must be particularly clear and understandable.

---

# 7. Transparency and information to individuals

## 7.1 Articles 12 to 14

The individual must be informed about:

- who processes their data;
- for what purposes;
- on what legal basis;
- what categories of data are involved;
- who may receive them;
- how long they are stored or according to what criteria;
- what rights they have;
- how to contact the DPO if one exists;
- whether there are transfers outside the EEA and on what mechanism they are based;
- if applicable, the existence of automated decision-making and the required information under the GDPR.

## 7.2 Direct and indirect collection

- **Article 13** : data collected directly from the individual.
- **Article 14** : data obtained from another source.

Indirect collection requires, among other things, informing about the categories of data and their source, subject to exceptions provided by the regulation.

## 7.3 Layered information

A good interface can present:

### First level

- essential purpose;
- controller;
- significant choices;
- link to more information.

### Second level

- full policy with all necessary elements.

This approach avoids choosing between an unreadable interface and legally insufficient information.

## 7.4 Avoid dark patterns

A data protection interface must not unduly push the user toward the most intrusive option.

Problematic examples:

- a large "Accept" button and an almost invisible refusal;
- multiple screens to refuse;
- guilt-inducing vocabulary;
- ambiguous checkboxes;
- double negatives;
- practical impossibility of withdrawing consent.

---

# 8. Rights of Individuals

## 8.1 Response Time

The controller must generally respond **within one month** from the date of receipt of the request.

This period may be extended by two months when necessary due to the complexity and volume of requests, provided that the individual is informed within the first month and the extension is justified.

## 8.2 Identity Verification

A balance must be struck:

- not disclosing data to an imposter;
- not systematically requiring identification when unnecessary.

Additional information should only be requested when reasonable doubts exist about the identity.

## 8.3 Right of Access

An individual may obtain, among other things:

- confirmation of whether a processing activity exists;
- access to the data;
- a copy of the data;
- additional information as specified in Article 15.

Access must not infringe upon the rights and freedoms of others.

## 8.4 Rectification

An individual may request correction of inaccurate data or completion of incomplete data.

## 8.5 Erasure

The right to erasure applies in several situations, for example when:

- the data is no longer necessary;
- consent is withdrawn and no other legal basis remains;
- the individual successfully objects to the processing;
- the processing is unlawful.

However, exceptions exist:

- freedom of expression and information;
- legal obligation;
- public interest mission in certain cases;
- public health;
- archives, research, or statistics under conditions;
- establishing, exercising, or defending legal rights.

The "right to be forgotten" therefore does not mean "the right to erase all information everywhere."

## 8.6 Limitation of Processing

Limitation may allow temporarily freezing certain uses without immediately deleting the data.

## 8.7 Portability

Portability applies when:

- the processing is based on consent or a contract;
- the processing is carried out using automated means.

It generally applies to data provided by the individual, in a structured, commonly used, and machine-readable format.

## 8.8 Objection

An individual may object to certain processing activities based on:

- legitimate interest;
- a public interest mission.

For **direct marketing**, objection benefits from a particularly strong regime: when an individual objects, the data must no longer be processed for this purpose.

## 8.9 Do Not Confuse the Rights

```text
accès       -> voir et obtenir ses données
rectification -> corriger
suppression -> effacer lorsque les conditions sont réunies
limitation  -> geler certains traitements
portabilité -> récupérer/transmettre certaines données
opposition  -> demander l'arrêt d'un traitement dans les cas prévus
```

---

# 9. Profiling and Automated Decisions

## 9.1 Profiling

Profiling is a form of automated processing aimed at evaluating certain personal aspects, for example:

- work performance;
- economic situation;
- health;
- preferences;
- reliability;
- behavior;
- location.

Profiling is not automatically prohibited, but it must comply with all applicable GDPR requirements.

## 9.2 Article 22

Article 22 protects the individual against certain decisions based **exclusively** on automated processing that produce legal effects or significantly affect them in a similar manner.

Exceptions exist, for example when the decision:

- is necessary for the conclusion or performance of a contract;
- is permitted by applicable law with appropriate safeguards;
- is based on explicit consent.

Guarantees must then be provided when the regulation requires it, particularly the possibility of obtaining human intervention and contesting the decision.

## 9.3 Recent Example: Automated Decisions

In August 2026, the Dutch Data Protection Authority, in cooperation with the CNIL, announced a fine of nearly **€825 million** against Uber regarding automated individual decisions concerning drivers.

The pedagogical value of this case is not only the amount: it demonstrates that Article 22 and the governance of algorithmic decisions are major operational topics.

## 9.4 Explainability

Transparency should not be reduced to publishing the source code of an algorithm.

It is necessary to be able to document, according to the context:

- the data used;
- the main categories of factors;
- the general logic of the process;
- possible consequences;
- recourse mechanisms;
- human controls.

---

# 10. Accountability, Register, and Privacy by Design

## 10.1 The Processing Register

Article 30 provides for a register of processing activities in applicable cases.

Example structure:

| Field | Example |
|---|---|
| Processing | Customer account management |
| Purpose | To provide the service |
| Legal basis | Contract |
| Persons | Customers |
| Data | Identity, contact, identifier |
| Recipients | Support, hosting provider |
| Transfers | To be documented |
| Duration | Duration of contract + justified archiving |
| Security | MFA, encryption, access control |

## 10.2 Attention to the Exception for Organizations with Fewer than 250 Employees

The GDPR contains a limited exception for certain organizations employing fewer than 250 people.

This does not mean "SMEs = no register." The exception does not apply, for example, when the processing:

- is likely to pose a risk to rights and freedoms;
- is not occasional;
- involves certain sensitive or criminal data.

In practice, a register often serves as a useful governance tool even when a strict reading of the text might allow for a partial exemption.

## 10.3 Data Protection by Design

**Privacy by design** involves integrating data protection from the outset of design:

```text
besoin -> architecture -> minimisation -> droits -> sécurité -> test -> exploitation
```

Not:

```text
produit terminé -> ajouter une politique de confidentialité
```

## 10.4 Data Protection by Default

**Privacy by default** means that default settings must be the most protective possible while remaining compatible with the purpose.

Examples:

- Private profile by default when the service does not require public publication;
- Optional collection disabled;
- Limited retention period;
- Unnecessary sharing disabled.

## 10.5 Evidence of Compliance

Examples of documentation:

- Register;
- Legal basis analysis;
- Balancing tests;
- data protection impact assessments (DPIAs);
- Article 28 contracts;
- Retention policies;
- Rights procedures;
- Breach register;
- Consent evidence;
- Security audits;
- Transfer analyses.

---

# 11. Processors, Contracts, and Suppliers

## 11.1 Choosing a Processor

A data controller should not select a supplier solely based on price or functional quality.

It is necessary to examine, among other things:

- Data location;
- Sub-processors;
- Security measures;
- Ability to assist with rights;
- Deletion/restitution of data;
- International transfers;
- Incident notification;
- Audits and available evidence.

## 11.2 Article 28 Contract

The contract must notably cover:

- Object and duration;
- Nature and purpose;
- Type of data;
- Categories of individuals;
- Documented instructions;
- Confidentiality;
- Security;
- Use of sub-processors;
- Assistance with rights;
- Assistance with security and DPIAs;
- Data handling at contract end;
- Information enabling demonstration of compliance and audits.

## 11.3 Sub-processors

A SaaS provider may itself rely on:

- a public cloud;
- an email service;
- a logging solution;
- a support provider.

The entire chain of processors and sub-processors must be identified and subject to appropriate controls.

## 11.4 Controller or processor? Assess each processing operation separately

An enterprise may be:

- a processor for one operation;
- a data controller for another.

For example, a provider may process data on behalf of a client to deliver a service. Depending on the context, the provider may also act as controller when processing data for its own billing, security or legal obligations.

---

# 12. Security and data breaches

## 12.1 Article 32: Risk-appropriate security

The GDPR does not impose a fixed list of technologies. It requires **risk-appropriate measures**.

Examples:

- access control;
- MFA;
- encryption;
- pseudonymization;
- segmentation;
- logging;
- backups;
- restoration tests;
- patch management;
- access review;
- protection against exfiltration;
- regular tests and audits.

## 12.2 Personal data breach

A personal data breach is a security incident resulting, accidentally or unlawfully, in:

- destruction;
- loss;
- alteration;
- unauthorized disclosure;
- unauthorized access.

It may affect:

- confidentiality;
- integrity;
- availability.

## 12.3 The three levels of response

### No risk to individuals

- document in the internal breach register;
- no need to notify the supervisory authority.

### Risk to rights and freedoms

- document;
- notify the competent supervisory authority as soon as possible, and preferably **within 72 hours** after becoming aware.

### High risk

- document;
- notify the supervisory authority;
- inform the affected individuals as soon as possible, unless an exception under the regulation applies.

## 12.4 The processor’s role in an incident

The processor must notify the controller of the breach **without undue delay** after becoming aware of it.

The contract must provide a sufficiently fast escalation channel to allow the controller to meet its own deadlines.

## 12.5 Progressive notification

Do not wait to complete the entire investigation if the 72-hour deadline expires.

If some information is still unavailable, the initial notification may be supplemented later.

## 12.6 Recent case study

The CNIL fined Free Mobile and Free a total of **€42 million** in January 2026, primarily for security measures deemed inadequate; the decision regarding Free Mobile also addressed excessive data retention periods.

This example reminds us that security and retention are monitored as concrete obligations, not merely as declarative principles.

---

# 13. Data protection impact assessments (DPIAs) and high-risk processing

The **data protection impact assessment** is referred to as:

- AIPD in French;
- DPIA in English, for *Data Protection Impact Assessment*.

## 13.1 When is it required?

A DPIA is mandatory when a type of processing is likely to pose a **high risk** to the rights and freedoms of individuals.

Article 35 specifically lists certain cases:

- systematic and in-depth evaluation of individuals based on automated processing producing certain effects;
- large-scale processing of special categories of data or criminal data;
- large-scale systematic monitoring of publicly accessible areas.

The CNIL also publishes lists of processing activities for which a DPIA is required or not required.

## 13.2 Content of a DPIA

A DPIA includes, among other things:

1. description of the processing;
2. purposes;
3. necessity and proportionality;
4. risks to individuals;
5. measures planned to reduce these risks.

## 13.3 High residual risk

If a high risk remains despite the measures considered, a **prior consultation** with the supervisory authority may be necessary before implementing the processing.

## 13.4 A DPIA is an ongoing process

It must be reassessed when the risk changes:

- new purpose;
- new dataset;
- new provider;
- new technology;
- scale change;
- incident revealing a weakness.

---

# 14. Retention periods and lifecycle

## 14.1 No universal duration

The GDPR does not state "retain all data for X years."

The duration must be determined based on:

- the purpose;
- legal obligations;
- prescription periods;
- sector-specific recommendations;
- risks;
- actual necessity.

## 14.2 Three useful phases

The CNIL commonly distinguishes:

1. **active base**: data necessary for current operations;
2. **intermediate archiving**: restricted access for potential legal obligations or disputes;
3. **final archiving**: only when a legal justification exists, particularly in certain archival contexts.

Not all data necessarily passes through all three phases.

## 14.3 Example

```text
compte actif
   |
   v
fin de relation commerciale
   |
   +--> suppression des données devenues inutiles
   |
   +--> archivage restreint des éléments nécessaires
            |
            v
       purge à échéance
```

## 14.4 Designing the purge

A retention policy must be translated into technical mechanisms:

- TTL;
- purge jobs;
- time-based partitions;
- encrypted archiving;
- backup retention rules;
- deletion of replicas;
- log processing;
- procedures covering data held by processors.

> [!warning]
> "We will manually delete if someone remembers to do so one day" is not a robust retention policy.

---

# 15. International transfers

## 15.1 What is a transfer?

An international transfer must be analyzed when a GDPR-compliant exporter makes data available to a recipient located in a third country or an international organization, under the conditions of Chapter V.

The physical location of the server is not the only factor to consider: remote access and the supplier chain may also be relevant.

## 15.2 Adequacy decision

The European Commission may recognize that a country, territory, sector, or organization provides an adequate level of protection.

When an adequacy decision covers the transfer, no additional Article 46 mechanism is required for that transfer.

The list evolves, so it must be checked at the time of the project.

Recent developments include:

- the adequacy decision for the European Patent Office in 2025;
- the renewal of the UK adequacy decision in December 2025;
- an adequacy decision for Brazil in January 2026.

## 15.3 United States: From Privacy Shield to Data Privacy Framework

### Previous framework

The **EU-US Privacy Shield** was invalidated by the Court of Justice of the European Union in the **Schrems II** ruling of July 16, 2020.

It should no longer be presented as a current valid mechanism.

### Current framework

On **July 10, 2023**, the European Commission adopted an adequacy decision regarding the **EU-US Data Privacy Framework (DPF)**.

Transfers to organizations that are certified and covered under this framework may benefit from this decision under applicable conditions.

It is necessary to verify:

- that the organization is properly certified;
- that the certification covers the relevant data and entity;
- that the status remains valid.

The Commission published its first periodic review of the functioning of this decision in October 2024.

## 15.4 Standard Contractual Clauses — SCC

When adequacy does not apply, the **standard contractual clauses** of the Commission may constitute an appropriate safeguard.

The 2021 SCCs use multiple modules depending on roles:

- controller → controller;
- controller → processor;
- processor → processor;
- processor → controller.

## 15.5 Third-Country Assessment and Additional Measures

Since Schrems II, signing SCCs is not always sufficient to complete the assessment.

It must be verified whether the laws and practices of the third country actually allow for the required level of protection to be respected, and, if necessary, additional measures should be considered:

- strong encryption with keys under appropriate control;
- pseudonymization before transfer;
- data separation;
- organizational and contractual measures.

This process is often referred to as **Transfer Impact Assessment — TIA**.

## 15.6 BCR

**Binding Corporate Rules** can govern certain transfers within an international group after approval under the applicable mechanism.

## 15.7 Exceptions under Article 49

Exceptions should not be transformed into a standard mechanism for mass and repetitive transfers.

They cover specific situations, for example certain occasional transfers based on explicit consent after informing about risks, or necessary for certain contracts, under the conditions specified in the text.

---

# 16. Cookies, Trackers, and ePrivacy

## 16.1 Cookies ≠ GDPR Only

In France, rules regarding reading and writing information in the terminal stem mainly from **Article 82 of the Data Protection Act**, which transposes Article 5(3) of the ePrivacy Directive.

The GDPR primarily comes into play to define consent requirements when consent is needed and for the personal data processing that results from it.

## 16.2 Principle

Unless exempted, a tracker subject to consent must not be placed or read before the user has given consent.

Consent must be:

- prior;
- free;
- informed;
- specific;
- unambiguous;
- demonstrable.

## 16.3 Refusing Must Be as Easy as Accepting

A banner of the type:

```text
[ TOUT ACCEPTER ]

Pour refuser, ouvrez "paramètres", puis 4 sous-menus...
```

is difficult to reconcile with the principle of a free and simple choice.

A more balanced interface:

```text
[ TOUT REFUSER ]    [ PERSONNALISER ]    [ TOUT ACCEPTER ]
```

## 16.4 Exempt Trackers

Some strictly necessary trackers may be exempt from consent, for example in certain configurations:

- authentication;
- shopping cart;
- necessary balancing or security;
- certain audience measurement activities meeting strict criteria.

Exemption of certain audience measurement trackers is not automatic: the CNIL imposes specific conditions, particularly limiting audience measurement to the exclusive use of the publisher and absence of cross-site tracking.

## 16.5 Multi-Device Consent

In January **2026**, the CNIL published final recommendations on **multi-device consent**.

The idea is to allow, in certain architectures related to a user account, synchronization of consent choices across multiple devices while preserving:

- understanding of the choice;
- freedom;
- proof;
- withdrawal;
- information about the multi-device scope.

This topic illustrates why a CMP (*Consent Management Platform*) is not just a simple graphical widget: it is part of the compliance architecture.

## 16.6 Example Matrix

| Tracker | Purpose | Consent Required? | Duration | Provider |
|---|---|---:|---|---|
| session | maintain session | as needed/exempt | session | internal |
| cart | preserve cart | as needed/exempt | defined | internal |
| analytics | audience | typically yes | defined | vendor |
| advertising | targeting | yes in principle | defined | ad network |

---

# 17. GDPR and Software Development

The GDPR must be translated into technical requirements.

## 17.1 Data Model

Before adding a field:

```text
Quel besoin métier ?
Pourquoi cette donnée ?
Quelle base légale ?
Qui y accède ?
Combien de temps ?
Comment la supprimer ?
Comment la restituer ?
```

## 17.2 Rights API

A well-designed system allows for the retrieval of a person's data through:

- primary database;
- CRM;
- object storage;
- relevant logs;
- search engine;
- marketing tools;
- external providers.

The identity must be resolved without disclosing another person's data.

## 17.3 Conceptual Example of Retention Policy

```yaml
customer_account:
  active: while_contract_active
  intermediate_archive: 5y_if_justified
  purge_job: monthly

support_ticket:
  active: 2y_after_closure
  purge_job: weekly
```

The durations mentioned here are illustrative only and must be justified for the actual processing.

## 17.4 Logs

Logs may contain:

- IP addresses;
- identifiers;
- URLs with parameters;
- tokens;
- entered content;
- business events.

Avoid:

```text
Authorization: Bearer eyJ...
password=...
medical_note=...
```

Best practices:

- mask secrets;
- minimize payloads;
- define retention periods;
- limit access;
- separate technical and business logs;
- document purposes.

## 17.5 Backups and Right to Erasure

The right to erasure does not necessarily mean that a single byte must disappear instantly from all immutable backups.

However, it is necessary to:

- prevent deleted data from reappearing in the active system;
- set backup retention periods;
- limit their usage;
- plan how deletions are reapplied during restoration;
- document the architecture.

## 17.6 Test Data

Avoid automatically copying production data containing personal information into development environments.

Prefer:

- synthetic data;
- robust anonymization;
- minimized and protected subsets when absolutely necessary.

---

# 18. Cloud, SaaS, and External Services

## 18.1 "Hosted in Europe" Is Not Sufficient

A cloud analysis must examine:

- contracting entity;
- location of processing;
- support access;
- processors;
- transfers;
- encryption keys;
- telemetry;
- logs;
- backups;
- exit mechanisms.

## 18.2 Questions for a Provider

```text
Où sont les données ?
Qui peut y accéder ?
Quels sous-traitants utilisez-vous ?
Quels mécanismes de transfert ?
Comment gérez-vous les demandes de droits ?
Quel délai de notification d'incident ?
Comment supprimer toutes les données ?
Combien de temps les sauvegardes persistent-elles ?
Quelles certifications et quels rapports d'audit fournissez-vous ?
```

## 18.3 Client-Side Encryption

Client-side encryption can reduce risks when the provider does not have access to the keys.

However, it does not automatically resolve:

- metadata;
- identifiers;
- telemetry;
- transfers of other data;
- governance obligations.

## 18.4 Reversibility

Data protection also involves managing the lifecycle:

- export;
- migration;
- deletion;
- obtain certification;
- process copies and backups.

---

# 19. Artificial Intelligence, Models, and AI Act

## 19.1 GDPR Applies to AI When Personal Data Is Processed

The fact that a system is called "AI," "machine learning," or "LLM" does not exempt it from GDPR.

Processing may occur during:

- corpus collection;
- preparation;
- training;
- fine-tuning;
- evaluation;
- inference;
- logging;
- continuous improvement.

## 19.2 GDPR Questions for an AI Project

```text
Le corpus contient-il des données personnelles ?
Quelle est la finalité ?
Quelle base légale ?
Des données de l'article 9 sont-elles présentes ?
Les personnes sont-elles informées directement ou indirectement ?
Peut-on exercer les droits ?
Le modèle mémorise-t-il des données ?
Quels risques de réidentification ou extraction ?
Une AIPD est-elle nécessaire ?
Existe-t-il des transferts ?
```

## 19.3 Legitimate Interest and AI

In 2025, the CNIL published detailed recommendations on developing AI systems. It emphasizes that legitimate interest may be relevant in certain private projects, but only after a thorough analysis of necessity, reasonable expectations, impact, and safeguards.

Do not transform:

```text
"nous voulons entraîner un modèle"
```

into:

```text
"donc intérêt légitime"
```

without analysis.

## 19.4 Public Data

A publicly accessible data remains potentially personal data.

"Was on the Internet" does not negate:

- purpose;
- legal basis;
- information;
- rights;
- data minimization;
- security obligations.

## 19.5 Model and Personal Data

Whether a trained model itself constitutes personal data depends on the context and the possibility of obtaining or inferring information about identifiable individuals.

It is necessary to examine in particular:

- memorization;
- extraction;
- membership inference;
- inversion;
- identifiers present in outputs;
- actual capacity to isolate a person.

## 19.6 GDPR and AI Act

The **European AI Act — Regulation (EU) 2024/1689** does not replace the GDPR.

Both texts may apply to the same system.

As of August 29, 2026:

- certain provisions of the AI Act have been applicable since February 2, 2025;
- provisions related to general-purpose AI models and governance have been applicable since August 2, 2025;
- the AI Act is generally applicable as of **August 2, 2026**, with certain obligations still following specific timelines, particularly those referred to in Article 113.

As of August 2, 2026, new transparency obligations under the regulation begin to apply to certain AI systems.

## 19.7 Privacy engineering for AI

Possible measures depending on the risk:

- corpus filtering;
- deduplication;
- minimization;
- pseudonymization;
- differential privacy in certain cases;
- access control;
- limitation of prompt retention;
- redaction of sensitive data;
- memorization evaluation;
- output auditing;
- rights procedures;
- provenance documentation.

---

# 20. Work relationships, surveillance, and video surveillance

## 20.1 Employees

The subordinate relationship often makes consent difficult as a legal basis in the employment relationship, as the real freedom of the employee must be assessed.

An HR processing must particularly respect:

- necessity;
- proportionality;
- information;
- limited access;
- retention period;
- security.

## 20.2 Surveillance

An organization cannot conclude:

```text
ordinateur professionnel -> donc surveillance illimitée
```

The purpose, proportionality, and fundamental rights must be evaluated.

Permanent and excessive surveillance of employees may constitute a violation of the minimization principle.

In July 2026, the CNIL stated that several recent simplified sanctions concerned notably video systems continuously filming employees.

## 20.3 Video surveillance and video protection

Terms and regimes may vary depending on:

- whether the location is accessible or not to the public;
- purpose;
- applicable national law.

Both must be examined:

- legal basis;
- information;
- camera angles;
- duration;
- authorizations;
- security;
- potential need for a DPIA;
- specific national rules.

---

# 21. Sanctions, controls, and litigation

## 21.1 Powers of authorities

A supervisory authority may, among other things:

- investigate;
- request information;
- conduct audits;
- issue injunctions;
- limit or prohibit processing;
- impose administrative fines within the limits set by the regulation.

## 21.2 Two fine ceilings

Depending on the categories of violations, Article 83 provides for ceilings that may reach:

### Level 1

- €10 million;
- or, for a company, up to 2% of the total annual worldwide turnover of the previous fiscal year;
- the higher amount is applied as specified in the text.

### Level 2

- €20 million;
- or up to 4% of the total annual worldwide turnover;
- the higher amount is applied.

However, a sanction is not automatically equal to the ceiling.

## 21.3 Other consequences

Non-compliance may also result in:

- injunction to delete data;
- suspension of processing;
- litigation;
- compensation claims;
- loss of contracts;
- incident costs;
- loss of trust;
- obligation to rebuild a system.

## 21.4 Sanctions: not only learn the amounts

In 2025, the CNIL reported having issued **83 sanctions** for a total of approximately **€486.8 million** in fines. Recurring themes included cookies, employee surveillance, and data security.

In 2026, published decisions still reveal the diversity of compliance gaps:

- security;
- conservation;
- rights;
- surveillance;
- cookies;
- DPIAs;
- relationships between controllers and processors;
- automated decisions.

The goal of a course is therefore not to memorize a list of records, but to identify the operational obligations being controlled.

---

# 22. Building a Compliance Program

## 22.1 Step 1 — Map

List:

- applications;
- databases;
- flows;
- vendors;
- data;
- affected individuals;
- transfers;
- purposes.

## 22.2 Step 2 — Qualify

For each processing activity:

```text
finalité ?
responsable ?
base légale ?
données sensibles ?
destinataires ?
durée ?
transfert ?
AIPD ?
droits ?
mesures de sécurité ?
```

## 22.3 Step 3 — Prioritize by Risk

Examples of high-priority areas:

- health data;
- biometrics;
- children's data;
- surveillance;
- significant profiling;
- large scale;
- internet exposure;
- complex transfers;
- automated decision-making;
- old databases without a purge policy.

## 22.4 Step 4 — Correct

Possible action plan:

```text
P0 : violation active ou exposition critique
P1 : traitement illicite / droits impossibles / sécurité majeure
P2 : documentation, contrats, durées, interfaces
P3 : optimisation continue
```

## 22.5 Step 5 — Industrialize

Automate:

- periodic reviews;
- purges;
- vendor inventories;
- incident detection;
- rights handling;
- consent evidence;
- configuration control;
- team training.

## 22.6 Privacy Review in the Product Cycle

Example milestones:

```text
idée
  -> qualification données
  -> revue architecture
  -> base légale
  -> AIPD si nécessaire
  -> sécurité
  -> textes d'information
  -> test des droits
  -> go-live
  -> revue périodique
```

---

# 23. Practical Cases

## 23.1 Newsletter

A company wants to send a newsletter to individuals.

Questions:

- which electronic marketing rule applies in addition to GDPR?
- what mechanism allows unsubscribing?
- how long to retain information?
- how to document objections?

GDPR must be combined here with electronic communications law.

## 23.2 Sports Application

An app collects:

- identity;
- heart rate;
- location;
- sleep.

Analysis points:

- some data may relate to health;
- minimization;
- Article 9;
- security;
- transfer to cloud vendor;
- possible need for a DPIA, depending on the processing;
- retention;
- rights.

## 23.3 B2B SaaS

A client transfers its employee database to a SaaS.

Is the SaaS provider a processor?

Often, yes, for a service delivered under the client’s instructions. Each processing operation must be assessed separately. The SaaS provider may act as controller for certain other operations.

To examine:

- Article 28 DPA;
- processors;
- transfers;
- security;
- retention;
- contract termination.

## 23.4 External LLM

A team copies customer tickets into a SaaS chatbot.

Immediate questions:

- personal data in prompts?
- secrets?
- purpose?
- vendor role?
- use for training models?
- retention?
- location?
- transfers?
- rights?
- sensitive data?

The first measure may be as simple as not sending unnecessary data.

## 23.5 Cameras in a Workshop

Management wants to continuously film all workstations "for security."

It is necessary to distinguish:

- real security;
- performance monitoring;
- necessity;
- filmed areas;
- alternatives;
- proportionality;
- information;
- duration;
- possible need for a DPIA.

A vague purpose does not automatically justify continuous surveillance.

---

# 24. Practical Exercises

## TP 1 — Identify Personal Data

Classify:

```text
adresse IP
identifiant aléatoire stable
statistique agrégée
photo
numéro de série d'un équipement
coordonnées GPS
hash d'adresse e-mail
```

For each item, explain **in what context** it may or may not be personal.

## TP 2 — Choose a Legal Basis

For five processing activities, determine the possible basis and justify:

1. order delivery;
2. optional newsletter;
3. invoice retention;
4. anti-fraud security;
5. vital emergency processing.

## TP 3 — Legitimate Interest Test

Draft:

```text
1. intérêt poursuivi
2. nécessité
3. attentes de la personne
4. impact
5. garanties
6. droit d'opposition
7. conclusion
```

## TP 4 — Register

Build a register for a small SaaS application:

- account creation;
- billing;
- support;
- analytics;
- security.

## TP 5 — Access Request

Design the procedure:

```text
réception
 -> identité
 -> périmètre
 -> collecte interne
 -> revue droits des tiers
 -> export
 -> réponse
 -> preuve de traitement
```

## Lab 6 — Data Breach

Scenario: A bucket containing 15,000 client folders was publicly readable for six hours.

Determine:

- nature of the breach;
- affected data;
- risk;
- technical actions;
- need for notification;
- need to inform individuals;
- documentation.

## Lab 7 — DPIA

Draft an outline for a DPIA for a biometric access control system.

## Lab 8 — Transfers

For an American provider:

1. verify if it is covered by an applicable adequacy decision;
2. otherwise identify the transfer mechanism;
3. document the chain of processors and sub-processors;
4. analyze the necessary additional measures.

## Lab 9 — Cookie Banner

Analyze three interfaces:

- accept visible, reject hidden;
- accept/reject symmetric;
- no action but advertising cookies deposited immediately.

Explain the issues.

## Lab 10 — GDPR Review of an AI Feature

Feature: Automatic summarization of support tickets using an external LLM.

Produce a sheet including:

- purpose;
- data;
- legal basis;
- provider;
- transfer;
- minimization;
- retention;
- security;
- information;
- rights;
- DPIA.

## Lab 11 — Retention Periods

Build a matrix:

| Data | Active Base | Archiving | Justification | Purge |
|---|---|---|---|---|
| account | ... | ... | ... | ... |
| invoice | ... | ... | ... | ... |
| logs | ... | ... | ... | ... |

## Lab 12 — SaaS Provider Audit

Prepare a 30-point questionnaire covering:

- Article 28;
- security;
- transfers;
- retention;
- incidents;
- rights;
- processors;
- contract termination.

---

# 25. Final Project — SaaS Compliance

## Context

A fictional company operates **TaskFlow**, a project management SaaS.

TaskFlow processes:

- user accounts;
- invited collaborators;
- comments;
- attachments;
- logs;
- usage metrics;
- support tickets;
- billing;
- an AI summary feature;
- analytics and marketing cookies.

Providers:

- European cloud;
- American support;
- email service;
- external LLM;
- analytics tool.

## Deliverables

### 1. Mapping

Draw:

```text
navigateur
   |
   v
TaskFlow API ---> PostgreSQL
   |                |
   |                +--> backup
   |
   +--> e-mail
   +--> support
   +--> LLM
   +--> analytics
```

### 2. Register

Create at least the following processing activities:

- account management;
- service provision;
- security;
- billing;
- support;
- analytics;
- marketing;
- AI.

### 3. Legal Bases

Justify each purpose.

### 4. Processors

Create a sheet for each provider:

```text
rôle
localisation
sous-traitants ultérieurs
transfert
sécurité
rétention
suppression
incident
```

### 5. Retention Policy

Create the rules and their technical implementation.

### 6. Rights Management

Describe the export and erasure of a user.

### 7. DPIA

Decide whether a DPIA is required for the AI feature and document your reasoning.

### 8. Incident

Write the data breach playbook with the timeline of the first 72 hours.

### 9. Cookies

Produce a matrix of trackers and a compliant choice interface.

### 10. Final Report

Classify the gaps:

```text
critique
élevé
moyen
faible
```

and produce a remediation plan.

---

# 26. Compliance Checklist

## Governance

- [ ] controllers and processors identified;
- [ ] DPO appointed when necessary;
- [ ] internal responsibilities defined;
- [ ] register up to date;
- [ ] centralized documentation.

## Purposes and Legal Bases

- [ ] explicit purposes;
- [ ] legal basis defined for each purpose;
- [ ] legitimate interest documented when used;
- [ ] demonstrable consent when required;
- [ ] sensitive data properly handled.

## Minimization and Retention

- [ ] only necessary fields;
- [ ] retention policy;
- [ ] automatic purge;
- [ ] backups covered;
- [ ] logs covered.

## Transparency

- [ ] Article 13/14 information;
- [ ] clear language;
- [ ] policy genuinely compliant with the system;
- [ ] providers/transfers correctly described;
- [ ] purpose changes managed.

## Rights

- [ ] request channel;
- [ ] identity procedure;
- [ ] one-month follow-up period;
- [ ] access;
- [ ] correction;
- [ ] erasure;
- [ ] limitation;
- [ ] objection;
- [ ] portability where applicable;
- [ ] automated decisions processed.

## Suppliers

- [ ] Article 28 contract;
- [ ] sub-processors identified;
- [ ] security assessed;
- [ ] transfers documented;
- [ ] deletion at contract end;
- [ ] incident notification sufficiently prompt.

## Security

- [ ] access control;
- [ ] MFA where relevant;
- [ ] encryption;
- [ ] patches;
- [ ] backups/restoration;
- [ ] logs;
- [ ] access reviews;
- [ ] security testing;
- [ ] incident procedure;
- [ ] violation register.

## Risks

- [ ] need for a DPIA assessed;
- [ ] DPIA conducted when required;
- [ ] residual risks documented;
- [ ] changes re-assessed.

## Transfers

- [ ] third countries identified;
- [ ] adequacy verified;
- [ ] SCC/BCR/other mechanism if necessary;
- [ ] TIA when necessary;
- [ ] additional measures reviewed.

## Web

- [ ] trackers inventoried;
- [ ] no tracker subject to consent before choice;
- [ ] refusal as simple as acceptance;
- [ ] withdrawal accessible;
- [ ] proof of choice;
- [ ] exemptions documented.

## AI

- [ ] qualified corpus;
- [ ] personal data identified;
- [ ] purpose/legal basis;
- [ ] rights;
- [ ] memorization risks;
- [ ] supplier/transfers;
- [ ] prompt logs;
- [ ] AI Act alignment;
- [ ] need for a DPIA assessed.

---

# 27. Glossary

**DPIA (AIPD in French)**
Data Protection Impact Assessment.

**Anonymization**
Transformation aiming to render individuals unidentifiable in a sufficiently robust manner so that the data falls outside the scope of personal data.

**Supervisory Authority**
Independent public authority responsible for monitoring the application of data protection law. In France: CNIL.

**BCR**
*Binding Corporate Rules*, binding corporate rules enabling the regulation of certain international transfers within a group.

**Legal Basis**
Legal foundation authorizing processing under Article 6.

**CNIL**
National Commission on Informatics and Liberties.

**Consent**
One of the legal bases under Article 6; must meet GDPR conditions when used.

**Personal Data**
Information relating to an identified or identifiable natural person.

**DPO**
Data Protection Officer.

**DPF**
EU-US Data Privacy Framework, framework subject to an adequacy decision adopted in 2023 for certified US organizations covered.

**EEE**
European Economic Area.

**Pseudonymization**
Processing that prevents attributing data to an individual without additional information stored separately; data remains personal.

**Controller**
Entity determining the purposes and essential means of processing.

**SCCs**
Standard Contractual Clauses.

**Processor**
Entity processing data on behalf of the controller.

**TIA**
*Transfer Impact Assessment*, analysis of the legal and practical context of a transfer to a third country.

**Processing**
Any operation or set of operations performed on personal data.

---

# 28. Official References

## Texts

- Regulation (EU) 2016/679 — GDPR: <https://eur-lex.europa.eu/eli/reg/2016/679/oj/fra>
- Data Protection Act (Loi Informatique et Libertés): <https://www.cnil.fr/fr/le-cadre-national/la-loi-informatique-et-libertes>
- Regulation (EU) 2024/1689 — AI Act: <https://eur-lex.europa.eu/eli/reg/2024/1689/oj/fra>

## CNIL

- CNIL website: <https://www.cnil.fr/>
- Principles and legal bases: <https://www.cnil.fr/fr/les-bases-legales>
- Consent: <https://www.cnil.fr/fr/les-bases-legales/consentement>
- Data breaches: <https://www.cnil.fr/fr/violations-de-donnees-personnelles-les-regles-suivre>
- Data protection impact assessment (DPIA): <https://www.cnil.fr/fr/PIA-privacy-impact-assessment>
- DPIA lists: <https://www.cnil.fr/fr/listes-des-traitements-pour-lesquels-une-aipd-est-requise-ou-non>
- Retention periods: <https://www.cnil.fr/fr/passer-laction/les-durees-de-conservation-des-donnees>
- Cookies and trackers: <https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles>
- AI recommendations: <https://www.cnil.fr/fr/developpement-des-systemes-dia-les-recommandations-de-la-cnil-pour-respecter-le-rgpd>
- Sanctions: <https://www.cnil.fr/fr/les-sanctions-prononcees-par-la-cnil>

## European Data Protection Board (EDPB)

- European Data Protection Board: <https://www.edpb.europa.eu/>
- Additional measures for transfers: <https://www.edpb.europa.eu/documents/recommendation/recommendations-012020-on-measures-that-supplement-transfer-tools-to_en>

## European Commission

- Adequacy decisions: <https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en>

---

# Conclusion

The GDPR should not be treated as a series of forms to fill out after a product has been developed.

The correct approach is rather:

```text
finalité
  -> nécessité
  -> base légale
  -> minimisation
  -> architecture
  -> sécurité
  -> transparence
  -> droits
  -> conservation
  -> fournisseurs et transferts
  -> documentation
  -> contrôle continu
```

A mature organization does not merely attempt to demonstrate that it has a privacy policy. It must be able to demonstrate that **the actual system**, its data, its code, its vendors, and its processes align with what is declared.
