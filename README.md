# AFI Plan Achievement & Completion Forecast Analytics — PT Modern Jaya Konstruksi

**Power BI plan achievement and velocity-based completion forecast for six industrial
plant work packages: when will each package actually finish?**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811)
![Data](https://img.shields.io/badge/Data-Action%20Plan%20%2B%20Progress-11648A)
![Palette](https://img.shields.io/badge/Palette-PT%20MJK%20Brand-EB008B)
![Approach](https://img.shields.io/badge/Approach-Data--Driven-00ADEE)

> Progress percentage flatters. Velocity tells the truth. This project divides
> remaining work by weekly velocity and corrects the forecast with planned load.

## Headline insight

| Package | Progress | Velocity | Forecast |
|---|---|---|---|
| Red Soil Stage 1 | 60.5% | +15.5 pts/wk | About 3 weeks |
| Partition WS 4, 5, 6 | 65.8% | +2.9 pts/wk | About 12 weeks |
| Temporary Parking | 38.1% | +5.1 pts/wk | About 12 weeks |
| Grass Works | 40.0% | 0 pts | Stalled, no finish date |
| External Drainage and Road | 0.2% | 0 pts | Stalled, no finish date |
| Canopy and RO Stage 1 | 0.2% | +0.2 pts/wk | Just started, not forecastable yet |

Planned load behind the forecast: 64 tasks, 181 planned work-days over two weeks.

## Charts

![Forecast](01_forecast.png)

![Remaining](02_remaining.png)

![Planned load](03_planned_load.png)

## Dashboard pages

| Page | Contents |
|---|---|
| Forecast Summary | KPI cards, weekly velocity |
| Plan Achievement | Forecast table by package |

## DAX measures

Packages, Stalled Packages, Average Progress %, Planned Days, Planned Tasks.

## Decisions supported

- Discuss forecast, not only progress, in the weekly meeting.
- Add crews where the forecast is longest, restart stalled packages in writing.
- Match planned work-days against crew and supervisor capacity.
- Report an honest forecast to construction management early.

## Repository structure

README, report PDF, workbook, CSV datasets, chart images, slides, and the Power BI
project in `powerbi-dashboard.zip` on GitHub, or the `powerbi` folder locally.

## How to run

Unzip the dashboard, enable PBIP and PBIR preview features in Power BI Desktop,
and open the `.pbip` file. Data is embedded in the semantic model.

## Data honesty note

Velocity is one week of cumulative progress gain reported to construction
management. Forecast is remaining progress divided by velocity, a simple linear
method stated openly. Stalled packages receive no invented finish date, and the
just-started package is flagged as not forecastable yet. Client and
construction-management names are anonymized. Palette sampled from the PT MJK
logo: blue #11648A, magenta #EB008B, sky #00ADEE.
