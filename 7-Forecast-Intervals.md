
## Overview of Approaches

ForecastR currently includes 3 alternative methods for estimating forecast intervals.

| **Method**     | **Description** |  **Options**  |
| -- | -- | -- |
| Bootstrap |  create variations of the time series, then calculate the FC for each   |    *stl* (loess) and *me* (max entropy)                 |
| Prediction     | sampling ?residuals?, then re-fitting the regression for each, and calculating the forecast from that | *stl?* calcPredictionPDF() is fundamentally different from bootstrapping the time series |
| Retrospective        | same as for time series (*discuss!) |   same as for time series (*discuss!)     |


## Calculation Details

### Bootstrap Intervals - Maximum Entropy
#### Theory

Text

#### Implementation in R
Text

### Bootstrap Intervals - STL
#### Theory

Text

#### Implementation in R
Text


### Retrospective Intervals
#### Theory

Text

#### Implementation in R
Text

### Prediction Intervals
#### Theory

Text

#### Implementation in R
Text



