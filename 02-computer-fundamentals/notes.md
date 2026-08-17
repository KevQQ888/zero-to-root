# Module 02 — Computer Fundamentals

## Overview

Covers the underlying hardware and logical building blocks of computers that every security concept downstream depends on — CPU, memory, storage, and file systems.

## Key concepts

- **Core hardware components** — CPU, RAM, storage (HDD/SSD), motherboard, and how they interact during execution
- **Binary & data representation** — how data is stored and processed at the bit/byte level
- **File systems** — how operating systems organize and index data (NTFS, ext4, FAT32 overview)
- **Processes & memory management** — how the OS allocates resources to running programs
- **Boot process** — BIOS/UEFI → bootloader → OS handoff, relevant to later boot-sector/malware topics

## Hands-on labs

| Lab | Focus | Environment |
|-----|-------|-------------|
| Intro to LAN | Local hardware/network interaction basics | Linux VM |
| File systems exercises | Navigating and inspecting file system structure | Linux VM |

Methodology notes:
- Explored file system hierarchy on a Linux VM and compared it conceptually to Windows' drive-letter structure
- Practiced identifying file types and permissions from the command line

## Tools & commands

```bash
lsblk                   # list block devices/storage
df -h                    # disk usage/free space
file <filename>          # identify file type
ls -l                     # view file permissions
```

## Takeaways

Understanding how data is physically and logically stored is foundational to almost every later topic — from spotting anomalies in a compromised file system to understanding why certain attacks (e.g., boot sector infections) target specific layers of the system. This module reinforced the "stack" mental model: hardware → OS → file system → processes.
