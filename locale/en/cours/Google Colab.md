---
schema_version: 1
uid: 01M02EX5B1GW76J7PWV9XBAR74
titre: Google Colab
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- data-science
- notebooks
- google-colab
- intelligence-artificielle
- vie-privee
resume: Overview of Google Colab covering hosted Jupyter notebooks, GPUs and TPUs, integration with Google Cloud Platform, Gemini and the Data Science Agent, the compute unit model, privacy policies, and alternatives.
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-09-25
date_modification: 2026-12-19
date_verification: 2026-08-28
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B11G3TP4FA19D6J9JJ
empreinte_source: d0e54f29b2fcc13eaa2ddbde39fb0387
---
**Google Colab** (or Google Collaboratory) is an interactive development environment based on Jupyter Notebook, hosted by Google. It allows you to write and run Python code directly in the cloud, without requiring any local installation. Colab is primarily designed for **data science**, **machine learning**, and other artificial intelligence applications, and is particularly appreciated for its simplicity and free access to GPU and TPU computing resources.

Here is an overview of the main features of Google Colab:

### 1. **Jupyter Notebook in the cloud**
Google Colab uses the **Jupyter Notebook** interface, a widely used tool for writing and running Python code in interactive cells. This enables users to:

- **Combine text, images, code, and graphs** in a single document.
- **Run individual cells** separately, making experimentation and immediate visualization of results straightforward.
- **Easily share notebooks**, as Colab notebooks are saved to **Google Drive**.

### 2. **Access to hardware resources (GPU/TPU)**
One of the major advantages of Google Colab is the ability to access advanced hardware resources, particularly **GPU** (Graphics Processing Units) and **TPU** (Tensor Processing Units). These resources are especially useful for:

- **Training machine learning models**: GPUs and TPUs accelerate computations, particularly for large-scale matrix operations used in training neural networks.
- **Intensive computations**: Google Colab provides access to virtual machines (VMs) with GPU capabilities, which is ideal for resource-heavy tasks such as computer vision, natural language processing, or AI.

### 3. **Ready-to-use development environment**
Colab comes with a wide range of pre-installed Python libraries, ready to use. For example, popular libraries like **TensorFlow**, **Keras**, **NumPy**, **Pandas**, **Matplotlib**, **Scikit-learn**, and many others are already available, eliminating the need for manual installation.

Users can also install additional libraries using **pip** directly within the notebook. This provides great flexibility for adding specific or up-to-date packages.

### 4. **Integration with Google Drive**
Another strong point of Google Colab is its integration with **Google Drive**, which allows users to:

- **Automatically save notebooks** to Google Drive.
- **Access files from Google Drive** within a Colab notebook, simplifying data import and export.
- **Collaborate easily** with others by sharing notebooks just like any other Google Drive file.

### 5. **Real-time collaboration**
Like Google Docs and Sheets, Google Colab supports real-time collaboration with multiple users. You can share a notebook with others, and they can view, edit, or run the code alongside you in real time. This feature is especially useful for:

- **Collaborative projects**: Teams can work together on the same notebook, making it ideal for academic or professional projects.
- **Teaching**: Instructors can use Colab to share tutorials, interactive exercises, and projects with students.

### 6. **Free with premium options**
Google Colab is free and offers generous amounts of CPU, GPU, and TPU resources. However, for more intensive needs, Google provides paid plans such as **Colab Pro** and **Colab Pro+**, which offer more powerful GPUs, longer runtime, and increased machine availability.

### 7. **Access to External Resources**
Colab also allows access to external resources through services such as **Google Cloud Storage**, **BigQuery**, or databases hosted in other cloud environments. This facilitates the processing of large datasets without needing to transfer them locally.

### 8. **Flexible Development Environment**
Google Colab supports importing files from GitHub and integrating with other services and libraries for more advanced development. For example, you can clone a Git repository directly into Colab, enabling you to work with versioned or collaborative projects directly within the cloud environment.

### Common Use Cases
Google Colab is widely used across several domains, including:

- **Data Science**: Data analysis using libraries such as Pandas and Matplotlib.
- **Machine Learning and Deep Learning**: Training and testing machine learning models with TensorFlow, PyTorch, or Scikit-learn.
- **Academic Research**: Sharing research projects, experiments, and prototypes with other researchers.
- **Rapid Prototyping**: Creating prototypes of AI models and applications based on algorithms.

### Limitations of Google Colab
- **Limited Runtime**: Colab sessions are time-limited (typically up to 12 hours), after which the session may be automatically disconnected.
- **Shared Resources**: The GPUs and TPUs available on Colab are shared among all users, so their availability may be limited during peak hours.
- **VM Disconnection**: If a session remains inactive for a certain period, it may be interrupted, meaning you must regularly save your work.

# Colab in 2026: What Has Changed

Three major changes have altered the nature of the tool since this guide was written. None of these are minor details.

## 1. Gemini is Integrated into the Notebook

Colab is no longer just a hosted Jupyter notebook: a language model is now integrated at three levels.

**At the cell level.** A natural language prompt generates the cell's code, and runtime errors can be explained and fixed with a single click.

**At the notebook level—the *Data Science Agent*.** Available to all adult account holders since March 2025, it produces a **complete and executable notebook** from a data file and a goal expressed in French: library imports, data loading, preliminary exploration, visualizations, and model.

```text
Fichier CSV + « Visualise les tendances et construis un modèle de prédiction »
        ↓
carnet complet, exécutable et modifiable
```

It accepts CSV, JSON, and text formats up to 1 GB and processes approximately 120,000 tokens per prompt.

## 2. What This Means for Teaching

This is the point that merits reflection rather than enthusiasm.

A student asked to "load this CSV, handle missing values, train a classifier, and plot the confusion matrix" now receives a functional notebook in a single prompt. The exercise, as originally formulated, no longer measures anything.

Two possible responses, not mutually exclusive:

- **shift evaluation toward what the agent does poorly**: justify the choice of a metric, identify data leakage in a provided notebook, explain why a result is too good, critique a misleading visualization;
- **embrace the tool and evaluate re-reading**: ask the student to produce the notebook with the agent, then document its errors. This is a real professional skill, and it is more challenging than writing the code yourself.

The notebook produced often contains the flaw described in the data mining course: applying `fit_transform` before the train/test split. Identifying this flaw is an excellent exercise.

## 3. Privacy

> **Google collects prompts, generated code, and user feedback** to improve its models. Data is retained for up to eighteen months, is anonymized, **human reviewers may examine it**, and a deletion request is not always honored.

Three practical consequences for academic or professional use:

- never upload personal data, health data, named student copies, or data covered by a confidentiality agreement to Colab;
- for work with real data, prefer a local notebook — [[Jupyter Notebook et Google Colab]] — or a managed instance;
- verify before a class that the dataset distributed to students is publishable.

This constraint is not unique to Colab, but it is particularly explicit here: use it as a case study on GDPR, see [[Règlement Général sur la Protection des Données (RGPD)]].

## 4. The pricing model: computational units

The "free with premium options" model described earlier has been replaced by a system of **computational units** consumed based on machine type and duration.

| Plan | Approximate cost | Units |
| --- | --- | --- |
| Free | 0 | variable quota, no guarantee |
| Colab Pro | ≈ $10 / month | 100 units, faster GPU, terminal |
| Colab Pro+ | ≈ $50 / month | 500 units, background execution |
| On-demand | $10 / 100 units | no subscription |
| Colab Enterprise | GCP billing | Google Cloud integration, IAM |

Two points the documentation states without ambiguity: an account with depleted units **reverts to the free tier rules**; and access to machines is never guaranteed, regardless of plan — only Colab Enterprise or a reservation on GCP Marketplace provides a guarantee.

The free tier also prohibits remote control — SSH shells, remote desktops — and repurposing the interface to host a service. Such uses result in immediate termination without warning.

## 5. The escalation path

```mermaid
flowchart LR
    A["Colab sans frais<br/>prototypage, cours"] --> B["Colab Pro / Pro+<br/>sessions longues, GPU"]
    B --> C["Colab Enterprise<br/>ou Vertex AI<br/>ressources garanties, IAM"]
    C --> D["Compute Engine / GKE<br/>production"]
    A -.données sensibles.-> E["Jupyter local<br/>ou serveur maîtrisé"]
```

The lower branch is the one often overlooked: once data cannot leave the institution, no Colab plan is suitable, and budget considerations become irrelevant.

## 6. Alternatives

| Tool | Unique advantage |
| --- | --- |
| **Kaggle Notebooks** | Free GPUs with announced weekly quota, integrated datasets |
| **Local JupyterLab** | Full control, no data leaves the machine |
| **Binder** | Runs a public Git repository without an account, ideal for reproducible labs |
| **VS Code + Jupyter extension** | Local notebooks with a proper editor, debugger, and Git integration |
| **marimo** | Reactive notebooks stored in `.py`: versionable, no hidden state |

The last one merits a note for instructors. The `.ipynb` format is a JSON containing outputs: a `git diff` is unreadable in it, and two students submitting the same notebook executed in different orders produce different files. `marimo` stores notebooks as plain Python and disallows inconsistent state — eliminating two grading challenges.

---

# Relationship between Google Colab and GCP
The relationship between **Google Colab** and **Google Cloud Platform (GCP)** lies in their integration within the Google ecosystem, enabling the use of Google Cloud's powerful services and infrastructure to enhance Colab's functionality. Here are key points of this relationship:

### 1. **Access to GCP services from Google Colab**
Google Colab can connect to several **Google Cloud Platform** services, facilitating access to advanced cloud resources directly from a Colab notebook:

- **Google Cloud Storage (GCS)**: Colab allows access to data stored in GCS. You can mount a Google Cloud Storage bucket in Colab to load and save large datasets without storing them locally. This is particularly useful for machine learning projects that require large volumes of data.

- **BigQuery**: Colab offers integrations with Google BigQuery, a massively scalable data warehouse service on GCP. You can query large datasets directly from Colab and analyze the results using Python, enabling efficient analysis of large data volumes.

- **AI Platform**: Google Colab can also be used in conjunction with Google AI Platform (now Google Vertex AI) for training and deploying machine learning models at a larger scale. Colab is ideal for rapid prototyping, but for heavier workloads or production, you can transfer your notebooks to Google AI Platform for more robust and scalable training.

### 2. **Using GCP Virtual Machines in Colab**
Although Google Colab provides free GPU and TPU resources for model training, these resources are limited in capacity and usage duration. For more intensive or continuous computing needs, you can migrate your tasks to **Google Compute Engine** (GCE) on GCP.

For example:
- **Export your Colab notebook code** and run it on a Compute Engine instance, where you’ll have dedicated access to more powerful GPUs/TPUs and can configure much longer execution times.
- **Mount GCP disks** or cloud file systems for distributed computing or projects requiring significant memory and computational power.

### 3. **Deployment and Production with GCP**
If you use Colab for **prototyping and developing machine learning models**, once your model is ready for production deployment, you can migrate it to more specialized GCP services, such as:
- **Google Kubernetes Engine (GKE)**: For orchestrating containers and deploying large-scale machine learning pipelines.
- **Cloud Functions or Cloud Run**: For deploying your models as microservices or APIs in scalable environments without explicit server management.

### 4. **Environment Management via GCP**
By using Google Colab with GCP, you can manage hybrid environments. Colab allows you to quickly test ideas, then migrate to GCP for intensive computing, massive storage, or robust multi-user environments.

For example:
- You can set up a **hybrid environment** where you conduct experiments and development in Google Colab, then launch large-scale tasks on **Dataflow** or **Dataproc** (GCP services for data processing).

### 5. **Billing and Cloud Resources**
While Google Colab offers free resources, users may reach usage limits (limited runtime, shared GPU resources, etc.). To overcome these limitations, you can upgrade to **Google Colab Pro** or **Pro+** for more powerful resources, or directly use Google Cloud Platform services for more advanced cloud resource control and management (dedicated GPUs, long-duration TPUs, etc.).
