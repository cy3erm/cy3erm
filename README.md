# Mayssare Amakhtari (cy3erm)

**Security researcher specializing in authorization and access control flaws in web applications and APIs.**

I find the bugs that sit between "the login works" and "the permissions are actually enforced": IDOR/BOLA, privilege escalation, broken multi-tenant isolation, and authentication logic errors. I report them responsibly and work with maintainers through fix and disclosure.

HackerOne impact score in the 97th percentile.
## Published CVEs and advisories

| Project | Vulnerability | Reference |
|---|---|---|
| Gitea | SSRF via push mirrors | CVE-2026-89430 |
| authentik | Privilege escalation | CVE-2026-94609 |
| Mautic | SQL injection (co-credited) | CVE-2026-11519 |
| Frigate | BOLA, SSRF, denial of service | 3 advisories |
| Kestra | Stored XSS | GHSA-8468-cj9j-hg26 |
| NocoDB | Stored XSS in the table deletion dialog | CVE-2026-126274 |
| changedetection.io | Stored XSS in the restock price graph | GHSA-6mwm-q792-cp99 |

## Responsible disclosure

Reports submitted to open-source and commercial programs including Apache (SeaTunnel, StreamPipes), Eclipse (Kapua), dotCMS, Oro, Mattermost, Coolify, Bitwarden and Whop, covering remote code execution, cross-tenant data exposure, account takeover and authorization bypass.

## Tools

- **gitghost**: scans GitHub for leaked secrets
- **driftjs**: JavaScript reconnaissance for bug bounty work
- **ProtoForge**: reverse engineers unknown TCP and UDP protocols

## Focus areas

- Source code security review of open-source projects
- Authorization testing in multi-tenant and API-heavy applications
- Memory safety in C and C++ (currently studying)

## Open to

A full-time security role: application security, vulnerability research, or product security. I'm also open to part-time and volunteer work.

**Find me:** [HackerOne](https://hackerone.com/cy3erm)
