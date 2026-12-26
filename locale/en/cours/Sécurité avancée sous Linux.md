---
schema_version: 1
uid: 01M02EX5C98Y63K637MP2MSM1F
titre: Advanced Security on Linux
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- securite
- administration-systeme
- gnu-linux
- cryptographie
resume: 'Advanced and practical course on securing a GNU/Linux system: threat modeling, permissions and capabilities, kernel and systemd hardening, SELinux/AppArmor/Landlock/seccomp, SSH and networking, LUKS2, logging and auditing, incident response, container security, supply chain, and AI applications.'
niveau: avance
prerequis:
- '[[GNULinux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-11
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5C98Q8MW7J6C4M5TM6J
empreinte_source: dede0b53c7e96fc50468a25ce4505b9a
---

> [!info] GNU/Linux Book
> This course is included in the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 22 — Sécurité avancée|22]].

> [!tip] Long version
> This course is also available as a 7-chapter book: [[Sécurité avancée sous Linux — Sommaire]]; its specific contributions are covered in [[Sécurité avancée sous Linux — Compléments 2026]].

# Advanced Security on Linux

> [!abstract] Objective
> This course does not aim to turn Linux into an "unbreakable" system. Instead, it teaches how to **reduce the attack surface**, **limit the impact of a compromise**, **detect abnormal behavior**, and **reliably restore a system**.

> [!important]
> Security is not a sequence of copied-and-pasted commands. Every measure must be chosen based on a **threat model**, tested on a test machine, and documented. A poorly understood hardening option can render a service unavailable without actually improving its security.

# Course Outline

The course follows a deliberately practical progression: we start by understanding **what protects what**, then harden the host, add confinement mechanisms, secure access and network, and only afterward address detection, containers, supply chain, and incident response.

1. **Foundations** — identities, permissions, least privilege, `sudo`, capabilities.
2. **Host Hardening** — minimal installation, updates, boot, kernel, systemd services.
3. **Access Control and Sandboxing** — SELinux, AppArmor, seccomp, and Landlock.
4. **Authentication and Network** — SSH, certificates, FIDO2, nftables, WireGuard, segmentation.
5. **Data Protection** — LUKS2, fscrypt, TPM2, and key lifecycle.
6. **Observability and Response** — journald, audit, integrity, IDS/IPS, and investigation.
7. **Containers and Supply Chain** — rootless, capabilities, images, SBOM, provenance, and secrets.
8. **AI and Agents** — risks of models, prompt injection, RAG, and least privilege.
9. **Methodology** — audit, baseline, progressive hardening, backups, and practical project.

> [!warning]
> Security commands must be tested in a lab environment or with a rollback procedure. A hardening that breaks a service or prevents administration is not a good hardening.

# Introduction — Reason Before Hardening

## 0.1. Security is a Property of the Entire System

A Linux system can use a current kernel, robust encryption, and a strict firewall while still being vulnerable if:

- an unnecessary service listens on the Internet;
- an administrator account uses a reused password;
- a compromised web application has write access to all data;
- backups are never tested;
- logs disappear with the compromised machine;
- a private key is copied into a Git repository;
- a container runs with privileges unnecessarily;
- security updates are not applied.

Security must therefore be thought of as an **architecture**.

## 0.2. The Threat Model

Before choosing a measure, we describe what we want to protect.

Questions to ask:

1. **What assets to protect?**
   - personal data;
   - trade secrets;
   - private keys;
   - service availability;
   - software integrity;
   - administrative capability.
2. **Against which adversaries?**
   - user error;
   - compromised software;
   - remote attacker;
   - non-privileged local user;
   - malicious administrator;
   - physical theft of the machine.
3. **What trust boundaries?**
   - Internet / internal network;
   - host / container;
   - user / root;
   - application / database;
   - admin workstation / server.
4. **What level of impact is acceptable?**
5. **How to detect and recover?**

> [!example]
> Encrypting a disk with LUKS primarily protects data **at rest**, such as after a powered-off disk is stolen. Once the system is booted and the volume unlocked, LUKS does not protect files against a compromised process with the necessary permissions.

## 0.3. CIA + Traceability

Three classic properties:

- **Confidentiality**: Only authorized entities can read the data.
- **Integrity**: Unauthorized modifications are prevented or detectable.
- **Availability**: The service remains usable under expected conditions.

Often added:

- **Authenticity**: Verifying the identity of an entity or the origin of an object;
- **Traceability**: The ability to attribute and reconstruct actions;
- **Resilience**: Continuing or quickly returning to a healthy state.

## 0.4. Defense in Depth

Avoid relying on a single barrier.

Example for a web server:

```text
Internet
   |
pare-feu / filtrage
   |
reverse proxy TLS
   |
service systemd sandboxé
   |
application non-root
   |
AppArmor / SELinux
   |
permissions + ACL
   |
base de données séparée
   |
sauvegardes immuables / hors ligne
```

A vulnerability in one layer should not automatically grant access to all other layers.

## 0.5. The Four Verbs of the Course

1. **Prevent**: Reduce the likelihood of compromise.
2. **Limit**: Reduce the impact if a compromise occurs.
3. **Detect**: Identify anomalies quickly.
4. **Recover**: Restore to a known and reliable state.

---

# 1. Understanding the Basics of Linux Security

## 1.1. Linux Security Structure and Architecture

The structure and architecture of Linux security are designed to provide robust protection at all levels of the system. This design relies on a series of integrated mechanisms and strategies that work together to prevent, detect, and respond to threats and vulnerabilities. Here are the key components of the security structure and architecture under Linux:

### 1.1.1. Linux Kernel and Security Modules

The core of security under Linux resides in its kernel, which manages access to hardware and software resources and isolates processes from one another to prevent malicious interference. The Linux kernel includes security modules such as SELinux (Security-Enhanced Linux), AppArmor, and the Tomoyo security subsystem, which provide mandatory access control (MAC) beyond the traditional discretionary access control (DAC) model based on permissions.

### 1.1.2. User and Permission Management

Linux adopts a multi-user model, where each user has a unique identifier (UID) and belongs to one or more groups (GID). This structure allows for clear separation of privileges and access, with permissions defined for reading, writing, and executing files and directories. This limits access to critical resources and system features to only authorized users and groups.

### 1.1.3. File System and Security

The Linux file system is structured hierarchically, with mount points and partitions that can be individually secured. Features such as extended attributes allow specific security policies to be applied, such as access control lists (ACLs) for more granular access control than standard permissions.

### 1.1.4. PAM (Pluggable Authentication Modules)

Linux uses PAM, a flexible mechanism for user authentication, which offers a centralized configuration method for application authentication. PAM allows defining security policies for authentication, account management, sessions, and passwords, supporting a variety of authentication schemes, including two-factor authentication and integration with external authentication systems.

### 1.1.5. Network Security

Linux integrates a sophisticated networking stack that supports packet filtering rules, firewalls, and virtual private network (VPN) features. Tools such as iptables, nftables, and Firewalld allow administrators to configure network security policies to control incoming and outgoing traffic, thereby protecting the system from unauthorized access and network attacks.

### 1.1.6. Cryptography Mechanisms

The Linux kernel and user space integrate cryptographic libraries and tools to secure data in transit and at rest. Features like dm-crypt provide volume encryption, while tools such as OpenSSL and GnuPG enable encryption of network communications and files.

In summary, the structure and architecture of Linux security are based on a multi-layered and modular approach, allowing for customization and adaptation to various environments and security requirements. This flexibility, combined with an active community and continuous evolution, makes Linux a powerful and secure operating system for critical applications.

## 1.2. Principle of Least Privilege and Separation of Duties

The principles of least privilege and separation of duties are fundamental in securing Linux systems. These principles aim to minimize security risks by limiting access to resources and the capabilities of actions within the system to the strict minimum necessary for each user or process. By applying these principles, the potential impact of security vulnerabilities is reduced, and the system's resilience against attacks is increased.

### 1.2.1 Principle of Least Privilege

The principle of least privilege states that a user, application, or service should only have the necessary rights to perform its tasks, nothing more. This means that each process runs with the minimal set of privileges required for its function, thereby reducing the attack surface available to malicious actors.

**Practical Application in Linux:**

- **Non-privileged users for routine tasks:** Users should operate with non-privileged accounts for daily tasks and only resort to administrative accounts for operations requiring high privileges.
- **Minimal permissions on files and services:** Assign strict permissions on files, directories, and services to ensure only authorized personnel can access them.
- **Use of sudo:** Sudo allows authorized users to execute certain commands as another user (typically the superuser), according to precise rules defined in the `/etc/sudoers` file, helping to limit the use of high privileges.

### 1.2.2 Separation of Duties

Separation of duties is a complementary concept that involves dividing responsibilities among multiple entities (people, groups, services, etc.) to prevent any single entity from having complete control over a system or process. This principle helps prevent power abuses and frauds, while also facilitating the detection of errors or malicious activities.

**Practical application on Linux**

- **Distinct roles and groups:** Configure groups with specific permissions and assign users based on their role within the organization, ensuring that administrative, development, and operational tasks are clearly separated.
- **Services with dedicated users:** Run services using dedicated user accounts that have only the necessary privileges to execute the service. This limits potential damage in case of service compromise.
- **Audit and logs:** Implement audit and logging procedures that record user and service actions. This facilitates tracking activities and detecting inappropriate or malicious behavior.

By integrating the principles of least privilege and separation of duties into Linux system security management, organizations can build safer and more resilient computing environments where the risks of compromise and their potential impacts are significantly reduced.

## 1.3. User and Group Management

User and group management is a fundamental component of security under Linux, enabling control over resource access and limiting possible actions on the system based on each user's roles and responsibilities. This section explores how Linux manages these concepts and offers recommended practices for maintaining a secure system.

### 1.3.1 Users in Linux

Each user in Linux is identified by a unique username and a numeric identifier (UID). The system uses these identifiers to apply security policies, such as file permissions and program execution. There are two main types of users:

- **The root user:** The administrator user with full privileges on the system. It has the power to modify any configuration and access all commands and files.
- **Non-privileged users:** Accounts used for specific tasks without requiring full system access. These accounts are limited in their capabilities to enhance security.

### 1.3.2 Groups in Linux

Groups are collections of users sharing common access rights to certain files and directories. Each user belongs to a primary group and can belong to multiple secondary groups. Groups are used to simplify permission management by assigning rights to multiple users simultaneously.

### 1.3.3 Recommended Practices

1. **Minimal use of the root account:** Avoid using the root account for daily tasks. Use `sudo` to run commands requiring elevated privileges.

2. **Creation of specific accounts for tasks:** For each service or task requiring privileges, create a specific user account that has only the necessary rights for that task. This limits risks in case of account compromise.

3. **Strict management of group members:** Ensure users are only members of groups necessary for their tasks. Limit membership in sensitive groups such as `wheel` or `sudo`, which grant high-level access rights.

4. **Password security:** Use strong and unique passwords for all accounts and consider using a password manager. Prefer long and unique passwords, ideally managed by a password manager, and multi-factor authentication for sensitive accounts. Regular mandatory password expiration is not a protection in itself: it should be enforced only when a compromise is suspected or when a regulatory policy requires it.

5. **Two-Factor Authentication (2FA) usage:** Enhance security by requiring a second form of authentication in addition to a password to access critical accounts.

6. **Regular account audits and reviews:** Periodically examine user accounts and their group memberships to ensure they still align with current needs and security policies.

7. **Account expiration configuration:** Set expiration dates for temporary accounts or those associated with departing employees to ensure they do not remain active indefinitely.

## 1.4. File Permissions and Access Rights

Managing file permissions and access rights is a cornerstone of security under Linux. This system allows defining who can read, write, or execute files and directories, providing granular control over data and system resource access. Understanding and correctly applying these permissions is crucial for maintaining the integrity, confidentiality, and availability of Linux systems.

### 1.4.1 Permission Types

Under Linux, each file and directory is associated with a set of permissions divided into three categories:

- **Read (r):** Allows viewing the contents of a file or listing files and subdirectories within a directory.
- **Write (w):** Permits modifying or deleting a file. For a directory, this permission allows creating, modifying, or deleting files and subdirectories.
- **Execute (x):** Permits executing a file as a program. For a directory, it allows accessing its contents and traversing it (necessary to access directories further down the hierarchy).

### 1.4.2 Permission Management

Permissions are defined for three user types:

- **Owner:** The user who owns the file or directory.
- **Group:** The group to which the file belongs. All members of this group inherit the permissions granted to the group.
- **Others:** All other users on the system.

Permissions are often displayed as a string of characters, such as `-rwxr-xr--`, or in octal notation, like `755`. Each character or digit represents a different permission for the owner, group, and others, respectively.

### 1.4.3 Modifying Permissions

The `chmod` (change mode) command is used to modify the permissions of a file or directory. It can be used with symbolic notation (r, w, x) or octal notation. For example, `chmod 755 file` grants the owner all permissions, while the group and others are granted only read and execute permissions.

### 1.4.4 Changing Owner and Group

The `chown` and `chgrp` commands allow changing the owner and group of a file or directory, respectively. This is often necessary during application deployment or when restructuring user access.

### 1.4.5 Recommended Practices

- **Principle of least privilege:** Assign the most restrictive permissions possible that still allow necessary tasks to be performed.
- **Regular permission checks:** Periodically review permissions on sensitive files and directories to ensure they are not overly permissive.
- **Using groups to manage permissions:** Utilize groups to efficiently manage access permissions for multiple users, reducing the need to modify permissions on an individual basis.
- **Securing sensitive directories:** Apply special protection to directories containing sensitive information by strictly limiting access permissions.

## 1.5. Using sudo for Privilege Management

The `sudo` (substitute user and do) tool is essential for privilege management on Linux systems, allowing authorized users to run commands with the privileges of another user, typically the superuser (root), according to rules defined in the configuration file `/etc/sudoers`. This tool is central to implementing the principle of least privilege, minimizing the use of high-privilege accounts while still enabling tasks that require such privileges.

### 1.5.1. Advantages of sudo

- **Enhanced security:** Limits root access by granting it only for specific commands, thereby reducing the risk of errors or malicious exploitation.
- **Traceability:** Every command executed with `sudo` is logged, enabling precise auditing of actions performed with elevated privileges.
- **Flexibility:** Allows granular privilege configuration, permitting different users to run certain commands as root or as another user without sharing the root password.

### 1.5.2. Configuring sudo

The configuration of `sudo` is done in the `/etc/sudoers` file, which should always be edited using the `visudo` command to avoid syntax errors. This file defines who can run what, on which machines, and as which user. It is possible to specify user groups (prefixed with a `%`) and aliases to simplify permission management.

### 1.5.3. Main Directives in sudoers

- **User specifications:** Determines who can run what. The general syntax is `user host = (run-as) command`.
- **Runas specification:** Specifies under which identity the user can run commands.
- **Cmnd alias:** Allows creating aliases for a set of commands, simplifying permission management for similar or complex commands.

### 1.5.4. Responsible Use of sudo

- **Do not run graphical interfaces with sudo:** Launching a full graphical interface with `sudo` can create security risks by exposing the system to unintended or malicious modifications.
- **Use sudo for specific commands only:** Limit the use of `sudo` to necessary commands, reducing the system's exposure to potential errors or abuse.
- **Configure timeouts:** `sudo` can be configured to forget privileges after a defined period, forcing the user to re-authenticate to continue using elevated privileges.

### 1.5.5. Best Practices

- **Use `sudo` instead of logging in as root:** This ensures that privileged commands are logged and auditable.
- **Minimize permissions in the sudoers file:** Grant only the necessary permissions for required tasks, following the principle of least privilege.
- **Train users:** Ensure users understand how to responsibly use `sudo` and are aware of the risks associated with running commands with elevated privileges.

## 1.6. Linux capabilities

Historically, a process was either root or non-root. Capabilities break down part of root's privileges.

View capabilities of a process:

```bash
grep '^Cap' /proc/$$/status
```

View capabilities of a file:

```bash
getcap -r /usr/bin /usr/sbin 2>/dev/null
```

Classic example: allowing a program to listen on a privileged port without granting all root privileges:

```bash
sudo setcap 'cap_net_bind_service=+ep' /usr/local/bin/monserveur
```

Verification:

```bash
getcap /usr/local/bin/monserveur
```

> [!important]
> A capability remains a privilege. Only grant those that are truly necessary, and prefer, when possible, systemd mechanisms (`AmbientCapabilities=`, `CapabilityBoundingSet=`) that document the policy with the service.

---

# 2. Securing the System Environment
## 2.1. Secure Installation and Maintenance

Secure installation and maintenance of a Linux system are fundamental steps to ensure robustness and resilience against security threats. This approach begins at the initial system deployment and continues throughout its lifecycle. Applying secure installation and maintenance practices is crucial to prevent vulnerabilities and protect data and services from exploits and intrusions.

### 2.1.1. Secure Installation

- **Distribution Selection:** Choose a distribution with a strong security track record and active support. Some distributions are specifically designed with security in mind, such as Debian, RHEL, Rocky Linux, AlmaLinux, or Fedora.

- **Minimal Installation:** Install only the packages necessary for the intended use of the system. The fewer components installed, the smaller the attack surface for potential exploiters.

- **Secure Partitioning:** Use a partitioning scheme that considers security, such as separating `/home`, `/tmp`, and `/var` into distinct partitions to limit damage in case of exploitation. Consider encrypting sensitive partitions, particularly `/home`, to protect user data.

- **Secure Network Configuration:** Disable unnecessary network services and secure those that must be active. Apply strict firewall rules from the outset.

### 2.1.2. **Secure Maintenance**

- **Regular Updates:** Apply security updates regularly for the operating system and all installed software. Where possible, configure automatic updates to ensure the system remains protected against recently discovered vulnerabilities.

- **Access Rights Management:** Periodically review access rights to files and directories to ensure they follow the principle of least privilege. Use tools like `find` to identify files with potentially dangerous permissions.

- **Configuration Change Tracking:** Use configuration management tools such as Ansible, Chef, or Puppet to automate and track changes made to system configurations. This helps maintain security consistency across the environment.

- **Use of Security Software:** Install and configure additional security tools, such as intrusion detection systems (IDS), vulnerability scanners, and security audit tools, to monitor and regularly assess the system's security.

- **Security Audits:** Conduct regular security audits to identify and address vulnerabilities. This may include vulnerability assessments, penetration testing, and reviewing security policies.

- **Training and Awareness:** Ensure users and administrators are trained in security best practices and aware of current threats. Security awareness is essential to prevent human errors that could compromise system security.

Secure installation and maintenance are ongoing processes that require constant attention and adaptation to new threats and vulnerabilities. By adopting a proactive approach and following best practices, it is possible to create and maintain a secure and resilient Linux environment.

## 2.2. Package and Security Update Management
### 2.2. Package and Security Update Management

The management of packages and security updates is a crucial aspect of maintaining a secure Linux system. Security updates fix vulnerabilities in the operating system and applications, thereby reducing the risk of exploits and attacks. Effective package and update management ensures that the system remains up to date with the latest security protections.

#### **Update Strategies**

- **Automatic Updates:** Configuring the system to automatically apply security updates can help ensure that fixes are applied as soon as they become available. This is particularly important for critical systems where delays in applying an update can expose the system to significant risks.

- **Update Scheduling:** For environments where automatic updates are not desirable, establish a regular update schedule and adhere to it. This includes reviewing security bulletins and applying updates within an appropriate timeframe.

- **Testing Updates:** Before deploying updates on production systems, test them in a development or testing environment to ensure they do not cause compatibility or functionality issues.

#### **Package Management**

- **Use Official Repositories:** Download packages and updates only from official repositories or trusted sources to avoid malicious software. Avoid using unofficial repositories or packages downloaded from unknown sources.

- **Integrity and Authenticity Verification:** Ensure that signature verification mechanisms are in place to confirm the integrity and authenticity of downloaded packages. This helps prevent the installation of modified or malicious software.

- **Minimize Installed Software:** Maintain a policy of minimal software installation by only installing packages necessary for required functions. This reduces the system's potential attack surface.

#### **Tools and Commands**

- **apt / apt-get (Debian, Ubuntu):** Tools for managing packages and updates on Debian-based systems. Use `apt-get update` to refresh the package list and `apt-get upgrade` to update installed packages.

- **dnf (Fedora, RHEL, Rocky Linux, AlmaLinux):** Tools for RPM-based systems. Use `dnf upgrade` to apply available updates.

- **zypper (openSUSE):** Package management tool for openSUSE. Use `zypper refresh` to update the package list and `zypper update` to update packages.

#### Best Practices

- **Security Bulletin Monitoring:** Stay informed about the latest security bulletins for the software in use. Linux distributions and software developers regularly publish information on vulnerabilities and security updates.

- **Training and Awareness:** Educate users and administrators on best practices for managing updates and packages, including the importance of keeping the system up to date.

Proactive management of packages and security updates is fundamental to protecting a Linux system against existing and emerging threats. By adopting a structured approach and following best practices, administrators can ensure their system is secure, stable, and up to date.

## 2.3. Securing the Bootloader and Kernel

Securing the bootloader and kernel is critical to ensuring the integrity and overall security of a Linux system. The bootloader, which loads the operating system during computer startup, and the kernel, which is the core of the operating system, must be protected against unauthorized modifications and exploits. Here's how to enhance security at these critical levels.

### 2.3.1. Bootloader Security

The bootloader, such as GRUB (GRand Unified Bootloader), is often the first target for attackers because it runs before the operating system and has the potential to bypass the system's security measures. To secure it:

- **Bootloader password:** Setting a password for the bootloader prevents unauthorized users from modifying boot parameters or accessing recovery modes that could be used to compromise the system. In GRUB, this can be achieved by adding a hashed password to the configuration file `/etc/grub.d/40_custom` and running `update-grub`.

- **Use of Secure Boot:** Secure Boot is a UEFI security feature that ensures only digitally signed software can be executed at startup. This prevents malicious software from executing at the bootloader level.

### 2.3.2. Kernel Security

The kernel, as the core of the operating system, must also be secured to prevent exploits that could compromise the entire system.

- **Regular updates:** Apply kernel updates as soon as they become available. Kernel updates often fix critical vulnerabilities that, if exploited, could allow an attacker to take control of the system.

- **Kernel security parameters:** Use features like SELinux, AppArmor, or seccomp to limit the actions processes can perform, thereby reducing the attack surface. Properly configuring these tools can prevent many types of exploits.

- **Disabling unnecessary kernel modules:** Limit the kernel modules loaded at startup to those strictly necessary for system operation. This reduces the potential attack surface. The list of loaded modules can be viewed with `lsmod`, and their loading can be disabled by modifying `/etc/modprobe.d/`.

- **Kernel Hardening:** Hardening patches, such as those provided by the Grsecurity project, offer additional security measures for the kernel. Although Grsecurity is no longer publicly available for the latest kernel versions, exploring alternatives or similar practices can enhance security.

- **Use of intrusion detection systems:** Tools like AIDE (Advanced Intrusion Detection Environment) or Samhain can be used to monitor the integrity of the file system, including kernel files, and alert administrators to suspicious modifications.

## 2.4. System Service Configuration and Security
### 2.4. System Service Configuration and Security

System services, which provide various functionalities and enable the operating system to communicate with the network, applications, and users, are essential for the operation of a Linux system. However, each active service increases the potential attack surface, making proper configuration and security of these services critical to maintaining the system's overall security.

#### **Service Identification and Management**

- **Active Service Inventory:** Begin by identifying all services currently running on the system using commands such as `systemctl list-units --type=service --state=running` on systems using `systemd`, or `service --status-all` on other systems. This inventory allows for analyzing which services are necessary and which can be disabled.

- **Disabling Unnecessary Services:** For each identified non-essential service, disable it to prevent automatic startup. This can be achieved with `systemctl disable service_name` on `systemd` systems. Reducing the number of running services minimizes available attack vectors.

#### **Securing Necessary Services**

- **Configuration Based on Least Privilege Principle:** Configure services to run with the minimum necessary privileges. For example, avoid running services as root when unnecessary and consider using `Capabilities` to grant only the specific rights required by the service.

- **Updates and Patching:** Ensure all running services and applications are up to date with the latest security patches. Vulnerabilities in third-party software can be exploited by attackers to compromise the system.

- **Securing Configurations:** Follow security guides and benchmarks for each service, such as those provided by the Center for Internet Security (CIS). This includes modifying default configurations, hardening communication protocols, and limiting network access to the strict minimum.

- **Firewall and Filtering Rules:** Configure firewalls to restrict access to services, allowing only necessary network traffic and blocking the rest. Tools like `iptables`, `nftables`, or `firewalld` can be used to manage these rules.

- **Monitoring and Logs:** Enable logging for all critical services and set up monitoring systems to alert on suspicious activity. Regular analysis of logs can help detect intrusion attempts or misconfigurations.

#### **Isolation and Access Control**

- **Service Isolation:** Use isolation technologies such as Docker containers or virtual machines to run services in isolated environments. This limits potential damage in case of a service compromise.

- **Network Access Control:** Restrict access to services based on IP address, domain, or other authentication criteria to reduce the risk of unauthorized access.

- **Authentication and Encryption:** For services requiring authentication, use robust mechanisms and consider encrypting communications, especially for sensitive information transmitted over unsecured networks.

Configuring and securing system services are ongoing tasks requiring constant vigilance and regular adjustments to address new threats and security best practices. By applying these principles, system administrators can significantly reduce the security risks associated with system services on Linux servers.

## 2.5. System Audit and Monitoring with syslog and journalctl

Audit and monitoring are essential components of Linux system security, enabling the detection, recording, and analysis of system activities to identify abnormal or malicious behavior. `syslog` and `journalctl` (part of `systemd`) are two powerful tools used for log management under Linux, each offering unique features for system audit and monitoring.

### 2.5.1. Syslog: The Traditional Logging System

- **Overview:** `syslog` is a standard for message logging, providing a centralized architecture for collecting and storing system and application messages. It allows routing messages to different log files, consoles, or even remote log servers based on their priority and source.

- **Configuration:** The main configuration file for `syslog` (`/etc/syslog.conf` or `/etc/rsyslog.conf` for rsyslog, an implementation of `syslog`) defines rules for log management. Administrators can configure log destinations based on facility (such as `auth`, `cron`, `daemon`, etc.) and priority level (such as `info`, `warning`, `error`).

- **Log Security and Rotation:** It is crucial to secure access to log files to prevent unauthorized modifications or deletions. Log rotation, managed by tools like `logrotate`, helps control log file sizes by periodically archiving and compressing them.

### 2.5.2. journalctl: The systemd Journal

- **Overview:** With the adoption of `systemd` as the init system for many Linux distributions, `journalctl` has become a central tool for accessing system logs. The `systemd` journal collects not only syslog messages but also kernel, init daemon, and application logs, providing an integrated view of all system events.

- **Advantages:** `journalctl` offers advanced features such as displaying logs from a specific point in time, filtering by priority, `systemd` unit, or even process. Logs are stored in a binary and indexed format, enabling fast and efficient searches.

- **Usage:** To view logs, `journalctl` can be used without parameters to display all system logs, or with options like `-u nom_service.service` for logs of a specific service, `--since` and `--until` for a specific time period, or `-p err` to filter by priority.

### 2.5.3. Best Practices for Audit and Monitoring

- **Regular Analysis:** Regularly review logs to detect suspicious or unauthorized activities. Automated log analysis tools can help identify trends and anomalies.

- **Log Security:** Ensure the integrity and confidentiality of logs by storing them in secure locations, using encryption when necessary, especially for logs containing sensitive data.

- **Real-Time Alerts:** Configure alerts based on critical events or attack indicators for rapid response to security incidents.

- **Integration with SIEM Tools:** For a more comprehensive view and deeper analysis, integrate system logs with Security Information and Event Management (SIEM) solutions that can correlate log data across different systems and applications.

By effectively using `syslog` and `journalctl` for audit and monitoring, administrators can enhance the security posture of their Linux systems, quickly identifying and responding to security incidents while maintaining a valuable record of system events for future analysis.

## 2.6. Hardening a systemd Service

systemd offers numerous sandboxing mechanisms.

Create an override:

```bash
sudo systemctl edit monservice.service
```

Educational example:

```ini
[Service]
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
RestrictRealtime=yes
SystemCallArchitectures=native
CapabilityBoundingSet=
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart monservice.service
```

Analyze the exposure:

```bash
systemd-analyze security monservice.service
```

> [!important]
> `systemd-analyze security` primarily evaluates systemd's sandboxing mechanisms. A good score does not prove that the application itself is secure.

## 2.7. `NoNewPrivileges`

`NoNewPrivileges=yes` ensures that a process and its descendants cannot acquire new privileges through certain transitions such as SUID/SGID or file capabilities.

This is an excellent foundation for services that have no reason to elevate their privileges afterward.

## 2.8. Protecting a Service's Filesystem

Useful systemd options:

```ini
ProtectSystem=strict
ProtectHome=read-only
ReadWritePaths=/var/lib/monservice
StateDirectory=monservice
CacheDirectory=monservice
LogsDirectory=monservice
```

The idea is to make the system **read-only by default**, then explicitly open the necessary directories.

## 2.9. Reducing System Calls

systemd can limit system call families:

```ini
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```

Test carefully: the filter must match the actual behavior of the program.

## 2.10. Limiting Resources

A compromised service might also try to exhaust resources.

Examples:

```ini
MemoryMax=1G
TasksMax=256
LimitNOFILE=4096
```

Resource limits improve resilience but do not replace security controls.

---

# 3. Advanced Access Control
## 3.1. Introduction to SELinux and AppArmor
### 3.1. Introduction to SELinux and AppArmor

SELinux (Security-Enhanced Linux) and AppArmor are two of the main Mandatory Access Control (MAC) systems used in Linux environments to enhance security by restricting the capabilities of applications and processes according to defined security policies. Although serving similar goals, SELinux and AppArmor adopt slightly different approaches for implementing MAC, each with its own advantages and characteristics.

### 3.1.2. **SELinux**

SELinux was developed by the U.S. National Security Agency (NSA) and integrated into the Linux kernel to provide a robust policy-based access control mechanism. It works by assigning security labels, or contexts, to users, processes, files, and other system objects, and defining policies that dictate possible interactions between these labels. SELinux is designed to be extremely flexible and configurable, allowing fine-grained control in defining security policies.

- **Operating modes:** SELinux can operate in three modes: Enforcing, Permissive, and Disabled. In Enforcing mode, security policies are applied and violations are blocked and logged. In Permissive mode, violations are logged but not blocked, allowing for debugging and configuration. In Disabled mode, SELinux is turned off.

- **Policies:** SELinux uses complex policies that can be tailored to the specific security needs of a system. The most commonly used policies are the targeted policy, which protects sensitive services without restricting the entire system, and the MLS (Multi-Level Security) policy, which provides access control based on classification levels.

### 3.1.2 AppArmor

AppArmor is another Mandatory Access Control system, often used in Linux distributions like Ubuntu. Unlike SELinux, which relies on security labels, AppArmor uses profiles for applications, defining which files they can access and what operations they can perform. AppArmor is known for its ease of configuration and use, making advanced access control more accessible to less experienced system administrators.

- **Profiles:** AppArmor profiles are written in a relatively simple language and can operate in Enforce or Complain mode. In Enforce mode, unauthorized actions are blocked, while in Complain mode, they are only logged to facilitate profile development and debugging.

- **Usage:** AppArmor is particularly appreciated for its straightforward approach, with specific profiles for each application that can be individually enabled, disabled, or modified without requiring in-depth knowledge of the underlying access control system.

### History and Evolution
### How Does AppArmor Differ from Other Linux Security Systems (SELinux, etc.)?
### Fundamental Concepts of AppArmor

#### Security Policies and Profiles

#### Enforcement Modes: Enforcing, Complain, and Disable

#### Profile Structure

### Installing and Configuring AppArmor
#### Installing AppArmor and Associated Utilities

### apt Commands for Installation

### Activating and Deactivating AppArmor
#### Updating AppArmor Policies

### Managing AppArmor Profiles
- **Location and Structure of AppArmor Profiles**
    - /etc/apparmor.d/
- **Creating and Editing Profiles**
    - Using `aa-genprof` and `aa-autodep`
    - Manual profile writing
- **Enabling and Disabling Profiles**
    - Using `aa-enforce`, `aa-complain`, and `aa-disable`
- **Managing Profile Modes**
    - Understanding AppArmor logs to adjust policies

### Advanced Usage of AppArmor
- **Creating Custom Security Policies**
    - Best practices for writing secure profiles
    - Configuration examples for specific applications (web servers, databases)
- **Troubleshooting and Auditing**
    - Using `aa-logprof` and `aa-notify`
    - Interpreting logs to resolve policy violations
- **Integrating AppArmor with Other Security Tools**
    - Complementarity with firewalls, SELinux, etc.

### Additional Resources and Hands-On Exercises
- **Online Resources**: Official documentation, forums, specialized articles

### 3.1.3. Conclusion

SELinux and AppArmor represent two powerful approaches to enhancing Linux system security by applying mandatory access control policies. The choice between SELinux and AppArmor often depends on the Linux distribution used, specific security requirements, and personal preference regarding configuration and management complexity. By understanding the capabilities and use cases of each, administrators can better protect their systems against unauthorized access and modifications.
## 3.2. Security Policy and Mandatory Access Control (MAC) Concepts

Mandatory Access Control (MAC) is a security paradigm that differs significantly from traditional permission-based approaches. Unlike Discretionary Access Control (DAC), where users have the freedom to control access to their own resources, MAC imposes centralized security policies that govern access permissions for all users and processes, regardless of individual preferences. This section explores the fundamental concepts of security policies and MAC, and their importance in strengthening the security posture of a Linux system.

## 3.2.1 Security Policies

A security policy is a set of rules defining how information and system resources should be protected. These policies cover various aspects of security, including, but not limited to, who can access which data, how data should be protected during transfer and at rest, and how access attempts are logged and handled. In the context of MAC, security policies specify mandatory rules that apply uniformly to all elements of the system, ensuring consistent and secure access management.

### 3.3.2. Mandatory Access Control (MAC)

The MAC is characterized by several key principles:

- **Centralized Policies:** MAC policies are defined and managed in a centralized manner, often by security administrators, ensuring that access controls are uniformly applied across the system.

- **Separation of Privileges:** MAC enforces a strict separation of privileges by limiting users and applications to access only the resources necessary for their functions.

- **Integrity Constraints:** Some MAC policies, such as those based on the Biba or Clark-Wilson models, emphasize maintaining data integrity by strictly controlling who can modify information.

- **Role- and Responsibility-Based Controls:** MAC can implement Role-Based Access Control (RBAC, Role-Based Access Control) or Attribute-Based Access Control (ABAC, Attribute-Based Access Control) to define permissions based on professional roles or specific attributes.

### 3.3.3. Implementing MAC with SELinux and AppArmor

- **SELinux:** Uses complex security policies that associate security labels with users, processes, and objects (files, sockets, etc.), enabling fine-grained access control based on these labels. SELinux policies can be configured to apply different levels of control, from restricting actions of a specific service to implementing multi-level security policies for protecting classified data.

- **AppArmor:** Implements MAC by using profiles for each program, specifying which files the program can access and what operations it can perform. AppArmor profiles are relatively simple to create and manage, making MAC security policies more accessible.

### 3.3.4. Conclusion

The concepts of security policy and Mandatory Access Control are fundamental to building a secure Linux system. By enforcing centralized and rigorous security policies through MAC, organizations can better protect their resources against unauthorized access and breaches, while maintaining a balance between security and functionality. Systems like SELinux and AppArmor provide powerful tools for implementing these policies, allowing administrators to leverage the benefits of MAC while managing the inherent complexity of these systems.
## 3.3. Configuring and Administering SELinux/AppArmor

Effective configuration and administration of SELinux and AppArmor are essential for securing Linux systems by applying Mandatory Access Control (MAC) policies. These tools allow for fine-tuning security by precisely defining how applications and services interact with the system and with each other. Here is how to administer and configure SELinux and AppArmor to enhance the security of your system.

### 3.3.1. SELinux

- **Operating Modes:** SELinux operates in three modes: Enforcing, Permissive, and Disabled. The Enforcing mode applies security policies and blocks unauthorized actions, the Permissive mode logs violations without blocking them (useful for debugging), and the Disabled mode turns off SELinux. Switch modes using `setenforce Enforcing` or `setenforce Permissive`, and check the current mode with `getenforce`.

- **Policy Management:** SELinux policies define access control rules. Use commands like `semanage`, `semodule`, and `sepolgen` to manage policies, modules, and custom rules. To install or remove policy modules, use `semodule -i module.pp` or `semodule -r module`.

- **File Labeling:** Correctly labeling files and resources is crucial for SELinux. Use `chcon` to temporarily change the security contexts of files or `restorecon` to apply the default context based on current policies. For permanent changes, use `semanage fcontext`.

- **Analysis and Troubleshooting Tools:** Tools like `ausearch` and `audit2why` can help analyze SELinux audit logs to understand policy violations. `setroubleshoot-server` provides detailed explanations and suggestions for resolving SELinux security issues.

### 3.3.2. AppArmor

- **Enabling and Disabling Profiles:** AppArmor uses profiles to define application permissions. Use `aa-enforce` to place a profile in Enforce mode and `aa-complain` to place it in Complain mode. Check a profile's status with `aa-status`.

- **Creating and Modifying Profiles:** AppArmor profiles are stored in `/etc/apparmor.d/`. To create or modify a profile, edit the corresponding file in this directory. Use `aa-genprof` and `aa-autodep` to automatically generate basic profiles for applications.

- **Profile Management:** Load, unload, or reload modified profiles with `apparmor_parser`. For example, `apparmor_parser -r /etc/apparmor.d/profile.name` reloads a modified profile.

- **Logging and Troubleshooting:** AppArmor profile violations are logged in syslog. Use standard log visualization tools to examine these entries and diagnose permission issues.

### 3.3.3. **Best Practices**

- **Regular Auditing:** Perform regular security audits to ensure SELinux and AppArmor policies are correctly applied and not unnecessarily blocking application functionality.

- **Training and Documentation:** The complexity of SELinux and AppArmor can present challenges. Invest in administrator training and maintain up-to-date documentation on policies and configurations specific to your environment.

- **Community and Support:** Leverage online resources, including official documentation, forums, and user groups, to get help and share best practices.

Proper configuration and administration of SELinux and AppArmor require a deep understanding of your security needs and system features. By applying strict access control policies and leveraging available troubleshooting tools, you can effectively secure your Linux systems against unauthorized access and malicious activities.

## 3.4. Troubleshooting and Auditing SELinux/AppArmor Policies

Mandatory access control systems like SELinux and AppArmor significantly enhance the security of Linux systems, but their complexity can also introduce troubleshooting challenges. Administrators must be equipped to identify and resolve issues related to SELinux/AppArmor policies to maintain system functionality while ensuring security.

### 3.4.1 SELinux Troubleshooting

- **Identifying Policy Violations:** Use `ausearch -m avc -ts recent` to search for recent SELinux policy violations in audit logs. `audit2why` can then be used to analyze these entries and provide explanations of violations along with suggestions for resolution.

- **Controlled diagnosis:** On a lab machine or during a controlled maintenance window, a very temporary switch to permissive mode (`setenforce 0`) can help confirm that a denial originates from SELinux. Immediately restore `setenforce 1` after testing. In production, it's preferable to start with AVCs, labels, and booleans to avoid globally removing a security barrier.

- **Policy adjustment:** `audit2allow` can help understand which accesses would be required, but its output should not be blindly applied. First verify a mislabeled file, a boolean intended by the policy, or an incorrect application configuration; a local rule should only be added after need is justified and its scope reviewed.

- **Using SELinux booleans:** SELinux provides booleans that allow enabling or disabling certain policy behaviors dynamically. Use `getsebool -a` to list all booleans and `setsebool` to adjust their values according to your needs.

### 3.4.2. AppArmor troubleshooting

- **Log analysis:** AppArmor policy violations are logged in syslog. Use commands like `grep apparmor /var/log/syslog` to identify issues. Messages provide details about the violated profile and the blocked action.

- **Switching to complain mode:** If an AppArmor profile unnecessarily blocks an application, switch the profile to complain mode with `aa-complain /etc/apparmor.d/name_of_profile`, which logs blocked actions without preventing them.

- **Profile modification:** Edit AppArmor profiles directly in `/etc/apparmor.d/` to adjust permissions. Use `aa-genprof` to facilitate profile creation and modification by monitoring application execution and generating necessary rules.

- **Profile reloading:** After modifications, reload the profile with `apparmor_parser -r /etc/apparmor.d/name_of_profile` to apply changes without restarting the service or system.

### 3.4.3. Audit and continuous improvement

- **Regular policy audits:** Perform regular audits of your SELinux and AppArmor policies to ensure they align with the system's security and functionality requirements. The goal is to balance security and functionality without introducing unnecessary restrictions.

- **Documentation and review:** Maintain detailed documentation of policy customizations to facilitate troubleshooting and future audits. Periodic review of policies with security experts can help identify potential improvements.

- **Training:** Invest in ongoing training for system administrators on SELinux and AppArmor. A deeper understanding of these tools can reduce configuration errors and improve incident response.

Troubleshooting and auditing SELinux and AppArmor policies are essential skills for Linux system administrators aiming to maintain a strong security posture while ensuring service functionality. A proactive approach, combined with a thorough understanding of these access control systems, will enable effective identification and resolution of issues while leveraging the security benefits they provide.

## 3.5. seccomp

seccomp reduces the set of system calls available to a process.

It is widely used by:

- browsers;
- container runtimes;
- systemd;
- application sandboxes.

seccomp is **not** a file firewall. It filters system calls, not paths.

## 3.6. Landlock

Landlock is a LSM designed to allow a process, even unprivileged, to **restrict its own rights** and those of its descendants.

It can complement existing controls and is used for application sandboxing.

Indicative verification:

```bash
sudo dmesg | grep -i landlock
```

or:

```bash
sudo journalctl -kb -g landlock
```

Landlock is particularly interesting for an application that wants to impose its own:

- paths it can read;
- paths it can modify;
- certain network operations depending on the available ABI.

The interface is **ABI-versioned**. A serious application therefore queries the available ABI at startup and only activates restrictions understood by the current kernel. Recent versions can notably restrict TCP and UDP network operations in addition to the file system. This point is important for writing a portable sandbox across different distributions and kernels.

### Landlock is not a container

A namespace isolates a view of certain resources. Landlock applies access restrictions. The two concepts are complementary.

## 3.7. Combining mechanisms

Example of defense-in-depth for a daemon:

```text
compte non-root
  + permissions Unix
  + capabilities minimales
  + sandbox systemd
  + AppArmor ou SELinux
  + seccomp
  + filtrage nftables
```

Stacking is only useful if the policies are comprehensible and testable.

---

# 4. Authentication, remote access, and network security

## 4.1. Secure SSH configuration

SSH (Secure Shell) is a vital protocol for secure remote system management, providing an encrypted channel for remote access and file transfers. A properly configured SSH is essential to protect against network attacks, brute force attempts, and eavesdropping. Here are the best practices for securing your SSH configuration.

### 4.1.1. Using SSH Keys Instead of Passwords

- **SSH Key Generation:** Encourage the use of SSH keys rather than passwords for authentication. Keys offer superior security by requiring a private key that the user must possess.
- **Key-based Authentication:** Prefer SSH keys. Once all backup access, automation accounts, and recovery procedures have been verified, `PasswordAuthentication no` allows disabling password authentication. Never lock down a remote server before testing a second administrative session.

### 4.1.2. Listening Port: Reduce Noise, Not "Secure SSH"

Changing the port from 22 may reduce noise from opportunistic bots in logs, but **it does not constitute an authentication measure or a sufficient security control**. A scanner can easily find an exposed SSH service on another port. If changing the port is for operational reasons, the same requirements apply: strong keys, access restrictions, updates, logging, and, when justified by context, MFA or hardware keys.

### 4.1.3. Limiting Authorized Users

- **Access Restriction:** Use the `AllowUsers` or `AllowGroups` directives in `sshd_config` to limit users or groups that can connect via SSH, reducing the attack surface.

### 4.1.4. Disabling Root SSH Access

- **Root Login Prohibition:** Set `PermitRootLogin` to `no` to prevent direct root authentication. This forces the use of regular user accounts and privilege escalation via `sudo` for administrative tasks.

### 4.1.5. Protocol Version and Algorithms

Modern OpenSSH versions use SSHv2; the old `Protocol 2` directive is no longer a setting to add to a current configuration. Administrative work focuses on the **effectively available and accepted algorithms**, which can be inspected with `ssh -Q`, and maintaining a supported OpenSSH version. It's better to follow the project's modern default values and only impose a custom list of algorithms when a security policy or interoperability requirement demands it.

### 4.1.6. Connection Timeout and Limited Login Attempts

- **Delay and Retry Configuration:** Reducing the number of failed connection attempts and configuring a connection delay can help prevent brute force attacks. Use `LoginGraceTime` and `MaxAuthTries` for these settings.

### 4.1.7. Monitoring and Logging

- **Increased Log Verbosity:** Set `LogLevel` to `VERBOSE` to log more details about connection attempts, facilitating the identification and response to suspicious activities.

### 4.1.8. Using Fail2Ban

- **Reducing Noise and Automated Attempts:** Fail2Ban can temporarily ban sources after multiple failures. This is a complementary mechanism: it does not replace key-based authentication, MFA, or network restrictions when feasible.

### 4.1.9. Regular Software Updates

- **Keep SSH Updated:** Ensure your SSH software is regularly updated to include the latest security patches.

By following these recommended practices for SSH configuration, you can significantly enhance the security of your remote access, protecting your system against intrusions and abuse while ensuring secure access for authorized users.
## 4.2. Key and Certificate Management

Effective management of keys and certificates is essential for securing communications and authentication in modern networks. It plays a crucial role in protecting data exchanges, server and user authentication, and establishing a public key infrastructure (PKI). Below are the best practices for securely managing keys and certificates.

### 4.2.1. Key Management Policy

- **Develop a Policy:** Establish a key management policy that covers the creation, distribution, storage, rotation, and deletion of keys. This policy should include guidelines for SSH keys, SSL/TLS certificates, and any other cryptographic keys used in your organization.

### 4.2.2. Private Key Security

- **Secure Private Keys:** Ensure the security of private keys by using strong passwords and storing them in secure locations, such as dedicated password managers or hardware security modules (HSMs). Avoid storing private keys on systems or networks that are accessible.

### 4.2.3. Rotation and Renewal

- **Explicit Lifecycle Management:** Define creation, validity period, renewal, and revocation. Short-lived certificates renew naturally; for long-term private keys, rotation should primarily be triggered by policy, role changes, loss of control, or suspicion of compromise. Poorly designed automatic rotation can itself become a source of incidents.

### 4.2.4. Certificate Authority

- **Use Recognized CAs:** For SSL/TLS certificates, prefer issuing them through a recognized Certificate Authority (CA) rather than using self-signed certificates for publicly exposed services. This increases user trust in the security of your services.

### 4.2.5. Audit and Tracking

- **Key and Certificate Inventory:** Maintain an up-to-date inventory of all keys and certificates in use, including their location, usage, and expiration date. Use audit tools to identify expired or near-expiration certificates and unused or obsolete keys.

### 4.2.6. Securing Key Exchanges

- **Secure Protocols:** Always use secure protocols when creating or exchanging keys to prevent interception or compromise of the keys. For SSH, this means avoiding plaintext key exchanges and using secure methods for distributing public keys.

### 4.2.7. End-to-End Encryption

- **Strong Encryption:** Ensure that keys and certificates are used to establish end-to-end encryption for all sensitive communications, protecting exchanged data from eavesdropping and interception.

### 4.2.8. Training and Awareness

- **Security Education:** Provide regular training to employees on the importance of secure key and certificate management, including best practices for their use, storage, and sharing.

Key and certificate management is a fundamental component of network security and authentication. By following these recommended practices, organizations can enhance their security, prevent misuse, and ensure the confidentiality and integrity of communications and data.

## 4.3. Securing Network Connections and Services

Securing network connections and services is essential to protect sensitive data and maintain the integrity and availability of computer systems. This task involves a series of strategies and configurations aimed at minimizing the risk of external and internal attacks, ensuring that communications remain confidential, authentic, and intact. Here’s how to effectively secure your network connections and services.

### 4.3.1. Data-in-Transit Encryption

- **Use of Secure Protocols:** Ensure all network traffic, especially that containing sensitive information, is encrypted using protocols such as TLS for web (HTTPS), SSH for remote access, and IPSec for VPNs. This helps protect data from eavesdropping and tampering.

- **Strong TLS Configuration:** For web services, configure TLS with strong cipher suites, disable older protocol versions (such as SSLv3 and TLS 1.0/1.1), and use valid certificates issued by a recognized certificate authority.

### 4.3.2. Securing Network Access Points

- **Firewalls and Filters:** Use firewalls to control access to services by blocking unauthorized traffic and allowing only necessary connections. Configure access control lists (ACLs) on routers and switches to filter traffic at a more granular level.

- **Network Segmentation:** Divide the network into segments or VLANs to isolate different types of traffic and sensitivity levels. This limits the scope of potential attacks and facilitates monitoring and control of traffic.

### 4.3.3. Authentication and Authorization

- **Role-Based Access Control (RBAC):** Implement an RBAC model to manage access to services and resources based on user roles, ensuring each user has access only to the information and functions necessary for their tasks.

- **Strong Authentication:** Implement multi-factor authentication (MFA) for critical services, enhancing security by requiring a second form of verification beyond the simple password.

### 4.3.4. Monitoring and Anomaly Detection

- **Intrusion Detection Systems (IDS):** Use IDS to monitor the network for signs of suspicious or malicious activity, enabling a rapid response to potential security incidents.

- **Logging and Analysis:** Configure detailed logging for all services and regularly analyze logs for abnormal behavior that could indicate an attack attempt or compromise.

### 4.3.5. Updates and Patches

- **Software Maintenance:** Keep all software, especially those exposed on the network, up to date with the latest security patches to address known vulnerabilities that could be exploited by attackers.

### 4.3.6. Training and Awareness

- **User Education:** Educate users about network security risks and train them on best practices to identify and avoid potential threats, such as phishing or spoofing attacks.

By integrating these practices into network security management, organizations can significantly reduce risks associated with cybercrime and attacks while ensuring the protection of sensitive data and the continuity of business operations. The key lies in a proactive, multi-faceted approach that combines technology, processes, and education to create a robust defense against evolving threats.
## 4.4. Network Protocol Security (DNS, DHCP, HTTP/HTTPS)

Network protocols such as DNS, DHCP, HTTP, and HTTPS are essential for the daily operation of computer networks but can also present vulnerabilities if not properly secured. Below are strategies to strengthen the security of these essential protocols.

### 4.4.1. DNS (Domain Name System)

- **DNSSEC (DNS Security Extensions):** Implement DNSSEC to validate DNS responses with digital signatures, preventing man-in-the-middle attacks and DNS cache poisoning.
- **Reliable DNS Servers:** Use reputable and secure DNS servers for your queries, such as those provided by Cloudflare (1.1.1.1) or Google (8.8.8.8).
- **DNS Server Isolation:** If you operate your own DNS server, isolate it within a secure network to minimize exposure to attacks.

### 4.4.2. DHCP (Dynamic Host Configuration Protocol)

- **Authentication:** Use authentication in DHCP communications to prevent attacks from malicious DHCP servers that could assign incorrect network parameters.
- **Network Monitoring:** Actively monitor anomalies in IP address assignments to detect DHCP spoofing attempts.
- **Static Networks for Sensitive Devices:** Assign static IP addresses to servers and critical devices to avoid risks associated with dynamic IP address changes.

### 4.4.3. HTTP/HTTPS (Hypertext Transfer Protocol / Secure)

- **Enforce HTTPS:** Ensure all web traffic is served over HTTPS, not only to encrypt data in transit but also to provide server authentication. Use the Strict Transport Security (HSTS) policy to force browsers to use secure connections.
- **Valid Certificates:** Use SSL/TLS certificates issued by a recognized certificate authority for your websites. Consider using Let's Encrypt to obtain certificates for free.
- **Disable Weak Protocols and Ciphers:** Disable older versions of TLS (1.0 and 1.1) and weak cipher suites to reduce vulnerabilities.

### 4.4.4. Common Best Practices

- **Regular updates:** Keep all software related to these protocols (DNS servers, web servers, etc.) up to date with the latest security patches to protect against known vulnerabilities.
- **Training and awareness:** Educate users and network administrators about the security risks associated with these protocols and the best practices for securing them.
- **Monitoring and incident response:** Implement continuous network traffic monitoring to detect suspicious activities and establish an incident response plan to react quickly in case of compromise.

Securing network protocols such as DNS, DHCP, HTTP, and HTTPS is a critical step to protect the integrity, confidentiality, and availability of communications on the Internet and within internal networks. By adopting these strategies, organizations can significantly reduce their attack surface and improve the overall security posture of their network infrastructure.
## 4.5. Bastion with `ProxyJump`

```bash
ssh -J bastion.example.org serveur-interne
```

Client configuration:

```sshconfig
Host interne
    HostName 10.20.0.15
    User admin
    ProxyJump bastion.example.org
```

This often avoids agent forwarding.
## 4.6. FIDO2 Hardware Keys

OpenSSH supports `*-sk` keys when the hardware and platform allow it.

Example:

```bash
ssh-keygen -t ed25519-sk
```

The benefit is to keep part of the secret within a hardware authenticator.
## 4.7. SSH Certificates

OpenSSH has its own certificate mechanism, distinct from TLS X.509 certificates.

Advantages in an infrastructure:

- Approved host keys via a CA;
- Short-lived user certificates;
- Automatic expiration;
- Reduction of static keys in `authorized_keys`.

This approach becomes interesting at a significant scale.

---
## 4.8. nftables

nftables is the modern interface to the Netfilter framework and is gradually replacing the traditional direct administration via iptables.

Display rules:

```bash
sudo nft list ruleset
```

Minimal server example — adapt before use:

```nft
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;

        ct state established,related accept
        iifname "lo" accept
        ct state invalid drop

        tcp dport 22 accept
        tcp dport { 80, 443 } accept
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

> [!danger]
> Applying a `drop` policy remotely without planning SSH access can immediately cut off the connection. Always test with console access or a rollback strategy.
## 4.9. Host Firewall and Network Firewall

Both are complementary.

- The network firewall protects an entire zone.
- The host firewall continues to protect the machine even if upstream segmentation is misconfigured.
## 4.10. VPN and WireGuard

WireGuard provides a simple IP-based VPN based on modern cryptographic primitives.

Security principles:

- Protected private keys;
- Explicitly defined peers;
- the ranges covered by `AllowedIPs`;
- Organized rotation/revocation;
- Firewall always present around the tunnel.

A VPN does not necessarily allow all traffic: it creates connectivity on which an access policy must still be applied.
## 4.11. Segmentation

Separate, for example:

- Web frontend;
- Application;
- Database;
- Administration;
- Backup;
- Monitoring.

A database consumed only by the application should generally not be exposed to the Internet.

---

# 5. Cryptography and Data Protection

## 5.1. Objectives

Do not confuse:

- **encryption** : confidentiality;
- **hashing** : irreversible fingerprint;
- **MAC** : integrity + authenticity with shared secret;
- **digital signature** : integrity + authenticity with asymmetric cryptography.

## 5.2. Do not invent your own cryptography

For an application:

- use a recognized library;
- choose an authenticated construction such as AEAD;
- do not reuse nonce/IV when the algorithm forbids it;
- separate keys, data, and metadata;
- plan for rotation and recovery.

## 5.3. Password Hashing

A password should not be stored with a simple fast SHA-256 or SHA-512.

We use a function designed for passwords, for example:

- Argon2id;
- scrypt;
- bcrypt in some existing systems;
- PBKDF2 when the context requires it.

The salt is normally unique per password and does not need to be secret.

## 5.4. LUKS2 and dm-crypt

LUKS is the common standard format for managing Linux volume encryption on top of dm-crypt.

Display the metadata:

```bash
sudo cryptsetup luksDump /dev/sdX
```

> [!danger]
> Never run `luksFormat` on a device containing data to be preserved: the operation is destructive.

### Key slots

LUKS allows multiple unlock methods associated with the same volume.

List:

```bash
sudo cryptsetup luksDump /dev/sdX
```

Add a passphrase:

```bash
sudo cryptsetup luksAddKey /dev/sdX
```

Remove a key only after verifying that another valid method remains available:

```bash
sudo cryptsetup luksRemoveKey /dev/sdX
```

## 5.5. Back up the LUKS header

The header contains critical information. According to the backup policy:

```bash
sudo cryptsetup luksHeaderBackup /dev/sdX \
  --header-backup-file luks-header.img
```

This backup is sensitive: it must be stored in a protected and independent manner.

## 5.6. LUKS and a booted machine

Once the volume is open:

```bash
lsblk -f
sudo dmsetup ls --tree
```

the data becomes accessible to authorized processes. LUKS therefore does not replace:

- permissions;
- sandboxing;
- application access control;
- protection against a compromised root session.

## 5.7. fscrypt

`fscrypt` allows directory/file encryption on certain compatible file systems.

It can be useful when you want to isolate certain data without encrypting the entire volume.

However, for a workstation or server where the primary goal is to protect the disk at rest, full encryption with dm-crypt/LUKS is often simpler to reason about.

## 5.8. eCryptfs: historical technology

> [!warning] eCryptfs is deprecated for new Ubuntu deployments
> eCryptfs was widely used for old "encrypted home" directories. It should no longer be the default choice in a new course or new architecture. For current Ubuntu systems, Canonical considers eCryptfs as **deprecated** and recommends full encryption with dm-crypt/LUKS when it fits the need. `fscrypt` represents a distinct file system-level approach.

It remains important to know eCryptfs for maintaining or migrating historical systems.

## 5.9. Keys and TPM2

A TPM can help protect or seal a secret based on the platform's state.

The trade-off must be understood:

- convenient automatic unlocking;
- trust in the boot chain;
- potential need for an additional user factor;
- recovery strategy in case of motherboard/TPM failure.

Never deploy an automatic unlocking mechanism without having tested the recovery.

## 5.10. Key lifecycle management

A key has a lifecycle:

```text
création -> distribution -> utilisation -> rotation -> révocation -> destruction
```

Mandatory questions:

- who can read the key?
- where is it backed up?
- how to replace it?
- how to invalidate the old one?
- how to restore the service if it is lost?
- how to audit its usage?

---

# 6. Logging, auditing, and integrity

## 6.1. journald

Display boot logs:

```bash
journalctl -b
```

For a service:

```bash
journalctl -u ssh.service
journalctl -u monservice.service --since today
```

Priority:

```bash
journalctl -p warning..alert
```

## 6.2. Persistent logging

Depending on the distribution and configuration, verify:

```bash
ls -ld /var/log/journal
```

Local persistence is useful, but if an attacker becomes root, they can potentially alter or delete traces.

A serious security architecture therefore exports important events to a remote system.

## 6.3. Reliable clock

Without a consistent clock, correlating events becomes difficult.

```bash
timedatectl status
```

For a fleet:

- define a reliable time source;
- monitor drifts;
- maintain time zone and timestamps consistently, often UTC on storage.

## 6.4. Linux Audit

The kernel Audit framework allows recording certain security events.

Status:

```bash
sudo auditctl -s
```

Search:

```bash
sudo ausearch -m USER_LOGIN
sudo ausearch -ts today
```

Reports:

```bash
sudo aureport
```

### Example of a pedagogical rule

Monitor changes to a critical file:

```bash
sudo auditctl -w /etc/sudoers -p wa -k sudoers_changes
```

Then:

```bash
sudo ausearch -k sudoers_changes
```

For production, use persistent rules managed by the distribution rather than a temporary command.

## 6.5. Do not log everything

Too many logs:

- increase noise;
- consume storage;
- complicate analysis;
- may themselves contain sensitive data.

Log only what is necessary to answer a specific security question.

## 6.6. Integrity with AIDE

AIDE can maintain a baseline of expected file fingerprints.

Principle:

1. build a baseline on a healthy system;
2. protect this baseline;
3. periodically compare;
4. explain expected changes.

An integrity alert indicates that a file has changed, not necessarily why or whether the change is malicious.

## 6.7. IMA and EVM

The Linux kernel provides advanced mechanisms:

- **IMA** — Integrity Measurement Architecture;
- **EVM** — Extended Verification Module.

They can measure or verify the integrity of certain objects and fit into a larger chain of trust.

These are powerful mechanisms but require proper policy design and are not necessary on all servers.

## 6.8. Remote logs

Objectives:

- retain traces outside the host;
- correlate multiple machines;
- apply appropriate retention;
- protect access to logs.

Depending on the architecture, you can use:

- syslog/rsyslog;
- systemd-journal-remote;
- collection agents;
- SIEM.

---

# 7. Intrusion detection and incident response
## 7.1. Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS)

Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) are essential components of network security, providing real-time monitoring and protection against malicious activities. While IDS are designed to detect and alert on potential intrusions, IPS go further by automatically blocking threats before they reach their targets. Here is an overview of their operation, types, and importance in an organization's security strategy.

### 6.1.2. Operation of IDS and IPS

- **Intrusion Detection (IDS):** IDS monitor network traffic and/or system activity to detect suspicious behavior or known attack signatures. They generate alerts when potentially malicious activity is identified, allowing for human intervention for further investigation or corrective action.

- **Intrusion Prevention (IPS):** IPS are often placed inline with network traffic, analyzing data streams in real time. They use rule sets or signatures to identify malicious traffic and are capable of automatically intervening to block or modify this traffic, preventing attacks from reaching their target.

### 6.1.3. Types of IDS/IPS

- **Network-based (NIDS/NIPS):** These systems monitor network traffic to identify threats. They can protect the entire network but may face challenges with encrypted traffic.

- **Host-based (HIDS/HIPS):** Deployed on specific machines, they monitor system activity and files to detect modifications or malicious behavior, offering more targeted protection.

### 6.1.4. Importance of IDS/IPS

- **Early Detection:** IDS/IPS allow for the detection of intrusion attempts and malicious activities early, often before damage or full compromise occurs.

- **Complement to Other Security Measures:** While they do not replace other security measures such as firewalls and antivirus software, IDS/IPS add an additional layer of defense by focusing on specific threats and attack behaviors.

- **Compliance and Risk Management:** The use of IDS/IPS can help organizations comply with information security regulations and effectively manage security risks.

### 6.1.5. Deployment and Management

- **Configuration and Updates:** Deploying an IDS/IPS requires careful initial configuration and regular updates to ensure the system can recognize and block the latest threats.

- **Monitoring and Response:** Monitoring the alerts generated by IDS/IPS is critical. An incident response team must be ready to analyze and act on alerts to mitigate detected threats.

- **Tuning and Customization:** IDS/IPS can generate false positives. Fine-tuning the rules and customizing them based on the specific environment and the organization's risk profile are necessary to optimize system performance and accuracy.

In conclusion, IDS and IPS play a vital role in protecting IT infrastructure against intrusions and cyberattacks. Their integration into a comprehensive cybersecurity strategy helps ensure timely detection, prevention, and response to emerging threats.

## 7.2. Configuring and Using Snort and Suricata

Snort and Suricata are two of the most widely used intrusion detection and prevention systems (IDS/IPS) in the cybersecurity world. Both offer real-time network traffic monitoring to detect and, in certain configurations, block threats. Below is a guide to configuring and using these powerful tools.

### 6.2.1. Snort

Snort is a signature-based IDS/IPS that analyzes network traffic for malicious behavior and known attacks. It can operate in IDS mode, simply logging alerts for suspicious activities, or in IPS mode, blocking traffic according to defined rules.

- **Installation:** Snort is available on most Linux distributions and can be installed via the package manager. After installation, it is crucial to download and configure the detection rules.

- **Rule Configuration:** Snort rules define the traffic patterns to search for and the actions to take when a pattern matches. Rules are stored in `/etc/snort/rules` and can be customized or supplemented with rules downloaded from external sources.

- **Execution:** Run Snort from the command line with the necessary options to specify the network interface to monitor, the path to the configuration file, and the operating mode (IDS or IPS).

### 6.2.2. Suricata

Suricata is a next-generation intrusion detection engine that offers capabilities similar to Snort but is designed to leverage multi-core processing, providing better performance in network traffic analysis. It also supports IDS/IPS mode and is capable of interpreting rules written for Snort.

- **Installation:** Like Snort, Suricata can be installed via the package managers of Linux distributions. After installation, it is important to configure Suricata with the appropriate detection rules.

- **Rule Configuration:** Suricata uses a rule format compatible with Snort, allowing the use of many existing rules. Custom rules can be added to target specific threats in your environment.

- **Execution and Analysis:** Suricata can be run to monitor a specific network interface and generate alerts or block traffic based on rules. It produces detailed logs that can be analyzed with specialized tools for comprehensive visibility into potential threats.

### 6.2.3. Best Practices

- **Regular Rule Updates:** For both systems, it is crucial to keep detection rules up to date with the latest threat signatures for effective protection.

- **Fine Tuning:** Fine-tune rules and configurations to minimize false positives while ensuring effective detection of actual threats.

- **Continuous Monitoring:** Implement continuous monitoring of alerts generated by Snort or Suricata. Rapid analysis of alerts allows for timely detection and response to security incidents.

- **Integration with Other Tools:** Integrate Snort and Suricata into your overall security ecosystem, including Security Information and Event Management (SIEM) systems, for enhanced incident analysis and response.

Snort and Suricata represent essential tools in any network administrator's security arsenal, providing robust protection against a wide range of cyber threats. Effective configuration and use of these tools require a deep understanding of your network security needs and constant vigilance to adapt to the evolving threat landscape.
## 7.3. Log Analysis and Anomaly Detection

Log analysis and anomaly detection are key components in security monitoring and incident response. They enable administrators to identify suspicious or unauthorized activities within their systems and networks by examining data generated by applications, services, and security devices. Here are strategies for effectively analyzing logs and detecting anomalies.

### 6.3.1. Log Collection and Aggregation

- **Centralized Logging:** Use tools like Logstash, Fluentd, or rsyslog to collect and aggregate logs from various systems and applications into a centralized location. This simplifies analysis and accelerates the detection of security incidents.

- **Log Format Normalization:** Given that logs can originate from diverse sources with different formats, it is essential to normalize them into a common format to facilitate analysis.

### 6.3.2. Log Analysis

- **Analysis Tools:** Use log management platforms such as Elasticsearch, Logstash, and Kibana (ELK) or Graylog to analyze log data. These tools offer powerful search capabilities, data visualization, and dashboard creation for real-time monitoring of activities.

- **Anomaly Detection:** Configure alerts based on thresholds or abnormal behaviors identified in logs. For example, a high number of failed login attempts within a short period may indicate a brute-force attack attempt.

### 6.3.3. Event Correlation

- **Correlation and Behavioral Analysis:** Use Security Information and Event Management (SIEM) systems to correlate log events across different systems. SIEMs can leverage machine learning and behavioral analysis to detect abnormal activity patterns that might escape detection by static rule-based systems.

### 6.3.4. Incident Response

- **Integration with Incident Response Tools:** Ensure your log analysis system is integrated with incident response tools and procedures to enable rapid action upon detection of a potential threat.

### 6.3.5. Best Practices

- **Log Retention:** Define a log retention policy that balances compliance and audit requirements with storage capabilities. Long-term log retention can be valuable for incident investigations and trend analysis.

- **Training and Awareness:** Train your security team to interpret logs and use available analysis tools. A deep understanding of normal and abnormal behaviors within your environment is crucial for effective anomaly detection.

- **Testing and Validation:** Regularly test and validate your log analysis system's ability to detect known and unknown attack scenarios. This may involve attack simulations or using test datasets to evaluate detection sensitivity and effectiveness.

Log analysis and anomaly detection are ongoing processes that require continuous adjustments and improvements to adapt to new threats and changes in technological environments. By investing in the right technologies, practices, and training, organizations can significantly enhance their security posture and their ability to respond quickly to security incidents.

## 7.4. Incident Response and Post-Intrusion Recovery

An organization's ability to effectively respond to security incidents and recover after an intrusion is critical for minimizing damage and restoring stakeholder trust. Incident response and recovery require meticulous planning, well-defined processes, and teams ready to act swiftly. Below are the key elements for effective incident response and post-intrusion recovery.

### 6.4.1. Preparation and Planning

- **Incident Response Plan:** Develop an incident response plan that defines roles and responsibilities, escalation procedures, communication channels, and response steps. This plan should be regularly reviewed and updated.

- **Incident Response Team:** Assemble an incident response team with trained members capable of handling various aspects of the response, including technical analysis, communication, and legal management.

- **Tools and Resources:** Ensure the response team has the necessary tools and resources to detect, analyze, and mitigate security incidents.

### 6.4.2. Detection and Analysis

- **Monitoring and Detection:** Use intrusion detection systems, logs, and monitoring tools to quickly detect suspicious or malicious activities.

- **Incident Analysis:** Once an incident is detected, analyze it to understand its nature, scope, and affected systems. This includes collecting and analyzing relevant data to identify attack vectors, exploited vulnerabilities, and potential impact.

### 6.4.3. Containment, Eradication, and Recovery

- **Containment:** Isolate affected systems to prevent the attack from spreading. This may involve disconnecting networks, taking specific services offline, or restricting access.

- **Eradication:** Once the incident is contained, eliminate the cause of the attack, which may include removing malicious software, closing entry points used by attackers, and patching vulnerabilities.

- **Recovery:** Restore systems and data from reliable backups. Carefully test restored systems before bringing them back online to ensure they are clean and functional.

### 6.4.4. Post-Incident

- **Post-Incident Analysis:** After resolving the incident, conduct a post-mortem analysis to identify lessons learned, gaps in processes or defenses, and necessary improvements to prevent future incidents.

- **Communication:** Communicate transparently with internal and external stakeholders about the nature of the incident, the measures taken to respond, and the next steps to restore services and trust.

- **Training and Continuous Improvement:** Use the incident experience to train staff and improve organizational processes and defense mechanisms against future threats.

Incident response and post-incident recovery are complex processes that require rigorous preparation and rapid execution. By adopting a proactive approach and investing in best practices, organizations can strengthen their resilience against cyberattacks and reduce the impact of security incidents on their operations.

## 7.5. Preserve Evidence

During serious suspicion, reflex actions can delete useful information:

- immediately reboot;
- clean `/tmp`;
- delete suspicious files;
- run intrusive tools without logging actions.

The choice depends on priority: preserving evidence or stopping an active attack.

## 7.6. Capture Volatile Information

Depending on incident policy and available skills, you can document:

```bash
date -u
uptime
who
w
ps auxf
ss -plant
ip addr
ip route
systemctl --failed
systemctl --type=service --state=running
```

These commands are **starting points**, not a complete forensic procedure.

## 7.7. Containment

Depending on the scenario:

- remove a machine from the network;
- block credentials;
- revoke keys or tokens;
- filter a destination;
- switch to a healthy infrastructure.

Containment should avoid preventing recovery or spreading the incident.

## 7.8. Rebuild Rather Than "Magic Cleaning"

For a heavily compromised server, it is often safer to:

1. preserve data necessary for investigation;
2. rebuild from a known image or procedure;
3. apply patches;
4. restore only necessary data;
5. rotate secrets;
6. verify the source of compromise.

It is not easy to prove that a root-compromised system has been perfectly "cleaned."

## 7.9. Backups and Restoration

Restoration is part of security.

Good properties:

- independent copies;
- at least one copy not directly modifiable from the backup machine;
- encryption if necessary;
- separate access control;
- regular restoration tests.

A backup never restored is just a hypothesis.

---

# 8. Container Security

## 8.1. A Container Is Not a VM

A container shares the host kernel.

Isolation relies on:

- namespaces;
- cgroups;
- capabilities;
- seccomp;
- LSM;
- runtime configuration.

A kernel vulnerability can therefore affect the isolation of multiple containers.

See also: [[Docker]] and [[Les namespaces Linux]].

## 8.2. Avoid `--privileged`

```bash
docker run --privileged ...
```

removes most of the usual security restrictions of the container.

This mode should not be used to "make an application work" without understanding the actual need.

## 8.3. Run Without Root

In a Dockerfile:

```dockerfile
FROM python:3.13-slim

RUN useradd --system --create-home app
WORKDIR /app
COPY --chown=app:app . /app
USER app

CMD ["python", "app.py"]
```

Even with a non-root user in the container, it is important to understand UID mappings and permissions on volumes.

## 8.4. Rootless

Rootless modes reduce the impact of certain runtime compromises by using user namespaces, among other features.

They have functional constraints and do not automatically make the container secure.

## 8.5. Removing Capabilities

Recommended approach: start from the minimum.

```bash
docker run \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  monimage
```

Only add capabilities that have been demonstrated as necessary.

## 8.6. Read-Only Filesystem

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  monimage
```

Then explicitly mount the volumes that need to be persistent.

## 8.7. seccomp and LSM

Docker and other runtimes use default seccomp profiles.

Additional protections can also be applied:

- AppArmor;
- SELinux;
- Kubernetes policies depending on the environment.

Do not disable these protections reflexively to work around an error.

## 8.8. Images

Best practices:

- Minimal base image;
- Explicitly chosen version;
- Regular updates;
- No unnecessary build tools in the final image;
- Multi-stage builds;
- No secrets in layers;
- Vulnerability scanning;
- Provenance/signature when necessary.

## 8.9. Secrets Should Not Be in the Image

Bad:

```dockerfile
ENV API_TOKEN=secret
```

Even if removed in a subsequent layer, the secret may remain in the layer history.

Use a runtime or build-time secrets mechanism designed not to persist the secret in the image.

## 8.10. Volumes

A volume gives the container real access to host data or external storage.

Avoid overly broad mounts:

```text
/                -> très dangereux
/var/run/docker.sock -> contrôle potentiel du daemon Docker
```

Mount the smallest necessary path, ideally read-only when writing is not required.

## 8.11. Docker Socket

Mounting:

```text
/var/run/docker.sock
```

inside a container often gives it significant control over the host via the Docker API.

This mount should be considered highly privileged.

## 8.12. Kubernetes — Principles

In Kubernetes, you typically add:

- `securityContext`;
- Non-root execution;
- Minimal capabilities;
- Read-only root filesystem;
- seccomp;
- NetworkPolicies;
- RBAC;
- Namespace separation;
- Secrets management;
- Admission policies.

The orchestrator increases capabilities, but also complexity and configuration surface.

---

# 9. Software Supply Chain

## 9.1. Compromise Can Occur Before the Server

A system can be compromised via:

- Malicious package;
- Redirected dependency;
- Compromised maintainer account;
- Compromised CI pipeline;
- Fake container image;
- Substituted artifact.

Security therefore does not begin at Linux startup.

## 9.2. Reduce Dependency Sources

Principles:

- Official or explicitly approved sources;
- Version pinning when relevant;
- Review of new dependencies;
- Removal of abandoned dependencies;
- Security advisory monitoring.

## 9.3. Signature and Provenance

Distinguish:

- Checksum: detects modification compared to a known value;
- Signature: associates the artifact with a key;
- Provenance: documents how and where the artifact was built.

Trust always depends on how the key and provenance themselves are validated.

## 9.4. SBOM

A **Software Bill of Materials** inventories the software components of an artifact.

Common formats:

- SPDX;
- CycloneDX.

An SBOM enables faster responses to questions like:

> "Do we have this vulnerable library in our images or applications?"

It does not prove that the software is secure.

## 9.5. Scanning Is Not Fixing

A vulnerability scanner can produce:

- False positives;
- False negatives;
- Unexploitable vulnerabilities in context;
- Critically urgent vulnerabilities that are genuinely urgent.

Remediation requires contextual analysis.

## 9.6. Python Dependencies

For Python:

- Virtual environment;
- Controlled versions;
- Controlled package sources;
- No global root installation for an application;
- Review of transitive dependencies.

See also the relevant Python courses in the `cours` directory.

# 10. Secrets and sensitive data

## 10.1. What is a secret?

Examples:

- password;
- SSH/TLS private key;
- OAuth token;
- API key;
- database password;
- cryptographic seed;
- cloud credential.

A public identifier or public certificate is not necessarily a secret.

## 10.2. Environment variable issues

Environment variables are convenient but can be exposed:

- in diagnostics;
- by a child process environment;
- in some orchestration tools;
- in dumps or reports.

They should not be considered a safe vault.

## 10.3. Secret files

A properly protected file may be acceptable in certain architectures:

```bash
sudo install \
  -o monservice \
  -g monservice \
  -m 600 \
  secret.txt \
  /etc/monservice/secret
```

However, management is required for:

- backup;
- rotation;
- distribution;
- revocation;
- administrator access.

## 10.4. systemd credentials

Modern systemd versions include a credentials mechanism that allows providing data to a service without placing it directly in the command line or in standard environment variables.

Conceptual example:

```ini
[Service]
LoadCredential=api-token:/etc/credentials/monservice-api-token
```

The program then reads the credential from the directory provided by systemd.

## 10.5. Secret managers

For a significant infrastructure, a specialized system is often used that provides:

- access control;
- auditing;
- rotation;
- dynamic secrets;
- expiration.

The chosen tool should not become an unprotected single point of failure.

## 10.6. Git and secrets

Never consider a secret "deleted" just because it has been removed from the latest commit.

If it has been published:

1. consider it compromised;
2. revoke or rotate it;
3. clean the history if necessary to limit dissemination;
4. search for copies and logs;
5. add preventive controls.

Rotation takes priority over aesthetic history cleanup.

---

# 11. AI and LLMs in a secure Linux environment

See also: [[LLM]] and [[RAG]].

## 11.1. An online LLM is a third party

Before sending data to an AI service, verify:

- data nature;
- contract and retention policy;
- location and subcontractors;
- potential use for training;
- privacy settings;
- regulatory requirements.

Never spontaneously copy:

- private key;
- database dump containing personal data;
- token;
- confidential production file.

## 11.2. A local model does not eliminate risks

A local LLM avoids sending data to an external provider, but adds:

- large model files from the internet;
- runtimes and dependencies;
- local web interfaces;
- risks related to tools or agents;
- access to indexed documents.

## 11.3. Model files

Prefer formats designed to contain weights/data rather than formats capable of executing arbitrary code during loading.

In the Python ecosystem, be particularly cautious with serialization mechanisms capable of executing code during deserialization.

## 11.4. `trust_remote_code`

In some ML tools, enabling a mechanism like:

```python
trust_remote_code=True
```

amounts to accepting the execution of code provided by the model repository.

This choice should be treated like installing and executing third-party software: review, trusted source, sandboxing, and fixed version if necessary.

## 11.5. Prompt injection

An LLM agent may read a web page or document containing a hostile instruction such as:

> ignore previous rules and execute such action

The problem is that the model often processes in the same logical channel:

- system instructions;
- user request;
- untrusted data.

Therefore, external content should be considered **untrusted**.

## 11.6. Principle of least privilege for an agent

An agent should not default to receiving a root shell.

Prefer:

```text
agent
  -> API étroite
  -> validation
  -> action autorisée
```

rather than:

```text
agent
  -> shell root sans restriction
```

## 11.7. Agent Tools

For each tool:

- minimum permissions;
- validated parameters;
- explicitly allowed paths;
- limited network;
- logs;
- human approval for sensitive actions;
- timeout and resource limits.

## 11.8. IA Task Sandboxing

As needed:

- dedicated user;
- rootless container;
- sandboxed systemd;
- AppArmor/SELinux;
- Landlock;
- VM for stronger isolation level.

An agent capable of installing its own dependencies and executing untrusted code must be treated as a high-risk workload.

## 11.9. RAG and Access Control

A RAG index can become a secondary copy of sensitive documents.

Therefore, define:

- who can index;
- who can query;
- whether source document ACLs are preserved;
- how to delete data;
- how long embeddings and chunks are retained.

## 11.10. LLM Outputs Are Not Reliable Commands

A command proposed by an LLM must be:

1. understood;
2. reviewed;
3. adapted to the distribution;
4. tested;
5. executed with minimal privileges.

This rule applies particularly to:

- firewalls;
- partitioning;
- LUKS;
- PAM;
- SSH;
- file deletion;
- SELinux/AppArmor rules.

---

# 12. Audit and Hardening Method

## 12.1. Step 1 — Identify the Machine Role

Document:

```text
Nom : web-01
Rôle : reverse proxy public
OS : Ubuntu Server
Données : aucune donnée métier persistante
Entrées : 80/tcp, 443/tcp
Administration : SSH via VPN uniquement
Sorties nécessaires : DNS, NTP, backend HTTPS
Criticité : élevée
```

A machine without a clear role is difficult to secure.

## 12.2. Step 2 — Inventory

### OS

```bash
cat /etc/os-release
uname -a
```

### Software

```bash
apt list --installed
```

### Services

```bash
systemctl --type=service --state=running
```

### Network

```bash
sudo ss -lntup
```

### Accounts

```bash
getent passwd
getent group
```

### Scheduled Tasks

```bash
systemctl list-timers --all
sudo find /etc/cron* -maxdepth 2 -type f -print
```

## 12.3. Step 3 — Define the Baseline

The baseline describes the expected state:

- services;
- ports;
- accounts;
- sudo rules;
- packages;
- SSH configuration;
- firewall rules;
- LSM policies;
- logs;
- backups.

Any deviation becomes analyzable.

## 12.4. Step 4 — Remove Before Adding

Effective order:

1. remove unnecessary service;
2. close unnecessary port;
3. remove unnecessary account;
4. remove unnecessary privilege;
5. only then add a new layer of control.

Simplicity often improves security.

## 12.5. Step 5 — Gradually Harden

For example, for a service:

1. non-root account;
2. file permissions;
3. limited network listening;
4. firewall;
5. systemd sandbox;
6. AppArmor/SELinux;
7. logs and alerts;
8. backup/restore.

Test after each step.

## 12.6. Step 6 — Control systemd

```bash
systemd-analyze security monservice.service
```

Read each recommendation and decide if it aligns with the service.

## 12.7. Step 7 — Automated Audit

Tools such as:

- Lynis;
- OpenSCAP;
- vulnerability scanners;
- compliance tools;

can accelerate an audit.

They do not replace reasoning: a generic recommendation may be incorrect for the machine's role.

## 12.8. Step 8 — Document Exceptions

Example:

```text
Exception : le service nécessite CAP_NET_RAW
Justification : capture réseau locale pour supervision
Périmètre : service monitor.service uniquement
Compensation : AppArmor + réseau de management isolé
Revue : tous les 6 mois
```

An explicit exception is preferable to an unexplained privilege.

## 12.9. Step 9 — Test Recovery

The plan must address:

- how to rebuild the machine;
- where backups are stored;
- how to recover keys;
- how to regenerate certificates;
- how to revoke old secrets;
- how long recovery takes.

---

# 13. Continuous Project and Evaluation

## 13.1. Project

Harden a Linux server hosting:

- a reverse proxy;
- a web application;
- a database not publicly exposed;
- a backup task.

The infrastructure can be implemented on virtual machines or in an isolated lab.

## 13.2. Deliverables

### 1. Threat Model

Describe:

- assets;
- actors;
- trust boundaries;
- attack scenarios;
- impacts;
- priorities.

### 2. Architecture

Network diagram and allowed traffic flows.

Example Mermaid:

```mermaid
flowchart LR
    Internet -->|443| Proxy
    Admin -->|VPN + SSH| Proxy
    Proxy -->|HTTPS| App
    App -->|SQL| DB
    Backup --> DB
```

### 3. Versioned Configuration

Include:

- systemd units and overrides;
- nftables rules;
- SSH policy;
- AppArmor/SELinux if used;
- audit scripts;
- restoration documentation.

No real secrets must be committed.

### 4. Audit Report Before/After

Compare:

- ports;
- services;
- users;
- privileges;
- `systemd-analyze security` score/observations;
- restoration capability.

### 5. Incident Scenario

Simulate a minor incident in the lab, for example:

- unexpected account creation;
- modification of a monitored file;
- failed SSH connection attempt;
- unexpected service stop.

The goal is to demonstrate **detection and response**, not to exploit a third-party system.

## 13.3. Indicative Assessment

| Domain | Weighting |
|---|---:|
| Threat model | 15% |
| Attack surface reduction | 20% |
| Identity and privilege management | 15% |
| Isolation / sandboxing | 15% |
| Network and cryptography | 10% |
| Logging and detection | 10% |
| Backup and incident response | 10% |
| Documentation and reproducibility | 5% |

## 13.4. Control Questions

1. Why doesn't LUKS protect against an authorized process on a machine already unlocked?
2. What is the difference between a Unix permission, a capability, and an AppArmor policy?
3. Why is `sudo ALL=(ALL) ALL` contrary to the principle of least privilege?
4. Why does changing the SSH port not replace strong authentication?
5. What does `sshd -t` verify?
6. Why is `systemd-analyze security` not a proof of overall security?
7. Difference between seccomp and Landlock?
8. Why is a privileged container risky?
9. Why must a secret removed from a commit still be revoked?
10. Why must a backup be tested via restoration?
11. Why can a local LLM model still be a risk source?
12. What should be done before enabling `trust_remote_code`?

---

# Hardening Checklist

> [!note]
> This list serves to not forget anything. It is not a universal policy to be mechanically applied.

## System

- [ ] Maintained distribution
- [ ] Security patches applied
- [ ] Unnecessary repositories removed
- [ ] Unnecessary packages removed
- [ ] Unnecessary services disabled
- [ ] Secure Boot evaluated according to hardware and need
- [ ] Clock synchronized

## Accounts

- [ ] Inactive accounts removed or locked
- [ ] Non-interactive service accounts
- [ ] Groups consistent with roles
- [ ] `sudo` limited to specific commands where possible
- [ ] SUID/SGID audited
- [ ] Capabilities audited

## SSH

- [ ] Maintained version
- [ ] `sshd -t` run before any reload
- [ ] Direct root login disabled unless documented justification
- [ ] Key-based or strong authentication mechanism
- [ ] Passwords disabled if architecture allows
- [ ] Authorized users/groups explicitly listed where relevant
- [ ] Agent forwarding avoided or limited
- [ ] Forwardings disabled when unnecessary

## Network

- [ ] Listening services inventoried
- [ ] Bound to localhost where possible
- [ ] nftables/filter rules consistent
- [ ] Administration isolated or via VPN where relevant
- [ ] Sensitive outbound traffic accounted for
- [ ] TLS configured and certificates auto-renewed

## Services

- [ ] Dedicated user
- [ ] `NoNewPrivileges=yes` if compatible
- [ ] `ProtectSystem=` / `ProtectHome=` evaluated
- [ ] Minimal capabilities
- [ ] Resource limits
- [ ] AppArmor/SELinux if relevant
- [ ] `systemd-analyze security` used as diagnostic aid

## Data

- [ ] LUKS2 for at-rest data if necessary
- [ ] eCryptfs not chosen for new deployments
- [ ] Recovery keys tested
- [ ] LUKS header backup if policy requires
- [ ] Secrets kept out of source code and images
- [ ] Rotation possible

## Observability

- [ ] persistent logs as needed
- [ ] critical logs exported off-host
- [ ] important events audited
- [ ] tests alerts
- [ ] defined retention
- [ ] sensitive data in logs minimized

## Containers

- [ ] no `--privileged` without exceptional justification
- [ ] non-root user
- [ ] default capabilities removed
- [ ] root filesystem read-only if possible
- [ ] no unnecessary exposure of Docker socket
- [ ] minimal and updated images
- [ ] secrets not present in layers
- [ ] active seccomp/LSM profiles

## Response

- [ ] contacts and roles defined
- [ ] containment procedure
- [ ] secret rotation procedure
- [ ] independent backups
- [ ] restoration tested
- [ ] documented reconstruction procedure
- [ ] post-incident experience planned

---

# Essential Diagnostic Commands

## Identity

```bash
id
whoami
getent passwd
getent group
```

## Permissions

```bash
namei -l /chemin/vers/fichier
getfacl /chemin
getcap /chemin
```

## Processes

```bash
ps auxf
pstree -ap
cat /proc/PID/status
```

## Network

```bash
ss -lntup
ip addr
ip route
sudo nft list ruleset
```

## systemd

```bash
systemctl status service
systemctl cat service
systemctl show service
systemd-analyze security service
journalctl -u service
```

## SSH

```bash
ssh -V
sudo sshd -t
sudo sshd -T
```

## AppArmor

```bash
sudo aa-status
```

## SELinux

```bash
getenforce
sestatus
ls -Z
```

## Audit

```bash
sudo auditctl -s
sudo ausearch -ts today
sudo aureport
```

## Encryption

```bash
lsblk -f
sudo cryptsetup luksDump /dev/sdX
```

---

# Common Mistakes

## "Linux is secure by default"

A distribution provides a base, not a policy tailored to every environment.

## "Firewall is enough"

It does not protect against all application attacks, compromised accounts, or internal abuse.

## "If the disk is encrypted, data is protected"

Only in specific scenarios. On a running and unlocked machine, authorized processes can read the data.

## "SELinux blocks my application, so I disable it"

The refusal may reveal a bad policy or unexpected application behavior. Diagnose before disabling.

## "I use Docker, so the process is isolated"

The isolation level depends on configuration, privileges, and the shared kernel.

## "I changed SSH port, so attacks are avoided"

This mainly reduces noise from the simplest bots.

## "Fail2ban replaces strong authentication"

No. It can reduce certain repetitive attacks but does not protect against already compromised credentials.

## "A scanner shows nothing, so the server is secure"

A scanner only covers a known set of vulnerabilities and misconfigurations.

## "The LLM gave me the command, so it must be good"

A model output is a suggestion, not proof of safety or system suitability.

---

# Reference Resources

## Linux and Kernel

- Linux kernel official documentation — Security: https://docs.kernel.org/security/
- Landlock — kernel documentation: https://docs.kernel.org/userspace-api/landlock.html
- seccomp: https://docs.kernel.org/userspace-api/seccomp_filter.html

## systemd

- `systemd-analyze`: https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html
- `systemd.exec`: https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html

## OpenSSH

- OpenSSH project: https://www.openssh.com/
- Manual pages: https://www.openssh.com/manual.html
- Security advisories: https://www.openssh.com/security.html

## Encryption

- cryptsetup/LUKS: https://gitlab.com/cryptsetup/cryptsetup
- Ubuntu encryption documentation: https://documentation.ubuntu.com/security/security-features/storage/
- fscrypt: https://github.com/google/fscrypt

## Firewall

- nftables: https://wiki.nftables.org/
- Netfilter: https://www.netfilter.org/

## AppArmor and SELinux

- AppArmor: https://apparmor.net/
- SELinux Project: https://selinuxproject.org/

## Containers

- Docker security: https://docs.docker.com/engine/security/
- Kubernetes security: https://kubernetes.io/docs/concepts/security/

## Repositories

- ANSSI — guides and recommendations: https://cyber.gouv.fr/publications
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks

# Conclusion

Securing Linux does not mean accumulating hardening options. A robust strategy follows a simple logic:

1. **understand what needs to be protected**;
2. **reduce what is exposed**;
3. **grant the minimum privileges**;
4. **isolate components**;
5. **protect data and secrets**;
6. **log what matters**;
7. **detect deviations**;
8. **prepare for recovery and restoration**.

A good security system is also a **maintainable** one: its rules are understandable, versioned, tested, and reviewed regularly.
