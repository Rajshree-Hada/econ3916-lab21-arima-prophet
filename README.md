# econ3916-lab21-arima-prophet

# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective

I forecast monthly U.S. CPI with ARIMA and Prophet and checked how much better each is than a naive forecast.

## Methodology

- Pulled monthly U.S. CPI (CPIAUCSL) from FRED, January 1990 to July 2026, filled the one missing month (October 2025), and took logs.
- Held out the last 24 months as a test period and let `auto_arima` choose an order on the rest. It picked ARIMA(0, 1, 2), with AIC -3821.21.
- Tested the residuals with the Ljung-Box test at lags 6, 12, 18 and 24.
- Fitted Prophet on the same training months and scored both 24-month forecasts with MASE.
- Wrote a function, `expanding_mae()`, that refits the ARIMA(0, 1, 2) model before each of the 24 test months, using only the months before it, and forecasts one month ahead. This puts the model and the naive forecast on the same horizon.

## Key Findings

- **Residuals:** The Ljung-Box p-values were 0.580 at lag 6, 0.003 at lag 12, 0.001 at lag 18 and 0.002 at lag 24. The test passes at lag 6 and fails from lag 12 on. The residual ACF shows the autocorrelation sits mostly at lags 11 and 12, which points to leftover annual seasonality that my non-seasonal model could not capture.
- **24-month forecasts from a single origin:** ARIMA had a MAE of 0.00341 and a MASE of 1.2564. Prophet had a MAE of 0.00530 and a MASE of 1.9529, so ARIMA was the more accurate of the two over 24 months. A MASE above 1 here does not mean ARIMA lost to a random walk. The MASE denominator is a one-step naive error on the training data, while the forecast error covers up to 24 months ahead, so the two are on different horizons.
- **One month ahead, refitted every month:** Once both forecast the same distance ahead, ARIMA(0, 1, 2) beat the naive forecast on the same 24 months. Its MAE was 0.00140, against 0.00283 for the naive forecast (last month's value), so ARIMA's error was about half the naive error.
- **Takeaway:** The 1.2564 MASE gave a misleading picture of ARIMA. The fair comparison at a matching horizon shows it clearly improves on the naive forecast.
