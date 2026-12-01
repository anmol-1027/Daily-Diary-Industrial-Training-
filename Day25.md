# Cybersecurity Training – Day 25

## Topic: Network Traffic Analysis and Packet Sniffing (Wireshark & tcpdump)

### Objective
To understand how data travels across a network in packets and learn how to capture, filter, and analyze network protocols using **Wireshark** and **tcpdump** in Kali Linux.

---

### Tasks Performed

#### Task 1 – Command-Line Packet Capture with tcpdump
We practised capturing live packets directly from the terminal and saving them to a `.pcap` file for later inspection.

**Commands:**
```bash
sudo tcpdump -i eth0 -c 20
sudo tcpdump -i eth0 port 80 -w capture.pcap
```

**Purpose:**
* `-i eth0` – Listens on the `eth0` network interface.
* `-c 20` – Stops automatically after capturing 20 packets.
* `-w capture.pcap` – Saves captured packets into a standard PCAP file.

#### Task 2 – Analyzing Traffic in Wireshark
We opened `capture.pcap` in **Wireshark** and applied display filters to isolate specific protocols and conversations.

**Display Filters Practised:**
```text
http
dns
tcp.port == 21
ip.addr == <target-ip>
```

**Purpose:**
* `http` – Displays only HTTP traffic.
* `dns` – Filters Domain Name System queries and responses.
* `tcp.port == 21` – Isolates FTP traffic.
* `ip.addr == <target-ip>` – Shows all traffic to or from a specific IP address.

#### Task 3 – Following TCP Streams & Inspecting Plaintext Protocols
We simulated an unencrypted HTTP and FTP login inside our lab network and used Wireshark's **Follow > TCP Stream** feature to observe why cleartext protocols pose security risks.

#### Task 4 – Inspecting the TCP Three-Way Handshake
We filtered for TCP control flags (`SYN`, `SYN-ACK`, `ACK`) to observe how network connections are established and terminated between a client and server.

**Display Filter:**
```text
tcp.flags.syn == 1
```

---

### Important Commands & Filters Practised

| Command / Filter | Purpose |
| :--- | :--- |
| `sudo tcpdump -i eth0 -c 20` | Captures 20 live network packets on interface `eth0` |
| `sudo tcpdump -w capture.pcap` | Writes captured network traffic to a `.pcap` file |
| `http.request.method == "POST"` | Wireshark filter for HTTP POST form submissions |
| `tcp.flags.syn == 1` | Wireshark filter to observe TCP SYN connection requests |
| `ip.addr == <target-ip>` | Isolates packets sent to or from a specific IP address |

---

### What I Learned
1. Understood the structure of network packets across Ethernet, IP, TCP/UDP, and Application layers.
2. Learned how to capture packets efficiently from the CLI using **tcpdump**.
3. Practised using **Wireshark** display filters to isolate relevant traffic from noisy captures.
4. Observed firsthand why plaintext protocols (HTTP, FTP, Telnet) expose credentials on the wire compared to encrypted alternatives (HTTPS, SFTP, SSH).

---

### Conclusion
On Day 25, I learned how to inspect network traffic at the packet level using tcpdump and Wireshark. Analyzing PCAP files strengthened my understanding of network protocols, TCP three-way handshakes, and the necessity of end-to-end encryption.

> **Note:** All packet captures were performed strictly within an isolated lab network.
