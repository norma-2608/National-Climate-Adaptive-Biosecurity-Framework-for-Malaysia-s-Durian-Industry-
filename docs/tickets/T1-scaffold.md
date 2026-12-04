# Ticket T1: Scaffold the project and deploy an empty shell

**Status:** In progress. Step 1 (foundations) committed to `main` on 3 Dec 2026; steps 2–6 waiting for package installs. Aligned with ARCHITECTURE v0.5
**Branch:** `t1-scaffold`
**Estimated effort:** about 1 hour
**Risk:** Low
**Depends on:** the empty GitHub repo `durian-biosecurity-dashboard` (no README, licence or `.gitignore` added on GitHub)

## Outcome

A Next.js app that builds, passes its checks and is live on Vercel. It shows the shared title band, the demonstration-data banner, the dashboard title and empty placeholders for the panels that later tickets will fill. No data, risk logic, map or charts yet.

T1 deploys early on purpose: we find hosting problems now, while the app is still tiny (playbook §5).

## Builds (ARCHITECTURE §16)

| File | Note |
| --- | --- |
| `.gitignore` | First commit |
| `brief.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `docs/build-playbook.md` | Copied from the project docs |
| `package.json`, `package-lock.json`, `tsconfig.json`, `next.config.ts`, `eslint.config.mjs` | From `create-next-app` |
| `vitest.config.ts`, `tests/setup.test.ts` | Runner check; `setup.test.ts` is removed in T2 |
| `vercel.json` | `regions: ["sin1"]` |
| `src/app/layout.tsx`, `src/app/page.tsx` (shell), `src/app/globals.css` | |
| `src/app/not-found.tsx`, `src/app/error.tsx` | |
| `src/components/site-header.tsx` | One tab (Risk Dashboard); T13 adds the signed-in user and Sign out; T14 adds Data Map |
| `src/components/demo-data-banner.tsx` | |
| `README.md` | T12 completes it |

Nothing outside this list.

## Scope

### 1. Repository foundations (first commit, before any code)
- `.gitignore` covering `node_modules/`, `.next/`, `.env*`, `.vercel/`, `coverage/` and OS files.
- `brief.md` and `ARCHITECTURE.md` in the root.
- `CLAUDE.md` with the house rules from playbook §3.
- `docs/build-playbook.md`.

### 2. Next.js scaffold
- Create with `create-next-app` (current stable): TypeScript, App Router, Tailwind CSS, ESLint, `src/` directory, `@/*` import alias, npm.
- Confirm `"strict": true` in `tsconfig.json`.
- Confirm production browser source maps are off in `next.config.ts` (the Next.js default; don't turn them on).
- Remove the starter content: sample page, logos and SVGs in `public/`.
- Commit `package-lock.json`.

### 3. Test setup
- Add Vitest with a `vitest.config.ts` that resolves the `@/*` alias. Node environment.
- Add `tests/setup.test.ts`, one minimal test that proves the runner works. T2 removes it.

### 4. Package scripts (brief §14)

| Script | Command |
| --- | --- |
| `dev` | `next dev` |
| `build` | `next build` |
| `start` | `next start` |
| `lint` | ESLint (Next.js config) |
| `test` | `vitest run` (no watch mode) |

### 5. Page shell
- `layout.tsx`: `<html lang="en">`, page title "Durian Biosecurity Dashboard", short description, a readable system or Google font. The layout does **not** render the header; each page does (ARCHITECTURE §4.4, AD-12).
- `site-header.tsx`: a **server component** with a prop `active: "dashboard" | "data-map"`. It renders a forest-green title band reading "DURIAN BIOSECURITY" and a tab list with one tab, **Risk Dashboard** (`/`), built with Next.js `<Link>`. The active tab has `aria-current="page"` and a visible active style. Write it so T14 can add the Data Map tab by adding one entry to a list, and leave room on the right of the band for the user name and Sign out (T13).
- `demo-data-banner.tsx`: a prominent notice reading **"Capstone MVP — Demonstration Data"**, followed by a line saying the data is simulated and is not official DOA or MET Malaysia information. In T1 it is always shown; T5 makes it depend on the `simulated` flags.
- `page.tsx`, in this order (ARCHITECTURE §8):
  1. `<SiteHeader active="dashboard" />`
  2. `<DemoDataBanner />`
  3. Page title "Durian Biosecurity Dashboard" and subtitle "*Phytophthora* spp. climate-adjusted risk, pilot areas"
  4. Labelled placeholder sections: summary, map, selected area, climate trends, risk register, methodology and sources. Each one says plainly that the panel is not built yet (for example, "Risk register: coming soon").
- Neutral background with agricultural green accents (brief §9). No DOA, MET or government logos or crests.

### 6. Error pages
- `not-found.tsx`: friendly 404 with a link back to the dashboard.
- `error.tsx`: plain-language message and a "Try again" button; error details go to the console only, never to the screen.

### 7. Deployment
- `vercel.json` with `"regions": ["sin1"]`.
- Open a pull request from `t1-scaffold`; Vercel builds a preview.
- After review, merge to `main`; Vercel deploys to production.

### 8. README
- One-paragraph description and the "demonstration only" statement.
- Prerequisites (Node.js LTS) and the five commands from brief §14.
- Current status: "T1 complete; data and risk engine not yet built."

## Acceptance criteria

- [ ] `npm ci`, `npm run test`, `npm run lint` and `npm run build` all succeed with no errors.
- [ ] `tsconfig.json` has `"strict": true`.
- [ ] `.gitignore` was in the first commit; no `.env` file or secret is in the repo.
- [ ] The Vercel preview loads over HTTPS on a laptop and a phone.
- [ ] The forest-green title band shows "DURIAN BIOSECURITY" and one tab, Risk Dashboard, marked `aria-current="page"`.
- [ ] The demonstration-data banner is visible without scrolling, on both laptop and phone.
- [ ] All six placeholder sections appear in the order of ARCHITECTURE.md §8.
- [ ] A made-up URL (for example `/xyz`) shows the friendly 404.
- [ ] The browser console shows no errors, and the Vercel build log has no errors.
- [ ] No starter logos, sample content or official branding remain.
- [ ] Only the files in **Builds** were added.
- [ ] The production URL works after the merge to `main`; T1 rows ticked in ARCHITECTURE §16.

## Out of scope for T1

Types, risk config, risk engine, datasets, the map, charts, the register, the Data Map tab, shadcn/ui, and any library beyond Next.js, React, Tailwind, ESLint and Vitest. These belong to T2 onwards.

## Planned commits

1. `chore: add brief, architecture, house rules and .gitignore`
2. `chore: scaffold Next.js app with TypeScript, Tailwind and ESLint`
3. `test: add Vitest with a runner check`
4. `feat: add site header, demonstration-data banner and dashboard shell`
5. `feat: add friendly 404 and error pages`
6. `docs: add README with setup and status; pin Vercel region to sin1`

## Steps only you can do

1. Create the empty GitHub repo `durian-biosecurity-dashboard`.
2. On Vercel, import the repo with the **Next.js** framework preset and no environment variables. Vercel then deploys a preview for each pull request.
3. Check the preview against the acceptance criteria, arrange the review by a different model, and merge.

## Review questions (playbook §10, step 1)

Before building, a fresh chat should be asked: "Read brief.md, ARCHITECTURE.md and this ticket. Find the gaps. Don't write code."
