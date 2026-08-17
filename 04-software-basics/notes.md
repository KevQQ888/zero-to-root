# Module 04 — Software Basics

## Overview

Covers how software is built, distributed, and executed — including compiled vs. interpreted languages, package managers, and licensing — providing context for later modules on vulnerabilities and exploitation.

## Key concepts

- **Compiled vs. interpreted software** — how source code becomes an executable, and the security implications of each approach
- **Package/dependency management** — how software pulls in third-party libraries (and the associated supply-chain risk)
- **Software licensing** — open source vs. proprietary, and why license choice matters for security disclosure
- **Installation & execution flow** — how an OS loads and runs a program (linking, dependencies, permissions)

## Hands-on labs

| Lab | Focus | Environment |
|-----|-------|-------------|
| Software Installation | Installing/managing software safely on Linux | Linux VM |
| Package Management | Using package managers (apt) to install and audit software | Linux VM |

Methodology notes:
- Practiced installing and removing packages using a Linux package manager
- Reviewed installed packages and dependencies to understand what a piece of software actually pulls into a system

## Tools & commands

```bash
apt list --installed
apt-cache show <package>
apt install <package>
apt remove <package>
dpkg -l
```

## Takeaways

Software isn't a black box — every install brings a dependency tree that expands the attack surface of a system. This module connected directly to security fundamentals like supply-chain risk and the importance of verifying software sources before installation.
