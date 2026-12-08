# Data Jobs Market Dashboard (Power BI)

An interactive **Power BI** dashboard built on almost **479,000 data-job postings**. It shows which data roles are most in demand, what they pay, how often employers ask for a degree, how hiring changes during the year and where the jobs are.

> Coursework (CA1.3, Power BI Business Analytics Case Study) for the *Business Analytics and Intelligence* module, Postgraduate Diploma in Business Analytics, Atlantic Technological University (ATU), 2026.

![Executive overview](images/dashboard_page1.png)

## Business questions

1. Which data roles have the most job postings?
2. Which roles have the highest median salaries, and does the most advertised role pay the most?
3. Which roles most often post jobs without mentioning a degree?
4. How do postings change by month, and which roles drive the peak?
5. Which countries have the most postings?

## Headline KPIs

| Total job postings | Median annual salary | Median hourly salary | Postings with no degree mention |
|---|---|---|---|
| **478,895** | **$113,250** | **$47.62** | **32.5%** |

## Key insights

- **Demand is concentrated in three roles.** Data Engineer has about 129k postings, Data Analyst about 113k and Data Scientist about 98k.
- **Specialisation pays more than volume.** Senior Data Scientists (about $156k) and Machine Learning Engineers (about $155k) earn the highest median salaries. Data Engineers, the most advertised role, earn about $126k. Data Analysts are the second most in-demand role but have the lowest median salary among the main roles (about $90k).
- **Degree requirements vary by role.** About 47–49% of Cloud Engineer and Data Engineer postings don't mention a degree, while over 93% of Machine Learning Engineer and Data Scientist postings do.
- **Hiring is seasonal.** Postings peak in January and February, fall to their lowest point in November and pick up again in December.
- **Only about 13% of postings offer work from home.** The United States has the largest concentration of postings.

## Dashboard pages

| Page | Content |
|---|---|
| 1. Executive overview | KPI cards, most in-demand roles, highest-paying roles, global map of postings |
| 2. Trends | Monthly posting trend, peak demand month, trends by role, quarter slicer |
| 3. Education and remote work | Share of postings without a degree mention by role, work-from-home split |
| 4. Detail | Matrix of postings and median salary by role and quarter, company-level table, job schedule treemap |

Every page has a **Reset Filters** button, and the visuals cross-filter each other.

| | |
|---|---|
| ![Trends](images/dashboard_page2.png) | ![Education and remote](images/dashboard_page3.png) |

## Design and data decisions

- **Missing salaries were left blank, not set to zero**, so the medians use reported values only.
- **The median is used instead of the mean**, so that extreme salaries don't distort the picture.
- **No currency conversion was applied.** Salaries are shown as reported, so cross-country comparisons should be read with care.
- **"No degree mention"** means only that the advert doesn't mention a degree. It does not mean a degree isn't needed.

## Repository structure

```
├── Data_Jobs_Market_Dashboard.pbix        # open in Power BI Desktop (data model included)
├── report/Data_Jobs_Market_Report.pdf     # written analysis with dashboard screenshots
└── images/                                # dashboard pages
```

The source file (`job_postings_flat.csv`, about 139 MB) is not included, because GitHub limits files to 100 MB. The `.pbix` file already contains the imported data model. To refresh it, point the Power Query source to your own copy of the CSV.

Example DAX measure:

```dax
% No Degree Requirement =
DIVIDE(
    CALCULATE(COUNTROWS(job_postings_flat), job_postings_flat[job_no_degree_mention] = TRUE),
    COUNTROWS(job_postings_flat),
    0
)
```

## Skills shown

Power BI Desktop · Power Query (removing columns, splitting date and time, setting data types) · DAX measures (`COUNTROWS`, `CALCULATE`, `DIVIDE`) · KPI cards, map, matrix, treemap and slicer visuals · interactive navigation and cross-filtering · dashboard design and data storytelling

---
**Author:** Hebert Frangiotti, Business & Data Analyst, Cork, Ireland
