# 🔐 Security Policy

## Supported Versions

Security updates are actively maintained on the default `main` branch and deployed to [www.dimalshaperera.dev](https://www.dimalshaperera.dev/).

| Version / Branch | Supported |
| :--- | :--- |
| `main` (`v1.0.x`) | ✅ Yes |
| Older branches / legacy static builds | ❌ No |

---

## Architecture & Scope Note

This repository is a frontend **Next.js 14 App Router** portfolio with no backend database, authentication system, or server-side secrets. Environment variables are not currently required; if third-party integrations (such as EmailJS or analytics) are added in the future, credentials must be stored in `.env.local` (ignored via [`.gitignore`](./.gitignore)) and configured in the hosting provider's environment settings.

---

## Reporting a Vulnerability

If you discover a security vulnerability, exposed credential, or dependency issue, please report it **privately** using either of the following channels:

- **GitHub Private Security Advisory (Preferred):** [Report a vulnerability](https://github.com/perera99-msd/My_Portfolio/security/advisories/new)
- **Email:** [msdperera99@gmail.com](mailto:msdperera99@gmail.com)

Please include:
- A clear description of the vulnerability
- Reproduction steps or proof of concept
- Potential impact
- Suggested mitigation or patch (if available)

---

## Disclosure Process

1. **Acknowledgement:** Within 3–5 business days of your report
2. **Triage:** Initial verification and severity assessment
3. **Remediation:** Fix development, testing, and deployment to production
4. **Disclosure:** Coordinated responsible disclosure after the fix is live

Please do not open public GitHub issues for security vulnerabilities.
