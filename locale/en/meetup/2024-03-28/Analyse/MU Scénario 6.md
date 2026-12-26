---
schema_version: 1
uid: 01M02JG1VNVR6ASRNWCJH2YVDN
titre: MU Scenario 6
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- scenarios
- obsidian
- regeneration
- meetup
resume: Scenario for updating a note in Obsidian and automatic regeneration of the site.
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-25
date_modification: 2024-04-03
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VNCX9E3G0PFTB71GZ7
empreinte_source: 43952e94c3d22a3be2a0d9e6458d2fc4
---
# **Updating a Note in Obsidian and Regenerating the Website**

## Summary
Michaël Launay updates an existing note in Obsidian. Following this modification, the system automatically detects the change and regenerates the HTML version of the modified note, as well as updates any parts of the website potentially affected by this modification.

## Actors Involved
- **Michaël Launay** : The user who updates the note.
- **Conversion System (Python script)** : The tool that detects the update and regenerates the website.

## Prerequisites
- Michaël has installed and configured Obsidian for managing his notes.
- The conversion script is set up to monitor changes to notes in Obsidian and regenerate the website accordingly.
- Obsidian notes are stored in a way that allows the conversion script to access them.

## Scenario Steps
1. Michaël opens an existing note in Obsidian that he wishes to update.
2. He makes the necessary modifications to the note, such as text, internal links, or adding resources.
3. Michaël saves the changes made to the note.
4. The conversion system (Python script) automatically detects the note update through a file monitoring mechanism or an action triggered by Michaël.
5. The script converts the modified note back to HTML, applying the predefined design guidelines while preserving features like internal links.
6. The system checks whether other parts of the website are affected by the note update (e.g., if links to this note exist in other notes) and updates those elements accordingly.
7. Once regeneration is complete, the website is updated on the web server to reflect the changes.
8. Michaël receives a notification or manually verifies that the update was successful and the website is up to date.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant M as Michaël Launay
    participant O as Obsidian
    participant S as Système de conversion
    participant W as Serveur Web

    M->>O: Met à jour la note
    O->>M: Sauvegarde les modifications
    M->>S: (Déclenche la conversion, optionnel)
    S->>S: Détecte la modification
    S->>S: Convertit la note en HTML
    loop Vérification des liens affectés
        S->>S: Met à jour les éléments liés
    end
    S->>W: Met à jour le site web
    W->>M: Notifie la mise à jour réussie
```

This sequence diagram illustrates the process of updating a note in Obsidian by Michaël Launay, the detection of this update by the conversion system, the regeneration of the HTML content, and the final update of the hosted website. It also demonstrates the interaction between the user, the Obsidian application, the conversion system, and the web server to ensure the website remains synchronized with the latest changes made to the notes.