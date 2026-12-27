# US Accidents Analysis (2016-2023)

When, where and in which conditions do road accidents disrupt traffic the most? Analysis of 500,000 US accidents, with an interactive dashboard.

**Key result: 30.4% of highway accidents have a severe impact on traffic, against 12.7% on local roads.**

Programming for Data Science group project, ESILV, 2026. Team: Dimitri Gourio (team leader), Nathan Belaisch, Raphaël Herz, Alan Cocusse, Erwan Berthelot. Original team repository: [Erwanb10/US_Accidents_analysis](https://github.com/Erwanb10/US_Accidents_analysis).

![Rate of severe accidents per road type](figures/severe_rate_road_type.png)

## Approach

1. **Cleaning:** impossible values removed, missing values imputed, 108 weather labels grouped into a few categories.
2. **Group analysis:** accidents by state, hour, day, weather and road type.
3. **Pattern mining:** association rules (Apriori) between conditions and severe accidents.
4. **Forecasting:** daily number of accidents with Prophet, compared with a simple baseline.
5. **Hotspots:** K-Means clustering of accident locations in California.
6. **Dashboard:** interactive Dash app, filtered by state, severity and period.

## Results

- **When:** accidents peak on weekdays at 7-8h and 15-17h. A weekend day has about half as many as a weekday.
- **Where:** California, Florida and Texas hold 41.5% of the accidents in the sample.
- **Conditions:** in 2020-2023, a highway accident in hot weather is 1.8 times more likely to be severe than the average accident.

![Accidents per hour and day of the week](figures/heatmap_hour_day.png)

### Forecast: Prophet against a simple baseline

Average error in accidents per day, over four 30-day test windows. The baseline repeats the last available week.

| Test window ending | Prophet | Weekly baseline |
|---|---:|---:|
| September 2022 | 90.0 | **43.9** |
| October 2022 | 86.5 | **79.6** |
| November 2022 | **72.5** | 121.7 |
| December 2022 | **55.5** | 102.5 |

Prophet wins two windows out of four, so it is not reliably better than the baseline on this data.

## Dashboard

| All data | California, severity 3-4 |
|---|---|
| ![All data](figures/dashboard_all.png) | ![California, severe accidents](figures/dashboard_ca_severe.png) |

`docs/index.html` is a static export: download it and open it in a browser. The filters only work in the live version, which opens at the end of the notebook.

## Limitations

- "Severe" means severity 3 or 4 in the dataset: it measures the impact on traffic, not injuries.
- Severity depends on the data source. The share of severe accidents falls to 11.1% in 2020-2023, against 19.5% overall.
- The sample shows where accidents were recorded, not the risk per trip.
- The number of California hotspots is not stable: 8 and 14 zones get almost the same silhouette score (0.508 and 0.509), so the selected number can change with the library versions. The saved notebook shows 8 zones.
- Data for early 2023 are incomplete.

## Repository

| Folder | Content |
|---|---|
| `notebooks/` | Full analysis |
| `data/` | 500,000-row sample, in three parts |
| `figures/` | Main charts and dashboard screenshots |
| `docs/` | Static export of the dashboard |

## Read the notebook online

GitHub does not display the interactive charts. To see them without installing anything, open the notebook in [nbviewer](https://nbviewer.org/github/DimitriGOURIO/US_Accidents_Analysis/blob/main/notebooks/US_Accidents_Analysis.ipynb).

## Run the project

```bash
pip install -r requirements.txt
```

Then run `notebooks/US_Accidents_Analysis.ipynb` from top to bottom (about one minute, Python 3.10 or later). The dashboard opens below the last code cell, and at the address printed there (usually http://127.0.0.1:8050) while the notebook is running.

## Data

[US Accidents](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) by Sobhan Moosavi et al., CC BY-NC-SA 4.0, non-commercial research and academic use only. See [`data/README.md`](data/README.md) for the citations.
