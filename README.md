# pfSense + Kali Linux + Ubuntu – Network Security Lab

## Project Overview

This project demonstrates a practical network security lab built using VMware Workstation. It integrates pfSense as a firewall, Kali Linux as a security testing machinenand Ubuntu Linux for network monitoring and packet analysis.

The objective was to understand firewall configuration, network communication, NAT, traffic monitoring and basic network security concepts through hands-on implementation.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Firewall | pfSense |
| Security Testing OS | Kali Linux |
| Monitoring OS | Ubuntu Linux |
| Packet Analysis Tool | Wireshark |
| Host OS | Windows 11 |

## Lab Architecture

The lab consists of three virtual machines:

- **pfSense:** Acts as the firewall and manages network traffic.
- **Kali Linux:** Used for connectivity testing and security-related exercises.
- **Ubuntu Linux:** Used for network traffic monitoring and packet analysis using Wireshark.

## Implementation

### 1. pfSense Firewall Configuration
- Installed pfSense in VMware Workstation.
- Configured network interfaces.
- Changed the default administrator password.
- Configured firewall rules.
- Worked with NAT configuration.
- Reviewed firewall logs and connection states.

### 2. Kali Linux Configuration
- Installed Kali Linux in VMware Workstation.
- Configured and verified the IP address.
- Tested connectivity with pfSense.
- Performed network connectivity checks.

### 3. Ubuntu and Wireshark
- Installed Ubuntu Linux.
- Installed and launched Wireshark.
- Captured network packets.
- Observed network traffic for analysis.

## Testing and Validation

- Verified connectivity between virtual machines.
- Successfully tested NAT connectivity.
- Observed successful ICMP ping replies.
- Captured network packets using Wireshark.
- Reviewed firewall logs and connection states.

## Tools and Technologies

- VMware Workstation
- pfSense Firewall
- Kali Linux
- Ubuntu Linux
- Wireshark
- Networking: TCP/IP, ICMP, NAT, Firewall Rules

## Key Learnings

- Understanding firewall architecture and configuration.
- Practical experience with NAT.
- Understanding virtual network communication.
- Basic packet capture and traffic analysis.
- Troubleshooting connectivity issues.
- Understanding firewall logs and connection states.

## Project Screenshots

### 1. pfSense Firewall Dashboard

![pfSense Dashboard](screenshots/Pfsense.png)

### 2. pfSense Firewall Rules

![pfSense Firewall Rules](screenshots/Pfsense_Firewall_Rules.png)

### 3. Kali Linux IP Configuration

![Kali Linux IP Configuration](screenshots/Kali_ip.png)

### 4. Ubuntu Wireshark Packet Capture

![Ubuntu Wireshark](screenshots/Ubuntu%20Wireshark.png)

![Ubuntu Wireshark - Additional Capture](screenshots/Ubuntu%20Wireshark%2001.png)


## Project Status

Completed – Basic lab deployment, firewall configuration, connectivity testing and packet analysis.

## Author

Akshay Revankar

