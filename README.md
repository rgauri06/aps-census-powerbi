# APS Employee Census 2025: Workforce Group Dashboard

![Dashboard screenshot](<img width="673" height="380" alt="dashboard" src="https://github.com/user-attachments/assets/befeb3f3-1e05-4232-8cd5-852abfa4d5ad" />)

[View the live dashboard](#) <!-- replace # with your link -->

## About this project

I built this Power BI dashboard to explore how employee experiences differ across groups in the Australian Public Service. It uses the public 2025 APS Employee Census data, which 151,771 APS employees answered.

The goal is to show what different groups reported compared with everyone else. The dashboard is descriptive: it points to where groups differ, not why.

## What the dashboard shows

The page is split into two parts.

**Experiences.** What people reported going through, shown as the % of people affected (higher is worse):
- Working above capacity
- Often or always stressed
- Feeling burned out
- Wanting to leave their position
- Experiencing bullying or harassment
- Experiencing discrimination

**Opinions.** How people rated their workplace, shown as the % who agreed (higher is better). The 26 agree/disagree statements are grouped into four themes:
- Engagement and job
- Leadership
- Ways of working and culture
- Wellbeing

## How to use it

- **Filter** by gender, age group or classification to choose who you're looking at.
- **Choose an experience** to see the selected group against the APS-wide benchmark, and the difference in percentage points.
- **Compare groups by** classification, gender or age group to see every group side by side.
- **Choose a theme** to see how the selection answered each statement, and how each group compares in the heatmap.
- The donut shows what share of all respondents the current selection represents.

The APS-wide benchmark stays fixed when you filter, so every comparison is against the same baseline.

## How I built it

- Prepared the data in Python and Power Query, reshaping the survey file into a simple star-schema model.
- Cut the census down from 42 to 28 questions by removing repeated items and keeping the most relevant parts of multi-part questions.
- Grouped answers into positive, neutral and negative. For the burnout statement the scale is reversed, because disagreeing is the positive answer.
- Wrote DAX measures for the percentages, the benchmark comparison, the percentage-point differences and the dynamic titles.
- Checked my overall figures against the APSC's published 2025 results.

## Data notes

- Percentages are based on the people who answered each question. Skipped answers are left out, not counted as negative.
- Results based on fewer than 10 people are hidden to protect privacy.
- "Not answered" for classification or age is excluded from group comparisons. "Prefer not to say" is kept as its own group.
- The public file has no agency names, so results are APS-wide.
- The heatmap shading is a visual guide to the size of a difference, not a statistical significance test.

## Tools

Power BI Desktop · Power Query · DAX · Python

## Data source

2025 APS Employee Census, Australian Public Service Commission. Available at [data.gov.au](https://data.gov.au/data/dataset/2025-aps-employee-census) under a [Creative Commons Attribution 3.0 Australia](https://creativecommons.org/licenses/by/3.0/au/) licence.

I reduced, reshaped and recoded the data for this analysis. This is an independent project and is not endorsed by the APSC.
