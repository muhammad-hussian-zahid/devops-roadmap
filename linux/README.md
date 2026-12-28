# Linux Course for DevOps (Ubuntu)

A hands-on Linux course you can copy and paste, organised by topic. Each line is a real Ubuntu command followed by a short explanation.

**All commands are for Ubuntu**, except Phase 9, which covers RHEL and RHCSA concepts and is marked **RHEL only**.

## Contents

**Start here:** [How to use this course](#how-to-use-this-course) · [Lab setup](#lab-setup) · [5-week plan](#5-week-plan)

### Phase 1: Linux Basics

1. [DevOps overview](#1-devops-overview)
2. [Shell basics and help](#2-shell-basics-and-help)
3. [Navigation: pwd, cd, ls](#3-navigation-pwd-cd-ls)
4. [Files and directories: cp, mv, rm, mkdir](#4-files-and-directories-cp-mv-rm-mkdir)
5. [Viewing files: cat, less, head, tail](#5-viewing-files-cat-less-head-tail)
6. [Text editors: nano and vim](#6-text-editors-nano-and-vim)
7. [Redirection and pipes](#7-redirection-and-pipes)
8. [Variables, aliases, history](#8-variables-aliases-history)
9. [SSH keys and server hygiene](#9-ssh-keys-and-server-hygiene)

- [Practice: Phase 1](#practice-phase-1)

### Phase 2: Filesystem, Users and Permissions

10. [Linux filesystem and /etc](#10-linux-filesystem-and-etc)
11. [Symlinks and hard links](#11-symlinks-and-hard-links)
12. [User management](#12-user-management)
13. [File permissions](#13-file-permissions)
14. [Special permissions and ACLs](#14-special-permissions-and-acls)
15. [Service users and file ownership](#15-service-users-and-file-ownership)

### Phase 3: Find, Grep, Sed, Awk

16. [find](#16-find)
17. [grep](#17-grep)
18. [sed](#18-sed)
19. [awk](#19-awk)
20. [Text tools: cut, sort, uniq, tr, jq](#20-text-tools-cut-sort-uniq-tr-jq)
21. [Archives and compression](#21-archives-and-compression)

- [Practice: Phase 3](#practice-phase-3)

### Phase 4: Processes, Services and Logs

22. [Package management: apt](#22-package-management-apt)
23. [System information](#23-system-information)
24. [Process management: ps, top, kill](#24-process-management-ps-top-kill)
25. [Background jobs and tmux](#25-background-jobs-and-tmux)
26. [Resource monitoring and tuning](#26-resource-monitoring-and-tuning)
27. [systemd services](#27-systemd-services)
28. [Logs and log rotation](#28-logs-and-log-rotation)
29. [Scheduling: cron, at, timers](#29-scheduling-cron-at-timers)

### Phase 5: Networking

30. [Networking: IP, DNS, ports, HTTP](#30-networking-ip-dns-ports-http)
31. [File transfer and SSH tunnels](#31-file-transfer-and-ssh-tunnels)
32. [UFW firewall](#32-ufw-firewall)
33. [Cloud networking: VNet and subnets](#33-cloud-networking-vnet-and-subnets)

### Phase 6: Disks and Storage

34. [Disk usage and inodes: df, du](#34-disk-usage-and-inodes-df-du)
35. [Partitions, filesystems and mounting](#35-partitions-filesystems-and-mounting)
36. [Swap](#36-swap)
37. [LVM](#37-lvm)
38. [RAID](#38-raid)

- [Practice: Phase 6](#practice-phase-6)

### Phase 7: Security and System Internals

39. [Security hardening](#39-security-hardening)
40. [AppArmor](#40-apparmor)
41. [Boot, kernel and modules](#41-boot-kernel-and-modules)
42. [Containers, namespaces and cgroups](#42-containers-namespaces-and-cgroups)

### Phase 8: Incident Labs

43. [How to handle an incident](#43-how-to-handle-an-incident)
44. [Incident: SSH connection failure](#44-incident-ssh-connection-failure)
45. [Incident: config file not found](#45-incident-config-file-not-found)
46. [Incident: permission denied on logs](#46-incident-permission-denied-on-logs)
47. [Incident: high CPU](#47-incident-high-cpu)
48. [Incident: disk full](#48-incident-disk-full)
49. [Quick troubleshooting checklists](#49-quick-troubleshooting-checklists)

### Phase 9: RHEL and RHCSA Only

50. [Ubuntu and RHEL differences](#50-ubuntu-and-rhel-differences)
51. [RHEL: packages and admin users](#51-rhel-packages-and-admin-users)
52. [RHEL: SELinux](#52-rhel-selinux)
53. [RHEL: firewalld](#53-rhel-firewalld)
54. [RHEL: NetworkManager](#54-rhel-networkmanager)
55. [RHEL: Podman and tuned](#55-rhel-podman-and-tuned)
56. [RHEL: reset the root password](#56-rhel-reset-the-root-password)

**Extras:** [Dangerous commands](#dangerous-commands) · [Clean up the lab](#clean-up-the-lab) · [Sources](#sources)

---

## How to use this course

- Text after `#` is a comment. Bash ignores it, so you can paste the whole line.
- Paste **one line at a time** and look at the output before moving on.
- Work through a topic from top to bottom **in one terminal**. Later lines often use files or variables made by earlier ones.
- Blocks marked **Run alone** open a full-screen program or wait for input. The text next to them says how to exit.
- `sudo` runs a command as administrator (root).
- Lines marked "fails" or "symptom" show an error on purpose.

> [!WARNING]
> Practise on a virtual machine or other throwaway system, never on a production server.

## 5-week plan

Linux and networking foundations, week by week. Phases 6 and 7 go further than this plan.

| Week | Concepts | Lab | Incident |
|---|---|---|---|
| 1 | [DevOps overview](#1-devops-overview), [SSH keys and server hygiene](#9-ssh-keys-and-server-hygiene) | [Shell basics and help](#2-shell-basics-and-help), [Navigation: pwd, cd, ls](#3-navigation-pwd-cd-ls), [User management](#12-user-management) (create a user, set up sudo) | [Incident: SSH connection failure](#44-incident-ssh-connection-failure) |
| 2 | [Linux filesystem and /etc](#10-linux-filesystem-and-etc), [File permissions](#13-file-permissions) | [Files and directories: cp, mv, rm, mkdir](#4-files-and-directories-cp-mv-rm-mkdir), [Viewing files: cat, less, head, tail](#5-viewing-files-cat-less-head-tail), [grep](#17-grep) | [Incident: config file not found](#45-incident-config-file-not-found) |
| 3 | [User management](#12-user-management), [File permissions](#13-file-permissions) (chmod, chown, umask) | [Service users and file ownership](#15-service-users-and-file-ownership) | [Incident: permission denied on logs](#46-incident-permission-denied-on-logs) |
| 4 | [Process management: ps, top, kill](#24-process-management-ps-top-kill) | [Resource monitoring and tuning](#26-resource-monitoring-and-tuning) | [Incident: high CPU](#47-incident-high-cpu) |
| 5 | [Logs and log rotation](#28-logs-and-log-rotation), [Disk usage and inodes: df, du](#34-disk-usage-and-inodes-df-du), [Cloud networking: VNet and subnets](#33-cloud-networking-vnet-and-subnets) | [Networking: IP, DNS, ports, HTTP](#30-networking-ip-dns-ports-http) (curl and ping) | [Incident: disk full](#48-incident-disk-full) |

**Teaching a team?** Run two or three topics per session of 60 to 90 minutes: explain the idea, run a few lines together, let people try the rest, and finish with the incident.

## Lab setup

### Get a Linux machine

| Option | Command | Good for |
|---|---|---|
| Ubuntu on your computer, a VM or a cloud server | Install Ubuntu 24.04 LTS | Everything |
| Multipass VM | `multipass launch --name linux-lab` then `multipass shell linux-lab` | Everything |
| WSL on Windows (PowerShell as admin) | `wsl --install -d Ubuntu` | Phases 1 to 3, most of the rest |

If you use your main Ubuntu computer, do phases 4 to 8 in a VM. They change services, the firewall and disks.

### Install the tools

```bash
sudo apt update    # refresh the package list
sudo apt install -y man-db tree nano vim less file zip unzip bzip2 xz-utils acl plocate    # file and text tools
sudo apt install -y htop psmisc tmux sysstat lsof strace curl wget rsync bc jq at cron    # process and system tools
sudo apt install -y iproute2 iputils-ping dnsutils traceroute netcat-openbsd tcpdump openssh-server ufw    # networking tools
sudo apt install -y parted lvm2 mdadm xfsprogs    # storage tools
```

### Create the practice files

Paste each block in full. All practice happens inside `~/linux-lab`.

```bash
mkdir -p ~/linux-lab
cd ~/linux-lab
```

```bash
cat > employees.csv <<'EOF'
id,name,department,salary,city
1,Alice,Engineering,95000,London
2,Bob,Marketing,60000,Paris
3,Carol,Engineering,105000,Berlin
4,David,Sales,55000,London
5,Eve,Engineering,88000,Paris
6,Frank,Sales,62000,Berlin
7,Grace,Marketing,71000,London
EOF
```

```bash
cat > access.log <<'EOF'
10.0.0.1 - - [10/Jan/2026:10:00:01 +0000] "GET /index.html HTTP/1.1" 200 1024
10.0.0.2 - - [10/Jan/2026:10:00:05 +0000] "GET /login HTTP/1.1" 200 512
10.0.0.1 - - [10/Jan/2026:10:01:10 +0000] "POST /login HTTP/1.1" 302 128
10.0.0.3 - - [10/Jan/2026:10:02:33 +0000] "GET /admin HTTP/1.1" 403 256
10.0.0.1 - - [10/Jan/2026:10:03:00 +0000] "GET /missing HTTP/1.1" 404 300
10.0.0.4 - - [10/Jan/2026:10:04:12 +0000] "GET /api/users HTTP/1.1" 500 90
10.0.0.2 - - [10/Jan/2026:10:05:45 +0000] "GET /index.html HTTP/1.1" 200 1024
10.0.0.4 - - [10/Jan/2026:10:06:01 +0000] "GET /api/users HTTP/1.1" 500 90
EOF
```

```bash
cat > app.log <<'EOF'
2026-01-10 10:00:00 INFO Server started on port 8080
2026-01-10 10:00:05 DEBUG Loading config
2026-01-10 10:01:00 WARNING Disk usage at 81%
2026-01-10 10:02:00 ERROR Database connection failed
2026-01-10 10:02:01 INFO Retrying connection
2026-01-10 10:02:05 ERROR Timeout after 30s
2026-01-10 10:03:00 INFO Connection restored
2026-01-10 10:04:00 error lowercase failure message
EOF
```

```bash
cat > app.conf <<'EOF'
# Application settings
host=localhost
port=8080

# Debug options
debug=true
log_level=info
EOF
```

---

# Phase 1: Linux Basics

## 1. DevOps overview

DevOps means development and operations share responsibility for building, releasing and running software. Automation makes each release small, repeatable and easy to undo.

**SDLC (software development life cycle):**

```text
Plan  →  Code  →  Build  →  Test  →  Release  →  Deploy  →  Operate  →  Monitor  →  back to Plan
```

| Environment | Purpose | Who uses it |
|---|---|---|
| **DEV** (Development) | Write and try new code | Developers |
| **SIT** (System Integration Testing) | Check that systems work together | Testers |
| **UAT** (User Acceptance Testing) | Confirm it meets business needs | Business users |
| **PROD** (Production) | The live system | Customers |

- The same build moves through every environment. Only the configuration changes.
- Test in DEV or SIT first. Never experiment in PROD.
- Linux matters here because most servers, containers and CI/CD runners use it.

See which environment a machine belongs to before you change anything:

```bash
hostname    # server names often include dev, sit, uat or prod
whoami    # which account am I using?
cat /etc/os-release    # which Ubuntu version is this?
export APP_ENV=dev    # applications often read their environment from a variable
echo "Running in: $APP_ENV"    # use it
```

## 2. Shell basics and help

The shell (usually bash) reads your command and runs it. The general form is `command -options arguments`.

```bash
whoami    # show the current user
hostname    # show the machine name
date    # show date and time
date +"%Y-%m-%d %H:%M:%S"    # show date in a custom format
cal 2>/dev/null || echo "install with: sudo apt install ncal"    # show a calendar, if installed
echo "Hello Linux"    # print text
echo $SHELL    # show your login shell
uptime    # show how long the system has been running, and its load
clear    # clear the screen (or press Ctrl+L)
```

Getting help:

```bash
ls --help    # short help for most commands
help cd    # help for commands built into bash
type cd    # show whether a command is builtin, alias or program
type ls    # ls is often an alias
which ls    # path of the program that will run
whereis ls    # program, source and manual locations
whatis ls    # one-line description
apropos "copy files"    # search manuals by keyword
```

**Run alone** (scroll with arrows, search with `/word`, quit with `q`):

```bash
man ls    # full manual for ls
man 5 passwd    # section 5 is file formats: here, /etc/passwd
```

Useful keys:

| Key | Action |
|---|---|
| `Tab` | Complete a command or filename |
| `Up` / `Down` | Previous / next command |
| `Ctrl+R` | Search command history |
| `Ctrl+C` | Stop the running command |
| `Ctrl+Z` | Pause the running command |
| `Ctrl+A` / `Ctrl+E` | Jump to start / end of line |
| `Ctrl+U` / `Ctrl+W` | Delete to start of line / delete a word |
| `Ctrl+D` | End input or log out |

## 3. Navigation: pwd, cd, ls

Everything lives under the root directory `/`. **Absolute** paths start with `/`. **Relative** paths start from where you are.

```bash
pwd    # print current directory
cd /    # go to the root of the filesystem
cd /var/log    # go to an absolute path
cd ..    # go up one level
cd ../..    # go up two levels
cd ~    # go to your home directory
cd -    # go back to the previous directory
cd ~/linux-lab    # go to the lab folder
```

```bash
ls    # list files
ls -l    # long format: permissions, owner, size, date
ls -a    # include hidden files (names starting with a dot)
ls -lh    # human-readable sizes
ls -lt    # newest first
ls -ltr    # newest last
ls -lS    # largest first
ls -ld /etc    # show the directory itself, not its contents
ls -R /etc/apt 2>/dev/null    # list subdirectories too
ls -li    # show inode numbers
tree -L 1 /    # show a tree, one level deep
```

Reading `ls -l` output:

```text
-rw-r--r-- 1 alice devs 1024 Jan 10 10:00 notes.txt
│└──┬───┘  │   │    │     │       │          └ name
│   │      │   │    │     │       └ last modified
│   │      │   │    │     └ size in bytes
│   │      │   │    └ group
│   │      │   └ owner
│   │      └ number of hard links
│   └ permissions: owner, group, others
└ type: - file, d directory, l symlink
```

## 4. Files and directories: cp, mv, rm, mkdir

Linux has no recycle bin on the command line. `rm` deletes immediately.

```bash
cd ~/linux-lab    # work in the lab folder
mkdir projects    # create a directory
mkdir -p projects/web/css    # create nested directories
mkdir -p projects/{api,db,docs}    # create several at once
touch file1.txt    # create an empty file, or update its timestamp
touch file2.txt file3.txt    # create several files
touch report_{1..5}.txt    # create report_1.txt to report_5.txt
echo "first line" > notes.txt    # create a file with text
```

```bash
cp notes.txt notes_backup.txt    # copy a file
cp notes.txt projects/    # copy into a directory
cp -r projects projects_copy    # copy a directory
cp -p notes.txt notes_same_date.txt    # keep permissions and timestamps
cp -v file1.txt projects/docs/    # show what is copied
mv file1.txt renamed.txt    # rename a file
mv file2.txt projects/web/    # move a file
mv -n file3.txt notes.txt    # do not overwrite an existing file
```

```bash
rm renamed.txt    # delete a file
rm -v report_5.txt    # delete and show what was deleted
rmdir projects/db    # delete an empty directory
rm -r projects_copy    # delete a directory and its contents
ls report_*.txt    # * matches anything: preview before deleting
rm report_[1-2].txt    # [1-2] matches one character in the range
ls report_?.txt    # ? matches exactly one character
```

**Run alone** (answer `y` or `n`):

```bash
rm -i report_3.txt    # ask before deleting
```

```bash
file notes.txt    # detect the file type
stat notes.txt    # size, permissions, timestamps, inode
basename /var/log/syslog    # prints syslog
dirname /var/log/syslog    # prints /var/log
realpath notes.txt    # full absolute path
```

## 5. Viewing files: cat, less, head, tail

```bash
cd ~/linux-lab
cat app.log    # print the whole file
cat -n app.log    # with line numbers
tac app.log    # last line first
head app.log    # first 10 lines
head -n 3 app.log    # first 3 lines
tail -n 3 app.log    # last 3 lines
tail -n +3 app.log    # from line 3 to the end
head -n 5 app.log | tail -n 1    # only line 5
wc app.log    # count lines, words, bytes
wc -l app.log    # count lines only
nl app.conf    # number the non-empty lines
```

**Run alone**:

```bash
less /etc/services    # page through a file: Space, b, /search, q to quit
tail -f app.log    # follow new lines as they arrive: Ctrl+C to stop
```

Compare files:

```bash
cp app.conf app_new.conf    # make a second version
echo "timeout=30" >> app_new.conf    # change it
diff app.conf app_new.conf    # show differences
diff -u app.conf app_new.conf    # unified format, as used by git
cmp app.conf app_new.conf    # report the first differing byte
sha256sum app.conf    # checksum, to verify a file is unchanged
```

## 6. Text editors: nano and vim

**nano** is the simple editor. **vim** is installed on almost every server.

**Run alone**:

```bash
nano ~/linux-lab/notes.txt    # Ctrl+O then Enter saves, Ctrl+X exits
```

```bash
vim ~/linux-lab/notes.txt    # Esc then :wq saves and exits, :q! exits without saving
```

| vim keys | Action |
|---|---|
| `i` / `a` / `o` | Insert before cursor / after cursor / on a new line |
| `Esc` | Return to normal mode |
| `:w` `:q` `:wq` `:q!` | Save / quit / save and quit / quit without saving |
| `dd` / `yy` / `p` | Delete line / copy line / paste |
| `u` / `Ctrl+R` | Undo / redo |
| `gg` / `G` / `:25` | First line / last line / line 25 |
| `/word` then `n` | Search, then next match |
| `:%s/old/new/g` | Replace in the whole file |
| `:set number` | Show line numbers |

Practise with the built-in tutorial (**Run alone**, exit with `:q!`):

```bash
vimtutor    # 30-minute interactive vim lesson
```

## 7. Redirection and pipes

Each program has three streams: **stdin** (0), **stdout** (1) and **stderr** (2). Pipes (`|`) send one program's output into the next.

```bash
cd ~/linux-lab
echo "one" > out.txt    # write to a file, replacing its contents
echo "two" >> out.txt    # append to a file
wc -l < out.txt    # read input from a file
ls /nope 2> errors.txt    # send errors to a file
ls /nope . > all.txt 2>&1    # send output and errors to the same file
ls /nope 2> /dev/null    # throw errors away
echo "three" | tee out.txt    # show on screen and write to a file
echo "four" | tee -a out.txt    # show and append
echo "setting=1" | sudo tee /etc/linux-lab.conf    # write to a root-owned file
```

```bash
ls /etc | wc -l    # count entries in /etc
ls /etc | sort -r | head -n 5    # chain several commands
cat < <(echo "from a command")    # treat command output as a file
wc -w <<< "count these four words"    # pass a string as input
```

Chaining commands:

```bash
mkdir -p demo && cd demo    # && runs the second only if the first succeeds
cd ~/linux-lab
ls /nope 2>/dev/null || echo "not found"    # || runs the second only if the first fails
echo a; echo b    # ; runs both regardless
echo $?    # exit code of the last command: 0 means success
```

xargs turns input into arguments:

```bash
echo "a b c" | xargs -n 1 echo item    # run echo once per word
ls *.log | xargs wc -l    # count lines in each log
ls *.log | xargs -I {} echo "found: {}"    # {} marks where each item goes
find . -name "*.txt" -print0 | xargs -0 ls -l    # safe for names containing spaces
```

## 8. Variables, aliases, history

```bash
name="Linux"    # set a shell variable: no spaces around =
echo "Hello $name"    # double quotes expand variables
echo 'Hello $name'    # single quotes keep text literal
today=$(date +%F)    # store command output
echo "Backup-$today.tar.gz"    # use it
echo $((5 * 3))    # arithmetic
export APP_ENV=dev    # make a variable visible to child programs
env | grep APP_ENV    # confirm it is exported
printenv HOME    # print one environment variable
unset APP_ENV    # remove a variable
echo $PATH | tr ':' '\n'    # directories searched for commands
export PATH="$PATH:$HOME/bin"    # add a directory for this session only
```

```bash
alias ll='ls -lah'    # create a shortcut
ll    # use it
alias    # list aliases
unalias ll    # remove it
echo "alias ll='ls -lah'" >> ~/.bashrc    # make it permanent
source ~/.bashrc    # reload settings
history | tail -n 10    # last 10 commands
history | grep ls    # search history
```

| Shortcut | Meaning |
|---|---|
| `!!` | Repeat the last command (`sudo !!` is handy) |
| `!25` | Run command number 25 from history |
| `!$` | Last argument of the previous command |

## 9. SSH keys and server hygiene

SSH gives you an encrypted login to a remote server. A **private key** stays on your computer, and the matching **public key** goes on the server. This lab connects to your own machine, so you need no second server.

```bash
sudo systemctl enable --now ssh    # start the SSH server
ssh-keygen -t ed25519 -f ~/linux-lab/lab_key -N "" -C "lab key"    # create a key pair without a passphrase: lab only
ls -l ~/linux-lab/lab_key*    # private key, and public key ending in .pub
mkdir -p ~/.ssh && chmod 700 ~/.ssh    # SSH requires strict permissions
cat ~/linux-lab/lab_key.pub >> ~/.ssh/authorized_keys    # allow this key to log in
chmod 600 ~/.ssh/authorized_keys    # only you may read it
ssh -i ~/linux-lab/lab_key -o StrictHostKeyChecking=accept-new $USER@localhost 'hostname; uptime'    # run commands over SSH
ssh-keygen -lf ~/linux-lab/lab_key.pub    # show the key fingerprint
```

**Run alone** (type `exit` to return):

```bash
ssh -i ~/linux-lab/lab_key $USER@localhost    # open a remote shell
```

Connecting to a real VM. Replace the user, address and key:

```text
ssh-keygen -t ed25519 -C "you@example.com"          create your own key: use a passphrase
ssh-copy-id ubuntu@203.0.113.10                     install the public key on the server
ssh ubuntu@203.0.113.10                             log in
ssh -p 2222 -i ~/.ssh/id_ed25519 ubuntu@203.0.113.10   use a custom port and key
```

Save the settings in `~/.ssh/config`, and `ssh web1` is enough:

```text
Host web1
    HostName 203.0.113.10
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    Port 22
```

Basic server hygiene, for every new server:

```bash
sudo apt update && sudo apt upgrade -y    # install updates
timedatectl    # check time zone and clock sync
sudo ss -tulpn    # check which ports are open
sudo sshd -t && echo "config OK"    # check SSH config before restarting it
sudo sshd -T | grep -E "^(port|permitrootlogin|passwordauthentication)"    # effective SSH settings
```

- Log in with your own user and `sudo`, not as root.
- Use keys, not passwords. Never share or commit a private key.
- Open only the ports you need. See [UFW firewall](#32-ufw-firewall) and [Security hardening](#39-security-hardening).

## Practice: Phase 1

1. Create `~/linux-lab/shop/{src,tests,docs}` with one command.
2. Put your username and today's date into `shop/docs/info.txt`.
3. Show only line 4 of `app.log`.
4. Save the number of entries in `/etc` to `count.txt`, ignoring errors.

<details>
<summary>Answers</summary>

```bash
cd ~/linux-lab
mkdir -p shop/{src,tests,docs}
echo "$(whoami) $(date +%F)" > shop/docs/info.txt
head -n 4 app.log | tail -n 1
ls /etc 2>/dev/null | wc -l > count.txt
```

</details>

---

# Phase 2: Filesystem, Users and Permissions

## 10. Linux filesystem and /etc

| Path | Contents |
|---|---|
| `/etc` | System configuration files |
| `/home`, `/root` | User home directories, root's home |
| `/var` | Changing data: logs, caches, databases |
| `/usr` | Installed programs and libraries |
| `/tmp` | Temporary files |
| `/boot` | Kernel and boot loader |
| `/dev` | Devices as files |
| `/proc`, `/sys` | Live kernel and hardware information |
| `/opt`, `/srv` | Third-party software, served data |
| `/mnt`, `/media` | Mount points |

Important files in `/etc`:

```bash
cat /etc/os-release    # distribution and version
cat /etc/hostname    # machine name
cat /etc/hosts    # local name to IP mappings
cat /etc/resolv.conf    # DNS servers
cat /etc/fstab    # filesystems mounted at boot
cat /etc/passwd    # user accounts
cat /etc/group    # groups
sudo cat /etc/shadow    # password hashes: root only
cat /etc/shells    # available login shells
head -n 20 /etc/services    # standard port numbers
sudo cat /etc/sudoers    # sudo rules: edit only with visudo
cat /etc/ssh/sshd_config    # SSH server settings
ls /etc/systemd/system    # custom services
ls /etc/cron.d /etc/cron.daily    # scheduled jobs
```

Live information in `/proc`:

```bash
head -n 10 /proc/cpuinfo    # CPU details
head -n 5 /proc/meminfo    # memory details
cat /proc/loadavg    # load average
cat /proc/$$/status | head    # details of your current shell process
```

## 11. Symlinks and hard links

A **hard link** is a second name for the same data. A **symbolic link** is a pointer to a path, and breaks if the target is removed.

```bash
cd ~/linux-lab
echo "original data" > original.txt
ln original.txt hard.txt    # create a hard link
ln -s original.txt soft.txt    # create a symbolic link
ls -li original.txt hard.txt soft.txt    # the hard link shares the inode number
readlink soft.txt    # show where a symlink points
rm original.txt    # remove the original name
cat hard.txt    # still works: the data has another name
cat soft.txt    # fails: the target path is gone
find . -xtype l    # find broken symlinks
rm soft.txt hard.txt    # clean up
```

| | Hard link | Symlink (soft link) |
|---|---|---|
| Points to | The data (inode) | A path |
| If the original is deleted | Still works | Breaks |
| Across filesystems | No | Yes |
| To a directory | No | Yes |
| Command | `ln file link` | `ln -s target link` |

## 12. User management

```bash
id    # your user ID and groups
groups    # your groups
who    # logged-in users
w    # logged-in users and what they are running
last -n 5    # recent logins (missing on some newer releases)
getent passwd root    # look up a user
```

```bash
sudo groupadd labteam    # create a group
sudo useradd -m -s /bin/bash -c "Lab User" labuser    # create a user with home and shell
echo "labuser:Lab-Pass-123" | sudo chpasswd    # set a password without a prompt
sudo usermod -aG labteam labuser    # add to a group: -a keeps existing groups
id labuser    # verify
sudo usermod -aG sudo labuser    # make the user an administrator
sudo -u labuser whoami    # run one command as that user
sudo chage -l labuser    # show password expiry
sudo chage -M 90 -W 7 labuser    # expire after 90 days, warn 7 days before
sudo usermod -L labuser    # lock the password
sudo passwd -S labuser    # check status: L means locked
sudo usermod -U labuser    # unlock
sudo gpasswd -d labuser labteam    # remove from the group
```

**Run alone**:

```bash
sudo passwd labuser    # set a password interactively
sudo su - labuser    # open a shell as that user: type exit to return
sudo -i    # open a root shell: type exit to return
```

sudo rules:

```bash
sudo gpasswd -d labuser sudo    # remove full admin rights again
sudo -l    # what you may run with sudo
echo "labuser ALL=(ALL) NOPASSWD: /usr/bin/systemctl status *" | sudo tee /etc/sudoers.d/labuser    # allow one command
sudo chmod 440 /etc/sudoers.d/labuser    # required permissions
sudo visudo -c    # check the syntax of all sudo files
sudo rm /etc/sudoers.d/labuser    # remove the rule
```

> That wildcard rule is for learning only. `systemctl status` can open a pager, and a pager can start a root shell.

```bash
sudo userdel -r labuser    # delete the user and their home
sudo groupdel labteam    # delete the group
```

> On Ubuntu, members of the `sudo` group are administrators.

## 13. File permissions

Each file has permissions for **user** (owner), **group** and **others**.

| Permission | Value | On a file | On a directory |
|---|---|---|---|
| `r` | 4 | Read contents | List names |
| `w` | 2 | Change contents | Create and delete entries |
| `x` | 1 | Run as a program | Enter it |

Add the values: `7` = rwx, `6` = rw-, `5` = r-x, `4` = r--, `0` = none.

```bash
cd ~/linux-lab
mkdir -p projects && touch notes.txt    # make sure the practice files exist
echo 'echo "script works"' > run.sh
ls -l run.sh    # see current permissions
chmod +x run.sh    # make it executable
./run.sh    # run it
chmod 644 run.sh    # rw-r--r--: typical file
chmod 755 run.sh    # rwxr-xr-x: typical script or directory
chmod 600 notes.txt    # rw-------: private file
chmod u+x,g-w,o-r run.sh    # change with letters: u, g, o
chmod a+r run.sh    # a means everyone
chmod -R u+rwX projects    # recursive: X adds execute to directories only
stat -c "%a %A %U:%G %n" run.sh    # show permissions as numbers and letters
```

```bash
sudo chown root notes.txt    # change owner
sudo chown $USER notes.txt    # change it back
sudo chown $USER:$(id -gn) notes.txt    # change owner and group
sudo chgrp $(id -gn) notes.txt    # change group only
sudo chown -R $USER projects    # change a whole directory
```

umask sets the default permissions for new files:

```bash
umask    # show it: 0022 gives 644 files, 0002 gives 664 files
(umask 077; touch private.txt; ls -l private.txt)    # brackets keep the change temporary
```

## 14. Special permissions and ACLs

| Bit | Value | Effect |
|---|---|---|
| setuid | 4000 | Program runs as the file's owner |
| setgid | 2000 | New files in the directory inherit its group |
| sticky | 1000 | Only a file's owner can delete it from the directory |

```bash
cd ~/linux-lab
touch notes.txt out.txt    # make sure the practice files exist
ls -l /usr/bin/passwd    # the s shows setuid
ls -ld /tmp    # the t shows the sticky bit
mkdir -p shared
chmod 2775 shared    # setgid: useful for team folders
ls -ld shared    # note the s in the group section
chmod 1777 shared    # sticky and writable by all, like /tmp
find /usr/bin -perm -4000 2>/dev/null    # list setuid programs
```

ACLs give access to extra users or groups:

```bash
setfacl -m u:nobody:r notes.txt    # let one more user read the file
getfacl notes.txt    # show ACLs
ls -l notes.txt    # the + means an ACL is set
setfacl -x u:nobody notes.txt    # remove one entry
setfacl -b notes.txt    # remove all ACLs
setfacl -d -m u:nobody:rx shared    # default ACL for new files in a directory
```

Attributes and capabilities:

```bash
sudo chattr +i out.txt    # immutable: even root cannot change it
lsattr out.txt    # show attributes
sudo chattr -i out.txt    # remove the attribute
getcap -r /usr/bin 2>/dev/null    # programs with limited root powers
```

## 15. Service users and file ownership

A service should run as its own **system user** with no login shell. If the service is hacked, the attacker gets only what that user can reach.

| Path | Owner | Mode | Why |
|---|---|---|---|
| Code, `/srv/labapp` | `root:labapp` | 750 | The service can read but not change its code |
| Config, `/etc/labapp` | `root:labapp` | 750, files 640 | It can read settings, others cannot |
| Logs, `/var/log/labapp` | `labapp:labapp` | 750 | It must write here |

```bash
sudo useradd --system --user-group --home-dir /srv/labapp --shell /usr/sbin/nologin labapp    # create a service user that cannot log in
id labapp    # system users get a low ID
sudo mkdir -p /srv/labapp /etc/labapp /var/log/labapp    # code, config and logs
echo "<h1>Lab app works</h1>" | sudo tee /srv/labapp/index.html    # sample code
echo "port=8088" | sudo tee /etc/labapp/app.conf    # sample config
sudo chown -R root:labapp /srv/labapp /etc/labapp    # root owns them, the service group can read
sudo chmod -R u=rwX,g=rX,o= /srv/labapp /etc/labapp    # X sets execute on directories only
sudo chown labapp:labapp /var/log/labapp    # the service owns its log directory
sudo chmod 750 /var/log/labapp
sudo ls -ld /srv/labapp /etc/labapp /var/log/labapp    # check
```

Test as the service user:

```bash
sudo -u labapp cat /etc/labapp/app.conf    # works: it can read config
sudo -u labapp touch /etc/labapp/hack.conf    # fails: it cannot change config
sudo -u labapp touch /var/log/labapp/app.log    # works: it can write logs
```

These files are used again in [systemd services](#27-systemd-services) and the incident labs.

---

# Phase 3: Find, Grep, Sed, Awk

## 16. find

`find` searches live: `find WHERE CONDITIONS ACTION`.

```bash
cd ~/linux-lab
find . -name "*.txt"    # by name
find . -iname "*.TXT"    # ignore case
find . -type f    # files only
find . -type d    # directories only
find . -maxdepth 1 -type f    # do not go into subdirectories
find . -type f -empty    # empty files
find . -type f ! -name "*.txt"    # everything except .txt
find . -name "*.log" -o -name "*.csv"    # either pattern
```

```bash
find . -type f -size -10k    # smaller than 10 KB
sudo find /var -type f -size +50M 2>/dev/null    # larger than 50 MB
find . -type f -mmin -60    # changed in the last 60 minutes
find /etc -type f -mtime -7 2>/dev/null    # changed in the last 7 days
find . -type f -newer app.conf    # newer than another file
find . -type f -perm 644    # exact permissions
find . -type f -perm -o=w    # writable by others
find /home -user $USER -maxdepth 2 2>/dev/null    # by owner
```

Run a command on the results:

```bash
find . -name "*.log" -exec wc -l {} \;    # run once per file
find . -name "*.log" -exec wc -l {} +    # run once with all files: faster
find . -type f -printf "%s %p\n" | sort -nr | head -n 5    # five largest files
mkdir -p tmpfiles && touch tmpfiles/{a,b,c}.tmp    # make test files
find tmpfiles -name "*.tmp" -print    # always preview first
find tmpfiles -name "*.tmp" -delete    # then delete
```

locate uses a prebuilt index, so it is faster but can be out of date:

```bash
sudo updatedb    # refresh the index
locate -l 5 sshd_config    # show up to 5 matches
```

## 17. grep

`grep` prints lines matching a pattern.

```bash
cd ~/linux-lab
grep "ERROR" app.log    # matching lines
grep -i "error" app.log    # ignore case
grep -n "ERROR" app.log    # show line numbers
grep -c "ERROR" app.log    # count matching lines
grep -v "INFO" app.log    # lines that do not match
grep -w "port" app.log    # whole word only
grep -o "[0-9]*%" app.log    # only the matching part
grep -A 1 "ERROR" app.log    # 1 line after each match
grep -B 1 "ERROR" app.log    # 1 line before
grep -C 1 "Timeout" app.log    # 1 line before and after
grep -r "localhost" .    # search a directory
grep -rl "localhost" .    # only file names
grep -rn --include="*.conf" "port" .    # only certain files
grep -q "ERROR" app.log && echo "errors found"    # quiet: for scripts
grep -F "10.0.0.1 " access.log    # literal text, no regex
```

Regular expressions with `-E`:

| Pattern | Matches |
|---|---|
| `^` / `$` | Start / end of line |
| `.` | Any one character |
| `*` / `+` / `?` | 0 or more / 1 or more / 0 or 1 |
| `[abc]` / `[^abc]` | One of these / none of these |
| `{2,4}` | 2 to 4 times |
| `(a\|b)` | a or b |

```bash
grep "^2026" app.log    # lines starting with 2026
grep "80$" app.log    # lines ending with 80
grep -E "ERROR|WARNING" app.log    # either word
grep -E '" (4|5)[0-9]{2} ' access.log    # HTTP 4xx and 5xx responses
grep -oE "([0-9]{1,3}\.){3}[0-9]{1,3}" access.log | sort -u    # unique IP addresses
grep -vE "^#|^$" app.conf    # config without comments and blank lines
grep -oP 'port=\K[0-9]+' app.conf    # Perl regex: only the value after port=
```

## 18. sed

`sed` edits text line by line. By default it prints the result and leaves the file alone. `-i` changes the file.

```bash
cd ~/linux-lab
sed 's/localhost/127.0.0.1/' app.conf    # replace the first match on each line
sed 's/o/0/g' app.conf    # g replaces every match
sed 's/error/ERROR/I' app.log    # I ignores case
sed 's|/index.html|/home|' access.log    # use another separator when text contains /
sed -n '3p' app.log    # print only line 3
sed -n '2,4p' app.log    # print lines 2 to 4
sed -n '/ERROR/p' app.log    # print matching lines, like grep
sed -n '/10:01/,/10:03/p' app.log    # print from one pattern to another
```

```bash
sed '1d' employees.csv    # delete line 1
sed '$d' employees.csv    # delete the last line
sed '/^#/d; /^$/d' app.conf    # delete comments and blank lines
sed '/^port/s/8080/9090/' app.conf    # replace only on matching lines
sed '2i # inserted before line 2' app.conf    # insert before a line
sed '/^port/a workers=4' app.conf    # add after a matching line
sed 's/^/    /' app.conf    # indent every line
sed 's/[ \t]*$//' app.conf    # remove trailing spaces
sed -E 's/^([a-z_]+)=(.*)$/\1 is set to \2/' app.conf    # reuse captured groups
sed -e 's/true/false/' -e 's/info/debug/' app.conf    # several edits
```

```bash
sed -i.bak 's/^port=.*/port=9090/' app.conf    # edit the file and keep app.conf.bak
diff app.conf.bak app.conf    # check the change
mv app.conf.bak app.conf    # restore the original
```

## 19. awk

`awk` works on columns. `$1` is the first column, `$0` the whole line, `NR` the line number, `NF` the number of columns. The form is `awk 'CONDITION { ACTION }' file`.

```bash
cd ~/linux-lab
awk '{print $1}' access.log    # first column
awk '{print $1, $7, $9}' access.log    # IP, path, status
awk '{print $NF}' access.log    # last column
awk -F',' '{print $2}' employees.csv    # comma as separator
awk -F',' 'NR > 1 {print $2, $4}' employees.csv    # skip the header
awk '{print NR ": " $0}' app.conf    # add line numbers
awk 'NR >= 2 && NR <= 4' app.log    # lines 2 to 4
```

```bash
awk -F',' '$3 == "Engineering"' employees.csv    # exact match on a column
awk -F',' 'NR > 1 && $4 > 70000 {print $2, $4}' employees.csv    # numeric condition
awk '$9 >= 400 {print $9, $7}' access.log    # HTTP errors
awk '/ERROR/ {print $2, $4, $5}' app.log    # pattern match
awk -F',' '$5 ~ /^L/ {print $2}' employees.csv    # column matches a regex
awk -F',' -v min=90000 'NR > 1 && $4 > min {print $2}' employees.csv    # pass in a value
```

```bash
awk '{sum += $10} END {print sum}' access.log    # add up a column
awk -F',' 'NR > 1 {sum += $4; n++} END {print sum / n}' employees.csv    # average
awk -F',' 'NR > 1 && $4 > max {max = $4; who = $2} END {print who, max}' employees.csv    # maximum
awk '{count[$1]++} END {for (ip in count) print count[ip], ip}' access.log    # count per IP
awk -F',' 'NR > 1 {total[$3] += $4} END {for (d in total) print d, total[d]}' employees.csv    # total per group
awk -F',' 'NR > 1 {printf "%-10s %8.2f\n", $2, $4 / 12}' employees.csv    # formatted output
awk 'BEGIN {FS = ","; OFS = " | "} {print $2, $5}' employees.csv    # set separators
awk '!seen[$1]++ {print $1}' access.log    # remove duplicates, keep order
df -P | awk 'NR > 1 && $5 + 0 > 80 {print $6, $5}'    # filesystems over 80% full
```

| Tool | Use it to |
|---|---|
| `grep` | Find lines |
| `sed` | Change text |
| `awk` | Work with columns and calculate |

## 20. Text tools: cut, sort, uniq, tr, jq

```bash
cd ~/linux-lab
cut -d',' -f2 employees.csv    # column 2, comma separated
cut -d',' -f2,4 employees.csv    # columns 2 and 4
cut -c1-10 app.log    # characters 1 to 10
sort employees.csv    # alphabetical
tail -n +2 employees.csv | sort -t',' -k4 -n    # by column 4 as numbers
tail -n +2 employees.csv | sort -t',' -k4 -nr    # highest first
tail -n +2 employees.csv | sort -t',' -k3,3 -k4,4nr    # by department, then salary
cut -d' ' -f1 access.log | sort | uniq    # unique values: sort first
cut -d' ' -f1 access.log | sort | uniq -c | sort -nr    # count and rank
cut -d' ' -f1 access.log | sort | uniq -d    # only duplicated values
```

```bash
echo "hello" | tr 'a-z' 'A-Z'    # change case
echo "a,b,c" | tr ',' '\n'    # replace characters
echo "phone: 555-1234" | tr -cd '0-9\n'    # keep digits only
echo "too    many   spaces" | tr -s ' '    # squeeze repeats
paste -d',' <(seq 3) <(printf "a\nb\nc\n")    # join files side by side
column -t -s',' employees.csv    # align as a table
seq 1 5    # number sequence
seq 1 10 | shuf -n 3    # three random lines
split -l 3 app.log part_    # split into 3-line files
ls part_*    # see the pieces
rm part_*    # clean up
comm -12 <(sort app.conf) <(printf "debug=true\nport=8080\n")    # lines common to both files
```

JSON with jq:

```bash
echo '{"name":"web","ports":[80,443]}' | jq .    # pretty-print
echo '{"name":"web","ports":[80,443]}' | jq -r '.name'    # one field
echo '{"name":"web","ports":[80,443]}' | jq '.ports[]'    # each array item
```

## 21. Archives and compression

`tar` options: `c` create, `x` extract, `t` list, `z` gzip, `j` bzip2, `J` xz, `v` verbose, `f` file.

```bash
cd ~/linux-lab
mkdir -p projects/web projects/docs    # make sure the practice folder exists
tar -czf projects.tar.gz projects    # create a compressed archive
tar -tzf projects.tar.gz    # list contents
mkdir -p restore
tar -xzf projects.tar.gz -C restore    # extract into a directory
tar -cJf projects.tar.xz projects    # smaller, slower
tar --exclude='*.txt' -czf no_txt.tar.gz projects    # skip some files
ls -lh projects.tar.*    # compare sizes
```

```bash
cp app.log big.log    # file to compress
gzip big.log    # makes big.log.gz and removes the original
zcat big.log.gz | head -n 2    # read without extracting
zgrep ERROR big.log.gz    # search without extracting
gunzip big.log.gz    # restore it
gzip -k big.log    # keep the original
zip -r projects.zip projects    # zip a directory
unzip -l projects.zip    # list a zip
unzip -o projects.zip -d restore_zip    # extract to a directory
```

## Practice: Phase 3

1. Print names of people in Engineering earning over 90000.
2. Show the most frequent IP address in `access.log`.
3. Print `app.conf` with `debug=false` and without comments or blank lines.
4. Archive every `.log` file in the lab into `logs.tar.gz`.
5. Make `secret.txt` readable and writable only by you.

<details>
<summary>Answers</summary>

```bash
cd ~/linux-lab
awk -F',' '$3 == "Engineering" && $4 > 90000 {print $2}' employees.csv
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 1
sed -e 's/debug=true/debug=false/' -e '/^#/d' -e '/^$/d' app.conf
find . -maxdepth 1 -name "*.log" -print0 | tar --null -czf logs.tar.gz -T -
touch secret.txt && chmod 600 secret.txt
```

</details>

---

# Phase 4: Processes, Services and Logs

## 22. Package management: apt

`apt` installs software from repositories. `dpkg` works with the installed packages.

```bash
sudo apt update    # refresh the package list
apt list --upgradable    # see available updates
sudo apt upgrade -y    # install updates
apt search nginx | head    # search
apt show nginx    # details
sudo apt install -y nginx    # install
apt list --installed 2>/dev/null | wc -l    # count installed packages
dpkg -L nginx    # files installed by a package
dpkg -S /bin/ls || dpkg -S /usr/bin/ls    # which package owns a file
apt-cache policy nginx    # installed and available versions
sudo apt-mark hold nginx    # block upgrades
sudo apt-mark unhold nginx    # allow upgrades again
sudo apt remove -y nginx    # remove, keep config
sudo apt purge -y nginx    # remove with config
sudo apt autoremove -y    # remove unused dependencies
sudo apt clean    # empty the download cache
```

## 23. System information

```bash
uname -a    # kernel and architecture
uname -r    # kernel version
hostnamectl    # hostname, OS, virtualization
lscpu    # CPU details
nproc    # number of CPU cores
free -h    # memory: look at "available", not "free"
df -h    # disk space per filesystem
df -i    # inode usage
sudo du -sh /var/log    # size of a directory
sudo du -h --max-depth=1 /var 2>/dev/null | sort -hr | head    # largest subdirectories
lsblk    # disks and partitions
lspci 2>/dev/null | head    # PCI devices
lsusb 2>/dev/null    # USB devices
sudo dmidecode -t system | head -n 15    # hardware model
timedatectl    # time zone and clock sync
```

## 24. Process management: ps, top, kill

A process is a running program with an ID (**PID**). Its parent is the **PPID**.

```bash
ps    # processes in this terminal
ps aux | head    # all processes
ps -ef | head    # all processes, with PPID
ps aux --sort=-%cpu | head -n 6    # top CPU users
ps aux --sort=-%mem | head -n 6    # top memory users
ps -eo pid,ppid,user,stat,%cpu,%mem,comm | head    # choose columns
pstree -p | head -n 20    # process tree
pgrep -a ssh    # find processes by name
top -b -n 1 | head -n 15    # one snapshot of top
```

**Run alone** (`q` to quit):

```bash
top    # live process view
htop    # friendlier version
watch -n 2 'ps aux --sort=-%cpu | head -n 6'    # repeat every 2 seconds: Ctrl+C to stop
```

| Key in `top` | Action |
|---|---|
| `P` / `M` / `T` | Sort by CPU / memory / time |
| `1` | Show each CPU core |
| `c` | Show full command |
| `u` | Filter by user |
| `k` | Kill a process |
| `r` | Change priority |
| `q` | Quit |

Reading `top`:

| Field | Meaning |
|---|---|
| load average | Running and waiting tasks over 1, 5 and 15 minutes. Compare with the number of cores (`nproc`) |
| `us` / `sy` | CPU used by programs / kernel |
| `id` | Idle CPU |
| `wa` | Waiting for disk. High values suggest slow storage |
| `RES` | Physical memory used |
| `S` column | `R` running, `S` sleeping, `D` waiting for I/O, `Z` zombie, `T` stopped |

Signals:

```bash
kill -l    # list signals
sleep 500 &    # start a test process in the background
PID=$!    # save its process ID
kill -STOP $PID    # pause it
ps -o pid,stat,cmd -p $PID    # T means stopped
kill -CONT $PID    # resume
kill $PID    # ask it to stop: SIGTERM (15)
sleep 501 &
kill -9 $!    # force it: SIGKILL (9), only as a last resort
sleep 502 &
pkill -f "sleep 502"    # kill by matching the command line
```

Priority runs from -20 (highest) to 19 (lowest):

```bash
nice -n 10 sleep 300 &    # start with lower priority
renice -n 15 -p $!    # lower it further
ps -o pid,ni,cmd -p $!    # check the NI column
kill $!    # clean up
```

## 25. Background jobs and tmux

```bash
sleep 300 &    # run in the background
sleep 400 &    # and another
jobs -l    # list background jobs
kill %1    # stop job 1
kill %2    # stop job 2
nohup sleep 200 > ~/linux-lab/nohup.log 2>&1 &    # keeps running after logout
disown    # detach the last job from this shell
pkill -f "sleep 200"    # clean up
timeout 2 sleep 10    # stop a command after 2 seconds
echo $?    # 124 means it timed out
time sleep 1    # measure how long a command takes
```

To move a running command to the background, press `Ctrl+Z` and type `bg`. Use `fg` to bring it back.

tmux keeps sessions alive when your SSH connection drops:

```bash
tmux new-session -d -s lab    # create a session in the background
tmux ls    # list sessions
tmux send-keys -t lab 'uptime' Enter    # run a command in it
tmux capture-pane -p -t lab | head -n 5    # see its output
tmux kill-session -t lab    # close it
```

**Run alone**:

```bash
tmux new -A -s work    # create or attach: Ctrl+B then D detaches
```

| tmux keys | Action |
|---|---|
| `Ctrl+B` `D` | Detach |
| `Ctrl+B` `C` / `N` | New window / next window |
| `Ctrl+B` `%` / `"` | Split left-right / top-bottom |
| `Ctrl+B` arrow | Move between panes |

## 26. Resource monitoring and tuning

Check CPU, memory, disk and network in that order.

```bash
uptime    # load average: compare with nproc
nproc
vmstat 1 5    # r is waiting for CPU, si/so is swapping, wa is disk wait
mpstat -P ALL 1 3    # usage per core
pidstat 1 3    # CPU per process
free -h    # memory
iostat -xz 1 3    # disk: watch %util and await
sar -n DEV 1 3    # network throughput
cat /proc/pressure/cpu /proc/pressure/memory /proc/pressure/io    # time lost waiting for resources
sudo dmesg -T | grep -i "out of memory" | tail    # memory killer events
```

Inspect one process:

```bash
sleep 300 &
P=$!
sudo ls -l /proc/$P/fd    # its open files
sudo lsof -p $P | head    # open files and libraries
cat /proc/$P/limits | head -n 10    # its limits
kill $P
strace -c ls > /dev/null    # count system calls
strace -e trace=openat ls 2>&1 | tail -n 5    # which files a program opens
```

Generate load and watch it:

```bash
timeout 10 yes > /dev/null &    # use one core for 10 seconds
top -b -n 1 | head -n 10    # see it at the top
wait    # wait for it to finish
```

Limits and kernel settings:

```bash
ulimit -a    # limits for this shell
ulimit -n    # maximum open files
sysctl vm.swappiness net.core.somaxconn fs.file-max    # read kernel settings
sudo sysctl -w vm.swappiness=10    # basic tuning: swap less, until reboot
ls /etc/sysctl.d    # files here make settings permanent
```

## 27. systemd services

systemd starts and supervises services. `start` affects now, `enable` affects boot.

```bash
systemctl --version | head -n 1    # confirm systemd is present
systemctl list-units --type=service --state=running --no-pager    # running services
systemctl list-unit-files --type=service --no-pager | head -n 20    # installed services
systemctl --failed --no-pager    # failed services
sudo apt install -y nginx    # a service to practise with
systemctl status nginx --no-pager    # state and recent logs
sudo systemctl stop nginx    # stop
sudo systemctl start nginx    # start
sudo systemctl restart nginx    # stop and start
sudo systemctl reload nginx    # reload config without downtime
sudo systemctl disable nginx    # do not start at boot
sudo systemctl enable --now nginx    # start at boot and right now
systemctl is-active nginx    # quick check
systemctl is-enabled nginx    # boot check
systemctl cat nginx    # show the unit file
sudo systemctl mask nginx    # prevent any start
sudo systemctl unmask nginx    # undo
```

Create your own service. It runs a small web server as the `labapp` user from [Service users and file ownership](#15-service-users-and-file-ownership):

```bash
id labapp    # if this fails, do the service users topic first
```

```bash
sudo tee /etc/systemd/system/lab.service > /dev/null <<'EOF'
[Unit]
Description=Linux lab web service
After=network.target

[Service]
User=labapp
Group=labapp
ExecStart=/usr/bin/python3 -m http.server 8088 --directory /srv/labapp
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
```

```bash
sudo systemctl daemon-reload    # reread unit files after any change
sudo systemctl enable --now lab    # start it and enable at boot
systemctl status lab --no-pager    # check it
curl http://localhost:8088    # test it
ps -o user,pid,cmd -C python3    # it runs as labapp, not root
sudo systemctl kill -s SIGKILL lab    # simulate a crash
sleep 4; systemctl show lab -p NRestarts -p ActiveState    # systemd restarted it
```

Targets are groups of units, similar to old runlevels:

```bash
systemctl get-default    # default boot target
systemctl list-units --type=target --no-pager    # active targets
```

## 28. Logs and log rotation

```bash
journalctl -n 20 --no-pager    # last 20 entries
sudo journalctl -u lab -n 10 --no-pager    # one service, from the systemd topic
sudo journalctl -u nginx --since "1 hour ago" --no-pager    # by time
sudo journalctl -p err -b --no-pager | tail -n 20    # errors since boot
sudo journalctl -k -n 20 --no-pager    # kernel messages
journalctl --list-boots --no-pager    # previous boots
journalctl --disk-usage    # space used by the journal
sudo journalctl --vacuum-time=30d    # delete archived entries older than 30 days
sudo dmesg -T | tail -n 20    # kernel ring buffer with readable times
logger "hello from the lab"    # write your own log entry
journalctl -n 5 --no-pager | grep "hello from the lab"    # find it
```

**Run alone**:

```bash
sudo journalctl -u lab -f    # follow live: Ctrl+C to stop
```

| File | Contents |
|---|---|
| `/var/log/syslog` | General messages |
| `/var/log/auth.log` | Logins and sudo |
| `/var/log/nginx/` | Web server logs |

Some minimal installs keep logs only in the journal.

```bash
ls -lh /var/log    # see log files
sudo journalctl _COMM=sudo -n 10 --no-pager    # recent sudo use
sudo grep -i "error" /var/log/syslog | tail -n 5    # search a log file for errors
sudo tail -n 5 /var/log/auth.log    # recent login activity
```

**Log rotation** renames old logs, compresses them and deletes the oldest, so logs cannot fill the disk.

```bash
cat /etc/logrotate.conf    # global settings
ls /etc/logrotate.d    # settings per application
cat /etc/logrotate.d/rsyslog    # example: how syslog is rotated
sudo logrotate -d /etc/logrotate.conf 2>&1 | head -n 20    # dry run
systemctl list-timers logrotate.timer --no-pager    # it runs daily from a timer
```

Rotate a log yourself:

```bash
mkdir -p ~/linux-lab/rotate && chmod 755 ~/linux-lab/rotate
cd ~/linux-lab/rotate
cp ../app.log web.log    # a log to rotate
```

```bash
cat > rotate.conf <<EOF
$HOME/linux-lab/rotate/web.log {
    daily
    rotate 3
    compress
    missingok
    notifempty
    create 0644
}
EOF
chmod 644 rotate.conf
```

```bash
logrotate -s state -f rotate.conf    # force a rotation now
ls -l    # web.log is empty and web.log.1.gz holds the old content
zcat web.log.1.gz | head -n 2    # read the rotated log
cd ~/linux-lab
```

## 29. Scheduling: cron, at, timers

```text
* * * * *  command
│ │ │ │ └ day of week (0-7, Sunday is 0 or 7)
│ │ │ └ month (1-12)
│ │ └ day of month (1-31)
│ └ hour (0-23)
└ minute (0-59)
```

| Schedule | Meaning |
|---|---|
| `*/5 * * * *` | Every 5 minutes |
| `0 2 * * *` | Daily at 02:00 |
| `30 9 * * 1-5` | 09:30 on weekdays |
| `0 0 1 * *` | First day of each month |
| `@reboot` | At startup |

```bash
crontab -l    # list your jobs
(crontab -l 2>/dev/null; echo '* * * * * date >> $HOME/linux-lab/cron.log') | crontab -    # add a job, keep existing ones
crontab -l    # confirm
sleep 65; cat ~/linux-lab/cron.log    # wait a minute, then see the result
crontab -l | grep -v 'linux-lab/cron.log' | crontab -    # remove only that job
```

**Run alone**:

```bash
crontab -e    # edit jobs in an editor
```

One-off jobs with `at`:

```bash
sudo systemctl enable --now atd    # start the at service
echo "date > ~/linux-lab/at.log" | at now + 1 minute    # run once
atq    # list pending jobs
```

systemd timers add logging and can catch up on missed runs:

```bash
sudo tee /etc/systemd/system/lab-job.service > /dev/null <<'EOF'
[Unit]
Description=Lab timer job

[Service]
Type=oneshot
ExecStart=/usr/bin/df -h /
EOF
```

```bash
sudo tee /etc/systemd/system/lab-job.timer > /dev/null <<'EOF'
[Unit]
Description=Run the lab job every 2 minutes

[Timer]
OnCalendar=*:0/2
Persistent=true

[Install]
WantedBy=timers.target
EOF
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now lab-job.timer    # enable the timer, not the service
systemctl list-timers --no-pager    # next and last runs
sudo systemctl start lab-job.service    # run it now to test
sudo journalctl -u lab-job.service -n 10 --no-pager    # see its output
systemd-analyze calendar "Mon..Fri 09:30"    # check a schedule expression
```

---

# Phase 5: Networking

## 30. Networking: IP, DNS, ports, HTTP

Work through the layers: interface, IP, route, DNS, port, application.

```bash
ip -br link    # interfaces and state
ip -br addr    # IP addresses
ip route    # routing table
ip route get 1.1.1.1    # route used for one destination
ip neigh    # ARP table: neighbours on the local network
hostname -I    # this machine's IP addresses
IFACE=$(ip route | awk '/^default/ {print $5; exit}')    # save the main interface name
echo $IFACE
ip -s link show $IFACE    # traffic and error counters
```

Connectivity and DNS:

```bash
ping -c 4 1.1.1.1    # test IP connectivity
ping -c 4 google.com    # tests DNS as well
traceroute -m 15 google.com    # path to a host
dig google.com +short    # look up an address
dig google.com MX +short    # mail servers
dig @8.8.8.8 google.com +short    # ask a specific DNS server
dig -x 8.8.8.8 +short    # reverse lookup
getent hosts google.com    # resolve as applications do, including /etc/hosts
resolvectl status --no-pager | head -n 20    # DNS settings on systemd-resolved
```

Ports and connections:

```bash
sudo ss -tulpn    # listening TCP and UDP ports with programs
ss -tan state established    # active connections
ss -s    # summary
sudo lsof -i :22    # what is using port 22
nc -zv -w 3 google.com 443    # test whether a port is open
timeout 3 bash -c '</dev/tcp/google.com/443' && echo open    # the same without nc
```

HTTP:

```bash
curl -I https://example.com    # headers only
curl -s https://example.com | head -n 5    # body
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" https://example.com    # status and time
curl -sL http://github.com -o /dev/null -w "%{url_effective}\n"    # follow redirects
curl -v https://example.com 2>&1 | grep -E "subject|expire|SSL"    # TLS details
curl -s -X POST -H "Content-Type: application/json" -d '{"a":1}' https://httpbin.org/post    # send JSON
wget -q -O ~/linux-lab/page.html https://example.com    # download a file
```

Capture packets:

```bash
sudo timeout 10 tcpdump -i any -c 5 -nn port 53 &    # capture up to 5 DNS packets in the background
sleep 1; dig example.com +short    # create some traffic
wait    # wait for the capture to end
```

Build a private network between two namespaces (this is how containers connect):

```bash
sudo ip netns add red    # create isolated network 1
sudo ip netns add blue    # create isolated network 2
sudo ip link add veth-red type veth peer name veth-blue    # create a virtual cable
sudo ip link set veth-red netns red    # plug one end into red
sudo ip link set veth-blue netns blue    # plug the other into blue
sudo ip -n red addr add 10.200.0.1/24 dev veth-red    # give red an IP
sudo ip -n blue addr add 10.200.0.2/24 dev veth-blue    # give blue an IP
sudo ip -n red link set veth-red up    # bring red up
sudo ip -n blue link set veth-blue up    # bring blue up
sudo ip netns exec red ping -c 3 10.200.0.2    # red reaches blue
sudo ip netns del red    # clean up
sudo ip netns del blue
```

Permanent configuration (`ip` changes are lost on reboot):

```bash
sudo cat /etc/netplan/*.yaml    # netplan config files
sudo netplan get    # combined settings
```

A static IP on Ubuntu goes in a file such as `/etc/netplan/60-static.yaml`. Change the interface name and addresses to match your network:

```text
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses: [192.168.1.50/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

Run `sudo chmod 600` on the file, then `sudo netplan try`. It undoes the change unless you confirm it, which protects you from locking yourself out.

## 31. File transfer and SSH tunnels

These commands use the lab key from [SSH keys and server hygiene](#9-ssh-keys-and-server-hygiene).

```bash
cd ~/linux-lab
mkdir -p projects/web projects/docs    # make sure the practice folder exists
mkdir -p received
scp -i lab_key app.log $USER@localhost:linux-lab/received/    # copy a file
scp -i lab_key -r projects $USER@localhost:linux-lab/received/    # copy a directory
rsync -av projects/ received/sync/    # sync: the trailing / copies the contents
rsync -av --dry-run --delete projects/ received/sync/    # preview a mirror
rsync -av --delete projects/ received/sync/    # mirror: deletes extra files in the target
rsync -avz -e "ssh -i $HOME/linux-lab/lab_key" projects/ $USER@localhost:linux-lab/received/remote/    # over SSH
```

Port forwarding:

```bash
ssh -i ~/linux-lab/lab_key -f -N -L 9000:localhost:80 $USER@localhost    # local port 9000 goes to port 80 on the server
curl -sI http://localhost:9000 | head -n 1    # reaches nginx from the systemd topic
pkill -f "9000:localhost:80"    # close the tunnel
```

## 32. UFW firewall

> [!WARNING]
> On a remote server, allow SSH **before** enabling a firewall, or you will lock yourself out.

UFW is the simple firewall tool on Ubuntu:

```bash
sudo ufw allow OpenSSH    # allow SSH first
sudo ufw default deny incoming    # block incoming by default
sudo ufw default allow outgoing    # allow outgoing
sudo ufw --force enable    # turn on
sudo ufw allow 80/tcp    # open a port
sudo ufw allow from 192.168.1.0/24 to any port 5432 proto tcp    # allow one network only
sudo ufw limit OpenSSH    # slow down repeated connections
sudo ufw status numbered    # list rules
sudo ufw delete allow 80/tcp    # remove a rule
sudo ufw disable    # turn off
```

The rules underneath:

```bash
sudo nft list ruleset | head -n 30    # nftables: the modern backend
sudo iptables -L -n -v | head -n 30    # iptables view
sudo iptables -t nat -L -n    # NAT rules
```

## 33. Cloud networking: VNet and subnets

A cloud network works like a normal one, but you define it in software. Azure calls it a **VNet**. AWS and Google Cloud call it a **VPC**.

| Term | Meaning |
|---|---|
| VNet / VPC | Your private network in the cloud, such as `10.0.0.0/16` |
| Subnet | A slice of it, such as `10.0.1.0/24` for web servers |
| Public / private subnet | Reachable from the internet / internal only |
| Network security group | Firewall rules for a subnet or VM |
| Route table | Where traffic goes next |
| NAT gateway | Lets private servers reach the internet without being reachable from it |
| Load balancer | Shares traffic between servers |

```text
Internet → Load balancer → Web subnet 10.0.1.0/24 → App subnet 10.0.2.0/24 → DB subnet 10.0.3.0/24
                           (public)                  (private)                 (private)
```

The number after `/` is the prefix length. A larger number means a smaller network.

| CIDR | Total addresses | Typical use |
|---|---|---|
| `/16` | 65,536 | Whole VNet |
| `/24` | 256 | One subnet |
| `/32` | 1 | One host, in firewall rules |

```bash
sudo apt install -y ipcalc    # subnet calculator
ipcalc 10.0.0.0/16    # a whole VNet
ipcalc 10.0.1.0/24    # one subnet
ipcalc 10.0.0.0/16 -s 200 100 50    # split a network by number of hosts needed
ip -br addr    # a cloud VM usually sees only its private IP
curl -s https://ifconfig.me; echo    # the public IP the internet sees (asks an outside website)
```

If a cloud VM is unreachable, check in this order: VM running, public IP, security group, route table, UFW on the VM, then the service itself.

---

# Phase 6: Disks and Storage

## 34. Disk usage and inodes: df, du

`df` shows free space per filesystem. `du` shows what uses it. A filesystem can also run out of **inodes**: each file needs one, so millions of tiny files can fill a disk that still has free space.

```bash
df -h    # space per filesystem
df -hT    # include the filesystem type
df -i    # inode usage: check IUse%
sudo du -sh /var/log    # total size of a directory
sudo du -h --max-depth=1 /var 2>/dev/null | sort -hr | head    # largest subdirectories
sudo find /var -xdev -type f -size +50M -exec ls -lh {} + 2>/dev/null    # large files
du --inodes -d 1 ~ 2>/dev/null | sort -nr | head -n 5    # directories with the most files
sudo lsof +L1    # deleted files still using space
```

Free space safely:

```bash
sudo journalctl --disk-usage    # space used by the journal
sudo journalctl --vacuum-size=200M    # delete archived journal files until about 200 MB remain
sudo apt clean    # delete downloaded packages
sudo apt autoremove -y    # remove unused packages
```

Run out of inodes on a virtual disk:

```bash
cd ~/linux-lab
truncate -s 20M inode.img
I1=$(sudo losetup --find --show inode.img)    # attach the file as a disk
echo "$I1"    # must show a /dev/loop name
sudo mkfs.ext4 -q -N 64 "$I1"    # filesystem with very few inodes
sudo mkdir -p /mnt/labinode && sudo mount "$I1" /mnt/labinode
sudo touch /mnt/labinode/file{1..200} 2>&1 | tail -n 2    # fails: No space left on device
df -h /mnt/labinode    # there is still space
df -i /mnt/labinode    # but no inodes
sudo rm -f /mnt/labinode/file*    # deleting files frees inodes
df -i /mnt/labinode
sudo umount /mnt/labinode && sudo losetup -d "$I1" && rm inode.img    # clean up
```

## 35. Partitions, filesystems and mounting

The steps are always: **disk → partition → filesystem → mount → /etc/fstab**.

These labs use files as virtual disks (loop devices), so your real disks are not touched. **Stay in one terminal**, because `$D1` holds the disk name.

Look first:

```bash
lsblk -f    # disks, filesystems, UUIDs, mount points
sudo fdisk -l | head -n 20    # partition tables
sudo blkid    # filesystem UUIDs
findmnt -t ext4,xfs    # mounted filesystems
```

Create a virtual disk and partition it:

```bash
cd ~/linux-lab
truncate -s 1G disk1.img    # 1 GB file that uses no real space yet
D1=$(sudo losetup --find --show --partscan disk1.img)    # attach it as a disk
echo "$D1"    # must show something like /dev/loop5: stop if it is empty
sudo parted -s "$D1" mklabel gpt    # new GPT partition table: erases the disk
sudo parted -s "$D1" mkpart data1 ext4 1MiB 400MiB    # partition 1
sudo parted -s "$D1" mkpart data2 xfs 400MiB 900MiB    # partition 2
sudo partprobe "$D1"    # make the kernel reread the table
sudo parted -s "$D1" print    # show the result
lsblk "$D1"    # see the partitions
```

**Run alone**: the interactive way, common in exams. Keys: `p` print, `n` new, `d` delete, `t` type, `w` write, `q` quit without saving.

```bash
sudo fdisk "$D1"    # press p to look, then q to quit
```

Create filesystems and mount them:

```bash
sudo mkfs.ext4 -L LABDATA "${D1}p1"    # format as ext4
sudo mkfs.xfs "${D1}p2"    # format as XFS
sudo mkdir -p /mnt/lab1 /mnt/lab2    # create mount points
sudo mount "${D1}p1" /mnt/lab1    # mount
sudo mount "${D1}p2" /mnt/lab2
df -hT /mnt/lab1 /mnt/lab2    # check type and size
echo "hello disk" | sudo tee /mnt/lab1/test.txt    # write a file
sudo mount -o remount,ro /mnt/lab1    # switch to read-only
sudo mount -o remount,rw /mnt/lab1    # back to read-write
```

Mount at boot with `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.lab-backup    # always back up first
UUID=$(sudo blkid -s UUID -o value "${D1}p1")    # names can change, UUIDs do not
echo "UUID=$UUID /mnt/lab1 ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab    # nofail: boot even if missing
sudo systemctl daemon-reload    # systemd reads fstab too
sudo umount /mnt/lab1
sudo mount -a    # test fstab now, not at the next reboot
findmnt /mnt/lab1    # confirm
sudo sed -i '\|/mnt/lab1|d' /etc/fstab    # remove the lab entry
sudo systemctl daemon-reload
```

Check, repair and clean up:

```bash
sudo umount /mnt/lab1    # never run fsck on a mounted filesystem
sudo fsck.ext4 -f "${D1}p1"    # check ext4
sudo umount /mnt/lab2
sudo xfs_repair -n "${D1}p2"    # check XFS without changing it
sudo losetup -d "$D1"    # detach the virtual disk
rm disk1.img
```

If you see "target is busy", find what is using it:

```bash
sudo lsof +D /mnt/lab1 2>/dev/null    # open files under a directory
sudo fuser -vm /    # processes using the filesystem at a mount point
```

## 36. Swap

Swap is disk space used when memory runs low.

```bash
swapon --show    # active swap
free -h    # memory and swap
sudo fallocate -l 256M /swapfile-lab    # create the file
sudo chmod 600 /swapfile-lab    # only root may read it
sudo mkswap /swapfile-lab    # format as swap
sudo swapon /swapfile-lab    # turn on
swapon --show    # confirm
cat /proc/sys/vm/swappiness    # how readily the kernel swaps
sudo swapoff /swapfile-lab    # turn off
sudo rm /swapfile-lab    # delete
```

To keep swap after a reboot, add `/swapfile none swap sw 0 0` to `/etc/fstab`.

## 37. LVM

LVM lets you resize storage and combine disks.

```text
Disks  →  Physical Volumes (PV)  →  Volume Group (VG)  →  Logical Volumes (LV)  →  filesystem
```

Prepare three virtual disks. **Stay in one terminal.**

```bash
cd ~/linux-lab
truncate -s 1G lvm1.img lvm2.img lvm3.img    # three 1 GB virtual disks
D1=$(sudo losetup --find --show lvm1.img)
D2=$(sudo losetup --find --show lvm2.img)
D3=$(sudo losetup --find --show lvm3.img)
echo "$D1 $D2 $D3"    # must show three /dev/loop names
```

Create:

```bash
sudo pvcreate "$D1" "$D2"    # 1. make physical volumes
sudo pvs    # list them
sudo vgcreate vg_lab "$D1" "$D2"    # 2. combine into a volume group
sudo vgs    # list groups and free space
sudo lvcreate -L 500M -n lv_data vg_lab    # 3. create a logical volume
sudo lvs    # list logical volumes
sudo mkfs.ext4 /dev/vg_lab/lv_data    # 4. format
sudo mkdir -p /mnt/lvm
sudo mount /dev/vg_lab/lv_data /mnt/lvm    # 5. mount
df -h /mnt/lvm
lsblk    # see how it fits together
```

Extend while in use:

```bash
sudo lvextend -r -L +300M /dev/vg_lab/lv_data    # -r also grows the filesystem
df -h /mnt/lvm    # larger, with no downtime
```

Without `-r`, you grow the filesystem yourself: `resize2fs /dev/vg/lv` for ext4, or `xfs_growfs /mountpoint` for XFS. To use all free space, run `lvextend -r -l +100%FREE`.

Snapshot and roll back:

```bash
echo "important" | sudo tee /mnt/lvm/file.txt    # original data
sync    # flush it to disk
sudo lvcreate -s -L 200M -n snap_data /dev/vg_lab/lv_data    # take a snapshot
echo "broken" | sudo tee /mnt/lvm/file.txt    # damage the data
sudo umount /mnt/lvm
sudo lvconvert --merge vg_lab/snap_data    # roll back to the snapshot
sudo mount /dev/vg_lab/lv_data /mnt/lvm
cat /mnt/lvm/file.txt    # "important" is back
```

Replace a disk while data stays online:

```bash
sudo vgextend vg_lab "$D3"    # add a new disk: pvcreate runs automatically
sudo pvmove "$D1"    # move data off the old disk
sudo vgreduce vg_lab "$D1"    # remove it from the group
sudo pvremove "$D1"    # wipe the LVM label
sudo pvs    # confirm
```

Shrink. This is risky, so back up first. XFS cannot shrink this way:

```bash
sudo umount /mnt/lvm    # ext4 must be unmounted to shrink
sudo lvreduce -y -r -L 400M /dev/vg_lab/lv_data    # -r shrinks the filesystem first
sudo mount /dev/vg_lab/lv_data /mnt/lvm
df -h /mnt/lvm
```

Clean up:

```bash
sudo umount /mnt/lvm
sudo lvremove -y vg_lab/lv_data    # remove the logical volume
sudo vgremove vg_lab    # remove the group
sudo pvremove "$D2" "$D3"    # remove the physical volumes
sudo losetup -d "$D1" "$D2" "$D3"    # detach the disks
rm lvm1.img lvm2.img lvm3.img
```

## 38. RAID

| Level | Minimum disks | Survives | Usable space |
|---|---|---|---|
| 0 | 2 | No failures | 100% |
| 1 | 2 | All but one disk | One disk |
| 5 | 3 | 1 disk | Total minus 1 disk |
| 6 | 4 | 2 disks | Total minus 2 disks |
| 10 | 4 | 1 per mirror | 50% |

RAID is not a backup: deleted files are deleted on every disk.

```bash
cd ~/linux-lab
truncate -s 300M raid1.img raid2.img raid3.img
R1=$(sudo losetup --find --show raid1.img)
R2=$(sudo losetup --find --show raid2.img)
R3=$(sudo losetup --find --show raid3.img)
echo "$R1 $R2 $R3"    # must show three /dev/loop names
sudo mdadm --create /dev/md50 --run --level=1 --raid-devices=2 --spare-devices=1 "$R1" "$R2" "$R3"    # mirror with one spare
cat /proc/mdstat    # status and rebuild progress
sudo mdadm --detail /dev/md50    # details
sudo mdadm --wait /dev/md50    # wait for the first sync
sudo mdadm /dev/md50 --fail "$R1"    # simulate a disk failure
sleep 3; cat /proc/mdstat    # the spare takes over
sudo mdadm --wait /dev/md50    # wait for the rebuild
sudo mdadm /dev/md50 --remove "$R1"    # remove the failed disk
```

```bash
sudo mdadm --stop /dev/md50    # clean up
sudo mdadm --zero-superblock "$R1" "$R2" "$R3"    # erase RAID labels
sudo losetup -d "$R1" "$R2" "$R3"
rm raid1.img raid2.img raid3.img
```

## Practice: Phase 6

1. List the listening TCP ports without their header line.
2. Show errors logged since the last boot, newest first.
3. Write the cron schedule for 23:15 every Sunday.
4. A volume `/dev/vg0/web` is full, and its group has free space. Add 5 GB and grow the filesystem in one command.

<details>
<summary>Answers</summary>

```text
1. sudo ss -tlnpH
2. sudo journalctl -p err -b -r --no-pager
3. 15 23 * * 0
4. sudo lvextend -r -L +5G /dev/vg0/web
```

</details>

---

# Phase 7: Security and System Internals

## 39. Security hardening

Audit:

```bash
sudo ss -tulpn    # exposed ports: is each one needed?
awk -F: '$3 == 0 {print $1}' /etc/passwd    # only root should have UID 0
sudo awk -F: '$2 == "" {print $1}' /etc/shadow    # accounts with no password
awk -F: '$7 ~ /(bash|sh|zsh)$/ {print $1}' /etc/passwd    # accounts that can log in
sudo find / -xdev -type f -perm -4000 2>/dev/null    # setuid programs
sudo find / -xdev -type f -perm -0002 2>/dev/null | head    # files anyone can change
sudo journalctl _COMM=sshd --since today --no-pager | grep -i "failed" | tail    # failed SSH logins
apt list --upgradable 2>/dev/null | wc -l    # pending updates
```

Harden SSH. **Confirm key login works first**, and keep your current session open:

```text
# /etc/ssh/sshd_config.d/00-hardening.conf
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
```

```bash
sudo sshd -t && sudo systemctl reload ssh    # check, then apply
```

Automatic protection:

```bash
sudo apt install -y fail2ban unattended-upgrades    # block attackers, install security updates
sudo systemctl enable --now fail2ban
sudo fail2ban-client status    # active jails
sudo unattended-upgrade --dry-run    # test automatic updates
```

Encryption and certificates:

```bash
cd ~/linux-lab
openssl rand -base64 24    # generate a strong password
openssl req -x509 -newkey rsa:2048 -nodes -keyout lab.key -out lab.crt -days 30 -subj "/CN=lab.local"    # self-signed certificate
openssl x509 -in lab.crt -noout -subject -dates    # inspect it
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -enddate    # expiry of a live certificate
```

## 40. AppArmor

AppArmor limits what each program can do, even when file permissions allow it. Ubuntu enables it by default.

| Mode | Effect |
|---|---|
| enforce | Blocks and logs |
| complain | Only logs |

```bash
sudo aa-status | head -n 15    # loaded profiles and modes
ls /etc/apparmor.d | head    # profile files
sudo journalctl -k --no-pager | grep -i 'apparmor="DENIED"' | tail    # blocked actions
```

## 41. Boot, kernel and modules

```text
Firmware (UEFI/BIOS)  →  GRUB  →  kernel + initramfs  →  systemd  →  default target  →  login
```

```bash
systemd-analyze    # total boot time
systemd-analyze blame --no-pager | head    # slowest units
systemd-analyze critical-chain --no-pager    # what delayed boot
cat /proc/cmdline    # kernel boot parameters
ls /boot    # kernels and initramfs images
cat /etc/default/grub    # GRUB settings: run sudo update-grub after changes
lsmod | head    # loaded modules
modinfo loop | head -n 5    # module details
sudo modprobe dummy    # load a module
lsmod | grep dummy    # confirm
sudo modprobe -r dummy    # unload it
```

These restart or shut down the machine:

```text
sudo systemctl reboot                restart
sudo systemctl poweroff              shut down
sudo shutdown -r +10 "Maintenance"   restart in 10 minutes and warn users
sudo shutdown -c                     cancel a scheduled shutdown
sudo systemctl isolate rescue.target single-user repair mode
```

**Reset a lost root password (console access needed):** hold `Shift` or press `Esc` at boot, press `e` on the GRUB entry, replace `ro` with `rw init=/bin/bash` on the `linux` line, press `Ctrl+X`, run `passwd`, then `exec /sbin/init`.

## 42. Containers, namespaces and cgroups

A container is a normal process with **namespaces** (what it can see) and **cgroups** (what it can use).

```bash
lsns | head    # namespaces on this system
sudo unshare --pid --fork --mount-proc ps aux    # a process that sees only itself
sudo unshare --uts sh -c 'hostname container1; hostname'    # its own hostname
hostname    # the real one is unchanged
systemd-cgls --no-pager | head -n 20    # cgroup tree
systemd-cgtop -b -n 1 | head    # resource use per cgroup
sudo systemd-run --wait -p MemoryMax=50M -p CPUQuota=20% sleep 2    # run with limits
```

Containers with Docker:

```bash
sudo apt install -y docker.io    # install Docker from Ubuntu packages
sudo docker run --rm hello-world    # test it
sudo docker run -d --name web -p 8081:80 --memory 128m nginx    # run a web server with a memory limit
sudo docker ps    # running containers
curl -sI localhost:8081 | head -n 1    # test it
sudo docker logs web | tail -n 5    # its logs
sudo docker exec web cat /etc/os-release    # run a command inside
sudo docker stats --no-stream    # resource use
sudo docker rm -f web    # stop and remove
```

---

# Phase 8: Incident Labs

## 43. How to handle an incident

Each lab breaks something on purpose, then finds and fixes it. Always follow the same order:

```text
1. Symptom    What exactly fails? Copy the error message.
2. Evidence   Status, logs, permissions, disk, network.
3. Cause      One sentence, proven by the evidence.
4. Fix        The smallest safe change.
5. Verify     Test it again.
6. Document   So nobody has to solve it twice.
```

Write up each incident with this template:

```bash
cat > ~/linux-lab/incident-template.md <<'EOF'
# Incident: (title)
- Date and environment:
- Symptom:
- Impact:
- Evidence (commands and output):
- Root cause:
- Fix:
- How it was verified:
- How to prevent it:
EOF
```

## 44. Incident: SSH connection failure

**Week 1.** Needs the lab key from [SSH keys and server hygiene](#9-ssh-keys-and-server-hygiene).

Problem 1, wrong port:

```bash
ssh -p 2222 -o BatchMode=yes $USER@localhost true    # symptom: Connection refused
sudo ss -tlnp | grep -E 'ssh|:22 '    # evidence: SSH listens on port 22
ssh -p 22 -i ~/linux-lab/lab_key $USER@localhost 'echo connected'    # fix: use the right port
```

Problem 2, wrong key:

```bash
ssh-keygen -q -t ed25519 -f ~/linux-lab/wrong_key -N "" -C "wrong key"    # a key the server does not know
ssh -i ~/linux-lab/wrong_key -o IdentitiesOnly=yes -o BatchMode=yes $USER@localhost true    # symptom: Permission denied
ssh -v -i ~/linux-lab/wrong_key -o IdentitiesOnly=yes -o BatchMode=yes $USER@localhost true 2>&1 | grep -i "offering"    # evidence: which key is offered
sudo journalctl -u ssh -n 10 --no-pager    # evidence: the server's side
ssh -i ~/linux-lab/lab_key -o IdentitiesOnly=yes $USER@localhost 'echo connected'    # fix: use the authorised key
```

Problem 3, wrong permissions:

```bash
chmod 644 ~/linux-lab/lab_key    # break it: others can read the private key
ssh -i ~/linux-lab/lab_key -o IdentitiesOnly=yes -o BatchMode=yes $USER@localhost true    # symptom: UNPROTECTED PRIVATE KEY FILE
ls -l ~/linux-lab/lab_key    # evidence: -rw-r--r--
chmod 600 ~/linux-lab/lab_key    # fix
ssh -i ~/linux-lab/lab_key -o IdentitiesOnly=yes $USER@localhost 'echo connected'    # verify
```

| Error | Usual cause |
|---|---|
| Connection refused | Wrong port, or SSH is not running |
| Connection timed out | Firewall, security group or wrong IP |
| Permission denied (publickey) | Wrong user or key, or bad permissions on `~/.ssh` |
| Host key verification failed | The server was rebuilt, or it is a different server. Find out why before removing the old key |

## 45. Incident: config file not found

**Week 2.** Needs the files from [Service users and file ownership](#15-service-users-and-file-ownership). This service reads its config from a path that does not exist.

```bash
sudo tee /etc/systemd/system/labconf.service > /dev/null <<'EOF'
[Unit]
Description=Lab incident: wrong config path

[Service]
Type=oneshot
User=labapp
ExecStart=/usr/bin/cat /etc/labapp/config/app.conf
EOF
sudo systemctl daemon-reload
```

```bash
sudo systemctl start labconf    # symptom: the job fails
systemctl status labconf --no-pager    # evidence: exit code 1
sudo journalctl -u labconf -n 5 --no-pager    # evidence: No such file or directory
systemctl cat labconf | grep ExecStart    # which path does it use?
sudo ls -l /etc/labapp    # what is really there?
sudo find /etc -name "app.conf"    # locate the file
sudo sed -i 's|/etc/labapp/config/app.conf|/etc/labapp/app.conf|' /etc/systemd/system/labconf.service    # fix the path
sudo systemctl daemon-reload    # needed after editing a unit
sudo systemctl start labconf && echo "fixed"    # verify
sudo journalctl -u labconf -n 5 --no-pager    # it now prints port=8088
```

**Prevent it:** use absolute paths, and test the config in DEV before PROD.

## 46. Incident: permission denied on logs

**Week 3.** Needs the files from [Service users and file ownership](#15-service-users-and-file-ownership). This service cannot write its log.

```bash
sudo tee /etc/systemd/system/lablog.service > /dev/null <<'EOF'
[Unit]
Description=Lab incident: log permissions

[Service]
Type=oneshot
User=labapp
ExecStart=/bin/sh -c 'date >> /var/log/labapp/app.log'
EOF
sudo systemctl daemon-reload
sudo chown -R root:root /var/log/labapp    # break it: wrong owner
```

```bash
sudo systemctl start lablog    # symptom: the job fails
sudo journalctl -u lablog -n 5 --no-pager    # evidence: Permission denied
systemctl show lablog -p User    # which user does it run as?
sudo namei -l /var/log/labapp/app.log    # check owner and mode at every level
sudo -u labapp touch /var/log/labapp/app.log    # reproduce it as that user
sudo chown -R labapp:labapp /var/log/labapp    # fix: give the service its own log directory
sudo chmod 750 /var/log/labapp    # nobody else needs access
sudo systemctl start lablog && echo "fixed"    # verify
sudo tail -n 2 /var/log/labapp/app.log    # the log is written
```

**Do not** fix it with `chmod 777` or by running the service as root. Both work, and both let far more than this service change the files.

## 47. Incident: high CPU

**Week 4.** A runaway process is using a whole CPU core.

```bash
sudo systemd-run --unit=runaway sh -c 'exec yes > /dev/null'    # break it: start a CPU hog as a service
sleep 5; uptime    # symptom: load is climbing
top -b -n 1 | head -n 12    # evidence: yes is near 100% CPU
ps aux --sort=-%cpu | head -n 4    # evidence: PID, user and command
P=$(pgrep -x yes | head -n 1)    # save its PID
ps -o pid,ppid,user,etime,ni,cmd -p $P    # who started it, and when?
systemctl status $P --no-pager    # which service does it belong to?
sudo systemctl set-property --runtime runaway.service CPUQuota=20%    # contain it: limit to 20% of one core
sleep 5; top -b -n 2 -d 2 -p $P | tail -n 1    # confirm the drop
sudo systemctl stop runaway    # fix: stop the service, not only the process
pgrep -x yes || echo "fixed"    # verify
```

If the process is not a service, use `kill PID` first, wait a few seconds, and use `kill -9 PID` only if it ignores you. If a killed process comes back, something restarts it, so stop its service.

## 48. Incident: disk full

**Week 5.** Needs the user from [Service users and file ownership](#15-service-users-and-file-ownership). It uses a small virtual disk, so your real disk is safe. **Stay in one terminal.**

```bash
cd ~/linux-lab
truncate -s 60M full.img
F1=$(sudo losetup --find --show full.img)    # attach the file as a disk
echo "$F1"    # must show a /dev/loop name
sudo mkfs.ext4 -q "$F1"
sudo mkdir -p /mnt/labfull && sudo mount "$F1" /mnt/labfull
sudo chown labapp:labapp /mnt/labfull    # the service writes here
```

```bash
sudo tee /etc/systemd/system/labdisk.service > /dev/null <<'EOF'
[Unit]
Description=Lab incident: disk full

[Service]
Type=oneshot
User=labapp
ExecStart=/bin/sh -c 'head -c 1M /dev/zero > /mnt/labfull/data.bin'
EOF
sudo systemctl daemon-reload
```

```bash
sudo systemctl start labdisk && echo "works"    # normal state
sudo dd if=/dev/zero of=/mnt/labfull/old-debug.log bs=1M    # break it: a huge log fills the disk
sudo systemctl start labdisk    # symptom: the job fails
sudo journalctl -u labdisk -n 5 --no-pager    # evidence: No space left on device
df -h /mnt/labfull    # evidence: 100% used
df -i /mnt/labfull    # inodes are fine, so it is space
sudo du -ah /mnt/labfull | sort -hr | head -n 5    # find the largest file
sudo lsof /mnt/labfull/old-debug.log    # is a program still writing to it?
sudo truncate -s 0 /mnt/labfull/old-debug.log    # fix: empty it, which is safe even if it is open
df -h /mnt/labfull    # space is back
sudo systemctl start labdisk && echo "fixed"    # verify the service is restored
```

```bash
sudo umount /mnt/labfull && sudo losetup -d "$F1" && rm full.img    # clean up
```

**Clean safely:** find out what a file is before removing it. Never delete database files or anything in `/var/lib` by hand. Deleting an open log does not free space until the program restarts, so empty it instead. Prevent it with log rotation and an alert at 80%.

## 49. Quick troubleshooting checklists

**Disk full**

```bash
df -h    # which filesystem is full
df -i    # or has it run out of inodes?
sudo du -xh --max-depth=2 / 2>/dev/null | sort -hr | head -n 15    # largest directories
sudo find / -xdev -type f -size +100M -exec ls -lh {} + 2>/dev/null    # large files
sudo lsof +L1    # deleted files still held open: restart the program to free the space
```

**Service will not start**

```bash
systemctl status nginx --no-pager -l    # state and exit code
sudo journalctl -u nginx -n 50 --no-pager    # the reason is usually here
sudo nginx -t    # test the config, if the program supports it
sudo ss -tulpn | grep ':80 '    # is the port already taken?
```

**Server is slow**

```bash
uptime    # is load higher than the number of cores?
ps aux --sort=-%cpu | head -n 5    # CPU use
ps aux --sort=-%mem | head -n 5    # memory use
vmstat 1 5    # swapping or disk wait?
ps -eo pid,stat,wchan:20,comm | awk '$2 ~ /^D/'    # processes stuck on I/O
```

**Website is unreachable**

```bash
ip -br addr    # 1. do I have an IP?
ip route    # 2. do I have a gateway?
ping -c 2 1.1.1.1    # 3. does the network work?
dig example.com +short    # 4. does DNS work?
nc -zv -w 3 example.com 443    # 5. is the port open?
curl -Iv https://example.com 2>&1 | tail -n 15    # 6. does the application answer?
```

**Permission denied**

```bash
id    # who am I?
namei -l ~/linux-lab/app.log    # permissions on every directory in the path
getfacl ~/linux-lab/app.log    # any ACLs?
lsattr ~/linux-lab/app.log    # is it immutable?
```

---

# Phase 9: RHEL and RHCSA Only

## 50. Ubuntu and RHEL differences

> [!IMPORTANT]
> **Everything in this phase is for RHEL only** (also Rocky Linux and AlmaLinux). Do not run it on Ubuntu. It covers the RHCSA concepts that differ from Ubuntu.

Most topics in the other phases, such as permissions, find, grep, systemd and LVM, work the same way on RHEL. These parts differ:

| Topic | Ubuntu | RHEL |
|---|---|---|
| Packages | `apt`, `dpkg` | `dnf`, `rpm` |
| Mandatory access control | AppArmor | SELinux |
| Firewall | `ufw` | `firewalld` |
| Network configuration | netplan | NetworkManager (`nmcli`) |
| Admin group | `sudo` | `wheel` |
| SSH service name | `ssh` | `sshd` |
| General log | `/var/log/syslog` | `/var/log/messages` |
| Login log | `/var/log/auth.log` | `/var/log/secure` |
| Default filesystem | ext4 | XFS |
| Containers | Docker is common | Podman |

## 51. RHEL: packages and admin users

**RHEL only.**

```bash
sudo dnf check-update    # see available updates
sudo dnf upgrade -y    # install updates
dnf search httpd    # search
dnf info httpd    # details
sudo dnf install -y httpd    # install the Apache web server
sudo systemctl enable --now httpd    # start it
rpm -qa | head    # installed packages
rpm -ql httpd | head    # files installed by a package
rpm -qf /usr/bin/ls    # which package owns a file
rpm -qc httpd    # its config files
dnf provides "*/semanage"    # which package provides a command
dnf repolist    # enabled repositories
dnf history    # past transactions
```

Admin users on RHEL belong to `wheel`:

```bash
sudo useradd rheladmin    # create a user
sudo passwd rheladmin    # set a password: asks for input
sudo usermod -aG wheel rheladmin    # give sudo rights
```

## 52. RHEL: SELinux

**RHEL only.** SELinux gives every file, process and port a **label**. Policy decides which labels may interact, so a hacked web server cannot read other files even if permissions allow it.

| Mode | Effect |
|---|---|
| Enforcing | Blocks and logs |
| Permissive | Only logs: for troubleshooting |
| Disabled | Off: avoid |

```bash
getenforce    # current mode
sestatus    # details
sudo setenforce 0    # permissive until reboot: for testing only
sudo setenforce 1    # enforcing
grep ^SELINUX= /etc/selinux/config    # mode used at boot
sudo dnf install -y policycoreutils-python-utils setroubleshoot-server    # management tools
```

File labels (contexts):

```bash
ls -Zd /var/www/html    # label of the default web directory
ps -eZ | grep httpd | head -n 3    # label of the web server
sudo mkdir -p /web && echo "hello" | sudo tee /web/index.html    # custom web directory
ls -Z /web    # wrong label: the web server cannot read it
sudo semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"    # add a permanent label rule
sudo restorecon -Rv /web    # apply it
ls -Z /web    # now httpd_sys_content_t
```

Booleans, ports and denials:

```bash
getsebool -a | grep httpd | head    # on/off policy switches
sudo setsebool -P httpd_can_network_connect on    # change one permanently
sudo semanage port -l | grep http_port_t    # ports the web server may use
sudo semanage port -a -t http_port_t -p tcp 8899    # allow another port
sudo ausearch -m avc -ts recent    # recent denials
sudo sealert -a /var/log/audit/audit.log | head -n 40    # explanations and suggested fixes
```

Clean up:

```bash
sudo semanage port -d -t http_port_t -p tcp 8899    # remove the port rule
sudo semanage fcontext -d "/web(/.*)?"    # remove the label rule
sudo rm -r /web    # delete the test directory
sudo dnf remove -y httpd    # remove the web server
```

Fix the label, port or boolean. Do not disable SELinux. Read a suggested fix before applying it.

## 53. RHEL: firewalld

**RHEL only.** Rules belong to **zones**. Without `--permanent`, a rule is lost on reload or reboot.

```bash
sudo firewall-cmd --state    # check it is running
sudo firewall-cmd --get-default-zone    # default zone
sudo firewall-cmd --get-active-zones    # zones in use
sudo firewall-cmd --list-all    # current rules
sudo firewall-cmd --permanent --add-service=http    # allow a service
sudo firewall-cmd --permanent --add-port=8080/tcp    # allow a port
sudo firewall-cmd --reload    # apply permanent rules
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="5432" protocol="tcp" accept'    # allow one network only
sudo firewall-cmd --permanent --remove-port=8080/tcp    # remove a rule
sudo firewall-cmd --reload    # apply again
```

## 54. RHEL: NetworkManager

**RHEL only.**

```bash
nmcli device status    # network devices
nmcli connection show    # saved profiles
nmcli -f ipv4 connection show "$(nmcli -t -f NAME connection show --active | head -n 1)"    # IPv4 settings of the first active profile
sudo hostnamectl set-hostname rhel-lab    # set the hostname
```

Set a static IP. Change the profile name and addresses, and use the VM console because a mistake can disconnect you:

```text
sudo nmcli connection modify "eth0" ipv4.method manual ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1
sudo nmcli connection up "eth0"
```

## 55. RHEL: Podman and tuned

**RHEL only.** Podman uses nearly the same commands as Docker, but needs no background service and can run without root.

```bash
sudo dnf install -y podman    # install
podman run -d --name web -p 8081:80 docker.io/library/nginx    # run a container as a normal user
podman ps    # running containers
podman logs web | tail -n 5    # logs
podman rm -f web    # stop and remove
```

`tuned` applies performance profiles:

```bash
sudo dnf install -y tuned && sudo systemctl enable --now tuned    # install and start
tuned-adm active    # current profile
tuned-adm recommend    # suggested profile
sudo tuned-adm profile virtual-guest    # switch profile
```

## 56. RHEL: reset the root password

**RHEL only** (RHEL 8 and 9). You need the machine's console.

```text
1. Restart, and press e on the GRUB menu entry
2. Add  rd.break  to the end of the line starting with linux, then press Ctrl+X
3. mount -o remount,rw /sysroot      make the disk writable
4. chroot /sysroot                   enter the real system
5. passwd root                       set the new password
6. touch /.autorelabel               repair SELinux labels at next boot
7. exit, then exit again             continue booting
```

---

## Dangerous commands

Do not run these. Learn to recognise them.

| Command | Why it is dangerous |
|---|---|
| `rm -rf /` or `rm -rf $VAR/` | Deletes everything. An empty `$VAR` turns the second into the first |
| `dd if=... of=/dev/sda` | Overwrites a whole disk |
| `mkfs /dev/sda1` | Erases a filesystem |
| `chmod -R 777 /` | Breaks security and many programs |
| `curl URL \| sudo bash` | Runs unseen code as root. Download and read it first |
| `> important.conf` | Empties the file |
| `usermod -G group user` | Without `-a`, removes the user's other extra groups |

## Clean up the lab

First unmount and detach any virtual disks, using the clean-up block in each storage topic.

```bash
sudo systemctl disable --now lab lab-job.timer    # stop the lab services
sudo rm -f /etc/systemd/system/{lab,labconf,lablog,labdisk,lab-job}.service /etc/systemd/system/lab-job.timer    # remove unit files
sudo systemctl daemon-reload
sudo rm -rf /srv/labapp /etc/labapp /var/log/labapp /etc/linux-lab.conf    # remove the lab app
sudo userdel labapp    # remove the service user
sed -i '/lab key$/d' ~/.ssh/authorized_keys    # stop the lab key from logging in
losetup -a    # should list no linux-lab images
cd ~ && rm -r ~/linux-lab    # delete the practice folder
```

## Sources

The explanations and labs here were written for this course. These repositories helped decide which topics to include, and are good further reading:

- [bobbyiliev/101-linux-commands](https://github.com/bobbyiliev/101-linux-commands): one chapter per command
- [Pradumnasaraf/DevOps](https://github.com/Pradumnasaraf/DevOps/blob/main/docs/linux/commands.md): short command list for DevOps
- [trinib/Linux-Bash-Commands](https://github.com/trinib/Linux-Bash-Commands): large list of bash commands
- [jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line): command-line tips on one page
- [jrandj/redhat](https://github.com/jrandj/redhat): RHCSA and RHCE notes on storage, networking and security
- [ivanmorenoj/RHCSA-Notes](https://github.com/ivanmorenoj/RHCSA-Notes): RHCSA topics in order
