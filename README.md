# Development and Displacement in Philadelphia

Predicting where new construction is heading in Philadelphia, and where it overlaps with displacement risk. 

Final project for **MUSA 5080: Public Policy Analytics** at Penn; [see the full report here](https://steelekatie.github.io/philly-development-displacement/){target="_blank"}.

By **Katie Steele**, **Talyah Pierce**, **Maya Lis**, and **Yuqi Zhang**

## Summary
We built a model that ranks 1,000-foot grid cells across Philadelphia by expected new construction permits, then combined it with a displacement risk score to find where development pressure overlaps with vulnerable residents.

- The model's top 10% of cells captured about three quarters of new construction permits, including on 2026 data it never saw.
- Zoning approvals were the strongest early signal of new development.
- The highest-risk areas surround the city's busiest development areas.

## Data
All publicly available, from OpenDataPhilly and the U.S. Census Bureau
- City of Philadelphia building and zoning permits and real estate transfers
- Philadelphia neighborhood boundaries
- American Community Survey 5-year estimates, via `tidycensus`
