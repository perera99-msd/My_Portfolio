# 📋 Changelog

All notable changes to **Dimalsha Perera's Portfolio** ([www.dimalshaperera.dev](https://www.dimalshaperera.dev/)) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Documentation
- Enhanced `README.md` with accurate dependency versions, full project structure, clickable links, and dual Vercel/Netlify deployment info for `dimalshaperera.dev`
- Updated `CONTRIBUTING.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` to reflect `main` as the default branch and current project standards
- Added `DEPLOYMENT.md`, `CHANGELOG.md`, and GitHub Issue / Pull Request templates under `.github/`

---

## [1.0.0] — 2026-04-07

### Added
- Full **Obsidian Glass** redesign built on **Next.js 14.2.3 (App Router)**, **React 18**, **TypeScript 5**, **Tailwind CSS 4**, and **Framer Motion 12**
- Dedicated routes: Home (`/`), About (`/about`), Projects (`/projects`), and Blog (`/blog`)
- Centralized content layer in `src/lib/portfolio-data.ts`
- Animated Hero carousel, Profile Overview with Cal.com booking link, Bento Expertise grid, Featured Projects with video/image previews, Tech Stack Marquee, and Contact CTA
- Interactive Certifications Showcase on `/about`
- Per-route dynamic backdrop systems (`BackgroundSystem`, `AboutBackdrop`, `ProjectsBackdrop`, `BlogBackdrop`) and `FloatingNav`
- Repository governance docs: `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, and `CODE_OF_CONDUCT.md`

### Changed
- Merged `develop` into `main` and promoted `main` to the default repository branch
- Migrated styling from Bootstrap 5 to Tailwind CSS 4 with custom glassmorphism design tokens

### Removed
- Legacy single-page Bootstrap components (`Navbar`, `Contact`, `Featured`, `Skills`, `Experience`, `TechMarquee`) and hardcoded client-side EmailJS IDs

---

## [0.2.0] — 2026-03-30

### Added
- Initial 1:1 migration from static HTML/CSS/JS portfolio to **Next.js 14 App Router** with TypeScript

---

## [0.1.0] — 2026-01-12

### Added
- Initial static portfolio release featuring Obsidian Glass styling, project showcase (SPHYNX BLACK, Soul Sync Events, SphynxFlicks, Anuradha Hardware), certifications, and resume download
- Deployed to Cloudflare Pages (`dimalshaperera.pages.dev`) and Netlify (`dimalshaperera.netlify.app`)
