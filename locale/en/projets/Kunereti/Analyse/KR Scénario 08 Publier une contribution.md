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
titre: 'KR Scenario 08: Publish a Contribution'
type: document
themes:
- genie-logiciel
- scenarios
- markdown
- kuneagi
resume: 'Scenario for publishing a contribution: the member writes what they have to say without title or keywords, the draft remains in their personal copy, and the publication counts as a signature.'
schema_version: 1
uid: 01M7AK88W81CTTTFSYPYRB8E4E
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88W8WQ2CZ6TN3CQREEYS
empreinte_source: b9d78ca62caab2b6498c2f145b249560
---
# **Publish a Contribution**

## Summary
Chloé has a comment to make about movements at the cooperative. She writes it in the app, without a title or keywords, and publishes it. Until she publishes, the text only exists in her personal copy. Once published, the contribution is signed and cannot be changed.

## Actors Involved
- **Chloé** : the member contributing.
- **Mobile App** : saves the draft, signs, and sends.
- **Idea Repository** : receives the contribution.

## Prerequisites
- Chloé is a member (Scenario 3).
- Her phone has synchronized with the idea repository at least once.
- If the charter limits the number of publications per week (three in KuneAgi), Chloé has not reached that limit.

## Scenario Steps
1. Chloé taps "Contribute."
2. She indicates it is a comment, and optionally links her contribution to an ongoing call.
3. She writes her text: "I would bike if I could borrow one from the station." She can attach an image.
4. The app saves the draft as she types, in Chloé's personal copy. Chloé can close the app and continue later, even without a network.
5. Chloé taps "Publish." The app reminds her that publishing means signing, and the text cannot be modified afterward.
6. The app creates the contribution file, signs it with Chloé's key, and submits it to the idea repository.
7. The verifier checks the schema, signature, member status, and, if applicable, the weekly limit; the contribution is merged. If the charter requires moderation before publication, it is only displayed after the opinion of three randomly selected members (Scenario 41).
8. The app confirms the publication. The contribution will be read by the curator agent on its next pass (Scenario 11).

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Ch as Chloé
    participant A as Application mobile
    participant F as Copie personnelle
    participant I as Dépôt d'idées
    participant V as Vérificateur
    Ch->>A: Touche Contribuer, choisit Remarque
    loop Rédaction
        Ch->>A: Écrit son texte
        A->>F: Enregistre le brouillon
    end
    Ch->>A: Touche Publier
    A->>A: Signe la contribution
    A->>I: Propose la contribution
    I->>V: Demande le contrôle
    V-->>I: Schéma, signature et membre valides
    A->>Ch: Contribution publiée
```

This diagram illustrates the replacement of the 2017 idea creation form. Chloé does not decide whether her text is "an idea": she states what she has to say, and the categorization happens afterward, without her.

Use case: "Collect contributions and manage ideas." Back to analysis: [[KR Analyse]].
