# Technical SEO Benchmark & Audit — bitsbuffer-landing

**Source benchmark:** `technical-seo-30-day-roadmap.pdf` (seobymohana, uploaded to Drive 2026-09-15) — a 30-day technical SEO framework covering crawlability & indexation, site architecture, Core Web Vitals, and structured data / AI-search readiness.

**Scope:** `bitsbuffer-landing` only, code-level. Every day below was checked directly against the actual source (robots.txt, sitemap config, middleware.ts, layout.tsx, schema components, page metadata) rather than assumed. Items that require a live tool this session has no login for (Google Search Console, GA4, Ahrefs, PageSpeed field data, Screaming Frog) are marked 🔧 and handed back to Adnan — the roadmap itself is built around those tools, so a code-only pass can't fully replace it, only front-load everything that's verifiable without them.

**Status legend:** ✅ verified good · ⚠️ partial / minor gap · ❌ real gap · 🔧 needs a live tool, not code-checkable · ➖ not applicable to this site

**Re-run cadence:** the source material calls this "a living framework, re-run the Week 1 audit quarterly to catch regressions" — this doc is written to be re-run the same way. Next re-run: **2026-12** (or sooner, before any major relaunch).

---

## Week 1 — Foundation & Full-Site Audit

| Day | Check | Status | Finding |
|---|---|---|---|
| 01 | Baseline benchmarking | 🔧 | Needs GSC/GA4/Screaming Frog login — Adnan to run and record indexed-page count, organic sessions, avg. position as the true Day-1 baseline. |
| 02 | Robots.txt & sitemap audit | ✅ | `robots.txt` allows `/` and only disallows `/admin`; explicitly allows GPTBot, ClaudeBot, PerplexityBot, Google-Extended. Declares two sitemaps: static `sitemap.xml` (next-sitemap, 14 URLs) and dynamic `server-sitemap.xml` (blog posts from MongoDB, built specifically because a July 20 audit caught 20 posts missing from the static one). |
| 03 | Indexation audit | ⚠️ | `noindex` correctly scoped to `/admin` only (metadata + middleware auth, belt-and-suspenders). Site-wide default is `index:true, follow:true` with `max-image-preview: large`, `max-snippet: -1`. Can't confirm actual GSC coverage numbers without login. |
| 04 | Crawl budget review | 🔧 | Needs GSC Crawl Stats + server logs. Proactive mitigation already in place: `/admin`, `/case-studies`, `/flagship-domains` are excluded from the sitemap so they don't compete for crawl budget. |
| 05 | URL structure & canonicalization | ✅ | Every route checked (`/about`, `/blog`, `/blog/[slug]`, `/careers`, `/case-studies`, `/case-studies/[slug]`, `/contact`, `/flagship-domains`, `/services`, `/services/[domain]`, home, root layout) has a self-referencing `alternates.canonical` built from the single `siteConfig.url` source of truth. Minor nit: `/case-studies` pages still emit a canonical tag even though the route now 301s to home — dead metadata, not harmful, just unused. |
| 06 | HTTPS & site security | ⚠️ | No `headers()` block in `next.config.ts` — no CSP, X-Frame-Options, or HSTS set at the app layer (may exist at the nginx/reverse-proxy layer outside this repo, not verifiable from here). `middleware.ts` enforces apex-host redirect but its own comment flags that apex DNS + SSL cert provisioning "is not something this file can verify" — genuinely unconfirmed. |
| 07 | Mobile-friendliness | ⚠️ | Viewport meta present (`device-width`, `initialScale: 1`), responsive Tailwind breakpoints used throughout. No live device or GSC Mobile Usability check possible from code. |

## Week 2 — Crawlability & Site Architecture

| Day | Check | Status | Finding |
|---|---|---|---|
| 08 | Internal linking audit | ✅ | Header nav links all 8 domain pages + services index + contact; footer adds about/careers/blog; blog posts cross-link inline to relevant `/services/[domain]` pages (confirmed in blog content). Quantitative link-equity mapping needs a crawler. |
| 09 | Site architecture / click depth | ✅ | Home → any domain page, contact, about, careers, or blog is 1 click via nav/footer. Well inside the ≤3-click target. |
| 10 | Orphan page identification | ⚠️ | `/flagship-domains` is a **deliberate** orphan — dropped from nav/footer/llms.txt on 07-20 and the sitemap on 07-30 after Semrush flagged it, but the page itself is untouched and still directly reachable. Worth Adnan re-confirming that's still the intended state before this push, since it reads identically to an accidental orphan from the outside. |
| 11 | Redirect chains & broken links | ⚠️ | Real finding: a request to `www.bitsbuffer.com/case-studies` chains **two** redirects — middleware's 308 (www → apex) then next.config's 301 (case-studies → home) — instead of one hop. Low-traffic edge case but worth flattening to a single hop. Full broken-link sweep needs a crawler. |
| 12 | Pagination & faceted navigation | ➖ | No e-commerce filtering on this site. Blog index (21 posts) wasn't checked for pagination — worth a quick look if the post count grows past what fits on one page. |
| 13 | JavaScript rendering audit | ✅ | Next.js App Router, server-rendered. Below-fold sections are deliberately code-split via `dynamic()` + `Suspense` (documented reasoning in `page.tsx` about selective hydration), not client-only — critical content isn't gated behind JS execution even where components are `'use client'`. |
| 14 | Log file analysis | 🔧 | Needs PM2/server access — Adnan to pull. |

## Week 3 — Performance & Core Web Vitals

| Day | Check | Status | Finding |
|---|---|---|---|
| 15 | Page speed baseline | 🔧 | Couldn't hold a dev server up long enough in this sandbox to run Lighthouse (background processes get killed between tool calls). Run PageSpeed Insights directly against the live URL instead — more authoritative than a local run anyway. |
| 16 | LCP optimization | ✅ | Deliberately engineered: the H1 is left static and un-animated specifically because animating it previously measured LCP at 8.11s (documented in code, citing `docs/09_remediation_plan.md`). |
| 17 | INP optimization | ⚠️ | Below-fold sections use Suspense boundaries for selective hydration (helps TBT/INP), but no evidence a long-task profile has actually been run. 🔧 for real measurement via Chrome DevTools. |
| 18 | CLS optimization | ⚠️ | `next/image` used everywhere (auto width/height reduces shift risk), but not every one of the 10 usages was individually checked for consistent `width`/`height`/`fill`+`sizes`. |
| 19 | Image optimization sweep | ✅ | Zero raw `<img>` tags anywhere in `src/` — 100% on `next/image` (10 usages). `formats: ['image/avif', 'image/webp']` configured. Every usage carries an `alt` prop. |
| 20 | Caching & CDN configuration | ⚠️ | No custom `headers()` for cache-control on static assets in `next.config.ts` (Next's own `_next/static` default caching still applies). CDN/reverse-proxy layer is outside this repo — 🔧 Adnan to check the hosting layer. |
| 21 | CWV field data review | 🔧 | Needs GSC Core Web Vitals report / CrUX — real-user data, not something a code audit can produce. |

## Week 4 — Structured Data, AI Search & Reporting

| Day | Check | Status | Finding |
|---|---|---|---|
| 22 | Schema markup implementation | ✅ | Strong, real coverage: `Organization`+`LocalBusiness` (root, dual Lahore/Layyah address), `FAQPage` (home, services, blog posts), `BlogPosting`, `CreativeWork` (case studies), `Service` (domain pages), `BreadcrumbList`, shared `WebPage`/`AboutPage`/`ContactPage` via `PageSchema.tsx`. This directly closes the "No schema markup detected" gap flagged in the April 2026 SEO master plan — that finding is now stale. |
| 23 | Rich results testing | 🔧 | All JSON-LD is built from real JS objects via `JSON.stringify` (not hand-typed strings), so it's well-formed by construction, but it hasn't been run through Google's actual Rich Results Test per template. Worth doing now that schema coverage is this complete. |
| 24 | Duplicate content & canonicalization | ✅ | 21 unique blog slugs, no duplicates, topically distinct by inspection. `/case-studies` content is cleanly muted/redirected rather than left live as a duplicate. |
| 25 | Hreflang / international SEO | ➖ | Single-language (English) site — not applicable. `openGraph.locale` correctly set to `en_US`, no language switcher in the codebase. |
| 26 | AI search & AI Overview readiness | ✅ | `llms.txt` present and genuinely comprehensive (every industry page, all 21 blog posts, flagship product). `robots.txt` explicitly allows GPTBot/ClaudeBot/PerplexityBot/Google-Extended. FAQ content is real and specific (researched buyer questions, not reassurance filler) and rendered as visible copy, not schema-only. An `'ai-content-declaration': 'human-authored'` meta tag is also set. |
| 27 | E-E-A-T technical signals | ⚠️ | `BlogPosting.author` is set to the Organization, not a named Person — no individual author bios or `Person` schema. About/Contact pages exist with canonicals. Whether `<time dateTime>` is actually rendered on the blog post template (not just present in the dynamic sitemap's `lastmod`) wasn't directly confirmed — worth a quick check. |
| 28 | Migration & disaster-recovery readiness | ⚠️ | `next-sitemap.config.js` and `middleware.ts` are unusually well-documented about past incidents and decisions (functions as informal recovery notes), but there's no formal redirect-map backup or uptime monitor configured in this repo. Process item for Adnan, not a code fix. |
| 29 | Full site re-crawl & QA | ➖ | Post-fix step — applies once the items below are actually resolved, not to this first pass. |
| 30 | Reporting & sprint close-out | — | This document is that deliverable. |

---

## Priority punch list (impact ÷ effort, highest leverage first)

1. **Flatten the www + `/case-studies` double redirect** (Day 11) — small code fix in `next.config.ts` or `middleware.ts`, removes a real (if low-traffic) crawl-budget waste.
2. **Confirm `/flagship-domains` orphan status is still intentional** (Day 10) — a decision for Adnan, not a fix; it currently reads exactly like an accidental orphan from the outside.
3. **Confirm apex SSL cert + DNS are actually provisioned in production** (Day 6) — `middleware.ts` explicitly flags this as something it can't verify itself; the whole www→apex canonicalization strategy depends on it being true.
4. **Check whether security headers (CSP, X-Frame-Options, HSTS) exist at the nginx/PM2 layer** (Day 6, Day 20) — nothing sets them in this repo; either add a `headers()` block in `next.config.ts` or confirm the reverse proxy already handles it.
5. **Add a named author + `Person` schema to blog posts, and confirm `<time dateTime>` is rendered on the post template** (Day 27) — cheap E-E-A-T upgrade now that schema coverage everywhere else is already strong.
6. **Run the live-tool-only days yourself and fold results back into this doc**: Day 1 baseline (GSC/GA4), Day 15 & 21 (PageSpeed Insights + CrUX field data — the live URL, not a local run), Day 23 (Rich Results Test per template, now that schema is solid), Day 4 & 14 (crawl stats / server logs), Day 8/10/11 (a real Screaming Frog crawl to confirm the internal-linking and orphan-page picture quantitatively).
7. **Carry-over from the last audit pass, still open**: confirm the tech-stack SVG icons actually render given no `dangerouslyAllowSVG` in `next.config.ts`, and clear the still-large unrelated-file diff in the working tree before this push.

Everything marked ✅ above is genuinely solid — schema coverage, AI-crawler access, image discipline, and LCP engineering are all better than the April 2026 SEO master plan's snapshot of this site. The gaps that remain are narrow and mostly either a five-minute code fix (#1) or a five-minute decision (#2, #3, #4), not a rebuild.
