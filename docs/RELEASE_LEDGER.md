# LinkResan — Public Release Ledger

> Canonical public repository: `LinkResan/LinkResan`
>
> Canonical Production source: `AmirMotefaker/LinkResan-Production` (private)
>
> This ledger records public-safe product milestones only. It intentionally excludes proprietary source code, credentials, customer data, database URLs, migration SQL, private deployment topology, gateway secrets and internal operational evidence.

## Current synchronization status

Public product truth in this repository is synchronized through **2026-12-14**.

## 2026-12-14 — Web v7.31.0 fixes live, mobile v7.21.4 store rollout & Play-clean bundle

### Public-safe release summary
- AI product page (/products/ai) got a full graphic redesign — animated hero, interactive AI Slug demo, smart-slug anatomy infographic — and the competitor comparison pages were refreshed with the v7.30 four-plan feature matrix (v7.31.0).
- Site-wide language switching now works on every page (the فارسی/EN switcher reaches all product, compare, pricing, knowledge, auth, legal, bio and changelog pages, Persian and English); the AI page headline typography bug was fixed (v7.31.0).
- Contact page map now renders inside Iran: the blocked Google Maps embed was replaced with OpenStreetMap plus office GeoCoordinates/PostalAddress structured data (v7.31.0).
- AI page SEO/GEO upgraded for 2026 methods — SoftwareApplication + Speakable structured data, robots directives, keyword-anchored internal links, llms.txt update — and the Status dashboard keyword matrix grew from 5 to 14 link-shortener keywords applied across site metadata (v7.31.0).
- Mobile apps v7.21.4 (build 72014) store rollout: Cafe Bazaar users upgrading from v7.21.3 now receive the human-readable Persian server error messages documented in v7.30.1; Android and iOS are version-locked at 7.21.4 (v7.31.1).
- Google Play bundle rebuilt store-clean: the AAB is produced from the INTERNET-only store flavor with no REQUEST_INSTALL_PACKAGES and no self-update code, enforced by a new CI bundle guard; the previous github-flavor AAB (which carried the in-app installer) is retired (v7.31.1).
- Showcase snapshot refreshed: README latest-changes rows (v7.31.0, v7.31.1), mobile download links v7.21.4 (direct APK, Play AAB, iOS simulator build), status.json latestVersion v7.31.1.

### Confidentiality boundary
Frontend implementation, entitlement-catalog internals, store signing keys, keystore material and operational evidence remain private. No customer data, no gateway credentials, no deployment topology is included.

## 2026-12-13 — Plan-based capabilities, effective-plan truth & CRM payment visibility

### Public-safe release summary
- Server-side plan gating now enforces the public pricing comparison exactly: smart-link routing rules (1 / 5 / unlimited by plan), top-links analytics with per-link drill-down, statistics CSV/XLSX export and device/OS/browser analytics dimensions (v7.30.0).
- Effective-plan truth: the real subscription plan is now shown in the dashboard, login and CRM; active subscribers are no longer reported as "free" (v7.30.0).
- CRM payment visibility: payment search across all accounts by email, name, Zarinpal authority, RefID or plan key, plus a Zarinpal reconciliation action for gateway-verified payments stuck pending locally (v7.30.0).
- Persian-digit email tolerance: registration canonicalizes Persian/Arabic-Indic digits; login and CRM search match both forms (v7.30.0).
- Mobile apps v7.21.3: human-readable Persian server error messages instead of technical codes; Cafe Bazaar distribution live (v7.30.1).
- Showcase snapshot refreshed: README latest-changes table (v7.28.0 – v7.30.1), plan-based product-status rows, mobile download links, and the roadmap "active development wave" (founder-ordered, 2026-12-01 review).

### Confidentiality boundary
Entitlement-catalog implementation, CRM internals, reconciliation tooling details, customer records and operational evidence remain private.

## 2026-11-22 — CI reliability, knowledge cadence & Release Center integrity

### Public-safe release summary
- Frontend quality gate restored; production `main` became buildable again after a source-formatting defect introduced on 2026-09-30 was corrected through the PR pipeline.
- GitHub Actions consumption optimized; CI reliability restored on the free tier.
- Knowledge publishing cadence restored with a new founder-reviewed Persian guide (custom domains / branded short links).
- Release Center received verified backfill entries (1405/06/30, 1405/07/08, 1405/09/01).
- Merge-only discipline enforced: all changes to `main` land through Pull Requests with green CI.

### Confidentiality boundary
Private implementation details, incident internals and infrastructure identifiers remain private.

## 2026-09-06 — CRM360 analytics & Bio traffic

### Public-safe release summary
- Completed real analytics visibility in CRM360.
- Added Bio traffic tracking.
- Production database migration was applied with site health verified before and after the migration.

### Confidentiality boundary
The migration SQL, database identifiers, customer-level records, admin implementation and operational evidence remain private.

---

## 2026-09-05 — CRM360 resources, original QR and Bio lookup

### Public-safe release summary
- Improved CRM360 visibility into user link resources.
- Added deterministic original QR preview/download support.
- Added case-insensitive Bio slug lookup.

### Confidentiality boundary
Internal CRM queries, authorization implementation, customer identifiers and storage details remain private.

---

## 2026-09-04 — Analytics Pro P0 & Smart Links knowledge

### Public-safe release summary
- Released Analytics Pro P0 after exact-head Preview validation.
- Published the Smart Links routing guide after Preview QA, CI and public/knowledge guards.

### Confidentiality boundary
Production telemetry internals, private analytics implementation and deployment evidence remain private.

---

## 2026-09-03 — SEO/GEO foundation & Knowledge intelligence refresh

### Public-safe release summary
- Established canonical SEO/GEO entity and schema foundations.
- Enriched structured data on product landing surfaces.
- Published indexable comparison surfaces for major URL-management alternatives.
- Published a QR campaign tracking guide.
- Refreshed analytics intelligence content covering UTM, referrer, conversion and period-comparison concepts.
- Enforced Knowledge freshness guardrails.

### Confidentiality boundary
Internal ranking research, automation credentials, private content-generation configuration and operational logs remain private.

---

## 2026-08-25 — Android delivery pipeline

### Public-safe release summary
- Added a GitHub-based Android APK build workflow to the private Production delivery pipeline.

### Status
Native/mobile delivery remains **Preview / Partial** publicly until the complete mobile release gate is satisfied.

### Confidentiality boundary
Signing material, credentials, CI secrets and private distribution configuration remain private.

---

## 2026-08-24 — Usage intelligence & Knowledge hardening

### Public-safe release summary
- Added server-authoritative usage meters.
- Added a read-only usage dashboard.
- Hardened the multi-stage Knowledge planner.
- Expanded curated research coverage.

### Confidentiality boundary
Usage enforcement internals, private analytics queries, provider credentials and automation internals remain private.

---

## 2026-08-22 — Growth, product landing and Preview-origin hardening

### Public-safe release summary
- Redesigned product landing pages around server-rendered Product Truth, canonical metadata, sitemap coverage and conversion-focused internal linking.
- Added privacy-safe activation funnel instrumentation.
- Added support for explicitly approved Preview origins under strict CORS controls.

### Confidentiality boundary
Private growth-event transport, infrastructure origins, environment configuration and runtime security implementation remain private.

---


## 2026-11-22 — Reliability, security and analytics refresh

### Public-safe release summary
- Security hardening implemented for all public responses: HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy and a conservative first-party Content-Security-Policy (activates with the next production deploy).
- Real HTTP 404 contract for unknown, expired and exhausted short-link codes — no soft-404 fallback to the homepage (SEO fix, regression-proofed with tests).
- Analytics Pro delivered end-to-end on the source-of-truth mainline: top links and per-link drilldown, conversion endpoints and UI, period comparison with decision insights, Persian localization and percent-share readability.
- Smart Links routing foundation delivered: device/country routing rules with dashboard management and safe fallback.
- Autonomous Knowledge Engine recovered: daily publication contract (score threshold, weekly ceiling, fail-closed daily target), self-hosted zero-cost runner, and a research recall fallback that unblocks the editorial planner.
- Isolated Cloudflare workers.dev preview lane with fail-safe credential detection (production deploy path unchanged).
- Persian branding contract enforced in CI (Persian digits, founder branding guards).
- GitHub Actions cost optimization and free-tier reliability restoration.

### Confidentiality boundary
Implementation details, infrastructure topology, environment configuration, admin/CRM internals and all operational data remain private in the canonical Production repository.

---
## 2026-08-20 — CRM360 public-safe milestone

### Public-safe release summary
- CRM360 founder/customer intelligence surface became available as a sanitized, read-only administrative capability.
- Public showcase synchronization was moved to the `LinkResan` GitHub organization.

### Confidentiality boundary
CRM implementation, customer data and private operational detail remain private.

---

## 2026-08-19 — Official GitHub brand presence

### Public-safe release summary
- Established the public showcase security boundary.
- Added product, brand, architecture, developer, FAQ and roadmap documentation.
- Added fail-closed public snapshot controls.
- Preserved Production as the private canonical source.

---

## 2026-08-13 — Production-grade Zarinpal monetization closure

### Public-safe release summary
- Server-authoritative payment plan/amount selection.
- Idempotent checkout and verification lifecycle.
- Verified-payment subscription activation and renewal.
- Durable billing ledger and reconciliation contracts.
- Payment visibility in administrative CRM surfaces.

### Confidentiality boundary
Merchant credentials, Authority/RefID values, tokens, database URLs, account identifiers and payment operational evidence remain private.

---

## Historical public releases

The public repository also contains earlier historical tags/releases such as `v7.7.0`, `v7.8.0`, `v7.9.0`, the monetization closure release and `v1.0.0-public-showcase`.

Some historical Production releases (`v7.10.0`–`v7.13.0`) were restored as documentation backfill in the private repository and are represented publicly through release-history documentation rather than by exposing the proprietary implementation.

## Release publication policy

Every future meaningful Production release should update the public record through:

`Production milestone → public-safe sanitization → Issue → Branch → Commits → Pull Request → Review → Merge → public release/tag when supported`

A public release note must never include:
- secrets, credentials or tokens;
- customer/user data or identifiers;
- database URLs, migration SQL or private schema evidence;
- private infrastructure topology;
- payment-provider credentials or transaction identifiers;
- internal admin implementation details that weaken the security boundary.

For the current verified product state, see the root `README.md` and `docs/RELEASE_HISTORY_2026-09.md`.