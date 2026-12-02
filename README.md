# 🚀 Dimalsha Perera — Personal Portfolio

[![Live Site](https://img.shields.io/badge/Live%20Site-www.dimalshaperera.dev-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://www.dimalshaperera.dev/)
[![Next.js](https://img.shields.io/badge/Next.js-14.2.3-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-149eca?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.2-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer%20Motion-12-111827?style=for-the-badge&logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](./LICENSE)

A premium personal portfolio built with **Next.js 14 App Router**, cinematic **Framer Motion** animations, and a layered **Obsidian Glass** design system. It showcases selected full-stack builds, core engineering disciplines, verified certifications, writing, and direct contact pathways in a fast, responsive experience.

---

## 🌍 Live Deployments

This portfolio is deployed across **Vercel** and **Netlify**, served on the custom primary domain:

| Environment | Platform | URL | Status |
| :--- | :--- | :--- | :--- |
| **Primary Domain** | Custom Domain (DNS) | [www.dimalshaperera.dev](https://www.dimalshaperera.dev/) | Production |
| **Production Host 1** | Vercel | [dimalshaperera.vercel.app](https://dimalshaperera.vercel.app/) | Active |
| **Production Host 2** | Netlify | [dimalshaperera.netlify.app](https://dimalshaperera.netlify.app/) | Active |

> For full hosting, DNS, and build configuration details, see [DEPLOYMENT.md](./DEPLOYMENT.md).

---

## ✨ Highlights

- **Obsidian Glass Design System** — Layered glassmorphism panels, ambient light glows, and dynamic per-route backdrops
- **Next.js App Router Architecture** — Fast client/server navigation across `/`, `/about`, `/projects`, and `/blog`
- **Cinematic Motion** — Smooth Framer Motion transitions, animated hero carousel, scroll-triggered reveals, and tech marquee
- **Mobile-First Responsiveness** — Tailored layouts across mobile, tablet, and desktop viewports
- **Centralized Content Layer** — Projects, skills, education timeline, certifications, and blog entries managed in [`src/lib/portfolio-data.ts`](./src/lib/portfolio-data.ts)
- **Zero Required Secrets** — Pure frontend architecture with no mandatory `.env` variables required to run or deploy

---

## 🧱 Tech Stack

| Category | Technology | Version |
| :--- | :--- | :--- |
| **Framework** | [Next.js](https://nextjs.org/) (App Router) | `14.2.3` |
| **UI Library** | [React](https://react.dev/) & React DOM | `18` |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | `5` |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) + `@tailwindcss/postcss` | `4.2.2` |
| **Animation** | [Framer Motion](https://www.framer.com/motion/) | `12.38.0` |
| **Icons** | [Lucide React](https://lucide.dev/) & [React Icons](https://react-icons.github.io/react-icons/) | `1.7.0` / `5.6.0` |
| **Linting** | [ESLint](https://eslint.org/) + `eslint-config-next` | `8` / `14.2.3` |
| **Hosting** | [Vercel](https://vercel.com/) & [Netlify](https://www.netlify.com/) | Dual Production |

---

## 🧭 Route Map

| Route | Page | Description |
| :--- | :--- | :--- |
| `/` | **Home** | Animated Hero carousel, Profile Overview & availability (`Stats`), Bento Expertise grid, Featured Projects, Tech Stack Marquee, and Contact CTA |
| `/about` | **About** | Story, education timeline, engineering principles, grouped skills, and interactive Certifications Showcase |
| `/projects` | **Projects** | Detailed project showcase with tech stacks, highlights, live demos, and GitHub links |
| `/blog` | **Blog** | Featured engineering note and latest technical articles |

---

## 📂 Project Structure

```text
My_Portfolio/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── config.yml
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── public/
│   ├── about/
│   ├── blog/
│   ├── browser/
│   ├── Expertice/
│   ├── Featured/
│   ├── Footer/
│   ├── Hero/
│   ├── My Certificates/
│   ├── Project Images/
│   │   ├── SOUL-SYNC/
│   │   ├── SPHYNX-BLACK/
│   │   └── SPHYNX-FLICKS/
│   ├── projects/
│   ├── DimalshaPerera_Resume.pdf
│   ├── hardware.jpg
│   └── Logo.jpg
├── src/
│   ├── app/
│   │   ├── about/
│   │   │   └── page.tsx
│   │   ├── blog/
│   │   │   └── page.tsx
│   │   ├── projects/
│   │   │   └── page.tsx
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── about/
│   │   │   └── CertificationsShowcase.tsx
│   │   ├── home/
│   │   │   ├── CTA.tsx
│   │   │   ├── Expertise.tsx
│   │   │   ├── Hero.tsx
│   │   │   ├── Marquee.tsx
│   │   │   ├── Projects.tsx
│   │   │   └── Stats.tsx
│   │   ├── AboutBackdrop.tsx
│   │   ├── AnimationProvider.tsx
│   │   ├── BackgroundSystem.tsx
│   │   ├── BlogBackdrop.tsx
│   │   ├── FloatingNav.tsx
│   │   ├── Footer.tsx
│   │   ├── ProjectsBackdrop.tsx
│   │   └── Reveal.tsx
│   ├── lib/
│   │   └── portfolio-data.ts
│   └── types/
│       └── styles.d.ts
├── .eslintrc.json
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── DEPLOYMENT.md
├── LICENSE
├── next-env.d.ts
├── next.config.mjs
├── package.json
├── postcss.config.mjs
├── README.md
├── SECURITY.md
└── tsconfig.json
```

---

## ⚙️ Local Development

### Prerequisites
- **Node.js** `18.17+` (recommended: `20 LTS`)
- **npm** `9+`

### 1. Clone the repository
```bash
git clone https://github.com/perera99-msd/My_Portfolio.git
cd My_Portfolio
```

### 2. Install dependencies
```bash
npm install
```

### 3. Run the development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📜 Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the local Next.js development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Serve the production build locally |
| `npm run lint` | Run ESLint checks across the codebase |

---

## 🛠️ Customization Guide

- **Portfolio content & data:** Edit [`src/lib/portfolio-data.ts`](./src/lib/portfolio-data.ts) (projects, certifications, skills, timeline, blog posts, links)
- **Media & resume:** Replace assets inside [`public/`](./public/) (including `public/DimalshaPerera_Resume.pdf`)
- **Design tokens & glass styles:** Adjust variables and utility classes in [`src/app/globals.css`](./src/app/globals.css)
- **Remote image domains:** Update `images.remotePatterns` in [`next.config.mjs`](./next.config.mjs)
- **SEO & page metadata:** Update `metadata` exports in [`src/app/layout.tsx`](./src/app/layout.tsx) and individual route `page.tsx` files
- **Contact form integration:** Connect EmailJS, Resend, or a custom API route in [`src/components/home/CTA.tsx`](./src/components/home/CTA.tsx) using `.env.local` for any credentials

---

## 📚 Documentation

- [Deployment Guide](./DEPLOYMENT.md) — Vercel, Netlify, and custom domain (`dimalshaperera.dev`) setup
- [Changelog](./CHANGELOG.md) — Version history and release highlights
- [Contributing Guide](./CONTRIBUTING.md) — Branching workflow, coding standards, and PR checklist
- [Security Policy](./SECURITY.md) — Supported versions and vulnerability reporting
- [Code of Conduct](./CODE_OF_CONDUCT.md) — Community guidelines and standards
- [License](./LICENSE) — MIT License

---

## 👨‍💻 Author

**Dimalsha Perera** — Full-Stack Software Engineer

- 🌐 Website: [www.dimalshaperera.dev](https://www.dimalshaperera.dev/)
- 💼 LinkedIn: [linkedin.com/in/msdimalsha-perera](https://www.linkedin.com/in/msdimalsha-perera)
- 🐙 GitHub: [github.com/perera99-msd](https://github.com/perera99-msd)
- 📅 Book a Call: [cal.com/msd-perera](https://cal.com/msd-perera)
- 🐦 X (Twitter): [@dimalshaxperera](https://x.com/dimalshaxperera)
- 🦋 Bluesky: [@perera99.bsky.social](https://bsky.app/profile/perera99.bsky.social)
- 📸 Instagram: [@dimalshxperera](https://www.instagram.com/dimalshxperera/)
- 📧 Email: [msdperera99@gmail.com](mailto:msdperera99@gmail.com)
