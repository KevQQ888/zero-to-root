# Module 03 — Operating System Basics

## Overview

Hands-on introduction to navigating and operating both Windows and Linux systems from the command line — an essential skill set for nearly every subsequent security task.

## Key concepts

- **Linux fundamentals** — filesystem hierarchy standard (FHS), permissions model (rwx, chmod, chown), package management basics
- **Windows fundamentals** — file system structure, Windows CLI (Command Prompt / PowerShell), user account control
- **Shell navigation** — moving through directories, managing files, piping/redirecting output
- **User & permission management** — differences between standard and elevated (root/admin) privileges

## Hands-on labs

| Lab | Focus | Environment |
|-----|-------|-------------|
| Linux Fundamentals Part 1 | Navigation, file manipulation | Linux VM |
| Linux Fundamentals Part 2 | Permissions, users, processes | Linux VM |
| Linux Fundamentals Part 3 | Package management, text processing | Linux VM |
| Windows Fundamentals 1 | GUI/CLI navigation, system settings | Windows VM |
| Windows Fundamentals 2 | User accounts, Control Panel, services | Windows VM |
| Windows Fundamentals 3 | System internals, registry overview | Windows VM |

Methodology notes:
- Practiced core Linux CLI navigation and file manipulation (create, move, copy, delete, search)
- Worked through permission management scenarios (changing ownership and access levels)
- Explored Windows system settings and administrative tools via both GUI and CLI (PowerShell)

## Tools & commands

```bash
# Linux
cd / ls / mkdir / rm -r
chmod 755 file.sh
chown user:group file.sh
grep -r "pattern" .
ps aux
```

```powershell
# Windows PowerShell
Get-Process
Get-Service
whoami /priv
Get-ChildItem -Recurse
```

## Takeaways

Comfort in both Linux and Windows command-line environments is non-negotiable for security work — most tooling, log analysis, and incident response happens outside the GUI. This module built the muscle memory for navigating either OS quickly, which directly supported later modules on networking and attack/defense.
