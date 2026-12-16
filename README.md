# Camomille — Portfolio

Source for [camomille.design](https://camomille.design): a single-page portfolio with one route per case study.

## Tech

- **[Astro 6](https://astro.build)**: static site, zero JS by default
- **[MDX](https://mdxjs.com)** (`@astrojs/mdx`): case studies written as `.mdx` files with frontmatter
- **TypeScript**: client script and the case study types
- **CSS**: handcrafted with custom properties, no framework
- **Lottie** ([bodymovin via CDN](https://cdnjs.com/libraries/bodymovin)): hero wordmark and CTA sparkle

## Run it locally

Needs Node 22 or newer.

```bash
npm ci            # install exactly what package-lock.json pins
npm run dev       # dev server at http://localhost:4321
npm run build     # production build into dist/
npm run preview   # serve the production build
```

`node_modules/`, `dist/` and `.astro/` are generated and ignored by git (see `.gitignore`).

## Project structure

```
.
├── public/
│   ├── favicon.svg
│   └── assets/                 # Images, GIFs, Lottie JSONs and the résumé PDF (served as-is)
├── src/
│   ├── components/
│   │   ├── Header.astro        # Fixed header with checker, nav and scroll-spy indicator
│   │   ├── Hero.astro          # Pink hero with the Lottie wordmark and headline
│   │   ├── MetaCard.astro      # Floating card bridging pink → white
│   │   ├── WorkSection.astro   # "Selected Work" grid
│   │   ├── ProjectCard.astro   # Numbered case card
│   │   ├── FeaturedProject.astro # Large card layout (not used on the home right now)
│   │   ├── AboutTeaser.astro   # About block
│   │   ├── CTA.astro           # Sparkle, email and socials
│   │   ├── Footer.astro
│   │   └── case/               # Blocks used inside case MDX files
│   │       ├── AttributeCard.astro
│   │       ├── CaseLinks.astro
│   │       ├── CreditsBlock.astro
│   │       ├── InlineSvg.astro
│   │       ├── ProcessSteps.astro
│   │       ├── PullQuote.astro
│   │       └── VideoEmbed.astro
│   ├── content/work/           # One MDX file per case study
│   ├── layouts/BaseLayout.astro # HTML shell, global CSS, Lottie and client script
│   ├── pages/
│   │   ├── index.astro         # Home
│   │   └── work/[...slug].astro # One page per published case
│   ├── scripts/client.ts       # Header mode, scroll-spy, reveals, Lottie mounting
│   ├── styles/global.css       # Design tokens and component styles
│   └── utils/work.ts           # Loads the case MDX files, filters drafts, sorts by order
├── astro.config.mjs
├── tsconfig.json
└── package.json
```

## Case studies

Each case is one MDX file in `src/content/work/`. `src/utils/work.ts` loads every file with `import.meta.glob`, skips the ones with `draft: true`, and sorts the rest by `order`. The file name becomes the URL: `will-bank.mdx` → `/work/will-bank`.

```md
---
title: "Brazilian Identity — Illustration & Motion System"
role: "Product Designer"
company: "Will Bank"
year: 2022
discipline: "Illustration System"   # shown as the card tag
summary: "One-line tl;dr."
cover: "/assets/ilustra_will.gif"   # optional; falls back to coverClass
coverAlt: "Describe the cover image"
coverClass: "cover-will"            # optional CSS placeholder when there is no cover
hideCover: false                    # true hides the cover on the case page
order: 1                            # lower appears first
draft: false                        # true hides the case from the site
tags: ["Illustration", "Motion"]
---

## Challenge
Body of the case in Markdown / MDX. Components from `src/components/case/` can be imported here.
```

The fields are typed in the `WorkItem` interface in `src/utils/work.ts`.

- **Add a case:** create a new `.mdx` file in `src/content/work/` and set its `order`.
- **Hide a case:** set `draft: true`.
- **Remove a case:** delete its `.mdx` file.

## Editing copy

- Hero headline → `src/components/Hero.astro`
- Meta card (Currently / Focus / tagline) → `src/components/MetaCard.astro`
- About text → `src/components/AboutTeaser.astro`
- CTA email and socials → `src/components/CTA.astro` (social URLs are passed in `src/pages/index.astro`)
- Nav links → `src/components/Header.astro`

Anything visual lives in `src/styles/global.css`, with the design tokens at the top.

## Deploy

Any static host works. The build command is `npm run build` and the output folder is `dist/`.
