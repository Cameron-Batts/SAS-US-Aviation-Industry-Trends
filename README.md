# U.S. Aviation Industry Trends in 2020

A SAS Visual Analytics report on how 2020 hit U.S. airline passenger traffic, employment and revenue.

![Passengers dashboard](Images/aviation_passengers_dashboard.png)

**Tools:** SAS Viya, SAS Visual Analytics

[View the report](https://cameron-batts.github.io/sas_us_aviation_industry_trends.html) · [PDF export](Reports/U.S.%20Aviation%20Industry%20Trends%20using%20SAS%20Visual%20Analytics%20on%20May%2018%2C%202026.pdf)

## Questions it answers

- How far did domestic and international passenger traffic fall in 2020?
- How much did airline employment drop?
- How did operating revenue change from 2019 to 2020?

## Findings

- **Domestic passengers fell 96%** in April 2020, from 67.1 million in April 2019 to 2.9 million.
- **International passengers fell 99%**, from 9.6 million to 0.1 million.
- **Employment fell 19%**, from 455,566 in December 2019 to 368,162 in October 2020.
- **Operating revenue fell 73%** from Q3 2019 to Q3 2020.

## What's in the report

- Passenger traffic by month, domestic and international
- Airline employment over time
- Profit and loss by airline and quarter
- Forecasts of passenger recovery

![Profit and loss dashboard](Images/aviation_profit_loss_dashboard.png)
![Forecasting dashboard](Images/aviation_forecasting_dashboard.png.png)

## Notes

- The data is a teaching extract based on U.S. Department of Transportation data, with some airline names changed. It covers passengers through September 2020 and employment through October 2020. Later points on the charts are forecasts.
- `Analysis/verify_source.py` recomputes the figures above from the five CSV files in `Data/` (Python standard library only).

**Author:** Cameron Batts · [Portfolio](https://cameron-batts.github.io)
