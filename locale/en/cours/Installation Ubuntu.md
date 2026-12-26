---
schema_version: 1
uid: 01M02EX5B7QEWMVB2Z4T9TCM2T
titre: Ubuntu Installation
type: procedure
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- gnu-linux
- ubuntu
- installation
resume: 'Perform a clean installation of Ubuntu Desktop or Server: version selection, image verification, UEFI/Secure Boot, partitioning, LVM/LUKS, network, SSH, post-installation, Subiquity/autoinstall automation, and troubleshooting.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-04-30
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B7KS75F157R5W7JZXC
empreinte_source: c9dd51d7f6f14fd1cd6fed83df319125
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 04 — Installer Ubuntu|4]].

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 1,373 to 7,194 words, complete replacement of previous text) verified on the same day: diagrams, titles, links, and dated statements checked. The previous version remains in the git history of the repository. Element not included: the step-by-step installation procedure for Ubuntu 22.04 (steps 01 to 08 and 04 bis), which is obsolete and not included.

# Installing Ubuntu

> [!abstract] Objective
> To know how to install **Ubuntu Desktop** or **Ubuntu Server** in a reproducible and secure manner, from version selection to post-installation checks. The course covers UEFI boot, Secure Boot, GPT, LVM, LUKS, networking with Netplan, SSH, updates, and automated installation with **Subiquity / autoinstall**.

See also: [[GNULinux]], [[Les distributions Linux]], [[Initialisation système et des services]], [[Sécurité avancée sous Linux]], [[Les protocoles de communications]], [[proc]], [[Les namespaces Linux]].

> [!important] Course status as of August 31, 2026
> The latest LTS version released is **Ubuntu 26.04.1 LTS "Resolute Raccoon"**, released on August 27, 2026. Ubuntu 24.04 LTS remains supported as well. For a new server or workstation intended to last, an **LTS** version is generally the best choice. Intermediate versions are released every six months but receive only nine months of updates.

---

# 1. What "Installing Ubuntu" Really Means

Installing a GNU/Linux system does not simply involve copying files to a disk. The installation prepares several layers:

```text
Firmware UEFI
   ↓
chargeur d'amorçage
   ↓
noyau Linux + initramfs
   ↓
système de fichiers racine /
   ↓
systemd et services
   ↓
session utilisateur / services serveur
```

During installation, you must make decisions about:

- the Ubuntu version;
- the CPU architecture;
- the UEFI boot mode;
- partitioning;
- encryption;
- user accounts;
- networking;
- SSH access for a server;
- updates;
- optionally, packages and services to install.

The quality of these decisions directly impacts:

- security;
- maintainability;
- ease of backup;
- restoration capability;
- upgrade ease;
- performance;
- lifespan of the installation.

---

# 2. Desktop, Server, Cloud, Core: Choosing the Right Edition

## 2.1 Ubuntu Desktop

Ubuntu Desktop provides, among other things:

- a GNOME graphical interface;
- NetworkManager;
- a web browser;
- graphical applications;
- components necessary for a workstation.

It is suitable for:

- a personal computer;
- a development workstation;
- a teaching workstation;
- a machine requiring a local graphical interface.

A graphical interface is not inherently "forbidden" on a server. However, on a remotely managed server, installing an unnecessary graphical stack:

- increases the number of packages;
- increases the amount of updates;
- increases the attack surface;
- consumes more memory and disk space;
- adds components to troubleshoot.

The best rule is therefore:

> [!tip]
> **Install only the components you actually need.**

## 2.2 Ubuntu Server

Ubuntu Server provides a more minimal base, designed for remote administration and services.

Common use cases:

- web server;
- database server;
- email server;
- DNS server;
- hypervisor or container host;
- application server;
- compute node;
- virtual machine.

The server installer is based on **Subiquity**.

## 2.3 Cloud Images

For a VM in a cloud or automated infrastructure, it is often preferable to use an **Ubuntu Cloud Image** rather than manually installing from an ISO.

These images are designed to be initialized with **cloud-init**.

## 2.4 Ubuntu Core

Ubuntu Core is a transactional edition based on snaps, primarily designed for appliances and IoT. It is not a variant of Ubuntu Server installed in the same manner.

---

# 3. Choosing the Version

## 3.1 Versioning Convention

Ubuntu uses the following format:

```text
AA.MM
```

Examples:

```text
24.04 → avril 2024
26.04 → avril 2026
26.10 → octobre 2026
```

Versions `.04` in even-numbered years are normally **LTS**.

## 3.2 LTS or Intermediate Version?

| Type | Cadence | Standard Support | Recommended Usage |
|---|---:|---:|---|
| LTS | 2 years | 5 years | production, servers, durable workstations |
| Intermediate | 6 months | 9 months | testing, very recent hardware, need for new features |

For a production server:

```text
LTS > version intermédiaire
```

unless a specific technical requirement exists.

## 3.3 Ubuntu Pro

Ubuntu Pro adds features such as:

- extended security coverage;
- ESM;
- Livepatch;
- compliance and hardening options.

However, it should not be confused with:

```text
LTS                = cycle de maintenance standard
Ubuntu Pro         = services de sécurité/support supplémentaires
unattended-upgrades = mécanisme d'installation automatique de mises à jour
Livepatch          = correctifs de noyau applicables sans redémarrage dans certains cas
```

---

# 4. Hardware Architecture

## 4.1 amd64

This is the standard architecture for Intel/AMD 64-bit PCs and servers.

Despite its name, `amd64` also works on Intel x86-64 processors.

## 4.2 arm64

`arm64` corresponds to AArch64.

It is commonly found on:

- ARM servers;
- development boards;
- certain embedded devices;
- certain cloud platforms.

## 4.3 Checking Architecture on an Existing Linux System

```bash
uname -m
```

Examples:

```text
x86_64  → amd64
aarch64 → arm64
```

For Debian package architecture:

```bash
dpkg --print-architecture
```

---

# 5. Prepare for Installation

Before making any disk modifications:

- back up data;
- verify that the backup is readable;
- identify the correct target disk;
- note the network configuration if it is static;
- keep encryption keys or passwords required;
- check if BitLocker is used in case of dual boot with Windows;
- verify the UEFI mode;
- download the ISO from an official source.

> [!danger]
> Incorrect disk selection during partitioning can immediately destroy data on another disk.

## 5.1 Inventory an Existing Linux Machine

Before reinstalling:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
```

```bash
findmnt
```

```bash
ip -br address
```

```bash
ip route
```

```bash
sudo efibootmgr -v
```

```bash
lspci -nn
```

```bash
sudo dmidecode -t system
```

## 5.2 Back Up the List of Packages

To save the package list from an existing Ubuntu installation, run the following command.

```bash
apt-mark showmanual > packages-manual.txt
```

This list is not a complete system backup, but it helps rebuild a workstation.

---

# 6. Download and Verify the ISO Image

Download images from official Ubuntu websites.

Server:

<https://ubuntu.com/download/server>

Desktop:

<https://ubuntu.com/download/desktop>

## 6.1 Why Verify an ISO?

Two distinct properties exist:

**Integrity**: Is the downloaded file identical to the published file?

**Authenticity**: Do the checksums come from the actual Ubuntu project?

A simple SHA-256 checksum verifies integrity if you already trust the published checksum. An OpenPGP signature additionally verifies the origin of the file containing the checksums.

## 6.2 SHA-256

Example:

```bash
sha256sum ubuntu-26.04.1-live-server-amd64.iso
```

Compare the result to the official `SHA256SUMS` file corresponding to the downloaded version.

If you have the `SHA256SUMS` file:

```bash
sha256sum -c SHA256SUMS 2>&1 | grep 'OK$'
```

The official verification tutorial is available here:

<https://ubuntu.com/tutorials/how-to-verify-ubuntu>

> [!important]
> Do not copy a fingerprint found on a forum or third-party site to "verify" an image downloaded from that same third-party site.

---

# 7. Create the Installation USB Key

Copying the ISO file into the USB filesystem **is not sufficient**. The image must be written as a bootable media.

## 7.1 From Ubuntu

The graphical tool **Startup Disk Creator** can be used.

From the command line, `dd` also works, but requires extreme caution:

```bash
lsblk
```

Identify the USB drive, for example `/dev/sdX`, then:

```bash
sudo dd if=ubuntu.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

Then:

```bash
sync
```

> [!danger]
> The destination must be the **disk** of the key (`/dev/sdX`), not a partition (`/dev/sdX1`). An error in `of=` can overwrite a system disk.

## 7.2 From Windows or macOS

Use a compatible image writing tool, for example the one mentioned in the Ubuntu documentation.

Current documentation:

<https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/>

---

# 8. Legacy BIOS and Modern UEFI

The term "BIOS" is still often used generically, but the majority of modern machines use **UEFI**.

## 8.1 UEFI

UEFI is gradually replacing the legacy BIOS and can notably:

- boot from an EFI system partition;
- manage boot entries;
- use Secure Boot;
- work naturally with GPT.

## 8.2 EFI Partition

On a UEFI installation, an **ESP** partition is normally found:

```text
EFI System Partition
FAT32
montée sur /boot/efi
```

It contains the EFI bootloaders.

## 8.3 Verify if Linux booted in UEFI

```bash
if [ -d /sys/firmware/efi ]; then
    echo UEFI
else
    echo BIOS/Legacy
fi
```

## 8.4 Boot Menu

Depending on the manufacturer, the boot menu can be accessed with:

```text
F12
F10
F9
Esc
```

It is generally preferable to use the temporary **Boot Menu** rather than permanently changing the boot order.

---

# 9. Secure Boot

Secure Boot allows the UEFI firmware to verify components of the boot chain before transferring execution to them.

Ubuntu supports Secure Boot on compatible configurations.

Therefore, it is generally **not necessary to disable Secure Boot** to install Ubuntu.

Third-party kernel modules may however require signing or a key enrollment mechanism, for example with MOK.

Check the status:

```bash
mokutil --sb-state
```

Possible result:

```text
SecureBoot enabled
```

> [!warning]
> Disabling Secure Boot solely to bypass an issue without understanding its root cause reduces a useful protection of the boot chain.

---

# 10. GPT and MBR

## 10.1 GPT

For a modern UEFI machine, prefer **GPT**.

GPT:
- is modern;
- does not have the historical limitation of four primary partitions in MBR;
- works well with large disks;
- is the natural choice with UEFI.

## 10.2 MBR / msdos

MBR remains useful for some hardware or old scenarios.

For a new modern installation:

```text
UEFI + GPT
```

is the reasonable default choice.

---

# 11. Understanding Disk Names

Names depend on the technology.

SATA/SCSI/USB:

```text
/dev/sda
/dev/sdb
```

NVMe:

```text
/dev/nvme0n1
/dev/nvme1n1
```

NVMe Partitions:

```text
/dev/nvme0n1p1
/dev/nvme0n1p2
```

Display disks clearly:

```bash
lsblk -d -o NAME,SIZE,MODEL,SERIAL,TRAN
```

Then partitions:

```bash
lsblk -f
```

---

# 12. Partitioning: Principles

Partitioning is not a competition to create the most partitions possible.

Each partition must serve a purpose:

- isolation;
- quotas or capacity;
- encryption;
- snapshots;
- restoration;
- separation of a workload;
- security constraints.

## 12.1 Simple Desktop Installation

For most desktops:

```text
ESP
/
swapfile éventuel
```

may suffice.

A separate `/home` partition is possible, but it never replaces a backup.

## 12.2 Server

On a server, separating certain volumes may be relevant when wanting to prevent a service from filling the root.

Examples:

```text
/var
/var/log
/var/lib
/var/lib/docker
/var/lib/postgresql
/srv
/tmp
```

But separation must be designed according to the server's usage.

> [!note]
> Contrary to an old statement in this course, **Ubuntu can perfectly use a separate `/var`**. This mount is common on servers. It simply requires that storage configuration and boot be consistent.

---

# 13. LVM

LVM stands for **Logical Volume Manager**.

It adds a management layer between physical devices and file systems.

```text
disque / partition
      ↓
PV = Physical Volume
      ↓
VG = Volume Group
      ↓
LV = Logical Volume
      ↓
système de fichiers
```

Example:

```text
/dev/nvme0n1p3
        ↓
       PV
        ↓
     vgubuntu
       /   \
      /     \
 lv_root   lv_var
```

## 13.1 Advantages

- more flexible resizing;
- creation of logical volumes;
- LVM snapshots;
- aggregation of multiple PVs into a VG;
- more flexible server storage organization.

## 13.2 Main Commands

```bash
pvs
```

```bash
vgs
```

```bash
lvs
```

Detailed view:

```bash
sudo lvs -a -o +devices
```

---

# 14. Encryption with LUKS

To encrypt a Linux volume, Ubuntu commonly uses **LUKS** via `cryptsetup`.

Typical stack:

```text
disque
  ↓
partition
  ↓
LUKS
  ↓
LVM
  ↓
volumes logiques
  ↓
ext4 / autre système de fichiers
```

Encryption primarily protects data **at rest**:

- Disk theft;
- Theft of the machine;
- Physical access to the powered-off storage.

It does not protect against an attacker who has already gained control of a running and unlocked system.

## 14.1 View encrypted volumes

```bash
lsblk -f
```

```bash
sudo cryptsetup status <nom_du_volume>
```

## 14.2 Back up critical information

Forgetting a secret passphrase or losing LUKS metadata can make data permanently inaccessible.

Backups remain mandatory, even with RAID, LVM, and encryption.

---

# 15. TPM-backed Encryption

Modern installer versions may offer, on certain hardware and scenarios, encryption using **TPM**.

In the current `autoinstall` syntax, Subiquity notably supports the `hybrid` layout with encryption:

```yaml
autoinstall:
  version: 1
  storage:
    layout:
      name: hybrid
      encrypted: true
```

This mechanism should not be confused with a simple LUKS unlocked by a passphrase.

> [!warning]
> The exact support for TPM encryption depends on the Ubuntu version, installer, firmware, Secure Boot, and hardware. Verify the documentation of the version actually deployed before standardizing an automated procedure.

---

# 16. Swap: Fixing a Misleading Rule

Swap can take the form of:

- a partition;
- a logical volume;
- a swap file.

Ubuntu Desktop commonly uses a **swapfile**.

## 16.1 Swap is not an equivalent extension to RAM

Swap is significantly slower than main memory.

It serves notably to:

- avoid certain abrupt memory shortages;
- move less frequently used memory pages;
- optionally support hibernation.

## 16.2 Should swap equal RAM?

No, not as a general rule.

The size depends on:

- the amount of RAM;
- the workload;
- the risk of OOM (Out Of Memory);
- hibernation;
- the size of memory images that need to be stored.

Hibernation imposes specific constraints and cannot be reduced to "create a swap partition equal to RAM."

## 16.3 View swap

```bash
swapon --show
```

```bash
free -h
```

---

# 17. Filesystems

The default reasonable choice for a standard Ubuntu installation often remains **ext4**.

Display filesystems:

```bash
lsblk -f
```

```bash
findmnt
```

Display space usage:

```bash
df -hT
```

> [!tip]
> Do not choose an exotic filesystem solely for a tempting feature. Verify repair tools, backup capabilities, monitoring support, and the team's experience managing the machine.

---

# 18. Installing Ubuntu Desktop

The exact graphical interface of the installer evolves from version to version. It is more robust to understand the decisions than to memorize button positions.

## 18.1 Start the live session

After booting from the USB key, Ubuntu Desktop generally allows:

- testing Ubuntu;
- installing Ubuntu.

The live mode is useful for:

- testing Wi-Fi;
- testing display;
- verifying keyboard;
- accessing files;
- diagnosing a system that no longer boots.

## 18.2 Choose language and keyboard

Test specific characters before installation:

```text
@  €  œ  |  \  {  }  [  ]
```

An incorrect keyboard layout can be particularly troublesome when entering an encryption passphrase.

## 18.3 Network

A network connection allows, among other things:

- updating the installer;
- retrieving certain packages;
- obtaining updates during installation.

Offline installation remains possible in many scenarios.

## 18.4 Installation type

Labels change depending on versions, but the decisions are generally:

- standard or minimal installation;
- third-party drivers/software;
- installation alongside another OS;
- disk wipe;
- manual partitioning;
- encryption according to version capabilities.

## 18.5 Summary before writing

Carefully read the summary.

Check especially:

- the correct disk;
- deleted partitions;
- created partitions;
- encryption mode;
- EFI partition;
- boot loader destination.

Once partitioning is validated, destructive modifications begin.

---

# 19. Dual boot with Windows

Dual boot requires more caution.

Before making changes:

1. back up Windows;
2. back up the BitLocker recovery key;
3. check BitLocker status;
4. free up space from Windows if possible;
5. keep UEFI boot mode;
6. do not accidentally delete the Windows ESP.

## 19.1 Avoid mixing boot modes

Avoid:

```text
Windows installé en UEFI
Ubuntu démarré/installé en mode Legacy
```

Prefer:

```text
Windows UEFI
Ubuntu UEFI
```

## 19.2 Fast Startup

Windows Fast Startup can leave some NTFS file systems in a state that makes mounting them from Linux problematic.

If both systems need to access the same NTFS volume, understand this interaction before forcing a write mount.

---

# 20. Ubuntu Server installation with Subiquity

Subiquity is the modern installer used by Ubuntu Server and also serves as the backend for the modern Desktop installer.

Documentation:

<https://canonical-subiquity.readthedocs-hosted.com/>

## 20.1 General flow

A typical interactive server installation includes:

1. language;
2. keyboard;
3. optional installer update;
4. network;
5. optional proxy;
6. Ubuntu mirror;
7. storage;
8. user profile;
9. optional Ubuntu Pro;
10. SSH;
11. optional additional components;
12. installation;
13. reboot.

## 20.2 Administrator profile

Ubuntu typically does not require using the root account directly for daily administration.

The first user can be granted `sudo` privileges.

Example:

```bash
sudo apt update
```

and not:

```bash
su -
```

as a reflex.

---

# 21. SSH during server installation

For a remote server, installing OpenSSH during installation is often relevant.

Subiquity knows how to:

- install `openssh-server`;
- import or declare public keys;
- allow or disallow password authentication.

After installation:

```bash
systemctl status ssh
```

Listening ports:

```bash
sudo ss -lntp
```

Connection:

```bash
ssh utilisateur@serveur.example.net
```

## 21.1 Public key

On the client machine:

```bash
ssh-keygen -t ed25519
```

Then install the public key:

```bash
ssh-copy-id utilisateur@serveur.example.net
```

For automated deployment, it's preferable to inject public keys during installation rather than starting with a temporary weak password.

---

# 22. Network: Netplan

Ubuntu uses **Netplan** as a declarative network configuration layer.

Files:

```text
/etc/netplan/*.yaml
```

Netplan then generates the backend configuration:

- `systemd-networkd`, commonly used on Server;
- `NetworkManager`, commonly used on Desktop.

## 22.1 Check status

```bash
ip -br address
```

```bash
ip route
```

```bash
netplan status -a
```

## 22.2 DHCP

Example:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1s0:
      dhcp4: true
```

Validate carefully:

```bash
sudo netplan try
```

Then:

```bash
sudo netplan apply
```

> [!important]
> On a remote machine, `netplan try` is preferable for risky changes: a bad configuration can cut off your SSH access.

## 22.3 Static IPv4

Example:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1s0:
      addresses:
        - 192.0.2.10/24
      routes:
        - to: default
          via: 192.0.2.1
      nameservers:
        addresses:
          - 192.0.2.53
          - 2001:db8::53
```

Networks `192.0.2.0/24` and `2001:db8::/32` are used here as documentation values: do not copy them as actual configuration.

## 22.4 DNS

Ubuntu commonly uses `systemd-resolved`.

Check status:

```bash
resolvectl status
```

Do not arbitrarily replace `/etc/resolv.conf` with a static file without understanding Netplan and `systemd-resolved`.

---

# 23. Hostname

Display:

```bash
hostnamectl
```

Change:

```bash
sudo hostnamectl hostname serveur01.example.net
```

Verify:

```bash
hostname
hostname -f
```

For a server exposed to the Internet, the hostname, direct DNS, and sometimes reverse DNS can be important for certain services, particularly email.

---

# 24. First Connection: Essential Checks

After the first boot:

```bash
cat /etc/os-release
```

```bash
uname -a
```

```bash
lsblk -f
```

```bash
findmnt
```

```bash
ip -br address
```

```bash
ip route
```

```bash
systemctl --failed
```

```bash
journalctl -p err -b
```

Also check the time:

```bash
timedatectl
```

---

# 25. System Update

After installation:

```bash
sudo apt update
```

Then:

```bash
sudo apt upgrade
```

If necessary:

```bash
sudo apt full-upgrade
```

Simplified difference:

- `apt update` refreshes the package indexes;
- `apt upgrade` upgrades packages without automatically removing installed packages;
- `apt full-upgrade` may change dependencies more broadly.

Check if a reboot is required:

```bash
if [ -f /var/run/reboot-required ]; then
    cat /var/run/reboot-required
fi
```

---

# 26. Automatic Updates

Ubuntu defaults to installing the `unattended-upgrades` package in standard configurations.

Verify:

```bash
dpkg -l unattended-upgrades
```

Main configuration:

```text
/etc/apt/apt.conf.d/20auto-upgrades
/etc/apt/apt.conf.d/50unattended-upgrades
```

Logs:

```text
/var/log/unattended-upgrades/
```

Check APT timers:

```bash
systemctl list-timers 'apt-*'
```

> [!important]
> Automating security patches does not eliminate the need to monitor failures, required reboots, and application regressions.

---

# 27. Packages: `apt`, snaps, and repositories

Ubuntu primarily uses Debian `.deb` packages via APT and can also use snaps.

## 27.1 Search

```bash
apt search nginx
```

## 27.2 Install

```bash
sudo apt install nginx
```

## 27.3 Remove

```bash
sudo apt remove nginx
```

## 27.4 Purge package configuration

```bash
sudo apt purge nginx
```

## 27.5 Clean up unnecessary dependencies

```bash
sudo apt autoremove
```

Do not run `autoremove` without reviewing the list of packages proposed for removal.

---

# 28. Drivers and microcodes

On Desktop, the additional drivers graphical tool may offer certain proprietary drivers.

From the command line:

```bash
ubuntu-drivers devices
```

To examine hardware:

```bash
lspci -k
```

CPU microcode may be provided as Ubuntu packages and updated independently of the UEFI firmware.

---

# 29. Firmware

On many PCs, `fwupd` allows distributing firmware updates via LVFS when the manufacturer publishes them.

View devices:

```bash
fwupdmgr get-devices
```

Refresh metadata:

```bash
sudo fwupdmgr refresh
```

View updates:

```bash
fwupdmgr get-updates
```

> [!warning]
> A firmware update is a different operation from a Linux package update. It may require a reboot and should be carefully scheduled on a server.

---

# 30. Firewall

Ubuntu provides **UFW** as a simple interface for configuring the firewall.

Status:

```bash
sudo ufw status verbose
```

Before enabling UFW on a server accessible only via SSH:

```bash
sudo ufw allow OpenSSH
```

Then:

```bash
sudo ufw enable
```

Verify:

```bash
sudo ufw status numbered
```

> [!danger]
> On a remote server, a firewall rule error can cut off your administrative access.

---

# 31. Time Synchronization

Correct time is essential for:

- TLS;
- logs;
- Kerberos;
- signatures;
- certificates;
- event correlation;
- distributed databases and applications.

Verify:

```bash
timedatectl
```

On modern Ubuntu Server, **chrony** is commonly used by default for network time synchronization.

```bash
systemctl status chrony
```

```bash
chronyc tracking
```

---

# 32. Logs and Diagnostics

The first diagnostic tool for a modern systemd-based system is often `journalctl`.

Current boot errors:

```bash
journalctl -p err -b
```

Kernel:

```bash
journalctl -k -b
```

A service:

```bash
journalctl -u ssh -b
```

Follow in real time:

```bash
journalctl -fu ssh
```

Failed services:

```bash
systemctl --failed
```

---

# 33. Verify Storage After Installation

Summary view:

```bash
lsblk -o NAME,SIZE,FSTYPE,FSVER,MOUNTPOINTS,UUID
```

Mounts:

```bash
findmnt
```

Space:

```bash
df -hT
```

Inodes:

```bash
df -ih
```

LVM:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Software RAID:

```bash
cat /proc/mdstat
```

SMART/NVMe, depending on hardware:

```bash
sudo smartctl -a /dev/sda
```

or:

```bash
sudo nvme smart-log /dev/nvme0
```

---

# 34. `/etc/fstab`

Persistent mounts are typically declared in:

```text
/etc/fstab
```

Prefer UUIDs over `/dev/sdX` names, which may change:

```bash
blkid
```

Example:

```text
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /srv ext4 defaults 0 2
```

After modification:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

Then verify:

```bash
findmnt
```

> [!danger]
> An error in `/etc/fstab` can disrupt booting. Test `mount -a` before rebooting.

---

# 35. Autoinstall: Replacing old preseeds

Old Debian/Ubuntu installers made extensive use of **preseed** files.

With Subiquity, modern automation uses **autoinstall**, in YAML.

```text
preseed / d-i → ancien mécanisme
Subiquity autoinstall → mécanisme moderne Ubuntu Server et Desktop pris en charge
```

Documentation:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/intro-to-autoinstall.html>

---

# 36. Minimal structure of an autoinstall file

Example:

```yaml
#cloud-config
autoinstall:
  version: 1
  locale: fr_FR.UTF-8
  keyboard:
    layout: fr
  identity:
    hostname: serveur01
    username: admin
    password: "$6$HASH_ICI"
  ssh:
    install-server: true
    allow-pw: false
    authorized-keys:
      - "ssh-ed25519 AAAA... cle-admin"
```

> [!danger]
> Never store passwords in plaintext in a Git repository. The `password` field expects a hash compatible with the relevant configuration. Installation secrets must be managed as secrets.

## 36.1 Generate a password hash

Using `openssl`:

```bash
openssl passwd -6
```

The result looks like:

```text
$6$...
```

For an automated infrastructure, SSH key authentication and a secret management strategy are preferable to a shared password.

---

# 37. Autoinstall: Storage

## 37.1 Direct layout

```yaml
autoinstall:
  version: 1
  storage:
    layout:
      name: direct
```

## 37.2 LVM

LVM layout is directly supported:

```yaml
autoinstall:
  version: 1
  storage:
    layout:
      name: lvm
```

## 37.3 LVM encrypted with a passphrase

```yaml
autoinstall:
  version: 1
  storage:
    layout:
      name: lvm
      password: "SECRET_LUKS"
```

> [!danger]
> This example illustrates the syntax. Do not place a real passphrase directly in a public repository or in a distributed ISO image.

## 37.4 Detailed configuration

For advanced needs, the `storage.config` section allows precise description of:

- disks;
- partitions;
- RAID;
- LVM;
- formats;
- mounts.

Before generalizing, validate the autoinstall in a disposable VM.

---

# 38. Autoinstall: Network

Example DHCP:

```yaml
#cloud-config
autoinstall:
  version: 1
  network:
    version: 2
    ethernets:
      enp1s0:
        dhcp4: true
```

For heterogeneous physical configurations, avoid assuming all machines will use exactly `enp1s0`.

Netplan can match an interface using `match`, for example based on its MAC address or other properties.

---

# 39. Autoinstall: Packages and late commands

Install packages:

```yaml
autoinstall:
  version: 1
  packages:
    - vim
    - curl
    - git
```

`late-commands` can execute operations at the end of installation.

However:

> [!tip]
> The more ad hoc shell logic an automated installation contains, the harder it becomes to test. Use autoinstall to establish a reproducible base, then use an appropriate configuration tool for the rest as infrastructure grows.

Examples of complementary tools:

- cloud-init;
- Ansible;
- Salt;
- Puppet;
- well-managed idempotent scripts.

---

# 40. Providing the autoinstall configuration

The recommended method typically uses **cloud-init**, often with the **NoCloud** datasource.

The cloud-config file contains:

```yaml
#cloud-config
autoinstall:
  version: 1
```

It can be distributed via an appropriate datasource.

Subiquity also accepts an `autoinstall.yaml` file placed on the media according to the documented rules.

Documentation:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/tutorial/providing-autoinstall.html>

> [!note]
> Since Ubuntu 24.04, the format with the top-level key `autoinstall:` is also accepted on the installation media according to Subiquity documentation.

---

# 41. Relationship between autoinstall and cloud-init

They do not serve the same purpose.

```text
cloud-init dans le système d'installation
            ↓
peut fournir la configuration autoinstall
            ↓
Subiquity installe le système cible
            ↓
cloud-init peut aussi configurer le système cible au premier boot
```

In a file:

```yaml
#cloud-config

autoinstall:
  version: 1
  user-data:
    # directives cloud-init appliquées au système cible
```

Cloud-init directives placed at the wrong level may apply to the installer's ephemeral system instead of the target system.

---

# 42. Retrieve the configuration generated by an installation

After an installation performed with Subiquity, a reproducible configuration base can be found in the installer logs, particularly:

```text
/var/log/installer/autoinstall-user-data
```

This is very useful for:

1. performing a correct interactive installation;
2. retrieving the configuration;
3. cleaning it up;
4. replacing specific values;
5. validating it;
6. testing it in a VM;
7. only then using it for automated deployment.

---

# 43. Testing an automated installation in a VM

Do not test a destructive configuration on a critical physical machine first.

A VM allows you to verify:

- partitioning;
- boot;
- cloud-init;
- users;
- SSH;
- packages;
- post-installation commands.

Example workflow:

```text
ISO Ubuntu
  +
autoinstall YAML
  ↓
VM jetable
  ↓
validation
  ↓
recréation complète
  ↓
validation de l'idempotence / reproductibilité
  ↓
matériel ou production
```

---

# 44. Remote Installation

A remote installation is riskier because a bad network or boot configuration can make the machine inaccessible.

Possible technologies:

- IPMI console;
- iDRAC;
- iLO;
- KVM over IP;
- serial console;
- PXE/iPXE;
- virtual BMC media;
- autoinstall.

Before a remote reinstallation, ideally have an independent **out-of-band** access that does not depend on the installed system.

> [!danger]
> SSH is not an out-of-band access: if the kernel, network, or root file system fails to boot, SSH will not save you.

---

# 45. PXE Installation: Principle

To deploy many machines:

```text
UEFI
 ↓
DHCP
 ↓
PXE / HTTPBoot / iPXE
 ↓
noyau + initrd installateur
 ↓
Subiquity
 ↓
autoinstall
 ↓
système installé
```

The details depend heavily on the network infrastructure and go beyond the scope of a beginner's manual installation.

The core idea is to separate:

- the network boot mechanism;
- the installation image;
- the autoinstall configuration;
- secrets;
- post-installation configuration.

---

# 46. Installation in a VM

An Ubuntu VM typically does not require the same choices as a physical machine.

Best practices:

- use virtio devices when the platform supports them;
- avoid unnecessarily complex partitioning;
- use cloud images if the hypervisor and automation support it;
- install the appropriate guest agent for the platform;
- do not treat a snapshot as an independent backup.

## 46.1 QEMU/KVM

Identify virtualization:

```bash
systemd-detect-virt
```

Example:

```text
kvm
```

---

# 47. Post-Installation: Minimal Server Security

Checklist:

- updates installed;
- time synchronized;
- named user account;
- direct root access avoided;
- SSH via key;
- password authentication disabled when context allows;
- firewall;
- only necessary ports open;
- backups configured;
- monitoring;
- logs collected;
- reboot strategy for updates;
- secrets outside public files;
- system documentation.

List ports:

```bash
sudo ss -lntup
```

List enabled services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

View processes:

```bash
ps auxf
```

---

# 48. Backup: Do Not Confuse Mechanisms

These technologies are not equivalent:

```text
RAID       ≠ sauvegarde
LVM        ≠ sauvegarde
snapshot   ≠ sauvegarde indépendante
chiffrement ≠ sauvegarde
réplication ≠ forcément sauvegarde
```

A proper backup strategy must address:

- what to back up?
- where?
- at what frequency?
- how many versions?
- which offline/off-site copy?
- how to restore?
- when was the last restoration test?

---

# 49. Version Upgrade

An LTS installation is not frozen forever.

Before a `do-release-upgrade`:

1. read the release notes;
2. back up;
3. test restoration;
4. fully update the current version;
5. check third-party repositories;
6. verify disk space;
7. plan a fallback console;
8. test critical applications.

Command:

```bash
sudo do-release-upgrade
```

> [!important]
> The availability of an automatic version upgrade may be intentionally delayed after the release of a new LTS. For example, after the release of 26.04.1, Canonical announced that the automatic migration offer from 24.04 would be delayed by a few weeks to integrate certain regression fixes.

---

# 50. Troubleshooting: The Machine Does Not Boot from the Key

Verify:

1. Has the image been truly written and not copied?
2. Does the key appear in the UEFI menu?
3. Does the media match the architecture?
4. Is the SHA-256 sum correct?
5. Does the key work on another machine?
6. Does another USB port work?
7. Is the firmware up to date?
8. Is a USB boot setting blocking the boot?

Avoid immediately disabling all UEFI protections at random.

---

# 51. Troubleshooting: Installer does not see the disk

Possible causes:

- RAID controller;
- Intel RST/VMD mode;
- Missing driver;
- Faulty device;
- Firmware configuration;
- NVMe disk not detected;
- Disk already used by a specific configuration.

From a shell:

```bash
lsblk
```

```bash
lspci -nnk
```

```bash
dmesg | grep -Ei 'nvme|ata|scsi|raid|vmd'
```

> [!warning]
> Changing a storage controller from RAID/RST to AHCI on an existing Windows machine can prevent Windows from booting if the transition wasn't prepared. Do not change this setting blindly.

---

# 52. Troubleshooting: No network

Identify interfaces:

```bash
ip -br link
```

```bash
ip -br address
```

Driver:

```bash
lspci -k
```

Route:

```bash
ip route
```

DNS:

```bash
resolvectl status
```

Test layer by layer:

```bash
ping -c 3 192.0.2.1
```

Then a real external IP address reachable in your environment, then a DNS name.

Do not conclude "Internet is down" if only DNS is broken.

---

# 53. Troubleshooting: System boots in emergency mode

Start by reading the error:

```bash
journalctl -xb
```

Check failed units:

```bash
systemctl --failed
```

Common causes after manual changes include:

- Error in `/etc/fstab`;
- Incorrect UUID;
- Disk missing;
- Damaged filesystem;
- Encrypted volume not unlocked;
- Mount dependency.

Check:

```bash
blkid
```

```bash
cat /etc/fstab
```

```bash
findmnt --verify
```

---

# 54. Troubleshooting: GRUB / UEFI

Inspect UEFI entries:

```bash
sudo efibootmgr -v
```

Check the EFI partition:

```bash
findmnt /boot/efi
```

```bash
ls -l /boot/efi/EFI/
```

In case of repair, first identify:

- Whether the system was installed in UEFI mode;
- What the ESP is;
- Where the root is located;
- Whether the disk is encrypted;
- Whether LVM is used.

Randomly copying a "GRUB repair" command can worsen a dual-boot configuration.

---

# 55. Troubleshooting: Verify current boot

Boot time:

```bash
systemd-analyze
```

Slow units:

```bash
systemd-analyze blame
```

Critical chain:

```bash
systemd-analyze critical-chain
```

Previous boot:

```bash
journalctl -b -1
```

Current boot:

```bash
journalctl -b
```

---

# 56. Essential commands after installation

## Version

```bash
cat /etc/os-release
```

## Kernel

```bash
uname -r
```

## CPU

```bash
lscpu
```

## RAM

```bash
free -h
```

## Disks

```bash
lsblk -f
```

## Space

```bash
df -hT
```

## Mounts

```bash
findmnt
```

## Network

```bash
ip -br a
```

## Routes

```bash
ip route
```

## DNS

```bash
resolvectl status
```

## Ports

```bash
sudo ss -lntup
```

## Failed services

```bash
systemctl --failed
```

## Boot errors

```bash
journalctl -p err -b
```

## Updates

```bash
sudo apt update && apt list --upgradable
```

---

# 57. Reproducible production installation

A professional installation should be rebuildable without relying on the administrator's memory.

Bad model:

```text
installer manuellement
cliquer un peu partout
modifier des fichiers à la main
oublier ce qui a été fait
```

Better model:

```text
image officielle vérifiée
        ↓
autoinstall versionné
        ↓
secrets injectés séparément
        ↓
configuration post-installation automatisée
        ↓
tests
        ↓
supervision
        ↓
sauvegardes testées
```

This model makes the infrastructure:

- explainable;
- testable;
- reproducible;
- auditable;
- easier to restore.

---

# 58. Practical exercise — Desktop installation

## Objective

Install an Ubuntu Desktop LTS in a VM or on a lab machine.

## Steps

1. Download the official image;
2. Verify its SHA-256;
3. Boot in UEFI mode;
4. Test the live session;
5. Identify disks;
6. Install Ubuntu;
7. Apply updates;
8. Gather system information;
9. Verify Secure Boot;
10. Produce a report.

## Commands to include in the report

```bash
cat /etc/os-release
uname -r
lsblk -f
findmnt
ip -br a
ip route
mokutil --sb-state
systemctl --failed
```

---

# 59. Practical exercise — Ubuntu Server

## Objective

Install an Ubuntu Server LTS and manage it exclusively remotely.

## Constraints

- UEFI;
- GPT;
- LVM;
- SSH;
- Ed25519 key;
- No SSH password after key validation;
- UFW firewall;
- Updates;
- Documented network;
- Defined backup.

## Verification

```bash
hostnamectl
```

```bash
lsblk -f
```

```bash
sudo pvs && sudo vgs && sudo lvs
```

```bash
ip -br a
```

```bash
sudo ss -lntup
```

```bash
sudo ufw status verbose
```

```bash
systemctl --failed
```

```bash
journalctl -p err -b
```

---

# 60. Practical Exercise — Autoinstall

## Objective

Transform an interactive installation into a reproducible one.

1. create a reference server installation;
2. retrieve:

```text
/var/log/installer/autoinstall-user-data
```

3. remove specific data;
4. replace secrets;
5. inject an SSH key;
6. configure storage;
7. test in a new VM;
8. verify that SSH works;
9. destroy the VM;
10. repeat the installation without human intervention.

The exercise is only valid if the machine is **recreatable**, not simply if "the installation worked once".

---

# 61. Final Checklist

Before considering an installation complete:

- [ ] official image obtained;
- [ ] image integrity verified;
- [ ] prior backup performed;
- [ ] UEFI used when hardware allows;
- [ ] Secure Boot left enabled unless documented justification exists;
- [ ] correct disk selected;
- [ ] partitioning documented;
- [ ] encryption used when risk justifies it;
- [ ] passphrase / recovery key securely backed up;
- [ ] network functional;
- [ ] DNS functional;
- [ ] time synchronized;
- [ ] updates installed;
- [ ] SSH key configured if server;
- [ ] listening ports verified;
- [ ] firewall configured;
- [ ] `systemctl --failed` checked;
- [ ] journal errors verified;
- [ ] backups configured;
- [ ] restoration planned/testable;
- [ ] configuration reproducible or documented.

---

# 62. Common Mistakes to Avoid

> [!failure] Copying the ISO to the USB drive
> An ISO must be written as a bootable image.

> [!failure] Disabling Secure Boot reflexively
> Ubuntu normally works with Secure Boot. First seek the actual cause of the problem.

> [!failure] Following an old BIOS/MBR tutorial on a UEFI PC
> Understand the boot mode before partitioning.

> [!failure] Creating `/home` and believing you have a backup
> A separate partition remains on the same disk and can be lost with it.

> [!failure] Applying "swap = RAM" everywhere
> Swap size depends on actual need, especially hibernation.

> [!failure] Disabling SSH password before testing the key
> Always keep a session or console backup during the change.

> [!failure] Editing Netplan directly on a remote server without a safety net
> Use `netplan try` and maintain out-of-band access for critical systems.

> [!failure] Storing secrets in versioned `autoinstall.yaml`
> Separate configuration from secrets.

> [!failure] Considering a snapshot as a backup
> Test an independent restoration.

---

# 63. Summary

For a standard new installation in 2026:

```text
Ubuntu LTS
  +
image officielle vérifiée
  +
UEFI / GPT
  +
Secure Boot si compatible
  +
partitionnement simple et justifié
  +
LUKS si chiffrement nécessaire
  +
Netplan
  +
mises à jour automatiques supervisées
  +
SSH par clé sur serveur
  +
sauvegardes testées
```

For multiple machines:

```text
Subiquity + autoinstall + cloud-init
              ↓
configuration post-installation automatisée
              ↓
tests et supervision
```

The goal is not simply to get a machine that boots. A good installation must be **secure, understandable, maintainable, and reproducible**.

---

# 64. Official References

Ubuntu — release cycle and support:

<https://ubuntu.com/about/release-cycle>

Ubuntu Server 26.04.1 LTS:

<https://ubuntu.com/download/server>

Ubuntu Server documentation:

<https://ubuntu.com/server/docs/>

Subiquity installation documentation:

<https://canonical-subiquity.readthedocs-hosted.com/>

Basic server installation:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/basic-server-installation.html>

Storage configuration:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/configure-storage.html>

Introduction to autoinstall:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/intro-to-autoinstall.html>

Autoinstall reference:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/reference/autoinstall-reference.html>

Provide autoinstall configuration:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/tutorial/providing-autoinstall.html>

Cloud-init / autoinstall relationship:

<https://canonical-subiquity.readthedocs-hosted.com/en/latest/explanation/cloudinit-autoinstall-interaction.html>

Netplan in Ubuntu Server:

<https://ubuntu.com/server/docs/explanation/networking/about-netplan/>

Automatic updates:

<https://ubuntu.com/server/docs/how-to/software/automatic-updates/>

Ubuntu Server security tips:

<https://ubuntu.com/server/docs/explanation/security/security_suggestions/>

Verify an Ubuntu image:

<https://ubuntu.com/tutorials/how-to-verify-ubuntu>

Create a bootable USB stick:

<https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/>
