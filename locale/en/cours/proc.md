---
schema_version: 1
uid: 01M02EX5CEKCYQMEWJXWQF4QSG
titre: /proc
aliases:
- /proc
- procfs
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- gnu-linux
- noyau
- procfs
resume: 'Comprehensive and progressive course on procfs under GNU/Linux: procfs model, processes, memory, descriptors, namespaces, network, sysctl, security, PSI, containers, and production diagnostics.'
niveau: avance
prerequis:
- '[[GNULinux]]'
- '[[Les namespaces Linux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2026-05-24
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CEF7YK9JF8DK4YJZS8
empreinte_source: f801c3b7b11241876b1af65f06941954
---

> [!info] GNU/Linux Book
> This course is included in the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 10 — Le système de fichiers proc|10]].

> [!tip] Long version
> This course is also available as a book with 11 chapters: [[proc — Sommaire]]; its specific contributions are covered in [[proc — Compléments 2026]].

# The `/proc` Filesystem under GNU/Linux


> [!abstract] Course Reference
> This course describes **procfs** as a live kernel interface: exact details may depend on the kernel version, its configuration, namespace context, and active security mechanisms. Examples are designed for recent GNU/Linux systems and should be verified before writing to `/proc/sys`.

# Chapter 1 — Understanding procfs Before Exploring It


## Course Objectives

By the end of this course, we will be able to:

1. explain what procfs is and why it exists;
2. distinguish `/proc`, `/sys`, `/dev`, `/run`, and `/sys/fs/cgroup`;
3. analyze a process via `/proc/<PID>`;
4. correctly read `cmdline`, `environ`, `status`, `stat`, `fd`, `maps`, and `smaps`;
5. diagnose CPU, memory, I/O, and open file issues;
6. understand the visibility of `/proc` within namespaces and containers;
7. interpret security fields of a process;
8. use `/proc/sys` without confusing temporary and persistent configuration;
9. leverage PSI (`/proc/pressure`);
10. avoid parsing errors, races, and non-portable assumptions;
11. know when to prefer an API, `sysctl`, `ps`, `ss`, `lsof`, `systemd`, eBPF, or cgroup files;
12. build a reproducible production diagnostic method.

---


## Mental Model: A Pseudo-Filesystem

### A Pseudo-Filesystem

We can verify the mount type:

```bash
findmnt -T /proc
```

Example:

```text
TARGET SOURCE FSTYPE OPTIONS
/proc  proc   proc   rw,nosuid,nodev,noexec,relatime
```

The type is `proc`.

The kernel provides the necessary operations for the VFS (*Virtual File System*) to allow internal information to be manipulated using a file interface.

Thus:

```bash
cat /proc/uptime
```

does not typically read bytes persisted on an SSD. The kernel generates a representation of its state at the time of reading.

### Zero-Size Apparent Size

Many entries show a zero size:

```bash
stat /proc/meminfo
```

This does not mean the file is empty.

The size displayed by VFS metadata is not necessarily a reliable indicator of the amount of text that will be returned.

Consequence:

> We should not write a procfs parser that allocates its buffer solely based on `st_size`.

### An Untransactional Snapshot

Information is dynamic.

Between:

```bash
ls /proc/1234
```

and:

```bash
cat /proc/1234/status
```

the process `1234` may have disappeared and its PID may eventually be reused later.

Therefore, we must accept:

- `ENOENT`;
- `EACCES`;
- changed information between two reads;
- inevitable races.

For programs sensitive to PID reuse, **pidfds** are often a safer primitive than simply storing an integer PID.

### An Userland ABI, Not a High-Level API

A significant part of procfs constitutes an ABI between the kernel and user space.

This does not mean every file has an ideal format for our application.

When we have a specialized interface, we often prefer it:

```text
Besoin                     Interface souvent préférable
-------------------------  --------------------------------------
Processus                  ps / procps-ng / API dédiée
Sockets                    ss / netlink
Paramètres sysctl          sysctl
Montages                   findmnt / libmount
Limites cgroup             /sys/fs/cgroup
Journal système            journalctl
Événements noyau           tracefs / perf / eBPF selon le besoin
Infos matérielles          sysfs / lscpu / udev selon le besoin
```

`/proc` remains indispensable for understanding what these tools do.

---


## Positioning `/proc` Among Pseudo-Filesystems

### `/proc`

Procfs primarily exposes:

- processes and threads;
- global kernel information;
- statistics;
- `sysctl` parameters under `/proc/sys`.

### `/sys`

Sysfs primarily exposes the **kernel object model**:

- devices;
- drivers;
- buses;
- classes;
- topology;
- kernel object-related parameters.

Example:

```bash
ls /sys/class/net
```

### `/dev`

`/dev` primarily contains nodes for communicating with devices or pseudo-devices:

```text
/dev/null
/dev/zero
/dev/random
/dev/tty
/dev/nvme0n1
```

### `/run`

`/run` contains **volatile user-space data** created since boot:

- Historical PID files;
- Sockets;
- Locks;
- Service states;
- Daemon temporary data.

### `/sys/fs/cgroup`

On a modern system using **cgroup v2**, resource limits and counters for a cgroup primarily live under:

```text
/sys/fs/cgroup
```

This is essential in containers.

For example, `/proc/meminfo` may reflect a much wider view than the memory limit imposed on the container.

To know the actual cgroup limit, we must inspect the corresponding cgroup files, for example:

```bash
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
```

> [!warning]
> **Do not rely solely on `/proc/meminfo` to determine the actual memory available in a container.**

---

## Mounting and procfs options

### Normal mounting

In a full system, `/proc` is typically mounted very early during boot.

We can observe it with:

```bash
findmnt -t proc
```

In a pedagogical isolated environment:

```bash
sudo mount -t proc proc /mnt/proc
```

### Common options

Common generic options include:

```text
nosuid
nodev
noexec
```

However, these do not replace procfs-specific controls.

### `hidepid`

Since Linux 5.8, procfs options are specific to each mount instance, and the kernel provides several visibility modes for PIDs (numeric or textual forms):

```text
hidepid=0 / off         visibilité classique
hidepid=1 / noaccess    protège les informations des autres utilisateurs
hidepid=2 / invisible   masque en plus leurs répertoires PID
hidepid=4 / ptraceable  ne montre que les processus que l'appelant peut ptrace
```

Conceptual example:

```bash
sudo mount -o remount,hidepid=2 /proc
```

The result must be evaluated with local tools before production deployment, as monitoring daemons may depend on global process visibility.

### `gid=`

The `gid=` option allows granting specific visibility to a group when a restrictive `hidepid` is used.

We must limit this group to tools that genuinely require this visibility.

### `subset=pid`

An instance of procfs mounted with:

```text
subset=pid
```

exposes only the part related to tasks/processes and hides other top-level procfs entries. This option has existed since Linux 5.8.

This option is interesting for reducing the visible surface in certain isolated environments.

### `pidns=`

Since **Linux 6.18** (late 2025), the kernel also allows explicitly selecting the PID namespace used by a procfs instance via the `pidns=` option; on older kernels, this option does not exist.

This concept complements the historical link:

```text
PID namespace
      ↓
vue des PID
      ↓
instance de procfs
```

We explore namespaces further in `[[Les namespaces Linux]]`.

---

## General structure of `/proc`

We can categorize entries into several groups.

### Process directories

```text
/proc/1
/proc/42
/proc/12345
```

Each number corresponds to a **visible TGID/PID of a process in this procfs instance's PID namespace**.

### Current process

```text
/proc/self
```

is a magic link resolved to the process performing the access.

Example:

```bash
readlink /proc/self
```

The displayed PID corresponds to `readlink`, not necessarily the parent shell.

### Current thread

```text
/proc/thread-self
```

points to the task/thread performing the access.

### Global information

Major entries include:

```text
/proc/cpuinfo
/proc/meminfo
/proc/stat
/proc/loadavg
/proc/uptime
/proc/interrupts
/proc/vmstat
/proc/pressure/
/proc/modules
/proc/filesystems
```

### Kernel parameters

```text
/proc/sys/
```

provides the procfs representation of the `sysctl` mechanism.

---

# Chapter 2 — Reading the global system state

## Overview of global files

**Most useful global files**

At the root of `/proc`, we find many files providing a general view of the system.

Notably, we encounter:

```text
/proc/cpuinfo
/proc/meminfo
/proc/version
/proc/uptime
/proc/loadavg
/proc/cmdline
/proc/filesystems
/proc/mounts
/proc/swaps
/proc/partitions
/proc/modules
/proc/interrupts
/proc/stat
```

These files do not describe a specific process. They expose part of the kernel's global state.

We can start by listing them:

```bash
ls -lh /proc/cpuinfo /proc/meminfo /proc/version /proc/uptime /proc/loadavg
```

We again observe that many of these files display a size of `0`, as their content is dynamically generated.

**First quick read**

We can get an initial overview of the system with:

```bash
cat /proc/version
cat /proc/cpuinfo | head
cat /proc/meminfo | head
cat /proc/uptime
cat /proc/loadavg
```

These few commands already allow us to answer important questions:

- What kernel version is being used?

- What processor is visible?

- How much memory is available?

- How long has the system been running?

- What is the average system load?

In a real diagnostic, these pieces of information often form the first layer of observation.

## CPU Information with `/proc/cpuinfo`

**Reading `/proc/cpuinfo`**

The `/proc/cpuinfo` file exposes information about the logical processors visible to the kernel.

We read it with:

```bash
cat /proc/cpuinfo
```

On a classical machine, we get a block of information per logical processor.

An excerpt may look like this:

```text
processor   : 0
vendor_id   : GenuineIntel
cpu family  : 6
model       : 154
model name  : Intel(R) Core(TM) i7-12700H
stepping    : 3
microcode   : 0xffffffff
cpu MHz     : 2300.000
cache size  : 24576 KB
physical id : 0
siblings    : 20
core id     : 0
cpu cores   : 14
apicid      : 0
flags       : fpu vme de pse tsc msr pae mce cx8 apic ...
```

We must learn to distinguish truly useful information from very low-level details.

**Number of Logical CPUs**

Each `processor` entry corresponds to a logical CPU as seen by Linux.

To count them:

```bash
grep -c '^processor' /proc/cpuinfo
```

Example:

```text
16
```

This means that Linux sees 16 logical processors.

A logical processor is not necessarily a physical core. It can be a hardware thread, for example with Intel's Hyper-Threading or AMD's SMT.

We can also use:

```bash
nproc
```

But here, our goal is to understand the source of the raw information.

**Processor Model**

To display the model name:

```bash
grep 'model name' /proc/cpuinfo | head -1
```

Example:

```text
model name  : AMD Ryzen 9 5900X 12-Core Processor
```

We use `head -1` because the name is repeated for each logical processor.

We can extract only the value:

```bash
awk -F': ' '/model name/ { print $2; exit }' /proc/cpuinfo
```

**Physical cores and logical threads**

In `/proc/cpuinfo`, several fields can help us:

```text
physical id
core id
cpu cores
siblings
processor
```

We need to distinguish between:

- `processor` : logical CPU identifier;

- `physical id` : physical socket identifier;

- `core id` : core identifier within a socket;

- `cpu cores` : number of physical cores per socket;

- `siblings` : number of logical threads per socket.

Simplified example:

```text
1 socket physique
8 cœurs physiques
16 processeurs logiques
```

This probably means that each core exposes two hardware threads.

We can compare with:

```bash
lscpu
```

`lscpu` provides a more readable view, but relies on information provided by the kernel.

**CPU Flags**

The `flags` field is very important.

Example:

```bash
grep -m1 '^flags' /proc/cpuinfo
```

It may contain indicators such as:

```text
sse
sse2
avx
avx2
avx512f
aes
vmx
svm
nx
lm
```

These flags indicate features supported by the processor.

Some examples:

| Flag | Meaning |
| --- | --- |
| `sse`, `sse2`, `avx`, `avx2` | SIMD extensions for vector calculations |
| `aes` | hardware AES acceleration |
| `vmx` | Intel VT-x virtualization |
| `svm` | AMD-V virtualization |
| `nx` | No-eXecute bit for memory protection |
| `lm` | long mode, 64-bit support |

These details can be useful for:

- verifying if a machine supports virtualization;

- checking the availability of cryptographic instructions;

- understanding why an optimized binary might not run;

- diagnosing performance issues related to CPU instructions.

**Limitations of `/proc/cpuinfo`**

We must remain cautious.

In a virtual machine, `/proc/cpuinfo` describes the virtual processor exposed by the hypervisor, not necessarily the full physical processor.

In a container, `/proc/cpuinfo` may show more CPUs than those actually allocated by cgroup limits.

For example, in Docker or Kubernetes, an application might see 16 CPUs in `/proc/cpuinfo`, but be limited to 2 CPUs by cgroup.

We therefore conclude:

```text
/proc/cpuinfo indique les CPU visibles, pas toujours les ressources réellement garanties.
```

For modern containers, we also need to look at cgroups, for example in `/sys/fs/cgroup`.

## System Memory with `/proc/meminfo`

**Reading `/proc/meminfo`**

The `/proc/meminfo` file exposes the detailed state of the memory.

We read it with:

```bash
cat /proc/meminfo
```

Possible excerpt:

```text
MemTotal:       16234568 kB
MemFree:         1234567 kB
MemAvailable:   9345672 kB
Buffers:          234567 kB
Cached:          4567890 kB
SwapCached:            0 kB
Active:          5432100 kB
Inactive:        3210000 kB
SwapTotal:       2097148 kB
SwapFree:        2097148 kB
Dirty:             12345 kB
Writeback:             0 kB
```

This file is much richer than the simple output of `free`.

**`MemTotal`**

`MemTotal` indicates the total amount of RAM visible to the kernel.

Example:

```bash
grep '^MemTotal:' /proc/meminfo
```

Output:

```text
MemTotal:       16234568 kB
```

We can convert to GiB:

```bash
awk '/^MemTotal:/ { printf "%.2f GiB\n", $2/1024/1024 }' /proc/meminfo
```

Note: The value is displayed in kilobytes according to `/proc/meminfo`.

**`MemFree`**

`MemFree` indicates completely unused memory.

```bash
grep '^MemFree:' /proc/meminfo
```

However, this value is not sufficient to determine if the system is running low on memory.

Linux intentionally uses available memory for disk caching. Therefore, "non-free" memory can often be quickly reclaimed.

We must avoid the common mistake:

```text
MemFree faible ≠ système forcément saturé
```

**`MemAvailable`**

`MemAvailable` is often the most useful indicator for estimating the memory still available to launch new programs.

```bash
grep '^MemAvailable:' /proc/meminfo
```

It takes into account both free memory and certain reclaimable cache areas.

We can display the value in MiB:

```bash
awk '/^MemAvailable:/ { printf "%.0f MiB\n", $2/1024 }' /proc/meminfo
```

In simple diagnostics, we often prefer `MemAvailable` over `MemFree`.

**`Buffers` and `Cached`**

Linux uses RAM to accelerate disk access.

Two important fields are:

```bash
grep -E '^(Buffers|Cached):' /proc/meminfo
```

- `Buffers` corresponds to certain metadata and block-related buffers;
- `Cached` corresponds to file cache.

This memory can often be freed if an application needs it.

This is why a Linux machine can show little free memory while having plenty of available memory.

**`SwapTotal` and `SwapFree`**

Swap is a disk-based extension of memory.

We check:

```bash
grep -E '^(SwapTotal|SwapFree):' /proc/meminfo
```

Example:

```text
SwapTotal:       2097148 kB
SwapFree:        1048576 kB
```

We can calculate the used swap:

```bash
awk '
/^SwapTotal:/ { total=$2 }
/^SwapFree:/ { free=$2 }
END { printf "Swap utilisé : %.0f MiB\n", (total-free)/1024 }
' /proc/meminfo
```

A small amount of swap usage is not necessarily problematic. However, heavy and active swap usage can indicate significant memory pressure.

**`Dirty` and `Writeback`**

Two fields are useful for understanding disk writes:

```bash
grep -E '^(Dirty|Writeback):' /proc/meminfo
```

- `Dirty`: memory containing modified data not yet written to disk;
- `Writeback`: memory currently being written to disk.

If `Dirty` is very high, it may indicate that the system is accumulating pending writes.

In some incidents, we may observe high disk latency associated with a large number of dirty pages.

**Comparison with `free`**

The command:

```bash
free -h
```

provides a readable summary of memory.

However, it largely relies on information from `/proc/meminfo`.

We can compare:

```bash
free -h
cat /proc/meminfo | head
```

Our goal is not to replace `free`, but to understand what it summarizes.

**Limitations in containers**

In some containerized environments, `/proc/meminfo` may show host memory, while the container is limited by cgroup.

This depends on the kernel version, runtime, configuration, and cgroups system.

Therefore, we must be cautious with Docker and Kubernetes.

An application might read:

```text
MemTotal: 64 Go
```

while the container is limited to:

```text
2 Go
```

To diagnose a container, we must also check cgroup limits in `/sys/fs/cgroup`.

## Kernel version with `/proc/version`

**Reading the kernel version**

The `/proc/version` file provides information about the current kernel.

```bash
cat /proc/version
```

Example:

```text
Linux version 6.8.0-31-generic (buildd@lcy02-amd64-...) (x86_64-linux-gnu-gcc-13 ...) #31-Ubuntu SMP PREEMPT_DYNAMIC ...
```

We can find:

- the kernel version;
- the build name;
- the compiler used;
- the build date or metadata;
- distribution information.

**Comparison with `uname`**

The standard command is:

```bash
uname -a
```

Example:

```text
Linux machine 6.8.0-31-generic #31-Ubuntu SMP PREEMPT_DYNAMIC x86_64 GNU/Linux
```

We can also use:

```bash
uname -r
```

to get only the kernel version:

```text
6.8.0-31-generic
```

`/proc/version` often provides more details about the compilation.

**Do not confuse with distribution version**

The Linux kernel and the distribution are two different things.

To identify the distribution, we typically use:

```bash
cat /etc/os-release
```

Example:

```text
NAME="Ubuntu"
VERSION="24.04 LTS (Noble Numbat)"
```

We note:

```text
/proc/version → version du noyau
/etc/os-release → version de la distribution
```

This distinction is important in system support.

## Uptime with `/proc/uptime`

**Reading `/proc/uptime`**

The `/proc/uptime` file contains two values:

```bash
cat /proc/uptime
```

Example:

```text
25420.15 98120.42
```

The first value represents the time elapsed since the system boot, in seconds.

The second value represents the cumulative idle time of all CPUs.

**Interpreting the first value**

The first value is the uptime.

We can convert it roughly:

```bash
awk '{ printf "Uptime : %.2f heures\n", $1/3600 }' /proc/uptime
```

Or in days:

```bash
awk '{ printf "Uptime : %.2f jours\n", $1/86400 }' /proc/uptime
```

This information tells us how long the system has been running without a reboot.

**Interpreting the second value**

The second value corresponds to the cumulative idle time across all CPUs.

On a machine with multiple logical CPUs, this value can increase faster than real time.

Example:

- if the system has 4 logical CPUs;
- if all 4 CPUs remain idle for 1 second;
- the cumulative idle time increases by approximately 4 seconds.

Therefore, we must avoid naively comparing the second value to the first.

**Comparison with `uptime`**

The command:

```bash
uptime
```

displays a more readable output:

```text
15:42:01 up 2 days,  3:12,  2 users,  load average: 0.24, 0.32, 0.28
```

It combines information from both `/proc/uptime` and `/proc/loadavg`.

## System load with `/proc/loadavg`

**Reading `/proc/loadavg`**

We read:

```bash
cat /proc/loadavg
```

Example:

```text
0.35 0.42 0.38 2/842 15321
```

This file contains five pieces of information:

```text
load1 load5 load15 running/total last_pid
```

In the example:

- `0.35`: average load over 1 minute;
- `0.42`: average load over 5 minutes;
- `0.38`: average load over 15 minutes;
- `2/842`: 2 runnable tasks out of 842 total tasks;
- `15321`: last assigned PID.

**What does average load mean?**

Average load measures the average number of tasks:

- currently running;
- ready to run;
- sometimes blocked waiting for non-interruptible I/O.

It is not simply a CPU percentage.

A load of `4.00` has a different meaning on a machine with 2 logical CPUs versus one with 16 logical CPUs.

**Interpretation based on number of CPUs**

Assume a machine with 4 logical CPUs.

A simplified rule:

| Load average | Approximate interpretation |
| --- | --- |
| `0.50` | lightly loaded machine |
| `2.00` | moderate load |
| `4.00` | CPUs fully utilized |
| `8.00` | significant queue |

However, this interpretation depends heavily on context.

To determine the number of logical CPUs:

```bash
nproc
```

or:

```bash
grep -c '^processor' /proc/cpuinfo
```

**The three values: 1, 5, and 15 minutes**

The three values allow us to see the trend.

Example:

```text
8.00 2.00 1.00
```

Load has recently increased.

Reverse example:

```text
1.00 4.00 8.00
```

Load was high before, but is now decreasing.

Therefore, we must read all three values together.

**CPU load or I/O wait?**

High load does not always mean the CPU is saturated.

Processes blocked waiting for disk I/O can increase the load.

To differentiate causes, we need to supplement with:

```bash
top
htop
vmstat 1
iostat
pidstat
```

However, `/proc/loadavg` provides the first indication.

## Kernel command line with `/proc/cmdline`

**Reading `/proc/cmdline`**

The `/proc/cmdline` file contains the parameters passed to the kernel at boot.

```bash
cat /proc/cmdline
```

Example:

```text
BOOT_IMAGE=/boot/vmlinuz-6.8.0-31-generic root=UUID=... ro quiet splash
```

We often find:

- the booted kernel image;
- the root partition;
- boot options;
- security parameters;
- debug parameters;
- hardware-related options.

**Practical utility**

This file is useful for verifying:

- whether the system boots in normal or debug mode;
- which root is used;
- whether certain CPU mitigations are enabled or disabled;
- whether network, console, or memory parameters were passed;
- whether specific options were configured in GRUB.

Example:

```bash
cat /proc/cmdline | tr ' ' '\n'
```

This command displays one parameter per line.

## File systems with `/proc/filesystems`

**Reading supported file systems**

We read:

```bash
cat /proc/filesystems
```

Example:

```text
nodev   sysfs
nodev   tmpfs
nodev   proc
        ext4
        xfs
        btrfs
nodev   cgroup
nodev   devpts
```

This file indicates the file systems known to the current kernel.

**Meaning of `nodev`**

The `nodev` flag indicates that the filesystem does not correspond to a standard block device.

For example:

```text
nodev proc
nodev sysfs
nodev tmpfs
```

`proc`, `sysfs`, and `tmpfs` are not mounted from a standard disk partition.

**Practical utility**

This file can help us verify whether a filesystem type is supported.

For example:

```bash
grep ext4 /proc/filesystems
grep btrfs /proc/filesystems
grep nfs /proc/filesystems
```

If a filesystem does not appear, it may be missing, not loaded, or available via a module that has not yet been loaded.

## Mount points with `/proc/mounts`

**Reading `/proc/mounts`**

The file `/proc/mounts` exposes the mount points seen by the current process.

```bash
cat /proc/mounts
```

It can be lengthy. We can make it more readable with:

```bash
column -t /proc/mounts | less
```

or use directly:

```bash
findmnt
```

**Difference with `/etc/fstab`**

`/etc/fstab` describes persistently configured mounts.

`/proc/mounts` describes currently active mounts.

We note:

```text
/etc/fstab → intention de configuration
/proc/mounts → état réel du système
```

It is possible for an active mount to not be in `/etc/fstab`, and conversely for a mount listed in `/etc/fstab` to not be currently mounted.

**Link with `/proc/self/mounts`**

On modern systems, `/proc/mounts` is often linked to:

```bash
/proc/self/mounts
```

We can verify:

```bash
ls -l /proc/mounts
```

This means mounts are viewed from the perspective of the current process, which is important with mount namespaces in containers.

## Swap with `/proc/swaps`

**Reading swap spaces**

We read:

```bash
cat /proc/swaps
```

Example:

```text
Filename                Type        Size       Used    Priority
/swapfile               file        2097148    0       -2
```

This file indicates:

- the swap file or device;

- its type;

- its size;

- the amount used;

- its priority.

**Comparison with `swapon`**

The following command provides a more readable view:

```bash
swapon --show
```

However, `/proc/swaps` is the direct source exposed by the kernel.

**Quick diagnosis**

If a machine is slow, we can check:

```bash
cat /proc/swaps
grep -E '^(SwapTotal|SwapFree):' /proc/meminfo
```

If a lot of swap is used and available memory is low, we may suspect memory pressure.

However, we must complement this with other tools to determine if the system is actively swapping.

## Partitions with `/proc/partitions`

**Reading known partitions**

We read:

```bash
cat /proc/partitions
```

Example:

```text
major minor  #blocks  name

   8        0  976762584 sda
   8        1     524288 sda1
   8        2  976236544 sda2
 259        0 1000204632 nvme0n1
 259        1     524288 nvme0n1p1
```

We see block devices and their partitions.

**Limitations**

This file provides a raw view.

For a more readable analysis, we often use:

```bash
lsblk
blkid
fdisk -l
```

However, `/proc/partitions` remains useful for understanding what the kernel sees.

## Kernel modules with `/proc/modules`

**Reading loaded modules**

We read:

```bash
cat /proc/modules
```

Possible excerpt:

```text
iwlwifi 598016 1 iwlmvm, Live 0x0000000000000000
nvidia 56848384 125, Live 0x0000000000000000
vboxdrv 655360 3 vboxnetadp,vboxnetflt,vboxpci, Live 0x0000000000000000
```

Each line describes a loaded kernel module.

**Comparison with `lsmod`**

The command:

```bash
lsmod
```

displays modules in a more readable format.

In reality, `lsmod` typically reads `/proc/modules`.

We can compare:

```bash
lsmod | head
cat /proc/modules | head
```

**Practical utility**

We use this information to verify:

- whether a driver is loaded;

- whether a network module is present;

- whether a virtualization module is active;

- whether a GPU module is loaded;

- whether a filesystem module is available.

Example:

```bash
grep -E 'nvidia|amdgpu|i915' /proc/modules
```

## Interrupts with `/proc/interrupts`

**Reading interrupts**

The file `/proc/interrupts` exposes hardware interrupts and their distribution across CPUs.

```bash
cat /proc/interrupts
```

Simplified excerpt:

```text
           CPU0       CPU1       CPU2       CPU3
  0:         12          0          0          0   IO-APIC   2-edge      timer
  1:        120          0          0          0   IO-APIC   1-edge      i8042
 16:      10234       9876      11234       9543   IO-APIC  16-fasteoi   eth0
```

We see how many interrupts each CPU has processed.

**Advanced utility**

This file becomes useful when analyzing:

- a heavily utilized network card;

- an unbalanced interrupt distribution;

- system latency;

- a driver issue;

- a high-performance machine.

In an introductory course on `/proc`, we do not yet detail IRQ optimization, but we note that `/proc/interrupts` provides a valuable view of hardware activity.

## Global statistics with `/proc/stat`

**Reading `/proc/stat`**

The file `/proc/stat` contains various global statistics.

```bash
cat /proc/stat | head
```

Example:

```text
cpu  123456 789 34567 9876543 1234 0 567 0 0 0
cpu0 12345 67 3456 987654 123 0 56 0 0 0
cpu1 12346 68 3457 987655 124 0 57 0 0 0
intr 123456789 ...
ctxt 987654321
btime 1715860000
processes 123456
procs_running 2
procs_blocked 0
```

This file is used by many monitoring tools.

**Useful Fields**

We can find the following:

- CPU time per mode;

- total number of interrupts;

- number of context switches;

- boot time;

- number of processes created since boot;

- number of running processes;

- number of blocked processes.

Example:

```bash
grep '^btime' /proc/stat
```

`btime` gives the system boot time as a Unix timestamp.

We can convert it:

```bash
date -d "@$(awk '/^btime/ {print $2}' /proc/stat)"
```

**Why `/proc/stat` Is More Difficult**

Unlike `/proc/meminfo`, `/proc/stat` is less readable directly.

The CPU fields require precise interpretation.

We do not use them naively.

To understand CPU usage, we often prefer:

```bash
top
mpstat
pidstat
vmstat
```

But these tools partly rely on these statistics.

## Building a First System Summary

**Objective**

We now want to build a command that produces a simple summary from `/proc`.

We aim to display:

- kernel version;

- uptime;

- number of logical CPUs;

- total memory;

- available memory;

- load average;

- number of visible processes.

**Simple Bash Script**

We can write:

```bash
##!/usr/bin/env bash

kernel=$(uname -r)
cpu_count=$(grep -c '^processor' /proc/cpuinfo)
mem_total=$(awk '/^MemTotal:/ { printf "%.1f GiB", $2/1024/1024 }' /proc/meminfo)
mem_available=$(awk '/^MemAvailable:/ { printf "%.1f GiB", $2/1024/1024 }' /proc/meminfo)
uptime_days=$(awk '{ printf "%.2f jours", $1/86400 }' /proc/uptime)
loadavg=$(awk '{ print $1 " " $2 " " $3 }' /proc/loadavg)
process_count=$(ls /proc | grep -E '^[0-9]+$' | wc -l)

echo "Kernel             : $kernel"
echo "CPU logiques       : $cpu_count"
echo "Mémoire totale     : $mem_total"
echo "Mémoire disponible : $mem_available"
echo "Uptime             : $uptime_days"
echo "Load average       : $loadavg"
echo "Processus visibles : $process_count"
```

We can save it:

```bash
nano proc-summary.sh
chmod +x proc-summary.sh
./proc-summary.sh
```

**Discussion on Robustness**

This script is intentionally simple.

In a production environment, we must improve several points:

- handle read errors;

- avoid assuming all fields exist;

- account for containers;

- avoid overly fragile parsing;

- handle kernel differences;

- produce machine-readable output, for example in JSON.

But this script already shows that `/proc` allows us to quickly build a system monitoring tool.

## Case Study: First Analysis of a Server

**Situation**

We connect to a server that seems slow.

We do not yet know if the problem comes from:

- CPU;

- memory;

- swap;

- disk;

- network;

- a specific process.

We use only a few global `/proc` files for an initial analysis.

**Step 1: Version and Uptime**

```bash
cat /proc/version
cat /proc/uptime
```

We want to know:

- if the kernel is old;

- if the machine just rebooted;

- if uptime is very long;

- if a recent reboot can explain an incident.

**Step 2: Visible CPU**

```bash
grep -c '^processor' /proc/cpuinfo
grep 'model name' /proc/cpuinfo | head -1
```

We identify the apparent CPU capacity.

If the average load is `8` on a machine with `2` logical CPUs, the situation is more concerning than on a machine with `32` logical CPUs.

**Step 3: Load Average**

```bash
cat /proc/loadavg
```

We interpret the three values.

Example:

```text
12.00 10.50 8.20
```

If the machine has 4 logical CPUs, the load is likely high.

But we do not conclude yet that CPU is solely responsible.

**Step 4: Available Memory**

```bash
grep -E '^(MemTotal|MemFree|MemAvailable|Cached|SwapTotal|SwapFree):' /proc/meminfo
```

We observe:

- total memory;

- actually available memory;

- cache;

- total swap;

- free swap.

If `MemAvailable` is very low and swap is heavily used, we suspect memory pressure.

**Step 5: Initial Hypothesis**

Based on this information, we can formulate an initial hypothesis:

```text
La machine présente une charge élevée, avec peu de mémoire disponible et une utilisation importante du swap. Le ralentissement peut être lié à une pression mémoire provoquant des attentes I/O.
```

Or conversely:

```text
La charge est faible, la mémoire disponible est correcte, et le swap n’est pas utilisé. Le ralentissement perçu vient probablement d’un service spécifique, du réseau ou d’un stockage distant.
```

We are not yet trying to reach a definitive conclusion. We are building an initial understanding of the system.

## Limitations of Global Information

**A Global View Is Not Always Enough**

Global files give us an overall view, but they do not always indicate which process is responsible.

For example:

```bash
cat /proc/loadavg
```

may indicate high load, but does not directly show the responsible process.

```bash
cat /proc/meminfo
```

may indicate memory pressure, but does not immediately show which application consumes the most.

To go further, we must then explore:

```text
/proc/<PID>
```

This is the subject of the following chapters.

**Beware of Averages**

Averages can mask spikes.

The 15-minute average load may be low even though a severe spike has just occurred.

Conversely, the 15-minute load may remain high even though the issue has already been resolved.

We must always cross-reference:

- 1 minute;
- 5 minutes;
- 15 minutes;
- real-time observation;
- logs;
- application metrics.

**Beware of virtualized environments**

In a virtual machine or container, global files may not accurately represent physical resources.

We must identify the context:

```bash
systemd-detect-virt
```

or observe cgroups:

```bash
cat /proc/1/cgroup
```

In Kubernetes, raw reading of `/proc` can be misleading if we forget the CPU and memory limits of the pod.

# Chapter 3 — Exploring a Process with `/proc/<PID>`

## PID Directories

**Reminder: What is a PID?**

A process is an instance of a running program.

Each process has a numeric identifier called PID, for Process Identifier.

We can display the PID of the current shell with:

```bash
echo $$
```

Example:

```text
18542
```

This means our shell has PID `18542`.

In `/proc`, we can then observe:

```bash
ls /proc/18542
```

or directly:

```bash
ls /proc/$$
```

We see that each active process has a directory named after its PID.

**List Processes Visible via `/proc`**

To list the numeric directories of `/proc`, we use:

```bash
ls /proc | grep -E '^[0-9]+$'
```

Each line corresponds to a process visible in our PID namespace.

To count these processes:

```bash
ls /proc | grep -E '^[0-9]+$' | wc -l
```

We get an estimate of the number of visible processes.

This is an estimate because the system changes as we observe it. Processes can appear or disappear between commands.

**Observe Process `1`**

Process `1` occupies a special place.

We can observe it with:

```bash
cat /proc/1/comm
```

On a modern distribution with systemd, we often get:

```text
systemd
```

But in a container, we may get something else, for example:

```text
bash
node
python
tini
```

PID `1` is the first process visible in the current namespace.

On a traditional system, it corresponds to the initialization process. In a container, it often corresponds to the main process of the container.

We therefore note:

```text
/proc/1 ne signifie pas toujours “le vrai PID 1 de la machine physique”.
Il signifie “le PID 1 dans le namespace PID courant”.
```

## General Structure of `/proc/<PID>`

**Exploring a Process**

We first choose a simple process.

We launch:

```bash
sleep 1000 &
```

Then we retrieve its PID:

```bash
pid=$!
echo "$pid"
```

We then explore its directory:

```bash
ls -l /proc/$pid
```

We find many entries, for example:

```text
cmdline
comm
cwd
environ
exe
fd
limits
maps
root
stat
status
task
```

Each entry exposes different information.

**Main Categories**

We can group the entries of `/proc/<PID>` into several categories.

| Entry | Role |
|---|---|
| `cmdline` | Full command line |
| `comm` | Short process name |
| `status` | Readable process state |
| `stat` | Low-level compact statistics |
| `environ` | Environment variables |
| `cwd` | Current working directory |
| `exe` | Associated executable |
| `root` | Root as seen by the process |
| `fd` | Open file descriptors |
| `maps` | Memory mapping |
| `limits` | Resource limits |
| `task` | Process threads |

In this chapter, we focus especially on `cmdline`, `comm`, `status`, `stat`, `environ`, `cwd`, `exe`, and `root`.

Entries `fd`, `maps`, `smaps`, and `limits` are covered in more detail in subsequent chapters.

## `cmdline`: Process Command Line

**Reading `/proc/<PID>/cmdline`**

The `cmdline` file contains the command line used to launch the process.

Example:

```bash
cat /proc/$pid/cmdline
```

For our `sleep` process, the output may seem strange:

```text
sleep1000
```

In reality, arguments are not separated by spaces but by null characters `\0`.

That's why raw display with `cat` is not always readable.

**Readable Display of `cmdline`**

We can replace null characters with spaces:

```bash
tr '\0' ' ' < /proc/$pid/cmdline
echo
```

Expected output:

```text
sleep 1000
```

We can also display each argument on a separate line:

```bash
tr '\0' '\n' < /proc/$pid/cmdline
```

Output:

```text
sleep
1000
```

This representation is more accurate: each line corresponds to an argument.

**Kernel processes case**

Some processes have an empty command line.

For example, some kernel threads may appear with an empty `cmdline`.

We might encounter:

```bash
cat /proc/<PID>/cmdline
```

which produces no output.

This does not necessarily mean the process does not exist. It may mean it does not have a standard user command line.

**Security risk**

The command line may contain sensitive information.

Examples of bad practices:

```bash
mysql -u user -pMonMotDePasse
curl -H "Authorization: Bearer TOKEN_SECRET" https://example.org
python app.py --api-key SECRET
```

If these secrets are passed as arguments, they may appear in:

```bash
/proc/<PID>/cmdline
```

and sometimes in the output of:

```bash
ps aux
```

We retain an important rule:

```text
Nous évitons de passer des secrets en arguments de ligne de commande.
```

We prefer safer mechanisms: secret files with strict permissions, secret managers, controlled environment variables, or protected sockets depending on the context.

## `comm`: the short process name

**Reading `/proc/<PID>/comm`**

The `comm` file contains the short name of the process.

```bash
cat /proc/$pid/comm
```

Example:

```text
sleep
```

This name is usually short and does not contain the full command line.

**Difference between `comm` and `cmdline`**

We compare:

```bash
cat /proc/$pid/comm
tr '\0' ' ' < /proc/$pid/cmdline
echo
```

Possible output:

```text
sleep
sleep 1000
```

`comm` gives the process name.

`cmdline` gives the full command with its arguments.

The difference is important.

A Python process might have:

```text
comm = python
cmdline = python manage.py runserver 0.0.0.0:8000
```

In diagnostics, `cmdline` is often more useful to precisely identify the process role.

## `status`: readable process state

**Reading `/proc/<PID>/status`**

The `status` file is one of the most useful files to quickly read process information.

```bash
cat /proc/$pid/status
```

Possible excerpt:

```text
Name:   sleep
Umask:  0022
State:  S (sleeping)
Tgid:   18590
Pid:    18590
PPid:   18420
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
FDSize: 64
Threads:        1
VmPeak:     5788 kB
VmSize:     5788 kB
VmRSS:       912 kB
SigQ:   0/30995
SigPnd: 0000000000000000
SigBlk: 0000000000000000
SigIgn: 0000000000000000
SigCgt: 0000000000000000
```

This file is more readable than `stat`, as the fields are named.

**Identification fields**

We find particularly:

```text
Name
State
Tgid
Pid
PPid
Uid
Gid
Threads
```

We interpret them as follows:

|Field|Meaning|
|---|---|
|`Name`|short process name|
|`State`|current state|
|`Tgid`|thread group ID|
|`Pid`|process or thread ID|
|`PPid`|parent process ID|
|`Uid`|user IDs|
|`Gid`|group IDs|
|`Threads`|number of threads|

The `PPid` field is particularly useful to understand who launched a process.

**Reading only useful fields**

We can extract the main lines:

```bash
grep -E '^(Name|State|Pid|PPid|Uid|Gid|Threads):' /proc/$pid/status
```

Example:

```text
Name:   sleep
State:  S (sleeping)
Pid:    18590
PPid:   18420
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
Threads:        1
```

This command is useful for an initial diagnosis.

**Memory fields in `status`**

The `status` file also contains memory information:

```bash
grep -E '^(VmPeak|VmSize|VmRSS|RssAnon|RssFile|RssShmem):' /proc/$pid/status
```

We can obtain:

```text
VmPeak:     5788 kB
VmSize:     5788 kB
VmRSS:       912 kB
RssAnon:      92 kB
RssFile:     820 kB
RssShmem:      0 kB
```

For now, we retain only a general idea:

- `VmSize` represents the virtual memory space size;

- `VmRSS` represents the resident memory in RAM;

- `RssAnon`, `RssFile`, and `RssShmem` detail part of this memory.

We delve deeper into these concepts in the chapter on process memory.

## Process states

**Reading the state in `status`**

The process state is read in:

```bash
grep '^State:' /proc/$pid/status
```

Example:

```text
State:  S (sleeping)
```

The `sleep` process is naturally in sleeping state, as it waits for time to elapse.

**Main states**

We commonly encounter the following states:

|Code|Name|Meaning|
|---|---|---|
|`R`|running|process executing or ready to execute|
|`S`|sleeping|interruptible sleep, normal wait|
|`D`|uninterruptible sleep|non-interruptible wait, often I/O|
|`Z`|zombie|terminated process not yet reaped by parent|
|`T`|stopped|process stopped, for example with `SIGSTOP`|
|`t`|tracing stop|process stopped due to tracing or debugging|
|`I`|idle|idle kernel thread|

**State `R`**

A process in state `R` is either running on a CPU or ready to run.

It is in the runnable task queue.

Example observation:

```bash
ps -eo pid,state,comm | awk '$2=="R"'
```

This state is normal if the process is actively working.

**State `S`**

State `S` is very common.

It means the process is sleeping but can be woken up by a signal or event.

Examples:

- a shell waiting for a command;
- a server waiting for a connection;
- a `sleep` process;
- an application waiting for a network response.

This state is not concerning in itself.

**State `D`**

State `D` means uninterruptible sleep.

It often appears when a process is waiting for a kernel-level I/O operation: disk, low-level network, remote file system, or blocked device.

A process in state `D` can be difficult to kill, as it waits for the kernel to complete the operation.

If we observe many processes in state `D`, we often suspect:

- a slow or blocked disk;
- a problematic NFS mount;
- a failing device;
- I/O saturation;
- a driver bug;
- a remote storage issue.

We can search for these processes with:

```bash
ps -eo pid,state,comm | awk '$2=="D"'
```

**State `Z`**

A zombie process is a terminated process whose parent has not yet collected its exit status.

It consumes almost no useful memory but still occupies an entry in the process table.

We can list them with:

```bash
ps -eo pid,ppid,state,comm | awk '$3=="Z"'
```

In `/proc`, a zombie still has a directory `/proc/<PID>`, but many details are no longer available as with a live process.

An isolated zombie is not necessarily serious. Many persistent zombies may indicate a bug in the parent process.

**State `T`**

State `T` indicates that a process is stopped.

We can produce this state with:

```bash
sleep 1000 &
pid=$!
kill -STOP $pid
grep '^State:' /proc/$pid/status
```

Possible output:

```text
State:  T (stopped)
```

We can resume it with:

```bash
kill -CONT $pid
grep '^State:' /proc/$pid/status
```

Then terminate it:

```bash
kill $pid
```

Here we see the link between Unix signals and process states.

## `stat`: low-level compact statistics

**Reading `/proc/<PID>/stat`**

The `stat` file contains many compact pieces of information about the process.

```bash
cat /proc/$pid/stat
```

Simplified example:

```text
18590 (sleep) S 18420 18590 18420 34816 18590 4194304 ...
```

This file is less readable than `status`, but it is used by many system tools.

**The first fields**

The first fields are particularly important:

|Position|Field|Meaning|
|---|---|---|
|1|`pid`|PID|
|2|`comm`|process name in parentheses|
|3|`state`|state|
|4|`ppid`|parent PID|
|5|`pgrp`|process group|
|6|`session`|session|

To extract them quickly, we can do:

```bash
awk '{ print "pid=" $1, "comm=" $2, "state=" $3, "ppid=" $4 }' /proc/$pid/stat
```

Example:

```text
pid=18590 comm=(sleep) state=S ppid=18420
```

**Beware of parsing `stat`**

Parsing `/proc/<PID>/stat` can be tricky.

The `comm` field is in parentheses and may contain spaces or special characters.

A naive method that simply splits on spaces can be incorrect in some cases.

For an introductory course, we note:

```text
Nous utilisons /proc/<PID>/status pour la lecture humaine.
Nous utilisons /proc/<PID>/stat avec prudence pour les outils bas niveau.
```

## `environ`: process environment

**Reading `/proc/<PID>/environ`**

The `environ` file contains the process's environment variables.

```bash
cat /proc/$pid/environ
```

As with `cmdline`, entries are separated by null characters.

We make them readable with:

```bash
tr '\0' '\n' < /proc/$pid/environ
```

Example:

```text
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOME=/home/gregoire
LANG=fr_FR.UTF-8
SHELL=/bin/bash
```

**What are environment variables used for?**

Environment variables are used to pass parameters to a process.

Common examples:

```text
PATH
HOME
USER
LANG
SHELL
PWD
JAVA_HOME
NODE_ENV
PYTHONPATH
DATABASE_URL
```

They influence program behavior.

For example:

```bash
NODE_ENV=production node server.js
```

or:

```bash
LANG=C sort fichier.txt
```

**Security implications**

`environ` can contain secrets.

Examples:

```text
DATABASE_URL=postgresql://user:password@host/db
AWS_SECRET_ACCESS_KEY=...
GITHUB_TOKEN=...
JWT_SECRET=...
```

If an unauthorized user can read a process's environment, they can retrieve sensitive information.

This is why permissions, `/proc` mount options, and secret management practices are important.

We retain:

```text
Les variables d’environnement sont pratiques, mais elles ne sont pas magiquement secrètes.
```


**Permissions**

Reading `environ` may fail:

```bash
tr '\0' '\n' < /proc/<PID>/environ
```

Possible error:

```text
Permission denied
```

It depends on:

- the user owning the process;

- permissions;

- kernel configuration;

- mount options for `/proc`;

- security mechanisms such as Yama, AppArmor, or SELinux, depending on the system.

We should interpret this error as normal protection, not as a malfunction.

## `cwd`, `exe`, and `root`

**Overview**

In `/proc/<PID>`, we find three very important symbolic links:

```bash
ls -l /proc/$pid/cwd
ls -l /proc/$pid/exe
ls -l /proc/$pid/root
```

They provide information about the execution context of the process.

| Link | Meaning |
|---|---|
| `cwd` | current working directory |
| `exe` | executable associated with the process |
| `root` | root of the file system as viewed by the process |

**`cwd`: current working directory**

The `cwd` link points to the process's current working directory.

Example:

```bash
ls -l /proc/$$/cwd
```

Possible output:

```text
/proc/18542/cwd -> /home/gregoire
```

If we change directory:

```bash
cd /tmp
ls -l /proc/$$/cwd
```

We see that `cwd` changes.

This information is useful when a process appears to be using relative paths or writing to an unexpected location.

**`exe`: Executable launched**

The `exe` link points to the executed binary.

```bash
ls -l /proc/$pid/exe
```

Example:

```text
/proc/18590/exe -> /usr/bin/sleep
```

It is very useful to know which actual binary is being executed.

Two processes can have the same short name but not come from the same path.

Example:

```text
/usr/bin/python3
/home/user/venv/bin/python
/opt/app/custom-python
```

The `exe` link helps resolve this ambiguity.

**Case of a Deleted Executable**

It can happen that a process continues to run a binary that has been deleted or replaced on disk.

We can then see:

```text
/proc/<PID>/exe -> /usr/bin/app (deleted)
```

This means that the process is still using the old executable loaded into memory.

This case is common after an update: a service must be restarted to use the new version of the binary.

**`root` : root as seen by the process**

The `root` link points to the root of the file system as seen by the process.

```bash
ls -l /proc/$pid/root
```

On a standard system, we often get:

```text
/proc/18590/root -> /
```

But in a `chroot` or container, this link can provide a different view.

This link is crucial for understanding isolation.

A process may believe its root is `/`, even though this root actually corresponds to a specific subtree of the host system.

**Link with containers**

In a container, `root` helps understand which filesystem hierarchy the process sees.

From the host, if we have the necessary permissions, we can sometimes inspect:

```bash
ls /proc/<PID_CONTENEUR>/root
```

Access to the container's root as seen by the process.

This capability is powerful for diagnostics, but it must be understood from a security perspective.

## `task`: process threads

**Observing threads**

The `task` directory contains the process's threads.

```bash
ls /proc/$pid/task
```

For a simple process like `sleep`, we typically get a single identifier:

```text
18590
```

For a multi-threaded process, we can obtain multiple entries:

```text
20001
20002
20003
20004
```

Each entry corresponds to a thread.

**Processes and threads in Linux**

Linux represents threads as tasks sharing certain resources.

Each thread has an identifier called TID.

In `/proc`, we find:

```text
/proc/<PID>/task/<TID>
```

Each thread has its own `status`, `stat`, etc.  

Example:

```bash
for t in /proc/$pid/task/*; do
    echo "Thread ${t##*/}"
    grep '^State:' "$t/status"
done
```


**Utility**

This observation is useful for:

- analyzing a multi-threaded application;
- understanding the actual number of threads;
- observing blocked threads;
- diagnosing saturation;
- verifying the behavior of a Java, Node.js, Python, PostgreSQL, or other server.

We delve deeper into this aspect when discussing scheduling, performance, and memory.

## Relationship between `/proc` and `ps`

**Observing with `ps`**

The `ps` command displays processes.

Example:

```bash
ps -p $pid -o pid,ppid,state,comm,args
```

Possible output:

```text
    PID    PPID S COMMAND         COMMAND
  18590   18420 S sleep           sleep 1000
```

We can find this information in `/proc`.

| `ps` Information | Possible source in `/proc` |
|---|---|
| PID | directory `/proc/<PID>` |
| PPID | `/proc/<PID>/status` or `stat` |
| state | `/proc/<PID>/status` or `stat` |
| command | `/proc/<PID>/comm` |
| arguments | `/proc/<PID>/cmdline` |


**Reproduce a mini version of `ps`**

We can write a simple command:

```bash
for dir in /proc/[0-9]*; do
    pid=${dir#/proc/}
    [ -r "$dir/status" ] || continue

    name=$(awk '/^Name:/ {print $2}' "$dir/status" 2>/dev/null) || continue
    state=$(awk '/^State:/ {print $2}' "$dir/status" 2>/dev/null) || continue
    ppid=$(awk '/^PPid:/ {print $2}' "$dir/status" 2>/dev/null) || continue

    printf "%8s %8s %2s %s\n" "$pid" "$ppid" "$state" "$name"
done | head
```

Possible output:

```text
       1        0  S systemd
     532        1  S systemd-journal
     610        1  S NetworkManager
    18542     1840 S bash
    18590    18542 S sleep
```

We have just reproduced a very simplified version of `ps`.


**Why `ps` is more robust**

Our script is educational, but `ps` is much more robust.

It handles:

- processes that disappear during reading;

- precise formats;

- permissions;

- threads;

- sorting options;

- columns;

- kernel differences;

- performance.


The goal is not to replace `ps`, but to understand where its information comes from.


## Relationship between `/proc`, `top`, and `htop`

**`top`**

The command:

```bash
top
```

dynamically displays:

- processes;

- their CPU usage;

- their memory usage;

- their state;

- system load;

- number of tasks;

- swap;

- memory.


A large part of this information comes from `/proc`, particularly:

```text
/proc/stat
/proc/meminfo
/proc/loadavg
/proc/<PID>/stat
/proc/<PID>/status
```


**`htop`**

`htop` offers a more comfortable interactive interface.

It displays:

- a CPU bar;

- a memory bar;

- a list of processes;

- process trees;

- threads;

- full commands;

- signals that can be sent from the interface.


Conceptually, it remains linked to the information exposed by the kernel, often via `/proc`.


**Observe reads with `strace`**

We can observe what a command reads with `strace`.

Example:

```bash
strace -e openat ps -p $pid -o pid,ppid,state,comm,args
```

We can see file openings under `/proc`.

This observation shows that high-level tools are not magical: they read, aggregate, and format information.


## Practical cases

**Precisely identify a process**

We want to know what a process is.

We use:

```bash
pid=1234

cat /proc/$pid/comm
tr '\0' ' ' < /proc/$pid/cmdline; echo
grep -E '^(Name|State|Pid|PPid|Uid|Gid|Threads):' /proc/$pid/status
ls -l /proc/$pid/exe
ls -l /proc/$pid/cwd
```

We get:

- its short name;

- its full command;

- its state;

- its parent;

- its user;

- its number of threads;

- its executable;

- its current directory.


This is a very solid diagnostic base.


**Find the parent of a process**

We read:

```bash
grep '^PPid:' /proc/$pid/status
```

Example:

```text
PPid:   18420
```

Then:

```bash
cat /proc/18420/comm
tr '\0' ' ' < /proc/18420/cmdline; echo
```

We then understand who started the process.

We can also use:

```bash
pstree -p
```

but the goal here is to understand the source in `/proc`.


**Identify a blocked process**

We look for processes in state `D`:

```bash
for dir in /proc/[0-9]*; do
    [ -r "$dir/status" ] || continue
    state=$(awk '/^State:/ {print $2}' "$dir/status" 2>/dev/null) || continue
    if [ "$state" = "D" ]; then
        pid=${dir#/proc/}
        name=$(awk '/^Name:/ {print $2}' "$dir/status" 2>/dev/null)
        echo "$pid $state $name"
    fi
done
```

If we find many, we suspect an I/O wait or a kernel/device issue.


**View processes of a user**

We can read UIDs in `status`.

Example:

```bash
for dir in /proc/[0-9]*; do
    [ -r "$dir/status" ] || continue
    pid=${dir#/proc/}
    uid=$(awk '/^Uid:/ {print $2}' "$dir/status" 2>/dev/null) || continue
    name=$(awk '/^Name:/ {print $2}' "$dir/status" 2>/dev/null) || continue
    printf "%8s %8s %s\n" "$pid" "$uid" "$name"
done | head
```

The first UID displayed is the real UID of the process.

To convert a UID to a username:

```bash
getent passwd 1000
```


## Traps and limitations

**The process may disappear**

Between two reads, a process may terminate.

Example:

```bash
cat /proc/$pid/status
```

may fail with:

```text
No such file or directory
```

This usually means the process no longer exists.

A robust script must handle this.


**Permissions may block reading**

Some files may be unreadable:

```bash
cat /proc/$pid/environ
```

may produce:

```text
Permission denied
```

This is normal if we don't have the necessary permissions.

We must distinguish between:

- non-existent process;

- existing process but inaccessible;

- missing file;

- readable but empty file.



**Containers change the view**

In a container, visible PIDs may differ from those on the host.

A process may have:

- a PID in the container;

- another PID on the host.


The `/proc` directory reflects the PID namespace of the process reading it.

Therefore, we must always ask:

```text
Depuis quel contexte observons-nous /proc ?
Depuis l’hôte ?
Depuis un conteneur ?
Depuis un chroot ?
Depuis un namespace particulier ?
```


**Do not confuse name and executable**

The name displayed in `comm` is not always sufficient.

A process can be named:

```text
python
node
java
bash
```

but this name does not indicate which application is actually running.

We must look at:

```bash
/proc/<PID>/cmdline
/proc/<PID>/exe
/proc/<PID>/cwd
```

to precisely understand the process.

# Chapter 4 — Open Files, Descriptors, and Resources

## File Descriptor Concept

**What is a file descriptor?**

A file descriptor is an integer used by a process to refer to an open resource.

When a program opens a file using a system call such as:

```c
open()
```

the kernel returns an integer.

Conceptual example:

```text
open("/var/log/app.log") → 3
```

The process then uses this number to read or write:

```c
read(3, ...)
write(3, ...)
close(3)
```

Thus, the process does not directly manipulate the path `/var/log/app.log` for each operation. It manipulates the descriptor `3`.

**Why is this abstraction important?**

This abstraction allows the kernel to unify multiple types of resources.

The same mechanism can represent:

```text
fichier classique
socket TCP
socket Unix
pipe
terminal
périphérique
pseudo-fichier
```

This is a direct application of the Unix philosophy: many resources can be manipulated as files.

Thus, for a process, writing to a file, writing to a terminal, or writing to a socket all rely on a similar logic: it writes to a descriptor.

**Simple Example**

We launch a process:

```bash
sleep 1000 &
pid=$!
```

Then we observe its descriptors:

```bash
ls -l /proc/$pid/fd
```

Possible output:

```text
total 0
lrwx------ 1 user user 64 mai 16 16:00 0 -> /dev/pts/2
lrwx------ 1 user user 64 mai 16 16:00 1 -> /dev/pts/2
lrwx------ 1 user user 64 mai 16 16:00 2 -> /dev/pts/2
```

We see three open descriptors: `0`, `1`, and `2`.

## Standard Descriptors: `0`, `1`, `2`

**Overview**

By convention, each process typically has three descriptors open at startup:

|Descriptor|Name|Role|
|---:|---|---|
|`0`|standard input|read input data|
|`1`|standard output|write normal output|
|`2`|standard error|write error messages|

We often refer to them as:

```text
stdin
stdout
stderr
```

**Standard Input: `0`**

Descriptor `0` corresponds to standard input.

For an interactive program, it often points to the terminal.

Example:

```bash
ls -l /proc/$$/fd/0
```

Possible output:

```text
0 -> /dev/pts/2
```

This means our shell reads its input from the terminal `/dev/pts/2`.

**Standard Output: `1`**

Descriptor `1` corresponds to standard output.

Example:

```bash
ls -l /proc/$$/fd/1
```

Possible output:

```text
1 -> /dev/pts/2
```

When we run:

```bash
echo "bonjour"
```

the text is written to descriptor `1`.

**Standard Error: `2`**

Descriptor `2` corresponds to standard error.

Example:

```bash
ls -l /proc/$$/fd/2
```

Possible output:

```text
2 -> /dev/pts/2
```

Errors are written separately from normal output.

This allows redirecting standard output and standard error differently.

**Shell Redirections**

We can observe the effect of redirections.

Example:

```bash
bash -c 'echo $$; sleep 1000' > /tmp/sortie.txt 2> /tmp/erreur.txt &
pid=$!
```

Then:

```bash
ls -l /proc/$pid/fd
```

We can see:

```text
0 -> /dev/pts/2
1 -> /tmp/sortie.txt
2 -> /tmp/erreur.txt
```

We then understand that shell redirections are not magical: they change the files associated with the process's descriptors.

## The `/proc/<PID>/fd` Directory

**Purpose of the `fd` Directory**

The directory:

```bash
/proc/<PID>/fd
```

contains a symbolic link for each open descriptor.

Each link bears the descriptor number.

Example:

```bash
ls -l /proc/$pid/fd
```

Possible output:

```text
0 -> /dev/null
1 -> /var/log/app.log
2 -> /var/log/app-error.log
3 -> socket:[123456]
4 -> /tmp/data.txt
5 -> pipe:[654321]
```

We can thus see what the process keeps open.

**Reading a Descriptor Link**

To read the target of a descriptor:

```bash
readlink /proc/$pid/fd/1
```

Example:

```text
/var/log/app.log
```

Or for all descriptors:

```bash
for fd in /proc/$pid/fd/*; do
    printf "%s -> %s\n" "${fd##*/}" "$(readlink "$fd")"
done
```

This command displays each descriptor number along with its target.

**Permissions**

Access to `/proc/<PID>/fd` depends on permissions.

If the process belongs to another user, we may encounter:

```text
Permission denied
```

or not see all information.

With administrative privileges, we generally have better visibility:

```bash
sudo ls -l /proc/<PID>/fd
```

However, we should avoid using `sudo` unnecessarily: the goal is to understand normal system permissions.

**When a process disappears**

As always with `/proc`, the process may terminate during our observation.

A command like:

```bash
ls -l /proc/$pid/fd
```

may fail with:

```text
No such file or directory
```

This often means the process no longer exists.

In a script, we must handle this case.

## Types of resources visible in `fd`

**Regular files**

A descriptor may point to a regular file:

```text
4 -> /home/user/data.txt
```

This means the process has opened this file.

It may have opened it:

- in read mode;

- in write mode;

- in read-write mode;

- with a lock;

- in append mode;

- via a library.

The link in `/proc/<PID>/fd` does not always reveal the exact open mode. For that, we can examine `fdinfo`.

**Network sockets**

A descriptor may point to a socket:

```text
3 -> socket:[123456]
```

This means the process has an open socket.

The number in brackets is an internal identifier, often a socket inode.

We can search for this socket in `/proc/net/tcp`, `/proc/net/udp`, or with tools like:

```bash
ss -p
```

or:

```bash
sudo lsof -i -P -n
```

We cover networking in more detail in Chapter 7.

**Pipes**

A descriptor may point to a pipe:

```text
5 -> pipe:[654321]
```

A pipe allows communication between two processes.

Example:

```bash
cat fichier.txt | grep erreur
```

Here, the output of `cat` is connected to the input of `grep` via a pipe.

In `/proc/<PID>/fd`, we can see these connections as `pipe:[...]`.

**Terminals**

A descriptor may point to a terminal:

```text
0 -> /dev/pts/2
1 -> /dev/pts/2
2 -> /dev/pts/2
```

`/dev/pts/2` represents a pseudo-terminal, often used by a graphical terminal or an SSH connection.

This means the process is attached to an interactive session.

**Devices**

A descriptor may point to a device:

```text
0 -> /dev/null
1 -> /dev/null
2 -> /dev/null
```

or:

```text
3 -> /dev/ttyUSB0
```

or:

```text
4 -> /dev/random
```

This can be very useful for diagnosing services, embedded programs, serial tools, or programs reading pseudo-random sources.

**Anonymous files and special resources**

We can also see special resources:

```text
anon_inode:[eventfd]
anon_inode:[timerfd]
anon_inode:[eventpoll]
```

These entries correspond to kernel anonymous objects used for advanced mechanisms:

- events;

- timers;

- epoll;

- signalfd;

- io_uring depending on the case.

We do not explore these in detail here, but we should be able to recognize them.

## The `/proc/<PID>/fdinfo` directory

**Purpose of `fdinfo`**

Alongside `fd`, we often find:

```bash
/proc/<PID>/fdinfo
```

This directory contains one file per descriptor.

Example:

```bash
ls /proc/$pid/fdinfo
```

Possible output:

```text
0  1  2  3
```

To read the information for a descriptor:

```bash
cat /proc/$pid/fdinfo/3
```

**Example content**

Possible output:

```text
pos:    128
flags:  0100002
mnt_id: 35
ino:    1234567
```

We find, among others:

| Field | Meaning |
|---|---|
|`pos`|current position in the file|
|`flags`|open flags|
|`mnt_id`|mount identifier|
|`ino`|associated inode|

For a regular file, `pos` indicates where the process is positioned in the file.

**Usefulness of `pos`**

Suppose a process is reading a file incrementally.

We can observe the position:

```bash
watch -n 1 "cat /proc/$pid/fdinfo/3"
```

If `pos` increases, the process is progressing in its read or write operation.

This can help determine if a program is making progress or stuck.

**Interpreting flags**

Flags are displayed numerically, often in octal.

They correspond to the file open flags, for example:

- read-only;

- write-only;

- read-write;

- append;

- non-blocking;

- close-on-exec.

Exact interpretation requires knowledge of kernel and libc constants.

For advanced diagnostics, we often prefer to use:

```bash
lsof
```

or:

```bash
strace
```

but `fdinfo` provides the raw source.

## Common case: deleted file still open

**The problem**

A very common system administration issue is:

1. a large file is deleted;

2. `ls` no longer shows it;

3. yet disk space is not freed;

4. the disk remains full;

5. a process still keeps the file open.

This often happens with log files.

Example:

```text
/var/log/app.log
```

is deleted, but the service continues writing to it.

**Why isn't the space freed?**

Under Linux, deleting a file with:

```bash
rm fichier.log
```

removes the file name from the directory.

However, if a process keeps the file open, the data remains associated with the inode until the descriptor is closed.

The file no longer has a visible name in the filesystem, but it still exists as long as a process references it.

We can summarize:

```text
Nom supprimé ≠ données immédiatement libérées si le fichier reste ouvert.
```

Space is freed when the last descriptor to this file is closed.

**Reproduce the case in a lab**

We create a file:

```bash
dd if=/dev/zero of=/tmp/gros-fichier.log bs=1M count=100
```

We start a process that keeps the file open:

```bash
tail -f /tmp/gros-fichier.log &
pid=$!
```

We delete the file:

```bash
rm /tmp/gros-fichier.log
```

The file no longer appears:

```bash
ls -lh /tmp/gros-fichier.log
```

But the process keeps it open.

We observe:

```bash
ls -l /proc/$pid/fd | grep deleted
```

Possible output:

```text
3 -> /tmp/gros-fichier.log (deleted)
```

**Find deleted files still open**

To search globally:

```bash
sudo find /proc/*/fd -lname '*deleted*' 2>/dev/null
```

Or with a more readable output:

```bash
sudo sh -c '
for fd in /proc/[0-9]*/fd/*; do
    target=$(readlink "$fd" 2>/dev/null) || continue
    case "$target" in
        *"(deleted)"*) echo "$fd -> $target" ;;
    esac
done
'
```

We can then identify the PID from the path:

```text
/proc/1234/fd/3 -> /var/log/app.log (deleted)
```

Here, the PID is `1234` and the descriptor is `3`.

**Free the space**

The proper solution is usually to restart or reload the affected service.

Example:

```bash
sudo systemctl restart mon-service
```

or:

```bash
sudo systemctl reload mon-service
```

depending on the service.

When the process closes the descriptor, the disk space is freed.

In some cases, we can truncate the descriptor directly, but this practice should be used with caution:

```bash
sudo truncate -s 0 /proc/<PID>/fd/<FD>
```

We only use it if we fully understand what we're doing, as we're modifying a resource still open by the process.

## Diagnosis: "which file is this process writing to?"

**Inspect descriptors**

Suppose a process writes heavily to disk.

We want to identify its open files.

We start with:

```bash
ls -l /proc/<PID>/fd
```

We look for regular files:

```text
1 -> /var/log/app.log
4 -> /data/output.dat
5 -> /tmp/cache.tmp
```

**Inspect positions with `fdinfo`**

For a given file, we check:

```bash
cat /proc/<PID>/fdinfo/<FD>
```

Then we observe over time:

```bash
watch -n 1 'cat /proc/<PID>/fdinfo/<FD>'
```

If `pos` increases rapidly, the process is reading or writing to this file.

**Cross-reference with file size**

We can check the file size:

```bash
ls -lh /proc/<PID>/fd/<FD>
```

or directly the target:

```bash
readlink /proc/<PID>/fd/<FD>
```

Then:

```bash
ls -lh "$(readlink /proc/<PID>/fd/<FD>)"
```

Note: This doesn't work if the file is deleted or if the path contains special cases.

## Diagnosis: "why isn't my service starting?"

**Descriptors and logs**

A service may fail because it cannot open:

- a configuration file;

- a log file;

- a socket;

- a certificate;

- a device;

- a temporary file.

When the service is still active, `/proc/<PID>/fd` can show what it successfully opened.

Example:

```bash
sudo ls -l /proc/<PID>/fd
```

We can verify if the expected file is indeed open.

**Supplement with `strace`**

If the process fails immediately, `/proc/<PID>/fd` may not be sufficient, as the process disappears too quickly.

In this case, we use:

```bash
strace -e openat,close,read,write -f commande
```

`strace` allows us to observe file openings in real time.

However, `/proc/<PID>/fd` remains useful for running processes.

## Diagnosis: too many open files

**Symptom**

A service may fail with an error like:

```text
Too many open files
```

This means it has reached a limit on open descriptors.

We can count the open descriptors:

```bash
ls /proc/<PID>/fd | wc -l
```

Example:

```text
1024
```

**Read process limits**

We check:

```bash
cat /proc/<PID>/limits
```

We look for:

```text
Max open files
```

Example:

```text
Max open files            1024                 1048576              files
```

We interpret:

- soft limit;

- hard limit;

- unit.

We will study `limits` in more detail in the next chapter, but it's already useful here.

**Find a descriptor leak**

If the number of descriptors continues to increase, we suspect a descriptor leak.

We can observe:

```bash
watch -n 1 "ls /proc/<PID>/fd | wc -l"
```

If the number keeps rising without decreasing, the application is opening files, sockets, or pipes without closing them properly.

We can inspect:

```bash
ls -l /proc/<PID>/fd
```

to see what type of resource is accumulating.

Examples:

```text
socket:[...]
pipe:[...]
/tmp/...
```

This guides the diagnosis.

## Sockets and Network Matching

**Identify a Socket**

In `fd`, we can see:

```text
7 -> socket:[4026532761]
```

This number corresponds to a socket.

To determine which connection it corresponds to, we typically use:

```bash
ss -tulpen
```

or:

```bash
sudo ss -p
```

**Use `lsof`**

We can also use:

```bash
sudo lsof -p <PID>
```

or for networking:

```bash
sudo lsof -Pan -p <PID> -i
```

This provides a more readable view of sockets.

However, it's important to understand that these tools aggregate information exposed by the kernel, particularly via `/proc`.

## Comparison with `lsof`

**Role of `lsof`**

`lsof` stands for "list open files."

It lists files opened by processes.

Example:

```bash
sudo lsof -p <PID>
```

Possible output:

```text
COMMAND PID USER FD   TYPE DEVICE SIZE/OFF NODE NAME
nginx   932 root cwd  DIR  259,2     4096  128 /
nginx   932 root txt  REG  259,2  1260032  456 /usr/sbin/nginx
nginx   932 root 1w   REG  259,2   123456  789 /var/log/nginx/access.log
nginx   932 root 2w   REG  259,2    23456  790 /var/log/nginx/error.log
nginx   932 root 6u  IPv4 123456      0t0  TCP *:80 (LISTEN)
```

**What `lsof` Provides**

`lsof` offers richer reading:

- command name;
- PID;
- user;
- file descriptor number;
- open mode;
- resource type;
- device;
- inode;
- readable name;
- interpreted network sockets.

`/proc/<PID>/fd` is more raw but available on almost all Linux systems without installing additional tools.

**When to Use `/proc` Instead of `lsof`?**

We directly use `/proc` when:

- `lsof` is not installed;
- we want to understand the raw source;
- we are writing a lightweight script;
- we are diagnosing in a minimal container;
- we want to observe a specific descriptor;
- we want to access a deleted but still open file.

We use `lsof` when:

- we want a synthetic view;
- we want to filter quickly;
- we want to interpret sockets;
- we want more human-readable output;
- we are performing an interactive diagnosis.

Both approaches are complementary.

## Accessing Content via `/proc/<PID>/fd/<FD>`

**Principle**

A link like:

```bash
/proc/<PID>/fd/3
```

can sometimes be used as a path to the open file.

Example:

```bash
cat /proc/<PID>/fd/3
```

This reads the content of the file associated with descriptor `3`, provided we have the necessary permissions.

**Case of Deleted File**

This is particularly useful when a file has been deleted but remains open.

If we have:

```text
/proc/1234/fd/3 -> /tmp/data.log (deleted)
```

we can sometimes recover its content:

```bash
cp /proc/1234/fd/3 /tmp/data-recupered.log
```

This can save accidentally deleted files as long as the process keeps them open.

**Precautions**

We must be cautious.

Reading a descriptor can have effects depending on the resource type:

- reading a pipe may consume data;
- reading a socket may disrupt the protocol;
- reading a terminal may interfere with input;
- writing to a descriptor may alter process behavior.

Therefore, we do not blindly manipulate `/proc/<PID>/fd/<FD>` in production.

## Redirections and Descriptor Inheritance

**Inheritance at Process Creation**

When a process creates a child using `fork()` followed by `exec()`, open descriptors may be inherited.

This is why a service might keep open a file or socket that comes from its parent.

Example:

```bash
bash -c 'sleep 1000' > /tmp/out.txt &
pid=$!
ls -l /proc/$pid/fd
```

We see that `sleep` inherits the standard output redirected to `/tmp/out.txt`.

**Close-on-exec**

To avoid inheriting unnecessary descriptors, programs can use the `close-on-exec` flag.

This flag indicates that the descriptor should be closed during an `exec()`.

In diagnostics, an accumulation of inherited descriptors can explain unexpected behavior:

- file impossible to unmount;
- socket kept open;
- log deleted but not released;

- child service keeping parent resources.

## Relationship Between Open Files and Unmounting

**Mount Point in Use**

A mount may refuse to unmount:

```bash
sudo umount /mnt/data
```

Possible error:

```text
target is busy
```

This often means a process is still using a file or directory on that mount.

**Identify Affected Processes**

We can use:

```bash
sudo lsof +f -- /mnt/data
```

or explore `/proc`:

```bash
sudo sh -c '
for fd in /proc/[0-9]*/fd/*; do
    target=$(readlink "$fd" 2>/dev/null) || continue
    case "$target" in
        /mnt/data/*) echo "$fd -> $target" ;;
    esac
done
'
```

We can also check current directories:

```bash
sudo ls -l /proc/[0-9]*/cwd 2>/dev/null | grep '/mnt/data'
```

A process may prevent unmounting simply because its current working directory is on the mount point.

## Complete Practical Case: Full Disk Due to Deleted Log

**Situation**

We have a server with a full partition.

The command:

```bash
df -h
```

shows that `/var` is at 100%.

We look for large files:

```bash
sudo du -h /var | sort -h | tail
```

But we don't find any file large enough to explain the disk usage.

We then suspect a deleted but still open file.

**Search in `/proc`**

We look for deleted descriptors:

```bash
sudo sh -c '
for fd in /proc/[0-9]*/fd/*; do
    target=$(readlink "$fd" 2>/dev/null) || continue
    case "$target" in
        *"(deleted)"*) echo "$fd -> $target" ;;
    esac
done
'
```

Possible output:

```text
/proc/2451/fd/7 -> /var/log/app/app.log (deleted)
```

We identify:

```text
PID = 2451
FD  = 7
fichier = /var/log/app/app.log
```

**Identify the Process**

We read:

```bash
cat /proc/2451/comm
tr '\0' ' ' < /proc/2451/cmdline; echo
grep -E '^(Name|State|Pid|PPid|Uid):' /proc/2451/status
```

For example, we find:

```text
app-server
/usr/bin/app-server --config /etc/app/config.yml
```

We now know which service is keeping the log open.

**Fix**

The proper fix is to make the service reopen its logs.

Depending on the service:

```bash
sudo systemctl reload app-server
```

or:

```bash
sudo systemctl restart app-server
```

Then we verify:

```bash
df -h /var
```

and:

```bash
sudo ls -l /proc/2451/fd 2>/dev/null | grep deleted
```

If the process was restarted, its old PID no longer exists and the space should be freed.

## Useful Scripts

**List Open Files by PID**

```bash
pid="$1"

if [ -z "$pid" ]; then
    echo "Usage: $0 <PID>" >&2
    exit 1
fi

if [ ! -d "/proc/$pid/fd" ]; then
    echo "Processus introuvable ou inaccessible : $pid" >&2
    exit 1
fi

for fd in /proc/$pid/fd/*; do
    target=$(readlink "$fd" 2>/dev/null) || continue
    printf "%5s -> %s\n" "${fd##*/}" "$target"
done
```

We can save this script as:

```bash
list-fd.sh
```

Then:

```bash
chmod +x list-fd.sh
./list-fd.sh 1234
```

**Count Open Descriptors by Process**

```bash
for dir in /proc/[0-9]*; do
    pid=${dir#/proc/}
    [ -d "$dir/fd" ] || continue

    count=$(ls "$dir/fd" 2>/dev/null | wc -l) || continue
    name=$(cat "$dir/comm" 2>/dev/null || echo "?")

    printf "%8s %8s %s\n" "$count" "$pid" "$name"
done | sort -n | tail
```

This command helps find processes with the most open descriptors.

**Find Deleted Files Still Open**

```bash
sudo sh -c '
for fd in /proc/[0-9]*/fd/*; do
    target=$(readlink "$fd" 2>/dev/null) || continue
    case "$target" in
        *"(deleted)"*)
            pid=$(echo "$fd" | cut -d/ -f3)
            comm=$(cat "/proc/$pid/comm" 2>/dev/null || echo "?")
            echo "PID=$pid COMM=$comm FD=${fd##*/} TARGET=$target"
            ;;
    esac
done
'
```

Possible output:

```text
PID=2451 COMM=app-server FD=7 TARGET=/var/log/app/app.log (deleted)
```

## Traps and Limitations

**A `fd` link isn't always a regular file**

In `/proc/<PID>/fd`, we can see:

```text
socket:[...]
pipe:[...]
anon_inode:[...]
```

We shouldn't assume every descriptor points to a regular file path.

**Reading a descriptor can have an effect**

Accessing:

```bash
/proc/<PID>/fd/<FD>
```

isn't always neutral.

For a regular file, reading is often safe.

For a socket, pipe, or terminal, reading may consume data or disrupt the process.

We must therefore be cautious.

**Permissions can hide information**

Depending on permissions, we may not see certain descriptors.

This is normal.

We should avoid hastily concluding a process has nothing open if we lack necessary permissions.

**Processes change during observation**

A process may open or close files while we're reading `/proc/<PID>/fd`.

A descriptor may disappear between:

```bash
ls /proc/<PID>/fd
```

and:

```bash
readlink /proc/<PID>/fd/<FD>
```

Robust scripts should tolerate these errors.

# Chapter 5 — Understanding a Process's Memory

## Virtual Memory and Physical Memory

**Why is a process's memory difficult to understand?**

When we say a process "uses memory," we greatly simplify reality.

Under Linux, a process doesn't directly see physical RAM. It works with a virtual address space.

This virtual space is then translated by the kernel and hardware, particularly by the MMU, into physical memory pages.

We must therefore distinguish several concepts:

|Concept|Meaning|
|---|---|
|Virtual memory|address space seen by the process|
|Resident memory|part actually present in RAM|
|Shared memory|memory used by multiple processes|
|Private memory|memory specific to a process|
|Anonymous memory|memory not directly associated with a file|
|Mapped memory|memory associated with a file or resource|

This distinction is essential to avoid incorrect conclusions.

**Classic example: `VmSize` does not measure RAM usage**

In `/proc/<PID>/status`, we can read:

```bash
grep -E '^(VmSize|VmRSS):' /proc/<PID>/status
```

Example:

```text
VmSize:   1250000 kB
VmRSS:      85000 kB
```

We might mistakenly believe the process consumes 1.25 GiB of RAM. This would be incorrect.

`VmSize` represents the total virtual memory space of the process.

`VmRSS` represents resident memory, that is, the portion currently present in RAM.

We note:

```text
VmSize élevé ≠ consommation RAM élevée.
VmRSS est souvent plus proche de la mémoire réellement présente en RAM.
```

However, even `VmRSS` should be interpreted with caution, as it includes shared memory.

## Prepare a sample process

**Launch a simple process**

To observe memory usage, we launch a simple process:

```bash
sleep 1000 &
pid=$!
echo "$pid"
```

Then we observe its memory information:

```bash
grep -E '^(Name|State|VmPeak|VmSize|VmRSS|RssAnon|RssFile|RssShmem):' /proc/$pid/status
```

We obtain an initial view.

However, `sleep` is very simple. To observe more mappings, we can use a richer program, for example our shell:

```bash
pid=$$
```

or a Python process:

```bash
python3 -c 'import time; data = bytearray(100 * 1024 * 1024); time.sleep(1000)' &
pid=$!
```

This process allocates approximately 100 MiB of memory and remains active.

**Cleanup at the end**

When launching a test process in the background, we must remember to terminate it:

```bash
kill $pid
```

If necessary:

```bash
kill -9 $pid
```

We avoid leaving test processes running unnecessarily.

## `/proc/<PID>/maps`: Memory mapping

**Read `maps`**

The main file for understanding a process's memory organization is:

```bash
cat /proc/<PID>/maps
```

Example:

```bash
cat /proc/$pid/maps | head
```

Possible output:

```text
55b1f3b2d000-55b1f3b2f000 r--p 00000000 08:02 393324 /usr/bin/sleep
55b1f3b2f000-55b1f3b33000 r-xp 00002000 08:02 393324 /usr/bin/sleep
55b1f3b33000-55b1f3b35000 r--p 00006000 08:02 393324 /usr/bin/sleep
55b1f3b35000-55b1f3b36000 r--p 00007000 08:02 393324 /usr/bin/sleep
55b1f3b36000-55b1f3b37000 rw-p 00008000 08:02 393324 /usr/bin/sleep
55b1f4f4f000-55b1f4f70000 rw-p 00000000 00:00 0      [heap]
7f83d5c00000-7f83d5c21000 rw-p 00000000 00:00 0
7f83d5c21000-7f83d6000000 ---p 00000000 00:00 0
```

Each line describes a memory region of the process.

**Structure of a `maps` line**

A line in `/proc/<PID>/maps` typically follows this structure:

```text
adresse-début-adresse-fin permissions offset périphérique inode chemin
```

Example:

```text
55b1f3b2f000-55b1f3b33000 r-xp 00002000 08:02 393324 /usr/bin/sleep
```

We can break it down:

| Field | Example | Meaning |
|---|---|---|
| Address range | `55b1f3b2f000-55b1f3b33000` | virtual memory region |
| Permissions | `r-xp` | read, write, execute, shared permissions |
| Offset | `00002000` | offset in the mapped file |
| Device | `08:02` | device containing the file |
| Inode | `393324` | inode of the file |
| Path | `/usr/bin/sleep` | file or special region |

**Address ranges**

The first column indicates the virtual address range.

Example:

```text
55b1f3b2f000-55b1f3b33000
```

This means the region starts at virtual address:

```text
55b1f3b2f000
```

and ends at:

```text
55b1f3b33000
```

We can calculate the size of this region:

```text
0x55b1f3b33000 - 0x55b1f3b2f000 = 0x4000
```

That is 16 KiB.

We can automate this calculation, but the main idea is that `maps` exposes virtual address ranges, not physical addresses.

**Memory permissions**

The second column indicates permissions.

Examples:

```text
r--p
r-xp
rw-p
---p
r--s
rw-s
```

We interpret the characters:

| Character | Meaning |
|---|---|
| `r` | read permission granted |
| `w` | write permission granted |
| `x` | execute permission granted |
| `-` | permission not present |
| `p` | private mapping |
| `s` | shared mapping |

Example:

```text
r-xp
```

means:

```text
lisible, exécutable, non modifiable, privé
```

This is typically a code region.

Example:

```text
rw-p
```

means:

```text
lisible, modifiable, non exécutable, privé
```

This is typically a data or heap region.

## Important memory regions

**Main executable**

In `maps`, we often see multiple lines associated with the executable.

Example:

```text
55b1f3b2d000-55b1f3b2f000 r--p ... /usr/bin/sleep
55b1f3b2f000-55b1f3b33000 r-xp ... /usr/bin/sleep
55b1f3b33000-55b1f3b35000 r--p ... /usr/bin/sleep
55b1f3b36000-55b1f3b37000 rw-p ... /usr/bin/sleep
```

We observe that the same file can be mapped multiple times with different permissions.

This corresponds to the different sections of the binary:

- executable code;
- read-only data;
- modifiable data;
- metadata.

We can link this to executable formats like ELF.

**The heap: `[heap]`**

The heap is a memory region used for dynamic allocations.

In `maps`, it often appears as:

```text
55b1f4f4f000-55b1f4f70000 rw-p 00000000 00:00 0 [heap]
```

The heap is used by functions such as:

```c
malloc()
calloc()
realloc()
free()
```

In Python, JavaScript, Java, Ruby, or Go, the runtime manages allocations itself, but ultimately relies on the system's memory mechanisms.

We can search for the heap:

```bash
grep '\[heap\]' /proc/$pid/maps
```

A process can have a heap of varying size depending on its behavior.


**The stack: `[stack]`**

The stack of the main thread often appears like this:

```text
7ffcc7b4d000-7ffcc7b6e000 rw-p 00000000 00:00 0 [stack]
```

We can search for it:

```bash
grep '\[stack\]' /proc/$pid/maps
```

The stack contains, among other things:

- local variables;
- return addresses;
- call frames;
- some temporary data.

Each thread can have its own stack.

In multi-threaded processes, we can observe the stacks per thread in:

```bash
/proc/<PID>/task/<TID>/maps
```

**Shared libraries**

Shared libraries appear with their paths.

Examples:

```text
/usr/lib/x86_64-linux-gnu/libc.so.6
/usr/lib/x86_64-linux-gnu/libpthread.so.0
/usr/lib/x86_64-linux-gnu/libm.so.6
```

We can list them:

```bash
awk '{print $6}' /proc/$pid/maps 2>/dev/null | grep '^/' | sort -u
```

This allows us to see the libraries loaded by the process.

This is useful for diagnosing:

- a wrong library version;
- dependency conflicts;
- a binary loading an unexpected library;
- an application using many native modules.

**Anonymous memory**

Some lines do not have a path.

Example:

```text
7f83d5c00000-7f83d5c21000 rw-p 00000000 00:00 0
```

We often refer to anonymous memory.

It is not directly associated with a file.

It may correspond to:

- dynamic allocations;
- areas reserved by the runtime;
- thread stacks;
- buffers;
- internal areas of libraries.

A large amount of anonymous memory can be normal for certain applications, but it can also indicate a memory leak.

**File mappings**

A process can map a file into memory.

This can be done using the system call:

```c
mmap()
```

A mapped file can be read as if it were in memory.

This is particularly useful for:

- loading an executable;
- loading shared libraries;
- efficiently accessing large files;
- sharing memory between processes;
- implementing certain databases;
- handling large files.

In `maps`, these mappings appear with the file path.

## Understanding `maps` with an example

**Display a simplified view**

We can display memory regions with their permissions and paths:

```bash
awk '{print $1, $2, $6}' /proc/$pid/maps | head -30
```

Note: Not all lines necessarily have a sixth field.

We can write a more readable version:

```bash
awk '
{
  path = $6
  if (path == "") path = "[anonymous]"
  print $1, $2, path
}
' /proc/$pid/maps | head -30
```

**List executable regions**

Executable regions have the permission `x`.

```bash
awk '$2 ~ /x/ { print }' /proc/$pid/maps
```

We typically find:

- the main binary;
- shared libraries;
- the dynamic linker;
- sometimes JIT zones for certain runtimes.

For environments like JavaScript, Java, .NET, or certain database engines, the presence of dynamically generated executable memory can be normal.

**List writable regions**

Writable regions have the permission `w`.

```bash
awk '$2 ~ /w/ { print }' /proc/$pid/maps | head
```

We often find:

- the heap;
- the stack;
- anonymous areas;
- modifiable data areas;
- some shared areas.

**Search for deleted mapped files**

As with descriptors, a process can still map a deleted file.

We can search for it:

```bash
grep deleted /proc/$pid/maps
```

Example:

```text
7f1234000000-7f1234200000 r-xp ... /usr/lib/libold.so (deleted)
```

This can happen after a library update.

The process continues to use the old version until it is restarted.

## `/proc/<PID>/smaps`: detailed statistics per mapping

**Reading `smaps`**

The file:

```bash
/proc/<PID>/smaps
```

provides detailed statistics for each memory region.

We can read it:

```bash
cat /proc/$pid/smaps | head -60
```

The output resembles `maps`, but each mapping is followed by many lines.

Extract:

```text
55b1f3b2f000-55b1f3b33000 r-xp 00002000 08:02 393324 /usr/bin/sleep
Size:                  16 kB
KernelPageSize:         4 kB
MMUPageSize:            4 kB
Rss:                   16 kB
Pss:                    4 kB
Shared_Clean:          16 kB
Shared_Dirty:           0 kB
Private_Clean:          0 kB
Private_Dirty:          0 kB
Referenced:            16 kB
Anonymous:              0 kB
Swap:                   0 kB
```

`smaps` is much more detailed than `maps`.

**Cost of reading `smaps`**

Reading `smaps` can be more expensive than reading `maps`.

On a large process with many mappings, `smaps` can be large and require significant kernel work.

Therefore, we avoid reading `smaps` very frequently in production without a specific reason.

For a lighter summary, we sometimes prefer:

```bash
/proc/<PID>/smaps_rollup
```

which we then analyze.

**Key fields in `smaps`**

The table below lists the most useful fields.

| Field | Meaning |
|---|---|
| `Size` | virtual size of the mapping |
| `Rss` | resident memory in RAM |
| `Pss` | proportional share of memory |
| `Shared_Clean` | clean shared memory |
| `Shared_Dirty` | dirty shared memory |
| `Private_Clean` | clean private memory |
| `Private_Dirty` | dirty private memory |
| `Referenced` | recently referenced memory |
| `Anonymous` | anonymous memory |
| `Swap` | memory from this mapping swapped out |

We don't need all fields for an initial diagnosis, but we must understand the main ones.

## RSS, PSS, shared memory, and private memory

**RSS: Resident Set Size**

RSS represents the memory of the process currently present in RAM.

In `status`, we have:

```bash
grep '^VmRSS:' /proc/$pid/status
```

In `smaps`, each mapping has a line:

```text
Rss: 16 kB
```

RSS is useful, but it can be misleading.

Why? Because it counts shared memory in every process that uses it.

**Example of RSS limitation**

Suppose a shared library of 10 MiB is used by 20 processes.

The RSS of each process might include those 10 MiB.

If we naively sum the RSS of the 20 processes, we might count the same memory multiple times.

This leads to an overestimation.

That's why RSS is useful for observing a single process, but dangerous for summing memory across a set of processes.

**PSS: Proportional Set Size**

PSS distributes shared memory among the processes using it.

If a memory page is shared by 4 processes, each process gets a quarter of that page in its PSS.

This provides a more accurate estimate of a process's actual memory contribution.

In `smaps`, we see:

```text
Pss: 4 kB
```

For summing memory across multiple processes, PSS is often more relevant than RSS.

**Private memory**

Private memory is exclusive to a process.

In `smaps`, it appears notably under:

```text
Private_Clean
Private_Dirty
```

- `Private_Clean`: clean private memory, potentially readable from a file;
- `Private_Dirty`: dirty private memory, truly exclusive to the process.

`Private_Dirty` memory is often interesting for detecting the actual memory consumed by an application.

**Shared memory**

Shared memory appears under:

```text
Shared_Clean
Shared_Dirty
```

It can correspond to:

- shared libraries;
- pages shared between processes;
- explicitly shared memory;
- shared mapped files.

A high amount of shared memory is not necessarily problematic.

On the contrary, it can be an efficiency mechanism.

## `/proc/<PID>/smaps_rollup`: memory summary

**Reading `smaps_rollup`**

On modern kernels, we can read:

```bash
cat /proc/$pid/smaps_rollup
```

Example:

```text
55b1f3b2d000-7ffcc7b6e000 ---p 00000000 00:00 0 [rollup]
Rss:                1216 kB
Pss:                 180 kB
Pss_Dirty:           104 kB
Shared_Clean:       1112 kB
Shared_Dirty:          0 kB
Private_Clean:         0 kB
Private_Dirty:       104 kB
Referenced:         1216 kB
Anonymous:           104 kB
Swap:                  0 kB
```

This file aggregates `smaps` information for the entire process.

It's very convenient for obtaining a summary view.

**Extracting key fields**

We can read only a few fields:

```bash
grep -E '^(Rss|Pss|Private_Dirty|Shared_Clean|Swap):' /proc/$pid/smaps_rollup
```

Example:

```text
Rss:                1216 kB
Pss:                 180 kB
Shared_Clean:       1112 kB
Private_Dirty:       104 kB
Swap:                  0 kB
```

This information provides a more detailed view than `VmRSS`.

**When do we prefer `smaps_rollup`?**

We prefer `smaps_rollup` when:

- we want a memory summary of the process;
- we don't want to analyze mapping by mapping;
- we want a finer estimate than `status`;
- we want to observe `Pss`;
- we seek a more realistic memory contribution.

We prefer `smaps` when:

- we want to understand which memory area is consuming;
- we're looking for a specific library or mapping;
- we're analyzing a fine memory leak;
- we want to precisely distinguish anonymous, file-mapped, heap, and stack areas.

## Calculating a memory summary with `awk`

**Summing RSS in `smaps`**

We can sum the `Rss` lines:

```bash
awk '/^Rss:/ { total += $2 } END { printf "RSS total: %.2f MiB\n", total/1024 }' /proc/$pid/smaps
```

This should be close to `VmRSS`.

**Summing PSS**

```bash
awk '/^Pss:/ { total += $2 } END { printf "PSS total: %.2f MiB\n", total/1024 }' /proc/$pid/smaps
```

PSS is often more interesting for understanding a process's actual share.


**Add private dirty memory**

```bash
awk '/^Private_Dirty:/ { total += $2 } END { printf "Private_Dirty: %.2f MiB\n", total/1024 }' /proc/$pid/smaps
```

This value is useful to determine which modified memory truly belongs to the process.

**Group by mapped file**

We can produce an approximate view by path:

```bash
awk '
/^[0-9a-f]+-[0-9a-f]+/ {
    path=$6
    if (path=="") path="[anonymous]"
}
/^Rss:/ {
    rss[path]+=$2
}
END {
    for (p in rss) {
        printf "%10.2f MiB  %s\n", rss[p]/1024, p
    }
}
' /proc/$pid/smaps | sort -n | tail
```

This allows identifying paths or categories that contribute most to RSS.

We remain cautious: this script is educational and can be improved.

## `/proc/<PID>/limits`: resource limits

**Read limits**

The file:

```bash
cat /proc/<PID>/limits
```

displays the resource limits of the process.

Example:

```text
Limit                     Soft Limit           Hard Limit           Units
Max cpu time              unlimited            unlimited            seconds
Max file size             unlimited            unlimited            bytes
Max data size             unlimited            unlimited            bytes
Max stack size            8388608              unlimited            bytes
Max core file size        0                    unlimited            bytes
Max resident set          unlimited            unlimited            bytes
Max processes             30995                30995                processes
Max open files            1024                 1048576              files
Max locked memory         65536                65536                bytes
Max address space         unlimited            unlimited            bytes
```

These limits correspond to the resource limits applicable to the process.

**Soft limit and hard limit**

We distinguish:

|Type|Meaning|
|---|---|
|Soft limit|limit currently applied|
|Hard limit|maximum limit the process can generally set without additional privileges|

A process can often increase its soft limit up to the hard limit.

To exceed the hard limit, additional privileges are usually required.

**Important limits for memory**

Several limits can impact memory:

|Limit|Role|
|---|---|
|`Max data size`|maximum size of the data segment|
|`Max stack size`|maximum stack size|
|`Max resident set`|RSS limit, rarely used as a strict modern constraint|
|`Max locked memory`|memory that can be locked in RAM|
|`Max address space`|maximum size of the virtual address space|

The most visible limit in many cases is `Max stack size`.

Example:

```bash
grep 'Max stack size' /proc/$pid/limits
```

Possible output:

```text
Max stack size            8388608              unlimited            bytes
```

This corresponds to an 8 MiB stack by default in many configurations.

**Link with `ulimit`**

In the shell, we can display limits with:

```bash
ulimit -a
```

Child processes typically inherit limits from the shell or service that launched them.

Example:

```bash
ulimit -n
```

displays the limit on the number of open files.

We connect this with the previous chapter:

```text
Une erreur “Too many open files” est souvent liée à la limite Max open files.
```

**Systemd limits**

For a service launched by systemd, limits can be defined in the unit.

Examples:

```ini
LimitNOFILE=65536
LimitNPROC=4096
LimitSTACK=8M
```

After modification, we reload systemd:

```bash
sudo systemctl daemon-reload
sudo systemctl restart mon-service
```

Then we verify in:

```bash
cat /proc/<PID>/limits
```

We don't just read the configuration file: we verify the limit actually applied to the process.

## Diagnose a memory leak

**Symptom**

A memory leak often manifests as a continuous growth in memory consumed by a process.

We can observe:

```bash
watch -n 2 "grep -E '^(VmSize|VmRSS|RssAnon):' /proc/$pid/status"
```

If `VmRSS` or `RssAnon` continuously increases without decreasing, we suspect a leak or accumulation of data.

**Observe `smaps_rollup`**

We can also observe:

```bash
watch -n 2 "grep -E '^(Rss|Pss|Private_Dirty|Anonymous|Swap):' /proc/$pid/smaps_rollup"
```

The interesting fields are:

- `Rss`;
- `Pss`;
- `Private_Dirty`;
- `Anonymous`;
- `Swap`.

If `Private_Dirty` and `Anonymous` continuously increase, this may indicate that the process is accumulating its own memory.

**Differentiate leak and application cache**

Memory growth is not always a leak.

It can correspond to:

- a voluntary application cache;
- a runtime warm-up;
- a JIT;
- a connection pool;
- data loading;
- an internal queue;
- normal load increase.

We must cross-reference with:

- application logs;
- business metrics;
- traffic;
- number of requests;
- queue sizes;
- runtime metrics.

`/proc` provides symptoms, not always the exact application cause.

## Special case of modern runtimes

**Java**

A Java process can reserve a large virtual memory space.

We can see a very high `VmSize` without actual RAM being used.

We need to cross-reference with:

```bash
jcmd
jstat
jmap
```

and JVM options:

```text
-Xms
-Xmx
-XX:MaxRAMPercentage
```

`/proc` gives the kernel view, but the JVM has its own memory management.

**Node.js**

Node.js uses the V8 engine.

The memory observed in `/proc` includes:

- JavaScript heap;
- Native buffers;
- Libraries;
- JIT code;
- Native C++ allocations;
- Native modules.

We cannot conclude solely with `VmRSS`.

We sometimes need to supplement with:

```bash
node --inspect
process.memoryUsage()
```

or memory dumps.

**Python**

Python can retain memory via its internal allocator.

After releasing Python objects, memory may not be immediately returned to the system.

We can therefore observe a stable or high RSS even if the application has released objects.

We supplement with:

- `tracemalloc`;
- `objgraph`;
- memory profiles;
- application metrics.

**Go**

Go uses its own garbage collector.

The runtime may reserve memory, reuse it, and not immediately return it to the system.

We supplement with:

- `pprof`;
- runtime metrics;
- `GOMEMLIMIT`;
- `GOGC`.

Once again, `/proc` is indispensable, but it does not replace runtime-specific tools.

## Memory and Containers

**Limitation from the `/proc` perspective**

In a container, `/proc/<PID>/status`, `maps`, and `smaps` describe the process.

However, the actual memory limit may be imposed by cgroups.

A process may see a large amount of system memory in `/proc/meminfo`, but be limited to 512 MiB by its container.

We therefore need to cross-reference with:

```bash
cat /proc/1/cgroup
```

and cgroup files in:

```bash
/sys/fs/cgroup
```

**OOM in Containers**

When a container exceeds its memory limit, it may be killed by the OOM mechanism.

From the application, we can observe:

- an increase in RSS;
- memory pressure;
- followed by abrupt termination.

In Kubernetes, this often appears as:

```text
OOMKilled
```

To diagnose, we cross-reference:

- `/proc/<PID>/status`;
- `/proc/<PID>/smaps_rollup`;
- cgroup metrics;
- Kubernetes events;
- pod logs.

## Security and Memory

**Sensitive Information in Memory**

A process's memory may contain:

- passwords;
- tokens;
- private keys;
- application secrets;
- user data;
- request content;
- temporary data.

Some `/proc` files may expose sensitive information if permissions are too permissive.

**`/proc/<PID>/mem`**

There exists a file:

```bash
/proc/<PID>/mem
```

representing the process's memory.

We do not use it in this course as a direct read tool.

Access is heavily restricted, as it would allow reading or modifying a process's memory.

We simply note:

```text
/proc/<PID>/mem est très sensible et ne doit pas être manipulé sans cadre précis.
```

**Memory Dumps**

A core dump may contain all of a process's memory at the time of a crash.

This can help with debugging, but it may also expose secrets.

The core dump limit appears in:

```bash
grep 'Max core file size' /proc/$pid/limits
```

If the limit is `0`, core dumps are disabled for this process.

We must treat memory dumps as sensitive data.

## Full Practical Case: Analyzing a Process's Memory

**Situation**

We have a suspect application process consuming excessive memory.

We have its PID:

```bash
pid=1234
```

We want to establish an initial diagnosis.

**Identify the Process**

We start with:

```bash
cat /proc/$pid/comm
tr '\0' ' ' < /proc/$pid/cmdline
echo
grep -E '^(Name|State|Pid|PPid|Threads):' /proc/$pid/status
```

We verify we are analyzing the correct process.

**Read the Process's Global Memory**

We read:

```bash
grep -E '^(VmPeak|VmSize|VmRSS|RssAnon|RssFile|RssShmem):' /proc/$pid/status
```

We interpret:

- `VmSize`: virtual space;
- `VmRSS`: resident memory;
- `RssAnon`: anonymous memory;
- `RssFile`: file-backed memory;
- `RssShmem`: shared memory.

**Read the Detailed Summary**

If available:

```bash
grep -E '^(Rss|Pss|Private_Dirty|Shared_Clean|Anonymous|Swap):' /proc/$pid/smaps_rollup
```

We obtain a finer view.

We particularly look for:

- high PSS;
- high Private_Dirty;
- high Anonymous;
- non-zero Swap.

**Identify Key Mappings**

We look at the largest contributors:

```bash
awk '
/^[0-9a-f]+-[0-9a-f]+/ {
    path=$6
    if (path=="") path="[anonymous]"
}
/^Rss:/ {
    rss[path]+=$2
}
END {
    for (p in rss) {
        printf "%10.2f MiB  %s\n", rss[p]/1024, p
    }
}
' /proc/$pid/smaps | sort -n | tail -20
```

We search for:

- significant anonymous memory;
- large mapped files;

- unexpected libraries;

- significant heap segments;

- deleted files still mapped.

**Observe the evolution**

We observe over time:

```bash
watch -n 5 "grep -E '^(VmRSS|RssAnon):' /proc/$pid/status"
```

or:

```bash
watch -n 5 "grep -E '^(Rss|Pss|Private_Dirty|Anonymous|Swap):' /proc/$pid/smaps_rollup"
```

If memory increases continuously, we formulate a hypothesis of a leak or accumulation.

**Formulate a conclusion**

Example of a cautious conclusion:

```text
Nous observons que le processus possède un VmRSS élevé, mais qu’une partie importante est partagée. Le PSS est plus modéré. La mémoire privée dirty reste stable. Nous ne concluons donc pas à une fuite mémoire immédiate.
```

Another example:

```text
Nous observons une croissance continue de RssAnon et Private_Dirty. Cette évolution suggère une accumulation de mémoire propre au processus. Nous devons compléter l’analyse avec les outils du runtime applicatif.
```

## Useful scripts

**Memory summary for a PID**

```bash
##!/usr/bin/env bash

pid="$1"

if [ -z "$pid" ]; then
    echo "Usage: $0 <PID>" >&2
    exit 1
fi

if [ ! -d "/proc/$pid" ]; then
    echo "Processus introuvable : $pid" >&2
    exit 1
fi

echo "Processus"
echo "---------"
cat "/proc/$pid/comm" 2>/dev/null || true
tr '\0' ' ' < "/proc/$pid/cmdline" 2>/dev/null
echo
echo

echo "Status mémoire"
echo "--------------"
grep -E '^(VmPeak|VmSize|VmRSS|RssAnon|RssFile|RssShmem):' "/proc/$pid/status" 2>/dev/null || true
echo

if [ -r "/proc/$pid/smaps_rollup" ]; then
    echo "smaps_rollup"
    echo "-------------"
    grep -E '^(Rss|Pss|Private_Dirty|Shared_Clean|Anonymous|Swap):' "/proc/$pid/smaps_rollup"
else
    echo "smaps_rollup indisponible"
fi
```

We can save it as:

```bash
mem-summary.sh
```

Then:

```bash
chmod +x mem-summary.sh
./mem-summary.sh 1234
```

**Monitor memory for a process**

```bash
watch -n 2 "grep -E '^(VmSize|VmRSS|RssAnon|RssFile|RssShmem):' /proc/<PID>/status"
```

We replace `<PID>` with the actual PID.

**Display loaded libraries**

```bash
awk '{print $6}' /proc/<PID>/maps 2>/dev/null | grep '^/' | sort -u
```

This command lists files mapped from disk.

**Search for deleted mapped files**

```bash
grep deleted /proc/<PID>/maps
```

If we find deleted libraries or files, we can consider restarting the process to reload current versions.

## Pitfalls and limitations

**Do not confuse virtual and physical**

A very large `VmSize` can be normal.

Some programs reserve a lot of virtual space without actually using that much RAM.

We also look at:

- `VmRSS`;
- `RssAnon`;
- `Pss`;
- `Private_Dirty`.

**Do not naively sum RSS**

Summing the RSS of multiple processes can overestimate memory usage, as shared memory is counted multiple times.

For a more accurate estimate, we prefer PSS.

**`smaps` can be expensive**

Reading `smaps` too frequently across many processes can be costly.

For regular monitoring, we prefer dedicated tools or already aggregated metrics.

**Runtimes have their own logic**

Java, Go, Python, Node.js, and other runtimes manage memory in specific ways.

`/proc` provides the kernel's view, but not always the application's cause.

We complement with language-specific tools.

**Containers add a layer**

In a container, we must cross-reference `/proc` with cgroups.

Otherwise, we risk misinterpreting memory limits.

# Chapter 6 — Namespaces, cgroups, PSI, mounts, and networking

## Namespaces viewed from `/proc/<PID>/ns`

```bash
ls -l /proc/$$/ns
```

We can obtain entries such as:

```text
cgroup
ipc
mnt
net
pid
pid_for_children
time
time_for_children
user
uts
```

The links use an identity of the form:

```text
net:[4026531840]
```

Two processes whose links to a namespace type have the same identity share that instance.

Example:

```bash
readlink /proc/$$/ns/net
readlink /proc/1/ns/net
```

To join a namespace, the preferred tool is:

```bash
nsenter
```

See `[[Les namespaces Linux]]`.

---

## Cgroups viewed from `/proc`

### `/proc/<PID>/cgroup`

```bash
cat /proc/$$/cgroup
```

With a unified cgroup v2 hierarchy, a typical output is:

```text
0::/user.slice/user-1000.slice/session-2.scope
```

This file allows us to determine **in which cgroup** the process resides.

### Limits are not in `/proc/<PID>/cgroup`

To know the actual limits:

```bash
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/cpu.max
cat /sys/fs/cgroup/pids.max
```

The distinction is therefore:

```text
/proc/<PID>/cgroup    appartenance
/sys/fs/cgroup       contrôles + compteurs cgroup
```

---

## PSI: measuring resource pressure

PSI is one of the most useful modern interfaces of procfs.

We find:

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

Example:

```text
some avg10=1.20 avg60=0.42 avg300=0.10 total=123456
full avg10=0.00 avg60=0.00 avg300=0.00 total=789
```

### `some`

`some` measures the time during which **at least one task** is blocked due to lack of the considered resource.

### `full`

For resources that expose it, `full` measures periods where **all non-idle tasks concerned** are simultaneously blocked.

This is a strong signal of contention.

### Why PSI is better than a simple percentage

Example:

```text
CPU à 100 %
```

can be perfectly normal for a parallel batch.

Conversely:

```text
memory full élevé
```

directly shows time loss due to memory pressure.

PSI can be used for:

- autoscaling;
- admission control;
- saturation detection;
- triggering actions before OOM;
- workload comparison.

### PSI cgroup

Cgroup v2 can also expose pressure per cgroup under `/sys/fs/cgroup`.

For a container, this view is often more relevant than the host's global pressure.


## Mounts: Why Prefer `mountinfo`

### `/proc/self/mounts`

```bash
cat /proc/self/mounts
```

provides a view compatible with the historical mount table format.

### `/proc/self/mountinfo`

For modern analysis:

```bash
cat /proc/self/mountinfo
```

is generally richer.

We can find, for example:

- mount ID;
- parent mount ID;
- major:minor;
- mount root;
- mount point;
- options;
- propagation information;
- filesystem type;
- source.

This allows for a much more precise understanding of mount namespaces and bind mounts.

### Using `findmnt`

For a human-friendly tool:

```bash
findmnt
findmnt -T /chemin
```

is often preferable to manual parsing.

---

## Networking and `/proc/net`

### View by network namespace

On modern Linux:

```text
/proc/net
```

reflects the network namespace of the current process and is linked to the view of `/proc/self/net`.

Thus, two containers can obtain different content for:

```bash
cat /proc/net/dev
```

### Interfaces

```bash
cat /proc/net/dev
```

provides counters per interface.

For a structured user interface:

```bash
ip -s link
```

### TCP/UDP

Historical files exist:

```text
/proc/net/tcp
/proc/net/tcp6
/proc/net/udp
/proc/net/udp6
/proc/net/unix
```

Their format is low-level.

We generally prefer:

```bash
ss -lntup
```

which uses the appropriate kernel interfaces and provides a robust presentation.

### ARP and routes

Files:

```text
/proc/net/arp
/proc/net/route
```

still exist, but `ip neigh` and `ip route` are preferable for modern administration.

---

# Chapter 7 — Kernel Parameters with `/proc/sys` and `sysctl`

## Overview of `/proc/sys`

**A kernel configuration interface**

The `/proc/sys` directory exposes internal Linux kernel parameters.

We can traverse it with:

```bash
ls /proc/sys
```

Possible output:

```text
abi
debug
dev
fs
kernel
net
sunrpc
user
vm
```

These subdirectories organize parameters by domain.

Unlike many files in `/proc`, some files in `/proc/sys` are modifiable. When we write to them, we are not modifying a regular text file: we are asking the kernel to change an active parameter.

Example:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

If the value is:

```text
0
```

IPv4 routing is not enabled.

If we write:

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

we temporarily enable IPv4 forwarding.

**Caution: We are acting on the kernel**

We must be very careful.

Reading a parameter is generally safe:

```bash
cat /proc/sys/vm/swappiness
```

Modifying a parameter can have immediate consequences:

```bash
echo 10 | sudo tee /proc/sys/vm/swappiness
```

Depending on the parameter, we can affect:

- networking;
- memory;
- security;
- system limits;
- file behavior;
- performance;
- stability.

We therefore keep in mind:

```text
/proc/sys est une interface de configuration active du noyau.
Nous ne modifions pas ces paramètres sans comprendre leur effet.
```

## Organization of `/proc/sys`

**Major domains**

The main directories correspond to major kernel domains.

|Directory|General role|
|---|---|
|`/proc/sys/kernel`|general kernel parameters|
|`/proc/sys/vm`|virtual memory management|
|`/proc/sys/net`|network stack|
|`/proc/sys/fs`|filesystems and associated limits|
|`/proc/sys/user`|user namespace and resource limits|
|`/proc/sys/debug`|debug parameters|
|`/proc/sys/dev`|some devices|
|`/proc/sys/abi`|ABI compatibility|
|`/proc/sys/sunrpc`|parameters related to SunRPC/NFS|

We can explore:

```bash
find /proc/sys -maxdepth 2 -type f | head
```

or:

```bash
tree -L 2 /proc/sys 2>/dev/null
```

if `tree` is installed.

**Simple files, complex effects**

Many parameters are represented by files containing a simple value.

Example:

```bash
cat /proc/sys/kernel/hostname
```

Output:

```text
machine-test
```

Another example:

```bash
cat /proc/sys/vm/swappiness
```

Output:

```text
60
```

The value is simple, but its interpretation can be complex.

We must therefore distinguish:

```text
facilité de lecture ≠ simplicité du comportement noyau
```

## Reading Kernel Parameters

**Reading the current hostname**

We can read the current hostname:

```bash
cat /proc/sys/kernel/hostname
```

This name corresponds to the kernel's current hostname.

We can compare with:

```bash
hostname
```

The file `/proc/sys/kernel/hostname` shows the active state, while files like `/etc/hostname` serve for persistent configuration depending on the distribution.

**Reading the value of `swappiness`**

The `swappiness` parameter influences the kernel's tendency to use swap.

```bash
cat /proc/sys/vm/swappiness
```

Possible value:

```text
60
```

A lower value tends to reduce swap usage without completely disabling it.

We must not oversimplify:

```text
swappiness faible ≠ swap désactivé
swappiness élevé ≠ système forcément lent
```

This is a tuning parameter, not an absolute switch.

**Reading IPv4 forwarding**

We read:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

Possible values:

```text
0
```

or:

```text
1
```

Interpretation:

|Value|Meaning|
|---|---|
|`0`|the kernel does not route IPv4 packets between interfaces|
|`1`|the kernel can route IPv4 packets between interfaces|

This parameter is important for:

- Linux routers;

- machines performing NAT;

- VPNs;

- containers;

- Kubernetes;

- network gateways.

**Reading file limits**

We can read:

```bash
cat /proc/sys/fs/file-max
```

This parameter indicates the maximum number of open files system-wide.

We can also observe the current state with:

```bash
cat /proc/sys/fs/file-nr
```

Possible output:

```text
12032   0   9223372036854775807
```

Depending on the kernel, these fields indicate the number of allocated file handles and the maximum limit.

We connect this to Chapter 5: a process has its own file descriptors, but the system also has global limits.

## Correspondence between `/proc/sys` and `sysctl`

**The `sysctl` command**

The `sysctl` command allows reading and modifying parameters exposed via `/proc/sys`.

Example:

```bash
sysctl vm.swappiness
```

Output:

```text
vm.swappiness = 60
```

This parameter corresponds to the file:

```bash
/proc/sys/vm/swappiness
```

The correspondence is straightforward:

```text
/proc/sys/vm/swappiness
↔
vm.swappiness
```

The `/` becomes a `.`.

**Examples of correspondence**

|`/proc/sys` file|`sysctl` name|
|---|---|
|`/proc/sys/kernel/hostname`|`kernel.hostname`|
|`/proc/sys/vm/swappiness`|`vm.swappiness`|
|`/proc/sys/net/ipv4/ip_forward`|`net.ipv4.ip_forward`|
|`/proc/sys/fs/file-max`|`fs.file-max`|
|`/proc/sys/kernel/pid_max`|`kernel.pid_max`|

We can therefore read:

```bash
cat /proc/sys/kernel/pid_max
```

or:

```bash
sysctl kernel.pid_max
```

Both provide the same information in different formats.

**Listing available parameters**

We can list all parameters known to `sysctl`:

```bash
sysctl -a
```

This command can produce many lines.

We often filter with `grep`:

```bash
sysctl -a | grep swappiness
sysctl -a | grep ip_forward
sysctl -a | grep '^net.ipv4'
```

We can also explore `/proc/sys` directly.

## Temporarily modifying a parameter

**Direct writing modification**

Some parameters can be modified by writing to the corresponding file.

Example with `ip_forward`:

```bash
cat /proc/sys/net/ipv4/ip_forward
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
cat /proc/sys/net/ipv4/ip_forward
```

Here we modify the active kernel state.

This modification is temporary: it is lost on reboot unless also configured persistently.

**Modification with `sysctl -w`**

The equivalent method using `sysctl` is:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Possible output:

```text
net.ipv4.ip_forward = 1
```

For `swappiness`:

```bash
sudo sysctl -w vm.swappiness=10
```

This modifies the active value.

**Why prefer `sysctl`?**

We can modify `/proc/sys` directly, but `sysctl` offers several advantages:

- standard syntax;

- clear output;

- better integration with configuration files;

- administrator habits;

- reduced risk of writing to the wrong file;

- ability to load a full configuration.

We therefore often use `sysctl` in system administration.

## Making a configuration persistent

**The problem with temporary modifications**

If we do:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

the modification is active immediately.

But after reboot, it may disappear.

To make a configuration persistent, we must write it to a configuration file.

**`/etc/sysctl.conf`**

Historically, we can use:

```bash
/etc/sysctl.conf
```

Example:

```conf
net.ipv4.ip_forward = 1
vm.swappiness = 10
```

Then we apply:

```bash
sudo sysctl -p
```

This command loads `/etc/sysctl.conf` by default.


**`/etc/sysctl.d/*.conf`**

On modern distributions, we often use:

```bash
/etc/sysctl.d/
```

Example:

```bash
sudo nano /etc/sysctl.d/99-custom.conf
```

Content:

```conf
net.ipv4.ip_forward = 1
vm.swappiness = 10
```

Then:

```bash
sudo sysctl --system
```

This command loads configurations from multiple locations, including `/etc/sysctl.d`.

We often prefer to create a dedicated file rather than directly modifying `/etc/sysctl.conf`, as it is cleaner and more maintainable.

**Check the actual applied value**

After configuration, we always verify:

```bash
sysctl net.ipv4.ip_forward
sysctl vm.swappiness
```

or:

```bash
cat /proc/sys/net/ipv4/ip_forward
cat /proc/sys/vm/swappiness
```

We do not assume the configuration is applied: we verify it.

## Domain `kernel`

**Overview**

The directory:

```bash
/proc/sys/kernel
```

contains general kernel parameters.

We can list:

```bash
ls /proc/sys/kernel | head
```

Examples of parameters:

```text
hostname
domainname
pid_max
threads-max
panic
randomize_va_space
dmesg_restrict
kptr_restrict
```

**`kernel.hostname`**

We read:

```bash
cat /proc/sys/kernel/hostname
```

or:

```bash
sysctl kernel.hostname
```

We can temporarily modify the active hostname:

```bash
echo "machine-test" | sudo tee /proc/sys/kernel/hostname
```

or:

```bash
sudo sysctl -w kernel.hostname=machine-test
```

In practice, to permanently change the hostname, we typically use the distribution's tools, for example:

```bash
sudo hostnamectl set-hostname machine-test
```

**`kernel.pid_max`**

We read:

```bash
cat /proc/sys/kernel/pid_max
```

This parameter indicates the maximum PID value that can be assigned.

Example:

```text
4194304
```

The kernel assigns PIDs up to this limit, then reuses available values.

We do not modify this parameter without a specific reason.

**`kernel.threads-max`**

We read:

```bash
cat /proc/sys/kernel/threads-max
```

This parameter limits the total number of threads the system can create.

It is related to memory capacity and kernel constraints.

We connect it with:

```bash
cat /proc/<PID>/status | grep Threads
```

and with user process limits.

**`kernel.randomize_va_space`**

We read:

```bash
cat /proc/sys/kernel/randomize_va_space
```

This parameter concerns ASLR, Address Space Layout Randomization.

Common values:

|Value|Approximate meaning|
|---|---|
|`0`|disabling|
|`1`|partial randomization|
|`2`|more complete randomization|

ASLR is a security measure that makes it harder to exploit certain memory vulnerabilities.

We do not disable this parameter in production.

**`kernel.dmesg_restrict` and `kernel.kptr_restrict`**

These parameters concern the exposure of sensitive information.

```bash
cat /proc/sys/kernel/dmesg_restrict
cat /proc/sys/kernel/kptr_restrict
```

They can limit:

- access to kernel logs;
- exposure of kernel addresses;
- certain information useful to an attacker.

We also discuss them in the security chapter.

## Domain `vm`

**Overview**

The directory:

```bash
/proc/sys/vm
```

contains parameters related to virtual memory.

We can list:

```bash
ls /proc/sys/vm | head
```

Examples:

```text
swappiness
dirty_ratio
dirty_background_ratio
overcommit_memory
overcommit_ratio
drop_caches
max_map_count
```

These parameters can have a significant impact on performance.

**`vm.swappiness`**

We have already seen:

```bash
cat /proc/sys/vm/swappiness
```

The value indicates the kernel's tendency to move memory pages to swap.

Examples of temporary modifications:

```bash
sudo sysctl -w vm.swappiness=10
```

or:

```bash
echo 10 | sudo tee /proc/sys/vm/swappiness
```

We must avoid universal recipes like "always set to 1" or "always set to 10."

The optimal value depends on:

- the type of workload;
- the amount of RAM;
- the presence of swap;
- the type of storage;
- latency requirements;
- application behavior.

**`vm.dirty_ratio` and `vm.dirty_background_ratio`**

These parameters control the behavior of modified memory pages not yet written to disk.

We read:

```bash
cat /proc/sys/vm/dirty_ratio
cat /proc/sys/vm/dirty_background_ratio
```

General idea:

- `dirty_background_ratio`: threshold at which the kernel begins writing in the background;
- `dirty_ratio`: higher threshold at which processes may be slowed to force writing.

These parameters can influence disk write performance.

We modify them cautiously, especially on database or storage servers.

**`vm.overcommit_memory`**

We read:

```bash
cat /proc/sys/vm/overcommit_memory
```

This parameter controls the virtual memory allocation strategy.

Common values:

| Value | Behavior |
|---|---|
| `0` | kernel heuristic |
| `1` | overcommit always allowed |
| `2` | strict overcommit based on calculated limit |

This parameter is important for memory-sensitive applications, such as databases, scientific computing, or embedded systems.

**`vm.max_map_count`**

We read:

```bash
cat /proc/sys/vm/max_map_count
```

This parameter limits the number of memory mappings a process can have.

It is well known in the Elasticsearch, OpenSearch, and some database worlds, as these systems may require a high value.

Temporary modification:

```bash
sudo sysctl -w vm.max_map_count=262144
```

Persistent configuration:

```conf
vm.max_map_count = 262144
```

in a file in `/etc/sysctl.d/`.

**`vm.drop_caches`**

The file:

```bash
/proc/sys/vm/drop_caches
```

allows us to request the kernel to free certain caches.

Common example:

```bash
sync
echo 3 | sudo tee /proc/sys/vm/drop_caches
```

We must be very cautious with this parameter.

It does not serve to "fix" memory in normal usage. Linux uses the cache to improve performance. Clearing caches can actually slow down the system.

We only use it in specific test or diagnostic contexts.

## Domain `net`

**Overview**

The directory:

```bash
/proc/sys/net
```

contains network stack parameters.

We can explore:

```bash
ls /proc/sys/net
```

Possible output:

```text
core
ipv4
ipv6
netfilter
unix
```

Network parameters are numerous and sensitive.

**`net.ipv4.ip_forward`**

We read:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

Temporary modification:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persistent configuration:

```conf
net.ipv4.ip_forward = 1
```

This parameter is required if the machine must route IPv4 packets between interfaces.

Examples:

- Linux gateway;
- router;
- VPN server;
- NAT;
- certain Docker or Kubernetes configurations.

**ICMP Parameters**

Example:

```bash
cat /proc/sys/net/ipv4/icmp_echo_ignore_all
```

If we set:

```bash
sudo sysctl -w net.ipv4.icmp_echo_ignore_all=1
```

the machine ignores ICMP echo ping requests.

We do not do this without reason, as `ping` is useful for diagnostics.

**TCP Parameters**

We find many TCP parameters:

```bash
ls /proc/sys/net/ipv4/tcp_*
```

Examples:

```text
tcp_fin_timeout
tcp_keepalive_time
tcp_syncookies
tcp_max_syn_backlog
```

These parameters can influence:

- resistance to certain attacks;
- connection management;
- timeouts;
- network performance;
- server behavior under heavy load.

We do not modify these parameters with copied recipes without analysis.

**`net.ipv4.tcp_syncookies`**

We read:

```bash
cat /proc/sys/net/ipv4/tcp_syncookies
```

SYN cookies are a protection against certain SYN flood attacks.

Common values:

```text
0
1
```

We generally keep this protection enabled unless in very specific cases.

**IPv6**

IPv6 parameters are located in:

```bash
/proc/sys/net/ipv6
```

Example:

```bash
cat /proc/sys/net/ipv6/conf/all/disable_ipv6
```

We can also see interface-specific parameters:

```bash
ls /proc/sys/net/ipv6/conf
```

Possible output:

```text
all
default
eth0
lo
```

This means some options can be global or specific to an interface.

## Domain `fs`

**Overview**

The directory:

```bash
/proc/sys/fs
```

contains parameters related to files, inodes, file descriptors, mounts, and certain filesystem behaviors.

We can list:

```bash
ls /proc/sys/fs | head
```

Examples:

```text
file-max
file-nr
inode-nr
inotify
protected_hardlinks
protected_symlinks
```

**`fs.file-max`**

We read:

```bash
cat /proc/sys/fs/file-max
```

This parameter indicates the global limit on the number of open files at the system level.

We distinguish it from:

```bash
cat /proc/<PID>/limits
```

which gives the limits for a specific process.

**`fs.file-nr`**

We read:

```bash
cat /proc/sys/fs/file-nr
```

Possible output:

```text
12032   0   9223372036854775807
```

This file provides information about file handles at the system level.

We use it to detect global pressure on open files.

**Inotify**

Inotify parameters are located in:

```bash
/proc/sys/fs/inotify
```

Examples:

```bash
cat /proc/sys/fs/inotify/max_user_watches
cat /proc/sys/fs/inotify/max_user_instances
cat /proc/sys/fs/inotify/max_queued_events
```

These parameters are important for:

- IDEs;
- development tools;
- JavaScript watchers;
- Docker bind mounts;
- file synchronization;
- tools like `webpack`, `vite`, `watchexec`.

If a tool says:

```text
ENOSPC: System limit for number of file watchers reached
```

we often need to check:

```bash
cat /proc/sys/fs/inotify/max_user_watches
```

Temporary modification:

```bash
sudo sysctl -w fs.inotify.max_user_watches=524288
```

Persistent configuration:

```conf
fs.inotify.max_user_watches = 524288
```


**`protected_symlinks` and `protected_hardlinks`**

We read:

```bash
cat /proc/sys/fs/protected_symlinks
cat /proc/sys/fs/protected_hardlinks
```

These parameters enhance security against certain attacks using symbolic links or hard links, particularly in shared directories like `/tmp`.

We generally leave them enabled.

## Domain `user`

**Overview**

The directory:

```bash
/proc/sys/user
```

contains user namespace and resource limits.

We can list:

```bash
ls /proc/sys/user
```

Possible examples:

```text
max_user_namespaces
max_pid_namespaces
max_net_namespaces
max_mnt_namespaces
```

These parameters are important for containers and isolation mechanisms.

**`user.max_user_namespaces`**

We read:

```bash
cat /proc/sys/user/max_user_namespaces
```

This parameter limits the number of user namespaces.

It can affect:

- Docker rootless;
- Podman;
- certain sandboxes;
- isolation tools;
- browsers;
- build environments.

A value that is too low may prevent some tools from working.

A value that is too permissive may increase the attack surface if the system is not properly hardened.

## Domain `debug`

**Overview**

The directory:

```bash
/proc/sys/debug
```

exposes certain debug parameters depending on the kernel and configuration.

Not all systems have the same entries.

We explore it with:

```bash
ls /proc/sys/debug
```

We generally do not modify these parameters in an introductory course without a specific objective.

## Permissions and common errors

**Permission denied**

If we try to modify a parameter without privileges:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

we may get:

```text
Permission denied
```

Even with `sudo`, this form may fail:

```bash
sudo echo 1 > /proc/sys/net/ipv4/ip_forward
```

Why? Because the redirection `>` is performed by the current shell, before or outside the intended effect of `sudo`.

**Using `tee`**

The correct form is:

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

Here, `tee` runs with administrative rights and writes to the file.

We can hide the output if necessary:

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward > /dev/null
```

**Using `sysctl -w`**

The recommended form is often:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

It avoids the shell redirection trap.

**Read-only file**

Some parameters are not modifiable.

We may see read-only permissions:

```bash
ls -l /proc/sys/kernel/ostype
```

If we try to write to it, the kernel refuses.

This is not a system error: not all exposed parameters are configurable.

## Practical case 1: Temporarily enable IPv4 routing

**Situation**

We want to temporarily turn a Linux machine into an IPv4 router between two interfaces.

First, we check:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

If the value is:

```text
0
```

the forwarding is disabled.

**Temporary activation**

We enable:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

or:

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

We verify:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

**Persistence**

We create:

```bash
sudo nano /etc/sysctl.d/99-routing.conf
```

Content:

```conf
net.ipv4.ip_forward = 1
```

Then:

```bash
sudo sysctl --system
```

We verify:

```bash
sysctl net.ipv4.ip_forward
```

**Note: Enabling `ip_forward` is not sufficient**

Enabling `ip_forward` is not always sufficient.

To actually perform routing or NAT, we must also configure:

- routes;
- firewall;
- optionally NAT with `nftables` or `iptables`;
- filtering rules;
- network interfaces.

We therefore note:

```text
ip_forward autorise le noyau à router.
Il ne configure pas automatiquement toute la politique réseau.
```

## Practical case 2: Fix an inotify limit

**Situation**

We run a development tool, for example a Vite server, Webpack, an IDE, or a watcher, and we get an error:

```text
ENOSPC: System limit for number of file watchers reached
```

We suspect an inotify limit.

**Read current value**

We read:

```bash
cat /proc/sys/fs/inotify/max_user_watches
```

or:

```bash
sysctl fs.inotify.max_user_watches
```

Example:

```text
fs.inotify.max_user_watches = 8192
```

This value may be too low for large projects.

**Temporary modification**

We can test:

```bash
sudo sysctl -w fs.inotify.max_user_watches=524288
```

Then we restart the relevant tool.

**Persistent configuration**

We create:

```bash
sudo nano /etc/sysctl.d/99-inotify.conf
```

Content:

```conf
fs.inotify.max_user_watches = 524288
```

Then:

```bash
sudo sysctl --system
```

We verify:

```bash
sysctl fs.inotify.max_user_watches
```

## Practical case 3: Observe without breaking memory

**Common bad practice**

We sometimes see this command proposed:

```bash
sync
echo 3 | sudo tee /proc/sys/vm/drop_caches
```

It forces the kernel to free certain caches.

The issue is that many users misinterpret the Linux cache.

They see a high "used" memory and think they need to "clean" the RAM.

In reality, the cache is useful: it speeds up disk access and can be freed if an application needs memory.

**Good reading**

We focus on:

```bash
free -h
grep -E '^(MemTotal|MemFree|MemAvailable|Buffers|Cached):' /proc/meminfo
```

We prefer `MemAvailable` to understand the actual available memory.

We do not clear caches to "improve" the system.

**When to use `drop_caches`?**

We can use it in benchmarking or controlled testing contexts, for example to measure disk reads without the cache effect.

But we do not use it as a routine administration task.

## Best practices

**Read before modifying**

Before any modification, we read the current value:

```bash
sysctl vm.swappiness
```

or:

```bash
cat /proc/sys/vm/swappiness
```

We keep a record of the initial value.

**Temporarily modify before making it persistent**

We first test temporarily:

```bash
sudo sysctl -w parametre=valeur
```

Then we observe the effects.

If the behavior is correct, we make the configuration persistent in `/etc/sysctl.d`.

**Document the reason**

In a configuration file, we add a comment.

Example:

```conf
## Augmente la limite inotify pour les projets de développement avec beaucoup de fichiers.
fs.inotify.max_user_watches = 524288
```

A future administrator must understand why the value was changed.

**Avoid universal recipes**

We avoid:

```text
Mets swappiness à 1, c’est toujours mieux.
Désactive IPv6, ça règle tout.
Vide les caches, Linux ira plus vite.
Augmente tous les buffers TCP au maximum.
```

These recipes can degrade the system.

We modify a parameter because we have:

- an identified problem;

- a hypothesis;

- a measurement before;

- a test;

- a measurement after;

- documentation.

# Chapter 8 — Security, permissions, and isolation

## Why `/proc` raises security concerns

**A very informative interface**

`/proc` is valuable because it makes many internal system details visible.

We can find:

```text
processus actifs
lignes de commande
variables d’environnement
fichiers ouverts
sockets réseau
mappings mémoire
paramètres noyau
statistiques système
informations CPU
informations mémoire
```

This visibility is very useful for system administration.

But from a security perspective, information useful to an administrator can also be useful to an attacker.

**The enumeration problem**

On a poorly protected system, a local user can sometimes observe:

```bash
ps aux
ls /proc
cat /proc/<PID>/cmdline
tr '\0' '\n' < /proc/<PID>/environ
ls -l /proc/<PID>/fd
```

This can allow them to discover:

- which services are running;

- which users are connected;

- which applications are launched;

- which files are open;

- which ports or sockets are used;

- which application paths are present;

- sometimes poorly protected secrets.

We therefore understand that `/proc` can facilitate local reconnaissance.

## Sensitive information exposed by `/proc`

**Command line: `cmdline`**

The file:

```bash
/proc/<PID>/cmdline
```

exposes the command line used to launch a process.

We display it in a readable format with:

```bash
tr '\0' ' ' < /proc/<PID>/cmdline
echo
```

The problem arises when secrets are passed as arguments.

Examples of bad practices:

```bash
mysql -u admin -pMonMotDePasse
curl -H "Authorization: Bearer TOKEN_SECRET" https://api.example.org
python app.py --password secret
backup --s3-secret-key ABCDEF
```

This information may be visible in `/proc/<PID>/cmdline` and in tools such as `ps`.

We note:

```text
Nous ne passons pas de secrets en arguments de ligne de commande.
```

**Environment variables: `environ`**

The file:

```bash
/proc/<PID>/environ
```

contains the process's environment variables.

We read them with:

```bash
tr '\0' '\n' < /proc/<PID>/environ
```

Environment variables can contain:

```text
DATABASE_URL
POSTGRES_PASSWORD
MYSQL_PASSWORD
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
GITHUB_TOKEN
JWT_SECRET
API_KEY
```

They are convenient, but they are not automatically secret.

If permissions allow reading, another user or a compromised process can retrieve these values.

We note:

```text
Les variables d’environnement sont une convention pratique de configuration.
Elles ne remplacent pas un vrai mécanisme de gestion de secrets.
```

**Open files: `fd`**

The directory:

```bash
/proc/<PID>/fd
```

exposes open file descriptors.

It can reveal:

- configuration files;

- temporary files;

- logs;

- sockets;

- SQLite databases;

- deleted but still open files;

- working directories;

- internal application paths.

Example:

```bash
ls -l /proc/<PID>/fd
```

Possible output:

```text
0 -> /dev/null
1 -> /var/log/app/access.log
2 -> /var/log/app/error.log
3 -> /etc/app/secret.conf
4 -> socket:[123456]
5 -> /tmp/session-data
```

This can provide a lot of information about a service's architecture.

**Memory mapping: `maps`**

The file:

```bash
/proc/<PID>/maps
```

exposes the memory mappings of the process.

It can reveal:

- loaded libraries;
- exact paths of binaries;
- library versions;
- presence of native modules;
- mapped files;
- deleted executables still loaded;
- general structure of the memory space.

Example:

```bash
cat /proc/<PID>/maps | head
```

From an attacker's perspective, this information can help understand the execution environment.

Modern protections, such as ASLR, limit direct exploitation, but the exposure of memory information remains sensitive.

**Raw memory: `mem`**

The file:

```bash
/proc/<PID>/mem
```

represents the virtual memory of the process.

Access to it is heavily restricted.

Reading or modifying this file can allow:

- extracting secrets from memory;
- observing application data;
- modifying the behavior of a process;
- bypassing certain protections if permissions are insufficient.

We do not use it in regular operations.

We retain:

```text
/proc/<PID>/mem est extrêmement sensible.
Son accès doit être strictement contrôlé.
```

**The `cwd`, `exe`, and `root` links**

The following links can also expose information:

```bash
/proc/<PID>/cwd
/proc/<PID>/exe
/proc/<PID>/root
```

They allow us to determine:

- where the process is working;
- which binary it executes;
- which filesystem root it sees;
- whether it runs in a container or chroot;
- whether it uses a deleted executable.

Example:

```bash
ls -l /proc/<PID>/exe
```

Possible output:

```text
/proc/1234/exe -> /opt/app/releases/2026-05-01/app-server
```

This type of information can reveal deployment strategies or internal paths.

## Permissions in `/proc`

**Viewing permissions**

We can display the permissions of a process:

```bash
ls -ld /proc/<PID>
ls -l /proc/<PID> | head
```

Some entries are readable by everyone, others only by the process owner or by `root`.

Example:

```bash
ls -l /proc/$$/environ
```

We observe standard Unix permissions:

```text
-r-------- 1 user user 0 mai 19 10:00 environ
```

The file appears to have a size of `0`, but it can produce content when read.

**The role of UID**

Access rules depend on:

- the real user of the process;
- the user reading;
- the file permissions;
- Linux capabilities;
- mount options for `/proc`;
- security mechanisms like Yama, AppArmor, or SELinux.

A user can generally read their own process information more easily than that of another user's processes.

**Testing with two users**

On a test machine, we can create two users:

```bash
sudo adduser alice
sudo adduser bob
```

We launch a process under `alice`:

```bash
sudo -u alice sleep 1000 &
pid=$!
```

Then we try to read from another user:

```bash
sudo -u bob cat /proc/$pid/status
sudo -u bob tr '\0' '\n' < /proc/$pid/environ
sudo -u bob ls -l /proc/$pid/fd
```

We observe what is allowed or denied.

This exercise shows that `/proc` applies restrictions, but the exact level depends on system configuration.

## The `ptrace` mechanism and Yama

**Why discuss `ptrace`?**

Under Linux, some accesses to `/proc/<PID>` are related to tracing and debugging rules.

The `ptrace` mechanism allows a process to observe or control another, for example, by a debugger like `gdb`.

Some `/proc` restrictions follow a similar logic: if a process does not have the right to trace another, it may not have the right to read certain sensitive information.

**The `ptrace_scope` parameter**

On some distributions, the Yama security module exposes:

```bash
cat /proc/sys/kernel/yama/ptrace_scope
```

Common values:

|Value|General effect|
|--:|---|
|`0`|classic more permissive behavior|
|`1`|additional restrictions, often parent-child|
|`2`|only a privileged process can trace|
|`3`|tracing strictly disabled until reboot|

The exact value available depends on kernel configuration.

**Effect on debugging**

If `ptrace_scope` is restrictive, a user may encounter difficulties attaching `gdb` to a process that does not directly descend from their shell.

Example:

```bash
gdb -p <PID>
```

may fail with a permission error.

We therefore understand that the protections around `/proc` and debugging are related.

## Mount option `hidepid`

**The problem on multi-user servers**

On a shared server, we sometimes want to prevent a user from seeing the processes of other users.

Without any specific restrictions, a user can often list PIDs:

```bash
ls /proc | grep -E '^[0-9]+$'
```

and view some information via:

```bash
ps aux
```

This can reveal:

- usernames;
- launched commands;
- personal services;
- scripts;
- working paths;
- command-line arguments.

The `hidepid` mount option helps reduce this visibility.

**Values of `hidepid`**

`hidepid` is a mount option for `procfs`.

The standard values are:

| Value | Effect |
|------:|--------|
| `hidepid=0` | default behavior, wide visibility |
| `hidepid=1` | users see PIDs but not sensitive details of other users' processes |
| `hidepid=2` | other users' processes are hidden |
| `hidepid=invisible` | equivalent or modern form to hide more, depending on systems |
| `hidepid=ptraceable` | visibility aligned with traceable processes, according to kernel |

In a general course, we mainly focus on `0`, `1`, and `2`.

**Check current mount options**

We check the mount options for `/proc`:

```bash
findmnt /proc
```

or:

```bash
mount | grep ' /proc '
```

Possible output:

```text
proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
```

If `hidepid` is active, we can see:

```text
hidepid=2
```

in the options.

**Mount `/proc` with `hidepid`**

On a test machine, we can remount `/proc` with:

```bash
sudo mount -o remount,hidepid=2 /proc
```

Then we test with a non-privileged user:

```bash
ls /proc
ps aux
```

We observe that other users' processes become less visible.

To revert to the default behavior:

```bash
sudo mount -o remount,hidepid=0 /proc
```

We do this only in a test environment or with a good understanding of the effects.

**Persistent configuration**

A persistent configuration can be done via `/etc/fstab`.

Example:

```fstab
proc /proc proc defaults,nosuid,nodev,noexec,hidepid=2 0 0
```

Depending on the distribution, systemd or other mechanisms may influence the mounting of `/proc`.

We therefore need to test and verify after reboot:

```bash
findmnt /proc
```

**Authorized group**

In some environments, we want to hide processes from regular users but maintain visibility for an administrator group.

Mount options can allow specifying an authorized group, for example with `gid`.

The principle is:

```text
les utilisateurs ordinaires voient moins d’informations ;
les membres d’un groupe dédié gardent une visibilité d’administration.
```

The exact configuration depends on the distribution and kernel version.

## `/proc` in containers

**Why containers change the view of `/proc`**

A container uses Linux kernel isolation mechanisms, particularly namespaces.

A process inside a container may see:

- a different process list;
- a different network stack;
- different mounts;
- a different root;
- different cgroup limits.

This means that `/proc` viewed from a container is not necessarily the same as `/proc` viewed from the host.

**PID namespace**

The PID namespace controls the view of processes.

In a container, the main process may have PID `1` inside the container but a different PID on the host.

Inside the container:

```bash
cat /proc/1/comm
```

may display:

```text
node
```

or:

```text
python
```

or:

```text
bash
```

On the host, the same process may have PID `24531`.

We note:

```text
Le PID dépend du namespace depuis lequel nous observons.
```

**Network namespace**

As seen in Chapter 7:

```bash
/proc/net
```

depends on the network namespace.

Inside a container, we can see:

```bash
cat /proc/net/dev
```

and obtain only:

```text
lo
eth0
```

while the host has:

```text
lo
eno1
docker0
br-...
veth...
wg0
```

The container's network view is isolated.

**Mount namespace**

The mount namespace controls the visible mount points.

Inside a container:

```bash
cat /proc/mounts
```

may show a different tree than the host.

The link:

```bash
/proc/<PID>/root
```

is particularly interesting.

From the host, if we look at a container process:

```bash
sudo ls -l /proc/<PID>/root
```

we can access the root view seen by that process.

This is powerful for diagnostics, but sensitive from a security perspective.

## Risks of Privileged Containers

**The Danger of an Overly Permissive `/proc`**

Mounting `/proc` too permissively in a container can expose host information or allow dangerous actions.

A privileged container may have extended capabilities.

If we combine:

```text
conteneur privilégié
montage sensible de /proc
accès à /sys
accès à /dev
capabilities élevées
```

we significantly reduce isolation.

**Example of a Bad Practice**

A dangerous mount might look like:

```bash
docker run --privileged -v /proc:/host/proc image
```

The container can then observe host information via `/host/proc`.

Depending on other granted permissions, this can become very risky.

We avoid this type of mount except in exceptional cases and in a controlled environment.

**Kernel Parameters from a Container**

Some files in `/proc/sys` may be visible in a container.

However, the kernel is shared between the host and containers.

Modifying a kernel parameter from a container can therefore affect the host or other containers, depending on the parameter and namespace.

This is why container runtimes generally limit write access.

We retain:

```text
Un conteneur partage le noyau avec l’hôte.
Les paramètres noyau ne sont pas des paramètres privés applicatifs ordinaires.
```

## `/proc/sys` and Security

**Hardening Parameters**

Some `/proc/sys` parameters have a security role.

Examples:

```bash
cat /proc/sys/kernel/randomize_va_space
cat /proc/sys/kernel/dmesg_restrict
cat /proc/sys/kernel/kptr_restrict
cat /proc/sys/fs/protected_symlinks
cat /proc/sys/fs/protected_hardlinks
```

They influence:

- memory randomization;

- access to kernel logs;

- exposure of kernel pointers;

- protection against certain symlink attacks;

- protection against certain abusive hard links.

**ASLR: `randomize_va_space`**

We read:

```bash
cat /proc/sys/kernel/randomize_va_space
```

Common values:

```text
0 : désactivé
1 : randomisation partielle
2 : randomisation plus complète
```

In production, we generally keep ASLR enabled.

Disabling ASLR facilitates certain low-level tests but weakens security.

**Restriction of `dmesg`**

We read:

```bash
cat /proc/sys/kernel/dmesg_restrict
```

If the value is `1`, non-privileged access to `dmesg` is restricted.

This limits the exposure of kernel information that could help an attacker.

**Restriction of Kernel Pointers**

We read:

```bash
cat /proc/sys/kernel/kptr_restrict
```

This parameter limits the exposure of kernel addresses in certain interfaces.

This is important because kernel addresses can facilitate attacks exploiting low-level vulnerabilities.

## Secrets and Application Best Practices

**Do Not Store Secrets in Arguments**

We avoid:

```bash
app --password secret
app --token abcdef
curl -H "Authorization: Bearer secret" ...
```

We prefer:

- secret manager;

- configuration file with strict permissions;

- local agent;

- secure socket;

- orchestrator-controlled injection;

- environment variable only if the risk is understood and accepted.

**Environment Variables: Convenient but Exposed**

Environment variables are widely used in Docker, Kubernetes, systemd, and cloud-native applications.

But they can be visible:

- in `/proc/<PID>/environ`;

- in certain dumps;

- in debug interfaces;

- in logs if the application displays them;

- in configuration errors.

We should not assume that an environment variable is inherently protected.

**Secret Files**

A secret file may be preferable if:

- permissions are strict;

- the owner is correct;

- the file is not logged;

- the file is not included in a Docker image;

- the file is not committed to Git;

- the secret can be temporarily mounted by the orchestrator.

Example permissions:

```bash
chmod 600 /etc/app/secret.conf
chown appuser:appuser /etc/app/secret.conf
```

But even then, if the process opens this file, it may appear in:

```bash
/proc/<PID>/fd
```

We do not eliminate the risk, we reduce and control it.

## Multi-User Servers

**Specific Risks**

On a server used by multiple people, `/proc` can expose information between users.

Examples:

- a student sees another student's processes;

- a user sees a command containing a token;

- a user identifies a vulnerable service;

- a user observes another user's workflows;

- a user detects open local ports.

These risks are significant on:

- university servers;

- shared computing machines;

- training servers;

- SSH bastions;

- shared platforms.

**Possible Measures**

We can strengthen:

```text
hidepid=2
Yama ptrace_scope
permissions strictes
pas de secrets en arguments
limites systemd
isolation par conteneur ou VM
journalisation contrôlée
groupes d’administration dédiés
```

No single measure is sufficient.

We build a layered defense.

## Quick Security Audit Around `/proc`

**Check Mount Options**

```bash
findmnt /proc
```

We are particularly looking for:

```text
hidepid
nosuid
nodev
noexec
```

Common options:

```text
rw,nosuid,nodev,noexec,relatime
```

**Check Sensitive Parameters**

```bash
sysctl kernel.randomize_va_space
sysctl kernel.dmesg_restrict
sysctl kernel.kptr_restrict
sysctl fs.protected_symlinks
sysctl fs.protected_hardlinks
```

We are looking for values consistent with a hardened system.

**Search for Secrets in Arguments**

In a test or authorized audit environment:

```bash
ps aux | grep -Ei 'password|passwd|token|secret|key'
```

We can also inspect `/proc/<PID>/cmdline`.

The goal is to detect bad practices.

**Search for Sensitive Environments**

With necessary permissions and in an authorized context:

```bash
sudo sh -c '
for env in /proc/[0-9]*/environ; do
    pid=$(echo "$env" | cut -d/ -f3)
    tr "\0" "\n" < "$env" 2>/dev/null |
    grep -Ei "password|passwd|token|secret|key" |
    sed "s/^/PID=$pid /"
done
'
```

We do not run this type of command without explicit authorization, as it may expose secrets.

## Practical Case: Hardening a Shared Server

**Situation**

We manage a Linux server used by multiple developers.

Each user can connect via SSH.

We want to prevent a user from easily observing other users' processes and arguments.

**Initial Diagnosis**

We check:

```bash
findmnt /proc
```

Then, from a non-privileged user:

```bash
ps aux | head
ls /proc | grep -E '^[0-9]+$' | head
```

We observe the current visibility.

**Main Measure: `hidepid=2`**

We temporarily test:

```bash
sudo mount -o remount,hidepid=2 /proc
```

Then we verify with a non-privileged user:

```bash
ps aux
ls /proc
```

We observe that other users' processes are hidden or less visible.

**Persistence**

We configure `/etc/fstab` carefully.

Example:

```fstab
proc /proc proc defaults,nosuid,nodev,noexec,hidepid=2 0 0
```

Then we test after reboot or via a controlled remount.

We verify:

```bash
findmnt /proc
```

**Additional Measures**

We also check:

```bash
sysctl kernel.yama.ptrace_scope
sysctl kernel.dmesg_restrict
sysctl kernel.kptr_restrict
```

We educate users:

```text
pas de mots de passe en ligne de commande ;
pas de tokens dans les scripts visibles ;
pas de secrets dans les logs ;
permissions strictes sur les fichiers de configuration.
```

## Practical Case: Analyzing a Container

**Situation**

We are inside a container and want to understand what `/proc` represents.

We run:

```bash
cat /proc/1/comm
ls /proc | grep -E '^[0-9]+$' | wc -l
cat /proc/net/dev
cat /proc/self/mounts | head
cat /proc/1/cgroup
```

We observe:

- the container's PID 1;

- the number of visible processes;

- the network interfaces seen;

- the mounts visible;

- the cgroups.

**Comparison with Host**

From the host, we compare:

```bash
ps aux
ip addr
findmnt
```

We notice the views differ.

We retain:

```text
/proc n’est pas une vérité absolue indépendante du contexte.
C’est une vue dépendante des namespaces et des montages.
```

**Check Sensitive Mounts**

In a container, we inspect:

```bash
mount | grep proc
findmnt /proc
```

We check whether `/proc` is mounted normally, read-only, or with specific restrictions.

Depending on the runtime, certain parts of `/proc` may be hidden or made unmodifiable.

## Security Best Practices

**For Developers**

We apply the following rules:

```text
ne pas passer de secrets en arguments ;
éviter d’imprimer l’environnement dans les logs ;
ne pas stocker de secrets dans des fichiers lisibles par tous ;
limiter les permissions des fichiers de configuration ;
prévoir la rotation des secrets ;
utiliser un gestionnaire de secrets quand c’est possible.
```

**For System Administrators**

We verify:

```text
options de montage de /proc ;
paramètres sysctl de sécurité ;
permissions des services ;
limites systemd ;
séparation des utilisateurs ;
journalisation ;
durcissement SSH ;
conteneurs non privilégiés ;
absence de montages dangereux.
```

**For Containerized Environments**

We avoid:

```text
--privileged sans nécessité ;
montage de /proc de l’hôte ;
montage de /sys de l’hôte ;
accès large à /dev ;
capabilities inutiles ;
secrets en variables d’environnement si l’exposition est inacceptable.
```

We prefer:

```text
capabilities minimales ;
root filesystem en lecture seule si possible ;
utilisateur non-root ;
seccomp ;
AppArmor ou SELinux ;
secrets gérés par l’orchestrateur ;
politiques réseau ;
limites cgroups.
```

## Pitfalls and Limitations

**Hiding `/proc` Is Not Enough**

`hidepid` reduces visibility but does not replace:

- proper permission management;

- correct user separation;

- a secrets policy;

- system hardening;

- monitoring;

- security updates.

It is just one layer among others.

**Over-restricting Can Break Tools**

Some restrictions may disrupt:

- monitoring tools;

- monitoring agents;

- debug tools;

- administration scripts;

- services that inspect processes.

Before hardening, we must test.


**Containers are not virtual machines**

A container shares the kernel with the host.

Even if `/proc` is isolated via namespaces, a misconfiguration can weaken the isolation.

We should not consider a privileged container as a strong security barrier.

**Secrets often end up in memory**

Even if we avoid command-line arguments and limit environment variables, a secret used by an application often ends up in memory.

Therefore, we must control:

- who can debug the process;
- who can read its memory dumps;
- who can access `/proc/<PID>/mem`;
- who can run diagnostic tools;
- how core dumps are managed.

# Chapter 9 — Modern Security, Containers, and Hardening

## Reduce procfs exposure

Procfs contains many useful pieces of information for a local attacker.

### Potentially sensitive information

Examples:

```text
cmdline
environ
maps
fd/
mountinfo
status
cgroup
ns/
```

These pieces of information can reveal:

- service names;
- paths;
- misplaced secrets;
- topology;
- enabled protections;
- libraries;
- open files.

### ptrace controls

Many sensitive entries use checks similar to `ptrace` permissions.

Mechanisms that may be involved include:

- UID/GID;
- dumpability;
- capabilities;
- Yama;
- LSM;
- user namespaces;
- `hidepid` options.

### Yama

Depending on the distribution:

```bash
sysctl kernel.yama.ptrace_scope
```

can restrict ptrace capabilities between processes.

We must understand the distribution's policy before modifying it.

---

## Particularly sensitive kernel information

### `/proc/kallsyms`

This interface exposes the kernel symbol table, subject to security restrictions.

Address display can be masked according to:

```bash
sysctl kernel.kptr_restrict
```

### `/proc/kcore`

`/proc/kcore` represents an ELF view of the kernel's virtual memory.

It is a highly sensitive interface, typically inaccessible to regular users.

We never copy it "just to look" on a production system.

### Principle

> The more an interface allows observing the internal state of the kernel, the more we must consider its reading as a privileged and potentially sensitive operation.

---

## Low-level interfaces: `mem` and `pagemap`

### `mem`

`/proc/<PID>/mem` provides access to a process's address space under strict controls.

This is not an ordinary observation interface.

For debugging:

- `gdb`;
- `ptrace`;
- `process_vm_readv()`;
- dedicated profiling tools

are generally better primitives.

### `pagemap`

```text
/proc/<PID>/pagemap
```

provides low-level information about virtual pages.

Access to certain information, such as PFN, has been intentionally restricted to limit hardware or side-channel attacks.

Therefore, we do not assume that a `pagemap` parser will work without privileges on all systems.

---

## What a container changes

A container does not get a "fake `/proc`" in a simple sense: its runtime organizes namespaces, mounts, and cgroups to present it with a coherent view.

### PID namespace

Within a container:

```bash
cat /proc/1/status
```

can describe PID 1 **of the container's namespace**, not PID 1 of the host.

The field:

```text
NSpid
```

can help link namespace levels.

### Network namespace

```text
/proc/net
```

reflects the network as seen from the reader's namespace.

### Mount namespace

```text
/proc/self/mountinfo
```

shows the mount topology as viewed by the process.

### Cgroups

The runtime can limit CPU/RAM/PIDs via cgroup v2, but limits are primarily observed under:

```text
/sys/fs/cgroup
```

### Why `/proc` is not sufficient to "detect a container"

There is no single reliable property stating:

```text
container=true
```

We must reason based on real needs:

- identifying our namespace;
- knowing cgroup limits;
- knowing which filesystem is mounted;
- knowing the orchestrator;
- understanding the security context.


## Harden a systemd service

Systemd exposes a higher-level abstraction of many kernel concepts.

Examples:

```bash
systemctl status ssh.service
systemctl show ssh.service
systemd-cgls
systemd-cgtop
```

Procfs remains useful for verifying low-level reality.

Example workflow:

```text
systemctl status
      ↓
PID principal
      ↓
/proc/<PID>/status
/proc/<PID>/fd
/proc/<PID>/maps
/proc/<PID>/cgroup
      ↓
/sys/fs/cgroup/...
```

See `[[Initialisation système et des services]]`.

---

# Chapter 10 — Parse and Diagnose Without Error

## How High-Level Tools Use `/proc`

### `ps`

`ps` reads multiple pieces of information per process and applies its own presentation logic.

We should not rebuild `ps` in shell for a production application if `procps-ng` already does the job.

### `top` / `htop`

These tools take successive snapshots to calculate rates.

### `free`

`free` interprets `/proc/meminfo` rather than naively displaying `MemFree`.

### `lsof`

`lsof` combines multiple sources and abstracts the complexity of `fd`, sockets, mappings, and permissions.

### `ss`

For sockets, `ss` is generally preferable to manually decoding `/proc/net/tcp`.

---

## Robust Parsing

### Accept Process Disappearance

Python:

```python
from pathlib import Path

pid = 1234
path = Path(f"/proc/{pid}/status")

try:
    text = path.read_text()
except FileNotFoundError:
    print("Le processus a disparu")
except PermissionError:
    print("Accès refusé")
else:
    print(text)
```

### Parse Key/Value Formats

For `status`:

```python
from pathlib import Path


def read_status(pid: int) -> dict[str, str]:
    values: dict[str, str] = {}
    for line in Path(f"/proc/{pid}/status").read_text().splitlines():
        if ":" not in line:
            continue
        key, value = line.split(":", 1)
        values[key] = value.strip()
    return values


status = read_status(1)
print(status.get("Name"))
print(status.get("NSpid"))
```

### NUL in `cmdline`

```python
from pathlib import Path

raw = Path("/proc/self/cmdline").read_bytes()
argv = [part.decode(errors="replace") for part in raw.split(b"\0") if part]
print(argv)
```

### Do Not Scrape Human Output When an API Exists

Bad:

```text
outil → texte coloré localisé → grep fragile
```

Better:

```text
API structurée / bibliothèque → données typées
```

Procfs is useful, but our code must explicitly document the format it depends on.

---

## Common Pitfalls

### Confusing RSS and Actual Usage

A shared library may be counted in the RSS of multiple processes.

Use PSS when proportional attribution is important.

### Summing RSS

```text
RSS(P1) + RSS(P2) + ...
```

often overestimates actual consumption due to shared pages.

### Using `MemFree`

`MemAvailable` is generally more relevant for understanding overall margin.

### Using `/proc/meminfo` as Container Limit

Inspect cgroup v2.

### Parsing `/proc/<PID>/stat` with Simple Split

The `comm` field makes this approach incorrect.

### Storing a PID Long-Term

A PID may be reused.

For sensitive applications, consider pidfd or validate process identity.

### Inferring a Stable State from Multiple Files

Successive reads do not constitute a transaction.

### Writing to `/proc/sys` Without Rollback

Always know the previous value and document the expected effect.

### Polling `smaps` Too Frequently

Precision comes at a cost.

### Confusing Namespace and Cgroup

Namespace: visibility/isolation of resources.

Cgroup: resource control/accounting.

---

## Diagnostic Method

We use a layered approach.

### Step 1 — Identify Context

```bash
uname -r
cat /proc/self/cgroup
ls -l /proc/self/ns
findmnt -T /proc
```

Questions:

- Host or container?
- Which PID namespace?
- Which cgroup?
- What procfs restrictions?

### Step 2 — Overall Health

```bash
cat /proc/loadavg
head /proc/meminfo
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

### Step 3 — Identify Process

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

Then:

```bash
cat /proc/$pid/status
cat /proc/$pid/io
ls -l /proc/$pid/fd
```

### Step 4 — Examine Resources

CPU:

```text
stat / sched / task / perf
```

Memory:

```text
status / smaps_rollup / cgroup memory.*
```

I/O:

```text
io / fd / PSI I/O / iostat
```

Network:

```text
ss / ip / namespace réseau
```

### Step 5 — Correlate with Events

```bash
journalctl
journalctl -k
```

Procfs provides a state; logs often provide the timeline.

---

## Case: Slow Service Without CPU Saturation

Symptom:

```text
latence élevée
CPU moyen faible
```

## Step 1 — Load

```bash
cat /proc/loadavg
```

Abnormally high load despite free CPU.

## Step 2 — PSI

```bash
cat /proc/pressure/io
```

We observe high I/O pressure.

## Step 3 — Process

```bash
pidstat -d 1
```

then:

```bash
cat /proc/$pid/io
ls -l /proc/$pid/fd
```

## Step 4 — Storage

```bash
iostat -xz 1
```

We confirm storage saturation.

## Conclusion

The problem was not "CPU" but time lost waiting for I/O.

PSI enabled quick identification of the contention type.

---

## Case: Container Killed for OOM Despite `MemAvailable`

In the container:

```bash
grep MemAvailable /proc/meminfo
```

appears to show several gigabytes available.

But:

```bash
cat /sys/fs/cgroup/memory.max
```

indicates:

```text
1073741824
```

or 1 GiB.

And:

```bash
cat /sys/fs/cgroup/memory.current
```

is close to this limit.

Conclusion:

> The limiting factor is the cgroup, not the overall memory visible via `meminfo`.

---

## Case: Disk full but no large files visible

```bash
df -h
```

Shows a full filesystem.

```bash
du -sh /*
```

Fails to find the space.

Search:

```bash
sudo lsof +L1
```

or:

```bash
sudo find /proc/[0-9]*/fd -lname '* (deleted)' -ls 2>/dev/null
```

We find an old deleted log file still open by a process.

Correct solution:

- Properly reopen the file for the service;
- Restart the service if necessary;
- Fix the log rotation.

We avoid arbitrarily truncating a FD without understanding the service.

---

## Case: Verify service hardening

Find the PID:

```bash
pid=$(systemctl show -p MainPID --value monservice.service)
```

Then:

```bash
grep -E '^(Uid|Gid|Cap|NoNewPrivs|Seccomp|Seccomp_filters):' "/proc/$pid/status"
```

Namespaces:

```bash
ls -l "/proc/$pid/ns"
```

Cgroup:

```bash
cat "/proc/$pid/cgroup"
```

Mounts:

```bash
head -n 20 "/proc/$pid/mountinfo"
```

We then compare with:

```bash
systemd-analyze security monservice.service
```

Procfs allows verifying the **actually applied state**, not just the declared configuration.

---

# Chapter 11 — Practical exercises and project


## Exercise 1 — Map procfs

Objective: Distinguish the main categories of entries.

```bash
findmnt -T /proc
ls /proc | head -50
ls -ld /proc/[0-9]* | head
```

To produce:

- Filesystem type;
- Mount options;
- Five global entries;
- Five entries per process;
- Difference with `/sys`.

---


## Exercise 2 — Analyze our own process

```bash
pid=$$
cat /proc/$pid/status
tr '\0' '\n' < /proc/$pid/cmdline
ls -l /proc/$pid/fd
cat /proc/$pid/limits
```

Questions:

1. What is the PPID?
2. How many threads?
3. What are the effective capabilities?
4. Is seccomp active?
5. What is the maximum number of FDs?

---


## Exercise 3 — PID namespaces

Using `unshare` in a lab environment:

```bash
sudo unshare --pid --fork --mount-proc bash
```

In the isolated shell:

```bash
echo $$
cat /proc/self/status | grep -E '^(Pid|NSpid):'
ps aux
```

Compare with the host.

See `[[Les namespaces Linux]]`.

---


## Exercise 4 — Detect a deleted open file

Create:

```bash
f=$(mktemp)
exec 9>"$f"
printf 'bonjour\n' >&9
rm "$f"
ls -l /proc/$$/fd/9
```

Observe `(deleted)`.

Close:

```bash
exec 9>&-
```

---


## Exercise 5 — RSS vs PSS

Choose a process:

```bash
pid=$$
grep -E '^(VmRSS|RssAnon|RssFile|RssShmem):' /proc/$pid/status
cat /proc/$pid/smaps_rollup
```

Compare:

- RSS;
- PSS;
- Private;
- Shared.

Explain why RSS and PSS differ.

---


## Exercise 6 — Measure CPU usage from `/proc/stat`

Write a script that:

1. Reads the first `cpu` line;
2. Waits one second;
3. Reads the line again;
4. Calculates the deltas;
5. Displays an estimate of the occupied percentage.

Compare with:

```bash
mpstat 1 2
```

---


## Exercise 7 — PSI

Create a controlled CPU load in a test environment:

```bash
stress-ng --cpu "$(nproc)" --timeout 20s
```

Observe:

```bash
watch -n 0.5 cat /proc/pressure/cpu
```

Then compare with:

```bash
uptime
mpstat 1
```

Questions:

- What does `avg10` measure?
- Difference between CPU usage and CPU pressure?

---


## Exercise 8 — Temporary vs persistent sysctl

Only in a lab VM:

```bash
sysctl vm.swappiness
```

Identify:

```text
/proc/sys/vm/swappiness
```

Then create a sample configuration file without necessarily applying it:

```ini
# /etc/sysctl.d/99-lab.conf
vm.swappiness = 20
```

Explain the difference between reading, runtime writing, and persistent configuration.

---


## Exercise 9 — Security audit of a process

Choose a service:

```bash
pid=$(systemctl show -p MainPID --value ssh.service)
```

Adjust the name according to the distribution.

Observe:

```bash
grep -E '^(Uid|Gid|Cap|NoNewPrivs|Seccomp|Seccomp_filters):' /proc/$pid/status
ls -l /proc/$pid/ns
cat /proc/$pid/cgroup
```

Produce a short analysis of the visible security boundaries.

---


## Exercise 10 — Cgroup view of a container

Launch a container with a memory limit, for example using Docker/Podman.

Inside the container:

```bash
cat /proc/meminfo | head
cat /proc/self/cgroup
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
```

Explain why the numbers do not all answer the same question.

---


## Exercise 11 — Parse `/proc/self/status` in Python

Write a function that returns:

```python
{
    "Name": "...",
    "Pid": 123,
    "PPid": 456,
    "Threads": 4,
    "NoNewPrivs": 1,
    "Seccomp": 2,
}
```

Constraints:

- Do not depend on the order of lines;
- Ignore unknown fields;
- Handle missing fields;
- Test with pytest.

---


## Exercise 12 — Complete diagnosis

Scenario: An API becomes slow in a container.

Our report must contain:

1. Kernel context;
2. Namespaces;
3. Cgroup;
4. Overall load;
5. PSI;
6. Main process;
7. Memory;
8. I/O;
9. FDs;
10. Security;
11. Hypothesis;
12. Missing data before conclusion.

Objective: **Do not diagnose based on a single metric**.

---


## Final project — `proc-inspect`

Build a small diagnostic tool in Python.

### Command

```bash
proc-inspect PID
```

### Minimum output

```text
Identity
---
PID             1234
PPID            1
Name            api
Threads         12

Security
---
NoNewPrivs      yes
Seccomp         filter
Effective caps  ...

Memory
------
RSS             ...
PSS             ...
Swap            ...

Isolation
---
PID namespace   ...
NET namespace   ...
Cgroup          ...

Files
-----
Open FDs        ...
Deleted open    ...
```

### Requirements

The program must:

- accept that a process may disappear during analysis;
- handle insufficient permissions;
- never modify `/proc`;
- never display the contents of `environ` by default;
- document the fields used;
- have tests;
- provide an optional JSON output;
- operate without privileges when information is available.

### Bonus

Add:

- comparison of two snapshots;
- global PSI;
- reading cgroup v2 limits;
- detection of deleted FDs;
- Markdown export for incident reports.

---

# Chapter 12 — Synthesis and Review

## Diagnostic Checklist

## Processes

- [ ] Correct PID/TGID;
- [ ] Considered PID reuse risk;
- [ ] `status` read;
- [ ] Threads examined if relevant;
- [ ] `cmdline` processed with NUL separators;
- [ ] `environ` unnecessarily exposed.

## Memory

- [ ] `MemAvailable` instead of only `MemFree`;
- [ ] RSS/PSS distinguished;
- [ ] `smaps` not excessively polled;
- [ ] cgroup v2 verified in container;
- [ ] Memory PSI observed.

## CPU

- [ ] Cumulative counters compared over an interval;
- [ ] Number of CPUs accounted for;
- [ ] Load average not confused with CPU usage;
- [ ] CPU PSI observed if contention suspected.

## I/O

- [ ] `/proc/<PID>/io` verified;
- [ ] FDs analyzed;
- [ ] Deleted open files searched for;
- [ ] I/O PSI verified;
- [ ] Storage analyzed with appropriate tool.

## Isolation

- [ ] Namespaces identified;
- [ ] `mountinfo` examined if needed;
- [ ] cgroup identified;
- [ ] cgroup limits read under `/sys/fs/cgroup`.

## Security

- [ ] Capabilities;
- [ ] `NoNewPrivs`;
- [ ] seccomp;
- [ ] `hidepid`/permissions;
- [ ] No secrets displayed in an unsecured report.

---

## Review Questions

1. Why can `/proc/meminfo` display a zero file size?
2. Why is `/proc` not a transactional snapshot of the system?
3. Difference between PID and pidfd?
4. Why should `cmdline` not be read as a regular text line?
5. Difference between RSS and PSS?
6. Why is `/proc/meminfo` insufficient in a container?
7. What does `NSpid` mean?
8. What does `Seccomp: 2` mean?
9. What is the role of `NoNewPrivs`?
10. Difference between `/proc/<PID>/cgroup` and `/sys/fs/cgroup`?
11. What does PSI measure?
12. Why can `loadavg` be high without CPU saturation?
13. Why can `smaps` be expensive to read?
14. Why prefer `mountinfo` over `mounts` for topology?
15. Why shouldn't `stat` be parsed with a simple `split()`?
16. Difference between `hidepid=1`, `2`, and `4`?
17. What does `subset=pid` do?
18. Why does `/proc/net` depend on the network namespace?
19. How to diagnose a deleted file still open?
20. Why is a change under `/proc/sys` not necessarily persistent?

---

## Glossary

**procfs**
Linux pseudo-file system typically mounted on `/proc`.

**VFS**
Kernel abstraction layer providing a common interface to file systems.

**PID**
Numeric identifier of a process within a given PID namespace.

**TGID**
Thread group identifier; typically corresponds to the PID presented as a process.

**TID**
Thread identifier.

**pidfd**
File descriptor representing a process and avoiding certain races related to PID reuse.

**RSS**
Resident Set Size: pages currently resident and assigned to a process, potentially counted multiple times due to sharing.

**PSS**
Proportional Set Size: shared memory distributed proportionally between processes.

**PSI**
Pressure Stall Information: metrics of time lost waiting for CPU, memory, or I/O.

**sysctl**
Interface for reading/modifying kernel parameters, many of which are exposed via `/proc/sys`.

**namespace**
Isolation mechanism providing a view of certain kernel resources.

**cgroup**
Resource control and accounting mechanism.

**capability**
Fine-grained splitting of privileges traditionally associated with root.

**seccomp**
System call filtering mechanism.

**ASLR**
Address space randomization.

**mountinfo**
Rich procfs interface describing mounts as seen by a process.

---


## References

## Kernel Documentation

- Linux kernel — *The `/proc` Filesystem* : <https://docs.kernel.org/filesystems/proc.html>
- Linux kernel — *Documentation for `/proc/sys/kernel/`* : <https://docs.kernel.org/admin-guide/sysctl/kernel.html>
- Linux kernel — *PSI — Pressure Stall Information* : <https://docs.kernel.org/accounting/psi.html>
- Linux kernel — cgroup v2 : <https://docs.kernel.org/admin-guide/cgroup-v2.html>

## Man-pages

- `proc(5)` ;
- `proc_pid_status(5)` ;
- `proc_pid_stat(5)` ;
- `proc_pid_smaps(5)` ;
- `proc_pid_mountinfo(5)` ;
- `proc_pid_fd(5)` ;
- `proc_pid_cgroup(5)` ;
- `proc_sys(5)` ;
- `namespaces(7)` ;
- `pid_namespaces(7)` ;
- `capabilities(7)` ;
- `seccomp(2)`.

HTML pages: <https://man7.org/linux/man-pages/>

## Associated Tools

- procps-ng ;
- util-linux ;
- iproute2 ;
- systemd ;
- perf ;
- strace ;
- bpftrace as needed.

---


## Operational Cheat Sheet

```bash
### Montage procfs
findmnt -T /proc

### Processus courant
cat /proc/self/status
tr '\0' '\n' < /proc/self/cmdline

### PID namespaces
cat /proc/self/status | grep '^NSpid:'

### Namespaces
ls -l /proc/self/ns

### Cgroup
cat /proc/self/cgroup

### FDs
ls -l /proc/self/fd

### Mémoire processus
cat /proc/self/smaps_rollup

### Limites
cat /proc/self/limits

### CPU global
head /proc/stat

### Mémoire globale
grep -E '^(MemTotal|MemAvailable|SwapTotal|SwapFree):' /proc/meminfo

### Charge
cat /proc/loadavg

### PSI
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io

### Montages
cat /proc/self/mountinfo

### Sysctl
sysctl kernel.hostname
sysctl vm.swappiness

### Sécurité processus
grep -E '^(Cap|NoNewPrivs|Seccomp)' /proc/self/status
```

---


## Conclusion

`/proc` remains a fundamental Linux interface: it connects administration tools to kernel structures, helps understand what a process actually sees, and enables very precise local diagnostics. Its power, however, comes with two constraints: **context** (namespaces, cgroups, containers) and **caution** (shifting formats, processes disappearing, sensitive information, and modifiable kernel parameters). Best practice therefore involves knowing how to read procfs directly, while preferring higher-level tools when they already provide a robust interpretation of this data.
