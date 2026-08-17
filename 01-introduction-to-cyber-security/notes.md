# Module 01 — Introduction to Cyber Security

## Overview

Foundational module covering what cyber security is, why it matters, and the core principles that underpin the field. Serves as the entry point into the broader Cyber Security 101 path.

## Key concepts

- **CIA Triad** — Confidentiality, Integrity, Availability as the three pillars of information security
- **Threat, vulnerability, and risk** — distinguishing between the actor/event, the weakness, and the potential impact
- **Security domains** — offensive security (red team), defensive security (blue team), and their complementary roles
- **Common attack types** — phishing, malware, social engineering (conceptual overview, no exploitation)
- **Career pathways** — overview of roles within cyber security (SOC analyst, pentester, security engineer, etc.)

## Hands-on labs

| Lab | Focus | Environment |
|-----|-------|-------------|
| Intro to Cyber Security | Navigating TryHackMe, basic terminal use | Linux VM (browser-based) |
| Intro to Offensive Security | Exploring a target machine from an attacker's perspective, conceptual walkthrough | Linux VM |
| Intro to Defensive Security | Log/alert triage fundamentals, SOC workflow overview | Linux VM |

Methodology notes:
- Practiced connecting to a TryHackMe-provided VM via the in-browser terminal and OpenVPN
- Explored the difference in mindset/workflow between offensive tasks (identify and exploit weaknesses) and defensive tasks (detect and respond to activity)

## Tools & commands

```bash
ping <target>          # connectivity check
whoami                 # confirm current user context
ls / cd / cat           # basic Linux navigation
```

## Takeaways

This module set the conceptual foundation for the rest of the path — understanding *why* security matters (protecting confidentiality, integrity, and availability of systems/data) before diving into *how* attacks and defenses work technically. It also clarified that offensive and defensive security are two sides of the same discipline, not separate fields.
