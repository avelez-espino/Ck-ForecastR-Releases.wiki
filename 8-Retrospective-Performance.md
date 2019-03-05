## Purpose
* Calculate performance measures
* Use the performance measures to rank models
* Select the top-ranked models for closer consideration

The basic approach is the same for all the variations currently used in *ForecastR*
* compare the estimated values to observed values (i.e. residuals)
* calculate summary performance measures (e.g. root means square error of the residuals)

However, there are many different ways of getting a set of residuals.
The wiki page maps out the variations and establishes a terminology for our use within this project.
The next page describes how the retrospective performance measures are used for model ranking.

Note that there is a whole other family of performance measures based on *loglikelihood* (e.g. [AIC/BIC](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/AIC.html)). These could be calculated for some of the models (e.g. the linear regression fits used for the various sibling regressions), but are not comparable across model fits using different data (e.g. different ARIMA models). For an overview see [Hyndman's comments](https://robjhyndman.com/hyndsight/aic/).
ForecastR is fitting different models across age classes, and also calculating performance for the total forecast, so performance measures based on likelihood would (a) not be available for all the forecast components and (b) not comparable across all models.

## Performance Measures
In all cases: *Resid = Est-Obs*

|**Label**|**Name** | **Calculation**|**Properties**|
|-- |--|--|--|
|MRE | Mean Raw Error | *Sum(Resid)/n* | TBI| 
|MAE |  Mean Absolute Error | *Sum(Abs(Resid))/n* | TBI|  
|MPE | Mean Percent Error | *Sum(Resid/Obs)/n* | TBI| 
|MAPE |  Mean Absolute Error | *Sum(Abs(Resid)/Obs)/n* | TBI|  
|MASE | Mean Absolute Scaled Error | *TBI* | TBI|  
|RMSE | Root Mean Square Error  |  *Sqrt( sum(resid^2)/n )* | TBI|


## Fundamental Variations in Residual Calculation

Residuals used for the performance measures can use different estimated values:

|**Approach**|**Description** | **Pro**|**Con**|
|-- |--|--|--|
|from the model fit  | uses all data available now to estimate what past forecasts would have been (i.e. just use the fitted values | uses all the observation, covers all available years | overconfidence in early forecasts?,different number of residuals depending on model  |
| from a retrospective test |  uses the early part of the data (e.g. first 15 years), fits the model, and calculates the forecast for the next year (e.g. year 16). Repeat for the remaining years | "more realistic" because uses only information you would have had at the time  | may leave only a short window for performance eval (e.g. if have only 20 years of data) , may be biased by recent pattern |

Note: Another approach is to get residuals from a *jackknife* test (i.e. drop a few obs and estimate the forecast, repeat). However this is not applicable to time series models, because it scrambles the data, and is not currently part of the *ForecastR* functionality.



## Implementation

### Fitted Performance
* Output from the module *fitModel()* includes residual-based performance measures by age class (i.e. using the fitted values, a.k.a "static retrospective") in the element *$fitted.pm*.

### Retrospective Performance
* Output from the module *doRetro()* includes three summary tables with performance measures from the dynamic retrospective:
   * *$retro.pm.all.constantyrs*: for each age class, use as many retrospective years as possible (i.e more for younger ages), *but keep the number of years used to fit the model constant* (e.g. use the first 20yrs for each age class to predict the 21st year). 
   * *$retro.pm.all.varyrs*: for each age class, use as many retrospective years as possible (i.e more for younger ages), *but vary the number of years used to fit the model* (e.g. use data up to 2005 to predict 2006 for each age class, regardless of how many obs are available to fit the model.
   * *$retro.pm.bal*: balanced output, using the same retrospective years for all age classes and the total.

**Illustration**

  | Age 3 | Age 4 | Age 5 | Age 6 | Total
-- | -- | -- | -- | -- | --
FC2005 | 1637.667 | -987 | 421 | 303.8428 | 1375.509
FC2006 | 1165.313 | -1386 | -5755 | -47.4615 | -6023.15
FC2007 | -308 | 4327 | 6348 | 645.9286 | 11012.93
FC2008 | -1112 | -905 | 3003 | 558.8667 | 1544.867
FC2009 | 372.7784 | -2978 | -1784 | 1123.236 | -3265.99
FC2010 | 359.6634 | 1931 | -1342 | 599.2353 | 1547.899
FC2011 | 991.7833 | -563 | 1304 | 897.5608 | 2630.344
FC2012 | -803.97 | 2086.613 | 1500 | 302.5247 | 3085.168
FC2013 | -3174.03 | -7987.28 | -4384 | 706.2606 | -14839.1
FC2014 | 131.7582 | 2071.372 | -2326.57 | -1042 | -1165.44
FC2015 | -5539.49 | -20290.6 | -4066 | 718.2398 | -29177.8
FC2016 | 392.1376 | 3440.142 | 3907 | 306.0794 | 8045.359
FC2017 | 1325.856 | 4684.476 | 4374.246 | 271.614 | 10656.19


