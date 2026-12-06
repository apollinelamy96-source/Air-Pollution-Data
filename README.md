# Analysis of air pollution near restaurants with duct violations in New York City — 06/2026 to 09/2026

This repository contains data, analytic code, and findings that support portions of the article, "[TKTKTKTK](https://www.google.com/)," published Month Date, Year. 
I did not publish the article yet. 

## Summary of Findings

Citywide, there are about 6.3 duct violations per 100 restaurants over the last 10 years (since November 18, 2016).
Zip codes with more restaurants have more duct violations. 

A linear regression gives a slope of 0.059 (about 6 extra violations per 100 restaurants), an R² of 0.79 and a p-value of 7.4e-56. 
About 79% of the differences in violation counts between zip codes are explained by how many restaurants they have.
Raw counts and rates point to different places. 
The zip codes with the most violations (10003, 10013, 11354, 11372, 11211) have a lot of restaurants. 
Among zip codes with at least 20 restaurants, the highest rates per 100 restaurants are mostly in the Bronx and Queens (for example 11429, 11419, 10466, 10472), and the lowest are in Staten Island and parts of Manhattan (for example 10306, 10005, 10026).
In the earlier air pollution analysis, most sensors in zip codes with many duct violations had higher PM2.5 means and medians. This does not show that restaurants cause air pollution, because traffic and construction are other factors.


## Data

This analysis uses two datasets. They come from the following sources:

* NYC Department of Health and Mental Hygiene (via NYC Open Data):
   * `data/DOHMH_New_York_City_Restaurant_Inspection_Results.csv`: Restaurant inspection results, including violations.
* PurpleAir (community air quality sensors):
   * `output/sensor_data/`: Hourly PM2.5 readings for each of the 10 sensors, downloaded through the PurpleAir API.

The inspection file contains, among others, the following columns relevant to the analysis:

* `ZIPCODE` — ZIP code of the restaurant
* `VIOLATION DESCRIPTION` — duct violation

The sensor files contain:

* `pm2.5_atm` — PM2.5 concentration in µg/m³, hourly average
* `sensor_index` — PurpleAir sensor ID
* `zone` — "restaurant" (ZIP codes with the most duct violations) or "no restaurant" (ZIP codes with the fewest)

* Methodology
* 
Analysis 1: restaurants and duct violations 'notebooks/analysis_2.ipynb'

Loaded the DOHMH restaurant inspection results and converted inspection dates. Removed rows with placeholder dates before 1900 (df_clean).
Filtered to violation code 10D and counted violations per year and per zip code.
Kept the last 10 years (inspections on or after 2016-11-18) as recent.
Counted unique restaurants (CAMIS) per zip code from df_clean.
Loaded NYC zip code boundaries (MODZCTA, the Modified ZIP Code Tabulation Area used by the NYC health department) and merged the restaurant and violation counts onto them. Mapped both side by side.
Listed the restaurants with the most duct violations in the last 10 years.
Ran a linear regression of violations on restaurants per zip code with NumPy (np.polyfit) and SciPy (stats.linregress) for the p-value.
Calculated violations per 100 restaurants for each zip code, keeping only zip codes with at least 20 restaurants because small zip codes give extreme ratios.

Analysis 2: air pollution sensors (notebooks/requests_purple_air.ipynb)
Chose ten PurpleAir community sensors: five in zip codes with the highest concentration of duct violations and five in zip codes with the lowest.
Downloaded PM2.5 readings from June 1 to September 30, 2026 through the PurpleAir API.
Compared means and medians across the two groups. Two sensors were excluded: sensor 285560 (a mean of 196.78, which signals a malfunction) and sensor 319136 (1,207 readings instead of about 2,900, so incomplete).


Part 2: Downloading sensor data

* Downloads hourly PM2.5 data from June 1 to September 30, 2026 for 10 sensors (one per selected ZIP code), saves one file per sensor, and combines them with a `zone` column.

The notebook `notebooks/analysis.ipynb` performs the following analysis:

Part 3: Comparison

* Compares the mean and median PM2.5 in both zones, with and without three sensors set aside (285560 and 150174 for extreme spikes, 319136 for having only 1,207 hourly readings instead of about 2,900).

## Outputs

The notebooks output this spreadsheet, which contains hourly PM2.5 readings for all 10 sensors with their zone: `output/air_pollution.csv`. The individual sensor files are in `output/sensor_data/`.

## Running the analysis yourself

You can run the analysis yourself. To do so, you'll need the following installed on your computer:

* Python 3
* The Python libraries specified in `requirements.txt`

You will also need a free PurpleAir API key, which you paste into `requests_purple_air.ipynb`.

## Licensing

All code in this repository is available under the [MIT License](https://opensource.org/licenses/MIT). The data file in the output/ directory is available under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0) license. All files in the data/ directory are released into the public domain.

## Feedback / Questions?

Contact Apolline Lamy at [apolline.lamy@gmail.com](mailto:apolline.lamy@gmail.com).
