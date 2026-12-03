# Ticket T4: Synthetic datasets and validation

**Status:** Draft v1, awaiting review (playbook §10, step 1)
**Branch:** `t4-datasets-validation`
**Estimated effort:** about 1.5–2 hours
**Risk:** **Data honesty**: every dataset the dashboard shows is created here
**Depends on:** T3 merged

## Outcome

Five labelled JSON datasets for the five pilot areas, and a validator that rejects bad data without ever repairing or guessing it. The build fails if the datasets are out of step with each other. Nothing visible changes in the app yet; T5 connects the data to the page.

## Builds (ARCHITECTURE §16)

| File | Note |
| --- | --- |
| `src/data/locations.json` | Real public geography, verified, source recorded |
| `src/data/climate.json` | Simulated |
| `src/data/disease.json` | Simulated |
| `src/data/farms.json` | Simulated, district level |
| `src/data/risk-factors.json` | Simulated normalised factors; the only data the engine reads |
| `src/lib/data-validation.ts` | Hand-written validation, no schema library |
| `src/types/index.ts` | Extended with dataset types |
| `tests/data-validation.test.ts` | |

Nothing else.

## Scope

### 1. Dataset shape (ARCHITECTURE §5.1)

Every file is `{ "meta": {...}, "records": [...] }`. `meta` has `datasetId`, `title`, `source`, `period { start, end }`, `simulated`, `licence` and `notes`.

Types to add: `DatasetMeta`, `Dataset<T>`, `LocationRecord`, `ClimateRecord`, `DiseaseRecord`, `FarmRecord`, `RiskFactorRecord`, `RejectedRow`, `ValidationReport`.

### 2. The five datasets

| File | Records | Fields | Notes |
| --- | --- | --- | --- |
| `locations.json` | 5 | `id`, `district`, `state`, `displayName`, `lat`, `lon`, `coordinateSource` | IDs and names exactly as ARCHITECTURE §5.2. Reference point = the district's main town. `simulated: false` |
| `climate.json` | 60 (5 areas × 12 months) | `locationId`, `month` (`YYYY-MM`, 2025-12 to 2026-11), `rainfallMm`, `humidityPct`, `temperatureC` | Values `number \| null`. Include at least two `null` months so T9 can show gaps |
| `disease.json` | a few per area | `locationId`, `observationDate`, `disease` ("Phytophthora spp."), `incidencePct`, `severity` ("low" \| "moderate" \| "high") | Values may be `null` |
| `farms.json` | 1 per area | `locationId`, `assessmentDate`, `drainage` ("good" \| "moderate" \| "poor"), `vulnerability` ("low" \| "moderate" \| "high") | District-level aggregates only; no farm names or coordinates |
| `risk-factors.json` | 1 per area | `locationId`, `assessmentPeriod` ("2026-11"), the five factors as `number \| null` | See §3 |

Every simulated file's `source` says "Synthetic data generated for the capstone MVP" and `notes` says it is not DOA or MET Malaysia data.

### 3. Rules for the simulated values

- **Seasonally plausible, not claimed as real.** Climate values follow the broad monsoon pattern so the charts make sense, but `notes` says they are not derived from MET Malaysia data.
- **Loosely consistent story.** An area with a high disease-history factor should show higher incidence in `disease.json`, and a high farm-vulnerability factor should match poor drainage in `farms.json`. The factors are still simulated, not calculated from the raw data (ARCHITECTURE §6.3).
- **Show every class.** Across the five areas, aim for at least one Low, one Moderate, one High and one Unassessed.
- **One area deliberately incomplete:** `JHR-TANGKAK` has `farmVulnerability: null`, and its `farms.json` record has `vulnerability: null`. It must come out Unassessed.
- **One deliberately bad row** in `climate.json` (for example a humidity of 112) so the validation report has something to show. Record it in `meta.notes`.

### 4. Validation (`src/lib/data-validation.ts`)

Two kinds of failure (ARCHITECTURE §5.2, AD-13):

| Kind | Examples | Result |
| --- | --- | --- |
| **Fatal** | `meta` missing or incomplete; `records` not an array; `locations.json` invalid; a record whose `locationId` is not in `locations.json` | Throw an `Error` with a plain message naming the dataset. The build fails |
| **Row-level** | Wrong type; out of range (humidity outside 0–100, negative rainfall, temperature outside a −10 to 50 °C sanity bound, factor outside 0–100); `""` or `undefined` where a value is expected; bad date format | Reject the row, add `{ datasetId, index, reason }` to the report, keep the rest |

Rules:
- `null` is accepted for measurement fields and stays `null`. Never convert anything to `0`.
- `""` and `undefined` are rejected as invalid rows; JSON should say `null` when a value is missing.
- Identifiers (`locationId`, `month`, dates) are never allowed to be `null`.
- The temperature bound is a sanity check on the data, not a scientific threshold. Say so in a comment.
- Return typed records plus a `ValidationReport` listing rejected rows per dataset.

### 5. Coordinates (verification step)

Look up each reference point from a public source (for example OpenStreetMap) and record the source and the date checked in `coordinateSource`. If a coordinate can't be verified, stop and ask; don't guess.

### 6. Tests (`tests/data-validation.test.ts`)

- The real five datasets pass with only the one deliberate bad row rejected.
- Missing `meta` → throws.
- Unknown `locationId` → throws.
- Wrong type in a measurement field → row rejected, others kept.
- `""` in a measurement field → row rejected.
- `null` in a measurement field → kept as `null` (not `0`).
- Out-of-range humidity and factor → row rejected.
- Bad `month` format → row rejected.

## Acceptance criteria

- [ ] `npm run test`, `npm run lint` and `npm run build` pass.
- [ ] All five datasets have complete `meta`; `locations.json` has `simulated: false`, the rest `true`.
- [ ] Every location has a `coordinateSource` with a date checked.
- [ ] `JHR-TANGKAK` has a `null` farm vulnerability factor.
- [ ] Running `assessRisk` over `risk-factors.json` (in a test) gives at least one of each class and Unassessed for Tangkak.
- [ ] No grower names, farm names or farm coordinates anywhere.
- [ ] No new dependency added.
- [ ] The Vercel preview still looks exactly like T1.
- [ ] T4 rows ticked in ARCHITECTURE §16.

## Out of scope for T4

Connecting data to the page (`load-data.ts`, T5), displaying the validation report (T10), `sources.json` (T13).

## Planned commits

1. `feat: add dataset types`
2. `feat: add verified pilot locations with coordinate sources`
3. `feat: add labelled synthetic climate, disease, farm and risk-factor data`
4. `feat: add data validation with fatal and row-level failures`
5. `test: cover validation rules and null handling`

## Steps only you can do

- Confirm the coordinates the builder records, or supply better ones.

## Review questions (playbook §10, step 1)

- **Showing a real district as High.** Even with demonstration labels, a grower or official in Raub or Segamat may read "High" as a statement about their district. Do you want to choose which district is shown as High, or keep the High area clearly framed as an example in the UI text?
- Is the deliberately bad climate row worth having in the demo, or would you rather the validation report demo used a test only?
