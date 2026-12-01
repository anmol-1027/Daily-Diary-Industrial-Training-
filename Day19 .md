# Cybersecurity Training – Day 19

**Date:** 17/07/2026  
**Topic:** TryHackMe Practical Labs – Network and Service Enumeration

## Objective
To continue hands-on cybersecurity practice on TryHackMe and learn how to identify network services, discover shared resources, and examine running services using Kali Linux.

## Tasks Performed

### Task 7 – Service Enumeration
In this task, we learned how to identify services running on open ports of a target machine.

**Commands used:**
```bash
nmap -sV <target-ip>
```
- `nmap` – Scans the target machine.
- `-sV` – Detects the versions of running services.
- `<target-ip>` – IP address provided by the lab.

### Task 8 – SMB Enumeration
In this task, we learned about SMB (Server Message Block), which is used for sharing files and resources over a network. We practised checking available SMB shares.

**Commands used:**
```bash
nmap -p 139,445 <target-ip>
```
```bash
smbclient -L //<target-ip>/ -N
```
- Ports 139 and 445 are commonly used by SMB.
- `smbclient` helps to list available shared folders.
- `-L` lists available shares.
- `-N` attempts access without a password.

### Task 9 – FTP Service Enumeration
In this task, we studied FTP (File Transfer Protocol), which is used to transfer files between computers. We learned how to check whether the FTP service is running.

**Commands used:**
```bash
nmap -p 21 -sV <target-ip>
```
```bash
ftp <target-ip>
```
Inside the FTP session, we practised basic commands:
```bash
ls
pwd
help
bye
```
- `ls` – Lists available files.
- `pwd` – Displays the current directory.
- `help` – Shows available FTP commands.
- `bye` – Exits the FTP session.

## What I Learned
1. Learned how to identify running services and their versions using Nmap.
2. Understood the basic working of SMB and FTP protocols.
3. Practised checking open ports on a target machine.
4. Learned how to identify shared resources using SMB tools.
5. Understood basic FTP commands and their uses.
6. Improved my practical knowledge of network enumeration using Kali Linux.

## Conclusion
On Day 19, I continued my practical cybersecurity training by performing three TryHackMe lab exercises. I learned about service detection, SMB enumeration, and FTP enumeration. These activities helped me understand how network services and shared resources can be identified during authorized security testing.
