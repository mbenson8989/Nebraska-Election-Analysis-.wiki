**[All States — Election Analysis Index](https://github.com/mbenson8989/Election-Integrity-Research/wiki/All-States-Election-Analysis-Index)** · [State Directory](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/State-Directory)

# Nebraska 2022 vs 2026 Governor Race: ΔG Method

> 📥 **[Resources](Resources)**: 93 county clerk letters, voting equipment by county, Secretary of State data sources, shareable graphics, and Substack links. A letter to the Nebraska Attorney General will be posted there when the PDF and Word files are ready.

**Version 2, built Nov 19 2026 08:02 CST**

This is the public case file on a structural pattern in Nebraska's 2026 election data. It is built from official Nebraska Secretary of State canvass and voter registration records and from county tabulator exports. It follows one question from one county to a second county: why did Democratic votes rise while Democratic registration fell? It makes no claim about intent or cause. Every unofficial 2026 figure is marked with an asterisk (\*).

> **\*2026 figures are unofficial and not certified by the Nebraska Secretary of State.** Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. 2022 registration is the Nov 1, 2022 SOS VR report (election time). These pages measure a pattern; they make no claim about intent, fraud or cause.

## Where It Started — Cedar County

Start with Cedar County. This small all-mail county is where the equation was developed and first observed.

From 2022 to 2026, registered Democrats in Cedar County fell from 976 to 826. Over the same period, Democratic votes in the governor race rose from 466 to 681\*. Fewer registered Democrats, more Democratic votes. See the [Cedar County Audit](Cedar-Audit) for what Cedar's routine manual audit covered and found.

The same pattern shows up statewide. The table below is supporting evidence.

### Statewide at a glance

| Measure | 2022 | 2026* | Change |
|---|---|---|---|
| Democratic registration (Nov 1) | 345,292 | 331,558 | −13,734 (−4.0%) |
| Democratic governor votes | 242,006 | 328,305* | +86,299* (+35.7%) |
| Total ballots | 682,716 | 779,763* | +97,047* (+14.2%) |

Cedar's registration rolls and vote totals show the gap. Ballot-level records, such as the cast vote record, would show how each ballot was marked.

> **Cedar County XML Update:** Cedar County's enhanced XML results file shows **726\*** Initiative 442 vote positions isolated in orphan style 1180, which is credited with zero ballots. Countywide, Initiative 442 falls short of ballots cast by exactly **4\***, the same gap between style 1142's 730\* ballots and style 1180's 726\* positions. Precinct 6's **52\*** blanks match style 1180's **52\*** undervotes on 442. [Read the full Cedar County 726-Ballot Orphan breakdown](Cedar-County-726-Ballot-Orphan).

## The Equation

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). Data: Nebraska Secretary of State (SOS) canvass books, VR Statistics Count Reports, county official reports and the SOS results site, compiled 19 Nov 2026.

The [Locked Nebraska Formula](Locked-Nebraska-Formula) measures the gap in three steps.

1. **G** = the Democratic vote share of the governor race minus the Democratic share of registered voters.
2. **ΔG** = how much G changed from 2022 to 2026\*.
3. **Residual** = ΔG minus the drop in the Democratic registration share. This is what is left after taking out the loss expected from fewer registered Democrats.

In Cedar County, ΔG is +7.81\* points. The Democratic registration share fell 2.68 points. The residual is 7.81 − 2.68 = 5.13\* points.

The equation measures the gap. Ballot images and the cast vote record would show how the ballots behind that gap were marked.

## How It Was Built Bottom-Up

The equation was checked one step at a time, from one county outward. The [Bottom-Up Reverse Math](Reverse-Math) page shows each step:

1. Cedar County
2. The 10 all-mail counties in the 3rd Congressional District (CD3)
3. All of CD3
4. Statewide, as shown in the table above

ΔG is positive in all 10 of the all-mail CD3 counties, and in 77 of the 79 counties that lie wholly in CD3.

The pollbook and cast vote record for each county would show which voters and which ballots sit behind this wider pattern.

## Dixon County — The Second Data Point

In Dixon County's tabulator export, seventeen ballot styles (1492\*–1508\*) carried Initiative 442 votes while showing zero ballots credited. Each of those seventeen styles matched a regular style's ballot count exactly. Together they hold 634\* Initiative 442 vote positions: 497\* For, 102\* Against, 1\* overvote and 34\* undervotes. The seventeen regular styles they pair with sit in 5 precincts and hold 634\* ballots. That is 58.0% of the 1,094\* ballots cast in those five precincts.

In plain terms, votes showed up under style numbers that had no ballots, and the number of those votes matched the ballots on the paired regular styles exactly. See the [Dixon County Election Analysis 2026](Dixon-County-Election-Analysis-2026).

Dixon County is where the equation was confirmed by independent tabulator-level data. The shell styles and their exact pairing are evidence presented in the tabulator export. Cedar showed a gap between registration rolls and vote totals at the county level. Dixon shows a gap inside one county's tabulator output, between ballot style IDs and ballot counts. Dixon is not a repeat of Cedar. It is a different kind of evidence: a style-level tabulator export instead of registration rolls. It shows the same structural pattern, and that is what makes the equation hold.

The export alone cannot show why those seventeen styles were created. That needs the election-definition files, L&A test records and tabulator event logs. Dixon County and the Dixon County Attorney have been asked for a full forensic audit of the ballots. This step is awaiting the forensic audit.

## What The Two Counties Together Show

- **Cedar** = registration rolls vs vote totals.
- **Dixon** = tabulator style IDs vs ballot counts.

Different data. Same kind of gap. Same direction.

Two counties, two different data types, one equation, one direction. The Cedar registration data is where the equation was first observed. The Dixon tabulator data is where it was confirmed. Neither makes a claim about intent or wrongdoing.

The forensic audit of the ballots, which is still awaited, would add the ballot images, cast vote record and pollbook behind these numbers.

## What Records Would Settle It

The evidence is presented. What remains is awaiting the forensic audit. Dixon County and the Dixon County Attorney have been asked for a full forensic audit of the ballots.

These records would add the ballot-level detail:

- **Cedar County:** the cast vote record, which is the ballot-level record of how each ballot was marked.
- **Dixon County:** the ballot-setup (election-definition) files, scanner and tabulator logs, logic-and-accuracy test records, pollbook and absentee records, and ballot images or the cast vote record.

These records would show how each ballot was marked, who was issued a ballot, and how the ballot styles were set up.

## Where To Go From Here

- [Floor and Ceiling Counties](Floor-and-Ceiling): the counties at the top and bottom of ΔG
- [Graphs](Graphs): ΔG scatter, slope chart, stacked bars, vote-share vs registration-loss bars
- [93 County PDF Information](93-County-PDF-Information): the 93-county table of registration, votes and ballots, with percent changes (PDF download)
- [Resources](Resources): clerk letters, voting equipment, SOS sources, graphics, and Substack links
- [Attorney General Hilgers Quid Pro Quo Report](Attorney-General-Hilgers-Quid-Pro-Quo): the brief on campaign contributions, official acts on Initiative Measures 440 and 441, and prior written warnings involving Attorney General Mike Hilgers

These pages add detail. The forensic audit records would add the ballot-level evidence.

---

\*2026 figures are unofficial and not certified by the Nebraska Secretary of State.
