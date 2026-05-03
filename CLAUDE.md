# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page Next.js 14 (App Router) pitch/presentation website for a B2B merchandise partnership between **TOG** (Toplum Gönüllüleri Vakfı — Turkey's leading youth volunteer foundation) and **Reflect Studio** (a B-Corp certified merch company). The entire site is in Turkish. It is not a multi-page app; `app/page.tsx` renders a single `HeroSection` which composes all content sections in sequence.

## Commands

All commands must be run from inside the `tev-hero (3)/` directory (note the space in the name):

```bash
cd "tev-hero (3)"
pnpm dev        # Start dev server (http://localhost:3000)
pnpm build      # Production build
pnpm lint       # ESLint check
pnpm start      # Serve production build
```

There are no tests. The project uses **pnpm** as the package manager (not npm or yarn).

## Architecture

### Component Composition

`app/page.tsx` → `HeroSection` → all other sections rendered inline in order:

```
HeroSection
  ├── Navigation          (fixed top nav + corporate inquiry modal)
  ├── [hero content]      (logos, headline, feature bullets, CTA buttons)
  ├── BusinessModelSection
  ├── TOGCalculator       (imported as ACEVCalculator — see naming note below)
  │     └── WWFCaseStudySection
  ├── ProductCollectionSection
  └── TimelineSection
```

All section components live in `components/`. Every section has a `data-section="..."` attribute (`business-model`, `calculator`, `products`, `timeline`) that the Navigation and CTA buttons use for `document.querySelector` smooth-scroll targeting.

### Important Naming Quirk

`components/acev-calculator.tsx` exports `TOGCalculator` as its default export, but `hero-section.tsx` imports it as `ACEVCalculator`. This file was originally built for AÇEV and renamed for TOG — the component name inside the file (`TOGCalculator`) is the current one; the import alias (`ACEVCalculator`) is a leftover that hasn't been updated.

### Duplicate Root-Level Files

Several `.tsx` files exist at the repository root (`hero-section.tsx`, `navigation.tsx`, `acev-calculator.tsx`, `tev-calculator.tsx`, etc.). These are **stale drafts** and are not imported anywhere. The canonical components are exclusively in `components/`.

### Styling Conventions

- **Tailwind CSS** with CSS variables for theming (via shadcn/ui)
- Brand color palette (used as hardcoded hex in some places): red `#c72b33`, blue `#4a90d9`, yellow/orange `#f3b138`
- Gradient backgrounds follow the pattern `from-red-50 via-blue-50 to-orange-50` (or similar permutations of these three brand colors)
- The `cn()` utility in `lib/utils.ts` combines `clsx` + `tailwind-merge` — always use it when conditionally joining class names

### UI Components

All primitive UI components (Button, Card, Input, Dialog, Badge, etc.) come from **shadcn/ui** and live in `components/ui/`. Do not modify these files directly; re-run `npx shadcn@latest add <component>` to update them. Icon library is **lucide-react**.

### Path Aliases

`@/*` resolves to the project root (`tev-hero (3)/`). So `@/components/ui/button` → `tev-hero (3)/components/ui/button`.

### Build Configuration Notes

`next.config.mjs` intentionally disables ESLint and TypeScript error checking during builds (`ignoreDuringBuilds: true`, `ignoreBuildErrors: true`). This means `pnpm build` will succeed even with type errors — use `pnpm lint` and `tsc --noEmit` separately to surface issues.

### Form Submission

The corporate inquiry form in `Navigation` currently just `console.log`s the data and shows a browser `alert`. There is no backend integration — this is a placeholder that needs a real submission handler wired up.
