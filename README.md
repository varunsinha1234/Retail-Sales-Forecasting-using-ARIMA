# Forecasting US Retail Sales growth using an ARMA model

## Summary and key findings

#### In this project, I build an ARMA model to forecasting month-on-month (m/m) growth in US retail sales (seasonally adjusted series). 
#### I compare the out of sample forecasting performance of the model to a naive benchmark using the RMSE
#### The ARMA model chosen using the ACF, PACF, AIC/BIC, and the significance of coefficients only marginally outperformed the benchmark, and failed to capture the large swings in the m/m growth rates.

## Method

#### This project uses an ARMA model to forecast retail sales growth in the US. 
#### Data was collected from FRED for January 1992 to October 2026
#### I first conduct Augmented Dickey-Fuller (ADF) stationarity tests on the retail sales series in log-level terms. I failed to reject the null hypothesis of non stationarity, and so differenced the series to get m/m growth rates.
#### ADF tests confirmed that the m/m growth rates are stationary and suitable for ARMA modelling.
#### Data from February 1992 to December 2022 was used for training the model.
#### After plotting the ACF and PACF functions, I picked ARMA(1,1), ARMA(2,1), ARMA(1,2), and ARMA(2,2) models as potential candidates.
#### I selected the ARMA(1,1), since both the AR and MA coefficients were statistically significant at 5%. This model also minimised the BIC, though had a higher AIC than the ARMA(2,1) and ARMA(1,2) models
#### A Ljung-Box test confirmed no autocorrelation in the residuals, suggesting that the number of lags included in the model was suitable and that the point forecasts could be trusted
#### However, in the Jacques-Bera test, the null hypothesis of normality of the residuals was rejected, suggesting that the prediction intervals from this model are inaccurate and could understimate the true uncertainty of the forecasts.
#### Data from January 2023 to October 2026 was used to test the forecasting performance of the model. I compared one step ahead forecasts to the actual growth rates and calculated the RMSE. I also calculated the RMSE from using the mean growth rate from the training data as a forecast for the entire testing period. This was used as a benchmark to compare the model generated forecasts to.

## Results

#### The RMSE of the ARMA model was 0.87, only just outperforming the benchmark (0.92)
#### The model could failed to capture the large swings in the m/m growth rates
#### This suggests that lagged values in m/m retail sales growth contains limited useful information for prediction. Other predictors such as lagged consumer sentiment or real incomes could be added as exogenous regressors in future work.

## Data

#### US retail sales data was downloaded from FRED: https://fred.stlouisfed.org/series/RSXFS


