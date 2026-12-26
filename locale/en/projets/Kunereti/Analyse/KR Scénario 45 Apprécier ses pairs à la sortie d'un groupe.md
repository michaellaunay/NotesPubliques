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
titre: 'KR Scenario 45: Appreciate Peers Upon Exiting a Group'
type: document
themes:
- genie-logiciel
- scenarios
- gouvernance
- kuneagi
resume: 'Cooperative behavior note scenario: reciprocal appreciation upon exiting a group (+1, 0, −1), gradual forgetting, replayable calculations for each individual; community option.'
schema_version: 1
uid: 01M7AQAB4QVGMWKRNRW5QF81CA
date_creation: 2026-11-13
langue: en
date_modification: 2026-11-13
metadata_verifiees: false
uid_source: 01M7AQAB4QERR45RP8RMD2BG4W
empreinte_source: 7a1dcce402ba29f7ea301c738ae8aa3b
---
# **Appreciating Peers After Leaving a Group**

## Summary
Alice leaves the group "Shared Bikes," whose work is complete. Each participant then appreciates the cooperative behavior of others: better than expected, as expected, or worse. These appreciations feed into a visible note in each person's profile, which fades over time. This is an option that the community activates or deactivates.

## Actors Involved
- **Alice**: the participant who is leaving.
- **Other participants**.
- **Applications**.
- **Community Repository**: receives the appreciations.

## Preconditions
- The charter has activated the cooperative behavior note and set its fading speed (half-life of 180 days in KuneAgi).
- A participant ceases to be part of the group, for any reason: group end, departure, or exclusion.

## Scenario Steps
1. Alice leaves the group. The applications of other participants prompt them to appreciate her, and Alice's application prompts her to appreciate all others. When the entire group dissolves, each person appreciates all others.
2. Each person assigns +1 (better than expected), 0 (as expected), or −1 (worse than expected). They appreciate only the cooperative behavior in joint work, not opinions.
3. Each appreciation is a signed file, deposited in the community repository.
4. The verifier checks that the author and the person being appreciated were both participants in the same group, and that there is only one appreciation per pair per group.
5. A member's note is a calculation that each application recomputes: the sum of their appreciations, each counting less as it ages.
6. The note and its date appear in the profile. A group controlling its composition consults this before admitting a candidate (scenario 44).
7. Two connected communities (scenario 7) may agree to read each other's appreciations.
8. A community that discontinues the note stops displaying it; the files remain in the history.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Al as Alice
    participant M as Autres participants
    participant C as Dépôt de communauté
    participant V as Vérificateur
    participant A as Applications
    Note over Al,M: Alice sort du groupe
    M->>C: Déposent leur appréciation d'Alice
    Al->>C: Dépose son appréciation de chacun
    C->>V: Demande le contrôle
    V-->>C: Même groupe, une appréciation par paire
    A->>C: Synchronisent
    A->>A: Recalculent les notes, avec l'oubli
    A-->>Al: Note affichée dans le profil
```

This diagram shows the "cooperative behavior note" requested since 2011 and clarified in 2016. It is tricky to transpose: in KuneAgi, the server hid who rated whom; here, each appreciation is signed, making it traceable. Should it be sealed, aggregated before publication, or abandoned? The question remains open, and the fading itself is merely a calculation: the files remain. The 2011 specifications noted two things, technical quality and cooperative behavior; KuneAgi kept only the latter in 2016.

Use case: "Co-writing a proposal in a working group." Return to analysis: [[KR Analyse]].
