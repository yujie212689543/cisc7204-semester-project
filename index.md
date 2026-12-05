---
title: Gu Yujie | CISC7204 Semester Project
description: Visitor arrivals and hotel performance in Macao - a reproducible data science project.
---

# Gu Yujie

## CISC7204 Semester Project

**Analyzing Visitor Arrivals and Hotel Performance in Macao: Interactive Visualization of Public Data**

Class G, Team 04. Six members. I was team secretary and report lead.

Macao's tourism collapsed in 2020 and came back unevenly. This project asks a narrow question of two official datasets: when visitor arrivals returned, did hotel demand follow, and did the composition of visitors change while the totals recovered? The short answer is that volume recovered almost fully, but the traveller did not stay the same.

| | |
|---|---|
| **Data** | Two DSEC datasets: visitor arrivals by source market and visitor type; hotel occupancy |
| **Coverage** | 93 monthly observations, January 2019 to September 2026 |
| **Deliverables** | 4 result tables, 6 charts, a 39-page report, notebooks and a codebook |
| **Repository** | [cisc7204-Class_G-Team_04](https://github.com/yujie212689543/cisc7204-Class_G-Team_04) |

## The question

1. Did visitor arrivals and hotel occupancy recover to their 2019 level?
2. Did the type of visitor change during the recovery?
3. How closely do overnight visitors and hotel occupancy move together?

## The data

We used two official Statistics and Census Service (DSEC) datasets and integrated them on a shared month key into a single panel. Coverage runs from January 2019 to September 2026, which gives a clean 2019 baseline, a disruption period from 2020 to 2022, and a recovery period from 2023 onward.

Three data decisions shaped the analysis. A missing hotel file for January 2025 was replaced with the official file rather than interpolated. The 2026 figures stop in September, so they are reported as year-to-date and never compared with a full year. The Individual Visit Scheme is a subgroup of Mainland China, so counting it separately would double-count those visitors.

## What we found

### 1. Recovery is near, not complete

![Monthly visitor arrivals and hotel occupancy in Macao, 2019-2026](https://raw.githubusercontent.com/yujie212689543/cisc7204-Class_G-Team_04/main/outputs/figures/F1_trends_and_occupancy.png)

An average month in 2019 had 3.28 million visitors and 90.8% hotel occupancy. Between 2020 and 2022 those figures fell to 0.54 million and 38.7%. From 2023 onward they returned to 3.01 million and 86.6% - close to the 2019 level, but measurably below it.

The recovery is also uneven across the calendar. Measured against the same month of 2019, the index climbed from single digits in 2020 to about 90 through 2024, and passed 100 in several months of 2025 and 2026. August 2026 reached 124, meaning 24% more arrivals than in August 2019.

![Visitor recovery index relative to the same month in 2019](https://raw.githubusercontent.com/yujie212689543/cisc7204-Class_G-Team_04/main/outputs/figures/F6_recovery_index_2019.png)

### 2. The traveller changed

![Source-market composition by period](https://raw.githubusercontent.com/yujie212689543/cisc7204-Class_G-Team_04/main/outputs/figures/F3_source_market_composition.png)

The source mix narrowed during the recovery. Mainland China accounted for 71.2% of arrivals, Hong Kong for 20.0% and Taiwan for 2.4%, with the remaining markets in low single digits. The same markets that dominated in 2019 dominate again, but the share held by Mainland China is higher than it was in the baseline period.

![Same-day and overnight visitors](https://raw.githubusercontent.com/yujie212689543/cisc7204-Class_G-Team_04/main/outputs/figures/F4_visitor_type_composition.png)

The more interesting change is in the type of visitor. The overnight share sat around 45-50% before 2020, spiked to about 60% in 2022 when almost everyone still travelling stayed overnight, and has drifted down to roughly 40% since. More people are arriving, but a larger fraction of them are day trippers. The headline total hides that.

### 3. Volume alone is a weak lens

![Overnight visitors and hotel occupancy](https://raw.githubusercontent.com/yujie212689543/cisc7204-Class_G-Team_04/main/outputs/figures/F5_overnight_vs_occupancy.png)

Across all ninety-three months, overnight visitors and hotel occupancy move together: a Pearson correlation of 0.960 and a Spearman correlation of 0.942. The relationship is strong, but these are monthly totals of two aggregates from the same tourism system. The chart supports association, not causation, and the report says so explicitly rather than implying a causal mechanism.

## How the visuals were checked

Every chart was reviewed against Alberto Cairo's five tests: is it truthful, is it functional, is it beautiful, is it insightful? The axes, units, labels, sources and underlying data were checked for each figure, and a short written review is stored beside the notebook. The default assumption was that a chart that looked clean could still mislead, so the review came after the chart was finished rather than before.

## My contribution

My work was mainly communication rather than modelling. I recorded the team's decisions, consolidated the report and the slide narrative, prepared the presentation script, reviewed the causal language around the overnight-visitor and occupancy finding, and coordinated rehearsal. I also worked on the correlation chart itself and removed wording that implied one variable caused the other.

The part I care most about is the same part that was hardest: turning six people's separate analyses into one consistent story that matched the reviewed results.

## Reproducibility

The repository is public and contains the raw and processed data, the notebooks, a data dictionary and codebook, the report, and a README with the exact steps needed to rebuild every figure. Twelve package integrity checks pass. Anyone with the repository can reproduce the analysis from the source files rather than trusting screenshots.

[View the project repository](https://github.com/yujie212689543/cisc7204-Class_G-Team_04)

## Limitations and what comes next

The panel ends in September 2026, so 2026 is incomplete by construction. Correlation between two monthly aggregates cannot identify direction or cause, and the source-market data does not explain why the overnight share fell - that would need visitor-spending or length-of-stay data we did not have.

Next I want to turn the report into a two-minute narrative for a reader outside the course, add the Assignment 01 and 02 work as separate case studies, and add automated checks so a reviewer can verify every number in a single command.

## About this site

This page documents the CISC7204 semester project. It is built with Jekyll and published from the [portfolio repository](https://github.com/yujie212689543/data-science-portfolio); every figure is loaded directly from the project repository, so the images on this page and the images in the analysis are the same files.
