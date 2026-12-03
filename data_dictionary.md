# Data dictionary – ChargingRecords.csv

Source: *A dataset for multi-faceted analysis of electric vehicle charging transactions*, Scientific Data (2024).
Article: https://www.nature.com/articles/s41597-024-02942-9
Data: https://figshare.com/articles/dataset/A_dataset_for_multi-faceted_analysis_of_electric_vehicle_charging_transactions/22495141/1
Licence: CC BY 4.0 | 72,856 sessions, South Korea, 30 Sep 2021 – 30 Sep 2022

| Column | Type | Meaning |
|---|---|---|
| UserID | ID | Customer ID (0 = non-subscribed customer) |
| ChargerID | ID | Charger ID |
| ChargerCompany | Categorical (0/1) | Charger operator |
| Location | Categorical (14) | Place where the charger is installed |
| ChargerType | Categorical (0/1) | 0 = slow (AC, ~7 kW), 1 = fast (DC); inferred from average power |
| StartDay, StartTime, EndDay, EndTime | Date / time | Session start and end |
| StartDatetime, EndDatetime | Datetime | Combined start and end |
| Duration | Numeric | Session length (minutes) |
| Demand | Numeric | Energy delivered in the session (kWh) – outcome variable |

Derived in the notebook: StartHour, DayType, Speed, CustomerType, LocationGroup, ChargerSessions, Avg_kW.
