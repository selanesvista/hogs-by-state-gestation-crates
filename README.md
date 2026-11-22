# Breeding Hogs by State and Gestation Crate Bans

A map of U.S. breeding hog inventory by state, with states that have banned
gestation crates outlined in blue.

![Map of breeding hogs by state](Breeding_Hogs_By_State_Gestation_Crate_Ban.png)

## The question
Where are the sows concentrated, and how much of that overlaps with
states that have banned gestation crates?

## What the map shows
- Iowa (840,000) and North Carolina (760,000) hold the most breeding hogs,
  about 14% and 13% of the national total of 5.87 million.
- None of the top breeding-hog states shown has a gestation crate ban.
- Of the ban states, only Michigan and Ohio have breeding-hog counts
  reported individually by USDA.

## Data sources
- **Hog inventory:** USDA NASS Quick Stats, Hogs and Pigs survey
  (breeding inventory, as of September 1, 2026), pulled through the Quick Stats API.
- **Gestation crate bans:** compiled by hand from the ASPCA's
  state-by-state farm animal confinement laws. See
  `gestation_crate_bans_by_state.csv`.

## Method
1. Pulled state-level hog inventory from the NASS API.
2. Kept breeding hogs, cleaned the values and joined them to the ban table by state.
3. Calculated each state's share of the national total (including "Other states").
4. Mapped reported inventory with Plotly; ban states are outlined in blue.

## Estimates versus reported data
- **Reported:** the map colors are USDA's reported breeding-hog inventory.
- **Estimated:** the hover text shows a modeled range of sows in gestation
  crates: breeding inventory × 55% (low) to 83% (high). The low end reflects
  advocacy-group estimates that about 45% of U.S. sows are already out of
  crates (Animal Wellness Action / Center for a Humane Economy, April 2026).
  The high end reflects an older industry survey of large operations in which
  about 17% of sows were in group housing (Better Farming, 2012). Neither is
  a measured count, and nobody publishes crate counts by state.

## Limitations
- USDA reports some states only as "Other states" (609,700 head combined,
  about 10% of the total), shown in gray. This includes several ban states.
- Crate shares are old or advocacy-sourced; treat the range as a rough guide.
- Ban laws can have exceptions and phase-in dates; see the CSV for details.

## Run it yourself
Open the notebook in Google Colab and add your own free NASS API key
(quickstats.nass.usda.gov/api) as a Colab Secret named `NASS_KEY`.

## Files
- `hog_by_state.ipynb`: the notebook
- `hogs_state.csv`: data pulled from the API
- `confinement_bans_by_state.csv`: ban laws table
- `Breeding_Hogs_By_State_Gestation_Crate_Ban.png`: the finished map

## About
Built by Dana as part of a portfolio on animal agriculture data.
