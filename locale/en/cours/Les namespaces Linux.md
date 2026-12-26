---
schema_version: 1
uid: 01M02EX5BD6VM7W9D7QND10HRF
titre: Linux namespaces
aliases:
- namespaces
- espaces de noms Linux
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
- namespaces
- conteneurisation
resume: 'In-depth and progressive course on Linux namespaces: kernel model, clone/clone3/unshare/setns API, UTS/PID/mount/network/IPC/user/cgroup/time, /proc, rootless, idmapped mounts, security, containers, and diagnostics.'
niveau: avance
prerequis:
- '[[GNULinux]]'
- '[[proc]]'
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
uid_source: 01M02EX5BD9BVRTQDDF2WDT310
empreinte_source: d56e25b4274c1848837470409a4c95a9
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 11 — Namespaces et isolation|11]].

> [!tip] Long version
> This course is also available as a 16-chapter book: [[Les namespaces Linux — Sommaire]]; its specific contributions are covered in [[Les namespaces Linux — Compléments 2026]].

# Linux Namespaces

## Why This Course Is Important

Namespaces are one of the building blocks that allow Linux to enable coexistence of environments that appear separated while sharing the same kernel. We encounter them behind Docker, Podman, containerd, systemd, and Kubernetes, but they often remain hidden behind higher-level tools.

The goal of this course is to do the opposite: start from the kernel and gradually rebuild the mental model of a container. We will observe namespace objects in `/proc`, create namespace spaces with `unshare`, join those of another process with `nsenter`, build a network with `veth` pairs, understand container rootless UID/GID mappings, and then place these mechanisms within a complete security model.

One point must remain clear throughout the course: **a namespace is not a virtual machine and is not, by itself, a complete sandbox**. It virtualizes a view of a kernel resource. Container security relies on the combination of multiple mechanisms.

## Objectives

By the end of this course, we will be able to:

- precisely explain the function of UTS, PID, mount, network, IPC, user, cgroup, and time namespaces;
- read `/proc/<PID>/ns`, `uid_map`, `gid_map`, `timens_offsets`, and `/proc/<PID>/cgroup`;
- use `lsns`, `unshare`, `nsenter`, `ip netns`, `findmnt`, and capability tools;
- understand the differences between `clone()`, `clone3()`, `unshare()`, and `setns()`;
- reason about the hierarchy of PID namespaces and the special role of PID 1;
- understand mount propagation and idmapped mounts;
- build an isolated network with `veth`, routing, and bridge;
- explain user namespaces, subordinate IDs, and rootless;
- distinguish namespace isolation from resource control via cgroup v2;
- analyze container security limitations and diagnose an existing environment.

## Version References

This course is verified as of **August 31, 2026**. The upstream stable kernel is Linux **7.2.2**, released on August 28, 2026, while **6.18.x** is a recent LTS branch. These numbers are reference points and not prerequisites: the core APIs covered here have existed for much longer, and their practical availability depends on the kernel and the distribution's configuration.

The eight families of namespaces exposed by the user API remain UTS, PID, mount, network, IPC, user, cgroup, and time.

---

# Chapter 1 — Introduction to Linux Namespaces

## Chapter Objectives

In this first chapter, we lay the foundation for the course on Linux namespaces.

We aim to understand why Linux introduced isolation mechanisms, how these mechanisms differ from classical virtualization, and why they became essential with containers.

By the end of this chapter, we will be able to:

- explain what a Linux namespace is;
- understand why we isolate processes;
- distinguish namespace isolation from virtual machine-based virtualization;
- explain the link between namespaces and containers;
- understand why a container is not a virtual machine;
- identify the main types of Linux namespaces.

---

# 1.1. Why Isolate Processes?

**The Starting Problem.**

On a standard Linux system, all processes share the same kernel.

They may not necessarily see the same permissions, but they live in the same global environment:

- same global process table;
- same network stack;
- same hostname;

- same mount tree;

- same IPC mechanisms;

- same kernel;

- same underlying hardware resources.

This raises an important question:

```text
Comment faire croire à un groupe de processus qu’il vit dans son propre système, sans lancer une machine virtuelle complète ?
```

This is precisely one of the roles of namespaces.

---

**Simple example: process view.**

On a standard Linux machine, we can display processes:

```bash
ps aux
```

We then see many system processes.

But in a Docker container, if we run:

```bash
ps aux
```

we may only see one or a few processes.

Yet the container runs on the same kernel as the host.

This means the kernel presents a different view depending on the process context.

This idea is fundamental:

```text
Un namespace ne crée pas forcément une nouvelle ressource.
Il crée une vue isolée d’une ressource existante.
```

---

**Isolate to organize.**

We isolate processes for several reasons:

- prevent a process from seeing all other processes;

- assign a different hostname to an environment;

- separate network stacks;

- provide a different file system tree;

- limit interactions between applications;

- build reproducible environments;

- enhance security;

- run multiple services with different dependencies;

- run applications in containers.

Namespaces are therefore both an isolation tool, an organization tool, and an environment construction tool.

---

# 1.2. What is a Linux namespace?

**General definition.**

A Linux namespace is a kernel mechanism that gives a process and its descendants an isolated view of a system resource.

In other words, two processes can use the same kernel but not see the same things.

For example:

- in a PID namespace, a process can see its own process tree;

- in a network namespace, a process can see its own network interfaces;

- in a UTS namespace, a process can see a different hostname;

- in a mount namespace, a process can see a different mount tree.

We can summarize this as:

```text
Les namespaces isolent ce que les processus voient.
```

---

**A process belongs to multiple namespaces.**

A Linux process does not belong to a single namespace, but to multiple namespaces simultaneously.

We can observe this with:

```bash
ls -l /proc/$$/ns
```

Example output:

```text
cgroup -> cgroup:[4026531835]
ipc    -> ipc:[4026531839]
mnt    -> mnt:[4026531841]
net    -> net:[4026531840]
pid    -> pid:[4026531836]
time   -> time:[4026531834]
user   -> user:[4026531837]
uts    -> uts:[4026531838]
```

Each line represents a namespace type to which our current shell belongs.

The number in brackets identifies a namespace instance.

Two processes that share the same identifier for a given type share that namespace.

---

**Namespaces are not virtual machines.**

A namespace does not launch a new kernel.

It does not virtualize all hardware.

It does not create a full machine.

It isolates certain system views for specific processes.

This is a major difference from virtual machines.

In a virtual machine, we typically have:

```text
application
système invité
noyau invité
matériel virtuel
hyperviseur
noyau hôte
matériel réel
```

With namespaces, we have rather:

```text
application isolée
namespaces
noyau Linux commun
matériel réel
```

Containers are therefore lighter than virtual machines, but they share the kernel with the host.

---

# 1.3. Traditional virtualization and namespace-based isolation

**Virtual machine.**

A virtual machine runs a complete guest operating system.

For example, on a Linux host, we can launch:

- an Ubuntu VM;

- a Debian VM;

- a Windows VM;

- a FreeBSD VM.

Each VM has its own guest kernel.

This provides strong isolation but at a higher cost:

- higher memory consumption;

- slower startup;

- heavier system image;

- hypervisor layer;

- administration closer to a full machine.

---

**Container with namespaces.**

A Linux container does not run its own kernel.

It uses the host kernel, but with isolated views.

For example, a container can have:

- its own PID 1;

- its own hostname;

- its own network interfaces;

- its own apparent file system;

- its own mounts;

- its own users mapped;

- its own resource limits via cgroups.

But it always shares the kernel with the host.

We can therefore say:

```text
La VM virtualise une machine.
Le conteneur isole des processus.
```

---

**Synthetic comparison.**

|Comparison point|Virtual machine|Container with namespaces|
|---|---|---|
|Kernel|Separate guest kernel|Shared host kernel|
|Startup|Slower|Faster|
|Isolation|Generally stronger|Depends on configuration|
|Weight|Heavier|Lighter|
|Usage|Complete systems|Applications and services|
|Security|Clearer boundary|Shared kernel, requires vigilance|
|Examples|KVM, VMware, VirtualBox|Docker, Podman, LXC, Kubernetes|

We must not naively oppose the two approaches.

They address different needs.

---

# 1.4. Relationship between namespaces and containers

**A container is not Docker magic.**

Docker, Podman, or Kubernetes do not create isolation from nothing.

They orchestrate several Linux kernel mechanisms, including:

- namespaces;

- cgroups;

- capabilities;

- seccomp;

- AppArmor or SELinux;

- layered filesystems;

- network bridges;

- firewall rules;

- OCI runtime like `runc`.

Namespaces form one of the technical foundations of containers.

---

**What Docker automates.**

When we run:

```bash
docker run --rm -it alpine sh
```

Docker prepares many things for us.

It can, for example:

- create a PID namespace;

- create a mount namespace;

- create a UTS namespace;

- create a network namespace;

- create an IPC namespace;

- configure cgroups;

- mount a root filesystem;

- configure `/proc`;

- create a virtual network interface;

- apply capabilities;

- launch the initial process.

We could do some of this manually with `unshare`, `mount`, `ip`, `chroot`, or `pivot_root`, but Docker automates everything.

---

**Why study namespaces if Docker exists?**

We study namespaces because a good engineer should not use containers as a black box.

Understanding namespaces allows us to answer important questions:

- why is PID 1 special in a container?

- why don't two containers see the same network interfaces?

- why can a container see a different hostname?

- why doesn't `/proc` in a container show all host processes?

- why do `hostNetwork`, `hostPID`, or `privileged` significantly change isolation?

- why can a rootless container work?

- why are cgroups not the same as namespaces?

---

# 1.5. Limitations: a container is not a virtual machine

**The kernel is shared.**

The central point is:

```text
Les conteneurs Linux partagent le noyau de l’hôte.
```

This means that if the kernel is vulnerable, isolation can be weakened.

It also means that a Linux container cannot directly run a different kernel than the host.

For example, an Ubuntu container on a Debian host always uses the host's Debian kernel.

It can have Ubuntu libraries in its root filesystem, but not a separate Ubuntu kernel.

---

**Strong or light isolation?**

Namespaces provide very useful isolation, but it's not the same barrier as a virtual machine.

A misconfigured container can be dangerous.

Examples of sensitive configurations:

```bash
docker run --privileged ...
docker run -v /:/host ...
docker run -v /proc:/host/proc ...
docker run --pid=host ...
docker run --network=host ...
```

These options significantly reduce isolation.

We must therefore avoid the idea:

```text
C’est dans un conteneur, donc c’est forcément isolé.
```

The real question is:

```text
Quels namespaces sont isolés ?
Quelles capabilities sont accordées ?
Quels montages sont exposés ?
Quels cgroups limitent les ressources ?
Quelles politiques de sécurité sont actives ?
```

---

**Namespaces isolate the view, not always the consumption.**

Namespaces mainly address the question:

```text
Que voit le processus ?
```

But they do not fully address the question:

```text
Combien de ressources peut-il consommer ?
```

To limit resources, we need cgroups.

Example:

- the PID namespace can limit the view of processes;

- but the `pids` cgroup can limit the number of creatable processes;

- the network namespace isolates the network stack;

- but rate limits or network policies require other mechanisms;

- the mount namespace isolates mounts;

- but disk quotas still require other mechanisms.

We retain:

```text
Namespaces = isolation des vues.
Cgroups = limitation et comptabilité des ressources.
```

---

# 1.6. Overview of Main Namespaces

**UTS Namespace.**

The UTS namespace isolates:

- the hostname;

- the domainname.

It allows a container to have its own machine name.

Example:

```bash
unshare --uts bash
hostname test-namespace
hostname
```

In this isolated shell, the hostname can differ from that of the host.

---

**PID Namespace.**

The PID namespace isolates process numbering.

In a PID namespace, a process can see its own PID 1.

Example:

```bash
unshare --fork --pid --mount-proc bash
ps aux
cat /proc/1/comm
```

This namespace is fundamental for containers.

It allows a process to be PID 1 within the container, even if it has a different PID on the host.

---

**Mount Namespace.**

The mount namespace isolates mount points.

It allows a process to see a different file system hierarchy.

Example:

```bash
unshare --mount bash
mount -t tmpfs tmpfs /tmp/test-mnt
```

Mounts can exist in the current namespace without appearing in the parent environment, depending on mount propagation.

This namespace is essential for giving a container its own root file system.

---

**Network Namespace.**

The network namespace isolates the network stack.

It provides a separate view of:

- network interfaces;

- IP addresses;

- routes;

- firewall rules;

- sockets;

- listening ports;

- ARP table;

- loopback.

Example:

```bash
unshare --net bash
ip addr
```

In a new network namespace, we typically see only the loopback interface, often disabled by default.

---

**IPC Namespace.**

The IPC namespace isolates certain inter-process communication mechanisms.

It concerns particularly:

- System V message queues;

- semaphores;

- System V shared memory;

- some POSIX IPC resources.

Example:

```bash
ipcs
unshare --ipc bash
ipcs
```

We can see a different view of IPC resources.

---

**User Namespace.**

The user namespace isolates user and group identifiers.

It allows mapping different UIDs/GIDs between inside the namespace and the host.

This is what enables, for example, being `root` within a namespace without being truly `root` on the host.

Example:

```bash
unshare --user --map-root-user bash
id
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

We can obtain:

```text
uid=0(root) gid=0(root)
```

within the namespace, while our actual user on the host remains unprivileged.

This mechanism is central for rootless containers.

---

**Cgroup Namespace.**

The cgroup namespace isolates the view of cgroups.

It does not create resource limits itself.

Rather, it allows a process to see a different cgroup root.

We must clearly distinguish:

```text
cgroups : limitent et mesurent les ressources.
cgroup namespace : isole la vue des cgroups.
```

---

**Time Namespace.**

The time namespace allows isolating certain clock offsets, particularly for:

- `CLOCK_MONOTONIC`;

- `CLOCK_BOOTTIME`.

It does not simply allow changing the global system time for a container.

It is mainly used for more specialized cases:

- testing;

- checkpoint/restore;

- advanced isolated environments.

We can observe:

```bash
ls -l /proc/$$/ns/time
cat /proc/self/timens_offsets
```

---

# 1.7. First Observation with `/proc`

**Inspecting the Current Shell's Namespaces.**

We can start without creating a namespace.

We inspect the namespaces of our shell:

```bash
ls -l /proc/$$/ns
```

Possible output:

```text
cgroup -> cgroup:[4026531835]
ipc    -> ipc:[4026531839]
mnt    -> mnt:[4026531841]
net    -> net:[4026531840]
pid    -> pid:[4026531836]
time   -> time:[4026531834]
user   -> user:[4026531837]
uts    -> uts:[4026531838]
```

Each symbolic link represents a namespace.

---

**Comparing with PID 1.**

We can compare with the process 1:

```bash
ls -l /proc/1/ns
```

If our shell is on the host, it likely shares several namespaces with PID 1.

We can compare precisely:

```bash
readlink /proc/$$/ns/pid
readlink /proc/1/ns/pid
```

If the two values are identical, both processes are in the same PID namespace.

If they differ, they are in separate PID namespaces.

---

**Inspecting with `lsns`.**

The `lsns` command lists the system's namespaces:

```bash
lsns
```

We can filter:

```bash
lsns -t pid
lsns -t net
lsns -t mnt
```

`lsns` allows us to see:

- the namespace type;

- its identifier;

- the number of processes;

- an associated PID;

- the associated command.


It is a very useful tool to understand the state of namespaces on a machine.

---

# 1.8. Intuitive example: isolating the hostname

**Initial situation.**

We are looking at the hostname of the machine:

```bash
hostname
```

Example:

```text
machine-hote
```

If we change the hostname without a namespace, we change the global hostname of the system.

But with a UTS namespace, we can change the hostname only in an isolated view.

---

**Create a UTS namespace.**

We run:

```bash
unshare --uts bash
```

We are now in a shell with a distinct UTS namespace.

We change the hostname:

```bash
hostname namespace-test
hostname
```

We see:

```text
namespace-test
```

We exit:

```bash
exit
```

Then we check again:

```bash
hostname
```

We see the original hostname of the host.

This demonstration shows the principle of namespaces: a resource appears different from within the namespace, without changing the external view.

---

# 1.9. Namespaces as the foundation of containers

**Minimal conceptual container.**

A container combines multiple isolations.

A typical container might use:

```text
UTS namespace   → hostname isolé
PID namespace   → arbre de processus isolé
mount namespace → système de fichiers isolé
net namespace   → réseau isolé
IPC namespace   → IPC isolé
user namespace  → utilisateurs mappés
cgroups         → ressources limitées
capabilities    → privilèges réduits
seccomp         → appels système filtrés
```

Docker, Podman, or Kubernetes automate this combination.

---

**What we will do in the course.**

In this course, we won't just use Docker.

We will understand the basic building blocks.

We will manipulate directly:

```bash
unshare
nsenter
lsns
ip netns
mount
ps
ip
```

Then we will connect it to:

- Docker;
- Kubernetes;
- `/proc`;
- cgroups;
- systemd;
- security.

The goal is to be able to diagnose real-world situations, for example:

- a container doesn't see the correct network;
- a process is PID 1 and doesn't handle signals;
- `/proc` doesn't show the correct processes;
- a rootless container has unexpected permissions;
- a Kubernetes pod shares the network between multiple containers;
- a mount appears on the host when it should remain isolated.

---

# 1.10. Essential vocabulary

**Namespace.**

A namespace is an isolated view of a kernel resource.

Example:

```text
namespace PID → vue isolée des processus
namespace net → vue isolée du réseau
```

---

**Process.**

A process is an instance of a running program.

A process belongs to multiple namespaces.

---

**Parent and child namespace.**

Some namespaces can be hierarchical, particularly the PID namespace and the user namespace.

A process in a parent namespace can sometimes see processes from a child namespace, but the reverse is not true.

---

**`unshare`.**

`unshare` allows running a program in one or more new namespaces.

Example:

```bash
unshare --uts bash
```

---

**`nsenter`.**

`nsenter` allows entering the namespaces of an existing process.

Example:

```bash
nsenter --target <PID> --net bash
```

---

**`lsns`.**

`lsns` allows listing the namespaces present on the system.

Example:

```bash
lsns -t net
```

---

# 1.11. Early considerations

**We must know where we are.**

When observing a system, we must always ask ourselves:

```text
Sommes-nous sur l’hôte ?
Dans un conteneur ?
Dans un namespace particulier ?
Dans un chroot ?
Dans un pod Kubernetes ?
```

The answer changes the interpretation of commands.

---

**`/proc` depends on namespaces.**

The content of `/proc` depends on the context.

Examples:

- `/proc` in a PID namespace doesn't necessarily show all processes from the host;
- `/proc/net` depends on the network namespace;
- `/proc/mounts` depends on the mount namespace;
- `/proc/<PID>/uid_map` depends on the user namespace.

We therefore make a direct link to the `/proc` course.

---

**Isolation does not mean absolute security.**

Namespaces contribute to security, but they are not sufficient on their own.

We must also consider:

- cgroups;
- capabilities;
- seccomp;
- AppArmor;
- SELinux;
- Unix permissions;
- mounts;
- shared kernel;
- security updates.

A misconfigured container can be much less isolated than expected.

---

# 1.13. What we must remember

We remember the following points:

1. Namespaces are Linux kernel mechanisms.
2. They isolate the view a process has of certain resources.
3. They do not create a full virtual machine.

4. A process belongs to multiple namespaces simultaneously.

5. Containers rely heavily on namespaces.

6. Namespaces isolate views, while cgroups limit resources.

7. A container shares the kernel with the host.

8. Isolation depends on the actual configuration.

9. `/proc/<PID>/ns` allows observing the namespaces of a process.

10. `unshare`, `nsenter`, and `lsns` are the fundamental tools for manipulating and observing namespaces.

11. Understanding namespaces is essential to understanding Docker, Podman, Kubernetes, and rootless containers.

---

# Chapter 1 Conclusion

We introduced Linux namespaces as a fundamental isolation mechanism.

We saw that namespaces allow processes to see different realities while sharing the same kernel. This concept is at the heart of modern containers.

We also established a key distinction: namespaces are not virtual machines. They isolate certain views of the system, but they do not replace cgroups, security mechanisms, or full isolation via a hypervisor.

In the next chapter, we examine the general architecture of namespaces: how a process belongs to multiple namespaces, how we observe them with `/proc/<PID>/ns`, how they are created with `clone` or `unshare`, and how we can enter an existing namespace with `setns` or `nsenter`.

---

---

# Chapter 2 — General Architecture of Namespaces

## Chapter Objectives

In this chapter, we examine the internal structure of Linux namespaces.

In the previous chapter, we defined a namespace as an isolated view of a kernel resource. We will now understand how these views are attached to processes, how to observe them, how to create them, how to enter them, and how they come into existence or disappear.

By the end of this chapter, we will be able to:

- explain that a process simultaneously belongs to multiple namespaces;

- observe the namespaces of a process via `/proc/<PID>/ns`;

- compare the namespaces of two processes;

- understand the role of the system calls `clone`, `unshare`, and `setns`;

- use the commands `unshare`, `nsenter`, and `lsns`;

- understand the lifetime of a namespace;

- explain how a namespace can remain alive even without an apparent active process;

- connect namespaces, processes, `/proc`, and containers.

---

# 2.1. A Process Belongs to Multiple Namespaces

**Multiple Membership.**

A Linux process is not "in a namespace" in the singular.

It simultaneously belongs to multiple namespaces, each corresponding to a category of isolation.

We can observe this with:

```bash
ls -l /proc/$$/ns
```

Possible output:

```text
cgroup -> cgroup:[4026531835]
ipc    -> ipc:[4026531839]
mnt    -> mnt:[4026531841]
net    -> net:[4026531840]
pid    -> pid:[4026531836]
time   -> time:[4026531834]
user   -> user:[4026531837]
uts    -> uts:[4026531838]
```

Each line corresponds to a different namespace.

Thus, for the current shell, we have:

- a `mnt` namespace;

- a `pid` namespace;

- a `net` namespace;

- a `uts` namespace;

- an `ipc` namespace;

- a `user` namespace;

- a `cgroup` namespace;

- a `time` namespace.

---

**Same Process, Multiple Views.**

Each namespace controls a different view.

For example:

```text
mnt   → vue des montages
pid   → vue des processus
net   → vue réseau
uts   → hostname et domainname
ipc   → ressources IPC
user  → UID, GID et capabilities
cgroup → vue des cgroups
time  → offsets de certaines horloges
```

We can therefore have two processes that share their network namespace, but not their PID namespace.

Or conversely, two processes may share their PID namespace but have different mount namespaces.

It is this combination that enables the construction of highly varied environments.

---

**Conceptual Example.**

Imagine three processes:

```text
Processus A
  mnt: 1
  pid: 1
  net: 1
  uts: 1

Processus B
  mnt: 2
  pid: 2
  net: 1
  uts: 2

Processus C
  mnt: 2
  pid: 2
  net: 3
  uts: 2
```

We can say:

- B and C share the same mount namespace;

- B and C share the same PID namespace;

- A and B share the same network namespace;

- C has a different network namespace;

- B and C have the same isolated hostname;

- A has a different UTS view.

This granularity is fundamental.

A container is therefore not just a "namespace," but a combination of multiple namespaces.

---

# 2.2. Observing Namespaces with `/proc/<PID>/ns`

**The `ns` directory.**

Each process has a directory:

```bash
/proc/<PID>/ns
```

For the current shell:

```bash
ls -l /proc/$$/ns
```

We obtain special symbolic links.

Example:

```text
mnt -> mnt:[4026531841]
pid -> pid:[4026531836]
net -> net:[4026531840]
uts -> uts:[4026531838]
```

These links are not ordinary files. They represent the namespaces to which the process belongs.

---

**Reading a specific namespace.**

We can read the target of a namespace using `readlink`.

Example:

```bash
readlink /proc/$$/ns/pid
```

Possible output:

```text
pid:[4026531836]
```

For the network namespace:

```bash
readlink /proc/$$/ns/net
```

Possible output:

```text
net:[4026531840]
```

The number in brackets identifies the namespace instance.

---

**Comparing two processes.**

We can compare the current shell and PID 1:

```bash
readlink /proc/$$/ns/pid
readlink /proc/1/ns/pid
```

If the two values are identical:

```text
pid:[4026531836]
pid:[4026531836]
```

the two processes share the same PID namespace.

If they are different:

```text
pid:[4026532501]
pid:[4026531836]
```

the two processes are not in the same PID namespace.

The same principle applies to the network:

```bash
readlink /proc/$$/ns/net
readlink /proc/1/ns/net
```

---

**Full comparison.**

We can compare all namespaces of two processes with a small script:

```bash
pid1=$$
pid2=1

for ns in cgroup ipc mnt net pid time user uts; do
    a=$(readlink "/proc/$pid1/ns/$ns" 2>/dev/null || echo "absent")
    b=$(readlink "/proc/$pid2/ns/$ns" 2>/dev/null || echo "absent")

    if [ "$a" = "$b" ]; then
        printf "%-8s partagé     %s\n" "$ns" "$a"
    else
        printf "%-8s différent   %s / %s\n" "$ns" "$a" "$b"
    fi
done
```

This type of comparison is very useful when analyzing containers.

---

# 2.3. Symbolic Identifiers of Namespaces

**What does `pid:[4026531836]` mean?**

When we see:

```text
pid:[4026531836]
```

we are seeing a symbolic representation of a PID namespace.

The number is not a PID.

It is an internal identifier exposed by the kernel to recognize a namespace instance.

Two processes that display exactly the same value for a given namespace type share that namespace.

---

**Beware of comparisons.**

We always compare namespaces by type.

For example:

```text
pid:[4026531836]
net:[4026531836]
```

Even if the numbers were identical, it would not mean they are the same object, as the types differ.

Therefore, we compare:

```text
pid avec pid
net avec net
mnt avec mnt
```

and not one type with another.

---

# 2.4. Namespace Creation: `clone` and `unshare`

**Two different concepts.**

To create or modify a process's membership in namespaces, Linux provides two mechanisms:

```text
clone   → créer un nouveau processus, éventuellement dans de nouveaux namespaces
unshare → détacher le processus courant d’un ou plusieurs namespaces
```

In practice, we often use the `unshare` command, but it's important to understand the underlying concepts.

---

**`clone`.**

The `clone` system call allows creating a new process or thread with fine control over what is shared with the parent.

With certain flags, `clone` can create a new namespace.

Conceptual examples of flags:

```text
CLONE_NEWNS     → nouveau namespace mount
CLONE_NEWPID    → nouveau namespace PID
CLONE_NEWNET    → nouveau namespace réseau
CLONE_NEWUTS    → nouveau namespace UTS
CLONE_NEWIPC    → nouveau namespace IPC
CLONE_NEWUSER   → nouveau namespace user
CLONE_NEWCGROUP → nouveau namespace cgroup
CLONE_NEWTIME   → nouveau namespace time
```

We generally do not call `clone` directly from the shell. Container runtimes, system libraries, or specialized programs use it.

---

**`unshare`.**

`unshare` allows a process to stop sharing certain namespaces with its parent.

The `unshare` command is the primary educational tool.

Example:

```bash
unshare --uts bash
```

We launch a new shell with a distinct UTS namespace.

More complete example:

```bash
unshare --fork --pid --mount-proc bash
```

We launch a shell in a new PID namespace, with a `/proc` mount to reflect this view.

---

**Why `--fork` is important with the PID namespace.**

The PID namespace has a peculiarity: the process requesting the creation of the new PID namespace does not become PID 1 in that namespace.

It is its children that enter the new PID namespace.

This is why we often use:

```bash
unshare --fork --pid --mount-proc bash
```

Here:

- `unshare` creates the new PID namespace;
- `--fork` launches a child process in this namespace;
- this child process becomes PID 1 in the new namespace;
- `--mount-proc` mounts `/proc` to display the correct process view.

Without `--fork`, the behavior can be surprising.

---

# 2.5. Entering an Existing Namespace: `setns` and `nsenter`

**The principle of `setns`**

The system call `setns` allows a process to enter an existing namespace by using a file descriptor to a namespace file, for example:

```text
/proc/<PID>/ns/net
```

This is what tools like `nsenter` do.

---

**Using `nsenter`.**

The `nsenter` command allows entering the namespaces of a target process.

Example:

```bash
sudo nsenter --target <PID> --net bash
```

We launch a shell in the network namespace of process `<PID>`.

We can enter multiple namespaces at once:

```bash
sudo nsenter --target <PID> --mount --uts --ipc --net --pid bash
```

This is very useful for diagnosing a container from the host.

---

**Example with a target process.**

We launch an isolated shell:

```bash
unshare --uts bash
```

In this shell, we change the hostname:

```bash
hostname ns-test
echo $$
sleep 1000
```

From another terminal, we can enter the UTS namespace of the process:

```bash
sudo nsenter --target <PID> --uts bash
hostname
```

We should see:

```text
ns-test
```

This shows we have entered the target process's UTS namespace.

---

# 2.6. Listing namespaces with `lsns`

**Basic usage.**

The `lsns` command lists visible namespaces:

```bash
lsns
```

Typical output:

```text
        NS TYPE   NPROCS   PID USER COMMAND
4026531834 time      120     1 root /sbin/init
4026531835 cgroup    120     1 root /sbin/init
4026531836 pid       120     1 root /sbin/init
4026531837 user      120     1 root /sbin/init
4026531838 uts       120     1 root /sbin/init
4026531839 ipc       120     1 root /sbin/init
4026531840 net       120     1 root /sbin/init
4026531841 mnt       120     1 root /sbin/init
```

The columns indicate, among other things:

- namespace identifier;

- type;

- number of processes;

- associated PID;

- user;

- command.

---

**Filtering by type.**

We can filter by type.

PID namespaces:

```bash
lsns -t pid
```

Network namespaces:

```bash
lsns -t net
```

Mount namespaces:

```bash
lsns -t mnt
```

UTS namespaces:

```bash
lsns -t uts
```

This allows quickly checking if containers or isolated environments exist on the machine.

---

**Interpreting `NPROCS`.**

The `NPROCS` column indicates the number of processes associated with the namespace.

But we must be cautious:

- some namespaces may be visible through special references;

- a namespace may be kept alive by a bind mount;

- visibility depends on permissions;

- a process may disappear during observation.

`lsns` provides a very useful view, but it is not an absolute truth disconnected from context.

---

# 2.7. Namespace inheritance

**Inheritance when creating a process.**

When a process creates a child, the child normally inherits the parent's namespaces.

Example:

```bash
bash
```

The new shell shares the same namespaces as the parent shell, unless we explicitly request to create new ones.

We can verify:

```bash
readlink /proc/$$/ns/uts
bash -c 'readlink /proc/$$/ns/uts'
```

The two values are usually identical.

---

**Explicit creation of a new namespace.**

With `unshare`, we create a break.

Example:

```bash
readlink /proc/$$/ns/uts
unshare --uts bash -c 'readlink /proc/$$/ns/uts'
```

The two values should be different.

This means the process launched by `unshare` belongs to a new UTS namespace.

---

**Inheritance in a container.**

In a container, the main process is launched in a set of namespaces.

Its child processes then inherit these namespaces.

This is why all processes in the same container generally share:

- the same PID namespace;

- the same mount namespace;

- the same UTS namespace;

- the same network namespace;

- the same IPC namespace.

Unless under special configuration.

---

# 2.8. Namespace lifetime

**When does a namespace disappear?**

A namespace remains alive as long as there is at least one reference to it.

The most obvious reference is a process belonging to that namespace.

When the last process of a namespace disappears, the namespace can be destroyed.

But this is not the only form of reference.

---

**Namespace kept alive by an open file.**

Entries in `/proc/<PID>/ns/*` can be opened as files.

If a process keeps an open file descriptor to a namespace, it can keep that namespace alive.

This is an important concept for advanced tools.

---

**Namespace kept alive by a bind mount.**

A namespace can be kept alive with a bind mount to its namespace file.

Conceptual example:

```bash
touch /tmp/ns-net
mount --bind /proc/<PID>/ns/net /tmp/ns-net
```

Even if the initial process disappears, the namespace can remain referenced by the bind mount.

We can then enter this namespace via this path, depending on the tools and permissions.

This is particularly an idea used by some network namespace management mechanisms.

---

# 2.9. Named namespaces with `ip netns`

**Special case of network namespaces.**

The `ip netns` command provides a convenient interface for managing named network namespaces.

Create a network namespace:

```bash
sudo ip netns add ns1
```

List:

```bash
ip netns list
```

Execute a command within this namespace:

```bash
sudo ip netns exec ns1 ip addr
```

Delete:

```bash
sudo ip netns delete ns1
```

---

**Where are the references stored?.**

Named network namespaces are generally referenced under:

```bash
/var/run/netns
```

or:

```bash
/run/netns
```

We can see:

```bash
ls -l /run/netns
```

These files are references to network namespaces.

This allows the namespace to persist even without an active process inside.

---

**Why is this useful?.**

Named network namespaces are very useful for:

- creating network labs;
- testing routes;
- simulating multiple machines;
- understanding Docker or Kubernetes;
- manipulating `veth` pairs;
- creating local network topologies.

We explore them in more detail in the chapter dedicated to the network namespace.

---

# 2.10. Namespaces and `/proc`

**`/proc` as an inspection tool.**

`/proc` is the primary interface for observing the namespaces of a process.

We use:

```bash
/proc/<PID>/ns
```

as well as:

```bash
/proc/<PID>/status
/proc/<PID>/uid_map
/proc/<PID>/gid_map
/proc/<PID>/cgroup
/proc/<PID>/mountinfo
```

Depending on the namespace type, different parts of `/proc` become useful.

---

**PID namespace and `/proc`.**

In a PID namespace, `/proc` must generally be remounted to correctly reflect the visible processes.

Example:

```bash
unshare --fork --pid bash
ps aux
```

can give a confusing view if `/proc` remains the host's.

The correct form is:

```bash
unshare --fork --pid --mount-proc bash
ps aux
```

We then see a consistent view of the PID namespace.

---

**Network namespace and `/proc/net`.**

The content of:

```bash
/proc/net
```

depends on the current network namespace.

Example:

```bash
readlink /proc/$$/ns/net
cat /proc/net/dev
```

In another network namespace, we can see different interfaces.

---

**User namespace and UID/GID maps.**

For a user namespace, we look at:

```bash
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

These files show how user and group identifiers are mapped between inside and outside the namespace.

Example:

```text
         0       1000          1
```

This means that UID `0` inside corresponds to UID `1000` outside, for a range of size `1`.

---

# 2.11. Relation with containers

**A container is an assembly of namespaces.**

A typical container combines multiple namespaces:

```text
mnt
pid
net
uts
ipc
user parfois
cgroup
time parfois
```

The runtime creates these namespaces, configures mounts, cgroups, capabilities, and launches the initial process.

---

**Inspecting a container from the host.**

We can retrieve the PID of a container, then observe its namespaces.

With Docker, for example:

```bash
docker inspect --format '{{.State.Pid}}' <container>
```

Then:

```bash
sudo ls -l /proc/<PID>/ns
```

We can compare with the host:

```bash
ls -l /proc/1/ns
```

We see which namespaces are isolated.

---

**Entering the namespaces of a container.**

From the host:

```bash
sudo nsenter --target <PID> --mount --uts --ipc --net --pid bash
```

We enter multiple namespaces of the container.

This is a useful technique for diagnosing a container even if no shell is available in its image.

---

# 2.12. Common pitfalls

**Confusing host PID and container PID.**

A process can have a PID on the host and another PID in a PID namespace.

Inside the container:

```bash
echo $$
```

may display:

```text
1
```

On the host, the same process may be:

```text
24531
```

We must always specify from which namespace we are observing.

---

**Forgetting to remount `/proc`.**

When creating a PID namespace manually, we must mount `/proc` correctly.

Otherwise, `ps` and `/proc` may not reflect the expected view.

Good educational practice:

```bash
unshare --fork --pid --mount-proc bash
```

---

**Believing a namespace limits resources.**

A namespace isolates a view.

It does not automatically limit resource consumption.

For resources, we must use cgroups.

We retain:

```text
Namespaces = isolation des vues.
Cgroups = contrôle et comptabilité des ressources.
```

---

**Confusing user namespace and real privileges.**

In a user namespace, we can be `root` inside.

But this does not mean we have full root privileges on the host.

Example:

```bash
unshare --user --map-root-user bash
id
```

We can see:

```text
uid=0(root)
```

But this root is limited to the namespace.

This is a key distinction for rootless containers.

---

# 2.14. What We Must Remember

We retain the following points:

1. A process simultaneously belongs to multiple namespaces.

2. The namespaces of a process are visible in `/proc/<PID>/ns`.

3. Two processes share a namespace if the corresponding symbolic link has the same value.

4. Namespaces are normally inherited when creating processes.

5. `clone` can create a process in new namespaces.

6. `unshare` allows detaching a process from certain namespaces.

7. `setns` allows entering an existing namespace.

8. `nsenter` is the practical tool that exploits this logic.

9. `lsns` allows listing the namespaces visible on the system.

10. A namespace lives as long as there is a reference to it.

11. A namespace can be kept alive by a process, an open file, or a bind mount.

12. Network namespaces named with `ip netns` rely on references in `/run/netns`.

13. `/proc` is essential for inspecting namespaces.

14. In a PID namespace, it is necessary to remount `/proc` to get a consistent view.

15. Namespaces isolate views but do not automatically limit resources.

---

# Chapter 2 Conclusion

We have studied the general architecture of Linux namespaces.

We now know that a process simultaneously belongs to multiple namespaces, and we can observe these memberships with `/proc/<PID>/ns`. We have understood that namespaces are inherited by default, but can be created or modified using mechanisms like `clone`, `unshare`, and `setns`.

We have also introduced the practical tools `unshare`, `nsenter`, `lsns`, and `ip netns`, which allow us to create, list, and join namespaces.

In the next chapter, we will detail precisely the tools for manipulating namespaces. We will see how to use them properly, what options to know, and how to avoid common errors when performing manual manipulations.

---

## Supplement 2026 — `clone3()`, Namespace FDs, and `pidfd`

The historical presentation of the API remains correct, but modern tools push more toward reasoning with **file descriptors** rather than simple PIDs. `clone3()` provides a structured and extensible interface for process creation. `setns()` works on a descriptor referencing a namespace, and pidfds allow designating a process without relying solely on a PID that might be reused.

For daily administration, we mainly use `unshare(1)`, `nsenter(1)`, and `lsns(8)`. For a runtime or low-level tool, understanding namespace FDs, `nsfs`, and pidfds helps avoid several common races related to `/proc/<PID>`.

---

# Chapter 3 — Namespace Manipulation Tools

## Chapter Objectives

In this chapter, we study the practical tools that allow us to create, observe, and join Linux namespaces.

In the previous chapter, we saw that a process simultaneously belongs to multiple namespaces, observable in:

```bash
/proc/<PID>/ns
```

We will now manipulate these namespaces concretely with system commands.

By the end of this chapter, we know:

- how to use `unshare` to create new namespaces;
- how to use `nsenter` to enter the namespaces of an existing process;
- how to use `lsns` to list active namespaces;

- use `ip netns` to manipulate named network namespaces;

- understand the role of `/proc/<PID>/ns`;

- avoid common pitfalls, especially with the PID namespace and `/proc`;

- connect these tools to containers.

---

# 3.1. Overview of Tools

**Why do we need tools?**

Namespaces are kernel objects. We don't manipulate them directly as regular files.

To use them, we need tools that call the appropriate kernel mechanisms:

- `clone` to create a new process in one or more new namespaces;
- `unshare` to detach a process from certain namespaces;
- `setns` to join an existing namespace.

In practice, we mostly use commands already available on most Linux distributions.

---

**Main Tools.**

We will study the following tools:

| Tool | Role |
| --- | --- |
| `unshare` | create a shell or command in new namespaces |
| `nsenter` | enter the namespaces of an existing process |
| `lsns` | list visible namespaces |
| `ip netns` | create and manage named network namespaces |
| `ip` | configure interfaces, routes, and network namespaces |
| `mount` | manipulate mounts in a mount namespace |
| `findmnt` | observe mount points |
| `ps` | observe processes in a PID namespace |
| `capsh` | observe capabilities |
| `newuidmap` / `newgidmap` | configure UID/GID mappings for user namespaces |

These tools are not all at the same level: some create namespaces, others observe or configure them.

---

# 3.2. `unshare`

**Role of `unshare`.**

The `unshare` command runs a program after creating one or more new namespaces.

Its general form is:

```bash
unshare [options] commande
```

Example:

```bash
unshare --uts bash
```

This command runs a `bash` shell in a new UTS namespace.

In this shell, we can change the hostname without affecting the host's hostname.

---

**Main Options.**

The most important options are:

| Option | Namespace created |
| --- | --- |
| `--uts` | UTS namespace |
| `--pid` | PID namespace |
| `--mount` | mount namespace |
| `--net` | network namespace |
| `--ipc` | IPC namespace |
| `--user` | user namespace |
| `--cgroup` | cgroup namespace |
| `--time` | time namespace |
| `--fork` | run the command in a child process |
| `--mount-proc` | mount `/proc` in the new namespace |
| `--map-root-user` | map the current user as root in the user namespace |

We often use multiple options together.

---

**Create a UTS Namespace.**

Simple example:

```bash
hostname
unshare --uts bash
hostname ns-demo
hostname
exit
hostname
```

Interpretation:

1. We display the host's hostname.
2. We run a shell in a new UTS namespace.
3. We change the hostname within this namespace.
4. We verify that the hostname has changed in the isolated shell.
5. We exit.
6. We verify that the host's hostname has not changed.

The UTS namespace is therefore an excellent first example, as it is simple and visible.

---

**Create a PID Namespace.**

The PID namespace requires special attention.

Correct command:

```bash
unshare --fork --pid --mount-proc bash
```

In the resulting shell:

```bash
echo $$
ps aux
cat /proc/1/comm
```

We typically observe that the launched shell is PID 1 in the new namespace.

Why do we use `--fork`?

Because the new PID namespace applies to the children of the process that creates it. The `unshare` process itself does not become PID 1 directly in this new namespace.

Why do we use `--mount-proc`?

Because `/proc` must reflect the current PID namespace. Without proper remounting of `/proc`, commands like `ps` may display inconsistent views.

We note:

```text
Pour manipuler un namespace PID proprement avec un shell :
unshare --fork --pid --mount-proc bash
```

---

**Create a Mount Namespace.**

We can create a mount namespace:

```bash
unshare --mount bash
```

In this shell, we can mount a temporary filesystem:

```bash
mkdir -p /tmp/ns-mount-test
mount -t tmpfs tmpfs /tmp/ns-mount-test
findmnt /tmp/ns-mount-test
```

Then we exit:

```bash
exit
```

From the host:

```bash
findmnt /tmp/ns-mount-test
```

According to the propagation of mounts, the mount may not be visible outside the namespace.

However, on some distributions, mount propagation can create surprises. That is why we will study the concepts of `shared`, `private`, `slave`, and `unbindable` in the chapter on namespace mounts.

---

**Create a network namespace.**

We launch:

```bash
unshare --net bash
```

In this shell:

```bash
ip addr
```

We typically see only the loopback interface:

```text
lo
```

It can be disabled. We can enable it:

```bash
ip link set lo up
ip addr
```

This network namespace is isolated:

- it has its own interfaces;
- it has its own routes;
- it has its own sockets;
- it has its own network table.

However, it does not automatically have access to the external network. For that, we must configure a `veth` pair, routes, and possibly NAT.

---

**Create a user namespace.**

We can create a user namespace:

```bash
unshare --user --map-root-user bash
```

In this shell:

```bash
id
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

We can see:

```text
uid=0(root) gid=0(root)
```

But this does not mean we are root on the host.

We are root within the user namespace.

The mapping might look like:

```text
         0       1000          1
```

This means:

```text
UID 0 dans le namespace → UID 1000 sur l’hôte
taille de plage : 1
```

This mechanism is essential for rootless containers.

---

**Combine multiple namespaces.**

We can combine multiple isolations:

```bash
unshare --fork --pid --mount --uts --ipc --mount-proc bash
```

In this shell, we can verify:

```bash
ls -l /proc/$$/ns
hostname
ps aux
```

We have an environment closer to a container, although it still lacks:

- a proper isolated root filesystem;
- network configuration;
- cgroups;
- fine-grained capability management;
- seccomp restrictions;
- a security policy.

---

# 3.3. `nsenter`

**Role of `nsenter`.**

`nsenter` allows entering the namespaces of an existing process.

The general form is:

```bash
nsenter --target <PID> [options] commande
```

Example:

```bash
sudo nsenter --target 1234 --net bash
```

This command launches a shell within the network namespace of process `1234`.

---

**Main options.**

|Option|Effect|
|---|---|
|`--mount`|enter the mount namespace|
|`--uts`|enter the UTS namespace|
|`--ipc`|enter the IPC namespace|
|`--net`|enter the network namespace|
|`--pid`|enter the PID namespace|
|`--user`|enter the user namespace|
|`--cgroup`|enter the cgroup namespace|
|`--time`|enter the time namespace|
|`--target <PID>`|process whose namespaces we want to join|

We can enter multiple namespaces simultaneously.

---

**Enter a network namespace.**

Assume a process `1234` is in an isolated network namespace.

We can do:

```bash
sudo nsenter --target 1234 --net bash
```

In this shell:

```bash
ip addr
ip route
ss -tulpen
```

We observe the network stack as seen by the target process.

This is very useful for diagnosing an isolated container or service.

---

**Enter multiple namespaces.**

To enter a more complete environment:

```bash
sudo nsenter --target 1234 --mount --uts --ipc --net --pid bash
```

In this shell, we see part of the target process's environment.

Note: Entering the PID namespace with `nsenter` does not always immediately change the perception of all PIDs for the already launched shell. The exact behavior depends on the use of `--fork` and the child process launched. In practice, for a more consistent experience, we can use:

```bash
sudo nsenter --target 1234 --mount --uts --ipc --net --pid --fork bash
```

---

**Usage with Docker containers.**

To find the main PID of a Docker container:

```bash
docker inspect --format '{{.State.Pid}}' <nom_ou_id_conteneur>
```

Then:

```bash
sudo nsenter --target <PID> --mount --uts --ipc --net --pid --fork bash
```

This allows entering the container's environment, even if the image does not necessarily contain the usual debugging tools.

We use this technique with caution, as we are intervening from the host into the container's environment.

---

# 3.4. `lsns`

**Role of `lsns`.**

`lsns` lists the namespaces visible on the system.

Simple command:

```bash
lsns
```

Typical output:

```text
        NS TYPE   NPROCS   PID USER COMMAND
4026531834 time      120     1 root /sbin/init
4026531835 cgroup    120     1 root /sbin/init
4026531836 pid       120     1 root /sbin/init
4026531837 user      120     1 root /sbin/init
4026531838 uts       120     1 root /sbin/init
4026531839 ipc       120     1 root /sbin/init
4026531840 net       120     1 root /sbin/init
4026531841 mnt       120     1 root /sbin/init
```

---

**Main columns.**

| Column | Meaning |
|---|---|
| `NS` | namespace identifier |
| `TYPE` | namespace type |
| `NPROCS` | number of associated processes |
| `PID` | a PID associated with the namespace |
| `USER` | user of the displayed process |
| `COMMAND` | associated command |

`lsns` allows for quickly identifying the namespaces present, especially those created by containers.

---

**Filter by type.**

We can filter by type:

```bash
lsns -t pid
lsns -t net
lsns -t mnt
lsns -t uts
lsns -t user
```

Example:

```bash
lsns -t net
```

lists the network namespaces.

This is very useful when we want to understand how many isolated network environments exist on a machine.

---

**View namespaces of a specific process.**

We can combine `lsns` with `/proc`.

For a given PID:

```bash
ls -l /proc/<PID>/ns
```

Then compare with:

```bash
lsns
```

The goal is to understand where the process resides within the system's namespace hierarchy.

---

# 3.5. `ip netns`

**Role of `ip netns`.**

`ip netns` is specialized for network namespaces.

It allows creating named network namespaces.

Create a namespace:

```bash
sudo ip netns add ns1
```

List:

```bash
ip netns list
```

Execute a command within the namespace:

```bash
sudo ip netns exec ns1 ip addr
```

Delete:

```bash
sudo ip netns delete ns1
```

---

**Where are named namespaces stored?.**

References are generally visible in:

```bash
/run/netns
```

We can look at:

```bash
ls -l /run/netns
```

These files serve as references to the network namespace.

As long as this reference exists, the namespace can remain active.

---

**Create a network namespace and enable loopback.**

We create:

```bash
sudo ip netns add ns1
```

We observe:

```bash
sudo ip netns exec ns1 ip addr
```

We enable loopback:

```bash
sudo ip netns exec ns1 ip link set lo up
```

We verify:

```bash
sudo ip netns exec ns1 ip addr
```

Then we delete:

```bash
sudo ip netns delete ns1
```

This exercise shows that a network namespace often starts with a minimal network stack.

---

**Difference between `unshare --net` and `ip netns`.**

`unshare --net` creates a network namespace for a launched process.

`ip netns add` creates a named network namespace with a persistent reference in `/run/netns`.

We can summarize:

```text
unshare --net  → pratique pour lancer un shell ou une commande isolée
ip netns       → pratique pour créer des namespaces réseau nommés et réutilisables
```

For network labs, `ip netns` is often more convenient.

---

# 3.6. `ip` for configuring network namespaces

**Why `ip` is indispensable.**

Creating a network namespace is not enough.

We often need to configure:

- interfaces;
- IP addresses;
- routes;
- virtual links;
- bridges;
- NAT;
- firewall rules.

The main tool is:

```bash
ip
```

---

**Create a `veth` pair.**

A `veth` pair is like a virtual cable between two interfaces.

We create:

```bash
sudo ip link add veth-host type veth peer name veth-ns
```

We obtain two linked interfaces:

```text
veth-host <── câble virtuel ──> veth-ns
```

What enters one side exits the other.

---

**Place an interface in a namespace.**

We create a namespace:

```bash
sudo ip netns add ns1
```

We place one end inside:

```bash
sudo ip link set veth-ns netns ns1
```

We configure the host:

```bash
sudo ip addr add 10.0.0.1/24 dev veth-host
sudo ip link set veth-host up
```

We configure the namespace:

```bash
sudo ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth-ns
sudo ip netns exec ns1 ip link set veth-ns up
sudo ip netns exec ns1 ip link set lo up
```

We test:

```bash
ping -c 3 10.0.0.2
```

From the namespace:

```bash
sudo ip netns exec ns1 ping -c 3 10.0.0.1
```

We have created a network communication between the host and an isolated namespace.

---

# 3.7. `mount` and `findmnt`

**Role of `mount`.**

The mount namespace controls the view of mount points.

We use `mount` to create or modify mounts.

Example:

```bash
unshare --mount bash
mkdir -p /tmp/mnt-test
mount -t tmpfs tmpfs /tmp/mnt-test
mount | grep mnt-test
```

---

**Role of `findmnt`.**

`findmnt` allows observing mounts in a more readable way:

```bash
findmnt
findmnt /tmp/mnt-test
findmnt /proc
```

We often use it to check if a mount exists in the current namespace.

---

**Mount propagation.**

A common pitfall is mount propagation.

Depending on the configuration, a mount created in a namespace may be propagated elsewhere.

To avoid this in labs, we can make mounts private:

```bash
mount --make-rprivate /
```

We will detail this point in the chapter on the mount namespace.

For now, we note that the mount namespace cannot be properly understood without the concept of propagation.

---

# 3.8. `ps` and the PID namespace

**Why `ps` can be misleading.**

`ps` reads information from `/proc`.

If we create a PID namespace without mounting `/proc`, `ps` may display host processes instead of those in the namespace.

Bad pedagogical example:

```bash
unshare --fork --pid bash
ps aux
```

Better example:

```bash
unshare --fork --pid --mount-proc bash
ps aux
```

We see a consistent list with the PID namespace.

---

**Check PID 1.**

In the isolated shell:

```bash
echo $$
cat /proc/1/comm
ps aux
```

We must understand that the PID 1 of the namespace can be our shell.

This point is central to understanding containers.

In a container, the main process is often PID 1 in its PID namespace.

---

# 3.9. `capsh` and capabilities

**Why discuss capabilities in a chapter about tools?**

Namespaces alone are insufficient to understand privileges.

A process can be in an isolated namespace, but its permissions also depend on capabilities.

We can display capabilities with:

```bash
capsh --print
```

If `capsh` is not installed, it may be provided by a package like `libcap2-bin` on Debian/Ubuntu.

---

**Read capabilities from `/proc`.**

We can also read:

```bash
grep Cap /proc/$$/status
```

Possible output:

```text
CapInh:  0000000000000000
CapPrm:  000001ffffffffff
CapEff:  000001ffffffffff
CapBnd:  000001ffffffffff
CapAmb:  0000000000000000
```

These values are in hexadecimal.

They describe inheritable, permitted, effective, bounding, and ambient capabilities.

We will explore this further in the chapter on security and capabilities.

---

# 3.10. `newuidmap` and `newgidmap`

**Why do these tools exist?**

User namespaces use UID/GID mappings.

For mappings wider than the current user's scope, we need subordinate ranges defined in:

```bash
/etc/subuid
/etc/subgid
```

The tools:

```bash
newuidmap
newgidmap
```

allow us to configure these mappings in a controlled manner.

They are used by tools like Podman rootless, Buildah, or certain rootless runtimes.

---

**Observe the mappings.**

In a user namespace:

```bash
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

Simple example:

```text
         0       1000          1
```

Example with a wider range:

```text
         0     100000      65536
```

This means internal namespace UIDs are mapped to a subordinate UID range on the host.

---

**Why is this important?**

This mechanism allows having `root` inside the container without granting real root privileges on the host.

This is essential for rootless containers.

But it also introduces complexity:

- file permissions;
- mounted volumes;
- unexpected UID/GID;
- issues with bind mounts;
- interaction with network file systems.

We will study this more precisely in the chapter on user namespaces.

---

# 3.11. Typical toolchain for container diagnostics

**Find the process.**

With Docker:

```bash
docker ps
docker inspect --format '{{.State.Pid}}' <container>
```

With any process:

```bash
ps aux | grep <nom>
```

---

**Observe its namespaces.**

```bash
sudo ls -l /proc/<PID>/ns
```

Compare with the host:

```bash
ls -l /proc/1/ns
```

We see which namespaces differ.

---

**Enter its namespaces.**

```bash
sudo nsenter --target <PID> --mount --uts --ipc --net --pid --fork bash
```

Then diagnose:

```bash
hostname
ps aux
ip addr
mount
cat /proc/1/cgroup
```

We get a view close to that of the container.

---

**Check resource limits.**

Namespaces alone are insufficient.

We also look at cgroups:

```bash
cat /proc/1/cgroup
```

For cgroups v2:

```bash
cat /sys/fs/cgroup/memory.current 2>/dev/null
cat /sys/fs/cgroup/memory.max 2>/dev/null
cat /sys/fs/cgroup/cpu.max 2>/dev/null
```

We connect this to the cgroups course.

---

# 3.12. Common pitfalls with tools

**Overlooking permissions.**

Some commands require administrative rights:

```bash
unshare --net bash
ip link add ...
nsenter --target <PID> --net bash
mount -t tmpfs ...
```

Depending on the distribution and configuration, a non-privileged user may create certain namespaces, particularly user namespaces, but not all.

---

**Forgetting `--fork` with a PID namespace.**

Command to avoid for beginners:

```bash
unshare --pid bash
```

Recommended command:

```bash
unshare --fork --pid --mount-proc bash
```

The PID namespace has a particular semantics: children enter the new namespace.

---

**Forgetting to mount `/proc`.**

Without a consistent `/proc`, tools like `ps` may lie or display the host view.

We use:

```bash
--mount-proc
```

with `unshare`.

---

**Confusing a named network namespace with a running process.**

A network namespace created by:

```bash
sudo ip netns add ns1
```

It can exist thanks to a reference in `/run/netns`, even if no process is running inside it.

This is different from a namespace created solely for a process with `unshare --net`.

---

**Believing that `nsenter` creates isolation.**

`nsenter` does not create a new namespace.

It enters an existing namespace.

To create, we instead use:

```bash
unshare
ip netns add
```

To join, we use:

```bash
nsenter
ip netns exec
```

---

# 3.14. What We Need to Remember

We retain the following points:

1. `unshare` is used to create new namespaces for a command.

2. `nsenter` is used to enter the namespaces of an existing process.

3. `lsns` is used to list visible namespaces.

4. `ip netns` is used to manipulate named network namespaces.

5. `ip` is indispensable for configuring interfaces and routes within network namespaces.

6. `mount` and `findmnt` are essential for understanding mount namespaces.

7. `ps` depends on `/proc`, so `/proc` must be consistent with the PID namespace.

8. `capsh` and `/proc/<PID>/status` allow observing capabilities.

9. `newuidmap` and `newgidmap` are used for advanced user namespace mappings.

10. The PID namespace often requires `--fork`.

11. For a PID namespace, we often use `--mount-proc`.

12. `nsenter` does not create isolation; it joins an existing isolation.

13. Named network namespaces persist thanks to references in `/run/netns`.

14. Namespace tools are powerful but require great caution.

---

# Chapter 3 Conclusion

We have studied the main tools that allow us to manipulate Linux namespaces.

We now know how to create namespaces with `unshare`, observe them with `lsns` and `/proc/<PID>/ns`, join them with `nsenter`, and manipulate network namespaces with `ip netns`.

We have also seen several important pitfalls: the role of `--fork` with the PID namespace, the need to remount `/proc`, the difference between creating and joining a namespace, and the difference between a temporary network namespace and a named network namespace.

In the next chapter, we begin a detailed study of namespaces one by one, starting with the UTS namespace, which isolates the hostname and domainname.

---

# Chapter 4 — UTS Namespace

## Chapter Objectives

In this chapter, we study the UTS namespace.

The UTS namespace is one of the simplest namespaces to understand. It allows isolating two system information:

- the hostname;

- the domainname, also known as the NIS domain name in some historical contexts.

By the end of this chapter, we will be able to:

- explain the role of the UTS namespace;

- understand why the hostname can differ in a container;

- create a UTS namespace with `unshare`;

- modify the hostname within an isolated namespace;

- compare the UTS namespaces of two processes;

- link it to Docker, Podman, and Kubernetes;

- understand the limitations of this isolation.

---

# 4.1. What Is the UTS Namespace?

**Definition.**

The UTS namespace isolates the visible system identity to a process.

Concretely, it primarily isolates:

```text
hostname
domainname
```

The hostname corresponds to the machine name as seen by processes.

We can read it with:

```bash
hostname
```

or:

```bash
cat /proc/sys/kernel/hostname
```

On a standard machine, this might give:

```text
serveur-prod-01
```

In a container, it might give something different, for example:

```text
b7f3c2a91d4e
```

This does not mean the container has its own kernel. It means it has a different UTS view.

---

**Origin of the UTS Name.**

UTS historically comes from "UNIX Time-Sharing System".

Today, in the context of Linux namespaces, we mainly retain that the UTS namespace isolates the machine name.

Do not confuse it with the time namespace, which concerns certain clocks.

The UTS namespace is not used to manage time. It is used to isolate the visible system identity.

---

# 4.2. The Hostname

**Reading the Hostname.**

We can read the hostname with:

```bash
hostname
```

Example:

```text
machine-hote
```

We can also read:

```bash
cat /proc/sys/kernel/hostname
```

These two commands normally give the active hostname of the current UTS namespace.

This means that if we are in an isolated UTS namespace, we see the hostname of that namespace, not necessarily the host's hostname.

---

**Modify the hostname.**

On a standard system, the hostname can be modified with:

```bash
sudo hostname nouveau-nom
```

or, on a system with systemd:

```bash
sudo hostnamectl set-hostname nouveau-nom
```

But in an isolated UTS namespace, modifying the hostname only changes the view of the namespace.

This is precisely what we want to experiment with.

---

**Active hostname and persistent configuration.**

We distinguish two things:

```text
hostname actif
configuration persistante du hostname
```

The active hostname can be read in:

```bash
cat /proc/sys/kernel/hostname
```

The persistent configuration depends on the distribution. On many distributions, it is located in:

```bash
/etc/hostname
```

But in a container, this distinction may be different, as the hostname is often injected at startup by the runtime.

We note:

```text
Le namespace UTS isole le hostname actif vu par les processus.
Il ne crée pas à lui seul une configuration persistante complète.
```

---

# 4.3. The domainname

**Read the domainname.**

The UTS namespace also isolates the domainname.

We can read it with:

```bash
domainname
```

or:

```bash
cat /proc/sys/kernel/domainname
```

On many modern machines, we can obtain:

```text
(none)
```

or an empty value depending on the tools and distributions.

The domainname here is historically linked to the NIS/YP domain, not necessarily to the machine's full DNS name.

---

**Do not confuse with DNS.**

The UTS namespace domainname is not necessarily the DNS domain used for name resolution.

For example, a machine might have:

```text
hostname : serveur1
domainname UTS : (none)
nom DNS complet : serveur1.example.org
```

DNS resolution depends rather on files and services such as:

```text
/etc/hosts
/etc/resolv.conf
systemd-resolved
DNS externe
```

Therefore, the UTS namespace alone is not sufficient to isolate all name resolution configuration.

---

# 4.4. Observe the UTS namespace of a process

**With `/proc/<PID>/ns/uts`.**

Like other namespaces, the UTS namespace of a process is visible in:

```bash
/proc/<PID>/ns/uts
```

For our current shell:

```bash
readlink /proc/$$/ns/uts
```

Possible output:

```text
uts:[4026531838]
```

For PID 1:

```bash
readlink /proc/1/ns/uts
```

If the two values are identical, our shell and PID 1 share the same UTS namespace.

---

**Compare two processes.**

We can compare:

```bash
echo "Shell courant : $(readlink /proc/$$/ns/uts)"
echo "PID 1         : $(readlink /proc/1/ns/uts)"
```

Example:

```text
Shell courant : uts:[4026531838]
PID 1         : uts:[4026531838]
```

This means that the two processes share the same UTS namespace.

If we see:

```text
Shell courant : uts:[4026532500]
PID 1         : uts:[4026531838]
```

this means that the current shell is in a different UTS namespace than PID 1.

---

# 4.5. Create a UTS namespace with `unshare`

**Simple experiment.**

We start by displaying the host's hostname:

```bash
hostname
readlink /proc/$$/ns/uts
```

Example:

```text
machine-hote
uts:[4026531838]
```

We then create a new UTS namespace:

```bash
unshare --uts bash
```

In this new shell:

```bash
readlink /proc/$$/ns/uts
hostname
```

We should see a different UTS identifier, but the initial hostname may still be the same.

The namespace is different, but it was initialized with a copy of the existing value.

---

**Modify the hostname in the namespace.**

In the isolated shell:

```bash
hostname ns-uts-demo
hostname
cat /proc/sys/kernel/hostname
```

We get:

```text
ns-uts-demo
```

We exit:

```bash
exit
```

Then, on the host:

```bash
hostname
cat /proc/sys/kernel/hostname
```

We regain the host's hostname.

Conclusion:

```text
Le hostname a changé dans le namespace UTS isolé.
Le hostname de l’hôte n’a pas été modifié.
```

---

**Why does this work?**

When we do:

```bash
unshare --uts bash
```

the new shell no longer shares the UTS namespace of its parent.

It receives a new instance of the UTS namespace.

This instance initially contains the same values, but they can then evolve separately.

We therefore have:

```text
avant unshare :
shell et hôte partagent le même namespace UTS

après unshare :
shell isolé et hôte ont deux namespaces UTS différents
```

---

# 4.6. Required permissions

**Creating a UTS namespace.**

Depending on the distribution and kernel configuration, creating a UTS namespace may require privileges.

The following command may fail:

```bash
unshare --uts bash
```

Possible error:

```text
unshare: unshare failed: Operation not permitted
```

In this case, we may need administrative rights:

```bash
sudo unshare --uts bash
```

Or we can use a combined user namespace, depending on the configuration:

```bash
unshare --user --map-root-user --uts bash
```

---

**Modify the hostname.**

Modifying the hostname normally requires the capability:

```text
CAP_SYS_ADMIN
```

in the user namespace that governs the UTS namespace.

This means an unprivileged user cannot always modify the hostname directly.

However, in a user namespace with root mapping:

```bash
unshare --user --map-root-user --uts bash
```

we can sometimes be `root` within the namespace and have the necessary capabilities inside that context.

We check:

```bash
id
hostname ns-demo
```

If this works, the change remains limited to the created UTS namespace.

---

# 4.9. Link with `/proc`

**Reading the hostname via `/proc`.**

The active hostname of the current UTS namespace is visible in:

```bash
cat /proc/sys/kernel/hostname
```

In an isolated UTS namespace:

```bash
unshare --uts bash
hostname ns-proc-demo
cat /proc/sys/kernel/hostname
```

We see:

```text
ns-proc-demo
```

After `exit`, on the host:

```bash
cat /proc/sys/kernel/hostname
```

We return to the host's hostname.

---

**Reading the UTS namespace via `/proc/<PID>/ns`.**

We can see the current UTS namespace:

```bash
readlink /proc/$$/ns/uts
```

In two different terminals, we can compare the values.

In a UTS namespace created with `unshare`, the identifier changes.

---

**`/proc/sys/kernel/hostname` depends on the namespace.**

This is an important point.

The path:

```bash
/proc/sys/kernel/hostname
```

is the same, but its content depends on the UTS namespace of the process reading it.

We can therefore have:

```text
même chemin
contenu différent selon le namespace
```

This is an excellent illustration of the namespace concept.

---

# 4.11. Limitations of the UTS namespace

**It does not isolate the network.**

Changing the hostname does not create a new network stack.

To isolate interfaces, routes, ports, and sockets, we need a network namespace.

The UTS namespace only modifies the visible system identity.

---

**It does not isolate the filesystem.**

The UTS namespace does not change the file system hierarchy.

Even if the hostname differs, processes can still see the same files if the mount namespace is not isolated.

To isolate mounts, we need a mount namespace.

---

**It does not isolate processes.**

The UTS namespace does not modify the visible process table.

To isolate PIDs, we need a PID namespace.

Example:

```bash
unshare --uts bash
ps aux
```

We still see processes from the same PID namespace as the parent.

---

**It does not limit any resources.**

The UTS namespace does not limit:

- CPU;
- memory;
- number of processes;
- disk I/O;
- network.

To limit resources, we need cgroups.

---

# 4.12. Use cases for the UTS namespace

**Giving an identity to a container.**

The primary use case is simple: giving a dedicated hostname to an isolated environment.

A container can thus believe it is named:

```text
app-frontend-1
```

while the host is named:

```text
node-prod-42
```

This helps applications, logs, and system tools maintain a consistent identity.

---

**Testing and temporary environments.**

We can test applications that read the hostname without modifying the host.

Example:

```bash
unshare --uts bash
hostname test-env
./application
```

The application sees `test-env`, but the host remains unchanged.

---

**Training and demonstration.**

The UTS namespace is ideal for introducing namespaces because:

- it is simple;
- it produces an immediate visible effect;
- it requires no network configuration;
- it clearly illustrates the concept of isolated views.

---

# 4.13. Common pitfalls

**Believing the DNS hostname changes automatically.**

Changing the hostname with:

```bash
hostname ns-demo
```

does not necessarily modify:

- `/etc/hosts`;
- `/etc/resolv.conf`;
- DNS entries;
- Kubernetes services;
- TLS certificates;
- application configurations.

The system hostname is one thing. DNS resolution is another.

---

**Believing the container has its own kernel.**

A different hostname does not mean we have a different kernel.

In a container:

```sh
hostname
uname -a
```

The hostname can be container-specific, but `uname -a` shows the host's kernel.

We note:

```text
Le namespace UTS isole l’identité visible.
Il ne virtualise pas le noyau.
```

---

**Forgetting permissions.**

If:

```bash
unshare --uts bash
```

or:

```bash
hostname ns-demo
```

fails with:

```text
Operation not permitted
```

This indicates a permissions or capabilities issue.

We can test with:

```bash
sudo unshare --uts bash
```

Or, depending on the configuration:

```bash
unshare --user --map-root-user --uts bash
```

---

# 4.15. What We Need to Remember

We retain the following points:

1. The UTS namespace isolates the hostname and domainname.

2. It does not create a new kernel.

3. It does not modify the network, processes, or mounts by itself.

4. The active hostname is visible with `hostname` and `/proc/sys/kernel/hostname`.

5. The UTS namespace of a process is visible with `/proc/<PID>/ns/uts`.

6. Two processes share the same UTS namespace if `readlink /proc/<PID>/ns/uts` returns the same value.

7. `unshare --uts bash` allows creating a new UTS namespace.

8. Modifying the hostname within this namespace does not change the host's hostname.

9. Docker and Podman use the UTS namespace to provide a unique hostname for containers.

10. Kubernetes also configures a pod identity, but adds a DNS layer and orchestration.

11. Changing the hostname does not automatically update DNS resolution.

12. Permissions and capabilities can prevent the creation or modification of the UTS namespace.

13. The UTS namespace is simple, but perfectly illustrates the concept of isolated views.

---

# Chapter 4 Conclusion

We have studied the UTS namespace, one of the simplest and most pedagogical namespaces.

We now know that it allows isolating the hostname and domainname of a group of processes. We have seen how to create a UTS namespace with `unshare`, how to observe its identifier with `/proc/<PID>/ns/uts`, how to modify the hostname within an isolated view, and how to enter this namespace with `nsenter`.

Most importantly, we retain that the UTS namespace does not create a virtual machine. It does not change the kernel, the network stack, visible processes, or available resources. It only isolates a part of the system identity.

In the next chapter, we study the PID namespace, much more central for containers, as it allows a process to be PID 1 in its own environment.

---

# Chapter 5 — PID Namespace

## Chapter Objectives

In this chapter, we study the PID namespace.

The PID namespace is one of the most important namespaces for understanding containers. It isolates process numbering and visibility. Thanks to it, a process can be seen as `PID 1` within an isolated environment, while having a different PID on the host.

By the end of this chapter, we will be able to:

- Explain the role of the PID namespace;

- Understand that a process can have multiple PIDs depending on the namespace of observation;

- Create a PID namespace with `unshare`;

- Understand why `--fork` is necessary;

- Understand why we must remount `/proc`;

- Explain the particular role of PID 1;

- Identify issues related to signals and zombie processes;

- Connect the concepts to Docker, Podman, and Kubernetes.

---

# 5.1. Why Isolate PIDs?

**The Process Visibility Problem.**

On a standard Linux machine, we can list processes with:

```bash
ps aux
```

We then see the system processes:

```text
root           1  ...  /sbin/init
root         512  ...  systemd-journald
user        2042  ...  bash
user        2101  ...  firefox
```

In a container, we generally do not want the application to see all processes on the host.

We want it to see only the processes within its environment.

The PID namespace enables this isolation.

---

**The Principle.**

The PID namespace isolates the view of process identifiers.

This means a process can have:

- a PID in the host namespace;

- another PID in a child namespace;

- potentially yet another PID in a deeper namespace.

We can therefore have a situation like:

```text
Vue depuis l’hôte :
PID 24531 -> processus node

Vue depuis le conteneur :
PID 1 -> même processus node
```

This is the same actual process, but it is viewed with different identifiers depending on which namespace we observe it from.

# 5.2. Observing the current PID namespace

**With `/proc/<PID>/ns/pid`.**

We can observe the PID namespace of our current shell:

```bash
readlink /proc/$$/ns/pid
```

Example:

```text
pid:[4026531836]
```

We can compare it with process 1:

```bash
readlink /proc/1/ns/pid
```

If the values are identical, our shell and PID 1 share the same PID namespace.

---

**Comparing multiple processes.**

We can compare two processes:

```bash
pid_a=$$
pid_b=1

readlink /proc/$pid_a/ns/pid
readlink /proc/$pid_b/ns/pid
```

Same value:

```text
pid:[4026531836]
pid:[4026531836]
```

The processes share the same PID namespace.

Different values:

```text
pid:[4026532501]
pid:[4026531836]
```

The processes are in different PID namespaces.

---

# 5.3. Creating a PID namespace with `unshare`

**First correct command.**

To create a PID namespace in a pedagogical way, we use:

```bash
unshare --fork --pid --mount-proc bash
```

In the resulting shell, we run:

```bash
echo $$
ps aux
cat /proc/1/comm
readlink /proc/$$/ns/pid
```

We must observe that our shell is seen as `PID 1` in this new namespace.

---

**Why use `--fork`?.**

The PID namespace has an important characteristic.

When a process creates a new PID namespace, it is not the process itself that becomes PID 1 in the new namespace. Instead, its children enter the new namespace.

This is why we use:

```bash
--fork
```

With:

```bash
unshare --fork --pid bash
```

`unshare` creates a child, and this child becomes the first process in the new PID namespace.

We note:

```text
Pour créer un namespace PID utilisable en shell, nous utilisons presque toujours --fork.
```

---

**Why use `--mount-proc`?.**

Commands like `ps` read information from `/proc`.

If we create a new PID namespace without remounting `/proc`, we might get an inconsistent view.

Example to avoid for beginners:

```bash
unshare --fork --pid bash
ps aux
```

The shell is in a new PID namespace, but `/proc` may still reflect the old mount environment.

The correct form is:

```bash
unshare --fork --pid --mount-proc bash
```

`--mount-proc` mounts a `/proc` adapted to the new PID namespace.

We note:

```text
Namespace PID isolé + /proc non remonté = diagnostic souvent trompeur.
```

---

# 5.4. PID 1 in a PID namespace

**A special process.**

In each PID namespace, there exists a process seen as `PID 1`.

This process has a special role.

On a standard system, PID 1 is often:

```text
systemd
```

or another initialization system.

In a container, PID 1 can be:

```text
node
python
nginx
bash
tini
```

We can observe this with:

```bash
cat /proc/1/comm
```

---

**Why is PID 1 important?.**

PID 1 has particular responsibilities:

- it receives certain signals differently;
- it must reap terminated child processes;
- it becomes the parent of orphaned processes;
- it influences the proper shutdown of a container;
- it can accumulate zombies if it doesn't manage its children correctly.

In a container, if our application is directly PID 1, it must handle these aspects correctly.

---

**Simple example.**

We run:

```bash
unshare --fork --pid --mount-proc bash
```

In the shell:

```bash
echo $$
cat /proc/1/comm
ps -ef
```

We can see that `bash` is PID 1.

Example:

```text
UID        PID  PPID  CMD
root         1     0  bash
root        10     1  ps -ef
```

Here, `bash` is the first process in the namespace.

---

# 5.5. Zombie processes and the role of PID 1

**What is a zombie process?.**

A zombie process is a terminated process whose parent has not yet collected its exit status.

We can see them with:

```bash
ps -eo pid,ppid,state,comm | awk '$3=="Z"'
```

A zombie consumes almost no memory but still occupies an entry in the process table.

---

**Why does this concern containers?.**

In a container, if the PID 1 process launches children and doesn't reap them correctly, zombies can accumulate.

This happens especially when an application isn't designed to play the role of an init process.

Conceptual example:

```text
PID 1 : application
  ├── enfant A terminé mais non récolté -> zombie
  ├── enfant B terminé mais non récolté -> zombie
  └── enfant C terminé mais non récolté -> zombie
```

On a standard system, `systemd` or an init plays this role. In a minimal container, this role might be missing.

---

**Using a minimal init.**

To avoid this problem, we sometimes use a minimal init such as:

```text
tini
dumb-init
```

With Docker, we can use:

```bash
docker run --init ...
```

Docker then adds a small init process as PID 1 of the container.

This process is particularly responsible for transmitting signals and collecting child processes.

---

# 5.6. Signals and PID 1

**Unix signals.**

Signals allow a process to be asked to react.

Examples:

|Signal|Common role|
|---|---|
|`SIGTERM`|request a clean shutdown|
|`SIGKILL`|immediate termination|
|`SIGINT`|keyboard interruption|
|`SIGHUP`|terminal reload or close|
|`SIGCHLD`|notification of child termination|

We send a signal with:

```bash
kill -TERM <PID>
```

or:

```bash
kill <PID>
```

which sends `SIGTERM` by default.

---

**PID 1 and signal handling.**

PID 1 has a special behavior: some signals that would normally terminate a process can be ignored if the PID 1 process has not explicitly set up a handler.

In a container, this can cause issues:

```text
docker stop envoie SIGTERM
l’application PID 1 ne le gère pas correctement
le conteneur ne s’arrête pas proprement
Docker finit par envoyer SIGKILL
```

Therefore, we must understand that the role of PID 1 is not neutral.

---

**Consequence for applications.**

An application launched as PID 1 must:

- handle `SIGTERM`;

- cleanly shut down its workers;

- close its sockets;

- flush its buffers;

- wait for its children;

- avoid zombies.

If it does not, we must use a minimal init or adjust the entrypoint.

---

# 5.7. PID namespace and hierarchy

**Nested PID namespaces.**

PID namespaces can be hierarchical.

A PID namespace can have a child namespace.

A process in the parent namespace can see processes in the child namespace, but the reverse is not true.

Conceptual example:

```text
Namespace hôte
  PID 24531 -> processus visible comme PID 1 dans le conteneur

Namespace conteneur
  PID 1 -> même processus
```

From the host, we see the process with its host PID.

From the container, we see it with its container PID.

---

**Observe PIDs with `NSpid`.**

In `/proc/<PID>/status`, we can sometimes see a line:

```bash
grep NSpid /proc/<PID>/status
```

Example:

```text
NSpid:  24531  1
```

This means the process has multiple identifiers depending on the PID namespace levels.

Here:

- `24531` is the PID in the parent namespace;

- `1` is the PID in the child namespace.

This line is very useful for understanding containers.

---

# 5.8. Relationship with `/proc`

**`/proc` depends on the PID namespace.**

In a PID namespace, `/proc` must reflect the view of processes in that namespace.

We test:

```bash
unshare --fork --pid --mount-proc bash
```

Then:

```bash
ls /proc | grep -E '^[0-9]+$'
ps aux
```

We only see processes visible in the PID namespace.

---

**Without `--mount-proc`.**

If we run:

```bash
unshare --fork --pid bash
```

Then:

```bash
ps aux
```

the output may be inconsistent, as `/proc` may not have been properly mounted.

This is a very common pitfall.

We note:

```text
Le namespace PID contrôle la numérotation et la visibilité.
Mais les outils comme ps dépendent de /proc.
Il faut donc que /proc corresponde au namespace PID courant.
```

---

**Compare `/proc/1` inside and outside.**

Inside the namespace:

```bash
cat /proc/1/comm
readlink /proc/1/ns/pid
```

On the host:

```bash
cat /proc/1/comm
readlink /proc/1/ns/pid
```

We can see two different realities.

Inside the namespace, `/proc/1` refers to the PID 1 of the namespace.

On the host, `/proc/1` refers to the host's PID 1.

---

# 5.11. Entering a PID namespace with `nsenter`

**From the host into an isolated process.**

If we have the host PID of a process in a PID namespace, we can enter that namespace:

```bash
sudo nsenter --target <PID> --pid --fork bash
```

But in practice, to get a consistent view, we often enter the mount namespace as well:

```bash
sudo nsenter --target <PID> --mount --pid --fork bash
```

Then:

```bash
ps aux
cat /proc/1/comm
```

---

**Entering multiple namespaces of a container.**

To diagnose a container from the host:

```bash
sudo nsenter --target <PID> --mount --uts --ipc --net --pid --fork bash
```

We get a view very close to that of the container.

We can then run:

```bash
ps aux
hostname
ip addr
mount
```

This is often more powerful than a simple `docker exec`, especially if the image does not contain a shell or diagnostic tools.

---

# 5.12. Guided full experience

**Create a PID namespace.**

We run:

```bash
unshare --fork --pid --mount-proc bash
```

In this shell:

```bash
echo "PID du shell : $$"
cat /proc/1/comm
ps -ef
readlink /proc/$$/ns/pid
```

We observe that our shell is PID 1.

---

**Launch a child process.**

In the namespace:

```bash
sleep 1000 &
ps -ef
```

We can see:

```text
UID   PID  PPID  CMD
root    1     0  bash
root   12     1  sleep 1000
root   13     1  ps -ef
```

The `sleep` process has a PID within the namespace.

---

**Observe from the host.**

In another terminal on the host:

```bash
ps aux | grep sleep
```

We find the host PID of `sleep`.

Then:

```bash
grep NSpid /proc/<PID_HOTE>/status
```

We can see several PIDs:

```text
NSpid:  30142  12
```

This means the process is seen as `30142` from the host and `12` within the child namespace.

---

**Cleaning up.**

In the isolated shell:

```bash
kill %1
exit
```

When the PID 1 of the namespace terminates, other processes in the namespace are generally terminated as well.

---

# 5.13. Common pitfalls

**Forgetting `--fork`.**

Problematic command:

```bash
unshare --pid bash
```

We might not get the expected behavior.

Recommended command:

```bash
unshare --fork --pid --mount-proc bash
```

---

**Forgetting `--mount-proc`.**

Incomplete command:

```bash
unshare --fork --pid bash
```

We correctly create a PID namespace, but tools reading `/proc` may display an incorrect view.

Recommended command:

```bash
unshare --fork --pid --mount-proc bash
```

---

**Believing PID 1 is a regular process.**

In a PID namespace, PID 1 must properly handle:

- signals;
- children;
- zombies;
- clean shutdown.

An application started directly as PID 1 may behave differently than when started under a shell or supervisor.

---

**Confusing host PID and internal PID.**

When reading logs or error messages, we must know from which namespace the PID is expressed.

A PID displayed in the container might not exist with the same number on the host.

We use:

```bash
grep NSpid /proc/<PID>/status
```

to understand the mappings.

---

# 5.15. What we should remember

We remember the following points:

1. The PID namespace isolates process numbering and visibility.
2. The same process can have multiple PIDs depending on the observation namespace.
3. `/proc/<PID>/ns/pid` allows identifying the PID namespace of a process.
4. `unshare --fork --pid --mount-proc bash` is the basic educational command.
5. `--fork` is necessary because child processes enter the new PID namespace.
6. `--mount-proc` is necessary for `/proc` to correctly reflect the PID namespace.
7. PID 1 in a namespace has a special role.
8. PID 1 must handle signals and collect child processes.
9. A containerized application started directly as PID 1 may exhibit unexpected behavior.
10. The `NSpid` line in `/proc/<PID>/status` shows PIDs across namespaces.
11. Docker, Podman, and Kubernetes use the PID namespace to isolate processes.
12. Options like `--pid=host` or `hostPID: true` significantly reduce isolation.
13. The PID namespace isolates the view, but does not limit the number of processes on its own. For that, we use cgroups.

---

# Chapter 5 Conclusion

We have studied the PID namespace, a central mechanism of Linux isolation.

We now know that a process can be viewed with different PIDs depending on the namespace from which we observe it. We have understood why a container can have its own PID 1, why `/proc` must be mounted within a PID namespace, and why the PID 1 process has particular responsibilities.

We have also seen that this isolation can be reduced or removed with options like `--pid=host` or `hostPID: true`, which should be reserved for specific cases.

In the next chapter, we study the mount namespace, which allows a process to see a different mount tree than the host.

---

# Chapter 6 — Mount Namespace

## Chapter objectives

In this chapter, we study the mount namespace, also known as the mount namespace.

The mount namespace allows a process to see a different mount tree than the host. This is a fundamental mechanism for containers: it enables an application to believe it has its own file system, while still sharing the kernel with the host.

By the end of this chapter, we will be able to:

- explain the role of the mount namespace;
- create a mount namespace with `unshare`;
- understand the difference between file system tree and mount points;

- manipulate isolated mounts;

- understand mount propagation;

- distinguish `shared`, `private`, `slave`, and `unbindable`;

- explain the role of bind mounts;

- understand the difference between `chroot`, namespace mounts, and `pivot_root`;

- understand how a container obtains its root filesystem;

- identify security pitfalls related to mounts.

---

# 6.1. Why Isolate Mounts?

**The Starting Problem.**

On a standard Linux system, processes see a common file system tree.

We can display mounts with:

```bash
findmnt
```

or:

```bash
mount
```

For example, we see:

```text
/
├─ /proc
├─ /sys
├─ /dev
├─ /run
├─ /home
└─ /mnt/data
```

If all processes share exactly the same view of mounts, it becomes difficult to create an isolated environment.

A container needs a different view:

```text
/
├─ /bin
├─ /etc
├─ /lib
├─ /proc
├─ /tmp
└─ /app
```

This root is not necessarily the host's actual root. It is a pseudo-root constructed for the isolated process.

The mount namespace enables exactly that.

---

**What the mount namespace isolates.**

The mount namespace isolates the mount table visible to a process.

This means a process can have:

- its own mounts;

- its own bind mounts;

- its own `/proc`;

- its own `/sys`;

- its own `/tmp`;

- a different pseudo-root;

- volumes mounted at specific locations;

- mounts that are read-only or read-write as needed.

We note:

```text
Le namespace mount isole la vue des points de montage.
```

It does not automatically copy all files. It isolates how file systems are mounted and visible.

---

# 6.2. File System Tree and Mount Points

**The file system tree.**

Under Linux, everything is presented in a single tree starting at:

```text
/
```

We can navigate with:

```bash
cd /
ls
```

For example, we see:

```text
bin
boot
dev
etc
home
proc
sys
tmp
usr
var
```

But this tree is composed of multiple file systems mounted at different locations.

---

**The mount point.**

A mount point is a directory where we attach a file system.

Example:

```bash
mount -t tmpfs tmpfs /tmp/test-mount
```

Here:

```text
/tmp/test-mount
```

becomes a mount point.

The content visible at this location no longer comes from the original ordinary directory, but from the mounted file system.

We can verify:

```bash
findmnt /tmp/test-mount
```

---

**The role of the mount namespace.**

Without a mount namespace, a new mount can be visible to other processes on the host.

With an isolated mount namespace, we can mount something in our environment without making it visible elsewhere, provided we manage mount propagation correctly.

This is what allows a container to have its own mounts without polluting the host.

---

# 6.3. Observing the Current Mount Namespace

**With `/proc/<PID>/ns/mnt`.**

Like other namespaces, a process's mount namespace is visible in:

```bash
/proc/<PID>/ns/mnt
```

For our current shell:

```bash
readlink /proc/$$/ns/mnt
```

Example:

```text
mnt:[4026531841]
```

For PID 1:

```bash
readlink /proc/1/ns/mnt
```

If the values are identical, our shell shares the same mount namespace as PID 1.

---

**Compare two processes.**

We can compare:

```bash
echo "Shell courant : $(readlink /proc/$$/ns/mnt)"
echo "PID 1         : $(readlink /proc/1/ns/mnt)"
```

Same value:

```text
Shell courant : mnt:[4026531841]
PID 1         : mnt:[4026531841]
```

The two processes share the same mount namespace.

Different values:

```text
Shell courant : mnt:[4026533000]
PID 1         : mnt:[4026531841]
```

The two processes have different mount views.

---

**Observe visible mounts.**

We can observe the mounts of the current process with:

```bash
findmnt
```

or:

```bash
cat /proc/self/mounts
```

or:

```bash
cat /proc/self/mountinfo
```

Important difference:

```text
/proc/self/mounts     → vue simplifiée des montages
/proc/self/mountinfo  → vue plus complète, avec propagation et identifiants
```

For mount namespace study, `mountinfo` becomes very useful.

---

# 6.4. Create a Mount Namespace with `unshare`

**First experiment.**

We create a mount namespace:

```bash
unshare --mount bash
```

In the isolated shell, we verify:

```bash
readlink /proc/$$/ns/mnt
findmnt | head
```

In another terminal, we can compare:

```bash
readlink /proc/<PID_DU_SHELL_ISOLE>/ns/mnt
readlink /proc/1/ns/mnt
```

We should see that the isolated shell has a different mount namespace.

---

**Mount a tmpfs in the namespace.**

In the isolated shell:

```bash
mkdir -p /tmp/ns-mount-demo
mount -t tmpfs tmpfs /tmp/ns-mount-demo
findmnt /tmp/ns-mount-demo
```

We create a file:

```bash
echo "visible dans le namespace" > /tmp/ns-mount-demo/test.txt
cat /tmp/ns-mount-demo/test.txt
```

We have mounted a temporary file system in the current namespace.

---

**Check from the host.**

From another terminal on the host:

```bash
findmnt /tmp/ns-mount-demo
ls /tmp/ns-mount-demo
```

Depending on your system's mount propagation, the mount may or may not be visible from the host.

This is a key point: creating a mount namespace isn't always sufficient to prevent propagation. It's important to understand mount propagation.

---

# 6.5. The Mount Propagation Trap

**Why does this trap exist?**

On many modern distributions, some mounts are configured in `shared` mode.

This means a mount created in one namespace can be propagated to another namespace sharing the same propagation group.

We might believe:

```text
J’ai créé un namespace mount, donc mes montages sont automatiquement invisibles ailleurs.
```

This isn't always true.

Mount propagation can transmit certain mount events between namespaces.

---

**Check propagation.**

We can inspect:

```bash
findmnt -o TARGET,PROPAGATION /
```

Possible output:

```text
TARGET PROPAGATION
/      shared
```

or:

```text
TARGET PROPAGATION
/      private
```

We can also look at:

```bash
cat /proc/self/mountinfo | head
```

Entries like:

```text
shared:1
master:2
```

indicate propagation relationships.

---

**Make mounts private.**

In a test namespace, we can make the tree private:

```bash
mount --make-rprivate /
```

After this, new mounts created in this namespace won't normally propagate outward.

Recommended educational command:

```bash
unshare --mount bash
mount --make-rprivate /
```

Then:

```bash
mkdir -p /tmp/ns-mount-demo
mount -t tmpfs tmpfs /tmp/ns-mount-demo
findmnt /tmp/ns-mount-demo
```

From the host, the mount shouldn't normally appear.

We remember:

```text
Pour un TP propre sur les namespaces mount, nous rendons souvent / récursivement privé avec mount --make-rprivate /.
```

---

# 6.6. Propagation Types

**Overview.**

Linux defines several mount propagation modes:

```text
shared
private
slave
unbindable
```

These modes determine how mount events are propagated between namespaces.

This is an advanced concept, but essential for understanding Docker, Kubernetes, and systemd.

---

**`shared`.**

A `shared` mount propagates mount events to other mounts in the same propagation group.

If we mount a file system under a `shared` point, this mount may appear in other namespaces linked to it.

We can see this mode with:

```bash
findmnt -o TARGET,PROPAGATION /
```

Output:

```text
/ shared
```

This mode is convenient for certain system uses, but can be surprising in an isolation context.

---

**`private`.**

A `private` mount doesn't propagate events and doesn't receive events from others.

We can make a mount private:

```bash
mount --make-private /chemin
```

Or recursively:

```bash
mount --make-rprivate /chemin
```

For a container, we often want a private base to prevent internal mounts from leaking to the host.

---

**`slave`.**

A `slave` mount receives events from its master but doesn't propagate its own events back to it.

We can think of this as one-way propagation.

This can be useful when an isolated environment needs to see certain mounts from the host, but shouldn't propagate its own mounts back to the host.

Command:

```bash
mount --make-slave /chemin
```

Recursive:

```bash
mount --make-rslave /chemin
```

---

**`unbindable`.**

An `unbindable` mount cannot be bind-mounted.

This is useful to prevent certain copies or propagations of sensitive mounts.

Command:

```bash
mount --make-unbindable /chemin
```

Recursive:

```bash
mount --make-runbindable /chemin
```

This mode is more specialized, but we should know it exists.

---

**Summary.**

|Mode|Receives events|Propagates events|Typical use|
|---|--:|--:|---|
|`shared`|yes|yes|propagation between linked environments|
|`private`|no|no|strong mount isolation|
|`slave`|yes|no|receive from host without propagating back|
|`unbindable`|no|no|prevent certain bind mounts|

We especially remember:

```text
shared peut propager.
private isole.
slave reçoit sans renvoyer.
unbindable empêche certains bind mounts.
```

---

# 6.7. Bind Mounts

**Definition.**

A bind mount allows remounting an existing path to another location in the tree.

Example:

```bash
mkdir -p /tmp/source /tmp/destination
echo "test" > /tmp/source/fichier.txt

mount --bind /tmp/source /tmp/destination
ls /tmp/destination
```

We see:

```text
fichier.txt
```

The same content is visible at two locations.

---

**Use in containers.**

Bind mounts are essential for containers.

When we use Docker:

```bash
docker run -v /home/user/app:/app image
```

Docker creates a bind mount between:

```text
/home/user/app sur l’hôte
/app dans le conteneur
```

This allows a host directory to be visible inside the container.

---

**Read-only bind mount.**

We can mount a bind mount as read-only.

Example:

```bash
mount --bind /tmp/source /tmp/destination
mount -o remount,ro,bind /tmp/destination
```

We verify:

```bash
findmnt /tmp/destination
```

In containers, this corresponds to mounts of type:

```bash
docker run -v /host/path:/container/path:ro image
```

The read-only mode reduces the risk of modifying the host.

---

**Risks of bind mounts.**

A bind mount can expose sensitive paths.

Dangerous examples:

```bash
docker run -v /:/host image
docker run -v /var/run/docker.sock:/var/run/docker.sock image
docker run -v /proc:/host/proc image
docker run -v /sys:/host/sys image
```

These mounts can give the container excessive visibility or control over the host.

We note:

```text
Un bind mount est une passerelle directe entre deux vues de l’arborescence.
Il doit être choisi avec prudence.
```

---

# 6.8. Mounting `/proc` in a mount namespace

**Why mount `/proc`?.**

In a PID namespace, tools like `ps` depend on `/proc`.

If we build an isolated environment, we often need to mount an adapted `/proc`.

Example:

```bash
unshare --fork --pid --mount bash
mount -t proc proc /proc
ps aux
```

But be careful: mounting directly on `/proc` in an unprepared environment can be risky or disrupt the shell view.

That's why `unshare` offers:

```bash
unshare --fork --pid --mount-proc bash
```

---

**`/proc` in a container.**

In a container, `/proc` is typically mounted to reflect the container's PID namespace.

Thus, inside the container:

```bash
ps aux
ls /proc
cat /proc/1/comm
```

we see the process view of the container, not necessarily that of the host.

This is a combination of:

```text
namespace PID
namespace mount
montage de procfs
```

---

**Risks related to `/proc`.**

Mounting the host's `/proc` in a container is dangerous.

Example to avoid:

```bash
docker run -v /proc:/host/proc image
```

Depending on container permissions, this can expose:

- host processes;

- sensitive information;

- environment variables;

- file descriptors;

- kernel parameters;

- network information.

We must always distinguish:

```text
/proc du conteneur
/proc de l’hôte
```

---

# 6.10. `chroot` vs mount namespace

**What is `chroot`?.**

`chroot` changes the apparent root of a process.

Example:

```bash
chroot /chemin/nouvelle-racine /bin/sh
```

The process then sees:

```text
/chemin/nouvelle-racine
```

as `/`.

Historically, `chroot` has been used to partially isolate environments.

---

**Limitations of `chroot`.**

`chroot` alone is not a complete isolation mechanism.

It does not isolate:

- PIDs;

- networking;

- IPC;

- hostname;

- cgroups;

- capabilities;

- full mount namespaces;

- the kernel.

Moreover, with sufficient privileges, there are ways to escape a misconfigured `chroot`.

We note:

```text
chroot change une racine apparente.
Il ne constitue pas à lui seul un conteneur sécurisé.
```

---

**Mount namespace and `chroot`.**

A mount namespace is more powerful because it allows building a dedicated mount table.

We can combine:

```text
namespace mount
bind mounts
montage de /proc
montage de /dev minimal
chroot ou pivot_root
```

It is this combination that enables building an environment close to a container.

---

# 6.11. `pivot_root`

**Role of `pivot_root`.**

`pivot_root` allows changing a process's root by replacing the old root with a new one, while placing the old root in a subdirectory of the new one.

This is a mechanism used in building isolated systems and containers.

Conceptual diagram:

```text
Avant :
/                  → racine de l’hôte
/newroot           → futur rootfs

Après pivot_root :
/                  → ancien /newroot
/oldroot           → ancienne racine de l’hôte
```

Then, we can unmount `/oldroot` to cut access to the old root.

---

**Why not use `chroot` alone?.**

`pivot_root` is better suited for building a complete environment because it operates at the mount level.

It allows actually replacing the root within the mount namespace.

Container runtimes typically use such mechanisms, with careful preparation of mounts.

---

**Caution.**

`pivot_root` is more complex to handle than `chroot`.

It imposes constraints:

- new root must be on a mount point;

- old root must be placed under the new root;

- proper management of current directories;

- proper unmounting of the old root;

- necessary permissions.

We study it mainly to understand containers, not as a basic command to use daily.

---

# 6.12. Container's root filesystem

**What is a root filesystem?**

The root filesystem, or rootfs, is the file hierarchy viewed as `/` by the container.

It contains, for example:

```text
/bin
/etc
/lib
/usr
/var
/tmp
/app
```

In Docker, it comes from the container image.

Example:

```bash
docker run --rm alpine ls /
```

Typical output:

```text
bin
dev
etc
home
lib
media
mnt
proc
root
run
sbin
sys
tmp
usr
var
```

This is not the host's root. It is the root of the Alpine image, mounted in a namespace.

---

**Layered filesystems.**

Docker and modern runtimes often use layered filesystem systems.

Examples:

```text
overlayfs
aufs anciennement
btrfs
zfs
devicemapper anciennement
```

The common principle with OverlayFS:

```text
couches image en lecture seule
+
couche writable du conteneur
=
rootfs final visible dans le conteneur
```

The mount namespace then presents this rootfs as `/` to the container's process.

---

**Volumes and bind mounts.**

Docker or Kubernetes volumes are added as additional mounts in the container's mount namespace.

Examples:

```bash
docker run -v /data:/data image
```

or in Kubernetes:

```yaml
volumeMounts:
  - name: data
    mountPath: /data
```

The container sees `/data`, but the source can come from:

- a host directory;

- a Docker volume;

- a Kubernetes volume;

- a PVC;

- a secret;

- a ConfigMap;

- a tmpfs;

- a network storage.

---

# 6.13. Building a minimal file isolation

**Prepare a minimal rootfs.**

For an advanced lab, we can use a minimal rootfs, for example with BusyBox.

On Debian/Ubuntu, a simple approach is to use a test directory:

```bash
mkdir -p /tmp/rootfs-demo/{bin,proc,sys,dev,tmp}
```

We can copy a static binary like BusyBox if available:

```bash
cp /bin/busybox /tmp/rootfs-demo/bin/
```

Then create some links:

```bash
ln -s busybox /tmp/rootfs-demo/bin/sh
ln -s busybox /tmp/rootfs-demo/bin/ls
ln -s busybox /tmp/rootfs-demo/bin/mount
ln -s busybox /tmp/rootfs-demo/bin/ps
```

This part heavily depends on the distribution and available binaries.

---

**Enter with a mount namespace and `chroot`.**

Conceptual example:

```bash
sudo unshare --mount --uts --fork bash
mount --make-rprivate /
chroot /tmp/rootfs-demo /bin/sh
```

In this shell, we see a different root.

But this is not yet a complete container:

- PID namespace may not be present;

- network may not be isolated;

- `/proc` may not be mounted;

- minimal `/dev` may be missing;

- cgroups may not be present;

- security policies may not be applied.

---

**Add `/proc`.**

In a well-prepared isolated environment, we can mount:

```bash
mount -t proc proc /proc
```

Then:

```bash
ps
```

But we must be cautious: mounting `/proc` must be done in the correct namespace, with the correct PID namespace if we want a consistent view.

---

# 6.16. Mount namespace security

**The mount namespace is not enough.**

A mount namespace can isolate the view of mounts, but security depends on what is mounted.

If we mount the entire host root in the container:

```bash
docker run -v /:/host image
```

the rootfs isolation is largely compromised.

Even if the process has a different root, it can access `/host`.

---

**Sensitive mounts.**

Sensitive paths:

```text
/
/proc
/sys
/dev
/run
/var/run/docker.sock
/etc
/root
/home
/var/lib/docker
/var/lib/kubelet
```

We do not mount these in a container without strong justification.

---

**Read-only.**

When a mount is necessary, we often prefer read-only:

```bash
docker run -v /host/path:/container/path:ro image
```

In Kubernetes:

```yaml
volumeMounts:
  - name: data
    mountPath: /data
    readOnly: true
```

This does not eliminate all risks, but reduces the possibility of modification.

---

**Read-only root filesystem.**

To harden a container, we can make the root filesystem read-only.

Docker:

```bash
docker run --read-only image
```

Kubernetes:

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

We then need to explicitly mount temporary locations, for example `/tmp` or `/run`.

---

# 6.17. Diagnosing with the mount namespace

**What mounts does this process see?**

For a given PID:

```bash
cat /proc/<PID>/mountinfo
```

or:

```bash
sudo nsenter --target <PID> --mount findmnt
```

We can then understand:

- which rootfs is viewed;

- which volumes are mounted;

- which paths come from the host;

- which mounts are read-only;

- if `/proc`, `/sys`, `/dev` are present;

- which propagation settings are configured.

---

**Why isn't my file visible?**

Common question:

```text
J’ai créé un fichier sur l’hôte, pourquoi le conteneur ne le voit-il pas ?
```

Possible causes:

- the path is not mounted in the container;

- another mount masks the directory;

- the container has a different rootfs;

- the file is created in a different writable layer;

- incorrect host path;

- insufficient permissions;

- read-only mount;

- non-adaptive propagation.

The mount namespace is often at the heart of this diagnosis.

---

**Why does my mount appear on the host?**

Common cause:

```text
propagation shared
```

We check:

```bash
findmnt -o TARGET,PROPAGATION /
```

or in the relevant namespace:

```bash
findmnt -o TARGET,PROPAGATION
```

We can fix it in a lab with:

```bash
mount --make-rprivate /
```

In a real system, we must understand the impact before changing propagation.

---

# 6.18. Guided Full Experience

**Create an isolated mount namespace.**

We run:

```bash
unshare --mount bash
```

In the shell:

```bash
echo "Namespace mount : $(readlink /proc/$$/ns/mnt)"
findmnt -o TARGET,PROPAGATION / | cat
```

We make propagation private for the lab:

```bash
mount --make-rprivate /
```

---

**Create a mount visible only in the namespace.**

In the isolated shell:

```bash
mkdir -p /tmp/mnt-ns-demo
mount -t tmpfs tmpfs /tmp/mnt-ns-demo
echo "bonjour depuis le namespace mount" > /tmp/mnt-ns-demo/message.txt
cat /tmp/mnt-ns-demo/message.txt
findmnt /tmp/mnt-ns-demo
```

In another terminal on the host:

```bash
findmnt /tmp/mnt-ns-demo
ls /tmp/mnt-ns-demo
```

Normally, the mount should not be visible as a mount from the host if propagation was correctly made private.

---

**Observe from the host using `nsenter`.**

We retrieve the PID of the isolated shell:

```bash
echo $$
```

From the host:

```bash
sudo nsenter --target <PID> --mount findmnt /tmp/mnt-ns-demo
sudo nsenter --target <PID> --mount cat /tmp/mnt-ns-demo/message.txt
```

We see the mount from the process's namespace.

---

**Cleanup.**

In the isolated shell:

```bash
umount /tmp/mnt-ns-demo
exit
```

If necessary from the host:

```bash
sudo umount /tmp/mnt-ns-demo 2>/dev/null
```

---

# 6.19. Common Pitfalls

**Believing that `unshare --mount` automatically isolates everything.**

`unshare --mount` creates a new mount namespace, but propagation can still produce unexpected effects.

For a clean lab:

```bash
mount --make-rprivate /
```

---

**Confusing files and mounts.**

Two processes can see the same file on disk, but with different mounts.

Conversely, the same path can point to different content depending on the mount namespace.

Example:

```text
/tmp/data dans le namespace A → tmpfs A
/tmp/data dans le namespace B → répertoire réel de l’hôte
```

Same path, different reality.

---

**Mounting over an existing directory.**

If we mount a filesystem over a directory that already contains files, those files are not deleted but hidden as long as the mount is active.

Example:

```bash
mkdir -p /tmp/demo
echo "avant" > /tmp/demo/fichier.txt
mount -t tmpfs tmpfs /tmp/demo
ls /tmp/demo
```

The file `fichier.txt` seems to disappear, but it reappears after:

```bash
umount /tmp/demo
ls /tmp/demo
```

We must understand this concept of masking.

---

**Confusing `chroot` and container.**

`chroot` is not sufficient to create a container.

At minimum, we must consider:

- mount namespace;

- PID namespace;

- UTS namespace;

- network namespace;

- user namespace;

- cgroups;

- capabilities;

- `/proc`, `/sys`, `/dev`;

- mount security.

---

**Exposing the Docker socket.**

The following mount is extremely sensitive:

```bash
-v /var/run/docker.sock:/var/run/docker.sock
```

A process in the container can then control Docker on the host, which often amounts to gaining very high privileges on the machine.

We avoid this mount unless a very specific and fully understood need arises.

---

# 6.21. What We Must Remember

We retain the following points:

1. The mount namespace isolates the view of mount points.

2. It allows a process to see a different mount tree than the host.

3. The mount namespace is visible with `/proc/<PID>/ns/mnt`.

4. Visible mounts can be inspected with `findmnt`, `/proc/self/mounts`, and `/proc/self/mountinfo`.

5. `unshare --mount bash` creates a new mount namespace.

6. Mount propagation can produce unexpected effects.

7. `mount --make-rprivate /` is often useful in labs to avoid propagation.

8. The main modes are `shared`, `private`, `slave`, and `unbindable`.

9. A bind mount remounts an existing path elsewhere in the tree.

10. Bind mounts are essential for Docker and Kubernetes volumes.

11. Correctly mounting `/proc` is indispensable in a PID namespace.

12. Mounting `/proc`, `/sys`, or `/dev` from the host into a container can be dangerous.

13. `chroot` changes the apparent root, but is not sufficient for full isolation.

14. `pivot_root` is more suitable for building a true isolated rootfs.

15. The container's root filesystem is presented through the mount namespace.

16. Security depends as much on what is mounted as on the namespace itself.

---

# Chapter 6 Conclusion

We have studied the mount namespace, which is one of the fundamental mechanisms of Linux containers.

We now know that it allows isolating the view of mounts, presenting a specific root filesystem to a process, mounting `/proc`, `/sys`, `/dev`, volumes, or bind mounts, and building a different filesystem hierarchy than the host.

We have also seen that this namespace requires great caution. Mount propagation can be surprising, bind mounts can expose the host, and sensitive mounts like `/proc`, `/sys`, `/dev`, or the Docker socket can significantly reduce isolation.

We particularly note that the mount namespace is not limited to "changing visible files." It defines an essential part of the boundary between the host and the isolated environment.

In the next chapter, we study the network namespace, which allows a process to have its own network stack, interfaces, routes, ports, and sockets.

---

## Supplement 2026 — New mount API and idmapped mounts

Mount namespaces are no longer limited to the old sequence `mount()` / bind mount / `pivot_root()`. The kernel now has a more structured mount API (`open_tree()`, `move_mount()`, `fsopen()`, `fsmount()`, `mount_setattr()`), used by modern tools to manipulate mount trees with fewer races.

**Idmapped mounts** are particularly important for rootless containers. Instead of recursively rewriting the ownership of thousands of files, a mount can present remapped UID/GID in a given context. The storage remains the same on disk; it's the interpretation of identities at the mount level that changes. This technique complements user namespaces and addresses part of the historical difficulties in sharing volumes with offset UIDs.

---

# Chapter 7 — Network Namespace

## Chapter Objectives

In this chapter, we study the network namespace, or network namespace.

The network namespace allows a process to have its own network stack. This means it can have its own interfaces, IP addresses, routes, sockets, listening ports, and network filtering rules.

This is a fundamental mechanism of containers. Without a network namespace, containers would directly share the host's interfaces and ports.

By the end of this chapter, we will be able to:

- explain the role of the network namespace;

- create a network namespace with `unshare`;

- create a named network namespace with `ip netns`;

- understand why the `lo` interface is isolated;

- connect a network namespace to the host using a `veth` pair;

- configure IP addresses and routes;

- understand the role of a Linux bridge;

- understand the principle of NAT;

- link it to Docker bridge;

- link it to Kubernetes and CNI plugins;

- identify security risks related to sharing the host's network.

---

# 7.1. Why Isolate the Network?

**The Starting Problem.**

On a standard Linux machine, processes use the host's network stack.

They share:

```text
interfaces réseau
adresses IP
routes
ports en écoute
sockets
règles de pare-feu
table ARP
configuration IPv6
```

This means two processes wanting to listen on the same port of the same address cannot do so simultaneously.

Example:

```bash
python3 -m http.server 8080
```

If another process tries to listen on `0.0.0.0:8080` as well, it typically receives an error:

```text
Address already in use
```

With separate network namespaces, two processes can listen on the same port because they belong to different network stacks.

---

**What We Want to Achieve.**

In a containerized environment, we often want each container to have:

- its own interfaces;

- its own IP address;

- its own routing table;

- its own ports;

- its own sockets;

- its own network rules;

- optionally its own loopback stack.

Thus, a container can listen on port `80` without preventing another container from also listening on its own port `80`.

We achieve this isolation through the network namespace.

---

# 7.2. What is a network namespace?

**Definition.**

A network namespace isolates the network stack visible to a group of processes.

It isolates, in particular:

```text
interfaces réseau
adresses IP
routes
sockets TCP/UDP
ports en écoute
règles netfilter/nftables selon contexte
table ARP/voisinage
/proc/net
/sys/class/net
```

A process in a network namespace does not necessarily see the host's network interfaces.

It only sees the interfaces belonging to its namespace.

---

**Conceptual example.**

On the host, we have:

```text
lo
eth0
docker0
wlan0
```

In an isolated network namespace, we can have only:

```text
lo
```

Then, if we add a virtual interface, we can have:

```text
lo
veth-ns
```

This namespace then has its own mini-network stack.

---

**Same port, different namespaces.**

Two processes can listen on the same port if they are in different network namespaces.

Conceptual example:

```text
Namespace réseau A :
  nginx écoute sur 0.0.0.0:80

Namespace réseau B :
  nginx écoute aussi sur 0.0.0.0:80
```

There is no conflict, as the sockets belong to separate network stacks.

This is one of the principles that make containers practical.

---

# 7.3. Observing the current network namespace

**With `/proc/<PID>/ns/net`.**

We can observe the network namespace of our current shell:

```bash
readlink /proc/$$/ns/net
```

Example:

```text
net:[4026531840]
```

We can compare with PID 1:

```bash
readlink /proc/1/ns/net
```

If the values are identical, our shell shares the network namespace of PID 1.

---

**Observing interfaces.**

We display the visible network interfaces:

```bash
ip addr
```

or:

```bash
ip link
```

We can also look at:

```bash
ls /sys/class/net
```

and:

```bash
cat /proc/net/dev
```

These paths depend on the current network namespace.

In a different network namespace, their content may change.

---

**Observing routes.**

We display the routing table:

```bash
ip route
```

In the host's network namespace, we often see a default route:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

In a newly created network namespace, we may see no routes at all.

---

**Observing sockets.**

We can display TCP and UDP sockets:

```bash
ss -tulpen
```

or:

```bash
ss -tan
```

The result depends on the current network namespace.

A port listening on the host may not appear in an isolated network namespace.

---

# 7.4. Creating a network namespace with `unshare`

**First experiment.**

We create a new network namespace:

```bash
unshare --net bash
```

In this shell, we observe:

```bash
readlink /proc/$$/ns/net
ip addr
ip route
ss -tulpen
```

We generally find that:

- the network namespace is different;

- only the `lo` interface exists;

- `lo` can be disabled;

- no default route is configured;

- no external network connection is available.

---

**Enabling the loopback interface.**

In a new network namespace, the loopback interface exists but may be disabled.

We check:

```bash
ip link
```

We can see:

```text
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN mode DEFAULT group default qlen 1000
```

We enable it:

```bash
ip link set lo up
```

Then:

```bash
ip addr
```

We typically see:

```text
lo    127.0.0.1/8
```

The loopback is now active in this namespace.

---

**Testing the loopback.**

We can run a local server:

```bash
python3 -m http.server 8080 &
```

Then test:

```bash
curl http://127.0.0.1:8080
```

This works in the namespace if `lo` is active.

But from the host, this server is not directly accessible on `127.0.0.1:8080`, because the namespace's loopback is separate from the host's loopback.

We note:

```text
Chaque namespace réseau possède son propre loopback.
127.0.0.1 ne désigne pas toujours la même pile réseau.
```

---

# 7.5. Named network namespaces with `ip netns`

**Why use `ip netns`?.**

`unshare --net` is convenient for launching an isolated shell.

But for building network labs, we often prefer to create named network namespaces.

We use:

```bash
sudo ip netns add ns1
```

Then:

```bash
ip netns list
```

Output:

```text
ns1
```

---

**Running a command in a named namespace.**

We run:

```bash
sudo ip netns exec ns1 ip addr
```

We can enable `lo`:

```bash
sudo ip netns exec ns1 ip link set lo up
```

Then verify:

```bash
sudo ip netns exec ns1 ip addr
```

---

**Where is the reference stored?**

Named network namespaces are typically referenced in:

```bash
/run/netns
```

We can verify:

```bash
ls -l /run/netns
```

The file `ns1` is not a regular file in the classical sense. It serves as a reference to the network namespace.

As long as this reference exists, the namespace can remain active even without a permanent process inside it.

---

**Remove the namespace.**

We remove:

```bash
sudo ip netns delete ns1
```

Then:

```bash
ip netns list
```

The namespace disappears if no references maintain it.

---

# 7.6. Connect a network namespace to the host using a `veth` pair

**Principle of a `veth` pair.**

A `veth` pair functions like a virtual Ethernet cable.

It has two endpoints:

```text
veth-host  <── lien virtuel ──>  veth-ns
```

What enters one endpoint exits the other.

We place one endpoint in the host namespace and the other in the isolated namespace.

---

**Create the namespace.**

We create a named network namespace:

```bash
sudo ip netns add ns1
```

We enable loopback:

```bash
sudo ip netns exec ns1 ip link set lo up
```

---

**Create the `veth` pair.**

We create the pair:

```bash
sudo ip link add veth-host type veth peer name veth-ns
```

We verify on the host:

```bash
ip link show veth-host
ip link show veth-ns
```

For now, both interfaces are in the host's network namespace.

---

**Move one endpoint into the namespace.**

We move `veth-ns` into `ns1`:

```bash
sudo ip link set veth-ns netns ns1
```

Now:

- `veth-host` remains on the host side;

- `veth-ns` is in the `ns1` namespace.

We verify:

```bash
ip link show veth-host
sudo ip netns exec ns1 ip link show veth-ns
```

---

**Configure IP addresses.**

On the host:

```bash
sudo ip addr add 10.0.0.1/24 dev veth-host
sudo ip link set veth-host up
```

On the namespace:

```bash
sudo ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth-ns
sudo ip netns exec ns1 ip link set veth-ns up
```

We verify:

```bash
ip addr show veth-host
sudo ip netns exec ns1 ip addr show veth-ns
```

---

**Test connectivity.**

From the host:

```bash
ping -c 3 10.0.0.2
```

From the namespace:

```bash
sudo ip netns exec ns1 ping -c 3 10.0.0.1
```

If everything is correct, both sides communicate.

We have created a network link between the host and an isolated namespace.

---

**Cleanup.**

We remove the namespace:

```bash
sudo ip netns delete ns1
```

Then, if the host-side interface still exists:

```bash
sudo ip link delete veth-host 2>/dev/null
```

When we remove one endpoint of a `veth` pair, the other usually disappears as well.

---

# 7.7. Add a default route

**Current situation.**

After the previous configuration, namespace `ns1` can reach the host via `10.0.0.1`.

But it may not be able to reach the Internet.

In `ns1`, we check:

```bash
sudo ip netns exec ns1 ip route
```

We likely see:

```text
10.0.0.0/24 dev veth-ns proto kernel scope link src 10.0.0.2
```

A default route is missing.

---

**Add a default route.**

We add in `ns1`:

```bash
sudo ip netns exec ns1 ip route add default via 10.0.0.1
```

We verify:

```bash
sudo ip netns exec ns1 ip route
```

We see:

```text
default via 10.0.0.1 dev veth-ns
10.0.0.0/24 dev veth-ns proto kernel scope link src 10.0.0.2
```

The namespace now sends external traffic to the host.

---

**Why this isn't always sufficient.**

Even with a default route, Internet access may not work.

The host must also:

- accept routing packets;

- possibly perform NAT;

- allow traffic in its firewall;

- have a return route or translate addresses.

Therefore, we need to configure forwarding and NAT if we want to access the Internet.

---

# 7.8. Enable IPv4 forwarding

**Check current state.**

On the host:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

Values:

```text
0 → forwarding désactivé
1 → forwarding activé
```

We can also use:

```bash
sysctl net.ipv4.ip_forward
```

---

**Temporary activation.**

To temporarily enable:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

or:

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

This change takes effect immediately but may not persist after reboot.

---

**Persistence.**

To make the configuration persistent, we can create a file:

```bash
sudo nano /etc/sysctl.d/99-forwarding.conf
```

Content:

```conf
net.ipv4.ip_forward = 1
```

Then apply:

```bash
sudo sysctl --system
```

In a lab exercise, we can usually get by with temporary activation.

---

# 7.9. NAT with nftables or iptables

**Why do we need NAT?.**

Our namespace `ns1` uses the address:

```text
10.0.0.2
```

If we send a packet to the Internet, the remote machine probably won't know how to return to `10.0.0.2`, as it's a private address from our local lab.

We therefore need to translate the source address to the host's address.

This is the role of NAT, often in the form of masquerading.

---

**Example with iptables.**

Suppose the host's output interface is `eth0`.

We can do:

```bash
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
```

Then in the namespace:

```bash
sudo ip netns exec ns1 ping -c 3 1.1.1.1
```

If the route, forwarding, and NAT are correct, the ping should work.

For DNS, we also need a name resolution configuration.

---

**Example with nftables.**

On modern systems, `nftables` often replaces `iptables`.

Example:

```bash
sudo nft add table ip nat
sudo nft add chain ip nat postrouting '{ type nat hook postrouting priority 100 ; }'
sudo nft add rule ip nat postrouting ip saddr 10.0.0.0/24 oifname "eth0" masquerade
```

The exact syntax depends on the existing system configuration.

In class, we focus especially on the principle:

```text
route par défaut dans le namespace
+ forwarding sur l’hôte
+ NAT sur l’hôte
= accès possible vers l’extérieur
```

---

**Cleaning up rules.**

In the lab, we need to clean up the added rules.

With `iptables`, we can delete the rule if we know it:

```bash
sudo iptables -t nat -D POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
```

With `nftables`, we must delete the rule or the created table.

We must avoid leaving test network rules on a production machine.

---

# 7.10. DNS in a network namespace

**Ping IP and DNS resolution.**

If this works:

```bash
sudo ip netns exec ns1 ping -c 3 1.1.1.1
```

but this fails:

```bash
sudo ip netns exec ns1 ping -c 3 example.org
```

the problem is likely related to DNS.

The network namespace isolates the network stack, but the DNS configuration file also depends on the file system view.

We need to check:

```bash
cat /etc/resolv.conf
```

in the relevant environment.

---

**With `ip netns exec`.**

When using `ip netns exec`, the command runs in the network namespace but often retains the same file system view as the host.

Thus, `/etc/resolv.conf` may remain the host's.

However, some distributions or tools may manage files per namespace, for example under:

```text
/etc/netns/<nom>/resolv.conf
```

For a namespace named `ns1`, we can create:

```bash
sudo mkdir -p /etc/netns/ns1
echo "nameserver 1.1.1.1" | sudo tee /etc/netns/ns1/resolv.conf
```

Then:

```bash
sudo ip netns exec ns1 ping -c 3 example.org
```

Depending on the configuration, `ip netns exec` may use this file.

---

# 7.11. Linux Bridge

**Why use a bridge?.**

If we have multiple network namespaces, we can connect each to the host using a `veth` pair.

But to properly connect multiple namespaces to each other, we often use a Linux bridge.

A bridge functions like a virtual switch.

Conceptual diagram:

```text
          bridge br0
          /       \
   veth-ns1     veth-ns2
      |            |
     ns1          ns2
```

Each namespace is connected to the bridge via a `veth` pair.

---

**Create a bridge.**

We create the bridge:

```bash
sudo ip link add br0 type bridge
sudo ip addr add 10.10.0.1/24 dev br0
sudo ip link set br0 up
```

The bridge has the address `10.10.0.1`.

---

**Connect a namespace to the bridge.**

We create a namespace:

```bash
sudo ip netns add ns1
```

We create a `veth` pair:

```bash
sudo ip link add veth1-host type veth peer name veth1-ns
```

We place one end in the namespace:

```bash
sudo ip link set veth1-ns netns ns1
```

We connect the other end to the bridge:

```bash
sudo ip link set veth1-host master br0
sudo ip link set veth1-host up
```

We configure the namespace:

```bash
sudo ip netns exec ns1 ip addr add 10.10.0.2/24 dev veth1-ns
sudo ip netns exec ns1 ip link set veth1-ns up
sudo ip netns exec ns1 ip link set lo up
sudo ip netns exec ns1 ip route add default via 10.10.0.1
```

---

**Add a second namespace.**

We repeat with `ns2`:

```bash
sudo ip netns add ns2
sudo ip link add veth2-host type veth peer name veth2-ns
sudo ip link set veth2-ns netns ns2

sudo ip link set veth2-host master br0
sudo ip link set veth2-host up

sudo ip netns exec ns2 ip addr add 10.10.0.3/24 dev veth2-ns
sudo ip netns exec ns2 ip link set veth2-ns up
sudo ip netns exec ns2 ip link set lo up
sudo ip netns exec ns2 ip route add default via 10.10.0.1
```

We test:

```bash
sudo ip netns exec ns1 ping -c 3 10.10.0.3
sudo ip netns exec ns2 ping -c 3 10.10.0.2
```

The two namespaces communicate via the bridge.

---

**Cleaning up the bridge.**

We delete:

```bash
sudo ip netns delete ns1
sudo ip netns delete ns2
sudo ip link delete br0
```

If interfaces remain:

```bash
ip link | grep veth
```

We can cautiously delete residual interfaces.

---

# 7.14. `/proc/net` and network namespaces

**`/proc/net` depends on the current namespace.**

We saw in the `/proc` course that:

```bash
cat /proc/net/dev
cat /proc/net/tcp
cat /proc/net/udp
cat /proc/net/unix
```

display network information.

These details depend on the current network namespace.

In an isolated namespace:

```bash
sudo ip netns exec ns1 cat /proc/net/dev
```

we only see the interfaces of `ns1`.

---

**Compare host and namespace.**

On the host:

```bash
cat /proc/net/dev
```

In `ns1`:

```bash
sudo ip netns exec ns1 cat /proc/net/dev
```

We compare the interfaces.

We can also compare sockets:

```bash
ss -tulpen
sudo ip netns exec ns1 ss -tulpen
```

The visible ports are not the same.

---

**Same path, different content.**

The path:

```text
/proc/net/dev
```

is the same, but its content depends on the network namespace of the process reading it.

This is an important concept:

```text
même chemin
namespace différent
contenu différent
```

Just as with `/proc/sys/kernel/hostname` and the UTS namespace, `/proc/net` perfectly illustrates the logic of namespaces.

---

# 7.15. Firewall and network rules

**Netfilter and namespaces.**

Linux uses netfilter for filtering, NAT, and other network processing.

Rules can depend on the network namespace.

Each network namespace has its own network stack, and therefore its own view of certain rules and tables.

We can test within a namespace:

```bash
sudo ip netns exec ns1 nft list ruleset
```

Or, if `iptables` is used:

```bash
sudo ip netns exec ns1 iptables -L
```

Depending on permissions and available tools, results may vary.

---

**Host firewall.**

Even if a namespace has its own rules, traffic often passes through the host to exit.

The host firewall can therefore affect:

- namespace connectivity;

- NAT;

- communications between namespaces;

- communications to the Internet.

In a network diagnosis, we must look at:

```bash
ip route
nft list ruleset
iptables -L -n -v
iptables -t nat -L -n -v
```

depending on the system.

---

# 7.16. Network namespace security

**What the network namespace protects.**

The network namespace limits visibility and access to the host's network elements.

An isolated process does not directly see:

- the host's interfaces;

- the host's listening ports;

- the host's sockets;

- the host's routes;

- certain host network states.

This is an important protection.

---

**What it does not protect alone.**

The network namespace is not sufficient on its own.

We must also consider:

- network capabilities;

- access to `/proc` and `/sys`;

- sensitive mounts;

- firewall rules;

- cgroups;

- Kubernetes policies;

- seccomp;

- AppArmor or SELinux.

A container with `CAP_NET_ADMIN` can modify many things within its network namespace.

If it shares the host's network namespace, `CAP_NET_ADMIN` becomes even more sensitive.

---

**Dangerous options.**

Docker:

```bash
docker run --network=host ...
```

Kubernetes:

```yaml
hostNetwork: true
```

These options reduce network isolation.

They may be justified for certain system agents, but must be used with caution.

---

# 7.17. Network diagnosis with namespaces

**Questions to ask.**

When a container or network namespace has an issue, we ask the following questions:

```text
Dans quel namespace suis-je ?
Quelles interfaces sont visibles ?
L’interface lo est-elle up ?
L’interface veth est-elle up ?
Quelle adresse IP est configurée ?
Quelle route par défaut existe ?
Le forwarding est-il activé ?
Le NAT est-il configuré ?
Le DNS fonctionne-t-il ?
Le pare-feu bloque-t-il ?
Le processus écoute-t-il dans le bon namespace ?
```

---

**Useful commands.**

Within the namespace:

```bash
ip addr
ip link
ip route
ss -tulpen
cat /proc/net/dev
cat /etc/resolv.conf
```

From the host to a named namespace:

```bash
sudo ip netns exec ns1 ip addr
sudo ip netns exec ns1 ip route
sudo ip netns exec ns1 ss -tulpen
```

From the host to a process:

```bash
sudo nsenter --target <PID> --net ip addr
sudo nsenter --target <PID> --net ip route
sudo nsenter --target <PID> --net ss -tulpen
```

---

**Example: a server is listening but inaccessible.**

We run in `ns1`:

```bash
sudo ip netns exec ns1 python3 -m http.server 8080
```

From the host, we test:

```bash
curl http://10.0.0.2:8080
```

If this fails, we check:

```bash
sudo ip netns exec ns1 ip addr
sudo ip netns exec ns1 ss -ltnp
ip addr show veth-host
ping -c 3 10.0.0.2
```

We look for:

- is the server listening only on `127.0.0.1`?

- is `veth-ns` up?

- is `veth-host` up?

- are the IPs correct?

- is the firewall blocking?

- is the route correct?

---

# 7.18. Guided full experience

**Create a network namespace connected to the host.**

We run:

```bash
sudo ip netns add ns1
sudo ip netns exec ns1 ip link set lo up

sudo ip link add veth-host type veth peer name veth-ns
sudo ip link set veth-ns netns ns1

sudo ip addr add 10.0.0.1/24 dev veth-host
sudo ip link set veth-host up

sudo ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth-ns
sudo ip netns exec ns1 ip link set veth-ns up
```

We test:

```bash
ping -c 3 10.0.0.2
sudo ip netns exec ns1 ping -c 3 10.0.0.1
```

---

**Launch a service in the namespace.**

We start:

```bash
sudo ip netns exec ns1 python3 -m http.server 8080
```

In another terminal, from the host:

```bash
curl http://10.0.0.2:8080
```

We have an isolated network service in `ns1`, accessible via the `veth` interface.

---

**Observe sockets.**

In `ns1`:

```bash
sudo ip netns exec ns1 ss -ltnp
```

On the host:

```bash
ss -ltnp | grep 8080
```

The service may appear differently depending on context.

We thus understand that sockets belong to a network namespace.

---

**Cleanup.**

We stop the server with `Ctrl+C`.

Then:

```bash
sudo ip netns delete ns1
sudo ip link delete veth-host 2>/dev/null
```

We verify:

```bash
ip netns list
ip link | grep veth
```

---

# 7.19. Common pitfalls

**Forgetting to enable `lo`.**

In a new network namespace:

```bash
ip link set lo up
```

is often necessary.

Without it, even `127.0.0.1` may not work properly.

---

**Forgetting to mount or install tools.**

In a minimal container, the following commands may be missing:

```text
ip
ss
ping
curl
iptables
nft
```

The network namespace exists, but the image may not include diagnostic tools.

We can diagnose from the host using `nsenter`.

---

**Confusing the host's and container's `127.0.0.1`.**

In a container:

```text
127.0.0.1
```

refers to the container's loopback, not the host's.

In a Kubernetes pod, two containers in the same pod often share the same `127.0.0.1`.

We must always specify the network namespace.

---

**Forgetting the default route.**

A namespace can have an interface and an IP address, but no default route.

We check:

```bash
ip route
```

or:

```bash
sudo ip netns exec ns1 ip route
```

---

**Forgetting NAT.**

If the namespace needs to access the Internet via the host, it often requires:

```text
route par défaut
forwarding
NAT
pare-feu adapté
DNS
```

A configured IP address alone is insufficient.

---

**Using `hostNetwork` without understanding.**

`--network=host` or `hostNetwork: true` removes a critical part of network isolation.

This can cause:

- port conflicts;
- service exposure;
- diagnostic confusion;
- increased security risks.

---

# 7.21. What We Must Remember

We remember the following points:

1. The network namespace isolates the network stack.
2. It isolates interfaces, IP addresses, routes, sockets, and ports.
3. `/proc/<PID>/ns/net` identifies the network namespace of a process.
4. `/proc/net` depends on the current network namespace.
5. A new network namespace often contains only `lo`, sometimes disabled.
6. We must enable `lo` with `ip link set lo up`.
7. A `veth` pair connects two network namespaces.
8. `ip netns` creates named network namespaces.
9. A Linux bridge functions as a virtual switch.
10. To access the Internet, a default route, forwarding, NAT, and DNS are often required.
11. Docker uses network namespaces, `veth` pairs, bridges, and NAT rules.
12. In Kubernetes, containers in the same pod typically share the same network namespace.
13. The pause container often maintains the pod's network namespace.
14. CNI plugins configure pod networking.
15. `--network=host` and `hostNetwork: true` significantly reduce isolation.
16. `127.0.0.1` refers to the loopback of the current namespace, not necessarily the host's.
17. The network namespace is powerful but must be understood alongside routes, firewalls, NAT, and security policies.

---

# Chapter 7 Conclusion

We have studied the network namespace, one of the most important namespaces for containers and application isolation.

We now know how to create a network namespace, enable its loopback, connect it to the host using a `veth` pair, configure IP addresses, add routes, understand forwarding and NAT, and recognize the role of a Linux bridge.

We have also connected these concepts to real-world environments: Docker uses bridges, `veth` pairs, and NAT; Kubernetes delegates network configuration to CNI plugins and typically shares the network namespace among containers in the same pod.

We especially remember that a network issue in a container cannot be diagnosed like a standard network problem. We must always consider which namespace we are observing for interfaces, routes, sockets, and ports.

In the next chapter, we study the IPC namespace, which isolates inter-process communication mechanisms such as message queues, semaphores, and shared memory.

---

# Chapter 8 — IPC Namespace

## Chapter Objectives

In this chapter, we study the IPC namespace.

The IPC namespace isolates certain inter-process communication mechanisms. IPC stands for _Inter-Process Communication_, meaning communication between processes.

Under Linux, several mechanisms allow processes to communicate locally:

- System V message queues;
- System V semaphores;
- System V shared memory;
- POSIX shared memory;
- POSIX message queues;
- certain named IPC objects.

The IPC namespace separates these resources between process groups. This is useful to prevent a process in a container from seeing or manipulating IPC resources belonging to the host or another container.

By the end of this chapter, we can:

- Explain the role of the IPC namespace;
- Understand what IPC mechanisms are.

- observe IPC resources with `ipcs`;

- create an IPC namespace with `unshare`;

- compare IPC resources between the host and an isolated namespace;

- understand the link with Docker, Podman, and Kubernetes;

- identify risks associated with sharing the IPC namespace with the host.

---

# 8.1. Why Isolate Inter-Process Communications?

**The Starting Problem.**

On a Linux system, multiple processes can communicate with each other without going through the network.

They can use IPC mechanisms to:

- share a memory zone;

- synchronize concurrent accesses;

- send messages;

- coordinate multiple processes of the same application;

- communicate between local services.

This can be very useful, but it raises an isolation question.

If all processes see the same IPC resources, then an unwanted process could potentially:

- see the existence of IPC resources from another application;

- interfere with semaphores;

- read or modify unprotected shared memory;

- send messages to an IPC queue;

- cause name conflicts;

- disrupt an application.

The IPC namespace allows a group of processes to have their own view of IPC resources.

---

**Conceptual Example.**

Without an isolated IPC namespace:

```text
Hôte
├── application A
│   └── mémoire partagée id=123
├── application B
│   └── sémaphore id=456
└── conteneur C
    └── voit potentiellement certaines ressources IPC globales
```

With an isolated IPC namespace:

```text
Namespace IPC de l’hôte
├── application A
└── application B

Namespace IPC du conteneur C
└── ressources IPC propres au conteneur
```

The container does not see the IPC resources of the host.

---

# 8.2. What Is IPC?

**General Definition.**

IPC stands for _Inter-Process Communication_.

We refer to IPC when a process communicates with another process on the same machine.

Several families of IPC mechanisms exist:

```text
pipes
sockets Unix
signaux
files de messages
sémaphores
mémoire partagée
futex
eventfd
```

Not all these mechanisms are isolated in the same way by the IPC namespace.

In this chapter, we focus mainly on System V and POSIX IPC, as they are traditionally associated with the IPC namespace.

---

**System V IPC.**

System V IPC mechanisms are historical Unix mechanisms.

They include:

- message queues;

- semaphores;

- shared memory segments.

We observe them with:

```bash
ipcs
```

Typical output:

```text
------ Message Queues --------
key        msqid      owner      perms      used-bytes   messages

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status

------ Semaphore Arrays --------
key        semid      owner      perms      nsems
```

---

**POSIX IPC.**

POSIX IPC mechanisms are more modern or different, for example:

- POSIX shared memory;

- POSIX semaphores;

- POSIX message queues.

They may appear in locations such as:

```text
/dev/shm
```

or be managed by the kernel using named objects.

The IPC namespace can also influence the visibility of certain POSIX IPC resources.

---

# 8.3. Observing the Current IPC Namespace

**With `/proc/<PID>/ns/ipc`.**

We can observe the IPC namespace of our current shell:

```bash
readlink /proc/$$/ns/ipc
```

Example:

```text
ipc:[4026531839]
```

We compare it with PID 1:

```bash
readlink /proc/1/ns/ipc
```

If the two values are identical, our shell shares the IPC namespace of PID 1.

---

**Comparing Two Processes.**

We can compare two processes:

```bash
echo "Shell courant : $(readlink /proc/$$/ns/ipc)"
echo "PID 1         : $(readlink /proc/1/ns/ipc)"
```

Same value:

```text
Shell courant : ipc:[4026531839]
PID 1         : ipc:[4026531839]
```

The two processes share the same IPC namespace.

Different values:

```text
Shell courant : ipc:[4026533000]
PID 1         : ipc:[4026531839]
```

The two processes have different IPC views.

---

# 8.4. Observing IPC Resources with `ipcs`

**The `ipcs` Command.**

The main command for observing System V IPC resources is:

```bash
ipcs
```

It displays:

- message queues;

- shared memory segments;

- semaphore arrays.

We can also filter:

```bash
ipcs -q
ipcs -m
ipcs -s
```

With:

|Option|Resource|
|---|---|
|`-q`|message queues|
|`-m`|shared memory|
|`-s`|semaphores|

---

**Example Output.**

```text
------ Message Queues --------
key        msqid      owner      perms      used-bytes   messages
0x12345678 0          user       600        0            0

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status
0x87654321 1          user       600        4096       1

------ Semaphore Arrays --------
key        semid      owner      perms      nsems
0x11111111 2          user       600        1
```

We see that each resource has:

- a key;

- an identifier;

- an owner;

- permissions;

- type-specific information.

---

**Why `ipcs` Depends on the IPC Namespace.**

The `ipcs` command displays IPC resources visible in the current IPC namespace.

Therefore:

```bash
ipcs
```

on the host and:

```bash
unshare --ipc bash
ipcs
```

in an isolated namespace may display different results.

It's the same tool, but not the same view.

---

# 8.5. Create an IPC namespace with `unshare`

**Simple experiment.**

We create a new IPC namespace:

```bash
unshare --ipc bash
```

In this shell, we observe:

```bash
readlink /proc/$$/ns/ipc
ipcs
```

We can compare with the host in another terminal:

```bash
readlink /proc/1/ns/ipc
ipcs
```

The IPC namespace is different.

The visible IPC resources may also differ.

---

**With necessary permissions.**

Depending on the system configuration, the command may fail:

```bash
unshare --ipc bash
```

Possible error:

```text
unshare: unshare failed: Operation not permitted
```

In this case, we can use:

```bash
sudo unshare --ipc bash
```

Or, depending on user namespace configuration:

```bash
unshare --user --map-root-user --ipc bash
```

We note that creating certain namespaces depends on available permissions and capabilities.

---

# 8.6. Create an IPC resource to observe isolation

**Practical problem.**

Observing IPC isolation is less spectacular than changing the hostname or creating a network interface.

If no IPC resource exists, `ipcs` may display empty output in both the host and the isolated namespace.

We therefore need to create a test IPC resource.

---

**Create shared memory with Python.**

We can create a POSIX shared memory with Python 3:

```bash
python3 - <<'PY'
from multiprocessing import shared_memory
import time

shm = shared_memory.SharedMemory(create=True, size=1024, name="demo_ipc_namespace")
print("Mémoire partagée créée :", shm.name)
print("PID:", __import__("os").getpid())
try:
    time.sleep(300)
finally:
    shm.close()
    shm.unlink()
PY
```

Depending on the system, this resource may be visible via `/dev/shm`.

In another terminal:

```bash
ls -l /dev/shm | grep demo_ipc_namespace
```

Note: Observation also depends on the mount namespace, since `/dev/shm` is a mount.

This shows that namespaces can interact: both IPC and mount namespaces can influence what we see.

---

**Create a System V resource.**

System V resources are more directly observable with `ipcs`.

Depending on installed tools, we can use dedicated programs or write a small C/Python program. For a general course, we can retain the following idea:

```text
Créer une ressource IPC System V dans un namespace IPC
→ elle apparaît dans ipcs dans ce namespace
→ elle n’apparaît pas dans ipcs depuis un autre namespace IPC
```

The educational goal is not to learn the entire System V API, but to understand isolation.

---

# 8.7. Shared memory and `/dev/shm`

**Role of `/dev/shm`.**

On many Linux systems, `/dev/shm` is a `tmpfs` used for POSIX shared memory.

We can observe:

```bash
findmnt /dev/shm
```

Possible output:

```text
TARGET   SOURCE FSTYPE OPTIONS
/dev/shm tmpfs  tmpfs  rw,nosuid,nodev
```

POSIX shared memory objects may appear as files in `/dev/shm`.

---

**Interaction between IPC namespace and mount namespace.**

Be cautious: `/dev/shm` also depends on mounts.

Two processes may have:

- the same IPC namespace but different mount namespaces;

- different IPC namespaces but a surprising `/dev/shm` mount;

- an accidentally shared `/dev/shm` between containers.

In containers, `/dev/shm` is often mounted specifically.

Docker, for example, allows controlling its size with:

```bash
docker run --shm-size=256m ...
```

We see that IPC diagnostics are not limited to the IPC namespace alone.

---

**`/dev/shm` in Docker.**

In a Docker container:

```bash
df -h /dev/shm
mount | grep shm
```

We can see a dedicated `tmpfs`.

By default, Docker often limits the size of `/dev/shm`.

This can cause errors for applications using a lot of shared memory, for example:

- browsers;

- databases;

- scientific computing;

- video processing;

- headless tests;

- Chrome/Chromium in containers.

---

# 8.8. Semaphores

**What is a semaphore?.**

A semaphore is a synchronization mechanism.

It allows multiple processes to coordinate access to a shared resource.

Conceptual example:

```text
Un seul processus à la fois peut écrire dans une zone critique.
Le sémaphore sert à contrôler l’accès.
```

Semaphores can be used by databases, system services, or multi-process applications.

---

**Observe System V semaphores.**

We use:

```bash
ipcs -s
```

Possible output:

```text
------ Semaphore Arrays --------
key        semid      owner      perms      nsems
0x00000000 3          user       600        1
```

In an isolated IPC namespace, we only see semaphores from that namespace.

---

# 8.9. Message queues

**Role of message queues.**

IPC message queues allow processes to exchange structured messages via the kernel.

They are less commonly used in many modern applications compared to Unix sockets or message queues, but they still exist.

---

**Observing message queues.**

We use:

```bash
ipcs -q
```

Possible output:

```text
------ Message Queues --------
key        msqid      owner      perms      used-bytes   messages
```

If no queue exists, the table is empty.

In an isolated IPC namespace, the host's message queues are not visible.

---

# 8.12. IPC Namespace and Security

**What the IPC namespace protects.**

The IPC namespace prevents a process from directly seeing or manipulating certain IPC resources from another environment.

It specifically protects against:

- observation of shared memory segments;

- interaction with semaphores;

- IPC resource collisions;

- accidental access to message queues;

- interference between applications.

---

**What it does not protect alone.**

The IPC namespace alone is insufficient to secure a container.

We must also consider:

- user namespace;

- mount namespace;

- Unix permissions;

- capabilities;

- seccomp;

- AppArmor or SELinux;

- exposure of `/dev/shm`;

- Docker/Kubernetes options;

- mounted volumes;

- permissions on IPC objects.

As is often the case, real isolation relies on multiple layers.

---

**Risks of `--ipc=host` and `hostIPC`.**

The following options significantly reduce isolation:

```bash
docker run --ipc=host ...
```

and:

```yaml
hostIPC: true
```

They may allow a containerized process to see or interact with host IPC resources.

We avoid them unless justified.

---

# 8.13. IPC Diagnostics

**Questions to ask.**

When an application has an IPC-related issue, we ask:

```text
Dans quel namespace IPC tourne-t-elle ?
Voit-elle les ressources IPC attendues ?
Utilise-t-elle System V IPC ou POSIX IPC ?
Utilise-t-elle /dev/shm ?
La taille de /dev/shm est-elle suffisante ?
Les permissions sont-elles correctes ?
Le conteneur partage-t-il l’IPC de l’hôte ?
Un autre processus doit-il partager le même namespace IPC ?
```

---

**Useful commands.**

Observe the IPC namespace:

```bash
readlink /proc/<PID>/ns/ipc
```

Observe System V IPC resources:

```bash
ipcs
ipcs -m
ipcs -s
ipcs -q
```

Observe `/dev/shm`:

```bash
df -h /dev/shm
ls -lh /dev/shm
findmnt /dev/shm
```

Enter the IPC namespace of a process:

```bash
sudo nsenter --target <PID> --ipc bash
```

Or with other useful namespaces:

```bash
sudo nsenter --target <PID> --ipc --mount --pid --fork bash
```

---

**Example: Chrome application in a container.**

Some applications like Chrome/Chromium in headless mode may use a lot of `/dev/shm`.

Possible symptom:

```text
crash du navigateur
erreurs de mémoire partagée
problèmes aléatoires en tests end-to-end
```

Diagnosis:

```bash
df -h /dev/shm
```

Possible solution with Docker:

```bash
docker run --shm-size=1g ...
```

Possible solution with Kubernetes:

```yaml
emptyDir:
  medium: Memory
```

Here, the problem is not only related to the IPC namespace but also to the mount and size of `/dev/shm`.

---

# 8.14. Guided Full Experience

**Compare host IPC and an isolated namespace.**

On the host:

```bash
readlink /proc/$$/ns/ipc
ipcs
```

We create an IPC namespace:

```bash
unshare --ipc bash
```

In the isolated shell:

```bash
readlink /proc/$$/ns/ipc
ipcs
```

We compare identifiers and visible resources.

---

**Enter the IPC namespace from a second terminal.**

In the isolated shell:

```bash
echo $$
sleep 1000
```

In a second terminal:

```bash
sudo nsenter --target <PID> --ipc bash
readlink /proc/$$/ns/ipc
ipcs
```

We see the same IPC namespace as the target process.

We exit:

```bash
exit
```

---

**Cleanup.**

In the isolated shell:

```bash
exit
```

If a `sleep` process was started:

```bash
kill <PID>
```

When the last process in the IPC namespace disappears, the namespace is destroyed, unless it is maintained by another reference.

---

# 8.15. Common Pitfalls

**Believing all local communications pass through the IPC namespace.**

The IPC namespace does not isolate all communication mechanisms.

For example:

- network sockets fall under the network namespace;

- Unix sockets may depend on the filesystem and mounts;

- anonymous pipes mainly depend on process relationships;

- signals depend on permissions and the PID namespace;

- shared files depend on the mount namespace and permissions.

Therefore, we must identify the exact communication mechanism.

---

**Confusing `/dev/shm` and IPC namespace.**

`/dev/shm` is a `tmpfs` mount.

It is often used for POSIX shared memory, but its behavior also depends on the mount namespace.

A `/dev/shm` issue may be related to:

- its size;

- its mount;

- permissions;

- the IPC namespace;

- container runtime

---

**Use `--ipc=host` to work around an issue.**

It might be tempting to solve a problem by running:

```bash
docker run --ipc=host ...
```

But this reduces isolation.

We must first understand the problem:

- insufficient size of `/dev/shm`?

- actual need to share IPC between processes?

- incorrect volume configuration?

- permission issues?

Often, a cleaner solution exists.

---

**Forgetting that IPC resources can persist.**

Some System V IPC resources can persist after a process ends if not properly removed.

We can see them with:

```bash
ipcs
```

And remove them with:

```bash
ipcrm
```

For example:

```bash
ipcrm -m <shmid>
ipcrm -s <semid>
ipcrm -q <msqid>
```

We use `ipcrm` with caution, as removing an IPC resource in use by an application can disrupt it.

---

# 8.17. What We Need to Remember

We remember the following points:

1. IPC stands for inter-process communication.

2. The IPC namespace isolates certain IPC resources between process groups.

3. It particularly concerns System V IPC: message queues, semaphores, and shared memory.

4. It also affects some POSIX IPC mechanisms.

5. The IPC namespace of a process is visible at `/proc/<PID>/ns/ipc`.

6. The `ipcs` command displays IPC resources visible in the current namespace.

7. `unshare --ipc bash` allows creating a new IPC namespace.

8. `nsenter --target <PID> --ipc bash` allows entering the IPC namespace of a process.

9. `/dev/shm` is often used for POSIX shared memory, but also depends on the mount namespace.

10. Docker typically creates an isolated IPC namespace per container.

11. `--ipc=host` shares the host's IPC namespace and reduces isolation.

12. Kubernetes offers `hostIPC: true`, an option to avoid without strong justification.

13. IPC issues can stem from the IPC namespace, but also from `/dev/shm`, permissions, mounts, or available space.

14. Some IPC resources can persist and require cleanup with `ipcrm`.

15. The IPC namespace is a useful isolation layer, but it does not replace other security mechanisms.

---

# Chapter 8 Conclusion

We have studied the IPC namespace, which isolates certain inter-process communication mechanisms.

We now know how to observe a process's IPC namespace, use `ipcs` to view System V IPC resources, create an IPC namespace with `unshare`, and enter an existing namespace with `nsenter`.

We have also understood that IPC should not be analyzed in isolation. In containerized environments, shared memory issues often involve `/dev/shm`, thus also the mount namespace and runtime configuration.

Most importantly, we remember that the IPC namespace prevents isolated processes from seeing or manipulating IPC resources of the host or another container. As always with namespaces, this isolation is useful but insufficient on its own: it must be combined with permissions, cgroups, capabilities, and security policies.

In the next chapter, we study the user namespace, one of the most important and subtle namespaces, as it allows being `root` within a namespace without being truly `root` on the host.

---

# Chapter 9 — User Namespace

## Chapter Objectives

In this chapter, we study the user namespace.

It is one of the most important namespaces, but also one of the most subtle. It isolates user and group identifiers, that is, UIDs and GIDs.

Its core idea is as follows:

```text
Nous pouvons être root dans un namespace sans être root sur l’hôte.
```

This may seem paradoxical at first, but it is a fundamental mechanism for rootless containers and privilege reduction.

By the end of this chapter, we will be able to:

- explain the role of the user namespace;

- understand UID/GID mappings;

- read `/proc/<PID>/uid_map` and `/proc/<PID>/gid_map`;

- create a user namespace with `unshare`;

- understand what it means to be `root` in a namespace;

- explain the link with capabilities;

- understand the role of `/etc/subuid` and `/etc/subgid`;

- understand the role of `newuidmap` and `newgidmap`;

- connect the dots with Docker, Podman, and rootless containers;

- identify the limitations and security risks.

---

# 9.1. Why Isolate Users?

**The Starting Problem.**

On a standard Linux system, users are identified by UIDs and GIDs.

We can display our identity with:

```bash
id
```

Example:

```text
uid=1000(user) gid=1000(user) groupes=1000(user),27(sudo)
```

The user `root` typically has UID `0`.

```text
uid=0(root)
```

On the host, UID `0` is extremely powerful. It can administer the system, modify sensitive files, manage processes, mount filesystems, configure the network, load certain parameters, and so on.

The problem is therefore:

```text
Comment permettre à un processus d’être root dans un environnement isolé,
sans lui donner les droits root sur toute la machine ?
```

The user namespace addresses this question.

---

**The Core Idea.**

A user namespace allows creating a mapping between the UIDs/GIDs seen inside the namespace and the actual UIDs/GIDs outside.

Conceptual example:

```text
Dans le namespace :
UID 0 → root

Sur l’hôte :
UID 0 du namespace correspond à UID 1000
```

The process believes it is root within its namespace, but the kernel knows that outside, it corresponds to a non-privileged user.

This is the UID/GID mapping mechanism.

---

# 9.2. Understanding UID, GID, and root

**UID.**

The UID identifies a user.

Common examples:

```text
UID 0     → root
UID 1000  → premier utilisateur classique sur beaucoup de distributions
UID 33    → www-data sur Debian/Ubuntu
```

We can see our current UID with:

```bash
id -u
```

---

**GID.**

The GID identifies a group.

We can see our primary group with:

```bash
id -g
```

And all our groups with:

```bash
id
```

Groups allow granting permissions to multiple users.

---

**Root Is Not Just a Name.**

`root` is not magical because it is called `root`.

It is special because its UID is `0`.

We can verify this:

```bash
id root
```

Typical output:

```text
uid=0(root) gid=0(root) groupes=0(root)
```

The user namespace specifically allows presenting UID `0` inside while mapping it to a non-root UID outside.

---

# 9.3. Observing the Current User Namespace

**With `/proc/<PID>/ns/user`.**

We observe the user namespace of our current shell:

```bash
readlink /proc/$$/ns/user
```

Example:

```text
user:[4026531837]
```

We compare it with PID 1:

```bash
readlink /proc/1/ns/user
```

If the two values are identical, our shell shares the same user namespace as PID 1.

---

**Reading UID/GID Mappings.**

The mappings for the current process are visible in:

```bash
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

On a standard system, in the initial namespace, we can see:

```text
         0          0 4294967295
```

This means:

```text
UID interne 0 correspond à UID externe 0
pour une très grande plage d’UID.
```

In other words, in the initial user namespace, identifiers are the same inside and outside.

---

# 9.4. Format of `uid_map` and `gid_map`

**Structure of a Line.**

A line in `uid_map` or `gid_map` has three columns:

```text
ID_dans_le_namespace   ID_dans_le_parent   taille_de_la_plage
```

Example:

```text
         0       1000          1
```

We read:

```text
UID 0 dans le namespace
correspond à UID 1000 dans le namespace parent
pour une plage de taille 1.
```

This means only internal UID `0` is mapped to external UID `1000`.

---

**Example with a Wider Range.**

Another example:

```text
         0     100000      65536
```

We read:

```text
UID 0 à 65535 dans le namespace
correspondent à UID 100000 à 165535 dans le parent.
```

This allows a container to have many internal users without directly using the host's real UIDs.

---

**Why Mappings Are Essential.**

Without mapping, the kernel would not know how to translate internal identifiers to the outside.

A file created by a process inside the namespace must have a real owner on the host.

The mapping answers this question:

```text
Quand le processus dit “je suis UID 0”, quel UID réel utilise-t-on sur l’hôte ?
```

This is a central question for file permissions, bind mounts, and rootless containers.

---

# 9.5. Creating a Simple User Namespace

**With `unshare --user`.**

We can create a user namespace:

```bash
unshare --user bash
```

In this shell:

```bash
id
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

Depending on the configuration, we may see a situation where mappings are empty or limited.

Creating a raw user namespace is not always very practical.

We often use a more pedagogical option:

```bash
unshare --user --map-root-user bash
```

---

**With `--map-root-user`.**

We run:

```bash
unshare --user --map-root-user bash
```

In the shell:

```bash
id
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

Possible output:

```text
uid=0(root) gid=0(root) groupes=0(root)
```

Then:

```text
         0       1000          1
```

This means that we are root inside the namespace, but this root UID is mapped to our actual UID on the host.

---

**Verify that we are not root on the host.**

Inside the namespace:

```bash
id
```

We see:

```text
uid=0(root)
```

But if we try to write to a sensitive host file, for example:

```bash
touch /root/test-userns
```

we generally get:

```text
Permission denied
```

This shows that our internal root is not global root on the host.

We are root in the namespace, not in the entire system.

---

# 9.6. Root in the namespace, normal user on the host

**Example with a file.**

On the host, we create a test directory:

```bash
mkdir -p /tmp/userns-demo
```

We run:

```bash
unshare --user --map-root-user bash
```

Inside the namespace:

```bash
id
touch /tmp/userns-demo/fichier.txt
ls -ln /tmp/userns-demo/fichier.txt
```

We can see inside:

```text
-rw-r--r-- 1 0 0 ... fichier.txt
```

From the host, in another terminal:

```bash
ls -ln /tmp/userns-demo/fichier.txt
```

We can see:

```text
-rw-r--r-- 1 1000 1000 ... fichier.txt
```

The same file has a different interpretation depending on the mapping.

---

**Same file, two different readings.**

Inside the namespace:

```text
propriétaire : UID 0
```

On the host:

```text
propriétaire : UID 1000
```

This is not a contradiction.

It is the consequence of the UID mapping.

We note:

```text
Le namespace user modifie la traduction des identifiants.
Il ne change pas magiquement les permissions réelles de l’hôte.
```

---

# 9.7. User namespace and capabilities

**Reminder on capabilities.**

Under Linux, root privileges are divided into capabilities called capabilities.

Examples:

```text
CAP_SYS_ADMIN
CAP_NET_ADMIN
CAP_CHOWN
CAP_SETUID
CAP_SETGID
CAP_KILL
CAP_DAC_OVERRIDE
```

We can see the capabilities of the current shell with:

```bash
grep Cap /proc/$$/status
```

or:

```bash
capsh --print
```

if the tool is installed.

---

**Capabilities in a user namespace.**

When we are root in a user namespace, we can have capabilities inside that namespace.

But these capabilities do not necessarily apply to the entire host.

Example:

```bash
unshare --user --map-root-user bash
id
grep Cap /proc/$$/status
```

We can see effective capabilities inside the namespace.

But this does not mean we can do anything on the host.

---

**Example: mounting a filesystem.**

In some cases, being root in a user namespace can allow certain operations that would otherwise be forbidden, for example mounting certain filesystem types allowed within a combined mount namespace.

Pedagogical example:

```bash
unshare --user --map-root-user --mount bash
mkdir -p /tmp/userns-mnt
mount -t tmpfs tmpfs /tmp/userns-mnt
```

Depending on the distribution and kernel configuration, this may work.

But this does not mean we have all the host's root privileges.

The scope of capabilities is limited by the user namespace and kernel rules.

---

**`CAP_SYS_ADMIN`: a very broad capability.**

`CAP_SYS_ADMIN` is often described as a very powerful capability.

It covers many system operations.

In a user namespace, having `CAP_SYS_ADMIN` inside allows certain actions within associated namespaces, but not necessarily on the host.

Therefore, we must always ask:

```text
Dans quel user namespace cette capability est-elle effective ?
Sur quelles ressources s’applique-t-elle ?
Le namespace propriétaire de la ressource est-il le même ?
```

---

# 9.8. GID mappings and difficulty with groups

**Why GID mapping can be more complex.**

Group mapping can be trickier than user mapping.

Linux prevents certain unauthorized group manipulations, particularly to avoid a user gaining group rights they do not actually possess.

This is why writing to `gid_map` is restricted.

---

**`setgroups`.**

We can see a file:

```bash
cat /proc/$$/setgroups
```

In some cases, before writing to `gid_map`, we need to disable `setgroups`:

```bash
echo deny > /proc/<PID>/setgroups
```

This rule prevents unprivileged processes from manipulating groups in a dangerous way.

Tools like `unshare --map-root-user` often hide this complexity for simple cases.

---

# 9.9. `/etc/subuid` and `/etc/subgid`

**Why do we need subordinate ranges?.**

For a complete rootless container, it is not always sufficient to map only:

```text
UID 0 interne → UID 1000 externe
```

A container can contain multiple internal users:

```text
root
www-data
postgres
redis
app
```

We therefore need an external UID/GID range reserved for the user.

This is the role of:

```bash
/etc/subuid
/etc/subgid
```

---

**Example of `/etc/subuid`.**

We can read:

```bash
cat /etc/subuid
```

Example:

```text
user:100000:65536
```

This means:

```text
L’utilisateur user peut utiliser la plage d’UID subordonnés
de 100000 à 165535
pour ses user namespaces.
```

The same principle applies for:

```bash
cat /etc/subgid
```

---

**Typical rootless mapping.**

A rootless container can use a mapping like:

```text
         0     100000      65536
```

This means:

```text
UID 0 dans le conteneur      → UID 100000 sur l’hôte
UID 1 dans le conteneur      → UID 100001 sur l’hôte
...
UID 65535 dans le conteneur  → UID 165535 sur l’hôte
```

Thus, the container's internal users correspond to non-privileged UIDs on the host.

---

# 9.10. `newuidmap` and `newgidmap`

**Purpose of these tools.**

The tools:

```bash
newuidmap
newgidmap
```

allow controlled configuration of UID/GID mappings for a process.

They notably verify that the user has permission to use the ranges specified in:

```text
/etc/subuid
/etc/subgid
```

These tools are used by systems such as:

- Podman rootless;
- Buildah;
- certain rootless OCI runtimes;
- sandboxing tools.

---

**Why not write directly to `uid_map`?.**

Technically, mappings are exposed in:

```bash
/proc/<PID>/uid_map
/proc/<PID>/gid_map
```

But direct writing is subject to strict rules.

For advanced mappings, we use `newuidmap` and `newgidmap` to avoid granting excessive privileges.

---

**Conceptual example.**

For a target process `<PID>`, a rootless tool can configure:

```bash
newuidmap <PID> 0 100000 65536
newgidmap <PID> 0 100000 65536
```

This means:

```text
Dans le namespace du processus <PID>,
les UID/GID 0 à 65535 sont mappés vers 100000 à 165535 sur l’hôte.
```

In practice, we don't always do this manually. Container tools do it for us.

---

# 9.11. User namespace and rootless containers

**What is a rootless container?.**

A rootless container is a container launched without root privileges on the host.

The user launching the container is a regular user.

Inside the container, the process can see:

```text
uid=0(root)
```

But on the host, it corresponds to a non-privileged UID or a subordinate range.

---

**Why is this important?.**

Rootless containers reduce risks.

If a process partially escapes its container, it doesn't directly arrive with the host's root privileges.

This doesn't make the system invulnerable, but it significantly reduces certain impacts.

We note:

```text
Rootless ne veut pas dire sans risque.
Rootless veut dire sans root réel sur l’hôte.
```

---

**Podman rootless.**

Podman is often used in rootless mode.

When launching a rootless container, Podman uses:

- user namespace;
- UID/GID mappings;
- adapted cgroups;
- rootless networking;
- user-adapted storage;
- OCI runtime.

We can inspect mappings from the host by finding the process PID and reading:

```bash
cat /proc/<PID>/uid_map
cat /proc/<PID>/gid_map
```

---

**Docker rootless.**

Docker also offers a rootless mode.

The principle remains similar: the daemon and containers operate without global root privileges.

Again, user namespaces and the `/etc/subuid` and `/etc/subgid` ranges are essential.

---

# 9.12. User namespace and mounted files

**The problem with bind mounts.**

User namespaces can create surprises with volumes and bind mounts.

Example:

```text
Dans le conteneur :
un fichier appartient à root:root

Sur l’hôte :
le même fichier appartient à 100000:100000
```

Or conversely:

```text
Sur l’hôte :
fichier appartient à UID 1000

Dans le conteneur :
ce fichier peut apparaître comme nobody ou comme un UID non mappé
```

This depends on the mapping.

---

**Unmapped UIDs.**

If a file belongs to a UID not mapped in the namespace, it may appear with a special or unexpected identifier.

In some cases, it may appear as:

```text
nobody
```

or as an unresolved numeric UID.

This can cause permission errors in rootless containers.

---

**Diagnosis.**

To diagnose, we use:

Inside the container or namespace:

```bash
id
ls -ln /chemin
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

On the host:

```bash
ls -ln /chemin
```

We compare numeric UIDs/GIDs.

We must reason numerically, not just with user names.

---

# 9.13. User namespace and security

**What the user namespace protects against.**

The user namespace allows reducing real privileges on the host.

It enables, for example:

- having root inside the container without root on the host;

- to limit the effects of a compromise;

- to run containers without a root daemon;

- to delegate certain isolations to non-privileged users.

This is an important security building block.

---

**What it does not protect alone.**

The user namespace is insufficient on its own.

We must also consider:

- mount, PID, network, and IPC namespaces;

- cgroups;

- capabilities;

- seccomp;

- AppArmor or SELinux;

- file permissions;

- exposed mounts;

- kernel vulnerabilities;

- runtime configuration.

A rootless container with a misconfigured bind mount can still expose sensitive data.

---

**Historical risks and attack surface.**

User namespaces increase the amount of kernel code accessible to non-privileged users.

Some distributions have long disabled or restricted unprivileged user namespaces for security reasons.

We must understand the balance:

```text
Avantage : conteneurs rootless et isolation plus fine.
Risque : surface d’attaque noyau exposée aux utilisateurs non privilégiés.
```

The right decision depends on the context:

- developer workstation;

- shared server;

- Kubernetes cluster;

- sensitive production environment;

- personal machine;

- hardened system.

---

# 9.14. Interaction with Other Namespaces

**User namespace as a foundation for privileges.**

The user namespace is unique because it influences permissions on other namespaces.

Creating certain namespaces or performing specific operations may be allowed if we have the necessary capabilities in the appropriate user namespace.

For example, we can combine:

```bash
unshare --user --map-root-user --mount bash
```

Then perform certain allowed mounts.

---

**With the mount namespace.**

The user namespace sometimes allows a non-privileged user to create a mount namespace and perform limited mounts.

Example:

```bash
unshare --user --map-root-user --mount bash
mount -t tmpfs tmpfs /tmp/test
```

Depending on the configuration, this may work without `sudo`.

---

**With the network namespace.**

Creating a network namespace may require privileges.

But combined with a user namespace, some environments allow:

```bash
unshare --user --map-root-user --net bash
```

We are then root in the user namespace and can have certain capabilities in the created network namespace.

However, connecting this namespace to the external network often requires privileges or specific tools.

This is why rootless containers use special solutions for networking.

---

# 9.15. Guided Full Experience

**Create an internal root user namespace.**

We launch:

```bash
unshare --user --map-root-user bash
```

In the shell:

```bash
echo "Identité dans le namespace :"
id

echo "Namespace user :"
readlink /proc/$$/ns/user

echo "Mapping UID :"
cat /proc/$$/uid_map

echo "Mapping GID :"
cat /proc/$$/gid_map
```

We observe that we are root in the namespace.

---

**Test the limits of this root.**

Still within the namespace:

```bash
touch /tmp/test-userns
ls -ln /tmp/test-userns
```

Then:

```bash
touch /root/test-userns
```

We should generally get:

```text
Permission denied
```

We are root in the namespace, but not root on the host.

---

**Compare from the host.**

In another terminal:

```bash
ls -ln /tmp/test-userns
```

We observe the actual owner of the file on the host.

If the mapping is:

```text
0 1000 1
```

the file created as root in the namespace often appears as owned by UID `1000` on the host.

---

**Exit.**

We exit:

```bash
exit
```

When the last process of the namespace disappears, the user namespace also disappears, unless it is kept by a reference.

---

# 9.16. Practical Case: Understanding a Rootless Permissions Issue

**Situation.**

We run a rootless container with a volume mounted from the host.

The application inside the container displays:

```text
Permission denied
```

Yet, inside the container, it appears to run as root.

Why?

---

**Analysis.**

We must check:

Inside the container:

```bash
id
ls -ln /data
cat /proc/$$/uid_map
cat /proc/$$/gid_map
```

On the host:

```bash
ls -ln /chemin/hote
cat /etc/subuid
cat /etc/subgid
```

We compare the numeric UID/GID.

---

**Possible explanation.**

The file on the host belongs to:

```text
UID 1000
```

But in the rootless container, the internal expected UID might correspond to:

```text
UID 100000 sur l’hôte
```

The container thus sees a owner that does not match the expected internal user.

We must adjust:

- permissions;

- ownership;

- the mapping;

- the mount mode;

- the runtime configuration;

- or the user used in the container.

---

# 9.17. Common Pitfalls

**Believing that root in the namespace is root on the host.**

This is the main mistake.

We must always distinguish between:

```text
root interne
root externe
```

The internal root has rights within the namespace, not necessarily on the entire host.

---

**Reasoning with names instead of numeric UIDs.**

Names like `root`, `user`, `www-data` come from files such as:

```text
/etc/passwd
/etc/group
```

But the kernel primarily reasons with numbers.

Therefore, we must use:

```bash
ls -ln
id -u
id -g
```

to truly understand permissions.

---

**Forgetting about `/etc/subuid` and `/etc/subgid`.**

Rootless containers require subordinate ranges.

If they are missing or incorrect, we may encounter:

- launch errors;

- incomplete mappings;

- permission issues;

- inability to use certain internal users.

---

**Confusing user namespaces with cgroups.**

The user namespace concerns identifiers and privileges.

Cgroups concern resources.

Being root in a user namespace does not mean we can consume CPU and memory without limits.

For that, we must look at cgroups.

---

**Forgetting about capabilities.**

Even if we are UID 0 in a namespace, the allowed operations also depend on capabilities.

We must check:

```bash
grep Cap /proc/$$/status
```

or:

```bash
capsh --print
```

---

# 9.19. What We Must Remember

We remember the following points:

1. The user namespace isolates UIDs and GIDs.

2. It allows being root in a namespace without being root on the host.

3. The user namespace of a process is visible with `/proc/<PID>/ns/user`.

4. UID/GID mappings are visible in `/proc/<PID>/uid_map` and `/proc/<PID>/gid_map`.

5. A mapping line contains: internal ID, external ID, range size.

6. `unshare --user --map-root-user bash` allows creating a simple user namespace.

7. Internal root does not mean external root.

8. Files may appear to have different owners depending on the namespace.

9. We must reason with numeric UIDs/GIDs.

10. Capabilities are interpreted within the context of a user namespace.

11. `/etc/subuid` and `/etc/subgid` define the available subordinate ranges.

12. `newuidmap` and `newgidmap` are used to configure advanced mappings.

13. Rootless containers heavily rely on user namespaces.

14. Bind mounts can cause permission issues with mappings.

15. The user namespace reduces some risks but does not replace other security mechanisms.

16. User namespaces also increase the kernel attack surface accessible to unprivileged users.

17. We must always analyze mappings, capabilities, mounts, and cgroups together.

---

# Chapter 9 Conclusion

We have studied the user namespace, one of the most powerful and subtle mechanisms in Linux.

We now know that it allows isolating user and group identifiers, creating an environment where a process appears as `root`, while still being mapped to a non-privileged user on the host.

We have understood the central role of files `uid_map` and `gid_map`, the ranges `/etc/subuid` and `/etc/subgid`, as well as the tools `newuidmap` and `newgidmap`.

Most importantly, we remember that the user namespace is an essential building block for rootless containers. It enhances security by avoiding granting real root privileges to a container, but it also introduces significant complexity around permissions, mounted files, capabilities, and mappings.

In the next chapter, we study the cgroup namespace, which isolates the view of cgroups, and clarify the difference between the cgroup namespace and cgroups themselves.

---

## Supplement 2026 — rootless and ownership in other namespaces

A user namespace is special because the capability checks for other namespaces are tied to the **user namespace owner** of those objects. When a process creates a user namespace along with, for example, a UTS or mount namespace, the kernel first creates the user namespace and then attaches the other namespaces to it. This mechanism allows an unprivileged user to obtain powerful capabilities **within their isolated environment** without becoming root in the host's initial user namespace.

This difference explains how many rootless containers work. It also explains why "I am UID 0 inside the container" never automatically means "I am root on the host."

---

# Chapter 10 — Cgroup Namespace

## Chapter Objectives

In this chapter, we examine the cgroup namespace.

This namespace is often misunderstood because its name closely resembles cgroups themselves. However, we must distinguish two things:

```text
Les cgroups limitent, mesurent et organisent les ressources.

Le namespace cgroup isole la vue que les processus ont de leur position dans l’arborescence des cgroups.
```

In other words, the cgroup namespace does not directly limit memory, CPU, or processes. It masks or transforms how a process views its attachment to cgroups.

By the end of this chapter, we will be able to:

- explain what the cgroup namespace is;

- distinguish between cgroup namespace and cgroups;

- read `/proc/self/cgroup`;

- understand why this view is important in containers;

- connect it to Docker, Podman, systemd, and Kubernetes;

- understand the limitations of the cgroup namespace;

- diagnose a process's position within cgroups.

---

# 10.1. Recap: What Are Cgroups?

**General Definition.**

Cgroups, or _control groups_, are a Linux kernel mechanism that allows grouping processes to:

- limit their resource consumption;

- measure their consumption;

- organize processes by service, user, container, or pod;

- apply control policies.

Cgroups can control or measure various types of resources:

```text
CPU
mémoire
I/O disque
nombre de processus
périphériques
pression de ressources
```

We use cgroups whenever we start systemd services, Docker containers, Kubernetes pods, or environments with resource limits.

---

**Simple Example.**

A process can be placed in a cgroup that limits its memory to 512 MiB.

In this case, even if the machine has 32 GiB of RAM, the process cannot exceed the limit imposed by its cgroup.

If it exceeds this limit, it may be killed by the kernel with an OOM event.

We can see that cgroups address a different question than namespaces:

```text
Namespaces : que voit le processus ?
Cgroups    : que peut consommer le processus ?
```

---

# 10.2. Why a Cgroup Namespace?

**The Problem of the Cgroup View.**

Without a cgroup namespace, a process can see its full path in the host's cgroup tree.

We can read:

```bash
cat /proc/self/cgroup
```

Possible example on the host:

```text
0::/user.slice/user-1000.slice/session-3.scope
```

In a container, without this view isolation, we might see a highly revealing path:

```text
0::/system.slice/docker-8c5f2a9c4e7d9f.scope
```

or:

```text
0::/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod123456.slice/cri-containerd-abcdef.scope
```

This information reveals the internal organization of the host or cluster.

The cgroup namespace allows presenting a cleaner and more isolated view.

---

**What the Cgroup Namespace Isolates.**

The cgroup namespace primarily isolates the view of cgroup paths visible in:

```bash
/proc/<PID>/cgroup
/proc/self/cgroup
```

In an isolated cgroup namespace, a process can see its position as:

```text
0::/
```

whereas, from the host, the same process is actually placed deeper in the tree:

```text
0::/system.slice/docker-xxxx.scope
```

The cgroup namespace does not necessarily move the process. It changes the apparent root from which the process views its attachment.

---

**What the Cgroup Namespace Does Not Do.**

The cgroup namespace does not directly define resource limits.

It does not say:

```text
Ce processus a droit à 512 Mio de RAM.
Ce processus a droit à 2 CPU.
Ce processus peut créer 100 processus au maximum.
```

These limits are defined by the cgroups themselves, via cgroup controllers.

The cgroup namespace instead addresses:

```text
À quoi ressemble l’arborescence cgroup depuis le point de vue du processus ?
```

# 10.3. Observe the current cgroup namespace

**With `/proc/<PID>/ns/cgroup`.**

Like other namespaces, a process's cgroup namespace is visible in:

```bash
/proc/<PID>/ns/cgroup
```

For our current shell:

```bash
readlink /proc/$$/ns/cgroup
```

Example:

```text
cgroup:[4026531835]
```

We can compare with PID 1:

```bash
readlink /proc/1/ns/cgroup
```

If the values are identical, our shell shares the same cgroup namespace as PID 1.

---

**Compare two processes.**

We can compare:

```bash
echo "Shell courant : $(readlink /proc/$$/ns/cgroup)"
echo "PID 1         : $(readlink /proc/1/ns/cgroup)"
```

Same value:

```text
Shell courant : cgroup:[4026531835]
PID 1         : cgroup:[4026531835]
```

The two processes share the same cgroup namespace.

Different values:

```text
Shell courant : cgroup:[4026533000]
PID 1         : cgroup:[4026531835]
```

The two processes have different cgroup views.

---

# 10.4. Read `/proc/self/cgroup`

**Basic command.**

We read:

```bash
cat /proc/self/cgroup
```

On a system using cgroups v2, we can see:

```text
0::/user.slice/user-1000.slice/session-3.scope
```

The cgroups v2 format is often:

```text
0::/chemin/du/cgroup
```

The important part is the path after the second `:`.

---

**Format with cgroups v1.**

On a system with cgroups v1 or a hybrid mode, we can see multiple lines:

```text
12:memory:/user.slice
11:cpu,cpuacct:/user.slice
10:pids:/user.slice
9:devices:/user.slice
```

The general format is:

```text
hiérarchie:contrôleurs:chemin
```

Example:

```text
11:cpu,cpuacct:/docker/abcdef
```

This means that for the `cpu` and `cpuacct` controllers, the process is in the cgroup `/docker/abcdef`.

---

**Interpretation.**

`/proc/self/cgroup` tells us where the current process is located within the cgroup hierarchies.

But be careful:

```text
Il nous donne une vue.
Cette vue peut être modifiée par le namespace cgroup.
```

From inside a container, we can see:

```text
0::/
```

Whereas from the host, the same process is in a more detailed path.

---

# 10.5. Difference between cgroups and cgroup namespace

**Cgroups control resources.**

Cgroups are active even without an isolated cgroup namespace.

They can define:

```text
memory.max
cpu.max
pids.max
io.max
```

Examples with cgroups v2:

```bash
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/cpu.max
cat /sys/fs/cgroup/pids.max
```

These files describe the limits and consumption of the current cgroup.

---

**The cgroup namespace controls the view.**

The cgroup namespace does not create these limits.

It rather influences how the process views its path in `/proc/self/cgroup`.

We can summarize:

| Mechanism | Role |
|---|---|
| cgroups | control and measure resources |
| cgroup namespace | isolate the view of cgroup paths |
| `/proc/self/cgroup` | displays the process's position in cgroups |
| `/sys/fs/cgroup` | exposes controllers and limit files |

---

**Analogy.**

We can draw an analogy with the mount namespace.

The mount namespace does not create files. It changes how mounts are visible.

Similarly, the cgroup namespace does not create limits. It changes how the cgroup tree is visible.

---

# 10.6. Cgroups v1 and cgroups v2

**Why this distinction matters.**

To understand the cgroup namespace, we need to know that Linux has had two major versions of cgroups:

```text
cgroups v1
cgroups v2
```

Both models organize resources differently.

Modern systems increasingly use cgroups v2, especially with systemd, recent Docker, and recent Kubernetes.

---

**Cgroups v1.**

With cgroups v1, each controller can have its own hierarchy.

We can have:

```text
memory → une hiérarchie
cpu    → une autre hiérarchie
pids   → une autre hiérarchie
```

This makes analysis sometimes complex.

In `/proc/self/cgroup`, we often see multiple lines.

Example:

```text
12:memory:/docker/abcdef
11:cpu,cpuacct:/docker/abcdef
10:pids:/docker/abcdef
```

---

**Cgroups v2.**

With cgroups v2, we have a unified hierarchy.

In `/proc/self/cgroup`, we often see a single line:

```text
0::/user.slice/user-1000.slice/session-3.scope
```

The control files are located in the unified hierarchy, often mounted on:

```bash
/sys/fs/cgroup
```

Examples:

```bash
cat /sys/fs/cgroup/cgroup.controllers
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/cpu.max
```

---

# 10.7. Observe cgroups v2 limits

**Memory.**

We can read the memory consumed by the current cgroup:

```bash
cat /sys/fs/cgroup/memory.current
```

The value is in bytes.

We can read the limit:

```bash
cat /sys/fs/cgroup/memory.max
```

Possible output:

```text
max
```

This means there is no explicit limit at this level.

Or:

```text
536870912
```

This corresponds to 512 MiB.

---

**CPU.**

We read:

```bash
cat /sys/fs/cgroup/cpu.max
```

Possible output:

```text
max 100000
```

This means there is no explicit CPU quota.

Another example:

```text
200000 100000
```

This means that the cgroup can use 200,000 microseconds of CPU per period of 100,000 microseconds, which is approximately 2 CPUs.

---

**Number of processes.**

We read:

```bash
cat /sys/fs/cgroup/pids.current
cat /sys/fs/cgroup/pids.max
```

Example:

```text
pids.current → 42
pids.max     → 512
```

This means that the cgroup currently contains 42 processes or threads, with a limit of 512.

---

# 10.8. Create a cgroup namespace with `unshare`

**Simple experiment.**

We can create a cgroup namespace with:

```bash
unshare --cgroup bash
```

In the shell:

```bash
readlink /proc/$$/ns/cgroup
cat /proc/self/cgroup
```

We compare with the host in another terminal:

```bash
readlink /proc/<PID_DU_SHELL>/ns/cgroup
readlink /proc/1/ns/cgroup
```

We should see that the cgroup namespace can be different.

---

**Permissions.**

Depending on the distribution and configuration, this command may fail:

```bash
unshare --cgroup bash
```

Possible error:

```text
unshare: unshare failed: Operation not permitted
```

We can test with:

```bash
sudo unshare --cgroup bash
```

Or in some cases:

```bash
unshare --user --map-root-user --cgroup bash
```

Permissions depend heavily on the system, kernel version, and security policies.

---

**What we observe.**

In a new cgroup namespace, the contents of:

```bash
cat /proc/self/cgroup
```

may become shorter or show a different root.

But we must understand clearly:

```text
Nous avons isolé la vue.
Nous n’avons pas nécessairement créé une nouvelle limite mémoire ou CPU.
```

---

# 10.9. Connection with systemd

**systemd organizes processes into cgroups.**

On many modern distributions, systemd organizes services and sessions into cgroups.

Examples:

```text
system.slice
user.slice
machine.slice
```

We can view the status of a service:

```bash
systemctl status ssh
```

or:

```bash
systemctl status nginx
```

systemd often displays the cgroup of the service.

---

**`systemd-cgls`.**

We can display the cgroup tree with:

```bash
systemd-cgls
```

Conceptual output:

```text
Control group /:
├─user.slice
│ └─user-1000.slice
│   └─session-3.scope
└─system.slice
  ├─ssh.service
  └─docker.service
```

This view is very useful for understanding where processes are located.

---

**`systemd-cgtop`.**

We can view a dynamic display with:

```bash
systemd-cgtop
```

This shows resource consumption by cgroup:

- CPU;
- memory;
- tasks;
- I/O according to configuration.

This is a more service-oriented view than `top`.

---

**systemd limitations.**

systemd can set resource limits for a service.

Example in a systemd unit:

```ini
[Service]
MemoryMax=512M
CPUQuota=200%
TasksMax=512
```

These parameters are applied via cgroups.

The cgroup namespace may hide part of the path seen by the process, but the limits remain effective.

---

# 10.12. Cgroup namespace and `/proc`

**`/proc/<PID>/cgroup`.**

For a given process:

```bash
cat /proc/<PID>/cgroup
```

We see its cgroup position from our perspective.

In some cases, we must compare:

```bash
cat /proc/<PID>/cgroup
sudo nsenter --target <PID> --cgroup cat /proc/self/cgroup
```

This helps understand if the view changes with the cgroup namespace.

---

**`/proc/<PID>/ns/cgroup`.**

We read:

```bash
readlink /proc/<PID>/ns/cgroup
```

This tells us which cgroup namespace the process is in.

Two processes with the same symbolic link share the same cgroup view.

---

**`/sys/fs/cgroup`.**

The directory:

```bash
/sys/fs/cgroup
```

exposes cgroup control files.

It also depends on the mount namespace and what is mounted.

In a container, the view of `/sys/fs/cgroup` can be:

- complete;
- partial;
- read-only;
- hidden;
- tailored to the container's cgroup.

Therefore, we must cross-reference three things:

```text
/proc/self/cgroup        → position vue par le processus
/proc/self/ns/cgroup     → namespace cgroup
/sys/fs/cgroup           → interface de contrôle montée
```

---

# 10.13. Practical case: understanding a memory limit

**Launching a limited container.**

We launch:

```bash
docker run --rm -it --memory=256m alpine sh
```

Inside the container:

```sh
cat /proc/self/cgroup
cat /sys/fs/cgroup/memory.max 2>/dev/null
cat /sys/fs/cgroup/memory.current 2>/dev/null
```

On cgroups v2, we can see:

```text
memory.max     → 268435456
memory.current → valeur courante
```

This corresponds to 256 MiB.

---

**Interpretation.**

Even if the container sometimes sees a simplified cgroup view, the limit is properly applied by the kernel.

We therefore distinguish:

```text
Vue cgroup dans /proc/self/cgroup
Limite effective dans les fichiers cgroup
```

The cgroup namespace may change the first, but not eliminate the second.

---

# 10.14. Practical case: comparing host and container

**Host side.**

We launch:

```bash
docker run --rm -d --name cgroup-demo --memory=512m alpine sleep 1000
pid=$(docker inspect --format '{{.State.Pid}}' cgroup-demo)
```

On the host:

```bash
echo "Namespace cgroup du conteneur :"
sudo readlink /proc/$pid/ns/cgroup

echo "Namespace cgroup de l'hôte :"
readlink /proc/1/ns/cgroup

echo "Vue cgroup depuis l'hôte :"
sudo cat /proc/$pid/cgroup
```

---

**Container side.**

We run:

```bash
docker exec cgroup-demo sh -c '
echo "Vue depuis le conteneur :"
cat /proc/self/cgroup
echo
echo "Limite mémoire éventuelle :"
cat /sys/fs/cgroup/memory.max 2>/dev/null || true
'
```

We compare the results.

We can observe that:

- the cgroup path seen from the host is more detailed;
- the path seen from the container may be simplified;
- the memory limit remains visible or applied depending on how `/sys/fs/cgroup` is mounted.

---

**Cleanup.**

```bash
docker rm -f cgroup-demo
```

---

# 10.15. Common Pitfalls

**Confusing cgroup namespace with cgroups.**

This is the main pitfall.

We must remember:

```text
Le namespace cgroup isole la vue.
Les cgroups contrôlent les ressources.
```

Creating a cgroup namespace does not automatically limit memory, CPU, or processes.

---

**Believing that `/proc/self/cgroup` always shows the actual host path.**

In a container, `/proc/self/cgroup` may be intentionally simplified.

We must not assume that this path corresponds to the full host path.

To see the actual path, we must observe from the host.

---

**Believing that `/sys/fs/cgroup` is always complete.**

In a container, `/sys/fs/cgroup` may be:

- absent;

- partially mounted;

- read-only;

- limited to the container's cgroup;

- different depending on cgroups v1 or v2.

We must therefore always verify:

```bash
findmnt /sys/fs/cgroup
cat /proc/self/mountinfo | grep cgroup
```

---

**Confusing Kubernetes limits with cgroup namespace.**

In Kubernetes, CPU/memory limits come from cgroups.

The cgroup namespace may hide the exact path.

But if a pod is `OOMKilled`, it is a cgroup limit that is in effect, not the cgroup namespace itself.

---

# 10.16. Cgroup Diagnostics

**Questions to ask.**

When diagnosing a cgroup issue, we ask:

```text
Dans quel cgroup est le processus ?
Sommes-nous dans cgroups v1 ou v2 ?
Quelle est la limite mémoire ?
Quelle est la consommation mémoire courante ?
Quelle est la limite CPU ?
Quelle est la limite pids ?
La vue est-elle celle de l’hôte ou celle du conteneur ?
Le namespace cgroup masque-t-il le chemin réel ?
/sys/fs/cgroup est-il monté correctement ?
systemd organise-t-il ce processus ?
Kubernetes impose-t-il une limite ?
```

---

**Useful commands.**

For the namespace:

```bash
readlink /proc/<PID>/ns/cgroup
```

For cgroup position:

```bash
cat /proc/<PID>/cgroup
cat /proc/self/cgroup
```

For cgroups v2:

```bash
cat /sys/fs/cgroup/cgroup.controllers
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/cpu.max
cat /sys/fs/cgroup/pids.current
cat /sys/fs/cgroup/pids.max
```

For systemd:

```bash
systemd-cgls
systemd-cgtop
systemctl status <service>
```

For Docker:

```bash
docker stats
docker inspect <container>
```

For Kubernetes:

```bash
kubectl top pod
kubectl describe pod
kubectl get events
```

---

# 10.17. Security and cgroup Namespace

**Why hide the cgroup view?**

Hiding or simplifying cgroup paths can prevent revealing:

- host organization;

- service names;

- container identifiers;

- Kubernetes structure;

- systemd paths;

- runtime information.

This is not an absolute security barrier, but it reduces exposure of internal information.

---

**Writing to `/sys/fs/cgroup`.**

Allowing a container to freely write to `/sys/fs/cgroup` can be dangerous.

A process might attempt to:

- modify its limits;

- move processes;

- create sub-cgroups;

- disrupt the expected organization.

This is why `/sys/fs/cgroup` is often mounted read-only or restricted in containers.

---

**The cgroup namespace does not replace security policies.**

We must always combine:

```text
namespaces
cgroups
capabilities
seccomp
AppArmor ou SELinux
montages contrôlés
utilisateur non-root
root filesystem en lecture seule si possible
```

The cgroup namespace is just one layer among others.

---

# 10.19. Key Takeaways

We retain the following points:

1. Cgroups control and measure resources.
2. The cgroup namespace isolates the view of cgroup paths.
3. The cgroup namespace does not directly limit CPU, memory, or pids.
4. `/proc/<PID>/ns/cgroup` identifies the cgroup namespace of a process.
5. `/proc/self/cgroup` displays the cgroup position as seen by the process.
6. With cgroups v2, we often have a unified hierarchy.
7. With cgroups v1, we can have multiple hierarchies per controller.
8. `/sys/fs/cgroup` exposes control and measurement files.
9. Systemd organizes services into cgroups.
10. Docker uses cgroups to apply `--memory`, `--cpus`, and `--pids-limit`.
11. Kubernetes translates `requests` and `limits` into cgroup configuration on nodes.
12. `OOMKilled` is related to exceeding a memory cgroup limit.
13. The cgroup namespace can hide the actual host path.
14. In a container, `/proc/self/cgroup` and `/sys/fs/cgroup` may present a simplified or limited view.
15. We must always distinguish cgroup view, effective limits, and mounting of `/sys/fs/cgroup`.
16. The cgroup namespace is useful for information isolation, but it does not replace cgroups themselves.

---

# Chapter 10 Conclusion

We have studied the cgroup namespace and clarified its relationship with cgroups.

We now know that cgroups are the mechanism that controls and measures resources, while the cgroup namespace isolates the view a process has of its cgroup hierarchy.

This distinction is essential. When a container is limited to 512 MiB of RAM, it is not the cgroup namespace that enforces this limit: it is the cgroups. The cgroup namespace can only make the container's path appear as a cleaner or more isolated root in `/proc/self/cgroup`.

We have also connected this mechanism to systemd, Docker, and Kubernetes. We now understand why a systemd service, a Docker container, or a Kubernetes pod appears in cgroups, and why the view observed from inside a container may differ from the view observed from the host.

In the next chapter, we examine the time namespace, which allows isolating certain clock offsets such as `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME`.

---

# Chapter 11 — Time Namespace

## Chapter Objectives

In this chapter, we study the time namespace.

The time namespace is newer and more specialized than the UTS, PID, mount, network, IPC, or user namespaces. It does not provide a separate network stack or process table. Instead, it allows isolating certain time offsets seen by processes.

However, we must be careful about an important point:

```text
Le namespace time ne permet pas simplement de changer l’heure globale du système.
```

It primarily concerns certain monotonic clocks used by programs to measure durations, timeouts, or the time elapsed since boot.

By the end of this chapter, we will be able to:

- explain the role of the time namespace;

- distinguish real time from monotonic clocks;

- understand the `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME` clocks;

- observe the time namespace with `/proc/<PID>/ns/time`;

- read `/proc/self/timens_offsets`;

- understand use cases: testing, checkpoint/restore, advanced containers;

- identify the limitations of the time namespace.

---

# 11.1. Why Isolate Time?

**Time as a System Dependency.**

Programs constantly use time.

They use it for:

- measuring a duration;

- triggering a timeout;

- scheduling a task;

- calculating an expiration;

- timestamping an event;

- measuring startup time;

- verifying a validity period;

- managing caches;

- calculating latency.

Examples:

```text
attendre 5 secondes
expirer une session après 30 minutes
mesurer une latence réseau
déterminer depuis combien de temps le système tourne
relancer un service après un délai
```

In an isolated environment, it may be useful for a group of processes to see certain times differently.

---

**Problem Example.**

Imagine we want to restore a process that was frozen and then restarted later.

The process may have recorded internal timers based on the monotonic time.

If, during restoration, the monotonic time seen by the process has advanced too far, it may believe that:

- all its timeouts have expired;

- its connections are too old;

- its scheduled tasks are late;

- its internal measurements are inconsistent.

The time namespace helps certain tools, particularly checkpoint/restore, to provide a more consistent temporal view.

---

# 11.2. Different Types of Time Under Linux

**Real Time.**

Real time corresponds to the calendar time.

We can display it with:

```bash
date
```

Example:

```text
dim. 24 mai 2026 22:35:12 CEST
```

This time can change if:

- we manually adjust it;

- NTP corrects it;

- the machine changes time zones;

- the hardware clock is adjusted.

This time corresponds to what programs often use for human dates, logs, or certificates.

The time namespace is not primarily intended to isolate this real time.

---

**Monotonic Time.**

Monotonic time is a clock that never goes backward.

It is used to measure durations.

For example, a program might say:

```text
Je démarre un chronomètre maintenant.
Je relis l’horloge plus tard.
La différence me donne une durée.
```

This clock is important because it is not affected in the same way as real time by date changes or NTP corrections.

On Linux, an important clock is:

```text
CLOCK_MONOTONIC
```

---

**Time since boot.**

Another important concept is the time since the system booted.

We can read:

```bash
cat /proc/uptime
```

Example:

```text
12345.67 89012.34
```

The first number indicates the elapsed time since boot, in seconds.

This concept is close to monotonic clocks, but several clocks exist with different details.

---

**`CLOCK_BOOTTIME`.**

`CLOCK_BOOTTIME` resembles `CLOCK_MONOTONIC`, but it also includes the time spent in sleep.

It is useful for certain timers that need to account for real time elapsed even if the machine was suspended.

We note:

```text
CLOCK_MONOTONIC mesure un temps monotone.
CLOCK_BOOTTIME inclut aussi le temps passé en suspension.
```

The time namespace allows applying offsets to some of these clocks.

---

# 11.3. What is the time namespace?

**Definition.**

The time namespace allows isolating offsets applied to certain clocks as seen by processes.

It primarily concerns:

```text
CLOCK_MONOTONIC
CLOCK_BOOTTIME
```

This means a process in a time namespace can see a monotonic value offset compared to that of the host.

---

**What it does not do.**

The time namespace does not simply allow:

```text
Dans ce conteneur, nous sommes le 1er janvier 2030.
Sur l’hôte, nous sommes le 24 mai 2026.
```

For real time, things are more complex and are not the primary goal of the time namespace.

Therefore, we should not confuse it with:

- time zones;
- the `date` command;
- NTP configuration;
- the hardware clock;
- the `TZ` variables;
- libraries that simulate time.

---

**Why talk about offsets?**

The time namespace does not create a completely independent clock.

It applies an offset, meaning a shift, to certain clocks.

We can represent this as:

```text
temps monotone vu dans le namespace
=
temps monotone de l’hôte
+
offset du namespace
```

The offset can differ between time namespaces.

---

# 11.4. Observing the current time namespace

**With `/proc/<PID>/ns/time`.**

Like other namespaces, the time namespace of a process is visible in:

```bash
/proc/<PID>/ns/time
```

For our current shell:

```bash
readlink /proc/$$/ns/time
```

Example:

```text
time:[4026531834]
```

We compare with PID 1:

```bash
readlink /proc/1/ns/time
```

If the two values are identical, our shell shares the same time namespace as PID 1.

---

**Time namespace for children.**

On recent kernels, we can also see:

```bash
ls -l /proc/$$/ns/time_for_children
```

Example:

```text
time_for_children -> time:[4026531834]
```

This entry indicates the time namespace that will be used for child processes.

This detail is important because creating and configuring the time namespace often involves the future children of the process.

---

# 11.5. Reading `/proc/self/timens_offsets`

**The `timens_offsets` file.**

The main file for observing time namespace offsets is:

```bash
/proc/self/timens_offsets
```

We can read:

```bash
cat /proc/self/timens_offsets
```

Possible output:

```text
monotonic           0         0
boottime            0         0
```

The lines correspond to the clocks in question.

---

**Interpretation.**

A line looks like:

```text
monotonic           0         0
```

It indicates an offset for the monotonic clock.

The numeric columns correspond to the offset in seconds and nanoseconds.

For example, conceptually:

```text
monotonic           3600      0
```

would mean that the monotonic clock is offset by one hour for processes in the namespace.

---

**Reading offsets for the current process.**

We run:

```bash
echo "Namespace time : $(readlink /proc/$$/ns/time)"
cat /proc/self/timens_offsets
```

We generally get zero offsets in a normal shell.

---

# 11.6. Creating a time namespace

**With `unshare --time`.**

We can try:

```bash
unshare --time bash
```

In the shell:

```bash
readlink /proc/$$/ns/time
cat /proc/self/timens_offsets
```

Depending on the kernel, permissions, and version of `util-linux`, this command may work or fail.

Possible error:

```text
unshare: unshare failed: Operation not permitted
```

In this case, we must test in an appropriate environment or with privileges:

```bash
sudo unshare --time bash
```

---

**With user namespace.**

On some configurations, we can combine it with a user namespace:

```bash
unshare --user --map-root-user --time bash
```

Then:

```bash
id
readlink /proc/$$/ns/time
cat /proc/self/timens_offsets
```

The behavior depends heavily on the kernel and security configuration.

Therefore, we must be more cautious than with UTS or PID namespaces.

---

**Why is it less visible?**

Changing the hostname in a UTS namespace is immediately visible.

Creating a PID namespace is immediately visible with `ps`.

Creating a network namespace is visible with `ip addr`.

The time namespace is subtler, as it does not necessarily change a simple command like:

```bash
date
```

Its effect concerns certain clocks used by programs, not necessarily the time displayed to the user.

---

# 11.7. Modify time offsets

**Writing to `timens_offsets`.**

In some cases, offsets can be configured by writing to:

```bash
/proc/<PID>/timens_offsets
```

or:

```bash
/proc/self/timens_offsets
```

Conceptual example:

```bash
echo "monotonic 3600 0" > /proc/self/timens_offsets
```

or:

```bash
echo "boottime 3600 0" > /proc/self/timens_offsets
```

This requires appropriate permissions and must be done at the right time.

---

**Be careful about the configuration timing.**

The time namespace has an important constraint: offsets must generally be configured before the target process or its children actually use this namespace definitively.

In practice, specialized tools handle this detail.

For a Master 2 course, we mainly need to understand the principle:

```text
Le namespace time applique des offsets à certaines horloges.
La configuration est plus délicate que pour un simple hostname.
```

---

**Why we don't always do the manipulation manually.**

Depending on the system, manually manipulating `timens_offsets` can be difficult for several reasons:

- too old kernel;
- `unshare` command without full support;
- insufficient permissions;
- security restrictions;
- incorrect write timing;
- no real need in common environments.

We therefore focus mainly on the mechanism and its use cases.

---

# 11.8. Measuring clocks in practice

**With Python.**

We can observe several temporal concepts with Python:

```bash
python3 - <<'PY'
import time

print("time.time()        :", time.time())
print("time.monotonic()   :", time.monotonic())
print("time.perf_counter():", time.perf_counter())
PY
```

Interpretation:

- `time.time()` corresponds to the real Unix time;
- `time.monotonic()` uses a monotonic clock;
- `time.perf_counter()` is used to measure performance and durations.

The time namespace primarily targets monotonic and boottime clocks, not just `time.time()`.

---

**With `/proc/uptime`.**

We read:

```bash
cat /proc/uptime
```

Then:

```bash
sleep 2
cat /proc/uptime
```

We see that the first number increases.

In some contexts with a time namespace, values related to uptime can be influenced by the offsets.

---

**Host vs. namespace comparison.**

We can compare:

On the host:

```bash
readlink /proc/$$/ns/time
cat /proc/self/timens_offsets
cat /proc/uptime
```

In a time namespace:

```bash
unshare --time bash
readlink /proc/$$/ns/time
cat /proc/self/timens_offsets
cat /proc/uptime
```

Depending on the configured offsets, the values may be identical or shifted.

---

# 11.9. Use case: checkpoint/restore

**What is checkpoint/restore?**

Checkpoint/restore consists of freezing the state of a process and then restoring it later.

A well-known tool in this ecosystem is CRIU, _Checkpoint/Restore In Userspace_.

The goal is to be able to:

- migrate a process;
- save its state;
- restore a container;
- move a workload;
- suspend and resume an application.

---

**Why time causes problems.**

A process may contain internal timers.

Example:

```text
timer A expire dans 10 secondes
connexion B expire dans 30 secondes
cache C expire dans 5 minutes
```

If we freeze the process and restore it long after, the monotonic time seen by the process may no longer match what it expects.

The time namespace allows adjusting the view of certain clocks to make restoration more consistent.

---

**Migratable containers.**

In advanced scenarios, we may want to migrate a container from one host to another.

For this, we need to reconstruct a consistent view of multiple resources:

- processes;
- files;
- network;
- memory;
- cgroups;
- time.

The time namespace adds a useful piece to this consistency.

---

# 11.10. Use case: tests

**Testing time-dependent code.**

Many software applications depend on time.

Examples:

- session expiration;

- retry with backoff;

- network timeout;

- cache expiration;

- duration calculation;

- task scheduler;

- certificates;

- tokens;

- licenses.

To test these behaviors, we sometimes need to simulate different time.

---

**Limitation of the time namespace for application testing.**

The time namespace does not always replace temporal testing libraries.

For example, if we want to test:

```text
Nous sommes le 1er janvier 2030.
```

the time namespace is not necessarily the right tool.

We can use:

- clock injection in the code;

- time mocking libraries;

- configuration variables;

- simulators;

- tools like `libfaketime` in some cases.

The time namespace is lower-level and mainly concerns certain kernel clocks.

---

# 11.13. Security of the time namespace

**Why isolating time can be sensitive.**

Time influences many behaviors:

- token expiration;

- security timeouts;

- logs;

- timeouts;

- replay attack mechanisms;

- monitoring;

- performance measurement;

- scheduling.

An incorrect temporal view can disrupt an application.

---

**The time namespace is not a sufficient security barrier.**

Like other namespaces, it is not sufficient on its own.

We must combine it with:

- user namespace;

- mount namespace;

- cgroups;

- capabilities;

- seccomp;

- AppArmor or SELinux;

- correct runtime configuration.

---

**Beware of logs and observability.**

If different environments see different times, logs can become harder to correlate.

Example:

```text
Hôte : événement à 10:00
Processus isolé : durée monotone décalée
Outil de monitoring : métrique interprétée différemment
```

We must know which clocks are used by our tools.

---

# 11.14. Difference with timezone

**Timezone.**

The timezone is often controlled by:

```text
/etc/localtime
variable TZ
bibliothèques libc
configuration applicative
```

Example:

```bash
TZ=UTC date
TZ=Europe/Paris date
```

This changes the local display of time, not the time namespace.

---

**Do not confuse.**

We distinguish:

| Mechanism | Role |
|---|---|
| Timezone | changes the local display of time |
| System `date` | displays or sets the real time |
| NTP | synchronizes the real time |
| Time namespace | applies offsets to certain monotonic/boottime clocks |
| Application-level mock | simulates time in code |

This distinction is essential to avoid choosing the wrong tool.

---

# 11.15. Diagnostics around the time namespace

**Questions to ask.**

When analyzing a time-related issue, we ask:

```text
L’application utilise-t-elle l’heure réelle ou une horloge monotone ?
Le problème concerne-t-il une date humaine ou une durée ?
Le processus est-il dans un namespace time différent ?
Quels offsets sont configurés ?
Le fuseau horaire est-il en cause ?
NTP corrige-t-il l’heure ?
Sommes-nous dans un conteneur ?
L’application utilise-t-elle des mocks ou une bibliothèque temporelle ?
```

---

**Useful commands.**

Observe the time namespace:

```bash
readlink /proc/$$/ns/time
readlink /proc/1/ns/time
```

Observe offsets:

```bash
cat /proc/self/timens_offsets
```

Observe real time:

```bash
date
timedatectl
```

Observe uptime:

```bash
cat /proc/uptime
uptime
```

Test different clocks in Python:

```bash
python3 - <<'PY'
import time
print("time.time()     =", time.time())
print("time.monotonic()=", time.monotonic())
PY
```

---

# 11.16. Guided experience

**Observe the current time namespace.**

We run:

```bash
echo "Namespace time courant :"
readlink /proc/$$/ns/time

echo "Namespace time du PID 1 :"
readlink /proc/1/ns/time

echo "Offsets temporels :"
cat /proc/self/timens_offsets
```

We get:

```text
Partageons-nous le même namespace time que le PID 1 ?
Les offsets sont-ils nuls ?
```

---

**Create a time namespace.**

We test:

```bash
unshare --time bash
```

In the shell:

```bash
readlink /proc/$$/ns/time
cat /proc/self/timens_offsets
date
cat /proc/uptime
```

Then we exit:

```bash
exit
```

If the command fails, we note the error and possibly test in an authorized environment:

```bash
sudo unshare --time bash
```

---

**Compare with Python.**

In the normal shell:

```bash
python3 - <<'PY'
import time
print("time.time()     =", time.time())
print("time.monotonic()=", time.monotonic())
PY
```

In the time namespace:

```bash
unshare --time bash
python3 - <<'PY'
import time
print("time.time()     =", time.time())
print("time.monotonic()=", time.monotonic())
PY
exit
```

If no offset is configured, the differences won't be dramatic.

The interest is mainly to understand which clocks exist and which ones can be affected.

---

# 11.17. Limitations of the time namespace

**It is less general than it seems.**

The time namespace does not allow simulating everything.

It does not replace:

- an independent system clock;

- a virtual machine;

- an application-level mock;

- a timezone configuration;

- NTP;

- a full calendar simulation.

It mainly concerns certain kernel clock offsets.

---

**It depends on the kernel.**

The time namespace is only available on sufficiently recent kernels.

On older systems, it may be missing.

We check:

```bash
ls -l /proc/$$/ns/time
```

If this file does not exist, the system probably does not support the time namespace.

---

**It depends on permissions.**

Even if the kernel supports it, creating or modifying offsets may be prohibited.

We can obtain:

```text
Operation not permitted
```

This is normal on hardened systems or systems not configured for this.

---

**It is rarely used in common usage.**

A typical Docker developer often manipulates:

- mount;
- PID;
- network;
- UTS;
- IPC;
- user.

They rarely manipulate the time namespace.

This does not make it useless, but it remains more specialized.

---

# 11.18. Common Pitfalls

**Believing that `date` changes.**

Creating a time namespace does not necessarily mean that:

```bash
date
```

displays a different date.

To modify the display of `date`, we typically refer to:

- real time;
- time zone;
- `TZ` variable;
- system configuration;
- application-level mocks.

---

**Confusing duration and date.**

The time namespace is more relevant for durations and monotonic clocks than for human-readable dates.

We must distinguish:

```text
date humaine : 24 mai 2026
durée : 12,5 secondes
temps monotone : compteur qui ne recule pas
```

---

**Ignoring the impact on logs.**

If an application mixes multiple time sources, logs and measurements can become difficult to interpret.

We must always know which clock is being used.

---

# 11.20. What We Should Remember

We retain the following points:

1. The time namespace isolates offsets applied to certain clocks.
2. It primarily concerns `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME`.
3. It does not simply allow changing the system's real time.
4. Real time is observed with `date` and depends on other mechanisms.
5. The time zone is different from the time namespace.
6. The time namespace of a process is visible with `/proc/<PID>/ns/time`.
7. Offsets are visible with `/proc/self/timens_offsets`.
8. Offsets are expressed in seconds and nanoseconds.
9. Manipulating the time namespace depends on the kernel and permissions.
10. The time namespace is particularly useful for checkpoint/restore.
11. It can also be used for certain advanced system tests.
12. It is less commonly used in regular containers than the PID, mount, or network namespaces.
13. For testing application dates, an application-level clock mock is often more appropriate.
14. We must always distinguish between date, duration, uptime, monotonic clock, and time zone.
15. The time namespace is a specialized isolation building block, not a full time virtualization.

---

# Chapter 11 Conclusion

We have studied the time namespace, a more specialized namespace than those previously examined.

We now understand that it does not serve simply to change the date visible with `date`, but to apply offsets to certain clocks used for measuring durations, particularly `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME`.

We have understood why this mechanism is useful for advanced scenarios such as checkpoint/restore, container migration, or certain system tests. We have also seen its limitations: it depends on the kernel and permissions, and does not replace application-level time simulation mechanisms.

In the next chapter, we connect namespaces with `/proc` to understand how `/proc/<PID>/ns`, `/proc/net`, `/proc/mounts`, `/proc/self/cgroup`, `uid_map`, and `gid_map` reflect the different isolated views of the system.

---

## Supplement 2026 — `time` and `time_for_children`

As with the PID namespace, `unshare --time` prepares the time namespace used by **children** created afterward; the calling process does not retroactively change its view. This is why `/proc/<PID>/ns/time` and `/proc/<PID>/ns/time_for_children` can differ.

The time namespace does not arbitrarily virtualize civil time. It primarily allows offsetting `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME`, which is useful for checkpoint/restore and reproducible testing.

---

# Chapter 12 — `/proc`, namespace FDs, pidfds, and advanced inspection

## 13.1. Namespace links are special objects

The entries `/proc/<PID>/ns/*` are not ordinary symlinks.

Opening them gives a descriptor holding a reference to the namespace.

This enables:

- `setns()` ;
- persistence via bind mount ;
- introspection via specialized ioctls.

## 13.2. `pid_for_children` and `time_for_children`

These entries represent the namespace that will be applied to future children.

They are essential to understand why a `unshare(CLONE_NEWPID)` call does not magically transform the current process into PID 1 of the new namespace.

## 13.3. pidfds

A PID number can be reused after a process dies. Util-linux 2.42 also adds to `nsenter` a `PID:INO` convention, where the inode specifies the targeted process instance.

A **pidfd** provides a FD reference to a specific process.

Modern APIs can use it to:

- signal a process in a less race-prone manner ;
- wait for its termination ;
- join multiple of its namespaces via `setns()` according to flags and permissions.

This FD-based model is an important trend in modern Linux APIs.

## 13.4. `/proc` depends on context

Many `/proc` files expose a view dependent on namespaces:

- `/proc/<PID>` and the PID namespace ;
- `/proc/net` and the network namespace ;
- `/proc/self/cgroup` and the cgroup namespace ;
- UID/GID maps and user namespace.

To diagnose, always ask:

```text
Depuis quel namespace suis-je en train de lire /proc ?
```

---

---

# Chapter 13 — Namespaces, capabilities, seccomp, and LSM

## 14.1. Capabilities

Linux splits some root privileges into capabilities:

```bash
capsh --print
```

or:

```bash
grep '^Cap' /proc/$$/status
```

A user namespace modifies the context in which these capabilities are valid.

## 14.2. The `CAP_SYS_ADMIN` trap

`CAP_SYS_ADMIN` remains an extremely broad capability.

A process possessing this capability in the initial user namespace is very powerful.

In a child user namespace, it is more confined, but can still allow many operations on namespaces owned by that user namespace.

## 14.3. `no_new_privs`

`no_new_privs` ensures that an `execve()` cannot increase the process's privileges.

This is an important building block for modern sandboxes.

## 14.4. seccomp

Seccomp filters allowed system calls.

```text
namespace : limite la vue
seccomp   : limite les syscalls
```

Thus, a container may see little but still have a large surface of system calls available if no filtering is applied.

## 14.5. AppArmor and SELinux

LSMs can impose a policy independent of namespaces.

They form another layer of defense.

## 14.6. Landlock

Landlock is a stackable LSM allowing a process, including unprivileged ones, to **self-restrict** on certain filesystem and network resources according to the ABI version.

This well illustrates the modern approach:

```text
isolation par namespaces
+ réduction de privilèges
+ confinement LSM
```

---

---

# Chapter 14 — From namespaces to containers

## 15.1. A container is an assembly

An OCI runtime typically builds:

```text
image/rootfs
+
mount namespace
+
PID namespace
+
network namespace
+
UTS namespace
+
IPC namespace
+
user namespace éventuellement
+
cgroup namespace
+
cgroups
+
capabilities réduites
+
seccomp
+
LSM
```

See [[Docker]].

## 15.2. Rootful and rootless containers

### Rootful

The daemon/runtime has elevated privileges on the host.

Advantages: maximum compatibility.

Risks: a runtime compromise or misconfiguration potentially has a larger impact.

### Rootless

Orchestration runs under a non-privileged user and leverages user namespaces, among other features.

Advantages: reduced blast radius for many scenarios.

Limitations: some network, storage, or device operations may require adaptations.

## 15.3. Docker and Podman

Observe a container:

```bash
pid=$(docker inspect --format '{{.State.Pid}}' <conteneur>)
sudo lsns --task "$pid"
```

Enter into namespaces:

```bash
sudo nsenter --target "$pid" --all --fork bash
```

> [!warning]
> `docker exec` and `nsenter` do not have exactly the same semantics. `docker exec` goes through the runtime, whereas `nsenter` directly joins the target process's namespaces.

## 15.4. systemd

systemd exploits several isolation primitives:

```ini
[Service]
PrivateTmp=yes
PrivateDevices=yes
ProtectSystem=strict
ProtectHome=yes
PrivateNetwork=yes
NoNewPrivileges=yes
```

Some options build or use namespaces under the hood.

Use the following command to analyze a unit.

```bash
systemd-analyze security mon-service.service
```

See [[Initialisation système et des services]].

## 15.5. Kubernetes

In Kubernetes, multiple containers in a Pod typically share certain namespaces, particularly the network.

Conceptually:

```text
Pod
├── conteneur A
├── conteneur B
└── namespace réseau partagé
```

This explains why containers in the same Pod can communicate via `localhost`.

The sharing of PID depends on the configuration (`shareProcessNamespace`).

The exact details are implemented by the OCI/CRI runtime and network plugins.

---

---

# Chapter 15 — Building a Pedagogical Mini-Container

> [!warning]
> This chapter serves to understand the primitives. It is **not** a replacement for an audited OCI runtime.

## 16.1. Objective

We want to achieve:

- new user namespace;
- new UTS;
- new PID namespace;
- new mount namespace;
- consistent `/proc`;
- minimal rootfs;
- optionally separated network.

## 16.2. Prepare a rootfs

We can use a minimal rootfs already built by a distribution or a dedicated tool.

Avoid arbitrarily copying `/bin`, `/lib`, and `/usr` by hand: dynamic dependencies, NSS, certificates, and configuration files make this approach fragile.

## 16.3. Create the namespace environment

Conceptual example:

```bash
sudo unshare \
    --fork \
    --pid \
    --mount \
    --uts \
    --ipc \
    --mount-proc \
    --kill-child \
    bash
```

Inside:

```bash
hostname mini-container
mount --make-rprivate /
```

Then we set up the lab rootfs using the mount techniques seen previously.

## 16.4. What's still missing

Even if the environment resembles a container, it may still be missing:

- cgroups;
- full rootless mapping;
- seccomp;
- AppArmor/SELinux profile;
- robust device management;
- OCI rootfs;
- lifecycle and signal handling;
- hooks;
- logs;
- CNI networking;
- security checks.

This is precisely the work of a runtime.

---

---

# Chapter 16 — Idmapped mounts and modern rootless storage

## 17.1. Historical problem

A rootless container can map:

```text
UID 0 conteneur -> UID 100000 hôte
```

If we want to mount a host directory, ownerships can become difficult to manage.

An old solution was to do:

```bash
chown -R 100000:100000 gros-volume/
```

On millions of files, this is costly and actually modifies metadata.

## 17.2. Idmapped mount

An idmapped mount applies a property translation **at the mount level**.

The disk remains unchanged.

```text
inode uid=1000
       |
       +-- montage normal  -> uid 1000
       |
       +-- montage idmapped -> uid 0 dans la vue cible
```

## 17.3. Why it's important

Use cases:

- rootless volumes;
- shared images;
- home directories;
- VMs/containers with different mappings;
- reduction of mass `chown` operations.

## 17.4. Namespace and idmapping

The idmapping used by a mount is derived from a user namespace.

This shows an important relationship: the user namespace is not only used to "become root in a container"; it also serves as an **identity mapping object** for other kernel primitives.

---

---

# Chapter 17 — Methodical Diagnostics

## 18.1. Symptom: "the container sees too many processes"

Check:

```bash
readlink /proc/$$/ns/pid
mount | grep ' on /proc '
ps -ef
```

Questions:

1. Are we really in a new PID namespace?
2. Has `/proc` been remounted for this namespace?
3. Is the expected process PID 1?

## 18.2. Symptom: "the mount appears on the host"

```bash
findmnt -o TARGET,PROPAGATION
cat /proc/self/mountinfo
```

Check shared/private/slave.

## 18.3. Symptom: "the network doesn't work"

```bash
ip addr
ip route
ip link
ss -lntup
cat /etc/resolv.conf
```

Then from the host:

```bash
ip link
bridge link
```

Distinguish between:

- loopback DOWN;
- interface DOWN;
- missing address;
- missing route;
- missing forwarding;
- firewall;
- DNS.

## 18.4. Symptom: "I'm root but the operation is denied"

```bash
id
cat /proc/self/uid_map
grep '^Cap' /proc/self/status
readlink /proc/self/ns/user
```

The question is:

```text
root / capability dans quel user namespace ?
```

## 18.5. Symptom: "Memory limit not respected"

Do not search in the namespace.

Check the cgroup:

```bash
cat /proc/self/cgroup
cat /sys/fs/cgroup/memory.max 2>/dev/null || true
```

## 18.6. Symptom: "nsenter does not exactly reproduce the container"

`nsenter` joins namespaces, but does not necessarily recreate:

- environment;
- cwd;
- rootfs/chroot;
- cgroup;
- LSM context;
- credentials;
- runtime variables.

Modern `nsenter` has options like `--root`, `--wd`, `--wdns`, `--env`, `--join-cgroup`, and credential management: use them only when we know exactly what we want to reproduce.

---

---

# Chapter 18 — Minimal C API

## 19.1. Joining a UTS namespace with `setns()`

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(int argc, char **argv) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s /proc/PID/ns/uts\n", argv[0]);
        return EXIT_FAILURE;
    }

    int fd = open(argv[1], O_RDONLY | O_CLOEXEC);
    if (fd == -1) {
        perror("open");
        return EXIT_FAILURE;
    }

    if (setns(fd, CLONE_NEWUTS) == -1) {
        perror("setns");
        close(fd);
        return EXIT_FAILURE;
    }

    close(fd);
    execlp("hostname", "hostname", NULL);
    perror("execlp");
    return EXIT_FAILURE;
}
```

Compilation:

```bash
cc -Wall -Wextra -O2 setns_uts.c -o setns_uts
```

Execution according to permissions:

```bash
sudo ./setns_uts /proc/<PID>/ns/uts
```

## 19.2. Why prefer FD-based APIs

An FD-based API avoids several classes of races based on reused names or PIDs.

Modern Linux tends to provide more APIs of this type:

- pidfds;
- new mount API;
- namespace FDs.

---

---

# Chapter 19 — Security: Threat Model

## 20.1. What namespaces protect well

They reduce:

- visibility;
- collisions;
- accidental interactions;
- exposure of certain global resources.

## 20.2. What they do not protect against alone

They do not automatically protect against:

- kernel vulnerabilities;
- dangerous syscalls allowed;
- excessive capabilities;
- sensitive devices exposed;
- dangerous bind mounts;
- exposed Docker sockets;
- injected secrets;
- denial of service without cgroup;
- overly permissive network.

## 20.3. Container checklist

Before considering a workload isolated:

- [ ] non-root user if possible;
- [ ] user namespace/rootless when relevant;
- [ ] capabilities removed by default;
- [ ] no `--privileged` without strong justification;
- [ ] seccomp active;
- [ ] AppArmor/SELinux active when available;
- [ ] `no_new_privs`;
- [ ] rootfs read-only if possible;
- [ ] `/proc` and `/sys` properly restricted;
- [ ] no sensitive bind mounts;
- [ ] no Docker socket in an untrusted workload;
- [ ] cgroup limits;
- [ ] network policy;
- [ ] secrets outside the image;
- [ ] kernel kept up-to-date and patched.

---

---

# Chapter 20 — Administration Best Practices

## 21.1. Check available functions

```bash
uname -r
unshare --version
nsenter --version
lsns --version
```

Then:

```bash
unshare --help
nsenter --help
```

Do not assume a recent util-linux option exists on an older LTS distribution.

## 21.2. Prefer high-level tools in production

For a production workload:

```text
runtime OCI / systemd sandboxing / orchestration
                ↓
namespaces configurés de manière cohérente
```

Manually creating namespaces is excellent for learning and debugging, but rarely the right level of abstraction for operating a fleet.

## 21.3. Do not automate with PIDs alone

Prefer, when the API allows:

- runtime/container ID;
- cgroup;
- pidfd;
- controlled persistent namespace references.

A numeric PID is reusable.

## 21.4. Log context

To diagnose an incident, capture:

```bash
uname -a
lsns
cat /proc/<PID>/status
cat /proc/<PID>/cgroup
ls -l /proc/<PID>/ns
cat /proc/<PID>/uid_map
cat /proc/<PID>/gid_map
```

as well as:

- launch command;
- cgroup;
- runtime;
- image/digest;
- seccomp/LSM policy;
- mounts;
- network.

---

---

# Chapter 21 — Common Mistakes

## Mistake 1 — "A namespace is a container"

False.

A container is an assembly of several mechanisms.

## Mistake 2 — "Root in a user namespace = host root"

False.

Privileges are bounded by the hierarchy of user namespaces and resource ownership.

## Mistake 3 — "The cgroup namespace limits CPU/RAM"

False.

It virtualizes a view; cgroup controllers impose the limits.

## Mistake 4 — "Time namespace changes the system date"

False.

`CLOCK_REALTIME` is not virtualized by time namespaces.

## Mistake 5 — "Mount namespace = private files"

False.

Processes can see different mounts while still accessing the same underlying objects.

## Mistake 6 — "Network namespace = firewall"

False.

It separates network stacks, but routes, forwarding, and filtering still need to be controlled.

## Error 7 — “`chroot` is sufficient to isolate a filesystem”

False.

It does not replace a mount namespace and the other layers of confinement.

## Error 8 — “`nsenter --all` exactly reproduces the container”

False.

Namespace membership is only part of the execution context.

## Error 9 — forgetting mount propagation

Can cause mounts to be visible where we didn't expect them.

## Error 10 — forgetting PID 1 and zombie collection

A containerized workload must properly handle the init role.

---

---

# Chapter 22 — Hands-on Exercises

## Exercise 1 — Inventory the machine's namespaces

Objectives:

1. run `lsns`;
2. count namespaces of each type;
3. identify those of PID 1;
4. compare with our shell;
5. document the differences.

## Exercise 2 — UTS namespace

Create a UTS namespace, change the hostname, and prove the host is not modified.

## Exercise 3 — PID namespace

Create:

```bash
sudo unshare --fork --pid --mount-proc --kill-child bash
```

Observe PID 1, create two child processes, then study their visibility from the host.

## Exercise 4 — Mount namespace and propagation

1. create a mount namespace;
2. mount a `tmpfs`;
3. compare `findmnt` inside and outside the namespace;
4. study `private`, `shared`, and `slave` on a lab environment.

## Exercise 5 — Two network namespaces

Build:

```text
ns-a 10.42.0.1/24
   |
  veth
   |
ns-b 10.42.0.2/24
```

Test ping and observe sockets.

## Exercise 6 — User namespace

With a test account:

```bash
unshare --user --map-root-user bash
```

Compare:

```bash
id
cat /proc/self/uid_map
cat /proc/self/status | grep '^Cap'
```

## Exercise 7 — Subordinate IDs

If the lab machine allows:

1. inspect `/etc/subuid` and `/etc/subgid`;
2. create an automatic mapping;
3. create a file owned by a different internal UID;
4. observe the UID from the host.

## Exercise 8 — Cgroup namespace

Compare `/proc/self/cgroup`:

- before;
- after `unshare --cgroup`;
- in a real container.

Explain why this does not change `memory.max` by itself.

## Exercise 9 — Time namespace

Verify:

```bash
cat /proc/self/timens_offsets
```

Create a time namespace in a compatible lab environment and observe monotonic/boottime clocks.

Demonstrate that the global civil date is not simply modified.

## Exercise 10 — Diagnose a Docker container

For a test container:

```bash
pid=$(docker inspect --format '{{.State.Pid}}' <conteneur>)
ls -l /proc/$pid/ns
lsns --task "$pid"
cat /proc/$pid/cgroup
```

Compare with `docker exec` and `nsenter`.

## Exercise 11 — Sandboxing systemd

Create a lab unit with:

```ini
PrivateTmp=yes
PrivateNetwork=yes
ProtectSystem=strict
NoNewPrivileges=yes
```

Analyze:

```bash
systemd-analyze security lab.service
```

Observe the created namespaces.

## Exercise 12 — Documented mini-container

Build a pedagogical pseudo-container with:

- PID;
- mount;
- UTS;
- IPC;
- user namespace if possible;
- consistent `/proc`;
- minimal rootfs.

Then produce a report answering:

1. which resources are actually isolated?
2. which ones are still shared?
3. which capabilities remain available?
4. what resource limits exist?
5. what security boundary is still missing?

---

---

# Chapter 23 — Final Project: Explain a Container from the Kernel

## Objective

Choose a real lab container and rebuild its isolation model from the host.

## Deliverables

### 1. Namespace Map

```text
PID hôte
├── mnt : ...
├── uts : ...
├── ipc : ...
├── pid : ...
├── net : ...
├── user: ...
├── cgroup: ...
└── time: ...
```

### 2. Cgroups

Document:

- cgroup path;
- `memory.max`;
- CPU;
- `pids.max`;
- IO if relevant.

### 3. Filesystem

Document:

- rootfs;
- optional OverlayFS;
- bind mounts;
- volumes;
- propagation;
- read-only/read-write.

### 4. Security

Document:

- real UID;
- user namespace;
- capabilities;
- seccomp;
- AppArmor/SELinux;
- `no_new_privs`;
- devices.

### 5. Network

Document:

- network namespace;
- interfaces;
- veth;
- bridge;
- routes;
- DNS;
- filtering.

### 6. Conclusion

Answer the question:

```text
En quoi ce workload est-il isolé,
et quelle partie de cette isolation dépend encore du noyau hôte ?
```

---

---

# Chapter 24 — Cheat Sheet

## Observe

```bash
lsns
lsns --task <PID>
ls -l /proc/<PID>/ns
readlink /proc/<PID>/ns/net
cat /proc/<PID>/cgroup
cat /proc/<PID>/uid_map
cat /proc/<PID>/gid_map
```

## Create

```bash
unshare --uts bash
unshare --mount bash
unshare --net bash
unshare --ipc bash
unshare --user --map-root-user bash
unshare --fork --pid --mount-proc bash
unshare --cgroup bash
unshare --time --fork bash
```

## Join

```bash
nsenter --target <PID> --net bash
nsenter --target <PID> --mount bash
nsenter --target <PID> --all --fork bash
```

## Network

```bash
ip netns list
ip netns add ns-a
ip netns exec ns-a ip addr
ip link add veth-a type veth peer name veth-b
ip link set veth-a netns ns-a
```

## Mounts

```bash
findmnt
findmnt -o TARGET,PROPAGATION
cat /proc/self/mountinfo
```

## Capabilities

```bash
capsh --print
grep '^Cap' /proc/self/status
```

## Cgroups

```bash
cat /proc/self/cgroup
cat /sys/fs/cgroup/cgroup.controllers
```

---

---

# Chapter 25 — Review Questions

1. What is the fundamental difference between a namespace and a VM?
2. Which mechanism imposes a memory limit: namespace or cgroup?
3. Why is `--fork` often required with a PID namespace?
4. Why is it necessary to remount `/proc` in a new PID namespace?
5. What exactly does a cgroup namespace isolate?
6. Why is UID 0 in a user namespace not root on the host?
7. What are `/etc/subuid` and `/etc/subgid` used for?
8. What is an idmapped mount?
9. What is the difference between a bind mount and a file copy?
10. Why is mount propagation important?
11. Which clocks does a time namespace virtualize?
12. Why is `CLOCK_REALTIME` an important counterexample?
13. What does a pidfd offer compared to a numeric PID?
14. What is the difference between `nsenter --cgroup` and `--join-cgroup`?
15. Which layers should be added to namespaces to achieve robust confinement?
16. Why does `chroot()` not constitute a sandbox?
17. What is the relationship between user namespaces and capabilities?
18. Why does rootless reduce certain risks without eliminating kernel risks?
19. What do Kubernetes pods typically share between their containers?
20. What command should be used to quickly compare the namespaces of two processes?

---

# Conclusion

Namespaces are one of the fundamental primitives that made modern Linux containerization possible.

The most important point is not to memorize eight names, but to keep the following model in mind:

```text
un processus
   |
   +-- voit certaines ressources via ses namespaces
   |
   +-- consomme des ressources via ses cgroups
   |
   +-- possède des droits via UID/GID + capabilities
   |
   +-- peut être filtré par seccomp
   |
   +-- peut être confiné par AppArmor/SELinux/Landlock
   |
   +-- partage toujours le noyau Linux de l'hôte
```

Understanding this model allows for correct reasoning about Docker, Podman, Kubernetes, systemd, rootless containers, and many sandboxing systems.

The truly useful skill is therefore knowing how to answer, for any process:

```text
Que voit-il ?
Que peut-il faire ?
Que peut-il consommer ?
Avec qui partage-t-il le noyau et les ressources ?
```

---

# References

## Linux kernel documentation

- Linux namespaces: <https://docs.kernel.org/admin-guide/namespaces/index.html>
- User namespaces and resource control: <https://docs.kernel.org/admin-guide/namespaces/resource-control.html>
- cgroup v2: <https://docs.kernel.org/admin-guide/cgroup-v2.html>
- Idmapped mounts: <https://docs.kernel.org/filesystems/idmappings.html>
- Shared subtrees / mount propagation: <https://docs.kernel.org/filesystems/sharedsubtree.html>
- `/proc`: <https://docs.kernel.org/filesystems/proc.html>
- Landlock: <https://docs.kernel.org/userspace-api/landlock.html>

## Linux man-pages

- `namespaces(7)`: <https://man7.org/linux/man-pages/man7/namespaces.7.html>
- `user_namespaces(7)`: <https://man7.org/linux/man-pages/man7/user_namespaces.7.html>
- `pid_namespaces(7)`: <https://man7.org/linux/man-pages/man7/pid_namespaces.7.html>
- `mount_namespaces(7)`: <https://man7.org/linux/man-pages/man7/mount_namespaces.7.html>
- `network_namespaces(7)`: <https://man7.org/linux/man-pages/man7/network_namespaces.7.html>
- `ipc_namespaces(7)`: <https://man7.org/linux/man-pages/man7/ipc_namespaces.7.html>
- `cgroup_namespaces(7)`: <https://man7.org/linux/man-pages/man7/cgroup_namespaces.7.html>
- `time_namespaces(7)`: <https://man7.org/linux/man-pages/man7/time_namespaces.7.html>
- `clone(2)`: <https://man7.org/linux/man-pages/man2/clone.2.html>
- `setns(2)`: <https://man7.org/linux/man-pages/man2/setns.2.html>
- `unshare(2)`: <https://man7.org/linux/man-pages/man2/unshare.2.html>

## util-linux

- `unshare(1)`: <https://man7.org/linux/man-pages/man1/unshare.1.html>
- `nsenter(1)`: <https://man7.org/linux/man-pages/man1/nsenter.1.html>
- `lsns(8)`: <https://man7.org/linux/man-pages/man8/lsns.8.html>

---

# General Conclusion

Namespaces become much simpler when you stop imagining them as "mini virtual machines." They answer a more precise question: **what view of a kernel resource does this process receive?**

This question then breaks down into: which PIDs does it see? which mounts? which network stack? which identities? which IPC resources? which cgroup root? which clocks? Once these views are understood, we can add the second axis, that of **limits** with cgroup v2, then the third, that of **privilege reduction** with capabilities, seccomp, `no_new_privs`, and LSM.

A Linux container is precisely the coherent assembly of these mechanisms around a process and a filesystem. Docker, Podman, systemd, or Kubernetes automate this assembly; namespaces remain the primitives that allow us to understand its behavior and, most importantly, to diagnose it when it does not match what we expect.

# Main References

- `namespaces(7)` and specialized Linux man-pages;
- `clone(2)`, `clone3(2)`, `unshare(2)`, `setns(2)`;
- `unshare(1)`, `nsenter(1)`, `lsns(8)` in util-linux;
- Linux kernel documentation on namespaces, cgroups, and idmapped mounts;
- `ip-netns(8)` and `network_namespaces(7)` documentation for networking.
