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

The notebook includes:

- ZCTA-to-tract overlaps within Port St. Lucie city limits.
- Average one-way commute time and population density maps.
- A density-versus-commute comparison with maps and scatterplots.
- Long-commute maps: 45 minutes or more by tract and 30 minutes or more by ZCTA.

## Data and interpretation

- **Population and commute:** [2020–2024 ACS 5-year estimates](https://www.census.gov/programs-surveys/acs/data.html).
  Average one-way commute is aggregate travel minutes (`B08013_001E`) divided
  by workers who did not work from home (`B08303_001E`). Long-commute shares
  use the travel-time categories in table `B08303`, with the same denominator.
- **Boundaries:** [2024 TIGER/Line files](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)
  provide the city, tract, and ZCTA geometries. ZCTAs approximate USPS ZIP
  codes; they are not exact postal delivery boundaries.
- **Land area:** [2024 Census Gazetteer files](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html)
  provide land area for population density, expressed as people per square
  mile of land.

Maps are clipped to city limits, but values describe the **entire** tract or
ZCTA, including any portion outside the city. Tracts and ZCTAs can overlap
multiple areas, so their relationship is not one-to-one. ACS figures are
survey estimates and have uncertainty; the density–commute comparison does not
establish causation.