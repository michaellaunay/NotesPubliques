---
schema_version: 1
uid: 01M02JG1NY1VFGCWSCQAA8JNHA
titre: Digital Twins Norem ISO 23247
aliases:
- ISO 23247
- Digital Twin
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- jumeaux-numeriques
- normalisation
- industrie
- interoperabilite
resume: Presentation of the ISO 23247 standard, a reference framework for the interoperability of digital twins in manufacturing.
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-04-03
date_modification: 2026-04-03
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1NY7AZQRA6NH5JRADTH
empreinte_source: 6a464dc04285acff3d8ac1a92d7f059e
---
The **ISO 23247** standard, published in 2021, is the international reference text for implementing **digital twins (Digital Twins)** in the manufacturing sector.

Its purpose is not to define _how_ to code a digital twin, but to provide a **structured framework** so that all elements of a factory speak the same language.

Here is the key information, structured around its four fundamental pillars:

# 1. Objective: Interoperability

The major challenge in industry is that machines (physical world) and software (digital world) come from different vendors. ISO 23247 defines a standardized architecture so that:

- Data flows back from the field without loss.
    
- Digital simulations are synchronized in real time.
    
- Decisions made by AI or humans can be sent back to the machines.
    

# 2. Structure in 4 Parts

The standard is divided to cover the entire project lifecycle:

- **Part 1 (Principles):** Defines terms and concepts. It explains what a digital twin is in this context: a digital representation of a manufacturing element with bidirectional synchronization.
    
- **Part 2 (Architecture):** This is the blueprint of your capture. It defines the layers (User Entity, Central Entity, Collection Entity) and functional blocks (FE).
    
- **Part 3 (Representation):** It explains how to "model" objects (a machine, a robot, a worker) so they are recognized by computers in a uniform way.
    
- **Part 4 (Information Exchange):** It defines the protocols and methods for data to flow securely and smoothly between layers.
    

# 3. The Concept of "Synchronization"

This is the breakthrough compared to simple 3D models or classic simulations. According to ISO 23247, a digital twin must have:

1. **Observation:** The digital side "sees" what the physical side is doing (sensors).
    
2. **Analysis:** The digital side simulates or analyzes (Core Entity).
    
3. **Control (Closed Loop):** The digital side can act on the physical side to optimize production or prevent a failure.
    

# 4. Benefits for Industry

| **Before ISO 23247**                | **With ISO 23247**                           |
| ----------------------------------- | --------------------------------------------- |
| Closed and proprietary systems      | Open and modular systems                      |
| Data isolated in silos              | Continuous and standardized data flow           |
| Difficulty switching vendors        | Ability to interchange "blocks" (FE)          |
| Post-hoc analysis (historical)      | Real-time and predictive analysis             |

# Reference Framework for Digital Twins

![ISO 23247|130](DTFrameworkForManufacturingISO23247BenoitCombemale.png)
This image presents the reference framework for **Digital Twins (Digital Twins - DT)** in the manufacturing sector, as defined by the international standard **ISO 23247**, published in 2021.

The objective of this standard is to provide a standardized architecture so that different systems in a factory can communicate and create effective digital replicas of their physical assets.

## 1. The 4 Parts of the ISO 23247 Standard

The text on the left breaks down the standard into four pillars:

- **Part 1:** General principles and overview.
    
- **Part 2:** Reference architecture (this is the diagram seen on the right).
    
- **Part 3:** How to represent manufacturing elements digitally (machines, robots, etc.).
    
- **Part 4:** How to exchange information between the physical and digital worlds.
    

---

## 2. Architecture Breakdown (The Diagram)

The architecture is organized from bottom to top, from the physical world to the user:

### A. Observable Manufacturing Elements (The Physical World)

This is the foundation. These are the actual entities of the factory: machine tools, sensors, robotic arms, or even operators. They possess **Functional Entities (FE)** specific to the resources for extracting data.

### B. Data Collection and Device Control Entity (The Interface)

This layer bridges the physical and digital worlds:

- **Data Collection:** Retrieves, processes, and identifies data from the field.
    
- **Device Control:** Sends commands back to machines (actuation) to modify their behavior based on the twin's analysis.
    

### C. Core Entity (The Digital Twin's Brain)

This is where the system's "intelligence" resides. It is divided into three sub-entities:

- **Operation and Management:** Manages digital modeling, synchronization (to keep the digital up to date with the physical), and maintenance.
    
- **Application and Service:** Contains simulation, reporting, and predictive analysis tools.
    
- **Resource Access and Interchange:** Ensures interoperability, allowing the system to be "Plug & Play" and manage access rights.
    

### D. User Entity (The Human Interface)

This is the top layer where the user interacts with the digital twin via an interface (UI/UX) to visualize the factory's status or make decisions.

---

## 3. Cross-System Entities (Cross System Entity)

On the right, a vertical column spans all layers. It groups the essential functions for system reliability:

- **Data Translation:** Conversion of formats so everyone can understand each other.
    
- **Data Assurance:** Verification of data quality and accuracy.
    
- **Security:** Protection against cyberattacks and confidentiality of exchanges.
    

---

In this technical context and according to the **ISO 23247** standard, the abbreviation **FE** stands for:

> **Functional Entity** (in French: **Entité Fonctionnelle**)

## What is a "Functional Entity"?

A functional entity is a basic software or hardware component that performs a specific task within the digital twin's architecture.

In the diagram, you will notice that almost every block ends with "FE". Here are some examples to better understand their role:

- **Data Collecting FE:** The module specifically responsible for capturing raw data from a machine.
    
- **Simulation FE:** The module that executes simulation algorithms to predict a machine's future behavior.
    
- **Synchronization FE:** The entity that ensures the physical world and the digital replica are perfectly aligned in time.
    
- **User Interface FE:** The software component that manages the display for the human operator.
    

### Why Use This Term?

Using the term "Functional Entity" allows the standard to be **technology-agnostic**.

Whether the function is coded in Python, C++, or integrated directly into a programmable logic controller (PLC), as long as it fulfills the described function (e.g., "Actuation FE" to trigger a movement), it is considered a valid building block of the ISO framework.

It is this modular approach that enables the construction of complex systems by assembling different "building blocks" (FE) potentially from various suppliers.

# Digital Twin Capabilities Periodic Table

![Digital Twin Capabilities Periodic Table](DTCapabilitiesPeriodicTable.png)

This image presents the **"Digital Twin Capabilities Periodic Table"**, a strategic tool developed by the **Digital Twin Consortium**.

Inspired by the Mendeleev table, this table only categorizes the **features (capabilities)** a digital twin can possess. It serves as a compass for companies: instead of saying "I want a digital twin" (which is too broad), they select the "atoms" they need to build their solution.

Here is the breakdown by major color families:

---

## 1. Data Services (Blue) - The Foundation

This is the foundation of the system. These capabilities concern how the digital twin manages the raw material: data.

- **Acquisition & Ingestion:** How data is retrieved from sensors.
    
- **Streaming & Real-time Processing:** Processing information instantly.
    
- **Models & Repositories:** Storing AI models, simulations, and historical data (Temporal Data Store).
    

### 2. Integration (Orange) - Connectivity

A digital twin does not exist in isolation. This section defines how it connects to the rest of the enterprise.

- **Enterprise/OT/IT Systems:** Connection to management software (ERP), production systems, and external APIs.
    
- **Collaboration:** Sharing data across different platforms.
    

### 3. Intelligence (Purple) - The Brain

This is where we move from simple visualization to added value.

- **Analytics & Simulation:** Using physics to predict what will happen.
    
- **AI & Machine Learning:** Learning from data to detect anomalies.
    
- **Prediction & Prescriptive Recommendations:** Not only predicting a failure but suggesting how to fix it.
    

### 4. UX - User Experience (Green) - The Interface

How humans interact with the digital twin.

- **Visualization (2D/3D):** Dashboards and realistic renderings.
    
- **Augmented Reality (AR) / Virtual Reality (VR):** To allow a technician to see digital data overlaid on the physical machine.
    
- **Gamification:** Using game mechanics for training or engagement.
    

### 5. Management (Gray) - The Steering

Capabilities required to manage the system itself.

- **Device Management:** Managing the sensor fleet.
    
- **Data Governance:** Ensuring data is clean, legal, and well-managed.
    

### 6. Trustworthiness (Red) - Trust

A crucial element often overlooked, positioned at the bottom. Without it, the digital twin becomes a risk.

- **Security & Privacy:** Protection against hacking.
    
- **Safety & Reliability:** Ensuring the digital twin's decisions do not put anyone in danger.
    
- **Resilience:** The system's ability to continue functioning in case of issues.
    

---

### Why is this table useful?

1. **Define the scope:** At the start of a project, you check the necessary boxes. A digital twin for predictive maintenance would check "Prediction" and "IoT Integration," while a digital twin for training would check "Virtual Reality" and "Gamification."
    
2. **Assess maturity:** An enterprise can look at its current digital twin and see which boxes it fills, and what the next steps in its evolution are.
    
3. **Standardize language:** Similar to the ISO 23247 standard we discussed earlier, this allows all stakeholders (suppliers, engineers, clients) to use the same terms.
    

It's somewhat like a "à la carte menu" for designing a custom digital twin. Is there a "family" of capabilities (for example, Intelligence or UX) you would like to explore further?