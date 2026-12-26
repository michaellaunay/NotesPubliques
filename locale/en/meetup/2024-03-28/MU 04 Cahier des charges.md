---
schema_version: 1
uid: 01M02JG1VRZZ4WD841AFRB6A5C
titre: MU 04 Specification Document
type: document
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- cahier-des-charges
- markdown
- obsidian
- meetup
resume: Specification document for the case study on publishing Markdown notes.
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-23
date_modification: 2024-04-03
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VRNRTCN3RZ84CDDMPD
empreinte_source: 8c97651793fed3291c834913c975a1b8
---
# Specification Document
Michaël Launay has numerous notes written in [[Markdown]] (the same format used by ChatGPT for its responses to prompts we submit via the web) using the note-taking software [[Obsidian]].
These notes are stored in a directory on his computer called Notes.
A subset of these notes is archived in a public, free source code repository called GitHub (a tool offered by Microsoft where one can share code, as well as any type of document as long as the total size is under 2GB, using the tool [[git]]). The notes in this repository are therefore accessible via the web and can be viewed by anyone; it is among these that, in the "cours" directory, all of Michaël Launay's courses are found.
The URL is https://github.com/michaellaunay/NotesPubliques.
As can be seen, this repository is not very "glamorous," even though `GitHub` displays the notes with a minimal amount of formatting.
We therefore wish to write a Python script that converts these notes into HTML and generates a clean, "responsive" site.
Of course, the script must preserve Obsidian's native linking mechanism and handle various resource types (images, PDFs, etc.).
We also wish to have a consistent visual style.