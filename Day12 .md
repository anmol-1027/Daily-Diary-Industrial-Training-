# Day 12 – Network Scanning and Port Enumeration Using Nmap

**Date:** 07 July 2026

## Objective
To learn network scanning, identify open ports, detect services and understand different Nmap scanning techniques using the Metasploitable machine.

## Tasks Performed

### 1. Identifying the Target Machine
- Used the IP address `192.168.1.18` as the Metasploitable machine.
- Practised identifying and scanning the target machine from Kali Linux.

### 2. Checking Network Connectivity
```bash
ping 192.168.1.18
```
- Used the ping command to check connectivity between Kali Linux and Metasploitable.
- It sends ICMP packets to check whether the target machine is reachable.

### 3. Basic Nmap Scanning
```bash
nmap 192.168.1.18
```
- Scanned the target machine to identify open ports and available services.

### 4. Specific Port Scanning
```bash
nmap -p 21 192.168.1.18
```
- Used `-p` to scan a specific port.
- Checked whether port 21 (FTP) was open.

### 5. Service Version Detection
```bash
nmap -sV 192.168.1.18
```
- Used `-sV` to identify the versions of services running on open ports.

### 6. Default Script Scanning
```bash
nmap -sC 192.168.1.18
```
- Used `-sC` to execute Nmap's default scripts.
- Collected additional information about the target's services.

### 7. Operating System Detection
```bash
nmap -O 192.168.1.18
```
- Used `-O` to identify the operating system of the target machine.

### 8. FTP Connection
```bash
ftp 192.168.1.18
```
- Practised connecting to the FTP service.
- Used `anonymous` as the username to understand anonymous FTP login.

### 9. Different Nmap Scanning Techniques

**TCP Connect Scan**
```bash
nmap -sT 192.168.1.18
```
Used to perform a TCP connect scan.

**UDP Scan**
```bash
nmap -sU 192.168.1.18
```
Used to identify open UDP ports.

**RPC Scan**
```bash
nmap -sR 192.168.1.18
```
Used to check RPC services.

### 10. Nmap Timing Templates
```bash
nmap -T0 192.168.1.18
```
Learned about Nmap timing templates from `-T0` to `-T5`.

- `-T0` – Paranoid (slowest)
- `-T1` – Sneaky
- `-T2` – Polite
- `-T3` – Normal (default)
- `-T4` – Aggressive
- `-T5` – Insane (fastest)

## Learning Outcomes

1. Learned how to check network connectivity using ping.
2. Understood the basics of Nmap network scanning.
3. Learned how to identify open ports and running services.
4. Understood service version and operating system detection.
5. Practised connecting to an FTP service.
6. Learned different TCP and UDP scanning techniques.
7. Understood Nmap timing templates and their importance.

## Conclusion

Today, I learned different network scanning techniques using Nmap in Kali Linux. I practised identifying open ports, detecting service versions, checking operating systems and understanding FTP connections using the Metasploitable lab machine.
