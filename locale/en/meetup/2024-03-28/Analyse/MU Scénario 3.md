---
schema_version: 1
uid: 01M02JG1VMHGZVFBATH6MAKBGD
titre: MU Scenario 3
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- scenarios
- obsidian
- ressources
- meetup
resume: Scenario for adding a resource, image, or PDF to an existing note.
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
uid_source: 01M02JG1VMJ6HFE27573WKWRK1
empreinte_source: bd2db7c7c353ec655167ce74300cb635
---
# **Adding a Resource to a Note**

## Summary
Michaël Launay enriches an existing note by adding a resource, such as an image or a PDF document. The system ensures that the resource is correctly integrated and accessible when the note is converted to HTML.

## Actors Involved
- **Michaël Launay** : The user who edits the note and adds a resource.

## Prerequisites
- Michaël has access to the Obsidian application or any other Markdown editor he uses for his notes.
- The note to which Michaël wants to add a resource already exists.
- Michaël has the resource (image, PDF, etc.) he wishes to add to the note.

## Scenario Steps
1. Michaël opens the existing note in Obsidian or in his Markdown editor.
2. He selects the location within the note where he wants to add the resource.
3. Michaël uses the appropriate Markdown syntax to integrate the resource into the note. For an image, this might be `![alt text](url/to/image.jpg)`, and for a PDF document or any other file, a standard Markdown link `[nom du fichier](url/to/file.pdf)`.
4. If necessary, Michaël uploads the resource to a location accessible via a URL (for online-published notes) or ensures the file path is correct for local use.
5. Michaël saves the changes made to the note.
6. During the conversion of the note to HTML, the conversion system detects the resource integration and ensures it is correctly incorporated and accessible in the final HTML file. This may include copying files to the correct directory or verifying that URLs are accessible.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant M as Michaël Launay
    participant E as Éditeur Markdown (Obsidian)
    participant S as Système de conversion HTML

    M->>E: Ouvre la note existante
    M->>E: Sélectionne l'emplacement dans la note
    M->>E: Intègre la ressource via Markdown
    E->>M: Sauvegarde les modifications
    M->>S: Convertit la note en HTML
    S->>S: Détecte et incorpore la ressource
    S->>M: Génère le fichier HTML avec la ressource accessible
```

This sequence diagram illustrates the process of adding a resource to a note by Michaël, using Obsidian or another Markdown editor, and how the resource is processed and made accessible in the HTML version of the note by the conversion system.