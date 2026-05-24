# HR Involuntary Separation Analysis

**Type:** Solo Individual Exam · Score: 11/10 (bonus point awarded)

## Overview
Built a Power BI dashboard to analyze involuntary separation patterns across 62,000 employees and 7,394 firings, using lift metrics, decomposition trees, and multi-dimensional subgroup analysis to identify evidence of discriminatory firing practices across VP leadership.

## Context
Simulated a legal discovery scenario: a group of fired employees alleged terminations were driven by age, gender, and ethnicity rather than performance. Task was to build a dashboard surfacing evidence of unfair firing practices and identify the VP most deserving of legal scrutiny.

## Dashboard Design
- **VP Overview** — compared workforce share vs involuntary separation share, surfacing VPs whose termination rates exceed their team size proportionally
- **VP Lift vs Company Average** — ranked all VPs by deviation from the organizational baseline
- **Four switchable subgroup views** — Tenure, Age, Ethnicity, and Gender lift metrics per VP per demographic segment
- **Decomposition Tree** — drilled into the largest drivers of separation rate elevation for any selected VP
- **Time-series trend view** — tracked involuntary separation rate by VP across years to detect escalating patterns

## Finding: Trudy Fitch
Identified **Trudy Fitch** as the primary target for legal investigation based on consistent disparity across multiple demographic dimensions simultaneously — not just an elevated overall rate.

| Dimension | Lift Value | Interpretation |
|---|---|---|
| Overall | 1.31x | 31% above company average |
| Age 60+ | 2.30x | More than double the company average |
| Tenure 10+ years | 3.69x | Nearly four times the company average |
| Ethnicity Group E | 3.28x | Confirmed largest driver by Decomposition Tree |
| Male employees | 1.51x | Above baseline |

## Key Argument
Other VPs had higher overall lift values, but Trudy Fitch demonstrated **consistent elevation across multiple demographic dimensions simultaneously** — the hallmark of systemic rather than incidental bias.

## Dataset
- **62,000** total employees
- **7,394** involuntary separations analyzed
- Multiple VPs, regions, pay types, and tenure bands

## Tech Stack
`Power BI` `DAX` `Decomposition Tree` `Lift Analysis` `Statistical Analysis`

## Files
- `HR_Separation_Analysis_Report.pdf` — Full recommendation report with visualizations
- `HR_Separation_Dashboard_Screenshot.png` — Dashboard preview
