---
schema_version: 1
uid: 01M02EX5CB3S0B6HTC48WN23QS
titre: WSL2
aliases:
- WSL 2
- Windows Subsystem for Linux
- Sous-système Windows pour Linux
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- gnu-linux
- windows
- wsl
- virtualisation
- developpement
- systemd
- reseau
resume: 'Comprehensive course on WSL2: architecture, installation, lifecycle of distributions, systemd, WSLg, Windows/Linux interoperability, file systems, NAT and mirrored networking, configuration, backup, containers, GPU, USB, security, and troubleshooting.'
niveau: intermediaire
prerequis:
- '[[GNULinux]]'
- '[[Installation Ubuntu]]'
- '[[Les namespaces Linux]]'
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
uid_source: 01M02EX5CBAEZ0AZM5AMV0J7W7
empreinte_source: 09d2196157580debb148ee2ff3d284d2
---

> [!info] GNU/Linux Book
> This course is included in the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 05 — Linux sous Windows avec WSL 2|5]].

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 621 to 7,926 words, complete text replacement of the previous version) verified on the same day: diagrams, titles, links, and dated statements checked. The previous version remains in the git repository history.

# Windows Subsystem for Linux 2 — WSL 2

> [!abstract] Objective
> Understand what **WSL 2** really is, know how to install and properly administer it, choose between WSL 1 and WSL 2, organize files without losing performance, use `systemd` and WSLg, expose network services, back up a distribution, and diagnose the most common issues.

See also: [[GNULinux]], [[Installation Ubuntu]], [[Les namespaces Linux]], [[Docker]], [[Visual studio code]], [[Sécurité avancée sous Linux]], [[Watchdog espace disque]].

> [!important] Core Idea
> WSL 2 is neither "a Linux terminal for Windows" nor a traditional virtual machine that the user must manage. It runs a **true Linux kernel** within a **lightweight utility virtual machine managed by Windows**, then executes one or more Linux distributions with strong Windows/Linux integration.

# 1. Why WSL Exists

A Windows development workstation often faces a paradoxical need:

- Maintain Windows applications, drivers, and tools;
- Simultaneously have a credible Linux environment;
- Use Bash, SSH, Git, Python, GCC, systemd, Docker, cloud tools, or Kubernetes;
- Avoid the bulkiness of a traditional virtual machine;
- Easily share files, ports, and clipboard;
- Occasionally launch a Linux graphical application.

Historically, several solutions were possible:

```text
Dual boot
   │
   ├── Linux natif
   └── Windows natif

Machine virtuelle classique
   │
   └── Linux complet dans Hyper-V / VMware / VirtualBox

WSL
   │
   ├── intégration très forte avec Windows
   ├── démarrage rapide
   └── environnement Linux destiné surtout au développement
```

WSL primarily targets the third case.

# 2. WSL 1 and WSL 2 Are Not the Same Architecture

The term "WSL" encompasses two architectures.

## 2.1 WSL 1

WSL 1 translates Linux system calls into Windows mechanisms.

It does not run a full Linux kernel.

Schematically:

```text
programme Linux
      │
      ▼
appels système Linux
      │
      ▼
couche de traduction WSL 1
      │
      ▼
noyau Windows
```

Historical advantage: Cross-access to Windows files can be fast.

Limitations:

- Incomplete kernel compatibility;
- No true Linux kernel;
- Incompatibilities with certain system software;
- No standard support for `systemd`.

## 2.2 WSL 2

WSL 2 uses a genuine Linux kernel within a lightweight utility virtual machine.

```text
Windows
└── VM utilitaire WSL 2
    ├── noyau Linux
    ├── distribution Ubuntu
    ├── distribution Debian
    └── autre distribution
```

The virtual machine is automatically managed by WSL.

Therefore, we normally do not need to:

- Create the VM;
- Choose a virtual disk at installation;
- Manage a virtual firmware;
- Manually install the kernel;
- Configure a virtual network card in Hyper-V Manager.

## 2.3 WSL 2 Is Now the Default Choice

A newly installed distribution with:

```powershell
wsl --install
```

uses WSL 2 by default.

Microsoft recommends WSL 2 for most use cases.

## 2.4 When WSL 1 Might Still Be Relevant

WSL 1 remains relevant in specific cases, for example when a project must absolutely remain on the Windows file system and be accessed intensively from Linux.

Before choosing WSL 1 solely to work around a performance issue, first verify that the repository is not simply misplaced under `/mnt/c`.

# 3. WSL 2 Is Not Exactly a Traditional VM

Saying "WSL 2 uses a VM" is correct but insufficient.

In a traditional VM:

```text
VM Ubuntu A -> noyau Linux A
VM Debian B -> noyau Linux B
```

With WSL 2, multiple distributions use the WSL infrastructure managed by Windows.

They share resources provided by the utility VM while maintaining their own process spaces, mounts, and users.

This architecture explains several behaviors:

- `wsl --shutdown` stops the entire WSL environment;
- `wsl --terminate Ubuntu` stops only a single distribution;
- a global configuration `.wslconfig` affects the WSL 2 VM;
- `/etc/wsl.conf` configures a distribution individually.

# 4. What WSL is — and what it isn't

## 4.1 WSL is excellent for

- Python development;
- Node.js;
- Rust;
- Go;
- C/C++;
- Git;
- SSH;
- Ansible;
- cloud tools;
- CLI Kubernetes;
- containers;
- Linux compilation;
- data science;
- AI tools;
- Bash scripts;
- local development services.

## 4.2 WSL is not a universal replacement for a Linux server

Do not assume:

```text
« mon application marche sous WSL »
                ↓
« mon architecture de production Linux est validée »
```

WSL adds specific features:

- Windows layer;
- specific networking;
- lifecycle managed from Windows;
- VHDX storage;
- automatic path and executable integration with Windows;
- WSLg;
- specific behavior for hardware.

To validate a Linux production, also test on a real Linux machine, a Linux VM, or an equivalent CI environment.

# 5. Prerequisites

Modern installation commands require:

- Windows 11; or
- Windows 10 version 2004, build 19041 or later.

For a new machine, prefer up-to-date Windows 11 to benefit from the latest WSL features, particularly modern networking features.

## 5.1 Verify Windows

In Windows:

```text
Win + R
```

then:

```text
winver
```

## 5.2 Verify hardware virtualization

WSL 2 relies on virtualization.

In Task Manager:

```text
Performances
└── Processeur
    └── Virtualisation : Activée
```

If it is disabled, check UEFI/BIOS.

Names vary by manufacturer:

- Intel VT-x;
- Intel Virtualization Technology;
- AMD-V;
- SVM Mode.

# 6. Install WSL the modern way

> [!warning] Legacy method
> It is no longer necessary in general to manually enable multiple Windows features through the "Optional Features" interface, install a separate kernel package, and then retrieve Ubuntu from the Store. `wsl --install` automates the standard process.

Open **Administrator PowerShell** and run:

```powershell
wsl --install
```

This command installs WSL and Ubuntu by default.

Restart Windows if prompted.

On first launch, the distribution initializes its file system and prompts for creating a Linux user.

# 7. Install a specific distribution

List available distributions:

```powershell
wsl --list --online
```

Short version:

```powershell
wsl -l -o
```

Install, for example, Debian:

```powershell
wsl --install -d Debian
```

Install without immediately launching the distribution:

```powershell
wsl --install -d Debian --no-launch
```

If the Microsoft Store is not usable:

```powershell
wsl --install -d Debian --web-download
```

WSL can also install a distribution in a chosen location using the `--location` option on recent versions.

Always verify the options actually supported by the installed version:

```powershell
wsl --help
```

# 8. Install WSL without a distribution

In some managed environments, we may want to install the WSL engine but manage distributions separately:

```powershell
wsl --install --no-distribution
```

This can be useful for:

- automating a fleet;
- importing an internal image;
- precisely controlling the installed distribution.

# 9. Verify the installation

## 9.1 WSL version

```powershell
wsl --version
```

This command displays the versions of WSL components.

## 9.2 General status

```powershell
wsl --status
```

## 9.3 Installed distributions

```powershell
wsl --list --verbose
```

or:

```powershell
wsl -l -v
```

Conceptual example:

```text
  NAME      STATE           VERSION
* Ubuntu    Running         2
  Debian    Stopped         2
```

# 10. Update WSL

Modern WSL is distributed and maintained independently of the historical release cycle of Windows.

Update:

```powershell
wsl --update
```

If Store access is problematic:

```powershell
wsl --update --web-download
```

After certain updates:

```powershell
wsl --shutdown
```

then restart a distribution.

# 11. Set WSL 2 as the default architecture

```powershell
wsl --set-default-version 2
```

New distributions will then use WSL 2.

# 12. Convert a WSL 1 distribution to WSL 2

First verify:

```powershell
wsl -l -v
```

Then:

```powershell
wsl --set-version Ubuntu 2
```

Reverse conversion:

```powershell
wsl --set-version Ubuntu 1
```

> [!warning]
> Conversion can take a long time for a large distribution. Make a backup before a major conversion.

# 13. Choosing the Default Distribution

```powershell
wsl --set-default Ubuntu
```

or:

```powershell
wsl -s Ubuntu
```

Then:

```powershell
wsl
```

opens this distribution.

# 14. Starting a Specific Distribution

```powershell
wsl -d Debian
```

Start directly in the home directory:

```powershell
wsl ~
```

Run a command without opening an interactive shell:

```powershell
wsl -d Ubuntu -- uname -a
```

From Linux, when calling the Windows executable:

```bash
wsl.exe -l -v
```

# 15. Lifecycle

## 15.1 Stopping a Distribution

```powershell
wsl --terminate Ubuntu
```

## 15.2 Stopping All WSL

```powershell
wsl --shutdown
```

This command stops:

- running distributions;
- the WSL 2 utility VM.

It is particularly useful after modifying `.wslconfig`.

## 15.3 Why Closing the Terminal Isn't Always Enough

Closing a terminal window doesn't necessarily stop all Linux processes immediately.

A `systemd` service, a server, or another session may keep the distribution active.

List active distributions:

```powershell
wsl --list --running
```

# 16. First Configuration for Ubuntu

A WSL distribution remains a Linux distribution.

Under Ubuntu:

```bash
sudo apt update
sudo apt full-upgrade
```

Install a base environment:

```bash
sudo apt install \
    build-essential \
    curl \
    git \
    ca-certificates \
    unzip \
    jq \
    openssh-client
```

Verify:

```bash
cat /etc/os-release
uname -a
```

> [!note]
> The displayed kernel is the WSL kernel provided by Microsoft, not a standard Ubuntu kernel installed via the `linux-generic` package.

# 17. Linux Users Remain Separate from Windows Accounts

The first boot creates a Linux user.

For example:

```text
Windows : alice@example
Linux   : alice
```

The two identities are not the same account.

The password requested by `sudo` is the **Linux** password, not the Windows password.

## 17.1 Running as Root from Windows

```powershell
wsl -d Ubuntu -u root
```

Use this to repair an account, not as a regular working mode.

# 18. Enabling and Understanding systemd

Modern WSL 2 supports `systemd`.

This is a major improvement over the initial versions of WSL.

## 18.1 Verify PID 1

```bash
ps -p 1 -o comm=
```

Expected result on a distribution configured with systemd:

```text
systemd
```

Alternative verification:

```bash
systemctl status
```

## 18.2 Recent Ubuntu Installed with WSL

For current versions of Ubuntu installed with `wsl --install`, `systemd` is normally configured by default.

## 18.3 Enabling systemd on Another Distribution

First check the WSL version:

```powershell
wsl --version
```

WSL must be sufficiently recent.

In Linux, edit:

```bash
sudo nano /etc/wsl.conf
```

Add:

```ini
[boot]
systemd=true
```

Then from Windows:

```powershell
wsl --shutdown
```

Restart the distribution.

## 18.4 Using Services Normally

```bash
systemctl status ssh
```

```bash
sudo systemctl enable --now ssh
```

```bash
journalctl -u ssh
```

This brings WSL much closer to a standard Linux environment.

# 19. `/etc/wsl.conf`: Distribution-Specific Configuration

`/etc/wsl.conf` belongs to **a single distribution**.

Example:

```ini
[boot]
systemd=true

[user]
default=alice

[automount]
enabled=true
mountFsTab=true
```

Configuration categories include:

- startup;
- default user;
- automatic mounting;
- generation of `/etc/resolv.conf`;
- Windows interoperability.

After major changes:

```powershell
wsl --shutdown
```

# 20. `.wslconfig`: Global WSL 2 Configuration

Do not confuse:

```text
/etc/wsl.conf
    └── une distribution

%UserProfile%\.wslconfig
    └── VM WSL 2 globale
```

On Windows, the file is typically located here:

```text
C:\Users\alice\.wslconfig
```

On recent versions, Microsoft also provides a graphical interface **WSL Settings**; prefer this when available for settings it exposes.

# 21. Limiting CPU, RAM, and Swap

Educational example:

```ini
[wsl2]
memory=8GB
processors=4
swap=4GB
```

Then:

```powershell
wsl --shutdown
```

> [!warning]
> These values are not a universal recommendation. A machine with 16 GiB and a workstation with 128 GiB obviously have different requirements.

## 21.1 Default Values

Current WSL documentation indicates:

- memory: up to approximately 50% of Windows RAM by default;
- processors: all available logical processors;
- swap: value derived from Windows memory.

It is unnecessary to set limits simply "because you need to configure WSL."

Limit only if:

- Linux workloads monopolize the machine;
- Docker consumes too much memory;
- several heavy IDEs run simultaneously;
- the workstation is shared with demanding Windows processes.

# 22. Where to Store Projects

This is one of the most important points for performance.

## 22.1 Project Primarily Used with Linux Tools

Prefer:

```text
/home/alice/projects/myapp
```

For example:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://example.com/project.git
```

## 22.2 Avoid for Intensive Linux Builds

```text
/mnt/c/Users/alice/project
```

Cross-access to the Windows file system adds overhead.

Operations particularly sensitive are:

- `git status` on large repositories;
- `npm install`;
- `node_modules`;
- C/C++ compilation;
- Python environments rich in small files;
- Rust/Cargo;
- development databases.

## 22.3 Practical Rule

```text
outils Linux majoritaires
    -> fichiers dans Linux

outils Windows majoritaires
    -> fichiers dans Windows
```

# 23. Access Windows Files from Linux

The `C:` drive is mounted by default under:

```text
/mnt/c
```

Example:

```bash
ls /mnt/c/Users
```

The `D:` drive typically becomes:

```text
/mnt/d
```

# 24. Access Linux Files from Windows

From Explorer:

```text
\\wsl$\Ubuntu\home\alice
```

or:

```text
\\wsl.localhost\Ubuntu\home\alice
```

From Linux, open the current folder in Windows Explorer:

```bash
explorer.exe .
```

# 25. Convert Paths

WSL provides `wslpath`.

Windows to Linux:

```bash
wslpath 'C:\Users\alice\Documents'
```

Linux to Windows:

```bash
wslpath -w /home/alice/project
```

Format with `/`:

```bash
wslpath -m /mnt/c/Users/alice/project
```

# 26. Interoperability: Launch Windows from Linux

From Bash:

```bash
notepad.exe notes.txt
```

```bash
powershell.exe -Command 'Get-Date'
```

```bash
cmd.exe /c ver
```

The `.exe` suffix allows directly calling Windows executables accessible via the built-in `PATH`.

# 27. Interoperability: Launch Linux from Windows

From PowerShell:

```powershell
wsl ls -la
```

```powershell
wsl -d Ubuntu -- bash -lc 'uname -a && id'
```

This capability is very useful for:

- hybrid scripts;
- build tasks;
- local automation;
- launching Linux tools from a Windows IDE.

# 28. Beware of Mixing Environments

The fact that Windows and Linux can call each other does not mean they should share all their runtimes.

Avoid, for example:

```text
Python Windows
    + venv Linux
```

or:

```text
Node Windows
    + node_modules Linux
```

Choose a consistent environment per project.

# 29. Git under WSL

For a Linux project:

```bash
sudo apt install git
```

Configure identity:

```bash
git config --global user.name "Alice Doe"
git config --global user.email "alice@example.com"
```

Keep the repository in:

```text
~/projects
```

rather than `/mnt/c/...` if Git is run from Linux.

## 29.1 Line Endings

Git can become tricky when the same repository is manipulated with both Windows Git and Linux Git.

Avoid multiplying conflicting `core.autocrlf` configurations.

For modern projects, prefer an explicit `.gitattributes`, for example:

```gitattributes
* text=auto eol=lf
*.bat text eol=crlf
*.cmd text eol=crlf
```

# 30. VS Code and Remote Development

A very effective approach is to keep:

```text
VS Code : interface Windows
Projet  : système de fichiers Linux
Outils  : Linux WSL
```

The WSL extension for VS Code allows opening the project "within" the distribution.

From WSL, in a project:

```bash
code .
```

The interface remains integrated with Windows but:

- the terminal runs under Linux;
- the appropriate server extensions run on WSL;
- Python/Git/Node can be those of Linux;
- the project remains in the Linux file system.

See [[Visual studio code]].

# 31. Linux Graphical Applications: WSLg

> [!important] Correction of the old procedure
> On modern WSL 2, it is no longer **necessary to install a Windows X server, XFCE, and VNC** just to run a Linux graphical application. WSLg directly integrates Linux X11 and Wayland applications into the Windows desktop.

Prerequisites documented by Microsoft:

- Windows 10 build 19044 or newer, or Windows 11;
- WSL 2;
- appropriate graphics drivers for GPU acceleration.

Update WSL:

```powershell
wsl --update
wsl --shutdown
```

## 31.1 Example with an X11 Application

Under Ubuntu:

```bash
sudo apt update
sudo apt install x11-apps
```

Then:

```bash
xclock
```

The window appears on the Windows desktop.

## 31.2 Example with GIMP

```bash
sudo apt install gimp
```

Then:

```bash
gimp
```

## 31.3 What WSLg Provides

Applications can, among other things:

- appear as Windows windows;
- be pinned to the taskbar;
- participate in Alt+Tab;
- use the shared clipboard;
- use X11 or Wayland via the WSLg infrastructure.

## 31.4 What WSLg does not aim to provide

WSLg is not intended to turn WSL into a full Linux desktop session.

For learning or testing GNOME/KDE in a full environment, a traditional VM or a Linux machine is often more suitable.

# 32. Networking: The default NAT model

WSL 2 historically uses a NAT network.

Simplified diagram:

```text
Internet / LAN
      │
      ▼
Windows
      │
      ▼
NAT WSL
      │
      ▼
Linux
```

In this mode, Windows and WSL can have different IP addresses.

WSL's IP address as seen from Windows:

```powershell
wsl hostname -I
```

Windows' IP address as seen from Linux:

```bash
ip route show | grep -i default
```

# 33. Accessing a service running under WSL from Windows

Example:

```bash
python3 -m http.server 8000
```

In typical configurations, Windows can access the service via:

```text
http://localhost:8000
```

The localhost redirection is enabled by default in NAT mode in WSL 2.

# 34. Do not confuse local and network listening

A server bound to:

```text
127.0.0.1
```

normally only accepts local connections within its network context.

A server bound to:

```text
0.0.0.0
```

listens on all available IPv4 interfaces.

This does not mean it is automatically accessible from the entire LAN:

- the WSL network mode matters;
- the Windows firewall matters;
- the Hyper-V firewall may matter;
- application rules matter.

# 35. Mirrored network mode

On Windows 11 22H2 and later versions, WSL offers:

```ini
[wsl2]
networkingMode=mirrored
```

Microsoft recommends trying this mode to benefit from modern networking features.

The principle is to better reflect Windows network interfaces in Linux.

Documented benefits:

- IPv6;
- better VPN compatibility;
- multicast;
- more natural access to Windows from Linux via `localhost`;
- improved LAN scenarios.

After modification:

```powershell
wsl --shutdown
```

# 36. WSL firewall

On recent Windows 11/WSL versions, Windows and Hyper-V firewall rules participate in filtering WSL traffic.

The global setting is particularly:

```ini
[wsl2]
firewall=true
```

It is enabled by default in modern supported configurations.

> [!warning]
> Changing a development service from `localhost` to LAN exposure changes its threat model. Do not disable the firewall globally to "make a port work."

Prefer a targeted rule.

# 37. DNS tunneling

Modern WSL offers:

```ini
[wsl2]
dnsTunneling=true
```

On Windows 11 22H2 and later, this feature is enabled by default in supported versions.

It aims to improve compatibility with:

- VPN;
- complex DNS policies;
- enterprise configurations.

When DNS does not work properly under WSL, do not start by arbitrarily overwriting `/etc/resolv.conf` with `8.8.8.8`.

First diagnose:

```bash
cat /etc/resolv.conf
```

```bash
getent hosts example.com
```

```bash
resolvectl status
```

if `systemd-resolved` is used.

# 38. Automatic proxy

WSL can inherit Windows' HTTP proxy:

```ini
[wsl2]
autoProxy=true
```

This is particularly useful in enterprise environments.

Then verify in Linux:

```bash
env | grep -i proxy
```

# 39. Reasonable example of `.wslconfig`

For a recent Windows 11 machine:

```ini
[wsl2]
memory=8GB
processors=4
swap=4GB
networkingMode=mirrored
firewall=true
dnsTunneling=true
autoProxy=true
```

> [!warning]
> This example shows the syntax. CPU/RAM values must be adjusted to the machine and workload.

Do not mechanically copy a configuration found on the internet.

# 40. Networking: Diagnostic strategy

When "Internet doesn't work in WSL":

## Step 1 — test the interface

```bash
ip addr
```

## Step 2 — test routing

```bash
ip route
```

## Step 3 — test an IP

```bash
ping -c 2 1.1.1.1
```

## Step 4 — test DNS

```bash
getent hosts example.com
```

## Step 5 — check the proxy

```bash
env | grep -i proxy
```

## Step 6 — compare active/inactive VPN

Some VPN clients significantly modify routes, DNS, and filtering.

## Step 7 — properly restart WSL

```powershell
wsl --shutdown
```

## Step 8 — check the configuration

```powershell
wsl --version
wsl --status
```

Then inspect:

```text
%UserProfile%\.wslconfig
```

# 41. Mounting disks in WSL 2

WSL can attach a physical disk to Linux.

List Windows disks:

```powershell
Get-CimInstance -Query "SELECT * from Win32_DiskDrive"
```

Then, depending on the disk:

```powershell
wsl --mount \\.\PHYSICALDRIVE1
```

Possible options:

```powershell
wsl --mount \\.\PHYSICALDRIVE1 --bare
```

or with an appropriate file system type.

Unmount:

```powershell
wsl --unmount \\.\PHYSICALDRIVE1
```

> [!danger]
> Manipulating physical disks can cause data loss. Clearly identify the disk and partitions before any operation.

# 42. The WSL 2 file system is stored in a VHDX

Each WSL 2 distribution uses a virtual disk, typically based on `ext4` and represented on Windows as a `.vhdx` file.

Conceptually:

```text
Windows NTFS
└── ext4.vhdx
    └── système de fichiers Linux ext4
        ├── /etc
        ├── /home
        ├── /usr
        └── /var
```

The VHDX file grows as needed up to a maximum limit.

Current documentation states a default maximum size of **1 TB** for new WSL 2 distributions.

This does not mean that 1 TB is immediately occupied on the Windows disk.

# 43. Check available space

In Linux:

```bash
df -h /
```

Inodes:

```bash
df -i /
```

Large directories:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

See [[Watchdog espace disque]].

# 44. Expand the WSL 2 VHD

On recent WSL, Microsoft documents:

```powershell
wsl --shutdown
```

then:

```powershell
wsl --manage Ubuntu --resize 2TB
```

The `--manage --resize` command requires a recent WSL version.

Always verify:

```powershell
wsl --help
```

and:

```powershell
wsl --version
```

before using a recently introduced command.

# 45. Why deleting Linux files doesn't always immediately reduce the Windows VHDX

A dynamic virtual disk can grow when Linux writes data, without immediately freeing all space back to the host file after deletion.

It's important to distinguish:

```text
espace libre dans ext4
        ≠
taille du fichier VHDX sur NTFS
```

Before any defragmentation operation:

1. Backup;
2. Stop WSL;
3. Use a documented method for the installed version;
4. Avoid old scripts that directly manipulate the VHDX without understanding.

# 46. Back up a distribution

This is an essential skill.

## 46.1 TAR Export

```powershell
wsl --export Ubuntu ubuntu-backup.tar
```

Verify the produced file.

## 46.2 VHDX Export

For WSL 2:

```powershell
wsl --export Ubuntu ubuntu-backup.vhdx --vhd
```

## 46.3 Why export is preferable to a raw copy of the VHDX

Copying a VHDX while the distribution is active may capture an inconsistent state.

Prefer `wsl --export`.

# 47. Import a distribution

Example:

```powershell
wsl --import Ubuntu-Lab D:\WSL\Ubuntu-Lab .\ubuntu-backup.tar --version 2
```

Then:

```powershell
wsl -l -v
```

Start:

```powershell
wsl -d Ubuntu-Lab
```

# 48. Import a VHDX in place

For an adapted ext4 VHDX:

```powershell
wsl --import-in-place Ubuntu-Lab D:\WSL\Ubuntu-Lab\ext4.vhdx
```

This method is useful in certain migration scenarios, but it does not replace a proper backup strategy.

# 49. `wsl --unregister` is destructive

```powershell
wsl --unregister Ubuntu
```

removes the distribution **and its associated data**.

> [!danger]
> Never use `wsl --unregister` as a simple "reset" command without a backup. Double-check the distribution name.

Before:

```powershell
wsl -l -v
wsl --export Ubuntu ubuntu-before-unregister.tar
```

# 50. Back up projects independently of the distribution

WSL export is useful, but code should also be backed up normally:

- Git;
- remote Git;
- data backups;
- external secret management;
- reproducible configuration files.

A WSL distribution should not be the sole location for important projects.

# 51. Docker under WSL 2

WSL 2 provides the necessary kernel compatibility for Linux containers.

Two main strategies exist.

## 51.1 Docker Desktop with WSL integration

Conceptual architecture:

```text
Windows
├── Docker Desktop
└── WSL 2
    └── distribution de développement
```

Advantages:

- Windows integration;
- simple user experience;
- Kubernetes and Desktop tools depending on configuration;
- Docker access from multiple distributions.

## 51.2 Docker Engine directly in a WSL distribution

With systemd, it's also possible to run a Docker engine like in a standard Linux.

In this case:

```bash
systemctl status docker
```

is possible if Docker was installed using the official method for the distribution.

> [!important]
> Do not install multiple Docker engines without knowing which one provides `/var/run/docker.sock` and which context `docker` is used.

See [[Docker]].

# 52. Where to Place Docker Volumes and Sources

For good Linux performance:

```text
~/projects/myapp
```

is generally preferable to:

```text
/mnt/c/Users/alice/myapp
```

for:

- intensive bind mounts;
- databases;
- compilation;
- `node_modules`.

# 53. GPU and Computing

WSL 2 can expose GPU capabilities to the Linux world with compatible Windows drivers.

Common scenarios include:

- CUDA with NVIDIA GPU;
- machine learning frameworks;
- accelerated WSLg rendering;
- GPU containers.

Check from Linux:

```bash
ls -l /dev/dxg
```

For NVIDIA, depending on the driver:

```bash
nvidia-smi
```

> [!warning]
> Follow the current GPU documentation from the manufacturer. Do not arbitrarily install a full Linux driver in WSL when the GPU layer first depends on a compatible Windows driver.

# 54. USB

WSL 2 does not automatically give Linux native access to all USB devices.

Microsoft documents the use of the open source project `usbipd-win`.

Possible Windows-side installation:

```powershell
winget install --interactive --exact dorssel.usbipd-win
```

List:

```powershell
usbipd list
```

Share a device — as administrator:

```powershell
usbipd bind --busid 4-4
```

Attach:

```powershell
usbipd attach --wsl --busid 4-4
```

In Linux:

```bash
lsusb
```

Detach:

```powershell
usbipd detach --busid 4-4
```

Typical applications:

- Arduino;
- microcontrollers;
- card readers;
- embedded tools.

# 55. Security: WSL is not a magical barrier

WSL runs Linux code on the user's workstation.

A malicious program launched in WSL can potentially:

- read files accessible under `/mnt/c` with the user's permissions;
- invoke certain Windows programs via interoperability;
- use the network;
- access secrets present in the Linux home;
- compromise development projects.

Do not consider WSL as a security sandbox for running untrusted code.

# 56. Reduce Cross-Environment Exposure

Strong interoperability is useful, but it also increases interactions between environments.

Best practices:

- do not store secrets in plain text;
- protect SSH keys;
- limit exposed ports;
- keep Windows and WSL up to date;
- keep the distribution up to date;
- avoid running Internet scripts directly with `curl | sh` without verification;
- control IDE extensions;
- audit containers and dependencies.

See [[Sécurité avancée sous Linux]].

# 57. SSH in WSL

To use the client:

```bash
ssh user@example.com
```

Linux keys typically reside in:

```text
~/.ssh/
```

Permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
```

## 57.1 SSH Server in WSL

Install:

```bash
sudo apt install openssh-server
```

With systemd:

```bash
sudo systemctl enable --now ssh
```

Verify:

```bash
ss -ltnp | grep ':22'
```

Accessibility from Windows or the LAN then depends on the network mode and firewalls.

# 58. Do Not Blindly Reuse Windows Keys

It is possible to share some secrets between Windows and Linux, but this is not always desirable.

Explicitly choose:

```text
une clé par environnement
```

or:

```text
agent / gestionnaire de secrets commun maîtrisé
```

Avoid:

```text
copie permanente de clés privées dans plusieurs emplacements
```

# 59. Clock and Wake-up Recovery

Virtual machines, long sleep periods, and some older WSL builds have occasionally caused clock drift.

Diagnosis:

```bash
date --iso-8601=seconds
```

Compare with Windows.

If the environment is in an odd state:

```powershell
wsl --shutdown
```

then restart.

With systemd:

```bash
timedatectl
```

# 60. Processes and Memory Consumption

From Linux:

```bash
free -h
```

```bash
top
```

```bash
ps aux --sort=-%mem | head
```

From Windows, the WSL VM may appear via WSL virtualization components.

Do not conclude solely based on the apparent memory of a host process: also inspect the Linux workload.

# 61. Automatic Memory Recovery

Modern WSL versions include improved memory recovery mechanisms.

The documented experimental configuration includes:

```ini
[experimental]
autoMemoryReclaim=dropCache
```

Values and their status may change.

Before modifying:

```powershell
wsl --version
```

then consult the documentation corresponding to this version.

> [!note]
> The fact that an option is in `[experimental]` is an important indication: do not build a critical operational procedure assuming it will remain unchanged.

# 62. VHD sparse

WSL also documents:

```ini
[experimental]
sparseVhd=true
```

This option applies to new VHDs.

Again, verify the status in the installed version before using it in a long-term procedure.

# 63. Customize Windows drive mounting

In `/etc/wsl.conf`:

```ini
[automount]
enabled=true
root=/mnt/
mountFsTab=true
```

Then:

```powershell
wsl --shutdown
```

Windows drives will then be accessible according to this policy.

# 64. `/etc/fstab` under WSL

If:

```ini
[automount]
mountFsTab=true
```

WSL processes `/etc/fstab` at startup.

This allows, for example, declaring certain file systems or shares.

Test a modification before rebooting:

```bash
sudo mount -a
```

> [!warning]
> An invalid `fstab` entry can degrade startup or mounting. Always test.

# 65. Understanding permissions on `/mnt/c`

Files mounted via DrvFs do not have exactly the same semantics as true ext4 files.

Do not assume that:

```bash
chmod 600 secret
```

on a Windows file produces exactly the same security model as a native Linux file under ext4.

For sensitive files used exclusively by Linux:

```text
~/.ssh
~/.config
~/.local
```

prefer the Linux file system.

# 66. Python environment case

Create the project in Linux:

```bash
mkdir -p ~/projects/demo
cd ~/projects/demo
```

Install Python:

```bash
sudo apt install python3 python3-venv
```

Create a venv:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Verify:

```bash
which python
python --version
```

Expected: a Linux path under the project.

Avoid creating the `venv` under Windows and then using it from Linux.

# 67. Node.js environment case

Same principle:

```text
code + node_modules + runtime
```

should preferably be on the same side.

If Node runs under WSL:

```text
~/projects/app
```

rather than:

```text
/mnt/c/Users/alice/app
```

# 68. Development database case

PostgreSQL, MariaDB, or Redis can run under WSL 2.

With systemd:

```bash
sudo systemctl status postgresql
```

However:

- WSL is not a production strategy;
- back up data;
- know the lifecycle of the distribution;
- avoid placing database data on a Windows mount to artificially gain file sharing.

# 69. Container, WSL, or VM: How to choose

## WSL 2

Choose for:

- Windows development workstation;
- Linux/Windows integration;
- Linux CLI;
- compilation;
- Docker;
- Windows IDE + Linux tools.

## Container

Choose for:

- isolating an application;
- reproducing dependencies;
- CI/CD;
- disposable environment.

## Full VM

Choose for:

- independent Linux kernel;
- complex network testing;
- appliance;
- highly isolated environment;
- server simulation close to production;
- full Linux desktop.

# 70. WSL is not a Docker container

This confusion is common.

```text
WSL 2
    -> environnement Linux intégré à Windows

Docker container
    -> isolation d'un processus/application via namespaces/cgroups
```

Docker can run **inside or with** WSL 2.

The two levels are different.

# 71. WSL and Linux namespaces

WSL 2 runs a real Linux kernel and can therefore use kernel primitives:

- namespaces;
- cgroups;
- seccomp depending on context;
- overlayfs;
- features required by containers.

See [[Les namespaces Linux]].

# 72. General diagnosis: five layers

When WSL doesn't work, reason in layers.

```text
1. Windows
2. moteur WSL
3. distribution
4. Linux / systemd
5. application
```

Example: an inaccessible web server might be due to:

```text
application non lancée
        │
        ├── service systemd arrêté
        ├── port mal lié
        ├── IP/réseau WSL
        ├── pare-feu Hyper-V/Windows
        └── VPN
```

# 73. Windows-side diagnosis

```powershell
wsl --status
```

```powershell
wsl --version
```

```powershell
wsl -l -v
```

```powershell
wsl --list --running
```

Then optionally:

```powershell
wsl --shutdown
```

# 74. Linux-side diagnosis

Display Linux system information.

```bash
uname -a
```

Distribution:

```bash
cat /etc/os-release
```

PID 1:

```bash
ps -p 1 -o pid,comm,args
```

Services:

```bash
systemctl --failed
```

Journal:

```bash
journalctl -b -p warning
```

Network:

```bash
ip addr
ip route
ss -ltnup
```

DNS:

```bash
getent hosts example.com
```

Disk:

```bash
df -h
df -i
```

Memory:

```bash
free -h
```

# 75. Problem: `wsl --version` does not exist

An old WSL installation may display an error like "unknown option".

Update WSL:

```powershell
wsl --update
```

If necessary, use the Microsoft Store update path or `--web-download` depending on context.

# 76. Problem: a distribution is still in WSL 1

```powershell
wsl -l -v
```

If `VERSION` equals `1`:

```powershell
wsl --set-version Ubuntu 2
```

Back up before making a major distribution change.

# 77. Issue: `systemctl` indicates systemd is not PID 1

Check:

```bash
ps -p 1 -o comm=
```

Then `/etc/wsl.conf`:

```ini
[boot]
systemd=true
```

And:

```powershell
wsl --shutdown
```

Restart.

# 78. Issue: A graphical application fails to open

First check:

```powershell
wsl --update
wsl --shutdown
```

Then confirm the distribution is WSL 2:

```powershell
wsl -l -v
```

Under Linux:

```bash
printf 'DISPLAY=%s\n' "$DISPLAY"
printf 'WAYLAND_DISPLAY=%s\n' "$WAYLAND_DISPLAY"
```

Do not immediately reinstall Xorg/VNC as the first solution.

# 79. Issue: Git or npm is very slow

Check:

```bash
pwd
```

If the project is here:

```text
/mnt/c/Users/...
```

and the tools are Linux, move or reclone the repository to:

```text
~/projects/...
```

This is often the most important fix.

# 80. Issue: Disk space running out

```bash
df -h /
```

Then:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

And:

```bash
df -i /
```

If the file system has actually reached its maximum VHD size:

```powershell
wsl --shutdown
wsl --manage Ubuntu --resize 2TB
```

on a WSL version that supports this command.

# 81. Issue: VPN and DNS

Compare:

```bash
ip route
cat /etc/resolv.conf
getent hosts example.com
```

with and without a VPN.

On recent Windows 11, testing the `mirrored` network and keeping `dnsTunneling=true` is often more relevant than applying old techniques based on a static `resolv.conf`.

However, check known issues with the specific VPN client being used.

# 82. Issue: Port accessible from Windows but not from the LAN

Check step by step:

1. Application bound to `0.0.0.0` or desired interface;
2. Port actually open with `ss`;
3. NAT or mirrored mode;
4. Windows firewall;
5. Hyper-V firewall;
6. Corporate network policy;
7. Client LAN routing.

Do not create a permanent portproxy before identifying the network model in use.

# 83. Outdated recipes to avoid

## 83.1 Installing Xorg + VNC just to launch a GUI application

Old recipe:

```text
xorg + xfce + tigervnc
```

Today:

```text
WSLg
```

for the typical case of a Linux graphical application integrated into the Windows desktop.

## 83.2 Manually modifying Windows features for every new installation

Old lengthy process.

Today:

```powershell
wsl --install
```

is the standard starting point.

## 83.3 Claiming Windows Home does not support WSL sharing

This statement is outdated and conflated several Windows mechanisms.

Modern WSL works on supported editions, including Windows Home, provided version and virtualization prerequisites are met.

## 83.4 Treating WSL 2 like a VM with a fixed IP

In NAT mode, the address can change; in mirrored mode, the model is different.

Avoid hardcoding a temporary WSL IP in configurations.

## 83.5 Working systematically under `/mnt/c`

This practice is convenient but can significantly degrade Linux workload performance.

# 84. Recommended configuration for a development workstation

Typical approach:

```text
Windows 11
├── WSL à jour
├── Windows Terminal
├── VS Code
└── Ubuntu WSL 2
    ├── systemd
    ├── ~/projects
    ├── Git Linux
    ├── Python/Node/etc. Linux
    └── Docker selon stratégie choisie
```

Network:

```text
mirrored
```

if compatible with the context and the VPN in use.

Backups:

```text
Git remote + wsl --export pour l'environnement
```

# 85. Complete example of a clean installation

## 85.1 Administrator PowerShell

```powershell
wsl --install -d Ubuntu
```

Restart if prompted.

## 85.2 First launch of Ubuntu

Create the user.

Then:

```bash
sudo apt update
sudo apt full-upgrade
sudo apt install build-essential git curl ca-certificates
```

## 85.3 Verify systemd

```bash
ps -p 1 -o comm=
```

## 85.4 Create projects in Linux

```bash
mkdir -p ~/projects
cd ~/projects
```

## 85.5 From Windows

```powershell
wsl --version
wsl -l -v
```

## 85.6 Optional initial backup

After configuration:

```powershell
wsl --shutdown
wsl --export Ubuntu ubuntu-clean.tar
```

# 86. Lab 1 — Install and audit WSL 2

## Objective

Install a distribution and produce an audit report.

## Required work

1. Display Windows version;
2. Display WSL version;
3. List distributions;
4. Confirm WSL 2;
5. Identify the Linux distribution;
6. Identify the kernel;
7. Identify PID 1;
8. Measure RAM and disk;
9. Retrieve the IP address;
10. Confirm DNS resolution.

Possible commands:

```powershell
wsl --version
wsl --status
wsl -l -v
```

Then:

```bash
cat /etc/os-release
uname -a
ps -p 1 -o comm=
free -h
df -h /
ip addr
getent hosts example.com
```

## Deliverable

A table:

| Element | Value | Interpretation |
|---|---|---|
| Windows | ... | ... |
| WSL | ... | ... |
| Distribution | ... | ... |
| Kernel | ... | ... |
| PID 1 | ... | ... |
| Storage | ... | ... |
| Network | ... | ... |

# 87. Lab 2 — Measure the impact of `/mnt/c`

## Objective

Understand the cost of cross-file system access.

Create two directories:

```text
~/bench-wsl
/mnt/c/Users/<user>/bench-win
```

Create the same small project in both locations.

Measure, for example:

```bash
time git status
```

on a significant repository, or:

```bash
time find . -type f | wc -l
```

with many files.

Do not seek a "universal benchmark": observe the behavior of the actual machine.

## Question

Why does a workload consisting of thousands of small files amplify the cost of inter-system access?

# 88. Lab 3 — systemd Service

## Objective

Verify that WSL can run a modern Linux service.

Create:

```text
/etc/systemd/system/hello-wsl.service
```

Content:

```ini
[Unit]
Description=Exemple de service WSL

[Service]
Type=oneshot
ExecStart=/usr/bin/logger "hello from WSL systemd"

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl start hello-wsl.service
journalctl -u hello-wsl.service --no-pager
```

Verify the code and logs.

# 89. Lab 4 — Local Network Server

Under Linux:

```bash
mkdir -p ~/projects/http-test
cd ~/projects/http-test
printf 'WSL works\n' > index.html
python3 -m http.server 8000 --bind 0.0.0.0
```

From Windows:

```text
http://localhost:8000
```

Then analyze:

```bash
ss -ltnp | grep 8000
```

Questions:

1. Which interface is being listened to?
2. Which process owns the port?
3. Is the service accessible from the LAN?
4. Which firewall rule applies?
5. What network mode is WSL currently using?

# 90. Lab 5 — Distribution Backup and Clone

Export:

```powershell
wsl --export Ubuntu ubuntu-lab.tar
```

Import under a new name:

```powershell
wsl --import Ubuntu-Clone D:\WSL\Ubuntu-Clone .\ubuntu-lab.tar --version 2
```

List:

```powershell
wsl -l -v
```

Start:

```powershell
wsl -d Ubuntu-Clone
```

Compare:

```bash
id
hostname
cat /etc/os-release
```

After the lab, export what needs to be kept and then delete only the cloned distribution:

```powershell
wsl --unregister Ubuntu-Clone
```

> [!danger]
> Verify the name before `--unregister` without fail.

# 91. Lab 6 — WSLg

Under Ubuntu:

```bash
sudo apt update
sudo apt install x11-apps
```

Launch:

```bash
xclock
```

Observe:
- Integrated window in the Windows desktop;
- No VNC server to configure;
- No need for a full XFCE desktop;
- Graphical environment variables.

Inspect:

```bash
env | grep -E 'DISPLAY|WAYLAND|PULSE'
```

# 92. Essential Command Reference

| Need | Windows Command |
|---|---|
| Install WSL | `wsl --install` |
| List available distributions | `wsl -l -o` |
| Install Debian | `wsl --install -d Debian` |
| List installed distributions | `wsl -l -v` |
| Update WSL | `wsl --update` |
| Show version | `wsl --version` |
| Show status | `wsl --status` |
| Launch Ubuntu | `wsl -d Ubuntu` |
| Run a command | `wsl -d Ubuntu -- uname -a` |
| Terminate Ubuntu | `wsl --terminate Ubuntu` |
| Shut down all WSL | `wsl --shutdown` |
| Export | `wsl --export Ubuntu backup.tar` |
| Import | `wsl --import Name D:\WSL\Name backup.tar --version 2` |
| Remove a distribution | `wsl --unregister Name` |

# 93. Configuration Files Reference

| File | Side | Scope |
|---|---|---|
| `%UserProfile%\.wslconfig` | Windows | all WSL 2 distributions |
| `/etc/wsl.conf` | Linux | current distribution |
| `/etc/fstab` | Linux | distribution mounts |
| `/etc/resolv.conf` | Linux | DNS resolution, often generated |

# 94. Technical Choices Reference

| Need | Recommended Choice |
|---|---|
| Linux development on Windows workstation | WSL 2 |
| Occasional Linux GUI applications | WSLg |
| Full Linux desktop | VM or dedicated Linux machine |
| Files used by Linux tools | Linux file system |
| Files primarily used by Windows tools | Windows NTFS |
| Modern Windows 11 networking | test `mirrored` |
| Linux service | systemd |
| Distribution backup | `wsl --export` |
| Source code | Git + remote |
| USB | `usbipd-win` as needed |

# 95. Key Takeaways

1. **WSL 2 uses a real Linux kernel** in a utility VM managed by Windows.
2. **WSL 2 is the default architecture** for new distributions.
3. Modern installation starts with:

```powershell
wsl --install
```

4. Keep WSL updated with:

```powershell
wsl --update
```

5. `systemd` is supported by modern WSL 2.
6. WSLg replaces the older Xorg + VNC approaches for standard graphical applications.
7. For Linux tools, keep projects in:

```text
~/projects
```

rather than `/mnt/c/...`.
8. `/etc/wsl.conf` and `.wslconfig` do not have the same scope.
9. Modern WSL networking includes NAT, mirrored, DNS tunneling, auto proxy, and integration with Windows/Hyper-V firewall.
10. A major distribution should be backed up with:

```powershell
wsl --export
```

11. `wsl --unregister` is destructive.
12. WSL is an excellent development environment, but **not proof that production Linux will behave exactly the same way**.

# 96. Sources and documentation to maintain

> [!tip]
> WSL evolves faster than older Windows features built into the system. For an administrative command or a `.wslconfig` setting, check the current documentation and `wsl --help` rather than relying on a years-old recipe.

Official Microsoft documentation:

- WSL: <https://learn.microsoft.com/windows/wsl/>
- Installation: <https://learn.microsoft.com/windows/wsl/install>
- Commands: <https://learn.microsoft.com/windows/wsl/basic-commands>
- WSL 1 / WSL 2 comparison: <https://learn.microsoft.com/windows/wsl/compare-versions>
- Configuration: <https://learn.microsoft.com/windows/wsl/wsl-config>
- systemd: <https://learn.microsoft.com/windows/wsl/systemd>
- Files: <https://learn.microsoft.com/windows/wsl/filesystems>
- Networking: <https://learn.microsoft.com/windows/wsl/networking>
- WSLg: <https://learn.microsoft.com/windows/wsl/tutorials/gui-apps>
- Disk space management: <https://learn.microsoft.com/windows/wsl/disk-space>
- USB: <https://learn.microsoft.com/windows/wsl/connect-usb>
- Troubleshooting: <https://learn.microsoft.com/windows/wsl/troubleshooting>

# 97. Quick reference sheet

## Architecture

```text
WSL 1 = traduction des appels système
WSL 2 = vrai noyau Linux + VM utilitaire légère
```

## Installation

```powershell
wsl --install
```

## Update

```powershell
wsl --update
```

## Inspection

```powershell
wsl --version
wsl --status
wsl -l -v
```

## Full restart

```powershell
wsl --shutdown
```

## systemd

```bash
ps -p 1 -o comm=
systemctl status
```

## Linux project

```text
~/projects
```

## Windows from Linux

```bash
explorer.exe .
powershell.exe
```

## Linux from Windows

```powershell
wsl -d Ubuntu -- <commande>
```

## Backup

```powershell
wsl --export Ubuntu backup.tar
```

## Destructive removal

```powershell
wsl --unregister Ubuntu
```

## GUI

```text
WSLg
```

## Modern networking

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
autoProxy=true
firewall=true
```
