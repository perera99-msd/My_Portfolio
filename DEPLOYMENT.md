# 🚀 Deployment Guide

This portfolio is built with **Next.js 14 (App Router)** and is deployed across both **Vercel** and **Netlify**, with the primary custom domain served at **[www.dimalshaperera.dev](https://www.dimalshaperera.dev/)**.

---

## 🌐 Live Environments

| Target | Host | URL | Branch |
| :--- | :--- | :--- | :--- |
| **Primary Domain** | Custom Domain (DNS) | [https://www.dimalshaperera.dev/](https://www.dimalshaperera.dev/) | `main` |
| **Vercel Deployment** | Vercel | [https://dimalshaperera.vercel.app/](https://dimalshaperera.vercel.app/) | `main` |
| **Netlify Deployment** | Netlify | [https://dimalshaperera.netlify.app/](https://dimalshaperera.netlify.app/) | `main` |

---

## ⚙️ Build Configuration

Both platforms auto-detect Next.js from [`package.json`](./package.json) and use the following standard settings:

| Setting | Value |
| :--- | :--- |
| **Framework Preset** | Next.js |
| **Node.js Version** | `20.x` (minimum `18.17+`) |
| **Install Command** | `npm install` |
| **Build Command** | `npm run build` |
| **Start Command** | `npm run start` |
| **Output Directory** | `.next` |

---

## ▲ Deploying on Vercel

1. Import [`perera99-msd/My_Portfolio`](https://github.com/perera99-msd/My_Portfolio) in the [Vercel Dashboard](https://vercel.com/new).
2. Keep the auto-detected **Next.js** framework preset (`npm run build`).
3. Set the production branch to **`main`**.
4. Under **Settings → Domains**, attach the custom domain `www.dimalshaperera.dev` (with apex `dimalshaperera.dev` redirecting) alongside `dimalshaperera.vercel.app` using the DNS `A` / `CNAME` records provided by Vercel.
5. Every push to `main` triggers a production deployment; pull requests automatically generate preview deployments.

---

## 🔷 Deploying on Netlify

1. Import [`perera99-msd/My_Portfolio`](https://github.com/perera99-msd/My_Portfolio) in the [Netlify Dashboard](https://app.netlify.com/).
2. Netlify automatically enables the official Next.js Runtime (`@netlify/plugin-nextjs`) with:
   - **Build command:** `npm run build`
   - **Publish directory:** `.next`
3. Set the production branch to **`main`**.
4. Under **Domain management**, configure `dimalshaperera.netlify.app` and/or map `dimalshaperera.dev` as needed.

---

## 🖼️ Remote Image Domains

Next.js Image Optimization is configured in [`next.config.mjs`](./next.config.mjs) with the following allowed remote hostnames:

- `images.unsplash.com`
- `i.pinimg.com`
- `skillicons.dev`
- `cdn.jsdelivr.net`
- `cdn.simpleicons.org`

If you add external images from a new domain, add its hostname under `images.remotePatterns` in [`next.config.mjs`](./next.config.mjs) before deploying.

---

## 🔐 Environment Variables

- **Current requirement:** None. The site builds and runs with zero environment variables.
- **Future integrations:** If you connect a real email provider (e.g. EmailJS, Resend) or analytics in [`src/components/home/CTA.tsx`](./src/components/home/CTA.tsx):
  1. Add variables locally in `.env.local` (already gitignored).
  2. Configure the same keys in both **Vercel Project Settings → Environment Variables** and **Netlify Site Configuration → Environment Variables**.
  3. Never hardcode private keys or tokens in source files.

---

## ✅ Pre-Deployment Verification

Before merging into `main`, verify locally:

```bash
npm run lint
npm run build
npm run start
```

Confirm all routes (`/`, `/about`, `/projects`, `/blog`) load cleanly without console or hydration errors.
