# Scope change 002: Sign-in with invited accounts

**Date approved:** 4 December 2026
**Approved by:** Norma (project owner)
**Affects:** `brief.md` (§4, §15, adds §19), `ARCHITECTURE.md` (§2, §3, §4.6, §7, §9, §11, §12, AD-14, AD-15, §14, §15, §16), `build-playbook.md` (§1, §2, §5, §7, §8), tickets (renumbered from T13)

## Summary

The dashboard gains **sign-in**. Only invited, signed-in users can see it. This demonstrates the access control a national biosecurity system would need, without changing how risk is calculated.

This is **option A, gate access only**, chosen from four options:

| Option | Content | Decision |
| --- | --- | --- |
| A. Gate access | Sign-in, sign-out, every page protected | **In the MVP** |
| B. Personalise | Saved areas, notes, preferences | Roadmap |
| C. Roles | Different views for DOA officers and growers | Roadmap (1-year, with authorised data) |
| D. Accountability | Audit log of who assessed or changed what | Roadmap |

## Decisions

1. **Provider: Neon, using its managed sign-in service (Managed Better Auth).** Users and sessions are stored in a Neon Postgres database. The exact package names are confirmed against Neon's documentation when T13 is built, because they have changed recently.
2. **Neon holds accounts only.** Risk, climate, disease, farm and Data Map data stay as static JSON bundled at build (AD-1 unchanged for them). The risk engine, validation and tests do not change.
3. **Invited accounts only, no public sign-up.** The project owner creates accounts for examiners and a few test users. Strangers cannot register on the public URL. If Neon's service cannot turn off self-registration, T13 stops and the approach is discussed before continuing.
4. **Minimal personal data.** Only email address, name and what the sign-in service needs to work. No grower details. A short privacy note explains what is stored and why.
5. **Built after the MVP is complete.** Sign-in is a new **T13**, after T12. The dashboard does not depend on sign-in, so nothing earlier is reworked, previews and the usability test stay simple, and the MVP is demonstrable even if sign-in runs into trouble.
6. **Demonstration only.** Accounts are demo or invited accounts, not real DOA staff accounts, and nothing suggests the app is an official DOA system.

## Text to add to `brief.md` as §19

> ### 19. Scope addition: Sign-in (approved 4 December 2026)
>
> Only signed-in users can view the application. Accounts are created by invitation by the project owner for examiners and test users; there is no public sign-up.
>
> - Sign-in uses Neon's managed sign-in service. Neon stores accounts and sessions only; all dashboard and Data Map data remain local JSON files.
> - Every page, including the Data Map, requires sign-in. The sign-in page and the friendly 404 are the only pages visible without signing in.
> - Users can sign out from the shared header, which shows who is signed in.
> - Only the minimum personal data is stored: email address and name. A privacy note on the sign-in page says what is stored and why.
> - Roles, per-user data and audit logs are not part of the MVP (see §15).
> - Secrets are kept only in Vercel environment variables, never in the repository. Preview deployments use a separate Neon branch, never production accounts.
> - Sign-in is built after the core dashboard is complete (T13).
>
> Additional acceptance criteria:
> - A signed-out visitor to any page is sent to the sign-in page.
> - An invited user can sign in, see the dashboard and sign out.
> - A visitor cannot create their own account.
> - No secret appears in the repository, the browser bundle or the build log.

## Changes to `brief.md` §15 (Out of Scope)

Replace "User authentication and role-based access" with "Role-based access, per-user data and audit logs (sign-in itself is in scope, §19)".

## Changes to the ticket list

| # | Before | After |
| --- | --- | --- |
| T1–T12 | Core dashboard | Unchanged; **the MVP is complete at T12** |
| T13 | Data Map page | **Sign-in (Neon)** |
| T14 | Verify directory entries | Data Map page |
| T15 | Optional scenario control | Verify directory entries |
| T16 | — | Optional scenario control |

## What this changes in the architecture

- **A new external service.** Neon (sign-in and the account database) joins the map tile server as a runtime dependency. If Neon is unavailable, nobody can sign in; the sign-in page says so in plain words.
- **Secrets now exist.** The sign-in service needs environment variables, including a cookie secret. They live only in Vercel and in an untracked `.env.local`.
- **One server route.** The sign-in service's own handler under `/api/auth/` is the only server route, and it is provided by the Neon SDK, not written by us.
- **Pages stay pre-rendered.** A request-level check sends signed-out visitors to sign-in before any page is served. Scores are still computed once at build time.

## Gates that apply

- **Secrets:** no secret in the repo, the client bundle or logs; previews never use production accounts.
- **Privacy:** minimum personal data; a privacy note; no grower data.
- **Scope:** no roles, saved data or audit log. No public sign-up.
- **Production:** sign-in is tested on a preview with a test account before merging.

## Steps only the project owner can do (at T13)

1. Create a Neon account and project, in a region close to Malaysia (for example Singapore).
2. Turn on the sign-in service in the Neon console and turn off self-registration.
3. Add the environment variables to Vercel (production and preview) and connect a Neon branch for previews.
4. Create the invited accounts.
5. Run the Neon agent setup on your own computer if you want an agent to use Neon's tools; it needs a browser sign-in.
