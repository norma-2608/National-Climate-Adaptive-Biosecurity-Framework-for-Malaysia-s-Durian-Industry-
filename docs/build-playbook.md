# Build Playbook: Durian Biosecurity Dashboard

**This playbook applies the practices in *Build With Me* (Eizaz Azhar, 2026) to `brief.md`.**

`brief.md` is still the source of truth for scope and stack. `ARCHITECTURE.md` says how the parts fit together and, in §16, which ticket builds each file. This file covers only how we build and in what order. Where the book assumes things we don't have (payments, or a database for our own data), I've marked that part N/A rather than add it to the project. Sign-in was added on 4 December 2026 (scope-change-002), so the book's Neon and sign-in practices now apply to T13.

**Order of authority:** brief → ARCHITECTURE → this ticket table → individual ticket files. A lower document never overrides a higher one.

---

## 1. What we take from the book, and what we leave out

| Book practice | Section | Our use |
| --- | --- | --- |
| One-page brief with an Out list that gives a reason for each item | 1.1 | Keep — reasons in §2 |
| "Let's discuss approach" before any code | 1.3 | Keep — first house rule |
| House-rules file (CLAUDE.md/AGENTS.md) | 1.4 | Keep — see §3 |
| Draw the system on one page; keep the parts few | 2.1 | Keep — see §4 |
| Boring, widely used stack | 2.3 | Keep the brief's stack (the book lists Next.js as "also fine") |
| Git branch → PR → Vercel preview → merge | 2.6, 4.11 | Keep |
| Pin the Vercel region close to users (sin1) | 2.7 | Keep (minor: the site is mostly static) |
| Neon, Drizzle, migrations, transactions | Step 3 | **Partly**: Neon is used for accounts only (T13, brief §19). No Drizzle or migrations of our own: dashboard data stays local JSON |
| Sign-in, roles, hashing | 3.6–3.7 | **Sign-in: keep** (T13), using Neon's managed service, so we never handle password hashing ourselves. **Roles: N/A** (roadmap, brief §15) |
| Payments, Stripe | 4.8 | **N/A** |
| Blast radius; destructive steps rehearsed on a copy | 4.2 | Keep |
| Definition of done | 4.3 | Keep — adapted in §6 |
| Security checklist | 4.4 | Keep the items that apply — §7 |
| Small tickets, reviewed before they're built | 4.6 | Keep — §5 |
| Review by a **different model** | 4.7 | Keep (gate) |
| Small commits that explain why | 4.9 | Keep |
| Consequence vs scaffolding; five gates | 4.10 | Keep — adapted in §8 |
| Smoke test + UAT with one real user | 4.12 | Keep — §9 |
| Logs, no silent failures | 4.13 | Keep |

## 2. Brief additions (approved 3 December 2026)

These follow the book's brief template (1.1). They don't change the scope.

**Purpose, for a real person:** "A state DOA plant-protection officer in Pahang planning next month's *Phytophthora* surveillance visits across Raub and Bentong." **Success:** without opening another file, that officer can say which pilot area to visit first, and why.

**User stories:**
- As a DOA officer, I can see how many areas fall into each risk class, so that I know the overall picture at a glance.
- As a DOA officer, I can select an area on the map or in the filter, so that I can review its climate, disease and farm information together.
- As a DOA officer, I can see which factors drove an area's score, so that I can explain and defend a surveillance decision.
- As a DOA officer, I can read an indicative action for each area, so that I can prioritise field assessments.
- As a reviewer (MET Malaysia or a researcher), I can see each dataset's source and period and whether it is simulated, so that I don't mistake demonstration data for official records.
- As any user, I see "Unassessed" when an input is missing, so that missing data is never presented as low risk.
- As a grower, I can find which agency holds the information I need, so that I know where to ask (Data Map, brief §18).
- As the project owner, I can make sure only invited people see the dashboard, so that the demonstration shows how a national system would control access (brief §19).

**Reasons and revisit triggers for the Out list (brief §15):**
- Live agency integration: no data-sharing agreement yet. Revisit after DOA/MET authorisation (1-year roadmap).
- Roles, per-user data and audit logs: every signed-in user sees the same demonstration data. Revisit when the app holds real, restricted records. (Sign-in itself was brought into scope on 4 December 2026 to demonstrate access control; brief §19.)
- Agentic AI/early warning: the risk model isn't validated yet. Revisit after expert review of the weights.
- Validated prediction: we have no calibration data. Revisit when historical outbreak records are available.

## 3. House rules (save as `CLAUDE.md` in the repo root; keep it under 10 lines)

```markdown
# House rules: Durian Biosecurity Dashboard
- Read brief.md, then ARCHITECTURE.md. Anything in "Out of Scope" stays out.
- Discuss the approach and wait for my OK before writing code. One ticket per branch; build only the files the ticket's "Builds" section lists.
- Never invent official records, scientific thresholds or validated findings. Every dataset carries source, period and `simulated: true|false`.
- Missing data stays `null` and gives "Unassessed". Never substitute 0.
- Risk scores come only from `src/lib/risk-engine.ts`; weights and thresholds live only in `src/lib/risk-config.ts`. Components never compute risk.
- If the ticket needs a design change, stop and ask: ARCHITECTURE.md is updated first. Don't add a library, database, API key, auth or AI service without asking.
- Before saying "done": `npm run test`, `npm run lint` and `npm run build` all pass.
- Explain each change in plain English before committing; no grower-identifiable data in the repo.
```

## 4. System on one page

```text
Browser (DOA officer)
   │  HTTPS
   ▼
Vercel (Next.js, region sin1) ── static JSON in src/data (bundled at build)
   │
   ├─ sign-in, sessions ─► Neon (Singapore): accounts only (from T13)
   └─ map tiles ─► OpenStreetMap tile server (attribution required, no key)
GitHub ── push ──► Vercel (preview per PR, production on merge to main)
```

There are four arrows. The only database holds accounts, the only secrets are the sign-in variables, and the only server route is the sign-in handler supplied by Neon. Per the book (2.1), every arrow we add is a new place to fail, so we add one only when we can say what it's for. The Neon arrow is for access control (brief §19).

## 5. Tickets (the app works after every one)

Most tickets take about an hour. T4 and T5 are larger (about 1.5–2 hours each) because they hold the data and the wiring every panel depends on; splitting them would leave the app half-connected between tickets.

Each ticket file in `tickets/` has a **Builds** section copied from ARCHITECTURE §16. Ticket files are written in full one or two tickets ahead of the build, not all at once, because later tickets depend on the data shape settled in T4.

| # | Outcome | Builds (ARCHITECTURE §16) | Key acceptance criteria | Risk |
| --- | --- | --- | --- | --- |
| T1 | Scaffold, then deploy an empty shell | Config files, `layout`, `page` (shell), `site-header` (one tab), `demo-data-banner`, `not-found`, `error`, `globals.css`, README, `vercel.json` | Next.js App Router, TS strict, Tailwind, Vitest, ESLint; five npm scripts; title band; banner; six placeholders; first Vercel deploy live | Low |
| T2 | Risk types + `risk-config.ts` | `types/index.ts` (risk types), `risk-config.ts`, `risk-config.test.ts` | Weights sum to 1.0 (a test proves it); thresholds 40/70 ordered; an action for every class; config is the only place these live | Low |
| T3 | Risk engine (pure function) | `risk-engine.ts`, `risk-engine.test.ts` | Score 0 and 100; 39.99→Low, 40→Moderate, 69.99→Moderate, 70→High; missing→Unassessed; out-of-range/NaN/Infinity→Unassessed (invalid); classified from the **unrounded** score; engine returns contributions and **never rounds** | **Scientific credibility** |
| T4 | Synthetic datasets + validation | The five dataset JSON files including **`risk-factors.json`**, `data-validation.ts`, dataset types, `data-validation.test.ts` | Metadata (source, period, simulated) on every file; locations verified with a recorded source; one area deliberately missing an input; bad rows rejected and reported; nulls never become 0; **build fails** on missing `meta` or unknown location ID | **Data honesty** |
| T5 | Data pipeline, shared selection and overview | `load-data.ts`, `format.ts`, `dashboard.tsx`, `location-filter.tsx`, `risk-badge.tsx`, `summary-cards.tsx`; colour tokens; `page.tsx` wired | One engine run feeds everything; selecting in the filter sets the shared selection; cards show count, distribution, disease, period from engine output; RiskBadge = colour **plus** text; scores shown to 1 d.p. via `format.ts` only | Medium (largest ticket) |
| T6 | Risk register table | `risk-register.tsx` | Columns as in brief §5.4; RiskBadge; selecting a row sets the shared selection; keyboard accessible; real `<table>` | Low |
| T7 | GIS map | `risk-map.tsx`; adds Leaflet | Client-side only (no SSR error); markers coloured by class, with text and accessible names; clicking a marker sets the shared selection; OSM attribution visible; a failed map leaves the rest of the page working | Medium (SSR) |
| T8 | Selected-area panel + consistency check | `selected-area-panel.tsx`, `factor-breakdown.tsx` | Shows the selected area's score, class and factor contributions; prompt when nothing is selected; Unassessed shows which inputs are missing; manual check that filter, map, register and panel agree for all 5 areas | Consistency |
| T9 | Climate charts | `climate-chart.tsx`; adds Recharts | Rainfall, RH and temperature with units and dates for the selected area; gaps shown as gaps, not zeros | Data honesty |
| T10 | Recommendations + methodology panel | `recommendations.tsx`, `methodology-panel.tsx` | Action derived from the classification; weights read from `risk-config.ts`; sources, periods, simulated flags and limitations visible; **validation report displayed**; the "70.0 but Moderate" rounding note | Credibility |
| T11 | Polish | No new files | Empty/error states, mobile layout, focus order, no console errors | Low |
| T12 | Docs + release | `docs/methodology.md`; README completed | Methodology, setup, limitations and deploy documented; smoke test passed; UAT with one person. **The MVP is complete here.** | Low |
| T13 | Sign-in (Neon) | `middleware.ts`, `sign-in/page.tsx`, `api/auth/[...path]/route.ts`, `auth.ts`, `auth-paths.ts`, `user-menu.tsx`, `auth-paths.test.ts`, `.env.example`; user + Sign out in `site-header`; adds the Neon SDK | Signed-out visitors sent to sign-in on every page; invited test account signs in and out; no self-registration; no secret in the repo, client bundle or logs; previews use a separate Neon branch; privacy note | **Secrets, privacy** |
| T14 | Data Map page | `data-map/page.tsx`, `data-map.tsx`, `sources.json` (entries "To verify"); Data Map tab in `site-header` | `/data-map` route; `sources.json` typed and validated at build; keyword search and **category filter only**; empty state; keyboard accessible | Low |
| T15 | Verify directory entries | `sources.json` updated | Each contact and link checked against the agency's official website; `lastVerified` recorded; anything not verifiable stays "To verify". **Research may start any time** and is recorded in a project note; it goes into `sources.json` only after T14 | **Data honesty** |
| T16 | *Optional* scenario control | Nothing until designed | **Blocked** until a design decision is recorded in ARCHITECTURE §4.5; only after T1–T15 pass; never overwrites baseline data | Scope creep |

T1 deploys early on purpose: the book's "test where it will run" lesson (4.13). If time runs short, T14–T16 move to the roadmap without affecting the MVP's acceptance criteria. T13 (sign-in) is the first priority after T12.

## 6. Definition of done (per ticket)

1. It does what the ticket says, and you saw it work in the browser (the Vercel preview).
2. Tests cover the main path and at least one failure path (risk tickets: every boundary).
3. Data is validated when loaded; missing values show as missing.
4. Errors give the user plain words and give the console/logs the detail. No empty `catch {}`.
5. No secrets and no grower-identifiable data.
6. A **different model** reviewed the diff against the ticket, and every finding was fixed or answered.
7. Small commits, each with a clear message that says why.
8. Only the files in the ticket's **Builds** section were created; the ARCHITECTURE §16 row is ticked.

## 7. Security checklist, trimmed to what applies here

- [ ] No `.env` or secret in the repo; `.gitignore` is in place before the first commit. `.env.example` holds variable names only.
- [ ] No grower names, farm addresses or exact farm coordinates. District reference points only.
- [ ] Production browser source maps are off (Next.js default; confirm).
- [ ] The only server route is the Neon SDK's sign-in handler. We add no route that accepts our own form data; if one is ever added, validate it on the server.
- [ ] (T13) Sign-in secrets live only in Vercel and `.env.local`; nothing secret is prefixed `NEXT_PUBLIC_`; secrets never appear in logs or error screens.
- [ ] (T13) Self-registration is off; the sign-in page has no sign-up link.
- [ ] (T13) Previews use a separate Neon branch and test accounts, never production accounts.
- [ ] (T13) Session cookies are the SDK's secure defaults (HTTP-only, secure); we don't weaken them.
- [ ] (T13) Personal data is limited to invited users' email and name; a privacy note says so.
- [ ] Error screens show no stack traces or file paths.
- [ ] Map tiles come from a provider whose licence allows this use, with attribution.
- [ ] Dependencies are stable versions with the lockfile committed; no packages installed from unknown sources.

## 8. Our gates (the book's "consequence vs scaffolding" test)

The book's five gates are Money, Secrets, Production, Deletes and Review. For this project, Money is N/A. Secrets is empty until T13 and real from T13 onwards. Our real consequences are **credibility** ones, so we add two gates that are specific to the project:

- **GATE · Data honesty**: simulated data is always labelled, and nothing is ever attributed to DOA or MET Malaysia without authorisation.
- **GATE · Scientific claims**: the weights and thresholds are presented as demonstration assumptions, and the UI never calls the score a probability or forecast.
- **GATE · Secrets** (from T13): no secret in the repo, the client bundle, logs or screenshots; previews never touch production accounts. A leaked secret is rotated in Neon and Vercel before anything else.
- **GATE · Production**: merging to `main` is the deploy. Merge only after the preview smoke test and the review.
- **GATE · Deletes**: before any delete, overwrite or bulk edit, say "Let's discuss approach" and name what changes, what could be lost and how to undo it.
- **GATE · Review**: the builder never reviews itself. Give a fresh chat on a different model the raw diff and the ticket.

## 9. Smoke test (run on every preview, ~10 minutes)

1. The URL loads over https on a phone and a laptop, and the demo-data banner is visible.
2. Each of the 5 districts can be selected; the map, register, charts and recommendation all agree.
3. The deliberately incomplete area shows **Unassessed** (grey + text), not a score.
4. Methodology, sources, dates and units are visible.
5. A made-up URL shows a friendly 404.
6. The browser console shows no errors; the Vercel build log is clean.
7. (From T13) A signed-out visit to `/` goes to sign-in; a test account signs in and out; there is no way to create an account.

Steps 2–4 and 7 apply once the relevant tickets are merged; earlier previews check what exists.

**UAT:** one person who fits the user (ideally a DOA officer or an agronomist), given the task "Decide which area to survey first and explain why." Watch where they hesitate.

## 10. Workflow per ticket

1. **Ticket review**: in a fresh chat, ask it to "Read brief.md, ARCHITECTURE.md and this ticket. Find the gaps. Don't write code."
2. **Build**: on a new branch, give the agent "Build this ticket only. Let's discuss approach." Then build step 1 and stop.
3. **Design change?** If the build needs anything ARCHITECTURE.md doesn't say, stop. Update ARCHITECTURE.md, log the decision in its §15, then continue.
4. **Check it yourself**: run it locally or on the Vercel preview against the acceptance criteria.
5. **Code review**: a different model gets the ticket and the full diff, with "List problems by severity: data honesty, correctness, accessibility, style. File, line, fix. Do not praise."
6. **Fix → re-review → merge** (merging deploys to production). Tick the ticket's rows in ARCHITECTURE §16.
7. Start a new chat when the current one gets long; this playbook, ARCHITECTURE.md and `brief.md` carry the context.
