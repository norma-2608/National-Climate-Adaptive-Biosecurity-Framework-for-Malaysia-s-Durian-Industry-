# Ticket T3: Risk engine (pure function)

**Status:** Draft v1, awaiting review (playbook §10, step 1)
**Branch:** `t3-risk-engine`
**Estimated effort:** about 1 hour
**Risk:** **Scientific credibility**: this function produces every score the dashboard shows
**Depends on:** T2 merged

## Outcome

`assessRisk`, a pure, fully tested function that turns five normalised factors into a demonstration risk score, a classification and the contribution of each factor, or returns Unassessed with the reason and the fields that caused it. Nothing visible changes in the app.

## Builds (ARCHITECTURE §16)

| File | Note |
| --- | --- |
| `src/lib/risk-engine.ts` | Pure function, no I/O, no React, no clock |
| `tests/risk-engine.test.ts` | Every boundary and failure path |

Nothing else.

## Scope

### 1. Contract

```ts
export function assessRisk(
  factors: RiskFactorInput,
  config: RiskConfig = RISK_CONFIG
): RiskAssessment;
```

### 2. Algorithm

1. Go through the factors in `FACTOR_KEYS` order.
2. Sort each value into one of three groups:
   - **missing:** `null` or `undefined`
   - **invalid:** not a number, `NaN`, `±Infinity`, below `config.inputRange.min` or above `config.inputRange.max`
   - **valid:** everything else
3. If any are invalid, return `{ status: "unassessed", reason: "invalid", fields: <invalid keys>, action: config.actions.unassessed }`. Invalid takes precedence over missing (ARCHITECTURE §6.2).
4. Otherwise, if any are missing, return the same shape with `reason: "missing"` and the missing keys.
5. Otherwise compute `points = value × weight` for each factor and `score = Σ points`.
6. Classify the **unrounded** score: `score >= high` → High; `score >= moderate` → Moderate; else Low.
7. Return `{ status: "assessed", score, classification, contributions, action }`, with `contributions` in `FACTOR_KEYS` order.

Rules:
- **Never round, clamp or repair.** Rounding to 1 d.p. happens only in the UI through `format.ts` (T5).
- **Never mutate the input.**
- No `try/catch`: there is nothing that can throw.
- A short header comment states that the output is a demonstration index, not a probability or forecast (ARCHITECTURE §6.4).

### 3. Tests (`tests/risk-engine.test.ts`)

**Scores and classes**
- All factors 0 → score 0, Low.
- All factors 100 → score 100, High.
- All factors 39.99 → Low.
- All factors 40 → score 40, Moderate.
- All factors 69.99 → Moderate.
- All factors 70 → score 70, High.
- A mixed input whose exact sum is 40 (for example rainfall 100, diseaseHistory 60, the rest 0) → Moderate.
- **Unrounded classification:** all factors 69.96 → Moderate (it would display as "70.0").
- A hand-calculated mixed example: score and every contribution's `points` match.

**Contributions**
- Five contributions, in `FACTOR_KEYS` order, with the weights from the config.
- The sum of `points` equals `score`.

**Missing and invalid**
- One `null` → Unassessed, reason `missing`, `fields` lists that key.
- Two `null`s → both keys listed.
- −1, 101, `NaN`, `Infinity`, `-Infinity` → Unassessed, reason `invalid`.
- A string such as `"50"` (passed with a type cast) → invalid.
- One `null` and one 101 → reason `invalid`, `fields` lists only the invalid key.
- Unassessed results carry the action "Obtain or verify missing information".

**Purity**
- The same input twice gives deep-equal results.
- The input object is unchanged after the call.
- A custom config passed in (for example different thresholds) is used instead of the default.

## Acceptance criteria

- [ ] `npm run test`, `npm run lint` and `npm run build` pass.
- [ ] Every test above exists and passes.
- [ ] `risk-engine.ts` imports only types and `risk-config.ts`; no React, no file or network access, no `Date`.
- [ ] No weight, threshold or action text is written in `risk-engine.ts`; all come from the config.
- [ ] The returned score is unrounded.
- [ ] The Vercel preview still looks exactly like T1.
- [ ] T3 rows ticked in ARCHITECTURE §16.

## Out of scope for T3

Loading data, formatting, any UI, normalising raw climate data (ARCHITECTURE §6.3: not in the MVP).

## Planned commits

1. `feat: add pure risk engine with contributions and unassessed handling`
2. `test: cover score range, class boundaries, missing and invalid inputs`

## Review questions (playbook §10, step 1)

- **Floating point at the boundaries:** with weights as fractions, can an input that should sum to exactly 40 or 70 come out as 39.999…? The boundary tests above are there to catch this. If one fails, stop and discuss; don't add a fudge factor without a recorded decision.
- Is "invalid takes precedence over missing" the right call for the user? (It tells the officer to fix bad data first.)
