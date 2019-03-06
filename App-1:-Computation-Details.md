This wiki page summarizes the computational steps for each model fit and forecast, as well as the subsequent steps (retrospective, bootstrap, ranking). Note: Here we cover *how* the calculations are implemented in R. For concepts, context, and rationales, refer to *INSERT REPORT LINK*.


## Model Fits and Forecasts

Code Note: All these calculations are implemented in *R/Module_Sub_EstimationFunctions.R*. When sourced, this creates a list object with an element for each model, which has sub-elements called *estimator* and *pt.fc*. These sub-elements are calculation functions that can be accessed like this:
```
> estimation.function[["ModelName"]]$estimator(model.data= XYZ,settings=list(some model specific settings), tracing=FALSE)
```
### Naive Models

#### Model Fit
For Naive model covering mean of *n* years (*Naive-n*), calculate the running n-year average to get fitted values, and store the n filter weights as coefficients. For example, for Naive5 the weights are c(1/5,1/5,1/5,1/5,1/5). The running average calculation is implemented using the *filter()* from the *stats* package which is part of base R.

```
rng.avg.vals <- stats::filter(data.use, filter=rep(1/avg.yrs,avg.yrs),side=1) # side = 1 means "past-looking rng avg"
```

#### Point Forecast and 80% Intervals

For point forecast, apply the filter weights to the last n obs.
Simple lower and upper prediction intervals are calculated (for now) as
* For Naive2+, use the min and max of the values used for the mean
* For Naive1, use +- 50%

A more appropriate approach for calculation intervals is to use the retrospective residuals, but this is implemented as a separate option.


### Sibling Regressions: Simple and LogPower

Sibling regressions are implemented using the linear model function *lm()* in base R. The only differences between the simple and logpower sibling regressions are:
* regression formula fed into the call to *lm()*
* bias correction applied during back-conversion from log-transformed data in the logpower sib reg.

#### Model Fit


```
For SibRegSimple
sibreg.formula <-  paste(names(model.data)[1], " ~ -1 + ",names(model.data)[2])
model.fit <- lm.fit(formula.use = sibreg.formula ,data.use=model.data)

For SibRegLogPower
logpower.formula <-  paste("log(",names(model.data)[1], ") ~ 1 + log(",names(model.data)[2],")")   # +1
model.fit <- lm.fit(formula.use = logpower.formula ,data.use=model.data)
```







#### Point Forecast and 80% Intervals

For SibRegSimple
```
pt.fc <- predict.lm(fit.obj,newdata = data, interval= "prediction", level=0.8 )
```
