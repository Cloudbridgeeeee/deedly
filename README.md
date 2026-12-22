# Deedly

**Clean land titles, verified in minutes.**

AI land records software that digitises deeds and registry books, traces ownership chains and flags overlapping plots and suspect documents, so registries and buyers can check a title with traceable evidence.

Marketing website and interactive product demonstration for Deedly.

- Industry: Land & Property, Legal & Compliance
- Founder: Etim Asuquo (Founder & CEO)
- Co-founder: Chidera Obi (Co-founder & CTO)
- Co-founder: Bukola Salami (Co-founder, GIS & Cadastral)
- Contact: etim@deedly.site
- Business model: Annual registry licence, plus per-search pricing for private users

## Stack

Vite · React 19 · TypeScript · Tailwind CSS v4 · React Router · Lucide React · Recharts.

No API keys or backend are needed. The workspace demo runs on seeded mock data kept in the browser (localStorage), and `npm test` runs the Vitest unit tests.

## Motion and interaction

- Custom cursor (`ring` style) that grows over links, shows labels on `data-cursor` elements and hides on touch devices
- First-visit preloader and a `wipe` route transition between pages
- Split-word headline reveals, scroll reveals, scroll parallax and pointer-following ambient light
- Magnetic buttons with a fill sweep, and 3D tilt cards with glare
- Everything falls back to static content for `prefers-reduced-motion`

## Getting started

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build into dist/
npm run preview    # serve the production build
npm test           # unit tests
```

Requires Node 20 or later.

## Routes

| Route | Page |
| --- | --- |
| `/` | Home: problem, solution, features, workflow, AWS, safeguards, customers, MVP, pricing, team, roadmap, FAQ |
| `/product` | Core features in detail |
| `/how-it-works` | Step-by-step workflow |
| `/use-cases` | State lands bureaus, Mortgage lenders, Real-estate developers, Law firms |
| `/technology` | How Deedly uses AWS (Textract, SageMaker AI, S3, Lambda, DynamoDB, Bedrock) |
| `/security` | Safeguards and data handling |
| `/pricing` | Annual registry licence, plus per-search pricing for private users (illustrative) |
| `/about` | Story, principles and team |
| `/contact` | Contact and demo request (`?type=demo`) |
| `/privacy`, `/terms` | Legal drafts |
| `/workspace/*` | Interactive demo: Title workspace |

## Editing content

Everything: copy, founders, pricing, AWS services, theme colours and fonts, cursor and transition style, and the workspace data model: lives in `src/config/business.ts`. After changing the theme there, regenerate `src/theme.css` with the values shown in that file (or edit `src/theme.css` directly).

## Deploying

`npm run build` produces a static site in `dist/`. `vercel.json` (Vercel) and `public/_redirects` + `public/_headers` (Netlify / Cloudflare Pages) set the SPA fallback, security headers and caching.

The proposed AWS architecture is described in `docs/architecture.md`.

### Before launch

- Pricing, roadmap, FAQ, privacy notice and terms are drafts.
- The workspace uses fictional demo data; the organisation and people in it are not real.
