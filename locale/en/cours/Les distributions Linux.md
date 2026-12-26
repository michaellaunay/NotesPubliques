---
schema_version: 1
uid: 01M02EX5BAT2F3HESVRXC62ZC0
titre: Linux distributions
aliases:
- Distributions GNU/Linux
- Choisir une distribution Linux
- Familles de distributions Linux
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- gnu-linux
- distributions
- administration-systeme
- gestion-paquets
resume: Reference course to understand what a Linux distribution is, its components, the major families Debian, Fedora/RHEL, SUSE, Arch, Gentoo, Alpine, and NixOS, release models, and the criteria for selecting a distribution suitable for a workstation, server, container, or specialized system.
niveau: debutant
prerequis:
- '[[GNULinux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-04-24
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5BAG2AX7CXR366J8BBE
empreinte_source: 79b8bfdd58d012e95e6713c4ed03fe3d
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 03 — Les distributions|3]].

# Linux Distributions

> [!abstract] Objective
> Understand **what truly differentiates two Linux distributions**, recognize the main families, read a support cycle, choose an update model, and select a distribution consistent with a practical use case rather than based on popularity rankings.

See also: [[GNULinux]], [[Historique Linux]], [[Installation Ubuntu]], [[Initialisation système et des services]], [[Sécurité avancée sous Linux]], [[Docker]], [[WSL2]].

> [!important] Core Idea
> A Linux distribution is not merely "Linux with a different desktop." It assembles a **kernel**, a user space, a C library, a package manager, repositories, a security policy, an installer, an initialization system, configuration choices, and most importantly, a **maintenance policy**.

# 1. Linux, GNU/Linux, and Distribution: Don't Confuse Them

## 1.1 Linux is First and Foremost a Kernel

Linux provides, among other things:

- process scheduling;
- virtual memory;
- drivers;
- file systems;
- network stack;
- namespaces;
- cgroups;
- system interfaces exposed to programs.

A kernel alone does not constitute a usable system for a person.

## 1.2 A Distribution Assembles a System

A typical distribution adds around the kernel:

```text
applications
    │
outils utilisateur et bibliothèques
    │
gestionnaire de paquets + dépôts
    │
services + init + politiques de sécurité
    │
libc + espace utilisateur de base
    │
noyau Linux
    │
matériel
```

Distributions then decide:

- which versions to package;
- which patches to backport;
- how long to maintain a version;
- when to introduce breaking changes;
- which repositories to enable;
- how to publish security updates;
- which architectures to support;
- which components to install by default.

## 1.3 BSD Is Not a "Linux Distribution"

FreeBSD, OpenBSD, and NetBSD are complete Unix-type systems possessing their own kernel and their own base user space.

One can therefore speak of a **software distribution** in the generic sense, but not of a "Linux distribution" for a BSD system.

> [!warning] Phrase to Avoid
> "A distribution is a set of software provided with a Linux or BSD kernel" mixes two different families. In this course, **Linux distribution** means a system built around the Linux kernel.

# 2. What Truly Characterizes a Distribution

Comparing two distributions requires more than comparing their wallpapers.

## 2.1 The Package Manager

The package manager knows how to:

- install;
- update;
- remove;
- resolve dependencies;
- verify signatures;
- query metadata;
- manage repositories.

Examples:

| Family | Format / Technology | Common High-Level Tool |
|---|---|---|
| Debian / Ubuntu | `.deb`, `dpkg` | `apt` |
| Fedora / RHEL | RPM | `dnf` |
| openSUSE | RPM | `zypper` |
| Arch | `pkg.tar.zst` package | `pacman` |
| Alpine | `.apk` | `apk` |
| Gentoo | ebuilds / Portage | `emerge` |
| NixOS | Nix store | `nix`, NixOS configuration |

## 2.2 Repositories

A repository is not simply a folder of files.

It typically contains:

- packages;
- metadata;
- dependencies;
- signatures;
- sometimes multiple channels or branches;
- promotion policies between development, testing, and stable.

A distribution is therefore also a **large-scale continuous integration pipeline**.

## 2.3 The Patch Policy

Two distributions may announce the same major version of a software while providing different security levels.

A stable distribution may keep an older version number and backport a patch:

```text
version upstream récente
        │
        ├── nouvelles fonctions
        ├── changements de comportement
        └── correctifs

version distribution stable
        │
        └── certains correctifs rétroportés
            sans adopter toutes les nouveautés
```

> [!important]
> Judging the security of a package solely based on its upstream version number is often a mistake on Debian, Ubuntu LTS, or RHEL.

## 2.4 The Release Cycle

Three major models often appear.

### Periodic stable release

Examples: Debian stable, Ubuntu, Fedora, RHEL, openSUSE Leap, Alpine stable, NixOS stable.

A specific version is installed and then maintained for a defined period.

### Rolling release

Examples: Arch Linux, openSUSE Tumbleweed, Gentoo.

The system continuously receives new package versions.

### Atomic image or system

Examples: Fedora Atomic Desktops, Fedora CoreOS, Ubuntu Core, Flatcar, some Kubernetes platforms.

The update unit tends to become a **consistent system image**, with easier rollback and fewer direct mutations of the base.

# 3. Stable does not mean "old" and rolling does not mean "unstable"

## 3.1 Two meanings of the word stable

The word can refer to:

1. software that crashes rarely;
2. a platform where interfaces and versions change little.

Enterprise distributions primarily seek the second meaning.

## 3.2 The fundamental trade-off

```text
nouveauté ─────────────────────────────►

RHEL/Debian stable     Fedora      Arch/Tumbleweed
    stabilité API      compromis      fraîcheur
```

This representation remains simplified: each project has its own testing and maintenance model.

# 4. Upstream, downstream, and derivatives

## 4.1 Upstream

An upstream project is a source located upstream in the development chain.

Example:

```text
Linux kernel
Python
OpenSSL
GNOME
KDE
PostgreSQL
```

Distributions take upstream versions, integrate them, sometimes fix them, and build packages.

## 4.2 Downstream

A derivative distribution reuses all or part of another distribution.

Simplified example:

```text
Debian
  └── Ubuntu
        ├── Linux Mint (édition Ubuntu)
        └── nombreuses dérivées
```

But "derivative" does not mean "copy without value." A derivative can change:

- the installer;
- the repositories;
- the desktop environment;
- support cycles;
- patches;
- administration tools;
- commercial services.

# 5. The Debian family

## 5.1 Debian

Debian is a general-purpose community distribution with a strong culture of stability and multi-platform architecture.

As of August 2026:

- the stable version is **Debian 13 "trixie"**;
- Debian 13.6 was released on July 11, 2026;
- `forky` is the testing branch;
- `sid` remains the unstable branch.

The project announces a five-year cycle for Debian 13: full Debian support followed by LTS.

### Basic commands

```bash
sudo apt update
sudo apt upgrade
```

Search:

```bash
apt search nginx
```

Information:

```bash
apt show nginx
```

Installed packages:

```bash
apt list --installed
```

Low-level tool:

```bash
dpkg -l
```

### Typical strengths

- abundant documentation;
- stability;
- large number of packages;
- multiple architectures;
- excellent server base;
- community governance;
- highly documented package policies.

### Points to consider

- versions may be less recent in stable;
- understanding branches is necessary before mixing repositories;
- avoid turning a stable system into an uncontrolled mix of stable/testing/unstable.

> [!warning]
> Adding a repository intended for another Debian version or another distribution can lead to inconsistent dependency resolution.

# 6. Ubuntu and its variants

Ubuntu is derived from Debian but has:

- its own repositories;
- its own schedule;
- its own images;
- Canonical's integration choices;
- a distinct LTS support.

As of August 31, 2026, the current LTS version is **Ubuntu 26.04.1 LTS "Resolute Raccoon"**, released on August 27, 2026.

## 6.1 LTS and intermediate versions

LTS versions are intended for installations seeking a long support horizon.

Intermediate versions follow a faster cycle.

> [!tip]
> For a server that should not be frequently reinstalled, an LTS version is generally more consistent than an intermediate version.

## 6.2 Ubuntu Desktop and Ubuntu Server

These are not radically different distributions.

They share the same foundations and repositories, but their default images and package sets differ.

A server can receive a graphical interface; a desktop can host server services.

## 6.3 Official flavors

Ubuntu publishes several desktop variants, for example:

- Kubuntu;
- Xubuntu;
- Lubuntu;
- Ubuntu Studio;
- Ubuntu Cinnamon;
- Ubuntu Budgie;
- Edubuntu.

The kernel and base remain Ubuntu; the environment and some default choices change.

# 7. Linux Mint

Linux Mint is primarily aimed at the desktop.

The main variant is built on Ubuntu LTS; LMDE uses Debian as its base.

Its distinguishing features include:

- Cinnamon;
- integrated graphical tools;
- a conservative desktop experience;
- a generally smooth transition for users coming from Windows.

> [!note]
> It is more useful to choose Mint for its desktop experience rather than considering it as a separate server platform.

# 8. Fedora: A Community Distribution Upstream of RHEL

Fedora is a fast-paced community distribution, sponsored by Red Hat but governed by the Fedora Project.

**Fedora Linux 44** was released on April 28, 2026.

It serves as a testing ground for technologies that may later join the Enterprise Linux ecosystem.

## 8.1 Correcting a Common Misconception

The relationship is not:

```text
RHEL → Fedora
```

The flow is rather:

```text
projets upstream
      │
      ▼
Fedora / Rawhide / ELN
      │
      ▼
CentOS Stream
      │
      ▼
RHEL
```

The actual diagram is more complex, but it correctly illustrates the general direction of development.

## 8.2 Package Management

```bash
sudo dnf upgrade --refresh
```

Install:

```bash
sudo dnf install podman
```

Search:

```bash
dnf search podman
```

## 8.3 Fedora Workstation

Fedora Workstation targets modern development and desktop environments.

It quickly adopts:

- new kernels;
- recent GNOME;
- up-to-date toolchains;
- recent systemd features;
- PipeWire;
- Wayland;
- container technologies.

## 8.4 Fedora Atomic Desktops

Atomic Desktops offer an atomic base with variants such as:

- Silverblue;
- Kinoite;
- Sway Atomic;
- Budgie Atomic;
- COSMIC Atomic.

The approach encourages:

- transactional system base;
- Flatpak applications;
- isolated development in containers/toolboxes;
- system rollback.

# 9. RHEL: Enterprise Linux

Red Hat Enterprise Linux is a commercial enterprise-oriented distribution.

As of August 2026:

- **RHEL 10.2** has been available since May 19, 2026;
- RHEL 9.8 is also maintained in the 9 branch.

RHEL prioritizes:

- long lifecycles;
- hardware and software certification;
- compatibility;
- vendor support;
- backported fixes;
- SELinux;
- administration and compliance tools.

> [!important]
> In an enterprise environment, the value of RHEL is not limited to the contents of RPMs. The support contract, certifications, and lifecycle commitments are part of the product.

# 10. CentOS: Understanding the Model Change

## 10.1 Historical CentOS Linux

Historically, CentOS Linux rebuilt RHEL source code and produced a distribution positioned **after RHEL**.

This model is no longer in use.

It is no longer appropriate to write in 2026:

> "For a server: CentOS"

without specifying what is being referred to.

## 10.2 CentOS Stream

CentOS Stream is a distribution built by RHEL engineers and serves as the main branch from which minor RHEL versions are created.

**CentOS Stream 10** is the current generation and should be maintained approximately until 2030.

The simplified flow is:

```text
Fedora
  │
  ▼
CentOS Stream
  │
  ▼
RHEL
```

CentOS Stream enables:

- seeing what is coming in the next minor RHEL;
- contributing before RHEL integration;
- developing Enterprise Linux SIGs and components.

# 11. Rocky Linux and AlmaLinux

Rocky Linux and AlmaLinux provide community-driven Enterprise Linux-compatible systems for the RHEL ecosystem.

As of August 2026:

- Rocky Linux 10.2 is the current version of the 10 branch;
- AlmaLinux OS 10.2 is also available.

## 11.1 Why Choose Them?

Typical use cases:

- infrastructure seeking Enterprise Linux compatibility;
- software certified or designed for the RHEL ecosystem;
- need for a community base;
- migration from the old CentOS Linux.

## 11.2 Do not confuse with CentOS Stream

```text
CentOS Stream : en amont immédiat de RHEL mineur
Rocky/Alma    : distributions Enterprise Linux compatibles
```

Their project goals and build policies are not identical.

# 12. The SUSE family

## 12.1 openSUSE Tumbleweed

Tumbleweed is a rolling release.

It targets recent, continuously integrated, and tested packages.

It is well-suited for:

- technical workstations;
- developers;
- users wanting an integrated rolling release;
- people who appreciate the YaST/zypper ecosystem.

## 12.2 openSUSE Leap

Leap follows a stable release model.

**Leap 16.0** is the current generation as of 2026.

## 12.3 SUSE Linux Enterprise

SUSE Linux Enterprise is the commercial enterprise offering.

Therefore, it should not be written simply as "SUSE" to refer indistinctly to openSUSE and the enterprise product.

## 12.4 Zypper

Update metadata:

```bash
sudo zypper refresh
```

Update:

```bash
sudo zypper update
```

Install:

```bash
sudo zypper install nginx
```

Search:

```bash
zypper search nginx
```

# 13. Arch Linux

Arch Linux is an independent, minimalist distribution in terms of its choices, aimed at users who want to understand and control their system.

It follows a **rolling release**.

## 13.1 Minimal installation

The base installation provides few decisions in place of the administrator.

This means:

- more control;
- more documentation reading;
- more responsibility during updates.

## 13.2 Pacman

Use this command to synchronize the package databases and update all installed packages.

```bash
sudo pacman -Syu
```

Install:

```bash
sudo pacman -S nginx
```

Search:

```bash
pacman -Ss nginx
```

## 13.3 Avoid partial updates

Arch is designed to keep the system consistent by updating everything.

Avoid operations that update a package without synchronizing the expected dependencies.

## 13.4 AUR

The Arch User Repository contains community-provided `PKGBUILD`s.

> [!warning]
> The AUR is not the official binary package repository for Arch. A `PKGBUILD` is community-provided build code: it must be read and understood before execution.

# 14. EndeavourOS and Manjaro

These distributions make the Arch ecosystem more accessible, but should not be described as "Arch with an installer" without nuance.

They make their own decisions regarding:

- repositories;
- schedule;
- tools;
- configuration;
- user experience.

Therefore, a problem on a derivative is not always reproducible on Arch itself.

# 15. Gentoo

Gentoo is a highly configurable rolling distribution built around Portage.

## 15.1 Portage and ebuilds

Portage describes how to build and install packages.

Synchronization:

```bash
sudo emerge --sync
```

Update the world:

```bash
sudo emerge --ask --verbose --update --deep --newuse @world
```

## 15.2 USE flags

USE flags allow enabling or disabling certain features during build.

Conceptual example:

```text
package A
  ├── support X
  ├── support Y
  └── support Z
```

The user can choose certain features according to their local policy.

## 15.3 Compilation: avoid the myth

Gentoo should not be summarized as:

> "you compile everything so it's faster"

The main interest lies rather in:

- control;
- customization;
- understanding the system;
- feature policy;
- flexibility of versions and profiles.

The performance gains from specific compilation are often much less significant than differences in software architecture or algorithm.

## 15.4 Init

Gentoo can be used with OpenRC or systemd depending on the chosen profile.

# 16. Alpine Linux

Alpine Linux aims for a simple, small, and security-oriented system.

**Alpine 3.24** is the stable branch released in June 2026.

## 16.1 Two major differences

Alpine traditionally uses:

- **musl** instead of glibc;
- **BusyBox** for many core utilities;
- **OpenRC** as the default init.

These choices reduce the footprint but have compatibility consequences.

## 16.2 APK

```bash
sudo apk update
sudo apk upgrade
```

Install:

```bash
sudo apk add nginx
```

## 16.3 Alpine and containers

Alpine is popular for small container images.

But "smaller" does not automatically mean "better."

Before choosing Alpine for an image:

- verify musl compatibility;
- measure build time;
- check available Python wheels;
- evaluate the need to compile native dependencies;
- compare with a `*-slim` image based on Debian.

> [!example]
> An Alpine Python image can become more complex than a Debian slim image if multiple dependencies require glibc or need to be compiled in C/Rust.

# 17. NixOS

NixOS adopts a declarative and reproducible approach.

**NixOS 26.05 "Yarara"** was released on May 30, 2026.

## 17.1 Core Idea

Instead of incrementally modifying the machine with a sequence of imperative commands, one describes the desired state.

Simplified example:

```nix
{ config, pkgs, ... }:
{
  services.openssh.enable = true;
  environment.systemPackages = with pkgs; [
    git
    vim
  ];
}
```

Then the system builds a new generation.

## 17.2 Advantages

- versionable configuration;
- rollback;
- coexistence of versions;
- reproducibility;
- declarative description of the system.

## 17.3 Learning Curve

NixOS requires learning:

- the Nix language;
- the store `/nix/store`;
- derivations;
- modules;
- flakes according to the workflow;
- a different logic from traditional FHS.

# 18. Slackware

Slackware is one of the oldest still-active Linux distributions.

Calling it a "somewhat crazy project" provides no technical information.

It historically stands out for:

- simple design;
- proximity to upstream software;
- fairly traditional configuration;
- little implicit automation.

It appeals mainly to users seeking this specific philosophy; it is not a technical category in itself.

# 19. Kali Linux

Kali Linux is intended for penetration testing and offensive security.

It is not a general recommendation for learning Linux on a daily basis.

> [!warning]
> Installing Kali as a primary workstation "because it contains hacking tools" is generally a poor way to learn Linux administration or cybersecurity.

It is often more appropriate to:

- use a general-purpose distribution;
- run Kali in a VM;
- or use an isolated lab environment.

# 20. Specialized Distributions

## 20.1 Fedora CoreOS

A minimal, automatically updated system, designed especially for containerized workloads.

## 20.2 Flatcar Container Linux

A container-oriented system with automatic updates.

## 20.3 Talos Linux

A Kubernetes-specialized system managed via API, which strongly challenges the traditional general-purpose server model with interactive shell.

## 20.4 Ubuntu Core

A transactional system for devices, edge, and IoT, based on snaps.

## 20.5 OpenWrt

A Linux distribution for routers and embedded network devices.

## 20.6 Raspberry Pi OS

A distribution built for Raspberry Pi, derived from Debian.

# 21. Android, ChromeOS, and Embedded Linux

## 21.1 Android uses the Linux kernel

Android uses Linux but does not constitute a standard GNU/Linux distribution.

Its user space, application framework, and security model differ.

## 21.2 ChromeOS

ChromeOS also uses Linux in its architecture, but its OS model, update process, and application model are specific.

## 21.3 Yocto Project

Yocto is not a public distribution to install as-is.

It is a set of tools for building custom embedded Linux systems.

# 22. The Initialization System

The choice of distribution often influences the init.

| Distribution | Current Init |
|---|---|
| Debian | systemd |
| Ubuntu | systemd |
| Fedora | systemd |
| RHEL | systemd |
| openSUSE | systemd |
| Arch | systemd |
| Alpine | OpenRC |
| Gentoo | OpenRC or systemd |
| NixOS | systemd |

See [[Initialisation système et des services]].

# 23. libc: glibc and musl

The C library is an essential component of the user space.

The majority of general-purpose distributions use **glibc**.

Alpine primarily uses **musl**.

Possible consequences:

- binary compatibility;
- availability of precompiled packages;
- behavior of certain libraries;
- size;
- DNS resolution;
- compilation of native dependencies.

# 24. Security: the distribution defines a policy

Security does not depend solely on the kernel.

A distribution provides:

- security teams;
- CVE advisories;
- patch repositories;
- compilation policies;
- MAC mechanisms;
- hardening settings;
- support cycle.

## 24.1 SELinux

Fedora and RHEL place SELinux at the center of their mandatory access control policy.

## 24.2 AppArmor

Ubuntu widely uses AppArmor.

## 24.3 Do not disable the mechanism to "solve" an issue

Bad approach:

```bash
# désactiver SELinux ou AppArmor sans diagnostic
```

Better approach:

1. read the logs;
2. understand the denied rule;
3. fix the policy or deployment;
4. keep security controls if possible.

# 25. Hardware architectures

A distribution can support:

- x86-64;
- ARM64/AArch64;
- RISC-V;
- IBM POWER;
- IBM Z;
- other architectures depending on the project.

Do not assume that a distribution available on PC is officially available on all architectures.

Notable example: Debian 13 officially supports `riscv64` at release.

# 26. Desktop: choose the ecosystem first

For a workstation, consider:

- hardware compatibility;
- GPU;
- desktop environment;
- update frequency;
- application support;
- Flatpak;
- gaming;
- proprietary drivers if needed;
- Secure Boot;
- support duration.

## 26.1 GNOME

Often associated with Fedora Workstation and Ubuntu.

## 26.2 KDE Plasma

Available on many distributions, notably Fedora KDE, Kubuntu, openSUSE, and Arch.

## 26.3 The desktop environment does not define the distribution

You can install KDE on Debian or GNOME on Arch.

Therefore, the choice of a distribution should not be based solely on a screenshot.

# 27. Server: criteria change

For a server, one often prioritizes:

- support duration;
- patch cadence;
- stability of interfaces;
- documentation;
- automation;
- compliance;
- vendor support;
- package availability;
- compatibility with cloud platform.

Common choices:

```text
Debian stable
Ubuntu LTS
RHEL
Rocky Linux
AlmaLinux
SUSE Linux Enterprise
```

CentOS Stream can be an excellent choice when its upstream positioning relative to RHEL matches the need, but it does not automatically replace the old CentOS Linux in all contexts.

# 28. Software development

A developer may seek:

- recent toolchains;
- containers;
- IDE;
- drivers;
- libraries;
- documentation;
- reproducibility.

Possible profiles:

| Need | Possible choices |
|---|---|
| rapid new features | Fedora, Arch, Tumbleweed |
| very stable base | Debian stable, Ubuntu LTS |
| RHEL environment | Fedora/CentOS Stream/RHEL/Rocky/Alma depending on target |
| declarative reproducibility | NixOS |
| fine-grained source control | Gentoo |

# 29. Containers: do not choose like a VM

A container image typically does not contain:

- a full kernel;
- a standard boot;
- all services of a server;
- a full init system.

The kernel is provided by the host.

An "Ubuntu image" in Docker primarily means:

```text
espace utilisateur Ubuntu
+
paquets Ubuntu
+
libc Ubuntu
```

and not a full Ubuntu VM.

# 30. Host distribution and container distribution can differ

You can run:

```text
hôte Fedora
  └── conteneur Debian

hôte Ubuntu
  └── conteneur Alpine

hôte RHEL
  └── conteneur UBI
```

provided that the necessary architectures and system calls are compatible with the host kernel.

# 31. Universal Base Image (UBI)

Red Hat provides UBI images designed to build containers compatible with the RHEL ecosystem.

They may be relevant when:

- the target application uses OpenShift/RHEL;
- an enterprise environment requires this chain;
- you want a well-defined RPM base.

# 32. WSL

WSL allows installing different Linux distributions under Windows.

The choice remains important:

- Ubuntu for common documentation and integration;
- Debian for a lightweight base;
- other distributions as needed.

See [[WSL2]].

# 33. Cloud

In the cloud, choosing a distribution also involves:

- availability of official images;
- cloud agent;
- vendor support;
- optimized kernel;
- security;
- IAM integration;
- automatic updates;
- marketplace and licensing.

A custom-built image from a local ISO is not always equivalent to an official cloud image.

# 34. Immutable, image-based, and atomic

Modern distributions explore models where `/usr` or the base system is less mutable.

Objectives:

- atomic updates;
- rollback;
- reduced drift;
- reproducibility;
- separation of system and applications.

Conceptual example:

```text
base système versionnée
      │
      ├── Flatpak pour applications GUI
      ├── conteneur de développement
      └── données utilisateur séparées
```

# 35. Flatpak, Snap, and AppImage do not replace the distribution

These technologies distribute applications, but the distribution remains responsible for many elements:

- kernel;
- boot;
- drivers;
- systemd/OpenRC;
- networking;
- security;
- system libraries;
- base updates.

# 36. How to read a support cycle

Do not only consider the release date.

Look for:

- end of standard support;
- end of security support;
- possible LTS;
- possible paid support;
- duration of minor versions;
- version upgrade policy.

# 37. Point release

A point release such as Debian 13.6 or Ubuntu 26.04.1 does not necessarily mean a new full generation.

It may provide:

- updated installation media;
- cumulative fixes;
- improved hardware support;
- bug fixes.

Always read the project's specific policy.

# 38. Why the kernel version number is not enough

Two distributions may use:

```text
Linux 6.12
```

but with:

- different configurations;
- different patches;
- different backports;
- different modules enabled;
- different support policies.

Comparing only `uname -r` is therefore insufficient.

# 39. Identify your distribution

The most useful de facto standard is `/etc/os-release`.

```bash
cat /etc/os-release
```

Example fields:

```text
NAME=
ID=
VERSION_ID=
VERSION_CODENAME=
ID_LIKE=
```

From a script:

```bash
. /etc/os-release
printf '%s %s\n' "$ID" "$VERSION_ID"
```

> [!warning]
> `lsb_release` is not installed everywhere, and LSB is no longer the universal standard one might imagine from its name.

# 40. Detect the package family

```bash
command -v apt
command -v dnf
command -v zypper
command -v pacman
command -v apk
command -v emerge
command -v nix
```

But avoid writing complex scripts solely based on this detection if the deployment tool already knows how to target the platform.

# 41. `uname` does not indicate the distribution

```bash
uname -a
```

primarily informs about the kernel and machine.

It does not allow concluding:

```text
"c'est Ubuntu"
```

For that, read `/etc/os-release`.

# 42. Installing a package: practical comparison

## Debian / Ubuntu

```bash
sudo apt update
sudo apt install curl
```

## Fedora / RHEL / Rocky / Alma

```bash
sudo dnf install curl
```

## openSUSE

```bash
sudo zypper install curl
```

## Arch

```bash
sudo pacman -S curl
```

## Alpine

```bash
sudo apk add curl
```

## Gentoo

```bash
sudo emerge --ask net-misc/curl
```

# 43. Find which package a file belongs to

## Debian

Installed file:

```bash
dpkg -S /usr/bin/ssh
```

## RPM

```bash
rpm -qf /usr/bin/ssh
```

## Arch

```bash
pacman -Qo /usr/bin/ssh
```

These commands are very useful for diagnostics.

# 44. Inspect installed packages

## Debian

```bash
dpkg -l
```

## RPM

```bash
rpm -qa
```

## Arch

```bash
pacman -Q
```

## Alpine

```bash
apk info
```

# 45. Third-party repositories: main source of system debt

A third-party repository may be legitimate, but it increases the trust surface.

Questions to ask:

- who signs the packages?
- for which distribution version?
- what maintenance schedule?
- what happens during a version upgrade?
- does this repository replace base packages?

# 46. Do not blindly run `curl | sh`

A modern installation procedure must be evaluated.

Before:

```bash
curl -fsSL https://example.invalid/install.sh | sh
```

prefer at least:

```bash
curl -fsSLO https://example.invalid/install.sh
less install.sh
```

then verify:

- source;
- signature or checksum;
- content;
- requested privileges.

# 47. Repository keys

Old practices of adding keys globally without trust separation should be avoided.

On modern distributions, prefer mechanisms documented by the distribution for:

- dedicated keyrings;
- `signed-by` on APT side;
- keys associated with a specific repository;
- rotation and revocation.

# 48. Why "the best distribution" doesn't exist

A distribution optimizes a set of constraints.

Example:

```text
priorité            choix plausible
────────────────────────────────────────
long support        RHEL / Ubuntu LTS / Debian / SLE
nouveauté desktop   Fedora / Tumbleweed / Arch
minimal conteneur   Alpine / Debian slim / UBI minimal
reproductibilité    NixOS
personnalisation    Gentoo / Arch
apprentissage       Debian / Ubuntu / Fedora / Arch selon objectif
```

# 49. Choosing to learn Linux

To learn general Linux administration, choose a distribution that is:

- well-documented;
- sufficiently standard;
- with a large community;
- close to the target environment.

Examples:

```text
Debian
Ubuntu
Fedora
```

Arch is excellent for understanding the system if the learner accepts a more manual installation.

# 50. Choosing a distribution to learn enterprise Linux

To learn about Enterprise Linux, consider how these distributions fit together.

```text
Fedora → nouveautés et développement
CentOS Stream → préfiguration RHEL
RHEL → produit supporté
Rocky/Alma → variantes communautaires Enterprise Linux
```

# 51. Choosing for a homelab

A homelab can use:

- Debian stable;
- Ubuntu Server LTS;
- Rocky/Alma;
- Fedora Server;
- NixOS;
- Proxmox VE for the virtualization layer, which itself is based on Debian.

The right choice often depends more on the learning objective than on an absolute ranking.

# 52. Choosing for Kubernetes

For a Kubernetes cluster, consider:

- minimal general-purpose OS;
- immutable specialized system;
- update policy;
- runtime support;
- compliance;
- remote administration.

Examples:

```text
Ubuntu
RHEL / CoreOS
Flatcar
Talos
```

# 53. Choosing for an embedded device

Constraints change:

- limited storage;
- limited RAM;
- boot;
- OTA updates;
- rollback;
- read-only;
- hardware support;
- long lifespan.

Preferred options may include:

- Buildroot;
- Yocto;
- OpenWrt;
- Ubuntu Core;
- vendor distribution.

# 54. Multi-architecture and cross-compilation

Modern distributions are not limited to x86-64 PCs.

For ARM embedded or cloud, verify:

```bash
uname -m
```

Common values:

```text
x86_64
aarch64
riscv64
```

The architecture name in the package manager may differ.

# 55. Distributions and proprietary drivers

Projects have different policies regarding:

- NVIDIA;
- codecs;
- firmware;
- patents;
- non-free software.

A distribution choice can therefore have a tangible impact on:

- GPU installation;
- gaming;
- CUDA computing;
- Wi-Fi;
- multimedia.

# 56. Secure Boot

Secure Boot is not a feature of a single distribution.

The quality of the experience depends on:

- bootloader signatures;
- signed kernel;
- third-party modules;
- optional MOK mechanism;
- DKMS drivers.

Do not disable Secure Boot reflexively without understanding the root cause of the problem.

# 57. Wayland and X11

The display server does not define the distribution.

Recent distributions have largely migrated to Wayland for modern desktops, with XWayland compatibility for many X11 applications.

The actual choice depends on:

- the desktop environment;
- the GPU;
- the software;
- the distribution;
- the selected session.

# 58. systemd is not "Linux"

systemd is a set of user-space components.

Linux can function with other init systems:

- OpenRC;
- runit;
- s6;
- traditional init.

Distributions choose their policy.

# 59. GNU is not required to use Linux

Most desktop/server distributions use many GNU tools.

But Alpine uses BusyBox extensively and Android uses a very different user space.

Hence the importance of distinguishing:

```text
Linux              noyau
GNU/Linux          système Linux avec forte composante GNU
Android            noyau Linux + espace utilisateur Android
Alpine              Linux + musl + BusyBox + écosystème Alpine
```

# 60. Testing a distribution without reinstalling your machine

## Virtual Machine

Use:

- KVM/QEMU;
- GNOME Boxes;
- virt-manager;
- VirtualBox depending on environment.

## Live USB

Allows testing:

- Wi-Fi;
- GPU;
- audio;
- display;
- keyboard;
- desktop environment.

## Container

To explore the user space:

```bash
docker run --rm -it debian:13 bash
```

or:

```bash
podman run --rm -it fedora:44 bash
```

> [!warning]
> A container does not replicate the boot, kernel, and drivers of a native installation.

# 61. Distrobox and Toolbx

Containers can provide user environments from other distributions on the current system.

Conceptual example:

```text
Fedora Atomic Desktop
   ├── applications Flatpak
   ├── toolbox Fedora
   └── distrobox Ubuntu
```

This sometimes reduces the need to switch the entire distribution just for a development tool.

# 62. Backup Before a Distribution Migration

A migration is not just a package update.

Backup:

- data;
- useful `/etc`;
- databases;
- secrets;
- SSH keys;
- package list;
- service configurations;
- containers/volumes;
- restoration procedures.

# 63. Do Not Confuse Upgrade and Reinstallation

Some distributions officially support major version upgrades; others recommend or require a reinstallation in certain scenarios.

Always read the release notes.

Example: Rocky Linux does not present a direct upgrade to a new major version as a simple standard `dnf upgrade`.

# 64. Automation and Distributions

Ansible, Salt, Puppet, and other tools must account for the family.

Ansible example:

```yaml
- name: Installer nginx
  ansible.builtin.package:
    name: nginx
    state: present
```

The generic module delegates to the appropriate package manager when sufficient.

# 65. Avoid "If Ubuntu Then..." Scripts Everywhere

Prefer:

- abstraction APIs;
- family-based roles;
- containers;
- native packaging;
- detection via facts.

Conceptual example:

```text
Debian family
  ├── Debian
  └── Ubuntu

RedHat family
  ├── Fedora
  ├── RHEL
  ├── Rocky
  └── Alma
```

But be cautious: two members of the same family can diverge significantly.

# 66. Reproducibility

A command:

```bash
sudo apt install nginx
```

does not guarantee that the same version will be obtained in two years.

For reproducibility, consider:

- repository snapshots;
- version pinning;
- containers;
- images;
- Nix;
- SBOM;
- infrastructure as code.

# 67. SBOM and Provenance

In modern environments, the choice of a distribution also affects the supply chain.

Questions:

- who built the package?
- how is it signed?
- what is the provenance?
- what SBOM is provided?
- what CVE policy?
- what backports?

# 68. Commercial or Community Support

The choice is not binary.

Options include:

- community projects without contracts;
- community projects with vendors;
- commercial distributions;
- optional support offerings;
- clouds providing their own support.

# 69. Evaluate a Distribution: Practical Checklist

Assign a rating or comment to:

| Criterion | Question |
|---|---|
| cycle | rolling or versions? |
| support | how many years? |
| packages | recent enough? |
| security | timely advisories and fixes? |
| architecture | supported hardware? |
| automation | available tools? |
| documentation | quality and freshness? |
| community | active? |
| enterprise | certification/support required? |
| desktop | GPU, desktop, codecs? |
| containers | official images? |
| compliance | FIPS/CIS/other requirements? |

# 70. Simplified Decision Tree

```text
Besoin principal ?
│
├── serveur long terme
│   ├── support commercial requis → RHEL / SLE / Ubuntu Pro
│   └── communautaire → Debian / Ubuntu LTS / Rocky / Alma
│
├── desktop développeur récent
│   ├── versions périodiques → Fedora
│   └── rolling → Tumbleweed / Arch
│
├── système déclaratif → NixOS
│
├── personnalisation source → Gentoo
│
├── image minimale → Alpine ou image slim selon compatibilité
│
└── Kubernetes spécialisé → CoreOS / Flatcar / Talos selon architecture
```

# 71. Concise Comparative Table

| Distribution | Model | Packages | Init | Positioning |
|---|---|---|---|---|
| Debian | stable + testing/unstable | APT/dpkg | systemd | generalist, server |
| Ubuntu | periodic + LTS | APT/dpkg | systemd | desktop, server, cloud |
| Fedora | ~6 months | DNF/RPM | systemd | cutting-edge technologies |
| RHEL | long-term enterprise | DNF/RPM | systemd | enterprise/support |
| CentOS Stream | continuous in major branch | DNF/RPM | systemd | minor RHEL upstream |
| Rocky | community enterprise | DNF/RPM | systemd | EL ecosystem |
| AlmaLinux | community enterprise | DNF/RPM | systemd | EL ecosystem |
| openSUSE Leap | periodic | zypper/RPM | systemd | stable SUSE |
| Tumbleweed | rolling | zypper/RPM | systemd | integrated rolling |
| Arch | rolling | pacman | systemd | control/minimalism |
| Gentoo | rolling | Portage | OpenRC/systemd | customization |
| Alpine | stable + edge | apk | OpenRC | minimal/musl |
| NixOS | periodic + unstable | Nix | systemd | declarative/reproducible |

# 72. Current status of some versions as of August 31, 2026

> [!note]
> This table serves as a temporal reference. Numbers inevitably become outdated; the course concepts are more important.

| Project | Current reference as of 08/31/2026 |
|---|---|
| Debian | 13.6 "trixie" |
| Ubuntu LTS | 26.04.1 LTS "Resolute Raccoon" |
| Fedora | 44 |
| RHEL | 10.2 |
| CentOS Stream | 10 |
| Rocky Linux | 10.2 |
| AlmaLinux | 10.2 |
| openSUSE Leap | 16.0 |
| Arch Linux | rolling release |
| Gentoo | rolling release |
| Alpine | 3.24 |
| NixOS | 26.05 "Yarara" |

# 73. Common mistakes

## "Ubuntu Server is another Linux"

No: it's an Ubuntu installation variant with a different package set.

## "Debian is only for advanced administrators"

No. Debian offers complete installers and desktops; its positioning doesn't restrict beginner usage.

## "Gentoo is automatically faster"

No. Compilation and USE flags provide mainly control; performance must be measured.

## "Fedora derives from RHEL"

No: Fedora is upstream in the Enterprise Linux development chain.

## "CentOS = free RHEL"

This phrasing inaccurately described the old CentOS Linux. CentOS Stream now has a different position.

## "Alpine is always the best Docker image"

No. Small size can be offset by compatibility or compilation issues.

## "rolling release = unstable"

No. Rolling describes a release model, not a crash rate.

## "Recent distribution = more secure kernel"

Not necessarily. Stable distributions backport fixes.

# 74. Best practices before choosing

1. define the use case;
2. check support duration;
3. check hardware compatibility;
4. check essential packages;
5. read release notes;
6. test in VM/live;
7. check security policy;
8. check upgrade methods;
9. avoid third-party repositories initially;
10. document the choice.

# 75. Lab 1 — Identify a machine

Run:

```bash
cat /etc/os-release
uname -a
uname -m
```

Then answer:

- distribution?
- version?
- family?
- architecture?
- kernel?
- package manager?

# 76. Lab 2 — Compare two containers

Launch:

```bash
docker run --rm debian:13 cat /etc/os-release
```

Then:

```bash
docker run --rm alpine:3.24 cat /etc/os-release
```

Compare:

```bash
docker run --rm debian:13 sh -c 'ldd --version | head -n 1'
```

and:

```bash
docker run --rm alpine:3.24 sh -c 'ldd --version 2>&1 | head -n 1'
```

Objective: observe the glibc/musl difference.

# 77. Lab 3 — Compare package managers

In multiple VMs or containers, search for `curl` using:

```text
apt search
dnf search
zypper search
pacman -Ss
apk search
```

Compare:

- syntax;
- metadata;
- size;
- dependencies;
- version.

# 78. Lab 4 — Study the lifecycle

Choose three distributions and document:

- release date;
- end of support;
- new version frequency;
- upgrade possibility;
- LTS support;
- security policy.

# 79. Lab 5 — Justified choice

Propose a distribution for:

1. a developer laptop;
2. a PostgreSQL server;
3. a Kubernetes cluster;
4. a Raspberry Pi;
5. a family workstation;
6. a production Python image;
7. a server required to run certified RHEL software.

Each choice must be justified by criteria, not by popularity.

# 80. Lab 6 — Build a decision matrix

Create a table:

```text
critère              poids
──────────────────────────
support long           5
paquets récents         3
simplicité admin        4
support ARM             2
support commercial      5
```

Note several distributions and discuss the limitations of this method.

# 81. Review Questions

1. What is the difference between Linux and a distribution?
2. What role does a libc play?
3. Why can an old package version be fixed?
4. What is a backport?
5. Difference between stable and rolling?
6. What is Fedora's position regarding RHEL?
7. What is the position of CentOS Stream?
8. Why can Alpine cause compatibility issues?
9. What does NixOS provide?
10. Why is `/etc/os-release` more relevant than `uname` for identifying a distribution?
11. What is the difference between a container OS and a VM?
12. Why is support duration critical on servers?
13. What is an atomic distribution?
14. Why should you not compare kernel versions only?
15. What are repositories for?

# 82. Server Checklist

Before installation:

- [ ] supported version still available;
- [ ] end-of-support date known;
- [ ] architecture supported;
- [ ] backup planned;
- [ ] official repositories identified;
- [ ] update policy defined;
- [ ] security mechanism preserved;
- [ ] monitoring planned;
- [ ] upgrade procedure documented;
- [ ] automation compatible.

# 83. Workstation Checklist

- [ ] functional GPU;
- [ ] functional Wi-Fi;
- [ ] audio;
- [ ] sleep mode;
- [ ] Secure Boot;
- [ ] business software;
- [ ] browser;
- [ ] backup;
- [ ] disk encryption;
- [ ] support duration;
- [ ] update policy.

# 84. Summary

A Linux distribution is primarily a **policy of integration and maintenance** around the Linux kernel.

To choose one, keep in mind:

```text
noyau
+ userland
+ libc
+ paquets
+ dépôts
+ init
+ sécurité
+ cycle de publication
+ durée de support
+ gouvernance
+ cas d'usage
= distribution
```

Major families are not fixed difficulty levels.

The choice depends mainly on:

- the desired freshness;
- stability of interfaces;
- support;
- software ecosystem;
- hardware constraints;
- administration model.

# 85. Primary References

Sources consulted and official references as of August 31, 2026:

- Debian Releases: <https://www.debian.org/releases/>
- Debian 13 "trixie": <https://www.debian.org/releases/trixie/>
- Ubuntu announcements: <https://lists.ubuntu.com/archives/ubuntu-announce/>
- Fedora Project: <https://fedoraproject.org/>
- Fedora Magazine, Fedora Linux 44: <https://fedoramagazine.org/announcing-fedora-linux-44/>
- RHEL release dates: <https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates>
- CentOS Stream documentation: <https://docs.centos.org/centos-stream-docs/>
- CentOS Stream 10: <https://www.centos.org/centos10/>
- Rocky Linux releases: <https://docs.rockylinux.org/latest/releases/>
- AlmaLinux release notes: <https://wiki.almalinux.org/release-notes/>
- openSUSE documentation: <https://doc.opensuse.org/>
- Arch Linux: <https://archlinux.org/about/>
- ArchWiki: <https://wiki.archlinux.org/>
- Alpine releases: <https://www.alpinelinux.org/releases/>
- NixOS: <https://nixos.org/>
- NixOS 26.05: <https://nixos.org/blog/announcements/2026/nixos-2605/>
- Gentoo Wiki / Handbook: <https://wiki.gentoo.org/wiki/Handbook:Main_Page>

> [!tip] Maintaining this course
> The **version numbers** of Chapter 72 must be verified during a future update. Conceptual chapters — families, package management, upstream/downstream, stable/rolling/atomic models — age much more slowly.
