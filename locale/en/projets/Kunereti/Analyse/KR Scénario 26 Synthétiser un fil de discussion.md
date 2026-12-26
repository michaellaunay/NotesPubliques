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
titre: 'KR Scenario 26: Summarize a Discussion Thread'
type: document
themes:
- genie-logiciel
- scenarios
- agents-ia
- llm
- kuneagi
resume: 'Summarization scenario by an agent: current positions and points not covered by an amendment, without a voting recommendation.'
schema_version: 1
uid: 01M7AK88Z3Q4VHFDAWR9V90SEY
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-20
metadata_verifiees: false
uid_source: 01M7AK88Z35DWBPCRAYKAM1GXP
empreinte_source: efe6e230c9918549a591ac425995fc29
---
# **Synthesize a Discussion Thread**

## Summary
The thread on funding exceeds sixty messages. The synthesizer agent drafts a summary: the positions present, who holds them, and what no amendment covers yet. The synthesis is always displayed as written by a machine. It does not arbitrate or recommend any vote.

## Stakeholders
- **Synthesizer Agent**: A language model whose writing scope is limited to summaries.
- **Executor**: Runs the agent.
- **Group Repository**.
- **Verifier**.
- **Participants**: Readers of the summary.

## Prerequisites
- The agent's profile exists in the community repository.
- The thread has exceeded the group's set message threshold, or an iteration concludes.

## Scenario Steps
1. The executor runs the agent on the group repository.
2. The agent reads the thread messages and the iteration's amendments as data.
3. It identifies positions and links each to the messages supporting them.
4. It notes unanswered objections and points not addressed by any amendment.
5. It drafts the summary, including message references and its origin (model, version, date), and signs it with its key.
6. It proposes the summary to the summary repository; the verifier checks that it has not been written elsewhere.
7. The application displays the summary at the top of the thread, under the warning "Synthesis written by a machine."
8. A participant who finds it inaccurate mentions it in the thread; the agent will take this into account on its next pass.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant X as Exécutant
    participant S as Agent synthétiseur
    participant G as Dépôt du groupe
    participant V as Vérificateur
    participant M as Participants
    X->>S: Lance la synthèse du fil
    S->>G: Lit les messages et les amendements
    S->>S: Dégage les positions, relève les manques
    S->>G: Propose la synthèse signée
    G->>V: Demande le contrôle
    V-->>G: Écriture dans le périmètre de l'agent
    M->>G: Synchronisent
    G-->>M: Synthèse marquée comme écrite par une machine
```

This diagram illustrates the boundary imposed on agents: they summarize, they do not arbitrate. Without a language model, the group loses the summaries, not the deliberation.

Use case: "Discuss." Back to analysis: [[KR Analyse]].
