---
schema_version: 1
uid: 01M02JG1VNN620KFSM2DD21RA7
titre: MU Scenario 7
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- scenarios
- gestion-des-erreurs
- meetup
resume: Scenario for handling errors encountered by the converter when processing malformed Markdown.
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
uid_source: 01M02JG1VNC3FSHC5X588GQBXD
empreinte_source: 27c1bfcd9c8e723c4b6a50865aae5198
---
# **Error Handling in Conversion**

## Summary
During the conversion of a Markdown note to HTML, the conversion system (Python script) encounters either unsupported Markdown formatting or an invalid resource reference. The system must then handle the error appropriately, informing the user of the encountered error and, where possible, proceeding with a partial conversion of the note.

## Actors Involved
- **Conversion System (Python Script)**: The tool that performs the conversion of notes and manages conversion errors.

## Prerequisites
- The conversion script is installed and configured to convert Markdown notes to HTML.
- The Markdown notes to be converted are accessible to the script.

## Scenario Steps
1. The conversion script initiates the conversion process for a note specified by the user or detected by a monitoring system.
2. During conversion, the script encounters one of the following two issues:
   a. An unsupported Markdown formatting element.
   b. An invalid resource reference (such as an image or PDF document), for example, a missing file or an incorrect URL.
3. The script logs the error details and continues converting the parts of the note not affected by the error.
4. At the end of the conversion, the script generates an error report or sends a notification to the user, detailing the encountered issue and, if applicable, indicating which parts of the note were not converted.
5. The user receives information about the error and can take the necessary steps to correct the issue in the original note.

## Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant S as Système de conversion
    participant L as Log/Notification

    S->>S: Débute la conversion Markdown en HTML
    alt Erreur de formatage non supporté
        S->>L: Enregistre l'erreur de formatage
        S->>S: Continue la conversion partielle
    else Erreur de référence invalide
        S->>L: Enregistre l'erreur de référence
        S->>S: Continue la conversion partielle
    end
    S->>L: Génère un rapport d'erreur
    L->>S: Informe l'utilisateur de l'erreur
```

This diagram illustrates the process followed by the conversion system when an error is encountered during the conversion of a Markdown note to HTML. It highlights the system's ability to proactively handle errors by informing the user and proceeding with a partial conversion where possible, ensuring the user is well-informed and can take the necessary actions to address the identified issues.