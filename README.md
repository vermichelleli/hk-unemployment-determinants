# **Macroeconomic Determinants of Unemployment in Hong Kong 2015-2025: A Linear Regression Analysis** 

## **I. Introduction** 

This paper investigates the determinants of the unemployment rate in Hong Kong using quarterly data from 2015 to 2025. It examines the effects of real GDP growth, consumer price inflation, visitor arrivals, and the lagged unemployment rate within a classical linear regression framework. Based on Okun’s Law and the importance of tourism to Hong Kong’s labour market, we hypothesise that real GDP growth and visitor arrivals are negatively related to the unemployment rate. We also expect unemployment to exhibit strong persistence, so that the lagged unemployment rate will have a positive and significant coefficient. Finally, we test whether the COVID-19 period is associated with an upward shift in the unemployment rate. 

The study is significant for three reasons. First, it tests the relevance of Okun’s Law and tourism for unemployment in Hong Kong during a period that includes a major economic shock. Second, it highlights the strong persistence of unemployment, which has important implications for the duration of labour-market recoveries. Third, by applying the classical linear regression model with careful diagnostics and heteroscedasticity-robust standard errors, it provides a transparent empirical assessment grounded in foundational econometric theory (Greene, 2020). 

## **II. Literature Review and Conceptual Framework** 

Unemployment is widely observed to be highly persistent. Temporary shocks can have long-lasting effects, a phenomenon often discussed under the heading of hysteresis (Blanchard & Summers, 1986). Including the lagged unemployment rate captures this inertia and is a standard way to model the dynamic nature of labour-market outcomes in a single-equation regression setting. 

Okun’s Law describes a negative short-run relationship between changes in the unemployment rate and real output growth (Okun, 1962). Subsequent work has confirmed that the relationship is generally strong and stable across many advanced economies, although the size of the Okun coefficient varies by country and period (Ball, Leigh, & Loungani, 2013). The law provides a natural theoretical basis for including GDP growth as a key determinant of unemployment. 

Tourism is one of Hong Kong’s four pillar industries and has long been recognised as an important source of employment. Chao et al. (2009) develop a dynamic model showing that an expansion in tourism can raise employment in the short run. Jin (2011) finds a positive short-run effect of tourism on Hong Kong’s economic growth using a VAR framework. More recent work 

by Fu et al. (2020) links tourism demand to economic development and residents’ quality of life, while Qin, Su, and Zhang (2020) document a negative influence of tourist arrivals on the unemployment rate in Hong Kong and note that the relationship can be time-varying. These studies motivate the inclusion of visitor arrivals as an explanatory variable. 

## **III. Data and Variables** 

### **A. Data sources** 

All data used is retrieved from Census and Statistics Department (C&SD) via data.gov.hk and converted into quarterly series covering 2015Q2-2025Q4 (after lag construction). The specific tables are listed below: 

The analysis is grounded in the classical linear regression model as presented in Greene (2020). Ordinary least squares is used to estimate the parameters, and the classical assumptions (linearity, full rank, exogenous regressors, spherical disturbances, and normality) are examined through residual diagnostics, the Durbin-Watson statistic, and the Breusch-Pagan test. Where heteroscedasticity is detected, heteroscedasticity-robust (HC3) standard errors are employed to ensure more reliable inference. 

- Table 510-60004 : Seasonally adjusted Consumer Price Indices 

- Table 310-30001 : Percentage change of Gross Domestic Product (GDP) and selected major expenditure components in real terms 

- Table 650-80001 : Visitor arrivals by nationality/region 

- Table 210-06101 : Statistics on labour force, employment, unemployment and underemployment 

### **B. Variable definitions** 

|Variable|Definition|Expected sign|
|---|---|---|
|Unemployment rate|Seasonally adjusted unemployment rate|Dependent variable|
|GDP|Real GDP growth rate|Negative|
|CPI|Seasonally adjusted Composite CPI monthly rate of<br>change (averaged to quarterly)|Negative|
|Visitor arrivals|Total visitor arrivals (quarterly)|Negative|
|Lagged Unemployment Rate|Unemployment rate lagged one quarter|Positive|
|COVID|Dummy = 1 for 2020-2021, 0 otherwise|Positive|

## **III. Econometric Methodology** 

### **A. Model specification** 

Ordinary least squares (OLS) is used because the analysis focuses on the classical linear regression model (Greene, 2020). OLS provides transparent coefficient estimates and is appropriate for testing the hypotheses of interest under the classical assumptions. 

Individual coefficient significance is assessed using t-tests (or z-tests under robust standard errors). Joint significance of the regressors is examined via the F-test. The expected signs follow from Okun’s Law, the tourism-employment link, unemployment persistence, and the COVID shock. 

In the case when the Breusch-Pagan test indicates heteroscedasticity, inference is based on HC3 robust standard errors to obtain more reliable p-values and confidence intervals. 

Two further exercises are conducted. First, the model is estimated with and without the COVID dummy to assess the impact of the pandemic period. Second, the model is estimated with and without the lagged unemployment rate to evaluate the importance of persistence for overall fit and for the significance of the other regressors. 

Concerning the diagnostic strategy, the classical assumptions are checked through residual-versus-fitted plots, the Durbin-Watson statistic (for serial correlation), and the Breusch-Pagan test (for heteroscedasticity). 

## **IV. Results** 

### **A. Main regression results (with robust standard errors)** 

Table 4 reports the OLS estimates with heteroscedasticity-robust (HC3) standard errors. The model explains a substantial share of the variation in the unemployment rate (R² = 0.840; Adjusted R² = 0.823), and the overall regression is highly significant. The coefficient on the lagged unemployment rate is large (0.921) and statistically significant at the 1% level. This indicates strong persistence: nearly all of the previous quarter’s unemployment rate carries over into the current quarter. In contrast, real 

GDP growth, consumer price inflation, and visitor arrivals are statistically insignificant once the lag is included. Although the coefficient on GDP growth has the expected negative sign, it is not distinguishable from zero under robust standard errors. These results suggest that, in the 2015-2025 sample, the dynamics of Hong Kong’s unemployment rate are dominated by its own past values rather than by contemporaneous movements in output, inflation, or tourism. 

### **B. Justification for robust standard errors** 

Because the classical assumption of constant error variance is violated, the conventional (non-robust) standard errors are unreliable. All inference reported in the main results therefore uses heteroscedasticity-robust (HC3) standard errors. This adjustment leaves the point estimates unchanged but produces more trustworthy standard errors, t-statistics, and p-values in the presence of heteroscedasticity. 

### **C. Limitations** 

Several limitations should be noted. First, the Durbin-Watson statistic remains below 2 even after the inclusion of the lagged dependent variable, so residual serial correlation is not fully eliminated. Second, the sample is relatively short (43 quarterly observations) and includes the large COVID-19 shock, which may affect the stability of the estimated relationships. Third, visitor arrivals are measured on a very large scale, contributing to a high condition number and potential numerical imprecision. These issues imply that the classical linear regression assumptions of spherical disturbances (homoscedasticity and no serial correlation) are not fully satisfied (Greene, 2020). While the use of robust standard errors mitigates the consequences of heteroscedasticity for inference, the results should still be interpreted with appropriate caution. 

## **VII. Conclusion** 

This paper examined the determinants of Hong Kong’s unemployment rate over the period 2015-2025 using quarterly data and a classical linear regression framework. The main findings can be summarised as follows. Unemployment exhibits strong persistence: the coefficient on the lagged unemployment rate is large and statistically significant across specifications. After controlling for this persistence and applying heteroscedasticity-robust standard errors, real GDP growth, consumer price inflation, and visitor arrivals do not have statistically significant effects. A COVID-period dummy enters with the expected positive sign but is also insignificant once the lag is included. Model comparisons further show that both visitor arrivals and the COVID dummy appear significant only when the lagged unemployment rate is omitted. 

These results have clear implications for Okun’s Law in the present sample. Although the coefficient on GDP growth is negative, it is not statistically distinguishable from zero under robust inference. The conventional Okun relationship therefore receives only weak support once unemployment persistence and heteroscedasticity are taken into account. The dominant feature of the data is the high degree of inertia in the unemployment rate itself. 

Future research could usefully extend the analysis in several directions. A longer sample period would allow more precise estimation and better assessment of parameter stability. Alternative dynamic specifications or methods that explicitly address residual serial correlation 

could be explored. Finally, richer controls, such as sectoral employment shares or measures of labour-market institutions, may help isolate the channels through which tourism and output growth affect unemployment in Hong Kong. 

