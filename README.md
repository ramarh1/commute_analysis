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
- Exploratory group and outlier tables for those commute and affordability
  comparisons, without repeating the scatterplots.
- A tract-level local spatial cluster map of 30+ minute commutes.
- Primary-job workplace destinations by county for selected city blocks.
- Workplace destinations and monthly job earnings by selected residence ZCTA,
  compared with average commute times.
- Workplace job counts, industry mix, and monthly earnings in St. Lucie,
  Martin, Palm Beach, and Broward counties, compared with employed residents.
- Primary jobs held by St. Lucie County residents versus primary jobs located
  in the county, broken down by industry.
- St. Lucie County job inflow and outflow, a four-county jobs-to-resident-jobs
  comparison, and 2020–2024 trends.
- A 2024 comparison of resident-held jobs located outside each of the four
  counties, with counts and shares of resident-held jobs.
- A separate 2020–2024 workplace-job count plot for all four counties, labeled
  with each county's percentage change.
- Resident-held primary-job counts and population estimates over 2020–2024
  for all four counties, including their percentage changes.
- County population, population density, and local jobs per 1,000 residents.

ZCTAs are included only when at least 50% of their 2024 mapped area falls
inside city limits; tracts are included if they overlap the city at all. The
geography section displays each overlapping ZCTA's area share and inclusion
decision. Maps label ZCTAs with five-digit codes and tracts with abbreviated
tract numbers (for example, `3821.18`); tables contain full tract IDs.
The destination analysis downloads approximately 100 MB of compressed LODES
data from 49 files and can take several minutes. The county industry comparison
downloads two additional Florida LODES files; the 2020–2024 flow and trend
analysis downloads another 15 files (approximately 280 MB compressed). The
four-county resident outflow comparison downloads the 2024 Florida
origin-destination file again.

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
- In the 2024 LODES jobs assigned to city blocks in the five selected ZCTAs,
  67.4% of the 12,314 Palm Beach County jobs and 58.9% of the 4,735 Broward
  County jobs earned more than $3,333 per month, compared with 51.3% of the
  27,451 St. Lucie County jobs. These are shares above a threshold, not average
  earnings or a comparison of all jobs in those counties.
- In 2024 Q4, QWI counted 90,593 covered workplace jobs in St. Lucie County,
  or 52.1 per 100 employed county residents estimated by the 2024 ACS,
  compared with 112.6 in Martin, 88.6 in Palm Beach and 86.5 in Broward. These
  are jobs-to-people ratios, **not vacancies or a measure of job shortages**.
- Average monthly earnings for stable jobs in 2024 Q4 were $4,784 in St. Lucie,
  $5,506 in Martin, $6,929 in Palm Beach, and $6,629 in Broward. These
  averages include full- and part-time jobs and are not adjusted for cost of
  living.
- The 2024 LODES industry comparison counts 139,253 primary jobs held by
  St. Lucie County residents and 85,671 primary jobs located in the county.
  For health care and social assistance, the counts were 23,395 resident jobs
  and 13,696 local jobs (58.5 local jobs per 100 resident jobs). The two
  counts describe different groups of jobs; their difference does not count
  vacancies or people commuting out.
- In 2024, the share of resident-held covered primary jobs located outside
  the home county was substantially higher in St. Lucie (65.0%; 90,462 jobs)
  and Martin (62.1%; 39,721) than in Palm Beach (33.9%; 203,017) or Broward
  (40.3%; 339,356). These shares are not percentages of all residents, and
  reported workplace locations can include remote work.
- In St. Lucie, 36,880 local jobs were held by people living elsewhere in
  2024, giving a net outward flow of 53,582 covered primary jobs.
- Using the same LODES job definition, the 2024 local-to-resident job ratios
  were 61.5% for St. Lucie, 114.6% for Martin, 106.5% for Palm Beach and
  100.6% for Broward. From 2020 to 2024, St. Lucie resident-held jobs grew
  19.0%, local jobs grew 14.2%, and outward jobs grew 24.4%. The outward share
  increased from 62.1% to 65.0%; the pandemic and changing coverage complicate
  interpretation.
- In 2024, St. Lucie had an estimated population of 390,670 and 219.3 local
  primary jobs per 1,000 residents. Martin had 165,666 residents and 442.2
  local primary jobs per 1,000 residents. The ratio includes children and other
  nonworkers and is not a measure of job vacancies.
- Between July 2020 and July 2024, St. Lucie's estimated population increased
  17.9%, compared with 4.4% in Martin, 5.9% in Palm Beach and 4.8% in Broward.
  Over the same years, covered primary jobs held by residents increased 19.0%,
  13.5%, 11.0% and 9.0%, respectively. Population and jobs have different
  coverage and reference dates.

## Data and interpretation

- **Population and commute:** [2020–2024 ACS 5-year estimates](https://www.census.gov/programs-surveys/acs/data.html).
  Average one-way commute is aggregate travel minutes (`B08013_001E`) divided
  by workers who did not work from home (`B08303_001E`). Long-commute shares
  use the travel-time categories in table `B08303`, with the same denominator.
- **Boundaries:** [2024 TIGER/Line files](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)
  provide the city, tract, and ZCTA geometries. The city record is Port St.
  Lucie city, Florida (GEOID `1258715`), reflecting the January 1, 2024
  legal boundary rather than necessarily the current city boundary. ZCTAs approximate USPS ZIP
  codes; they are not exact postal delivery boundaries. The 50% ZCTA rule uses
  total mapped area, including water, not the share of residents in the city.
  It can exclude areas serving city residents: for example, 34987 is excluded
  because about 32% of its mapped area is within city limits. The five selected
  ZCTAs therefore do not cover the entire city.
- **Land area:** [2024 Census Gazetteer files](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html)
  provide land area for population density, expressed as people per square
  mile of land.
- **County population context:** 2024 ACS one-year total population
  (`B01003_001E`) and 2024 Gazetteer land area are compared with 2024 LODES
  workplace primary jobs. Density divides population by total county land
  area, including undeveloped land. Jobs per 1,000 residents includes all
  ages and nonworkers and is not a vacancy rate; LODES jobs and ACS residents
  have different coverage and reference periods. LODES uses 2020 county
  geography, while ACS and land area use 2024 geography.
- **Resident jobs and population trends:** [Census Vintage 2024 county population estimates](https://www.census.gov/programs-surveys/popest/data/data-sets.2024.html)
  provide July 1 estimates for 2020–2024 on 2024 county geography. Resident-held
  primary jobs use the existing LODES residence totals on 2020 geography.
  Percentage changes compare 2024 with 2020. Population includes all ages,
  while LODES counts covered jobs rather than all residents; the series also
  use different reference dates and can be affected by changing coverage.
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
- **Exploratory groups:** For each comparison and geography, k-means assigns
  areas with complete values to three groups after standardizing both axes.
  The three points farthest from their assigned centroids are flagged for
  inspection, and singleton groups are also marked (their centroid distance is
  zero). Neither is necessarily a statistically significant outlier. Group
  numbers are specific to each comparison, and forcing three groups does not prove
  distinct groups exist. ACS uncertainty is not incorporated.
- **Workplace destinations:** [2024 LODES](https://lehd.ces.census.gov/data/)
  primary jobs are grouped by 2020 workplace county. A 2020 block is assigned
  to the city when its interior point falls inside the 2024 city boundary,
  so this is an approximation. Alaska, Michigan and Puerto Rico workplace data
  are unavailable; percentages on the bar chart use all covered jobs, not
  just the displayed counties, as their denominator. Jobs can include work
  from home and are not necessarily physical commutes.
- **ZCTA destinations and earnings:** City block interior points are also
  matched to the selected ZCTAs. The notebook compares workplace counties and
  the share of primary jobs earning more than $3,333 per month (`SE03`) across
  those blocks. County earnings shares describe jobs held by these residents,
  not all jobs in each county. Smaller stacked-bar segments are reported in
  the table even when there is no label on the chart. The LODES figures cover
  city blocks in selected ZCTAs, while ACS commute times cover whole ZCTAs;
  they do not describe the same population. The fixed monthly earnings bracket
  is not an average salary or a cost-of-living adjustment.
- **County jobs and industries:** [Census Quarterly Workforce Indicators (QWI)](https://www.census.gov/data/developers/data-sets/qwi.html)
  provide 2024 Q4 beginning-of-quarter workplace jobs (`Emp`), stable-job
  counts (`EmpS`), and average monthly earnings for stable jobs (`EarnS`),
  for all ownership classes and NAICS sectors. Stable jobs have earnings with
  the same employer in the previous, current, and following quarters; hours
  worked are unknown. Suppressed, unavailable, or significantly distorted
  measures are omitted and their [status flags](https://lehd.ces.census.gov/data/schema/latest/label_flags.csv)
  remain visible. Jobs are normalized by the 2024 ACS one-year civilian
  employed-resident estimate (`B23025_004E`), with its 90% margin of error.
  QWI counts jobs by workplace and generally excludes self-employment and
  independent contractors; ACS counts employed people by residence and
  includes self-employed workers. Multiple jobs, commuters crossing county
  lines, coverage differences, and the quarterly versus annual periods all
  affect the ratio. Industry and pay differences do not establish why people
  commute, and county averages are not individual workers' earnings.
- **Resident versus workplace industries:** 2024 LODES residence-area (RAC)
  and workplace-area (WAC) files count primary jobs by NAICS sector for the
  whole of St. Lucie County, using 2020 block and county geography. Resident
  jobs can be located in other covered states, while local jobs can be held by
  residents of other counties. Alaska and Michigan workplaces are unavailable
  in 2024, and Puerto Rico is not covered. The percentage is local primary
  jobs divided by resident primary jobs in the same sector; it is not the
  share of residents working locally. LODES data use confidentiality protection
  and exclude some types of work, including self-employment. They differ in
  coverage, job definition and timing from the QWI and ACS comparison above.
- **Job flows and trends:** 2020–2024 LODES primary-job RAC and WAC totals are
  compared for the four counties. For St. Lucie, jobs both held by residents
  and located in the county are summed from Florida's main origin-destination
  file. Subtracting these from the RAC and WAC totals yields outward and inward
  flows, respectively, including covered out-of-state connections. Net
  outflow is outward minus inward jobs. Flow percentages use resident jobs for
  within-county and outward flows, and local jobs for inward flow. Ratios
  compare separate job counts, not vacancies or an individual's reason for
  working elsewhere. Alaska workplaces are missing throughout, Michigan
  workplaces are missing in 2022–2024, and Puerto Rico is not covered; LODES
  uses partially synthetic data and confidentiality protection.
- **Four-county resident outflow:** For 2024, the Florida origin-destination
  file supplies jobs both lived and worked within each county. Subtracting these
  from the county's LODES resident-job total gives jobs located outside the
  home county, including covered out-of-state jobs. The percentage is the
  outflow divided by resident-held primary jobs, not a share of all residents.
  Workplace locations may include remote work.
- **Spatial clusters:** Local Moran's I uses whole-tract queen contiguity,
  9,999 conditional permutations, and a Holm-adjusted significance threshold
  of 0.05. It does not account for ACS estimate uncertainty.

## Limitations

- **Geography:** Maps are clipped to city limits, but estimates describe whole
  tracts or ZCTAs, including portions outside the city. Tracts and ZCTAs do
  not have a one-to-one relationship; the area-based 50% ZCTA rule excludes
  some city areas. City-block destinations use interior-point assignment.
  County analyses describe whole counties, not Port St. Lucie alone.
- **Uncertainty and small samples:** ACS figures are survey estimates. Most
  analyses do not incorporate their margins of error; correlations do not test
  significance. The five selected ZCTAs are especially sensitive to the
  selection rule, and exploratory clusters are not proof of distinct groups.
- **Job coverage and workplace location:** LODES is partially synthetic,
  excludes some work including self-employment, and has missing workplace
  coverage that varies by year. QWI also excludes much self-employment and
  may suppress or distort estimates. Workplace locations can include remote
  jobs and do not necessarily represent physical commutes.
- **Comparability:** LODES primary jobs, QWI jobs, ACS employed residents,
  and population estimates differ in coverage, geography, and reference
  periods. Population includes children and other nonworkers; stable-job
  earnings include full- and part-time jobs and are not cost-of-living adjusted.
  The pandemic and changing coverage complicate comparisons over time.
- **Interpretation:** Job-to-resident ratios and job-count differences are not
  vacancies or direct measures of a shortage. Area-level correlations and
  commuting patterns do not establish individual behavior, causation, or why
  residents work elsewhere.