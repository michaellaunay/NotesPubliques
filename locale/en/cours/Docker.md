---
schema_version: 1
uid: 01M02EX5AXYVAGSFSP8PQS2ZKG
titre: Docker
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- conteneurisation
- docker
- devops
resume: Comprehensive Docker course covering containers, OCI images, Dockerfiles, BuildKit and Buildx, Compose, networking, volumes, security, rootless mode, the software supply chain, and running Docker in production.
niveau: intermediaire
prerequis:
- '[[GNULinux]]'
- '[[Les namespaces Linux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-01-27
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5AXEGMZ9GRYT5W9E5XF
empreinte_source: a4a1cd8d81955156d3fe2ca77feccd5e
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 20 — Conteneurs avec Docker|20]].

> [!tip] Long version
> This course is also available as a 17-chapter book: [[Docker — Sommaire]]; its specific contributions are covered in [[Docker — Compléments 2026]].

# Docker

> [!abstract] Objective
> Understand what a container really is (namespaces, cgroups, layers) and master Docker Engine 29: images and Dockerfile, BuildKit and multi-stage builds, volumes, networks, resource limits, security and rootless mode, secrets, Compose v5, supply chain (SBOM, provenance, signature), diagnostics, and production practices.

See also: [[Les namespaces Linux]], [[proc]], [[Sécurité avancée sous Linux]], [[Initialisation système et des services]], [[git]].

## Objectives

By the end of this course, we should be able to:

- precisely explain what a container is and what Docker adds to Linux kernel mechanisms;
- distinguish between image, container, layer, registry, repository, and tag;
- correctly use the main Docker Engine commands;
- write a maintainable and secure `Dockerfile`;
- understand BuildKit, Buildx, cache, and multi-platform builds;
- persist data using volumes or bind mounts;
- design Docker networks suited to an application's needs;
- use Docker Compose for multi-container applications;
- limit CPU and memory;
- apply the principle of least privilege;
- use rootless mode when appropriate;
- manage build and runtime secrets without embedding them in images;
- produce SBOMs and provenance attestations;
- diagnose build, network, storage, and startup issues;
- know when Docker Compose suffices and when an orchestrator becomes necessary.

> [!note] Reference versions
> As of August 31, 2026, the stable branch of Docker Engine is the **29** series, with Docker Engine **29.7.2** released on August 5, 2026. This version includes BuildKit 0.32.2. Docker Compose **v5.4.0** was released on August 3, 2026. The course concepts remain intentionally more general than these version numbers.

# Table of Contents

1. What is a container?
2. Docker Architecture
3. Installation
4. Images, Containers, Repositories, Tags, and Digests
5. First Commands
6. Lifecycle and PID 1
7. Dockerfile: Building an Image
8. Layers and Filesystem
9. `.dockerignore`
10. BuildKit and Buildx
11. Multi-stage Builds
12. Optimizing a Dockerfile
13. Volumes and Persistence
14. UID, GID, and Permissions
15. Docker Networks
16. DNS and Name Resolution
17. Resource Limits
18. Healthchecks
19. Security: Threat Model
20. Runtime Security
21. Rootless Docker
22. User Namespaces
23. Secrets
24. Docker Compose
25. Compose in Production: Limitations
26. Build, Registry, and Push
27. Multi-architecture
28. Reproducibility
29. Supply Chain: SBOM and Provenance
30. Signing and Trust
31. Logs and Observability
32. Diagnostics
33. Docker Daemon and Configuration
34. Remote Docker and Contexts
35. Privileged Containers and Devices
36. Docker and the Firewall
37. Backup and Restoration
38. CI/CD
39. Docker Compose: Complete Project Example
40. Common Errors
41. Docker vs Podman vs Kubernetes
42. Swarm
43. Production Best Practices
44-57. Practical Exercises 1 to 14 (lifecycle, images, cache, multi-stage, volumes, networks, Compose, hardening, rootless, multi-architecture, SBOM, supply chain, diagnostics, final project)
58. Reference Commands
59. Method for Updating a Docker Application
60. What to Remember

# 1. What is a Container?

A container is not a small virtual machine.

A container is primarily **one or more ordinary host processes to which the kernel applies a set of isolation and resource control mechanisms**.

On Linux, the main building blocks are:

- **namespaces** to isolate the view of resources;
- **cgroups** to control and account for resources;
- **capabilities** to split `root` privileges;
- LSM mechanisms such as AppArmor or SELinux;
- seccomp to filter system calls;
- a layered file system, typically based on OverlayFS;
- virtual network interfaces, bridges, routes, and filtering/NAT rules.

See also [[Les namespaces Linux]].

## 1.1 Container versus Virtual Machine

A virtual machine emulates or virtualizes a complete machine:

```text
Application
Bibliothèques
OS invité
Noyau invité
Hyperviseur
OS / matériel hôte
```

A Linux container shares the host kernel:

```text
Application A       Application B
Bibliothèques A     Bibliothèques B
        \             /
         namespaces
         cgroups
         LSM/seccomp
             |
        noyau Linux hôte
             |
          matériel
```

Consequences:

- a container is generally much faster to create than a VM;
- an image is generally smaller than a VM image;
- multiple containers share the same kernel;
- a Linux container therefore does not carry its own Linux kernel;
- the isolation is not identical to that of a VM.

## 1.2 Docker Is Not "The Container"

Docker provides a platform and user experience around containers:

```text
Docker CLI
   |
Docker Engine API
   |
dockerd
   |
containerd
   |
containerd-shim
   |
runc / runtime OCI
   |
noyau Linux
```

This view is intentionally simplified, but it helps understand that Docker relies on lower-level standards and components.

## 1.3 OCI Standards

The **Open Container Initiative (OCI)** standardizes, among other things:

- the image format;
- the container execution format;
- image distribution.

Docker is therefore not the only tool capable of reading an OCI image.

## 1.4 From `docker run` to the Linux Process: What Really Happens

The definition "a container is an isolated process" is correct, but remains abstract until we connect this statement to what Docker actually does. Consider a simple command:

```bash
docker run --rm -p 8080:80 nginx:alpine
```

At first glance, we've simply asked Docker to start Nginx. In reality, several steps follow. The `docker` client first sends a request to the daemon. The daemon checks if the requested image is available locally. If not, it contacts the registry, retrieves the manifest corresponding to the platform, and downloads only the blobs not already present in the local content store.

Once the image is available, Docker prepares the execution environment. The read-only layers of the image are assembled with a writable layer specific to the new container. The runtime then creates the requested namespaces: a new PID namespace gives the process an isolated view of the process tree, a mount namespace provides it with its own view of mounts, a network namespace gives it its interfaces, routes, and sockets, and so on. Cgroups are also configured to measure or limit CPU, memory, and process count usage.

In the case of the `bridge` network, a pair of virtual `veth` interfaces is typically created. One end appears in the container's network namespace, often as `eth0`, while the other remains on the host side and is connected to the Docker bridge. The container receives an IP address on this network. The `-p 8080:80` option additionally adds the necessary mechanisms to redirect incoming connections on port 8080 of the host to port 80 of the container.

Finally, the runtime launches the process defined by the image. In our example, Nginx becomes the main process of the container. It is not executed in a different kernel: the kernel processing its system calls is always that of the host Linux. What changes is the **view** the process has of the system and the privileges it has.

We can verify this from the host. Start a container:

```bash
docker run -d --name demo-nginx nginx:alpine
```

Then ask for its PID as seen by the host:

```bash
docker inspect --format '{{.State.Pid}}' demo-nginx
```

Assuming Docker returns `18452`, this PID is a perfectly normal process for the host kernel:

```bash
ps -fp 18452
cat /proc/18452/status | head
```

From within the container, the same process can however be seen as PID 1:

```bash
docker exec demo-nginx ps -o pid,ppid,comm
```

It is an excellent example of the function of namespaces: they do not create a second kernel; they create multiple consistent views of the same kernel resource.

We can take the experiment further with namespace links in `/proc`:

```bash
PID=$(docker inspect --format '{{.State.Pid}}' demo-nginx)
ls -l /proc/$PID/ns
```

We will find entries such as `mnt`, `net`, `pid`, `uts`, `ipc`, `user`, or `cgroup`. These links can be compared to those of the host shell. Two processes displaying the same namespace identifier share the same instance of that namespace; different identifiers indicate an isolated view.

This observation helps understand a key concept for the rest of the course: **Docker does not invent Linux isolation; it orchestrates kernel primitives and adds an image format, an API, a build engine, network and storage management, a registry, and a consistent user experience**.

### The case of Docker Desktop

On a Linux host, Linux containers can directly use the host kernel. On macOS or Windows, this model cannot function exactly the same way, since the host kernel is not Linux. Docker Desktop therefore provides a virtualized Linux environment. On Windows, the WSL2 backend is a common mode. Linux containers run within this Linux environment, after which Docker Desktop provides integration with files, network, and the host system's interface.

Keep this point in mind when behavior differs between “Docker on Linux” and “Docker Desktop.” The application code may be identical, but the I/O path, file mounts, and network traverse different layers.

### Why this understanding is useful in diagnostics

This architecture provides a reasoning method. If an application works in the image but not in the container, we must consider which runtime configuration changes: user, volume, network, variables, capabilities, resource limits, or the main process. If it works in the container but is inaccessible from outside, the issue likely lies in the process listening, container network, or port publishing. If a file “disappears” after recreation, distinguish between the writable layer and persistent storage.

In other words, understanding the path `image → configuration → namespaces/cgroups → process` avoids treating Docker as a black box.

# 2. Docker Architecture

## 2.1 The client and the daemon

The command:

```bash
docker ps
```

do not list processes itself.

The Docker client contacts the Docker Engine API, usually via:

```text
/var/run/docker.sock
```

The daemon then performs the requested operation.

We can display the current context:

```bash
docker context show
```

and list the available contexts:

```bash
docker context ls
```

## 2.2 The Docker socket is extremely privileged

A user who can freely send commands to the rootful Docker socket can typically gain control equivalent to `root` on the host.

For example, arbitrarily allowing:

```bash
docker run -v /:/host ...
```

Allows exposing the host file system to the container.

Therefore, consider access to:

```text
/var/run/docker.sock
```

as a privileged access.

> [!warning]
> Adding a user to the `docker` group is not merely a convenience equivalent to a standard application group. With the rootful daemon, it practically grants capabilities close to `root`.

# 3. Installation

Two common strategies exist on Debian/Ubuntu:

1. use the distribution's packages;
2. use the official Docker repository.

## 3.1 Distribution Package

On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install docker.io
```

Advantages:

- Integration with the distribution;
- Consistent update cycle with the system.

Limitation:

- The version may be older than the official Docker version.

## 3.2 Official Docker Repository

For a server that needs to follow official Docker versions, prefer the procedure maintained by Docker rather than copying a fixed sequence of commands in a course.

The current documentation is:

```text
https://docs.docker.com/engine/install/
```

The main packages are usually:

```text
docker-ce
docker-ce-cli
containerd.io
docker-buildx-plugin
docker-compose-plugin
```

## 3.3 Verification

```bash
docker version
docker info
```

Then:

```bash
docker run --rm hello-world
```

`docker version` notably distinguishes between client and server versions.

## 3.4 Docker Desktop

Docker Desktop provides an integrated experience on Windows, macOS, and Linux.

On Windows, Linux containers typically use WSL 2.

Docker Desktop is not necessary to run Docker Engine on a Linux server.

# 4. Images, containers, repositories, tags, and digests

## 4.1 Image

An image is an immutable artifact, composed of layers and metadata.

Examples of references:

```text
nginx
nginx:alpine
python:3.14-slim
registry.example.org/team/app:1.4.2
```

## 4.2 Container

A container is a **running instance** created from an image.

The container notably has:

- a runtime configuration;
- namespaces;
- a writable layer;
- optionally volumes;
- optionally a network configuration;
- a main process.

## 4.3 Repository and registry

A **registry** hosts images, for example:

- Docker Hub;
- GitHub Container Registry;
- GitLab Container Registry;
- Harbor;
- a private OCI registry.

A **repository** groups versions of an image:

```text
example/app:1.0
example/app:1.1
example/app:latest
```

## 4.4 Tag

A tag is a mutable name:

```text
python:3.14
```

can refer to a different image after a new 3.14.x release.

## 4.5 Digest

A digest identifies content by its hash:

```text
python@sha256:...
```

For a highly reproducible deployment, we can pin by digest.

Conceptual example:

```dockerfile
FROM python:3.14-slim@sha256:<digest>
```

This increases reproducibility but requires a digest update strategy to receive security patches.

# 5. First commands

## 5.1 Download an image

```bash
docker pull nginx:alpine
```

## 5.2 List images

```bash
docker image ls
```

## 5.3 Create and run a container

```bash
docker run nginx:alpine
```

`docker run` conceptually combines:

```bash
docker create ...
docker start ...
```

## 5.4 Temporary execution

```bash
docker run --rm alpine:latest echo 'Bonjour'
```

`--rm` requests the container to be removed after execution.

## 5.5 Interactive mode

```bash
docker run --rm -it ubuntu:24.04 bash
```

- `-i` keeps stdin open;
- `-t` allocates a pseudo-terminal.

## 5.6 Detached mode

```bash
docker run -d --name web nginx:alpine
```

## 5.7 List containers

```bash
docker ps
docker ps -a
```

## 5.8 Logs

```bash
docker logs web
docker logs -f --tail 100 web
```

## 5.9 Execute a command in an existing container

```bash
docker exec -it web sh
```

`exec` must not be confused with creating a new container.

## 5.10 Inspect

```bash
docker inspect web
```

With Go template format:

```bash
docker inspect --format '{{.State.Status}}' web
```

## 5.11 Stop and remove

```bash
docker stop web
docker rm web
```

Force:

```bash
docker rm -f web
```

## 5.12 Cleanup

Avoid historical commands like:

```bash
# À éviter
docker rm $(docker ps -a -q)
docker rmi $(docker images -a -q)
```

Docker provides dedicated commands:

```bash
docker container prune
docker image prune
docker network prune
docker volume prune
docker system prune
```

Warning:

```bash
docker system prune -a --volumes
```

can delete a lot of data. Always understand its effect before executing it.

## 5.13 `attach`, `exec`, and shells: three different operations

Beginners often use `docker exec -it ... sh` as if "entering a container" were the fundamental operation. This phrasing is convenient but masks an important difference between three mechanisms: **attaching our terminal to the main process**, **creating a new process within the same namespaces**, and **starting a new container**.

Consider:

```bash
docker run -d --name web nginx:alpine
```

The main process of `web` is the one defined by the Nginx image. When we run:

```bash
docker attach web
```

Docker connects our terminal to the standard streams of the existing main process. No new shell is created. For a server writing logs to stdout, we would see those logs. If the main process reads stdin, our input can be passed to it. Be cautious: depending on the program and how we detach, we might send signals to the main process.

Conversely:

```bash
docker exec -it web sh
```

Create a new `sh` process in the namespaces with the already started container configuration. The shell is not "the container": it is simply an additional process. If we exit this shell, Nginx continues to run.

This distinction explains why `docker exec` is not available on a stopped container: an active execution environment is required to launch the new process.

Finally:

```bash
docker run --rm -it nginx:alpine sh
```

Creates a new container from the image and replaces the default command with `sh`. This shell does not live in the previous `web` container; it receives its own writable layer, its own PID namespace, and, depending on options, its own network.

A simple experiment clearly shows the difference:

```bash
# Conteneur A
docker run -d --name a alpine sleep 1d

# Deux processus supplémentaires dans A
docker exec -d a sleep 600
docker exec -d a sleep 900

docker top a
```

Container A then contains multiple processes, even though only one was launched as the main process. This also shows why "a container = a process" is a simplification. A more precise formulation would be: **a container has a main process that determines its lifecycle, but it can contain multiple processes sharing the same isolation set**.

### Why avoid manually fixing a container

`docker exec` is excellent for diagnostics: reading a file, testing DNS resolution, running `ps`, checking a variable, or querying a local endpoint. However, manually installing a package in a production container is generally a bad practice:

```bash
docker exec -it api sh
apt-get update
apt-get install ...
```

The modification exists only in the writable layer of this instance. It is neither described by the Dockerfile nor reproducible on the next machine. On the next `docker compose up --force-recreate`, deployment, or container replacement, the "fix" disappears.

The correct reflex is therefore: optionally diagnose with `exec`, then fix the Dockerfile, configuration, or image, and rebuild a versioned artifact.

# 6. Lifecycle and PID 1

## 6.1 The main process

A container remains alive as long as its main process remains alive.

Example:

```bash
docker run --rm alpine true
```

The container stops immediately because `true` terminates immediately.

## 6.2 Signals

When:

```bash
docker stop app
```

Docker first sends the configured stop signal, usually `SIGTERM`, then waits a delay before forcing with `SIGKILL` if necessary.

The application must therefore:

- correctly receive signals;
- properly finish ongoing requests;
- close connections;
- exit before the timeout.

## 6.3 The PID 1 problem

PID 1 has a particular behavior under Linux, especially for managing orphaned processes and signals.

For applications that create many child processes, we can use:

```bash
docker run --init ...
```

Docker then adds a small init to handle zombie reaping.

# 7. Dockerfile: Building an image

A `Dockerfile` describes how to produce an image.

## 7.1 Minimal example

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.14-slim

WORKDIR /app
COPY app.py .

CMD ["python", "app.py"]
```

Build:

```bash
docker build -t exemple:1.0 .
```

Run:

```bash
docker run --rm exemple:1.0
```

## 7.2 `FROM`

```dockerfile
FROM debian:13-slim
```

A base image must be:

- maintained;
- suitable for the runtime;
- sufficiently minimal;
- regularly updated.

"Smaller" does not automatically mean "more secure": maintainability and visibility of components also matter.

## 7.3 `RUN`

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
```

`apt-get update` and `apt-get install` must be in the same instruction to avoid reusing an old package list from the cache.

## 7.4 `COPY`

```dockerfile
COPY pyproject.toml uv.lock ./
COPY src/ ./src/
```

Prefer `COPY` over `ADD` when the additional functions of `ADD` are not required.

## 7.5 `WORKDIR`

```dockerfile
WORKDIR /app
```

Avoid fragile sequences of:

```dockerfile
RUN cd /app && ...
```

## 7.6 `ENV`

```dockerfile
ENV APP_ENV=production
```

An `ENV` variable is persistent in the image and visible in its configuration.

Do not store secrets there.

## 7.7 `ARG`

```dockerfile
ARG VERSION
RUN echo "$VERSION"
```

`ARG` is used for building, but **it is not a safe mechanism for providing secrets**. A value may be visible in the history, provenance, or metadata depending on the build.

## 7.8 `EXPOSE`

```dockerfile
EXPOSE 8000
```

`EXPOSE` documents a port expected by the application.

It does not publish the port to the host by itself.

Actual publication:

```bash
docker run -p 127.0.0.1:8000:8000 app
```

## 7.9 `ENTRYPOINT` and `CMD`

Example:

```dockerfile
ENTRYPOINT ["python", "-m", "myapp"]
CMD ["--port", "8000"]
```

Final command:

```text
python -m myapp --port 8000
```

The user can override `CMD`:

```bash
docker run app --port 9000
```

## 7.10 Exec form vs. shell form

Prefer generally:

```dockerfile
CMD ["python", "app.py"]
```

over:

```dockerfile
CMD python app.py
```

The exec form avoids an implicit shell layer and facilitates proper signal propagation.

# 8. Layers and Filesystem

## 8.1 Immutable Layers

Each build step contributes to a reusable content-addressable graph.

Images are content-addressable.

## 8.2 Writable Layer of the Container

When a container modifies its filesystem, changes are stored in a container-specific writable layer.

This layer is not the right place for important persistent data.

## 8.3 OverlayFS

On Linux, `overlay2`/OverlayFS is the usual solution for layered storage.

Long historical comparisons with AUFS and Device Mapper are now mostly of historical interest.

To check the driver in use:

```bash
docker info --format '{{.Driver}}'
```

## 8.4 Why removing a secret later is not sufficient

Bad:

```dockerfile
COPY secret.txt /tmp/secret.txt
RUN utiliser-secret /tmp/secret.txt
RUN rm /tmp/secret.txt
```

The secret may still be present in a previous layer.

You must use **BuildKit secrets**.

## 8.5 Understanding layers, cache, and copy-on-write

Layers are often presented as an internal detail serving only to reduce download sizes. However, they directly impact build speed, image sharing, security, and how to structure a Dockerfile.

Consider a pedagogical Dockerfile:

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

We can read it as a sequence of transformations. `FROM` provides a starting state. `COPY requirements.txt` adds a new set of files. `RUN pip install ...` produces a new filesystem state containing installed dependencies. The second `COPY` adds the application code. BuildKit does not reason solely in terms of "lines"; it builds a dependency graph and uses cache keys derived from the operation and its inputs.

This explains a classic optimization: files that change rarely should be introduced before files that change frequently. If we copy the entire project before installing dependencies:

```dockerfile
COPY . .
RUN pip install -r requirements.txt
```

a simple change to `README.md` or a Python file may invalidate the `COPY` step, and all subsequent operations. By copying the lockfile or dependency list first, we preserve the install cache as long as those files remain unchanged.

### Layers are shared

Two images built from the same base do not necessarily duplicate all data on disk. Blobs are content-addressable and can be shared. Similarly, a pull does not need to download a layer already available locally.

This property explains messages like:

```text
Already exists
```

during a `docker pull`. It also explains why a common base can improve the efficiency of an image fleet, even though this criterion should not lead to keeping an outdated base image solely to save a few blobs.

### The container's writable layer

At startup, image layers remain read-only. Docker adds a container-specific writable layer. When a program modifies a file from a lower layer, the union mechanism must present a modified version in the upper layer. This is the general principle of **copy-on-write**.

It is important to distinguish this writable layer from a volume. If we do:

```bash
docker run --name db postgres:18
```

and that important data is written only in the container's file system, it remains tied to that instance. Deleting the container deletes its writable layer. Therefore, a database must use a volume or explicitly managed storage.

### Why `docker commit` is not a build method

It is technically possible to turn a container's state into an image:

```bash
docker commit mon-conteneur mon-image:test
```

This command can be useful in certain forensic or experimental cases, but it does not replace a Dockerfile. A Dockerfile explains how to rebuild the image; `docker commit` captures a result without providing a reliable, readable, and versioned recipe.

### A deleted secret may still remain in a layer

Consider:

```dockerfile
COPY private-key /tmp/private-key
RUN utiliser /tmp/private-key
RUN rm /tmp/private-key
```

The deletion occurs in a later layer. The file is no longer visible in the final view, but the blob of the layer that introduced it may still contain its bytes. This is why build secrets security must be considered **before** the build, not fixed with a `rm` afterward.

BuildKit provides temporary secret mounts:

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=pypi_token \
    TOKEN=$(cat /run/secrets/pypi_token) && \
    outil-qui-utilise-le-token "$TOKEN"
```

then:

```bash
docker buildx build --secret id=pypi_token,src=./token.txt .
```

The secret is provided to the operation that needs it without becoming a permanent file in the resulting layer.

### Observe the history without confusing it with actual storage

We can inspect the declarative history:

```bash
docker history mon-image:1.0
```

and the configuration:

```bash
docker image inspect mon-image:1.0
```

But a modern OCI image is better understood as a set of content blobs + manifests + configuration rather than a naive stack of full snapshots. This nuance becomes important when working with BuildKit, multi-platform builds, or attestations.

### Older storage drivers

Older Docker courses detailed AUFS, devicemapper, Btrfs, or ZFS at length. This history remains useful for understanding Docker's evolution, but on modern Linux, OverlayFS/`overlay2` is the common path. Choosing a storage driver should not be treated as a setting that can be arbitrarily changed on an existing machine: the local storage of images and containers depends on it.

# 9. `.dockerignore`

The build context is what the client makes available to the builder.

Without `.dockerignore`, we risk sending:

- `.git/`;
- virtual environments;
- caches;
- dumps;
- secrets;
- large artifacts.

Example:

```text
.git
.venv
__pycache__
*.pyc
.env
.env.*
node_modules
coverage
build
dist
```

Note: `.dockerignore` reduces the context but does not replace a secret management policy.

# 10. BuildKit and Buildx

BuildKit is now the default build backend for Linux images with Docker Engine and Docker Desktop.

It is no longer necessary to manually enable:

```bash
export DOCKER_BUILDKIT=1
```

as in older versions.

## 10.1 Architecture

```text
Dockerfile
   |
Buildx
   |
BuildKit
   |
LLB / graphe de build
   |
cache + exécution parallèle
   |
image / registry / OCI / cache
```

## 10.2 Inspect builders

```bash
docker buildx ls
```

Create a dedicated builder:

```bash
docker buildx create \
  --name builder \
  --driver docker-container \
  --use \
  --bootstrap
```

## 10.3 BuildKit cache

BuildKit can mount a cache without integrating it into the final image.

Python example with pip:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.14-slim

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install requests
```

`apt` example:

```dockerfile
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends gcc
```

## 10.4 Build secrets

Local file:

```bash
docker buildx build \
  --secret id=pypi_token,src="$HOME/.config/pypi-token" \
  -t app .
```

Dockerfile:

```dockerfile
RUN --mount=type=secret,id=pypi_token \
    TOKEN="$(cat /run/secrets/pypi_token)" \
    && installer-prive --token "$TOKEN"
```

The secret is not copied into a final layer.

## 10.5 Build SSH forwarding

To access a private Git dependency without copying the private key:

```bash
docker buildx build --ssh default .
```

Dockerfile:

```dockerfile
RUN --mount=type=ssh git clone git@github.com:example/private.git
```

## 10.6 Multi-platform builds

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.org/app:1.0 \
  --push .
```

This typically produces an image index with multiple manifests.

## 10.7 Platform variables

```dockerfile
ARG TARGETPLATFORM
ARG TARGETARCH
ARG BUILDPLATFORM
```

Example:

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.26 AS build
ARG TARGETOS TARGETARCH
RUN GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/app ./cmd/app
```

# 11. Multi-stage builds

A multi-stage build allows compiling in a rich image and then running the result in a smaller image.

Go example:

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.26 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=build /out/server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

Benefits:

- no compiler in the final image;
- fewer runtime dependencies;
- smaller image;
- reduced attack surface.

# 12. Optimizing a Dockerfile

## 12.1 Order by stability

For Python:

```dockerfile
COPY pyproject.toml uv.lock ./
RUN installer-les-dependances
COPY src/ ./src/
```

Code changes often, dependencies less so.

This organization maximizes cache reuse.

## 12.2 Avoid Random Updates at Runtime

Avoid having the container perform the following at startup:

```bash
apt upgrade
pip install -U ...
```

The build must produce the artifact that will be executed.

## 12.3 A Clear Main Application Process

Avoid monolithic containers containing:

```text
nginx + postgres + redis + application + cron + sshd
```

unless there is a genuinely justified need.

Compose or an orchestrator generally allows separating these responsibilities.

## 12.4 Design the Dockerfile as a Reproducible Pipeline

A good Dockerfile is not simply a sequence of shell commands copied from an installation procedure. It must simultaneously meet several objectives: consistently producing the same type of artifact, leveraging the cache, minimizing the attack surface, excluding unnecessary build tools, and remaining comprehensible during an incident.

Consider a Python application. A naive first version might look like:

```dockerfile
FROM python:3.14
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

It may work, but several questions arise: Do we need a full image rather than `slim`? Are dependencies locked? Will the cache be invalidated with every code change? Is the process running as root? Does the build context contain `.git`, keys, or development files?

A production-ready version can separate responsibilities:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.14-slim AS builder

WORKDIR /build
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip wheel --wheel-dir /wheels -r requirements.txt

FROM python:3.14-slim AS runtime

RUN useradd --system --uid 10001 --create-home app
WORKDIR /app

COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels
COPY --chown=10001:10001 . .

USER 10001
CMD ["python", "app.py"]
```

The `builder` stage can contain compilers or caches that won't be present in the final image. The `runtime` stage only retrieves necessary artifacts. This approach often reduces size, but its primary benefit is to **separate the build environment from the runtime environment**.

### Minimal Size Doesn't Mean Maximum Security

A tiny image is attractive, but we must think in terms of operations. An exotic or nearly empty base image can complicate patches, certificates, locales, observability, or vulnerability analysis. A maintained base image, understood by the team and regularly rebuilt, is often preferable to an abstract quest for the smallest number of megabytes.

### Rebuild Rather Than Manual Patching

The Docker model encourages artifact immutability: when a system package receives a security fix, we shouldn't enter each container and run an update. Instead, we rebuild the image from a corrected base, run tests, produce a new digest, and replace the containers.

This logic aligns the runtime with a traditional delivery pipeline:

```text
sources + lockfiles + Dockerfile
            ↓
          build
            ↓
         tests/scans
            ↓
      image identifiée
            ↓
         registry
            ↓
        déploiement
```

The interesting result is not "a configured server," but **a reproducible and traceable artifact**.

### Local Cache, CI Cache, and Remote Cache

On the developer's workstation, BuildKit naturally reuses its local cache. In CI, a disposable runner may start without cache on every execution. Buildx allows importing and exporting caches according to different backends. The right strategy depends on the CI system, registry, and rebuild cost.

The goal isn't to preserve the cache at all costs. A compromised or inconsistent cache should never become more important than build reproducibility. The cache is an optimization: sources, versions, and lockfiles must remain the reference truth.

### `ARG`, `ENV`, and Secrets: Three Distinct Needs

An `ARG` is used to parameterize the build:

```dockerfile
ARG APP_VERSION
```

An `ENV` configures the image's environment or provides a default value for runtime:

```dockerfile
ENV APP_ENV=production
```

A secret must pass through a dedicated mechanism. Using:

```dockerfile
ARG PASSWORD
```

does not make it a secret. Depending on the build chain, parameters may end up in the history or attestations. Similarly, an `ENV API_TOKEN=...` becomes a persistent property of the image.

This conceptual separation avoids a large portion of accidental leaks in images.

# 13. Volumes and Persistence

Docker distinguishes several mechanisms.

## 13.1 Writable Layer

Ephemeral and tied to the container.

Avoid for data we need to preserve.

## 13.2 Named Volume

Creation:

```bash
docker volume create pgdata
```

Usage:

```bash
docker run -d \
  --name postgres \
  -v pgdata:/var/lib/postgresql/data \
  postgres:18
```

Inspection:

```bash
docker volume inspect pgdata
```

## 13.3 `--mount` Syntax

More explicit:

```bash
docker run --rm \
  --mount type=volume,source=pgdata,target=/data \
  alpine ls /data
```

## 13.4 Bind Mount

```bash
docker run --rm \
  --mount type=bind,source="$PWD",target=/workspace \
  alpine ls /workspace
```

A bind mount directly exposes a host path.

Consequences:

- tight coupling to host filesystem structure;
- potential UID/GID issues;
- possibility to modify host files;
- reduced portability.

## 13.5 Read-Only

```bash
docker run --rm \
  --mount type=bind,source="$PWD/config",target=/config,readonly \
  app
```

## 13.6 `tmpfs`

For temporary in-memory data:

```bash
docker run --rm \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  app
```

## 13.7 Backing Up a Volume

Docker does not replace a backup strategy.

Simple educational example:

```bash
docker run --rm \
  -v pgdata:/source:ro \
  -v "$PWD/backups":/backup \
  alpine \
  tar czf /backup/pgdata.tar.gz -C /source .
```

For a database, a consistent application-level backup (e.g., `pg_dump`) is often preferable to a raw file copy of active files.

# 14. UID, GID, and Permissions

A UID inside the container is interpreted by the host kernel.

With a bind mount, this becomes immediately visible.

Example Dockerfile:

```dockerfile
RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --home /app app

USER app
```

Avoid global solutions like:

```bash
chmod -R 777 ...
```

which hide the problem instead of solving it.

## 14.1 Persistence, Permissions, and Identity: Reasoning from the Host Perspective

Volume issues are rarely abstract "Docker" problems. They often arise from the intersection of two worlds: paths and identities visible inside the container, and the actual files stored somewhere on the host.

Consider a bind mount:

```bash
docker run --rm \
  --mount type=bind,src="$PWD/data",dst=/data \
  mon-image
```

The container's `/data` directory directly corresponds to `./data` on the host. If the container process runs with UID 10001 and creates `/data/result.txt`, the kernel writes the file with the process's effective identity. On the host, we can see a numeric owner `10001`, even though no human account with that name exists in the host's `/etc/passwd`.

This is an important consequence: **usernames are a presentation; filesystem access control is primarily based on numeric UID/GID**.

This reality causes common development errors. The image defines:

```dockerfile
USER 10001
```

then Compose mounts the local repository:

```yaml
volumes:
  - .:/app
```

If the repository files don't allow UID 10001 to write, the application fails. The wrong solution often involves running the container as root or using `chmod -R 777`. The right solution depends on the need: should the container actually modify the code? Can the repository be mounted read-only? Should the development UID be matched? Would a named volume be more appropriate for written data?

### Named Volume vs. Bind Mount?

A bind mount is excellent when the host needs to know the location and directly manipulate the files: source code during development, configuration files managed with Git, certificates provided by the host, import/export directories.

A named volume is well-suited when Docker should manage the lifetime of a data set without the application depending on a specific host path: PostgreSQL data, application state, explicitly desired durable cache.

```bash
docker volume create pgdata

docker run --rm \
  --mount type=volume,src=pgdata,dst=/var/lib/postgresql/data \
  postgres:18
```

The volume is not "in the container." It has its own lifetime. Deleting the container does not automatically delete it.

We can observe it:

```bash
docker volume inspect pgdata
```

but we should avoid directly relying on the internal implementation path `_data` to build our backup strategy. Backup operations must be explicit and tested.

### Backing Up a Volume Does Not Mean Copying Files On-the-Fly

For a static files directory, an archive may suffice:

```bash
docker run --rm \
  --mount type=volume,src=uploads,dst=/source,readonly \
  --mount type=bind,src="$PWD/backups",dst=/backup \
  alpine \
  tar czf /backup/uploads.tgz -C /source .
```

For an active database, copying files directly can produce an inconsistent backup. Use the mechanisms provided by the engine: logical dump, coordinated snapshot, physical backup tool, or controlled shutdown depending on the DBMS.

The Docker course must therefore separate two questions: **where do data persist?** and **how do we obtain a restoreable backup?** A volume primarily addresses the first.

### Temporary Writing with `tmpfs`

Some writes should not survive the image or the container. A `tmpfs` mount is suitable for temporary data:

```bash
docker run --rm \
  --tmpfs /tmp:rw,noexec,nosuid,size=128m \
  mon-image
```

This approach can also be useful with a read-only root filesystem. We make the image immutable at runtime and only allow writing to explicitly designated locations.

### User Namespaces Modify UID Mapping

With `userns-remap` or rootless mode, the UID visible inside the container may be translated to another UID on the host. This layer of mapping reduces the impact of a process that believes it is `root` in its namespace, but it makes permission analysis more subtle.

We then need to observe the mappings:

```bash
cat /proc/self/uid_map
cat /proc/self/gid_map
```

or those of the relevant PID from the host. The question is no longer simply "what UID do I see in the container?", but "to which host identity is this UID mapped?"

This understanding is particularly important for bind mounts and shared filesystems.

# 15. Docker Networks

## 15.1 Default Bridge Network

Docker typically creates a default bridge named:

```text
bridge
```

However, for an application, it is preferable to create a **user-defined bridge**.

## 15.2 Creating a Network

```bash
docker network create appnet
```

Then:

```bash
docker run -d --name db --network appnet postgres:18
docker run -d --name api --network appnet app
```

On a user network, the internal DNS allows connecting to:

```text
db
```

by its name.

## 15.3 Publishing a Port

```bash
docker run -d \
  -p 127.0.0.1:8080:80 \
  nginx:alpine
```

Here:

```text
127.0.0.1:8080 -> conteneur:80
```

Binding to `127.0.0.1` avoids unintended external network exposure.

## 15.4 `EXPOSE` Is Not `-p`

`EXPOSE 80` documents.

`-p 8080:80` actually publishes.

## 15.5 Host Mode

```bash
docker run --network host ...
```

The container shares the host's network stack.

This reduces isolation and should only be used for specific needs.

## 15.6 None Mode

```bash
docker run --network none ...
```

The container does not have standard network connectivity.

## 15.7 Macvlan and ipvlan

They allow containers to be more directly integrated into a specific L2/L3 network.

They are useful in certain network or legacy environments, but are more complex than a bridge.

Do not invent a subnet, gateway, or failover IP from an example: these values depend entirely on the actual infrastructure.

# 16. DNS and Name Resolution

On a Docker user network, service/container names can be resolved by Docker's built-in DNS.

Example:

```bash
docker exec api getent hosts db
```

In a Compose application, use the **service name**, not its ephemeral IP address.

Bad:

```text
DB_HOST=172.18.0.4
```

Good:

```text
DB_HOST=db
```

## 16.1 Tracing a Network Packet End-to-End

Docker networking becomes much simpler when we follow the path of a connection rather than learning a list of commands. Imagine a `web` container connected to a user-defined bridge network and publishing port 8000 on `127.0.0.1:8080`.

Inside the container, the application must first listen on an address accessible from its network namespace. A very common mistake is to start a server on:

```text
127.0.0.1:8000
```

This address refers to the loopback **of the container**. The port published by Docker cannot magically make an application accessible if it only listens on this interface. For a service intended to receive connections from the container's network, the application typically listens on:

```text
0.0.0.0:8000
```

or the appropriate address in the namespace.

The container typically has an `eth0` interface, which corresponds to one end of a `veth` pair. The other end is visible on the host. On a user-defined bridge, Docker connects these interfaces to a Linux bridge managed by the daemon. Containers on the same network can then communicate and benefit from service name resolution via DNS.

We can examine the information from Docker:

```bash
docker network inspect mon-reseau
```

and, on the host side, with standard Linux tools:

```bash
ip link
ip addr
ip route
```

The key point is that Docker does not replace the Linux network: it automatically configures namespaces, virtual interfaces, bridges, routes, and filtering rules.

### Port Publishing

With:

```bash
docker run -p 127.0.0.1:8080:8000 ...
```

we declare that port 8080 on the host must allow access to port 8000 in the container. Specifying `127.0.0.1` limits listening to the local machine, which is very different from:

```bash
docker run -p 8080:8000 ...
```

which may publish the port on more host interfaces depending on the configuration.

`EXPOSE 8000` in the Dockerfile does not create any of these rules. `EXPOSE` documents the image's intention; `-p` or the `ports` section in Compose configures the actual exposure.

### Service Communication in Compose

Assuming:

```yaml
services:
  api:
    ...
  db:
    image: postgres:18
```

If `api` and `db` share the same Compose network, the API typically needs to connect to the database using:

```text
db:5432
```

and not `localhost:5432`. In the `api` container, `localhost` refers to `api` itself. The name `db` is resolved by the DNS provided on the Compose network.

This distinction explains many failures: a configuration copied from a non-containerized environment continues to use `127.0.0.1`, while the two services are now in separate network namespaces.

### Network Diagnostics Method

When a connection fails, proceed layer by layer:

1. Is the process running?
2. Is it listening on the correct port and address inside the container?
3. Do both services share a network?
4. Does the DNS name resolve?
5. Does the connection work from a container on the same network?
6. If access comes from the host, is the port published?
7. If access comes from another machine, does the host's published interface and firewall allow it?

Examples:

```bash
docker compose ps
docker compose logs api
docker network inspect projet_backend
docker exec api getent hosts db
```

Depending on the image, diagnostic tools like `curl`, `ss`, or `ping` may not be installed. It may be preferable to run a temporary diagnostic container on the same network rather than bloat the production image solely for these tools.

### Internal Network and Surface Reduction

A database used only by the API generally has no reason to be published on the host. A Compose network `internal: true` can reinforce this architectural intention. This does not replace authentication for the database or host filtering, but reduces accidental exposure paths.

# 17. Resource Limits

Without limits, a container can consume a significant portion of the host's resources.

## 17.1 Memory

```bash
docker run --memory=512m --memory-swap=512m app
```

## 17.2 CPU

```bash
docker run --cpus=1.5 app
```

## 17.3 PIDs

```bash
docker run --pids-limit=200 app
```

## 17.4 Observing

```bash
docker stats
```

The underlying mechanisms rely on kernel cgroups.

# 18. Healthchecks

A running process is not necessarily a healthy application.

Dockerfile:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["/app/healthcheck"]
```

Inspect:

```bash
docker inspect --format '{{json .State.Health}}' app
```

A healthcheck must be:

- fast;
- local;
- stable;
- representative of the service's ability to function.

Avoid a healthcheck that triggers a costly business operation.

# 19. Security: Threat Model

Docker provides isolation, but a container is not a perfect security boundary.

We must protect:

- the host;
- the Docker daemon;
- images;
- the registry;
- the build chain;
- secrets;
- the network;
- persistent data;
- CI/CD.

# 20. Runtime Security

## 20.1 Avoid Running as Root When Not Necessary

Dockerfile:

```dockerfile
RUN useradd --system --uid 10001 app
USER 10001
```

The container's `root` is not automatically the host's `root`, but reducing privileges minimizes the impact of a compromise.

## 20.2 Capabilities

Instead of `--privileged`, remove unnecessary capabilities:

```bash
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  app
```

`--privileged` disables most standard protections and should remain exceptional.

## 20.3 Read-Only Root Filesystem

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  app
```

## 20.4 `no-new-privileges`

```bash
docker run \
  --security-opt no-new-privileges=true \
  app
```

## 20.5 Seccomp

Docker applies a default seccomp profile on Linux.

Avoid:

```bash
--security-opt seccomp=unconfined
```

unless for diagnosis or a perfectly understood need.

## 20.6 AppArmor / SELinux

Depending on the distribution, Docker may integrate with AppArmor or SELinux.

Do not systematically bypass security policies when an application encounters an issue: diagnose the cause.

# 21. Rootless Docker

The rootless mode allows running the daemon and containers without a root daemon.

Primary goal: reduce the consequences of a daemon or container compromise.

Verify:

```bash
docker info | grep -i rootless
```

Rootless relies on:

- user namespaces;
- subordinate UID/GID;
- user-space networking tools depending on configuration.

It may have differences or limitations for:

- privileged ports;
- certain network functions;
- cgroups depending on the distribution;
- device access;
- highly privileged workloads.

Rootless is excellent when the application requirement is compatible, but it does not turn an untrustworthy container into a perfect sandbox.

# 22. User namespaces

Another approach is remapping the rootful daemon users with `userns-remap`.

The principle:

```text
root dans le conteneur
       |
       v
UID non privilégié sur l'hôte
```

This reduces the direct mapping between container UID 0 and host UID 0.

Rootless mode and `userns-remap` support different operating models.

# 23. Secrets

## 23.1 What is not a secure secret

Bad:

```dockerfile
ENV DATABASE_PASSWORD=supersecret
```

Bad:

```dockerfile
ARG TOKEN=...
```

Bad:

```dockerfile
COPY .env /app/.env
```

## 23.2 Build secrets

Use:

```dockerfile
RUN --mount=type=secret,id=token ...
```

with:

```bash
docker build --secret id=token,src=token.txt .
```

## 23.3 Runtime secrets

Docker Engine alone does not provide exactly the same secrets mechanism as Swarm/Kubernetes.

Depending on the environment, use:

- a read-only mounted file;
- a secret manager;
- a platform mechanism;
- Docker Swarm secrets if using Swarm.

Avoid putting sensitive secrets directly in environment variables whenever possible, as they may end up in:

- diagnostics;
- dumps;
- inspection tools;
- errors;
- child processes.

## 23.4 Building a Docker threat model

Docker hardening becomes more consistent when we start from trust boundaries. Several assets are at stake: the host, the daemon, images, secrets, the registry, persistent data, and network services.

The most often overlooked risk is that a container is not equivalent to a virtual machine boundary. A compromised process remains a process communicating with the same Linux kernel as the rest of the host. Namespaces, capabilities, seccomp, and LSM significantly reduce its view and capabilities, but security still depends on the kernel and configuration.

Therefore, we must stack multiple protections rather than seek a magic solution.

### First layer: reduce process privileges

A service image typically has no reason to start as root:

```dockerfile
RUN useradd --system --uid 10001 app
USER 10001
```

At runtime, we can remove capabilities:

```bash
docker run --cap-drop=ALL ...
```

then reintroduce only explicitly necessary capabilities. Avoid the reflex to use `--privileged` because an operation fails. This option grants wide device access and neutralizes several isolation mechanisms; it should be treated as a very well-justified infrastructure exception.

### Second layer: reduce what the process can modify

A read-only root filesystem turns many malicious persistence or application errors into visible failures:

```bash
docker run --read-only --tmpfs /tmp ...
```

Configuration bind mounts can be mounted `readonly`. Host directories should only be exposed if necessary. Mounting `/`, `/var/run`, or the Docker socket in a service often gives the container far more control than its functional role requires.

### Third layer: maintain seccomp and LSM

Docker provides a default seccomp profile and can integrate with AppArmor or SELinux depending on the distribution. Disabling these mechanisms to "make an application work" should trigger an investigation: which specific system call or access is blocked? Can we adjust the policy instead of removing the entire barrier?

The same reasoning applies to:

```yaml
security_opt:
  - no-new-privileges:true
```

which prevents a process and its descendants from acquiring new privileges via mechanisms such as certain setuid binaries.

### Rootless and `userns-remap`

The rootless mode runs the daemon and containers within an unprivileged user namespace. This reduces the potential impact of a daemon or runtime compromise. It does not, however, turn every container into a perfect sandbox: the rootless-specific restrictions, UID/GID mappings, networking, and volumes must be understood and tested.

`userns-remap` is different: the rootful daemon remains privileged, but container users are mapped to an unprivileged range on the host. Both mechanisms share the concept of user namespaces but do not move the same privilege boundary.

### The Docker socket as a root API

Mounting:

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

in a CI, administration, or monitoring container is extremely powerful. A process capable of freely using this API can request the rootful daemon to create a privileged container or mount the host's filesystem.

Therefore, this socket should be considered a system administration API, not a simple application socket.

### Image security and supply chain

Even a perfectly hardened runtime can execute a vulnerable or compromised image. Therefore, it is also necessary to control the artifact's creation:

- Maintained base with known provenance;
- Locked dependencies;
- Build without persistent secrets;
- Vulnerability scanning;
- SBOM;
- Provenance attestation;
- Managed registry and push permissions;
- Deployment by immutable tag or digest according to requirements.

BuildKit can attach SBOM and provenance attestations to images. The SBOM describes the components; provenance describes how the artifact was built. They improve traceability but do not replace Dockerfile review or security testing.

A realistic trust chain therefore does not only ask "does the image contain a CVE?". It also asks: **who can publish under this name? which commit produced this digest? which dependencies were used? what environment built the image?**

### Outbound network policy and secrets

Runtime secrets should only be provided to services that require them. A compromised application with a powerful token and unlimited outbound network access can exfiltrate data even if its filesystem is read-only.

In high-expectation environments, network segmentation, secret permissions, rotation, token lifetime, and access logging must also be considered.

This threat-based approach avoids a purely decorative checklist: each security option must protect a specific asset against an identified attack capability.

# 24. Docker Compose

Docker Compose describes a multi-container application in a YAML file.

The modern command is:

```bash
docker compose
```

and not the older Python binary:

```bash
# Ancienne commande
docker-compose
```

As of August 31, 2026, Docker Compose v5.4.0 is the recent stable version verified.

## 24.1 `compose.yaml` File

Example:

```yaml
services:
  web:
    build:
      context: .
    ports:
      - "127.0.0.1:8080:8000"
    environment:
      DATABASE_URL: postgresql://app@db/app
    depends_on:
      db:
        condition: service_healthy
    networks:
      - frontend
      - backend

  db:
    image: postgres:18
    environment:
      POSTGRES_USER: app
      POSTGRES_DB: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - dbdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
    networks:
      - backend
    secrets:
      - db_password

networks:
  frontend:
  backend:
    internal: true

volumes:
  dbdata:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

> [!warning]
> A Compose-defined secret from a local file remains dependent on the security of that file on the host. Compose is not a distributed vault by itself.

## 24.2 No mandatory `version:` key

Modern Compose files follow the **Compose Specification**.

Avoid older examples starting with:

```yaml
version: "3.8"
```

The top-level `version` key is now obsolete/informative and is not required for a modern Compose file.

## 24.3 Essential Commands

```bash
docker compose config
docker compose pull
docker compose build
docker compose up
docker compose up -d
docker compose ps
docker compose logs -f
docker compose exec web sh
docker compose run --rm web commande
docker compose stop
docker compose restart
docker compose down
```

Also remove named volumes:

```bash
docker compose down --volumes
```

Use with caution.

## 24.4 `depends_on` Does Not Replace a Retry Protocol

Even with:

```yaml
depends_on:
  db:
    condition: service_healthy
```

a production application must handle:

- database restart;
- network disruption;
- temporary unavailability;
- reconnection.

The startup order does not guarantee permanent availability.

## 24.5 Profiles

```yaml
services:
  adminer:
    image: adminer
    profiles: ["debug"]
```

Activation:

```bash
docker compose --profile debug up
```

## 24.6 Watch

For development, Compose can watch and synchronize changes:

```yaml
services:
  web:
    build: .
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: ./pyproject.toml
```

Then:

```bash
docker compose watch
```

## 24.7 Override and Merging

We can combine:

```bash
docker compose \
  -f compose.yaml \
  -f compose.dev.yaml \
  up
```

Always verify the merged result:

```bash
docker compose \
  -f compose.yaml \
  -f compose.dev.yaml \
  config
```

## 24.8 Compose as an Application Description, Not a Startup Script

A Compose file is easier to maintain if we consider it as the **declarative description of a set of services** rather than a YAML translation of a long sequence of `docker run`.

Each service answers several questions: what image or build does it depend on? what persistent data does it use? which networks does it belong to? what variables and secrets does it receive? what resources or security policies are applied to it? how can we verify its health?

Take a classic application: browser → reverse proxy → API → database. A healthy model might create two networks:

```text
frontend : proxy <-> api
backend  : api   <-> db
```

The proxy does not need direct access to the database; the database does not need to be published on the host. The Compose file topology then becomes part of the architectural documentation.

### `depends_on` Describes an Order, Not Business Resilience

Even with:

```yaml
depends_on:
  db:
    condition: service_healthy
```

the API must handle a subsequent database outage. A database might be healthy at startup but restart ten minutes later. Resilience therefore also belongs to the application: timeouts, retries, backoff, reconnection, and degraded behavior.

This idea is general: an orchestrator can decide **when** to start a process, but it cannot make an application protocol fault-tolerant on behalf of the code.

### Variables and Interpolation

Compose can interpolate variables from the environment or a `.env` file. This is convenient for non-sensitive values: project name, development port, image tag, or public URL. It should not be inferred that `.env` is a secrets vault. A file containing passwords must be protected, excluded from Git, and ideally replaced by an environment-specific secrets mechanism.

Before deployment, this command is extremely useful:

```bash
docker compose config
```

It displays the resulting configuration after interpolation and merging of files. This is often the fastest way to detect an empty variable, an unexpected override, or a structural error.

### `up`, `run`, and `exec`

The three commands serve different purposes:

```bash
docker compose up -d
```

converges the project to the state described by Compose;

```bash
docker compose run --rm api python -m myapp.migrate
```

creates a one-off container based on the service definition;

```bash
docker compose exec api sh
```

runs an additional process inside the already active `api` container.

For a database migration, `run --rm` may be preferable when we want an ephemeral task independent of the server process. For diagnostics on an already running instance, `exec` is more appropriate.

### Compose in Production: Neither Forbidden Nor Magical

It is common to hear two exaggerated statements: "Compose is only for development" or, conversely, "Compose replaces an orchestrator." Neither is satisfactory.

On a single host, Compose can provide a straightforward production solution: versioned files, networks, volumes, healthchecks, simple restart policies, and updates. For many internal services or moderately sized applications, this simplicity is a strength.

When requirements become multi-node—placement, rescheduling to another machine, autoscaling, distributed rolling updates, cluster service discovery—it's time to evaluate an orchestrator. The right architecture is the one that meets operational needs with the complexity level the team can effectively manage.

# 25. Compose in production: limitations

Compose is very useful for:

- development;
- integration;
- testing;
- single-host services;
- well-controlled small deployments.

Compose alone does not provide all the functions of a distributed orchestrator:

- multi-node scheduling;
- automatic rescheduling to another node;
- advanced rollout primitives;
- cluster control;
- distributed autoscaling.

For these needs, consider:

- Kubernetes;
- Nomad;
- Docker Swarm depending on context;
- managed platforms.

Do not add Kubernetes reflexively to an application that works well on a single host with Compose.

# 26. Build, registry, and push

## 26.1 Tagging

```bash
docker tag app:local registry.example.org/team/app:1.4.0
```

## 26.2 Login

```bash
docker login registry.example.org
```

Avoid putting passwords in plain text in shell history.

In automation:

```bash
printf '%s' "$REGISTRY_TOKEN" | \
  docker login registry.example.org \
    --username "$REGISTRY_USER" \
    --password-stdin
```

## 26.3 Push

```bash
docker push registry.example.org/team/app:1.4.0
```

## 26.4 Immutable tags and digests

A healthy strategy distinguishes:

- readable tags: `1.4.0`;
- channel tags: `stable`;
- exact digest for cryptographic content identity.

# 27. Multi-architecture

List builder platforms:

```bash
docker buildx inspect --bootstrap
```

Build:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag registry.example.org/app:1.0 \
  --push .
```

Verify:

```bash
docker buildx imagetools inspect registry.example.org/app:1.0
```

Be careful not to assume that simple QEMU emulation always matches native compilation performance and behavior.

# 28. Reproducibility

A perfectly bit-for-bit reproducible build can be difficult, but we can significantly improve reproducibility.

## 28.1 Pin dependencies

For the application:

- lockfiles;
- exact versions;
- hashes where the ecosystem supports it.

For the base image:

- precise tag;
- optionally digest.

## 28.2 Avoid relying on `latest`

Avoid in production:

```dockerfile
FROM python:latest
```

Prefer:

```dockerfile
FROM python:3.14-slim
```

or a digest with an automated update process.

# 29. Supply chain: SBOM and provenance

The security of an image concerns more than just its runtime configuration.

We must be able to answer:

- what packages does it contain?
- what base image was used?
- what commit produced the artifact?
- with which builder?
- what known vulnerabilities exist?

## 29.1 Generate an SBOM with Docker Scout

```bash
docker scout sbom --format list image:tag
```

SPDX:

```bash
docker scout sbom --format spdx image:tag > sbom.spdx.json
```

Docker Scout can analyze:

- images;
- archives;
- OCI layouts;
- local directories.

## 29.2 BuildKit attestations

```bash
docker buildx build \
  --sbom=true \
  --provenance=mode=max \
  --tag registry.example.org/app:1.0 \
  --push .
```

SBOM and provenance attestations are attached to the image index when the storage/driver used supports it.

## 29.3 Inspect vulnerabilities

```bash
docker scout quickview image:tag
docker scout cves image:tag
docker scout recommendations image:tag
```

A scanner does not prove an image is secure:

- some vulnerabilities may not be known yet;
- some CVEs may be non-exploitable in context;
- configuration and application matter as much as packages.

# 30. Signing and trust

A modern trust chain can include:

- OCI digest;
- artifact signature;
- provenance;
- SBOM;
- deployment policy;
- controlled registry.

The fundamental point is to deploy a **verifiable and identified artifact**, not "something called `latest`".

# 31. Logs and observability

## 31.1 stdout / stderr

A containerized application should generally write its application logs to stdout/stderr.

```bash
docker logs app
```

## 31.2 Log driver

Inspect:

```bash
docker info --format '{{.LoggingDriver}}'
```

Docker can use different log drivers depending on the infrastructure.

## 31.3 Rotation

Without a strategy, logs can fill up the disk.

Example `daemon.json`:

```json
{
  "log-driver": "local"
}
```

or configure the options appropriate for the chosen driver.

Any modification to the daemon must be tested according to the distribution and context.

# 32. Diagnostics

## 32.1 Container stops immediately

```bash
docker ps -a
docker logs <nom>
docker inspect <nom>
```

Then check the exit code:

```bash
docker inspect \
  --format '{{.State.ExitCode}} {{.State.Error}}' \
  <nom>
```

## 32.2 Port not accessible

```bash
docker port web
docker inspect web
```

Check inside the container:

```bash
docker exec web ss -lntp
```

Common error: the application listens only on:

```text
127.0.0.1
```

**inside the container**, whereas it often needs to listen on:

```text
0.0.0.0
```

and then be protected by the appropriate network mapping on the host.

## 32.3 DNS

```bash
docker exec app getent hosts db
```

## 32.4 Full disk

```bash
docker system df
docker system df -v
```

Then identify precisely:

- unused images;
- build cache;
- volumes;
- logs;
- container layers.

## 32.5 Build cache

```bash
docker buildx du
docker buildx prune
```

## 32.6 Why isn't my build using the cache?

Inspect:

- order of `COPY` commands;
- files that change in the context;
- build arguments;
- base image;
- mounts;
- builder used.

Use explicit output:

```bash
docker buildx build --progress=plain .
```

# 33. Docker daemon and configuration

The rootful daemon is typically configured via:

```text
/etc/docker/daemon.json
```

Very simple example:

```json
{
  "live-restore": true
}
```

The exact configuration depends on:

- the distribution;
- systemd;
- containerd image store;
- networking;
- proxies;
- registry mirrors;
- security.

Always validate the configuration before restarting a production host.

# 34. Remote Docker and contexts

Avoid exposing the unsecured Docker API directly over TCP.

For managing a remote host, an SSH context is often safer:

```bash
docker context create prod \
  --docker host=ssh://admin@docker.example.org
```

Then:

```bash
docker --context prod ps
```

or:

```bash
docker context use prod
```

This avoids manually configuring a public TCP API when it's not necessary.

# 35. Privileged containers and devices

## 35.1 `--privileged`

```bash
docker run --privileged ...
```

grants very significant privileges.

Do not use it as a universal solution to a permission problem.

## 35.2 Targeted device

If the application only needs a specific device:

```bash
docker run --device /dev/ttyUSB0 app
```

it remains more precise than `--privileged`.

# 36. Docker and firewalls

Docker can automatically create filtering/NAT rules.

On a host using nftables/iptables or a strict firewall policy, it's important to understand the interaction between:

- Docker;
- the `DOCKER-USER` chain or equivalent mechanism depending on backend/version;
- the distribution's firewall;
- forwarding rules;
- port publishing.

Do not conclude a port is blocked solely because a tool like UFW doesn't show it as allowed: verify the actual network chain being applied.

# 37. Backup and restore

## 37.1 Backup configuration

Version:

- Dockerfiles;
- `compose.yaml`;
- migration scripts;
- non-secret configuration files;
- infrastructure as code.

## 37.2 Backup data

Depending on the service:

- logical dump;
- consistent snapshot;
- volume backup;
- application-level backup.

## 37.3 An image is not a container backup

`docker commit` exists but should not be the standard maintenance strategy for an application.

The desired state must be reproducible from:

```text
code + Dockerfile + configuration + données sauvegardées
```

# 38. CI/CD

Typical pipeline:

```text
lint
  |
tests
  |
build
  |
scan
  |
SBOM / provenance
  |
push par digest
  |
deploy
  |
healthcheck
```

Example CI build:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --provenance=mode=max \
  --sbom=true \
  -t "$IMAGE:$VERSION" \
  -t "$IMAGE:$GIT_SHA" \
  --push .
```

The registry secret must come from the CI's secret system.

# 39. Docker Compose: full project example

Directory structure:

```text
project/
├── compose.yaml
├── .env.example
├── api/
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── src/
├── nginx/
│   └── default.conf
└── secrets/
    └── .gitignore
```

## 39.1 API Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.14-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN useradd --system --uid 10001 --create-home app

WORKDIR /app

COPY pyproject.toml ./
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --no-cache-dir .

COPY src/ ./src/

USER 10001
EXPOSE 8000

CMD ["python", "-m", "src"]
```

In a real project, adjust the order of `COPY` and the Python package build according to the tool used to properly preserve the cache.

## 39.2 Compose

```yaml
services:
  proxy:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      api:
        condition: service_healthy
    networks:
      - frontend

  api:
    build:
      context: ./api
    environment:
      DATABASE_HOST: db
      DATABASE_NAME: app
      DATABASE_USER: app
      DATABASE_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    networks:
      - frontend
      - backend
    read_only: true
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    healthcheck:
      test: ["CMD", "python", "-m", "src.healthcheck"]
      interval: 10s
      timeout: 3s
      retries: 5

  db:
    image: postgres:18
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - dbdata:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

networks:
  frontend:
  backend:
    internal: true

volumes:
  dbdata:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

## 39.3 Commands

```bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

## 39.4 Read this project as a production flow

The value of the previous example is not just its syntax. It demonstrates how the different concepts from the course combine.

The proxy is the only service with a port published. This creates a clear boundary: the user enters through the proxy, but cannot directly reach the API or database from the outside. The `frontend` network allows the proxy to contact `api`; the `backend` network allows the API to reach `db`. Since the database is not part of `frontend`, the proxy does not even have a direct network path to it.

The API uses `read_only: true`. This forces the application to explicitly declare the locations that should remain writable, such as `/tmp` via `tmpfs`. This constraint is useful: an application that suddenly tries to write to its code or `/etc` will fail instead of silently modifying the container.

`cap_drop: [ALL]` and `no-new-privileges:true` further reduce privileges. In a real project, we shouldn't apply these options mechanically: we test the application and reintroduce only the capability that is actually needed, if any.

The database password is mounted as a secret file and referenced by `*_PASSWORD_FILE`. It is neither in the image nor directly in a Compose variable value. This approach remains a local secret file and must be protected on the host, but it avoids several common mistakes.

The API's healthcheck allows the proxy to wait for a condition richer than "the process has started." The PostgreSQL healthcheck independently verifies that the server accepts connections. These tests should remain short and representative; a healthcheck performing a heavy business operation every five seconds could itself create undesirable load.

### Building and identifying the image

In development:

```bash
docker compose build
```

In production, a more robust chain typically builds the image in CI, tests it, assigns it an immutable tag or digest, pushes it to the registry, and then the server simply pulls and runs the artifact.

For example:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag registry.example.org/team/api:1.8.3 \
  --sbom=true \
  --provenance=mode=max \
  --push ./api
```

BuildKit can produce provenance and SBOM attestations attached to the image when stored in a format/registry that preserves them. A minimal provenance is generated by default in several Buildx paths; explicitly requesting the level and SBOM makes the intention clearer in a CI chain.

The production Compose file can then reference:

```yaml
image: registry.example.org/team/api:1.8.3
```

or an exact digest if the delivery process provides for it.

### Update and rollback

A simple single-host update often follows this flow:

```bash
docker compose pull
docker compose config
docker compose up -d
docker compose ps
docker compose logs --tail 100
```

Before that, we must know how to revert to the previous image and how to restore data if a migration is irreversible. Software rollback is trivial only if the data schema remains compatible.

This is why backups and migrations are separate topics from image deployment. A persistent volume is not a backup; it is merely storage whose lifetime exceeds that of the container.

### What we must be able to explain during an incident

To exploit this project, a team member should be able to quickly answer:

- Which image digest is currently running?
- Which ports are actually published?
- Which services share each network?
- Where are the persistent data stored?
- Which user runs the application?
- Which secrets are mounted and from where?
- Which healthcheck is failing?
- What resource limit or OOM might have caused the shutdown?

Docker becomes reliable in production when these questions don't require magic: the image, Compose, logs, and configuration should make the state sufficiently observable and reproducible.

# 40. Common Mistakes

## 40.1 Using `docker-compose`

Old:

```bash
docker-compose up
```

Modern:

```bash
docker compose up
```

## 40.2 Using `DOCKER_BUILDKIT=1` as a requirement

BuildKit is already the default builder for modern Linux builds.

## 40.3 Installing everything manually inside a container

Bad workflow:

```text
docker run ubuntu
apt install ...
modifier ...
docker commit
```

Prefer a versioned Dockerfile.

## 40.4 Confusing image and backup

An image contains the software, not automatically production data.

## 40.5 Putting secrets in the image

Never copy `.env`, private keys, or passwords into an image.

## 40.6 Using `latest` as a versioning strategy

A mutable tag does not guarantee which content will be executed.

## 40.7 Forgetting signals

An application that does not properly handle `SIGTERM` may be abruptly terminated.

## 40.8 Using `--privileged` for everything

This is a major security bypass, not a generic fix.

## 40.9 Exposing a database unnecessarily

Bad:

```yaml
services:
  db:
    ports:
      - "5432:5432"
```

if only the backend needs to access it.

Leave the service on the internal Compose network only.

## 40.10 Believing `depends_on` makes the application resilient

Resilience always requires retry/backoff/reconnection in the application.

# 41. Docker vs Podman vs Kubernetes

## Docker

Very good for:

- builds;
- development;
- OCI images;
- single-host operation;
- Compose;
- wide ecosystem.

## Podman

Another OCI container engine, daemonless in many use cases and strongly oriented toward rootless.

Commands are similar but architectures are not identical.

## Kubernetes

Cluster orchestrator.

It does not replace the image format and should not be confused with Docker Engine.

Kubernetes uses CRI-compliant runtimes, most often containerd or CRI-O.

# 42. Swarm

Docker Swarm remains a Docker Engine feature for multi-node orchestration.

Initialization:

```bash
docker swarm init
```

Services:

```bash
docker service create ...
docker service ls
```

Swarm secrets:

```bash
printf '%s' 'secret' | docker secret create db_password -
```

Swarm can remain relevant for certain simple infrastructures, but the orchestrator should be chosen based on:

- team skills;
- HA requirements;
- ecosystem;
- cloud integration;
- acceptable complexity.

# 43. Production best practices

Image checklist:

- [ ] maintained base image;
- [ ] controlled version or digest;
- [ ] multi-stage build when relevant;
- [ ] no secrets in image;
- [ ] non-root user;
- [ ] locked dependencies;
- [ ] correct `.dockerignore`;
- [ ] minimal runtime surface;
- [ ] healthcheck when it provides real information;
- [ ] SBOM/provenance if the supply chain allows.

Runtime checklist:

- [ ] no `--privileged` without justification;
- [ ] minimal capabilities;
- [ ] strictly necessary volumes;
- [ ] sensitive bind mounts read-only;
- [ ] only necessary ports;
- [ ] resource limits;
- [ ] logging strategy;
- [ ] controlled restarts;
- [ ] tested backups;
- [ ] regular security updates.

Daemon/host checklist:

- [ ] kernel and Docker up to date;
- [ ] Docker socket access restricted;
- [ ] remote API not exposed without authentication/TLS;
- [ ] firewall understood and tested;
- [ ] disk monitored;
- [ ] rootless evaluated;
- [ ] AppArmor/SELinux/seccomp preserved when possible.

# 44. Lab 1 — Lifecycle

Objective: understand image immutability and container ephemeral nature.

1. Start:

```bash
docker run --name tp1 -it alpine sh
```

2. Inside the container:

```sh
echo test > /tmp/fichier
```

3. Exit.
4. Restart the same container:

```bash
docker start -ai tp1
```

5. Check that `/tmp/fichier` exists.
6. Delete the container and create a new container from the same image.
7. Explain why the file disappeared.

# 45. Lab 2 — Build an image

Create a small HTTP application.

Constraints:

- versioned Dockerfile;
- non-root user;
- `CMD` in exec form;
- documented port;
- `.dockerignore`;
- no dependencies installed at startup.

Build:

```bash
docker build -t tp-http:1 .
```

# 46. Lab 3 — Build cache

1. Build an application with dependencies.
2. Modify only a source file.
3. Observe the steps reused from cache.
4. Reorganize the Dockerfile to improve cache.
5. Compare with:

```bash
docker buildx build --progress=plain .
```

# 47. Lab 4 — Multi-stage

Create:

```text
build stage -> artefact compilé -> runtime stage
```

Compare:

```bash
docker image ls
```

and inspect the packages present in the runtime image.

# 48. Lab 5 — Volumes

Create two containers that read the same named volume.

Questions:

1. Can the containers be removed without losing the volume?
2. What does `docker volume rm` do?
3. What backup mechanism would be appropriate for the data?

# 49. Lab 6 — Networks

Create:

```text
frontend <-> api <-> db
```

with:

- `frontend` and `api` on `frontnet`;
- `api` and `db` on `backnet`;
- `db` absent from `frontnet`;
- no base ports published to the host.

Test DNS resolution by name.

# 50. Lab 7 — Compose

Transform the previous lab into `compose.yaml`.

Add:

- volume;
- healthcheck;
- conditional `depends_on`;
- internal network;
- `docker compose config` in validation.

# 51. Lab 8 — Hardening

Start from a working service and try to run it with:

```yaml
read_only: true
cap_drop:
  - ALL
security_opt:
  - no-new-privileges:true
```

Add only the rights that are actually necessary.

Document each exception.

# 52. Lab 9 — Rootless

On a compatible lab machine:

1. install/configure rootless Docker;
2. verify the daemon's UID;
3. run a container;
4. test volume and network;
5. note the differences observed compared to the rootful daemon.

# 53. Lab 10 — Multi-architecture

Build an image:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t <registry>/tp-multi:1 \
  --push .
```

Inspect:

```bash
docker buildx imagetools inspect <registry>/tp-multi:1
```

# 54. Lab 11 — SBOM and Vulnerabilities

On a lab image:

```bash
docker scout sbom --format list <image>
docker scout cves <image>
docker scout recommendations <image>
```

Questions:

- What is the base image?
- Which packages are vulnerable?
- Is there a newer base available?
- Is each CVE exploitable in our context?

# 55. Lab 12 — Supply chain

Build and push:

```bash
docker buildx build \
  --sbom=true \
  --provenance=mode=max \
  --tag <registry>/tp-attest:1 \
  --push .
```

Then verify the attestations using Docker/OCI tools available in the environment.

# 56. Lab 13 — Diagnostics

An instructor deliberately prepares an application with several errors:

- wrong port;
- application bound to loopback;
- non-writable volume;
- incorrect healthcheck;
- incorrect service DNS;
- OOM;
- main process terminating immediately.

Use:

```bash
docker ps -a
docker logs
docker inspect
docker stats
docker network inspect
docker volume inspect
docker system df
```

to establish a reproducible diagnosis.

# 57. Lab 14 — Final Project

Build a complete application with:

```text
reverse proxy
     |
API
     |
base de données
```

Constraints:

- multi-stage Dockerfiles if relevant;
- Compose Specification;
- frontend/backend network;
- non-publicly exposed base;
- persistent volume;
- secrets outside the image;
- healthchecks;
- non-root user;
- read-only filesystem for the API if possible;
- resource limits;
- logs on stdout/stderr;
- SBOM;
- provenance;
- backup/restore documentation;
- update procedure;
- rollback procedure.

Deliverables:

```text
Dockerfile(s)
compose.yaml
.dockerignore
README.md
document d'architecture
SBOM
procédure d'exploitation
```

# 58. Reference Commands

## Containers

```bash
docker run
docker create
docker start
docker stop
docker restart
docker kill
docker rm
docker ps
docker exec
docker logs
docker inspect
docker stats
docker top
docker cp
```

## Images

```bash
docker pull
docker push
docker image ls
docker image inspect
docker image history
docker image rm
docker tag
```

## Build

```bash
docker build
docker buildx build
docker buildx ls
docker buildx inspect
docker buildx create
docker buildx prune
docker buildx imagetools inspect
```

## Network

```bash
docker network ls
docker network create
docker network inspect
docker network connect
docker network disconnect
docker network rm
```

## Volumes

```bash
docker volume ls
docker volume create
docker volume inspect
docker volume rm
docker volume prune
```

## Compose

```bash
docker compose config
docker compose build
docker compose pull
docker compose up
docker compose down
docker compose ps
docker compose logs
docker compose exec
docker compose run
docker compose watch
docker compose --profile <profil> up
```

# 59. Docker Application Update Method

A good update does not consist of entering the container and running `apt upgrade`.

Workflow:

1. update the base image reference or dependencies;
2. rebuild;
3. run tests;
4. scan;
5. produce SBOM/provenance;
6. push under a new immutable tag;
7. deploy;
8. monitor healthcheck and metrics;
9. keep a rollback procedure.

For Compose:

```bash
docker compose pull
docker compose up -d
```

may suffice for services based on already built images, but you must understand the implications of data migration and application compatibility.

# 60. Key Takeaways

Docker should not be learned as a list of commands.

The essential mental model is:

```text
source
  |
Dockerfile
  |
Buildx
  |
BuildKit
  |
image OCI immuable
  |
registry
  |
conteneur
  |
namespaces + cgroups + LSM + seccomp
  |
volumes / réseaux / configuration / secrets
```

The most important points are:

1. **An image is an artifact; a container is an execution of that artifact**;
2. **A container shares the host kernel**;
3. **The writable layer of a container is not a persistence strategy**;
4. **Secrets should never be embedded in an image**;
5. **BuildKit is the modern default builder**;
6. **`docker compose` replaces the older `docker-compose`**;
7. **Compose is excellent for single-host setups, but it is not a full cluster orchestrator**;
8. **The Docker socket is privileged**;
9. **Rootless and least privilege reduce risk**;
10. **The supply chain must be verifiable with digests, SBOM, and provenance**;
11. **Data must be backed up independently of containers**;
12. **A deployment must be reproducible from code and configuration**.

# References

Official Docker documentation:

```text
https://docs.docker.com/
https://docs.docker.com/engine/
https://docs.docker.com/build/
https://docs.docker.com/compose/
https://docs.docker.com/engine/security/
https://docs.docker.com/engine/security/rootless/
https://docs.docker.com/storage/
https://docs.docker.com/network/
https://docs.docker.com/scout/
```

OCI standards:

```text
https://opencontainers.org/
https://github.com/opencontainers/image-spec
https://github.com/opencontainers/runtime-spec
https://github.com/opencontainers/distribution-spec
```

See also:

- [[Les namespaces Linux]]
- [[GNULinux]]
- [[Sécurité avancée sous Linux]]
- [[git]]
