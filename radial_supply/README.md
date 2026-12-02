# Nearby apartment deliveries by company, quarterly (radial supply analysis)

New apartment deliveries within a scaled radius of each REIT's own communities, by quarter, 1Q23 to 4Q27. Snapshot: 2 December 2026.

| File | What it holds |
|---|---|
| `radial_deliveries_pct_of_local_stock_by_quarter.csv` | Deliveries in the quarter as % of local apartment stock, by company (wide) |
| `radial_deliveries_units_per_community_by_quarter.csv` | Units delivered nearby per community in the quarter, by company (wide) |
| `radial_deliveries_total_units_by_quarter.csv` | Total units delivered within any of the company's community radii in the quarter, each project counted once (wide) |
| `radial_deliveries_units_summed_across_communities_by_quarter.csv` | Units delivered near each community, summed across the company's communities (a project near several communities is counted once for each), by quarter (wide) |
| `radial_deliveries_by_company_quarter_long.csv` | Both measures in long form, with community counts and actual/forecast flag |

Companies: VMRK (Vivmark Residential, with legacy AvalonBay and legacy Equity Residential communities also shown separately), ESS, UDR, CPT, MAA.

## Method
- **Supply:** apartment properties of 20+ units completed or scheduled for completion, mapped by location. Delivery dates for projects under construction are adjusted for construction delays (each project's completion date drawn from build times of similar-sized projects completed 2023–26), with phased openings and researched dates for large projects.
- **Uncaptured supply:** forecast quarters include an allowance for supply not yet in the pipeline data, based on how far past forecasts were revised up (Sunbelt deliveries scaled by 1.30).
- **Radius:** each community gets a radius that captures roughly the same amount of existing apartment stock (~10,300 units), so dense urban and suburban communities are comparable. A community's own development is excluded from its nearby supply.
- **% of local stock:** units delivered within the radius in the quarter divided by the community's local stock (20+ unit buildings).
- **Company figure:** communities weighted by the company's 3Q26 same-store NOI share by region, and by units within each region.
- **Quarters:** 1Q23–3Q26 are completed deliveries; 4Q26–4Q27 are forecast. Later forecast quarters are likely understated, as projects not yet started are not in the pipeline.

## Caveats
- **Total units vs % of local stock can move in opposite directions.** Total units count each project once across the whole footprint, so they are dominated by the largest-volume metros and scale with footprint size. The % series weights each region by same-store NOI share. Example: VMRK's total nearby units fall about 10% in 2027 (NY/NJ and Los Angeles decline), while its NOI-weighted share of local stock edges up (Seattle, Boston and Northern California rise). Use the % series to compare companies.
- **Summed vs total units:** the summed file counts a project once per nearby community, so it runs at about 1.4-3x the total-units file, more for tightly clustered portfolios (ESS ~2.5-3x, VMRK and MAA ~2x, UDR and CPT ~1.5x). It measures total competing supply faced by the communities, not new supply in the market. Example: VMRK 2027 vs 2026 is about -10% on total units and about +1% summed, as more of its 2027 supply lands near clusters of its communities.
- Forecast timing for individual large projects drives some regions (for example, Seattle: a 927-unit tower is modelled as 50% in April 2027 and 50% in August 2027).
- Annual sums of quarters differ slightly from trailing-twelve-month figures quoted elsewhere because the 12-month windows differ.
- Source data: CoStar property data; Company filings (3Q26 same-store NOI by region).
