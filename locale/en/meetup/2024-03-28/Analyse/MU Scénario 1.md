---
schema_version: 1
uid: 01M02JG1VMQSSEC013334J85V0
titre: MU Scenario 1
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- scenarios
- obsidian
- markdown
- meetup
resume: 'Scenario for creating a Markdown note in Obsidian: actors, prerequisites, and workflow.'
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
uid_source: 01M02JG1VM3KT7RC0A4JARRXYN
empreinte_source: 46d315529b19d6231f884c85dba749d1
---
# **Creating a Markdown Note in Obsidian**

## Summary
Michaël Launay uses Obsidian to create a new note in Markdown format. He incorporates text, links to other notes, and references to external resources such as images or PDF documents.

## Actors Involved
- **Michaël Launay** : The user who creates and edits the note.

## Prerequisites
- Michaël has installed Obsidian on his computer.
- Michaël has the necessary permissions to create and edit notes in Obsidian.

## Scenario Steps
1. Michaël opens the Obsidian application on his computer.
2. He navigates to the folder where he wants to create the new note.
3. Michaël clicks the "Create a new note" option.
4. He enters the title of the new note.
5. Michaël begins typing the note content using Markdown syntax. This may include:
   - Formatted text (headings, lists, italics, bold, etc.).
   - Internal links to other notes in Obsidian.
   - External links to websites or resources.
   - References to images, PDF documents, or other files stored locally or online.
6. As he types, Obsidian displays a real-time preview of the note with Markdown formatting applied.
7. Michaël saves the note once he has finished writing it.
8. The new note is now created and stored in the specified folder, ready to be viewed or edited later.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant M as Michaël Launay
    participant O as Obsidian
    M->>O: Ouvre Obsidian
    M->>O: Navigue vers le dossier cible
    M->>O: Sélectionne "Créer une nouvelle note"
    O->>M: Affiche l'éditeur de note
    M->>O: Saisit le titre et le contenu en Markdown
    loop Édition de la note
        M->>O: Ajoute/édite le contenu (texte, liens, références)
        O->>M: Affiche aperçu en temps réel
    end
    M->>O: Sauvegarde la note
    O->>M: Confirme la création de la note
```

This sequence diagram illustrates the interaction flow between Michaël Launay (the actor) and the Obsidian application (the system) when creating a new Markdown note. It details the steps Michaël must follow to create his note, from opening the application to saving the note with the desired content.