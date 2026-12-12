# Dataset Documentation – Formula 1 Performance Analytics

## 1. Dataset source

The project uses CSV datasets from the public GitHub repository:

**Source repository:** [muharsyad/formula-one-datasets](https://github.com/muharsyad/formula-one-datasets)

The source repository describes its Formula One data as being sourced from the **Ergast Developer API** and acknowledges Formula One Management for the original data.

## 2. Dataset coverage in this project

This dashboard analyses Formula 1 seasons from **2014 to 2024**.

The source repository contains datasets covering several aspects of Formula 1, including circuits, constructors, drivers, lap times, pit stops, qualifying results, race results, races, seasons, sprint results, and race status.

For this dashboard, the Power BI model screenshot shows the following subject areas:

- Season
- Driver
- Race and circuit
- Constructor
- Race results
- Qualifying results

The project model contains the dimension tables `Dim Season`, `Dim Driver`, `Dim Race`, and `Dim Constructor`, and the fact tables `Fact Results` and `Fact Qualifying`.

## 3. Relevant source CSV files

The source repository lists the following CSV files relevant to the dashboard model:

| Source CSV | Information described by the source repository | Dashboard model area |
|---|---|---|
| `seasons.csv` | Formula 1 season years | `Dim Season` |
| `drivers.csv` | Driver identifiers, names, abbreviations, numbers, dates of birth, and nationalities | `Dim Driver` |
| `constructors.csv` | Constructor identifiers, names, and nationalities | `Dim Constructor` |
| `circuits.csv` | Circuit identifiers, names, locations, countries, and coordinates | Circuit attributes in `Dim Race` |
| `races.csv` | Season, round, race, circuit, and event date/time information | `Dim Race` |
| `race_results.csv` | Race results, driver and constructor identifiers, positions, points, grid, laps, status, and fastest-lap information | `Fact Results` |
| `qualifying_results.csv` | Qualifying positions, driver and constructor identifiers, and Q1/Q2/Q3 times | `Fact Qualifying` |

The source repository also provides `lap_times.csv`, `pitstops.csv`, `sprint_results.csv`, and `status.csv`. Their presence in the source repository does not mean they are used in this dashboard.

## 4. Data preparation

The project uses **Power Query** in Microsoft Power BI for data cleaning and transformation.

The analysis is restricted to the **2014–2024** period. The source CSV data was filtered to the seasons included in the dashboard.

The prepared data is organized in Power BI into dimension and fact tables to support analysis by season, driver, constructor, race, and qualifying performance.

> This documentation describes the preparation steps currently established for the project. Add specific transformation details—such as data type corrections, null handling, duplicate removal, column removal, and merge or append operations—only after verifying that those operations were performed.

## 5. Analytical use

The model supports the following dashboard analyses:

- Driver performance across seasons
- Constructor performance across seasons
- Race results and finishing positions
- Championship points, wins, and podium comparisons
- Qualifying performance
- Comparisons between selected drivers and constructors

## 6. Source attribution and usage

Dataset source: [Formula One Datasets – GitHub](https://github.com/muharsyad/formula-one-datasets)

The source repository acknowledges the Ergast Developer API and Formula One Management. Its README describes the datasets as intended for educational and analytical purposes and advises users to check the Ergast API terms before commercial use.

No separate open-source license is identified in the source repository README at the time this documentation was prepared. Review the source repository and applicable data terms before redistributing the raw CSV files or using the data commercially.

## 7. Notes and limitations

- The 2014–2024 date range describes the scope selected for this dashboard, not necessarily the full date range available in every source CSV.
- The source repository's CSV descriptions are summarized here; the exact columns retained in the Power BI model may differ after transformation.
- Only the source files actually imported and used should be listed as project inputs. Confirm the final Power Query queries before claiming that every listed file was used.
- Formula 1 data is historical and descriptive. Dashboard comparisons should be interpreted in the context of the selected seasons, events, and available records.
