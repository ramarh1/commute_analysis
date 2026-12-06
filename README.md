# Port St. Lucie Commute Analysis

This project explores commute times and population density in and around Port
St. Lucie, Florida, using U.S. Census data. The notebook compares Census tracts
with ZIP Code Tabulation Areas (ZCTAs).

## Setup

The notebook has been run with Python 3.11.9. From the project root, create a
virtual environment and install the dependencies:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

In VS Code, install the Python and Jupyter extensions and select the `.venv`
Python environment as the notebook kernel.

Request a [Census API key](https://api.census.gov/data/key_signup.html) and
create a `.env` file in the project root:

```text
CENSUS_API_KEY=your_api_key_here
```

Keep the key private. The `.env` file is ignored by Git.

## Run the analysis

Open [fetch_and_calculate_data.ipynb](notebooks/fetch_and_calculate_data.ipynb)
and run the cells in order. An internet connection is required to retrieve the
Census API data, boundaries, and land-area files. The notebook displays tables
and charts inline; it does not automatically export them.
The city geography section defines shared Census and labeling helpers used by
the later sections, so run it before rerunning an individual analysis.

The notebook includes:

- ZCTA-to-tract overlaps within Port St. Lucie city limits, for selected ZCTAs.
- Average one-way commute time and population density maps.
- A density-versus-commute comparison with maps and scatterplots.
- Long-commute maps: 45 minutes or more by tract and 30 minutes or more by ZCTA.
- Commute shares compared with median household income and housing-cost burden
  for ZCTAs and tracts.
- Median income compared with housing-cost burden and average commute time,
  with labeled scatterplots and Pearson correlations for each geography.
- Exploratory scatterplot groups and the most distant points for those
  commute and affordability comparisons.
- A tract-level local spatial cluster map of 30+ minute commutes.
- Primary-job workplace destinations by county for selected city blocks.

ZCTAs are included only when at least 50% of their 2024 mapped area falls
inside city limits; tracts are included if they overlap the city at all. The
geography section displays each overlapping ZCTA's area share and inclusion
decision. Maps label ZCTAs with five-digit codes and tracts with abbreviated
tract numbers (for example, `3821.18`); tables contain full tract IDs.
The destination analysis downloads approximately 100 MB of compressed LODES
data from 49 files and can take several minutes.

## Findings to explore

The following Pearson correlations use 2020–2024 ACS estimates for the selected
whole ZCTAs and for whole tracts that overlap Port St. Lucie:

| Area-level comparison | ZCTAs (5 areas) | Tracts (40 areas) |
| --- | ---: | ---: |
| Median income vs. housing-burden share | -0.848 | -0.443 |
| Median income vs. average commute time | 0.934 | 0.384 |
| Housing-burden share vs. average commute time | -0.63 | -0.19 |

- Higher-income areas tend to have a lower share of cost-burdened households.
  Housing burden is a **share of households**, not the dollar cost of housing.
- Higher-income areas tend to have longer average commutes in this sample,
  though individual areas differ.
- Housing burden and average commute are negatively correlated among the
  selected ZCTAs, while the tract-level relationship is weak.

These are exploratory area-level associations, not causal or individual-level
findings. The ZCTA comparison includes only five areas and is highly sensitive
to the selection rule; the analysis does not incorporate ACS margins of error
or test significance.

## Data and interpretation

- **Population and commute:** [2020–2024 ACS 5-year estimates](https://www.census.gov/programs-surveys/acs/data.html).
  Average one-way commute is aggregate travel minutes (`B08013_001E`) divided
  by workers who did not work from home (`B08303_001E`). Long-commute shares
  use the travel-time categories in table `B08303`, with the same denominator.
- **Boundaries:** [2024 TIGER/Line files](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)
  provide the city, tract, and ZCTA geometries. ZCTAs approximate USPS ZIP
  codes; they are not exact postal delivery boundaries. The 50% ZCTA rule uses
  total mapped area, including water, not the share of residents in the city.
  It can exclude areas serving city residents: for example, 34987 is excluded
  because about 32% of its mapped area is within city limits. The five selected
  ZCTAs therefore do not cover the entire city.
- **Land area:** [2024 Census Gazetteer files](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html)
  provide land area for population density, expressed as people per square
  mile of land.
- **Affordability:** ACS median household income (`B19013`) and the share
  spending at least 30% of income on housing (`B25106`). The burden denominator
  excludes zero- or negative-income and no-cash-rent households.
- **Correlations:** Pearson's r compares area-level median income with housing
  burden and with average one-way commute time, separately for ZCTAs and
  tracts. Each area is weighted equally; each comparison uses areas with both
  estimates available and reports the number included. Positive values indicate
  a tendency to increase together, negative values indicate an inverse
  tendency, and values near zero indicate little linear association. A small
  sample or ACS uncertainty can make the results less reliable.
- **Scatterplot groups:** For each comparison and geography, k-means assigns
  areas with complete values to three groups after standardizing both axes.
  The three points farthest from their assigned centroids are flagged for
  inspection, and singleton groups are also marked (their centroid distance is
  zero). Neither is necessarily a statistically significant outlier. Group
  numbers are specific to each chart, and forcing three groups does not prove
  distinct groups exist. ACS uncertainty is not incorporated.
- **Workplace destinations:** [2024 LODES](https://lehd.ces.census.gov/data/)
  primary jobs are grouped by 2020 workplace county. A 2020 block is assigned
  to the city when its interior point falls inside the 2024 city boundary,
  so this is an approximation. Alaska, Michigan and Puerto Rico workplace data
  are unavailable; percentages on the bar chart use all covered jobs, not
  just the displayed counties, as their denominator. Jobs can include work
  from home and are not necessarily physical commutes.
- **Spatial clusters:** Local Moran's I uses whole-tract queen contiguity,
  9,999 conditional permutations, and a Holm-adjusted significance threshold
  of 0.05. It does not account for ACS estimate uncertainty.

Maps are clipped to city limits, but values describe the **entire** tract or
ZCTA, including any portion outside the city. Tracts and ZCTAs can overlap
multiple areas, so their relationship is not one-to-one. ACS figures are
survey estimates and have uncertainty; the density–commute comparison does not
establish causation. Comparisons of income, housing costs and commuting are
area-level associations, not evidence about individual households or causation.