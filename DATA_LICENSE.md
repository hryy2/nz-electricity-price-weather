# Data licence

The data files below are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), the licence of both sources.

| File | Source | Changes made |
|---|---|---|
| `electricity_gwh_dollars.csv` | Electricity Authority | Five nodes selected |
| `weather_data.csv` | Open-Meteo | Location columns added |
| `weather_electricity.csv` | Both | Joined by date and node |
| `weather_electricity_cleaned.csv` | Both | Missing values filled, columns renamed and added |
| `daily_national_trends.csv` | Both | Averaged by day across the five nodes |
| `a3_electricity_weather.db` | Both | The cleaned data as a SQLite database |

## Credit

- Electricity demand and value: www.emi.ea.govt.nz provided by the Electricity Authority (New Zealand). Licence statement: [EMI legal information](https://www.emi.ea.govt.nz/LegalInformation/).
- [Weather data by Open-Meteo.com](https://open-meteo.com/). Licence statement: [Open-Meteo licence](https://open-meteo.com/en/licence).
