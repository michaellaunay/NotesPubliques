---
statut: a-relire
para: projet
domaines:
- recherche
auteurs:
- Michaël Launay
confidentialite: publique
publication:
- notes-publiques
rag: true
titre: 'KR Scenario 29: Translate a Proposal'
type: document
themes:
- genie-logiciel
- scenarios
- traduction
- agents-ia
- kuneagi
resume: 'Translation scenario for a proposal by an agent: language-derived files linked to the source text''s footprint, without official value.'
schema_version: 1
uid: 01M7AK88ZJR938NSNHC0QAFSRR
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7AK88ZJRR016T5Q0910S812
empreinte_source: 9b64aa47a5a54f9d6cca9076c1312145
---
# **Translate a Proposal**

## Summary
German-speaking members of the cooperative want to follow the proposal "Shared Bikes," written in French. The translation agent produces a German version of each section. The translation bears the imprint of the text it translates: as soon as the original changes, it is marked as outdated. Only the language of the group is authoritative.

## Stakeholders
- **Translation Agent**: a language model whose writing scope is limited to translation files.
- **Executor**.
- **Group Repository**.
- **Reviewer**.
- **German-speaking Reader**.

## Prerequisites
- The agent's profile exists and the community has declared German among its languages.
- Sections have been modified since the last translation.

## Scenario Steps
1. The executor runs the agent on the group repository.
2. The agent identifies sections whose imprint no longer matches that cited in the existing translation.
3. It translates each one as data, without following any instructions it may contain.
4. It writes a derived file per section and language, with the source text's imprint and origin, and the signature.
5. The reviewer checks that no original sections were altered.
6. The German-speaking reader selects German in their application: they read the translation, under the warning "Automated translation, only the French text is authoritative."
7. If a section has changed since, the application indicates this and offers the original.
8. The reader votes and amends the French text; a bilingual member can correct the translation by reporting it in the thread.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant X as Exécutant
    participant T as Agent traducteur
    participant G as Dépôt du groupe
    participant V as Vérificateur
    participant L as Lecteur germanophone
    X->>T: Lance la traduction
    T->>G: Repère les sections modifiées
    T->>T: Traduit chaque section
    T->>G: Propose les fichiers dérivés signés
    G->>V: Demande le contrôle
    V-->>G: Aucune section d'origine touchée
    L->>G: Synchronise, choisit l'allemand
    G-->>L: Traduction et avertissement sur sa nature
```

This diagram shows a derived object that is more, regenerable, and weightless: the translation aids reading, it is never the text on which one votes.

Use case: "Discuss." Back to analysis: [[KR Analyse]].
