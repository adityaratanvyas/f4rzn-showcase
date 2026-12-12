<div align="center">
  <img src="public/og-banner.png" alt="f4rzn — Video Editing Portfolio" width="100%" />

  <h1>f4rzn — Video Editing Portfolio</h1>

  <p>Bespoke frontend portfolio engineered for a 600M+ view video editor specializing in YouTube long-form, retention Reels, and UK Meta ads.</p>

  <p>
    <img src="https://img.shields.io/badge/React-19-13161F?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/TypeScript-Strict-13161F?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-8-13161F?style=flat-square&logo=vite&logoColor=646CFF" alt="Vite" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-v4-13161F?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Framer_Motion-Spring_UI-13161F?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion" />
    <img src="https://img.shields.io/badge/Vercel-Static_Deploy-2E5BFF?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
  </p>

  <p>
    <a href="https://f4rzn.vercel.app/"><strong>Live Preview ↗</strong></a>
  </p>
</div>

> **Private Client Build:** This repository is a public visual and architectural case study. Production source code and automation scripts are kept in a private repository for client exclusivity.

---

## Preview

### 1. Hero & Autoplaying Showreel

<img src="docs/previews/desktop-hero.png" alt="Desktop Hero and Autoplaying Showreel" width="100%" />

Centered `Cabinet Grotesk` editorial hierarchy pairs with a floating 2-layer magnetic cobalt-glow navbar (where cursor tracking drives the dark pill's radial highlight while keeping nav text stationary) and a theme-matched Discord copy pill. Below it, an autoplaying `16:9` widescreen showreel sits over a masked cobalt silk-wave backdrop blended with `mix-blend-multiply`, scroll parallax, and a single `Watch full edit →` trigger.

<br />

### 2. Selected Works & Category Reel Grid

<img src="docs/previews/desktop-work.png" alt="Selected Works 4-Column 9:16 Reel Grid" width="100%" />

Defaults to an 8-item `Selected Works` curation while supporting instant category filtering across all 42 Drive edits (`Ads`, `Gaming`, `Commentary`, `Podcasts`, `AI Reels`, `Bodycam`, and `Long Form`), rendering reels at native `9:16` proportions without cropping (and `col-span-2` `16:9` framing for widescreen cuts). Cards reveal lightweight silent H.264 hover loops (`preload="metadata"` on flagship cuts, `"none"` on archive tabs) and open a `ResizeObserver` virtual-scaled (`450×800`) lightbox engineered to prevent Google Drive `/preview` pillarboxing at any zoom level.

<br />

### 3. Client Credits Ledger

<img src="docs/previews/desktop-clients.png" alt="Swiss-Editorial Client Credits Ledger" width="100%" />

Full-width Swiss-editorial roster (`Neotastic Gaming`, `Imbaconedits`, `Cestista`, `The Meridian`, `Go Scale Media UK`, and `Peakfinity Labs`) framed by animated left-origin hairline dividers and tabular `Geist Mono` metrics. Hovering across rows glides a shared Framer Motion `layoutId` surface highlight smoothly underneath while accenting metrics in `#2E5BFF`.

<br />

### 4. Dark End-Slate Footer & Instant Contact

<img src="docs/previews/desktop-footer.png" alt="Floating Dark End-Slate Footer and Discord Copy Bar" width="100%" />

Anchored by a floating `#0D1017` dark architectural end-slate card (`rounded-[28px]`) with scroll-linked cobalt and teal radial glow blooms (`blur-[110px]`). Features an interactive Discord copy bar with spring press feedback and animated `Copied ✓` confirmation alongside smooth-scroll directory links and a cancelable `Back to top ↑` action.

<br />

### 5. Mobile Experience (`390px`)

<div align="center">
  <img src="docs/previews/mobile-view.png" alt="Mobile Viewport and Bottom Floating Pill Navigation" width="340" />
</div>

Reflows cleanly into a 2-column vertical reel layout with horizontally scrollable category tabs, thumb-friendly fixed bottom pill navigation, and zero horizontal overflow. Fine-pointer media queries automatically disable hover magnetism and hover video previews on touch devices for predictable mobile performance.

---

## Key Engineering & UI Highlights

- **2-Layer Glowing Magnetic Navigation:** Stationary label typography paired with a Framer Motion `layoutId` spring hover capsule, pointer-tracking cobalt radial lighting (`--mx`/`--my`), `<LayoutGroup>` shared transitions, and cancelable eased scroll routing (`smoothScrollToSection`) with an IntersectionObserver lock window.
- **Silk Hero Canvas & End-Slate Footer:** Composited cobalt silk-wave backdrop with `mix-blend-multiply`, CSS `mask-image` edge feathering, and `useScroll` parallax paired with a floating `rounded-[28px]` `#0D1017` footer card and scroll-linked ambient glow.
- **Adaptive `9:16` / `16:9` Video Architecture:** Autoplaying `16:9` hero showreel paired with an 8-item flagship showcase and full 42-video categorized Google Drive archive, silent `yuv420p` H.264 hover loops (`preload="metadata"` / `"none"`), and a `ResizeObserver`-scaled `450×800` virtual iframe wrapper for artifact-free Drive embeds.
- **Automated Media Curation Pipeline:** Local Python, `gdown`, `FFmpeg`, and Gemini API tooling built to probe, score, and extract `.webp` stills and browser-universal hover previews from raw Google Drive folders.
- **Production Hygiene & Delivery:** Zero runtime API keys, strict case-sensitive Linux asset verification, immutable static asset cache headers for Vercel deployment, `< 500 KB` JS bundle, and an isolated client handoff zip workflow.

---

## Tech Stack

- **UI & Build:** React 19, TypeScript, Vite 8, Tailwind CSS v4
- **Typography:** Cabinet Grotesk, Geist, Geist Mono
- **Motion & Icons:** Framer Motion, Lucide React
- **Hosting:** Vercel (SPA rewrites & immutable asset cache headers)

---

## Work With Me

Available for select creator, studio, and agency portfolio builds as well as interactive frontend engineering. Explore more work on [GitHub (@adityaratanvyas)](https://github.com/adityaratanvyas) or reach out via [adityaratanvyas.vercel.app](https://adityaratanvyas.vercel.app/).

---

<sub>Designed &amp; engineered by Aditya Ratan Vyas</sub>
