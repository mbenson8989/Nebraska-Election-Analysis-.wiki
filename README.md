# README: Start Here

Welcome. If you've never seen this analysis before, this page is for you. It explains what you're looking at, where the numbers come from, and how to read them.

> **\*2026 figures are marked with an asterisk.** They are unofficial and not yet certified by the Nebraska Secretary of State, so they may still change.

## Where the numbers come from

Every number on this wiki comes directly from the **[Nebraska Secretary of State](https://sos.nebraska.gov/)**, from its official website. Nothing is estimated or made up. The sources are:

- The 2022 General Canvass Book (certified results)
- The voter registration count reports as of Nov 1, 2022 and Nov 1, 2026
- The 2026 results site and county reports (unofficial\*)

## See the data for yourself

You don't have to take our word for it. Open **[93 County PDF Information](93-County-PDF-Information)** in the sidebar, or go straight to the **[93-county PDF](https://raw.githubusercontent.com/mbenson8989/Nebraska-Election-Analysis-/main/Nebraska_93_County_Democratic_Registration_and_Vote_Change.pdf)**. It lists every county: its registered Democrats, its Democratic votes for governor and its total ballots, for 2022 and 2026\*. You can check any line against the Secretary of State's own files.

## This is a hypothesis, not a verdict

Please read this part carefully. **What you'll find here is a hypothesis, not settled fact.**

If election manipulation exists, it would not be one simple thing. It would be multifaceted, with several methods working together. This analysis looks through one lens only: how votes line up with voter registration. A gap between the two is a pattern worth checking. It is not proof of anything by itself, and it says nothing about who did what or why.

For fairness, here is one check that came out clean: in Cedar County, a hand count of 1,768 ballots matched the machine count.

## The story behind the numbers

Numbers make more sense with the story behind them. Morissa tells that story in her hypothesis write-up on Substack: **[The Election Equation. And Plan.](https://moebenson.substack.com/p/the-election-equation-and-plan)** You can find more of her writing on **[Morissa Benson's Substack](https://moebenson.substack.com/)**.

## What you're looking at, in plain terms

**The basic idea.** In each county, we compare two things:

1. What share of the vote went to the Democratic candidate for governor.
2. What share of registered voters are Democrats.

The difference between those two is the **gap** (we call it G). Then we check how much the gap changed from 2022 to 2026. That change is called **ΔG** (say "delta G," which just means "change in G").

**Why it's called reverse-factoring.** We work backward from the result. We start with the votes that were counted. Then we take out what registration alone would explain. What's left over is the **residual**: the votes that registration doesn't account for.

**A real example: Cedar County.**

- The Democratic share of the governor vote rose from 12.07% to 17.20%\*, up 5.13 points.
- The Democratic share of registered voters fell from 16.98% to 14.30%, down 2.68 points.
- Votes went up while registration went down. Put together, that's a change of **+7.81\* points**.

**Statewide**, registered Democrats fell from 345,292 to 331,558 (down 4.0%). Democratic votes for governor rose from 242,006 to 328,305\* (up 35.7%\*).

## How Morissa worked it out

Morissa isn't a mathematician. She sees patterns. Here is what she did:

1. She lined up the Secretary of State's numbers county by county.
2. She graphed all the counties together and drew the line that fit them best.
3. That line gives each state its own fitted numbers: a multiplier and an offset. No two states share them.

For Nebraska, the line is the **Surplus Equation**:

**S = 0.36 × (D/100) + 1.5**

Here S is the surplus in percentage points, and D is the Democratic share of registration as a percent. The details are on the **[Locked Nebraska Formula](Locked-Nebraska-Formula)** page.

She used AI to speed up the work, but not to decide anything. Every result was checked against the raw Secretary of State files.

## Where to go next

- [Home](Home): the overview
- [Cedar County Audit](Cedar-Audit): where it started
- [Floor and Ceiling Counties](Floor-and-Ceiling): the counties at each end
- [Bottom-Up Reverse Math](Reverse-Math): the step-by-step math
- [Graphs](Graphs): the charts
- [93 County PDF Information](93-County-PDF-Information): the data table
- [Locked Nebraska Formula](Locked-Nebraska-Formula): the equation and a fill-in-the-blank template
