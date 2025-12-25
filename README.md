# US Tax Administration Cost Visualization

Interactive visualization showing the true cost of collecting taxes in America - including both government administrative costs and taxpayer compliance burden.

## Live Demo

Open `index.html` in a browser, or serve locally:

```bash
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Features

### Three Views
1. **Total Burden** - $591B annual cost to collect $7.5T in taxes
2. **Efficiency Comparison** - Cost per $100 collected for each tax type
3. **System Complexity** - 55 different taxes across 13,000 jurisdictions

### Taxpayer Tiers
Compare impact across income levels:
- **Rich** ($100k+/year) - 48 taxes apply, 55.5 hours/year compliance
- **Working Poor** ($24k/year) - 39 taxes apply, 21.5 hours/year
- **Broke** ($0/year) - 15 taxes apply (consumption taxes only)

### Cost Toggle
Switch between:
- **Gov Only** - Just government administrative cost
- **Total** - Government + your compliance burden (time, fees, software)

## Data Sources

- [IRS Data Book 2024](https://www.irs.gov/pub/irs-pdf/p55b.pdf)
- [Tax Foundation](https://taxfoundation.org/data/all/federal/irs-tax-compliance-costs/)
- [WA Dept of Revenue Study](https://dor.wa.gov/retailers-cost-collecting-and-remitting-sales-tax-study)
- [Tax Policy Center](https://taxpolicycenter.org/briefing-book/how-do-state-and-local-property-taxes-work)
- [SSA Administrative Costs](https://www.ssa.gov/oact/STATS/admin.html)
- [CA Legislative Analyst's Office](https://lao.ca.gov/reports/2012/tax/property-tax-primer-112912.aspx)
- [NTU Foundation](https://www.ntu.org/foundation/detail/taxpayers-will-spend-71-billion-hours-464-billion-on-tax-compliance-in-2025)

## Key Findings

| Metric | Value |
|--------|-------|
| Total tax revenue | $7.5 trillion/year |
| Compliance cost (private) | $546 billion/year |
| Government admin cost | $45 billion/year |
| **Total collection burden** | **$591 billion/year (7.9%)** |
| Hours spent on taxes | 7.9 billion hours |
| Tax gap (uncollected) | $696 billion |

## Tech Stack

- Single HTML file with embedded CSS/JS
- D3.js for data visualization
- No build process required
