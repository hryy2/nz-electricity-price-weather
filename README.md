# NZ Electricity, Demand and Weather

This project explores how electricity demand, weather, season and location relate to the daily value of electricity at five North Island grid nodes. It also looks at the conditions associated with days when that value is unusually high.

## Data

| Source | Used for | Licence |
|---|---|---|
| [EMI](https://www.emi.ea.govt.nz/), Electricity Authority | Daily demand (GWh) and value (NZD) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | Daily temperature, rain, wind and humidity | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Credits and changes for each data file are listed in [DATA_LICENSE.md](DATA_LICENSE.md).

The dataset covers January 2023 to January 2026 and includes Penrose, Albany, Henderson, Hamilton and Rotorua. It contains 5,535 rows, with one row for each node on each day.

Here, "value" means the total dollar value of electricity for a day at a particular node. It is **not** the price per unit of electricity. As a result, the value can increase when demand increases, even if the price itself stays the same.

## Method

- Collected data from both sources using Python, then joined the datasets by date and node.
- Filled 50 missing electricity values using the median for the corresponding month.
- Defined a spike as a day in the top 5% of electricity value. This gave 277 spike rows, which were compared with normal days across demand, season, weather and location.
- Stored the cleaned data in a normalised SQLite database, with two dimension tables (`locations` and `dates`) and four observation tables. Records are keyed by date and location.

![Database schema](weather_electricity_schema.png)

## Results

- Electricity demand and value have a correlation of 0.60. The weather variables show only weak relationships with demand.
- Among the 1,385 high-demand rows, 239 were spikes (17%). Among the 4,150 normal-demand rows, 38 were spikes (less than 1%).
- Winter has the highest average demand and electricity value. August 2024 stands out because the value increased while demand was similar to that of other winters. This suggests that demand alone cannot explain the increase.
- Penrose has the highest demand and electricity value, as well as the largest number of spikes.

![Monthly demand, value and temperature](docs/monthly-trends.png)

## Limitations

- Electricity value includes demand, so part of the relationship between demand and value is expected by definition. Dividing value by demand would give an average price and allow a fairer comparison.
- The same spike threshold is applied to all five nodes. This may favour larger nodes, such as Penrose.
- The analysis covers only five North Island nodes, so the findings should not be treated as representative of the whole of New Zealand.

## Run it

1. Open `electricity-weather-analysis.ipynb` to collect, clean and analyse the data. The notebook downloads fresh data, so the results may change slightly between runs.
2. Open `build-sqlite-database.ipynb` to build the SQLite database from `weather_electricity_cleaned.csv`.

The project requires Python and the following packages: `pandas`, `matplotlib`, `seaborn`, `requests`, `beautifulsoup4` and `ipython-sql`.

## Background

This project started as university coursework completed by a team of two. It has since been tidied up and organised as a standalone project.

I worked on data cleaning, exploratory analysis, the spike analysis, loading the database, and some of the SQL queries. My teammate led data collection, database schema design and the other research questions.

## What came next

I later built [ai-sql-assistant](https://github.com/hryy2/ai-sql-assistant) on top of this work. It lets you ask questions about the data in plain English, turns them into SQL queries and shows the results.
