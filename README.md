# alienai.llc

Public brand site and canonical design system for **AlienAI LLC** — [www.alienai.llc](https://www.alienai.llc).

Built with Next.js 15 (App Router, static export), React 19, TypeScript 5.7, and Tailwind CSS v4. Deployed to GitHub Pages via GitHub Actions and fronted by Cloudflare.

## Architecture & Deploy Pipeline

```mermaid
flowchart LR
  subgraph DesignSystem["Design System (design-system/)"]
    Tokens["tokens/design-tokens.json"]
    CSSVars["tokens/colors.css & typography.css"]
    Docs["docs/ (Brand, Palette, Type, Voice, Components)"]
    Tokens --> CSSVars
  end

  subgraph NextApp["Next.js 15 App Router (src/)"]
    Globals["src/app/globals.css (@theme)"]
    Catalog["src/lib/systems.ts (6 systems)"]
    Pages["Routes: /, /systems, /systems/[slug], /results, /about, /contact, /brand"]
    Globals --> Pages
    Catalog --> Pages
  end

  subgraph Release["CI & Delivery"]
    CI["GitHub Actions: npm ci -> typecheck -> next build"]
    Out["Static Export (out/ + CNAME)"]
    GHPages["GitHub Pages"]
    CF["Cloudflare -> www.alienai.llc"]
    CI --> Out --> GHPages --> CF
  end

  Tokens --> Globals
  Pages --> CI
```

## Develop & Verify

```bash
npm ci
npm run dev        # http://localhost:3737
npm run typecheck  # tsc --noEmit
npm run build      # static export to ./out (15 prerendered pages)
```

## Stack

- **Framework:** Next.js 15 (`output: "export"`, `trailingSlash: true`, `images: { unoptimized: true }`)
- **UI:** React 19, TypeScript 5.7 (strict mode), Tailwind CSS v4 (CSS-first `@theme` tokens in `src/app/globals.css`)
- **Typography:** `next/font/google` — Geist Sans (`--font-geist-sans`) and Geist Mono (`--font-geist-mono`)
- **Rendering:** Static SSR-safe markup; `src/components/primitives/Reveal.tsx` is a zero-JS passthrough (motion respects `prefers-reduced-motion` via CSS)

## Routes

| Route | Source | Purpose |
| --- | --- | --- |
| `/` | `src/app/page.tsx` | Home (Hero, 6 Systems grid, Functional Areas, Outcomes, Process, Principles, Closing CTA) |
| `/systems/` | `src/app/systems/page.tsx` | Full catalog of the six productized AI systems |
| `/systems/[slug]/` | `src/app/systems/[slug]/page.tsx` | SSG per-system landing pages (`recruiting`, `customer-operations`, `documents`, `sales`, `knowledge`, `workflow`) |
| `/results/` | `src/app/results/page.tsx` | Target outcome ranges and anonymized deployment stories |
| `/about/` | `src/app/about/page.tsx` | Positioning, operating beliefs, and company facts |
| `/contact/` | `src/app/contact/page.tsx` | Direct principal contact (`aliens@alienai.llc`) and expectations |
| `/brand/` | `src/app/brand/page.tsx` | Public brand & design system viewer |

## Brand Tokens

Canonical source of truth: [`design-system/tokens/design-tokens.json`](design-system/tokens/design-tokens.json) (mirrored in [`design-system/tokens/colors.css`](design-system/tokens/colors.css) and [`src/app/globals.css`](src/app/globals.css)). See [`design-system/README.md`](design-system/README.md) for full docs and voice rules.

| Token | Value | Role |
| --- | --- | --- |
| `--color-ink` | `#171A22` | Primary text, dark surfaces, footer, mark fill |
| `--color-ink-soft` | `#2B2E36` | Elevated dark surfaces |
| `--color-parchment` | `#F0E7D6` | Page canvas (warm cream — never `#FFFFFF`) |
| `--color-linen` | `#E6D7BD` | Section breaks and card backgrounds |
| `--color-ember` | `#D24D2A` | Signature accent (pills, dots, accent bars) |
| `--color-ember-deep` | `#A93B1F` | Ember hover state and small accent labels |
| `--color-ember-soft` | `#E3784F` | Ember accent on dark ink surfaces |
| `--color-graphite` | `#4E5165` | Body copy |
| `--color-graphite-soft` | `#6F7287` | Tertiary copy and mono labels |

## Deploy

Pushes to `main` trigger [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which runs `npm ci`, `npm run typecheck`, and `npm run build`, copies `CNAME` into `out/CNAME`, and publishes the static export to GitHub Pages.
