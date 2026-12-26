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
titre: 'KR Scenario 20: Tabulate the Ballots and Produce the New Version'
type: document
themes:
- genie-logiciel
- scenarios
- democratie
- cryptographie
- kuneagi
resume: 'Closing and tabulation scenario: fixed list of ballots, deterministic calculation replayable by each person, co-signed result, merge of retained amendments.'
schema_version: 1
uid: 01M7AK88Y3SDJB2M39957Y94SZ
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AK88Y3ZXSH5VM2559P6BY2
empreinte_source: e925927ec28f54a0ea137521891184dc
---
# **Tally the Vote and Produce the New Version**

## Summary
The vote has closed. The list of received ballots is fixed, and the tally is calculated: the version retained is the one with the best median mark. Each participant can recalculate the tally on their phone, and the result is only valid if co-signed by several of them. The accepted amendments are then applied, producing the new version.

## Actors Involved
- **Participants**: they re-run the tally and co-sign it.
- **Group Authority**: signs the closure and executes the merge.
- **Group Repository**.
- **Verifier**: also re-runs the calculation.

## Prerequisites
- The vote is open and its closing date has been reached.
- The quorum set by the charter has been met; otherwise, the vote is void and the original text is retained.

## Scenario Steps
1. At the deadline, the closure is signed: it fixes the hash of the list of received ballots. A ballot missing from this list is rejected, regardless of the date it bears.
2. The tally script discards ballots outside the electorate or improperly signed.
3. It calculates the median mark for each version; in case of a tie, it applies the tiebreaker rule of the majority judgment.
4. It writes the result in the vote definition.
5. Several participants' applications re-run the calculation. If they find the same result, their owners co-sign it.
6. Once the required number of co-signatures is reached, the `accepted` transition of the winning amendment becomes valid; the others move to `rejected`.
7. The verifier re-runs the tally, then the authority merges the accepted amendment: sections and their hashes are updated.
8. If the original text has changed since submission, the author must first update and re-sign their amendment.
9. The new version is displayed: each change links to the amendment and the vote that produced it.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant U as Autorité du groupe
    participant G as Dépôt du groupe
    participant M as Participants
    participant V as Vérificateur
    U->>G: Signe la clôture (bulletins figés)
    G->>G: Dépouille (mentions médianes, départage)
    M->>G: Synchronisent
    M->>M: Rejouent le dépouillement
    M->>G: Co-signent le résultat
    G->>V: Demande le contrôle de la transition
    V->>V: Rejoue le dépouillement
    V-->>G: Transition accepted légale
    U->>G: Fusionne l'amendement retenu
    G-->>M: Nouvelle version de la proposition
```

This diagram illustrates what has changed since 2017: not the vote itself, but its verification. There is no longer a need to trust the software that "calculates the median"; no one needs to be trusted, since everyone can recount.

Use case: "Co-writing a proposal in a working group." Back to analysis: [[KR Analyse]].
