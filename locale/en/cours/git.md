---
schema_version: 1
uid: 01M02EX5CC113VZZR5MNJ7ANGX
titre: Git
aliases:
- Git
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- gestion-de-version
- git
- outils
resume: 'Comprehensive course on Git: data model, daily workflow, branches, remotes, restoration, history rewriting, worktrees, Git LFS, Git Xet/Hugging Face, security, collaboration, and administration.'
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-03-07
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CCVSC0EQMA5R83JJ92
empreinte_source: effc5dfa67ed5974c121ca5202f68ec2
---
# Git

> [!abstract] Objective
> Understand Git's data model — objects, references, working tree, index, `HEAD` — to confidently master daily workflows, branches, restoration, and history rewriting, then manage large files with **Git LFS** and **Git Xet** (Hugging Face) without compromising security or collaboration.

See also: [[Visual studio code]], [[Crash github et publication de clé]], [[Mermaid pour Obsidian]].

# Table of Contents

1. Introduction: What Git tracks, Git and forges, recent updates
2. Install and verify Git
3. Configuration
4. Mental model: working tree, index, `HEAD`
5. Create or clone a repository
6. Daily workflow
7. Branches
8. Remotes, fetch, pull, and push
9. Merge and resolve conflicts
10. Restore and undo without mistakes
11. Stash
12. Rebase and cherry-pick
13. Tags and versions
14. Trace the origin of a problem
15. Rewrite history with `git filter-repo`
16. Worktrees, sparse-checkout, and partial clones
17. Submodules and alternatives
18. `.gitignore` and `.gitattributes`
19. Git LFS: Manage large files
20. Git Xet and Hugging Face
21. Authentication and security
22. Performance and maintenance
23. Collaboration strategies
24. GitHub and GitLab
25. Back up multiple GitLab repositories
26. Git on Android with Termux
27. Diagnostic commands
28. Useful aliases
29. Common errors
30. Practical exercises
31. Checklist before pushing
32. Cheat sheet
33. Sources and documentation
34. Conclusion

# 1. Introduction

Git is a **distributed version control system** (*Distributed Version Control System*, DVCS). It allows tracking the evolution of a set of files, working collaboratively, experimenting on isolated branches, and reverting to previous states.

Git was created in 2005 by **Linus Torvalds** to address the needs of the Linux kernel development after the end of BitKeeper's free use. The project was later taken over and maintained by an independent community; Junio C Hamano became its primary maintainer.

As of the update date of this course (August 2026), the latest stable version is **Git 2.55** (June 29, 2026); the official documentation describes it. Stable distributions often package an older version (Ubuntu 24.04 LTS provides Git 2.43), but the concepts described here remain valid across many earlier versions.

## 1.1 What Git Actually Tracks

A useful idea is not to think of Git as a system that only stores "differences between files." Conceptually, each commit references a **snapshot** (*snapshot*) of the project's directory structure.

The fundamental objects are:

- **blob**: file content;
- **tree**: directory structure associating names, modes, and objects;
- **commit**: references a tree, one or more parents, an author, a committer, and a message;
- **annotated tag**: named object that can point to a commit, among other uses.

These objects are addressed by their cryptographic hash.

```text
commit
  │
  ├── tree ── src/ ── main.py -> blob
  │        └─ README.md ------> blob
  │
  └── parent -> commit précédent
```

This design naturally makes Git suitable for a graph-based history.

## 1.2 Git Is Not GitHub

It's important to distinguish:

- **Git**: version control software;
- **GitHub**, **GitLab**, **Codeberg**, **Forgejo**, etc.: hosting and collaboration platforms around Git repositories;
- **Git LFS**: extension for externalizing large file content;
- **Git Xet**: extension/transfer protocol used by Hugging Face, among others, for large model and dataset files.

A Git repository can function perfectly well without GitHub or GitLab.

## 1.3 Why Git Is Distributed

After a normal clone, our machine contains:

- working files;
- local branches;
- an object database containing the retrieved history;
- references to the known state of remote branches.

Most commands (`log`, `diff`, `branch`, `commit`, `rebase`, etc.) therefore work **locally**. The network is primarily used during `fetch`, `pull`, `push`, clone, and when transferring externalized objects via LFS/Xet.

## 1.4 What Git Does Not Do

Git does not replace:

- an off-site backup;
- a deployment system;
- a secrets manager;
- a database;
- a mutable object storage;
- an ideal solution for directly versioning hundreds of gigabytes of binaries.

For large binaries, we will primarily use Git LFS or Xet.

## 1.5 Recent Features

Git releases a minor version approximately every three months. Among the useful 2025-2026 features for daily use:

- **Configurable hooks** (2.54): a hook can be declared in the configuration (`hook.<nom>.command`) and shared without copying a script into `.git/hooks`; 2.55 can run hooks declared in parallel;
- **`git history`** (2.54-2.55, experimental): subcommands `reword`, `split`, and `fixup` to amend an old commit without fully rebasing interactively;
- **FSMonitor on Linux** (2.55): `git config core.fsmonitor true` speeds up `git status` in very large repositories by avoiding a full working tree traversal;
- **Remote groups** (2.55): push to multiple mirrors in a single command;
- **Incremental maintenance** (2.55): `git repack --write-midx=incremental` for large repositories.

Before using any of these features, check `git --version`: they are absent from versions packaged by stable distributions.

# 2. Install and Verify Git

On Debian or Ubuntu:

```bash
sudo apt update
sudo apt install git
```

Verify the version:

```bash
git --version
```

On a stable distribution, the packaged version may be older than the latest upstream version, which is not necessarily a problem.

## 2.1 Getting Help

```bash
git help

git help commit

git commit --help
```

For short help:

```bash
git commit -h
```

# 3. Configuration

Git has multiple configuration levels:

- `--system`: entire machine;
- `--global`: user;
- `--local`: current repository;
- `--worktree`: worktree when this feature is enabled.

Display the configuration and its source:

```bash
git config --list --show-origin
```

## 3.1 Commit Identity

```bash
git config --global user.name "Michaël Launay"
git config --global user.email "michael@example.net"
```

The address recorded in a commit becomes public once the commit is published. A forge may offer a "noreply" address to avoid exposing a personal address.

## 3.2 Default Branch

To have new repositories use `main`:

```bash
git config --global init.defaultBranch main
```

## 3.3 Editor

For example, with Vim:

```bash
git config --global core.editor vim
```

Or VS Code:

```bash
git config --global core.editor "code --wait"
```

## 3.4 Line Endings

On Linux, it is generally reasonable to keep LF:

```bash
git config --global core.autocrlf input
```

In a multi-platform project, it is better to explicitly define the policy in `.gitattributes`:

```gitattributes
* text=auto
*.sh text eol=lf
*.bat text eol=crlf
```

## 3.5 Conditional Configuration

We can have a professional identity and a personal identity:

```ini
# ~/.gitconfig
[includeIf "gitdir:~/workspace/pro/"]
    path = ~/.gitconfig-pro

[includeIf "gitdir:~/workspace/perso/"]
    path = ~/.gitconfig-perso
```

Then:

```ini
# ~/.gitconfig-pro
[user]
    name = Michaël Launay
    email = michael@entreprise.example
```

# 4. The Mental Model: Working Tree, Index, HEAD

Understanding Git becomes much simpler if we distinguish three states.

## 4.1 Working Tree

The **working tree** is what we see and edit on disk.

## 4.2 Index or Staging Area

The **index** contains the version prepared for the next commit.

```bash
git add fichier.py
```

does not mean "send the file". It copies its current state into the index.

## 4.3 HEAD

`HEAD` normally refers to the current branch, which in turn points to the current commit.

```text
working tree  --git add-->  index  --git commit-->  commit
      ^                        ^                       |
      |                        |                       |
      +------ restore ---------+----- restore --------+
```

From a file's perspective, the same commands read as state transitions (diagram rendered by Obsidian, see [[Mermaid pour Obsidian]]):

```mermaid
stateDiagram-v2
    [*] --> Untracked : création du fichier
    Untracked --> Staged : git add
    Staged --> Unmodified : git commit
    Unmodified --> Modified : édition
    Modified --> Staged : git add
    Staged --> Modified : git restore --staged
    Modified --> Unmodified : git restore
    Unmodified --> Untracked : git rm --cached
```

## 4.4 Observing Differences

Unstaged changes:

```bash
git diff
```

Staged changes:

```bash
git diff --staged
```

Difference with a commit:

```bash
git diff HEAD~1 HEAD
```

# 5. Create or Clone a Repository

## 5.1 New Repository

```bash
mkdir mon-projet
cd mon-projet
git init
```

Git does not version directories directly: it versions files. Therefore, an empty directory does not appear in a commit. A `.gitkeep` file is sometimes used conventionally, but **`.gitkeep` has no special meaning for Git**.

Create the first commit:

```bash
printf '# Mon projet\n' > README.md
git add README.md
git commit -m "Initialise le projet"
```

## 5.2 Clone a Repository

```bash
git clone https://example.org/equipe/projet.git
cd projet
```

With SSH:

```bash
git clone git@example.org:equipe/projet.git
```

## 5.3 Examine Remotes

```bash
git remote -v
```

Details:

```bash
git remote show origin
```

# 6. Daily Workflow

## 6.1 Repository State

```bash
git status
```

Compact version:

```bash
git status --short
```

## 6.2 Add Changes

A single file:

```bash
git add src/app.py
```

All relevant changes:

```bash
git add .
```

To select parts of a file:

```bash
git add -p
```

`git add -p` is extremely useful for creating atomic commits.

## 6.3 Create a Commit

```bash
git commit -m "Ajoute la validation des paramètres"
```

A good commit:

- represents a coherent change;
- does not mix unrelated refactoring with a fix;
- has a message explaining the intention;
- ideally passes tests.

## 6.4 Amend the Last Commit

As long as it hasn't been shared:

```bash
git add fichier-oublie.py
git commit --amend
```

This **rewrites** the commit: its identifier changes.

## 6.5 History

```bash
git log
```

Compact view:

```bash
git log --oneline --graph --decorate --all
```

History of a file:

```bash
git log --follow -- chemin/fichier.py
```

## 6.6 Display an Object or Commit

```bash
git show HEAD
```

```bash
git show <commit>
```

## 6.7 Current Commit Hash

```bash
git rev-parse HEAD
```

Short hash:

```bash
git rev-parse --short HEAD
```

# 7. Branches

A Git branch is essentially a **mobile reference to a commit**.

## 7.1 List Branches

```bash
git branch
```

All local and remote branches:

```bash
git branch -a
```

## 7.2 Create a Branch

```bash
git branch feature/auth
```

Then switch to it:

```bash
git switch feature/auth
```

More directly:

```bash
git switch -c feature/auth
```

`git switch` is now preferred over `git checkout` when only switching branches. `checkout` remains available for compatibility and certain advanced use cases.

## 7.3 Rename a Branch

```bash
git branch -m ancien-nom nouveau-nom
```

## 7.4 Delete a Branch

If it has been merged:

```bash
git branch -d feature/auth
```

Force:

```bash
git branch -D feature/auth
```

## 7.5 Detached HEAD

If we run:

```bash
git switch --detach <commit>
```

`HEAD` points directly to a commit. We can explore the history, but a new commit may become difficult to find if no branch is created.

To preserve the work:

```bash
git switch -c sauvegarde-experimentation
```

# 8. Remotes, fetch, pull, and push

## 8.1 `git fetch`

```bash
git fetch origin
```

`fetch` downloads new references and objects without automatically merging the current branch.

It is often the safest command to observe what has changed:

```bash
git log --oneline HEAD..origin/main
```

## 8.2 `git pull`

`git pull` is essentially:

```text
fetch + intégration
```

Depending on configuration, integration can be a merge or a rebase.

To explicitly request a rebase:

```bash
git pull --rebase
```

## 8.3 `git push`

First push of a branch:

```bash
git push -u origin feature/auth
```

Subsequent pushes:

```bash
git push
```

## 8.4 Force Push

After rewriting history, a normal push may be rejected. Prefer:

```bash
git push --force-with-lease
```

over:

```bash
git push --force
```

`--force-with-lease` checks that the remote branch hasn't advanced unexpectedly.

# 9. Merge and Resolve Conflicts

## 9.1 Merge

From the target branch:

```bash
git switch main
git merge feature/auth
```

Git can perform:

- a **fast-forward**: `main` hasn't advanced since the branch was created, the reference is simply moved;
- a merge commit with two parents when both branches have diverged;
- report conflicts.

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    merge feature id: "M"
```

Here `main` has advanced (`E`) while working on `feature`: the merge creates commit `M`, with parents `E` and `D`. To prevent a fast-forward and always create a merge commit: `git merge --no-ff feature`.

## 9.2 Conflicts

A conflicted file typically contains:

```text
│ <<<<<<< HEAD
│ notre version
│ =======
│ autre version
│ >>>>>>> feature/auth
```

Vertical bars `│` are not part of the file: they prevent this course from being mistaken for a conflicting file by Git tools. Everything before `=======` comes from `HEAD` (our branch), and everything after comes from the merged branch; `git diff` during a conflict shows both versions, and `git checkout --ours -- fichier` or `--theirs` allows you to keep one version in full.

After correction:

```bash
git add fichier.py
git commit
```

To abandon the merge:

```bash
git merge --abort
```

## 9.3 Reuse a resolution with rerere

In complex workflows:

```bash
git config --global rerere.enabled true
```

`rerere` stands for *reuse recorded resolution*. Git records certain conflict resolutions and can reapply them during a later rebase or merge.

# 10. Restore and Undo Without Mistakes

`checkout`, `restore`, `reset`, and `revert` are often confused.

## 10.1 Undo an Unstaged Modification

```bash
git restore fichier.py
```

Note: Unstaged modifications are lost.

## 10.2 Unstage Without Losing the File

```bash
git restore --staged fichier.py
```

## 10.3 Restore from a Commit

```bash
git restore --source=HEAD~2 -- fichier.py
```

## 10.4 `git revert`: Undo via a New Commit

For a shared branch, `revert` is often the safest solution:

```bash
git revert <commit>
```

Git creates a new commit that reverses the changes from the targeted commit.

For a sequence of commits:

```bash
git revert HEAD~3..HEAD
```

Always verify the result before pushing.

## 10.5 `git reset`

Move the branch without touching the index or working tree:

```bash
git reset --soft HEAD~1
```

Reset the index as well:

```bash
git reset --mixed HEAD~1
```

Reset index **and working files**:

```bash
git reset --hard HEAD~1
```

`--hard` is destructive for uncommitted changes.

## 10.6 Reflog: The Local Safety Net

Git logs recent reference movements:

```bash
git reflog
```

If we made a bad reset:

```bash
git reset --hard HEAD@{1}
```

The reflog is local and temporary. It is not a backup.

# 11. Stash

Temporarily set aside modifications:

```bash
git stash push -m "WIP formulaire"
```

Include untracked files:

```bash
git stash push -u -m "WIP"
```

List:

```bash
git stash list
```

Reapply without removing the entry:

```bash
git stash apply stash@{0}
```

Reapply and remove the entry:

```bash
git stash pop
```

# 12. Rebase and Cherry-Pick

## 12.1 Rebase

Assume:

```text
A---B---C  main
     \
      D---E  feature
```

On `feature`:

```bash
git rebase main
```

Git replays `D` and `E` on top of `C`:

```text
A---B---C  main
         \
          D'---E'  feature
```

New commits have new identifiers.

## 12.2 Interactive Rebase

```bash
git rebase -i HEAD~5
```

We can, for example:

- `pick`: keep;
- `reword`: modify the message;
- `edit`: modify the commit;
- `squash`: merge with the previous;
- `fixup`: merge while ignoring the message;
- `drop`: remove.

To correct a specific commit without manually editing the list, create a `fixup!` commit and let Git move it:

```bash
git commit --fixup <commit>
git rebase -i --autosquash <commit>~1
```

Git 2.55 introduces `git history fixup <commit>` (experimental), which directly applies the staged changes to an older commit and replays subsequent commits, abandoning the operation in case of conflict rather than leaving a half-done rebase.

Do not rewrite commits already consumed by other collaborators without coordination.

## 12.3 Cherry-Pick

Apply a specific commit to the current branch:

```bash
git cherry-pick <commit>
```

Useful for backporting a fix, but not to be used as a systematic merge strategy.

# 13. Tags and Versions

## 13.1 Light Tag

```bash
git tag v1.2.0
```

## 13.2 Annotated Tag

```bash
git tag -a v1.2.0 -m "Version 1.2.0"
```

Annotated tags have their own Git object and are preferred for releases.

## 13.3 Push Tags

A tag:

```bash
git push origin v1.2.0
```

All tags:

```bash
git push --tags
```

# 14. Find the Source of a Problem

## 14.1 `git blame`

```bash
git blame src/app.py
```

`blame` shows the last commit that touched each line. It is not a tool for assigning "blame" to a person: a refactoring might have replaced the apparent historical author.

## 14.2 Search for a String in History

```bash
git log -S'maFonction' --oneline --all
```

Search by regular expression in diffs:

```bash
git log -G'ancienne_api\(' -p
```

## 14.3 `git bisect`

If a bug is absent in an older commit but present today:

```bash
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
```

Git places us in the middle of the interval. After each test:

```bash
git bisect good
```

or:

```bash
git bisect bad
```

At the end:

```bash
git bisect reset
```

Automation:

```bash
git bisect run ./tests/regression.sh
```

# 15. Rewrite history with `git filter-repo`

Rewriting an entire history changes commit identifiers and must be planned with collaborators.

`git filter-branch` still exists, but its official documentation recommends **not to use it** for new rewrite work. For most use cases, prefer `git filter-repo`.

## 15.1 Install git-filter-repo

Depending on the distribution:

```bash
sudo apt install git-filter-repo
```

Or, in a Python virtual environment, `python -m pip install git-filter-repo` (the project is a single Python script).

Verify:

```bash
git filter-repo --version
```

## 15.2 Extract a subdirectory into a standalone repository

To transform `Notes/` into the root of the new repository:

```bash
git clone --no-local /chemin/vers/depot-source nouveau-depot
cd nouveau-depot
git filter-repo --path Notes/ --path-rename Notes/:
```

Then add the new remote and push explicitly:

```bash
git remote add origin git@example.org:equipe/notes.git
git push -u origin main
```

`git filter-repo --subdirectory-filter Notes` is an equivalent shortcut. This method replaces the older example based on `git filter-branch --subdirectory-filter`; `filter-repo` refuses to work on a repository that isn't a fresh clone, precisely to avoid damaging the original.

## 15.3 Remove a secret from the entire history

**First, revoke the secret.** Rewriting Git alone isn't sufficient if a token has already been exposed.

Then, for example:

```bash
git filter-repo --path config/secret.env --invert-paths
```

After a published rewrite:

- inform all collaborators;
- protect or replace old references;
- properly force the affected branches;
- ask collaborators to reclone or realign their repository.

# 16. Worktrees, sparse-checkout, and partial clones

## 16.1 Worktrees

A worktree allows having multiple branches of the same repository open simultaneously without duplicating the entire object base.

```bash
git worktree add ../projet-hotfix hotfix/urgent
```

List:

```bash
git worktree list
```

Delete:

```bash
git worktree remove ../projet-hotfix
```

Very useful for:

- fixing a release without interrupting development;
- comparing two branches;
- running multiple agents or test environments on separate branches.

## 16.2 Sparse checkout

To materialize only part of a monorepo:

```bash
git sparse-checkout init --cone
git sparse-checkout set backend docs
```

## 16.3 Partial clone

To avoid downloading all blobs immediately:

```bash
git clone --filter=blob:none https://example.org/gros-depot.git
```

Git will retrieve missing objects on demand if the server supports the necessary protocol.

## 16.4 Shallow clone

For certain CI environments:

```bash
git clone --depth=1 https://example.org/projet.git
```

A shallow clone doesn't have the full history. It's therefore unsuitable for certain operations (`bisect`, generating a complete changelog, historical analysis, etc.).

# 17. Submodules and alternatives

## 17.1 Submodule

A submodule records in the main repository **a specific commit of another repository**.

```bash
git submodule add https://example.org/lib.git vendor/lib
```

After clone:

```bash
git submodule update --init --recursive
```

Or directly:

```bash
git clone --recurse-submodules https://example.org/projet.git
```

## 17.2 Limitations

Submodules require understanding that the parent repository doesn't store the branch of the subproject, but a specific commit.

Depending on the need, we may prefer:

- a dependency manager;
- `git subtree`;
- a monorepo;
- a versioned publication of the component.

# 18. `.gitignore` and `.gitattributes`

## 18.1 `.gitignore`

Example:

```gitignore
.venv/
__pycache__/
.env
node_modules/
dist/
*.log
```

`.gitignore` does not stop tracking a file **already versioned**.

To remove it from the index while keeping it locally:

```bash
git rm --cached .env
```

If it contained a secret that was already published, you must also **revoke the secret**, and possibly rewrite the history.

## 18.2 `.gitattributes`

`.gitattributes` allows defining, among other things:

- text/binary treatment;
- line endings;
- diff/merge drivers;
- exported files;
- files managed by **Git LFS** or **Git Xet**.

Example:

```gitattributes
* text=auto
*.sh text eol=lf
*.png binary
*.safetensors filter=lfs diff=lfs merge=lfs -text
```

The last example is precisely the type of rule that Git LFS and Git Xet exploit for large files.

# 19. Git LFS: manage large files

Git is extremely efficient for code and many text files, but directly storing numerous revisions of large binary files causes issues.

Examples:

- ML models (`.safetensors`, `.bin`);
- Large binary or Parquet datasets;
- Videos;
- Archives;
- Disk images;
- Audio files;
- CAD files;
- Heavy graphic assets.

**Git LFS** (*Large File Storage*) keeps a small pointer file in Git, while the heavy content is sent to a separate LFS storage.

## 19.1 Why a large binary is costly in standard Git

Suppose an 8 GiB checkpoint:

```text
checkpoint-v1.safetensors = 8 Gio
checkpoint-v2.safetensors = 8 Gio
checkpoint-v3.safetensors = 8 Gio
```

If versions are different enough that Git compression isn't very effective, the history quickly becomes enormous. Moreover, a full Git clone typically aims to retrieve the history of objects.

LFS separates:

```text
Dépôt Git
  └── pointeur texte de quelques lignes

Serveur Git LFS / stockage objet
  └── contenu binaire réel
```

## 19.2 Installing Git LFS

On Debian/Ubuntu:

```bash
sudo apt install git-lfs
```

User initialization:

```bash
git lfs install
```

Verification:

```bash
git lfs version
```

`git lfs install` configures necessary filters and the `pre-push` hook used by LFS.

## 19.3 Tracking extensions

In a repository:

```bash
git lfs track "*.safetensors"
git lfs track "*.parquet"
git lfs track "*.zip"
```

Observe the result:

```bash
cat .gitattributes
```

We will find lines like:

```gitattributes
*.safetensors filter=lfs diff=lfs merge=lfs -text
*.parquet filter=lfs diff=lfs merge=lfs -text
```

You must **commit `.gitattributes`**:

```bash
git add .gitattributes
git commit -m "Configure Git LFS"
```

The configuration is part of the project.

## 19.4 Adding an LFS file

Then, the workflow remains almost identical:

```bash
git add model.safetensors
git commit -m "Ajoute le checkpoint"
git push
```

The LFS `pre-push` sends the necessary LFS objects to the server before or during the push, depending on the protocol.

## 19.5 What does an LFS pointer look like?

In the Git history, a large file is replaced by a small text close to:

```text
version https://git-lfs.github.com/spec/v1
oid sha256:0123456789abcdef...
size 8589934592
```

The important elements are:

- the pointer format version;
- the OID, usually based on SHA-256 of the content;
- the actual file size.

The Git blob contains this pointer. The heavy content resides elsewhere.

## 19.6 Clean filter, smudge filter, and push hook

LFS integrates with Git through filters:

### Clean

When an LFS-tracked file enters the index:

```text
fichier réel -> filtre clean -> pointeur LFS dans Git
```

### Smudge

During a normal checkout:

```text
pointeur LFS -> filtre smudge -> téléchargement du fichier réel
```

### Pre-push

Before pushing, Git LFS ensures that the necessary objects exist on the remote LFS storage.

This architecture explains why someone who clones without properly installed Git LFS may sometimes see **the pointer text instead of the expected binary file**.

## 19.7 Inspecting LFS files

List files:

```bash
git lfs ls-files
```

Status:

```bash
git lfs status
```

Effective configuration (endpoint, cache, filters):

```bash
git lfs env
```

## 19.8 `fetch`, `pull`, and `checkout`

Download necessary LFS objects:

```bash
git lfs fetch
```

Download and materialize files:

```bash
git lfs pull
```

Materialize from already locally present objects:

```bash
git lfs checkout
```

We can retrieve all references if needed:

```bash
git lfs fetch --all
```

Note: On a very large repository, `--all` may represent a lot of data.

## 19.9 Cloning without immediately downloading all large files

For an administrative operation or a CI that doesn't need assets:

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://example.org/projet.git
```

Then later:

```bash
git lfs pull
```

This can significantly reduce the initial clone cost.

## 19.10 `git lfs track` does not migrate existing history

This is a common confusion.

```bash
git lfs track "*.bin"
```

modifies `.gitattributes`, but does not automatically convert existing versions already present in the history.

For files already present in the current commit:

```bash
git add --renormalize .
git commit -m "Place les binaires existants sous Git LFS"
```

To rewrite history:

```bash
git lfs migrate info
```

Then, after analysis:

```bash
git lfs migrate import --include="*.bin,*.safetensors" --everything
```

This command **rewrites the history**. Therefore, we must coordinate the change and push the rewritten references in a controlled manner.

## 19.11 Migrating by size

We can first inspect:

```bash
git lfs migrate info --everything
```

Git LFS also allows migrating all files exceeding a threshold, regardless of their extension:

```bash
git lfs migrate import --above=100MB --everything
```

`--above` accepts the suffixes `KB`, `MB`, `GB`, and adds the corresponding patterns to `.gitattributes`.

Note: Git LFS does not have a `.gitattributes` rule saying "all files > 100 MB". Tracking rules are based on paths/patterns. Size-based migration is a one-time operation, not a future automatic policy.

## 19.12 Reverting from LFS to Classic Git

To rewrite the entire history:

```bash
git lfs migrate export --everything --include="*.bin"
```

To be reserved for cases where we know the size will become reasonable again.

## 19.13 Cleaning the Local LFS Cache

```bash
git lfs prune
```

This operation removes local LFS objects that are no longer needed according to LFS retention rules.

## 19.14 Integrity Check

```bash
git lfs fsck
```

We can also verify that files that should be pointers are indeed pointers in a CI.

## 19.15 File Locking

Git LFS offers a locking protocol when the server implements it:

```bash
git lfs lock assets/scene.blend
```

List:

```bash
git lfs locks
```

Unlock:

```bash
git lfs unlock assets/scene.blend
```

This mechanism can be useful for binary files that are difficult to merge.

## 19.16 Limitations of Git LFS

Git LFS greatly improves the management of large files, but:

- the content depends on the LFS server;
- quotas and limits depend on the hosting provider;
- the LFS storage must be backed up in addition to the Git repository;
- a minor change in a large file typically creates a **new full file object** on the LFS side;
- all clients and automations must be correctly configured;
- pointers alone are insufficient to restore a project if LFS objects are missing.

The lack of deduplication below the **file** level — one full object per version — is precisely one of the reasons why Hugging Face migrated its Hub to Xet.

# 20. Git Xet and Hugging Face

> [!important]
> The name is **Git Xet** (`git-xet`), not "Git Ext". Xet is the large file storage technology adopted by Hugging Face to replace its historical Git LFS backend.

Hugging Face hosts models and datasets that can contain:

- `safetensors` files several gigabytes in size;
- very close checkpoints;
- large Parquet files;
- sometimes terabyte-sized files.

The traditional Git LFS model becomes costly when a small change to a several-gigabyte file requires transferring a new full file object.

## 20.1 Xet History at Hugging Face

Hugging Face acquired **XetHub in August 2024** to build a backend better suited for AI/ML workloads.

The new backend was deployed in January 2025; by May 2025, Xet became the default storage for new accounts and organizations, and by July 2025, all existing repositories were migrated from Git LFS. The migration was designed to remain compatible with old LFS clients.

In 2026, Hugging Face documentation presents Xet as **the** Hub's storage backend; Git LFS persists only as a compatibility layer.

## 20.2 The Principle: Chunk-Based Deduplication

Git LFS primarily operates at the file level:

```text
checkpoint A : [                 8 Gio                  ]
checkpoint B : [                 8 Gio                  ]
                  ^ 2 Mio réellement modifiés
```

LFS typically needs to store/transfer a new version of the entire file.

Xet splits content into **content-defined chunks** (*Content-Defined Chunking*, CDC):

```text
checkpoint A : [C1][C2][C3][C4][C5][C6][C7][C8]
checkpoint B : [C1][C2][C3][N4][C5][C6][C7][C8]
                             ^
                      chunk réellement nouveau
```

Chunks already present in the Content Addressable Store can be reused. This provides:

- less upload for similar revisions;
- less bandwidth;
- deduplication across files and, at the backend, at scale;
- more efficient workflows for incremental checkpoints and datasets.

The Xet protocol has additional internal structures such as chunks, xorbs, and shards. For using Hugging Face, it is normally not necessary to manipulate them directly.

## 20.3 What Remains in Git

Even with Xet:

```text
Git
 ├── commits
 ├── trees
 ├── branches/tags
 ├── .gitattributes
 └── petits pointeurs pour les gros fichiers

Xet Storage
 └── contenu lourd découpé, dédupliqué et stocké à distance
```

A Hugging Face repository remains **a Git repository** for its history, commits, and references.

## 20.4 Compatibility with the LFS pointer format

A key choice of Hugging Face is to maintain strong compatibility with Git LFS.

Large files in a Git Xet-backed repository continue to be represented in Git by pointers compatible with the Git LFS format. This enables:

- modern clients to use Xet;
- older LFS clients to continue functioning via a bridge;
- a single repository to temporarily contain data stored by both backends.

Therefore, it is necessary to distinguish between:

```text
format du pointeur dans Git
            ≠
backend réel qui conserve les octets
```

## 20.5 Hugging Face's Git LFS Bridge

Hugging Face provides a **Git LFS Bridge**.

When an older client does not know about Xet:

```text
client Git LFS ancien
        |
        v
Git LFS Bridge Hugging Face
        |
        v
reconstruction depuis Xet/CAS
        |
        v
fichier retourné au client
```

For non-Xet-aware LFS clients, Hugging Face can accept the LFS stream and migrate the data in the background.

This mechanism enabled the Hub to migrate without imposing a sudden break for all users.

## 20.6 `git-xet`: Git extension

To use Xet with a standard Git workflow, Hugging Face provides **Git Xet**.

Simplified architecture:

```text
Git
 |
Git LFS / mécanisme de filtre
 |
custom transfer agent git-xet
 |
xet-core
 |
Xet CAS / stockage Hugging Face
```

The Xet specification describes `git-xet` as a **custom transfer agent Git LFS** using the Xet protocol for transfers to the Hub.

In other words, Xet does not discard Git: it integrates into the existing Git/LFS workflow to optimize transport and storage.

## 20.7 Prerequisites for the Hugging Face Git workflow

Hugging Face documentation currently requires:

- Git;
- Git LFS;
- Git Xet to benefit from the Xet protocol with Git.

Installation of `git-xet` (binary provided by the `huggingface/xet-core` repository):

```bash
# Linux ou macOS (amd64, aarch64) : script officiel
curl --proto '=https' --tlsv1.2 -sSf \
    https://raw.githubusercontent.com/huggingface/xet-core/refs/heads/main/git_xet/install.sh | sh

# ou Homebrew / conda-forge
brew install git-xet
conda install -c conda-forge git-xet

# Windows
winget install git-xet
```

The installation script registers the extension; with other methods, conclude with:

```bash
git xet install
```

`git xet install` declares `git-xet` to Git LFS as a *custom transfer agent* named `xet`. During a push or pull, Git LFS announces available agents to the server, and the Hub selects `xet`; transfers are then delegated to `git-xet`. To uninstall: `git xet uninstall` followed by binary removal.

Only 64-bit architectures are supported, for both `git-xet` and `hf_xet`.

Verification:

```bash
git xet --version
```

And also verify LFS:

```bash
git lfs install
git lfs version
```

## 20.8 Cloning a Hugging Face model with Git

Via HTTPS:

```bash
git clone https://huggingface.co/<organisation>/<modele>
```

For a dataset:

```bash
git clone https://huggingface.co/datasets/<organisation>/<dataset>
```

Via SSH, after registering your public key:

```bash
git clone git@hf.co:<organisation>/<modele>
```

With `git-xet` installed, large file transfers can leverage the Xet backend.

## 20.9 Adding a large model to a Hugging Face repository

When a repository is created on Hugging Face, `.gitattributes` typically already contains patterns suited for common ML formats.

Let's verify:

```bash
cat .gitattributes
```

Hugging Face documentation requires tracking with Git Xet any file larger than **10 MB**. For an extension not covered by the provided patterns:

```bash
git xet track "*.mon_extension"
```

which adds the corresponding line `filter=lfs diff=lfs merge=lfs -text` to `.gitattributes`, exactly as `git lfs track`.

The workflow then remains deliberately straightforward:

```bash
cp /chemin/model.safetensors .
git add model.safetensors
git commit -m "Ajoute le modèle entraîné"
git push
```

`git-xet` intercepts the transfer of matching large objects and sends them to Xet Storage.

## 20.10 Why standard Git commands remain unchanged

This is a design goal of Xet:

```bash
git status
git add .
git commit -m "Nouvelle révision"
git push
git pull
```

remain the user-visible workflow.

The complexity of chunking and deduplication remains below the Git level.

## 20.11 Xet with `huggingface_hub`

We do not need to clone a Git repository to use a model or dataset.

Since `huggingface_hub >= 0.32.0`, standard installation also includes **`hf_xet`**, the Python binding to `xet-core`:

```bash
python -m pip install -U huggingface_hub
```

Between versions 0.30.0 and 0.32.0, `hf_xet` had to be installed explicitly (`pip install -U hf-xet`); before 0.30.0, transfers went through the Git LFS Bridge.

Then:

```python
from huggingface_hub import hf_hub_download

path = hf_hub_download(
    repo_id="organisation/modele",
    filename="model.safetensors",
)
print(path)
```

`huggingface_hub` automatically uses `hf_xet` when available.

Libraries such as `transformers` and `datasets`, which rely on `huggingface_hub`, also benefit from this backend when their versions and dependencies are recent enough.

## 20.12 Upload Python

Example:

```python
from huggingface_hub import HfApi

api = HfApi()
api.upload_file(
    path_or_fileobj="model.safetensors",
    path_in_repo="model.safetensors",
    repo_id="organisation/modele",
)
```

With a modern environment, the transfer can use `hf_xet` without changing the application call.

The `hf` command (installed with `huggingface_hub`) offers the same service from the terminal, without a Git clone:

```bash
hf auth login
hf upload organisation/modele model.safetensors
hf upload organisation/dataset ./data --repo-type dataset
```

## 20.13 Local Xet Cache

The Hugging Face cache is typically located under:

```text
~/.cache/huggingface/
```

The Xet cache uses by default:

```text
~/.cache/huggingface/xet/
```

We can move it:

```bash
export HF_XET_CACHE=/volume-rapide/cache-xet
```

More precisely, `HF_XET_CACHE` defaults to `$HF_HOME/xet` and contains two things:

- the **shard cache**, deduplication index of chunks already sent (cap `HF_XET_SHARD_CACHE_SIZE_LIMIT`, 16 GB by default, which allows deduplication against approximately a thousand times that data size);
- the **chunk cache** for downloaded chunks, disabled by default in `hf_xet` (`HF_XET_CHUNK_CACHE_SIZE_BYTES=0`); enabling it is useful when downloading successive revisions of the same model.

## 20.14 High-Performance Mode

On a suitable machine, Hugging Face exposes:

```bash
export HF_XET_HIGH_PERFORMANCE=1
```

This flag significantly increases concurrency, buffer size, and the number of files processed in parallel. Hugging Face reserves this for machines with high bandwidth **and at least 64 GB of RAM**; on a less powerful machine, it can degrade performance.

Without this flag, `xet-core` defaults to **adaptive concurrency**, which adjusts the number of parallel streams based on network conditions: no tuning is required in most cases. To fix concurrency (for benchmarks or constrained networks): `HF_XET_FIXED_DOWNLOAD_CONCURRENCY` and `HF_XET_FIXED_UPLOAD_CONCURRENCY`.

## 20.15 Disable Xet for Diagnostics

To bypass `hf_xet` in Python for diagnostic purposes, set the following environment variable.

```bash
export HF_HUB_DISABLE_XET=1
```

This is mainly a diagnostic or compatibility tool, not the recommended configuration for normal performance.

## 20.16 Old `hf_transfer`

The old variable:

```text
HF_HUB_ENABLE_HF_TRANSFER
```

is now **deprecated**. The Hugging Face Hub is now oriented toward Xet, and `hf_xet` replaces this mechanism for modern transfers.

## 20.17 Git LFS or Git Xet: Comparison

| Feature | Standard Git | Git LFS | Git Xet on Hugging Face |
|---|---|---|---|
| Source code | Excellent | Generally unnecessary | Generally unnecessary |
| Large binary | Poor at large scale | Well-suited | Well-suited |
| Pointer in Git | No | Yes | Yes, LFS-compatible |
| External storage | No | Yes | Yes |
| Primary deduplication | Git objects/compression | File | Content-defined chunks |
| Small change to a large checkpoint | Can be costly | New full object in practice | Only new chunks are transferable |
| Generic ecosystem | Very broad | Very broad | Primarily Xet/Hugging Face |
| Compatibility with old HF clients | — | Yes | LFS bridge |

## 20.18 Concrete Example: Training Checkpoints

Imagine ten 12 GiB checkpoints that differ by a few hundred MiB.

With LFS, each checkpoint is a distinct full object from the file storage perspective.

With Xet:

```text
checkpoint-001 -> chunks A B C D E F
checkpoint-002 -> chunks A B C X E F
checkpoint-003 -> chunks A B C X Y F
```

Common chunks can be reused.

This aligns particularly well with ML artifacts, where many revisions share large identical or similar binary portions.

## 20.19 Xet does not replace good repository practices

Even though the backend supports very large volumes:

- keep a precise `.gitattributes`;
- do not version caches or temporary files;
- never push a token in a model/dataset;
- document formats and licenses;
- use appropriate formats (`safetensors`, Parquet, etc.);
- consider file granularity for repository users;
- do not use Git as a mutable storage when history has no value.

Hugging Face also offers bucket-type storage for certain unversioned needs.

## 20.20 Key Takeaways on Hugging Face

The modern path is:

```text
Historique / refs : Git
Gros fichiers : pointeurs compatibles LFS
Backend Hub : Xet Storage
CLI Git optimisée : git-xet
Python : huggingface_hub + hf_xet
Compatibilité legacy : Git LFS Bridge
```

# 21. Git Authentication and Security

## 21.1 SSH

Create a modern key:

```bash
ssh-keygen -t ed25519 -C "michael@example.net"
```

Only copy the **public key** (`.pub`) to forges. The private key remains secret.

## 21.2 HTTPS and Tokens

Avoid putting a token directly in a URL or a versioned script.

Use:

- credential manager;
- secure helper;
- CI variables/secrets;
- limited-scope, expiring tokens.

## 21.3 Signing Commits with SSH

Git allows using SSH keys to sign commits:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgSign true
```

Depending on the forge, the signing key may be different from the authentication key.

For Git to **verify** these signatures locally, it needs a list of trusted keys (the *allowed signers* file):

```bash
echo "michael@example.net $(cat ~/.ssh/id_ed25519.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
git log --show-signature -1
```

## 21.4 Signing Temporarily

```bash
git commit -S -m "Corrige la validation"
```

Signed tag:

```bash
git tag -s v1.2.0 -m "Version 1.2.0"
```

## 21.5 Never Version a Secret

Examples to avoid:

```text
.env
private_key.pem
service-account.json
access_token.txt
```

Add secrets to `.gitignore`, but remember that `.gitignore` does not protect a secret already committed. Note [[Crash github et publication de clé]] describes a real case of a key accidentally published and the remediation that followed.

If a secret is pushed:

1. **revoke/rotate immediately**;
2. remove its usage;
3. decide whether the history should be cleaned;
4. audit logs and potential forks.

## 21.6 Hooks and Untrusted Repositories

A repository may contain:

- build scripts;
- editor configurations;
- submodules;
- dependencies;
- files designed to trigger external tools.

Do not automatically run scripts from an unknown repository.

Hooks stored in `.git/hooks` are normally not versioned by Git, but a project may configure `core.hooksPath` or provide an installation mechanism. Audit what will be executed.

## 21.7 `safe.directory`

Git has protections against using a repository owned by another user. Do not add:

```bash
git config --global --add safe.directory '*'
```

by reflex. Prefer fixing ownership/permissions or explicitly allowing a trusted path.

## 21.8 TLS

Do not globally disable TLS validation with:

```bash
git config --global http.sslVerify false
```

This disables a fundamental protection against network interception.

For an internal GitLab:

- fix the certificate;
- install the internal CA in the trust store;
- optionally configure a specific CA for the host.

# 22. Performance and Maintenance

## 22.1 Repository Size

```bash
git count-objects -vH
```

## 22.2 Garbage Collection

Git normally runs maintenance automatically. We can request:

```bash
git gc
```

For large repositories, prefer understanding constraints before using aggressive options.

## 22.3 Scheduled Maintenance

Modern Git features:

```bash
git maintenance start
```

This records the repository and schedules tasks (prefetch, commit-graph, incremental repack...) via cron, systemd timers, or launchd; the command fails on a system that doesn't provide any of these. `git maintenance run` executes tasks immediately.

## 22.4 Verification

```bash
git fsck
```

This command checks connectivity and validity of various repository objects.

## 22.5 Bundle for Transport or One-Time Backup

Create a bundle:

```bash
git bundle create projet.bundle --all
```

Verify:

```bash
git bundle verify projet.bundle
```

Clone from the bundle:

```bash
git clone projet.bundle projet-restaure
```

Attention: A Git bundle **does not automatically contain remote Git LFS/Xet objects**. For an LFS repository, we also need to back up the necessary LFS storage.

# 23. Collaboration Strategies

## 23.1 Feature branches

```text
main ----A----------M----
          \        /
feature    B--C---D
```

Simple and suitable for many teams.

## 23.2 Merge commit

Explicitly preserves branch structure.

## 23.3 Squash merge

The forge transforms a pull/merge request into a single commit on the target branch.

Advantage: Compact main history.

Disadvantage: Loss of branch commit granularity in the main history.

## 23.4 Rebase + fast-forward

Produces a linear history:

```text
A---B---C---D---E
```

Requires more discipline in rewriting commits.

## 23.5 Trunk-based development

Short branches, frequent integration, feature flags if necessary. This strategy reduces long-term divergence but requires reliable CI.

## 23.6 Protection of `main`

On a forge, configure according to context:

- Mandatory pull/merge request;
- Approvals;
- Mandatory CI;
- Force push prohibited;
- Signature or origin required if necessary;
- CODEOWNERS rules.

# 24. GitHub and GitLab

GitHub and GitLab do not alter Git's fundamental principles. They add:

- Hosting;
- Code review;
- Issues;
- CI/CD;
- Registry;
- Releases;
- Protection rules;
- Permission management;
- Webhooks/API.

## 24.1 Terminology

GitHub primarily uses **Pull Request**.

GitLab uses **Merge Request**.

The concept is similar: propose a series of commits, discuss them, evaluate in CI, and integrate.

## 24.2 Fork vs branch

A branch belongs to the same repository.

A fork is another repository, typically in a different namespace, with its own history/reference network and can propose a PR/MR to the original repository.

# 25. Exporting or Backing Up Multiple GitLab Repositories

The old course arbitrarily iterated over project IDs and disabled TLS validation. This is not a general good strategy.

Use the paginated API and a token passed via environment variables.

Educational example:

```python
from __future__ import annotations

import os
import subprocess
from pathlib import Path

import requests

GITLAB_URL = os.environ.get("GITLAB_URL", "https://gitlab.example.net")
TOKEN = os.environ["GITLAB_TOKEN"]
DESTINATION = Path(os.environ.get("GITLAB_BACKUP_DIR", "./gitlab-repositories"))

session = requests.Session()
session.headers["PRIVATE-TOKEN"] = TOKEN

DESTINATION.mkdir(parents=True, exist_ok=True)

page = 1
while True:
    response = session.get(
        f"{GITLAB_URL}/api/v4/projects",
        params={
            "membership": "true",
            "per_page": 100,
            "page": page,
            "order_by": "id",
            "sort": "asc",
        },
        timeout=30,
    )
    response.raise_for_status()
    projects = response.json()

    if not projects:
        break

    for project in projects:
        path = DESTINATION / project["path_with_namespace"]
        path.parent.mkdir(parents=True, exist_ok=True)

        if (path / ".git").is_dir():
            subprocess.run(
                ["git", "-C", str(path), "fetch", "--all", "--prune", "--tags"],
                check=True,
            )
        else:
            subprocess.run(
                ["git", "clone", "--mirror", project["ssh_url_to_repo"], str(path)],
                check=True,
            )

    page += 1
```

> [!warning]
> For a truly restorable backup, you must also handle non-Git data: Git LFS objects, packages, registry, issues, wiki, CI variables, artifacts, GitLab database, server configuration, etc. For a self-hosted GitLab instance, native GitLab backup mechanisms are generally more appropriate than a simple clone script.

## 25.1 Authentication

```bash
export GITLAB_URL=https://gitlab.example.net
export GITLAB_TOKEN='...'
python backup_repos.py
```

Avoid hardcoding the token.

# 26. Git on Android with Termux

In Termux:

```bash
pkg update
pkg install git openssh
```

Configure identity:

```bash
git config --global user.name "Notre Nom"
git config --global user.email "nous@example.net"
```

Create an SSH key if necessary:

```bash
ssh-keygen -t ed25519
```

Then clone:

```bash
git clone git@github.com:organisation/projet.git
```

The same branch, commit, pull, and push principles apply.

For repositories containing large LFS/Xet objects, verify the availability and compatibility of corresponding binaries on Android/Termux architecture before choosing this workflow.

# 27. Useful Diagnostic Commands

## 27.1 Where is the repository root?

```bash
git rev-parse --show-toplevel
```

## 27.2 Current branch

```bash
git branch --show-current
```

## 27.3 Remote tracking branch

```bash
git rev-parse --abbrev-ref --symbolic-full-name '@{u}'
```

## 27.4 Tracked files

```bash
git ls-files
```

## 27.5 Why is a file ignored?

```bash
git check-ignore -v chemin/fichier
```

## 27.6 Which attribute applies?

```bash
git check-attr -a -- model.safetensors
```

This command is very useful for diagnosing Git LFS or Git Xet.

## 27.7 Which commit contains a branch?

```bash
git branch --contains <commit>
```

# 28. Practical Aliases

Prefer Git aliases over shell aliases when wanting a portable configuration in `.gitconfig`.

```bash
git config --global alias.st status

git config --global alias.lg "log --graph --decorate --oneline --all"
```

Then:

```bash
git st
git lg
```

A shell alias remains useful for complex pipelines, but you must then understand shell escaping and portability rules.

# 29. Common Errors

## 29.1 "I did `git add`, so my code is saved"

No. `git add` stages the index. A commit still needs to be created, and optionally pushed to another server.

## 29.2 “`git push` backs up my entire PC”

No. It pushes the repository's objects/references, as well as LFS objects via the designated extensions. Ignored/untracked files and external data are not included.

## 29.3 “`git pull` is always safe”

It may produce a merge or rebase and conflicts. `fetch` followed by inspection is often more explicit.

## 29.4 "I can undo a shared commit with `reset --hard` followed by force push"

Technically possible, but often destructive for others. On a shared branch, `revert` is generally preferable.

## 29.5 “`.gitignore` removes a secret from history”

False. It mainly prevents tracking new matching files.

## 29.6 "Git LFS automatically compresses my existing history"

False. `git lfs track` does not rewrite previous commits.

## 29.7 "Xet is a replacement for Git"

False. On Hugging Face, Git retains the history and pointers; Xet optimizes storage/transmission of large content.

## 29.8 "A Hugging Face Xet repository is no longer compatible with Git LFS"

False. Hugging Face designed a bridge and maintains a compatible pointer representation so legacy clients can continue to function.

# 30. Practical Exercises

## Exercise 1 — First Repository

Objective: Master working tree, index, and commit.

1. Create a repository.
2. Add three files.
3. Modify two files.
4. Use `git diff`.
5. Stage only a portion with `git add -p`.
6. Create two atomic commits.
7. Examine the history.

## Exercise 2 — Branches and Merge

1. Create `feature/login`.
2. Make two commits.
3. Modify `main` in another area.
4. Merge.
5. Draw the resulting graph with `git log --graph`.

## Exercise 3 — Controlled Conflict

1. Modify the same line on two branches.
2. Trigger the conflict.
3. Read the markers.
4. Resolve cleanly.
5. Verify the result with tests.

## Exercise 4 — Interactive Rebase

On an unpublished branch:

1. Create five small commits;
2. Use `git rebase -i`;
3. Rename a commit message;
4. Combine two commits;
5. Compare hashes before/after.

## Exercise 5 — Reflog

1. Create three commits;
2. Intentionally run `reset --hard HEAD~2`;
3. Retrieve the commit with `git reflog`;
4. Restore the branch.

Only to be done on a practice repository.

## Exercise 6 — `git bisect`

Create ten commits, one introducing a regression. Write a small test script and use:

```bash
git bisect run ./test.sh
```

to automatically identify the first faulty commit.

## Exercise 7 — Git LFS

In a practice repository:

1. Install Git LFS;
2. Track `*.bin`;
3. Observe `.gitattributes`;
4. Add a file;
5. Display `git lfs ls-files`;
6. Inspect the pointer stored in Git with `git show HEAD:chemin/fichier.bin`;
7. Make a new version;
8. Study `git lfs migrate info` without immediately rewriting history.

## Exercise 8 — Migrating an Old Repository to LFS

On a copy of a test repository:

1. Create multiple commits containing large `.bin` files;
2. Measure with `git count-objects -vH`;
3. Run `git lfs migrate info --everything`;
4. Migrate the `.bin` files;
5. Compare histories and hashes;
6. Explain why team coordination is essential.

## Exercise 9 — Hugging Face + Git Xet

On a test Hugging Face repository:

1. Install Git LFS and Git Xet using official methods;
2. Run `git xet install`;
3. Authenticate (`hf auth login` or registered SSH key on the Hub) and then clone the repository;
4. Read `.gitattributes`;
5. Add a sufficiently large, non-sensitive test file;
6. Commit/push;
7. Verify on the Hub interface that the file is managed as a large object;
8. Modify a small part of the file;
9. Push again and observe transfer metrics/logs if available;
10. Explain the difference compared to a strictly file-level LFS approach.

## TP 10 — `huggingface_hub` + `hf_xet`

Create a Python environment:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -U huggingface_hub
```

Then:

1. Verify the presence of `hf_xet`;
2. Download a public file using `hf_hub_download`;
3. Locate the `hub` and `xet` caches;
4. Compare a second download;
5. Test, in a lab environment, the effect of `HF_HUB_DISABLE_XET=1`;
6. Document the differences without publishing a token.

## TP 11 — Worktree

1. Open `main` in the current directory;
2. Add a worktree on a hotfix branch;
3. Fix and test the hotfix;
4. Return to development without using a stash;
5. Properly delete the worktree.

## TP 12 — Rewriting with filter-repo

On a **copy** of a repository:

1. Create `docs/` and several commits;
2. Extract only `docs/` into a new repository using `git filter-repo`;
3. Verify that the relevant history is preserved;
4. Explain why all hashes change.

# 31. Checklist before pushing

Before `git push`:

- [ ] `git status` shows nothing unexpected;
- [ ] the diff is reviewed;
- [ ] relevant tests pass;
- [ ] no secrets are present;
- [ ] large binaries are handled by LFS/Xet if necessary;
- [ ] `.gitattributes` is versioned;
- [ ] commits are coherent;
- [ ] no unnecessary generated files were added;
- [ ] the branch is up to date according to the team's strategy;
- [ ] a force push, if truly necessary, uses `--force-with-lease`.

# 32. Cheat sheet

| Need | Command |
|---|---|
| Status | `git status` |
| Unstaged diff | `git diff` |
| Staged diff | `git diff --staged` |
| Add in chunks | `git add -p` |
| Commit | `git commit` |
| Branch | `git switch -c nom` |
| Switch branch | `git switch nom` |
| Restore file | `git restore fichier` |
| Unstage | `git restore --staged fichier` |
| Fetch without merging | `git fetch` |
| Update via rebase | `git pull --rebase` |
| Merge | `git merge branche` |
| Rebase | `git rebase main` |
| Undo shared commit | `git revert <commit>` |
| Find lost commit | `git reflog` |
| Diagnose regression | `git bisect` |
| Worktrees | `git worktree` |
| Mass rewriting | `git filter-repo` |
| Initialize LFS | `git lfs install` |
| Track in LFS | `git lfs track "*.ext"` |
| List LFS objects | `git lfs ls-files` |
| Initialize Git Xet | `git xet install` |
| Track in Xet (Hugging Face) | `git xet track "*.ext"` |
| Fix old commit | `git commit --fixup <commit>` followed by `git rebase -i --autosquash` |
| Check attributes | `git check-attr -a -- fichier` |

# 33. Sources and documentation

## Git

- Git: <https://git-scm.com/docs>
- Pro Git: <https://git-scm.com/book/>
- Git Breaking changes: <https://git-scm.com/docs/BreakingChanges>
- Git 2.55 highlights (GitHub Blog): <https://github.blog/open-source/git/highlights-from-git-2-55/>

## Git LFS

- Git LFS website: <https://git-lfs.com/>
- Git LFS project and documentation: <https://github.com/git-lfs/git-lfs>
- `git lfs migrate`: Git LFS project documentation

## History rewriting

- `git-filter-repo`: <https://github.com/newren/git-filter-repo>
- Git documentation on history rewriting: <https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History>

## Hugging Face and Xet

- Xet Storage: <https://huggingface.co/docs/hub/xet/index>
- Using Xet: <https://huggingface.co/docs/hub/xet/using-xet-storage>
- Git LFS Compatibility: <https://huggingface.co/docs/hub/xet/legacy-git-lfs>
- Hugging Face Repositories: <https://huggingface.co/docs/hub/repositories>
- Xet Protocol Specification: <https://huggingface.co/docs/xet/index>
- `git-xet` (repository `xet-core`): <https://github.com/huggingface/xet-core/tree/main/git_xet>
- Environment variables `hf_xet`: <https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables>
- Migrating the Hub from LFS to Xet: <https://huggingface.co/blog/migrating-the-hub-to-xet>

# 34. Conclusion

Git is much more than a series of commands like `add`, `commit`, `pull`, and `push`. To use it confidently, we must understand:

1. the commit graph and references;
2. the difference between working tree, index, and `HEAD`;
3. the consequences of rewriting history;
4. the separation between Git and hosting platforms;
5. the specific management of large files.

For traditional software development, Git remains the core of versioning. For large binaries, **Git LFS** externalizes the content while keeping versioned pointers. For Hugging Face's AI workloads, **Git Xet** takes this idea further by adding chunk-based deduplication while maintaining compatibility with the Git/LFS workflow.

The right approach is therefore not to seek a single command, but to choose the appropriate level:

```text
code et historique        -> Git
collaboration             -> GitHub/GitLab/Hugging Face/etc.
gros binaires génériques  -> Git LFS
gros artefacts HF/IA      -> Git Xet / hf_xet
secrets                   -> gestionnaire de secrets, jamais Git
sauvegarde                -> stratégie dédiée, pas seulement un remote Git
```
