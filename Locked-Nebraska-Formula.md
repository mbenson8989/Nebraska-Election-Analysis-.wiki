# Locked Nebraska Formula

> **\*2026 figures are unofficial and not certified by the Nebraska Secretary of State.** Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. 2022 registration is the Nov 1, 2022 SOS VR report (election time). These pages measure a pattern; they make no claim about intent, fraud or cause.

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total votes in the governor race (write-ins included) × 100
- **R** (Democratic registration share) = Democratic registered voters ÷ total registered voters (active + inactive) × 100
- **G** = S − R
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (R2026 − R2022)
- **Reverse step (registration-loss subtraction):** ΔG − |R2026 − R2022| = vote-share growth (the surplus)
- **Gap in votes:** D2026 − D2022 × (RegDem2026 ÷ RegDem2022)

Earlier runs used total ballots instead of the race total; across 93 counties the two denominators give nearly identical ΔG (r = 0.999).

## Nebraska's equation in final form

### Surplus Equation (Nebraska statewide constant)

**Surplus Equation: S = 0.36 × (D/100) + 1.5**

Where:
- S = Surplus, expressed in percentage points
- D = Democratic registration share, as a percent of total registration (0–100 scale), not a headcount of registered Democrats
- 0.36 = Multiplier coefficient
- 1.5 = Constant offset, in percentage points

Each state fits its own multiplier and offset, fitted by graphing that state's counties. D is defined the same way as on the Kansas, South Dakota, Texas and South Carolina pages: the Democratic share of registration in percent.

### County-level ΔG

**ΔG = (S2026 − S2022) − (R2026 − R2022)**

Cedar County plugged in:

**ΔG = (17.20\* − 12.07) − (14.30 − 16.98) = 5.13\* − (−2.68) = +7.81\***

S is Democratic vote share of the governor race total (write-ins included); R is Democratic registration share of total registered voters (active + inactive), Nov 1 VR reports.

## Blank template

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total votes in the governor race (incl. write-ins) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters (Nov 1 VR report) | ______ | ______ |
| 5 | Total registered voters (Nov 1 VR report) | ______ | ______ |
| 6 | R = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Registration-share change = R 2026 − R 2022 | | ______ |
| 10 | Did Democratic registration fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: vote-share surplus = line 8 − \|line 9\| | | ______ |
| 12 | Gap in votes = D2026 − D2022 × (line 4 2026 ÷ line 4 2022) | | ______ |

**Counties without a Democratic registration loss skip line 11.** Sarpy (32,531 → 34,521, +1,990) and Blaine (21 → 23, +2) gained registered Democrats, so there is no registration loss to subtract, and the residual/registration-loss step does not apply. Report ΔG and vote-share growth directly. (Sarpy's registration *share* still slipped 0.50 points because total registration grew faster; Blaine's share rose 0.60 points, so its ΔG, +2.08, is below its vote-share growth, +2.69.)

## Rules for using this formula

1. **If a county lost Democratic registration, you must run the residual step.** This is the reverse-math step Morissa used to isolate what the numbers should have been. Subtract the registration-share loss from ΔG (line 11) and compute the gap in votes (line 12). Only counties that lost Democratic registration run the residual step. **Non-loss counties** (also called share-gain counties), which gained registered Democrats, as Sarpy and Blaine did, skip line 11 and get raw numbers only.
2. **The starting point is different in every state. Don't assume Nebraska's numbers carry over.** Each state's overall Democratic share of voters is different, so its starting G values, its typical ΔG, and its county spread will be different too. Run the formula on that state's own canvass and registration reports, and compare its counties against that state's own range, not against Nebraska's figures.
3. **Always pull out the ceiling and floor counties.** The ceiling counties are the ones with the largest positive ΔG; in Nebraska those are Dakota (+19.80\*), Thurston (+19.47\*) and Colfax (+17.61\*). The floor counties are the ones with negative ΔG; in Nebraska those are McPherson (−3.76\*) and Hooker (−0.62\*). Together they set the range a state works within, and every other county falls between them. The county-level lines and graphs in this wiki ([Graphs](Graphs), [Floor and Ceiling Counties](Floor-and-Ceiling)) show exactly this pattern. For how to define a state's floor and ceiling, see [How to read floor and ceiling counties](Floor-and-Ceiling#how-to-read-floor-and-ceiling-counties).

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):
- **Ceiling counties**: residual counties with ceiling-level gaps (highest ΔG: Dakota, Thurston, Colfax, Dodge, Dawson).
- **Floor**: the lowest-ΔG counties (McPherson, Hooker).
- **Non-loss counties / share-gain counties**: counties with no Democratic registration loss (Sarpy, Blaine). Raw numbers only; no residual step.

## Worked example: Cedar

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | 466 | 681* |
| 2 | Governor race total | 3,860 | 3,959* |
| 3 | S | 12.07 | 17.20* |
| 4 | Democratic registered | 976 | 826 |
| 5 | Total registered | 5,749 | 5,777 |
| 6 | R | 16.98 | 14.30 |
| 7 | G | −4.90 | +2.90* |
| 8 | ΔG | | +7.81* |
| 9 | Registration-share change | | −2.68 |
| 10 | Registration fell? | | Yes |
| 11 | Surplus | | 5.13* |
| 12 | Gap in votes | | +287* |

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit](Cedar-Audit) · [Home](Home)
