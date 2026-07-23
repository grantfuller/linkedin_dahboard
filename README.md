# HR Analytics Dashboard

An interactive HR analytics dashboard built as a single **standalone HTML file** — no build tools, no server, no dependencies beyond Chart.js loaded from CDN.

**Live demo:** [grantfuller.github.io/linkedin_dahboard](https://grantfuller.github.io/linkedin_dahboard/)

---

## Features

- **4 KPI cards** — Current Headcount, Turnover Rate, Avg Tenure, Open Requisitions
- **4 interactive charts** — Monthly Turnover Rate, Headcount by Department, Time-to-Hire Trend, Employee Engagement Score
- **Dynamic filters** — Filter by Department, Level, and Time Period (Monthly / Quarterly / Yearly / All Time / Custom Range)
- **Drill-down** — Selecting a specific department switches the headcount bar chart to show a breakdown by level
- **Real-time updates** — All KPIs and charts react instantly to any filter change
- **Responsive design** — Works on desktop and mobile
- **Dark green theme** — Professional, easy on the eyes

## Data

All data is **synthetic** — randomly generated using a seeded PRNG (mulberry32) to produce consistent, realistic values across 7 departments × 4 levels × 36 months:

| Metric | Range |
|---|---|
| Monthly turnover rate | 0.5% – 3.0% |
| Time-to-hire | 25 – 40 days |
| Engagement score | 3.5 – 4.2 / 5.0 |
| Headcount (total) | 1,247 |

Seasonal patterns are built in:
- Hiring peaks in **Aug–Sep** and **Jan–Feb**
- Turnover rises in **Q2** (Apr–Jun)
- Engagement dips slightly in **Nov–Dec**

## Tech Stack

- **Chart.js 4.4.7** — loaded from CDN
- **Vanilla JavaScript** — no frameworks
- **CSS** — single inline stylesheet, dark theme
- No build step, no bundler, no server

## Usage

Open `index.html` in any modern browser — that's it.

## Portfolio Note

This dashboard was built as a **portfolio piece** for LinkedIn. All numbers are fabricated to demonstrate data visualization and interactive filtering capabilities.

## License

MIT
