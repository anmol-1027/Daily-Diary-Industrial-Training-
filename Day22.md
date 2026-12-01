# Cybersecurity Training – Day 22

## Topic: Password Hashing and Offline Password Auditing (John the Ripper & Hashcat)

### Objective
To understand how cryptographic hash functions secure stored passwords and learn how cybersecurity professionals audit weak password hashes using **John the Ripper** and **Hashcat** in an authorized Kali Linux lab environment.

---

### Tasks Performed

#### Task 1 – Generating Cryptographic Hashes with Linux Utilities
We explored how plain-text passwords are converted into fixed-length cryptographic hashes (`MD5` and `SHA-256`) before being stored in databases.

**Commands:**
```bash
echo -n "Admin@123" | md5sum
echo -n "Admin@123" | sha256sum
```

**Purpose:**
* `echo -n` – Outputs the string without adding a trailing newline character (which would alter the hash).
* `md5sum` / `sha256sum` – Computes the respective cryptographic hash value.

#### Task 2 – Preparing the RockYou Wordlist
We extracted the standard wordlist available in Kali Linux for authorized dictionary-based password auditing.

**Commands:**
```bash
cd /usr/share/wordlists
sudo gunzip rockyou.txt.gz
ls -lh rockyou.txt
```

**Purpose:**
* `gunzip` – Decompresses `.gz` archive files.
* `ls -lh` – Lists file details with human-readable file sizes.

#### Task 3 – Auditing Sample Hashes with John the Ripper
We created a sample file containing a test MD5 hash and used `john` to test its resistance against a dictionary attack.

**Commands:**
```bash
echo -n "welcome123" | md5sum | awk '{print $1}' > sample_hash.txt
john --format=Raw-MD5 --wordlist=/usr/share/wordlists/rockyou.txt sample_hash.txt
john --show --format=Raw-MD5 sample_hash.txt
```

**Purpose:**
* `--format=Raw-MD5` – Specifies the hash algorithm type.
* `--wordlist` – Points to the dictionary file used for comparison.
* `--show` – Displays previously cracked hashes stored in `john.pot`.

#### Task 4 – Introduction to Hashcat
We examined `hashcat` syntax and hash-mode identification to understand high-speed password recovery auditing.

**Command:**
```bash
hashcat -m 0 -a 0 sample_hash.txt /usr/share/wordlists/rockyou.txt
```

**Purpose:**
* `-m 0` – Specifies hash mode `0` (MD5).
* `-a 0` – Specifies attack mode `0` (Straight / Dictionary attack).

---

### Important Commands Practised

| Command | Purpose |
| :--- | :--- |
| `md5sum` / `sha256sum` | Generates MD5 or SHA-256 cryptographic hashes |
| `sudo gunzip rockyou.txt.gz` | Extracts the RockYou wordlist in Kali Linux |
| `john --format=Raw-MD5 --wordlist=<path> <file>` | Runs a dictionary audit on password hashes |
| `john --show --format=Raw-MD5 <file>` | Displays recovered passwords from John's pot file |
| `hashcat -m 0 -a 0 <file> <wordlist>` | Performs password hash auditing using Hashcat |

---

### What I Learned
1. Understood the difference between encryption (reversible) and hashing (one-way).
2. Learned why fast hashing algorithms like MD5 and SHA-1 are insecure for password storage without salting.
3. Practised generating cryptographic hashes directly via the Kali Linux terminal.
4. Learned how to use **John the Ripper** and **Hashcat** to test password resilience against dictionary lists.
5. Reinforced why strong, random passwords (built on Day 21) resist wordlist-based cracking.

---

### Conclusion
On Day 22, I bridged Python password generation with cryptographic hashing and offline password auditing. Practising with John the Ripper and Hashcat in a controlled environment demonstrated how easily weak or common passwords can be recovered if leaked.

> **Note:** All password auditing exercises were conducted strictly on self-generated sample hashes inside an authorized lab environment.
