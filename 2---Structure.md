
**EARLY DRAFT FOR DISCUSSION**

## Basic Design Principles
* roll everything up into an R package
* identical functionality = 1 single function
* very similar functionality = 1 single function with a few options (e.g. type="a")
* all required pieces have to be inputs into the function
* store outputs from each function in a list object that can be used in the next step

## Why use a package structure?

*MF to include details*

* benefit of using "package-like structure"
* high-level overview of how things had to be rearranged
* summary of "removing environments" (why we decided to do this, how its being done)

## Package Illustration

### Do a Single Forecast
Source the code
> source("../R/3c_HelperFunctions_ModelSetup.R")

> source.modules("../R/")

Read in a data file and prepare the data for *ForecastR*
> samplefile.withage <- read.csv("../inst/extdata/SampleFile_WithAge.csv")

> sample.dat <-  prepData(samplefile.withage,out.labels="v2")

Fit a model and calculate a forecast

> sample.fit.arima <- fitModel(model= "TimeSeriesArima", data = sample.dat$data, settings = 
> list(BoxCox=FALSE),tracing=FALSE)

> fc.out <- calcFC(fit.obj= sample.fit.arima,data = sample.dat$data, fc.yr= 2018,  
>		 settings = list(BoxCox=FALSE), tracing=TRUE)	


### Run Multiple Forecasts and Compare their Performance
Read in the data
> data.use <- read.csv("../inst/extdata/SampleFile_WithAge.csv")  # read in raw data

> settings.use <- list(Naive1 = list(model.type="Naive",settings=list(avg.yrs=1)),
>				Naive3 = list(model.type="Naive",settings=list(avg.yrs=3)),
>				Naive5 = list(model.type="Naive",settings=list(avg.yrs=5)),
>				SibRegSimple = list(model.type="SibRegSimple",settings=NULL),
>				SibRegLogPower =  list(model.type="SibRegLogPower",settings=NULL),
>				SibRegKalman =  list(model.type="SibRegKalman",settings=NULL),
>				TimeSeriesArimaBC = list(model.type="TimeSeriesArima",settings=list(BoxCox=TRUE)),
>				TimeSeriesArimaNoBC = list(model.type="TimeSeriesArima",settings=list(BoxCox=FALSE)),
>				TimeSeriesExpSmoothBC = list(model.type="TimeSeriesExpSmooth",settings=list(BoxCox=TRUE)),
>				TimeSeriesExpSmoothNoBC = list(model.type="TimeSeriesExpSmooth",settings=list(BoxCox=FALSE))
>				)





multiresults.retro <- multiFC(data.file=data.use,settings.list=settings.use,
						do.retro=TRUE,do.boot=FALSE,out.type="short",
						retro.min.yrs=15,tracing=FALSE)



## Planned Package Components

### Overview
1. Prepare the data: **prepData(input="datafile")**
2. Fit a forecast:  **fitFC(model= "Some Model", data = *data.obj*, settings = "list")**
3. Do diagnostics - Single FC:  **diagFC(fitted.obj,plots= "option")**
4. Do retrospective:  **retroFC(model= "Some Model", data = *data.obj*, settings = "list")**
5. Generate report - Single FC: **reportFC(1 fitted object, target folder)**
6. Do model comparisons: **compareFC()**
7. Generate report - model comp & all indiv rep:  **reportFC(list of 2+ fitted objects,target folder)**

### prepData()
* combine current functions *datalist.pre()* and *datalist()*
* need to verify that all the current variations are identical
* OUTPUT = list object with 1 data table for each age class

### fitFC()
* subroutines for each model type
* OUTPUT: same core components for all model types (e.g. FC, fitted values, ?other?), plus some extra as needed (e.g. time series of alphas from Kalman filter model)

### diagFC()
* some standard plots and tables
* additional diagnostics for some model types


### retroFC()
* notes

### compareFC()
* notes

### reportFC()
* for now, this will call the old report scripts for the existing models, and new markdown-based reports for the new models
* for the markdown reports, the following approach:
   * generate all the plots as png files and all the tables as csv files, then store in the target folder
   * then compile the report:  Rmarkdown -> knitr -> pandoc -> word document
* benefits:
   * no JAVA needed
   * have all the pieces even if the report crashes for some reason






