---
schema_version: 1
uid: 01M02EX5ASZC7W2MHZDF34DX0V
titre: Anaconda
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- python
- data-science
- anaconda
- jupyter
- conda
- licences-libres
resume: 'Anaconda Distribution: history, commercial license since 2024 and free alternatives (Miniforge, conda-forge), Jupyter and the IPYNB format, installation on Ubuntu, conda environment lifecycle and comparison with pip, uv, and pixi.'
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
uid_source: 01M02EX5ASFV4NJZAHYYKF5S5Y
empreinte_source: c4c67efec4584ef0e3222c6a3cdca45f
---
> **License Warning.** As of March 2024, the Anaconda distribution and its `defaults` channel require a paid license for any organization with more than 200 employees or contractors—including public institutions and associations. `conda` itself and the `conda-forge` channel remain free. See the section "Anaconda License" below before any installation.

**Anaconda** is an open-source distribution of [[Python]] (and R) specifically designed to simplify package and environment management, particularly in the fields of data science, machine learning, and data analysis. It includes a vast collection of scientific libraries, tools, and packages for Python, while providing a convenient environment to manage different versions of Python and its packages.

### Key Components of Anaconda:
1. **Conda**: This is the integrated package and environment manager included with Anaconda. It allows installing, updating, and managing packages, as well as creating isolated virtual environments with different versions of Python or specific libraries.

2. **Virtual Environments**: Anaconda simplifies the creation of virtual environments to isolate projects, ensuring each project uses its own versions of Python and libraries. This avoids dependency conflicts between projects.

3. **Pre-installed Libraries**: Anaconda includes over 1,500 popular packages for data science and machine learning, such as [[NumPy]], Pandas, Matplotlib, SciPy, Scikit-learn, TensorFlow, and many others.

4. **Anaconda Navigator**: This is a graphical interface that allows managing environments, installing packages, and launching applications like Jupyter Notebook, Spyder, and RStudio without needing command-line commands.

5. **Jupyter Notebook**: Anaconda includes Jupyter Notebook, an interactive tool that lets you write and run Python code (or other languages) in a browser-based environment, highly useful for data visualization and experimentation.

### Advantages of Anaconda:
- Ease of installing packages, especially complex ones that depend on C/C++ compilation.
- Simplified management of virtual environments, avoiding version conflicts.
- Strong compatibility with data science and machine learning tools.

# History of Anaconda
Anaconda has a history closely tied to the rise of Python in the fields of data science, machine learning, and data analysis, with the goal of simplifying library installation, dependency management, and virtual environment configuration.

Here is an overview of Anaconda's evolution and development:

### 1. **Context and Birth of Anaconda (2012)**

Python was already gaining popularity in the data science field, but at that time, installing and managing scientific libraries (such as NumPy, SciPy, Pandas) was difficult, especially on Windows systems, where compatibility issues could arise due to low-level dependencies (C/C++).

In this context, **Continuum Analytics**, a company founded by **Travis Oliphant** (creator of NumPy), **Peter Wang**, and other contributors, launched Anaconda in 2012. The primary goal of Anaconda was to make installing Python and popular scientific libraries simpler, while providing a cross-platform solution that eliminated complications related to library dependencies.

### 2. **Introduction of Conda**

In parallel with the development of Anaconda, **Conda** was introduced as an open-source package manager. Unlike pip (Python's native package manager), Conda could manage not only Python libraries but also external packages written in other languages such as C, C++, or Fortran, which are essential for scientific libraries like SciPy or TensorFlow.

Conda also allowed for more flexible management of virtual environments compared to the standard Python tools of the time, making it easier to work with multiple Python versions and project-specific libraries.

### 3. **Growth and Adoption (2012–2016)**

As Python continued to gain traction in data science and libraries like Pandas, Matplotlib, and Scikit-learn became popular, Anaconda was quickly adopted by researchers, data scientists, and developers. Its ease of installation and ability to handle complex dependencies greatly simplified access to data science tools for users across all platforms (Windows, macOS, Linux).

Anaconda also became popular in academic and industrial settings, as it allowed users to quickly set up a complete development environment without worrying about dependency conflicts between libraries.

### 4. **Feature Expansion (2016–2019)**

During this period, Anaconda continued to grow, adding new tools and features to meet user needs. Key highlights included:

- **Anaconda Navigator**: A graphical interface introduced to simplify environment management, library installation, and access to popular tools like Jupyter Notebook and Spyder.
- **Cloud Distribution and Datalore**: Anaconda introduced solutions for working in cloud environments, collaborating with other tools for enterprise use.
- **Anaconda Enterprise**: A commercial platform dedicated to enterprises, offering more advanced solutions for deployment, collaborative environment management, and integration with enterprise analytics systems.

### 5. **The Emergence of the Anaconda Ecosystem (2020 and Beyond)**

With Python's widespread adoption in data science and machine learning, Anaconda became an indispensable tool for developers. Open-source remains at the heart of the Anaconda ecosystem, and the company has encouraged the adoption of Conda and its environment across various industrial and academic sectors.

Today, **Anaconda Inc.** (formerly Continuum Analytics) continues to develop new tools to improve developer productivity, such as Conda Forge (a community package repository) and solutions for artificial intelligence and big data analytics. The company also continues to enhance the integration of Jupyter, another popular open-source project, with collaborative tools like **JupyterLab** and **JupyterHub**.

### 6. **Anaconda in the Current Era of Data Science**

In 2020, Anaconda reached over **25 million users** worldwide. It is widely used not only by researchers and data scientists but also by AI developers, financial analysts, businesses, and governments to perform complex analyses, build machine learning models, and manipulate large datasets.

With its commitment to open-source and continuous evolution, Anaconda continues to play a central role in the Python ecosystem and in the development of data science and artificial intelligence.

### 7. **The Licensing Shift (2020–2024)**

In April 2020, Anaconda Inc. introduced commercial terms for large organizations, then clarified in September the threshold of 200 employees. At the time, universities, associations, and research organizations were explicitly exempt.

In March 2024, the requirement was extended to public bodies and associations. Educational institutions retained the exemption only for teaching within the curriculum. This change prompted much of the scientific community to switch to **Miniforge** and **conda-forge**, which remain outside the scope of the license.

### 8. **The Competition from the New Generation of Tools (2024–2026)**

The arrival of tools written in Rust—`uv` for the PyPI ecosystem, `pixi` for the conda ecosystem—has shifted the discussion. The historical slowness of dependency resolution, long accepted as inevitable, is no longer tolerated: `mamba` and then `pixi` resolve in seconds what `conda` used to take minutes to calculate.

# Jupyter Notebook
**Jupyter** is an open-source platform that allows creating and sharing interactive documents containing **code**, **explanatory text**, **data visualizations**, and other multimedia elements. The Jupyter project is particularly popular in the fields of **data science**, **scientific research**, **education**, and **machine learning**. It provides an environment where users can write and run code while integrating explanations, analyses, and graphs into a single document, called a **notebook**.

### Origin of Jupyter:
The name "Jupyter" comes from the three main languages initially supported by the platform: **Julia**, **Python**, and **R**. However, Jupyter now supports many other programming languages, making it a highly flexible platform.

### Main Components of Jupyter:

1. **Jupyter Notebooks**:
   - A **Jupyter Notebook** is an interactive document containing **executable code**, **text (in Markdown)**, **graphics**, and other visual elements. Users can write code in cells, execute those cells one by one, and see the results (such as graphs or code output) appear immediately below the cells.
   - Notebooks can be used to create reports, demonstrations, code testing, or concept explanations, all in a readable and shareable format.

2. **JupyterLab**:
   - **JupyterLab** is an evolution of the classic Jupyter Notebook interface, offering a more advanced and flexible interactive development environment. JupyterLab allows managing not only notebooks but also text files, code consoles, and other documents simultaneously within a tabbed interface.
   - It is more modular and enables working on multiple documents at once, while providing more options for organization and display.

3. **Kernels**:
   - Jupyter uses a concept called **kernels**, which are the computational engines that execute code in the notebook. A kernel can be for **Python**, **R**, **Julia**, or another programming language. The kernel executes the code in the notebook cells and returns the results directly into the notebook.
   - By default, Jupyter uses the **IPython** kernel for Python, but hundreds of other kernels exist for languages such as JavaScript, Scala, Ruby, and more.

4. **JupyterHub**:
   - **JupyterHub** is a multi-user version of Jupyter that allows deploying Jupyter Notebooks for user groups, such as research teams or student classes. Each user has their own environment and can run their own notebooks, making it an ideal solution for collaborative and educational settings.
   
5. **Extensions**:
   - The Jupyter environment can be extended with **extensions** that add new features. For example, extensions can improve the user interface, facilitate integration with cloud services, or add more advanced data visualization tools.

### Use Cases for Jupyter:

1. **Data Science and Machine Learning**:
   - Jupyter is widely used by data scientists to analyze data, build machine learning models, and test algorithms. The interactive notebook format allows for immediate visualization of results and adjustment of code based on feedback.

2. **Scientific Research**:
   - Researchers use Jupyter to create reproducible documents. This enables other researchers to understand and replicate experiments by following the steps in a notebook.

3. **Teaching and Education**:
   - Jupyter is also very popular in teaching programming and sciences. It allows educators to create interactive courses where students can experiment with code, see results immediately, and learn in a practical environment.

4. **Rapid Prototyping**:
   - Developers and researchers use Jupyter to create **prototypes** and quickly test ideas without needing to set up a complex development environment. The ability to execute and adjust code immediately is a significant advantage for rapid experimentation.

### Key Features of Jupyter:

1. **Interactivity**:
   - Notebooks allow executing code in cells, viewing results in real time, and going back to adjust code or parameters.

2. **Integrated Documentation**:
   - Users can include text, explanations, images, and mathematical equations (via LaTeX) in notebooks, facilitating the creation of self-explanatory documents. This makes it an ideal tool for **project documentation** or explaining concepts.

3. **Data Visualization**:
   - Jupyter is commonly used for **data visualization** using libraries such as **Matplotlib**, **Seaborn**, **Plotly**, and other visualization tools. Charts can be inserted directly into the notebook, enabling quick visual analysis of results.

4. **Sharing and Collaboration**:
   - Jupyter notebooks can be easily **shared** with other users via platforms like **GitHub**, or executed in collaborative environments like **Google Colab**. This enables easy collaboration among researchers, developers, or project teams.

5. **Integration with Cloud Tools**:
   - Jupyter can be used in cloud environments such as **Google Colab**, **Azure Notebooks**, or **Binder**, allowing users to run notebooks without needing to set up a local environment.

### Advantages of Jupyter:

- **Flexible**: Jupyter supports multiple languages through different kernels, making it usable in many contexts.
- **Ease of Use**: The interactive interface makes working with Jupyter very intuitive, especially for users who want to experiment with code or visualize data.
- **Collaborative**: Notebooks can be shared, facilitating collaboration and communication within teams.
- **Open Source**: The platform is entirely open source, making it accessible to everyone and allowing the community to contribute to its development.

### Conclusion:
**Jupyter** is a powerful and versatile tool that transforms how developers, data scientists, and researchers work and collaborate. By combining interactive code execution, documentation, and visualization features, Jupyter has become an indispensable standard in the fields of data analysis, research, and education.

# The Jupyter File Format: IPYNB

The **IPYNB** (Jupyter Notebook) file format is the format used by Jupyter Notebook to store documents containing code, text, and other multimedia elements. This format allows users to write and execute code interactively in different cells while including explanatory text, graphical visualizations, and other interactive elements.

### Key Features of the **IPYNB** Format:

1. **JSON**:
   - An IPYNB file is essentially a **JSON** (JavaScript Object Notation) file, making it machine-readable and easily manipulable by development tools.
   - The JSON format is a lightweight, structured text format, facilitating its readability by external systems and enabling compatibility with numerous tools.

2. **Structure of an IPYNB File**:
   An IPYNB file consists of several key components:

   - **Metadata**: Information about the file itself, such as the notebook version, the version of Jupyter used, and display settings.
   - **Cells**: The most important part of an IPYNB file. The file is organized into multiple cells, each serving a specific purpose:
     - **Code cells**: Contain code (Python or other languages, if configured), which can be executed within the notebook.
     - **Markdown cells**: Contain text formatted in Markdown (a lightweight markup language), allowing for the addition of descriptions, explanations, titles, lists, etc.
     - **Output cells**: Contain the results of code execution, such as graphs, tables, or text.
   
   Here is a simplified example of an IPYNB file:
   ```json
   {
     "cells": [
       {
         "cell_type": "markdown",
         "metadata": {},
         "source": [
           "# Titre du notebook"
         ]
       },
       {
         "cell_type": "code",
         "execution_count": 1,
         "metadata": {},
         "outputs": [
           {
             "name": "stdout",
             "output_type": "stream",
             "text": [
               "Hello, world!\n"
             ]
           }
         ],
         "source": [
           "print('Hello, world!')"
         ]
       }
     ],
     "metadata": {
       "kernelspec": {
         "display_name": "Python 3",
         "language": "python",
         "name": "python3"
       },
       "language_info": {
         "name": "python",
         "version": "3.8.5"
       }
     },
     "nbformat": 4,
     "nbformat_minor": 5
   }
   ```
   This JSON file describes a notebook with two cells: a Markdown cell containing a title and a code cell that executes `print('Hello, world!')`.

3. **Execution and Visualization**:
   - When an IPYNB file is opened in Jupyter Notebook or JupyterLab, it is interpreted to display an interactive environment where users can execute code, visualize graphs, and edit text in real time.
   - The IPYNB format can also be rendered on GitHub, allowing users to view notebook content directly on the platform without executing it.

4. **Compatibility**:
   - IPYNB files are primarily used with Jupyter, but many other environments, such as **Google Colab**, **VS Code** (via extensions), or **Azure Notebooks**, also support this format. Notebooks can also be converted to other formats, such as **Markdown** or **PDF**, using tools like **nbconvert**.

5. **Storing Results**:
   - When an IPYNB file is saved after executing cells, the results (code outputs) are also stored in the file, allowing other users to view the results without re-executing the code.

### Advantages of the IPYNB format:
- **Interactivity**: Combines explanatory text with executable code, ideal for teaching, presentations, or scientific experimentation.
- **Multimodality**: Supports text, code, graphics, and interactive objects within a single document.
- **Portability**: Easily shared with other users or stored in version control systems like Git.
- **Multilingual**: While Python is most commonly used, other languages such as R, Julia, and Scala can also be executed in notebooks.

### Conclusion:
The IPYNB format is a JSON file that serves as a container for code cells, text cells, and execution results. It is primarily used in Jupyter environments and has become a standard format for interactive experimentation, data science research, and teaching due to its flexibility and compatibility with numerous tools and platforms.

# Install Anaconda or Miniforge on Ubuntu

Anaconda is not included with Ubuntu: it must be downloaded.

## Miniforge — recommended

This is the community installer: same `conda`, same `mamba`, default channel `conda-forge`, no licensing obligations.

```bash
cd /tmp
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh"
bash Miniforge3-Linux-x86_64.sh -b -p "$HOME/miniforge3"
"$HOME/miniforge3/bin/conda" init bash    # ou zsh, fish…
exec "$SHELL"
conda --version
```

The `-b` option accepts the license without prompting, and `-p` sets the installation path; without these, the installer asks a series of questions.

## Full Anaconda distribution

Reserved for cases where one truly wants the 1,500 packages and the Navigator interface, and where the license is not an issue.

```bash
cd /tmp
wget https://repo.anaconda.com/archive/Anaconda3-2025.06-1-Linux-x86_64.sh
sha256sum Anaconda3-2025.06-1-Linux-x86_64.sh   # à comparer à la page des archives
bash Anaconda3-2025.06-1-Linux-x86_64.sh
```

Verifying the fingerprint is not a formality: the downloaded script runs with your user permissions and writes to your `.bashrc`. Official fingerprints are published at <https://repo.anaconda.com/archive/>.

## Disable automatic activation

By default, `conda init` activates the `base` environment upon every terminal launch, which hides the system Python and surprises users at their first `which python3`:

```bash
conda config --set auto_activate_base false
```

## Proper uninstallation

```bash
conda init --reverse --all      # retire les lignes ajoutées aux fichiers du shell
rm -rf "$HOME/miniforge3" "$HOME/.condarc" "$HOME/.conda"
```

# Anaconda's license: what you need to know before installing

This is today's first question to ask, even before downloading anything. It did not exist when this course was written.

## The 2024 change

In March 2024, Anaconda Inc. modified the definition of "organizational use" in its terms of use. Since then, **any organization with more than 200 employees or contractors must purchase a license** to use the Anaconda distribution or packages from Anaconda-managed channels.

Three points that often surprise:

- the threshold counts **all** employees of the organization, including subsidiaries, not just those using the tool;
- public institutions and non-profit associations are **not** exempt;
- educational institutions are exempt for **pedagogical** use, but not for research outside the curriculum.

A research lab affiliated with a university of over 200 people thus finds itself in violation overnight if it uses `conda install` without precaution.

## What remains free, and what does not

Confusion arises because the term "Anaconda" refers to four distinct things, only two of which are affected.

```mermaid
flowchart TB
    subgraph libre["Libre, sans licence commerciale"]
        conda["conda<br/>le gestionnaire de paquets"]
        forge["conda-forge, bioconda<br/>canaux communautaires"]
        mini["Miniforge, Micromamba, Pixi<br/>installateurs communautaires"]
    end
    subgraph payant["Licence requise au-delà de 200 employés"]
        distro["Distribution Anaconda<br/>l'installateur complet"]
        repo["repo.anaconda.com<br/>canal « defaults »"]
    end
    mini --> forge
    distro --> repo
```

> **`conda` is free. The `defaults` channel is not.** What the license covers is access to Anaconda Inc.'s repository, not the tool that queries it.

## Practical consequence: prefer Miniforge

For professional use, or simply to avoid counting your employer's employees, the recommended installation today is **Miniforge**: the same `conda`, the same `mamba`, but with `conda-forge` as the default channel and no licensing obligations.

```bash
# Installateur communautaire, canal conda-forge par défaut
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

On an existing Anaconda or Miniconda installation, the same result can be achieved by changing the channels.

```bash
conda config --add channels conda-forge
conda config --set channel_priority strict
conda config --remove channels defaults
```

`channel_priority strict` is the critical line: without it, conda may fall back to the `defaults` channel when resolving dependencies, and the license obligation will apply again without any warning.

## Verifying Your Configuration

```bash
conda config --show channels
```

If `defaults` or `https://repo.anaconda.com/` appears in the list, the installation is querying the licensed repository.

A useful team precaution: shared `environment.yml` files must explicitly name their channel, otherwise they reintroduce `defaults` for anyone recreating them.

```yaml
name: analyse
channels:
  - conda-forge
dependencies:
  - python=3.12
  - pandas
  - jupyterlab
```

---

# Conda, mamba, uv, pixi: Which to Choose

The tooling landscape has changed significantly since this course was written. The following table helps choose rather than follow habit.

| Tool | Installs | For Whom | Note |
| --- | --- | --- | --- |
| `pip` + `venv` | Python packages | any purely Python project | included in the standard library |
| `uv` | Python packages, interpreters | same, much faster | written in Rust, replaces pip, venv, and pip-tools |
| `conda` | Python, R, **and non-Python binaries** | scientific computing, CUDA, compilers | historically slow resolution |
| `mamba` | same as `conda` | same | fast C++ reimplementation of conda |
| `pixi` | same as `conda` | projects requiring reproducible environments | lockfile, conda-forge channel as default |

The selection criterion is straightforward:

> **If all your dependencies are on PyPI, `uv` or `pip` suffice.** Conda becomes necessary only when a package provides binaries that pip cannot properly install — CUDA, GDAL, a Fortran solver, R.

This is common in geospatial, bioinformatics, and deep learning; it rarely applies to web projects or ordinary analysis scripts.

## The Pitfall of Mixing

```bash
conda activate mon_env
pip install une_bibliotheque      # possible, mais conda ne le sait pas
```

`conda` is unaware of what `pip` has installed in its environment: at the next update, it may overwrite the library without warning. If mixing is unavoidable, it must be declared in `environment.yml`:

```yaml
dependencies:
  - python=3.12
  - pip
  - pip:
      - une_bibliotheque
```

---

# The Lifecycle of a Conda Environment

```mermaid
flowchart LR
    A["conda create -n projet python=3.12"] --> B["conda activate projet"]
    B --> C["conda install pandas jupyterlab"]
    C --> D["conda env export --from-history > environment.yml"]
    D --> E["conda env create -f environment.yml"]
    B --> F["conda deactivate"]
    E -.recréation ailleurs.-> B
```

Essential commands:

```bash
conda create -n analyse python=3.12      # créer
conda activate analyse                   # activer
conda install pandas matplotlib          # installer
conda list                               # inventorier
conda env export --from-history > environment.yml
conda deactivate                         # quitter
conda env remove -n analyse              # supprimer
```

The `--from-history` option is worth noting: without it, `conda env export` writes **all** resolved dependencies, with exact version numbers and platform information, producing an unreadable and often unreproducible file. With it, only what you explicitly requested is written.

---

# Anaconda in Education: What Has Changed

Two developments have reduced Anaconda's appeal for an introductory course.

**Installing scientific libraries via `pip` no longer poses issues.** The foundational argument for Anaconda in 2012 — compiling NumPy and SciPy on Windows was cumbersome — has disappeared with binary *wheels*: `pip install numpy scipy pandas` works today across all three platforms without a compiler.

**The size remains substantial.** The full distribution occupies several gigabytes and installs over 1,500 packages, of which a student will likely use only five.

Therefore, for an introductory Python course, the simplest path remains:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install jupyterlab pandas matplotlib
```

Anaconda retains full relevance in two scenarios: when dependencies extend beyond Python — R, CUDA, geospatial libraries — and when aligning heterogeneous machines without administrative rights is required.

---

# Derivatives
[[Google Colab]]
