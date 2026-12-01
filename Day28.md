# Cybersecurity Training – Day 28

## Topic: Linux Firewall Configuration, Log Analysis, and System Hardening

### Objective
To shift from offensive testing to defensive security by configuring host-based firewalls (`UFW`), analyzing authentication logs for suspicious activity, and applying essential Linux hardening controls.

---

### Tasks Performed

#### Task 1 – Configuring Uncomplicated Firewall (UFW)
We configured host-level network filtering on Linux to block unnecessary incoming traffic while allowing only essential services.

**Commands:**
```bash
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
```

**Purpose:**
* `default deny incoming` – Blocks all unsolicited inbound connections by default.
* `allow 22/tcp` – Explicitly permits SSH traffic on port `22`.
* `ufw enable` – Activates the firewall ruleset.

#### Task 2 – Analyzing Authentication Logs for Brute-Force Attempts
We inspected Linux system authentication logs to detect failed SSH login attempts and identify suspicious source IP addresses.

**Commands:**
```bash
sudo grep "Failed password" /var/log/auth.log | head -n 15
sudo grep "Accepted password" /var/log/auth.log
last -n 10
```

**Purpose:**
* `grep "Failed password"` – Filters failed authentication events from `auth.log`.
* `last -n 10` – Displays the 10 most recent successful user logins.

#### Task 3 – Auditing Active Network Listeners
We checked which services and ports were actively listening on the system to identify and shut down unnecessary network exposure.

**Command:**
```bash
ss -tulnp
```

**Purpose:**
* `-t` (TCP), `-u` (UDP), `-l` (listening), `-n` (numeric ports), `-p` (process names).

#### Task 4 – Basic SSH and System Hardening Checklist
We reviewed `/etc/ssh/sshd_config` to apply defensive best practices that mitigate the attacks studied earlier in the training:
* Disabled direct root login (`PermitRootLogin no`).
* Enforced SSH key-based authentication over passwords (`PasswordAuthentication no`).
* Verified system updates and removed unused packages (`sudo apt update && sudo apt upgrade`).

---

### Important Commands Practised

| Command | Purpose |
| :--- | :--- |
| `sudo ufw status verbose` | Displays active firewall rules and default policies |
| `sudo ufw default deny incoming` | Sets default inbound firewall policy to deny |
| `sudo ufw allow <port>/tcp` | Opens a specific TCP port through the firewall |
| `grep "Failed password" /var/log/auth.log` | Searches authentication logs for failed login attempts |
| `ss -tulnp` | Lists active listening ports and their associated processes |

---

### What I Learned
1. Learned how host-based firewalls enforce defense-in-depth by closing unnecessary ports discovered during Nmap scans.
2. Practised reading `/var/log/auth.log` to detect brute-force patterns and unauthorized access attempts.
3. Understood how disabling root SSH login and enforcing SSH keys neutralizes password-spraying attacks.
4. Connected offensive concepts from Weeks 1–4 (scanning, enumeration, password attacks, exploitation) directly to defensive countermeasures.

---

### Conclusion
On Day 28, I focused on defensive Linux security, firewall management, and log monitoring. Learning how to detect attacks in system logs and harden services rounded out my practical industrial training across both offensive and defensive cybersecurity fundamentals.

> **Note:** All firewall and hardening configurations were practiced inside an isolated Kali/Ubuntu lab environment.
