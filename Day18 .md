# Day 18 – Cybersecurity Training Diary

**Date:** 16/07/2026  
**Topic:** TryHackMe – Network Scanning and Enumeration

## Tasks Performed

On Day 18, we continued our hands-on cybersecurity training using the TryHackMe platform. We performed Tasks 4, 5 and 6 and practised different Linux commands to explore the target system and understand network security.

### Task 4 – Network Scanning

- Started the assigned TryHackMe practical task.
- Copied the target machine's IP address.
- Used Nmap to scan the target and identify open ports.

**Command:**

```bash
nmap <target-ip>
```

**Purpose:** To identify open ports and discover which services may be running on the target machine.

### Task 5 – Service and Port Enumeration

- Continued analysing the target machine.
- Identified the services running on the open ports.
- Used Nmap service detection to collect additional information.

**Command:**

```bash
nmap -sV <target-ip>
```

**Purpose:** To identify the services and their versions running on open ports.

### Task 6 – Detailed Network Scanning

- Performed a more detailed scan of the target system.
- Checked additional port and service information.
- Observed the scan results and understood the importance of enumeration.

**Command:**

```bash
nmap -A <target-ip>
```

**Purpose:** To gather additional information about the target, including service details and other network information.

## Important Commands Practised

| Command | Purpose |
|---|---|
| `ip addr` | Displays network interfaces and IP addresses |
| `ping <target-ip>` | Checks network connectivity |
| `nmap <target-ip>` | Scans common ports |
| `nmap -sV <target-ip>` | Detects service versions |
| `nmap -A <target-ip>` | Performs advanced service and OS detection |
| `clear` | Clears the terminal screen |

## What I Learned

- How to use TryHackMe for practical cybersecurity training.
- How to scan a target IP address using Nmap.
- How to identify open ports.
- How to perform service and version detection.
- How to gather information about a target system.
- Importance of network scanning and enumeration in cybersecurity.

## Conclusion

Day 18 helped me improve my practical knowledge of network scanning and enumeration. I completed Tasks 4, 5 and 6 on TryHackMe and practised different Nmap commands to understand how cybersecurity professionals identify open ports and gather information about network services.

**Note:** All scanning activities were performed as part of authorised cybersecurity lab practice.
