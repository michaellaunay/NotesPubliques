---
schema_version: 1
uid: 01M02JG1VCD9T1TMDAZSDGBG08
titre: F-Droid and Termux
aliases:
- Termux
- F-Droid
- Linux sur Android
type: procedure
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- android
- termux
- logiciel-libre
- ligne-de-commande
resume: 'Procedure for installing a Linux development environment on Android in 2026: F-Droid (free app store, repositories, alternatives), Termux (official sources from F-Droid and GitHub, differences from the Google Play version, versions 0.118.3 and 0.119 beta), step-by-step installation, initial settings (pkg, storage, SSH, Python, git), TUR repository and code-server for VS Code, limitations of Android 12 to 16 and Google''s announced developer verification.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-18
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VCS6ME1Q0VWGXQGM2C
empreinte_source: d77545825061ebeb941a5f0e7f828474
---
# F-Droid and Termux

> [!abstract] Objective
> Transform an Android phone or tablet into a secondary Linux workstation without root access: install **F-Droid** (a free software app store), then **Termux** from an official source, configure the environment (packages, storage, SSH, Python, git), add an editor (VS Code via code-server), and understand the limitations imposed by Android.

> [!info] Procedure Status
> Verified on August 29, 2026, using Termux and F-Droid documentation: Termux 0.118.3 (May 2025) stable on F-Droid and GitHub, 0.119.0 beta; Google Play version distinct (2026.01.07); F-Droid client 1.23. The 2024 procedure required enabling developer mode, which is unnecessary for installing apps; this step has been removed.

See also: [[git]] (Chapter 26, Git on Android with Termux), [[Visual studio code]], [[Sécurité avancée sous Linux]], [[Python]].

# 1. F-Droid

**F-Droid** is a free software Android app store: the client, server, and approximately 3,800 apps are all free software, reproducibly built by the F-Droid team from source code, without user accounts, trackers, and with a list of *anti-features* (advertising, dependency on non-free services) displayed for each app.

- **Repositories**: the main repository, plus third-party repositories added in settings (IzzyOnDroid for binaries published by developers, project or organization repositories); this is F-Droid's **decentralization** mechanism.
- **F-Droid Basic**: a lightweight variant of the client, without proximity sharing, which manages automatic updates on Android 12+.
- **Obtainium** (available on F-Droid) installs and updates apps directly from their GitHub, GitLab, or website pages: useful when an app is published outside F-Droid.

> [!warning] Google's Developer Verification
> Google announced that starting in September 2026, initially in select countries, apps installed on certified Android devices must come from Google-verified developers, including outside the Play Store; F-Droid responded with an open letter (February 2026, *Keep Android Open*). Depending on implementation, installing unregistered free software apps could be blocked or limited: follow f-droid.org and keepandroidopen.org before equipping a fleet of devices.

# 2. Termux

**Termux** is a terminal emulator that installs a Linux environment in user space (recompiled libraries and tools for Android, path `/data/data/com.termux/files/usr`): bash or zsh, `pkg`/`apt` with over 1,000 packages (Python, Node.js, Git, SSH, GCC/Clang, Rust, Go, Vim, tmux…), without root. Extensions **Termux:API** (access to sensors, notifications, clipboard, SMS), **Termux:Boot**, **Termux:Widget**, **Termux:Styling**, and **Termux:X11** extend its functionality.

## 2.1 Where to Install It

| Source | Status in 2026 | Notes |
|---|---|---|
| **F-Droid** (`com.termux`) | Official source, stable version 0.118.3 | Universal APK (~180 MB installed); extensions must come from the same source |
| **GitHub Releases** | Official source, stable 0.118.3 and beta 0.119.0 | APK per architecture (`arm64-v8a` for nearly all current devices), variants `apt-android-7` for Android 7+; some manufacturers reject these APKs "designed for an older Android version": use F-Droid in such cases |
| **Google Play** | Separate version maintained by the Termux creator in organization `termux-play-store` (2026.01.07), Android 11+ | Different signing key: **incompatible** with F-Droid/GitHub installations (uninstall before switching sources); Termux:Boot and Widget integrated into the app; the main team does not consider this version official |

Rule: **F-Droid** for simplicity, **GitHub** to choose architecture or test beta, **Google Play** only if the device blocks all other channels—and never mix sources.

## 2.2 What Android enforces

- **No root** : Termux does not modify the system; tools requiring root (`ping` raw, network capture, mounting) do not work or must go through Termux:API.
- **Ghost process killer** (Android 12+): the system may kill background processes of an app beyond a limit; long-running tasks (server, compilation) must run in a visible session with a wake lock (`termux-wake-lock`); the limit can be raised via `adb` on a computer (Termux documentation, "Phantom processes").
- **Storage**: user file access goes through `termux-setup-storage`, which creates `~/storage/` (Android 11+ requires "All files access" permission for certain folders).
- **Execution** since Android 10: only binaries installed via `pkg` or compiled in the Termux prefix run; a binary downloaded in `~/storage/downloads` must be copied to `$PREFIX/bin` or `~`.
- **16 KiB pages** (Android 15+ on some devices): supported by 2025 and newer versions; update the app and packages.

# 3. Installation

## 3.1 F-Droid

1. On the device, open <https://f-droid.org/> in the browser and download the client APK (or F-Droid Basic).
2. Open the downloaded file; Android 8+ asks to allow **this browser** to install unknown apps—permission granted per app, not globally.
3. Launch F-Droid, let the index download (first sync takes a minute), then in settings enable automatic updates if the device allows.

No developer mode is required: it is only for debugging via `adb`.

## 3.2 Termux

1. In F-Droid, search for **Termux**, install; install **Termux:API** similarly if you want to control the device from the shell.
2. Open Termux: the base system deploys (a few tens of seconds).
3. Update:

```bash
pkg update && pkg upgrade -y
```

4. Grant storage access, then verify:

```bash
termux-setup-storage           # crée ~/storage/{shared,downloads,dcim,...}
ls ~/storage/shared
```

5. Install essentials:

```bash
pkg install -y git openssh python nodejs vim tmux termux-api
python --version && git --version
```

## 3.3 Useful settings

- **Keyboard**: additional key row (Esc, Tab, Ctrl, arrows) is configured in `~/.termux/termux.properties` (`extra-keys`); a Bluetooth or USB keyboard works directly.
- **SSH to the device**: `sshd` listens on port **8022**; set a password (`passwd`) or copy a key to `~/.ssh/authorized_keys`, then `ssh -p 8022 utilisateur@adresse` from the computer (`whoami` gives the name, `ifconfig` the address).
- **Backup**: `termux-backup ~/storage/downloads/termux.tar.xz` and `termux-restore` archive the entire environment.
- **Additional repositories**: `pkg install tur-repo` adds the **Termux User Repository** (community packages, including code-server); `pkg install x11-repo` adds graphical apps for Termux:X11.
- **Full distribution**: `pkg install proot-distro && proot-distro install debian && proot-distro login debian` provides an emulated Debian or Ubuntu (slower, but with classic `apt`) for software missing in Termux.

# 4. VS Code on Android

Two paths, without third-party tutorials:

**code-server in Termux** — the VS Code editor served by a browser, on the device itself:

```bash
pkg install tur-repo
pkg install code-server
code-server --auth none --bind-addr 127.0.0.1:8080
```

then open <http://127.0.0.1:8080> in the browser (Chrome, Firefox, or a browser in "app" mode for full screen). Extensions come from the Open VSX marketplace; remote access from another device requires `--auth password` and an SSH tunnel.

**Remote development** — the opposite: the Android device acts as a terminal and client, with code executing elsewhere. Termux provides `ssh` and `mosh`; VS Code on the computer connects to the device via **Remote-SSH** on port 8022 to edit Termux files with a full-featured editor (see [[Visual studio code]], chapter on remote development).

# 5. First project: Python and git

```bash
mkdir -p ~/projets/demo && cd ~/projets/demo
git init && git config user.name "Prénom Nom" && git config user.email "prenom.nom@example.org"
python -m venv .venv && . .venv/bin/activate
pip install requests
cat > main.py <<'PY'
import platform, requests
print(platform.machine(), requests.__version__)
PY
python main.py
git add . && git commit -m "Premier commit depuis Termux"
```

Remote repositories are cloned and pushed using `ssh` or `https` exactly as on a computer; specifics (SSH agent, keys, `safe.directory`) are covered in [[git]], chapter 26.

# 6. Troubleshooting

| Symptom | Cause | Solution |
|---|---|---|
| "Application not installed" or "designed for an older Android version" | GitHub APK rejected by the manufacturer, or a different source already installed | install from F-Droid; uninstall the old source before switching |
| `pkg` fails on mirrors | mirror offline | `termux-change-repo` to choose another mirror |
| Background process killed | phantom process killer | `termux-wake-lock`, bring to foreground, raise ceiling with `adb` |
| `Permission denied` on `~/storage` | permission not granted | restart `termux-setup-storage`, check "Files and media" in app settings |
| Downloaded binary not executable | Android 10+ execution restriction | place in `$PREFIX/bin` or `~`, `chmod +x` |
| Google Play suggests an update for Termux F-Droid | version confusion | disable automatic Termux updates in Play, or ignore |

# 7. Sources

- Termux, documentation and installation: <https://termux.dev/>; repository <https://github.com/termux/termux-app>; wiki <https://wiki.termux.com/>
- Termux on Google Play (organization `termux-play-store`) and changelog: <https://github.com/termux-play-store>
- Termux User Repository: <https://github.com/termux-user-repository/tur>
- F-Droid: <https://f-droid.org/>; open letter *Keep Android Open*: <https://keepandroidopen.org/>
- code-server: <https://coder.com/docs/code-server>
- proot-distro: <https://github.com/termux/proot-distro>
