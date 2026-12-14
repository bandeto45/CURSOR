# CURSOR.md — Project Brain

> Purpose: the single source of truth for **any AI** (Claude, Kimi, Grok, Gemini, Copilot, Cursor…) working on this project — one or several AIs. Files are the shared memory; chat is not. Fallbacks for tools without rules/commands/hooks: `.cursor/rules/multi-ai.mdc`.

**Signature (every decision, every AI):** **Ask → Recommend → Decide → Write → Confirm** — one Recommended option, written to its file at once. Full format: `.cursor/rules/format.mdc`.

---

## 1. Install (AI must follow)

Triggers: user says install / setup / copy this pack, Profile still has `TBD`, or `/project-intake` · `/install-cursor-pack`.

1. **Place files** — `cp CURSOR.md AGENTS.md CLAUDE.md /path/to/project/ && cp -R .cursor /path/to/project/`, then `bash .cursor/adapters/sync-ai-adapters.sh`. Skip if already in place.
2. **Stop before feature coding** while Profile is `TBD`.
3. **Run the intake (§2)** one topic at a time. For each topic: **Ask** → **Recommend** (`REC-…` block) → **Decide** → **Write** to its file immediately → **Confirm** in 2–4 lines. "You decide" = take the Recommended option.
4. **Generate the plan files** in order: `concept-domain.mdc` → `route-layouts.mdc` → `phase-plan.mdc`. Set Current phase `P1`.
5. **Confirm install complete** (checklist below), append the first **AI Handoff Log** row.
6. **Show the Getting Started guide** (`reference/usage-guide.md`, short version, in the dev's language): what to do next for the Current phase, the shortcuts (`.?`), and the top token-saving tips. Offer to save it as `docs/USING-THE-PACK.md` (`/guide save`). It is optional advice — then continue with the dev's build request.

### Install complete when
- [ ] Profile has no `TBD` (except items the dev deferred)
- [ ] `concept-domain.mdc` filled (features `F`, entities `T`, roles, rules)
- [ ] Design is **set**, not pending: `frontend-design/SKILL.md` names the style, palette, type, and icon (no `TBD`, no “AI will recommend”). Tailwind theme matches it
- [ ] Layout is **set**: strategy recorded; every route in `route-layouts.mdc` has its pattern and Style — mobile · tablet · desktop. No “recommend later”
- [ ] Wireframes are **set**: every v1 route has a diagram in `reference/wireframes/<group>.md` (structure, sections, photo, icon, button, menu)
- [ ] `phase-plan.mdc` filled (endpoints `E`, units `U` for P1–P5)
- [ ] Proposal package drafted from `.cursor/templates/` (deck, Letter-size React document, guide skeleton) and reviewed by the dev — may finish inside P1
- [ ] Environments + deploy method chosen; live env path confirmed: **GitHub Environments/Secrets** (`/deploy setup`)
- [ ] Pointer files generated; Handoff Log started; default rules untouched
- [ ] Getting Started guide shown (`/guide`); dev knows the resume prompt and the token tips

---

## 2. Intake

Ask **one topic at a time**, in this order — details, questions, and what the AI recommends for each: `.cursor/reference/intake.md` (read it during install only).
**1** Concept · **2** Stack (+ frontend flavor, surface, backend) · **3** Layout · **4** Design · **5** Forms & UI · **6** Data (+ migration tool) · **7** SEO · **8** Proposal (P1) · **9** Environments & deploy · **10** Delivery.
Locked defaults are confirmed, not negotiated (`restrictions.mdc`).

---

## 3. Project Profile

> Install in progress while any row is `TBD`. All later work follows these values.

| Field | Value |
|-------|--------|
| **Project name** | TBD |
| **One-line pitch** | TBD |
| **Roles** | TBD |
| **Stack — Frontend / Backend / Database / Auth** | TBD / TBD / TBD / TBD |
| **Migration tool** | TBD — tool + `db:new/up/down/status/seed` mapping |
| **Clients / surfaces** | `web` \| `mobile` \| `web + mobile` (one project; `web + mobile` → `layout`) |
| **Frontend flavor** | `react` \| `native` (plain HTML/CSS/JS + Tailwind) |
| **Proposal deck** | `react` only (`proposal.mdc`) — not HTML, not a native deck |
| **Layout strategy** | `normal` \| `layout` \| `auto` — one codebase; `mobile` and `web + mobile` are always `layout` (`layout-strategy.mdc`) |
| **Layout resolved** | TBD — `normal` \| `layout` \| `mixed` + 1-line reason |
| **Design direction** | TBD — name + mood + who chose (`design-direction.mdc`) |
| **Theme / Typography** | TBD (from the approved direction → Tailwind theme) |
| **Icons** | `material` \| `fontawesome` \| `flaticon` \| `sf-symbols` \| `lottie` — installer choice, or AI-recommended from the concept when blank (`icons-states.mdc`) |
| **SEO** | `off` \| `on` (Schema.org required when `on`) |
| **i18n / analytics / testing** | TBD |
| **Current phase** | `P1` \| `P2` \| `P3` \| `P4` \| `P5` \| `done` (default after install: `P1`) |
| **Guide tips** | `on` \| `off` — when `on`, the AI ends each phase (`/phase-exit`) with a one-line "suggested next prompt" |
| **Environments** | `local+production` \| `local+staging+production` (`environments.mdc`) |
| **Deploy method** | `ftp` \| `ssh` |
| **Live env** | **GitHub Environments + Secrets** (per environment) — `.env`, FTP/SSH, DB, API/app hosts |
| **v1 in / out of scope** | TBD / TBD |

Locked, not asked: CSS = **Tailwind**; UX = simplified, easy to use, eye-comfortable (`ui-styling.mdc`).

---

## 4. Phases (what to implement: `implementation-phases.mdc` · functions under each item: `phase-plan.mdc`)

| Phase | Name | Build |
|-------|------|-------|
| **P1** | Foundation | Concept lock, design + layouts approved, tokens, skeleton, migrations/seeds, phase plan, **proposal package (deck · Letter document · guide)** |
| **P2** | Mock UI | Every route to its layout block on mocks; forms + client validation |
| **P3** | API | Endpoint by endpoint; server validation + authz; UI stays on mocks |
| **P4** | Integration | UI ↔ API feature by feature; mocks removed |
| **P5** | Cleanup & ship | Dead code, docs, regression, security/perf, website launch audit, deploy checklist |

One phase at a time. Each phase ends with `/phase-exit`: code review, find gaps, fix them, then the dev says **exit OK**. The next phase does not start until that gate is **passed**.

---

## 5. AI Handoff Log

Read at session start; append one row at session end. Do not reverse another AI's `APPROVED` decision unless the dev asks.

| Date | AI / tool | Phase | What changed | Open / next |
|------|-----------|-------|--------------|-------------|
| 2026-10-10 | Cursor | pack | Admin rule: Letter-size reports (sales, members, orders, transactions, others), graphs, custom calendar (year · month · day) | — |
| 2026-10-10 | Cursor | pack | Admin is a CMS: CRUD on records and content (pages, posts, media, site settings) | — |
| 2026-10-10 | Cursor | pack | FAB + infinite-scroll specs; loader guide (skeleton, button, top bar, progress, splash) in `icons-states.mdc` | — |
| 2026-10-10 | Cursor | pack | Icon choices: Material, Font Awesome, Flaticon, SF Symbols, Lottie; AI recommends one from the concept when install leaves it blank | — |
| 2026-10-11 | Cursor | pack | One work base: `phase-plan.mdc`. `implementation-phases.mdc` is rules only; `reference/phases/` is an install seed | — |
| 2026-10-11 | Cursor | pack | Implementation list is back in `implementation-phases.mdc` (P1–P5 checkboxes). `phase-plan.mdc` only splits each item into functions | — |
| 2026-10-11 | Cursor | pack | Every phase exit is review → find gaps → fix → pass. Next phase stays closed until the dev says exit OK | — |
| 2026-10-11 | Cursor | pack | Proposal presentation is React only. HTML and native decks are not allowed | — |
| 2026-10-24 | Claude | pack | Token-efficiency audit: fixed corrupted backend/security glob JSON; removed the duplicate scoped/onDemand glob metadata from `settings.json` (single source = each rule's own frontmatter + CURSOR.md §6/§7); scoped `ui-styling`/`ui-components`/`transitions`/`project-structure` globs to `src/app/components/pages/routes` instead of every `*.js`/`*.css` file (keeps config files from pulling in UI rules). Kept backend/security/testing multi-language globs generic per dev's choice | — |
| 2026-10-24 | Claude | pack | Follow-up audit: narrowed `backend.mdc`/`security.mdc` globs to `**/*.php` (dev revisited the earlier "keep generic" call, now explicit React+PHP+Tailwind+MySQL scope); added a jump-to-heading hint for `implementation-phases.mdc` in §6 load map. Declined: dropping prisma/alembic from `database.mdc`, adding a PHP pattern to `testing.mdc` — dev did not approve those two | — |
| 2026-10-24 | Claude | pack | Dev correction: the proposal document is the React `/proposal` route at Letter size — not a shipped `.pdf`. Removed `proposal.pdf` as a required output/artifact from `proposal.mdc`, `implementation-phases.mdc` (P1.7a + exit gate), `CURSOR.md` install checklist, and the stale `project-structure.mdc` folder tree. The in-app "Print / Save as PDF" button stays — that's an optional export for whoever views the page, not a build deliverable | — |
| 2026-11-29 | Cursor | pack | Added "Borders & accent indicators" to `ui-styling.mdc` and a global ban in `restrictions.mdc`: no thick single-side border on rounded containers; use an inset `before:` accent bar (2–4px, 70–80% length, inner-facing rounded ends, token colors). Live sample: `component.html` | — |
| 2026-11-30 | Cursor | pack | Added "Nested radius (concentric corners)" to `ui-styling.mdc`: inner radius = outer − padding; accent-level and clipping rules for parent/child cards; nested sample (2b) in `component.html` | — |
| 2026-11-30 | Cursor | pack | Added "Content inside a rounded card" to `ui-styling.mdc`: buttons, inputs, images, list rows, segmented groups use the same inner-radius formula; pills exempt; flush images take the card corners; sample 2c in `component.html` | — |
| 2026-12-03 | Cursor | pack | Added `/website-launch-audit` (20-point launch QA + `reference/website-launch-audit.md`); P5.5 gate; production deploy blocked on Critical FAIL; pointers in seo/security/testing/environments/restrictions | — |
| 2026-12-11 | Cursor | pack | Token audit (context-engineering): always-on ~31KB; frontend glob stack can auto-attach ~6 rules (~38KB) on any `src/**` edit — seo/error-log globs widest; design-direction 318 lines install catalog; handoff log growing in always-on brain. Fixes pending | Confirm which REC-token fixes to apply |
| 2026-12-11 | Cursor | pack | REC-token-1 **A accepted**: narrowed `seo` globs to layout/head/meta/sitemap/seo/JsonLd; narrowed `error-log` globs to error-console template + ErrorConsole/debug-panel paths; removed edit-time globs from `project-structure` (Load map / P1 + new route/shell only). Updated §6/§7 | Optional later: B handoff archive · C slim design-direction |
| 2026-12-14 | Cursor | pack | REC-scope-1 **accepted**: admin media library optional (not default); pages/posts/site settings stay; member/record photos = file/camera upload only, never URL/path paste. REC-design-1 **accepted**: chips/badges/status labels/counts hug content, short only, never full-width; long copy ≠ chip. Updated `admin`, `concept-domain`, `forms`, `validation`, `intake`, `restrictions`, `ui-styling`, `ui-components`, lists/actions/media/implementation/wireframes, README | — |

---

## 6. Load map (token-lean: read only what the moment needs)

**Always on:** this file · `format.mdc` · `restrictions.mdc` · `multi-ai.mdc` · `shortcuts.mdc`. Everything else is read **on demand** — never load the whole `.cursor/`.

| Moment | Read |
|--------|------|
| **Dev asks how to use it / tips** | `reference/usage-guide.md` (`/guide`) |
| **Every session** | Profile · Handoff Log · the current phase's checkboxes in **`implementation-phases.mdc`** (what is implemented — jump to its `## P<n>` heading, not the whole file) · `phase-plan.mdc` only for the functions under the open checkbox |
| **Phase exit** | Checkboxes in `implementation-phases.mdc` · `/phase-exit` |
| **Intake / P1** | `reference/intake.md` · `concept-domain` · `design-direction` · `layout-strategy` (+ `reference/layout-patterns.md`) · `route-layouts` · `project-structure` (Load map only — no edit-time globs) · `database` (+ `reference/migrations.md`) · `proposal` (+ `templates/`) |
| **P2 building a screen** | its `R-nn` block in `route-layouts` · its wireframe (`reference/wireframes/<group>.md`, grammar: `reference/wireframe-patterns.md`) · `ui-styling` · `ui-components` §1b + `reference/components/implementation.md` + the group file of the components it uses · `forms` · `icons-states` · `transitions` · `validation` (client) · `project-structure` only when adding a route/shell |
| **P3 API** | `backend` · `database` · `security` · `validation` (server) · `testing` · `error-log` (debug envelope, `/health`) |
| **P4 integration** | `backend` · `validation` · `testing` + the P2 files for the screen being wired |
| **Environments / deploy / P5 ship** | `environments` · `/deploy` · `templates/ci/` · `testing` · `security` · `seo` (if on — also auto on head/meta/sitemap/layout/seo paths) · `/website-launch-audit` · `reference/website-launch-audit.md` (P5.5 before production) |
| **Debugging / error popup / broken UI or API** | `error-log` (+ `templates/error-console/`; globs only on console/debug-panel files, not every UI edit) |
| **A reference is given** | `references` |

**Read project files by ID, not whole:** find `R-07`, `F-03`, `E-12`, `T-02`, `U-041` in `route-layouts` / `concept-domain` / `phase-plan` and read just that block or row.

---

## 7. Rule map (the only index — each topic lives in exactly one file)

| Kind | File | Owns |
|------|------|------|
| Format | `format.mdc` | Signature: flow, Recommendation Block, file anatomy, IDs, statuses |
| Global | `restrictions.mdc` | Every hard ban (single list) |
| Global | `multi-ai.mdc` | Any-AI operation, handoff, fallbacks |
| Global | `shortcuts.mdc` | Prompt shortcuts (`.b .e .fix .go` …) and any-language input (aliases: `reference/shortcuts-i18n.md`) |
| Global | `references.mdc` | Using references without leaving traces |
| Dev tool | `error-log.mdc` | Error console: toggle, popup for UI · API · status errors, redaction, backend debug envelope, `/health` |
| Ops | `environments.mdc` | local · staging · production, GitHub Environments/Secrets, branches, promotion, FTP/SSH |
| Design | `design-direction.mdc` | AI-recommended look; comfort + return-worthy rules |
| Design | `layout-strategy.mdc` | normal / layout / auto; breakpoints (patterns: `reference/layout-patterns.md`; wireframes: `reference/wireframe-patterns.md` + `reference/wireframes/`) |
| Structure | `project-structure.mdc` | Ready folders/shells per surface (web · mobile · web + mobile); React or native flavor; route folder pattern — **Load map only** (no edit-time globs) |
| Deliverable | `proposal.mdc` | P1 proposal deck (React only), Letter-size document, guide |
| UI | `ui-styling.mdc` | Tailwind system, shared components, motion, frontend conventions |
| UI | `ui-components.mdc` | Component catalog + Component Spec + customization contract. Finished behavior: `reference/components/implementation.md` |
| UI | `transitions.mdc` | Page/element transitions: push/pop, sheets, gestures, tokens, reduced motion, per-route map |
| UI | `forms.mdc` | Custom form controls + patterns |
| UI | `admin.mdc` | Admin CMS + CRUD, Letter-size reports, graphs, year/month/day calendar — when an admin or staff role exists |
| UI | `icons-states.mdc` | Icon system; 404/error/empty; skeleton; lazy load |
| Logic | `validation.mdc` | Client + server validation |
| Logic | `database.mdc` | Migration contract (any stack) + schema quality; tools in `reference/migrations.md` |
| Logic | `implementation-phases.mdc` | **What gets implemented** — P1–P5 checkboxes. P2 one box per route, P3 one per endpoint, P4 and P5 one per feature. Check a box when that slice is done |
| Scoped | `backend.mdc` · `security.mdc` · `testing.mdc` · `seo.mdc` · `error-log.mdc` | Apply to matching files (`globs`) — keep SEO/error-log paths narrow (not every UI file) |
| **Project (AI-filled)** | `concept-domain.mdc` · `route-layouts.mdc` · `phase-plan.mdc` · `skills/frontend-design/SKILL.md` | This project's decisions. `phase-plan.mdc` is the function split under each P-item, not a second implementation list |

Other: `.cursor/commands/` (`/install-cursor-pack`, `/project-intake`, `/guide`, `/phase-exit`, `/pr-review`, `/fix-issue`, `/deploy`, `/website-launch-audit`, `/test`, `/lint`) · `.cursor/agents/` (review, debug, test, docs, security, refactor personas) · `.cursor/hooks/` (pre-commit, lint-on-save) · `.cursor/reference/` (on-demand detail: components, layout patterns, migrations, website-launch-audit) · `.cursor/templates/` (deck-react, proposal-doc, guide, ci, error-console) · `.cursor/adapters/sync-ai-adapters.sh` (pointer files) · `.cursor/adapters/help.sh` (token-free shortcuts/commands/tips in a terminal) · `.cursor/settings.json` (metadata, globs, flags).

---

## 8. Live environments

Values live in **GitHub Environments → Secrets** (`staging`, `production`), never git: same key names, different values — FTP/SSH · database · `APP_URL` · `API_BASE_URL` · `CORS_ORIGINS` · app keys. Every new key: `.env.example` + secret in **each** environment + workflow wiring. Model: `.cursor/rules/environments.mdc` · execution: `/deploy` · workflows: `.cursor/templates/ci/`.

Bans: `restrictions.mdc`.
