# 🤝 Contributing Guide

Thank you for your interest in contributing to **Dimalsha Perera's Portfolio** ([www.dimalshaperera.dev](https://www.dimalshaperera.dev/)). Please review these guidelines before submitting issues or pull requests.

By participating in this project, you agree to abide by our [Code of Conduct](./CODE_OF_CONDUCT.md).

---

## ✅ Prerequisites

- **Node.js** `18.17+` (recommended: `20 LTS`)
- **npm** `9+`
- **Git**

---

## 🛠️ Local Setup

1. Fork the repository on GitHub: [perera99-msd/My_Portfolio](https://github.com/perera99-msd/My_Portfolio)
2. Clone your fork locally:

```bash
git clone https://github.com/<your-username>/My_Portfolio.git
cd My_Portfolio
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) to preview your changes.

---

## 🌿 Branching Strategy

- **`main`** — Default production branch (deployed to [www.dimalshaperera.dev](https://www.dimalshaperera.dev/) via Vercel and Netlify)
- **`develop`** — Optional integration/staging branch
- **Topic branches** — Create a descriptive branch from `main` for every change:
  - `feat/<short-description>` — New features or sections
  - `fix/<short-description>` — Bug fixes
  - `docs/<short-description>` — Documentation updates
  - `refactor/<short-description>` — Code or style refactors

Please do not push direct commits to `main`; submit changes through a Pull Request.

---

## ✍️ Coding & Design Standards

- Keep commits and pull requests focused, small, and atomic
- Preserve the existing **Obsidian Glass** design system, typography, and motion language
- Ensure responsive behavior and accessibility across mobile, tablet, and desktop viewports
- Use strict TypeScript patterns and avoid unnecessary `any` types
- Store reusable portfolio data in [`src/lib/portfolio-data.ts`](./src/lib/portfolio-data.ts) rather than hardcoding content inside UI components
- Never commit secrets, API keys, or `.env*` files (see [SECURITY.md](./SECURITY.md))

---

## 🧪 Validation Before Opening a PR

Run both linting and a full production build locally before opening a pull request:

```bash
npm run lint
npm run build
```

---

## 📦 Pull Request Checklist

- Clear, descriptive PR title and summary
- Linked issue (if applicable)
- Screenshots or screen recordings for UI changes (desktop and mobile)
- No unrelated file edits or debug artifacts
- `npm run lint` and `npm run build` pass without errors

---

## 🐞 Reporting Issues

Before opening a new issue, check [existing issues](https://github.com/perera99-msd/My_Portfolio/issues) to avoid duplicates. Use the provided issue templates and include:

- Expected behavior
- Actual behavior
- Clear steps to reproduce
- Environment details (OS, browser, Node.js version, screen size)

> **Security issues:** Do not open a public issue for security vulnerabilities. Follow the private reporting process in [SECURITY.md](./SECURITY.md).
