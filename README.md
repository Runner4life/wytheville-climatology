# Historical Temperature Analysis: Southwestern Virginia and the United States (1930–2025)

## Project Overview

This project examines historical temperature variability and long-term temperature trends across southwestern Virginia and the contiguous United States from 1930 through 2025.

The analysis combines daily observations from NOAA's Global Historical Climatology Network–Daily (GHCN-Daily) with annual statewide and national temperature records from NOAA Climate at a Glance.

The primary objectives are to:

- Examine historical annual maximum, minimum, and mean temperatures.
- Calculate annual temperature anomalies using a 1961–1990 reference period.
- Evaluate long-term and recent temperature trends.
- Compare local Appalachian weather stations with statewide and national records.
- Investigate potential station inhomogeneities using historical metadata and nearby reference stations.
- Produce reproducible statistical summaries, tables, and scientific visualizations.

## Geographic Study Areas

Five primary temperature records are examined:

| Location | Dataset / Station | Record period |
|---|---|---|
| Wytheville, Virginia | USC00449301 | 1930–2025 |
| Burkes Garden, Virginia | USC00441209 | 1930–2025 |
| Blacksburg, Virginia | USC00440766 | 1953–2025 |
| Virginia statewide | NOAA Climate at a Glance | 1930–2025 |
| Contiguous United States | NOAA Climate at a Glance | 1930–2025 |

Additional nearby stations, including Pulaski, Saltville, and Bluefield, were examined as reference stations during the Burkes Garden homogeneity investigation.

## Data Sources

### 1. NOAA Global Historical Climatology Network–Daily

Daily station observations were obtained from NOAA's GHCN-Daily archive.

Source: https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily

The primary station variables include:

- TMAX: Daily maximum temperature.
- TMIN: Daily minimum temperature.
- TAVG: Daily average temperature, calculated from TMAX and TMIN when both observations are available.

GHCN-Daily temperature observations are reported in tenths of degrees Celsius and converted to degrees Fahrenheit during processing.

### 2. NOAA Climate at a Glance

Statewide and national annual temperature data were obtained from NOAA Climate at a Glance.

Source: https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/

The analysis includes annual TMAX, TMIN, and TAVG records for Virginia and the contiguous United States.

### 3. NOAA Historical Observing Metadata Repository

Historical station information was obtained through NOAA's Historical Observing Metadata Repository (HOMR).

Source: https://www.ncei.noaa.gov/access/homr/

Station history information was particularly important in evaluating the Burkes Garden temperature record.

## Project Structure

The project is organized into the following directories:

```text
wytheville_climatology/
│
├── Data/
│   ├── Raw/
│   └── Cleaned/
│
├── Scripts/
│
├── Figures/
│   ├── Annual/
│   ├── Monthly/
│   ├── Seasonal/
│   ├── Decadal/
│   ├── Trends/
│   ├── TMAX/
│   ├── TMIN/
│   └── TAVG/
│
├── Results/
│
├── Documentation/
│
└── README.md
```

### Directory descriptions

- **Data/Raw:** Original downloaded NOAA station data and source files.
- **Data/Cleaned:** Processed daily, monthly, annual, and anomaly datasets.
- **Scripts:** R scripts used for data acquisition, cleaning, analysis, and visualization.
- **Figures:** Generated temperature visualizations organized by analysis type.
- **Results:** Statistical summaries, trend estimates, and exported analytical tables.
- **Documentation:** Project methodology, station-history investigations, and supporting documentation.

## Data Processing and Quality Control

Daily station observations were cleaned and processed before annual temperature summaries were calculated.

The processing workflow included:

1. Importing original NOAA station records.
2. Identifying station metadata and observation periods.
3. Extracting quality flags from the GHCN-Daily attribute fields.
4. Excluding observations carrying NOAA quality flags indicating questionable data.
5. Converting temperature measurements from tenths of degrees Celsius to degrees Fahrenheit.
6. Calculating daily mean temperature when both maximum and minimum observations were available.
7. Aggregating observations into annual temperature summaries.
8. Evaluating annual data completeness.

Annual temperature variables were evaluated independently. A minimum annual completeness threshold of 90% was used for qualifying annual observations.

Incomplete years were not treated as complete annual records.

## Temperature Anomalies

Annual temperature anomalies were calculated relative to the 1961–1990 reference period.

The anomaly calculation is:

Temperature anomaly = Annual temperature − Reference-period mean temperature

A positive anomaly indicates a year warmer than the reference-period mean, while a negative anomaly indicates a cooler year.

The reference period was applied consistently within each station or regional dataset.

## Statistical Trend Analysis

Temperature trends were evaluated for two periods:

- Full historical analysis: 1930–2025.
- Recent analysis: 1970–2025.

Blacksburg's analysis begins in 1953 because of its available station record.

Three temperature variables were evaluated:

- TAVG
- TMAX
- TMIN

Generalized least squares regression with an AR(1) correlation structure was used to account for temporal autocorrelation in annual temperature anomalies.

Trend estimates are reported in degrees Fahrenheit per decade.

Statistical significance was evaluated at the 0.05 level.

Trend tables include:

- Estimated temperature trend.
- 95% confidence interval.
- P-value.
- Number of observations.
- Estimated AR(1) correlation parameter.
- Statistical significance indicator.

A statistically nonsignificant trend does not establish that no warming or cooling occurred. It indicates that the analysis did not provide sufficient statistical evidence of a linear trend at the selected significance level.

## Burkes Garden Station Homogeneity Investigation

Station USC00441209 (Burkes Garden, Virginia) received additional investigation after its full-period temperature trends differed from the broader regional records.

NOAA station metadata documented a temperature sensor relocation in June 2018. The sensor was moved approximately 70 feet south to improve exposure by moving it farther from the home and trees that sometimes shaded the previous location.

Nearby reference stations were used to investigate potential changes in the relative temperature record:

- Pulaski 2 E, Virginia (USC00446955).
- Saltville 1N, Virginia (USC00447506).
- Combined Pulaski and Saltville reference.

Breakpoint regression models examined the period 2010–2024, with a proposed change beginning in 2019.

AR(1) GLS models identified positive relative shifts:

| Reference comparison | Estimated shift | P-value |
|---|---:|---:|
| Pulaski | +2.182°F | 0.0028 |
| Saltville | +2.040°F | 0.0009 |
| Combined reference | +2.109°F | 0.0007 |

These results support the presence of a potential relative discontinuity in the Burkes Garden record.

However, they do not establish that the sensor relocation caused the observed change. The comparisons share the same Burkes Garden observations, and the estimated shift is model-dependent.

The original observations were retained without adjustment. Observations from 2018 onward are flagged in the analysis dataset for interpretive caution.

Formal homogenization would be required before applying any adjustment to the historical record.

## Visualization Methods

Temperature anomaly figures include:

- Annual temperature anomaly observations.
- Color-coded anomaly points using a cool-to-warm temperature scale.
- Centered 10-year rolling averages.
- A shaded 1961–1990 reference period.
- A zero-anomaly reference line.

Burkes Garden figures additionally identify the potential 2018 station inhomogeneity using orange shading and a vertical dashed line.

Trend comparison figures display AR(1) GLS estimates and their 95% confidence intervals.

## Software and R Packages

The analysis was conducted in RStudio.

Primary R packages include:

- tidyverse
- lubridate
- nlme
- jsonlite
- zoo
- trend
- sandwich
- lmtest

Additional packages may be used for individual visualization or data-processing tasks.

## Important Results

The analysis identified consistent recent warming across the broader regional datasets.

For 1970–2025, estimated TAVG trends were:

| Region | Warming trend |
|---|---:|
| Blacksburg | +0.539°F per decade |
| Virginia statewide | +0.502°F per decade |
| Contiguous United States | +0.515°F per decade |

All three trends were statistically significant.

Virginia statewide and the contiguous United States also exhibited statistically significant positive TMAX and TMIN trends during this period.

The local station records showed greater variability. Wytheville did not exhibit statistically significant trends during either analysis period. Burkes Garden's long-term results require qualification because of the potential station inhomogeneity identified during the investigation.

## Reproducibility and Data Integrity

Original NOAA observations are retained separately from processed datasets.

Processing, statistical analysis, and visualization are conducted through R scripts, with intermediate datasets and final analytical outputs saved in the project directories.

No adjustment was applied to the original Burkes Garden temperature observations.

The results represent the available data through 2025. Any future updates should document changes to the observation period, data sources, processing procedures, and statistical models.

## Project Conclusion

This project demonstrates the value of combining local weather station observations with broader regional temperature datasets when examining historical climate trends.

The analysis identifies substantial recent warming across Blacksburg, Virginia statewide, and the contiguous United States. It also demonstrates why station history, data completeness, and observational consistency are important when interpreting long-term climate records.

By incorporating statistical trend analysis, reference-station comparisons, and historical metadata, the project provides a more comprehensive assessment of historical temperature variability in southwestern Virginia and the broader United States.