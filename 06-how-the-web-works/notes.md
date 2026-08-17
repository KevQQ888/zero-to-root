# Module 06 — How the Web Works

## Overview

Breaks down the client-server model behind the modern web — DNS resolution, HTTP/HTTPS request-response cycles, and how browsers render responses — as groundwork for web-focused security topics.

## Key concepts

- **Client-server architecture** — request/response model between browser and server
- **DNS resolution** — how a domain name resolves to an IP address (recursive resolver → root → TLD → authoritative server)
- **HTTP/HTTPS** — request methods (GET, POST, PUT, DELETE), status codes, headers, and the role of TLS in HTTPS
- **Cookies & sessions** — how state is maintained across a stateless protocol
- **URLs & web structure** — anatomy of a URL, query parameters, and routing basics

## Hands-on labs

| Lab | Focus | Environment |
|-----|-------|-------------|
| DNS in detail | Domain resolution process, record types (A, MX, CNAME, TXT) | Linux VM |
| HTTP in detail | Inspecting requests/responses, headers, status codes | Linux VM + browser dev tools |
| How Websites Work | Client-server request flow end to end | Linux VM |

Methodology notes:
- Used browser developer tools and command-line utilities to inspect raw HTTP requests/responses
- Queried DNS records manually to trace domain resolution
- Reviewed cookie/session behavior to understand how web apps track authenticated state

## Tools & commands

```bash
curl -I https://example.com        # inspect response headers
dig example.com                     # DNS lookup
nslookup example.com                # alternative DNS lookup
curl -v https://example.com         # verbose request/response trace
```

## Takeaways

Understanding the request/response cycle and DNS resolution process directly enables interpreting later web-based attack techniques (e.g., how a malicious request differs from a legitimate one). This module also reinforced why HTTPS/TLS matters — seeing plaintext HTTP traffic reinforced the confidentiality risk in a very concrete way.
