# Cybersecurity Training – Day 20

**Date:** 20/07/2026 
**Topic:** Wireless Network Security and Wi-Fi Password Security Testing

## Objective
To understand wireless network security and learn how cybersecurity professionals examine Wi-Fi networks using the Aircrack-ng toolset in an authorized lab environment.

## Tasks Performed

### Task 1 – Checking the Wireless Interface
We started by checking the wireless network adapter and its current configuration.

**Command:**
```bash
iwconfig
```
- Displays wireless interface information.
- Helps identify the wireless interface, such as `wlan0`.
- Shows the current wireless mode and connection details.

### Task 2 – Enabling Monitor Mode
We learned about monitor mode, which allows a compatible wireless adapter to listen to wireless network traffic.

**Command:**
```bash
sudo airmon-ng start wlan0
```
- `airmon-ng` is part of the Aircrack-ng toolset.
- `start` enables monitor mode.
- `wlan0` is the wireless interface.
- The interface may appear as `wlan0mon` after enabling monitor mode.

### Task 3 – Scanning Nearby Wireless Networks
We studied how wireless networks can be identified using the Airodump-ng utility.

**Command:**
```bash
sudo airodump-ng wlan0mon
```
This displays information about nearby wireless networks, including:
- BSSID – MAC address of the wireless access point/router.
- ESSID – Name of the Wi-Fi network.
- Channel – Wireless channel being used.
- Encryption – Security type used by the network.
- Station – MAC address of a client device communicating with a network.

### Task 4 – Understanding BSSID and Station
Our instructor explained two important terms:

- **BSSID:** The MAC address of a wireless access point.
- **Station:** The MAC address of a client device connected to or communicating with a wireless network.

We also learned that the channel number helps identify the wireless channel being used by an access point.

### Task 5 – Understanding Wireless Security Testing
We were introduced to how wireless security testing works. The instructor explained that wireless monitoring tools can be used in controlled lab environments to study network activity and identify weaknesses in Wi-Fi security.

We discussed:
- Wireless packet monitoring.
- Client and access point identification.
- Wi-Fi authentication and encryption.
- Deauthentication attacks and their impact on connected devices.
- The role of captured authentication data in password-security testing.

### Task 6 – Introduction to Aircrack-ng and Wordlists
We learned about Aircrack-ng, a wireless security auditing tool, and the concept of using wordlists to evaluate password strength in an authorized lab.

**Important correction:** The correct tool name is `aircrack-ng`, not `aircrack -ng`. Kali commonly provides the RockYou wordlist as `rockyou.txt.gz` under `/usr/share/wordlists/`; its availability and format can vary.

## Important Commands Learned

| Command | Purpose |
|---|---|
| `iwconfig` | Displays wireless interface information |
| `sudo airmon-ng start wlan0` | Enables monitor mode |
| `sudo airodump-ng wlan0mon` | Displays nearby wireless networks |
| `sudo airmon-ng stop wlan0mon` | Disables monitor mode and restores normal interface mode |

## What I Learned
1. Learned the basics of wireless network security.
2. Understood the difference between managed mode and monitor mode.
3. Learned how to identify wireless interfaces in Kali Linux.
4. Understood BSSID, ESSID, Station, and wireless channels.
5. Learned about the Aircrack-ng toolset and its purpose.
6. Understood the concept of Wi-Fi password security testing.
7. Learned why strong Wi-Fi passwords and secure encryption are important.

## Conclusion
On Day 20, I studied wireless network security using Kali Linux. Our instructor introduced us to wireless interfaces, monitor mode, nearby network identification, BSSID, Station, and the Aircrack-ng toolset. This practical session helped me understand how wireless security testing is performed in an authorized lab environment.
