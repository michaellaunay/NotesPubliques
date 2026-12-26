---
schema_version: 1
uid: 01M02EX5B7ETJDMGCVMHX6138D
titre: System Initialization and Services
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- gnu-linux
- demarrage
- systemd
resume: 'Comprehensive course on GNU/Linux boot and modern service management: UEFI/BIOS, GRUB 2, kernel and initramfs, PID 1, systemd units, dependencies, targets, journal, timers, activation, cgroups, hardening, and diagnostics.'
niveau: intermediaire
prerequis:
- '[[GNULinux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-04-28
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B7ES318ZHXECH7A9JH
empreinte_source: dee77519a7752663f7fafc2ce693af58
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 09 — Démarrage, init et services|9]].

# System Initialization and Service Management under GNU/Linux

> [!abstract] Objective
> Understand the entire Linux boot process — firmware, bootloader, kernel, initramfs, PID 1 — then manage services with systemd as it exists in 2026: units and drop-ins, targets, dependencies, timers, logging, hardening, containers, and modern tools, while situating SysV and Upstart in historical context.

See also: [[GNULinux]], [[Les distributions Linux]], [[Sécurité avancée sous Linux]], [[Les namespaces Linux]], [[proc]], [[Docker]].

> [!note] Course Status
> This course primarily describes **systemd**, the default system and service manager for many modern GNU/Linux distributions. Examples target a recent Debian/Ubuntu, Fedora, or Arch Linux distribution. The versions actually shipped by a distribution may be older than the upstream version.

> [!important] Reference Version
> As of August 29, 2026, **systemd 261.2** is the latest stable upstream release; systemd 262 is still in release candidate phase. Therefore, it is always necessary to verify the version present on the machine before using a recent directive:
>
> ```bash
> systemd --version
> ```

## Objectives

By the end of this course, one should be able to:

- explain the entire boot chain of a Linux machine;
- distinguish between BIOS, UEFI, boot loader, kernel, initramfs, and PID 1;
- understand the role of GRUB 2 without using the outdated terminology of GRUB Legacy;
- identify the actual initialization system in use;
- understand the systemd unit model;
- create and maintain a robust `.service` unit;
- reason correctly about dependencies and boot order;
- use targets, timers, sockets, paths, mounts, and automounts;
- administer system and user services;
- leverage `journalctl` and diagnostic tools;
- limit CPU, memory, and processes using cgroups;
- harden a service using systemd's sandboxing mechanisms;
- analyze slow or failing boot sequences;
- distinguish systemd from older SysVinit and Upstart.

## Table of Contents

1. The boot chain of a Linux system
2. BIOS, UEFI, and Secure Boot
3. GRUB 2
4. The kernel and initramfs
5. PID 1 and initialization systems
6. systemd architecture
7. systemd units
8. Where are units stored?
9. Managing services with `systemctl`
10. Writing a `.service` unit
11. Service types and supervision
12. Dependencies and boot order
13. Targets and legacy runlevels
14. Logging with `journalctl`
15. systemd timers
16. Socket and path activation
17. Mounts, automounts, and generators
18. User services
19. cgroups, slices, and resource management
20. Identity, directories, and credentials
21. Service hardening
22. Boot performance analysis
23. Diagnosis and recovery
24. Transient units with `systemd-run`
25. Designing a production service
26. SysVinit, Upstart, and other init systems
27. Practical exercises
28. Checklist and reference commands

---

# 1. The boot chain of a Linux system

Modern GNU/Linux system startup is a **chain of responsibilities**. Do not confuse the different components:

```text
Mise sous tension
      │
      ▼
Firmware BIOS ou UEFI
      │
      ▼
Chargeur d'amorçage
GRUB / systemd-boot / autre
      │
      ▼
Noyau Linux + ligne de commande
      │
      ▼
initramfs / early userspace
      │
      ▼
Montage du vrai système racine
      │
      ▼
PID 1 : généralement systemd
      │
      ▼
Unités, services, montages, sockets…
      │
      ▼
Sessions utilisateurs / environnement graphique
```

Each step prepares the next step.

## 1.1 Firmware

The firmware initializes the hardware sufficiently to search for a boot target.

Depending on the machine, this is primarily:

- **BIOS** on older PC machines;
- **UEFI** on most modern machines.

The firmware is not the Linux kernel and does not typically directly launch system services.

## 1.2 Bootloader

The bootloader typically selects and loads:

- the Linux kernel;
- initramfs;
- the command line passed to the kernel.

GRUB 2 is a common bootloader, but it is not mandatory.

## 1.3 Linux Kernel

Once executed, the kernel:

- initializes the processor and memory;
- initializes its subsystems;
- detects accessible devices;
- loads built-in drivers;
- uses initramfs if necessary;
- mounts the actual root filesystem or has another component mount it;
- launches the first user-space process.

This first process receives the **PID 1**.

## 1.4 PID 0 and PID 1

A common simplification is to say that "PID 0 is the scheduler." This is not a good description.

PID 0 corresponds to the **swapper/idle task** created by the kernel. The scheduler is a kernel subsystem; it is not simply "the PID 0 process."

The process with **PID 1** is the first process in user space. On systems running systemd, the following command identifies it.

```bash
ps -p 1 -o pid,comm,args
```

Example:

```text
PID COMMAND         COMMAND
  1 systemd         /sbin/init
```

The path `/sbin/init` may be a symbolic link to systemd.

---

# 2. BIOS, UEFI, and Secure Boot

## 2.1 Traditional BIOS

On a traditional BIOS machine, the firmware traditionally reads the first bootable sector of a disk.

Historically, the **MBR** is 512 bytes and contains:

- boot code;
- the MBR partition table;
- a signature.

This size constraint explains historical multi-step architectures.

## 2.2 UEFI

UEFI does not work like a BIOS that simply executes code contained in the MBR.

An UEFI installation typically uses an **EFI System Partition (ESP)**, formatted as FAT.

It can be identified with:

```bash
findmnt /boot/efi
lsblk -f
```

EFI executables are typically located under:

```text
/boot/efi/EFI/
```

For example:

```text
EFI/ubuntu/shimx64.efi
EFI/ubuntu/grubx64.efi
```

The exact name depends on the distribution and architecture.

## 2.3 UEFI Entries

Under Linux, UEFI boot entries can be inspected with:

```bash
efibootmgr -v
```

The command typically requires administrative privileges for certain modification operations.

## 2.4 Secure Boot

**UEFI Secure Boot** verifies a cryptographic chain of trust before executing certain boot components.

A common chain on Ubuntu is:

```text
UEFI Secure Boot
   ↓
shim signé
   ↓
GRUB signé
   ↓
noyau signé
   ↓
modules selon politique de signature
```

Secure Boot is not disk encryption.

It primarily aims to prevent the execution of unauthorized boot code.

To check its status on certain distributions:

```bash
mokutil --sb-state
```

---

# 3. GRUB 2

**GRUB** stands for **GRand Unified Bootloader**.

GRUB 2 can notably:

- present a boot menu;
- load multiple kernels;
- pass a command line to the kernel;
- read many filesystems;
- boot from BIOS or UEFI;
- dynamically load modules;
- read LVM and various RAID configurations depending on available modules.

## 3.1 Do Not Confuse GRUB Legacy and GRUB 2

The old course described GRUB 2 with:

```text
stage 1 → stage 1.5 → stage 2
```

This terminology is from **GRUB Legacy**.

In GRUB 2:

- `boot.img` plays a role similar to the old stage 1 in BIOS mode;
- `core.img` contains the essential core for booting;
- additional features are loaded via `*.mod` files;
- there is no single "stage 2" file equivalent to that of GRUB Legacy.

In UEFI, GRUB is executed as an EFI application.

## 3.2 Important Files

On Debian/Ubuntu:

```text
/etc/default/grub
/etc/grub.d/
/boot/grub/grub.cfg
```

The file:

```text
/boot/grub/grub.cfg
```

is **generated** and should generally not be modified directly.

To make persistent configuration changes:

1. modify `/etc/default/grub` or the appropriate scripts in `/etc/grub.d/`;
2. regenerate the configuration.

On Debian/Ubuntu:

```bash
sudo update-grub
```

This command is a wrapper around the appropriate GRUB tools.

## 3.3 Inspecting the Configuration

```bash
grep -v '^#' /etc/default/grub
```

To see the generated entries:

```bash
grep '^menuentry ' /boot/grub/grub.cfg
```

The exact format may vary.

## 3.4 Temporarily Modify the Kernel Line

From the GRUB menu:

1. select the entry;
2. press `e`;
3. locate the line `linux`;
4. temporarily modify the parameters;
5. boot with `Ctrl+X` or `F10` depending on the interface.

The modification does not persist after reboot.

## 3.5 Useful kernel parameters

Examples:

```text
root=UUID=...
ro
rw
quiet
systemd.unit=rescue.target
systemd.unit=emergency.target
init=/bin/bash
```

> [!warning]
> `init=/bin/bash` bypasses most of the usual initialization and should only be used for controlled troubleshooting, typically with physical access and after understanding the state of the file systems.

To see the actual line received by the kernel:

```bash
cat /proc/cmdline
```

## 3.6 Identify the kernel and initramfs

```bash
uname -r
ls -lh /boot/vmlinuz-* /boot/initrd.img-* 2>/dev/null
```

On other distributions, names and locations may vary.

---

# 4. The kernel and initramfs

## 4.1 Why an initramfs?

The kernel cannot always mount the real root filesystem immediately.

It may need to:

- load a storage module;
- assemble a RAID;
- activate LVM;
- unlock a LUKS volume;
- discover the root device;
- boot from the network.

The **initramfs** then provides a small temporary user space in RAM.

## 4.2 initrd and initramfs

The terms are sometimes used interchangeably in file names, but technically:

- an older **initrd** was a RAM disk image;
- an **initramfs** is a decompressed archive placed in the kernel's initial RAM filesystem.

A file named `initrd.img-*` on Debian/Ubuntu may therefore contain a modern initramfs.

## 4.3 Inspecting an initramfs

On Debian/Ubuntu:

```bash
lsinitramfs /boot/initrd.img-"$(uname -r)" | less
```

To regenerate it:

```bash
sudo update-initramfs -u
```

On Fedora/RHEL, the common tool is `dracut`.

## 4.4 Transition to the real root filesystem

After storage preparation, the early userspace switches to the real `/` and launches the real PID 1.

The details depend on the distribution and the initramfs used.

---

# 5. PID 1 and initialization systems

PID 1 has a special role under Linux.

It must, among other things:

- initialize the user space;
- launch or orchestrate services;
- adopt orphaned processes in some cases;
- collect terminated processes attached to it;
- manage system shutdown and reboot.

## 5.1 Identify PID 1

```bash
ps -p 1 -o comm=
```

or:

```bash
readlink -f /sbin/init
```

## 5.2 Some init systems

Notable examples include:

- systemd;
- SysVinit;
- OpenRC;
- runit;
- s6;
- historically Upstart.

This course focuses on systemd.

## 5.3 Historical correction: Debian and Upstart

Debian **did not use Upstart as the default initialization system**.

The main Debian path was:

```text
SysVinit → systemd
```

systemd has been the default init for Debian since **Debian 8 Jessie**.

Upstart was primarily used by Ubuntu for several years before Ubuntu switched to systemd with Ubuntu 15.04.

## 5.4 SysV and modern systemd compatibility

Historically, systemd could automatically convert some SysV `/etc/init.d/*` scripts into transient units.

However, **systemd 260 (March 17, 2026) upstream removed support for System V service scripts**: `systemd-sysv-generator`, `systemd-sysv-install`, and `rc-local.service` have been removed.

This does not mean all Linux systems immediately lost compatibility — Ubuntu 26.04 LTS and Fedora 44 were released with systemd 259, which still maintains it:

- distributions may ship older versions;
- they may maintain their own compatibility mechanisms;
- well-maintained software must now provide native systemd units when systemd is the target.

---

# 6. systemd architecture

systemd is not just a program that "launches scripts at boot".

It forms a set of specialized components.

Among them:

- `systemd` : system manager / PID 1;
- `systemctl` : administration interface;
- `journald` : journal collection;
- `logind` : sessions and seats;
- `udevd` : device events;
- `tmpfiles` : temporary file creation/cleanup;
- `sysusers` : declarative creation of system users/groups;
- `networkd` : network management on certain installations;
- `resolved` : name resolution on certain installations;
- `timesyncd` : simple time synchronization on certain installations;
- `systemd-run` : transient units.

Not all distributions enable all these components.

## 6.1 systemd and D-Bus

systemd exposes an API via **D-Bus**.

`systemctl` is therefore not simply a wrapper that executes shell scripts: it communicates with the systemd manager.

## 6.2 systemd and cgroups

systemd organizes processes within the **control groups** hierarchy.

This enables, among other things:

- tracking all descendants of a service;
- stopping them as a group;
- limiting CPU and memory;
- organizing services, sessions, and containers.

To observe the hierarchy:

```bash
systemd-cgls
```

## 6.3 On-demand activation

A service does not necessarily need to start at boot.

systemd can trigger work via:

- socket;
- timer;
- path change;
- device;
- dependency;
- D-Bus request;
- mount.

---

# 7. systemd Units

The central object in systemd is the **unit** (*unit*).

A unit has a name with a suffix indicating its type.

## 7.1 Main Types

| Suffix | Role |
|---|---|
| `.service` | process/service |
| `.socket` | activation socket |
| `.timer` | time-based triggering |
| `.path` | path monitoring |
| `.mount` | mount point |
| `.automount` | automatic mount |
| `.target` | grouping/synchronization point |
| `.device` | device exposed to systemd |
| `.swap` | swap space |
| `.slice` | cgroup resource group |
| `.scope` | externally registered processes |

Other more specialized types exist.

## 7.2 View Loaded Units

```bash
systemctl list-units
```

Only services:

```bash
systemctl list-units --type=service
```

Failed units:

```bash
systemctl --failed
```

## 7.3 Loaded Units vs Unit Files

Do not confuse:

```bash
systemctl list-units
```

and:

```bash
systemctl list-unit-files
```

The first command mainly shows the state of the manager; the second focuses on installed unit files and their activation status.

---

# 8. Where Are Units Stored?

Exact paths vary slightly between distributions.

A common organization is:

```text
/usr/lib/systemd/system/   unités fournies par les paquets
/lib/systemd/system/       chemin historique ou équivalent selon distribution
/run/systemd/system/       unités/configuration transitoires
/etc/systemd/system/       configuration administrateur locale
```

## 8.1 Essential Rule

You generally **should not modify directly** the unit provided under `/usr/lib/systemd/system` or `/lib/systemd/system`.

A package update could overwrite your changes.

Instead, create:

- a local unit in `/etc/systemd/system/`;
- or a **drop-in**.

## 8.2 View the Effective Unit

```bash
systemctl cat ssh.service
```

The SSH service name may be `ssh.service` or `sshd.service` depending on the distribution.

## 8.3 Modify with a Drop-in

```bash
sudo systemctl edit exemple.service
```

This typically creates:

```text
/etc/systemd/system/exemple.service.d/override.conf
```

Example:

```ini
[Service]
Restart=on-failure
RestartSec=5s
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart exemple.service
```

`systemctl edit` usually runs the necessary `daemon-reload` upon successful completion, but understanding this step explicitly remains important.

## 8.4 View Calculated Properties

```bash
systemctl show exemple.service
```

Targeted examples:

```bash
systemctl show exemple.service -p FragmentPath -p DropInPaths
systemctl show exemple.service -p ActiveState -p SubState
```

---

# 9. Managing Services with systemctl

## 9.1 Status

```bash
systemctl status nginx.service
```

The `.service` suffix can often be omitted:

```bash
systemctl status nginx
```

## 9.2 Start and Stop

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
```

## 9.3 Reload Daemon Configuration

If the program can reread its configuration without restarting:

```bash
sudo systemctl reload nginx
```

This is unrelated to:

```bash
sudo systemctl daemon-reload
```

`daemon-reload` instructs **systemd** to reread the unit files.

## 9.4 Difference Between start and enable

`start` acts immediately:

```bash
sudo systemctl start nginx
```

`enable` prepares activation for future boots or targets:

```bash
sudo systemctl enable nginx
```

These two operations are independent.

To perform both:

```bash
sudo systemctl enable --now nginx
```

## 9.5 Disable

```bash
sudo systemctl disable nginx
```

or disable and stop:

```bash
sudo systemctl disable --now nginx
```

## 9.6 Mask

`mask` is stronger than `disable`.

```bash
sudo systemctl mask exemple.service
```

A masked unit normally cannot be started, even by dependency.

To unmask:

```bash
sudo systemctl unmask exemple.service
```

## 9.7 Testing states in a script

```bash
systemctl is-active --quiet nginx.service
systemctl is-enabled --quiet nginx.service
systemctl is-failed --quiet nginx.service
```

The return code is usable by a shell script.

## 9.8 Presets

**Presets** express the default policy of a distribution or administrator regarding unit activation.

```bash
systemctl preset exemple.service
```

Do not confuse `preset` with `enable`.

---

# 10. Writing a .service unit

Take a fictional application:

```text
/usr/local/bin/demo-worker
```

## 10.1 Simple example

Create:

```text
/etc/systemd/system/demo-worker.service
```

with:

```ini
[Unit]
Description=Worker de démonstration
After=network.target

[Service]
Type=exec
ExecStart=/usr/local/bin/demo-worker
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now demo-worker.service
```

## 10.2 Main sections

A service unit often contains:

```ini
[Unit]
...

[Service]
...

[Install]
...
```

`[Unit]` describes relationships with other units.

`[Service]` describes the process and its environment.

`[Install]` indicates how the unit is attached when `enable` is used.

## 10.3 ExecStart is not a shell

This is a fundamental rule.

This is generally not interpreted as in Bash:

```ini
ExecStart=/usr/bin/echo bonjour > /tmp/message
```

The redirection `>` is not automatically interpreted by a shell.

If a shell is truly necessary:

```ini
ExecStart=/bin/sh -c 'echo bonjour > /tmp/message'
```

But it's better to avoid adding a shell if the program can be started directly.

## 10.4 Multiple commands

For services that accept it:

```ini
ExecStartPre=/usr/local/bin/demo-check-config
ExecStart=/usr/local/bin/demo-worker
ExecReload=/bin/kill -HUP $MAINPID
ExecStopPost=/usr/local/bin/demo-cleanup
```

The rules depend on the `Type=` of the service.

## 10.5 Environment variables

Directly:

```ini
Environment=APP_MODE=production
```

or from a file:

```ini
EnvironmentFile=/etc/demo-worker/environment
```

> [!warning]
> Environment variables are not a good solution for all secrets. They can be exposed in various contexts. For secrets, see **credentials systemd** and dedicated application mechanisms later.

## 10.6 Service user

```ini
User=demo
Group=demo
```

A network daemon does not need to run as root simply because it runs in the background.

## 10.7 Directories managed by systemd

```ini
RuntimeDirectory=demo-worker
StateDirectory=demo-worker
CacheDirectory=demo-worker
LogsDirectory=demo-worker
```

This often avoids fragile `mkdir/chown` scripts.

---

# 11. Service types and supervision

`Type=` tells systemd how to determine that the service has started.

## 11.1 Type=exec

For many new simple services:

```ini
Type=exec
ExecStart=/usr/local/bin/demo-worker
```

`Type=exec` waits for the binary execution to succeed before considering the startup phase complete.

## 11.2 Type=simple

```ini
Type=simple
ExecStart=/usr/local/bin/demo-worker
```

The configured process becomes the main process, and systemd does not perform additional availability synchronization.

## 11.3 Type=oneshot

For a task that runs and then exits:

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/prepare-demo
```

With:

```ini
RemainAfterExit=yes
```

the unit can remain considered active after the process ends.

## 11.4 Type=notify

An application integrated with `sd_notify()` can inform systemd when it is truly ready:

```ini
Type=notify
NotifyAccess=main
```

This is preferable to arbitrary delays when the application can emit a readiness notification.

## 11.5 Type=forking

Used for some historical daemons that detach themselves:

```ini
Type=forking
PIDFile=/run/ancien-daemon.pid
```

For a new program, it's usually simpler to **stay in the foreground** and let systemd supervise the process.

## 11.6 Automatic restart

For long-running services:

```ini
Restart=on-failure
RestartSec=3s
```

Avoid an uncontrolled restart loop.

Startup limits can be configured, for example:

```ini
[Unit]
StartLimitIntervalSec=60s
StartLimitBurst=5
```

## 11.7 Watchdog

Compatible applications can use systemd's watchdog:

```ini
WatchdogSec=30s
```

The process must send the expected watchdog notifications.

Simply adding `WatchdogSec=` does not turn an incompatible application into a properly monitored one.

---

# 12. Dependencies and startup order

This is one of the most misunderstood parts of systemd.

> [!important]
> **Dependency** and **order** are two orthogonal concepts.

## 12.1 Wants and Requires

```ini
Wants=postgresql.service
```

expresses a relatively weak dependency.

```ini
Requires=postgresql.service
```

expresses a stronger dependency.

But this does not mean by itself: "must start after PostgreSQL".

## 12.2 After and Before

The order is expressed separately:

```ini
After=postgresql.service
```

To request and order:

```ini
[Unit]
Requires=postgresql.service
After=postgresql.service
```

## 12.3 Why this separation?

It allows systemd to start units in parallel that do not have ordering constraints between them.

## 12.4 Other useful relationships

Some important directives:

- `Wants=`;
- `Requires=`;
- `Requisite=`;
- `BindsTo=`;
- `PartOf=`;
- `Conflicts=`;
- `Before=`;
- `After=`.

They do not all have the same semantics.

## 12.5 PartOf

Example:

```ini
[Unit]
PartOf=demo.target
```

This can allow propagating certain stop/restart operations from the specified unit.

## 12.6 Network: network.target is not "Internet ready"

A common pitfall:

```ini
After=network.target
```

does not guarantee that:

- an IP address is configured;
- DNS works;
- Internet is reachable;
- a remote server is ready.

For a service that actually requires a configured network, you might need:

```ini
Wants=network-online.target
After=network-online.target
```

but this synchronization can slow down boot and should only be used if the service truly needs it.

A server that **provides** a network service generally does not need to wait for `network-online.target`.

## 12.7 Viewing dependencies

```bash
systemctl list-dependencies demo-worker.service
```

Reverse direction:

```bash
systemctl list-dependencies --reverse demo-worker.service
```

---

# 13. Targets and old runlevels

A `.target` is primarily used to **group and synchronize** units.

Examples:

- `basic.target`;
- `multi-user.target`;
- `graphical.target`;
- `rescue.target`;
- `emergency.target`;
- `shutdown.target`.

## 13.1 Default target

```bash
systemctl get-default
```

To change:

```bash
sudo systemctl set-default multi-user.target
```

or:

```bash
sudo systemctl set-default graphical.target
```

## 13.2 Changing the current target

```bash
sudo systemctl isolate multi-user.target
```

> [!warning]
> `isolate` can stop units not part of the new target. It should not be used remotely without understanding the consequences, particularly on the network and SSH session.

## 13.3 SysV runlevels

Historically, SysVinit used numeric levels.

The exact semantics vary by distribution.

A common representation is:

| Runlevel | Common meaning |
|---|---|
| 0 | shutdown |
| 1 | single-user / rescue mode |
| 2–4 | multi-user modes depending on distribution |
| 5 | often graphical on some distributions |
| 6 | reboot |

It is incorrect to consider levels 2, 3, and 5 as universally identical across all Unix/Linux systems.

## 13.4 Compatibility aliases for systemd

systemd historically provides aliases such as:

```text
runlevel3.target → multi-user.target
runlevel5.target → graphical.target
```

However, the native approach to use remains **named targets**.

## 13.5 Rescue and emergency modes

To switch to rescue mode:

```bash
sudo systemctl rescue
```

Emergency mode is even more minimal:

```bash
sudo systemctl emergency
```

These commands significantly disrupt the current system.

---

# 14. Logging with journalctl

`systemd-journald` collects many events:

- stdout/stderr of services;
- kernel messages;
- syslog messages forwarded;
- metadata about units and processes.

## 14.1 Service logs

```bash
journalctl -u nginx.service
```

Follow in real time:

```bash
journalctl -fu nginx.service
```

## 14.2 Current boot

```bash
journalctl -b
```

Previous boot:

```bash
journalctl -b -1
```

List known boots:

```bash
journalctl --list-boots
```

## 14.3 Kernel messages

```bash
journalctl -k
```

Limited equivalent to current boot:

```bash
journalctl -k -b
```

## 14.4 Priority

Only `err` and higher:

```bash
journalctl -p err
```

As of today:

```bash
journalctl --since today
```

## 14.5 Structured logs

The journal preserves fields such as:

- `_SYSTEMD_UNIT`;
- `_PID`;
- `_UID`;
- `_COMM`;
- `PRIORITY`.

Example:

```bash
journalctl _SYSTEMD_UNIT=sshd.service
```

## 14.6 Persistence

Depending on configuration, the journal can be:

- volatile in `/run/log/journal`;
- persistent under `/var/log/journal`.

To check disk usage:

```bash
journalctl --disk-usage
```

Controlled cleanup:

```bash
sudo journalctl --vacuum-time=30d
```

An appropriate policy must be defined based on audit needs and disk space.

---

# 15. systemd Timers

Timers can replace many uses of cron while benefiting from:

- systemd dependencies;
- the journal;
- supervision;
- cgroups;
- optional persistence;
- a controlled random delay.

## 15.1 Associated Service

`/etc/systemd/system/demo-backup.service`:

```ini
[Unit]
Description=Sauvegarde de démonstration

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/demo-backup
```

## 15.2 Timer

`/etc/systemd/system/demo-backup.timer`:

```ini
[Unit]
Description=Lance la sauvegarde quotidienne

[Timer]
OnCalendar=daily
Persistent=true
RandomizedDelaySec=15m

[Install]
WantedBy=timers.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now demo-backup.timer
```

## 15.3 Viewing Timers

```bash
systemctl list-timers --all
```

## 15.4 Testing an OnCalendar Expression

```bash
systemd-analyze calendar 'Mon..Fri 08:00'
```

## 15.5 Persistent=true

If the timer should have run during machine shutdown, `Persistent=true` generally triggers the task after the next boot.

This applies to calendar-based timers, not all timer types.

## 15.6 RandomizedDelaySec

On a fleet of thousands of machines, avoid running a task at exactly the same second everywhere:

```ini
RandomizedDelaySec=30m
```

This reduces herd effects (*thundering herd*).

## 15.7 Monotonic Timers

Examples:

```ini
OnBootSec=10min
OnUnitActiveSec=1h
```

These timers do not rely solely on calendar time.

---

# 16. Socket and Path Activation

## 16.1 Socket Activation

systemd can open a socket before the daemon.

The service starts only when a connection arrives.

Conceptual example:

```ini
[Socket]
ListenStream=127.0.0.1:9000
```

The service must be designed or configured to accept the socket passed by systemd.

This technique can:

- parallelize boot;
- start a service on demand;
- keep a listening point during certain restarts.

## 16.2 Viewing Sockets

```bash
systemctl list-sockets
```

## 16.3 Path Activation

A `.path` unit can trigger a unit when a path changes.

Example:

```ini
[Path]
PathExists=/var/lib/demo/trigger
Unit=demo-import.service

[Install]
WantedBy=paths.target
```

Activate:

```bash
sudo systemctl enable --now demo-import.path
```

## 16.4 Limitations of Path Units

This mechanism does not replace a reliable event bus for all needs.

Consider:

- event frequency;
- races;
- persistence;
- expected semantics on restart.

---

# 17. Mounts, Automounts, and Generators

systemd converts many system resources into units.

## 17.1 Mount Units

A mount `/srv/data` corresponds to:

```text
srv-data.mount
```

The name results from path escaping.

To calculate it:

```bash
systemd-escape --path --suffix=mount /srv/data
```

## 17.2 /etc/fstab and Generators

systemd uses **generators** at boot and during certain reloads to produce units from external sources like `/etc/fstab`.

Thus, keeping `/etc/fstab` is fully compatible with systemd.

## 17.3 Viewing systemd Mounts

```bash
systemctl list-units --type=mount
```

## 17.4 Automount

An `.automount` unit delays mounting until the first access.

This can be useful for:

- NFS;
- network file systems;
- rarely used resources.

## 17.5 Network Dependencies for Remote Mounts

Network file systems are handled specially and may depend on `network-online.target` based on their configuration.

Avoid manually creating conflicting network dependencies when a mount unit already creates them.

---

# 18. User Services

systemd also exists at the user level.

## 18.1 User Manager

A session can have its own:

```text
systemd --user
```

Commands run with:

```bash
systemctl --user status
```

## 18.2 Location of User Units

Default location:

```text
~/.config/systemd/user/
```

Example:

```text
~/.config/systemd/user/sync-notes.service
```

## 18.3 Example

```ini
[Unit]
Description=Synchronisation des notes

[Service]
Type=oneshot
ExecStart=%h/bin/sync-notes
```

Then:

```bash
systemctl --user daemon-reload
systemctl --user start sync-notes.service
```

## 18.4 Linger

By default, the user manager's lifetime depends on sessions and logind's policy.

For some user services that must continue without an open session:

```bash
loginctl enable-linger "$USER"
```

This decision has resource and security implications.

## 18.5 Session Variables

A `--user` service does not automatically inherit the interactive shell's full environment.

Therefore, avoid assuming:

- `PATH` is the same;
- an SSH agent is available;
- exported variables from `.bashrc` exist.

---

# 19. cgroups, Slices, and Resource Management

On modern systems, systemd relies on **cgroups**, often in a unified cgroup v2 hierarchy.

## 19.1 View the tree

```bash
systemd-cgls
```

## 19.2 Slices

Services are organized into slices.

Examples:

```text
system.slice
user.slice
machine.slice
```

## 19.3 Limit memory

```ini
[Service]
MemoryMax=512M
```

## 19.4 Limit CPU

```ini
[Service]
CPUQuota=50%
```

## 19.5 Limit the number of tasks

```ini
[Service]
TasksMax=200
```

## 19.6 Apply a property temporarily

Example:

```bash
sudo systemctl set-property demo-worker.service MemoryMax=512M
```

Depending on the options used, the modification may be persistent.

## 19.7 Observe resources

```bash
systemd-cgtop
```

## 19.8 Why limit?

A malfunctioning daemon should not be able to:

- consume all the RAM;
- create an unlimited number of processes;
- monopolize all the CPUs.

The systemd limits complement application-level controls and monitoring.

---

# 20. Identity, directories, and credentials

## 20.1 DynamicUser

For services that do not require a permanent Unix identity:

```ini
[Service]
DynamicUser=yes
```

systemd dynamically assigns a service identity.

This mechanism works particularly well with:

```ini
StateDirectory=demo
CacheDirectory=demo
LogsDirectory=demo
```

## 20.2 RuntimeDirectory

```ini
RuntimeDirectory=demo
```

creates an appropriate location under `/run` for the service.

## 20.3 systemd credentials

Modern versions of systemd provide a **credentials** mechanism to pass sensitive or configuration data to a service as controlled files.

Example:

```ini
[Service]
LoadCredential=api-token:/etc/demo/api-token
ExecStart=/usr/local/bin/demo-worker
```

The program receives a credentials directory via the environment defined by systemd, rather than a secret directly placed on the command line.

You still need to properly protect the source file and understand the threat model.

## 20.4 systemd-creds

`systemd-creds` allows manipulating credentials and, depending on the platform and configuration, encrypting/sealing them.

See:

```bash
systemd-creds --help
man systemd-creds
```

Available functions depend on the systemd version and hardware.

---

# 21. Service hardening

systemd provides many directives that leverage Linux kernel mechanisms to reduce a service's privileges.

> [!important]
> Hardening must be **tested**. Blindly enabling all options can break the service.

## 21.1 NoNewPrivileges

```ini
NoNewPrivileges=yes
```

prevents the process and its descendants from gaining new privileges through mechanisms like setuid/setgid and file capabilities.

## 21.2 PrivateTmp

```ini
PrivateTmp=yes
```

isolates the service's temporary space.

## 21.3 ProtectSystem

```ini
ProtectSystem=strict
```

makes large parts of the filesystem read-only or inaccessible in the service's mount namespace.

You then precisely open the necessary writeable zones using the dedicated directives.

## 21.4 ProtectHome

```ini
ProtectHome=yes
```

reduces access to user directories.

## 21.5 PrivateDevices

```ini
PrivateDevices=yes
```

limits access to devices.

## 21.6 Kernel protection

Examples:

```ini
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
```

## 21.7 Capabilities

For a service that only needs to listen on a privileged port, it is often unnecessary to grant all root privileges.

Example:

```ini
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE
```

You must understand the implications of capabilities before assigning them.

## 21.8 RestrictAddressFamilies

For a service exclusively IPv4/IPv6:

```ini
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
```

## 21.9 RestrictNamespaces

```ini
RestrictNamespaces=yes
```

can prevent the creation of additional namespaces if the service does not require them.

## 21.10 SystemCallFilter

systemd can limit system call families via seccomp:

```ini
SystemCallFilter=@system-service
```

You must verify actual compatibility with the program.

## 21.11 Hardened example

```ini
[Unit]
Description=API de démonstration
After=network.target

[Service]
Type=exec
DynamicUser=yes
ExecStart=/usr/local/bin/demo-api
Restart=on-failure
RestartSec=5s

StateDirectory=demo-api
RuntimeDirectory=demo-api

NoNewPrivileges=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectSystem=strict
ProtectHome=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
RestrictNamespaces=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes

MemoryMax=512M
TasksMax=200

[Install]
WantedBy=multi-user.target
```

`MemoryDenyWriteExecute=yes` may be incompatible with some JIT runtimes. In such cases, adjust the profile rather than disabling hardening without analysis.

## 21.12 Evaluate hardening

```bash
systemd-analyze security demo-api.service
```

The obtained score is **an indicator**, not proof that the service is secure.

A vulnerable application remains vulnerable even within a well-configured sandbox.

## 21.13 View effective sandboxing

```bash
systemctl show demo-api.service \
  -p NoNewPrivileges \
  -p ProtectSystem \
  -p ProtectHome \
  -p PrivateTmp \
  -p CapabilityBoundingSet
```

---

# 22. Startup performance analysis

## 22.1 Overall time

```bash
systemd-analyze time
```

Typical output:

```text
Startup finished in ... (kernel) + ... (userspace) = ...
```

## 22.2 Longest services

```bash
systemd-analyze blame
```

> [!warning]
> A long unit in `blame` isn't necessarily the cause of the overall delay: units can run in parallel.

## 22.3 Critical path

```bash
systemd-analyze critical-chain
```

For a single unit:

```bash
systemd-analyze critical-chain graphical.target
```

The **critical chain** is often more useful than `blame` to understand what's actually blocking a target.

## 22.4 SVG graph

```bash
systemd-analyze plot > boot.svg
```

You can then open `boot.svg` in a browser.

## 22.5 Verify a unit

```bash
systemd-analyze verify /etc/systemd/system/demo-worker.service
```

This validation detects several configuration errors, but not all functional errors in the program.

---

# 23. Diagnosis and recovery

## 23.1 Diagnosis method

When a service fails to start:

1. observe its state;
2. read its logs;
3. read the effective unit file;
4. check dependencies;
5. check user, paths, and permissions;
6. test the program outside systemd if applicable;
7. check sandboxing mechanisms;
8. check resource limits;
9. verify the actual environment available.

## 23.2 Detailed state

```bash
systemctl status demo-worker.service
```

## 23.3 Logs

```bash
journalctl -u demo-worker.service -b --no-pager
```

## 23.4 Effective configuration

```bash
systemctl cat demo-worker.service
```

## 23.5 Properties

```bash
systemctl show demo-worker.service
```

## 23.6 Reset failed

After correction:

```bash
sudo systemctl reset-failed demo-worker.service
```

This resets the failed state and associated counters; it doesn't fix the underlying cause of the failure.

## 23.7 Service process

```bash
systemctl status demo-worker.service
systemd-cgls /system.slice/demo-worker.service
```

## 23.8 Why does "it works in my shell" but not in systemd?

Common causes:

- Different `PATH`;
- Incorrect `WorkingDirectory`;
- Different user;
- Missing permissions;
- Unloaded shell variables;
- No TTY available;
- Secret not available;
- systemd sandbox;
- Network not yet available;
- Relative file assumed in current directory.

A good service uses **absolute paths** and an explicit environment.

## 23.9 Emergency target from GRUB

You can temporarily add to the kernel line:

```text
systemd.unit=emergency.target
```

or:

```text
systemd.unit=rescue.target
```

The difference between rescue and emergency should be known before use: emergency provides an even more minimal environment.

## 23.10 Boot failure due to mount

Examine:

```bash
systemctl --failed
journalctl -b -p warning
systemctl status local-fs.target
```

Then check `/etc/fstab`, UUIDs, and options.

```bash
findmnt --verify
blkid
```

---

# 24. Transient units with systemd-run

`systemd-run` allows running a program in a dynamically created unit.

## 24.1 Run a supervised command

```bash
systemd-run --unit=demo-date /usr/bin/date
```

## 24.2 With memory limit

```bash
systemd-run --unit=demo-job \
  --property=MemoryMax=256M \
  /usr/local/bin/demo-job
```

## 24.3 Interactive scope

To run a command in a scope:

```bash
systemd-run --scope /usr/bin/bash
```

## 24.4 Temporary timer

```bash
systemd-run --on-active=10m /usr/local/bin/demo-job
```

For permanent production tasks, a proper versioned `.service`/`.timer` pair is often more readable.

---

# 25. Designing a production service

Consider a fictional Python daemon installed in:

```text
/opt/myapi/.venv/bin/myapi
```

It should:

- listen on a non-privileged port;
- run without root;
- write its state under `/var/lib/myapi`;
- restart on failure;
- have resource limits;
- not access home directories.

## 25.1 Complete unit

```ini
[Unit]
Description=API MyAPI
Documentation=https://example.invalid/docs/myapi
Wants=network-online.target
After=network-online.target

[Service]
Type=exec
DynamicUser=yes
ExecStart=/opt/myapi/.venv/bin/myapi --config /etc/myapi/config.toml
Restart=on-failure
RestartSec=5s
TimeoutStartSec=30s
TimeoutStopSec=30s

StateDirectory=myapi
RuntimeDirectory=myapi
CacheDirectory=myapi

NoNewPrivileges=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectSystem=strict
ProtectHome=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
RestrictNamespaces=yes
LockPersonality=yes

MemoryMax=1G
TasksMax=256

[Install]
WantedBy=multi-user.target
```

## 25.2 Question each directive

Even in this example, you should ask:

- Does the application really need `network-online.target`?
- Does it use a JIT that would make certain protections incompatible?
- Does it need to read certificates?
- Does it need to write elsewhere than in `StateDirectory`?
- Does it need access to a device?
- Does it need to receive a credential?

A production unit is an **explicit contract of dependencies and privileges**.

## 25.3 Deployment

After installation:

```bash
sudo systemd-analyze verify /etc/systemd/system/myapi.service
sudo systemctl daemon-reload
sudo systemctl enable --now myapi.service
systemctl status myapi.service
```

Then:

```bash
journalctl -u myapi.service -b
systemd-analyze security myapi.service
```

## 25.4 Atomic update

During application deployment:

1. prepare the new version;
2. verify its configuration;
3. switch the path/version;
4. restart or reload the service;
5. check readiness and logs;
6. maintain a rollback strategy.

systemd does not replace a deployment mechanism, but provides reliable supervision of the process.

---

# 26. SysVinit, Upstart, and Other Init Systems

This chapter is primarily historical and serves to understand older systems.

## 26.1 SysVinit

SysVinit traditionally organizes around:

- `/etc/inittab`;
- scripts in `/etc/init.d/`;
- directories `/etc/rc?.d/`;
- numeric runlevels.

Scripts often begin with links `Sxx` or `Kxx` depending on startup or shutdown.

## 26.2 Why systemd Changed the Model

Limitations of traditional approaches include:

- sometimes implicit dependencies;
- complex shell scripts;
- difficulty supervising processes that fork;
- limited or fragile parallelization;
- uneven integration of logs and resources.

systemd instead proposes a declarative unit graph and supervision based on cgroups.

## 26.3 Upstart

Upstart was an **event-driven** init system initially developed by Canonical.

It was notably used by Ubuntu before systemd.

Historical concepts:

- jobs;
- events;
- `initctl`;
- Upstart configuration files.

Upstart should not be learned as a recommended solution for a modern distribution.

## 26.4 systemd 260 and the End of the Upstream SysV Converter

An important evolution in 2026: systemd 260 removed native upstream support for SysV service scripts.

Practical consequence for a software maintainer:

> provide a proper `.service` unit and no longer assume that an `/etc/init.d/mon-service` will be automatically translated by all future versions of systemd.

## 26.5 OpenRC, runit, and s6

systemd is not the only possible model.

Other systems prioritize:

- simplicity;
- independent supervision;
- Unix portability;
- composition of specialized tools.

The choice depends on the distribution and technical goals.

---

# 27. Practical Exercises

# Lab 1 — Reconstruct Your System’s Boot Sequence

Objective: identify the entire boot chain of your machine.

Commands:

```bash
systemd --version
ps -p 1 -o pid,comm,args
cat /proc/cmdline
uname -r
findmnt /
findmnt /boot/efi 2>/dev/null || true
```

Questions:

1. BIOS or UEFI?
2. What is PID 1?
3. Which kernel is running?
4. Where is the root?
5. Which initramfs corresponds to the kernel?

# Lab 2 — Examine GRUB Without Modifying Anything

```bash
cat /etc/default/grub
ls -l /boot/grub 2>/dev/null
```

Identify:

- timeout;
- kernel options;
- potential recovery mode.

Do not modify `grub.cfg`.

# Lab 3 — Explore Units

```bash
systemctl list-units --type=service
systemctl list-unit-files --type=service
systemctl --failed
```

Choose a service and display:

```bash
systemctl cat cron.service 2>/dev/null || systemctl cat crond.service
```

# Lab 4 — Create a One-Shot Service

Create `/usr/local/bin/hello-systemd`:

```bash
#!/bin/sh
set -eu
printf 'Bonjour depuis systemd à %s\n' "$(date -Is)"
```

Then:

```bash
sudo chmod 0755 /usr/local/bin/hello-systemd
```

Create:

```text
/etc/systemd/system/hello-systemd.service
```

```ini
[Unit]
Description=TP oneshot systemd

[Service]
Type=oneshot
ExecStart=/usr/local/bin/hello-systemd
```

Test:

```bash
sudo systemctl daemon-reload
sudo systemctl start hello-systemd.service
journalctl -u hello-systemd.service --no-pager
```

# Lab 5 — Add a Timer to the Service from Lab 4

Create:

```text
/etc/systemd/system/hello-systemd.timer
```

```ini
[Unit]
Description=Déclenche hello-systemd

[Timer]
OnBootSec=2min
OnUnitActiveSec=1h

[Install]
WantedBy=timers.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hello-systemd.timer
systemctl list-timers --all
```

# Lab 6 — Understand Order and Dependencies

Create two oneshots `database-ready.service` and `app-start.service`.

In the second:

```ini
[Unit]
Requires=database-ready.service
After=database-ready.service
```

Compare with a version that contains only `Requires=`.

Observe:

```bash
systemctl list-dependencies app-start.service
```

# Lab 7 — Journal and Previous Boot

```bash
journalctl --list-boots
journalctl -b -p warning
journalctl -b -1 -p err
```

Identify three significant events and their originating unit.

# Lab 8 — Limit a Service

Temporarily add to a lab service:

```ini
[Service]
MemoryMax=128M
TasksMax=32
```

Then observe:

```bash
systemctl show hello-systemd.service -p MemoryMax -p TasksMax
```

# Lab 9 — Gradually Harden

On a lab service, successively test:

```ini
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
PrivateDevices=yes
```

After each change:

```bash
sudo systemctl daemon-reload
sudo systemctl restart mon-lab.service
systemctl status mon-lab.service
journalctl -u mon-lab.service -n 30
```

Objective: understand which resource becomes inaccessible and why.

# Lab 10 — Analyze Boot Time

```bash
systemd-analyze time
systemd-analyze blame | head -20
systemd-analyze critical-chain
```

Explain why the first line of `blame` is not necessarily "the culprit" for slow boot.

# Lab 11 — User Service

Create:

```text
~/.config/systemd/user/hello-user.service
```

```ini
[Unit]
Description=Service utilisateur de démonstration

[Service]
Type=oneshot
ExecStart=/usr/bin/printf Bonjour-systemd-user
```

Then:

```bash
systemctl --user daemon-reload
systemctl --user start hello-user.service
systemctl --user status hello-user.service
```

# Lab 12 — Audit an Existing Unit

Choose a real service and produce a report with:

- source file;
- drop-ins;
- user;
- `Type=`;
- dependencies;
- activation target;
- restart strategy;
- CPU/memory limits;
- sandboxing measures;
- logs;
- score `systemd-analyze security`;
- three possible improvements.

---

# 28. Checklist and reference commands

## 28.1 Before creating a service

- [ ] Can the program stay in the foreground?
- [ ] Which user should run it?
- [ ] Does it really need root?
- [ ] What files does it need to read?
- [ ] Where should it write?
- [ ] What network access does it actually require?
- [ ] Should it wait for the network or simply listen?
- [ ] What restart policy is appropriate?
- [ ] What timeouts are reasonable?
- [ ] What CPU/RAM/process limits should be set?
- [ ] What systemd protections are compatible?
- [ ] How will secrets be provided?
- [ ] How will its availability be verified?
- [ ] How will the previous version be reverted?

## 28.2 Daily commands

```bash
systemctl status SERVICE
systemctl start SERVICE
systemctl stop SERVICE
systemctl restart SERVICE
systemctl reload SERVICE
systemctl enable SERVICE
systemctl enable --now SERVICE
systemctl disable SERVICE
systemctl mask SERVICE
systemctl unmask SERVICE
systemctl cat SERVICE
systemctl show SERVICE
systemctl --failed
```

## 28.3 After modifying a unit

```bash
sudo systemctl daemon-reload
sudo systemd-analyze verify /etc/systemd/system/mon-service.service
sudo systemctl restart mon-service.service
systemctl status mon-service.service
journalctl -u mon-service.service -b
```

## 28.4 Boot diagnosis

```bash
systemd-analyze time
systemd-analyze blame
systemd-analyze critical-chain
journalctl -b
journalctl -b -1
systemctl --failed
```

## 28.5 Timers

```bash
systemctl list-timers --all
systemd-analyze calendar daily
```

## 28.6 Resources

```bash
systemd-cgls
systemd-cgtop
systemctl show SERVICE -p MemoryCurrent -p MemoryMax -p TasksCurrent -p TasksMax
```

## 28.7 Security

```bash
systemd-analyze security SERVICE
systemctl show SERVICE -p NoNewPrivileges -p ProtectSystem -p ProtectHome
```

---

# Key points

1. Booting is a chain **firmware → bootloader → kernel → initramfs → PID 1**.
2. The terminology **stage 1 / 1.5 / 2 belongs to GRUB Legacy**, not to the actual GRUB 2 architecture.
3. systemd is the PID 1 for many distributions, but it's also a manager of units, dependencies, resources, and activation.
4. A dependency `Requires=` or `Wants=` does not automatically imply an order: `After=`/`Before=` is a separate dimension.
5. `start` and `enable` do not mean the same thing.
6. Targets are systemd's native model; numeric runlevels are merely a compatibility legacy.
7. Timers, sockets, and paths allow starting tasks on demand rather than at boot.
8. `journalctl` is the central tool for diagnosing systemd services.
9. Cgroups allow tracking and limiting a service's resources.
10. systemd sandboxing reduces the attack surface, but must be adapted to the program and does not replace application security.
11. Since systemd 260, the upstream project no longer directly supports SysV service scripts: a modern application must provide a native unit.

# References

## systemd

- systemd documentation: <https://systemd.io/>
- Manual pages: <https://www.freedesktop.org/software/systemd/man/latest/>
- `systemd.unit`: <https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html>
- `systemd.service`: <https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html>
- `systemd.exec`: <https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html>
- `systemd.timer`: <https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html>
- `systemd.special`: <https://www.freedesktop.org/software/systemd/man/latest/systemd.special.html>
- `systemd-analyze`: <https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html>
- systemd releases: <https://github.com/systemd/systemd/releases>

## GRUB

- GNU GRUB 2 manual: <https://www.gnu.org/software/grub/manual/grub/grub.html>

## Debian

- Debian Wiki — systemd: <https://wiki.debian.org/systemd>
- Debian Wiki — Init: <https://wiki.debian.org/Init>

## Linux kernel

- Kernel parameters: <https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html>

## Related courses

- [[GNULinux]]
- [[Les namespaces Linux]]
- [[proc]]
- [[Sécurité avancée sous Linux]]
