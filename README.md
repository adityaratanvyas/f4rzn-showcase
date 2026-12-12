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

### 1. Hero & Auto-Scrolling `Selected Works` Carousel

<img src="docs/previews/desktop-hero.png" alt="Desktop Hero and Selected Works Carousel" width="100%" />

Centered `Cabinet Grotesk` editorial hierarchy pairs with a floating 2-layer magnetic cobalt-glow navbar (where cursor tracking drives the dark pill's radial highlight while keeping nav text stationary) and a theme-matched Discord copy pill. Directly below the subtext, a seamless infinite GPU-composited `Selected Works` `9:16` reel carousel glides over the masked cobalt silk-wave backdrop (`mix-blend-multiply` with scroll parallax), pausing cleanly on hover with silent H.264 preview playback and fading into both viewport edges through an alpha mask plus 2-tier progressive optical blur (`3px` → `10px`).

<br />

### 2. `All Work` & Categorized Reel Archive

<img src="docs/previews/desktop-work.png" alt="All Work 4-Column Categorized Reel Grid" width="100%" />

Presents the categorized Google Drive archive across `All`, `Ads`, `Gaming`, `Commentary`, `Podcasts`, `AI Reels`, `Bodycam`, and `Long Form` (including native `col-span-2` `16:9` widescreen cuts alongside `9:16` reels). Under `All`, cross-folder duplicates are collapsed into 40 unique edits and Hero `Selected Works` reels are placed after fresh cuts—showing 12 unseen reels initially with an expandable `"Show all 40 edits"` toggle, lazy-loaded `.webp` stills, `preload="none"` hover loops, and a `ResizeObserver` virtual-scaled (`450×800`) Drive lightbox.

<br />

### 3. Editorial Proof Band

<img src="docs/previews/desktop-proof.png" alt="Minimal Hairline Editorial Proof Band" width="100%" />

A clean hairline-bounded two-column Swiss editorial band (`Generated over 600M+ Views` · `Worked with 30+ Brands & Creators`) rendered in `Cabinet Grotesk` tabular numerals with studio-cobalt `#2E5BFF` `+` accents and viewport-triggered `EASE_OUT_EXPO` count-up motion—delivering clear social proof with zero SaaS card boxes or visual clutter.

<br />

### 4. Client Credits Ledger

<img src="docs/previews/desktop-clients.png" alt="Swiss-Editorial Client Credits Ledger" width="100%" />

Full-width Swiss-editorial roster (`Neotastic Gaming`, `Imbaconedits`, `Cestista`, `The Meridian`, `Go Scale Media UK`, and `Peakfinity Labs`) framed by animated left-origin hairline dividers and tabular `Geist Mono` metrics. Hovering across rows glides a shared Framer Motion `layoutId` surface highlight smoothly underneath while accenting metrics in `#2E5BFF`.

<br />

### 5. Dark End-Slate Footer & Instant Contact

<img src="docs/previews/desktop-footer.png" alt="Floating Dark End-Slate Footer and Discord Copy Bar" width="100%" />

Anchored by a floating `#0D1017` dark architectural end-slate card (`rounded-[28px]`) with scroll-linked cobalt and teal radial glow blooms (`blur-[110px]`). Features an interactive Discord copy bar with spring press feedback and animated `Copied ✓` confirmation alongside smooth-scroll directory links and a cancelable `Back to top ↑` action.

<br />

### 6. Mobile Experience (`390px`)

<div align="center">
  <img src="docs/previews/mobile-view.png" alt="Mobile Viewport and Bottom Floating Pill Navigation" width="340" />
</div>

Reflows cleanly into a 2-column vertical reel layout with horizontally scrollable category tabs, thumb-friendly fixed bottom pill navigation, and zero horizontal overflow. Fine-pointer media queries automatically disable hover magnetism and hover video previews on touch devices for predictable mobile performance.

---

## Key Engineering & UI Highlights

- **2-Layer Glowing Magnetic Navigation:** Stationary label typography paired with a Framer Motion `layoutId` spring hover capsule, pointer-tracking cobalt radial lighting (`--mx`/`--my`), `<LayoutGroup>` shared transitions, and cancelable eased scroll routing (`smoothScrollToSection`) with an IntersectionObserver lock window.
- **Silk Hero Backdrop & End-Slate Footer:** Composited cobalt silk-wave backdrop with `mix-blend-multiply`, CSS `mask-image` edge feathering, and `useScroll` parallax paired with a floating `rounded-[28px]` `#0D1017` footer card and scroll-linked ambient glow.
- **Infinite Reel Carousel & Expandable `All Work` Archive:** GPU-accelerated infinite `9:16` `Selected Works` marquee (`42s` CSS keyframes with hover pause, multi-stop alpha mask, and 2-tier progressive optical blur edge overlays) paired with the deduplicated 40-video `All Work` grid (`lazy` thumbnails, `preload="none"` archive hover loops, non-Hero clips prioritized first), plus a `ResizeObserver`-scaled `450×800` virtual iframe wrapper for artifact-free Drive embeds.
- **Viewport-Triggered `tabular-nums` Proof Band:** Hairline-bounded two-column editorial metrics band featuring zero-shift `tabular-nums` `EASE_OUT_EXPO` count-up motion (`0 → 600M+` views, `0 → 30+` brands & creators) cleanly separating Work and Clients.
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
