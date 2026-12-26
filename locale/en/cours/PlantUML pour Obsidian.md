---
schema_version: 1
uid: 01M02EX5C1VS54PY0GW9DVR3EA
titre: PlantUML for Obsidian
type: procedure
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- obsidian
- modelisation
- uml
- plantuml
resume: Installation procedure for a local PlantUML server for Obsidian, including system update, Java installation, and presentation of graphical modelers generating PlantUML.
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-06-02
date_modification: 2026-08-18
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C19W7XWY5MFJVW0AEE
empreinte_source: 1d767e522d6015bf42a60f299eac737f
---
[[Obsidian]] has a module that allows visualizing diagrams written in PlantUML syntax.

There are many text-to-diagram tools, as shown in [[Outils de modélisation textuels]].

Using PlantUML to model business processes in BPMN is an interesting and fairly common approach. PlantUML is a graphical modeling language that allows creating diagrams using structured text. It is often used to generate UML diagrams, but it can also be used to represent BPMN diagrams.

Integrating PlantUML into Obsidian using the dedicated "PlantUML" module allows us to create and visualize our BPMN diagrams directly within our note-taking environment. This facilitates the documentation and communication of business processes within our organization.

It is important to note that PlantUML is not specifically designed for BPMN. While it allows representing BPMN diagrams, it lacks some advanced BPMN-specific features found in dedicated tools such as Bizagi, Signavio, or Camunda.

Here are some known feedback points on using PlantUML for BPMN:

1. **Simplicity and ease of use**: PlantUML uses a simple, text-based syntax, which makes creating BPMN diagrams easier. If you are comfortable with the syntax, you can quickly model your business processes.

2. **Integration with Obsidian**: If you use Obsidian as your primary note-taking tool, integrating PlantUML can allow you to centralize your BPMN diagrams with the rest of your documentation.

3. **Feature limitations**: PlantUML may not offer all the advanced features necessary to model certain complex aspects of BPMN. For example, specific elements such as message events or timing rules may be more difficult to represent.

4. **Graphical rendering**: The graphical rendering of BPMN diagrams in PlantUML may be more basic compared to dedicated tools. The visual quality of the diagrams may not be as high as that achieved with specialized tools.

In summary, using PlantUML to model business processes in BPMN within Obsidian can be a practical and effective solution, especially if we are looking for a text-based approach and integration with our note-taking environment. However, it is important to keep in mind the limitations and BPMN-specific features that might be missing.

# Installation
To install a PlantUML server on Ubuntu 22.04, we can follow the steps below:

## System update
Before installing the PlantUML server, it is recommended to update our Ubuntu system. Open a terminal and run the following commands:

```
sudo apt update
sudo apt upgrade
```

## Install Java

PlantUML requires Java to run. We can install OpenJDK by running the following command:

```
sudo apt install openjdk-11-jre
```

## Download the PlantUML server

To download the PlantUML server, we can use the wget tool. Run the following command to download the server JAR file:

```
wget https://sourceforge.net/projects/plantuml/files/plantuml.jar/download -O plantuml.jar
```

## Start the PlantUML server

Now that we have downloaded the PlantUML server JAR file, we can start it using the following command:

```
java -jar plantuml.jar -tsvg -p 9898
```

The `-tsvg` parameter specifies that PlantUML diagrams should be generated in SVG format. We can also use other image formats such as PNG, JPG, etc.

The `-p` or `--port` option allows specifying the port on which the PlantUML server should listen for requests. We use port 9898.

The PlantUML server must now be running on our Ubuntu machine. We can access it using the address http://localhost:9898 in our browser.

Note: If we wish to run the PlantUML server in the background, we can use the `nohup` tool as follows:

```
nohup java -jar plantuml.jar -tsvg -p 9898 > plantuml.log &
```

This will run the server in the background and redirect logs to the file `plantuml.log`.

# Graphical Modellers Generating PlantUML
There are UML and BPMN modellers that can generate diagram descriptions in PlantUML. These tools allow us to create UML and BPMN diagrams visually and intuitively, then automatically generate the corresponding PlantUML code.

Here are some examples of tools that offer this functionality:

1. **Visual Paradigm**: Visual Paradigm is a powerful UML and BPMN modelling tool that supports PlantUML code generation. We can create diagrams using Visual Paradigm's user-friendly graphical interface, then automatically generate the corresponding PlantUML code for each diagram.

2. **Astah**: Astah is another popular tool for UML modelling and creating BPMN diagrams. It also supports PlantUML code generation. We can design our diagrams in Astah and export the PlantUML code to use in our projects.

3. **Modelio**: Modelio is an open-source modelling environment that supports editing and generating PlantUML code for UML diagrams. It offers a variety of modelling features and allows PlantUML code generation for classes, use cases, sequence diagrams, and more.

These tools allow us to work visually and benefit from the advantages of UML and BPMN modelling, while automatically generating the corresponding PlantUML code. This can be useful if you prefer working in a graphical environment while using PlantUML to generate diagrams.