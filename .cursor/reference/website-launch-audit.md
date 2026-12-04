# Website launch audit — verification detail

> On-demand. Invoked by `/website-launch-audit`. Do not load unless auditing or fixing launch readiness. Topic owners: `seo.mdc`, `security.mdc`, `testing.mdc`, `validation.mdc`, `icons-states.mdc`, `environments.mdc`, `forms.mdc`.

## Evidence rules

1. Inspect **source** and, where possible, **rendered/runtime** behavior (local, staging, or production URL).
2. Run available automated checks (`/test`, project lint, Lighthouse, axe, link crawlers, build analyzers). Record command + outcome — never invent numbers.
3. **Never PASS** because a file, route, or component exists. Content, wiring, and behavior must be confirmed.
4. **Never** print or copy secret values. Name the key / file only; redact like `error-log.mdc`.
5. If a check cannot be completed → `NOT VERIFIED` + how to finish it. Do not fail the whole audit for one blocked check unless it is Critical and evidence of failure exists.

## Stack discovery (run first)

Record in the report:

| Field | How to find (examples — use what exists) |
|-------|------------------------------------------|
| Framework / frontend | `package.json`, `composer.json`, `next.config.*`, `vite.config.*`, `nuxt.config.*`, `angular.json`, plain `index.html` |
| Backend | API folders, Laravel/Symfony, Express/Fastify, PHP entrypoints, serverless functions |
| Hosting / deploy | `.github/workflows/`, Profile Deploy method, host config, `vercel.json`, `netlify.toml`, Docker |
| Routes / pages | `route-layouts.mdc`, app router / pages dir, `routes/*`, PHP views, sitemap candidates |
| APIs | `phase-plan` `E-nn`, OpenAPI, `/api/*`, controllers |
| Integrations | analytics, payments, email, maps, auth providers (from env **names** in `.env.example`, not values) |

Do not assume one architecture. Prefer Profile + discovery over defaults.

---

## The 20 checks

Default Priority = suggested priority when Status is `FAIL`. Adjust with Findings when severity differs.

### LEGAL & PRIVACY

#### 1. Privacy policy page
- **Default priority:** High
- **Owners:** product legal copy; routes in `route-layouts` / CMS pages
- **Verify:** Public route or linked page with real privacy content (not lorem/`{{placeholder}}`). Footer/nav or signup flow links to it. For apps that collect PII, policy must match actual data practices at a high level (do not invent legal text — flag missing client-approved copy).
- **Evidence examples:** route path + file; live URL; link from footer; content sample (non-sensitive).
- **Fail when:** no page, broken link, empty/placeholder-only body on a site that collects data.
- **PASS by policy:** none (always required when the product has users, forms, analytics, or cookies). Marketing-only static with zero collection → still prefer a short policy; if none, FAIL or High with fix “add privacy page”.

#### 2. Terms and conditions page
- **Default priority:** High
- **Verify:** Public terms page with real content; linked where accounts, purchases, or subscriptions exist.
- **Evidence:** route + file or URL; entry points that should link to terms.
- **Fail when:** required by concept (accounts/payments) and missing or placeholder-only.

#### 3. Cookie banner and consent management
- **Default priority:** High
- **Owners:** Banner pattern in `reference/components/actions.md`; analytics off on staging (`environments.mdc`)
- **Verify:** If non-essential cookies/trackers/storage are used: consent UI before setting them; preference persistence; link to privacy. Inspect network/storage after first visit with consent declined.
- **Evidence:** component path; consent gate in code; runtime observation (banner shown; tracker blocked until accept).
- **NOT VERIFIED:** mobile-only surface with no web cookie UI — note surface. No third-party trackers and only essential cookies → PASS with evidence “essential-only; no banner required”.
- **Fail when:** analytics/marketing scripts run before consent on web.

### SECURITY

#### 4. API keys and secrets must not be exposed on the frontend
- **Default priority:** Critical
- **Owners:** `security.mdc`, `/deploy`, `restrictions.mdc`
- **Verify:** Scan client bundles and source for private keys, `.env` values committed, `sk_live`, DB passwords, JWT secrets. Public prefixes only where intended (`NEXT_PUBLIC_*`, `VITE_*` for non-secret config). Client must not embed server secrets. Check `.gitignore` covers `.env`.
- **Evidence:** file paths / pattern matches (redacted); build artifact grep summary; CI secret-scan if present.
- **Fail when:** any private secret in client source, committed env, or shipped bundle.
- **Do not:** paste the secret into the report.

#### 5. Force HTTPS
- **Default priority:** Critical
- **Owners:** `environments.mdc`, host/CDN, `/deploy` checklist
- **Verify:** Production (and staging if public) redirects HTTP→HTTPS; HSTS if configured; no mixed-content assets on critical pages. Check host panel, CDN SSL mode, app `APP_URL` https, middleware redirects.
- **Evidence:** redirect test URL; host/CDN setting name (not credentials); security header sample.
- **NOT VERIFIED:** no deploy URL yet — state “verify on first staging/production URL”.
- **Fail when:** production serves the app over plain HTTP without redirect.

#### 6. Spam protection
- **Default priority:** High
- **Verify:** Public forms (contact, signup, comment, checkout guest fields) have rate limiting, CAPTCHA/Turnstile/hCaptcha, honeypot, or equivalent server-side abuse controls. Auth endpoints rate-limited (`security.mdc`).
- **Evidence:** middleware/service paths; provider env **names**; test that rapid submit is throttled or challenged.
- **Fail when:** open public POST with no abuse control on a spam-prone form.
- **NOT VERIFIED:** no public forms — PASS with evidence “no public write forms”.

### SEO & DISCOVERABILITY

#### 7. Meta title and description
- **Default priority:** High (when SEO on)
- **Owners:** `seo.mdc`
- **Verify:** Unique `<title>` and meta description on public routes; not empty defaults; sensible length.
- **Policy:** Profile SEO=`off` → **PASS** with evidence `Profile SEO=off; not required per seo.mdc`.
- **Fail when:** SEO on and public pages share empty/generic titles or missing descriptions.

#### 8. Social preview image (Open Graph / Twitter)
- **Default priority:** Medium (High for marketing/share-heavy sites)
- **Owners:** `seo.mdc`
- **Verify:** `og:title` / `og:image` / Twitter card tags; image resolves (absolute URL); reasonable dimensions.
- **Policy:** SEO=`off` → **PASS** per policy (same evidence as check 7).
- **Fail when:** SEO on and shareable pages lack OG image or image 404s.

#### 9. Favicon
- **Default priority:** Medium
- **Verify:** Favicon linked in HTML head; file(s) present and served (`favicon.ico`, SVG, apple-touch-icon as used). Always audit even if SEO off.
- **Evidence:** head link + asset path; HTTP 200 on asset.
- **Fail when:** missing link or 404 asset on primary entry pages.

#### 10. Sitemap.xml and robots.txt
- **Default priority:** High (when SEO on)
- **Owners:** `seo.mdc`, `environments.mdc` (staging always noindex)
- **Verify:** `robots.txt` reachable; production allows intended paths; sitemap linked or present listing public URLs. Staging must disallow/noindex — that is PASS for staging, not a production SEO fail.
- **Policy:** SEO=`off` → **PASS** with evidence `Profile SEO=off; not required per seo.mdc`.
- **Evidence:** URLs or generated route handlers (`app/robots.ts`, `public/robots.txt`, Laravel routes, etc.).
- **Fail when:** SEO on and production missing both, or robots blocks the whole site unintentionally.

#### 11. Image alt text
- **Default priority:** High
- **Verify:** Meaningful `alt` on content images; decorative images empty alt; no “image1” spam. Sample key marketing and product pages; spot-check components.
- **Evidence:** sample file:line or axe/lighthouse a11y findings.
- **Fail when:** many content images lack alt on critical pages.

### PERFORMANCE

#### 12. Image compression and optimization
- **Default priority:** Medium
- **Verify:** Modern formats where stack supports (WebP/AVIF), responsive `srcset`/sizes or framework Image component, no multi‑MB heroes in repo, lazy loading for below-fold (`icons-states.mdc`).
- **Evidence:** asset sizes; Image component usage; Lighthouse opportunities if run.
- **Fail when:** uncompressed multi‑MB images shipped on LCP candidates.

#### 13. Website loading speed
- **Default priority:** High
- **Verify:** Run Lighthouse/PageSpeed or project perf script when URL available; note LCP/INP/CLS or lab equivalents. Bundle budget from P5 feature pass if recorded. Without a URL/tool → `NOT VERIFIED`.
- **Evidence:** tool name + scores/metrics (real output); or build chunk sizes.
- **Fail when:** measured LCP/perf clearly broken for the primary landing route (document thresholds used).

### ACCESSIBILITY & RESPONSIVENESS

#### 14. Color contrast
- **Default priority:** High
- **Owners:** `ui-styling.mdc`, design tokens; ban harsh pure black on pure white abuse in `restrictions.mdc`
- **Verify:** Text/UI contrast on primary screens (axe, contrast checkers, or manual token check). Focus states visible.
- **Evidence:** tool report or token pairs checked.
- **Fail when:** primary text/buttons fail WCAG AA against their backgrounds.

#### 15. Mobile responsiveness and functionality
- **Default priority:** High
- **Owners:** `route-layouts.mdc`, layout strategy
- **Verify:** Critical flows at mobile · tablet · desktop per route layouts. No horizontal overflow on main breakpoints; tap targets usable; menus work.
- **Evidence:** viewport checks; screenshots notes; layout block IDs reviewed.
- **Fail when:** primary CTA or nav unusable on mobile width.

### FUNCTIONALITY & USER EXPERIENCE

#### 16. Custom 404 page
- **Default priority:** High
- **Owners:** `icons-states.mdc` (required shared 404)
- **Verify:** Catch-all route or host 404 serves branded not-found UI (not bare server default). Recovery link home/search.
- **Evidence:** route file; request to unknown path returns custom page.
- **Fail when:** unknown path shows default server/host 404 only.

#### 17. Broken link detection
- **Default priority:** High
- **Verify:** Crawl main nav, footer, and critical CTAs (manual or link checker). API docs links optional.
- **Evidence:** list of checked URLs + failures; tool output summary.
- **Fail when:** nav/footer/critical CTA links 404 or error.
- **NOT VERIFIED:** no runnable crawler and no staging URL — sample in-repo `href`s at minimum; mark remaining NOT VERIFIED.

#### 18. Form validation (client and server)
- **Default priority:** Critical (for auth, payment, PII writes); High otherwise
- **Owners:** `validation.mdc`, `forms.mdc`, `testing.mdc`
- **Verify:** Client validation UX present; **server** validates every write/auth endpoint (never client-only). Tests or manual: empty required, bad format → 422/field errors; happy path works.
- **Evidence:** validator paths; test names/results; request/response status (no PII).
- **Fail when:** write endpoint trusts client-only checks, or critical forms have no server validation.

### ANALYTICS & CONVERSION

#### 19. Analytics implementation and tracking verification
- **Default priority:** Medium
- **Owners:** Profile → analytics; staging analytics off (`environments.mdc`)
- **Verify:** If Profile expects analytics: provider wired, env-based IDs, production events fire (page view or one key conversion) without exposing secrets. Staging should keep analytics off or use a separate property.
- **Evidence:** integration file; env **names**; network beacon on production/staging as appropriate (redact IDs if sensitive).
- **PASS:** Profile analytics deferred/off and no trackers shipped.
- **Fail when:** Profile requires analytics but none wired, or production broken; or staging leaks production analytics contrary to env rules.

#### 20. Clear primary call to action
- **Default priority:** High
- **Verify:** Landing and key conversion pages have one obvious primary CTA matching the concept; not buried by competing actions. Aligns with route layouts / design direction.
- **Evidence:** route + CTA copy/selector; first-viewport description.
- **Fail when:** primary action unclear or missing on the main entry route.

---

## Priority guide

| Priority | Meaning |
|----------|---------|
| Critical | Blocks production (secrets exposure, no HTTPS, auth/PII forms without server validation, equivalent) |
| High | Must fix before or immediately after launch |
| Medium | Should fix in launch window |
| Low | Nice-to-have / polish |

**Overall readiness:** `ready` only when there are **zero Critical FAIL**. High failures should be triaged before launch; they do not by themselves flip readiness if the report explicitly lists them as accepted risk **and** the dev approved — but Critical never does.

---

## Report template

Write the live report to **`docs/website-launch-audit.md`** (create `docs/` if needed). Replace placeholders; keep English.

```markdown
# Website launch audit

> Status: DRAFT | COMPLETE
> Date: <YYYY-MM-DD>
> Environment: local | staging | production | <URL>
> Auditor: <AI/tool>
> Command: /website-launch-audit | fix | recheck

## Discovery

| Field | Value |
|-------|--------|
| Framework / frontend | |
| Backend | |
| Hosting / deploy | |
| Surfaces | web | mobile | web + mobile |
| SEO (Profile) | on | off |
| Analytics (Profile) | |
| Routes / pages (summary) | |
| APIs / integrations (summary) | |

## Summary

| Metric | Count |
|--------|------:|
| Total checks | 20 |
| Passed | |
| Failed | |
| Not verified | |
| Critical FAIL | |
| High FAIL | |

**Overall production readiness:** ready | not ready — <one-line reason>

### Critical and high-priority findings
- …

## Checks

### 1. Privacy policy page
- Status: PASS | FAIL | NOT VERIFIED
- Findings:
- Evidence:
- Recommended fix:
- Priority: Critical | High | Medium | Low

### 2. Terms and conditions page
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 3. Cookie banner and consent management
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 4. API keys and secrets not exposed on the frontend
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 5. Force HTTPS
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 6. Spam protection
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 7. Meta title and description
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 8. Social preview image (Open Graph / Twitter)
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 9. Favicon
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 10. Sitemap.xml and robots.txt
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 11. Image alt text
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 12. Image compression and optimization
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 13. Website loading speed
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 14. Color contrast
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 15. Mobile responsiveness and functionality
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 16. Custom 404 page
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 17. Broken link detection
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 18. Form validation (client and server)
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 19. Analytics implementation and tracking verification
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

### 20. Clear primary call to action
- Status:
- Findings:
- Evidence:
- Recommended fix:
- Priority:

## Remediation log

| Date | Items | Change | Re-verify result |
|------|-------|--------|------------------|
| | | | |
```
