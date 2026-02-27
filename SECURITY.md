# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| latest (main) | ✅ |
| develop | ⚠️ Beta — not for production |

## Reporting a Vulnerability

**Please do NOT open a public GitHub issue for security vulnerabilities.**

1. Go to the affected repository → **Security** → **Advisories** → **Report a vulnerability**
2. Include: description, affected component/version, reproduction steps, and impact
3. We will respond within 72 hours

Alternatively, see the full disclosure process in [it-stack-docs SECURITY.md](https://github.com/it-stack-dev/it-stack-docs/blob/main/SECURITY.md).

## Security Best Practices

When deploying IT-Stack:

- Use **Ansible Vault** for all secrets — never commit credentials, tokens, or private keys
- Keep Docker base images updated — run `trivy image` scans before releasing
- Enable `ufw` on all nodes — only expose required ports
- Enforce TLS 1.2+ on all service endpoints via Traefik
- Rotate default passwords immediately after first deployment
- Enable Keycloak brute-force protection and MFA for privileged accounts
