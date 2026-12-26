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
titre: 'KR Scenario 39: Manage Your Profile'
type: document
themes:
- genie-logiciel
- scenarios
- metadonnees
- kuneagi
resume: 'Profile management scenario: what other members see (pseudonym, presentation, avatar, languages, roles), what remains on the device, and the voluntary removal of the pseudonym.'
schema_version: 1
uid: 01M7AQA2EPNEP0P1DPYKY5PBRV
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQA2EP8TJSD9TF8NF7XX63
empreinte_source: 0c16a635b0053bf186bb39640dbf7bc2
---
# **Manage Your Profile**

## Summary
Chloé completes her profile. Other members only see what her profile card displays: her username, a bio, an avatar, her languages, roles, and groups. Her interests and settings remain on her phone. She can choose to reveal her real name, for example, to apply for a committee.

## Actors Involved
- **Chloé** : the member.
- **Mobile application**.
- **Community repository** : holds the member profile.

## Prerequisites
- Chloé is a member.
- Her username, chosen at application, is final.

## Scenario Steps
1. Chloé opens "My Profile."
2. The application distinguishes three sections: what everyone sees, what stays on the device, and what cannot be changed (the username).
3. Chloé writes her bio (experience, skills) and selects an avatar.
4. She selects one to three interaction languages, in order of preference; the application will use these to offer translations (scenario 29).
5. She saves: the application signs the new version of her profile and proposes it to the community repository.
6. She configures her interests and subscriptions (scenario 42); none of this leaves her phone.
7. Chloé decides to apply for the steering committee: she chooses to publish her real name in her profile. The application warns her that this choice cannot be erased from the history.
8. Other members see the updated profile at their next synchronization, with their roles and groups, read from the repositories.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant A as Application mobile
    participant C as Dépôt de communauté
    participant M as Autres membres
    Ch->>A: Ouvre son profil
    A->>Ch: Affiche ce qui est public, local, définitif
    Ch->>A: Saisit présentation, avatar, langues
    A->>A: Signe la fiche
    A->>C: Propose la fiche mise à jour
    Ch->>A: Règle ses centres d'intérêt (restent locaux)
    M->>C: Synchronisent
    C-->>M: Profil public de Chloé
```

This diagram shows that pseudonymy is the rule, as in KuneAgi since 2017, and its lifting is a voluntary act. There is no email address to hide: the community does not know any.

Use case: "Keep the community alive." Back to analysis: [[KR Analyse]].
