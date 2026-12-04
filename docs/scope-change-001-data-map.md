# Scope change 001: Data Map page

**Date approved:** 3 December 2026
**Approved by:** Norma (project owner)
**Affects:** `brief.md` (adds §18), `build-playbook.md` (§5 ticket list), `ARCHITECTURE.md` (§4.4, §5.1, AD-11, §15)

> **Amendment, 3 December 2026 (alignment):** the Data Map filters by **category and keyword search only**. Filtering by agency and access type moved to the roadmap (ARCHITECTURE §14). `brief.md` §18 carries the final wording; the quoted text below is kept as originally approved. The shared header is built in T1 with one tab, and the Data Map tab is added later (ARCHITECTURE AD-12).
>
> **Renumbering, 4 December 2026:** scope-change-002 inserted sign-in as T13. The Data Map page is now **T14**, verifying its entries **T15**, and the optional scenario control **T16**. The table below keeps the numbers as originally approved.

## Summary

The MVP gains a second page, **Data Map**: a directory of official information sources about durian biosecurity. It complements the Risk Dashboard. DOA officers use the dashboard to decide where to act, and growers use the Data Map to find which agency holds the information they need.

The Risk Dashboard remains the core MVP. The Data Map is built only after T1–T12 pass. If time runs short, it moves to the roadmap without affecting the MVP's acceptance criteria.

## Text to add to `brief.md` as §18 (as originally approved; see amendment above)

> ### 18. Scope addition: Data Map (approved 3 December 2026)
>
> Add a second page, `/data-map`, listing official information sources for durian biosecurity. Each entry shows the topic, category, authoritative agency and division, public platform, access type (public or on request), a suggested next step, a contact, and the date the entry was last verified.
>
> - Users can search by keyword and filter by category, agency and access type. Search runs in the browser over a local `sources.json` file. No database, API or search service is added.
> - Contacts and deep links are shown only after they have been checked against the agency's official website, with the date of checking. Unverified entries show "To verify".
> - "Report a pest or disease" links to the official DOA channel. The application does not accept reports or submissions.
> - Agency names are used only to point to their public information. No agency logos or branding are used.
> - Both pages share one header with two tabs: Risk Dashboard and Data Map.
> - The Data Map is built after the core dashboard is complete (T1–T12).
>
> Additional acceptance criteria:
> - The Data Map loads, and search and category filters return the expected entries, with a clear message when nothing matches.
> - Every displayed contact and link has a "last verified" date; none is shown unverified.

## Changes to the ticket list (`build-playbook.md` §5)

The optional scenario control moves from T13 to T15.

| # | Outcome | Key acceptance criteria | Risk |
| --- | --- | --- | --- |
| T13 | Data Map page | `/data-map` route; Data Map tab added to the shared header; `sources.json` typed and validated at build; keyword search and category filter in the browser; empty state; keyboard accessible | Low |
| T14 | Verify directory entries | Each contact and link checked against the agency's official website; `lastVerified` date recorded; anything not verifiable stays "To verify". Research may start before T13 | **Data honesty** |
| T15 | *Optional* scenario control | Only after T1–T14 pass; blocked until designed (ARCHITECTURE §4.5); never overwrites baseline data | Scope creep |

## Visual changes shared by both pages

- Forest-green title band reading "DURIAN BIOSECURITY", with two tabs.
- Rounded category tiles and a five-step "How it works" strip, on the Data Map page only.
- No photographs or illustrated people; simple icons only.

## Gates that apply

- **Data honesty:** no contact, link or availability status is shown until it is verified.
- **Scope:** no reporting form, accounts or live data; Data Map work starts only after T12.
