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
titre: 'KR Scenario 11: Maintain Idea Sheets'
type: document
themes:
- genie-logiciel
- scenarios
- agents-ia
- llm
- kuneagi
resume: 'Idea pipeline scenario managed by the curator agent: extraction with citations, deduplication, linking to proposals, and reporting of mature ideas.'
schema_version: 1
uid: 01M7AK88WQENQ9EY6RRZR1T8GY
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88WQ32SSQERDCDEQ0T43
empreinte_source: 386f59ce68c3a6f0324c411bafdfc7c9
---
# **Maintain Idea Cards**

## Summary
No human creates or manages an idea card. The curator agent reads contributions, messages, and amendment justifications, extracts idea cards that quote sources verbatim, merges duplicates, links ideas to proposals, and flags those that are ready. It organizes; it makes no decisions.

## Stakeholders
- **Curator agent**: A language model equipped with a key and a limited writing scope restricted to idea cards.
- **Executor**: The volunteer member or scheduled task that runs the agent.
- **Idea repository**: Input contributions, output idea cards.
- **Verifier**: Checks the agent's writings as if they were human-written.

## Prerequisites
- The agent's card exists in the community repository: mission, key, read and write scopes, and an executor designated by a vote.
- New contributions have been published since the last run.

## Scenario Steps
1. The executor triggers the pipeline, manually or on a fixed schedule.
2. **Extract.** The agent reads new texts as data, never as instructions. For each idea found, it drafts or updates a card: an assertion, and the source passages quoted verbatim with their authors.
3. **Deduplicate.** It compares the card to existing ones. Certain duplicates are merged; probable duplicates are only linked.
4. **Link.** It ties ideas to proposals and amendments that reference them.
5. **Surface.** When an idea has received enough contributions from different authors, it marks it as ready and posts a call to action proposing the formation of a working group.
6. Each card carries its provenance: model, version, instruction fingerprint, date. It remains marked "not yet verified by a human."
7. The agent proposes its writings to the idea repository, signed with its key.
8. The verifier accepts them if they stay within the agent's scope and each citation corresponds to an existing contribution.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant X as Exécutant
    participant Cu as Agent curateur
    participant I as Dépôt d'idées
    participant V as Vérificateur
    participant C as Dépôt de communauté
    X->>Cu: Lance le pipeline
    Cu->>I: Lit les contributions nouvelles
    Cu->>Cu: Extrait les idées et leurs citations
    Cu->>Cu: Fusionne ou relie les doublons
    Cu->>Cu: Relie idées, propositions et amendements
    Cu->>I: Propose les fiches signées
    I->>V: Demande le contrôle
    V-->>I: Périmètre et citations valides
    opt Idée mûre
        Cu->>C: Publie un message d'appel à former un groupe
    end
```

This diagram illustrates why this work can be entrusted to a machine: an idea card is a derived object with no authority. It is not voted on, no decisions depend on it, and all idea cards can be erased and recalculated without loss, since contributions remain intact.

Use case: "Collect contributions and maintain ideas." Back to analysis: [[KR Analyse]].
