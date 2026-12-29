# Agriculture Crop Performance Analytics

An Excel dashboard that analyzes crop production, revenue, profit and yield across 6 Indian states from 2019 to 2025.

> **Note:** The data is synthetic (sample) data created for portfolio practice. It is not official agricultural statistics, and the results should not be used for real decisions.

## Objective
Compare performance by crop, state, year and irrigation type.

## Dataset
1,500 records covering:
- **Crops:** Rice, Wheat, Maize, Cotton, Sugarcane, Groundnut
- **States:** Telangana, Andhra Pradesh, Punjab, Maharashtra, Karnataka, Uttar Pradesh
- **Fields:** Year, State, Crop, Season, Irrigation, Area, Rainfall, Yield, Production, Price, Revenue, Cost, Profit

## Workbook Structure
| Sheet | Contents |
|---|---|
| Dashboard | KPI cards and six charts |
| Analysis | Summaries by crop, state, year and irrigation |
| Data | Filterable records |

## Dashboard
- **KPIs:** Total Area, Revenue, Profit, Profit Margin
- **Charts:** Revenue share by crop (pie), profit share by state (doughnut), revenue trend (line), production trend (area), average yield by irrigation (radar), area vs profit (scatter, first 300 records)

## Excel Skills Used
`SUM`, `SUMIFS`, `AVERAGEIFS`, `IFERROR`, calculated columns, charts, filters and freeze panes.

## How to Use
1. Download `Agriculture_Crop_Analytics.xlsx`.
2. Open it in Microsoft Excel.
3. View the **Dashboard** sheet. Edit area, yield, price or cost in **Data** to see the figures update.

## Limitations
Production in tonnes is summed across different crops, so sugarcane, with its much higher yield, dominates the production trend.

## Author
[shankaroleti77-png](https://github.com/shankaroleti77-png)
