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
titre: 'KR Scenario 09: Ask a Question and Answer It'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- kuneagi
resume: 'Community question scenario: proposed answer choices, justified responses, and free responses sorted by support.'
schema_version: 1
uid: 01M7AK88WD770QAQ4BAHEG0FZH
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88WDA7GFMNSC8CZY7SMD
empreinte_source: f4395fc87051851f10947b7e70acb461
---
# **Ask a Question and Answer It**

## Summary
Bob wants to know where to install a bike shelter. He asks the community a question and proposes three locations. Alice selects one and explains why; Chloe writes a free-form response. Free-form responses are displayed in order of support.

## Participants
- **Bob** : the question author.
- **Alice and Chloe** : the responders.
- **Kunereti Application**.
- **Idea Repository** : hosts the question and its responses.

## Prerequisites
- Bob, Alice, and Chloe are members.
- Their devices are synchronized with the idea repository.

## Scenario Steps
1. Bob taps "Contribute" and selects "Question."
2. He writes his question and proposes three response options: the courtyard, the plaza, the parking lot.
3. He publishes; the question is signed and added to the idea repository.
4. Alice opens the question, selects "the plaza," and argues her choice. Her response is a signed message citing the question.
5. Chloe does not choose any of the three options: she writes a free-form response, "under the workshop awning."
6. Other members support Chloe's response.
7. Bob's application displays the distribution of choices, arguments, and free-form responses in order of support.
8. The curator agent will read the question and responses as contributions (Scenario 11).

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant I as Dépôt d'idées
    participant Al as Alice
    participant Ch as Chloé
    B->>I: Publie la question et trois choix
    Al->>I: Synchronise, lit la question
    Al->>I: Choisit le parvis et argumente
    Ch->>I: Écrit une réponse libre
    Al->>I: Soutient la réponse de Chloé
    B->>I: Synchronise
    I-->>B: Répartition des choix, réponses classées
```

This diagram shows that the Nova-Ideo question is preserved as-is. Only its medium changes: the question and each of its responses are signed files linked by what they cite.

Use case: "Collect contributions and manage ideas." Return to analysis: [[KR Analyse]].
