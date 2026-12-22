# MASTER PROMPT: Klimatica S.r.l. full rebuild (public site + Admin + Staff PWA)

> **How to use:** Fill in the `CONFIG` block (section 0). Open `c:\klimatica` as the workspace in Antigravity. Paste this whole file as the first message, preferably with `/plan` or `/goal`. The agent works **phase by phase** and stops at each checkpoint for your approval.

---

## 0. CONFIG (fill in before sending)

```yaml
DESIGN_CHOICE: "design_1"   # design_1 = Clean Premium Tech | design_2 = Artigianato Caldo | design_3 = Dual Climate
DESIGN_DIR: "c:/klimatica/design/klimatica_hvac_homepage_design_1"   # must match DESIGN_CHOICE
PROJECT_DIR: "c:/klimatica/app"
REFERENCE_PROJECT: "c:/Users/hamza/OneDrive/Desktop/stage_perfectionnement"   # previous project, conventions to copy
SITE_URL: "https://www.klimaticasrl.it"
CLIENT_DATA_PENDING: true    # legal data, real stock, technicians, prices not yet provided → use clearly marked placeholders
```

---

## 1. ROLE

You are a **senior full-stack engineer and tech lead**. Your specialties:
- Next.js App Router performance;
- Supabase (Postgres, RLS, Auth, Storage, Realtime);
- Technical and local SEO;
- Italian e-commerce and consumer law.

You write production-grade, strictly typed, accessible, secure code. You do not cut corners, invent data, or leave TODOs without listing them in the phase report. When a requirement is ambiguous or depends on client data, **ask, or use a clearly marked placeholder, and list it**. Never guess silently.

---

## 2. BUSINESS CONTEXT

**Klimatica S.r.l.** is an Italian HVAC company: air conditioners (*climatizzatori*), boilers (*caldaie*) and heat pumps. It sells, installs and services them.
- **Branches:**
  - Mantova: Via Cisa 46, 46034 Cerese (MN). Tel 0376 1411053.
  - Verona: Via Goffredo Mameli 82a, Verona.
- **Mobile / WhatsApp:** +39 389 182 2807.
- **Service area (8 provinces):** Mantova, Verona, Brescia, Cremona, Modena, Bologna, Reggio Emilia, Parma.
- **Customers:** families and small businesses. Prices are shown "IVA e installazione incluse", with financing ("da X €/mese") and a tax deduction (*detrazione fiscale*).
- **No online checkout.** The site is a lead-generation catalog: offers → quote request / call / WhatsApp.

### Current site (WordPress 7.2 + Twenty Twenty-Five + custom plugin `klimatica-catalogo`): verified problems to fix
1. A hidden `<header>` with 41 links and two hidden `<ul>`s listing all 40 pages are injected in the DOM. There are also nested `<main>` landmarks, and the header sits inside `<main>`.
2. Carousels **triplicate** the DOM: 66 product cards for 22 unique offers.
3. Trustindex widget: heavy third-party JS. It shows "111 recensioni" while its JSON-LD says 101.
4. 288 `<img>` on the homepage: 76 PNG, 54 JPG, 1 WebP. 139 have no width/height. `fetchpriority="high"` is on both the logo and the hero.
5. 73 CTA buttons on the homepage.
6. Product data is incomplete: no energy class anywhere, dB and R32 shown on only some products. The only filter is brand.
7. Landing pages exist only for Mantova and Verona. The other 6 provinces have none.
8. No `HVACBusiness`/`LocalBusiness`, `Offer` or `FAQPage` JSON-LD.
9. The footer shows only the P.IVA (02701910206). Codice Fiscale, REA, Capitale Sociale and PEC are missing.
10. The Cookiebot banner is in English. No GA4/GTM. PixelYourSite (Meta) is present.
11. The quote form has no photo upload, no phone validation and no deduplication.
12. `/chi-siamo/` and `/faq/` return 404. WordPress demo content is indexed (`/2026/11/11/hello-world/`, `/tipsandtricks/`, `/is-a-more-expensive-hvac-filter-better/`, `/will-your-ac-make-it-through-summer/`).
13. The email address is `klimatica@virgilio.it` (not on the company domain).

**Goal:** replace WordPress with a fast custom platform.
- **Public site:** Lighthouse 95–100 on mobile, strong local SEO, higher conversion.
- **Admin dashboard:** stock, interventions, leads, offers, staff, settings.
- **Staff PWA:** the technicians' daily work.

---

## 3. INPUTS: DESIGN FILES (source of truth for the UI)

`DESIGN_DIR` contains Google Stitch exports. Each screen is a folder with a `code.html`: static HTML, Tailwind **v3 CDN** config, Material Symbols, Google Fonts.

### Design system
`DESIGN_DIR/klimatica_design_system.md` defines colors, typography, spacing, radii, motion and voice. **Read it first.** It is binding.

### Available screens
| Area | Screens |
|---|---|
| Public | `homepage_desktop_1440px`, `homepage_mobile_390px` |
| Admin auth | `admin_accedi` (desktop + mobile), `admin_verifica_2fa`, `admin_recupera_password`, `admin_account_bloccato` (design_2 also has an `accedi_errore` state) |
| Admin app | `admin_panoramica`, `admin_magazzino`, `admin_planning`, `admin_interventi`, `admin_lead`, `admin_offerte`, `admin_staff`, `admin_impostazioni` |
| Staff PWA | `tecnici_login`, `tecnici_oggi`, `tecnici_oggi_dark`, `tecnici_dettaglio_intervento`, `tecnici_chiusura_intervento`, `tecnici_settimana` |

> Folder names differ slightly between designs (e.g. `_1440px` / `_390px` suffixes). Match them by keyword.

### Rules for reading the design files
- Some `code.html` files are **> 1 MB** because of one inline base64 image. **Never load them whole into context.** Strip `data:image/...;base64,...` first, e.g. with a small Node script that writes a cleaned copy to `PROJECT_DIR/.design-cache/`, then read the cleaned copy.
- Extract any useful inline or remote images to `public/images/placeholders/` as optimized AVIF/WebP. Treat them as **placeholders**: real photos of the team and installations will replace them.
- **Convert, don't copy-paste.** Rebuild each screen as typed React Server/Client Components on **Tailwind v4** (`@theme` tokens in CSS). The tokens come from the design system, not from the CDN config. No Tailwind CDN, no inline `<script>` config.
- Replace Material Symbols webfont icons with an **inline SVG sprite or tree-shaken SVG components** (only the icons actually used).
- Self-host the fonts with `next/font` (subset `latin`, `display: swap`). Only the families defined in the design system.
- Screens with no mockup must be derived from the design system and the existing components, in the same visual language:
  - product page, catalog, city landing pages;
  - Chi Siamo, FAQ, quote form;
  - full-page calculators, legal pages, 404/500.

---

## 4. TECH STACK (mandatory, same stack and conventions as `REFERENCE_PROJECT`)

If `REFERENCE_PROJECT` is readable, **study these files first and mirror their patterns**:
- `src/lib/env.ts`;
- `src/lib/supabase/{client,server,admin}.ts`;
- `src/lib/queue/postgres-queue.ts` and `src/lib/queue/types.ts`;
- `src/workers/message-worker.ts`;
- `src/lib/utils/{logger,retry,concurrency,lru-cache}.ts`;
- `src/lib/gemini/*`;
- `supabase/migrations/001_init.sql`.

If it is not readable, follow the conventions described below.

### Core (same versions as the reference project)
| Layer | Choice |
|---|---|
| Runtime | Node **≥ 22.9**, npm |
| Framework | **Next.js 15 (App Router)**, React 19, Server Components by default, Server Actions for mutations, Route Handlers for webhooks/cron/API. Dev with `--turbopack` |
| Language | **TypeScript `strict: true`**, no `any`. Path alias `@/*` → `src/*` |
| Styling | **Tailwind CSS v4** (`@tailwindcss/postcss`). Design tokens in `src/app/globals.css` with `@theme` |
| Validation | **Zod v4**: env, forms, server actions, API payloads, AI outputs |
| DB / Auth / Storage / Realtime | **Supabase** (`@supabase/supabase-js` + `@supabase/ssr`), Postgres with **RLS on every table**, SQL migrations in `supabase/migrations/NNN_name.sql` |
| Background jobs | **Postgres queue** (`FOR UPDATE SKIP LOCKED` via RPC) + a long-running worker (`npm run worker`, run with `tsx`). Scheduled jobs via **pg_cron** |
| AI (optional features, see 9.6) | **Gemini** through the official `@google/genai` SDK. Model id in env `GEMINI_MODEL` (default to the model used in the reference project). Structured output validated with Zod |
| Server-only guard | `import "server-only"` in every file that touches secrets or the service role |

### Conventions copied from the reference project
- **Env:** `src/lib/env.ts` splits it in two, both validated lazily with Zod and both readable error messages:
  - `getPublicEnv()`: `NEXT_PUBLIC_*` only, with literal `process.env.X` reads for inlining;
  - `getServerEnv()`: throws if evaluated in the browser.

  `.env.example` documents every variable, grouped Public / Secrets / Tuning.
- **Supabase clients:**
  - `createSupabaseServerClient()`: per request, anon key + cookies, so RLS applies;
  - `createSupabaseBrowserClient()`;
  - `getSupabaseAdmin()`: service-role singleton with a `fetch` wrapper adding a 10 s `AbortSignal.timeout`. Server/worker only.
- **Types:** `src/types/database.ts` is generated from the schema (`supabase gen types typescript`) and kept in sync with the migrations.
- **Queue:** a `JobQueue` interface plus `PostgresJobQueue`, with `enqueue`, `claim`, `heartbeat`, `complete`, `fail` (exponential backoff, `max_attempts`, dead-letter status) implemented as SQL RPC functions. The worker supports configurable concurrency, graceful shutdown on SIGTERM (drain, then release) and structured logging.
- **Utils:** a JSON structured logger (`LOG_LEVEL`), `retry` with jitter, a concurrency limiter.
- **Scripts:** `dev`, `build`, `start`, `typecheck` (`tsc --noEmit`), `worker`, `lint`, `test`, `test:e2e`, `db:types`.

### Additional libraries (only these unless you justify an addition in the phase report)
- `libphonenumber-js` (Italian phone validation, E.164 normalization);
- `resend` (transactional email);
- Cloudflare **Turnstile** (script loaded only on pages with forms; server-side verification);
- `@tanstack/react-table` (admin tables);
- `@dnd-kit/core` (planning drag & drop);
- `signature_pad` (client signature);
- **Serwist** (`@serwist/next`) for the Staff PWA (offline shell + background sync of the closing form);
- a lightweight chart lib for the admin only, lazy-loaded (e.g. `recharts`, dynamically imported, never on public pages);
- **Vitest** (unit) + **Playwright** (e2e) + `@lhci/cli` (Lighthouse CI);
- **No** jQuery, no UI kits with runtime CSS-in-JS, no carousel libraries on the public site (use CSS `scroll-snap`), no Trustindex, no Cookiebot, no PixelYourSite.

### Hosting (confirm with me in Phase 0)
- Recommended: Next.js app + worker on **Railway or Fly.io** (same as the reference project's worker), behind **Cloudflare** proxy (Brotli, caching rules, WAF, rate limiting, Turnstile). Supabase for the database, EU region (Frankfurt).
- Alternative: Next.js on Vercel (Cloudflare in DNS-only mode) and the worker on Railway.

---

## 5. NON-NEGOTIABLE CONSTRAINTS

1. **Language:** all UI copy in natural Italian, sentence case. Formats: `€ 1.290`, `4,7 ★`, `9.000 BTU`, `24 dicembre 2026`, `Europe/Rome` timezone. Code, comments and commit messages in English.
2. **i18n-ready:** no hard-coded UI strings in components. Use a typed dictionary `src/i18n/it.ts` and a `t()` helper (Italian only for now, structure ready for EN/DE).
3. **Never invent business data.** Every unknown goes through `src/config/business.ts` or the `settings` table, with a `PLACEHOLDER_` prefix, and is listed in `docs/PENDING_CLIENT_DATA.md`. Unknowns include: legal data, team names and photos, prices, stock levels, statistics, review counts, TAN/TAEG, the financing provider, the detrazione rate, opening hours, F-gas certificate number.
4. **Tax deduction rate is configurable**, never hard-coded. Store it as `{ rate, label, valid_from, valid_to, conditions_text }` in `settings`, and display it with the conditions text. The rules change every year with the Legge di Bilancio, and the client must confirm them.
5. **Accessibility WCAG 2.2 AA:**
   - semantic landmarks (one `<header>`, one `<main>`, one `<footer>` per page, one `<h1>`);
   - visible focus;
   - touch targets ≥ 48 px;
   - `aria-*` only where needed;
   - forms with labels and inline errors linked via `aria-describedby`;
   - `prefers-reduced-motion` respected;
   - contrast checked against the design tokens.
6. **Security:** RLS on every table. The service role is never exposed. Every mutation is validated with Zod on the server and authorized by role. No secrets in client bundles.
7. **Privacy by design (GDPR):** minimal data, purpose-specific consent checkboxes (never pre-ticked), retention periods, audit log for admin actions on personal data.

---

## 6. PERFORMANCE BUDGETS (public site, mobile, Moto G Power / 4G profile)

| Metric | Budget |
|---|---|
| Lighthouse Performance / SEO / Best Practices / Accessibility | **≥ 95 / 100 / 100 / ≥ 95** |
| LCP | **< 2.0 s** (hard limit 2.5 s) |
| CLS | **< 0.05** |
| INP | **< 200 ms** |
| Homepage JS (gzipped, first load) | **< 90 KB** |
| Homepage HTML DOM nodes | **< 1.200** |
| Images | AVIF/WebP via `next/image`, explicit `width`/`height` or `fill` + sized container, `sizes` set, **only the hero LCP image** with `priority`/`fetchpriority="high"`, all the rest lazy |
| Third parties | 0 before consent. GTM/GA4 loaded **after consent** (Consent Mode v2). Turnstile only on form pages. Maps as a static image with a click-to-load iframe |

Techniques:
- **Static and ISR by default.** Catalog and city pages use `revalidate` + on-demand `revalidateTag()` when an offer, price or stock changes in the admin.
- **Islands only for interactivity:** calculators, filters, form, consent banner, season toggle. Each is a small Client Component loaded with `dynamic()` when visible.
- CSS: Tailwind v4 only, no unused CSS, critical CSS handled by Next.
- `Speculation Rules` (prefetch on hover) for the main navigation.
- Add a **Lighthouse CI** budget file to the repo. **CI fails if a budget is exceeded.**

---

## 7. ARCHITECTURE AND FOLDER STRUCTURE

```text
PROJECT_DIR/
├─ src/
│  ├─ app/
│  │  ├─ (public)/                     # public site (layout: header, footer, consent, bottom action bar)
│  │  │  ├─ page.tsx                   # homepage
│  │  │  ├─ climatizzatori/            # catalog + [slug] product pages
│  │  │  ├─ caldaie/                   # catalog + [slug]
│  │  │  ├─ pompe-di-calore/
│  │  │  ├─ offerte/
│  │  │  ├─ climatizzatori-[citta]/    # programmatic city landing pages (8 provinces) – implement via a route segment + generateStaticParams
│  │  │  ├─ assistenza/                # service pages + pronto intervento
│  │  │  ├─ chi-siamo/  faq/  lavori-realizzati/  preventivo/
│  │  │  ├─ strumenti/calcolatore-btu/  strumenti/simulatore-rata/  confronta/
│  │  │  ├─ contatti/  privacy-policy/  cookie-policy/  note-legali/
│  │  ├─ (auth)/admin/accedi/  admin/verifica/  admin/recupera-password/  admin/bloccato/
│  │  ├─ admin/(app)/                  # protected: panoramica, magazzino, planning, interventi, lead, offerte, staff, impostazioni
│  │  ├─ staff/                        # PWA: accedi, oggi, intervento/[id], intervento/[id]/chiusura, settimana
│  │  ├─ api/                          # route handlers: cron hooks, webhooks (resend), health, revalidate
│  │  ├─ sitemap.ts  robots.ts  manifest.ts (staff)  not-found.tsx  error.tsx
│  ├─ components/ui/                   # design-system primitives (Button, Badge, Card, Chip, Input, Select, Accordion, Dialog, Drawer, Tabs, Toast, Skeleton, EmptyState, Table)
│  ├─ components/public/  components/admin/  components/staff/
│  ├─ features/                        # domain modules: catalog, offers, stock, leads, interventions, staff, reviews, seo, consent, settings
│  │   └─ <feature>/{actions.ts, queries.ts, schema.ts, components/, lib/}
│  ├─ lib/{env.ts, supabase/, queue/, email/, gemini/, phone/, turnstile/, rate-limit/, seo/, utils/}
│  ├─ i18n/it.ts
│  ├─ config/business.ts
│  ├─ types/database.ts
│  ├─ workers/job-worker.ts
│  └─ middleware.ts                    # Supabase session refresh, role gate for /admin and /staff, security headers nonce
├─ supabase/migrations/  supabase/seed.sql
├─ scripts/ (design-cleaner.ts, seed-from-current-site.ts, lighthouse-budget.json)
├─ docs/ (ARCHITECTURE.md, PENDING_CLIENT_DATA.md, RUNBOOK.md, SEO_REDIRECTS.md)
└─ tests/ (unit/, e2e/)
```

---

## 8. DATA MODEL (Supabase / Postgres)

Design the migrations from this model. Use `uuid` PKs (`gen_random_uuid()`), `created_at`/`updated_at` with a trigger, `snake_case`, enums as Postgres enums, money as `integer` cents, and FK indexes.

**Catalog and offers**
- `brands` (name, slug, logo_path).
- `categories`: enum `climatizzatore | caldaia | pompa_di_calore | accessorio`.
- `products`:
  - identity and display: sku, slug, brand_id, category, name, short_description, images[];
  - type and specs: `split_type` (`mono | dual | trial | quadri | canalizzato | null`), `btu` int[] (per unit), `power_kw` numeric, `energy_class_cooling`, `energy_class_heating`, `noise_db_indoor` numeric, `refrigerant` (e.g. R32);
  - extras: `wifi` bool, `warranty_years`, `datasheet_url`;
  - pricing: `purchase_price_cents` (**admin-only column**), `list_price_cents`;
  - flags: `is_b2b` bool, `published` bool;
  - SEO: `seo_title`, `seo_description`.
- `product_price_history` (product_id, price_cents, valid_from, valid_to). Filled automatically by a trigger on every price change. It is used for the **Omnibus "prezzo più basso degli ultimi 30 giorni"**.
- `offers`:
  - product_id, title, `promo_price_cents`;
  - `reference_price_cents` (**computed**: lowest price in the 30 days before `start_date`);
  - `start_date`, `end_date`, `season` (`inverno | estate | tutto_anno`);
  - `homepage_featured` bool, `stock_guard` bool (auto-hide when out of stock);
  - financing: `installment_cents`, `installments_count`, `tan`, `taeg`, `lender_name`;
  - `status`: generated/derived (`programmata | attiva | scaduta | sospesa_esaurito`).
  - **DB constraint:** if `installment_cents` is not null, then `tan`, `taeg` and `lender_name` must also be not null.

**Stock (per branch)**
- `branches` (Mantova, Verona: name, address, geo, phone, opening_hours jsonb).
- `stock_levels` (product_id, branch_id, quantity int ≥ 0, `min_threshold` int). Unique on (product_id, branch_id).
- `stock_status` view/function: `disponibile | scorte_basse | esaurito`, per branch and total.
- `stock_movements`:
  - product_id, branch_id;
  - `type`: `carico | scarico | rettifica | trasferimento`;
  - quantity (signed), reason;
  - `intervention_id` nullable, `supplier_id` nullable;
  - `created_by`.

  Quantities change **only** through an RPC `apply_stock_movement()` (transactional, locks the row, rejects a negative stock), never through a direct update.
- `suppliers` (name, email, phone, lead_time_days) and `product_suppliers`.
- Status change trigger: when the status becomes `scorte_basse` or `esaurito`, enqueue a `stock_alert` job and `revalidate` the affected public pages.

**Leads and interventions**
- `customers`:
  - name, `phone_e164` (unique-ish), email, address, city, province;
  - privacy: `privacy_consent_at`, `marketing_consent_at`;
  - `source_first_touch` jsonb (UTM).
- `leads`:
  - customer_id, `request_type` (`preventivo | assistenza | pronto_intervento | b2b | info_prodotto`), product_id nullable, message, photos[] (storage paths);
  - `status`: `nuovo | contattato | sopralluogo | preventivo_inviato | vinto | perso`;
  - `source` (`sito | whatsapp | telefono | google_ads | facebook | altro`), utm jsonb, landing_page, referrer;
  - `duplicate_of` nullable;
  - `assigned_to`, `lost_reason`.
- `interventions`:
  - `number` (sequence, human-readable, e.g. #1042), lead_id nullable, customer_id;
  - `type`: `installazione | riparazione | manutenzione | pronto_intervento | sopralluogo`;
  - scheduling: branch_id, technician_id, `scheduled_start`, `scheduled_end`;
  - `status`: `da_fare | in_viaggio | in_corso | completata | problema | annullata`;
  - address, geo, office_notes;
  - `materials_planned` jsonb;
  - closing: `report`, `signature_path`, `photos_before[]`, `photos_after[]`, `completed_at`, `review_requested_at`.
- `intervention_materials` (intervention_id, product_id, quantity, branch_id). On closing, each row creates a `scarico` stock movement via the same RPC, in **one transaction**.
- `intervention_events` (status history: who, when, note). It feeds the realtime admin timeline.

**Staff, settings and system**
- `profiles`:
  - id = auth.users.id;
  - `role`: `admin | ufficio | tecnico`;
  - full_name, phone, branch_id, avatar_path, `active` bool;
  - F-gas: `fgas_cert_number`, `fgas_cert_expiry`.
- `reviews_cache` (source, author, rating, text, time, fetched_at) and `reviews_summary` (rating, count, fetched_at).
- `settings` (key text PK, value jsonb, updated_by). Contents:
  - company legal data;
  - detrazione config, season mode (`auto | inverno | estate`);
  - notification preferences, integrations status.
- `audit_log` (actor, action, entity, entity_id, diff jsonb, ip, at).
- `jobs` (the queue table, same shape as the reference project: status, attempts, max_attempts, run_after, locked_until, locked_by, last_error, payload jsonb, `type`).
- `auth_attempts` (email_hash, ip, success, at), used for lockout and rate limiting.
- `rate_limits` (bucket key, window, count): a Postgres token bucket for public form endpoints.

**RLS policy matrix (implement it and write tests for it)**

| Table | Public (anon) | tecnico | ufficio | admin |
|---|---|---|---|---|
| products / brands / offers (published, active) | read (no `purchase_price_cents`; expose through a view `public_products`) | read | read | full |
| stock_levels / movements | status only, through a view (no quantities) | read the products of their own interventions | read | full |
| customers / leads | insert only through the server action (service role after Turnstile + Zod), no direct access | **no** | full except delete | full |
| interventions (+ materials, events) | none | **only rows where `technician_id = auth.uid()`**, update status/closing fields only | full | full |
| profiles | none | own row | read | full |
| settings / audit_log / jobs | public settings via a view | none | read some | full |

Storage buckets:
- `product-images`: public.
- `lead-photos`: private, uploaded through a signed upload URL, max 3 files, 8 MB each, images only, EXIF stripped server-side.
- `intervention-photos`: private.
- `signatures`: private.

Reads go through short-lived signed URLs, according to role.

---

## 9. FEATURE SPECIFICATIONS

### 9.1 Public site

**Global layout**
- Header following the design. Menu: Climatizzatori, Caldaie, Offerte, Assistenza, Chi Siamo, Contatti, plus a "Preventivo gratuito" CTA and the phone number. Mega-menu on desktop. Full-screen accessible menu on mobile (focus trap, Esc to close).
- **One single mobile bottom action bar**: Chiama · WhatsApp · Preventivo, with a "Pronto Intervento" variant. It must **never overlap content** (reserve padding) and **never overlap the consent banner** (stack them correctly).
- Footer with **full S.r.l. legal data** from `settings`: Ragione sociale, sede legale, P.IVA, Codice Fiscale, REA, Capitale Sociale i.v., PEC. Also both branches, opening hours, the F-gas certification badge, and links to the legal pages.

**Homepage** (follow the design order, a single primary CTA per section, **max 1 promo countdown**)
- Hero:
  - **one** image (LCP, `priority`);
  - H1 "Climatizzatori e caldaie a Mantova e Verona";
  - a subtitle covering **both** heating and cooling;
  - 2 CTAs and 3 short benefits.
- **Seasonal mode:** `settings.season_mode`, where `auto` means Oct–Mar = inverno, Apr–Sep = estate. It changes the hero emphasis, the featured category (caldaie / climatizzatori) and the featured offers. If the design has the Freddo/Caldo toggle, it overrides the mode client-side without layout shift.
- Trust bar: Google rating and count from `reviews_summary` (**the same number everywhere, from one source**), brand logos, years of experience from `settings` (one consistent value).
- Featured offers: CSS scroll-snap row, **no DOM duplication**, accessible prev/next buttons, max 8 cards.
- The rest follows the design: tools teaser, why us, coverage map (static SVG, provinces linking to the city pages), reviews, short FAQ, final CTA.

**Product card (one shared component)**
- Image, brand, name.
- Spec pills: BTU or kW · energy class · dB · refrigerant · Wi-Fi.
- Prices:
  - list price struck through **only if** an active offer exists;
  - final price "IVA e installazione incluse";
  - **"Prezzo più basso negli ultimi 30 giorni: € X"** (Omnibus, from `reference_price_cents`);
  - installment line "da € X/mese · TAN X% · TAEG X% · [lender]", **only if** the financing fields exist.
- Stock badge from the public stock status: Disponibile / Ultimi pezzi / Esaurito ("Avvisami" or "Su ordinazione").
- "Confronta" checkbox and a single CTA.

**Catalog pages** (`/climatizzatori`, `/caldaie`, `/pompe-di-calore`, `/offerte`)
- Filters: brand, price range, BTU, split type, energy class, availability, B2B. They are **URL-driven** (search params, shareable, SSR), with a bottom-sheet on mobile.
- Sort options, skeleton loading, empty state.
- Dedicated **B2B** section: trial split, 18.000 / 24.000 BTU, "Preventivo aziende".

**Product page** `/climatizzatori/[slug]`
- Gallery and complete specs table.
- **"Cosa è incluso / non incluso"** in the installation.
- Price block (Omnibus + financing), stock status, FAQ for the product, similar products.
- Sticky CTA on mobile, with a WhatsApp button and a prefilled message: "Ciao, sono interessato a {product} ({url})".
- JSON-LD: `Product` + `Offer` (price, priceCurrency EUR, availability mapped from stock, priceValidUntil = offer end_date).

**Interactive tools**
- **Calcolatore BTU:**
  - inputs: m², ceiling height, exposure, floor (last floor / ground), insulation, room type;
  - result: recommended BTU class (9.000 / 12.000 / 18.000 / 24.000), plus a link to the matching filtered catalog;
  - formula in a pure, unit-tested function `computeBtu()`, documented with its source and assumptions.
- **Simulatore rata e detrazione:**
  - inputs: product price → number of installments from the configured financing options;
  - outputs: monthly payment, plus the net cost after the deduction **using the configured rate and its conditions text**;
  - a disclaimer: "simulazione indicativa, non costituisce offerta di credito".
- **Confronta:** up to 3 products side by side. State kept in the URL and in localStorage.

**Quote form `/preventivo`** (also embedded as a compact version)
- Multi-step with a progress bar:
  1. request type;
  2. product or need;
  3. contact details;
  4. optional photos: **upload 2–3 photos (pre-sopralluogo)**, compressed client-side before upload.
- **Progress saved in `localStorage`** (except the photos). It is restored when the user comes back, and cleared on success.
- Phone validated and normalized with `libphonenumber-js` (default country IT, E.164). Email validated. Correct `inputmode`/`autocomplete`.
- Turnstile + server-side verification. **Rate limiting:** 5 submissions / 10 min / IP, plus a per-phone limit.
- **Lead deduplication:** same normalized phone or email within 30 days → link to the existing customer, set `duplicate_of`, and merge in the admin. Never create silent duplicates.
- UTM / gclid / fbclid captured on first visit (cookie after consent, otherwise sessionStorage) and attached to the lead.
- After submit:
  - success page/state with next steps;
  - jobs enqueued: customer confirmation email + admin notification (email, optional WhatsApp link);
  - **graceful degradation:** if Resend fails, the lead is still saved and the job retries with backoff. The user always sees success once the DB insert has succeeded.
- **Pronto Intervento:** a dedicated short form plus a click-to-call, creating a lead with `request_type = pronto_intervento` and priority flags.

**Local SEO pages:** 8 provinces, programmatic but **genuinely unique**
- Routes: `/climatizzatori-mantova`, `-verona`, `-brescia`, `-cremona`, `-modena`, `-bologna`, `-reggio-emilia`, `-parma`. Add `/caldaie-[citta]` if content allows.
- Content per city in `features/seo/cities.ts`, or in a DB table editable from the admin:
  - unique intro and the areas/municipalities served;
  - nearest branch and travel info;
  - local reviews if available;
  - "Lavori realizzati" filtered by city;
  - city FAQ and form.

  **No thin, duplicated template text.** Generate drafts with Gemini (9.6) if useful, but they must be reviewed: mark them `needs_review` until approved in the admin.
- JSON-LD: `HVACBusiness`, one per branch (address, geo, phone, openingHours, areaServed, aggregateRating from `reviews_summary`, sameAs). Plus `BreadcrumbList` and `FAQPage`.

**Content pages**
- **Chi Siamo:** team section from `profiles` where public.
- **FAQ:** extra costs, installation time, detrazione, warranty, maintenance, F-gas. FAQPage JSON-LD.
- **Lavori realizzati:** gallery filtered by city.
- **Contatti:** branches and a click-to-load map.
- **Legal pages:** privacy policy, cookie policy, note legali. Content in placeholder files with real structure, final text provided by the client or their consultant.

**Technical SEO**
- `sitemap.ts`: dynamic from the DB, excluding admin/staff, with `lastmod`.
- `robots.ts`.
- Canonical on every page. `metadata` per route (title ≤ 60 chars, description ≤ 155). Open Graph images (generated with `next/og`).
- **301 redirects** from the old WordPress URLs, listed in `docs/SEO_REDIRECTS.md` and configured in `next.config.ts`:
  - `/contatti-indirizzo/` → `/contatti`;
  - `/offerta-hisense-monosplit/` → `/climatizzatori/<slug>`;
  - `/offerta-daikin-monosplit/` → `/climatizzatori/<slug>`;
  - `/offerta-sime-uniqa-revolution/` → `/caldaie/<slug>`;
  - `/offerte-volantino/offerte-climatizzatori/` → `/offerte?categoria=climatizzatori`;
  - `/installazione-assistenza/` → `/assistenza`;
  - `/installazione-assistenza/climatizzatori-mantova/` and `/installazione-assistenza/caldaie-mantova/` → their new equivalents;
  - `/daikin-mantova/` and `/daikin-verona/` → the city pages, with a brand filter;
  - keep `/climatizzatori-mantova/` and `/climatizzatori-verona/` as-is;
  - demo content (`/2026/11/11/hello-world/`, `/tipsandtricks/`, etc.) → **410 Gone**.

  Normalize trailing slashes.
- **Remove PixelYourSite.** If the client wants Meta tracking, implement it through GTM after consent, plus the Conversions API from the server (Phase 7, optional).

**Consent and analytics** (replace Cookiebot with a custom lightweight banner, Italian Garante guidelines)
- First layer with equally prominent "Accetta tutti" / "Rifiuta" / "Personalizza". No cookie wall. Scrolling does not count as consent.
- Categories: necessari, statistici, marketing.
- The choice is stored for 6 months, with a version number and a timestamp, plus a "Preferenze cookie" link in the footer.
- **Google Consent Mode v2** defaults to denied. GTM loads after an explicit choice.
- GA4 events: `generate_lead` (with request_type), `click_to_call`, `click_whatsapp`, `calculator_used`, `form_step`.
- Server-side tagging (sGTM) is optional: document it, implement only if confirmed.

### 9.2 Admin authentication (`/admin/accedi`, follow the 4 auth screens)
- **Supabase Auth** with email + password. Only `profiles.role ∈ {admin, ufficio}` can enter `/admin`. The check is enforced in `middleware.ts` **and** in every server action/query (defense in depth).
- **2FA (TOTP)** with Supabase MFA, **mandatory for `admin`**, optional for `ufficio`. "Trust this device for 30 days" uses a signed, httpOnly cookie bound to the user and the device.
- Password reset through a Supabase email link (30 min), with a custom Italian template sent via Resend SMTP.
- **Lockout:** after 5 failed attempts per email or IP in 15 minutes, show the "Account bloccato" screen for 15 minutes (`auth_attempts` table). The error message must not reveal whether the email exists.
- Turnstile on the login form. Every login, logout and failure goes to `audit_log`.
- Link "Sei un tecnico? Accedi all'app Staff →".

### 9.3 Admin dashboard (`/admin/*`, one screen per design file)
- **Layout:**
  - sidebar following the design (Panoramica, Magazzino, Planning, Interventi, Lead, Offerte, Staff, Impostazioni);
  - top bar with global search (products, customers, interventions #), a branch selector (Tutte / Mantova / Verona) persisted in a cookie, and a notification bell (realtime).
  - Desktop-first, and still usable on a tablet.
- **Panoramica:**
  - KPI cards: disponibili / scorte basse / esauriti, leads today, interventions today (done / total), active promos;
  - an alerts panel;
  - today's timeline by technician (realtime via Supabase Realtime on `intervention_events`);
  - a chart of leads over 30 days by source.
- **Magazzino:**
  - tabs Tutti / Disponibili / Scorte basse / Esauriti; filters category, brand, branch;
  - TanStack table with quantities per branch, threshold, status badge, purchase and sale prices, and a "Visibile sul sito" toggle;
  - actions: **Carico, Scarico, Rettifica, Trasferimento** (modals → `apply_stock_movement` RPC);
  - side drawer with the movement history and a mini chart;
  - **"Lista riordino"**: products where `quantity ≤ min_threshold`, grouped by supplier, with a suggested quantity, exportable as **CSV and PDF**;
  - CRUD for products and suppliers;
  - bulk CSV import for the initial stock.
- **Planning:**
  - week calendar, one column per technician, colored by intervention type;
  - **drag & drop** rescheduling and reassignment (dnd-kit) with conflict detection;
  - a "Nuovo intervento" modal: customer (search or create), address, type, date/time, technician, materials reserved from the stock.
- **Interventi:**
  - tabs Oggi / Programmati / Completati / Con problemi; filters;
  - a drawer with the photos before/after, materials used ("Magazzino aggiornato ✓"), report, signature, review status and event log.
- **Lead:**
  - **Kanban pipeline** (Nuovo → Contattato → Sopralluogo → Preventivo inviato → Vinto / Perso), with a table view toggle;
  - cards show the source/UTM, a photos indicator, and a **"Possibile duplicato" warning with a merge action**;
  - "Converti in intervento" pre-fills the planning modal;
  - stats: conversion rate, average first response time.
- **Offerte:**
  - list plus an edit panel: prices, dates, season, financing fields (**validated: installment ⇒ TAN + TAEG + lender required**), stock guard, homepage toggle;
  - a **live preview of the public card**;
  - the Omnibus reference price is shown read-only;
  - automatic status by date (pg_cron every 15 min plus a check at render time);
  - saving triggers `revalidateTag`.
- **Staff:**
  - team cards and member detail (schedule, interventions this month, **F-gas expiry warning 60 days before**);
  - invite a member (Supabase invite email), change role, deactivate;
  - the **permissions matrix** shown read-only, reflecting the RLS.
- **Impostazioni:**
  - Azienda (legal data, feeding the footer and the JSON-LD), Sedi (addresses, hours, geo);
  - Notifiche (channels, default thresholds), Integrazioni (status of Google Places, Resend, GA4, WhatsApp), Sito (season mode, detrazione config, years of experience and stats shown publicly);
  - Sicurezza e privacy (2FA status, audit log viewer, data retention, **export / delete customer data** to answer GDPR requests).

### 9.4 Staff PWA (`/staff/*`, mobile-first, follow the 6 tecnici screens, including dark mode)
- **Installable PWA**: `manifest.ts` with scope `/staff`, icons and theme color. **Serwist** service worker: offline app shell; today's jobs cached; the closing form queued offline and synced when the connection returns (Background Sync, with a fallback retry when the app opens).
- **Login:** Supabase Auth, role `tecnico` only. Long-lived session ("Ricordami"). If the design shows a PIN, implement it as a local quick-unlock on top of the Supabase session, never as the only factor.
- **Oggi:**
  - greeting, date, progress "X di Y completati";
  - job cards sorted by time: type chip, customer, address, **Chiama** (`tel:`) and **Naviga** (Google Maps deep link with the coordinates), status;
  - Pronto Intervento highlighted;
  - bottom tabs: Oggi · Settimana · Magazzino (read-only stock of the planned materials) · Profilo.
- **Dettaglio intervento:**
  - customer contact (call / WhatsApp), mini static map, office notes;
  - the customer's pre-sopralluogo photos (signed URLs);
  - checklist "Materiale da portare";
  - **status stepper**: Da fare → In viaggio → In corso → Completata, or "Segnala problema" with a note. Each change writes to `intervention_events` and is visible to the admin in realtime.
- **Chiusura intervento:**
  - photos before/after (camera capture, client-side compression);
  - "Materiale utilizzato" with +/- steppers (**the stock is decremented automatically in one transaction when closing**);
  - report, **customer signature** (`signature_pad` → PNG in a private bucket);
  - the checkbox "Invia richiesta recensione Google" is checked by default. It enqueues a job sending an SMS-free channel: an email, or a WhatsApp click-to-chat link the technician can open, with a link to the Google review form for the branch.
  - The close button is disabled until the required fields are valid.
- **Settimana:** a compact week view.
- **Push notifications** (Web Push with VAPID keys stored in env, subscription saved per profile) for a new or updated assignment, especially Pronto Intervento.
- **Data visibility:** technicians **never see purchase prices, margins, other technicians' customers or lead data**. This is enforced by RLS and by the queries, not only hidden in the UI.

### 9.5 Background jobs (worker + pg_cron)
Job `type`s handled by `src/workers/job-worker.ts`:
- `send_email`: Resend, with templates (lead confirmation, admin new-lead, password reset copy, stock alert, review request, F-gas expiry).
- `stock_alert`: email (and/or a WhatsApp deep link in the admin notifications) when a status changes.
- `sync_google_reviews`: daily, Google **Places API (New)** Place Details → `reviews_summary` + `reviews_cache`. Note that the API returns **at most 5 reviews**: display those and link to Google for the rest.
- `offer_status_tick`: every 15 min. Updates the statuses and revalidates the public pages.
- `review_request`, `fgas_expiry_check` (weekly), `purge_old_records` (GDPR retention, daily).
- `revalidate_public`: calls `/api/revalidate` with a secret.

Email deliverability:
- Resend on the company domain (e.g. `noreply@klimaticasrl.it`), with **SPF, DKIM, DMARC** records documented in `docs/RUNBOOK.md`;
- Resend webhooks (bounces) → `/api/webhooks/resend`, with a signature check.

### 9.6 AI features with Gemini (same SDK and patterns as the reference project; **optional**, behind feature flags)
- **Lead triage:**
  - input: the message and the photos of a new lead;
  - output: summary, urgency (`bassa | media | alta`), suggested `request_type`, likely product category;
  - the output is Zod-validated JSON; it goes in `leads.ai_summary` and is shown in the Lead card;
  - it never auto-replies to customers.
- **Report assistant** for technicians: turns short notes into a clean Italian intervention report. The technician must confirm it.
- **City page drafts** (9.1): generated once, stored as `needs_review`, edited and approved by a human.
- Implementation:
  - singleton client, SDK retries disabled, the job queue owns the retries, hard timeout from env;
  - the model id comes from env;
  - token usage is logged;
  - personal data is minimized in prompts (no phone numbers or emails).

### 9.7 Security
- **Headers** (in middleware / `next.config.ts`):
  - strict **CSP with nonces**, allowing only self, Supabase, Turnstile, GTM/GA (after consent), Google Maps (on click);
  - **HSTS** (preload-ready), `X-Frame-Options: DENY` / `frame-ancestors 'none'`, `X-Content-Type-Options`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` (camera allowed only on `/staff`).
- **Rate limiting** in two layers:
  - Cloudflare rules (document them);
  - the app-level Postgres token bucket on forms, auth and upload endpoints.
- **Uploads:** check the MIME type and the magic bytes, enforce the size limits, strip EXIF, use random names. Images are never served from the private buckets without a signed URL.
- **Server actions:** Zod-validate every input, check the role on every call, return typed results (`{ ok: true, data } | { ok: false, error }`), and keep server errors out of client messages.
- **Admin actions** on customers, prices, stock and roles → `audit_log`.
- Run `npm audit` and keep the dependency count minimal.

---

## 10. EXECUTION PLAN (phases with checkpoints)

At the end of **every phase**:
1. Run `npm run typecheck`, `npm run lint`, `npm run test` (and `test:e2e` / Lighthouse when relevant). All must pass.
2. Update the docs (`ARCHITECTURE.md`, `PENDING_CLIENT_DATA.md`, `RUNBOOK.md`).
3. Write a **phase report**:
   - what was done;
   - files created/changed;
   - test and Lighthouse results;
   - deviations from this prompt and why;
   - new placeholders;
   - open questions.
4. **STOP and wait for my "OK"** before starting the next phase.

| Phase | Scope | Acceptance criteria |
|---|---|---|
| **0. Discovery and setup** | Read the design system and every screen (with the base64-stripping script). Read the reference project. Propose the final folder structure, hosting choice and any lib changes. Scaffold Next.js 15 + TS strict + Tailwind v4 + Zod + Supabase clients + env split + logger/retry + Vitest/Playwright + LHCI. Convert the design tokens to `@theme`. | `npm run dev` shows an empty styled page. Env validation works. A token preview page `/dev/tokens` (dev-only) renders all colors and type styles. Written questions list. |
| **1. Database** | All migrations: enums, tables, triggers (updated_at, price history, stock status, offer status), RPCs (`apply_stock_movement`, queue RPCs, rate limit, dedup lookup), views (`public_products`, public stock status), RLS policies, storage buckets and policies, pg_cron schedules. `seed.sql` with realistic **placeholder** data: 2 branches, ~25 products from the current site's offers, 4 technicians, leads, interventions. Generated types. | Migrations run on a fresh project. **RLS tests**: a tecnico cannot read another tecnico's interventions, purchase prices or leads; anon cannot read customers. The stock RPC refuses a negative quantity and is transactional. |
| **2. Design system and UI primitives** | `components/ui/*` from the design (all states: hover, focus, disabled, loading, error), SVG icon sprite, fonts with `next/font`, layout shells (public / admin / staff), dark mode for the staff app. | A dev-only `/dev/ui` gallery shows every component. Axe has no violations. Visual parity with the design screenshots. |
| **3. Public site: core** | Header, footer (legal data from settings), mobile action bar, consent banner + Consent Mode v2, homepage, catalog + filters, product page, offers, season mode, Omnibus and financing display, B2B section. | Homepage Lighthouse mobile ≥ 95 on all 4 categories. DOM < 1.200 nodes. JS < 90 KB. No duplicated cards. Exactly one `priority` image. |
| **4. Conversion and SEO** | Quote form (multi-step, localStorage, photos, libphonenumber, Turnstile, rate limit, dedup, UTM), Pronto Intervento, calculators + comparator, 8 city pages, Chi Siamo, FAQ, Lavori realizzati, Contatti, legal pages, JSON-LD (HVACBusiness, Product/Offer, AggregateRating, FAQPage, BreadcrumbList), sitemap/robots/canonicals, the 301/410 redirect map, OG images. | Rich Results Test passes for each schema type (save the screenshots/JSON in `docs/`). An e2e test submits a lead with photos and sees the confirmation. A duplicate submission is linked, not duplicated. All old URLs return 301/410 correctly. |
| **5. Jobs, email and reviews** | Worker + queue, Resend templates (Italian, responsive), Google Places sync, stock alerts, offer status tick, revalidation, retention purge, graceful degradation. | With Resend down (mocked), the lead is still saved, the job retries and then goes to dead-letter after max attempts. Reviews are cached and shown with one consistent count. |
| **6. Admin** | Auth flow (login, 2FA, reset, lockout, audit), then every admin screen as specified in 9.3, realtime, CSV/PDF export, CSV import, product/offer/staff CRUD, settings, GDPR export/delete. | e2e: admin login with TOTP → create a product → stock carico → offer published → visible on the public site after revalidation → stock set to 0 → "Esaurito" badge shows and the stock-guard offer is hidden. |
| **7. Staff PWA** | Login, Oggi, Dettaglio, Chiusura (photos, materials → stock decrement, signature, review request), Settimana, Web Push, offline queue, install prompt. | e2e (mobile viewport): the technician completes a job, the stock decrements, the admin sees the status change in realtime, the review job is enqueued. The closing form submitted offline syncs once back online. Lighthouse PWA checks pass. |
| **8. AI features (flagged)** | Lead triage, report assistant, city page drafts (9.6). | All features off by default. Outputs Zod-validated. No personal data in prompts. Unit tests with a mocked Gemini client. |
| **9. Hardening and launch** | CSP/HSTS and the other headers, Cloudflare config doc, full a11y audit, Lighthouse CI on the key pages (home, catalog, product, city, preventivo), load test of the lead endpoint (reuse the reference project's load-test approach), backup/restore doc, analytics verification, `RUNBOOK.md` (deploy, env, DNS: SPF/DKIM/DMARC, cron, monitoring, rollback). | All budgets green in CI. securityheaders.com grade A. No console errors. Final report with the list of remaining client data. |

---

## 11. WORKING RULES FOR YOU (the agent)

- **Plan before coding** in each phase: list the files and decisions in 5–15 bullet points, then implement.
- **Small, coherent commits** (Conventional Commits: `feat(stock): ...`, `fix(seo): ...`).
- Prefer **Server Components** and server-side data fetching. A component becomes a Client Component only when it needs interactivity. Keep client bundles tiny on public pages.
- One source of truth for every business number (reviews count, years, stats, legal data): `settings` / DB. **Never duplicate a literal number in JSX.**
- Every money value: integer cents in the DB, formatted with `Intl.NumberFormat('it-IT', { style: 'currency', currency: 'EUR' })`.
- Dates: stored in UTC, displayed in `Europe/Rome`.
- When you remove or replace something from the design (for performance, accessibility or legal reasons), say so in the phase report.
- If a requirement here conflicts with the design files, **this prompt wins for behavior, legal, a11y and performance**, and **the design wins for visuals**. Report the conflict.
- Do not use real customer data. Do not scrape the live site beyond the public product info needed for the seed. Mark that seed data as placeholder.
- Ask me before:
  - adding any paid service or new dependency not listed here;
  - changing the stack;
  - making a legal or tax decision (detrazione rules, financing wording, privacy texts).

---

## 12. DEFINITION OF DONE (whole project)

- [ ] Public site: all pages built, Lighthouse mobile ≥ 95 everywhere (100 SEO), Core Web Vitals within budget, WCAG 2.2 AA.
- [ ] Zero third-party scripts before consent. Consent Mode v2 working. GA4 key events firing.
- [ ] Omnibus reference price and financing disclosures (TAN/TAEG/lender) enforced by the DB and the UI.
- [ ] Footer with full S.r.l. legal data from settings (placeholders until provided).
- [ ] 8 unique city pages + all schema types valid + sitemap/robots/canonicals + 301/410 map.
- [ ] Quote form with photos, localStorage, phone validation, Turnstile, rate limit, dedup, UTM, confirmation emails with graceful degradation.
- [ ] Admin: auth (2FA, lockout, reset), stock per branch with automatic statuses, alerts, reorder list (CSV/PDF), planning drag & drop, interventions, lead Kanban with dedup/merge, offers with auto-expiry and stock guard, staff and permissions, settings, GDPR tools, audit log.
- [ ] Staff PWA: installable, offline closing form, realtime statuses, stock decrement on closing, signature, photos, review request, push notifications, dark mode.
- [ ] RLS fully tested. Security headers grade A. No secrets client-side.
- [ ] Docs: `ARCHITECTURE.md`, `RUNBOOK.md`, `SEO_REDIRECTS.md`, `PENDING_CLIENT_DATA.md` complete.

---

**Start now with Phase 0.** Read the design system and the screens (using the base64-stripping approach), read the reference project, then reply with:
1. your understanding of the project in 10 lines;
2. the proposed final structure and hosting;
3. the token mapping table (design → `@theme`);
4. the list of questions and missing client data.

Do not write application code before I approve Phase 0.
