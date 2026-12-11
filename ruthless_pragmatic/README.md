# Renovation returns vs. eviction exposure (ruthlessly pragmatic edition)

A terse, decision-focused edition of the renovation analysis in `../04_eda.ipynb`,
with a supplementary eviction analysis (H4). Sections 1–4 use the same data,
calculations and results as `04_eda.ipynb` (all 16 text outputs are identical).
Only the wording, the cold chart palette (grays, blue map fills) and the chart titles differ.

- `ruthless_pragmatic.ipynb`: the analysis.
- `images/`: charts saved by the notebook.
- `deck/deck.html`: the slide deck (12 slides) as a standalone page. Open it in a
  browser; arrow keys or clicks move between slides, and printing gives one slide per page.
  Speaker notes are in the `<aside>` of each slide. `deck/source/` holds the original
  Claude artifact files (`deck.json`, `deck.css`, `slides/`); the live, editable deck is
  https://claude.ai/artifact/TJtvMczfJHL4GK35CqJMSC (private to its owner until shared).

## H4: eviction data (downloaded to `../data/` on first run, gitignored)

| File | Source | Licence |
|---|---|---|
| `eviction_lab_WA_tracts.csv` | Eviction Lab, Princeton University, legacy validated tract data | ODC-BY 1.0 |
| `eviction_lab_US_counties.csv` | Eviction Lab, legacy validated county data | ODC-BY 1.0 |
| `census_tract_zcta_rel_2010_WA.csv` | US Census Bureau, 2010 ZCTA–tract relationship file (WA rows) | public domain |
| `census_zcta_place_rel_2010_WA.csv` | US Census Bureau, 2010 ZCTA–place relationship file (WA rows) | public domain |
| `census_places_WA.txt` | US Census Bureau, WA place FIPS codes and names | public domain |

Citation: Gromis, A., Fellows, I., Hendrickson, J. R., Edmonds, L., Leung, L., Porton, A., and Desmond, M.
*Estimating Eviction Prevalence across the United States.* Princeton University Eviction Lab, 2022.
https://data-downloads.evictionlab.org

Method and caveats:
- **Years.** King County has eviction data for 2013 and 2015, but not 2014. The two years are averaged to bracket the May 2014 – May 2015 sales period.
- **Tract to ZIP.** Tracts are mapped to ZIP areas (2010 ZCTAs) by each tract's share of housing units. Each ZIP is assigned to the city holding most of its homes.
- **Measures.**
  - *Success share* (main metric): judgments ordering the renter to leave ÷ filings, i.e. how often an eviction case succeeds in an area. ZIP codes with fewer than 20 filings a year are flagged and left out of the tests; cities are shown only with at least 50 filings a year.
  - *Filing rate* and *judgment rate* per 100 renter households: context only.
- **Data quality.**
  - Eviction Lab flags all King County tract rows as likely undercounts (`low.flag`).
  - The US comparison covers only the 991 counties with legacy data.
  - The counts are mostly unpaid-rent cases, not renovation terminations.
- **Law.** The legal requirements (RCW 59.18.650 / 59.18.200; Seattle Just Cause Eviction and Tenant Relocation Assistance ordinances, SDCI Director's Rule 4-2025) are as of 2025, not 2014–15. Other cities' and unincorporated King County ordinances were not checked. This is not legal advice.

Other differences from `04_eda.ipynb`: no interactive Plotly map.

Run from this folder (needs internet for the first-run downloads and the map tiles):

    uv run --with nbconvert jupyter nbconvert --to notebook --execute --inplace ruthless_pragmatic.ipynb
