# Ticket T2: Risk types and configuration

**Status:** Draft v1, awaiting review (playbook §10, step 1)
**Branch:** `t2-risk-config`
**Estimated effort:** about 45 minutes
**Risk:** Low
**Depends on:** T1 merged and live on Vercel

## Outcome

The shared risk types and the single configuration file that holds every weight, threshold and action text. A test proves the configuration is internally consistent. Nothing visible changes in the app.

## Builds (ARCHITECTURE §16)

| File | Note |
| --- | --- |
| `src/types/index.ts` | Risk types only. Dataset types come in T4, source types in T13 |
| `src/lib/risk-config.ts` | The only place weights, thresholds and actions are defined |
| `tests/risk-config.test.ts` | Replaces `tests/setup.test.ts` |

Removes `tests/setup.test.ts`. Nothing else.

## Scope

### 1. Types (`src/types/index.ts`)

Exactly as in ARCHITECTURE §6.1:

- `FactorKey`: `"rainfall" | "humidity" | "temperature" | "diseaseHistory" | "farmVulnerability"`
- `RiskFactorInput`: `Record<FactorKey, number | null>`
- `RiskClass`: `"Low" | "Moderate" | "High"`
- `FactorContribution`: `{ factor: FactorKey; value: number; weight: number; points: number }`
- `RiskAssessment`: the discriminated union on `status: "assessed" | "unassessed"`
- `RiskConfig`: the shape of the configuration below

Export a `FACTOR_KEYS` array (`as const`) in a fixed order: rainfall, humidity, temperature, diseaseHistory, farmVulnerability. The engine and the UI use this order everywhere.

### 2. Configuration (`src/lib/risk-config.ts`)

Export one constant, `RISK_CONFIG: RiskConfig`, containing:

| Part | Content |
| --- | --- |
| `factors` | For each `FactorKey`: `weight` (fraction) and `label` (display name) |
| Weights | rainfall 0.25, humidity 0.20, temperature 0.10, diseaseHistory 0.25, farmVulnerability 0.20 |
| Labels | "Rainfall suitability", "Humidity suitability", "Temperature suitability", "Disease history", "Farm vulnerability and drainage" |
| `inputRange` | `{ min: 0, max: 100 }` |
| `thresholds` | `{ moderate: 40, high: 70 }` |
| `actions` | Low: "Continue routine surveillance"; Moderate: "Increase monitoring and review farm conditions"; High: "Prioritise field assessment and targeted surveillance"; Unassessed: "Obtain or verify missing information" |
| `indexName` | "Demonstration risk index" |
| `status` | A short note: "Demonstration assumptions, not validated scientific parameters" |

All text comes from brief §8 word for word. Add a file header comment saying the values are demonstration assumptions and pointing to brief §8.

Type the constant so TypeScript fails if a factor is missing (for example with `Record<FactorKey, ...>`).

### 3. Tests (`tests/risk-config.test.ts`)

- Weights sum to 1.0 within `1e-9`.
- Every `FactorKey` has a weight greater than 0 and a non-empty label.
- `0 < thresholds.moderate < thresholds.high ≤ inputRange.max`.
- Every class (Low, Moderate, High) and Unassessed has a non-empty action.
- The weights match brief §8 exactly (guards against an accidental edit).

## Acceptance criteria

- [ ] `npm run test`, `npm run lint` and `npm run build` pass.
- [ ] All five config tests pass; `tests/setup.test.ts` is gone.
- [ ] No number from the weights or thresholds appears anywhere outside `risk-config.ts` and its test.
- [ ] Types match ARCHITECTURE §6.1 exactly.
- [ ] `src/lib/` imports nothing from React or `src/components/`.
- [ ] The Vercel preview still looks exactly like T1.
- [ ] T2 rows ticked in ARCHITECTURE §16.

## Out of scope for T2

The risk engine (T3), dataset types and validation (T4), any UI change.

## Planned commits

1. `feat: add shared risk types`
2. `feat: add risk configuration with demonstration weights and thresholds`
3. `test: check configuration consistency; remove runner check`

## Review questions (playbook §10, step 1)

- Does every value in `RISK_CONFIG` trace to brief §8?
- Is there anything a component could need later (for example a label) that isn't in the config, and would tempt someone to hard-code it?
