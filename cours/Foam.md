---
titre: Foam
type: cours
statut: a-relire
para: ressource
domaines:
  - enseignement
  - veille
themes:
  - informatique
  - gestion-des-connaissances
  - prise-de-notes
  - markdown
  - outils
  - editeurs
  - vscode
resume: "Cours sur Foam, extension open source de VS Code qui transforme un dossier de fichiers Markdown en système de gestion des connaissances : wikilinks, rétroliens, graphe, tags, modèles, notes quotidiennes, requêtes, publication, comparaison avec Obsidian et usage sur un coffre OSIA."
niveau: intermediaire
auteurs:
  - Michaël Launay
langue: fr
publication:
  - notes-publiques
confidentialite: publique
rag: true
schema_version: 1
uid: 01M938TDBEQ1B05NZSM3Y68J9Y
date_creation: 2026-12-05
date_modification: 2026-12-05
metadata_verifiees: true
---
# Foam : un système de gestion des connaissances dans VS Code

> [!abstract] Objectif
> Comprendre ce qu'est Foam, comment il transforme un dossier de fichiers Markdown en base de connaissances reliée, savoir l'installer et le configurer, et décider quand le préférer à Obsidian ou l'utiliser en complément.

> [!info] État des informations
> Les noms de commandes, de réglages et de variables ont été relevés dans le manifeste et la documentation de Foam 0.50.0, le 5 décembre 2026. Foam évolue vite : en cas de doute, la référence est la documentation officielle (`docs.foam.md`) et le journal des modifications du dépôt `foambubble/foam`.

## 1. Qu'est-ce que Foam ?

**Foam** (`foam.foam-vscode`) est une extension open source pour Visual Studio Code, sous licence MIT, inspirée de Roam Research et d'Obsidian. Contrairement à une application monolithique, Foam est pensé comme une **boîte à outils modulaire** : il ajoute à l'éditeur ce qu'il faut pour qu'un simple dossier de fichiers Markdown locaux devienne un système de gestion des connaissances personnelles (PKM), tout en restant nativement compatible avec Git.

Trois idées résument sa philosophie :

- **Les fichiers d'abord.** La base de connaissances est un dossier de fichiers `.md`. Rien n'est stocké dans un format propriétaire ; on peut ouvrir, modifier, déplacer ou versionner les notes avec n'importe quel outil.
- **L'éditeur existe déjà.** Foam ne réinvente pas l'édition Markdown : il s'appuie sur VS Code et sur son écosystème d'extensions.
- **Le dépôt est le produit.** Un espace de travail Foam est un dépôt Git ordinaire, que l'on peut partager, relire par *pull request* et publier sous forme de site statique.

## 2. Architecture

### 2.1. Pas de base de données

Tout repose sur des fichiers Markdown bruts sur le disque. L'index (liens, tags, graphe) est construit à l'ouverture de l'espace de travail puis tenu à jour quand les fichiers changent. Conséquences pratiques :

- le dépôt est directement versionnable sous Git, sans fichier binaire à ignorer ;
- les notes restent lisibles sans Foam (sur GitHub, dans un autre éditeur, par un script) ;
- la publication sur le web passe par les générateurs de sites statiques habituels (Jekyll, Eleventy, MkDocs, GitHub Pages) ; les versions récentes proposent aussi une publication fondée sur Astro et une commande expérimentale d'export HTML.

### 2.2. Ce que Foam range dans le dépôt

| Emplacement | Rôle |
|---|---|
| `.vscode/settings.json` | Réglages de Foam pour cet espace de travail (clés `foam.*`) |
| `.vscode/extensions.json` | Extensions recommandées aux personnes qui ouvrent le dépôt |
| `.foam/templates/` | Modèles de notes (dossier réglable par `foam.templates.folder`) |
| `.foam/queries/` | Requêtes enregistrées, affichées comme *Smart Folders* |

### 2.3. L'écosystème d'extensions

Le dépôt modèle officiel `foambubble/foam-template` recommande, outre Foam, **Markdown All in One** (raccourcis, table des matières, listes), **Prettier** (mise en forme) et le thème **Gray Matter**. Selon les besoins, on y ajoute couramment *Markdown Preview Enhanced* (rendu enrichi, LaTeX/MathJax), une extension Mermaid pour les diagrammes et *Paste Image* pour coller des images depuis le presse-papiers. Ce sont des choix, pas des dépendances : Foam fonctionne seul.

## 3. Installation et démarrage

1. Installer VS Code, puis l'extension **Foam** depuis la place de marché (identifiant `foam.foam-vscode`).
2. Créer l'espace de travail, au choix :
   - à partir du dépôt modèle `foambubble/foam-template` (bouton *Use this template* sur GitHub, puis `git clone`) ;
   - en ouvrant simplement un dossier existant de fichiers Markdown.
3. Ouvrir le dossier dans VS Code et accepter les extensions recommandées.
4. Créer une première note avec la commande **Foam: Create New Note**, puis taper `[[` pour relier.

Foam fournit aussi un point d'entrée pour navigateur ; l'usage dans VS Code pour le Web est donc possible, avec les limites propres à cet environnement.

## 4. Les liens

### 4.1. Wikilinks

La syntaxe de base est `[[nom-de-la-note]]`. Dès la frappe de `[[`, Foam propose la complétion ; le survol d'un lien affiche un aperçu de la note cible ; un lien vers une note inexistante devient un *placeholder* que l'on peut créer d'un clic.

| Syntaxe | Effet |
|---|---|
| `[[note]]` | Lien vers une note, résolue par son identifiant dans l'espace de travail |
| `[[note\|texte affiché]]` | Lien avec alias d'affichage |
| `[[note#Titre de section]]` | Lien vers une section |
| `[[note#^identifiant]]` | Lien vers un bloc portant l'ancre `^identifiant` en fin de bloc |
| `[[/chemin/depuis/la/racine]]`, `[[./fichier]]` | Lien par chemin (commence par `/` ou `.`) |
| `[[dossier]]` | Lien vers un dossier, résolu vers `dossier/index.md` ou `dossier/README.md` |
| `![[note]]` | Inclusion (*embed*) du contenu de la note dans l'aperçu |

Foam résout aussi les **alias** déclarés dans le frontmatter YAML (`aliases: [...]`). Deux commandes convertissent un lien dans un sens ou dans l'autre : **Foam: Convert Wikilink to Markdown Link** et **Foam: Convert Markdown Link to Wikilink**.

### 4.2. Définitions de références de liens

Les wikilinks ne font pas partie du Markdown standard : GitHub ou Jekyll ne les suivent pas. Foam peut donc générer, en bas de chaque note, des **définitions de références** au format Markdown standard, par exemple :

```markdown
[Data Science]: data-science.md "Data Science"
```

Le réglage `foam.edit.linkReferenceDefinitions` vaut `off` par défaut ; on choisit `withExtensions` ou `withoutExtensions` selon ce qu'attend l'outil de publication. Foam n'en a pas besoin pour fonctionner : c'est une passerelle vers les outils qui ignorent les wikilinks.

### 4.3. Rétroliens et refactoring

Le panneau **Connections** liste les notes qui référencent le document actif, ses liens sortants, ou les deux. Lorsqu'on renomme ou déplace un fichier, Foam met à jour les wikilinks correspondants dans tout l'espace de travail (`foam.links.sync.enable`, activé par défaut). C'est l'une des différences majeures avec un simple dossier de Markdown : la structure peut évoluer sans casser les liens.

## 5. Tags

- Dans le texte : `#apprentissage-automatique`.
- Dans le frontmatter : `tags: [apprentissage-automatique, data-science]`.
- Hiérarchiques : `#programmation/langages/python`.

Le panneau **Tag Explorer** permet de naviguer par tag ; **Foam: Search Tag** lance une recherche et **Foam: Rename Tag** renomme un tag dans tout l'espace de travail. Les tags apparaissent aussi dans le graphe.

## 6. Le graphe

La commande **Foam: Show Graph** ouvre une vue interactive des connexions. Dans les versions récentes :

- les notes sont des cercles, les tags des losanges, les dossiers des carrés, les *placeholders* des anneaux en pointillés, les pièces jointes et images des anneaux creux ;
- la coloration se fait par répertoire ou par **type**, c'est-à-dire d'après la propriété `type` du frontmatter ;
- des groupes personnalisés filtrent ou colorent selon le type, le chemin, un tag, le titre ou n'importe quelle clé du frontmatter (les expressions régulières `/…/` sont acceptées) ;
- le réglage `foam.graph.views` définit des vues nommées ; celle qui s'appelle `Default` s'applique à l'ouverture. L'ancien réglage `foam.graph.style` reste lu mais est déprécié.

Un coffre dont le frontmatter porte déjà un `type` par note (cours, source, projet…) obtient donc un graphe coloré utilement sans aucun travail supplémentaire.

## 7. Notes quotidiennes et modèles

### 7.1. Notes quotidiennes

- **Foam: Open Today's Note** (`Alt+D`) ouvre ou crée la note du jour.
- **Foam: Open Daily Note** (`Alt+H`) fait de même pour une date choisie.
- Des raccourcis de saisie comme `/tomorrow` ou `/+1d` insèrent un lien vers la note d'un autre jour.

> [!warning] Changement récent
> Depuis la version 0.47, l'emplacement et le nom des notes quotidiennes ne se règlent plus par les clés `foam.openDailyNote.directory`, `filenameFormat`, `titleFormat` ou `fileExtension` (dépréciées et ignorées). Ils sont fixés par le modèle `daily-note` ; à défaut, la note est créée dans `journal/AAAA-MM-JJ.md`. Seul `foam.openDailyNote.onStartup` reste actif.

### 7.2. Modèles

Les modèles vivent dans `.foam/templates/`. Deux noms sont reconnus par défaut : `new-note` (commande *Create New Note*) et `daily-note`. La commande **Foam: Create New Note From Template** propose les autres, et **Foam: Create New Template** en crée un.

Un modèle Markdown peut porter un bloc `foam_template` dans son frontmatter, avec les clés `filepath`, `name` et `description` :

```markdown
---
foam_template:
  name: Fiche de lecture
  description: Note de synthèse d'un livre ou d'un article
  filepath: 'Lectures/$FOAM_TITLE.md'
type: source
---
# $FOAM_TITLE

Créée le ${FOAM_DATE_FORMAT:YYYY-MM-DD}.

$FOAM_SELECTED_TEXT
```

Variables principales :

| Variable | Contenu |
|---|---|
| `FOAM_TITLE`, `FOAM_TITLE_SAFE`, `FOAM_SLUG` | Titre demandé, sa version sûre pour un nom de fichier, sa version « slug » |
| `FOAM_SELECTED_TEXT` | Texte sélectionné au moment de la création ; la sélection est remplacée par un lien vers la nouvelle note |
| `FOAM_CURRENT_DIR` | Dossier du fichier actif |
| `FOAM_DATE_YEAR`, `FOAM_DATE_MONTH`, `FOAM_DATE_DATE`, `FOAM_DATE_DAY_NAME`… | Composants de la date |
| `FOAM_DATE_FORMAT` | Date au format libre, par exemple `${FOAM_DATE_FORMAT:YYYY-MM-DD}` |
| `FOAM_PREVIOUS_DAILY_NOTE` | Note quotidienne précédente |

Les variables de *snippets* de VS Code fonctionnent également. Pour les cas complexes, un modèle peut être écrit en **JavaScript** (`new-note.js`, `daily-note.js`) : il exporte une fonction `createNote` qui renvoie le contenu et le chemin de la note. Ces modèles n'exécutent du code que dans un espace de travail approuvé (*trusted workspace*).

## 8. Panneaux et requêtes

Foam ajoute à la barre latérale de l'explorateur les vues **Connections**, **Tag Explorer**, **Notes**, **Orphans** (notes sans aucun lien), **Placeholders** (liens vers des notes qui n'existent pas encore) et **Smart Folders**. Les réglages `foam.orphans.exclude` et `foam.placeholders.exclude` retirent des dossiers de ces rapports.

Les versions récentes intègrent un **moteur de requêtes** : des blocs de code `foam-query` (et `foam-query-js`) placés dans une note affichent une liste de notes calculée, et les *Smart Folders* sont des requêtes enregistrées dans `.foam/queries/`. La syntaxe exacte est décrite dans la page *Foam queries* de la documentation.

## 9. Commandes et réglages utiles

| Commande | Usage |
|---|---|
| Foam: Create New Note / Create New Note From Template | Créer une note |
| Foam: Go to Note (`Ctrl+Alt+P`) | Ouvrir une note par son nom |
| Foam: Open Today's Note / Open Daily Note | Notes quotidiennes |
| Foam: Open Random Note | Redécouvrir une note au hasard |
| Foam: Show Graph | Afficher le graphe |
| Foam: Update Wikilink Definitions | Régénérer les définitions de références |
| Foam: Rename Tag / Search Tag | Gérer les tags |
| Foam: Lint Workspace (Experimental) | Contrôler l'espace de travail (ancien « janitor ») |

| Réglage | Défaut | Rôle |
|---|---|---|
| `foam.files.exclude` / `foam.files.include` | liste de globs / `**/*` | Périmètre des fichiers indexés |
| `foam.files.newNotePath` | `root` | Nouvelles notes à la racine ou dans le dossier courant (`currentDir`) |
| `foam.files.notesExtensions` | vide | Extensions supplémentaires traitées comme des notes (`mdx`, `txt`…) |
| `foam.completion.label` | `path` | Libellé proposé à la complétion : chemin, titre ou identifiant |
| `foam.completion.useAlias` | `never` | Ajouter un alias quand le chemin diffère du titre |
| `foam.completion.linkFormat` | `wikilink` | Compléter en wikilink ou en lien Markdown |
| `foam.edit.linkReferenceDefinitions` | `off` | Générer les définitions de références |
| `foam.links.sync.enable` | `true` | Mettre à jour les liens au renommage |
| `foam.links.hover.enable` | `true` | Aperçu au survol |
| `foam.preview.embedNoteType` | `full-card` | Style des inclusions dans l'aperçu |
| `foam.graph.views` | `[]` | Vues nommées du graphe |

Exemple minimal de `.vscode/settings.json` :

```json
{
  "foam.files.exclude": ["**/.obsidian/**/*", "**/scripts/**/*"],
  "foam.files.newNotePath": "currentDir",
  "foam.completion.label": "title",
  "foam.edit.linkReferenceDefinitions": "off"
}
```

## 10. Foam face à Obsidian

| Critère | Foam | Obsidian |
|---|---|---|
| Nature | Extension de VS Code, open source (MIT) | Application dédiée, gratuite mais non libre |
| Stockage | Fichiers Markdown | Fichiers Markdown |
| Wikilinks, alias, sections, blocs, inclusions | Oui | Oui |
| Rétroliens, graphe, tags | Oui | Oui |
| Propriétés YAML | Édition en texte brut | Interface graphique dédiée |
| Requêtes | Blocs `foam-query`, *Smart Folders* (récents) | Bases intégrées et greffon Dataview, écosystème mûr |
| Greffons | Extensions VS Code généralistes | Greffons spécialisés prise de notes (Excalidraw, Kanban…) |
| Mobile | Pas d'application dédiée | Applications iOS et Android |
| Flux développeur | Natif : terminal, Git, multi-curseur, recherche par expressions régulières, tâches | Possible par greffons |
| Publication | Libre : tout générateur de site statique | Service payant ou greffons |

**Points forts de Foam.** L'intégration au flux de travail d'un développeur est native : terminal, Git, scripts Python ou Bash sur les fichiers, remplacement global par expressions régulières, édition multi-curseur, et liberté totale sur le rendu et l'hébergement. C'est aussi un bon choix quand la base de connaissances vit dans le même dépôt que du code ou de la documentation technique.

**Points faibles.** Pas d'interface graphique pour les propriétés YAML, un moteur de requêtes plus jeune que Dataview, et une interface moins épurée qu'Obsidian pour la lecture pure ou l'usage sur mobile.

## 11. Utiliser Foam sur un coffre Obsidian ou OSIA

Les deux outils lisent les mêmes fichiers ; on peut donc ouvrir un coffre Obsidian dans VS Code avec Foam, sans conversion, et alterner selon la tâche. Quelques précautions :

- **Exclure les dossiers techniques** de l'index (`.obsidian/`, scripts, sorties générées) par `foam.files.exclude`.
- **Laisser `foam.edit.linkReferenceDefinitions` sur `off`** : sinon Foam ajoute des lignes en bas des notes, ce qui produit du bruit dans Git et dans Obsidian.
- **Ne pas compter sur les greffons d'Obsidian** : les blocs Dataview, les dessins Excalidraw ou les tableaux Kanban ne sont pas interprétés par Foam ; ils restent du texte.
- **Respecter les règles du coffre** : dans un coffre OSIA, le frontmatter est un modèle de données validé par un schéma. Foam n'en sait rien ; un modèle Foam doit donc produire un frontmatter conforme, et la validation (`make valider`) reste la référence.
- **Tirer parti du `type`** : la coloration du graphe par `type` et les groupes sur les clés du frontmatter exploitent directement les métadonnées OSIA.

Dans cette répartition, Obsidian reste l'outil de lecture, de capture et de consultation mobile ; Foam et VS Code servent aux opérations de masse : renommages, refactoring de liens, corrections par expressions régulières, relecture de *diffs*.

## 12. Bonnes pratiques

1. **Versionner dès le premier jour** : `git init`, des commits fréquents, un `.gitignore` minimal.
2. **Nommer les fichiers de façon stable et unique** : les wikilinks résolvent par identifiant ; deux fichiers de même nom obligent à écrire des chemins.
3. **Créer peu de modèles, mais les utiliser** : un pour les notes courantes, un pour le journal, un par type de note récurrent.
4. **Surveiller Orphans et Placeholders** : ce sont les deux indicateurs de santé d'une base reliée.
5. **Décider tôt de la publication** : si le dépôt doit être lu sur GitHub ou publié, activer les définitions de références ou choisir le format de lien Markdown.
6. **Partager les réglages** : `.vscode/settings.json` et `.vscode/extensions.json` dans le dépôt donnent à tous le même environnement.

## 13. Exercices

1. Créer un espace de travail à partir de `foam-template`, y écrire cinq notes reliées, puis afficher le graphe.
2. Renommer une note très référencée et vérifier dans `git diff` que tous les liens ont suivi.
3. Écrire un modèle « fiche de lecture » avec `foam_template.filepath` et l'utiliser depuis un texte sélectionné.
4. Configurer une vue de graphe `Default` colorée par `type`.
5. Ouvrir un coffre Obsidian existant avec Foam, régler les exclusions, et lister ce qui ne s'affiche pas de la même façon dans les deux outils.

## Ressources

- Documentation : <https://docs.foam.md/>
- Code source et journal des modifications : <https://github.com/foambubble/foam>
- Dépôt modèle : <https://github.com/foambubble/foam-template>
- Place de marché : <https://marketplace.visualstudio.com/items?itemName=foam.foam-vscode>
- Voir aussi : [[Obsidian]], [[Markdown]], [[Obsidian OSIA Construire son système d'exploitation personnel augmenté par l'IA]]
