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
titre: 'KR Scenario 01: Founding a Community'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- git
- kuneagi
resume: 'Kunereti community foundation scenario: community repository, root key, charter, mirrors, and invitation QR code.'
schema_version: 1
uid: 01M7AK88V6H68WN6MPDWPD74K7
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88V624B0NX0479PT4V1R
empreinte_source: 24f9a8eace04ff2852340d83d5232003
---
# **Founding a Community**

## Summary
Driss founds the Tilleuls Cooperative community. He creates the community repository, deposits the charter and basic processes, generates the root key, publishes the repository on two forges, and obtains the QR code that will allow others to join the community.

## Stakeholders
- **Driss** : the founder, first authority of the community.
- **Kunereti Application** (command line or workstation) : creates files, keys, and signatures.
- **Forges** : the two Git hosting platforms where the repository is published.

## Prerequisites
- Driss has installed Kunereti on his workstation.
- He has accounts on two distinct Git forges.
- The cooperative has finalized the text of its charter and its encrypted rules (group sizes, iteration duration, quorums, number of tokens).

## Scenario Steps
1. Driss initiates the creation of a community and enters its name, language, and short identifier (`tilleuls`).
2. The application generates the community's root key and Driss's personal key pair (signature and encryption).
3. It creates the `tilleuls--community` repository with its notice `_Community.md`, the directories `members/`, `authorities/`, `groups/`, `ballots/`, `supports/`, `messages/`, `workflows/`, and `agents/`, the schema, and the manifest of verification scripts.
4. Driss pastes the charter and sets the encrypted rules: twelve participants per group, five groups per member, seven tokens, majority judgment requiring seven mentions.
5. The application copies the basic process definitions, creates Driss's member profile, lists him as an authority, and signs the notice with the root key.
6. It similarly creates the ideas repository `tilleuls--ideas`, listed in the notice.
7. Driss publishes both repositories on the two forges; the application activates the pinned verifier, hosted outside the repositories.
8. The application displays the QR code: the community repository address and the root key fingerprint. Driss prints and distributes it.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant D as Driss
    participant A as Application Kunereti
    participant C as Dépôt de communauté
    participant F as Forges
    D->>A: Crée la communauté (nom, langue, identifiant)
    A->>A: Génère la clé racine et les clés de Driss
    A->>C: Crée la notice, les dossiers, le schéma
    D->>A: Saisit la charte et les règles chiffrées
    A->>C: Copie les processus de base
    A->>C: Crée la fiche de Driss, l'inscrit comme autorité
    A->>C: Signe la notice avec la clé racine
    D->>F: Publie les dépôts sur deux forges
    A->>F: Active le vérificateur épinglé
    A->>D: Affiche le QR code (adresse et empreinte)
```

This diagram shows that a community is nothing more than a signed repository and its QR code. Driss is the first clerk, not the owner of decisions: once other members join, authorities will be designated by vote (scenario 6).

Use case: "Maintaining the Community." Back to analysis: [[KR Analyse]].
