# EV Charging – What Drives Energy Sold per Session?

**Vishonika | Roll No. 26PGDM093 | FIIB – Data Analytics for Managers using Python**

## Case
| | |
|---|---|
| Industry | Energy & Mobility – EV charging |
| Business problem | Energy sold per session (kWh, the operator's revenue unit) varies widely, so the charge-point operator cannot tell which chargers, places and times bring in the most energy per plug-in. |
| Key question | How do charging duration, charger speed, location, time of day and customer type affect the energy (kWh) delivered in a charging session? |
| Dataset | [Scientific Data, 2024](https://www.nature.com/articles/s41597-024-02942-9) · [figshare](https://figshare.com/articles/dataset/A_dataset_for_multi-faceted_analysis_of_electric_vehicle_charging_transactions/22495141/1) · CC BY 4.0 |
| Kaggle notebook | [EV Charging – What Drives Energy Sold per Session](https://www.kaggle.com/code/vishonika/ev-charging-what-drives-energy-sold-per-session) |
| Google Colab | [Open in Colab](https://colab.research.google.com/drive/1m2yH0G7gtoMmufftnxr1X01fbJKlTc2u) |

## Method
1. Cleaning – removed duplicates, 0-minute sessions and physically impossible sessions (1.3% of rows)
2. Descriptive statistics, IQR outlier check, 14 charts
3. Model 1: OLS without interaction (Duration, StartHour, ChargerSessions + Speed, LocationGroup, DayType, CustomerType)
4. Model 2: Model 1 + Duration × Speed interaction
5. Model comparison and business interpretation

## Main results
| Measure | Model 1 | Model 2 |
|---|---|---|
| R² | 0.5665 | 0.5804 |
| Adjusted R² | 0.5664 | 0.5803 |
| AIC | 517,904 | 515,560 |
| RMSE (kWh) | 8.854 | 8.711 |

- Each extra minute adds ~0.074 kWh on a slow charger vs ~0.197 kWh on a fast charger.
- Non-members buy ~1.9 kWh more per session than members; weekend has no significant effect.
- Model 2 is preferred.

## Recommendations
1. Add fast chargers in public parking lots, markets and public institutions.
2. Charge an idle fee on slow chargers once the battery is full.
3. Convert non-members into members with a first-session offer.
4. Use time-of-day pricing for the 17:00–20:00 weekday peak.

## Limits
R² ≈ 0.58; battery size, state of charge and price are not in the data. Residuals show a non-linear plateau for long slow-charger sessions. The model shows association, not causation.

## Repository structure
```
data/        ChargingRecords.csv, data_dictionary.md
notebooks/   EV_Charging_Energy_Analysis.ipynb
outputs/     figures/ (14 charts)
report/      Assignment_Report.docx
requirements.txt
```

## How to run
`pip install -r requirements.txt`, then open `notebooks/EV_Charging_Energy_Analysis.ipynb` and Run All. On Kaggle, add the CSV as a dataset; the notebook finds it automatically.

## Author
Vishonika · Roll No. 26PGDM093 · FIIB

Dataset © original authors, used under CC BY 4.0.
