# AtmoSync: Micro-Climate Arbitrage Analytics

How weather differences across India’s states relate to electricity demand, power price and air quality.

> **Note:** Every row of the source climate file is tagged SIMULATED, so the findings demonstrate the method and are not real market observations.

## Team
- Deepak Kumar Deshwal
- Aniketh Siluveru
- Poreddy Rakshitha Reddy
- Vivek Kalyani

Data Associate L1 Interns, Infotact Solutions

## Dataset
36 states and union territories, 1 January 2023 to 31 December 2025.

| File | Description |
|---|---|
| `india_statewise_climate_dataset.csv` | Raw daily data (39,556 rows, 23 columns) |
| `india_state_master.csv` | Raw state details (36 rows) |
| `data_dictionary_india.csv` | Column names, types and units |
| `Cleaned_India_Statewise_Climate_dataset.csv` | Cleaned daily data (39,456 rows, 14 columns) |
| `cleaned_India_State_Master.csv` | Cleaned state details |

## Other files
| File | Description |
|---|---|
| `Cleaned_india_statewise_climate_dataset.ipynb` | Cleans the climate data |
| `Cleaned_India_State.ipynb` | Cleans the state master |
| `climate.pbix` | Power BI dashboard |
| `Project_Report_Final.docx` | Project report |
| `Project_Synopsis_Final.docx` | Project synopsis |
| `AtmoSync_Final_Presentation.pptx` | Presentation |

## How to run
1. Install Python with `pandas`, `numpy`, `matplotlib`, `seaborn` and Jupyter.
2. In both notebooks, change the `C:\\Users\\...` file paths to your own.
3. Run the notebooks to clean the data.
4. Open `climate.pbix` in Power BI Desktop.

## Dashboard
Six KPI cards, demand, temperature and AQI charts, a state scatter, a region and season matrix, and slicers for state, entity type, grid region and year. A second page gives an overview.

## Key findings
- Average demand rose 7.3% and average price 21.6% from 2023 to 2025.
- Demand and price peak in May and June.
- Average AQI is highest in winter (144) and lowest in monsoon (58).
- Weekend prices are about 13% lower than weekday prices.
- The average daily price gap between the cheapest and dearest state is INR 1.63 per kWh.

## Known limitations
- The cleaned file still holds 88 placeholder maximum temperatures (±99 °C), 60 humidity values outside 0 to 100% and 224 rows where the maximum temperature is below the minimum.
- The dashboard has no price visuals, and no arbitrage metric has been built.
- The analysis is descriptive; there is no forecasting model.
