---
schema_version: 1
uid: 01M02EX5B052Q37GZG22FWSBEE
titre: GNU/Linux
aliases:
- GNU/Linux
- Linux
type: cours
source_url:
- https://github.com/michaellaunay/CoursGNULinux
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- administration-systeme
- gnu-linux
- shell
- logiciel-libre
resume: 'Fundamental course on GNU/Linux: history, licenses and free software, kernel basics, system usage, shell and commands, directory structure, permissions, processes and routine administration.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
licence: CC BY 2.0 FR
revision: 2.0.0
date_creation: 2023-03-03
date_modification: 2026-12-19
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5B076XM10WC61BSNGRH
empreinte_source: 1de07a2e24e665e5ba7d0a87360fa49b
---

> [!info] GNU/Linux Book
> This course is taken from the book [[GNU Linux — Sommaire]] — chapters [[GNU Linux — 01 — D'Unix à Linux|1]], [[GNU Linux — 02 — Logiciel libre et licences|2]], [[GNU Linux — 06 — Utilisation, shell et commandes|6]], [[GNU Linux — 07 — Permissions, ACL, utilisateurs et groupes|7]], [[GNU Linux — 08 — Processus et planification|8]], [[GNU Linux — 09 — Démarrage, init et services|9]], [[GNU Linux — 12 — Disques, systèmes de fichiers, RAID et LVM|12]], [[GNU Linux — 13 — Journalisation et configuration versionnée|13]], [[GNU Linux — 14 — Réseau et outils TCP IP|14]], [[GNU Linux — 15 — Paquets et installation de logiciels|15]], [[GNU Linux — 16 — Le protocole HTTP et le serveur Apache|16]], [[GNU Linux — 17 — Messagerie avec Postfix|17]], [[GNU Linux — 18 — Annuaire LDAP|18]], [[GNU Linux — 19 — Bases de données|19]], [[GNU Linux — 20 — Conteneurs avec Docker|20]], [[GNU Linux — 21 — Pare-feu et sécurisation courante|21]], [[GNU Linux — 23 — Annexe — Outils du développeur|23]].

# Objective

This training aims to provide the essential foundations for using and administering GNU/Linux systems.

This training favors the Ubuntu distribution.

# Introduction

In 1991, Finnish student Linus Torvalds published on the internet the complete source code of a Unix kernel he had written in C and assembly language, which runs on PC AT 386 (486) hardware.

Since then, GNU/Linux has continued to evolve. In 2020, it occupied less than 3.61% of the global market for personal computer operating systems, more than 60% of web servers, nearly 75% of the Cloud, and more than 80% of smartphones (Android being based on GNU/Linux), and is also used in France by the Gendarmerie (Ubuntu) and the National Assembly (Ubuntu), in the Freebox, by Google (Android), and by the Wikipedia Foundation (Ubuntu server).

# History

See [[Historique Linux]]

# Intellectual Property and License

See [[Droits d'auteur]]

# What is GNU/Linux?

GNU/Linux is a free and open-source operating system used on computers, servers, smartphones, and other electronic devices. It consists of two main components: the GNU operating system and the Linux kernel.

## What is a Kernel?

To define a kernel, we can consider the services it provides:

    Hardware abstraction (providing an interface)
    Interrupt management
    Task and other software management
    User management
    Access rights management

Historically, microkernels are distinguished from monolithic kernels.
This distinction comes from what the kernel is supposed to manage (kernel space) and thus from what is the responsibility of users (user space). In practice today, even monolithic kernels like Linux are modular and only load modules when necessary during use.

[[Les distributions Linux]]

[[Installation Ubuntu]]

# Using GNU/Linux

An interactive tour of the operating system covers the following elements.
> -   the desktop,
> -   application windows,
> -   the dashboard.

Graphical system administration:
> -   Network configuration (System (down arrow from menu bar, on the right) > Wi-Fi or Wired (not connected) or Administration (gear icon) > Wi-Fi or Network)
> -   Synaptic (to install it <https://doc.ubuntu-fr.org/synaptic>): software installation (System > Administration > Synaptic Package Manager)
> -   repository configuration (search from the Activities menu > Software & Updates)
> -   basic customizations <https://doc.ubuntu-fr.org/personnalisation_basique>
> -   Gnome configuration (install gnome-tweaks)
> -   applets
> -   graphics resolution
> -   virtual desktops
> -   services (System > Administration > Services)

Software administration tools are merely graphical front-ends that call command-line tools, therefore their capabilities are limited.

## Help and Community

### Online Help

In graphical mode, applications have a "Help" tab that opens a browser to the online help. This help is usually accessible via the `F1` key. @TODO

![Online Help in Ubuntu (called with F1)](AideEnLigneUbuntu.jpg)

In a shell, most Unix commands accept the `-h`, `--help`, or `--usage` option:
```bash
apropos --help
```
This displays:
```
Usage: apropos [OPTION...] KEYWORD...
Project-Id-Version: man-db 2.3.90
Report-Msgid-Bugs-To: Colin Watson <cjwatson@debian.org>
POT-Creation-Date: 2008-05-05 02:09+0100
PO-Revision-Date: 2008-08-19 20:37+0000
Last-Translator: Laurent Pelecq <laurent.pelecq@soleil.org>
Language-Team: French <traduc@traduc.org>
MIME-Version: 1.0
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: 8bit
X-Launchpad-Export-Date: 2008-11-09 09:58+0000
X-Generator: Launchpad (build Unknown)

  -d, --debug                emit debugging messages
  -v, --verbose              print verbose warning messages
  -e, --exact                search each keyword for exact match
  -r, --regex                interpret each keyword as a regex
  -w, --wildcard             the keyword(s) contain wildcards
  -a, --and                  require all keywords to match
  -l, --long                 do not trim output to terminal width
  -C, --config-file=FICHIER  use this user configuration file
  -L, --locale=LOCALE        define the locale for this search
  -m, --systems=SYSTEM       use manual pages from other systems
  -M, --manpath=CHEMIN       set search path for manual pages to PATH
  -s, --section=SECTION      search only this section
  -?, --help                 give this help list
	  --usage                give a short usage message
  -V, --version              print program version

Mandatory or optional arguments to long options are also mandatory or optional
for any corresponding short options.

The --regex option is enabled by default.

Report bugs to cjwatson@debian.org.
```

To find a command, simply run `apropos Keyword` to list all commands containing the keyword in their short description.
However, the command database may need to be regenerated using `makewhatis`.

`whatis CommandName` will display the short description of CommandName.

### Man Pages

Applications and commands all have a manual accessible via the `man` command in the command line.

This manual is usually translated into the user's language:
```bash
man man
```
This displays:
```
MAN(1)            Utilitaires de l’afficheur des pages de Manuel
MAN(1)

NOM
	   man - Interface de consultation des manuels de référence en ligne

SYNOPSIS
	   man  [-c|-w|-tZ] [-H[navigateur]] [-T[périphérique]] [-adhu7V] [-i|-I]
	   [-m système[,...]] [-L langue] [-p chaîne] [-C fichier] [-M chemin]
	   [-P afficheur] [-r invite] [-S liste] [-e extension] [[section] page ...] ...
	   man -l [-7] [-tZ] [-H[navigateur]] [-T[périphérique]] [-p chaîne]
	   [-P afficheur] [-r invite] fichier ...
	   man -k [apropos options] expression_rationnelle ...
	   man -f [whatis options] page ...

DESCRIPTION
   man est le programme de visualisation des pages de manuel.  Chacun  des  arguments  page,  indiqué dans la ligne de commande de man, porte, en principe, le nom d’un programme, d’un utilitaire ou d’une fonction. La page de manuel  Correspondant à chaque argument est alors trouvée et affichée. Si une section est précisée alors man limite  la  recherche  à  cette  section.  Par  défaut,  il recherche dans toutes les sections disponibles, suivant un ordre prédéfini. Il n’affiche que la première page de manuel trouvée, même si  d’autres  pages  de manuel existent dans d’autres sections.

	   Le  tableau  ci-dessous  indique le numéro des sections de manuel ainsi que le
	   type de pages qu’elles contiennent.

	   1   Programmes exécutables ou commandes de l’interpréteur de  commandes (shell) ;
	   2   Appels système (Fonctions fournies par le noyau) ;
	   3   Appels  de  bibliothèque  (fonctions  fournies  par  les  bibliothèques des programmes) ;
	   4   Fichiers spéciaux (situés généralement dans /dev) ;
	   5   Formats des fichiers et conventions. Par exemple /etc/passwd ;
	   6   Jeux ;
	   7   Divers (y compris les macropaquets et les  conventions).   Par exemple, man(7), groff(7) ;
	   8   Commandes  de  gestion  du  système (généralement réservées au superutilisateur) ;
	   9   Sous-programmes du noyau [hors standard].
```

A manual page consists of several sections.
They may be labeled NAME, SYNOPSIS, DESCRIPTION, OPTIONS, FILES, SEE ALSO, BUGS, and AUTHOR.

To search for pages associated with a keyword:
```bash
man -k manual
```

```
apropos (1)          - search the manual page names and descriptions
catman (8)           - create or update the pre-formatted manual pages
esdcompat (1)        - manual page for pulseaudio esd wrapper 0.9.5
grub-reboot (8)      - manual page for grub-reboot 0.01
man (1)              - an interface to the on-line reference manuals
manconv (1)          - convert manual page from one encoding to another
mandb (8)            - create or update the manual page index caches
manpath (1)          - determine search path for manual pages
missing (7)          - missing manual pages
pulseaudio (1)       - manual page for pulseaudio 0.9.5
readahead-list (8)   - manual page for readahead-list: 0.20050517.0220
readahead-watch (8)  - manual page for readahead-watch: 0.20050517.0220
update-apt-xapian-index (8) - manual page for update-apt-xapian-index 0.15
w3mman (1)           - an interface to the on-line reference manuals by w3m(1)
whatis (1)           - display manual page descriptions
whereis (1)          - locate the binary, source, and manual page files for a command
xman (1)             - Manual page display program for the X Window System
```

### Websites

The official Linux website <http://www.linux.org>

A website dedicated to Linux (Linux Entre Amis): <http://www.lea-linux.org>

A presentation of Linux <http://fr.wikipedia.org/wiki/Linux>

The French Ubuntu community <http://www.ubuntu-fr.org/>

### Forums

The Ubuntu community forum <http://ubuntuforums.org/>

The French Debian community forum <http://forum.debian-fr.org>

### LUGs

A LUG is a Linux Users Group (Linux User Group), typically organized as a 1901 law association.

In the Lille region, the main LUGs are Chtinux <http://www.chtinux.org/> (formerly Campux) and CLX <http://clx.asso.fr/spip>.

LUGs promote Linux and free software. They organize events such as install parties.

# Shell & Commands

## Terminals (tty)

Historically, a terminal is a minimal human-machine interface derived from late 19th and early 20th century communication technologies; the Teletype trademark, registered in 1906, is the ancestor of the numeric keyboards on early computers.

The abbreviation tty for Teletype was used to describe the serial communication interface used in early Unix.
By convention, it refers to the input and output interface with the user.
It is also called a terminal or console.

The `tty` command displays the pseudo-file associated with the input.

In the XWindows graphical environment, software emulating terminals is available, called virtual terminals (e.g., xterm).

Terminals are only responsible for capturing pressed keys, converting them to letters, and displaying them. Interpreting what is entered is the shell's responsibility.

The first six terminals are accessible via the key combination `Ctrl+Alt+F[1-6]`.

The graphical terminal is accessible via `Ctrl+Alt+F7`.

## Command Line

Under Unix, the CLI (Command Line Interface) is the preferred method for sending commands to the system.

## Different Shells

A shell is a software that sequentially interprets commands entered in a terminal or stored in a file (script) or coming from a pseudo-file.

The syntax and semantics of this interpretation depend on the shell used.

Historically, the first version was **sh** (1977, written by Stephen Bourne), which evolved into **csh**, **ksh**, and **bash** (Bourne Again Shell), the most widely used.

Bash is the default command interpreter for free Unix systems and Mac OS X.

To check the version of the currently used bash:
```bash
echo $BASH
```

```
    /bin/bash
```

```bash
echo $BASH_VERSION
```

```
5.1.16(1)-release
```

To change the default shell associated with a user, modify `/etc/passwd` using the command `usermod -s /bin/bash login`:
```bash
grep michael /etc/passwd
```

```
michaellaunay:x:1000:1000:Michael Launay,,,:/home/michaellaunay:/bin/bash
```

```bash
sudo usermod -s /bin/sh michaellaunay
grep michael /etc/passwd
```

```
michaellaunay:x:1000:1000:Michael Launay,,,:/home/michaellaunay:/bin/sh
```

To create a user account that can connect without a shell (used for tunneling):
```bash
usermod -s /bin/false prestataire
```

Details on the passwd file format
```bash
man 5 passwd
```

```
PASSWD(5)                                                                              Formats et conversions de fich                                                                              PASSWD(5)

NOM
       passwd - fichier des mots de passe

DESCRIPTION
       /etc/passwd contains one line for each user account, with seven fields delimited by colons (« : »). These fields are:

       •   nom de connexion de l'utilisateur (« login »)

       •   un mot de passe chiffré optionnel

       •   l'identifiant numérique de l'utilisateur

       •   l'identifiant numérique du groupe de l'utilisateur

       •   le nom complet de l'utilisateur ou un champ de commentaires

       •   le répertoire personnel de l'utilisateur

       •   l'interpréteur de commandes de l'utilisateur (optionnel)
...
```

More information: `man bash`

### Link
[Bourne-Again-shell](http://fr.wikipedia.org/wiki/Bourne-Again_shell)

## Bash resource and configuration files

When starting, the bash shell determines how it was invoked—either interactively, to run a script, or as a login shell. Depending on the invocation type, it executes different files to configure itself.

When an interactive login shell is launched at session startup, it executes the following scripts:
```
/etc/profile
~/.bash_profile #le ~ désigne le répertoire "home" de l'utilisateur
~/.bash_login #si ~/.bash_profile n'existe pas
~/.profile #si ~/.bash_login
```

For an interactive non-login shell, the following scripts are executed:
```
/etc/bash.bashrc
~/.bashrc
```

To apply changes made to these scripts immediately in the current shell, we must use the `source` command.

When a script is executed in non-interactive mode, the shell attempts to execute the file specified by the `BASH_ENV` variable, if it exists. To view its content, we can run:
```bash
echo $BASH_ENV
```
By default, this will display nothing, as the variable is undefined. However, if we assign a path to `BASH_ENV`, we will modify the execution of all subsequent scripts.
A small example:
```bash
echo "echo \# Débogage" > /tmp/trace.sh # Le script trace.sh contientra la commande `echo  \#Débogage`
echo "set -x" >> /tmp/trace.sh # Nous ajoutons la commande d'affichage des lignes de commandes
chmod +x /tmp/trace.sh   # Nous rendons exécutable ce fichier
/tmp/trace.sh            # Nous exécutons ce fichier pour le tester
```
We have just created an executable script `/tmp/trace.sh` that, upon execution, displays and sets the display of command lines before execution:
```
# Débogage
```
We will now assign the path of this script to the `BASH_ENV` variable and observe the changes.
```bash
echo $BASH_ENV           # Nous affichons le contenu de la variable BASH_ENV
BASH_ENV='/tmp/trace.sh' # Nous affectons la chaîne /tmp/trace.sh à la variable BASH_ENV
export BASH_ENV # maintenant BASH_ENV sera accessible à toute commande exécutée depuis le shell courant
echo "echo cuicui" > /tmp/oiseau.sh
bash /tmp/oiseau.sh # Nous exécute oiseau.sh avec bash, mais nous aurions pu faire `chmod +x` dessus pour le rendre directement exécutable.
```
This displays:
```
# Débogage
++ echo cuicui
cuicui
```
Where we see that the commands from `/tmp/oiseau.sh` are executed before their execution.

## Environment variables

Environment variables can be accessed using the `env` command:
```bash
env
```
Displays environment variables and their values:
```
SHELL=/bin/bash
TERM=xterm
HISTSIZE=1000
USERNAME=michaellaunay
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
PWD=/home/michaellaunay
EDITOR=vim
LANG=fr_FR.UTF-8
HOME=/home/michaellaunay
LOGNAME=michaellaunay
DISPLAY=:0.0
OLDPWD=/home/michaellaunay
```

Meaning of environment variables:
```
BASH      Le nom du fichier bash
DISPLAY   Le numéro de serveur et de session d'affichage
EDITOR    L'éditeur à utiliser par défaut
HISTSIZE  La taille du fichier historique
HOSTNAME  Le nom de la machine
HOME      Le répertoire personnel de l'utilisateur
LANG      La langue de l'utilisateur et l'encodage utilisé pour afficher cette langue
LOGNAME   Le nom d'utilisateur lors de l'ouverture de la session
MAIL      Le chemin vers la boite mail de l'utilisateur
OLDPWD    Le répertoire où nous étions avant le dernier cd
PATH      Le chemin vers les exécutables
PS1       Permet de constituer l'invite de commande
PS2       Symbole affiché sur les lignes de commande débordant sur plusieurs lignes
PROMPT_COMMAND Le nom d'une commande à exécuter à chaque commande
PWD       Le chemin actuel
SHELL     Le shell de l'utilisateur
TERM      Le type de terminal
USERNAME  Le nom d'utilisateur
```

To access the content of a variable, simply reference it preceded by **\$**:
```bash
echo $HOME
```

```
/home/michaellaunay
```

To view all definitions made in a shell (variables and functions), simply type **set**.

To see the lines executed in a script, use `set -x` at the beginning of the script.

## Special characters

The following characters trigger specific behaviors:
```
# Mise en commentaire
> Indirection vers un fichier
< Indirection depuis un fichier
| Pipe
? Un caractère ou pas
. Un caractère
* Une chaîne de caractère
$ Référencement d'une variable
\ Échappement
/ Séparateur
[ Début d'un ensemble ou d'un test
] Fin d'un ensemble ou d'un test
( Sous shell ou évaluation
) Fin de sous shell ou d'évaluation
: Séparateur de groupe
; Fin de commande
^ Inversion ou début
@ Adresse
` Début ou fin d'interprétation
~ Désigne le répertoire personnel
```

If we want to use them to name a file without triggering the specific behavior, we must escape them with **\\** or enclose them in single quotes **'** or double quotes **"**:
```
\# ou '#' ou "#"
\> ou '>' ou ">"
\< ou '<' ou "<"
\| ou '|' ou "|"
\? ou '?' ou "?"
\. ou '.' ou "."
\* ou '*' ou "*"
\$ ou '$' ou "$"
\\ ou '' ou "\"
\/ ou '/' ou "/"
\[ ou '[' ou "["
\] ou ']' ou "]"
\( ou '(' ou "("
\) ou ')' ou ")"
\: ou ':' ou ":"
\; ou ';' ou ";"
\^ ou '^' ou "^"
```

### Example

We will create a file named `[*]^[*]`
```bash
echo lunettes > /tmp/\[\*\]\^\["*"']'
ls /tmp
```
We see that the `/tmp` directory contains:
```
[*]^[*]
```
If we display the content of this file using the following command:
```bash
cat /tmp/\[\*\]\^\[\*\]
```
Then we have:
```
lunettes
```

## Special variables

In addition to the environment variables previously mentioned, we have:
```
$? Qui fait référence au code de retour de la dernière commande exécuté.
$$ Le pid du programme en cours d'exécution.
$! Le pid de la dernière commande lancée en tâche de fond.
$# Le nombre de paramètres.
$0 Le nom du programme en cours d'exécution.
$1 Le premier paramètre passé.
$2 Le second paramètre passé.
...
$9 Le neuvième paramètre.
${10} Le dixième paramètre
...
${99} Le quatrevingt dixneuvième paramètre
$*, $@ # L'ensemble des paramètres
```

## Variable creation and assignment

To create a variable or modify its value, simply define it:
```bash
VAR='Bonjour tout le monde'
```
This creates the variable "VAR" and assigns it the value 'Bonjour tout le monde'.
We can display it using the following command:
```bash
echo $VAR
```
This displays:
```
Bonjour tout le monde
```
Modify its value and display it:
```bash
VAR=Salut
echo $VAR
```
We get:
```
Salut
```
Add a string to this variable and display it:
```bash
VAR=$VAR' à tous' # Attention à coller l'apostrophe au nom de la variable sans quoi il y aura une évaluation/exécution de la chaîne de caractères.
echo $VAR
```

```
Salut à tous
```

Example with the PATH environment variable, which tells the system where to look for executables when typing a command in the terminal.
```bash
PATH=/home/michaellaunay/MesScripts:$PATH
echo $PATH
```
In this example, we modified the value of the PATH variable by adding the path '/home/michaellaunay/MesScripts' to the beginning of the current PATH value.
Its display using the `echo` command produces:
```
/home/michaellaunay/MesScripts:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

To unset a variable, we can use **unset**:
```bash
unset BASH_ENV
```

## Protecting spaces in variable values

Note that bash splits the words of a variable using a single space. Thus:
```bash
VARIABLE="  commence par 2 espaces puis en contient cinq     et finit par deux  "
echo DEBUT${VARIABLE}FIN #L'abscence de guillemet forcent le bash à passer en paramettre chacuns des mots séparé par un unique espace.
```
This displays:
```
DEBUT commence par 2 espaces puis en contient cinq et finit par deux FIN
```

```bash
echo DEBUT"$VARIABLE"FIN #Les guillemets protègent les espaces !
```
```
DEBUT  commence par 2 espaces puis en contient cinq      et finit par deux  FIN
```

We can also escape spaces using backslashes when assigning the variable.

## Variable evaluation

A variable can contain a command. Simply calling it triggers its evaluation:
```bash
MON_SCRIPT="/tmp/ma_cmd.sh"
echo "echo Hello" > $MON_SCRIPT
chmod +x $MON_SCRIPT
$MON_SCRIPT #exécute la commande contenue dans la variable MON_SCRIPT
```
Which displays:
```
Hello
```
Whereas:
```bash
cat $MON_SCRIPT #Affiche ce qu'il y a dans le script /tmp/ma_cmd.sh
```
Displays the content of the file:
```
#! /bin/bash
echo Hello
```

## Exporting variables

Any variable created in a shell is only accessible within that shell.

To make it accessible to commands and scripts called after assignment, it must be exported.
Example:
```bash
echo "echo \$SALUTATION" > /tmp/cmd.sh
chmod +x /tmp/cmd.sh
/tmp/cmd.sh
```
It will display nothing until the SALUTATION variable has been defined **and** exported:
```bash
SALUTATION=coucou
echo $SALUTATION
```
Which correctly displays the content of salutation from the current shell:
```
coucou
```
But if we run the script `/tmp/cmd.sh`, SALUTATION is still empty for it:
```bash
/tmp/cmd.sh
```
Which displays nothing, unless we do an `export` as shown below:
```bash
export SALUTATION
/tmp/cmd.sh
```
We finally obtain:
```
coucou
```

## Testing expressions and files, control operators

The **test** command allows testing an expression and returning 0 if the test is true and 1 if it is false:
```bash
test 1 = 1
echo $?
```
We get **ZERO**!
In shell, this means there is no error, so the logic is inverted compared to traditional programming languages:
```
0
```
On the other hand:
```bash
test 1 = 2
echo $?
```
Gives a result different from ZERO, indicating an error and usually the error number.
```
1
```

We can also replace the `test` command with brackets, but we must enclose the brackets with spaces:
```bash
[ 1 = 2 ]
echo $?
```
**Note** that spaces before and after the brackets are essential (except at the beginning or end of a line) for the command interpreter to identify a test and delimit what is being tested.
Here the result is clearly different from 0, meaning there is no equality.
```
1
```

The options for test are numerous. Don't hesitate to run `man test`.

With **test** and **if**, it is possible to conditionally execute commands:
```bash
VAR=2
if [ $VAR = 2 ]; then echo Vrai; else echo Faux;fi
```
Displays the string corresponding to the evaluation result. Here:
```
Vrai
```
Another possible writing form (note the replacement of `;` with line breaks):
```bash
VAR=$HOME
if [ -w $VAR ]
 then echo écriture possible dans $VAR
 else echo écriture impossible dans $VAR
fi
```
Which gives the following result:
```
écriture possible dans /home/michaellaunay
```

## Performing arithmetic operations

The construction **$[ number1 operator number2 ]** allows performing integer expression calculations:
```bash
echo $[ 10 - 1 ]
```
Once again, note the spaces before the brackets!
Which gives the expected result:
```
9
```

## Creating and modifying a variable

When creating and modifying a variable, we use the equals operator, just like in most programming languages:

```bash
CMPT=0 # Cette ligne est équivalente à la suivante
let CMPT=0
# Que nous affichons
echo $CMPT
```

This displays:

```
0
```

We can increment the value of `CMPT` by 1:

```bash
let CMPT+=1
echo $CMPT
```

And we obtain:

```
1
```

If we increment `CMPT`:

```bash
let CMPT+=1 # équivalent à `CMPT=$[ CMPT + 1 ]`
CMPT=$[ CMPT + 1 ] # nous incrémentons à nouveau 
echo $CMPT
```

We obtain:

```
3
```

## The while and until loops

**`While`** executes commands as long as the condition is satisfied, whereas **`until`** executes commands as long as the condition fails.

Example:
```bash
VAR=4
while [ $VAR -gt 0 ]
 do
  echo itération $VAR;
  VAR=$[ $VAR - 1 ]
 done
```
This gives:
```
itération 4
itération 3
itération 2
itération 1
```

## The for loop

For each element in a set, we execute a command:
```bash
NORD="Lille Roubaix"
CENTRE="Paris Chartres"
SUD="Nice Marseille"
for ville in $NORD $CENTRE $SUD
 do
  echo Visiter $ville
 done
```
 
```
Visiter Lille
Visiter Roubaix
Visiter Paris
Visiter Chartres
Visiter Nice
Visiter Marseille
```
We can use it to rename files as in:
```bash
for f in *.pdf.pdf; do mv -- "$f" "${f%.pdf.pdf}.pdf"; done
```
where we remove the redundancy of the `.pdf` extension, here:

- `for f in *.pdf.pdf`: loops over all files ending with `.pdf.pdf`.
- `mv -- "$f"`: renames the file:
  The `--` in the `mv` command (and in many other Unix/Linux commands) **marks the end of options**. Everything after `--` is interpreted **as a filename**, even if it starts with a hyphen `-`. The `--` is **a good security practice**, especially in automated scripts or loops, since we never know if a filename starts with a hyphen.
  The `%` in `f%` is used to denote the shortest suffix.

## Multiple choice (case)

Allows for branching. Don't forget the semicolons at the end of each case:
```bash
VAR=Lille
case $VAR in
 'lille' | 'Lille' | 'LILLE' )
   echo J\'y habite # Remarquons l'échapement de l'apostrophe
 ;;
 'paris' | 'Paris' | 'PARIS' )
   echo J\'y ai habité
 ;;
 * )
   echo Je ne connais pas
 ;;
 esac
```
Which gives:
```
J'y habite
```

## The && and || operators

The **&&** operator allows executing the next command if the previous command succeeds (returns 0):
```bash
grep refusée /var/log/user.log > /tmp/connexion.txt && vim /tmp/connexion.txt
```
The **||** operator allows executing the next command if the previous command fails (returns 1):
```bash
grep refusée /var/log/user.log > /dev/null || echo tout va bien
```

## The trap command

It allows setting a function to be executed upon receiving a signal (see `man 7 signal`):
``` bash
trap "echo Fin d'exécution" EXIT
trap "echo Interruption violente Ctrl-c" SIGINT
trap "echo Fin demandée" SIGTERM
trap "echo Reprise d'exécution" SIGCONT
trap "echo Signal USR" SIGUSR1 SIGUSR2
```

## The sed command

It allows processing lines of a stream.
For example, it can find a pattern and replace it.
We encounter it in many scripts.

For example, in the following line:
```bash
ls -1 | xargs -i echo mv {} {} | sed -e "s/Ubuntu22.04_//2" | bash
```

`ls -1` lists the contents of the current directory, one file per line.

The result is piped to **`xargs`**, which for each line creates a string `mv content_of_line content_of_line`.

The result is piped to **`sed`**, which removes the second occurrence of the string "Ubuntu22.04" it encounters.

The result is executed by bash, transforming the received string into a command line.

Here **`sed`** renames files of the type Ubuntu22.04_00_EssayerOuInstaller.png to 00_EssayerOuInstaller.png.

For this complex line, we prefer to rename more elegantly and quickly with the command line:

```bash
for filename in *; do mv $filename ${filename/Ubuntu22.04_/}; done
```

For more information on **sed**, see
<https://www.commentcamarche.net/faq/9536-sed-introduction-a-sed-part-i>

## Parameter expansion

List of Shell parameter expansion filters
<https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html>

Here `${parameter}` will be replaced by the value of `parameter`
```bash
CMPT=$(( 1 + 20 / 2 ))
echo ${CMPT}
```
Performs the operation and assigns CMPT. For possible operations, see https://www.gnu.org/software/bash/manual/html_node/Shell-Arithmetic.html#Shell-Arithmetic
The result is:
```
11
```

To create arrays:
```bash
name[1]='un'
name[2]='deux'
name[3]='trois'
echo ${name[2]}
```
Which is equivalent to 'declare -n name' see https://www.gnu.org/software/bash/manual/html_node/Arrays.html#Arrays
The result is:
```
deux
```
Equivalent to:
```bash
name=('zero' 'un' 'deux' 'trois')
echo ${name[1]}
```
And has the result:
```
un
```
To remove an entry:
```bash
unset name[0]
echo ${name[0]}
```
Which displays an empty entry
```
```
Then:
```bash
echo ${name[1]}
```
Still displays:
```
un
```

## Default value during expansion: `:-` vs `-`

Parameter expansion also allows defining default values if a variable is missing or empty.

General syntax:

```Shell
${parameter:-word}
${parameter-word}
```

| Syntax | Variable undefined | Variable empty    |
| ------- | -------------------- | ----------------- |
| `:-`    | default value        | default value     |
| `-`     | default value        | **empty**         |

`:-` is used to secure scripts:

```Shell
PORT=${PORT:-8080}
```

Ensures a usable value.

`-` is used when distinguishing between "empty" and "undefined" is important:

```Shell
if [[ -z ${VAR+x} ]]; then
  echo "VAR non définie"
fi
```

### Variant with assignment

```Shell
"${DEBUG_LDAP:=false}"
```
Assigns `false` to `DEBUG_LDAP` if it is empty or undefined.
This is similar to what is called the `Walrus operator` in Python.

## Scripts

A script is a file containing a sequence of commands.

The first line allows you to specify the shell in which the script should be executed:

```bash
#!/bin/bash
echo "C'est du bash"
```

This line is called the [shebang](http://en.wikipedia.org/wiki/Shebang_(Unix)).

## Functions

A function is a named, reusable code block that has access to all variables of the script or shell from which it is called:
```bash
function carré() {
	echo $[ $1 * $1]
}
```
We call it like this:
```bash
carré 3
```
And it produces:
```
9
```

## Reading Keyboard Input

The **`read`** command allows you to read keyboard input and assign it to a variable:

```bash
read VAR
```
It waits for the user to enter a string terminated by `Enter`, for example:
```
coucou
```
We can then check the input stored in the variable:
```bash
echo $VAR
```

```
coucou
```

We can also use `read` to process a file line by line, for example:

```bash
while IFS='=' read -r var content; do
  echo "var="$var
  echo "content="$content
done < <(env)
```
In this loop, we iterate over **all environment variables** and for each (name, value) pair separated by `=`, we extract the variable name into `var` and its value into `content`.
### Detailed Explanation of the Example

The `env` command displays the environment in the following format:

```text
HOME=/home/user
PATH=/usr/bin:/bin
SHELL=/bin/bash
```

The `<(env)` construct executes `env` in a subshell and transforms its output into a **pseudo-file**.

The last line of the command `done < <(env)` forces the `while` loop to read its input from the output of `env` as if it were a file.

The first line of the command `while IFS='=' read -r var content` processes the redirection line by line. This is done by preprocessing with `IFS='='`, which splits fields on the `=` character. Then `read -r var content` reads a line from the redirection, splits it according to `IFS`, and stores the parts in variables: the part to the left of `=` in `var` and the part to the right in `content`.

Finally, for each line read, the `do ... done` executes the two `echo` commands, which for each environment variable display lines such as:

```text
var=HOME
content=/home/michaellaunay

var=PATH
content=/usr/local/bin:/usr/bin:/bin

var=SHELL
content=/bin/bash
```

Alternative:

```bash
env | while IFS='=' read -r var content; do
  echo "var=$var"
  echo "content=$content"
done
```

However, this version uses a **subshell**, which can cause issues if you want to modify parent shell variables within the loop, as those modifications won't be reflected since they're executed in a subshell.

## Exercise

Create a calculator that prompts for the first operand, then the operator (symbol or literal), and then the second operand.
Display the result and repeat until the SIGUSR1 signal is received.

## Subroutines

In a shell, you can call a script directly by its name if it's executable, or have it interpreted by the shell for which it was written.

When you execute a set of commands enclosed in parentheses, the current shell starts a subshell to execute those commands:

```bash
VAR=0
(VAR=$[ $VAR + 1]; echo $VAR)  
```
A subshell was launched and the calculation was performed "locally" within that subshell:
```
1
```
But this did not affect the parent shell's variable:
```bash
echo $VAR
```
And we see that the value remained at 0:
```
0
```
It's also possible to force command execution using **\`**:
```bash
echo Quelle est la `date` ?
```
This displays the string "date":
```
Quelle est la date ?
``` 
But we can run the `date` command using **\`**:
```bash
echo Aujourd\'hui nous sommes le `date`
```
Which displays:
```
Aujourd'hui nous sommes le jeu. 06 juil. 2023 16:54:23 CEST
```

## Command Completion

Pressing the tab key causes the shell to display all commands that have the already entered letters as a prefix on the command line.

## Command History

Commands entered in a shell are stored in the file \~/.bash_history.

You can access previous commands using the arrow keys.

## Basic Commands for Navigating the Filesystem

Here are the most commonly used commands

### ls

ls Displays information about a file or directory; without parameters, it shows the contents of the current directory.

```bash
ls UnChemin # Affiche le contenu de UnChemin si c'est un répertoire, sinon affiche le nom de UnChemin
ls -lah # Affiche les détails, les fichiers cachés, et utilise des unités informatiques
ls -F # Affiche un / derrière le nom des répertoires 
info ls # Permet de connaître le sens des colonnes des options de `ls`, par exemple le chiffre de la seconde colonne de l'option -l est le nombre de hard links.
```

Thus:
```bash
ls -lh
```
Displays:
```
total 2,1G
drwxr-xr-x   2 root root  12K avril 19 16:40 bin
drwxr-xr-x   4 root root 4,0K avril  8 06:51 boot
drwxr-xr-x   2 root root 4,0K mai   16  2019 cdrom
drwxr-xr-x  19 root root 4,6K avril 18 22:11 dev
drwxr-xr-x 158 root root  12K avril 15 06:43 etc
drwxr-xr-x   5 root root 4,0K août  22  2019 home
lrwxrwxrwx   1 root root   32 janv.  6 18:48 initrd.img -> boot/initrd.img-5.0.0-38-generic
lrwxrwxrwx   1 root root   32 janv.  6 18:48 initrd.img.old -> boot/initrd.img-5.0.0-37-generic
drwxr-xr-x  21 root root 4,0K mars   5 06:28 lib
drwxr-xr-x   2 root root 4,0K mars   5 06:28 lib32
drwxr-xr-x   2 root root 4,0K mars   5 06:28 lib64
drwx------   2 root root  16K mai   16  2019 lost+found
drwxr-xr-x   3 root root 4,0K juin  24  2019 media
drwxr-xr-x   2 root root 4,0K févr. 10  2019 mnt
drwxr-xr-x   5 root root 4,0K août  26  2019 opt
dr-xr-xr-x 354 root root    0 avril 18 22:11 proc
drwx------   8 root root 4,0K mars  25 10:16 root
drwxr-xr-x  39 root root 1,1K avril 19 10:15 run
drwxr-xr-x   2 root root  12K avril 19 16:40 sbin
drwxr-xr-x  17 root root 4,0K mars  22 22:44 snap
drwxr-xr-x   2 root root 4,0K févr. 10  2019 srv
-rw-------   1 root root 2,0G mai   16  2019 swapfile
dr-xr-xr-x  13 root root    0 avril 18 22:11 sys
drwxrwxrwt  24 root root 4,0K avril 19 17:20 tmp
drwxr-xr-x  14 root root 4,0K août   1  2019 usr
drwxr-xr-x  15 root root 4,0K juin  17  2019 var
lrwxrwxrwx   1 root root   29 janv.  6 18:48 vmlinuz -> boot/vmlinuz-5.0.0-38-generic
lrwxrwxrwx   1 root root   29 janv.  6 18:48 vmlinuz.old -> boot/vmlinuz-5.0.0-37-generic
```

### pwd

**`pwd`** Displays the path of the current directory.

If we run the `pwd` command to see which directory we're in:
```bash
pwd
```
And it outputs:
```
/home/michaellaunay/Documents/Notes/cours
```
Then we are in that directory.

### cd

**`cd`** Moves to the current directory if no parameter is provided, or to the directory specified as a parameter.

```bash
cd # équivalent à cd $HOME
pwd
```
We change directory to our `home`, and `pwd` now shows:
```
/home/michaellaunay
```

## Wildcards for file names

Special characters are widely used to denote file names:
```
* # Désigne toute chaîne contiguë de caractères
? # Désigne un caractère
[...] # Permet de désigner des ensembles de caractères [4-69] accepte 4, 5, 6, et 9, [[] accepte [ identique à \[A
[^...] # Permet de désigner des ensembles à exclure
{1..9} #Permet de désigner et créer tous les fichiers nommés de 1 à 9
```
For example:
```bash
touch /tmp/fich{0..9} # Créer des fichiers vides ayant pour nom fich0 à fich9
ls /tmp/fich[5-9]
```
Will display:
```
/tmp/fich5  /tmp/fich6  /tmp/fich7  /tmp/fich8  /tmp/fich9
```

## Double asterisk: the globstar option

Previous wildcards never traverse a `/`: `*.txt` only matches `.txt` files in the current directory. To also traverse subdirectories at any depth, Bash (and Zsh) offer the double asterisk `**`, enabled by the **`globstar`** option.

- `**` alone matches all files and directories in the tree starting from the current directory.
- `**/*.txt` matches all `.txt` files in the current directory and its subdirectories, regardless of depth.
- `**/` matches only directories.

Without the option, `**` behaves like a single `*`.

### Check, enable, disable

The option is managed with the built-in command `shopt`:
```bash
shopt globstar    # Affiche l'état de l'option
shopt -s globstar # L'active pour la session en cours (set)
shopt -u globstar # La désactive (unset)
```
`shopt globstar` will display, for example:
```
globstar       	off
```
It is disabled by default in Bash. To enable it permanently, add `shopt -s globstar` to `~/.bashrc`.

### Examples

List all Markdown files in the project and its subdirectories:
```bash
ls **/*.md
```
Copy all `.jpg` images from the tree to a destination directory:
```bash
cp **/*.jpg /chemin/destination/
```
Count lines in all shell scripts, including those in subdirectories:
```bash
wc -l **/*.sh
```

> [!note]
> `**` does not follow symbolic links to directories and, like `*`, ignores hidden files (those whose name starts with a dot) unless the `dotglob` option is enabled. For more precise searches (by date, size, type, or with command execution), see the `find` command later.

## Relative paths

A **relative path** is a path that allows navigating to the target file from the current path:
```bash
cd ~ # identique à cd $HOME ou cd
ls -l ../../etc/passwd
```
Will display:
```
-rw-r--r-- 1 root root 1583 2009-04-02 11:35 ../../etc/passwd
```

The symbol **.** indicates the current directory, while **..** indicates the parent directory.

## Absolute paths

An **absolute path** is a path that starts from the root **/** of the tree and lists all subdirectories up to the target:

```bash
ls -l /etc/passwd
```
Will display:
```
-rw-r--r-- 1 root root 1583 2009-04-02 11:35 /etc/passwd
```

## Creating / deleting directories

### mkdir

The **`mkdir`** command creates directories:
```bash
mkdir NomRep # Crée le répertoire NomRep.
mkdir -p Rep1/Rep2/Rep3 # Crée Rep3 et l'arborescence Rep1/Rep2 si nécessaire.
```

### rmdir

The **`rmdir`** command deletes an empty directory; you can also use **`rm -r`** for non-empty directories.

## Reading files

### cat

The **`cat`** command displays the contents of a file.

### strings

The **`strings`** command displays only the character strings in a binary file.

## Searching for files

### find

The **`find`** command performs searches based on file information (name, creation date, modification date, etc.):

```bash
find Documents/ecreall -name "*pdf" -ctime -2
```
Searches from the Documents/ecreall directory for all files ending in pdf created within the last two days. This will display, for example:
```
Documents/ecreall/Cours/CoursGNULinux/CoursGNULinux.pdf
```

### grep

The **grep** command searches for the presence of a string or regular expression in a file's content.

```bash
grep -rn PYTEST_CURRENT_TEST alirpunkto
```
Searches for the string `PYTEST_CURRENT_TEST` throughout the `alirpunkto` tree and displays the line number next to the filename.
### locate

The **locate** command allows you to find a file if its path has been entered into the database updated by the superuser using **updatedb** or **slocate -u**.

## Archiving / Compression

### zip

**`zip`**, **`unzip`** allows compressing and decompressing files in the zip format.

### gzip

**`gzip`** allows compressing and decompressing files in the gzip format.

### tar

**`tar`** with the **cf** options allows archiving a directory tree while preserving owner information, creation dates, and access permissions. With the **xf** options, it allows extracting an archive.

**`tar cfz`** combines **tar** and **gzip** into a single command.
The **`--listed-incremental=filename.list`** option allows saving a snapshot of the archived files to enable incremental **tar** operations. See
<https://doc.ubuntu-fr.org/tar#utilisation_en_archivage_incrementiel>
Note that the first archive must be created with this option for incremental operations to be possible!

## Other Commands

### mv

**`mv`** allows moving a file or a directory tree.

### tail

**`tail`** allows displaying only the last lines of a file. The **-f** option allows displaying the content as it arrives in the stream.

### tee

**`tee`** allows writing the standard output to a file while keeping the content in the standard output, which enables capturing the content in a pipe without breaking it.

### ln

**`ln`** allows creating links. Thus, **`ln -s Source Destination`** creates a symbolic link.

### cp

**`cp`** allows copying a file to another. **`cp -r Dir1 Dir2`** copies the entire directory tree from Dir1 to Dir2.

### script

**`script filename`** allows recording a session (command-line interactions) to a file, which enables auditing or replaying the session.

The **-t** option allows recording the timestamps of exchanges to the error stream. The recording will stop with the **`exit`** command.

**`scriptreplay`** allows replaying the session.

```bash
NOM=`date +%Y%m%d%H%m%S`_upgrade_ubuntu
script -a ~/$NOM.script -t 2> ~/$NOM.time
```

## File Names

Linux is case-sensitive (uppercase vs lowercase).

Since 2007, the entire system uses [utf-8](http://fr.wikipedia.org/wiki/Utf-8) as the default encoding,
consequently all accented characters can be used for file names.

Special characters and spaces can be used provided they are escaped.

File names must not exceed 255 bytes.

If accented or Asian characters are used, the maximum number of characters is less than 255, as it takes 2 to 4 bytes to represent a non-ASCII character in [utf-8](http://fr.wikipedia.org/wiki/Utf-8).

Any file or directory starting with a **.** will be hidden and accessible only with the **-a** option of **ls**.

## File Attributes

File attributes allow managing read, write, execute, and traverse permissions, as well as identifying the file type.

Thus:

```bash
ls -lh
```
```
total 24K
lrwxrwxrwx   1 michaellaunay users   11 2009-03-01 21:23 unLienSymbolique -> unFichier
drwxr-x--- 139 michaellaunay users  12K 2009-04-30 09:12 unSousRep
drwx------   2 michaellaunay michaellaunay  16K 2009-03-01 21:21 lost+found
-rw-r-----   1 michaellaunay amis  32K 2009-04-02 11:35 unFichier
michaellaunay@luciole:~/Documents/ecreall/Cours/CoursGNULinux$ ls -l /bin/mount
-rwsr-xr-x 1 root root 98440 2008-09-25 15:08 /bin/mount
michaellaunay@luciole:~/Documents/ecreall/Cours/CoursGNULinux$ ls -l
drwxrwxrwt  19 root root  4096 2009-05-03 11:10 tmp
```

*lrwxrwxrwx 1 michaellaunay users 11 2009-03-01 21:23* is the list of attributes that must be broken down as follows:

First letter:

      l indicates that the file is a symbolic link (a shortcut).
      d indicates that the file is a directory.
      - indicates that the file is a regular file.
      c character device.
      b block device.
      s socket.
      p fifo.

First group of three characters:\

`r--` indicates that the owner has read permission\
`-w-` indicates that the owner has write permission  
`--x` indicates that the owner has execute permission if the file is regular, or traverse permission if the file is a directory  
`--s` (SUID) indicates that a user executing the file assumes the owner's permissions for all accesses performed by the executable.  
  The owner has execute or traverse permissions (--x is set, but hidden).  
`--S` (SUID) indicates that a user executing the file assumes the owner's permissions.  
  The owner does not have execute or traverse permissions (--x is not set).  

Second group of 3 letters:  

Same meaning as before, but for groups, except for SUID.  
`--s` (SGID) indicates that a user belonging to the group executing the file assumes the group's permissions, and the group has execute permissions.  
`--S` (SGID) indicates that a user belonging to the group executing the file assumes the group's permissions, but the group does not have execute or traverse permissions.  

Third group of 3 letters:  

Same meaning as before, but for all other users, except for SGID.  
`--t` (Sticky bit) indicates that users have permission to modify the content of the file or directory, but not to delete it.  
    Users have execute or traverse permissions.  
`--T` (Sticky bit) Same, but users do not have execute or traverse permissions.  

The file unFichier has owner *michaellaunay* (owner) and group *amis* (owning group).  

The concepts of permissions and groups will be detailed later.  

The size of the file unFichier is 32KB.  

The date is the last modification date. The last access date is available using the command `ls -u -l`.  

The permissions of a link are not used, as the permissions of the target are checked instead.  

If permissions are followed by a +, ACLs are set.  

## File types  

In addition to regular files, directories, and links, there are many special files under Unix.  

Indeed, the Unix philosophy is to treat everything as a file:  

- Devices are handled as if they were files.  
- Queues (fifo, lifo), named pipes, and sockets are handled as files.  
- System characteristics are translated through a tree structure.  
 - The kernel itself is addressed through a tree structure that allows checking its state and modifying it.  
- Processes are themselves handled through a tree of files.  

## /dev  

Contains files for physical or virtual devices:  

    /dev/sda    # First SCSI, SATA, or USB disk  
    /dev/sda1   # First partition of /dev/sda  
    /dev/sdb    # Second SCSI, SATA, or USB device  
    /dev/cdrom  # Link to the device managing the CD-ROM  
    /dev/null   # Useful for discarding the content of a stream  
    /dev/zero   # Null byte generator  
    /dev/random # Random number generator  

Example:  
```bash
find /usr -name "*.pdf" 2> /dev/null
```  

    /usr/share/doc/shared-mime-info/shared-mime-info-spec.pdf  
    /usr/share/example-content/case_ubuntu_johnshopkins_v2.pdf  
    /usr/share/example-content/case_howard_county_library.pdf  
    /usr/share/example-content/case_oxford_archaeology.pdf  
    /usr/share/example-content/case_ubuntu_locatrix_v1.pdf  
    /usr/share/example-content/case_Skegness.pdf  
    /usr/share/example-content/case_Contact.pdf  
    /usr/share/example-content/case_OaklandUniversity.pdf  
    /usr/share/example-content/case_KRUU.pdf  
    /usr/share/example-content/case_Wellcome.pdf  
    /usr/share/evolution/2.24/help/quickref/fr/quickref.pdf  
    /usr/share/gnome/help/system-admin-guide/C/system-admin-guide.pdf  
    /usr/share/gnome/help/gnome-access-guide/C/gnome-access-guide.pdf  
    /usr/share/gnome/help/user-guide/C/user-guide.pdf

In this case, all error messages have been sent to the trash.

## /sys

**sysfs** is a virtual filesystem residing in memory that exports information about devices.

This filesystem offers multiple ways of organizing information, so the same information can be found in different ways.

Commands such as **lsusb** or **lspci** search for the information they need within this filesystem.

**/sys/class/** displays devices grouped by class:
```bash
ls /sys/class/
```

```
atm        firmware       ieee1394_protocol  pci_bus        scsi_disk     usb_host
backlight  gpio           ieee80211          pcmcia_socket  scsi_generic  vc
bdi        graphics       input              power_supply   scsi_host     video_output
block      hidraw         leds               ppdev          sound         vtconsole
bluetooth  hwmon          mem                printer        spi_master
dma        ieee1394       misc               rfkill         thermal
dmi        ieee1394_host  mmc_host           rtc            tty
drm        ieee1394_node  net                scsi_device    usb_endpoint
```

```bash
cat /sys/class/thermal/cooling_device0/type
```

```
Processor
```

```bash
cat /sys/class/thermal/cooling_device0/cur_state
```

```
0
```

## /proc

The Unix philosophy is that "everything is a file." This approach offers great flexibility and consistency in managing system resources, whether they are hardware devices, network sockets, or running processes.
This abstraction allows developers to handle different types of resources with a consistent API, making the system easier to understand and program.

**`procfs`** is the virtual filesystem residing in memory that exports information about the kernel.

This is where commands like **ps** look for information about processes.

### Advantages

1. **Uniformity**: The API is consistent for all file types, which simplifies development.
2. **Simplicity**: File operations are simple and well understood, reducing system complexity.
3. **Composability**: Files can be used in conjunction with a variety of command-line tools and libraries.

### The /proc Filesystem

The `/proc` directory is a special filesystem that acts as an interface to the kernel's data structures. It does not contain files in the traditional sense, but rather a text-based representation of the system's internal state.

### Structure of /proc

Each running process on the system has a corresponding directory in `/proc`, named after its process ID (PID). Inside this directory, you will find various files and subdirectories containing information about the process.

Example:

```bash
/proc/
|-- [PID]/        # Répertoire pour le processus avec PID donné
|   |-- cmdline   # La ligne de commande qui a lancé le processus
|   |-- environ   # Les variables d'environnement pour ce processus
|   |-- mem       # La mémoire virtuelle du processus
|   |-- status    # Diverses informations sur le statut du processus
|-- cpuinfo       # Informations sur les processeurs CPU
|-- meminfo       # Informations sur la mémoire
|-- ...
```

Example:
```bash
cat /proc/cpuinfo
```

```
processor : 0
vendor_id : GenuineIntel
cpu family    : 6
model     : 15
model name    : Intel(R) Core(TM)2 Duo CPU     L7500  @ 1.60GHz
stepping  : 11
cpu MHz       : 800.000
cache size    : 4096 KB
physical id   : 0
siblings  : 2
core id       : 0
cpu cores : 2
apicid        : 0
initial apicid    : 0
fpu       : yes
fpu_exception : yes
cpuid level   : 10
wp        : yes
flags     : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi
		  mmx fxsr sse sse2 ss ht tm pbe syscall nx lm constant_tsc arch_perfmon pebs bts rep_good
		  nopl pni monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr lahf_lm ida
bogomips  : 3191.95
clflush size  : 64
cache_alignment   : 64
address sizes : 36 bits physical, 48 bits virtual
power management:
```

`/proc` allows root users, depending on the state of the observed process, to analyze its resources and memory.

Thus, it is possible to retrieve the contents of a stopped process's memory.

## Accessing a Process's Memory and Execution Variables

Note that access to these sensitive information is restricted to the superuser `root`. Here's how you can read a process's memory:

### Example: Reading a Process's Memory

1. First, locate the PID of the target process. For example, for a process named `example_process`:

    ```bash
    pidof example_process
    ```

    Suppose the PID is `1234`.

2. Next, use `cat` or a hex editor to read the process's `mem` file. You must be `root` to do this.

    ```bash
    sudo cat /proc/1234/mem
    ```

    or

    ```bash
    sudo xxd /proc/1234/mem
    ```

3. To read the process's environment variables:

    ```bash
    sudo cat /proc/1234/environ
    ```

These commands provide access to highly detailed information about the process. Use with caution and responsibility.

### Links

See
<https://unix.stackexchange.com/questions/6301/how-do-i-read-from-proc-pid-mem-under-linux>
and
<https://unix.stackexchange.com/questions/6267/how-to-re-load-all-running-applications-from-swap-space-into-ram/6271#6271>

## Chaining and Parallelizing Commands

Any command should be viewed as a black box with a standard input (`stdin`), a standard output (`stdout`), and a standard error output that also displays information (`stderr`).

By default, standard input is keyboard input and outputs are displayed on the screen.

## Standard Streams

Standard streams `stdin`, `stdout`, and `stderr` are numbered 0, 1, and 2, respectively.

As a result, we can use these numbers to refer to them during redirections.

### Input, Output

Input and output are relative to the command. In a pipeline of two commands, the output of the first becomes the input of the second. The system creates a data stream that the first command supplies and the second consumes.

## Redirections

Redirections allow us to specify what to do with standard inputs and outputs.

File redirections:

    >, 1>  # Stores standard output in a file
    2>     # Stores error output in a file
    &>     # Stores both outputs in a single file
    >&     # Same as above
    >>     # Appends standard output to the end of a file
    <      # Uses a file as input
    |      # pipe, described below

## Pipes

The pipe allows chaining commands, where the input of a command is the result of the previous command.

The benefit is the ability to create complex behaviors from simple commands. This combination can then be treated as a black box and inserted into a more complex pipe.

Example:

```bash
netstat -anp |grep 'tcp\|udp' | awk '{print $5}' | sed s/::ffff:// | cut -d: -f1 | sort | uniq -c | sort -n
```

### alias/unalias

The built-in command alias allows redefining commands:
```bash
alias rm="echo 'ça va couper' && rm"
```

The **unalias** command removes aliases.

### screen

The **screen** command is a terminal multiplexer that allows managing multiple shells and disconnecting without killing the shells whose commands are not yet finished.

The benefit is the ability to perform long administrative tasks without needing to stay connected, or if the network is unreliable, to avoid losing work by resuming where the connection was broken.

Basic options:

```bash
screen -dmS Nom
screen -r Nom # Permet de se rattacher au terminal Nom
```

To detach: `Ctrl+a` `Ctrl+d`
To create a new window: `Ctrl+a` `Ctrl-c`
To switch between windows: `Ctrl+a` `Ctrl-n`
See `man screen`

The **`screen`** command is widely used with `ssh`, allowing the **`tty`** to remain open during disconnections, thus enabling resuming where we left off. Simply relaunch it with the `-r` option to reattach a previous session. Similarly, at the start of a session, we can press `Ctrl+a` `esc` to record lines, thus enabling the scroll bar.

## ssh

The **ssh** command allows connecting remotely to a Unix machine in an encrypted manner. It also allows opening encrypted tunnels.

Opening a tunnel between two machines follows this format:
```bash
ssh -L ${PORT_SOURCE}:${nom_machine_dest}:${PORT_DEST} ${USER}@${DEST}
```

where \${PORT\_SOURCE} is the port number of the tunnel entry on the machine we are on, \${nom\_machine\_dest} is either localhost, the destination machine name, or a private network address behind the destination server, \${PORT\_DEST} is the port number of the tunnel exit on the target machine, \${USER} is the username, and \${DEST} is the full name of the destination server.

We can add the -i option with a filename for the key to use.

Example:
```bash
ssh -l 9880:localhost:80 michaellaunay@plateforme.test.com
```

This allows me to open a tunnel between my machine and the platform server using my account michaellaunay.

Once my password or key is accepted, I am on the remote machine, and a tunnel is open between my local machine and platform.

If I open a browser on my machine and enter <http://localhost:9880> as the address, the communication is encrypted and sent to platform, where it exits on port 80, allowing me to access the platform1 web server without anyone knowing what I am doing.

Understanding ssh:

> -   <http://fr.wikipedia.org/wiki/Ssh>
> -   <http://web.archive.org/web/20110907084212/http://www.unixgarden.com/index.php/administration-systeme/principes-et-utilisation-de-ssh>
> -   <https://youtu.be/pLJC96zfwrE>

If the key of a machine we usually connect to has changed (e.g., after a reinstallation), we may need to delete its entry in the file *~/.ssh/known_hosts*.

The simplest way is then to use the command **`ssh-keygen -R RemoteMachineName`**.

The installation of the daemon **`apt-get install ssh`**

To secure **ssh** connections, edit
*/etc/ssh/sshd_config* and set the option *PermitRootLogin=no* and
add at the end of the file *AllowUsers AuthorizedUser*.

We can also limit the addresses that can connect via the *ListenAddress* parameter and the ports with *PermitOpen host:port*.

It is possible to create configuration sections per user:
```
Match User michaellaunay
X11Forwarding yes
MAtch All
```
To only allow connection by key, set
\"ChallengeResponseAuthentication no\"

See video <https://youtu.be/qrS1rSFb-1w>

Create a key:

```bash
ssh-keygen
```
The -i option allows specifying the destination file name

Add your public key to a remote server:
```bash
ssh-copy-id user@Serveur_Distant
```
The -i option allows specifying the key file to use

To limit key-based connections to only certain addresses, edit the file \~/.ssh/authorized_keys and add at the beginning of the key 'from=\"192.168.0.1\" '

Remove a key from a remote server:

```
ssh-keygen -R NomServeurDistant
```

We can use **`tar`** and **`ssh`** to create archives through a secure stream:

```bash
tar cf - RepertoireSource | ssh user@ServeurSauvegarde "cat > nom_archive.tar"
```


Restoration will then be done as follows:

```bash
ssh user@ServeurSauvegarde "cat nom_archive.tar" | tar xf
```


Use an ssh Agent

Entering your key or password each time can be tedious. We can then use an ssh agent.

Check if it is already running:

```bash
ps -p $SSH_AGENT_PID # s'il fonctionne la variable d'environnement contient son PID
```

Start it otherwise:

```bash
eval `ssh-agent`
```

To add keys:

```bash
ssh-add
```

To connect and continue using the agent's keys on the destination (forward agent):
```bash
ssh -A ...
```

To bounce (embed the agent on newer versions of ssh):
```bash
ssh -J 192.168.0.3,192.168.0.1 usedest@destination.ecreall.com
```
Chain bounces on addresses separated by commas.

We can also configure bounces by editing `~/.ssh/config`:

```
Host machine_intermediaire_ou_alias
Hostname adresse_ip_ou_nom
User nom_utilisateur
IdentityFile chemin_vers_cle_intermediaire
Host serveur_dest_alias
Hostname adresse_ip_ou_nom
User nom_utilisateur
ProxyJump machine_intermediaire_ou_alias
```
See [XAVKI](https://youtu.be/vpbD7xA2wac)

Create a tunnel between two machines as a background task:

```bash
ssh -fNL port_local_sortant:adresse_rebond:port_entrant_distant user@Serveur_Distant
```
`-f` to run in the background `-N` to not execute a command.

# iptables and ufw

The **iptables** command allows viewing and modifying firewall rules.

The **ufw** service is a pre-configured "firewall" that we can easily extend.

To install it, simply run:

```bash
apt install ufw
```

To see the list of applications that can be allowed through ufw:

```bash
ufw app list
```

Available applications:
```
Apache
Apache Full
Apache Secure
Bind9
Dovecot IMAP
Dovecot Secure IMAP
OpenLDAP LDAP
OpenLDAP LDAPS
OpenSSH
Postfix
Postfix SMTPS
Postfix Submission
```

We can then: either manually allow ports, or allow ports used by an application.

```bash
ufw allow OpenSSH
```

Modify the firewall to allow incoming http, https, smtp:

```bash
vim /etc/ufw/ufw.conf
```
And set `ENABLED=yes` if it is not already set.

```bash
ufw allow ssh # 22/tcp Ouvre le port ssh à tous (que nous pouvons restreindre à certaines adresses)
ufw allow http # 80/tcp Ouverture de http
ufw allow https # 443/tcp Ouverture de https
ufw allow smtp # 25/tcp Ouverture de smtp (envoi des courriels)
ufw enable # Rend actif ufw
```

These commands can also manage ipv6

Verification:

```bash
ufw status
```

```
État : actif

Vers                       Action      De
----                       ------      --
22/tcp                     ALLOW       Anywhere                  
25/tcp                     ALLOW       Anywhere                  
80/tcp                     ALLOW       Anywhere                  
443/tcp                    ALLOW       Anywhere                  
22/tcp (v6)                ALLOW       Anywhere (v6)             
25/tcp (v6)                ALLOW       Anywhere (v6)             
80/tcp (v6)                ALLOW       Anywhere (v6)             
443/tcp (v6)               ALLOW       Anywhere (v6) 
```
Allow startup at boot:

```bash
systemctl enable ufw
```

# Some configuration for online usage

Many default parameters can be modified in /etc

## Configure vim and bash

Uncomment `syntax on` in `/etc/vim/vimrc`, which enables syntax highlighting.

To have command history search by typing the first letters of the command, edit `/etc/inputrc` and remove the leading quote:
```
"\e[5~": history-search-backward
"\e[6~": history-search-forward
```

To make vim the default editor:
```bash
echo "export EDITOR=vim" > /etc/profile.d/editor.sh
```

To increase the number of lines in the command history, create `/etc/profile.d/history.sh` with:
```
# https://wiki.ubuntu.com/Spec/EnhancedBash
shopt -s histappend
PROMPT_COMMAND="history -a; $PROMPT_COMMAND"
export HISTSIZE=5000
export HISTFILESIZE=5000
export GREP_OPTIONS='--color=auto'
```

# Permission and access rights management

## Concepts

All users have an account that identifies them.

Background processes (services) are launched from specially created users. Thus, the **apache** web server is launched from the **www-data** account.

Users can belong to groups, which allows granting permissions to a set of users very easily.

Every file belongs to a user and a group.

Access and execution permissions are then managed by controlling the types of access based on the owner, the group, and other users.

As previously shown, the **ls -l** command displays a file's attributes and thus its permissions.

At file creation, permissions are automatically set based on the system's default value and **umask**:

```bash
umask
```

```
0022
```

```bash
touch test1 #Permet de créer un le fichier test1 s'il n'existe pas ou de mettre à jour sa date de modification à maintenant.
ls -lh test1
```
We then see
```
-rw-r--r-- 1 michaellaunay michaellaunay 0 avril  5 12:17 
```

```bash
umask 027
touch test2
ls -lh test2
```

```
-rw-r----- 1 michaellaunay michaellaunay 0 avril  5 12:18 test2
```
The owner is then the creator, and the group is usually the default group of the user, unless the directory has the SGID bit set, in which case the group is that of the directory.

## Changing the owner or group

The **`chown`** command allows changing the owner and group of a file:
```bash
ls -l /tmp/MonFichier
```
Displays
```
-rw-rw-rw- 1 michaellaunay michaellaunay 0 2009-05-03 19:08 /tmp/MonFichier
```
To change the owner:
```bash
chown root:users /tmp/MonFichier
ls -l /tmp/MonFichier
```
Which displays
```
-rw-rw-rw- 1 root users 0 2009-05-03 19:08 /tmp/MonFichier
```

However, for security reasons (quota management: sushi attack), this command may be restricted to the superuser.

We also have the **`chgrp`** command, which allows changing the group of a file.

## Symbolic and octal permission values

The following tables show the symbolic and octal equivalents of permissions.

  ---------------------- ------------ --------
  PERMISSION             LETTER       VALUE

  Read                   r (read)     4

  Write                  w (write)    2

  Execute / Traverse     x (execute)  1
  ---------------------- ------------ --------

Thus, permissions *rwx* are equivalent to *7*, and *rwxr-xr--* gives *754*.

  ------------ ---------------------------- --------
  PERMISSION   LETTER                       VALUE

  SUID         s if the owner has *x* S 4
               otherwise                    

  SGID         s if the group has *x* S otherwise 2

  Sticky Bit   t if others have *x* T    1
               otherwise                    
  ------------ ---------------------------- --------

Thus, *rwsr-sr-t* is equivalent to *7755*.

If we have an uppercase S or T, it means that the execute permission has not been set.

This doesn't make sense in general and indicates that the execute permission was removed while forgetting to remove the SUID or SGID or Sticky Bit.

Except when using ACLs, where a specific user may have the execute permission, making S or T meaningful again.

### Changing file permissions

The **chmod** command allows modifying file permissions.

#### Numeric mode

Example:

```bash
ls -l MonFichier
```

```
-rw-r--r-- 1 michaellaunay michaellaunay 0 2009-05-03 19:40 MonFichier
```

```bash
chmod 754 MonFichier
ls -l MonFichier  
```

```
-rwxr-xr-- 1 michaellaunay michaellaunay 0 2009-05-03 19:40 MonFichier
```

#### Relative notation (based on existing permissions)

Example:
```bash
ls -l MonFichier
```

```
-rwxr-xr-- 1 michaellaunay michaellaunay 0 2009-05-03 19:40 MonFichier
```

```
chmod u+s,g-x,o-r MonFichier
ls -l MonFichier
```

```
-rwsr----- 1 michaellaunay michaellaunay 0 2009-05-03 19:40 MonFichier
```

Be careful with contradictory modifications:

```bash
echo coucou > /tmp/hello
ls -l /tmp/hello
```

```
-rw-r--r-- 1 michaellaunay michaellaunay 7 2009-05-07 09:45 /tmp/hello
```

```bash
sudo chmod u-w,o+w /tmp/hello
ls -l /tmp/hello
```

```
-r--r--rw- 1 michaellaunay michaellaunay 7 2009-05-07 09:45 /tmp/hello
```

```bash
echo bonjour >> /tmp/hello
```

```
bash: /tmp/hello: Permission non accordée
```

### Absolute notation

Example:

```bash
ls -l MonFichier
``` 

```bash
-rwsr----- 1 michaellaunay michaellaunay 0 2009-05-03 19:40 MonFichier
```

```bash
chmod u=rx,g=rx,o=rx MonFichier
ls -l MonFichier
```

```
-r-xr-xr-x 1 michaellaunay michaellaunay 0 2009-05-03 19:40 MonFichier
```

### Umask

By default, the system applies permissions 0666 for files and 0777 for directories, to which it applies the **umask** filter, which defaults to 0022. The resulting permissions are then 0644 (rw-r--r--) for files and 0755 (rwx-r-xr-x) for directories.

It is possible to change the umask value by calling **umask newvalue**.

# ACL

The Unix permission management mechanism covers 95% of use cases.

There remain some uncovered cases, such as assigning modification rights for a file to a user without having to ask the administrator to create a group (which lacks a bit of flexibility).

We may also want to associate new attributes with files, for example to manage security information.

Conversely, it is very difficult to restrict the permissions of a user in a given group for a single file.

This need is addressed by the implementation of Access Control Lists.

ACLs rely on the extended attributes mechanism.

To make them available, the partition must be mounted with the *acl* and *user_xattr* options (adjust */etc/fstab* accordingly).

The access functions for *acl* are **getfacl**, **setfacl**, **getfattr**, **setfattr**.

See also the man pages for *acl* and *attr(5)*.

## Extended Attributes

Extended attributes allow for simple management of metadata associated with a file.

It is these extended attributes that will receive the information related to ACLs.

To install the package: **`apt install attr`**

Add the `user_xattr` option to partitions in `/etc/fstab`.

Then use **`setfattr`** to set attributes and **`getfattr`** to display them:
```bash
echo test > MonFichier
setfattr -n user.description -v 'Contient des données de test' MonFichier
ls -l MonFichier
```

```
-rw-r--r-- 1 michaellaunay michaellaunay 5 2009-05-05 08:17 MonFichier
```

```bash
getfattr -d MonFichier
```

```
#file: MonFichier
user.description="Contient des donn\305\251es de test"
```

Note: The presence of extended attributes is not indicated by *ls*.

## ACL Assignment

To verify that ACLs can be enabled:
```bash
grep -i acl /boot/config-`uname -r`
```

```
CONFIG_EXT2_FS_POSIX_ACL=y
CONFIG_EXT3_FS_POSIX_ACL=y
CONFIG_EXT4DEV_FS_POSIX_ACL=y
CONFIG_FS_POSIX_ACL=y
CONFIG_GENERIC_ACL=y
CONFIG_JFS_POSIX_ACL=y
CONFIG_NFSD_V2_ACL=y
CONFIG_NFSD_V3_ACL=y
CONFIG_NFS_ACL_SUPPORT=m
CONFIG_NFS_V3_ACL=y
CONFIG_REISERFS_FS_POSIX_ACL=y
CONFIG_TMPFS_POSIX_ACL=y
CONFIG_XFS_POSIX_ACL=y
```

To install ACLs if needed: *apt-get install acl*.

Then make the partition compatible with ACLs (edit fstab).

Example of permission changes:

```bash
sudo -i
mkdir /tmp/MYDIR
setfacl -m u::rwx,u:michaellaunay:rwx,g::---,o::---,m::rwx /tmp/MYDIR
ls -l /tmp
```

```
drwx------+ 2 root     root    4096 2009-05-04 22:37 MYDIR
```

```bash
su - michaellaunay
touch /tmp/MYDIR/MonFichier
ls -l /tmp/MYDIR/
```

```
-rw-r--r-- 1 michaellaunay michaellaunay 0 2009-05-04 22:50 /tmp/MYDIR/
```

```bash
setfacl -m isabelle:r /tmp/MYDIR/MonFichier
setfacl -m g:users:- /tmp/MYDIR/MonFichier
getfacl /tmp/MYDIR/MonFichier
```

```
getfacl: Removing leading '/' from absolute path names
# file: tmp/MYDIR/MonFichier
# owner: michaellaunay
# group: michaellaunay
user::rw-
user:isabelle:r--
group::r--
group:users:---
mask::r--
other::r--
```

# Processes

## Definition

A process is an instance of a program currently running.

An application consists of one or more processes that collaborate to perform the requested task.

Each process runs in parallel with others.

A process corresponds to an executable file.

Processes use libraries that may be static or dynamic depending on whether they are included in the application code or not.

The extension for dynamic libraries is *.so* (shared object).

A process is launched by another process, establishing a parent-child relationship between processes.

The ancestor process of all others is *init*, which is launched at startup by the kernel.

Its *PID* is 1.

**`Alt+F2`** is a keyboard shortcut to call the launcher.

## Process Attributes

`PID`: Process identifier (Process Identification),

`PPID`: Parent process identifier (Parent Process Identification),

`PGID`: Process group identifier, used to determine the application to which the process belongs,

`UID`: The user account that launched the process,

`GIDs`: The groups of the user that launched the process,

`TTY`: The terminal from which the process was launched,

`NICE`: Priority applied for scheduling,

`CMD`: The command that originated the process.

## Process Lifecycle

A process is in a state that can be "created", "ready", "running", "sleeping", "idle" (waiting for a signal), or "Terminated" = "zombie".

*Created* corresponds to the process state at creation when variables are not yet set.

*Ready* the process is in memory with variables set.

*Running* the process is executing.

*Sleeping* the process has been preempted.

*Idle* the process is waiting for a signal.

*Zombie* the process has finished execution, and the exit code is awaiting reading.

See: <http://en.wikipedia.org/wiki/Process_states>

## Types of Processes

We distinguish between standard processes and daemons, which are Unix services.

Daemons run in the background and typically have process 1 as their parent.

Daemons are started and stopped via scripts located in **/etc/init.d**.

## Sending Signals to Processes

Sending signals to a process is done using the **kill** or **pkill** command.

Processes can establish event-based communication between themselves using signals.

Only signals **9** **SIGKILL**, and **SIGSTOP** cannot be caught.

## Process management commands

### free

The **`free`** command displays the memory resources consumed.

### fuser

The **`fuser`** command lists the processes accessing a file.

### ldd

The **`ldd`** command displays the list of libraries used by an executable.

### lsof

The **`lsof`** command displays the files opened by a process **`lsof -p PID`**.

### nice

The **`nice`** and **`renice`** commands allow modifying the execution priority.

### pgrep

The **`pgrep`** command searches for a process by its name.

### ps

The **`ps`** command displays the currently running processes.

### pstree

The **`pstree`** command displays the process tree.

### top

The **`top`** command displays the list of processes sorted by decreasing resource consumption.

### uptime

The **`uptime`** command displays system uptime, the number of connected users, and the system load.

## Background / Foreground / Detachment

To run a process in the background, we can either end the command line with **``&``**, or run the command, press **`Ctrl+z`**, then **`bg`**.

When pressing **`Ctrl+z`**, the **`fg`** command brings the process back to the foreground.

The **`jobs`** command lists suspended processes, which we can then resume with **fg num\_job**.

Processes whose parent dies without waiting for their status are attached to *init*.

## Interrupting a process to run it in the background

To run a command that is currently running in the foreground as a background task, you must:
1. **Suspend the process** launched from the terminal using `Ctrl+Z`.
    - This places the job in a paused state (in **Stopped**).
3. **Resume the job in the background** using `bg`.
    - The job then continues execution in the **background** (Status: **Running**).
3. **Detach the process** from the current terminal so it does not terminate when the terminal is closed, using the `disown` command. This way, the shell no longer "owns" the task, and you can close the terminal; the command will continue running until completion.

> **Note:** After `disown`, you will no longer be able to "resume" the job in the same terminal using `fg`. In other words, you lose the ability to interact directly with this job as if it were a attached task.

If you know from the start that you want a command to run independently of the terminal, you can run it with `nohup`:

```bash
nohup ma_commande_longue &
```

 It will automatically be **detached** from the terminal that launched it (and typically redirects output to a file `nohup.out` if you do not specify otherwise).

## Adjusting priorities

Processes have fixed priorities ranging from -20 (highest) to +19.

The *scheduler* manages the execution order of processes based on this priority.

By default, a process is launched with priority +10.

Only the administrator can assign negative priorities to processes.

The **`nice[COMMAND [ARG]]`** command allows launching a command with priority *p* if you pass the option *-n p*.

The **`renice`** command allows modifying the priority of a process.

# Task scheduling

Under Unix, two daemons are responsible for task scheduling: **atd**, which allows scheduling delayed tasks, and **crond**, which allows scheduling repetitive tasks.

## The crontab command

**`crond`** is a service that can be scheduled using the **`crontab`** command.

**`crontab -l`** lists the commands already scheduled for the current user.

**`crontab -e`** allows editing the file of scheduled commands for the current user.

The editor used by **`crontab -e`** is the one specified by the *EDITOR* variable.

## The system crontab file

It is possible to directly edit the `/etc/crontab` file or those contained in `/var/spool/cron/crontabs/\${USER}`.

The format of the file is the same as when editing with *`crontab -e`*:

  ---------- -------- ------------- -------- ------------------- ----------
  Minutes    Hours    Day of month  Month    Day of week         Command
  ---------- -------- ------------- -------- ------------------- ----------
  (0-60)     (0-24)   (1-31)        (1-12)   (0-6) (0 for Sunday)  a script

The wildcard \*\*\*\*\* indicates that all values are accepted.

For system *cron* files, a *User* column is inserted just before the *Command* column. This allows specifying under which user the command should be executed.

Example:

```bash
sudo crontab -l
```

```
# m h  dom mon dow   command
00 4 * * * /usr/bin/webalizer -c /etc/webalizer/www_ecreall.conf
10 4 * * * /usr/bin/webalizer -c /etc/webalizer/ssl_ecreall.conf
* * * * * /root/load.sh update
0 * * * * /root/load.sh graph > /dev/null
```

```bash
sudo cat /etc/crontab
```

```
    # /etc/crontab: system-wide crontab
    # Unlike any other crontab you don't have to run the `crontab'
    # command to install the new version when you edit this file
    # and files in /etc/cron.d. These files also have username fields,
    # that none of the other crontabs do.

    SHELL=/bin/sh
    PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

    # m h dom mon dow user    command
    17 *  * * *   root    cd / && run-parts --report /etc/cron.hourly
    25 6  * * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
    47 6  * * 7   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
    52 6  1 * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
    #
```

On most distributions, *`/etc/crontab`* runs scripts contained in *`/etc/cron.hourly`*, *`/etc/cron.daily`*, *`/etc/cron.weekly`*, *`/etc/cron.monthly`*. To add a task, simply add a script to the desired directory.

The files *`/etc/cron.allow`* and *`/etc/cron.deny`* allow listing users who can schedule tasks, if they exist.

## The at command

**`at`** allows running a command at a specified time; the command uses the **`atd`** daemon.

**`atq`** displays the list of commands waiting to be executed.

**`atrm`** allows deleting a scheduled command.

Example:
```bash
apt install mailutils # Pour avoir la commande mail
at 6:45; mail -s "Debout" michaellaunay@ecreall.com < reveil.msg
```

The files *`/etc/at.allow`* and *`/etc/at.deny`* function similarly to `cron`, listing users who can or cannot run **`at`**.

# Users and groups

Unix is a multi-user system.

Every file is associated with an owner and a group.

Permission management depends on the concepts of user, owner, group, and others.

This implies:

> -   the existence of a user account database,
> -   the existence of a user group database,
> -   that every file has a user owner and a group owner,
> -   that every process inherits the rights of the user who launched it, and therefore all the rights of the user's groups,
> -   that the user *root* has all rights to manage the system.

## What is a user?

Each Unix system user is associated with a unique identifier that allows authentication and access to their account.

At login, the system asks the user for their password.

Upon successful connection, the system associates the user with the corresponding **UID** (**User IDentification**).

The system also associates the user with a **GID** (**Group IDentification**), which is the user's primary group.

These numbers are used to manage file permissions. Commands like *ls* will then map the numbers to user and group names.

A **UID** is associated with a home directory and a shell.

UID 0 designates the **root** user.

A user may not be a physical person but the execution user of a daemon.

Consequently, the **UID** values for physical users typically start from 1000.

## What is a group?

Groups allow creating sets of users to collectively manage permissions.

Typically, creating a user also creates their primary group, which has the same group identifier and **GID** as the user's **UID**.

## Account management

### Adding a user

Creating a new user can be done using the **`useradd`** or **`adduser`** commands; the latter is preferable as it is interactive.

## Deleting a user

The **`userdel`** command allows deleting a user.

With the *`-r`* option, this command will also delete the user's home directory.

## Disabling a User Account

One of the cleanest ways to prevent a user from logging in is to assign them the **`nologin`** shell:

```bash
sudo usermod -s /usr/sbin/nologin indesirable
```

## Changing a User's Password

The **`passwd`** command allows *root* to change a user's password.

If we are a regular user, the command will prompt for the old password.

The **`chpasswd`** command allows for scripting password changes.

## Displaying User Information

The **`id`** command displays user information:

```bash
id
```

```
uid=1000(michaellaunay) gid=1000(michaellaunay) groupes=4(adm),20(dialout),24(cdrom),25(floppy),29(audio),30(dip),44(video),46(plugdev),107(fuse),111(lpadmin),112(admin),1000(michaellaunay)
```

The **`groups`** command displays group information:

```bash
groups
```

```
michaellaunay adm dialout cdrom plugdev lpadmin admin sambashare
```

The **`who`** command shows who is currently logged in on the machine.

The **`whoami`** command shows under which identity we are logged in.

## Modifying User Information

The **`usermod`** command allows modifying all properties of a user.

Run *`man usermod`*

The **`chsh`** command allows changing the login shell.

The **`chfn`** command allows changing the user's description.

## Switching Identities

The **`su`** command allows switching identities. **su -** will also use the user's environment.

The **`sudo`** command allows executing a script or command as *root*. **sudo -i** allows logging in as *root* on *Ubuntu*.

## Group Management

### Creating a Group

Similar to users, we can use **`addgroup`** or **`groupadd`**.

### Displaying Group Information

The **`groups`** command, already seen, displays membership information.

#### Adding a User to a Group

We use the **`usermod`** command as follows:

```bash
sudo usermod -a -G cdrom,dev michaellaunay
```

#### Adding a User to the Administrators Group

usermod -a -G sudo username

#### Changing the Primary Group

The **`newgrp`** command allows changing the primary group.

#### Modifying a Group

To modify a group, we can use the **`groupmod`** command.

#### Deleting a Group

The **`groupdel`** command allows deleting a group.

#### The /etc/passwd File

The */etc/passwd* file contains the definition of all user accounts.

#### The /etc/shadow File

The */etc/shadow* file contains the passwords for accounts defined in */etc/passwd*.

#### The /etc/group File

The */etc/group* file contains the definition of all groups.

# LDAP
[[LDAP]]
# Versioning Configuration Changes
Modifying configuration files in the **/etc** directory can quickly lead to errors.
The best approach is to version the changes and use `etckeeper`.
This is a collection of tools designed to maintain the entire **/etc** directory (where configuration files are typically stored) under a version control system, such as Git or Mercurial.

It will help us track who made what changes and when, and revert to a previous configuration version if necessary. `etckeeper` can automatically perform commits during the installation of new packages, and it can also be used manually to track changes.

We can use the following command:
```bash
sudo apt-get install etckeeper
```

After installation, initialize the **/etc** directory with the following command:
```bash
sudo etckeeper init
```

Finally, make an initial commit:
```bash
sudo etckeeper commit "Initial commit"
```

Now, every time we make changes to a file in **/etc**, we can commit with `etckeeper commit "<message>"`. And every time we install or update packages with `apt`, `etckeeper` will automatically record the changes.

# Syslog
**Syslog** is the system responsible for logging system messages.

The **klogd** daemon logs kernel, authentication, and connection messages, while **syslogd** records mail send/receive messages, errors, etc.

Message files are located in */var/log*

**syslogd** is configured using the */etc/syslog.conf* file. This file specifies message sources and their associated destinations (file, tty, application, or syslog on another machine).
To take effect, changes to the configuration file must be followed by a *kill 1 \$PID\_SYSLOG*.

However, many programs do not use *syslog*, such as *CUPS*, *Samba*, etc.

To prevent log files from consuming excessive disk space, they are regularly compressed by **logrotate**, whose configuration can be modified by editing **/etc/logrotate**.

The **dmesg** command displays kernel messages.

### Modifying logrotate Configuration

Logrotate has a default configuration contained in \"/etc/logrotate.conf\", followed by a directory containing service-specific configurations to supplement or override the default.

It is common for legal reasons to retain logs for one or two years, depending on the nature of users and services. Typically, we keep 104 weeks of connection logs, 52 weeks of navigation logs, and 14 weeks for other services.

To modify the default configuration to 14 weeks, edit \"/etc/logrotate.conf\":

> -   Replace \"rotate 4\" with \"rotate 14\" to retain 3 months of logs by default
> -   Uncomment \"compress\" to compress old log files
> -   Add delaycompress for each old log file
> -   Limit the size of a log file to 100M

Thus, /etc/logrotate.conf should contain:
```
rotate 14
compress
delaycompress
size 100M
```   

Then, change \"rotate X\" to \"rotate 104\" in the service configuration files located in the \"/etc/logrotate.d/\" directory.
For example, modify \"/etc/logrotate.d/apache2\" to set rotate to 104, and edit \"/etc/logrotate.d/rsyslog\" to adjust authentication service logs.

# Disk Devices and File Systems

### Hard Disks Under Linux

The physical organization of a disk consists of stacked platters divided into concentric tracks.

Each track contains a certain number of 512-byte sectors.

The set of tracks accessible without moving the read heads constitutes a cylinder.

See <http://fr.wikipedia.org/wiki/Disque_dur>.

Disk device naming depends on their type and how they are managed by the BIOS.

Thus, sda, sdb refer to hard disks, while nvme0n1p7 refers to an SSD mounted on an NVMe connector.

Since 2013, device naming follows *ifname* rules, see:
<https://access.redhat.com/documentation/fr-fr/red_hat_enterprise_linux/7/html/networking_guide/sec-understanding_the_device_renaming_procedure>

### Concepts

A disk is "partitioned" into partitions.

The first sector contains the MBR (Master Boot Record), which describes the table of the first four partitions and also contains the primary loader code.

One of the four primary partitions can be of type extended and contain logical partitions, which are then chained together.

Partition size is given in number of cylinders, which determines the number of sectors in the partition.

A partition has a type that defines its usage, for example 83 for Linux, 82 for swap, 5 for an extended partition, etc.

### File Systems

A file system is a data structure that allows storing and organizing information in files.

A file system is typically stored in a partition, but it can also be stored on a removable disk (USB) or within a file.

### Partitions

Partition numbering is achieved by appending the partition number to the device name. Thus:

    sda is the first full disk
    sda1 is the first partition
    sda4 is generally the extended partition
    sda5 is the first logical partition
    sdb is the second disk

### Partitioning Utilities

Historically, the command used to create partitions was **fdisk**, but it is limited to partitions smaller than 2TB.

It has been replaced by the **parted** command and its graphical version **gparted**, which allows creating and resizing existing partitions, but requires installing the package.

The **partprobe** command informs the system that we have modified the partition table.

### Standard Filesystem Hierarchy and FHS Organization

The Filesystem Hierarchy Standard (FHS) is the standard Unix organization used by Linux.

Everything is a file. Devices (scanner, printer, etc.) are manipulated as files into which we read and write.

#### / Filesystem Tree

/ is the root, containing:

    * /bin contains system executables,
    * /boot contains boot files,
    * /dev contains devices as files that can be read or written,
    * /etc contains configuration files and those required for booting,
    * /home contains user directories,
    * /lib contains shared libraries and kernel modules in the subdirectory modules,
    * /mnt contains temporary mount points,
    * /proc contains kernel states,
    * /root is the directory of the superuser root,
    * /sbin contains superuser executables,
    * /sys contains device characteristics and information such as manufacturer name and connected buses,
    * /tmp contains temporary files related to application or service execution, which are cleared on reboot,
    * /usr contains non-essential system resources (Unix System Resources),
    * /var contains files such as databases, HTML pages, emails, and logs

-   For a more complete description, see <http://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard>

#### /usr Filesystem Tree

**/usr** contains:

    * /usr/bin/ User binaries,
    * /usr/include/ Headers for shared libraries,
    * /usr/lib/ Shared libraries for user software,
    * /usr/local/ Hierarchy for local data.
    * /usr/sbin/ Administrator binaries,
    * /usr/share/ Platform-independent files (non-binary),
    * /usr/src/ Kernel sources,

#### /var Filesystem Tree

**/var** contains:

> -   /var/lib/ Persistent data such as databases,
> -   /var/lock Lock files,
> -   /var/log Log files
> -   /var/mail Mail if the configuration specifies that they should be stored here
> -   /var/run Runtime information for daemons
> -   /var/spool Processing queues (mail, printing, etc)
> -   /var/tmp Temporary files to preserve across reboots

### Formatting a Partition

The **mkfs** command is used to format a partition. The filesystem type is chosen at this time, for example: **mkfs.ext3**.

### Mounting / Unmounting a Partition

A filesystem becomes accessible after its *mounting*, either at boot time or using the **mount** command.

Unmounting is done using the **umount** command.

The **sshfs** command allows mounting a remote disk via the **ssh** protocol. To unmount a filesystem mounted with sshfs: **fusermount -u mount_point**.

### Mount Tables: /etc/fstab

The **/etc/fstab** file contains the mounts to be performed at boot time or for which *root* has authorized manual mounting.

### System Tables, Inodes

A filesystem is composed of different system tables:

> -   The superblock containing size and mount status information.
> -   The *inodes* table (index node), which maps each file to a unique identification number and holds access rights and ownership information.
> -   Directories, which are a mapping table from *inode* to filename.

The **ls -i** command displays the inode of a file.

Notes:

> -   *Inodes* do not contain the filename.
> -   A *filesystem* is limited in *inodes*.

### Journaling

Journaling allows recording of file and directory tree manipulations.

For some filesystems, it also records differences, enabling a return to a previous state.

Simple systems still allow reverting to the last consistent state in case of system crash.

However, power outages can lead to inconsistent states due to the write cache of hard disks.

Upon machine restart, journaling accelerates disk diagnostics.

**ext3** is a simple journaling filesystem.

### File Recovery

Journaling on ext3 and newer filesystems such as ext4 can help recover deleted files. Shut down the computer and boot from external media, such as a live USB drive. Switch to root and install extundelete in the live environment.

    apt install extundelete

Identify the partition containing the files to restore using the **lsblk** command. Then run the **extundelete** command:

    sudo extundelete /dev/sda6 --restore-directory /home/michaellaunay/Maildir/cur/ --after 1636239600

Where \--restore-directory specifies the directory where you want to recover files, and \--after specifies the date from which you want to recover files (in seconds since January 1, 1970; you can use datetime).

### Filesystem Checking

The **`df`** command lists mounted filesystems.

The **du** command calculates the size of a directory tree.

The **`fsck`** command checks the status of a partition.
WARNING! Do not use it on mounted partitions.

The **`e2label`** command assigns a name to a *filesystem*.

The **`hdparm`** command, with the *-t* option, shows disk performance.

### Mounting Removable Devices

The **`lsusb`** command lists connected USB devices.

The **`lspci`** command lists connected PCI devices.

When the kernel detects a block or character device, a corresponding device is added in *`/dev`* by the **`udevd`** daemon of the **`udev`** system.

The **`udev`** system manages unique device names and keeps *`/dev`* consistent with the devices present.

**`udev`** configuration files are located in *`/etc/udev`*.
Rules can be defined in *`/etc/udev/rules.d`*, which are evaluated in lexicographical order.

The **`hald`** daemon (Hardware Abstraction Layer) is notified by **`udev`** of a new device (rule *`/etc/udev/rules.d/90-hal.rules`*).

**`HAL`** then identifies the type of connected devices, the filesystem, and associates the content with an application type based on information such as *VendorId* or *ProductId*.

The device database is located in the directory *`/usr/share/hal/fdi/`*:
```bash
grep -rl ipod /usr/share/hal/fdi/*
```

```
/usr/share/hal/fdi/information/10freedesktop/10-usb-music-players.fdi
```

Once the device is fully identified, **HAL** sends a message on the **D-Bus** communication bus.

Graphical environment applications then mount the device and make it accessible to the user.

Under **gnome**, the behavior can be modified via the file manager **nautilus** in Edit-Preferences-Disks\*\*.

Example of persistent names given by udev: :
```bash
ls -lR /dev/disk
```

```
/dev/disk:
total 0
drwxr-xr-x 2 root root 260 avril 18 22:11 by-id
drwxr-xr-x 2 root root  80 avril 18 22:11 by-partlabel
drwxr-xr-x 2 root root 100 avril 18 22:11 by-partuuid
drwxr-xr-x 2 root root 160 avril 18 22:11 by-path
drwxr-xr-x 2 root root 100 avril 18 22:11 by-uuid

/dev/disk/by-id:
total 0
lrwxrwxrwx 1 root root  9 avril 18 22:11 ata-ST8000VN0022-2EL112_ZA1F9KQR -> ../../sda
lrwxrwxrwx 1 root root 10 avril 18 22:11 ata-ST8000VN0022-2EL112_ZA1F9KQR-part1 -> ../../sda1
lrwxrwxrwx 1 root root 13 avril 18 22:11 nvme-eui.0025385491b00f2f -> ../../nvme0n1
lrwxrwxrwx 1 root root 15 avril 18 22:11 nvme-eui.0025385491b00f2f-part1 -> ../../nvme0n1p1
lrwxrwxrwx 1 root root 15 avril 18 22:11 nvme-eui.0025385491b00f2f-part2 -> ../../nvme0n1p2
lrwxrwxrwx 1 root root 13 avril 18 22:11 nvme-Samsung_SSD_970_EVO_Plus_1TB_S4EWNF0M403887L -> ../../nvme0n1
lrwxrwxrwx 1 root root 15 avril 18 22:11 nvme-Samsung_SSD_970_EVO_Plus_1TB_S4EWNF0M403887L-part1 -> ../../nvme0n1p1
lrwxrwxrwx 1 root root 15 avril 18 22:11 nvme-Samsung_SSD_970_EVO_Plus_1TB_S4EWNF0M403887L-part2 -> ../../nvme0n1p2
lrwxrwxrwx 1 root root  9 avril 18 22:11 usb-Generic_STORAGE_DEVICE-0:0 -> ../../sdb
lrwxrwxrwx 1 root root  9 avril 18 22:11 wwn-0x5000c500b5c4d662 -> ../../sda
lrwxrwxrwx 1 root root 10 avril 18 22:11 wwn-0x5000c500b5c4d662-part1 -> ../../sda1

/dev/disk/by-partlabel:
total 0
lrwxrwxrwx 1 root root 15 avril 18 22:11 'EFI\x20System\x20Partition' -> ../../nvme0n1p1
lrwxrwxrwx 1 root root 10 avril 18 22:11  Sauvegardes -> ../../sda1

/dev/disk/by-partuuid:
total 0
lrwxrwxrwx 1 root root 15 avril 18 22:11 54795468-79c2-48ce-9c7e-f6bd6aea6914 -> ../../nvme0n1p2
lrwxrwxrwx 1 root root 15 avril 18 22:11 e9a9f238-ec93-4777-82e8-cbea7c8cf986 -> ../../nvme0n1p1
lrwxrwxrwx 1 root root 10 avril 18 22:11 eeb50a63-ec05-4e34-b673-b90bc5ea2cfa -> ../../sda1

/dev/disk/by-path:
total 0
lrwxrwxrwx 1 root root  9 avril 18 22:11 pci-0000:00:14.0-usb-0:1:1.0-scsi-0:0:0:0 -> ../../sda
lrwxrwxrwx 1 root root 10 avril 18 22:11 pci-0000:00:14.0-usb-0:1:1.0-scsi-0:0:0:0-part1 -> ../../sda1
lrwxrwxrwx 1 root root  9 avril 18 22:11 pci-0000:00:14.0-usb-0:5:1.0-scsi-0:0:0:0 -> ../../sdb
lrwxrwxrwx 1 root root 13 avril 18 22:11 pci-0000:03:00.0-nvme-1 -> ../../nvme0n1
lrwxrwxrwx 1 root root 15 avril 18 22:11 pci-0000:03:00.0-nvme-1-part1 -> ../../nvme0n1p1
lrwxrwxrwx 1 root root 15 avril 18 22:11 pci-0000:03:00.0-nvme-1-part2 -> ../../nvme0n1p2

/dev/disk/by-uuid:
total 0
lrwxrwxrwx 1 root root 10 avril 18 22:11 0a2768a9-34ac-4944-83a2-2e10ed4c48a5 -> ../../sda1
lrwxrwxrwx 1 root root 15 avril 18 22:11 aad5ec2d-1dce-4a2b-8b07-2cd2bef72410 -> ../../nvme0n1p2
lrwxrwxrwx 1 root root 15 avril 18 22:11 C3AC-80CA -> ../../nvme0n1p1
```
See:

> <https://doc.ubuntu-fr.org/udev>
> <https://web.archive.org/web/20100417131709/www.unixgarden.com/index.php/programmation/decouvertes-et-experimentation-avec-d-bus>

# Smartd Utility

Smart stands for **Self-Monitoring, Analysis and Reporting Technology**, a self-monitoring technology implemented by certain hard drives.

The purpose of this technology is to allow tracking of the "normal" wear of internal disks.

When the disks used support **smart** information, it becomes possible to check their status, as well as to run a daemon that alerts us in case of risk.

The control is done at the cost of a slight performance loss.

Installation:

```bash
sudo apt-get install smartmontools
```

The smartd daemon is then installed and can notify the administrator by email when the disk status information reaches the alert thresholds.

The check is performed at startup and can be modified by editing */etc/smartd.conf*.

If disk errors cannot be corrected, it is strongly recommended to replace the disk\...

Be cautious with the use of *smart* with *RAID*, which can cause issues with certain controllers.

To check if smart is enabled on the disk:

```bash
sudo smartctl -i /dev/sda
```

```bash
smartctl version 5.38 [x86_64-unknown-linux-gnu] Copyright (C) 2002-8 Bruce Allen
Home page is http://smartmontools.sourceforge.net/


=== START OF INFORMATION SECTION ===
Device Model:     FUJITSU MHW2160BH PL
Serial Number:    K10FT7A25Y3B
Firmware Version: 0084001E
User Capacity:    160 041 885 696 bytes
Device is:        Not in smartctl database [for details use: -P showall]
ATA Version is:   8
ATA Standard is:  ATA-8-ACS revision 3b
Local Time is:    Sun May 24 18:33:45 2009 CEST
SMART support is: Available - device has SMART capability.
SMART support is: Enabled
```

```bash
smartctl -A /dev/sda
```

```
smartctl version 5.38 [x86_64-unknown-linux-gnu] Copyright (C) 2002-8 Bruce Allen
Home page is http://smartmontools.sourceforge.net/
```
To enable it if necessary:
```bash
sudo smartctl -s /dev/sda
```

Checking the status of a disk:
```
=== START OF READ SMART DATA SECTION ===
SMART Attributes Data Structure revision number: 16
Vendor Specific SMART Attributes with Thresholds:
ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
  1 Raw_Read_Error_Rate     0x000f   100   100   046    Pre-fail  Always       -       182781
  2 Throughput_Performance  0x0005   100   100   030    Pre-fail  Offline      -       39256064
  3 Spin_Up_Time            0x0003   100   100   025    Pre-fail  Always       -       1
  4 Start_Stop_Count        0x0032   099   099   000    Old_age   Always       -       603
  5 Reallocated_Sector_Ct   0x0033   100   100   024    Pre-fail  Always       -       8589934592000
  7 Seek_Error_Rate         0x000f   100   100   047    Pre-fail  Always       -       1690
  8 Seek_Time_Performance   0x0005   100   100   019    Pre-fail  Offline      -       0
  9 Power_On_Hours          0x0032   080   080   000    Old_age   Always       -       10494
 10 Spin_Retry_Count        0x0013   100   100   020    Pre-fail  Always       -       0
 12 Power_Cycle_Count       0x0032   100   100   000    Old_age   Always       -       564
192 Power-Off_Retract_Count 0x0032   100   100   000    Old_age   Always       -       9
193 Load_Cycle_Count        0x0032   079   079   000    Old_age   Always       -       422760
194 Temperature_Celsius     0x0022   100   100   000    Old_age   Always       -       42 (Lifetime Min/Max 14/55)
195 Hardware_ECC_Recovered  0x001a   100   100   000    Old_age   Always       -       166
196 Reallocated_Event_Count 0x0032   100   100   000    Old_age   Always       -       453509120
197 Current_Pending_Sector  0x0012   100   100   000    Old_age   Always       -       0
198 Offline_Uncorrectable   0x0010   100   100   000    Old_age   Offline      -       0
199 UDMA_CRC_Error_Count    0x003e   200   200   000    Old_age   Always       -       0
200 Multi_Zone_Error_Rate   0x000f   100   100   060    Pre-fail  Always       -       10052
203 Run_Out_Cancel          0x0002   100   100   000    Old_age   Always       -       3732309344292
240 Head_Flying_Hours       0x003e   200   200   000    Old_age   Always       -       0
```
Reading the result:

TYPE:
	Old_age: indicates that an exceedance is not critical; we have simply exceeded the value guaranteed by the manufacturer.
	Pre-fail: indicates that any exceedance risks causing disk failure.

UPDATED:
	Always: the value is kept up to date.
	Offline: the value is calculated only during tests.

VALUE: The current value of the disk. A value between 100 and 255 generally indicates good disk health.

WORST: The worst value recorded by the disk.

THRESH: The threshold value below which the disk begins to suffer.

RAW VALUE: is the conversion of VALUE into the units used by the manufacturer.

There are several types of tests to update the values:

offline: the disk must not be mounted.
short: short test on performance, electrical issues, and physical reads/writes.
long: longer version of the previous.

Launching a test:

```bash
sudo smartctl -t long /dev/sda
```

```
smartctl version 5.38 [x86_64-unknown-linux-gnu] Copyright (C) 2002-8 Bruce Allen
Home page is http://smartmontools.sourceforge.net/

=== START OF OFFLINE IMMEDIATE AND SELF-TEST SECTION ===
Sending command: "Execute SMART Extended self-test routine immediately in off-line mode".
Drive command "Execute SMART Extended self-test routine immediately in off-line mode" successful.
Testing has begun.
Please wait 92 minutes for test to complete.
Test will complete after Sun May 24 20:18:57 2009

Use smartctl -X to abort test.
```

To view the result, either check the *logs* or:

```bash
sudo smartctl -c /dev/sda
sudo smartctl -l selftest /dev/sda
sudo smartctl -A /dev/sda
```

Configuring **smartd**:

The man page for **smartd** provides all the information needed to configure the daemon that monitors disk status.

Information:

> -   <http://fr.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology>
> -   <http://linux-attitude.fr/post/Soyez-encore-plus-a-lecoute-de-vos-disques>

# RAID Mounts

RAID (Redundant Array of Independent Disks) allows increasing fault tolerance or achieving faster or larger storage space than what would be possible with a single disk.

Fault tolerance is achieved either through mirroring or parity calculation.

Performance is achieved through disk multiplexing, for example, a 4-byte word has each of its bytes written in parallel across 4 different disks.

Concatenation allows virtually having a single disk whose capacity is the sum of each individual disk.

See: <http://fr.wikipedia.org/wiki/RAID_(informatique)>

## RAID 0

We seek performance without fault tolerance.

## RAID 1

Information is duplicated across disks, which are therefore mounted in mirror.

## RAID 5

Requires a minimum of 3 disks.

Information is stored in stripes (strip).

For example, for a 3-disk system, two data stripes and one parity stripe are written alternately across the 3 disks.

Parity stripes are written alternately across all disks to increase resilience against failures.

They are calculated by performing an exclusive OR (XOR) of the previous data stripes.

## Managing software RAID with Linux

The **`mdadm`** command allows managing *RAID* disks.

The **`mdadm \--create`** command initializes a *RAID* disk.

The **`mdadm \--detail /dev/mdX`** command displays the status of a *RAID*.

The **`mdadm \--daemonise /dev/mdX`** command starts the *RAID*.

The file *`/etc/mdadm/mdadm.conf`* contains the configuration used by `mdadm` at boot.

The **`mdadm \--detail \--scan \--verbose`** command retrieves the configuration and, if necessary, stores it in *`/etc/mdadm/mdadm.conf`* for the next boot.

Link: <http://doc.ubuntu-fr.org/raid_logiciel>

Example of disk creation:

```bash
sudo fdisk /dev/sda #Pour la création de /dev/sda1
sudo fdisk /dev/sdb #Pour la création de /dev/sdb1
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sda1 /dev/sdb1
sudo mdadm --daemonise /dev/md0
```

Otherwise, by editing /etc/mdadm/mdadm.conf, you can add:

```
#ARRAY /dev/md0 level=raid1 num-devices=2 devices=/dev/sda1,/dev/sdb1
```

*RAID* devices appear under */dev/md\#*.

# LVM

**`LVM`** `Logical Volume Manager` sits between the kernel and disk partitions to enable:

> -   resizing partitions,
> -   concatenating disks,
> -   creating snapshots of the file system.

Its setup must be done during partitioning (type 8E).

*`GRUB`* does not work with *LVM*, so you must either use *Lilo* or reserve LVM for */home*.

Glossary:

**PV** *Physical Volume* is a disk or set of disks used by *LVM*,

**VG** *Volume Group* is a collection of PVs,

**LV** *Logical Volume* is a portion of the *VG* viewed by the user as if it were a partition,

**PD** *Physical Device* is a set of partitions on a disk used by *LVM*,

**PE** *Physical Extent* is the smallest unit of data managed by LVM (\~= 4MB).

The *LVM* modules must be loaded with *modprobe dm\_load*.

The **`vgscan`** command starts *LVM*.

The **`pvcreate`** command creates a physical volume.

The **`vgcreate`** command groups the *PV* into a volume group.

The **`lvcreate`** command creates the logical volume.

Do not forget to format a logical volume before using it; we typically use *mkfs*.

The **`lvextend`** command modifies the size of an *LV*.

To resize the file system, we use the **`resize2fs`** command after unmounting the file system.

# Python

See [[Python]]

# Boot initialization

See [[Initialisation système et des services]]

# Modules

The Linux kernel is modular.

Many devices are not managed in the kernel but in modules that are loaded on demand.

The **`modprobe`** command loads a module directly by its name.

The **`lsmod`** command shows which modules are already loaded.

The **`rmmod`** command removes a module from the kernel.

It is possible to permanently integrate modules into the kernel by recompiling it.

# Network configuration and TCP/IP tools

### Introduction

The BSD Unix was one of the first platforms to support the TCP/IP protocol stack.

In this tradition, GNU/Linux is rich in TCP, UDP, ICMP tools.

TCP stands for Transmission Control Protocol.

IP: Internet Protocol.

UDP: User Datagram Protocol.

ICMP: Internet Control Message Protocol.

On Ubuntu, the installation configures the network interface as a DHCP client (Dynamic Host Configuration Protocol).

Many programs communicate with each other on the machine using the loopback interface named *localhost* and address *127.0.0.1*, even when the connection does not leave the machine.

Links:

> -   <http://fr.wikipedia.org/wiki/Tcp>
> -   <http://fr.wikipedia.org/wiki/Internet_Protocol>

### Automatic configuration

The DHCP protocol allows requesting an IP address and connection parameters such as the subnet mask, DNS, and gateway from a server.

The **dhclient** command allows restarting the negotiation with the server.

Info: <http://fr.wikipedia.org/wiki/DHCP>

### The ip command

The **ip** command displays and modifies all network interfaces.

`ip addr`: Displays IP addresses and all information.
`ip addr show dev em1`: Displays information for device em1.
`ip addr add 192.168.1.1/24 dev em1`: Adds address 192.168.1.1 with mask 24 to device em1.

`ip link`: Manages and displays all network interfaces.
`ip link show dev em1`: Displays information for em1.
`ip -s link`: Displays static interfaces.
`ip link set dev eno12345678 up`: Activates interface eno12345678.
`ip link set dev eno12345678 down`: Deactivates interface eno12345678.

`ip route`: Displays and allows modification of the routing table.

`ip maddr`: Displays and manages multicast addresses.
`ip maddr show dev em1`: Displays multicast information for em1.

`ip neigh`: Displays neighbor objects, i.e., the ARP table for IPv4.
`ip neigh show dev em1`: Displays the ARP cache for interface em1.

The **ip** command allows checking and changing the state or parameters of all types of network devices.
It replaces commands such as **ifconfig**, **iwconfig**, **ifup/ifdown**, and **route**, which we will detail later, as they are still provided by some documentation.

See:

<http://cpham.perso.univ-pau.fr/ENSEIGNEMENT/UERHD/DescriptifCmdIP.pdf>

<https://access.redhat.com/sites/default/files/attachments/rh_ip_command_cheatsheet_1214_jcs_print.pdf>

### ifconfig (deprecated)

Since 20.04, `netplan` should be used.

The **ifconfig** command allows both viewing network parameters and configuring interfaces.
This command is now obsolete and replaced by **ip**, which we will detail later. It can be installed with **apt install net-tools**.
However, it is much simpler but less complete than **ip**.

Example configuration:

```bash
sudo ifconfig eth0 192.168.0.7 netmask 255.255.255.0
```

The configuration made this way is not permanent and will be lost after the next reboot.

To permanently modify the network configuration on Ubuntu versions below 20.04, edit */etc/network/interfaces*.

**`ifconfig`** is replaced by the **ip addr** or **ip a** command.
**`ifconfig eth0 192.168.0.11`** is replaced by **`ip addr add 192.168.0.11/255.255.255.0 dev enxe4b97aef38eb`**.
Names like eth0 are replaced by the **ifname** naming convention to avoid name changes after reboot.

## iwconfig (deprecated)

The **iwconfig** command allows configuring Wi-Fi cards.

## ifup/ifdown (deprecated)

The **ifup** command starts a network interface based on the configuration in */etc/network/interfaces*. Replaced by **ip link set NOM_PERIPHERIQUE up**.

The **ifdown** command stops it. Replaced by **ip link set NOM_PERIPHERIQUE down**.

## route (deprecated)

The **route** command allows viewing and setting the gateway address:

```bash
sudo route add default gw 192.168.0.1
```

Replaced by **ip route**.

In consultation, it is identical to **netstat -nr**.

## ip

The **ip** command is the Swiss Army knife of network configuration. Its package **iproute2** replaces the commands from the **net-tools** package:

### Assign an address

```bash
sudo ip addr add 192.168.0.54/24 dev eth0
```

### Find your address

```bash
sudo ip -4c addr show #-4 affiche uniquement les IPv4, -c pour l'affichage couleur
```

### Activate a network interface

```bash
ip link set eth0 update
```

### Deactivate a network interface

```bash
sudo ip link set eth0 down
```

### Remove an address from an interface

```bash
sudo ip addr del 192.168.0.54 dev eth0
```

### Add a gateway

```bash
sudo ip route add default via 192.168.0.1
```

## Virtual interfaces

Creating virtual interfaces allows assigning multiple IP addresses to a single network card.

This allows, for example, to create a fixed IP address for a DNS entry while redirecting it via the datacenter interface to another IP.

The command line is of the following type:

```bash
sudo ip link add link DEVICE name NAME type vlan
```

See <https://www.systutorials.com/docs/linux/man/8-ip-link/>

### Netplan

**Netplan** is a network configuration tool introduced in Ubuntu starting from version 17.10. On recent versions (including Ubuntu 20.04, 22.04, and 24.04), Netplan replaces the traditional configuration via the `/etc/network/interfaces` file.

It serves as a unified interface to configure the network layer (IP addresses, routes, gateways, DNS, etc.) using **YAML format** configuration files typically stored in `/etc/netplan/`. From these YAML files, Netplan generates a configuration understandable by either **systemd-networkd** (often the default on servers) or **NetworkManager** (often used on workstations).

#### How Netplan Works

1. **YAML File**  
   We edit one (or more) `.yaml` file(s) under `/etc/netplan/`, for example:

    ```yaml
    network:
      version: 2
      renderer: networkd
      ethernets:
        eth0:
          addresses:
            - 192.168.1.10/24
          gateway4: 192.168.1.1
          nameservers:
            addresses: [8.8.8.8, 8.8.4.4]
    ```

2. **`netplan apply` Command**  
   We apply the configuration by running:

    ```bash
    sudo netplan apply
    ```

   Netplan will then generate the configuration files for the chosen tool (systemd-networkd or NetworkManager) and reload the network configuration.

3. **Key Points**

   - **YAML Syntax**: Strict indentation and block-based hierarchy (be careful with spaces vs. tabs).
   - **Renderer**: Specifies which tool manages the configuration (networkd or NetworkManager).
   - **Persistent**: Once your changes are saved, they will remain even after reboot.

#### Advantages of Netplan

- **Centralized Configuration**: Instead of configuring different files (for `interfaces`, `resolv.conf`, etc.), we now only edit one or two YAML files under `/etc/netplan/`.
- **Flexibility**: We can switch between `networkd` and `NetworkManager` by simply changing the `renderer` value.
- **Simplicity**: The YAML syntax is more readable and understandable than the old format, although it may surprise those accustomed to the traditional `/etc/network/interfaces` file.

# Set the Hostname

The **`hostname`** command allows both to view and change the machine's name.

It is now recommended to use the **`hostnamectl`** command, for example as follows:

```bash
sudo hostnamectl set-hostname luciole
```

Indeed, many machines receive their name from the network layer during boot, such as cloud images.

Note that this is not the Fully Qualified Domain Name, but only the machine name without the domain.

It is also possible to permanently change the name via the `/etc/hostname` file.

# Set the Reverse

To avoid being considered a spammer when sending emails, it is necessary to set the server's "reverse" to match the same Fully Qualified Domain Name (FQDN), meaning that if you perform a lookup of the machine's name from its IP address, the result should be the machine name followed by its domain.

To do this, you need to:

    - Verify that in the DNS zone of your registrar, where you registered your domain name, there is a corresponding A record matching the machine's address;
    - Go to the server's administration interface (Scaleway, OVH, Gandi, etc.);
    - Modify the reverse by providing the machine's FQDN.

To verify, simply compare the address obtained with `dig $FQDN_Du_Serveur` with `dig -x $IP_Du_Serveur`.

### Starting and Stopping the Network

The command **/etc/init.d/networking start** allows starting the network layer.

### Name Resolution

The **`dig`** command is used to perform name resolution.

The command **`dig -x $IP_ADDRESS`** is used to perform reverse resolution.

The file **`/etc/resolv.conf`** is used to know the addresses of the DNS servers.

## Modifying the `/etc/hosts` file

The file *`/etc/hosts`* contains the addresses and names of known machines.

It must at least define the loopback and the machine itself.

The values in this file take precedence over DNS resolution.

Example:
```bash
cat /etc/hosts
```

```
127.0.0.1 localhost
127.0.0.1 griffon.ecreall.com griffon
88.191.77.45    griffon.ecreall.com
```

The modification is trivial since it only requires adding a line with the format `$Address $Name1 $Name2`.

To add the machine's domain name and obtain the "fully qualified domain name" (FQDN), simply add it to `/etc/hosts` before the machine's name for the address `127.0.0.1`.

To verify the `fqdn`, we will use the command `dnsdomainname` or `hostname -f`.

# Network testing tools and commands

## ping

The **ping** command sends ICMP packets to a remote machine to test network connectivity.

## host

Another domain name resolution utility.

## Traceroute

The **traceroute** command shows the network nodes between us and the target machine.

## netstat

The **netstat** command displays the status of network connections.

**`netstat -tp`** shows open connections and their associated processes.

Example:
```bash
sudo netstat -taupe
```

```
Connexions Internet actives (serveurs et établies)
Proto Recv-Q Send-Q Adresse locale          Adresse distante        Etat       User       Inode       PID/Program name
tcp        0      0 luciole.local:34978     ecs.amazonaws.com:www   ESTABLISHED michaellaunay 53652       11400/gvfsd-http
tcp        1      0 luciole.local:35516     ecs.amazonaws.com:www   CLOSE_WAIT  michaellaunay 50142       11400/gvfsd-http
tcp        1      0 luciole.local:50217     ecs.amazonaws.com:www   CLOSE_WAIT  michaellaunay 53380       11400/gvfsd-http
tcp        1      0 luciole.local:35515     ecs.amazonaws.com:www   CLOSE_WAIT  michaellaunay 50135       11400/gvfsd-http
tcp        0      0 luciole.local:34979     ecs.amazonaws.com:www   ESTABLISHED michaellaunay 53668       11400/gvfsd-http

```

This shows connections to Amazon's cloud. A *cat /proc/11400/cmd* command reveals:

```bash
sudo cat /proc/11400/cmd
```

```
/usr/lib/gvfs/gvfsd-http--spawner:1.82/org/gtk/gvfs/exec_spaw/0
```

We see that the command was *spawned*, meaning that if it is *killed*, the system will restart it.

After some research, it turns out that the *Rhythmbox* application is fetching album covers using the gvfs service.

## tcpdump

The **`tcpdump`** command allows us to "spy" on what happens on our network interfaces.

## nmap

The **`nmap`** command scans the ports of a machine, thus diagnosing potential entry points.

## ngrep

The **`ngrep`** command displays only network packets containing the searched string.

## lscpu

## wireshark

It allows us to examine network packets, similar to those recorded by **`tcpdump`**.

## last

The **`last`** command shows the most recent *logins* on the machine, including their date and origin address.

# Package management and software installation under Ubuntu

## Ubuntu, a "User-Friendly" System

Ubuntu greatly simplifies installation, making it accessible even for non-Linux users.

## Which version to choose and for what purpose?

There are two types of versions:

> -   A server version, without a graphical interface, allowing the use of RAID and LVM,
> -   A desktop version, using Gnome.

## Repositories

We previously saw the graphical management of repositories.

We can edit the file */etc/apt/sources.list* and add repositories.

Example:

```bash
sudo echo "deb http://packages.medibuntu.org/ karmic free non-free" >> /etc/apt/sources.list*
```

However, we must download the authentication key for the new repository and add it with:

```bash
sudo wget -q http://fr.packages.medibuntu.org/medibuntu-key.gpg -O- | sudo apt-key add -
```

Then update the cache with **apt update**.

## Installing packages

The command **`apt install $PACKAGE_NAME`** installs packages:

```bash
sudo apt install libdvdread7 mkisofs dvdbackup dvdauthor oggvideotools ffmpeg
sudo apt install libavcodec-58 libavdevice58 libavformat58
```

## Removing packages

To remove a package, use **`apt remove $PACKAGE_NAME`**.

## Package information

To get a list of installed packages, use **`dpkg -l`**.

## Searching for packages

The command **`apt search $KEYWORD`** searches for a package based on a word in its description.

## Updating packages

To update the distribution:
```bash
sudo apt update
sudo apt upgrade
```

## Installing with configuration

To install a package while providing answers to interactive questions (enabling script-based installation), use **debconf**.

For example, to view the configuration parameters for the **postfix** package:

```bash
sudo apt install debconf 
sudo debconf-show postfix
```

```
      postfix/main_cf_conversion_warning: true
      postfix/sqlite_warning:
      postfix/recipient_delim: +
      postfix/root_address:
      postfix/not_configured:
      postfix/compat_conversion_warning: true
      postfix/tlsmgr_upgrade_warning:
      postfix/mailbox_limit: 0
      postfix/newaliases: false
      postfix/kernel_version_warning:
      postfix/retry_upgrade_warning:
      postfix/lmtp_retired_warning: true
      postfix/mydomain_warning:
      postfix/protocols: all
    * postfix/main_mailer_type: Internet Site
      postfix/bad_recipient_delimiter:
      postfix/rfc1035_violation: false
      postfix/relay_restrictions_warning:
      postfix/mynetworks: 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
      postfix/dynamicmaps_conversion_warning:
      postfix/chattr: false
    * postfix/mailname: luciole.ecreall.com
      postfix/procmail: false
      postfix/destinations: $myhostname, luciole.ecreall.com, localhost
      postfix/relayhost:
```

Then to set the values:

```bash
sudo debconf-set-selections
```

## Graphical interfaces

There are two types of graphical interfaces: a text-based one **`aptitude`** and an X11-based one **synaptic**.

## alien command

The `alien` command allows transforming an *rpm* package into a Debian package, thus enabling its installation.

# Apache

[[Apache]]

# Postfix
[[Postfix]]

# MySQL
## Overview

MySQL is a lightweight database that is easy to implement and widely used by websites. MariaDB (<https://mariadb.com/fr/>) or better yet PostgreSQL (<https://www.postgresql.org/>) are often preferred. Note that MariaDB offers serverless options.

Its use is free, but if the source code of the application is not under GPL, a commercial license must be purchased.

## Installation

The command **apt install mysql-server** installs the database server, while **apt-get install mysql-client** only installs the client.

## Configuration

It is strongly recommended to set a password for the root user during installation.

Links:

> -   <http://www-fr.mysql.com/>
> -   <http://fr.wikipedia.org/wiki/Mysql>

# Security

## X 509 Certificates

X 509 certificates are used for both authentication and encryption in public key infrastructure (PKI) systems, such as in the SSL protocol during SSH (port 22) or HTTPS (port 443) connections.

They are issued by a certification authority and are linked to an email address or a DNS entry.

If the certification authority is trusted by the browser, the connection will proceed without warning. Otherwise, the user will be alerted that the site is not trusted.

However, it is possible to benefit from encryption without relying on a trusted authority by using a self-signed certificate:

```bash
sudo make-ssl-cert /usr/share/ssl-cert/ssleay.cnf /etc/ssl/apache2/ssl/ssl.monsite.com.pem
sudo vim /etc/apache2/sites-available/ssl.monsite.com
```
Remove SSLCertificateFile and update SSLCertificateKeyFile
SSLCertificateKeyFile /etc/apache2/ssl/ssl.monsite.com.pem

```bash
sudo service apache2 restart
```

But self-signed certificates have the drawback of lacking a trusted authority, thus being rejected.

We can use Let's Encrypt services to obtain a valid certificate recognized by all browsers.

Let's Encrypt configuration to generate SSL certificates:
```bash
sudo apt install apache2 #Si ce n'est pas fait, vérifier que le port http est ouvert sur ufw !
sudo apt install certbot
sudo certbot certonly --webroot -w /var/www/html -d URL_De_Mon_Site 
```

Verification of certificate generation:

```bash
sudo openssl x509 -noout -text -in /etc/letsencrypt/live/URL_De_Mon_Site/fullchain.pem | grep "Not After"
```

```
Not After : Aug  5 11:25:06 2020 GMT
```

Modify the renewal cron at `/etc/cron.d/certbot` to include:

```
0 \*/12 \* \* \* root test -x /usr/bin/certbot -a \! -d /run/systemd/system && perl -e 'sleep int(rand(43200))' && certbot -q renew --apache
```

Force renewal:

To force renewal for all domain names
```bash
sudo certbot renew --force-renewal
```

To renew a specific domain
```bash
sudo certbot -d michaellaunay.ecreall.com --force-renewal
```

Links:

> -   <http://doc.ubuntu-fr.org/tutoriel/securiser_apache2_avec_ssl>
> -   <http://fr.wikipedia.org/wiki/X.509>

# postgrey

**postgrey** is a *postfix* configuration package that delays the reception of emails from unknown servers.

The goal is to eliminate spam, as spam servers do not bother to resend emails when reception is delayed.

# fail2ban

Fail2ban is a daemon that modifies firewall rules to temporarily ban IP addresses that have failed multiple consecutive connections to one of the server's services.

The exclusion time, the number of allowed attempts, and the addresses to exclude can be configured via the files /etc/fail2ban/fail2ban.conf and /etc/fail2ban/jail.conf.

# Docker

[[Docker]]

### git

[[git]]

# Visual Studio Code
[[Visual studio code]]

# Test site for HTML requests

To test various web requests:
    https://httpbin.org

# Capture the current session

Ubuntu includes a screenshot tool called Screenshot for images and Screencast for videos. To trigger it, press:

> Ctrl+Alt+Shift+R

To stop the session, press the same key combination.

It is possible to launch it from the command line with a delay before recording, but it will only capture a single screenshot at a time:

```bash
gnome-screenshot -d 30 -f /tmp/capture.png 
```
This takes a screenshot after 30 seconds and saves it as a PNG.

By default, the screencast capture time is set to 30s. To change it:

```bash
gsettings set org.gnome.settings-daemon.plugins.media-keys max-screencast-length 240
```
Replace 240s with the duration you want.

### Configuration file formats

Depending on the installed software, different configuration file formats are available, including the main ones:
    * json
    * xml
    * toml
    * ini
    * yaml

[^1]: <http://en.wikipedia.org/wiki/Comparison_of_operating_systems>
