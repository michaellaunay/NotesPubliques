---
schema_version: 1
uid: 01M02JG1VMAD9Y0HPKG3CWZ56B
titre: MU Scenario 2
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- scenarios
- markdown
- html
- meetup
resume: Scenario for converting Markdown notes to HTML using a Python script.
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
uid_source: 01M02JG1VM2VYJRVYP652E7W8A
empreinte_source: 2c839b621bd518156a8f85feb75fd6ad
---
# **Markdown Notes to HTML Conversion**

## Summary
A Python script reads one or more Markdown notes specified by the user, Michaël Launay, and converts them into HTML files. This conversion adheres to a predefined visual style and preserves internal and external links contained within the notes.

## Actors Involved
- **Conversion System (Python script)**: The automated tool that performs the file conversion.

## Prerequisites
- The Python conversion script is installed and configured on Michaël's computer.
- The Markdown notes to be converted are accessible to the script.
- A predefined visual style for converting notes to HTML is available.

## Scenario Steps
1. Michaël specifies the Markdown notes he wishes to convert to HTML, either by selecting individual files or by indicating a directory containing multiple notes.
2. The Python conversion script is executed with the parameters specified by Michaël.
3. For each specified Markdown note:
   a. The script reads the content of the Markdown file.
   b. It analyzes the content to identify Markdown syntax elements (such as headings, lists, links, images, etc.).
   c. The script converts these elements into their corresponding HTML equivalents, following the predefined visual style.
   d. Internal and external links are preserved and correctly transformed to function within a web page context.
   e. External resources (such as images or PDF documents) referenced in the note are appropriately included in the final HTML file.
4. Once conversion is complete for a note, the script saves the generated HTML file to a directory specified by Michaël.
5. Michaël receives a notification (or manually checks) that the conversion is complete and reviews the HTML files to ensure they meet his expectations.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant U as Utilisateur (Michaël)
    participant S as Script Python
    U->>S: Spécifie notes Markdown et lance la conversion
    loop Pour chaque note Markdown
        S->>S: Lit le contenu Markdown
        S->>S: Convertit Markdown en HTML (selon charte graphique)
        S->>S: Préserve et convertit les liens
        S->>S: Inclut ressources externes
        S->>U: Sauvegarde le fichier HTML généré
    end
    U->>S: Vérifie les fichiers HTML
```

This diagram illustrates the process of converting Markdown notes to HTML by the Python script, from the moment the user specifies the files to convert until the verification of the generated HTML files. It highlights the automated conversion logic, including the preservation of links and the inclusion of external resources, while adhering to a predefined visual style.