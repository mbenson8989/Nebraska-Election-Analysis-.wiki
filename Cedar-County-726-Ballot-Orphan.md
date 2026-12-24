# Cedar County 726-Ballot Orphan

*Cedar County, Nebraska — 2026 General Election · ES&S EVS Electionware Enhanced XML Results File (version 1.3)*

**PRELIMINARY — UNOFFICIAL 2026 RESULTS (final = false) — DOCUMENTED ANOMALIES IN THE RAW EXPORT FILE**

*Prepared for general readers · December 24, 2026 · Cedar County only*

> **How to read the numbers in this report**
>
> - **Unofficial.** Every 2026 figure comes from the Cedar County enhanced XML results file, generated November 3, 2026, at 11:46 PM. The file's own header says final = false. Unofficial figures are marked with an asterisk (\*). Final figures could differ.
> - **Style-level totals only.** The export gives vote totals for each ballot style. A ballot style is one version of the ballot. The export does **not** give a ballot-level record, and it holds no voter IDs.
> - **No claim about intent.** This report describes what the data shows. It makes no claim of wrongdoing by anyone.

---

## The Hook

On election night in Cedar County, **726\*** Initiative Measure 442 vote positions showed up in a ballot style that says **zero ballots were cast**.

That style, **Style 1180**, sits at the very end of the county's numbering system, past every other precinct, with no link back to the main ballot it belongs with. In the same precinct, the main ballot style, **Style 1142**, has **730\*** ballots cast and **zero** votes on Initiative Measure 442. That leaves **4\*** ballots unaccounted for. When Initiative Measure 442 is added up across all thirteen precincts, the countywide total is short of ballots cast by those exact same **4\***.

These are documented anomalies in the raw export file. The data shows a clear break in how Precinct 6 was recorded. The question that must be answered is how Style 1180 was created, and whether it was a misconfiguration or a modification. The results XML alone cannot answer that.

---

## The Countywide Baseline

| Measure | Cedar County XML (Nov 3, 2026, 11:46 PM) |
|---|---|
| Ballots cast | **4,050\*** |
| Registered voters | 5,777 |
| Turnout | **70.11%\*** |
| Precincts | 13 (100% reported) |
| Election Day reporting group | **4,050\*** ballots |
| Early Voting reporting group | **0** |
| Provisional reporting group | **0** |
| Tabulator machine ID | 4519103385 (listed for all 13 precincts) |
| Polling place listed for every precinct | "Central Count - Election Day" |

All **4,050\*** ballots sit in the Election Day reporting group. Early Voting and Provisional are both zero.

---

## What the Orphan Style Means in Plain Language

A **ballot style** is a number that tells the tabulator which contests belong on a sheet of paper. Each precinct normally gets a small block of style numbers, one for each mix of local districts its voters live in.

**Precinct 6** (internal ID 63, labeled "Precinct 6 (8\_9)") has **986\*** ballots. Its regular styles are **1142 through 1147**.

- **Style 1142**, the main style in Precinct 6, records **730\*** ballots cast. It carries **32 contests**, including Initiative Measures 440 and 441. It records **no Initiative Measure 442 rows at all**, so it has zero votes on 442.
- **Style 1180** appears only in Precinct 6. It carries **only one contest**: Initiative Measure 442.
  - **726\*** vote positions: **564\*** For, **108\*** Against, **2\*** overvotes (more than one box marked) and **52\*** undervotes (no box marked).
  - Ballots credited: **ballotsCast = 0**, and **52\*** blanksCast (sheets read with no vote marked).

In plain terms, Style 1180 behaves like a detached second page for Style 1142. But the XML has no parent link tying 1180 to 1142, and **4\*** of Style 1142's ballots never show up on Style 1180.

### Style 1142 vs. Style 1180 Side-by-Side

| Field | Style 1142 (main ballot) | Style 1180 (orphan style) |
|---|---|---|
| Precinct | Precinct 6 (8\_9), internal ID 63 | Precinct 6 (8\_9), internal ID 63 |
| Ballots cast | **730\*** | **0** |
| Initiative 442 For | 0 (no 442 rows on this style) | **564\*** |
| Initiative 442 Against | 0 (no 442 rows on this style) | **108\*** |
| Initiative 442 overvotes | 0 (no 442 rows on this style) | **2\*** |
| Initiative 442 undervotes | 0 (no 442 rows on this style) | **52\*** |
| Initiative 442 total positions | **0** | **726\*** |
| Blanks cast | 0 | **52\*** |
| Contests carried | **32**, including Initiatives 440 and 441, but not 442 | **1**: Initiative 442 only |
| Parent link in the XML | None | None |

---

## Why Style 1180's Placement Matters

Cedar County's style IDs run from **1122 through 1180**. Precinct 6's regular styles, **1142 through 1147**, were assigned as a consecutive six-number block.

Style **1180** jumps **38 numbers** past 1142. There are **32 numbers** between 1147 and 1180. It skips past every other precinct's range and sits at the very end of the countywide list, right after Precinct 13's styles **1177 through 1179**.

A continuation page programmed from the start would normally sit inside its own precinct's block. A style parked at the countywide tail, after Precinct 13, reads like an entry added after the initial election definition was locked. The results XML shows the placement. It cannot show when the style was created.

---

## Full Micro-Style Inventory Across the County

Style 1180 is not the only small style in the export. Nine ballot styles with **2\*** to **11\*** ballots sit at or near the tail of several precinct blocks.

### All Nine Micro-Styles

| Style ID | Precinct | Ballots Cast | Initiative 442 Votes | Local Races | Notable Anomalies |
|---|---|---|---|---|---|
| 1133 | Precinct 3 (4) | **3\*** | 0 For, 3 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD 96 | BOE SD 96 has 2\* write-ins |
| 1146 | Precinct 6 (8\_9) | **11\*** | 11 For, 0 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD 101 | All 11\* ballots marked For on 442. Does not carry the Hartington city races (Mayor, Council, Airport Authority), which appear only on Style 1142 |
| 1149 | Precinct 7 (9A) | **10\*** | 9 For, 1 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD 8 | Does not carry Fordyce Village, which appears on Style 1148 |
| 1152 | Precinct 8 (10\_11\_12) | **2\*** | 2 For, 0 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD 86 | BOE SD 86 has 6\* marks: 2\* for Dee Bratetic, 2\* for Travis J Mlady, 2\* write-ins |
| 1155 | Precinct 8 (10\_11\_12) | **9\*** | 8 For, 1 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD54 | None beyond its small size |
| 1156 | Precinct 8 (10\_11\_12) | **5\*** | 5 For, 0 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD 86 | BOE SD 86 has 4\* write-ins |
| 1158 | Precinct 8 (10\_11\_12) | **3\*** | 1 For, 2 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD54 | Every partisan vote on this style went to the Republican candidate |
| 1170 | Precinct 10 (17\_18) | **3\*** | 3 For, 0 Against, 0 over, 0 under | Present: 4 local contests, including BOE SD 45 | Every partisan vote on this style went to the Republican candidate |
| 1179 | Precinct 13 (21) | **2\*** | 2 For, 0 Against, 0 over, 0 under | Present: 5 local contests, including BOE SD54 | Every partisan vote on this style went to the Republican candidate. Does not carry Laurel Council, which appears on Style 1177 |

*Local races here means college board, natural resources district, public power district, educational service unit, school board, and city or village contests.*

**What the export shows about these nine styles.** All nine carry Initiative Measure 442 votes. All nine also carry local contests. In the XML, they are not stripped of local races. Some of them do not carry a city or village contest that the largest style in the same precinct carries, as noted above. But other styles in the same precincts also lack those contests, because precincts are split by district lines. The question that must be answered is why these small styles exist as separate style numbers. The election definition file would show how each one was set up.

---

## Three Reconciliation Flags

| Flag | Raw Numbers in XML | Why It Matters |
|---|---|---|
| **1. Every ballot is classified as Election Day** | Election Day: **4,050\***. Early Voting: **0**. Provisional: **0**. Every precinct lists its polling place as "Central Count - Election Day." | Cedar County is an all-mail county, so its ballots are processed by central count. Putting every ballot into one reporting group removes any ability to separate ballots by how they were returned in the XML. |
| **2. The Initiative 442 math gap matches Precinct 6 to the exact ballot** | Countywide 442: **3,250\*** For + **583\*** Against + **11\*** overvotes + **202\*** undervotes = **4,046\***. Ballots cast: **4,050\***. Gap: **4\***. Style 1142: **730\*** ballots. Style 1180: **726\*** positions. Gap: **4\***. | The countywide shortage on Initiative 442 is exactly the same size as the gap between Style 1142 and Style 1180 in Precinct 6. |
| **3. Precinct 6's blanks equal Style 1180's undervotes** | Precinct 6 blanksCast: **52\***. Style 1180 undervotes on 442: **52\***. Style 1180 blanksCast: **52\***. | The same count appears in the precinct blanks field and in the orphan style's undervote count. The blanks field is consistent with the orphan style's undervotes being counted as blank ballots for the precinct. The XML cannot show how that field was populated. |

---

## The Dixon County Contrast

Both Cedar County and Dixon County use ES&S DS450 scanners. Both ran the same election on the same night, with the same Initiative Measure 442. Their XML exports handled the extra Measure 442 sheets in different ways.

| | Dixon County | Cedar County |
|---|---|---|
| Extra Initiative 442 sheets | **634\*** | **726\*** |
| Where they were recorded | **17** zero-ballot shell styles (1492–1508) | **1** standalone orphan style (1180) |
| Link back to ballots | Each shell paired one-to-one with a regular style that carried the other contests, across 5 precincts | No parent link to Style 1142 |
| Ballot-count match | Each shell's 442 positions matched its paired regular style's ballot count exactly | Style 1180's 726\* positions are **4\*** short of Style 1142's 730\* ballots |
| Traceability | Preserved | Broken |

In **Dixon County**, the extra Measure 442 sheets were split across seventeen styles, each paired with a regular style, which preserved an exact ballot-count trace. In **Cedar County**, all **726\*** sheets were carved into one standalone orphaned ID with a zeroed cast count and no parent link. One county preserved traceability; the other broke it.

---

## What the Pending Records Request Will Answer

These are documented anomalies in the raw export file. The results XML alone cannot tell **modification** apart from **misconfiguration**. The **election definition file** and the **EMS (Election Management System) audit log** are the only documents that can show whether Style 1180 was programmed from the start or created during or after tabulation.

A public records request has been sent to the Cedar County Clerk under Nebraska Revised Statute § 84-712.07 for four sets of records:

- **The election definition file.** The setup file that defines every ballot style, contest assignment, and page layout before voting begins.
- **The EMS audit log** from October 1 through November 3, 2026. The timestamped system log of every setup change, import, and tabulation step.
- **The scanner manifest for Precinct 6.** The batch-level record of sheets scanned for Precinct 6, to account for the four-ballot difference between 730\* and 726\*.
- **Documentation on the two-page Initiative 442 layout.** Why Precinct 6 needed a second page for Measure 442 when Precinct 8 fit 33 contests onto one page.

Until those records are produced, the data shows an orphaned **726\***-position style parked at the countywide tail, a **4\***-ballot countywide math shortage tied to Precinct 6, and **52\*** blanks matching **52\*** undervotes. Those four records are what will answer how it happened.

---

*\*PRELIMINARY — UNOFFICIAL 2026 RESULTS (final = false). All 2026 figures are drawn from the Cedar County EVS Electionware Enhanced XML Results File (version 1.3, generated November 3, 2026, 11:46 PM) and are unofficial and not certified by the Nebraska Secretary of State. Style-level totals only, not a cast vote record. No voter IDs exist in the export. This report describes documented anomalies in the raw export file and makes no claim of wrongdoing by anyone.*
