---
schema_version: 1
uid: 01M02JG1VNVBTJRYWZNXH054R1
titre: MU Scenario 5
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- scenarios
- navigation-web
- meetup
resume: Consultation scenario for a note converted to HTML on the generated site.
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-25
date_modification: 2026-08-18
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VN23ZT9CZB9DC8VY37
empreinte_source: 8105fd9a5697b185f0e1980205532bc3
---
# Title
**Viewing a Note Converted to HTML**

# Summary
An user navigates the website generated from Markdown notes converted to HTML. They explore the different notes, using internal links to move from one note to another, thereby discovering the interconnected content.

# Actors Involved
- **Website User (Visitor)**: The person navigating the website and viewing the notes.

# Prerequisites
- The website generated from Markdown notes is hosted and accessible online.
- The notes have been converted to HTML and organized according to the original Obsidian structure.
- Internal links between notes have been correctly transformed and are functional in the HTML context.

# Scenario Steps
1. The user accesses the URL of the generated website.
2. The website's homepage is displayed, showing an overview of available notes or a navigation structure based on Obsidian folders.
3. The user selects a note to view, which opens in their browser.
4. While reading the note, the user spots links to other notes or resources and decides to click on one.
5. The browser loads the linked note or resource.
6. The user continues navigating between notes using internal links, exploring the site's content.
7. At any time, the user can return to the homepage to choose another content branch to explore.

# Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant U as Utilisateur du site web
    participant W as Site Web généré
    U->>W: Accède à l'URL du site
    W->>U: Affiche la page d'accueil
    loop Navigation dans les notes
        U->>W: Sélectionne et ouvre une note
        W->>U: Affiche la note HTML
        U->>W: Clique sur un lien interne
        W->>U: Charge la note/ressource liée
    end
    U->>W: Retourne à la page d'accueil (optionnel)
```

This sequence diagram illustrates the interaction flow between a user and the generated website, highlighting how the user navigates between different HTML-converted notes and uses internal links to explore linked content.