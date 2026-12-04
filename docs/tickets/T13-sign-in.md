# Ticket T13: Sign-in with invited accounts (Neon)

**Status:** Outline, to be written in full after T11 (playbook §5: tickets are detailed one or two ahead of the build)
**Branch:** `t13-sign-in`
**Estimated effort:** about 2 hours, plus Neon and Vercel setup by the project owner
**Risk:** **Secrets and privacy**: first ticket with secrets and personal data
**Depends on:** T12 merged (the MVP is complete); scope-change-002 approved

## Outcome

Every page requires sign-in. Invited users sign in, see the dashboard, and sign out from the header. Nobody can create their own account. The dashboard, its data and its risk engine are unchanged.

## Builds (ARCHITECTURE §16)

| File | Note |
| --- | --- |
| `src/middleware.ts` (or `src/proxy.ts`, depending on the Next.js version) | Sends signed-out visitors to `/sign-in`; uses `isPublicPath` |
| `src/lib/auth-paths.ts` | Pure `isPublicPath(pathname)`; the only list of public paths |
| `src/lib/auth.ts` | Server-only Neon sign-in instance, built from environment variables |
| `src/app/api/auth/[...path]/route.ts` | Re-exports the Neon SDK handler; no code of ours |
| `src/app/sign-in/page.tsx` | Email and password form, plain-language errors, privacy note, no sign-up link |
| `src/components/user-menu.tsx` | Client: signed-in user's name and Sign out |
| `tests/auth-paths.test.ts` | Public and protected paths |
| `.env.example` | Variable names, no values |

Extends: `site-header.tsx` (shows `user-menu`), `package.json` (Neon SDK), `.gitignore` (add `!.env.example`, because `.env*` would otherwise hide it), `README.md` (setup of environment variables).

## Scope outline

1. **Confirm the current Neon packages and setup** against Neon's Next.js documentation, and record the package names and versions in the pull request. Neon's sign-in product (Managed Better Auth) has changed package names recently.
2. **Public paths:** `/sign-in`, `/api/auth/*`, Next.js static assets, favicon. Everything else, including `/data-map` and unknown URLs, requires sign-in.
3. **Sign-in page:** email and password; "Incorrect email or password" for any failure (never which one was wrong); a "Sign-in is unavailable, please try later" message if Neon can't be reached; a two-line privacy note.
4. **Header:** name of the signed-in user and a Sign out button; after sign-out, return to `/sign-in`.
5. **Pages stay pre-rendered.** No change to `page.tsx`, `load-data.ts` or anything in `src/lib/` except the two new auth files.
6. **Environment variables** (names confirmed in step 1): set in Vercel for production and preview; previews point at a separate Neon branch with test accounts.

## Acceptance criteria (draft)

- [ ] `npm run test`, `npm run lint` and `npm run build` pass; `auth-paths` tests pass.
- [ ] A signed-out visit to `/`, `/data-map` and `/anything` goes to `/sign-in`.
- [ ] An invited test account signs in, sees the dashboard, and signs out.
- [ ] There is no way to create an account from the app, and self-registration is off in Neon.
- [ ] No secret in the repo, the browser bundle (search the built JavaScript), the build log or any error screen.
- [ ] The preview uses the preview Neon branch, not production accounts.
- [ ] Risk engine, validation and data tests are unchanged and still pass.
- [ ] The privacy note is visible on the sign-in page.
- [ ] T13 rows ticked in ARCHITECTURE §16.

## Steps only you can do

1. Create the Neon account and project (region: Singapore) and turn on the sign-in service.
2. Turn off self-registration and create the invited accounts (examiners and test users).
3. Add the environment variables to Vercel for production and preview, and set up the preview Neon branch.
4. If you want an agent to use Neon's own tools, run Neon's agent setup on your computer; it needs a browser sign-in.

## Questions to settle when the ticket is written in full

- Does Neon's managed service let us turn off self-registration completely? If not, stop and discuss before building (scope-change-002, decision 3).
- Email and password only, or also a sign-in link by email? Email and password is simpler and needs no email provider.
