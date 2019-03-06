This wiki page summarizes the computational steps for each model fit and forecast, as well as the subsequent steps (retrospective, bootstrap, ranking). Note: Here we cover *how* the calculations are implemented in R. For concepts, context, and rationales, refer to *INSERT REPORT LINK*.


## Model Fits and Forecasts

Code Note: All these calculations are implemented in *R/Module_Sub_EstimationFunctions.R*. When sourced, this creates a list object with an element for each model, which has sub-elements called *estimator* and *pt.fc*. These sub-elements are calculation functions that can be accessed like this:
> estimation.function[["ModelName"]]$estimator(model.data= XYZ,settings=list(some model specific settings), tracing=FALSE)

### Naive Models

#### Model Fit


#### Point Forecast and 80% Intervals