# Security Policy

## Supported Versions

| Version  | Supported          |
| -------- | ------------------ |
| Latest   | :white_check_mark: |
| < Latest | :x:                |

## Reporting a Vulnerability

Subnet Canvas is a client-side-only application that processes no server-side data. However, if you discover a security vulnerability (e.g., XSS via crafted URLs, dependency vulnerabilities, or issues in the Docker image), please report it responsibly.

### How to Report

1. **Do NOT open a public GitHub issue** for security vulnerabilities.
2. Instead, please email: **25368718+abunnyuk@users.noreply.github.com**
3. Include:
   - A description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

### What to Expect

- Acknowledgement within 48 hours
- An assessment of the vulnerability within 7 days
- A fix or mitigation as appropriate

### Scope

The following are in scope:

- Cross-site scripting (XSS) via URL parameters or import functionality
- Dependency vulnerabilities in npm packages
- Docker image security issues
- Information disclosure in shared URLs

The following are out of scope:

- Issues requiring physical access to the user's machine
- Social engineering attacks
- Issues in upstream dependencies already reported to their maintainers
