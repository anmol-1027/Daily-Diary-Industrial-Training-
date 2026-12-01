# Day 14 – DHCP Protocol and Introduction to TryHackMe Labs

**Date:** 09 July 2026

## Objective

To understand the DHCP protocol, learn basic network concepts and gain practical experience with cybersecurity labs using the TryHackMe platform.

## Topics Covered

### 1. DHCP Protocol

- Learned about DHCP (Dynamic Host Configuration Protocol).
- DHCP automatically assigns IP addresses to devices connected to a network.
- It also provides subnet mask, default gateway and DNS server information.

**Four Steps of DHCP (DORA Process):**

1. **Discover:** The client searches for a DHCP server.
2. **Offer:** The server offers an available IP address.
3. **Request:** The client requests the offered IP address.
4. **Acknowledge:** The server confirms the IP address assignment.

### 2. Introduction to TryHackMe

- Introduced to TryHackMe, an online platform for learning and practising cybersecurity.
- Created an account and learned how to log in to the website.
- Explored different cybersecurity rooms and practical tasks.
- Learned how to start hands-on cybersecurity labs.

### 3. TryHackMe VPN Configuration

Learned the basic steps to connect to TryHackMe labs:

1. Log in to the TryHackMe website.
2. Open the VM or VPN section.
3. Download the VPN configuration file.
4. Use the downloaded configuration file with the VPN client in Kali Linux.
5. Establish a VPN connection to access the lab environment.
6. Start practising the assigned tasks.

### 4. Practical Tasks on TryHackMe

- Started practising hands-on tasks on TryHackMe.
- Successfully completed the first two tasks.
- Started working on Task 3 and learned how to identify the target machine's IP address.
- Copied the target IP address to perform network scanning.

### 5. Network Scanning Using Nmap

Learned how to identify open ports on a target machine using Nmap.

**Command:**
```bash
nmap <IP_ADDRESS>
```

- Replaced the IP address with the target machine's IP address.
- Scanned the target to identify open ports and available services.
- Understood the importance of port scanning in network reconnaissance.

### 6. Domain Name and Workgroup

Learned about two ways computers can be organised in a network:

- **Workgroup:** A group of computers that manage their own accounts and security independently.
- **Domain:** A network environment where computers and user accounts are centrally managed through a domain controller.

### 7. Hidden Shares in Windows

- Learned that the dollar sign (`$`) is used at the end of a Windows network share name to make it a hidden share.
- Hidden shares are generally not displayed during normal network browsing.
- Example: `C$`, `ADMIN$` and `IPC$`.
- Understood that hidden shares can still be accessed by users with the required permissions.

## Commands and Important Concepts

| Command / Concept | Purpose |
|---|---|
| `nmap <IP>` | Scans a target IP address for open ports. |
| DHCP | Automatically assigns network configuration. |
| DORA | Four steps of DHCP communication. |
| Workgroup | Organises computers in a peer-to-peer network. |
| Domain | Provides centralised network management. |
| `$` | Used to create hidden Windows network shares. |

## Learning Outcomes

1. Understood the working of the DHCP protocol.
2. Learned the four stages of DHCP (DORA).
3. Became familiar with the TryHackMe platform.
4. Learned how to download VPN configuration files.
5. Completed the first two practical tasks on TryHackMe.
6. Started Task 3 and learned to identify the target IP address.
7. Practised network scanning using Nmap.
8. Understood the difference between a domain and a workgroup.
9. Learned about hidden Windows network shares using `$`.

## Conclusion

Today, I learned about DHCP and its role in automatic IP address assignment. I also started practical cybersecurity training on TryHackMe, completed two tasks and began Task 3. I learned how to identify a target IP address, scan open ports using Nmap, understand domains and workgroups, and identify hidden Windows network shares.
