# Cybersecurity Training – Day 23

## Topic: Web Application Reconnaissance and Directory Enumeration

### Objective
To learn how to inspect web servers running on HTTP/HTTPS ports (`80` and `443`) and discover hidden directories, files, and server technologies using Kali Linux web enumeration tools.

---

### Tasks Performed

#### Task 1 – Identifying Web Server Technologies with WhatWeb & cURL
After discovering open web ports via Nmap, we fingerprinted the web server software, frameworks, and HTTP response headers.

**Commands:**
```bash
whatweb http://<target-ip>
curl -I http://<target-ip>
```

**Purpose:**
* `whatweb` – Identifies CMS platforms, web servers (Apache/Nginx), and backend technologies.
* `curl -I` – Fetches only the HTTP response headers from the target URL.

#### Task 2 – Directory and File Brute-Forcing with Gobuster
We used `gobuster` to uncover hidden administrative panels, backup files, and unlinked directories on the target web application.

**Command:**
```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt -x php,html,txt
```

**Purpose:**
* `dir` – Uses directory/file enumeration mode.
* `-u` – Specifies the target base URL.
* `-w` – Specifies the wordlist path.
* `-x` – Appends specific file extensions (`php`, `html`, `txt`) to each word in the list.

#### Task 3 – Web Server Vulnerability Scanning with Nikto
We ran `nikto` to check the target web server for outdated software versions, default files, and common misconfigurations.

**Command:**
```bash
nikto -h http://<target-ip>
```

**Purpose:**
* `-h` – Specifies the target host or URL.

#### Task 4 – Inspecting `robots.txt` and Page Source
We checked standard web files manually using `curl` to look for disallowed paths or developer comments.

**Command:**
```bash
curl http://<target-ip>/robots.txt
```

**Purpose:**
* Checks whether sensitive admin or backup routes are listed in `robots.txt`.

---

### Important Commands Practised

| Command | Purpose |
| :--- | :--- |
| `whatweb <url>` | Fingerprints web technologies and server headers |
| `curl -I <url>` | Retrieves HTTP response headers from a web server |
| `gobuster dir -u <url> -w <wordlist> -x php,html,txt` | Enumerates hidden directories and files |
| `nikto -h <url>` | Scans web servers for known misconfigurations |
| `curl <url>/robots.txt` | Fetches the `robots.txt` file to inspect disallowed paths |

---

### What I Learned
1. Learned how web enumeration extends basic port scanning when ports `80` or `443` are open.
2. Understood how HTTP status codes (`200 OK`, `301 Redirect`, `403 Forbidden`, `404 Not Found`) guide directory discovery.
3. Practised discovering hidden paths and file extensions using **Gobuster**.
4. Learned how **Nikto** automates checks for outdated server configurations and insecure headers.

---

### Conclusion
On Day 23, I focused on web application reconnaissance in Kali Linux. Using WhatWeb, Gobuster, and Nikto, I learned how security testers map out a web server's attack surface before conducting deeper vulnerability assessments.

> **Note:** All web reconnaissance activities were performed strictly against authorized training lab targets.
