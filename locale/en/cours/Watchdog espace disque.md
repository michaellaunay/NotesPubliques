---
schema_version: 1
uid: 01M02EX5CB59GV7FAP9APH7419
titre: Disk Space Watchdog
aliases:
- Surveillance espace disque Linux
- Disk watchdog
- Supervision capacité disque
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- supervision
- bash
- systemd
- stockage
resume: 'Practical course on monitoring the capacity of Linux file systems: blocks, available space, inodes, robust Bash script, logging, systemd.timer, diagnosis of saturation causes, alerts and Prometheus/node_exporter integration.'
niveau: intermediaire
prerequis:
- '[[GNULinux]]'
- '[[Initialisation système et des services]]'
- '[[Sécurité avancée sous Linux]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2023-05-10
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5CBWW4RPBXNRV2M8Q6D
empreinte_source: 3a11786a6c1c980d6972c8bc60aa363a
---

> [!info] GNU/Linux Book
> This course is included in the book [[GNU Linux — Sommaire]] — chapter [[GNU Linux — 12 — Disques, systèmes de fichiers, RAID et LVM|12]].

> [!info] Refactoring
> Course developed on August 31, 2026 (approximately 306 to 6,976 words, complete replacement of previous text) verified on the same day: diagram, titles, links, and dated statements checked. The previous version remains in the git history of the repository. Specific elements from the old version are kept in an appendix at the end of the note.

# Monitoring Disk Space on GNU/Linux

> [!abstract] Objective
> Learn to detect **before a failure** when a file system lacks capacity, distinguish between a saturation in **blocks** and a saturation in **inodes**, properly automate checks with `systemd`, diagnose the cause of abnormal growth, and decide when to move from a simple local watchdog to a full monitoring platform.

See also: [[GNULinux]], [[Initialisation système et des services]], [[Sécurité avancée sous Linux]], [[Postfix]], [[Docker]], [[proc]].

> [!important] Core Idea
> "The disk is full" is too vague a statement. A service may stop writing because:
>
> - the file system has almost no blocks available;
> - it has no inodes available;
> - a quota has been reached;
> - the underlying LVM/ZFS/Btrfs/thin-provisioning pool is saturated;
> - a deleted file is still open by a process;
> - the physical storage is in error while the logical capacity appears correct.
>
> A useful watchdog must therefore monitor **more than just a percentage**.

# 1. Why Monitor Capacity

A saturated file system can cause very different effects depending on its role:

- failure of log writes;
- inability to create temporary files;
- failure of a database;
- rejection of emails in a queue;
- failure of a package update;
- application corruption if the software handles `ENOSPC` poorly;
- inability to open a session;
- blocking of a container;
- unavailability of a service;
- inability to run logs or backups.

On a server, the goal is therefore not to be notified **when the volume is already full**, but early enough to take action.

## 1.1 Capacity and Health Are Two Different Topics

**Capacity** answers the question:

> How much logical space remains in the file system?

**Health** answers rather:

> Are the SSD, NVMe, disk, RAID, or storage pool functioning correctly?

`df` primarily monitors the first topic. It does not replace:
- SMART;
- NVMe information;
- RAID monitoring;
- LVM thin monitoring;
- ZFS or Btrfs specific tools;
- metrics from a SAN array or cloud storage.

# 2. Essential Concepts

## 2.1 File Systems and Mount Points

A physical disk is not necessarily equivalent to a file system.

A machine can contain:

```text
SSD /dev/nvme0n1
└── partition /dev/nvme0n1p3
    └── volume physique LVM
        └── groupe de volumes vg0
            ├── volume logique root
            │   └── ext4 monté sur /
            └── volume logique var
                └── ext4 monté sur /var
```

To see the devices:

```bash
lsblk
```

To see file systems and their mount points:

```bash
findmnt
```

For an enhanced view:

```bash
lsblk -f
```

> [!tip]
> For a **capacity** alert, we generally reason in terms of **mounted file system**, not just physical disk.

## 2.2 Blocks

File data occupies blocks in a file system.

When the available block space becomes insufficient, new writes eventually fail.

The basic command is:

```bash
df -h
```

Example:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/vg0/root    40G   28G   10G  74% /
/dev/vg0/var     20G   16G  3.0G  85% /var
```

`-h` displays human-readable units.

## 2.3 Available Space and Reserved Blocks

On some file systems, particularly ext4, part of the space may be reserved for administration or system operation.

It is therefore normal that:

```text
Used + Avail
```

does not always exactly match:

```text
Size
```

For monitoring a non-privileged service, the **Avail** column is particularly important: it represents the space that regular processes can actually use.

Display values in bytes:

```bash
df -B1 /
```

Display only useful fields:

```bash
df -B1 --output=size,used,avail,pcent,target /
```

## 2.4 Inodes

A file system can still have gigabytes of free space while being unable to create a new file if it has run out of inodes.

An inode contains the metadata necessary to represent a file system object.

Display their consumption:

```bash
df -i
```

Example:

```text
Filesystem      Inodes   IUsed   IFree IUse% Mounted on
/dev/vg0/root   2621440  180000 2441440    7% /
/dev/vg0/var    1310720 1240000   70720   95% /var
```

Here `/var` is almost out of space **even though its blocks are not yet full**.

Display inode fields directly with GNU `df`:

```bash
df --output=itotal,iused,iavail,ipcent,target /var
```

> [!warning]
> A watchdog that only monitors `Use%` might miss an inode saturation.

# 3. `df`, `du`, and `stat` do not answer the same question

## 3.1 `df`

`df` asks the file system for its overall status.

```bash
df -h /
```

Question addressed:

> What is the capacity of the file system containing `/`?

## 3.2 `du`

`du` sums the space allocated to visible files in a directory tree.

```bash
du -sh /var/log
```

Question addressed:

> How much space do the files accessible under `/var/log` occupy?

The two results can differ.

## 3.3 `stat`

Use `stat` to display information about a file or filesystem.

```bash
stat /
```

or:

```bash
stat -f /
```

It is useful in specialized scripts, but `df` remains generally more readable for capacity checks.

# 4. Why a single threshold of 70% is insufficient

The old version of this course sent an email at 70% usage.

This rule is too simplistic.

Consider two volumes:

| Volume | Capacity | Usage | Approximate Free |
|---|---:|---:|---:|
| A | 10 GiB | 80% | 2 GiB |
| B | 10 TiB | 80% | 2 TiB |

The same percentage does not represent the same urgency.

Conversely, a small critical volume may require an alert well before 90%.

## 4.1 Use multiple criteria

A reasonable policy combines, for example:

- percentage of used blocks;
- percentage of used inodes;
- absolute free space;
- role of the file system;
- growth rate;
- estimated time until saturation.

Educational example:

```text
warning : blocs >= 80 %
critical: blocs >= 90 %
warning : inodes >= 80 %
critical: inodes >= 90 %
critical: moins de 1 Gio disponible
```

These values **are not universal**.

## 4.2 Adapt thresholds to the role

For `/var/lib/postgresql`, rapid growth may require more margin.

For an archive volume of several tens of terabytes, a threshold expressed solely as a percentage may generate alerts too early.

For `/boot`, an absolute threshold of 1 GiB would be absurd if the total volume is only a few gigabytes.

> [!important]
> Thresholds are an **operational policy**, not a mathematical truth.

# 5. Quick manual checks

## 5.1 Root file system

```bash
df -h /
```

## 5.2 All file systems

```bash
df -h
```

## 5.3 Local file systems only

```bash
df -hl
```

This avoids blocking or slowing down a command due to certain network mounts.

## 5.4 Inodes

```bash
df -ih
```

## 5.5 File system type

```bash
df -hT
```

or:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

## 5.6 Summary view of a specific point

```bash
df -h /var

df -i /var
```

# 6. Writing a robust Bash watchdog

We will build a script that:

1. accepts one or more paths to monitor;
2. asks `df` for the corresponding file system;
3. checks blocks;
4. checks inodes;
5. checks absolute free space;
6. writes to the system log;
7. returns a status code usable by `systemd` or another supervisor.

## 6.1 Return codes

We will use:

```text
0 = OK
1 = WARNING
2 = CRITICAL ou erreur de contrôle
```

This convention is simple and close to many monitoring systems.

## 6.2 The script

Create:

```text
/usr/local/sbin/disk-watchdog
```

with:

```bash
#!/usr/bin/env bash
set -uo pipefail

WARN_PERCENT="${WARN_PERCENT:-80}"
CRIT_PERCENT="${CRIT_PERCENT:-90}"
WARN_INODE_PERCENT="${WARN_INODE_PERCENT:-80}"
CRIT_INODE_PERCENT="${CRIT_INODE_PERCENT:-90}"
MIN_FREE_MIB="${MIN_FREE_MIB:-1024}"
TAG="${TAG:-disk-watchdog}"

is_uint() {
    [[ "$1" =~ ^[0-9]+$ ]]
}

validate_thresholds() {
    local value
    for value in \
        "$WARN_PERCENT" \
        "$CRIT_PERCENT" \
        "$WARN_INODE_PERCENT" \
        "$CRIT_INODE_PERCENT" \
        "$MIN_FREE_MIB"
    do
        if ! is_uint "$value"; then
            printf 'Configuration invalide : %q n est pas un entier positif\n' "$value" >&2
            exit 2
        fi
    done

    if (( WARN_PERCENT > CRIT_PERCENT )); then
        echo "WARN_PERCENT doit être <= CRIT_PERCENT" >&2
        exit 2
    fi

    if (( WARN_INODE_PERCENT > CRIT_INODE_PERCENT )); then
        echo "WARN_INODE_PERCENT doit être <= CRIT_INODE_PERCENT" >&2
        exit 2
    fi
}

emit() {
    local priority="$1"
    shift
    printf '%s\n' "$*"
    logger --priority "user.${priority}" --tag "$TAG" -- "$*"
}

validate_thresholds

if (( $# == 0 )); then
    set -- /
fi

host="$(hostname -f 2>/dev/null || hostname)"
global_status=0

for path in "$@"; do
    if [[ ! -e "$path" ]]; then
        emit err "host=$host state=CRITICAL path=$path reason=path-not-found"
        global_status=2
        continue
    fi

    if ! block_line="$(
        df -B1 --output=size,used,avail,pcent,target -- "$path" | tail -n 1
    )"; then
        emit err "host=$host state=CRITICAL path=$path reason=df-failed"
        global_status=2
        continue
    fi

    read -r size used avail pcent target <<< "$block_line"
    block_percent="${pcent%%%}"

    if ! inode_line="$(
        df --output=itotal,iused,iavail,ipcent,target -- "$path" | tail -n 1
    )"; then
        emit err "host=$host state=CRITICAL path=$path reason=df-inode-failed"
        global_status=2
        continue
    fi

    read -r itotal iused iavail ipcent inode_target <<< "$inode_line"

    if [[ "$ipcent" == "-" ]]; then
        inode_percent=-1
    else
        inode_percent="${ipcent%%%}"
    fi

    if ! is_uint "$size" || \
       ! is_uint "$used" || \
       ! is_uint "$avail" || \
       ! is_uint "$block_percent"; then
        emit err "host=$host state=CRITICAL path=$path reason=unexpected-df-output"
        global_status=2
        continue
    fi

    free_mib=$(( avail / 1024 / 1024 ))
    local_status=0
    state="OK"
    priority="info"

    if (( block_percent >= CRIT_PERCENT )); then
        local_status=2
    fi

    if (( inode_percent >= 0 && inode_percent >= CRIT_INODE_PERCENT )); then
        local_status=2
    fi

    if (( MIN_FREE_MIB > 0 && free_mib < MIN_FREE_MIB )); then
        local_status=2
    fi

    if (( local_status < 2 && block_percent >= WARN_PERCENT )); then
        local_status=1
    fi

    if (( local_status < 2 && inode_percent >= 0 && inode_percent >= WARN_INODE_PERCENT )); then
        local_status=1
    fi

    case "$local_status" in
        0)
            state="OK"
            priority="info"
            ;;
        1)
            state="WARNING"
            priority="warning"
            ;;
        2)
            state="CRITICAL"
            priority="crit"
            ;;
    esac

    emit "$priority" \
        "host=$host state=$state target=$target blocks=${block_percent}% free_mib=$free_mib inodes=${inode_percent}%"

    if (( local_status > global_status )); then
        global_status="$local_status"
    fi
done

exit "$global_status"
```

Make it executable:

```bash
sudo chmod 0755 /usr/local/sbin/disk-watchdog
```

## 6.3 Why `set -e` is not used here

The script uses:

```bash
set -uo pipefail
```

but not `set -e`.

The watchdog wants to be able to:

- handle multiple paths;
- record an error on one of them;
- then continue monitoring the remaining ones.

Blindly using `set -e` can make this type of script less predictable.

## 6.4 Why not parse `df -h`

`df -h` is designed for human readability.

The script explicitly asks for:

```bash
df -B1 --output=size,used,avail,pcent,target
```

The units are then controlled and the requested columns are explicitly specified.

> [!note]
> `--output` is a GNU Coreutils extension. This script targets a standard GNU/Linux system. For a strictly POSIX script or one intended for BSD/macOS, the parsing strategy must be adapted.

# 7. Configuration without modifying the script

Thresholds can be provided via the environment.

For example, create:

```text
/etc/default/disk-watchdog
```

with:

```bash
WARN_PERCENT=80
CRIT_PERCENT=90
WARN_INODE_PERCENT=80
CRIT_INODE_PERCENT=90
MIN_FREE_MIB=1024
TAG=disk-watchdog
```

Protect the file if it will later contain sensitive information:

```bash
sudo chown root:root /etc/default/disk-watchdog
sudo chmod 0644 /etc/default/disk-watchdog
```

Here the file does not contain any secrets.

## 7.1 Manual testing

```bash
sudo env \
    WARN_PERCENT=80 \
    CRIT_PERCENT=90 \
    WARN_INODE_PERCENT=80 \
    CRIT_INODE_PERCENT=90 \
    MIN_FREE_MIB=1024 \
    /usr/local/sbin/disk-watchdog / /var
```

Display the return code:

```bash
echo $?
```

# 8. Log instead of hardcoding email sending in the script

The old version directly did:

```bash
echo "$MESSAGE" | mail -s "$SUBJECT" "$EMAIL"
```

This mixed multiple responsibilities:

```text
mesurer
+ décider de l'état
+ formater une alerte
+ envoyer un courriel
```

It's better to separate:

```text
watchdog
   │
   ├── mesure
   ├── décision
   └── journalisation + code de retour
                  │
                  ▼
       mécanisme de notification
```

The script uses:

```bash
logger
```

Messages are therefore recoverable in the log:

```bash
journalctl -t disk-watchdog
```

Last messages:

```bash
journalctl -t disk-watchdog -n 50 --no-pager
```

Real-time monitoring:

```bash
journalctl -f -t disk-watchdog
```

# 9. Run the watchdog with systemd

For a modern machine using systemd, a `.service` associated with a `.timer` is often more interesting than a cron job:

- integrated logging;
- visible status;
- explicit dependencies;
- privilege control;
- unit hardening;
- history via `journalctl`;
- inspection with `systemctl list-timers`.

## 9.1 Service

Create:

```text
/etc/systemd/system/disk-watchdog.service
```

```ini
[Unit]
Description=Surveillance de la capacité des systèmes de fichiers
Documentation=man:df(1)

[Service]
Type=oneshot
EnvironmentFile=-/etc/default/disk-watchdog
ExecStart=/usr/local/sbin/disk-watchdog / /var

# WARNING=1 est considéré comme un résultat acceptable.
# CRITICAL=2 continue à faire échouer l'unité.
SuccessExitStatus=1

NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=read-only
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
RestrictAddressFamilies=AF_UNIX
```

> [!note]
> Adjust the `ExecStart` line to match the mount points that actually make sense on the machine.

## 9.2 Monotonic timer

Create:

```text
/etc/systemd/system/disk-watchdog.timer
```

```ini
[Unit]
Description=Contrôle périodique de l'espace disque

[Timer]
OnBootSec=5min
OnUnitActiveSec=15min
AccuracySec=1min
RandomizedDelaySec=30s
Unit=disk-watchdog.service

[Install]
WantedBy=timers.target
```

This timer:

- runs an initial check a few minutes after boot;
- then restarts the service approximately every fifteen minutes;
- adds a small offset to avoid many machines running the same task simultaneously.

## 9.3 Verify the units

Before activation:

```bash
sudo systemd-analyze verify \
    /etc/systemd/system/disk-watchdog.service \
    /etc/systemd/system/disk-watchdog.timer
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the timer:

```bash
sudo systemctl enable --now disk-watchdog.timer
```

## 9.4 Control the timer

```bash
systemctl status disk-watchdog.timer
```

```bash
systemctl list-timers disk-watchdog.timer
```

## 9.5 Manually trigger the service

```bash
sudo systemctl start disk-watchdog.service
```

Then:

```bash
systemctl status disk-watchdog.service
```

and:

```bash
journalctl -u disk-watchdog.service --no-pager
```

# 10. Monotonic timer or `OnCalendar=`?

The previous timer used:

```ini
OnBootSec=5min
OnUnitActiveSec=15min
```

These delays rely on a monotonic clock and are well-suited for simple periodic checks.

An alternative calendar-based approach is:

```ini
[Timer]
OnCalendar=*:0/15
Persistent=yes
RandomizedDelaySec=30s
```

Check an expression:

```bash
systemd-analyze calendar '*:0/15'
```

`Persistent=yes` is relevant with `OnCalendar=`: if an execution was missed because the timer was inactive, systemd can trigger the service upon return.

> [!important]
> `Persistent=` only affects timers based on `OnCalendar=`. It does not convert a monotonic timer into a persistent one.

For a capacity watchdog, catching up on all missed executions is generally unnecessary: **a check immediately after reboot is sufficient**.

# 11. And `cron`?

Cron remains perfectly usable.

For example:

```cron
*/15 * * * * /usr/local/sbin/disk-watchdog / /var
```

But on a systemd machine, the timer provides better integration with the rest of system administration.

Simplified comparison:

| Need | cron | systemd timer |
|---|---:|---:|
| periodic scheduling | yes | yes |
| native systemd logging | indirect | yes |
| unit dependencies | no | yes |
| process hardening | limited | yes |
| inspection of next executions | limited | `systemctl list-timers` |
| relative to boot triggering | possible but less natural | native |
| calendar-based catch-up | tool-dependent | `Persistent=` |

# 12. Add a notification

The core of the watchdog should not rely on a single alert channel.

You can connect:

- an email;
- a monitoring server;
- Prometheus/Alertmanager;
- an on-call tool;
- an internal webhook;
- a centralized logging platform.

## 12.1 Local Email Notification

If an MTA or SMTP relay is properly configured, you can create a separate mechanism.

For example, add to the `[Unit]` section of `disk-watchdog.service`:

```ini
OnFailure=disk-watchdog-alert@%n.service
```

Then create:

```text
/etc/systemd/system/disk-watchdog-alert@.service
```

```ini
[Unit]
Description=Alerte après échec de %i

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/disk-watchdog-alert %i
```

The alert script can retrieve the latest logs from the unit and forward them to the chosen channel.

Minimal example using `mail`:

```bash
#!/usr/bin/env bash
set -euo pipefail

unit="${1:?Nom de l'unité manquant}"
recipient="admin@example.net"
host="$(hostname -f 2>/dev/null || hostname)"

journalctl -u "$unit" -n 30 --no-pager \
    | mail -s "[$host] $unit en état critique" "$recipient"
```

> [!warning]
> The presence of the `mail` command does not mean the server can actually send messages to the Internet. A local MTA or properly configured relay is required. See [[Postfix]].

## 12.2 Do Not Place Secret Tokens in Command Lines

An API token webhook should not be written in plain text in:

```ini
ExecStart=/usr/bin/curl https://service.example/token-secret/...
```

Process arguments can be observable by other administrative mechanisms.

Prefer:

- a protected configuration file;
- a systemd credential;
- a secrets manager;
- a native integration with the monitoring tool.

# 13. Diagnosing a Filling Filesystem

A useful alert should be followed by a diagnosis.

## 13.1 First Identify the Filesystem

```bash
findmnt /var
```

or:

```bash
df -hT /var
```

## 13.2 Identify Large Directories Without Changing Filesystems

For the root:

```bash
sudo du -x -h --max-depth=1 / 2>/dev/null | sort -h
```

For `/var`:

```bash
sudo du -x -h --max-depth=1 /var 2>/dev/null | sort -h
```

`-x` prevents traversing other mounted filesystems in the tree.

Then proceed step by step:

```bash
sudo du -x -h --max-depth=1 /var/lib 2>/dev/null | sort -h
```

## 13.3 Use `ncdu`

For interactive exploration:

```bash
sudo apt install ncdu
sudo ncdu -x /
```

Do not delete any file whose purpose is not understood.

# 14. Classic Case: Deleted File Still Open

Under Unix, deleting a file's name does not necessarily free its blocks immediately.

If a process still holds an open descriptor to the file, the data remains occupied until the last descriptor is closed.

Typical symptom:

```text
df : disque presque plein
du : beaucoup moins d'espace visible
```

Search for deleted files still open:

```bash
sudo lsof +L1
```

or:

```bash
sudo lsof | grep '(deleted)'
```

Conceptual example:

```text
processus  PID  user  ...  /var/log/app.log (deleted)
```

The correct fix depends on the service.

Often you need to:

- ask the program to reopen its logs;
- perform a proper log rotation;
- restart the service cleanly if necessary.

> [!danger]
> Do not kill a production process solely to free space without understanding the consequences.

# 15. systemd Logs

Display the size occupied by the journal:

```bash
journalctl --disk-usage
```

Clean while keeping a maximum size:

```bash
sudo journalctl --vacuum-size=500M
```

Clean while keeping a duration:

```bash
sudo journalctl --vacuum-time=14d
```

These commands are useful for one-time interventions.

Sustainable policies are configured in:

```text
/etc/systemd/journald.conf
```

or preferably in a drop-in:

```text
/etc/systemd/journald.conf.d/
```

For example:

```ini
[Journal]
SystemMaxUse=1G
```

After modification, check the documentation for the installed version:

```bash
man journald.conf
```

# 16. Traditional Logs and logrotate

List important files:

```bash
sudo du -ah /var/log | sort -h | tail -n 30
```

Inspect the configuration:

```bash
ls -l /etc/logrotate.conf /etc/logrotate.d/
```

Force only a debug-mode test:

```bash
sudo logrotate --debug /etc/logrotate.conf
```

> [!warning]
> Do not confuse the `--debug` mode, which simulates actions, with a real forced rotation.

# 17. Docker and Containers

Container images, layers, volumes, and logs can quickly consume `/var`.

Summary view:

```bash
docker system df
```

Detailed view:

```bash
docker system df -v
```

List volumes:

```bash
docker volume ls
```

> [!danger]
> Avoid blindly using:
>
> ```bash
> docker system prune -a --volumes
> ```
>
> This command can delete useful data or artifacts. Precisely identify what can be safely removed before cleaning.

Container JSON logs can also grow significantly if no rotation is configured.

# 18. Inodes: Diagnosing a File Count Explosion

If:

```bash
df -i /var
```

shows saturation, look for areas containing an enormous number of files.

First approach:

```bash
sudo find /var -xdev -type f -printf '%h\n' \
    | sort \
    | uniq -c \
    | sort -n \
    | tail -n 30
```

This command can be costly on a very large file system.

Common other causes:

- poorly bounded cache;
- message queues;
- millions of small session files;
- extraction of a pathological archive;
- application spool;
- uncleaned temporary directories.

# 19. Find Large Files

This example finds files larger than 1 GiB on the root filesystem.

```bash
sudo find / -xdev -type f -size +1G -printf '%s %p\n' 2>/dev/null \
    | sort -n
```

Readable version with `numfmt`:

```bash
sudo find / -xdev -type f -size +1G -printf '%s %p\0' 2>/dev/null \
    | sort -z -n \
    | while IFS= read -r -d '' line; do
        size="${line%% *}"
        path="${line#* }"
        printf '%8s  %s\n' "$(numfmt --to=iec "$size")" "$path"
      done
```

> [!note]
> On large servers, a full `find` can be I/O intensive. Use monitoring tools, available indexes, or first target suspect directories.

# 20. When `du` and `df` Disagree

Possible causes:

1. deleted files still open;
2. reserved blocks;
3. hidden files under a mount point;
4. snapshots;
5. file system specific behavior;
6. sparse files and differences between apparent size and actually allocated blocks;
7. compression/deduplication mechanisms;
8. container or mount namespace.

## 20.1 Apparent Size vs. Actual Usage

Display logical size:

```bash
du -h --apparent-size fichier
```

Compare to actually consumed blocks:

```bash
du -h fichier
```

A sparse file can have a very large apparent size without consuming as many blocks.

# 21. Also Monitor the Storage Layer

Capacity watchdog alone is insufficient.

## 21.1 SMART

Install:

```bash
sudo apt install smartmontools
```

Identify disks:

```bash
lsblk -d -o NAME,MODEL,SERIAL,SIZE,TRAN
```

Query a compatible disk:

```bash
sudo smartctl -a /dev/sda
```

For NVMe, depending on the stack used:

```bash
sudo smartctl -a /dev/nvme0
```

`smartmontools` also provides `smartd`, intended for regular monitoring.

> [!important]
> SMART is not a guarantee that a disk won't fail. It provides additional indicators; it does not replace redundancy or backups.

## 21.2 NVMe CLI

On a system using NVMe tools:

```bash
sudo apt install nvme-cli
```

Then, for example:

```bash
sudo nvme list
sudo nvme smart-log /dev/nvme0
```

## 21.3 RAID

For a Linux software RAID:

```bash
cat /proc/mdstat
```

And as needed:

```bash
sudo mdadm --detail /dev/md0
```

File system capacity may appear normal while a RAID member is already failed.

# 22. LVM thin, ZFS, and Btrfs

Modern systems may have multiple capacity layers.

## 22.1 LVM

```bash
pvs
vgs
lvs
```

For thin provisioning, particularly monitor the **data and metadata** percentages of the thin pool.

Thin pool saturation is different from a simple high `df` in the guest file system.

## 22.2 Btrfs

`df` alone does not explain Btrfs internal distribution.

Also use:

```bash
sudo btrfs filesystem usage /
```

And as needed:

```bash
sudo btrfs filesystem df /
```

## 22.3 ZFS

Use ZFS tools:

```bash
zpool list
zpool status
zfs list
```

Snapshots can retain blocks even after common files are deleted.

> [!important]
> With these technologies, proper alerting combines the file system view with the **underlying pool** view.

# 23. Limitations of a Local Watchdog

The Bash script suits well for:

- an isolated machine;
- a lab;
- complementary protection;
- a simple server;
- a backup check.

It becomes less suitable when wanting to:

- monitor tens or hundreds of machines;
- keep history;
- visualize trends;
- predict saturation;
- deduplicate alerts;
- define silence periods;
- route alerts to multiple teams;
- calculate SLOs;
- correlate storage, CPU, memory, and applications.

In such cases, a metrics and alerting system is required.

# 24. Prometheus and node_exporter

`node_exporter` exposes Linux system metrics, including those from the `filesystem` collector.

Important metrics include:

```text
node_filesystem_size_bytes
node_filesystem_free_bytes
node_filesystem_avail_bytes
node_filesystem_files
node_filesystem_files_free
node_filesystem_readonly
```

`avail_bytes` represents space available to non-privileged users and is generally more relevant than `free_bytes` for application alerts.

## 24.1 Percentage of Used Space

A common expression is:

```promql
100 * (
  1 - node_filesystem_avail_bytes
      / node_filesystem_size_bytes
)
```

It is necessary to filter out filesystems that are irrelevant to the alert.

Conceptual example:

```promql
100 * (
  1 - node_filesystem_avail_bytes{
        fstype!~"tmpfs|overlay|squashfs"
      }
      / node_filesystem_size_bytes{
        fstype!~"tmpfs|overlay|squashfs"
      }
) > 85
```

Exact filters must match the environment.

## 24.2 Percentage of Inodes Consumed

```promql
100 * (
  1 - node_filesystem_files_free
      / node_filesystem_files
)
```

Avoid series where the total number of inodes is zero or irrelevant.

## 24.3 Read-Only Filesystems

```promql
node_filesystem_readonly == 1
```

A filesystem suddenly becoming read-only can be far more critical than a simple capacity issue.

# 25. Prometheus Rules Example

Educational example:

```yaml
groups:
  - name: filesystem
    rules:
      - alert: FilesystemSpaceWarning
        expr: |
          100 * (
            1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"}
                / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs"}
          ) > 80
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Espace disque élevé sur {{ $labels.instance }}"

      - alert: FilesystemSpaceCritical
        expr: |
          100 * (
            1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"}
                / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs"}
          ) > 90
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Espace disque critique sur {{ $labels.instance }}"
```

`for:` avoids triggering an alert immediately due to a very short spike.

> [!warning]
> Labels and exclusions must be adapted to the metrics actually produced. Test expressions in Prometheus before using them in production.

# 26. Predicting Saturation

Centralized monitoring can go beyond fixed thresholds.

Prometheus, for example, provides `predict_linear()`.

Conceptual example:

```promql
predict_linear(
  node_filesystem_avail_bytes[6h],
  24 * 3600
) < 0
```

The idea is:

> If the observed trend over the last six hours continues, will available space become negative within the next 24 hours?

This prediction is useful for relatively steady growth.

It can be misleading in the presence of:

- large temporary files;
- log rotation;
- cyclic backups;
- periodic snapshots;
- highly irregular load.

Therefore, a predictive alert does not replace safety thresholds.

# 27. Avoiding Pseudo-Filesystems

A Linux machine exposes many filesystems that do not correspond to a standard persistent volume:

- `proc`;
- `sysfs`;
- `tmpfs`;
- `devtmpfs`;
- `cgroup2`;
- `overlay` depending on the environment;
- container mounts.

It is necessary to decide which ones have operational relevance.

For manual control limited to local systems:

```bash
df -l
```

For node_exporter, the filesystem collector offers filters for filesystem types and mount points.

> [!tip]
> Do not blindly copy an exclusion regex found on the internet. Relevant mount points depend on the host, containers, Kubernetes, NFS usage, and the distribution.

# 28. Containers and Mount Namespaces

Within a container, the view of `df` may differ from that of the host.

It is necessary to ask:

> Where is the watchdog running, and which mount namespace is it observing?

A watchdog running inside a container does not automatically see all filesystems of the host.

For node_exporter running in a container to monitor the host, the official documentation describes a configuration where the host root is mounted read-only and provided via `--path.rootfs`.

This is a case where understanding [[Les namespaces Linux|Linux namespaces]] is essential.

# 29. Watchdog Security

A capacity controller typically does not need elevated privileges to read `df`.

The principle to follow is:

> grant the service only the rights it needs.

The proposed service uses several systemd protections:

```ini
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=read-only
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
```

Display the security score of a unit:

```bash
systemd-analyze security disk-watchdog.service
```

This score is a **helpful tool**, not a security guarantee.

## 29.1 Avoid root if Possible

The control script itself can usually run with a non-privileged user.

However, some directory structures or diagnostic methods (`du`, `lsof`, SMART, RAID) require additional privileges.

Do not grant these privileges to the watchdog simply because diagnostic tools need them.

# 30. Do Not Automate Data Deletion Without a Clear Policy

A very bad response to an alert would be:

```bash
rm -rf /var/log/*
```

or:

```bash
docker system prune -af --volumes
```

A watchdog should not arbitrarily delete data to make an alert disappear.

An automated action is acceptable only if:

- data is explicitly disposable;
- retention period is defined;
- procedure is tested;
- errors are handled;
- action is observable;
- it does not mask the root cause.

Examples of better-suited mechanisms:

- `logrotate`;
- `systemd-tmpfiles`;
- journald retention policy;
- application retention policy;
- documented cache expiration.

# 31. Test Without Filling the Actual Disk

Do not test a watchdog by intentionally filling `/` on a critical machine.

A pedagogical method consists of creating a small filesystem within a sparse file.

## 31.1 Create a Test Image

```bash
truncate -s 256M /tmp/watchdog-test.img
```

Create an ext4:

```bash
sudo mkfs.ext4 -F /tmp/watchdog-test.img
```

Create the mount point:

```bash
sudo mkdir -p /mnt/watchdog-test
```

Mount:

```bash
sudo mount -o loop /tmp/watchdog-test.img /mnt/watchdog-test
```

Verify:

```bash
df -h /mnt/watchdog-test
```

## 31.2 Gradually Fill the Disk

For example, create a 150 MiB file:

```bash
sudo dd if=/dev/zero \
    of=/mnt/watchdog-test/blob.bin \
    bs=1M count=150 status=progress
```

Run the watchdog with a low threshold:

```bash
sudo env \
    WARN_PERCENT=40 \
    CRIT_PERCENT=60 \
    MIN_FREE_MIB=0 \
    /usr/local/sbin/disk-watchdog /mnt/watchdog-test
```

Observe:

```bash
echo $?
```

and:

```bash
journalctl -t disk-watchdog -n 20 --no-pager
```

## 31.3 Clean Up the Lab

```bash
sudo umount /mnt/watchdog-test
sudo rmdir /mnt/watchdog-test
rm /tmp/watchdog-test.img
```

> [!danger]
> Always verify the mount point before running `rm`, `dd`, `mkfs`, or unmounting. A device or path error can destroy data.

# 32. Test the systemd Timer

After installation:

```bash
systemctl list-timers disk-watchdog.timer
```

Trigger the service:

```bash
sudo systemctl start disk-watchdog.service
```

Observe:

```bash
journalctl -u disk-watchdog.service -n 50 --no-pager
```

Check the logs produced by `logger`:

```bash
journalctl -t disk-watchdog -n 50 --no-pager
```

# 33. Watchdog Troubleshooting

## 33.1 The Script Works Manually but Not with systemd

Inspect:

```bash
systemctl status disk-watchdog.service
```

```bash
journalctl -u disk-watchdog.service -b --no-pager
```

Common causes:

- incorrect path in `ExecStart=`;
- script not executable;
- invalid `/etc/default/disk-watchdog` file;
- overly restrictive systemd protection;
- command used with a relative path;
- missing dependency.

## 33.2 The Timer Does Not Appear

```bash
systemctl status disk-watchdog.timer
```

```bash
systemctl list-timers --all
```

Then:

```bash
systemctl is-enabled disk-watchdog.timer
```

## 33.3 Thresholds Seem Inconsistent

Compare directly:

```bash
df -B1 --output=size,used,avail,pcent,target /
```

and:

```bash
df --output=itotal,iused,iavail,ipcent,target /
```

Also verify:

```bash
cat /etc/default/disk-watchdog
```

## 33.4 `df` Shows High Usage but No Large Files Are Visible

Test:

```bash
sudo lsof +L1
```

Then examine:

- snapshots;
- mount points;
- filesystems;
- containers;
- storage layers.

# 34. Production Diagnostic Method

When an alert arrives:

```text
1. Quel système de fichiers est concerné ?
            │
            ▼
2. Blocs, inodes ou espace absolu ?
            │
            ▼
3. La croissance est-elle réelle et récente ?
            │
            ▼
4. Quels répertoires / fichiers l'expliquent ?
            │
            ├── rien de visible -> lsof +L1 / snapshots / montage
            │
            ▼
5. Quelle application produit les données ?
            │
            ▼
6. Peut-on arrêter la croissance sans perte ?
            │
            ▼
7. Nettoyer selon une politique connue
            │
            ▼
8. Corriger la cause et la supervision
```

Do not start deleting files until you understand the purpose of the data.

# 35. Example: `/var` Usage

Assume an alert:

```text
host=web01 state=CRITICAL target=/var blocks=93% free_mib=620 inodes=17%
```

Immediately learn:

- the issue concerns blocks;
- not inodes;
- less than 1 GiB is available;
- the filesystem to examine is `/var`.

First step:

```bash
df -hT /var
```

Then:

```bash
sudo du -x -h --max-depth=1 /var 2>/dev/null | sort -h
```

If `/var/log` dominates:

```bash
journalctl --disk-usage
sudo du -x -h --max-depth=2 /var/log 2>/dev/null | sort -h | tail
```

If `/var/lib/docker` dominates:

```bash
docker system df -v
```

If `du` does not find the space:

```bash
sudo lsof +L1
```

# 36. Capacity vs. Throughput and Latency

A filesystem at 40% usage can still be unusable if storage is I/O saturated.

Capacity does not directly indicate:

- latency;
- IOPS;
- throughput;
- queue depth;
- I/O wait time;
- hardware errors.

Additional tools:

```bash
iostat
```

```bash
pidstat -d
```

```bash
vmstat
```

These tools answer different questions and should not be confused with `df`.

# 37. Quotas

A user may receive:

```text
Disk quota exceeded
```

while `df` still shows free space.

Depending on the system, check quotas using appropriate tools, for example:

```bash
quota
```

or for administration:

```bash
repquota
```

Quotas are an additional layer of limitation.

# 38. Monitoring Multiple Mount Points

Example:

```bash
/usr/local/sbin/disk-watchdog \
    / \
    /var \
    /srv \
    /home
```

The script retains the highest severity encountered.

Example:

```text
/      -> OK
/var   -> WARNING
/srv   -> CRITICAL
/home  -> OK
```

The final code will be:

```text
2
```

It is therefore usable by an external monitor.

# 39. Why Use Paths Rather Than Devices

The command:

```bash
df /var
```

automatically finds the filesystem containing `/var`.

This avoids hardcoding:

```text
/dev/sda2
```

or:

```text
/dev/mapper/vg0-var
```

The configuration remains more stable if the device name changes but the mount point stays the same.

# 40. Monitoring and Alerting Are Not the Same Thing

**Monitoring**:

```text
collecter + stocker + visualiser
```

**Alerting**:

```text
évaluer une condition + notifier
```

Example:

```text
node_exporter
     │
     ▼
Prometheus
     │
     ├── historique
     ├── requêtes
     └── règles
             │
             ▼
        Alertmanager
             │
             ├── mail
             ├── messagerie
             ├── astreinte
             └── silences / routage
```

Hardcoding a `mail` command directly in a script might suffice for a lab environment, but it does not replace this model at scale.

# 41. Production Checklist

Before declaring monitoring ready:

- [ ] Identify truly critical file systems;
- [ ] Define warning and critical thresholds;
- [ ] Account for inodes;
- [ ] Define an absolute margin if it makes sense;
- [ ] Manually test the script;
- [ ] Verify its return codes;
- [ ] Test units with `systemd-analyze verify`;
- [ ] Check the timer with `systemctl list-timers`;
- [ ] Centralize or retain logs;
- [ ] Verify the notification channel;
- [ ] Actually test an alert;
- [ ] Document the diagnostic procedure;
- [ ] Also monitor physical/storage pool;
- [ ] Check rotation/retention policy;
- [ ] Avoid any uncontrolled automatic deletion.

# 42. Lab 1 — Local Watchdog

## Objective

Create monitoring for `/` and `/var`.

## Required Work

1. Install `/usr/local/sbin/disk-watchdog`;
2. Create `/etc/default/disk-watchdog`;
3. Run the script manually;
4. Record block and inode values;
5. Trigger a WARNING with test thresholds;
6. Verify the return code;
7. Find the message with `journalctl`.

## Validation

The command:

```bash
journalctl -t disk-watchdog
```

should allow you to retrieve the checks.

# 43. Lab 2 — systemd Timer

## Objective

Automatically run the watchdog.

## Required Work

1. Create `disk-watchdog.service`;
2. Create `disk-watchdog.timer`;
3. Verify files with `systemd-analyze verify`;
4. Enable the timer;
5. Display its next execution;
6. Force a manual execution;
7. Find the logs;
8. Analyze security with `systemd-analyze security`.

# 44. Lab 3 — Saturation Lab

## Objective

Test without risking the system partition.

## Required Work

1. Create a 256 MiB image;
2. Create an ext4 file system;
3. Mount it via loop;
4. Observe `df` and `df -i`;
5. Gradually fill the volume;
6. Trigger WARNING then CRITICAL;
7. Delete the test file;
8. Observe the return to OK state;
9. Unmount and delete the lab.

# 45. Lab 4 — Diagnostics

The instructor prepares a file system where space is consumed by one of these causes:

- Large log file;
- Deleted file still open;
- Large number of small files;
- Docker data;
- Large systemd journal.

The student must determine:

1. The affected layer;
2. Blocks or inodes;
3. The cause;
4. A safe correction;
5. A sustainable prevention.

# 46. Review Questions

1. What is the difference between `df` and `du`?
2. Why is `df -i` important?
3. Why does 80% not have the same meaning on 10 GiB and 10 TiB?
4. What does `Avail` correspond to?
5. How to find a deleted file still open?
6. Why separate the watchdog from the mail sending mechanism?
7. What advantage does a systemd timer offer over cron?
8. In what case is `Persistent=yes` useful?
9. Why doesn't `df` suffice for LVM thin, ZFS, or Btrfs?
10. What is the difference between capacity and storage health?
11. What node_exporter metric provides available space for non-privileged processes?
12. Why is automatic data deletion dangerous?

# 47. Operational Summary

For an isolated server:

```text
df + df inodes
      │
      ▼
disk-watchdog
      │
      ├── journalctl
      └── code de retour
             │
             ▼
        systemd.timer
             │
             └── notification séparée
```

For a fleet:

```text
node_exporter
      │
      ▼
Prometheus
      │
      ├── espace
      ├── inodes
      ├── historique
      └── prédiction
             │
             ▼
        Alertmanager
```

Key points:

> [!summary]
> - Monitor **blocks and inodes**.
> - Also check the **absolute available space**.
> - Adjust thresholds based on the volume's role and size.
> - Use a `systemd.timer` for clean local integration.
> - Log before notifying.
> - Diagnose using `du`, `lsof`, journald, and storage tools.
> - Do not confuse capacity, performance, and hardware health.
> - For multiple machines, prefer centralized collection with history and alert rules.
> - Never automate destructive cleanup without an explicit policy.

# 48. References

## GNU Coreutils

Documentation for `df` and space usage:

- GNU Coreutils, `df invocation`;
- GNU Coreutils, chapter `File space usage`.

Local documentation:

```bash
man df
man du
man stat
```

## systemd

```bash
man systemd.timer
man systemd.time
man systemd.service
man systemd.exec
man systemd-analyze
```

Key points:

- `OnBootSec=` and `OnUnitActiveSec=` for monotonic timers;
- `OnCalendar=` for calendar-based scheduling;
- `Persistent=` for catching up missed calendar events;
- `RandomizedDelaySec=` to spread out triggers.

## Prometheus

Consult:

- Prometheus documentation;
- Official guide for monitoring a Linux host with node_exporter;
- Documentation for the `filesystem` collector of node_exporter.

## Storage Health

```bash
man smartctl
man smartd
```

And for NVMe:

```bash
man nvme
```

# Appendix — Original Script (2023)

> [!info] Appendix
> Initial version of this note: a minimal script `check_disk_usage.sh` run by cron, kept unchanged during the refactoring on August 31, 2026.

To create a bash script that sends an email when disk space usage reaches 70% or higher, follow the steps below:

1.  Open your preferred text editor and create a new file named `check_disk_usage.sh`.
    
2.  Copy and paste the following content into the `check_disk_usage.sh` file:
```bash
#!/bin/bash

# Paramètres
THRESHOLD=70
EMAIL="michaellaunay@ecreall.com"
HOSTNAME=$(hostname)

# Récupérer l'utilisation du disque
DISK_USAGE=$(df --output=pcent / | tail -1 | tr -dc '0-9')

# Vérifier si l'utilisation du disque est supérieure ou égale au seuil
if [ "$DISK_USAGE" -ge "$THRESHOLD" ]; then
  # Envoyer un e-mail d'alerte
  SUBJECT="[$HOSTNAME] Alerte d'espace disque: $DISK_USAGE% utilisé"
  MESSAGE="L'espace disque sur le serveur $HOSTNAME est utilisé à $DISK_USAGE%, ce qui dépasse le seuil d'alerte de $THRESHOLD%."
  echo "$MESSAGE" | mail -s "$SUBJECT" "$EMAIL"
fi

```

Make the script executable by running the following command:
```bash
chmod +x check_disk_usage.sh
```

Configure cron to run this script. Open the cron table editor with the following command:
```bash
crontab -e
```

Add the following line to run the script every hour (you can adjust the frequency as needed):
```bash
0 * * * * /chemin/vers/check_disk_usage.sh
```

Remember to replace `/chemin/vers/` with the absolute path to the `check_disk_usage.sh` file.

6.  Save and exit the editor. Cron is now configured to run the `check_disk_usage.sh` script every hour.

With this configuration, an email will be sent to `michaellaunay@ecreall.com` when disk usage exceeds 70%.
