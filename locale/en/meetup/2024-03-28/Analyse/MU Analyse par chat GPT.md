---
schema_version: 1
uid: 01M02JG1VKRSF47EJQ2FF33GNP
titre: MU Analysis by ChatGPT
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- genie-logiciel
- intelligence-artificielle
- analyse
- 2tup
- meetup
resume: Transcription of the analysis phase conducted jointly with ChatGPT according to the 2TUP method, from the generation of the business glossary to the scenarios.
niveau: intermediaire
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
uid_source: 01M02JG1VKJ68SHDR0Q45VFP70
empreinte_source: 7ea8467cb6c9b20d3765583577f57805
---
# General Note
The analysis must be conducted jointly by humans and AI, with the ideal approach being to select a method and then implement it using ChatGPT. It is crucial to verify the generated results and correct any hallucinations or context loss, which typically occur every 7 or 8 prompts.

We have chosen here the 2TUP (2 Track Unified Process) method, which is an object-oriented approach. The analysis phase in this method relies on creating use cases, which, in summary, involves illustrating the user manual by describing usage scenarios.

Typically, in this method, the first part concerns **[elicitation](https://hal.inria.fr/inria-00098954/)**, which aims to clarify the requirement. Indeed, clients often initially express a desire rather than a clearly defined need (see [Software Architecture]).

The first step is to identify actors, actions, resources, data, concepts, and ideas. Then, a business glossary is developed, followed by usage scenarios that are grouped into use cases.

We will examine how to integrate AI into these tasks.
# Transcription of the analysis conducted with ChatGPT
## Generation of the Business Glossary

**Me**
Take the role of a Python developer on Ubuntu 24.02. We will develop a small application that satisfies the following requirements:

```md
# Cahier des charges Michaël Launay possède de nombreuses notes écrites en [[Markdown]] (le même format utilisé par ChatGPT pour ses réponses aux prompts que nous lui soumettons via le web) avec le logiciel de prise de notes [[Obsidian]]. Ces notes sont dans un répertoire sur son ordinateur appelé Notes. Un sous-ensemble des notes de ce répertoire est archivé dans un dépôt de code source public et gratuit appelé GitHub (un outil proposé par Microsoft où l'on peut partager son code, mais aussi tout type de documents tant que l'ensemble fait moins de 2Go, cela avec l'outil [[git]]). Les notes de ce dépôt sont donc accessibles depuis le web et peuvent être consultées par tous, c'est d'ailleurs parmi elles, dans le répertoire "cours", que se trouvent tous les cours de Michaël Launay. L'URL est https://github.com/michaellaunay/NotesPubliques. Comme on peut le voir, ce dépôt n'est pas très "glamour", même si `GitHub` affiche les notes avec un minimum de mise en forme. Nous souhaitons donc écrire un script Python qui permet de convertir ces notes en HTML et génère un site propre, "responsive". Bien sûr, le script doit garder le mécanisme de liens propre à Obsidian, et gérer les différents types de ressources (image, PDF, etc.). Nous souhaitons aussi avoir une charte graphique cohérente.
```

For this, we will first analyze the requirements by creating a business glossary.

**Chat GPT**
To develop an application meeting these requirements on Ubuntu 24.02, we must first understand and clearly define the key terms and concepts mentioned. Here is a business glossary to help you get started:

### Business Glossary

- **Markdown**: A lightweight markup language used to format plain text documents. Markdown allows writing in a simple text format that can be converted to HTML and other formats. It is commonly used for writing README files, software documentation, and messages in online forums.

- **Obsidian**: A note-taking and knowledge management application that uses Markdown for notes. Obsidian allows creating links between notes, simulating an interconnected knowledge base.

- **GitHub**: A source code hosting platform that uses Git, a distributed version control system. GitHub enables developers to store, manage, and track changes to their source code. It also supports documentation and other file types, making it possible to share complete public or private projects.

- **Git**: An open-source version control system used to track changes in programming files. Git helps development teams coordinate their work and manage versions of their source code.

- **HTML**: A markup language used to create web pages. HTML defines the structure and layout of web pages using various tags and attributes.

- **Responsive Site**: A website designed to provide a good viewing experience across a wide range of devices, including desktop computers, tablets, and smartphones. This involves using flexible web design techniques to ensure content automatically adapts to the screen size of the device.

- **Obsidian-specific links**: References or links between notes within the Obsidian application that allow easy navigation from one note to another, forming an interconnected knowledge network.

- **Resources (images, PDFs, etc.)**: Files other than Markdown text files that can be included in notes. These resources may include images, PDF documents, audio or video files, etc.

- **Visual identity guide** : Set of guidelines defining the visual appearance and style of a website or application. This includes the color palette, typography, layout elements, and other visual design components.

With this glossary in hand, we have a solid foundation to begin designing and developing the Python script that will transform Michaël Launay's notes into a clean, responsive website while respecting the specific requirements mentioned in the specification document.

## Generation of concrete scenario list

**Me**
Give me the list of concrete scenarios in the sense of method 2TUP (UML) that we could write based on this scenario.

**Chat GPT**
The 2TUP method (Two-Track Unified Process) emphasizes an iterative and incremental approach to software development, where analysis and design proceed in parallel, allowing for adjustments based on feedback and project evolution. Concrete scenarios, often formalized through UML (Unified Modeling Language) use case diagrams, represent typical interactions between users (actors) and the system to achieve a specific goal. Based on the given specification document, here are several concrete scenarios that could be considered:

### 1. **Creating a Markdown note in Obsidian**
- **Actor** : Michaël Launay
- **Scenario** : Michaël creates a new note using the Markdown format in Obsidian. He can include formatted text, links to other notes, and references to external resources (images, PDFs, etc.).

### 2. **Conversion of Markdown notes to HTML**
- **Actor** : Conversion system (Python script)
- **Scenario** : The script reads a specified Markdown note and converts it into an HTML file adhering to a predefined visual identity guide, while preserving internal and external links.

### 3. **Adding a resource to a note**
- **Actor** : Michaël Launay
- **Scenario** : Michaël adds a resource (e.g., an image or PDF document) to a note. The system must ensure that this resource is accessible in the HTML version of the note.

### 4. **Generating the complete website**
- **Actor** : Conversion system (Python script)
- **Scenario** : From the available Markdown notes, the script generates a complete website organized according to Obsidian's note and folder structure, producing a responsive and aesthetically consistent result.

### 5. **Viewing a converted note in HTML**
- **Actor** : Website user (visitor)
- **Scenario** : A user navigates the generated site, views different notes converted to HTML, and follows links between them to explore related content.

### 6. **Updating a note in Obsidian and regenerating the website**
- **Actor** : Michaël Launay
- **Scenario** : Michaël updates the content of a note in Obsidian. The system detects this update and automatically regenerates the HTML version of the note and all affected parts of the website.

### 7. **Handling conversion errors**
- **Actor** : Conversion system (Python script)
- **Scenario** : During note conversion, the system encounters unsupported Markdown formatting or invalid resource references. It must handle the error by informing the user and, if possible, proceeding with a partial conversion.

These scenarios cover a range of typical interactions between users and the system, reflecting the essential steps required to transform Michaël's Markdown notes into an attractive and functional website. They will serve as the basis for modeling use cases in UML, guiding the development and testing phases of the project.