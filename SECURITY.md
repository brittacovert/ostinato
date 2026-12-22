# Security Policy

## Reporting a vulnerability

Please do not open a public issue for a vulnerability that could expose task
data or execute untrusted code. Use GitHub's private vulnerability reporting
feature when enabled, or contact the maintainer privately through the address
listed on the repository profile.

Include affected browsers, reproduction steps, impact, and any suggested fix.
Do not include real task data.

## Scope

Ostinato is a client-only application. Its main security boundaries are browser
storage, imported task content, service-worker caching, and deployment origin.
There is currently no server API or authentication system.
