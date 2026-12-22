
# sp500_AnnualReturn
This dataset provides an annual historical time series of S&P 500 price and total returns from **1928** to the present. It is updated annually with year-end values.
Because official S&P 500 Total Return Index (^SP500TR) data is unavailable on Yahoo Finance prior to 1989, earlier periods are backfilled using a quarterly dividend-reinvestment model.

**Methodology & Data Lineage**

The time series is constructed across two distinct data regimes, explicitly tagged via the Source attribute:
- 1989–Present (Official SP500 TRI): Year-end index levels are extracted directly from **Yahoo Finance** (yfinance) using the official S&P 500 Price Return Index (^GSPC) and Total Return Index (^SP500TR).
- 1928–1988 (Reconstructed Quarterly TRI): The backfilled series anchors on the S&P 500 Price Return Index (^GSPC via yfinance) and incorporates historical annual dividend series from **Professor Robert Shiller’s** online data repository. To capture intra-year compounding dynamics, annual dividends are distributed pro-rata across the calendar year, modeling a 25% dividend reinvestment at each quarter-end.


**Data Schema**

| Column | Description |
| :--- | ---: |
| `Year` | Calendar year of the observation (1928–Present). |
| `Source` | Regime identifier: Reconstructed Quarterly TRI (1928–1988) or Official SP500 TRI (1989–Present). |
| `PriceIndex` | Year-end closing level of the S&P 500 Price Index. |
| `TotalReturnIndex` | Year-end closing level of the S&P 500 Total Return Index (inclusive of reinvested dividends). |
| `Return` | Annual price return expressed in decimal form, calculated as the YoY change in PriceIndex. |
| `TotalReturn` | Annual total return expressed in decimal form, calculated as the YoY change in TotalReturnIndex. |



