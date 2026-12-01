# Cybersecurity Training – Day 27

## Topic: Linux File Permissions and Privilege Escalation Basics

### Objective
To understand Linux user privileges, file permission models, and common misconfigurations that allow a low-privileged user to escalate privileges to `root` in a Linux environment.

---

### Tasks Performed

#### Task 1 – Auditing User Context and Sudo Privileges
After gaining initial low-privilege access on a TryHackMe Linux lab machine, we checked our current user identity, group memberships, and `sudo` permissions.

**Commands:**
```bash
whoami
id
sudo -l
uname -a
```

**Purpose:**
* `whoami` – Displays the current active username.
* `id` – Displays UID, GID, and group memberships (e.g., `sudo`, `docker`, `adm`).
* `sudo -l` – Lists commands the current user is permitted to run with `sudo`.
* `uname -a` – Displays kernel version and system architecture.

#### Task 2 – Understanding Linux File Permissions (`chmod` & `chown`)
We reviewed standard read (`r=4`), write (`w=2`), and execute (`x=1`) permissions across Owner, Group, and Others, and inspected sensitive system files like `/etc/passwd` and `/etc/shadow`.

**Commands:**
```bash
ls -la /etc/passwd /etc/shadow
chmod 600 private_key.pem
```

**Purpose:**
* `ls -la` – Lists file permissions, ownership, and hidden files.
* `chmod 600` – Restricts read and write permissions exclusively to the file owner.

#### Task 3 – Finding SUID Binaries
We searched the filesystem for binaries configured with the **SUID (Set Owner User ID)** bit, which execute with the permissions of the file owner (`root`).

**Command:**
```bash
find / -perm -4000 -type f 2>/dev/null
```

**Purpose:**
* `find / -perm -4000` – Searches from `/` for files with the SUID permission bit set.
* `2>/dev/null` – Suppresses "Permission denied" error messages for cleaner output.

#### Task 4 – Inspecting Scheduled Cron Jobs
We checked system-wide scheduled tasks to understand how misconfigured file permissions on cron scripts can lead to privilege escalation.

**Command:**
```bash
cat /etc/crontab
```

---

### Important Commands Practised

| Command | Purpose |
| :--- | :--- |
| `id` | Shows current user ID and group privileges |
| `sudo -l` | Lists allowed `sudo` commands for the current user |
| `find / -perm -4000 -type f 2>/dev/null` | Locates SUID-enabled binaries across the filesystem |
| `cat /etc/crontab` | Inspects system-wide scheduled cron jobs |
| `chmod 600 <file>` | Restricts file read/write access strictly to the owner |

---

### What I Learned
1. Understood the Principle of Least Privilege in Linux administration.
2. Learned how `sudo -l` reveals misconfigured root command allowances.
3. Understood how SUID binaries execute with the file owner's permissions rather than the caller's permissions.
4. Learned how world-writable cron scripts or overly permissive `/etc/passwd` files create privilege escalation paths.

---

### Conclusion
On Day 27, I studied Linux privilege escalation concepts and system auditing commands. Understanding how attackers look for SUID binaries, weak permissions, and misconfigured `sudo` rules provides a clear checklist for hardening Linux servers.

> **Note:** All privilege escalation tasks were executed strictly within an authorized TryHackMe training lab.
