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
titre: 'KR Scenario 38: Leave the Community'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- securite
- kuneagi
resume: 'Resignation scenario: deferred confirmation, key revocation, exit from groups, token return, quarantine before any new application, and erasure limits.'
schema_version: 1
uid: 01M7AQA2EGETW8KAMHCATF68R9
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQA2EG2CN8HNK0V5Q79GD6
empreinte_source: 35fecc7242908faa37c5d81347ecb7ae
---
# **Leaving the Community**

## Summary
Bob leaves the Linden Cooperative. He confirms his resignation after a reflection period; his key is revoked, he is removed from his groups, and his tokens are withdrawn. What he has written remains attributed to his pseudonym: a signed and copied history cannot be erased. A quarantine period prevents him from immediately returning under a fresh identity.

## Actors Involved
- **Bob**: the member resigning.
- **Mobile application**.
- **Community repository** and **Bob's group repositories**.
- **Authority**: merges the resignation.

## Prerequisites
- Bob is a member.
- The charter specifies the confirmation period (two days in KuneAgi) and the quarantine duration (six months in KuneAgi, as specified since 2011).
- Bob was informed at admission that his publications could not be deleted.

## Scenario Steps
1. Bob selects "Leave the Community." The application reminds him of what will happen and what cannot be undone.
2. It submits a signed resignation request. Bob has the confirmation period to change his mind; without confirmation, the request is canceled.
3. Bob confirms. His profile transitions to the `resigned` state, and his key is revoked, with the date.
4. He is removed from his work groups; the first person on each waitlist takes his place (scenario 15).
5. His tokens are withdrawn. Closed election ballots remain counted; open election ballots are discarded.
6. His contributions, messages, and amendments remain in the history, attributed to his pseudonym, which applications now display as "former member."
7. His profile retains the quarantine end date: before this date, a candidacy from the same person is rejected by verifying members. The quarantine prevents a member poorly regarded by peers from immediately returning with a clean reputation (scenario 45).
8. Bob uninstalls the application; his private keys disappear with it.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Bob
    participant A as Application mobile
    participant C as Dépôt de communauté
    participant G as Dépôts des groupes
    participant U as Autorité
    B->>A: Demande à quitter la communauté
    A->>C: Dépose la demande signée
    Note over C: Délai de confirmation
    B->>A: Confirme
    U->>C: Fusionne, fiche à resigned, clé révoquée
    C->>C: Retire les jetons de Bob
    C-->>G: Bob sort de ses groupes
    G->>G: Promeut les listes d'attente
    C-->>B: Démission enregistrée, quarantaine ouverte
```

This diagram illustrates KuneAgi's two-step resignation process, transposed. It highlights the most serious challenge the project faces regarding the right to erasure: KuneAgi reassigned content to "Anonymous" and erased identity after the quarantine; Kunereti can only break the link between the pseudonym and the person, since it stores no identity. Designing a way to enforce the quarantine without an identity registry remains to be conceived.

Use case: "Keeping the Community Alive." Back to analysis: [[KR Analyse]].
