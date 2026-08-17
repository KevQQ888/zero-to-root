# Module 07 — Attacking and Defending

## Overview

Applies the foundations from previous modules (networking, OS, web) into practical offensive and defensive exercises — reconnaissance, exploitation of intentionally vulnerable machines, and defensive log/alert triage — all within TryHackMe's sandboxed environments.

## Key concepts

- **Reconnaissance** — active vs. passive information gathering against a target
- **Enumeration** — identifying open ports, running services, and versions to determine attack surface
- **Exploitation basics** — using known vulnerabilities against an intentionally vulnerable machine
- **Privilege escalation (conceptual)** — moving from limited to elevated access on a compromised host
- **Defensive monitoring** — log review, alert triage, and identifying indicators of compromise (IOCs)
- **Incident response basics** — the general workflow of detecting, containing, and analyzing an incident

## Hands-on labs

| Lab | Focus | Environment |
|-----|-------|-------------|
| Nmap | Port scanning and service enumeration | Linux VM |
| Metasploit: Introduction | Framework structure and basic usage against a lab target | Linux VM |
| Vulnerabilities 101 | Understanding vulnerability classes and CVE structure | Linux VM |
| Intro to SOC | Log triage and alert investigation workflow | Linux VM (SIEM-style interface) |
| Windows Event Logs | Reviewing event logs for signs of malicious activity | Windows VM |

Methodology notes:
- Ran `nmap` scans against lab targets to enumerate open ports and identify running services/versions
- Used `Metasploit` in a controlled lab environment to understand the exploit → payload → session workflow conceptually
- Reviewed Windows Event Viewer logs to identify anomalous login attempts and process execution, applying the "detect → investigate → respond" mental model from a blue-team perspective

## Tools & commands

```bash
nmap -sC -sV -oN scan.txt <target>     # default scripts + version detection
nmap -p- <target>                       # full port range scan
msfconsole                              # launch Metasploit Framework
searchsploit <service/version>          # search for known exploits (Exploit-DB)
```

```powershell
# Windows log review
Get-WinEvent -LogName Security -MaxEvents 50
Get-EventLog -LogName System -Newest 50
```

## Takeaways

This module tied together everything from the prior modules into practical, applied scenarios. On the offensive side, the recon → enumerate → exploit workflow reinforced how attackers think about attack surface. On the defensive side, log triage highlighted how much of security work is about pattern recognition and context — not just tooling. Working both sides reinforced why understanding offense meaningfully improves defense, and vice versa.
