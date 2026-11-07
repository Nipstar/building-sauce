# buildingsauce.com

Marketing site for Building Sauce, a weekly lead feed for NYC contractors built from public records. Operator: Antek Automation (never "Ltd" or "Limited"). Owner: Andy.

Read `HANDOVER.md` for how pages, facts, guides, data and forms fit together. Spec in `docs/spec/` (BUILD-PROMPT is the authority, then COPY-DECK, KEYWORDS).

## House rules

- Never spend money, call a paid API, send an email, change DNS or ping an external service without Andy saying yes in the chat. Pushing to `main` deploys to production on Vercel, so treat a push as a deploy.
- Copy: US English, US dates (Feb 21, 2027), no em dashes, no exclamation marks, no hype words.
- Every regulatory date, penalty, threshold or count comes from `content/facts.ts` via `<F id />`, `DeadlineRows` or `KeyFacts`. Never type one into copy by hand.
- Public pages show aggregates only. No addresses, BBL, BIN, owner names or contacts from the feed, ever.
- No method detail beyond what `/how-it-works` already says.
- A page with a `[PLACEHOLDER]` or a `confidence: "verify"` fact drops out of the sitemap on its own. Do not force it back in.

## Stack

Next.js 16 App Router, `cacheComponents: true`, `output: "standalone"`, React 19, TypeScript, Tailwind 4, MDX via next-mdx-remote. Every public page is static. Only client components: `LeadForm`. Node 22.

## Commands

```bash
npm run dev                 # http://localhost:3000, reads .env
npm run build               # must pass before any push
npm run check               # build + check:copy + check:links + test:e2e
npm run check:copy          # copy rules, titles, headings, JSON-LD, sitemap vs registry
npm run check:links         # external source URLs answer 2xx
npm run check:guide SLUG    # one guide: frontmatter, facts, word count
npm run test:e2e            # Playwright on port 3998 with mock webhook on 4001
npm run indexnow -- --dry-run   # list URLs; without the flag it pings IndexNow (ask first)
```

## Where things live

- `content/site.ts` SITE constants, price, nav, footer. `content/facts.ts` all facts. `content/feeds.ts` feed pages. `content/compare.ts` compare pages (drafts). `content/registry.ts` the one list of pages, drives sitemap and llms.txt.
- `content/guides/*.mdx` guides. Add one by copying `local-law-11.mdx`; rules in `docs/superpowers/guide-brief.md`.
- `data/stats/*.json` weekly counts written by the `antek-leads` CLI. Shapes in `lib/stats.ts`.
- `app/api/lead/route.ts` the only form handler. Payload keys match the Google Sheet headers exactly. Do not rename them.
- `app/globals.css` tokens in `:root`, base styles in `@layer base`, components in `@layer components`. Keep that layering or Tailwind utilities lose to element selectors.
- `scripts/` checks. `tests/` Playwright.

## Conventions

- Square corners, no shadows, max width 1120px, prose 720px. Accent `#B4431F` on light, `#E8795A` on dark bands.
- Title max 60 chars, description max 155. One H1 per page. `check:copy` enforces these.
- Forms post JSON, HMAC-signed, to n8n. The site never sends email.
- `.env` is gitignored and holds real keys. `.env.example` lists every var. Vercel holds the production values.
- Commit messages: plain imperative, one line. Co-author trailer as the harness instructs.

## Deploy

Vercel project `building-sauce`, auto-deploys `main`. Domains `buildingsauce.com` (apex) and `www` (307 to apex) already attached. After a deploy that adds or changes pages, run `npm run indexnow` once Andy says yes.
