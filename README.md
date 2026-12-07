# cybercheck-login

**What it is:** the original CyberCheck business platform and the **GCR admin console**. It is 62 static HTML pages plus vanilla JS, with no build step and no `package.json`, served from Vercel, plus a few Vercel serverless functions. **What it does:** `admin.html` is a single page of about 1.5 MB for managing Gulf Coast Radar entities. It covers entities and their editor, site sections, claims, events, specials, ads, SEO, CSV bulk import, AI chat and organizer, RAG reindex, and Trip Swipe. The other pages are business-owner tools and public pages: dashboards, menu editors, booking, waivers, QR redirects, a song-request "live" page, an availability widget, automations and an app store. Everything calls `https://gcr-api-clean.vercel.app`. **Status:** working legacy. The last feature work was 2026-08-02. On 2026-11-17 the Supabase anon JWT was replaced with a publishable key. `Admin-dashboard-main` and `Dashboards-users-` are the designated replacements.

## Where it fits

This is the CyberCheck / GCR operator and owner front end, from before the Ghost box. Its backend is `gcr-api-clean`, which this repo, `gcr-unified` and the API itself all treat as the live host. Its pages manage the GCR entity data (businesses, hours, specials, events, happy hours) that the GCR visitor guide and the Ghost voice concierge read. It also has a WhatsApp Business connect flow (Meta app) and the "Wavegent" generated page per business.

## How it works

1. **Admin login.**
   - `login.html` posts to `https://gcr-api-clean.vercel.app/api/admin/login` and stores the JWT as `localStorage.cc_admin_token`.
   - `admin.html` hides itself until `GET /api/admin/gcr/claims` succeeds with that token and the role is `admin`; otherwise it redirects to login.
   - `API_BASE` comes from `window.GCR_ADMIN_API`, falling back to `https://gcr-api-clean.vercel.app`. Set `window.GCR_ADMIN_API` to point at a local API.
2. **GCR editing.** The admin panels (`showPage('<id>')`) call these endpoints with `Authorization: Bearer`:
   - `/api/admin/gcr/entities/:id` (GET, PUT, PATCH for photos, hours and happy hour)
   - `/api/admin/gcr/events/:id`, `/api/admin/gcr/specials/:id`, `/api/admin/gcr/sections/:id/*`
   - `/api/admin/gcr/upload-image` (to the Supabase `entity-media` bucket) and `/api/admin/gcr/import-csv`

   The entity editor tabs are Info, Hours, Photos (URL only), Tags, Features, Content, Sections, Pages and Wavegent. `CLAUDE.md` documents all of this in detail.
3. **Owner and public pages.** These use `js/cc.js` (the shared client, also pointed at `gcr-api-clean`) and `js/supabase-client.js` (now a publishable key). `vercel.json` rewrites short URLs to them:

   | Short URL | Page |
   |---|---|
   | `/p/:slug` | `biz.html` |
   | `/book/:slug/:app` | `book.html` |
   | `/waiver/:slug` | `waiver.html` |
   | `/manage/:id` | `manage.html` |
   | `/live/:slug` | `song-request.html` |
   | `/daily/:slug` | `menu-update.html` |
   | `/q/:code` | `q.html` (QR redirect) |
   | `/widget/:slug` | `widget.html` (embeddable availability calendar) |
   | `/wavegent/:slug` | serverless `api/wavegent/[slug].js` |

4. **Serverless functions** (`api/`):
   - `wavegent/[slug].js` builds a business page config from GCR entity data.
   - `whatsapp/exchange-token`, `send`, `status` and `disconnect` handle WhatsApp Business through the Meta Graph API, with tokens stored in Supabase (`migrations/whatsapp-business.sql`).
5. **App store.**
   - `apps/*.json`: 68 app manifests (booking variants for boat, charter, class, dolphin, lodging and photographer; menu, ordering, loyalty, waitlist, waivers, QR redirect, song request, tip jar, rides, OAuth connectors and more), plus `_categories.json` and `_presets.json`.
   - `js/app-registry.js` loads them for `app-store.html` and `installed-apps.html`.
   - `integrations/` holds 16 embed pages for open-source tools: Alf.io, Castopod, Easy!Appointments, Frappe, Open Food Network, Open Loyalty, Rallly and others.

## What's inside

| Path | Contents |
|---|---|
| `admin.html` | GCR admin single-page app (about 1.5 MB, inline scripts). |
| Other root `*.html` (61) | Admin dashboard and pricing, business and customer dashboards (charter, restaurant, Beachside Circle Boats), menu editors (light and dark, popup, setup, update), restaurant and profile editors, card builder, booking and BookPro, claim business, app store and installed apps, automations (builder, setup, templates, workflow logs), connection manager, onboarding (and onboarding links), GCR entity manager, photo repair, sales, industries, SQL setup, demo pages. |
| `js/` (102) | Page modules: bookings (including Stripe refunds), availability, blackout dates, calendar and sync, contacts, menu CRUD, events (AI photo scan), reviews, waivers, SMS automations and more, plus `cc.js`, `api-client.js` (legacy, `localhost:3000`) and `app-registry.js`. |
| `apps/` (69) | App manifests (JSON). |
| `integrations/` (16) | Embeds for third-party open-source apps. |
| `api/` (5) | Vercel functions: `wavegent/[slug].js` and `whatsapp/*.js`. |
| `public/` (15), `tabs/` (12), `css/` (3), `images/` | Public pages, dashboard tab partials, styles and images. |
| `migrations/` | `blackout-dates.sql`, `whatsapp-business.sql`. |
| `tools/` | `code-audit.sh`, `js-error-finder.sh`, `link-checker.sh`, `run-all.sh` and `seed-database.js`. |
| `config.js`, `shared-data.js` | Multi-tenant `USER_CONFIG` and `BUSINESS_MAP` (one hard-coded business), and the shared data store. |
| `vercel.json` | Rewrites (above) and no-cache headers. |
| `CLAUDE.md` | A detailed developer guide to `admin.html`: panels, editor tabs, auth flow, API endpoints, JS files, known stubs. |
| `GCR_DATA_FLOW.md`, `ADMIN_EDIT_CAPABILITIES.md`, `MENU_SYSTEMS_COMPARISON.md` | Data flow, what the admin can edit, and a comparison of the menu systems. |
| `robots.txt` | |

## Run / deploy

```bash
npx serve .          # or: python3 -m http.server 8080 — start at login.html
```

Deploy by pushing to Vercel as-is (`vercel.json`; no build).

Env var names (serverless functions only): `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `META_APP_ID`, `META_APP_SECRET`. Page config is hard-coded: `API_BASE`, plus the Supabase URL and publishable key in `js/supabase-client.js`. `tools/run-all.sh` runs the static audits. There are no tests, and nothing was run here.

## Last month

- **2026-11-11** `95848f2`: README added (docs only).
- **2026-11-17** `c14e9cd` (PR #18, from `chore/publishable-key`): replaced the legacy Supabase anon JWT with the new Supabase **publishable key** in `js/supabase-client.js`, `gcr-entity-manager.html` and `onboarding-links.html`.

The last feature merges before that were in July and August 2026:
- the QR Tracker scan-URL fallback for the new 302 redirect
- phone number and signup channel in the tourist admin
- App Manager and raw-data paste fixes
- full admin coverage (Profile, Access, Daily, facts, landmarks)
- the availability widget

There are 24 other branches. Most are merged or abandoned `claude/*` feature branches, plus `gcr-live-data`, `feature/square-payment`, `ai-overlay-staging` and `docs/readme-accuracy-2026-11-02`. Check them before deleting.

## Gaps and risks

- **Size and maintainability.** `admin.html` is about 1.5 MB of inline HTML and JS.
- **Stubs and dead code** (per `CLAUDE.md`):
  - `js/admin-businesses.js` is a stub.
  - `js/admin-dashboard.js` uses `Math.random()` mock data.
  - `js/csv-import-manager.js` is not loaded by any page.
  - The Coupons panel is partial.
  - Photos can be added by URL only; there is no upload in the Photos tab.
- **Hard-coded values.**
  - The API host `gcr-api-clean.vercel.app` is written into many files.
  - `BUSINESS_MAP` holds one fixed site UUID.
  - `js/api-client.js` defaults to `localhost:3000`.
- **Keys.** Supabase publishable keys (public by design) are in `js/supabase-client.js`, `gcr-entity-manager.html` and `onboarding-links.html`. The `sk-ant-...` in `admin.html` is an input placeholder. No service keys or other secrets were found in the tree. The serverless functions read theirs from env.
- **Duplication.** Many `js/` modules also exist in `circle-boats-main-`, `cybercheck-backend` and `check-mate-`.
- **Branch sprawl.** There are 24 non-default branches.
