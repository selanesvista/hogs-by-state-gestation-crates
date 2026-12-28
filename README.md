# Breeding Hogs by State and Gestation Crate Restrictions

A map of U.S. breeding hog inventory by state, with states that have retricted
gestation crates outlined in blue.

![Map of breeding hogs by state](hogs_by_state.png)

## The question
Where are the sows concentrated, and how much of that overlaps with
states that have restricted gestation crates?

## What the map shows
- Iowa (880,000) and North Carolina (750,000) hold the most breeding hogs,
  about 14.9% and 12.7% of the national total of 5.92 million.
- None of the 9 top breeding-hog states shown has a gestation crate restriction.
- Of the gestation restricted states, only Colorado, Michigan and Ohio have breeding-hog counts
  reported individually by USDA.

## Data sources
- **Hog inventory:** USDA NASS Quick Stats, Hogs and Pigs survey
  (breeding inventory, as of December 1, 2026), pulled through the Quick Stats API.
- **Gestation crate restrictions:** compiled by hand from the State statutes and rules,
- linked in gestation_laws.csv
  

## Method
1. Pulled state-level hog inventory from the NASS API.
2. Kept breeding hogs, cleaned the values and joined them to the ban table by state.
3. Calculated each state's share of the national total (including "Other states").
4. Mapped reported inventory with Plotly; ban states are outlined in blue.

## Limitations
- USDA reports some states only as "Other states" (430,000 heads combined,
  about 7% of the total), shown in gray. This includes several restriced states.
- Crate shares are old or advocacy-sourced; treat the range as a rough guide.
- Ban laws can have exceptions and phase-in dates; see the CSV for details.

## Run it yourself
Open the notebook in Google Colab and add your own free NASS API key
(quickstats.nass.usda.gov/api) as a Colab Secret named `NASS_KEY`.

## Files
- `hog_by_state.ipynb`: the notebook
- `gestation_laws.csv`: gestation laws table
- `hogs_by_state.png`: the finished map
- `crate_map_feed.png`: finished map for social media feed

## About
Built by Dana as part of a portfolio on animal agriculture data.
