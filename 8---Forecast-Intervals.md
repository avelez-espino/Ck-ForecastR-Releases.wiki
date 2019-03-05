
## Overview of Approaches

The bootstrapping approach differs by [model type](https://github.com/avelez-espino/forecastR_phase4/wiki/2-Hierarchy-of-Models).

|**Model Type**|  **Bootstrap Approach** |  **Options**  |
| -- | -- | -- |
| Time Series |  create variations of the time series, then calculate the FC for each   |    *stl* (loess) and *me* (max entropy)                 |
| Sibling      | sampling ?residuals?, then re-fitting the regression for each, and calculating the forecast from that | *stl?* calcPredictionPDF() is fundamentally different from bootstrapping the time series |
| Naive        | same as for time series (*discuss!) |   same as for time series (*discuss!)     |


Notes:
* *me-type bootstrap* has the option of using the Box-Cox transformation or not
* *stl-type bootstrap* always uses the Box-Cox transformation (regardless of user settings)


## Calculation Details

### STL Bootstrap
#### Theory

Text

#### Implementation in R
Text

### ME Bootstrap
#### Theory

Text

#### Implementation in R
Text


### SibReg Bootstrap
#### Theory

Text

#### Implementation in R
Text


