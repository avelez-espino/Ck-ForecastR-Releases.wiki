This wiki page summarizes the computational steps for each model fit and forecast, as well as the subsequent steps (retrospective, bootstrap, ranking). Note: Here we cover *how* the calculations are implemented in R. For concepts, context, and rationales, refer to *INSERT REPORT LINK*.


## Model Fits and Forecasts

Code Note: All these calculations are implemented in *R/Module_Sub_EstimationFunctions.R*. When sourced, this creates a list object with an element for each model, which has sub-elements called *estimator* and *pt.fc*. These sub-elements are calculation functions that can be accessed like this:
```
> estimation.function[["ModelName"]]$estimator(model.data= XYZ,settings=list(some model specific settings), tracing=FALSE)
```
### Naive Models

#### Model Fit
For Naive model covering mean of *n* years ("Naiven*), calculate the running n-year average to get fitted values, and store the n filter weights as coefficients. For example, for Naive5 the weights are c(1/5,1/5,1/5,1/5,1/5). The running average calculation is implemented using the *filter()* from the *stats* package which is part of base R.

```
> rng.avg.vals <- stats::filter(data.use, filter=rep(1/avg.yrs,avg.yrs),side=1) # side = 1 means "past-looking rng avg"
```

#### Point Forecast and 80% Intervals