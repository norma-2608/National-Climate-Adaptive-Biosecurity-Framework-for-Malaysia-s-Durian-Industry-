# Durian Biosecurity Dashboard

**Version:** 1.2 — Capstone MVP (adds §18 Data Map, 3 December 2026; §19 Sign-in, 4 December 2026)  
**Capstone:** National Climate-Adaptive Biosecurity Framework for Malaysia’s Durian Industry  
**Approach:** From Reactive Management to Proactive, Data-Driven Protection

## 1. Project Overview

The Durian Biosecurity Dashboard is a minimum viable product (MVP) demonstrating how integrated climate, disease surveillance and farm information could support climate-adaptive biosecurity decision-making in Malaysia's durian industry.

The prototype supports the proposed National Climate-Adaptive Biosecurity Framework. It is a proof of concept, not an operational national biosecurity system or a scientifically validated disease prediction tool.

## 2. Problem Statement

Disease surveillance records, weather information, farm data and trade information remain fragmented across agencies, limiting integrated, climate-adjusted risk assessment and targeted interventions.

The initial disease focus is *Phytophthora* spp., associated with root and stem rot in durian. Wet and humid conditions can favour disease development. The capstone proposes moving from reactive disease management towards proactive, evidence-based surveillance and prevention.

The economic and yield-loss estimates in the original capstone materials require source verification before publication in the application.

## 3. MVP Objectives

- Demonstrate integration of climate, disease and farm datasets.
- Demonstrate a transparent climate-adjusted disease-risk assessment.
- Visualise relative risk across selected durian-producing areas using GIS mapping.
- Provide a climate-adjusted risk register and indicative priority actions.
- Deliver a functional web prototype accessible through Vercel.

## 4. Target Users

Primary users are DOA Malaysia and state DOA officers responsible for surveillance, planning and biosecurity decision-making. Secondary stakeholders include MET Malaysia, researchers and durian growers in pilot areas.

All signed-in users access the same demonstration dashboard. Users sign in with invited accounts (§19); roles and submission portals are not required.

## 5. MVP Scope

Build one responsive dashboard covering one disease group and a small number of pilot areas. Suggested demonstration districts are Raub, Bentong, Segamat, Tangkak and Balik Pulau, subject to confirmation. Their inclusion does not imply observed disease or priority status.

The dashboard shall include:

1. **Overview:** Number of assessed areas, risk distribution, disease focus and assessment period.
2. **GIS risk map:** Interactive markers or verified geographic boundaries showing low, moderate, high or unassessed risk. Selecting an area displays its assessment details.
3. **Climate information:** Rainfall, relative humidity and temperature for the selected area, with units and observation dates. Display historical trends where available.
4. **Disease-risk register:** Location, disease, assessment date, contributing factors, risk score, classification and recommended action.
5. **Decision support:** Indicative surveillance and preventive actions derived from the risk classification.

A simple scenario control may be included after the core features work. It is optional and must not overwrite baseline observations.

## 6. User Journey

1. Open the dashboard.
2. Review the overall distribution of assessed risk.
3. Select a pilot area from the map or location filter.
4. Review its climate, disease and farm information.
5. Inspect the risk score and contributing factors.
6. Identify suggested surveillance or preventive actions.

The map, charts, register and selected-area details must remain consistent when filters change.

## 7. Data Requirements

Use local JSON files for the initial MVP. No database or live API is required.

| Dataset | Example fields | Intended source |
| --- | --- | --- |
| Locations | ID, district, state, latitude, longitude | Verified public geographical data |
| Climate | Location ID, date, rainfall (mm), humidity (%), temperature (°C) | MET Malaysia or suitable public climate data, subject to access |
| Disease | Location ID, observation date, disease, incidence, severity | DOA surveillance records, subject to access |
| Farm conditions | Location ID, assessment date, drainage, vulnerability | DOA or grower records, subject to access |
| Geography | Location ID, geometry | Verified, appropriately licensed GeoJSON if available |

Every dataset must identify its source, observation period and whether it is real or simulated. Use synthetic climate, disease and farm data where actual records are unavailable. Do not present synthetic records as official DOA or MET Malaysia information.

Use consistent location identifiers and assessment periods. Represent missing data explicitly; do not silently replace missing observations with zero. Do not include identifiable farm or grower information in the public repository or deployment.

Trade information is part of the wider proposed framework but is not required for this MVP.

## 8. Climate-Adjusted Risk Assessment

Implement the risk calculation as a pure, independently testable TypeScript function. Use an illustrative weighted composite index to demonstrate the concept.

| Normalised risk factor | Provisional weight |
| --- | ---: |
| Rainfall suitability | 25% |
| Humidity suitability | 20% |
| Temperature suitability | 10% |
| Disease history | 25% |
| Farm vulnerability and drainage | 20% |

Each input is a normalised risk factor between 0 and 100, not a raw weather measurement. The composite score is the sum of each factor multiplied by its weight (expressed as a fraction). Store weights and thresholds in a central configuration file.

For the demonstration, use explicitly labelled synthetic normalised factors. Do not infer scientifically valid normalisation thresholds from raw weather measurements without supporting evidence. Document any future transformation rules in the methodology.

| Score | Classification | Indicative action |
| --- | --- | --- |
| 0 to less than 40 | Low | Continue routine surveillance |
| 40 to less than 70 | Moderate | Increase monitoring and review farm conditions |
| 70 to 100 | High | Prioritise field assessment and targeted surveillance |
| Missing or invalid required inputs | Unassessed | Obtain or verify missing information |

The proposed weights and thresholds are demonstration assumptions, not validated scientific parameters. The index is not a probability of infection, a forecast of outbreaks or an official DOA risk classification.

Show the contributing factors and calculation methodology in the interface. Reject invalid inputs, classify using the unrounded score and display the score to one decimal place. All dashboard components must use the same risk engine output.

## 9. UI/UX Requirements

Use a clean, professional, government-inspired interface with agricultural green, neutral backgrounds and readable typography.

- Single-page dashboard with a header, location filter, summary cards, map, climate charts, risk register and selected-area recommendations.
- Desktop-first layout that remains usable on mobile devices.
- Green for low risk, amber for moderate risk, red for high risk and grey for unassessed risk; always accompany colours with text labels.
- Display a prominent `Capstone MVP — Demonstration Data` notice when simulated data is used.
- Show data sources, assessment dates, methodology limitations and units.
- Provide meaningful empty and error states, accessible controls and keyboard navigation.
- Do not imply official government endorsement or use official branding without permission.

## 10. Technology Stack

| Component | Technology |
| --- | --- |
| Language | TypeScript (strict mode) |
| Framework | Next.js (App Router) and React |
| Styling | Tailwind CSS |
| UI components | Simple reusable React components; shadcn/ui if useful |
| Charts | Recharts |
| GIS mapping | Leaflet / React Leaflet |
| Data | Local JSON; optional GeoJSON |
| Testing | Vitest |
| Version control | Git and GitHub |
| Deployment | Vercel |
| Sign-in (from T13) | Neon managed sign-in service (Managed Better Auth) and Neon Postgres for accounts only |

Use a compatible set of stable package versions and commit the package lockfile. Load browser-dependent mapping components client-side to avoid server-rendering errors. Use an appropriately licensed map tile provider with required attribution.

## 11. Suggested Project Structure

```text
durian-biosecurity-dashboard/
├── brief.md
├── README.md
├── package.json
├── package-lock.json
├── tsconfig.json
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── dashboard.tsx
│   │   ├── summary-cards.tsx
│   │   ├── risk-map.tsx
│   │   ├── climate-chart.tsx
│   │   ├── risk-register.tsx
│   │   └── recommendations.tsx
│   ├── data/
│   │   ├── locations.json
│   │   ├── climate.json
│   │   ├── disease.json
│   │   └── farms.json
│   ├── lib/
│   │   ├── risk-engine.ts
│   │   ├── risk-config.ts
│   │   └── data-validation.ts
│   └── types/
│       └── index.ts
├── public/
│   └── geojson/
├── tests/
│   └── risk-engine.test.ts
└── docs/
    └── methodology.md
```

This structure is indicative. Avoid unnecessary abstraction or infrastructure. The authoritative file layout is `ARCHITECTURE.md` §7.

## 12. Development Plan

1. Initialise the Next.js TypeScript repository and dashboard layout.
2. Create typed demonstration datasets and validation logic.
3. Implement and test the risk engine.
4. Build the map, climate charts and risk register.
5. Connect filters, selected-area details and recommendations.
6. Test usability, responsiveness and data consistency.
7. Document assumptions and deploy to Vercel.

Complete the core workflow before adding optional features. The ticket-level plan is in `build-playbook.md` §5.

## 13. Acceptance Criteria

The MVP is complete when:

- The application runs locally and builds successfully for Vercel.
- The dashboard displays the configured pilot areas and one disease group.
- Selecting an area updates relevant map details, charts, risk information and recommendations.
- The risk register and map show consistent classifications from the same risk engine.
- Risk scores are reproducible and their contributing factors are visible.
- Unit tests cover minimum and maximum scores, classification boundaries, missing inputs and invalid inputs.
- Real and simulated data are clearly distinguished, with sources and dates visible.
- Missing data produces an unassessed state rather than an invented risk score.
- The interface is usable on desktop and mobile and has no blocking runtime errors.
- The GitHub repository includes setup instructions, methodology limitations and deployment instructions.
- A working Vercel demonstration URL is available.

## 14. GitHub and Vercel Deployment

Maintain the source code in GitHub. Include a `.gitignore` and do not commit credentials, restricted records or personal data.

Document the following local commands in `README.md` and configure the corresponding package scripts:

```bash
npm ci
npm run dev
npm run test
npm run lint
npm run build
```

Connect the GitHub repository to Vercel using the Next.js framework preset. Use the main branch for production deployment. Verify the production build and test the deployed dashboard, including the interactive map.

No paid database, API key or dedicated backend is required for the initial demonstration. From T13, the sign-in service (§19) needs a Neon project and environment variables stored in Vercel; the free tier is expected to be enough for a demonstration.

## 15. Out of Scope

- Full nationwide operational coverage.
- Live cross-agency data synchronisation and agency submission portals.
- Role-based access, per-user data and audit logs (sign-in itself is in scope, §19).
- Farm-level case management and automated notifications.
- Agentic AI and automated early-warning generation.
- Scientifically validated predictive modelling and advanced GIS analysis.
- Automated intervention, official policy implementation and production infrastructure.

Do not implement these features as part of Version 1. Reasons and revisit triggers for each are recorded in `build-playbook.md` §2.

## 16. Capstone Deliverables and Future Roadmap

The wider capstone deliverables remain the proposed national framework, a climate-adjusted disease-risk register and indicative priority areas, a prototype dashboard, and an implementation roadmap.

The MVP demonstrates the short-term concept. The proposed one-year rollout may subsequently include authorised DOA and MET Malaysia data integration, expert review and pilot evaluation. The two-to-five-year direction may include validated risk models, Agentic AI, early-warning capabilities, broader surveillance and national policy integration.

## 17. Instructions for the Coding Assistant

- Treat this brief as the source of truth for MVP scope.
- Prioritise simplicity, maintainability and a working demonstration.
- Use TypeScript throughout application logic and define explicit data types.
- Keep risk logic separate from presentation components.
- Do not invent official records, scientific thresholds or validated findings.
- Do not introduce databases, authentication, AI services or live integrations without explicit approval. The only approved ones are Neon's sign-in service and its account database (§19).
- Document assumptions, limitations and changes to scope.
- Run tests and production builds before declaring the MVP complete.

## 18. Scope addition: Data Map (approved 3 December 2026)

Add a second page, `/data-map`, listing official information sources for durian biosecurity. Each entry shows the topic, category, authoritative agency and division, public platform, access type (public or on request), a suggested next step, a contact, and the date the entry was last verified.

- Users can search by keyword and filter by category. Search runs in the browser over a local `sources.json` file. No database, API or search service is added. Filtering by agency or access type is not part of the MVP.
- Contacts and deep links are shown only after they have been checked against the agency's official website, with the date of checking. Unverified entries show "To verify".
- "Report a pest or disease" links to the official DOA channel. The application does not accept reports or submissions.
- Agency names are used only to point to their public information. No agency logos or branding are used.
- Both pages share one header with two tabs: Risk Dashboard and Data Map.
- The Data Map is built after the core dashboard and sign-in are complete (T1–T13). If time runs short, it moves to the roadmap without affecting the acceptance criteria in §13.

Additional acceptance criteria:

- The Data Map loads, and search and the category filter return the expected entries, with a clear message when nothing matches.
- Every displayed contact and link has a "last verified" date; none is shown unverified.

## 19. Scope addition: Sign-in (approved 4 December 2026)

Only signed-in users can view the application. Accounts are created by invitation by the project owner for examiners and test users; there is no public sign-up.

- Sign-in uses Neon's managed sign-in service. Neon stores accounts and sessions only; all dashboard and Data Map data remain local JSON files.
- Every page, including the Data Map, requires sign-in. The sign-in page and the friendly 404 are the only pages visible without signing in.
- Users can sign out from the shared header, which shows who is signed in.
- Only the minimum personal data is stored: email address and name. A privacy note on the sign-in page says what is stored and why.
- Roles, per-user data and audit logs are not part of the MVP (see §15).
- Secrets are kept only in Vercel environment variables, never in the repository. Preview deployments use a separate Neon branch, never production accounts.
- Sign-in is built after the core dashboard is complete (T13).

Additional acceptance criteria:
- A signed-out visitor to any page is sent to the sign-in page.
- An invited user can sign in, see the dashboard and sign out.
- A visitor cannot create their own account.
- No secret appears in the repository, the browser bundle or the build log.
