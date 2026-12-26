---
schema_version: 1
uid: 01M02JG1VNGCEPHEVN722PYRCF
titre: MU Scenario 4
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- scenarios
- publication
- meetup
resume: Scenario for generating the complete website from the set of Markdown notes.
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
uid_source: 01M02JG1VNC5WRGD9B7WEGJPKK
empreinte_source: 654bad83198d76925677cef6e45c11bb
---
# **Full Website Generation**

## Summary
The conversion system, through a Python script, handles all available Markdown notes in Michaël Launay's workspace. It transforms them into a complete website, faithfully reflecting the organized structure of notes and folders in Obsidian, while ensuring the site is responsive and visually harmonious.

## Actors Involved
- **Conversion System (Python script)**: The tool that executes the transformation of notes into web pages.

## Prerequisites
- The conversion script is correctly installed and configured on Michaël's computer.
- All Markdown notes intended to be included in the website are accessible to the script.
- A visual style guide is defined for the website, including style rules to ensure visual consistency and responsiveness.

## Scenario Steps
1. Michaël configures the conversion script to point to the directory containing his Obsidian notes.
2. He runs the script, which then begins the website generation process.
3. The script scans the specified directory to identify all Markdown notes and the folder structure.
4. For each note found, the script:
   a. Converts the Markdown content to HTML, applying the predefined visual style guide.
   b. Preserves the internal link structure, adapting references to function within the website context.
   c. Integrates resources (images, PDFs, etc.) mentioned in the notes, ensuring their accessibility.
5. The script also generates web navigation elements, such as menus or search bars, based on the folder and note structure in Obsidian.
6. Once conversion is complete, the website is saved to a specified output directory by Michaël.
7. Michaël tests the website on various devices to ensure its responsiveness and the integrity of its structure and content.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant M as Michaël Launay
    participant S as Script Python
    M->>S: Configure le script avec le répertoire des notes
    M->>S: Lance la génération du site web
    S->>S: Scan des notes et structure des dossiers
    loop Pour chaque note Markdown
        S->>S: Convertit Markdown en HTML
        S->>S: Préserve et adapte les liens internes
        S->>S: Intègre les ressources externes
    end
    S->>S: Génère navigation web basée sur la structure
    S->>M: Sauvegarde le site web généré
    M->>M: Teste le site sur différents appareils
```

This diagram details the action flow from Michaël configuring the conversion script to the generation and testing of the complete website. It highlights the automation of the process of converting notes into an organized and aesthetically consistent website, as well as the final checks to ensure the site's quality and functionality across various devices.