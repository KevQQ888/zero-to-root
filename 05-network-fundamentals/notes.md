# Module 05 — Network Fundamentals

## Overview

Introduces networking theory and practical tooling — the OSI and TCP/IP models, addressing, and core protocols — that underpin nearly all offensive and defensive security work.

## Key concepts

- **OSI model** — all 7 layers, with emphasis on Layer 3 (Network), Layer 4 (Transport), and Layer 7 (Application) as the most security-relevant
- **TCP/IP model** — the practical 4-layer model used on the modern internet
- **IP addressing & subnetting** — IPv4 structure, subnet masks, CIDR notation
- **Core protocols** — TCP vs. UDP, ARP, DNS, DHCP at a conceptual level
- **Ports & services** — common port numbers and the services they map to (e.g., 22/SSH, 80/HTTP, 443/HTTPS)

## Hands-on labs

| Lab | Focus | Environment |
|-----|-------|-------------|
| Intro to LAN | Local network structure, device roles | Linux VM |
| OSI Model | Mapping protocols to layers | Conceptual + Linux VM |
| Networking Core Protocols | TCP/UDP/DNS/DHCP behavior | Linux VM |
| Networking Secure Protocols | Comparing insecure vs. encrypted protocol equivalents (Telnet vs. SSH, HTTP vs. HTTPS, FTP vs. SFTP) | Linux VM |

Methodology notes:
- Used packet capture and analysis to observe protocol behavior at the packet level
- Practiced subnetting calculations to determine network/host ranges from a given CIDR block
- Compared plaintext protocols to their encrypted equivalents to understand real-world exposure

## Tools & commands

```bash
ip a                     # view network interfaces
ping <target>              # basic reachability
traceroute <target>        # path to target
netstat -tulnp             # active ports/connections
nmap -sV <target>          # service/version detection
```

## Takeaways

Networking is the connective tissue of security — nearly every attack and defense technique in later modules depends on understanding how data actually moves between hosts. Subnetting and protocol-layer awareness in particular became the foundation for interpreting `nmap` scans and packet captures in later, more offensive-focused labs.
