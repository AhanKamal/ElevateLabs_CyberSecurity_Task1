# Elevate Labs Cyber Security Internship - Task 1

## Task
Scan Your Local Network for Open Ports

## Objective
To discover open ports on devices connected to the local network and understand network exposure.

## Tools Used
- Nmap
- Windows PowerShell
- GitHub

## Network Information
- IPv4 Address: 192.168.1.12
- Network Range: 192.168.1.0/24

## Commands Used

### TCP SYN Scan
nmap -sS 192.168.1.0/24

### Service Version Detection
nmap -sV 192.168.1.12

## Open Ports Found

### Router (192.168.1.1)
- 443/tcp (HTTPS)

### Local Machine (192.168.1.12)
- 135/tcp (MSRPC)
- 139/tcp (NetBIOS)
- 445/tcp (Microsoft-DS)
- 5357/tcp (HTTP API)

## Potential Security Risks
- Port 443: Router management interface could be targeted if weak passwords are used.
- Port 135: RPC services may expose system information.
- Port 139: File-sharing information could be exposed.
- Port 445: Common target for malware and ransomware attacks.
- Port 5357: May reveal information about devices on the network.

## Conclusion
This task helped me learn network reconnaissance, port scanning, service identification, and basic network security concepts using Nmap.
