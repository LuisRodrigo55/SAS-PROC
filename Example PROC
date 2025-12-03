SAS PROC Examples, Data Cleaning and Forecasting on Crypto Data         

-------------------------------------------------------------------------
This code show how to use SAS PROC for financial data prep, analysis, and forecasting (ARIMA).

Setup: Create a Simulated Cryptocurrency Dataset (Bitcoin/USD)


Data Cleaning
-------------------------------------------------------------------------

PROC PRINT DATA=work.DataCrypto;
VAR Date Close_Price Trading_Volume Volatility_Index;
ID Date;
RUN;

PROC MEANS DATA=work.DataCrypto N NMiss MIN MAX MEAN;
VAR Close_Price Trading_Volume Volatility_Index;
RUN;

DATA work.crypto_cleaned;
SET work.DataCrypto;
RETAIN previous_close; / Retains the value of previous_close across iterations */

IF Close_Price < 10000 THEN Close_Price = previous_close;

IF Trading_Volume = . THEN Trading_Volume = 0;

IF Volatility_Index > 0.05 THEN Volatility_Index = 0.05;

previous_close = Close_Price;

DROP previous_close; /* Drop the temporary variable from the final dataset */
RUN;

PROC FREQ DATA=work.crypto_cleaned;
TABLE Trading_Volume Volatility_Index / MISSING;
RUN;

PROC PRINT DATA=work.crypto_cleaned;
VAR Date Close_Price Trading_Volume Volatility_Index;
ID Date;
RUN;

-------------------------------------------------------------------------
Forecasting Example PROC

TITLE '3.1 Time Series Data Preparation (PROC TIMESERIES)';
PROC TIMESERIES DATA=work.crypto_cleaned OUT=work.ts_prepared;
ID Date INTERVAL=DAY ACCUMULATE=AVERAGE;
VAR Close_Price;
RUN;

TITLE '3.2 Forecasting with ARIMA (PROC ARIMA)';
IDENTIFY VAR=Close_Price(1) INTERVAL=DAY;
ESTIMATE P=1 PLOT=ACF;
FORECAST LEAD=3 OUT=work.crypto_forecast PLOT=FORECAST;
RUN;

TITLE '3.3 Display Forecast Results (PROC PRINT)';
PROC PRINT DATA=work.crypto_forecast;
VAR Date Close_Price FORECAST STD L95 U95;
ID Date;
RUN;
