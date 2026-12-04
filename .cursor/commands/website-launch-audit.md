---
name: website-launch-audit
description: 20-point website launch QA — evidence-based PASS/FAIL/NOT VERIFIED, report, approved fix, recheck. Required before production deploy.
---

# /website-launch-audit

Reusable production-readiness audit for any web project. Verification detail: `.cursor/reference/website-launch-audit.md`. Owners of topic rules stay in place — link them; do not copy.

**Never:** mark PASS from file/component existence alone; fabricate test results; print, copy, or commit secret values (redact like `error-log.mdc`).

## Usage

```
/website-launch-audit              # full audit → write report → present findings
/website-launch-audit fix          # after findings: ask approval, implement, re-verify, update report
/website-launch-audit recheck      # re-verify FAIL / NOT VERIFIED / previously fixed items only
```

## Modes

| Mode | Behavior |
|------|----------|
| *(default)* | Discover → audit all 20 checks → write `docs/website-launch-audit.md` → present summary. No code changes. |
| `fix` | Require a current report (run default first if missing). Present findings in priority order. **Ask approval** before significant changes. Implement only approved items. Re-run affected verification. Update the report with real results. |
| `recheck` | Re-verify items that are `FAIL`, `NOT VERIFIED`, or marked fixed since last run. Leave unchanged `PASS` rows unless the dev asks for a full re-audit. Never invent results. |

## Steps

1. Read `CURSOR.md` → Profile (stack, surfaces, SEO, analytics, Environments, Current phase), Handoff Log. Load map moment: Environments / deploy / P5 ship.
2. **Discover** the target project before scoring anything: framework, backend, hosting, routes/pages, APIs, integrations. Do not assume one stack (static · React/Next · Vue · PHP · Node · Laravel · e-commerce · SaaS · PWA). Record a short discovery summary in the report.
3. Read rules that apply for this project: `seo.mdc` (if SEO on or checks 7–10), `security.mdc`, `testing.mdc`, `validation.mdc`, `icons-states.mdc`, `environments.mdc`, `forms.mdc`, plus Profile SEO / analytics / i18n.
4. Open `.cursor/reference/website-launch-audit.md` and run each of the **20 checks**. For every item gather evidence from source **and**, where possible, rendered/runtime behavior and available automated tools (`/test`, Lighthouse, axe, link checkers, build output). Status must be `PASS`, `FAIL`, or `NOT VERIFIED` with Findings, Evidence, Recommended fix, and Priority.
5. Write or update **`docs/website-launch-audit.md`** using the report template in the reference file.
6. Present findings to the dev: totals, Critical + High list, overall readiness. Recommend fixes Critical → High → Medium → Low.
7. **Overall production readiness:** `not ready` if any **Critical** security or functional `FAIL` remains. Do not declare ready with open Critical failures.
8. If mode is `fix` or `recheck`, continue per Modes above. After `fix`, append an AI Handoff Log row when significant changes landed.
9. P5: when the audit has no Critical `FAIL`, the shared box **P5.5** in `implementation-phases.mdc` may be checked. Production deploy (`/deploy production`) requires this report with no Critical `FAIL`.

## Per-item result shape

```
### N. <title>
- Status: PASS | FAIL | NOT VERIFIED
- Findings: <what was observed>
- Evidence: <file path, URL, test output, or source reference — no secrets>
- Recommended fix: <concrete action, or "none">
- Priority: Critical | High | Medium | Low
```

## Policy handling

- **Profile SEO = `off`:** checks **7, 8, 10** → `PASS` with evidence `Profile SEO=off; not required per seo.mdc`. Still audit **9** (favicon) and **11** (alt text).
- **Surface = `mobile` only:** web-only items (cookie banner UI, public sitemap/robots, etc.) → `NOT VERIFIED` with surface reason. Critical security checks still apply.
- **Missing tooling or no runtime/URL access:** `NOT VERIFIED` + how to verify later. Never fake a `PASS`.
- **Staging:** expect `noindex` / analytics off per `environments.mdc`; do not treat staging `noindex` as a production SEO failure.

## Checklist index (detail in reference)

**Legal & privacy:** 1 Privacy policy · 2 Terms · 3 Cookie banner / consent  
**Security:** 4 Secrets not on frontend · 5 Force HTTPS · 6 Spam protection  
**SEO & discoverability:** 7 Meta title/description · 8 OG/Twitter · 9 Favicon · 10 Sitemap + robots · 11 Image alt  
**Performance:** 12 Image optimization · 13 Loading speed  
**Accessibility & responsiveness:** 14 Color contrast · 15 Mobile responsiveness  
**Functionality & UX:** 16 Custom 404 · 17 Broken links · 18 Form validation (client + server)  
**Analytics & conversion:** 19 Analytics · 20 Clear primary CTA  

## Do Not

- PASS on presence of a file, route stub, or component without verifying content/behavior
- Fabricate test or Lighthouse results; mark unresolved issues completed
- Expose secret values in chat, the report, or commits
- Auto-fix without explicit approval (`fix` mode)
- Deploy or approve production while Critical audit failures remain (`restrictions.mdc`, `/deploy`)
- Duplicate full `seo` / `security` / `testing` rule text here — reference those files
